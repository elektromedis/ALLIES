# STARS API Route Security Audit — 2026-12-25

## Status and scope

Static source-code review of the public `elektromedis/STARS` repository, default branch `main`, at baseline commit `49262c1418d1632810f9c5d7f64401ea84a7bd8d`.

This is a route-level triage, not a penetration test or runtime verification. No production endpoint, VPS, database, n8n instance, environment variable, credential, or live user session was accessed. Findings below describe source behavior and require staging verification. This pass enumerated App Router `route.ts` files and inspected selected handlers; it is not yet a proof that every handler and every called helper is safe.

## Executive summary

The API surface contains both intentionally public endpoints and authenticated operational endpoints. The most important distinction for ALLIES integration is that public dashboard/lookup APIs are not equivalent to a safe internal integration contract.

Priority issues to resolve before ALLIES consumes STARS data:

1. Establish explicit public-data allowlists and ensure public endpoints cannot become an alternate path to detailed inventory or operational records.
2. Enforce session, role, and unit scope in every authenticated route and its data query—not only in page middleware.
3. Treat bearer-token integration endpoints as separate machine identities with least-privilege read/write scopes and unit allowlists.
4. Review public report tracking and approval flows as bearer-capability workflows, including token entropy, one-time use, throttling, and response minimization.
5. Add automated anonymous / role / unit-isolation tests and run them in CI and staging.

## Findings

### API-01 — Public asset lookup exposes selected inventory details
**Severity: High (data classification dependent)**  
**Route:** `GET /api/alat/cari`

The handler explicitly documents itself as public and returns up to 20/100 active asset matches. Returned fields include inventory code, asset name, brand, model, serial number, condition, photo filename, unit ID/name, room/location, and calibration status. Search supports free text, exact code/serial/asset number, and ASPAK code. It calls `unitTerkunci()`, but for anonymous callers or callers without a locked unit the query can be cross-unit; an optional unit parameter narrows but does not establish authorization.

**Risk:** The endpoint may disclose serial numbers, room/location, unit mapping, condition, and calibration status at scale. The public asset lookup may be intentional for QR/inventory display, but its field set and query surface need an explicit data owner decision.

**Recommendation:** Define a minimal public DTO (e.g. public display name and non-sensitive status only); remove serial number and internal identifiers unless justified; separate QR lookup from broad search; rate-limit and monitor; ensure public query cannot enumerate all units or large result sets. Keep richer details behind `sesiApi("Viewer")` and unit scope.

### API-02 — Public aggregates and package endpoints need explicit disclosure review
**Severity: Medium–High (data classification dependent)**  
**Routes:** `GET /api/nilai-per-kategori`, `/api/nilai-per-tahun`, `/api/nilai-per-unit`, `/api/paket`

These handlers call `resolveFilter()` and query functions without visible session enforcement in the route. The package endpoint returns a paginated package list; the numeric endpoints return values grouped by category, year, or unit. Export route `/api/dataset/[slug]` does call `tolakEkspor()`, but the three JSON summary routes and package list do not show that check.

**Risk:** Unauthenticated access may reveal procurement planning values, package names, unit-level allocations, and other internal planning data. Whether this is a vulnerability depends on whether those datasets are intentionally public and what the query helpers expose.

**Recommendation:** Classify each field and dataset. Public dashboard should use a separate allowlisted aggregate endpoint. Require `sesiApi` for detailed package rows and unit-level drilldowns. Test anonymous access explicitly.

### API-03 — Public report tracking is a capability-token design and needs abuse controls
**Severity: Medium**  
**Routes:** `POST /api/lapor`, `POST /api/lapor/lacak`, `POST /api/lapor/[nomor]/setujui`, `GET /api/lapor/[nomor]/pdf`

The public report creation route accepts multipart input and delegates to `simpanLaporan`. Tracking accepts up to 50 (number, code) pairs and returns report status, asset name/code, unit, work-order status, and sign-off names/timestamps when the supplied tracking code matches. Approval accepts a tracking code and a name, checks technician sign-off, then creates reporter electronic sign-off. The PDF route supports a tracking code or a Viewer session.

**Risk:** This is intentionally account-free, but its security rests on the secrecy and entropy of tracking codes, validation of uploads, rate limits, and minimization of status metadata. Approval is a state-changing operation using a bearer code.

**Recommendation:** Verify code generation uses a cryptographically secure random source and adequate entropy; store only a hash if feasible; enforce expiry/revocation or one-time approval; rate-limit by IP and token; add request size/type limits and abuse monitoring; avoid exposing unnecessary unit/asset details to the public. Verify PDF route checks the same capability securely.

### API-04 — Calendar feed is a long-lived bearer secret
**Severity: Medium**  
**Route:** `GET /api/kalender/[token]`

The route resolves a user by `tokenKalender` and returns an iCalendar feed covering a rolling historical/future window. The URL token itself grants access; there is no interactive session check in this handler.

**Risk:** Anyone obtaining the URL can read calendar events until the token is revoked or changed. Viewer scope is derived from the user's unit name; other roles receive unscoped events.

**Recommendation:** Treat the URL as a password: generate high-entropy tokens, store hashes where practical, provide revoke/rotate controls, avoid logging full URLs, use private/no-store cache policy where possible, and confirm event data is appropriate for external calendar providers. Verify that the role-to-unit scope is intended.

