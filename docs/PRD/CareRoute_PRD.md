# CareRoute — Product Requirements Document (PRD)

> A PRD is the "what and why" of a product. It is written before any code so
> everyone (in your case: you, and the AI tools you delegate to) builds the same
> thing. Each section below has a short note explaining why it exists.

---

## 1. Overview

> *Why this section: the one-paragraph pitch. If someone reads only this, they
> should understand the product.*

CareRoute is a clinic-facing web tool that helps a family doctor's referral reach
the right specialist faster. When a doctor submits a referral, an AI agent reads
the (often messy, free-text) note, structures it, checks it is complete against
the receiving clinic's requirements, and recommends the clinic with the shortest
wait. A human always approves before the referral is routed.

This is a **portfolio / demonstration project** built on **synthetic data**. It is
not a clinical product and makes no medical decisions.

---

## 2. Problem

> *Why this section: a product exists to solve a real problem. State it with evidence.*

In Canada the median wait from GP referral to treatment is about 28.6 weeks. A large
part of the first half of that wait — roughly 15.3 weeks from referral to first
specialist visit — is **administrative**, not medical:

- Referrals are often faxed or sent as unstructured text.
- They frequently arrive **incomplete** (missing a required scan or detail), get
  bounced back, and are re-sent — losing weeks.
- Each specialist keeps a **separate** waitlist, so patients are not routed to
  whoever is available soonest.

CareRoute attacks this administrative waste.

---

## 3. Goals and non-goals

> *Why this section: scope control. Saying what you will NOT do is as important as
> what you will. It stops the project from growing forever.*

**Goals (v1 / MVP)**
- Turn a free-text referral into clean, structured data.
- Flag missing information before the referral is sent.
- Recommend the shortest-wait clinic for the matched specialty and region.
- Give a coordinator a dashboard to review and approve routing.

**Non-goals (explicitly out of scope)**
- No clinical triage or urgency decisions — the tool assists humans, it does not
  decide who is sick.
- No real patient data (PHI) and no EHR/EMR integration (e.g. Epic, Ocean).
- No appointment booking, billing, or messaging to patients.

---

## 4. Users (personas)

> *Why this section: features should serve specific people, not a vague "user".*

- **Referring GP** — submits a referral, wants it accepted the first time without
  back-and-forth.
- **Intake coordinator** — reviews incoming referrals, confirms the routing
  recommendation, and approves. This is the human-in-the-loop.

---

## 5. Core features (MVP)

> *Why this section: the concrete list of what you will build. Numbered so the
> technical spec and tasks can reference them (F1, F2, ...).*

- **F1 — Submit & structure.** A form accepts a free-text referral; the agent
  returns it as structured fields (reason, body area, relevant history,
  attachments mentioned).
- **F2 — Completeness check.** The agent compares the structured referral against
  the receiving clinic's checklist and lists any missing required items.
- **F3 — Specialty matching.** The agent semantically matches the referral to the
  correct specialty (e.g. "ongoing knee instability" -> Orthopedics) using vector
  search.
- **F4 — Smart routing.** For the matched specialty and region, the system ranks
  clinics by current wait time and recommends the fastest.
- **F5 — Coordinator dashboard.** A list of referrals with status (draft /
  incomplete / ready / routed) and an Approve action.

---

## 6. Success metrics

> *Why this section: how you'll know it works. For a demo, these are quality
> measures you can show, not business KPIs.*

- % of test referrals correctly structured into the schema.
- % of intentionally-incomplete referrals where the missing item is caught.
- % of referrals matched to the correct specialty.
- Time from "submit" to "ready to route" (should feel near-instant in the demo).

---

## 7. Constraints and assumptions

> *Why this section: the boundaries you're building inside. Writing these down
> prevents wrong assumptions later.*

- **Synthetic data only.** All clinics, specialties, and patients are fictional.
  Real Canadian health data is governed by PHIPA/PIPEDA and is out of scope.
- Single language (English) for v1.
- The "current wait time" per clinic is seeded/manual data, not a live feed.
- One region's worth of clinics is enough to demonstrate routing.

---

## 8. Future ideas (not now)

> *Why this section: a place to park good ideas so they don't derail the MVP.*

- No-show slot auto-fill (offer a cancelled MRI slot to the next eligible person).
- Patient-facing status ("you are #14 in the queue, est. 9 weeks").
- Multi-region routing and a map view.

---

## 9. Glossary

- **Referral** — a request from a GP for a patient to see a specialist.
- **Central intake** — one shared waitlist that routes patients to the soonest
  available provider (the real-world idea CareRoute mimics).
- **Human-in-the-loop** — the AI proposes; a person must approve before any action.
- **PHI** — Personal Health Information (real patient data — we do not use it).
