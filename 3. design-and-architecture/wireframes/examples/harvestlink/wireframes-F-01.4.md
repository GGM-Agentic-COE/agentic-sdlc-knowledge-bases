# HarvestLink Wireframes: F-01.4 Producer-attested allergen declarations

**HarvestLink · Wireframes · F-01.4** · Status: **Draft · for review**

*Clickable wireframes for Producer-attested allergen declarations, a feature of the HarvestLink compliance and buyer-discovery platform*

**Drawn from draft user journeys.** Screens may change when they are approved.

## 1. Purpose and Scope

> **PURPOSE**
>
> These wireframes show how a producer declares a product's allergens and finalises the declaration by attesting and signing it off. Each screen the feature defines is drawn in every state its journey reaches, from the design system, with working navigation. Designers, developers and testers review the flow here before the feature's frontend task builds it.

> **KEY DRAWING ASSUMPTION**
>
> Screens come only from the F-01.4 journeys, never from a task's wording. One design task is in scope, `HL-123`. Sign-in is reused from `F-01.1` and appears only as a reference frame. Every component comes from the sample design system 0.1, and all sample data is fictional.

### What this document covers

#### In scope
- **Feature:** `F-01.4` · HL-104.
- **Design tasks:** `HL-123`.
- **Screens and messages:** 3 drawn, of the 3 the feature defines; 1 reused, shown as a reference frame.
- **States:** every state each drawn screen's inventory row lists.
- **Navigation:** every transition between the feature's screens, and in from the reused sign-in.

#### Not attempted here
- **Reused screens:** `SCR-01.1-01` Sign in is drawn in the F-01.1 wireframes.
- **Other features' screens:** Traceability records in the top navigation belongs to `F-01.3`; it is shown as text.
- **Visual design beyond the design system:** gaps would be marked; none arose.
- **Final copy:** labels follow the design system's content rules; the allergen fields stay marked "To be set".
- **Client architecture and APIs:** owned by the feature's UI high-level design and the API specification.

