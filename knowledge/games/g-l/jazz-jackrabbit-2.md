---
game_id: GAME-0846
slug: jazz-jackrabbit-2
game_title: Jazz Jackrabbit 2
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-1027
    - ACT-1028
    - ACT-1029
  system:
    - SYS-036
    - SYS-037
    - SYS-215
    - SYS-2236
  constraint:
    - CON-947
    - CON-948
  information:
    - INF-192
    - INF-299
  objective:
    - OBJ-026
  time:
    - TIM-003
---

# Game: Jazz Jackrabbit 2

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: original commercial English Windows game released
  in 1998 on CD-ROM. The 1998 North American edition is documented
  separately from the English manual. The Windows longplay shows
  the base episode menu and both original characters. The installed
  executable revision and disc region in the recording are unverified.
- Structured target: PLAT-WINDOWS-PC, single-player, Jazz, the Hard
  route of Dungeon Dilemma in Formerly a Prince. The recording first
  clears the introductory lesson. That lesson corroborates commands
  but is outside the main route.
- Entry: first control of Jazz on the high starting shelf of
  Dungeon Dilemma, immediately after the lesson transition.
- Primary decision loop: read the next shelf, lane and obstacle;
  choose a running or airborne approach, or fire down the current lane.
  Jump and steer, or use Jazz's documented higher crouch-to-jump
  takeoff and steerable slow descent when planning a landing.
  Stomp marked floor caps to drop into the spring recess and use
  the bounce to return above the lip. Continue past the optional coin
  warp to the marked exit.
- Exit: the Dungeon Dilemma complete screen and its settled
  gem tally. Stop before controlling Jazz in Knight Cap.
- Included: sloped paths, local combat and pickups, Jazz's
  documented takeoff and hover options, action-typed floor blocks,
  spring contact and steering, the insufficient-coin outcome and
  ordinary exit settlement. The pole sign is corroborating context
  for route speed, with no inferred input window.
- Excluded: the separate training course as an analysed level,
  Spaz and Lori routes, demo and prerelease builds, later commercial
  packages and patches, other episodes, user-made levels,
  multiplayer, weapon-upgrade optimisations, checkpoint replay
  after a death, and exact movement coefficients.
- Potential scoped modules: repeat the same opening on an
  authenticated disc as Spaz, or isolate one spring from different
  approaches to measure the impulse and landing limit.
- Direct-play status: no personal Windows execution, verified
  capture binary or raw inputs. The 1998 retail record and printed
  manual anchor the ruleset. The commercial episode and its approach,
  stomp, rebound, bonus refusal and result were inspected through
  silent background frames. The original guide establishes the
  character-specific inputs independently.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `JJ-001` | The original English commercial game shipped on Windows in 1998. The recorded standard episode menu selects Formerly a Prince and Jazz, then the Hard setting before the lesson and dungeon. | Observation | Corroborated | High | P1, P2, P3, W1 2:14–2:38 and 3:48–3:55, S1. |
| `JJ-002` | Jazz can take an elevated jump from a held grounded crouch. Reapplying jump after takeoff instead enables a steerable slower fall that can be sustained with further presses. | Observation | Direct | High | P1 special moves. W1 2:47–2:53 corroborates the airborne special-move instruction in the earlier lesson. No raw input timing is claimed for the dungeon. |
| `JJ-003` | The downward airborne stomp is distinct from firing or landing. A floor block marked with an exclamation point requires that stomp. | Observation | Corroborated | High | P1 special moves and block classes, W1 2:55–3:04 and 6:02–6:05. |
| `JJ-004` | Jogging or jumping resolves in live space with local support and collision. Shots remove eligible targets. Coins and gems credit on pickup. A spring changes an incoming fall into upward travel, after which Jazz can steer. | Observation | Corroborated | High | P1 single-player, controls and scoring; W1 3:53–4:14 and 6:04–6:08. |
| `JJ-005` | An exclamation-mark cap covers a narrow recess. Between 6:03 and 6:05 the cap breaks into pieces and the next fall reaches the pair of teal springs. The spring sends Jazz back above the lip. | Observation | Direct | High | W1 6:02–6:08; P1 supplies the corresponding stomp rule. |
| `JJ-006` | The labelled bonus warp is optional. The observed approach shows a 20-coin label and a shortfall of 14. Jazz can continue past it, and the trace subsequently clears the level. | Observation | Corroborated | High | P1 coins, W1 4:04–4:10, 6:32–6:36 and 6:57–7:01, S1. |
| `JJ-007` | After reaching the ordinary exit, the level completion screen displays red, green and blue gem counts and a weighted total. A bonus-route quota is separate from the exit. | Observation | Corroborated | High | P1 game objectives and scoring, W1 6:57–7:02. |

