---
game_id: GAME-0851
slug: virtua-racing
game_title: "Virtua Racing"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-290
    - ACT-609
  system:
    - SYS-320
    - SYS-1204
    - SYS-2242
  constraint:
    - CON-068
  information:
    - INF-204
    - INF-205
    - INF-739
  objective:
    - OBJ-415
  time:
    - TIM-003
---

# Game: Virtua Racing

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: original 1992 English-language SEGA Model 1
  arcade game, one solo Big Forest (Beginner) opening lap. Reconstruct
  the pit-start trace with a displayed initial 65 on the remaining
  clock and 16 competitors including the player. The recording does
  not establish the operator difficulty, firmware or exact PCB.
- Structured target: PLAT-ARCADE-CABINET. A Twin manual documents the
  original controls and operator settings. The Model 1 image traces
  document the first lap, without assuming that all cabinets or modes
  use the same total lap count.
- Entry: Big Forest is selected on a solo credit. Begin at the
  observed pit countdown with Lap 1 at zero elapsed time. Course
  selection and the pit-start choice are entry context.
- Primary decision loop: steer and regulate speed among the other
  cars. Read the route, place, speed and two clocks. Drive under
  the marked checkpoints with time remaining, then cross the start
  line after one circuit to record the lap and enter Lap 2.
- Positive terminal: the first completed lap time is shown as
  BEST LAP and the next lap clock runs. Stop on the continuing
  straight before the first new checkpoint. Timer expiry is the
  negative branch of the arcade rules. The timing at the
  displayed zero and exact checkpoint boundary remains untested.
- Included: live vehicle control and contact, rival presence
  and position, optional fixed viewpoint changes, marked
  checkpoint-time additions and the first lap handoff.
- Excluded: final race placing and podium, later laps and records,
  alternate courses, competition over linked seats, broader pit
  service rules, force-feedback calibration, exact transmission
  thresholds, region and revision parity, all home ports.
- Potential scoped modules: verify the timeout boundary under a
  documented PCB and operator configuration. Compare live
  configurations across cabinet variants without changing the
  first-lap evidence.
- Direct-play status: no personal cabinet or emulator run, board
  identification, ROM verification or input telemetry. Two arcade
  recordings were inspected in silent background frames. One
  identifies MAME and reports that its steering was digital.
  The other does not establish whether it used a physical board.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `VR-001` | SEGA commercially released Virtua Racing on Model 1 in 1992. Twin controls include steering, accelerator, brake, gear inputs and four viewpoint buttons. Cabinet operation settings are distinct from selecting the beginner course. | Observation | Corroborated | High | P1, P2, P3, W1 1:12–1:24. |
| `VR-002` | The Big Forest pit-start clip shows Lap 1 at zero and TIME 65. After launch, the countdown decreases while speed, position and elapsed lap time change. | Observation | Corroborated | High | W1 1:19–1:38, W2 1:08–1:30. |
| `VR-003` | Passing the first C.P. yields an increase from sampled TIME 50 to 60 and the EXTEND TIME cue. The second C.P. again adds to the running allowance, with displayed samples of 49 and 58. The two passages yield different resulting remainders. | Observation | Corroborated | High | W1 1:39–1:42 and 1:51–1:55, W2 1:30–1:49. |
| `VR-004` | At the return to START, the first-lap time is credited at 41.03 seconds in W1. The display changes to Lap 2 with its own near-zero elapsed time. The increased race remainder and continuing place persist into the next lap. | Observation | Corroborated | High | W1 2:08–2:14, W2 1:56–2:04. |
| `VR-005` | Current road geometry, speed, gear, position and the minimap support live line changes among rivals. The same race continues when the viewpoint switches. | Observation | Corroborated | High | P2 input test, W1 1:29–2:09, 2:53–3:43, W2 2:04–2:14. |
| `VR-006` | Positive remaining time is required to continue the ordinary checkpoint drive. The recordings reviewed for this lap pass each checkpoint in time. Exact expiry ordering and all cabinet-equivalence claims remain outside the evidence. | Observation | Limited | Medium | W1 1:39–2:10, W2 1:30–2:04, P4 bounded home-edition corroboration. |

