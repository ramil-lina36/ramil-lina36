# Ramil A. Lina — Senior Automation & Agentic Engineer

I build LLM agents that do real work with a human approving the result, and I run the platform under them.

**Portfolio, live demos and resume:** https://ramil-lina.vercel.app · **Resume (PDF):** https://ramil-lina.vercel.app/resume.pdf

Automation and agentic engineer with 16+ years, about ten of them in freight audit and logistics data at Trax Technologies, CT Global Freight Verification and Data2Logistics, then e-commerce and marketing platforms. I take LLM agents from prototype to production: the Python services and MCP servers they call tools through, the multi-tenant platform that keeps each client's data separate, Docker-based deployment with CI/CD, and the SQL reporting on top where the totals have to be exact.

Currently shipping agentic marketing workflows at [yorCMO](https://yorcmo.com) and internal tooling at Unicorn Egg. Open to senior agentic and AI platform roles. Remote, with US Eastern overlap.

## Live demos

| Project | What it is | Where |
|---|---|---|
| Freight Invoice Audit | Upload an X12 210 freight invoice: it is parsed, every charge is priced from the carrier contract, and each exception cites its clause and waits for a person to approve it. The same audit is served to agents over MCP | [Live](https://ramil-lina.vercel.app/freight/audit) |
| Freight Dashboard | Freight-audit reporting over 3,000 invoice lines; a check recomputes every number on the page from the source rows, to the cent | [Live](https://ramil-lina.vercel.app/freight) |
| Agent evals | A production prompt scored against 49 hand-labelled items on two models: accuracy, correction rate, latency, cost | [Live](https://ramil-lina.vercel.app/evals) |
| Company Intel | Paste a company URL; the site crawls it live, indexes it and answers five questions with numbered citations | [Live](https://ramil-lina.vercel.app/company-intel) |
| Engineering Intelligence Hub | Developer RAG over a monorepo: READMEs, code by symbol, architecture diagrams, incident postmortems; answers cite file and line | [Live](https://ramil-lina.vercel.app/eng-hub) |
| Fitness Meal Plans | Macro-tracked meal plans with per-customer swaps, group ordering and a pricing engine; Playwright tests in CI, OIDC admin | [Live](https://ramil-lina.vercel.app/fitmeal) |
| TruckOps MVP | Driver scores and tiers; post a load and the LLM ranks the top 3 drivers with reasoning | [Live](https://truckops-mvp.vercel.app) |
| Dental clinic system | Live for a clinic: patients, appointments, billing with installments; offline-capable, Supabase behind it | [Live](https://dental-clinic-app-kappa-seven.vercel.app) |
| Job Radar | Parses the HN "Who is hiring?" thread into structured postings, scored for fit on a daily cron | [Live](https://ramil-lina.vercel.app/job-radar) |
| HN Pulse | Daily Hacker News snapshot classified by an LLM, refreshed by cron | [Live](https://ramil-lina.vercel.app/hn-pulse) |
| Voice Agent | Browser voice chat on the Web Speech API with Groq behind an edge function | [Live](https://ramil-lina.vercel.app/voice-agent) |
| KHAITO | EDI translator in Rust (Axum, tokio, SQLx): X12 210, 214, 810 and 856 normalized into typed records behind an HTTP API | Private |

Reference implementations (workflow-to-agent migration, an LLM PR reviewer as a GitHub Action, cited RAG in ~150 lines, Playwright scraping with LLM enrichment) are written up on the [portfolio site](https://ramil-lina.vercel.app).

## Frameworks I authored (open source)

- [**Bao**](https://github.com/ramil-lina36/bao-framework) — Python web framework built for AI agents to operate: every command scriptable and its result checkable. On PyPI as [`bao-framework`](https://pypi.org/project/bao-framework/).
- [**Pating**](https://pypi.org/project/pating/) — pure-Python `.paw` templating engine (Jinja2-class templating plus Alpine- and HTMX-style directives).
- [**Pawikan**](https://github.com/ramil-lina36/pawikan) — TypeScript compiler for the same `.paw` syntax: compile-time reactivity, no virtual DOM, SSR, 5.6 KB runtime.

## How I build

- **Agents whose output is checked, not trusted.** A ticket-to-pull-request pipeline: triage writes a numbered acceptance checklist, the implement agent works on a branch, an acceptance check with a clean context scores the diff, then an AI test and human UAT. The agent never pushes to main.
- **Multi-tenant by construction.** Postgres row-level security as the second line of defence, per-org secrets, 60-second purpose-bound JWTs between services, audit logs.
- **Containerized to build, test and scale.** Docker Compose stacks on DigitalOcean with production and test side by side, health checks, CI gates on every pull request, Trivy CVE and secret scanning.
- **Reports where the totals must be exact.** Exact-total tests against the source, version diffs that separate data defects from formatting, scheduled management reports.

## Stack

- **Agentic systems:** Anthropic API (tool use), OpenAI API, MCP servers and clients, tool-calling loops, human approval points, RAG (chunking, BM25 and vector retrieval, query rewrite and rerank, cited answers, retrieval evals), hand-labelled evals, run tracing with token and cost counts
- **Languages and frameworks:** Python, TypeScript, JavaScript, Rust, C#.NET, SQL; FastAPI, Vue 3, Next.js, Laravel, Axum
- **Data and reporting:** BigQuery, PostgreSQL, MSSQL, Supabase, SQLite; ETL/ELT, reconciliation, Power BI, Qlik
- **DevOps and security:** Docker, DigitalOcean, Vercel, Supabase Edge Functions, GitHub Actions, Trivy, multi-tenant isolation (Postgres RLS), OIDC with PKCE, JWT
- **Integrations:** Oracle NetSuite (certified), HubSpot (certified), GoHighLevel, SAP, Dynamics 365, EDI X12 and EDIFACT, SPS Commerce, Shopify, Stripe, Xero
- **Orchestrators:** n8n, Make, Zapier, Shopify Flow, Power Automate

## Reach me

- ramil.lina360@gmail.com
- +63 917 779 9782
- Cebu City, Philippines
