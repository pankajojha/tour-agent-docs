# Corporate Business Rules and Constraints

**Review date:** 2026-11-28  
**Purpose:** Separate rules demonstrably enforced by current code from UI simulations, schema-level rules, and intended Corporate policy. Do not treat roadmap statements as active enforcement.

## Status labels

- **Service-enforced:** Checked in application service logic for the reviewed source tree.
- **Database-enforced:** Implemented as a database constraint, trigger, or row-level policy; request identity wiring may still be unverified.
- **UI-only / prototype:** Applied or represented by the front end but not a trusted server-side access-control rule.
- **Partial / conditional:** Enforcement depends on configuration, optional integration, or incomplete paths.
- **Not implemented / not verified:** Described as a desired rule or feature, but not demonstrated in reviewed code.

## Proposed account and access flow

This diagram summarizes the planned Individual/Corporate boundary and Corporate access scopes. It is a design view, not evidence that these controls are implemented. Detailed role responsibilities remain deferred.

For Corporate itineraries, every sharing grant and PDF distribution is limited to the owning organization, subject to company policy. Outsiders cannot access or modify the live itinerary.

```mermaid
flowchart TD
    Start([Choose a plan]) --> Plan{Plan type?}
    Plan -->|Individual| Hosted["Tour Planner hosted SaaS"]
    Hosted --> IndividualAuth["Cognito; social signup only for Individual"]
    IndividualAuth --> IndividualEnd([Individual account])

    Plan -->|Corporate| Deploy{Deployment model?}
    Deploy -->|Company hosted| CompanyHost["Installed on company platform"]
    Deploy -->|Independent SaaS| Independent["Independent SaaS connected to company MCP and authentication"]
    CompanyHost --> CorpAuth["Company identity mechanism<br/>Custom SSO planned"]
    Independent --> CorpAuth
    CorpAuth --> Domain{"Authenticated for company<br/>and on approved domain?"}
    Domain -->|No| Block["Block Corporate enrollment or membership"]
    Domain -->|Yes| Membership["Resolve company membership"]
    Membership --> Scope["Combine company role with plan ownership or share grant"]
    Scope --> RoleAllowed{"Does role or plan grant allow action?"}
    RoleAllowed -->|No| Deny["Deny action"]
    RoleAllowed -->|Yes| PolicyEval["Evaluate applicable Corporate policies server-side"]
    PolicyEval --> Evaluated{"Evaluation completed?"}
    Evaluated -->|No| PolicyHold["Block or hold action<br/>No permissive fallback"]
    Evaluated -->|Yes| PolicyPass{"All applicable policies pass?"}
    PolicyPass -->|No| Exception{"Policy permits and authorized exception approved?"}
    Exception -->|No| PolicyHold
    PolicyPass -->|Yes| Action{"Applicable access scope?"}
    Exception -->|Yes| Action
    Action -->|Company-wide| CompanyRole["Company Admin or Operator<br/>company actions within policy"]
    Action -->|Approval| Manager["Manager / Approver<br/>scoped review; responsibilities deferred"]
    Action -->|Plan owner| Owner["Plan Owner<br/>manage own plan within policy"]
    Action -->|Shared plan| Shared{"Plan grant?"}
    Shared -->|Editor| Editor["Plan Editor<br/>write within grant"]
    Shared -->|Viewer| Viewer["Plan Viewer<br/>read-only"]
    Owner --> Combine{"Combining plans?"}
    Editor --> Combine
    Viewer --> PlanView([View allowed plan content])
    CompanyRole --> Combine
    Manager --> Combine
    Combine -->|No| Complete([Complete allowed action])
    Combine -->|Yes| Merge["Require separate authorization and audit<br/>preserve ownership and contributor history"]
```

## 1. User authentication and identity

