---
game_id: GAME-0818
slug: minecraft-dungeons-ii
game_title: Minecraft Dungeons II
analysis_status: reviewed
reviewed: 2026-12-02
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-341
    - ACT-1000
  system:
    - SYS-215
    - SYS-788
  constraint:
    - CON-402
  information:
    - INF-179
  objective: []
  time:
    - TIM-003
---

# Game: Minecraft Dungeons II — First Squid Coast gate

## Analysis scope

- Version / ruleset: English-language commercial Standard Edition base
  game for Xbox Series X|S, Xbox product `9P5786PJB9RP`, released
  September 29, 2026. Solo opening route in the release window. A
  separate Xbox Series X install shows `1.1.1.0` on October 1. The
  gameplay recordings do not independently identify their build numbers.
- Entry and exit: begin at the movement prompt in Escape from Squid
  Coast, with a basic sword and ranged attack already available.
  Reach the first group of five zombies, clear the group, operate the
  lever and pass the first camp gate. Stop when the camp investigation
  objective appears, before the following cutscene and fight.
- Primary decision loop: walk toward the camp marker and move around
  the approaching zombies. Use the close attack or fire the bow from
  farther away without changing loadout. Read the remaining shots and
  local defeat count. After the required group is down, approach the
  gate lever and interact to open the path.
- Completion: in the reviewed ranged pass the prompt initially shows
  zero of five. The bow count falls from 15 to 13 and later shows 12
  while the defeat counter shows three of five. After the group
  falls, the objective changes to opening the gate. The shot count
  rises during the approach and interaction. The gate opens on the
  lever command, allowing the hero into camp.
- Included: starting melee weapon and bow, direct movement along the
  path, close and ranged commands, autonomous live threats, finite
  ready shot stock and automatic replenishment, a local required
  hostile set, the prompt and separate manual gate opening. The
  approach includes the jump lesson. No jump-attack result is claimed.
- Excluded: weapon rarity, loadout swaps, exact attack or recharge
  rates, roll invulnerability, loot tables, later rescues and the
  dock ambush, completion of the full quest, dungeon matchmaking,
  co-op, campaign progression past the gate and downloadable content.
  Post-launch balance and the December expansion are untested here.
- Direct-play status: no own Xbox session or licence inspection.
  Two English Xbox Series X-labelled recordings and an attributed
  independent installation were inspected in silent background frames.
  The install version is evidence from the version screen of that
  specific console. No exact build or current-patch equivalence is
  asserted for either gameplay recording.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MD2-001 | The commercial Standard Edition includes the full base campaign and shipped on Xbox Series X and Series S on September 29, 2026. One attributed October 1 install shows version 1.1.1.0. | Observation | Corroborated | High | P1, P2, W3 |
| MD2-002 | The opening teaches movement and a melee attack on the way to camp. The hero enters with a visible melee weapon and ready bow shots. A ranged attack uses a separate command from the close strike; the opening bow volley follows the melee lesson without a loadout swap. | Observation | Corroborated | High | P3, W1, W2, W4 |
| MD2-003 | Nearby zombies remain active as the player relocates or attacks. The ranged pass registers damage and kills at visible separation from the target. | Observation | Corroborated | High | W1, W2 |
| MD2-004 | Ranged shots debit the visible count. It refills automatically during ordinary time without needing an arrow pickup or manual reload. The displayed count is immediately ready stock. | Observation | Corroborated | High | P3, W1 |
| MD2-005 | The first camp approach asks for five local defeats. At initial contact the count shows zero of five. Ranged hits advance it and the objective changes after the group falls. | Observation | Corroborated | High | W1, W2, W4, S1 |
| MD2-006 | Defeating the required zombies advances to opening the gate. A separate nearby interact command at the lever is followed by an open passage and the camp investigation prompt. | Observation | Corroborated | High | W1, W2, W4, S1 |
| MD2-007 | The local combat counter, objective marker, world actors, eligible lever and current bow stock give actionable information without a future threat schedule. | Observation | Corroborated | High | W1, W2 |

## Basic data

- Release / origin: Mojang Studios and Double Eleven, Xbox Game Studios.
  The September 29 release includes the base game for Xbox Series X|S.
- Platform or physical form: `PLAT-XBOX-SERIES`, Microsoft Store
  Standard Edition or the base game entitlement through Game Pass.
  The record does not infer how the players obtained access.
- Mechanical families: `FAM-010` for decisions during approaching
  threats and live replenishment of the active ranged resource.
