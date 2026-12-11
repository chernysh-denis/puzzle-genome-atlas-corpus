---
game_id: GAME-0950
slug: botany-manor
game_title: "Botany Manor"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-049
    - ACT-087
    - ACT-089
    - ACT-213
    - ACT-1105
  system:
    - SYS-112
    - SYS-2383
    - SYS-2384
  constraint: []
  information:
    - INF-809
  objective:
    - OBJ-455
  time:
    - TIM-002
---

# Game: Botany Manor — Deduce and apply the first plant's temperature

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Find the Windmill Wort's region and flower class in two
documents. Read their intersection in the temperature chart.
Sprout the seed in a pot, then expose it to the matching heat
at the vent so its bloom clears the conservatory.

## Analysis scope

- Version / ruleset: full Xbox Series X|S release, April 9,
  2024. Solo Chapter 1, A Fresh Start, through the Windmill Wort route.
- Structured analysis target: `PLAT-XBOX-SERIES`, Xbox store
  product 9MZT90B954XF, native console release.
- Entry: the Herbarium is already in hand and the player has
  just entered the conservatory from the cactarium. The
  planting station has an empty pot on its saucer.
- Primary decision loop: inspect the postcard and Wildflowers
  poster to obtain the region and class, use both to read the
  chart, and register the three relevant clues as a separate
  research check. Prepare a sprout by adding soil, seed and
  water, fit the pot onto the vent saucer, set the boiler to
  60 °C and open the vent.
- Exit: the Windmill Wort blooms, its illustration fills in,
  the smog disperses and the conservatory exit can be used.
  Stop before taking the exterior path to the Gatehouse.
- Included: evidence inspection and assignment, soil and
  germination, pot transfer, temperature and air delivery,
  bloom confirmation and the exit becoming available.
- Excluded: the opening parcel sequence, the outside gate,
  other plants, research achievements, exact failure or reset
  animations and any real botanical interpretation of 60 °C.
- Direct-play status: no independent Xbox session. The Xbox
  catalogue establishes platform and release, Xbox Wire and
  the press kit explain the research system, and independent
  Xbox and cross-platform walkthroughs corroborate the local
  actions and result. No measured wrong-temperature threshold
  or journal-skip timing on the native console build.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| BTM-001 | Balloon Studios' game was released under Whitethorn Games on Xbox Series consoles on April 9, 2024. A Fresh Start introduces Windmill Wort in the conservatory. | Confirmed | Direct | High | P1, P2, S1 |
| BTM-002 | The postcard identifies Sicily. The Wildflowers poster identifies the plant as volcanic. The temperature chart associates their combined row and column with 60 °C. | Confirmed | Corroborated | High | S1, S2, S3 |
| BTM-003 | A discovered clue can be assigned to the plant page. The correct complete set is inked in. Evidence registration is distinct from the environmental conditions that make the plant bloom. | Confirmed | Corroborated | High | P2, S1, S3, S4, S5 |
| BTM-004 | At the station, soil, the selected Windmill Wort seed and water create a sprout. The resulting pot can be carried to the designated saucer beside the heat vent. | Confirmed | Corroborated | High | S1, S2, S3 |
| BTM-005 | With the pot at the vent, set the separate boiler dial to 60 °C and open the vent. The conditioned air makes the sprout bloom. The flower illustration fills in, the smog clears and the conservatory exit becomes available. | Confirmed | Corroborated | High | S1, S2, S3 |

## Basic data

- Release / origin: Balloon Studios and Whitethorn Games, 2024.
- Platform: full Xbox Series X|S console edition through Xbox Store.
- Mechanical family: `FAM-012`, knowledge and evidence progression.
  A documented plant trait and region select the environmental
  setting for a later physical test.
