---
game_id: GAME-0956
slug: crying-suns
game_title: "Crying Suns"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-019
    - ACT-096
    - ACT-1113
  system:
    - SYS-045
    - SYS-2402
    - SYS-2403
  constraint:
    - CON-071
  information:
    - INF-815
  objective:
    - OBJ-029
  time:
    - TIM-030
---

# Game: Crying Suns — Intercept a Drone and strike the enemy Hull

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Launch a Fighter from your side of the hex field. Use Tactical Pause to direct
it against an approaching Drone. After the interception, order a surviving
squadron toward the battleship and finish the enemy Hull with eligible attacks.

## Analysis scope

- Version / ruleset: full commercial Android edition, package
  `com.altshift.cryingsuns`, first released June 25, 2020. Use
  the Android Advanced Tactics-era rules documented in late 2020,
  without importing the Last Orders content or desktop input bindings.
  Platform target `PLAT-ANDROID`.
- Entry: start Chapter 1 on Normal with the starting Excelsior, then
  select the first qualifying ordinary encounter in sector 1. Enter
  with a ready basic Fighter and the starting Piercer Laser, and
  use a fight where a basic enemy Drone is deployed before the
  first squadron engagement. The sector is procedural. This fixes
  the state to observe rather than a global seed, enemy name or
  guaranteed first encounter.
- Primary decision loop: read the current hull and squadron state.
  Place the Fighter on an eligible home hex, allow it to deploy, and
  route it toward the incoming Drone. Resume between orders and use
  the basic class advantage in the live exchange. Direct a survivor
  toward the enemy Hull and use the Piercer Laser when charged.
- Exit: reach the battle result after the last enemy Hull integrity
  is depleted while your own ship remains. If surrender is offered,
  continue the selected destruction branch. Stop before the next
  travel or reward spending choice.
- Included: home deployment, destination and weapon orders, squad-level
  control, live movement and class counterplay, hull attacks, combat
  information and tactical pause.
- Excluded: map routing, officer hiring and specialty bonuses, upgrades,
  away missions, bosses, surrender settlement, flight from combat,
  advanced squad variants and precise damage or cooldown values.
- Direct-play status: no independent Android session. The original
  Android review and combat still support the interface and victory rule.
  A developer interview explains mobile pause. The selected Drone
  interception is a reproducible conditional route assembled from
  documented rules, without a captured seed or complete device run.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| CS-001 | Alt Shift commercially released the Android edition on June 25, 2020. The mobile Advanced Tactics update was separately announced later in 2020. | Confirmed | Direct | High | P1, P2, P3 |
| CS-002 | A ready squadron deploys from the friendly side of the hex field. Field orders select its destination or target. The squadron follows the order as a unit while the battle runs. | Confirmed | Corroborated | High | S1, S2, S5 |
| CS-003 | Tactical Pause stops the live simulation for orders. The Android controls can resume normal or fast play. The mobile design adds automatic pausing at significant actions. | Confirmed | Corroborated | High | P4, S1 |
| CS-004 | Basic Fighter, Drone and Frigate classes have a cyclic combat advantage. A Fighter is favoured against a Drone under comparable conditions, independent of exact observed damage. | Confirmed | Corroborated | High | S2, S3, S4 |
| CS-005 | A squadron can attack battleship sections; compatible weapons also target them. The Piercer Laser can hit a squadron or a battleship target such as the Hull when charged. | Confirmed | Corroborated | High | S1, S2, S4 |
| CS-006 | The Android view distinguishes the field from hull, squadron and weapon state. Depleting the enemy Hull is the victory condition on the destruction branch. Defeating a Drone alone does not end the fight. | Confirmed | Corroborated | High | P2, S1, S2 |

## Basic data

- Release / origin: Alt Shift, published by Humble Bundle.
- Platform: commercial Android through Google Play.
- Mechanical family: `FAM-009`, tactical forecast and counterplay. The
  opponent's deployed class and position determine the useful intercept.
