---
game_id: GAME-0862
slug: house-flipper-2
game_title: "House Flipper 2"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-164
    - ACT-1038
  system:
    - SYS-735
    - SYS-2256
    - SYS-2257
  constraint: []
  information:
    - INF-480
  objective:
    - OBJ-421
  time: []
---

# Game: House Flipper 2 — bag the entrance litter and settle the first job

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The property, waste objects, disposal bin and captured payout are parameters.

## Analysis scope

- Version / ruleset: commercial North American PlayStation 5 base
  game, UP5167-PPSA11332_00-HOUSEFLIPPER02US, English interface,
  released April 10, 2024. This packet uses launch-period rules
  documented in April 11 PS5 footage. Exact executable and entitlement
  of the recorded session were not inspected.
- Structured target: `PLAT-PLAYSTATION-5`. Single-player Story Mode,
  first job, So you wanna be a house flipper?, at the Peaceys' property.
- Entry: the job is accepted and the player has reached the entrance.
  Loose litter is scattered on the front path and an outdoor bin is
  nearby. The collection tool and the job's current quest display are
  available. Start with the open bag while loose items remain.
- Primary decision loop: select Collecting trash, use Flipper Sense if
  necessary, address reachable litter, and consult the local count while
  the bag fills. Close and dispose of the bag separately. Continue other
  work as needed until finishing is permitted and choose when to settle.
- Positive terminal: a loose item leaves the path and advances the Trash
  objective before its filled bag goes into the bin. Bin disposal is
  a separate transition. The job finishes after the player's explicit
  command. The captured result shows two stars and 2,113 coins.
- Negative branch: with a different tool selected, a rubbish collection
  action is not offered. A missed throw leaves a bag the player can
  retrieve, as the tutorial states. The player can keep working after
  Finish job is enabled. The scope does not establish a rule requiring
  every bag to reach the bin for job eligibility.
- Excluded: weight or distance formulas, exact bag capacity, grades
  beyond the first job, cleaning and selling procedures, perks, property
  purchases, Sandbox, multiplayer, DLC, later patches and other platforms.
- Direct-play status: no personal PS5 session. Sampled launch-period
  video frames in the background without audio, including official
  in-game tutorials, count changes, bag handling and final payment.
  Checked firsthand guides for disposal and the one-star finish floor.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| HF2-001 | The commercial PS5 base game was released April 10, 2024. The attached PS5 launch-period run presents its first Story Mode job. | Observation | Corroborated | High | P1, P2, W1 04:05–05:00 and video description. |
| HF2-002 | The tool menu selects a current operation. Collecting trash addresses loose eligible items, and Flipper Sense highlights current quest objects relevant to that tool. Quests exposes the local category and overall job progress. | Observation | Corroborated | High | W1 04:15 Job basics, 05:10–05:40 and 05:35 Collecting trash, S1. |
| HF2-003 | Eligible ground rubbish disappears and the local Trash count falls while the collection bag is still open. Bin delivery is later. | Observation | Direct | High | W1 about 05:10–05:30, the path and open bag before and after multiple collections. |
| HF2-004 | Finite fill leads to a closed bag that can be carried or thrown to an open outdoor bin. The tutorial describes retrieving a missed bag. A closed bag is shown well before settlement. | Observation | Corroborated | High | W1 about 05:40 Collecting trash, 06:44–06:49 bag carried to the open blue bin and no longer held, 18:55 carried bag, S1, S2. |
| HF2-005 | One star is enough to permit finishing the first job. Further work is possible while Finish job is offered. The footage proceeds with work after the prompt appears. | Observation | Corroborated | High | S2 The Fast and the Cleanest; S3 completion floor; W1 18:20–25:33. |
| HF2-006 | The ordinary finish action leads to the result, then returns to normal progression. This run's outcome shows two stars and 2,113 coins. | Observation | Direct | High | W1 about 25:35–26:45, result, loading and the next message. |

## Basic data

- Origin: Frozen District. PS5 commercial launch April 10, 2024.
- Platform and product: PlayStation 5, North American digital
  UP5167-PPSA11332_00-HOUSEFLIPPER02US.
- Mechanical family: `FAM-003` for transforming a bounded property
  state through ordered legal local actions, from loose litter
  through accepted collection and disposal.
