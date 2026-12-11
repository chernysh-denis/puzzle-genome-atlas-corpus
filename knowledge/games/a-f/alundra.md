---
game_id: GAME-0925
slug: alundra
game_title: "Alundra"
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-049
    - ACT-1083
  system:
    - SYS-2350
  constraint: []
  information:
    - INF-797
  objective: []
  time: []
---

# Game: Alundra — Wendell's Dream bridge crossing

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Cross between parallel wooden walkways to avoid the falling stone slabs.
If the route closes, return to the pressure switch to raise them and try again.

## Analysis scope

- Version / ruleset: original North American full retail PlayStation release,
  disc SLUS-00553, in English. The final wooden crossing in Wendell's Dream.
- Structured analysis target: `PLAT-PLAYSTATION`, original North American
  retail disc. Regional publication and catalogue identity are separate from
  the observed rules of the crossing.
- Primary decision loop: walk along one of the parallel paths, switch lanes at
  a connector and inspect the next segment. If a wrong lane drops the slabs,
  walk back to the pressure switch, restore the passage and vary the route.
- Entry and exit: start just after the eight slimes have been defeated and the
  reset switch has appeared. Stop upon reaching Wendell on the far side of
  the second bridge section, before the slime boss fight.
- Included: direct movement, two parallel paths joined by crosspieces, the
  two bridge sections, five ordered lane choices, the fall of the stone slabs
  on an incorrect choice, the return to the pressure switch and its reset.
- Excluded: the approach and combat that reveal the switch, optional items,
  the slime boss and its subdivisions, other dreams, later gear, damage
  and collision measurements, and any possible shortcut not established
  by the cited sources.
- Potential scoped modules: the earlier lever-controlled bridge route
  and the following slime encounter each support a separate analysis.
- Direct-play status: no independent play of the retail disc. The publisher
  manual establishes the controls and distinguishes blocking traps.
  Independent English-language walkthroughs agree on the normal route and
  reset. Exact collision geometry and possible shortcuts were not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| AL-001 | Matrix Software lists Alundra as an April 1997 PlayStation title. The North American commercial disc is SLUS-00553. | Confirmed | Corroborated | High | P1–P2 |
| AL-002 | Clearing the preceding slime group makes the reset switch available beside the wooden approach. Pairs of path segments can be reached by crossing between the walkways. | Observation | Corroborated | High | S1–S3 |
| AL-003 | The ordinary crossing takes upper, lower, upper, then lower along the whole second section. A wrong selection in the passage drops stone slabs and blocks the way. | Confirmed | Corroborated | High | S1–S3, P3 for blocking traps |
| AL-004 | Walking back and stepping on the separate approach switch raises the slabs again. The player walks the crossing again from the approach. The far side leads to Wendell and the next encounter. | Confirmed | Corroborated | High | S1–S3 |

## Basic data

- Release / origin: Matrix Software, original PlayStation game, first released
  in Japan in April 1997. Working Designs published the original North
  American retail disc analysed here.
- Mechanical family: `FAM-002`, hidden-state inference. The player learns
  which lane is legal at each position by testing the route and observing the
  resulting obstruction. `FAM-014`, world topology and perspective, also fits
  because the slabs remove usable paths and the pressure reset restores them.
