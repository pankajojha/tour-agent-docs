# Architecture Review — October 2026

**Reviewed:** 18 Oct 2026, branch `1016`, by direct inspection of code, Terraform state, and config across every workspace.
**Supersedes:** the gap analysis and roadmap in [`../architecture-dossier.html`](../architecture-dossier.html) (surveyed 26–30 Jul 2026). The dossier is still accurate for service internals; this review covers what has changed since, re-checks every July gap, and adds new findings.

---

## 1. What changed since July

| Area | July picture | Today |
|---|---|---|
| Database access | Each Lambda opens Postgres directly via `DATABASE_URL`; Aurora Serverless v2 | **All** services (tour-agent, tour-commerce, tour-planner-ai) talk to a new **`db-proxy`** REST service (`tour-agent/services/db-proxy`, ~10k LOC Go). It runs in Docker on a home-lab host (192.168.1.133), is exposed at `db-proxy.exploreragents.com` through a Cloudflare tunnel, and fronts Postgres at `db.pankajojha.dev` (database `explorerdb`). No RDS/Aurora exists in AWS, by design. |
| Database topology | Two separate Aurora clusters (tour-agent, tour-commerce) | **One** Postgres. Commerce tables live in the same database (default `search_path`, optionally pinned via `COMMERCE_DB_SCHEMA`); trip tables live in schema `tourplanner`. |
| Live IaC | CDK (`tour-agent/infrastructure`) | **Terraform** at `tour-agent-infra/terraform/` (local state) is what's deployed. The CDK trees are now design-only. Infra and DB code moved to its own repo, `tour-agent-infra`. |
| Frontends | One SPA (`tour-planner-ui` → exploreragents.com) | **Two**: `find-my-tour-ui` (React 18, → **findmytour.ai**, the primary site) and `tour-planner-ui` (React 19, → exploreragents.com, legacy). |
| API Gateways | One live gateway, `5dny4g2ebl` | **Two** REST APIs, both named `explorer-agent-api`: `5dny4g2ebl` (hand-built, used by exploreragents.com) and `lyjuidar2e` (Terraform-managed, findmytour.ai's default). They have diverged. |
| CMS | Schema only, unwired, untracked | Tracked in its own repo; deployed at `ea-cms.finddest.com`; **one live integration**: the exploreragents.com contact form posts to `/api/contact-inquiries`. |
| Migrations | V001–V004 | V001–**V006**: V005 allows 2 open trips; V006 adds trip entitlement (`free`/`paid`/`promo`) and the 2-free-trip lifetime cap. |
| Auth | 8 sub-Lambdas | Adds `logout` (server-side session cleanup, `POST /auth/logout`). In production most routes are served by a single `explorer-agent-auth-handler`; OAuth start/callback and pre-signup are separate functions. |

### Deployed AWS footprint (from `terraform.tfstate`, 178 managed resources)

- **Lambdas (7 distinct):** `auth-handler`, `auth-oauth-start`, `auth-oauth-callback`, `auth-pre-signup`, `trips-handler`, `policy-handler`, `ai-proxy`
- **Edge:** API Gateway `lyjuidar2e` (stages `dev`, `production`), Cognito user-pools authorizer, CORS gateway responses
- **Identity:** Cognito pool + hosted-UI domain + web/mobile clients + Google IdP
- **AI:** a Bedrock Agent, alias and guardrail (classic Bedrock Agents; **not** the AgentCore runtime `tour-planner-ai` is written for)
- **Network:** VPC, 3 private subnets, 1 NAT gateway, S3/DynamoDB gateway endpoints
- **Other:** 2 S3 buckets, 3 Secrets Manager secrets, 13 log groups, 2 CloudWatch alarms
- **Not deployed:** any tour-commerce service, the tour-planner-ai runtime, Redis/ElastiCache, CloudFront, any database

---

## 2. Current architecture

```mermaid
flowchart TB
  subgraph CF["Cloudflare"]
    FMT["findmytour.ai<br/>find-my-tour-ui (Pages)"]
    EA["exploreragents.com<br/>tour-planner-ui (Pages)"]
    TUN["Tunnel<br/>db-proxy.exploreragents.com"]
  end
  subgraph AWS["AWS us-east-1"]
    GW1["API GW lyjuidar2e<br/>(Terraform)"]
    GW2["API GW 5dny4g2ebl<br/>(hand-built)"]
    COG["Cognito + Google IdP"]
    AUTH["auth Lambdas"]
    TRIPS["trips Lambda"]
    POL["policy Lambda"]
    AIP["ai-proxy Lambda<br/>AI_GATEWAY_URL = empty"]
    BR["Bedrock Agent<br/>(deployed, unused by code)"]
  end
  subgraph HOME["Home lab"]
    DBP["db-proxy (Docker)<br/>192.168.1.133:8090"]
    PG[("Postgres explorerdb<br/>db.pankajojha.dev")]
  end
  CMS["Strapi CMS<br/>ea-cms.finddest.com"]
  AI["tour-planner-ai<br/>(not deployed)"]
  COM["tour-commerce<br/>(not deployed)"]

  FMT -->|/api/*| GW1
  EA -->|/api/*| GW2
  EA -->|/api/contact-inquiries| CMS
  GW1 --> AUTH & TRIPS & POL & AIP
  AUTH --> COG
  AUTH & TRIPS & POL -->|HTTPS + API key| TUN --> DBP --> PG
  AIP -.->|no upstream| AI
  AI -.-> DBP
  COM -.-> DBP
```

Dashed lines exist in code but are not live.

---

## 3. Findings

Severity reflects blast radius. Each item names where to look.

### 3.1 Critical — fix before anything else

| # | Finding | Where | Why it matters / fix |
|---|---|---|---|
| C1 | **Secrets in plaintext on disk and in git.** A Cloudflare API token was committed to `tour-agent-docs/ui/Readme.md` in local commit `2e31db5` (branch `aug12`, not yet pushed). The Postgres password is a default in the tracked root `docker-compose.yml`. A GitHub personal access token is embedded in the `tour-agent-infra` git remote URL. db-proxy client credentials are hard-coded defaults in five Go/Python clients. | docs repo, root repo, `tour-agent-infra/.git/config`, `*/dbproxy*client*` | Rotate all four. Remove the token commit from `aug12` history **before** pushing. Move defaults to env/Secrets Manager with no fallback values. Switch the infra remote to SSH or a credential helper. |
| C2 | **Paid-trip bypass.** `POST /trips` accepts `entitlement_source: "paid"` (or `"promo"`) from the request body and skips the free-trip check. Nothing verifies a payment. | `tour-agent/services/trips/handler/main.go:271` | Any signed-in user can create unlimited trips. Entitlement must come from a server-side record written by a verified Stripe webhook, never from the client. |
| C3 | **Production depends on a home-lab host.** Every DB read and write goes AWS Lambda → NAT → Cloudflare → home-lab Docker → Postgres. One box, one residential uplink, no replica, no documented backup or restore. | `db-proxy`, `deploy/db-proxy-tunnel/` | A power or ISP outage takes down signup, trips and policy. At minimum: automated `pg_dump` off-box, a health alarm on `/health`, and a documented decision (with a date) on when to move to a managed database. |
| C4 | **The AI path is not live.** `ai_gateway_url` is empty in Terraform, so `ai-proxy` has no upstream. The deployed Bedrock Agent is called by nothing. The tour-planner-ai runtime is not deployed. Inside it, every tool still calls `http://localhost:8001` (the mock API). | `terraform.tfvars`, `tour-planner-ai/.../src/agents/tools.py:7` | "AI trip planning" is the core product claim and currently has no production path. Decide on one runtime (AgentCore container vs. classic Bedrock Agent), deploy it, and point the tools at real tour-agent endpoints. |
| C5 | **No booking, excursion or inventory service.** CLAUDE.md calls tour-agent the system of record for the excursion catalogue, inventory and bookings, but no service implements them. `/v1/excursions`, `/v1/destinations` and `/v1/bookings` exist in API Gateway with no integration. tour-commerce checkout calls `POST {TOUR_AGENT_API_URL}/bookings`, which doesn't exist. find-my-tour-ui falls back to `mockTours` and stores "bookings" in `localStorage`. | `tour-agent/services/`, `find-my-tour-ui/src/api/tours.js` | The primary site cannot show real tours or take a real booking. This is the largest functional gap. |

### 3.2 High

| # | Finding | Where | Fix |
|---|---|---|---|
| H1 | **Two diverged API Gateways.** `5dny4g2ebl` (live, hand-built) vs `lyjuidar2e` (Terraform). Each frontend defaults to a different one. Changes applied by Terraform don't reach exploreragents.com. | `*/functions/api/[[path]].js` | Pick `lyjuidar2e`, set `API_ORIGIN` on both Pages projects, then retire `5dny4g2ebl`. |
| H2 | **tour-commerce is unreachable.** No Terraform module deploys it. The commerce CDK stack still references a missing `schema-deployer-lambda` asset (July's critical gap is unfixed; it moved to `tour-agent-infra/infrastructure/commerce/lib/stacks/commerce-database-stack.ts:62`). Stripe webhooks never update trip entitlement. | `tour-agent-infra/terraform/`, `tour-commerce/` | Add Terraform modules for payments (at least) and wire `payment_intent.succeeded` → entitlement record (unblocks C2). |
| H3 | **db-proxy is a single, broad trust boundary.** One shared API key grants the whole typed surface (~150 endpoints across auth, trips, policy, cart, checkout, orders, payments and AI) to every caller. Owner and user IDs are taken from the request body. It's internet-reachable via Cloudflare. | `db-proxy/internal/httpserver/` | Issue a key per calling service and scope each key to its project prefix (`/api/trips/*` and so on). Put Cloudflare Access (service token) in front of the tunnel. |
| H4 | **Monitoring is decorative.** The only two alarms watch `AWS/RDS` metrics with no dimensions and no actions, for a database that doesn't exist. Nothing watches Lambda errors, API 5xx, or db-proxy health. | `terraform/modules/monitoring` | Replace them with Lambda error/throttle, API GW 5xx/latency and synthetic `/health` alarms, routed to SNS → email or Slack. |
| H5 | **Tests are near zero.** auth, trips, policy, ai-proxy and all five commerce services have 0 tests. db-proxy has 2 test files, tour-planner-ai has 1, tour-planner-ui has 1 Playwright spec, find-my-tour-ui has none. No CI runs builds or tests. The only workflow is a Datadog synthetic check. | all workspaces | Start where money and identity live: trips entitlement, db-proxy queries, payments webhook. Add a GitHub Actions build + test job per repo. |
| H6 | **Monorepo can't be cloned.** Workspaces are registered as gitlinks (mode 160000), but there is no `.gitmodules`, so `git submodule update` fails on a fresh clone. The root repo's `origin` points at `tour-commerce.git`. The root also tracks junk files created by shell accidents (`traints tc` is `less` help output; the deleted files in `git status` include one whose *filename* contains the DB password). | repo root | Add `.gitmodules`, give the root its own remote, delete the junk files, and scrub the password filename from history. |

### 3.3 Medium

| # | Finding | Where |
|---|---|---|
| M1 | Agent persistence isn't wired. `src/db/repositories/` (ai_runs, redaction_vault, webhooks, trip_plans) exists, but no agent imports it. AI outputs are not persisted with prompt, model or agent version, contrary to the guardrails in [README](../README.md#ai-response-metadata-requirements). | `tour-planner-ai/.../src/db/` |
| M2 | 3 of 9 agents are still ~40-line stubs (excursion, restaurant, sharing). The MCP Lambda implements one tool. | `tour-planner-ai` |
| M3 | Redis inventory locking is designed (CDK `CacheStack`) but not deployed and not used by any code. That doesn't matter until C5 exists, but booking concurrency needs a plan: a Postgres row lock or advisory lock is enough at current scale. | design vs code |
| M4 | `tour-planner-ui` gaps from July remain: `/excursions` and the catch-all route render the mock purchase flow; there's no trip dashboard, no AI chat UI and no policy/admin UI. | `tour-planner-ui/src/App.tsx` |
| M5 | find-my-tour-ui ships an unused `@supabase/supabase-js` dependency, has no typecheck in CI, and has no tests. | `find-my-tour-ui/package.json` |
| M6 | The CMS duplicates the tour-agent domain (24 content types, including bookings and payments) but only serves contact inquiries. The `contact-inquiry` content type the live site depends on is **not in the repo**, so the deployed CMS has drifted from source. | `tour-planner-cms/src/api/` |
| M7 | Neither frontend pins wrangler in `package.json`. Deploys rely on remembering `npx wrangler@3`, because the host runs Node 20 and wrangler 4 needs Node ≥ 22. | deploy host |
| M8 | One NAT gateway (~$32/month plus data) carries all Lambda → Cloudflare traffic. Lambdas that only call db-proxy over the internet don't need to be in the VPC. | `terraform/modules/network` |

### 3.4 Documentation drift

- **`/opt/tour-planner/CLAUDE.md`** is out of date: it says Lambdas use `DATABASE_URL` from Secrets Manager (they use `DB_PROXY_URL`), describes two Aurora clusters, omits `db-proxy`, `logout` and `find-my-tour-ui`, lists 4 migrations (there are 6), and puts commerce migrations at `tour-commerce/infrastructure/...` (now `tour-agent-infra/infrastructure/commerce/database/migrations`).
- **The root docs site doesn't build.** The root `Dockerfile` copies `generate.py`, which no longer exists, and doesn't copy `find-my-tour-ui` or `tour-agent-infra`.
- **The atlas and the UX proposal were never committed** because `*.html` was gitignored. The "Add architecture atlas" commit contained no atlas. Fixed in this change via `.gitignore`.
- `tour-agent/` still carries stale top-level reports (`TASK3_PROGRESS.md`, `VALIDATION_REPORT.md`, `RENAME_SUMMARY.md`) and business docs under `tour-agent/docs/` that duplicate this repo.

---

## 4. July gap re-check

| July gap | Status Oct 2026 |
|---|---|
| Commerce `schema-deployer-lambda` asset missing | **Open.** The stack moved to `tour-agent-infra`; the asset is still missing. |
| Zero automated tests | **Mostly open.** db-proxy has 2 test files and tour-planner-ai has 1 real pytest; nothing else. |
| MCP tools only talk to the mock API | **Open.** |
| 3 stub agents | **Open.** |
| No trip dashboard / AI chat / admin UI | **Open** in tour-planner-ui; find-my-tour-ui has an AI planner page backed by mock data. |
| Purchase flow is a mock | **Open** in both frontends. |
| Monitoring = log groups only | **Worse:** two alarms now exist, but they watch a nonexistent RDS and notify nobody. |
| Stripe secret placeholder | **Moot / open.** Commerce isn't deployed. |
| CMS unwired and untracked | **Partly fixed.** Tracked and deployed, used for the contact form. Scope decision still pending. |
| No UI CI/CD | **Open** for both frontends. |
| Trips/policy pointing at a dead gateway | **Fixed** via the same-origin `/api` proxy, but replaced by the two-gateway split (H1). |
| Stale `tour-agent/terraform/` spike | **Fixed.** Removed; Terraform now lives in `tour-agent-infra`. |

---

## 5. Recommended sequence

**Phase 0 — this week (security and correctness)**
1. Rotate the Cloudflare token, GitHub PAT, Postgres password and db-proxy credentials (C1). Strip the token commit from `tour-agent-docs` branch `aug12` before pushing.
2. Reject client-supplied `paid`/`promo` in `POST /trips` until a server-side entitlement source exists (C2). This is a one-line change: only `free` is accepted from clients.
3. Set up an off-box Postgres backup and a db-proxy `/health` alarm (C3, H4).
4. Add `.gitmodules`, fix the root remote, remove the junk files (H6). Update CLAUDE.md.

**Phase 1 — 2–4 weeks (one working booking loop)**
5. Consolidate on the Terraform gateway `lyjuidar2e` (H1).
6. Build the minimum excursion catalogue + booking API in tour-agent (C5). Seed it from the HAL destination data already in `tour-agent-infra/infrastructure/database/data`. Point find-my-tour-ui at it and delete the mock fallback.
7. Deploy payments (Stripe Checkout + webhook) and write the entitlement record from the webhook (H2 → closes C2 properly).

**Phase 2 — 4–6 weeks (AI live)**
8. Pick a runtime, deploy tour-planner-ai, and set `ai_gateway_url` (C4).
9. Replace mock tools with real tour-agent calls; wire `ai_runs` persistence (M1); finish the stub agents (M2).
10. Scope db-proxy credentials per service and put Cloudflare Access in front of the tunnel (H3).

**Phase 3 — hardening**
11. CI for every repo; test coverage on entitlement, booking and payments paths (H5).
12. Decide the database's long-term home (managed Postgres vs home lab), the CMS's scope (M6), and whether to retire exploreragents.com.
