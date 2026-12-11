---
game_id: GAME-0961
slug: devil-dice
game_title: "Devil Dice"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1115
  system:
    - SYS-2408
  constraint:
    - CON-020
  information:
    - INF-001
  objective:
    - OBJ-007
  time:
    - TIM-002
---

# Game: Devil Dice — Tip two dice and walk the rest of the way

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
In Puzzle Stage 001, tip two dice so they show three on top. Move
between the occupied cells to reach the second die without spending
the last step. The three matching neighbours sink together.

## Analysis scope

- Version / ruleset: full North American PlayStation retail disc,
  1998, SLUS-00672, `PLAT-PLAYSTATION`. Puzzle Mode, Stage 001,
  single player, default view and directional controls.
- Entry: select Stage 001 with neither roll made. The display shows
  two steps and a hint for three dice with three pips. Orient a local
  2×2 patch so that Up moves north, toward the upper right of the
  default screen view. The rider starts on the one at the northeast.
  The northwest cell is empty. The southwest die shows three and
  the southeast die shows two. These are top faces, not object IDs.
- Primary decision loop: press Left to tip the occupied die into the
  northwest vacancy. Its top becomes three. Press Down onto the
  southwest die and Right onto the southeast die. These two inputs
  reposition the rider without rotating a die or spending a step.
  Press Up to tip the southeast die into the vacated northeast cell.
  Its top becomes three and the contiguous group of three starts to
  sink. The two tips consume the two steps.
- Exit: the group is accepted and CLEAR is displayed at zero steps.
  The recording shows the success overlay during the removal
  animation. Stop at the handoff to the stage selector.
- Included: on-die rider movement, next-cell rotation and orientation,
  free traversal between adjacent tops, charged-step allowance,
  readable top faces and hint, pip-dependent group threshold and clear.
- Excluded: ground-level pushes, nonstandard dice materials, Happy One,
  extensions of sinking chains, ranked records and stars, additional
  stages, competitive modes and live Trial spawning.
- Direct-play status: no independent PlayStation session. The recording
  visibly shows each of the two reductions in the counter, both free
  transitions and the clear. Its disc serial is not shown. North
  American release evidence and contemporary descriptions identify
  the scoped product. The English PAL booklet corroborates the rules
  and the contemporary solution gives the same Stage 001 route.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| DDI-001 | The full North American Devil Dice disc was a 1998 Shift title published by THQ with serial SLUS-00672. Release databases disagree on the day. | Confirmed | Corroborated | High | S1, S2, S3 |
| DDI-002 | When standing on a normal die, the rider can tip that die one cell in a cardinal direction into empty floor. A top-to-top crossing moves the rider rather than the dice. | Confirmed | Corroborated | High | P1 Rules, S4 at 0:15–0:18, S5 |
| DDI-003 | Stage 001 starts with STEP 2 and the three-threes hint. The recorded Left, Down, Right, Up route charges only the first and last presses. | Observation | Corroborated | High | S4 at 0:12–0:19, S5 |
| DDI-004 | For the ordinary three-face case, fewer than three joined threes do not clear. The third edge-connected three qualifies an L-shaped group and the group begins sinking. | Observation | Corroborated | High | P1 Match rules, S4 at 0:17–0:20, S6 |
| DDI-005 | Puzzle Mode requires clearing the field within the supplied step limit. Stage 001 credits a successful second tip and shows CLEAR with STEP 0. | Confirmed | Corroborated | High | P1 Puzzle Mode, S4 at 0:18–0:22, S5 |

## Basic data

- Release / origin: Shift development, THQ North American distribution.
- Platform: North American PlayStation boxed disc, SLUS-00672. Day-level
  records disagree, so release metadata retains the evidenced year.
- Mechanical family: `FAM-004`, matching and combination. Moving into
  position changes neither die. Tipping repositions a die and exposes
  a new face, which determines whether the connected group clears.