> **READING THIS DOCUMENT**
>
> **Section 2** gives the design task · **Section 3** indexes the feature's screens and the reused one · **Section 4** shows how they connect · **Section 5** lists the components · **Section 6** lists design-system gaps · **Section 7** traces each screen to steps, requirements, criteria and tasks · **Section 8** gives the risks, assumptions and open items · **Section 9** records the drawing decisions · **Appendix A** is the glossary. The prototype is the product's wireframes.html, where this feature is the F-01.4 tab, one frame per screen state. Keys minted here: `WD-01.4-`. `SCR-`, `J-`, `P-` and `UQ-` ids refer to the user journeys (ids numbered `01.1` are defined in F-01.1's), `FR-` to the PRD, `F-`, `AC-` and `T-` to the backlog, `CMP-` to the design system. `HL-` keys are the Jira issues' own.

---

## Document Control and Contents

*Identity, ownership and approval of this document, and how it is organised*

| Attribute | Value |
|---|---|
| **Document** | HarvestLink Wireframes: F-01.4 |
| **Document type** | UX design: one feature's clickable wireframes and their summary |
| **Feature** | F-01.4 Producer-attested allergen declarations · HL-104 |
| **Draws** | HarvestLink User Journeys: F-01.4 (draft) |
| **Design tasks** | HL-123 · T-01.4.1 |
| **Design system** | Sample design system 0.1 (illustrative; HarvestLink has no design system yet) |
| **Prototype** | wireframes.html, tab F-01.4 |
| **Status** | Draft, for review. No screen is blocked |
| **Lifecycle** | Redrawn when the F-01.4 journeys or the design system change |
| **Section owners** | UX Lead: 1–9 · Design System Owner: Section 6 |
| **Change control** | A screen is changed in the journeys first, then redrawn here; `SCR-01.1-01` only in F-01.1 |
| **Classification** | Internal |

### Approvals
| Role | Responsibility | Signature | Date |
|---|---|---|---|
| **UX Lead** | Owner | | |
| **Product Owner** | The screens meet the feature's intent | | |
| **Design System Owner** | Reviewer: components and gaps | | |
| **Frontend Lead** | Reviewer: buildable | | |
| **Accessibility** | Reviewer | | |

### How to read the status tags
> **Drawn** the screen is drawn in every state its inventory row lists. **Stub** an open item blocks the screen; a placeholder frame keeps navigation unbroken and names the item. **Reused** an earlier feature defines and draws the screen; a reference frame names that feature. **DS gap** the design system has no component for a need; the frame shows a marked placeholder. **To be set** a value or behaviour no source states, shown marked on the frame with its open item.

### Contents
1. [Purpose and Scope](#1-purpose-and-scope)
2. [Scope and Design Tasks](#2-scope-and-design-tasks)
3. [Screen Index](#3-screen-index)
4. [Navigation](#4-navigation)
5. [Components and Patterns](#5-components-and-patterns)
6. [Design System Gaps](#6-design-system-gaps)
7. [Requirements Traceability](#7-requirements-traceability)
8. [Risks, Assumptions and Open Items](#8-risks-assumptions-and-open-items)
9. [Decision Summary and Build Implications](#9-decision-summary-and-build-implications)
- [Appendix A. Glossary and Abbreviations](#appendix-a-glossary-and-abbreviations)

---

## 2. Scope and Design Tasks

*The feature's design tasks, and what each one produced* · Keys: Jira keys, `T`

| Jira key | Task | Screens | Outcome |
|---|---|---|---|
| **HL-123** · `T-01.4.1` | Wireframes for allergen declarations | `SCR-01.4-01`, `SCR-01.4-02`, `SCR-01.4-03` | **Drawn** |

### Related frontend tasks
| Jira key | Task | Screens |
|---|---|---|
| **HL-125** · `T-01.4.3` | Allergen declaration screens | `SCR-01.4-01`, `SCR-01.4-02`, `SCR-01.4-03` |

---

## 3. Screen Index

*Every screen and message this feature defines or reuses, and what this run did with it* · Keys: `SCR`, `MSG`

| Screen | Channel | Personas | Status | Release | States drawn |
|---|---|---|---|---|---|
| [**`SCR-01.4-01` Allergen declarations**](wireframes.html#SCR-01.4-01) | Producer web app | `P-01.1-01` | **Drawn** | MVP | default, empty |
| [**`SCR-01.4-02` Allergen declaration**](wireframes.html#SCR-01.4-02) | Producer web app | `P-01.1-01` | **Drawn** | MVP | default, error |
| [**`SCR-01.4-03` Declaration finalised**](wireframes.html#SCR-01.4-03) | Producer web app | `P-01.1-01` | **Drawn** | MVP | success |
| [**`SCR-01.1-01` Sign in**](wireframes.html#SCR-01.1-01) | Producer web app | `P-01.1-01` | **Reused** from `F-01.1` | MVP | — (reference frame) |

> **ALL THREE SCREENS ARE DRAWN**
>
> No open item blocks a screen this feature defines; the allergen fields are a marked placeholder until `UQ-01.4-01` is answered. Sign-in is reused from F-01.1 and not redrawn.

---

## 4. Navigation

*How this feature's screens connect, and how they meet the reused ones*

```mermaid
flowchart LR
  R1["SCR-01.1-01 Sign in (F-01.1)"]:::reused -->|"Sign in"| S1["SCR-01.4-01 Allergen declarations"]
  S1 -->|"Start / Open"| S2["SCR-01.4-02 Allergen declaration"]
  S2 -.->|"Save as pending"| S1
  S2 -->|"Attest and sign off"| S3["SCR-01.4-03 Declaration finalised"]
  S3 -->|"Back to declarations"| S1
  classDef reused stroke-dasharray: 5 5
```

***FIGURE 1** · Screen-to-screen navigation in these wireframes*

| From | Action | To | Step or path |
|---|---|---|---|
| `SCR-01.1-01` (F-01.1) | Sign in | `SCR-01.4-01` | `J-01.4-01.S1` → `J-01.4-01.S2` |
| `SCR-01.4-01` | Start a declaration; Open a declaration | `SCR-01.4-02` | `J-01.4-01.S2` → `J-01.4-01.S3` |
| `SCR-01.4-02` | Save as pending | `SCR-01.4-01` | `J-01.4-01.A1` |
| `SCR-01.4-02` | Attest and sign off | `SCR-01.4-03` | `J-01.4-01.S5` → `J-01.4-01.S6` |
| `SCR-01.4-03` | Back to declarations | `SCR-01.4-01` | `J-01.4-01.S6` |
| Top navigation | Traceability records | Traceability records, drawn in F-01.3; shown as text | `WD-01.4-02` |

---

## 5. Components and Patterns

*Which design-system components and patterns each drawn screen is built from* · Keys: `CMP`

| Screen | Components | Patterns |
|---|---|---|
| **`SCR-01.4-01` Allergen declarations** | `CMP-13` Top navigation, `CMP-14` Data table, `CMP-07` Badge, `CMP-05` Button, `CMP-10` Empty state | List with status; empty state |
| **`SCR-01.4-02` Allergen declaration** | `CMP-13` Top navigation, `CMP-08` Form field, `CMP-12` Placeholder, `CMP-03` Card, `CMP-07` Badge, `CMP-05` Button, `CMP-02` Banner | Form validation; legal statement before action |
| **`SCR-01.4-03` Declaration finalised** | `CMP-13` Top navigation, `CMP-02` Banner, `CMP-03` Card, `CMP-04` Key-value list, `CMP-07` Badge, `CMP-05` Button | Confirmation |

---

## 6. Design System Gaps

*Needs the design system does not cover, drawn as marked placeholders* · Keys: `DSG`

| Key | Screen | Need | Placeholder shown | Owner |
|---|---|---|---|---|

None.

---

## 7. Requirements Traceability

*How each screen ties back to the feature's journeys, requirements, acceptance criteria and tasks*

| Screen | Steps and paths | Requirements | Acceptance criteria | Jira keys | Status |
|---|---|---|---|---|---|
| **`SCR-01.4-01`** | `J-01.4-01.S2`, `J-01.4-01.A1` | `FR-004` | — | HL-123, HL-125 | **Drawn** |
| **`SCR-01.4-02`** | `J-01.4-01.S3`, `J-01.4-01.S4`, `J-01.4-01.S5`, `J-01.4-01.E1` | `FR-004` | — | HL-123, HL-125 | **Drawn** |
| **`SCR-01.4-03`** | `J-01.4-01.S6` | `FR-004` | — | HL-123, HL-125 | **Drawn** |

---

## 8. Risks, Assumptions and Open Items

*What could undermine these wireframes, what they take for granted, and what remains to be decided* · Keys: `WA`, `UQ`, `WQ`

### Risks
| Key | Risk | Affects | How the wireframes respond |
|---|---|---|---|
| **`OR-02`** | The dual sign-off and completeness-scoring method is not yet validated | `SCR-01.4-01`, `SCR-01.4-03` | The screens show only the declaration's own state, never a score |

### Assumptions
| Key | Assumption | Affects |
|---|---|---|

None; the frame size and producer navigation follow F-01.1 (`WD-01.1-01`, `WA-01.1-01`).

### Open items
| Key | Item | Owner | Resolved when | Blocks |
|---|---|---|---|---|
| **`UQ-01.4-01`** | Allergen fields under the labelling baseline, and whether a finalised declaration can change | Compliance | The field list and change rule are set | — |

---

## 9. Decision Summary and Build Implications

*The drawing decisions these wireframes record, and what they mean for the feature's build*

| Key | Decision | Basis | Status |
|---|---|---|---|
| **`WD-01.4-01`** | Pending and finalised are a `CMP-07` Badge with a text label | `FR-004` Usability: a clear pending and finalised distinction | **Drawn** |
| **`WD-01.4-02`** | The Producer web app's top navigation links Allergen declarations and Traceability records; the second is text here | `J-01.4-01` and F-01.3's journeys start from these lists | **Drawn** |
| **`WD-01.4-03`** | The allergen fields are one marked placeholder, not guessed fields | `UQ-01.4-01` | **Drawn** |

The 1024 px web frame is F-01.1's decision (`WD-01.1-01`), not repeated.

#### Build implications
- **HL-125** builds `SCR-01.4-01`–`SCR-01.4-03`; pending and finalised are always a labelled badge, never colour alone.
- `SCR-01.4-03` shows who attested and when; the API behind it (`HL-124`) must return both.
- The sign-in step reuses F-01.1's build (`HL-113`).

#### What the wireframes still must answer
- **Marked placeholder:** the allergen fields and the change rule (`UQ-01.4-01`).

> **BOTTOM-LINE POSITION**
>
> The screen this feature depends on is `SCR-01.4-02`: signing must read as a legal act about a clear set of fields. The gap most likely to change it is `UQ-01.4-01`, because those fields are still a placeholder.

| Question | Wireframe answer |
|---|---|
| **What is reused, and from where?** | `SCR-01.1-01` Sign in, from F-01.1, shown as a reference frame. |
| **Can the flow be walked end to end?** | Yes: reused sign-in, declarations, declaration, finalised. |
| **What does the frontend task pick up?** | `HL-125`: the three screens in Section 7. |

---

## Appendix A. Glossary and Abbreviations

*Terms and abbreviations used in this document*

| Term | Meaning |
|---|---|
| **Badge** | `CMP-07`: a short status label, here pending or finalised |
| **Producer web app** | The producers' web application |
| **Reference frame** | A frame for a reused screen that names the feature drawing it, keeping navigation unbroken |
| **Top navigation** | `CMP-13`: the web app's header with links to the main lists |
