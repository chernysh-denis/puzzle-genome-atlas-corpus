---
game_id: GAME-0971
slug: crush
game_title: Crush
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1120
  system:
    - SYS-121
  constraint:
    - CON-981
  information: []
  objective:
    - OBJ-026
  time: []
---

# Game: Crush — Step across a projected seam and restore the far slab in 3D

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The first crush lesson turns two slabs at different depths into
a connected side-view floor. Walk across their seam and use the
destination slab as support when returning to 3D.

## Analysis scope

- Version / ruleset: original North American commercial PlayStation
  Portable UMD `ULUS-10238`, released May 29, 2007,
  `PLAT-PLAYSTATION-PORTABLE`. Default buttons, introductory
  tutorial, first side-view crush exercise.
- Entry: finish the jumping and directional-camera lessons
  on the suspended purple floor. Start when the tutorial sets
  the side-on angle and prompts Danny to try the first crush.
- Primary decision loop: use the side direction that puts the
  destination slab's walkable edge against the starting slab's
  edge in projection. Press L to flatten along that direction.
  Walk across the visible seam, settle on the destination slab
  that exists in ordinary 3D, then press L again to restore depth.
- Exit: Danny stands on the separate destination slab in 3D.
  Stop before the tutorial switches to a top-down crush and jump.
- Included: a discrete camera direction as a crush operand,
  the explicit flatten and restore command, projected adjacency,
  direct walking, and the distinction between projection-only
  contact and support for restoring this landing.
- Excluded: the earlier movement and jump lessons, later top-down
  route, special block classes beyond the documented context,
  marbles and thresholds, enemies, boulders, thoughts, collectibles,
  challenge modes and the Nintendo 3DS remake.
- Direct-play status: no independent PSP session or disc checksum.
  SEGA's controls and a PSP-version capture corroborate the
  first flatten, crossing and supported return. The capture
  does not show the UMD serial or emulator or hardware state.
  The negative return condition is documented in a launch review.
  The trace shows the successful branch.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| CRH-001 | Zoë Mode's full original North American PSP UMD was released on May 29, 2007 under ULUS-10238. | Confirmed | Corroborated | High | P1, P2, S1 |
| CRH-002 | The directional pad prepares a crush direction in 3D. L is the separate flatten-or-restore command. Changing the viewing angle alone leaves ordinary movement in 3D. | Confirmed | Corroborated | High | P1, P3, S2, S3 |
| CRH-003 | In the first side-view lesson the selected flattening brings the two depth-separated slab edges together, allowing Danny to walk across the seam. | Confirmed | Corroborated | High | P2, S2, S3 |
| CRH-004 | After walking onto the receiving slab, another L command restores 3D and leaves Danny standing on that separated slab. | Confirmed | Corroborated | High | P1, P3, S2, S3 |
| CRH-005 | Contact that is valid in projection does not establish a valid 3D standing surface. A contemporary review documents rejected returns from 2D-only platforms. | Confirmed | Corroborated | Medium | S3, S4 |

## Basic data

- Release / origin: Zoë Mode, developed within Kuju Entertainment,
  published by SEGA. The first North American PSP disc is the
  edition anchor.
- Mechanical family: `FAM-014`, world topology and perspective.
  The active representation changes route adjacency while the
  plates remain separate when returning to the world in depth.
