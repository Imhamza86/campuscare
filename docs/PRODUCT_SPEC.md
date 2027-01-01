# CampusCare — Product Requirements

- **Document status:** Draft baseline
- **Product:** CampusCare
- **Product type:** Campus issue reporting and maintenance workflow
- **Primary users:** Students, staff, maintenance personnel, and campus administrators

## 1. Problem statement

Campus maintenance problems are often reported through fragmented channels: word of mouth, phone calls, informal messages, or disconnected forms. This makes it difficult to know whether a problem has been acknowledged, who owns it, what is being done, and whether similar problems keep recurring.

CampusCare provides one traceable workflow from report submission to resolution.

## 2. Product goals

1. Make it simple to report a campus issue with enough context to act on it.
2. Make ownership and status visible to the reporter.
3. Give maintenance teams a manageable queue with priority, location, and assignment.
4. Preserve a trustworthy history of status changes and staff actions.
5. Give administrators operational insight without exposing unnecessary personal information.

### Success measures (initial targets; validate with a pilot)

| Measure | Initial target | Measurement |
| --- | --- | --- |
| Report submission completion | At least 90% of users who start a valid report complete it | Funnel analytics / pilot observation |
| Acknowledgement time | 90% acknowledged within one working day | Created-to-first-triage timestamp |
| Status transparency | 100% of submitted reports have a visible current status | Data integrity check |
| Assignment coverage | At least 95% of actionable reports have an owner or an explicit unassigned reason | Queue audit |
| Resolution feedback | Collect feedback on at least 50% of reports marked resolved during pilot | Feedback response rate |

Targets are hypotheses, not guarantees. Establish a baseline during pilot testing and revise them with stakeholders.

## 3. Personas and permissions

### Reporter — student or staff member
- Creates reports for an authorised campus.
- Adds a category, location, description, and optional image.
- Views the reports they are allowed to access and their status history.
- Adds clarifying information when requested.
- Confirms whether a proposed resolution addressed the issue, where enabled.

### Maintenance operator
- Views the queue for assigned campus/team.
- Opens report details and evidence.
- Adds internal notes that are not visible to reporters.
- Accepts or assigns work when permission allows.
- Updates work status and records resolution notes.

### Triage coordinator
- Reviews new reports.
- Checks for duplicates, missing information, urgency, and validity.
- Sets priority, category, team, and assignee.
- Requests clarification or marks a report as duplicate/invalid with a reason.

### Campus administrator
- Manages campus locations, categories, teams, and user roles.
- Views operational dashboards and audit history.
- Configures service targets and escalation rules when supported.
- Does not automatically gain access to unrelated campuses.

Role names are product roles, not a commitment to a specific identity provider or database implementation.

## 4. Core workflow

Recommended lifecycle:

`SUBMITTED → TRIAGED → ASSIGNED → IN_PROGRESS → RESOLVED → CLOSED`

Allowed side paths:
- `SUBMITTED → NEEDS_INFORMATION → SUBMITTED`
- `SUBMITTED|TRIAGED → DUPLICATE`
- `SUBMITTED|TRIAGED → REJECTED` with a required reason
- `RESOLVED → REOPENED → ASSIGNED|IN_PROGRESS` when a reporter or authorised operator identifies an unresolved problem

A status change must be authorised, validated against the transition rules, and recorded in the audit history. Do not allow arbitrary status edits.

## 5. MVP scope

### Must have
- Authentication and session handling.
- Role- and campus-scoped authorisation.
- Create a report with title, description, category, location, and optional image.
- Reporter view of own reports and current status.
- Staff queue with filters for status, priority, category, location, and assignee.
- Triage, assignment, and status transitions.
- Public-to-reporter updates and private internal notes kept separate.
- Immutable audit events for significant actions.
- Responsive, accessible UI with empty, loading, error, and success states.

### Should have
- Duplicate linking rather than deleting duplicate reports.
- Reporter clarification requests.
- Resolution summary and reporter feedback.
- Basic operational dashboard: open queue, ageing, priority distribution, and time-to-acknowledge.
- Notifications for submission, clarification, assignment, and resolution.

