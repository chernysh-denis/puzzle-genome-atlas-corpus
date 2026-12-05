---
game_id: GAME-0883
slug: minishoot-adventures
game_title: "Minishoot' Adventures"
analysis_status: reviewed
reviewed: 2026-12-05
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-810
  system:
    - SYS-398
    - SYS-755
  constraint: []
  information:
    - INF-179
  objective:
    - OBJ-026
  time: []
---

# Game: Minishoot' Adventures — the first shot-opened cave route

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The first gun makes a previously blocked passage usable. A separate
aim direction lets the ship fire into that blockage while retaining
control of its position. The route still has to be flown.

## Analysis scope

- Version / ruleset: English commercial Windows Steam release,
  App 1634860, released April 2, 2024. Developed by SoulGame Studio
  and published by SoulGame Studio and IndieArk. Analysis target
  `PLAT-WINDOWS-PC`. Manual aiming is the fixture. The primary Steam
  witness starts after difficulty selection. The second witness
  selects Advanced and reports an advance review key. Exact
  executable builds and first-witness difficulty are unverified.
- Packet: opening cave, beginning at the adjoining chamber's first
  aiming-mode prompt after the unarmed projectile encounter. Take
  the gun acquisition as the entry condition and proceed through
  the narrow east passage to the sunlit settlement landing.
- Primary decision loop: move across the dry floor to line up with
  the blocked passage. Aim manually with the mouse or right stick
  independently of steering and fire into the dark growth. Read
  which obstructions have cleared, adjust the shot or movement,
  then fly through the open line and take the illuminated exit.
- Success: a projectile clears enough obstruction to give the ship
  a connected path through the east passage. The ship crosses it,
  reaches the cave mouth and appears in the settlement.
- Included: gun availability after the introductory acquisition,
  manual aim, live translation, repeated fire, visible impact and
  breakage, stable chamber geometry and physical crossing.
- Excluded: the prior projectile encounter's completion trigger,
  exact per-object hit counts and damage, upgrade allocation, the
  identity of optional pickups, assisted or automatic aiming, later
  traversal powers, village rescues, later cave fights and ports.
- Direct-play status: no personal Windows play. The product identity
  and input options use official material. Two attributed recordings
  were inspected frame by frame in the background without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MSHT-001 | SoulGame Studio's commercial Steam product, App 1634860, launched April 2, 2024. The reviewed fixture is Windows with manual aiming. The product offers separate assisted and automatic options. | Confirmed | Corroborated | High | P1 publisher listing, P2 studio launch announcements, W1 and W2 mode cards. |
| MSHT-002 | After the opening projectile encounter, entering the adjacent chamber brings up an aiming-mode selection as the first firing capability becomes available. In Manual the mouse or right stick chooses aim separately from ordinary ship movement. The gun remains available for shooting in the cave and outside. | Observation | Corroborated | High | P1 controller and twin-stick description, G1 opening gun, R1 controller directions, W1 about 02:30–02:43 and after 03:03, W2 about 04:04–04:29. |
| MSHT-003 | Dark growth blocks the first narrow east passage beyond the aiming chamber. From its west side, the ship fires along the corridor. Visible impacts break the obstruction rather than changing the intact cave walls, and the ship can proceed along the cleared line while pieces remain visible at the edges in W1. | Observation | Corroborated | High | W1 about 02:49–02:55, W2 about 04:44–04:56, both with an intact obstruction shown before shooting. |
| MSHT-004 | The passage break makes the route available. It does not itself transport the ship. The player crosses the former obstruction, follows the dry corridor around pools and approaches the lit cave mouth; the next view shows the ship in the sunlit settlement. | Observation | Corroborated | High | W1 about 02:53–03:02, W2 about 04:53–05:06, G1 opening cave and village sequence. |
| MSHT-005 | W1 breaks and crosses the obstruction before the first shown upgrade screen. W2 browses and changes an upgrade in the opening chamber before firing at the passage. A prior upgrade choice is therefore not required for the demonstrated opening. | Observation | Direct | High | W1 about 02:53–03:08, W2 around 04:36–04:45. |

