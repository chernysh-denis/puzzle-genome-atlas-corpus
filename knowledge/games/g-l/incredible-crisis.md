---
game_id: GAME-0855
slug: incredible-crisis
game_title: Incredible Crisis
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-1032
    - ACT-1033
  system:
    - SYS-1013
    - SYS-1414
    - SYS-2248
  constraint: []
  information:
    - INF-744
  objective:
    - OBJ-419
  time:
    - TIM-003
---

# Game: Incredible Crisis — Taneo Dance Fever

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The dancer, prompts, chart and displayed retry number are parameters.

## Analysis scope

- Version / ruleset: North American commercial PlayStation retail
  release, English, 2000, SLUS-01225. Polygon Magic, Titus. The
  North American package is identified separately from the footage.
  Exact pressed or captured disc hash, console model and software
  settings are unverified.
- Structured target: PLAT-PLAYSTATION. First story minigame,
  Taneo Dance Fever, with four retries displayed at entry. Begin
  at the instructions and the first scrolling symbols.
- Primary decision loop: match a direction or face button as the
  symbol reaches the timing mark. Correct sequences can reduce
  stress. Mistakes move the stress meter toward failure. Switch
  to rapid presses of the cross button in the two spin prompts.
- Positive terminal: Game Clear appears and the next story scene
  starts before Bowling Inferno. Stop before input in that minigame.
- Negative terminal: the live stress gauge fills before the chart
  ends, the dancer snaps and Retry or Exit is offered. An observed
  Retry recreates the opening with one fewer available retry.
- Excluded: the subsequent chase and later minigames, chapter
  saving, no-stock behaviour, all-minigame menus, other regional
  editions, arcade release and unofficial recompilations.
- Direct-play status: no personal PlayStation or emulator execution,
  authenticated copy or control telemetry. Two English captures
  were inspected as silent background frames. One shows the
  failed dance and retry. The other follows the positive path
  through the next scene. The reports do not identify a hash of
  the game executable in either recording.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `IC-001` | Polygon Magic's title was released commercially by Titus in North America, with PlayStation disc identifier SLUS-01225. The playable trace starts in the first office exercise. | Observation | Corroborated | High | P1, P2, W1 4:45–5:25, W2 4:13–4:37. |
| `IC-002` | The opening instructs the player to match button and directional symbols. Mistakes worsen performance, good dancing can improve it, and this dance has no ordinary pause. | Observation | Corroborated | High | W1 5:10–5:25, W2 4:33–4:37, S1. |
| `IC-003` | A mixed sequence scrolls toward a marked position near the centre. Near alignment, a directional arrow or face-button symbol identifies the particular input to use. Timing is constrained, with exact tolerance unmeasured. | Observation | Corroborated | High | W2 4:44–4:52, 5:21–5:38, especially the enlarged triangle near Push at 5:44. W1 6:13–6:18, S1, S2. |
| `IC-004` | The stress fill can rise while the retry digit is unchanged. In the failed trace the meter approaches red with four still shown. The dancer snaps near the fill boundary before the sequence ends and the game presents its retry choice. | Observation | Corroborated | High | W1 5:54–6:25, including red at 6:18 and failure at 6:20. S2, S3. |
| `IC-005` | Two closing prompts call for rapid repeated cross presses. The silhouette fills as a distinct local surface and gives way to spin choreography. The amount required for any particular outcome remains unknown. | Observation | Corroborated | High | W2 5:58–6:04 and 6:14–6:21, S1, S2. |
| `IC-006` | The successful trace reaches Game Clear after both spin windows and transitions into the following construction scene. There is no separate judgement report in this handoff. | Observation | Direct | High | W2 6:29–6:45. |
| `IC-007` | In the failed trace, accepting Retry returns to the beginning of the same dance. The gauge clears and the visible retry count changes from four to three. | Observation | Corroborated | High | W1 6:23–6:35, S2. |

## Basic data

- Release / origin: Polygon Magic, Titus Software, 2000 North
  American PlayStation retail disc. Edition ID SLUS-01225. No
  exact November release day is used because the catalogues disagree.
- Platform and physical form: original English PlayStation CD and
  standard controller symbols. Sony's platform history supplies
  context rather than a download or re-release of the game.
- Puzzle family: FAM-010. A live changing play surface limits
  when a response can be made and how the player can recover.
