# HarvestLink Wireframes: F-01.1 Facilitation-only role attestation

**HarvestLink · Wireframes · F-01.1** · Status: **Draft · for review**

*Clickable wireframes for Facilitation-only role attestation, a feature of the HarvestLink compliance and buyer-discovery platform*

**Drawn from draft user journeys.** Screens may change when they are approved.

## 1. Purpose and Scope

> **PURPOSE**
>
> These wireframes show how producers and distributors confirm, during onboarding, that they and not HarvestLink hold Food Business Operator status. Each screen the feature defines is drawn in every state its journeys reach, from the design system, with working navigation. Designers, developers and testers review the flow here before the feature's frontend task builds it.

> **KEY DRAWING ASSUMPTION**
>
> Screens come only from the F-01.1 journeys, never from a task's wording. One design task is in scope, `HL-111`. This is the first feature drawn, so nothing is reused. Every component comes from the sample design system 0.1, and all sample data is fictional.

### What this document covers

#### In scope
- **Feature:** `F-01.1` · HL-101.
- **Design tasks:** `HL-111`.
- **Screens and messages:** all 3 the feature defines drawn; none reused.
- **States:** every state each drawn screen's inventory row lists.
- **Navigation:** every transition between the feature's screens.

#### Not attempted here
- **Other features' screens:** allergen declarations (`F-01.4`) follow attestation; Continue on `SCR-01.1-03` is shown but leads into that feature's prototype. The not-in-cohort response is drawn by `F-01.6`.
- **Visual design beyond the design system:** gaps would be marked; none arose.
- **Final copy:** labels follow the design system's content rules.
- **Client architecture and APIs:** owned by the feature's UI high-level design and the API specification.

> **READING THIS DOCUMENT**
>
> **Section 2** gives the design task · **Section 3** indexes the feature's screens · **Section 4** shows how they connect · **Section 5** lists the components · **Section 6** lists design-system gaps · **Section 7** traces each screen to steps, requirements, criteria and tasks · **Section 8** gives the risks, assumptions and open items · **Section 9** records the drawing decisions · **Appendix A** is the glossary. The prototype is the product's wireframes.html, where this feature is the F-01.1 tab, one frame per screen state. Keys minted here: `WA-01.1-`, `WQ-01.1-`, `WD-01.1-`. `SCR-`, `J-`, `P-` and `UQ-` ids refer to the F-01.1 user journeys, `FR-` to the PRD, `F-`, `AC-` and `T-` to the backlog, `CMP-` to the design system. `HL-` keys are the Jira issues' own.

---

## Document Control and Contents

*Identity, ownership and approval of this document, and how it is organised*

| Attribute | Value |
|---|---|
| **Document** | HarvestLink Wireframes: F-01.1 |
| **Document type** | UX design: one feature's clickable wireframes and their summary |
| **Feature** | F-01.1 Facilitation-only role attestation · HL-101 |
| **Draws** | HarvestLink User Journeys: F-01.1 (draft) |
| **Design tasks** | HL-111 · T-01.1.1 |
| **Design system** | Sample design system 0.1 (illustrative; HarvestLink has no design system yet) |
| **Prototype** | wireframes-evaluated.html, tab F-01.1 |
| **Status** | Draft, for review. Every screen is drawn; the sign-in method is a marked placeholder (`UQ-01.1-01`) |
| **Lifecycle** | Redrawn when the F-01.1 journeys or the design system change |
| **Section owners** | UX Lead: 1–9 · Design System Owner: Section 6 |
| **Change control** | A screen is changed in the journeys first, then redrawn here; later features reuse these screens unchanged |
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
| **HL-111** · `T-01.1.1` | Wireframes for sign-in and role attestation | `SCR-01.1-01`, `SCR-01.1-02`, `SCR-01.1-03` | **Drawn** |

### Related frontend tasks
| Jira key | Task | Screens |
|---|---|---|
| **HL-113** · `T-01.1.3` | Role attestation screens | `SCR-01.1-01`, `SCR-01.1-02`, `SCR-01.1-03` |

