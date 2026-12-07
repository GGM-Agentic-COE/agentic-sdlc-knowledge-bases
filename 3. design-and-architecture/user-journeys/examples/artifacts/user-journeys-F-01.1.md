# HarvestLink User Journeys: F-01.1 Facilitation-only role attestation

**HarvestLink · User Journeys · F-01.1** · Status: **Draft · for review** · Approval blocked by `UQ-01.1-01` · `UQ-01.1-02` · `UQ-01.1-03` · `UQ-01.1-04`

*Personas, journeys, screens and messages for Facilitation-only role attestation, a feature of the HarvestLink compliance and buyer-discovery platform*

**Written against a draft PRD.** Journeys may change when it is approved.

## 1. Purpose and Scope

> **PURPOSE**
>
> Producers and distributors explicitly attest, during onboarding, that they and not HarvestLink hold Food Business Operator status. This document maps the journeys that realise that attestation and lists the screens it adds, so that its wireframes, UI design, test cases and API design start from the same list.

> **KEY DESIGN ASSUMPTION**
>
> The feature's one requirement is the scope; the feature was read from Jira (HL-101), which does not carry its acceptance criteria. Section 5 is closed for this feature: its wireframes draw exactly the three screens defined here. This is the first feature mapped, so it defines the Producer and Distributor personas and the sign-in screen that later features reuse. Producers use the Producer web app; the distributors' channel is still open (`UQ-01.1-02`).

### What this document covers

#### In scope
- **Feature:** `F-01.1` · Jira HL-101 · epic `EP-01`.
- **Requirements:** `FR-001`.
- **Acceptance criteria:** not available (read from Jira, HL-101).
- **Journeys:** two, with five alternate and error paths.
- **Screens and messages:** three screens defined here, none reused; no messages.

#### Not attempted here
- **Other features:** the not-in-cohort response at sign-in belongs to `F-01.6`; allergen declarations and traceability records to `F-01.4` and `F-01.3`.
- **Visual design:** owned by this feature's wireframes and the design system.
- **Client architecture:** owned by this feature's UI high-level design.
- **Business rules the PRD leaves open:** the sign-in method and the decline outcome are carried as open items.
- **API and data design:** owned by the API specification and the solution architecture.

> **READING THIS DOCUMENT**
>
> **Section 2** gives the personas and their context of use · **Section 3** lists the journeys and how they connect · **Section 4** walks each journey step by step · **Section 5** is the feature's screen inventory · **Section 6** shows how its requirement reaches a user · **Section 7** gives the risks, assumptions and open items · **Section 8** sums up what the journeys mean for design and delivery · **Appendix A** is the glossary. Keys minted here: `P-01.1-`, `J-01.1-`, `SCR-01.1-`, `UQ-01.1-`, `AS-01.1-`. `FR-` ids refer to the HarvestLink PRD, `F-` and `AC-` ids to the feature backlog, `OR-` ids to the vision's open risks.

---

## Document Control and Contents

*Identity, ownership and approval of this document, and how it is organised*

| Attribute | Value |
|---|---|
| **Document** | HarvestLink User Journeys: F-01.1 |
| **Document type** | UX design: one feature's journeys and screens |
| **Feature** | F-01.1 Facilitation-only role attestation · HL-101 · epic EP-01 |
| **Requirements** | FR-001 (R1) |
| **Based on** | HarvestLink PRD (draft, no approval recorded); feature F-01.1 in Jira (HL-101); vision statement; target architecture (4.2), experience components only |
| **Earlier features read** | None — first feature mapped |
| **Status** | Draft, for review. Approval is blocked by `UQ-01.1-01`–`UQ-01.1-04`; no screen is blocked for wireframes |
| **Lifecycle** | Written for this feature; re-run when the feature, its requirements or a reused screen changes; versioned by git |
| **Section owners** | UX Lead: 1–8 · Product Owner: coverage decisions in Section 6 |
| **Change control** | A change to Section 5 changes this feature's wireframe contract, and the later features that reuse its screens |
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
| **`P-01.1-01` Producer** | Independent UK food producer, the Food Business Operator for its own trades | Win foodservice contracts; attest its role once and move on | No in-house compliance team; loses contracts despite quality | **Stated** — `FR-001`; vision Target Users |
| **`P-01.1-02` Distributor** | Distributor moving producers' goods, the Food Business Operator for its own trades | Attest its role and start working with producers | Same compliance gap as producers | **Stated** — `FR-001`; vision Target Users |

