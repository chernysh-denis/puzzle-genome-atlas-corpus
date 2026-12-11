---
game_id: GAME-0976
slug: umurangi-generation-vr
game_title: Umurangi Generation VR
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-502
    - ACT-787
    - ACT-1122
  system:
    - SYS-2424
  constraint:
    - CON-984
  information: []
  objective:
    - OBJ-464
  time: []
---

# Game: Umurangi Generation VR — Submit a photo, clear bounties and deliver a parcel

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
One submitted photograph can add money while its target
remains on the checklist. Clearing all required targets
enables a separate parcel delivery at the end of the roof.

## Analysis scope

- Version / ruleset: commercial Meta Quest 3 launch release
  of April 18, 2024, `PLAT-META-QUEST`, Meta Store app
  6331052433690422. Examine the first base-game stage,
  Mauao View, in standalone VR.
- Entry: the initial rooftop with the held camera, an
  empty earnings total and the seven mandatory photo bounties.
- Primary decision loop: find the subject, choose distance
  and angle, expose a frame, then confirm its editable
  preview. Observe the grade and payment alongside the
  separate check of the named bounty.
- Exit: clear the required photo checklist, take the
  parcel to the revealed delivery marker and observe
  Delivery Complete and the 75–300 mm telephoto unlock.
- Included: the near Union Jack shot, one-boombox counterexample,
  optional preview adjustments, separate award and bounty
  feedback, and the parcel handoff after the gate opens.
- Excluded: later scenes, Macro, exact photo scoring formula,
  optional film collection, all-bonus completion and non-VR input.
- Direct-play status: no independent Meta Quest 3 session.
  The release-day Quest 3 recording shows the relevant
  player input and visible results. The reference material
  corroborates the photo rules. The footage does not establish a
  build checksum, exact distance or the parcel acceptance hitbox.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| UGV-001 | The full commercial standalone VR game launched April 18, 2024. The Meta Store product supports Quest 3. | Confirmed | Direct | High | P1, P2, P3 |
| UGV-002 | On the first roof, the shutter exposes the current view and leaves an editable preview. Finish separately submits the frame. | Confirmed | Corroborated | High | P2, R1, S2 |
| UGV-003 | The submitted nearby Union Jack shot adds $6.77 and receives its bounty acknowledgement. A separate one-boombox submission adds $2.96 and leaves the two-boombox bounty open. | Confirmed | Corroborated | High | P2, R1, S1, S3 |
| UGV-004 | The cleared mandatory checklist reveals the delivery marker while the scene remains active. Delivery completes after the parcel reaches it. | Confirmed | Corroborated | High | R1, S1, S3 |
| UGV-005 | The first accepted delivery displays the unlocked 75–300 mm telephoto lens. This is the observed scope endpoint. | Confirmed | Direct | High | R1 |

## Basic data

- Release / origin: ORIGAME DIGITAL and PLAYISM. The
  April 19 publisher announcement dates the standalone VR
  launch to April 18.
- Mechanical family: `FAM-017`, ordered dependencies.
  A submission with the right subject changes the checklist.
  Clearing the checklist enables a destination at which the
  carried parcel can finish the stage.