| Rule or constraint | Status | Evidence and qualification |
|---|---|---|
| Trip intake, share, trip-plan, and billing UI routes require a signed-in browser session; unauthenticated users are redirected to login with a return path. | **UI-only / prototype** | [UI route guard](../../tour-planner-ui/src/App.tsx). This alone does not secure API routes. |
| Trip creation requires a valid authorizer `sub` and stores the trip under that user. | **Service-enforced** | [Trip create handler](../../tour-agent/services/trips/handler/main.go). Depends on API Gateway supplying a verified authorizer claim; deployment wiring must be checked. |
| Draft title/date updates are allowed only to the trip owner and only while status is `draft`. | **Service-enforced** | `PATCH /trips/{id}` checks caller subject against stored owner and checks draft status in [trip handler](../../tour-agent/services/trips/handler/main.go). |
| UI “Switch Identity” simulates a different contributor identity. | **UI-only / prototype** | Actor information is locally stored; it is not proof of secure identity, invitation, or organization membership. [Intake storage](../../tour-planner-ui/src/intake/storage.ts). |
| Organization/team membership, coordinator invitations, participant acceptance, and enterprise SSO are enforced. | **Not implemented / not verified** | No complete organization lifecycle or invitation workflow was found. SSO is described as roadmap in [Corporate model](Corporate-Model.md). |
| Users enrolling in company-managed travel must use an email domain verified for that company; personal email domains cannot be used for corporate enrollment. This does not prohibit personal-account signup outside a company-managed account. | **Not implemented / not verified** | The signup service validates email syntax and sends the address to Cognito but does not check a company or allowed-domain mapping. The Cognito pre-signup trigger also has no company-domain check for native or social signup. See [signup handler](../../tour-agent/services/auth/signup/signup.go) and [Cognito pre-signup trigger](../../tour-agent/services/auth/pre-signup/main.go). |
| Social signup is limited to individual users on Tour Planner's hosted SaaS. Corporate users authenticate through the company's configured identity mechanism, including planned custom SSO integrations. | **Not implemented / not verified** | Google social sign-in can be configured in the current Cognito flow, but no Individual-versus-Corporate account distinction or corporate SSO integration was verified. See [auth configuration](../../tour-planner-ui/src/auth/constants.ts) and [Cognito pre-signup trigger](../../tour-agent/services/auth/pre-signup/main.go). |
| Individual plans are hosted on Tour Planner SaaS. Corporate plans may be installed on a company's platform or provided as an independent SaaS service connected to the company's MCP servers and authentication mechanism. | **Not implemented / not verified** | This is the planned product/deployment model; a complete deployment, MCP-connection, and custom-SSO lifecycle was not verified in the reviewed source. See [Corporate business model](Corporate-Model.md) and [Individual SaaS plan](SaaS-Model.md). |

For enforcement, maintain company-verified domain(s) and check the domain before granting company membership through corporate enrollment and invitations. Domain matching must use an exact domain or an explicitly approved subdomain rule; an email address supplied by the user must not by itself establish company membership. Social signup remains an Individual-plan path and must not grant Corporate membership.

### Additional UI validation and auth behavior

- The UI considers a session authenticated when stored data contains an ID token. It decodes the token payload for metadata but the reviewed browser code does not verify its signature or check expiration. Token material is stored in local/session storage. The UI route guard is therefore navigation gating, not a substitute for API authorization. See [auth session](../../tour-planner-ui/src/auth/session.ts) and [auth controller](../../tour-planner-ui/src/auth/useAuthController.ts).
- Social sign-in is currently configurable as a Cognito option, but by product direction it applies only to Individual accounts on Tour Planner-hosted SaaS; do not treat it as a Corporate identity method.
- Login/signup rely primarily on browser required-field validation; signup also applies an eight-character minimum password. The API/provider remains the authoritative source for whether credentials are accepted. See [login form](../../tour-planner-ui/src/auth/components/LoginForm.tsx) and [signup form](../../tour-planner-ui/src/auth/components/SignupForm.tsx).
- The post-auth `next` redirect is accepted only when it starts with `/` and does not start with `/auth`; invalid values fall back to `/`. This is a client-side redirect constraint. See [auth page](../../tour-planner-ui/src/auth/AuthPage.tsx).
- Passwordless request support exists in the controller, but the reviewed auth page composes login, signup, and request forms only; no visible verification form completes the passwordless flow. Social sign-in is configured for Google when deployment settings are supplied. See [auth page](../../tour-planner-ui/src/auth/AuthPage.tsx), [auth controller](../../tour-planner-ui/src/auth/useAuthController.ts), and [auth constants](../../tour-planner-ui/src/auth/constants.ts).
- `/excursions` is available in guest mode; guest checkout/payment/confirmation controls route to authentication. Other protected routes use the browser route guard. This is UI behavior, not proof of API-side enforcement. See [application routes](../../tour-planner-ui/src/App.tsx).

