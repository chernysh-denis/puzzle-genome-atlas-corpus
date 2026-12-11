---
game_id: GAME-0978
slug: echo-point-nova
game_title: Echo Point Nova
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-341
    - ACT-361
    - ACT-1123
  system:
    - SYS-653
    - SYS-2425
  constraint: []
  information:
    - INF-821
  objective:
    - OBJ-029
  time:
    - TIM-003
---

# Game: Echo Point Nova — Cross the floating arena and settle one local scan

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The grapple pulls the explorer toward chosen terrain.
The hoverboard changes how quickly the explorer crosses
the approach and the fight. Neither movement action
substitutes for the scan's required hostile defeats.
The cleared encounter exposes a separate perk pickup.

## Analysis scope

- Version / ruleset: full Windows base game on Steam,
  app 1836730, released September 24, 2024, `PLAT-WINDOWS-PC`.
  Use the September 2024 launch-window solo rules for
  the regular Mushroom Garden scan, labelled Beginner
  as a location in the recorded approach.
- Entry: the explorer already has the hoverboard and
  grapple after the early equipment route. Cross the
  gaps to the still inactive Mushroom Garden terminal.
  Its panel announces 20 enemies in the observed run.
- Primary decision loop: use surf and grapple to reach
  the arena, deliberately start the scan, move to aim
  independently at enemies while they advance and fire,
  and check the live count after credited defeats.
  The last defeat settles the scan. Return to the opened
  chest and separately collect the exposed perk.
- Exit: the scan is recorded complete and Adrenaline
  appears in the acquisition feedback. Stop at that
  acquisition. The later equip decision is visible as a
  separate instruction.
- Included: approach to Mushroom Garden, steering and
  surf, attached pull, the terminal's start and remaining
  count, one regular combat clear and its chest pickup.
- Excluded: earlier equipment pickups as independent
  challenges, exact grapple range or speed, optional
  weapon mastery, perk loadout and slow-time activation,
  other scans, campaign totals, multiparty scaling,
  and later Rogue, Under the Clouds and New Game Plus rules.
- Direct-play status: no independent Windows run.
  The September 26 full PC recording shows the named
  scan and its results. The storefront dates the commercial
  release; launch-week reviews corroborate movement. No
  executable checksum or patch number is visible in the trace.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| EPN-001 | Greylock Studio launched the full commercial Steam Windows game on September 24, 2024. The scoped launch-window PC recording uses the regular solo campaign. | Confirmed | Corroborated | High | P1, P2, R1, S1 |
| EPN-002 | The hoverboard supports rapid movement across eligible terrain with the firearm still available. An eligible grapple visibly pulls the explorer across the gap, with steering during the pull. | Confirmed | Corroborated | High | P1, R1, S1 |
| EPN-003 | Reaching Mushroom Garden and entering its terminal area do not start the fight. The local command starts a scan whose panel announces 20 enemies. | Confirmed | Corroborated | High | R1, S2 |
| EPN-004 | The fight updates a remaining-hostiles count while the explorer can change position and shoot. The 20, 19 and late 3 states appear before settlement. | Confirmed | Corroborated | High | R1, S2 |
| EPN-005 | The final required defeat replaces the active count with scan completion and opens the chest. The new instruction is to collect Adrenaline. | Confirmed | Corroborated | High | R1, S2, S3 |
| EPN-006 | Approaching the exposed reward separately records Adrenaline as found. A further instruction offers the perk loadout. | Confirmed | Direct | High | R1 |

## Basic data

- Release / origin: developed and published by Greylock Studio.
- Mechanical family: `FAM-010`, real-time system pressure.
  Movement and combat inputs remain available while the
  encountered enemies act, and the encounter resolves at
  a finite clearance condition.
