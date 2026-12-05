---
game_id: GAME-0833
slug: unbeatable
game_title: UNBEATABLE
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-1010
  system:
    - SYS-2201
  constraint: []
  information:
    - INF-719
    - INF-720
  objective: []
  time:
    - TIM-003
---

# Game: UNBEATABLE

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: the commercial English PlayStation 5
  edition, released December 9, 2025. The console witness is
  described by its author as base PS5 gameplay on
  version 1.5.7.2. This version is attributed to the
  recording. Neither installed files nor the package
  revision were inspected. The US product identifier is
  UP3639-PPSA21262_00-0702192039072195.
- Structured target: PLAT-PLAYSTATION-5, Story mode. Use
  the logical high and low attack controls in the witnessed
  setup. The opening in-game prompt shows L1 for the low
  punch. Other button assignments and the exact difficulty
  in that recording were not verified.
- Entry: the first chart at Ground Zero in Episode 1,
  Beautiful Morning With You. Start at the first low-punch
  prompt after the opening confrontation. The playfield
  already shows the two lanes and the shared judgement line.
- Primary decision loop: read the height of the approaching
  event. Match the high or low command to its lane and time
  the strike to the line. Use the local grade, then check
  the running streak, score and accuracy while the chart
  continues.
- Exit: the first six consecutive judged hits in the
  witnessed segment, with the HUD showing x6 and Full Combo.
  Stop at that readout before the edit to another sample.
  This is a research boundary within the chart.
- Included: the low-punch instruction, both single-note
  channels, arrivals from the right, timed taps, local
  judgement and running indicators within the six-hit prefix.
- Excluded: onboarding audio calibration, later holds,
  paired events, misses and their consequences, the remainder
  of the chart and episode, song settlement, Arcade mode,
  assistance, remapping, other platforms, demos, `[white label]`
  and later patches.
- Potential scoped modules: a later held note with release
  timing, or a separate chart sample that includes missed
  inputs and recovery.
- Direct-play status: no personal PS5 session, executable
  inspection or controller trace. Attributed commercial
  PS5 footage was inspected as silent frames in the
  background. A separate release-day walkthrough identifies
  the Episode 1 setting and corresponding opening chart;
  its controls are not used as PS5 evidence.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `UB-001` | The commercial PS5 release is dated December 9, 2025. W1 describes its gameplay as base PS5 version 1.5.7.2. | Observation | Corroborated | High | P1, P2, W1 description. |
| `UB-002` | This opening chart uses two height-separated note paths intersecting one judgement line. The first teaching overlay calls for L1 to punch low in W1's setup. | Observation | Corroborated | High | P1, W1 7:23–7:29, W2 32:40–32:47 for the matching scene. |
| `UB-003` | A low note resolves with Good and the visible streak becomes x1. Later high notes resolve with Perfect and upward strike animations. The appropriate command is tied to note height as the event reaches its intersection. | Observation | Corroborated | High | P1, W1 7:28.7–7:33, W2 32:45–32:54. |
| `UB-004` | After the initial instruction, cues continue to arrive while the player responds. The fragment shows Good and Perfect, signed readouts beside some Perfect labels and changing score, accuracy and streak. | Observation | Direct | High | W1 7:28.7–7:36.2. The footage provides no hidden timing or scoring formula. |
| `UB-005` | The two later lower strikes follow upper strikes. The HUD shows x6 and Full Combo at the boundary. This is an intermediate readout. | Observation | Direct | High | W1 7:33.5–7:36.2. |

## Basic data

- Origin: D-CELL GAMES and Playstack.
- Family: FAM-010 for independent cue arrivals that
  constrain the timing of the lane choice and strike.
