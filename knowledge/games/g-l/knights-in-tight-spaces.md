---
game_id: GAME-0768
slug: knights-in-tight-spaces
game_title: "Knights in Tight Spaces"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-061
  system:
    - SYS-1963
    - SYS-2088
    - SYS-2089
  constraint:
    - CON-001
    - CON-011
    - CON-094
    - CON-767
  information:
    - INF-001
  objective:
    - OBJ-029
  time:
    - TIM-002
---

# Knights in Tight Spaces

## Analysis scope

- Version / ruleset: commercial Windows Steam base game
  released 4 March 2025, app 2315400. The March 2025 release-era
  Training 1 lesson, Cliff Top, begins and ends on turn one.
  The English W1 training menu shows build label 1.1.18621.
  This identifies the visible recording, without authenticating
  an installed executable or the build in the Spanish witness.
- Structured analysis target: `PLAT-WINDOWS-PC`. See the
  [platform metadata](../../platforms/games.json).
- Entry: open Training 1, the basic combat lesson. Alexander
  Mason starts with one Skeleton Swordsman on the stone field.
  The phase starts with two current Momentum and a two-card hand.
- Primary decision loop: inspect the hand, displayed budget,
  reach and target. Address the swordsman with Spinning Back
  Fist. That spends two Momentum and draws two cards during
  this turn. Use Focus to gain one Momentum, use Jump Attack
  to close from two cells to adjacency while attacking, then
  use Jab from the new position to finish the last enemy.
- Positive exit: the defeat count changes to one of one.
  Acknowledge the lesson's final prompt to reach the
  `Glorious Victory!` report titled `Cliff Top`. Stop before
  accepting any reward or entering Training 2.
- Negative branch: at zero Momentum the one-point Jump Attack
  is unaffordable. Jab alone does not reach the swordsman from
  the original gap. A confirmed attack needs the corresponding
  eligible tile, even if the opponent is visible.
- Included: fixed floor cells, exclusive body locations,
  prompted card and target selection, on-play draw count and
  budget change, fixed attack ranges, movement retained after
  an attack, one enemy's health and the lesson result.
- Excluded: later training levels, campaign encounters,
  multiplayer or additional party actors, deck building outside
  battle, hostile end-turn execution, deck recycling, losing a
  run, combo-gated cards, cliff knockback, weapon requirements,
  demo releases, the later Tight Mode and exact grading formula.
- Direct-play status: no personal Steam execution or input
  trial. Official release documents and silent background frames
  from two release-period recordings establish the scoped lesson.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| KITS-001 | Ground Shatter's full base game was published by Raw Fury for Windows Steam on 4 March 2025. Training 1 is the basic combat lesson and the victory report names it Cliff Top. | Confirmed | Corroborated | High | P1; P2; W1 06:11–06:23 and 10:05–10:15 |
| KITS-002 | A single played card addresses an eligible enemy tile or acts on the selected fighter. The authored cliff uses discrete, exclusive actor positions and different printed attack ranges. | Observation | Corroborated | High | W1 07:28–08:15 and 09:12–09:23; W2 00:40–01:08 |
| KITS-003 | Spinning Back Fist costs two, applies 15 damage and draws two cards in the same turn while maintaining separation. The draw counter falls from nine to seven and two new cards appear alongside the retained Jab. | Observation | Corroborated | High | W1 07:31–08:19; W2 01:00–01:11 |
| KITS-004 | The lesson distinguishes current Momentum from the amount at the next turn's start. At zero, Jump Attack's cost is shown in red. Playing zero-cost Focus grants one usable point immediately. | Observation | Corroborated | High | W1 08:15–08:54; W2 01:06–01:17 |
| KITS-005 | The one-cost Jump Attack targets from a range of two, advances Alexander to the vacant adjacent tile and deals 18 damage. It leaves him adjacent, where zero-cost Jab becomes a usable finishing attack. | Observation | Corroborated | High | W1 08:44–09:28 and 09:47–09:51; W2 01:17–01:27 |
| KITS-006 | Jab finishes the only enemy in the demonstrated script. Its resolution grants current Momentum. The one-of-one message and local victory report follow without passing through an enemy turn. | Observation | Corroborated | High | W1 09:49–10:15; W2 01:18–01:31 |

## Basic data

- Developer: Ground Shatter. Publisher: Raw Fury.
- Target: Windows Steam commercial base game, release-era
  Training 1 rules. The UI label on W1 is visible evidence,
  separate from any Steam depot ID.