- Primary sources accessed 2026-12-02:
  - P1: [Xbox Standard Edition product](https://www.xbox.com/en-us/games/store/p/9P5786PJB9RP)
    and [Mojang launch announcement](https://www.minecraft.net/en-us/article/minecraft-dungeons-ii-is-live).
    These mark the Xbox Series X|S commercial release and its date.
  - P2: [Official edition and ownership guide](https://help.minecraft.net/hc/en-us/articles/48779201191437-Minecraft-Dungeons-II-Editions-Ownership-and-Purchase-Support).
    Standard Edition includes the full base campaign. Additional
    content is accounted for separately.
  - P3: [Mojang gameplay systems](https://www.minecraft.net/en-us/article/minecraft-dungeons-ii-gameplay-systems)
    and [official base-game mechanics overview](https://www.minecraft.net/en-us/about-dungeons-ii).
    These explain automatic recovery of ammunition, the melee and
    ranged equipment choices and the distinct jump and dodge moves.
    W1 establishes those parts visible in the commercial opening.
  - P4: [Official Dungeons II changelog index](https://feedback.minecraft.net/hc/en-us/sections/49286492925453-Minecraft-Dungeons-II-Changelogs).
    Later maintenance and expansion changes are outside the measured
    release-window route.
- Firsthand records accessed 2026-12-02:
  - W1: [Video Gaming World, Xbox Series X opening](https://www.youtube.com/watch?v=8WWI1CUxY3s&t=208s),
    posted September 30, 2026. Around 03:28 the movement lesson begins
    and the HUD shows 15 shots. The melee and jump prompts precede
    the camp fight. At 04:47 the local display reads zero of five.
    At 04:49 the shot count is 13, and around 04:51 the display shows
    three of five with 12 shots. By 04:54 the objective is to open
    the gate. Around 04:56 the lever shows the A interaction prompt.
    Around 04:58 the passage is open, 13 shots are visible and
    investigation is the next objective.
  - W2: [Skycaptin5, Xbox Series X campaign](https://www.youtube.com/watch?v=UQAZOpaNr5A&t=300s),
    posted September 30, 2026. Around 05:00–05:10 the hero follows the
    melee and jump prompts. At about 05:12–05:21 the local fight gives
    way to the gate interaction and passage into camp. This record
    corroborates the route and completion with a different approach.
  - W3: [Geek Aloud, Xbox Series X installation](https://www.youtube.com/watch?v=qdgUgJA66S8&t=750s),
    posted October 1, 2026. Around 12:32–12:37 the console's Manage
    screen identifies Minecraft Dungeons II and version `1.1.1.0`.
  - W4: [No-commentary commercial walkthrough](https://www.youtube.com/watch?v=N9IIZz0ShO4&t=119s),
    release-window record. The movement and close-attack prompts
    lead to the gate between about 02:00 and 02:28. The later
    ranged tutorial on the same route shows its distinct control.
    Used for control and objective corroboration. Its console
    attribution and build are unverified.
- Supplementary firsthand account accessed 2026-12-02:
  - S1: [Gamer Guides, Escape from Squid Coast](https://gamer-guides.com/minecraft-dungeons-2/minecraft-dungeons-2-escape-from-squid-coast/),
    route steps 1–3 distinguish the five zombies from the lever.
    Exact health values and the rest of the quest are outside the packet.

## Mechanical decomposition

### Action Genes

- `ACT-008`: directly steer the hero along the shore, cross the guided
  stepping stones and choose a distance from the camp enemies.
- `ACT-161`: direct the available melee strike or bow shot into a
  reachable zombie while the combat state remains live.
- `ACT-341`: approach the gate mechanism and use its indicated
  interaction to move the physical gate.
- `ACT-1000`: issue the close strike and the ranged shot using
  separate assigned combat inputs. Both starting weapons are ready
  within the same retained gear configuration.

### System Behaviour Genes

- `SYS-215`: resolve direct attacks against approaching zombies in
  live range and positioning. Individual defeats advance the objective.
- `SYS-788`: spend ready shots and let the bow stock recover with
  no pickup or reload command. The player can keep traversing or
  take another non-bow action during the refill.

### Constraint Genes

- `CON-402`: the first camp passage stays closed during the finite
  five-zombie objective. After the clear, operate its lever. The gate
  is still closed in the frame that shows the lever interaction.

### Information Genes

- `INF-179`: see the approaching group and current route in the
  local field. The mini-map and objective show the next marker.
  The tally, shot count and contextual A cue distinguish the combat,
  resource and gate states.

### Objective Genes

- None independently scoped. The local quota enables the gate action.
  Settlement of Escape from Squid Coast and its rewards comes later.

### Time Genes

- `TIM-003`: hostiles keep moving during direct inputs and the bow
  stock can recover over elapsed time during traversal.

## Reproducible transitions

| Before | Choice or event | Bounded resolution | Claim |
| --- | --- | --- | --- |
| Starting position outside the camp | Steer through the opening path and try the prompted melee attack | The route and nearby targets change in real time. The UI shows a ready ranged stock in the same loadout. | MD2-002, MD2-003 |
| Zombies occupy the first gate approach, zero of five defeated | Fire from separation with the ranged input | Ranged damage resolves. Ready shots fall and the tally advances as the required enemies are defeated. | MD2-003–MD2-005 |
| Three of five visible defeats | Finish the remaining required enemies | The active prompt changes to opening the gate. The closed obstacle remains visible. | MD2-005, MD2-006 |
| Clear group, closed gate, bow stock below start | Approach and activate the prompted lever | Ready stock rises with time. The separate lever interaction opens the passage and advances the camp objective. | MD2-004, MD2-006, MD2-007 |

## Strategic and experiential structure

Opening with the bow creates distance and spends immediately available
shots. A close strike remains available under the same loadout. Moving
toward the gate gives bow stock time to recover. The defeat count
indicates when to stop looking for combat targets and turn to the lever.

## Replay and variation

The same route transition appears across the attributed Xbox runs.
The ranged trace establishes its own displayed stock and tally. The
denominator applies to the scoped first group, and neither trace
establishes exact hit selection, underlying AI or universal recharge
rates across weapon classes and versions.

## Normalised genome

| Type | Genes |
| --- | --- |
| Action | `ACT-008`, `ACT-161`, `ACT-341`, `ACT-1000` |
| System behaviour | `SYS-215`, `SYS-788` |
| Constraint | `CON-402` |
| Information | `INF-179` |
| Objective | None scoped independently |
| Time | `TIM-003` |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `817` (`GAME-0001`–`GAME-0817`).
- Exact genome matches: none.
- Tied near matches: `GAME-0399` — Ico (`6 / 16 = 0.375000`); `GAME-0695` — Terranigma (`6 / 16 = 0.375000`).
- Supported combination subsets: none.
- Scan date: 2026-12-02.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0399` — Ico | `ACT-008`, `ACT-161`, `ACT-341`, `INF-179`, `SYS-215` and `TIM-003`. Both use direct positioning, attacks and nearby fixtures under live threats. | The scoped Ico route pivots on keeping its companion with the hero and making linked movements and interactions. Squid Coast pairs a separate replenishing bow with a short hostile quota and a gate lever. | Near, `6 / 16 = 0.375000` |
| `GAME-0695` — Terranigma | `ACT-008`, `ACT-161`, `ACT-341`, `CON-402`, `INF-179` and `TIM-003`. Both use direct attacks and visible local clearance to advance a route with reachable fixtures. | Terranigma varies the equipped spear's attack by the hero's movement and tracks authored rooms and floor transitions. Squid Coast keeps close and distant attacks on separate ready inputs, and requires a lever after the group is clear. | Near, `6 / 16 = 0.375000` |

## Taxonomy impact

- Reuse eight definitions. Add `ACT-1000` for independent direct
  attack inputs in one retained melee-and-ranged loadout. Ammunition
  recovery fits the existing `SYS-788`; the separate gate action and
  prior enemy-clear condition fit `ACT-341` and `CON-402`.

## Adjacent systems and history

The published sequel describes a rechargeable ammunition system and
its own jump command. Shared tutorial geography and a familiar name
do not establish parity with the earlier Minecraft Dungeons. The
reviewed transition is a short prologue in a released campaign.

## Delta summary

## New facts

- [Observation | Corroborated | High] The hero can use the opening
  melee and bow commands from one gear state.
- [Observation | Corroborated | High] Ready shots recover with time,
  and finishing the local hostile goal leaves a separate gate action.

## New genes

- `ACT-1000`.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_558` records
  the separate melee and ranged command boundary.

## Negative results

- [Observation | Limited | High] No own console play, video-build
  attribution, exact refill coefficients or evidence of parity
  after later balance patches.
- [Observation | Corroborated | High] The first clear supplies a
  gate operation. It does not settle the full quest.

## Follow-up

- Continue [Selection 074](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_074.md)
  with Driver 2 on the original commercial PlayStation disc.