- P1: [PlayStation Store's commercial PS5 listing](https://store.playstation.com/en-us/product/UP3639-PPSA21262_00-0702192039072195).
  The page dates the released product and describes
  the two logical directions for rhythm play.
- P2: [Developer press kit](https://whitelabel.unbeatablegame.com/press-kit).
  Its full-game entry dates the commercial release.
  The pre-release [PlayStation developer article](https://blog.playstation.com/2024/08/19/unbeatable-new-song-and-immersive-ps5-gameplay-detailed-for-the-rhythm-based-anime-adventure/)
  identifies Beat and the PS5 rhythm gameplay.
- W1: [Admiralvic's base PS5 recording](https://www.youtube.com/watch?v=HxQHsEelIOc&t=443s),
  with author-attributed version 1.5.7.2. The
  uninterrupted excerpt runs from the first low-punch
  lesson to the HUD showing x6. The creator overlays
  additional button labels around 7:30. The in-game L1
  tutorial and the documented logical actions support
  the admitted control claim.
- W2: [Release-day Episode 1 walkthrough](https://www.youtube.com/watch?v=r-qYuuRDucs&t=1958s).
  It locates the confrontation after Quaver's Ground Zero
  performance and shows the same opening lane layout.
  Its button glyphs differ from the PS5 excerpt, so it
  is only used to locate and corroborate the story segment.

## Mechanical decomposition

### Action Genes

- `ACT-1010` commits the strike for the approaching
  note's height. Low handles the bottom lane. Upper
  cues require the high attack. The timing of each
  discrete response depends on arrival at the line.
  `UB-002`, `UB-003`.

### System Genes

- `SYS-2201` judges the correspondence between the
  authored note, attack channel and time of a response.
  The witnessed prefix credits both low and high hits
  with local grades as the chart continues. It visibly
  counts consecutive accepted strikes, including the
  opening Good. No score equation is admitted.
  `UB-003`, `UB-004`, `UB-005`.

### Information Genes

- `INF-719` previews approaching cues' lanes and their
  relative time to the shared hit line. The target
  circles mark two heights at the same horizontal
  intercept. This indicates which attack to prepare
  while the note is still approaching. `UB-002`.
- `INF-720` shows a local hit grade, some signed
  figures with Perfect and separate running score,
  accuracy and streak. Review can distinguish a
  successful but non-Perfect hit from a Perfect hit
  while both sustain the sampled streak.
  `UB-003`, `UB-004`, `UB-005`.

### Time Genes

- `TIM-003` advances the active chart after the first
  instruction. Later notes move toward the line on
  the running timeline while the player commits
  attacks. The opening tutorial overlay is a separate
  gated segment. `UB-004`.

### Constraint and Objective Genes

- The channel and timing conditions are part of the
  judged note transition. The six-hit stopping point
  does not claim a separate game objective.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| First lower cue reaches the instructional boundary | Follow the low-punch prompt in the shown control setup | The chart resumes with a Good judgement and x1 | Lower channel and local credit | `UB-002`, `UB-003` |
| After the first pair of low strikes, approaching note on the upper path | Time a high punch to the line | A high strike resolves, Perfect appears and the streak goes to x3 | Upper lane uses its own response channel | `UB-003` |
| New upper cue advances after the preceding hit | Continue the high response at the next due time | The next hit is credited at x4 while the timeline continues | Consecutive accepted events use separate timing commitments | `UB-004` |
| The chart returns to the lower lane | Time the two later lower strikes | Perfect labels show signed readouts and the display reaches x6 with Full Combo | Running feedback remains distinct from song settlement | `UB-004`, `UB-005` |

## Strategic and experiential structure

Use vertical position to decide which strike to prepare
and distance to the line to time it. The grade reflects
the local strike. The separate running indicators tell
the player how the prefix is going without forcing a
menu stop or exposing a terminal result.

## Replay and variation

- Fixed in the witnessed prefix: two heights, one
  simultaneous judgement line, ordered individual
  arrivals, initial instruction and the displayed
  fields.
- Variable: the player's timing and therefore the
  earned local grades and statistics.
- The sample gives neither a tolerance in milliseconds
  nor a guarantee of its difficulty, offset setting or
  exact chart parity in another patch.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-1010` | lower or upper command; scheduled tap |
| System | `SYS-2201` | note arrival, matching channel, accepted timing and credit |
| Constraint | — | included within note judgement |
| Information | `INF-719`, `INF-720` | moving lane cues and one line; local grade and running summaries |
| Objective | — | no admitted separate objective |
| Time | `TIM-003` | forced live chart advancement after the scripted teaching prompt |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `832` (`GAME-0001`–`GAME-0832`).
- Exact genome matches: none.
- Tied near matches: `GAME-0391` — Uncharted 2: Among Thieves (`1 / 9 = 0.111111`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0391` — Uncharted 2: Among Thieves | `TIM-003`: opportunities change while inputs remain live. | Uncharted 2's suspended-train climb responds to shifting supports with movement and jumps. UNBEATABLE schedules two height-specific tap channels at a shared judgement line and exposes graded hit feedback. | Near, `0.111111` |

## Taxonomy impact

Reuse the existing time definition and admit four for the
two-channel action, note resolution and separate predictive
and retrospective displays. See
[TAXONOMY_CHANGE_573](../../../research/taxonomy-changes/TAXONOMY_CHANGE_573.md).

## Adjacent systems and history

The developer distinguishes the full Story and Arcade modes
and previously released `[white label]`. Upcoming or later
changes outside the witnessed PS5 version are not evidence
for this packet.

## Delta summary

Add the five-gene early PS5 chart segment, reviewed
bilingual presentation and original art showing two
independent lanes sharing the line.

## New facts

- The first lower hit can register Good while still
  extending the accepted streak.
- The observed upper strikes return Perfect feedback.
  The following lower pair reaches x6 before this
  sampled prefix ends.

## New genes

- `ACT-1010`, `SYS-2201`, `INF-719` and `INF-720`.

## New combinations

- None. No verified combination is a proper subset of this
  genome.

## Taxonomy changes

- Four operational definitions accepted as described above.

## Negative results

- No verified console build files, button trace, timeout,
  timing cutoff or score report for the complete song.
- No claim that holding, release, simultaneous hits or
  misses have the same judgement as the sampled taps.

## Follow-up

Extend a separate sample to the first explicitly taught
hold and compare its tail response with ordinary taps.
