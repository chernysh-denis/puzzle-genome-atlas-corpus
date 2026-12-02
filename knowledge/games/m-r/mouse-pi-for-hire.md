---
game_id: GAME-0796
slug: mouse-pi-for-hire
game_title: "MOUSE: P.I. For Hire"
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-164
    - ACT-183
    - ACT-341
  system:
    - SYS-222
  constraint:
    - CON-285
  information:
    - INF-073
  objective:
    - OBJ-026
  time:
    - TIM-003
---

# Game: MOUSE: P.I. For Hire

## Analysis scope

- Version / ruleset: commercial English Windows Steam base game,
  application 2416450, released April 16, 2026. The packet
  reconstructs launch-period solo behaviour from footage and
  published release sources. Difficulty and exact executable
  versions differ or are unverified across the witnesses.
- Structured analysis target: `PLAT-WINDOWS-PC`, the first
  single-opponent passage and lift in *Big Mouse, Little Hope*.
- Entry: Jack Pepper has the Micer and ordinary control below
  the first lift, past the first-aid tutorial and before opening
  the door onto the first opponent. The observed initial readout
  has eight loaded and twenty-eight in reserve.
- Primary decision loop: open the reachable door, read the current
  equipment and approach, then aim and use the Micer against the
  first opponent. Recover readiness by reloading the current
  weapon, collect the nearby ammunition into reserve, and use
  the lift's switch to reach the next room. The carried weapon
  wheel can switch between the Micer and the available Mitts.
- Exit: the lift ride ends and Jack can move onto the upper room's
  floor near the typewriter. The prologue objective remains active.
  This route does not verify that defeating the one opponent is a
  hard prerequisite for the lift to work.
- Included: direct approach, current item choice, aimed action,
  finite loaded and reserve ammunition, reload transfer, one typed
  field pickup, addressed door and control, and ordinary movement
  with the encounter progressing.
- Excluded: the falling and first-aid tutorial, unrelated money or
  drink pickups and breakable-prop drops, later arena waves, save
  menus, tailpicking, weapon upgrades, difficulty-specific damage,
  auto-reload timing, console control parity, DLC and later replay.
- Direct-play status: no local installation or verified input trace.
  The Steam product and PlaySide support identify the product and
  reload rule. Two independently authored full-game recordings
  were reviewed as silent frames. One identifies Steam PC. The
  other identifies Supersleuth and shows keyboard prompts.
  Both disclose review access, and neither capture binary is
  identified. A launch-day published route corroborates this scene.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `MPH-001` | Fumi Games and PlaySide released the commercial Windows Steam base game on April 16, 2026. The commercial catalogue distinguishes it from soundtrack, comic, DLC and deluxe products. | Confirmed | Direct | High | P1, P2 |
| `MPH-002` | The first closed passage door leads to a single active opponent near the stairs. Aimed attacks spend the Micer's loaded stock. Both observed samples reach five loaded out of the initial eight while reserve has not yet changed. | Observation | Corroborated | High | W1, W2, C1, C2 |
| `MPH-003` | Reload fills the loaded count from compatible reserve. Frames around the first defeated opponent show the loaded count return to eight and reserve fall from twenty-eight to twenty-five. PlaySide separately documents a player-requested reload input. | Observation | Corroborated | High | P3, W1, W2 |
| `MPH-004` | The route's Micer ammunition acquisition credits three to the reserve in the observed case while the loaded count remains eight. The wheel shows combined stock for the carried Micer slot while the live display separates ready from reserve and announces the pickup. | Observation | Corroborated | High | W1, W2, C2 |
| `MPH-005` | Jack can select a carried tool in the equipment wheel, reach the lower lift and address its lever. The ride brings him to ordinary control at the upper typewriter room. A kill-gated lift is not demonstrated by these routes. | Observation | Corroborated | High | W1, W2, C1 |
| `MPH-006` | The disappearance of an opponent and credit of ammunition are distinct observed results. Neither recording establishes a universal three-shot damage threshold or all conditions for automatically requesting a reload. | Observation | Limited | High | P3, P4, W1, W2 |

