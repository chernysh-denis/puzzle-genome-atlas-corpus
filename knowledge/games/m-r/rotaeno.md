---
game_id: GAME-0998
slug: rotaeno
game_title: Rotaeno
analysis_status: reviewed
reviewed: 2026-12-11
combination_ids: []
gene_ids:
  action:
    - ACT-1140
  system:
    - SYS-2451
  constraint: []
  information:
    - INF-838
  objective: []
  time:
    - TIM-003
---

# Game: Rotaeno — Resolve one blue Rotate Note

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Read the blue rotational cue, wait for the outer judgement ring and
turn the held iPhone counterclockwise. The selected event flashes and is
credited while the tutorial continues.

## Analysis scope

- Version / ruleset: complete iPhone release distributed through the
  App Store from May 30, 2022, `PLAT-IOS`. The June 2 iPhone recording
  shows the launch-era English tutorial and a title-screen 1.0.3 (1025) label.
  The device model, sensor setting and binary checksum are unverified.
- Entry: the standalone Rotate Notes drill inside *Welcome to Rotaeno!*,
  after six recorded hits. The selected blue event expands
  from the centre toward the outer judgement ring.
- Primary decision loop: read the required turn from the blue arrows
  and the phone prompt, anticipate their arrival at the ring and make a
  short counterclockwise device turn when the cue reaches it. Read the
  event grade and the updated hit count.
- Exit: after that event flashes cyan, shows PERFECT+ and advances the
  count to seven. Stop before the next note. A miss in the later
  alternating drill is retained as a comparison.
- Included: direction cue, sensor-driven turn, live radial approach,
  the timing of the turn relative to ring contact and the local result.
- Excluded: testing exact input tolerance, angular speed or
  calibration, tap and catch combinations, the remainder of the chart,
  scoring outside this lesson, and changed mechanics in later builds.
- Direct-play status: no local iPhone session. The tutorial recording
  identifies its iPhone target, shows the turn instruction through a
  sensor-responsive display and records the grade. The creator's
  chart-design notes establish the role of timely rotation.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| ROT-001 | Dream Engine Games and XD brought the complete iPhone game to its commercial release on May 30, 2022, with device-rotation controls. | Confirmed | Corroborated | High | P1, P2 |
| ROT-002 | The tutorial instructs a fast clockwise turn at ring contact for red Rotate Notes and a counterclockwise turn for blue. The chart designer describes rotation at a prescribed time. | Confirmed | Corroborated | High | R1, P3, S1 |
| ROT-003 | The chosen blue cue grows toward the ring with the counter at six. Its contact displays a counterclockwise prompt, then a cyan flash and PERFECT+ settle the same event with seven hits. | Observation | Direct | High | R1 |
| ROT-004 | In the adjacent alternating drill a blue cue resolves as MISS and leaves the counter at five. The red cue that follows remains active and can be credited. | Observation | Direct | High | R1 |
| ROT-005 | Holding a final phone angle is distinct from making a direction-specific turn at the cue. The sampled frames cannot isolate the reason for the missed turn or a precise judgement window. | Observation | Corroborated | High | R1, R2, P3, S1 |

## Basic data

- Release / origin: developed by Dream Engine Games and published by
  XD. The phone edition targeted here is the full iPhone product.
- Mechanical family: `FAM-010`, real-time system pressure. Incoming
  events advance under the chart schedule. The action must occur in the
  live window allowed by the currently arriving cue.
