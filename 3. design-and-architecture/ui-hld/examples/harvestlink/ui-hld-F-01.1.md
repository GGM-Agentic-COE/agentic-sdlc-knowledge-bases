# HarvestLink UI High-Level Design: F-01.1 Facilitation-only role attestation

**HarvestLink · UI High-Level Design · F-01.1** · Status: **Draft · for review** · Approval blocked by `UPEND-01.1-01` · `UPEND-01.1-02`

*Module, routes, data binding, client state and flows for Facilitation-only role attestation, a feature of the HarvestLink compliance and buyer-discovery platform*

**Written against a draft solution architecture (realising target 4.2).** Nothing here may be approved until it is.
**Written against draft user journeys.** Routes and bindings may change when they are approved.
**This feature makes product-wide frontend decisions** (Section 3) that later features inherit.

## 1. Purpose and Scope

> **PURPOSE**
>
> Producers and distributors attest, when they first sign in to the Producer web app, that they and not HarvestLink hold Food Business Operator status. This document says how the feature's three screens are built into that app: its module, routes, where every field comes from and every action goes, what the browser keeps, the onboarding flow end to end, and who may open each screen. As the first feature designed, it also records the product-wide frontend decisions every later feature inherits.

> **KEY ARCHITECTURAL ASSUMPTION**
>
> The feature lives in the solution architecture's **producer-spa** and calls identity-service through Kong, with no backend-for-frontend (`INT-2`). Stack, hosting, sign-in and monitoring come from the solution architecture where it decides them; the UI framework and token storage it leaves open are decided here (`UD-01.1-01`, `UD-01.1-02`). The biggest gap is that no entity or contract holds the attestation itself.

### What this document covers

#### In scope
- **Feature:** `F-01.1` · HL-101.
- **Screens:** `SCR-01.1-01`–`SCR-01.1-03`.
- **Frontend tasks:** HL-113.
- **Module, routes and bindings** for the onboarding module.
- **Flows:** producer onboarding.
- **Roles and controls** for the three screens, and the product-wide decisions in Section 3.

#### Not attempted here
- **Other features:** the not-in-cohort response is `F-01.6`'s; allergen declarations `F-01.4`'s.
- **Screen layout:** owned by the F-01.1 wireframes.
- **Service, data and API design:** owned by the solution architecture; the missing contract is raised to it.
- **Component internals:** owned by the frontend LLD.

> **READING THIS DOCUMENT**
>
> **Section 2** gives the feature's place in the apps · **Section 3** the product-wide decisions · **Section 4** the drivers · **Section 5** the module and its failure policy · **Section 6** routes · **Section 7** bindings and client state · **Section 8** the onboarding flow · **Section 9** roles, controls and signals · **Section 10** traceability · **Section 11** risks, assumptions and open items · **Section 12** decisions · **Appendix A** the glossary. Keys minted here: `UFLOW-01.1-`, `UR-01.1-`, `UA-01.1-`, `UPEND-01.1-`, `UD-01.1-`. `SCR-`, `P-`, `J-`, `UQ-` refer to the F-01.1 user journeys; `APL-`, `INT-`, `PLT-`, `SEC-`, `TB-`, `QA-`, `SD-`, `PEND-` to the solution architecture; `FR-` to the PRD; `F-`, `AC-`, `T-` and `HL-` keys to the backlog and Jira; `CMP-`, `WD-` to the design system and wireframes.

---

## Document Control and Contents

*Identity, ownership and approval of this document, and how it is organised*

