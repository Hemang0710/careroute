# CareRoute

**AI-powered smart referral routing for Canadian healthcare**

CareRoute is a clinic-facing tool that helps family doctors' referrals reach the
right specialist faster. When a GP submits a referral, an AI agent reads the
free-text note, structures it into clean data, checks it against the receiving
clinic's requirements, and recommends the clinic with the shortest current wait —
all before a human coordinator reviews and approves the routing.

> **Note:** This is a portfolio/demonstration project built entirely on synthetic
> data. It makes no clinical decisions and processes no real patient information.

---

## The problem

In Canada, the median wait from GP referral to treatment is ~28.6 weeks. A major
portion of the first 15.3-week segment (referral to specialist) is administrative
waste: incomplete referrals bouncing back and forth, and fragmented waitlists that
don't route patients to the soonest-available provider.

CareRoute demonstrates how an AI-native approach to central intake could reduce
that friction.

---

## Features

- **Referral structuring (F1)** — Accepts free-text referral notes and returns
  clean, structured data (reason, body area, history, attachments mentioned).
- **Completeness check (F2)** — Compares the structured referral against a
  configurable checklist of required information per specialty.
- **Semantic specialty matching (F3)** — Uses vector similarity search to match
  a referral to the correct specialty, even when wording varies.
- **Smart routing (F4)** — Ranks accepting clinics by wait time and region,
  recommending the fastest path.
- **Coordinator dashboard (F5)** — Lists referrals by status with a one-click
  Approve action (human-in-the-loop).

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend + API | [Next.js](https://nextjs.org/) (App Router, TypeScript) |
| AI agent | [Claude](https://docs.anthropic.com/) via [Vercel AI SDK 6](https://sdk.vercel.ai/) |
| Database | [Supabase](https://supabase.com/) (Postgres) |
| Vector search | [pgvector](https://github.com/pgvector/pgvector) (via Supabase) |
| ORM | [Drizzle ORM](https://orm.drizzle.team/) |
| Validation | [Zod](https://zod.dev/) |
| Hosting | [Vercel](https://vercel.com/) (app) · Supabase (database) |

---

## Architecture

```
┌──────────────┐   ┌────────────────────┐
│ Referring GP │   │ Intake coordinator │
└──────┬───────┘   └────────┬───────────┘
       │                    │
       ▼                    ▼
┌──────────────────────────────────────┐
│         Next.js app (Vercel)         │
│       Pages + API route handlers     │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│     AI agent · Claude via AI SDK     │
│  structureReferral · matchSpecialty  │
│  checkCompleteness · findFastest     │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│       Supabase + pgvector            │
│  clinics · specialties · referrals   │
│  checklist_items · embeddings        │
└──────────────────────────────────────┘
```

---

## Getting started

### Prerequisites

- Node.js 20+
- A [Supabase](https://supabase.com/) project (free tier works)
- An [Anthropic API key](https://console.anthropic.com/)
- A [Vercel](https://vercel.com/) account (for deployment; optional for local dev)

### Local setup

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/careroute.git
cd careroute

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env.local
# Then fill in your Supabase URL, anon key, and Anthropic API key

# 4. Run database migrations
npx drizzle-kit push

# 5. Seed the database with synthetic clinics and specialties
npm run seed

# 6. Start the dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

---

## Project structure

```
careroute/
├── docs/
│   ├── PRD.md                  # Product requirements
│   └── TECHNICAL_SPEC.md       # Technical spec (source of truth)
├── src/
│   ├── app/                    # Next.js App Router pages + layouts
│   │   ├── api/                # API route handlers
│   │   │   ├── referrals/      # POST, GET, [id]/route
│   │   │   └── clinics/        # GET
│   │   ├── dashboard/          # Coordinator dashboard (F5)
│   │   └── submit/             # GP referral form (F1)
│   ├── agents/                 # AI agent definition + tools
│   ├── db/                     # Drizzle schema + migrations
│   │   ├── schema.ts           # Table definitions
│   │   └── seed.ts             # Synthetic data seeder
│   ├── lib/                    # Shared utilities
│   └── components/             # React components
├── .env.example
├── drizzle.config.ts
├── package.json
├── CLAUDE.md                   # Claude Code project memory
└── README.md
```

---

## Development approach

This project follows **spec-driven development (SDD)** — the technical spec is
written before code, and serves as the source of truth throughout the build.
Features are built as vertical slices (one end-to-end feature at a time) using
AI-assisted development via Claude Code.

See `docs/PRD.md` and `docs/TECHNICAL_SPEC.md` for full specifications.

---

## Disclaimer

CareRoute is a **demonstration project** for portfolio purposes. It uses entirely
synthetic data and is not intended for clinical use. It does not:

- Make clinical triage or urgency decisions
- Process real patient health information (PHI)
- Integrate with electronic health record (EHR) systems
- Comply with healthcare data regulations (PHIPA/PIPEDA) beyond using no real data

The AI agent assists administrative staff — it never replaces clinical judgment.

---

## License

MIT
