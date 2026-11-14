# [2026-11-12] Flow Builder — Registration & Quota Setup: 7 open gaps

**Type:** Gap list (input to a design pass). **Status:** Raw — documents
the gaps, cites what's already locked in canon against each, and lists
open questions. **No design decisions made here, nothing committed to
`atom-context.md`/`backlog.md`.** Per Abhijeet's request: "document all
these gaps... let's handle this one by one" — this doc is step one
(documenting); each gap below gets worked as its own follow-up session,
in order, same discipline as `2026-08-22-flow-builder-open-items-
followup.md` used.

**Current node structure** (for reference, `atom-context.md` §7.9):
`Sports Setup → Registration Setup → Quota Setup → Registration &
Nomination`, each Pending → Configured → Published. Registration & Quota
Setup as a whole is **still ideation-stage, not yet committed** to
`atom-context.md` beyond what's already there (confirmed in
`README.md`'s 2026-10-28 entry) — only Hierarchy Setup (§7.9.0) has been
formally committed so far.

---

## Gap 1 — Open events: what changes in the 5-node flow — DONE (2026-11-13)

**Resolved 2026-11-12.** All 7 questions queued in `2026-11-05-open-
events-and-non-sport-usertype-forms-research.md` are closed, confirmed
via AskUserQuestion: (1) optional Registration Deadline added alongside
Max Entries, closes on whichever first; (2) lottery added as a co-equal
Selection method alongside manual, Industry's choice per instance; (3)
explicit "closed/full" and per-applicant "pending Selection" states
added; (4) pre-Selection reopen/extend allowed, post-Selection and
cross-edition deferral stay out of scope; (5) Reserve promotion stays
**manual** (rejected the auto-promotion/claim-window pattern — it would
have changed the locked rule) but a withdrawal now reopens the slot as a
drag target; (6) Selection-outcome notifications designed now, reusing
the existing base Notifications capability (§8.1), not phase-gated as
feared; (7) **Team-under-Open gets both a captain-led whole-team path and
a free-agent individual path** (confirmed via fresh market research —
adult rec leagues and corporate tournaments commonly offer both), with
the original Sub-Type/role-capture-at-registration question correctly
scoped to only the free-agent path. Full detail, including a few items
flagged for a later pass (how the two Team-under-Open paths share the
same cap; exact notification copy), recorded in `atom-flow-builder-
quota-setup.md` §9.7.

**Update 2026-11-13 — Team-under-Open revised again, SUPERSEDES the
"both paths" resolution above.** Abhijeet brought a fully worked UX flow
(My Teams → Manage Roster → Apply as Team) that makes Team a
**persistent, ATOM-wide entity** built once and reused across
Projects/events, rather than something assembled inside a single
Project's registration. This drops the free-agent path (Path B) for now
— "We don't need this flow now. My flow will be the one" — resolving the
cap-sharing question by making it moot (only Path A exists) rather than
by picking a dual-counter shape. Also drops the Industry-authored
Sub-Type playing-breakdown field entirely for Team-under-Open: Quota
Setup now just needs **Max Teams that can apply**, **Max Playing Team**,
and **Max/Min Reserve per team**. Full detail in `atom-flow-builder-
quota-setup.md` §9.8 (new) — §9.5 and §9.7 item 7 are both annotated
superseded in place, not deleted.

**Gap 1 marked DONE as of 2026-11-13** — Abhijeet confirmed this closes
the gap. Two sub-items remain genuinely open but are explicitly
non-blocking, carried as flagged follow-ups rather than reasons to keep
Gap 1 open: exact Selection-outcome notification copy/timing (§9.7 item
6), and §9.8.5's new flagged items (roster-resizing UX across multiple
target events; withdrawal/disband brittleness on a pending Team
Application). Free-agent (Path B) entry stays dropped, not a gap against
the now-closed captain-only model — revisit only if Abhijeet reopens it.

**What's already locked, so the "what changes in the 5 nodes" framing
has a partial answer already:** Open vs. Closed is a **Mode of
Registration** choice made at **Registration Setup** (Project-wide, no
per-Discipline override — `atom-flow-builder-sports-registration-
setup.md` §33). It does **not** add a 6th node. The node-by-node effect,
as currently designed:
- **Sports Setup** — unaffected.
- **Registration Setup** — gains the Open/Closed toggle (§33) at the
  User Type/Sub-Type leaf; the Joining Form itself is unaffected.
