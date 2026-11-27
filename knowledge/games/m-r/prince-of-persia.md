---
game_id: GAME-0764
slug: prince-of-persia
game_title: "Prince of Persia"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-596
  system:
    - SYS-2079
    - SYS-2080
  constraint:
    - CON-113
    - CON-854
  information:
    - INF-258
  objective: []
  time:
    - TIM-003
---

# Game: Prince of Persia — climb to the approach and run-jump over the first spike shaft

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The room layout, timing windows and animation distances are parameters
of the original Apple II horizontal crossing.

## Analysis scope

- Version / ruleset: the original English Brøderbund Apple II
  commercial disk release, 1989, Level 1. The author's released
  development source identifies version 1.0 in September 1989.
  Two captured Apple II playthroughs show the selected route.
  Their exact disk revision, hardware and input device are unverified.
- Structured analysis target: `PLAT-APPLE-II`; see
  [platform metadata](../../platforms/games.json).
- Entry: in the torch-lit lower corridor with the empty upper-left
  lip, stand beneath the left-side climb, after the initial dungeon
  drop and before the first spike shaft on the route to the sword.
- Primary decision loop: align under the higher lip and command
  an upward jump. Use the hanging posture to pull up into the
  upper passage and leave left. Enter the next room from the
  right, run left along the supported ledge and request a running
  jump before the inner edge. Continue over the gap to the wider
  left platform.
- Positive exit: the Prince has supported feet on the left platform
  past the spike shaft. Stop before leaving the screen again.
- Negative branch: a hanging body can drop on release before
  climbing. A late or too-short crossing can fail to reach the
  receiving platform. The reviewed source checks the resulting
  landing and treats contact with lethal raised spikes as terminal.
  The sampled crossings are successful; the loss case is
  source-derived.
- Included: the aligned upward approach, hanging retention and
  pull-up, the running lead-in and edge-conditioned launch,
  the visible opening and spike hazard, and ordinary landing.
- Excluded: the preceding prison drop, the next gap, acquiring a
  sword, opponents, gates beyond the landing, stage and campaign
  completion, the overall rescue clock, checkpoint timing and
  revival, timing measurements on a particular machine, ports,
  remakes and rewind mechanics.
- Direct-play status: no physical disk, emulator execution or
  controller input. The manual, released Apple II source and
  silent background frames of two released-game recordings were
  reviewed.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| POP-001 | Brøderbund released the Apple II game in 1989. The developer archive is specifically the original Apple II lineage and lists program version 1.0; exact captured game binaries were not compared with it. | Confirmed | Corroborated | High | P1–P3; W1; W2 |
| POP-002 | Upward movement near a reachable compatible lip can enter a hanging sequence and pull-up. The source selects an approach animation and corrects horizontal placement; ordinary vertical jumping is the fallback when the ledge test fails. | Observation | Corroborated | High | P2 p. 4; P3 `DoJumpup`, `DoJumphang`, `hanging`; W1 2:27–2:29; W2 2:56–2:58 |
| POP-003 | While retaining the hang, upward input requests a pull-up where allowed. Letting go before climbing initiates a drop. An aerial catch additionally depends on a reachable lip and the current falling state. | Observation | Corroborated | High | P2 pp. 4, 7; P3 `fallon`, `hanging`; W1 2:28–2:29 |
| POP-004 | The running jump needs an established run. Near the next edge, the original routine can delay a requested jump while too far away and adjust horizontal position within a limited launch range. It can miss the edge if requested late. | Confirmed | Corroborated | High | P2 p. 4; P3 `DoRunjump`; W1 2:29–2:32; W2 2:59–3:03 |
| POP-005 | Both recordings show a right-to-left crossing of the first spike shaft and a landing on the left platform. Raised spikes are visible below the crossing. The code and player guide establish the terminal landing risk separately. | Observation | Corroborated | High | P2 pp. 7–8; P3 `hitflr`; W1 2:30–2:32; W2 2:59–3:03 |

## Basic data

- Developer and author: Jordan Mechner. Commercial publisher:
  Brøderbund Software. Apple II release: 1989.
- Target: English Apple II commercial disk lineage. The scope does
  not assume an exact disk revision or a particular Apple II model
  from an emulator-like display.
