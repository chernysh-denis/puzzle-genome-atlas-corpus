---
game_id: GAME-0741
slug: isles-of-sea-and-sky
game_title: "Isles of Sea and Sky"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-009
    - ACT-049
  system:
    - SYS-2052
  constraint:
    - CON-001
  information:
    - INF-179
  objective:
    - OBJ-026
  time:
    - TIM-002
---

# Game: Isles of Sea and Sky — Ancient Island's first west passage

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The colors, one-cell opening and orientation of the route belong to this room.

## Analysis scope

- Version / ruleset: the English Windows Steam commercial base game
  released in May 2024, app 1233070. Use the opening Ancient Island
  route in the two 2024 release-era traces. The exact installed
  build and capture host are unverified.
- Structured analysis target: `PLAT-WINDOWS-PC` with the commercial
  Steam edition and opening-room boundary in `knowledge/platforms/games.json`.
- Primary decision loop: identify which side of the wooden block allows a
  push into the floor pit, use the lodged block as footing to approach
  the low switch, then walk to the western opening after it clears.
- Entry and exit: start in the rectangular hall reached directly
  north of the opening beach, with the large purple pair of doors
  at the top. Use its lower-left passage with one wooden block,
  one dark pit and a switch at the far end. End as the avatar
  walks west into the next room.
- Included: orthogonal movement, the adjacent push, the block filling
  its pit, approach and contact at the switch, linked removal of the
  red obstruction, the visible passage tiles and ordinary exit.
- Excluded: the beach solution itself, the purple doors, the next
  room's keys and blocks, interpretation of the other colored marks,
  elemental companions, alternate routes, undo/reload persistence,
  defeat, later updates and other ports.
- Potential scoped modules: other pit receivers, blocks and elemental
  interactions require their own evidence.
- Direct-play status: no personal Windows run or emulator session.
  Two attributed release-era records were inspected as background
  still frames with no audio. The clipping shows the same room and
  transition sequence in both traces. The controller and exact installed
  build are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| ISS-001 | The English commercial Windows Steam target is the May 2024 Cicada Games release, app 1233070. | Observation | Corroborated | High | P1, P2, P3 |
| ISS-002 | The hall above the beach has a wooden block and a floor pit in the lower-left lane. The switch lies farther west beyond the pit. The red obstruction in the upper part still stands when the block is pushed. | Observation | Corroborated | High | W1 00:18.75–00:20.50, W2 00:44–00:50.50 |
| ISS-003 | From the block's east side, push it west toward the pit. It settles with its top low in the cell. The avatar then steps across that same cell to the west side while the block remains seated. | Observation | Corroborated | High | W1 00:19.75–00:21.25, W2 00:49.50–00:51.50 |
| ISS-004 | Contact at the separate low switch precedes the red obstruction's burst and removal. The filled pit and the switch remain separate fixtures. The red obstruction stays absent as the avatar leaves the switch. | Observation | Corroborated | High | W1 00:21–00:22.50, W2 00:51.50–00:53.50 |
| ISS-005 | The avatar takes a separate approach through the side opening and crosses west into another room. No transfer occurs on the block's settlement or on switch contact. | Observation | Corroborated | High | W1 00:22–00:24, W2 00:53–00:57 |
| ISS-006 | The inspected inputs advance the local grid action by action. The room remains available while the player changes approach and shows no deadline for this puzzle. | Observation | Corroborated | High | W1 00:19–00:23.75, W2 00:44–00:56.50 |

## Basic data

- Release / origin: Cicada Games and Gamera Games. English Windows
  Steam base game, published 22 May 2024 on Steam.
- Mechanical families: FAM-003 for the change from pit to footing,
  FAM-005 for constructing the short connection used by the avatar.