- Mechanical family: FAM-017. Funds and legal attack
  distance create prerequisites within the same turn.
- Sources checked 2026-11-27.

### Sources and limits

- P1. [Steam full-game product page](https://store.steampowered.com/app/2315400/Knights_in_Tight_Spaces/).
  Names the developer, publisher, Windows requirements and commercial
  release. Its campaign and party features are outside the one-fighter lesson.
- P2. [Raw Fury's launch announcement](https://rawfury.com/knights-in-tight-spaces-is-out-now/).
  Identifies the released base game and the role of Momentum and
  Combo in its tactical cards. It does not specify the cliff lesson's
  exact card effects or authenticate either recorded binary.
- P3. [Ground Shatter's later 1.0.8 notes](https://steamcommunity.com/app/2315400/discussions/0/591774962691388142/).
  The update adds Tight Mode and adjusts broad behaviour. It sets a
  release-era boundary and is not evidence of changes to this lesson.
- W1. [Ryslaw, 18 March 2025 retail opening](https://www.youtube.com/watch?v=xkyt9_aZJAY).
  The English build label and authored campaign-independent Training menu
  appear at 06:11–06:15. The action starts at 06:18, the first
  strike and draw at 08:15, Focus near 08:51, and the jump
  near 09:16. The final Jab occurs near 09:50, then the
  Cliff Top report is visible near 10:06. Controller glyphs
  in the footage do not authenticate the computer model.
- W2. [XboxManiac, 6 March 2025 retail tutorial](https://www.youtube.com/watch?v=YAjNYlDOWkw).
  The Spanish-language capture shows the same lesson on the
  cliff with one required opponent. The drawn card, Focus
  resource change, advance and finishing Jab occur around
  01:06–01:29. It shows the final victory prompt, then cuts to
  Training 2. W1 supplies the scored report.

## Mechanical decomposition

### Action Genes

- `ACT-061`: choose one held card and confirm its eligible
  spatial address. An attack selects the swordsman's tile.
  Focus applies to the controlled fighter. KITS-002–KITS-005.

### System Behaviour Genes

- `SYS-1963`: Jump Attack advances toward the selected
  opponent before the strike. The new tile is retained for the
  next card and is within Jab's range. KITS-005.
- `SYS-2088`: Focus and Jab credit a declared amount of the
  current phase's spendable budget when the card resolves.
  The grant can unlock another card during the same turn. KITS-004, KITS-006.
- `SYS-2089`: Spinning Back Fist's own effect draws a fixed
  count from the current deck after playing the attack, here
  adding Focus and Jump Attack without moving to a new turn.
  KITS-003.

### Constraint Genes

- `CON-001`: the lesson starts with a bounded floor and
  fixed tile set. KITS-002.
- `CON-011`: the actor and enemy occupy distinct tiles.
  Jump Attack lands on the intervening free tile, with
  the cliff outside the valid floor. KITS-002, KITS-005.
- `CON-094`: priced cards spend the common Momentum pool.
  The interface separately states the renewable next-turn
  allowance. The sample stays on turn one. KITS-003, KITS-004.
- `CON-767`: the currently chosen strike's range limits
  valid targets, independent of visibility. The two-cell
  starting arrangement fits Jump Attack's printed range.
  After the advance, the neighbour instead fits Jab. KITS-002, KITS-005.

### Information Genes

- `INF-001`: the current occupied cells, hand, Momentum,
  projected reach, damage and progress count are available to
  inspect. Counters expose current deck size without revealing
  future cards. KITS-002–KITS-006.

### Objective Genes

- `OBJ-029`: incapacitate the entire local hostile set while
  the fighter is viable. Its single opponent's defeat triggers
  the victory prompt. KITS-006.

### Time Genes

- `TIM-002`: the scripted prompts and player actions advance
  the battle sequentially without a timer. The demonstrated
  lesson ends within the first player phase. KITS-002–KITS-006.

## Reproducible transitions

| Start | Action | Result | Evidence |
| --- | --- | --- | --- |
| Turn one, two current Momentum, two held cards | Select Spinning Back Fist and the indicated swordsman tile at range two | The attack takes two points, deals 15 damage and draws Focus and Jump Attack while Jab remains held. The deck counter changes from nine to seven. | W1 07:31–08:19; W2 01:00–01:11 |
| One-point Jump Attack is visible but unaffordable at zero | Play the zero-cost Focus card | Current Momentum increases to one. Turn and actor positions stay the same. | W1 08:15–08:54; W2 01:06–01:17 |
| Target at a two-cell distance and one current point | Confirm Jump Attack on that hostile tile | Spend the point, take the intervening tile and deal 18 damage. Start the next prompt adjacent to the swordsman. | W1 09:12–09:23; W2 01:17–01:24 |
| One living target adjacent and zero Momentum | Confirm zero-cost Jab | Damage finishes the sole enemy, restores one point and sets the objective counter to one of one. | W1 09:47–09:54; W2 01:23–01:29 |
| Step 10 confirms the fight is won | Confirm the finish prompt | Reach the Cliff Top victory report showing one turn and zero damage taken in W1. | W1 09:51–10:15; W2 01:27–01:29 (prompt only) |

## Strategic and experiential structure

The lesson makes two restrictions independent. Focus changes
affordability without changing the spatial target. Jump Attack
then changes both the budget and the fighter's tile. The two
fresh cards extend the action sequence before the turn changes,
and the final Jab remains in hand throughout. The exact sequence
is prompted. These are mechanically resolved player commands
without evidence of unrestricted tutorial alternatives.

## Replay and variation

The English and Spanish traces follow the same defeat sequence
with different presentation and input glyphs. Rotating the
camera changes the view of the tiles without changing their
spatial relationships. The two traces support a reproducible
lesson path; they do not establish an ordinary draw order,
the minimum possible turn count for all variants or a random
distribution.

## Adjacent systems and history

The swordsman's card can show the Sweep attack area. No
swordsman attack executes in the accepted trace, so the display
alone does not establish an ordered hostile-resolution gene.
The tutorial's one-of-one defeat and report do not establish
rules for equipment, combos, party support reactions or
battle-to-battle choices. Those require separate scopes.

## Normalised genome

- Action: ACT-061.
- System Behaviour: SYS-1963, SYS-2088, SYS-2089.
- Constraint: CON-001, CON-011, CON-094, CON-767.
- Information: INF-001.
- Objective: OBJ-029.
- Time: TIM-002.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `767` (`GAME-0001`–`GAME-0767`).
- Exact genome matches: none.
- Tied near matches: `GAME-0047` — Fights in Tight Spaces (`6 / 19 = 0.315789`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Fights in Tight Spaces (GAME-0047)](../a-f/fights-in-tight-spaces.md) | ACT-061, CON-001, CON-011, CON-094, INF-001, OBJ-029 | Both resolve a held card against a visible grid state, constrained by exclusive occupancy and a shared Momentum pool, until the required enemies are gone. The selected Fights encounter uses committed hostile phases and protects an Ambassador. Cliff Top stays in one prompted player phase and turns an immediate draw and resource credit into a closing attack from a new tile. | Near, `0.315789`. |

## Taxonomy impact

Reuse the existing approach-then-strike system and generic
card-target, map and budget boundaries. Admit separate
system effects for increasing the spendable budget and for
drawing a specified number of cards during resolution.
See [TAXONOMY_CHANGE_510](../../../research/taxonomy-changes/TAXONOMY_CHANGE_510.md).

## Negative results

- A held move can be unaffordable even with a valid target.
- Refilling Momentum at the current prompt does not place
  the fighter next to the opponent.
- The attack overlay does not prove any hostile action in
  this one-turn clear. The verified intent-redirection
  combination is not a subset of the scoped genome.
- The source build label is not a Steam depot, and the
  teaching hand does not establish the general maximum.

## Delta summary

Add the commercial release's first Cliff Top training battle,
from initial prompt through the scored victory report.

## New facts

- Damage and fixed-count draw share a single card resolution.
- Focus adds to the current budget before Jump Attack is used.
- The attack's advance remains on the board and makes Jab
  available at the following target prompt.

## New genes

SYS-2088 and SYS-2089.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

Two system behaviours. See
[TAXONOMY_CHANGE_510](../../../research/taxonomy-changes/TAXONOMY_CHANGE_510.md).

## New questions

In a separate unfixed encounter, test whether the same draw
card can recycle at depletion, and characterize the specific
hostile commitments that precede a later real End Turn.

## Next recommended game

Continue Selection 068 with Wario Land: The Shake Dimension,
on the original commercial Wii release.

## Why this game

A four-play opening isolates how the contents of the current
hand, the spendable budget and a retained tile jointly inform
the next command.

## Review status

Reviewed 2026-11-27. The official commercial release and
two release-period traces support the scoped sequence.
The precise installed version of W2 and native runtime
behaviour remain unverified.