- Primary source:
  - **P1** [English PAL instruction booklet](https://db.hfsplay.fr/files/2021/01/21/devil_dice_english_WviqaVa.pdf),
    Rules of the Game for movement and matching, and the sections
    Puzzle Mode and Puzzle Screen for the scope and step display.
    This is a rule corroborator with a different regional serial.
- Secondary sources:
  - **S1** [PSX DataCenter NTSC-U disc listing](https://psxdatacenter.com/games/U/D/SLUS-00672.html),
    serial, publisher and North American controls.
  - **S2** [GameFAQs regional release data](https://gamefaqs.gamespot.com/ps/197108-devil-dice/data),
    independent region, product ID and publisher cross-check.
  - **S3** [The PlayStation Museum's boxed product record](https://playstationmuseum.com/index.php/product/slus-00672/),
    serial, release year and THQ attribution.
  - **S4** [BigSilentRob's Puzzle Mode recording](https://www.youtube.com/watch?v=Um5NdG5McKI&t=12s),
    stage prompt at 0:12, opening position at 0:15, free traversals
    near 0:17, final rotation near 0:18 and score settlement at 0:20.
  - **S5** [John Talbot's archived stage solutions](https://www.geocities.ws/timessquare/7893/dd/solution.htm),
    Stage 1 route and cost notation. [A contemporary FAQ](https://gamefaqs.gamespot.com/ps/197108-devil-dice/faqs/3827)
    identifies this solution page.
  - **S6** [GameSpot's review](https://www.gamespot.com/reviews/devil-dice-review/1900-2547287/),
    face-dependent thresholds and sinking.
- Claim IDs: DDI-001–DDI-005.

## Mechanical decomposition

### Action Genes

- `ACT-008`: step across adjacent occupied tops to reposition the
  rider. The cube at each landing cell stays in place.
- `ACT-1115`: from atop the currently ridden die, tip it across
  the shared edge into the chosen open neighbouring cell. The
  avatar stays with the die while the top orientation changes.
- Claim IDs: DDI-002, DDI-003.

### System Behaviour Genes

- `SYS-2408`: a connected group of ordinary equal top faces becomes
  removable when its count reaches the face's own pip count. Three
  threes in an L qualify. Two touching threes do not.
- Claim IDs: DDI-004.

### Constraint Genes

- `CON-020`: the staged attempt allows two charged transitions.
  The two shown tips debit them. Crossing neighbouring top faces
  costs no steps. The final charged action can still clear.
- Claim IDs: DDI-003, DDI-005.

### Information Genes

- `INF-001`: the visible board, face information, rider, hint and
  remaining-step counter make the live planning state inspectable.
  The orientation panel updates as the rider changes dice.
- Claim IDs: DDI-002, DDI-003.

### Objective Genes

- `OBJ-007`: remove the three stage dice. The goal is accepted
  when all three die removals are credited at the second tip.
- Claim IDs: DDI-004, DDI-005.

### Time Genes

- `TIM-002`: the settled position allows the player to decide the
  next direction without a countdown. Resolution animations
  triggered by a move do not consume a time allowance.
- Claim IDs: DDI-003, DDI-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| NW empty, NE top one with rider, SW three, SE two. Step 2 | Left | The ridden NE cube tips to NW and shows three. The rider moves with it. Step 1 and no clear | DDI-002–DDI-004 |
| Rider at NW top three | Down | Rider crosses to the SW three, leaving both dice stationary. Step 1 | DDI-002, DDI-003 |
| Rider at SW top three | Right | Rider crosses to the SE two. The vacant NE cell is now directly ahead of Up. Step 1 | DDI-002, DDI-003 |
| Rider at SE, NE vacant | Up | The SE cube tips to NE, exposing its three face. Step 0. NW, SW and NE form a single edge-connected group | DDI-002–DDI-005 |
| Group of three threes reaches threshold at Step 0 | Let the match settle | The dice start to sink and the clear is credited. The stage selector follows the Clear screen | DDI-004, DDI-005 |

## Strategic and experiential structure

Inspect where the faces will be after each tip. Rolling the first
die left creates a pair of threes but leaves that value below its
required group size. Walking across the pair repositions the rider
without spending the remaining budget. From the two, the last tip
restores occupancy at the first die's original position and connects
the group by shared edges.

## Replay and variation

Enter the authored Stage 001 position again through the selector.
The orientations are part of the authored setup. The same input
directions assume the documented default view. The image crops the
board to the four relevant cells, seen overhead before the final tip.

## Adjacent systems and history

Normal ground-level pushes and special materials use other movement
rules. The scoped route uses only normal dice and rides above the
board. Branches that extend an already sinking group or make a
one-face die disappear are adjacent rules and are outside this unit.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-1115 | Walk between tops or choose a one-cell tip |
| System Behaviour | SYS-2408 | Threshold a connected match by the shared top-face count |
| Constraint | CON-020 | Spend two steps on die moves, with free top traversal |
| Information | INF-001 | Inspect the board, face information, hint and allowance |
| Objective | OBJ-007 | Clear all three dice from the authored field |
| Time | TIM-002 | Plan each settled input at the player's pace |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `960` (`GAME-0001`–`GAME-0960`).
- Exact genome matches: none.
- Tied near matches: `GAME-0111` — Myst (`3 / 11 = 0.272727`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Myst (GAME-0111)](../m-r/myst.md) | ACT-008, INF-001, TIM-002 | In both scopes, move locally and inspect the current setup without a countdown. Myst changes controls to satisfy a mechanism under its fixture rules. Devil Dice rotates a ridden die into neighbouring space and spends the scarce steps on tips that make an equal-face group clear. | Near, `0.272727`. |

## Taxonomy impact

- Add `ACT-1115` and `SYS-2408` and reuse five existing genes. See
  [Taxonomy Change 697](../../../research/taxonomy-changes/TAXONOMY_CHANGE_697.md).

## Negative results

- `ACT-009` moves an addressed object through a pushing contact.
  Here the rider travels with its support and changes its orientation.
- `SYS-010` covers a qualifying-match removal that settles before
  further input. It does not distinguish face-sized cardinality, and
  Devil Dice can allow interaction with an already sinking group in
  other cases. This unit only asserts the onset of the removal.
- `CON-131` is an equality constraint on static connected regions.
  The dice count is a minimum to trigger an active removal.
- No combination is a proper subset of this signature.

## Delta summary

The rider spends steps to tip two supports, using free movement over
their tops between tips. Top-face values determine both eligible
neighbours and the minimum group size.

## New facts

- [Observation | Corroborated | High] In Stage 001, the route moves
  the rider four times but changes dice on just two inputs (DDI-003).
- [Observation | Corroborated | High] The second tip completes the
  L-shaped three-face group and the clear resolves at zero steps
  (DDI-004, DDI-005).

## New genes

- [Observation | Corroborated | High] Ride a die into a neighbouring
  vacancy and roll a different face onto its top.
- [Observation | Corroborated | High] Use the matching top-face value
  itself to set the minimum edge-connected removal count.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_697` records
  two local boundaries and five reuses.

## New questions

- In later stages, which sequences extend a sinking group before its
  animation settles, and how are those moves priced?
- How do the special material rules change reachable orientations?
