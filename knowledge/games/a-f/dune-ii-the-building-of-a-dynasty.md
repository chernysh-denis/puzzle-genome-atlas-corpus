---
game_id: GAME-0997
slug: dune-ii-the-building-of-a-dynasty
game_title: "Dune II: The Building of a Dynasty"
analysis_status: reviewed
reviewed: 2026-12-11
combination_ids: []
gene_ids:
  action:
    - ACT-318
  system:
    - SYS-549
    - SYS-2450
  constraint: []
  information:
    - INF-837
  objective:
    - OBJ-466
  time: []
---

# Game: Dune II: The Building of a Dynasty — Turn a partial spice load into credits

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The selected Atreides Harvester carries a partial load back to the
Refinery. The House can spend the proceeds after unloading. The first
observed nonempty unloading increases the balance and the mission continues.

## Analysis scope

- Version / ruleset: original North American English commercial DOS
  release, `PLAT-DOS`, December 1992. The capture shows the North American
  subtitle and is identified by the recorder as v1.00 under DOSBox-X.
  The executable and its checksum were not inspected.
- Entry: Atreides mission 1, after an operational Refinery and one Harvester
  are available, with the selected vehicle gathering on the nearby field
  and the displayed credit balance at 311.
- Primary decision loop: assign the Harvester to a productive sand patch.
  Read its load, choose when to call it back using Return, and follow
  the docked load into spendable credits. Compare the result with the
  goal stated at the briefing.
- Exit: currency stabilises at 731, the Harvester leaves the Refinery
  for another trip and the mission remains active. The later overflow
  and mission results are adjacent checks on the readings and goal.
- Included: selected worker orders, finite field harvesting, a partial
  return, compatible drop-off and processing, separate displays of
  cargo, local storage and cash, and the declared credit objective.
- Excluded: construction planning and power allocation before the
  sample, repair economics, combat and AI orders, detailed storage
  apportionment or conversion formula, later missions and Carryall
  differences in other revisions.
- Direct-play status: no local DOS play. The original Westwood manual,
  the released-game trace and the mission guide establish the scoped
  mechanics. The recorder's revision attribution is unverified independently.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| D2-001 | Virgin Games published Westwood Studios' North American DOS release in December 1992. The capture shows the matching title and declares v1.00. | Confirmed | Corroborated | High | P1, P2, R1 |
| D2-002 | This mission asks for 1,000 credits. An initial spendable balance already exists before the economy is built. The briefing and results quantify different things. | Confirmed | Corroborated | High | P1, R1, S1 |
| D2-003 | During extraction the vehicle load rises from 48% to 58% while Credits remains at 311. The displayed Return command is used and the vehicle heads back with a reported 60% load. | Observation | Corroborated | High | R1, P1 |
| D2-004 | Once the Harvester docks, credits rise and settle at 731. The Refinery panel’s Holds reading moves from 310 to 726. The vehicle goes out again and the mission continues. | Observation | Corroborated | High | R1, P1, S2 |
| D2-005 | A later return reaches 1,005 credits and displays a storage overflow warning. The mission subsequently succeeds, and the results list 552 harvested spice for the player. | Observation | Direct | High | R1 |
| D2-006 | The later overflow is evidence that not all delivered material fits. The recorded win and separate harvest statistic do not establish the exact internal evaluation tick or a universal credit conversion. | Observation | Corroborated | High | R1, S2 |

## Basic data

- Release / origin: developed by Westwood Studios and published by Virgin
  Games for North American DOS.
- Mechanical family: `FAM-015`, agent routing and coordination.
  One assigned worker moves material from finite terrain into a fixed
  processor. The trip determines when the income becomes available.
