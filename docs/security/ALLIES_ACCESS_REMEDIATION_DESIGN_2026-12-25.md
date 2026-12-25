# ALLIES Security Remediation Design

**Date:** 2026-12-25  
**Status:** Design proposal only — not implemented, merged, or deployed  
**Decision basis:** Explicit access-policy decisions supplied by the project owner.

## 1. Approved access-policy decisions

| Surface / role | Approved policy | Security interpretation |
|---|---|---|
| ALLIES page | Dashboard | A dashboard surface is available without an operational-user session. It exposes only explicitly allowlisted aggregate indicators. |
| Viewer without an assigned unit | All units | Viewer remains read-only and may read all units. This is an explicit organization-wide read scope, not an accidental consequence of a null unit ID. |
| Operator | Own unit | Operator may read and perform permitted operational actions only within the operator's assigned unit. |
| n8n integration | All units | The integration identity may access all units, but only through explicitly granted integration capabilities and authenticated endpoints. |

These decisions define authorization policy. They do not authorize public exposure of detailed inventory, personal information, credentials, documents, or unrestricted mutation operations.

## 2. Security boundary and data classes

Separate the dashboard from authenticated operational data.

### Public dashboard
- No session is required for the dashboard route.
- Serve data only through a dedicated public-dashboard service/API.
- Return an allowlist of aggregate indicators: totals, percentages, high-level status distributions, and time-bucketed trends approved for publication.
- Do not return asset-level rows, asset codes/names, serial numbers, room/unit-level identifiable details, documents, calibration certificates, maintenance narratives, user data, or internal AI conversation content.
- Apply minimum aggregation thresholds where a small group could reveal an individual asset or operational event.
- Never implement the public response by calling an unrestricted internal summary and deleting fields afterward. Build a dedicated query/DTO that selects only approved aggregate fields.

### Authenticated operational data
- All non-public pages and APIs require a valid session or service identity.
- Authorization is enforced in the server-side service/data-access layer, not only in UI, middleware, or client filters.
- Every query must receive a resolved access context and apply its scope before data retrieval.
- A missing/invalid identity or unresolved scope must fail closed. The explicit Viewer-all policy is represented as a named ALL_UNITS_READ grant—not as null meaning all.

## 3. Authorization model

Resolve identity into a typed access context before invoking business services.

Suggested conceptual model (adapt to established project types):

    type AccessContext = {
      actorId: string;
      actorType: "user" | "service";
      role: "Viewer" | "Operator" | "Admin" | "SuperAdmin" | "Integration";
      unitScope: "ALL" | "ASSIGNED_UNIT" | "NONE";
      unitId?: string;
      capabilities: string[];
      source: "session" | "service_token";
    };

| Identity | Read scope | Write scope | Notes |
|---|---|---|---|
| Anonymous dashboard visitor | Public aggregate allowlist only | None | Separate public API; no internal service fallback |
| Viewer with unit assigned | All units | None | Per approved Viewer-all policy |
| Viewer without unit assigned | All units | None | Explicit ALL_UNITS_READ grant |
| Operator with valid unit | Assigned unit only | Assigned unit only, limited to existing Operator capabilities | Reject missing or invalid unit assignment |
| Admin | All units | Existing Admin capabilities | Preserve current permission definitions |
| Super Admin | All units | Existing Super Admin capabilities | Preserve current permission definitions |
| n8n integration identity | All units through approved integration endpoints | Only explicitly granted integration actions | Dedicated service identity and token, no human role impersonation |

Important distinctions:
- Viewer-all is read-only and does not imply Admin access.
- Operator scope is always unit-bound. No unit assignment means deny, not all.
- n8n-all means cross-unit visibility through integration contracts; it does not mean unrestricted database access or arbitrary writes.
- Admin and Super Admin capabilities must continue to be enforced independently of unit scope.

## 4. Remediation work packages

### R1 — Public dashboard isolation
1. Identify every route and component intended to be publicly reachable.
2. Create a dedicated public dashboard query/service and response schema.
3. Remove calls from public pages to internal ringkasanAllies, jawabAllies, or equivalent unrestricted operational functions.
4. Add an explicit public DTO allowlist and tests proving forbidden fields cannot appear.
5. Keep internal AI/chat, detailed asset lookup, calibration/maintenance details, and document access behind authentication.

### R2 — Centralized access-context resolution
1. Replace ambiguous unitTerkunci() null semantics with an explicit access-context resolver.
2. Resolve Viewer-without-unit to unitScope ALL and read-only capabilities.
3. Resolve Operator to unitScope ASSIGNED_UNIT only when a valid unit ID exists.
4. Reject unresolved roles, malformed profiles, invalid unit IDs, and unknown actor types.
5. Require service methods to receive the access context explicitly.

### R3 — Service-layer scope enforcement
1. Centralize query-scope construction for each data domain.
2. For ALL, omit the unit predicate only after authorization has explicitly granted all-unit access.
3. For ASSIGNED_UNIT, require a non-empty unit ID and apply it to every relevant query and nested relation.
4. For NONE, return no data / deny.
5. Prevent callers from supplying arbitrary unit IDs to bypass the resolved context.
6. Apply the same scope to counts, exports, search, AI tools, attachments, and background jobs.

