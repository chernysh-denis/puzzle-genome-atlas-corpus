---
game_id: GAME-0740
slug: gran-turismo-2
game_title: "Gran Turismo 2"
analysis_status: reviewed
reviewed: 2026-11-26
combination_ids: []
gene_ids:
  action:
    - ACT-290
  system:
    - SYS-320
    - SYS-711
    - SYS-914
  constraint:
    - CON-647
  information:
    - INF-204
    - INF-205
    - INF-251
  objective:
    - OBJ-184
  time:
    - TIM-003
---

# Game: Gran Turismo 2 — B-1 acceleration and braking

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Vehicle names, distance, thresholds and recorded times are instance parameters.

## Analysis scope

- Version / ruleset: North American English commercial PlayStation
  Simulation Mode disc `SCUS-94488`, from the 1999 retail release.
  Use the ordinary B-1 licence test with the supplied Toyota Vitz F '99
  and automatic transmission. The recorded pressing is unverified.
- Structured analysis target: `PLAT-PLAYSTATION` with the Simulation Mode
  product release and B-1 boundary in `knowledge/platforms/games.json`.
- Primary decision loop: accelerate down a fixed straight from rest,
  read the distance signs, timer and speed, then brake late enough to
  reach the marked rectangle and early enough to stop wholly inside it.
  The timed result is then compared against the displayed medal targets.
- Entry and exit: open B-1 without bypassing it through imported data,
  choose the supplied car's automatic option and begin at the countdown.
  End at the first normal post-stop grade for the attempt. The reviewed
  traces show Gold, Bronze and an ordinarily failed timed result.
- Included: stationary start, dedicated vehicle input, speed, stopping
  distance, route markers, live time and fixed targets, the marked
  stopping area and the result overlay.
- Excluded: B-2 onward, completed B licence, rival races, Arcade Mode,
  tuning, credits, car prizes, cumulative Kids Prize, replay operation,
  save/load, other regional releases, exact equal-boundary comparison,
  abort timing, exact vehicle-footprint tolerance and internal physics.
- Potential scoped modules: the cumulative Kids Prize needs separate
  repeated-attempt evidence. Broader licence and race rules have
  different terminal conditions.
- Direct-play status: no personal PlayStation or emulator session.
  The attributed recordings were inspected as still frames in the
  background with no audio. The NTSC-style footage shows the Vitz
  and mph. The separate Yaris and km/h witness corroborates the
  ordinary stopping rule. No recording verifies the physical
  console, exact disc revision or controller trace.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| GT2-001 | The North American PlayStation release separates Simulation Mode and Arcade Mode. The reviewed target is the Simulation disc SCUS-94488. | Observation | Corroborated | High | P1, P2, S1 |
| GT2-002 | B-1 supplies a front-wheel-drive compact; the NTSC-format instruction view names Toyota Vitz F '99, a standing launch, three medal targets and the area after 1,000 metres. Automatic transmission is available. | Observation | Corroborated | High | W1 00:31–00:42, W3 00:16–00:35, S2 |
| GT2-003 | The player operates the car while the clock runs. Distance signs, speed, gear and the goal-rectangle pattern are visible. The car is still moving at the 1,000-metre marker and there is no result at that crossing. | Observation | Corroborated | High | P2, W1 00:42–01:20, W2 03:52–04:33, W3 01:05–01:14 |
| GT2-004 | The exercise requires rest inside the marked stopping area. A complete stop brings up the measured finish. An overrun is not an accepted stop. | Observation | Corroborated | High | W1 00:31–00:34 and 01:18–01:23, W2 03:30 and 04:30–04:38, S2 |
| GT2-005 | The displayed targets are 38.650, 38.900 and 39.800 seconds. W1 shows 38.648 seconds with Gold; W2 shows 39.700 seconds with Bronze. | Observation | Corroborated | High | W1 00:31–00:34 and 01:23–01:27, W2 03:30 and 04:39–04:45, W3 00:16–00:20, S2 |
| GT2-006 | The initial ordinary result shown in W3 is a failed 40.006-second stop with 0 mph inside the marked area. The stop registers a time without earning an ordinary medal. | Observation | Direct | High | W3 01:12–01:20 |
| GT2-007 | The finish and medal overlay follow the running clock and do not award the whole B licence. W2 subsequently shows a record-entry screen and returns to B-1. | Observation | Corroborated | High | P2, W1 01:19–01:27, W2 04:37–05:02 |

