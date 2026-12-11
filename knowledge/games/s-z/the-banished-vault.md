---
game_id: GAME-0905
slug: the-banished-vault
game_title: The Banished Vault
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-148
    - ACT-199
    - ACT-341
    - ACT-482
    - ACT-1065
  system:
    - SYS-312
    - SYS-941
    - SYS-2319
    - SYS-2320
    - SYS-2321
  constraint:
    - CON-173
    - CON-965
  information:
    - INF-779
  objective:
    - OBJ-440
  time:
    - TIM-056
---

# Game: The Banished Vault — first Water from the construction outpost

Use the canonical [vocabulary and signature rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Budget the trip, land with someone who can work, and turn an
eligible water site into two units in the outpost's own cache.

## Analysis scope

- Version / ruleset: commercial Windows Steam edition released
  July 25, 2023. Scenario 2: Construction (labelled Buildings &
  Outposts in the developer video). The release-era witness does
  not identify its exact executable or capture OS.
- Structured analysis target: `PLAT-WINDOWS-PC`, commercial Steam
  download. Single-player tutorial scenario.
- Primary decision loop: fit the engine and move supplies and
  Aldo into the launching ship. Compare Fuel, Energy and Thrust
  with the one surface route. Commit when its requirements fit,
  resume after the turn stop, then switch Aldo from navigator to
  local laborer. Site and build the Water Harvester and schedule
  its first operation against the local action budget.
- Entry and exit: start at the Auriga Vault with Portal Two and
  the construction scenario's starting stock. End when the first
  successful harvesting action deposits two additional Water in
  the destination's Location Cache. Stasis remains at 0/2 in the
  observed terminal.
- Included: co-located crew and cargo setup, engine installation,
  the chosen fuel allocation, both travel thresholds, the turn
  stop and resumed same maneuver, ship arrival, assigned labor,
  compatible site, local Iron cost, turn-bound actions and
  one operation into local stock.
- Excluded: subsequent Water operations, producing Fuel or Stasis,
  bringing cargo back, hibernation, surface hazards and dice,
  later systems, artifact surveying, campaign outcomes, optional
  challenge rules and independent validation of later patches.
- Potential scoped modules: compare a split route to the same
  destination under matched fuel and crew, and separately trace
  the conversion of one local Water into return Fuel.
- Direct-play status: no independent Windows session. Silent
  frames from the creator's release-era walkthrough and a
  separate later run were inspected. The official manual
  supplies formula behaviour and admission rules. No input
  instrumentation or exact build fingerprint was available.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| BV-001 | Steam lists the commercial game on July 25, 2023, including Windows. The publisher's walkthrough posted the next day names the second tutorial Buildings & Outposts. | Confirmed | Corroborated | High | P1, P2, W1 04:11–04:15 |
| BV-002 | Portal Two accepts an Exile in its navigator slot, an engine and transferred Fuel. An attached engine converts allocated Fuel to Energy with diminishing returns at fixed efficiency and mass. Launch spends the assigned Fuel, including any amount beyond the requirement. | Observation | Corroborated | High | P2 pp. 25–28, 37–38, W1 04:22–04:42, S1 |
| BV-003 | The route requires 19 Energy and Thrust 2. At Fuel 13 the display shows 18.8 Energy and refuses start even with Thrust 2. Fuel 14 yields 19.5 and enables Start Maneuver. The launch consumes the allocation; Thrust is an admission value. | Observation | Corroborated | High | W1 04:37–04:45, P2 pp. 23–28 |
| BV-004 | Portal Two stops at the marked turn boundary and proceeds on the same route after End Turn, with 30 then 29 turns displayed. The ship's arrival exposes the surface display. | Observation | Corroborated | High | P2 pp. 21–24, 27, 31; W1 04:43–04:57; W2 07:43–08:03 |
| BV-005 | The outpost has its own cache. Set Aldo in Laborer, place the Water Harvester footprint over the compatible Water node, and confirm construction. The cost is two local Iron and one action. Its plan is visible before the permanent fixture. | Observation | Corroborated | High | P2 pp. 9, 31–34, 43; W1 04:55–05:38; W2 07:55–08:45 |
| BV-006 | Aldo's last action is spent on construction. Operate is then unavailable. A new turn grants six actions at the site. One operation consumes one action and places two additional Water in the Location Cache with no material input. | Observation | Corroborated | High | P2 pp. 9–10, 21–22, 34, 43; W1 05:34–05:45; W2 corroborates the displayed yield, not the same action sequence |
| BV-007 | The scenario has separate prebuilt converters for later Fuel and Stasis. The first extraction can settle with Stasis still at 0/2. The local deposit does not simultaneously fill the ship or the Vault. | Observation | Corroborated | High | P2 pp. 8–10, 31–34; W1 05:42–05:49; P1 |

## Basic data

- Release / origin: Lunar Division, published by Bithell Games.
  Commercial Windows Steam release, July 25, 2023.
- Platform: Windows PC. Input descriptions follow the documented
  mouse interface and captured tutorial controls.
- Mechanical families: `FAM-013` for typed local supplies and
  fixtures, `FAM-017` for the ordered route-to-work dependency.
- Primary sources:
  - **P1** [Official Steam product](https://store.steampowered.com/app/2341070/The_Banished_Vault/),
    release date, supported operating systems and location-separated resources.
  - **P2** [Nic Tringali's official manual, version 1](https://www.dropbox.com/scl/fi/6tdx460nbnfasuyv1ts1w/The-Banished-Vault-Manual-v1.pdf?rlkey=uuns4mhr4n5oh92ndpvdjslcg&dl=0),
    linked from the [publisher's launch news](https://steamcommunity.com/app/2341070/allnews/).
    Printed pp. 8–10, 21–27, 31–38 and 43 for Scenario 2, route
    admission, outpost operations, fuel tradeoffs and resource costs.
  - **W1** [Nic Tringali plays both scenarios](https://www.youtube.com/watch?v=vZYVrKcAon4&t=250s),
    Bithell Games, July 26, 2023. Scenario 2 route, footprint and
    operation. Static frames
    delimit the precise displays in the ledger.
- Secondary sources:
  - **W2** [Willcol100's commercial tutorial attempt](https://www.youtube.com/watch?v=5PnYbENmCHk&t=463s),
    January 30, 2025. Inspected the arrival, cache, placement and
    output panel. This run schedules labor and converters
    differently, and supplies no confirmation of launch-day binary parity.
  - **S1** [PC Gamer's release-era play account](https://www.pcgamer.com/the-banished-vault-trapped-me-in-a-logistics-nightmare-and-made-me-hate-space-but-i-still-really-want-to-like-it/),
    for fuel, mass, engine efficiency and manually targeted routes.
- Claim IDs: BV-001–BV-007.

## Mechanical decomposition

### Action Genes

- `ACT-199`: transfer Fuel while co-located and fit an eligible
  carried engine in Portal Two's engine slot.
- `ACT-482`: select the surface endpoint on the system map,
  then separately commit the admitted route.
- `ACT-1065`: choose the precise amount of Fuel to spend on
  that maneuver before launching. Arrows vary the displayed
  Energy without committing the travel.
- `ACT-148`: choose the Water Harvester and place its buildable
  plan over a compatible patch before paying for construction.
- `ACT-341`: commit the site-specific Construct and Operate
  interactions. Assign the arrived Aldo to Laborer first.
- Claim IDs: BV-002–BV-006.

### System Behaviour Genes

- `SYS-941`: a committed route moves the same ship, cargo and
  crew to the surface and opens its local successor view.
- `SYS-2319`: the assigned Fuel determines Energy through
  engine efficiency and ship mass. Added fuel contributes less
  at higher allocations. The whole allocation is debited.
- `SYS-2320`: the Exile has a personal action stock across
  roles, refreshed on the new turn from their location. The same
  unit uses its last action to build and later spends one to operate.
- `SYS-312`: the valid plan becomes a built facility on
  committing the Iron and work. Placing the plan itself does
  not build it.
- `SYS-2321`: one operation of the staffed harvester emits a
  fixed typed batch into the location cache, without a conversion input.
- Claim IDs: BV-002–BV-007.

### Constraint Genes

- `CON-965`: a navigator with action availability and a compatible
  engine are required. The allocated Energy must cover the route
  and available Thrust must separately meet the route's peak need.
- `CON-173`: cover the declared Water locus with the extraction
  footprint. A free but incompatible site cannot supply water.
- Claim IDs: BV-002, BV-003 and BV-005.

### Information Genes

- `INF-779`: the selected route displays current versus needed
  Energy and Thrust independently. Red route values and the
  disabled launch explain which gate is unfulfilled.
- Claim IDs: BV-002–BV-004.

### Objective Genes

- `OBJ-440`: deliver a worker on a fuel-constrained route,
  construct an eligible resource facility and confirm new stock
  in that destination's cache. This is the declared research
  endpoint inside the tutorial, before its later tasks.
- Claim IDs: BV-003–BV-007.

### Time Genes

- `TIM-056`: a committed route pauses at a marked turn boundary.
  Ending the turn resumes the pending maneuver; no second
  destination choice or new fuel allocation is required.
- Claim IDs: BV-003 and BV-004.

## Reproducible transitions

| Before | Action or event | Resolved state | Claims |
| --- | --- | --- | --- |
| Portal Two and Aldo at the Vault, available engine and Fuel | Equip the engine, seat Aldo as Navigator and transfer Fuel | The ship has the crew, engine and stock to plan a route | BV-002 |
| Chosen surface route with 19 Energy and Thrust 2 required | Compare 13 Fuel with 14 Fuel before committing | 13 produces 18.8 and blocks launch. 14 produces 19.5 with Thrust 2 and enables launch | BV-002, BV-003 |
| Route committed and ship stopped at the route's boundary | End the turn and let the current maneuver continue | Portal Two reaches the surface with its remaining cargo and Aldo | BV-003, BV-004 |
| Water locus disclosed, two Iron in the cache, Aldo has one action | Assign Aldo as Laborer, place the plan, then select Construct | Permanent Water Harvester covers the site, spends two Iron and uses the last action | BV-005, BV-006 |
| Built facility and zero actions | End the turn with Aldo stationed on the surface, then Operate once | Six actions before operation and five afterward. Two additional Water appear in the local cache | BV-006, BV-007 |

This fixture measures the allocation threshold for the observed
setup. A split route or a different engine may use a different
set of allocations. No independent negative trial of a different
thrust configuration or full cache was made.

## Strategic and experiential structure

Route demand, available Fuel and remaining crew actions describe
different parts of the trip. An accepted route can use a planned
turn boundary. The outpost then offers a higher action refresh,
but only an eligible local worker can use it for the actual
placement and harvest. The extracted batch remains at its source.

## Replay and variation

- Start in the second scenario and select the square surface
  target rather than the separate round orbit. Compare both
  requirements before committing.
- Verify the stop occurs before the arrival. Check remaining
  fuel and role availability when the ship reaches the surface.
- Check the local cache and the water node independently. Gather
  once after replenishing actions and stop before operating a
  converter.

## Adjacent systems and history

The first tutorial is a different rescue and return fixture. The
second contains prebuilt converters, whose output and return
requirements extend beyond the first Water operation. The
official advanced maneuver discussion separately compares saved
fuel with additional actions spent when splitting a route.

## Normalised genome

| Type | Active gene IDs | Candidate genes or parameters |
| --- | --- | --- |
| Action | ACT-148, ACT-199, ACT-341, ACT-482, ACT-1065 | Plan a site, transfer and equip, confirm local actions, select travel and allocate fuel |
| System Behaviour | SYS-312, SYS-941, SYS-2319, SYS-2320, SYS-2321 | Build, land, convert the committed fuel, refresh local actions and harvest into the cache |
| Constraint | CON-173, CON-965 | Compatible resource footprint and two independent propulsion gates |
| Information | INF-779 | Preflight shortfall cues |
| Objective | OBJ-440 | One trip ending in locally produced stock |
| Time | TIM-056 | Stop and resume the same route across the turn boundary |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `904` (`GAME-0001`–`GAME-0904`).
- Exact genome matches: none.
- Tied near matches: `GAME-0331` — Starfield (`4 / 45 = 0.088889`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Starfield (GAME-0331)](starfield.md) | ACT-199, ACT-341, ACT-482, SYS-941 | Both traces transfer equipment, use contextual commands and resolve selected celestial travel into a local arrival. Starfield's opening visits authored mission destinations with grav and landing conditions. The Banished Vault shows the chosen fuel allocation, separate thrust admission and a location-dependent refresh of the worker's budget before producing local stock. | Near, `0.088889`. |

## Taxonomy impact

Reuse seven genes and add eight. Isolate the fuel-setting
command, diminishing conversion, dual propulsion gate and
display. Separate retained route scheduling, location-based
actions, triggered local output and the first harvest objective.

## Negative results

- `CON-886` describes a route that debits its displayed required
  fuel amount. The current route displays Energy and Thrust
  demand. The player can spend more than the minimum Fuel.
- `CON-850` couples departure fuel threshold to assembled
  mass. Here a second, unspent Thrust requirement can independently
  block an adequately energised maneuver.
- `SYS-156` runs a repeatedly supplied production cycle.
  This operation is explicitly triggered and debits a worker
  action while adding one batch to the local cache.
- No exact energy formula, universal Tutorial 2 fuel cost,
  or hibernation outcome is inferred from the single trace.

## Delta summary

Added one commercial Windows resource trip from the Auriga Vault
to a first staffed outpost operation and its local stock result.

## New facts

- [Observation | Corroborated | High] In the observed setup,
  13 Fuel misses 19 Energy and 14 Fuel clears it. Thrust remains
  sufficient through both previews (BV-002–BV-003).
- [Observation | Corroborated | High] A local actor needs a
  refreshed action before one operation supplies two more
  Water to the site's cache (BV-005–BV-007).

## New genes

- [Observation | Corroborated | High] ACT-1065, SYS-2319,
  SYS-2320, SYS-2321, CON-965, INF-779, OBJ-440 and TIM-056.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 643](../../../research/taxonomy-changes/TAXONOMY_CHANGE_643.md).

## New questions

- How much Fuel would a split maneuver save between the same
  endpoints with the same engine and how many extra actions are needed?
- What is the exact rejection behaviour of Operate with a
  full destination cache or a nearly full compatible stack?

## Next recommended game

- [Hypothesis | Limited | Medium] Princess Crown, original
  Japanese Sega Saturn release.
- Optimisation criterion: contrast travel and labor budgets with
  expenditure and recovery during a single live duel.
- Expected information gain: separate endurance costs from
  the action that recovers the reserve.
- Backlog impact: complete Selection 084 in its approved order.

## Why this game

- [Hypothesis | Limited | Medium] One trip shows how a numerical
  propulsion plan, a retained route and local worker actions
  turn into physical stock without a global inventory.