## Basic data

- Release / origin: SEGA AM2, original commercial 1992 arcade release.
  SEGA's timeline lists August 1992.
- Platform or physical form: SEGA Model 1, original English arcade
  presentation. The documented control layout is Twin. No exact
  hardware revision is assigned to the frame recordings.
- Puzzle families: FAM-007 for contact and steering of a moving
  vehicle and FAM-010 for acting against a live, renewable deadline.
- P1: [SEGA corporate timeline, August 1992](https://www.sega.jp/history/companyTimeline/en/),
  for the commercial arcade release.
- P2: [SEGA Virtua Racing Twin owner's manual](https://ftp.kameli.net/pub/pkp/vrtwin.pdf),
  printed pp. 15–17 and the input test, for settings and controls.
  The scanned printed p. 15 states four laps for Normal and twenty
  for Grand Prix. The longplay's later footage shows a fifth lap.
  That discrepancy leaves the original first-lap boundary intact
  and prevents assigning a universal Normal lap count.
- P3: [SEGA's development history and original Model 1 board](https://www.sega.jp/history/arcade/topics/6512/index.html),
  for the arcade hardware. SEGA's remaster advertising and manual
  do not replace documentary arcade evidence.
- P4: [SEGA's Genesis manual](https://www.sega.jp/genesismini2/assets/manual/pdf/US_Virtua-Racing.pdf#page=6),
  for the general checkpoint-deadline relationship as corroboration
  from a port. Its numeric settings and other modes are excluded.
- W1: [MadMatty's arcade longplay, Big Forest](https://www.youtube.com/watch?v=snP1cNdzfqA&t=72s),
  published June 13, 2025. The 1:12–2:14 excerpt contains the
  entry, two checkpoints and Lap 2 handoff. The later camera shift
  corroborates the already available view controls.
- W2: [Retro Gaming TV's independent arcade trace](https://www.youtube.com/watch?v=ssPfEPaTaGo&t=68s),
  published December 2, 2016. The 1:08–2:14 excerpt corroborates
  the handoff, time additions and a live change of camera. The
  author identifies MAME and reports digital steering.

## Mechanical decomposition

### Action Genes

- `ACT-290`: direct steering and pedal input control the
  assigned car under live driving rules. The cabinet also has
  shift inputs. No specific gear input sequence inferred. `VR-001`, `VR-002`.
- `ACT-609`: select a declared fixed driving viewpoint
  without assigning another car or leaving the current race.
  The exterior and cockpit views are shown in the recordings. `VR-005`.

### System Genes

- `SYS-320`: in live motion, the car steers, accelerates and
  responds to road/rival contact. The selected scope does not
  establish fuel or persistent damage. `VR-002`, `VR-005`.
- `SYS-1204`: a valid marked crossing adds time to what
  remains on the race clock. Different pre-gate remainders
  carry to different post-gate values. `VR-003`.
- `SYS-2242`: the first circuit crossing settles its elapsed
  measurement and opens a fresh lap timer while the race stays
  live and retains its own deadline and place. `VR-004`.

### Constraint Genes

- `CON-068`: the decreasing race allowance is a continuation
  constraint. The successful trace renews it before expiry.
  No assertion of exact frame-level timing at zero. `VR-003`, `VR-006`.

### Information Genes

- `INF-204`: speed, gear and map/road cues are visible while
  the player chooses a line. `VR-005`.
- `INF-205`: compare place within the field, lap progress
  and the current countdown while watching visible rivals. `VR-002`, `VR-005`.
- `INF-739`: completed lap time and the fresh current lap
  timer are visible beside the separate remaining race time.
  The first crossing shows the recorded first time and a
  different live value for Lap 2. `VR-004`.

### Objective Genes

- `OBJ-415`: in this bounded unit, complete the first loop
  on the remaining clock and reach the first credited lap with
  continuing Lap 2 control. Overall winning is outside the
  first-lap condition. `VR-004`.

### Time Genes

- `TIM-003`: route motion, rivals and the countdown progress
  while the player acts. Speed losses can consume room for a
  later checkpoint. `VR-002`, `VR-003`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Big Forest pit countdown; TIME 65 | Drive when the live interval begins | Speed rises, elapsed time advances and TIME falls | Live motion uses the race allowance | `VR-002` |
| Lap 1 approaching the first C.P., sampled TIME 50 | Proceed beneath the banner | TIME 60 and EXTEND TIME appear around 1:41 | A marked passage renews the running allowance | `VR-003` |
| Lap 1 beyond the orange bridge, sampled TIME 49 | Cross the second C.P. | TIME 58 is sampled with the renewed cue around 1:54 | The next grant leaves a different resulting remainder | `VR-003` |
| Back at START on Lap 1, sampled TIME 45 | Continue across | Lap 1 time 41.03 is reported, Lap 2 begins with a near-zero lap time and sampled TIME 54 | Lap settlement and the shared race allowance are separate | `VR-004` |
| Race continues with the next lap active | Use an available view button | A different fixed view shows the same ongoing race | View changes preserve race progression | `VR-005` |

## Strategic and experiential structure

The immediate goal is to choose a line that preserves enough
time to reach the next marked point. Passing rivals changes
place while reaching a checkpoint changes remaining time.
The first lap is recorded even when the driver is fifth.
Its duration becomes a benchmark while the race clock continues.

## Replay and variation

- The clock values and the first-lap time above are measured
  display samples from one attempt. Different driving lines and
  contacts can produce different values.
- The distinct course label and operator-difficulty setting
  prevent treating Beginner as proof of a specific switch setting.
- The pre/post frames bound a time addition. No fixed extension
  count across every region, configuration or edition is claimed.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-290`, `ACT-609` | dedicated car input and fixed chase/cockpit views |
| System | `SYS-320`, `SYS-1204`, `SYS-2242` | live handling, checkpoint addition and lap handoff |
| Constraint | `CON-068` | positive time budget for attempt continuation |
| Information | `INF-204`, `INF-205`, `INF-739` | road and vehicle cues, position, remaining time and separate lap times |
| Objective | `OBJ-415` | credit the opening lap and continue into Lap 2 |
| Time | `TIM-003` | real-time driving, opposition and countdown |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `850` (`GAME-0001`–`GAME-0850`).
- Exact genome matches: none.
- Tied near matches: `GAME-0457` — Sega Rally Championship (`8 / 19 = 0.421053`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0457` — Sega Rally Championship | `ACT-290`, `ACT-609`, `CON-068`, `INF-204`, `INF-205`, `SYS-1204`, `SYS-320`, `TIM-003`: manage real-time handling and views under a countdown renewed by route passage. | Virtua Racing credits the first lap and restarts its elapsed clock on the same circuit, with the race still live. Sega Rally's selected Championship credit chains authored courses and has an optional awarded course. | Near, `0.421053` |

## Taxonomy impact

Reuse eight definitions. Add three for the lap handoff, its
simultaneous clock display and the first timed circuit objective.
See [TAXONOMY_CHANGE_591](../../../research/taxonomy-changes/TAXONOMY_CHANGE_591.md).

## Adjacent systems and history

Cabinet configurations can set course and race mode. Linked
play, later lap results, the highlight presentation and ports
with their own modes and asset changes are separate research
targets.

## Delta summary

Add the Model 1 Big Forest opening credit from pit start through
checkpoint renewal and first timed lap.

## New facts

- Passing marked points adds to the running deadline.
- The first recorded lap and the new lap's elapsed time are
  separately visible while the race continues.

## New genes

- `SYS-2242`, `INF-739` and `OBJ-415`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Three first-lap boundaries added. Prior signatures and
  definitions are preserved.

## Negative results

- No authenticated original board session, ROM digest, operator
  test screen or exact control input trace.
- No direct test of a missed gate or of the same frame as expiry.
- No universal total lap count across cabinet releases inferred.

## Follow-up

On a verified Model 1 installation, capture the operator screen
and compare an early gate passage with an intentional timeout,
then confirm that the start-line result retains the same separate
race and lap timing.