- **Quota Setup** — gains a materially different shape for Open entries:
  Eligibility stage unchanged, but Level 1 becomes **Max Entries +
  Selection target** instead of a single ceiling, and **there is no Level
  2** for Open (no Institution to distribute across) — `atom-flow-
  builder-quota-setup.md` §9.
- **Registration & Nomination** — for Open, "Registration" is
  Self-Register direct to the flat pool (no Institution-mediated
  Manual/Invite), and "Nomination" is replaced by **Selection**, which
  reuses the same Main/Reserve drag-and-drop mechanic but runs once on
  the flat pool instead of per-contingent.

**What the 2026-11-05 research adds on top of this (not yet decided):**
the *lifecycle* gaps in that locked shape — no deadline field, no
surfaced pending/full state, no outcome notifications, no defined Reserve
promotion mechanism, no reopen/extend rule. These are genuine gaps in an
otherwise-locked shape, not a redesign of it.

---

## Gap 2 — Joining Forms for user types not mapped to a sport — RESOLVED (structure), one item parked

**Resolved 2026-11-12.** Opening Registration Setup now presents two
parallel branches, both available in the same node/Project: **Option 1
— Sports-Based Registration** (unchanged: Sport → User Type/Sub-Type →
Joining Form) and **Option 2 — Non-sport Registration** (new: User
Type/Sub-Type directly, no Sport axis, no MA-locked eligibility section).
This is exactly the research-recommended structural pattern (SportsEngine/
TeamSnap's parallel non-sport track), not the cheaper-but-muddier
"General pseudo-Sport bucket" alternative. **Confirmed via
AskUserQuestion: both branches coexist in the same Project** (not an
exclusive either/or fork) — closes research questions 8, 9 (implicitly —
Flow Builder gets the new surface, not a hand-off to the project-level
join flow), 10, and 12. Full detail recorded in
`atom-flow-builder-sports-registration-setup.md` §37.

**Quota treatment resolved 2026-11-12:** Option 2 is **quota-exempt for
v1** — no cap, no Quota Setup entry. **Flagged for a future phase, not
designed now:** an *optional* Max/Min headcount at **Project
granularity** per Option 2 User Type/Sub-Type (e.g., capping total
Volunteers event-wide). Lower build risk than it looks — Quota Setup's
entry shape already supports Project granularity (`Sport Discipline **or**
Sport **or** Project × User Type/Sub-Type`, §6 of `atom-flow-builder-
quota-setup.md`); what's missing is a non-Sport-first *entry point* into
that existing shape for Option 2 User Types, not a new quota shape. See
§37.4. Gap 2 is now fully closed end-to-end for v1 (Registration Setup,
Quota Setup treatment, and the Registration & Nomination toggle/no-
Nomination/Institution-flag resolution in §6 of `atom-flow-builder-
registration-nomination.md` are all settled); only the future Max/Min
option remains undesigned.

---

## Gap 3 — Reusing one Joining Form across multiple User Types/Sub-Types

**The gap, precisely:** Registration Setup's Form Builder drawer is
strictly **per-leaf** — one form per `Sport × User Type × Sub-Type`
(`atom-flow-builder-sports-registration-setup.md` §34/§35, §1439–1506).
There is currently **no copy, template, or "apply to multiple leaves"
affordance** — if five Sub-Types under a Sport need an identical field
set (common case: "Junior"/"Senior"/"Open" Sub-Types of the same User
Type often share every field except one age-bracket question), Industry
has to rebuild the same form from scratch five times, field by field.

**Why it matters:** this is pure authoring friction with real error risk
(one stray typo in a field label across five near-identical forms, no
single source of truth to fix it from). It also compounds with Gap 2 —
if a non-sport tree is added, the number of leaves needing a form likely
*increases*, not decreases.

**Not yet touched by any existing decision** — D18 (forms live at the
leaf only, no inheritance/stacking from parent User Type to Sub-Type) is
the closest prior ruling, but it was about *structural* inheritance (a
Sub-Type auto-getting its parent User Type's form), not about an
Industry-initiated *copy/reuse* action across sibling or cross-Sport
leaves. The two are compatible — this gap doesn't reopen D18, it asks for
a convenience action on top of the still-independent leaf-form model.

**Shapes worth putting in front of Abhijeet (not yet decided):**
- **"Duplicate form" action** on an existing leaf — picks one or more
  target leaves, clones the field set as a starting point, Industry edits
  per-target from there (a copy, not a link — diverges freely after).
  Lowest build, no new state to maintain, but each leaf's form is
  independent again after the copy (editing the "master" later doesn't
  propagate).
- **"Form Template" entity** — Industry builds a named template once,
  applies it to N leaves; leaves stay **linked** to the template unless
  explicitly detached, so editing the template updates every linked leaf.
  Higher build (needs its own CRUD + detach/override semantics + MA-
  locked-field interaction — does a template still carry the "Locked, set
  by Master Admin" section correctly if applied across leaves whose
  Sports have *different* MA criteria?), but solves the real "fix one
  typo, fix everywhere" problem a pure copy doesn't.
- **Multi-select apply during initial build** — instead of a post-hoc
  copy, let Industry select several leaves up front ("Apply this form to:
  ☑ Junior ☑ Senior ☑ Open") before building the fields once. Same
  template-linking question applies if it's meant to stay in sync, or
  collapses to the copy option if it's one-time.

**Open question for Abhijeet:** copy-once (simple, diverges) vs. live
template (stays in sync, more build, and raises the MA-locked-field
cross-Sport question above)?

---

## Gap 4 — Bulk quota-setting across multiple Sports/Disciplines × User Types

**The gap, precisely:** Quota Setup Level 1's entry creation is a
**guided "+Add Quota" flow** — pick User Type, pick granularity, pick
Discipline, **one entry at a time** (`atom-flow-builder-quota-setup.md`
§104, §273). For a Project with many Disciplines × many User Types (a
multi-sport Games-style Project could easily be 10 Sports × 3 User Types
= 30+ entries), Industry repeats this guided flow 30+ times with mostly
the same numbers, instead of setting them together.

**Why this one-at-a-time flow exists today:** the guided order (User
Type → granularity → Discipline) was deliberately chosen because "the
applicable User Type per event isn't knowable in advance" (§P.5/D22-D28
history) — i.e., it's a correctness-driven design, not an oversight. Any
bulk fix needs to preserve that correctness constraint, not just slap a
grid on top of it.

**Not yet touched by any existing decision** — no prior doc proposes a
bulk/matrix entry mode.

**Shapes worth putting in front of Abhijeet (not yet decided):**
- **Matrix/grid entry** — once the set of enabled Disciplines and defined
  User Types is known (both already exist by the time Quota Setup runs,
  since Sports Setup and Registration Setup precede it in the fixed node
  order), render a Discipline × User Type grid and let Industry fill
  Max/Min/Reserve cells directly, skipping the guided flow for cells that
  don't apply. This is the most direct fix for "many similar entries,"
  but needs a rule for cells where the User Type doesn't actually apply
  to that Discipline's Type (Individual/Double/Team field-shape
  differences, §8) — the grid can't offer the same field shape in every
  cell.
- **"Apply same value to multiple" bulk-edit** — keep the guided
  one-at-a-time *creation* flow, but add a bulk action afterward: select
  several existing entries, set one Max/Min/Reserve value across all of
  them in one action. Lower build, doesn't change the creation UX, but
  doesn't help the *first-fill* effort, only edits.
- **"Copy this entry's numbers to..."** — per entry, a lightweight copy
  action to other Disciplines/User Types, same shape as Gap 3's duplicate
  option. Consistent with how Gap 3 might be solved, but still N actions
  for N targets, just cheaper per action.

**Open question for Abhijeet:** is the pain point mainly *creation*
(need the grid) or mainly *re-editing after a bulk change* (bulk-edit
suffices)? That decides which shape to pursue first.

---

## Gap 5 — Team Manager alongside each Team

**The gap, precisely:** a new requirement — every registered Team should
optionally also have a Manager. There is **no existing concept of this
anywhere in current canon.** `atom-context.md` and every Flow Builder
ideation doc were grepped for "manager" with zero matches. The closest
existing entities are: Team's role-slot template (Playing + Reserve,
role-tagged, fixed at Quota Setup Level 1 — §2.7/§8) and the general User
Type/Sub-Type model (Athlete, Coach, Official, Support Staff, Volunteer
— `atom-flow-builder-sports-registration-setup.md` §15). **Manager is
not currently one of them, and nothing in the Team model has a slot for a
non-playing, non-Reserve, one-per-team optional role.**