- Primary sources:
  - **P1** [Official Rotaeno press kit](https://www.rotaeno.com/en/press-kit).
    Gives release date, credited studio and publisher, supported devices
    and motion-based play.
  - **P2** [Apple’s iPhone product record](https://apps.apple.com/us/app/rotaeno/id1614771445).
    Identifies the full commercial product and describes sensor input.
    The current store listing is not used to infer launch-era tolerances.
  - **P3** [Developer note on chart design](https://www.rotaeno.com/en/post/dev-talk-4-our-level-design-procedure).
    The level design director describes cueing the correct timing of
    phone rotation and distinguishes rotation notes from slower
    device reorientation guided by catch notes.
- Recorded play:
  - **R1** [justonegamr, first-run iPhone tutorial](https://www.youtube.com/watch?v=tJOcqReYrPo&t=267s),
    June 2, 2022. The title around 0:15 shows the version label.
    At about 4:27 the red example names the timing point and clockwise
    response. At 4:30 the blue example reverses the prescribed direction.
    At 4:50.50–4:51 the selected second blue cue expands toward the outer
    ring with six hits shown. At 4:51.25 the cyan arcs reach the ring,
    and the drawn phone prompts a counterclockwise turn. At 4:51.50
    the ring flashes cyan, PERFECT+ appears, and the hit counter shows
    seven. In the next drill, a blue cue approaches with five at 5:14.50.
    At 5:14.75 MISS appears and the count remains five. By 5:15.75
    the following red cue is credited and the count is six.
  - **R2** [tokaku, launch-day handheld demonstration](https://www.youtube.com/watch?v=iEd1Mb8RzkA&t=198s).
    Around 3:19–3:19.50 an external camera shows the phone itself
    turning counterclockwise as a blue cue resolves in a separate chart.
    The contributor discloses an early review copy. The segment supports
    the physical action, without establishing the selected tutorial build.
- Supporting sources:
  - **S1** [Launch-week Android Central play report](https://www.androidcentral.com/gaming/android-games/rotaeno-review).
    Independently documents the quick turn input and contemporary sensor
    options on Android. Used as corroboration of the rules shown directly
    in the iPhone tutorial, without importing Android settings.

## Mechanical decomposition

### Action genes

- `ACT-1140`: give the handheld device a short turn
  counterclockwise for the selected blue cue. The note asks for a
  physical turn without a separate touchscreen hit.

### System behaviour genes

- `SYS-2451`: compare rotation input with the cue's prescribed
  direction and timed arrival. Show the local grade and credit a
  successful event.

### Constraint genes

No separate constraint gene is admitted. Required direction and
timing tolerance are parameters of note judgement.

### Information genes

- `INF-838`: identify the turn through the colour and arrow geometry,
  track radial approach to the judgement ring and read the grade
  after the cue resolves.

### Objective genes

No separate objective gene is admitted. The selected unit ends at
the individual result before completion of the wider tutorial drill.

### Time genes

- `TIM-003`: the cue progresses while held orientation can change.
  A delayed turn cannot reopen the settled event.

## Reproducible transitions

| Before | Action | Observed resolution | What it establishes | Claim |
| --- | --- | --- | --- | --- |
| Six hits are shown and a blue rotational cue is inside the ring | Read the arrows and wait for the outer reference | The same cue expands, with the count still six | The visible direction and arrival distance supply separate information | ROT-002, ROT-003 |
| The blue arcs reach the ring and the prompt depicts the turn | Quickly turn the device counterclockwise at arrival | Cyan feedback, PERFECT+ and an increase to seven appear | A single accepted timed turn grades and credits this event | ROT-003 |
| In the separate alternating exercise a blue cue approaches with five credited | Observe the next judgement and continue | MISS leaves the counter at five. A later red cue reaches six | A missed event settles without credit and the chart still progresses | ROT-004 |

## Strategic and experiential structure

- Arrow direction tells the player which way to move. The cue's
  radial position tells the player when to carry out that move.
- A device turn visibly changes the orientation of the playfield.
  The Rotate Note also judges that movement at a scheduled arrival.
- The ring flash, individual grade and change to the count make it
  possible to identify the outcome before the next cue reaches it.

## Replay and variation

- Use the launch-era English iPhone tutorial, including the Rotate
  Notes lesson. Read the red and blue examples, advance to practice
  and identify the blue arrival after six hits.
- Turn counterclockwise as the expanding cue meets the ring. Watch
  the grade and count separately before following the next event.
- The alternating drill supplies a contrasting MISS without an
  increase. The recording does not isolate late, early, insufficient
  or oppositely directed motion as the cause.

## Adjacent systems and history

- Catch Notes can use the phone's reoriented display area without
  the same short directional turn. The launch tutorial teaches
  those separately before the selected drill.
- Current note-skin and calibration options can affect appearance
  or sample behaviour. The proof here is bounded to the captured
  early build and the default cues seen there.

## Normalised genome

| Type | Active gene IDs | Scope |
| --- | --- | --- |
| Action | `ACT-1140` | Turn the held phone in the prescribed direction |
| System behaviour | `SYS-2451` | Judge directional rotation at the scheduled arrival |
| Constraint | none | Direction and timing are part of judgement |
| Information | `INF-838` | Read turn direction, radial approach and result |
| Objective | none | One graded note inside the ongoing exercise |
| Time | `TIM-003` | Incoming events progress while the player responds |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `997` (`GAME-0001`–`GAME-0997`).
- Exact genome matches: none.
- Tied near matches: `GAME-0973` — Bulk Slash (`1 / 7 = 0.142857`).
- Supported combination subsets: none.
- Scan date: 2026-12-11.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0973` Bulk Slash | `TIM-003` | Both accept input under active time progression. Bulk Slash uses an encounter clock while selecting a flight route and destroying fixed installations. Rotaeno schedules each note at its ring and grades the direction and time of a physical phone turn. | Near, `0.142857`. |

- New genes: `ACT-1140`, `SYS-2451`, `INF-838`.
- Classification result: `New gene`.
- Evidence and reasoning: a motion-sensed turn, a direction-timed
  rotation judgement and a radial arrow prompt can be distinguished
  from one another in the recorded event.

### Preserved research notes

- New genes: `ACT-1140`, `SYS-2451`, `INF-838`.
- Classification result: `New gene`.
- Evidence and reasoning: a motion-sensed turn, a direction-timed
  rotation judgement and a radial arrow prompt can be distinguished
  from one another in the recorded event.

## Taxonomy impact

- Registry changes: three Active genes and one reused gene.
- Taxonomy-change record: [Taxonomy Change 734](../../../research/taxonomy-changes/TAXONOMY_CHANGE_734.md).
- Candidate terms: motion-sensed turn, directional timing, and
  the rotation cue approaching a judgement ring.

## Negative results

- The separate miss does not credit the event. It does not measure
  which input component missed its tolerance.
- The scoped event does not establish tutorial completion or
  whole-chart scoring.
- No verified combination is a proper subset of the scoped genome.

## Delta summary

Scope: one blue Rotate Note from its first visible approach to
its credited counterclockwise judgement, with a later miss as contrast.

## New facts

- [Observation | Corroborated | High] Blue arrows identify the
  counterclockwise response and the ring supplies the timing reference.
  The recorded event advances the hit count from six to seven. ROT-002–ROT-004.

## New genes

- [Observation | Corroborated | High] `ACT-1140`, `SYS-2451`, `INF-838`.

## New combinations

- [Observation | Direct | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_734`.

## New questions

- How do angular speed, time and the original sensor mode separately
  affect an otherwise identical Rotate Note?

## Next recommended game

- [Hypothesis | Limited | Medium] *Gimmick!*, original 1992 Japanese Famicom.
- Optimisation criterion: follow one summoned star's bounce and ride.
- Expected information gain: separate projectile trajectory from the
  later opportunity to use the moving star as support.
