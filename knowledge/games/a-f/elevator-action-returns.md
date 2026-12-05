---
game_id: GAME-0886
slug: elevator-action-returns
game_title: Elevator Action Returns
analysis_status: reviewed
reviewed: 2026-12-05
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-341
    - ACT-648
  system:
    - SYS-755
    - SYS-2293
  constraint:
    - CON-593
  information:
    - INF-179
    - INF-762
  objective:
    - OBJ-026
  time:
    - TIM-003
---

# Game: Elevator Action Returns — the Red After Image route

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The lifts provide access to the required red doors. Visiting the
doors lets the route continue. After the last one, the van still
has to be reached.

## Analysis scope

- Version / ruleset: original commercial Japanese Taito F3 arcade
  game, Elevator Action Returns, Japan revision 2.2J dated February
  20, 1995 in the MAME driver. Taito's notice appears in the February
  15, 1995 issue of Game Machine. Taito's catalogue and copyright
  use 1994. These dates identify different evidence, and no exact
  day of first public availability is inferred. The Japan-labelled
  witness uses MAME32 0.72. Neither recording authenticates a ROM
  hash or all cabinet switches.
- Entry: start solo Mission 1, Red After Image, from the roof.
  The primary route uses Edie Burret as shown on the selection
  screen. The secondary recording uses Kart. The initial
  supplies and pace differ.
- Primary decision loop: read the position of cabins, gaps in the
  current floor and the next red door. Approach a safe boarding
  point, ride and direct the in-cabin lift, leave onto a connected
  corridor, and enter the marked red door. Use local movement and
  ordinary combat against obstacles or enemies as necessary, then
  descend toward the next credited stop.
- Success: visit all three distinct red doors in this mission.
  Continue down to the ground-level extraction, where the waiting
  van and the Completed receipt settle the route. Stop before
  the second mission's route begins.
- Included: floor walk and jump, basic attacks and breakable
  scenery along the route, lift occupancy and up/down control,
  red-door entry and recognition, local scrolling restrictions,
  and a separate final extraction while the mission is still live.
- Excluded: alternative stage routing exploits, exact checkpoint
  and clock thresholds, death/continue resets, shot damage and
  weapon comparison, complete enemy or pickup inventory, later
  missions, two-player behaviour, US Elevator Action II, Saturn,
  EGRET II mini and other rereleases.
- Direct-play status: no personal cabinet or emulator session.
  Operator materials, a contemporaneous publisher notice and two
  independently attributed game recordings establish the scoped
  route. Video frames were inspected in the background without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| EAR-001 | Taito's Japanese arcade product uses the F3 system. Its identified Japan programme is revision 2.2J dated 1995-02-20. The copyright/catalogue year is 1994 and contemporary Japanese operator publicity is dated February 1995. | Confirmed | Corroborated | High | P1, P2, P3, M1. The public notice and revision date do not establish a single launch day. |
| EAR-002 | The operator card distinguishes vertical lever use inside a lift from moving the lever up at an eligible door. In the opening cutaway the player rides the cabin between floors and moves off onto the accessible landing. | Observation | Corroborated | High | P1 instruction p. 8, W1 about 01:16–01:34 and 03:03–03:18, W2 about 03:00–03:22 and 07:14–07:29. |
| EAR-003 | A red door represents an outstanding data stop. Up at it enters the room. Visiting it credits data and the same location can be seen with the ordinary door appearance after the player reemerges. Blue item doors are a separate class. | Observation | Corroborated | High | P1 gameplay card, P2 role legend, W1 about 01:34–01:37, 02:27–02:31 and 03:01–03:03; W2 contextual door messages. |
| EAR-004 | A missed red door can hold the camera before the next area while local control continues. W2 shows the warning and Go In Door cue on a remaining door, then renewed downward coverage after it is visited. Weapon damage and nearby enemy defeats do not substitute for visiting it. | Observation | Corroborated | High | S1 red-door account, W2 roughly 06:10–06:30, authoritative all-door requirement in P1 and P2. Exact scroll coordinates unmeasured. |
| EAR-005 | Facing and basic attack affect nearby hostile and compatible objects. Obstacles such as crates can be broken during the approach. A break changes the local corridor rather than the outstanding red-door set. | Observation | Corroborated | High | P1 directional and shot controls; W1 about 02:00–02:16 and 03:20–03:25; W2 about 04:20–04:30. |
| EAR-006 | The final data visit precedes separate physical extraction. Both runs descend into a final ground-level segment before the blue van and Completed. W2 also shows Rest Time late in the approach. The first data visit, final data visit and mission settlement are distinct. | Observation | Corroborated | High | P1, P2, W1 about 03:02–03:38, W2 about 07:12–07:40. No expiry condition or exact countdown trigger was derived from the successful routes. |

