---
game_id: GAME-0952
slug: trombone-champ-unflattened
game_title: "Trombone Champ: Unflattened!"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-1108
    - ACT-1109
  system:
    - SYS-2389
    - SYS-2390
    - SYS-2391
    - SYS-2392
  constraint: []
  information:
    - INF-811
  objective:
    - OBJ-002
  time:
    - TIM-003
---

# Game: Trombone Champ: Unflattened! — Play the first pitch change in Warm-Up

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Set the virtual slide by moving a tracked hand. Start and hold
the sound with a separate trigger. The chart continues past
the player's pitch marker and grades the response.

## Analysis scope

- Version / ruleset: full standalone Meta Quest 3 edition
  released November 26, 2024, Meta store product 25085547287757633.
  Use the launch-era manual pitch and trigger rules, in solo
  Double Mode with the base Warm-Up chart and native tracked
  controllers. The structured target is `PLAT-META-QUEST`.
- Entry: the opening scored Warm-Up cues are approaching
  after instrument setup. The pitch display, current position
  and upcoming cue are visible. Play the first cue and
  continue through the first subsequent cue at a changed pitch.
- Primary decision loop: read a cue's vertical pitch and
  length before it reaches the judgement line. Move the slide
  hand forward or back to align the player's pitch marker.
  Start the sound with the trigger at the cue, hold through
  the indicated span and release at its end. Move the slide
  to the changed pitch for the next cue. Check local judgement
  and score, and avoid unnecessarily prolonged sound that can
  exhaust breath.
- Exit: the first subsequent cue at a changed pitch has
  received its judgement and the live score reflects the
  played segment. The chart continues. This is an analysis
  boundary inside the song, not a separate authored result.
- Included: two-handed instrument setup, physical slide
  axis, trigger onset and hold, moving note and pitch feedback,
  accuracy credit, the local streak's contribution to scoring,
  and the limit on overlong sounding.
- Excluded: alternate track layouts, named chart variants,
  end-of-song rank, challenges, unlocking and collecting,
  later songs, mixed reality, custom charts, Aim (Pitch)
  Assist and the later Dynamic Trigger volume option.
- Direct-play status: no independent Quest session or sound
  measurement. Meta and the studio establish the full release.
  Quest 3 play accounts and published stills corroborate the
  loop. The Quest walkthrough identifies Warm-Up. Exact
  note names, chart timestamps, pitch windows, score constants,
  breath recovery timing and the installed executable build
  number were not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| TCU-001 | The official Flat2VR and Holy Wow adaptation reached full Quest release on November 26, 2024, with standalone Quest 3 support. | Confirmed | Direct | High | P1, P2, P3 |
| TCU-002 | Hold the instrument near the face and move the tracked slide forward or back with the other hand. Extending it lowers the pitch and retracting it raises pitch. Trigger input separately starts the sound and can sustain it. | Confirmed | Corroborated | High | P3, S1, S2, S3 |
| TCU-003 | Warm-Up is the introductory performance chart after the basic Quest controls. Double Mode presents two note streams that approach on the sides. Vertical position shows expected pitch and a longer cue gives a longer sound to hold. | Confirmed | Corroborated | High | S1, S2, S3 |
| TCU-004 | The game compares the player's timed sound and changing pitch with the incoming target. An aligned response earns accuracy credit. The display shows live pitch alignment, local judgement, score and combo information. | Confirmed | Corroborated | High | S1, S2, S3, S4 |
| TCU-005 | Sound cannot be held indefinitely because breath runs out. Maintaining successful notes builds a multiplier and contributes to a distinct CHAMP meter that can increase scoring. Exact cutoffs and miss arithmetic are unmeasured. | Confirmed | Corroborated | High | S1, S4, S5 |
| TCU-006 | Pitch assistance and analogue trigger-volume control were added after the initial release and are outside the selected manual ruleset. | Confirmed | Direct | High | P4 |

## Basic data

- Release / origin: the official Flat2VR Studios
  adaptation of a Holy Wow Studios game, 2024.
- Platform: full Meta Quest store release on Quest 3
  with the two tracked controllers.
- Mechanical family: `FAM-010`, real-time system pressure.
  Pitch and sound control must be coordinated while
  the chart keeps advancing on the song clock.
