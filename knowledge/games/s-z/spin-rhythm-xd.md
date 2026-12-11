---
game_id: GAME-0912
slug: spin-rhythm-xd
game_title: Spin Rhythm XD
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-879
    - ACT-1070
    - ACT-1071
    - ACT-1072
  system:
    - SYS-1013
    - SYS-1613
    - SYS-1905
    - SYS-2334
  constraint:
    - CON-971
  information:
    - INF-787
  objective:
    - OBJ-445
  time:
    - TIM-003
---

# Game: Spin Rhythm XD — New Game on Normal

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Match the wheel, tap, spin, hold or scratch as the chart demands,
then settle one full song into a local result.

## Analysis scope

- Version / ruleset: the commercial PlayStation 5 edition released
  July 9, 2024. Use ordinary flat-screen play and the stock Normal
  chart for Nitro Fun's New Game. The captured run is from 2025.
  Its installed patch and exact controller settings were not exposed.
- Structured analysis target: `PLAT-PLAYSTATION-5`, New Game on
  Normal, difficulty badge 4, displayed length 2:00 at 128 BPM.
- Primary decision loop: judge the next note by its type and
  arrival position. Turn the alternating colour sectors to fit.
  Add a timed tap or sustained input when required, or change to
  directional or continued motion for a spin or scratch.
- Entry and exit: select Play on the stock Normal song card and
  enter the countdown with zero score. End when the authored chart
  completes, its letter rank settles, and the card shows the new best.
- Included: timed scrolling, match and tap notes, hold ribbons,
  directional spin regions, ongoing scratch movement, live note
  judgements, combo and multiplier feedback, survival margin,
  and settlement into points, a score percentage and a rank.
- Excluded: the tutorial, practice and no-fail modes, Hard and
  higher charts including independent beat inputs and timed release
  heads, VR, touch and MIDI bindings, level and key economy,
  online ranking, custom charts and downloadable songs. Exact input
  windows, damage and score coefficients remain outside the evidence.
- Potential scoped module: compare the same chart at two accuracy
  levels while holding the combo state, and isolate the point award.
- Direct-play status: no independent PS5 controller session.
  Inspected muted frames of one complete PS5 run and compared the
  inputs to the developer's material and a launch-period PS5 review.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SRX-001 | The PS5 version released July 9, 2024. W1 selects stock New Game by Nitro Fun on Normal, shows difficulty 4, 2:00 and 128 BPM, then resets the live score for the attempt. | Confirmed | Corroborated | High | P1, P2; W1 01:54–02:04; S3 |
| SRX-002 | Matching the colour at the note's position is enough for a small match. A large tap additionally needs the timed tap input. A hold starts on an aligned tap and continues along the ribbon with the button held and the sector steered. | Observation | Corroborated | High | P1, P3; W1 02:03–02:22 and 03:51–03:56; S1, S2 |
| SRX-003 | Directional chevrons cue an impulse toward the indicated side. A scratch zone instead rewards continued movement during its span. The same moving wheel handles both and then returns to colour alignment. | Observation | Corroborated | High | P1, P3; W1 02:19–02:23 and 02:53–03:00; S1, S2 |
| SRX-004 | The next chart events continue after errors. Around 02:57–02:59, W1 shows the combo at zero with multipliers still above 1×, falling through 3× and 2× before reaching 1×. The display later recovers as accepted play resumes. | Observation | Corroborated | High | W1 02:53–03:06; P3 |
| SRX-005 | Standard play has a performance reserve independent of score. Misses can cost the reserve while later chart events still advance. The recorded run continues to completion after a combo break. | Observation | Corroborated | Medium | W1 02:53–03:06 and 03:57–04:03; P3; S4 |
| SRX-006 | W1 improves the visible 6,635-point D+ record, displayed at 60.34%, to a new B record of 9,279 points and 84.38%. The completion banner precedes the ranked result. The card retains the result with replay and practice controls. | Observation | Direct | High | W1 01:54–01:59 and 03:57–04:12; P3 for rank structure |

## Basic data

- Release / origin: Super Spin Digital, full PS5 release July 9, 2024.
- Platform: PlayStation 5, flat-screen, official New Game chart on Normal.
- Mechanical family: `FAM-010`, for independent live decisions against
  arrivals the player does not control.
