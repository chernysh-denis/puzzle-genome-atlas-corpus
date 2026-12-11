---
game_id: GAME-0993
slug: toy-commander
game_title: Toy Commander
analysis_status: reviewed
reviewed: 2026-12-11
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-048
    - ACT-052
  system:
    - SYS-2446
  constraint:
    - CON-993
  information:
    - INF-834
  objective:
    - OBJ-465
  time:
    - TIM-003
---

# Game: Toy Commander — Land, load and change vehicles in the kitchen

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Stop the biplane on the tabletop runway, take the helicopter to the sugar
and release two lumps over the cocoa. Then use a pickup to reach the
chocolate bar by a route that includes the kitchen wall and ceiling.

## Analysis scope

- Version / ruleset: full 1999 North American Sega Dreamcast release,
  `PLAT-DREAMCAST`, Sega product `51020`. Scope the first one-player
  mission, Training, in Kitchen and Dining Room.
- Entry: select Kitchen and Dining Room in the one-player house, read
  Cyclone's Training briefing, then accept it to get control of the
  stationary biplane.
- Primary decision loop: pilot the current vehicle to the location at
  which its role can advance the task. Stop on the runway, transfer
  control to the helicopter, pick up and drop two lumps into the cup,
  land and transfer to the pickup, then find the bar by the elevated
  driving route.
- Exit: touch the chocolate bar with the pickup after the earlier tasks.
  Stop at the settled Training result, which displays the attempt time
  and Cyclone's separate record.
- Included: direct ground and air movement, the stop-and-land transfer
  rule, acquisition and physical release of sugar, local targets and
  cargo slots, the pickup's supported overhead route, mission completion
  and the running attempt time.
- Excluded: the next Boiling Rage mission and its eggs, combat and weapon
  variants, other rooms, bosses, multiplayer, unlock conditions beyond
  the local result, exact physics constants, exact slower-result wording
  and PAL/Japanese version differences.
- Direct-play status: no direct play of the Dreamcast disc.
  The North American manual and product record identify the target.
  The English Dreamcast capture reproduces the mission sequence.
  Its disc serial is not shown.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| TOY-001 | Sega published the North American commercial Dreamcast issue as product 51020 in 1999. | Confirmed | Corroborated | High | P1, S1 |
| TOY-002 | Training asks for a plane landing, two sugar lumps in the cocoa added with the helicopter, and reaching the bar using the pickup. The current vehicle must stop or land before a switch. | Confirmed | Corroborated | High | P1, R1, S2 |
| TOY-003 | The helicopter acquires two portable pieces. The cargo strip and cup marker remain distinct. Release above the cup empties the occupied slots and advances the mission. | Observation | Corroborated | High | R1, S2 |
| TOY-004 | The pickup uses supported wall and ceiling travel via ramps to reach the upper counter area. Contact with the chocolate bar after the prior tasks settles Training. | Observation | Corroborated | High | R1, S2, S3 |
| TOY-005 | Attempt time continues across vehicle changes. R1 settles at 1:19.31 against Cyclone's shown 1:40.00 record. The record comparison is an additional distinction from the task list. | Observation | Corroborated | High | P1, R1, S2 |

## Basic data

- Release / origin: developed by No Cliché and published by Sega.
  This record identifies the 1999 North American edition, distinct
  from PAL MK-51020-50 and Japanese HDR-0052.
- Mechanical family: `FAM-007`, physics and object manipulation.
  The relevant object path depends on positioning, release and gravity.