**Why it's a real gap, not just a labeling fix:** the Team model (Quota
Setup §8) is built entirely around **counts that must sum exactly** to a
Master-Admin-fixed total (Max/Min Team, playing breakdown, role-tagged
Reserve). A Manager is structurally different on every axis that model
cares about: it's **optional** (not a hard-required slot), it's
**exactly one per team** (not a Min/Max range), and it almost certainly
should **not** count against the Discipline's fixed playing-member total
(a Manager doesn't take a Batsman slot). Squeezing it into the existing
role-breakdown shape would corrupt that total; it needs to be modeled
alongside the team, not inside the role breakdown.

**Where this likely touches the flow (not yet decided):**
- **Quota Setup Level 1 (Team)** — would need a new, separate "Manager"
  field on the Team template, explicitly outside the Max/Min/role-
  breakdown/Reserve sum (e.g. "Manager: optional, 0–1 per team," its own
  line, not folded into the playing or Reserve counts).
- **Registration Setup** — is Manager a new **User Type** (most
  consistent with how every other role is modeled, and it would need its
  own Joining Form) or an **attribute attached to a Team registration
  itself** (no separate person-record, just a name/contact field on the
  team)? This is the central open question — it decides almost
  everything else, including whether Manager is sport-bound (ties to
  Gap 2's non-sport-tree question if Manager should be sport-agnostic
  like Coach/Official) or Team-bound.
- **Registration (contingent-facing)** — if Manager is a User Type, does
  filling the Manager slot happen as part of the same "+Add Team" flow
  that fills role slots (§2.7), or is it a separate, independent
  registration action per team?
- **Quota/count math** — confirmed it should NOT consume a playing or
  Reserve slot; needs to be explicit so no one assumes it silently does.

**Open questions for Abhijeet:** (1) Manager as a User Type (own Joining
Form, own eligibility-free registration) vs. a lightweight team
attribute (no separate person record)? (2) Is Manager generic to all
Team-type Disciplines, or could an Industry opt out per Discipline?
(3) Confirm it sits outside the fixed playing-member total, not inside
it.

---

## Gap 6 — Same athlete playing multiple sports/disciplines — RESOLVED (core model); several details flagged

**Resolved 2026-11-12 — bigger than a confirmation.** Abhijeet's real
cases need both the same-User-Type case (already handled) **and**
genuinely different User Types for the same person in one Project —
which meant pulling forward an existing **v2-deferred backlog item**
(`context/backlog.md`, "Mixed User Types on one person in one Project,"
filed 2026-09-17, flagged "touches a core ATOM identity rule") for active
design now, not just confirming it stays deferred.

**Core model, confirmed via AskUserQuestion:** an Individual keeps
**exactly one Role** per Project (unchanged — Role is the permission
axis), but can now hold **multiple User Type grants** — each either
Sport-bound (tied to one Sport, e.g. Batsman→Cricket) or not Sport-bound
at all. This is exactly Gap 2's Option 1/Option 2 split, generalized from
one grant to a set of grants, not a new concept. A second/further User
Type is granted by extending the existing "Search Existing User"
dedup-search action, not a new invite mechanism. As a side effect, this
also closes the related sport-affinity gap (a Sport-bound grant now
structurally can't drift to the wrong sport). Several details flagged,
not designed (same-Sport multiple User Types, Joining Form redundancy on
a second grant, quota/Dashboard consequences) — full detail in
`atom-flow-builder-registration-nomination.md` §2.9.

**Deprioritized for implementation, 2026-11-12.** Model is settled, but
this is the one gap that reaches past Flow Builder into ATOM's core
Individual grant model (§7.6/§7.7) — Abhijeet explicitly flagged it needs
a lot of changes in current ATOM and asked to work the rest of the gaps
first, implementing this one last. Sequencing decision only, not a
reopening of §2.9's design.

<details><summary>Original gap framing (for context)</summary>

`atom-flow-builder-registration-nomination.md`
§2.6 ("Multi-sport participation reuses the same registration, doesn't
repeat it") originally answered this as follows, before being reopened
above:

- **Handled case:** an Individual keeps **exactly one User Type per
  Project** (existing ATOM architectural rule). If that User Type is
  genuinely sport-agnostic (e.g. "Athlete," "Coach," "Official"), the
  same person fills the Joining Form **once**, and is added to a second
  sport's pool via **"Search Existing User"** — an add-to-pool action,
  not a second form-fill or second account. So an Athlete who swims *and*
  runs track, same User Type both times, **is already supported.**
- **Not handled, explicitly out of scope for v1:** the same Individual
  holding **two different User Types** in one Project (e.g. "Batsman" for
  Cricket *and* "Player" for Football) — this would require relaxing the
  one-User-Type-per-Individual-per-Project rule, which §2.6 explicitly
  defers to v2 as a known limitation, not something this node can decide
  unilaterally.
- **A narrower, related accepted risk:** even within the "handled" case,
  ATOM has **no concept of sport-affinity on a User Type** — nothing
  technically stops an Industry from creating a "Batsman" quota entry
  under Football, or a Batsman-registered individual being pooled into a
  Football contingent while still carrying the "Batsman" label. Accepted
  as a v1 limitation (§2.6), not designed around.

**Superseded by the resolution above** — his cases include both same-
and different-User-Type multi-sport, so the v2-deferred boundary no
longer holds as written; see §2.9.

</details>

---

## Gap 7 — Should an unconfigured Registration & Quota Setup tab block ALL project registration? — RESOLVED

**Resolved 2026-11-12.** Not by moving non-participant forms outside Flow
Builder (Abhijeet's original framing — superseded by Gap 2's actual
resolution, where they live in Flow Builder's Option 2). Instead: Industry
gets an explicit, manually-flipped **"Open Registration" toggle**, **per
Sport** for Option 1 participants (available once that Sport's own Quota
Setup Level 2 genuinely Publishes — Min-enforcement/no-override unchanged,
only the *next* step changes from an automatic whole-node rollup to a
per-sport Industry-gated one) **plus a separate toggle for Option 2**
non-sport roles, independent of any Sport's quota state. Also confirmed:
Option 2 has **no Nomination step** (form submission = done, no
Discipline to nominate into), and Institution-mediation for Option 2 is a
**per-User-Type flag**, not one global rule (some roles go through an
Institution, some register direct — depends on the role). Full detail,
including two items flagged not-yet-designed (whether the toggle opens
Registration+Nomination together or separately; the exact direct-
registration mechanism for Option 2), recorded in
`atom-flow-builder-registration-nomination.md` §6. Supersedes the "waits
for every sport" half of `atom-flow-builder-quota-setup.md` §3.5/§6 —
annotated in place there, not deleted.

<details><summary>Original gap framing (for context)</summary>

**Framed by Abhijeet as a personal doubt, to be settled, not a
pre-decided design.** Current behavior: project registration is blocked
until the Registration & Quota Setup tab's nodes are Published
(`atom-context.md` §7.9's Pending→Configured→Published gating, each
node's Published output feeding the next). Abhijeet's challenge: Flow
Builder's quota machinery exists for **participants in the games**
(Athletes, and sport-bound roles like Coach/Official) — not for the
broader population of people who join a Project without ever touching a
Sport/Discipline (general staff, admins, and per Gap 2's framing, roles
like pure Volunteers/Media/Sponsors with no sport affinity). Today,
*all* of them are blocked by the same Quota Setup publish gate, even
though only the sport-participant subset actually needs quota math.

**Why this is a real architectural question, not a settled one:** ATOM
already has a **separate, non-Flow-Builder project-level join flow**
(`atom-context.md` §7.6/§7.7) that is explicitly non-sport-scoped — the
same surface Gap 2 identifies as the plausible existing home for non-
sport roles. If that's correct, then the people Abhijeet is worried about
(non-participant staff) may **already** have an unblocked path to join a
Project through §7.6/§7.7, and the real issue is just that it's unclear/
undocumented that this path is independent of Flow Builder's gate — a
**clarity gap**, not a missing unblock mechanism. Alternatively, if
today's implementation genuinely funnels *everyone*, participant or not,
through the Flow-Builder-gated path, that's a **real blocking bug**
against the intended design, not just unclear docs.

**This gap is the direct inverse question of Gap 2's question 9** ("do
non-sport roles go through Flow Builder Registration Setup or the
existing project-level join flow") — the two should be resolved together,
since the answer to one determines the answer to the other. If non-sport
roles get their own path (either the existing §7.6/§7.7 flow, or Gap 2's
proposed parallel non-sport tree), this gap's "should we block everyone"
concern mostly dissolves for whichever roles have that separate path; it
only stays live for whatever, if anything, is left with no path at all.

**Open questions for Abhijeet:**
1. Confirm the premise first: does today's project-registration block
   actually gate *all* joiners (including non-participant staff), or only
   people entering through a Sport/Discipline-linked flow? (This needs a
   check against current behavior/implementation, not just the docs, since
   §7.9's gating language doesn't itself carve out an exception.)
2. If it does block everyone: should non-participant roles join via the
   existing §7.6/§7.7 project-level flow instead, bypassing Flow Builder's
   gate entirely — and if so, who manages *their* Joining Forms, since
   Abhijeet's own framing says "not from Flow Builder"? (Mirrors Gap 2
   question 9/10 almost exactly — likely one decision answers both.)
3. Is there any role that's genuinely ambiguous — sport-adjacent but not
   itself a participant (e.g. a team's physio, or Gap 5's Team Manager) —
   that needs an explicit call on which side of the gate it sits?
   (Residual, not yet revisited post-resolution — the per-User-Type
   Institution-mediation flag from §6.4 may be the right place to park
   this rather than a new question.)

</details>

---

## Summary — suggested working order

1. ~~**Gap 2**~~ — **RESOLVED** (structure): Registration Setup splits
   into Option 1 (Sports-Based) / Option 2 (Non-sport), both coexisting
   in one Project. One item parked: Quota Setup treatment of Option 2
   User Types (§37.4). See `atom-flow-builder-sports-registration-
   setup.md` §37.
2. ~~**Gap 7**~~ — **RESOLVED**: per-Sport + separate Option-2 "Open
   Registration" toggle, Industry-controlled, superseding the old
   whole-node rollup gate. See `atom-flow-builder-registration-
   nomination.md` §6.
3. ~~**Gap 1**~~ — **DONE**: all 7 lifecycle items closed (deadline,
   lottery, pending states, reopen rules, manual Reserve + reopen
   affordance, outcome notifications), **plus** the 2026-11-13
   Team-under-Open redesign (persistent My Teams entity, captain-only
   entry, 3-field Quota Setup shape) that superseded the original dual
   Team-under-Open paths. See `atom-flow-builder-quota-setup.md` §9.7
   (lifecycle) and §9.8 (Team-under-Open, current).
4. **Gap 5** — net-new modeling (Team Manager); may want to reuse
   whatever quota-treatment Gap 2's parked item (§37.4) eventually lands
   on for its own "doesn't count toward a fixed total" shape.
5. **Gap 3 + Gap 4** — both are authoring-convenience features on
   existing, already-locked structures (Form Builder, Quota Setup Level
   1); lowest architectural risk, can slot in whenever, no dependency on
   the others.
6. ~~**Gap 6**~~ — **RESOLVED** (core model): one Role, multiple User
   Type grants (each optionally Sport-bound), pulled forward from a
   v2-deferred backlog item. See `atom-flow-builder-registration-
   nomination.md` §2.9. **Deliberately moved last** — the only gap that
   reaches past Flow Builder into ATOM's core Individual grant model;
   Abhijeet asked to clear the rest first and implement this one once
   the broader ATOM changes it needs are taken on.
