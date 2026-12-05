---
game_id: GAME-0856
slug: number-puzzles-sumbriska
game_title: "Number Puzzles: Sumbriska"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-1034
  system: []
  constraint:
    - CON-952
  information:
    - INF-001
    - INF-745
  objective:
    - OBJ-006
  time:
    - TIM-002
---

# Game: Number Puzzles: Sumbriska — Lantern Harbor board 2

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The three islands, paired contributions, board numbers and par are parameters.

## Analysis scope

- Version / ruleset: James Gray's English commercial iPhone App
  Store release, app 6829238551. Apple lists 1.0.1 dated November
  16, 2026 and iOS 18 or later. Initial release November 2, 2026.
  The bound is single-tide Lantern Harbor board 2, Gentle.
- Structured target: PLAT-IOS, iPhone App Store. The publisher's
  free Lighthouse Challenge offers twenty of the app's boards.
  Board 2 was run there to verify the shared puzzle state. Native
  result chrome, rewards and persistence are unverified.
- Entry: reach the second Lantern Harbor board. Start with three
  visible islands and their fixed bridges, in the original order
  Fern, Gull, Reed. Totals start at 3, 5 and 5. Targets are 6, 3
  and 4 respectively.
- Primary decision loop: use the required sum to decide which
  contribution faces an island. A tap swaps both ends of one
  bridge. Recompute both affected islands before choosing the
  next tap.
- Positive terminal: boundaries stay fixed and all three sums
  match simultaneously. The publisher's browser board confirms
  the result and offers board 3. The ordinary clear also accepts
  a longer three-flip route to the same state.
- Excluded: Two Tides, timed modes, Daily, later boards, paid
  regions, other platform editions and exact native policies for
  assistance, stars, saves and progression rewards.
- Direct-play status: no personal iPhone installation or native
  execution. The iPhone listing and developer-supplied screenshots
  establish product and board presentation. The exact puzzle
  graph and both accepted routes were verified in a muted background
  browser using the publisher's shared board. An independent
  enumeration reconstructs the solution using recorded edge values.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `SUM-001` | Apple's English release listing identifies the iPhone product, seller and availability. The publisher explicitly describes the browser route as twenty boards from the app. | Observation | Corroborated | High | P1, P2, P3. |
| `SUM-002` | Each existing bridge carries two fixed end values. Flipping assigns them to the opposite endpoints. Both island totals change with equal and opposite deltas, while adjacency stays fixed. | Observation | Corroborated | High | P1 screenshot 1, P3, P4, W1. |
| `SUM-003` | Current and target values are visible separately. An island can be matched while the board remains active. The iPhone practice screenshot also shows a derived breakdown in its Logic Lens. | Observation | Corroborated | High | P1 screenshots 1 and 4, P4, W1. |
| `SUM-004` | Two flips, Fern–Gull then Gull–Reed, produce 3/5/5 → 6/2/5 → 6/3/4 across Fern, Gull and Reed. One orientation satisfies all three targets. | Observation | Direct | High | W1 clean trial, P4 board 2 and independent enumeration. |
| `SUM-005` | Flipping Fern–Reed alone yields 4/5/4. Reed matches while the game continues. Undo restores 3/5/5. The browser still counts the applied extra flip, then accepts the same final state with three flips against par two. | Observation | Direct | High | W1 negative trial and settlement. |
| `SUM-006` | The ordinary puzzle advances its assignment through self-paced taps. Browser clearance at two flips displays a stronger result than the valid three-flip solve. Both offer the same successor. | Observation | Corroborated | High | P1, P4, W1. Browser labels and successor are execution evidence for that surface. |

## Basic data

- Origin: James Gray, Honest Little Apps, November 2026.
- Platform and form: released English iPhone app, App Store
  ID 6829238551. The developer also lists iPad support outside
  this unit's target.
- Puzzle family: FAM-001. A fixed finite graph requires solving
  coupled exact local sums.
