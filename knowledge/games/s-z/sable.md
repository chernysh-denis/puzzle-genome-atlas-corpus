---
game_id: GAME-0895
slug: sable
game_title: Sable
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-089
    - ACT-680
    - ACT-1054
    - ACT-1055
  system:
    - SYS-661
  constraint:
    - CON-534
  information:
    - INF-258
  objective:
    - OBJ-026
  time:
    - TIM-003
---

# Game: Sable — the Power Supply approach in Ewer

Use the canonical [vocabulary, genome signature and comparison
rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary). Parameters describe
gene instances.

## Analysis scope

- Version / ruleset: English commercial release for Xbox Series X|S,
  released September 23, 2021. Microsoft product ID `9MZ4V4RG0W81`.
  The exact patch of the recorded Xbox Series X play is unverified.
- Structured analysis target: PLAT-XBOX-SERIES. The window is the
  Power Supply branch of Ships of Old in Ewer, with the Gliding Stone
  already activated. The other two branches of the quest are excluded.
- Primary decision loop: use the high wreck as a bearing, work around the
  foot of its rock formation until a lower approach is available, and
  climb in stages using ledges and stairs. Use the gained height for
  a steered descent across the break to the debris. Follow the red cables
  to a pipe and collect the Power Supply.
- Entry and exit: start at Sizo's overlook after accepting Ships of Old
  and receiving the Navigator. End on collection of the Power Supply
  inside the wreckage's pipe, before any return to camp.
- Included: visual landmarks, aiming an optional Navigator marker in the
  world, on-foot steering, attached climbing and stamina, ledges as
  recovery opportunities, launching and steering a descent with the
  activated Gliding Stone, identifying and collecting the component.
- Excluded: recharging the stone in Whispering Stones, reducing fall
  damage automatically in other circumstances, Chum stamina upgrades,
  purchasing maps, the old dam and Atomic Calibrator routes, beetle
  collection, riding and assembling Simoon, speedrun methods and the
  wider Gliding rite.
- Potential scoped modules: examine the dam's battery-and-door
  dependency, or compare the two documented Atomic Calibrator routes.
- Direct-play status: no independent Xbox session. Reviewed muted frames
  from attributed commercial Xbox Series X footage and a separately
  credited commercial route guide. The latter does not identify its
  recording hardware. Launch-era guides and a retail Series X review
  corroborate the route and inputs within the stated evidence limits.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SBL-001 | Shedworks developed and Raw Fury published the commercial Xbox Series X and Series S editions in September 2021. The Power Supply route uses the activated stone during Ships of Old, before completion of the hoverbike. | Confirmed | Corroborated | High | P1, P2, W1 22:30–23:50, 28:50–33:55, S1, S2 |
| SBL-002 | The large wreck on the rock formation sets the bearing before the local route is visible. At Sizo's overlook, the Navigator can place a marker by aiming into the scene. On the approach, low shelves and vegetation show where the hillside can be climbed. | Observation | Corroborated | High | W1 31:24–33:55, W2 03:57–05:58, S1, S3 |
| SBL-003 | Direct movement into a reachable wall can enter climbing without a separate grab button. Movement while attached spends stamina. A ledge allows departure from the wall and a fresh climbing leg. A climb that runs out of usable stamina can end before the next lip. | Observation | Corroborated | High | W1 25:23–25:35, W2 04:00–05:50, S2, S4, S5 |
| SBL-004 | After takeoff the acquired stone encloses Sable in a visible sphere, allowing her to steer a slow descent onto a reachable neighbouring shelf. The route crosses from the elevated stair approach toward the wreckage this way. | Observation | Corroborated | High | P1, W1 22:50–24:30, W2 06:27–06:34, S1, S2 |
| SBL-005 | The cables identify the relevant part of the debris field. A reachable pickup inside the adjacent hollow pipe advances Ships of Old while the bike assembly and the two other part searches remain separate. | Observation | Corroborated | High | W2 06:35–06:47, S1, S2 |

## Basic data

- Developer: Shedworks. Publisher: Raw Fury.
- Analysis target: `PLAT-XBOX-SERIES`, Microsoft product `9MZ4V4RG0W81`.
- Mechanical family: `FAM-007`, physics and object manipulation.
  Traversal depends on contact, support, exertion and steerable descent.
