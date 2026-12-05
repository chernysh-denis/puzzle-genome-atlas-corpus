---
game_id: GAME-0879
slug: felvidek
game_title: "Felvidek"
analysis_status: reviewed
reviewed: 2026-12-05
combination_ids: []
gene_ids:
  action:
    - ACT-019
  system:
    - SYS-2281
  constraint:
    - CON-756
  information: []
  objective:
    - OBJ-329
  time:
    - TIM-033
---

# Game: Felvidek — the armorer's challenge and first offer to trade

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Commit Pavol's and Matej's commands before either resolves. Winning makes
the same character available as a vendor.

## Analysis scope

- Version / ruleset: English commercial Windows edition distributed
  through Steam, App 2299900, released March 29, 2024, target
  `PLAT-WINDOWS-PC`. Steam credits Jozef Pavelka and Vlado Ganaj, with
  Tutto Passa as publisher. The recorded interface is English.
- Packet: the early scripted encounter with the castle armorer with
  Pavol and Matej already together. Start at the challenge dialogue,
  follow the recorded round with Halfswording and a basic attack,
  then continue to victory and the vendor menu.
- Primary decision loop: read each actor's available commands. Choose
  an action and an eligible target as required. Keep the first choice
  pending while making the second. Read results after the battle
  processes the complete round and repeat if the opponent remains.
- Success: defeat the armorer in the bout, receive the result, and
  reach his Buy/Sell menu in the courtyard.
- Included: the two command opportunities, visible Life and Tools,
  the focused opponent, the reserve spent by one technique, the
  enemy's response, defeat, reward and the first trade offer.
- Excluded: other foes and party sizes, exact initiative or damage
  formula, duration and magnitude of status effects, all failure and
  alternate dialogue routes, buying or equipping anything, rest and
  resource recovery, other releases and the pre-release demo.
- Direct-play status: no personal Windows session. The official
  product and update listings, launch-period footage and independent
  play reports were reviewed. Frames were inspected in the background
  without sound. The capture does not establish an exact Steam build,
  a particular input device, or parity with the later Ukrainian build.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| FEL-001 | The Windows Steam commercial product was released on March 29, 2024, separately from its prior demo. The English evidence predates the game's Ukrainian localisation announcement of May 2025. | Confirmed | Direct | High | P1 release and platform, P2 launch and language news, W1. |
| FEL-002 | Pavol and Matej each have a command opportunity before the round executes. The selected action can require a separate target. Both allied actions and the Armorer's reply resolve automatically during the ensuing combat sequence. | Observation | Corroborated | High | W1 at 06:32–06:47 and 06:48–06:56; W2 around 05:50 and 06:30; R1 discussion of command choice and automatic action. |
| FEL-003 | During the second recorded round Pavol selects Halfswording from Feints and addresses the Armorer, with Matej's ordinary attack still pending when the technique plays. Pavol's Tools move from 10 to 7 as it executes; Matej still shows 12. | Observation | Direct | High | W1 at 06:47–06:55, especially 06:48 and 06:50; G1 independently documents the skill and category in another encounter. |
| FEL-004 | The last blow removes the Armorer from the fight and triggers a victory message, 15 crowns, Plum wine and Sour cream. The bout does not require collecting a separate object to clear. | Observation | Direct | High | W1 at 07:18–07:25. |
| FEL-005 | Following the bout, the same Armorer talks to Pavol in the courtyard, offers equipment, and opens the Buy/Sell interface. The recorded endpoint is entry to that menu without purchasing. | Observation | Corroborated | High | W1 at 07:26–07:32; W2 around 07:10; R2 firsthand account of the same trading threshold. |

## Basic data

