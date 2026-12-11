---
game_id: GAME-0987
slug: jet-moto
game_title: Jet Moto
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-290
    - ACT-1131
  system:
    - SYS-036
    - SYS-788
    - SYS-2439
  constraint:
    - CON-987
  information:
    - INF-205
    - INF-828
  objective: []
  time:
    - TIM-003
---

# Game: Jet Moto — Choose a line around the first Joyride pole

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The rider can steer through the water turn under ordinary control or briefly
attach to the magnetic pole on its inside. The moving bike continues out of
the turn when the connection ends.

## Analysis scope

- Version / ruleset: original North American PlayStation disc
  `SCUS-94309`, 1996, `PLAT-PLAYSTATION`. Release listings agree
  on the year and differ on the exact day. The 2023 digital reissue
  is an official external destination. Its extra interface and
  rewind features are outside the scope.
- Entry: lap 1 of Joyride, descending from the sandy approach into
  the checkpoint beside the first red magnetic pole. Both recordings
  show the black-and-yellow rider entering on the same course.
- Primary decision loop: drive toward the right bend. Choose ordinary
  steering or hold Circle while a compatible pole is in range and
  grapple energy remains. With the line active, judge the heading and
  release Circle to continue under ordinary steering.
- Exit: after the first right turn, face along the straight toward
  the second checkpoint. The traces differ in entry line and traffic.
  This comparison establishes the visible trajectories and connection
  state. It does not isolate a causal split-time improvement.
- Included: continuous steering and throttle, ordinary movement over
  sand and water, the eligible fixed pole, held attachment and release,
  separate grapple energy, visible route and race progress, and one
  right-hand turn in real time.
- Excluded: counting the remaining bends, turbo use as a choice in this
  turn, crashes and reset rules, finish classification, other vehicle
  classes, other courses, later games and other ports.
- Direct-play status: two recordings identified by their uploaders as
  North American PlayStation play. The manual supports button and
  energy rules. Independent console execution, the exact disc revision,
  controller input timing and emulator configuration are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| JM-001 | Jet Moto is the 1996 North American PlayStation release on disc SCUS-94309. | Confirmed | Corroborated | High | P3, S2, S3 |
| JM-002 | Hold Circle in range of a red magnetic pole to engage the grapple. Releasing Circle removes the connection while direct steering remains available. | Confirmed | Corroborated | High | P1, R1, S1 |
| JM-003 | In the attached trace, the bike leaves the sand on an inside approach. A purple arc connects to the right-side pole by the checkpoint. The bike rotates around the buoy line and exits with the connection gone. | Observation | Direct | High | R1 |
| JM-004 | Another run passes the same pole without a visible player-to-pole connection or corresponding drop in the red meter. It is visibly farther toward the outside when it turns across the water. | Observation | Direct | High | R2 |
| JM-005 | The red energy meter reflects remaining grapple capacity. The ability spends energy during use, and the spent amount gradually recovers during free motion independently of the discrete turbo indicators. | Confirmed | Corroborated | High | P1, R1, S1 |
| JM-006 | The course arrow, elapsed time, lap and checkpoint feedback remain present throughout the manoeuvre. The next checkpoint is still a separate route landmark. | Observation | Direct | High | P1, R1, R2 |

## Basic data

- Release / origin: SingleTrac and Sony Interactive Studios America.
  North American retail disc issued by Sony Computer Entertainment America.
- Mechanical family: `FAM-007`, physics and object manipulation.
  Pulling on a fixed scene anchor changes a moving body's arc and
  then relinquishes it to the current velocity and steering inputs.
