# Corporate Implementation Inventory

**Review date:** 2026-11-28  
**Purpose:** Record what the current repository actually implements for Corporate plans, separately from the target business model, roadmap, and marketing claims.  
**Scope:** Source and documentation review of `tour-planner-ui`, `find-my-tour-ui`, `tour-agent/services`, database migrations and infrastructure, and `tour-planner-ai`. This is not a production deployment or security certification.

## Status vocabulary

- **Implemented in source:** Relevant code exists in the reviewed tree. This does not by itself prove it is deployed, correctly secured, or exercised in production.
- **Prototype / partial:** A UI or API path exists, but key operations are mocked, local-only, incomplete, or not connected end to end.
- **Schema / infrastructure only:** Tables, policies, configuration, or deployment scaffolding exists without a verified live application path.
- **Roadmap / not found:** The Corporate model describes the capability, but a working implementation was not found in the reviewed application.

## Executive summary

The repository has **Corporate marketing and lead-generation surfaces**, a **generic authenticated trip-intake and sharing prototype**, and **backend building blocks** for trip lifecycle management and travel policies. It does not yet show a complete organization-based Corporate product or coordinator operations workspace.

The most concrete current Corporate-relevant backend features are trip ownership/lifecycle limits and a policy service with its own roles, policy evaluation, exception requests/decisions, and compliance-report endpoints. These are not yet a complete Corporate authorization system: deployment, tenant boundaries, and role synchronization require verification. The database has collaboration-oriented schema and row-level policies, but the reviewed Go services do not expose the corresponding membership/category-entry API. AI itinerary processing and shared-trip synthesis exist as separate workflows; a complete company workflow connecting access control, privacy filtering, policy decisions, booking operations, approvals, and auditable outcomes is not established.

The current product direction is an Individual plan on Tour Planner-hosted SaaS and Corporate plans that may be company-installed or delivered as an independent SaaS service connected to company MCP and identity systems. The repository does not establish those Corporate deployment options, custom SSO, Corporate-domain enrollment, or the Individual-only restriction on social signup as working end-to-end controls. Treat these as planned requirements, not implemented behavior.

## Product surfaces and user workflows

| Area | Current behavior | Status and evidence |
|---|---|---|
| Corporate discovery | The main UI presents business offerings and routes business CTAs to a contact/inquiry form. | **Implemented as lead generation.** [Offerings section](../../tour-planner-ui/src/pages/landing/OfferingsSection.tsx), [contact page](../../tour-planner-ui/src/pages/ContactPage.tsx). |
| Corporate marketing prototype | `find-my-tour-ui` renders corporate-oriented messaging and a sample approval queue. The queue is display-only; CTAs are links/email rather than operations in a Corporate workspace. | **Prototype / marketing only.** [Corporate product panel](../../find-my-tour-ui/src/components/Products.tsx), [application entry](../../find-my-tour-ui/src/App.tsx). |
| Sign-in and trip routes | Trip intake, sharing, trip plans, and plan billing are guarded by a UI authentication check. | **Implemented in UI; production enforcement depends on deployment/API auth wiring.** [Application routes](../../tour-planner-ui/src/App.tsx), [auth session](../../tour-planner-ui/src/auth/session.ts). |
| Trip intake | Authenticated users can enter flight, cruise, hotel, car, excursions, budget, and notes content, view completeness, and submit an intake. | **Implemented as a shared trip-planning flow, not an organization-specific console.** [Trip intake page](../../tour-planner-ui/src/intake/TripIntakePage.tsx). |
| Document/text import | The category editor supports `.txt` and `.pdf` import and append/replace actions. Extracted content becomes category input. | **Implemented as UI intake.** [Category editor](../../tour-planner-ui/src/intake/components/CategoryEditor.tsx), [upload helpers](../../tour-planner-ui/src/intake/upload.ts). No end-to-end enterprise document-retention or sanitization control was verified in this path. |
| Owner/contributor editing | The UI displays owner content as read-only for a different locally selected identity and offers a separate contributor input. “Switch Identity” is available. | **Prototype.** State and actor selection are browser `sessionStorage`, not a verified invitation/identity-membership system. [Category editor](../../tour-planner-ui/src/intake/components/CategoryEditor.tsx), [intake storage](../../tour-planner-ui/src/intake/storage.ts), [trip intake page](../../tour-planner-ui/src/intake/TripIntakePage.tsx). |
| Share and synthesis | The itinerary page compiles category content, submits a share request, calls shared-trip synthesis, and displays participant summaries, review flags/recommendations, and local share history. | **Partially wired.** The client calls `/trips/share` and `/synthesis/shared-trip`; this does not establish that email delivery or durable sharing is implemented. [Itinerary share page](../../tour-planner-ui/src/intake/ItinerarySharePage.tsx), [AI service client](../../tour-planner-ui/src/ai/service.ts). |
| Excursion purchase | Browsing, checkout, payment, and confirmation screens use mock excursions and mock payment behavior. | **Prototype, not verified group booking or payment operations.** [Excursion flow](../../tour-planner-ui/src/excursions), [mock data](../../tour-planner-ui/src/excursions/mocks.ts). |
| Plan/billing | A plan-selection and billing UI exists; checkout is explicitly mocked except for an optional configured Stripe test link. | **Prototype; not organization subscriptions or seat billing.** [Trip plans](../../tour-planner-ui/src/pages/TripPlansPage.tsx), [billing page](../../tour-planner-ui/src/pages/TripPlanBillingPage.tsx). |

