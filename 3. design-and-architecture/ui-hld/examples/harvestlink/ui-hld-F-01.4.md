# HarvestLink UI High-Level Design: F-01.4 Producer-attested allergen declarations

**HarvestLink · UI High-Level Design · F-01.4** · Status: **Draft · for review** · Approval blocked by `UPEND-01.4-01`

*Module, routes, data binding, client state and flows for Producer-attested allergen declarations, a feature of the HarvestLink compliance and buyer-discovery platform*

**Written against a draft solution architecture (realising target 4.2).** Nothing here may be approved until it is.
**Written against draft user journeys.** Routes and bindings may change when they are approved.

## 1. Purpose and Scope

> **PURPOSE**
>
> Producers declare each product's allergens and finalise the declaration by attesting and signing it off, in the Producer web app. This document says how the feature's three screens are built into that app: its module, routes, where every field comes from and every action goes, what the browser keeps, the sign-off flow, and who may open each screen. Everything product-wide is inherited from the solution architecture and the F-01.1 UI HLD, not restated.

> **KEY ARCHITECTURAL ASSUMPTION**
>
> The feature is one more module in the Producer web app that F-01.1 set up, and inherits its sign-in, token handling, routing rule and app shell (`UD-01.1-02`–`UD-01.1-04`). It calls the Tax & Compliance context through Kong (`INT-2`). The biggest gap is that no entity or contract holds an allergen declaration with a pending or finalised state.

### What this document covers

#### In scope
- **Feature:** `F-01.4` · HL-104.
- **Screens:** `SCR-01.4-01`–`SCR-01.4-03`.
- **Frontend tasks:** HL-125.
- **Module, routes and bindings** for the allergen declarations module.
- **Flows:** declaration sign-off.
- **Roles and controls** for the three screens.

#### Not attempted here
- **Product-wide decisions:** inherited, listed in Section 3.
- **Reused screens:** `SCR-01.1-01` Sign in is covered by the F-01.1 UI HLD.
- **Screen layout:** owned by the F-01.4 wireframes.
- **Service, data and API design:** owned by the solution architecture; the missing contract is raised to it.
- **Component internals:** owned by the frontend LLD.

> **READING THIS DOCUMENT**
>
> **Section 2** gives the feature's place in the app · **Section 3** the decisions it inherits · **Section 4** the drivers · **Section 5** the module and its failure policy · **Section 6** routes · **Section 7** bindings and client state · **Section 8** the sign-off flow · **Section 9** roles, controls and signals · **Section 10** traceability · **Section 11** risks, assumptions and open items · **Section 12** decisions · **Appendix A** the glossary. Keys minted here: `UFLOW-01.4-`, `UPEND-01.4-`, `UD-01.4-`. `UD-01.1-` and `UPEND-01.1-` keys are the F-01.1 UI HLD's. `SCR-`, `P-`, `J-`, `UQ-` refer to the user journeys; `APL-`, `INT-`, `PLT-`, `SEC-`, `DAT-`, `SD-` to the solution architecture; `FR-` to the PRD; `F-`, `AC-`, `T-` and `HL-` keys to the backlog and Jira; `CMP-`, `WD-` to the design system and wireframes.

---

## Document Control and Contents

*Identity, ownership and approval of this document, and how it is organised*

| Attribute | Value |
|---|---|
| **Document** | HarvestLink UI High-Level Design: F-01.4 |
| **Document type** | Frontend architecture viewpoint, one feature |
| **Feature** | F-01.4 Producer-attested allergen declarations · HL-104 |
| **Realises** | HarvestLink User Journeys: F-01.4 (draft); HarvestLink Wireframes: F-01.4 (3 of 3 screens drawn); HarvestLink Solution Architecture (draft, realising target 4.2) |
| **Earlier features read** | F-01.1 |
| **Frontend tasks** | 1: HL-125 |
| **Status** | Draft, for review. Approval is blocked by `UPEND-01.4-01` |
| **Lifecycle** | Written for this feature; re-run when its journeys, wireframes, the solution architecture or an inherited decision changes |
| **Section owners** | Frontend Lead: 2–12 · Security Lead: Section 9's controls |
| **Change control** | An inherited decision changes only in the document that made it |
| **Technology source** | Inherited (F-01.1, Section 3) |
| **Decision records** | `UD-01.4-01` to `UD-01.4-03`; inherits `UD-01.1-01`–`UD-01.1-04`, `SD-05`, `SD-06`, `SD-08`, `SD-14` |
| **Classification** | Internal |

