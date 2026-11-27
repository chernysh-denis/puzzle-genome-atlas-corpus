---
game_id: GAME-0763
slug: the-talos-principle-2
game_title: "The Talos Principle 2"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-048
    - ACT-960
  system:
    - SYS-061
    - SYS-192
    - SYS-2078
  constraint:
    - CON-136
    - CON-233
  information:
    - INF-001
  objective:
    - OBJ-025
  time:
    - TIM-002
---

# Game: The Talos Principle 2 — route beams and hold two plates in RGB Shifting

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Beam colours, two input links, two pressure plates and the room
layout are parameters of the reviewed first Grasslands fixture.

## Analysis scope

- Version / ruleset: released English PlayStation 5 base game,
  first published 2 November 2023. Grasslands Ring (East 1),
  numbered puzzle 1, RGB Shifting. The lead recording is attributed
  to PS5. The capture's exact installed build is unverified.
- Structured analysis target: `PLAT-PLAYSTATION-5`; see
  [platform metadata](../../platforms/games.json).
- Entry: cross the purple entrance boundary into RGB Shifting before
  moving the installed converter. Red plus blue currently feeds the
  green receiver. Its blue field is open, while the final field
  behind the empty plates and the two cube alcoves are closed.
- Primary decision loop: carry the reusable converter, change its
  selected sources and receiver, and set it down to make a working
  link. Use blue plus green for the red receiver and red plus green
  for the blue receiver. Extract each cube before reusing the converter.
  Restore red plus blue to power the green receiver. Leave both cubes
  on their separate plates and use the Progress Wheel's hand scanner.
- Positive exit: the final field is traversable, the player uses the
  hand scanner and the Progress Wheel opens and releases the blue fire
  that credits this room. Stop at that visible local award.
- Negative branch: lifting the original converter interrupts its
  route. One occupied plate leaves the inner field blocking the
  wheel even after the green-controlled field has opened.
- Included: the movable converter, its three pairings, the
  corresponding visible receivers and blue access fields, the two
  portable cubes, continuous pressure, and the scanner's local credit.
- Excluded: the older calibration sigils, the next room, regional
  bridge construction, the tower, optional puzzles and flames, using
  a Prometheus Spark to skip, later converter chaining and interference,
  reset persistence, timing or collision tolerances, the demo, ports
  and Road to Elysium.
- Direct-play status: no personal console execution or controller
  input. Reviewed official product material and released-game footage
  as background frames without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| TTP2-001 | The commercial PlayStation 5 base game shipped on 2 November 2023. The witnessed room is the released first numbered Grasslands puzzle. | Confirmed | Corroborated | High | P1–P3; W1 45:45–45:53; W2 0:06–0:12 |
| TTP2-002 | The player lifts the placed converter, changes the addressed source and receiver set while carrying it and commits another route by setting it down. The active receiver and its field depend on the working arrangement. | Observation | Corroborated | High | W1 45:53–46:14; W2 0:12–0:23; G1 |
| TTP2-003 | In this room, simultaneously supplied blue plus green yields red, red plus green yields blue, and red plus blue yields green. The result is routed to a compatible receiver. | Observation | Corroborated | High | W1 46:09–46:14, 46:24–46:33, 46:37–46:42; W2 0:16–0:42; G1 |
| TTP2-004 | The red and blue fields protect separate cubes. A retrieved cube stays outside its alcove when the converter is moved. Restoring the green path makes the pair of floor plates reachable. | Observation | Corroborated | High | W1 46:14–46:18, 46:29–46:44; W2 0:22–0:42; G1 |
| TTP2-005 | Both separate plates must be occupied to disable the remaining blue field. In both traces the field is still closed with only one cube seated, then opens during the second placement. | Observation | Corroborated | High | W1 46:43–46:47; W2 0:43–0:47 |
| TTP2-006 | Crossing the opened field gives access. The local credit occurs on explicit use of the hand scanner, followed by the opening wheel and blue fire. | Observation | Corroborated | High | W1 46:47–46:56; W2 0:47–0:53; G1 |

## Basic data

- Developer: Croteam. Publisher: Devolver Digital.
- Platform and edition: PS5 commercial base game; reviewed
  English interface. Neither a trial session nor DLC mechanics
  are part of this room evidence.
- Mechanical families: FAM-013 for delivered cubes acting on
  addressed fixtures and FAM-017 for the ordered extraction,
  route restoration, dual pressure and completion sequence.