- P1: [Official Steam product listing](https://store.steampowered.com/app/2299900/Felvidek/).
  Product identity, release date, Windows requirements and turn-based
  party combat.
- P2: [Developer announcements](https://steamcommunity.com/app/2299900/announcements/).
  Compare the March 2 demo notice, March 29 release notice and
  May 31, 2025 Ukrainian and German translation notice.
- W1: [Zhain Gaming's Windows Steam walkthrough](https://www.youtube.com/watch?v=axydcBSj41A&t=384s),
  dated April 1, 2024. Transcript was not needed. Around 06:28 the
  Armorer invites Pavol outside. Between 06:32 and 06:48 the menus
  alternate between allies. At about 06:50 Halfswording plays with
  Matej's attack still pending and the changed Tools reading visible.
  At about 07:21 the result appears and around 07:31 the shop opens.
- W2: [Zoddronite's independent English PC walkthrough](https://www.youtube.com/watch?v=WFNZF9UkbkI&t=330s),
  dated March 31, 2024. It shows the same challenge around
  05:30, Matej using Blessing around 05:50, victory around 06:50
  and the Buy/Sell interface around 07:10. The evidence does not
  distinguish the exact Steam build.
- R1: [Against the Grain: Felvidek, RPG Maker, and Cinematic Game Development Practices](https://www.dougstark.tech/files/writing/on-simema-game-engine-cultures.pdf#page=140).
  Firsthand analysis describes unhurried party move choices followed
  by automatic execution. The illustrated later fight does not
  establish the exact ordering formula or the armorer's rewards.
- R2: [Firsthand Felvidek review](https://herosweb.com/felvidek-review-a-medieval-murky-comedy-rpg-thats-all-about-sweet-words-and-sullied-deeds).
  Corroborates the castle armorer becoming a source of equipment after
  the confrontation. The exact result amounts come from W1.
- G1: [Felvidek-PL Steam Community guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3271615214).
  Its author uses Halfswording from Feints and an ordinary Matej attack
  on the same opponent in a separate battle. Its advice concerning
  armoured enemies does not establish a numerical effect in the bout.
- Family: `FAM-015`. Schedule choices for two allied actors in
  distinct command slots and use their different options together.

## Mechanical decomposition

### Action Genes

- `ACT-019` — Choose an available command for the current ally,
  then select its eligible target where required. Pavol's Halfswording
  and Matej's basic attack both address the Armorer. FEL-002–FEL-003.

### System Behaviour Genes

- `SYS-2281` — Resolve the battle against a character, continue
  the scene with the same character, and enable trade with that
  character. Opening Buy/Sell establishes actual service access
  after the victory result. FEL-004–FEL-005.
- Resolution order: order entry for both allies, automatic actions
  and reply, renewed planning or victory, reward notice, dialogue
  outside combat, then Buy/Sell.

### Constraint Genes

- `CON-756` — Each of the two eligible allies contributes one
  command to a round. A technique occupies Pavol's ordinary action
  opportunity. Matej still receives his own. FEL-002–FEL-003.

### Information Genes

- No separate definition added. The game identifies the selected
  ally, visible Life and Tools, and the addressed opponent. The
  footage shows the current resolving command. It does not establish
  a complete preview of the enemy's future choice or exact statistics.

### Objective Genes

- `OBJ-329` — Defeat the single required opponent to reach the
  victory state directly. The crowns and items appear in results,
  with no separate battlefield pickup necessary. FEL-004.

### Time Genes

- `TIM-033` — Combat waits for the two allied choices. Their
  automatic effects and the enemy's replies resolve within the round,
  then the next planning opportunity opens unless the bout is settled.
  FEL-002–FEL-004.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| The castle Armorer is talking to Pavol | Follow the challenge outside | A single adversary stands in the courtyard. The battle interface identifies Pavol and Matej. | FEL-002 |
| Pavol's second command menu is open and he has 10 Tools | Select Halfswording from Feints and confirm the Armorer, then assign Matej a basic attack against him | Complete selection starts execution. Pavol has 7 Tools during his technique, and the marker for Matej's attack remains visible. | FEL-002–FEL-003 |
| The round resolves and the Armorer can still fight | Read the resolution, then select the next pair of commands | An ordinary hit later removes the target. The victory records 15 crowns and the two named items. | FEL-003–FEL-004 |
| Victory and item notices are complete | Advance the conversation with the Armorer | The same character offers to sell equipment and Buy/Sell opens. Stop before a transaction. | FEL-005 |

## Strategic and experiential structure

Both choices can deal with the same opponent even though the actors
have distinct commands and resources. A basic attack preserves
the option to fund a later technique. The new service belongs to
the same character and is a separate outcome from the loot on
the victory screen.

## Replay and variation

The trace contains one successful route with two active party
members. W2 instead uses Matej’s Blessing during the same bout
and still reaches the defeated armorer’s trade interface.
Another guide uses the Halfswording/Attack pair in a different
battle with three target options. Which results change with
different equipment, earlier choices or a failed bout was not tested.

## Adjacent systems and history

Other castle conversations and shop pricing fall outside the packet.
The May 2025 announcement establishes later official Ukrainian
availability. The Atlas wording is a reviewed account of the English
launch-era evidence and does not assert exact later menu labels.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-019` | Role, command and eligible target |
| System Behaviour | `SYS-2281` | Armorer as both opponent and then vendor |
| Constraint | `CON-756` | Pavol and Matej, one scheduled command each |
| Information | None separately | Visible Life, Tools, actor and target labels |
| Objective | `OBJ-329` | Single-opponent defeat and immediate victory |
| Time | `TIM-033` | Complete entry, automatic shared resolution, next planning |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `878` (`GAME-0001`–`GAME-0878`).
- Exact genome matches: none.
- Tied near matches: `GAME-0688` — Lunar: Silver Star Story Complete (`3 / 10 = 0.300000`).
- Supported combination subsets: none.
- Scan date: 2026-12-05.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0688` — Lunar: Silver Star Story Complete | `ACT-019`, `CON-756`, `TIM-033` | Both ask for targeted choices in individual party slots before automatic resolution. Lunar's cave fight can shift a close attacker's position and ends after four Slimes, returning control to cave exploration. Felvidek's single opponent returns as the trade contact after victory. | Near, `0.300000` |

## Taxonomy impact

[Taxonomy Change 618](../../../research/taxonomy-changes/TAXONOMY_CHANGE_618.md)
adds the transition that enables trade with the party's defeated
opponent. A direct bout clear and the separate service transition
retain different predicates.

## Delta summary

The party's battle ends normally. The same opponent then acts as
the vendor, beyond the ordinary victory result.

## New facts

- FEL-002–FEL-003 separate targeting and pending commands from automatic execution.
- FEL-003 directly associates the selected technique with an individual Tools decrease.
- FEL-004–FEL-005 follow the reward settlement into the defeated opponent's shop.

## New genes

- `SYS-2281`.

## New combinations

- None. No verified proper subset matches the packet.

## Taxonomy changes

- One addition and four reuses. See
  [Taxonomy Change 618](../../../research/taxonomy-changes/TAXONOMY_CHANGE_618.md).

## Negative results

- Out-of-order numerical action timing is not reverse-engineered.
- Enemy health and future command are not assigned numerical predictions.
- A second independent reserve-spending rule is not isolated from
  the one observed cost. Neither recovery nor insufficient-Tools
  behaviour was tested.
- The vendor offer does not itself complete any purchase.

## Follow-up

In a separate direct-play study, compare an insufficient-Tools menu
state, a failed bout and merchant access without the clear.