## Basic data

- P1: [Official commercial Steam listing](https://store.steampowered.com/app/1634860/Minishoot_Adventures/).
  Gives app identity, Windows support, release date, credits and the
  twin-stick interface. It distinguishes aiming assistance and
  autofire from the main input configuration.
- P2: [SoulGame Studio's launch announcements](https://steamcommunity.com/app/679900/announcements/?l=english).
  The March 6 announcement identifies April 2 as the planned date;
  the April 6 announcement confirms the release.
- R1: [Firsthand Steam PC review and controls explanation](https://jagreview.com/2024/05/19/minishoot-adventures-2024-review/),
  May 19, 2024. Describes separate sticks for steering and aiming on
  the controller, with Manual, Assisted and Automatic as distinct modes.
- G1: [Opening gun and village route](https://gemelog.jp/en/games/minishoot-adventures/walkthrough/).
  The Gun, Village, and Boost section places the first gun in the
  cave and the village after it. Later abilities are outside scope.
- W1: [Zhain Gaming launch-day Steam PC walkthrough](https://www.youtube.com/watch?v=C5UQ6bdA02E&t=149s),
  April 2, 2024. The first aiming overlay appears about 02:32,
  the dark obstruction breaks about 02:51–02:54, and the
  settlement first appears around 03:01. The keyboard prompt and
  mouse reticle indicate PC input, without identifying physical
  hardware used for each frame.
- W2: [NeatPick launch-day corroborating walkthrough](https://www.youtube.com/watch?v=-TyWIE1SIdU&t=244s),
  April 2, 2024. The in-game difficulty label is Advanced; the
  upload calls it Hard and credits an advance key. Manual is
  selected before confirmation at about 04:12. Shots break the
  same obstruction around 04:46–04:54. The settlement appears
  near 05:05. Its exact build is unverified.
- Family: `FAM-014`. A local geometry edit changes a blocked
  connection to a traversable one, while leaving the route itself
  to the player.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Steer the ship freely inside the walkable cave
  footprint, approach the obstruction, then move across the
  resulting gap and around the pools. MSHT-002–MSHT-004.
- `ACT-810` — Set the direction of the outgoing stream using the
  Manual aim input while maintaining independent movement. The
  launch direction can be held on the obstacles while the ship
  changes position on the approach. MSHT-002–MSHT-003.

### System Behaviour Genes

- `SYS-398` — The opening acquisition makes ordinary gunfire
  available as a retained interaction with compatible objects. It
  remains available after breaking the first obstruction and
  crossing the cave boundary. The mode prompt configures its
  operation. The exact acquisition trigger is not inferred from
  the prompt alone. MSHT-002, MSHT-004.
- `SYS-755` — Resolve actual shots against individual breakable
  bodies in the obstruction. A destroyed body no longer blocks
  the ship. The W1 crossing occurs while dark pieces remain
  visible at the sides, without suggesting a room-wide clear
  check. MSHT-003–MSHT-004.

### Constraint Genes

- None isolated. The solidity of the blockage is part of the
  directly observed break-and-cross relation. No separate
  movement or collision rule for every terrain type was tested.

### Information Genes

- `INF-179` — Read the cave bounds, target cluster, impact debris
  and open connection from the top-down field. The cleared
  section of the route is visibly distinct from the intact
  flanking walls and pools. MSHT-003–MSHT-004.

### Objective Genes

- `OBJ-026` — Create a navigable connection and continue to the
  illuminated cave mouth to reach the first settlement landing.
  The position of the exit is fixed. MSHT-004.

### Time Genes

- None isolated. Firing and movement can occur together. No
  separate deadline, fixed turn order or scoring window governs
  the observed crossing.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| The introductory hazard room is behind the ship and the first aiming overlay is visible | Select Manual and confirm | The overlay lists the mouse and right stick as aim inputs. The ship can now direct repeated shots at objects in the adjoining chamber while moving. | MSHT-002 |
| The ship is on the west side of the intact dark obstruction | Keep the aim at the passage and fire from the floor approach | Shots reach the obstruction, produce impact debris and remove some blocking bodies. The cave walls and pools remain. | MSHT-003 |
| In W1, a gap has become available with dark pieces still visible at the sides | Steer through the central opening | The ship passes the old barrier line and moves east. The first shown upgrade selection follows this crossing. | MSHT-003, MSHT-005 |
| The ship is east of the broken line and the illuminated mouth lies beyond the pools | Fly along the floor to the mouth and cross it | The camera changes to the sunlit settlement. The cave break did not move the ship across the boundary by itself. | MSHT-004 |

## Strategic and experiential structure

The aim input points the shots at the obstruction while the move
input controls distance and alignment. A gap is valuable once the
ship fits through it. The player can then move away from the shot
line and take the route without clearing every decorative or
peripheral object on the screen.

## Replay and variation

The witnesses approach from slightly different positions and use the
upgrade screen at different times. Both establish the original
blocked state, compatible projectile impacts and an independent
physical crossing. The evidence does not establish a minimum number
of shots or distinguish every intact side prop from loose debris.

## Adjacent systems and history

The opening ambush precedes access to the first shooting chamber.
The prior arena's termination test was not established. The village,
shop, stat allocation and later Boost and Dash acquisitions are
separate from this cave route. Assisted and Automatic are offered
by the commercial release, outside the selected Manual packet.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-810` | Ship translation and independently directed repeated gunfire |
| System Behaviour | `SYS-398`, `SYS-755` | Acquired gun, eligible dark growth, physical break and freed space |
| Constraint | None | Passage initially occupied by the same destructible bodies |
| Information | `INF-179` | Top-down floor, walls, obstruction, debris and exit |
| Objective | `OBJ-026` | Traverse the connected path and reach the sunlit landing |
| Time | None | Live inputs and successive impacts without a separate measured clock |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `882` (`GAME-0001`–`GAME-0882`).
- Exact genome matches: none.
- Tied near matches: `GAME-0615` — Skate Story (`4 / 11 = 0.363636`).
- Supported combination subsets: none.
- Scan date: 2026-12-05.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0615` — Skate Story | `ACT-008`, `INF-179`, `OBJ-026`, `SYS-398` | Both keep a capability that makes a new spatial route feasible and require the player to cross it. Skate Story's first obelisk supplies an ollie that clears local crests through board timing. Minishoot' fires independently of steering and removes solid obstruction from the floor route before crossing. | Near, `0.363636` |

## Taxonomy impact

The acquired capability, independent aim, object break, scene
feedback and reached route all fit existing definitions. The dark
growth's appearance and the particular exit are carrier parameters.

## Delta summary

The first gun removes a route obstruction without converting the
whole room into a defeat quota. The open line is demonstrated by the
ship's later movement through the space formerly occupied by the growth.

## New facts

- MSHT-002 shows the first aim configuration and later use of the
  same action outside the cave.
- MSHT-003–MSHT-004 show that sufficient local breakage precedes
  separate flight along the freed corridor.
- MSHT-005 witnesses traversal before any shown upgrade allocation.

## New genes

- None. Six existing genes cover the scoped packet.

## New combinations

- None. No verified proper subset matches the packet.

## Taxonomy changes

- None. Previous definitions and signatures retain their scopes.

## Negative results

- The footage does not establish universal breakability, the
  exact resistance of each individual body or a precise shot count.
- The first aim prompt is visible. The exact earlier trigger for
  availability of the gun and the sampled executable builds are
  unverified.

## Follow-up

An instrumented run could hold the starting gun and position fixed
and count shots by target, then measure the minimum gap through
which the ship can pass.
