---
game_id: GAME-0805
slug: the-typing-of-the-dead
game_title: The Typing of the Dead
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-988
    - ACT-989
  system:
    - SYS-045
    - SYS-215
    - SYS-822
    - SYS-915
    - SYS-2160
  constraint:
    - CON-918
  information:
    - INF-179
    - INF-695
  objective:
    - OBJ-029
  time:
    - TIM-003
---

# Game: The Typing of the Dead

## Analysis scope

- Version / ruleset: Sega's 2001 English North American Dreamcast
  commercial disc, US product 51144. Original one-player gameplay
  uses a Dreamcast keyboard in port A. The captures show the English
  Dreamcast menus. No disc hash or physical setup was inspected.
- Structured analysis target: Arcade Mode, Story Mode, Chapter 1,
  `A Prelude`. Scope begins as the first three street opponents'
  boxes become actionable. W1 shows `DC`, `3D` and `LA`.
- Primary decision loop: read each label and its approach state.
  Type the first required character to address one target, then
  enter its remaining characters in order as the other threats
  advance. Either finish the string or use Esc to discard the
  partial entry and choose another target. Assess the next hostile
  after each completion.
- Positive local exit: resolve the three active targets and let the
  authored camera enter the building until the next pair's labels
  appears. Stop before entering their first character.
- Negative boundary: a live opponent can attack while current
  typing continues. Story Mode can exhaust its life stock, but
  continue offers, economy and whole-chapter outcomes are outside
  the observed successful window.
- Included: per-character addressing and validation, exclusive
  partial progress, cancellation, threat and suffix indicators,
  a grade at target resolution, local enemy motion and camera release.
- Excluded: shared-initial tie policy, exact error penalties and
  speed thresholds, later stages, life/credit economy, bonus-gauge
  arithmetic, boss question tables, Dreamcast Original and Training
  modes, arcade board, PC editions and other localized vocabularies.
- Direct-play status: no own Dreamcast launch, disc inspection or
  input recording. Sega's manual establishes input rules and two
  Dreamcast sessions corroborate visible changes. Esc is documented
  by Sega and a first-hand Dreamcast guide rather than signalled
  independently in the witnessed opening. Frame inspection was
  performed in the background without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `TTD-001` | The retail North American Dreamcast edition uses a keyboard. The documented US product is 51144, released in 2001. The footage does not establish a disc hash. | Observation | Corroborated | High | P1, R1, W1, W2 |
| `TTD-002` | With several active labels, the first matching key addresses its target. Correct successive characters remove the required suffix one character at a time. Finishing it defeats the selected hostile. | Observation | Corroborated | High | P1, R2, W1, W2 |
| `TTD-003` | One partial entry owns input. Esc restores the uncompleted target's full entry and releases targeting so another first character can select a different target. | Observation | Corroborated | High | P1, R2 |
| `TTD-004` | Target corners identify the locked entry. The original text and remaining characters occupy separate lines. Frame colour marks an advancing threat and flashes during attack. | Observation | Corroborated | High | P1, W1, W2 |
| `TTD-005` | Each completed target receives an A–E speed grade independently of the required group clearance. Approaching hostiles keep moving while the player types. | Observation | Corroborated | High | P1, W1, W2 |
| `TTD-006` | Chapter 1 begins with three street targets. Finishing the group releases a camera passage through a doorway to two more targets. | Observation | Corroborated | High | R2, W1, W2 |

## Basic data

- Release / origin: Sega, North American Dreamcast, January 23, 2001
  in the release index. Smilebit is credited in the Dreamcast footage.
- Platform: `PLAT-DREAMCAST`, licensed English disc.
- Mechanical families: real-time system pressure (`FAM-010`) and
  ordered dependency sequencing (`FAM-017`).

### Sources and limits

