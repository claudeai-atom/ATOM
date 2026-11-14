# [2026-11-12] Flow Builder — Open Event: full node-by-node flow

**Type:** Consolidated reference (not a new decision) — synthesizes
`atom-flow-builder-sports-registration-setup.md` §33/§36/§37,
`atom-flow-builder-quota-setup.md` §9/§9.7, and
`atom-flow-builder-registration-nomination.md` §2.8/§6/§2.9 into one
walkthrough for how an **Open** Project runs through the four
Registration & Quota Setup nodes. **Status:** resynced 2026-11-13 against
`atom-flow-builder-quota-setup.md` §9.8 (Team-under-Open's revised My
Teams model). Nothing here is a new decision — if a source section above
changes, re-sync this doc, don't treat it as independently authoritative.

**Scope:** Mode of Registration (Open vs. Closed) is one **Project-wide**
switch (§36) — a Project is entirely Open or entirely Closed, never
mixed per Sport. It only governs **Option 1 (Sports-Based)** Disciplines.
Option 2 (non-sport roles) is a separate, always-available, quota-exempt
path untouched by this toggle (§37) — not covered below.

---

## Node 1 — Sports Setup

No change from Closed. Industry enables Disciplines from the
Master-Admin-assigned Sports Library. Open-ness isn't decided here.

## Node 2 — Registration Setup

1. Industry flips the Project to **Open** — one switch, top of the node,
   applies to the whole Project (§36).
2. Industry builds the `Sport → User Type/Sub-Type → Joining Form` tree —
   **identical in shape to Closed.** Same fields, same Master-Admin-
   locked eligibility section. Open doesn't change the form; it only
   changes who can submit it and how, downstream.

## Node 3 — Quota Setup

1. **Eligibility** stage — unchanged. Still the read-only echo of
   Master-Admin's Discipline criteria; still gates every registration
   method, including Self-Register (§10.4).
2. **Level 1 becomes Open Quota**, not a single ceiling. Per Discipline ×
   User Type/Sub-Type, Industry sets two numbers:
   - **Max Entries** — hard cap on Self-Register. Deliberately set
     *above* the Selection target — oversubscription is the point.
   - **Selection target** — Max/Min/Reserve, same field shapes Closed
     Level 1 already uses, by Discipline Type (Individual/Double).
   - **Team Disciplines are a different shape as of 2026-11-13** — see
     Step B below. No Sub-Type breakdown; three fields instead
     (`atom-flow-builder-quota-setup.md` §9.8.4).
3. **No Level 2.** There's no Institution to distribute across — Open is
   one flat pool per Discipline, straight from Self-Register.
4. **Publish** once Max Entries + Selection target are set. This Publish
   is Open's "quota math is ready" checkpoint — it stands in for
   Closed's Level 2 rollup, since Level 2 doesn't exist here.

## Node 4 — Registration & Nomination

**Step A — Industry opens the Sport for registration (timing control).**
Per-Sport "Open Registration" toggle, Industry-flipped, not automatic.
**Precondition for an Open Sport: that Sport's Open Quota (step 3.4
above) must have Published first** — the Open-shaped equivalent of
Closed's "Level 2 Published" precondition, since Open has no Level 2 to
point at (resolved 2026-11-12, reconciling §9 with §6).

**Step B — Registration = Self-Register.**
- Individual finds the Open Discipline's Joining Form directly — **no
  Institution involved on either side.**
- Hard-blocked against **Max Entries**.
- **Eligibility checked right here** — Open Disciplines are already
  Discipline-scoped at Self-Register, so there's no later Nomination-time
  check needed (contrast with Closed's Event-split Individual case, where
  the check waits for Nomination).
- An optional **Registration Deadline** can also close Self-Register —
  whichever of deadline or Max Entries fires first.
