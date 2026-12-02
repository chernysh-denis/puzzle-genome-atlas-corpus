---
game_id: GAME-0822
slug: wanderstop
game_title: Wanderstop
analysis_status: reviewed
reviewed: 2026-12-02
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-089
    - ACT-091
    - ACT-213
    - ACT-232
    - ACT-410
  system:
    - SYS-1344
    - SYS-2187
    - SYS-2188
    - SYS-2189
    - SYS-2190
    - SYS-2191
    - SYS-2192
  constraint:
    - CON-932
  information:
    - INF-288
    - INF-710
  objective:
    - OBJ-403
  time: []
---

# Game: Wanderstop

Comparison uses the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Seed colours, ingredient names and the station labels are parameters of this route.

## Analysis scope

- Version / ruleset: the original commercial digital PlayStation 5 base game,
  released 11 March 2025, English, North American listing
  `UP2470-PPSA24028_00-WANDERSTOPSIEA00`. Examine the first Chapter 1
  tea lesson for Boro. The launch-day PS5 Pro witness does not expose
  the installed patch number.
- Structured analysis target: PLAT-PLAYSTATION-5 in
  `knowledge/platforms/games.json`. PlayStation lists this digital product.
  Ivy Road confirms the release date and the ingredient-to-drink loop.
- Entry: after the opening return to the shop, speak to Boro in the
  maintenance room when he teaches collection of tea leaves. The basket
  and drying trays are available, the fruit for the lesson has yet to be
  grown, and no finished tea for this request is held.
- Primary decision loop: collect leaves into the basket and set them out to
  dry while preparing the ingredient. Form and water the seed-producing
  small hybrid, then use blue seeds in the large-hybrid pattern. Water its
  egg to grow the plant and water the grown plant to produce Chip Chip.
  Gather the fruit and a dried Tea Ball. Move between the machine's
  controls to fill, heat, transfer, infuse and dispense. Pick up the
  served cup, choose to hand it to Boro and check his response.
- Exit: the first affirmative handoff is accepted by Boro and the invitation
  to have tea begins. Stop before the seated scene and before taking
  customer orders.
- Included: local movement, item pickup and inventory, leaf collection and
  drying, seed geometry and blue output, watering and harvest, diagrams
  and manual, controlled heating, chamber transfers and infusion, cup
  placement and dispensing, and the named teaching handoff.
- Excluded: opening forest scenes, optional dialogue tone, later patrons
  and seed colours, coffee, cup washing, raising or changing fruit stock
  outside the lesson, and arbitrary wrong-recipe behaviour. No
  exact fill amounts, drying duration, pollen lifetime, temperature
  numbers or patch parity are inferred.
- Potential scoped modules: a later order with substitute or ambiguous
  ingredients, a wash-and-reuse loop, or a different coloured hybrid.
- Direct-play status: no own PlayStation 5 session or patch inspection.
  Launch-day PS5 Pro footage was sampled silently in the background,
  including the visible instructions and accepted handoff. The creator's
  documentation establishes release and core loop. Written play reports
  corroborate the preparation path. Native input timing, exact thresholds
  and cross-platform parity were not tested.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `WS-001` | The English-accessible commercial PS5 game shipped digitally on 11 March 2025. Grow, harvest, mix and serve comprise its documented tea loop. | Observation | Corroborated | High | P1, P2 and W1 launch-day capture. Patch not disclosed by the capture. |
