---
game_id: GAME-0869
slug: cobalt-core
game_title: Cobalt Core
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-125
    - ACT-1044
  system:
    - SYS-087
    - SYS-163
    - SYS-940
    - SYS-2269
  constraint:
    - CON-094
  information:
    - INF-003
    - INF-753
  objective: []
  time:
    - TIM-005
---

# Game: Cobalt Core — step out of the forecast cannon column

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The ship, named tutorial cards, damage amount and controller labels are
parameters of the scoped encounter.

## Analysis scope

- Version / ruleset: English commercial Nintendo Switch release, published
  by Brace Yourself Games on November 8, 2023. Structured analysis target:
  `PLAT-NINTENDO-SWITCH`. W1 shows the Nintendo control labels and tutorial.
  The recording does not establish the installed update number, store region
  or whether a Switch or a Switch-compatible successor was used.
- Packet: the second player phase of the opening CCD-19 “CICADA” Drone
  tutorial encounter, with Dizzy, Riggs and Peri. Start when the new hand,
  three Energy and the red five-damage cannon preview appear. The prior
  blocked shot is a comparison for the defence rule.
- Primary decision loop: read the forecast column and current hand. Pay one
  Energy to play Basic Dodge and gain one Evade. Spend that Evade through a
  separate ZR move one column right. Other affordable cards may resolve before
  End Turn. On End Turn, the pending cannon fires down its marked column
  through the space vacated by the ship.
- End: the beam passes beside all player ship parts, health remains intact
  and the next hand and restored Energy are offered. The drone's later
  defeat is outside this packet.
- Included: shared card costs, the distinct Evade conversion and direction,
  the concealed draw order and turnover, the effects and draws shown in the
  same player phase, shield protection on an aligned shot and the displayed
  pending shot before and after repositioning.
- Excluded: route selection, later fights and enemy routines, deck drafting,
  alternate starting ships and crew, upgrade choices, unattended timing,
  other weapons or intercepting objects, and exact maximum hand, movement
  extent or defence values outside this tutorial.
- Direct-play status: no personal Switch session. Reviewed muted frame
  samples from the attributed Nintendo gameplay recording. Controller
  labels and card tooltips supply evidence of the actions. The exact build,
  save seed and button telemetry were not independently measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| COB-001 | Rocket Rat Games' commercial Nintendo Switch release dates to November 8, 2023 and uses single-axis ship combat. | Confirmed | Corroborated | High | P1, P2. |
| COB-002 | Player cards charge a shared Energy budget. Basic Dodge costs one and adds one Evade, while spending a point of Evade moves the whole ship one column using a distinct direction input. | Observation | Corroborated | High | W1 0:48–0:52, 1:09–1:22 and 1:39–1:42. P1, P2. |
| COB-003 | The warning originates at the firing part and marks one projected column and damage. Right displacement leaves that column empty at the receiving row. End Turn resolves the beam in the original column and it misses. | Observation | Direct | High | W1 1:09–1:39. P1, P2 corroborate the spatial premise. |
| COB-004 | Card effects and resource changes settle during the player phase. Draw Shot shows an attack followed by two draws of previously concealed cards. The ordinary end of the phase clears the remaining hand and the next phase opens with new cards and three Energy. | Observation | Direct | High | W1 1:22–1:49, card text and pile counters. |
| COB-005 | In the preceding aligned exchange, ordinary shield prevents damage reaching the hull. An aligned hit and a shot through empty space are mechanically different. | Observation | Direct | High | W1 0:55–1:09, Shield and Temp Shield tooltip. P1 describes raising shields and dodging as distinct defences. |

## Basic data

