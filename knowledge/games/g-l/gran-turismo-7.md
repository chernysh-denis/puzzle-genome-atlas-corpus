---
game_id: GAME-0889
slug: gran-turismo-7
game_title: Gran Turismo 7
analysis_status: reviewed
reviewed: 2026-12-06
combination_ids: []
gene_ids:
  action:
    - ACT-290
  system:
    - SYS-320
    - SYS-628
    - SYS-711
  constraint: []
  information:
    - INF-204
    - INF-205
    - INF-251
  objective:
    - OBJ-432
  time:
    - TIM-003
---

# Game: Gran Turismo 7 — National B-3 cornering

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Vehicle, track, medal thresholds and measured times are instance parameters.

## Analysis scope

- Version / ruleset: commercial English-language PlayStation 5 launch-period
  presentation of ordinary National B-3, Cornering Basics 1. The two March
  2022 recordings show the same target times. The primary recording
  identifies PS5. Exact installed patch and account region are unverified.
- Structured analysis target: `PLAT-PLAYSTATION-5` with the observed B-3
  boundary in `knowledge/platforms/games.json`.
- Primary decision loop: after the rolling countdown, use the supplied Copen
  to choose an approach and steer through the right-hander. Read the road,
  speed, gear and running clock. Cross the marked finish while moving and
  compare the resulting elapsed time with the test's fixed medal bands.
- Entry and exit: start ordinary National B-3 on the Alsace — Village
  segment. End when the first evidenced valid attempt shows the medal
  and retained time. The manual independently establishes Bronze or
  better as eligibility credit for the later test in a licence class.
- Included: supplied car, rolling start, live steering and pace choice,
  the visible geometry of one curve, speed, gear, test clock, finish
  passage, grade and retained result.
- Excluded: standing starts, timed stopping boxes, numeric course-limit
  tolerances and failure triggers, other tests, later patch thresholds,
  earning a complete licence, ghosts and assists as separate configurable
  modules, rival races, rewards in credits, online ranks and Café progression.
- Potential scoped modules: compare one verified current physics patch or
  run deliberate slow-finish and off-course tests as separate evidence.
- Direct-play status: no personal PS5 session. Attributed gameplay was
  inspected as still frames in the background with audio disabled.
  A second trace corroborates the same test and thresholds without
  verifying its hardware. No exact control or physics telemetry was measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| GT7-001 | Gran Turismo 7 released commercially on PS5 in March 2022. The Licence Centre has distinct exercises, with Bronze-or-better credit in the preceding tests required for the class final. | Confirmed | Corroborated | High | P1, P2, W1 |
| GT7-002 | The recorded ordinary National B-3 briefing pairs the Copen '02 with Alsace — Village and shows Gold 14.900 s, Silver 15.500 s and Bronze 16.700 s. | Observation | Corroborated | High | W1 02:43–02:49, W2 00:11–00:16 |
| GT7-003 | The car is rolling during the countdown. Under live control, speed, gear and route geometry remain visible during the right turn. Elapsed time advances between countdown and finish. | Observation | Corroborated | High | W1 02:53–03:10, W2 00:30–00:47 |
| GT7-004 | Passing the marked finish while moving settles the running time. The reviewed results of 14.589 and 14.171 s display Gold. | Observation | Corroborated | High | W1 03:09–03:15, W2 00:45–00:51 |
| GT7-005 | After the first PS5 result the replay view still reports Gold and 14.589 s. The test returns to its own briefing. The second trace distinguishes a prior best from its current attempt. | Observation | Corroborated | High | W1 03:12–03:19, W2 00:12–00:16 and 00:48–00:51 |
| GT7-006 | Update 1.49 explicitly changes licence test targets and demonstration replays. The launch trace does not establish current targets. | Confirmed | Direct | High | P3 |

## Basic data

- Release / origin: Polyphony Digital and Sony Interactive Entertainment.
  Commercial PS5 product released March 4, 2022.
- Mechanical family: FAM-010 for real-time driving under a visible elapsed
  clock and fixed grade targets.