- P1: [North American disc and packaging scans](https://www.psxdatacenter.com/games/U/I/SLUS-01225.html).
  Use Titus's printed artefact and serial. Ignore the page's
  generic pause line when the minigame's own instructions apply.
- P2: [Original USA medium identity](https://titlescreen.org/release/rt1w4d84/incredible-crisis),
  Redump entry for the original English PlayStation disc.
- W1: [Mr_GoonAndVOD's English first-play capture](https://www.youtube.com/watch?v=acV_2gkb4S4&t=310s),
  May 29, 2026. Use the instructions, fail state and accepted Retry.
  The marquee timers are streamer overlays.
- W2: [VICIOGAME Retro Games' English PlayStation capture](https://www.youtube.com/watch?v=LM_b0_iqNeQ&t=260s),
  May 25, 2022. Use the first dance and next scene. The left
  and right borders are added by the recorder.
- S1: [SBAllen's retail play guide](https://gamefaqs.gamespot.com/ps/256405-incredible-crisis/faqs/9698),
  November 26, 2000, Taneo Dance Fever.
- S2: [Joseph Shaffer's PlayStation guide](https://www.neoseeker.com/inc-crisis/faqs/45946-incredible-crisis-taneo.html),
  Taneo chapter 1 for centre timing, stress, retry and separate
  spin inputs. Its exact timing advice is hardware-dependent.
- S3: [Contemporaneous PlayStation first-hand review](https://ps.vgf.com/reviews/ic/index.htm),
  for the visible stress fill and ordinary failed-minigame reset.

## Mechanical decomposition

### State and objects

The routine retains a current moment on its chart and approaching
button and direction cues. The head-shaped display carries the
live stress fill and an independent retry count. In the spin
windows, a separate silhouette reports progress for repeated
cross presses. The story moves to a successor only after the
dance is cleared.

### Actions and controls

During the main routine press the matching D-pad direction or
face button as a symbol approaches the Push mark. In the closing
spin windows, replace selective rhythm presses with rapid repeated
cross presses. After failure use Retry to begin the same dance
again. Controller latency and hidden tolerance are outside the
trace. The exact division into cue blocks need not be assumed
for the measured failure or completion.

### Rules, constraints and timing

The stream advances during the decision. Its instructions forbid
ordinary pausing in this minigame. A missed or mistimed response can
raise stress. A string of accurate responses can improve it.
At the failure limit the chart stops early and the retry choice
takes over. A successful attempt reaches its scripted ending.
The state reached at zero retries and a required spin threshold
are not established by these two paths.

### Information and objectives

Read the current symbol and its relative position. Read head
colour and fill as risk and the numeral as retries remaining.
During a spin, read the local silhouette separately. Game Clear
and the immediate story successor establish positive completion
for this unit.

## Reproducible transitions

| Before | Action | Observed or documented result | Claim |
| --- | --- | --- | --- |
| First story dance instructions | Advance to Start | The office chart scrolls. Four retries are initially visible. | IC-001, IC-002 |
| Direction or face button approaches Push | Match its identity and moment | The chart accepts the timed response and continues. | IC-002, IC-003 |
| Several mistakes already resolved | Continue with bad or missed responses | The stress fill advances into red while the digit stays at four. The dancer snaps and the attempt ends before its normal endpoint. | IC-004 |
| Retry choice after the failed dance | Accept Retry | The first routine starts again and the count reads three. | IC-007 |
| The successful chart reaches its two spin prompts | Press cross rapidly in each | The local silhouette fills before the dance animation, separately from the stress display. | IC-005 |
| Final dance animation after the second spin | Let the stage settle | Game Clear appears, then the construction scene starts. | IC-006 |

## Strategic and experiential structure

The authored schedule requires reading two properties at once:
which button is due and when it is due. A local mistake can be
survived and corrected. Enough mistakes bring Retry into play
earlier than the normal ending. The closing prompts exchange
symbol selection for repeated taps on one button, so the correct
shape of input changes while the same encounter continues.

## Replay and variation

Select the North American game and start the first story dance.
For the positive trace, play the current chart and both closing
spin prompts. Record the visible Game Clear and successor.
For the negative trace, miss enough cues to see the stress and
retry states separately. Compare the list of cues across starts
but record the match rule independent of the supplied symbols.
The guide reports variation between attempts. No generation
algorithm or identical-chart requirement was confirmed.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-1032`, `ACT-1033` | Mixed controller-symbol timing and rapid cross presses in separate windows. |
| System Behaviour | `SYS-1013`, `SYS-1414`, `SYS-2248` | Live course-related stress, retry debit and the temporary silhouette phase. |
| Constraint | None | Exact timing, spin and stock-empty cutoffs not established. |
| Information | `INF-744` | Scrolling cue, fixed mark, stress fill and retry digit. |
| Objective | `OBJ-419` | Finish Taneo's dance and reach its successor scene. |
| Time | `TIM-003` | Real-time advancing prompts while active without ordinary pause. |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `854` (`GAME-0001`–`GAME-0854`).
- Exact genome matches: none.
- Tied near matches: `GAME-0406` — DanceDanceRevolution (`2 / 13 = 0.153846`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0406` — DanceDanceRevolution | `SYS-1013`, `TIM-003`: a live performance gauge responds to play while chart time keeps advancing. | The arcade chart uses foot panels and a song judgement summary with an aggregate rank. The office routine uses controller symbols, two rapid-input spin windows and its next story scene. | Near, `0.153846` |

## Taxonomy impact

Reuse three definitions. Add five boundaries for the symbol input,
rapid taps, temporary silhouette, independent gauge reading and
story clearance. See [Taxonomy Change 595](../../../research/taxonomy-changes/TAXONOMY_CHANGE_595.md).

## Adjacent systems and history

Bowling Inferno starts after this positive terminal and uses
separate pursuit and movement rules. The story's other
minigames, scoring between chapters and challenge menu have not
been decomposed here.

## Delta summary

The same dance advances through a mixed-symbol rhythm chart and
a pair of repeat-input spin windows. Stress can end it before its
regular ending, and Retry consumes a separate attempt resource.

## New facts

- Stress fill and retry stock coexist in one head-shaped display.
- The two spin windows use a temporary silhouette and rapid cross presses.
- Successful passage leads straight to the story successor.

## New genes

- `ACT-1032`, `ACT-1033`, `SYS-2248`, `INF-744` and `OBJ-419`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Five additions and three reuses. Earlier signatures remain unchanged.

## Negative results

- No direct run, control timing log or installed image hash.
- No exact stress increment, random sequence policy, minimum spin quota or empty-stock rule established.
- No grade requirement beyond the visible clear inferred from the positive trace.

## Follow-up

Use a verified original disc to capture controller inputs and
measure how individual misses change the fill. Compare low and
high spin fill at the ordinary terminal.
