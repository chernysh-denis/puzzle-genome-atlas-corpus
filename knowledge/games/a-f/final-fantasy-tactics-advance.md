---
game_id: GAME-0937
slug: final-fantasy-tactics-advance
game_title: Final Fantasy Tactics Advance
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-014
    - ACT-019
    - ACT-653
  system:
    - SYS-1284
    - SYS-2365
  constraint:
    - CON-001
    - CON-752
  information:
    - INF-119
    - INF-803
  objective: []
  time:
    - TIM-001
---

# Game: Final Fantasy Tactics Advance — One turn under the Swords law

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
A forbidden hit is an available action with a possible penalty. Check the
law before choosing which use of the current turn is worth taking.

## Analysis scope

- Version / ruleset: original English North American Game Boy Advance
  cartridge, AGB-AFXE-USA, released 8 September 2003. Select
  mission 001, Herb Picking, on Giza Plains, with the
  active Forbidden entry set to Swords and with a judge present.
- Structured analysis target: `PLAT-GAME-BOY-ADVANCE`. Select the
  named law by checking the map and battle law list, since the
  first mission does not impose a fixed Swords ban on every entry.
- Entry: the first turn in this engagement on which Marche is a
  Soldier with his Shortsword equipped and First Aid available,
  has lost some HP, has no earlier infraction in this engagement,
  and has a Goblin within ordinary sword range or reachable
  with one legal Move.
- Primary decision loop: read the applicable law and Marche's HP.
  Compare an ordinary Fight that can land a forbidden sword hit
  with using First Aid on Marche for recovery. Choose a reachable
  panel if movement helps. Commit the action and facing. A
  sword hit can succeed as a combat action and still be sanctioned.
- Exit: resolution of this one Marche turn, with the affected HP
  and immediate judge outcome established before the next unit acts.
- Included: the two named options, panel addresses and movement,
  action and end-turn facing, depicted HP and current law,
  the successful-hit condition of the ban and the immediate
  difference between a warning and removal. The lawful branch
  never needs an item or a Law Card.
- Excluded: exact speed accumulation, damage and healing formulas,
  the punishment table and prison procedure, manipulating Law
  Cards, bonuses for recommended acts, completing the mission,
  later battles without a judge, link play and other releases.
- Direct-play status: no independent cartridge session. The
  original manual supplies turn and sanction rules. A published
  early battle walkthrough and weapon and ability references
  establish the reproducible state. The exact rolls and exact
  outcome of a concrete recorded turn were not observed.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- |
| FTA-001 | The North American GBA game was released on 8 September 2003. Herb Picking is the first numbered battle at Giza Plains with Goblins. The ordinary early law schedule permits entry with Swords forbidden. | Confirmed | Corroborated | High | P1; S1–S3 |
| FTA-002 | The acting unit receives one Move and one action opportunity. The selected destination and ability must be eligible. The unit can end facing a chosen direction. Battle status exposes HP and the current action options. | Confirmed | Direct | High | P2 pp. 31–32, 37–41 |
| FTA-003 | The law list announces current forbidden and recommended categories. Its world-map preview can change by day and destination. Under Swords, an ordinary Shortsword hit is forbidden if it lands, while checking or previewing Fight is not a completed hit. | Observation | Corroborated | High | P2 pp. 42–44; S3–S4 |
| FTA-004 | The equipped Shortsword provides the Soldier's First Aid action. It targets the actor, can restore depleted HP, and is neither a sword hit nor an item use. It does not violate the sole Swords ban. | Confirmed | Corroborated | High | P2 pp. 34–35, 38–39; S2, S5 |
| FTA-005 | The judge follows a completed infraction with a card rather than preventing its execution. A first non-KO breach ordinarily warns. A serious breach can cause immediate removal via red card. Repeated warnings can remove a unit. | Observation | Corroborated | High | P2 pp. 42, 44–45; S3–S4 |

## Basic data

- Release / origin: Square, Nintendo of America, 2003.
- Platform: Game Boy Advance, original North American English cartridge.
- Mechanical family: `FAM-009`, tactical forecast and counterplay.
  The displayed ban changes which move is prudent before any
  feedback arrives from the judge.
