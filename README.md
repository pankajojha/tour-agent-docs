# TourPlanner Confirmed Architecture And Delivery Guardrails

This document is the working reference for system architecture, data flow, security boundaries, and collaboration rules confirmed during design discussions.

## Layout

Docs are grouped into folders by business case:

- `README.md` (this file) — architecture guardrails, stays at the root
- `architecture/architecture-review-2026-10.md` — **current** architecture, deployed footprint, ranked gap analysis and roadmap (Oct 2026); `architecture-review-2026-10.html` is the same review as a browsable page with severity filters
- `architecture-dossier.html` — July 2026 architecture & delivery dossier (service internals still accurate; its gap analysis is superseded by the October review)
- `design/tour-planner-atlas.html` — module and flow atlas
- `upgrade/ux-proposal-port-day-simplified.html` — port-day UX proposal
- `ui/` — frontend deploy notes (`Readme.md`) and the findmytour.ai Cloudflare guide
- `business-model/` — `Corporate-Model.md`, `SaaS-Model.md`, `Corporate-Business-Rules-and-Constraints.md`, `Corporate-Implementation-Inventory.md`, `proactive-spend-controls-blueprint.md`
- `fundraising/` — `executive-summary.md`, `investor-deck-outline.md`, `revenue-model-pitch.md`

The HTML files listed above are authored sources and are tracked. Any other `*.html` is a generated export and is gitignored.

## Viewing These Docs

Open the Markdown files directly, or open the authored HTML files in a browser. The monorepo-wide docs site (root `Dockerfile` + `docker compose`, port 8088) is **currently broken**: its `generate.py` renderer is missing from the repo root. See the review's documentation drift section.

## Scope

This README governs:

- UI flow and API layering
- Agentic AI integration boundaries
- Sensitive data handling and logging policy
- Async webhook handling and idempotency
- Shared-trip ownership and edit permissions
- Immutable history, retention, and audit behavior

## System Components

- UI: `find-my-tour-ui` (findmytour.ai, primary) and `tour-planner-ui` (exploreragents.com, legacy)
- Core API services: `tour-agent/services` (auth, trips, policy, ai-proxy)
- DB access layer: `tour-agent/services/db-proxy`, a typed REST service in front of Postgres. Every service, including commerce and AI, reaches the database through it, never with a direct connection.
- Agentic AI gateway/runtime services: `tour-planner-ai/tourplannerai-api`
- Commerce: `tour-commerce/services` (cart, checkout, orders, payments, ai-commerce; not yet deployed)
- CMS: `tour-planner-cms` (Strapi; live use is limited to contact inquiries)
- Live infrastructure: `tour-agent-infra/terraform` (Terraform, local state). The CDK under `tour-agent-infra/infrastructure` is design-only.
- Schema migrations: `tour-agent-infra/infrastructure/database/migrations/` (V001–V006); commerce: `tour-agent-infra/infrastructure/commerce/database/migrations/`

## Authoritative Flow

**Primary Flow (User/Trip Data):**
1. User actions start in `tour-planner-ui`.
2. UI calls `tour-agent/services` (entry point for all client traffic).
3. Services sanitize and tokenize sensitive data before any AI call.
4. Services call the Agentic AI gateway/runtime in `tour-planner-ai/tourplannerai-api`.
5. AgentCore and Strands process redacted payloads only.
6. AI response returns to services with required AI metadata.
7. Services rehydrate as needed from token vault mappings and persist output in DB.
8. Services emit results to UI or callback pipelines.

**Agentic Data Flow (Agent State/Execution Context):**
1. Agentic runtime and services in `tour-planner-ai/tourplannerai-api` directly access agentic-scoped DB tables.
2. Direct access uses restricted IAM credentials (agentic tables only).
3. RLS ensures agent→trip ownership boundaries.
4. Agentic outputs (reasoning, state, context) are persisted as immutable agentic records.
5. Correlation IDs link agentic records to user/trip records for audit and reproducibility.

## Hard Boundary Rules

**Data Access Patterns:**
- **Agentic entries** (agent state, execution context, reasoning logs): direct access via Agentic Service to agentic-scoped DB tables.
- **User/trip data** (bookings, preferences, itineraries): all reads/writes via `tour-agent/services` only (gateway-mediated).
- Agentic Service assumes restricted IAM role with permissions scoped to agentic tables only.
- Row-level security (RLS) enforces agent→trip ownership associations in agentic tables.

> **Implementation status (Oct 2026):** this boundary is not yet enforced. Database access goes through `db-proxy` with a single shared API key, so the agentic runtime's credential can reach every domain (`/api/trips/*`, `/api/payments/*`, …), not just `/api/aiapp/*`. Per-service, per-prefix credentials are tracked as H3 in the [October review](architecture/architecture-review-2026-10.md).

**Data Handling:**
- AI layer receives IDs and tokenized values, not raw PII or PCI.
- Services (both gateway and agentic) are responsible for tokenization/detokenization and final response stitching.
- Sensitive data vault lookups remain trip-scoped and application-controlled.

## API Versioning And Rollout

- Services own API version management.
- Initial rollout model is synchronous.
- UI-impacting service changes can roll immediately when safe.
- Version bumps are strongly expected when contract or DB impacts exist.
- If no DB change and no breaking contract impact, UI plus services can ship without forced version increment.

## Identity, Auth, And Traceability