- **Team Disciplines, revised 2026-11-13 — captain-led only, via a
  persistent My Teams entity** (`atom-flow-builder-quota-setup.md` §9.8,
  supersedes the two-parallel-routes model below). A Team is built once
  under **My Teams** (name, roster via invite/accept), independent of any
  Project, then applied to a specific open event via **Apply as Team**.
  ATOM hard-blocks the application unless the team's roster **exactly
  matches** the Discipline's required Playing (MA-fixed) + Reserve
  (Industry-set) total — no partial-roster applications, no per-event
  subset selection. The team's creator ("Team Manager") isn't a Role or
  User Type — just whoever created it, who may also be on their own
  roster. Free-agent entry (Path B, below) is dropped for now, not ruled
  out permanently.
  <details><summary>Superseded model (pre-2026-11-13), kept for history</summary>

  Team Disciplines got two parallel entry routes into the same cap:
  - **Path A — captain-led.** A captain/manager registers a whole
    pre-formed team in one submission, roles already assigned.
  - **Path B — free agent.** Individuals self-register individually,
    **forced to pick a Sub-Type/role** at registration (so Selection has
    a role-tagged pool to build composite teams from).
  </details>

**Step C — Pool closes.**
Once Max Entries or the deadline is hit, the pool shows an explicit
**"Self-Register closed/full"** state; every registrant's status becomes
**"Submitted — pending Selection."** (No silent close.)

**Step D — pre-Selection edits still allowed.**
Before Selection runs, Industry can still raise Max Entries or extend the
deadline. Once Selection has run/Published, no further edits (inherits
Closed's unsolved edit-after-registration/withdrawal-brittleness risk).

**Step E — Selection (Open's equivalent of Nomination).**
- Run by Industry or a permitted Institution.
- **Method is Industry's choice: Manual** (same drag-and-drop, Main/
  Reserve zones, hard-block-at-ceiling as Closed Nomination) **or Random
  draw** (auto-populates the zones instead of dragging). Same target math
  either way.
- For Team Disciplines (2026-11-13 model): Selection picks, up to **Max
  Playing Team**, which of the applied (already roster-exact-matched)
  teams actually play — Main/Reserve now at **team** granularity, not
  individual. No role-slot distribution needed since there's no
  Sub-Type breakdown to fill (§9.8.4).

**Step F — Publish → outcome notifications.**
On Selection Publish, every applicant gets a **Selected / on Reserve /
not selected** notification — reuses ATOM's existing base Notifications
capability (§8.1), the same one invite-expiry reminders already use.

**Step G — withdrawal handling.**
If a Main-zone selectee withdraws later, that slot **reopens as a drag
target** for the next Reserve person — promotion stays **manual**, no
auto-advance (the auto-promotion/claim-window alternative was considered
and explicitly rejected to avoid changing the locked no-auto-promotion
rule).

## Dashboard (read-only, cross-cutting)

Same flat `individual × Discipline` table as Closed — now also carrying
Open entries with their pending/Selected/Reserve/not-selected status
alongside Closed's Main/Reserve.

---

## Source map (for re-sync)

| Flow step | Canonical section |
|---|---|
| Mode of Registration toggle, scope | `atom-flow-builder-sports-registration-setup.md` §33, §36 |
| Open Quota (Max Entries, Selection target, no Level 2) | `atom-flow-builder-quota-setup.md` §9.1–§9.6 |
| Deadline, lottery, pending states, reopen rules, notifications | `atom-flow-builder-quota-setup.md` §9.7 |
| Team-under-Open: My Teams, Apply as Team, roster exact-match, revised Quota Setup fields | `atom-flow-builder-quota-setup.md` §9.8 |
| Self-Register, Eligibility timing | `atom-flow-builder-registration-nomination.md` §2.8 |
| Per-Sport "Open Registration" toggle + its Open-mode precondition | `atom-flow-builder-registration-nomination.md` §6.2 |
| Registration Status Dashboard | `atom-context.md` §7.9.9 |

**Nothing here is committed to `atom-context.md`/`backlog.md`** — same
gating as the rest of this ideation thread.