## 2. Trip lifecycle and usage limits

| Rule or constraint | Status | Evidence and qualification |
|---|---|---|
| A user may create at most two lifetime trips marked with `entitlement_source=free`. | **Service-enforced, with entitlement caveat** | [Trip creation and limit check](../../tour-agent/services/trips/handler/main.go), [lifecycle limit](../../tour-agent/services/trips/lifecycle/lifecycle.go), [entitlement migration](../../tour-agent/infrastructure/database/migrations/V006__trip_entitlement_and_free_trip_limit.sql). The service accepts `free`, `paid`, or `promo` from the request and does not verify paid/promo purchase entitlement in the reviewed handler. |
| A user may have at most two open/non-consumed trips. | **Service/database-enforced in primary tree** | [Trip create handler](../../tour-agent/services/trips/handler/main.go), [open trip migration](../../tour-agent/infrastructure/database/migrations/V005__allow_two_open_trips.sql). The duplicate `tour-commerce` service tree differs and should not be assumed equivalent. |
| New trip dates are validated as a window when both are supplied; draft trip details can be changed only while draft. | **Service-enforced** | [Trip lifecycle validation and patch handler](../../tour-agent/services/trips/handler/main.go), [date validation](../../tour-agent/services/trips/lifecycle/lifecycle.go). Creation allows either date to be absent; the UI currently does not expose a complete date-entry/edit flow, so service capability and user workflow differ. |
| A draft cannot leave `draft` until both trip dates are set; the trip window is limited to a maximum of three months. | **Service-enforced** | Transition checks call date validation before leaving draft in [trip handler](../../tour-agent/services/trips/handler/main.go); see [lifecycle date rules](../../tour-agent/services/trips/lifecycle/lifecycle.go). Confirm exact inclusive/exclusive boundaries before quoting them externally. |
| Trip and entry date constraints are present in service/migration logic. | **Service/database rules differ; entry rules are migration-level** | The service requires both trip dates before leaving draft and limits the span to three calendar months; creation/patch permits missing dates if the supplied pair is valid. V002 trip constraints require an end date and ordered range, but do not require a start date or enforce the three-month service limit. Category entry triggers validate present flight, cruise, hotel, and car dates against the trip window and entry date order, but allow entries without a start date. See [trip lifecycle](../../tour-agent/services/trips/lifecycle/lifecycle.go) and [V002 migration](../../tour-agent/infrastructure/database/migrations/V002__agentic_ai_and_trip_collaboration.sql). |
| Lifecycle transitions are governed by a status-transition rules table. | **Service-enforced, authorization/required-reason caveats** | The transition handler checks `trip_status_transitions`, then changes status; it trusts request `actor_scope` without binding that scope to the authenticated caller or trip. The operations endpoint separately reads `trip_operation_rules` and accepts caller-selected scope. The handler does not enforce the table's `requires_reason` flag. See [trip handler](../../tour-agent/services/trips/handler/main.go) and [seeded transition rules](../../tour-agent/infrastructure/database/migrations/V001__initial_schema.sql). |
| Draft PATCH updates only explicitly supplied fields. | **Not enforced as PATCH semantics** | The handler validates the submitted date pair and writes both date columns. An omitted date can therefore clear its stored value, including on a title-only patch. See [PATCH handler](../../tour-agent/services/trips/handler/main.go). |
| Every status transition is durably audited and transition failure is blocked if audit append fails. | **Not fully enforced** | A trip-specific status log is appended, but append errors are logged as non-fatal in [trip handler](../../tour-agent/services/trips/handler/main.go). Generic audit table coverage was not established. |

