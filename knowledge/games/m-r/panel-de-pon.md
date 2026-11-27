---
game_id: GAME-0749
slug: panel-de-pon
game_title: Panel de Pon
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-011
    - ACT-721
  system:
    - SYS-010
    - SYS-011
    - SYS-012
  constraint:
    - CON-001
    - CON-020
  information:
    - INF-001
  objective:
    - OBJ-007
  time:
    - TIM-001
---

# Game: Panel de Pon — one swap and two clears in Puzzle stage 1-05

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Panel symbols, coordinates, the one-swap count and the stage identifier are
local instance parameters.

## Analysis scope

- Version / ruleset: original Japanese Super Famicom commercial cartridge
  released on 27 October 1995, identified by Nintendo's `SHVC-AYLJ-JPN`
  booklet. Use the ordinary first set of single-player Puzzle stages, stage
  1-05. The archival stage transcription describes the original cartridge.
  Both attributed captures show the Japanese Puzzle mode. The exact playback
  hardware and cartridge revision are unverified.
- Structured analysis target: `PLAT-SUPER-NINTENDO` with its Japanese
  Super Famicom cartridge edition in `knowledge/platforms/games.json`.
- Primary decision loop: inspect the settled panels, choose a horizontal
  pair and spend the single permitted swap. Move the rightmost triangle
  into the vacancy. Let the first match clear, the upper square fall and
  the second match empty the field before the verdict.
- Entry and exit: start after the opening READY count has finished and
  stage 1-05 is controllable with COUNT 01. Stop on the stage's
  STAGE CLEAR result after the board empties. The visible password and
  entry into 1-06 corroborate the result without extending the packet.
- Included: the six-column board, the horizontal two-cell cursor, occupied
  exchange as a documented alternative, a panel-to-vacancy swap, one-swap
  budget, horizontal runs of three matching panels, fall after support loss,
  a second automatic clear and the all-panel verdict. TIME is elapsed time
  in the interface. The evidence does not supply a time-loss condition here.
- Excluded: ready countdown mechanics, the mode's X/Y recovery branch,
  password re-entry, additional stages, raising or refilling the stack,
  continuous versus chains, garbage, the separate Stage Clear mode,
  Tetris Attack and the later releases as ruleset targets.
- Potential scoped modules: undo and password continuation, rising-stack
  pressure and versus attacks need their own packets.
- Direct-play status: no personal cartridge, console or emulator session.
  The original Nintendo booklet and archival stage diagram set the target
  and layout. Attributed gameplay was reviewed as muted background stills.
  The media does not establish the physical buttons or playback hardware.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| PDP-001 | Nintendo dates the original Japanese release to 27 October 1995. Its Super Famicom booklet identifies SHVC-AYLJ-JPN and describes single-player Puzzle separately from Stage Clear. | Confirmed | Corroborated | High | P1; P2 release history; P3; W1 title and selection |
| PDP-002 | The horizontal cursor can exchange two adjacent occupied panels or one panel with a vacancy. Moving the cursor does not spend a swap. The mode requires removing all the panels within the declared budget. | Observation | Corroborated | High | P1 controls, panel movement and Puzzle; P3; W1 2:02–2:05; W2 1:19–1:21; W4 sec. 2.1.3 |
| PDP-003 | Stage 1-05 starts with COUNT 01, two green squares at lower columns 1–2, a green square above column 3 and cyan triangles at lower columns 3, 4 and 6. The demonstrated swap moves the column 6 triangle into lower column 5. COUNT reaches 00 and the three cyan triangles form the first horizontal clearing run. | Observation | Corroborated | High | W1 2:02–2:06; W2 1:18–1:21; W3 stage 1-05 |
| PDP-004 | Removing that support lets the upper green square fall into lower column 3. The three greens then clear without a second swap and without new panels appearing. Both traces show a positive closeout. W1 explicitly shows STAGE CLEAR and the password before the 1-06 entry. | Observation | Corroborated | High | P1 chains; W1 2:05–2:17; W2 1:20–1:28 |
| PDP-005 | A settled board with panels remaining when the allowance is exhausted fails the Puzzle condition. The occupied 2–3 exchange on the opening bottom row is a modelled one-move counterexample with no match. It is not a retail failure capture. | Observation | Corroborated | Medium | P1 Puzzle; W3 board; W4 figs. 2-8 and 2-9, table 2-1; local board derivation |

## Basic data

- Release / origin: Panel de Pon by Nintendo and Intelligent Systems,
  in the original Japanese Super Famicom edition.
