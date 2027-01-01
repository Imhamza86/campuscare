# CampusCare — Operations and Release Readiness

- **Status:** Operational baseline; fill in provider-specific commands after the stack and hosting are selected.

## 1. Environments

Maintain isolated environments:
- **Local:** synthetic data, local services, developer credentials only.
- **Preview/staging:** production-like configuration, synthetic or approved test data.
- **Production:** real users and approved campus data; restricted access.

Never reuse production secrets in local or preview environments. Document required variables in an example file without values.

## 2. Configuration

- Validate required environment variables at startup.
- Keep secrets in the hosting provider's secret manager.
- Separate public client configuration from server-only secrets.
- Rotate credentials when staff access changes or compromise is suspected.
- Fail closed if critical auth, storage, or database configuration is missing.

## 3. Deployment

Recommended release sequence:
1. Confirm the target commit and passing CI checks.
2. Review database migration and rollback/forward-fix plan.
3. Deploy to staging and run smoke tests.
4. Verify authentication, report creation, staff queue, and attachment access.
5. Take/confirm a pre-release backup where appropriate.
6. Deploy production using the selected provider's controlled release mechanism.
7. Run production smoke tests with a safe test account.
8. Monitor errors, latency, queue health, and notification delivery.
9. Record release version, commit, migration, and operator.

Avoid destructive schema changes in the same release that removes compatibility with the previous application version. Prefer expand/migrate/contract.

## 4. Observability

Capture:
- request rate, error rate, and latency;
- authentication failures and rate-limit events;
- report creation and state-transition counts;
- age of oldest unassigned/open report;
- background job backlog, retries, and dead-letter count if applicable;
- notification delivery failures;
- storage and database capacity.

Use structured logs with request/correlation IDs. Do not log credentials, private notes, raw tokens, or full report descriptions by default.

Define alert thresholds after baseline traffic is observed. Alerts must have an owner and a documented action.

## 5. Backups and recovery

- Define database and attachment backup schedules with the selected provider.
- Encrypt backups and restrict restore access.
- Set recovery point objective (RPO) and recovery time objective (RTO) with the campus owner.
- Test restoration before pilot and periodically thereafter.
- Document how to verify report counts, attachments, and audit history after restore.
- Define retention and expiry for backups.

A backup that has never been restored is not a verified recovery plan.

## 6. Incident handling

Keep a short runbook for:
- database unavailable;
- authentication provider outage;
- file storage outage;
- notification provider outage;
- suspected data exposure;
- compromised privileged account;
- failed deployment or migration.

For each: identify impact, owner, containment, communication path, recovery, and post-incident review.

## 7. Pilot / production release checklist

- [ ] Product scope and campus owner approved.
- [ ] User roles, memberships, and offboarding process verified.
- [ ] Privacy notice and retention policy approved.
- [ ] All Must-have product requirements pass acceptance tests.
- [ ] Critical and high-severity security findings resolved or formally accepted.
- [ ] Core workflows pass on supported mobile and desktop browsers.
- [ ] Accessibility review completed.
- [ ] CI checks and production build pass.
- [ ] Database migration and rollback/forward-fix plan reviewed.
- [ ] Backup restore drill completed.
- [ ] Monitoring and alert ownership established.
- [ ] Support contact and incident escalation path documented.
- [ ] Staff training and pilot communication ready.
- [ ] Release commit and rollback target recorded.

## 8. Rollback principles

- Prefer application rollback when schema remains backward compatible.
- Do not blindly reverse a migration that may destroy user data.
- For incompatible changes, use a reviewed forward-fix or restore plan.
- Preserve audit and incident evidence.
- Communicate service status to the designated campus contact.