### Approvals
| Role | Responsibility | Signature | Date |
|---|---|---|---|
| **Frontend Lead** | Owner | | |
| **Solution Architect** | Bindings agree with the solution architecture | | |
| **UX Lead** | Every screen of the feature is realised | | |
| **Information Security** | Reviewer | | |

### How to read the status tags
> **Inherited** the decision is made in the solution architecture or an earlier feature's UI HLD, cited by its key. **Ratified** recorded in an approved ADR. **Approved** the technology is in the approved catalogue and selected. **Requires validation** this document's recommendation, carrying an open item. **Planned** designed, not yet built. **Not yet built** a later release builds it. **Gap** a screen needs data or an action no contract provides; an open item carries it to the Solution Architect.

### Contents
1. [Purpose and Scope](#1-purpose-and-scope)
2. [Feature Context](#2-feature-context)
3. [Inherited and Product-wide Decisions](#3-inherited-and-product-wide-decisions)
4. [Architectural Drivers](#4-architectural-drivers)
5. [Module Design](#5-module-design)
6. [Navigation and Routing](#6-navigation-and-routing)
7. [Screen Data and API Binding](#7-screen-data-and-api-binding)
8. [Key User Flows](#8-key-user-flows)
9. [Roles, Controls and Signals](#9-roles-controls-and-signals)
10. [Requirements Traceability](#10-requirements-traceability)
11. [Risks, Assumptions and Open Items](#11-risks-assumptions-and-open-items)
12. [Decision Summary and Implementation Implications](#12-decision-summary-and-implementation-implications)
- [Appendix A. Glossary and Abbreviations](#appendix-a-glossary-and-abbreviations)

---

## 2. Feature Context

*Where the feature lives in the client applications, who uses it, and what it adds* · Keys: `FE`

> **FEATURE POSITION**
>
> The feature adds an allergen declarations module to the Producer web app, reached from its top navigation after onboarding. It reuses the Producer persona and the sign-in screen from F-01.1, defines three screens, and reaches the Tax & Compliance context through Kong.

| Aspect | Value |
|---|---|
| **App** | Producer web app (`APL-3` producer-spa) |
| **Personas** | `P-01.1-01` Producer, reused from F-01.1 |
| **Screens defined** | `SCR-01.4-01` Allergen declarations, `SCR-01.4-02` Allergen declaration, `SCR-01.4-03` Declaration finalised |
| **Screens reused** | `SCR-01.1-01` Sign in (F-01.1) |
| **Release** | MVP |
| **Depends on features** | `F-01.1` (attestation before any declaration; its sign-in) |

```mermaid
flowchart LR
  P1["P-01.1-01 Producer"] --> APP["Producer web app<br/>(producer-spa)"]
  APP -.-> ONB["Onboarding module (F-01.1)"]
  APP --> MOD["Allergen declarations module<br/>SCR-01.4-01..03"]
  MOD -->|"TB-1 · user token"| KONG["Kong Gateway"]
  KONG --> TAX["tax-service<br/>(Tax & Compliance)"]
```

***FIGURE 1** · Where the allergen declarations module sits*

---

## 3. Inherited and Product-wide Decisions

*The product-wide frontend decisions this feature relies on, and where each was made*

| Decision | Value | Decided in | Status |
|---|---|---|---|
| **App architecture, hosting, identity, API access, monitoring, pipeline** | As F-01.1 lists them | Solution architecture `APL-3`, `SD-14`, `SD-06`, `INT-2`, `SD-08`, `SD-11` | **Inherited** |
| **UI framework** | Chosen by the Frontend Lead | UI HLD F-01.1, `UD-01.1-01` | **Inherited** · open (`UPEND-01.1-03`) |
| **Sign-in flow and token storage** | PKCE; tokens in memory | UI HLD F-01.1, `UD-01.1-02` | **Inherited** |
| **Server-decided routing** | Routes on the server's answers | UI HLD F-01.1, `UD-01.1-03` | **Inherited** |
| **Producer app shell** | Top navigation, one module per feature | UI HLD F-01.1, `UD-01.1-04` | **Inherited** |
| **Design system** | None yet | UI HLD F-01.1 | **Inherited** · open (`UPEND-01.1-04`) |

> **NOTHING NEW TO DECIDE PRODUCT-WIDE**
>
> Every product-wide choice this feature needs was made by the solution architecture or by F-01.1; this document only adds the module.

---

## 4. Architectural Drivers

*The requirements, criteria and constraints the feature's client part is designed against*

| Key | Driver | Primary mechanism | Section |
|---|---|---|---|
| **FR-004 Usability** | A clear pending and finalised distinction for each declaration | State comes from the server and is shown as a labelled badge | `BND`, `WD-01.4-01` |
| **FR-004** | Finalised only after the producer's attestation and sign-off | The client never marks a declaration finalised; it re-reads after sign-off | `UIF` |
| **FR-004 Compliance** | Natasha's Law and EU FIC Reg. 1169/2011 labelling baseline | Fields follow the contract once `UQ-01.4-01` sets them | `BND` |
| **CON-03** (vision) | Producer attestation before finalisation | `UD-01.4-02` | `UIF` |

---

## 5. Module Design

*How the feature is built into its app, and how it fails* · Keys: `FE`

**Allergen declarations module.** **Responsible for.** Listing, editing, signing off and confirming declarations (`J-01.4-01`). **Not responsible for.** Deciding whether a declaration is final, or which fields it needs. **Structure.** A top-navigation entry of the Producer web app, guarded behind onboarding. **Depends on.** The F-01.1 onboarding module (attested answer); tax-service through Kong. **Notable rules.** Pending drafts live on the server, never in browser storage.

| Module | App | Screens | Frontend tasks | Status |
|---|---|---|---|---|
| **Allergen declarations** | Producer web app | `SCR-01.4-01`–`SCR-01.4-03` | HL-125 · `T-01.4.3` | **Planned** |

#### Failure policy
| Dependency failure | Behaviour | Reason |
|---|---|---|
| **tax-service at sign-off** | **Fail closed** nothing finalised; `SCR-01.4-02` error state | `FR-004`, `J-01.4-01.E1` |
| **tax-service at the list** | **Fail closed** an error with retry, never a cached list shown as current | A stale state could show pending as finalised |

The sign-in and onboarding failures follow F-01.1's policy.

---

## 6. Navigation and Routing

*The address of every screen the feature defines, who may open it, and how users arrive* · Keys: `NAV`

| Screen | Route | Guard | Personas | Release | Status |
|---|---|---|---|---|---|
| **`SCR-01.4-01` Allergen declarations** | `/allergen-declarations` | Signed in; producer; attested | `P-01.1-01` | MVP | **Planned** |
| **`SCR-01.4-02` Allergen declaration** | `/allergen-declarations/new`, `/allergen-declarations/:declarationId` | Signed in; producer; attested | `P-01.1-01` | MVP | **Planned** |
| **`SCR-01.4-03` Declaration finalised** | `/allergen-declarations/:declarationId/finalised` | Signed in; producer; attested | `P-01.1-01` | MVP | **Planned** |

`SCR-01.1-01` Sign in is routed by F-01.1.

| Entry point | Opens | From |
|---|---|---|
| **Top navigation: Allergen declarations** | `SCR-01.4-01` | Any producer screen (`UD-01.1-04`) |
| **After sign-in, attested producer** | The producer home, then `SCR-01.4-01` by navigation | `SCR-01.1-01` (F-01.1) |

---

## 7. Screen Data and API Binding

*Where every field the feature's screens show comes from, where every action goes, and what the client keeps* · Keys: `BND`

Operation names are indicative; each service's OpenAPI contract is authoritative.

| Screen | Data shown or action | Contract · operation | Via | Freshness | Status |
|---|---|---|---|---|---|
| **`SCR-01.4-01`** | Each declaration's product and state | **tax-service** · `GET /v1/allergen-declarations` | Kong | Live | **Gap** (`UPEND-01.4-01`) |
| **`SCR-01.4-01`** | Start a declaration; Open a declaration | Navigation to `SCR-01.4-02` | — | — | **Planned** |
| **`SCR-01.4-02`** | Product; declared allergens; state | **tax-service** · `GET /v1/allergen-declarations/{id}`; fields `UQ-01.4-01` | Kong | Live | **Gap** (`UPEND-01.4-01`) |
| **`SCR-01.4-02`** | Save as pending | **tax-service** · `PUT /v1/allergen-declarations/{id}` | Kong | — | **Gap** (`UPEND-01.4-01`) |
| **`SCR-01.4-02`** | Attest and sign off | **tax-service** · `POST /v1/allergen-declarations/{id}/sign-off` | Kong | — | **Gap** (`UPEND-01.4-01`) |
| **`SCR-01.4-03`** | Product; finalised state; who attested; when | **tax-service** · `GET /v1/allergen-declarations/{id}` | Kong | Live | **Gap** (`UPEND-01.4-01`) |

| Data | Held by | Lifetime | Offline behaviour | Sync and conflict | Source |
|---|---|---|---|---|---|
| **Declarations and their state** | Server only | — | Not supported | Always re-read after a write | `UD-01.4-02`, `CON-03` |
| **Pending draft** | Server only (Save as pending) | Until finalised | Not supported | Last write wins until sign-off; none after | `J-01.4-01.A1` |

Allergen declarations are Confidential (`DAT-3`, ES2) and never written to browser storage.

---

## 8. Key User Flows

*The feature's flows from the screen to the service* · Keys: `UIF`

| Flow | Journey and steps | Screens | Key rules |
|---|---|---|---|
| **`UFLOW-01.4-01`** Declaration sign-off | `J-01.4-01.S4`–`J-01.4-01.S6` (moment of truth `J-01.4-01.S5`) | `SCR-01.4-02`, `SCR-01.4-03` | Finalised only when the server says so |

#### UFLOW-01.4-01 · Declaration sign-off

```mermaid
sequenceDiagram
  autonumber
  actor P as Producer
  participant A as Producer web app
  participant K as Kong Gateway
  participant T as tax-service
  P->>A: Save the allergens
  A->>K: PUT declaration (user token)
  K->>T: Validated request
  T-->>A: Pending
  P->>A: Attest and sign off
  A->>K: POST sign-off (idempotency key)
  K->>T: Finalise against the token's identity
  T-->>A: Finalised, with who and when
  A->>K: GET declaration
  T-->>A: Finalised record
  A-->>P: SCR-01.4-03 Declaration finalised
```

***FIGURE 2** · The client shows finalised only after re-reading the server's record (`FR-004`, `UD-01.4-02`).*

---

## 9. Roles, Controls and Signals

*Who may open the feature's screens, the controls on its data, and what it reports* · Keys: `FSEC`

| Screen | P-01.1-01 Producer |
|---|---|
| **`SCR-01.4-01`** | **Act** |
| **`SCR-01.4-02`** | **Act** |
| **`SCR-01.4-03`** | **View** |

| Control or signal | Implementation | Status |
|---|---|---|
| **SEC-2** | Confidential declarations never kept in browser storage or telemetry | **Planned** |
| **Signal: sign-off failures** | Failed sign-off calls, by correlation id, alerting the Tax & Compliance on-call (`PLT-4`) | **Planned** |

`SEC-1`, `SEC-3`, `TB-1` and the content security policy apply as in F-01.1, unchanged.

---

## 10. Requirements Traceability

*Every screen, requirement, acceptance criterion and frontend task of the feature, and where it is realised*

| Demand | Summary | Realised in | Status |
|---|---|---|---|
| **`SCR-01.4-01`** | Allergen declarations | `NAV`, `BND` | **Gap** · `UPEND-01.4-01` |
| **`SCR-01.4-02`** | Allergen declaration | `NAV`, `BND`, `UFLOW-01.4-01` | **Gap** · `UPEND-01.4-01` |
| **`SCR-01.4-03`** | Declaration finalised | `NAV`, `BND`, `UFLOW-01.4-01` | **Gap** · `UPEND-01.4-01` |
| **`FR-004`** Usability | Pending and finalised distinct | Section 4, `WD-01.4-01` | **Met** in the client |
| **`FR-004`** | Finalised only after sign-off | `UFLOW-01.4-01` | **Met** in the client |
| **`FR-004`** Compliance | Labelling baseline | `BND` | **Gap** · fields `UQ-01.4-01` |
| **HL-125** · `T-01.4.3` | Allergen declaration screens | Allergen declarations module; `SCR-01.4-01`–`SCR-01.4-03` routes and bindings | **Gap** · `UPEND-01.4-01` |

Acceptance criteria were not available (the feature was read from Jira, HL-104), so none is traced; the FR rows carry the same conditions.

---

## 11. Risks, Assumptions and Open Items

*What could undermine the feature's design, what it takes for granted, and what remains to be decided* · Keys: `UR`, `UA`, `UPEND`

### Risks
| Key | Risk | Rating | Mitigation |
|---|---|---|---|
| **`UR-01.4-01`** | The form's fields are unknown (`UQ-01.4-01`), so the screen may need rework | **Medium** | Build the form from the contract's field list, not hard-coded fields |

### Assumptions
| Key | Assumption |
|---|---|

None.

### Open items
| Key | Item | Owner | Resolved when | Blocks |
|---|---|---|---|---|
| **`UPEND-01.4-01`** | Which context owns allergen declarations with a pending or finalised state and a producer sign-off? `ComplianceDocument` (Tax & Compliance) is the nearest entity but has no state or sign-off | Solution Architect | An entity and contract carry the declaration, its state and the sign-off | **Approval** |

`UPEND-01.1-02` (the architecture's requirement scope), `UPEND-01.1-03` (framework) and `UPEND-01.1-04` (design system) from F-01.1 still apply.

---

## 12. Decision Summary and Implementation Implications

*The decisions this document records, and what they mean for the feature's frontend tasks*

| Key | Decision | Basis | Status |
|---|---|---|---|
| **`UD-01.4-01`** | Declarations bind to the Tax & Compliance context, the nearest owner of compliance documents | `DAT-1` `ComplianceDocument` | **Requires validation** (`UPEND-01.4-01`) |
| **`UD-01.4-02`** | Declarations are never cached; every write is followed by a re-read | `CON-03`, `FR-004` | **Planned** |
| **`UD-01.4-03`** | The form renders the fields the contract returns, not a hard-coded list | `UQ-01.4-01` | **Planned** |

#### Implementation implications
- **HL-125** adds the allergen declarations module to the shell F-01.1's HL-113 builds, against a mock until `UPEND-01.4-01` closes.
- Sign-off sends an idempotency key (as `UD-01.1-05`) and shows an explicit error on failure.

#### What design still must answer
- **The declaration's owner and contract** (`UPEND-01.4-01`).
- **The declaration's fields** (`UQ-01.4-01`, in the journeys).

> **BOTTOM-LINE POSITION**
>
> The feature adds one module and decides nothing product-wide. Its real risk is that neither the declaration's owner nor its fields are defined yet.

| Question | Architecture answer |
|---|---|
| **What does this feature inherit?** | Everything in Section 3, from the solution architecture and F-01.1. |
| **What can be built now?** | The module, routes and states, against a mock contract. |
| **Where could the client get compliance wrong?** | Only by showing a declaration finalised before the server does, which `UD-01.4-02` forbids. |

---

## Appendix A. Glossary and Abbreviations

*Terms and abbreviations used in this document*

| Term | Meaning |
|---|---|
| **Allergen declaration** | A producer's statement of a product's allergens, finalised only after the producer attests and signs off |
| **Inherited** | A decision made in the solution architecture or an earlier feature's UI HLD, cited, not restated |
| **Kong** | Kong Gateway, the single ingress (`SD-05`) |
| **Tax & Compliance** | The solution architecture's context owning compliance documents (tax-service) |
