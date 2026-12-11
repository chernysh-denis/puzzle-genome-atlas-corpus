---
game_id: GAME-0966
slug: rustys-retirement
game_title: "Rusty's Retirement"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-139
    - ACT-213
  system:
    - SYS-046
    - SYS-2415
    - SYS-2416
  constraint: []
  information:
    - INF-131
  objective: []
  time:
    - TIM-003
---

# Game: Rusty's Retirement — Water a mixed plot and make the first biofuel

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
A Water Bot can handle the watering jobs within reach of its station.
The player still chooses what to sow. The starter converter runs
when Rusty supplies three different harvested crops.

## Analysis scope

- Version / ruleset: the commercial Steam release for macOS from
  April 26, 2024, `PLAT-MACOS`. Use a fresh Open Range farm, normal
  speed with Focus Mode off, and base equipment. The release
  announcement fixes the version boundary. The exact installation
  build of the contemporary screenshot evidence is unavailable.
- Entry: start with the house, well, one 4×4 crop patch and a Biofuel
  Converter. The opening allowance of 400 spare parts and 8 biofuel
  is enough for the first Water Bot. Choose a legal nearby position
  whose service area includes the patch.
- Primary decision loop: sow wheat and radishes in the patch. Rusty
  completes the construction, and the Water Bot takes in-range
  watering jobs and refills at the well. Rusty remains able to water
  and is still responsible for harvesting and loading the converter
  in this setup. Harvest four wheat and four radishes to unlock
  leek. Sow leek and let it ripen while the other two harvested
  kinds are available. Wheat's zero fuel contribution does not
  prevent it from filling one slot.
- Exit: the starter converter completes the first mixed batch and
  credits biofuel. End before any optional fuel sale or expansion.
  This is an analysis landmark, not a win condition.
- Included: placing one watering station, selecting crops and
  paying seed costs, watering-dependent stages, cumulative wheat
  and radish harvests for leek, stock and spare-part credit at
  harvest, distinct-type slot eligibility, and delayed fuel output.
- Excluded: upgrade levels, precision timings of worker priorities
  and refill or recharge, automatic sowing, specialist harvest and
  carry bots, offline progression, exchange for parts, other farms,
  expansions and later update systems.
- Direct-play status: no independent macOS session. The store and
  launch announcement identify the commercial release. Contemporary
  illustrated guides, dated player documentation and later
  reverse-indexed game data corroborate the scoped rules. The
  illustrated guides do not identify their host OS.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| RRT-001 | Mister Morris Games released the full game on Steam on April 26, 2024, with macOS support. Open Range is the starter farm. | Confirmed | Corroborated | High | P1, P2, S1, S2 |
| RRT-002 | Starting fixtures include a well, crop patch and converter. The opening resources cover one Water Bot placed from the buildings menu. | Confirmed | Corroborated | High | S1, S3, S5, S8 |
| RRT-003 | Wheat and radish are available early. Four cumulative wheat harvests and four radish harvests unlock leek. Intermediate water requests must be serviced before growth can complete. Harvest provides a crop and spare parts. | Confirmed | Corroborated | High | P1, S4, S6 |
| RRT-004 | The Water Bot services crops needing water within range of its station. It refills at a well and uses biofuel for its separate recharge. Watering support does not automatically harvest or sow. | Confirmed | Corroborated | High | P1, S3, S5, S8 |
| RRT-005 | Rusty loads the converter from harvested stock. It begins processing only after three different types occupy its slots. Fuel output depends on the supplied crops. Wheat is an eligible type with zero fuel value. | Confirmed | Corroborated | High | P1, S1, S4, S6, S7 |

## Basic data

- Release / origin: Mister Morris Games, full April 26, 2024
  Steam release, macOS analysis target.
- Mechanical family: `FAM-008`, automation and spatial programming.
  Choose the station's footprint and what its service area can
  reach. Plan the crop mix so successive autonomous jobs can
  eventually feed the converter.
