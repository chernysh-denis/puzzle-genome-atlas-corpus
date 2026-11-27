---
game_id: GAME-0777
slug: age-of-empires
game_title: "Age of Empires"
analysis_status: reviewed
reviewed: 2026-11-28
combination_ids: []
gene_ids:
  action:
    - ACT-121
    - ACT-139
    - ACT-316
    - ACT-318
  system:
    - SYS-549
    - SYS-550
    - SYS-551
    - SYS-552
    - SYS-553
  constraint:
    - CON-466
    - CON-467
    - CON-468
    - CON-469
  information:
    - INF-224
  objective:
    - OBJ-389
  time:
    - TIM-003
---

# Age of Empires

## Analysis scope

- Version / ruleset: the original commercial Windows base game
  released 15 October 1997, with English on-screen text. The original
  manual establishes the base rules. Both footage sources show the
  classic base-game lesson in later installations. Their exact
  executable revisions have not been authenticated.
- Structured analysis target: `PLAT-WINDOWS-PC`. See the
  [platform metadata](../../platforms/games.json).
- Entry: Dawn of a New Age, the fourth Ascent of Egypt lesson.
  The settlement is in the Stone Age with a Town Center and
  three Villagers, near trees and a shore.
- Primary decision loop: give selected workers gathering orders,
  deposit food and wood into shared stocks, spend wood on the
  buildings and fishing economy, and reserve enough food to
  pay for advancement. Houses and unit production support the
  gather-and-build loop.
- Positive exit: at the Town Center, complete advancement to the
  Tool Age and receive the scenario victory and aftermath.
- Negative branch: a sub-500 food reserve is insufficient for the
  research charge. After an accepted order the age label remains
  Stone Age while research progress advances; the scenario is
  still live rather than credited at the point of payment.
- Included: land and water gathering, resource return, construction,
  housing, a single production channel at an eligible site, the
  two-different-building gate, advance command, progress and victory.
- Excluded: the Trial scenario with similar title, Rise of Rome's
  separate scenarios, Definitive Edition, Return of Rome, later
  learning scenarios, adversarial conquest, online settings and
  multi-order queue behaviour.
- Direct-play status: no execution of a local Windows copy or input
  trial. The official base manual anchors edition-sensitive rules.
  Two captured classic installations were inspected as silent
  background frames for the scoped sequence and terminal state.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| AOE-001 | The original Age of Empires was a Microsoft-published Ensemble Studios release for Windows in October 1997. | Confirmed | Direct | High | P1; P2 |
| AOE-002 | Choose a Villager or eligible Fishing Boat and address a resource. Gatherers carry a quantity and deposit it in a compatible structure before it enters shared stock. A Fishing Boat returns its catch to a Dock. | Observation | Corroborated | High | P2 pp. 29–31; W1 6:05–12:16; W2 36:10–38:44 |
| AOE-003 | A paid structure occupies a legal footprint and needs Villager work. An eligible completed Town Center makes a Villager and a completed Dock makes a Fishing Boat over time. Creating population uses housing capacity. | Observation | Corroborated | High | P2 pp. 31–33, 107–111; W1 8:37–8:43, 11:15–11:22, 11:56–12:16; W2 38:32–38:40 |
| AOE-004 | Advancing requires a Town Center, two different completed eligible Stone Age buildings and 500 food. Houses do not count. A Dock can be one of the two qualifying buildings. | Confirmed | Direct | High | P2 pp. 38–39, 109–111; W1 11:15–11:22; W2 38:32–38:40; R1 |
| AOE-005 | The player selects the age command at the Town Center. Food is charged on acceptance, and a separate interval of building-bound research elapses while the rest of the settlement continues. | Observation | Corroborated | High | P2 pp. 38–39; W1 11:20–12:16; W2 39:00–39:12 |
| AOE-006 | This scenario credits victory on completed Tool Age research. Available resources, the order itself and partial progress are intermediate states. | Observation | Corroborated | High | W1 12:16, 13:22–13:26; W2 39:00–39:20; R1 |

## Basic data

- Developer: Ensemble Studios. Publisher: Microsoft.
- Target: original Windows commercial base-game rules, English text,
  Dawn of a New Age in Ascent of Egypt.
- Mechanical families: FAM-015 for assigning gatherers, builders and
  boats; FAM-017 for the resource and building prerequisites of the
  timed age advance.
- Sources checked 2026-11-28.

### Sources and limits

