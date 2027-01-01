# ADR 0001: Product and Architecture Baseline

- **Status:** Accepted as a planning baseline; implementation choices remain open.
- **Date:** 2027-01-01
- **Decision owners:** Project maintainers and campus product owner (to be confirmed)

## Context

CampusCare is intended to coordinate campus issue reporting and maintenance. The repository initially contained five text reference files describing a third-party dark design system, colour tokens, and instructions for an exact recreation of a banking website.

Those files are useful only as visual and workflow inspiration. They are not CampusCare requirements or source code. Reusing the third party's identity, copy, images, fonts, or exact page composition would create an unnecessary imitation and would not solve the campus maintenance problem.

## Decisions

1. **Original product identity.** CampusCare will have its own name, content, information architecture, components, and visual system.
2. **Operational product focus.** MVP is a campus maintenance reporting and work-tracking workflow.
3. **Modular monolith first.** Start with clear domain modules in one deployable application unless evidence justifies distributed services.
4. **Server-authoritative security.** Authentication, campus scope, permissions, and workflow transitions are enforced server-side.
5. **Append-only operational history.** Significant report and administrative actions produce auditable events.
6. **Accessible responsive UI.** Core journeys target WCAG 2.2 AA and support mobile and desktop.
7. **Technology-neutral documentation.** Do not lock a framework, database, auth provider, or hosting platform before confirming constraints.

## Consequences

- The five reference files remain reference inputs until they can be moved into a clearly labelled reference directory or archived.
- The product specification and design system become the source of truth for CampusCare behaviour and appearance.
- Implementation begins only after high-impact open product decisions and the technology stack are reviewed.
- The first vertical slice should prove the complete report lifecycle rather than build disconnected screens.

## Open decisions

- Campus identity and user provisioning model.
- Anonymous vs authenticated reporting.
- Report visibility between campus members.
- Priority and service target definitions.
- Data retention and legal/privacy requirements.
- Framework, database, object storage, notification provider, and deployment platform.
- Whether the first release is a single-campus pilot or multi-campus from day one.

## Review trigger

Revisit this ADR if pilot requirements, institutional constraints, security review, or measured scale materially change the architecture.
