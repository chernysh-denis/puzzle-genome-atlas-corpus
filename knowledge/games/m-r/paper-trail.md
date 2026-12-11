---
game_id: GAME-0916
slug: paper-trail
game_title: Paper Trail
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-096
    - ACT-1077
  system:
    - SYS-123
    - SYS-2340
    - SYS-2341
  constraint:
    - CON-976
  information:
    - INF-790
  objective:
    - OBJ-026
  time:
    - TIM-002
---

# Game: Paper Trail — The broken bridge to Jimmy

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Make one horizontal fold to join two ends of a broken bridge. Take
Paige to the far bank and open the page without undoing the crossing.

## Analysis scope

- Version / ruleset: full iPhone release of Paper Trail NETFLIX,
  distributed through the App Store on May 21, 2024. The official listing
  targets iOS. The sampled launch-day mobile recording has no confirmed
  device model or build identifier.
- Structured analysis target: `PLAT-IOS`; the first guided bridge
  on the west sheet of Home, with Jimmy fishing across the river.
- Primary decision loop: line up the upper-edge fold with the broken
  bridge, select the far-bank landing after the folded surface settles,
  then open the sheet while Paige stands in the stationary area.
- Entry and exit: start on the east bank with Jimmy visible across a
  gap before folding. End once the sheet is flat again and Jimmy
  acknowledges the crossing. Consider the first return to the
  east bank only as a check that the repaired span remains.
- Included: one upper-edge fold, reverse-face bridge surface, local
  tutorial gestures, tap-directed traversal, occupancy around the moving
  part, unfolding, and the tutorial's retained repair.
- Excluded: earlier intro folds, Aunt Maude and lighthouse routes,
  selecting chapter hints, collecting origami, later fold directions and
  objects, the campaign ending, and differences in other platforms'
  controls or puzzle sequences.
- Potential scoped module: take an ordinary later crossing on a folded
  sheet, test its movement support and distinguish it from a tutorial
  repair that persists after opening.
- Direct-play status: no independent iPhone session. Reviewed muted
  background frames of the launch-day mobile recording and an
  independent Android Netflix recording of the same bridge. Matched
  those observations to the documented iPhone release and touch
  controls. No direct test of an invalid fold on iPhone.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| PT-001 | The full Netflix mobile release was May 21, 2024. The App Store product supports iPhone. The Home tutorial places Paige east of a river and Jimmy west, with a visible gap between the two bridge ends. | Confirmed | Corroborated | High | P1, P2, W1 02:13–02:40, W2 02:17–02:47 |
| PT-002 | The guided gesture pulls the upper edge down toward a horizontal line, exposing a part of the reverse face with an unbroken stone span. Paige stays on the east bank while the fold changes the visible crossing. Jimmy leaves the active visible area during the fold. | Observation | Corroborated | High | P1, P3, W1 02:40–02:47, W2 02:26–02:52, S1 |
| PT-003 | A far-bank location is indicated after the fold. Paige walks along the bridge and arrives below the folded edge on the west bank, with the sheet still folded during the transit. The fold itself did not move her across. | Observation | Corroborated | High | W1 02:46–02:52, W2 02:51–02:59, S1 and S2 for the platform's touch method |
| PT-004 | The tutorial indicates how to return the folded part to its original position once Paige has left it. Her west-bank position remains. Independent explanations state that a fold cannot cover Paige and supporting folded terrain cannot be opened under her. The recordings show the legal route without testing every rejection condition. | Observation | Corroborated | High | W1 02:50–02:56, W2 02:53–03:00, S1, S3 |
| PT-005 | On opening the page Jimmy reappears and responds. The bridge is drawn intact on the flat sheet. W1 later crosses it eastbound with no new fold. That establishes retained traversal for this tutorial, while the exact event that sets the repair is not isolated. | Observation | Corroborated | High | W1 02:52–03:07 and 03:08–03:15, W2 02:57–03:11 |
| PT-006 | The observed solution uses a dashed gesture line and a hand cue before the fold, a separate west-bank movement cue, and an unfolding cue after arrival. Water animation does not impose a time limit on the decisions. | Observation | Corroborated | High | W1 02:40–02:56, W2 02:45–03:00, S1 |

## Basic data