### Intake UI rules and lifecycle edge cases

- Each of the seven categories accepts free-form text. A category counts as complete when its owner or any contributor has non-whitespace content; there is no required-category gate before intake submission. Completeness is sent as payload metadata. See [category definitions](../../tour-planner-ui/src/intake/categories.ts), [completion logic](../../tour-planner-ui/src/intake/types.ts), and [payload builder](../../tour-planner-ui/src/intake/payload.ts).
- The submit control is shown only when the lifecycle API says `submit_intake` is allowed. A denied operation hides the control without a fallback explanation. After submission, the page attempts a draft-to-active transition if allowed; the submission handler catches errors internally, so the caller may still attempt the transition after a failed submit. See [intake page](../../tour-planner-ui/src/intake/TripIntakePage.tsx).
- The date-window helper checks date parseability, order, and three-month maximum only when both dates are supplied. It is not wired to a date-entry control in the reviewed intake UI, and no UI-level per-section date validation was found. See [trip service client](../../tour-planner-ui/src/trips/service.ts) and [intake page](../../tour-planner-ui/src/intake/TripIntakePage.tsx).
- Initial intake can use a session-stored or generated `trip-${timestamp}` ID; no `createTrip()` call was found before initial intake submission. This may leave lifecycle lookups/transitions referring to an ID that was not created by the trip service. The new-trip CTA does call the API. See [intake page](../../tour-planner-ui/src/intake/TripIntakePage.tsx), [intake storage](../../tour-planner-ui/src/intake/storage.ts), and [lifecycle hook](../../tour-planner-ui/src/trips/useTripLifecycle.ts).

## 3. Collaboration and ownership rules

### Requested sharing boundary

- **Both plans:** A user may share an itinerary they own or created, subject to the applicable plan's permissions and policies. Sharing does not transfer ownership. Itinerary details may also be exported and shared as a PDF snapshot.
- **Individual plan:** Owners can share with friends and family. The permissions granted to each collaborator govern access to the live itinerary.
- **Corporate plan:** Live itinerary access and PDF sharing are limited to members of the itinerary's owning organization, subject to company policy. Outsiders must not be granted access to or modification rights over the live itinerary, and Corporate PDFs must not be shared outside the organization. A corporate email domain alone is not proof of organization membership.
- A PDF is a copy, not a live itinerary grant. Recipients cannot update the live plan by editing a PDF. Once a PDF is downloaded, the application cannot reliably prevent someone from changing or forwarding that copy; technical access controls, company policy, and operational safeguards must address distribution.

**Status: not implemented / not verified end to end.** The current email-share UI does not establish organization membership or enforce the Corporate boundary. Secure sharing permissions and PDF export/distribution were not verified in the reviewed sharing workflow.

