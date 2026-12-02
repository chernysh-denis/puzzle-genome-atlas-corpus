---
game_id: GAME-0786
slug: steamworld-build
game_title: "SteamWorld Build"
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-068
    - ACT-139
  system:
    - SYS-153
    - SYS-156
    - SYS-157
    - SYS-2123
  constraint:
    - CON-062
    - CON-184
    - CON-807
  information:
    - INF-060
    - INF-086
  objective: []
  time:
    - TIM-003
---

# Game: SteamWorld Build

## Analysis scope

- Version / ruleset: commercial English-language Nintendo Switch base game,
  first released on 1 December 2023. Fresh single-player town tutorial from
  its Old Train Station. The exact recorded executable revision is unknown.
- Structured analysis target: `PLAT-NINTENDO-SWITCH`, surface settlement
  through the first Forester–Lumbermill–Warehouse board supply and a
  subsequent board-funded Worker Residential placement.
- Entry: after the prologue, with the station already on the map and the
  tutorial active. Use the initial board stock for the first homes, then follow
  the prompts for services, the Forester, nearby storage and Lumbermill.
- Primary decision loop: lay connected dirt roads, place housing and services, compare
  candidate forest coverage, and connect the wood producer and consumer to a
  reachable Warehouse. Leave room for the next home. Read board stock before
  and after placing it.
- Exit: the operating chain raises visible Board stock, and the player
  spends Boards on another Worker Residential footprint. Stop before
  supplying Cactus Water, repairing the station or opening the mine.
- Included: road and building placement, footprint checks, road-based service
  reach, workforce and current stock, forest fertility, Logs-to-Boards and
  transport through nearby storage.
- Excluded: mine and underground mechanics, later milestones, additional
  citizen tiers, trade, DLC, road upgrades, resource caps, dispatch queues,
  paid specialists and exact production rates.
- Direct-play status: no local execution or audible playback. A
  release-window Switch review recording supplies the full observed chain.
  An independent Switch OLED trace covers the earlier road, housing and
  service stages. Nintendo's listing establishes commercial eligibility.
  The captures do not prove a matching patch, seed or controller log.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `SWB-001` | The Station's base game released for Switch on 1 December 2023. | Confirmed | Direct | High | P1, P2 |
| `SWB-002` | Dirt roads connect the town to the Old Train Station. Worker residences fill and supply labour as the live tutorial advances. | Observation | Corroborated | High | W1 4:19–7:35, W2 0:00–7:30, S1 Roads and Residential Buildings |
| `SWB-003` | Placement distinguishes a usable footprint from a blocked one. General Store and Service Shop reach homes through a limited road extent. | Observation | Corroborated | High | W1 6:00–7:59, W2 5:00–7:40, S1 The Bots Have Needs |
| `SWB-004` | Forester previews display local fertility. The panel says higher fertility makes it produce Logs faster. A high-fertility position may still be physically blocked. | Observation | Corroborated | High | W1 8:08–8:25, S1 Refineries |
| `SWB-005` | A refinery outside Warehouse coverage cannot deliver its resources. A nearby connected Warehouse stores goods and its panel describes shared city inventory. | Observation | Corroborated | High | W1 8:25–9:03, S1 Warehouses and City Storage |
| `SWB-006` | The Lumbermill recipe consumes Logs and produces Boards. Delivered output is available for the town to spend. | Observation | Corroborated | High | W1 9:05–9:48, S1 Refineries and Warehouses, S2 first lumbermill |
| `SWB-007` | The recorded Board stock is 6 after mill placement and rises to 7 before further home construction. Worker Residential shows a two-Board cost and is blocked at 1/2 Boards even on a shown tile. | Observation | Direct | High | W1 9:15, 9:45–9:53 |
| `SWB-008` | Overview counters and focused inspection expose workforce, money, milestone and Board stock while the town continues operating. | Observation | Corroborated | High | W1 7:45–9:53, W2 5:00–7:40, S1 The Toolbar and Refineries |

## Basic data

- Release / origin: The Station, published by Thunderful in 2023.
- Platform or physical form: full commercial Nintendo Switch download,
  English tutorial. No version inference from PC or later console releases.
