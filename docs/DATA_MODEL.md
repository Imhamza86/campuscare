# CampusCare — Data Model

- **Status:** Logical model; physical schema is pending stack selection.
- **Principle:** Store operational truth once, preserve its history, and scope access to a campus.

## 1. Core entities

| Entity | Purpose | Key fields (conceptual) |
| --- | --- | --- |
| User | Authenticated person | id, display_name, email, account_state, created_at |
| Campus | Tenant / institution boundary | id, name, slug, state |
| Membership | User's relationship to a campus | id, user_id, campus_id, role, state |
| Location | Place within a campus | id, campus_id, parent_id, name, code, active |
| Category | Issue classification | id, campus_id or global scope, name, description, active |
| Report | Main issue record | id, public_reference, campus_id, reporter_id, location_id, category_id, title, description, priority, status, version, created_at, updated_at |
| Assignment | Work ownership history | id, report_id, team_id, assignee_id, assigned_by, assigned_at, ended_at |
| Team | Maintenance group | id, campus_id, name, active |
| StatusEvent | Status lifecycle history | id, report_id, from_status, to_status, actor_id, reason, created_at |
| ReportUpdate | Reporter-visible update | id, report_id, author_id, body, created_at |
| InternalNote | Staff-only note | id, report_id, author_id, body, created_at |
| Attachment | Evidence metadata | id, report_id, uploader_id, storage_key, media_type, size_bytes, checksum, created_at |
| AuditEvent | Security/administrative record | id, campus_id, actor_id, action, resource_type, resource_id, metadata, created_at |
| NotificationOutbox | Durable notification intent | id, event_key, recipient_id, template_key, payload_reference, state, attempts, next_attempt_at |

These are logical entities, not final table names or migration instructions.

## 2. Relationships

- A user may have memberships in multiple campuses.
- A campus has many locations, teams, reports, and optionally campus-specific categories.
- A report belongs to exactly one campus and has one reporter.
- A report has one current status and many status events.
- A report may have multiple assignments over time; at most one active assignment should exist unless the workflow explicitly supports co-ownership.
- A report may have multiple attachments, reporter-visible updates, and internal notes.
- Audit events reference an actor and resource but should remain useful if an account is later deactivated.

## 3. Data ownership and visibility

| Data | Reporter | Assigned operator | Triage coordinator | Campus admin |
| --- | --- | --- | --- | --- |
| Own report details | Read | Read if in scope | Read if in scope | Read if in scope |
| Other reporters' details | No by default | Only if operationally necessary | Only if operationally necessary | Policy-defined |
| Public updates | Read | Read/write | Read/write | Read |
| Internal notes | No | Read/write in scope | Read/write in scope | Policy-defined |
| Attachments | Own/authorised report | In-scope report | In-scope report | Policy-defined |
| Audit events | Limited user-facing history | Relevant operational events | In-scope events | In-scope administrative events |

A role is not sufficient by itself: campus membership and resource scope must also be checked.

## 4. Report state machine

| Current state | Allowed next state | Required condition |
| --- | --- | --- |
| SUBMITTED | TRIAGED | Coordinator classifies report |
| SUBMITTED | NEEDS_INFORMATION | Clarification question recorded |
| SUBMITTED | DUPLICATE | Canonical report linked; reason recorded |
| SUBMITTED | REJECTED | Reason recorded |
| NEEDS_INFORMATION | SUBMITTED | Reporter supplies requested information |
| TRIAGED | ASSIGNED | Team or operator selected |
| TRIAGED | NEEDS_INFORMATION | Clarification needed |
| ASSIGNED | IN_PROGRESS | Operator begins work |
| IN_PROGRESS | RESOLVED | Resolution summary recorded |
| RESOLVED | CLOSED | Closure policy satisfied |
| RESOLVED | REOPENED | Valid reopening reason |
| CLOSED | REOPENED | Explicit privileged policy only |

The application must reject transitions not listed here. State changes must be written with their corresponding history event atomically.

## 5. Integrity constraints

- Every report has a valid campus, reporter, location, and category (unless the approved product policy allows an optional category).
- Location and category must belong to the report's campus or an explicitly global catalogue.
- Public reference is unique in its defined scope.
- Priority is from a controlled set, initially `LOW`, `NORMAL`, `HIGH`, `URGENT`.
- `RESOLVED` requires a resolution summary and resolving actor.
- `REJECTED` and `DUPLICATE` require a reason; duplicate requires a canonical report reference.
- Internal notes must never be returned by reporter-facing query paths.
- Attachment metadata must reference an authorised report and a private storage object.
- Audit and status history are append-only to normal application roles.

## 6. Retention and deletion

Retention periods are a policy decision that must be approved before production. Design for:
- account deactivation without breaking report history;
- deletion or anonymisation of personal data where legally and operationally required;
- retention of minimal audit evidence for an approved period;
- removal of expired attachment objects and their metadata;
- documented backup expiry and restore behaviour.

Do not promise permanent retention or immediate deletion until backup and legal requirements are understood.

## 7. Indexing candidates

After measuring actual query patterns, consider indexes for:
- (campus_id, status, created_at)
- (campus_id, priority, created_at)
- (campus_id, assignee_id, status)
- (reporter_id, created_at)
- (report_id, created_at) for status events and updates
- unique public_reference within its intended scope

Use query plans and realistic data before adding speculative indexes.
