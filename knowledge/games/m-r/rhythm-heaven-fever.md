---
game_id: GAME-0865
slug: rhythm-heaven-fever
game_title: "Rhythm Heaven Fever"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-791
  system:
    - SYS-736
    - SYS-822
    - SYS-1755
  constraint: []
  information:
    - INF-750
  objective:
    - OBJ-258
  time:
    - TIM-003
---

# Game: Rhythm Heaven Fever — cue a golf swing and settle the first song

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The throwers, button label, cue sounds, timing windows and rank names are
parameters. This packet contains no soundtrack or complete timing chart.

## Analysis scope

- Version / ruleset: English North American Wii retail disc RVL-SOME-USZ,
  released February 13, 2012. W1 is attributed to NTSC Wii and shows
  the English interface. Exact disc revision, capture hardware and
  capture settings were not independently verified.
- Structured target: `PLAT-NINTENDO-WII`. Single-player Hole in One,
  first exercise in Set 1. Start at the first Hole in One card before
  practising with Monkey and Mandrill.
- Primary decision loop: in practice, perform the offered toss lessons
  until their repeat counters credit the required responses. The
  interface also offers Skip practice. In the performance, prepare from
  the current thrower's cue, wait for the point of contact and press A
  once. Read the ball's flight or failed contact and repeat on the next
  scheduled toss.
- Positive terminal: finish the ordinary performance with OK or Superb
  and unlock Screwbot Factory. W1 records Superb with a medal.
- Negative branch: one mistimed swing changes the local result and the
  performance continues. Try Again on the first play does not unlock
  the successor.
- Excluded: exact timing and grade thresholds, Perfect streak accounting,
  Hole in One 2, remixes, two-player rules, Wii U and other regional editions.
- Direct-play status: no personal Wii session. Inspected visual frames of
  the English NTSC run in the background without audio. Verified the A
  instruction, practice repeats, change of thrower, ball trajectories,
  Simian Feedback, Superb, medal credit and the successor. Nintendo
  establishes the button input and US release. Firsthand guides
  establish the toss sounds and OK passage. Audio, executable and
  capture input latency were not independently analysed.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| RHF-001 | The analysed release is the English North American Wii retail game dated February 13, 2012. A single A press swings the club. | Observation | Corroborated | High | P1, P2, P3, C1, W1 around 04:25–04:40. |
| RHF-002 | The small monkey sends a slower ball, and the mandrill supplies a different cue for a faster one. Both use the same timed response, with no aim or power selection in this exercise. | Observation | Corroborated | High | P3, R1–R3, W1 practice and performance frames. W1 does not independently establish the sounds. |
| RHF-003 | The unskipped practice introduces the sources in stages and displays a remaining repeat or set count before the performance. The screen offers Skip practice. | Observation | Direct | High | W1 around 04:35, 05:03, 05:41, 06:07 and 06:42. |
| RHF-004 | The song schedules further tosses after a response. The cup view or visible ball trajectory provides local feedback. The written walkthrough distinguishes a cup shot, a deflection and a miss. | Observation | Corroborated | High | W1 around 07:00–08:35, R2 on the three local result classes, R3. |
| RHF-005 | The first ordinary stage is graded after the chart. OK suffices for progression, while W1 shows Superb and a medal, then the next game. | Observation | Corroborated | High | R1, R2, W1 at about 08:41–09:12. |

## Basic data

- Origin: Nintendo and TNX's Wii release. The North American retail date
  is February 13, 2012.
- Platform and product: Nintendo Wii, English NTSC retail disc
  RVL-SOME-USZ. Wii Remote face-button input.
- Mechanical family: `FAM-010`, acting at the right moment during an
  independently progressing performance.
