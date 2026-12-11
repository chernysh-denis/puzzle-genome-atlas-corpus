---
game_id: GAME-0933
slug: the-settlers-ii-veni-vidi-vici
game_title: "The Settlers II: Veni, Vidi, Vici"
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-068
    - ACT-148
  system:
    - SYS-162
    - SYS-329
    - SYS-2361
  constraint:
    - CON-193
  information:
    - INF-131
  objective: []
  time:
    - TIM-003
---

# Game: The Settlers II: Veni, Vidi, Vici — the first sawmill supply route

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Place the woodcutter and sawmill, then connect their flags to headquarters.
Deliver building supplies and relay a log for the sawmill to cut into a board.

## Analysis scope

- Version / ruleset: Blue Byte's original English MS-DOS retail base
  game, 1996 CD-ROM edition identified as v1.02. Single-player
  campaign chapter I, Off We Go, with its default economy.
- Structured analysis target: `PLAT-DOS`. The manual, original
  release archive and early walkthrough support the rules. The
  later Gold package is a legal access reference for the base game
  and a distinct product.
- Entry: the opening chapter gives the player a headquarters,
  its flag and usable initial supplies. Use the first construction
  advice and place a woodcutter near reachable trees and a sawmill
  near the headquarters route. Keep other jobs outside this interval.
- Primary decision loop: choose legal sites and connect their
  entrance flags with a traversable road network. Arrange for at
  least one genuine intermediate flag between the woodcutter and
  mill. Let the builders receive their materials and the workplaces
  fill. Follow one delivered log across a handoff and into the mill.
- Exit: an operating sawmill produces boards from delivered logs and
  makes its first observed board available at the output flag.
  Road attachment alone is insufficient. Isolate the tracked delivery
  from any initial stored logs when attributing the observed board.
- Included: placing construction requests, finding a legal road,
  transporting construction goods and logs, construction work and
  staffing, relay at a flag and first board production.
- Excluded: exact time and stock quantities, congestion thresholds,
  emergency recovery, replanting, quarrying, military expansion,
  the chapter's final gate, later expansions, ports, remakes and
  community engine rules.
- Direct-play status: no independent run of the original English CD.
  The contemporary manual and documented route support the result.
  The calculated road choice, delivery times and stock counts were
  not independently measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| ST2-001 | Blue Byte's original commercial English MS-DOS game documents chapter I as the tutorial. Off We Go begins the woodcutter and sawmill chain near the headquarters and the forest. | Confirmed | Corroborated | High | P1, S1–S2 |
| ST2-002 | The building aid shows possible site and flag positions. The player starts road building at an existing flag and can connect to a reachable destination or lay portions along offered directions. Actual terrain can prevent the direct connection. | Confirmed | Corroborated | High | P1, S2–S3 |
| ST2-003 | A building request leaves a site. A working connection lets materials and a builder reach it; a staffed producing building requires a separate eligible worker after construction. | Confirmed | Corroborated | High | P1, S2, S4 |
| ST2-004 | Ordinary carriers service a road segment between two flags. At an intermediate flag a ware can wait until a different carrier handles its next segment. More flags change the partition of transport, without changing what item is moved. | Confirmed | Corroborated | High | P1, S2–S3, S5 |
| ST2-005 | A woodcutter supplies logs from reachable trees. A staffed sawmill consumes delivered logs and produces boards. A completed building with no input cannot produce a board merely because its road is connected. | Confirmed | Corroborated | High | P1, S2, S4–S5 |

## Basic data

- Release / origin: Blue Byte, original commercial English MS-DOS
  base CD, 1996. Archive records identify the English pressing as
  v1.02. The in-game executable was not independently hashed.
- Mechanical family: `FAM-005`, route and network construction.
  The player installs the flags that define the handoff points
  and the edges that carry materials between workplaces.
