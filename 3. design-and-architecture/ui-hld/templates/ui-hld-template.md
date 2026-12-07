TEMPLATE NOTES: rules for the agent, not output. The document starts at the first # heading.
ui-hld-template.md — the Document Template for L0-design-ui-hld (UX/UI High-Level Design). ONE DOCUMENT PER FEATURE.
Read by the agent with the GitHub reader at every run (template_repo / template_branch / template_folder).
Everything after these notes is the document skeleton. Headings, table headers and callout titles are fixed;
each {…} block is a fill rule the agent must follow, not text to copy. Layout follows
solution-architecture-template.md: status line, Purpose and Scope, Document Control and Contents, keyed sections,
Requirements Traceability, Risks, Assumptions and Open Items, Decision Summary, Appendix A.

Per-feature rules:
  - The document covers what ONE feature adds to the client applications: its module, routes, screen-to-API
    bindings, client state, flows, roles, and the frontend tasks that build them, for the screens its user
    journeys DEFINE. Reused screens are covered by the feature that defines them and are only cited.
  - Reference, don’t repeat. Product-wide decisions (app stack, hosting, identity, gateway, binding style, token
    storage, monitoring, pipeline, design system) are cited in Section 3 from the solution architecture (SD-, APL-,
    INT-, PLT-, SEC-) or from an earlier feature’s UI HLD (UD-…), never rewritten. A product-wide decision this
    feature needs that no source has made is decided HERE, marked "product-wide", and later features cite it.
  - Ids are feature-scoped: UFLOW-<feature number>-nn, UR-…, UA-…, UPEND-…, UD-… (UD-01.4-01 for F-01.4).
  - Not here: service, data or API design (solution architecture), screen layout (wireframes), component props
    and code (frontend LLD). A screen needing data no contract provides is an open item for the Solution
    Architect, never an invented endpoint.
Ids copied verbatim: P-, J-, SCR-, MSG-, UQ- (journeys); FR-, NFR rows (PRD); F-, AC-, T- and Jira keys (backlog and
Jira); APL-, DAT-, INT-, PLT-, SEC-, TB-, SD-, PEND- (solution architecture); CMP-, DSG-, WD- (design system,
wireframes). L0-design-ui-hld-evaluator checks the document and publishes it as <product>-ui-hld-<feature id>.
END OF TEMPLATE NOTES

# {Product} UI High-Level Design: {feature id} {feature title}

**{Product} · UI High-Level Design · {feature id}** · Status: **Draft · for review**{ · Approval blocked by `UPEND-…`, one per open item that blocks approval}

*Module, routes, data binding, client state and flows for {feature title}, a feature of the {product} {one-noun description}*

