---
game_id: GAME-0815
slug: wario-world
game_title: Wario World
analysis_status: reviewed
reviewed: 2026-12-02
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-295
    - ACT-997
  system:
    - SYS-2179
    - SYS-2180
  constraint: []
  information:
    - INF-215
  objective: []
  time: []
---

# Game: Wario World — First steel hatch in Greenhorn Ruins

## Analysis scope

- Version / ruleset: original commercial North American Nintendo GameCube
  disc rules, released in 2003. Nintendo's launch table places the Americas
  release on June 23. The principal play recording identifies its version
  as NTSC GameCube. The recording does not display a disc revision or product
  serial. The later Nintendo Classics edition for Switch 2 is outside the
  analysis.
- Entry and exit: use an ordinary file with Greenhorn Ruins unlocked. Begin
  where the short staircase from the lower passage opens into the first
  courtyard of blue-topped urns. Stop at the first playable view on the
  cloud platforms reached through its steel trapdoor.
- Primary decision loop: read the raised steel rim and the surrounding
  enemies. Close on one urn-side enemy and use punches or a Dash Attack
  until it is knocked out. Pick up the body, carry it to the hatch and
  align above its footprint. Jump and use the downward Piledriver while
  still holding it. Check the transition into the cloud room.
- Completion: the first steel hatch accepts the carried impact and the
  game transfers Wario into the room above the clouds. The ordinary
  staircase remains an alternative route out of the courtyard.
- Included: local movement and jumps, direct attacks to prepare a
  pickup, the temporary unconscious enemy available to carry, the
  held state and available release forms, and the visible hatch and its
  qualifying entry transition. The documented column pickup is an
  alternative for the same hatch rule. The left and right boundaries
  of the courtyard and the landing position matter to the route.
- Excluded: coin collection economics, health depletion and continue,
  enemy replenishment timers, exact hit and recovery counts, the two
  earlier hint boxes, the chamber puzzle and its rewards, later hatches,
  bosses, linked GBA downloads and the Switch 2 wrapper.
- Direct-play status: no own console or disc session. Background,
  silent frame inspection of attributed recordings and the original
  booklet establish the local rules. Exact input latency, carrier
  revision and equivalence to other regional builds remain unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| WW-001 | The analysed rules belong to the 2003 commercial GameCube release. The original Americas launch table and US booklet identify the context. | Observation | Corroborated | High | P1, P2, W1 |
| WW-002 | The player moves and jumps directly and delivers a punch or Dash Attack against the nearby enemy. After a successful attack sequence the enemy lies prone and can be picked up. | Observation | Corroborated | High | P2, W1, W2 |
| WW-003 | B lifts an unconscious enemy and retains it while Wario moves. B used again throws it, with an optional longer throw from a held input. A followed by R in the air instead starts a downward attack with the held load. | Observation | Corroborated | High | P2, W1, W2 |
| WW-004 | The steel hatch accepts a Piledriver made with an eligible held body or column at its position. The similar unloaded descent has its documented hatch use on wood. | Observation | Corroborated | High | P2, W1, R1 |
| WW-005 | The first Greenhorn Ruins steel hatch leads to a separate cloud room. A carried slam on ordinary stone in the adjacent lower lane produces an impact without an entry transition. | Observation | Corroborated | High | W1, W2, R1 |
| WW-006 | The capture shows a bright rim around the steel access surface and a separate loading transition after the qualifying contact. It does not expose the incidence tolerance or native disc revision. | Observation | Direct | High | W1 |

## Basic data

- Release / origin: Nintendo, 2003. Original GameCube commercial disc
  with a single controlled character. Nintendo's UK listing documents
  the product and its launch-era action verbs.
- Platform or physical form: `PLAT-NINTENDO-GAMECUBE`, North American
  English commercial disc ruleset. The print and play sources identify
  the platform and release family without proving the mastering revision.
- Mechanical families: `FAM-007` for carrying a previously mobile body
  and converting a specific spatial impact into access to another room.