- Primary sources:
  - **P1** [Square Enix November 2003 release record](https://www.jp.square-enix.com/company/ja/news/2003/download/0302-200311180000-01.pdf),
    confirms platform, date and Nintendo of America publication.
  - **P2** [North American instruction booklet](https://www.videogamemanual.com/gba/Final%20Fantasy%20Tactics%20Advance%20%28USA%29.pdf),
    pp. 31–45, equipment abilities, Move and Action, turn-end
    facing, law display and immediate effects of yellow and red cards.
  - **P3** [Nintendo game information](https://www.nintendo.com/en-gb/Games/Game-Boy-Advance/Final-Fantasy-Tactics-Advance-266705.html),
    official title reference only. Its date is for the European edition.
- Secondary sources:
  - **S1** [GameFAQs release information](https://gamefaqs.gamespot.com/gba/560436-final-fantasy-tactics-advance/data),
    identifies the AGB-AFXE-USA original cartridge.
  - **S2** [Yami Shuryou's Herb Picking walkthrough](https://www.neoseeker.com/final-fantasy-tactics-advance/faqs/90026-i.html),
    `HBPC`, Giza Plains formation, First Aid and the possible
    Swords restriction. Its prohibited-list recommendation is
    advice about the active law, rather than a fixed mission rule.
  - **S3** [Law schedule and enforcement reference](https://finalfantasy.fandom.com/wiki/Law_system_(Tactics_Advance)),
    first early law table, hit predicate and first non-KO warning.
  - **S4** [Tio's Law FAQ](https://gamefaqs.gamespot.com/gba/560436-final-fantasy-tactics-advance/faqs/25792),
    conventions for opening the law display and Swords applying
    to a successful ordinary-sword attack.
  - **S5** [Soldier ability reference](https://strategywiki.org/wiki/Final_Fantasy_Tactics_Advance/Soldier),
    links First Aid to Shortsword equipment and self targeting.
- Claim IDs: FTA-001–FTA-005.

## Mechanical decomposition

### Action Genes

- `ACT-014`: move the active Soldier to a highlighted reachable
  panel if needed.
- `ACT-019`: choose a unit action and target, contrasting Fight
  against the nearby Goblin with First Aid on Marche.
- `ACT-653`: commit the Soldier's facing when ending the turn.
- Claim IDs: FTA-002–FTA-004.

### System Behaviour Genes

- `SYS-1284`: resolve the selected physical attack or basic ability
  from its own parameters. Fight can hit or miss. First Aid
  applies recovery rather than a weapon hit.
- `SYS-2365`: after the command resolves, its actual result is
  checked against the current prohibition. A qualifying hit
  triggers the judge's sanction, with severity and any repeated
  infraction able to remove participation.
- Claim IDs: FTA-003–FTA-005.

### Constraint Genes

- `CON-001`: individual battlefield panels are stable addresses for
  movement and picking a target.
- `CON-752`: movement and action are separately limited to one
  opportunity each. The selected alternative does not grant
  a second action.
- Claim IDs: FTA-002–FTA-004.

### Information Genes

- `INF-119`: inspect Marche's remaining HP and currently available
  ability to assess whether recovery is immediately useful.
- `INF-803`: the law list exposes the applicable forbidden and
  recommended category before the player commits.
- Claim IDs: FTA-002–FTA-004.

### Objective Genes

- No new goal admitted. The lawful and penalised branches are
  compared through the end of one Marche turn. Clearing the
  whole mission is outside the observation.
- Claim IDs: FTA-001, FTA-005.

### Time Genes

- `TIM-001`: the committed action and its consequences resolve
  before another unit receives control, without a live deadline.
- Claim IDs: FTA-002, FTA-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| At Giza Plains with Herb Picking accepted | Inspect the law list on the map and check again during the battle | Confirm Swords is in the Forbidden column for this entry | FTA-001, FTA-003 |
| Marche's active turn, Goblin in reachable range | Inspect or preview Fight with Shortsword | The command can be selected. Preview alone has not caused a sword hit or sanction | FTA-002, FTA-003 |
| Marche has lost HP and First Aid is available | Select the ability on himself | Recover some HP without a sword hit or a card under this law | FTA-003, FTA-004 |
| Marche commits Fight with Shortsword, but misses | Resolve the ordinary attack | This outcome does not meet the documented successful-hit predicate for Swords | FTA-003 |
| First breach, successful sword hit without knocking out the target | Resolve the ordinary attack and judge response | The hit resolves and the judge ordinarily issues a yellow warning. A more serious breach can instead remove the offender | FTA-003, FTA-005 |
| The chosen branch has resolved and Marche is still present | End the turn and choose facing | Record orientation without a second action. The turn passes to the next unit | FTA-002 |

## Strategic and experiential structure

The visible law changes the cost of a tactical choice. Increasing the
chance of a close sword hit helps deal damage, but makes a breach
more likely under the selected law. First Aid spends the same action
opportunity on recovery and preserves the unit's participation.
The recommended category is separate from the list of permitted actions.

## Replay and variation

Contract Herb Picking at the pub after the opening. Use the map's
law preview for Giza Plains. Travel or change the entry date until it
shows Swords forbidden there, then confirm the law on entering the
battle. Keep Marche in the Soldier job and verify that the equipped
Shortsword exposes First Aid. Reach a turn with missing HP and a
targetable Goblin. Check Fight, choose First Aid instead, then set
facing and stop. On a fresh repeat with the same visible law, compare
a confirmed non-KO sword hit. Keep a miss separate rather than treating
every attempt as a breach. Exact positions and numbers can vary.

## Adjacent systems and history

Later play can alter the active list with specialised cards and use
Judge Points. Those resources do not define this opening unit. The
1997 PlayStation game shares turn vocabulary but lacks this judge
system. The European cartridge and Wii U release are outside the target.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-014, ACT-019, ACT-653 | Move, select an action and target, then face at turn-end |
| System Behaviour | SYS-1284, SYS-2365 | Resolve the basic command and adjudicate the completed infraction |
| Constraint | CON-001, CON-752 | Fixed panel addresses and separate one-use turn opportunities |
| Information | INF-119, INF-803 | Check health and preview the active restriction |
| Objective | — | End of a single legal or penalised turn bounds the study |
| Time | TIM-001 | Commit and resolve a discrete tactical choice |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `936` (`GAME-0001`–`GAME-0936`).
- Exact genome matches: none.
- Tied near matches: `GAME-0486` — Final Fantasy Tactics (`8 / 28 = 0.285714`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Final Fantasy Tactics (GAME-0486)](final-fantasy-tactics.md) | ACT-014, ACT-019, ACT-653, CON-001, CON-752, INF-119, SYS-1284, TIM-001 | Both provide discrete panel movement, separately bounded actions, basic combat resolution and turn-end facing. The GBA example adds a visible prohibition and judge-mediated sanction to one choice. In Gariland, the studied route instead covers formation, specific turn scheduling and mission clearance without a judge. | Near, `0.285714`. |

## Taxonomy impact

- Add `SYS-2365` for sanctioning a resolved result and `INF-803`
  for current law disclosure. See
  [Taxonomy Change 674](../../../research/taxonomy-changes/TAXONOMY_CHANGE_674.md).
- Reuse eight earlier genes. Existing game signatures are unchanged.

## Negative results

- No new hard constraint represents the Swords rule. Fight can
  still resolve, which is necessary for the distinction between
  a hit, a miss, a warning and removal.
- `SYS-475` concerns witnesses who can complete or fail a report.
  The judge in this unit applies the prescribed rule to the result.
- `SYS-1283` specifies a particular PlayStation CT implementation.
  No equivalent arithmetic was observed in this unit.
- No verified combination is a proper subset of the signature.

## Delta summary

A visible prohibition changes the expected cost of a move without
removing the command. Taking First Aid under Swords preserves the
unit's current position in the battle while restoring health.

## New facts

- [Observation | Corroborated | High] The sword branch can resolve and
  still earn a sanction. The First Aid branch can resolve without
  meeting the sword-hit condition (FTA-002–FTA-005).

## New genes

- [Observation | Corroborated | High] The rule list and adjudication
  of the resulting event are two distinct boundaries.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_674` separates
  disclosed restrictions from hard command validity and from civic
  law changes or later witness reports.

## New questions

- How do later laws classify successful secondary effects of
  compound attacks?
- Under which later rule sets can multiple active bans trigger
  from the same settled action?

## Next recommended game

- [Hypothesis | Limited | Medium] Consume Me on the full macOS release.
- Optimisation criterion: continue the approved platform and era rotation.
- Expected information gain: trace a bounded daily plan and one
  minigame result using its own game-state accounting.
- Backlog impact: continue Selection 088 at its fifth game.

## Why this game

- [Hypothesis | Limited | Medium] A single Soldier turn makes
  both the warning and the lawful alternative legible while
  leaving the roster and later law editing out of scope.
