# Generic Design System

> **Generic, version 1.0.** A product-neutral design system for wireframes, used when a product has no design
> system of its own. To adapt it, copy this folder to `design-system/<product>/` and change the tokens, components
> and patterns, keeping the section codes DS1–DS7 and the `CMP-` ids: the wireframe agent reads this structure.
> Stylesheet: `design-system.css` in this folder. The wireframe agent reads it with this file and copies it
> verbatim into the prototype; the evaluator checks classes against it.

## DS1 Tokens
- Colour tokens: `--color-primary`, `--color-on-primary`, `--color-surface`, `--color-surface-alt`, `--color-text`, `--color-text-muted`, `--color-border` (→ DS1)
- Status tokens, each a text and background pair: danger, warning, success, info (`--color-danger` / `--color-danger-bg` …) (→ DS1)
- Type scale: `--text-xs` 12px, `--text-sm` 14px, `--text-md` 16px, `--text-lg` 20px, `--text-xl` 26px, `--font-body` system UI stack (→ DS1)
- Spacing: `--space-1` 4px to `--space-6` 32px; radius `--radius-sm` 6px, `--radius-md` 10px; minimum touch target `--touch-min` 44px (→ DS1)
- Screens use tokens only; a raw colour value outside `:root` is a defect (→ DS1)

## DS2 Icons
- No icon set; screens use text labels only (→ DS2)
- A need for an icon is a design-system gap (DSG), never an invented icon name (→ DS2)

## DS3 Components
| Id | Component | Classes | Variants and states | Use when | Do not use when |
| --- | --- | --- | --- | --- | --- |
| **CMP-02** | Banner | `ds-banner`, `ds-banner--danger` / `--warning` / `--success` / `--info` | danger, warning, success, info | A whole-screen message: error, offline, success | A field-level error (use CMP-08) |
| **CMP-03** | Card | `ds-card`, `ds-card__title` | default | Grouping a statement or a record’s details | Lists of many items (use CMP-14) |
| **CMP-04** | Key-value list | `ds-kv` (`dl`) | default | A record’s labelled fields | Editable fields (use CMP-08) |
| **CMP-05** | Button | `ds-button`, `ds-button--primary` / `--secondary` / `--ghost`, `aria-disabled="true"` | primary, secondary, ghost, disabled | An action; one primary per screen | Navigation inside text |
| **CMP-07** | Badge | `ds-badge`, `ds-badge--pending` / `--final` / `--score` | pending, final, score | A status or score label, always with text | Colour alone |
| **CMP-08** | Form field | `ds-field`, `ds-label`, `ds-input`, `ds-select`, `ds-field--error`, `ds-field__error` | default, error | An editable value with a visible label | Read-only values (use CMP-04) |
| **CMP-10** | Empty state | `ds-empty`, `ds-empty__title` | default | A list or search with nothing to show; an explicit refusal | Loading (no skeleton pattern) |
| **CMP-12** | Placeholder | `ds-placeholder` | default | A "To be set (UQ-…)" value or behaviour | Any real content |
| **CMP-13** | Top navigation | `ds-topnav`, `ds-topnav__brand`, `aria-current="page"` | default | The web apps’ header with links to the main lists | Mobile apps |
| **CMP-14** | Data table | `ds-table` with `th scope="col"` | default | A list of records with several columns | Fewer than two columns |

Canonical markup is the class structure above, as used in `design-system.css`; the agent copies it, never improvises.

## DS4 Patterns
- **Legal statement before action:** a CMP-03 card stating what is attested, above the primary CMP-05 button (→ DS4)
- **Confirmation:** a success CMP-02 banner, a CMP-04 record of who acted and when, one primary action (→ DS4)
- **List with status:** a CMP-14 table with a CMP-07 badge column, and a primary "Start" action (→ DS4)
- **Empty state:** CMP-10 saying what will appear and how (→ DS4)
- **Error:** a danger CMP-02 banner saying what did not happen and that nothing changed; the form kept (→ DS4)
- **Explicit refusal:** CMP-10 with a title saying plainly the user cannot proceed and why (→ DS4)

## DS5 Layout Shells
- **Web app:** CMP-13 top navigation, then a centred page (`ds-page`, max 880px) with a `ds-page__title`; frame 1024px wide (→ DS5)
- No mobile, console or message shells: a screen on such a channel is a design-system gap (→ DS5)

## DS6 Content
- Sentence case; buttons are verbs ("Attest", "Save as pending") (→ DS6)
- Dates as "12 Mar 2027, 10:42" (en-GB) (→ DS6)
- Fictional sample data only (→ DS6)

## DS7 Accessibility
- Every input has a `<label for>`; every status has text, not colour alone (→ DS7)
- Minimum touch target 44px (`--touch-min`) (→ DS7)
- Alerts use `role="alert"`, confirmations `role="status"` (→ DS7)
- One `<main>` landmark per page; screen titles are headings in order (→ DS7)