| Attribute | Value |
|---|---|
| **Document** | HarvestLink UI High-Level Design: F-01.1 |
| **Document type** | Frontend architecture viewpoint, one feature |
| **Feature** | F-01.1 Facilitation-only role attestation · HL-101 |
| **Realises** | HarvestLink User Journeys: F-01.1 (draft); HarvestLink Wireframes: F-01.1 (3 of 3 screens drawn); HarvestLink Solution Architecture (draft, realising target 4.2) |
| **Earlier features read** | None — first feature designed |
| **Frontend tasks** | 1: HL-113 |
| **Status** | Draft, for review. Approval is blocked by `UPEND-01.1-01` and `UPEND-01.1-02` |
| **Lifecycle** | Written for this feature; re-run when its journeys, wireframes, the solution architecture or a product-wide decision changes |
| **Section owners** | Frontend Lead: 2–12 · Security Lead: Section 9's controls |
| **Change control** | A product-wide decision in Section 3 changes only here; later features inherit the change |
| **Technology source** | Approved platform catalogue STD-TECH-01 (enterprise architecture EA11): no frontend framework listed |
| **Decision records** | `UD-01.1-01` to `UD-01.1-05`; builds on `SD-05`, `SD-06`, `SD-08`, `SD-11`, `SD-14` |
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
> The feature is the Producer web app's front door: every producer and distributor passes through it before any other producer screen. It defines the Producer and Distributor personas and three screens, reuses nothing, and reaches identity-service through Kong.

| Aspect | Value |
|---|---|
| **App** | Producer web app (`APL-3` producer-spa); distributors' channel undecided (`UQ-01.1-02`) |
| **Personas** | `P-01.1-01` Producer, `P-01.1-02` Distributor |
| **Screens defined** | `SCR-01.1-01` Sign in, `SCR-01.1-02` Role attestation, `SCR-01.1-03` Attestation recorded |
| **Screens reused** | None |
| **Release** | MVP |
| **Depends on features** | None; `F-01.2`, `F-01.3` and `F-01.4` depend on it |

```mermaid
flowchart LR
  P1["P-01.1-01 Producer"] --> APP["Producer web app<br/>(producer-spa)"]
  P2["P-01.1-02 Distributor"] -.-> APP
  APP --> MOD["Onboarding module<br/>SCR-01.1-01..03"]
  MOD -->|"sign in"| ENTRA["Entra External ID"]
  MOD -->|"TB-1 · user token"| KONG["Kong Gateway"]
  KONG --> ID["identity-service"]
```

***FIGURE 1** · Where the onboarding module sits*

---

## 3. Inherited and Product-wide Decisions

*The product-wide frontend decisions this feature relies on, and where each was made*

| Decision | Value | Decided in | Status |
|---|---|---|---|
| **App architecture** | One single-page app per experience component | Solution architecture `APL-3` | **Inherited** |
| **Hosting and delivery** | Blob Storage static hosting behind Azure Front Door | Solution architecture `SD-14` | **Inherited** · Requires validation (`PEND-10`) |
| **Identity provider** | Microsoft Entra External ID | Solution architecture `SD-06` | **Inherited** · Approved |
| **API access** | Each context's experience API through Kong; no backend-for-frontend | Solution architecture `INT-2`, `SD-05` | **Inherited** · Approved |
| **Monitoring** | Application Insights with OpenTelemetry | Solution architecture `SD-08` | **Inherited** · Approved |
| **Pipeline** | GitHub Actions; federated deploy identity | Solution architecture `SD-11`, `SEC-4` | **Inherited** |
| **UI framework** | Chosen by the Frontend Lead and added to STD-TECH-01 | **Decided here** · `UD-01.1-01`, product-wide | **Requires validation** (`UPEND-01.1-03`) |
| **Sign-in flow and token storage** | Authorization code with PKCE; access tokens in memory only | **Decided here** · `UD-01.1-02`, product-wide | **Requires validation** (Information Security) |
| **Server-decided routing** | After sign-in, one call returns eligibility and attestation; the app routes on it | **Decided here** · `UD-01.1-03`, product-wide | **Planned** |
| **Producer app shell** | Top navigation, one module per feature | **Decided here** · `UD-01.1-04`, product-wide | **Planned** |
| **Design system** | None for HarvestLink; sample 0.1 in the wireframes | — | **Gap** (`UPEND-01.1-04`) |

> **THE FRONT DOOR DECIDES FOR EVERYONE**
>
> The solution architecture leaves the framework, token handling and app shell open. Every producer feature needs them, so the first one decides them here and later features cite these `UD-01.1-` keys.

---

## 4. Architectural Drivers

*The requirements, criteria and constraints the feature's client part is designed against*

