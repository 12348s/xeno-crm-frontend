# Engineering Spec — AI-Native Mini CRM (Copilot source of truth)

This is the contract both repos build against. Read it before generating any code.
Product context lives in the PRD; this doc is the *how*.

---

## PART 0 — STANDING RULES
> Copy this block verbatim into `.github/copilot-instructions.md` in BOTH repos.
> Keep it short. These are non-negotiable and apply to every task.

- Stack: TypeScript everywhere, strict mode on. Node 20+.
- This is a two-repo system: `frontend` (UI only) and `backend` (CRM service + channel service).
- **The frontend NEVER contains business logic, database access, or LLM calls.** It only calls
  the CRM API through the typed client in `lib/api.ts`. If a task seems to need logic in the
  frontend, stop and flag it — the logic belongs in the backend.
- **The channel service NEVER touches the database and knows nothing about campaigns,
  segments, or customers.** It receives a send request, simulates outcomes, and calls back. That
  is all.
- All business logic, DB access, the agent, and attribution live in the CRM service only.
- Validate every API request body with Zod. Reject invalid input with a 400.
- Error response shape is always `{ "error": { "code": string, "message": string } }`.
- Never commit secrets. All URLs and API keys come from environment variables.
- Do not edit files outside the folders named in the current task. If a change elsewhere seems
  needed, list it instead of making it.
- Match the existing folder structure and naming. Do not introduce new top-level folders or
  restructure without being asked.

---

## PART 1 — Architecture

Two repos:

**`frontend`** — Next.js (App Router) + Tailwind + shadcn/ui. UI only. Deployed to Vercel.
Talks to the CRM API via `NEXT_PUBLIC_API_BASE_URL`.

**`backend`** — one repo, two independently deployable Node/Express + TypeScript services:
- `crm/` — the CRM API. Owns Prisma + Postgres. Ingest, segments, agent, campaigns,
  send orchestration, receipt callbacks, stats/attribution. Deployed to Render/Railway.
- `channel/` — the stubbed channel service. Simulates delivery, posts async callbacks to the
  CRM. No DB. Deployed to Render/Railway as a separate service.
- `shared/` — shared TypeScript types (the contract types below). Imported by both services
  via relative path.

DB: Postgres on Neon (or Supabase) via Prisma, owned by `crm/`.
LLM: Anthropic or OpenAI, called only from `crm/`, structured JSON output.

```
[ Frontend (Vercel) ]
        | HTTPS  (NEXT_PUBLIC_API_BASE_URL)
        v
[ CRM service (Render) ] <----+ Postgres (Neon)
        |  POST /send         |
        v                     | POST /receipts (async callback)
[ Channel service (Render) ]--+
```

---

## PART 2 — The API contract

### CRM service (`crm/`)

| Method | Path | Body | Returns |
|--------|------|------|---------|
| GET | `/health` | — | `{ ok: true }` |
| POST | `/api/ingest` | CSV (multipart `file`) | `IngestSummary` |
| GET | `/api/customers` | query: `page`, `limit`, `q` | `{ customers: Customer[], total }` |
| POST | `/api/agent/plan` | `{ goal: string }` | `CampaignProposal` |
| POST | `/api/campaigns` | `{ proposal: CampaignProposal }` | `Campaign` (status `draft`) |
| POST | `/api/campaigns/:id/launch` | — | `{ launched: number }` |
| POST | `/api/receipts` | `ReceiptEvent` | `{ ok: true }` |
| GET | `/api/campaigns` | — | `{ campaigns: Campaign[] }` |
| GET | `/api/campaigns/:id/stats` | — | `CampaignStats` |

### Channel service (`channel/`)

| Method | Path | Body | Returns |
|--------|------|------|---------|
| GET | `/health` | — | `{ ok: true }` |
| POST | `/send` | `SendRequest` | `202 { accepted: true }` |

On `/send`, the channel service responds 202 immediately, then asynchronously (with random
delays) POSTs a sequence of `ReceiptEvent`s back to `${CRM_BASE_URL}/api/receipts`. Some sends
randomly fail; some convert. It deliberately sends events with jitter so they can arrive
out of order — the CRM must handle that.