- Release / origin: Newfangled Games, Netflix mobile distribution, 2024.
- Platform: iPhone, App Store release under Netflix Games.
- Mechanical family: `FAM-014`, world topology changes when one
  scene surface is folded onto another and contributes a walkable span.
- Primary sources:
  - **P1** [Netflix launch announcement](https://about.netflix.com/en/news/five-new-games-join-netflix-in-may),
    May 21 and folding both sides into a single scene.
  - **P2** [App Store listing](https://apps.apple.com/us/app/paper-trail-netflix/id1668440872)
    and [Netflix support](https://help.netflix.com/en/node/129324),
    iPhone target and official product identity.
  - **P3** [Developer interview with Henry Hoffman](https://www.asff.co.uk/game-developer-spotlight-henry-hoffmann/),
    how joining front and reverse surfaces allows continuous traversal.
  - **W1** [App Unwrapper launch-day mobile recording](https://www.youtube.com/watch?v=rymLsbBGKlw&t=134s),
    Home crossing and return. Its description links the official iOS listing.
  - **W2** [Techzamazing Netflix mobile walkthrough](https://www.youtube.com/watch?v=ZrcOLXW1zHw&t=137s),
    Galaxy S23 Ultra recording, used for corroboration of the scene
    and the resulting bridge geometry.
- Secondary sources:
  - **S1** [Level Winner walkthrough, Home west sheet](https://www.levelwinner.com/paper-trail-walkthrough/),
    placement, downward fold, crossing and return below the fold before opening.
  - **S2** [Senses iPhone and Switch review](https://www.senses.se/en/review-paper-trail/),
    supports touchscreen control on iPhone.
  - **S3** [Published rule notes from Comfy Cozy Gaming](https://www.comfycozygaming.com/2024/07/04/paper-trail-review/)
    and [The Geekly Grind](https://www.thegeeklygrind.com/all-posts/paper-trail-review),
    occupied fold and unfolding restrictions. These corroborate rule
    boundaries without establishing an iPhone error animation.
- Claim IDs: PT-001–PT-006.

## Mechanical decomposition

### Action Genes

- `ACT-096`: select the indicated west-bank point after the crossing
  is connected. Paige walks to it without dragging the map along the route.
- `ACT-1077`: drag the upper page edge down to set the fold, and later
  drag the folded edge back to open the page.
- Claim IDs: PT-002–PT-004.

### System Behaviour Genes

- `SYS-123`: the selected landing gives Paige a traversal path through
  the currently connected surface. She walks across and off the fold.
- `SYS-2340`: reflect one paper region to expose its reverse, which
  joins the walkable stone surfaces on the two banks.
- `SYS-2341`: recognise the guided crossing; after reopening, keep
  the avatar on the far bank and the repaired bridge usable in the flat
  scene. Jimmy returns to view. The completion event's implementation
  is left unspecified.
- Claim IDs: PT-002–PT-005.

### Constraint Genes

- `CON-976`: do not fold across Paige or open a fold that supplies her
  current footing. The intended landing is beyond the movable portion.
- Claim IDs: PT-003–PT-004.

### Information Genes

- `INF-790`: separate the dashed horizontal fold guide, far-bank
  walk target and reopening cue. They indicate successive gestures
  directly on this tutorial sheet.
- Claim IDs: PT-002–PT-004 and PT-006.

### Objective Genes

- `OBJ-026`: connect the route and reach the far bank where Jimmy can
  recognise the arrival after reopening.
- Claim IDs: PT-003–PT-005.

### Time Genes

- `TIM-002`: each fold, crossing input and reopening can be
  considered separately. Environmental animation has no shown deadline.
- Claim IDs: PT-003–PT-004 and PT-006.

## Reproducible transitions

| Before | Input or event | Observed result | Claims |
| --- | --- | --- | --- |
| The flat sheet has a broken bridge and Paige at the east bank | Drag the upper edge down to the shown horizontal position | The exposed reverse side completes the stone span. Paige remains east and Jimmy is no longer visible | PT-001–PT-002 |
| The path is continuous with the fold settled | Select the reached point on the west side, below the folded edge | Paige walks right-to-left across the bridge onto the stationary western landing | PT-003 |
| Paige is off the movable part | Reverse the fold to open the sheet | Her far-bank position is retained; Jimmy reappears and acknowledges the crossing | PT-004–PT-005 |
| The guided scene has been completed and reopened | Walk back along the now-flat scene in W1 | The repaired span still supports the return without another fold | PT-005 |

## Strategic and experiential structure

There are two separate choices: turn a reverse-face pattern into a
connected surface, then send the character over it. The far-bank stop
matters because the next action changes the support again. The opening
tutorial demonstrates that the repaired world can retain the resulting
connection. That last observation applies to this bridge and does not
establish a rule that all ordinary folds permanently edit their pages.

## Replay and variation

In Home, approach the west sheet from the right while the bridge is
still broken. Use the marked horizontal fold rather than another edge.
Compare the empty gap, folded continuous span, walking path and flat
repair. The first launch-day route walks back after the exchange with
Jimmy. Other chapters' fold support and strict failure cases were not
tested in this scope.

## Adjacent systems and history

The shared mobile interface displays the same tutorial geometry
in the two reviewed recordings. Published evidence attributes the
second recording to Android. Replay parity beyond this scene and
exact build-specific effects on iPhone remain unverified.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-096, ACT-1077 | Select a reachable point, set or open an edge fold |
| System Behaviour | SYS-123, SYS-2340, SYS-2341 | Walk the current path, join the reverse face, retain the tutorial repair |
| Constraint | CON-976 | Keep Paige off the moving paper when changing her support |
| Information | INF-790 | Show the fold, walk and reopen cues separately |
| Objective | OBJ-026 | Reach the other bank and Jimmy |
| Time | TIM-002 | Self-paced decisions without a deadline |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `915` (`GAME-0001`–`GAME-0915`).
- Exact genome matches: none.
- Tied near matches: `GAME-0747` — Monument Valley 3 (`4 / 13 = 0.307692`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Monument Valley 3 (GAME-0747)](monument-valley-3.md) | ACT-096, OBJ-026, SYS-123, TIM-002 | Both games make a crossing before issuing a navigation command. Monument Valley 3 turns a constrained bridge into projected alignment. Paper Trail joins two actual page faces, restricts folds around the avatar and reopens after the crossing. | Near, `0.307692`. |

## Taxonomy impact

Reuse four genes and add five. The new fold is neither moving a
detachable map fragment nor changing an orthographic view.

## Negative results

- `SYS-074` propagates a rearranged fragment map into world geometry.
  This sheet is itself the environment, and the underside is folded
  into place without taking the sheet apart.
- `SYS-120` and `SYS-121` apply different traversal readings to
  underlying fixed geometry in a new projection. The paper operation
  physically changes the operative faces. The viewpoint does not change.
- `ACT-564` peels a paper layer away. This route retains both faces
  and can unfold them.
- `CON-065` applies to multi-panel crops and overlays. This bridge
  changes within a single attached sheet. No tested verified
  combination covers its complete transformation.
- The exact trigger for the retained tutorial repair was not isolated.
  The proof is the visible intact bridge and a subsequent flat traversal.
- No fixed step cadence, timer, general permanent change or broad claim
  about other chapters follows from the first crossing.

## Delta summary

The temporary crossing depends on the current fold. Reopen only after
reaching stable footing. This particular tutorial concludes with a
usable flat bridge.

## New facts

- [Observation | Corroborated | High] The same local bridge is visibly
  broken before folding and walkable across a folded face afterward
  (PT-001–PT-003).
- [Observation | Corroborated | High] The avatar stays west as the
  destination reappears and the now-flat bridge supports the first
  recorded return (PT-004–PT-005).

## New genes

- [Observation | Corroborated | High] ACT-1077, SYS-2340, SYS-2341,
  CON-976 and INF-790.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 654](../../../research/taxonomy-changes/TAXONOMY_CHANGE_654.md).

## New questions

- Does the intact flat bridge become committed on leaving the folded
  surface, completing the reopening gesture or entering the exchange
  with Jimmy?
- What feedback does the launch iPhone build give when the player
  attempts to reopen the sheet while standing on the reverse-face span?

## Next recommended game

- [Hypothesis | Limited | Medium] Syndicate, original MS-DOS release.
- Optimisation criterion: complete one mission using the Persuadertron.
- Expected information gain: distinguish recruiting a world occupant
  from applying direct control to one of the original agents.
- Backlog impact: continue Selection 086 in its approved order.

## Why this game

- [Hypothesis | Limited | Medium] One early crossing exposes folded
  adjacency, actual movement and a scripted settlement as separate events.
