---
game_id: GAME-0826
slug: uniracers
game_title: Uniracers
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-290
    - ACT-308
    - ACT-828
  system:
    - SYS-515
    - SYS-2197
  constraint: []
  information:
    - INF-205
    - INF-208
    - INF-713
  objective:
    - OBJ-405
  time:
    - TIM-003
---

# Game: Uniracers

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: the English commercial North American Super NES
  Game Pak SNS-4L-USA, released in 1994 by Nintendo. The US booklet and
  labelled cartridge distinguish it from PAL *Unirally*. The matching
  captures have North American presentation. Their running cartridge
  revision and capture setup are not independently verified.
- Structured analysis target: PLAT-SUPER-NINTENDO. Use the ordinary
  controller and the 1P Crawler tour at Bronze, on Dragster against
  Bronson. Dragster is a point-to-point Race.
- Entry: begin with the selected Dragster race briefing, accept Race
  and follow the stationary start through the go cue. Use a racer whose
  Bronze Dragster result has yet to be marked complete.
- Primary decision loop: apply the direction of travel to drive along
  the straight. Jump from the surface, choose whether there is time for
  a twist or a full roll and return the wheel to the track. A successful
  stunt gives pace for the next straight segment. Read the rival position,
  chevrons and intermediate time gap to decide when to try another jump.
  A bad contact can wipe out instead of granting the stunt gain.
- Exit: the player finishes ahead of Bronson. Observe the elapsed
  result on Dragster Complete and the check beside Dragster when the
  track menu returns. Stop before entering Zoom Zoo or another event.
- Included: ordinary ground drive and brake, player-triggered jump,
  referenced twist and roll, landing or wipeout distinction, direct
  stunt-driven speed, live rival and race indicators, finish order and
  the scoped completion marker.
- Excluded: alternate start techniques and input exploits, unknown
  coefficients or contact-angle thresholds, other courses, circuit
  lap logic, Stunt scoring, Silver and Gold progression, other modes,
  persistent memory inspection, the PAL edition and prototypes.
- Potential scoped modules: two-way course changes, the Bowl stunt
  score target and the last tour's hazards.
- Direct-play status: no own cartridge, emulation, input trace or
  save inspection. Silent background frames from two Bronze Dragster
  captures corroborate the visible transitions. Nintendo's US
  booklet supplies the control and landing rules; the footage does
  not independently identify the controller inputs or binary.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `UR-001` | Nintendo's 1994 English North American commercial cartridge is SNS-4L-USA. The PAL product has a separate name and serial. | Observation | Corroborated | High | P1 cover, S1 cartridge scans. Cartridge revision parity for the recordings is unverified. |
| `UR-002` | 1P Crawler Bronze Dragster starts a finite point-to-point Race against computer-controlled Bronson. The go cue releases the timed run. | Observation | Corroborated | High | P1 pp. 8–9, 17, 27–28; W1 0:22–0:32; W2 0:34–0:45. S2 shows a separate Silver selection on the same route. |
| `UR-003` | Direction drives the unicycle on the track, Y brakes on the ground and B jumps. Holding A with a horizontal direction commands a twist. Holding the travel-appropriate shoulder button while airborne can perform a roll. | Observation | Corroborated | High | P1 pp. 10–14; W1 0:33–0:39, 0:45–0:51 support the distinct visible manoeuvres. The inputs themselves come from the booklet. |
| `UR-004` | Stunts contribute speed when landed. A greater stunt can yield a stronger boost. Landing on the wheel carries the successful action into riding; failure to land on it can yield Wipeout and forfeit the gain. | Observation | Corroborated | High | P1 pp. 9, 12–14, 34–35; W1 running advice at 0:33–0:34 and repeated rolls at 0:45–0:51; W2 advice at 0:46–0:59. Unsuccessful contact is documented rather than isolated in the clips. |
| `UR-005` | The Race display shows time, a directional lead cue and an intermediate gap. Named trick text can appear around the completion of the airborne motion, at or before wheel contact. | Observation | Corroborated | High | P1 pp. 8, 30–31; W1 0:32–0:36, 0:44–0:49; W2 0:46, 0:58–0:59. No animation duration is asserted. |
| `UR-006` | First crossing is the win condition. Two Bronze runs report Winner with player times 26.31 and 27.66 seconds, then show the same time on Dragster Complete and a check beside Dragster on return. | Observation | Corroborated | High | P1 Race and record sections; W1 0:56–1:09; W2 1:11–1:21. No power-cycle or losing-result persistence was tested. |