{Solution architecture not Approved: "**Written against a draft solution
architecture ({version}).** Nothing here may be approved until it is."
Journeys not Approved: "**Written against {draft | in-review} user
journeys.** Routes and bindings may change when they are approved."
A product-wide decision made here: "**This feature makes product-wide
frontend decisions** (Section 3) that later features inherit."}

## 1. Purpose and Scope

> **PURPOSE**
>
> {3 sentences: what the feature lets which users do and in which app;
> that the document says how the feature’s screens are built into that app
> — module, routes, where every field comes from and every action goes,
> what the client keeps, the flows end to end, who may open each screen —
> and which frontend tasks build it; that everything product-wide is
> inherited, not restated.}

> **KEY ARCHITECTURAL ASSUMPTION**
>
> {2–3 sentences: the app the feature lives in (the solution
> architecture’s experience component); the binding style it inherits; the
> earlier feature or source each product-wide decision comes from, or that
> this feature makes them; the single biggest gap between its screens and
> the services.}

### What this document covers

#### In scope
{Bold-led bullets: **Feature** (id, Jira key); **Screens** (the ids its
journeys define); **Frontend tasks** (Jira keys); **Module, routes and
bindings**; **Flows**; **Roles and controls** for its screens.}

#### Not attempted here
{Bold-led bullets: **Product-wide decisions** (inherited, Section 3);
**Reused screens** (covered by their defining feature, named); **Screen
layout**; **Service, data and API design**; **Component internals**.}

> **READING THIS DOCUMENT**
>
> {One "**Section n** gives …" per section, joined by " · ". Then the keys
> this document mints (with this feature’s number), and where the others
> come from: SCR-, P-, J-, UQ- the user journeys; APL-, INT-, PLT-, SEC-,
> SD-, PEND- the solution architecture; UD- with another feature’s number,
> that feature’s UI HLD; FR- the PRD; F-, AC-, T- and Jira keys the backlog
> and Jira; CMP-, WD- the design system and wireframes.}

---

## Document Control and Contents

*Identity, ownership and approval of this document, and how it is organised*

| Attribute | Value |
| --- | --- |
{Rows, in this order: **Document** ({Product} UI High-Level Design:
{feature id}) · **Document type** (Frontend architecture viewpoint, one
feature) · **Feature** ("{feature id} {title} · {Jira key}") · **Realises**
("{Product} User Journeys: {feature id} ({status})", "{Product}
Wireframes: {feature id} ({n} of {N} screens drawn)" when read, "{Product}
Solution Architecture ({version}, {status})", "API specification
({version})" when read) · **Earlier features read** (the feature ids whose
UI HLDs were read for inherited decisions, or "None — first feature
designed") · **Frontend tasks** (count and Jira keys read from Jira, or "None
in Jira yet") · **Status** (Draft, for review, and what blocks approval) ·
**Lifecycle** (written for this feature; re-run when its journeys,
wireframes, the solution architecture or an inherited decision changes) ·
**Section owners** (Frontend Lead: 2–12 · Security Lead: Section 9’s
controls) · **Change control** (a new screen arrives through the
feature’s journeys; a new API through the solution architecture; a
product-wide decision changes only where it was made) · **Technology
source** (enterprise architecture KB section and status) · **Decision
records** (UD-{feature number}-01 to -nn; the SD- and earlier UD- keys it
inherits) · **Classification** (Internal).}

### Approvals
| Role | Responsibility | Signature | Date |
| --- | --- | --- | --- |
{**Frontend Lead** (owner) · **Solution Architect** (bindings agree with
the solution architecture) · **UX Lead** (every screen of the feature is
realised) · **Information Security** (reviewer). Signature and Date are left
blank.}

### How to read the status tags
> **Inherited** the decision is made in the solution architecture or an earlier feature’s UI HLD, cited by its key. **Ratified** recorded in an approved ADR. **Approved** the technology is in the approved catalogue and selected. **Requires validation** this document’s recommendation, carrying an open item. **Planned** designed, not yet built. **Not yet built** a later release builds it. **Gap** a screen needs data or an action no contract provides; an open item carries it to the Solution Architect.

### Contents
{Anchor links to every numbered section and the appendix.}

---

## 2. Feature Context

*Where the feature lives in the client applications, who uses it, and what it adds* · Keys: `FE`

> **FEATURE POSITION**
>
> {3–4 sentences: the app (experience component) the feature lives in; its
> personas; the screens it defines and those it reuses; the services its
> screens reach.}

| Aspect | Value |
| --- | --- |
{Rows: **App** (the solution architecture’s APL-3 component, or "Gap
(`UPEND-…`)" when the feature’s channel has none) · **Personas** (ids, with
"reused from F-…" where so) · **Screens defined** (SCR ids) · **Screens
reused** (SCR ids and defining features) · **Release** · **Depends on
features** (the feature’s dependencies, and the features whose screens it
reuses).}

{FIGURE 1: Mermaid flowchart — personas, the app, this feature’s module,
the gateway, the services by APL id. Reused screens’ modules drawn
dashed and named by feature.}

---

## 3. Inherited and Product-wide Decisions

*The product-wide frontend decisions this feature relies on, and where each was made*

| Decision | Value | Decided in | Status |
| --- | --- | --- | --- |
{Rows for: UI framework · rendering · hosting and delivery · identity
provider and sign-in flow · token storage · API access and binding style ·
monitoring · build and release pipeline · design system · app shell and
navigation. **Decided in**: the SD-, INT-, PLT- key of the solution
architecture, or "UI HLD {feature id}, `UD-…`". A row this feature decides
reads "**Decided here** · `UD-…`", product-wide. Only rows this feature
relies on.}

> **{CALLOUT TITLE, e.g. NOTHING NEW TO DECIDE}**
>
> {1–2 sentences: whether this feature inherits everything or makes a
> product-wide decision, and why.}

---

## 4. Architectural Drivers

*The requirements, criteria and constraints the feature’s client part is designed against*

| Key | Driver | Primary mechanism | Section |
| --- | --- | --- | --- |
{One row per NFR row of the feature’s FRs with a client part, per
acceptance criterion with a client part, and per constraint (CON-) that
binds the client; by its id. A target no source states reads "To be set
(`UPEND-…`)".}

---

## 5. Module Design

*How the feature is built into its app, and how it fails* · Keys: `FE`

{One paragraph per module the feature adds (normally one): bold-led
**Responsible for.** (the journeys it serves) **Not responsible for.**
**Structure.** (where it sits in the app shell, the screens it holds)
**Depends on.** (gateway, services, reused modules) **Notable rules.**}

| Module | App | Screens | Frontend tasks | Status |
| --- | --- | --- | --- | --- |
{One row per module: the Jira key and T- id of each frontend task linked
to the feature ("HL-125 · `T-01.4.3`"), or "None in Jira yet".}

#### Failure policy
| Dependency failure | Behaviour | Reason |
| --- | --- | --- |
{One row per dependency the feature’s screens call. Behaviour opens with
**Fail closed**, **Degrade** or **Retry**, and says what the user sees. A
policy an earlier feature set for the same dependency is cited, not
repeated.}

---

## 6. Navigation and Routing

*The address of every screen the feature defines, who may open it, and how users arrive* · Keys: `NAV`

| Screen | Route | Guard | Personas | Release | Status |
| --- | --- | --- | --- | --- | --- |
{One row per screen the feature defines. Reused screens are not routed
here; write one line naming them and the feature that routes them.}

| Entry point | Opens | From |
| --- | --- | --- |
{Entry points into the feature: a reused screen that leads here, a message,
a top-navigation link.}

---

## 7. Screen Data and API Binding

*Where every field the feature’s screens show comes from, where every action goes, and what the client keeps* · Keys: `BND`

| Screen | Data shown or action | Contract · operation | Via | Freshness | Status |
| --- | --- | --- | --- | --- | --- |
{One row per Data shown field and Action of each screen the feature
defines. **Contract · operation**: the API spec’s operation, else the
solution architecture’s INT-2 contract and owner, else "None". **Status**:
**Planned**, **Not yet built**, or **Gap** (`UPEND-…`). "Operation names
are indicative; each service’s OpenAPI contract is authoritative."}

| Data | Held by | Lifetime | Offline behaviour | Sync and conflict | Source |
| --- | --- | --- | --- | --- | --- |
{One row per data set the feature’s screens keep on the client.}

---

## 8. Key User Flows

*The feature’s flows from the screen to the service* · Keys: `UIF`

| Flow | Journey and steps | Screens | Key rules |
| --- | --- | --- | --- |
{UFLOW-{feature number}-01 upward, at most two: the journey containing
the moment of truth, and any flow with a fail-closed dependency.}

{One `####` per flow: a Mermaid sequenceDiagram with autonumber, then a
caption stating the rule the flow proves.}

---

## 9. Roles, Controls and Signals

*Who may open the feature’s screens, the controls on its data, and what it reports* · Keys: `FSEC`

| Screen | {P-… role} | {… one column per persona} |
| --- | --- | --- |
{One row per screen the feature defines: **View**, **Act** or —. Enforcement
is server-side.}

| Control or signal | Implementation | Status |
| --- | --- | --- |
{The solution architecture’s SEC- controls with a client part on this
feature’s data, by id; data-classification handling (DAT-3) for what the
screens show; the signals and analytics events the feature adds, tied to an
NSM- id or PLT-4. Controls inherited unchanged are cited in one line, not
listed.}

---

## 10. Requirements Traceability

*Every screen, requirement, acceptance criterion and frontend task of the feature, and where it is realised*

| Demand | Summary | Realised in | Status |
| --- | --- | --- | --- |
{Four groups, in order: (1) every screen the feature defines → NAV and
BND rows; (2) every FR and NFR row of the feature with a client part; (3)
every acceptance criterion with a client part (only those the journeys
cite; when the feature came from Jira without criteria, omit the group
and say so in one line); (4) every frontend task of
the feature from Jira → the module, routes and bindings it builds.
**Met**, **Not yet built** or **Gap** (`UPEND-…`). A frontend task matching
no module, or a screen with no frontend task, is an open item.}

---

## 11. Risks, Assumptions and Open Items

*What could undermine the feature’s design, what it takes for granted, and what remains to be decided* · Keys: `UR`, `UA`, `UPEND`

### Risks
| Key | Risk | Rating | Mitigation |
| --- | --- | --- | --- |
{UR-{feature number}-01 onward, citing the source risk id when it carries
one. "None." when none.}

### Assumptions
| Key | Assumption |
| --- | --- |
{UA-{feature number}-01 onward. "None." when none.}

### Open items
| Key | Item | Owner | Resolved when | Blocks |
| --- | --- | --- | --- | --- |
{UPEND-{feature number}-01 onward, blockers first, without gaps. An open
item an earlier feature’s UI HLD raised that still applies is cited by its
id where it matters, never restated. Every **Gap** in Section 7 is a row
owned by the Solution Architect. Blocks: **Approval**, **Build** ({SCR
ids}) or —.}

---

## 12. Decision Summary and Implementation Implications

*The decisions this document records, and what they mean for the feature’s frontend tasks*

| Key | Decision | Basis | Status |
| --- | --- | --- | --- |
{UD-{feature number}-01 upward: every decision a reviewer could dispute,
marking product-wide ones. Inherited decisions are not listed here; they
are in Section 3.}

#### Implementation implications
{Bullets: what each of the feature’s frontend tasks must do, by Jira key.}

#### What design still must answer
{Bullets grouping the open items by theme.}

> **BOTTOM-LINE POSITION**
>
> {2 sentences: the feature’s real frontend risk, and where it spends its
> complexity.}

| Question | Architecture answer |
| --- | --- |
{3–4 questions a reviewer would ask about this feature.}

---

## Appendix A. Glossary and Abbreviations

*Terms and abbreviations used in this document*

| Term | Meaning |
| --- | --- |