### Later, only after the MVP is stable
- QR-code entry points for campus buildings or assets.
- Asset registry and preventive maintenance.
- SLA calendars, escalation policies, and shift scheduling.
- Recurring issue detection and trend analysis.
- Multi-campus administration and integrations with existing campus systems.

### Explicitly out of scope for MVP
- Public social feed or upvoting popularity contests.
- Real-time chat.
- Payments, procurement, inventory, or contractor marketplace.
- AI-based automatic prioritisation without human review.
- Public exposure of reporter identity or private staff notes.

## 6. Functional requirements

| ID | Requirement | Acceptance condition |
| --- | --- | --- |
| FR-001 | Submit report | Valid report is persisted once and returns a stable reference number |
| FR-002 | Validate report | Missing required fields and invalid file types are rejected with field-level feedback |
| FR-003 | Scope data | A user cannot read or mutate another campus's records without explicit permission |
| FR-004 | View progress | Reporter can see current status and reporter-visible timeline |
| FR-005 | Triage report | Authorised coordinator can set category, priority, team, and disposition |
| FR-006 | Assign work | Assignment records the actor, target, and timestamp |
| FR-007 | Change status | Only permitted transitions are accepted |
| FR-008 | Record notes | Internal notes are never returned by reporter-facing endpoints |
| FR-009 | Audit actions | Significant mutations create append-only audit events |
| FR-010 | Resolve report | Resolution requires a summary and records the resolving actor |
| FR-011 | Reopen report | Reopen action requires a reason and preserves the prior resolution |
| FR-012 | Handle duplicates | Duplicate report links to a canonical report and retains its own history |
| FR-013 | Upload evidence | Upload is size/type checked, access-controlled, and stored outside public web root |
| FR-014 | Notify users | Notifications are triggered from committed events and are safe to retry |

## 7. Non-functional requirements

- **Availability:** define a pilot target after hosting choice; provide graceful error handling and backups.
- **Performance:** target p95 under 500 ms for ordinary API reads under expected pilot load, excluding file transfer and third-party latency.
- **Accessibility:** target WCAG 2.2 AA for core flows.
- **Security:** enforce server-side authorisation, secure sessions, input validation, and least-privilege storage.
- **Reliability:** avoid duplicate report creation on client retries by supporting idempotency for report submission.
- **Maintainability:** typed interfaces, clear module boundaries, automated lint/type/test checks, and documented configuration.
- **Privacy:** collect only data needed to operate the workflow; define retention before pilot.
- **Responsive behaviour:** support narrow mobile screens through desktop layouts without horizontal page overflow.

## 8. User journeys and acceptance criteria

### Journey A — report an issue
1. Reporter signs in.
2. Selects campus, location, and category (campus may be preselected from membership).
3. Enters a concise title and description; optionally attaches evidence.
4. Reviews and submits.
5. Sees confirmation and a reference number.
6. Finds the report in their report list.

**Pass:** one report is created, the user is authorised for its campus, and a submission event is recorded. A retry must not create an accidental duplicate.

### Journey B — triage and assign
1. Coordinator opens the new-report queue.
2. Reviews details and checks for duplicates.
3. Sets priority and assigns a team or operator.
4. Adds a reporter-visible update if useful.
5. Moves the report to the next valid status.

**Pass:** the action is permission-checked, the transition is valid, and an audit event records actor, previous state, new state, and timestamp.

### Journey C — resolve and close
1. Operator records work performed and a resolution summary.
2. Marks the report resolved.
3. Reporter is notified and can provide feedback or request reopening.
4. Authorised staff closes the report according to the configured policy.

**Pass:** resolution details and history remain available; reopening does not erase the earlier resolution.

## 9. Open product decisions

These must be confirmed with the campus before production:
- Which campus/building/location taxonomy is authoritative?
- Can reports be anonymous, or must all reporters be authenticated?
- Who can see reports: only the reporter and staff, or all campus members for selected categories?
- What are the priority definitions and response targets?
- Who can close or reopen a report, and for how long?
- What data retention and image retention rules apply?
- Which notification channels are approved?
- What accessibility, language, and support requirements apply?

## 10. MVP release gate

MVP is eligible for pilot only when all Must-have requirements are implemented, critical authorisation tests pass, no known critical/high security issue remains, backups and restore have been tested, accessibility checks cover the core flows, and a named campus owner has approved the pilot process.
