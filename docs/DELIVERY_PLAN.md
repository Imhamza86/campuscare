# CampusCare — Delivery Plan

- **Status:** Proposed plan; dates are intentionally not invented.
- **Delivery approach:** Small, demonstrable increments with a working end-to-end slice early.

## Phase 0 — Discovery and decisions

**Outcome:** approved problem, user roles, campus workflow, and technical constraints.

- Confirm the campus sponsor and pilot users.
- Validate reporter visibility and anonymity policy.
- Confirm campus, location, category, team, and priority definitions.
- Confirm hosting, identity, database, file storage, and notification constraints.
- Select stack through an ADR.
- Review privacy, retention, and security requirements.

**Exit gate:** product owner signs off on MVP scope and unresolved high-risk decisions have owners.

## Phase 1 — Repository and engineering foundation

**Outcome:** reproducible development environment and safe delivery pipeline.

- Establish app structure and package/dependency policy.
- Add environment configuration validation and example env file.
- Add formatting, lint, type checking, tests, and build checks.
- Add database migration workflow and synthetic seed data.
- Add error handling, request IDs, and baseline logging.
- Add preview/staging deployment and rollback notes.

**Exit gate:** a new contributor can run the app from documented instructions; CI passes on a clean checkout.

## Phase 2 — Identity and campus boundaries

**Outcome:** users and roles are scoped correctly.

- Authentication and session lifecycle.
- Campus memberships and role model.
- Server-side authorisation middleware/policies.
- Admin bootstrap and safe role assignment.
- Cross-campus and privilege escalation tests.

**Exit gate:** negative authorisation tests pass before report data is introduced.

## Phase 3 — Reporting vertical slice

**Outcome:** a reporter can submit and track an issue.

- Campus locations and categories.
- Report creation and validation.
- Optional private evidence upload.
- Reporter list, detail, status, and timeline.
- Idempotent creation and audit events.

**Exit gate:** end-to-end report journey passes on mobile and desktop.

## Phase 4 — Staff operations

**Outcome:** maintenance staff can process reports reliably.

- Staff queue and filters.
- Triage, priority, duplicate handling.
- Team/operator assignment.
- Validated status transitions.
- Public updates and private notes.
- Resolution and reopening.

**Exit gate:** complete lifecycle and access matrix tests pass.

## Phase 5 — Notifications and operational insight

**Outcome:** users are informed and administrators can manage workload.

- Notification outbox and retry-safe delivery.
- Approved notification channels and templates.
- Queue ageing, status distribution, response-time measures.
- Export only if a clear authorised use case exists.

**Exit gate:** provider failure does not lose reports; metrics reconcile with source records.

## Phase 6 — Pilot hardening and launch

**Outcome:** controlled pilot with support and rollback.

- Accessibility and usability review.
- Security review and dependency audit.
- Load test expected pilot workload.
- Backup restore drill.
- Privacy notice, retention policy, and support process.
- Staff training and pilot communications.
- Monitor pilot feedback and prioritise defects.

**Exit gate:** release checklist in OPERATIONS.md is approved by the named owner.

## Milestone tracking

Track work as issues or project-board items. Every task should have:
- a user or operational outcome;
- acceptance criteria;
- an owner;
- dependencies;
- test expectations;
- a link to the relevant requirement or ADR.

Avoid estimating dates until scope, team availability, and deployment constraints are known.

## Deferred decisions

Do not add QR scanning, asset management, AI classification, multi-campus federation, or complex SLA automation before the core report lifecycle is stable and validated.
