---
game_id: GAME-0813
slug: excitebike-64
game_title: Excitebike 64
analysis_status: reviewed
reviewed: 2026-12-02
combination_ids: []
gene_ids:
  action:
    - ACT-290
    - ACT-308
    - ACT-739
  system:
    - SYS-320
    - SYS-515
    - SYS-516
    - SYS-1564
    - SYS-2176
  constraint: []
  information:
    - INF-205
    - INF-206
    - INF-208
    - INF-702
  objective:
    - OBJ-226
  time:
    - TIM-003
---

# Game: Excitebike 64 — Kyoto launch, landing and first race classification

## Analysis scope

- Version / ruleset: original North American commercial Nintendo 64 Game
  Pak NUS-NMXE-USA, 2000. Season, Novice, Bronze Round, Kyoto, Japan,
  the first event. Jim Rivers is the rider in the main witness.
  Use the default control names from the US booklet. Cartridge
  revisions, controller configurations and capture adapters are not
  identifiable from the race recordings.
- Entry and exit: begin at the Kyoto card listing three laps, then
  follow the grid, launch, first lap and classification of this one
  race. Inspect the opening lap at higher temporal resolution.
  Stop at Race Results before selecting Mountain Quarry.
- Primary decision loop: steer out of the stationary grid after the
  start signal, set an approach speed and line for each dirt rise,
  then adjust the bike's pitch before contact. Aim for the descending
  face to carry speed into the next bend. Choose when to hold and
  release turbo using the temperature gauge and rehearse this choice
  through the same bends and jumps as the other five riders.
- Completion: after three laps the game classifies the field. First
  place awards five points for the Bronze Round. Lower positions are
  still valid results and award fewer or zero points. One race does
  not settle the round. A poorly judged bump or contact can interrupt
  pace without ending the race. No native numerical tolerance is claimed.
- Included: event briefing, countdown and shared track, ground steering
  and braking, thermo-limited boost, ramp approach and aerial pitch,
  contact side and pace retention, live HUD and a classified result.
- Excluded: any launch exploit or special boost window at the grid,
  exact heat and contact formulas, rider attribute comparisons,
  deliberate knockdowns and their effects on heat, stunts, stored
  ghosts, later events and the consequences of winning the whole round.
  No Wii U, Switch subscription, iQue or kiosk rules are assumed.
- Direct-play status: no own console or cartridge session. Publisher
  booklet and track guidance were checked against attributed visual
  recordings. Only silent background frames were reviewed. No input
  log, cartridge dump or internal state inspection was available.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| EB64-001 | The 2000 NUS-NMXE-USA commercial ruleset begins Bronze with Kyoto, a three-lap indoor race with six riders. | Observation | Corroborated | High | P1, P2, P3, W1, W2, W3 |
| EB64-002 | The field is stationary through the countdown and accelerates after the start signal. Ground steering, gas, brake and drift remain usable in the live race. | Observation | Corroborated | High | P1, W1, W2, W3 |
| EB64-003 | The approach sets the flight path. Up or down changes pitch before contact. Landing on the descending face carries speed more effectively than landing on an uphill face. | Observation | Corroborated | High | P1, P3, W1, W2, W3 |
| EB64-004 | Turbo is a held speed request limited by engine heat. The gauge varies while speed is shown separately. Heat can cool and overheat temporarily removes turbo and costs pace. | Observation | Corroborated | High | P1, W1, W2, W4, W5 |
| EB64-005 | The HUD exposes rank, local rivals, circuit map, race and lap clocks, and changes at the first lap boundary while the event continues. | Observation | Corroborated | High | W1, W2, W3 |
| EB64-006 | Classified place awards round points. The Novice witness finishes first in 1:22.60, receives five points and leaves four other Bronze races unresolved. | Observation | Corroborated | High | P1, W1, W2 |
| EB64-007 | A bad line or surface contact can cost pace during a lap. The observed rider returns to the line and continues the same race. | Observation | Corroborated | Medium | P3, W1, W3 |

## Basic data

- Development: Left Field Productions. Publisher: Nintendo.
- Analysis platform: `PLAT-NINTENDO-64`, US commercial cartridge.
- Families: physics and object manipulation (`FAM-007`), real-time
  system pressure (`FAM-010`).

### Sources and limits