### Context of use

| Persona | Device | Channel | Connectivity | Language and literacy | Accessibility | Environment |
|---|---|---|---|---|---|---|
| **`P-01.1-01`** | Not stated | Producer web app | Not stated; digital access is an unconfirmed PRD assumption | Not stated | Not stated | Not stated |
| **`P-01.1-02`** | Not stated | To be decided (`UQ-01.1-02`) | Not stated; digital access is an unconfirmed PRD assumption | Not stated | Not stated | Not stated |

> **CAN PRODUCERS COMPLETE A DIGITAL WORKFLOW?**
>
> The attestation assumes producers and distributors can finish an online step, which the PRD lists as unconfirmed. Devices, connectivity and literacy for both personas are open (`UQ-01.1-04`).

---

## 3. Journey Overview

*Every journey in this feature, who takes it, what starts it and what it achieves* · Keys: `J`

| Journey | Persona | Trigger | Outcome | Requirements | MVP |
|---|---|---|---|---|---|
| **`J-01.1-01`** Onboard as a producer | `P-01.1-01` | Starts onboarding | Attestation recorded; the producer can use HarvestLink | `FR-001` · `F-01.1` | Yes |
| **`J-01.1-02`** Onboard as a distributor | `P-01.1-02` | Starts onboarding | Attestation recorded; the distributor can use HarvestLink | `FR-001` · `F-01.1` | Yes |

```mermaid
flowchart LR
  P1["P-01.1-01 Producer"] --> J1["J-01.1-01 Onboard as a producer"]
  P2["P-01.1-02 Distributor"] --> J2["J-01.1-02 Onboard as a distributor"]
```

***FIGURE 1** · Personas, this feature's journeys and the hand-offs around them*

> **EVERY LATER FEATURE STARTS HERE**
>
> Allergen declarations, traceability records and trading all assume the user has attested (`J-01.1-01.S4`, `J-01.1-02.S4`). Later features reuse this feature's sign-in screen rather than define their own.

---

## 4. Journeys

*Each journey step by step, with the paths that branch from it* · Keys: `J-…-nn.Sn`, `J-…-nn.An`, `J-…-nn.En`

### 4.1 `J-01.1-01` Onboard as a producer

**Persona** `P-01.1-01` · **Trigger** Starts onboarding · **Outcome** Attestation recorded; the producer can use HarvestLink · **Channels** Producer web app

```mermaid
flowchart LR
  subgraph TRIGGER["Trigger"]
    S1["J-01.1-01.S1 · Signs in to start onboarding<br/>SCR-01.1-01 Sign in<br/>Emotion 3 Neutral"]
  end
  subgraph ORIENT["Orient"]
    S2["J-01.1-01.S2 · Reads the attestation<br/>SCR-01.1-02 Role attestation<br/>Emotion 2 Concerned"]
  end
  subgraph ACT["Act"]
    S3["J-01.1-01.S3 · Attests FBO status<br/>SCR-01.1-02 Role attestation<br/>Emotion 3 Neutral"]
  end
  subgraph CONFIRM["Confirm"]
    S4["J-01.1-01.S4 · Sees the attestation recorded<br/>SCR-01.1-03 Attestation recorded<br/>Emotion 4 Confident"]
  end
  S1 -->|Shows the attestation| S2
  S2 -->|Records it against the identity| S3
  S3 -->|Shows who attested and when| S4
  A1["J-01.1-01.A1 · The producer declines to attest<br/>→ To be decided (UQ-01.1-03)"]
  S3 -.->|alternate| A1
  E1["J-01.1-01.E1 · Sign-in fails<br/>→ SCR-01.1-01 Sign in"]
  S1 -.->|error| E1
  E2["J-01.1-01.E2 · The attestation cannot be recorded<br/>→ SCR-01.1-02 Role attestation"]
  S3 -.->|error| E2
  classDef mot stroke-width:3px
  classDef alt stroke-dasharray:5 5
  classDef err stroke:#b3261e,color:#b3261e
  classDef ext stroke-dasharray:2 4
  class S2 mot
  class A1 alt
  class E1,E2 err
```

***FIGURE 2a** · Onboard as a producer: flow, with its alternate and error paths*

```mermaid
journey
  title Onboard as a producer
  section Trigger
    Sign in to start onboarding: 3: Producer
  section Orient
    Read the attestation: 2: Producer
  section Act
    Attest FBO status: 3: Producer
  section Confirm
    See the attestation recorded: 4: Producer
```

