---
game_id: GAME-0806
slug: the-hundred-line-last-defense-academy
game_title: The Hundred Line -Last Defense Academy-
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-014
    - ACT-019
  system:
    - SYS-035
    - SYS-537
    - SYS-655
    - SYS-2161
    - SYS-2162
  constraint:
    - CON-001
    - CON-011
    - CON-036
    - CON-919
    - CON-920
    - CON-921
  information:
    - INF-001
    - INF-499
    - INF-696
  objective:
    - OBJ-029
  time:
    - TIM-002
---

# Game: The Hundred Line -Last Defense Academy-

## Analysis scope

- Version / ruleset: English-language commercial Nintendo Switch
  Standard edition, released in the Americas on April 24, 2025.
  Both recordings identify Nintendo Switch and display English
  menus. Their region, difficulty and installed patches are unknown.
- Structured analysis target: Day 001 academy Defensive Battle,
  Wave 1 of 2. Begin at Battle Start after the War Room sequence.
  The scenario sets Takumi Sumino, Takemaru Yakushiji, Hiruko Shizuhara
  and Darumi Amemiya on the board. Their side begins with 3 AP,
  0% Voltage and a barrier generator at 50/50.
- Primary decision loop: choose a defender and ability, compare
  legal acting cells and their previewed coverage and resource
  changes, then commit the skill. Use any immediate AP credit,
  consider the reduced mobility of spent actors, and hand off the
  turn when ready. Read the remaining threats after their response.
- Local success: eliminate the required Wave 1 enemies while all
  defenders survive and the generator still has health. Stop at
  the interlude before Wave 2.
- Loss boundary: the Wave 1 objective panel lists the death of any
  one ally and destruction of the generator as separate defeat
  conditions. No failure branch was induced.
- Included: candidate movement and attack footprints, pooled AP,
  bonus AP on a qualifying defeat, fatigue, Voltage gains, temporary
  armor, hostile turns and the generator's health.
- Excluded: Wave 2, later story and battle branches, Last Resort and
  special-move execution, exact Voltage formula, armor values,
  platform ports, demos, downloadable content and patch comparisons.
- Direct-play status: no own Switch run, controller trace or build
  inspection. Two post-launch Switch recordings establish visible
  decisions and outcomes. Descriptive review corroborates the
  fatigue rule. Inspected frame sequences in the background muted.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| HL-001 | The base game launched commercially on Switch in the Americas in April 2025. Captured executable builds are unverified. | Observation | Corroborated | High | P1, P2, P3, W1, W2 |
| HL-002 | The first wave begins on a cell grid with four defenders, 3 AP, 0% Voltage and a 50/50 generator. The panel requires all enemies eliminated, with ally death or generator destruction independently losing. | Observation | Corroborated | High | W1, W2, R2 |
| HL-003 | While selecting where to act, Takemaru previews an actor-centered 3×3 area. A different legal cell changes coverage and Voltage preview. Confirm once to spend one AP and affect eligible enemies in the area. | Observation | Corroborated | High | W1, R2 |
| HL-004 | Ordinary actions use a shared AP budget. On Hiruko's Grizzlei defeat the display falls from 2 to 1, then returns to 2 in the same player turn. | Observation | Corroborated | High | W1, R1 |
| HL-005 | Using a typical regular skill leaves the actor fatigued with one tile of movement for the rest of the allied turn. A further legal skill may still use the team's available AP. | Observation | Corroborated | Medium | W1, R1 |
| HL-006 | Ending the turn lets surviving enemies act. The next allied turn shown replenishes AP. Armor absorbs eligible damage before health during its documented temporary window. | Observation | Corroborated | High | W1, W2, R2 |
| HL-007 | Clearing the final Wave 1 threat triggers the story interlude. The recordings leave the generator at 48/50 and 50/50 respectively; both preserve all defenders. | Observation | Corroborated | High | W1, W2 |

## Basic data

- Release / origin: Too Kyo Games and Media.Vision, English
  Nintendo Switch launch in the Americas via XSEED Games.
- Platform: `PLAT-NINTENDO-SWITCH`, commercial Standard edition.
- Mechanical family: tactical forecast and counterplay (`FAM-009`).

### Sources and limits

