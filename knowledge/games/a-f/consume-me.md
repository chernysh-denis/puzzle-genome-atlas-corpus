---
game_id: GAME-0938
slug: consume-me
game_title: Consume Me
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-026
  system:
    - SYS-2366
    - SYS-2367
  constraint:
    - CON-001
    - CON-039
  information:
    - INF-119
    - INF-804
  objective: []
  time: []
---

# Game: Consume Me — One lunch and the rest of the day

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The arrangement on the plate changes the decisions that follow lunch.
Covering a marked square and staying within the game's Bites target
are separate conditions.

## Analysis scope

- Version / ruleset: full English Steam release for macOS, 24 September
  2025. Scope an ordinary early summer day after the precise lunch grid
  has been introduced and before the later school routines.
- Structured analysis target: `PLAT-MACOS`. The standard at-home lunch
  uses supplied food pieces. Select a run using the ordinary supply,
  without a held substitute or an active discard opportunity.
- Entry: the daily schedule and to-do list are available and the day
  has the ordinary lunch and free-time segments. Plan one eligible
  chore for a free-time unit and one competing activity if time permits.
- Primary decision loop: read the marks and available shape. Orient
  and place the currently supplied food. Compare marked coverage and
  the Bites total. Read the resulting character gauges. Decide whether
  the remaining free time can still go to the planned task.
- Exit: lunch is settled and the first chosen post-lunch use of free
  time is recorded. There is no need to complete the chapter.
- Included: the displayed daily plan, required marked cells, ordinary
  piece supply and rotation, separate meal outcomes, and the cost of
  spending a discretionary time unit after lunch.
- Excluded: pre-tutorial placement, stored substitutions, giving food
  to the dog, clothing, clock extensions, exact numeric balance,
  chapter failure and retries, school meals and later rule changes.
- Direct-play status: no independent macOS execution. The release
  announcement, store listing and published full-release play reports
  establish the entry and outcome branches. No fixed board seed,
  exact numeric threshold equality or device timing was verified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| CM-001 | The paid full Steam release launched for PC and Mac on 24 September 2025. The studied summer routine contains lunch and discretionary activities. | Confirmed | Corroborated | High | P1–P3; S1 |
| CM-002 | In the precise lunch minigame the player rotates and positions supplied food shapes on a fixed grid. The ordinary food supply varies, as do the marked hunger spots. Without a substitute or discard option, position and orientation change while the current supplied piece stays the same. | Observation | Corroborated | High | P1; S1–S2 |
| CM-003 | Marked hunger spots and unmarked spaces are visible. Each piece has a Bites value. A piece can cover unmarked space without satisfying a marked spot there. | Observation | Corroborated | High | S1–S3 |
| CM-004 | Missing marked spots can leave Jenny hungry and affect Guts. A plate that covers the marks can still put her over the daily Bites target. A completed lunch can carry either shortfall into the day. | Observation | Corroborated | High | P1; S1–S4 |
| CM-005 | The daily plan has finite discretionary time. Chores and exercise have time costs, so taking exercise in that window competes with another planned activity. | Observation | Corroborated | High | P1–P3; S1, S2, S4 |

## Basic data

- Release / origin: Jenny Jiao Hsia, AP Thomson, Jie En Lee, Violet W-P
  and Ken “coda” Snyder. Published by Hexecutable in 2025.
- Platform: the English-language full macOS Steam edition.
- Mechanical family: `FAM-006`, spatial assembly and packing. The
  given piece and selected position decide which squares are covered.
