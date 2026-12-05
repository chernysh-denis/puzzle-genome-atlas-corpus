---
game_id: GAME-0825
slug: islands-of-insight
game_title: Islands of Insight
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-007
  system: []
  constraint:
    - CON-009
    - CON-933
  information:
    - INF-001
    - INF-712
  objective:
    - OBJ-006
  time: []
---

# Game: Islands of Insight

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: English Windows full Steam release, app `2071500`.
  The publisher switched the public game to offline-only play on
  October 30, 2024. The public depot listing identifies build `16125884`
  and Windows depot `2071501`. The evidence for the board brackets this
  change but does not include a verified unmodified installation of that
  build. The product boundary is offline. The board's persistence is
  inferred from the matching tutorial traces and the publisher's notice.
- Structured analysis target: PLAT-WINDOWS-PC in
  `knowledge/platforms/games.json`. Use the released offline game in
  English with ordinary mouse and keyboard input.
- Entry: in First Echoes, approach the freestanding Logic Grid over the
  stone platform near the end of the tutorial, after the short path and
  jump. Open this 5-column by 4-row board with the two connectivity rules.
- Primary decision loop: distinguish the gold-corner givens from the
  editable grey cells. Read the example and rule for each colour. Fill
  cells with dark or light, keeping a route by shared sides between the
  groups of each colour. Use the red outlines and associated rule card
  to locate a conflict before the board is full. Revise the tentative
  colours, or restart the board and try another arrangement.
- Exit: complete both connected colour regions, then continue when the
  game accepts the board and return to the island view. Stop before the
  next independent puzzle in Moments of Discovery.
- Included: opening this grid, fixed and editable cells, reversible
  colour proposals, two simultaneous shared-side connectivity rules,
  visible conflicts on a partial board, restart and accepted completion.
- Excluded: the preceding grid, navigation and platforming between
  puzzles, timed trials, later Logic Grid rule sets, collection and
  mastery, online features, offline-mod changes and persistence, demos,
  and undocumented behaviour of other builds.
- Potential scoped modules: later multi-rule Logic Grids, perspective
  puzzles and a separately bounded timed challenge.
- Direct-play status: no own session, installed build or input testing.
  Two independent Windows walkthroughs were inspected as silent
  background frames. One dates from before the offline-only switch
  and the other explicitly uses an offline restoration mod. Their
  matching board and decision sequence bound the reconstruction.
  Official sources establish the product and offline switch.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `II-001` | The full Steam Windows app switched to offline-only on October 30, 2024. The public depot listing identifies build 16125884. | Observation | Corroborated | High | P1, P2, S1. P3 describes the earlier optional offline mode. |
| `II-002` | The scoped First Echoes tablet opens a 5-by-4 grid with marked givens and both connectivity rules. Its location, starting layout and solved arrangement agree in the two sampled traces. | Observation | Corroborated | High | W1 7:15–7:24, 7:53; W2 4:49–4:57, 5:03; P2. W1 predates the switch; W2 is modded. |
| `II-003` | Provisional entries can be dark or light. The rule examples connect like colours across shared sides, and each colour must be connected in the accepted full assignment. Blank cells are distinct from assigned light cells. | Observation | Corroborated | High | W1 7:21–7:53, W2 4:54–5:03. No unique-solution claim. |
| `II-004` | A provisional arrangement can produce red outlines and a highlighted rule while cells remain grey. Replacing a dark proposal with light can remove the conflict indication; the observed restart returns editable cells to grey and preserves givens. | Observation | Corroborated | High | W1 7:27–7:45 and 7:49–7:51, with the initial state corroborated by W2. The internal conflict-detection algorithm is unverified. |
| `II-005` | On the sampled solve, marking the last blank completes the connected assignment, both rules acknowledge completion and a continue prompt appears. Continuing closes the board and the world tablet dissolves. | Observation | Corroborated | High | W1 7:52–7:57, W2 5:02–5:09. The continue input follows visible acceptance. |
| `II-006` | Persistence to the unmodified offline-only build is a bounded inference. | Hypothesis | Limited | Medium | P2, W1, W2. A clean build 16125884 trace is unavailable. |

## Basic data

- Release / origin: Lunarch Studios and Behaviour Interactive.
- Puzzle family: FAM-001, constraint deduction. A single assignment
  must preserve connectivity for both colours through the same field.
