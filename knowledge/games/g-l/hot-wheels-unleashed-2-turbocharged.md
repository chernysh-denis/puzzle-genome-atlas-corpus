---
game_id: GAME-0804
slug: hot-wheels-unleashed-2-turbocharged
game_title: "Hot Wheels Unleashed 2: Turbocharged"
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-293
    - ACT-308
    - ACT-309
    - ACT-987
  system:
    - SYS-515
    - SYS-516
    - SYS-691
    - SYS-765
    - SYS-1301
    - SYS-2159
  constraint:
    - CON-917
  information:
    - INF-205
    - INF-208
    - INF-694
  objective:
    - OBJ-257
  time:
    - TIM-003
---

# Game: Hot Wheels Unleashed 2: Turbocharged

## Analysis scope

- Version / ruleset: Milestone's original commercial English Xbox One
  base game, storefront product `9MWDKL3SD6D9`, released October 19,
  2023. W1 identifies Xbox One X. The installed patch is unknown.
- Structured analysis target: offline solo Quick Race, Mini Golf
  Course, `Work in progress`, three laps, HW Demo Derby, Extreme
  difficulty, steering, braking, acceleration and jump assists off
  according to the recorder. Vehicle upgrades and exact skill state
  are unverified.
- Entry: start from the countdown. Steer through the first lap and
  drift when the course allows. Follow the visible change from drive
  inputs and track surfaces to available Boost Charge.
- Primary decision loop: accumulate and read the reserve, then decide when
  to spend it for acceleration, a manually triggered jump or a
  lateral dash. Distinguish a direct speed pad from a refill surface
  and a track-forced launch from the command to jump.
- Exit: first place after three laps in W1, with the official
  result at 3:38.410. The result screen delimits the run.
- Excluded: career, online races, later events, DLC, exact drift
  thresholds, per-input charge costs, car upgrade state, checkpoint
  shortcut tolerances, wheel physics coefficients and other editions.
- Direct-play status: no own Xbox One run or input capture. The
  native Xbox One X recording supports the specified race, motion,
  reserve changes and finish. Official design and the filmed
  in-game tutorial establish the alternate paid actions. Exact
  button presses for a jump or dash are unverified in the target
  footage. Frames were inspected in the background without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `HW2-001` | The commercial Xbox One base game was released October 19, 2023. The recorded session is attributed to Xbox One X, with its installed patch unspecified. | Observation | Corroborated | High | P1, P3, W1 |
| `HW2-002` | The Quick Race uses live direct driving against CPU rivals. Ordered lap progress and relative rank remain visible along with time and the minimap. Drift visibly earns Boost Charge. | Observation | Corroborated | High | P2, W1, W3 |
| `HW2-003` | A charge surface supplies banked reserve. A green direct-speed surface grants a distinct immediate acceleration effect. The reserve can be spent for acceleration after departing the surface. | Observation | Corroborated | High | W1, W3 |
| `HW2-004` | A deliberate jump and a directional dash are separate on-command changes to vehicle motion. Both use the reserve that powers normal acceleration. A ramp can make the car airborne while its visible reserve stays unchanged. | Observation | Corroborated | High | P2, W1, W3, R1, R2 |
| `HW2-005` | The divided HUD indicates stored, spent and partially filled charge. The race asks for first place and reports 1st at 3:38.410, with best lap, total drift, boost time and listed rewards. | Observation | Corroborated | High | W1, W3 |

## Basic data

- Release / origin: developed and published by Milestone in 2023.
- Platform: Xbox One. The target footage uses native Xbox One X hardware.
- Mechanical families: physics and object manipulation (`FAM-007`) and
  real-time system pressure (`FAM-010`).

### Sources and limits