- Primary sources:
  - **P1** [Meta Quest product entry](https://www.meta.com/experiences/trombone-champ-unflattened/25085547287757633/),
    published product, supported headset and release date.
  - **P2** [Holy Wow's official title site](https://www.trombonechamp.com/),
    distinct official virtual-reality adaptation by Flat2VR.
  - **P3** [Flat2VR's launch AMA](https://www.reddit.com/r/OculusQuest/comments/1h1affy/),
    hardware motion, separate trigger inputs and official launch.
  - **P4** [Flat2VR's January 2025 update announcement](https://www.gamespress.com/en-US/Trombone-Champ-Unflattened-Announces-New-Environment-Custom-Songs-Upda)
    and [the studio's dated changelog](https://club.steam250.com/app/3151670),
    post-launch pitch assistance, dynamic trigger and chart-label changes.
- Secondary sources:
  - **S1** [UploadVR Quest 3 launch review](https://www.uploadvr.com/trombone-champ-unflattened-full-release/),
    shipped controls, layouts, breath, multiplier, CHAMP meter,
    and published Quest 3 screenshots of the scoring display.
  - **S2** [The Elite Institute Quest 3 review](https://theeliteinstitute.net/2024/11/27/trombone-champ-unflattened-meta-quest-3/),
    pitch direction, trigger timing, holding a note and
    bending it while sounding.
  - **S3** [VRPUPU Quest walkthrough](https://vrpupu.com/2025/05/03/trombone-champ/),
    Warm-Up, two-handed tutorial controls and an illustrated
    note judgement from a separate track. The still verifies
    the feedback presentation, with no chart transcription.
  - **S4** [The Dialog's Quest 3 play account](https://dialognews.ca/2024/11/26/virtualrealities-trombone-champ-unflattened/),
    line up the slide and initiate the sound at the cue.
  - **S5** [PSVR2 release-day player account](https://www.reddit.com/r/PSVR/comments/1h17mmb/),
    corroborates the breath limit and the same Warm-Up
    track across releases. No console-specific values are
    transferred to Quest.
- Claim IDs: TCU-001–TCU-006.

## Mechanical decomposition

### Action Genes

- `ACT-1108`: grip and translate the slide with the
  tracked hand while the other hand braces the instrument.
- `ACT-1109`: press, hold and release the separate trigger
  to establish the start, duration and end of one sound.
- Claim IDs: TCU-002, TCU-003.

### System Behaviour Genes

- `SYS-2389`: map the held slide's forward distance to
  current sounding pitch and position on the vertical
  display. Extending the slide maps lower, retracting higher.
- `SYS-2390`: evaluate sounded overlap and pitch
  alignment against the passing authored note, with
  note-level feedback. A timely but poorly aligned sound
  remains audible and can earn a weaker judgement.
- `SYS-2391`: prolonged continuous sounding can run
  out of breath, limiting how long the trigger can
  sustain a sound. No exact recharge rule is asserted.
- `SYS-2392`: consecutive accurate chart responses
  build a point multiplier and contribute to a separate
  CHAMP meter, with each tracked separately.
- Claim IDs: TCU-002, TCU-004, TCU-005.

### Constraint Genes

- Slide range, alignment tolerance and the authored held
  duration are parameters of the mapping and judgement.
  Breath has an explicit state transition on exhaustion.

### Information Genes

- `INF-811`: show upcoming pitch and duration against
  a separate current pitch marker and judgement line.
  Show local result, score and combo feedback alongside.
- Claim IDs: TCU-003–TCU-005.

### Objective Genes

- `OBJ-002`: increase the live score by accurately
  playing the cues in the bounded phrase.
- Claim IDs: TCU-004, TCU-005.

### Time Genes

- `TIM-003`: approach of cues and note duration are
  fixed by the live song clock. Waiting does not retain
  an expired cue.
- Claim IDs: TCU-003, TCU-004.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The earliest Warm-Up pitch cue approaches its judgement line | Brace the horn, grip the slide and move the slide hand forward or back without using the sound trigger | The live pitch marker moves on the vertical scale. The instrument remains silent | TCU-002, TCU-003 |
| A flat target segment of the opening chart reaches the line | Align the marker, press the trigger and hold sound across the target's duration | The sound uses the selected pitch. Successful time and pitch overlap earns local feedback and score | TCU-002, TCU-004 |
| The played segment is ending and another target has a changed height | Release at the end, reposition the slide and sound the new cue when due | The next assigned pitch is played. The cue receives its own judgement on the running score | TCU-003, TCU-004 |
| The sound starts on time while the slide is noticeably off the shown target | Keep the mismatched pitch through the span | An audible note can receive worse feedback than an aligned note. Correct timing alone does not establish pitch accuracy | TCU-002, TCU-004 |
| A sound is held beyond its available breath | Continue holding instead of releasing between cues | Breath can limit the sound before the input is released. The chart continues | TCU-005 |
| Several consecutive cues are played accurately | Continue the phrase | The scoring streak supports an increased multiplier and CHAMP meter contribution. This short scope does not require filling the meter | TCU-005 |

## Strategic and experiential structure

The hand's depth and the marker's vertical coordinate
describe the same pitch choice. The other decision is
when to sound it and for how long. A silent correction can
set up the next onset, and a sounded correction changes
the note during a hold. The player can compare the
judgement and score of the performed segments while
the next cue approaches.

## Replay and variation

Select Warm-Up in the shipped Quest 3 release straight
after learning the controls or from the available base
tracks. Use Double Mode. On a later executable keep
pitch assistance and dynamic trigger volume off to
preserve the selected input rules. In one run align and
hold the opening notes. In another shift the slide on
purpose while using the same trigger timing. Compare
the pitch indicator and feedback through the first pitch
change. This protocol does not require a successful
whole-song rating. No per-frame numeric tolerance
or distinct score total is asserted.

## Adjacent systems and history

Classic Mode places notes on one lane. Campaign goals,
rank and rewards depend on a larger performance.
Later updates add pitch assistance for the produced
audio and optional pressure-based trigger volume.
Neither is needed to operate the manual slide.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-1108, ACT-1109 | Steer a tracked slide and separately start, hold and end the sound |
| System Behaviour | SYS-2389, SYS-2390, SYS-2391, SYS-2392 | Map distance to pitch, judge sounded alignment, bound breath and track streak rewards |
| Constraint | None | Duration and tolerance belong to chart matching and breath |
| Information | INF-811 | Expose upcoming durations, pitches, current marker and live results |
| Objective | OBJ-002 | Improve the running performance score |
| Time | TIM-003 | Match cues as they advance on the song clock |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `951` (`GAME-0001`–`GAME-0951`).
- Exact genome matches: none.
- Tied near matches: `GAME-0414` — Kinect Adventures! (`2 / 13 = 0.153846`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Kinect Adventures! (GAME-0414)](../g-l/kinect-adventures.md) | OBJ-002, TIM-003 | Both accumulate score while tracked inputs respond in real time. Kinect Adventures asks for simultaneous body contacts on connected leaks until the glass seals. Unflattened maps one hand axis to pitch and scores it during a separate trigger-controlled sound span. | Near, `0.153846`. |

## Taxonomy impact

- Add `ACT-1108`, `ACT-1109`, `SYS-2389`–`SYS-2392`
  and `INF-811`. Reuse live timing and score. See
  [Taxonomy Change 688](../../../research/taxonomy-changes/TAXONOMY_CHANGE_688.md).

## Negative results

- `ACT-879` orients a sector with an analog stick.
  Tracked slide translation controls pitch rather than
  angular contact on a trace.
- `SYS-1010` matches fret and strum events. Here pitch
  is adjustable continuously while the note is sounded.
- `SYS-1012` grants a separately triggered Star Power
  effect. No corresponding activation input is claimed.
- No combination is a proper subset of the signature.

## Delta summary

Separate the chosen pitch from the span for which it
sounds, then use the moving chart and live feedback to
correct the next pitch on the running clock.

## New facts

- [Confirmed | Corroborated | High] Slide depth
  maps to high or low pitch, and a separate trigger
  controls sound onset and continuation (TCU-002).
- [Confirmed | Corroborated | High] Judgement depends
  on both when the sound is produced and how the pitch
  follows the visible target (TCU-004).

## New genes

- [Observation | Corroborated | High] Isolated tracked
  slide, trigger-controlled sound, depth-to-pitch mapping,
  continuous note judgement, breath limitation, streak
  rewards and the live chart display.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_688`
  records seven new boundaries and two reuses.

## New questions

- What timing and pitch tolerances apply to the
  first sustained Warm-Up target on the original build?
- How much silence is needed to recover breath after
  an overlong hold?
