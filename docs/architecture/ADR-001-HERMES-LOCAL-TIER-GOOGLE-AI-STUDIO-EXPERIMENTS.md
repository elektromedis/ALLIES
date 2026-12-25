# ADR-001: Hermes Local Tier and Google AI Studio Experimentation

- Status: Proposed
- Date: 2026-12-25
- Scope: ALLIES Core AI provider architecture
- Decision owners: ALLIES project owner and authorized RSUD stakeholders

## Context

ALLIES is the central AI platform for RSUD Cipayung. It has two capability domains:
1. Business Intelligence: answers operational questions using authenticated, scoped APIs from STARS, EMAS, and future RSUD applications.
2. Development Intelligence: coordinates development work with coding assistants and repository workflows under human review.

The project must remain affordable-first. Existing subscriptions may be used through their normal interfaces, but no new paid API, credit, plan, or infrastructure spend may be introduced without explicit approval.

The confirmed meaning of Hermes in this decision is a local Hermes model family served through Ollama. It is not a decision to deploy Hermes Agent as the central orchestrator.

## Decision

1. ALLIES Core remains the sole control plane and orchestrator. It owns identity, policy, routing, provider selection, task state, audit events, and approval gates.
2. Hermes served locally through Ollama is a required provider tier in the target architecture. The system must have a local-provider adapter and a health/capability check. "Required tier" means the local path is a supported, deployable capability; it does not mean every task must run locally or that every deployment has sufficient hardware for every model.
3. Google AI Studio is an experimentation and evaluation environment for Gemini models, prompts, structured output, function calling, and multimodal prototypes. It is not a production runtime dependency and does not become the ALLIES orchestrator.
4. Claude and Codex remain development assistants accessed through the user's existing subscriptions and supported interfaces. Do not assume subscription access grants an API entitlement or permit hidden API use.
5. Gemini production/API integration is deferred. It requires a separate explicit approval covering data classification, provider terms, API credential handling, cost controls, and deployment design.
6. STARS, EMAS, and future RSUD systems remain separate operational applications. ALLIES accesses them through authenticated, least-privilege APIs, never by direct production database access.
7. Provider failure must not silently weaken authorization or fabricate equivalence. If local inference cannot safely or adequately complete a task, ALLIES must explain the limitation and request an approved alternate route or human action.

## Provider responsibilities

| Component | Responsibility | Not responsible for |
|---|---|---|
| ALLIES Core | Identity, authorization, routing, policy, task orchestration, approvals, audit | Owning STARS/EMAS business rules |
| Hermes via Ollama | Local inference for tasks supported by the selected model and hardware | Global authorization or unrestricted database access |
| Google AI Studio | Experimentation, prompt/model evaluation, prototype validation | Production orchestration or automatic production data access |
| Claude / Codex | Human-directed coding, review, and development tasks | Unapproved production deployment |
| STARS / EMAS connectors | Scoped operational data/actions via APIs | Provider selection or AI policy |

## Routing policy

- Classify every request before selecting a provider: task type, sensitivity, required tools, output format, and authorization scope.
- Default eligible internal-data tasks to the local tier when local capability and performance are sufficient.
- Do not send patient-identifiable, employee-sensitive, credential, or otherwise restricted data to an external experiment or cloud provider unless a separately approved policy explicitly permits it.
- Public or synthetic test data may be used in Google AI Studio for experiments.
- Cloud escalation is opt-in and policy-gated; no automatic escalation of restricted content.
- Record provider, model identifier, routing reason, policy decision, latency, outcome, and cost metadata where available. Never log secrets or full sensitive prompts by default.
- Expose provider health and model availability to administrators. A failed local provider must not cause an unapproved cloud fallback.

## Technical design constraints