- P1 — [Xbox base product entry](https://www.xbox.com/en-us/games/store/hot-wheels-unleashed-2---turbocharged/9MWDKL3SD6D9).
  Establishes release, named publisher and Xbox One availability.
- P2 — [Lead designer's Xbox Wire explanation](https://news.xbox.com/en-us/2023/05/31/hot-wheels-unleashed-2-turbocharged/).
  Explains that jumping is a driving command, and a lateral dash
  changes the line or pushes a nearby rival. The shipped Xbox race
  and retail tutorial supply the observed follow-through.
- P3 — [Milestone patch page](https://hotwheelsunleashed.com/new-patch-released-7/).
  Lists version 1.0.0.17 for Xbox One as of July 2024. No version
  is visible in W1, so calendar proximity does not identify its build.
- W1 — [Master Builds, Xbox One X Quick Race](https://www.youtube.com/watch?v=mdgHUXFcY5Y&t=28s).
  Description gives the hardware, event, vehicle, difficulty and
  disabled aids. Loading at 0:28–0:36 shows the first-place goal
  and the drift/slipstream charge tip. The lap HUD starts near
  1:09. The 1:48–2:02 sequence shows drift, incremental stored
  charge and blue charge surfaces. At about 2:23–2:24 the vehicle
  clears a track gap at a marked speed strip with two visible charge
  divisions before and after the jump. Around 2:25, after recontact,
  thrust coincides with one of those divisions going dark. The 4:54
  board shows first place at 3:38.410. Race Details at 5:10 lists
  the best lap of 1:12.428, 1,495 inches of drift, 1:35.555 of boost
  time and the reward amounts. The result screen alone does not
  establish the wallet balance after the race.
- W2 — [artesian_dream, accepted Work in progress result](https://www.speedrun.com/hwu2/runs/z0k9x9em).
  The verified No SC Quick Race entry uses PC, an RD-09 and Hard
  difficulty, finishing in 3:44.588. Corroborates route identity and
  rule-bounded race completion across a different configuration.
  This result does not identify the Xbox build.
- W3 — [LongplayArchive, released game tutorial on PS5](https://www.youtube.com/watch?v=6i5z6dYiPQ8&t=168s).
  Read the authored Drift and Boost prompts at 2:48–3:02, see a
  blue surface and meter at 3:18–3:24. The Jump prompt
  at 3:18 and the Dash prompt at
  3:58–4:00 both state that the action depletes Boost Charge.
  These tutorial depictions are supporting evidence
  for rule intent. The different car and platform do not testify
  to Xbox-specific action costs or HUD geometry.
- R1 — [Roundtable Co-Op, tested on Xbox One and Series X](https://roundtablecoop.com/reviews/hot-wheels-unleashed-2-turbocharged-xbox-review/).
  Reports the effect of a jump on available boost. Review build
  unspecified.
- R2 — [GameSpot hands-on review](https://www.gamespot.com/reviews/hot-wheels-unleashed-2-turbocharged-review-2-hot-2-wheels/1900-6418137/).
  Describes the shared cost of jumping and lateral dashing. This
  corroborates options and trade-offs rather than documenting
  an input trace in W1.

## Mechanical decomposition

### Action Genes

- `ACT-293` — Steer the current vehicle along the live course.
  At the bend, adjust the driving line before crossing the marked
  charge surface. HW2-002.
- `ACT-308` — With eligible charge, use a deliberate jump to
  leave the ground on command. The filmed natural gap crossing
  is a separate transition. HW2-004.
- `ACT-309` — Command forward boost on the current line using
  available stored charge. HW2-003.
- `ACT-987` — Ask for a quick side displacement with lateral
  direction. Use the separate dash command near an obstruction
  or a rival. HW2-004.

### System Behaviour Genes

- `SYS-515` — CPU vehicles race independently in the same live field.
  HW2-002.
- `SYS-516` — Count successive laps and order finishers by race
  progress and elapsed result. HW2-002, HW2-005.
- `SYS-691` — Spend stored boost to apply forward thrust after
  a separate command. HW2-003.
- `SYS-765` — During eligible drifting, accrue spendable charge.
  The track tip also lists slipstreaming. HW2-002.
- `SYS-1301` — Contact a designated direct-speed surface to
  get an immediate acceleration effect. HW2-003.
- `SYS-2159` — Contact a charging course surface to gain
  spendable charge. Reserve so obtained may outlast the surface.
  HW2-003.

### Constraint Genes

- `CON-917` — Jump, lateral dash and forward acceleration
  each draw on the same limited drive reserve. Their costs
  need not be equal. HW2-003–HW2-004.

### Information Genes

- `INF-205` — See current lap and rank, elapsed time and a route
  minimap during the decision. HW2-002.
- `INF-208` — See the settled rank, time and earned amounts at
  the outcome. HW2-005.
- `INF-694` — Read whole and partial charge divisions, then
  watch the amount change as the reserve is filled or spent.
  HW2-003, HW2-005.

### Objective Genes

- `OBJ-257` — Finish the single standalone CPU race in first.
  HW2-005.

### Time Genes

- `TIM-003` — Steer, begin a drift or choose a spend while the
  race clock and rivals continue. HW2-002.

## Reproducible transitions

| Before | Action | Result | Evidence |
| --- | --- | --- | --- |
| The grid is stopped at the countdown in solo Quick Race. | Begin the race with direct steering. | Moving rivals, current place and lap 1/3 become live. | HW2-002, W1 1:09–1:18 |
| The car approaches a bend with some reserve still open. | Drift, return to a straight line and contact the marked blue course region. | The on-screen drift cue and charge divisions show stored charge filling across the manoeuvre and surface. Exact increments by frame are unresolved. | HW2-002–HW2-003, W1 1:48–2:02, W3 2:48–2:52 and 3:18–3:24 |
| The car approaches the raised gap on the line of the arrow strip with two charge divisions. | Cross the strip, clear the gap and regain track contact. | The visible stored charge remains at two divisions. The camera establishes travel and airborne motion. It does not identify a manual jump command. | HW2-003–HW2-004, W1 2:22–2:24 |
| Two charge divisions remain after recontact. | Use forward boost on the later straight. | White thrust and the fall from two divisions to one show the separate stored-charge spend. | HW2-003, W1 2:24–2:26 |
| One or more charged divisions are available in the authored tutorial mechanic. | Activate the deliberate jump or the lateral dash. | The car leaves the ground or changes line laterally. Both spend charge also available for forward boost. This is a supported branch, not a separately identified W1 input. | HW2-004, P2, W3, R1, R2 |
| The player leads at the end of the third lap. | Cross the finish. | The race reports 1st and 3:38.410 and makes details available. | HW2-005, W1 4:48–5:10 |

## Strategic and experiential structure

- Plan for both contact and timing. A charge surface can make
  a later command possible. A direct-speed surface already
  changes motion and leaves reserve available for another choice.
- Because a jump or dash draws on the same resource as straight
  acceleration, spending to change position has an opportunity cost.
  Lap order, traffic and nearby track affordances affect which
  expenditure is useful.
- The fast race places resource reading inside ordinary steering.
  A visible partial division is information about stored charge,
  with no inference about its exact eligibility threshold.

## Replay and variation

- W2 verifies a different completed route attempt with a distinct
  car, platform and difficulty. It supplies an independent result
  while the transition trace remains grounded in W1.
- Differences in unlocks, active abilities and upgrades would
  require a separately evidenced comparison.

## Adjacent systems and history

- The same product offers other modes and challenges. Their event
  goals, rules and rewards do not enter this Quick Race signature.
- The base release, not an XB Series-only build or an expansion,
  is the storefront identity used here.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-293`, `ACT-308`, `ACT-309`, `ACT-987` | Line, deliberate jump, forward spend, sideways spend |
| System Behaviour | `SYS-515`, `SYS-516`, `SYS-691`, `SYS-765`, `SYS-1301`, `SYS-2159` | Rivals, ordered laps, stored acceleration, drift accrual, speed strip and charge surface |
| Constraint | `CON-917` | Shared reserve for acceleration, jump and dash |
| Information | `INF-205`, `INF-208`, `INF-694` | Running rank, settled result, segmented reserve |
| Objective | `OBJ-257` | First after three laps in the recorded Quick Race |
| Time | `TIM-003` | Live course and time during inputs |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `803` (`GAME-0001`–`GAME-0803`).
- Exact genome matches: none.
- Tied near matches: `GAME-0242` — Asphalt Legends (`9 / 25 = 0.360000`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0242` — Asphalt Legends | Live vehicle control, CPU competitors, ordered race progress, live HUD, finish accounting, drift charge and commanded boost. | Its scoped Steam Career race uses TouchDrive prompts, nitro and a top-three flag condition. The Xbox One Quick Race uses direct steering and the same charge pays for forward acceleration, the voluntary jump and the side dash. Its stated goal is first. | Near, `9 / 25 = 0.360000` |

## Taxonomy impact

- Twelve definitions reused and four added. See
  [Taxonomy Change 544](../../../research/taxonomy-changes/TAXONOMY_CHANGE_544.md).

## Delta summary

## New facts

- [Observation | Corroborated | High] On-route charge gain and
  immediate on-contact acceleration have different effects on
  later action availability.
- [Observation | Corroborated | High] A manual jump or side dash
  uses the charge available for forward acceleration.

## New genes

- [Observation | Corroborated | High] `ACT-987`, `CON-917`,
  `INF-694`, `SYS-2159`.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_544`
  adds four definitions without changing earlier signatures.

## Negative results

- [Observation | Corroborated | High] The same visible charge
  through a launch and landing does not establish a manually
  commanded jump.
- [Observation | Limited | High] Exact action costs, pad gains,
  installed patch and W1 jump or dash button presses are unverified.

## Follow-up

- Review [Selection 072 batch acceptance](../../../research/checkpoints/SELECTION_072_BATCH_ACCEPTANCE.md).
- Open [Selection 073](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_073.md)
  with The Typing of the Dead on Dreamcast.
