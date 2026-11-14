# Flow Builder — Hierarchy Builder design review (Base44/prototype mockups)

**Problem it solves:** Abhijeet shared three design sheets of the built
Hierarchy Builder tab (`hierarchy-builder-1.png`, `hierarchy-builder-2.png`,
`hierarchy-builder-3.png`, root of `C:\ATOM claude`) covering Project/FA/
Institution node settings, the Institution/Individual invite flow, and a
side-by-side "Flow Builder Tree" (main canvas) vs. "Sub Canvas" comparison.
Asked for a gap/validation review against everything resolved earlier in
this session (Command-only join method, single-graph sub-canvas, no
Hierarchy/Quota crossover) and the older locked decisions (D9/D10 — 1-level
sub-canvas cap, FA-only parenting).

**Method:** screenshots were too dense to read at normal resolution (each
sheet is a grid of 10-30+ individual screen mockups); tiled each sheet with
Pillow into per-frame crops and read those at native resolution instead of
relying on the single downscaled composite.

**Findings, most severe first:**

### 1. [Critical] Mockup is built entirely on Invite, not Command — contradicts this session's confirmed decision
Every modal is titled "Invite Institution" / "Invite Individual," has a
"Send Invite" button, an "Existing / New" radio toggle, and a success toast
reading "Invitation Sent Successfully." The "Institution/Individual Card
Status" reference frames show an explicit **"Invited"** badge (purple pill)
as a persisted node state.

This is not a new open question — it directly contradicts the Command-only
decision already confirmed earlier in this same session (recorded in the
2026-10-23 README entry above this one, and in `flow-builder.md`/
`atom-flow-builder-source-of-truth.md` §2). The mockup simply predates that
decision and needs to catch up:
- Rename "Invite X" → "Command X" (or equivalent), drop "Invitation Sent
  Successfully" copy.
- **Remove "New Institution"/"New User" entirely.** Command can only
  target an entity already registered on ATOM (§7.7.5 of
  `atom-context.md`) — no inviting a brand-new email from this canvas.
  That path redirects to User Management instead.
- Drop the "Invited" status badge — a Commanded node is **Active** or
  **Active — Details Pending** from the moment of Command, never a
  pending/invited state.

