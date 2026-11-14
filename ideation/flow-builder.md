# ATOM Flow Builder — Flow & Screens Spec

**Purpose of this file:** a screen-by-screen, mockup-ready description of the
Flow Builder module — what's on each screen, what's in the left menu vs. the
canvas, what the components are, and how a user moves through the flow. This
is derived from the resolved design decisions in
`ideation/2026-07-20-flow-builder-ideation-v2.md` (the full reasoning/decision
log — read that if you want the *why*; this file is the *what it looks like*).

Written for handing to a mockup/UI generation tool. Where a screen isn't
fully designed yet, it's marked **[NOT YET DESIGNED]** — don't invent detail
for those, just block them out.

---

## 1. What Flow Builder Is

Flow Builder is an **Industry-workspace configuration tool**. Before a
Project can accept registrations, the Industry uses Flow Builder to define:
who can join and how (Hierarchy), which sports/events are active, what
"types" of participant exist and what data they submit, how many of each
type can join per event/institution (quota), and how those slots get filled
with named individuals (nomination).

It has **two tabs**, opened from the Project's admin area:

1. **Hierarchy**
2. **Registration & Quota Setup**

---

## 2. Tab 1: Hierarchy

**Purpose:** build the Project's participation structure — which
Functional Areas exist, and which Institutions and Individuals are
attached to the Project and how they're organized. Canonical spec:
`atom-context.md` §7.9.0; this section is the same content at UI-spec
fidelity.

### Layout
A single **visual canvas** (node-based, drag-and-drop), with a **Node
Library** panel to add new nodes.

### Node Library (left panel)
Three node types available to drag onto the canvas:
- **Functional Area (FA)**
- **Institution**
- **Individual**

### Legal parent/child edges

**Project, Institution, and Individual can each parent FA, Institution, or
Individual as direct children. The only restriction: FA cannot parent
FA.** This lets an Institution or Individual be positioned as a **"Project
Owner"** — overseeing one or more FAs by literally parenting them (e.g.
Project → an Individual → several FA nodes, each FA continuing normally
with its own Institution/Individual descendants below it). Real-world
motivation: the Industry wants to add a person or org that manages the
overall Project, or a named subset of FAs, rather than belonging under one
single FA.

**Individual is not always a leaf** — it stays a leaf only when nothing is
added under it, same as any other node type; it gets the identical
parenting capability (and its own "Open sub-canvas" button once it has
children) as Institution.

**Permissions/RBAC for an entity acting as a Project Owner are explicitly
not yet defined** — do not assume Configure/Publish access, read-only, or
anything else until this is designed as its own thread. Flagged, same
treatment as the long-deferred "Institution-level roles" item from D10/D11.

### Node types on the canvas

**FA node**
- Fields: name, description, **FA Head** (assignee), **Notification
  Recipients** (checkboxes: FA Head / Assigned Institution Admins /
  Assigned Industry Users / Assigned Individuals / Project Managers).
