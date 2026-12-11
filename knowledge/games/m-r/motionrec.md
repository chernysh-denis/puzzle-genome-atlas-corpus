---
game_id: GAME-0958
slug: motionrec
game_title: "MotionRec"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1114
  system:
    - SYS-2405
  constraint: []
  information:
    - INF-817
  objective:
    - OBJ-026
  time:
    - TIM-003
---

# Game: MotionRec — Record a walk and cross the first PLAY gap

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Record a flat walk to the right beneath the red REC sign. Move the
robot up the steps yourself, then play the walk from the raised edge
to reach the far ledge.

## Analysis scope

- Version / ruleset: full Windows release on Steam, app 2602230,
  released October 27, 2025. Use the Chapter 1 keyboard route shown
  in the launch-day official walkthrough. Platform target `PLAT-WINDOWS-PC`.
- Entry: start Chapter 1 with the cassette acquired. Go to the flat
  training strip beneath the red REC sign, before the first gap under
  the green PLAY sign. Begin on the left of the strip.
- Primary decision loop: hold Shift and walk right along the flat strip.
  Release Shift to keep the recorded displacement. Independently walk
  and jump up to the elevated left lip. Read the green dotted trajectory
  from there. When its endpoint lies over the far ledge, hold Control
  to carry that same robot across the unsupported span along the stored
  motion.
- Exit: regain ordinary control on the right ledge after the first
  crossing. Stop before climbing to the next playback gap. This is a
  local traversal result inside Chapter 1.
- Included: manual ground and jump control, finite motion capture,
  keeping the clip while changing position, translated playback and
  route preview, traversal with normal control restored on the far side.
- Excluded: cassette acquisition, later gaps, optional notes, repeated
  midair playback, restarts, later moving stage devices and version-specific
  routing outside the first gap.
- Direct-play status: no independent Windows session. The publisher's
  launch record and Steam identify the commercial edition. The
  keyboard tutorial and full-game walkthrough show the trace. The
  exact executable build of the launch-day capture is undisclosed.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MREC-001 | The full Windows game launched on Steam on October 27, 2025. | Confirmed | Direct | High | P1, P2 |
| MREC-002 | In the first Chapter 1 teaching segment, Shift records a rightward walk. Releasing capture retains a finite movement trace while ordinary movement and jumps reposition the robot. | Observation | Corroborated | High | P2, P3 1:25–1:34, S1 |
| MREC-003 | The retained path is previewed in green from the current position, with an endpoint. Moving to the raised edge shifts the path from the original recording strip to the gap. | Observation | Corroborated | High | P3 1:32–1:34, S1 |
| MREC-004 | Holding Control plays that motion on the same robot from its new position. It traverses the unsupported space and reaches ordinary footing on the opposite side. | Observation | Corroborated | High | P2, P3 1:35–1:37, S1 |
| MREC-005 | The commercial rules limit new playback starts in midair and restore that allowance on landing. The selected crossing only uses one playback from supported ground. | Confirmed | Direct | High | P2, P3 1:34–1:37 |

## Basic data

- Release / origin: HANDSUM, published by PLAYISM.
- Platform: full Windows edition on Steam.
- Mechanical family: `FAM-008`, automation and spatial programming.
  The player prepares a reusable movement and then executes it from
  a chosen position.