- P1: [PlayStation Store base product](https://store.playstation.com/en-us/product/UP5167-PPSA11332_00-HOUSEFLIPPER02US),
  date, publisher, platform and Story Mode overview. Its current
  co-op and edition offerings do not define the 2024 sample.
- P2: [Frozen District console release statement](https://www.gamespress.com/en-US/Frozen-District-Releases-Spring-Update-for-House-Flipper-2-with-New-Tr),
  dated March 6, 2024. It identifies April 10 as the launch and
  explains why the console rules include the two preceding updates.
- W1: [Grubmagnet Gaming's April 11 PS5 run](https://www.youtube.com/watch?v=qs6fzyy-0Yg).
  The evidence includes Job basics and Collecting trash tutorial
  frames, remaining entry-path waste while the bag is open, closed
  bag logistics and a separately recorded final result.
- S1: [Cande Maldonado's firsthand PS5-control walkthrough](https://dotesports.com/house-flipper/news/house-flipper-2-how-to-complete-peaceys-family-home),
  April 10, 2024. The trash section explains R2 pickup, holding
  R2 to close, use of the front-yard bins and L1 highlighting.
- S2: [Knoef firsthand PS5 Trophy Guide](https://knoef.info/trophy-guides/ps5/house-flipper-2-trophy-guide/).
  The Fast and the Cleanest documents a one-star finish of this
  particular job. Trick Shot corroborates throwing into an open bin.
- S3: [Prima's firsthand beginner account](https://primagames.com/gaming/beginner-tips-for-house-flipper-2),
  published during the earlier commercial PC release. One star
  permits ending before all jobs are done. Only corroborative.

## Mechanical decomposition

### State and objects

The job creates a finite set of loose waste objects, separate
from other props and stains. The equipped bag has a fill state
and can become an independent closed package. A compatible bin
can receive the package. The quest display separates the local
counter from live total star progress.

### Actions and controls

Move around the front path with direct control. Select Collecting
trash from the wheel. Press L1 to use the tool-sensitive detection
pulse if an eligible target is difficult to see. Address rubbish
and press R2 to collect. Close a filled bag, carry it to the outdoor
bin or throw it into the opening, and retrieve a miss when needed.
Select Finish job separately once the rating allows it.

### Rules, constraints and timing

The active tool selects the relevant operation and target class.
An accepted pickup removes the waste from the scene, fills the bag
and changes the counter without waiting for delivery. The sealed
package leaves the world when accepted by its bin. One star allows
settlement and does not by itself terminate the job. No elapsed-time
deadline applies to the recorded ordinary job. The five-minute
trophy describes a separate optional challenge.

### Information and objectives

The Quests panel gives the local task and remaining quantity.
Flipper Sense briefly marks quest objects that match the active
tool. The overall stars and Finish job prompt indicate settlement
eligibility. Closing a bag, emptying the visible path and accepting
the contract result are different outcomes.

## Reproducible transitions

| Before | Action or read | Result and basis | Claim |
| --- | --- | --- | --- |
| Arrival, front path covered in litter | Inspect Job basics, choose Collecting trash | The open bag replaces the previous tool, and the reachable litter can now be collected. Job basics explains the tool menu and highlights. | HF2-001, HF2-002 |
| Loose entry-path objects, open bag | Address and collect eligible items | The remaining Trash count drops and visible objects leave the path while the bag stays open. W1 around 05:10–05:30 shows this before disposal. | HF2-003 |
| A filled bag has been closed | Carry or throw it to the open outdoor bin | At about 06:47 the player delivers the closed bag to the open blue bin, and the bag is no longer held. The tutorial specifies retrieval if a throw misses. The check is independent of the already recorded loose pickups. | HF2-004 |
| The finish prompt is present, additional work remains | Keep working under the same contract | W1 shows additional work while the prompt remains available. The one-star minimum is documented for the first job. | HF2-005 |
| Player chooses Finish job | Read the end and return | W1 around 25:38 shows Job finished!, two stars and 2,113 coins. Loading and normal Story Mode appear afterwards. | HF2-006 |

## Strategic and experiential structure

Act on nearby litter before spending time moving a package to a
bin. Read the local count for missed items and use the highlight
pulse with the relevant tool. Once finishing becomes available,
choose whether to settle or continue for higher credit. The
visible room state and the overall job result answer distinct questions.

## Replay and variation

Start the released PS5 Story Mode job and compare the open bag's
local counter before and after picking up one eligible item. Use
the tutorial's collection tool, not the cleaning or selling tool.
When the bag fills, compare its closed carry state with the initial
held tool and use its bin. Compare the first available Finish job
state with a longer attempt. Check the separate confirmation and
grade. Exact object weights, grade thresholds above one star and
payout at different completion levels remain unmeasured.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-164`, `ACT-1038` | Direct movement, one current tool and addressed pickup into a bag. |
| System Behaviour | `SYS-735`, `SYS-2256`, `SYS-2257` | Tool-sensitive survey, fill and local count, separate disposal. |
| Constraint | None | Item eligibility and bag capacity are part of the selected collection rule. |
| Information | `INF-480` | Quests exposes the current authored work and its local count. |
| Objective | `OBJ-421` | Enough work to permit finishing, separate confirmation and graded payment. |
| Time | None | No required countdown or expiry within the chosen route. |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `861` (`GAME-0001`–`GAME-0861`).
- Exact genome matches: none.
- Tied near matches: `GAME-0413` — Ape Escape (`2 / 14 = 0.142857`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0413` — Ape Escape | `ACT-008`, `ACT-164` | Both move an avatar and switch the available tool. Ape Escape tracks moving monkeys, captures enough with the net and advances its stage. House Flipper 2 selects static litter, fills a bag, credits pickup before disposal and permits a separate graded finish. | Near, `0.142857` |

## Taxonomy impact

Reuse four rules for navigation, tool selection, local survey and
objective information. Isolate addressed waste collection, fill-linked
credit, separate bin disposal and minimum-rating settlement. See
[Taxonomy Change 601](../../../research/taxonomy-changes/TAXONOMY_CHANGE_601.md).

## Adjacent systems and history

Other work at this property contributes to the star progress.
Scope does not infer how much each operation adds or that cleanup
alone will always reach a threshold. Upgrades to bag capacity
with later perks and coprogression in co-op remain outside
these launch-period rules.

## Delta summary

One visible object can be off the floor and credited before the
waste package is disposed of. A job can also qualify to finish
before the player chooses settlement.

## New facts

- The local count can fall with the bag still open.
- Disposal and task credit are separate transitions.
- The game offers an explicit finish action before maximum grade.

## New genes

- `ACT-1038`, `SYS-2256`, `SYS-2257` and `OBJ-421`.

## New combinations

- None. No verified proper subset matched.

## Taxonomy changes

- Four additions and four reuses. Existing signatures stay intact.

## Negative results

- No personally executed PS5 session or exact capture build.
- No independent test of finishing with a sealed bag left behind.
- No fixed formula for reward, capacity or rating contribution.

## Follow-up

On a verified console build, compare the same eligible pickup
with and without its eventual bin disposal. Record the counter,
bag state and a separate closeout after the first star.