| Rule or constraint | Status | Evidence and qualification |
|---|---|---|
| Owner source text is read-only to a different participant in the intake editor; a separate contributor field is shown. | **UI-only / prototype** | [Category editor](../../tour-planner-ui/src/intake/components/CategoryEditor.tsx). Browser-side display control is not a security boundary. |
| A contributor can modify only their own contribution while preserving owner and other contributor entries. | **Schema-level groundwork; application API not verified** | V002 defines contributor-owned entries, version history, and write/RLS logic in [collaboration migration](../../tour-agent/infrastructure/database/migrations/V002__agentic_ai_and_trip_collaboration.sql). No matching membership/category-entry routes were found in the reviewed Go services. |
| Membership reads and writes are protected by database row-level policies tied to the request identity. | **Not verified end to end** | Migration RLS depends on `app.current_user_id`; reviewed Go DB helpers do not set it per request. The migration defines member-read policy; a complete invitation/member-write service was not found. |
| Shared participants can be invited, accept/revoke access, and receive role-scoped trip permissions. | **Not implemented / not verified** | No complete invitation/member management API/UI was found. The local identity switch is a prototype. |
| Sharing sends email and persists an auditable share record. | **Not established** | UI calls a share endpoint and can display local share history; AI mock behavior can report queued email without sending it. Durable delivery and receipt evidence were not found. |

Additional UI details: the recipient address is checked by a simple client-side regex; the page does not require non-empty itinerary content or check a lifecycle `share` operation before calling the share endpoint. Up to 12 recent share entries and summaries are held in browser localStorage. Clipboard copy is local browser behavior. See [itinerary share page](../../tour-planner-ui/src/intake/ItinerarySharePage.tsx) and [share helper](../../tour-planner-ui/src/intake/share.ts).

## 4. Corporate travel policy rules

### Role model present in schema/service

The policy/RBAC migration defines stored role identifiers: `platform_admin`, `company_admin`, `travel_manager`, `dept_manager`, and `traveler`. The B2B model’s coordinator, participant, finance approver, and view-only labels are not the same role set. See [V003 role/permission schema](../../tour-agent/infrastructure/database/migrations/V003__policy_and_rbac.sql) and [policy service routes](../../tour-agent/services/policy/handler/main.go).

### Identity and application-role ownership

The intended division is **Amazon Cognito for signup, authentication, and user identity; Strapi for application roles and access responsibilities**. The reviewed UI submits signup through the auth API, the Strapi `tour-user` profile stores a `cognitoUserId`, and the CMS includes Strapi's `users-permissions` plugin. However, no custom B2B role definitions or responsibility matrix were found in the checked-in Strapi source. The plugin and its standard roles exist, but that does not prove that the requested company, manager, operator, plan-owner, editor, or viewer roles are configured in the deployed CMS. Live Strapi role records and permissions were not inspected.

The separate V003 policy/RBAC schema defines its own roles and a `cognito_role_sync` table, but a working synchronization path between Cognito identities/groups, Strapi user profiles, and these role assignments was not verified. Until that is resolved, treat the desired authority for application roles as Strapi, and treat V003 roles as a separate existing schema/service artifact rather than assuming the two systems stay aligned.

The Strapi bootstrap currently enables all content API actions for the `Public` role unless `STRAPI_EXPOSE_ALL_APIS_PUBLIC=false`; the checked-in `.env.example` sets this flag to `true`. This is not evidence that every deployed environment has that setting, but it must be verified and public permissions narrowed before relying on Strapi permissions to protect company travel data.

### Requested role baseline and validation

The requested role set is **Super Admin**, **Admin**, **Operator**, **User (write)**, and **User (read-only)**. This is a desired business rule, not the role set currently defined in the schema or verified in the service. The closest existing labels (`platform_admin`, `company_admin`, `travel_manager`, `dept_manager`, and `traveler`) are not a validated one-to-one mapping to these requested roles.

The requested distinction between write and read-only users is not currently enforced as stated: the `traveler` role is granted booking creation, own-booking cancellation, and override-request operations in the permission matrix. A `policy:view` permission does not establish a general read-only user role. The exact resources and actions each requested role may view, create, edit, delete, approve, or administer still need to be specified before the role model can be treated as an implementable authorization matrix.

### Suggested authorization design (proposal, not implemented)

Treat company authority, plan ownership, and shared access as separate scopes rather than making every responsibility a global role:

- **Platform Super Admin** — manages the Tour Planner platform; not a normal company travel role.
- **Company Admin** — administers one company’s membership, settings, and role assignments.
- **Company Operator** — manages company travel plans, bookings, budgets, and policies within the company’s rules. This is the closest proposed equivalent to a company-wide travel manager.
- **Company Manager / Approver** — reviews and approves requests within an assigned company or department scope; approval authority should not automatically imply permission to edit every plan.
- **Plan Owner** — a per-plan ownership assignment, normally the creator or an explicitly transferred owner. The owner manages that plan and its sharing, subject to company policy. It is not a company-wide role.
- **Plan Editor** and **Plan Viewer** — plan-scoped grants for collaborators. Editors can contribute within granted plan capabilities; viewers are read-only. A company member may have either grant on one plan and a different grant on another.

Users may hold more than one scoped assignment where needed. Resolve access from the authenticated user’s company membership, applicable company/department role, plan ownership or share grant, and the requested action; apply company policy and approval requirements as additional constraints. This avoids treating a user’s ability to edit one shared itinerary as authority over all company travel.

Sharing an itinerary should grant explicit access without changing its owner and, for Corporate plans, only to members of the owning organization. Combining plans should be a separate, authorized, auditable operation—not an implicit consequence of sharing—and should preserve source ownership and contributor attribution. This lets a company coordinate schedules and bookings while retaining a record of who supplied or changed each item.

This design better fits the described medium-to-large company workflow. Per the current direction, defer detailed responsibilities and the action matrix; keep the role names and scopes as a proposal only. Owner-transfer rules, company-wide operator powers, and plan-combination details remain open. Cross-organization sharing of Corporate itineraries or their PDF snapshots is prohibited. None of these proposed grants or workflows should be described as currently enforced until configured/implemented and tested.

### Mandatory Corporate policy enforcement rule

Every Corporate plan must be governed by its company's applicable policies. Before an in-scope action—such as creating or changing an itinerary, making a booking, or committing spend—is completed, the server must evaluate the active policy for that company and action. This applies to owners, administrators, operators, managers, and shared users; role or ownership must not bypass policy. A violation blocks the action unless an exception is explicitly allowed by company policy and approved through an authorized, auditable process. A missing policy result, evaluation error, or unavailable policy service must not be treated as approval; the action must be blocked or held until it can be evaluated.

**Current implementation status: not enforced end to end.** The policy evaluator and exception endpoints exist, but current AI integration is optional and non-blocking: policy calls are observed only in flight and hotel extraction; missing configuration/company context and request errors can return no result, which is attached as `not_evaluated`. No booking, itinerary, or spend commit gate was verified. The implementation therefore does not meet the mandatory Corporate policy requirement and must be corrected before Corporate plans rely on policy controls. See [policy client](../../tour-planner-ai/tourplannerai-api/src/agents/policy_client.py), [flight agent](../../tour-planner-ai/tourplannerai-api/src/agents/flight_agent.py), [hotel agent](../../tour-planner-ai/tourplannerai-api/src/agents/hotel_agent.py), and [policy service](../../tour-agent/services/policy/handler/main.go).

### Policy behavior present in code

- Policy/rule CRUD and activation routes exist, with role/permission checks on relevant management operations.
- The evaluator handles hotel, flight, car, meal, and advance-booking rule categories.
- Policy evaluations, override requests, override decisions, role assignment/revocation, and compliance report routes are present.
- Override rows receive a generated 48-hour SLA deadline in the database design; no deadline enforcement, escalation, or notification process was verified.

Evidence: [policy evaluator](../../tour-agent/services/policy/evaluate/evaluate.go), [policy service](../../tour-agent/services/policy/handler/main.go), [policy migration](../../tour-agent/infrastructure/database/migrations/V003__policy_and_rbac.sql).

### Policy limits and unresolved controls

