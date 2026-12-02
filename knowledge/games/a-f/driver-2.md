---
game_id: GAME-0819
slug: driver-2
game_title: Driver 2
analysis_status: reviewed
reviewed: 2026-12-02
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-201
  system:
    - SYS-320
  constraint:
    - CON-068
    - CON-929
  information:
    - INF-707
  objective:
    - OBJ-401
  time:
    - TIM-003
---

# Game: Driver 2 — Beat the Train

## Analysis scope

- Version / ruleset: original English North American PlayStation
  commercial release, November 2000. The two-disc set is
  `SLUS-01161` and `SLUS-01318`. Use the Las Vegas Undercover mission
  Beat the Train from the second disc. Individual footage revisions
  are unverified. The North American Greatest Hits booklet is used
  as supporting evidence for the controls and vehicle rules.
- Entry and exit: start at live control of the yellow pickup after
  the mission introduction and stop at the rescue credit and Mission
  Complete. The packet also includes the observed vehicle-wreck
  failure from the same mission.
- Primary decision loop: drive the pickup toward the bridge within the
  running countdown. Brake near the marked blue car, exit the pickup,
  walk to the marked car and board it. Drive the blue car away from
  the tracks to the next marker. The same countdown continues through
  the stop, movement on foot and the second drive.
- Completion: entering the blue car shifts the task to moving it to
  safety. In the successful traces the vehicle leaves the bridge and
  reaches the off-track marker with time left. The game credits the
  rescue. A separate failed trace shows a wreck and Game Over while
  the timer still has time.
- Included: direct steering, acceleration and braking; car handling
  and damage; stationary exit and entry into two different vehicles;
  the specific rescue vehicle and its safe destination; instructions,
  red world markers, map, damage and the uninterrupted countdown.
- Excluded: the full Las Vegas chapter, police pursuit and its
  exceptions, free-roam car theft, train collision coefficients,
  exact time-expiry frame, persistence after choosing Save Game,
  other regional rules, the Game Boy Advance port and REDRIVER2.
- Direct-play status: no own PlayStation session or disc inspection.
  Frames from attributed PlayStation recordings were inspected in
  the background without sound. One recording names DuckStation.
  The others do not establish hardware, emulator or original revision.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| D2-001 | The commercial North American PlayStation set has two English discs, SLUS-01161 and SLUS-01318. The scoped Las Vegas mission is on disc 2. | Observation | Corroborated | High | P1, P2, W1, S1 |
| D2-002 | The attempt starts with the pickup beside the railway, the train moving and about 45 seconds to reach the bridge, transfer and move the target car to safety. The timer stays live during movement on foot. | Observation | Corroborated | High | P1 pp. 10–11, W1, W2, W3, S1 |
| D2-003 | The manual assigns Up plus Triangle to exit a stopped car and Triangle to enter an eligible parked vehicle. At the bridge the pickup brakes and Tanner moves on foot before boarding the marked car. | Observation | Corroborated | High | P1 p. 10, W1, W2, W3 |
| D2-004 | The instructions and red marker lead to the blue car, then to the separate off-track destination after boarding. The countdown remains visible beside damage and the mini-map. | Observation | Corroborated | High | W1, W2, W3 |
| D2-005 | Driving the marked car into the safe area settles the rescue. The bridge approach and boarding are intermediate states. The passenger stays in the target car during the in-game transfer. | Observation | Corroborated | High | W1, W2, W3, S1, S2 |
| D2-006 | A bridge collision can wreck the controlled vehicle and end the attempt before the countdown expires. The failed trace displays a wreck report and Game Over at a positive countdown. | Observation | Corroborated | High | P1 p. 11, W4 |
| D2-007 | The mission's declared countdown bounds success. A close recorded success shows a positive final display around 00:00.03. The exact internal check at expiry was not independently tested. | Observation | Corroborated | Medium | P1 p. 11, W1, W4, S1, S2 |

## Basic data

- Release / origin: Reflections Interactive, published by Infogrames
  in North America for the original PlayStation in 2000. Sources
  agree on November without supplying a single accepted release day.