- Primary sources:
  - **P1** [Xbox product page](https://www.xbox.com/en-US/games/store/botany-manor/9MZT90B954XF),
    publisher, supported platforms and release date.
  - **P2** [Xbox Wire launch guide](https://news.xbox.com/en-us/2024/04/09/starter-tips-for-botany-manor-your-new-xbox-game-pass-puzzle-adventure/),
    release and separate locking of assigned Herbarium clues.
  - **P3** [Balloon Studios press kit](https://www.botanymanor.com/presskit),
    the first-person cultivation and documented-environment structure.
- Secondary sources:
  - **S1** [TrueAchievements Xbox Chapter 1 walkthrough](https://www.trueachievements.com/game/Botany-Manor/walkthrough/3),
    controller-supported clue assignment, planting and bloom.
  - **S2** [Destructoid Windmill Wort guide](https://www.destructoid.com/how-to-grow-the-windmill-wort-in-botany-manor/),
    illustrated intercept of Sicily and volcanic flowers, pot
    steps, separate heater and vent.
  - **S3** [KeenGamer Chapter 1 guide](https://www.keengamer.com/articles/guides/botany-manor-chapter-1-guide/),
    complete illustrated progression from clues to smog clearing,
    recorded bloom and usable exit.
  - **S4** [TrueAchievements Xbox walkthrough overview](https://www.trueachievements.com/game/Botany-Manor/walkthrough/1),
    completion can proceed without collecting every clue.
  - **S5** [GamesRadar+ review](https://www.gamesradar.com/botany-manor-is-a-beautiful-puzzle-game-about-making-flowers-bloom-in-the-most-unexpected-ways-possible/),
    the confirmed clue group locks independently of preparation
    and can be left incomplete during play.
- Claim IDs: BTM-001–BTM-005.

## Mechanical decomposition

### Action Genes

- `ACT-089`: take the addressed Windmill Wort seed packet,
  making the species available in the station's seed inventory.
- `ACT-213`: select the seed for the prepared pot and apply
  water to its growing state.
- `ACT-087`: transfer the sprouted pot to the designated
  saucer at the heat outlet.
- `ACT-049`: interact with the boiler control to change
  the selected temperature and open the separate heat vent.
- `ACT-1105`: assign one already discovered document to
  an evidence slot of the named plant record.
- Claim IDs: BTM-002–BTM-005.

### System Behaviour Genes

- `SYS-2383`: commit the plant's complete correct evidence set
  into its page, with no separate temperature input to the book.
- `SYS-2384`: retain staged pot preparation, germinate after
  watering and accept a matching delivered environment for bloom.
  For this plant the distinct second stage is opening the vent
  with the sprouted pot placed there and the boiler set to 60 °C.
- `SYS-112`: successful bloom clears the linked smog state and
  makes the authored conservatory exit available.
- Claim IDs: BTM-003–BTM-005.

### Constraint Genes

- Soil, seed, watering, spot and thermal setting are parameters
  of preparation and bloom. No separate constraint gene is
  claimed for the Herbarium's optional clue set.

### Information Genes

- `INF-809`: identify one row selector in the postcard and
  a column selector on the plant poster. Cross-reference both
  in the chart to infer the numeric heat setting.
- Claim IDs: BTM-002.

### Objective Genes

- `OBJ-455`: cultivate the named sprout until it visibly
  flowers and its immediate area changes so the route can continue.
- Claim IDs: BTM-004, BTM-005.

### Time Genes

- `TIM-002`: the player can pause between inspection,
  setup, transfer and actuation. The plant's bloom follows an
  accepted action sequence without a crop-day wait.
- Claim IDs: BTM-002–BTM-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The conservatory contains three separate pieces of evidence | Read the postcard and flower poster, then use the Sicily and volcanic entries in the chart | The target setting is 60 °C. Reading the facts leaves the growing conditions unchanged | BTM-002 |
| The clues have been inspected and are available in the book | Assign them to the Windmill Wort page | The correct complete set is inked in. The plant still needs its physical setup | BTM-003 |
| The station has a pot and the packet can be collected | Take the seeds. Add soil, choose the seed and water it | A visible Windmill Wort sprout appears in the pot | BTM-004 |
| The sprout can be carried and the boiler can be set | Put the pot on the saucer at the vent and set the separate boiler to 60 °C | The pot is in position and the selected heat is ready for delivery | BTM-004, BTM-005 |
| The prepared pot is in front of the vent at the matched setting | Open the vent | The plant blossoms, its illustration fills in, the smog clears and the conservatory exit becomes available | BTM-005 |

## Strategic and experiential structure

The clue set answers what condition to try. Its check
gives confidence that the documents belong to the plant.
The physical puzzle translates that inferred number into
a boiler setting and a separate airflow action. A watered
sprout can be transferred before turning the dial, but heat
must actually reach the pot. The bloom visibly changes the
room and settles the local objective.

## Replay and variation

On the Xbox release reach the conservatory with the
Herbarium. Compare the book after assigning the three
clues, the pot after watering, the relocation and dial
setting before opening the vent, and the bloom and cleared
room after actuation. Keep a separate record of those
checkpoints. A follow-up run can leave the clues unassigned
and compare the same physical setup. No independent
baseline or incorrect-temperature run was performed here.

## Adjacent systems and history

The outside route includes a separate Gatehouse key.
Later plant pages draw on a larger shared pool of documents
and different sources of light, weather and other conditions.
The regional thermal lookup here is local to this first
plant rather than a universal cultivation formula.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-049, ACT-087, ACT-089, ACT-213, ACT-1105 | Use controls, transfer a pot, collect seeds, plant and water, and assign clues |
| System Behaviour | SYS-112, SYS-2383, SYS-2384 | Clear the next gate on bloom, confirm the evidence set and resolve physical growth |
| Constraint | None | Treat exact heat and placement as bloom parameters |
| Information | INF-809 | Combine the region, class and lookup chart |
| Objective | OBJ-455 | Flower the named plant and obtain the local environmental change |
| Time | TIM-002 | Self-paced preparation and testing |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `949` (`GAME-0001`–`GAME-0949`).
- Exact genome matches: none.
- Tied near matches: `GAME-0948` — The House of Da Vinci 3 (`4 / 15 = 0.266667`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [The House of Da Vinci 3 (GAME-0948)](../s-z/the-house-of-da-vinci-3.md) | ACT-087, ACT-089, SYS-112, TIM-002 | Both pick up a part, place it at an addressed fixture and obtain an environmental consequence after self-paced preparation. Da Vinci changes the rail at the press and restores the original device to release two parts. Botany Manor derives a heat setting from separate clues, germinates a seed and opens a vent to bloom the potted plant and clear the room. | Near, `0.266667`. |

## Taxonomy impact

- Add `ACT-1105`, `SYS-2383`, `SYS-2384`, `INF-809` and `OBJ-455`.
- Reuse six existing genes and preserve prior records. See
  [Taxonomy Change 686](../../../research/taxonomy-changes/TAXONOMY_CHANGE_686.md).

## Negative results

- `SYS-1162` advances crops on eligible watered days.
  The scoped bloom follows the delivered environment rather
  than a day-dependent crop cycle.
- `INF-802` looks up one field through one named reference.
  The temperature here requires two independent selectors.
- The correct clue set confirms relevant research. The cue and
  the environmental activation are different game state changes.
- No verified combination is a proper subset of the signature.

## Delta summary

Interpret and assign the clues for the plant separately from
preparing a living sprout and applying the inferred heat.
The flower changes both the rendered record and the world.

## New facts

- [Confirmed | Corroborated | High] A region and plant class
  jointly specify the temperature (BTM-002).
- [Confirmed | Corroborated | High] Water produces the sprout.
  Placement and delivered heat produce the bloom and room
  change (BTM-004, BTM-005).

## New genes

- [Observation | Corroborated | High] Isolated separate
  clue placement and validation, a two-selector lookup,
  configured growth and bloom-gated local progression.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_686`
  records five new boundaries and six reuses.

## New questions

- Does the Xbox build allow the initial journal prompt to be
  dismissed without assigning any discovered clue?
- What feedback and reset behaviour follow opening the vent with
  the correct pot and a nonmatching boiler setting?