- Primary sources:
  - **P1** [Matrix Software product record](https://www.matrixsoft.co.jp/products/1025/),
    identifies the first PlayStation release.
  - **P2** [North American disc and release records](https://gamefaqs.gamespot.com/ps/196598-alundra/data),
    edition and disc identifier.
  - **P3** [Working Designs PlayStation manual](https://www.gamesdatabase.org/Media/SYSTEM/Sony_Playstation/Manual/formated/Alundra_-_1998_-_Working_Designs.pdf),
    PlayStation controls, switches and the distinction between blocking traps
    and traps that inflict damage, especially the Traps section.
- Secondary sources:
  - **S1** [PhamtonPain walkthrough, DG02](https://gamefaqs.gamespot.com/ps/196598-alundra/faqs/38538),
    describes the reset panel, five pairs and the complete lane sequence.
  - **S2** [HLaPierre walkthrough, Dream Weaver](https://gamefaqs.gamespot.com/ps/196598-alundra/faqs/3691),
    describes changing paths at the first two crosspieces, continuing on
    the lower second bridge and stepping on the reset plate.
  - **S3** [Jeuxvideo chapter 3, Wendell's dream](https://www.jeuxvideo.com/wikis-soluce-astuces/solution-complete-chapitre-3/189913),
    corroborates the false route, reset and crossing in the European guide.
- Claim IDs: AL-001–AL-004.

## Mechanical decomposition

### Action Genes

- `ACT-049`: activate the reachable approach switch by stepping on it
  after the slabs fall. The selected state persists while walking away.
- `ACT-1083`: steer Alundra onto either of the parallel sections and
  use the intervening crosspiece to change which lane is entered next.
- Claim IDs: AL-002–AL-004.

### System Behaviour Genes

- `SYS-2350`: a wrong lane at a local check closes the way with falling
  slabs. The separate approach switch resets the lane trial and clears
  the obstruction.
- Claim IDs: AL-003–AL-004.

### Constraint Genes

- No independent constraint admitted. The lane order is part of the
  authored blocking rule. There is no separate carried clue in this scope.
- Claim IDs: AL-002–AL-004.

### Information Genes

- `INF-797`: the visible obstructions reveal that a tested continuation
  was rejected. Clear geometry at one check reveals nothing about the
  correct lane at a later check.
- Claim IDs: AL-002–AL-004.

### Objective Genes

- No independent objective gene. The unit ends at an ordinary local
  passage threshold, before the subsequent encounter resolves.
- Claim IDs: AL-003–AL-004.

### Time Genes

- None admitted. The sources establish choices by lane and order, without
  confirming a deadline for this crossing.
- Claim IDs: AL-002–AL-004.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The prior fight has ended and the entrance reset is available | Start on the upper path and cross to the lower path at the first connector | The next tested segment is clear on the lower path | AL-002–AL-003 |
| Alundra reached the next connector on the lower path | Cross back to the upper path and follow it to the intermediate ledge | The first section is traversable all the way to the ledge | AL-003 |
| A continuation is chosen on the wrong lane | Walk onto its trigger area | The stone slabs fall and obstruct passage | AL-003 |
| The slabs have blocked the forward route | Walk back and step on the pressure switch | The slabs lift and the crossing can be attempted again | AL-004 |
| Alundra is on the ledge at the start of the second section | Follow its lower path through both checks | Reach Wendell on the far side. The boss is the next unit | AL-003–AL-004 |

## Strategic and experiential structure

The connectors give the player a genuine movement choice between tested
segments. A mistake changes the geometry, so testing every continuation in
a single pass is impossible once the slabs close. On retry, the player can
reuse the known safe prefix and change only the first unresolved choice.
The approach switch makes this failure reversible while keeping the cost of
repeating part of the walk.

## Replay and variation

After the eight-slime room, take the upper path, cross to the lower path
at the first connector, and cross back to the upper at the second.
Follow the lower path all the way on the second bridge. On a separate
attempt test a wrong lane, confirm the slabs obstruct onward travel and
return to the plate. Repeat the safe path after the reset. Upper and lower
are screen-relative guide terms for the two paths, not compass controls.

## Adjacent systems and history

The Book of Elna and the earlier bridge levers establish the dream and
its approach. The preceding slime fight reveals the plate. The next
encounter starts after crossing and has its own behaviour. Both sit
outside this narrow traversal unit.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-049, ACT-1083 | Activate the local reset or walk across a connector to select the next lane |
| System Behaviour | SYS-2350 | Block the crossing after a wrong lane and restore it at the reset |
| Constraint | — | The order belongs to the blocking rule |
| Information | INF-797 | Read rejection from the new physical blockage |
| Objective | — | No independent objective gene |
| Time | — | No deadline established |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `924` (`GAME-0001`–`GAME-0924`).
- Exact genome matches: none.
- Tied near matches: `GAME-0302` — Captain Toad: Treasure Tracker (`1 / 9 = 0.111111`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Captain Toad: Treasure Tracker (GAME-0302)](../a-f/captain-toad-treasure-tracker.md) | ACT-049 | Both let the player activate a reachable switch to change traversable space. Captain Toad uses the switch to command the platform route. Alundra's plate restores a failed sequence trial, and walking through the wrong lane can close it again. | Near, `0.111111`. |

## Taxonomy impact

- Add `ACT-1083`, `SYS-2350` and `INF-797`. See
  [Taxonomy Change 662](../../../research/taxonomy-changes/TAXONOMY_CHANGE_662.md).
- Reuse `ACT-049` without changing its definition. No combination changes.

## Negative results

- `CON-657` requires an inspectable clue encoding the successful branches.
  The selected route is tested by walking it, and the published walkthrough
  is outside the game's information state.
- `ACT-127` selects a node whose visible category defines the next encounter.
  Alundra walks through physically connected sections and has no category
  selection prompt.
- `SYS-1437` opens a path by probing a marked floor plate with an equipped
  tool. Alundra's wrong lane creates a blockage and a different plate clears
  it from the approach.
- No verified combination is a proper subset of this genome.

## Delta summary

A walking path itself enters the answer to an ordered trial. A wrong choice
turns the system's feedback into a physical obstacle, and the player must
return to the approach to restore the trial.

## New facts

- [Confirmed | Corroborated | High] The bridge has two sections and a fixed
  normal crossing order. Wrong-lane and explicit-reset outcomes are distinct
  transitions (AL-002–AL-004).

## New genes

- [Observation | Corroborated | High] Three boundaries are admitted for
  embodied lane selection, reversible sequence blockage and its local feedback
  (AL-002–AL-004).

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_662` records the new
  boundaries and compared alternatives.

## New questions

- Does the exact fall location distinguish the rejected check after different
  mistakes, or only expose the first physical blockage?
- Can the first section be bypassed with ordinary jumps in any released build?

## Next recommended game

- [Hypothesis | Limited | Medium] The Artful Escape, Xbox Series X|S.
- Optimisation criterion: switch from a sequential spatial trial to a
  musical traversal with an explicitly bounded performance.
- Expected information gain: distinguish continuous movement, optional
  instrument input and a passage that validates a performance.
- Backlog impact: the next game remains second in the approved sequence.

## Why this game

- [Hypothesis | Limited | Medium] The crossing separates an embodied sequence
  trial from symbol entry and shows a recoverable failure expressed directly
  as changed traversal geometry.