- Primary sources:
  - **P1** [Developer launch announcement on PlayStation Blog](https://blog.playstation.com/?p=391559),
    platform, release date and note-input range.
  - **P2** [PlayStation product page](https://www.playstation.com/en-us/games/spin-rhythm-xd/),
    PS5 game, handmade charts and configurable control options.
  - **P3** [Super Spin Digital update history](https://steamcommunity.com/app/1058830/allnews/),
    supporting definitions for score, hold, scratch and failure options.
    PC patch numbers and exact numerical settings are not applied to PS5.
  - **W1** [Canal do Ed PS5 footage](https://www.youtube.com/watch?v=f5TKM8ceIL4&t=114s),
    full chart attempt, stock chart selection and retained result.
- Secondary sources:
  - **S1** [Finger Guns PS5 review](https://fingerguns.net/reviews/2024/07/19/spin-rhythm-xd-review-ps5-psvr2-rhythm-is-a-spinner/),
    analog rotation, tap button, spin and held notes in flat-screen play.
  - **S2** [SpinShare chart guide](https://useredge.github.io/spinshare-wiki/charting/charting-guide/basic-charting/),
    match, tap, hold, spin and scratch distinctions.
  - **S3** [Track list cross-check](https://w.atwiki.jp/spinrhythmxd/pages/27.html),
    artist and Normal chart badge.
  - **S4** [Published play and achievement guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3166589714),
    survival to the end with little health and match notes without taps.
- Claim IDs: SRX-001–SRX-006.

## Mechanical decomposition

### Action Genes

- `ACT-879`: align and press at the start of a timed hold, then
  keep pressing and steering through the ribbon.
- `ACT-1070`: turn the alternating sectors so the matching colour
  covers the position of a small arrival, without a tap.
- `ACT-1071`: flick through a marked left or right spin.
- `ACT-1072`: keep moving the wheel back and forth in scratch spans.
- Claim IDs: SRX-002–SRX-003.

### System Behaviour Genes

- `SYS-1013`: preserve a live performance reserve while the song advances.
- `SYS-1613`: settle song score into a rank and retain the improved result.
- `SYS-1905`: grade a tap or hold onset by alignment and input timing.
- `SYS-2334`: a combo can break at once while the raised note multiplier
  decreases through intermediate levels.
- Claim IDs: SRX-002 and SRX-004–SRX-006.

### Constraint Genes

- `CON-971`: eligibility depends on the arriving symbol.
  Alignment required by a match does not complete a tap, and one
  direction flick does not satisfy an entire scratch span.
- Claim IDs: SRX-002–SRX-003.

### Information Genes

- `INF-787`: read the shapes and spans on the approaching track against
  the coloured wheel. Note judgements, combo, multiplier and live score
  show the immediate result while future cues approach.
- Claim IDs: SRX-002–SRX-004.

### Objective Genes

- `OBJ-445`: clear the stock chart with sufficient reserve and settle
  the score, normalised percentage and letter rank shown for that attempt.
- Claim IDs: SRX-005–SRX-006.

### Time Genes

- `TIM-003`: the selected chart advances through accepted and missed
  events without waiting for the wheel to reach the next position.
- Claim IDs: SRX-002–SRX-005.

## Reproducible transitions

| Before | Input or event | Observed result | Claims |
| --- | --- | --- | --- |
| New Game on Normal shows 6,635 and D+ | Start the chart | Countdown, zero live points and the first blue match | SRX-001, SRX-006 |
| A small note approaches a position on the judgement arc | Bring the matching sector under that position | The note can be credited without the separate tap used for the square note | SRX-002 |
| A longer ribbon approaches | Match and press at its head, then keep the input held while steering | The hold has a span to track rather than only a single arrival | SRX-002 |
| A directional region or scratch span reaches the rim | Flick in the indicated direction or sustain back-and-forth motion for the span | The wheel shows the active motion state before the ordinary two colours return | SRX-003 |
| The run has a raised multiplier | Miss during the sequence | The combo resets. The sampled run still shows 3× and 2× on the way down and keeps scrolling | SRX-004–SRX-005 |
| The last event has resolved and the reserve is sufficient | Let the chart finish | W1 settles 9,279 points at 84.38% and B. The chart card shows the new record | SRX-006 |

## Strategic and experiential structure

Wheel orientation is a continuous decision before the next marked
time. Colour alignment alone solves a match. Waiting at the correct
colour does not solve the next tap, and finishing a spin must leave
time to regain alignment. A run with broken combo can finish and
keep a better rank. The result's percentage is presented alongside
points, so it should not be treated as a measured fraction of hit notes.

## Replay and variation

- Use New Game on Normal in the regular arcade flow. Higher
  difficulty options are separate charts.
- Watch the first small blue arrivals and following larger taps.
  Later, compare a chevron strip with a scratch span and the hold
  head and tail. Re-establish the active sector before the next match.
- Record score, combo and multiplier separately at the first
  visible break. At the end compare the B rank and the record on
  the song card with the captured attempt rather than assuming they
  must recur for another player.

## Adjacent systems and history

Super Spin Digital previously released the game on PC. The
PlayStation release added PS VR2 support as a separate control mode.
The scoped footage shows conventional screen presentation and
controller UI. Review accounts support flat-screen stick and tap
controls without establishing the player's private input settings.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-879, ACT-1070, ACT-1071, ACT-1072 | Align, hold and steer, flick, and keep scratching |
| System Behaviour | SYS-1013, SYS-1613, SYS-1905, SYS-2334 | Live reserve, graded record, timed angular input and separate multiplier decay |
| Constraint | CON-971 | The arrived note type determines the accepted input |
| Information | INF-787 | Upcoming shapes, wheel alignment and live performance feedback |
| Objective | OBJ-445 | Finish the fixed chart and receive the scored record |
| Time | TIM-003 | Continue through arrival windows in real time |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `911` (`GAME-0001`–`GAME-0911`).
- Exact genome matches: none.
- Tied near matches: `GAME-0663` — Gitaroo Man (`3 / 20 = 0.150000`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Gitaroo Man (GAME-0663)](../g-l/gitaroo-man.md) | ACT-879, SYS-1905, TIM-003 | Both make the player steer a sector and time a separate press while the chart continues. The Gitaroo Man duel alternates angular phrases with symbolic Guard and exchanges damage with a rival. New Game uses small colour matches, spins and scratch spans on one wheel, and settles an individual song record. | Near, `0.150000`. |

## Taxonomy impact

Reuse five active genes and admit seven. No earlier signature changes.

## Negative results

- `ACT-508` and `SYS-1010` require fixed fret-and-strum inputs.
  Matching an arriving colour uses a shared moving wheel.
- `ACT-768` applies repeated stylus circuits to one accumulator.
  A prescribed wheel flick and a continuous scratch are distinct
  from one touch-spinner quota.
- `SYS-1011` removes the ordinary streak multiplier on a mistake.
  The observed zero-combo states can retain an intermediate
  multiplier, so the two variables are separated.
- `CON-877` requires a separate symbolic defensive phase.
  This run switches between cues within a common timeline.
- No exact attempt recovery setting, hit window, point coefficient
  or health threshold is inferred from the footage.

## Delta summary

A continuous wheel position and several distinct timed operations
are judged on one chart. The position that satisfies a match can
be necessary at a tap without being sufficient.

## New facts

- [Observation | Corroborated | High] Combo reaches zero before the
  displayed multiplier returns to 1× (SRX-004).
- [Observation | Direct | High] The completed Normal chart replaces
  the displayed D+ record with B at 9,279 points and 84.38% (SRX-006).

## New genes

- [Observation | Corroborated | High]
  ACT-1070, ACT-1071, ACT-1072, SYS-2334, CON-971, INF-787 and OBJ-445.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 650](../../../research/taxonomy-changes/TAXONOMY_CHANGE_650.md).

## New questions

- How do a matched low-grade tap and a single miss differ in their
  point, multiplier and reserve effects on this exact PS5 build?
- How much of a missed hold can be recovered if the player realigns
  and presses again before its tail on this chart?

## Next recommended game

- [Hypothesis | Limited | Medium] Pikmin 2 on Nintendo GameCube.
- Optimisation criterion: trace one cave treasure through work,
  transport and accepted credit.
- Expected information gain: distinguish live task assignment,
  extraction and banked treasure without expanding into every cave.
- Backlog impact: continue Selection 085 in its approved order.

## Why this game

- [Hypothesis | Limited | Medium] Match and tap use the same rim but
  demand different commitments, making the difference between state
  and a timed input visible within one song.
