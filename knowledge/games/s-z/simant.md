---
game_id: GAME-0888
slug: simant
game_title: SimAnt
analysis_status: reviewed
reviewed: 2026-12-05
combination_ids: []
gene_ids:
  action:
    - ACT-048
    - ACT-096
    - ACT-1050
  system:
    - SYS-123
    - SYS-549
    - SYS-2295
    - SYS-2296
  constraint:
    - CON-177
  information:
    - INF-179
    - INF-764
    - INF-765
  objective:
    - OBJ-431
  time:
    - TIM-003
---

# Game: SimAnt — the first food return to the black nest

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
A food ball can feed the current worker or become a carried object.
Return with a load to create a route other ants can sense, and leave the
resource inside the nest for the colony.

## Analysis scope

- Version / ruleset: commercial English Maxis SimAnt: The Electronic
  Ant Colony for DOS, 1991. The primary recording identifies DOSBox
  and displays the built-in Tutorial Game. The original disk image,
  executable revision and emulator settings are not authenticated by
  the recordings.
- Entry: begin the food lesson of the built-in Tutorial Game when the
  player already controls the Yellow Ant as a worker on the surface,
  with access to the existing black nest. The subsequent recruitment
  and scent demonstration corroborate another way to supply that
  same nest. The manual's Quick Game lesson and a separately labelled
  Full Game witness are used only for the shared foraging rules.
- Primary decision loop: locate a reachable food ball via the local
  view or map, command approach, read the Yellow Ant's current health
  against the visible warning line, eat if required, then pick up one
  further ball. Choose a safe return route, enter the nest and put
  down the carried ball. Loaded ants leave a cue that can guide
  subsequent foraging. Recruiting and releasing a group is an optional
  extension of the same food route.
- Success: the ball is visibly separate from the carrier within the
  black nest, with ordinary simulation control still available. The
  food return is the scoped supply result and is not a campaign win.
- Included: destination clicks on navigable terrain, access through an
  open nest entrance, one-object carry, hunger-dependent food outcome,
  local map and health comparison, scent marking and display, optional
  recruitment and release, and home deposition by a worker during live
  simulation. Autonomous local food use or storage is admitted without
  inferring exact allocation counts.
- Excluded: initial nest excavation, rock barriers, queen exchange,
  mating and yard takeover, combat coefficients, exact food scheduling,
  scent decay coefficients or exclusivity, the single-step Pause mode,
  personal death and rebirth, other ports and the Experimental Game.
- Direct-play status: no personal DOS or emulator session. The commercial
  edition is supported by the Maxis package and primary manual. The
  Tutorial and Full Game witnesses were checked by frame inspection in
  the background without audio. Their setup, exact simulation speed and
  seed are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SA-001 | Maxis released the commercial English DOS game in 1991. The primary witness displays the Maxis title and identifiable Tutorial Game window. The Quick Game lesson, supplied `TUTORIAL.ANT` Full Game save and built-in Tutorial Game are separate entry states. | Confirmed | Corroborated | High | P1, P2, W1 about 00:00–01:05 and window title. |
| SA-002 | A low-health Yellow Ant eats a food ball at the source. A later acquisition while healthy picks up a separate ball. The Tutorial points out the Yellow Health gauge and setpoint; the manual describes movement using energy and the warning level. | Observation | Corroborated | High | P2, Fine Dining and Food, Health, Energy; W1 about 02:45–03:25. No exact threshold value is measured. |
| SA-003 | The Yellow Ant responds to addressed destination clicks. A nourished worker can move with one held food ball, enter through the nest mouth and place the ball with a separate local double-click. The ball can be seen below ground after the worker is apart from it. | Observation | Corroborated | High | P2, Move Your Ant, Delivery and Picking Up and Putting Down; W1 about 03:19–03:57. |
| SA-004 | A food-bearing ant automatically deposits a scent along its trip home. Autonomous ants can follow this cue to locate food. The scent selector can show the trail without making that visibility a precondition for ants to sense it. | Observation | Corroborated | High | P2, I Smell Footsteps, Stuff You Find and Scent; W1 around 05:00–05:15 shows part of the field with the yellow trail overlay. W2 does not isolate the scent variable. |
| SA-005 | The controlled Yellow Ant can call a preset group to follow and release part or all. If freed near food, allied workers may resume autonomous hauling. Recruitment alone does not put food in the nest. | Observation | Corroborated | High | P2, Call Out the Cavalry, Recruiting/Releasing and Recruiting strategy; W1 about 04:18–04:55 demonstrates a recruited group. Maximum control radius is not measured. |
| SA-006 | Food can leave the source and appear as separate pieces in the nest as the simulation continues. The manual distinguishes storage from feeding a needy member and provides a separate History graph for the current nest food count. | Observation | Corroborated | High | P2, Food and Energy and History Window; W1 about 03:48–03:57 shows the dropped ball, W2 about 04:30–05:28 shows changing food in the black nest of a Full Game. No whole-colony exact stock delta inferred from W2. |

