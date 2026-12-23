# Hermes Agent MVP

**Project owner:** Ahmed MO Kireldin  
**Website:** [Ahmedmokireldin.online](https://Ahmedmokireldin.online)

## 📞 Official contact

- Phone: `+201012025650`
- Phone: `+201006334062`
- Email: [Ahmedmokireldin.online@gmail.com](mailto:Ahmedmokireldin.online@gmail.com)

These contact details identify the project owner and are included at the owner's request.

Hermes Agent is a self-hosted multi-agent AI platform. It routes each task to a specialist, provides controlled tools and reusable skills, evaluates outputs with a critic, and prepares safe self-improvement workflows. It supports local Mock execution, Ollama model serving, Redis/Postgres through Docker Compose, and open-weight model profiles.

> Hermes Agent is an independent project owned by **Ahmed MO Kireldin**. Third-party model weights, names, trademarks, and licenses remain with their respective owners.

> This MVP must not be exposed directly to the public internet without a reverse proxy, TLS, authentication, rate limiting, SSRF hardening, and stronger sandbox isolation.

## Watch it

[![The Hermes agent console in motion](docs/ui/00-console-en.png)](docs/media/hermes-console-en.mp4)

**English, 2:26:** [play](docs/media/hermes-console-en.mp4) · **Arabic, 2:22:** [play](docs/media/hermes-console-ar.mp4) · [working prototype](https://ahmedmokireldinonline.github.io/hermes-agent/prototype/) · [showcase page](https://ahmedmokireldinonline.github.io/hermes-agent/showcase/)

Both cuts are recorded from the live prototype with narration: the problem, three examples of work it takes off a team, what it saves, the four sectors, and installation in person. Scene table and scripts: [docs/VIDEO.md](docs/VIDEO.md).

## Interface design

The interface proposal in [docs/UI_PROPOSAL.md](docs/UI_PROPOSAL.md) shows the screens Hermes should have as this roadmap lands: an operations console for runs, agents, workflows, tools, approvals and cost, in English and in Arabic with a fully mirrored right to left layout.

| Screen | English | Arabic |
|---|---|---|
| Agent console (current) | [view](docs/ui/00-console-en.png) | [view](docs/ui/00-console-ar.png) |
| Overview | [view](docs/ui/01-overview-en.png) | [view](docs/ui/09-overview-ar.png) |
| New task | [view](docs/ui/02-new-task-en.png) | — |
| Run timeline | [view](docs/ui/03-run-timeline-en.png) | [view](docs/ui/10-run-timeline-ar.png) |
| Agents and routing | [view](docs/ui/04-agents-routing-en.png) | — |
| Workflows | [view](docs/ui/05-workflows-en.png) | — |
| Tools and approvals | [view](docs/ui/06-tools-approvals-en.png) | — |
| Models and cost | [view](docs/ui/07-models-cost-en.png) | — |
| Settings | [view](docs/ui/08-settings-en.png) | — |

![The agent console](docs/ui/00-console-en.png)

The workflow canvas in that proposal is the open-source React Flow editor a build would use, and the tools screen keeps code execution visibly blocked with its reason until a real sandbox exists. Those screens are a design proposal, not the current build: the dashboard that ships today is the lightweight one served at `/dashboard/`.

## Agent console: prototype, showcase and demo

The console design is not only screens. A working prototype of it runs in the browser:

- **Prototype:** <https://ahmedmokireldinonline.github.io/hermes-agent/prototype/> — four agents at once, each with its own browser, its own steps and its own cost; approvals as a switch; instant stop per agent and for all; a daily spend ceiling; English and Arabic with a full right-to-left layout. Mock data, no backend, nothing is sent.
- **Showcase page:** <https://ahmedmokireldinonline.github.io/hermes-agent/showcase/> — the one-page, bilingual summary of what Hermes does and what it offers to enterprises, companies, educational institutions and shipping companies.
- **Presenter cuts (with voiceover):** [English, 2:26](https://github.com/ahmedmokireldinonline/hermes-agent/releases/download/presenter-demo-v1/hermes-console-en.mp4) · [Arabic, 2:22](https://github.com/ahmedmokireldinonline/hermes-agent/releases/download/presenter-demo-v1/hermes-console-ar.mp4) — the same footage with narration: the problem, what Hermes is, three examples of work it takes off a team, what it saves, the four sectors, and installation in person. Scene table, both scripts and how to swap the narration: [docs/VIDEO.md](docs/VIDEO.md).
- **Demo video (26 seconds):** [hermes-console-demo.mp4](https://github.com/ahmedmokireldinonline/hermes-agent/releases/download/console-demo-v1/hermes-console-demo.mp4) — recorded from the live prototype: agents launched together, a write stopping at the approval gate, approvals switched off for the private build, the Arabic layout, and take-over of an agent's browser.
- **Specification:** [docs/SPEC.md](docs/SPEC.md) — written from the prototype, with anything not yet built marked as planned.

## Components

- FastAPI: `POST /tasks`, `GET /tasks/{id}`, `GET /health`
- Async SQLAlchemy: SQLite locally or PostgreSQL through Docker
- Redis queue: optional locally and enabled in Compose
- Router / Executor / Critic: Mock by default or Ollama-backed
- Restricted tools: workspace files, Python timeout, public-only HTTP, webhook allowlist
- Independent Worker when `QUEUE_MODE=redis`
- Model profiles: `lite`, `balanced`, and `quality`
- Documented internal agent handoff contracts and permission boundaries
- External skill importer for GitHub, GitLab, Hugging Face, and explicitly allowlisted HTTPS sources

## Quick local start

```bash
cd hermes-agent
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.api:app --reload --port 8000
```

The default local mode executes tasks inline with `MOCK_LLM=true`, so Ollama and Redis are not required.

```bash
curl http://localhost:8000/health
curl -X POST http://localhost:8000/tasks \
  -H 'Content-Type: application/json' \
  -d '{"input":"Calculate the occupancy rate for 18 booked nights out of 30"}'
```

If `API_KEYS` is configured, send `X-API-Key` with requests.

## Docker Compose

```bash
cp .env.example .env
docker compose up --build
```

Submit a task:

```bash
curl -X POST http://localhost:8000/tasks \
  -H 'Content-Type: application/json' \
  -d '{"input":"Draft a customer update about this week\'s bookings", "idempotency_key":"booking-001"}'
```

The API returns a task with `queued` status. Poll `GET /tasks/{id}` until it becomes `succeeded`.

## 🧠 Open model fleet

The `config/models.open.yaml` file defines the initial profiles:

| Profile | Intended use | Main models |
|---|---|---|
| `lite` | One machine or limited memory | Qwen3 4B/8B, Qwen Coder 7B, Granite 8B |
| `balanced` | Medium GPU server | Qwen3 14B, DeepSeek-R1 Distill 14B, Mistral Small 3.1 24B |
| `quality` | Strong GPU or multiple servers | Qwen3 32B, DeepSeek-R1 Distill 32B, Qwen Coder 32B |

Pull the selected models through Ollama:

```bash
PROFILE=lite ./scripts-pull-models.sh
```

Review licenses before commercial use or redistribution. Open weights do not automatically mean OSI-approved open source. See [docs-open-models.md](docs-open-models.md), [OWNER.md](OWNER.md), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

### Recommended internal chain

`👤 User → 🔐 API → ⚡ Router → 🧭 Planner → 📚 Skills → 🧩 Specialist → 🛠️ Tools → 🔎 Critic → 🗄️ Trace → 🔄 Evolver`

## Ollama

1. Run Ollama outside Compose or add an Ollama service to your environment.
2. Pull a profile with `scripts-pull-models.sh`.
3. Set `MOCK_LLM=false` and `OLLAMA_URL`.
4. Review `config/models.open.yaml` before starting production workloads.

## Project structure

```text
app/
  api.py       FastAPI endpoints
  agent.py     route → execute → critic
  db.py        SQLAlchemy models
  llm.py       Mock/Ollama gateway with model profiles
  queue.py     Redis queue adapter
  worker.py    queue worker
  skills.py    external skill importer
  tools.py     constrained tools
  evolver.py   conservative self-improvement entry point
config/        model roles and open-weight profiles
prompts/       role guidance
tests/         automated and regression tests
workspace/     confined file workspace
skills/        imported candidate skills
docs-open-models.md  model fleet and agent handoff
docs-skills.md       external skills and approval flow
docs-architecture.md architecture diagrams
docs/index.html      responsive project landing page with inline icons
```

## 🧰 External skills from GitHub and other platforms

Import an external skill as an untrusted candidate:

```bash
python scripts/import_skill.py \
  https://raw.githubusercontent.com/OWNER/REPO/main/SKILL.md \
  --name booking-followup
```

The skill is saved under `skills/candidates/` after HTTPS validation, host allowlisting, and content hashing. It is not approved and does not receive tool permissions automatically. Read [docs-skills.md](docs-skills.md).

## MVP scope and planned work

The current version provides the core path but does not yet include real pgvector retrieval, a reranker service, audio/vision service integration, full Evolver promotion, Alembic migrations, distributed leases, full rate limiting, a human approval UI, metrics export, or Firecracker isolation. Add these components after validating usage and expanding integration tests.

## Security requirements

- Never place secrets in prompts or traces.
- Never expose the API directly to the public internet.
- Use a reverse proxy, TLS, authentication, and rate limiting.
- Keep `WEBHOOK_ALLOW` empty until intended endpoints are explicitly reviewed.
- Treat all HTTP content as untrusted data.
- Use a stronger sandbox than a subprocess for untrusted code.
- Review the exact license of every model before commercial use.

## Superpower Automation Layer

Hermes now includes an integrated automation layer instead of treating scraping, browser control, and tracking as separate products:

- **Browser Automation:** Playwright/Chromium sessions with `navigate`, `click`, `fill`, `type`, `press`, `select`, `check`, `hover`, `scroll`, `wait`, `wait_for_selector`, `extract_text`, `extract_attribute`, and `screenshot` actions.
- **Open-source Scraping:** `POST /scrape` supports HTTP parsing with BeautifulSoup or browser-backed extraction for JavaScript pages. SSRF protection, public-destination checks, domain allowlists, request timeouts, and bounded output are enabled by default.
- **Workflow Engine:** Save reusable JSON workflows, pass variables such as `{{email}}`, run them through isolated browser contexts, and inspect per-step outputs and artifacts.
- **Tracking:** Every workflow run and scrape is recorded as an audit event. `GET /metrics` exposes run, action, scrape, success, and failure counters.

### Automation API examples

Create a browser workflow:

```bash
curl -X POST http://localhost:8000/workflows \
  -H 'Content-Type: application/json' \
  -d '{"name":"Public page capture","steps":[
    {"type":"navigate","url":"https://example.com"},
    {"type":"extract_text","selector":"h1"},
    {"type":"screenshot"}
  ]}'
```

Run it with variables:

```bash
curl -X POST http://localhost:8000/workflows/<WORKFLOW_ID>/runs \
  -H 'Content-Type: application/json' \
  -d '{"variables":{"email":"user@example.com"}}'
```

Scrape a public page:

```bash
curl -X POST http://localhost:8000/scrape \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com","selector":"h1","extract":"text"}'
```

Read tracking data:

```bash
curl http://localhost:8000/metrics
curl 'http://localhost:8000/audit-events?limit=50'
```

For Docker, Chromium is installed automatically. For local development, install the browser once with `playwright install chromium`. Set `BROWSER_ALLOWED_DOMAINS=example.com,another-site.test` to restrict browser and scraper targets; keep `API_KEYS` enabled before exposing the API.

### Delivery roadmap

1. **Foundation:** API authentication, database migrations, structured logs, Redis queue, and worker health.
2. **Browser MVP:** Playwright sessions, action registry, artifacts, retries, approvals for sensitive actions, and live run state.
3. **Scraping scale:** Crawlee integration, pagination, deduplication, rate limits, robots policy, JSON/CSV exports, and object storage.
4. **Workflow power:** conditions, loops, branching, schedules, webhooks, versioning, templates, and n8n connector.
5. **Observability:** OpenTelemetry traces, Prometheus exporter, Grafana dashboard, alerting, retention jobs, and Sentry-compatible errors.
6. **Production hardening:** RBAC, encrypted secrets, per-project domain allowlists, SSRF regression suite, stronger sandbox isolation, load tests, and deployment documentation.

The current release is the secure, runnable foundation for this roadmap. It intentionally does not bypass CAPTCHAs, authentication controls, robots policies, or site security; use it only on systems and data you are authorized to automate.

### Recent hardening notes

- Browser workflows enforce `MAX_STEPS` before launching Chromium and validate every HTTP(S) request, including redirects and subresources, against the SSRF/domain policy.
- HTTP scraping validates each redirect, caps redirect depth at five hops, and rejects responses larger than 2 MB.
- Collection endpoints support bounded `limit` and `offset` query parameters to prevent unbounded reads: `/workflows`, `/workflows/{id}/runs`, `/schedules`, and `/audit-events`.

## Distributed Scheduler and Crawlee

The roadmap's distributed execution layer is now included as an optional Compose deployment:

- **Redis Sorted Set scheduler:** schedules are stored in `hermes:schedules` with the next execution timestamp. Workers claim due schedules using expiring Redis leases, so multiple scheduler replicas do not execute the same schedule concurrently.
- **Interval schedules:** create a workflow schedule with a minimum interval of 10 seconds. The scheduler catches up safely after downtime and records each run in the existing workflow/audit tables.
- **Crawlee worker:** the `crawler/` service uses `PlaywrightCrawler`, bounded concurrency, same-domain link discovery, max-request limits, Redis queueing, and 24-hour result retention.

Create an interval schedule:

```bash
curl -X POST http://localhost:8000/schedules \
  -H 'Content-Type: application/json' \
  -d '{"workflow_id":"<WORKFLOW_ID>","interval_seconds":3600,"variables":{"source":"hourly"}}'
```

Start a Crawlee crawl:

```bash
curl -X POST http://localhost:8000/crawl \
  -H 'Content-Type: application/json' \
  -d '{"start_urls":["https://example.com"],"selector":"main","max_requests":50}'
# Poll the returned id
curl http://localhost:8000/crawl/<CRAWL_JOB_ID>
```

Run the distributed stack:

```bash
cp .env.example .env
docker compose up --build
```

For production, scale the scheduler and crawler independently, keep `BROWSER_ALLOWED_DOMAINS` explicit, add PostgreSQL migrations before schema evolution, and place the API behind TLS, authentication, rate limiting, and an approval layer for sensitive workflows.

## Frontend Dashboard

Hermes now ships a lightweight responsive control center at `GET /dashboard/`. It is served directly by FastAPI, so it requires no separate frontend build or Node runtime for the UI.

The dashboard provides:

- Live metrics for workflow runs, browser actions, scraping requests, and uptime.
- Workflow creation from JSON action steps and one-click manual execution.
- Schedule creation with workflow selection, interval, variables, and stop controls.
- Crawlee job creation with start URLs, CSS selector, max requests, and status refresh.
- Audit activity stream with automatic refresh every 15 seconds.
- Optional API-key field persisted locally in the browser.
- Responsive dark Hermes visual system for desktop and mobile screens.

Open it after starting Hermes:

```text
http://localhost:8000/dashboard/
```

The UI uses the same API and security controls as the backend. Set `API_KEYS` before exposing it outside a trusted local network.

## Vercel deployment

Vercel can serve the Hermes FastAPI entrypoint and Dashboard for a lightweight demo. The repository now includes `vercel.json` and `api/index.py` so Vercel detects the ASGI application explicitly. Playwright is kept in `requirements-automation.txt` for Docker/local browser workers and is not installed in the Vercel Serverless build.

For a demo deployment, configure these Vercel environment variables:

```text
DATABASE_URL=postgresql+asyncpg://...
API_KEYS=your-secure-key
REDIS_URL=redis://...
QUEUE_MODE=inline
```

Use a managed PostgreSQL and Redis provider for persistent Workflows, Schedules, and Crawlee queues. Vercel's `/tmp` SQLite fallback is only a smoke-test fallback and is not durable or shared between serverless instances. The long-running `scheduler` and `crawler` services must continue to run through Docker/VM or a worker platform.

## Who builds and runs Hermes

Hermes Agent is designed and built by **Ahmed El Sayed** ([@ahmedmokireldin](https://github.com/ahmedmokireldinonline)), who also owns the project, the interface system and the deployment work around it. The same team installs, configures and runs Hermes for companies: it is self-hosted software, so the value is in the installation and the policy, not in a sign-up page.

An installation covers:

- Hardware sizing and the right model profile for it: `lite` on one machine, `balanced` on a medium GPU server, `quality` across several.
- Docker Compose deployment with PostgreSQL, Redis, the scheduler and the crawler, behind a reverse proxy with TLS and API keys.
- Domain allowlists for the browser and scraper, SSRF policy, and webhook endpoints left empty until each one is reviewed.
- An approval policy for writes, so a workflow can read and report on its own but never send, pay or delete without a person saying yes.
- Backups, log retention, cost caps per workspace and per run, and the audit trail kept where the company needs it.
- Arabic and English output, with the interface mirrored for Arabic readers.
- Handover training for the team that will run it, and a written runbook.

Contact for installation work: WhatsApp [+201012025650](https://wa.me/201012025650) or [Ahmedmokireldin.online@gmail.com](mailto:Ahmedmokireldin.online@gmail.com).

## For organisations

Hermes is one engine, and what changes by sector is the workflow, the model profile and the approval policy. What follows is what each kind of organisation gets from it.

### Enterprises

- Everything runs inside the company network. Prompts, documents, traces and results stay on hardware the company controls, with open-weight models through Ollama and no data leaving for a third-party API unless the company chooses a hosted model.
- Every run leaves an audit trail: which role ran, which model, which tool, with what arguments, at what cost. `GET /metrics` and `/audit-events` already expose this, and the proposed run timeline is built around reading it.
- Cost is a first-class control: per-run caps, per-workspace caps, and a measured cost per run instead of a monthly surprise.
- Writes are gated. Sending email, changing a record, running code: each one is a permission a person grants and can revoke.
- Roadmap for enterprise deployment: RBAC, encrypted secrets at rest, SSO, per-team domain allowlists and a stronger sandbox than a subprocess.

### Companies and SMEs

- One installation on a single machine replaces a pile of scripts: scheduled price and competitor checks, report generation, document extraction, and posting results to email, Telegram or WhatsApp.
- Workflows are saved as JSON and rerun on a schedule, so routine work runs without anyone remembering it.
- The team sees what each automation costs, which matters when the alternative is a per-seat SaaS bill that grows with headcount.
- Arabic and English in the same install, which most automation tools treat as an afterthought.

### Educational institutions

- Assistive content work in Arabic and English: lesson material, question banks, revision sheets, translation and formatting, with the model profile chosen for the hardware the school already has.
- Document handling for the paperwork a school runs on: extracting fields from forms and lists, then producing a clean spreadsheet or report.
- Student data stays on the institution's own machine. Nothing is sent to an outside model provider unless the institution picks one.
- Cost caps per class, per department or per term, so an experiment cannot turn into an unbudgeted bill.
- The approval gate keeps a person in the loop for anything that goes out under the institution's name.

### Shipping and logistics companies

- Arabic and English documents in the same pipeline: bills of lading, customs paperwork, delivery notes and invoices read as documents, with the fields extracted and the result checked by a person before it is filed.
- Scheduled sweeps of public carrier tracking pages and partner portals where the company is authorised to read them, with exceptions surfaced instead of a full list to scroll.
- Exceptions routed to the right place: a delayed shipment becomes a message on WhatsApp, Telegram or email, with the reference number and the reason attached.
- Every sweep is audited. When a customer asks what happened and when, the trail answers with a timestamp and the step that produced it.
- Installed on the company's own server, because shipping data is commercially sensitive and usually cannot leave the building.

Hermes does not bypass CAPTCHAs, logins, robots policies or site security, and it should be used only on systems and data the company is authorised to automate. Carrier integrations belong on official APIs where the carrier offers one.