***FIGURE 2b** · Onboard as a producer: emotion by step*

| Step | Stage | User action | System response | Touchpoint | Requirements | Emotion | Pain point or opportunity |
|---|---|---|---|---|---|---|---|
| **`J-01.1-01.S1`** | Trigger | Signs in to start onboarding | Verifies the producer's identity | `SCR-01.1-01` Sign in | `FR-001` · `F-01.1` | 3 Neutral | Every attestation must belong to one named person |
| **`J-01.1-01.S2`** | Orient | Reads the attestation | Shows that the producer, not HarvestLink, holds FBO status for every trade | `SCR-01.1-02` Role attestation | `FR-001` · `F-01.1` | 2 Concerned | A legal statement, with no compliance team to ask |
| **`J-01.1-01.S3`** | Act | Attests FBO status | Records the attestation against the signed-in identity | `SCR-01.1-02` Role attestation | `FR-001` · `F-01.1` | 3 Neutral | One explicit step, never a buried checkbox |
| **`J-01.1-01.S4`** | Confirm | Sees the attestation recorded | Shows the statement, who attested and when | `SCR-01.1-03` Attestation recorded | `FR-001` · `F-01.1` | 4 Confident | Make plain what was agreed and when |

#### Alternate and error paths

| Path | From | Condition | Handling | Touchpoint | Requirements |
|---|---|---|---|---|---|
| **`J-01.1-01.A1`** | `J-01.1-01.S3` | The producer declines to attest | Onboarding does not complete; what follows is To be decided (`UQ-01.1-03`) | To be decided (`UQ-01.1-03`) | `FR-001` · `F-01.1` |
| **`J-01.1-01.E1`** | `J-01.1-01.S1` | Sign-in fails | Shows the failure and lets the producer try again | `SCR-01.1-01` Sign in | `FR-001` · `F-01.1` |
| **`J-01.1-01.E2`** | `J-01.1-01.S3` | The attestation cannot be recorded | Shows that it was not recorded and offers to try again | `SCR-01.1-02` Role attestation | `FR-001` · `F-01.1` |

> **MOMENT OF TRUTH**
>
> `J-01.1-01.S2`: a producer with no compliance team decides here whether HarvestLink is on their side. The attestation must say in plain words what they are responsible for and what HarvestLink is not.

### 4.2 `J-01.1-02` Onboard as a distributor

**Persona** `P-01.1-02` · **Trigger** Starts onboarding · **Outcome** Attestation recorded; the distributor can use HarvestLink · **Channels** To be decided (`UQ-01.1-02`)

```mermaid
flowchart LR
  subgraph TRIGGER["Trigger"]
    S1["J-01.1-02.S1 · Signs in to start onboarding<br/>SCR-01.1-01 Sign in<br/>Emotion 3 Neutral"]
  end
  subgraph ORIENT["Orient"]
    S2["J-01.1-02.S2 · Reads the attestation<br/>SCR-01.1-02 Role attestation<br/>Emotion 2 Concerned"]
  end
  subgraph ACT["Act"]
    S3["J-01.1-02.S3 · Attests FBO status<br/>SCR-01.1-02 Role attestation<br/>Emotion 3 Neutral"]
  end
  subgraph CONFIRM["Confirm"]
    S4["J-01.1-02.S4 · Sees the attestation recorded<br/>SCR-01.1-03 Attestation recorded<br/>Emotion 4 Confident"]
  end
  S1 -->|Shows the attestation| S2
  S2 -->|Records it against the identity| S3
  S3 -->|Shows who attested and when| S4
  A1["J-01.1-02.A1 · The distributor declines to attest<br/>→ To be decided (UQ-01.1-03)"]
  S3 -.->|alternate| A1
  E1["J-01.1-02.E1 · The attestation cannot be recorded<br/>→ SCR-01.1-02 Role attestation"]
  S3 -.->|error| E1
  classDef mot stroke-width:3px
  classDef alt stroke-dasharray:5 5
  classDef err stroke:#b3261e,color:#b3261e
  classDef ext stroke-dasharray:2 4
  class S2 mot
  class A1 alt
  class E1 err
```

***FIGURE 3a** · Onboard as a distributor: flow, with its alternate and error paths*