## Basic data

- Release / origin: Epic MegaGames and Orange Games. The North
  American retail PC listing identifies Gathering of Developers and
  August 12, 1998. Project Two distributed the European version.
- Platform or physical form: single-player on Windows PC within an
  original commercial edition. The menu and profile identify
  the packet, but a recording does not authenticate the disc.
- Puzzle family: physics and object manipulation through
  a moving avatar and live spatial pressure.
- Primary sources:
  - P1: [Original printed manual, English section](https://www.bestoldgames.net/download/games/jazz-jackrabbit-2/jazz-jackrabbit-2-manual.pdf#page=11).
    Use pages 11–16 for the exit, episode and difficulty selection,
    movement, character-specific commands, coin warp and block classes.
  - P2: [North American retail release entry](https://gamefaqs.gamespot.com/pc/197669-jazz-jackrabbit-2/data),
    for the original publisher, retail identifier and shipping date.
  - P3: [Take-Two 1998 filing](https://ir.take2games.com/static-files/f8824a92-6137-42cc-8599-2a30f4a3cb29#page=2),
    for the contemporaneous US and Canada retail distribution arrangement.
  - P4: [Official GOG collection listing](https://www.gog.com/en/game/jazz_jackrabbit_2_collection).
    The current store packages The Secret Files and The Christmas
    Chronicles. The listing is a legal destination for those editions.
- Gameplay witness:
  - W1: [Project Longplay's Windows commercial episode capture](https://www.youtube.com/watch?v=08bY9GW3Euw&t=232s),
    December 2, 2017. Use the menus at 2:14–2:38, the preceding lesson
    for command corroboration and the 3:52–7:02 dungeon trace for the
    actual route. Review accessed the video frames without audio.
- Independent corroboration:
  - S1: [Jazz2Online transcription of the original level signs](https://www.jazz2online.com/wiki/Jazz_Jackrabbit_2%3A_Quotes),
    checked against the opening, coin warp and pole signs actually visible.
  - S2: [G.E.R.'s PC dungeon route map](https://vgmaps.de/maps/pc/jazz-jackrabbit-2),
    for the map name and Dungeon Dilemma's position before Knight Cap.

## Mechanical decomposition

### Action Genes

- `ACT-008`: steer Jazz along the current wall, ramp or platform.
  `JJ-004`.
- `ACT-161`: fire the current weapon along the lane at a reachable
  target. Direct combat remains optional where the lane is clear.
  `JJ-004`.
- `ACT-1027`: the documented grounded crouch plus jump produces
  Jazz's high launch. Exact use during the recorded dungeon flight
  is not inferred from height or effects alone. `JJ-002`.
- `ACT-1028`: press jump again while airborne to slow and steer
  the ongoing descent. Repeated presses sustain it. `JJ-002`.
- `ACT-1029`: issue a downward strike while airborne and align
  over a marked floor cap. `JJ-003`, `JJ-005`.

### System Genes

- `SYS-036`: flight and landing advance with momentum, gravity
  and solid support. Direction can affect which shelf is reached.
  `JJ-004`, `JJ-005`.
- `SYS-037`: collect contacted coins and gems without stopping
  the run. The categories credit the corresponding stock. `JJ-004`.
- `SYS-215`: the character can fire while hazards and patrols
  remain active. `JJ-004`.
- `SYS-2236`: landing on a fixed spring reverses the fall into a
  launch. It can be repeated by landing back on the spring.
  `JJ-004`, `JJ-005`.

### Constraint Genes

- `CON-947`: a marked floor cap needs a downward attacking
  contact to open its shaft; ordinary support leaves it solid.
  `JJ-003`, `JJ-005`.
- `CON-948`: a local balance requirement gates the optional
  coin warp. Ordinary route movement can bypass it. `JJ-006`.

### Information Genes

- `INF-192`: the moving side view gives the current shelf,
  visible landing and the nearby obstacle or drop.
  `JJ-004`, `JJ-005`.
- `INF-299`: the completed level reports colour-specific
  gem counts and their total. `JJ-007`.

### Objective Genes

- `OBJ-026`: move Jazz to the designated ordinary exit once the
  approach is traversable. `JJ-007`.

### Time Genes

- `TIM-003`: motion, shots and patrols keep resolving while the
  player chooses the next action. `JJ-004`, `JJ-005`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| High shelf at the start with a sloping route ahead | Steer across the opening and shoot down the corridor | Jazz reaches the lower and following shelves while enemies and projectiles move | Local control and combat share live movement | `JJ-004` |
| Jazz supported, or already airborne after takeoff | Hold crouch and press jump on support, or re-press jump during flight | The manual distinguishes a higher launch from a steerable prolonged descent | Two different movement options with different preconditions | `JJ-002` |
| Above an exclamation-mark floor cap with springs below it | Stomp down | The blue cap fragments and the route drops to the springs | The qualifying contact changes the solid geometry | `JJ-003`, `JJ-005` |
| Falling into the newly opened recess | Contact the springs and steer after the upward launch | Jazz rebounds above the lip and can reach the adjacent level of the room | Contact launch and lateral steering are separate | `JJ-004`, `JJ-005` |
| Approach the warp marked with a 20-coin cost | Continue past after the shortfall of 14 is shown | The bonus transfer does not occur; the nearby route and exit remain playable | Coin gate applies to a detour | `JJ-006` |
| Jazz reaches the main exit | Enter the trigger | Level completion and the gem report appear before the next stage | Completion is independent of the missed warp | `JJ-007` |

## Strategic and experiential structure

A normal takeoff, a high takeoff from support and an aerial
adjustment answer different terrain questions. At the sprung
shaft the correct downward action opens a lower route that also
serves as a way to gain height. Elsewhere, a posted coin
cost invites extra collection but need not impede the escape.

## Replay and variation

- The observed route enters a spring pit and continues with the
  twenty-coin warp unused. A different landing may produce
  another bounce or lead to optional gem shelves.
- Jazz's character-specific launch and slow descent come from
  the original guide. The record does not use Spaz's extra jump
  or a fan patch to explain the filmed movement.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161`, `ACT-1027`–`ACT-1029` | steer, shoot, high takeoff, slow descent, stomp |
| System | `SYS-036`, `SYS-037`, `SYS-215`, `SYS-2236` | motion, pickup, combat and spring impulse |
| Constraint | `CON-947`, `CON-948` | typed floor cap and optional coin gate |
| Information | `INF-192`, `INF-299` | local route view and settled gem report |
| Objective | `OBJ-026` | reach the marked dungeon exit |
| Time | `TIM-003` | continuous simulation during live input |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `845` (`GAME-0001`–`GAME-0845`).
- Exact genome matches: none.
- Tied near matches: `GAME-0692` — Klonoa 2: Lunatea's Veil (`6 / 18 = 0.333333`); `GAME-0785` — Kid Icarus: Of Myths and Monsters (`6 / 18 = 0.333333`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0692` — Klonoa 2: Lunatea's Veil | `ACT-008`, `INF-192`, `OBJ-026`, `SYS-036`, `SYS-037`, `TIM-003`: live platforming, a traversable destination and contact pickups. | Klonoa carries a captured creature and expends it downward for lift to a high ledge. Jazz can change his ground takeoff or airborne descent, and a stomp opens a spring fixture in the dungeon. | Near, `0.333333` |
| `GAME-0785` — Kid Icarus: Of Myths and Monsters | `ACT-008`, `ACT-161`, `INF-192`, `SYS-036`, `SYS-037`, `TIM-003`: moving through local geometry with timed fire and contact pickups. | Pit climbs the tower, enters a separate enemy chamber for heart pickups and returns to the climb. Jazz can take a spring shaft and pass a coin-gated optional warp while reaching the main exit. | Near, `0.333333` |

## Taxonomy impact

Reuse nine established boundaries and add six for posture-based
takeoff, slow-descent input, stomp, spring, floor-cap restriction
and optional local coin warp. See
[TAXONOMY_CHANGE_586](../../../research/taxonomy-changes/TAXONOMY_CHANGE_586.md).

## Adjacent systems and history

The original manual identifies two selectable characters, height
and direction differences and more authored block classes. Later
editions and user patches have other inputs and levels whose
compatibility with this route was not tested.

## Delta summary

Add the original Windows base game's first main castle level with
the original route, a distinct detour gate and the reviewed
bilingual presentation of Jazz's choices.

## New facts

- The observed marked cap opens a recess with a return spring.
- A shortfall of fourteen at the twenty-coin warp can be bypassed
  while still reaching the standard exit and its final gem tally.

## New genes

- `ACT-1027`, `ACT-1028`, `ACT-1029`, `SYS-2236`, `CON-947` and `CON-948`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Six new operational boundaries. Prior definitions and game
  signatures are preserved.

## Negative results

- No personal run, input trace, executable hash or region match
  for the footage.
- No measured height or hover duration, coin payment on a
  successful warp, matched alternate character run or respawn control.

## Follow-up

Replay the same marked shaft on an authenticated retail release
with an ordinary fall and then a stomp. Use separate trials for
spring steering, hover comparison and coin-warp settlement.