## Basic data

- Release / origin: Fumi Games and PlaySide, 2026. Commercial
  Steam application 2416450, Windows solo base game.
- Platform: Windows PC in English. A filmed button icon can
  reflect controller or keyboard selection, not another build.
- Mechanical families: real-time system pressure (`FAM-010`)
  and ordered dependency sequencing (`FAM-017`). Ready rounds,
  spare stock and progression through the addressed lift settle
  at distinct times.

### Sources and limits

- P1 — [Steam commercial release and Windows requirements](https://store.steampowered.com/app/2416450/MOUSE_PI_For_Hire/).
  Gives the platform, release date and purchasable base game.
- P2 — [Publisher launch FAQ](https://www.mousethegame.com/faq).
  Separates Steam and console editions and confirms PC controller support.
- P3 — [PlaySide reload support](https://playside.helpshift.com/hc/en/4-mouse-p-i-for-hire/faq/81-how-do-i-reload-my-weapon/).
  Establishes the reload action. Physical presses in the films
  are not visible.
- P4 — [Developer response about automatic reload situations](https://steamcommunity.com/app/2416450/discussions/0/832745563399242586/).
  The later post is outside the first-room measurement and
  does not specify the exact binaries shown in the clips.
- W1 — [Gamer's Little Playground Steam PC full-game recording](https://www.youtube.com/watch?v=raouxpMCOQA&t=115s).
  Reviewed frames show the first stairs at roughly 1:59–2:12, the
  loaded count fall and a visible reload, then the wheel showing 33
  total before the renewed reserve. The three-round Micer credit
  is visible during the approach to the lift's lever at roughly
  2:24–2:27. The gate opens onto the next room.
- W2 — [Esoterickk Supersleuth full-prologue recording](https://www.youtube.com/watch?v=JV5adv8DKlM).
  Locate the first equipment-wheel tutorial and the single
  opponent next to a metal stair. During the next uninterrupted
  passage the loaded count falls to five, recovers to eight,
  and the Micer three-round notice appears before the lift
  lever. Its capture platform is keyboard-attributed by the
  on-screen prompts, with no platform or byte identity assumed.
- C1 — [Into Indie Games launch-day route](https://intoindiegames.com/walkthroughs/mouse-p-i-for-hire-big-mouse-little-hope-walkthrough-prologue/).
  Confirms the first opponent, lift switch and typewriter in that order.
- C2 — [Novus Vektra launch-period route](https://novus-vektra.com/mouse-p-i-for-hire-surviving-big-mouse-little-hope/).
  Provides the independently described first battle, ammunition
  acquisition and ascent. Its wider recommendations are outside scope.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Walk through the metal service passage and
  step out of the moving lift after it reaches the next room. MPH-005.
- `ACT-161` — Aim the held Micer at the reachable first
  opponent and commit a shot. MPH-002.
- `ACT-164` — Choose the available Micer or Mitts slot through the
  wheel. The active hand changes without discarding an owned slot. MPH-004–MPH-005.
- `ACT-183` — Request a reload to trade reserve for current
  magazine readiness, with the visible operation in between. MPH-003.
- `ACT-341` — Address the reachable door and, later, the
  lift switch. The lift starts after the separate activation. MPH-002, MPH-005.

### System Behaviour Genes

- `SYS-222` — Approach the eligible Micer pickup to add
  compatible ammunition to carried reserve. In the observed
  case movement into reach precedes the three-round credit. MPH-004.

### Constraint Genes

- `CON-285` — The active weapon and its loaded state govern
  firing. Reload uses compatible carried spare rounds. Exact
  empty-fire response and reserve cap remain outside scope. MPH-002–MPH-004.

### Information Genes

- `INF-073` — Read the held item and its separate loaded and
  reserve counts during the encounter. The wheel exposes the
  total and the selectable alternatives. The pickup toast names
  its type and amount. MPH-003–MPH-004.

### Objective Genes

- `OBJ-026` — Use the lift to reach the designated next
  playable room. The pursuit objective remains available. MPH-005.

### Time Genes

- `TIM-003` — Movement and attacks continue while the first
  opponent advances and the choice to reload remains available. MPH-002–MPH-003.

## Reproducible transitions

| Before | Action | Result | Evidence |
| --- | --- | --- | --- |
| Eight rounds loaded, twenty-eight spare in the observed initial state. | Open the door and aim and fire during the opponent's approach. | The loaded reading falls. The reserve is independent. | MPH-002 |
| Five loaded and twenty-eight spare after the observed shots. | Request the Micer reload and let it settle. | The supported transfer gives eight loaded and twenty-five spare. Combined held stock is thirty-three. | MPH-003 |
| Eight loaded and twenty-five spare after that reload. | Move through reach of the nearby Micer ammunition pickup. | The three-round pickup credits reserve, giving twenty-eight spare with the same eight loaded. | MPH-004 |
| Below the upper room and facing the reachable lift lever. | Address the lever, ride up and move onto the upper room's floor. | The local spatial endpoint is reached, with the wider prologue still in progress. | MPH-005 |

## Strategic and experiential structure

- The ready rounds govern immediate fire. A reload moves existing
  stock into readiness and leaves combined stock unchanged.
- The pickup changes combined stock. A filled magazine stays
  filled while reserve rises, and the separate toast identifies
  the acquisition.
- The first opponent's defeat and subsequent lift use are observed
  in sequence, without asserting the opponent is a mandatory
  prerequisite for the lever.

## Replay and variation

- Both witnesses show the first acquisition and the lift. They
  differ in the movement, wheel interaction and tutorial timing.
- Observed costs are samples for the footage and are not a universal
  damage or supply guarantee across difficulties and revisions.

## Adjacent systems and history

- The contrasted upper room contains a typewriter and first practice
  safe. Their save and tailpicking interfaces belong to a later packet.
- The publisher documents separate current automatic-reload
  situations. A test of their timing is distinct from the
  observed transfer and supply settlement.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161`, `ACT-164`, `ACT-183`, `ACT-341` | approach, aim, active slot, reload, lever |
| System Behaviour | `SYS-222` | typed reachable ammunition and reserve credit |
| Constraint | `CON-285` | current gun, magazine, compatible spare stock |
| Information | `INF-073` | loaded, spare, item and nearby acquisition cue |
| Objective | `OBJ-026` | upper room floor reached through lift |
| Time | `TIM-003` | opponent and player progress while aiming |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `795` (`GAME-0001`–`GAME-0795`).
- Exact genome matches: none.
- Tied near matches: `GAME-0272` — Serious Sam 4 (`9 / 17 = 0.529412`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0272` — Serious Sam 4 | Direct movement and attack, selecting and reloading equipment, ammunition legality and collection, resource display and live traversal. | Serious Sam 4's scoped first level requires authored hostile groups and an unlocked exit. The MOUSE packet follows one observed encounter and a separately addressed lift, with no established hostile-clear prerequisite. | Near, `9 / 17 = 0.529412` |

## Taxonomy impact

- All ten definitions are reused. The displayed acquisition
  adds evidence to typed contact collection and carried-state
  visibility. No new definition or taxonomy change is required.

## Delta summary

## New facts

- [Observation | Corroborated | High] One field pickup raises reserve by
  three separately from the visible reload transfer.
- [Observation | Corroborated | High] The first service lift accepts a
  separate approach and world interaction to reach the upper room.

## New genes

- None.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- None.

## Negative results

- [Observation | Corroborated | High] A pickup credit does not
  directly add ready rounds in the observed replenishment.
- [Observation | Limited | High] These routes do not establish
  whether the first enemy may be bypassed or the lift's
  minimum enabling conditions if the enemy survives.

## Open questions

- Does the lever accept use without eliminating the first opponent?
- Does a genuinely empty magazine on the same release accept an
  extra attack input as a distinct reload trigger?

## Next recommended game

- `GAME-0797` Intelligent Qube on the original North American
  PlayStation release.

## Why this game

- [Observation | Corroborated | High] A small commercial encounter
  visibly separates loaded rounds, carried reserve and local traversal.