- The policy exception workflow is not a general trip/booking/budget approval queue and is not connected to the corporate marketing mock or an operational coordinator UI.
- The AI policy client is called only from flight and hotel processing; it is optional based on configuration and errors can be swallowed. Policy results do not block an action or automatically create/await an override decision. This conflicts with the mandatory Corporate policy rule above.
- Evaluation and limits handlers accept user/company/trip identifiers from request/query data without binding them to the authorizer subject or consistently applying RBAC. Override/report/role routes also have incomplete company-scoped permission checks; the permission helper's null-company behavior can match roles across companies, and department scope is not applied in the reviewed check.
- The migration chain references `users` while the primary `tour-agent` initial schema creates `tour_users`; policy `company_id` also references a user rather than a dedicated tenant/company entity. Resolve this schema chain and tenant model before relying on company isolation.
- Cognito group-to-role mapping is documented in schema, but a working role synchronization/provisioning path was not found.

These are source-review findings, not a penetration test. They should be treated as implementation risks, not as evidence that a deployed system is exploitable or that a specific control is absent at runtime.

## 5. AI privacy, review, and data handling rules

| Intended rule | Current status | Evidence / qualification |
|---|---|---|
| Redact selected PII-like values before some model calls. | **Partial** | Pattern-based helpers are used in flight/hotel/cruise paths; redaction is best effort, may miss or over-redact values, and is not a formal classifier. [Privacy helper](../../tour-planner-ai/tourplannerai-api/src/agents/privacy_guard.py), [category agents](../../tour-planner-ai/tourplannerai-api/src/agents). |
| The public AI proxy prevents raw sensitive request bodies from reaching the AI layer. | **Not implemented in proxy** | Proxy forwards the body unchanged to its upstream in [AI proxy](../../tour-agent/services/ai-proxy/handler/main.go). A separate upstream control was not verified. |
| Sensitive/secret source context is excluded from AI responses. | **Not established** | The orchestrator returns the original request `context` in its response in [orchestrator](../../tour-planner-ai/tourplannerai-api/src/agents/orchestrator.py); ensure sensitive values are not placed there and verify downstream response handling. |
| Redaction counts and AI-bound payloads are durably audited. | **Schema-only / not connected** | Redaction/AI tables exist in migration, but the reviewed handlers do not demonstrate comprehensive writes to them. |
| AI recommendations require human review. | **Response hint only** | Synthesis responses can say to review/finalize; there is no UI approval state machine or enforcement that prevents downstream action until a user approves. |
| AI detects actual scheduling conflicts and resolves/optimizes the group itinerary. | **Not implemented** | Shared synthesis uses keyword/contributor-count heuristics and generic buffer suggestions, not date/time interval comparison or automatic resolution. |

The shared-trip response's `next_action` is an instruction string, not an enforced approval state. Also, the orchestrator returns the original request `context` in its response; sensitive material included in that context may therefore be echoed even if a separate category input was redacted. See [orchestrator](../../tour-planner-ai/tourplannerai-api/src/agents/orchestrator.py).

## 6. Purchase UI and marketing-only constraints

These are observable browser behaviors, not verified B2B commerce rules:

- The excursion catalog is fixed mock data. Search/activity/date filters only filter displayed cards; the UI does not reject a start date later than an end date. Guest users may browse, but selecting/continuing to checkout routes to authentication.
- The traveler selector is limited to 1–6, defaulting to 2. Checkout/payment fields have no required/format validation, and each step can be navigated to without proving the prior step completed.
- Displayed totals are local calculations on mock prices: service fee is 8% of subtotal and tax is 6%, each rounded. “Pay” immediately navigates to a locally generated confirmation; no charge or booking API is invoked, and confirmation email/booking code are mock values.
- The plan page displays Pro pricing/benefits as copy, not enforced entitlements. `/trip-plans` is itself auth-guarded even though the page contains an unauthenticated branch. Billing is a mock flow; if `VITE_STRIPE_TEST_PAYMENT_LINK` is configured, the browser opens that link, but no payment webhook or entitlement update was found.
- `find-my-tour-ui` plan limits and corporate approval rows are static marketing data. Their CTAs are anchors/email links rather than purchase or approval actions. The corporate panel does not let a coordinator approve, reject, or administer trips.