- P1 — [Nintendo's US N64 instruction booklet](https://www.nintendo.com/eu/media/downloads/games_8/emanuals/nintendo_8/Manual_Nintendo64_Excitebike64_EN.pdf).
  Cover code U/NUS-NMXE-USA, copyright 2000. The controls spread
  identifies A for throttle, B for braking, R for slide, Z or L for
  turbo, and vertical stick directions for landing angle. The Season
  section lists five timed-lap events per round and the rank-to-points
  table. This is the US booklet despite the European hosting path.
- P2 — [Nintendo's original release identification](https://www.nintendo.com/en-ca/whatsnew/nintendo-switch-online-expansion-pack-excitebike-64-is-now-available/).
  Identifies the original Nintendo 64 release as a 2000 product.
  The later subscription packet does not define this analysis.
- P3 — [Nintendo Power, volume 132, May 2000](https://www.lolsuite.org/npower/Nintendo%20Power%20Issue%20132%20%28May%202000%29.pdf).
  The publisher's Bronze coverage explains speed carried by landing
  on the descending face instead of the front of the next mound.
  The rest of the feature demonstrates that maximum airtime is
  not the fastest line. It supplies neither coefficients nor an
  internal terrain classification.
- W1 — [David Plays, Novice Bronze Round](https://www.youtube.com/watch?v=fcr5FKv9tdU&t=64s).
  At 1:04–1:08 the card shows Kyoto and three laps. At 1:12–1:20 the grid
  and go signal transition into live acceleration. At 1:31–1:35 the
  blue rider leaves a rise, crosses the crest above the dirt and
  continues into the next turn. At 1:44–1:48 the lap clock restarts
  while the race clock continues and the position reaches first.
  At 2:31–2:35 the blue rider runs wide beyond the inside line,
  turns back and continues with a slower live reading. The exact
  trigger of that speed change cannot be isolated. At 2:41–3:01
  first place, initials entry and the race points table appear.
- W2 — [LongplayArchive, NTSC release](https://www.youtube.com/watch?v=yIs7NDioRio&t=59s),
  April 9, 2024. At 0:59–1:32 the Kyoto grid, bumps, slope contact
  and first lap are visible. At 2:22–2:30 the winner is Ricky Stern
  and his five points appear. The different rider and race time
  are corroboration of the rule, not a second Jim Rivers sample.
  At 1:09:18 the original tutorial introduces turbo for short
  approach distance. At 1:09:48–1:09:50 it distinguishes a jump
  approached more slowly from those needing turbo.
- W3 — [actual Nintendo 64 capture, Pro Bronze Round](https://www.youtube.com/watch?v=EZCuL5SaBJs&t=41s).
  The Pro selection appears at 0:22, the Kyoto card at 0:42,
  the stationary grid at 0:48–0:52 and the jumped ridges and
  left turn at 0:56–1:12. The same gauges and lap restart appear
  around 1:18–1:20. This different difficulty confirms the
  track and state transitions, not equivalent opponent pace.
- W4 — [GreenFlag's firsthand Nintendo 64 walkthrough](https://gamefaqs.gamespot.com/n64/197253-excitebike-64/faqs/8375),
  Riding Lessons and Bronze Round. Reports the separate turbo input,
  the heat limit and the use of crest timing and downslope contact.
- W5 — [Silverwings21's cartridge and manual account](https://www.youtube.com/watch?v=eIW0rZRgvlg).
  The player's written description reports the temporary slowdown
  and cooling requirement when turbo overheats. The recorded
  Kyoto witnesses show changing gauge levels. A deliberate
  overheat run and the exact return condition were not measured.

## Mechanical decomposition

### Action Genes

- `ACT-290` — Steer, accelerate, brake and take the inside line
  around each dirt corner. EB64-002.
- `ACT-308` — Adjust the bike's fore-aft angle once airborne
  to approach the downslope. EB64-003.
- `ACT-739` — Hold turbo on the approach and release it so heat
  can come down. EB64-004.

### System Behaviour Genes

- `SYS-320` — Integrate steering, traction, acceleration and contact
  as the bike bounds across the track. EB64-002, EB64-007.
- `SYS-515` — Five computer riders move along the same course and
  compete for changed positions in real time. Novice and Pro reports
  are separate difficulty contexts. EB64-001, EB64-005.
- `SYS-516` — Count progress through Kyoto and settle the finish
  after the required third lap. Internal checkpoint geometry is
  not reconstructed. EB64-005, EB64-006.
- `SYS-1564` — Thermal turbo can raise engine temperature and
  cross a temporary lockout. The heat limit differs from a finite
  stored charge spent at activation. EB64-004.
- `SYS-2176` — Approach speed affects which face the bike reaches.
  Align the descending bike with the contact surface. The reverse
  slope can carry more pace to the next obstacle than striking an
  ascending face. EB64-003, EB64-007.

### Constraint Genes

No independent constraint is asserted beyond the heat and race systems
above. No checkpoint-skipping predicate or special grid exploit is inferred.

### Information Genes

- `INF-205` — Read the map, nearby riders, place and lap clocks
  while choosing the next line. EB64-005.
- `INF-206` — The Kyoto event card presents location, ordered event
  list, three laps and the round's overall place requirement before
  the start. EB64-001.
- `INF-208` — Race Results exposes the field, elapsed times and
  the points awarded to each place. EB64-006.
- `INF-702` — Read the TEMP arc beside the changing numerical
  speed rather than treating increased speed as available boost.
  EB64-004, EB64-005.

### Objective Genes

- `OBJ-226` — Finish Kyoto ahead of the rival field and carry
  the credited points into the unfinished Bronze Round. EB64-006.

### Time Genes

- `TIM-003` — Other riders and the race clock still advance while
  the player prepares another jump. EB64-002, EB64-005.

## Reproducible transitions

| Current state | Operation | Next state or check | Evidence |
| --- | --- | --- | --- |
| Kyoto is selected in Bronze. | Read the three-lap event card and start. | The camera moves to the grid and all six bikes wait for the signal. | EB64-001, W1 1:04–1:16 |
| The bikes are stationary. | Accelerate at the start, then set the line before the rise. | The speed display rises above zero and the field spreads onto the same track. | EB64-002, W1 1:16–1:24 |
| The first lap still runs down the indoor straight. | Set the speed at the rise and adjust pitch over the crest. | The blue rider becomes airborne, lands and steers into the next bend. Approaching an ascent rather than reaching a downslope can cost speed. | EB64-003, P3, W1 1:31–1:36 |
| The bike is ready for more acceleration. | Request turbo, then back off when heat or the next obstacle calls for less speed. | The readouts expose current heat and current speed independently. Overheating would temporarily reduce speed. The exact threshold was outside the observed runs. | EB64-004, W1 1:31–1:40, W2 tutorial, W5 |
| Jim Rivers crosses at the end of the first lap. | Stay on the course and continue. | The next lap clock starts while the race clock and place continue. | EB64-005, W1 1:44–1:50 |
| Third lap is complete. | Continue from the first-place notice and confirm initials if prompted. | Race Results lists Jim Rivers first, at 1:22.60 and +5 points. Mountain Quarry has not started. | EB64-006, W1 2:41–3:01 |

## Strategic and experiential structure

The largest jump is not necessarily the fastest path. More entry speed
can clear the rise, but overshooting an available landing face can add
time in the air and leave a worse line into the next corner. A controlled
descent keeps momentum and ground steering available. Turbo is useful
when the bike needs pace more than cooling. The gauge makes this a
different decision from choosing a faster line through the rivals.

## Replay and variation

The Novice and attributed Pro captures repeat the Kyoto course and three
lap rule while showing different riders, speeds and racing lines. Rider
ratings are disclosed before selection, but no numeric coefficient is
carried between the replays. The observed finish and temperatures are
witness-specific. The original hills and race timing do not depend on
the recording's prior listed best lap.

## Adjacent systems and history

Four further races settle the Bronze total. Later tracks, multiplayer,
terrain shortcuts, the stunts mode, track editing and the bundled
earlier Excitebike are separate rulesets. The tutorial examples are
evidence for the controls and contact method only.

## Normalised genome

| Type | Genes |
| --- | --- |
| Action | `ACT-290`, `ACT-308`, `ACT-739` |
| System behaviour | `SYS-320`, `SYS-515`, `SYS-516`, `SYS-1564`, `SYS-2176` |
| Constraint | None scoped independently |
| Information | `INF-205`, `INF-206`, `INF-208`, `INF-702` |
| Objective | `OBJ-226` |
| Time | `TIM-003` |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `812` (`GAME-0001`–`GAME-0812`).
- Exact genome matches: none.
- Tied near matches: `GAME-0542` — Excite Truck (`11 / 25 = 0.440000`).
- Supported combination subsets: none.
- Scan date: 2026-12-02.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0542` — Excite Truck | `ACT-290`, `ACT-308`, `ACT-739`, `INF-205`, `INF-206`, `INF-208`, `SYS-320`, `SYS-515`, `SYS-516`, `SYS-1564`, `TIM-003`. Both manage heat and attitude while racing a moving rival field. | Excitebike uses the slope beneath two wheels to carry race pace and takes the finishing points into Bronze. Excite Truck separately credits a qualified takeoff and aligned four-wheel landing with a burst, and judges the event against a stunt-star threshold. | Near, `11 / 25 = 0.440000` |

## Taxonomy impact

- Reuse twelve definitions and add two. Record a slope-sensitive
  landing result and the speed-versus-temperature display. No
  existing definition or combination changes.

## Delta summary

## New facts

- [Observation | Corroborated | High] The rider adjusts pitch in the air.
  The approach determines which face is reached and the face affects
  the pace carried beyond contact.
- [Observation | Corroborated | High] Temperature and speed are
  separate live readings. First place in Kyoto contributes five
  points toward a round that remains unfinished.

## New genes

- `SYS-2176` and `INF-702`.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_553` records
  slope-sensitive pace retention and the separate speed and heat readouts.

## Negative results

- [Observation | Limited | High] No special start boost, precise heat
  coefficient, crash threshold or internal checkpoint route was measured.
- [Observation | Limited | High] One race's score is not evidence of
  winning the round or unlocking a subsequent event.

## Follow-up

- Continue with [Selection 074](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_074.md)
  and its first unit, Overboard! on iOS.