- Primary sources:
  - **P1** [Mister Morris Games' Steam product and rules description](https://store.steampowered.com/app/2666510/Rustys_Retirement/),
    release date, Mac system requirements, crop care, conversion
    and division of labour between bots.
  - **P2** [Developer launch announcement, preserved by SteamDB](https://steamdb.info/patchnotes/14185636/),
    commercial release on April 26 and the distinction between
    starter work and later autonomous planting.
- Secondary sources:
  - **S1** [Krista McCay's April 29 guide](https://progameguides.com/rustys-retirement/how-to-get-spare-parts-fast-in-rustys-retirement/),
    illustrated starter equipment, budget, building tab, Water
    Bot placement and the three-type batch readout.
  - **S2** [May 4 farm guide](https://progameguides.com/rustys-retirement/how-to-unlock-every-farm-in-rustys-retirement/),
    Open Range as the available starting farm.
  - **S3** [Lyssa Chatterton's early route](https://progameguides.com/rustys-retirement/things-to-do-first-in-rustys-retirement/),
    illustrated Water Bot in service and its station placement.
  - **S4** [May 4 route and crop unlock guide](https://www.superealm.com/rustys-retirement-beginners-guide-and-tips/),
    the starter seed choices, radish seed cost and leek's
    cumulative wheat-and-radish prerequisites.
  - **S5** [Water Bot data](https://gamepeek.wiki/rustys-retirement/bots/water-bot)
    and [May 2024 player discussion of coverage](https://steamcommunity.com/app/2666510/discussions/0/4355620586424565792/),
    in-range crop requirement, nearby well and recharge.
  - **S6** [Wheat data](https://gamepeek.wiki/rustys-retirement/crops/wheat),
    [leek data](https://gamepeek.wiki/rustys-retirement/crops/leek)
    and [crop storage table](https://rustys-retirement.fandom.com/wiki/Crops_Storage),
    stage gates, seed and harvest values, crop quantities and
    wheat's zero value in fuel production.
  - **S7** [Converter data](https://gamepeek.wiki/rustys-retirement/buildings/biofuel-converter)
    and [June 2024 account of wheat in the converter](https://steamcommunity.com/app/2666510/discussions/0/4411921426160920429/),
    three distinct slots, Rusty's loading and wheat's eligibility.
  - **S8** [Early IndieGlade guide](https://indieglade.com/rustys-retirement-beginners-guide-and-tips/),
    the white range preview before station placement and
    nearby well refilling. The sources differ on the fuel price
    of a Water Bot but agree the opening allowance covers one.
- Claim IDs: RRT-001–RRT-005.

## Mechanical decomposition

### Action Genes

- `ACT-139`: place the priced Water Bot station beside a starter
  patch so the worker can cover it once construction is complete.
- `ACT-213`: select an available seed type and sow a compatible
  crop tile. This player input is separate from the workers'
  automatic care and collection.
- Claim IDs: RRT-002–RRT-004.

### System Behaviour Genes

- `SYS-046`: a placed, built watering station commits a specialist
  to autonomous watering. It acquires jobs for in-range thirsty
  plants and can refill at the well. Rusty handles separate work.
- `SYS-2415`: crop growth runs in stages until the next watering
  requirement. A discrete watering clears that stop, allowing
  progress toward the next stage and eventual harvest.
- `SYS-2416`: the converter reserves slots for different crop types.
  When all distinct slots are occupied it processes the batch
  and credits the combined fuel value.
- Claim IDs: RRT-003–RRT-005.

### Information Genes

- `INF-131`: use the station preview to check where the bot can
  work before committing the structure. The position of the field
  relative to that preview is observable before construction.
- Claim IDs: RRT-002, RRT-004.

### Time Genes

- `TIM-003`: crop growth and eligible workers progress over live
  simulation time while the player seeds available tiles and
  plans the placement. A planted tile progresses toward its next
  water or harvest state without a turn advance.
- Claim IDs: RRT-002–RRT-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Fresh Open Range farm with buildable space near the patch | Select Water Bot in the buildings menu and commit a footprint that covers the patch | The station is queued. Rusty builds it and the specialist becomes available for watering | RRT-002, RRT-004 |
| Empty tillable cells beside the starter sprouts | Sow wheat and radish on separate cells | The plants occupy their cells and advance to their next watering or growth milestone | RRT-003 |
| A plant requests water within station reach | Let the bot acquire the job and apply water, with the well available for refills | This watering gate clears. Repeat for subsequent requests and wait for Rusty to harvest the ripe crop | RRT-003, RRT-004 |
| At least four wheat and four radishes have been harvested | Look up leek, sow it on a vacated cell and leave the crop under watering coverage | Leek is available and can join the harvest after its own watering and growth | RRT-003, RRT-004 |
| Wheat, radish and leek are harvested and the starter converter has empty slots | Leave the three types available for Rusty to load | The third distinct type starts processing. Once the batch is complete, the three supplied crops are consumed and the fuel balance rises | RRT-005 |

## Strategic and experiential structure

Station placement changes who can service a crop, while crop
selection changes what can feed the machine. One uniform wheat
crop provides spare parts but cannot fill the batch by itself.
Wheat contributes nothing to fuel yield, yet it can still qualify
as the third type when the other two slots are occupied. A
helper's operating footprint and the machine's diversity gate
therefore reward different decisions.

## Replay and variation

Keep a few slots for each ingredient instead of covering the
whole plot with the first species. Use the starter well so
refilling remains available. A thirsty plant outside the station
area is not a job for that Water Bot, but Rusty can still tend it.
Extending the field is unnecessary for this reproduction. Exact
task ordering and the order in which the three converter slots
fill are not part of the guarantee.

## Adjacent systems and history

Cabbage is another initial option. The wheat–radish–leek route
leaves it unplanted to isolate leek’s unlock and the first mixed
batch. Harvest directly credits spare parts. The converter separately
credits biofuel, which can be sold through another menu or used
for bot operations. Later automation adds other job types.
Neither route is part of the first mixed batch analysed here;
Focus Mode speed changes and later patch systems are also outside scope.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-139, ACT-213 | Place a service station and sow chosen seeds on available cells |
| System Behaviour | SYS-046, SYS-2415, SYS-2416 | Delegate watering, advance crops through water gates, and convert a mixed batch |
| Information | INF-131 | See station coverage while placing it |
| Time | TIM-003 | Crops and workers progress while placement and sowing are available |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `965` (`GAME-0001`–`GAME-0965`).
- Exact genome matches: none.
- Tied near matches: `GAME-0275` — Command & Conquer Remastered Collection (`3 / 19 = 0.157895`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Command & Conquer Remastered Collection (GAME-0275)](../a-f/command-and-conquer-remastered-collection.md) | ACT-139, INF-131, TIM-003 | Both preview and commit construction during a live simulation. Command & Conquer starts with finite mission credits and uses legal power and production footprints to field infantry against the hostile set. Rusty’s Retirement places a local care station to keep a crop patch growing. Its later production gate is a mix of harvested types. | Near, `0.157895`. |

## Taxonomy impact

- Add `SYS-2415` and `SYS-2416`. Reuse five existing genes.
  See [Taxonomy Change 702](../../../research/taxonomy-changes/TAXONOMY_CHANGE_702.md).
- Keep discrete crop watering gates separate from the machine's
  distinct-type readiness.
- No supported combination subset.

## Negative results

- A Water Bot's reach does not make its target eligible for
  autonomous sowing or harvesting.
- Three copies of one crop do not constitute a mixed batch.
- Harvest credit and converter output are separate events.
- The first batch does not finish the farm or require a sale.

## Delta summary

Cover the patch with a watering specialist and grow a varied
crop supply. After the third distinct type enters the converter,
a timed conversion yields fuel. A zero-value crop can still
satisfy slot eligibility.

## New facts

- [Confirmed | Corroborated | High] The first watering station
  can be bought from the opening budget and services a local
  area (RRT-002, RRT-004).
- [Confirmed | Corroborated | High] The converter requires a
  diversity of inputs and adds their fuel values, including
  crops that qualify without adding fuel (RRT-005).

## New genes

- [Observation | Corroborated | High] `SYS-2415`, stop and resume
  live crop growth at successive watering requirements.
- [Observation | Corroborated | High] `SYS-2416`, run a batch only
  once each slot holds a different cultivated crop type.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_702` adds
  two scoped mechanisms and records five reuses.

## New questions

- When multiple needy plots compete inside a bot's range, how
  reliably does the launch build choose between equal jobs?