- Services propagate JWT-based identity.
- Services validate JWT claims before downstream execution.
- `user_id` and `trip_id` are passed through internal orchestration paths.
- Correlation ID is mandatory end-to-end:
	- UI
	- API services
	- AI gateway/runtime
	- webhook callbacks
	- persistence/audit records

## Sensitive Data Strategy

- Deterministic tokenization is required:
	- Same input maps to same token.
- Sensitive token vaulting is managed in `tour-agent/services`.
- Reverse lookup is application-controlled and trip-scoped.
- Prompt-safe logging is mandatory:
	- No pre-redacted payloads in logs, traces, or metrics.

## Target Async Orchestration And Webhooks (Planned)

- Target orchestration mode: async with webhooks (design target; not the default shipped UI flow).
- Webhook callbacks must be HMAC-signed.
- Replay protection is required with nonce tracking.
- Signature freshness window: 15 minutes.
- Duplicate callback behavior:
	- Signal duplicate explicitly (HTTP 409) using `correlation_id + run_id` idempotency key.
- Validation failure behavior:
	- Distinct failure messages or codes are allowed for signature, timestamp, and nonce failures.

## AI Response Metadata Requirements

Every AI response persisted by services must carry metadata sufficient for reproducibility:

- prompt version
- model version
- agent version
- run identifiers and correlation IDs

Services must persist these fields alongside immutable AI output records.

## Persistence Model For AI Outputs

- AI outputs are persisted as immutable records for legal/history usage.
- No hard-delete path for immutable records.
- Current retention policy for immutable records: 3 years.
- AI-specific storage was introduced in V002 (`ai_runs`, outputs, callbacks, token vault) and is exposed through db-proxy `/api/aiapp/*`. The tour-planner-ai agents do not yet write to it.

## Shared Trip Ownership And Edit Rules

### Category restriction policy

Owner manages the overall trip but category write rules are explicit:

- Restricted from owner modification:
	- Flight
	- Cruise
	- Hotel
	- Car
	- Shore excursions or third-party booked activities
- Owner-modifiable categories:
	- Budget
	- Planning/Notes

### Contributor ownership policy

- Each contributor's owned section is displayed with ownership labels.
- Contributors can edit their own data even when shared.
- Trip owner has override rights in Budget and Planning/Notes:
	- update
	- modify
	- delete contributor entries

### Deletion and restore policy

- Soft delete only. No hard delete.
- Deleted entries are hidden by default.
- Show deleted and restore UX is planned and not yet shipped in the current UI.
- Only trip owner can restore deleted entries.

## Audit And Version History

Every edit, delete, and restore action must create an immutable version/audit record with:

- who
- when
- reason
- previous value
- new value

This applies to user-managed collaborative sections and to service-mediated AI output lifecycle events.

## Database Roadmap Notes

Migrations in `tour-agent-infra/infrastructure/database/migrations/`:

| File | Adds |
|---|---|
| `V001_cms__initial_schema.sql` | Core schema: users, catalogue, bookings, payments, inventory, pricing |
| `V002__agentic_ai_and_trip_collaboration.sql` | AI run registry, immutable outputs, callback/idempotency, token vault, trip collaboration sections with versions and soft delete, trip FSM tables |
| `V003__cms_policy_and_rbac.sql` | 5-tier RBAC and the corporate policy engine |
| `V004__system_prompts.sql` | Versioned system prompts and activation audit |
| `V005__cms_allow_two_open_trips.sql` | Raises the open-trip cap to 2 |
| `V006__cms_trip_entitlement_and_free_trip_limit.sql` | Trip `entitlement_source` (free/paid/promo) and the 2-free-trip lifetime cap |

All the entities this section originally called for now exist in schema. What's missing is the application wiring (see the October review, M1). The physical database is a single Postgres (`explorerdb`). Trip tables are in schema `tourplanner`; commerce tables are on the default `search_path`.

## Implementation Principle

All future feature work must preserve this sequence:

1. sanitize and tokenize in services
2. invoke AI with redacted payloads only
3. capture metadata-rich immutable outputs
4. enforce scope-aware access and soft-delete semantics
5. maintain end-to-end correlation and auditable history

## Current Product Access And Monetization Controls (June 2026)

The currently implemented product behavior includes the following controls:

- Auth-required product access: trip planning, plan selection, billing setup, and purchase routes are blocked for anonymous users and redirect to login.
- Post-login route restore: users redirected to login from a protected route are returned to their original route after successful authentication.
- Free-tier lifetime cap: each user can create at most 2 free trips over account lifetime.
- Open-trip concurrency cap: each user can hold at most 2 non-consumed open trips at a time.
- Plan-routing on free-limit exhaustion: when free trips are exhausted, the UI routes users to a dedicated plan-selection page.
- Auth-aware plan UX: authenticated users are guided to account upgrade and billing; anonymous users are guided to login or signup first.
- Stripe test pilot billing: plan billing uses a Stripe-hosted test payment link in UI pilot mode.
- Current billing page launches Stripe-hosted test checkout only; backend entitlement update via payment webhooks is not yet active.

Notes:

- The Stripe pilot flow currently validates hosted checkout UX but does not yet complete backend webhook-driven entitlement activation.
- **Known gap (Oct 2026):** `POST /trips` currently trusts a client-supplied `entitlement_source` of `paid` or `promo` and skips the free-trip cap. Until a webhook-written entitlement record exists, the service must accept only `free` from clients. Tracked as C2 in the [October review](architecture/architecture-review-2026-10.md).
- Existing strategy and architecture rules in this document remain in effect unless superseded by migration-backed implementation changes.