## Basic data

- P1: [Digital Game Museum, Maxis boxed copy 2010.001.007](https://www.digitalgamemuseum.org/collection/items/show/9).
  The package includes the manual and quick-start guide. The museum
  identifies Maxis, English, DOS and 1991. The edition link describes
  the preserved product.
- P2: [Maxis SimAnt manual, DOS edition](https://www.gamesdatabase.org/Media/SYSTEM/Microsoft_DOS/Manual/formated/SimAnt_-_The_Electronic_Ant_Colony.pdf).
  The opening tutorial covers the foraging trip, food pickup, one load,
  return and scent. The Yellow Ant controls and History Window sections
  distinguish carrying from immediate consumption, recruitment from
  release and stored food from surface food. The manual uses a
  separately named Full Game save in the yard lesson.
- W1: [Squakenet's DOSBox Tutorial Game](https://www.youtube.com/watch?v=V8dK6WbgKd4&t=142s),
  published May 2014. It shows the tutorial's two food outcomes, entry
  with a green load, a green ball in the tunnel as the actor moves on,
  a recruited group and the scent display. Native instructional
  overlays identify the intended local actions.
- W2: [GamerZakhXL's separate full-game playthrough](https://www.youtube.com/watch?v=MQTze0CF6kg&t=270s),
  November 22, 2025. Surface and nest views in the observed early section
  show black ants and growing groups of food pieces within the nest.
  It corroborates shared supply behaviour rather than the Tutorial
  prompts or exact DOS revision.
- Family: `FAM-015`. One directly commanded worker changes the route
  information used by other autonomous agents. They can also be led
  in a group and released separately from normal foraging.

## Mechanical decomposition

### Action Genes

- `ACT-048` — Acquire a single ball when the actor carries it rather
  than eats it, move with it, then put it down at a selected nearby
  point in the nest. SA-002–SA-003.
- `ACT-096` — Click a reachable point or existing nest opening and
  issue a destination for the Yellow Ant. SA-003.
- `ACT-1050` — Recruit a group using the Yellow Ant's preset commands,
  direct the leader and release some or all of the following group
  to resume work. SA-005.

### System Behaviour Genes

- `SYS-123` — The worker traverses an intervening route after a
  destination command. This does not guarantee a path through blocked
  dirt or safety from intervening threats. SA-003.
- `SYS-549` — Other foragers take discrete portions from the map and
  return with their own load to supply the nest. This is distinct
  from the first manually placed load. SA-004–SA-006.
- `SYS-2295` — Food-bearing homeward movement leaves a spatial scent
  cue. A later worker can use that cue without being in the leading
  ant's recruited group. SA-004–SA-005.
- `SYS-2296` — The current personal health state resolves food contact
  as eating and recovery or as a portable resource at an eligible
  empty carry position. SA-002–SA-003.

### Constraint Genes

- `CON-177` — The Yellow Ant can carry only one food ball at a time.
  A different load requires an empty carry position. SA-003.

### Information Genes

- `INF-179` — Local and patch views show surface food clusters and
  obstacles, the entrance and traversable tunnel. SA-002–SA-003.
- `INF-764` — The selected scent layer exposes an already existing
  trace to the player. Hidden display is not absence of a scent
  input to the other ants. SA-004.
- `INF-765` — The health gauge and its warning line expose the current
  condition relevant to the eat-or-carry branch. SA-002.

### Objective Genes

- `OBJ-431` — Deliver a carried food ball into the live colony's nest
  and leave it available as a separate object. Arrival at the entrance
  or personal recovery alone does not finish this supply trace. SA-003, SA-006.

### Time Genes

- `TIM-003` — In the running simulation, other ants and surface hazards
  continue moving while the player addresses the Yellow Ant and the
  retrieved food. The manual's single-step mode is outside this live
  rule boundary. SA-003–SA-006.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| Yellow Ant on the surface, food not centred | Locate green food in the patch view, return to the Edit view and issue a destination | The worker approaches the resource along traversable terrain. Selecting a patch view is not a resource award. | SA-002–SA-003 |
| Yellow health below its comparison line | Approach eligible food and perform the local food interaction | The food is eaten and the actor recovers rather than leaving with a separate load. The guided lesson shows the branch before the first carry. | SA-002 |
| Yellow Ant has recovered and has room for a load | Double-click another food ball and issue a return destination | One ball is carried. Homeward movement leaves a trail. The view option exposes the trail without producing a new one. | SA-002–SA-004 |
| Worker with a load reaches the open anthill | Enter the black nest, double-click to put the load down and move away | The separate green ball is visible below ground while the worker can continue. This is the first settled local supply change. | SA-003, SA-006 |
| Black ants can forage in the same area | In the manual's variation, call a group, bring it near food and release it; otherwise let workers follow the scent | Workers can retrieve individual balls and build the nest supply independently. They are neither direct player bodies nor guaranteed deposits when merely recruited. | SA-004–SA-006 |

## Strategic and experiential structure

One trip serves two distinct ends. Eating is useful to the controlled
worker but consumes the item without transferring a stock unit. Carrying
changes the colony's available food once the player puts the item down.
On the way home it also writes information available to autonomous
foragers. The player can strengthen the route by finding food and showing
where to get it instead of individually commanding every acquisition.

## Replay and variation

Sources and threats may be encountered at different positions. W1 shows
an assisted first trip with a visible instructional threshold. W2 shows
the shared stock building in a live Full Game rather than a replay of
that guided start. Recruitment and scent cues differ in whether an ant
follows the leader or follows a deposited field state. No numeric claim
is made about how reliably individual agents follow a given scent lane.

## Adjacent systems and history

The game applies related worker rules across several modes, but the
manual's longer scenarios proceed to breeding, new patches and the
red colony. Resource effects in those systems are separate modules.
The readout for nest stock is an independent indicator. The visual
result used here establishes a deposit without estimating colony growth
or an immediate global score change.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-048`, `ACT-096`, `ACT-1050` | One ball, directed route and recruited group control |
| System Behaviour | `SYS-123`, `SYS-549`, `SYS-2295`, `SYS-2296` | Destination travel, autonomous return, scent trail and health-conditioned food use |
| Constraint | `CON-177` | One carried food ball at a time |
| Information | `INF-179`, `INF-764`, `INF-765` | Local geometry, optional scent cues and the visible health threshold |
| Objective | `OBJ-431` | Settle one local food deposit in the home nest |
| Time | `TIM-003` | Live colony and surface movement during the return |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `887` (`GAME-0001`–`GAME-0887`).
- Exact genome matches: none.
- Tied near matches: `GAME-0742` — Guardian Heroes (`2 / 17 = 0.117647`); `GAME-0743` — Still Wakes the Deep (`2 / 17 = 0.117647`); `GAME-0757` — Mina the Hollower (`2 / 17 = 0.117647`).
- Supported combination subsets: none.
- Scan date: 2026-12-05.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0742` — Guardian Heroes | `INF-179`, `TIM-003` | Both expose the playable area and let the player act during changing local conditions. Guardian Heroes reads enemy alignment across depth lanes and attacks to escape. SimAnt issues worker destinations, deposits a physical food load and leaves a cue for other agents. | Near, `0.117647` |
| `GAME-0743` — Still Wakes the Deep | `INF-179`, `TIM-003` | Both use visible live approach geometry. The under-rig crossing is resolved with grip recovery and a far landing. The ant crosses a nest mouth with a load, has to deposit it separately, and can guide later foragers with the path it took. | Near, `0.117647` |
| `GAME-0757` — Mina the Hollower | `INF-179`, `TIM-003` | Both display surface geometry while movement and local conditions proceed. Mina changes collision by burrowing to bypass an intact fence and emerges in the east pocket. SimAnt follows an open nest entrance and changes supplies after entering. It does not use a short burrow power to bypass an obstruction. | Near, `0.117647` |

## Taxonomy impact

Route information is attached to a carrier's successful homeward path,
not supplied by a permanent order. The display and the autonomous use
of this trace are separable. The health cue predicts whether a food ball
will remain portable. The supply objective is recorded at the actual
nest deposit rather than at pickup, entry or global colony victory.

## Delta summary

The foraging trip changes a portable food item's location and the
information field used by other ants. These outputs are mechanically
separate from one worker's personal nourishment and from recruitment.

## New facts

- SA-002 shows different food outcomes before and after personal recovery.
- SA-003 and SA-006 distinguish pickup, nest entry and available food inside.
- SA-004 separates the temporary trail from the player-only display toggle.
- SA-005 distinguishes taking a group with a leader from freeing it to
  resume local work.

## New genes

- `ACT-1050` — Call a preset cohort to follow, then release it to autonomous work.
- `SYS-2295` — Food return lays a spatial cue that guides later autonomous collectors.
- `SYS-2296` — Hunger resolves the same food interaction as eating or carrying.
- `INF-764` — Select a view of the existing trace used by autonomous collectors.
- `INF-765` — Show the current needs value and setpoint governing food use.
- `OBJ-431` — Land an acquired food unit inside the live colony supply.

## New combinations

- None. The genome contains no verified proper combination subset.

## Taxonomy changes

- [Taxonomy Change 626](../../../research/taxonomy-changes/TAXONOMY_CHANGE_626.md).

## Negative results

- A successful personal meal is not a nest delivery. Nest entrance
  crossing is not an automatic substitute for unloading the Yellow Ant.
- Recruitment is not the same operation as depositing a scent trail;
  hiding the trail display does not remove the scent.
- The built-in Tutorial Game is not the `TUTORIAL.ANT` Full Game save.
  No exact executable build or carry route for every port is inferred.

## Follow-up

This closes Selection 082 and the 888-game horizon. The research plan
requires a newly approved selection before another game unit starts.
