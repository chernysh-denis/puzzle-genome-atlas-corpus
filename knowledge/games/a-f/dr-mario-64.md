---
game_id: GAME-0762
slug: dr-mario-64
game_title: "Dr. Mario 64"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-005
    - ACT-006
  system:
    - SYS-004
    - SYS-006
    - SYS-007
    - SYS-009
    - SYS-010
    - SYS-011
    - SYS-012
    - SYS-1187
  constraint:
    - CON-001
    - CON-007
    - CON-008
    - CON-729
  information:
    - INF-001
    - INF-005
  objective:
    - OBJ-002
    - OBJ-007
  time:
    - TIM-003
---

# Game: Dr. Mario 64 — clear the first Classic bottle by dropping a capsule

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Capsule colours, the 8 × 16 bottle, the run length of four and the
selected speed are parameters of the reviewed rules.

## Analysis scope

- Version / ruleset: original English commercial North American
  Nintendo 64 cartridge, 2001. Select One Player → Classic, Virus
  Level 0, Speed HI. The exact cartridge revision, capture setup and
  frame timing of the witnesses are unverified.
- Structured analysis target: `PLAT-NINTENDO-64`; see
  [platform metadata](../../platforms/games.json).
- Entry: from the first controllable capsule after the countdown in
  the first bottle, with four fixed virus targets, no settled capsule
  material and one visible next pair.
- Primary decision loop: read the bottle and next pair. Move and turn
  the current capsule under continuing descent, with optional faster
  down input. The pair settles when it cannot descend. A qualifying
  colour line clears, a remaining partner can detach and fall, and
  further matches resolve before the next capsule enters. Preserve
  the entry and repeat until every virus is gone.
- Positive exit: the virus counter reaches zero and Stage Clear
  appears, even with capsule parts still in the bottle. Stop before
  choosing the next bottle. A blocked required entry while viruses
  remain is the negative boundary, corroborated elsewhere in Classic.
- Included: entry, current and next capsules, occupied cells, live
  controls, blocked descent, automatic matching, bond loss, eligible
  fall and repeat resolution, the score and virus count, and the local
  clear or top-out boundary. Score is a separate evaluation of play.
- Excluded: name entry and saving, other speed settings and later
  bottles, exact random distribution or speed schedule, rotation
  collision exceptions, landing-effect settings, Story, Flash,
  Vs. Computer, Marathon, Score Attack, multiplayer and garbage.
  The NES, iQue, GameCube and subscription releases are separate.
- Direct-play status: no personal cartridge execution or input.
  Nintendo's original booklet and attributed recordings of the
  released game were reviewed. Recording frames were inspected in
  the background without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| DM64-001 | The North American Nintendo 64 product is distinct from the 1990 NES game. The English booklet documents One Player Classic and the D-pad, A and B controls. | Confirmed | Corroborated | High | P1 pp. 4–5, 8–12; P2 |
| DM64-002 | In both Classic level-zero, HI traces there are four initial viruses and one visible successor. The initial positions and incoming colour orders differ. The active pair moves or turns before becoming fixed upon blocked descent. | Observation | Corroborated | High | P1 pp. 4–5, 12; W1 0:23–0:40, 0:59–1:01; W2 0:12–0:24 |
| DM64-003 | Four or more contiguous parts of the same colour clear horizontally or vertically. In the lead trace the falling blue/yellow pair lands vertically with yellow below blue, joining one yellow virus and two yellow capsule cells in the leftmost column. The unmatched blue half remains as a separate piece. | Observation | Corroborated | High | P1 p. 9; W1 0:59.8–1:01.4 |
| DM64-004 | Retained capsule material falls into the vacated area. The blue virus remains on its addressed cell until a later blue line removes it. More matches follow without a new capsule, and the counter runs 4 → 3 → 2 → 0. | Observation | Corroborated | High | W1 1:00.8–1:05.6; W2 0:19–0:23 |
| DM64-005 | Classic credits the removal of all viruses. The score changes separately, and remaining capsule material does not prevent Stage Clear. | Observation | Corroborated | High | P1 p. 12; W1 1:05.5–1:08; W2 0:24–0:28 |
| DM64-006 | Losing the required capsule entrance ends that attempt even with viruses still present. A high side stack alone does not end the lead bottle. | Observation | Corroborated | High | W1 1:00.6–1:05.5; W2 26:13–26:16 and runner notes |
| DM64-007 | Classic setups with the same level and speed can use different initial placements and incoming pairs. Treat the hidden selection as stochastic in the model; the archived code study does not establish the random weights or period of the retail cartridge. | Hypothesis | Limited | Medium | W1 0:28–0:34; W2 0:16–0:22; P3 |

## Basic data

- Publisher: Nintendo. North American commercial 2001 cartridge
  family NN6E. The original US booklet is marked U/NUS-NN6E-USA.
- Families: FAM-004 for qualifying colour matches and FAM-010 for
  placement during mandatory descent.
