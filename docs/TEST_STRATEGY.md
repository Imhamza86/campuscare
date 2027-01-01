# CampusCare — Test Strategy

## 1. Quality objective

Tests must prove that the workflow is correct, permissions are enforced, history is preserved, and the product remains usable under ordinary failure conditions. A green unit-test suite alone is not evidence of release readiness.

## 2. Test layers

| Layer | What to verify | Examples |
| --- | --- | --- |
| Unit | Pure domain rules | Allowed status transitions, priority rules, validation |
| Integration | Database and service behaviour | Transactional report + history write, membership checks |
| API/contract | Request/response and error semantics | Invalid payload, stale version, forbidden access |
| End-to-end | Real user journeys | Submit, triage, assign, resolve, reopen |
| Security | Abuse and boundary cases | IDOR, privilege escalation, upload bypass, XSS |
| Accessibility | Assistive and keyboard usability | Labels, focus, contrast, dialog behaviour |
| Performance | Expected pilot workload | Queue filters, report list, dashboard queries |
| Resilience | Failure handling | Notification provider unavailable, retry, duplicate request |

## 3. Critical scenarios

### Reporting
- Valid report creates one record and one initial status event.
- Invalid or cross-campus location/category is rejected.
- Repeated request with same idempotency key does not create duplicates.
- Upload of disallowed type, oversized file, or mismatched content is rejected.

### Authorisation
- Reporter can read own report.
- Reporter cannot read another user's private report unless policy explicitly allows it.
- User from campus A cannot access campus B records.
- Reporter cannot triage, assign, or resolve.
- Operator cannot administer memberships without explicit permission.
- Internal notes are excluded from all reporter-facing outputs.

### Workflow
- Every allowed transition succeeds.
- Every unlisted transition fails.
- Required reasons and resolution summaries are enforced.
- Concurrent updates do not silently overwrite each other.
- Reopening preserves the earlier resolution event.

### Reliability
- Report is persisted if notification delivery fails after commit.
- Worker retries are idempotent.
- A failed file upload does not leave an apparently valid attachment.
- Error states provide a safe retry path without accidental duplicate submission.

## 4. CI quality gates

Recommended required checks:
1. Formatting and lint.
2. Static type checking (where language supports it).
3. Unit and integration tests.
4. Build.
5. Dependency and secret scanning.
6. Migration validation against a clean database.
7. End-to-end smoke tests in a disposable environment.

Do not make a check required until it is reliable and documented. Do not suppress failures without an issue and an owner.

## 5. Test data

- Use synthetic users, campuses, reports, and attachments.
- Include at least two campuses and multiple roles to expose scope bugs.
- Never copy production personal data into local or CI environments.
- Keep fixtures deterministic and resettable.
- Include edge cases: long descriptions, unicode, empty optional fields, deleted/deactivated users, concurrent changes, and timezone boundaries.

## 6. Accessibility test pass

- Keyboard-only pass through all MVP journeys.
- Screen-reader spot checks for form labels, validation, status changes, and dialogs.
- Automated accessibility scan plus manual review.
- Text zoom/reflow and high-contrast checks.
- Reduced-motion behaviour.

## 7. Definition of done

A feature is done only when:
- Acceptance criteria are met.
- Relevant automated tests pass.
- Permission checks and negative cases are tested.
- Loading, empty, error, and success states exist.
- Accessibility requirements are met.
- Documentation and API contracts are updated.
- No secret or sensitive data is exposed.
- Reviewer has approved the change.