| Key | Driver | Primary mechanism | Section |
|---|---|---|---|
| **FR-001 Usability** | Attestation is a clear, explicit step, not a buried checkbox | A dedicated route and screen with the statement above the action | `NAV`, `UIF` |
| **FR-001 Security** | Attestation tied to an authenticated identity | The service records the identity from the user token, never from the request body; `SCR-01.1-03` shows who and when, as the server returns them | `BND`, `UIF` |
| **FR-001** | Onboarding requires the attestation | Routes past onboarding are guarded on the server's attested answer | `NAV` |
| **CON-01** (vision) | HarvestLink never an FBO | The statement says the user, not HarvestLink, holds FBO status | `BND` |
| **QA-05** | No anonymous path | Sign-in before any API call | `FSEC` |

---

## 5. Module Design

*How the feature is built into its app, and how it fails* · Keys: `FE`

**Onboarding module.** **Responsible for.** Sign-in hand-off, the role attestation and its confirmation (`J-01.1-01`, `J-01.1-02`). **Not responsible for.** Deciding eligibility or attestation: both are the server's answers. **Structure.** The first module of the Producer web app; every other producer module is guarded behind it. **Depends on.** Entra External ID; identity-service through Kong. **Notable rules.** Each attest sends an idempotency key and reuses it on retry.

| Module | App | Screens | Frontend tasks | Status |
|---|---|---|---|---|
| **Onboarding** | Producer web app | `SCR-01.1-01`–`SCR-01.1-03` | HL-113 · `T-01.1.3` | **Planned** |

#### Failure policy
| Dependency failure | Behaviour | Reason |
|---|---|---|
| **Entra External ID at sign-in** | **Fail closed** the user cannot continue; `SCR-01.1-01` says so | No anonymous path (`QA-05`) |
| **identity-service at attestation** | **Fail closed** nothing recorded; `SCR-01.1-02` error state | `FR-001`, `J-01.1-01.E2` |
| **identity-service at the onboarding answer** | **Fail closed** an error, never a guessed route | `UD-01.1-03` |

---

## 6. Navigation and Routing

*The address of every screen the feature defines, who may open it, and how users arrive* · Keys: `NAV`

| Screen | Route | Guard | Personas | Release | Status |
|---|---|---|---|---|---|
| **`SCR-01.1-01` Sign in** | `/sign-in` (hands off to Entra; returns to `/auth/callback`) | Public | `P-01.1-01`, `P-01.1-02` | MVP | **Requires validation** (`UQ-01.1-01`) |
| **`SCR-01.1-02` Role attestation** | `/onboarding/attestation` | Signed in; not yet attested | `P-01.1-01`, `P-01.1-02` | MVP | **Planned** |
| **`SCR-01.1-03` Attestation recorded** | `/onboarding/attestation/recorded` | Signed in; attested | `P-01.1-01`, `P-01.1-02` | MVP | **Planned** |

| Entry point | Opens | From |
|---|---|---|
| **Producer web app launch** | `SCR-01.1-01`, then by the server's answer: `SCR-01.1-02` (not attested) or the producer home (attested) | Browser |

---

## 7. Screen Data and API Binding

*Where every field the feature's screens show comes from, where every action goes, and what the client keeps* · Keys: `BND`

Operation names are indicative; each service's OpenAPI contract is authoritative.

| Screen | Data shown or action | Contract · operation | Via | Freshness | Status |
|---|---|---|---|---|---|
| **`SCR-01.1-01`** | Sign in | Entra External ID authorization endpoint | Direct to Entra | — | **Approved** product; method `UQ-01.1-01` |
| **`SCR-01.1-02`** | The signed-in identity | **identity-service** · `GET /v1/me` | Kong | Live | **Planned** |
| **`SCR-01.1-02`** | The attestation statement | Static content, versioned with the app | — | Per release | **Planned** |
| **`SCR-01.1-02`** | Attest | **identity-service** · `POST /v1/me/role-attestations` | Kong | — | **Gap** (`UPEND-01.1-01`) |
| **`SCR-01.1-02`** | Decline | To be decided (`UQ-01.1-03`) | — | — | **Requires validation** |
| **`SCR-01.1-03`** | The attestation; who attested; date and time | **identity-service** · `GET /v1/me/role-attestations/latest` | Kong | Live | **Gap** (`UPEND-01.1-01`) |

