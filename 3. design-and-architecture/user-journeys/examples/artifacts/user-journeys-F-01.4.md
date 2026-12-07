# HarvestLink User Journeys: F-01.4 Producer-attested allergen declarations

**HarvestLink · User Journeys · F-01.4** · Status: **Draft · for review** · Approval blocked by `UQ-01.4-01`

*Personas, journeys, screens and messages for Producer-attested allergen declarations, a feature of the HarvestLink compliance and buyer-discovery platform*

**Written against a draft PRD.** Journeys may change when it is approved.

## 1. Purpose and Scope

> **PURPOSE**
>
> Producers prepare allergen declarations for their products and finalise each one only by attesting and signing it off, seeing clearly whether it is pending or finalised. This document maps the journey that realises it and lists the screens it adds, so that its wireframes, UI design, test cases and API design start from the same list.

> **KEY DESIGN ASSUMPTION**
>
> The feature's one requirement is the scope; the feature was read from Jira (HL-104), which does not carry its acceptance criteria. Section 5 is closed for this feature: its wireframes draw exactly the three screens defined here. The Producer persona and the sign-in screen are reused from `F-01.1` and are not redrawn. The channel is the Producer web app.

### What this document covers

#### In scope
- **Feature:** `F-01.4` · Jira HL-104 · epic `EP-01`.
- **Requirements:** `FR-004`.
- **Acceptance criteria:** not available (read from Jira, HL-104).
- **Journeys:** one, with three alternate and error paths.
- **Screens and messages:** three screens defined here; one screen reused from `F-01.1`; no messages.

#### Not attempted here
- **Other features:** onboarding and the role attestation belong to `F-01.1`; buyers seeing a producer's documentation belong to `F-01.5`.
- **Visual design:** owned by this feature's wireframes and the design system.
- **Client architecture:** owned by this feature's UI high-level design.
- **Business rules the PRD leaves open:** the declaration's fields and whether a finalised declaration can change are carried as an open item.
- **API and data design:** owned by the API specification and the solution architecture.

> **READING THIS DOCUMENT**
>
> **Section 2** gives the personas · **Section 3** lists the journey and how it connects · **Section 4** walks it step by step · **Section 5** is the feature's screen inventory · **Section 6** shows how its requirement reaches a user · **Section 7** gives the risks, assumptions and open items · **Section 8** sums up what the journey means for design and delivery · **Appendix A** is the glossary. Keys minted here: `J-01.4-`, `SCR-01.4-`, `UQ-01.4-`. Ids numbered `01.1` are defined in the `F-01.1` journeys. `FR-` ids refer to the HarvestLink PRD, `F-` and `AC-` ids to the feature backlog, `OR-` ids to the vision's open risks.

---

## Document Control and Contents

*Identity, ownership and approval of this document, and how it is organised*

| Attribute | Value |
|---|---|
| **Document** | HarvestLink User Journeys: F-01.4 |
| **Document type** | UX design: one feature's journeys and screens |
| **Feature** | F-01.4 Producer-attested allergen declarations · HL-104 · epic EP-01 |
| **Requirements** | FR-004 (R4) |
| **Based on** | HarvestLink PRD (draft, no approval recorded); feature F-01.4 in Jira (HL-104); vision statement; target architecture (4.2), experience components only |
| **Earlier features read** | F-01.1 |
| **Status** | Draft, for review. Approval is blocked by `UQ-01.4-01` |
| **Lifecycle** | Written for this feature; re-run when the feature, its requirements or a reused screen changes; versioned by git |
| **Section owners** | UX Lead: 1–8 · Product Owner: coverage decisions in Section 6 |
| **Change control** | A change to Section 5 changes this feature's wireframe contract; `SCR-01.1-01` is changed only in `F-01.1` |
| **Classification** | Internal |

### Approvals
| Role | Responsibility | Signature | Date |
|---|---|---|---|
| **UX Lead** | Owner: personas, journeys, inventory | | |
| **Product Owner** | Scope, coverage and the open items they own | | |
| **User Research** | Reviewer: personas and context of use | | |
| **Frontend Lead** | Reviewer: the inventory is buildable | | |

### How to read the status tags
> **Stated** a source names this persona. **Assumed** no source names the actor; a Product Owner open item asks who it is. **Defined here** this feature's document defines the persona, screen or message. **Reused from F-…** an earlier feature's document defines it; it is used here unchanged. **Covered** a step or path realises the requirement or acceptance criterion. **Cross-cutting** the requirement applies to every screen in a channel. **No UI** the requirement or criterion has no human who sees or does something. **Unresolved** a human must act or see something the sources leave undefined; an open item carries it. **MVP** the pilot release, the only release this PRD scopes. **To be set** or **To be decided** a value or a choice no source states, always with its open item.