## Backend services

### Authentication

The primary `tour-agent` auth router exposes signup, login, passwordless request/verify, and refresh routes. Signup/login/token issuance use Cognito; passwordless tokens use PostgreSQL. The UI offers Google social sign-in at `/auth/oauth/google`, but that route is not registered in the auth router or in the reviewed API Gateway routes. OAuth handler packages and Lambda definitions exist, but are not evidence of a working end-to-end social sign-in path. See [auth router](../../tour-agent/services/auth/handler/main.go), [UI auth configuration](../../tour-planner-ui/src/auth/constants.ts), and [API Gateway](../../tour-agent/terraform/modules/api-gateway/main.tf).

This is user authentication groundwork, not a complete organization directory, SSO, coordinator enrollment, or enterprise identity lifecycle. The checked-in deployment/API wiring should be verified before describing these routes as deployed.

#### Corporate identity, domain, and Strapi role gaps

- The signup handler validates email syntax and sends the address to Cognito; it does not check whether the address belongs to a verified Corporate domain, associate the user with a company, or distinguish Individual from Corporate signup. The Cognito pre-signup trigger also has no Corporate-plan gate. Therefore the proposed rule that Corporate users must use a company domain and that social signup is Individual-only is **not enforced**.
- The Strapi `tour-user` content type has a `cognitoUserId` field, and the CMS includes Strapi's `users-permissions` plugin; a complete user-provisioning or role-synchronization flow was not verified. No custom Corporate role definitions or responsibility matrix were found in the checked-in Strapi source. The V003 `platform_admin`, `company_admin`, `travel_manager`, `dept_manager`, and `traveler` roles are a separate policy/RBAC schema and service; the `cognito_role_sync` table does not by itself prove a working synchronization path to Strapi or Cognito.
- Strapi bootstrap enables all generated content API actions for the unauthenticated `Public` role unless `STRAPI_EXPOSE_ALL_APIS_PUBLIC=false`; the checked-in `.env.example` sets it to `true`. This is a significant access-control configuration risk, not proof of the deployed environment's effective permissions. Verify production configuration and narrow public permissions before using Strapi to protect Corporate data. See [Strapi bootstrap](../../tour-planner-cms/src/index.ts), [CMS environment example](../../tour-planner-cms/.env.example), and [tour-user schema](../../tour-planner-cms/src/api/tour-user/content-types/tour-user/schema.json).

Custom SSO, customer-managed authentication, company-domain verification, and the Corporate deployment/MCP connection lifecycle remain **planned / not verified**. Do not treat the current Cognito signup flow or Strapi plugin defaults as the Corporate identity design.

### Trip lifecycle and entitlements

The primary [trips service](../../tour-agent/services/trips/handler/main.go) implements trip creation, owner-active-trip lookup, operation lookup, lifecycle transition, draft patching, and UI-hint retrieval. The service associates trip creation with the authenticated subject; it applies the two-lifetime-free-trip and two-open-trip limits, stores an optional start/end window, and limits draft edits to the owner. Drafts require dates before activation. Status changes are appended to a trip-specific status log, although a log append error is non-fatal.

This is user-scoped trip lifecycle groundwork. It does not provide an organization trip portfolio, coordinator seats, seat entitlements, or proof of subscription payment. The create request accepts `entitlement_source` (`free`, `paid`, or `promo`); the reviewed service does not verify paid status with a subscription/payment provider. A draft PATCH also writes both date columns even when one is omitted, so a title-only patch can clear a stored date; this is not reliable partial-update behavior and should be corrected before relying on draft edits. See the [draft patch handler](../../tour-agent/services/trips/handler/main.go).

### Policy and role service

The primary [policy service](../../tour-agent/services/policy/handler/main.go) exposes policy/rule management, policy evaluation and limits, override request/list/decision routes, compliance reporting, and role assignment/revocation. The role schema defines platform admin, company admin, travel manager, department manager, and traveler. The evaluator handles travel-policy categories including hotel, flight, car, meal, and advance-booking rules.

