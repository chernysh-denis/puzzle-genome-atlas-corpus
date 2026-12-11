---
game_id: GAME-0992
slug: tangle-tower
game_title: Tangle Tower
analysis_status: reviewed
reviewed: 2026-12-11
combination_ids: []
gene_ids:
  action:
    - ACT-030
    - ACT-060
    - ACT-1137
  system:
    - SYS-086
    - SYS-2445
  constraint:
    - CON-992
  information:
    - INF-833
  objective:
    - OBJ-017
  time:
    - TIM-002
---

# Game: Tangle Tower — Turn a portrait into an editable deduction

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Inspect the unfinished portrait in Flora's Tower. Use it with the blood
card and choose a relation and reason. The accepted opening deduction
still leaves the crime unresolved and lets the room investigation continue.

## Analysis scope

- Version / ruleset: the full English Android release announced by SFB
  Games on September 25, 2023, `PLAT-ANDROID`, package
  `com.sfbgames.TangleTower`. The publisher's mobile trailer shows the
  scoped deduction for the joint iOS and Google Play release. A retained
  listing reports version 1.0. That binary was not run for this analysis.
- Entry: the player is at the first crime-scene visit in Flora's Tower.
  The initial case file already distinguishes blood from red paint.
  Focus the canvas to register the Painted Portrait evidence and open
  the first deduction through the ensuing discussion.
- Primary decision loop: select the portrait and blood as the two
  illustrated terms, set the relation about the depicted knife and the
  reason about Freya, then submit. A rejected explanation remains
  editable. Accept the supported proposition and continue into the
  next investigation segment.
- Exit: after the An Unfinished Painting continuation, the room is
  accessible again. In the recorded touch sequence, open the jewelled
  egg inspection and stop when its interactive gem panel is shown.
- Included: portrait inspection, the finite candidate bank, the two
  separate clause selectors, whole-answer submission and its observed
  continuation, and opening the next inspection.
- Excluded: an exact list of prerequisites for the portrait interaction,
  the egg solution and reward, cassette playback, interviews, later
  revisions of the portrait clue, the final culprit, native gesture
  differences and other editions' achievements.
- Direct-play status: no direct Android play. The mobile release footage
  and developer documentation establish the platform context and the
  exact opening deduction interface. The continuous acceptance and
  egg handoff are recorded on iPad, with independent PC corroboration.
  The official trailer does not identify which device captured its clips.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| TAN-001 | SFB Games released the complete Tangle Tower on Google Play in September 2023, separately from the 2019 Apple Arcade edition. | Confirmed | Corroborated | High | P1–P3, S1 |
| TAN-002 | Selecting the unfinished portrait makes a Painted Portrait record available. Its description separates the red tip from ordinary paint and identifies blood. The first deduction follows that discussion. | Observation | Corroborated | High | P1, R1, R2, S2 |
| TAN-003 | The opening deduction supplies eight illustrated candidates for two card fields and separate selectable relation and reason clauses. The mobile trailer shows this same question and candidate set. | Observation | Corroborated | High | P1, R1, R2 |
| TAN-004 | A completed unsupported statement returns to the editable deduction with a broad prompt. The correct portrait and blood assignment with its two clauses leads to dialogue and a continuation. | Observation | Corroborated | High | R1, R2, S2, S3 |
| TAN-005 | The An Unfinished Painting chapter transition returns the player to Flora's Tower. The iPad player next opens the jewelled egg's interactive inspection. The accepted deduction is treated as provisional in the dialogue. | Observation | Corroborated | High | R1, R2, S2, S3 |

## Basic data

- Release / origin: SFB Games developed and published the mystery.
  The later mobile launch brings the full product to iOS and Android.
  The September 2023 Android listing named in the launch announcement
  returned 404 at the time of this review. This does not change the
  historical release target.
- Mechanical family: `FAM-012`, knowledge and evidence progression.
  A recorded visual clue grounds a locally accepted statement and
  opens the next investigation segment.