- Primary sources accessed 2026-12-02:
  - P1: [Nintendo, regional launch table](https://www.nintendo.co.jp/ir/pdf/2004/040129e.pdf#page=4),
    printed p. 3, Nintendo GameCube row for Wario World in the Americas.
    [Nintendo GameCube product page](https://www.nintendo.com/en-gb/Games/Nintendo-GameCube/Wario-World-269336.html)
    independently identifies the 2003 European release and its movement,
    punches, grabs and use of props to open areas.
  - P2: [Nintendo of America, Wario World instruction booklet](https://manualzz.com/doc/22716298/nintendo-wario-world-video-game-instruction-booklet),
    mirrored scan. The controls, Throws, Piledriver and trapdoor sections
    specify the post-knockout pickup, the two release inputs and the
    difference between wooden and steel hatches.
  - P3: [Nintendo's later re-release announcement](https://www.nintendo.com/us/whatsnew/whats-that-garlicky-smell-must-be-the-latest-addition-to-nintendo-classics/)
    identifies the Switch 2 Nintendo Classics wrapper as a separate product
    context. The present analysis is of the original GameCube rules.
- Reproducible firsthand records accessed 2026-12-02:
  - W1: [LongplayArchive, original NTSC GameCube recording](https://www.youtube.com/watch?v=-5yL6BGGDrA&t=870s),
    2024-10-12. Around 14:30–14:36, enter the urn court and strike opponents.
    Around 14:36–14:41, lift an orange prone opponent and carry it across
    the court. At approximately 14:42, jump over the rimmed hatch and
    perform the downward held impact. At 14:43–14:46 the view transitions
    to the cloud platforms. The release date used here comes from P1.
  - W2: [Apotrix Gamez, original GameCube Greenhorn Ruins run](https://www.apotrix.com/gamecube/wario-world),
    part 2, [linked recording](https://www.youtube.com/watch?v=KAfPlMWQUiA&t=220s).
    Around 03:40–03:45 an orange enemy lies prone, then is lifted. At
    03:50–03:52 Wario jumps with it and lands a downward impact on the
    ordinary stone floor of the adjacent lower lane. The player stays
    in that lane after impact. This provides a control and location
    contrast independently of the hatch entry in W1.
  - R1: [Mento's GameCube route account](https://gamefaqs.gamespot.com/gamecube/561231-wario-world/faqs/24047),
    Excitement Central, Greenhorn Ruins. Describes using a local urn-side
    enemy to Piledrive the first steel hatch before the Glue Globe climb.
    Its chamber rewards fall after the reviewed stopping point.

## Mechanical decomposition

### Action Genes

- `ACT-008`: walk to a grabbable opponent and navigate the short raised
  path to the hatch. Steer above the hatch and jump. Movement preserves
  the distinction between the controlled body and the load.
- `ACT-295`: deliver a punch or Dash Attack to prepare an opponent.
  The controller input and the resulting eligibility are distinct.
- `ACT-997`: lift one reachable knocked-out foe with B and carry it.
  Use B again for an ordinary throw, or jump with the body and press R
  in the air to drive it down. The ordinary throw is documented.
  The first hatch trace demonstrates the downward alternative.

### System Behaviour Genes

- `SYS-2179`: an eligible hit sequence puts an ordinary enemy into a
  visible knockout state with its body still available as a load.
  The game retains a local object rather than paying out the entire
  encounter at knockdown.
- `SYS-2180`: a carried downward impact on the steel hatch satisfies
  the entry rule. The accepted impact starts a transition into the
  associated cloud chamber. The analogous slam on ordinary ground
  in W2 has an impact without changing rooms.

### Constraint Genes

- No separate constraint gene. The accepted target and input state are
  preconditions owned by the carry command and hatch transition.

### Information Genes

- `INF-215`: the bright steel rim distinguishes the closed access
  fixture from surrounding paving, and the game shows contact and the
  ensuing room transition. The wooden-hatch contrast is documented.

### Objective Genes

- None scoped independently. Entering the optional room bounds the
  observation and leaves the chamber challenge outside it.

### Time Genes

- None scoped independently. No time limit or exact knockout duration
  is established for the bounded route.

## Reproducible transitions

| Before | Action | Bounded resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| First urn courtyard with active foes | Approach and use a direct attack | One enemy falls prone | Hostile active state changes before pickup | WW-002 |
| Unconscious enemy within reach | Press B | Wario carries the body while moving | Acquisition is separate from the hit that prepared it | WW-003 |
| Carry state on the ground | Press B again | Ordinary release of the held body | The held state supports a distinct lateral release | WW-003 |
| Carry state near the steel hatch | Align, jump and press R in the air | The downward impact triggers entry to the cloud room | A qualifying action and locus jointly control access | WW-004, WW-005 |
| Carry state over ordinary stone in the lower lane | Jump and perform Piledriver there | Impact on the floor, then continued local movement | A carried impact away from the fixture does not select the room | WW-005 |
| Wooden hatch in the booklet's comparison | Perform Ground Pound without a carried load | Documented wooden-hatch access | Hatch types demand distinct treatment | WW-004 |

## Strategic and experiential structure

A prone enemy has value beyond removing immediate opposition. It also
supplies a local implement for the hatch. A direct throw spends the
carried state away from Wario. A carried downward move makes the
landing spot decisive. Returning to the ordinary staircase remains
possible when pursuit of the optional room is abandoned.

## Replay and variation

The first run reaches the hatch holding an orange foe. The other
recording uses a similar enemy for a slam in the lower lane and
remains outdoors. The booklet gives a column as another qualifying
load. These are differences of carried state and impact location.
They do not establish a universal hit count or a universal recovery
window across enemy classes.

## Adjacent systems and history

The original package offers multiple trapdoor materials and a separate
stage-goal trapdoor rule. This scene compares the steel and wood inputs
at the rules level, and follows only the first steel entrance. Cloud
platform timing, red-diamond accumulation and boss access are future
scope.

## Normalised genome

| Type | Genes |
| --- | --- |
| Action | `ACT-008`, `ACT-295`, `ACT-997` |
| System behaviour | `SYS-2179`, `SYS-2180` |
| Constraint | None scoped independently |
| Information | `INF-215` |
| Objective | None scoped independently |
| Time | None scoped independently |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `814` (`GAME-0001`–`GAME-0814`).
- Exact genome matches: none.
- Tied near matches: `GAME-0742` — Guardian Heroes (`2 / 10 = 0.200000`).
- Supported combination subsets: none.
- Scan date: 2026-12-02.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0742` — Guardian Heroes | `ACT-008` and `ACT-295`. The player controls local movement and commits direct attacks in both. | Guardian Heroes has discrete depth-lane changes and a dialogue-led escape. Wario World converts an unconscious opponent into a held load and directs that load at a local access fixture. | Near, `2 / 10 = 0.200000` |

## Taxonomy impact

- Reuse three definitions and add three. Separate the maintained
  knockout state, the player's use of a held enemy and the hatch's own
  input-and-position check.

## Delta summary

## New facts

- [Observation | Corroborated | High] A knocked-out opponent remains
  available as the load for an ordinary throw or a carried drop.
- [Observation | Corroborated | High] The first steel hatch accepts a
  Piledriver and immediately leads to a distinct chamber.
- [Observation | Corroborated | High] An analogous downward carried
  impact away from the hatch leaves the current map in use.

## New genes

- `ACT-997`, `SYS-2179` and `SYS-2180`.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_555` separates
  temporary knockout, retained carry and typed vertical access.

## Negative results

- [Observation | Limited | High] The sources do not establish exact
  KO and despawn timers, hit counts, impact tolerance or disc parity.
- [Observation | Corroborated | High] Carrying a body and hitting an
  ordinary surface can both occur without triggering a hatch transition.

## Follow-up

- Continue [Selection 074](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_074.md)
  with Demonschool on PS5.