- Mechanical family: FAM-004 for a deliberate panel match with a second
  automatic match after the original support disappears.
- Official documents checked 2026-11-27:
  - **P1:** [Nintendo's original Super Famicom instruction booklet](https://www.nintendo.co.jp/clvs/manuals/ja/pdf/CLV-P-VADZJ.pdf).
    The cover and controls identify the target. Panel movement, Puzzle
    and chain sections establish allowed swaps, the full-clear budget,
    visible count and the distinction between gravity and another swap.
  - **P2:** [Nintendo's retrospective on the 1995 title](https://www.nintendo.co.jp/wii/vc/vc_pa/vc_pa_01.html).
    Identifies the original release date and the matched-panel rule.
    The archival page belongs to a later distribution service.
  - **P3:** [Intelligent Systems' original game site](https://www.intsys.co.jp/game/panepon/).
    The linked introductory and techniques pages document the swap rule
    and gravity-created chain in the developer's account.
- Exact-layout and transition witnesses:
  - **W1:** [TOTOPIKE, Japanese Puzzle mode, HD capture](https://www.youtube.com/watch?v=Q5eLTfVPHd4&t=122s).
    Shows the selected pair, the 01 to 00 debit, the two blinks and
    STAGE CLEAR at about 2:12. The password appears at about 2:14.
  - **W2:** [Hashii, Japanese Super Famicom Puzzle mode guide](https://www.youtube.com/watch?v=vdlVJtk4imU&t=78s).
    Shows the same opening arrangement, cyan removal, green fall
    and removal, then the 1-06 successor. The description mentions
    the Classic Mini release but does not establish the capture device.
  - **W3:** [A. Okamoto, original Super Famicom Puzzle stage 1-05](https://panepon.ceres.ne.jp/puzzle/stage1-05.html).
    The preserved release-era diagram records COUNT 1, the same six
    cells and the marked bottom-row swap.
  - **W4:** [Tokyo University of Technology game laboratory study](https://www2.teu.ac.jp/gamelab/research/StudentThesis/Master/master2013_yamasaki.pdf).
    Section 2.1.3 documents the failed exhausted condition and no rise
    in Puzzle. Its illustrated failure is from a different board.
- Claim IDs: PDP-001 to PDP-005.

## Mechanical decomposition

### Action Genes

- ACT-011: a command can exchange two occupied cells under the horizontal
  cursor. This mode does not require a match to define the exchange itself.
  The wrong occupied exchange described below is modelled from the rules
  rather than claimed as a recorded retail input (PDP-002, PDP-005).
- ACT-721: select the bottom pair at columns 5 and 6. The triangle at
  column 6 moves into the adjacent vacancy at column 5, leaving its old
  position empty (PDP-002, PDP-003).

### System Behaviour Genes

- SYS-010: detect the first three cyan triangles and remove them. Later
  the three green squares meet the same predicate (PDP-003, PDP-004).
- SYS-011: the upper square drops one row in column 3 after the lower
  cyan support disappears (PDP-004).
- SYS-012: evaluate the settled green run and clear it automatically
  with COUNT still at 00. No additional tiles start another pass
  (PDP-004).

### Constraint Genes

- CON-001: the six numbered columns and fixed row positions keep their
  identity. A swap exchanges contents, with one panel per occupied cell
  (PDP-002, PDP-003).
- CON-020: the stage starts with one accepted swap available. The last
  swap can still succeed after its effects resolve. Exhaustion with panels
  remaining fails the attempt (PDP-003 to PDP-005).

### Information Genes

- INF-001: panel types, spatial layout, pair cursor and remaining swap
  count are visible from the settled position. The separate TIME display
  shows elapsed time (PDP-002, PDP-003).

### Objective Genes

- OBJ-007: remove all six starting panels, with completion credited
  only when the second removal empties the board (PDP-003, PDP-004).

### Time Genes

- TIM-001: one committed swap initiates the complete automatic sequence.
  With no additional swap available in this stage, the cascade settles
  before the result and the next puzzle. This does not attest to input
  gating in other modes or stages (PDP-003 to PDP-005).

## Reproducible transitions

Number columns from left to right and rows from the bottom. Only the two
lowest rows have panels before this move.

| Before | Action | Local resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| COUNT 01, bottom row green, green, cyan, cyan, empty, cyan and green above column 3 | Move the cursor onto the bottom pair at columns 5 and 6 | Layout and COUNT 01 remain | Cursor placement and the charged swap are distinct | PDP-002, PDP-003 |
| The cursor covers the vacancy and the far-right triangle | Commit the highlighted swap | The triangle enters column 5, COUNT becomes 00 and columns 3–5 begin clearing | The budget is spent once while the first match resolves | PDP-003 |
| The bottom-row cyan support is cleared | Let the active resolution finish | The unsupported square from row 2 falls to row 1, joining squares at columns 1 and 2 | Gravity creates a second qualifying pattern | PDP-004 |
| Three greens are now aligned and COUNT remains 00 | Let the second removal settle | The board is empty, STAGE CLEAR shows and a password follows | The last swap can clear after its full resolution | PDP-004 |
| Return conceptually to the six-panel layout and COUNT 01 | Instead exchange occupied bottom columns 2 and 3 | The model produces no triple, with six panels remaining and the budget exhausted | A legal swap alone does not satisfy the completion condition | PDP-005 |

## Strategic and experiential structure

Consider what will be unsupported after a candidate swap's first removal.
The final two green squares need the square above column 3 to fall. Applying
the match predicate just once cannot explain the clear. The timer display
does not spend the move allowance.

## Replay and variation

The starting layout and allowance agree across the archival diagram and
both captures. The witnesses move the cursor and advance at different
speeds. The documented X/Y recovery controls are outside this route.
The counterfactual uses a legal occupied exchange to distinguish move
acceptance from successful match settlement.

## Adjacent systems and history

[Royal Match](royal-match.md) and [Candy Crush Saga](../a-f/candy-crush-saga.md)
share move-limited matching and gravity-created cascades. Both use
match-valid exchanges and refill their boards. This Panel de Pon packet
allows a move into a vacancy, starts with a fixed finite panel set and
requires an empty field.

## Normalised genome

- Action: ACT-011, ACT-721.
- System Behaviour: SYS-010, SYS-011, SYS-012.
- Constraint: CON-001, CON-020.
- Information: INF-001.
- Objective: OBJ-007.
- Time: TIM-001.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `748` (`GAME-0001`–`GAME-0748`).
- Exact genome matches: none.
- Tied near matches: `GAME-0009` — Royal Match (`9 / 17 = 0.529412`); `GAME-0109` — Candy Crush Saga (`9 / 17 = 0.529412`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Royal Match (GAME-0009)](royal-match.md) | ACT-011, CON-001, CON-020, INF-001, OBJ-007, SYS-010, SYS-011, SYS-012, TIM-001 | Both share matching, gravity, cascades and a finite move allowance. Panel de Pon can use the empty slot and wins by removing the finite authored set. Royal Match checks the swap's match eligibility and repopulates the board while pursuing declared targets. | Near, `0.529412`. |
| [Candy Crush Saga (GAME-0109)](../a-f/candy-crush-saga.md) | ACT-011, CON-001, CON-020, INF-001, OBJ-007, SYS-010, SYS-011, SYS-012, TIM-001 | Both can credit a target through a match followed by gravity and another removal. Panel de Pon spends one move on a vacancy and demands an empty field. Candy Crush Saga's order scope allows refill and special candies while counting the declared collection target. | Near, `0.529412`. |

## Taxonomy impact

Reuse the distinct boundaries for an occupied exchange, a move into a vacancy,
material removal, column collapse and repeated resolution. A one-swap puzzle
does not introduce another match or cascade gene.

## Negative results

- No strip rises or refills the board in this packet.
- COUNT 00 during the active cascade is not a failed result.
- The scope does not supply match-valid rejection, garbage or
  a separate timer-loss branch.

## Delta summary

Add the original Japanese Puzzle stage 1-05 record with an observed
two-clear trace and a documented modelled alternative.

## New facts

- A single counted swap forms the cyan run. The green run follows
  entirely from support removal and vertical collapse.
- The displayed result is checked after both matches resolve. Merely
  reaching zero moves does not decide it while the cascade is active.

## New genes

None. Ten existing definitions cover this packet.

## New combinations

None. COMB-0009 requires match-valid exchanges and refill that are outside
this ruleset. No verified combination is a proper subset.

## Taxonomy changes

No new definition, family, or combination.

## Next recommended game

Continue Selection 066 with Prince of Persia: The Lost Crown on PlayStation 5.

## Why this game

The single move reveals the difference between immediate matching and
a second board transformation generated by the first.

## Review status

Reviewed 2026-11-27. Exact playback devices, button timing and the
scope-excluded undo path have not been verified by direct play.
