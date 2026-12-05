<a id="readme-top"></a>

<div align="center">

<img src="public/brand/sagip-ai-logo.png" alt="SAGIP-AI logo" width="220">

# SAGIP-AI

**Smart AI for Geospatial Intelligence and Prediction**

Citizens report an emergency in under a minute. The AI makes a first assessment of what happened and how serious it is, then a real person makes the final call.

CPEPE362 Software Development 2 · Team CCRVibe 2.0 · Instructor: Rex A. Seadiño Jr.

![Stack](https://img.shields.io/badge/stack-Next.js%2016%20%2B%20TypeScript-black?logo=next.js&logoColor=white)
![Maps](https://img.shields.io/badge/maps-Leaflet%20%2B%20OpenStreetMap-0EA5E9)
![DB](https://img.shields.io/badge/db-Supabase%20%2B%20PostGIS-3FCF8E?logo=supabase&logoColor=white)
![AI](https://img.shields.io/badge/AI-local%20ONNX%20%2B%20Gemini%20free%20tier-4285F4?logo=onnx&logoColor=white)
![Deploy](https://img.shields.io/badge/deploy-Vercel%20(live)-000000?logo=vercel&logoColor=white)
![License](https://img.shields.io/badge/license-TBD-lightgrey)

Live app: **[sagip-ai-six.vercel.app](https://sagip-ai-six.vercel.app)** · Demo area: Cebu City (simulated data) · Focus: citizen emergency reporting and responder triage in the Philippines

**[For Reviewers](#for-reviewers)** · **[Quickstart](#collaborator-quickstart)** · **[Local Setup](#local-setup)** · **[Docs](#documentation-map)**

[Report Bug](https://github.com/helidastar/SAGIP-AI/issues/new?labels=bug) · [Request Feature](https://github.com/helidastar/SAGIP-AI/issues/new?labels=enhancement)

</div>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#the-problem">The problem</a></li>
    <li><a href="#what-sagip-ai-does">What SAGIP-AI does</a></li>
    <li><a href="#for-reviewers">For reviewers</a></li>
    <li><a href="#tech-stack">Tech stack</a></li>
    <li><a href="#team--ccrvibe-20">Team</a></li>
    <li><a href="#repository-structure">Repository structure</a></li>
    <li><a href="#collaborator-quickstart">Collaborator Quickstart</a></li>
    <li><a href="#local-setup">Local Setup</a></li>
    <li><a href="#features">Features</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#documentation-map">Documentation map</a></li>
    <li><a href="#core-data-model">Core data model</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

---

## The problem

Emergency reports arrive through scattered channels: phone calls, social media posts and word of mouth. Responders have no single, ranked view of what is happening and where, so they triage by hand, guess at severity, and the most urgent incident is not always the one handled first.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## What SAGIP-AI does

SAGIP-AI gives citizens one simple way to report an emergency (photo, short description, GPS) **without logging in**, and gives staff a ranked list and map of open incidents with a score breakdown. Every AI output is assistive: uncertain, urgent or suspicious reports always go to a human first, staff can correct any classification or override any score, and the AI never dispatches.

```
  citizen report  (photo + description + GPS, no login, 5 per IP per 10 min)
        |
        v
  POST /api/reports ──▶ Supabase  (Postgres + PostGIS, private photo bucket)
        |
        v
  AI chain:  own model ──▶ Gemini (fallback, second opinion if unsure) ──▶ keyword matcher
             (8 incident types · 4 severity levels · confidence · hoax flag)
        |
        v
  AI answer = draft + draft priority score (every report goes to review)
        |
        v
  review queue ──▶ staff confirm or correct   (check first: confidence < 0.70 ·
        |                                      high/critical · suspected hoax · keyword fallback)
        v
  confirmed priority score 0–100  ──▶  ranked list + map  ──▶  staff assign team, update status
  (severity, population,                              citizen tracks by code
   location risk, type)
```

| Users can… | How |
|---|---|
| Report an emergency without an account | Mobile-first form at `/` (`src/components/citizen/ReportForm.tsx`), per-IP rate limit in `src/lib/rate-limit.ts` |
| Track their report | Tracking code (`SGP-XXXXXX`) at `/track`, served by `GET /api/reports/track/{trackingCode}` |
| Get an AI classification | `src/lib/ai/chain.ts`: primary provider, one retry, fallback provider, then keyword matcher. Never throws |
| Have doubtful reports checked by a person | `needsReview()` in `src/lib/ai/review.ts` sends them to `/dashboard/review` |
| See incidents ranked with the reason | Deterministic formula in `src/lib/scoring/index.ts`; the dashboard shows each factor's contribution |
| Assign, update and override | Staff API under `src/app/api/incidents/[id]/` (assign, status, priority, reclassify), all written to `audit_logs` |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## For reviewers

**Start here:**

1. Read [docs/DOCUMENTATION.md](docs/DOCUMENTATION.md) sections 3 to 7: problem, user flow, core concepts and architecture.
2. Read the [AI log](docs/handoffs/ai-benchmarking.md) for how the AI was trained and tested.
3. Open the live app at [sagip-ai-six.vercel.app](https://sagip-ai-six.vercel.app) (simulated Cebu City data), or run it locally with the [Collaborator Quickstart](#collaborator-quickstart). The 8-minute demo flow is in [docs/demo-script.md](docs/demo-script.md).

**What we want you to notice:**

- **Honest by design.** The AI drafts; people decide. Every report goes to a person first, with the AI's type, severity and a draft priority score pre-filled. Four triggers (type or severity confidence below 0.70, high or critical severity, suspected hoax, keyword fallback) put a report at the top of the queue as "check first". A suspected hoax is flagged, never auto-rejected.
- **Explainable ranking.** The priority score is plain code, not an AI call: `100 × (0.45·severity + 0.25·population + 0.15·location risk + 0.15·type)`. The reason for each weight, with worked examples, is in [docs/priority-weights.md](docs/priority-weights.md).
- **Free tiers only.** Vercel Hobby, Supabase Free, our own ONNX model running on the server and the Gemini free tier as fallback. No billing account is linked.
- **Fails safe.** If the Gemini quota runs out or the model errors, the chain falls back to the keyword matcher and human review instead of failing the report.
- **Our own model.** An EfficientNet-B2 image classifier trained in free Colab predicts both the type and the severity of a report photo in about 137 ms. It is the primary provider, and Gemini gives a second opinion when it is unsure. Details in [docs/handoffs/ai-benchmarking.md](docs/handoffs/ai-benchmarking.md).

**Design limits:**

- The AI's answer is always a draft. A person confirms the type and severity of every report before it is acted on.
- A report needs GPS and an internet connection.
- Gemini's free tier allows 15 requests per minute. When it is busy, the chain uses the local model or the keyword matcher and sends the report to review.
- Area population and location risk use sample data for the Cebu City simulation.

| Question | Where it's answered |
|---|---|
| How was the AI trained and tested? | [docs/handoffs/ai-benchmarking.md](docs/handoffs/ai-benchmarking.md) · [docs/training-runs/2026-09-23/](docs/training-runs/2026-09-23/) · [DOCUMENTATION.md Appendix B](docs/DOCUMENTATION.md#appendix-b--ai-classification-benchmarking-plan) |
| How is the human kept in the loop? | [DOCUMENTATION.md §6.4–6.5](docs/DOCUMENTATION.md#64-ai-estimated-vs-confirmed-severity) |
| How is a report ranked? | [DOCUMENTATION.md §6.6–6.7](docs/DOCUMENTATION.md#66-priority-score) · [priority-weights.md](docs/priority-weights.md) · `src/lib/scoring/index.ts` |
| How is the data protected? | [DOCUMENTATION.md §9.3](docs/DOCUMENTATION.md#93-security-supabase-rls) (row-level security, private photo bucket) |
| What are the known risks and gaps? | [DOCUMENTATION.md §16](docs/DOCUMENTATION.md#16-known-issues-caveats--open-questions) |
| How was the model trained? | [training/README.md](training/README.md) |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Tech stack

| Area | Technology | Purpose |
|---|---|---|
| Frontend + API | Next.js 16 App Router, React 19, TypeScript | Citizen portal, staff dashboard and route handlers in one app |
| Styling | Tailwind CSS 4 + CSS modules | Citizen portal and staff dashboard, following the team Figma |
| Maps | Leaflet + OpenStreetMap tiles | Pin drop on the report form (`PinMap.tsx`) and the incident map on the dashboard |
| Database | Supabase Postgres + PostGIS | Reports, classifications, scores, areas; spatial queries |
| Auth & storage | Supabase Auth, Supabase Storage | Staff login (responder, admin); private `report-photos` bucket |
| AI (local) | Own EfficientNet-B2 model, `onnxruntime-node` + `sharp` | **Primary.** Free on-server type and severity for all 8 types. Model files are fetched from a private Supabase bucket at build time (`scripts/fetch-models.mjs`) |
| AI (cloud) | Gemini free tier via `@google/genai` | `gemini-3.1-flash-lite` fallback and second opinion for unsure local answers |
| AI (last resort) | Keyword matcher (`src/lib/ai/keyword.ts`) | Always answers with confidence 0, so the report goes to review |
| Ranking | Deterministic weighted formula | Explainable 0–100 priority score and P1–P4 bands |
| Deployment | Vercel Hobby + Supabase Free | Live at [sagip-ai-six.vercel.app](https://sagip-ai-six.vercel.app) |

Everything runs on free tiers; no billing account is linked.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Team — CCRVibe 2.0

| Avatar | Name | Role | Program | GitHub |
|---|---|---|---|---|
| <img src="https://github.com/helidastar.png?size=60" width="40" alt="Charity Ricabo avatar"> | Charity Ricabo | AI integration | BSCpE | [@helidastar](https://github.com/helidastar) |
| <img src="https://github.com/Beynsz.png?size=60" width="40" alt="John Vincent Fabroa avatar"> | John Vincent Fabroa | Backend | BSCpE | [@Beynsz](https://github.com/Beynsz) |
| <img src="https://github.com/Reignnnh04.png?size=60" width="40" alt="Reign Marie Hamo-ay avatar"> | Reign Marie Hamo-ay | Citizen portal | BSCpE | [@Reignnnh04](https://github.com/Reignnnh04) |
| <img src="https://github.com/mhiksNmatch.png?size=60" width="40" alt="Maria Mhikyla Jayno avatar"> | Maria Mhikyla Jayno | Admin dashboard | BSCpE | [@mhiksNmatch](https://github.com/mhiksNmatch) |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Repository structure

```
SAGIP-AI/
├── README.md            # You are here: overview, reviewer guide, setup.
├── .env.example         # Every environment variable, with defaults. Copy to .env.local.
├── src/
│   ├── app/
│   │   ├── (citizen)/   # Report (/), submitted (/submitted), track (/track). No login.
│   │   ├── (dashboard)/ # /dashboard list + map, incidents/[id], review, analytics, definitions.
│   │   ├── login/       # Staff login (admins also have /admin/login).
│   │   └── api/         # 17 route handlers: reports, incidents, review queue, analytics, auth, teams, areas.
│   ├── components/      # citizen/, dashboard/, auth/, ui/.
│   ├── lib/
│   │   ├── ai/          # Provider chain, Gemini/local/keyword classifiers, review rules.
│   │   ├── scoring/     # Deterministic priority score and bands.
│   │   ├── reports/     # Intake, classify, score and incident queries.
│   │   ├── supabase/    # Server and admin (service-role) clients.
│   │   └── constants.ts # Types, severities, statuses, thresholds, weights. Single source of truth.
│   └── types/           # Shared TypeScript types.
├── supabase/
│   └── migrations/      # 7 SQL migrations: schema, staff accounts, views, map/areas, locks, hoax flag, severity confidence.
├── scripts/             # seed, demo seed, make-admin, fetch-models, benchmark, dataset prep, training export, staff smoke test.
├── benchmark/           # Labeled-photo benchmark (dataset itself is git-ignored).
├── training/            # Colab notebook and guide for our own ONNX classifier.
├── models/              # Trained .onnx + labels.json (git-ignored; fetched from Supabase at build).
├── public/brand/        # Logo files (SVG and PNG).
├── tests/               # Unit tests (node:test), run with npm test.
└── docs/                # DOCUMENTATION.md, ONBOARDING.md, design notes, demo script.
    ├── handoffs/        # AI log (ai-benchmarking.md) and backend handoff.
    └── training-runs/   # Metrics and confusion matrix per training run.
```

One Next.js app holds both the pages and the API (a modular monolith), so there is one thing to deploy to Vercel. The database lives as SQL migrations under `supabase/`, and the AI tooling (benchmark, training) sits beside the app because it is run by hand, not deployed.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Collaborator Quickstart

The team shares one Supabase project, already migrated and seeded, so there is no backend to set up.

1. Ask Charity ([@helidastar](https://github.com/helidastar)) for access to the repo and the Supabase project (see [ONBOARDING.md](docs/ONBOARDING.md)).
2. Clone and install:

   ```bash
   git clone https://github.com/helidastar/SAGIP-AI.git
   cd SAGIP-AI
   npm install          # main has the final, presented build
   git checkout dev     # only when you are making changes
   ```

3. Copy `.env.example` to `.env.local`, fill in the Supabase values, and set `AI_PROVIDER=mock` so you don't use the shared free Gemini quota.
4. Run it:

   ```bash
   npm run dev   # http://localhost:3000
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Local Setup

### Prerequisites

- Node.js 20+ and npm
- Git
- A Supabase project with the `postgis` extension enabled
- *(optional)* Your own free Gemini key from [aistudio.google.com](https://aistudio.google.com), with no billing account linked
- The trained model files `sagip-classifier.onnx`, `sagip-classifier.onnx.data` and `labels.json` in `models/` (from the team Drive) for `AI_PROVIDER=local`, the team default. Copy all three together

### Environment variables

Everything is read from one file. Copy `.env.example` and fill in real values only on your machine or in the Vercel dashboard. Never commit secrets.

| File | Block | Used by |
|---|---|---|
| `.env.local` | `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Browser and server Supabase clients |
| `.env.local` | `SUPABASE_SERVICE_ROLE_KEY`, `DATABASE_URL`, `DIRECT_URL` | Server-only admin client, seed and admin scripts (secret) |
| `.env.local` | `AI_PROVIDER`, `AI_API_KEY`, `AI_MODEL`, `AI_TIMEOUT_MS` | Primary classifier (`local` by default, or `gemini`, `mock`) |
| `.env.local` | `AI_FALLBACK_PROVIDER`, `AI_FALLBACK_API_KEY`, `AI_FALLBACK_MODEL` | Fallback and second opinion (`gemini`, `gemini-3.1-flash-lite`) |
| `.env.local` | `CONFIDENCE_THRESHOLD` (default `0.7`), `AI_DAILY_BUDGET_USD` | Review trigger and daily spend cap |
| `.env.local` | `REPORT_RATE_LIMIT` (default `5`), `REPORT_RATE_WINDOW_MS` (default `600000`) | Per-IP limit on `POST /api/reports` |
| `.env.test.local` | `TEST_ADMIN_EMAIL`, `TEST_ADMIN_PASSWORD`, `TEST_RESPONDER_EMAIL`, `TEST_RESPONDER_PASSWORD` | `scripts/smoke-staff.mjs` only |

Gemini 3.x prices are in `src/lib/ai/normalize.ts`, so `AI_DAILY_BUDGET_USD` counts Gemini spend (the free tier bills $0).

### Database (Supabase)

1. Enable the `postgis` extension.
2. Run the files in `supabase/migrations/` in order (`0001_init.sql` to `0007_severity_confidence.sql`) in the SQL Editor or with the Supabase CLI. They create the tables, row-level security policies and the private `report-photos` bucket.
3. Load teams and Cebu City areas, then give a staff user a role:

   ```bash
   npm run seed
   npm run seed:demo   # simulated Cebu City reports (demo runs in simulation mode)
   npm run make-admin -- <email>
   ```

### Web app

```bash
npm run dev      # http://localhost:3000
npm run build
npm run start
npm run lint
```

| Page | URL | Account |
|---|---|---|
| Report an incident | `/` | none |
| Confirmation | `/submitted?code=SGP-XXXXXX` | none |
| Track a report | `/track` | none |
| Staff login | `/login` | staff |
| Ranked list and map | `/dashboard` | staff |
| Incident detail | `/dashboard/incidents/<id>` | staff |
| Review queue | `/dashboard/review` | staff |
| Analytics | `/dashboard/analytics` | staff |
| Definitions | `/dashboard/definitions` | staff |

### AI tooling

```bash
npm run benchmark -- --dry-run              # check the labeled benchmark photos (free)
npm run dataset:prepare -- --dry-run        # check training photos before building the dataset
npm run export:training-data -- --dry-run   # preview reviewed reports as new training data
```

See [benchmark/README.md](benchmark/README.md) and [training/README.md](training/README.md).

### Tests

```bash
npm test             # unit tests (scoring, AI chain, API inputs, analytics, severity labels, safety tips, demo data)
npm run smoke:staff  # staff API smoke test against a running npm run dev
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Features

- Citizen report, submitted and tracking pages, with safety tips for each emergency type
- Staff login, ranked incident list and map, incident detail and review queue
- AI chain: our own image model first, Gemini as a second opinion, a keyword matcher as the last fallback
- Every report goes to a person first, with the AI's answer and a draft priority score pre-filled
- Four "check first" triggers for low confidence, high severity, suspected hoaxes and keyword fallback
- Plain-code priority score with a per-factor breakdown ([priority-weights.md](docs/priority-weights.md))
- Severity confidence shown in the review queue and incident detail
- Analytics page, definitions page and a full audit log of staff actions
- Team logo on every page and as the favicon
- Live on Vercel at [sagip-ai-six.vercel.app](https://sagip-ai-six.vercel.app)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contributing

`main` holds the final build, presented to the instructor on 2026-11-23. Work goes from a team branch into `dev`, then into `main` through pull requests. `main` is protected and needs one approval. We only use these branches: `dev`, `feat/backend`, `feat/AI`, `UI/admin` and `UI/citizen`.

1. Update your team branch from `dev` (for example `git checkout UI/admin && git merge dev`)
2. Commit with a one-line message in the form `type(scope): what changed` (e.g. `feat(ai): add local onnx classifier provider`)
3. Check your work (`npm run build`, `npm run lint` and `npm test`)
4. Push the branch (`git push origin UI/admin`)
5. Open a pull request into `dev`

### Top contributors:

<a href="https://github.com/helidastar/SAGIP-AI/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=helidastar/SAGIP-AI" alt="contrib.rocks image" />
</a>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Documentation map

| Doc | What's inside |
|---|---|
| [docs/DOCUMENTATION.md](docs/DOCUMENTATION.md) | Full project documentation: scope, user flow, architecture, data model, API, setup, risks, schedule. |
| [docs/ONBOARDING.md](docs/ONBOARDING.md) | Team access, setup, `.env.local`, staff accounts and how we work. |
| [docs/priority-weights.md](docs/priority-weights.md) | Why each priority weight is what it is, with worked examples and rejected alternatives. |
| [docs/handoffs/ai-benchmarking.md](docs/handoffs/ai-benchmarking.md) | AI status, benchmark results, live test log and open AI issues. |
| [docs/demo-script.md](docs/demo-script.md) | The final demo flow, the numbers to say and the limits to state. |
| [docs/handoffs/backend-handoff.md](docs/handoffs/backend-handoff.md) | Backend endpoints, tables and open items. |
| [docs/training-runs/2026-09-23/](docs/training-runs/2026-09-23/) | Training run metrics, labels and confusion matrix. |
| [benchmark/README.md](benchmark/README.md) | How to build and run the labeled-photo benchmark. |
| [training/README.md](training/README.md) | Photo sources (with CC BY credits), and how to train the local model. |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Core data model

`reports` · `classifications` · `reviews` · `priority_scores` · `assignments` · `teams` · `profiles` · `areas` · `audit_logs`

A report moves through 7 statuses: `received`, `pending_review`, `classified`, `assigned`, `in_progress`, `resolved`, `rejected`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Acknowledgments

* Public disaster photo datasets used to train our classifier, listed with their licenses in [training/README.md](training/README.md)
* [Google AI Studio](https://aistudio.google.com) for the Gemini free tier
* [Supabase](https://supabase.com) and [Vercel](https://vercel.com) free tiers
* [ONNX Runtime](https://onnxruntime.ai) and [sharp](https://sharp.pixelplumbing.com)
* [Leaflet](https://leafletjs.com) and [OpenStreetMap](https://www.openstreetmap.org) for the maps
* [Img Shields](https://shields.io)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<div align="center">

**SAGIP-AI** — the AI assists; a person always decides.

Built for CCRVIBE 2.0 · License: TODO

</div>