- Checked 2026-11-27.

### Sources and limits

- P1. [PlayStation product and release page](https://www.playstation.com/en-gb/games/the-talos-principle-2/).
  Lists the PS5 base game and launch date, and separately lists
  later bundles and Road to Elysium.
- P2. [Standalone PlayStation Store listing](https://store.playstation.com/en-gb/product/EP3643-PPSA05888_00-1760628099831063).
  Verifies the base product and the supported English interface.
- P3. [Devolver's launch announcement](https://www.devolverdigital.com/propaganda/GLaDOS-takes-on-The-Talos-Principle-2).
  Identifies the 2 November commercial PS5 launch and describes
  cubes, pressure pads and beams as puzzle fixtures.
- W1. [Swiss Gamers HQ, PS5-attributed playthrough](https://www.youtube.com/watch?v=RrOuTbGkelI&t=2745s).
  A continuous segment identifies RGB Shifting and shows all
  three beam routes, cube extraction, the remaining field with
  one plate occupied, both plates, palm contact and the award.
  The description attributes the capture to PS5 and controller
  prompts are visible. The capture does not identify its build.
- W2. [Bora Lá Jogar, release-period Grasslands recording](https://www.youtube.com/watch?v=elUE8Ea-4Ho&t=7s).
  The 3 November 2023 footage follows the same room with mouse
  prompts. It corroborates the sequence without establishing a
  second PS5 capture or complete platform equivalence.
- G1. [Leeuw and Koot's illustrated solution](https://mysterymanor.net/walkthroughs/Talos_Principle_2/03_East_1_Grassland/grassland_1.htm).
  Independently traces the arrangements and the hand scanner's
  fire. Used as corroboration rather than console evidence.

## Mechanical decomposition

### Actions

- `ACT-008`: navigate the controlled body between converter,
  opened alcoves, plates and wheel. The gating of that traversal
  is represented separately. TTP2-002, TTP2-004–TTP2-006.
- `ACT-048`: lift, carry and set down one reachable rigid object.
  The converter and both cubes can be moved this way.
  TTP2-002, TTP2-004, TTP2-005.
- `ACT-960`: prepare or remove addressed source and receiver
  links on a held relay, then install it to commit the present
  connection set. Carrying and selecting endpoints are distinct
  actions. TTP2-002, TTP2-003.

### System behaviours

- `SYS-2078`: a working converter takes two differently typed
  live inputs and makes the complementary output from the
  scoped three-channel set. It changes output type rather than
  duplicating either input. TTP2-003.
- `SYS-192`: the receiver reads the delivered matching signal
  and the linked field changes operating state without another
  switch interaction. Reconfiguration withdraws the prior signal.
  This is beam signalling rather than the delivery of a fuel
  resource. TTP2-002–TTP2-004.
- `SYS-061`: sustained occupancy holds the linked inner field
  open. Here its parameter is the conjunction of two distinct
  pressure regions. The observed one-cube and two-cube states
  distinguish that condition without claiming exact delay.
  TTP2-005.

### Constraints

- `CON-233`: the source and receiver must be joined by a working
  compatible route. Picking a colour or looking towards a
  receiver does not deliver a signal. No exact ray-blocking or
  distance rule is inferred. TTP2-002, TTP2-003.
- `CON-136`: extract the addressed cubes before changing the
  relevant access state, maintain the restored green route and
  hold both plates to reach the fixed scanner. The earlier
  states are still required at the next step. TTP2-004–TTP2-006.

### Information, objective and time

- `INF-001`: the camera exposes source and receiver colours,
  selected endpoints, live beams, open fields, the pressure
  regions and the scanner's visible result. It does not
  forecast all possible beam paths. TTP2-002–TTP2-006.
- `OBJ-025`: activate the puzzle-gated fixed progress fixture
  with the controlled body. The credited fire belongs to this
  room and does not have to be carried as an inventory object.
  TTP2-006.
- `TIM-002`: the player can inspect, carry and rearrange at
  their own pace. Beam and plate responses follow their
  conditions, without evidence of a room deadline.
  TTP2-002, TTP2-004–TTP2-006.

## Reproducible transitions

| Prior state | Input | Observed successor | Evidence |
| --- | --- | --- | --- |
| Green receiver fed by placed converter | Pick up the converter to rewire it | The green route is interrupted. The held device offers endpoint-selection and placement commands. | W1 45:53–46:05; W2 0:12–0:17 |
| Blue and green sources selected | Select red receiver and set down the converter | A red beam feeds that receiver and the red-controlled alcove opens. Carry its cube outside. | W1 46:09–46:18; W2 0:16–0:25 |
| First cube outside, red route in use | Switch to red and green sources and the blue receiver | The blue route exposes the other cube. The first cube remains available outside. | W1 46:18–46:35; W2 0:25–0:36 |
| Both cubes outside, plates behind the green-controlled entry | Restore red and blue inputs and the green receiver | The plate approach is open. The separate inner field still blocks the wheel. | W1 46:36–46:43; W2 0:36–0:43 |
| Only one plate occupied | Seat a second cube on the other plate | With both plates held the inner field opens, exposing the wheel and enabling traversal. | W1 46:43–46:47; W2 0:43–0:47 |
| Wheel accessible, scanner idle | Touch the scanner | The iris opens and the blue fire appears. The room has been credited. | W1 46:47–46:56; W2 0:47–0:53 |

## Strategic and experiential structure

One converter can provide one chosen output at a time in this
room. Treat opening each cube alcove as temporary access to a
transportable resource. Moving the cube to the shared approach
retains the result through later rewiring. The green field and the
two plates are separate conditions, so the player can diagnose a
closed inner field by inspecting the plates before changing the beam
again.

## Replay and variation

The recordings differ in speed, camera angle and intermediate carry
positions. They converge on the same three colour pairings, delivery
to two plates and hand-scanner use. The recorded route is one
reproducible solution. The review does not require a fixed order for
the two alcoves or infer an exhaustive set of alternatives.

## Adjacent systems and history

The initial *The Talos Principle* entry analyses a sigil and exact
cover gate packet. Here the progress reward follows a spatial
dependency through a reconfigurable converter and occupancy gates.
The opening boot sequence and the later regional tetromino bridge
are not prerequisites within this analysed room.

## Normalised genome

- Action: ACT-008, ACT-048, ACT-960.
- System Behaviour: SYS-061, SYS-192, SYS-2078.
- Constraint: CON-136, CON-233.
- Information: INF-001.
- Objective: OBJ-025.
- Time: TIM-002.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `762` (`GAME-0001`–`GAME-0762`).
- Exact genome matches: none.
- Tied near matches: `GAME-0111` — Myst (`5 / 13 = 0.384615`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Myst (GAME-0111)](../m-r/myst.md) | ACT-008, CON-136, INF-001, OBJ-025, TIM-002 | Both make the player read a visible fixture, reach a fixed local progress award through dependencies and work at their own pace. The scoped Myst route exposes a linking book through captive controls and authored mechanism changes. RGB Shifting reconfigures a portable beam converter and leaves transported cubes on two live floor plates before activating the wheel. | Near, `0.384615`. |

## Taxonomy impact

Add explicit carried-relay endpoint assignment and complementary
two-input signal synthesis. Nine existing rules are reused.
See [TAXONOMY_CHANGE_505](../../../research/taxonomy-changes/TAXONOMY_CHANGE_505.md).

## Negative results

- The initial green link provides access to the plates, not their
  occupied state. A single seated cube does not open the inner field.
- The exposed Progress Wheel remains idle until the hand contact.
- No contact puzzle is coded as automatic entry credit, a pressure
  latch, a spent cube or a room countdown.

## Delta summary

Add the released PS5 RGB Shifting room, from its prewired entry
to the first credited local fire.

## New facts

- The player uses one converter in three live configurations.
  The two transported cubes preserve useful progress when the
  converter is reused.
- Both pressure inputs open the final field before the scanner
  independently credits the puzzle.

## New genes

ACT-960 and SYS-2078.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

One action and one system behaviour. See
[TAXONOMY_CHANGE_505](../../../research/taxonomy-changes/TAXONOMY_CHANGE_505.md).

## Next recommended game

Continue Selection 067 with Prince of Persia on the original
commercial Apple II release. Follow one bounded early ledge or
pressure-fixture route.

## Why this game

One early room distinguishes physical transport, editable signal
connections, a three-type conversion and a local credited goal
within a short, independently witnessed route.

## Review status

Reviewed 2026-11-27. The released PS5 product, attributed capture
and independent recording support the bounded room. Exact installed
build and unobserved geometry, timing and reset cases remain open.