- P1. [World’s Edge release retrospective](https://www.ageofempires.com/news/age-empires-20th-anniversary/)
  dates the first release to 15 October 1997.
- P2. [Microsoft's original Age of Empires manual](https://www.dosdays.co.uk/media/games/aoe/AOE_Manual.pdf),
  archived PDF of the Microsoft document. Printed pages 29–33 cover
  worker tasks, building, drop-off, training and housing. Printed pages
  38–39 set the eligible buildings and timed Town Center research.
  The appendix on pp. 107–111 records costs and building classes.
- W1. [GamerZakh's full Dawn of a New Age capture](https://www.youtube.com/watch?v=uiJ88DmgoEA),
  published 16 April 2016. It identifies the original game and
  explicitly uses a widescreen patch. Treat the original manual
  as authority where the footage cannot identify the exact binary.
  At 6:05 the selected unit acts in the Stone Age settlement. At
  8:38 the Dock construction option is visible. Around 11:15 the Town
  Center tooltip gives the two-building and 500 food requirements.
  At 11:20 the stock is 502; by 11:22 it is 2 with the age unchanged.
  The Town Center shows 28% at 11:54 and 46% at 12:16. Dock
  production and worker movement continue during that interval.
  At 13:22 victory is displayed on the completed settlement. The
  aftermath follows.
- W2. [ZehntaTwo’s classic Gold package on Windows 95](https://www.youtube.com/watch?v=NzHDnfg9kZQ).
  The chapter starts at 31:48. Period hardware and the Gold bundle
  are shown by the creator. The base campaign chapter corroborates
  gathering and finish, not launch-disc identity. At 38:32 the
  completed Dock and boats are visible, at 38:36 the selected Granary
  is identified, and at 38:40 the House shows its population function.
  At 39:00 the Town Center is at 79% with Stone Age still shown.
  At 39:12 the label changes to Tool Age. Victory and the aftermath
  are visible at 39:16 and 39:20. The uploaded recording contains cuts,
  so these timestamps are not a simulation clock.
- R1. [Original-scenario written route](https://strategywiki.org/wiki/Age_of_Empires/Dawn_of_a_New_Age).
  Independently documents the three-Villager opening, Dock and
  Storage Pit route, stockpile and victory after research. The
  completed Granary in W2 demonstrates a different eligible pair.

## Mechanical decomposition

### Action Genes

- `ACT-121`: explicitly select Tool Age research at the Town
  Center once it is available. AOE-004, AOE-005.
- `ACT-139`: choose a footprint for a Dock, House or other
  eligible building. Footprint placement precedes work. AOE-003.
- `ACT-316`: order a Villager at the Town Center or a Fishing
  Boat at a Dock with an available production channel. AOE-003.
- `ACT-318`: assign selected gatherers to a reachable source or
  direct a Villager to build a placed structure. AOE-002, AOE-003.

### System Behaviour Genes

- `SYS-549`: after assignment, workers collect and return
  carried resources to a compatible drop-off. The deposit
  credits the shared stockpile. AOE-002.
- `SYS-550`: assigned Villagers perform timed work on foundations
  to complete the needed structures. AOE-003.
- `SYS-551`: an eligible Town Center or Dock advances its paid
  unit order and releases the unit after production. Only one
  active order at a time is asserted in the original scope. AOE-003.
- `SYS-552`: the paid Town Center research advances over live time
  and changes the civilization's Age on completion. AOE-005, AOE-006.
- `SYS-553`: completed Houses increase supported population,
  so adding workers and boats can depend on a prior build. AOE-003.

### Constraint Genes

- `CON-466`: cost, legal footprint and a reachable Villager
  gate placing and completing the building. The Dock needs
  a shoreline footprint. AOE-003.
- `CON-467`: unit orders need an eligible finished site, resources
  and population headroom. Research needs its eligible site and
  cost; the age-specific gate is separate. AOE-003, AOE-004.
- `CON-468`: the original scope uses a Town Center, two different
  buildings from the Stone Age technology set and 500 food.
  The later game's Imperial exception is outside this scope. AOE-004.
- `CON-469`: gathering depends on a reachable resource and
  a compatible drop-off. Boats use the Dock; land wood
  uses the Town Center or Storage Pit. AOE-002.

### Information Genes

- `INF-224`: the interface exposes stockpiles, current Age,
  selected worker or structure, relevant orders and the active
  research percentage. AOE-002, AOE-004, AOE-005.

### Objective Genes

- `OBJ-389`: finish research into the designated Age. The scenario
  credits completion and then enters the victory aftermath. AOE-006.

### Time Genes

- `TIM-003`: resource work, inputs and eligible independent
  production continue while the selected research progresses.
  The studied lesson has no inferred countdown loss. AOE-005.

## Reproducible transitions

| Start | Action | Result | Evidence |
| --- | --- | --- | --- |
| Stone Age settlement near timber and shallow water | Assign a Villager to wood or shore fishing and keep a compatible receiving structure available | The worker carries resources to the receiver and deposits them into shared stock | P2 pp. 29–31; W1 6:05–11:20 |
| Enough wood and a legal shoreline | Place and work a Dock foundation, order a Fishing Boat after completion and assign it to fish | A completed Dock opens a separate paid food-gathering route | P2 pp. 29–33; W1 8:37–8:43, 11:56–12:16; W2 38:32 |
| Town Center and less than 500 food | Keep gathering even with the building requirement shown | Research remains unstarted while the stock is short | W1 11:15–11:20; P2 pp. 38–39, 109 |
| Two eligible building types, Town Center and 502 food | Select Advance to Tool Age | Stock falls to 2 and the Town Center starts research with Stone Age still shown | W1 11:20–11:22 and 11:54; P2 pp. 38–39, 109 |
| Town Center research underway | Continue the live economy to research completion | Label changes to Tool Age and the lesson credits victory and aftermath | W1 12:16, 13:22–13:26; W2 39:00–39:20 |

## Strategic and experiential structure

Wood buys the structures that open places to produce and deposit.
Food used for another Villager is temporarily unavailable for
advancement. A Dock supports both a production channel and a
receipt point for boat deliveries. Housing can free capacity for
the next worker or boat. The next Age is achieved by completing a
research order, after the economy has met its separate material
and construction prerequisites.

## Replay and variation

The classic footage and written route reach the same transition
with different allocations to land and water and different
building choices. The manual's eligible set allows a Dock with
a Granary or Storage Pit. The record does not infer an optimal
opening or time the underlying engine from edited footage.

## Adjacent systems and history

The previous lesson has a different victory condition. The
following lesson introduces combat after this scope ends. Later
editions can rename the mission or alter the interface. No
mechanic is adopted from their separate builds.

## Normalised genome

- Action: ACT-121, ACT-139, ACT-316, ACT-318.
- System Behaviour: SYS-549, SYS-550, SYS-551, SYS-552, SYS-553.
- Constraint: CON-466, CON-467, CON-468, CON-469.
- Information: INF-224.
- Objective: OBJ-389.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `776` (`GAME-0001`–`GAME-0776`).
- Exact genome matches: none.
- Tied near matches: `GAME-0701` — Warcraft II: Tides of Darkness (`11 / 21 = 0.523810`).
- Supported combination subsets: none.
- Scan date: 2026-11-28.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Warcraft II: Tides of Darkness (GAME-0701)](../s-z/warcraft-ii-tides-of-darkness.md) | ACT-139, ACT-316, ACT-318, CON-467, CON-469, INF-224, SYS-549, SYS-550, SYS-551, SYS-553, TIM-003 | In both openings, assign workers, return stock and complete production and housing under live time. Warcraft II's scoped outcome credits its defensive settlement requirements. Age of Empires requires two eligible structure types, a food payment and completed age research. | Near, `0.523810`. |

## Taxonomy impact

Reuse the 15 evidenced worker, construction, production, housing,
stockpile, research and timing rules. Admit a scenario objective
whose terminal condition is completion of a designated Age.
See [TAXONOMY_CHANGE_519](../../../research/taxonomy-changes/TAXONOMY_CHANGE_519.md).

## Negative results

- A House supports population and is outside the eligible technology
  set for this age gate.
- The payment does not itself complete the scenario. The Town Center
  remains in research while the label still shows Stone Age.
- No specific base-game patch, graphics resolution, exact research
  duration or queue depth is established by the witnessed routes.

## Delta summary

Add one original Windows campaign lesson from task and stockpile
setup through its completed research and recorded victory.

## New facts

- Tree and fish assignments become stock through routed delivery.
- The Town Center accepts research only after the material and
  completed building requirements are satisfied.
- Completing the Tool Age transition settles this lesson.

## New genes

OBJ-389.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

One objective. See
[TAXONOMY_CHANGE_519](../../../research/taxonomy-changes/TAXONOMY_CHANGE_519.md).

## New questions

On a verified retail-disc installation, trial 499 versus 500 food,
duplicate qualifying structures versus two distinct eligible ones,
and population-cap attempts at the Dock and Town Center separately.

## Next recommended game

Selection 069 ends with this required original Windows release.
No next unit is scheduled within the 777-game target.

## Why this game

The lesson makes a full economy-to-research sequence observable
without requiring an opponent to be defeated. Readable intermediate
states separate construction, eligibility, start and credited outcome.

## Review status

Reviewed 2026-11-28. The commercial base rules are anchored to the
1997 Microsoft manual, with two separate classic scenario captures
and a written route. No native execution, exact launch-binary parity
or exact repeatable duration is claimed.
