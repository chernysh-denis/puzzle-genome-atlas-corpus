---
game_id: GAME-0960
slug: starvaders
game_title: "StarVaders"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-061
    - ACT-125
  system:
    - SYS-087
    - SYS-2406
    - SYS-2407
  constraint: []
  information:
    - INF-179
  objective:
    - OBJ-029
  time:
    - TIM-005
---

# Game: StarVaders — Line up two shots to break a shield and clear the lane

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Move Roxy's Gunner into the shielded invader's column. Use one shot on
the shield and the next on the exposed invader. All three cards fit
within the same turn's heat capacity.

## Analysis scope

- Version / ruleset: full Steam launch release, April 30, 2025,
  version 1.0, with macOS as the target (`PLAT-MACOS`).
- Entry: reconstruct the documented early Gunner board with Roxy,
  three unmodified Shift cards, two unmodified Fire! cards, Heat 0/3
  and Doom 0/5. Count columns from the left and rows from the top.
  The Gunner is at column 5, row 6. In column 4, row 5 is empty,
  the nearest invader at row 4 is shielded and another is at row 3.
- Primary decision loop: play Shift to move left one cell. Then play
  Fire! twice. Each card adds one heat. The first bullet stops at the
  shield and breaks it. The second strikes the exposed nearest invader
  and stops before the invader farther up the column. At Heat 3/3,
  end the turn manually. An extra one-heat play would resolve, burn
  the played card and force the enemy phase.
- Exit: after the ordinary End Turn, unused cards go to the discard
  pile. The hostile phase precedes the next deal while the encounter
  remains active. Stop at that hand boundary. This trace does not clear
  the full encounter.
- Included: played card choice, movement landing cell, fixed shooting
  direction, frontmost hit and shield, heat threshold, phase change,
  hand turnover and the bounded encounter goal.
- Excluded: a guaranteed draw or enemy formation, bombs, rewinds,
  upgrades, pilot artifact bonuses, boss patterns, other mechs, later
  battle sizes and the rest of the run.
- Direct-play status: no independent macOS session. A release-build
  review shows the 1.0 board and hand used as the starting state.
  The three-play trace follows the published rules. The release-era
  recording corroborates those rules on a separate board.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| STV-001 | The commercial launch was on April 30, 2025. Steam specifies macOS support, and the chosen review frame displays version 1.0. | Confirmed | Corroborated | High | P1, P2, S1 |
| STV-002 | The selected frame supplies a three-Shift, two-Fire! hand at Heat 0/3 and the documented current grid. Basic Shift moves one or two cells and basic Fire! emits one upward bullet. Both cost one heat. | Observation | Corroborated | High | S1, S2 |
| STV-003 | An ordinary bullet strikes the first invader in its upward path. Against the shielded target it first removes the shield. The shot used to remove the exposed target does not continue to the invader behind it. | Observation | Corroborated | High | S1, S2, S3 at 4:53–5:27 and 7:19 |
| STV-004 | Passing the heat ceiling is allowed. That card resolves but is burnt and ends the player phase. Exactly reaching the ceiling does not take this branch. | Confirmed | Corroborated | High | S1, S3 at 1:37, S4 |
| STV-005 | End Turn discards the ordinary remaining hand and hands off to enemies before the next deal. Removing all required invaders wins the fight, subject to the Doom loss threshold. | Confirmed | Corroborated | High | S3 at 1:16 and 4:21, S5 |

## Basic data

- Release / origin: Pengonauts, Steam. Joystick Ventures is named in
  the launch announcement and is listed alongside Beep Japan on the
  current storefront.
- Platform: macOS edition of the full Steam release, Gunner/Roxy 1.0
  rule scope. The visual source is the release build on PC.
- Mechanical family: `FAM-009`, tactical forecast and counterplay.
  The occupied column and visible shield establish the order and cost
  of the three plays.