- Primary sources checked December 7, 2026:
  - **P1:** [Xbox Store listing for the full game](https://www.xbox.com/en-us/games/store/Sable/9MZ4V4RG0W81).
    Gives the platform, date, credits and the separate climbing and
    gliding capabilities.
  - **P2:** [Raw Fury's commercial launch announcement](https://rawfury.com/sable-launches-today-enter-the-breathtaking-world-of-midden-on-xbox-and-pc/).
    Confirms the Xbox Series X|S release and locates the exploration loop
    within the full game.
- Main witnesses:
  - **W1:** [DrunkFlipper, Xbox Series X opening](https://www.youtube.com/watch?v=qb2hpQf_mrU).
    Shows the activated stone and a glide on the return to camp, wall
    traversal and the introduction to Sizo's navigation tool. At
    about 32:03 a world-space marker is visible in the navigation
    tutorial. Near the end of the recording the player aims at the
    structures seen from the tower. This part supplies the Xbox
    control and preparation witness.
  - **W2:** [ChromaGlitch, Power Supply route](https://www.youtube.com/watch?v=jTgTTYEA3J4&t=237s).
    Around 04:00–05:50 the player ascends low walls and shelves with
    vegetation underneath the rock tower. The stair and upper platforms
    are reached around 06:03–06:27. A visible amber orb crosses into the
    debris section around 06:30. The red cables and round pipe are
    reached around 06:38. At about 06:44 the Ships of Old update appears
    inside the pipe after collection. This recording supplies the route,
    and its capture platform is unspecified.
- Corroborating sources:
  - **S1:** [GamesRadar's release-window Ships of Old guide](https://www.gamesradar.com/sable-hoverbike-parts-ships-of-old-where/).
    Describes the rear approach, shelves, vines, staircase, glide and
    component pickup near the cables.
  - **S2:** [Gamepur's release-day branch guide](https://www.gamepur.com/guides/how-to-find-the-bike-parts-in-sable).
    Corroborates the wing landmark, using the Xbox jump control for the
    glide, and the item inside a tunnel.
  - **S3:** [Hey Poor Player's commercial Xbox Series X account](https://www.heypoorplayer.com/2021/09/29/sable-review-xbox-series-x/)
    and [Twinfinite's launch-era Navigator account](https://twinfinite.net/guides/sable-remove-navigator-map-markers-how-to/).
    Corroborate free climbing and setting a navigation marker in the
    scene, distinct from opening the map.
  - **S4:** [GamesRadar's release-window climbing notes](https://www.gamesradar.com/sable-tips/)
    describe expenditure while climbing, stopping mid-climb and recovery
    outside the climbing state.
  - **S5:** [GameSpew's released-game review](https://www.gamespew.com/2021/09/sable-review/)
    and [Gamereactor's released-game review](https://www.gamereactor.eu/sable-review/)
    document attachment from movement into compatible geometry and
    the consequence of exhausting stamina.
- Claim IDs: SBL-001–SBL-005.

## Mechanical decomposition

### Action Genes

- ACT-008: choose a manual approach around the foot of the wreck's
  rock formation and control travel between successive rests (SBL-002).
- ACT-089: collect the Power Supply within reach inside the debris
  pipe, removing it from the scene and advancing the quest (SBL-005).
- ACT-680: activate the acquired stone in air and steer its descent
  toward the lower surface holding the wreckage (SBL-004).
- ACT-1054: move into a reachable wall to start attachment and
  steer the ordinary climb to the next usable shelf (SBL-003).
- ACT-1055: aim the Navigator at a visible place from Sizo's overlook
  and set a bearing marker for a later, manually chosen approach
  (SBL-002).

### System Behaviour Genes

- SYS-661: contact, compatible surfaces and usable stamina resolve
  gradual ascent, topping out, or release before the next support.
  Grounded rests let Sable resume the route with a renewed reserve
  (SBL-003).

### Constraint Genes

- CON-534: remaining usable stamina and compatible geometry bound
  continuous climbing. Take a lower shelf for support when a single
  direct ascent would demand more reach (SBL-003).

### Information Genes

- INF-258: the wall, broken tier profile, vegetation and visible
  exertion indicator help the player choose the next local rest.
  The large wing provides orientation without revealing the path
  around its base (SBL-002, SBL-003).

### Objective Genes

- OBJ-026: make the debris shelf traversably reachable, then reach its
  pipe on foot so that the Power Supply is available to collect
  (SBL-004, SBL-005).

### Time Genes

- TIM-003: while attached and moving, spend stamina as the body climbs.
  Once over the gap, descent advances as the player steers toward a
  landing. The quest does not add a countdown (SBL-003, SBL-004).

## Reproducible transitions

| Before | Action | Resolved state | Evidence |
| --- | --- | --- | --- |
| Ships of Old active at the tower and the stone already activated | Identify the high wreck, optionally place a Navigator marker | Keep a bearing while choosing an on-foot approach to the rock base | SBL-001, SBL-002 |
| Direct route faces a tall section of cliff | Go around to the shorter wall and steer up, using a shelf for support | Reach higher ground without spending the entire ascent as one uninterrupted grip | SBL-002, SBL-003 |
| The high stair path ends at a break toward a debris shelf | Take off and deploy the stone in air while steering toward the shelf | The bubble slows the descent and Sable regains support amid the wreckage | SBL-004 |
| Red cables and the round conduit are visible in the debris | Follow the cables and interact with the component in the pipe | Ships of Old records the Power Supply and Sable remains in the area | SBL-005 |

## Strategic and experiential structure

The visible wreck establishes the destination from far away, but
the usable first step is behind its cliff. Each intermediate support
lets the player reconsider the remainder without losing the height
already gained. The stone converts height into horizontal reach.
For this branch, a player plans a climb to create the starting
conditions for the glide, then reads the cables at the landing.

## Replay and variation

Different approach lines can use different ledges at the same rock,
and the marker is optional where the structures remain visible.
Running a reserve down early can force another attempt from lower
ground. The observed route uses the stairs and the visible shelf to
reach the pipe without any stamina upgrade requirement being established.

## Adjacent systems and history

[Cairn](../a-f/cairn.md) also asks the player to read natural support and
keep enough usable exertion to reach the next rest. Its individually
chosen contacts and piton protection govern how the player climbs
and survives a fall. Sable uses directional wall contact and turns a
high landing into a launch point for a separate steerable glide.

## Normalised genome

- Action: ACT-008, ACT-089, ACT-680, ACT-1054, ACT-1055.
- System Behaviour: SYS-661.
- Constraint: CON-534.
- Information: INF-258.
- Objective: OBJ-026.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `894` (`GAME-0001`–`GAME-0894`).
- Exact genome matches: none.
- Tied near matches: `GAME-0646` — Cairn (`6 / 17 = 0.352941`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Cairn (GAME-0646)](../a-f/cairn.md) | ACT-008, CON-534, INF-258, OBJ-026, SYS-661, TIM-003 | Read the terrain, manage stamina and reach grounded support in both. Cairn asks for explicit limb placements, safety anchors and recovery after damaging impact. Sable attaches by directional contact, then steers a descent toward wreckage for a quest pickup. | Near, `0.352941`. |

## Taxonomy impact

Eight genes reused and two added. Climbing legality and exertion reuse
existing rules. The novel actions distinguish entering a climb through
directional contact from requesting a separately held grip, and placing
a navigation marker by sight from marking a location in a map view.

## Negative results

- The high wreck identifies the bearing but does not identify the
  usable first approach from underneath.
- The Navigator does not plan a path up the mountain or pilot Sable
  to the marker.
- Ordinary climbing is limited by surface geometry and useful
  stamina. Pausing mid-climb can preserve the current amount, while
  recovery is available after leaving the climbing state.
- The sphere's observed passage is a steered descent. It does not
  erase the need for sufficient starting height.
- The item pickup advances only the local branch, with the hand-in
  and later bike assembly outside the window.
- The source coverage does not establish exact stamina costs, a
  complete list of compatible surfaces or binary parity across builds.

## Delta summary

From a visible high wreck, find a low approach and regain support
between stamina-bounded climbs. Use the obtained height to glide to
separated debris and collect the component from a pipe.

## New facts

Directional contact enters climbing without a separate held grip
control. An optional sightline marker helps the player keep a bearing
without replacing route choice. A climb and a glide provide different
parts of the same approach.

## New genes

- ACT-1054 — Move into a surface to start a stamina-bounded climb.
- ACT-1055 — Place a personal bearing marker by aiming at the visible world.

## New combinations

None. The scan found no supported proper subset.

## Taxonomy changes

[Taxonomy Change 633](../../../research/taxonomy-changes/TAXONOMY_CHANGE_633.md)
records the two new input boundaries and the reused exertion model.

## Follow-up

Verify the dam's zone mechanism separately from the control-panel
pickup, with an explicitly identified commercial Xbox recording.

## Next recommended game

`GAME-0896` — Gunstar Super Heroes, commercial Game Boy Advance release.