- Primary sources:
  - **P1** [Blue Byte's English PC instruction manual](https://files.replacementdocs.com/The_Settlers_II_-_Manual_-_PC.pdf#page=6),
    printed pages 6–7 for DOS and campaign, 10–11 for roads,
    connection and flag-based goods movement, and 18–21 for stocks and
    the role of equipped workers. These describe the original game.
  - **P2** [Licensed Gold Edition product](https://www.gog.com/en/game/the_settlers_2_gold_edition),
    includes the original base game together with the Mission CD.
    The listing evidences access to the base campaign via the bundle
    rather than an exact copy of the target pressing.
- Secondary sources:
  - **S1** [Original English CD-ROM identification](https://settlers2.net/guides/#original-big-box-releases),
    separates the v1.02 base disc from the Gold and Mission discs.
  - **S2** [2_Bad's PC FAQ and campaign walkthrough](https://gamefaqs.gamespot.com/pc/198587-the-settlers-ii/faqs/23599),
    town construction, flag traffic and chapter I's first industries.
  - **S3** [Road and waterway reference](https://settlers2.net/guides/roads/),
    discusses flag partitions and queued handoffs. Later-version
    material supports the manual's ordinary road rule only.
  - **S4** [Buildings as material producers and consumers](https://settlers2.net/guides/buildings/#construction-economy),
    distinguishes construction inputs, the carpenter's workplace
    and the woodcutter's log output.
  - **S5** [Documented Gold base-campaign opening](https://rememberpcdosgames.blogspot.com/2018/03/the-settlers-2-gold-edition-1996.html),
    an observed woodcutter-to-sawmill relay and onward board delivery
    in the later Gold packaging. Used only to corroborate the
    independently documented original transport and production states.
- Claim IDs: ST2-001–ST2-005.

## Mechanical decomposition

### Action Genes

- `ACT-148`: choose the woodcutter and sawmill at eligible plots
  and leave material-backed building sites.
- `ACT-068`: create persistent road edges between flags. Include a
  connected branch back to headquarters and an intermediate handoff
  in the local supply route.
- Claim IDs: ST2-002–ST2-004.

### System Behaviour Genes

- `SYS-162`: an available builder reaches the supplied site and
  constructs it separately from the player's placement input.
- `SYS-2361`: carriers on successive flag-to-flag segments relay a
  ware. The same log can change carriers at an intermediate flag.
- `SYS-329`: the occupied sawmill works on delivered logs in live
  time and releases boards. Moving a log leaves its identity
  unchanged until this production step.
- Claim IDs: ST2-003–ST2-005.

### Constraint Genes

- `CON-193`: the compatible sites still require delivered building
  materials. Logs for an operating mill are distinct from those
  construction supplies.
- Claim IDs: ST2-002–ST2-003, ST2-005.

### Information Genes

- `INF-131`: use the building aid to choose an eligible plot and
  inspect available directions at the flag. Watch the individual
  building site, supply arrival and workplace state to see why
  production has or has not started.
- Claim IDs: ST2-002–ST2-005.

### Objective Genes

- No independent objective gene admitted. Board output is the
  analysis endpoint, before chapter completion or an official clear.
- Claim IDs: ST2-001, ST2-005.

### Time Genes

- `TIM-003`: supply movement, construction and conversion run
  in live simulation time after the player issues each plan.
- Claim IDs: ST2-003–ST2-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The opening camp has starting stock and compatible plots near the trees | Place the woodcutter and the sawmill | Their separate sites appear with entrance flags | ST2-001–ST2-003 |
| A site has no route to headquarters | Leave the flag unconnected as a control | Material and the builder cannot use an attached supply path to that site | ST2-002–ST2-003 |
| Headquarters and both sites are attached to legal road segments | Let their workers and construction supplies arrive | The supplied sites complete and eligible workers take up their roles | ST2-003–ST2-004 |
| The staffed woodcutter has a reachable tree and the sawmill needs logs | Let the woodcutter produce a log and follow it on the road | One carrier deposits it at a flag and another carries it along the next segment | ST2-004–ST2-005 |
| The sawmill is staffed but no log has reached its intake | Wait without delivering a log | The connection alone yields no board | ST2-005 |
| A log reaches the staffed mill's input and the output can clear | Let the production step settle | A board becomes available at the mill's flag for ordinary transport | ST2-004–ST2-005 |

## Strategic and experiential structure

The next building may need boards already held at headquarters.
Placing the mill and the source early protects that initial stock by
making future boards obtainable from the forest. Road design changes
the handling route for these goods. Shortening segments can add
independent carriers, while a long shared segment may make distinct
building jobs wait on the same carrier.

## Replay and variation

Open chapter I on the original English MS-DOS edition and establish
the two construction sites. For a control, leave one site unconnected
and observe the lack of deliveries, then connect it to headquarters.
Let the jobs finish without unrelated worksites competing for the
supplies. Near the sawmill, identify a newly delivered log when the
mill has no other pending input, observe the relay at an intermediate
flag and the ensuing board output. Use a second layout to distinguish
repartitioning of the relay from simply moving a building closer.
Record arrow eligibility and queue state without inferring fixed timings.

## Adjacent systems and history

A quarry and forester appear near the opening tutorial. They produce
stone and replace trees, but they are not needed to follow this one
log into the sawmill. Distribution sliders, bypass capacity, emergency
priority changes and alternate roads can matter once the transport
network grows. The Mission CD and later ports have separate provenance.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-068, ACT-148 | Commit sites, flagged branches and persistent roads |
| System Behaviour | SYS-162, SYS-329, SYS-2361 | Fulfil the building plans, process logs and relay goods |
| Constraint | CON-193 | Plans depend on legal footprints and delivered construction materials |
| Information | INF-131 | Read site eligibility, route directions and local building state |
| Objective | — | First observed board is the analysis boundary |
| Time | TIM-003 | Supply and production advance in live time |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `932` (`GAME-0001`–`GAME-0932`).
- Exact genome matches: none.
- Tied near matches: `GAME-0798` — Two Point Museum (`2 / 17 = 0.117647`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Two Point Museum (GAME-0798)](two-point-museum.md) | INF-131, TIM-003 | Both expose valid placement and keep running as an assigned job progresses. The museum dispatches a configured expedition and separately places its returned fossil. The settlement arranges flag-to-flag supply, site construction and log conversion. | Near, `0.117647`. |

## Taxonomy impact

- Add `SYS-2361`. See
  [Taxonomy Change 670](../../../research/taxonomy-changes/TAXONOMY_CHANGE_670.md).
- Reuse seven active genes. Existing signatures and combinations remain intact.

## Negative results

- `SYS-157` records general continuous transport. The selected rule
  depends on independently staffed segments and the intermediate
  flag buffer, without prescribing a particular route-wide carrier.
- `CON-807` includes a locality or permitted-reach rule for an
  inventory depot. The original evidence supports connectivity here
  without establishing a separate maximum storage reach.
- A supplied production recipe does not by itself account for the
  separate builder, construction materials and road relay.
- No new combination is a verified proper subset of the signature.

## Delta summary

A road is divided into jobs by flags. The player links the sites,
but carriers move the construction inputs and repeat the same relay
for logs once the industry is staffed.

## New facts

- [Confirmed | Corroborated | High] Material can wait at a flag
  between independent carriers before the process changes a log
  into boards (ST2-004–ST2-005).

## New genes

- [Observation | Corroborated | High] One gene records segment-carrier
  relay using fixed shared goods buffers.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_670` distinguishes
  staffed route segments with intermediate deposits from generic transport.

## New questions

- At which flag spacing does a short local route gain more delivery
  throughput than it loses to additional handoffs?
- How does the scoped original pressing choose among tied routes when
  the preferred intermediate flag has no free slot?

## Next recommended game

- [Hypothesis | Limited | Medium] Horizon Call of the Mountain, the
  full original PlayStation VR2 release.
- Optimisation criterion: continue the approved platform and genre rotation.
- Expected information gain: trace one ascent where two hands maintain
  usable anchors.
- Backlog impact: continue with the first game of Selection 088.

## Why this game

- [Hypothesis | Limited | Medium] The opening chain makes the causal
  separation between planned placement, supplies in transit and usable
  production particularly visible without a large town or military front.
