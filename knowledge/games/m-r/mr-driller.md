---
game_id: GAME-0863
slug: mr-driller
game_title: "Mr. Driller"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1039
  system:
    - SYS-2258
    - SYS-2259
    - SYS-2260
    - SYS-2261
    - SYS-2262
  constraint:
    - CON-183
  information:
    - INF-748
  objective:
    - OBJ-422
  time:
    - TIM-003
---

# Game: Mr. Driller — break through the first 500 ft level

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The block colours, hit counts, percentages and depth are parameters.

## Analysis scope

- Version / ruleset: Namco's English North American retail Game Boy Color
  cartridge, CGB-BMDE-USA, released in 2000. One player, first level of the
  menu's 2500ft Challenge. The English manual establishes the shared
  Game Boy Color rules used here. W1 is labelled US/EU and uses feet.
  Its precise region and ROM revision were not independently verified.
- Structured target: `PLAT-GAME-BOY-COLOR`. Start at the top of Level 1
  with full air and the current run's life stock. End after breaking
  the first level block and entering Level 2, or on an exhausted run.
- Primary decision loop: read the local block colours, overhead support
  and reserve, choose where to strike and where to move while blocks
  can settle, and detour to a reachable air capsule if needed. Repeat
  toward the dedicated level block. More open space may create a safer
  descent or release dangerous blocks above the driller.
- Positive terminal: break the dedicated level block in the boundary
  band. W1 shows LEVEL CLEAR during the descent through that band,
  Level 2 at 500 ft, then ordinary drilling below it.
- Negative branch: a block landing on the avatar or exhaustion of air
  costs a life. A remaining life allows the run to continue. Losing the
  entire stock leads to Game Over. These loss rules come from the manual;
  exact respawn coordinates are not established in this packet.
- Excluded: levels after the handoff, the 5000ft Challenge, Survival,
  leaderboards, score optimisation, bonus characters, exact internal
  timers and any other region, version or port. Score displayed in W1 is
  evidence of transitions, not an additional win condition.
- Direct-play status: no personal cartridge or emulator session. Read
  the English Namco instruction booklet and inspected selected visual
  frames from the attributed GBC recording in the background without
  audio. No game binary or exact recorded ROM revision was inspected.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MD-001 | The retail English rules include a 2500 ft course. The captured menu calls it 2500ft Challenge and the initial game panel uses feet and Level 1. | Observation | Corroborated | High | P1 pp. 6–7 and 10–12, P2, C1, descending portion of W1 from 00:50. |
| MD-002 | Horizontal input moves the driller and directional input can point the tool. A drill press attacks the adjacent block, and an ordinary block's same-colour connected group breaks with it. | Observation | Corroborated | High | P1 pp. 7–8, W1 about 00:54–00:57 and 01:11–01:17. |
| MD-003 | Unsupported blocks fall and a same-colour connection to a supported block can arrest the fall. Forming a same-colour group of four or more through falling can clear it without drilling, giving other blocks room to fall. | Observation | Corroborated | High | P1 pp. 8–9; W1 about 00:57–00:59 for local falling and breaks. The booklet supplies the exact threshold. |
| MD-004 | Air starts at 100% and drains under live play. Contact with a capsule adds 20 percentage points up to full. A brown X-block takes five strikes and costs 20 points of air when broken. | Observation | Corroborated | High | P1 pp. 8–9; W1 about 00:55–00:56 confirms the capsule cue and 97% → 100%. The X-block values are booklet rules. |
| MD-005 | The display separates air from depth and lives. Low air has a warning. A falling block can squash the driller and zero air also costs a life. The run ends when the stock is exhausted. | Observation | Direct | High | P1 pp. 8–12. W1 verifies AIR, DEPTH, LEVEL and LIVES, not every possible loss at this first boundary. |
| MD-006 | The current section clears on a dedicated level block. W1 shows the green boundary, LEVEL CLEAR, Level 2 at 500 ft and live drilling below. The mode's final target remains 2500 ft. | Observation | Corroborated | High | P1 pp. 9–12; W1 about 01:32–01:37. |

## Basic data

- Origin: Namco's 1999 arcade game. The Game Boy Color retail rules are
  treated separately from the arcade, PlayStation and later versions.
- Platform and product: Game Boy Color, Namco Hometek, English commercial
  cartridge CGB-BMDE-USA. The institutional catalogue identifies one player.