This is the strongest Corporate-relevant backend capability, but it is **not a general approval system** for trip, budget, or booking sign-off. Policy exception decisions are separate from AI outputs and booking actions. Its role names do not match the proposed Corporate roles, and the reviewed source does not establish that these assignments are managed in Strapi. See [policy evaluation](../../tour-agent/services/policy/evaluate/evaluate.go) and [RBAC/policy migration](../../tour-agent/infrastructure/database/migrations/V003__policy_and_rbac.sql).

Authorization and tenant scoping are not consistently established by the reviewed source: some operations use permission checks, while some evaluation/limit/report paths accept identifiers from request data or lack comparable handler-level checks. The migration chain also has references to a `users` table while the initial migration creates `tour_users`; a dedicated organization/tenant table was not found. Treat tenant isolation and production RBAC as **unverified**, not as enterprise-ready guarantees.

### AI proxy and API surface

The [AI proxy](../../tour-agent/services/ai-proxy/handler/main.go) allowlists health, excursion, destination, cruise, planning, trip intake/share, booking lookup, shared-trip synthesis, and CORS preflight requests, then forwards the request to a configured AI gateway. It forwards the bearer token, correlation ID, and authorizer subject as `X-User-ID`. The proxy is a forwarding layer; it does not itself implement those AI workflows or sanitize request bodies.

Deployment wiring for the trip, policy, and AI-proxy handlers is not demonstrated consistently in the checked-in Terraform/CDK configuration. Verify the target deployment and the selected service tree before treating source endpoints as available production APIs.

## Agentic and AI capabilities relevant to Corporate plans

| Capability | Observed implementation | Status / limits |
|---|---|---|
| Request routing | `TourPlannerOrchestrator` routes to nine specialist handlers using context-field checks and keyword/regex classification. Unmatched prompts default to excursion handling. | **Implemented router, not a general autonomous enterprise agent.** [Orchestrator](../../tour-planner-ai/tourplannerai-api/src/agents/orchestrator.py). |
| Flight/hotel/cruise text structuring | Category handlers use pattern-based redaction, load active prompts, and call Bedrock for structured extraction. | **Implemented separate extraction paths.** Does not prove file ingestion itself, full schema validation, or a pipeline into shared-trip synthesis. [Agent source directory](../../tour-planner-ai/tourplannerai-api/src/agents). |
| Itinerary summary | Accepts itinerary text/context, classifies it with simple keyword checks, invokes category sanitizers, and returns a formatted summary and counts. | **Implemented, separate workflow.** It does not reconcile duplicate bookings or calculate true schedule conflicts. [Itinerary summary agent](../../tour-planner-ai/tourplannerai-api/src/agents/itinerary_summary_agent.py). |
| Shared-trip synthesis | Derives participant/category summaries, assigns responsibility hints, flags selected multi-contributor/timing-sensitive cases and conflict keywords, checks selected missing information, and generates generic buffer/recovery suggestions. | **Implemented deterministic heuristics.** It does not compare actual time intervals, prove a conflict, or resolve/optimize schedules. [Shared-trip synthesis agent](../../tour-planner-ai/tourplannerai-api/src/agents/shared_trip_synthesis_agent.py). |
| Budget assessment | Local arithmetic/assessment handler exists. | **Limited logic; not enterprise budget governance, approvals, spend analytics, or financial-system integration.** [Budget agent](../../tour-planner-ai/tourplannerai-api/src/agents/budget_agent.py). |
| Excursion, restaurant, schedule tools | Python tools call a local mock server; several responses/actions are mock behavior. The deployed MCP Lambda/schema expose only excursion search and can return sample fallback data. | **Mock/partial integrations, not production supplier tooling.** [Agent tools](../../tour-planner-ai/tourplannerai-api/src/agents/tools.py), [MCP handler](../../tour-planner-ai/tourplannerai-infra/mcp/lambda/handler.py), [tool schema](../../tour-planner-ai/tourplannerai-infra/mcp/lambda/tools_schema.json). |
| Policy checks from AI | Flight and hotel paths can call a policy client; car/meal wrappers have no observed call sites. Missing policy config and errors can be skipped/swallowed; results are attached to data rather than blocking a booking or opening an approval. | **Partial, optional connection; not an enforced approval workflow.** [Policy client](../../tour-planner-ai/tourplannerai-api/src/agents/policy_client.py), [AgentCore stack](../../tour-planner-ai/tourplannerai-infra/lib/stacks/agentcore-stack.ts). |