- Primary sources:
  - **P1** [North American Jet Moto printed manual, transcription](https://www.gamesurge.com/playstation/strategy/psx_man2/Jetmoto.shtml),
    especially control summary, page 16 racing display, pages 17–18
    controls and grapple, and page 20 entry and release guidance.
  - **P3** [PlayStation Store classic edition](https://store.playstation.com/en-us/product/UP9000-PPSA16535_00-SCUS943090000000),
    publisher product and 1996 copyright. The listing is for the later
    distribution and does not date the original disc's day of release.
- Recorded play:
  - **R1** [World of Longplays, NTSC PlayStation](https://www.youtube.com/watch?v=viY6gZ7N5lg&t=155s),
    lap 1. At 2:35–2:37 the vehicle approaches from the sand. The
    player's purple connection is visible around 2:37.25 at the
    right-side pole. By 2:38.50 the bike is past the checkpoint and
    no longer attached, with the red bar shorter than on entry.
    The game clock is about 12.8 seconds at the visible attachment
    and 13.9 seconds at that release observation.
  - **R2** [World of Retro Gaming, North American PlayStation first look](https://www.youtube.com/watch?v=IKTDBpwx9jA&t=177s),
    lap 1. The same checkpoint, luminous pole and buoy layout enter
    view at 2:57–2:59. The ordinary line yaws right over the water
    at 2:59–3:02. At 3:03.50 it is on course toward the next gate.
    Sampling every quarter second through the corner finds no
    visible player tether and the red bar stays approximately steady.
- Supporting sources:
  - **S1** [RGibson, controls and Joyride line](https://gamefaqs.gamespot.com/ps/197684-jet-moto/faqs/10935),
    confirms the first turn is right and distinguishes the magnetic
    grapple from D-pad and shoulder-button steering.
  - **S2** [The PlayStation Museum, SCUS-94309](https://playstationmuseum.com/index.php/product/scus-94309/),
    archival disc and manual identification.
  - **S3** [GameFAQs, North American PlayStation release](https://gamefaqs.gamespot.com/ps/197684-jet-moto/data)
    and [MobyGames edition catalogue](https://www.mobygames.com/game/4199/jet-moto/),
    independent year and conflicting exact dates.

## Mechanical decomposition

### Action genes

- `ACT-290`: steer and apply throttle or braking to the dedicated
  hoverbike. The ordinary branch carries the bike around the bend
  by changing heading without an established connection.
- `ACT-1131`: hold the grapple button on approach and release it
  for the intended departure direction. This is separate from the
  ordinary steering input.

### System behaviour genes

- `SYS-036`: the bike continues moving across the surface while
  control and the available constraints change. Release carries
  the current motion forward into ordinary driving.
- `SYS-788`: storing spent grapple energy is an independent recovery
  process while the device is inactive. The separate turbo stock
  is a different resource.
- `SYS-2439`: an active grapple draws the moving bike into an arc
  around the stationary pole. The bike still moves around the bend
  and leaves the arc after the line disappears.

### Constraint genes

- `CON-987`: a grapple needs the enabled equipment, an available
  reserve and a magnetic pole within reach. The pole is a track
  fixture, and the manual does not require line of sight.
  Quantitative range and energy thresholds were not established.

### Information genes

- `INF-205`: race and checkpoint information and visible buoys
  expose the current line, next part of the route and nearby riders.
- `INF-828`: the red bar shows remaining grapple energy. The purple
  arc between bike and pole identifies an active attachment, a
  different cue from an available reserve.

### Time genes

- `TIM-003`: the race keeps advancing during approach, engagement,
  release or the entire unassisted turn.

## Reproducible transitions

| Before | Action | Observed resolution | What it establishes | Claim |
| --- | --- | --- | --- | --- |
| The bike reaches the sand-to-water transition with an eligible pole on the right | Hold the grapple when approaching the pole | A purple link reaches the inside pole by the checkpoint | The magnetic control establishes an anchor distinct from ordinary steering | JM-002, JM-003 |
| The bike is attached and already turning right | Release at the intended heading, as documented by the manual | The recorded connection is absent on the straight and the bike keeps moving alongside the red buoys | Attachment modifies the line but does not replace steering after release | JM-002, JM-003 |
| A second rider reaches the same checkpoint from the sand | Steer right across the water without a visible attachment | The vehicle leans and turns farther from the pole. It reaches the approach to the next checkpoint | The same bend can be crossed on a different line without an active anchor | JM-004 |
| The visible connection is gone and the red bar is below its preceding level | Proceed under ordinary control | Grapple energy recovers over time. The lap and elapsed clock keep advancing | The reserve is recoverable and separate from the timer or turbo stock | JM-005, JM-006 |

## Strategic and experiential structure

- The inside anchor is useful when the entry is close enough and the
  release heading will line up with the following straight.
- The ordinary turn can give the rider more lateral room. The adjusted
  approach and steering can come at the cost of a wider trajectory.
  The sources do not hold approach speeds, rider traffic or controls
  constant for a timing comparison.
- The release judgment matters even with energy available. An arc
  can point the bike toward a boundary if maintained too long or
  engaged at an unfavourable position.

## Replay and variation

- Repeat the first turn with the same bike and entry marker. Start
  once just to the outside of the red pole's line and attempt an
  attached arc, then repeat without the grapple input.
- In both runs, record the positions of the first gate and red buoys,
  heading at departure, active link and remaining reserve. Lack of
  an input overlay in the two captures limits exact control comparison.
- The combat-free corner has an authored arrangement. Other riders
  and water motion can affect each pass and are not controlled here.

## Adjacent systems and history

- The surfing vehicle motion is distinct from changing a track or
  choosing a licensed driving line. The pole adds a transient
  constraint to the moving bike.
- Later Jet Moto sequels and the modern rerelease's new menus do not
  establish additional mechanics for the North American disc unit.

## Normalised genome

| Type | Active gene IDs | Scope |
| --- | --- | --- |
| Action | `ACT-290`, `ACT-1131` | Direct driving and separately held anchor input |
| System behaviour | `SYS-036`, `SYS-788`, `SYS-2439` | Continuous motion, grapple recharge and anchored turn |
| Constraint | `CON-987` | Fixed compatible pole, range and available energy |
| Information | `INF-205`, `INF-828` | Live route and race view, red reserve and active link |
| Objective | none | Finish rules are outside the isolated bend |
| Time | `TIM-003` | Live driving, circuit clock and reserve recovery |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `986` (`GAME-0001`–`GAME-0986`).
- Exact genome matches: none.
- Tied near matches: `GAME-0316` — Gran Turismo (`3 / 15 = 0.200000`); `GAME-0889` — Gran Turismo 7 (`3 / 15 = 0.200000`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0316` Gran Turismo | `ACT-290`, `INF-205`, `TIM-003` | The selected licence run compares braking, road grip and a qualifying clock. Jet Moto adds a powered line to a world fixture during a water turn. | Near, `0.200000`. |
| `GAME-0889` Gran Turismo 7 | `ACT-290`, `INF-205`, `TIM-003` | The licence exercise commits to a braking line into the turn and compares the result with an authored medal time. Jet Moto can bend the live trajectory through a temporary pylon connection. | Near, `0.200000`. |

- New genes: `ACT-1131`, `SYS-2439`, `CON-987`, `INF-828`.
- Classification result: `New gene`.
- Evidence and reasoning: nearby-pole eligibility, held attachment,
  the turning effect and detection in the vehicle view are separate
  boundaries. The replenishing ability resource reuses an existing gene.

### Preserved research notes

- New genes: `ACT-1131`, `SYS-2439`, `CON-987`, `INF-828`.
- Classification result: `New gene`.
- Evidence and reasoning: nearby-pole eligibility, held attachment,
  the turning effect and detection in the vehicle view are separate
  boundaries. The replenishing ability resource reuses an existing gene.

## Taxonomy impact

- Registry changes: four Active genes and five reused genes.
- Taxonomy-change record: [Taxonomy Change 723](../../../research/taxonomy-changes/TAXONOMY_CHANGE_723.md).
- Candidate terms: proximity-triggered route attachment, anchored
  racing arc, compatible fixed pole and active-line readout.

## Negative results

- The same gate is crossed in both traces. The connection is an
  approach and exit choice rather than a mandatory progression key.
- The recorded turns do not support a controlled speed advantage,
  a fixed grapple radius or an adjustable physical rope length.
- No verified combination is a proper subset of this scoped genome.

## Delta summary

Scope: the first Joyride right turn, compared with and without a
visible active magnetic grapple.

## New facts

- [Confirmed | Corroborated | High] A held nearby-pole connection changes
  the steering arc and consumes its recoverable energy. JM-002–JM-005.

## New genes

- [Observation | Corroborated | High] `ACT-1131`, `SYS-2439`, `CON-987`, `INF-828`.

## New combinations

- [Observation | Direct | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_723`.

## New questions

- Compare departure speeds with the same vehicle, starting position and
  repeatable entry velocity on an identified console build.

## Next recommended game

- [Hypothesis | Limited | Medium] *Cryptmaster*, full PlayStation 5 release.
- Optimisation criterion: one word from discovery through its first qualifying use.
- Expected information gain: separate a clue-derived word from the
  target state that changes when the word is submitted.

## Why this game

- [Hypothesis | Limited | Medium] The same banked water bend accepts a
  direct trajectory or one temporarily constrained by a fixed fixture.