| Data | Held by | Lifetime | Offline behaviour | Sync and conflict | Source |
|---|---|---|---|---|---|
| **Access token** | Memory | Token lifetime; renewed silently | Not supported | — | `UD-01.1-02` |
| **Onboarding answer** (attested or not) | Memory | Session | Not supported | Re-read after every attest | `UD-01.1-03` |

---

## 8. Key User Flows

*The feature's flows from the screen to the service* · Keys: `UIF`

| Flow | Journey and steps | Screens | Key rules |
|---|---|---|---|
| **`UFLOW-01.1-01`** Producer onboarding | `J-01.1-01.S1`–`J-01.1-01.S4` (moment of truth `J-01.1-01.S2`) | `SCR-01.1-01`–`SCR-01.1-03` | The server decides the route; the identity comes from the token |

#### UFLOW-01.1-01 · Producer onboarding

```mermaid
sequenceDiagram
  autonumber
  actor P as Producer
  participant A as Producer web app
  participant E as Entra External ID
  participant K as Kong Gateway
  participant I as identity-service
  P->>A: Open the app
  A->>E: Authorization code with PKCE
  E-->>A: Tokens
  A->>K: GET /v1/me (user token)
  K->>I: Validated request
  I-->>A: Not yet attested
  A-->>P: SCR-01.1-02 Role attestation
  P->>A: Attest
  A->>K: POST role attestation (idempotency key)
  K->>I: Record against the token's identity
  I-->>A: Recorded, with time
  A-->>P: SCR-01.1-03 Attestation recorded
```

***FIGURE 2** · The identity recorded is the token's, never a field the client sends (`FR-001` Security).*

---

## 9. Roles, Controls and Signals

*Who may open the feature's screens, the controls on its data, and what it reports* · Keys: `FSEC`

| Screen | P-01.1-01 Producer | P-01.1-02 Distributor |
|---|---|---|
| **`SCR-01.1-01`** | **Act** | **Act** |
| **`SCR-01.1-02`** | **Act** | **Act** |
| **`SCR-01.1-03`** | **View** | **View** |

| Control or signal | Implementation | Status |
|---|---|---|
| **SEC-1** | The app sends the user token to Kong only and never sets identity headers | **Planned** |
| **SEC-3** | Every call carries an OAuth 2.0 access token; the generated client refuses an operation without one | **Planned** |
| **TB-1** | Kong validates every call from the app | **Planned** |
| **Content security policy** | Scripts and connections limited to the app origin, Entra and Kong; set at Front Door; product-wide | **Planned** |
| **Signal: attestation failures** | Failed attest calls, by correlation id, alerting the identity context's on-call (`PLT-4`) | **Planned** |

---

## 10. Requirements Traceability

*Every screen, requirement, acceptance criterion and frontend task of the feature, and where it is realised*

| Demand | Summary | Realised in | Status |
|---|---|---|---|
| **`SCR-01.1-01`** | Sign in | `NAV`, `BND`, `UFLOW-01.1-01` | **Met** · method `UQ-01.1-01` |
| **`SCR-01.1-02`** | Role attestation | `NAV`, `BND`, `UFLOW-01.1-01` | **Gap** · `UPEND-01.1-01` |
| **`SCR-01.1-03`** | Attestation recorded | `NAV`, `BND` | **Gap** · `UPEND-01.1-01` |
| **`FR-001`** | Onboarding cannot complete without the attestation | `NAV` guards | **Met** in the client |
| **`FR-001`** Usability | An explicit attestation step | Section 4, `UFLOW-01.1-01` | **Met** in the client |
| **`FR-001`** Security | Recorded against the identity | `BND` | **Gap** · `UPEND-01.1-01` |
| **HL-113** · `T-01.1.3` | Role attestation screens | Onboarding module; `SCR-01.1-01`–`SCR-01.1-03` routes and bindings | **Gap** · `UPEND-01.1-01` |

`FR-001` Compliance (six-year retention) has no client part. Acceptance criteria were not available (the feature was read from Jira, HL-101), so none is traced; the FR rows carry the same conditions.

---

## 11. Risks, Assumptions and Open Items

