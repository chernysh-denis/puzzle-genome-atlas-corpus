---
game_id: GAME-0904
slug: dark-cloud-2
game_title: Dark Cloud 2
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-070
    - ACT-123
    - ACT-341
  system:
    - SYS-353
    - SYS-2318
  constraint:
    - CON-297
    - CON-964
  information:
    - INF-778
  objective:
    - OBJ-439
  time: []
---

# Game: Dark Cloud 2 — from the first Geostone to Sindain's Forest Lake

Use the canonical [vocabulary and signature rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Read the stone in Sindain to learn how to make river sections and
what the settlement needs. Manufacture the sections, then place
enough of them on the field to complete the lake checkpoint.

## Analysis scope

- Version / ruleset: English North American commercial PlayStation 2
  release, disc family SCUS-97213, 2003. Chapter 2 single-player
  campaign. The recording does not identify the precise disc pressing
  or execution hardware.
- Structured analysis target: `PLAT-PLAYSTATION-2`, North American
  retail edition marketed as Dark Cloud 2.
- Primary decision loop: collect and return with the first Geostone.
  Read its data in Carpenterion. Consult the unlocked River recipe
  and the Analysis requirement. Spend Water Elements to make
  sections, commit them within the available field and Polyn budget,
  and check the recorded outcome.
- Entry and exit: start within reach of the first Geostone on Rainbow
  Butterfly Wood's `This is a Geostone?` floor after access to the
  floor and Carpenterion is available. End in Sindain's Analysis
  panel when the river placement requirement and Forest Lake
  checkpoint are marked complete. The river stock and the checker
  together delimit the research unit.
- Included: walking to the stone and collecting it, returning with
  the carried data, opening the settlement editor to process it,
  revealing a recipe and an objective, material-backed crafting,
  a separately placeable stock, the field budget, river placement
  and recorded completion.
- Excluded: the floor's combat, loot farming, medals, earlier story
  gates, finding additional Geostones, creating other recipes,
  recruitment, residence and culture requirements, full Sindain
  restoration, entering the future to inspect rewards, later
  chapters, retention after reloading and rerelease rules.
- Potential scoped modules: remove one of exactly 15 placed sections
  and inspect the result. Compare disconnected placements with a
  joined run. Test the projected future with only this checkpoint
  and no further conditions met.
- Direct-play status: no independent PlayStation 2 session.
  Inspected silent frames from an attributed English PS2
  recording of the stone and download and a separate English
  recording of the river placement. These are compatible
  observations, without a claim that one save spans both sources.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| DC2-001 | SCEA's 2003 release announcement identifies Dark Cloud 2 as a PlayStation 2 product. The North American disc family is SCUS-97213. | Confirmed | Corroborated | High | P1, P2, R1 |
| DC2-002 | The first accessible stone for this restoration is on the `This is a Geostone?` floor. Approach and collect it as a named resource. The recording distinguishes it from the ordinary chest immediately before it. | Observation | Corroborated | High | W1 03:17:58–03:18:12, S1, S2 |
| DC2-003 | On the first return with the stone, use Carpenterion in Sindain. Downloading the stone unlocks River and discloses the Forest Lake requirement. The disclosure message and subsequent check of a built field are separate states. | Observation | Corroborated | High | P2, W1 03:23:16–03:24:05, W2 01:00–01:16, S1 |
| DC2-004 | The River recipe uses one Water Element per section. The Make menu accepts a quantity and puts the pieces in separately placeable stock. The Geostone supplies knowledge for this step. Conda's materials can supply the Water Elements on the documented introductory route. | Observation | Corroborated | High | P2, S1, S2, S3 |
| DC2-005 | The player selects an available section and chooses its compatible footprint in the field. Placement consumes one made part and uses field capacity. A River costs 40 Polyn. W2 records 3,620 remaining before the river and 3,020 afterward. | Observation | Corroborated | High | W1 03:24:12–03:24:24, W2 01:20–02:05, S1, S3 |
| DC2-006 | Analysis reports the threshold of 15 placed River parts. In W2, the disclosed checkpoint is unlit at 0% before placing, then the river subcondition and Forest Lake are lit at 10% with the sections placed. | Observation | Corroborated | High | W2 01:00–01:16 and 02:00–02:16, S1, S3 |
| DC2-007 | The player can vary the river layout and chain segments on adjacent placements. The source documents successful joined arrangements. The scoped trace does not isolate the effect of a gap or removing an already counted section. | Observation | Corroborated | High | W2 01:30–01:58, S1, S3 |

## Basic data

- Release / origin: Level-5 developed the game. Sony Computer
  Entertainment America published the 2003 North American PS2
  disc. The Japanese title is Dark Chronicle.
- Platform: `PLAT-PLAYSTATION-2`, SCUS-97213.
- Mechanical family: `FAM-013`, inventory and fixture dependencies.
- Primary sources:
  - **P1** [Sony's North American PS2 release announcement](https://sony.mediaroom.com/2003-02-21-Dark-Cloud-2-Delivers-Unique-and-Refreshing-Gameplay-to-Role-Playing-Game-Genre),
    dated February 21, 2003, for the original title, platform,
    release year and Georama feature.
  - **P2** [Original PS2 instruction booklet scan](https://www.gamingalexandria.com/ps2/Dark%20Cloud%202/Dark%20Cloud%202%20-%20Manual.pdf#page=11),
    Georama System and Dungeons sections, for the area editor,
    source of plans, required materials and dungeon interactions.
  - **R1** [North American disc catalogue](https://psxdatacenter.com/psx2/games2/SCUS-97213.html),
    for the disc identifier and product evidence.
- Secondary sources:
  - **W1** [GameWalk Tutor's attributed English PS2 longplay](https://www.youtube.com/watch?v=Xn7ZsLtSHpw&t=11884s),
    for collecting a Geostone and the Sindain download and tutorial
    around 03:23–03:24. No raw input or original-disc fingerprint.
  - **W2** [Zak187's Sindain build recording](https://www.youtube.com/watch?v=WdVHB-I8mwk&t=59s),
    for the visible checklist before and after placement and the
    field change. The recorded host and pressing are unspecified.
  - **S1** [2004 PlayStation 2 Chapter 2 walkthrough](https://www.cheatcodes.com/guide/dark-cloud-2-chapter-2-dark-cloud-2-ps2-50025/),
    for the first return, Make and Place commands, and a
    successful field with the Forest Lake checkpoint.
  - **S2** [Contemporary PS2 walkthrough by Scott Ong](https://www.supercheats.com/playstation2/walkthroughs/darkcloud2-walkthrough01.txt),
    Chapter 2 and the Sindain part list, for floor identification,
    the first Geostone, the Water Element recipe and separate placement.
  - **S3** [PS2 Georama guide by Bahamut4ever](https://gamefaqs.gamespot.com/ps2/561438-dark-cloud-2/faqs/53845),
    for the exact River material and the 15-part requirement.
- Claim IDs: DC2-001–DC2-007.

## Mechanical decomposition

### Action Genes

- `ACT-008`: directly approach the visible resource in Rainbow
  Butterfly Wood. The route in the capture bends between trees.
- `ACT-341`: collect the addressed Geostone and later open the
  local editor for its download. The stone is its own world object.
- `ACT-123`: use the known River recipe under Make, choose
  the quantity and commit the conversion.
- `ACT-070`: choose an available section from finite Placeable
  stock. Indicate a compatible location in the bounded field and
  confirm the whole footprint of one piece. Orientation is an
  available placement control and need not change the shape of
  a symmetric single section.
- Claim IDs: DC2-002–DC2-005 and DC2-007.

### System Behaviour Genes

- `SYS-353`: the Carpenterion recipe consumes retained Water
  Elements and creates independently held River sections.
  The stock is the settlement editor's Placeable list.
- `SYS-2318`: carry a district's unread design packet to its
  editor. A download grants the recipe and discloses the related
  future checkpoint before the field is evaluated.
- Claim IDs: DC2-003 and DC2-004.

### Constraint Genes

- `CON-297`: the recipe must be available in Carpenterion and
  the selected quantity must have matching materials.
- `CON-964`: a committed part must come from the prepared
  stock, occupy a compatible vacant footprint and fit inside the
  field's Polyn budget. Learning or making a part does not use
  its occupied field capacity.
- Claim IDs: DC2-003–DC2-005.

### Information Genes

- `INF-778`: Analysis differentiates recorded requirements
  from hidden ones and displayed objectives from satisfied ones.
  The checklist and percentage reflect current eligible field
  content, regardless of the number of unplaced parts.
- Claim IDs: DC2-003, DC2-005 and DC2-006.

### Objective Genes

- `OBJ-439`: reach the required count of the designated
  part on the actual settlement field. The checkpoint and
  completion total update when that built state qualifies.
- Claim IDs: DC2-005 and DC2-006.

### Time Genes

- No standalone Time gene. This scope ends in the present-day
  ledger. The sequence has no task countdown or timing grade.

## Reproducible transitions

| Before | Action or event | Resolved state | Claims |
| --- | --- | --- | --- |
| Stone ahead on the accessible forest floor | Approach and collect the stone | The game acknowledges one Geostone. Its contents are pending | DC2-002 |
| First stone collected, Carpenterion available in Sindain | Return and enter the editor with Select | Its download reveals plans including River and the Forest Lake checkpoint | DC2-003 |
| Recipe visible with enough Water Elements | Choose River under Make and confirm the desired number | Each Water Element produces one piece in Placeable stock. The field has not changed | DC2-004 |
| Made pieces remain, compatible field positions and Polyn are available | Select each section from Place and commit it to the field | Sections occupy the field. The stock and Polyn decrease. Adjacent sections form the witnessed run | DC2-005, DC2-007 |
| At least 15 eligible sections are on the field | Inspect Analysis | The river subcondition and Forest Lake checkpoint are lit. W2 shows 10% local completion | DC2-006 |

The count and budget describe the documented state. No failed
placement or earlier reveal without collecting the stone was
independently exercised.

## Strategic and experiential structure

The first decision concerns information: recover the recorded plan
and read the condition that a later layout can satisfy. The resource
calculus then separates ingredients, made pieces and committed field
capacity. With 15 pieces on the field, the objective can contribute
its own completion share while other checkpoints remain unresolved.

## Replay and variation

- Route across the unlocked forest floor by its actual corridors.
  The named resource and floor identify the fixture better than
  a fixed route through a sampled map.
- Decode the stone before planning the number of River pieces.
  If materials are missing, replenish them before using Make.
- Devote 600 Polyn to the 15-piece placement. Check the field
  and Analysis separately. A later test can compare layouts and
  removal behaviour without involving other settlement objectives.

## Adjacent systems and history

The earlier Dark Cloud supplies actual recovered structures and
components for surface assembly. Chapter 2 here operates on decoded
knowledge and fabricated pieces. The settlement work can change the
future, but this unit ends at a single recorded requirement in the
present-day build view.

## Normalised genome

| Type | Active gene IDs | Candidate genes or parameters |
| --- | --- | --- |
| Action | ACT-008, ACT-070, ACT-123, ACT-341 | Approach, place one stocked piece, make the known part, collect the authored resource |
| System Behaviour | SYS-353, SYS-2318 | Station conversion and decoding two kinds of settlement knowledge |
| Constraint | CON-297, CON-964 | Ingredients and station availability, then legal footprint and field budget |
| Information | INF-778 | Disclosed checkpoint and assessed completion |
| Objective | OBJ-439 | Satisfy a typed placement count |
| Time | None | No independent temporal gate |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `903` (`GAME-0001`–`GAME-0903`).
- Exact genome matches: none.
- Tied near matches: `GAME-0518` — Pokémon Pokopia (`5 / 28 = 0.178571`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Pokémon Pokopia (GAME-0518)](../m-r/pokemon-pokopia.md) | ACT-008, ACT-123, ACT-341, CON-297, SYS-353 | Both traces combine direct exploration, contextual world actions and material-backed fabrication. Pokopia assembles a local service and checks its compatible helper. Dark Cloud 2 decodes a settlement recipe and checkpoint, then evaluates how many made sections occupy the field. | Near, `0.178571`. |

## Taxonomy impact

Reuse six genes. Add separate records for the stone's download,
the budgeted placement gate, the revealed checkpoint panel and
the objective's placed-part count.

## Negative results

- `SYS-1830` describes opening an enclosure to obtain actual
  retained settlement stock. The Geostone instead carries data.
- `OBJ-338` requires the recovered part to go into one named
  settlement structure. This lake requirement counts fabricated
  pieces placed on the field.
- `CON-297` applies to making the River components. It does
  not alone express the occupied Polyn budget of placement.
- The first download's disclosure message does not settle the
  newly readable condition. Manufacturing 15 unplaced pieces
  alone does not meet the documented placement requirement.

## Delta summary

Added a North American PS2 settlement loop that links one
recoverable source of knowledge to a verified placement requirement.

## New facts

- [Observation | Corroborated | High] The returned Geostone
  unlocks a recipe and reveals a separate checkpoint (DC2-002–DC2-004).
- [Observation | Corroborated | High] The lake checkpoint credits
  15 placed River pieces. W2 shows the 10% result (DC2-005–DC2-006).

## New genes

- [Observation | Corroborated | High] SYS-2318, CON-964,
  INF-778 and OBJ-439.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 642](../../../research/taxonomy-changes/TAXONOMY_CHANGE_642.md).

## New questions

- Does removing one section from a just-satisfied layout
  clear both checkpoint markers immediately?
- What happens if the same 15 sections are committed with gaps
  in otherwise eligible empty positions?

## Next recommended game

- [Hypothesis | Limited | Medium] The Banished Vault for Windows.
- Optimisation criterion: follow a bounded resource journey
  where the cost of transport shapes the accepted arrival.
- Expected information gain: separate launch fuel, reachability,
  local extraction and the resulting stock.
- Backlog impact: continue Selection 084 without reordering.

## Why this game

- [Hypothesis | Limited | Medium] A lake checkpoint reveals
  the difference between obtaining plans, making a stock and
  changing the actual settlement state.