The AI entrypoint and public proxy/runtime interfaces also need an integration verification: the checked-in AI app exposes AgentCore invocation/health routes, while the public proxy maps product REST paths to an AI runtime base URL. The reviewed source does not establish the adapter contract end to end.

## Data, collaboration, and supplier foundations

- [V002 collaboration migration](../../tour-agent/infrastructure/database/migrations/V002__agentic_ai_and_trip_collaboration.sql) defines trip/member/section/contributor-entry/versioning structures and SQL row-level policies, plus date validation triggers for flight, hotel, cruise, and car entries. These are database foundations; the reviewed Go service set has no matching member invite/remove or category-entry CRUD routes.
- The V002 row-level policies depend on a session identity setting (`app.current_user_id`). The reviewed Go DB helpers do not set it per request, so effective RLS behavior is not established by these files alone.
- V001 has supplier and excursion/catalog records, including supplier contract/commission-related fields. This is not a supplier tenant portal, group quote workflow, inventory management UI, or vendor SaaS product. [Initial schema](../../tour-agent/infrastructure/database/migrations/V001__initial_schema.sql).
- Generic audit tables and AI/redaction-related schema exist, but the reviewed service workflows do not establish comprehensive audit coverage for policy decisions, AI-bound payloads, or document lifecycle operations.

## Business-model capability mapping

The [Corporate model](Corporate-Model.md) includes planned capabilities, pricing assumptions, target segments, and product positioning. The table below separates those from observed implementation.

| Corporate model claim/capability | Current evidence classification |
|---|---|
| Coordinator-controlled managed itinerary operations | **Partial:** generic trip intake/sharing and lifecycle service; no coordinator/organization workspace. |
| Free-form and TXT/PDF intake | **Partial:** UI import and AI text paths exist; no verified complete, privacy-safe enterprise processing pipeline. |
| Corporate roles and company administration | **Partial / unverified:** policy roles and endpoints exist, but the role set differs from the proposed Corporate roles; custom Strapi roles and tenant/identity wiring are not established. |
| Shareable itineraries and contributor entries | **Partial:** UI prototype, AI share route, and schema groundwork; membership API, durable share delivery, and secure invite flow not established. The required same-organization restriction on Corporate live sharing and PDF distribution is not enforced end to end; PDF export was not verified in the reviewed sharing workflow. |
| Approval workflows | **Partial and narrow:** policy exceptions can be requested/decided; no general trip, booking, or budget approval queue connected to the UI/AI actions. |
| Group excursion booking and commissions | **Not implemented as an operational Corporate workflow:** excursion UI/payment and supplier data are mock/catalog foundations. |
| Checklists and traveler readiness | **Not found as a checklist module:** notes/free-text content is not task assignment/completion tracking. |
| Budget and cost governance | **Partial:** basic budget agent/free-text intake; no approval, policy-enforced spending workflow, enterprise analytics, or accounting integration verified. |
| Live travel updates | **Not verified:** no event-driven live itinerary monitoring/update workflow identified. |
| Audit/compliance | **Partial:** trip status log, policy compliance endpoint, and schema foundations; comprehensive enterprise audit evidence not established. |
| Vendor tools and enterprise integrations | **Not found as usable portals/integrations:** supplier schema only; no procurement/CRM/finance/SSO integration demonstrated. |
| AI privacy boundary | **Not an enforced guarantee:** best-effort redaction helpers exist in some model paths, but the proxy forwards raw request bodies and orchestrator responses include original context. |
| SaaS pricing, seats, commissions, forecasts, TAM/SAM/SOM | **Business assumptions only:** not evidence of implemented billing, metering, commercial traction, or validated market sizing. |

## Verification and maintenance notes

1. The repository contains parallel `tour-agent` and `tour-commerce` service trees. They are not fully identical: the inspected `tour-commerce` trip handler has different free/open-trip and date-validation behavior. This inventory treats `tour-agent` as the primary service tree; deployment ownership must be confirmed.
2. Source presence is not deployment evidence. Confirm deployed Lambda versions, API Gateway routes/authorizers, environment configuration, migrations applied, and the runtime AI gateway contract.
3. Test evidence is limited in the reviewed areas: the shared-trip fixture runner produces output but is not an assertion-based test suite; no Go service `_test.go` suite was found; the visible UI E2E coverage concerns auth/trip-plan behavior rather than Corporate operations.
4. The Corporate model's pricing, percentages, market estimates, and forecast values should remain labeled as projections/assumptions unless validated separately.

## Related documentation

- [Corporate business model](Corporate-Model.md) — target customer, packaging, revenue, market assumptions, and roadmap.
- [Corporate business rules and constraints](Corporate-Business-Rules-and-Constraints.md) — current code-enforced rules, prototype-only behavior, and unverified constraints.
