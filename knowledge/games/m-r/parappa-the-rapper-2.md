---
game_id: GAME-0878
slug: parappa-the-rapper-2
game_title: "PaRappa the Rapper 2"
analysis_status: reviewed
reviewed: 2026-12-05
combination_ids: []
gene_ids:
  action:
    - ACT-533
  system:
    - SYS-1058
    - SYS-1059
  constraint: []
  information:
    - INF-396
    - INF-760
  objective:
    - OBJ-233
  time:
    - TIM-003
---

# Game: PaRappa the Rapper 2 — Toasty Buns, first Good clear

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The player can finish the current answer in the lower row while
the instructor's next cue is already visible above it.

## Analysis scope

- Version / ruleset: English North American commercial PlayStation 2
  disc, product SCUS-97167, January 2002, target `PLAT-PLAYSTATION-2`.
  NanaOn-Sha and Sony Computer Entertainment Japan are credited
  on the original booklet. Sony Computer Entertainment America
  published the North American edition.
- Packet: Single Play Stage 1, *Beard Burgers, a PaRappa Town
  Tradition!*, song *Toasty Buns*. Start at the first
  demonstrated chef phrase after the musical introduction.
  Follow the recorded ordinary chart through a Good ending
  and until Stage 2 is selectable. The stage trace starts
  after any separate practice. No alternate menu setting is
  assigned to the capture.
- Primary decision loop: read the instructor's cue and spacing
  on the upper row, then use the player's lower marker and the
  response row to choose press order and timing. Read score
  feedback and the current rating. An upcoming cue can already
  be visible above the still-running answer. Continue through
  the fixed progression of the song.
- Success: finish this song at Good. The game offers save
  options and subsequently presents an available Stage 2.
- Included: instructor demonstration and player reply, correct
  buttons and beat alignment, the visible next-call preview,
  ordinal rating and score feedback, early failure as documented,
  and the ordinary Good successor.
- Excluded: stage introduction, the separate practice loop,
  optional Cool freestyle, score and input timing formulas,
  evaluation-meter unlocks, Easy Mode alternatives, repeated
  chart variations, save persistence after reload, other
  regional releases and compatibility versions. The transition
  into the second stage is an endpoint, and play after entry
  is outside the packet.
- Direct-play status: no personal PlayStation 2 session.
  Reviewed the North American manual, release announcement
  and walkthroughs. Inspected an attributed US PCSX2 capture
  in the background without audio. The exact disc pressing,
  emulator settings, audible timing and controller inputs
  remain unverified. No song lyrics are transcribed.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| PTR-001 | Sony announced the commercial North American PlayStation 2 release in January 2002. The retail product is SCUS-97167 and the selected campaign song is Stage 1. | Confirmed | Corroborated | High | P1 front matter and credits, P2 launch statement, P3 retail catalogue and W1. |
| PTR-002 | The instructor demonstrates an authored pattern first. The player's marker then traverses a distinct response row, where the matching button and timing define the reply. | Observation | Corroborated | High | P1 printed pp. 8–9, G1/G2; W1 about 06:26–06:31. |
| PTR-003 | During the closing part of the early triangle response, a different upcoming circle appears in the upper instructor row. The lower row still contains the triangle reply and its active marker. | Observation | Corroborated | High | W1 about 06:30; G1 gameplay section describes the next-call display while the player answers. |
| PTR-004 | Moving from that answer to the next demonstration makes the previously previewed symbol current on the upper row. The lower answer then follows on its own phrase timing. | Observation | Corroborated | High | P1 call and response rule; W1 about 06:30–06:36, where the lower circles remain as the next upcoming symbol appears above. |
| PTR-005 | The stage score changes after completed phrases while the separate current rating can remain Good. The manual distinguishes early failure below Awful from ordinary in-song ratings. | Observation | Corroborated | High | P1 printed pp. 10–13; W1 about 06:27–06:39 shows an early increase while Good remains, and later examples preserve the distinction. The early cutoff is documented rather than reproduced. |
| PTR-006 | At the end of the song a Good rating admits the regular clear, followed by save options and a selectable Stage 2. | Observation | Corroborated | High | P1 printed pp. 4–5 and 12–13; W1 about 08:50–09:00 then 09:42–10:00. |

