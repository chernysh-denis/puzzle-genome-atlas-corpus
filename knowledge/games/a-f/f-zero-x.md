---
game_id: GAME-0781
slug: f-zero-x
game_title: F-Zero X
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-290
    - ACT-292
    - ACT-293
    - ACT-309
    - ACT-525
  system:
    - SYS-320
    - SYS-515
    - SYS-516
    - SYS-691
    - SYS-1040
  constraint:
    - CON-438
    - CON-689
  information:
    - INF-205
    - INF-208
    - INF-390
  objective:
    - OBJ-226
  time:
    - TIM-003
---

# F-Zero X

## Analysis scope

- Version / ruleset: Nintendo's original North American English Game
  Pak for Nintendo 64, 1998. See the
  [platform analysis target](../../platforms/games.json).
- Setup and entry: single-player Expert Grand Prix, Jack Cup, opening
  Mute City: Figure Eight, Fire Stingray with the engine setting near
  the middle of its slider. Start at the first countdown. The initial
  field contains the player and 29 computer-controlled machines.
- Primary decision loop: steer, accelerate and brake alongside the live field.
  Adjust the driving line through the bends and decide whether to
  attempt a side or spin attack on a nearby rival. On lap one, use
  track dash plates when useful. At the next lap, manual boost unlocks.
  Weigh its speed gain against spending the same reserve that absorbs
  damage. Drive along a marked pit strip to restore energy.
- Positive terminal: lead the field across the finish after all three
  valid laps and reach the classified result and Cup ranking. First
  place adds 100 points to an unfinished six-race Jack Cup.
- Negative terminal: a lower classified place misses this local
  target. A fall or sufficiently damaging contact retires the machine.
  Running out of energy solely through manual boosting ends the boost
  and still permits driving. A further hit can cause retirement.
- Excluded: the following five courses, overall Cup placement,
  spare-machine economy and retries, alternate class and machine
  settings, Practice, Time Attack, Death Race, VS, Switch Online and
  the 64DD Expansion Kit. Exact input timings, speed, energy amounts
  and contact physics coefficients remain unmeasured.
- Direct-play status: no local cartridge play or input trace. Read
  publisher documentation and a pinned community code reconstruction.
  Reviewed independent game recordings as background frames, without
  audio. The recording hardware and ROM revisions are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| FZX-001 | The 1998 Nintendo 64 game supports Expert Grand Prix. Its Jack Cup opens at Mute City: Figure Eight with an initial field of 30 and a chosen machine setting. | Confirmed | Corroborated | High | P1, P2, P3, W1 0:13–0:41, W2 0:16–0:36 |
| FZX-002 | Live steering, throttle, braking and shoulder turns are available with optional side and spin attacks against rivals. | Confirmed | Corroborated | High | P1, P2, W1 0:37–1:20, W2 0:32–1:08 |
| FZX-003 | The first lap prohibits manual boost. At the next valid lap boundary the meter changes from red to green and manual boost becomes available. Independent course dash plates can still accelerate the machine on lap one. | Confirmed | Corroborated | High | P1, P2, R1, W1 1:15–1:25, W2 0:40–0:44, 1:04–1:08 |
| FZX-004 | Contact and active manual boosting lower the same meter, and a pit strip replenishes it while the vehicle continues. Boost depletion alone ends propulsion from the boost. Damage past zero can trigger a retiring spin-out for the player's machine. Falling also retires it. | Confirmed | Corroborated | High | P1, P2, R1, W2 1:36–1:56 |
| FZX-005 | After three valid laps the classified result gives place and time. First place is worth 100 points in the Cup ranking. The first result leaves five races ahead. | Confirmed | Corroborated | High | P1, P2, W2 2:04–2:22 |
| FZX-006 | The race HUD exposes time, speed, lap, rank, rival cues and the shared reserve. The following screens separately report the race and Cup ranking. | Confirmed | Corroborated | High | P1, P2, W1 0:41–1:25, W2 2:04–2:22 |

