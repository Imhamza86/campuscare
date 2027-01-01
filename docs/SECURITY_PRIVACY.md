# CampusCare — Security and Privacy

- **Status:** Baseline controls; review with the institution before handling real personal data.
- **Security posture:** Deny by default, least privilege, defence in depth, auditable operations.

## 1. Assets to protect

- User identity and contact details.
- Campus membership and role assignments.
- Report descriptions, locations, and evidence attachments.
- Staff-only notes and operational decisions.
- Authentication/session credentials and provider secrets.
- Audit history, backups, and notification payloads.

## 2. Threat model

| Threat | Example | Required control |
| --- | --- | --- |
| Broken object-level authorisation | User changes report ID in URL to read another campus report | Server-side per-resource and campus-scope checks; negative tests |
| Privilege escalation | Reporter calls staff-only status endpoint | Role checks on every mutation |
| Data leakage | Internal note appears in reporter response or notification | Separate data paths and response allowlists |
| Malicious upload | Executable disguised as an image | Content inspection, allowlist, size limits, private storage, safe serving |
| Account compromise | Stolen session or weak recovery flow | Secure session controls, MFA for privileged roles where available |
| CSRF / XSS | Forged state-changing request or stored script in description | CSRF protections, output encoding, CSP, safe rendering |
| Spam / abuse | Automated report flooding | Rate limits, abuse monitoring, moderation path |
| Notification leakage | Sensitive report details sent to wrong recipient | Minimal templates, recipient verification, no internal notes |
| Audit tampering | Operator edits or removes history | Append-only permissions and protected retention |
| Secret exposure | API key committed to repository | Secret manager/environment, scanning, rotation process |

## 3. Authorisation model

Every request must establish:
1. authenticated identity;
2. active membership in the target campus;
3. required role or explicit permission;
4. access to the specific report/resource;
5. whether the requested state transition is valid.

Use deny-by-default rules. Hiding a button is not authorisation. Test direct API requests for every role and campus boundary.

## 4. Identity and sessions

- Use a reputable identity provider or framework-supported authentication implementation.
- Require verified identity for privileged staff roles.
- Protect cookies with Secure, HttpOnly, and appropriate SameSite attributes when cookie sessions are used.
- Set session expiry and revocation behaviour.
- Require stronger authentication for administrators where supported.
- Do not store raw passwords, session tokens, or recovery secrets in application logs.
- Define account deactivation and staff offboarding procedures.

## 5. Input and upload safety

- Validate all fields on the server with length and format limits.
- Encode user content on output; do not render untrusted HTML.
- Use parameterised database operations.
- Restrict uploads to approved types and sizes; inspect file signatures where possible.
- Generate storage names; never use user filenames as storage paths.
- Store files privately and serve them only after authorisation.
- Consider malware scanning before making uploads available to staff.
- Strip unnecessary metadata from images when policy permits.

## 6. Privacy principles

- Collect only information needed to report and resolve the issue.
- Explain who can see a report and its attachments before submission.
- Do not promise anonymity unless identity collection, logs, and operational processes genuinely support it.
- Avoid exposing reporter identity in broad dashboards.
- Establish retention, deletion, access request, and breach notification policies with the institution.
- Do not use report content for unrelated analytics or model training without an approved legal basis and clear notice.

## 7. Logging and audit

Audit significant actions: report created, triaged, assigned, status changed, note/update added, attachment added/removed, role changed, and administrative configuration changed.

Audit records should include actor, action, resource, campus, timestamp, request/correlation ID, and minimal structured context. Never log passwords, tokens, full private notes, or unnecessary attachment contents.

Operational logs and audit events have different purposes and retention rules; do not treat ordinary application logs as the audit trail.

## 8. Secure development lifecycle

- Keep dependencies current and review advisories.
- Run secret scanning, dependency scanning, linting, type checks, and tests in CI.
- Require review for authentication, authorisation, file handling, and database migration changes.
- Use separate development, staging, and production credentials.
- Restrict production access and record administrative actions.
- Maintain a vulnerability reporting route and a process for patching and disclosure.

## 9. Incident response

1. Triage and classify the suspected incident.
2. Contain affected accounts, keys, endpoints, or storage paths.
3. Preserve relevant logs and evidence.
4. Assess affected data and users.
5. Notify the designated institutional owner and follow applicable legal/contractual timelines.
6. Recover from a known-good state and rotate compromised credentials.
7. Document root cause, corrective actions, and follow-up verification.

## 10. Pre-pilot security gate

- [ ] Cross-campus access tests pass.
- [ ] Role escalation tests pass.
- [ ] Internal notes are inaccessible to reporters through API, UI, and notifications.
- [ ] Upload restrictions and private access are verified.
- [ ] No secrets are present in repository history or client bundles.
- [ ] Privileged accounts and offboarding are tested.
- [ ] Backups are encrypted and restore-tested.
- [ ] Known critical/high vulnerabilities are resolved or formally accepted by the responsible owner.
- [ ] Privacy notice, retention policy, and incident contacts are approved.