- Primary release documentation, checked 2026-11-27:
  - **P1:** [Cicada Games and Gamera Games on Steam](https://store.steampowered.com/app/1233070/Isles_of_Sea_and_Sky/).
    Product, supported language, Windows system requirements and release date.
  - **P2:** [Cicada Games' full-game description](https://cicada-games-official.itch.io/isles-of-sea-and-sky).
    Describes directional input and movable-block puzzles.
  - **P3:** [Cicada Games' launch trailer](https://www.youtube.com/watch?v=euaG9rsGrfA).
    The publisher's dated launch description corroborates product identity.
- Attributed gameplay traces:
  - **W1:** [Marcello, Ancient Island, 00:18–00:24](https://www.youtube.com/watch?v=aS6FcI7vcR0&t=18s).
    Shows the lower lane, settled block, separate switch and west exit.
  - **W2:** [Alpha Beta Gamer, 00:44–00:57](https://www.youtube.com/watch?v=yBjVkennN-Q&t=44s).
    A second route through the same opening hall shows the initial fixtures,
    pit crossing, remote red burst and exit after a longer approach.
- Claim IDs: ISS-001 to ISS-006.

## Mechanical decomposition

### Action Genes

- ACT-008: navigate the directly controlled avatar along the hall's
  walkable grid and through its west exit (ISS-002, ISS-005).
- ACT-009: from the east side, push the adjacent wooden block west
  into the pit by moving toward it (ISS-002, ISS-003).
- ACT-049: approach and activate the reachable switch, changing
  the linked obstruction's state (ISS-003, ISS-004).

### System Behaviour Genes

- SYS-2052: accept the movable block into an eligible floor pit. The
  block settles in that cell and supports ordinary walking across it
  (ISS-003). The remote opening is a subsequent operation (ISS-004).

### Constraint Genes

- CON-001: the hall preserves its addressed cells while the block
  changes from occupying a floor cell to providing support in the
  adjacent pit. The switch and exit occupy separate positions (ISS-002
  to ISS-005).

### Information Genes

- INF-179: the current room exposes the avatar, crate, dark pit,
  switch, door approach and change in the red obstruction (ISS-002
  to ISS-005).

### Objective Genes

- OBJ-026: make the western route traversable and reach the next room
  with the avatar (ISS-004, ISS-005).

### Time Genes

- TIM-002: take discrete movement and block actions at the player's
  pace. The transient settle and burst animations do not impose a
  puzzle deadline in either trace (ISS-006).

## Reproducible transitions

| Before | Action | Deterministic resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| A standing wooden block lies east of a dark pit in the lower lane | Move to the east side and push it west into the pit | The block settles low in the pit, with the red obstruction still present above | Filling the pit changes that cell first | ISS-002, ISS-003 |
| The block is seated and the switch waits farther west | Walk onto the block and continue along the lane | The avatar crosses the pit cell on the block and reaches the switch side | The seated block grants a walkable connection | ISS-003 |
| The switch has not been used and the red obstruction still stands | Approach and activate the low switch | The separate obstruction bursts away and stays absent as the avatar moves off the switch | Switch contact changes the western route independently of the pit | ISS-004 |
| The obstruction has cleared and the avatar is still in the hall | Go around the dividing rocks and walk through the west opening | The view advances into the neighboring room | The player must still make the crossing | ISS-005 |

## Strategic and experiential structure

The initial position matters because the block moves away from the avatar.
Filling the pit gives access to a switch rather than immediately crediting
the exit. The sunk block, separate burst and later room change show
three distinct changes the player can use to read the solution.

## Replay and variation

The two recorded approaches use the same lower lane and resulting west
exit. They spend different amounts of time approaching those positions.
The sequence does not establish undo costs, reset or save persistence,
or rules for every colored fixture in the hall.

## Adjacent systems and history

[A Monster's Expedition](../a-f/a-monsters-expedition.md) also turns a
movable prop into walkable support. Its log spans a water gap under
orientation conditions. The selected Ancient Island action fills a
local floor cell with a lowered wooden block, then uses a switch farther
along that lane.

## Normalised genome

- Action: ACT-008, ACT-009, ACT-049.
- System Behaviour: SYS-2052.
- Constraint: CON-001.
- Information: INF-179.
- Objective: OBJ-026.
- Time: TIM-002.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `740` (`GAME-0001`–`GAME-0740`).
- Exact genome matches: none.
- Tied near matches: `GAME-0006` — Sokoban (`4 / 13 = 0.307692`); `GAME-0737` — Pullblox (`4 / 13 = 0.307692`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Sokoban (GAME-0006)](../s-z/sokoban.md) | ACT-008, ACT-009, CON-001, TIM-002 | Both let the player walk around discrete cells and push an adjacent block at their own pace. The Sokoban scope aims to put every crate onto a goal. In this room, one block settles in a pit to provide footing for a separate switch and west exit. | Near, `0.307692`. |
| [Pullblox (GAME-0737)](../m-r/pullblox.md) | ACT-008, INF-179, OBJ-026, TIM-002 | Both expose a spatial route the avatar builds and then traverses without a deadline. Pullblox varies the depth of wall slabs to make climbing footholds. The Ancient Island hall uses a block lodged in a floor pit to reach a switch controlling the adjacent route. | Near, `0.307692`. |

## Taxonomy impact

The pit receiver turns a movable block into local floor support.
It requires its own boundary distinct from an oriented water span
and from holding down a pressure switch.

## Negative results

- The adjacent push fills the pit but leaves the red obstruction in place.
- The switch does not require the avatar to remain beside it during
  the observed crossing.
- Neither interaction itself transfers the avatar to the next room.
- The two traces do not establish the red obstruction's persistence
  across a reload or the operation of every marked fixture.

## Delta summary

Add the release-era Ancient Island west passage from its standing
wooden block to the separate exit, with a directly observed pit
settlement and crossing.

## New facts

- A wooden block lowers into the floor pit and supports the avatar
  crossing that same cell.
- The far switch clears a separate upstream obstacle and the avatar
  still has to walk through the open passage.

## New genes

SYS-2052, settle a pushed block in a floor pit as footing.

## New combinations

None. No verified combination is a proper subset of this signature.

## Taxonomy changes

[Taxonomy Change 486](../../../research/taxonomy-changes/TAXONOMY_CHANGE_486.md)
records the admission of SYS-2052.

## Next recommended game

Continue Selection 065 with Guardian Heroes on Sega Saturn.

## Why this game

The opening puzzle separates an action that creates local footing from a
second action that makes the actual room exit available.

## Review status

Reviewed 2026-11-27 for the bounded English Windows release-era route.
The game was researched from recordings and release documentation.