- Platform or physical form: `PLAT-PLAYSTATION`, original North
  American NTSC-U retail two-disc set. The scoped mission uses disc 2.
- Mechanical families: `FAM-010` for route choices during
  continuous vehicle, train and deadline progression.
- Primary sources accessed 2026-12-02:
  - P1: [Infogrames North American PlayStation instruction booklet scan](https://www.videogamemanual.com/ps1/Driver%202%20%28GH%29%20%28USA%29.pdf).
    Greatest Hits printing. Printed pp. 8–10 identify controls, and
    pp. 10–11 document stationary entry and exit, countdown and damage.
    The booklet alone does not identify the footage revision.
  - P2: [Original North American disc and packaging scans](https://www.psxdatacenter.com/games/U/D/SLUS-01161.html)
    and [PlayStation Museum November release catalogue](https://playstationmuseum.com/index.php/shop/?filter_release-date=0011-november-2000).
    Used for edition identity, serials and release month.
- Firsthand records accessed 2026-12-02:
  - W1: [NeoGamer, PlayStation longplay](https://www.youtube.com/watch?v=N8r35exASYo&t=4161s),
    posted March 22, 2025 and attributed to DuckStation. Around
    1:09:28 the pickup starts with a countdown near 45. At 1:10:01–1:10:05
    the target is marked, the pickup stops, Tanner appears on foot
    and control changes to the blue car. At about 1:10:10 the rescue
    credit appears and the completion menu follows. The remaining
    time is just under five seconds.
  - W2: [PureReplayHQ, PlayStation longplay](https://www.youtube.com/watch?v=lT6SqQF4Cs4&t=4637s),
    posted July 14, 2026. At about 1:17:57–1:18:03 it shows braking,
    the on-foot interval and the drive in the second car. Around
    1:18:07 it reaches the safe marker with about five seconds left.
  - W3: [Fendalware, Las Vegas Beat the Train](https://www.youtube.com/watch?v=pcmEOKbEM1E&t=46s),
    posted February 1, 2015. Around 00:46–00:52 it shows the stop,
    exit and transfer. At about 00:55–00:57 the blue car turns
    off the tracks, reaches the marker and receives the rescue credit.
  - W4: [SuperCatspurr, repeated Beat the Train attempts](https://www.youtube.com/watch?v=7E2AffxpnPA&t=28s),
    posted February 25, 2024. Around 00:33–00:39 an attempt fails
    before the limit and reports a wreck. At around 01:38 a later
    edited clip shows the rescue message and about 0.03 seconds left.
    The edit does not establish exact real-time duration or frame order.
- Supplementary contemporary accounts accessed 2026-12-02:
  - S1: [zonet, original PlayStation mission guide](https://gamefaqs.gamespot.com/ps/913685-driver-2/faqs/9647),
    mission 20 distinguishes a 45-second allowance, the designated
    car and the exit drive.
  - S2: [Period PlayStation walkthrough](https://www.cheatcodes.com/guide/driver-2-faq-driver-2-playstation-17033/),
    Las Vegas mission 2. Establishes the passenger's location in
    the designated car and the red finish marker after transfer.

## Mechanical decomposition

### Action Genes

- `ACT-008`: direct Tanner's short movement on foot between the
  stopped pickup and the blue car. Placement affects the time
  needed for that approach.
- `ACT-201`: drive and park the pickup, voluntarily exit and board
  the second car, then steer and accelerate the boarded car out
  past the bridge.

### System Behaviour Genes

- `SYS-320`: direct throttle, braking, steering and terrain response
  settle in live vehicle movement. Collisions can displace the car
  or fill the damage gauge. A recorded wreck ends the attempt.

### Constraint Genes

- `CON-068`: the mission gives about 45 seconds. Reaching the rescue
  finish within the limit is required. The documented limit and
  observed displayed countdown do not prove the exact expiry frame.
- `CON-929`: stop the occupied pickup before exiting and enter
  the second car while it is stationary. The control booklet
  documents the two conditions. The successful traces satisfy them.

### Information Genes

- `INF-707`: the red objective marker first identifies the car to
  board, then identifies the place to take that car. Text distinguishes
  the two tasks. The mini-map, same countdown and state bars remain
  visible while control changes.

### Objective Genes

- `OBJ-401`: the rescue payload is already in a specific vehicle.
  Take direct control of that vehicle, then drive that same car
  into its designated safe area to settle the rescue.

### Time Genes

- `TIM-003`: braking, running across the gap, boarding and driving
  all consume ordinary mission time. The freight train continues
  moving during those actions.

## Reproducible transitions

| Before | Choice or event | Bounded resolution | Claim |
| --- | --- | --- | --- |
| Live pickup with train alongside and roughly 45 seconds | Steer toward the bridge | The vehicle and train progress while timer and damage display stay live. | D2-002, D2-006 |
| Marked blue car on the bridge | Brake the pickup and invoke the documented exit input | Tanner appears on foot. The timer continues with fewer seconds. | D2-003, D2-004 |
| Tanner on foot near the stopped marked car | Move to it and issue the entry command | Driving control enters the blue car and the marker advances to the safe area. | D2-003–D2-005 |
| Boarded blue car with time remaining | Drive past the bridge and off the rails toward the marker | Crossing the safe target with the car credits the rescue and completes the mission. | D2-005, D2-007 |
| Failed trace with fewer than ten seconds remaining | Collision during the attempted escape | Failure and a wreck interrupt the attempt with time still displayed. | D2-006 |

## Strategic and experiential structure

The approach needs enough time left to brake, change vehicles and move
the blue car beyond the rails. Stopping too far away costs pedestrian
travel. A late collision can waste the route or wreck the car before
the deadline. The red marker tells the player when the task has moved
from finding the car to taking it to safety.

## Replay and variation

Multiple recordings preserve the distinct driving, pedestrian, entry
and rescue states. The counted time remaining varies across routes.
The edited near-expiry success and recorded wreck document different
settlements. They leave the internal threshold and train collision
rules unresolved.

## Normalised genome

| Type | Genes |
| --- | --- |
| Action | `ACT-008`, `ACT-201` |
| System behaviour | `SYS-320` |
| Constraint | `CON-068`, `CON-929` |
| Information | `INF-707` |
| Objective | `OBJ-401` |
| Time | `TIM-003` |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `818` (`GAME-0001`–`GAME-0818`).
- Exact genome matches: none.
- Tied near matches: `GAME-0376` — Katamari Damacy REROLL (`3 / 13 = 0.230769`).
- Supported combination subsets: none.
- Scan date: 2026-12-02.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0376` — Katamari Damacy REROLL | `ACT-008`, `CON-068` and `TIM-003`. Both link immediate movement choices to a decreasing time allowance. | Katamari's body accumulates objects, changes size and pursues a size threshold. Driver 2 spends that time on two separate vehicles, a pedestrian transfer and reaching safety in one particular car. | Near, `3 / 13 = 0.230769` |

## Taxonomy impact

- Five definitions are reused. Three additions separate the stationary
  entry and exit gate, the marker's change of referent and the rescue
  objective that is completed by relocating the vehicle holding the captive.

## Adjacent systems and history

The original game's dedicated driving movement and Driver 2's
on-foot controls support different action boundaries. The passenger
stays in the vehicle through this mission, making relocating the car
itself decisive. Other modes, missions and ports may vary these rules.

## Delta summary

## New facts

- [Observation | Corroborated | High] One live countdown spans a
  stop, exit, pedestrian approach and second drive.
- [Observation | Corroborated | High] Boarding is an intermediate
  transition. The second marker is the safe location for the occupied
  vehicle that contains the rescue subject.
- [Observation | Corroborated | High] A vehicle wreck can terminate
  the attempt with a positive time remaining.

## New genes

- `CON-929`, `INF-707` and `OBJ-401`.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_559` records
  the state gate and two rescue-specific boundaries.

## Negative results

- [Observation | Limited | High] No own console execution, exact
  disc revision, time-expiry frame, collision formula or tested
  pursuit restriction during this mission.
- [Observation | Corroborated | High] The car boarding confirms the
  transfer. The later safe area confirms the rescue.

## Follow-up

- Continue [Selection 074](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_074.md)
  with Slice & Dice on commercial Android 3.0.
