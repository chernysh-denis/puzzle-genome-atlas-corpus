---
game_id: GAME-0980
slug: american-arcadia
game_title: American Arcadia
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-302
    - ACT-1124
  system:
    - SYS-065
  constraint:
    - CON-076
  information:
    - INF-493
  objective:
    - OBJ-026
  time: []
---

# Game: American Arcadia — Move the window lift by camera and board it as Trevor

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Angela's camera interface can move the cleaning platform.
Trevor still has to cross the lower ledge, board the platform
and step out at the upper level.

## Analysis scope

- Version / ruleset: full Nintendo Switch eShop release from
  May 15, 2025, `PLAT-NINTENDO-SWITCH`, English presentation.
  The release-window recording does not specify an installed patch.
- Entry: Chapter 1 Scene 4, after Trevor exits an office window and
  starts across the outer ledge. The cleaning platform begins high.
- Primary decision loop: use CCTV Cam 1 to operate the lift downward.
  Use Cam 0 to see the lower ledge and move Trevor right to board the
  lowered platform. Raise the platform through the camera controls
  with Trevor aboard, then continue left along the upper ledge.
- Exit: the ascent finishes and Trevor moves on the higher planted
  ledge at the start of Scene 5. Stop before the next guarded window.
- Included: two relevant fixed camera views, exposed lift controls,
  continued live avatar movement with CCTV active, the empty descent,
  boarding, occupied ascent and upper exit.
- Excluded: the preceding window interaction, later window shutters,
  the later grid of windows and its lift, the rooftop crane, Angela's
  first-person traversal, other platforms and the demo.
- Direct-play status: no independent Switch run. A Switch-labelled
  release-window capture shows the route and platform button prompts.
  The capture does not expose the installed build checksum. The
  walkthrough describes the separate commands. No reverse-engineered
  timing or exact lift speed is claimed.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| ARC-001 | Nintendo and Raw Fury date the full Switch eShop release to May 15, 2025. The scope uses the first exterior cleaning lift from the English Switch playthrough. | Confirmed | Corroborated | High | P1, P2, R1, S1 |
| ARC-002 | Cam 1 exposes the high lift and its downward control. After the empty descent, the visible command changes to move up. | Confirmed | Corroborated | High | R1, S1 |
| ARC-003 | Cam 0 exposes Trevor on the lower ledge. His position changes along the ledge with that feed active. The platform waits at the boarding height until he reaches it. | Confirmed | Corroborated | High | R1, S1, S2 |
| ARC-004 | Trevor boards at the lower level, and the remote upward command carries the occupied platform to the higher balcony. Once there he leaves the platform and moves left on the planter ledge. | Confirmed | Corroborated | High | R1, S1 |
| ARC-005 | The remote command changes the lift state through a selected camera. Trevor retains local movement, including walking the boarding approach without switching to Angela's physical body. | Confirmed | Corroborated | High | P3, R1, S2 |

## Basic data

- Release / origin: developed by Out of the Blue Games and published
  by Raw Fury.
- Mechanical family: `FAM-015`, agent routing and coordination.
  The remote operator's task creates the connection the directly
  controlled runner uses. Switching feeds does not swap bodies.