Evidence: [excursion catalog and filters](../../tour-planner-ui/src/excursions), [order summary](../../tour-planner-ui/src/excursions/OrderSummary.tsx), [payment page](../../tour-planner-ui/src/excursions/PaymentPage.tsx), [billing page](../../tour-planner-ui/src/pages/TripPlanBillingPage.tsx), and [corporate marketing panel](../../find-my-tour-ui/src/components/Products.tsx).

## 7. Commercial and operational constraints not enforced by the application

The following items in the B2B model are business assumptions, roadmap, or intended capabilities—not code-enforced rules found in this review:

- Subscription tiers, organization seats, team limits, and enterprise plan entitlements.
- Per-trip platform fees, commissions, seat pricing, and vendor subscriptions.
- Coordinator, finance approver, participant, and view-only role permissions as described in the B2B package.
- Checklist assignment, due dates, readiness state, and completion requirements.
- Budget approval thresholds, finance sign-off, consolidated spend analytics, and procurement controls.
- Managed group booking capacity, supplier quotes, vendor inventory, and commission settlement.
- Enterprise SSO, white-labeling, CRM/procurement/finance integrations, and data-retention configuration.
- Live disruption monitoring and proactive schedule-update SLAs.
- Forecasts, TAM/SAM/SOM estimates, revenue mix, CAC/payback, and margin projections.

Reference: [Corporate business model](Corporate-Model.md). These statements must not be presented as enforced product rules until implemented and tested.

## 8. Source-tree and deployment constraints

1. `tour-agent/services` and `tour-commerce/services` are parallel trees with observed behavioral differences. The current trip service in `tour-agent` enforces two open/free-trip rules and date checks that differ from the inspected `tour-commerce` copy. Identify the authoritative deployable tree and keep implementations synchronized.
2. In the reviewed Terraform API module, the concrete methods are auth methods configured with `authorization = "NONE"`; v1 destinations/excursions/bookings entries are resource placeholders. No trip, policy, or AI-proxy methods/integrations are demonstrated, and the module receives the auth handler Lambda. The CDK app also does not instantiate these services. Verify deployed routes, authorizers, Lambda versions, environment values, and runtime adapters rather than assuming source handlers are live.
3. V002 row-level security depends on per-request database identity context; verify connection/session configuration and actual database roles.
4. Source-level authentication expectations do not prove an API Gateway authorizer is applied to every route. Auth endpoints and protected product routes have different intended auth semantics; verify deployed configuration.
5. No Go `*_test.go` files were found under the reviewed `tour-agent/services` tree. The UI has one E2E spec focused on mocked auth/trip-plan responses; it does not verify server enforcement of B2B rules. Add assertion-based service, policy/tenant-isolation, RLS, AI privacy, and browser workflow tests before treating these rules as reliable production constraints.
6. Development API Gateway configuration enables data tracing with request/response body logging noted in its comment; production disables it. Verify logging, redaction, and retention settings in the actual deployment before sending sensitive trip content. See [API Gateway settings](../../tour-agent/terraform/modules/api-gateway/main.tf).

## 9. Suggested rule ownership for future maintenance

When a rule changes, record it in this document with:

1. A stable rule ID and plain-language statement.
2. Scope and actor (user, coordinator, company admin, traveler, supplier, or system).
3. Enforcement point (UI, API, database, external provider) and failure behavior.
4. Source file, migration, and test that prove the behavior.
5. Whether the rule is production-enabled, feature-flagged, or prototype-only.
6. Security/privacy implications and the owner responsible for review.

## Related documentation

- [Corporate business model](Corporate-Model.md) — intended product and commercial strategy.
- [Corporate implementation inventory](Corporate-Implementation-Inventory.md) — feature-by-feature implementation evidence and gaps.