**Status:** **CONFIRMED 2026-10-27.** Abhijeet: the shared screenshots are
an older UI; all "Invite" surfaces in Hierarchy Builder change to
"Command" wholesale. Fix proceeds exactly as described — rename "Invite
Institution/Individual" → "Command Institution/Individual" (modal title,
button, success copy), remove the "New Institution"/"New User" option
entirely (Command can't target unregistered entities, §7.7.5 — that case
redirects to User Management's own Invite flow), drop the "Invited" status
badge (already superseded by the Active/Details-Pending model from
findings #5/#6).

### 2. [Critical] Main canvas and Sub Canvas render the same data — Sub Canvas is redundant as built
The "Flow Builder Tree" frames build up to a single main canvas showing
**4 generations inline** (FA → Institution "Rising Star Sport Academy" →
Institution "Greenwood International School" → Individual "Jane Doe"), all
connected with lines directly on the main tree — while "Open Sub Canvas" is
still present on those same Institution nodes and opens a scoped view of
the identical parent-child data. Two editing surfaces for one graph — the
exact duplication risk flagged earlier in this session before the mockups
were reviewed.

**Two directions, needs Abhijeet's pick:**
- (A) Collapse the main canvas to **FA + direct children only** (no
  grandchildren rendered inline) — restores a real job for Sub Canvas
  (decluttering), consistent with the original D10 intent.
- (B) Drop Sub Canvas entirely; main canvas becomes the single
  infinite-depth tree editor.

**Status:** **RESOLVED 2026-10-26 — direction (A) confirmed.** Main
canvas collapses to FA + direct children only; Sub Canvas is the only way
to go deeper. See `flow-builder.md` "Main canvas scope."

### 3. [High] 1-level sub-canvas cap (D10) isn't enforced inside Sub Canvas itself
Inside "Rising Star Sport Academy"'s own sub-canvas, its child "Greenwood
International School" has its own "Sub Canvas →" link, and *that*
institution's child ("Elena Rostova") renders inline in the same view —
nesting two levels deep inside what's supposed to be a capped, 1-level
sub-canvas per D10 (`2026-07-20-flow-builder-ideation-v2.md`).

**Status:** **RESOLVED 2026-10-26 — revises D10, doesn't just fix the
mockup.** Abhijeet's call: sub-canvas nesting is **uncapped**, not capped
at 1 level — an Institution inside a sub-canvas may open a further
sub-canvas of its own children, recursively, with no fixed depth limit.
The constraint that survives: **an Institution's own hierarchy is only
ever visible inside its own sub-canvas — never on the canvas it was
opened from, or any ancestor canvas.** Agent's added refinements (asked
for and accepted): (1) full clickable breadcrumb trail using real node
names (e.g. "Hierarchy > Rising Star Sport Academy > Greenwood
International School"), not just a single "Back to Root Node" jump, so
deep lineages don't lose context on the way back up; (2) the same
root-only-connection-handle mechanism (#4) recurses at every depth — the
local root of whichever canvas you're on is the only node with an
outgoing handle, which is what actually enforces level-isolation rather
than just documenting it; (3) per-canvas dynamic "Connection Rule" help
text naming the actual local root instead of a static FA-only string. See
`flow-builder.md` "Sub-canvas nesting is uncapped..." and "Connection
handles, per canvas level"; D10 in
`2026-07-20-flow-builder-ideation-v2.md` marked superseded.

### 4. [High] On-canvas help text contradicts the canvas's own rendered behavior
Every frame's persistent "Connection Rule" footer reads: *"Drop FA on
project to connect. Drop Institution or Individual onto FA to parent."*
— implying Institution/Individual can only ever attach to an FA. But the
canvas itself freely chains Institution → Institution → Individual several
levels deep. Likely root cause: every node (not just FA) appears to have
live connection handles on both sides. Fixing handle exposure — only the
current canvas's root node type gets an output handle, as discussed
earlier this session — would resolve #3 and #4 together.

**Status:** **RESOLVED 2026-10-26**, elaborated with worked examples in
`flow-builder.md` "Connection handles, per canvas level": main canvas
(FA-only handle, Institution/Individual drop-near-sibling does nothing),
Level-1 sub-canvas (that Institution becomes the local root with the only
handle, same as the Project node's locked-header treatment on the main
canvas), Level-2 sub-canvas opened from a Level-1 child (new local root,
breadcrumb shows both ancestor names), and the per-level dynamic help-text
rule ("Drop Institution or Individual onto **{local root's name}**")
replacing the static FA-only string that caused the original contradiction.

### 5. [Medium] Status communicated inconsistently — labeled badge in one variant, bare color dot in others
Across the four "Card Status" reference frames, only one shows "Invited" as
a text pill; the rest show plain green/red/orange dots with no label
anywhere in the file. Whatever the final state set ends up being (Active /
Active — Details Pending, per #1's resolution), every state needs a
consistent badge + label — color-only status is also an accessibility gap.

**Status:** **RESOLVED 2026-10-26.** Abhijeet: generic status labels
aren't needed — Command adds the Individual/Institution to the Project
directly, with no intermediate state to label. Combined with finding #6
(below), the net design is: **no badge at all when Active**; the only
status ever shown is a single labeled "Details Pending" badge. Drops the
"Invited" badge and the unlabeled color-dot system entirely rather than
fixing their labeling. See `flow-builder.md`/
`atom-flow-builder-source-of-truth.md` §2 "Status."

### 6. [Medium] "Active — Details Pending" isn't represented anywhere
Per §7.7.5's Command model, a commanded member can be locked into "Active —
Details Pending" until their Dynamic Form is completed. None of the sampled
status variants show this second state, despite it being the one that
actually restricts what the member can do.

**Status:** **RESOLVED 2026-10-26** — confirmed as the one status that
does need showing ("This is something which we need to show in the
status"). Combined with #5: a labeled **"Details Pending"** badge, shown
only while the Dynamic Form obligation is outstanding, is now the single
status signal on Institution/Individual nodes.

### 7. [Low / question] Institution sub-type tags ("Academy," "College,"
"Club," "School") not covered in any prior ideation doc
Shown under every Institution node. Not a blocker — just unclear whether
this is free text entered at Command time or a fixed list, and not yet
specified anywhere.

**Status:** **RESOLVED 2026-10-26.** Fixed list, owned by the Institution
itself — set when the Institution creates its own profile, not authored
or chosen in Flow Builder. Flow Builder only displays it read-only on the
node (matches the pattern already used for Sports Library's Master-Admin-
owned, Flow-Builder-reads-only attributes). Where the Institution-profile
surface itself lives (and who owns that enum) is outside Hierarchy
Builder's scope — not yet documented anywhere, worth a pointer once that
module exists.

**Related context sections:** §7.7.5 (Command) of `atom-context.md`; D9/D10
of `2026-07-20-flow-builder-ideation-v2.md`; the 2026-10-23 Hierarchy
Builder join-method entry above (Command-only decision, #1's target state);
`flow-builder.md`, `atom-flow-builder-source-of-truth.md` §2 (spec docs
these findings will update once resolved).

**Notes:** Nothing committed to `atom-context.md`/`backlog.md` — these are
design-review findings against mockups, not canonical decisions. #1, #3,
#4 are fixes against already-locked rules (no new decision needed from
Abhijeet, just confirmation the fix direction is right); #2, #5, #6, #7 are
genuinely open and need his input before `flow-builder.md` is updated
further.