- Source review date: 2026-11-27.

### Sources and limits

- P1. [Nintendo's North American Nintendo 64 instruction booklet](https://www.videogamemanual.com/n64/Dr.%20Mario%2064%20%28USA%29.pdf).
  Publisher document hosted as a scan. Printed pp. 4–5 give lateral
  movement, faster down input, opposite rotations and pause. Printed
  p. 9 states the four-or-more colour rule. Printed pp. 10–12 distinguish
  One Player Classic settings, visible score, elapsed time and virus
  counter from other modes. The relevant page images were read.
- P2. [Mario Museum, physical North American Dr. Mario 64 edition](https://www.mariomuseum.com/archives/2464).
  Documents the product's box and NN6E family code. It supports the
  retail identity without identifying the revision in a video.
- P3. [Try, Try Again: Randomly Generating (and Regenerating) Dr. Mario 64 Puzzles](https://www.researchgate.net/publication/352934676_Try_Try_Again_Randomly_Generating_and_Regenerating_Dr_Mario_64_Puzzles).
  Original research on the puzzle generator of an archived iQue-related
  source variant. Used only to contextualise hidden variable generation
  corroborated by the two visibly different Classic starts. The variant
  does not prove retail Nintendo 64 implementation identity. No leaked
  source or ROM was accessed.
- W1. [MetalSmasherGaming, Classic level 0 at HI](https://www.youtube.com/watch?v=MQWVS_czmLg&t=22s).
  Game version and settings are visible. The first bottle is bracketed
  by the four-virus countdown and the clear, about 0:28–1:08.
  The continuous final placement and fall resolve from about
  0:59–1:06. No hardware inspection or exact binary attribution.
- W2. [Kevin LaLonde, Classic run with commentary notes](https://speeddemosarchive.com/DrMario64.html#Classic).
  This 2009 recording corroborates the original Classic mechanics
  and predates the later subscription edition. The first bottle has
  the same level and speed, different target positions, and a clear
  from a different sequence. Times refer to the archive video's
  timeline, including the title card, rather than the runner's splits.
  The higher-level failure is evidence of the Classic rule only.

## Mechanical decomposition

### Actions

- `ACT-005`: translate and rotate the current paired capsule before
  locking. Direction and colour order matter. `DM64-001`, `DM64-002`.
- `ACT-006`: down increases the current descent rate. It is distinct
  from choosing the HI setup speed or moving a settled cell. `DM64-001`.

### System behaviours

- `SYS-004`: the system supplies variable virus layouts and capsule
  pairs. The observed variation is decision-relevant, with no claim
  about a precise random sequence. `DM64-002`, `DM64-007`.
- `SYS-006`, `SYS-007`, `SYS-009`: the current capsule descends,
  fixes upon blocked descent and hands off to the previewed successor
  after non-terminal resolution. `DM64-002`–`DM64-005`.
- `SYS-010`: four or more contiguous cells of one colour in an
  orthogonal line disappear. A line can contain capsule cells and
  viruses. Clearing does not require a full-width row. `DM64-003`.
- `SYS-1187`: clearing only the yellow half of the landing pair
  leaves the blue partner unbonded. Support loss alone is not bond
  destruction. `DM64-003`.
- `SYS-011`, `SYS-012`: eligible retained capsule material falls
  into freed cells. The next match can resolve from the fall before
  the game introduces another capsule. `DM64-004`.

### Constraints

- `CON-001`: one finite addressed bottle. `DM64-002`.
- `CON-007`: legal active moves and turns need free in-bounds cells.
  No inference about the complete rotation collision table. `DM64-002`.
- `CON-008`: loss on a blocked required entrance, with a
  higher-level top-out as independent evidence. `DM64-006`.
- `CON-729`: stationary virus cells are eligible for colour clears
  and exempt from capsule falls, visibly so in the lead chain.
  `DM64-003`, `DM64-004`.

### Information, objectives and time

- `INF-001`: see occupied cells, the colours and orientation of the
  current pair, the virus count and the score. `DM64-002`, `DM64-005`.
- `INF-005`: see the exact colour pair held for the next entry.
  The capsule after that preview is outside the disclosed horizon.
  `DM64-002`.
- `OBJ-007`: remove every virus; residual capsule pieces are allowed
  at Stage Clear. `DM64-005`.
- `OBJ-002`: the separate numeric evaluation increases as viruses
  are removed. Its exact multiplier table is out of scope. `DM64-005`.
- `TIM-003`: choose position under live descent. The timer displays
  elapsed time: this Classic bottle has no declared countdown limit.
  The ordinary pause does not turn placements into discrete paid
  turns. `DM64-001`, `DM64-002`.

## Reproducible transitions

| Entry state | Event | Observed successor | Evidence |
| --- | --- | --- | --- |
| First active capsule and four stationary targets | Observe falling pair and move or rotate it to a legal position | The pair changes pose before settlement. Non-matching placements remain in the bottle and the next capsule appears. | W1 0:29–0:40 |
| Leftmost column has two yellow capsule cells above a yellow virus | Bring the blue/yellow capsule over that column, yellow downward | The yellow half completes the four-cell line; it flashes away with the other yellows. The unpaired blue half is visible falling and the counter shows three. | W1 0:59.8–1:02.4 |
| Capsule material has lost lower support | Let the game settle the board | Capsule material drops while the middle blue virus stays fixed. The resulting blue line clears the virus, taking the counter to two, before another capsule enters. | W1 1:01.1–1:04.1 |
| Two viruses remain during the same resolution | Wait for the remaining falls and matches | The count reaches zero, the score changes and Stage Clear is shown with coloured capsule material still present. | W1 1:04.1–1:08; W2 0:24–0:28 |
| A required central entry is blocked with targets remaining | The game attempts the next entry | Classic ends the attempt before the targets are cleared. | W2 26:13–26:16 |

## Strategic and experiential structure

The paired colours determine both the immediate line and what is
left behind. Let a qualifying half clean its line where the
unmatched partner can fall to a useful position. Virus cells
stay in place, so a chain changes access around them rather than
carrying them down with the material. The preview helps to avoid
using the only open approach to the next target colour.

## Replay and variation

The two recorded HI level-zero starts have different target
positions and different useful incoming colours. Both end at the
same clear boundary with different scores and remaining fragment
patterns. No exact pace, seed, rack or optimal solution is asserted.

## Adjacent systems and history

The same bounded genome is evidenced for the original NES
single-player bottle and Nintendo 64 Classic. The captures and
mode selection are specific to their products. Story and Flash
introduce opponents or a selected subset, and are outside the
reviewed bottle. This packet imports no opponent garbage or
scoring countdown.

## Normalised genome

- Action: ACT-005, ACT-006.
- System Behaviour: SYS-004, SYS-006, SYS-007, SYS-009, SYS-010,
  SYS-011, SYS-012, SYS-1187.
- Constraint: CON-001, CON-007, CON-008, CON-729.
- Information: INF-001, INF-005.
- Objective: OBJ-002, OBJ-007.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `761` (`GAME-0001`–`GAME-0761`).
- Exact genome matches: `GAME-0452` — Dr. Mario.
- Tied near matches: `GAME-0004` — Tetris (`13 / 21 = 0.619048`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Dr. Mario (GAME-0452)](dr-mario.md) | ACT-005, ACT-006, CON-001, CON-007, CON-008, CON-729, INF-001, INF-005, OBJ-002, OBJ-007, SYS-004, SYS-006, SYS-007, SYS-009, SYS-010, SYS-011, SYS-012, SYS-1187, TIM-003 | Both single-player bottles use fixed viruses, paired falling capsules, hue lines, split survivors and cascades to clear the target set. The NES packet starts at level 5 on MED and the Nintendo 64 packet starts at level 0 on HI through the Classic menu. The settings and capture results differ without adding a rule to the scoped signature. | Exact, `1.000000`. |
| [Tetris (GAME-0004)](../s-z/tetris.md) | ACT-005, ACT-006, CON-001, CON-007, CON-008, INF-001, INF-005, OBJ-002, SYS-004, SYS-006, SYS-007, SYS-009, TIM-003 | Both position and preview falling pieces under the risk of blocking entry. Tetris removes a fully occupied row and shifts whole rows. The Classic bottle clears same-colour lines, drops intact or severed survivors when they lose support and credits all virus targets before every capsule is gone. | Near, `0.619048`. |

## Taxonomy impact

Reuse all nineteen definitions. The visible detach-and-fall sequence
and anchored targets support existing SYS-1187 and CON-729 on a
distinct release. No earlier definition, game record or verified
combination needs rewriting.

## Negative results

- A surviving partner does not disappear merely because its other
  half was matched.
- Falling capsule material does not pull a stationary virus down.
- The lead sequence does not require another player placement
  between the first yellow line and the credited bottle clear.
- No opponent garbage, timed Score Attack objective, full-row
  removal, hard drop or reserve capsule is inferred.

## Delta summary

Add the North American Nintendo 64 Classic level-zero bottle
from first controllable pair through credited clear.

## New facts

- One placement can clear the four targets through a played
  multi-step fall, with separate virus and score feedback.
- An independently recorded clear demonstrates variation at the
  same Classic settings.

## New genes

None. The two-cell bond and fixed-target distinction already exist.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

None. Nineteen definitions reused.

## Next recommended game

Continue Selection 067 with The Talos Principle 2 on PlayStation 5.
Follow one early fixture dependency through its disclosed result.

## Why this game

Classic on Nintendo 64 provides an executed chain for a mechanically
exact relative and separates a new product from genuinely different
modes that were added to it.

## Review status

Reviewed 2026-11-27. The publisher instruction booklet and two
recordings support the selected Classic analysis. Exact retail
revision, timing tables, random weights and later modes remain
unverified here.
