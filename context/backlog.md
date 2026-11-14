# ATOM Backlog

Not-yet-phased feature/change proposals for ATOM. Once something is
formally committed to a phase, reflect it in `atom-context.md` §14
Roadmap as well — this file and that section should stay in sync.

Maintained by the `atom-product-manager` subagent (and anyone else
working on ATOM). Append new entries below the template; don't
overwrite prior ones.

---

## Template

### [YYYY-MM-DD] Item title

**Problem:** what gap or opportunity this addresses

**Proposal:** what it would concretely involve

**Related context sections:** (e.g. §7.7 Project Joining Flow)

**Feasibility:** Feasible now / blocked on X / later-phase

**Status:** Proposed / Under review / Backlog / Committed to Phase N / Rejected

**Notes:**

---

### [2026-07-09] Define role-scoping level for RBAC roles (Project vs Industry template)

**Problem:** The Roles screen is nested under a single Project ("11th Asian
Aquatics Championship") with no scope control, yet 7.7.2 says a Role "maps to
permissions on the ATOM Project" (Project-scoped) while seed data ("Viewer —
Read-only access across the industry") implies Industry-wide scope. Unresolved:
are roles authored per-Project (heavy duplication across every Event Project) or
authored once at Industry level and inherited/cloned into Projects?

**Proposal:** Decide and document a role-scoping model. Recommended: Industry-level
role library/templates inherited by Projects, with optional per-Project override;
surface the scope explicitly on the list and Add Role screens.

**Related context sections:** 3.1, 7.7.2, 10, 13 (naming: "industry" misuse)

**Feasibility:** Feasible now (architectural decision, no module prerequisite)

**Status:** Proposed

**Notes:** The "Clone" row action implies duplication pain the current model doesn't
solve. Also fix "across the industry" copy — wrong scope or a 13 naming violation.

---

### [2026-07-09] RBAC matrix must cover 8.2 product modules and be dynamic to enabled modules

**Problem:** The Add Role matrix rows are platform-admin capabilities (Functional
Area Management, Project Configuration, Task Management, Project Role Management,
Institution Management, Individual Management), NOT the 8.2 Project Modules (Athlete
Management, Roster, Training, Grievance, Accreditation, Certification, Payments,
etc.). A role cannot be scoped to "manage Athletes but not Accreditation." Since
modules are the core value and the Industry billing unit (9), RBAC that can't express
module-level access is a structural gap. The list is also static.

**Proposal:** Drive matrix rows from modules enabled for the Industry/Project (8, 9).
Reconcile admin-capability rows vs product-module rows. Define what "Full Access to all
modules" (Super Admin seed desc) binds to.

**Related context sections:** 8, 8.2, 8.4, 9, 10

**Feasibility:** Feasible now for the model; per-module granularity lands as AMS/TMS
integrate (8.4).

**Status:** Proposed

**Notes:**

---

### [2026-07-09] Delete Role safety: reassignment flow + immutable system roles

**Problem:** Delete is exposed in the row menu with no confirmation modal and no
reassignment path, on roles with up to 60 users assigned (Viewer). Deleting orphans
every assigned user's permissions. Seed roles (Super Admin etc.) appear deletable/
editable — deleting or nerfing Super Admin can lock an Industry out of its own Project.

**Proposal:** Block deletion of roles with assigned users until reassignment; confirm
modal showing impact count; mark seed/system roles immutable and distinguish them from
custom roles.

**Related context sections:** 10 (audit), 12, 14 (Phase 1 Audit)

**Feasibility:** Feasible now

**Status:** Proposed

**Notes:**

---

### [2026-07-09] "Assign User" must respect the Project join/approval gate

**Problem:** The Roles list exposes "Assign User" independent of the 7.7 apply/invite
flow. If it can grant a Project role to a user who never applied, was invited, or was
approved, it bypasses 7.7 join mechanics and the 11 dependency that participation
resolves through an Industry decision.

**Proposal:** Constrain "Assign User" to already-joined/approved participants (re-assign
a Role, never admit a new participant). Document its relationship to invite-time Role
(7.7.2).

**Related context sections:** 7.7, 7.7.2, 11

**Feasibility:** Feasible now

**Status:** Proposed

**Notes:**

---

### [2026-07-09] Granular permissions depth for the "More permissions" pattern

**Problem:** The "More permissions" popover exposes a single checkbox ("Assign
Functional Area Owner"). ATOM modules need finer granularity than View/Create/Edit/
Delete + one extra — Grievance (escalation, TAT), Accreditation (zone/venue access),
Certification (bulk generation, DigiLocker verify), Payments/Expenses (approve vs
initiate). A singleton cannot express these, and burying the high-privilege "Assign
Functional Area Owner" (tied to 7.7.3 / 11 FA assignment) under-weights it.

**Proposal:** Per-module granular permission sets in an expandable panel, not a one-item
popover; promote "Assign Functional Area Owner" to a first-class sensitive permission.

**Related context sections:** 7.7.3, 8.3, 10, 11

**Feasibility:** Feasible now for the framework; module-specific actions land per
integration (8.4).

**Status:** Proposed

**Notes:**

---

### [2026-07-14] Basic Budget Tracking v1 — Industry → Project → Functional Area allocation

**Problem:** Industry has no way to plan/track its **own internal operating budget**
for running Projects. (This is distinct from ATOM's B2B billing of the Industry, §9 —
it is the Industry's own program money, not what it pays ATOM.)

**Proposal:** A lightweight, single-currency, **allocation-only** tracker following the
existing hierarchy (§3.1) one level at a time. "FA" here = **Functional Area** (§15),
NOT "Field Agent". **v1 tracks allocation only — no spend logging** (spend = v2, see
next entry). Folds into ATOM **base platform**, not a separate assignable module.

Five pages:
1. **Industry Overall Budget** — Industry enters `total_budget` (+ single currency,
   optional label). One record per Industry.
2. **Overall Budget Dashboard (Industry)** — Total · Allocated (Σ Project allocations) ·
   Unallocated. Per-Project row: allocated, % of total. Covers Default + all Event
   Projects (§7.1). No spend columns in v1.
3. **Project Budget Allocation** — Industry allocates a slice of overall budget to a
   Project.
4. **Project → Functional Area Budget Allocation** — Industry allocates a Project's
   budget down to its configured FAs. v1 stops at FA (no Sub-FA/Task budgets).
5. **Project Budget Dashboard** — Project allocation · Allocated to FAs (Σ) ·
   Unallocated. Per-FA row: allocated, %. No spend columns in v1.

**Business rules (finalized):**
- **Over-allocation = hard block.** Σ Project allocations ≤ Industry total; Σ FA
  allocations ≤ Project allocation. This is the only guardrail needed in an
  allocation-only v1 (no over-spend state can exist without spend).
- Editing Industry total below the amount already allocated to Projects = hard block.
- Editing a Project's allocation below the amount already allocated to its FAs =
  hard block (same rule, one level down).
- Allocation is a **parent-sets-child** act: Industry sets Project and FA allocations;
  the FA-owning Institution does not set its own allocation.
- **Currency:** single, Industry-level. No multi-currency.

**Access control:** New RBAC permissions (platform-admin capability rows, e.g.
`Budget: View` / `Budget: Manage`) — folded into base platform, so NOT a §8.2 module
matrix row. Dashboards/budget functionality **may be visible to Institution/Individual
per the RBAC permission granted**. Constraint: this must NOT flatten RBAC/PBAC/ABAC
(§10, §16) — RBAC grants the *capability*, while Project isolation and Functional Area
isolation (§10) still scope *which* budgets a viewer sees (an Institution sees its own
FA slice, not siblings). Caution: don't hand budget-view to participant User Types
(e.g. Athletes) via a Project Role by default (§7.7.2).

**Related context sections:** §3.1, §7.1, §7.4, §8.1 (base platform target), §9
(revenue-neutral; not a billing SKU), §10, §11, §14 (new Phase 1.5), §15 (FA =
Functional Area)

**Feasibility:** Feasible now. No AMS/TMS dependency; all prerequisites (Industry,
Project, FA config, RBAC/PBAC/ABAC, Audit) are Phase 1.

**Status:** Committed to Phase 1.5 (per user decision 2026-07-14)

**Notes:** Folds into ATOM core (not a separate module) — user decision 2026-07-14.
Persisting to atom-context.md (§8.1, §9, §10, §14 Phase 1.5, §15) is deferred until
the user confirms satisfaction with the flow.

---

### [2026-07-14] Budget spend tracking — v2 flow (deferred from v1)

**Problem:** v1 tracks allocation only. To know how much of an allocated budget is
actually consumed, ATOM needs a spend-logging layer. Explicitly deferred to v2 per
user decision 2026-07-14.

**Proposal (v2 flow outline, to be detailed later):**
- Record spend against a **Functional Area** (`fa_id`, amount, date, note, source);
  roll spend up to Project and Industry.
- Dashboards (v1 Pages 2 & 5) gain **Spent** and **Remaining** columns plus an
  **over-budget flag** (spent > allocated is allowed + flagged; real money can't be
  blocked).
- **Decisions to make in v2:** (a) spend source — manual entry vs auto-derive from the
  Expenses/Payments modules (§8.2/§8.3), noting auto-derive introduces a §11 module
  dependency; (b) who logs spend — Industry-side vs the FA-owning Institution (adds an
  Institution-workspace surface + self-reported-spend trust boundary); (c) confirm
  over-spend = allow + flag.

**Related context sections:** §8.2/§8.3 (Expenses, Payments), §10, §11, §14

**Feasibility:** Later phase (v2). Design flow now optional; not building in Phase 1.5.

**Status:** Proposed (v2)

**Notes:** Keep separate from the v1 allocation tracker so v1 scope stays clean.

---

### [2026-07-17] Project Progress Tracking v1 — backend-computed Task completion %

**Problem:** A Project has no at-a-glance completion signal. The Industry (and
participants) can't tell how far along a Project is without inspecting Task Boards.

**Proposal:** A backend-computed, read-only percentage per Project — never manually
set:
`Progress % = (Completed Tasks / Total Tasks) × 100`, counting **Task Board Tasks**
(§3.1; some UI copy says "Tickets" — Task is canonical per §13). Folds into the base
platform (like Budget Tracking), not a §8.2 module.

**Rules (finalized 2026-07-17):**
- **Authoritative Task status set:** To Do · In Progress · Reopen · Completed ·
  Cancelled. Progress is computed from a Task's *current* status.
  - Completed Tasks = count in status **Completed**.
  - Total Tasks = all Tasks **except Cancelled** (= To Do + In Progress + Reopen +
    Completed).
  - **Reopen counts toward Total, not Completed** — an open bucket; moving
    Completed → Reopen drops the %. Falls out of "count by current status."
- New Project = **0%** (zero Tasks; `0/0` defined as 0%, never NaN/100%).
- **Rounded to nearest integer, no decimals.**
- Only Tasks counted (no sub-task entity in the hierarchy).
- Computed **flat** across all of a Project's Tasks (all FAs), not rolled up from FA.

**Surfaces (4):** (1) Project card on the Industry Projects list; (2) Project Overview
page; (3) Task Board page; (4) Industry Overview (Home) "ongoing projects" section —
one tracker per project.

**Supersedes:** the retired Phase 1 §7.5 FA-based model (`Completed FAs / Total FAs`).

**Access control (decision):** **No dedicated RBAC permission.** Unlike Budget (money +
manageable → explicit `Budget: View`/`Manage`, §8.5/§10), Progress is a read-only
derived value shown inside pages the viewer already reaches. Visibility piggybacks on
page/role access: Projects list + Industry Overview are Industry-only surfaces; on Task
Board / Project Overview it renders for Industry and Institution but **not on the
Individual participant surface** (UI-surface rule, not a permission). §10 Project + FA
isolation still implicitly scope which project's Tasks feed the number.

**Considered and deferred (NOT in v1.5 scope):** FA-level progress rollup (Completed
Tasks in FA / Total in FA). Would restore symmetry with FA-level Budget dashboards and
fit the FA-scoped Task Board page, but explicitly deferred per user 2026-07-17. Revisit
alongside Institution FA-scoped Roles in Phase 2 (§7.7.3).

**Related context sections:** §3.1, §7.1, §7.4, §7.5 (rewritten), §7.8, §10, §12,
§14 (Phase 1.5), §15

**Feasibility:** Feasible now. No AMS/TMS dependency. Task status model (To Do / In
Progress / Reopen / Completed / Cancelled) already exists in this ATOM instance — the
earlier "needs a Task completion status" prerequisite is resolved.

**Status:** Committed to Phase 1.5 (per user decisions 2026-07-14 / 2026-07-17)

**Notes:** Overturns the documented §7.5 Phase 1 FA-based progress decision — flagged
to and requested by the user. Persisted to atom-context.md §7.5, §12, §14, §15 on
2026-07-17.

---

### [2026-09-17] Command mode mechanics — force-join model (RESOLVED, Phase 1)

**Problem:** "Command" existed only as a label (§7.2 "cannot be rejected", §14 Phase 1,
§15 glossary) with **no defined mechanics** — the earlier analysis found that gating
Command behind a form would silently recreate a reject loophole, and nothing specified
what state a commanded member lands in, how the outstanding form is enforced, who may
issue a Command, or how the org escapes a non-compliant commanded member.

**Proposal (now specified, not a draft):** Command joins the target immediately and
unconditionally. Two states — **Active** (no obligation) and **Active — Details Pending**
(outstanding form). Details-Pending is enforced by a narrow-only ABAC policy
`P-COMMAND-OBLIGATION` that narrows only data-dependent actions (attendance,
participation, credential/accreditation) before the deadline and **auto-locks** the
member on deadline breach with **no escalation**; a §8.1 notification fires on lock.
No auto-assigned Tasks (protects the §7.5 progress denominator). Targets **existing**
ATOM users/orgs only (no "New" force-onboarding). Issuable by Industry/Institution by
default; Individual-type roles need a `Command: Issue` RBAC permission. Own management
surface parallel to Invitations/Join Requests; status mirrored on the affected party's
Requests & Invitations page (D12). Reversible via the existing Remove capability (B9).
Every issuance / state transition / Remove is audited (§10).

**Related context sections:** §7.2, §7.7 (intro), §7.7.5 (new), §7.7.2/§7.7.3 (grant
axes), §7.6 (Dynamic Form), §8.1 (Notifications), §8.3 (credential/accreditation),
§10 (ABAC + Audit), §12, §14 (Phase 1), §15. Cross-docs:
`ideation/2026-07-31-abac-pbac-access-control.md` (P-COMMAND / P-COMMAND-OBLIGATION
register), `ideation/2026-07-28-user-management-remove-suspend.md` (B9 Remove, D12
status page).

**Feasibility:** Feasible now — Phase 1 (Command is already Phase 1; all prerequisites,
including Remove and the ABAC narrow-only pattern, exist).

**Status:** Committed to Phase 1 (mechanics resolved per user decisions 2026-09-17;
persisted to atom-context.md §7.2, §7.7 intro, §7.7.5, §12, §14, §15 on 2026-09-17).

**Notes:** **Considered but deferred (NOT written into atom-context.md):**
delegation / org pre-fill of the Dynamic Form on the commanded individual's behalf. The
earlier analysis floated it as a "nice to have"; the user has not confirmed it, so it is
parked here only and is out of scope for the committed §7.7.5 model. Revisit if
Details-Pending friction proves high in practice.

---

### [2026-09-17] Custom Eligibility criterion enforcement mode

**Problem:** For Master-Admin-authored custom Eligibility criteria (e.g. Weight,
license/ID, qualifying time), it is undecided whether enforcement is hard-block,
informational-flag, or type-based default. Age/Gender enforcement is settled (automatic);
this gap is only about the extensible custom criteria.

**Proposal:** Pick one of: (a) always hard-block; (b) always informational-flag for a
human reviewer; (c) a per-criterion or type-based default set by Master Admin at
authoring time. Abhijeet parked this ("we will reiterate this tomorrow"), never resumed.

**Related context sections:** §7.9.4 (Eligibility)

**Feasibility:** Feasible now (decision only, no prerequisite)

**Status:** Parked / awaiting decision

**Notes:** §7.9.4 currently documents enforcement as "fully automatic" for Age/Gender;
the custom-criteria mode is the remaining open sub-question. Do not assume hard-block.

---

### [2026-09-17] Capture-field wiring: MA custom criterion → Joining Form field

**Problem:** §7.9.2 states the intended behavior — every Master-Admin-set eligibility
field for a Sport is auto-added and locked on that Sport's Joining Form. But **nothing
currently wires this automatically**: the mechanism that turns "Master Admin adds a custom
criterion on a Discipline" into "a matching capture field appears on the relevant Joining
Form(s)" is not designed.

**Proposal:** Design the generation/sync mechanism (when does the field appear, what
happens to existing forms/live projects, what field type is inferred from the criterion
type, etc.).

**Related context sections:** §7.9.1 (Sports Library), §7.9.2 (Registration Setup),
§7.9.4 (Eligibility)

**Feasibility:** Partly blocked — depends on the Master Admin Sports Library authoring
surface (out of Flow Builder scope) existing.

**Status:** Open / not designed

**Notes:** The design *intent* (auto-lock MA fields on the Sport form) is committed as
fact in §7.9.2; only the wiring mechanism is open.

---

### [2026-09-17] Exact-match registration/nomination brittleness (withdrawals/replacements)

**Problem:** Registration and Nomination are exact-match (`Σ (Q+R)` per contingent per
sport; every zone/role-slot must fill exactly). No behavior is defined for withdrawals or
replacements after registration/nomination: does a withdrawn slot reopen? is there a swap
deadline? This affects both Closed and Open, and both Individual and Team (role-slots).

**Proposal:** Design a withdrawal/replacement/swap flow (slot reopen, re-nomination,
optional deadline cutoff).

**Related context sections:** §7.9.7 (Open Quota), §7.9.8 (Registration & Nomination)

**Feasibility:** Feasible now (design), but explicitly deferred by Abhijeet ("let's take
this later").

**Status:** Deferred (accepted v1 risk)

**Notes:** Flagged inline in §7.9.8 as an accepted v1 risk. Item 4 in the 2026-08-22
open-items follow-up.

---

### [2026-09-17] Mixed User Types on one person in one Project

**Problem:** ATOM enforces one User Type per Individual per Project. Real cases want one
person to hold two User Types in one Project (e.g. Batsman for Cricket AND Player for
Football). Also includes the narrower sport-affinity gap: nothing stops a sport-specific
User Type (e.g. "Batsman") being reused under the wrong sport, since User Types have no
sport-affinity concept.

**Proposal:** Relax the one-User-Type-per-Individual-per-Project rule and/or add
sport-affinity to User Types. Out of scope for Flow Builder v1 to decide unilaterally.

**Core model RESOLVED 2026-11-12 (Gap 6, confirmed via AskUserQuestion):** an
Individual keeps **exactly one Role per Project** (unchanged — Role is the permission
axis), but may hold **multiple User Type grants**, each either **Sport-bound** (tied to
one Sport, e.g. Batsman→Cricket) or **not Sport-bound** (e.g. Volunteer/Media). This is
the §7.9.2 Option 1 / Option 2 split generalized from one grant to a set of grants — not
a new concept. A second/further User Type is granted by **extending the existing "Search
Existing User" dedup action**, not a new invite flow. As a side effect this also closes
the sport-affinity gap (a Sport-bound grant structurally can't drift to the wrong Sport).
*Flagged, not designed:* two Sport-bound User Types within the same Sport; Joining Form
redundancy/pre-fill on a second grant; quota consumed per grant; Dashboard shows the same
person across rows with differing User Type.

**Related context sections:** §7.6, §7.7, §7.9.2 (Option 1/2 split), §7.9.8, §7.9.9
(Dashboard). Source: `atom-flow-builder-registration-nomination.md` §2.9.

**Feasibility:** Later-phase — model settled but **deliberately deprioritized for
implementation (2026-11-12)**: it is the only Flow Builder gap reaching past Flow Builder
into ATOM's core Individual grant model (§7.6/§7.7 Command-time User-Type+Role pairing),
needs substantial core-ATOM changes, and Abhijeet asked to implement it **last**, after
Gaps 1/5/3/4.

**Status:** Core model resolved; implementation deprioritized to a later phase (NOT
committed to canon — would prematurely write a core-identity change as settled
architecture while implementation is explicitly last).

**Notes:** Previously "Deferred to v2" / §14 Phase 2 roadmap. Deliberately kept OUT of
`atom-context.md` §7.6/§7.7 in the 2026-11-12 sync pass because it changes a core identity
rule and is the one resolved gap flagged implement-last — revisit for a canon commit when
that implementation is scheduled.

---

### [2026-09-17] Per-individual multi-Discipline nomination cap

**Problem:** In v1, one individual can be nominated to unlimited Disciplines (uncapped).
Some Industries will want a configurable cap (e.g. "max 3 Disciplines per person").

**Proposal:** Add an Industry-configurable per-individual multi-Discipline cap at
Nomination.

**Related context sections:** §7.9.8 (Nomination)

**Feasibility:** Flow Builder Phase 2 (explicitly deferred from v1).

**Status:** Committed to Flow Builder Phase 2

**Notes:** Reflected in §14 Phase 2 roadmap.

---

### [2026-09-17] Per-Sport Publish gating at Registration Setup

**Problem:** Registration Setup Publish is currently node-wide. Per-Sport Publish gating
(publish one Sport's forms independently, like Quota Setup Level 2's per-sport publish)
was considered but not designed.

**Proposal:** Decide whether Registration Setup should gate Publish per Sport, and if so
design it.

**Related context sections:** §7.9.2 (Registration Setup)

**Feasibility:** Feasible now (design decision)

**Status:** Deferred / not designed

**Notes:** Node-wide Publish is the committed v1 behavior (§7.9.2).

---

### [2026-09-17] Level 2 Min-enforcement mechanism — explicit sign-off

**Problem:** §7.9.6 documents Min enforcement as a hard precondition on a sport's Level 2
Publish (`Σ Q ≥ Min` on every entry, no override). This evolved from an earlier
agent-inferred ratchet-plus-deadline mechanism (D28) and was never explicitly signed off
by Abhijeet in its current publish-gate form.

**Proposal:** Get explicit confirmation that the publish-gate `Σ Q ≥ Min` mechanism (no
runtime ratchet, no deadline) is the intended Min-enforcement model.

**Related context sections:** §7.9.6 (Level 2)

**Feasibility:** Feasible now (confirmation only)

**Status:** Pending explicit confirmation

**Notes:** Flagged inline in §7.9.6. Same treatment requested for D28-derived mechanisms.

---

### [2026-09-17] Master Admin Sports Library authoring surface + edit-after-enablement

**Problem:** Master Admin needs a portal surface to author Sports/Disciplines, their
attributes, Eligibility criteria, and per-Industry entitlement. Additionally, RBAC and
versioning behavior when Master Admin edits a Discipline already live in Projects is
undefined (propagate immediately vs. version/freeze).

**Proposal:** Build the Master Admin Sports Library authoring surface (separate from Flow
Builder) and decide the edit-after-enablement / versioning model.

**Related context sections:** §7.9.1 (Sports Setup / Sports Library scope boundary), §10

**Feasibility:** Separate build — explicitly out of Flow Builder's own design scope.

**Status:** Out of Flow Builder scope / separate build item

**Notes:** Abhijeet: "we are only creating Flow Builder for Industry which will be used in
Project." Recorded here so the dependency isn't lost.

---

### [2026-09-17] Self-Register open sub-items (Open mode)

**Problem:** Several Self-Register aspects are undesigned: (a) the discovery surface (how
an Individual finds an Open leaf — public browse, search, direct link); (b) whether
Self-Register reuses ATOM's existing sign-up or needs a new account-creation flow;
(c) early-close before Max Entries (deadline vs. pure capacity cutoff); (d) lottery-based
Selection as an alternative to manual Selection for oversubscribed events.

**Proposal:** Design the discovery surface and account-creation path first (blocking for
Self-Register to function); early-close and lottery are optional future enhancements.

**Related context sections:** §7.9.3 (Mode of Registration), §7.9.7 (Open Quota), §7.9.8

**Feasibility:** (a)/(b) needed for Open mode to ship; (c)/(d) later options.

**Status:** Open / not designed

**Notes:** From the Open Quota and Registration & Nomination source docs.

---

### [2026-09-17] Industry-facing custom quota fields (D24 / Item-3) — CLOSED, moot

**Problem:** D24 (2026-07-31) had proposed Industry-defined custom quota fields
(display-only) at Quota Setup.

**Proposal:** N/A — no longer needed.

**Related context sections:** §7.9.4 (Eligibility)

**Feasibility:** N/A

**Status:** Rejected / Resolved-as-moot (2026-09-14)

**Notes:** The underlying need is now served one layer up: custom Eligibility criteria are
Master-Admin-authored on the Discipline (§7.9.1, §7.9.4). Industry has no custom-field
authoring at Quota Setup, and per Abhijeet's 2026-09-14 confirmation what Industry does at
Quota Setup is fully defined without it. Reopen only if a genuinely new Industry-facing
(not MA-facing) need surfaces.

---

### [2026-09-24] Roster Management — Project-level shared roster capability

**Problem:** Rosters are currently built per-module (e.g. Athlete MS: a coach creates a
roster of athletes, then runs training sessions against it). §8.2 also lists "Roster" as
one of the assignable Project Modules, but it has no §8.3 detail entry — named but never
actually specified or built. Left as-is, every module that needs a squad of people (AMS,
TMS, Credential, Accreditation) builds and maintains its own divergent copy.

**Proposal:** Lift Roster into a **base-platform** capability (like Budget Tracking, §8.5)
— bundled into standard Industry billing, not a separately-assignable SKU — with a new
**Roster Management** page (Project-level, between Task Board and User Management) plus a
companion **My Rosters** page (Individual workspace). Modules reference a roster by
`roster_id` instead of copying members.

Two pages, three internal views (Roster Management: List / Create-Edit / Detail; My
Rosters: single read-only list). Full flow, page breakdown, and a per-role (Industry /
Institution / Individual) functionality matrix are in the ideation doc §I.

**Business rules (finalized):**
- **Creation:** Industry (whole-Project, any FA) and FA-scoped Institution (own FA
  population only) by default, mirroring `Command: Issue`'s default-on/off split
  (§7.7.5); an Individual only via an explicit `Roster: Create` Role grant.
- **Membership: Individuals only**, never Institutions — a roster is a squad of real
  people for an activity; an Institution participates as creator/owner or via its own
  Individuals' Project membership, not as a roster member.
- **Adding a member** is bounded by the D5 parent-FA-population guardrail
  (`2026-07-25-sub-fa-access.md`) regardless of the roster having no FA tag — a creator
  can only ever see and pick from their own already-granted population.
- **No Functional-Area tag on the roster itself** — it's a pure Project-level object.
  Sport/Discipline is the sole optional tag and the sole filter on the list/picker.
- **Visibility (list/view, distinct from the add-guardrail):** creator; the Industry,
  always; the roster's own members; and the creator's own Institution, for every roster
  any of its own members create (oversight of its own branch — never crosses into a
  sibling Institution's branch). **Known v1 gap, accepted, not resolved:** an Institution
  cannot see a roster the Industry created, even one containing its own athletes —
  visibility never flows Industry → the Institutions whose people are on it.
- **Co-member visibility** within a roster: default-private, per-roster creator opt-in;
  **no minor-athlete-specific override in v1** (decided independently of the Communication
  module's own minor-safeguarding question, which is a different risk shape — active
  contact vs. passive list visibility — and itself still pending Legal/Business sign-off,
  `2026-07-17-communication-module-integration.md`).
- **Membership removal:** a Project member removed from the Project (§7.7.5) is
  auto-removed from every roster, audited.
- **Orphan handling:** ownership escalates up the existing oversight chain — Individual
  creator → their Institution if still present → Industry — never deleted, never
  silently archived (would strand every consuming module's `roster_id`); transfer is
  audited and the new owner notified.
- **Rostering is never an admission path** — every member must already have joined the
  Project via §7.7.
- **RBAC:** `Roster: View / Create / Edit / Manage Members / Delete`, mirroring the
  Budget/Command permission pattern; view-as-member piggybacks on membership (no
  permission needed, same as Project Progress, §7.5).
- **Module consumption:** a module may still layer its own internal sub-grouping on top
  of a roster reference for purposes no other module needs (e.g. AMS splitting a roster
  into morning/evening training batches) — that stays the module's own job, the same
  principle as Sub-FA placement (D4, `2026-07-25-sub-fa-access.md`).

**Phase 2 (explicit follow-on, gated on the "[2026-09-17] Exact-match
registration/nomination brittleness" item above being resolved first):** Publishing a
Nomination or completing a Team instance auto-creates a core Roster, tagged with that
Discipline, **snapshotted at Publish** (not live-synced — deferred until a
reopen/swap/deadline mechanism exists), with Main/Reserve or role-slot status carried as
a per-member attribute. Also Phase 2: AMS/TMS refactor to consume core rosters instead of
their own module-internal ones (gated on AMS/TMS integration work, §8.4).

**New canonical term:** "Roster" gets a §15 glossary entry, explicitly distinct from
Flow Builder's "Team" (role-slot structure), Nomination's "Main/Reserve zone", and
"Contingent" (the registering Institution itself, not a group of people).

**Related context sections:** §7.4, §7.5, §7.7.3, §7.7.5, §7.8, §7.9.8, §8.1, §8.2, §8.4,
§8.5, §9, §10, §11, §12, §13, §15; `2026-07-25-sub-fa-access.md` (D4/D5/D6),
`2026-07-17-communication-module-integration.md` (D4, correction re: precedent — see
ideation doc §Q4), `2026-07-31-abac-pbac-access-control.md` (new policy
`P-ROSTER-VISIBILITY` candidate).

**Feasibility:** Core = feasible now, no AMS/TMS dependency (Phase 1.5, same prerequisites
as Budget Tracking). Flow-Builder materialisation + AMS/TMS consumption = Phase 2, gated
on the withdrawal-brittleness item above and on AMS/TMS integration work (§8.4).

**Status:** Committed to Phase 1.5 (core) / Phase 2 (Flow Builder materialisation +
AMS/TMS consumption), per user decision 2026-09-25.

**Notes:** Full reasoning, nine resolved open questions (Q1–Q9), and the consolidated
flow/page/role-matrix synthesis are in `ideation/2026-09-24-roster-management.md`.

---

### [2026-10-16] Goa env — Industry-provisioned Institutions (Khelo Goa) + switcher lockdown

**Problem:** A client-specific deployment ("Goa") wants top-down provisioning:
remove the Individual's self-service "Create Institution Profile" / "Create Industry"
switcher options; have exactly one pre-provisioned Industry ("Khelo Goa"); and let
Khelo Goa create Institutions on behalf of an Individual, link that Individual as
owner, and optionally add the new Institution to Project(s) at creation time. This
contradicts the canon that Institutions are Individual-created, self-service
(§4, §5.2, §12).

**Proposal (under review — not yet finalized):**
- New RBAC capability on the Industry workspace (e.g. `Institution: Provision`),
  off by default, mirroring the `Command: Issue` / `Roster: Create` gated pattern.
- A `created_by` (Industry) vs `owned_by` (linked Individual) data distinction on
  the Institution object — today creator == owner.
- An owner-link model that reuses the §7.7.2 "New" invite-by-email pattern when the
  target Individual has no account, and a consent/accept (pending-link) step before
  the workspace attaches — architecturally the mirror of MA-creates-Industry-and-
  links-Individual (§5.3), which is the existing precedent for "admin provisions a
  workspace on behalf of an Individual."
- Resolve 3c ("add to Project at creation") against the FA-grant join model
  (§7.7.3/§7.7.4, §11) — an Institution has no whole-Project membership, only FA
  grants via apply/invite/Command.
- Decide env scoping: dedicated single-tenant deployment (config-level disable of
  switcher options) vs. a new runtime per-tenant feature-flag framework (does not
  exist in ATOM today — module assignment §8 is the only per-tenant capability gate).

**Related context sections:** §2, §3.1, §4, §5.2, §5.3, §6, §7.7.2, §7.7.3, §7.7.4,
§7.7.5, §8 (module assignment as the only per-tenant gate), §8.6 (orphan/transfer
precedent), §10, §11, §12

**Feasibility:** Core = feasible as an extension of the §5.3 MA→Industry linking
primitive, but requires new primitives (RBAC permission, created_by/owned_by split,
pending-link consent state, env-scoping decision). 3c is underspecified against the
FA-grant model. Env-level switcher toggling would be ATOM's first per-tenant
workspace-switcher gate unless Goa is a dedicated deployment.

**Status:** Under review

**Notes:** Logged from the 2026-10-16 change-request review. Key correction: "Create
Industry" is already NOT self-service in canon (§5.3) — removing it in a single-
Industry env is consistent with, not a departure from, the existing model.

---

### [2026-10-22] Project creation — add "Infrastructure" project type

**Problem:** The Project Type dropdown currently offers Training / Tournament / Scouting /
Others. Sports departments (Khelo Goa, Meghalaya) also run facility/venue
build-and-maintenance work that fits none of these cleanly.

**Proposal:** Add "Infrastructure" as a fifth value to the Project Type dropdown. Order:
Training, Tournament, Scouting, Infrastructure, Others (Others stays last). Additive enum.

**Decisions (finalized 2026-10-22):**
- **Label-only in this release** — no module/FA gating. Design the enum **extensible** so
  it can drive module/FA defaults in a future release, but implement label behavior now.
- **Model correction:** the form has TWO separate concepts — **Project Mode**
  (Default / Event) as a **toggle at the top of the form**, and **Project Type**
  (Training/Tournament/Scouting/Infrastructure/Others) as a **dropdown**. The Project Type
  dropdown is **rendered only when Project Mode = Event**; it does NOT appear for
  Default-mode projects. "Infrastructure" is therefore an Event-mode-only option.

**Related context sections:** §7.1 (architectural Default vs Event axis = the new Project
Mode toggle; the Type dropdown is a distinct PRD-level axis not yet documented in
atom-context.md).

**Feasibility:** Feasible now — additive, no module/dependency prerequisite.

**Status:** In Development (started 2026-10-23; all envs incl. Goa + Meghalaya prod).

**Notes:** Persisted to atom-context.md §7.1.1 (Project Mode vs Project Type distinction +
Infrastructure value) 2026-10-23.

---

### [2026-10-22] Project creation — structured geographical scope (Continent/Country/State[/District])

**Problem:** Geo scope today is an enum (Global / Continental / Country / State) with a
single free-text "Location" field shown regardless of scope — unstructured, unfilterable,
inconsistent data. Request title says "map with districts" but body only specifies
country/state — district ambiguity to resolve.

**Proposal:** Make Location structured and scope-dependent: Global → no field;
Continental → Continent dropdown (6, no Antarctica); Country → Country dropdown; State →
dependent Country→State cascade. District confirmed in scope but phased (below).

**Decisions (finalized 2026-10-22/23):**
- **Phased, forward-compatible approach** to avoid rework:
  - **Phase A (this release):** Global / Continental / Country / State only. ISO 3166-1
    countries, ISO 3166-2 states, searchable comboboxes, cascading reset. **Schema is
    built forward-compatible now** — a `district` table with `state_id` FK ships from day
    one alongside `country`/`state`, unpopulated/unused in UI. Phase B becomes a data+UI
    addition, not a redesign.
  - **Phase B (future release):** activate "District" as a 5th scope value. Data source:
    India **Local Government Directory (LGD)**, Ministry of Panchayati Raj (~780 districts,
    stable codes), India-first. Countries without a seeded district dataset do NOT offer
    the District option (fall back to State as deepest) — never an empty dropdown.
- **Continents:** fixed 6 — Africa, Asia, Europe, North America, Oceania, South America
  (Antarctica dropped).
- Store stable IDs/ISO codes, not display strings.
- **Existing-project migration:** preserve old free-text Location as read-only legacy
  value; require structured selection on next edit; optional one-time admin cleanup pass.

**Related context sections:** §7.1, §7.9.4 (residency eligibility — geo data could later
feed this), §4/§7.9 (institution lineage already models National/State/District tiers —
ideation 2026-07-20-flow-builder-ideation-v2.md).

**Feasibility:** Phase A feasible now (ISO 3166-1/-2 static seed, ship-once, searchable
combobox UX). Phase B feasible via LGD India seed. Migration of existing free-text Location
is the main rollout risk.

**Status:** **Phase A: In Development** (started 2026-10-23; all envs). **Phase B (District):
not yet scheduled, pending prioritization** — committed in principle, timing OPEN (user
never answered the scheduling question). Forward-compatible `district` table ships in
Phase A unpopulated so Phase B is a data+UI addition, not a redesign.

**Notes:** Biggest rollout risk of the four changes = backfilling existing Goa/Meghalaya
projects' free-text Location. Phase A persisted to atom-context.md §7.1.2 2026-10-23;
Phase B noted there as planned-but-unscheduled. The only unscheduled item across all 4
changes is Phase B district timing.

---

### [2026-10-22] Project creation — single banner → multi-image carousel (up to 5)

**Problem:** Project creation takes one banner image; project details page shows a single
static banner. Limited for showcasing venues/events.

**Proposal:** Multi-image upload, ordered, rendering as an auto-scrolling carousel on the
Project Details page. First image = cover (used on project cards). Per-image
add/remove/reorder/replace on edit. 1 image → static (no autoplay); 2–5 → carousel.

**Decisions (finalized 2026-10-23):**
- Current state: banner is **mandatory, single image, JPG/PNG only, max 2MB.**
- **New: min 1 (stays mandatory, NOT optional), max 5.** File types stay **JPG/PNG**
  (WebP dropped — not currently supported, not requested). **2MB-per-image cap carried
  forward** (no size increase).
- 16:9 crop and 5s autoplay interval = recommended defaults, non-blocking, pending final
  dev/design sign-off.
- **Migration:** copy each existing project's single banner into carousel slot #1
  automatically (lossless; every project already has exactly one since banner was
  mandatory).

**Related context sections:** §7.1 (Project Details surface), §7.5 (Project card / Industry
Overview surfaces — cover image = slot #1).

**Feasibility:** Feasible now. Schema change banner_url (string) → banner_images (ordered
array); auto-migration clean and lossless.

**Status:** In Development (started 2026-10-23; all envs).

**Notes:** Because banner was mandatory, every existing project migrates to exactly one
carousel image — no empty/placeholder case for legacy data. Persisted to atom-context.md
§7.1.3 2026-10-23.

---

### [2026-10-22] Individual profile — free-text bio field

**Problem:** After registration an Individual has no self-description field; Industries
reviewing applications/invites/nominations see only structured fields.

**Proposal:** Optional free-text "Bio" (500 chars, plain text), editable via Profile →
Edit Profile. Visible to self + any Industry/Institution that can already see that
Individual in a join/nomination/roster context (piggybacks on existing visibility, like
Project Progress §7.5 — no new permission). Not a fully public internet profile in v1.

**Decisions (finalized 2026-10-23):**
- **No existing "About" section** on the Individual profile — bio is a **net-new field/
  section**, NOT nested in a pre-existing About block.
- **500-char limit**, plain text (no rich text/HTML).
- Visible to Industry wherever they already view that Individual's profile (application
  review, roster, etc.) — consistent with the piggyback-on-existing-visibility model.
- Basic profanity filter + PII-pattern handling (strip/flag email/phone/URL) given minor
  athletes; full moderation deferred.

**Related context sections:** §2 (Individual root identity), §6 (Individual workspace =
personal profile), §7.7.1/§7.7.2 (profile seen during apply/invite), §7.9.8 (Search
Existing User), §8.6 (minor-safeguarding precedent — bio by/about a minor is a PII risk).

**Feasibility:** Feasible now. Nullable additive field — no migration needed.

**Status:** In Development (started 2026-10-23; all envs).

**Notes:** Individual-workspace profile only — NOT the Institution or Industry profile.
Persisted to atom-context.md §6.1 (new Individual Profile subsection) 2026-10-23.

---

### [2026-11-12] Flow Builder Gap 2 — Registration Setup splits into Option 1 (Sports-Based) / Option 2 (Non-sport)

**Problem:** The Registration Setup tree forced every Joining Form under a Sport
(`Sport → User Type → Sub-Type → Form`), leaving sport-agnostic User Types (Official,
Support Staff, Volunteer, Media, Sponsor) with no valid home — they'd have to be
duplicated under every Sport or arbitrarily parented to one.

**Proposal (RESOLVED 2026-11-12, AskUserQuestion-confirmed):** two parallel,
coexisting branches in the same node/Project — **Option 1 (Sports-Based)** unchanged,
and **Option 2 (Non-sport)**: `User Type → Sub-Type → Joining Form` with no Sport axis,
no MA-locked eligibility section, Industry palette only. Both can be built in one
Project. Matches the SportsEngine/TeamSnap parallel-track pattern; the "General
pseudo-Sport bucket" alternative was rejected. **Option 2 is quota-exempt for v1.**

**Flagged future (not built):** an optional **Project-granularity Max/Min** cap per
Option-2 User Type (the Quota Setup entry shape already supports Project granularity,
§7.9.5 — the gap is only a non-Sport entry point into it).

**Related context sections:** §7.9.2, §7.9.3, §7.9.8. Source:
`atom-flow-builder-sports-registration-setup.md` §37.

**Feasibility:** Feasible now — Phase 1 (Flow Builder v1).

**Status:** Committed to Phase 1 — persisted to atom-context.md §7.9.2 (Registration
tracks), §7.9.3 (toggle scope), §12, §15 on 2026-11-12.

**Notes:** The future Project-granularity Option-2 cap remains undesigned.

---

### [2026-11-12] Flow Builder Gap 7 — per-Sport Industry "Open Registration" toggle

**Problem:** Registration & Nomination opened automatically only on the **whole node's**
full Level 2 rollup — blocking every Sport behind the slowest one, and blocking
non-participant roles behind participant quota math they don't need.

**Proposal (RESOLVED 2026-11-12, AskUserQuestion-confirmed):** registration opening
becomes an explicit, manually-flipped Industry **"Open Registration" toggle**, **per
Sport** for Option 1 (available once that Sport's Level 2 Published, or Open Quota
Published for Open mode — the Open-shaped equivalent, since Open has no Level 2), plus a
**separate toggle for Option 2** (requires only its own forms Published; quota-exempt).
A Sport that finishes early can open early. **Min-enforcement / no-override (§7.9.6) is
unchanged** — only the opening trigger changed from automatic whole-node rollup to
per-Sport Industry-gated. Option 2 has **no Nomination step**; its Institution-mediation
is a **per-User-Type flag**.

**Flagged (not designed):** whether the toggle opens Registration + Nomination together
or separately per Sport; the exact "direct" registration mechanism for Option 2.

**Related context sections:** §7.9.8 (supersedes the whole-node rollup *opening*
trigger), §7.9.6 (Min unchanged), §7.9.2 (Option 2). Source:
`atom-flow-builder-registration-nomination.md` §6.

**Feasibility:** Feasible now — Phase 1 (Flow Builder v1).

**Status:** Committed to Phase 1 — persisted to atom-context.md §7.9.8, §12, §14 on
2026-11-12.

**Notes:** The two flagged sub-items above stay open for a later design pass.

---

### [2026-11-12] Flow Builder Gap 1 — Open-event lifecycle (deadline, lottery, states, notifications, Team paths)

**Problem:** Open Quota (§7.9.7) had the quota math (Max Entries + Selection target) but
no end-to-end lifecycle — no deadline, no surfaced pending/full state, no outcome
notifications, no defined Reserve-promotion mechanism, no reopen rule, and Team-under-Open
was single-path.

**Proposal (RESOLVED 2026-11-12, all 7 items AskUserQuestion-confirmed):** (1) optional
Registration Deadline alongside Max Entries (close on whichever first); (2) Selection
method Manual **or** Random draw, Industry's choice per instance (weighted-ticket out);
(3) explicit "Self-Register closed/full" + per-applicant "Submitted — pending Selection"
states; (4) reopen/extend **pre-Selection only** (post-Selection and cross-edition deferral
out); (5) Reserve promotion stays **manual** — withdrawal reopens the slot as a drag
target (auto-promotion/claim-window pattern considered and **rejected**); (6)
Selection-outcome notifications (Selected / on Reserve / not selected) via base
Notifications (§8.1), not phase-gated; (7, ORIGINAL — SUPERSEDED 2026-11-13, see below)
Team-under-Open gets **both** a captain-led whole-team path and a free-agent individual
path (free agents forced to pick a Sub-Type/role at registration).

**Flagged (not designed):** ~~how Path-A (captain) and Path-B (free agent) share the one
cap~~ — moot, see 2026-11-13 supersession below; exact notification copy/timing; lottery
sub-quotas.

**Related context sections:** §7.9.7, §7.9.8 (brittleness), §8.1. Source:
`atom-flow-builder-quota-setup.md` §9.7; research `2026-11-05-open-events-and-non-sport-
usertype-forms-research.md`.

**Feasibility:** Feasible now — Phase 1 (Flow Builder v1). Notifications already exist.

**Status:** Committed to Phase 1 — persisted to atom-context.md §7.9.7, §12, §14 on
2026-11-12. **Item 7 superseded 2026-11-13** — see the dedicated entry below;
atom-context.md updated same day.

**Notes:** The 2026-11-05 research doc was pure research (open questions) — this entry
records only the subsequently-confirmed decisions, not the research alternatives.

---

### [2026-11-13] Flow Builder Gap 1, item 7 — Team-under-Open redesigned around persistent "My Teams" entity

**Problem:** The 2026-11-12 resolution above gave Team-under-Open two parallel entry
routes (captain-led whole-team + free-agent individual) sharing one cap, with the
sharing mechanic explicitly flagged as undesigned.

**Proposal (SUPERSEDES 2026-11-12 item 7, not a silent overwrite):** Abhijeet brought a
fully worked 34-step UX flow. Team becomes a **persistent, ATOM-wide "My Teams" entity**
— an Individual builds it once (name, Sport, Gender/Age category, roster via
search-and-invite accept/reject), independent of any Project — then **Applies as Team**
to a specific open event. ATOM hard-blocks the application unless the roster **exactly
matches** the Discipline's Playing (Master-Admin-fixed) + Reserve (Industry-set) total —
no partial-roster applications. Applying enters the flat applicant pool directly
("Submitted — pending Selection") — no separate verification/approval gate; Selection
(§7.9.4/§9.4, unchanged mechanic) is still the only place a team is picked to play, now
at **team granularity** (Main/Reserve = which teams, not which individuals). **Team
Manager/Captain is not a Role or User Type** — just the creator, who may also add
themselves to the roster — confirmed explicitly to avoid conflict with the locked
one-Role-per-Individual-per-Project rule (Gap 6, §2.9).

**Net effect on Quota Setup:** the Industry-authored Sub-Type playing-breakdown field
(§8/§9.5's "5 Batsman/4 Bowler/2 All-Rounder" pattern) is dropped entirely — role
composition inside a self-assembled roster is the Team Manager's business, not ATOM's.
Quota Setup collapses to **three fields**: Max Teams that can apply (team-denominated
cap, replacing per-Sub-Type Max Entries), Max Playing Team (Selection target, unchanged
concept), Max/Min Reserve per team (unchanged, now the number completing the
roster-exact-match target). This makes the previously-flagged "how do Path A and Path B
share the same cap" item **moot** — there is no Path B, at least for now. Free-agent
entry is **dropped, not ruled out permanently** — Abhijeet: "We don't need this flow now.
My flow will be the one."

**Flagged (not designed):** UX for a Team Manager managing roster size across multiple
target events with different Reserve requirements; whether a disbanded/edited My Teams
entity affects an already-submitted pending Team Application (withdrawal-brittleness
class); where "My Teams" itself (an Individual-account-level, cross-Project feature) is
documented architecturally, since it is not a Flow Builder canvas.

**Related context sections:** §7.9.7 (Open Quota — Team under Open), §12, §14, §15
glossary (My Teams, Selection). Source: `atom-flow-builder-quota-setup.md` §9.8 (new;
§9.5 and §9.7 item 7 annotated superseded in place, not deleted);
`2026-11-12-flow-builder-registration-quota-setup-gaps.md` Gap 1 addendum;
`2026-11-12-flow-builder-open-event-full-flow.md` resynced (Node 3/Node 4).

**Feasibility:** Feasible now — Phase 1 (Flow Builder v1); simpler than the superseded
dual-path model (fewer new fields, no cap-sharing mechanic needed).

**Status:** Committed to Phase 1 — persisted to atom-context.md §7.9.7, §12, §14, §15 on
2026-11-13. Marked DONE by Abhijeet same session.

**Notes:** Explicitly recorded as a supersession per Abhijeet's request, not a silent
overwrite — the superseded 2026-11-12 "both paths" text stays visible (struck through /
annotated) in both atom-context.md and the source ideation doc rather than being deleted.

---

### [2026-11-12] Flow Builder Gap 3 — reuse one Joining Form across multiple User Types/Sub-Types

**Problem:** Registration Setup's Form Builder is strictly per-leaf (one form per
`Sport × User Type × Sub-Type`) with no copy/template/apply-to-many affordance — N
near-identical Sub-Type forms must be rebuilt field by field, with real typo/
single-source-of-truth risk. Compounds with Gap 2 (Option 2 adds more leaves).

**Proposal (OPEN — not yet decided):** options put to Abhijeet, none chosen: (a)
"Duplicate form" action (copy, diverges freely); (b) linked "Form Template" entity (edits
propagate, more build, raises MA-locked-field cross-Sport question); (c) multi-select
apply during initial build. Does not reopen D18 (leaf-only forms, no structural
inheritance) — this is a convenience action on top of the independent-leaf model.

**Related context sections:** §7.9.2 (Registration Setup Form Builder). Source:
`2026-11-12-flow-builder-registration-quota-setup-gaps.md` Gap 3.

**Feasibility:** Feasible now (authoring-convenience; lowest architectural risk).

**Status:** Proposed / open — to be worked after Gap 5.

**Notes:** Open question: copy-once (simple, diverges) vs. live template (stays in sync,
more build + MA-locked-field cross-Sport interaction).

---

### [2026-11-12] Flow Builder Gap 4 — bulk quota-setting across many Disciplines × User Types

**Problem:** Quota Setup Level 1 entry creation is a guided "+Add Quota" flow, one entry
at a time; a multi-sport Games (e.g. 10 Sports × 3 User Types = 30+ entries) repeats it
with mostly the same numbers. The one-at-a-time flow is intentional (applicable User Type
per Discipline isn't knowable in advance) — any bulk fix must preserve that correctness.

**Proposal (OPEN — not yet decided):** options put to Abhijeet, none chosen: (a) matrix/
grid entry (needs a rule for cells where the User Type doesn't apply to a Discipline's
Type — Individual/Double/Team field-shape differences); (b) "apply same value to multiple"
bulk-edit after creation; (c) per-entry "copy numbers to..." action.

**Related context sections:** §7.9.5 (Quota Setup Level 1). Source:
`2026-11-12-flow-builder-registration-quota-setup-gaps.md` Gap 4.

**Feasibility:** Feasible now (authoring-convenience; lowest architectural risk).

**Status:** Proposed / open — to be worked after Gap 5.

**Notes:** Open question: is the pain mainly creation (grid) or re-editing (bulk-edit)?

---

### [2026-11-12] Flow Builder Gap 5 — optional Team Manager alongside each Team

**Problem:** New requirement — every registered Team should optionally have a Manager.
No concept of this exists anywhere in canon. A Manager is structurally unlike the existing
Team role-slot model (counts that must sum exactly to a Master-Admin-fixed playing total):
it's **optional**, **exactly one per team**, and must **not** count against the fixed
playing-member total.

**Proposal (OPEN — net-new modeling, not yet decided):** likely a separate "Manager"
field on the Quota Setup Level 1 Team template, explicitly outside the Max/Min/role-
breakdown/Reserve sum. Central open question: is Manager a new **User Type** (own Joining
Form, possibly sport-agnostic → ties to Gap 2 Option 2) or a lightweight **team attribute**
(name/contact, no separate person record)? Also: generic to all Team Disciplines or
per-Discipline opt-out; confirm it sits outside the fixed playing total.

**Related context sections:** §7.9.5 (Quota Setup Level 1, Team), §7.9.2 (Registration
Setup; Option 2 if sport-agnostic), §7.9.8 (Team registration). Source:
`2026-11-12-flow-builder-registration-quota-setup-gaps.md` Gap 5.

**Feasibility:** Feasible now as design, but net-new modeling — next gap to be worked.

**Status:** Proposed / open — next in the working order (before Gaps 3+4).

**Notes:** May reuse whatever "doesn't count toward a fixed total" quota shape Gap 2's
parked Option-2 Project-granularity item lands on.
