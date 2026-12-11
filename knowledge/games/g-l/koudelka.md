---
game_id: GAME-0959
slug: koudelka
game_title: "Koudelka"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-019
    - ACT-096
    - ACT-199
  system:
    - SYS-223
    - SYS-854
  constraint:
    - CON-752
    - CON-767
    - CON-979
  information:
    - INF-043
  objective:
    - OBJ-029
  time:
    - TIM-001
---

# Game: Koudelka — Close on the Giant Plant before committing a hammer attack

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Move Edward beside the Giant Plant, then commit an attack with his
equipped Hammer. Continued use can break the weapon. Equipping a spare
in battle spends the action that could have been used to attack.

## Analysis scope

- Version / ruleset: North American commercial PlayStation release,
  June 29, 2000, Disc 1 SLUS-01051. Platform target `PLAT-PLAYSTATION`.
- Entry: on Disc 1, after the kitchen scene, take the Hammer in the
  workshop and enter the Herb Garden with Edward and Koudelka. Trigger
  the Giant Plant encounter. Use the Fire Hammer variant if reproducing
  the observed elemental hit. That variant is evidenced in the
  illustrated run. It is not guaranteed by the workshop pickup.
  Start at the beginning of an Edward turn with a Hammer equipped,
  outside melee reach and able to reach a legal adjacent cell.
- Primary decision loop: open Move and choose a highlighted cell
  beside the Plant. Use the separate action to select Attack and its
  eligible target. Fire affinity affects damage in the documented Fire
  Hammer case. A weapon contributes wear when used and can break.
  If Edward instead needs to replace his Hammer, use Weapon as the
  turn's action and keep the move opportunity if still available.
- Exit: finish Edward's move and attack, or the documented replacement
  branch for this turn. Record damage and whether the weapon is retained.
  The Plant's defeat closes the encounter. Stop the trace at Edward's
  turn boundary and do not treat a nonterminal hit as victory.
- Included: command-driven tile movement, visible reachable cells,
  melee target eligibility, a separate attack or equipment action,
  typed damage, item wear and encounter defeat.
- Excluded: prior exploration decisions, Koudelka's spell choices,
  other enemy attacks and statuses, random drops, rewards, later
  recruitment, exact damage or durability arithmetic and weapon-type
  proficiency progression.
- Direct-play status: no independent PlayStation session. The North
  American booklet establishes the command and durability rules. A
  published illustrated run documents the Fire Hammer setup, approach
  and damage. It does not identify the disc serial or demonstrate a break
  on that particular attack.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| KOU-001 | Infogrames published the full North American PlayStation release on June 29, 2000, with SLUS-01051 as Disc 1. | Confirmed | Corroborated | High | P1, S1, S2, S3 |
| KOU-002 | A turn grants one movement and one action. Blue squares mark reachable destinations, and melee must reach an adjacent target. A move can precede the attack or follow a legal action. | Confirmed | Direct | High | P1 pp. 11–12, S4 |
| KOU-003 | Weapon equips a carried substitute in place of the same turn's attack. The movement opportunity is separate. | Confirmed | Direct | High | P1 pp. 11–12 |
| KOU-004 | The workshop contains a Hammer. Edward can move into reach of the Herb Garden Plant and hit it. In the illustrated Fire Hammer run, the hit damages the Plant with the documented fire advantage. | Observation | Corroborated | High | S4, S5, S6 |
| KOU-005 | Use can wear out an individual melee weapon. It can break during combat and cease to occupy the equipped slot. The documented Fire Hammer swing does not show a break. | Confirmed | Corroborated | High | P1 p. 14, S4, S7 |
| KOU-006 | One discrete attack resolves against the targeted Plant. Defeating that mandatory foe settles this battle. | Confirmed | Corroborated | High | P1 pp. 11–12, S4, S5 |

## Basic data

- Release / origin: Sacnoth. North American publisher Infogrames.
- Platform: original PlayStation, North American retail Disc 1.
- Mechanical family: `FAM-009`, tactical forecast and counterplay.
  Movement range, attack range and the viable weapon together
  determine if an action can reach the foe.