| `WS-002` | The held tea-leaf basket scoops leaves from shrubs. Unloading it into a drying tray starts a visible wait. The leaves clump into a collectable Tea Ball while the player can go gardening. | Observation | Corroborated | High | W1 13:40–14:55 and 27:20–27:51, S1 and S2. Exact time and scoop count unmeasured. |
| `WS-003` | Nearby placed seed positions determine a valid hybrid formation. Three blue positions in a straight line make the demonstrated small egg. One central blue position with three outer blue positions in the illustrated triangular formation makes a large egg. | Observation | Corroborated | High | W1 15:50–16:40 and 18:30–19:30, S1. The two patterns and output classes are shown. Other offsets are untested. |
| `WS-004` | A local spigot fills the watering can. Watering a formed egg grows its corresponding hybrid. Watering that plant separately yields blue seeds for the small hybrid or Chip Chip for the large one, which must then be picked. | Observation | Corroborated | High | W1 16:40–18:10 and 19:20–19:51, S1. No exact water capacity or third harvest claim. |
| `WS-005` | Boro presents illustrated seed arrangements and grants the Field Guide. It shows the brewing apparatus stages so the player can revisit instructions in game. | Observation | Direct | High | W1 16:00, 18:40–19:10, 19:50–20:10, 24:30–24:53 and 30:39. |
| `WS-006` | The movable ladder reaches different controls. The top rope supplies water, repeated bellow inputs regulate visible heat until boiling, and a separate valve releases water into the infuser. | Observation | Corroborated | High | W1 24:39–26:49, S2 and S3. No numeric boil threshold or overshoot consequence asserted. |
| `WS-007` | A Tea Ball and Chip Chip are added to the infuser during the same retained batch. The infused liquid visibly changes colour and a separate control sends it to the lower Pouramid. The dispenser rope fills a placed cup. | Observation | Corroborated | High | W1 26:39–28:56 and 31:22–31:45, S2 and S3. No minimum measurement, precise infusion interval or perfect-pour requirement. |
| `WS-008` | An earlier conversation with Boro leaves the lesson in its in-progress dialogue. Carrying the filled cup later and choosing to offer it produces explicit acceptance and the invitation that follows. | Observation | Direct | High | W1 28:55–29:45, 30:50–31:12 and 31:30–32:02. Reason for earlier dialogue and rejection of alternative flavours unverified. |

## Basic data

- Release / origin: Ivy Road, published by Annapurna Interactive.
- Puzzle family: FAM-017, ordered dependency sequencing. The ingredient has to
  be grown and harvested, prepared water and ingredient become an infusion,
  and that infusion becomes a transportable serving for the waiting teacher.