## Basic data

- Developer and original publisher: Nintendo. Original console:
  Nintendo 64. Commercial North American English edition, 1998.
- Families: physics and object manipulation (`FAM-007`) for live
  machine motion and contact, and real-time system pressure
  (`FAM-010`) for conserving energy while the field advances.
- Sources checked 2026-12-01.

### Sources and limits

- P1. [Nintendo North American instruction booklet, text transcription](https://world-of-nintendo.com/manuals/nintendo_64/f-zero_x.shtml).
  The original instruction booklet is a primary artifact on a
  third-party host. The control, Grand Prix, gauge, course-zone
  and ranking sections establish the commercial rules of the packet.
- P2. [Nintendo-hosted English Nintendo 64 instruction booklet](https://fs-prod-cdn.nintendo-europe.com/media/downloads/games_8/emanuals/nintendo_8/Manual_Nintendo64_FZeroX_EN.pdf).
  The European English edition corroborates the control and
  setup screens, race length, shared energy, pit and point table.
  It does not identify the hardware in the recorded witnesses.
- P3. [Nintendo's original release retrospective](https://www.nintendo.com/jp/topics/article/e038378b-6685-4c77-9418-7f07e560e130).
  Identifies the original 1998 Nintendo 64 product separately from
  modern distribution. The latter is outside the analysis.
- R1. Community code reconstruction, pinned at
  `4b00f36ceeabfe657866a7d02f3411545b5f55eb`. The
  [manual command gate and separate dash use](https://github.com/inspectredc/fzerox/blob/4b00f36ceeabfe657866a7d02f3411545b5f55eb/src/game/racer.c#L3598-L3621),
  [lap boundary](https://github.com/inspectredc/fzerox/blob/4b00f36ceeabfe657866a7d02f3411545b5f55eb/src/game/racer.c#L4305-L4315),
  [boost depletion](https://github.com/inspectredc/fzerox/blob/4b00f36ceeabfe657866a7d02f3411545b5f55eb/src/game/racer.c#L4040-L4069),
  [damage path](https://github.com/inspectredc/fzerox/blob/4b00f36ceeabfe657866a7d02f3411545b5f55eb/src/game/racer.c#L2293-L2323),
  [retiring spin-out](https://github.com/inspectredc/fzerox/blob/4b00f36ceeabfe657866a7d02f3411545b5f55eb/src/game/racer.c#L4682-L4690)
  and [pit recovery](https://github.com/inspectredc/fzerox/blob/4b00f36ceeabfe657866a7d02f3411545b5f55eb/src/game/racer.c#L4480-L4488)
  separate the boost and damage boundaries. The project describes a
  matching reconstruction for original US revision 0. No executable,
  matching hash or source ownership was independently authenticated here.
- W1. [NintendoComplete Expert Grand Prix route](https://www.youtube.com/watch?v=DTQeEzG0tSc).
  Expert at 0:13, Jack Cup at 0:17 and White Cat near the maximum-speed
  end of the slider at 0:25–0:29. At 1:15 the lap-one meter is red.
  At about 1:20 the HUD shows lap two and the green meter, which
  decreases during subsequent driving. This is an independent witness
  for the gate across a different machine and setting.
- W2. [VICIOGAME Expert Jack Cup route](https://www.youtube.com/watch?v=Jm08HZ6TArM).
  Jack Cup at 0:16, Fire Stingray with a nearly centred setting at
  0:24, Expert and Mute City at 0:28, thirty entrants at the start.
  A dash is visible with the red meter on lap one at 0:40–0:44.
  Lap one still shows red at 1:04, followed by lap two and green
  at 1:08. Between 1:36 and 1:56 the meter falls, the machine keeps
  moving, a left pit crossing restores energy, and later bursts
  draw it down. At 2:04 the third-lap finish begins. The result
  gives a total of 1:29.346 and the Cup ranking at 2:22 places
  Samurai Goroh first with 100 points. The time is one observed
  result. The controller input and exact software revision are unknown.

## Mechanical decomposition

### Action Genes

- `ACT-290`: steer, accelerate and brake the chosen hover machine
  around the field. Shoulder controls adjust cornering.
- `ACT-292`: select Expert as the opponent difficulty.
- `ACT-293`: commit to Jack Cup and enter its authored opening race.
- `ACT-309`: request a reserve-priced manual burst on an eligible lap.
- `ACT-525`: direct a side or spin attack when an opponent is in reach.
  The trace does not establish whether a particular attack was requested.
- Claims FZX-001–FZX-004.

### System Behaviour Genes

- `SYS-320`: machine motion, turning and contact update along the
  track while the player drives.
- `SYS-515`: Expert computer opponents independently race the course.
- `SYS-516`: course progress updates order, completes laps and produces
  classified results when valid racers reach the finish.
- `SYS-691`: a manual burst draws down its bounded reserve.
- `SYS-1040`: one meter affords manual boost and absorbs damage.
  Pit occupancy recovers it. A depleted boost stops by itself and a
  later damaging hit can retire the player.
- Claims FZX-002–FZX-005.

### Constraint Genes

- `CON-438`: the first race needs three ordered laps.
- `CON-689`: a full meter does not make manual boost legal on lap one.
  A dash plate is an independent course effect.
- Claims FZX-003, FZX-005.

### Information Genes

- `INF-205`: live rank, lap, clock and rival information support
  decisions beside the current speed readout.
- `INF-208`: classified place and lap times appear before the total
  Cup ranking and points.
- `INF-390`: the common meter changes from red to green when the lap
  gate opens and reports the shared energy left.
- Claims FZX-003, FZX-005, FZX-006.

### Objective Genes

- `OBJ-226`: lead the first complete race and carry the 100-point
  result into the unfinished Cup. No trophy or later win is inferred.
- Claim FZX-005.

### Time Genes

- `TIM-003`: the field, vehicle and clock continue as the player
  chooses a line, a pit stop or a burst. Claims FZX-002–FZX-004.

## Reproducible transitions

| Before | Action | Resolution or bounded branch | Claim |
| --- | --- | --- | --- |
| Expert Jack Cup setup | Confirm Fire Stingray and engine setting | The opening Mute City grid has 30 machines | FZX-001 |
| Lap one with energy | Request manual boost | The request cannot give a manual burst. Crossing a track dash plate can still give speed | FZX-003 |
| Lap one complete | Enter lap two in order | Energy meter changes from red to green. Manual boost can use the shared reserve | FZX-003 |
| Eligible lap with energy | Request manual boost | A bounded acceleration burst drains energy that would buffer damage | FZX-004 |
| Low energy on a later lap | Drive along a marked pit strip | Energy recovers during eligible time on the strip while rivals keep driving | FZX-004 |
| Manual boost exhausts the meter | Keep moving without another hit | The boost ends. Damage past zero or falling can instead retire the machine | FZX-004 |
| Three valid laps, first place | Cross the final line and open results | Classified first place and 100 Cup points. The remaining five races are unplayed in this packet | FZX-005, FZX-006 |

## Strategic and experiential structure

- Read the visible energy meter, rank and lap. Preserve room to steer past rivals and choose when a pit
  detour is worth the replenished reserve.
- A legal burst can take a rival's place at the cost of vulnerability to
  the next contact. A first-lap dash plate does not spend that reserve.
- Judge the first race by the classified result before treating it as
  an input to the Cup. Being in first earlier does not credit points.

## Replay and variation

- The setup fixes course, class and machine. Rival movement, contact
  and exact finishing time vary with how the race is driven.
- Lines can favour pit recovery, later bursts or contact avoidance.
  Race times and energy curves require their own measurements.
- A spare machine and retry constitute a new start.

## Adjacent systems and history

- F-Zero GX's first Ruby Cup race uses a different Mute City layout,
  machine, class and five-race Cup. Its same bounded burst and point
  rules survive those parameter changes.
- Need for Speed Underground uses an independent event reward and
  omits the shared damage/boost reserve and lap-one lock in the
  compared race. A racing family is broader than this exact pattern.
- The 64DD expansion's additional courses and editing tools are
  separate products and not imported into this cartridge scope.

## Normalised genome

| Type | Active gene IDs | Candidate genes or parameters |
| --- | --- | --- |
| Action | ACT-290, ACT-292, ACT-293, ACT-309, ACT-525 | Expert, Jack Cup, Fire Stingray and chosen line |
| System Behaviour | SYS-320, SYS-515, SYS-516, SYS-691, SYS-1040 | grip, rivals, energy and replenishment |
| Constraint | CON-438, CON-689 | three laps and eligibility after lap one |
| Information | INF-205, INF-208, INF-390 | rank, time, points and meter colour |
| Objective | OBJ-226 | first place earns 100 points before the end of the Cup |
| Time | TIM-003 | live clock and field |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `780` (`GAME-0001`–`GAME-0780`).
- Exact genome matches: `GAME-0384` — F-Zero GX.
- Tied near matches: `GAME-0217` — Need for Speed Underground (`10 / 21 = 0.476190`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0384` — F-Zero GX | All 17 genes: direct vehicle and attack control, setup contracts, moving field, ordered laps, live and result displays, shared energy and gated boost, credited opening finish | F-Zero X uses Expert Jack Cup and Figure Eight with six total races. GX uses Novice Ruby Cup and Twist Road with five. Machine, opponent difficulty, course geometry and race count are parameters within this scope. | Exact, `17 / 17 = 1.000000` |
| `GAME-0217` — Need for Speed Underground | Ten shared genes for driving, selecting difficulty and event, field simulation, lap progression and constraints, live and finish displays, and live time | Underground's compared Circuit settles a standalone reward. F-Zero X spends energy that also buffers damage, gates its manual burst by lap, and carries first-course points into the Cup. | Near, `10 / 21 = 0.476190` |

### Preserved research notes

- New genes: none. All 17 are reused.

## Taxonomy impact

- Registry changes: none. The reused definitions cover the observed
  scope without altering their canonical text.
- The two scoped F-Zero genomes match across the eligible Cup
  entry, boost, pit, retirement and credited course result.

## Negative results

- A track-provided dash in the first lap cannot evidence a manual
  boost before the first valid lap boundary.
- A depleted boost meter alone does not establish retirement.
- A 100-point first race does not establish a Cup trophy.
- No release hardware, exact input frame or energy coefficient
  was verified from the two videos.

## Delta summary

## New facts

- [Confirmed | Corroborated | High] Expert Jack Cup starts at
  Mute City: Figure Eight. Three ordered laps and first place
  earn 100 points in a six-event Cup.
- [Confirmed | Corroborated | High] A first-lap dash plate and
  a subsequent reserve-priced manual burst are separately supported.

## New genes

- [Observation | Corroborated | High] None. All seventeen scoped
  genes already occur together in the first-race F-Zero GX packet.

## New combinations

- [Observation | Direct | High] No verified combination is a
  proper subset of the signature.

## Taxonomy changes

- [Observation | Corroborated | High] None.

## New questions

- How much does the original cartridge debit in contact and
  how quickly does it restore energy in different pit paths?
- How much has the Expert field already spread before the
  player gets a legal manual burst? A repeatable cartridge trace
  would separate driver decisions from machine parameters.

## Next recommended game

- [Hypothesis | Limited | Medium] GAME-0782 Monster Train 2, Windows Steam.
- Trace the floor choice in an early battle through combat,
  enemy advance and the pyre or victory result.
- Selection 070 retains the existing mixed-platform order.

## Why this game

- [Observation | Corroborated | High] Lap eligibility, speed and
  the ability to survive contact can be compared on one shared
  reserve. The first result also separates winning a race from
  winning all six races.
