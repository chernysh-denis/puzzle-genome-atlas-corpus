---
game_id: GAME-0860
slug: bella-and-pan
game_title: "Bella and Pan"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-1036
  system:
    - SYS-2252
    - SYS-2253
    - SYS-2254
  constraint: []
  information:
    - INF-001
  objective:
    - OBJ-006
  time: []
---

# Game: Bella and Pan — choose the missing number at River Crossing

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The expression, choices, trail location, characters and currency are parameters.

## Analysis scope

- Version / ruleset: English commercial iPad App Store release,
  Apple app ID 6795701835, minimum iPadOS 26.0. Apple lists original
  release September 15, 2026 and current version 1.5.5, dated
  November 21, 2026. Apple reports an age-rating update for that
  version. The developer stills do not identify their build.
- Structured target: `PLAT-IPADOS`, regular Adventure play in
  Willow Valley. One addition question at River Crossing.
- Entry: the release materials show `6 + 1 = ?` with three visible
  choices, 7, 10 and 12. The player may ask for worked steps.
- Primary decision loop: evaluate the prompt, tap a candidate and
  use the result to either finish the item or try again.
- Positive terminal: 7 satisfies the shown expression. The
  developer's current rules say a correct answer counts as solved,
  grants Adventure Coins and advances the explorer along the trail.
  The correct retry also advances. The exact local transition is
  a reconstruction from the pictured question and documented rule.
- Negative branch: 10 or 12 fails the equality and counts as an
  attempt. The documented scoring permits subsequent completion
  and some reward, with no Pace credit for that item after an error.
- Excluded: full chapter clearance, Kiko and Brooklyn bonus
  challenge rules, exact chapter score, question generation and
  sequencing, other difficulty paths and the Watch, iPhone and
  Mac editions. The earlier browser prototype is outside this scope.
- Direct-play status: no personal iPad session. Inspected released
  product metadata, authentic developer iPad stills and help. The
  specific button press and successor state were not captured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| BP-001 | BKRXY LLC's commercial iPad Adventure is available under ID 6795701835. The current build in Apple metadata is 1.5.5. | Observation | Direct | High | P1, P2. |
| BP-002 | The River Crossing still shows six plus one and mutually exclusive choices 7, 10 and 12. The answer is supplied by choosing a number. | Observation | Corroborated | High | P3 illustrated iPad screen and How kids play. |
| BP-003 | A correct answer advances the explorer and earns Adventure Coins. A wrong response counts as an attempt and a correct retry still satisfies the question. The result for tapping 7 in the depicted prompt follows from the equation and the documented rule. | Observation | Corroborated | High | P3, P4. Exact 7-to-successor sequence reconstructed. |
| BP-004 | After a wrong answer the successful retry earns Math credit and one coin. Regular question Pace depends on a correct first attempt and its answer time. Movement, dialogue and pauses do not count toward it. | Observation | Direct | High | P4. Scoring rules for new Adventures. |
| BP-005 | Chalk opens the current question's replayable working. Try it or Close returns to the same item, with attempts, coins and progress unchanged. Help pauses answer timing. | Observation | Corroborated | High | P3 illustrated help for a different equation, P5, P6. |

## Basic data

- Origin: BKRXY LLC, 2026.
- Platform and form: English iPadOS application through the
  commercial App Store, version 1.5.5 in the current lookup.
- Mechanical family: `FAM-004` for matching one supplied number to
  the computed value of the visible expression.
