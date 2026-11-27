---
game_id: GAME-0756
slug: flashback
game_title: "Flashback"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-089
    - ACT-958
  system:
    - SYS-036
    - SYS-2070
  constraint: []
  information:
    - INF-669
  objective: []
  time: []
---

# Game: Flashback — descend to the first Holocube on Titan

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The jungle's shelves, bridge and named data cube are parameters of this
authored route.

## Analysis scope

- Version / ruleset: the 1993 English North American Sega Genesis cartridge
  of Flashback, also sold on Mega Drive. Single player, Normal difficulty,
  opening of Level 1 on Titan. The original Genesis booklet supplies command
  semantics for the default layout. Captured input and exact cartridge
  revision are unavailable.
- Structured analysis target: `PLAT-SEGA-GENESIS`; see
  [platform metadata](../../platforms/games.json).
- Entry: first control on the upper-left shelf after the arrival scene.
  The upper gate is visible across the gap. Begin with the weapon holstered.
- Primary decision loop: inspect the local platforms and choose a supported
  descent. Move down to the lower shelf in the first screen, hang from its
  lip and release onto the intermediate shelf in the screen below. Walk
  to the cube, read the local Take cue and acquire it.
- Positive terminal: initial Holocube playback has finished, the player
  stands on the same landing shelf with the cube in inventory and can
  resume movement. The first inventory check corroborates retention.
  End before leaving to continue the wider jungle.
- Negative branch: the manual gives loss of life for a fall of more than
  two floors and says a reachable hold can interrupt a fall. The witnessed
  route uses staggered drops and retains support. A lethal attempt was not
  reproduced.
- Included: local character movement through the adjacent jungle screens,
  deliberate descent from a lip, intermediate support, contextual object
  name and interaction icon, explicit pickup, the first message and
  return to the same shelf with the carried item.
- Excluded: fighting mutants or watchdogs, use of weapons and shields,
  locked upper paths, the wounded man's teleporter, puzzle items farther
  into Titan, checkpoint and password strategy, other cartridge regions,
  the 1992 Amiga version, CD releases, remake and later reissues.
- Direct-play status: no personal run. The original Genesis booklet and
  silent frames from a recorder-attributed physical Genesis and an
  independent Mega Drive/Genesis walk-through were reviewed. There is no
  input display and the independent witness omits cutscenes.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| FLA-001 | Flashback shipped as a commercial Mega Drive/Genesis cartridge in 1993. The North American Genesis booklet identifies Titan as Level 1. The scoped recording opens at the higher left shelf on Normal. | Confirmed | Corroborated | High | P1; M1 pp. 17, 22; W1 1:10–1:36 |
| FLA-002 | The player can command a descent from a lip. The body takes a hanging pose at a ledge before releasing to supporting ground below. The consecutive landing floors preserve access to the Holocube. | Observation | Corroborated | High | M1 pp. 24–25; W1 1:40–1:54; W2 0:35–0:44 |
| FLA-003 | Reaching the object exposes its name and a hand-shaped Take cue. The manual separates that local operation at upper left from the current carried selection at upper right. The player explicitly takes the addressed item. | Confirmed | Corroborated | High | M1 pp. 17–19; W1 1:53–1:58 and 3:10–3:15 |
| FLA-004 | Initial collection is followed directly by a recorded self-briefing in the uncut trace. Play then resumes on the same shelf with the Holocube held. The displayed recording directs Conrad toward Ian in New Washington. | Observation | Corroborated | High | M1 pp. 19, 22; W1 1:56–3:15; W2 0:42–0:46 for the independent landing and uptake only |
| FLA-005 | Excess vertical fall can cost a life, with a reachable hold able to arrest a fall. The actual opening route observation demonstrates shorter supported stages, not a measured lethal threshold. | Confirmed | Direct | Medium | M1 p. 21; W1 1:40–1:54 |

## Basic data

- Developer: Delphine Software International. Original English cartridge
  booklet publisher: U.S. Gold.