- Primary sources:
  - **P1** [SEGA North American UMD manual](https://manuals.plus/m/e2e40f2d82a61f19fcf6f0ec6503c6517e5fca7aa07866174603a0d3df754792.pdf).
    The scan shows the disc code. The control spread and block
    descriptions separate view selection, L, traversal and
    projection-dependent collision.
  - **P2** [SEGA's original shipment announcement](https://www.webwire.com/ViewPressRel.asp?aId=37647),
    May 30, 2007 distribution statement and the flatten,
    traverse and restore loop.
  - **P3** [SEGA on the official PlayStation Blog](https://blog.playstation.com/2009/10/01/sega-classics-hit-psn-today-with-launch-of-pspgo/),
    explanation of the distinct orientation choice and
    crush, step and restore sequence. The announcement
    concerns the subsequent digital distribution.
- Secondary sources:
  - **S1** [GameFAQs PSP release data](https://gamefaqs.gamespot.com/psp/937957-crush/data),
    lists the May 29 North American retail edition and
    separates the later download.
  - **S2** [PSP-version tutorial recording](https://www.youtube.com/watch?v=pHa2oqk8p9A&t=306s).
    At 4:00–4:25 the camera lesson rotates around the separated slabs.
    At 5:11–5:17 the side-on attempt shows depth and the L prompt.
    At 5:23 the flattened slabs visibly meet and Danny is
    moving onto the far slab. At 5:30–5:37 he stands across
    the seam and the prompt requests another L press. By 5:45
    he has returned to 3D on the destination. At 5:52 the
    tutorial begins the next perspective exercise.
  - **S3** [Ars Technica's PSP launch review](https://arstechnica.com/gaming/2007/06/game-review-crush-psp/),
    confirms side flattening, stepping to a depth-separated
    section and restoring the world with Danny across the gap.
  - **S4** [GameSpot's May 2007 PSP review](https://www.gamespot.com/reviews/crush-review/1900-6172041/),
    documents that the game can reject uncrushing when
    the supporting platform does not exist in the 3D state.

## Mechanical decomposition

### Action Genes

- `ACT-008`: move Danny directly left or right in the crushed
  scene. Step onto the destination slab before restoring depth.
  Claims CRH-003, CRH-004.
- `ACT-1120`: set a discrete crush direction with the directional
  pad in 3D. Confirm it by pressing L. After moving in the
  flattened world, L asks to restore volume. Claims CRH-002–CRH-004.

### System Behaviour Genes

- `SYS-121`: the separate slabs become walkably adjacent in
  the accepted side projection while retaining separate
  positions in the restored world. Claims CRH-003, CRH-004.

### Constraint Genes

- `CON-981`: a connection valid in the flattened space does
  not make any position a safe or eligible 3D return. Finish
  on a slab that remains under Danny in 3D. The positive
  case is observed directly in the recording, and rejected
  return from projection-only support is documented separately.
  Claims CRH-004, CRH-005.

### Objective Genes

- `OBJ-026`: reach the far slab and recover ordinary movement
  with Danny on it. The scoped success is that landing rather
  than the tutorial's later completion or a marble quota.
  Claim CRH-004.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Danny stands on the near slab in 3D | Set the side direction used by the first crush prompt | The two slabs are still spatially separate and the crush direction is prepared | CRH-002 |
| The slabs align under the selected direction | Press L once | The separated slab edges meet in the active 2D floor | CRH-002, CRH-003 |
| The 2D seam is walkable | Walk across the seam onto the receiving slab | Danny stands on the destination, which has its own support in 3D | CRH-003, CRH-004 |
| Danny is on the receiving slab and the return prompt is shown | Press L again | Depth returns and Danny stays on the separate far slab | CRH-004 |
| A position in another setup has only projection-dependent support | Request uncrush at that position | Documented negative case: the game can refuse the return | CRH-005 |

## Strategic and experiential structure

Preparation changes what the next L press means. The camera
lets the player inspect candidate directions before any departure.
The side projection hides the depth offset and creates a walkable
route. Choosing a receiving surface that remains solid in 3D is
a different decision from finding a visible connection. The
illustrated successful return follows movement onto that receiving
surface.

## Replay and variation

Replay the first tutorial crush from the initial prompt. Compare
the ordinary gap to the seam with the displayed side view active.
Walk onto the receiver before restoring depth, then compare
Danny's new 3D location to the start. The following overhead
example requires a separate axis and is outside this unit.

## Adjacent systems and history

The full game introduces blocks that respond differently to the
same crush, as well as thoughts that can inhibit restoring depth.
This trace does not specify every denial condition or whether
an airborne uncrush is accepted in other configurations.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-1120 | Move the actor and commit a separately selected collapse or return |
| System Behaviour | SYS-121 | Make projection adjacency usable while depth is collapsed |
| Constraint | CON-981 | Use a position that admits return to the restored world |
| Objective | OBJ-026 | Reach and stand on the receiving slab |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `970` (`GAME-0001`–`GAME-0970`).
- Exact genome matches: none.
- Tied near matches: `GAME-0700` — Planet of Lana II: Children of the Leaf (`2 / 8 = 0.250000`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Planet of Lana II: Children of the Leaf (GAME-0700)](../m-r/planet-of-lana-ii.md) | ACT-008, OBJ-026 | Both use a temporary route to reach fixed footing under direct avatar control. Lana has Mui maintain a pressure plate so a plant ledge holds still for two jumps. Danny commits a side projection to join slab edges, crosses the seam and restores depth from the receiving slab. | Near, `0.250000`. |

## Taxonomy impact

- Add `ACT-1120` and `CON-981`. Reuse three existing genes.
  See [Taxonomy Change 707](../../../research/taxonomy-changes/TAXONOMY_CHANGE_707.md).
- No supported combination subset.

## Negative results

- Rotating the 3D view does not alone let Danny walk the seam.
- A successful side crush does not permanently move the slabs
  together in 3D.
- The recorded positive return does not demonstrate every
  refusal rule or the result of an L press during a fall.

## Delta summary

Use a side angle to collapse the depth gap, walk across the
connected projection to the second slab and recover 3D from
the destination's actual footing.

## New facts

- [Confirmed | Corroborated | High] Camera selection precedes
  the actual L command that activates the projected route (CRH-002, CRH-003).
- [Confirmed | Corroborated | High] Movement onto the receiving
  slab retains the changed position after uncrush (CRH-004).

## New genes

- [Observation | Corroborated | High] `ACT-1120`, prepare the
  projection direction and commit flattening with a separate input.
- [Observation | Corroborated | Medium] `CON-981`, projected
  support can fail a return to the restored 3D world.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_707`
  records two additions and three reuses.

## New questions

- Which support and clearance checks govern legal returns
  when Danny is airborne or traversing a hollow block?