## Basic data

- P1: [North American PlayStation 2 instruction booklet](https://device.report/m/ca3b6fa1238bb65629e1af3142fcbd05e38415af3d09c73c66d759d81f80e83c.pdf#page=6).
  Printed pp. 4–5 describe Single Play. Pages 8–9 distinguish
  the taught phrase from the response row. Pages 10–13 explain
  the current rating, score, failure and post-clear save options.
- P2: [Sony Computer Entertainment America's release statement](https://sony.mediaroom.com/2002-01-22-The-Creators-of-the-Music-Videogame-Genre-Return-With-Parappa-the-Rapper-2-Exclusively-on-PlayStation-2).
  Dated January 22, 2002. It identifies the platform and
  summarizes the rhythm and timing design. The announcement
  dates release context rather than every retailer's shelf day.
- P3: [North American PS2 disc and packaging identifier](https://psxdatacenter.com/psx2/games2/SCUS-97167.html).
  Confirms the NTSC-U serial and distinguishes the original
  disc from the separately distributed download.
- W1: [Annie Mood -AtMo-, US PS2 Good-mode playthrough](https://www.youtube.com/watch?v=zrd1ohl9hIg&t=386s).
  The uploader identifies PCSX2 and the US release. Around
  06:26–06:39 the opening exchanges show demonstration, reply,
  upper-row preview and rising score. Around 08:50–09:00 the
  Good result leads to stage exit and save options. At about
  09:42 the map has a Stage 2 selection and the next stage
  title is visible shortly afterward.
- G1: [hyphz's firsthand PS2 walkthrough](https://gamefaqs.gamespot.com/ps2/466378-parappa-the-rapper-2/faqs/13890).
  Its gameplay notes explicitly distinguish the instructor's
  next line from the currently played lower row. It also
  contrasts the previous game's single-row display.
- G2: [angeldeb82's PS2 walkthrough](https://gamefaqs.gamespot.com/ps2/466378-parappa-the-rapper-2/faqs/58664).
  Identifies the stage, song, PS2 rhythm interface and regional
  lyric variants. It does not establish absolute timing
  tolerance or the recorded hardware.
- Family: `FAM-010`. The song's ongoing rhythm sets a response
  deadline and makes a mistimed pattern consequential.

## Mechanical decomposition

### Action Genes

- `ACT-533` — Echo the demonstrated ordered buttons in the
  later response window at the shown rhythm. The opening
  triangle example supplies one reproducible instance.
  PTR-002–PTR-004.

### System Behaviour Genes

- `SYS-1058` — The authored song schedules the call and then
  the matching response interval. The next call begins after
  the current answer. PTR-002–PTR-004.
- `SYS-1059` — The completed response is evaluated. Current
  Good may remain while numerical points change. Continued
  weak performance can lower the rating to the documented
  early-retry boundary. PTR-005–PTR-006.
- Resolution order: instructor call, response, score and
  rating evaluation, further calls or retry, then the
  qualifying endpoint and successor selection.

### Constraint Genes

- None added separately. Button/beat eligibility and the
  scheduled answer interval belong to `ACT-533`, `SYS-1058`
  and `TIM-003`. The exact tolerance is unresolved.

### Information Genes

- `INF-396` — The active timing marker and ordered symbols
  distinguish the playable response. The live rating tells
  the player how the attempt is faring. PTR-002 and PTR-005.
- `INF-760` — The upper cue row can already show a different
  future call while the lower response is still current.
  Distinguish preparation from response commitment.
  PTR-003–PTR-004.

### Objective Genes

- `OBJ-233` — End the instructor-led song with Good and
  receive the ordinary clear. After the save interface
  the successor stage can be selected. PTR-006.

### Time Genes

- `TIM-003` — Each beat window passes on the song schedule.
  The player can enter a response as it passes. The music
  does not wait for the player to finish pressing.
  PTR-002–PTR-005.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| The first instructor row shows a triangle pattern | Read the instructor's demonstration and wait for the lower marker | The answer begins as a distinct scheduled interval. The marked evidence is the button symbol and its beat, not a syllable count. | PTR-002 |
| The lower answer row is active with triangles | Make the timed reply in the lower row | The upper row can already show a different circle while the current answer is still in progress. | PTR-002–PTR-003 |
| Upcoming circle above, triangle answer finishing below | Wait for the upper call to become current, then use the corresponding new lower reply | The two rows distinguish the earlier answer from the later call. Points advance across early answers while Good remains visible. | PTR-004–PTR-005 |
| Last phrase resolves with Good visible | Let the song finish and continue through the clear and save interface | Stage 2 appears as a selectable destination on the menu. There is no requirement to earn Cool for this route. | PTR-006 |

## Strategic and experiential structure

Copying the symbol is only part of a good reply. Its beat and
the player's turn matter too. The second row creates a useful
preview and an attentional trap: a newly visible upper symbol
does not supersede the lower reply yet. Numerical points
provide local feedback while Good still gives a clearable state.

## Replay and variation

The Good recording uses one ordinary arrangement from the
opening progression. The manual documents an Easy option
that simplifies phrases and separate practice before stages.
It also describes a freer performance path associated with
Cool. No exact ordered chart, judgement cutoff or proof
of early-input credit is claimed across these variations.

## Adjacent systems and history

The first game's reviewed dojo packet uses one alternating
cue row. Here the two row states are rendered together.
The original sequel manual describes additional evaluation
gauges earned with progression. Their exact unlock order
and their relationship to improvisation fall outside this
first Good result.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-533` | Ordered controller symbols and response beats |
| System Behaviour | `SYS-1058`, `SYS-1059` | Authored call/answer schedule, response evaluation, live rating and early failure |
| Constraint | None separately | Matching button and response time within admitted action and schedule |
| Information | `INF-396`, `INF-760` | Current cue and rating, independently visible future instructor cue |
| Objective | `OBJ-233` | Good at the authored endpoint and ordinary course clear |
| Time | `TIM-003` | Real-time progression of beat windows |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `877` (`GAME-0001`–`GAME-0877`).
- Exact genome matches: none.
- Tied near matches: `GAME-0396` — PaRappa the Rapper Remastered (`6 / 7 = 0.857143`).
- Supported combination subsets: none.
- Scan date: 2026-12-05.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0396` — PaRappa the Rapper Remastered | `ACT-533`, `INF-396`, `OBJ-233`, `SYS-1058`, `SYS-1059`, `TIM-003` | Both teach a phrase, evaluate a later answer in real time and admit a Good clear. In the sequel a separate instructor row can expose the next call before the current answer completes. The first-game remaster packet established the current cue and turn, with no validated overlap of the next cue and current answer. | Near, `0.857143` |

## Taxonomy impact

[Taxonomy Change 617](../../../research/taxonomy-changes/TAXONOMY_CHANGE_617.md)
adds a bounded future cue in a separate row. The other six
definitions are reused without edits to previous records.

## Delta summary

The player can preview the upcoming instruction while completing
the present response. The rank and clear predicate remain
separate from the preview.

## New facts

- PTR-003–PTR-004 establish visible instructor/answer overlap.
- PTR-005 establishes a score increase while Good stays constant.
- PTR-006 follows Good to the next selectable stage.

## New genes

- `INF-760`.

## New combinations

- None. No verified proper subset matches the packet.

## Taxonomy changes

- One addition and six reuses. See
  [Taxonomy Change 617](../../../research/taxonomy-changes/TAXONOMY_CHANGE_617.md).

## Negative results

- No measured controller tolerance or fixed score cutoff.
- The next cue shown above is not the current lower reply.
- No claim that Cool is required for this clear or that all
  higher and lower outcomes settle the same way.

## Follow-up

An input-logged retail PS2 run could separate chart feedback from
the player's additional presses without reconstructing lyrics.