- Primary sources:
  - **P1** [Nintendo UK eShop listing](https://www.nintendo.com/en-gb/Games/Nintendo-Switch-download-software/American-Arcadia-2804719.html),
    release date, platform and single-player presentation.
  - **P2** [Raw Fury's console release announcement](https://rawfury.com/american-arcadia-coming-to-consoles-on-may-15/),
    confirms the Switch port and separated roles.
  - **P3** [Out of the Blue's game overview](https://www.outbluegames.com/americanarcadia),
    attributes the platforming to Trevor and remote assistance to Angela.
- Recorded play:
  - **R1** [Nindie Spotlight, first hour on Nintendo Switch](https://www.youtube.com/watch?v=0LgiXQjUw3M&t=2865s),
    May 16, 2025. At 47:45 the second feed shows the empty high lift and
    at 47:50 the lift has descended and shows the upward control. At
    47:54 the first feed shows Trevor near the start of the lower ledge.
    By 48:06 he has moved toward the far end with this feed selected.
    He boards at about 48:14–48:15. At 48:16 the occupied lift has
    started rising. At 49:00 the lift is high again in the camera
    view, and at 49:04 Trevor is moving left on the upper planter ledge.
- Secondary sources:
  - **S1** [Into Indie Games, Chapter 1 Scenes 4–6](https://intoindiegames.com/walkthroughs/american-arcadia-walkthrough-chapter-1-scenes-4-6/),
    full-release walkthrough for the exterior crossing. It distinguishes
    the first descent, boarding, ascent and the following guarded windows.
    The 2023 guide supplies the explicit command sequence; R1 establishes
    the matched states on Switch.
  - **S2** [Nintendo Everything Switch review](https://nintendoeverything.com/american-arcadia-review-for-nintendo-switch/),
    confirms the camera interface can operate devices while direct
    movement remains available on a separate stick.

## Mechanical decomposition

### Action Genes

- `ACT-008`: steer Trevor along the ledge, onto the platform and along
  the upper continuation. ARC-003–ARC-005.
- `ACT-302`: select a feed to see its angle and associated visible
  controls. ARC-002–ARC-003.
- `ACT-1124`: use the camera interface to address and command the lift
  while retaining separate direct movement of Trevor. ARC-002–ARC-005.

### System Behaviour Genes

- `SYS-065`: an accepted command moves the linked lift vertically along
  a fixed route. Supported Trevor rides up with the platform. ARC-002, ARC-004.

### Constraint Genes

- `CON-076`: Angela's camera role operates the lift. Trevor's body takes
  the path created by that operation, and his movement remains available
  with a camera selected. ARC-003–ARC-005.

### Information Genes

- `INF-493`: separate fixed camera feeds show the relevant mechanism or
  ledge from their own angles. The display identifies the active feed.
  ARC-002–ARC-003.

### Objective Genes

- `OBJ-026`: reach the upper exterior ledge by first making the target
  traversable through the window-cleaning lift. ARC-004.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Trevor outside at the lower ledge, empty lift above him | Enter CCTV, choose Cam 1 and command descent | The lift reaches boarding height and exposes the upward command | ARC-002 |
| Lift at boarding height and Trevor still across the ledge | Select Cam 0 and steer Trevor to the lift | Body movement continues with CCTV active. Trevor must reach and board the lift | ARC-003, ARC-005 |
| Trevor aboard the lowered lift | Command ascent | The lift rises on its fixed path, carrying Trevor toward the upper ledge | ARC-004, ARC-005 |
| Lift at the upper level | Walk left onto the planted ledge | Trevor continues across the higher level separately from the lift | ARC-004 |

## Strategic and experiential structure

The first question is which camera exposes the mechanism and its
current control. The second is whether Trevor actually occupies
the platform before ascent. Each action has a visible separate
result. The camera does not have to be put away to continue walking.

## Replay and variation

At the outside ledge, inspect Cam 1 with the platform at its upper
position. Lower it, then select Cam 0 and watch Trevor's position as
you move toward it with CCTV up. Compare the empty down trip to the
occupied up trip and stop after Trevor reaches the upper walkway.
The walkthrough permits leaving CCTV before boarding. The Switch
capture shows that Trevor can approach and board with a feed active.
No success condition depends on a stated number of seconds.

## Adjacent systems and history

The nearby office sequences include other device actions and physical
first-person control of Angela. The following exterior segment adds
occupied windows and shutters. Those actions have different constraints
and stay outside this lift scope.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-302, ACT-1124 | Move Trevor, select a live feed and operate the lift within the feed |
| System Behaviour | SYS-065 | Move the linked platform along a reachable vertical path |
| Constraint | CON-076 | Separate device-operating and on-foot authority |
| Information | INF-493 | Show the lift and ledge from selected camera angles |
| Objective | OBJ-026 | Reach the upper exterior ledge |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `979` (`GAME-0001`–`GAME-0979`).
- Exact genome matches: none.
- Tied near matches: `GAME-0700` — Planet of Lana II: Children of the Leaf (`2 / 10 = 0.200000`); `GAME-0971` — Crush (`2 / 10 = 0.200000`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Planet of Lana II: Children of the Leaf (GAME-0700)](../m-r/planet-of-lana-ii.md) | ACT-008, OBJ-026 | Mui holds a floor plate so the extended plant ledge stays available for Lana's jumps. Angela commands the moving lift through its feed, then Trevor boards and rides it up. | Near, `0.200000`. |
| [Crush (GAME-0971)](crush.md) | ACT-008, OBJ-026 | Danny flattens the view direction to join surfaces in projection and restores depth on the destination. Trevor rides an actual moving support while the camera changes the available view and commands. | Near, `0.200000`. |

## Taxonomy impact

- Add `ACT-1124`, reuse six existing genes and add no combination.
  See [Taxonomy Change 716](../../../research/taxonomy-changes/TAXONOMY_CHANGE_716.md).

## Negative results

- The observed lower command moves an empty platform. It does not
  automatically carry or relocate Trevor.
- The selected camera changes the viewing angle, but does not flatten
  the geometry or replace Trevor's control.
- The local route ends after the occupied rise and walking to the
  upper ledge. Merely changing the feed does not settle the obstacle.

## Delta summary

Change the lift's height through the live feed, move Trevor to the
platform under direct control, then move the occupied platform to
the upper exit.

## New facts

- [Confirmed | Corroborated | High] The empty lift can move down
  in advance of boarding. The occupied lift later carries Trevor to
  the higher ledge (ARC-002–ARC-004).
- [Confirmed | Corroborated | High] Trevor's movement continues
  while CCTV remains active (ARC-003–ARC-005).

## New genes

- [Observation | Corroborated | High] `ACT-1124`, activate a scene
  fixture through a live camera interface with separate avatar movement.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_716` records one
  addition and six reuses.

## New questions

- Which later CCTV scenes hide device commands until a particular feed
  is selected, and which let different feeds address the same device?