- Primary source:
  - **P1** [North American instruction booklet](https://www.videogamemanual.com/ps1/Koudelka%20%28USA%29.pdf),
    printed pages 11–12 describe target selection, grey unavailable
    commands, Move, Weapon and Wait. Pages 13–14 distinguish proficiency
    and item durability. The rights and distribution statement identifies
    Infogrames North America.
- Secondary sources:
  - **S1** [MobyGames regional release record](https://www.mobygames.com/game/5387/koudelka/releases/),
    June 29 North American release.
  - **S2** [PSX DataCenter North American disc listing](https://psxdatacenter.com/games/U/K/SLUS-01051.html),
    identifies Disc 1 and separates it from the remaining discs.
  - **S3** [GameSpot's publishing report](https://www.gamespot.com/articles/koudelka-gets-a-new-publisher/1100-2542134/),
    contemporaneous confirmation from Infogrames North America.
  - **S4** [Threetimes's Disc 1 walkthrough](https://gamefaqs.gamespot.com/ps/197752-koudelka/faqs/54942),
    opening combat order, workshop Hammer and Herb Garden encounter.
  - **S5** [Almar's Disc 1 walkthrough](https://almarsguides.com/retro/Walkthroughs/ps1/games/Koudelka/FullPlaythrough/Disc1/),
    the workshop pickup and Edward's melee route into the fight.
  - **S6** [Illustrated Giant Plant run](https://forums.somethingawful.com/showthread.php?noseen=0&pagenumber=5&perpage=40&threadid=3852351):
    [Edward's Fire Hammer loadout](https://lpix.org/3076633/audrey%20%2832%29.jpg),
    [his approach](https://lpix.org/3076640/audrey%20%2839%29.jpg) and
    [the attack result](https://lpix.org/3076641/audrey%20%2840%29.jpg).
    This corroborates the target and hit without imposing a general
    damage value or guaranteed Hammer variant.
  - **S7** [PlayStation review at GameFAQs](https://gamefaqs.gamespot.com/ps/197752-koudelka/reviews/140817),
    describes weapon loss after breakage and variation across attempts.
    The original manual provides the underlying durability distinction.
- Claim IDs: KOU-001–KOU-006.

## Mechanical decomposition

### Action Genes

- `ACT-096`: choose an eligible destination beside the Plant through Move.
- `ACT-019`: choose Edward's equipped attack and specify the Plant.
- `ACT-199`: on the replacement branch, choose a compatible carried
  weapon and assign it to Edward from the battle menu.
- Claim IDs: KOU-002–KOU-004.

### System Behaviour Genes

- `SYS-223`: eligible weapon use can exhaust the individual weapon.
  A break removes the carried instance from use.
- `SYS-854`: the Fire Hammer case applies the attack's element
  against the Plant's affinity before the damage result. The
  recorded result corroborates the hit, without an isolated estimate
  of the elemental multiplier.
- Claim IDs: KOU-004–KOU-006.

### Constraint Genes

- `CON-752`: one movement and one action belong to the actor's turn.
  A player can use them in either legal order.
- `CON-767`: the Plant is an eligible target only inside the Hammer's
  melee range. Selecting a neighboring cell can make it eligible.
- `CON-979`: replacing the weapon consumes the same action opportunity
  as attacking. The independent movement allowance is still available
  if unspent.
- Claim IDs: KOU-002, KOU-003.

### Information Genes

- `INF-043`: Move highlights the currently legal destination cells.
  The highlight indicates movement reach. Attack legality is checked
  from the selected position.
- Claim IDs: KOU-002.

### Objective Genes

- `OBJ-029`: the finite encounter ends when the Giant Plant is defeated.
- Claim IDs: KOU-006.

### Time Genes

- `TIM-001`: a confirmed move or targeted attack resolves before the
  next selection. Preparing a choice in the menu does not force a
  real-time response.
- Claim IDs: KOU-002, KOU-006.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Edward can act but his Hammer cannot reach the Plant | Select Move and a blue-marked adjacent cell | Edward reaches melee range and retains his action | KOU-002 |
| Edward is in reach with the usable Hammer equipped | Select Action, Attack and the Plant | The swing resolves; the Fire Hammer case applies fire damage | KOU-002, KOU-004 |
| A qualifying use does or does not exhaust the item | Inspect the weapon outcome after resolution | The same instance remains if it survives or is removed if it breaks | KOU-005 |
| Edward starts with an unwanted weapon and has a compatible spare | On the alternative branch choose Action and Weapon | The replacement is equipped and he cannot attack that turn | KOU-003 |
| An attack exhausts the mandatory foe's remaining health | Let the action and terminal check resolve | The Plant battle ends. Otherwise play continues to another turn | KOU-006 |

## Strategic and experiential structure

One move can turn a visible but ineligible target into an attackable
one. Once in range, attacking uses the currently equipped instance
and risks losing it through use. Changing equipment instead preserves
the choice of tile, but sacrifices the opportunity to attack in that
turn. Equipping a suitable replacement before combat avoids that
immediate trade-off.

## Replay and variation

Use a save before the Herb Garden encounter with the relevant equipment
and check the two conditions at the selected turn start. The Hammer
must be equipped and a reachable adjacent square must be available.
The exact elemental variant, repeated uses, previous weapon wear and
resulting damage can differ. Neither the source run nor the manual
establishes a guaranteed use count or a break on the first swing.

## Adjacent systems and history

A weapon instance is distinct from the wielder's skill with a weapon
type. The manual says that the latter can be retained across replacement.
This unit does not require a skill increase, an XP allocation or a
specific elemental roll. It also stops before James joins.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-019, ACT-096, ACT-199 | Choose attack, adjacent destination or carried replacement |
| System Behaviour | SYS-223, SYS-854 | Wear an individual weapon and resolve typed damage |
| Constraint | CON-752, CON-767, CON-979 | Separate move from action, require reach, charge the action for replacement |
| Information | INF-043 | Blue marking identifies legal movement destinations |
| Objective | OBJ-029 | Defeat the required hostile Plant |
| Time | TIM-001 | Commit and resolve consecutive menu choices |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `958` (`GAME-0001`–`GAME-0958`).
- Exact genome matches: none.
- Tied near matches: `GAME-0626` — Fuga: Melodies of Steel (`3 / 15 = 0.200000`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Fuga: Melodies of Steel (GAME-0626)](../a-f/fuga-melodies-of-steel.md) | ACT-019, OBJ-029, TIM-001 | Both use discrete targeted attacks to defeat a bounded hostile set. Fuga exploits a matching weapon weakness to delay an enemy action. Koudelka uses separate movement to enter attack reach, and maintaining or replacing the current melee weapon affects which action can be used. | Near, `0.200000`. |

## Taxonomy impact

- Add `CON-979` and reuse ten existing genes. See
  [Taxonomy Change 695](../../../research/taxonomy-changes/TAXONOMY_CHANGE_695.md).

## Negative results

- `CON-753` couples Move and Jump with height-bearing terrain. The
  selected Herb Garden case establishes highlighted local reach only.
- `SYS-656` keeps the exhausted weapon for repair. The scoped Hammer can
  be lost rather than merely being rendered temporarily inefficient.
- `SYS-1827` explicitly postpones an enemy's pending turn on weakness.
  This trace shows typed damage without an observed initiative delay.
- No combination is a proper subset of this signature.

## Delta summary

Commit a move to enter melee reach. Then choose whether to spend the
action on the currently equipped weapon or use it for a replacement.

## New facts

- [Confirmed | Direct | High] Move and the weapon action are separate
  allowances. Choosing a replacement occupies the attack action
  (KOU-002, KOU-003).
- [Confirmed | Corroborated | High] Weapon condition acts on an item
  instance; eligible use can break it and remove access to that weapon
  (KOU-005).

## New genes

- [Observation | Corroborated | High] In-battle weapon replacement
  spends the ordinary attack opportunity, not the movement opportunity.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_695` records
  one new boundary and ten reuses.

## New questions

- Which eligible attacks consume wear when the attack misses?
- Does a break before the fatal blow affect post-battle proficiency credit?