## Basic data

- P1: [Taito arcade instruction manual and control sheet](https://manualzz.com/doc/8234835/taito-corporation-elevator-action-returns-arcade-game-ins).
  Original document reproduced by a manual archive. Printed p. 8
  gives the controls for firing, jumping, moving lifts from within and
  entering doors. It says to visit every red door and escape.
- P2: [Taito operator advertisement, Game Machine no. 489](https://onitama.tv/gamemachine/pdf/19950215p.pdf#page=13),
  February 15, 1995. Labels the F3 system, the door classes and
  the separate objective of escaping after the red doors.
- P3: [Taito's EGRET II mini title archive](https://taito.co.jp/egret2mini/title).
  Labels the title 1994, describes collecting the data at red
  doors and identifies the licensed home reissue. Its settings are
  not used as original-cabinet evidence.
- M1: [MAME F3 driver](https://github.com/mamedev/mame/blob/master/src/mame/taito/taito_f3.cpp).
  The `elvactrj` entry identifies Japanese revision 2.2J with the
  1995-02-20 date. The World 2.2O and US-title 2.2A are separately
  identified. The driver does not retrospectively identify the
  recording binaries.
- S1: [Planet Emulation's attributed arcade play review](https://www.planetemu.net/article/elevator-action-returns).
  Documents the consequence of leaving a red door unopened and
  describes the scroll stop and forced return. The written account
  describes further rules beyond the scoped mission.
- W1: [RB Video Library recording, player END](https://www.youtube.com/watch?v=wmcmqb6C7mU&t=42s),
  November 10, 2026. [The players' archive notes](https://replayburners.blog.jp/tag/ElevatorAction)
  identify Japan and MAME32 0.72. This footage shows Edie, three
  data stops and the blue van just before 03:39's Mission 2.
- W2: [scan.line.generation's MAME run](https://www.youtube.com/watch?v=piDNi80kKGI&t=162s),
  December 17, 2025. Its title uses the copyright year. Kart's
  slower run shows a red-door prompt with Caution and a late
  Rest Time display. Its exact regional program is not identified.
  It corroborates the geometry and result.
- Family: `FAM-010`. Waiting for safe lift alignment and
  handling a required detour take place while threats still advance.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Walk and jump to board a lift, move along the
  connected floor and proceed to the next data or extraction point.
  EAR-002–EAR-006.
- `ACT-161` — Face and fire on a reachable hostile or compatible
  breakable fixture during the active corridor. EAR-005.
- `ACT-341` — Address an available red door and use the contextual
  up input at it. This is a separate command from lift travel.
  EAR-002–EAR-004.
- `ACT-648` — Direct an occupied lift through its permitted
  vertical shaft. Step off at a connected floor. EAR-002.

### System Behaviour Genes

- `SYS-755` — Ordinary compatible attacks can destroy breakable
  scenery in the lane. A crate's removal and a door visit are
  independent changes. EAR-005.
- `SYS-2293` — The downward viewing frontier of the route can
  stall at an outstanding required door. Visiting that door
  credits it and allows the camera and route to advance beyond
  the constrained section. EAR-003–EAR-004.

### Constraint Genes

- `CON-593` — Each of the three red data doors must be visited
  before extraction can settle the mission. Optional items
  and surviving ordinary enemies do not substitute for those
  visits. EAR-003–EAR-006.

### Information Genes

- `INF-179` — The current view shows the space between cabin and
  floor, possible boarding or exit positions, hostile motion and
  the local corridor. EAR-002, EAR-005.
- `INF-762` — The door class and a directed warning mark the
  remaining required stop. The entrance transition and ordinary
  appearance afterward distinguish a credited visit from a
  still-red door. EAR-003–EAR-004.

### Objective Genes

- `OBJ-026` — Reach the lower extraction region after satisfying
  the building's mandatory stops. Arrival yields the distinct
  vehicle and Completed result. EAR-006.

### Time Genes

- `TIM-003` — Control remains live while cabins and hostiles
  move. W2's warning and late time display show pressure in that
  route, without establishing a universal expiry threshold.
  EAR-002, EAR-004–EAR-006.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| Start of Red After Image, a floor is separated from the shaft | Board the cabin, use its permitted direction with an occupant and step out at the landing | The cabin connects the actor to the floor. The same input must be addressed to a door to do door work. | EAR-002 |
| The first red door at the right of the early corridor is outstanding | Move in front of it and press up | The actor enters, receives data credit and reappears. Its later appearance is ordinary green. | EAR-003 |
| A later door remains unvisited while movement continues locally | Read the red door and the Go In Door reminder, then approach and use it | The original route advances down once the missing visit is resolved. W2 shows Caution while still short of this result. | EAR-003–EAR-004 |
| A breakable crate or hostile obstructs an approach | Use ordinary movement and direct attack in the corridor | A crate can be removed without counting as a red-door visit. Ordinary foes can still be visible when the extraction segment arrives. | EAR-005–EAR-006 |
| Three distinct data stops have been credited, but the actor is above extraction | Continue down the lifts to the ground-level exit | The blue van is presented and the mission reports Completed. The last red door did not finish the stage by itself. | EAR-006 |

## Strategic and experiential structure

The lower route is gained by approaching checkpoints on both sides
of the shafts. A clear corridor is useful even when required data
remains. A wrongly timed descent can leave a red door above or
beside the accessible route. The warning advises where to go and
the next floor must still be reached in live play.

## Replay and variation

The primary witness enters the right-hand upper door, the left-hand
middle door and the right-hand lower door. The alternate run travels
through the same building more slowly, exposes the reminder and later
countdown, and exits with a different score and different resources.
Neither trace establishes every valid order of actions or the logic
of a failed timer. The door set and distinct extraction are common.

## Adjacent systems and history

The commercial work follows the earlier Elevator Action. The selected
route uses the 1995-dated arcade revision evidence rather than the bonus
original game in home ports. Blue item doors and stage-two bomb handling
are separate scoped packets. No inference from the Japanese rerelease
about cabinet configuration is needed.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161`, `ACT-341`, `ACT-648` | Movement, local attack, context up and in-cabin vertical command |
| System Behaviour | `SYS-755`, `SYS-2293` | Breakable approach and local downward frontier |
| Constraint | `CON-593` | Every designated red door resolved before extraction |
| Information | `INF-179`, `INF-762` | Cabin alignment, threats, data-door colours and directed reminder |
| Objective | `OBJ-026` | Reached extraction after red-door checks |
| Time | `TIM-003` | Live travel with moving lifts and threats |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `885` (`GAME-0001`–`GAME-0885`).
- Exact genome matches: none.
- Tied near matches: `GAME-0725` — Crypt Custodian (`6 / 15 = 0.400000`).
- Supported combination subsets: none.
- Scan date: 2026-12-05.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0725` — Crypt Custodian | `ACT-008`, `ACT-161`, `ACT-341`, `OBJ-026`, `SYS-755`, `TIM-003` | Both give the player an authored fixture route with directly attacked obstacles and a separate walk into an opened exit. Crypt Custodian acquires a broom, removes statues and resolves a changed audience. Elevator Action Returns uses directed lifts and a finite acknowledged set of red doors before a street extraction. | Near, `0.400000` |

## Taxonomy impact

The designated set already fits `CON-593`. The local scroll constraint
and directed data-door cue are distinct from that terminal check. Their
new definitions cover an intermediate frontier and the information the
player uses to recover the required stop.

## Delta summary

Cabins establish access across isolated landings. A required red door
does not act like a breakable object or optional item. Credit the data
set while the building remains active and then take the opened route down.

## New facts

- EAR-002 and EAR-003 show two contextual uses of vertical control:
  guiding the cabin while aboard and entering a red door from its floor.
- EAR-004 shows missing data affect the scroll continuation before the
  mission reaches the extraction region.
- EAR-006 separates the last data credit from the van and Completed.

## New genes

- `SYS-2293` — Hold an authored scroll frontier for an untreated mandatory fixture.
- `INF-762` — Identify a missed required door and expose its visit acknowledgement.

## New combinations

- None. The genome contains no verified proper combination subset.

## Taxonomy changes

- [Taxonomy Change 624](../../../research/taxonomy-changes/TAXONOMY_CHANGE_624.md).

## Negative results

- Red doors are data stops rather than ordinary item doors, and
  destruction of nearby enemies does not settle their requirement.
- The extraction van appears after further movement. No casualty quota
  was established.
- Date claims distinguish the copyright year, contemporaneous notice
  and identified revision. No emulator, ROM or cabinet-setting equivalence
  is inferred from the matching room order.

## Follow-up

Continue Selection 082 with GAME-0887, Banishers: Ghosts of New Eden,
on the commercial PlayStation 5 release.