- Primary sources:
  - **P1** [SFB Games mobile launch video](https://www.youtube.com/watch?v=-YWYZw1k86I),
    September 25, 2023. Google Play is shown at 0:01 and again at
    the end. Around [0:25](https://www.youtube.com/watch?v=-YWYZw1k86I&t=25s)
    the exact Freya question, eight illustrated options, two card
    slots and two clause controls are shown in the mobile-release montage.
  - **P2** [SFB Games release announcement](https://steamcommunity.com/app/359510/allnews/),
    September 25 entry, names the full Google Play release and package URL.
  - **P3** [Interview with Tom and Adam Vian](https://www.pocketgamer.biz/behind-the-scenes-the-making-of-tangle-tower/),
    published after the Android launch. The developer describes bringing
    the complete product to mobile.
- Recorded play:
  - **R1** [App Unwrapper, iPad touch walkthrough, Part 1](https://www.youtube.com/watch?v=TZX85D4HJ6Y&t=493s),
    September 20, 2019. The portrait clue is visible at 8:13. At
    8:38 the card fields are empty. By 8:48 the portrait and blood
    are in the row. At 8:53–8:58 the accepted clause choices lead to
    the spoken exchange. At 9:48 the chapter card appears, at
    9:58 room control is restored, and the egg is inspected at
    [10:08–10:23](https://www.youtube.com/watch?v=TZX85D4HJ6Y&t=608s).
  - **R2** [Chocoholie, complete PC walkthrough](https://www.youtube.com/watch?v=S6B1ZL6W72c&t=502s),
    March 12, 2023. At 8:22 the case file shows the portrait record.
    At 8:58 a complete alternative about Flora and Freya is read back.
    It returns to editing by 9:06 with a hint about the painting.
    At 9:34 the portrait-and-blood statement is read back, around
    10:28 the chapter offers Continue, and at 10:34 the room reopens.
    This run chooses the gramophone before inspecting the egg at 13:10.
- Supporting sources:
  - **S1** [AppBrain's archived Google Play listing](https://www.appbrain.com/app/tangle-tower/com.sfbgames.TangleTower).
    Identifies SFB Games, the package and version 1.0 and reports the
    removal. [Pocket Gamer's contemporary launch report](https://www.pocketgamer.com/tangle-tower/official-launch-android-ios/)
    corroborates September 2023 full mobile availability.
  - **S2** [AppUnwrapper's iPad guide](https://www.appunwrapper.com/2019/09/20/tangle-tower-walkthrough-guide/),
    steps 5–9, confirms the portrait, sentence, and subsequent room actions.
  - **S3** [NODE Gamers, PS4 walkthrough](https://nodegamers.com/tangle-tower-trophy-walkthrough/),
    Flora's Tower passage, corroborates the deduction, Continue and the
    next examination of the jewelled egg.

## Mechanical decomposition

### Action genes

- `ACT-030`: focus the canvas in the room and inspect its fixed portrait
  evidence. This does not edit the painted event.
- `ACT-060`: put the Painted Portrait representation and blood in the
  two object fields of the structured proposition.
- `ACT-1137`: separately cycle the relation and reason. Changing why
  the portrait matters can leave both illustrated terms intact.

### System behaviour genes

- `SYS-086`: submit the whole completed sentence. An unsupported
  assignment returns to revision. A supported one progresses to the
  next dialogue instead of granting separate credit for each field.
- `SYS-2445`: the accepted exchange opens the chapter continuation.
  Proceed to the room investigation and open the egg panel as the
  next observed action. The preceding deduction does not solve it.

### Constraint genes

- `CON-992`: the question supplies its own candidate set and restricts
  the two clause fields to their local authored alternatives. The eight
  displayed cards are not a global inventory vocabulary.

### Information genes

- `INF-833`: read the prompt, two illustrated object fields, two
  clause controls and candidate bank together. Blood and red paint
  occupy different cards despite their related appearance.

### Objective genes

- `OBJ-017`: supply the accepted structured explanation for this
  opening question. The scoped objective ends before the full case.

### Time genes

- `TIM-002`: inspect, revise and submit without a countdown or
  time-driven change to the clues in this sequence.

## Reproducible transitions

| Before | Action | Observed resolution | What it establishes | Claim |
| --- | --- | --- | --- | --- |
| Flora's Tower is open and the portrait is on the easel | Inspect it and finish the discussion | Painted Portrait is registered and the deduction button becomes available | The same clue is represented in the room, record and deduction | TAN-002 |
| The first question exposes the card bank and two clause selectors | Fill the illustrated slots with incompatible characters and submit the alternate account, as in R2 | The game reads the version, returns to editing and redirects attention to the painting | Filled fields still require the right complete explanation | TAN-003, TAN-004 |
| The wrong draft is still editable | Put the portrait and blood in the two card fields, then select the correct relation and reason and confirm | The accepted account leads to discussion and the chapter continuation | The card and clause choices operate together | TAN-004 |
| Continue returns the player to Flora's Tower | Tap the jewelled egg and accept the closer inspection | The interactive gem panel is available | The accepted provisional account advances the investigation; the next puzzle remains unsolved | TAN-005 |

## Strategic and experiential structure

- The visible portrait's red detail is ambiguous on sight. The case
  record and the distinct blood and paint cards provide semantic
  evidence for choosing the term.
- Players keep the selected card pair while testing a different
  reason. Both the evidence and its interpretation must fit.
- The hypothesis is progress in the game's investigation flow.
  The ensuing dialogue explicitly questions a literal conclusion.

## Replay and variation

- Start on the first visit to Flora's Tower. Record the Painted
  Portrait and enter the initial deduction. Submit one complete wrong
  draft and check that Continue is still outside reach on that branch.
- Preserve the two correct cards and change only the reason before
  confirming. Advance the accepted conversation and open the egg as
  in R1. Clearing the egg is outside this check.
- The captures do not independently toggle availability of every
  room fixture before the deduction. They establish the observed
  gated chapter sequence and the successful next inspection.

## Adjacent systems and history

- The earlier case file already reports the substance. The local
  portrait adds a concrete illustrated referent, rather than
  discovering the chemistry of the stain.
- The candidate layout differs between the recorded iPad and PC
  traces. The role of each field and the accepted account agree.
  Do not infer exact native layout or version parity from that agreement.

## Normalised genome

| Type | Active gene IDs | Scope |
| --- | --- | --- |
| Action | `ACT-030`, `ACT-060`, `ACT-1137` | Inspect the scene, place illustrated terms and choose separate clauses |
| System behaviour | `SYS-086`, `SYS-2445` | Check the complete submitted deduction and open the next investigation segment |
| Constraint | `CON-992` | Finite illustrated bank and local phrase choices |
| Information | `INF-833` | Prompt, current draft and choices remain legible together |
| Objective | `OBJ-017` | Complete the accepted structured explanation |
| Time | `TIM-002` | Inspect and edit at the player's pace |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `991` (`GAME-0001`–`GAME-0991`).
- Exact genome matches: none.
- Tied near matches: `GAME-0046` — The Case of the Golden Idol (`5 / 14 = 0.357143`).
- Supported combination subsets: none.
- Scan date: 2026-12-11.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0046` The Case of the Golden Idol | `ACT-030`, `ACT-060`, `OBJ-017`, `SYS-086`, `TIM-002` | Both inspect objects and assemble a verified account at the player's pace. The Golden Idol prologue extracts case words into typed scroll blanks. Tangle Tower combines a supplied picture-card pool with separate clause selectors and continues an unresolved investigation after accepting the local statement. | Near, `0.357143`. |

- New genes: `ACT-1137`, `CON-992`, `INF-833`, `SYS-2445`.
- Classification result: `New gene`.
- Evidence and reasoning: card placement and complete-answer checking
  reuse existing boundaries. Separate clause selection and a provisional
  acceptance that opens the ensuing investigation need their own boundaries.

### Preserved research notes

- New genes: `ACT-1137`, `CON-992`, `INF-833`, `SYS-2445`.
- Classification result: `New gene`.
- Evidence and reasoning: card placement and complete-answer checking
  reuse existing boundaries. Separate clause selection and a provisional
  acceptance that opens the ensuing investigation need their own boundaries.

## Taxonomy impact

- Registry changes: four Active genes and five reused genes.
- Taxonomy-change record: [Taxonomy Change 728](../../../research/taxonomy-changes/TAXONOMY_CHANGE_728.md).
- Candidate terms: illustrated deduction candidates, separate clause
  fields and provisional investigation continuation.

## Negative results

- An unsupported complete sentence does not begin the next chapter.
- The first accepted account does not finish the case or solve the egg.
- No verified combination is a proper subset of the scoped genome.

## Delta summary

Scope: inspect the unfinished portrait, connect the illustrated terms to
the editable clauses and continue into the room's next inspection.

## New facts

- [Observation | Corroborated | High] Independent clause choices and
  illustrated object fields form a single checked claim. TAN-003–TAN-005.

## New genes

- [Observation | Corroborated | High] `ACT-1137`, `CON-992`, `INF-833`, `SYS-2445`.

## New combinations

- [Observation | Direct | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_728`.

## New questions

- Which specific optional fixture inspections are available before the
  first deduction in the original Android build?

## Next recommended game

- [Hypothesis | Limited | Medium] *Toy Commander*, North American Dreamcast.
- Optimisation criterion: one household mission from a vehicle choice to
  an observed objective result.
- Expected information gain: distinguish the available vehicle functions
  from the room and mission restrictions that make one function useful.