- P1: [Apple App Store listing and iPhone screenshots](https://apps.apple.com/us/app/number-puzzles-sumbriska/id6829238551),
  for seller, product, compatibility and the bridge values
  depicted in native Practice.
- P2: [Apple Store metadata lookup](https://itunes.apple.com/lookup?id=6829238551&country=us),
  for the current version, release timestamp and screenshot set.
- P3: [Developer's Lantern Harbor Lighthouse Challenge](https://number-puzzles-sumbriska.rork.app/play),
  identifies the twenty hosted boards as boards from the app.
- P4: [Developer rules and working board 2 example](https://number-puzzles-sumbriska.rork.app/how-to-play),
  for the paired ends, immediate island sums and joint completion.
- W1: original research, developer's live Lighthouse Challenge
  on December 4, 2026. Fresh mobile-sized browser contexts each
  opened board 2 via board 1, then reproduced the two routes
  below. No account, purchase, sharing or native installation.

## Mechanical decomposition

### State and objects

The islands and bridge endpoints do not move. Each bridge has
two paired end values and two orientations. A vertex total adds
the values on its incident ends. The board displays one current
sum and one goal per island. The full answer is a tuple of three
orientations.

The recorded opening pairs are ordered by the named endpoints.

| Bridge | First endpoint value | Second endpoint value |
| --- | ---: | ---: |
| Fern–Gull | 1 | 4 |
| Fern–Reed | 2 | 3 |
| Gull–Reed | 1 | 2 |

| Island | Initial sum | Exact goal |
| --- | ---: | ---: |
| Fern | 3 | 6 |
| Gull | 5 | 3 |
| Reed | 5 | 4 |

### Actions and controls

Tap a bridge to swap its two numbers. Opposite ends still point
to the same two islands. A legal exploratory swap can worsen
some sums while improving others. Undo was available in the
browser trial and restored the assignment, with its previously
made flip still counted on that surface.

### Rules, constraints and timing

All three local equalities are required at the same time.
Fern's two incident bridges can contribute one of 1 or 4 and
one of 2 or 3. Only 4 + 2 makes 6. This fixes the Fern–Gull
bridge reversed and the Fern–Reed bridge as it was. Gull then
has 2 and needs one more, while Reed has 5 and needs one less.
Reversing Gull–Reed satisfies both. The sum across all islands
is always 13. There is no time pressure in the ordinary board.

### Information and objectives

Read each current value, goal, bridge direction and equality
mark. A match highlight is local. Full clearance requires all
targets, with an independent quality distinction for reaching
par in the browser. The five-island image in the App Store
shows equivalent native totals in a separate practice state.

## Reproducible transitions

Values below are totals in order Fern, Gull, Reed.

| Before | Action | Observed or documented result | Claim |
| --- | --- | --- | --- |
| 3/5/5 on a fresh board 2 | Compare the two contributions at Fern | Its only way to reach 6 uses 4 from Fern–Gull and 2 from Fern–Reed. | SUM-002, SUM-004 |
| 3/5/5 on a fresh board 2 | Tap Fern–Gull | 6/2/5. Fern matches, and Gull and Reed still require opposite corrections. | SUM-004 |
| 6/2/5 with Fern matched | Tap Gull–Reed | 6/3/4. The two-flip clear is displayed and board 3 is offered. | SUM-004, SUM-006 |
| 3/5/5 on a separate trial | Tap Fern–Reed instead | 4/5/4. Reed matches. The board remains unsolved. | SUM-005 |
| 4/5/4 after the exploratory flip | Undo, then repeat the two deductions | Undo restores 3/5/5. The same final 6/3/4 is accepted even after three counted flips. | SUM-005 |

## Strategic and experiential structure

Because a flip transfers value between two neighbours, a gain on
one side always has a cost on the other. A vertex with only one
feasible sum decomposition can fix several bridge orientations
before any guessing. A local match by itself leaves the rest
of the network to resolve. The ordinary puzzle does not need
the shortest path to accept the correct final assignment.

## Replay and variation

In a fresh browser context open the developer's Lantern Harbor
challenge. Clear board 1 with its single flip to reach board 2.
Trace the edge values and click Fern–Gull and Gull–Reed. Start
another fresh session to check the partial-match route and Undo.
For independent verification, enumerate all eight combinations
of bridge orientations. The only assignment meeting 6/3/4 has
Fern–Gull and Gull–Reed reversed. The browser recorded both
settlements. Exact app reward parity remains open.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-1034` | Reverse one pair of endpoint values on an existing bridge. |
| System Behaviour | None | The equal-and-opposite changes follow from the paired endpoint sum. |
| Constraint | `CON-952` | Enforce exact incident-end sums at fixed vertices. |
| Information | `INF-001`, `INF-745` | All current pairs, per-island sum, goal and live equality. |
| Objective | `OBJ-006` | Complete a jointly satisfying assignment. |
| Time | `TIM-002` | Ordinary sequential, self-paced board actions. |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `855` (`GAME-0001`–`GAME-0855`).
- Exact genome matches: none.
- Tied near matches: `GAME-0115` — Unpacking (`3 / 9 = 0.333333`); `GAME-0730` — A Little to the Left (`3 / 9 = 0.333333`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0115` — Unpacking | `INF-001`, `OBJ-006`, `TIM-002`: use visible state to finish a valid assignment in an unhurried sequence. | The bedroom requires assigning belongings to compatible supports and finding space. The three islands stay fixed and orientation transfers numerical contributions between given endpoints. | Near, `0.333333` |
| `GAME-0730` — A Little to the Left | `INF-001`, `OBJ-006`, `TIM-002`. | The bookshelf moves books along a row and celebrates two different ordering predicates. The island board has one simultaneous set of exact sums that shares bridge orientations across neighbours. | Near, `0.333333` |

## Taxonomy impact

Reuse three definitions. Add endpoint reversal, target sums of
incident endpoint values and local live equality feedback. See
[Taxonomy Change 596](../../../research/taxonomy-changes/TAXONOMY_CHANGE_596.md).

## Adjacent systems and history

The published game also describes Two Tides, paid regions and
timed and daily challenges. The developer's ordinary browser
mode and iPhone practice screenshot support the scope above.
The optional variants do not supply rules to this single-tide board.

## Delta summary

Contrary sums at linked vertices become a joint assignment by
reversing fixed bridge values. Full clearance follows agreement
at all vertices and accepts extra operations.

## New facts

- One bridge flip changes the two endpoint sums in opposite directions.
- A single satisfied island does not settle the board.
- The ordinary board can clear both at and above par in the publisher's browser implementation.

## New genes

- `ACT-1034`, `CON-952` and `INF-745`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Three additions and three reuses. Earlier signatures remain unchanged.

## Negative results

- No native installation or app result and persistence parity confirmation.
- No requirement to add, remove or reshape bridges.
- No requirement for a three-star result as a condition of ordinary browser clearance.

## Follow-up

Repeat board 2 in the released iPhone app to record the native
result panel and compare its move count after Undo.