- P1: [Steam full product page](https://store.steampowered.com/app/2071500/Islands_of_Insight/).
- P2: [Publisher's final offline-mode notice](https://store.steampowered.com/news/app/2071500/view/6339469370197170173).
  Establishes the offline-only switch and its published scope.
- P3: [Publisher's July offline-mode release notice](https://store.steampowered.com/news/app/2071500/view/5842939267354033497).
  Earlier optional offline release, distinguished from the final switch.
- P4: [Developer's gameplay FAQ](https://islands-of-insight.zendesk.com/hc/en-us/articles/20762522933012-Islands-of-Insight-Gameplay-FAQ).
  Product and puzzle-family context.
- S1: [SteamDB public build and depots](https://steamdb.info/app/2071500/depots/).
  Secondary observation of Steam distribution metadata.
- W1: [Mysterioso's July Windows walkthrough](https://www.youtube.com/watch?v=sN4LVFwhyrM&t=438s).
  Silent board frames from 7:18 to 7:57. The title screen has online-era
  interface elements, so this trace is not identified as the final build.
- W2: [Godelboard's December Windows walkthrough](https://www.youtube.com/watch?v=uNgTysTqKAI&t=289s).
  Silent board frames from 4:49 to 5:09. The description identifies
  the Offline Restoration Mod. Used for the shared board only.
- Claim IDs: `II-001`–`II-006`.

## Mechanical decomposition

### Action Genes

- `ACT-007` applies a proposed dark or light value to an editable
  addressed cell. The player can replace a proposal while editing the
  board. The action changes the proposal on the board rather than
  immediately revealing a hidden answer. `II-003`, `II-004`.

### System Behaviour Genes

- The completion and conflict transitions are documented below. There
  is no independently asserted internal algorithm or submit check.

### Constraint Genes

- `CON-009` holds the gold-corner starting values fixed as givens.
  The editable cells reset to grey while the givens remain. `II-002`,
  `II-004`.
- `CON-933` requires one shared-edge-connected group for each of the
  two colour classes. A connection for only one class leaves the other
  condition open. `II-002`, `II-003`, `II-005`.

### Information Genes

- `INF-001` exposes the full grid, current proposals, givens, unassigned
  cells and both displayed rules. No new clue has to be revealed to
  evaluate a candidate board. `II-002`, `II-003`.
- `INF-712` localises a visible conflict during editing. A red outline
  draws attention to the affected region and the corresponding rule
  shows a conflict state, even with unassigned cells elsewhere.
  `II-004`.

### Objective Genes

- `OBJ-006` completes the local task once all cells belong to one of
  the two colours and both connectivity conditions hold. Visible
  acknowledgement precedes the continue prompt and exit. `II-005`.

### Time Genes

- The grid is edited with deliberate input. No live turn clock,
  deadline or timed reward is included in this packet.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Final First Echoes tablet untouched | Open the Logic Grid | Both rules and the complete field appear, with grey cells and corner-marked givens | Fixed entry boundary | `II-002` |
| Editable cell grey | Propose a colour | The cell takes the proposed value; other grey cells remain visibly undecided | Tentative assignment | `II-003` |
| Partial board with light cells near the right edge | Try a dark proposal that closes an available route | The light rule and part of the field signal a conflict before the board is full | Localised pre-completion feedback | `II-004` |
| Highlighted conflict | Adjust the provisional colour or restart | The signal can disappear when the arrangement changes. The sampled restart retains the givens and clears proposals | Revision and reset are possible | `II-004` |
| One blank remains on a viable assignment | Fill it to connect both colour classes, then continue | Both rules acknowledge success before the world view returns | Objective and exit are distinct | `II-005` |

## Strategic and experiential structure

Connectivity asks which open cells can supply a bridge without cutting
the corresponding route for the other colour. Consider two dark groups
with a single possible connector. Using it for light can strand the dark
group even if the light area already looks plausible. The red feedback
lets the player reconsider a region during the attempt. It leaves the
choice of a repaired arrangement with the player.

## Replay and variation

- Fixed: tablet, initial given values, two rules and field dimensions.
- Variable: order of proposals, rejected drafts, restart and revision.
- The evidence establishes a successful arrangement. Rule validity of
  all possible assignments and completion persistence are untested.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-007` | editable cell, value, replacement |
| Constraint | `CON-009`, `CON-933` | fixed givens, two classes, shared sides |
| Information | `INF-001`, `INF-712` | full grid, shown rules, localised conflict |
| Objective | `OBJ-006` | full assignment, both connections |
| System and time | — | no distinct supported signature entry |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `824` (`GAME-0001`–`GAME-0824`).
- Exact genome matches: none.
- Tied near matches: `GAME-0005` — Sudoku (`4 / 9 = 0.444444`); `GAME-0077` — Map (`4 / 9 = 0.444444`); `GAME-0079` — Filling (`4 / 9 = 0.444444`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0005` — Sudoku | `ACT-007`, `CON-009`, `INF-001`, `OBJ-006`: editable proposals with visible immutable givens and a full valid assignment. | Sudoku assigns digits under all-different units. The tutorial colours two mutually constrained regions and can mark a conflict before all cells are filled. | Near, `0.444444` |
| `GAME-0077` — Map | `ACT-007`, `CON-009`, `INF-001`, `OBJ-006`: choose a colour in an editable position around fixed, visible colours. | Map separates adjacent region colours. The tutorial connects same-colour cells and requires both colour classes to stay connected. | Near, `0.444444` |
| `GAME-0079` — Filling | `ACT-007`, `CON-009`, `INF-001`, `OBJ-006`: supply editable values and satisfy all visible rules with immutable givens. | Filling constrains each equal-number region by its area. The tutorial imposes one group per colour, with no shown area quota. | Near, `0.444444` |

## Taxonomy impact

Reuse `ACT-007`, `CON-009`, `INF-001` and `OBJ-006`. Isolate
the constraint on both induced colour regions and the partial-board
localised conflict cue in [TAXONOMY_CHANGE_565](../../../research/taxonomy-changes/TAXONOMY_CHANGE_565.md).
Do not change existing supporters or definitions.

## Adjacent systems and history

The final offline switch determines the analysed product boundary.
Exploration and long-term progress give the grid its place in the world.
They are separate research packets.

## Delta summary

One scoped tutorial board, six genes, two new definitions and a reviewed
deduction-family membership. No new platform or combination.

## New facts

- The sampled tutorial uses a visibly complete dual-connectivity rule
  set, with locked givens, editable proposals and local conflict cues.
- The new verified completion prompts the player to continue.

## New genes

- `CON-933`, `INF-712`.

## New combinations

- None. The canonical subset check appears in Corpus comparison.

## Taxonomy changes

- Two new definitions. See the change record for near exclusions.

## Negative results

- Native build parity, uniqueness, all input bindings, exact internal
  feedback logic and rules of other grid varieties are unverified.
- The media evidence supports the shared authored board, with source
  limits recorded in the ledger. No conclusions rely on mod additions.

## Follow-up

A different Logic Grid under one materially different spatial rule would
allow a separate comparison of conflicting local and global constraints.
