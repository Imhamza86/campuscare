# CampusCare

**CampusCare** is a campus issue-reporting and maintenance coordination platform. It gives students and staff a clear way to report problems around campus, and gives authorised facilities teams a structured workflow to triage, assign, resolve, and learn from those reports.

> **Project status:** Pre-implementation documentation baseline. This repository currently contains reference material and planning documents; a working application, production infrastructure, and integrations must not be assumed to exist.

## Product direction

CampusCare should make campus maintenance feel accountable rather than opaque:

- Report an issue with a useful description, location, category, and optional evidence.
- Track progress through clear, understandable statuses.
- Help maintenance teams prioritise and assign work.
- Keep a reliable history of decisions and status changes.
- Give administrators a useful view of workload, response times, recurring problems, and unresolved issues.

The initial product is a focused maintenance workflow, not a general-purpose campus social network, chat app, or facilities ERP.

## Documentation map

| Document | Purpose |
| --- | --- |
| [Product specification](docs/PRODUCT_SPEC.md) | Users, goals, scope, workflows, requirements, and acceptance criteria |
| [Architecture](docs/ARCHITECTURE.md) | System boundaries, components, trust boundaries, and technical principles |
| [Data model](docs/DATA_MODEL.md) | Core entities, relationships, lifecycle, and data ownership |
| [API contract](docs/API_CONTRACT.md) | Proposed resource and endpoint behaviour |
| [Design system](docs/DESIGN_SYSTEM.md) | Original CampusCare visual language, tokens, components, and accessibility |
| [Security and privacy](docs/SECURITY_PRIVACY.md) | Threats, access control, privacy, and secure defaults |
| [Test strategy](docs/TEST_STRATEGY.md) | Quality gates and test coverage expectations |
| [Delivery plan](docs/DELIVERY_PLAN.md) | Phases, dependencies, milestones, and definition of done |
| [Operations](docs/OPERATIONS.md) | Environments, deployment, monitoring, backups, and incident response |
| [Contributing](CONTRIBUTING.md) | Engineering workflow and contribution standards |
| [Architecture decision record 0001](docs/adr/0001-product-and-architecture-baseline.md) | Initial decisions and items deliberately left open |

## Current state and next engineering gate

The five `file-*.txt` files in the repository are supplied reference notes. They are not application source code and must not be copied wholesale into the product. Their useful design observations are distilled into the CampusCare design system; Griffin-specific copy, identity, assets, font files, layouts, and implementation instructions are not part of CampusCare.

Before implementation, confirm the product assumptions in the product specification and select the actual stack based on the deployment target, team familiarity, cost, and security requirements. Then create the application skeleton and validate one end-to-end vertical slice: sign in, submit a report, triage it, update its status, and view the audit history.

## Engineering principles

1. **Correctness before polish.** A report must never silently disappear or appear resolved when it is not.
2. **Least privilege.** Users see and do only what their role and campus membership allow.
3. **Accessible by default.** Keyboard, screen-reader, contrast, and reduced-motion support are product requirements.
4. **Observable workflows.** Important actions produce traceable events and useful operational signals.
5. **Small, reversible changes.** Prefer incremental delivery, explicit decisions, and tested migrations.
6. **No secrets in source control.** Configuration is documented; credentials are supplied through environment or secret management.
7. **Evidence over claims.** A feature is complete only when its acceptance criteria and tests pass.

## Status vocabulary

- **Proposed:** documented, not yet implemented.
- **In progress:** actively being built.
- **Implemented:** code exists, but release readiness may not be established.
- **Verified:** acceptance criteria and relevant tests have passed.
- **Released:** deployed to the intended environment with a rollback path.

Do not describe CampusCare as production-ready until the release criteria in [Operations](docs/OPERATIONS.md) are met.