- Official release and rules evidence, checked December 6, 2026:
  - **P1:** [PlayStation Gran Turismo 7 product page](https://www.playstation.com/en-us/games/gran-turismo-7/), PS5 availability and release date.
  - **P2:** [Polyphony Digital Licence Centre manual](https://www.gran-turismo.com/gb/gt7/manual/license/01), separate exercises and qualification for the class final.
  - **P3:** [Official Update 1.49 notice](https://www.gran-turismo.com/au/gt7/news/00_3114934.html), test time and demonstration changes.
- Attributed gameplay traces:
  - **W1:** [National B Licence, PS5 capture](https://www.youtube.com/watch?v=4vNrqPsIFgU&t=161s).
    B-3 at 02:41 onward. The page identifies PS5 capture and the on-screen
    footage shows the countdown, turn, finish, Gold and time retained in replay.
  - **W2:** [GrandTouringHD National B-3](https://www.youtube.com/watch?v=JMnEXqqSTdU&t=11s).
    The B-3 briefing, same three bands, earlier best and a different Gold run
    are visible. Hardware and installed patch are not read from this footage.
- Claim IDs: GT7-001–GT7-006.

## Mechanical decomposition

### Action Genes

- ACT-290: manually steer and regulate the supplied Copen's pace after the
  rolling countdown. The scoped action ends at finish passage (GT7-003, GT7-004).

### System Behaviour Genes

- SYS-320: driving input and track contact resolve the moving car's position
  and speed around the curve. The case measures motion without extending to
  damage or unpublished physics coefficients (GT7-003).
- SYS-628: the clock settles on finish, with a distinct test result available
  after live control. The recorded best is identifiable separately (GT7-004, GT7-005).
- SYS-711: grade the valid time against the displayed fixed Gold, Silver
  and Bronze thresholds. The traces witness the Gold branch (GT7-002, GT7-004).

### Constraint Genes

- None admitted as a separate gene. The pass threshold is in the objective
  and medal settlement. Exact invalidation boundaries are outside the evidence.

### Information Genes

- INF-204: speed, gear, road geometry and inside curb support steering and
  pace decisions (GT7-003).
- INF-205: the running elapsed time, medal targets and course outline are
  visible without a rival field (GT7-002, GT7-003).
- INF-251: the settled time and medal display are distinct from the live
  driving surface and remain visible in the result sequence (GT7-004, GT7-005).

### Objective Genes

- OBJ-432: finish a single prescribed cornering exercise in the supplied car
  and earn a qualifying elapsed medal. The outcome belongs to B-3
  (GT7-001, GT7-002, GT7-004).

### Time Genes

- TIM-003: steering and pace decisions occur as car motion and the clock
  advance in real time (GT7-003).

## Reproducible transitions

| Before | Action | Deterministic resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| The briefing displays the fixed segment and assigned Copen | Start the test | The car rolls under countdown before the live elapsed clock starts | Entry is a moving approach | GT7-002, GT7-003 |
| The car approaches with live speed, gear and elapsed time visible | Steer into the right-hander, keeping the car on a usable line | The same timed run advances along the turn and into the exit straight | The line shapes the position from which acceleration resumes | GT7-003 |
| The moving car approaches the marked line on the exit | Cross the finish | The running clock settles at one elapsed result | A complete stop is outside this finish rule | GT7-004 |
| A valid run settles at either observed time | Inspect the end overlay | Both observed values qualify for Gold and the labelled grade is shown | Comparison with the displayed thresholds applies to the exercise | GT7-002, GT7-004 |
| The Gold result is already visible | Continue from the result sequence | A retained time is shown in replay and control returns to the test briefing | The result is separate from the broader licence | GT7-005 |

## Strategic and experiential structure

The right turn trades entry position and achievable speed at the exit.
Road edges and curb geometry locate the turn while the clock gives direct
feedback on the whole manoeuvre. The medal bands turn the elapsed result
into a goal that a second run can improve without changing the car.

## Replay and variation

The two observed runs use the same launch-period bands and finish with
different Gold times. They give evidence for different accepted paths
through the same corner. Threshold equality, credit for ordinary times
above Bronze and exact disqualification behaviour remain outside the
observed outcomes. The official 1.49 notice establishes later revision.

## Adjacent systems and history

Atlas already covers bounded acceleration-and-stopping tests in
[Gran Turismo](gran-turismo.md) and [Gran Turismo 2](gran-turismo-2.md).
B-3 uses a moving finish after a corner instead of settling a rest state
inside a marked box. The difference applies to the scoped exercises.

## Normalised genome

- Action: ACT-290.
- System Behaviour: SYS-320, SYS-628, SYS-711.
- Constraint: none.
- Information: INF-204, INF-205, INF-251.
- Objective: OBJ-432.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `888` (`GAME-0001`–`GAME-0888`).
- Exact genome matches: none.
- Tied near matches: `GAME-0216` — Trackmania (`8 / 12 = 0.666667`).
- Supported combination subsets: none.
- Scan date: 2026-12-06.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Trackmania (GAME-0216)](../s-z/trackmania.md) | ACT-290, INF-204, INF-205, INF-251, SYS-320, SYS-628, SYS-711, TIM-003 | Both directly steer a supplied car under a running clock to a retained medal result. The official Trackmania map requires an ordered checkpoint route and keeps a valid finish as completion even without a medal. B-3 is a single cornering licence exercise with Bronze-or-better qualification. Its counted finish needs no intermediate ordered checkpoint in the observed segment. | Near, `0.666667`. |

## Taxonomy impact

Reuse eight genes. Add a bounded qualification objective that preserves
the distinction between a recorded map finish and meeting the passing
condition of a specific licence exercise.

## Negative results

- The marked B-3 finish settles while the car is moving.
- The brief Gold result applies to one B-3 exercise.
- Two Gold runs do not verify the handling of exact equalities or an
  ordinary no-medal run.
- The launch-period targets must not be applied to current patches.

## Delta summary

The case adds one moving-start, moving-finish cornering exercise to the
previously sampled stopping tests. Fixed grade thresholds remain reused.

## New facts

The launch-period PS5 trace shows a Copen in ordinary B-3 and a Gold
14.589-second result. The independent exercise trace shows Gold at 14.171 s.

## New genes

OBJ-432 — qualify in one supplied-car cornering licence exercise.

## New combinations

None.

## Taxonomy changes

[Taxonomy Change 627](../../../research/taxonomy-changes/TAXONOMY_CHANGE_627.md).

## New questions

Which track exits interrupt the clock, and how do later physics revisions
change the relation between line choice and medal time?

## Next recommended game

Cubivore: Survival of the Fittest, original North American GameCube release.

## Why this game

The supplied-car corner isolates vehicle control, timed settlement and
an individual licence qualification within a commercially significant
racing simulator.