- P1: [Nintendo eShop listing](https://www.nintendo.com/en-ca/store/products/cobalt-core-switch/)
  verifies full release, platform, orders through cards, dodging and weak
  parts in one-axis combat.
- P2: [Brace Yourself Games press kit](https://braceyourselfgames.com/press/cobalt-core/)
  verifies release identity and describes dodging, cannon alignment and the
  single-axis design.
- W1: [Ngulique’s Nintendo Switch opening gameplay](https://www.youtube.com/watch?v=30ed-YLRVnc).
  The opening shows the named drone, a first shielded exchange, a separate
  card gain and Evade spend, the shifted position and a miss. This is
  documentary gameplay evidence from video frames, without audio.
- Family: `FAM-009`, because the threat discloses an affected position and
  the player gives up payment and changes alignment to counter it before
  the enemy phase.

## Mechanical decomposition

### Action Genes

- `ACT-125` — Commit one held effect card. Basic Dodge grants a resource,
  Draw Shot performs an attack and draws, and Block Shot effects resolve in
  the committed order. They consume printed Energy. COB-002, COB-004.
- `ACT-1044` — Spend one stored Evade on a dedicated left or right
  command. The hull and all mounted parts move together one column.
  The observed direction is right. The left control is shown in the
  tutorial tooltip. COB-002–COB-003.

### System Behaviour Genes

- `SYS-087` — Turn over the remaining hand across End Turn and open the
  next player phase with newly drawn cards. An immediate named draw is a
  card effect and does not advance the phase. COB-004.
- `SYS-163` — Resolve each played card's effect clauses before taking
  the next command. Draw Shot's attack and draw are distinct effects of
  one payment. COB-004.
- `SYS-940` — A shot that intersects a ship part can debit protective
  shield before the hull. The shield branch differs from a geometric
  miss. This packet does not measure shield cap, overflow or depletion
  for all part types. COB-005.
- `SYS-2269` — Settle the pending cannon attack along the projected
  column from the firing part. It misses if the receiving ship has no
  part in the column at resolution. COB-003.

### Constraint Genes

- `CON-094` — Pay printed card Energy from the shared pool and restore
  ordinary Energy at the next phase boundary. Evade is a separate stored
  resource with its own spend. COB-002, COB-004.

### Information Genes

- `INF-003` — The current hand is readable. Piles and counts are visible
  in combat while the identities and order of upcoming draws remain
  concealed in the combat view. COB-004.
- `INF-753` — The forecast shows the hostile part, straight attack
  column and magnitude while movement and card use are still available.
  The red lane remains at its original position after the target moves
  away. COB-003.

### Objective and Time Genes

- No objective gene. The local positive terminal is an investigative
  stop at the next hand. The encounter is still in progress. COB-003–COB-004.
- `TIM-005` — Resolve voluntary player commands before End Turn
  executes the committed hostile intent. The player's new phase begins
  after the hostile shot. COB-003–COB-004.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| Prior enemy attack column overlaps the hull | Read the shield tooltip, raise shield and end the earlier turn | The aligned attack can spend shield. The hull persists with its earlier health. This branch uses protection while staying in the line. | COB-005 |
| Second hand includes Basic Dodge, with three Energy and the five-damage warning | Pay one Energy to play Basic Dodge | The tutorial displays one Evade beneath the player ship. The earning event alone has not moved its position. | COB-002 |
| One Evade is visible and the pending attack is still over the ship | Use the separate right Evade command | The hull translates one column, the stored point is spent and the threatened column runs beside the hull. | COB-002, COB-003 |
| The ship has cleared the marked column and the player phase remains open | Play Draw Shot and use the remaining affordable card | Draw Shot resolves its attack and draws two without an enemy turn. A later paid card reduces Energy to zero. | COB-004 |
| The same five-damage column remains marked and lies beside the ship | End Turn | The cannon beam passes through empty space at the target row. It causes no impact and does not take shield as the aligned shot did. | COB-003, COB-005 |
| The hostile phase has resolved | Observe the next player phase | The previous hand is replaced, three Energy are offered, and a new one-damage warning appears after the drone changes its alignment. | COB-003, COB-004 |

## Strategic and experiential structure

The player can buy a future step before choosing its direction. Crossing the
edge of a forecast column can avoid the full shot while preserving part of the
card budget for other effects. Sideways travel also changes which enemy part
lines up with the player cannon. The tradeoff is observable without a random
hit roll in this packet. Holding a card or shielding a hit answers a different
question from physically vacating the line.

## Replay and variation

Replay the opening tutorial until the five-damage lane and Basic Dodge
appear. Compare spending the Evade right with leaving the hull aligned.
The footage witnesses the rightward miss and the earlier shielded hit.
It does not measure the exact hull loss of staying in the five-damage lane
or the position after every possible leftward move.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-125`, `ACT-1044` | Paid hand card and separate direction spend |
| System Behaviour | `SYS-087`, `SYS-163`, `SYS-940`, `SYS-2269` | Hand turnover, ordered clauses, protection and gun alignment |
| Constraint | `CON-094` | Shared renewable Energy |
| Information | `INF-003`, `INF-753` | Concealed ordered draws and spatial hostile forecast |
| Objective | None | Analytic stop before combat victory |
| Time | `TIM-005` | End Turn before hostile shot |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `868` (`GAME-0001`–`GAME-0868`).
- Exact genome matches: none.
- Tied near matches: `GAME-0852` — Griftlands (`5 / 21 = 0.238095`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0852` — Griftlands | `ACT-125`, `CON-094`, `SYS-087`, `SYS-163`, `TIM-005` | Both spend a common budget on held cards, resolve card clauses and move from the player phase to the opposing phase and a new hand. Griftlands addresses separately removable arguments and negotiation effects. Cobalt Core decides whether a cannon shot intersects a ship part after separate Evade movement. | Near, `0.238095` |

## Taxonomy impact

Add one action for spending a separately stored movement point, one
system response for cannon-column contact, and one information definition
for the spatial shot preview. Preserve the seven reused definitions.
See [Taxonomy Change 608](../../../research/taxonomy-changes/TAXONOMY_CHANGE_608.md).

## Adjacent systems and history

The same card can affect defence and attack, but the bounded branch does
not include run-wide drafting. Cross-lane hit checks concern an early
single cannon. Later source moves, modifiers, missiles and interceptors
require their own evidence before expanding the claim.

## Delta summary

Separate earning Evade, spending a direction, reading the retained cannon
column and resolving it. The line can miss without depleting shield.

## New facts

- COB-002 distinguishes a card's grant from paid lateral movement.
- COB-003 retains a marked firing lane through player displacement.
- COB-004 and COB-005 distinguish phase turnover from a shielded impact.

## New genes

- `ACT-1044`, `SYS-2269` and `INF-753`.

## New combinations

- None. The scan found no verified proper subset.

## Taxonomy changes

- Three additions and seven reuses. See
  [Taxonomy Change 608](../../../research/taxonomy-changes/TAXONOMY_CHANGE_608.md).

## Negative results

- No separate controlled test of contact after staying in the five-damage
  column, or of the declared left move in the same position.
- No exact recording revision, system hardware or save seed.

## Follow-up

Compare the branches in another attributable release capture and track
which of the player's own cannon alignments becomes available after each
move. Record a separate scope before admitting missile and midrow rules.

## Next recommended game

- [Rocket: Robot on Wheels](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_080.md)
  switches the decision boundary to enacted object physics in the
  North American Nintendo 64 release.