- Primary sources:
  - **P1** [PLAYISM launch announcement](https://playism.com/en/news/2024/0419/1560/),
    release date, Quest support, base game and included Macro.
  - **P2** [PLAYISM game page](https://playism.com/en/game/umurangigenerationvr/),
    photo bounties, editing and the grade across colour, content
    and composition. Describes the title's Māori meaning.
  - **P3** [Meta Store product](https://www.meta.com/experiences/umurangi-generation-vr/6331052433690422/),
    commercial product identity and platform.
- Recorded play:
  - **R1** [A Wolf in VR’s launch-day Quest 3 session](https://www.youtube.com/watch?v=aBen5lax_XI&t=227s).
    At 3:47 seven Photo Bounties appear and earnings read $0.00.
    At 6:06–6:14 the camera frames the overturned skateboard
    with a Union Jack, displays the editing screen and receives
    Finish input before credit. The award is $6.77, the new
    total is $42.36 and the Union Jack acknowledgement appears.
    At 6:32–6:38 one boombox earns $2.96. The new total is
    $45.32 and the visible two-boombox bounty remains.
    At 11:32–11:33 the list is clear and the green delivery
    marker is visible. At 11:48 the scene remains active.
    At 11:55–11:56 the player carries the parcel at the
    delivery marker. At 12:02 Delivery Complete appears.
    The telephoto unlock is visible at 12:19.
- Secondary sources:
  - **S1** [The Elite Institute's Quest 3 review](https://theeliteinstitute.net/2024/10/02/umurangi-generation-vr-meta-quest-3/),
    explains the task conditions, optional photo quality and delivery.
  - **S2** [UploadVR's launch-period VR impressions](https://www.uploadvr.com/umurangi-generation-vr-impressions/),
    physical camera and use of the VR colour controls.
  - **S3** [Mauao View guide for the original PC game](https://steamcommunity.com/sharedfiles/filedetails/?id=2330706015),
    cross-check of the shared subject locations and required
    counts. The Quest recording establishes the VR inputs and outcomes.

## Mechanical decomposition

### Action Genes

- `ACT-008`: move around the rooftop to obtain the chosen
  distance and angle. Claims UGV-002–UGV-003.
- `ACT-502`: expose the scene framed by the held camera.
  Claim UGV-002.
- `ACT-787`: pick up the parcel and carry it to the
  enabled destination. Claim UGV-004.
- `ACT-1122`: confirm the editable preview as the current
  submitted photograph. Claim UGV-002.

### System Behaviour Genes

- `SYS-2424`: resolve photo grade/payment and a separate
  bounty check when the same frame is submitted.
  Claim UGV-003.

### Constraint Genes

- `CON-984`: fit the requested subject and count into a
  single exposure with applicable framing conditions.
  Claim UGV-003.

### Objective Genes

- `OBJ-464`: complete the mandatory photo list and deliver
  the parcel at the enabled destination. Claims UGV-004–UGV-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Union Jack task open, skateboard visible | Approach and expose a frame of the skateboard design | Preview opens with exposure, balance and tint controls | UGV-002 |
| Frame has been exposed | Select Finish on the preview | The nearby flag shot earns $6.77 and clears the Union Jack bounty in the recording | UGV-002, UGV-003 |
| Two-boombox task open | Expose and finish a shot with one boombox | Earn $2.96 while the two-boombox task remains open | UGV-003 |
| Several mandatory tasks remain | Submit shots that satisfy the remaining bounties | The cleared list enables the green delivery marker. The stage is still active | UGV-004 |
| Parcel and enabled marker available | Carry the parcel to the marker | Delivery Complete and a telephoto lens unlock appear | UGV-004, UGV-005 |

## Strategic and experiential structure

The task list determines what has to be visible in the
frame. The photo grade pays for the submitted shot even
when a task still needs a different frame. After all
required bounties clear, the parcel adds a separate spatial
completion step. The player can follow a task through
shutter, preview, submission and feedback before changing
targets or moving on to delivery.

## Replay and variation

Start on Mauao View with the initial camera. Approach the
overturned skateboard on the wooden pallet and fill
enough of the view with its flag design. Use the shutter
and Finish. Compare the earnings change with the task
acknowledgement. While the two-boombox task remains open,
try one boombox and inspect the unchanged task. Clear the
list and compare the active rooftop before and after
taking the parcel to the marked spot. The listed
payouts are the observed examples. Exposure and
composition can change them.

## Adjacent systems and history

The film indicator and post-delivery breakdown are
separate from the required task list. The VR bundle
includes Macro. Other stages, equipment settings beyond
the preview and the original game's input are outside scope.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-502, ACT-787, ACT-1122 | Move to frame a subject, expose and submit the preview, then carry the parcel |
| System Behaviour | SYS-2424 | Grade the frame for pay and check its named bounty separately |
| Constraint | CON-984 | Match the required subject and framing in a single exposure |
| Objective | OBJ-464 | Clear the checklist and deliver the parcel at the enabled destination |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `975` (`GAME-0001`–`GAME-0975`).
- Exact genome matches: none.
- Tied near matches: `GAME-0702` — Escaping Wonderland (`2 / 13 = 0.153846`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Escaping Wonderland (GAME-0702)](../a-f/escaping-wonderland.md) | ACT-008, ACT-787 | Escaping Wonderland fits matching steam pipe sections by hand to open Molly's passage. Umurangi Generation VR submits framed exposures for named bounty credit and pay. Carrying the parcel after the checklist clears is a later gate. | Near, `0.153846`. |

## Taxonomy impact

- Add `ACT-1122`, `CON-984`, `SYS-2424` and `OBJ-464`.
  Reuse three existing genes. See [Taxonomy Change 712](../../../research/taxonomy-changes/TAXONOMY_CHANGE_712.md).
- No supported combination subset.

## Negative results

- The single-boombox photo earns pay and leaves the required
  count unsatisfied.
- The rooftop remains active between clearing the list and
  bringing the parcel to the marked destination.
- The recording reaches delivery with optional film still
  uncollected.
- Footage does not quantify the maximum acceptable framing
  distance or the parcel handoff hitbox.

## Delta summary

The shutter opens an editable preview. The confirmed shot
can satisfy a photo task and earns a separately graded
award. The checklist enables a parcel destination where
delivery completes the first stage.

## New facts

- [Confirmed | Corroborated | High] Finishing the
  current photo submits it after capture (UGV-002).
- [Confirmed | Corroborated | High] One named target can
  be satisfied with pay while a separate under-count frame
  can receive pay alone (UGV-003).
- [Confirmed | Corroborated | High] Delivery occurs
  after the full required list opens the marker (UGV-004).

## New genes

- [Observation | Corroborated | High] `ACT-1122`,
  commit the current editable preview.
- [Observation | Corroborated | High] `CON-984`,
  satisfy the named task predicate within a single frame.
- [Observation | Corroborated | High] `SYS-2424`,
  separate payment and bounty evaluation on one submission.
- [Observation | Corroborated | High] `OBJ-464`,
  deliver the parcel after the required photo list clears.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_712`
  records four additions and three reuses.

## New questions

- What framing distance changes Union Jack acceptance in
  the exact Meta Quest release, and how narrowly does the
  destination detect the delivered parcel?
