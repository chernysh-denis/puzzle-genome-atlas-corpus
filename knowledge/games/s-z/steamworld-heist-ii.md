---
game_id: GAME-0745
slug: steamworld-heist-ii
game_title: "SteamWorld Heist II"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-014
    - ACT-019
    - ACT-956
  system:
    - SYS-292
    - SYS-534
    - SYS-537
    - SYS-1792
  constraint:
    - CON-455
  information:
    - INF-043
    - INF-667
  objective:
    - OBJ-381
  time:
    - TIM-005
---

# Game: SteamWorld Heist II — take the ceiling ricochet and meet Wesley

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The named crew, positions, roof and damage readouts are local instance parameters.

## Analysis scope

- Version / ruleset: English Nintendo Switch commercial digital base game,
  released 8 August 2024. Tutorial enabled. The two launch-week recordings
  label their platform Nintendo Switch. Exact installed builds and difficulty
  selections are unverified. Only their matching tutorial rules are admitted.
- Structured analysis target: `PLAT-NINTENDO-SWITCH` with the eShop base edition,
  tutorial and Royal Navy Shipyard boundary in `knowledge/platforms/games.json`.
- Primary decision loop: select a reachable position with a useful sight line,
  take cover for the hostile phase, adjust the sloped-roof ricochet and fire,
  then link up with the second crewmate and settle the remaining room fight.
- Entry and exit: start when Daisy opens the first furnace compartment in
  Royal Navy Shipyard after the exterior guard tutorial. Stop when the
  remaining guards are down and `Steal back your submarine` appears alongside
  `Crew must survive`. Both crew remain inside the shipyard.
- Included: local movement bands and cover position, player and Navy phases,
  Power Shot and the sniper preview, ceiling reflection, ordinary attack
  closure, the upper route to Wesley, his playable arrival and the evidenced
  room-clear continuation. Wesley's throwable area attack is an observed local
  option used differently by the two players.
- Excluded: exterior guard tutorial, exact movement distances and critical
  random implementation, full reflections across all weapon types, upgrade
  and crew progression, later shipyard fights, the completed submarine theft,
  extraction, world combat and post-launch rules outside the tutorial.
- Potential scoped modules: the ensuing submarine recovery and later ship
  battles each require their own scope and source traces.
- Direct-play status: no personal Switch launch. Two attributed Switch
  recordings were examined in background still frames without sound.
  The input labels, positions and outcome are visible. Exact installed
  builds, control telemetry and device mode are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SWH2-001 | Thunderful's English-language Switch digital base game launched on 8 August 2024. Publisher documentation describes freely aimed, reflecting shots in turn-based combat and a sniper weapon's laser guide. | Observation | Corroborated | High | P1, P2, P3 |
| SWH2-002 | Opening the door reveals the furnace compartment. Daisy moves from the lower approach to the upper barrel position via the ladder. A long movement ends her current turn and the Navy phase intervenes before her next decision. | Observation | Corroborated | High | W1 4:10–4:35; W2 5:03–5:26 |
| SWH2-003 | Daisy uses Power Shot, then tunes the rifle aim without changing position. The Attack panel labels Fire as ending that crewmate's turn and displays 3–4 total damage, including a +1 Power Shot component and a separate conditional critical component. The laser reaches the sloping roof and bends downward toward the guard. | Observation | Corroborated | High | P3; W1 4:37–4:51; W2 5:28–5:58 |
| SWH2-004 | Confirmation from the upper shelf sends the shot to the roof and down to the guard behind the lower barrel. Both successful traces display damage 3 and the guard falls. At the next player window Daisy may move toward the upper door. | Observation | Corroborated | High | W1 4:51–4:57; W2 5:58–6:05 |
| SWH2-005 | Moving from the upper door leads to the lower furnace scene and Wesley's arrival. The interface provides two crew portraits, changes the selected actor to Wesley with his own commands and leaves `Crew must survive` in the active list. The crew is controllable while guards still remain. | Observation | Corroborated | High | W1 4:57–5:18; W2 6:05–6:26 |
| SWH2-006 | The grenade command gives the current crew member an area preview. The chosen area visibly resolves in an explosion. W1 still needs another attack after its throw, while W2 catches the remaining hostile group with its throw. | Observation | Corroborated | High | W1 5:18–5:47; W2 6:26–6:43 |
| SWH2-007 | When the last guards in the local fight have gone down, the crew exchange dialogue and Leeway gives a separate order. `Steal back your submarine` now appears alongside `Crew must survive`, and the next crew decision remains in the shipyard. | Observation | Corroborated | High | W1 5:46–6:05; W2 6:42–7:02 |