- Primary sources:
  - **P1** [Greylock Studio Steam product](https://store.steampowered.com/app/1836730/Echo_Point_Nova/),
    release date, original platform, solo mode and movement toolkit.
  - **P2** [Launch announcement](https://steamcommunity.com/games/1836730/announcements/detail/4706913871782495946),
    distinguishes the full campaign and its scan fights from the demo.
- Recorded play:
  - **R1** [CyberByte's full Windows playthrough](https://www.youtube.com/watch?v=MtBsvFiaptc&t=300s),
    published September 26, 2024. At 4:24 a visible pull toward
    terrain demonstrates grapple steering on the approach.
    At 5:00 Mushroom Garden is identified and the board is
    visible in the crossing. At 5:11 and 5:14 the board is
    visible during the approach with the revolver still
    available. At 5:16 the idle scan panel reads
    `ENEMY COUNT: 20` and offers the start action.
    At 5:19 the combat display reads `20 REMAINING`.
    At 5:23 it reads 19 after a defeat. The board tip is
    visible in the active encounter at 5:20 and 5:47.
    At 6:13 the late overlay shows 3 remaining.
    By 6:21 the scan completes and the chest opens.
    At 6:26 the perk is still visible awaiting pickup.
    At 6:30 the game reports Adrenaline found and asks the
    player to use the separate perk menu. At 6:34 the
    terminal still reports the scan completed.
- Secondary sources:
  - **S1** [PC Gamer's launch-week play report](https://www.pcgamer.com/games/fps/the-best-fps-of-2024-so-far-is-echo-point-nova-a-usd25-hyper-mobile-co-op-shooter-i-cant-put-down/),
    the separate held surf input, grapple and in-combat movement.
  - **S2** [New Game Network's review](https://www.newgamenetwork.com/article/2835/echo-point-nova-review/),
    scan activation, required defeats and the later reward.
  - **S3** [Early scan reward ledger by Capra Kid](https://steamcommunity.com/sharedfiles/filedetails/?id=3345070307),
    attributes the regular Mushroom Garden scan's reward
    to Adrenaline. Its first recorded rules date is October 8, 2024.

## Mechanical decomposition

### Action Genes

- `ACT-008`: steer the explorer across the island's
  connected surfaces. Claims EPN-002 and EPN-004.
- `ACT-161`: aim and fire the active weapon at a
  reachable enemy during the scan. Claim EPN-004.
- `ACT-341`: commit the terminal's local start command
  while the regular scan is inactive. Claim EPN-003.
- `ACT-361`: select an eligible point on terrain and
  commit the grappling approach. Claim EPN-002.
- `ACT-1123`: hold surf to use the board without
  replacing the independently usable firearm.
  Claims EPN-002 and EPN-004.

### System Behaviour Genes

- `SYS-653`: accepted tether attachment pulls the
  explorer toward the addressed terrain as the view can
  influence the trajectory. Claim EPN-002.
- `SYS-2425`: the final required defeat opens the
  authored chest and exposes a perk with separate
  acquisition. Claims EPN-005–EPN-006.

### Information Genes

- `INF-821`: before activation show the declared count,
  during combat show the remainder, and after settlement
  show the separate perk direction.
  Claims EPN-003–EPN-005.

### Objective Genes

- `OBJ-029`: remove the finite required hostile set
  in the activated regular scan. Claims EPN-003–EPN-005.

### Time Genes

- `TIM-003`: accept movement and shots while opponents
  move and fire in the active arena. Claim EPN-004.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Explorer has both movement tools on the approach | Address terrain with the grapple. Steer in the pull and use surf to cross supported terrain | The explorer changes position while retaining the current weapon. The local count has not started | EPN-002 |
| Inactive Mushroom Garden panel showing 20 | Commit the start command at the terminal | Active scan begins and displays 20 remaining | EPN-003 |
| Active scan and visible enemies | Reposition on the arena and fire independently at a reachable hostile | Credited defeat lowers the count. The board stays available for later movement | EPN-002, EPN-004 |
| Last required hostile remains | Defeat it while still active | Scan completion replaces the active count and the chest opens | EPN-005 |
| Cleared arena, Adrenaline exposed | Move to the chest and collect the reward | Acquisition records Adrenaline. Further equip instructions remain separate | EPN-006 |

## Strategic and experiential structure

Grapple pulls the explorer across the approach; surf
preserves mobility on the island and makes changing
firing positions quicker. The player can use fire at
the new position and still track the finite objective.
The completion signal then changes the next movement
goal from enemies to the fixed reward site.

## Replay and variation

Reach the regular Mushroom Garden scan with the
grapple and hoverboard. Observe the panel before
starting. Cross the platform during the fight to
compare board movement and separately aimed shots.
A visible weapon upgrade can appear before the scan is
finished. Check the remaining count, the later scan
completion and then the perk notification at pickup.
The 20-enemy total is the documented sample. The
scope does not prescribe enemy positions or a universal
total for every mode or later version.

## Adjacent systems and history

Greylock Studio's earlier Severed Steel uses scripted
stunt protection and separately powered slow time. The
current scope ends at acquisition of Adrenaline and
does not analyse its activation rule. The original
regular scan is distinct from the later bonus
challenge, expansion game modes and replacement
movement tools.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-161, ACT-341, ACT-361, ACT-1123 | Move, aim and fire, start the scan, grapple to terrain and hold surf |
| System Behaviour | SYS-653, SYS-2425 | Pull the explorer along an accepted tether and release the reward after the final defeat |
| Information | INF-821 | Show the announced count, remaining targets and separate reward direction |
| Objective | OBJ-029 | Defeat the finite required hostile set |
| Time | TIM-003 | Movement and attacks continue while hostile actions resolve |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `977` (`GAME-0001`–`GAME-0977`).
- Exact genome matches: none.
- Tied near matches: `GAME-0965` — Soul Blazer (`4 / 13 = 0.307692`); `GAME-0975` — Tempest 2000 (`4 / 13 = 0.307692`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Soul Blazer (GAME-0965)](../s-z/soul-blazer.md) | ACT-008, ACT-161, OBJ-029, TIM-003 | Soul Blazer clears the declared lair and then requires stepping onto its green tile to close it and restore a resident. Echo Point Nova begins from a chosen scan, lets the explorer move by board or grapple, and opens the perk chest at the final required defeat. | Near, `0.307692`. |
| [Tempest 2000 (GAME-0975)](../s-z/tempest-2000.md) | ACT-008, ACT-161, OBJ-029, TIM-003 | Tempest 2000 ties ordinary fire to the occupied rim corridor and lets a departure pickup change the first reward on the next web. Echo Point Nova aims freely while repositioning across the arena and sends the player to a fixed perk chest after the count closes. | Near, `0.307692`. |

## Taxonomy impact

- Add `ACT-1123`, `SYS-2425` and `INF-821`. Reuse seven
  existing genes. See [Taxonomy Change 714](../../../research/taxonomy-changes/TAXONOMY_CHANGE_714.md).
- No supported combination subset.

## Negative results

- Discovering the location or reaching the terminal
  does not start the encounter without the local command.
- Mid-fight weapon upgrade feedback does not settle
  the scan. The remaining count continues.
- The visual completion and opened chest precede
  perk acquisition. Acquisition precedes any later equip step.

## Delta summary

Grapple and surf solve traversal and positioning.
A separate terminal command starts the finite count.
The final credited defeat opens the reward chest,
and a later pickup records its perk.

## New facts

- [Confirmed | Corroborated | High] Board traversal
  retains a usable firearm and is distinct from the
  addressed grapple approach (EPN-002, EPN-004).
- [Confirmed | Corroborated | High] The regular
  Mushroom Garden scan advertises 20 enemies in the
  scoped recording and releases a collectible perk
  after the final necessary defeat (EPN-003–EPN-006).

## New genes

- [Observation | Corroborated | High] `ACT-1123`,
  engage board traversal while retaining aimed fire.
- [Observation | Corroborated | High] `SYS-2425`,
  release a separately collected scan reward on the last defeat.
- [Observation | Corroborated | High] `INF-821`,
  expose the scan count across its start, fight and reward states.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_714`
  records three additions and seven reuses.

## New questions

- How does the same regular scan scale with additional
  players or alternate validated campaign settings?