- P1 — [XSEED Games launch announcement](https://marvelous-usa.com/2025/04/24/the-curtain-lifts-on-100-days-of-despair-xseed-games-launches-the-hundred-line-last-defense-academy-on-nintendo-switch/).
  Confirms commercial digital and physical release on April 24 in
  the Americas and describes character-dependent tactical actions.
- P2 — [Nintendo's English-language Switch product page](https://www.nintendo.com/en-gb/Games/Nintendo-Switch-download-software/The-Hundred-Line-Last-Defense-Academy-2787024.html).
  Identifies the Standard software and its supported system.
  Use P1 for the Americas release date.
- P3 — [Official patch notes](https://hundred-line.com/en/patchnotes/).
  Switch version 1.0.2 added demo save import and adjusted balancing
  for select battles. The recordings do not show their version.
- W1 — [BerryRazy, English Nintendo Switch Day 1 walkthrough](https://www.youtube.com/watch?v=N0fk2uFgtUk&t=2935s),
  published June 2, 2025. Battle Start at 48:58, Wave 1 objective
  panel at 49:55, open allied turn at about 50:00. At 50:23–50:27
  Takemaru checks different cells for Outta My Way!; one shows
  +7% and another +11% Voltage while the AP preview is 3→2.
  The 3×3 highlight remains centered on the projected acting cell.
  At 50:28–50:31 committing the second placement spends one AP
  and removes several in-area hostiles. Other groups remain.
  The armor tutorial at 50:32–50:34 describes how armor takes
  damage that would normally reach HP. At 50:52–50:56 Hiruko's
  Cranial Fracture MAX spends one AP and defeats a Grizzlei;
  AP goes 2→1→2 before the enemy turn. At 52:24–52:30 Takumi
  previews Side Slash from different legal cells. Enemy Turn
  appears around 52:50, then the display returns to 3 AP on
  Player Turn around 53:00. At 55:04.5 the last enemy is gone,
  with four surviving allies and the generator at 48/50. At
  55:10 the party reacts to clearing the first wave.
- W2 — [Drimezan, English Switch first playthrough, part 1](https://www.youtube.com/watch?v=2knvHU7kgLA&t=8335s),
  published April 27, 2025. The first-wave rules and initial
  resource display appear at 2:18:59–2:19:15. At 2:35:16–2:35:23
  Side Slash resolves the last enemy while 50/50 remains on
  the generator. The start of the interlude is visible at
  2:35:30. The later wave is outside the unit.
- R1 — [Switch It On Gaming's hands-on Switch review](https://switchitongaming.com/2025/04/23/the-hundred-line-last-defense-academy-nintendo-switch-review/).
  Describes the pooled AP, the extra point awarded by specific
  targets, the Voltage meter and the one-tile movement restriction
  after a regular ability for the rest of that turn.
- R2 — [Neoseeker's Day 1 walkthrough](https://www.neoseeker.com/the-hundred-line-last-defense-academy/walkthrough/Day_1_10).
  Describes the fixed first roster and loss conditions, and
  identifies Takemaru's area, Hiruko's Grizzlei target and
  Takumi's line-shaped Side Slash. Later waves are excluded.

## Mechanical decomposition

### Action Genes

- `ACT-014` — Choose one legal board cell to reposition the
  selected defender before their attack. HL-003.
- `ACT-019` — Select a named unit ability and confirm its
  use at the chosen position. HL-003–HL-004.

### System Behaviour Genes

- `SYS-035` — Performed combat actions contribute toward the
  Voltage resource. No exact gain formula is inferred. HL-003.
- `SYS-537` — After End Turn, surviving enemies take their
  own movement or attack actions before the next allied phase. HL-006.
- `SYS-655` — The temporary armor layer intercepts eligible
  damage before it reaches health. HL-006.
- `SYS-2161` — A kill-credited Grizzlei refunds one point to
  the current pooled AP reserve that either ally can use. HL-004.
- `SYS-2162` — Resolve one footprint-shaped ability from
  the projected acting cell against multiple eligible occupants.
  Takemaru's square and Takumi's line are carrier parameters. HL-003.

### Constraint Genes

- `CON-001` — Position and local coverage are resolved on a
  fixed-capacity cell grid. HL-002–HL-003.
- `CON-011` — A cell supports a single occupiable unit. Visual
  clusters of Darumarr figures can represent one enemy unit. HL-003.
- `CON-036` — Generator health is finite and vulnerable to
  hostiles approaching the defended space. HL-002, HL-007.
- `CON-919` — Regular commands debit one shared allied reserve.
  A remaining point can go to the same or another legal actor.
  Exhaustion prevents ordinary spending without forcing defeat.
  A fresh allied turn restores the regular allowance. HL-002–HL-006.
- `CON-920` — Regular skill use limits that player's actor to
  one tile of subsequent movement during the current turn.
  The actor can use another legal skill. HL-005.
- `CON-921` — Any single combat ally's death fails this local
  defence regardless of remaining allies or generator health. HL-002.

### Information Genes

- `INF-001` — The cell positions, current threats and friendly
  defenders can be inspected before the commitment. HL-002–HL-003.
- `INF-499` — Changing the projected acting cell updates the
  ability's highlighted target area before confirmation. HL-003.
- `INF-696` — Read the distinct shared AP and Voltage values
  and their command preview, plus the generator's separate health.
  HL-002–HL-004, HL-007.

### Objective Genes

- `OBJ-029` — Defeat the finite Wave 1 enemy set to reach
  the next story boundary. HL-002, HL-007.

### Time Genes

- `TIM-002` — Choose positions and commands at the allied
  player's pace, then explicitly hand off control. HL-003, HL-006.

## Reproducible transitions

| Before | Action | Result | Evidence |
| --- | --- | --- | --- |
| Wave 1 allied turn, 3 AP, 0% Voltage, generator 50/50. | Select Takemaru's Outta My Way! and inspect two legal destinations. | The yellow footprint moves with Takemaru. The shown gain changes from +7% to +11% while AP cost stays one. | HL-002–HL-003, W1 49:55–50:27 |
| Takemaru's projected square contains multiple hostile groups. | Confirm the advance and ability. | In-area enemies resolve together. AP drops to 2, Voltage reaches 11% and groups outside the footprint remain. | HL-003–HL-004, W1 50:28–50:31 |
| The team has 2 AP and a Grizzlei is in range of Hiruko. | Spend one AP on Cranial Fracture MAX and finish the target. | The team goes to 1 AP on use then returns to 2 AP before handing off the turn. | HL-004, W1 50:52–50:56 |
| Regular skill used this turn. | Consider a second attack with that defender or use a fresh defender. | The fatigued actor has a one-tile movement allowance but can still afford eligible attacks from shared AP. | HL-005, R1 |
| At 0 AP while enemies remain. | Choose End Turn and observe their response. | Enemies reposition or attack, then the next allied turn begins at 3 AP. | HL-006, W1 52:50–53:00 |
| One Wave 1 target remains and both survival conditions hold. | Resolve it with Side Slash. | The story resumes before Wave 2. The W1 generator retains 48/50, W2 retains 50/50. | HL-007, W1 55:04.5–55:10, W2 2:35:16–2:35:30 |

## Strategic and experiential structure

- The same ability and AP cost can affect different opponents.
  Advance far enough for good coverage while leaving a workable
  position for the rest of the turn.
- A bonus-bearing target can finance a further action for any
  ready ally in the same turn. Fatigue makes retaining that point
  and retaining access to a cell separate considerations.
- Clearing hostiles is the positive predicate. Both the generator
  and individually vulnerable defenders must survive until it holds.

## Replay and variation

- Both recordings begin at the same objective and advance from the
  last enemy to the story. Their generator health differs.
- The evidence supports the shown attack shapes and starts in this
  wave. It does not establish balance parity across releases.

## Adjacent systems and history

- The rule panel announces the generator and ally loss predicates.
  Later scripted events and special commands are outside this trace.
- Voltage accumulation appears in this wave. Spending that meter
  and using a character's Last Resort require a different unit.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-014`, `ACT-019` | Reposition, select and confirm ability |
| System Behaviour | `SYS-035`, `SYS-537`, `SYS-655`, `SYS-2161`, `SYS-2162` | Voltage, hostile phase, armor, credited defeat, projected footprint |
| Constraint | `CON-001`, `CON-011`, `CON-036`, `CON-919`, `CON-920`, `CON-921` | Grid, occupant, generator, shared AP, fatigue, any ally defeat |
| Information | `INF-001`, `INF-499`, `INF-696` | Board, candidate coverage, separate resource displays |
| Objective | `OBJ-029` | Clear the first wave |
| Time | `TIM-002` | Deliberate player phase |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `805` (`GAME-0001`–`GAME-0805`).
- Exact genome matches: none.
- Tied near matches: `GAME-0416` — Advance Wars (`6 / 24 = 0.250000`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0416` — Advance Wars | Reposition, choose a unit ability, bounded single-occupant cells, opposing phase and finite enemy clear. | Advance Wars chooses one available infantry, trades traversal against terrain cover and attacks an adjacent target. The academy defence directs shared AP to repeated uses or different defenders and asks where a projected area will strike before fatigue limits repositioning. | Near, `6 / 24 = 0.250000` |

## Taxonomy impact

- Twelve definitions reused and six added. See
  [Taxonomy Change 546](../../../research/taxonomy-changes/TAXONOMY_CHANGE_546.md).

## Delta summary

## New facts

- [Observation | Corroborated | High] Changing the acting cell
  changes the affected area and can change the Voltage preview at
  the same AP cost.
- [Observation | Corroborated | High] A qualifying defeat restores
  AP to the still-active team phase.

## New genes

- [Observation | Corroborated | High] `CON-919`, `CON-921`,
  `SYS-2161`, `SYS-2162`, `INF-696`.
- [Observation | Corroborated | Medium] `CON-920`.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_546`
  records six additions and preserves previous game memberships.

## Negative results

- [Observation | Limited | High] No exact Voltage arithmetic,
  current patch equivalence or observed defeat branch.
- [Observation | Corroborated | High] Clearing this wave changes
  the local state without establishing success in the full battle.

## Follow-up

- Continue [Selection 073](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_073.md)
  with Ecco: The Tides of Time on Sega Genesis.