*What could undermine the feature's design, what it takes for granted, and what remains to be decided* · Keys: `UR`, `UA`, `UPEND`

### Risks
| Key | Risk | Rating | Mitigation |
|---|---|---|---|
| **`UR-01.1-01`** | Every producer feature depends on this module, so a slip here delays all of them | **High** | Build the module first, against a mock until `UPEND-01.1-01` closes |

### Assumptions
| Key | Assumption |
|---|---|
| **`UA-01.1-01`** | Distributors use the Producer web app under a distributor role until their channel is decided (`UQ-01.1-02`). |

### Open items
| Key | Item | Owner | Resolved when | Blocks |
|---|---|---|---|---|
| **`UPEND-01.1-01`** | Where is the role attestation recorded? `FboRegistration` holds a registration, not an attestation, and no contract records one | Solution Architect | An entity and contract hold the attestation, its identity and time | **Approval** |
| **`UPEND-01.1-02`** | The solution architecture traces a different requirement set (FR-001–FR-010, a marketplace) from this PRD | Solution Architect, Product Owner | The architecture is rebased on this PRD | **Approval** |
| **`UPEND-01.1-03`** | Which UI framework do the apps use? STD-TECH-01 lists none | Frontend Lead, Platform Lead | A framework is chosen and catalogued | **Build** (`SCR-01.1-01`–`SCR-01.1-03`) |
| **`UPEND-01.1-04`** | HarvestLink has no design system | UX Lead, Design System Owner | A design system is published | **Build** (`SCR-01.1-01`–`SCR-01.1-03`) |

---

## 12. Decision Summary and Implementation Implications

*The decisions this document records, and what they mean for the feature's frontend tasks*

| Key | Decision | Basis | Status |
|---|---|---|---|
| **`UD-01.1-01`** | The UI framework is chosen by the Frontend Lead and catalogued; product-wide | EA11 lists none | **Requires validation** (`UPEND-01.1-03`) |
| **`UD-01.1-02`** | Authorization code with PKCE; access tokens in memory only; product-wide | `SD-06`, `CON-6`, `SEC-2` | **Requires validation** (Information Security) |
| **`UD-01.1-03`** | The app routes on the server's onboarding answer and never infers it; product-wide | ES1 server-side enforcement | **Planned** |
| **`UD-01.1-04`** | The Producer web app has top navigation with one module per feature; product-wide | Every producer feature is a list-led module (design-system layout shell) | **Planned** |
| **`UD-01.1-05`** | Attest sends an idempotency key and reuses it on retry | `J-01.1-01.E2` | **Planned** |

#### Implementation implications
- **HL-113** builds the onboarding module and, as the first producer task, the app shell, sign-in and API client every later producer feature uses.
- The attest and confirmation screens build against a mock until `UPEND-01.1-01` gives them a contract.

#### What design still must answer
- **The attestation's home and the architecture's scope** (`UPEND-01.1-01`, `UPEND-01.1-02`).
- **Framework and design system** (`UPEND-01.1-03`, `UPEND-01.1-04`).

> **BOTTOM-LINE POSITION**
>
> The client part is small; its weight is in the product-wide decisions every later feature inherits. Its real risk is a missing contract for the attestation itself.

| Question | Architecture answer |
|---|---|
| **What do later features inherit?** | `UD-01.1-01`–`UD-01.1-04` and the Section 3 rows taken from the solution architecture. |
| **What can be built now?** | The shell, sign-in and routing; attest and confirmation against a mock. |
| **Where could the client get compliance wrong?** | Only by deciding attestation itself, which `UD-01.1-03` forbids. |

---

## Appendix A. Glossary and Abbreviations

*Terms and abbreviations used in this document*

| Term | Meaning |
|---|---|
| **BFF** | Backend-for-frontend; not used |
| **Entra External ID** | The group's identity provider for external parties (`SD-06`) |
| **FBO** | Food Business Operator; producers and distributors hold this status, HarvestLink never does |
| **Kong** | Kong Gateway, the single ingress (`SD-05`) |
| **PKCE** | Proof Key for Code Exchange, protecting the sign-in code in a browser app |
| **Product-wide** | A decision made in one feature's UI HLD that every later feature inherits |