- P1: [North American PlayStation product](https://store.playstation.com/en-us/product/UP2470-PPSA24028_00-WANDERSTOPSIEA00).
  Supplies the exact commercial digital target and release date.
- P2: [Ivy Road's PlayStation launch announcement](https://blog.playstation.com/?p=399064)
  and the [creator press kit](https://www.wanderstopgame.com/press-kit).
  Establish the designed loop and its PS5 release.
- W1: [Rubhen925's launch-day PS5 Pro playthrough](https://www.youtube.com/watch?v=17EpS12Yens&t=817s).
  Visible scene evidence from about 13:37 through 32:02, independent of
  the publisher descriptions. Silent frame review only.
- S1: [Neoseeker's first-chapter play guide](https://www.neoseeker.com/wanderstop/Introduction).
  Supports the blue hybrid forms, separate watering steps and first lesson.
  Its mouse shorthand is not used as PlayStation input evidence.
- S2: [Neoseeker's brewing play guide](https://www.neoseeker.com/wanderstop/Making_Tea).
  Supports tray preparation, machine sequence and vessel transfer.
- S3: [Witch's Review Corner PS5 play report](https://witchsreviewcorner.com/2025/03/19/wanderstop-review-ps5/).
  Independently describes the displayed heat band, separate infuser and controlled cup pour.
- Claim IDs: `WS-001`–`WS-008`.

## Mechanical decomposition

### Action Genes

- `ACT-008` moves Alta between shop, beds, spigot and Boro. Ladder position
  additionally selects which machine control can be reached. `WS-002`–`WS-007`.
- `ACT-089` takes tools, a dried Tea Ball and a loose cup into carried state.
  `WS-002`, `WS-007`.
- `ACT-091` hands Boro the specific serving Alta is holding. `WS-008`.
- `ACT-213` commits seeds to local plots and waters and harvests the crop.
  `WS-003`, `WS-004`.
- `ACT-232` selects the explicit offer during the teaching dialogue.
  Its confirmation applies to the held cup and advances the lesson. `WS-008`.
- `ACT-410` operates a single addressed recipe control or adds an ingredient
  to the retained batch. Heat, transfer and dispense are individual
  interventions. `WS-006`, `WS-007`.

### System Behaviour Genes

- `SYS-1344` refills the carried watering can when used at the local source.
  `WS-004`.
- `SYS-2187` replaces an eligible arrangement of the basic plants with a
  hybrid egg of the corresponding class. Placing the seeds starts no
  watering stage by itself. `WS-003`.
- `SYS-2188` changes egg to plant on one watering and produces collectable
  output on a later watering of the grown plant. `WS-004`.
- `SYS-2189` dries deposited leaves into a collectable dose in the fixed
  tray during other activity. `WS-002`.
- `SYS-2190` accumulates heat under repeated bellows operation and reaches
  a visibly boiled water state during the lesson. `WS-006`.
- `SYS-2191` routes the batch between physically separate chambers by
  their controls and dispenses a portion into a positioned cup.
  `WS-006`, `WS-007`.
- `SYS-2192` incorporates the deposited Tea Ball and flavoring into the
  retained liquid. The resulting named drink can be carried away in a
  separate vessel. `WS-007`, `WS-008`.

### Constraint Genes

- `CON-932` qualifies the living seed pattern before a hybrid can form.
  The line yields a seed-producing class; the illustrated central and
  outer positions yield the fruit-producing class when planted with
  the matching seed type. `WS-003`.

### Information Genes

- `INF-288` shows which apparatus control, liquid stage and visible handling
  cue apply to the current manual operation. `WS-005`–`WS-007`.
- `INF-710` discloses both the seed-producing and fruit-producing patterns
  on the diagram and in the resulting reference, ahead of placement.
  `WS-003`, `WS-005`.

### Objective Genes

- `OBJ-403` settles the first named tea lesson on accepted handoff of a
  completed serving. The evidenced acknowledgement follows the later handoff rather
  than the earlier brewing and in-progress dialogue. `WS-007`, `WS-008`.

### Time Genes

- Drying proceeds during other activity and the player regulates heat
  during brewing. Those local clocks are part of their respective
  system genes. No independent order deadline or shared turn
  clock is established. `WS-002`, `WS-006`, `WS-008`.

## Reproducible transitions

| Before | Action | Observed resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Empty basket and reachable leaf bush | Scoop leaves and deposit them in a drying tray | Leaves sit in the tray beside a clock. The dried ball is collectable after the garden work. | A prepared base can advance without the player at the tray. | `WS-002` |
| One blue basic plant in the teaching patch | Plant the other two blue positions in a line | The line forms a small egg. | Placement selects a spatial recipe. | `WS-003` |
| Small egg, then grown small hybrid | Refill the can, water the egg, then water the grown plant | The first operation grows the plant and the next gives eligible blue seeds to pick. | Growth and output are separate state changes. | `WS-004` |
| Four blue seeds, unused nearby positions | Place the centre and three outer positions as instructed | A large egg forms. First water grows the large hybrid, second water yields Chip Chip. | A second geometry changes the type of ingredient available for brewing. | `WS-003`, `WS-004` |
| Empty heating vessel, prepared inputs available | Pull the water rope, pump the bellows and operate the next valve after boiling | The upper vessel fills and shows heat and bubbling. The separate command moves water to the infuser. | Visible batch state and chosen actuator matter independently. | `WS-006` |
| Water in the infuser | Add the Tea Ball and Chip Chip, then operate transfer | The liquid turns green and is sent to the Pouramid. | Ingredients become a named batch before serving. | `WS-007` |
| Batch in the Pouramid, serving still absent | Place a cup, pull dispenser rope, collect the filled cup and offer it to Boro | Boro acknowledges the tea and invites Alta to join him. | Brewing progress alone is insufficient for handoff. | `WS-007`, `WS-008` |

## Strategic and experiential structure

Leaves can dry while the garden chain advances. The small layout pays
forward into the larger layout by yielding more blue seeds, and the
large hybrid's harvested fruit changes the infusion. During brewing,
ladder position, displayed heat and the occupied chamber determine the
next operation. The player controls the dispenser separately and needs
the prepared drink in hand for the final exchange. `WS-002`–`WS-008`.

## Replay and variation

Reproduce the taught blue patterns and use the machine controls in the
shown sequence. Boro offers further guidance and the Field Guide can be
read again after reaching the machine. The capture includes returning
to the controls after an in-progress conversation before the final
accepted cup. The exact alternate recipes recognised in this lesson,
temperature tolerance, and cup reuse are outside this record.

## Normalised genome

| Type | Gene IDs |
| --- | --- |
| Action | `ACT-008`, `ACT-089`, `ACT-091`, `ACT-213`, `ACT-232`, `ACT-410` |
| System behaviour | `SYS-1344`, `SYS-2187`, `SYS-2188`, `SYS-2189`, `SYS-2190`, `SYS-2191`, `SYS-2192` |
| Constraint | `CON-932` |
| Information | `INF-288`, `INF-710` |
| Objective | `OBJ-403` |
| Time | None |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `821` (`GAME-0001`–`GAME-0821`).
- Exact genome matches: none.
- Tied near matches: `GAME-0405` — Fable II (`4 / 29 = 0.137931`).
- Supported combination subsets: none.
- Scan date: 2026-12-02.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0405` — Fable II | `ACT-008`, `ACT-089`, `ACT-091` and `ACT-232`: local traversal, collecting objects, delivering to an addressed requester and committing an offered response. | The Bowerstone Old Town packet in Fable II turns recovered warrants over to a chosen recipient and preserves that authored consequence. Wanderstop grows and processes the ingredients for a specified drink and ends on its serving acceptance. | Near, `0.137931` |

## Taxonomy impact

[Taxonomy Change 562](../../../research/taxonomy-changes/TAXONOMY_CHANGE_562.md)
separates spatial eligibility, plant replacement, staged watering, drying,
heating, chamber transfer, recipe identity, instructions and accepted service.
Eight active definitions are reused.

## Adjacent systems and history

The full game gives later visitors their own ingredient or flavor requests.
The observed lesson already contains both the ingredient-producing garden
and the manual tea machine. It ends before the subsequent customer,
personal reminiscence or cleaning loops begin. `WS-001`, `WS-008`.

## Delta summary

## New facts

- [Observation | Corroborated | High] Distinct spatial layouts yield seed
  and fruit hybrids. One watering grows the egg, a later watering makes
  the relevant output available for manual harvest.
- [Observation | Corroborated | High] The first order joins independently
  dried leaves to harvested Chip Chip via staged transfers, visible
  steeping, a separate cup pour and accepted handoff.

## New genes

- `CON-932`, `INF-710`, `OBJ-403`, `SYS-2187`, `SYS-2188`, `SYS-2189`,
  `SYS-2190`, `SYS-2191`, `SYS-2192`.

## New combinations

- None.

## Taxonomy changes

- [Taxonomy Change 562](../../../research/taxonomy-changes/TAXONOMY_CHANGE_562.md).

## Negative results

- [Observation | Direct | High] Reaching the dispenser does not on its
  own complete the request. The witnessed finish occurs with a cup
  carried to Boro and offered in dialogue.
- [Observation | Corroborated | High] The watering result is specific to
  the plant's current stage. This evidence does not establish a seasonal
  clock or arbitrary repeated harvest.

## Follow-up

- Close [Selection 074](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_074.md)
  and the local 822-game horizon.
