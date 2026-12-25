# ALLIES — Approved Architecture Decisions
**Decision date:** 2026-12-25  
**Status:** Approved by project owner  
**Scope:** Architecture and operating constraints for the next design and implementation stages.

## 1. Technology stack
- Primary application language: TypeScript.
- Python: secondary language for focused data, analytics, automation, or ML workloads where it provides a clear benefit.
- ALLIES Core database: PostgreSQL.
- Use stable, supported releases; do not adopt canary or experimental versions for production.
- Validate compatibility with the existing STARS repository and deployment environment before selecting exact version pins or planning migrations.
- This decision does not authorize an immediate production migration or changes to STARS/EMAS databases.

## 2. Three AI subscriptions
- Claude Pro / Claude Code: primary implementation assistant for complex code changes, within the user's existing subscription limits.
- ChatGPT Go / Codex: architecture, task specifications, review, testing assistance, and coding where available within the existing plan limits.
- Google AI Plus / Gemini: manual use through the Gemini web application for independent review, research, and second opinions.
- Do not assume that a consumer subscription includes API access, CLI quota, or third-party agent integration.
- When a provider's included quota is exhausted, pause, defer, or use an available no-cost/manual alternative. Do not enable paid API billing or buy credits.

## 3. Access model: hybrid
- Public access is limited to explicitly approved, allowlisted aggregate dashboard information.
- Internal operational functions, AI assistant capabilities, detailed records, administrative tools, and development-agent workflows require authentication and authorization.
- Enforce authorization at the API/data-access layer, not only in the user interface.
- Apply role-based access and unit-level data scope where relevant.
- No public endpoint may expose identifiable, sensitive, or row-level operational data unless separately reviewed and explicitly approved.

## 4. Cost governance: strict
No additional expense may be incurred without the project owner's explicit prior approval. This includes:
- paid API usage, credits, or token purchases;
- subscription upgrades or additional seats;
- paid hosting, databases, queues, monitoring, storage, or other infrastructure;
- paid domains, certificates, or third-party services.

Prefer existing subscriptions, current infrastructure, and free/open-source options. If a proposed solution requires payment, stop and present the purpose, alternatives, estimated cost, and operational impact for approval before enabling it.

## 5. Security and delivery guardrails
- Keep STARS, EMAS, and other operational systems as separate domains with authenticated, scoped APIs.
- Do not give AI agents unrestricted production shell/SSH access or direct production database access.
- Development agents work in isolated branches/workspaces, add tests, and submit pull requests.
- Use staging and human approval before production deployment or data migration.
- Preserve existing application behavior during staged migration; do not rebuild or move all existing modules at once.
- Record decisions, risks, approvals, and changes in the repository.

## 6. Immediate next steps
1. Review and secure repository visibility and access controls; the project owner indicated the repository may be made private. No visibility change is performed by this decision record.
2. Review the current STARS/ALLIES baseline and validate authentication, public dashboard boundaries, and unit-level authorization.
3. Produce a detailed target architecture and migration plan consistent with these decisions.
4. Define API contracts and data ownership for STARS, EMAS, and ALLIES Core.
5. Prepare a phased, testable implementation backlog. No production changes are authorized by this record alone.

## 7. Explicitly not authorized
- Any additional paid service, API billing, credits, or subscription upgrade.
- Production deployment, production database migration, or changes to production access controls.
- Merging this decision record or any implementation pull request without human review and approval.
- Changing repository visibility or modifying the existing root-level project documents.
