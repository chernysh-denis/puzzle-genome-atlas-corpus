---
game_id: GAME-0873
slug: slay-the-princess-the-pristine-cut
game_title: "Slay the Princess: The Pristine Cut"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-232
    - ACT-341
  system:
    - SYS-2275
    - SYS-2276
  constraint:
    - CON-336
    - CON-788
  information:
    - INF-757
  objective:
    - OBJ-426
  time:
    - TIM-002
---

# Game: Slay the Princess: The Pristine Cut — the Damsel branch

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The first woodland approach establishes decisions that change what
happens when the game returns to the same path.

## Analysis scope

- Version / ruleset: commercial PlayStation 5 release of The Pristine
  Cut, October 24, 2024, with English interface and subtitles. Black
  Tabby Games developed it and Serenity Forge published it on
  PlayStation. Target: `PLAT-PLAYSTATION-5`.
- Packet: the Chapter I woodland opening, unarmed descent, attempted
  rescue, door obstruction, the Narrator's intervention and resistance.
  End at the first playable decision on the returning woodland path
  in Chapter II: The Damsel, including its first new voice exchange.
- Primary decision loop: read the current menu, pick a marked inquiry
  or commit a reply or scene action, read the resulting scene, then
  decide from the altered options.
- Success: the first chapter settles into the named Damsel chapter and
  exposes a playable choice. A failed escape in the fiction can reach
  this boundary.
- Included: optional inquiry markers, the choice to leave the blade,
  contextual fixtures, the imposed action with a contrary response,
  the retained branch result and the altered dialogue on return.
- Excluded: outcomes past the opening of Chapter II, other complete
  routes, final endings, gallery criteria, save/load behaviour, exact
  input latency and other editions.
- Direct-play status: no personal PlayStation 5 session. The official
  product and publisher records establish the edition. Muted frame
  samples and English subtitles from W1 show the branch. G1
  corroborates the choice order and a contrasting successor. The
  exact PS5 build in W1 remains unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| STP-001 | The PS5 commercial release is dated October 24, 2024 and offers English screen text. | Confirmed | Direct | High | P1; P2 identifies developer and publisher. |
| STP-002 | The first woodland menu shows explicitly marked optional inquiries beside committing responses. Further authored choices and scene actions are selected from the current list. | Observation | Corroborated | High | W1 1:05–5:23; P1 describes play without timed button input; P2; G1. |
| STP-003 | The observed descent leaves the blade upstairs, approaches the Princess with a rescue reply and permits examination of her chains. | Observation | Corroborated | High | W1 5:40–8:55 and 14:20; G1 contrasts the armed descent and later surrender. |
| STP-004 | The upstairs door is closed when the return is attempted. The menu permits further inquiry or going down again. The route returns to the Princess and commits to freeing her. | Observation | Corroborated | High | W1 12:50–16:30; G1. |
| STP-005 | The Narrator overrides the attempt to leave together. The action list presents a warning amid repeated forced options. Warning and resistance keep the contrary branch available. | Observation | Corroborated | High | W1 16:42–18:15; G1 lists the warning and resistance responses. |
| STP-006 | The failed escape settles Chapter I, shows Chapter II: The Damsel and returns to the woods. The new menu allows questions about the repetition, and the Voice of the Smitten joins the conversation. | Observation | Corroborated | High | W1 20:08–21:22; G1 identifies the successor. |
| STP-007 | A superficially similar rescue and resistance sequence can instead open The Prisoner when the documented branch takes the blade before descending and relinquishes it during the encounter. | Observation | Limited | Medium | G1 reports both paths; W1 directly shows only the unarmed route. No claim that blade history alone explains all Chapter II routes. |

## Basic data

