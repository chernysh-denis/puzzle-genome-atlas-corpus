---
game_id: GAME-0893
slug: puzzling-places
game_title: Puzzling Places
analysis_status: reviewed
reviewed: 2026-12-06
combination_ids: []
gene_ids:
  action:
    - ACT-787
    - ACT-937
    - ACT-985
  system:
    - SYS-1918
    - SYS-2301
  constraint:
    - CON-958
  information:
    - INF-001
    - INF-769
  objective:
    - OBJ-004
  time:
    - TIM-002
---

# Game: Puzzling Places — Geghard Monastery in 25 pieces

Use the canonical [vocabulary, genome signature and comparison
rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary). Parameters describe
gene instances.

## Analysis scope

- Version / ruleset: English commercial PlayStation 5 digital edition
  supporting PlayStation VR2, released February 22, 2023. Sony's US
  product identifier is `PPSA14219`. The PS VR2 headset and Sense
  controllers are required. The exact executable revision and region
  of the principal recording are unverified.
- Structured analysis target: PLAT-PLAYSTATION-5. The scope is the standard
  solo, 25-piece Geghard Monastery in the Armenia collection with reference
  images visible.
- Primary decision loop: inspect the cut surfaces and the reference views,
  pull a promising loose fragment into reach and turn it. Bring compatible
  faces into their relative positions and orientations, then retain each
  successful group as material for the next join. The last valid join
  triggers the completion effect and leaves the miniature available to inspect.
- Entry and exit: enter the selected 25-piece puzzle with the pieces on the
  shelf and no joins. End after the final join, inspection of the intact
  model and the manually reopened library.
- Included: shelf acquisition, direct holding and release in free space,
  rotation, fixed relative joins, retained groups, reference views, the
  observed completion effect and continued inspection of the solved model.
- Excluded: other piece counts and the grouped Simple settings, multiplayer,
  other platforms and later modes, tool-specific hiding and sorting,
  save/reload guarantees, headset calibration, eye-tracking internals,
  tactile and audio triggers, and inferred positional tolerances.
- Potential scoped modules: verify a separate interior-view tool workflow or
  the retention of specific fragments after saving and reopening.
- Direct-play status: no independent PS VR2 session. Reviewed frames from
  the credited retail PS VR2 run in the background without audio and
  corroborated the mechanics with first-party material and PS VR2 reviews.
  Controller action labels, felt haptics and audio timing were not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| PPL-001 | Realities.io's commercial PS VR2 edition launched in February 2023. The Armenia collection includes Geghard Monastery. The ordinary 25-piece instance is opened in a PS VR2 recording made with a developer-supplied commercial game key. | Confirmed | Corroborated | High | P1, P2, P3, W1 03:33, S1 |
| PPL-002 | Loose 3D pieces are displayed on shelf grids and can be pulled forward. The player translates and turns loose pieces and later a joined portion in the workspace, holding pieces independently. Released pieces can remain separate. | Observation | Corroborated | High | W1 03:33–05:08, P4, S2 |
| PPL-003 | The workspace supplies fixed reference images of the completed model, with exterior and interior views. A player can inspect them alongside the exposed geometry of fragments and clusters. The references remain distinct from the movable pieces. | Observation | Corroborated | High | W1 03:42–03:54, 05:15 and 14:01–14:12, S1 |
| PPL-004 | An early approach around 04:50 leaves the two parts separate. A later alignment of matching fragments around 04:58 yields a joined arched section that remains attached as it is moved. Free positioning of a cluster does not change its internal adjacency. | Observation | Corroborated | High | W1 04:48–05:05, S2 |
| PPL-005 | The remaining fragment is aligned to the assembled diorama around 14:12. A burst and a colour transition follow around 14:13–14:16. The completed model remains in the scene and can be turned or examined before the player reopens the library. | Observation | Corroborated | High | W1 14:04–15:10, P4, S1 |

## Basic data

- Developer and publisher: Realities.io.
- Analysis target: `PLAT-PLAYSTATION-5` with the PS VR2 headset and
  PS VR2 Sense controllers.
- Mechanical family: `FAM-006`, spatial assembly and packing. The fixed
  configuration emerges from compatible relative joins in free space.
