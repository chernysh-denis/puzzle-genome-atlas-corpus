---
game_id: GAME-0778
slug: lumines-arise
game_title: "Lumines Arise"
analysis_status: reviewed
reviewed: 2026-11-30
combination_ids: []
gene_ids:
  action:
    - ACT-005
    - ACT-966
  system:
    - SYS-006
    - SYS-009
    - SYS-1157
    - SYS-2107
    - SYS-2108
  constraint:
    - CON-001
    - CON-007
    - CON-716
  information:
    - INF-005
    - INF-678
  objective:
    - OBJ-002
  time:
    - TIM-003
---

# Lumines Arise

## Analysis scope

- Version / ruleset: commercial PS5 Standard Edition, released
  11 November 2025. English, non-VR, local solo Journey on the
  Standard tab. The first area, Dissonance, is the reference.
- Structured analysis target: `PLAT-PLAYSTATION-5`. See the
  [platform metadata](../../platforms/games.json).
- Entry: ordinary live placement of falling two-colour blocks with
  a percentage meter above the music-timed line.
- Primary decision loop: place blocks to make same-type squares.
  Let the line clear them, watch the charge increase, then trigger
  Burst and build onto the marked same-type group.
- Positive exit: complete the final Burst sweep, credit the marked
  region, let displaced opposite-type cells return, and resume ordinary play.
- Lower-charge branch: ordinary clears continue before activation.
  The official guide bounds activation above 50%. The captures
  establish neither the equality case nor the exact charge-to-sweep table.
- Included: ordinary descent, legal placement, successors and previews,
  closed field occupancy, ordinary 2 × 2 eligibility, sweep timing,
  charge-gated Burst, retained cluster, temporary displacement and return,
  count display and scoring.
- Excluded: automatic or other modes' Burst variants, Chain Blocks,
  combo multiplier rules, later Journey stages and long-term grades,
  session failure, Survival, demos, VR, multiplayer and DLC extras.
- Direct-play status: no local console execution or controller trial.
  Official descriptions and two independent full Journey captures
  underpin the comparison. Silent background frames were inspected.
  The captures do not identify the installed patch or exact difficulty.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| LUA-001 | Enhance released the PS5 game on 11 November 2025. PS VR2 is optional, and solo Journey offers Standard. | Confirmed | Direct | High | P1, P2, P4 |
| LUA-002 | Shift or rotate a descending 2 × 2 block to build a same-type square in a bounded cell field. The visible successors advance as the next controllable block enters. | Observation | Corroborated | High | P2, P3; W1 2:16–2:24; W2 4:23–4:26 |
| LUA-003 | An ordinary eligible square remains until the music-timed line crosses it. Cleared footprints generate score and progress. | Observation | Corroborated | High | P2, P3; W1 2:16–2:24, 3:19–3:31 |
| LUA-004 | The player can use a trigger to enter Burst once charge is sufficient. The percentage display changes into the remaining sweep count. | Observation | Corroborated | High | P2, P3; W1 3:31–3:34; W2 4:23–4:29 |
| LUA-005 | The selected type remains through the active sweeps. The marked group grows when matching cells join it and is credited at the final settlement. | Observation | Corroborated | High | P2, P3; W1 3:34–3:49; W2 4:29–4:41 |
| LUA-006 | Opposite-type cells displaced by growth temporarily leave the board and descend back after settlement. The scoped captures show their return, without establishing the full reserve ordering rule. | Observation | Corroborated | High | P2, P3; W1 3:43–3:49; W2 4:32–4:44 |
| LUA-007 | The remaining-sweep counter and region tally report different live quantities. A separate credited tally appears at settlement. | Observation | Corroborated | High | P2, P3; W1 3:34, 3:40, 3:46, 3:49; W2 4:29–4:41 |

## Basic data

- Developer: Enhance and Monstars. Publisher: Enhance.
- Target: PS5 Standard Edition, non-VR, Standard Journey opening.
- Mechanical families: FAM-004 for constructing recognized same-type groups;
  FAM-010 for placing them while the scan line keeps moving.
- Sources checked 2026-11-30.

### Sources and limits