- TypeScript is the primary implementation language for ALLIES Core; Python is a supporting language for suitable data/ML workloads.
- PostgreSQL is the target database for standalone ALLIES Core. This does not authorize migration of STARS or EMAS databases.
- Define a provider-neutral TypeScript contract (for example, `AIProvider`) with explicit capabilities, health checks, request metadata, timeouts, cancellation, and normalized errors.
- Implement the Ollama adapter behind that contract. Keep model names and local endpoint configuration in server-side environment/configuration, never in browser code.
- Use allowlisted tools and scoped connector credentials. The model must not choose or enlarge its own authorization scope.
- Separate inference from tool execution: ALLIES authorizes and executes tools; the model only proposes tool calls.
- Keep model output untrusted. Validate structured output with schemas and validate every tool argument server-side.
- Apply request size limits, timeouts, concurrency limits, and bounded context/output budgets.
- Add tests for provider unavailable, malformed output, timeout, prompt injection, tool scope violations, and denied cloud escalation.

## Local-tier readiness criteria

Hermes/Ollama is not production-ready solely because a model can answer a chat prompt. Before enabling it for real users, verify:
- Exact Ollama model identifier, quantization, license, and provenance are recorded.
- Host OS, CPU, RAM, GPU/VRAM, disk capacity, and concurrency are measured.
- Context length and practical latency are benchmarked on representative synthetic tasks.
- Model capability is evaluated for Indonesian language, structured JSON, tool-call reliability (if used), and refusal behavior.
- No production secrets or sensitive datasets are used in experiments.
- Health checks, service restart behavior, access controls, logs, and resource limits are documented.
- A documented degraded mode exists when Ollama is offline.

## Delivery plan

### Phase 0 — Architecture and inventory
- Record the exact Ollama model, version, endpoint, machine capacity, and current use.
- Keep the Hermes model as the local provider target; do not select a larger model until hardware benchmarks exist.
- Inventory current ALLIES code and any existing STARS-embedded ALLIES behavior. Preserve the existing module during migration.

### Phase 1 — Provider foundation
- Add provider-neutral TypeScript interfaces and normalized result/error types.
- Add Ollama adapter and health check, initially in development/staging only.
- Add admin-only provider status/configuration; never expose provider secrets.
- Add unit tests using mocked provider responses.

### Phase 2 — Safe local pilot
- Use synthetic or explicitly approved non-sensitive data.
- Benchmark quality, latency, memory, concurrency, and stability.
- Start with read-only tasks and no write-capable tools.
- Require human review for generated operational conclusions.

### Phase 3 — Scoped business connectors
- Connect STARS/EMAS through authenticated, read-only, purpose-specific APIs first.
- Enforce user scope in ALLIES before any provider receives context.
- Add cross-unit isolation and audit tests.
- Add write actions only as separately reviewed workflows with explicit approval.

### Phase 4 — Experiment evaluation
- Use Google AI Studio with public/synthetic data to compare Gemini against the local baseline.
- Store experiment prompts, expected outputs, evaluation criteria, and results in project documentation.
- Do not wire AI Studio into production. Any later Gemini API proposal requires a new approval decision.

### Phase 5 — Development Intelligence
- Add controlled repository/workspace orchestration for Claude and Codex workflows.
- Use isolated branches/workspaces, tests, pull requests, and human review.
- Production deployment remains a separate human-approved action.

## Explicit non-goals

- Replacing ALLIES Core with Hermes.
- Deploying Hermes Agent as a second global orchestrator.
- Automatically connecting Google AI Studio or Gemini API to production.
- Purchasing API credits, subscriptions, GPU servers, or additional infrastructure.
- Migrating STARS or EMAS wholesale into the ALLIES database.
- Giving models direct database access, unrestricted shell access, or production write permissions.

## Open items before implementation

1. Exact Ollama model tag and version currently installed.
2. Ollama host location and hardware specification.
3. Whether Ollama is reachable only on the host, within a private network, or through a secured remote endpoint.
4. Initial pilot tasks and approved synthetic dataset.
5. Operational owners and approval policy for any future write-capable action.

## Consequences

Positive:
- Preserves a local inference path and supports privacy-conscious workflows.
- Keeps ALLIES independent from any single model vendor.
- Allows Gemini experiments without production coupling or mandatory API spend.
- Creates a clear separation between model inference, authorization, and business-system access.

Trade-offs:
- Local model quality and throughput depend on hardware and model selection.
- Maintaining provider adapters and evaluation tests adds engineering work.
- Some complex tasks may need a human-approved external provider or remain unsupported locally.
