---
game_id: GAME-0951
slug: lost-kingdoms
game_title: "Lost Kingdoms"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1106
    - ACT-1107
  system:
    - SYS-045
    - SYS-051
    - SYS-2385
    - SYS-2386
    - SYS-2387
    - SYS-2388
  constraint: []
  information:
    - INF-810
  objective:
    - OBJ-456
  time:
    - TIM-003
---

# Game: Lost Kingdoms — Place an Independent creature in the first battle

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
In the castle treasury, commit a card to put a creature into
the running encounter. Its attacks continue on their own
while Katia stays out of the remaining Skeleton's reach.

## Analysis scope

- Version / ruleset: original 2002 North American Nintendo
  GameCube disc, `DOL-GRNE-USA`, solo New Game with Controller
  Set 1. The structured analysis target is `PLAT-NINTENDO-GAMECUBE`.
- Entry: collect the Runestone in the treasury at Alanjeh Castle.
  The scripted Birdman attack removes one of the two Skeletons.
  Begin at the handoff to the player with one live opponent.
- Primary decision loop: read the four button-linked cards,
  next card and current reserve. If needed, cycle an unwanted
  card to reach the starter Man Trap. Commit its face-button
  slot and use the stick while holding to choose its landing
  point. Release to deploy it, then move Katia to avoid incoming
  attacks while the plant seeks and bites. Read the fresh slot
  when the committed card is exhausted.
- Exit: defeat the remaining Skeleton through card combat and
  reach the battle result. Stop before speaking to Gurd to
  finish the mission.
- Included: direct movement, the changing hand, card
  deployment with its stone or health cost, autonomous
  engagement, the Wood versus Earth advantage, stone pickups,
  the two return boundaries for discards and exhausted cards,
  and the final defeat.
- Excluded: the scripted kill as a playable move, Capture
  Throw and capture thresholds, reward ratings and card XP
  allocation choices, deck editing, later missions, Japanese
  and PAL edition equivalence, and multiplayer. Ordinary
  Weapon and Summons cards describe alternatives, not the scoped
  deployment route.
- Direct-play status: no independent console or emulator run.
  The English retail booklet documents the game-wide rules.
  Release catalogues identify the disc, and independent
  GameCube accounts corroborate the starter card and encounter.
  The initial deal, exact launch distance, energy lifetime,
  partial-shortfall formula and damage values were not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| LK-001 | FromSoftware developed the first game and Activision issued the North American GameCube retail disc DOL-GRNE-USA in 2002. | Confirmed | Corroborated | High | P1, P2, S1, S2 |
| LK-002 | The treasury Runestone scene introduces two Skeletons. The scripted Birdman removes one, leaving one in the playable encounter. Defeating the survivor concludes the battle before speaking to Gurd. | Confirmed | Corroborated | High | P1, S3, S4 |
| LK-003 | Set 1 binds four live hand slots to A, B, X and Y. The previewed card automatically supplies a spent slot. R plus a face button discards the addressed card until the battle is over, distinct from a used-up card that stays unavailable for the mission. | Confirmed | Direct | High | P1 |
| LK-004 | Man Trap is a starter Independent card with a cost of three Magic Stones and a Wood attribute. Hold its button while directing the stick, then release to place it. Its mobile creature approaches independently and bites in reach. The remaining Skeleton is Earth, against which Wood has the advantage. | Confirmed | Corroborated | High | P1, S5, S6, S7 |
| LK-005 | The ordinary card cost draws from the Magic Stone gauge. At an empty gauge card use costs health instead. Hits on enemies and destroyed scenery can yield stones. Collecting a stone credits its value to the gauge. | Confirmed | Direct | High | P1 |
| LK-006 | The encounter runs in real time. Katia moves to avoid the hostile while card creatures deal damage. On battle completion the result reports defeated enemies, before any mission grade. | Confirmed | Corroborated | High | P1, P2, S3, S4 |

## Basic data

- Release / origin: FromSoftware and Activision, 2002.
- Platform: original commercial English North American
  Nintendo GameCube disc, `DOL-GRNE-USA`.
- Mechanical family: `FAM-010`, real-time system pressure.
  The live opponent keeps moving while the player chooses
  where to deploy the card and where to move Katia.
