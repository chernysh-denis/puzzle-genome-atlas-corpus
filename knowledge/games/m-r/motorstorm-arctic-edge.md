---
game_id: GAME-0874
slug: motorstorm-arctic-edge
game_title: "MotorStorm: Arctic Edge"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-290
    - ACT-293
    - ACT-308
    - ACT-350
    - ACT-694
    - ACT-695
  system:
    - SYS-320
    - SYS-515
    - SYS-516
    - SYS-1421
    - SYS-1424
    - SYS-2277
  constraint:
    - CON-784
  information:
    - INF-205
    - INF-208
    - INF-491
    - INF-758
  objective:
    - OBJ-257
  time:
    - TIM-003
---

# Game: MotorStorm: Arctic Edge — Snowgod Canyon thermal route

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The race mixes changes in physical grip with a distinct cooling effect
from deep snow. The cooling colour is separate from current heat.

## Analysis scope

- Version / ruleset: English selection of the North American commercial
  PlayStation Portable UMD, UCUS-98743, released September 29, 2009.
  Bigbig Studios developed the game and Sony Computer Entertainment
  America published this release. Target: `PLAT-PLAYSTATION-PORTABLE`.
- Packet: Wreckreation, Free Play, Snowgod Canyon, forward, Standard,
  Medium difficulty, mixed grid, two laps. The observed race contains
  ten entrants. Begin at the course commitment and offered vehicle
  selection. End at the race results and return to Wreckreation.
- Primary decision loop: select the course and vehicle, steer and
  manage speed around rivals, read the ice and snow line, then hold
  or release boost as the engine heats. Enter the deep-snow strip
  when cooling is worth the line change. Recover within the current
  race if needed. Complete both laps and read the classification.
- Success: first place at the classified standalone finish. A lower
  position can still settle this race. No Festival reward or Cup
  credit is needed for this packet.
- Included: live steering and speed control, documented aerial
  orientation, mixed rivals, banked ice, route-surface contact,
  initial boost lock, heat and overheat, deep-snow cooling, cooling
  colour, requested recovery and the two-lap result.
- Excluded: other modes and course directions, Festival advancement,
  other classes' exact heat or grip behaviour, a cold-water example
  on this course, avalanches and bridge-collapse thresholds, wiring
  or button latency, online play, exact physics parameters,
  input timings, save bytes and PS2 rules.
- Direct-play status: no personal PSP session. Reviewed the publisher
  release, the disc identification, the English pages of the European
  PSP booklet, the game director's account, a release-period firsthand
  PSP review and selected muted frames from a recording attributed to
  NTSC PSP. The source binary, hardware and exact control inputs in
  the capture remain unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MAE-001 | The target is the North American PSP UMD released on September 29, 2009, catalogued as UCUS-98743. The recorded setup shows forward, Standard, Medium, mixed and two laps. | Observation | Corroborated | High | P1; D1; W1 at 37:20–37:37. |
| MAE-002 | Steering, acceleration and braking are continuously available when racing. The handbook distinguishes ground steering and air orientation. On the observed banked ice, entrants take different heights and change lines. The director attributes limited grip to the bobsleigh bends. | Observation | Corroborated | High | P2; P3; W1 race clock 00:38.77–00:54.78. |
| MAE-003 | The first ten seconds prohibit boost while racing is underway. After they elapse, held boost temporarily increases speed and heats the engine. Continuing beyond the thermal limit can destroy the vehicle. | Observation | Corroborated | High | P2, P4; W1 race clock 00:06.77 and 00:14.78 show charging then an available gauge. |
| MAE-004 | The same heat indicator changes from orange to blue on the deep-snow line and still carries a nonzero filled extent. The documented surface cooling can extend a boost use. | Observation | Corroborated | High | W1 race clock 00:58.79, 01:00.79, 01:02.79, 01:06.76 and 01:08.80; P2–P4. |
| MAE-005 | A requested track reset restores the vehicle to a nearby accessible course position within the current race. The handbook differentiates a crash recovery from a manual reset when stopped. | Observation | Corroborated | Medium | P2; P4; no deliberate reset input is claimed from W1. |
| MAE-006 | The ten-entrant race runs live through lap 1/2, then lap 2/2. W1 settles first place out of ten and shows a time of 03:26.37 before returning to Wreckreation. | Observation | Corroborated | High | W1 near 39:12 for the lap change and 41:06–41:17 for the result and return; P2; P4. |

## Basic data