- Mechanical families: `FAM-004` for same-colour groups, and `FAM-010`
  because reserve drain and block motion continue during local decisions.
- P1: [Namco's English Game Boy Color instruction booklet](https://www.thegameisafootarcade.com/wp-content/uploads/2017/05/Mr.-Driller-Game-Manual.pdf).
  Consult the printed pp. 6–12, PDF images 4–8. Primary rules for controls,
  matching, falling, air, X-blocks, stage and life stock.
- P2: [Michigan State University Libraries retail catalogue record](https://lib.msu.edu/rovi_game/12008).
  The collection identifies the Namco Hometek Game Boy Color release from
  2000 as single-player.
- C1: [GameFAQs cartridge release data](https://gamefaqs.gamespot.com/gbc/365742-mr-driller/data),
  corroborative product code CGB-BMDE-USA and August 2, 2000 record.
- W1: [SCHLAUCHI's recorded Game Boy Color US/EU playthrough](https://www.youtube.com/watch?v=NJMBwe-Rgss),
  published by World of Longplays, 2025. The publisher of the recording
  discloses potential use of savestates. The frames establish displayed
  transitions, without proving the run used original hardware or no saves.

## Mechanical decomposition

### State and objects

Live state comprises the driller's position and facing, the visible part
of the shaft, ordinary colour groups, separately marked X-blocks, air
capsules, the level block, the percentage air reserve, depth, level and
life stock. A stable group can remain joined to compatible support.
Removing a supported member can expose a route and change what is free
to fall through that route.

### Actions and controls

Walk left or right and use the directional input to face an eligible
adjacent cell. The booklet maps the actual drill strike to A or B. A
drill strike is separate from walking. Directly drilling an ordinary
block removes its connected colour group. The player can move into a
capsule to consume it without a separate inventory action.

### Rules, constraints and timing

Falling blocks can match and settle against supported same-colour
blocks. If the new group from a fall reaches four or more, it clears
automatically and can precipitate more falls. Directly striking a group
does not wait for the four-block threshold. The falling transition
continues in live play and can cost a life if the player remains in its
path. Removing a brown X-block needs five strikes and spends air on
breaking, which can make a direct route expensive. Capsules restore the
current reserve, which continues to drain. Air exhaustion and crushing
apply the same finite-life rule. The exact delay before a released block
falls is outside the observed claims.

### Information and objectives

DEPTH and LEVEL expose progress independently from AIR and LIVES.
The low-air warning and capsule cues belong to the air reserve, while
LEVEL CLEAR denotes the level block's route transition. During this run,
the visible 500 ft boundary advances the first level. It leaves the
player in the same 2500 ft challenge and the full course continues.

## Reproducible transitions

| Before | Action or read | Result and basis | Claim |
| --- | --- | --- | --- |
| English title and mode selection | Choose 2500ft Challenge | The next mode scene shows Depth in feet, Level 1 and the live air reserve. W1 around 00:50–00:54. | MD-001 |
| Level 1 shaft, blocks facing the driller and an air capsule underneath | Strike the reachable lower colour group and descend | The targeted group gives way. Around 00:55 the panel shows 25 ft and 97% as the driller approaches the capsule. | MD-002, MD-004 |
| Adjacent to the capsule at 25 ft and 97% | Move into its cell | W1 shows an AIR +20 cue, a 100% meter and depth 30 ft just afterwards. The reserve is capped, so the cue does not indicate a 20-point increase in this specific case. | MD-004 |
| A supported group hangs beside existing space | Remove the local support and move to a safe cell | P1 identifies falling, support by a connected same-colour block and automatic matching after a fall. W1 about 00:57–00:59 shows blocks and effects resolving around the live avatar. | MD-003 |
| The shortest path presents a brown X-block | Choose a detour or strike that block repeatedly | Per P1 the fifth strike opens the cell and debits 20 air percentage points in addition to live drain. Other blocks and the reserve remain active. | MD-004 |
| A falling block reaches the driller or AIR reaches zero | Resolve the loss | The booklet rules remove one life in either case, and exhaust the run only when none remain. | MD-005 |
| Visible green boundary below the passage, Level 1 at about 460 ft | Drill toward and break the level block | W1 around 01:33–01:35 shows the boundary clear, LEVEL CLEAR and then Level 2 at 500 ft. Normal drilling is visible at 510 and 530 ft. | MD-006 |

## Strategic and experiential structure

The same downward strike that opens a descent can change support above a
side exit. Choosing a route requires leaving space to move while a new
group settles. A detour for air trades time for reserve. Drilling an
X-block may save movement at the expense of air. The short mode's first
clear requires physically clearing the boundary and passing through it.
Neither covering horizontal space nor maximising score substitutes.

## Replay and variation

Use the English commercial Game Boy Color 2500ft Challenge. Compare a
direct drill hit on a connected ordinary group while below the automatic
threshold with a support-removal move that lets an ordinary group fall
and join other blocks. Observe the capsule cue and reserve before and
after contact. Where the next route is blocked by an X-block, compare the
cost of an open side path with the fifth hit. At the green boundary,
verify the LEVEL CLEAR cue, Level 2 at 500 ft and normal movement below
it. Exact generation, falling delays and refill cadence remain outside
the scope.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-1039` | Local walking and facing-dependent drill strike. |
| System Behaviour | `SYS-2258`, `SYS-2259`, `SYS-2260`, `SYS-2261`, `SYS-2262` | Direct connected clear, support and lethal fall, falling match, live air and pickup, X-block resistance and air cost. |
| Constraint | `CON-183` | Finite lives, separate consequences of a current loss and complete run exhaustion. |
| Information | `INF-748` | Depth, level, live air, warning and lives. |
| Objective | `OBJ-422` | Dedicated 500 ft floor and successor handoff. |
| Time | `TIM-003` | Movement and drilling during ongoing drain and settlement. |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `862` (`GAME-0001`–`GAME-0862`).
- Exact genome matches: none.
- Tied near matches: `GAME-0417` — Sly Cooper and the Thievius Raccoonus (`3 / 19 = 0.157895`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0417` — Sly Cooper and the Thievius Raccoonus | `ACT-008`, `CON-183`, `TIM-003` | Both keep direct movement available during live hazards and distinguish losing a life from exhausting the run. Sly Cooper uses authored traversal, checkpoint recovery and a treasure key that opens the successor exit. The driller actively edits the local supporting groups while balancing a depleting air supply, then drills an intermediate level floor. | Near, `0.157895` |

## Taxonomy impact

Reuse the direct navigation, recoverable life stock and live scheduling
rules. Isolate the local drill action, direct connected clear, lethal fall
and support, settled-group clear, live capsule reserve, X-block debit,
status view and dedicated level floor. See
[Taxonomy Change 602](../../../research/taxonomy-changes/TAXONOMY_CHANGE_602.md).

## Adjacent systems and history

The booklet documents distinct scoring for direct breaks, group clears
and successive capsules. W1 displays score but these outcomes do not
gate the sampled 500 ft handoff. The next level may have faster falling
and air use. The 5000 ft course and single-life Survival share mechanics
with this scope but have different boundaries and are left for separate
review.

## Delta summary

Direct drilling can remove an already connected ordinary colour
group of any size. A fall can open a second passage automatically
if it joins a group of sufficient size. The first level's floor is a
separate local goal while air and lives remain live.

## New facts

- MD-002, MD-003: a direct strike and a falling match have different
  conditions for clearing connected blocks.
- MD-004: the booklet assigns a capsule refill and a separate
  air charge to breaking an X-block. The captured refill caps at 100%.
- MD-006: the marked floor clears Level 1, with Level 2 visible
  at 500 ft before ordinary drilling resumes.

## New genes

- `ACT-1039`, `INF-748`, `OBJ-422`, `SYS-2258`, `SYS-2259`,
  `SYS-2260`, `SYS-2261` and `SYS-2262`.

## New combinations

- None. The verified combination scan returned no proper subset.

## Taxonomy changes

- Eight additions and three reuses.
- [Taxonomy Change 602](../../../research/taxonomy-changes/TAXONOMY_CHANGE_602.md)
  records distinctions from other directed-hit, cave, gravity and air rules.

## Negative results

- No direct run on a personally verified cartridge or ROM revision.
- No independent measurement of the falling delay or air drain rate.
- No claim that displaying a reserve amount, reaching a depth before
  breaking its floor or earning more points clears the level.
- No equivalence claim for the arcade board, Survival or other ports.

## Follow-up

On a verified CGB-BMDE-USA cartridge, record a brown X-block's four
surviving hits and its fifth-hit air debit. Compare the reserve on an
ordinary strike at the same elapsed time and record the location after
a life loss from each cause.