- P1 — [Sega's North American Dreamcast instruction booklet](https://www.digitpress.com/library/manuals/dreamcast/typing_dead.pdf).
  Printed pp. 2–5 explain the keyboard, targeting, cancellation,
  ordered typing, case-insensitive letters and optional spaces.
  The game display on pp. 8–9 documents the two word lines,
  corner target markers, colour stages and per-target speed grade.
  Arcade Story versus Training appears on pp. 12–14.
- R1 — [Dreamcast US release record](https://gamefaqs.gamespot.com/dreamcast/250638-the-typing-of-the-dead/data).
  Identifies Sega's US commercial disc 51144, barcode 010086511444
  and the January 2001 retail date. The book's 2000 print data is
  separate from the documented sale date.
- R2 — [Brak2000, first-hand Dreamcast FAQ](https://gamefaqs.gamespot.com/dreamcast/250638-the-typing-of-the-dead/faqs/11212).
  Targeting and Chapter 1 Path A describe exclusive input, Esc,
  the three two-character prompts followed by the first interior
  pair. Later written branches and rankings are outside the trace.
- W1 — [LongplayArchive, Dreamcast NTSC recording by Spazbo4](https://www.youtube.com/watch?v=rgnKzbg8F5c&t=184s).
  Arcade Mode, Story Mode and `A Prelude` are visible at
  3:04–3:17. At 3:44–3:45, all three opening two-character
  labels appear. At 3:45.75 the middle `3D` has target corners
  and its lower line reads `D`. At 3:46 its label yields Rank A
  while the nearby `LA` has turned red. The latter and `DC`
  resolve by about 3:47.25. At 3:54.50, after camera passage into
  the building, `CM` and `NY` are present. The input sequence is
  inferred from the displayed prefix, not a controller overlay.
- W2 — [NintendoComplete, Dreamcast recording and options](https://www.youtube.com/watch?v=uQQ-UJYMeu4&t=215s).
  Its options show Normal difficulty and Normal word size around
  3:38. Arcade Mode, Story Mode and Chapter 1 follow at 3:51–3:59.
  At 4:27.50 the same street positions carry different entries.
  All three resolve by 4:29.00. The doorway leads to the new
  pair `AC` and `IQ` at about 4:35.75. W1's settings are not
  copied from W2.

## Mechanical decomposition

### Action Genes

- `ACT-988` — Address one of the current opponents with the first
  character of its visible label, then enter the rest in order.
  TTD-002.
- `ACT-989` — Explicitly drop the unfinished entry with Esc so
  another threat can be selected. TTD-003.

### System Behaviour Genes

- `SYS-045` — Hostiles continue their authored approach without
  a player motion command. TTD-004–TTD-005.
- `SYS-215` — The player can defeat targets through text completion
  while surviving enemies can reach an attack. TTD-002–TTD-005.
- `SYS-822` — Each bounded completed entry receives its elapsed
  typing grade. Finishing the group is a separate condition. TTD-005.
- `SYS-915` — Clearing the current required set allows the
  camera to move through the doorway to the next group. TTD-006.
- `SYS-2160` — Accept the next correct character for the selected
  target, update the remaining entry, and defeat that target when
  no required characters remain. TTD-002.

### Constraint Genes

- `CON-918` — A partial entry owns input until it finishes or
  its progress is discarded by the cancellation command. TTD-003.

### Information Genes

- `INF-179` — The current street view exposes the positions
  and motion of the three visible threats. TTD-004–TTD-005.
- `INF-695` — Each attached panel exposes the original text and
  remaining suffix, highlights selection in its corners and
  displays approach state on its border. TTD-004.

### Objective Genes

- `OBJ-029` — Clear all three required street targets in
  the bounded fight. TTD-006.

### Time Genes

- `TIM-003` — Choose a target and type while all live
  enemies continue to move. TTD-005.

## Reproducible transitions

| Before | Action | Result | Evidence |
| --- | --- | --- | --- |
| Three targets stand in the opening street with `DC`, `3D` and `LA` visible. | Start typing the middle entry with `3`. | The middle panel is marked as active and its lower suffix contracts to `D`. | TTD-002, TTD-004, W1 3:44.25–3:45.75 |
| The selected `3D` still requires `D`. | Complete it with the remaining letter. | The middle opponent is defeated and gets Rank A, while the red-bordered `LA` is still unresolved. | TTD-002, TTD-005, W1 3:45.75–3:46.00 |
| A partly typed target is selected and another threatens sooner. | Use Esc, then start the alternate label. | The old entry loses its partial progress. A new first character can lock the other label. The cancellation branch is documented. | TTD-003, P1 and R2 |
| Two opening labels remain after the first defeat. | Finish the right label and then the left label. | Each receives its own grade. With all three resolved, the camera follows the released route. | TTD-005–TTD-006, W1 3:46.25–3:53.75 |
| The camera enters the building. | Let camera travel finish without starting a new entry. | Two new labels become actionable. The packet ends at this handoff. | TTD-006, W1 3:54.50 and R2 |

## Strategic and experiential structure

- A short label may resolve quickly, but box colour and closing
  distance reveal the cost of leaving another target active.
  The first character is a target choice in addition to being
  a step toward completion.
- After targeting, the visible suffix and rivals' approach set the
  choice between spending the remaining keystrokes and discarding
  partial work. Abandoning an entry does not preserve a second
  parallel prefix.
- The clearance predicate cares about completing all local targets.
  The per-target typing grade feeds a separate score distinction.
  Exact speed cutoffs are not inferred from one sequence.

## Replay and variation

- Retail gameplay supports labels of different lengths later.
  The accepted demonstrations establish a two-character opening,
  not a fixed alphabet, seed or complete generation rule.
- A reproduced trace can choose a different order. The opening
  target set and the route release supply the comparison boundary.

## Adjacent systems and history

- The Dreamcast-specific Original Mode adds coins and usable
  items. Those and the separately timed Training Mode are excluded.
- The resemblance of the rail layout to a light-gun game does not
  imply an aim cursor, line-of-sight shot or ammunition mechanic.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-988`, `ACT-989` | First character, next character, Esc cancellation |
| System Behaviour | `SYS-045`, `SYS-215`, `SYS-822`, `SYS-915`, `SYS-2160` | Live approach, hostile exchange, speed grade, camera release and suffix completion |
| Constraint | `CON-918` | One partial target entry and the release rules |
| Information | `INF-179`, `INF-695` | Current field, word and suffix, selection and approach cues |
| Objective | `OBJ-029` | Clear the three initial street hostiles |
| Time | `TIM-003` | Live motion and attack during input |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `804` (`GAME-0001`–`GAME-0804`).
- Exact genome matches: none.
- Tied near matches: `GAME-0443` — Time Crisis (`5 / 20 = 0.250000`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0443` — Time Crisis | Current combat view, finite encounter objective, live hostile exchange, clearance-gated camera and real-time progression. | Time Crisis couples a pedal to protection and refill, then requires spatially aimed shots before its countdown expires. The Typing of the Dead chooses an enemy by its first required character and resolves it by completing the addressed suffix under local threat. | Near, `5 / 20 = 0.250000` |

## Taxonomy impact

- Seven definitions reused and five added. See
  [Taxonomy Change 545](../../../research/taxonomy-changes/TAXONOMY_CHANGE_545.md).

## Delta summary

## New facts

- [Observation | Corroborated | High] Typed identity both addresses
  the hostile and begins incremental progress on its attached label.
- [Observation | Corroborated | High] Targeting persists across that
  partial progress until local completion or explicit abandonment.

## New genes

- [Observation | Corroborated | High] `ACT-988`, `ACT-989`,
  `SYS-2160`, `CON-918`, `INF-695`.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_545`
  adds five definitions and retains previous signatures.

## Negative results

- [Observation | Direct | High] The evidence keeps movement live,
  with no checkpoint at the end of a partial string.
- [Observation | Limited | High] Equal-first-character arbitration,
  individual wrong-key costs and timing thresholds are unverified.

## Follow-up

- Continue [Selection 073](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_073.md)
  with The Hundred Line -Last Defense Academy- on Nintendo Switch.