### Contents
1. [Purpose and Scope](#1-purpose-and-scope)
2. [Personas](#2-personas)
3. [Journey Overview](#3-journey-overview)
4. [Journeys](#4-journeys)
5. [Screen and Message Inventory](#5-screen-and-message-inventory)
6. [Requirements and Acceptance Coverage](#6-requirements-and-acceptance-coverage)
7. [Risks, Assumptions and Open Items](#7-risks-assumptions-and-open-items)
8. [Summary and Design Implications](#8-summary-and-design-implications)
- [Appendix A. Glossary and Abbreviations](#appendix-a-glossary-and-abbreviations)

---

## 2. Personas

*Who uses this feature, what they need from it, and the conditions they use it in* · Keys: `P`

| Persona | Role | Goals | Pain points | Basis |
|---|---|---|---|---|
| **`P-01.1-01` Producer** | Independent UK food producer, the Food Business Operator for its own trades | Win foodservice contracts; declare each product's allergens correctly | No in-house compliance team; allergen liability rests with the producer | **Reused from F-01.1** |

### Context of use

| Persona | Device | Channel | Connectivity | Language and literacy | Accessibility | Environment |
|---|---|---|---|---|---|---|

`P-01.1-01`: as in F-01.1.

> **ALLERGEN LIABILITY RESTS WITH THE PRODUCER**
>
> The producer, not HarvestLink, answers for every declaration. The journey makes signing a deliberate legal act and never lets a pending declaration look finalised.

---

## 3. Journey Overview

*Every journey in this feature, who takes it, what starts it and what it achieves* · Keys: `J`

| Journey | Persona | Trigger | Outcome | Requirements | MVP |
|---|---|---|---|---|---|
| **`J-01.4-01`** Declare allergens for a product | `P-01.1-01` | A product needs an allergen declaration | Declaration finalised with the producer's attestation | `FR-004` · `F-01.4` | Yes |

```mermaid
flowchart LR
  P1["P-01.1-01 Producer"] --> J1["J-01.4-01 Declare allergens for a product"]
  JA["J-01.1-01 Onboard as a producer (F-01.1)"]:::other -.->|"J-01.1-01.S4"| J1
  classDef other stroke-dasharray: 5 5
```

***FIGURE 1** · Personas, this feature's journeys and the hand-offs around them*

> **ATTESTED BEFORE DECLARING**
>
> A producer reaches this journey only after attesting their role in `F-01.1` (`J-01.1-01.S4`). The declaration is a second, separate attestation, specific to one product.

---

## 4. Journeys

*Each journey step by step, with the paths that branch from it* · Keys: `J-…-nn.Sn`, `J-…-nn.An`, `J-…-nn.En`

### 4.1 `J-01.4-01` Declare allergens for a product

**Persona** `P-01.1-01` · **Trigger** A product needs an allergen declaration · **Outcome** Declaration finalised with the producer's attestation · **Channels** Producer web app

**Before this journey:** the producer's attestation is recorded (`J-01.1-01`, F-01.1).

```mermaid
flowchart LR
  subgraph TRIGGER["Trigger"]
    S1["J-01.4-01.S1 · Signs in<br/>SCR-01.1-01 Sign in (F-01.1)<br/>Emotion 3 Neutral"]
  end
  subgraph ORIENT["Orient"]
    S2["J-01.4-01.S2 · Opens allergen declarations<br/>SCR-01.4-01 Allergen declarations<br/>Emotion 3 Neutral"]
  end
  subgraph ACT["Act"]
    S3["J-01.4-01.S3 · Starts a declaration for a product<br/>SCR-01.4-02 Allergen declaration<br/>Emotion 2 Concerned"]
    S4["J-01.4-01.S4 · Enters the product's allergens<br/>SCR-01.4-02 Allergen declaration<br/>Emotion 3 Neutral"]
    S5["J-01.4-01.S5 · Attests and signs off the declaration<br/>SCR-01.4-02 Allergen declaration<br/>Emotion 3 Neutral"]
  end
  subgraph CONFIRM["Confirm"]
    S6["J-01.4-01.S6 · Sees the declaration finalised<br/>SCR-01.4-03 Declaration finalised<br/>Emotion 4 Confident"]
  end
  S1 -->|Lists declarations by state| S2
  S2 -->|Shows the declaration form| S3
  S3 -->|Holds it as pending| S4
  S4 -->|Finalises against the identity| S5
  S5 -->|Shows it finalised, by whom| S6
  A1["J-01.4-01.A1 · The producer leaves before attesting<br/>→ SCR-01.4-01 Allergen declarations"]
  S4 -.->|alternate| A1
  A2["J-01.4-01.A2 · A finalised declaration needs to change<br/>→ To be decided (UQ-01.4-01)"]
  S6 -.->|alternate| A2
  E1["J-01.4-01.E1 · The sign-off cannot be recorded<br/>→ SCR-01.4-02 Allergen declaration"]
  S5 -.->|error| E1
  X1["J-01.1-01 (F-01.1)"] -.->|before| S1
  classDef mot stroke-width:3px
  classDef alt stroke-dasharray:5 5
  classDef err stroke:#b3261e,color:#b3261e
  classDef ext stroke-dasharray:2 4
  class S5 mot
  class A1,A2 alt
  class E1 err
  class X1 ext
```

***FIGURE 2a** · Declare allergens for a product: flow, with its alternate and error paths*

```mermaid
journey
  title Declare allergens for a product
  section Trigger
    Sign in: 3: Producer
  section Orient
    Open allergen declarations: 3: Producer
  section Act
    Start a declaration: 2: Producer
    Enter the allergens: 3: Producer
    Attest and sign off: 3: Producer
  section Confirm
    See the declaration finalised: 4: Producer
```

***FIGURE 2b** · Declare allergens for a product: emotion by step*

| Step | Stage | User action | System response | Touchpoint | Requirements | Emotion | Pain point or opportunity |
|---|---|---|---|---|---|---|---|
| **`J-01.4-01.S1`** | Trigger | Signs in | Verifies the producer's identity | `SCR-01.1-01` Sign in · F-01.1 | — | 3 Neutral | Reuse the sign-in every producer already knows |
| **`J-01.4-01.S2`** | Orient | Opens allergen declarations | Lists each declaration as pending or finalised | `SCR-01.4-01` Allergen declarations | `FR-004` · `F-01.4` | 3 Neutral | Pending and finalised must never look alike |
| **`J-01.4-01.S3`** | Act | Starts a declaration for a product | Shows the declaration form | `SCR-01.4-02` Allergen declaration | `FR-004` · `F-01.4` | 2 Concerned | Allergen liability rests with the producer |
| **`J-01.4-01.S4`** | Act | Enters the product's allergens | Holds the declaration as pending | `SCR-01.4-02` Allergen declaration | `FR-004` · `F-01.4` | 3 Neutral | Fields follow the labelling baseline: To be set (`UQ-01.4-01`) |
| **`J-01.4-01.S5`** | Act | Attests and signs off the declaration | Finalises the declaration against the producer's identity | `SCR-01.4-02` Allergen declaration | `FR-004` · `F-01.4` | 3 Neutral | Signing must read as a legal act |
| **`J-01.4-01.S6`** | Confirm | Sees the declaration finalised | Shows the declaration, its finalised state, who attested and when | `SCR-01.4-03` Declaration finalised | `FR-004` · `F-01.4` | 4 Confident | Make the finalised state unmistakable |

#### Alternate and error paths

| Path | From | Condition | Handling | Touchpoint | Requirements |
|---|---|---|---|---|---|
| **`J-01.4-01.A1`** | `J-01.4-01.S4` | The producer leaves before attesting | The declaration stays pending | `SCR-01.4-01` Allergen declarations | `FR-004` · `F-01.4` |
| **`J-01.4-01.A2`** | `J-01.4-01.S6` | A finalised declaration needs to change | To be decided (`UQ-01.4-01`) | To be decided (`UQ-01.4-01`) | `FR-004` · `F-01.4` |
| **`J-01.4-01.E1`** | `J-01.4-01.S5` | The sign-off cannot be recorded | Shows that the declaration is not finalised and offers to try again | `SCR-01.4-02` Allergen declaration | `FR-004` · `F-01.4` |

> **MOMENT OF TRUTH**
>
> `J-01.4-01.S5`: the producer trusts the platform only if signing is clearly a legal act with a clear result. The screen must say what is being attested before the sign-off action.

---

## 5. Screen and Message Inventory

*Every screen and message this feature adds, and those it reuses: the closed list its wireframes draw* · Keys: `SCR`, `MSG`

### 5.1 Screens defined here

| Screen | Channels | Personas | Purpose | Data shown | Actions | States | Used by | Requirements | Release |
|---|---|---|---|---|---|---|---|---|---|
| **`SCR-01.4-01` Allergen declarations** | Producer web app | `P-01.1-01` | List the producer's declarations and their state | Each declaration's product; pending or finalised state | Open a declaration; Start a declaration | default, empty | `J-01.4-01.S2`, `J-01.4-01.A1` | `FR-004` | MVP |
| **`SCR-01.4-02` Allergen declaration** | Producer web app | `P-01.1-01` | Enter, attest and sign off one declaration | Product; declared allergens: To be set (`UQ-01.4-01`); pending or finalised state; what the producer attests | Save as pending; Attest and sign off | default, error | `J-01.4-01.S3`, `J-01.4-01.S4`, `J-01.4-01.S5`, `J-01.4-01.E1` | `FR-004` | MVP |
| **`SCR-01.4-03` Declaration finalised** | Producer web app | `P-01.1-01` | Confirm the declaration is finalised | Product; finalised state; who attested; date and time | Back to declarations | success | `J-01.4-01.S6` | `FR-004` | MVP |

### 5.2 Messages defined here

| Message | Channel | Recipients | Trigger | Must include | Used by | Requirements |
|---|---|---|---|---|---|---|

None.

### 5.3 Reused from earlier features

| Touchpoint | Defined in | Used by here | Note |
|---|---|---|---|
| **`SCR-01.1-01` Sign in** | `F-01.1` | `J-01.4-01.S1` | Used as defined; its sign-in method is open in `F-01.1` (`UQ-01.1-01`) |

> **ALL THREE SCREENS CAN BE DRAWN**
>
> No open item blocks a screen defined here. The declaration form draws its allergen fields as a marked placeholder until `UQ-01.4-01` is answered.

---

## 6. Requirements and Acceptance Coverage

*How this feature's requirements and acceptance criteria reach a user, or why they do not*

### 6.1 Requirements

| Requirement | Title | Coverage | Where | Note |
|---|---|---|---|---|
| **`FR-004`** | Producer-attested allergen declaration workflow | **Covered** | `J-01.4-01.S2`–`J-01.4-01.S6`; `SCR-01.4-01`, `SCR-01.4-02`, `SCR-01.4-03` | |

### 6.2 Acceptance criteria

Acceptance criteria were not available for this feature.

> **COVERAGE**
>
> Requirements: 1 Covered of 1. Acceptance criteria: not available.

---

## 7. Risks, Assumptions and Open Items

*What could undermine this feature's journeys, what they take for granted, and what remains to be decided* · Keys: `AS`, `UQ`

### Risks
| Key | Risk | Affects | How the journeys respond |
|---|---|---|---|
| **`OR-02`** | The dual sign-off and completeness-scoring method is not yet validated | `J-01.4-01` | The journey shows only the declaration's own state; no screen claims how it feeds a score |

### Assumptions
| Key | Assumption | Affects |
|---|---|---|

None.

### Open items
| Key | Question | Raised by | Owner | Resolved when | Blocks |
|---|---|---|---|---|---|
| **`UQ-01.4-01`** | Which allergen fields does a declaration hold under the labelling baseline, and can a finalised declaration be changed? | `SCR-01.4-02`, `J-01.4-01.S4`, `J-01.4-01.A2` | Compliance | The field list and the change rule are set | **Approval** |

---

## 8. Summary and Design Implications

*What these journeys settle, and what this feature's wireframes, UI design, API and tests must do because of them*

#### Design implications
- **Wireframes:** all three screens defined here can be drawn now, the allergen fields as a marked placeholder; `SCR-01.1-01` is not redrawn.
- **UI design:** the journey lives in the Producer web app and starts from its existing sign-in.
- **API design:** declarations carry a pending or finalised state, and the finalised record carries who attested and when.
- **Tests:** a declaration is never finalised without the sign-off (`FR-004`, `J-01.4-01.E1`); its state is always shown (`SCR-01.4-01`, `SCR-01.4-03`).

#### What these journeys still must answer
- **Compliance:** the declaration's fields and whether a finalised declaration can change (`UQ-01.4-01`).

> **BOTTOM-LINE POSITION**
>
> The feature's value rests on `J-01.4-01.S5`: signing must read as a legal act with an unmistakable result. The gap most likely to change it is `UQ-01.4-01`, because the form's fields decide what the producer is attesting to.

| Question | Journey answer |
|---|---|
| **What does this feature reuse?** | The Producer persona and `SCR-01.1-01` Sign in, both from `F-01.1`. |
| **What blocks the wireframes?** | Nothing; the allergen fields are drawn as a marked placeholder. |
| **Which condition is not yet met?** | `FR-004`'s labelling baseline (Natasha's Law, EU FIC Reg. 1169/2011), pending the field list in `UQ-01.4-01`. |

---

## Appendix A. Glossary and Abbreviations

*Terms and abbreviations used in this document*

| Term | Meaning |
|---|---|
| **Allergen declaration** | A producer's statement of a product's allergens, finalised only after the producer attests and signs off |
| **Emotion scale** | 1 Frustrated · 2 Concerned · 3 Neutral · 4 Confident · 5 Relieved or delighted |
| **EU FIC Reg. 1169/2011** | The EU food information to consumers regulation, the allergen labelling baseline |
| **MVP** | The pilot release, the only release this PRD scopes |
| **Natasha's Law** | The UK allergen labelling law named in the PRD's compliance baseline |
| **Producer web app** | The producers' web application (the target architecture's producer-spa) |