- P1. [PlayStation Store product record](https://store.playstation.com/en-us/concept/10011885).
  Establishes commercial Standard Edition, release, PS5 and optional VR.
- P2. [Enhance's official rules and modes](https://lumines.game/about-the-game/).
  Distinguishes baseline and Burst, specifies the triggers and
  charge range, and documents retained matches, the marked cluster and return.
- P3. [Official Community Guide](https://lumines.game/community/).
  Its basic and Burst sections describe block rotation, Timeline
  resolution, scoring by square footprints and decisions during Burst.
- P4. [Enhance's PlayStation launch explanation](https://blog.playstation.com/2025/11/10/how-lumines-arise-evolves-the-puzzle-genre-out-nov-11/).
  Establishes the intended image of timed placement, sound-linked sweeps
  and the new mechanic in the PS5 release.
- P5. [Publisher-maintained Steam product credits](https://store.steampowered.com/app/2370000/Lumines_Arise/).
  Confirms Enhance, Monstars Inc. and publishing credit only.
- W1. [Ben-Gun full Journey capture](https://www.youtube.com/watch?v=aBYaN__r5OM).
  The creator identifies PS5 Pro. At 2:16 and 2:24, play is ordinary
  with the meter reading 48% and 51%. At 3:31 it reads 87%.
  At 3:34 the upper indicator shows three passes and the violet
  group on the right reads 2. The local value reads 9 at 3:40 and
  16 at 3:43. It is still 16 at 3:46 while the passes read zero
  and the final line is crossing. At 3:49 the separate Burst result
  reads 18, the right-hand region has been removed and gold cells
  are returning. The preceding 87% frame does not prove the
  precise level on the controller input frame.
- W2. [Gamer's Little Playground full Journey capture](https://www.youtube.com/watch?v=bihrRC-b038).
  The uploader identifies a copy received from the publisher.
  Its platform and exact shipped patch are unverified. In its
  ordinary opening the charge reads 48% at 4:23 and 56% at 4:26.
  At 4:29 the indicator shows two remaining passes, and a right
  cluster is marked. Its tally reaches 12 at 4:32 and 20 at 4:38.
  At 4:41 the credited Burst reads 29 and displaced cells return.
  Ordinary play is visible at 4:44. This supports the transition
  rather than controller timing or a repeatable charge mapping.

## Mechanical decomposition

### Action Genes

- `ACT-005`: move a falling block sideways or rotate its
  orientation during descent to attach matching cells. LUA-002.
- `ACT-966`: press a controller trigger at sufficient stored
  charge to enter a finite regime with delayed selected-type
  settling. LUA-004.

### System Behaviour Genes

- `SYS-006`: the current block descends on a live clock. LUA-002.
- `SYS-009`: after the current block fixes, the next one enters
  as the controllable block. An ongoing Burst can span several
  such placements. LUA-002, LUA-005.
- `SYS-1157`: in ordinary play, the sweep clears already
  eligible squares when it crosses them. LUA-003.
- `SYS-2107`: while Burst is active, retained squares of the
  marked type can merge into a larger eligible group. The final
  charge-dependent sweep settles that group. LUA-005.
- `SYS-2108`: opposite-type cells displaced by the expanding
  group remain temporarily off the board, then fall back after
  Burst settlement. LUA-006.

### Constraint Genes

- `CON-001`: occupancy and movements use a finite, fixed grid. LUA-002.
- `CON-007`: moving or rotating the active block requires a
  legal footprint within the field and the current stack. LUA-002.
- `CON-716`: the ordinary square check needs four aligned
  same-type cells. A mixed 2 × 2 footprint stays unresolved. LUA-002, LUA-003.

### Information Genes

- `INF-005`: visible piece icons show exact upcoming blocks in
  the order they enter. LUA-002.
- `INF-678`: the display above the scanning line gives stored
  charge before activation and remaining passes during Burst.
  The marked cluster reports its own live and credited values. LUA-007.

### Objective Genes

- `OBJ-002`: ordinary clears and the credited larger Burst
  contribute to the running score. LUA-003, LUA-005.

### Time Genes

- `TIM-003`: live descent and the scanning line continue while
  the player moves, rotates and places blocks. Burst retains
  the countdown even when the highlighted group grows. LUA-002–LUA-005.

## Reproducible transitions

| Start | Action | Result | Evidence |
| --- | --- | --- | --- |
| Early ordinary board with charge at 48% | Arrange single-type squares and let the Timeline sweep | Squares clear during the ordinary sweep and charge rises above 50% | P2, P3; W1 2:16–2:24; W2 4:23–4:26 |
| Charged board with a violet candidate group at the right | Trigger Burst | The selected group is retained and the meter now reports sweeps | P2, P3; W1 3:31–3:34 |
| Retained violet group and remaining sweeps | Place like-type cells against it | The marked region grows and displaces opposite cells | P2, P3; W1 3:34–3:46; W2 4:29–4:38 |
| Final sweep crosses the grown group | Continue through the last pass | The group clears, the credited tally appears and displaced opposite cells descend back onto the board | P2, P3; W1 3:46–3:49; W2 4:38–4:44 |

## Strategic and experiential structure

The ordinary line defines a placement deadline. In Burst the held
type gives repeated placement opportunities within a visible remaining
budget. Adding material to the retained group increases its eventual
credit. The contrasting cells that temporarily leave the field can
occupy the stack again after settlement, so that transient room has a
different value from permanently cleared space.

## Replay and variation

One run's early Burst shows three passes and a credited tally of 18.
The other shows two at first observation and credits 29. Both
sequences retain, extend and settle a right-side group. The later
observed charge and count depend on placement timing and stack
shape. These are observed display readings rather than a cadence table.

## Adjacent systems and history

The PSP predecessor shares ordinary square checks, active-piece
placement and later sweeping. Its Chain Block marks a region for
extension under a different rule. The Arise study covers a charged,
manually opened interval that retains a type, then returns displaced
cells. Exact gravity rates, licensed stages and competitive garbage
rules fall outside this comparison.

## Normalised genome

- Action: ACT-005, ACT-966.
- System Behaviour: SYS-006, SYS-009, SYS-1157, SYS-2107, SYS-2108.
- Constraint: CON-001, CON-007, CON-716.
- Information: INF-005, INF-678.
- Objective: OBJ-002.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `777` (`GAME-0001`–`GAME-0777`).
- Exact genome matches: none.
- Tied near matches: `GAME-0442` — Lumines: Puzzle Fusion (`10 / 21 = 0.476190`).
- Supported combination subsets: none.
- Scan date: 2026-11-30.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Lumines: Puzzle Fusion (GAME-0442)](lumines-puzzle-fusion.md) | ACT-005, CON-001, CON-007, CON-716, INF-005, OBJ-002, SYS-006, SYS-009, SYS-1157, TIM-003 | Both position a falling block and let an independent line clear ordinary same-type squares. The PSP study includes marked Chain Blocks. Arise offers a charged activation, retained growth over several sweeps and the post-clear return of displaced cells. | Near, `0.476190`. |

## Taxonomy impact

Reuse ten established rules from the ordinary falling-block and
scan loop. Admit four distinct properties of the new Burst loop.
See [TAXONOMY_CHANGE_520](../../../research/taxonomy-changes/TAXONOMY_CHANGE_520.md).

## Negative results

- An ordinary mixed-type or linear group does not satisfy the
  same-type 2 × 2 condition.
- Growing a marked Burst cluster does not immediately credit it.
  The last sweep is still required when the countdown reaches zero.
- Returning opposite cells establish displacement and return. The
  field samples cannot establish the complete restoration order,
  the exact equality case for eligibility, or a size-to-credit formula
  for every possible Burst shape.

## Delta summary

Add one PS5 Journey interval linking square placement, charge,
explicit Burst activation, multi-sweep growth and released occupancy.

## New facts

- The meter switches from charge percentage to a live sweep count.
- The retained group can expand across successive placements.
- Opposite cells can re-enter the field after the marked region settles.

## New genes

ACT-966, SYS-2107, SYS-2108, INF-678.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

See [TAXONOMY_CHANGE_520](../../../research/taxonomy-changes/TAXONOMY_CHANGE_520.md).

## New questions

Test an authenticated release at the displayed boundary around 50%,
record the trigger input frame, and trace the return ordering when
multiple separated stacks feed the displacement reserve.

## Next recommended game

Continue Selection 070 with GAME-0779, the North American SNES
ActRaiser, to examine the evidence for the first mode handoff.

## Why this game

A short, observable Burst adds a distinct resource decision to a
shared ordinary rule set. Its preserved cluster and temporarily
displaced cells yield two different settlement effects.

## Review status

Reviewed 2026-11-30. PS5 release and intended rules are corroborated
by official documents and a PS5 Pro witness. An independent Journey
witness corroborates the sequence under an unverified platform and
patch. No native play, precise input capture or exact cadence is claimed.