- P1: [Apple product page](https://apps.apple.com/us/app/bella-and-pan/id6795701835).
- P2: [Apple product metadata lookup](https://itunes.apple.com/lookup?id=6795701835&country=us),
  US lookup checked 2026-12-04. The build date and minimum OS support
  come from the returned record. The requirement is also listed
  for iPad in the Apple product compatibility section.
- P3: [Developer game guide](https://bellaandpan.com/game),
  the River Crossing iPad still with visible number choices and
  a separate bridge help still. The played example pictured with
  Kiko greeting the player does not identify the answered prompt.
- P4: [Developer parent guide, scoring](https://bellaandpan.com/parents#scoring).
  Correct retries still credit Math and Coins without Pace.
- P5: [Developer parent guide, learning help](https://bellaandpan.com/parents#learning-help-title).
  Replay, drag to review and return to the same question.
- P6: [Developer changelog](https://bellaandpan.com/changelog#week-2026-10-26),
  shipped help in October, including no change to attempts, Coins,
  scoring rules or progress. The November 2 entry describes the
  chalk affordance on iPad and iPhone.

## Mechanical decomposition

### State and objects

One arithmetic expression has one empty answer slot. All three
candidates are offered together. The current answer history and
elapsed response time affect pending rewards. Trail progression
and the score channels are distinct parts of the Adventure.

### Actions and controls

Tap a candidate number to try it. The chalk button opens an
optional worked explanation for the current calculation. Replay
or drag the timeline to revisit its steps. Choose Try it or Close
to return and submit an answer in the ordinary choice interface.

### Rules, constraints and timing

The required value is the exact total. A mismatch incurs another
attempt while leaving completion possible. A correct retry
settles the question without Pace credit. Timing during help is
paused. The help example `12 + 5 × 2` documents working on a
different item and does not establish an operator-precedence
mechanic for the selected addition.

### Information and objectives

The complete local expression and offered candidates are visible.
Optional working can make the expression easier to evaluate. The
question is cleared by supplying its correct result. Reward size and
speed credit do not define whether a valid answer clears it.

## Reproducible transitions

| Before | Action or read | Result and basis | Claim |
| --- | --- | --- | --- |
| An early River Crossing prompt is active | Read the offered expression and responses | The iPad still shows `6 + 1 = ?` with 7, 10 and 12. | BP-002 |
| The expression is waiting for an answer | Open the chalk help, review its working, and return | The documented help restores the same unresolved question and excludes this interval from answer timing. Its UI is illustrated using a different equation. | BP-005 |
| The blank is unresolved | Choose 10 or 12 as a negative case | Both fail the equality. Under the documented policy a wrong attempt is recorded and the item remains unresolved. | BP-003, BP-004 |
| The same expression is active | Choose 7 | Six plus one equals seven. Under the documented policy the question is solved and travel continues. A correct retry credits Math and one coin, with no Pace. | BP-003, BP-004 |

## Strategic and experiential structure

Read all candidates and solve the visible equation before tapping.
Ask for replayable working when that is helpful. A first-try solve
can retain a speed reward. A mistake changes the reward breakdown,
but the player can still answer correctly and keep exploring.

## Replay and variation

In the commercial iPad Adventure, reach River Crossing and select
a regular addition prompt. Record the operands and choices before
tapping. If the displayed prompt is the pictured six plus one,
select seven. Repeat on a comparable regular question with an
incorrect attempt before the correct one to check the two reward
branches. Open and close help before answering to verify the
unchanged item. The exact sequence position of this pictured
prompt and repeatability of the number draw are unverified.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-1036` | Tap one of three displayed answers for the one blank. |
| System Behaviour | `SYS-2252`, `SYS-2253`, `SYS-2254` | Apply the exact equality and advance on success, provide replayable help, settle the three reward channels. |
| Constraint | None | Equality and response history are carried in the evaluation rules. |
| Information | `INF-001` | Both operands, operation and all three options are visible. |
| Objective | `OBJ-006` | Fill the single missing result with its correct value. |
| Time | None | Timing affects Pace and pauses in help. No separate deadline for the chosen question is asserted. |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `859` (`GAME-0001`–`GAME-0859`).
- Exact genome matches: none.
- Tied near matches: `GAME-0115` — Unpacking (`2 / 10 = 0.200000`); `GAME-0730` — A Little to the Left (`2 / 10 = 0.200000`); `GAME-0825` — Islands of Insight (`2 / 10 = 0.200000`); `GAME-0856` — Number Puzzles: Sumbriska (`2 / 10 = 0.200000`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0115` — Unpacking | `INF-001`, `OBJ-006` | Revises placement of multiple physical belongings. Bella and Pan commits one number immediately and reopens the choice on an error. | Near, `0.200000` |
| `GAME-0730` — A Little to the Left | `INF-001`, `OBJ-006` | Rearranges a visible object layout. Bella and Pan evaluates one displayed expression and records separate attempt-based rewards. | Near, `0.200000` |
| `GAME-0825` — Islands of Insight | `INF-001`, `OBJ-006` | Revises marks under interacting spatial and numerical clues. Bella and Pan exposes the answer candidates for a single equality and advances its story when it is solved. | Near, `0.200000` |
| `GAME-0856` — Number Puzzles: Sumbriska | `INF-001`, `OBJ-006` | Rotates linked values to satisfy all island sums collectively. Bella and Pan checks one arithmetic value without rearranging any operands. | Near, `0.200000` |

## Taxonomy impact

Reuse full local visibility and completion of a finite answer
assignment. Add direct submission from a fixed set of values,
evaluation that resumes travel, a state-preserving worked
explanation and first-attempt pace eligibility. See
[Taxonomy Change 599](../../../research/taxonomy-changes/TAXONOMY_CHANGE_599.md).

## Adjacent systems and history

Optional dialogues and bonus character questions have their own
rules. The Adventure's full result has separate Math, Coins and
Pace components and retains older scores under their own rules.
The October and November help improvements pertain to the
commercial iPad and iPhone path.

## Delta summary

One visible arithmetic answer settles local story progression.
Help can be entered and left before submission. An incorrect
response changes the later reward while preserving a path to solve.

## New facts

- Three numbers are supplied for the displayed six-plus-one item.
- A documented correct retry clears the question but earns no Pace.
- The replayable working pauses answer timing without crediting a solve.

## New genes

- `ACT-1036`, `SYS-2252`, `SYS-2253` and `SYS-2254`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Four additions and two reuses. Prior signatures remain unchanged.

## Negative results

- No native iPad run or exact screenshot-build identification.
- No evidence that the greeting in the still follows the pictured equation.
- No fixed order of question draws or full chapter score asserted.

## Follow-up

On a device with verified version 1.5.5, record one full and
one retry transition, including the visible attempts, coin change
and speed credit. Check help entry and return on that same prompt.