- P1: [United States PlayStation Store listing for PS5](https://store.playstation.com/en-us/concept/10011143).
  Identifies the product, release date, English option, publisher and
  no-time-limit accessibility description.
- P2: [Serenity Forge's release page](https://serenityforge.com/games/slay-the-princess).
  Identifies Black Tabby Games, the October 2024 release, the premise
  and the role of choices in the branching presentation.
- W1: [RedRawNes's attributed PS5 Pristine Cut run](https://www.youtube.com/watch?v=c4JWSF5wj2I).
  The early approach opens with the questions. The sampled basement
  and door frames show the unarmed rescue conditions. The forced menu
  is visible around 17:15. The Damsel title is legible around 20:22.
  At about 20:46 the new scene offers replies about the return, and
  around 21:02 the added Voice of the Smitten is labelled in the text.
- G1: [Anyka Pettigrew's Pristine Cut route account, October 30, 2024](https://www.digitaltrends.com/gaming/slay-the-princess-the-pristine-cut-how-to-get-all-new-routes/).
  Its Damsel and Prisoner precursors document the contrast. Later
  chapters described by the guide are outside the packet.
- Family: `FAM-011`. The woodland setting repeats, with progression
  under the settled route and observable changes to the current
  voices and questions.

## Mechanical decomposition

### Action Genes

- `ACT-232` — Commit a rescue reply, then choose a different contextual
  response when the Narrator intervenes. STP-002–STP-005.
- `ACT-341` — Address the chains or upstairs door through the offered
  object action. The selection changes local progression or reports
  the fixture's blocked state. STP-003–STP-004.
- Candidate genes: no free movement, timing combination or aimed
  attack in this packet.

### System Behaviour Genes

- `SYS-2275` — Settle the earlier sequence into an authored successor.
  Reuse the opening location while changing the participant set and
  available dialogue. STP-006–STP-007.
- `SYS-2276` — The Narrator interposes a contrary action after the
  rescue commitment. The exposed warning choice lets the player
  oppose it before the scene settles. STP-005.
- Resolution order: approach, blade decision and rescue reply,
  door obstruction and rescue commitment, forced action and
  selectable response, closing consequence, Chapter II opening.
  STP-003–STP-006.

### Constraint Genes

- `CON-336` — The later branch uses prior choices, including the context
  established on descent. The compared rescue courses reach
  different named chapters. STP-003 and STP-006–STP-007.
- `CON-788` — The shut upstairs door blocks traversal. Going back down
  remains an available scene action. STP-004.
- Scarce opportunity: only current authored options can be committed.
  No numeric inventory budget or response deadline is shown here.

### Information Genes

- `INF-757` — Mark optional inquiries visibly beside the remaining
  scene actions and replies. The tag identifies the current type of
  reply without naming a future route. STP-002–STP-004.
- The new chapter title and speaker label reveal the successor
  only after settlement. STP-006.

### Objective Genes

- `OBJ-426` — Complete the episode by reaching the resulting named
  chapter and its actionable opening. Failure of the rescue in the
  fiction does not prevent progression into that successor.
  STP-005–STP-006.
- Success does not depend on a scene score or a visible health
  threshold. Later route outcomes are outside scope.

### Time Genes

- `TIM-002` — Read and choose from the current response list at the
  player's pace. Narrative delivery and discrete selection are
  separate, with no response countdown in this packet.
  STP-001–STP-002.
- Candidate genes: repeated scenery is not evidence of a fixed
  elapsed-time reset or of a sampled continuous rewind.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| Opening narration on the woodland path | Select a marked inquiry and return to the current list | The Narrator answers while the woodland scene and commitment options remain. | STP-002 |
| Blade available upstairs | Continue into the basement without taking it and choose the rescue reply | The Princess responds to the declared intent; the menu offers examination of her chains. | STP-003 |
| At the blocked upstairs exit | Address the closed door, then choose to return downstairs | The shut door still obstructs the path. The scene returns to the Princess. | STP-004 |
| The rescue is committed and the door is approached | Read the intervention list and choose the contrary warning | The Narrator redirects the protagonist while the menu still admits a response against it. | STP-005 |
| Rescue and resistance sequence closes | Read the next chapter and continue to its first choice | The forest repeats under The Damsel, with a question about the return and a new speaker. | STP-006 |
| Contrasting route starts with the blade according to G1 | Relinquish it inside and follow the documented rescue sequence | G1 reports The Prisoner. This is a comparison witness, not a second PS5 run. | STP-007 |

## Strategic and experiential structure

Inquiry gives the player more context before choosing how to act.
Early commitment can matter later even if two routes both seem
to promise a rescue. The apparent objective of escape and the
mechanical boundary of chapter advancement diverge. The failed
attempt still changes what becomes available on the woodland path.

## Replay and variation

The unarmed route leads to The Damsel in W1. G1 compares an armed
approach that changes course later and leads to The Prisoner. This
does not isolate a single sufficient flag, as the documented
precursors to the rescue include different responses. The forced
menu remains a local decision and does not demonstrate independent
simulated character control.

## Adjacent systems and history

The publisher describes new and expanded chapters and a gallery in
The Pristine Cut. The route in this record ends at the opening of
The Damsel, so gallery credit, later variants and persistence
through a restart are outside the decomposition.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-232`, `ACT-341` | Contextual replies and addressed fixtures |
| System Behaviour | `SYS-2275`, `SYS-2276` | Authored successor, reused opening and contrary response under override |
| Constraint | `CON-336`, `CON-788` | Prior decision predicate and locked door |
| Information | `INF-757` | Visible optional inquiry marker |
| Objective | `OBJ-426` | Named playable Chapter II opening |
| Time | `TIM-002` | Self-paced selection |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `872` (`GAME-0001`–`GAME-0872`).
- Exact genome matches: none.
- Tied near matches: `GAME-0770` — Open Roads (`3 / 14 = 0.214286`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0770` — Open Roads | `ACT-232`, `ACT-341`, `TIM-002` | Both let the player inspect objects and commit authored replies at their own pace. Open Roads uses inspected material to deepen a two-character investigation. This route uses the earlier replies and actions to select the altered return, with an imposed action interrupting the rescue. | Near, `0.214286` |

## Taxonomy impact

[Taxonomy Change 612](../../../research/taxonomy-changes/TAXONOMY_CHANGE_612.md)
isolates the altered return, the imposed action with an available
counteraction, the inquiry marker and the packet completion boundary.
Five existing definitions transfer.

## Delta summary

The first chapter uses a series of contextual choices to determine
the next chapter. Reused scenery on the return gives access to a
new dialogue state rather than resetting the previous choices.

## New facts

- STP-003 and STP-007 distinguish entering with the blade and later
  giving it up from leaving it upstairs before entering.
- STP-005 identifies the actual choice that persists inside the
  imposed action sequence.
- STP-006 verifies the titled route and changed participants on the
  same woodland approach.

## New genes

- `SYS-2275`, `SYS-2276`, `INF-757`, `OBJ-426`.

## New combinations

- None. The subset scan supports no reusable combination in this packet.

## Taxonomy changes

- Four additions and five reuses. See
  [Taxonomy Change 612](../../../research/taxonomy-changes/TAXONOMY_CHANGE_612.md).

## Negative results

- A chapter return does not imply recovery of the exact opening state.
- No claim that every question changes the successor or that blade
  history is sufficient by itself to determine every successor.
- No exact PS5 executable revision or cross-session persistence
  claim.

## Follow-up

Compare two matched PS5 rescue traces with the single initial blade
choice changed where the script allows it. Record the response
differences before testing any save/load claim.

## Next recommended game

`GAME-0874` — MotorStorm: Arctic Edge, North American PlayStation
Portable release. Trace one race or timed split and its terrain rule.