- Shows a count of linked Institutions/Individuals (e.g. "12 institutions
  linked").
- Can parent Institution or Individual nodes. Cannot parent another FA.
- **FA always has an outgoing connection handle, no matter how deep it's
  nested** — FA is **boundary-transparent** (never creates its own
  sub-canvas), so it needs a handle wherever it sits to parent its own
  Institution/Individual children inline. See "Connection handles, per
  canvas level" below.

**Institution node**
- Fields: ID, a **Command** action (§7.7.5 of `atom-context.md` — no
  Invite action on this canvas), a read-only **type tag** (e.g. Academy /
  College / Club / School — a fixed list the Institution picks when it
  creates its own profile; Flow Builder only displays it, doesn't author
  the list), a **count badge** (e.g. "6 linked") showing how many of its
  own children exist, and status.
- **Status:** no generic label badge. A Commanded node that's fully Active
  shows **no status badge at all**. The **only** status ever shown is a
  **"Details Pending"** badge (§7.7.5's Active — Details Pending),
  displayed only while the Project's Dynamic Form for that node is
  incomplete, clearing automatically once it's filled.
- **"Open sub-canvas"** button → opens a nested canvas scoped to that
  Institution, breadcrumbed with real node names (e.g. "Hierarchy > ABC
  Hotels Group"), where its own child FA/Institution/Individual nodes are
  added.
- **Sub-canvas nesting is uncapped, but strictly level-isolated.** An
  Institution inside a sub-canvas may itself open a further sub-canvas of
  its own children, recursively, with no fixed depth limit (e.g. Hierarchy
  > National Federation > State Body > District Club > Team). The
  invariant: **a new sub-canvas boundary is created only by Institution or
  Individual nodes.** Within one such boundary you see the local root's
  direct children, **plus**, for any of those children that's an FA, that
  FA's own direct children too (FA is boundary-transparent) — but if a
  child is itself an Institution or Individual, going further requires
  opening *its* sub-canvas, which is where the next boundary starts. A
  node's own children are visible only inside that node's own sub-canvas
  (or inline through a transparent FA) — never on the canvas you opened it
  from. See the worked example under "Connection handles, per canvas
  level" below.

**Individual node**
- Represents a single participant. Not always a leaf — see "Legal
  parent/child edges" above.
- **Role** (Project permission mapping) is assigned in the **Command
  modal**, not shown on the node face.
- **User Type** (see Registration Configuration, §4.2) is also assigned at
  Command time, not authored here.
- **Status:** same rule as the Institution node above — no badge when
  Active, a single labeled "Details Pending" badge when the Dynamic Form
  obligation is outstanding.

### Connection handles, per canvas level

**The current canvas's local root (Project, or whichever
Institution/Individual the canvas is scoped to) has an outgoing
connection handle. Every FA node on the canvas always has one too,
permanently — FA is boundary-transparent, so it must always be able to
parent its own children inline no matter how deep it sits. Every other
node has none** — a non-root Institution/Individual only gains a handle
once you open *its* sub-canvas and it becomes the local root there. A
dropped node can only attach to the current root or to a visible FA;
dropping it near a sibling Institution/Individual does nothing — no
connection forms, no orphan node.

- **Main canvas:** Project is root. A newly dropped FA, Institution, or
  Individual snaps onto Project's handle; any FA already on the canvas
  also has its own permanent handle, so its direct children render inline
  alongside it.
- **Project Owner example:** Project → Individual "Jane Smith" (Commanded
  directly under Project, no FA involved yet). Jane Smith has no handle of
  her own on the main canvas — opening her "Open sub-canvas" makes her the
  local root there, with the only Institution/Individual-type handle in
  that view. Dropping FA nodes "Broadcasting & Media" and "Competition
  Management" into her sub-canvas gives each its own permanent handle
  immediately; their own Institution/Individual children render inline in
  that same sub-canvas, right below each FA, with no further click needed.
- **A Level-1 sub-canvas** (opened from an Institution on the main canvas,
  e.g. "Rising Star Sport Academy"): that Institution is the local root,
  shown as a locked header card (same treatment the Project node gets on
  the main canvas). A child Institution dropped here (e.g. "Greenwood
  International School") has no outgoing handle in this view — you cannot
  chain a further Institution directly under it here. A child **FA**
  dropped here, by contrast, gets its permanent handle immediately and its
  own children render inline in this same view.
- **A Level-2 sub-canvas** (opened from "Greenwood International School,"
  via its own "Open sub-canvas" button inside Level 1): breadcrumb reads
  "Hierarchy > Rising Star Sport Academy > Greenwood International
  School." Greenwood International School is now this view's local root;
  its children are added here and are invisible on Level 1 and the main
  canvas alike.
- Pattern recurses indefinitely — a Level-3, Level-4, etc. sub-canvas
  works identically, always scoped to exactly one local root, with any FA
  along the way staying transparent.
- **The "Connection Rule" helper footer text is generated per canvas, not
  static, and names all three droppable types.** Main canvas: "Drop FA,
  Institution, or Individual onto the Project to parent it." A sub-canvas:
  "Drop FA, Institution, or Individual onto **{local root's name}** to
  parent it" (e.g. "...onto Rising Star Sport Academy..." on Level 1).

### Command modal (opens from an Institution or Individual node)

Hierarchy Builder's canvas has **no Invite action** — only **Command**.
Apply and Invite are handled entirely outside Flow Builder, via **User
Management's own conventional table + button UI** (tracked on the
Requests & Invitations page, §7.7/§15 of `atom-context.md`); Hierarchy
Builder only places entities that are already part of that flow.
- For an **Individual**: select **User Type** (+ Sub-Type if applicable)
  and **Role** — two distinct axes shown as separate fields.
- For an **Institution**: select a **Functional Area** to grant, and/or
  whether it also receives a **Quota Grant** (configured later, in Quota
  Setup) — an Institution can hold an FA grant only, a quota grant only,
  both, or neither.
- **Target restriction (§7.7.5):** Command may only target an Individual
  or Institution **already registered/present on ATOM**. A genuinely new
  person/org is not addable from this canvas — it must first be onboarded
  to ATOM via User Management's Invite flow (which does support "New" via
  email), after which it can be Commanded into this Project's Hierarchy.
- The canvas must still represent **apply-path** joiners (Individuals/
  Institutions who joined via Apply rather than Command) alongside
  Command-placed ones — both are legitimate ways a node ends up on the
  canvas, just no in-canvas Invite affordance.

---

## 3. Tab 2: Registration & Quota Setup

**Purpose:** the second tab holds **five fixed nodes**, opened in a forced
sequence. Each node is its own dedicated page/canvas (not an inline panel).

### The five nodes, in order
```
Sports Setup → Registration Configuration → Quota Setup → Nomination → Registration Dashboard
```

### Node mechanics (applies to all five)
- Every node starts in status **Pending**.
- Clicking a node opens its dedicated page.
- Once configured, the Industry clicks **Publish**, flipping status to
  **Published**.
- **Publishing a node is a literal UI gate** — it unlocks the *next* node in
  the sequence. A Pending node blocks everything after it in the chain.
- Show each node's status as a badge on the tab's overview screen (a
  horizontal stepper or node-map: Pending nodes greyed/locked, Published
  nodes checked/green, the current unlockable node highlighted).

---

## 4.1 Sports Setup node

**Purpose:** enable which Sports/Disciplines/Events this Project uses. **Not
an authoring screen** — the Industry only *toggles* things on, against a
taxonomy that already exists in ATOM's backend. No free text anywhere on
this screen.

### Left rail
- List of **enabled Sports**, each showing an enabled-event count, e.g.:
  ```
  Athletics — 8/14 events enabled
  Swimming — 3/10 events enabled
  Boxing — 0 events enabled
  ```
- **"+ Enable Sport"** button → opens a picker over the full backend Sport
  master list (Athletics, Swimming, Boxing, …). Multi-select. No "create new
  Sport" option in v1.

### Main panel (a Sport selected in the rail)
- A **read-only** Discipline/Event tree for that Sport.
- Each **Event** row expands to show:
  - Its **Category variants** as chips (Men / Women / Mixed) — each with its
    own enable toggle.
  - A read-only **Event Type** badge (Individual / Team).
- A **"enable all in this Discipline"** bulk-action shortcut per Discipline
  group.
- Every label on this screen is backend-sourced — no editable text fields.

### Node status
- Pending until at least one Event×Category combination is enabled.
- Publishing unlocks Registration Configuration.

---

## 4.2 Registration Configuration node

**Purpose:** define what "types" of Individual can participate (User Types
and Sub-Types) and what form each fills out. **This is a free-text authoring
screen** — the direct opposite of Sports Setup.

### Left rail
- List of authored **User Types**, each showing:
  - a Sub-Type count (e.g. "2 sub-types"),
  - a form-status chip (e.g. "Coach — no sub-types · form: 6 fields").
- **"+ Add User Type"** → a modal with a single free-text Name field.

### Main panel — depends on what's selected in the rail

**If the selected User Type HAS Sub-Types:**
- Shows a **Sub-Types manager**: list of its Sub-Types + "+ Add Sub-Type"
  (free-text name).
- **No Form Builder appears at the User Type level** — forms only ever live
  at the leaf. (If a User Type has Sub-Types, only its Sub-Types get forms —
  the parent itself has none.)

**If the selected node is a leaf (a Sub-Type, or a User Type with zero
Sub-Types):**
- Shows the **Form Builder**:
  - A **fixed standard-field palette** (locked for v1): **Name, Date of
    Birth, Gender, Contact Number, ID/Aadhaar Number, Photo.** These can be
    dropped onto the form.
  - **"+ Custom Field"** — Industry-authored fields: label, type (`text` /
    `number` / `date` / `select` / `file`), required toggle.
  - Fields listed as a simple vertical form-builder list (drag to reorder is
    a reasonable mockup assumption, not a confirmed decision).
- Validation options on each field are **minimal in v1**: a "Required"
  toggle and the type constraint itself. No regex, no min/max, no
  uniqueness/dedup options shown.

### Node status
- Pending until every leaf (every Sub-Type, and every Sub-Type-less User
  Type) has a non-empty form.
- Publishing unlocks Quota Setup — the set of published User
  Types/Sub-Types becomes the row-source for Quota Setup's left rail.

---

## 4.3 Quota Setup node

**Purpose:** set per-event/sport quota ceilings and allocate slices of that
ceiling to specific Institutions.

### Left rail — Quota Track list
- Auto-populated from the **published** User Types/Sub-Types from
  Registration Configuration (not editable here — read-only list, Sub-Types
  indented one level under their parent).
- Each row has:
  - a **"has a QuotaTrack" toggle** (quota is opt-in per type),
  - when ON: a **granularity selector** (`per Event × Category` / `per
    Sport` / `per Project`),
  - a **completeness chip** (e.g. "Max set on 6/8 leaves", "ceiling: 90/100
    allocated").
- Toggling a parent User Type ON *while* its Sub-Types are also ON puts that
  type into **"both" mode** (see below) — the UI should visually distinguish
  three configurations a User Type can be in:
  1. **Parent-pool** — quota lives on the parent only.
  2. **Per-Sub-Type** — quota lives on each Sub-Type, parent has none.
  3. **Both** — parent is a roll-up ceiling over its Sub-Types' own caps.
  (Only one of these three per User Type — no mixing within one type.)

### Main panel — two sub-tabs, per selected track

**Sub-tab A: "Overall Quota"** (the project-wide ceiling)
- A grid: one row per **granularity-leaf** (e.g. one row per enabled
  Event×Category).
- Standard columns (Industry-editable): **Max, Min, Max Team, Reserve.**
- One read-only column: **Event Type** (Individual/Team), inherited from
  Sports Setup.
- **"+ Custom Field"** — Industry can add extra reference columns beyond the
  four standard ones (same builder pattern as Registration Configuration's
  Form Builder). These render as additional grid columns; treat as
  display/reference only, not enforced.
- If the selected track's User Type is in **"both" mode**, this grid instead
  shows a **Total / Allocated / Unallocated** summary row (Total = parent
  Max, Allocated = Σ of its Sub-Types' Max, Unallocated = remaining
  headroom) above the per-leaf detail.

**Sub-tab B: "Contingent Allocation"** (granting to Institutions)
- Per selected granularity-leaf, a header showing two tri-column summaries:
  ```
  Total: 40   Allocated: 32   Unallocated: 8
  Reserve — Total: 5   Allocated: 3   Unallocated: 2
  ```
- Below it, a list of Institutions (pulled from the Hierarchy tab) eligible
  to receive a grant for this leaf, each row:
  **Institution name · Q (quota) · R (reserve) · Active/Off toggle.**
- **"+ Grant to Institution"** to add a new row.
- Grants are validated live against the ceiling — cannot exceed it.

### Node status
- Pending until: at least one track is enabled, and every enabled track's
  Overall Quota is fully set (every leaf has a Max).
- **No grant has to exist to Publish** — the Industry can publish ceilings
  only and grant to Institutions later. (This means Nomination's rail can
  legitimately be empty right after this node Publishes — that's an
  accepted, valid state, not an error.)
- Publishing unlocks Nomination.

---

## 4.4 Nomination node

**Purpose:** a thin, Industry-side surface for manually filling quota slots
with named individuals, and seeing fill progress. (The full self-service
flow where an Institution's own admin nominates is a separate, downstream
Registration-module concern — out of Flow Builder.)

### Navigation model
This node is **drill-down, not a broad filterable list** (unlike the
Dashboard node). No global filter bar.

**Left rail:** Institutions holding a QuotaGrant ("contingents"), each with
an aggregate fill indicator:
```
Delhi Athletics Assoc. — 34/50 slots filled
Maharashtra Athletics  — 21/40 slots filled
```

**Selecting an Institution** opens its QuotaGrant leaves — one row per
(QuotaTrack × Event × Category) it was actually granted:
```
100m — Men       Q: 12   Confirmed: 9    Reserve: 1
4x100m Relay      Q: 4    Confirmed: 4    Reserve: 0
```

**Selecting a leaf** opens the nomination surface for that specific slot:
- **Search Existing User** (by name / ID) — select and confirm.
- **Manual Registration** — a form to register a new athlete directly.
- A running count against the cap: nomination is **blocked** once
  Confirmed = Q (no auto-waitlist; Reserve is a separate, Industry-set
  ceiling, not auto-filled by overflow).
- Manual nomination by the Industry lands the entry as status **Confirmed**
  immediately — no separate approval step.

### Node status
- Pending until at least one Entry is Confirmed.
- Publish is available as a completion marker but doesn't gate anything
  downstream (Nomination is the last node before the read-only Dashboard).

---

## 4.5 Registration Dashboard node — **[NOT YET DESIGNED]**

**Purpose (known, from earlier decisions — screen layout not yet designed):**
a cross-cutting, filterable read-only view of registration status — built
*inside* Flow Builder (not a separate Reports module), reading live data
from the other four nodes.

**What's confirmed:**
- Lives inside Flow Builder as this 5th node.
- **Is** filterable by Sport / Event / State (unlike Nomination, which is
  drill-down only) — this is the one node in the tab that needs a broad
  filter bar.
- Rows are expected to look like: State × Sport × Event × Gender, with
  Quota, Reserve, and Total-Entries progress (this pattern is carried from
  the original prototype's "Registration Status" screen, but the final
  layout hasn't been walked through/confirmed for v2).
- Reads Quota Setup's OverallQuota/QuotaGrant and Nomination's Entry data —
  it doesn't own any data itself.

**Do not invent canvas/left-rail detail for this node** — block it out as a
filterable table/dashboard placeholder only, pending its design pass.

---

## 5. Cross-cutting design conventions (use consistently across mockups)

- **Pending/Published badge:** every one of the five Tab-2 nodes carries
  this status; render consistently (grey/locked vs. green/checked).
- **Read-only vs. authored contrast:** Sports Setup is 100% read-only labels
  (backend-sourced, toggle-only) — no free text anywhere. Registration
  Configuration is the opposite — free-text names and a form builder. Keep
  this visual contrast sharp (e.g. read-only = plain text/badges;
  authorable = input fields, "+" buttons).
- **Total / Allocated / Unallocated tri-column:** reused in Quota Setup for
  both the Overall Quota roll-up and Contingent Allocation grants — the same
  three-number pattern ATOM already uses in its Budget Tracking feature.
  Keep the visual treatment identical across both places for consistency.
- **Standard-field-palette + "+ Custom Field" pattern:** appears twice
  (Registration Configuration's Form Builder, Quota Setup's Overall Quota
  grid) — reuse the same builder-affordance visual pattern in both places.
- **Left rail = navigation/selection, never free authoring** except in
  Registration Configuration (User Types) and Sports Setup's Sport picker —
  everywhere else (Quota Setup's track list, Nomination's Institution list),
  the left rail is populated from an upstream node, not typed into directly.