- Primary sources checked December 6, 2026:
  - **P1:** [Realities.io's commercial PS VR2 launch announcement](https://puzzlingplaces.ghost.io/psvr2/).
    Establishes February 22, 2023 and distinguishes the commercial
    version from the trial.
  - **P2:** [Commercial PS5 product on PlayStation Store](https://store.playstation.com/en-us/product/UP6978-PPSA14219_00-0930814246230118).
    Establishes headset and controller requirements, the Armenia collection
    and the 25-piece setting. The launch announcement determines the
    version date.
  - **P3:** [Realities.io's Armenia pack announcement](https://medium.com/puzzling-places/launch-puzzles-reveal-week-2-armenia-pack-81c43038adc4).
    Identifies the Geghard model. Written for the original release, this
    establishes model provenance; the PS VR2 product and W1 establish
    the analysed edition.
  - **P4:** [Realities.io's product description](https://www.realities.io/puzzlingplaces)
    and [PlayStation’s PS VR2 launch footage](https://www.youtube.com/watch?v=gmuGRIHfmRQ).
    Identify the spatial pull, 3D scanned fragments and progressive
    presentation. The exact puzzle-specific transitions come from W1.
- Main witness:
  - **W1:** [Myles Dyer, commercial PS VR2 gameplay](https://www.youtube.com/watch?v=M20DIPYj7UU&t=213s).
    The public description names the base puzzle and counts its 25 pieces.
    The author identifies the supplied game key. The complete sequence
    runs from 03:33 until the library and tutorial section at 15:10.
    Inspect the approach of separate fragments around 04:50, the retained
    arch segment near 04:59, the last join near 14:12 and the intact
    model from 14:16 onward.
- Corroborating PS VR2 sources:
  - **S1:** [Virtual Grip's launch-period PS VR2 review](https://virtual-grip.com/puzzling-places-review/),
    records piece counts, reference images and completion in the headset.
  - **S2:** [PlayStation Universe's PS VR2 controls account](https://www.psu.com/reviews/puzzling-places-review-psvr2),
    corroborates directly turning a held piece and judging alignment against
    another in three dimensions.
- Claim IDs: PPL-001–PPL-005.

## Mechanical decomposition

### Action Genes

- ACT-787: hold individual loose fragments in independently controlled
  tracked hands, move and turn them, and release one in the workspace
  or near the candidate connection (PPL-002, PPL-004).
- ACT-937: turn an assembled portion and later the whole completed model
  to reveal a different face while retaining each joined piece’s transform
  relative to the others (PPL-004, PPL-005).
- ACT-985: aim at a piece on the shelf, pull it toward the working area
  and move it while it is available for inspection and a later attempted
  join. The shelf pull is distinct from gripping a piece already close
  at hand (PPL-002).

### System Behaviour Genes

- SYS-1918: compatible edge neighbours become a single movable group.
  This instance uses three-dimensional cut surfaces and preserves their
  relative pose when the player moves the group (PPL-004).
- SYS-2301: the last accepted join starts a distinct visual finale, then
  leaves the solved diorama present and still available for inspection
  before an explicit return to the library (PPL-005).

### Constraint Genes

- CON-958: compatible pieces must be authentic neighbours in the target
  and presented with their matching relative position and orientation in
  three dimensions. A near placement in space does not by itself attach
  a nonmatching pair (PPL-004).

### Information Genes

- INF-001: inspect the visible fragment surfaces and their shape, looking
  at the opposite side by turning the held piece or assembly. The same
  information remains available during deliberation (PPL-002, PPL-004).
- INF-769: separate reference views show the intact place, including the
  exterior and interior, while the loose and joined parts remain available
  for direct spatial comparison (PPL-003).

### Objective Genes

- OBJ-004: reconstruct the specified model out of all 25 fragments.
  The last legal connection completes the model and triggers the finale
  (PPL-001, PPL-005).

### Time Genes

- TIM-002: reconsider a possible seam, release a candidate and choose
  another piece without a countdown or autonomous change to the set
  of accepted joins. The scoped visual effects do not set an attempt
  deadline (PPL-002, PPL-004).

## Reproducible transitions

| Before | Action | Resolved state | Evidence |
| --- | --- | --- | --- |
| Geghard Monastery open with the separate 25-piece set | Examine the reference images and pull one shelf fragment | The object enters reachable workspace and can be inspected from other angles | PPL-001–PPL-003 |
| Two plausible pieces are near one another in the workspace | Test their fit and reorient or release them | The mismatched pose leaves the fragments separate | PPL-004 |
| Two compatible cut faces meet in their relative pose | Settle the join and move the new arched section | The pieces remain assembled as a group, with unfitted pieces elsewhere | PPL-004 |
| One loose fragment remains beside the near-complete diorama | Bring the final piece into its legal pose | The completed model remains present, and particles and a colour change mark the solve | PPL-005 |
| The scene still contains the completed miniature | Turn and inspect it, then reopen the library | The assembled model is available until the player leaves the puzzle | PPL-005 |

## Strategic and experiential structure

A small architectural feature can suggest a neighbourhood without
identifying the orientation of its cut surface. The reference views
establish which surfaces belong inside and outside. Temporary
experimentation with the angle costs no joined progress; each accepted
cluster gives the player a larger anchored shape to compare with the
remaining pieces.

## Replay and variation

The evidence supports freely moving and rotating the assembly and
working on different portions in parallel within the same attempt.
A poor candidate can be set aside. The observed route demonstrates one
possible order of joins. Other piece-count layouts and Simple
groups change the task and are outside this record.

## Adjacent systems and history

[Wilmot Works It Out](../s-z/wilmot-works-it-out.md) likewise uses fixed
relative adjacency and lets the player move accepted groups. The diorama
uses the relative pose of spatial fragments and shows the intact place in
separate reference views. Wilmot's image tiles join in a plane.

## Normalised genome

- Action: ACT-787, ACT-937, ACT-985.
- System Behaviour: SYS-1918, SYS-2301.
- Constraint: CON-958.
- Information: INF-001, INF-769.
- Objective: OBJ-004.
- Time: TIM-002.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `892` (`GAME-0001`–`GAME-0892`).
- Exact genome matches: none.
- Tied near matches: `GAME-0721` — The Shape of Things (`3 / 13 = 0.230769`).
- Supported combination subsets: none.
- Scan date: 2026-12-06.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [The Shape of Things (GAME-0721)](../s-z/the-shape-of-things.md) | ACT-937, INF-001, OBJ-004 | Both allow an object to be turned for inspection and require its coherent configuration. The Shape of Things adjusts already retained bands using assigned transforms and resolves tested objects into coins and a successor. Geghard begins as free fragments. Spatial joins form movable groups, and the completed place stays available to examine. | Near, `0.230769`. |

## Taxonomy impact

Seven genes reused and three new. The additions distinguish three-dimensional
seam eligibility, an intact multi-view reference and a completion that
keeps the solution manipulable. The attached group reuses an existing
persistent-edge-bond rule.

## Negative results

- Proximity or similar stone appearance alone leaves mismatched fragments apart.
- Reference pictures guide inspection. They are neither part of the piece set
  nor slots needed to complete the puzzle.
- An accepted intermediate join preserves the group without triggering the
  finale.
- The room and the solved assembly remain present after completion. A return
  to the library is a separate action.
- This sequence does not establish repeated-play persistence, the exact
  transform threshold, platform equivalence, audio timing or haptics.

## Delta summary

A 25-piece architectural reconstruction joins correctly posed 3D parts
into movable groups. The last valid join marks completion but still allows
inspection of the complete interior and exterior.

## New facts

Separate photographs show exterior and interior portions of the completed
place. A formed group retains its relative geometry when turned. The final
join changes the scene's presentation and the assembled place can stay in play
until the player returns to the library.

## New genes

- SYS-2301 — Signal a finished spatial assembly and leave it inspectable.
- CON-958 — Require authored spatial neighbours in their compatible relative pose.
- INF-769 — Show separate completed-model views beside the loose spatial fragments.

## New combinations

None. The scan found no supported proper subset.

## Taxonomy changes

[Taxonomy Change 631](../../../research/taxonomy-changes/TAXONOMY_CHANGE_631.md)
records the 3D join, reference image and completion boundaries.

## Follow-up

Check sorting and partial-save restoration as a separate window with a declared
PS VR2 version if they become relevant.

## Next recommended game

`GAME-0894` — Ogre Battle 64: Person of Lordly Caliber, original Japanese Nintendo 64 release.