- Puzzle families: route and network construction (`FAM-005`), automation
  and spatial programming (`FAM-008`) and ordered dependency sequencing
  (`FAM-017`).
- Primary interaction: site layouts, road connections and waiting for
  operational goods to become spendable in a growing town.

### Sources and limits

- P1 — [Nintendo Switch commercial listing](https://www.nintendo.com/us/store/products/steamworld-build-switch/).
  Establishes platform, release date, publisher and product identity.
- P2 — [Thunderful's release announcement](https://thunderfulgroup.com/news-room/press-releases/2023-08-24-thunderful-announces-release-dates-for-several-game-releases-including-steamworld-build).
  Establishes the developer and scheduled launch, corroborated by P1.
- W1 — [Handheld Players, Switch gameplay](https://www.youtube.com/watch?v=Oz7klF8iGgI).
  Switch-labelled publisher-provided review capture posted around the launch
  window. The full-game footage continues into the mine later. Inspected
  opening stills and the 8:08–9:53 material sequence without audio.
- W2 — [NintendoGalaxy, Switch OLED gameplay](https://www.youtube.com/watch?v=drNy5l9TAiA).
  Independent opening trace. Covers early building and service preparation.
  Its video ends before the full board loop, so it does not prove the
  closing stock values.
- S1 — [Paula Moore's first-person Switch guide](https://ladiesgamers.com/steamworld-build-guide/),
  published on release day. Control menu, road access, service range, refinery
  inputs, worker deliveries and common storage. Numeric caps outside scope.
- S2 — [GameTheory's worker tutorial](https://gametheory.city/walkthrough/tutorial-1-workers).
  Corroborates the wood-to-board dependency. Numeric rates and exact PC
  layout are not asserted for the Switch recording.

## Mechanical decomposition

### Action Genes

- `ACT-068` — Draw the dirt road graph linking station, houses, services and
  timber sites. Additional frontage changes which sites can receive deliveries.
  Evidence: SWB-002, SWB-005.
- `ACT-139` — Choose and place a Worker Residential, Forester, Warehouse or
  Lumbermill using a legal footprint. Evidence: SWB-002–SWB-007.

### System Behaviour Genes

- `SYS-153` — Applied General Store and Service Shop coverage changes the
  homes that receive the service. Evidence: SWB-003.
- `SYS-156` — A supplied Lumbermill repeats its Logs-to-Boards recipe.
  Evidence: SWB-006–SWB-007.
- `SYS-157` — Worker delivery carries produced stock into registered storage
  and provides inputs to the production chain. Evidence: SWB-005–SWB-006.
- `SYS-2123` — Nearby qualifying trees contribute to the displayed fertility
  and speed of the Forester. The rate input is separate from the footprint and
  road access. Evidence: SWB-004.

### Constraint Genes

- `CON-062` — Occupied or incompatible tiles block a building footprint,
  including a forest site with high fertility. Evidence: SWB-003–SWB-004.
- `CON-184` — Choose an unlocked building and pay its stated materials.
  Worker Residential spends two Boards. Evidence: SWB-005, SWB-007.
- `CON-807` — Join the station road network and stay within road reach of
  storage for outbound loads. Evidence: SWB-002, SWB-005.

### Information Genes

- `INF-060` — Read the recipe panel, production fertility, road reach and
  current material stock. Evidence: SWB-004–SWB-008.
- `INF-086` — Read available workforce, population and residential needs to
  see what the settlement can support. Evidence: SWB-002, SWB-003, SWB-008.

### Objective Genes

- No new objective gene. Closing the first settlement loop is an analysis
  boundary, rather than a claim about the win condition of the game.

### Time Genes

- `TIM-003` — Stock and occupancy advance during live camera movement and
  building selection. Evidence: SWB-007–SWB-008.

## Reproducible transitions

| Initial state | Action | Visible result | Evidence |
| --- | --- | --- | --- |
| Station and starting material stock | Draw roads from station and place homes | A connected neighbourhood forms and workforce grows | SWB-002 |
| First homes and unlocked services | Place a service on reachable road | Connected houses inside road reach get the service | SWB-003 |
| Forester selected | Compare sparse and dense cover, then choose a compatible forest site | Fertility differs by site. A blocked footprint remains invalid at 100% | SWB-004 |
| Forester placed | Add Warehouse and connect the road | Eligible refiners can deliver through reachable storage | SWB-005 |
| Road and Warehouse in range | Place Lumbermill and let the recipe run | Board stock is 6 after placement and later reaches 7 without another Board purchase | SWB-006–SWB-007 |
| Board stock sufficient | Place another Worker Residential | Two Boards are required per placement. Lack of stock is visible as 1/2 | SWB-007 |

## Strategic and experiential structure

- There are two spatial constraints to satisfy at once. Place the Forester
  near productive trees and keep the route to the Warehouse short enough.
- Homes convert Boards into more potential workforce. The workforce then
  helps sustain the next round of production and expansion.
- A larger placement footprint or another route branch can solve a physical
  conflict. A disconnected refinery and a valid but low-yield site need
  different corrections.

## Replay and variation

- Layout and time spent inspecting are player choices. The observed stock
  totals and road shapes belong to the recorded route.
- A different starting extraction site could preserve connectivity but
  change local forest fertility. The exact curve and recovery after depletion
  were not measured.

## Adjacent systems and history

- Later mine layers reuse the settlement economy through new dependencies.
  The observed material loop terminates before the first mine gate.
- The original Switch base game is the analyzed carrier. No DLC or
  platform-specific performance equivalence is assumed.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-068`, `ACT-139` | road segment and site footprint |
| System Behaviour | `SYS-153`, `SYS-156`, `SYS-157`, `SYS-2123` | road service, repeated recipe, delivery, local fertility |
| Constraint | `CON-062`, `CON-184`, `CON-807` | valid footprint, unlock/cost, road and depot reach |
| Information | `INF-060`, `INF-086` | available materials, diagnostics, population and staffing |
| Objective | none | observed tutorial boundary |
| Time | `TIM-003` | live settlement simulation |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `785` (`GAME-0001`–`GAME-0785`).
- Exact genome matches: none.
- Tied near matches: `GAME-0525` — Anno 117: Pax Romana (`11 / 24 = 0.458333`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0525` — Anno 117: Pax Romana | Road and depot reach, construction, service, work and stock diagnostics, sustained production | The recorded Anno route resolves distinct supply groups and promotes a household. SteamWorld Build's bounded route closes when a forest-dependent recipe restocks materials used for a new home. | Near, `11 / 24 = 0.458333` |

### Preserved research notes

- New genes: SYS-2123.

## Taxonomy impact

- Eleven definitions reused and one added. The new definition describes
  visible local source density scaling extraction throughput. A minimum
  compatible resource locus and a buildable footprint are separate tests.
- [Taxonomy Change 527](../../../research/taxonomy-changes/TAXONOMY_CHANGE_527.md).

## Negative results

- A high fertility readout does not guarantee a buildable footprint.
- Connecting a refinery to the station alone does not establish sufficient
  Warehouse reach. The opening tutorial calls out range separately.
- A second warehouse and a separate unchanged capacity were not tested.
  The first spendable Board increment does not establish long-run throughput.

## Delta summary

## New facts

- [Observation | Corroborated | High] A reachable warehouse and still-running
  mill make processed wood available for another worker residence.

## New genes

- [Observation | Corroborated | High] The local cover affecting extraction
  speed is encoded separately from general footprint and logistics rules.

## New combinations

- [Observation | Direct | High] No verified proper-subset combinations match.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_527` adds one
  system gene, preserving existing genome signatures.

## New questions

- How do local tree coverage and worker shortages combine in a timed run?
- Which events fill the Warehouse delivery queue at higher load?

## Next recommended game

- [Hypothesis | Limited | Medium] GAME-0787 Omega Boost on the North American
  PlayStation disc. Follow a flight exercise or encounter through locking a
  target and its credited result.

## Why this game

- [Observation | Corroborated | High] The early surface loop turns a map
  location into a repeatable source of building stock. Staffing homes
  consume that same stock, coupling expansion to operating supply.