- Primary sources:
  - **P1** [Alt Shift press kit](https://altshift.github.io/presskit-website/cryingsuns/),
    developer, publisher and distinct mobile release date.
  - **P2** [Official Android store listing](https://play.google.com/store/apps/details?id=com.altshift.cryingsuns),
    exact app identity, touchscreen edition and battlefield screenshots.
  - **P3** [Alt Shift's mobile Advanced Tactics announcement](https://www.youtube.com/watch?v=wmMIHcWfnxM),
    October 2020 mobile update description. This source is used as release
    metadata.
  - **P4** [Alt Shift commentary published by Unity](https://unity.com/resources/best-practices-from-successful-mobile-indies),
    identifies validation of significant mobile actions through automatic pause.
- Secondary sources:
  - **S1** [Android hands-on review](https://handheldgamingcommunity.com/crying-suns-android-review/),
    Battle System section, late-2020 hex field still, speed controls and
    zero enemy Hull condition.
  - **S2** [Neoseeker's combat and start guide](https://www.neoseeker.com/crying-suns/Beginners_Guide),
    standard starting setup, legal deployment range, Fighter classes,
    and the Piercer Laser's compatible targets.
  - **S3** [Android Central's Android coverage](https://www.androidcentral.com/crying-suns-android-game-week),
    squadron class advantages and tactical placement.
  - **S4** Community references on
    [ordinary class matchups](https://cryingsuns.fandom.com/wiki/How_to_play_guide_for_Crying_Suns)
    and [weapon target rules](https://cryingsuns.fandom.com/wiki/Weapons).
    Use the base mechanics without later figures or special abilities.
  - **S5** [eXplorminate battle description](https://explorminate.org/crying-suns-review/),
    corroborates movement orders and live resolution. The Android
    interface and edition are established independently by P2, P4 and S1.
- Claim IDs: CS-001–CS-006.

## Mechanical decomposition

### Action Genes

- `ACT-1113`: commit a ready Fighter to an eligible deployment cell
  on the player's side of the board.
- `ACT-096`: select a reachable hex to direct the deployed squadron
  toward the Drone, then redirect a survivor toward the battleship.
- `ACT-019`: select the ready ship weapon and designate an eligible
  target. In this route, commit a charged Piercer Laser to the enemy Hull.
- Claim IDs: CS-002, CS-003, CS-005.

### System Behaviour Genes

- `SYS-045`: a field squadron advances through the hex route as combat
  runs. The player does not issue a command for every flight step.
- `SYS-2402`: basic Fighters, Drones and Frigates form a cyclic matchup.
  The Fighter is the relevant counter to the Drone in this encounter.
- `SYS-2403`: eligible attacks on battleship sections and engagements
  on the field are separate. Hull integrity is depleted by suitable
  attacks on that target, including a charged Piercer Laser.
- Claim IDs: CS-002, CS-004–CS-006.

### Constraint Genes

- `CON-071`: the whole squadron gets the move or target instruction.
  Its constituent craft do not receive independent ordinary commands.
- Claim ID: CS-002.

### Information Genes

- `INF-815`: both sides' hull, squadron and weapon panels can be read
  alongside field occupancy and the visible pause state.
- Claim IDs: CS-003, CS-006.

### Objective Genes

- `OBJ-029`: deplete the opposing required battleship Hull before
  losing yours. Eliminating the blocking Drone creates an opportunity.
- Claim ID: CS-006.

### Time Genes

- `TIM-030`: stop the live combat clock while issuing orders,
  then resume movement, attacks and charge.
- Claim IDs: CS-002, CS-003, CS-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The encounter has opened with a ready Fighter in the dock | Choose an eligible home hex for the Fighter and resume | The Fighter enters the field under squadron-level control | CS-002, CS-003 |
| The enemy Drone's approach is visible from the available deployment | Pause, select a reachable intercept route and resume | The launched Fighter follows its field order over time | CS-002, CS-003 |
| The ordinary Fighter and Drone meet in combat | Allow the exchange and monitor their separate condition | The Fighter has a class advantage. Rank, damage and other intervention can still affect the outcome | CS-004 |
| The blocking Drone no longer prevents the advance | Direct a surviving squadron toward the opposing Hull | An attack from eligible range can now reduce the battleship's Hull separately | CS-002, CS-005 |
| The Piercer Laser is charged and can target the enemy Hull | Mark the Hull and let time advance | The eligible shot resolves and the weapon begins its own reload | CS-003, CS-005 |
| The opposing battleship has remaining Hull integrity | Continue eligible Hull attacks on the destruction branch until the final integrity is gone | The ship battle is won if the player ship remains | CS-006 |

## Strategic and experiential structure

The player controls where a whole squadron enters and where it goes next.
The encounter state can change while the squadron travels, so the pause
allows its destination to be reconsidered. The class advantage helps
clear an interception. It is the follow-through against the Hull that
wins the battle. A charged battleship weapon gives a second way to apply
that pressure without requiring another squadron to cross the board.

## Replay and variation

Begin with the stated loadout and encounter predicate. If a generated
battle presents a different class, it is outside this selected trace.
Separate the first deployed fighter order, first counter engagement and
first successful Hull hit. Compare the state just before and after
resuming. Do not infer precise damage, the entire enemy spawning schedule
or victory from the first exchange.

## Adjacent systems and history

Dock repairs and officer bonuses affect availability. Squadron re-entry,
terrain effects, special classes and different enemy layouts can change
the counter decision. Subsequent encounters and campaign travel are outside
this unit.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-019, ACT-096, ACT-1113 | Choose weapon targets and order a launched squadron across the board |
| System Behaviour | SYS-045, SYS-2402, SYS-2403 | Live path resolution, squadron class advantage and battleship target damage |
| Constraint | CON-071 | Commands apply to the squadron as a whole |
| Information | INF-815 | Inspect field and vessel state independently |
| Objective | OBJ-029 | Destroy the required opposing battleship |
| Time | TIM-030 | Pause for commands and resume continuous combat |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `955` (`GAME-0001`–`GAME-0955`).
- Exact genome matches: none.
- Tied near matches: `GAME-0027` — Bad North: Jotunn Edition (`3 / 19 = 0.157895`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Bad North: Jotunn Edition (GAME-0027)](bad-north.md) | ACT-019, CON-071, SYS-045 | Both issue commands to groups whose members act while the simulation advances. Bad North relocates defensive squads over terrain to meet incoming island raids. Crying Suns launches from a battleship, uses a class matchup at a chosen interception and sends a surviving squadron toward the opposing Hull. | Near, `0.157895`. |

## Taxonomy impact

- Add `ACT-1113`, `SYS-2402`, `SYS-2403` and `INF-815`. Reuse six
  existing genes. See
  [Taxonomy Change 692](../../../research/taxonomy-changes/TAXONOMY_CHANGE_692.md).

## Negative results

- `ACT-346` arranges formations before a battle. A ready Crying Suns
  squadron launches into the current battle through a home deployment cell.
- `SYS-1875` amplifies strength for subtracting groups in a committed
  sequence. These squadrons exchange attacks on a pausable live board.
- `SYS-1107` resolves FTL's particular shield, room and hull effects.
  No FTL shield or projectile sequence is attributed to this encounter.
- No combination is a proper subset of this signature.

## Delta summary

Launch a Fighter, intercept the Drone using group orders on a pausable
field, then attack the battleship's Hull with a surviving squadron and
a suitable weapon.

## New facts

- [Confirmed | Corroborated | High] On Android, pause separates
  order selection from live execution (CS-002, CS-003).
- [Confirmed | Corroborated | High] The basic class counter helps remove
  a Drone, while Hull depletion settles the destruction branch
  (CS-004–CS-006).

## New genes

- [Observation | Corroborated | High] Home deployment, the class cycle,
  ship-section attacks and independent field and vessel information.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_692` records four new
  boundaries and six reuses.

## New questions

- Which early route generations give the cleanest one-on-one Drone intercept?
- How do dock condition and an officer's ability affect the same follow-up?
