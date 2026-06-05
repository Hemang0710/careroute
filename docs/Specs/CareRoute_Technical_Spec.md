# CareRoute — Technical Specification

> This is the **source of truth** for the build. In spec-driven development you
> keep this accurate and let the code follow it; if code and spec disagree, you
> fix the code. Feed this file (plus the PRD) into Claude Code as context.
>
> It maps to features F1–F5 defined in the PRD.

---

## 1. Tech stack

| Layer | Choice | Why |
|---|---|---|
| Framework | Next.js (App Router) | One project serves both UI and API routes |
| Language | TypeScript | Type safety; works best with AI tools |
| AI | Claude (Sonnet) via Vercel AI SDK 6 | Agent loop, tools, structured output, human-in-the-loop |
| Database | Supabase (Postgres) | Managed Postgres with pgvector built in |
| Vectors | pgvector | Semantic specialty matching (F3) |
| ORM | Drizzle ORM | Type-safe DB queries in TypeScript |
| Hosting | Vercel (app) + Supabase (db) | Simple deploy |
| Validation | Zod | Defines + validates the structured output |

---

## 2. Data model

> Tables and key fields. (Detailed ERD can be generated separately.)

**specialties**
- `id` (uuid, pk)
- `name` (text) — e.g. "Orthopedics"
- `description` (text) — plain-language description used for matching

**specialty_embeddings**
- `specialty_id` (uuid, fk -> specialties)
- `embedding` (vector) — embedding of the specialty description (for F3)

**clinics**
- `id` (uuid, pk)
- `name` (text)
- `region` (text)
- `specialty_id` (uuid, fk -> specialties)
- `current_wait_weeks` (int) — seeded data, used to rank (F4)
- `accepting` (boolean)

**checklist_items**
- `id` (uuid, pk)
- `specialty_id` (uuid, fk -> specialties)
- `label` (text) — e.g. "Recent X-ray attached"
- `required` (boolean)

**referrals**
- `id` (uuid, pk)
- `patient_ref` (text) — synthetic id, never real PHI
- `referring_gp` (text)
- `raw_text` (text) — what the GP typed (F1 input)
- `structured` (jsonb) — agent output (F1)
- `target_specialty_id` (uuid, fk, nullable) — set by F3
- `missing_items` (jsonb) — set by F2
- `recommended_clinic_id` (uuid, fk, nullable) — set by F4
- `status` (enum: `draft` | `incomplete` | `ready` | `routed`)
- `created_at` (timestamp)

---

## 3. AI agent design

> The agent is Claude given a set of tools. It decides which to call. The SDK runs
> the loop. The final routing step requires human approval.

**Structured output schema (Zod) — used by F1**
```ts
const ReferralSchema = z.object({
  reason: z.string(),                 // chief complaint, plain language
  bodyArea: z.string(),               // e.g. "left knee"
  relevantHistory: z.array(z.string()),
  attachmentsMentioned: z.array(z.string()), // e.g. ["X-ray", "blood work"]
  suggestedSpecialty: z.string(),     // agent's first guess
});
```

**Tools**
- `structureReferral(rawText) -> ReferralSchema` — F1.
- `matchSpecialty(structured) -> { specialtyId, confidence }` — F3. Embeds the
  referral reason and runs a pgvector similarity search over `specialty_embeddings`.
- `checkCompleteness(structured, specialtyId) -> { missing: string[] }` — F2.
  Compares against `checklist_items` where `required = true`.
- `findFastestClinic(specialtyId, region) -> { clinicId, waitWeeks }[]` — F4.
  Queries `clinics`, filters by `accepting = true`, orders by `current_wait_weeks`.

**Human-in-the-loop**
- `findFastestClinic` only *recommends*. Setting `status = routed` happens **only**
  after the coordinator clicks Approve (use the SDK `needsApproval` pattern or a
  separate approve endpoint). The AI never routes on its own.

---

## 4. API endpoints (Next.js route handlers)

| Method | Path | Purpose | Feature |
|---|---|---|---|
| POST | `/api/referrals` | Create referral, run agent (structure → match → completeness), save draft | F1–F3 |
| GET | `/api/referrals` | List referrals for the dashboard | F5 |
| GET | `/api/referrals/[id]` | Single referral detail | F5 |
| POST | `/api/referrals/[id]/route` | Coordinator approves and routes (human-in-the-loop) | F4 |
| GET | `/api/clinics` | Clinic list for display | F4/F5 |

---

## 5. Acceptance criteria

> Written as Given / When / Then so you (or the AI) can turn each into a test.

**F1 — Submit & structure**
- Given a free-text referral, When submitted, Then the response contains a
  `structured` object matching `ReferralSchema` and `status` is set.

**F2 — Completeness check**
- Given a referral missing a required checklist item, When processed, Then
  `missing_items` lists that item and `status = incomplete`.
- Given a complete referral, Then `missing_items` is empty and `status = ready`.

**F3 — Specialty matching**
- Given "ongoing knee instability and pain", When matched, Then
  `target_specialty_id` resolves to Orthopedics with confidence above threshold.

**F4 — Smart routing**
- Given a `ready` referral, When the coordinator views it, Then a recommended
  clinic is shown and it has the lowest `current_wait_weeks` among accepting
  clinics for that specialty/region.
- Given the coordinator clicks Approve, Then `status = routed` and
  `recommended_clinic_id` is saved.

**F5 — Dashboard**
- Given referrals exist, When the dashboard loads, Then each shows its status and
  ready ones expose an Approve action.

---

## 6. Non-functional requirements

- **Safety:** No clinical decision-making. Completeness = presence of items only.
- **Privacy:** Synthetic data only; no PHI; no external EHR calls.
- **Observability:** Log each agent tool call and its result (helps debugging and
  is a good portfolio talking point).
- **Errors:** If the agent fails to produce valid structured output, save the
  referral as `draft` and surface the raw text — never crash.

---

## 7. Build order (vertical slices)

> Build one full feature end-to-end before starting the next.

1. Project setup: Next.js + Supabase + Drizzle, seed `specialties` and `clinics`.
2. F1: form -> POST `/api/referrals` -> agent structures -> save -> show result.
3. F3: add `matchSpecialty` + pgvector embeddings + seed embeddings.
4. F2: add checklist items + `checkCompleteness`.
5. F4 + F5: dashboard, ranking, Approve endpoint (human-in-the-loop).
6. Polish: logging, error states, README explaining the synthetic-data design.