---

## PART 3 — Shared types (`shared/types.ts`)

```ts
export type Channel = "whatsapp" | "sms" | "email" | "rcs";

export type EventType =
  | "queued" | "sent" | "delivered" | "opened"
  | "read" | "clicked" | "converted" | "failed";

// Fixed ranks. current_state only advances when incoming rank > current rank.
// failed is terminal.
export const EVENT_RANK: Record<EventType, number> = {
  queued: 0, sent: 1, delivered: 2, opened: 3,
  read: 4, clicked: 5, converted: 6, failed: 99,
};

export interface SendRequest {
  comm_id: string;
  recipient: string;     // phone or email
  channel: Channel;
  message: string;
}

export interface ReceiptEvent {
  comm_id: string;
  event_type: EventType;
  event_ts: string;          // ISO 8601
  idempotency_key: string;   // dedup; channel generates one per event
}

export interface CampaignProposal {
  segment: {
    name: string;
    definition: Record<string, unknown>; // the rule the agent produced
    estimated_count: number;
  };
  message: { channel: Channel; body: string };
  rationale: string;          // why this audience + message + channel
}

export interface IngestSummary {
  rows_in: number;
  unique_customers: number;
  merged: number;
  flagged: number;            // missing/invalid contact info
}

export interface CampaignStats {
  campaign_id: string;
  funnel: Record<EventType, number>;
  orders_attributed: number;
  revenue_attributed: number;
}
```

---

## PART 4 — Data model (Prisma, owned by `crm/`)

- `Customer` — id, name, email?, phone?, attributes Json (city, signup_date, tags)
- `Order` — id, customerId, amount, items Json (incl. category), orderedAt, campaignId?
- `Segment` — id, name, source ("ai" | "manual"), definition Json, resolvedCount
- `Campaign` — id, goalText, segmentId, messageBody, channel, status
  ("draft" | "approved" | "running" | "done")
- `Communication` — id, campaignId, customerId, channel, renderedMessage, currentState
  (EventType), idempotencyKey
- `CommEvent` — id, communicationId, type (EventType), rank Int, eventTs, raw Json

**Ordering & idempotency rules (the system-design centerpiece):**
- On each receipt: dedup by `idempotency_key` (ignore if seen).
- Look up the communication; if `EVENT_RANK[incoming] > EVENT_RANK[current]`, advance
  `currentState`; otherwise record the event but do not regress state.
- `failed` is terminal — once failed, no further advance.
- Attribution: on a `converted` event, create/flag an `Order` linked to the campaign within the
  attribution window (default 72h). Since we own the channel stub, we control this.

---

## PART 5 — Conventions

- Folder layout per service: `src/routes`, `src/services`, `src/lib`, `src/index.ts`.
- One responsibility per file; keep route handlers thin — logic goes in `src/services`.
- Zod schemas live next to their routes; parse at the boundary, pass typed data inward.
- No `any`. No business logic in route handlers. No DB calls from the channel service.
- Frontend: server state via React Query (or simple fetch hooks); all calls go through
  `lib/api.ts`; components in `components/`, pages in `app/`.
- Use shadcn/ui components; do not hand-roll styled components or write custom CSS beyond
  Tailwind utilities.
- Commit after every working step, small and focused. Conventional-commit messages.

---

## PART 6 — Boundaries (who may touch what)

- A frontend task may only create/edit files under `app/` and `components/` (and `lib/api.ts`
  for new endpoints). It may NEVER edit anything in the backend repo.
- A `crm/` task may edit under `crm/src/` and the Prisma schema. It may NEVER edit `channel/`.
- A `channel/` task may edit under `channel/src/` only. It may NEVER read the DB or import
  Prisma.
- `shared/types.ts` changes affect both services — call it out explicitly when proposing one.

---

## PART 7 — Environment variables

**crm:** `DATABASE_URL`, `CHANNEL_BASE_URL`, `LLM_API_KEY`, `ATTRIBUTION_WINDOW_HOURS=72`
**channel:** `CRM_BASE_URL`, `PORT`
**frontend:** `NEXT_PUBLIC_API_BASE_URL`