- Primary source:
  - **P1** [North American Sega instruction booklet, archived scan](https://manuals.plus/m/ae01c1334d98a20bd03cfb58e2e2c23deb160d0d56296973196c209fd9de931a).
    Printed pp. 1–2 describe one-player mission selection and boss
    records. Printed pp. 6–8 describe available vehicle types,
    stationary handoff, landing before an air vehicle handoff and
    contextual object pickup.
- Recorded play:
  - **R1** [Evil Ryan, Kitchen and Dining Room](https://www.youtube.com/watch?v=IGq2x0Zf8NE&t=170s),
    May 2024. The Training briefing is visible at 2:50. The green
    runway marker, ground stop and transfer to the helicopter are visible
    at 3:17–3:23. At 3:29–3:32, two sugar icons appear in the lower
    cargo strip. At [3:37–3:40](https://www.youtube.com/watch?v=IGq2x0Zf8NE&t=217s)
    the helicopter is above the cup. Release clears the occupied slots,
    the sugar enters the cup and the arrow clears. The pickup is under
    control at 3:48. The wall route is visible at 4:00, its return ramp
    at 4:10 and the pickup on the upper counter by 4:20. At 4:30–4:40,
    the record entry and result show 1:19.31.
- Supporting sources:
  - **S1** [GameFAQs Dreamcast release data](https://gamefaqs.gamespot.com/dreamcast/199093-toy-commander/data).
    Separates product 51020 and its North American publisher from
    the European and Japanese catalogues.
  - **S2** [winnie_the_poop's Dreamcast walkthrough, Training section](https://gamefaqs.gamespot.com/dreamcast/199093-toy-commander/faqs/28506).
    Separately describes stopping on the runway, X handoff,
    B pickup, A drop, the two-lump requirement and the pickup's
    ramp route to the bar. Those buttons assume the described mapping.
  - **S3** [cythknight's Dreamcast walkthrough, Training section](https://gamefaqs.gamespot.com/dreamcast/199093-toy-commander/faqs/28143).
    Corroborates the three tasks and the local record time.

## Mechanical decomposition

### Action genes

- `ACT-008`: steer the active toy and choose its approach. The plane
  turns back to the runway, the helicopter lines up above the cup
  and the pickup follows the surfaces up toward the counter.
- `ACT-048`: acquire the reachable sugar pieces with the helicopter,
  carry them across the table and release them back into the room
  over the cup. An item on board is still awaiting delivery.
- `ACT-052`: use the vehicle handoff to change which separate toy
  receives direct control. The plane remains on the runway when the
  helicopter departs.

### System behaviour genes

- `SYS-2446`: the pickup stays supported along the ramp, wall and
  ceiling route and can leave the supported route for the counter
  approach.

### Constraint genes

- `CON-993`: switch from the current vehicle after stopping it.
  The departing plane or helicopter must be down before handoff.

### Information genes

- `INF-834`: distinguish the green destination indicator from the
  helicopter's occupied cargo slots and their clearing after release.

### Objective genes

- `OBJ-465`: complete the runway stop, two-lump delivery and
  pickup-to-bar contact on the same attempt.

### Time genes

- `TIM-003`: flight motion, descent and the attempt clock continue
  during active control. Vehicle transfers do not start a separate clock.

## Reproducible transitions

| Before | Action | Observed resolution | What it establishes | Claim |
| --- | --- | --- | --- | --- |
| The biplane is the active toy and the runway is marked | Take off, turn back, line up and brake to a standstill on the runway, then transfer | The plane stays parked and direct control goes to the helicopter | Landing and the control transfer are separate events | TOY-002 |
| The helicopter has empty cargo slots | Approach the sugar pickup and acquire two lumps | Two occupied slots appear while the two objects are aboard | Acquisition is visible before any receiver contact | TOY-003 |
| The marked cup is ahead and two slots are occupied | Align over the opening and drop the sugar | The slots empty, the cocoa ripples and the green arrow disappears | The receiving cup, rather than releasing anywhere, advances the task | TOY-003 |
| The cargo delivery is done and the helicopter has landed | Switch to the pickup, climb the ramp and traverse the wall and ceiling to the counter approach | The pickup reaches its elevated target route without flying | A separate toy and traversal rule solve the last approach | TOY-002, TOY-004 |
| Earlier tasks are credited and the pickup is near the bar | Touch the chocolate bar | Navigation ends and the successful time is settled against Cyclone's record | The complete attempt includes the preceding tasks and one clock | TOY-004, TOY-005 |

## Strategic and experiential structure

- A precise stop on a narrow surface prepares the handoff. Getting
  close to the marker while still airborne does not replace it.
- The cup can be approached from above. Align the release trajectory
  within the cup before using the finite supply currently aboard.
- The elevated counter can also be reached by driving through the
  room's connected route. The support geometry changes from
  horizontal tabletop to wall and ceiling across the pickup route.

## Replay and variation

- Use the briefing to distinguish the three vehicle roles. Match the
  runway stop, two occupied cargo slots, two released items, change
  to the pickup and the final result in the same attempt.
- Where an item misses, the walkthrough describes picking up more
  available sugar and retrying the alignment. The recorded clear
  uses two accepted drops.
- Cyclone's record creates a reason to optimise the approach and
  transfers. The selected capture does not establish the exact
  on-screen outcome of a deliberately slower Training clear.

## Adjacent systems and history

- The next mission, Boiling Rage, asks for eggs and a stove action.
  Those objects and its alternate vehicle approaches are outside
  the Training genome.
- The manual describes broader multiplayer and combat systems.
  None is used to infer the local Training predicates.

## Normalised genome

| Type | Active gene IDs | Scope |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-048`, `ACT-052` | Navigate, carry and release objects, select the next vehicle |
| System behaviour | `SYS-2446` | Supported ground driving continues onto connected overhead surfaces |
| Constraint | `CON-993` | Come to rest before transferring control |
| Information | `INF-834` | Current spatial marker and carried state remain distinct |
| Objective | `OBJ-465` | Complete the three vehicle-specific tasks |
| Time | `TIM-003` | One active clock spans the whole attempt |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `992` (`GAME-0001`–`GAME-0992`).
- Exact genome matches: none.
- Tied near matches: `GAME-0876` — Metal Arms: Glitch in the System (`3 / 12 = 0.250000`).
- Supported combination subsets: none.
- Scan date: 2026-12-11.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0876` Metal Arms: Glitch in the System | `ACT-008`, `ACT-052`, `TIM-003` | Both change which separate body receives live navigation. Metal Arms uses a socketed control tether to take over a robot. Toy Commander requires the current vehicle to stop or land, then uses different toys to complete delivery and access tasks in one kitchen. | Near, `0.250000`. |

- New genes: `CON-993`, `INF-834`, `OBJ-465`, `SYS-2446`.
- Classification result: `New gene`.
- Evidence and reasoning: movement, object handling and direct
  control transfer reuse existing boundaries. The stationary remote
  handoff, visible cargo and target split, successive vehicle roles,
  and supported overhead route need separate boundaries.

### Preserved research notes

- New genes: `CON-993`, `INF-834`, `OBJ-465`, `SYS-2446`.
- Classification result: `New gene`.
- Evidence and reasoning: movement, object handling and direct
  control transfer reuse existing boundaries. The stationary remote
  handoff, visible cargo and target split, successive vehicle roles,
  and supported overhead route need separate boundaries.

## Taxonomy impact

- Registry changes: four Active genes and four reused genes.
- Taxonomy-change record: [Taxonomy Change 729](../../../research/taxonomy-changes/TAXONOMY_CHANGE_729.md).
- Candidate terms: parked vehicle handoff, separate carried-state
  display, successive vehicle duties and connected overhead driving.

## Negative results

- Acquisition alone does not satisfy the cup delivery.
- The observed handoff preserves the attempt clock and the previous
  credited tasks.
- No verified combination is a proper subset of the scoped genome.

## Delta summary

Scope: one Training attempt from the kitchen briefing to the
pickup's contact with the bar and the resulting time comparison.

## New facts

- [Observation | Corroborated | High] Two carried pieces are released
  over a fixed receiver before the pickup route. TOY-002–TOY-005.

## New genes

- [Observation | Corroborated | High] `CON-993`, `INF-834`, `OBJ-465`, `SYS-2446`.

## New combinations

- [Observation | Direct | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_729`.

## New questions

- What is the exact result-screen treatment for a clear that misses
  Cyclone's Training record on product 51020?

## Next recommended game

- [Hypothesis | Limited | Medium] *Sumerian Six*, Windows full release.
- Optimisation criterion: trace one visual detection constraint and
  a coordinated ability use past it.
- Expected information gain: distinguish what the observer can see
  from what the coordination command changes before movement.