### API-05 — Public photo and document handlers require access-policy review
**Severity: Medium (depends on whether files are public)**  
**Routes:** `GET /api/alat/foto/[nama]`, `GET /api/imms/cms/media/[nama]`, `GET /api/jdih/[id]/berkas`, plus authenticated document routes.

Asset photo handler serves any file referenced by an active asset or HTA product and explicitly describes it as public. CMS media has a conditional public/private check. JDIH regulation attachment is served for active regulation records. Other document handlers call `auth()` and/or `unitTerkunci()`; these should be checked for consistent 404/403 behavior and unit association.

**Risk:** Uploads may contain labels, room identifiers, staff details, or other non-public material even if the file name is opaque.

**Recommendation:** Separate public marketing/reference media from operational asset attachments. Enforce file classification at upload time and retrieval time. For private files, verify owning asset's unit against the current session scope. Use attachment disposition and content-type hardening as appropriate.

### API-06 — Unit-scoped access is not uniformly evident from route-level checks
**Severity: High until verified**  
**Routes needing helper-level verification:** `/api/alat/cari`, `/api/alat/dokumen/[id]`, `/api/dokumen/[id]`, `/api/kalibrasi/[id]/sertifikat`, `/api/kalibrasi/ekspor`, `/api/kalibrasi/presentasi`, `/api/monitoring/[kode]/ekspor`, `/api/pemeliharaan/foto/[nama]`, `/api/imms/laporan`, `/api/imms/penghapusan`, `/api/imms/promotif/[berkas]`.

Several handlers call `auth()`, `sesiApi()`, or `unitTerkunci()`, but the security outcome depends on how missing/invalid unit assignments are resolved and whether the loaded record is checked against that scope. Route-level import/use alone does not prove record-level authorization.

**Recommendation:** Centralize a fail-closed resource authorization helper and use it after loading only the minimum owner/unit metadata. Unknown role, malformed unit assignment, and missing unit relationship must deny access for roles that require a unit. Add cross-unit object-ID tests for every file/record endpoint.

### API-07 — IoT ingestion is token-authenticated and should be isolated from user-facing API credentials
**Severity: Medium**  
**Route:** `POST /api/iot/bacaan`

The handler resolves a sensor using a token hash and updates sensor readings/related state. This is an appropriate device-identity pattern in principle, but the token lifecycle, replay handling, payload validation, and sensor-specific rate limits must be reviewed in the helper and schema.

**Recommendation:** Keep sensor tokens separate from ALLIES/n8n credentials; scope each token to one sensor; support revocation/rotation; validate timestamp and payload ranges; prevent replay where applicable; never log raw tokens.

### API-08 — Integration APIs remain a distinct high-risk trust boundary
**Routes:** `/api/integrasi/allies`, `/api/integrasi/alat`, `/api/integrasi/kegiatan`, `/api/integrasi/permintaan`

See the separate token-scope migration review in `docs/security/ALLIES_N8N_TOKEN_SCOPE_MIGRATION_PLAN_2026-12-25.md`. Existing shared integration credential behavior includes cross-unit reads and a write path. Do not rotate or rename existing environment variables until all STARS–SMART MFK and n8n consumers are mapped and staged.

## Positive controls observed

- `/api/bukti` and `/api/bukti/[id]` use `sesiApi` for upload/read/delete operations.
- `/api/hta/cari` uses `sesiApi("Viewer")`.
- `/api/imms/keluhan` uses `sesiApi("Viewer")` before creating a work request.
- `/api/imms/profil/foto/[id]` checks the current session and active user before returning a profile photo.
- `/api/imms/promotif/[berkas]` and `/api/imms/laporan` use role/session helpers (with a special Dosen branch).
- `/api/kalender/[token]` uses a per-user token rather than a shared static credential.
- `/api/lapor/lacak` uses a tracking code and returns a reduced status DTO rather than reporter contact/complaint details.

These are source observations, not runtime-tested assurances.

## ALLIES integration policy

Until the route audit and staging tests are complete:

1. ALLIES must not call public STARS endpoints to obtain detailed inventory, serial numbers, unit/room-level details, work orders, or calibration records.
2. ALLIES should use a dedicated machine identity with read-only scope by default; write operations must use a separate credential and explicit allowlist.
3. Every integration response must have a documented schema, data classification, purpose, retention rule, and unit scope.
4. Do not expose STARS database credentials to ALLIES. Use authenticated server-to-server APIs.
5. Do not use a public aggregate endpoint as a substitute for role authorization.
6. Do not change production credentials or workflow configuration as part of this audit.

## Next validation work

- Inspect every remaining handler and its called helper, including all `/api/admin/*` routes.
- Trace `tolakEkspor()`, `resolveFilter()`, `unitTerkunci()`, `simpanLaporan()`, file upload validators, calendar token generation/revocation, and IoT token lifecycle.
- Build a route matrix: method, public/authenticated, minimum role, unit scope, read/write, sensitive fields, rate limit, audit event.
- Add automated tests for anonymous access, Viewer scoped/unscoped, Operator own-unit, Admin, Super Admin, malformed unit assignment, and cross-unit IDOR.
- Run tests in CI and staging with synthetic data before considering any production rollout.
