# [2026-11-05] Research — Open-Event Lifecycle & Non-Sport User-Type Forms

**Type:** Research findings (input to a later design/review pass).
**Status:** Raw — research only. **No design decisions. Nothing committed
to `atom-context.md` or `backlog.md`.**

**Scope:** Two gaps in the Registration & Quota Setup tab of Flow Builder:

- **Gap 1 — managing Open events end-to-end** (lifecycle, not just quota
  math, which is already resolved in `atom-flow-builder-quota-setup.md` §9
  and `atom-context.md` §7.9.7).
- **Gap 2 — Joining Forms for non-sport user types** that have no home in
  the Sport-scoped Registration Setup tree (`atom-context.md` §7.9.2;
  `atom-flow-builder-sports-registration-setup.md` §34).

**How to read this:** for every item I mark whether research **extends /
changes** the already-locked §9 / §7.9.7 model or is **purely additive**
(a new surface that doesn't contradict anything decided). Design calls are
deferred to the next pass; this doc only says what the market evidence
implies.

---

## Gap 1 — How to manage Open events (full lifecycle)

### 1.0 What's already locked (so we don't relitigate it)

From `atom-flow-builder-quota-setup.md` §9 and `atom-context.md` §7.9.7:
Open events **do** cap registration. Two numbers — **Max Entries** (hard
cap on Self-Register, the one genuinely new field) and a **Selection
target** (reuses Level 1's Max/Min/Reserve shape, deliberately smaller).
The gap between them is intentional oversubscription. **Selection** reuses
Nomination's Main/Reserve drag-and-drop, run on the flat self-registered
pool by Industry or a permitted Institution; excess becomes a
Reserve/waitlist tier. No Level 2 (no Institution to distribute across).
Reserve is an **ordered waitlist, promoted manually in v1, no
auto-promotion** (source-of-truth §5).

§9.6 left three items open; Abhijeet's "how to manage Open events"
framing widens this to the whole node lifecycle. Both are below.

---

### 1.1 Named real-world patterns

**A. "Deadline OR capacity, whichever comes first" (dual cutoff).**
General-entry marathons close registration on *either* a fixed calendar
deadline *or* when bibs sell out — explicitly "whichever comes first"
(Madison Marathon; LA Marathon; general-entry races close when all bibs
are sold). Grandma's Marathon 2026 sold out in ~12 hours — pure capacity
cutoff with no deadline reached. So both mechanisms coexist in the market;
neither replaces the other.

**B. Random lottery / ballot (alternative to manual selection).**
- **NYC Marathon (NYRR):** non-guaranteed applicants enter a **random
  drawing**, drawn from **three separate pools** (NYC-metro / national /
  international), plus a member-only second-chance drawing. ~1% of ~240k
  applicants selected in a recent year.
- **Western States 100:** **weighted-ticket lottery** — each applicant
  gets `2^(n-1)` tickets where `n` = consecutive years applying (1, 2, 4,
  8 … capped at 512 after 10 years). 257 drawn, **75 placed on an ordered
  waitlist**.
- **London Marathon:** **ballot** (random), results by email months
  later; **no automatic rollover** for rejected applicants.

**C. The "between cap-hit and selection-run" state = an explicit
applicant/pending tier.** In every lottery model above, hitting the cap
does **not** confer a place — it moves the registrant into a visible
"applied / pending drawing" state, and they are explicitly told the
outcome later. Capacity-only races instead flip to a visible
**"SOLD OUT → join waitlist"** state. The common thread: the full state is
*surfaced*, never silent.

**D. Automatic waitlist promotion with a claim window.**
- **RunSignup:** monitors cancellations **daily**; when a spot frees, it
  emails the **next person in order** automatically and gives them a
  configurable **claim window (12h / 1d / 2d / 3d / 1wk / 2wk)**; if
  unclaimed, the offer **auto-advances to the next person**.
- **Western States:** ordered waitlist, offered as runners withdraw —
  in 2025 reached the **65th** person two days before the race.

This is the concrete, named mechanism ATOM's long-standing
**withdrawal-brittleness** flag (Item 4) has been missing: an
**ordered-offer + time-boxed claim + auto-advance** loop.

**E. Selection-outcome communication is a first-class step.**
London emails successful applicants and sends **rejected** applicants
*different* comms that route them to still-available alternatives (charity
places). NYC emails all. The outcome notification — to *both* selected and
not-selected — is treated as part of the product, not an afterthought.

**F. Reopen / extend / defer.**
- **Extend capacity:** Grandma's 2026 "added capacity" (raised the cap
  mid-cycle).
- **Defer:** London lets a *placed* entrant defer **once**, up to 48h
  before the event; deferral is **not** available to rejected applicants.
  (Deferral = carry to the next edition — a multi-edition concept, likely
  out of scope for a single ATOM Project.)
- **No auto-rollover** for unsuccessful ballot applicants (London) —
  rejection is terminal for that edition.

**Sources (Gap 1):**
- [The Drawing — NYRR (NYC Marathon)](https://www.nyrr.org/tcsnycmarathon/the-drawing)
- [NYC Marathon lottery: how the drawing works — PIX11](https://pix11.com/news/local-news/only-1-of-240k-nyc-marathon-applicants-chosen-for-race-nyrr/)
- [Entry Process — Western States Endurance Run](https://www.wser.org/entry-process/)
- [2026 Lottery Statistics — WSER](https://www.wser.org/2025/12/03/2026-lottery-statistics/)
- [Enabling a Waiting List — RunSignup](https://help.runsignup.com/support/solutions/articles/17000062844-enabling-a-waiting-list)
- [FAQs — Madison Marathon (deadline-or-capacity)](https://madisonmarathon.org/faqs/)
- [LA Marathon FAQs — McCourt Foundation](https://www.mccourtfoundation.org/event/los-angeles-marathon/faqs/)
- [Marathons selling out faster — Running with Rock (Grandma's capacity add)](https://runningwithrock.com/spring-2026-sell-out-marathons/)
- [Unable to take part — London Marathon Events](https://www.londonmarathonevents.co.uk/london-marathon/unable-take-part)
- [Defer your TCS London Marathon entry — Let's Do This](https://help.letsdothis.com/en/articles/10485729-defer-your-tcs-london-marathon-entry)

---

### 1.2 Implications — the three §9.6 carried-forward items

**Carried item 1 — can registration be closed *before* Max Entries is
hit (deadline vs. pure capacity cutoff)?**
*Research implication:* **Yes, support both; close on whichever fires
first.** The market standard is explicitly a **dual cutoff** (Pattern A):
a Registration Deadline *and* Max Entries, independent. This is
**purely additive** to §9 — Max Entries stays exactly as locked; a
`Registration Deadline` (optional) sits beside it, and Self-Register
closes at `min(deadline, cap-hit)`. It reuses the existing deadline/
scheduler substrate already noted elsewhere in canon (Eligibility cutoff
date §7.9.4; Command deadline §7.7.5; Invite "Expires on" §7.7.6), so
there's precedent for the field shape. Not having a deadline option forces
every Open event to be capacity-only, which the evidence shows is only one
of two mainstream shapes.

**Carried item 2 — manual Selection vs. lottery.**
*Research implication:* **Lottery is a genuinely common alternative, but
only the *random* variant is relevant to ATOM; weighted-ticket is not.**
Weighted-ticket lotteries (Western States) exist to reward *repeat annual
applicants across editions* — they presuppose a multi-year franchise and
have no meaning inside a single ATOM Project. A **random draw** (NYC /
London ballot) is the defensible option to offer as an alternative
Selection *mode*. If adopted it would be a **choice at the Open-Quota
level** — "Selection method: Manual / Random draw" — sitting on top of the
same Main/Reserve/target structure (the draw just auto-populates the zones
that manual drag would populate). This **extends** §9.4 (which currently
assumes manual only) but does not change the target math. **Recommend
flagging as an option for Abhijeet, not auto-adopting** — §9.6 already
deliberately parked it as "future," and there's no ATOM worked example
demanding it yet. NYC's three-pool structure (geographic sub-allocation
within one draw) is worth noting as the shape ATOM would reach for *if* it
ever wanted lottery sub-quotas (e.g. draw separately per Sub-Type) — but
that's well beyond current scope.

**Carried item 3 — confirm §9.5 Team-under-Open (individuals
self-register into a flat pool; Selection distributes them into a Team's
fixed role-slot template).**
*Research implication:* **The model is sound and matches how open trials
feed fixed squads, but research can't fully "confirm" it — it's an
internal-consistency question, not a market one.** The real-world analog
is open-trial team selection (open cricket/corporate tournaments cited in
§9.1): many individuals apply, selectors distribute the chosen into a
fixed-size squad with role composition. That validates the *direction*.
The stress point research surfaces is **role-tagging at the pool stage**:
§9.5 says the pool is "tagged by Sub-Type," and Selection fills each
team's role-slot template from it. For that to not dead-end, Self-Register
must capture the applicant's Sub-Type/role *at registration* (a Batsman
applicant can only fill Batsman slots). If the Open Joining Form doesn't
force a Sub-Type choice, Selection has an untagged pool and the role-slot
template can't be filled deterministically. **This is a concrete
confirmation question for the design pass, and it also interacts with Gap
2's "where does Sub-Type get chosen on an Open self-register form"** — the
two gaps touch here.

---

### 1.3 Implications — the broader lifecycle questions (beyond the three)

These are the sub-problems Abhijeet's wider framing implies; each maps to
a named pattern above.

**L1 — State between "Max Entries hit" and "Selection run."**
*Finding (significant):* §9 is silent on what the registrant sees once the
cap is hit. Research (Pattern C) says this must be an **explicit visible
state**, never a silent close. ATOM needs at least two surfaced states:
(a) **Self-Register closed / full** (cap or deadline reached), and (b) a
per-applicant **"Submitted — pending Selection"** status until the draw/
drag happens. *Purely additive* — it's a status-model gap, not a
contradiction. Note the asymmetry with Closed mode: Closed is exact-match
so there's no "pending" tier; Open structurally *requires* one.

**L2 — Is there a waitlist-visible state, or is everyone an applicant?**
*Finding:* In ATOM's model the oversubscription happens *before* Selection
(unlike a marathon where you're in or on a waitlist at purchase). So
pre-Selection, **everyone up to Max Entries is an equal applicant**
(Pattern C's "pending drawing"), and the **Reserve/waitlist tier only
comes into existence *after* Selection** (the people Selection pushes to
Reserve). That's a meaningful difference from the marathon waitlist (which
forms at sell-out). Worth stating explicitly so the design doesn't
accidentally import a sell-out-time waitlist that doesn't fit.

**L3 — Communicating Selection outcomes.**
*Finding (significant):* §9 has **no notification step at all**. Pattern E
shows outcome comms (to selected *and* not-selected) are first-class.
ATOM needs, at minimum, a "you were Selected / you are on Reserve / you
were not selected" notification when Selection Publishes. *Additive*, but
**phase-gated** — it depends on the Notifications capability
(`atom-context.md` §14 roadmap). If Notifications isn't in the current
phase this becomes "Feasible with prerequisite: Notifications," not now.

**L4 — Withdrawal → Reserve promotion UX (the brittleness flag).**
*Finding (significant):* This is where research pays off most. The
withdrawal-brittleness flag (Item 4, carried from Closed Nomination into
Open per §9.4) has never had a defined mechanism. Pattern D gives a named
one: **ordered-offer + time-boxed claim window + auto-advance.** Concrete
shape for ATOM: on a Main-zone withdrawal, the top Reserve person is
**offered** the slot with a claim window (RunSignup's configurable 12h–2wk
is the precedent); if unclaimed, it **auto-advances** to the next Reserve.
*This extends the locked model in a specific way:* the source-of-truth §5
rule currently says **Reserve is promoted *manually*, no auto-promotion**.
Adopting the offer/claim loop would **change that rule** — so it must be
raised as an explicit proposed change, not slipped in. A lighter-touch
alternative that respects the current rule: keep promotion manual but add
a **"withdraw → slot reopens → Reserve becomes drag-eligible again"**
affordance (re-opening the drag target), which is additive and doesn't
introduce auto-promotion. Both are viable; this is a decision for
Abhijeet. Either way, it **partially closes Item 4** for the Open case.

**L5 — Reopening / extending an Open event.**
*Finding:* Pattern F — raising Max Entries mid-cycle (Grandma's) and
extending a deadline are both real and simple to express in ATOM
(editable Max Entries / Registration Deadline *before* Selection
Publishes). The sharp edge is **editing after Selection has run/
Published** — that collides with the already-flagged
**"no edit-after-registration protection in v1"** risk (source-of-truth
§5; `atom-context.md` §7.9 open items). So: extend/reopen *pre-Selection*
is cheap and additive; *post-Selection* reopen is the same unsolved
teardown problem, not newly solvable here. **Deferral** (London) is a
multi-edition concept and almost certainly out of scope for a single
Project — flag and drop unless Abhijeet wants cross-edition carryover.

---

## Gap 2 — Joining Forms for non-sport user types

### 2.0 The gap, precisely

The Registration Setup tree is **Sport → User Type → Sub-Type → Joining
Form** (`atom-context.md` §7.9.2; `atom-flow-builder-sports-registration-
setup.md` §34.2). Every form leaf hangs off a **Sport**, because the form
must auto-capture that Sport's Master-Admin eligibility criteria (§34.3).
But ATOM already enumerates user types that belong to **no sport** —
`atom-flow-builder-sports-registration-setup.md` §15's own User Type
Library lists **Official, Support Staff, Volunteer** alongside Athlete/
Coach, and the project-onboarding axis in `atom-context.md` §7.6 / §7.7.1
(Athlete, Coach, Support Staff, plus Functional Areas) is **explicitly not
sport-bound**. Realistic non-sport roles: volunteers, officials/referees,
media, sponsors, pure admin/support staff, parents/guardians.

**There is currently no path to build a Joining Form for any of them**,
because the tree forces a Sport parent. Two concrete symptoms:

1. **Internal inconsistency already in canon:** §7.9.8 treats Coach and
   Official as "Sport-granularity-only entries" that still live *under a
   Sport* — yet an Official covering a whole multi-sport Games, or a
   tournament-wide Volunteer, has no single Sport to sit under. You'd have
   to duplicate them under every Sport, or arbitrarily pick one.
2. **Two user-type surfaces have drifted apart:** the project-level join
   flow (§7.6/§7.7, non-sport, Athlete/Coach/Support Staff) and the Flow
   Builder Registration Setup tree (§7.9.2, sport-scoped). Non-sport roles
   fall into the crack between them.

### 2.1 Named real-world patterns

**A. Role-scoped registration *sessions*, not nested under a sport/team
(SportsEngine).** SportsEngine registrations are **standalone entities**
with a **Registration Type** — *Player*, *Coach/Staff*, and *Self* (used
for "an adult league, coach, or volunteer registration"). Coach/volunteer
registration uses a **separate link** from player registration, and you
can build a **non-monetary registration** for any role. The sport/team
context is attached *after*, not a prerequisite to building the form.

**B. A dedicated parallel "Staff Registration" track (TeamSnap).**
TeamSnap launched **Staff Registrations** (Jan 2026): a **registration
flow built specifically for adults** (coaches, volunteers), **separate
from the standard team-member registration**, that auto-assigns a role on
submit. Officials are managed as a **distinct entity/role** (Assigners/
Officials tab) entirely outside the team-roster registration path.

**C. Role-based conditional routing inside one intake (Regpack).**
Regpack uses **conditional logic** so "a speaker [sees] a different
registration flow than a general attendee" — one intake surface,
**registrant-type axis** (speaker / sponsor / vendor / attendee) that is
**orthogonal to any program**, with questions/branches keyed to the type.

**D. Enterprise multi-product split (Active Network).** Different products
for different functions rather than one tree — relevant only as evidence
that at scale, non-participant intake is often a *separate surface
entirely*, not a branch of the athlete registration.

**Synthesis of the structural options the market shows:**
- **Parallel non-sport tree keyed on User Type directly** (SportsEngine
  Coach/Staff/Self; TeamSnap Staff Registrations) — a second branch:
  `User Type → Sub-Type → Joining Form`, **no Sport axis**. Cleanest
  semantically; matches the two dominant sports platforms.
- **A project-level "General / Organization" pseudo-Sport bucket** — add a
  synthetic entry to the existing Sports rail so non-sport user types hang
  under it. Minimal UI change (reuses §35's rail), but semantically muddy
  (it's not a sport, won't have MA eligibility criteria, and pollutes any
  logic that iterates "enabled Sports").
- **Role-level forms fully independent of Sport** (Regpack conditional) —
  most flexible, most build; likely more than ATOM needs now.

**Sources (Gap 2):**
- [Registration Builder Cheat Sheet — SportsEngine](https://help.sportsengine.com/en/articles/6325766-registration-builder-cheat-sheet)
- [How to Create a Registration — SportsEngine](https://motion-help.sportsengine.com/en/articles/8537664-how-to-create-a-registration)
- [Staff Registrations now available — TeamSnap ONE](https://teamsnapone.launchnotes.io/announcements/staff-registrations-now-available)
- [How to Organize Volunteers Using TeamSnap Registration](https://www.teamsnap.com/blog/for-business/how-to-organize-volunteers-using-teamsnap-registration)
- [Managing Tournament Officials — TeamSnap Playbook](https://helpme.teamsnap.com/article/1345-managing-tournament-officials)
- [Event Registration Software — Regpack (conditional role flows)](https://www.regpacks.com/solutions/event-registration-software)
- [Regpack vs ACTIVE Network](https://www.regpacks.com/compare/regpack-vs-active-network)

### 2.2 Implications

**Structure.** *Research implication:* the two leading sports platforms
(SportsEngine, TeamSnap) both solve this with a **separate, non-sport,
role-keyed registration track** — Pattern A/B, the first option above.
That maps onto ATOM far more cleanly than a "General" pseudo-sport,
because the whole reason the tree is Sport-scoped (§34) is **eligibility-
criteria capture** — and non-sport roles have **no Discipline eligibility
criteria** to capture. So forcing them under a Sport buys ATOM nothing and
costs it coherence. A parallel branch keyed on User Type directly
(`User Type → Sub-Type → Joining Form`, Industry palette only, no locked
MA section) is the design the evidence points at.

**Quota interaction (downstream, significant).** This is the part that
can't be settled by form-tree research alone. In Closed mode, Officials/
Coaches today get **Sport-granularity** quota (§7.9.5). A Volunteer/Media/
Sponsor with no sport can't get Sport-granularity quota — they'd need
**Project-granularity** quota (which already exists as a granularity
option, §7.9.5 "+Add Quota" → Project) **or be quota-exempt entirely**.
The design pass must decide which; the form tree and the quota tree have
to agree.

**Possible "it's already handled elsewhere" answer.** There's a real
chance the intended home for non-sport roles is **not** Flow Builder at
all but the **project-level join flow (§7.6/§7.7)** — where User Type/Role
is already non-sport. If so, the "gap" is really a **routing/clarity**
gap (which roles go through Flow Builder Registration Setup vs. the plain
project join), not a missing form builder. This should be settled first,
because it determines whether Gap 2 needs *any* new Flow Builder surface.

---

## Open questions for Abhijeet

**Gap 1 — Open events**
1. **Deadline + cap:** add an optional **Registration Deadline** alongside
   Max Entries (close on whichever first), or keep Open as capacity-only?
   (Research: dual cutoff is the market standard; additive.)
2. **Lottery:** do you want a **random-draw** Selection mode as an option
   alongside manual drag? (Weighted-ticket is out — multi-edition only.)
   Still v1-out per §9.6 unless you want it in.
3. **Reserve auto-promotion:** adopt the **offer + claim-window +
   auto-advance** loop (RunSignup pattern) — which **changes** the locked
   "Reserve promoted manually, no auto-promotion" rule — or keep manual
   and just add a "withdraw reopens the slot for manual re-drag"
   affordance (keeps the rule)?
4. **Selection-outcome notifications:** in scope now, or deferred until
   the Notifications capability lands (§14)? (Depends on phase.)
5. **Explicit applicant/pending state:** OK to add a surfaced
   "Self-Register closed/full" state and a per-applicant "pending
   Selection" status? (Research says silent close is wrong.)
6. **Reopen/extend:** support raising Max Entries / extending deadline
   **pre-Selection** (cheap). Anything **post-Selection** reopens the
   unsolved edit-after-registration teardown problem — leave out?
   **Deferral/cross-edition carryover** — out of scope, correct?
7. **Team-under-Open confirmation (§9.5):** must the Open self-register
   form **force a Sub-Type/role choice at registration** so Selection has
   a role-tagged pool to fill the team template from? (This also touches
   Gap 2.)

**Gap 2 — Non-sport user-type forms**
8. **In scope this phase at all?** Or deferred?
9. **Routing first:** do non-sport roles (volunteer, official, media,
   sponsor, admin, parent) go through **Flow Builder Registration Setup**,
   or through the existing **project-level join flow (§7.6/§7.7)** which is
   already non-sport? This decides whether any new surface is needed.
10. **If Flow Builder:** which structure — a **parallel non-sport tree
    keyed on User Type** (SportsEngine/TeamSnap pattern, recommended by the
    evidence), a **"General/Organization" pseudo-Sport bucket** (cheapest
    UI, muddiest semantics), or **fully role-independent forms** (Regpack,
    most build)?
11. **Quota for non-sport roles:** Project-granularity quota, or
    quota-exempt? (Sport-granularity doesn't apply with no sport.)
12. **Reconcile the §15 library vs. tree inconsistency:** Official /
    Support Staff / Volunteer are already in the User Type Library but have
    no non-sport leaf — is the intent that they stop being forced under a
    Sport?

---

## Notes

- Nothing here is a decision. `atom-context.md` and `backlog.md`
  **untouched**, per task instruction — this feeds a separate design/
  review pass.
- Strongest single finding: the **RunSignup/Western States
  offer+claim-window+auto-advance** pattern is the concrete named
  mechanism the long-open **withdrawal-brittleness (Item 4)** flag has
  always lacked — but adopting it **changes** the locked "manual-only
  Reserve promotion" rule, so it must go to Abhijeet as an explicit
  proposed change, not a quiet addition.
- Gap 1 and Gap 2 **intersect** at one point: the Open self-register form
  needs to capture Sub-Type/role for §9.5's Team Selection to work — a
  form-tree question (Gap 2 territory) with a quota-mechanics consequence
  (Gap 1 territory). Worth designing together.