## Basic data

- Origin: DMA Design and Nintendo.
- Puzzle families: FAM-007, physics and object manipulation, for
  takeoff, aerial attitude, contact and pace. FAM-010, real-time
  system pressure, for executing those decisions while Bronson moves.
- P1: [Nintendo's North American instruction booklet](https://www.videogamemanual.com/snes/Uniracers%20%28USA%29.pdf).
  Cover, control and stunt pages, Race and record sections.
- S1: [SNES Central cartridge and packaging archive](https://snescentral.com/article.php?id=0172).
  The US label and the documented PAL label are distinct.
- W1: [Recorded Bronze Dragster run with Ken](https://www.youtube.com/watch?v=El41KZL3WJQ&t=22s).
  Silent frames, 0:22–1:09, with subsecond samples around 0:33–0:52.
- W2: [Independent Bronze Dragster run by VICIOGAME](https://www.youtube.com/watch?v=W1o8XNJPSmI&t=34s).
  Silent frames, 0:34–1:21.
- S2: [FlyHec's USA/NTSC Dragster recording and submission](https://www.speedrun.com/uniracers/runs/yv1gwj4y).
  Corroborates labels and course form with a clearly shown Silver
  selection. Its rival and time are outside the analysed Bronze event.
- Claim IDs: `UR-001`–`UR-006`.

## Mechanical decomposition

### Action Genes

- `ACT-290` directly drives the selected unicycle on the shared straight.
  Horizontal direction and ground braking change its motion. `UR-003`.
- `ACT-308` jumps from supported track on command. A jump can occur
  before any trick input. `UR-003`.
- `ACT-828` chooses a controllable aerial twist or roll and qualifies
  its direct speed benefit with a successful landing. The decision is
  whether the rotation fits the current air interval. `UR-003`, `UR-004`.

### System Behaviour Genes

- `SYS-515` runs the computer-controlled racing rival independently on
  the shared track. Bronze selects the scoped opponent. The booklet
  distinguishes the tiers and the other-tier S2 recording corroborates
  the opponent selection boundary. Exact rival policy is unknown.
  `UR-002`.
- `SYS-2197` branches on the first contact pose. The successful
  wheel-first case carries a completed trick into faster riding. A
  misoriented landing can produce Wipeout and no stunt gain.
  `UR-004`.

### Constraint Genes

- Contact is part of the trick outcome. No separate score-specific
  release condition, lap-validation chain or conservation rule is
  established for this point-to-point packet.

### Information Genes

- `INF-205` exposes current race time, visible rival, chevron direction
  and an intermediate time gap. There is no numeric speedometer
  required for the scoped decision. `UR-005`.
- `INF-713` shows a name for a recognised airborne move as the
  unicycle finishes it. A visible label and the actual wheel contact
  communicate different steps. `UR-005`.
- `INF-208` presents the classified finish and individual time, then
  the player's Dragster Complete result and track completion marker.
  `UR-006`.

### Objective Genes

- `OBJ-405` beat the current rival to the end of the selected sprint
  and register its track completion at the current tour tier. One
  accepted track falls short of settling the entire tour. `UR-006`.

### Time Genes

- `TIM-003` keeps the opponent, clock, airborne motion and approaching
  contact live while the player chooses and completes each manoeuvre.
  `UR-002`–`UR-005`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Crawler Bronze briefing shows Dragster and Bronson | Select Race and wait for the go cue | Both start from the same strip and the run timer advances | Exact event boundary | `UR-002` |
| Unicycle supported on the flat track | Jump | The unicycle moves above the track while the rival can keep riding | Ground launch is a distinct choice | `UR-003` |
| Space remains before contact | Perform a twist or roll | The unicycle changes attitude and the matching trick name can appear | The player chooses an airborne move | `UR-003`, `UR-005` |
| Completed roll before touchdown | Return the wheel to the track | In W1 the wheel meets the strip and sustained travel leads to another jump. The booklet explains the speed reward | Aerial movement converts to pace through landing | `UR-004` |
| Wrong attitude at touchdown | Contact without the wheel ready | The booklet documents Wipeout instead of a successful stunt landing | A late or incomplete rotation risks forfeiting the gain | `UR-004` |
| Near the end of the straight ahead of Bronson | Pass the finish and view the result | Winner, elapsed time, then Dragster Complete and a tick by Dragster | Local race win and retained track result | `UR-006` |

## Strategic and experiential structure

A long straight leaves repeated short windows for a stunt. A plain
jump gives less information and fewer decisions than deliberately
returning the wheel after a named move. Rotating longer risks running
out of height, so recognising one fast trick can be a better next action
than trying to chain several. The split and chevron help the player
judge how much relative pace the repeated jumps are yielding.

## Replay and variation

- Fixed: North American rules, 1P, Crawler, Bronze, Dragster and Bronson.
- Variable: chosen player colour, timing of moves and race time.
- Two wins are observed. Exact movement, collision, timing and reward
  coefficients remain unmeasured. The booklet documents an overall
  time-out, which neither observed sprint reaches.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-290`, `ACT-308`, `ACT-828` | direct drive, jump, trick |
| System | `SYS-515`, `SYS-2197` | rival, contact attitude, speed outcome |
| Information | `INF-205`, `INF-208`, `INF-713` | gap and clock, retained result, trick name |
| Objective | `OBJ-405` | finish order, track, tier |
| Time | `TIM-003` | live rival and contact interval |
| Constraint | — | contact condition is included with system resolution |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `825` (`GAME-0001`–`GAME-0825`).
- Exact genome matches: none.
- Tied near matches: `GAME-0813` — Excitebike 64 (`6 / 18 = 0.333333`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0813` — Excitebike 64 | `ACT-290`, `ACT-308`, `SYS-515`, `INF-205`, `INF-208`, `TIM-003`: live direct driving and air control against automated rivals with a classified result. | Excitebike 64 reads dirt rises and alignment, manages turbo heat and awards points for the opening circuit. Uniracers uses recognised rotations and viable wheel contact to build speed on a flat point-to-point sprint, then registers a track pass. | Near, `0.333333` |

## Taxonomy impact

Seven definitions are reused. The scoped additions separate a
wheel-first landing resolution from an explicit aerial command, a
named in-flight cue from an overall race HUD and an individual track
pass from cumulative tour scoring. See
[TAXONOMY_CHANGE_566](../../../research/taxonomy-changes/TAXONOMY_CHANGE_566.md).

## Adjacent systems and history

The North American booklet distinguishes Race, Circuit and Stunt
events. The latter two change the local victory condition and require
their own evidence rather than expanding this sprint.

## Delta summary

One North American SNES game and one Bronze Dragster Race. Ten genes,
three new definitions and two existing family memberships.

## New facts

- Repeated successful jump-and-roll landings can improve sprint pace.
- The finish and the post-race menu preserve a single Bronze
  track result distinct from finishing the Crawler tour.

## New genes

- `SYS-2197`, `INF-713` and `OBJ-405`.

## New combinations

- None. Every verified combination was checked against the signature.

## Taxonomy changes

- Three new definitions. Existing definitions and signatures are retained.

## Negative results

- No exact speed, orientation tolerance, verified capture binary,
  driven-input log, rival algorithm, tied finish or power-cycle state
  is established.
- Results from the Silver trace are not assigned to Bronze.

## Follow-up

A different scoped route could distinguish danger-marked track
segments and direction changes from the ordinary Dragster straight.