### R4 — n8n integration hardening
1. Replace the single generic integration secret with a dedicated integration principal and individually rotatable credentials.
2. Explicitly grant the n8n principal all-unit read access for approved integration use cases.
3. Maintain an endpoint/action allowlist; do not grant arbitrary ORM or SQL access.
4. Separate read and write capabilities. Writes remain disabled unless a named workflow and exact permitted action are approved.
5. Store only hashed token identifiers where feasible; keep raw tokens in secret storage and never log them.
6. Add token rotation/revocation, last-used metadata, rate limits, request IDs, and audit events.
7. Validate payloads and response schemas; redact personal and sensitive fields.
8. Return 401 for missing/invalid credentials and 403 for authenticated but unauthorized actions.

### R5 — AI tool authorization
1. Pass the same access context into every ALLIES AI tool.
2. Apply scope inside each tool's data service; never rely on prompt instructions to enforce authorization.
3. Ensure tool results, citations, summaries, cached answers, and conversation context cannot contain data outside the actor's scope.
4. Public dashboard must not expose an unrestricted AI assistant.
5. Record tool name, actor/service identity, scope, and outcome in audit events without logging secrets or unnecessary personal data.

### R6 — Route and middleware coverage
1. Inventory all page routes, route handlers, server actions, exports, downloads, and integration routes.
2. Classify each as public aggregate, authenticated read, authenticated write, or service integration.
3. Apply the correct session/service authentication and authorization helper on every route.
4. Treat middleware as a supplementary perimeter, not the sole authorization control.
5. Ensure error, fallback, and degraded-mode paths never bypass authentication or scope checks.

## 5. Suggested API boundaries

| API boundary | Authentication | Scope | Allowed response |
|---|---|---|---|
| Public dashboard summary | None | Public aggregate allowlist | Approved aggregate DTO only |
| Internal ALLIES chat | User session | Role-derived scope | Scoped AI response |
| Internal asset/search/detail | User session | Role-derived scope | Scoped operational records |
| n8n integration summary | Service token | All units | Approved integration DTO |
| n8n integration chatbot/tools | Service token | All units, tool allowlist | Scoped tool results |
| Export/document endpoints | User session or explicitly authorized service identity | Role-derived scope | Authorized records/documents only |

Exact route names and response fields must be reconciled with the current source tree before implementation.

## 6. Required automated tests

### Public dashboard
- Anonymous request succeeds only on the public dashboard API.
- Response contains only allowlisted aggregate keys.
- Response never contains asset identifiers, names, serial numbers, unit-level rows, personal data, document URLs, or internal AI content.
- Internal asset/detail/chat endpoints reject anonymous requests.

### Viewer
- Viewer with a unit assignment can read all units (approved policy).
- Viewer without a unit assignment can read all units (approved policy).
- Viewer cannot create, update, delete, import, or perform Admin-only actions.
- Viewer-all access is represented explicitly and is not triggered by a null/missing scope accidentally.

### Operator
- Operator can read and perform permitted actions within the assigned unit.
- Operator cannot read or mutate another unit by changing query parameters, route IDs, request bodies, export filters, or AI prompts.
- Operator with missing/invalid unit assignment is denied.
- Nested relations, counts, search, downloads, and exports remain unit-scoped.

### n8n
- Missing, invalid, revoked, and expired tokens are rejected.
- Valid n8n identity can read all units only through approved integration endpoints.
- n8n cannot call arbitrary internal endpoints, access the database directly, or invoke unapproved write actions.
- Token rotation and revocation take effect.
- Audit events identify the integration principal without recording the raw token.

### Regression and leakage
- Test all route handlers, server actions, background jobs, AI tools, exports, and error/fallback paths.
- Use synthetic fixtures with unique canary values per unit to detect cross-unit leakage.
- Verify logs and error payloads do not expose secrets or unnecessary personal data.

## 7. Acceptance criteria

Remediation is ready for staging review only when:
1. Public dashboard data is served by a dedicated allowlisted aggregate path.
2. All internal data paths require a user session or authorized service identity.
3. Viewer-all and Operator-unit behavior match the approved matrix.
4. n8n has an explicit all-unit integration grant with endpoint/action restrictions.
5. Authorization is enforced in service/data-access functions.
6. Automated tests cover positive and negative cases above.
7. No secrets or sensitive production data are present in fixtures, logs, or test artifacts.
8. A source-level route inventory and test report are attached to the review.
9. Staging verification with synthetic data passes.

Production rollout requires a separate explicit approval. This design document does not authorize merge, deployment, production data access, or changes to repository visibility.

## 8. Implementation sequence

1. Confirm public dashboard field allowlist and aggregation thresholds.
2. Map existing ALLIES/STARS routes and all call sites of unitTerkunci, ringkasanAllies, jawabAllies, and integration helpers.
3. Implement access-context resolver and service-layer scope helpers.
4. Isolate the public dashboard API.
5. Harden n8n principal, token lifecycle, and endpoint allowlist.
6. Propagate access context into AI tools, exports, and background work.
7. Add and run automated tests using synthetic data.
8. Prepare a separate implementation PR for review; do not merge or deploy without explicit approval.

## 9. Non-goals and safeguards

- No database migration is specified by this design.
- No production data, credentials, or live endpoints are to be accessed for testing.
- No automatic changes to GitHub repository visibility.
- No merge, release, deployment, or production configuration changes.
- Existing role capabilities not covered by the approved decisions must be preserved pending a separate policy decision.