- Primary sources:
  - **P1** [PLAYISM release announcement](https://playism.com/en/news/2025/1027/1664/),
    October 27 release of the complete game.
  - **P2** [MotionRec on Steam](https://store.steampowered.com/app/2602230/),
    application, release, Windows, relative motion reuse and midair allowance.
  - **P3** [Official walkthrough by DonutsHunter Dev](https://www.youtube.com/watch?v=8i6hXyFSmCc&t=85s),
    Chapter 1 opening. At 1:30–1:31 red afterimages mark the recording.
    At 1:32 the preview starts at the robot's new location. At 1:34
    the robot is on the raised launch edge. At 1:35.6 it is over the
    gap with PLAY active. At 1:37 it is on the far ledge with
    the green preview available again.
- Secondary source:
  - **S1** [Phenixx Gaming's Windows review](https://web.phenixxgaming.com/2025/11/28/motionrec-pc-review/),
    corroborates finite hold-to-record, reuse from a new position, the
    green preview and the distinction between preview and a reachable
    endpoint. Its gamepad bindings do not replace the observed keyboard
    instructions.
- Claim IDs: MREC-001–MREC-005.

## Mechanical decomposition

### Action Genes

- `ACT-008`: walk under the REC sign, then independently walk and jump
  to pick a usable starting position for playback.
- `ACT-1114`: hold capture while traversing the flat strip, then end
  capture to retain the horizontal motion clip.
- Claim IDs: MREC-002, MREC-003.

### System Behaviour Genes

- `SYS-2405`: apply the recorded displacement to the existing robot
  from its current point. Resolve the held playback continuously over
  the gap. Once playback ends on the receiving ledge, manual navigation
  continues on the same body.
- Claim IDs: MREC-004, MREC-005.

### Information Genes

- `INF-817`: preview the recorded path and endpoint relative to the
  present robot position. Use the translated path to line up the gap.
- Claim IDs: MREC-003, MREC-004.

### Objective Genes

- `OBJ-026`: transfer the same robot to the supported right side of
  the first taught gap and resume ordinary control there.
- Claim IDs: MREC-004.

### Time Genes

- `TIM-003`: ordinary jumps and the capture interval take place on
  the running simulation. Position changes while inputs are held.
  Idle preparation on support has no decision deadline.
- Claim IDs: MREC-002, MREC-004.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Robot on the lower recording strip | Hold Shift and move right on the flat surface | The capture builds a rightward spatial trace | MREC-002 |
| A long enough trace has been made | Release Shift and manually jump up the steps | The robot changes position while the motion clip is retained | MREC-002, MREC-003 |
| Robot at the left lip | Read the path and adjust until its endpoint lies over the right ledge | The preview moves with the new starting position | MREC-003 |
| A clear horizontal trace spans the gap | Hold Control from the lip until the robot crosses | The same robot travels over air at the recorded height | MREC-004 |
| Robot arrives above the supported receiving ledge | Complete playback and return to ordinary movement | The robot stands on the right side and can continue | MREC-004 |

## Strategic and experiential structure

The safe strip lets the player choose a useful displacement before
committing to a gap. The recording step creates the horizontal motion;
the independent climb selects the height from which to apply it.
The preview makes the new endpoint inspectable. Holding playback then
converts that planned displacement into traversal by the one robot.

## Replay and variation

The relevant variables are length of the recording, start location and
path clearance. A path too short to reach the receiving ledge fails the
alignment test. The preview can be inspected without executing that
route. Exact capture duration and obstacle-contact behaviour are not
measured for this trace.

## Adjacent systems and history

The full game allows motion recorded on other stage devices and imposes
a landing reset on its airborne playback allowance. These expand the
sequencing problem later. The first teaching gap needs one grounded
start and stops before a second replay.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-1114 | Move manually and capture a short trajectory |
| System Behaviour | SYS-2405 | Play the path from a relocated starting point on the same body |
| Constraint | None | The scoped crossing uses one legal start from support |
| Information | INF-817 | Read the translated trace and endpoint |
| Objective | OBJ-026 | Reach the opposite ledge |
| Time | TIM-003 | Perform movement and capture on the live clock |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `957` (`GAME-0001`–`GAME-0957`).
- Exact genome matches: none.
- Tied near matches: `GAME-0743` — Still Wakes the Deep (`3 / 9 = 0.333333`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Still Wakes the Deep (GAME-0743)](../s-z/still-wakes-the-deep.md) | ACT-008, OBJ-026, TIM-003 | Both trials direct one moving protagonist to the far support. Still Wakes the Deep uses manual movement on an authored route with a slip and recovery. MotionRec records an earlier walk and uses its translated trajectory to cross unsupported space. | Near, `0.333333`. |

## Taxonomy impact

- Add `ACT-1114`, `SYS-2405` and `INF-817`. Reuse three existing
  genes. See
  [Taxonomy Change 694](../../../research/taxonomy-changes/TAXONOMY_CHANGE_694.md).

## Negative results

- `ACT-1048` and `SYS-2283` create and drive a separate repeated
  actor from tracked inputs. The MotionRec trail does not stand for
  multiple robots. The original robot moves through a single clip.
- `ACT-044` restores recorded simulation states. The current world
  location is preserved as the start of a forward playback here.
- `INF-017` projects an autonomous route from a paused planning state.
  The green cue here follows the current robot and shows its reused clip
  before held playback.
- No combination is a proper subset of this signature.

## Delta summary

A single robot stores a walk, climbs to a new position under ordinary
control and then crosses a gap along the relocated recording.

## New facts

- [Observation | Corroborated | High] The remembered path and its live
  preview survive direct movement between capture and playback (MREC-002,
  MREC-003).
- [Observation | Corroborated | High] The same body follows the stored
  displacement across the gap (MREC-004).

## New genes

- [Observation | Corroborated | High] Bounded self-trajectory capture,
  origin-relative self-playback and a translated clip preview.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_694` records three
  new boundaries and three reuses.

## New questions

- How do collisions interact with partially played clips on this version?
- Which grounded contacts renew playback when a moving platform is involved?
