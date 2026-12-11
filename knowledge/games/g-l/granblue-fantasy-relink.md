---
game_id: GAME-0954
slug: granblue-fantasy-relink
game_title: "Granblue Fantasy: Relink"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-161
    - ACT-223
    - ACT-1111
  system:
    - SYS-051
    - SYS-215
    - SYS-2397
    - SYS-2398
    - SYS-2399
  constraint: []
  information:
    - INF-813
  objective:
    - OBJ-029
  time:
    - TIM-003
---

# Game: Granblue Fantasy: Relink — Two attack openings against Quakadile

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Read Quakadile's attacks while returning hits with Gran and the crew.
A full stun gauge opens a coordinated strike. Emptying the separate mode
gauge during Overdrive weakens the boss temporarily. Defeat it to end the fight.

## Analysis scope

- Version / ruleset: standard North American digital PlayStation 4 base
  game. General release February 1, 2024. PlayStation lists the Standard
  cross-buy entitlement `UP5460-PPSA06954_00-GBRELINKDGTLSTD1`. It is a
  product ID for the PS4 and PS5 entitlement, rather than a PS4 executable ID.
- Entry: one solo Chapter 1 encounter in Sundappled Grove, on Action
  difficulty with manual input. Follow the early Quakadile fight as
  Katalina, Rackam and Io join the Captain. The PS4 sources document
  the controls without measuring difficulty-dependent thresholds.
- Primary decision loop: move around the boss's attack arcs, dodge
  incoming attacks, and strike while in reach. Watch the blue stun gauge
  for a Link Chance and accept the prompt for a Link Attack. When damage
  fills the mode bar, the boss enters Overdrive. Keep dealing damage
  to empty that bar during Overdrive and expose Break.
- Exit: defeat Quakadile and stop at the ensuing story scene before
  onward travel to Folca. Link Attack and Break are observable openings,
  not extra victory requirements.
- Included: Captain's directly controlled attacks and evasions, computer
  allies' ordinary participation, stun and mode changes, Link Chance
  input and coordinated damage, and the fight's local conclusion.
- Excluded: Link Time at full Link Level, optional Skybound Art chains,
  late mastery abilities and damage thresholds, full chapter travel,
  quests, online party formation, preorder access, demo and expansions.
- Direct-play status: no independent PS4 session. The PS4 manual
  confirms the rules and HUD. Published walkthroughs corroborate the
  sequence of the early story fight. The exact executable revision,
  input window duration and damage thresholds are unmeasured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| GBR-001 | The North American Standard digital entitlement includes PS4. The full standard release was February 1, 2024. | Confirmed | Direct | High | P1, P2 |
| GBR-002 | Chapter 1's Sundappled Grove Quakadile fight brings the Captain together with Katalina, Rackam and Io before its conclusion. The party can fight under player and computer control in the solo route. | Confirmed | Corroborated | High | P3, P4, S1, S2 |
| GBR-003 | The Captain attacks and can dodge in real time during the foe's displayed attacks. On the PS4 ruleset the separate Link Chance takes the Circle input. | Confirmed | Corroborated | High | P3, S1, S3 |
| GBR-004 | Building the blue target stun gauge to full exposes a Link Chance. The input during that chance triggers the party's unified attack on the target. Party Link Level is another mechanic. | Confirmed | Direct | High | P3 |
| GBR-005 | Damage fills the boss mode gauge before Overdrive and drains it during Overdrive. Reaching zero during that phase weakens the boss in Break. This is separate from a full stun gauge. | Confirmed | Direct | High | P3, S1, S2 |
| GBR-006 | Defeating Quakadile ends the local fight and leads to a scene before the path to Folca. Merely causing a temporary opening does not do so. | Confirmed | Corroborated | High | S1, S2 |

## Basic data

- Release / origin: Cygames, 2024.
- Platform: `PLAT-PLAYSTATION-4`, full digital Standard edition for North America.
- Mechanical family: `FAM-010`, real-time system pressure.
  The boss continues attacking while the player manages the two temporary openings.