## Basic data

- Release / origin: Polyphony Digital and Sony Computer Entertainment
  America. The release contains a separate Simulation Mode retail disc.
- Mechanical families: FAM-010 for running time and changing vehicle
  speed, and FAM-017 for acceleration, braking, stop and grade.
- Primary and release documentation, checked 2026-11-26:
  - **P1:** [Gran Turismo North American product page](https://us.gran-turismo.com/us/products/gt2/).
    Confirms original PlayStation, Simulation Mode and licence tests.
  - **P2:** [Original PlayStation instruction booklet](https://manuals.plus/m/418c46ff8034ef5d38d6e9a08c7d74a8ff0744684e56025d4ea3c6ed39a5bd2d.pdf),
    Simulation Mode startup, controls and licence section. The booklet
    separates individual tests from the overall licence.
- Attributed gameplay traces:
  - **W1:** [B-1 with Toyota Vitz, 00:31–01:28](https://www.youtube.com/watch?v=p2adEaRhdlg&t=31s).
    The instruction screen identifies the car and targets. The moving
    approach, full stop and 38.648-second Gold result are visible.
  - **W2:** [Kstor Games, B-1, 03:30–05:02](https://www.youtube.com/watch?v=EILqnbflIIM&t=210s).
    Shows the Yaris naming and km/h presentation in a retained regional
    comparison. The result at 39.700 seconds is Bronze, followed by a
    separate local record-entry screen.
  - **W3:** [MrSmashboy28, first ordinary result in the selected trace](https://www.youtube.com/watch?v=pPeIXP7n0Z0&t=16s).
    Shows the Vitz, automatic selection, mph and an ordinary 40.006
    failed result before later repeated-attempt activity. Only that first
    visible outcome is used here.
- Corroboration:
  - **S1:** [SCUS-94488 physical release catalogue](https://serialstation.com/titles/SCUS/94488).
    The serial identifies the Simulation Mode product, not a specific
    disc revision in the footage.
  - **S2:** [Period licence guide](https://gamefaqs.gamespot.com/ps/197469-gran-turismo-2/faqs/6972).
    Matches Toyota Vitz F '99, Gold and the need for the entire car to stop
    within the painted area. The guide's braking timing is a heuristic,
    not an admitted deterministic input.
- Claim IDs: GT2-001 to GT2-007.

## Mechanical decomposition

### Action Genes

- ACT-290: directly operate the supplied car's steering, throttle and
  brake. Automatic gearing is the selected setup (GT2-002, GT2-003).

### System Behaviour Genes

- SYS-320: vehicle motion resolves acceleration, speed, road support
  and braking distance. Damage, tyre and engine coefficients are
  outside this exercise (GT2-003, GT2-004).
- SYS-914: resolve the joint timed-stop rule from the stopping position,
  rest state and elapsed time (GT2-004, GT2-006).
- SYS-711: compare an elapsed stop result with the fixed ordinary medal
  bands. The slower documented stop reports a time without medal credit
  (GT2-005, GT2-006).

### Constraint Genes

- CON-647: lawful passing needs complete rest inside the goal area
  and a time that qualifies. The paint-entry event is insufficient
  (GT2-003 to GT2-006).

### Information Genes

- INF-204: read speed, gear and authored distance boards (GT2-003).
- INF-205: read the running clock and fixed B-1 targets during
  the live test, without a rival field (GT2-003, GT2-005).
- INF-251: the stopped time and resulting record or award are presented
  separately from the running view (GT2-005 to GT2-007).

### Objective Genes

- OBJ-184: pass one acceleration-and-braking exercise with the
  supplied vehicle (GT2-004 to GT2-007).

### Time Genes

- TIM-003: the vehicle motion and clock advance while the player
  chooses and applies inputs (GT2-003).

## Reproducible transitions

| Before | Action | Deterministic resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Countdown settles with a stationary supplied car | Apply throttle and keep the car on the straight | Speed and the running time increase as successive distance boards pass | The launch and braking point occur in live time | GT2-002, GT2-003 |
| Still moving near the marked zone | Apply the brake before the rectangle | The vehicle decelerates and can enter the painted area while still moving | Crossing the line does not settle the test | GT2-003, GT2-004 |
| Moving fully inside the zone | Keep braking until the supplied car reaches rest | The finish obtains a time for grading | The stop, rather than line passage, is the positional terminal | GT2-004 |
| Settled in the zone at 38.648 or 39.700 seconds | Let the ordinary result appear | The observed results are Gold and Bronze respectively | The settled time determines the grade | GT2-005 |
| Settled in the zone at 40.006 seconds on the first observed attempt | Let the ordinary result appear | A timed finish appears, followed by failure and no ordinary medal | Geometric success alone does not pass the test | GT2-006 |

## Strategic and experiential structure

The shortest accepted run balances entry speed and stopping distance. A
braking point is useful only if it both preserves enough approach speed
and leaves enough painted road for the whole car to stop. The distance
boards, speed and timer make that trade-off readable. The observed time
over threshold diagnoses a different problem from overrunning the zone.

## Replay and variation

The observed starts use the same test layout and three targets. The
driver's braking timing changes the elapsed result. The footage shows
Gold and Bronze and one failed ordinary stop. It does not establish
per-revision equality handling, an exact timeout or cumulative award
rules.

## Adjacent systems and history

The earlier reviewed [Gran Turismo B-1](gran-turismo.md) uses a
Mazda Demio and the stop-and-pass boundary recorded for that
analysis. This sequel's bounded demonstration uses the Vitz,
including separately observed timed medal classes. The car and
threshold changes are parameters. The newly documented grade
reuses a pre-existing system gene.

## Normalised genome

- Action: ACT-290.
- System Behaviour: SYS-320, SYS-711, SYS-914.
- Constraint: CON-647.
- Information: INF-204, INF-205, INF-251.
- Objective: OBJ-184.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `739` (`GAME-0001`–`GAME-0739`).
- Exact genome matches: none.
- Tied near matches: `GAME-0316` — Gran Turismo (`9 / 10 = 0.900000`).
- Supported combination subsets: none.
- Scan date: 2026-11-26.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Gran Turismo (GAME-0316)](gran-turismo.md) | ACT-290, CON-647, INF-204, INF-205, INF-251, OBJ-184, SYS-320, SYS-914, TIM-003 | Both scoped B-1 exercises settle on a qualifying complete stop beyond 1,000 metres. The older record follows a Mazda Demio to the accepted or disqualified result. Gran Turismo 2 uses a Vitz and its bounded evidence supports ordinary fixed medal bands as a separate grading step. This difference is between the accepted scopes. | Near, `0.900000`. |

## Taxonomy impact

Use the existing timed stop and fixed elapsed medal boundaries.
No existing definition changes. The evidence for a 40.006-second
failed stop separates the measured finish from ordinary grade credit.

## Negative results

- The 1,000-metre line is the approach to the stopping area.
  Driving across it at speed does not pass B-1.
- An in-zone stop without a qualifying time can have a settled
  reported result and no ordinary medal.
- B-1 credits a single test, independent of the full B licence.
- Numeric rest tolerance and equality at thresholds were not measured.

## Delta summary

Add the original North American Simulation Mode B-1 with an
independently displayed ordinary grade after the stopping predicate.

## New facts

- The finish remains uncredited while the car is moving across the line.
- A 38.648-second and a 39.700-second stop award different conventional
  grades. The observed 40.006-second stop yields failure.

## New genes

None. All ten are reused.

## New combinations

None. No verified combination is a proper subset of this signature.

## Taxonomy changes

None.

## Next recommended game

Continue Selection 065 with Isles of Sea and Sky on Windows.

## Why this game

The shared stop rule makes a direct sequel comparison possible,
while the discrete grade makes visible what changes after the same
type of positional finish.

## Review status

Reviewed 2026-11-26 for the bounded English Simulation Mode rules.
The serial identifies the North American product and no hardware,
pressing or memory-card verification is implied.