```mermaid
journey
  title Onboard as a distributor
  section Trigger
    Sign in to start onboarding: 3: Distributor
  section Orient
    Read the attestation: 2: Distributor
  section Act
    Attest FBO status: 3: Distributor
  section Confirm
    See the attestation recorded: 4: Distributor
```

***FIGURE 3b** · Onboard as a distributor: emotion by step*

| Step | Stage | User action | System response | Touchpoint | Requirements | Emotion | Pain point or opportunity |
|---|---|---|---|---|---|---|---|
| **`J-01.1-02.S1`** | Trigger | Signs in to start onboarding | Verifies the distributor's identity | `SCR-01.1-01` Sign in | `FR-001` · `F-01.1` | 3 Neutral | Every attestation must belong to one named person |
| **`J-01.1-02.S2`** | Orient | Reads the attestation | Shows that the distributor, not HarvestLink, holds FBO status for every trade | `SCR-01.1-02` Role attestation | `FR-001` · `F-01.1` | 2 Concerned | A legal statement, with no compliance team to ask |
| **`J-01.1-02.S3`** | Act | Attests FBO status | Records the attestation against the signed-in identity | `SCR-01.1-02` Role attestation | `FR-001` · `F-01.1` | 3 Neutral | One explicit step, never a buried checkbox |
| **`J-01.1-02.S4`** | Confirm | Sees the attestation recorded | Shows the statement, who attested and when | `SCR-01.1-03` Attestation recorded | `FR-001` · `F-01.1` | 4 Confident | Make plain what was agreed and when |

#### Alternate and error paths

| Path | From | Condition | Handling | Touchpoint | Requirements |
|---|---|---|---|---|---|
| **`J-01.1-02.A1`** | `J-01.1-02.S3` | The distributor declines to attest | Onboarding does not complete; what follows is To be decided (`UQ-01.1-03`) | To be decided (`UQ-01.1-03`) | `FR-001` · `F-01.1` |
| **`J-01.1-02.E1`** | `J-01.1-02.S3` | The attestation cannot be recorded | Shows that it was not recorded and offers to try again | `SCR-01.1-02` Role attestation | `FR-001` · `F-01.1` |

> **MOMENT OF TRUTH**
>
> `J-01.1-02.S2`: as for producers, the distributor must understand what they are attesting before they will sign anything on HarvestLink.

---

## 5. Screen and Message Inventory

*Every screen and message this feature adds, and those it reuses: the closed list its wireframes draw* · Keys: `SCR`, `MSG`

### 5.1 Screens defined here

| Screen | Channels | Personas | Purpose | Data shown | Actions | States | Used by | Requirements | Release |
|---|---|---|---|---|---|---|---|---|---|
| **`SCR-01.1-01` Sign in** | Producer web app; distributor channel To be decided (`UQ-01.1-02`) | `P-01.1-01`, `P-01.1-02` | Verify the user's identity before any attestation | Sign-in method: To be set (`UQ-01.1-01`) | Sign in | default, error | `J-01.1-01.S1`, `J-01.1-01.E1`, `J-01.1-02.S1` | `FR-001` | MVP |
| **`SCR-01.1-02` Role attestation** | Producer web app; distributor channel To be decided (`UQ-01.1-02`) | `P-01.1-01`, `P-01.1-02` | Obtain an explicit attestation of FBO status | The attestation: the user, not HarvestLink, holds FBO status for every trade facilitated; the signed-in identity | Attest; Decline | default, error | `J-01.1-01.S2`, `J-01.1-01.S3`, `J-01.1-01.E2`, `J-01.1-02.S2`, `J-01.1-02.S3`, `J-01.1-02.E1` | `FR-001` | MVP |
| **`SCR-01.1-03` Attestation recorded** | Producer web app; distributor channel To be decided (`UQ-01.1-02`) | `P-01.1-01`, `P-01.1-02` | Confirm the attestation and its record | The attestation; who attested; date and time recorded | Continue | success | `J-01.1-01.S4`, `J-01.1-02.S4` | `FR-001` | MVP |

### 5.2 Messages defined here

| Message | Channel | Recipients | Trigger | Must include | Used by | Requirements |
|---|---|---|---|---|---|---|

None.

### 5.3 Reused from earlier features

| Touchpoint | Defined in | Used by here | Note |
|---|---|---|---|

None.

> **ALL THREE SCREENS CAN BE DRAWN**
>
> `SCR-01.1-01` is drawn with its sign-in method as a marked placeholder until `UQ-01.1-01` is answered; the attestation and recorded screens are complete.

---