- Primary sources:
  - **P1** [Activision English retail instruction booklet](https://taptroupe.neocities.org/archives/lkpage),
    printed pp. 8–14, 16–18. Controller Set 1, battle
    display and card renewal, discard duration, spending and
    pickups, Independent type, affinity, directed placement and
    combat results. The scan includes North American
    packaging. No manual pages are reproduced here.
  - **P2** [FromSoftware product archive](https://www.fromsoftware.jp/jp/detail.html?csm=021),
    the original Japanese product Rune and its live
    card-based combat. This establishes origin, while P1
    and S1 establish the selected English edition.
- Secondary sources:
  - **S1** [GameFAQs release data](https://gamefaqs.gamespot.com/gamecube/529740-lost-kingdoms/data),
    Activision, North American retail disc and product code.
  - **S2** [GameTDB catalogue entry](https://www.gametdb.com/Wii/GRNE52),
    NTSC-U disc identity and publisher.
  - **S3** [SuperCheats GameCube walkthrough](https://www.supercheats.com/gamecube/walkthroughs/lostkingdoms-walkthrough01.txt),
    section 12A distinguishes the scripted defeat from the
    live opponent and documents the Independent-card option.
  - **S4** [RPGClassics GameCube walkthrough](https://shrines.rpgclassics.com/gc/lostkingdoms/walkthrough.shtml),
    one live Skeleton after the cutscene and the later
    conversation that finishes the castle mission.
  - **S5** [GameFAQs walkthrough by Dark-Talon](https://gamefaqs.gamespot.com/gamecube/529740-lost-kingdoms/faqs/17420),
    specifically recommends Man Trap in Alanjeh Castle.
  - **S6** [GameFAQs card catalogue by Myke](https://gamefaqs.gamespot.com/gamecube/529740-lost-kingdoms/faqs/17726),
    entries 001 and 012 document element, cost and attack
    behaviour for the Skeleton and Man Trap card profiles.
  - **S7** [GameFAQs card guide by MysticWeirdo](https://gamefaqs.gamespot.com/gamecube/529740-lost-kingdoms/faqs/29106),
    starting stock includes Man Trap.
- Claim IDs: LK-001–LK-006.

## Mechanical decomposition

### Action Genes

- `ACT-008`: move Katia away from the live Skeleton,
  independently of the deployed creature.
- `ACT-1106`: address an Independent card by its hand
  button, choose a deployment point while holding the
  button and release to put the creature there.
- `ACT-1107`: discard an addressed hand card with the
  modifier to reach a different option. The discarded card
  returns to the deck after the battle.
- Claim IDs: LK-003, LK-004, LK-006.

### System Behaviour Genes

- `SYS-045`: the placed creature walks without continuous
  player steering.
- `SYS-051`: the nearby enemy becomes the creature's
  target and is attacked when in reach.
- `SYS-2385`: spending a use drains the Magic Stone reserve
  at the card's cost. An empty reserve exposes health to
  ordinary card use.
- `SYS-2386`: a vacated usable hand slot receives its
  previewed replacement. A spent card remains exhausted
  for the mission. A discard has the shorter fight boundary.
- `SYS-2387`: world pickups from hits or destroyed
  scenery replenish the reserve on collection.
- `SYS-2388`: attack resolution checks the attacker's
  element against the target's. Man Trap's Wood is
  favoured against the Earth Skeleton.
- Claim IDs: LK-003–LK-006.

### Constraint Genes

- Four hand slots, card cost, depletion, reach and
  placement eligibility are parameters of the corresponding
  action and state changes. No separate constraint is needed.

### Information Genes

- `INF-810`: the battle display separates the four
  current card choices from the next one, shows current
  health and stones, and exposes enemy health and affinity.
- Claim IDs: LK-003–LK-006.

### Objective Genes

- `OBJ-456`: defeat the sole remaining active hostile
  with card combat and settle its battle result. Talking
  to Gurd later completes the enclosing mission.
- Claim IDs: LK-002, LK-006.

### Time Genes

- `TIM-003`: picking and committing a card and moving
  Katia occur on the live battle clock. The opponent and
  the summoned ally act between the player's inputs.
- Claim IDs: LK-004, LK-006.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The Runestone chest has just been opened | Let the scripted sequence finish | Two Skeletons appear. One is removed by Birdman. One remains at the handoff to the player | LK-002 |
| The playable fight is running and Man Trap is not in the hand | Hold R and press an unwanted card's face button, observing the preview as the slot refreshes | The addressed card leaves this fight's hand cycle and the next card fills the slot. The discarded card can return after the battle | LK-003, LK-004 |
| Man Trap is available and the gauge has at least three stones | Hold its displayed face button, make a placement input with the stick and release | Three stones fund one Independent deployment. The plant begins at the selected location | LK-004, LK-005 |
| The Independent creature has appeared | Move Katia away while allowing the creature to approach the Skeleton | The plant walks and bites without repeated attack commands. The Wood attribute is favoured against the Earth target | LK-004, LK-006 |
| A hit yields a world stone | Approach and collect it | Its value increases the available Magic Stone stock | LK-005 |
| The opponent is still alive and ordinary card use continues with a depleted gauge | Commit an available card | An ordinary card can still be used at a health cost. The exact partial-shortfall rule is outside this record | LK-005 |
| The surviving Skeleton has health remaining | Let the card attacker deliver the defeating hit | The playable hostile set is empty. The combat result records the defeat before the later conversation | LK-002, LK-006 |

## Strategic and experiential structure

Hand order determines the current choices without freezing
the encounter. Placement changes how soon an Independent
creature can reach its target. Katia then remains free to
evade or collect stones. An exhausted gauge exposes her
health to later casts. Weapon cards would require a
different approach to spacing because they deliver an
immediate attack rather than placing this ally.

## Replay and variation

Start New Game on a matching retail copy with Controller
Set 1. Count the hostile bodies before and after the opening
script as two separate states. Record the hand and stone
gauge, deploy Man Trap with sufficient stock, and compare
its autonomous movement to Katia's own movement. Check the
battle result before the conversation. In a follow-up
replay, compare the replacement timing on discard and
exhaustion and check the reserve after a stone pickup.
Starting hand order is not assumed fixed.

## Adjacent systems and history

Man Trap is the proper name of a moving Independent
creature, despite the word Trap in its name. The booklet
describes actual Trap cards as a separate category with
proximity activation at a placed position. Capture
Throw has its own input, cost and finishing rule. It is
excluded with deck editing and the mission award.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-1106, ACT-1107 | Move Katia, aim and release one card deployment, and cycle one hand slot |
| System Behaviour | SYS-045, SYS-051, SYS-2385, SYS-2386, SYS-2387, SYS-2388 | Autonomous movement and attacks, card cost, hand renewal, stone replenishment and type advantage |
| Constraint | None | Slot count, cost and placement legality belong to existing transitions |
| Information | INF-810 | Current and next cards, resource, health and affinity readouts |
| Objective | OBJ-456 | End the local fight by defeating its surviving foe |
| Time | TIM-003 | Player and independent agents act on the same running clock |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `950` (`GAME-0001`–`GAME-0950`).
- Exact genome matches: none.
- Tied near matches: `GAME-0919` — Klonoa: Door to Phantomile (`3 / 17 = 0.176471`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Klonoa: Door to Phantomile (GAME-0919)](klonoa-door-to-phantomile.md) | ACT-008, SYS-045, TIM-003 | Both let the player steer a body while other agents move on the running clock. Klonoa captures a moving foe to spend it on a jump and land across the gap. Lost Kingdoms commits a hand card and stones to place a separate ally whose attacks let Katia evade until the fight closes. | Near, `0.176471`. |

## Taxonomy impact

- Add `ACT-1106`, `ACT-1107`, `SYS-2385`–`SYS-2388`,
  `INF-810` and `OBJ-456`. Reuse four genes and preserve prior
  definitions. See [Taxonomy Change 687](../../../research/taxonomy-changes/TAXONOMY_CHANGE_687.md).

## Negative results

- `ACT-250` activates one equipped Spirit Ash in a
  permitted zone. The relevant decision here is which
  live card to place, and where it lands.
- `SYS-1538` reserves a shared Magick pool for powered
  moves while ordinary attacks still operate. Here cards
  can draw on health after depletion, with no native attack.
- `SYS-854` covers resolved command-combat type affinity
  and excludes live combat. The assigned plant attacks a
  moving target within reach.
- `SYS-574` binds replenishment to defeated-enemy drops.
  Lost Kingdoms can yield stones from nonterminal hits.
- `OBJ-450` requires a later exchange to settle the
  scoped encounter. The battle result here precedes that
  separate mission conversation.
- No verified combination is a proper subset of the signature.

## Delta summary

Choose one current card and place its autonomous creature
at a useful spot. Keep moving, watch the available cards
and stones, and follow the result of the last hostile's defeat.

## New facts

- [Confirmed | Corroborated | High] The opening scene
  leaves one live Skeleton for the player (LK-002).
- [Confirmed | Corroborated | High] The three-stone
  Man Trap deployment and its later attacks are separate
  decisions and transitions (LK-004).

## New genes

- [Observation | Corroborated | High] Isolated slot-addressed
  deployment and discard, different card lifetimes,
  reserve and health costs, replenishment on hit-derived
  pickups, live type advantage, the hand display and battle
  settlement.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_687`
  records eight new boundaries and four reuses.

## New questions

- Which exact legal placement radius constrains the
  directed card release in the treasury?
- Does a nonzero balance below three pay the rest of
  Man Trap's cost from health, or only move to a health cost
  after the gauge is empty?
