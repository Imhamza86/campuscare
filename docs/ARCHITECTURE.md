# CampusCare — Architecture

- **Status:** Proposed logical architecture
- **Decision rule:** Keep this document technology-neutral until the repository's intended stack, hosting, and identity requirements are confirmed.

## 1. Architecture goals

- Protect campus and user data through server-side authorisation.
- Keep the report lifecycle and business rules independent of UI details.
- Make state changes auditable and notifications retry-safe.
- Support a small campus pilot without designing a premature enterprise platform.
- Keep deployment, migrations, and local development reproducible.

## 2. Logical components

```mermaid
flowchart TD
  U[Reporter / Staff / Admin] --> WEB[Responsive Web Client]
  WEB --> API[Application API]
  API --> AUTH[Identity & Session Layer]
  API --> DOMAIN[Application / Domain Services]
  DOMAIN --> DB[(Relational Database)]
  DOMAIN --> FILES[Private Evidence Storage]
  DOMAIN --> EVENTS[Transactional Event / Outbox]
  EVENTS --> WORKER[Background Worker]
  WORKER --> NOTIFY[Approved Notification Provider]
  ADMIN[Operational Admin] --> WEB
  API --> OBS[Logs, Metrics, Traces]
  WORKER --> OBS
```

The diagram is conceptual. It does not imply that a worker, event bus, or provider has already been selected or deployed.

### Web client
- Renders role-appropriate screens and forms.
- Performs client-side usability validation, but never acts as the security boundary.
- Handles loading, empty, retry, and error states.
- Does not contain service-role keys or privileged credentials.

### Application/API layer
- Authenticates the caller.
- Authorises every resource operation against user, role, campus, and resource ownership.
- Validates input and state transitions.
- Applies business rules in application/domain services.
- Writes domain changes and audit/outbox records transactionally where supported.

### Persistence
- Stores users, memberships, reports, assignments, status history, locations, categories, and audit events.
- Uses foreign keys, constraints, and indexes to preserve integrity.
- Separates private staff notes from reporter-visible updates.

### Evidence storage
- Private by default.
- Upload policy validates size, content type, and ownership.
- Access is mediated by an authorised endpoint or short-lived signed URL.
- Never trust a filename or browser-supplied MIME type as proof of content.

### Background processing
- Sends notifications after the underlying transaction commits.
- Uses retries with bounded backoff and idempotency.
- A failed notification must not roll back a successfully submitted report.
- Avoid adding a queue until actual workload or reliability needs justify it; an outbox plus worker is a sound path.

## 3. Domain boundaries

| Module | Owns | Must not own |
| --- | --- | --- |
| Identity & membership | Users, sessions, campus memberships, roles | Report workflow decisions |
| Reporting | Report creation, evidence metadata, reporter view | Staff-only administration |
| Triage | Classification, priority, duplicate decisions | Authentication |
| Work management | Team/assignee, status transitions, resolution | UI presentation |
| Notifications | Delivery preferences and notification attempts | Source-of-truth report status |
| Administration | Campus configuration, categories, locations, role administration | Bypassing audit or access checks |
| Analytics | Aggregated operational measures | Mutating operational records |

## 4. Trust boundaries

1. Browser to API: all inputs are untrusted.
2. API to database: use least-privilege credentials and parameterised queries/ORM-safe operations.
3. API to object storage: enforce scoped access and short-lived upload/download permissions.
4. Worker to notification provider: isolate provider credentials and avoid sending private notes.
5. Staff roles: staff membership is campus-scoped; a role in one campus does not grant access to another.

## 5. Core request flow

**Create report**
1. Validate session and active campus membership.
2. Validate payload and optional evidence metadata.
3. Apply idempotency key to avoid duplicate creation on retries.
4. Insert report and initial status event in one transaction.
5. Insert notification outbox event in the same transaction.
6. Return report reference and current status.
7. Worker processes notification asynchronously.

**Change status**
1. Authenticate and authorise actor against report campus and role.
2. Load current report state.
3. Validate requested transition and required reason/summary.
4. Update report and append status/audit event atomically.
5. Commit, then notify affected users asynchronously.

## 6. Data integrity and concurrency

- Use a transaction for a report mutation and its audit event.
- Use optimistic concurrency (version field or expected current state) for concurrent staff updates.
- Enforce uniqueness for public report references within the chosen scope.
- Use database constraints for required relationships and valid enum-like values where appropriate.
- Do not hard-delete operational history through ordinary UI actions.

## 7. Technology selection criteria

Choose the stack only after answering:
- What language/framework is already familiar and maintainable for the team?
- What hosting and database services are available and affordable?
- Does the institution require a specific identity provider or data region?
- Can the stack support server-side authorisation, secure file storage, migrations, and automated tests?
- Can a new contributor run the project from a documented setup?

Do not select a framework because it is fashionable. Prefer the smallest stack that satisfies the requirements and can be operated safely.

## 8. Architectural risks

| Risk | Mitigation |
| --- | --- |
| Client-only role checks | Enforce access in API/database policy; test direct API calls |
| Status changes without history | Transactional status/audit writes and integrity tests |
| Notification duplicates | Outbox, idempotency, delivery attempt tracking |
| Public evidence URLs | Private storage and scoped access |
| Cross-campus data leakage | Campus-scoped queries and negative authorisation tests |
| Premature microservices | Start as a modular monolith unless measured scale requires separation |
| Unclear domain ownership | Keep module interfaces and ADRs current |

## 9. Architecture review checklist

- [ ] Every API operation has an identified authentication and authorisation rule.
- [ ] Business rules are not duplicated inconsistently across screens.
- [ ] Report changes and audit events are atomic.
- [ ] Private notes and evidence are protected.
- [ ] Database migrations are versioned and reversible where practical.
- [ ] Logs do not contain passwords, tokens, private notes, or unnecessary personal data.
- [ ] Failure and retry behaviour is documented.
- [ ] No technology-specific decision is presented as final without an ADR.