## 6. Requirements and Acceptance Coverage

*How this feature's requirements and acceptance criteria reach a user, or why they do not*

### 6.1 Requirements

| Requirement | Title | Coverage | Where | Note |
|---|---|---|---|---|
| **`FR-001`** | Facilitation-only role attestation at onboarding | **Covered** | `J-01.1-01.S1`–`J-01.1-01.S4`, `J-01.1-02.S1`–`J-01.1-02.S4`; `SCR-01.1-01`, `SCR-01.1-02`, `SCR-01.1-03` | |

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
| **`OR-01`** | The facilitation-only structure may not fully avoid FBO status | `J-01.1-01`, `J-01.1-02` | Attestation is an explicit step (`J-01.1-01.S3`, `J-01.1-02.S3`); declining stops onboarding (`UQ-01.1-03`) |

### Assumptions
| Key | Assumption | Affects |
|---|---|---|
| **`AS-01.1-01`** | Producers and distributors use the same sign-in and attestation screens, each in their own channel | `SCR-01.1-01`–`SCR-01.1-03` |

### Open items
| Key | Question | Raised by | Owner | Resolved when | Blocks |
|---|---|---|---|---|---|
| **`UQ-01.1-01`** | How do producers and distributors sign in? | `SCR-01.1-01`, `J-01.1-01.S1`, `J-01.1-02.S1` | Solution Architect | The sign-in method for each app is decided | **Approval** |
| **`UQ-01.1-02`** | Which channel do distributors use? | `P-01.1-02`, `J-01.1-02` | Product Owner | A distributor channel is named | **Approval** |
| **`UQ-01.1-03`** | What happens when a producer or distributor declines to attest? | `J-01.1-01.A1`, `J-01.1-02.A1` | Product Owner | The decline outcome is set | **Approval** |
| **`UQ-01.1-04`** | What devices, connectivity, languages, literacy and working conditions apply to `P-01.1-01` and `P-01.1-02`? | Section 2 | User Research | Context research covers both personas | **Approval** |

---

## 8. Summary and Design Implications

*What these journeys settle, and what this feature's wireframes, UI design, API and tests must do because of them*

#### Design implications
- **Wireframes:** all three screens can be drawn now, `SCR-01.1-01` with its sign-in method as a marked placeholder (`UQ-01.1-01`). Later features reuse `SCR-01.1-01` without redrawing it.
- **UI design:** the Producer web app carries both journeys until the distributor channel is named (`UQ-01.1-02`).
- **API design:** `SCR-01.1-03` must show who attested and when, so the attestation record carries identity and time.
- **Tests:** a declined attestation never completes onboarding (`FR-001`, `J-01.1-01.A1`); a failed write is retried, never silently lost (`J-01.1-01.E2`).

#### What these journeys still must answer
- **Sign-in and channel:** the sign-in method and the distributors' channel (`UQ-01.1-01`, `UQ-01.1-02`).
- **Business rule:** what follows a declined attestation (`UQ-01.1-03`).
- **Context of use:** devices, connectivity and literacy (`UQ-01.1-04`).

> **BOTTOM-LINE POSITION**
>
> The feature's value rests on `J-01.1-01.S2`: the attestation must read as a plain legal statement a producer without a compliance team can trust. The gap most likely to change it is `UQ-01.1-03`, because a decline with no outcome leaves onboarding undefined.

| Question | Journey answer |
|---|---|
| **What does this feature add for other features?** | The Producer and Distributor personas and the sign-in screen `SCR-01.1-01`, which later features reuse. |
| **What blocks the wireframes?** | Nothing; the sign-in method is drawn as a placeholder until `UQ-01.1-01` is answered. |
| **Which condition has no screen?** | `FR-001`'s six-year retention: a server-side rule. |
| **Who handles users outside the pilot cohort?** | `F-01.6`, in its own document. |

---

## Appendix A. Glossary and Abbreviations

*Terms and abbreviations used in this document*

| Term | Meaning |
|---|---|
| **Emotion scale** | 1 Frustrated · 2 Concerned · 3 Neutral · 4 Confident · 5 Relieved or delighted |
| **FBO** | Food Business Operator; producers and distributors hold this status, HarvestLink never does |
| **MVP** | The pilot release, the only release this PRD scopes |
| **Producer web app** | The producers' web application (the target architecture's producer-spa) |
| **Role attestation** | A producer's or distributor's explicit statement that they, not HarvestLink, hold FBO status |
