---
game_id: GAME-0909
slug: sakura-wars
game_title: Sakura Wars
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-014
    - ACT-019
    - ACT-232
  system:
    - SYS-1307
    - SYS-2328
    - SYS-2329
  constraint:
    - CON-968
    - CON-969
  information:
    - INF-784
    - INF-785
  objective:
    - OBJ-443
  time:
    - TIM-001
    - TIM-003
---

# Game: Sakura Wars — Sortie order and the Ueno Park battle

Use the canonical [vocabulary and signature rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
A timed order changes trust before the Flower Division enters a
grid battle governed by individual command categories.

## Analysis scope

- Version / ruleset: original commercial Japanese Sega Saturn
  release of September 27, 1996, Sega catalogue number GS-9037.
  The unpatched Japanese Saturn rules define this record.
- Structured analysis target: `PLAT-SEGA-SATURN`, *Sakura Taisen*
  (サクラ大戦), Episode 1, the hangar sortie prompt and the
  following Ueno Park battle.
- Primary decision loop: commit the sortie response before its
  deadline, affecting individual trust carried into battle. Take
  each active Kōbu through up to two commands from distinct categories.
  Use the movement and attack highlights, decide when to defend or
  spend a full spirit gauge, clear the Wakiji and repel their commander.
- Entry and exit: start when Sakura asks for the sortie order
  before the episode's first deployment. Treat trust earned earlier
  in the episode as part of the initial state. End at Aoi Satan's
  retreat and the Flower Division's victory sequence.
- Included: two offered replies and expiry at the selected prompt,
  trust changes and episode battle transfer, the tutorial within the
  same map, individual turns, separate movement and attack reach,
  physical condition, defence and finite recovery, spirit and
  special attack, initial clearance and the commander's entrance.
- Excluded: earlier theatre routes and their individual trust gains,
  unmeasured trust totals or stat breakpoints, independent choices
  inside the tutorial and mid-battle conversation, later relationships,
  combination attacks, later missions, other ports, fan translations,
  and executable or pressing parity.
- Potential scoped modules: compare the same hangar save with the
  diversion and expiry outcomes, then track movement differences;
  compare defensive protection and its finite uses on the same map.
- Direct-play status: no independent Saturn session. The witness is
  an unedited Japanese play recording identified by its creator as the
  original Saturn version. Muted frame inspection was cross-checked
  against Sega's catalogue, the licensed Saturn guide and two Saturn
  transcripts. Disc checksum and hardware setup remain unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SW-001 | Sega identifies the original Japanese Saturn release as GS-9037, September 27, 1996. The witness shows Episode 1 and an unpatched Japanese interface. | Confirmed | Corroborated | High | P1; P2; W1 |
| SW-002 | Sakura requests a sortie order. The LIPS menu shows a clock, a deployment order and an alternative about preparing for blossom viewing. The observed response orders deployment to Ueno Park. Expiry is an authored outcome. | Observation | Corroborated | High | P2 printed pp. 28 and 39 option 28; W1 1:00:50–1:01:12; S1 |
| SW-003 | The printed chart assigns increased trust with Sakura, Sumire and Maria for the deployment answer. The blossom-viewing answer has no listed change. Expiry decreases Sumire's and Maria's trust. Episode trust influences the corresponding members' battle abilities. A single route does not disclose exact gains or isolate a movement or damage breakpoint. | Confirmed | Corroborated | High | P2 printed pp. 28 and 39 option 28; S3 |
| SW-004 | On the isometric grid, movement selects a legal destination and attacks select applicable targets. An acting machine can commit up to two actions in different categories in either valid order. Movement and attack fit one turn, but normal plus special or defend plus repair do not. The interface distinguishes movement and attack coverage. | Observation | Corroborated | High | W1 1:04:55–1:07:15 and 1:07:45–1:11:30; S1 and S2 |
| SW-005 | The battle tutorial demonstrates ordinary and special attacks, defence and recovery. A special attack needs a full personal spirit gauge and leaves it empty. Defence reduces incoming damage until the actor's next turn. Repair is limited and can target a teammate. | Observation | Corroborated | High | W1 1:05:10–1:07:15; S1 and S2 |
| SW-006 | Wakiji clearance triggers Aoi Satan's entrance in Kamui as the remaining commander opponent on the same map, with surviving allied machines still in the encounter. | Observation | Corroborated | High | W1 1:14:45–1:17:40; S1, S2 and S4 |
| SW-007 | The friendly commander must survive. A successful final exchange makes Aoi Satan withdraw and leads into the team's victory sequence. | Observation | Corroborated | High | W1 1:19:05–1:21:00; S1 and S3 |

## Basic data

- Release / origin: Sega and Red Company, published by Sega for
  Japanese Sega Saturn, September 27, 1996, GS-9037.
- Platform: Sega Saturn, original Japanese interface. An observer's
  translation is used only to describe the Japanese options.
- Mechanical family: `FAM-009` for active-unit reach, distinct
  command limits and defence choices before hostile responses.
- Primary sources:
  - **P1** [Sega's Saturn software catalogue](https://www.sega.jp/fb/segahard/ss/soft.html),
    the 1996 release entry for サクラ大戦.
  - **P2** [Saturn Official Guide, Relationship volume](https://segaretro.org/images/8/84/SakuraTaisenkoushikiguiderenaihenbook_JP.pdf#page=34),
    Famitsu and ASCII, official material from Sega and Red Company.
    Printed pp. 28 and 39 (PDF pages 34 and 45) explain the timer
    and trust, and record the three outcomes of sortie choice 28.
  - **W1** [Japanese original Saturn Episode 1 recording](https://www.youtube.com/watch?v=q1x0tvfQQE8&t=3650s),
    hangar prompt, tutorial, active turns, staged opponent and retreat.
- Secondary sources:
  - **S1** [Kayama's Saturn Episode 1 translation](https://gamefaqs.gamespot.com/saturn/574320-sakura-taisen/faqs/15048),
    the sortie, tutorial and movement/attack/defence categories.
    Its marked Dreamcast-specific return command is outside scope.
  - **S2** [Lando's Saturn Disc 1 guide](https://gamefaqs.gamespot.com/saturn/574320-sakura-taisen/faqs/5255),
    sortie order and battle script, useful for independently reading
    the original Japanese command help.
  - **S3** [Yappari's Episode 1 account](https://yappari.info/sakura-wars/),
    chapter trust and combat-stat direction, used as corroboration
    alongside the contemporaneous guide. Its footage is a translation
    patch and does not define the edition.
  - **S4** [Japanese Episode 1 route guide](https://www.mctv.ne.jp/~knither/kouryaku/sakura-wars1/sakura-wars1-story01.html),
    clearing Wakiji before the exchange with Kamui.
- Claim IDs: SW-001–SW-007.

## Mechanical decomposition

### Action Genes

- `ACT-232`: choose one offered LIPS response at the sortie prompt.
- `ACT-014`: select a reachable grid destination for the active Kōbu
  and commit movement to that cell.
- `ACT-019`: choose the current unit's command and address an eligible
  target, including attack and recovery.
- Claim IDs: SW-002 and SW-004–SW-005.

### System Behaviour Genes

- `SYS-2328`: resolve the response into person-specific trust and let
  episode trust affect the corresponding battle units.
- `SYS-1307`: a declared defence spends an action and reduces
  damage in the window before the unit's next turn.
- `SYS-2329`: clearing the initial Wakiji releases Aoi Satan
  as a combat opponent in the same map state.
- Claim IDs: SW-003 and SW-005–SW-006.

### Constraint Genes

- `CON-968`: take no more than two actions in distinct categories
  during a single unit turn. Movement need not occur first.
- `CON-969`: fill the acting unit's spirit gauge before choosing
  its special attack. The special leaves that gauge empty.
- Claim IDs: SW-004 and SW-005.

### Information Genes

- `INF-784`: read the options and clock without a numeric trust-delta
  preview. The source guide describes the results of each branch.
- `INF-785`: distinguish reachable cells from attack coverage,
  affected targets, and the current unit's health and spirit.
- Claim IDs: SW-002–SW-005.

### Objective Genes

- `OBJ-443`: clear the Wakiji, repel Kamui after its entry and
  keep Ogami in action through both stages.
- Claim IDs: SW-006 and SW-007.

### Time Genes

- `TIM-003`: the running LIPS clock fixes a default response if
  the player does not commit before expiry.
- `TIM-001`: each confirmed grid command resolves before the
  unit's next permissible command or the next actor.
- Claim IDs: SW-002 and SW-004–SW-005.

## Reproducible transitions

| Before | Input or event | Observed result | Claims |
| --- | --- | --- | --- |
| Sakura requests a deployment order in the hangar | Confirm the first option while the LIPS clock is visible | Ogami gives the sortie order for Ueno Park. The printed chart records three trust increases | SW-002–SW-003 |
| Same prompt before choice, alternate case from the printed chart | Select blossom-viewing preparations or let the clock expire | The chart lists no change for the diversion. Expiry lowers Sumire's and Maria's trust. These are documented alternatives to the filmed answer | SW-003 |
| First combat tutorial with Sakura able to move | Choose a reachable cell, confirm movement and attack from there | The movement and attack settle one after the other within one unit turn | SW-004 |
| A unit has taken damage and its ally is active | The tutorial demonstrates recovery and describes defence and the spirit requirement | Repair can be addressed to another unit. Defence has a bounded duration. The special consumes a full gauge | SW-005 |
| Initial Wakiji remain on the map | Resolve remaining attacks until the initial enemies are cleared | Aoi Satan takes the field in Kamui on the same map | SW-006 |
| Kamui is active and Ogami still commands the team | Resolve the final attacks against Kamui | Aoi Satan withdraws and the Flower Division victory sequence begins | SW-007 |

## Strategic and experiential structure

The last dialogue before launching can change the readiness of
specific teammates. It does not choose their grid moves for them.
At each active turn a player chooses between closing distance,
attacking, and using a defensive category command to survive or
prepare. Each committed choice limits what can still be done within
the turn. A special is useful only when its personal gauge and target
are ready, and spending it before the initial force is cleared can
leave less immediate power when the commander joins.

## Replay and variation

- Reach the hangar on the original Japanese Saturn edition. Record
  the first option, its clock and the resulting order to Ueno Park.
  Use identical earlier dialogue if comparing trust outcomes.
- In the tutorial, compare movement and attack highlights. In an
  active turn try ordering movement before attack and vice versa.
  Keep the choice of normal or special within the same attack category.
- Observe which enemies remain before the entry event, then continue
  through Kamui's withdrawal and the victory sequence.

## Adjacent systems and history

Each episode carries its own trust into combat while the longer
relationship history has a separate purpose. Later group attacks,
romance selection, and the Dreamcast option to return a unit after
confirmed movement do not define this original Episode 1 slice.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-014, ACT-019, ACT-232 | Move, target a command and answer LIPS |
| System Behaviour | SYS-1307, SYS-2328, SYS-2329 | Bounded defence, trust transfer and same-map commander entry |
| Constraint | CON-968, CON-969 | Two categories per unit turn and full spirit for a special |
| Information | INF-784, INF-785 | Visible reply time, distinct range highlights and gauges |
| Objective | OBJ-443 | Two-stage clearance with friendly commander survival |
| Time | TIM-001, TIM-003 | Discrete command settlement and live LIPS deadline |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `908` (`GAME-0001`–`GAME-0908`).
- Exact genome matches: none.
- Tied near matches: `GAME-0027` — Bad North: Jotunn Edition (`3 / 22 = 0.136364`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Bad North: Jotunn Edition (GAME-0027)](../a-f/bad-north.md) | ACT-014, ACT-019, TIM-003 | Both relocate individual forces and choose addressed abilities. Bad North's island defence makes timing matter during live landings. Sakura Wars runs the clock on the sortie response, then uses discrete unit turns with command categories and a commander entry after initial clearance. | Near, `0.136364`. |

## Taxonomy impact

Reuse six genes and admit seven for the transfer from timed dialogue
to personal battle parameters, category and spirit eligibility,
information in the two interfaces and the staged encounter.

## Negative results

- `CON-752` requires a distinct one-movement and one-action
  allocation. In Sakura Wars attack and defence can be chosen
  as the two distinct categories instead of movement.
- `INF-577` includes terrain and weapon relationship disclosure in its
  definition. The verified highlights here are command-specific and
  the unit display shows health and spirit.
- `TIM-004` models alternating independent decision-makers. The
  scope instead uses ordered single-unit commitments and AI responses.
- Victory is not credited on the final Wakiji alone. Kamui's entry
  starts another phase in the same encounter.
- No trust difference was attributed to a specific numerical
  damage or movement change from a single witnessed path.

## Delta summary

One timed reply changes which teammates trust Ogami. Those values
matter on the same episode's tactical map, where movement, attacks
and defence compete for two distinct command categories per unit turn.

## New facts

- [Confirmed | Corroborated | High] The official guide identifies
  three positive trust reactions to the direct launch order. The
  branch that waits out the clock carries different changes (SW-003).
- [Observation | Corroborated | High] The encounter continues on
  the same field after Wakiji clearance and ends after Kamui's retreat
  (SW-006–SW-007).

## New genes

- [Observation | Corroborated | High] SYS-2328, SYS-2329, CON-968,
  CON-969, INF-784, INF-785 and OBJ-443.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 647](../../../research/taxonomy-changes/TAXONOMY_CHANGE_647.md).

## New questions

- Does the documented sortie answer alone cross a visible combat
  stat threshold under an otherwise identical episode route?
- How do defence, repair and building spirit compete on one
  matched turn while preparing for Kamui?

## Next recommended game

- [Hypothesis | Limited | Medium] New Pokémon Snap, Nintendo Switch.
- Optimisation criterion: follow the approved platform and genre
  rotation using one photo route and its evaluation.
- Expected information gain: contrast tactical commitments with
  observation, timing and scored photo selection on a moving route.
- Backlog impact: continue Selection 085 in its approved order.

## Why this game

- [Hypothesis | Limited | Medium] A bounded shift from real-time
  dialogue to discrete action makes it possible to compare how
  a social choice and a combat choice alter different parts of state.