## Basic data

- Release / origin: SteamWorld Heist II by Thunderful Development
  and Thunderful Publishing. The target is the English Nintendo Switch
  digital base game, dated 8 August 2024.
- Mechanical families: FAM-007 for boundary reflection of a freely aimed
  projectile and FAM-009 for positioning and responding across combat phases.
- Official documentation, checked 2026-11-27:
  - **P1:** [Nintendo Switch release page](https://www.nintendo.com/en-gb/Games/Nintendo-Switch-download-software/SteamWorld-Heist-II-2558196.html).
    Identifies the download, release date, language options and commercial rules.
  - **P2:** [Thunderful's launch announcement](https://thunderfulgames.com/steamworld-heist-ii-is-out-now/).
    Confirms commercial availability and distinguishes the base game from
    the soundtrack bundle.
  - **P3:** [Thunderful's developer gameplay description](https://thunderfulgames.com/gameplay-deep-dive-gunning-for-victory-in-steamworld-heist-ii/).
    Explains turn-based combat, reflection and the sniper guide. The retail
    witnesses supply the specific room and state changes.
- Attributed gameplay traces:
  - **W1:** [Handheld Players, Nintendo Switch opening, 4:10–6:05](https://www.youtube.com/watch?v=deI2o7eXN7I&t=250s).
    Published in launch week. Shows the door and first guard, the sloped-roof
    shot, the reunion and clearance using the throw and another attack.
  - **W2:** [Nindie Spotlight, Nintendo Switch opening, 5:03–7:02](https://www.youtube.com/watch?v=ppjeNPI67p8&t=303s).
    Published in launch week. Reveals the same reflection, control of Wesley
    before the room clears, and a different successful throw.
- Claim IDs: SWH2-001 to SWH2-007.

## Mechanical decomposition

### Action Genes

- ACT-014: select the legal upper stopping position for Daisy. After
  the first guard is defeated, select her route toward the upper door
  (SWH2-002, SWH2-004, SWH2-005).
- ACT-019: select the new crewmate's grenade ability, place its displayed
  area and confirm the throw. This command specifies an area rather than
  the rifle's continuing free-aim line (SWH2-005, SWH2-006).
- ACT-956: adjust rifle direction from Daisy's chosen stopping position
  and separately commit Fire (SWH2-003, SWH2-004).

### System Behaviour Genes

- SYS-292: the thrown grenade travels and resolves its blast in the
  currently targeted area; a guard outside the result can survive
  (SWH2-006).
- SYS-534: action resources refresh for an available crew member at
  the crew phase. A long movement or terminal attack can leave no
  commands for that actor until the next refresh (SWH2-002 to SWH2-005).
- SYS-537: the currently active Navy side takes commands in its own
  window, including the first guard's response while Daisy is on the
  upper shelf (SWH2-002).
- SYS-1792: the committed rifle projectile reflects at the sloped
  solid roof and can strike during the redirected segment
  (SWH2-003, SWH2-004).

### Constraint Genes

- CON-455: current actor readiness gates a move or shot. The displayed
  `Attack` closes that crewmate's ordinary turn even if movement would
  otherwise have remained. This does not close Wesley's separate
  command authority when he is available (SWH2-002 to SWH2-006).

### Information Genes

- INF-043: available stopping markers show which position can be
  selected with the current movement allowance (SWH2-002, SWH2-005).
- INF-667: the active rifle guide includes the segment beyond the
  deflecting roof before Fire is selected (SWH2-003, SWH2-004).

### Objective Genes

- OBJ-381: find Wesley, see him become playable while the fight is
  active, defeat the remaining guards with the crew alive, and receive
  the next objective without leaving the shipyard mission
  (SWH2-005 to SWH2-007).

### Time Genes

- TIM-005: plan and use available unit commands during the Cowbots
  phase. The intervening Navy phase resolves before another crew
  planning window (SWH2-002, SWH2-004 to SWH2-006).

## Reproducible transitions

| Before | Action or event | Local resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Daisy is below the upper barrel with the first guard across the furnace | Choose the highlighted upper position and confirm the approach | Daisy reaches the upper shelf; the long move hands off to the Navy phase | Movement position and turn availability are separate state | SWH2-002 |
| Daisy is on the upper shelf with a fresh crew turn | Apply Power Shot, enter Attack and aim at the sloping roof | Attack shows a boosted damage band and the projected line turns down toward the guard | Position, aiming and readout precede shot commitment | SWH2-003 |
| The reflected portion of the aim crosses the guard's exposed top | Confirm Fire | The shot reaches the guard on the reflection, shows damage 3 and drops the guard | The displayed bank path can hit a guard who is behind cover | SWH2-004 |
| The upper doorway is reachable after the shot | Approach and use the door | Wesley appears and becomes controllable with his own ability commands while guards are active | Meeting the ally changes the active crew before clearing the room | SWH2-005 |
| Both crew are active and hostile crew remain on the lower floor | Throw into the displayed area and use an aimed follow-up if a guard survives | The blast affects the chosen area and the local fight continues until the remaining guards fall | Reuniting and clearing the encounter are distinct results | SWH2-006 |
| Both crew remain after the last local guard falls | Advance through the exchange | The submarine objective appears and the next crew phase starts in the same area | This is a local objective handoff inside the continuing mission | SWH2-007 |

## Strategic and experiential structure

The upper position gives the rifle a usable roof angle. The visible reflected
path lets the player reason about reaching the exposed guard rather than
moving the muzzle directly toward the cover. A long move can yield a Navy
phase first. Reaching Wesley grows the available team before its new
commands are used to finish the local fight.

## Replay and variation

Both players choose the same bank-shot route and each shows damage 3
against the first guard. The two later grenade placements resolve
different remaining enemy sets. The separate critical band is visible,
but no random algorithm or guaranteed result beyond the observed
branch is claimed.

## Adjacent systems and history

The deflection shares planar projectile reflection with
[BALL x PIT](../a-f/ball-x-pit.md), but here the player aims each shot
from a previously moved crew member and sees a reflected guide before
committing. The original target position, angle, Power Shot increment
and damage band do not require four new gene types.

## Normalised genome

- Action: ACT-014, ACT-019, ACT-956.
- System Behaviour: SYS-292, SYS-534, SYS-537, SYS-1792.
- Constraint: CON-455.
- Information: INF-043, INF-667.
- Objective: OBJ-381.
- Time: TIM-005.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `744` (`GAME-0001`–`GAME-0744`).
- Exact genome matches: none.
- Tied near matches: `GAME-0176` — XCOM 2 (`6 / 31 = 0.193548`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [XCOM 2 (GAME-0176)](xcom-2.md) | ACT-014, ACT-019, CON-455, SYS-534, SYS-537, TIM-005 | Both budget separate crew actions and settle enemy commands in a later phase. XCOM 2 addresses a chosen target and reads an attack-odds preview under cover. The shipyard rifle is aimed along a chosen direction with a reflected line, and the local fight folds in a second playable crew member before the next order. | Near, `0.193548`. |

## Taxonomy impact

Keep separate the free-aim input, the pre-shot reflected guide and the
actual collision rule. The new objective nests the roster change and
local clearance inside the continuing mission.

## Negative results

- Meaningful angle changes are possible before Fire. The two traces
  do not establish steering after launch.
- The closing order is not a submarine pickup, an extraction, or the
  final shipyard mission result.
- The visible damage band and two matching successful hits are not a
  measurement of the hidden critical sampling implementation.

## Delta summary

Add the original Switch tutorial furnace encounter through tactical
repositioning, reflected shot, crew reunion and the next objective.

## New facts

- The sniper preview shows the first visible leg through the ceiling
  reflection before committing the shot.
- Wesley becomes controllable before the local fight is cleared.

## New genes

ACT-956, INF-667 and OBJ-381.

## New combinations

None. The genome was checked against all 274 verified combinations.

## Taxonomy changes

[Taxonomy Change 490](../../../research/taxonomy-changes/TAXONOMY_CHANGE_490.md)
records the aim input, reflected guide and paired reunion and clearance.

## Next recommended game

Continue Selection 065 with Bonk's Adventure on the original TurboGrafx-16 HuCard.

## Why this game

The first furnace fight gives a small commercial case where a manual
shot, previewed reflection and completed local objective are independently
observable.

## Review status

Reviewed 2026-11-27 for the launch-era English Nintendo Switch first
furnace encounter. No personal launch or verified installed version.