- Primary sources:
  - **P1** [Steam storefront](https://store.steampowered.com/app/2097570/StarVaders/),
    full release date, macOS requirements and developer.
  - **P2** [Pengonauts launch announcement](https://www.gamespress.com/StarVaders-is-Out-Today-on-Steam),
    original release rather than its preceding demo.
- Secondary sources:
  - **S1** [Frostilyte's release-build review](https://frostilyte.ca/2025/04/29/tactical-space-invaders-starvaders-review/)
    and [full board and hand image](https://frostilyte.ca/wp-content/uploads/2025/04/movement-demonstration-1.png?w=616),
    version, initial layout, column alignment and early Gunner sequence.
  - **S2** [StarVaders Wiki card index](https://starvaders.wiki.gg/wiki/Card),
    baseline Shift and Fire! costs and effects. Upgraded and piercing
    shots are listed separately.
  - **S3** [Northernlion's release-era PC recording](https://www.youtube.com/watch?v=UahpCwZnASw)
    and [timestamped transcript](https://nlquotes.com/video/UahpCwZnASw),
    tutorial rule readout and separate shield examples.
  - **S4** [Testnotch's Gunner retrospective](https://note.com/testnotch/n/n6fa18e1aea9f),
    extra play over the limit and encounter-specific burn.
  - **S5** [The Giant Brain's review](https://giantbrain.co.uk/2025/06/13/starvaders-review/),
    Gunner and Roxy's opening options and card piles.
- Claim IDs: STV-001–STV-005.

## Mechanical decomposition

### Action Genes

- `ACT-061`: choose a currently held Shift and its legal destination
  one cell left.
- `ACT-125`: play Fire! from the hand. The card requires no
  separate input for the target or direction.
- Claim IDs: STV-002, STV-003.

### System Behaviour Genes

- `SYS-087`: discard the ordinary remaining hand and deal the next
  hand across the turn boundary. The ordinary deck cycle retains
  reusable cards and excludes burnt cards from ordinary use.
- `SYS-2406`: add heat for each card. A play that strictly exceeds
  the limit resolves, burns the card and closes the phase.
- `SYS-2407`: an ordinary upward bullet stops at the first occupied
  hostile cell. A shield there absorbs the hit and is removed.
- Claim IDs: STV-002–STV-005.

### Information Genes

- `INF-179`: inspect the current field for the Gunner, the nearest
  shielded enemy and the invader behind it. Use those positions to
  decide which column to enter.
- Claim IDs: STV-002, STV-003.

### Objective Genes

- `OBJ-029`: clear the required invaders before Doom reaches its
  losing threshold.
- Claim IDs: STV-005.

### Time Genes

- `TIM-005`: choose a sequence during the player phase. End that
  phase deliberately or by overheating before hostile resolution.
- Claim IDs: STV-004, STV-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Gunner at C5/R6, Heat 0/3 | Play Shift and choose C4/R6 | Mech moves one cell left. Heat 1/3 | STV-002 |
| Column 4 aligned, shield at R4, R5 empty | Play basic Fire! | Bullet reaches the front hostile and breaks its shield. Heat 2/3 | STV-002, STV-003 |
| R4 hostile exposed, another at R3 | Play the second Fire! | Front hostile is removed, rear hostile remains. Heat 3/3 | STV-003, STV-004 |
| Heat 3/3, two ordinary Shift cards unplayed | Choose End Turn | Ordinary unused cards go to discard. Hostiles act before the next hand when the encounter continues | STV-004, STV-005 |
| Alternative at Heat 3/3 with a legal Shift landing cell | Play another Shift | Move resolves, the last card burns and the turn ends by overheat | STV-002, STV-004 |

## Strategic and experiential structure

The starting gun can fire only up its current column. Movement changes
the next shot's eligible target. A visible shield uses up the first
bullet, which forces a second card play to clear the nearest invader.
Finishing exactly at capacity leaves control of the handoff to the
player. Continuing with another costly play trades later access to
that card for one more action now.

## Replay and variation

Use the equivalent unmodified cards and board relationship. The
observed hand is a documented deal, not a promised tutorial draw.
A different arrival column, shield or piercing upgrade can change
which invader is struck and how many plays fit. The art shows the
cropped board after Shift and before either shot.

## Adjacent systems and history

Roxy's starting artifact can reward the first overheat. Its bonus does
not participate in the three-play branch. No later patch, run route or
independent macOS reproduction is required for the stated comparison.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-061, ACT-125 | Choose a landing cell with Shift; play a shot with fixed direction |
| System Behaviour | SYS-087, SYS-2406, SYS-2407 | Turn-boundary hand turnover, overheat and frontmost-hit resolution |
| Information | INF-179 | Inspect current positions and shields |
| Objective | OBJ-029 | Clear the required hostile set |
| Time | TIM-005 | End the flexible card-play phase before hostile actions |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `959` (`GAME-0001`–`GAME-0959`).
- Exact genome matches: none.
- Tied near matches: `GAME-0047` — Fights in Tight Spaces (`4 / 18 = 0.222222`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Fights in Tight Spaces (GAME-0047)](../a-f/fights-in-tight-spaces.md) | ACT-061, OBJ-029, SYS-087, TIM-005 | Both let the player sequence held movement cards before handing over to enemies and drawing again. Fights in Tight Spaces budgets momentum and manipulates prepared hostile attacks. Roxy moves to align a fixed shot and can overdraw the heat budget at the cost of burning the final card. | Near, `0.222222`. |

## Taxonomy impact

- Add `SYS-2406` and `SYS-2407` and reuse six existing genes. See
  [Taxonomy Change 696](../../../research/taxonomy-changes/TAXONOMY_CHANGE_696.md).

## Negative results

- `ACT-061` covers Shift only. Fire! asks the player to choose the
  card, while the firing direction and target follow from the board.
- `CON-174` treats the budget as a hard eligibility limit. Gunner
  cards can exceed the heat ceiling under the burn and handoff rule.
- `SYS-2269` uses a pending cannon shot against ship parts.
  Fire!'s direct bullet instead stops on the current grid.
- `SYS-1927` renews a shield in the referenced cycle. The shield in
  this trace is removed by the first shot and is absent at the second.
- No combination is a proper subset of this signature.

## Delta summary

Use one held move to line up a shot. Two separate bullets break
the front invader's shield and remove it at the heat ceiling.
An additional positive-cost play would burn its card and end the turn.

## New facts

- [Confirmed | Corroborated | High] Exactly filling the displayed
  heat capacity is an ordinary play. Crossing it burns the card
  and ends the turn (STV-004).
- [Observation | Corroborated | High] The first shielded enemy
  absorbs one ordinary upward bullet (STV-002, STV-003).

## New genes

- [Observation | Corroborated | High] Resolve a heat-overflow card
  then burn it and hand off the turn.
- [Observation | Corroborated | High] Stop an ordinary aligned
  bullet on the first invader, resolving its current shield.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_696` records
  two new local boundaries and six reuses.

## New questions

- How would another entity such as a bomb intercept a basic bullet?
- Which nonstandard cards or artifacts can return a burnt card to use?