- Mechanical family: FAM-010, live approach and airborne descent
  constrain when a player can commit a successful crossing.
- Sources checked 2026-11-27.

### Sources and limits

- P1. [Jordan Mechner's original game page](https://www.jordanmechner.com/en/games-movies/prince-of-persia/).
  The creator identifies the original release and distinguishes
  its subsequent adaptations.
- P2. [Brøderbund's Apple and IBM User's Guide, period scan](https://oldgamesdownload.com/wp-content/uploads/manuals/prince-of-persia_apple-ii.dos_manual_en_gq1.pdf).
  Printed pp. 3–4 describe joystick calibration and the
  movement, running jump, hang and pull-up instructions. Printed
  p. 6 gives the separate Apple keyboard controls and pp. 7–8
  distinguish eligible catches, falling and spike danger. Only
  the applicable Apple instructions and shared gameplay sections
  were used.
- P3. [Mechner's Apple II source at commit 25243550](https://github.com/jmechner/Prince-of-Persia-Apple-II/tree/25243550b6e1d035d7b51b5d7e5114a83ebcb5c0).
  [VERSION.S](https://github.com/jmechner/Prince-of-Persia-Apple-II/blob/25243550b6e1d035d7b51b5d7e5114a83ebcb5c0/01%20POP%20Source/Source/VERSION.S)
  identifies the source version.
  [CTRL.S](https://github.com/jmechner/Prince-of-Persia-Apple-II/blob/25243550b6e1d035d7b51b5d7e5114a83ebcb5c0/01%20POP%20Source/Source/CTRL.S)
  establishes the pose, support, reach and launch branches. Code
  readings are source-level results independent of input capture.
- W1. [hirudov, Apple II longplay](https://www.youtube.com/watch?v=c8kN-NQAdAk&t=147s).
  The Apple II-attributed recording shows the lower-left alignment,
  the hanging pose, pull-up, the room transition and the run from
  the right to a supported landing on the left. The screen
  recording does not identify control inputs or exact disk build.
- W2. [LordKarnov42, Brøderbund Apple II recording](https://www.youtube.com/watch?v=fggouSd3dr4&t=176s).
  Independently shows the same lift to the upper passage and
  right-to-left crossing. An Apple IIe startup screen is shown
  before the publisher splash; the capture method and exact
  binary are unverified.

## Mechanical decomposition

### Actions

- `ACT-008`: run and jump locally through the corridor and the
  shaft approach. Place the avatar relative to visible support
  before the two movements. POP-002, POP-004, POP-005.
- `ACT-596`: maintain a reachable hanging state with the grip
  command, request pull-up or let go. The scope uses the vertical
  catch and climb, without lateral shimmy. POP-002, POP-003.

### System behaviour

- `SYS-2080`: an upward jump near a compatible overhead lip
  selects a hanging trajectory and aligns the avatar to catch it.
  If geometry does not allow that, the same command falls back
  to an ordinary upward jump. POP-002.
- `SYS-2079`: during an established run, a jump request near a
  reachable floor boundary can wait while the projected takeoff
  is too early and apply a bounded position correction at launch.
  The ordinary no-edge long jump and late-miss paths are separate
  source outcomes. POP-004.

### Constraints, information and time

- `CON-854`: the ordinary run-jump needs a compatible receiving
  surface within its actual reach. A horizontal leap does not make
  the empty shaft into a landing; a catch is a separate recovery
  state. POP-004, POP-005.
- `CON-113`: separating the flight from raised spikes permits
  the crossing. Contact with lethal spikes when landing belongs
  to a terminal branch; recoverable drops and merely seeing the
  blades are separate. POP-005.
- `INF-258`: the stone lip, crouch and hanging pose, restored
  stance, airborne movement and exposed spikes distinguish
  available support and failing positions. POP-002, POP-005.
- `TIM-003`: running, launch, gravity on a lost hold and
  landing proceed in live play while the relevant input is still
  possible. This packet gives no separate objective for the later
  rescue countdown. POP-002–POP-005.

## Reproducible transitions

| From | Input | Successor | Evidence |
| --- | --- | --- | --- |
| Standing in the corridor below the left lip | Align and request upward movement | The Prince rises into a hanging pose at the higher edge. | W1 2:27–2:28; W2 2:56–2:58; P3 |
| Hanging at the upper lip | Pull up | Return to supported upright movement on the higher path, then continue into the adjoining room from its right. | W1 2:28–2:30; W2 2:57–3:00 |
| Running left on the right platform | Request the jump during the approach | The run-conditioned takeoff spans the shaft and ends on the left platform. The blades below remain out of the trajectory. | W1 2:30–2:32; W2 2:59–3:03 |
| Hanging with no pull-up committed | Release the hold | The body leaves the lip and follows the drop or fall branch, depending on lower support. | Source-derived, P2 p. 4 and P3 `hanging` |
| Crossing misses support and reaches lethal raised spikes | Continue into the landing check | The source enters the terminal impalement branch. This failure is not present in the two successful crossings. | Source-derived, P2 pp. 7–8 and P3 `hitflr` |

## Strategic and experiential structure

The high lip and the facing direction determine whether an
upward jump becomes a useful catch. After the pull-up, leave
room on the right platform for a run before making the long jump.
Holding at a lip preserves a place to act, while a missed launch
may drop the Prince below safe support. The recorded crossing
lands on the far floor without using a separate climb on that
last edge.

## Replay and variation

Both traces use the same ascent and crossing with different
approach pacing. The source has distinct fallback states for an
unreachable overhead lip, an established run without a nearby
edge, a late launch and a missed free-fall catch. The packet does
not measure their timing in either recording.

## Adjacent systems and history

The later sword route and guard duel are outside this early
traversal. Subsequent same-name versions and the later entries
in the franchise do not establish the Apple II movement code.
The subsequent regional objectives of a full level are separate
from acquiring supported footing across this shaft.

## Normalised genome

- Action: ACT-008, ACT-596.
- System Behaviour: SYS-2079, SYS-2080.
- Constraint: CON-113, CON-854.
- Information: INF-258.
- Objective: no separately credited objective within this crossing.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `763` (`GAME-0001`–`GAME-0763`).
- Exact genome matches: none.
- Tied near matches: `GAME-0760` — Heart of Darkness (`3 / 11 = 0.272727`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Heart of Darkness (GAME-0760)](../g-l/heart-of-darkness.md) | ACT-008, INF-258, TIM-003 | Both use direct live movement and visual feedback about footholds and risk. Andy must leave a closing fossil jaw and take hold of the receiving wall, with a local retry on lethal closure. The Prince climbs to a stable approach and the source calibrates a running jump at a floor edge, ending on the far top past the spikes. | Near, `0.272727`. |

## Taxonomy impact

Add the floor-edge-calibrated run-jump and the eligible overhead
lip's aligned jump-hang fallback pair. Six definitions are reused.
See [TAXONOMY_CHANGE_506](../../../research/taxonomy-changes/TAXONOMY_CHANGE_506.md).

## Negative results

- A standing jump does not engage the full-run takeoff routine.
- The two successful witnesses do not show exact input frames,
  the maximum reachable gap or a lethal landing in this shaft.
- Ordinary supported landing is separate from a manual hanging
  recovery; a stationary lip is separate from a lift or moving grip.

## Delta summary

Add the original Apple II Level 1 ascent and first right-to-left
spike-shaft crossing through restored footing.

## New facts

- Two sources show the actual climb and crossing. The author's
  source separately resolves alignment at the upper lip and
  near-edge timing on a running launch.

## New genes

SYS-2079 and SYS-2080.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

Two system behaviours. See
[TAXONOMY_CHANGE_506](../../../research/taxonomy-changes/TAXONOMY_CHANGE_506.md).

## Next recommended game

Continue Selection 067 with Arco on the commercial Steam Windows
release. Select an early encounter and follow its timing and
settled outcome.

## Why this game

The accessible creator source lets an observed traversal distinguish
the two position-correcting rules from a generic jump without
requiring a claim about the timing of the capture.

## Review status

Reviewed 2026-11-27. The commercial Apple II lineage, manual,
author-released source and two recordings support the scoped
successor. Exact disk revisions and negative execution traces
remain unverified.