- P1: [Sony's North American PSP release announcement](https://sony.mediaroom.com/2009-09-29-Acclaimed-Off-Road-Racing-Franchise-Hits-PSP-Playstation-Portable-as-MotorStorm-Arctic-Edge-Combats-the-Alaskan-Terrain),
  September 29, 2009. Identifies the edition and developer and
  distinguishes multi-route tracks and Arctic hazards.
- D1: [SerialStation's North American UMD metadata](https://www.serialstation.com/discs/09b90759-a9a9-4fad-bd36-0d03656d1b01).
  Identifies the original release as UCUS-98743. It does not identify
  the binary loaded in the attributed recording.
- P2: [English section of the preserved Sony PSP booklet](https://device.report/m/e66c301eca11284934efe55cd16c0a70673ea61344f6d1cc2e8f5a95d9076479).
  European booklet UCES-01250, sections Free Play and Driver's Handbook.
  Covers boost charging, heat, terrain cooling, controls and reset.
  The North American reading is corroborated by W1 and P4 where they
  expose those rules. The OCR does not establish precise button glyphs.
- P3: [Game director Richard Ogden on Arctic terrain and handling](https://www.pocketgamer.com/motorstorm-arctic-edge/talking-brutal-off-road-psp-racing-with-motorstorms-arctic-edges-richard-ogden/).
  The attributed account distinguishes class-dependent grip, low-grip
  banked bends and the inherited cooling effect of deep snow.
- P4: [Brian Dumlao's release-period PSP review](https://worthplaying.com/article/2009/9/30/reviews/68905-psp-review-motorstorm-arctic-edge/).
  Reports the Free Play configuration, ten-second boost lock, blue
  cooling colour and recovery controls.
- W1: [Val's attributed NTSC PSP recording via LongplayArchive](https://www.youtube.com/watch?v=M1AMG9OMPoc&t=2253s).
  Inspected frame samples from about 37:20 through 41:17. Use the
  race clock in the ledger to reproduce the thermal samples. The
  selected vehicle visibly has a yellow tubular frame and four
  knobby wheels. A menu label during preview switching is insufficient
  to certify its exact vehicle model.
- Family: `FAM-010`. Rival pace and elapsed time continue while the
  player's available thermal margin changes with input and contact.

## Mechanical decomposition

### Action Genes

- `ACT-293` and `ACT-694` — Select Snowgod Canyon and its shown race
  setup, then confirm an offered class and vehicle. MAE-001.
- `ACT-290` — Use steering, throttle and braking on the live course.
  `ACT-308` describes the separately documented air-orientation inputs.
  MAE-002.
- `ACT-695` — Hold and release boost according to current heat after
  readiness. MAE-003–MAE-004.
- `ACT-350` — Request available recovery in the current race.
  MAE-005.

### System Behaviour Genes

- `SYS-320` — Integrate vehicle momentum, grounding, grip and contact.
  The changing ascent on the ice bank is distinct from thermal
  cooling in deeper snow. MAE-002–MAE-004.
- `SYS-515` — Run the selected medium-difficulty rival field while the
  player's vehicle remains controllable. MAE-001 and MAE-006.
- `SYS-1421` — Convert accepted held boost into higher speed and
  accumulating heat, with an overheat consequence. `SYS-2277` adds
  the independent terrain-cooling contribution while contact is
  eligible. No sampled button stream or exact rate is inferred.
  MAE-003–MAE-004.
- `SYS-1424` — A permitted track-reset request returns the vehicle
  locally. It does not require a restart of the event. MAE-005.
- `SYS-516` — Admit ordered lap progression and classify the
  race after the second circuit. The footage does not expose
  internal checkpoint shapes. MAE-006.
- Resolution order: setup and vehicle commitment, grid start,
  simultaneous driving/rival/clock state, warm-up expiry, input
  and terrain/heat interaction, second completed circuit,
  classification and return. MAE-001–MAE-006.

### Constraint Genes

- `CON-784` — Boost remains unavailable for the first ten seconds
  after driving begins. This gate is separate from the grid
  countdown and destructive heat. MAE-003.
- Scarce resource: space and time to use boost before overheating.
  The segmented display tracks heat, not a supply of fuel.

### Information Genes

- `INF-205` — Live place, lap and elapsed time accompany nearby
  rivals. `INF-208` — The classified result exposes place and time.
  MAE-006.
- `INF-491` — Initial charging and developing danger are readable.
  `INF-758` — A blue change in the gauge shows the distinct cooling
  condition while its extent still represents heat. MAE-003–MAE-004.
- Exact grip, heat, thresholds and future position remain unknown
  from the display.

### Objective Genes

- `OBJ-257` — Finish first in this standalone race after two laps. A
  lower classification settles the event without winning and no
  career reward is required. W1 finishes 1/10 in 03:26.37. MAE-006.

### Time Genes

- `TIM-003` — Physics, the competing vehicles and the clock continue
  while vehicle input is available. The brief boost lock is not a
  turn boundary. MAE-002–MAE-006.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| Free Play course list and vehicle picker | Select Snowgod Canyon forward, Standard, Medium, Mixed, two laps | The loading card and grid show the named two-lap race. | MAE-001 |
| Racing at 00:06.77 after the start | Continue driving while the boost field displays a charging count of four | Place and time update before boost is legal. By 00:14.78 the meter is available. | MAE-003 |
| Approaching banked ice around 00:38.77 | Enter the turn and adjust the racing line | Vehicles can take different heights on the bank and rejoin ahead. | MAE-002 |
| Heat gauge orange at 00:58.79 with place 5/10 | Move along the deep-snow line | At 01:00.79 the gauge is blue and still partly filled. It is blue in further frames before returning to warm colours off this line. | MAE-004 |
| The vehicle is crashed or stationary for manual recovery | Request the documented reset | Driving control returns at a nearby accessible position in the same race. This is a documented command, not a timed input captured in W1. | MAE-005 |
| The HUD has advanced to lap 2/2 | Cross the finish and open results | W1 shows 1/10 and 03:26.37, then returns to Wreckreation. | MAE-006 |

## Strategic and experiential structure

Boost can close a gap, but pinning it also runs the engine toward
the destructive threshold. The deep-snow line gives an alternative
to simply waiting for passive cooling. It lies on a different
contact surface, so the driver still has to manage the vehicle and
nearby rivals. The visible cooling state allows a live decision
without assuming a universal fastest line or exact heat rate.

## Replay and variation

Repeat the same track and vehicle with the same event settings and
compare the gauge as the deep-snow line is entered versus passed
alongside. The attributed recording samples different in-race
positions and provides no controlled comparison for lap-time
savings, identical input or an exact cooling coefficient.

## Adjacent systems and history

The game director describes deep-snow cooling as carrying forward a
thermal rule from Pacific Rift. The booklet also identifies cold
water as compatible. W1 verifies the snow case in this packet.
Festival rankings, offline variants and environmental avalanche or
ice-bridge triggers remain outside its selected race.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-290`, `ACT-293`, `ACT-308`, `ACT-350`, `ACT-694`, `ACT-695` | Vehicle, steering, race commitment, orientation, reset and boost |
| System Behaviour | `SYS-320`, `SYS-515`, `SYS-516`, `SYS-1421`, `SYS-1424`, `SYS-2277` | Terrain contact, field, laps, heat, recovery and contact cooling |
| Constraint | `CON-784` | First ten seconds of the race |
| Information | `INF-205`, `INF-208`, `INF-491`, `INF-758` | Timing, classification, heat and cooling colour |
| Objective | `OBJ-257` | First place at standalone finish |
| Time | `TIM-003` | Live driving and thermal state |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `873` (`GAME-0001`–`GAME-0873`).
- Exact genome matches: none.
- Tied near matches: `GAME-0507` — MotorStorm (`16 / 32 = 0.500000`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0507` — MotorStorm | `ACT-290`, `ACT-293`, `ACT-308`, `ACT-350`, `ACT-694`, `ACT-695`, `CON-784`, `INF-205`, `INF-208`, `INF-491`, `SYS-1421`, `SYS-1424`, `SYS-320`, `SYS-515`, `SYS-516`, `TIM-003` | Both couple local course choice and live rivals with destructive heat, an opening boost lock and a recovery action. The PS3 Grizzly packet uses dry and muddy alternatives and retains a Festival medal and respect. The PSP packet uses the deep-snow cooling line with its separate gauge colour and settles a standalone win. | Near, `0.500000` |

## Taxonomy impact

[Taxonomy Change 613](../../../research/taxonomy-changes/TAXONOMY_CHANGE_613.md)
adds the surface contribution and its visible condition. Seventeen
prior genes transfer.

## Delta summary

Thermal state changes with the ground contacted as well as the
player's boost timing. This changes the decision at a snow edge
without changing the requirement to complete two laps against the
mixed field.

## New facts

- MAE-003 separates driving availability from boost readiness in
  the opening ten seconds.
- MAE-004 distinguishes current heat from the visible cooling
  condition on the same gauge.
- MAE-006 shows that the local race settles first place and time
  without a Festival progression step.

## New genes

- `SYS-2277`, `INF-758`.

## New combinations

- None. No verified combination is a proper subset of this genome.

## Taxonomy changes

- Two additions and seventeen reuses. See
  [Taxonomy Change 613](../../../research/taxonomy-changes/TAXONOMY_CHANGE_613.md).

## Negative results

- Blue does not require zero engine heat. Snow appearance alone
  also does not demonstrate that a surface is eligible.
- No direct measurement of the effect of constant boost under
  equal controlled conditions, separate coefficients for ice and
  snow, or loadout effects on those coefficients.
- No exact recovery placement, time penalty, heat reset or
  immunity assumption from the documented command.
- No exact build revision or original-device performance
  established from the recording.

## Follow-up

Compare fixed-input repetitions across the same snow edge to
isolate how long terrain cooling remains eligible. Test post-crash
recovery timing separately from manual stopped recovery.

## Next recommended game

`GAME-0875` — Arranger: A Role-Puzzling Adventure, commercial iPhone
App Store release. Trace a row or column shift and credited delivery.