- Primary and release sources:
  - **P1** [Original DOS manual, transcribed](https://www.abandonwaredos.com/docawd.php?idg=1854&sf=dune_2_manual.txt&sg=Dune+II%3A+The+building+of+a+dynasty&st=manual).
    The main screen, harvesting, Refinery and first-mission sections
    explain the current money display, selected command, compatible
    receiver, credit conversion and first scenario's starting funds.
  - **P2** [MobyGames North American DOS release record](https://www.mobygames.com/game/241/dune-ii-the-building-of-a-dynasty/releases/dos/).
    December 1992, Westwood Studios and Virgin Games.
- Recorded play:
  - **R1** [Coincident’s full Atreides campaign, v1.00 attribution](https://www.youtube.com/watch?v=CsZHLsa0UAw&t=537s),
    posted May 2026. The title at 0:30 identifies the release family.
    At 3:36.75–3:43 the briefing gives the credit goal and the method.
    At 3:55 the opening screen displays 999 before the Refinery exists.
    At 8:57 and 9:02 the cargo shows 48% and 58%, respectively, with
    311 credits. Around 9:03 the pointer selects Return; at 9:04.50
    the status reports 60% and the Harvester is heading back. Around
    9:06.50 the vehicle occupies the Refinery bay. During unloading
    the credit wheels advance, and by 9:16 they settle at 731 as the
    Harvester is alongside the exit. The Refinery Holds value is 726
    there, with Max 1,000. At 9:53 a separate trip has reached 1,005
    credits and triggers the overflow message. At 10:03 Cyril acknowledges
    success. At 10:11 the results separately show 552 harvested spice.
- Supporting sources:
  - **S1** [Atreides mission 1 reference](https://dunerts.wiki.gg/wiki/Dune_II_Atreides_mission_1).
    Identifies the briefing, starting force and economic objective.
  - **S2** [Dune II Insider’s Guide](https://www.bestoldgames.net/download/games/dune-2/dune-2-dos-guide.pdf#page=13).
    Explains processing capacity, retained credit and excess spice.
    The guide discusses differences between versions. This record
    only adopts the overflow behaviour visible in R1.

## Mechanical decomposition

### Action genes

- `ACT-318`: give the selected Harvester an economic task at a reachable
  spice source. The same selected unit offers an explicit Return command
  to stop gathering and take a partial load back.

### System behaviour genes

- `SYS-549`: gather a finite world resource into a carried quantity,
  route the Harvester back to the compatible building and make the load
  available to the House through delivery.
- `SYS-2450`: the accepted load is processed into spendable credits during
  docking. The Refinery reports storage separately, and excess cargo on
  a later trip can be lost when there is insufficient room.

### Constraint genes

No separate constraint gene is admitted. Vehicle fullness, compatible
drop-off and room for spice are parameters of gathering and processing.

### Information genes

- `INF-837`: selected-vehicle fullness and job, selected-Refinery Holds
  and Max, and the global spendable balance give different kinds of
  information before, during and after delivery.

### Objective genes

- `OBJ-466`: the briefing sets a credit-denominated production goal.
  A completed delivery can narrow the gap while the scenario remains
  active, as the initial sub-threshold result demonstrates.

### Time genes

No separate time gene is admitted. The extraction and processing durations
are part of their live transitions. No independent timer was scoped.

## Reproducible transitions

| Before | Action | Observed resolution | What it establishes | Claim |
| --- | --- | --- | --- | --- |
| The Mentat has stated the target, then the live mission begins | Read the initial Credits display before building | The field view appears with 999 credits shown and no Refinery in the surveyed base | The starting purchasing balance exists independently of the first recorded processed load | D2-002 |
| The Harvester is assigned to a spice patch with 311 credits shown | Observe the selected worker during harvesting | Its fullness increases from 48% to 58%, with no change in Credits | Carried spice is not yet spendable | D2-003 |
| The Harvester still has room and the Return command is available | Select Return during the harvest | The displayed load reaches 60% as it heads back. Credits is still 311 at the start of docking | The player can initiate a partially loaded return before income posts | D2-003 |
| The loaded Harvester docks at the Refinery | Inspect the receiving building and wait for unloading | Credits settles at 731 and Holds at 726. The Harvester leaves and play continues | Receipt processes the cargo into funds. Storage, money and mission completion remain distinct | D2-004 |
| A separate return is underway later in the same mission | Observe delivery and the following outcome screens | Credits reaches 1,005 with a storage warning. The success sequence follows, and the report shows 552 harvested spice | Exceeding the displayed production target can be followed by success with a different results statistic | D2-005, D2-006 |

## Strategic and experiential structure

- A partial return brings forward the next income at the cost of a
  smaller load. Distance to the Refinery determines travel before
  processing can start.
- Compare the held cargo and the current balance before judging when
  the House can pay for another action.
- The destination has finite storage. The later overflow makes headroom
  relevant even when the vehicle can bring more material back.

## Replay and variation

- Reproduce the first Atreides mission in the original North American
  DOS ruleset with the Refinery active. Select the Harvester on the
  adjacent spice field and wait for a nonzero partial load.
- Use Return before the load is full. Watch the credit display before docking,
  through its rolling update, and after the Harvester leaves. Read Holds
  separately after selecting the Refinery.
- The exact recorded balance change is 420 credits on that trip.
  The trace does not control the harvest field, tick timing or exact starting
  balance across alternate routes.

## Adjacent systems and history

- The separate 1,005-credit finish demonstrates an overflow edge. It is
  outside the selected ordinary trip. Neither the nominal storage maximum
  nor the final Spice Harvested statistic equals the displayed final credit
  balance.
- Version-dependent aircraft logistics, alternate victory conditions,
  storage distribution and exact surplus conversion remain outside this
  analysis. The captured initial balance is not evidence for a route
  that wins using only starting capital.

## Normalised genome

| Type | Active gene IDs | Scope |
| --- | --- | --- |
| Action | `ACT-318` | Assign the selected Harvester an economic task and control its return |
| System behaviour | `SYS-549`, `SYS-2450` | Carry finite spice to the Refinery and process accepted cargo into credits |
| Constraint | none | Compatible drop-off and available storage already bound the processing rule |
| Information | `INF-837` | Distinguish vehicle cargo, facility stock and spendable cash |
| Objective | `OBJ-466` | Advance the scenario's credit goal through processed production |
| Time | none | The live work durations belong to the scoped system rules |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `996` (`GAME-0001`–`GAME-0996`).
- Exact genome matches: none.
- Tied near matches: `GAME-0701` — Warcraft II: Tides of Darkness (`2 / 19 = 0.105263`); `GAME-0777` — Age of Empires (`2 / 19 = 0.105263`).
- Supported combination subsets: none.
- Scan date: 2026-12-11.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0701` Warcraft II: Tides of Darkness | `ACT-318`, `SYS-549` | Both task a live worker to a finite resource and return it to a valid building. Warcraft II applies separately typed gold and lumber toward building and force requirements. The Dune II sample uses one docked spice load for currency and a scenario credit target. | Near, `0.105263`. |
| `GAME-0777` Age of Empires | `ACT-318`, `SYS-549` | A selected worker moves material from a finite source in both samples. The Age of Empires sample uses distinct stocks for a population, building and age requirement; here a partial load becomes spendable currency via the Refinery and advances an economic scenario goal. | Near, `0.105263`. |

- New genes: `SYS-2450`, `INF-837`, `OBJ-466`.
- Classification result: `New gene`.
- Evidence and reasoning: the assigned gather-and-deposit loop already
  exists in the corpus. The docked processing, independent information
  readings and spending-balance production goal add observed boundaries.

### Preserved research notes

- New genes: `SYS-2450`, `INF-837`, `OBJ-466`.
- Classification result: `New gene`.
- Evidence and reasoning: the assigned gather-and-deposit loop already
  exists in the corpus. The docked processing, independent information
  readings and spending-balance production goal add observed boundaries.

## Taxonomy impact

- Registry changes: three Active genes and two reused genes.
- Taxonomy-change record: [Taxonomy Change 733](../../../research/taxonomy-changes/TAXONOMY_CHANGE_733.md).
- Candidate terms: docked credit conversion, three economy readings,
  and a production goal expressed in credits.

## Negative results

- Live gathering increased load but did not change the balance.
- The first unload finished below the goal and did not settle the mission.
- The footage does not establish a fixed conversion per displayed percent,
  a literal exact terminal check at the displayed target, or the exact
  quantity lost to overflow.
- No verified combination is a proper subset of the scoped genome.

## Delta summary

Scope: one partial load, its ordinary processing, and the relationship
between the displayed account and the first Atreides mission objective.

## New facts

- [Observation | Corroborated | High] A partially loaded Harvester can be
  recalled, adding credit after docking instead of at extraction.
  The observed nonterminal delivery runs from 311 to 731 credits. D2-003–D2-004.

## New genes

- [Observation | Corroborated | High] `SYS-2450`, `INF-837`, `OBJ-466`.

## New combinations

- [Observation | Direct | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_733`.

## New questions

- At what exact internal time does v1.00 evaluate the credit threshold,
  and how much material can be accepted by the existing storage at that time?

## Next recommended game

- [Hypothesis | Limited | Medium] *Rotaeno*, full 2022 iPhone release.
- Optimisation criterion: trace one rotation note from its cue through judgement.
- Expected information gain: distinguish orientation and timing in one note.
