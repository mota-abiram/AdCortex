# AdCortex (AdPilot)

An ad management platform for a marketing agency. It analyses Meta Ads and Google Ads accounts against the agency's standard operating procedures, recommends actions with reasons, and can carry out approved changes on the ad platforms.

## What it does

- **Multi-client dashboard** for campaigns, ad sets, keywords, audiences, creatives and breakdowns.
- **Audit and scoring:** rule-based SOP checks, health scores and benchmarks.
- **Recommendations:** problem detection, root-cause tracing and ranked solutions, marked auto-execute, manual or reject.
- **Command center:** natural-language commands turned into actions.
- **Execution:** apply changes to Meta and Google, with an execution log and before-and-after outcome tracking.
- **Google Ads tools:** search terms, quality score, bidding, restructuring and negative keywords.
- **Creative tools:** creative hub, creative calendar and AI image generation.
- **Users and access:** login, roles and client assignments.

## Tech stack

| Layer | Used |
|---|---|
| Frontend | React 18, TypeScript, Vite 7, Tailwind CSS 3, shadcn/ui, TanStack Query, Wouter, Recharts |
| Server | Node.js, Express 5, Passport, node-cron |
| Database | PostgreSQL with Drizzle ORM |
| Analysis agents | Python (google-ads, facebook-business, pandas) |
| AI | Anthropic Claude, Google Gemini, Groq (Llama) |
| Deployment | Docker, GitHub Actions daily data refresh |

## How it fits together

1. Python agents in `ads_agent/` pull and analyse ad account data.
2. The Express server in `adpilot/server/` schedules syncs, scores the results and builds recommendations.
3. The React app in `adpilot/client/` shows them and sends approved actions back.

## Project layout

```
ads_agent/       Python Meta and Google Ads agents and scoring engines
adpilot/client/  React app
adpilot/server/  API, SOP engine, intelligence and execution layers
adpilot/shared/  database schema
docs/            SOPs and research notes
```

## Running locally

Requires Node.js 20, Python 3.11 and PostgreSQL.

```sh
pip install -r ads_agent/requirements.txt
cd adpilot
npm install
npm run db:push
npm run dev      # the script uses Windows syntax
```

On macOS or Linux, run `NODE_ENV=development npx tsx watch server/index.ts` in place of `npm run dev`.

Main settings (in `adpilot/.env`): `DATABASE_URL`, `SESSION_SECRET`, `ANTHROPIC_API_KEY`, the `GOOGLE_*` ad credentials and `META_ACCESS_TOKEN`. Never commit real values.