---

## 3. Screen Index

*Every screen and message this feature defines or reuses, and what this run did with it* · Keys: `SCR`, `MSG`

| Screen | Channel | Personas | Status | Release | States drawn |
|---|---|---|---|---|---|
| [**`SCR-01.1-01` Sign in**](wireframes.html#SCR-01.1-01) | Producer web app | `P-01.1-01`, `P-01.1-02` | **Drawn** | MVP | default, error |
| [**`SCR-01.1-02` Role attestation**](wireframes.html#SCR-01.1-02) | Producer web app | `P-01.1-01`, `P-01.1-02` | **Drawn** | MVP | default, error |
| [**`SCR-01.1-03` Attestation recorded**](wireframes.html#SCR-01.1-03) | Producer web app | `P-01.1-01`, `P-01.1-02` | **Drawn** | MVP | success |

> **ALL THREE SCREENS ARE DRAWN**
>
> Sign-in is drawn with its method as a marked placeholder until `UQ-01.1-01` is answered. Later features reuse it from this tab and do not redraw it.

---

## 4. Navigation

*How this feature's screens connect, and how they meet the reused ones*

```mermaid
flowchart LR
  S1["SCR-01.1-01 Sign in"] -->|"Sign in"| S2["SCR-01.1-02 Role attestation"]
  S2 -->|"Attest"| S3["SCR-01.1-03 Attestation recorded"]
  S3 -.->|"Continue"| X["Allergen declarations (F-01.4)"]:::other
  classDef other stroke-dasharray: 2 4
```

***FIGURE 1** · Screen-to-screen navigation in these wireframes*

| From | Action | To | Step or path |
|---|---|---|---|
| `SCR-01.1-01` | Sign in | `SCR-01.1-02` | `J-01.1-01.S1` → `J-01.1-01.S2` |
| `SCR-01.1-02` | Attest | `SCR-01.1-03` | `J-01.1-01.S3` → `J-01.1-01.S4` |
| `SCR-01.1-02` | Decline | To be decided (`UQ-01.1-03`) | `J-01.1-01.A1` |
| `SCR-01.1-03` | Continue | Allergen declarations, drawn in F-01.4; shown as text | `WD-01.1-03` |

---

## 5. Components and Patterns

*Which design-system components and patterns each drawn screen is built from* · Keys: `CMP`

| Screen | Components | Patterns |
|---|---|---|
| **`SCR-01.1-01` Sign in** | `CMP-13` Top navigation, `CMP-12` Placeholder, `CMP-05` Button, `CMP-02` Banner | To be set placeholder; error banner |
| **`SCR-01.1-02` Role attestation** | `CMP-13` Top navigation, `CMP-03` Card, `CMP-04` Key-value list, `CMP-05` Button, `CMP-02` Banner | Legal statement before action; error banner |
| **`SCR-01.1-03` Attestation recorded** | `CMP-13` Top navigation, `CMP-02` Banner, `CMP-03` Card, `CMP-04` Key-value list, `CMP-05` Button | Confirmation |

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
| **`SCR-01.1-01`** | `J-01.1-01.S1`, `J-01.1-01.E1`, `J-01.1-02.S1` | `FR-001` | — | HL-111, HL-113 | **Drawn** |
| **`SCR-01.1-02`** | `J-01.1-01.S2`, `J-01.1-01.S3`, `J-01.1-01.E2`, `J-01.1-02.S2`, `J-01.1-02.S3`, `J-01.1-02.E1` | `FR-001` | — | HL-111, HL-113 | **Drawn** |
| **`SCR-01.1-03`** | `J-01.1-01.S4`, `J-01.1-02.S4` | `FR-001` | — | HL-111, HL-113 | **Drawn** |

---

## 8. Risks, Assumptions and Open Items

*What could undermine these wireframes, what they take for granted, and what remains to be decided* · Keys: `WA`, `UQ`, `WQ`

### Risks
| Key | Risk | Affects | How the wireframes respond |
|---|---|---|---|
| **`OR-01`** | The facilitation-only structure may not fully avoid FBO status | `SCR-01.1-02`, `SCR-01.1-03` | The attestation states, before the action, that the user and not HarvestLink holds FBO status |

### Assumptions
| Key | Assumption | Affects |
|---|---|---|
| **`WA-01.1-01`** | Producers and distributors use the web app in a desktop or laptop browser | Every frame (`WD-01.1-01`) |

### Open items
| Key | Item | Owner | Resolved when | Blocks |
|---|---|---|---|---|
| **`UQ-01.1-01`** | Sign-in method | Solution Architect | The sign-in method is decided | — |
| **`UQ-01.1-02`** | The distributors' channel for these screens | Product Owner | A distributor channel is named | — |
| **`UQ-01.1-03`** | What follows when a user declines to attest | Product Owner | The decline outcome is set | — |
| **`WQ-01.1-01`** | Where does Continue on `SCR-01.1-03` lead? The F-01.1 journeys end there; allergen declarations is one of several next features | UX Lead | The journeys name a landing screen after onboarding | — |

---

## 9. Decision Summary and Build Implications

*The drawing decisions these wireframes record, and what they mean for the feature's build*

| Key | Decision | Basis | Status |
|---|---|---|---|
| **`WD-01.1-01`** | Every screen is drawn in a 1024 px web frame | The channel is a web app; device is not stated | **Requires validation** (`UQ-01.1-04`) |
| **`WD-01.1-02`** | Shared producer and distributor screens are drawn once, in the Producer web app frame | `AS-01.1-01` in the journeys; the distributor channel is open (`UQ-01.1-02`) | **Drawn** |
| **`WD-01.1-03`** | Continue on `SCR-01.1-03` is drawn as the way into allergen declarations, which F-01.4 draws | Hand-off `J-01.1-01.S4` → `J-01.4-01` in the F-01.4 journeys | **Requires validation** (`WQ-01.1-01`) |
| **`WD-01.1-04`** | Decline on `SCR-01.1-02` is drawn with no destination and marked "To be decided (`UQ-01.1-03`)" | `J-01.1-01.A1` | **Drawn** |

#### Build implications
- **HL-113** builds `SCR-01.1-01`–`SCR-01.1-03`; the sign-in method follows `UQ-01.1-01`; the attestation states what is attested above the action, and each screen has its error state.
- `SCR-01.1-03` shows who attested and when; the API behind it (`HL-112`) must return both.
- Later features reuse `SCR-01.1-01`; its build is shared, not repeated.

#### What the wireframes still must answer
- **Marked placeholder:** the sign-in method (`UQ-01.1-01`).
- **Marked placeholder:** the decline outcome (`UQ-01.1-03`).
- **Navigation:** the landing screen after onboarding (`WQ-01.1-01`).

> **BOTTOM-LINE POSITION**
>
> The screen this feature depends on is `SCR-01.1-02`: every later producer action rests on the attestation reading as a legal act. The gap most likely to change it is `UQ-01.1-03`, because Decline has nowhere to go yet.

| Question | Wireframe answer |
|---|---|
| **Can the flow be walked end to end?** | Yes: sign-in, attestation, recorded. |
| **What do later features take from here?** | `SCR-01.1-01` Sign in, reused without redrawing. |
| **What does the frontend task pick up?** | `HL-113`: the three screens in Section 7. |

---

## Appendix A. Glossary and Abbreviations

*Terms and abbreviations used in this document*

| Term | Meaning |
|---|---|
| **FBO** | Food Business Operator; producers and distributors hold this status, HarvestLink never does |
| **Producer web app** | The producers' web application, also used for the shared distributor screens |
| **Stub** | A placeholder frame for a blocked screen that names its open item and keeps navigation unbroken |
| **Top navigation** | `CMP-13`: the web app's header |