- Primary sources:
  - **P1** [Official Steam release](https://store.steampowered.com/app/2359120/Consume_Me/),
    date, macOS requirements, the separate risks of underfilling and
    overfilling at lunch, and the finite schedule.
  - **P2** [Launch announcement](https://www.gamespress.com/GOBBLE-UP-THE-AWARD-WINNING-LIFE-SIM-RPG-CONSUME-ME-AVAILABLE-NOW-ON-S),
    distinguishes the commercial Mac release from the demo.
  - **P3** [Apple Developer interview with the creators](https://developer.apple.com/news/?id=y46hd2sn),
    distinguishes the schedule management from individual minigames.
- Secondary sources:
  - **S1** [RPGamer launch review](https://rpgamer.com/review/consume-me-review/),
    normal supply, rotation, displayed gauges, daily routine and
    price of discretionary tasks.
  - **S2** [Witch’s Review Corner full-release review](https://witchsreviewcorner.com/2025/10/22/consume-me-review/),
    the two forms of the meal minigame, variable shapes and marks,
    unmarked squares, outcome and schedule.
  - **S3** [Game Informer review](https://gameinformer.com/review/consume-me/a-delightful-diet-diary),
    per-piece Bites values and effect of uncovered marks.
  - **S4** [Siliconera review](https://www.siliconera.com/review-consume-me-gameplay-hammers-home-its-message/),
    marked-cell and intake conditions, with discretionary activity
    competing for the limited day.
- Claim IDs: CM-001–CM-005.

## Mechanical decomposition

### Action Genes

- `ACT-026`: rotate the current supplied piece and place it at
  an eligible offset in the grid.
- Claim IDs: CM-002, CM-003.

### System Behaviour Genes

- `SYS-2366`: settle marked coverage separately from summed
  Bites. An accepted plate can leave marked spots unfilled or
  exceed the Bites target, with distinct effects on the day.
- `SYS-2367`: debit an eligible activity's price from the
  remaining discretionary time for this day. A competing
  activity remains possible only if its cost can be met.
- Claim IDs: CM-003–CM-005.

### Constraint Genes

- `CON-001`: the plate keeps fixed, individually addressable
  cells throughout one lunch, including the marked positions.
- `CON-039`: placement consumes the currently supplied piece
  before another is available on this ordinary supply route.
  Discard and inventory branches are outside the entry conditions.
- Claim IDs: CM-002, CM-003.

### Information Genes

- `INF-119`: Jenny's current resources, including Guts and
  energy, are inspectable when deciding what to do next.
- `INF-804`: the tray distinguishes marked from ordinary squares
  and displays the Bites charge of the offered food. This exposes
  both placement usefulness and the separate resource cost.
- Claim IDs: CM-003–CM-005.

### Objective Genes

- No new objective added. Covering marks and watching the Bites
  target are the separate evaluations of one meal. The chapter's
  mandatory tasks and ending rules are outside the scope.
- Claim IDs: CM-004, CM-005.

### Time Genes

- No new clock rule added. The discretionary amount and its
  activity debits are treated as a System Behaviour. No wall
  clock deadline or calendar rollover is claimed here.
- Claim IDs: CM-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Ordinary summer day with schedule available | Read the to-do list and available free time | Identify an eligible chore and a possible competing discretionary activity | CM-001, CM-005 |
| First offered shape at lunch, with fixed marked and unmarked squares | Rotate and place the current shape | Its footprint covers addressed cells. The charge is the piece's Bites value | CM-002, CM-003 |
| Settled plate with one or more uncovered marked squares | Complete lunch | The missed marks can leave Jenny hungry even if the Bites total is below target | CM-003, CM-004 |
| Settled plate that covers every marked square and exceeds the target | Complete lunch | Satisfying the spatial condition does not erase the overage. The day can continue with that result | CM-003, CM-004 |
| Lunch complete with a competing task still on the list | Allocate an available free-time unit to a chore or exercise | The chosen task spends time and leaves less available for the alternative | CM-005 |

## Strategic and experiential structure

An unmarked space can help accommodate a shape without improving
marked coverage. A piece can solve an awkward patch of geometry
while carrying a higher Bites charge than another shape.
Leaving a marked position open has its own consequence even under
the target. The limited discretionary window makes the result
of lunch relevant to a separate scheduling choice.

## Replay and variation

Use the first ordinary at-home schedule after the game introduces
precise lunch placement. Record the to-do list and shown free time
before committing to an elective activity. Record the current
shape, cost and covered marks as each food piece is placed. Compare
a lunch with a missed mark to one in which all marks are covered.
If the displayed summary exceeds the Bites target, record that
separately. On reaching free time, select one eligible activity
and record the remaining units. The route identifies a visible
state, since the placement and sequence of offered pieces can vary.

## Adjacent systems and history

Discarding a piece to the dog or using stored food changes
the ordinary supply decision. Additional free-time sources change
the allowance. Later meals may use different controls and stakes.
None of these variants supplies a rule for the scoped lunch.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-026 | Orient and place the currently supplied piece |
| System Behaviour | SYS-2366, SYS-2367 | Settle two meal outcomes and debit a competing use of free time |
| Constraint | CON-001, CON-039 | Addressed plate cells and ordinary supply order |
| Information | INF-119, INF-804 | Current condition and the visible spatial and point costs |
| Objective | — | Meal outcomes bound the record |
| Time | — | Discretionary time is an activity resource within this scope |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `937` (`GAME-0001`–`GAME-0937`).
- Exact genome matches: none.
- Tied near matches: `GAME-0708` — Rampart (`2 / 15 = 0.133333`); `GAME-0937` — Final Fantasy Tactics Advance (`2 / 15 = 0.133333`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Rampart (GAME-0708)](../m-r/rampart.md) | ACT-026, CON-001 | Both put an oriented supplied footprint into fixed cells. Rampart uses repair pieces to enclose a keep under a phase deadline. Consume Me weighs marked coverage and a separate per-piece charge that persists into the day. | Near, `0.133333`. |
| [Final Fantasy Tactics Advance (GAME-0937)](final-fantasy-tactics-advance.md) | CON-001, INF-119 | Both have addressed cells and visible personal resources. The Soldier decides between a weapon hit and healing under a battle law. Jenny decides which spots to cover and which later tasks still fit her schedule. | Near, `0.133333`. |

## Taxonomy impact

- Add `SYS-2366` for independent marked coverage and
  piece-valued accounting, `SYS-2367` for activity-priced
  free time, and `INF-804` for the disclosed shape costs
  and marked subset. See
  [Taxonomy Change 675](../../../research/taxonomy-changes/TAXONOMY_CHANGE_675.md).
- Reuse four earlier genes. Existing game signatures are unchanged.

## Negative results

- `CON-141` requires exact full-board coverage. Ordinary cells may
  be left empty here and missed marks are evaluated as a result.
- `ACT-070` is free selection from a finite available stock. The
  studied route is the sequential supply without substitutes.
- `CON-802` limits one commitment per named phase. The ordinary
  free-time period instead permits multiple eligible actions if
  their prices fit the remaining allowance.
- No verified combination is a proper subset of the signature.

## Delta summary

One arrangement is evaluated along two independent channels.
The daily schedule can absorb an unfavorable lunch result by
spending opportunities otherwise available to chores or study.

## New facts

- [Observation | Corroborated | High] The supplied food has a
  shape and independent Bites value. Full coverage of the marks
  can coexist with exceeding the target (CM-002–CM-005).

## New genes

- [Observation | Corroborated | High] The game exposes a marked
  subset and piece price, resolves the two outcomes independently
  and settles priced choices in a limited daily period.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_675` separates
  partial marked-cell coverage with additive piece costs from
  exact cover, and a shareable time allowance from a single
  phase-spending commitment.

## New questions

- How does the exact Bites boundary behave at equality after lunch?
- How do stored items and discard opportunities change the supply?

## Next recommended game

- [Hypothesis | Limited | Medium] Mystical Ninja Starring Goemon
  on the original North American Nintendo 64 release.
- Optimisation criterion: continue the approved platform and era rotation.
- Expected information gain: trace one passage in which an acquired
  tool changes the set of reachable positions.
- Backlog impact: continue Selection 088 at its fifteenth game.

## Why this game

- [Hypothesis | Limited | Medium] A regular lunch and one free-time
  choice connect a small spatial puzzle to scheduling without
  treating a whole chapter as one mechanical decision.
