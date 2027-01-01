# CampusCare — Design System

- **Status:** Initial visual direction; validate with real users before implementation freeze.
- **Design intent:** Calm, precise, trustworthy, and operational. CampusCare should feel like a well-run service desk, not a generic admin template.

## 1. Inspiration translated into original design

The supplied reference notes demonstrate a restrained dark interface, tonal surface layering, confident typography, thin borders, compact metadata, rounded controls, and quick transitions. CampusCare may use those broad principles.

CampusCare must have its own identity and information architecture. Do not reuse Griffin's name, copy, logos, illustrations, page sections, proprietary font files, assets, or exact page composition. The supplied files are reference material only.

## 2. Visual direction

Use a warm graphite foundation with a clear, accessible green action colour and restrained amber/red status colours. The interface should prioritise legibility and operational clarity over decorative effects.

### Initial colour tokens

| Token | Value | Intended use |
| --- | --- | --- |
| `--cc-bg` | `#101412` | App background |
| `--cc-surface` | `#171D19` | Main panels |
| `--cc-surface-raised` | `#202923` | Raised cards, menus |
| `--cc-border` | `#303B33` | Dividers and outlines |
| `--cc-text` | `#F2F5F1` | Primary text |
| `--cc-text-muted` | `#A7B2A8` | Secondary text |
| `--cc-text-subtle` | `#7F8C81` | Metadata; never for essential text without contrast check |
| `--cc-primary` | `#B8E3C0` | Primary action and key emphasis |
| `--cc-primary-strong` | `#83C995` | Hover/active accent |
| `--cc-on-primary` | `#102016` | Text on primary action |
| `--cc-info` | `#8FC7F0` | Informational state |
| `--cc-warning` | `#F0C477` | Attention / high priority |
| `--cc-danger` | `#F08B86` | Error / urgent state |
| `--cc-success` | `#8ED6A0` | Resolved / successful state |

Status must never be communicated by colour alone. Pair colour with a text label and, where useful, an icon.

### Typography

Use a licensed, readily available sans-serif family for UI and a compatible mono family for identifiers and timestamps. Recommended starting point: Inter (or system UI fallback) plus a system monospace stack. Do not copy the reference site's Cambon/Sohne font files.

| Role | Desktop starting size | Weight |
| --- | ---: | ---: |
| Display / page title | 36–44px | 500–600 |
| Section heading | 24–28px | 550–650 |
| Card heading | 16–18px | 600 |
| Body | 15–16px | 400 |
| Supporting text | 13–14px | 400 |
| Metadata | 12px | 450 |
| Reference / code | 12–13px | 500 |

Use comfortable line height (1.45–1.65 for body text). Avoid oversized marketing typography inside operational screens.

### Spacing and shape

- Base spacing unit: 4px.
- Scale: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64px.
- Main content max width: approximately 1440px, adjusted for dense staff tables.
- Desktop page gutter: 32px; mobile gutter: 16px.
- Control height: 40–44px for primary interactive controls.
- Card radius: 12px; input radius: 8px; chips and compact status badges: pill.
- Use borders and tonal surfaces before shadows. Reserve elevation for menus, dialogs, and overlays.

### Motion

- Typical transition: 150–220ms, ease-out.
- Motion communicates state change, not decoration.
- Respect `prefers-reduced-motion`; disable nonessential movement.
- Never rely on animation to communicate a critical status or result.

## 3. Layout principles

### Reporter experience
- Mobile-first report creation.
- One clear primary action per screen.
- Short, guided forms with visible required fields.
- Report cards show reference, title, location, status, and last update.
- A timeline makes progress understandable.

### Staff workspace
- Desktop-optimised queue with a usable mobile fallback.
- Filters are visible and persistent where possible.
- Priority, ageing, ownership, and status are scannable.
- Detail view separates reporter information, work controls, public updates, and internal notes.
- Destructive or irreversible actions require clear confirmation.

## 4. Core components

- **Button:** primary, secondary, outline, quiet, destructive; clear focus and disabled states.
- **Text field / textarea:** visible label, helper text, validation message, required indication.
- **Select / combobox:** keyboard navigable, searchable when options are long.
- **Status badge:** text label plus semantic colour.
- **Priority indicator:** label and optional icon; never colour alone.
- **Report card / row:** consistent summary hierarchy and predictable actions.
- **Timeline item:** actor, event, timestamp, and visibility.
- **Attachment preview:** safe file label, type, size, and authorised open/download action.
- **Empty state:** explains why there is no data and offers the next useful action.
- **Alert / toast:** concise, actionable, and not the only record of important outcomes.
- **Dialog:** focus trapped, labelled, Escape handling where safe, focus returned on close.

## 5. Accessibility baseline

Target WCAG 2.2 AA:
- Verify contrast for all text and control states.
- All actions work with keyboard alone.
- Focus is visible and not obscured by sticky UI.
- Form controls have programmatic labels and clear error associations.
- Images have appropriate alternative text; decorative images are ignored by assistive technology.
- Touch targets should be at least 24×24 CSS pixels, with 44×44 preferred for primary mobile actions.
- Do not use colour as the only indicator.
- Support zoom/reflow and reduced motion.
- Use semantic headings, landmarks, buttons, links, and tables.

## 6. Responsive breakpoints

Use content-driven breakpoints, initially:
- Small: up to 479px
- Medium: 480–767px
- Large: 768–1199px
- Wide: 1200px and above

Do not force desktop tables onto narrow screens. Convert them to stacked summaries or provide a deliberately designed horizontal table region with clear affordance.

## 7. Screen inventory

MVP screens:
1. Sign in / session recovery
2. Reporter home / my reports
3. New report
4. Report confirmation
5. Report detail and timeline
6. Staff queue
7. Staff report detail / triage
8. Assignment workflow
9. Campus administration (locations, categories, teams, memberships)
10. Basic operations dashboard
11. Access denied, not found, and system error states

## 8. Design QA

Before a screen is considered complete:
- Check 390px mobile and 1440px desktop widths.
- Check keyboard navigation and focus order.
- Check empty, loading, error, disabled, and success states.
- Check contrast and text zoom.
- Check long titles, missing images, large text, and slow network behaviour.
- Confirm that all status and priority meanings are understandable without colour.