- Commercial platform: North American Genesis, part of the Sega Mega Drive
  hardware family. Release year: 1993. No region timing equivalence assumed.
- Mode: single-player Normal. Evidence checked 27 November 2026.

### Sources and limits

- P1. [Centre for Computing History's 1993 Mega Drive cartridge record](https://www.computinghistory.org.uk/det/55872/Flashback/).
  Identifies the original commercial Mega Drive issue and developer.
  Use the separate North American primary materials for controller rules.
- M1. [U.S. Gold Genesis instruction booklet](https://www.retrogames.cz/manualy/Genesis/Flashback_-_Manual_-_GEN.pdf),
  printed pp. 17–19, 21–22 and 24–25. The booklet distinguishes Action,
  Use and inventory, names the visible contextual icons and documents
  safe descent commands and excess fall loss. The PDF page index
  is one greater than the printed page number in this portion.
- W1. [Eric Corp Incorporated, Normal on a physical Genesis Model 2 VA0](https://www.youtube.com/watch?v=4guExquAnzo&t=95s).
  The recorder specifies the console and capture setup. The opening
  room starts around 1:35. The body is visibly hanging at 1:52.3,
  lands by 1:53.3, approaches the cue at 1:55.3 and is shown picking
  up the cube in the scene that follows. The return and inventory
  are visible at 3:10–3:15. No button trace is supplied.
- W2. [Torne, walk-through played by PoliKarp](https://www.youtube.com/watch?v=ZyY9Sz13d0A&t=34s).
  The capture is attributed to the Mega Drive/Genesis game. It corroborates
  the shelf route and acquisition. The source omits cinematics, and its
  underlying hardware, build and difficulty are not established.

## Mechanical decomposition

### Actions

- `ACT-008`: guide Conrad across the supported shelves and between
  the two contiguous screens to reach the object at the lower landing.
  W1 does not show a selection of a remote destination. FLA-002.
- `ACT-958`: from a supported lip, request a descent. The player
  briefly hangs at the upper edge before dropping to the lower shelf.
  The booklet gives held Action with Down for descending a floor and
  an optional turn at the lip. This is an entry from supported
  footing, distinct from catching an edge at the end of a jump.
  FLA-002, FLA-005.
- `ACT-089`: take the currently addressed Holocube when the hand
  icon appears. The physical object is acquired into discrete
  inventory, and passing nearby only exposes the opportunity.
  FLA-003–FLA-004.

### System behaviour

- `SYS-036`: unsupported descent proceeds through the gap to held
  or solid support. The brief hanging stage and lower landing visibly
  interrupt the descending trajectory. No engine-level physics constants
  are inferred. FLA-002.
- `SYS-2070`: the first witnessed pickup of this authored data object
  is followed by its fixed playback and a return to playable
  exploration on the same shelf with the object still carried.
  No separate menu selection appears before the first playback.
  FLA-004.

### Constraints and information

- Local supporting geometry controls where the staged descent ends.
  The documented excessive-fall boundary is not promoted to a measured
  engine rule for this route. No fall distance in pixels is claimed.
- `INF-669`: the offered operation and addressed object name appear
  together as a Take hand and Holocube label. The current carried
  selection has its own persistent icon. FLA-003.

### Objectives and time

- The unit's endpoint is a local acquisition and knowledge outcome,
  with ordinary movement restored. No stage-clear reward or timer
  starts or ends with this interaction.

## Reproducible transitions

| From | Player action | Observed successor | Evidence |
| --- | --- | --- | --- |
| First playable upper-left shelf | Move through the right-hand descent gap rather than attempting to cross to the upper gate | Land on the intermediate supported surface in the first screen | W1 1:39–1:43; M1 p. 24 |
| Supported surface above the lower screen | Approach the low lip and request a descent | Scene boundary opens the adjacent screen with Conrad hanging from the upper branch | W1 1:47–1:52.7; M1 pp. 24–25 |
| Hanging over the left landing shelf | Let the descent continue onto the shelf | Body is upright on support above the bridge | W1 1:52.3–1:54; W2 0:42.7–0:44 |
| Standing near the item location | Face and approach the item | The Holocube identity and Take hand appear while the current item remains in its own display | W1 1:55.0–1:56.5; M1 pp. 17–19 |
| Holocube cue live | Commit Action and allow the first recording to play | The pickup scene and self-briefing are followed by the same controllable shelf and a held Holocube | W1 1:56.7–3:15; M1 pp. 19, 22 |

## Strategic and experiential structure

The view makes the upper route and the intermediate supports different
choices. Descending to the item entails selecting safe footholds and
committing the local action when its name and hand icon appear. The
ordinary item pickup changes the knowledge available for the later route
while leaving the character's local position intact.

## Replay and variation

Both traces visit the lower shelf and take the cube. Only the uninterrupted
recording supports the full presentation of the message. A retrace can keep
the top gate and bridge unresolved at this boundary, and exact button
timings, fall height in pixels and position persistence after death are
outside the evidence.

## Adjacent systems and history

The commercial cartridge uses distinct buttons for Action, Use and the
drawn weapon in the booklet's default mapping. The selection is the
early exploration before encounters or access-card puzzles. Later
Teleporter, force-field, shield and time-trial rules do not enter the
signature. The Amiga origin and subsequent CD or remade editions do
not establish rules for the selected cartridge.

## Normalised genome

- Action: ACT-008, ACT-089, ACT-958.
- System Behaviour: SYS-036, SYS-2070.
- Constraint: none separately isolated within the witnessed route.
- Information: INF-669.
- Objective: none separately isolated within the witnessed route.
- Time: none independently decision-relevant at this boundary.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `755` (`GAME-0001`–`GAME-0755`).
- Exact genome matches: none.
- Tied near matches: `GAME-0391` — Uncharted 2: Among Thieves (`2 / 9 = 0.222222`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Uncharted 2: Among Thieves (GAME-0391)](../s-z/uncharted-2-among-thieves.md) | ACT-008, SYS-036 | Both trace local movement governed by the geometry of gaps and supports. Drake moves toward safety before the train's supports fail. Conrad deliberately descends from stable support to reach an addressed inventory item and resume exploration after the recorded clue. | Near, `0.222222`. |

## Taxonomy impact

Three earlier definitions apply. The supported-to-hanging command,
item-bound first recording and spatially addressed operation cue require
separate representations. See
[TAXONOMY_CHANGE_499](../../../research/taxonomy-changes/TAXONOMY_CHANGE_499.md).

## Negative results

- The local cue is not an inventory confirmation. Collection requires
  the addressed action and remains visible as a separate held state.
- No need to open the upper lock, clear enemies or lower the bridge to
  obtain the first recording. The visible bridge serves as a locator.
- No automatic momentum boost, general mantle to arbitrary geometry or
  life loss from every vertical drop is inferred.
- No ROM checksum, repeat-view command, named build or frame-exact input
  sequence was inferred from the captures.

## Delta summary

Add the early supported descent, the local Take opportunity, the first
Holocube collection and the return to live movement with the item held.

## New facts

- The first message is linked to an approached and acquired object, and
  the live location remains the collection shelf after playback.
- The cliff-like drop can be broken at the intermediate shelf, with a
  brief hanging state on the way to the cube.

## New genes

ACT-958, SYS-2070 and INF-669.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

One action, one system behaviour and one information rule. See
[TAXONOMY_CHANGE_499](../../../research/taxonomy-changes/TAXONOMY_CHANGE_499.md).

## Next recommended game

Start Selection 067 with Mina the Hollower, commercial Nintendo Switch 2
Edition, 2026.

## Why this game

The movement decision changes which supports can keep the descent safe,
and the resulting arrival exposes a new carried source of information.

## Review status

Reviewed 2026-11-27. The original booklet and attributed routes establish
the movement and item boundaries. The lead trace alone establishes the
complete initial playback and retained inventory transition.