- Primary sources:
  - **P1** [PlayStation Store Standard edition](https://store.playstation.com/en-us/product/UP5460-PPSA06954_00-GBRELINKDGTLSTD1),
    full Standard digital entitlement for PS4 and PS5.
  - **P2** [Cygames' launch notice](https://www.cygames.co.jp/news/id-23633/),
    general release on February 1, 2024. The storefront's earlier date
    matches the digital preorder access window documented in the
    [publisher's preorder notice](https://www.gamespress.com/Granblue-Fantasy-Relink-Releases-on-February-1-2024-Preorders-Start-To).
  - **P3** [Official PS4 Battles manual](https://relink.granbluefantasy.jp/en/manual/detail?p=ps4&s=battles),
    PS4 controls, independent stun and mode indicators, Link Chance and
    Link Attack, and the full-to-empty Overdrive sequence.
  - **P4** [Developer account of party combat](https://magazine.cygames.co.jp/en/archives/4763),
    computer-controlled allies and coordinated actions.
- Secondary sources:
  - **S1** [Neoseeker Chapter 1 walkthrough](https://www.neoseeker.com/granblue-fantasy-relink/Chapter_1_-_The_Western_Frontier),
    Quakadile's attack cues, allies joining, Link Attack opportunity and Break.
  - **S2** [GameFAQs Chapter 1 walkthrough](https://gamefaqs.gamespot.com/ps5/308486-granblue-fantasy-relink/faqs/82470/chapter-1-the-western-frontier),
    cross-platform corroboration for story order only. Its reported trigger
    thresholds are not treated as PS4 measurements.
  - **S3** [StrategyWiki control reference](https://strategywiki.org/wiki/Granblue_Fantasy%3A_Relink/Controls),
    matching the PS4 manual's attack, dodge and Link inputs.
- Claim IDs: GBR-001–GBR-006.

## Mechanical decomposition

### Action Genes

- `ACT-161`: strike Quakadile with the Captain's equipped weapon in reach.
- `ACT-223`: choose dodge timing while the boss's attack is unfolding.
- `ACT-1111`: press Circle during the target's Link Chance to call the
  coordinated party strike.
- Claim IDs: GBR-002–GBR-004.

### System Behaviour Genes

- `SYS-051`: active computer-controlled allies approach and attack
  without individual commands for their ordinary strikes.
- `SYS-215`: attacks, movement and defences resolve directly in the
  live encounter and damage the addressed foe.
- `SYS-2397`: the boss's mode gauge fills on damage, switches to
  Overdrive, then drains on further damage to produce Break.
- `SYS-2398`: a filled target stun gauge exposes a temporary opportunity
  for a coordinated strike.
- `SYS-2399`: calling the strike coordinates the party's attack on the
  enabled target as a single triggered group action.
- Claim IDs: GBR-002–GBR-005.

### Constraint Genes

- Target-specific permission is included in the Link Chance rule.
  No fixed duration, threshold damage, participation count or required
  ordering between Break and Link Attack is asserted.

### Information Genes

- `INF-813`: the mode bar beneath HP and the separate blue stun gauge
  disclose different state; the Link Chance prompt identifies when
  the coordinated command is available.
- Claim IDs: GBR-004, GBR-005.

### Objective Genes

- `OBJ-029`: end the fight by defeating the boss and reach the
  aftermath. Continuing to Folca is outside the boundary.
- Claim ID: GBR-006.

### Time Genes

- `TIM-003`: attacks, defences and the opportunity to answer the prompt
  occur while the encounter advances in real time.
- Claim IDs: GBR-003–GBR-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The boss still fights in its normal mode | Evade the visible attack and land eligible hits | The attacks resolve live. Damage contributes to mode progress | GBR-002, GBR-003, GBR-005 |
| The blue stun gauge is below full | Land sufficient stun on the same foe | A Link Chance is exposed at full stun | GBR-004 |
| The Link Chance prompt is active | Press Circle for that chance | The party executes a coordinated attack on the selected foe | GBR-003, GBR-004 |
| The normal mode gauge is near full | Damage fills the remaining gauge | The boss enters Overdrive and becomes more dangerous | GBR-005 |
| The boss is in Overdrive | Continue dealing damage until its mode gauge is empty | Break creates a temporary weakened phase. The fight continues | GBR-005 |
| The boss has remaining HP | Deal enough damage to defeat it | The local encounter ends and the next scene begins | GBR-006 |

## Strategic and experiential structure

The player uses the boss's attack cues to choose when to reposition and
when to strike. Overdrive changes what additional damage does to the mode
bar. Link Chance is signalled by the separate stun meter and gives a timed
command for the crew. The player can exploit either without confusing the
prompts or treating a temporary opening as a defeated boss.

## Replay and variation

Use the first Chapter 1 Quakadile encounter with the Captain and the
allies available there. Track mode, stun, prompt and remaining HP
separately. Use the ordinary attack and dodge controls, accept the
Link prompt when shown, and compare the mode bar before and after
Overdrive. Other actions can change the timing of individual openings.
Record the post-fight scene as the endpoint.

## Adjacent systems and history

Party Link Level can rise through Link Attacks and other team actions.
The manual describes Link Time at full party Link Level and successful
participation. The first Link Attack requires no observed Link Time.
Skybound Arts have separate charge and chain rules.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-161, ACT-223, ACT-1111 | Strike, evade and call a contextual party attack |
| System Behaviour | SYS-051, SYS-215, SYS-2397, SYS-2398, SYS-2399 | Direct and autonomous combat, mode phases, stun opening and coordinated strike |
| Constraint | None | Opportunity conditions are recorded in the respective rule |
| Information | INF-813 | Read the mode and stun gauges and the Link Chance prompt |
| Objective | OBJ-029 | Defeat the boss to end the local encounter |
| Time | TIM-003 | Resolve live attacks and temporary openings in real time |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `953` (`GAME-0001`–`GAME-0953`).
- Exact genome matches: none.
- Tied near matches: `GAME-0277` — Cuphead (`5 / 20 = 0.250000`); `GAME-0427` — Alan Wake (`5 / 20 = 0.250000`); `GAME-0550` — Ghost of Yōtei (`4 / 16 = 0.250000`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Cuphead (GAME-0277)](../a-f/cuphead.md) | ACT-161, ACT-223, SYS-215, OBJ-029, TIM-003 | Both ask for timed evasion while striking a live foe. Cuphead's encounter changes patterns and offers a colour-coded parry. Granblue tracks a reversible mode bar and distinct stun opportunity for a group strike. | Near, `0.250000`. |
| [Alan Wake (GAME-0427)](../a-f/alan-wake.md) | ACT-161, ACT-223, SYS-215, OBJ-029, TIM-003 | Both use live aim, attacks and evasion. Alan Wake removes the Taken's darkness protection with light before normal firearm damage. Quakadile takes repeated damage through a mode cycle and gives the crew an independent stun-triggered opening. | Near, `0.250000`. |
| [Ghost of Yōtei (GAME-0550)](../g-l/ghost-of-yotei.md) | ACT-161, OBJ-029, SYS-215, TIM-003 | Both fight and defeat one required live opponent. Ghost of Yōtei uses a held block followed by a cut into the opening of the Snake’s sword sequence. Granblue uses separate meter-driven openings, one of which calls the party. | Near, `0.250000`. |

## Taxonomy impact

- Add `ACT-1111`, `SYS-2397`–`SYS-2399`, and `INF-813`.
  Reuse six existing genes. See
  [Taxonomy Change 690](../../../research/taxonomy-changes/TAXONOMY_CHANGE_690.md).

## Negative results

- `ACT-419`, `CON-589` and `SYS-778` describe a reachable close follow-up.
  The relevant Link input here calls the party against a target with an
  independent, filled stun gauge. It does not require a solo close execution.
- `OBJ-329` ends a stage directly. The Quakadile fight only closes a local
  story encounter, with the chapter still in progress.
- Neither the party Link Level nor a personal Skybound Art gauge is the
  boss stun or mode gauge.
- No combination is a proper subset of this signature.

## Delta summary

Follow one live boss fight. A completed stun gauge offers the group
strike, and the boss mode gauge changes direction at Overdrive and
brings on Break when emptied. Defeat ends the encounter.

## New facts

- [Confirmed | Direct | High] Stun opens the contextual Link Chance,
  while mode depletion in Overdrive produces Break (GBR-004, GBR-005).
- [Confirmed | Corroborated | High] The fight can be bounded by the
  first Quakadile encounter and its aftermath (GBR-002, GBR-006).

## New genes

- [Observation | Corroborated | High] Party strike input and result,
  independent stun and mode rules, and their HUD cues.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_690` records five new
  boundaries and six reuses.

## New questions

- Which ordinary moves fill this specific foe's stun gauge most effectively?
- How do the story difficulty settings change the first mode cycle?