- P1: [Nintendo's April 2012 release table](https://www.nintendo.co.jp/ir/pdf/2012/120427e.pdf#page=9),
  United States Wii software launch.
- P2: [Nintendo developer interview](https://iwataasks.nintendo.com/interviews/wii/rhythmheavenfever/0/0/),
  on choosing button input instead of repeated physical swings.
- P3: [Nintendo's original Wii minigame page](https://www.nintendo.co.jp/wii/somj/games/game5.html),
  Japanese publisher context describing the two throwers and A. Used
  only for this common interaction, not for English scoring details.
- C1: [North American disc catalogue](https://gamefaqs.gamespot.com/wii/609557-rhythm-heaven-fever/data),
  for the disc code and corresponding release date.
- W1: [LongplayArchive's attributed NTSC Wii recording](https://www.youtube.com/watch?v=IK9SBvAdis8),
  Hole in One at 04:06 and the transition to Screwbot Factory at 09:11.
  The sampled visuals include practice, the song, the evaluation and
  the board returning with a medal.
- R1: [Siliconera's launch-day playtest](https://www.siliconera.com/rhythm-heaven-fever-playtest-whoa-you-go-big-guy/),
  played version and pass boundary. Hole in One is the first available game.
- R2: [Bazzoka Kirby's Wii walkthrough](https://gamefaqs.gamespot.com/wii/609557-rhythm-heaven-fever/faqs/63962),
  section G01-1. Different tosses, the mandrill's timed spoken cue, local
  trajectories and the game's grading terminology.
- R3: [Gear Diary's contemporary Wii review](https://geardiary.com/2012/03/13/nintendo-wii-game-review-rhythm-heaven-fever/),
  firsthand account of the slower toss, faster throw and audio cue.

## Mechanical decomposition

### State and objects

State includes the current practice prompt or authored performance, the
toss source and its apparent lead-in, moving ball, the golfer's one
swing response, the local trajectory outcome, accumulated performance
and the returned stage grade. The target cup inset can show prior ball
flight while another toss is being prepared.

### Actions and controls

Press A at the expected contact time after identifying the current
thrower. Practice shows a cue and asks for repeated successes. The
actual button moves the club, with no separate strength slider,
direction choice or physical Wii Remote motion in this exercise.

### Rules, constraints and timing

The small monkey's toss gives a visible approach. The mandrill's faster
toss uses a distinct lead cue, documented in the walkthroughs. Both
use the same button. The game judges timing against a
scheduled contact, then schedules further tosses while the performance
continues. Play can still receive a grade after missed shots. A
practice credit satisfies a taught repeat count. It does not contribute
to the later chart's graded result. A presentation may show quick
successive paths for different incoming balls, but there is no need to
select or aim at a named ball.

### Information and objectives

The thrower and local motion distinguish the cue types. Cup-inset and
ball trajectories reveal outcomes without a per-note numerical score.
The terminal Simian Feedback screen separates the aggregate judgement
from individual shots. On an ordinary first clear, OK opens the
successor. Superb can include a medal. One scored shot alone cannot
advance the selection grid.

## Reproducible transitions

| Before | Action or read | Result and basis | Claim |
| --- | --- | --- | --- |
| First Hole in One card on a fresh progression | Enter the game and read the practice prompt | W1 shows A for hitting the incoming ball and a separate Skip practice offer. | RHF-001, RHF-003 |
| The monkey has begun guided tosses | Press A at contact and continue the coached repeats | W1 shows more-times counters, introduces the mandrill separately and later displays more-sets counters. The guide remains a practice stage before scoring. | RHF-002, RHF-003 |
| The current thrower gives its cue during the song | Wait through the lead and press A at the response | The slower toss and faster cue lead to the same response. Ball flight or local miss feedback resolves while further tosses remain scheduled. | RHF-002, RHF-004 |
| Full song and scored responses have settled | Read Simian Feedback and accept the result | W1 around 08:45–08:48 shows Superb and a medal. The game selection returns with new availability, and Screwbot Factory begins around 09:11. | RHF-005 |
| A fresh attempt ends below ordinary passage | Read Try Again | The documented result is graded but does not advance the first stage. R1 records OK as the ordinary progression minimum. | RHF-005 |

## Strategic and experiential structure

Keep the same response across cue sources and change its timing to
match their different lead-ins. The visible shot checks how the
individual response felt. The complete session only receives its grade
after the authored performance ends. The player can recover from a
miss by preparing for the next cue rather than repeating that ball.

## Replay and variation

Use an English North American Wii copy and select the first
Hole in One. Follow the practice and note the repeated sets. Compare
the first ordinary toss and the first fast mandrill toss, using A
once at the expected point for each. On a separate attempt, allow
one local miss and watch for continued chart progress. Compare an
ordinary pass with a Try Again result on a fresh slot. No exact hit
window, music period or grading formula is asserted.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-791` | One A response after each throw lead-in. |
| System Behaviour | `SYS-736`, `SYS-822`, `SYS-1755` | Staged practice, aggregate grade and local judgement against the authored cue. |
| Constraint | None | Local timing eligibility is included in judgement. |
| Information | `INF-750` | Thrower-specific leads, visible ball and shot outcome. |
| Objective | `OBJ-258` | Ordinary first-stage passage by terminal grade. |
| Time | `TIM-003` | Responses during the live scheduled performance. |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `864` (`GAME-0001`–`GAME-0864`).
- Exact genome matches: none.
- Tied near matches: `GAME-0595` — Rhythm Doctor (`6 / 9 = 0.666667`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0595` — Rhythm Doctor | `ACT-791`, `OBJ-258`, `SYS-736`, `SYS-822`, `SYS-1755`, `TIM-003` | The same single-button idea, guided practice, live judgement and passing grade shape both exercises. Rhythm Doctor tracks pulses on a patient's row and asks for a seventh-beat response. Hole in One varies the lead by thrower, uses the ball and cup as local feedback, and records the entire golf performance. | Near, `0.666667` |

## Taxonomy impact

Reuse six established rules. Isolate the information boundary in
`INF-750` for different thrower cues paired with concrete local
trajectories. See [Taxonomy Change 604](../../../research/taxonomy-changes/TAXONOMY_CHANGE_604.md).

## Adjacent systems and history

The earlier DS game studied in this catalogue uses a touch flick
for its first Built to Scale packet. Wii Hole in One uses a button
and two toss sources. Its later reprise and remix appearances are
separate charts. Optional Perfect challenges and later support
features do not determine the first ordinary result.

## Delta summary

Two different toss leads feed a single swing input. Local ball feedback
and the eventual passing grade answer different parts of the exercise.

## New facts

- RHF-002: the thrower changes the timing cue while the response remains A.
- RHF-003: practice repeats are visible before the graded song.
- RHF-005: W1 shows Superb and a medal at the first ordinary result,
  followed by access to Screwbot Factory.

## New genes

- `INF-750` for thrower-specific cue and result information.

## New combinations

- None. The verified scan found no proper subset.

## Taxonomy changes

- One addition, six reuses.
- [Taxonomy Change 604](../../../research/taxonomy-changes/TAXONOMY_CHANGE_604.md)
  documents the cue and local-result boundary.

## Negative results

- No run on an independently identified disc.
- No hidden thresholds or grade formula.
- No claim that one miss ends the song or that an optional medal is
  required for the ordinary next game.
- No assumed timing parity across the later reprise, remixes or ports.

## Follow-up

On a verified Wii disc, measure the interval from each identified cue
to the accepted A event and distinguish omission, deflection and cup
shot across several runs. Compare OK and Superb on the same hardware
without extrapolating to other Wii or DS charts.
