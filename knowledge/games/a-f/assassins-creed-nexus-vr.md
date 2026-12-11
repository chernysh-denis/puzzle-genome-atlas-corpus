---
game_id: GAME-0918
slug: assassins-creed-nexus-vr
game_title: Assassin’s Creed Nexus VR
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-202
    - ACT-1079
  system:
    - SYS-369
    - SYS-1431
  constraint:
    - CON-077
  information:
    - INF-792
  objective:
    - OBJ-448
  time:
    - TIM-003
---

# Game: Assassin’s Creed Nexus VR — The library crossing

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Open the way to the upper gallery with a tracked hand. Take the
floor passage and finish the lower library's stealth segment unseen.

## Analysis scope

- Version / ruleset: full Meta Quest 3 release of Assassin’s Creed Nexus VR,
  available from November 16, 2023. Ezio's first Venice memory, The
  Auditore Blade. Use the recorded smooth locomotion and tracked
  controller interactions.
- Structured analysis target: `PLAT-META-QUEST`, Meta Quest 3, the library
  segment of the base game's first historical memory.
- Primary decision loop: use the nearby door handle to enter the gallery,
  find the available drop to the lower floor, then lower the avatar
  and cross the occupied library toward the marked opening before
  any guard fully detects Ezio.
- Entry and exit: start at the closed door immediately outside the upper
  gallery. End beyond the opposite lower-library opening, at the
  checkpoint within the ongoing memory.
- Included: hand-positioned door handle, the open floor hatch to
  the lower antechamber, crouching and travel past physical cover,
  guards' sight and sound as risk, the local objective and failure
  feedback, and the save after the crossing.
- Excluded: outdoor entry to the palazzo, other comfort-mode
  alternatives, later environmental distraction and combat lessons,
  collecting side documents, finding the sword, the later courtyard
  and the memory's final exit.
- Potential scoped module: in a separate game segment, follow an
  authored thrown-prop distraction and check its stimulus and expiry.
- Direct-play status: no independent headset session. Compared muted
  frames of a Quest 3 launch recording, a second release-period
  walkthrough, the in-game tutorial and official control descriptions.
  Exact recorded build numbers and both players' comfort settings are
  unverified. The two sampled crossings succeed without showing a reset.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| ACN-001 | The full commercial game supports Quest 3. The opening Venice memory contains a separately credited lower-floor objective and a library stealth task. | Confirmed | Corroborated | High | P1–P3, W1 09:34–11:18, W2 08:26–08:45, S1 |
| ACN-002 | The upper door uses a reachable handle addressed by a controlled hand. The door opens while the player remains outside and allows entry to the gallery. The floor hatch is already open on the observed approach. Passing through it leads to the lower antechamber rather than directly past the guards. | Observation | Corroborated | High | P3, W1 09:36–09:52 and 10:44–11:09, W2 08:01–08:24 |
| ACN-003 | The route tutorial offers an explicit crouch button and physically lowering the player as alternatives. The low viewpoint persists during the recorded walk around the shelf and past the interior furniture. The capture cannot determine which crouch input the player used. | Observation | Corroborated | High | W1 11:11–11:25, W2 08:22–08:47, P3 |
| ACN-004 | The local lesson identifies sight and sound as detection channels. The recorded route uses solid shelving and door surrounds to interrupt exposed views while crossing a room occupied by live guards. The exact vision angles, sound thresholds and guard schedules were not measured. | Observation | Corroborated | High | P2, W1 11:12–11:26, W2 08:22–08:51 |
| ACN-005 | The tutorial requires crossing undetected and explicitly says that discovery restarts from the latest checkpoint in the memory. This is a documented condition. Neither admitted playthrough exercises the failed branch. | Confirmed | Corroborated | High | W1 11:12–11:22, W2 08:22–08:38, S1 |
| ACN-006 | At the crossing the objective marker and tutorial cues remain distinct from figures in the room. The avatar reaches the adjacent room without a detection interruption. W1 shows a save there while the memory continues. | Observation | Corroborated | High | W1 11:12–11:35, W2 08:25–09:02, S1 |

## Basic data

- Release / origin: Ubisoft Red Storm and Ubisoft, November 16, 2023.
- Platform: Meta Quest 3, distributed through the Quest Store.
- Mechanical family: `FAM-009`, change position and posture around
  the ongoing perception of nearby adversaries.
- Primary sources:
  - **P1** [Meta Quest Store product 5812519008825194](https://www.meta.com/experiences/assassins-creed-nexus-vr/5812519008825194/),
    release identity and supported headsets.
  - **P2** [Ubisoft game page](https://www.ubisoft.com/en-us/game/assassins-creed/nexus-vr),
    first-person movement and interactive stealth.
  - **P3** [Ubisoft accessibility interview and launch details](https://news.ubisoft.com/en-ca/article/631psH9E2m8W2jNvn9nROv/assassins-creed-nexus-vr-accessibility-spotlight),
    supported hardware, controller modes and physical reach.
  - **W1** [Assassin’s Creed Series Videos, Quest 3 first memory](https://www.youtube.com/watch?v=S9zm9hGEArY&t=574s),
    release-period capture with labeled hardware and English tutorial.
  - **W2** [Independent launch-period full walkthrough](https://www.youtube.com/watch?v=8nMEUh7z8fA&t=450s),
    corroborates the library layout and local tutorial. Headset model
    and capture build are not specified.
- Secondary source:
  - **S1** [The Auditore Blade memory transcript and objective list](https://assassinscreed.fandom.com/wiki/The_Auditore_Blade),
    separates the library route from later mandatory encounters.
- Claim IDs: ACN-001–ACN-006.

## Mechanical decomposition

### Action Genes

- `ACT-1079`: place a tracked hand at the indicated door handle and
  use the grip to operate it. The player then moves into the gallery.
- `ACT-202`: adopt the low posture separately from choosing where to
  move. The lesson offers a button and a physical crouch.
- Claim IDs: ACN-002–ACN-003.

### System Behaviour Genes

- `SYS-1431`: opening the door creates a passage to the gallery. The
  raised floor hatch then makes the lower antechamber reachable.
- `SYS-369`: full detection in this tutorial invokes the declared
  checkpoint reset. The observed successful traversals preserve
  progress and a later save.
- Claim IDs: ACN-002 and ACN-005–ACN-006.

### Constraint Genes

- `CON-077`: directed and occlusion-bounded perception governs the
  visual risk. The tutorial lists sound as a separate channel.
- Claim IDs: ACN-003–ACN-005.

### Information Genes

- `INF-792`: the authored tutorial anchors distinct handle, posture
  and detection guidance at the places where they apply. An objective
  marker advances from reaching the lower floor to the active route.
- Claim IDs: ACN-001–ACN-006.

### Objective Genes

- `OBJ-448`: reach the end of the designated guarded room without
  being fully detected during that crossing. The ongoing memory
  can continue from the checkpoint.
- Claim IDs: ACN-005–ACN-006.

### Time Genes

- `TIM-003`: navigation remains live while guards continue to move.
  Playing slowly and lowering the viewpoint do not make this a
  turn-based traversal.
- Claim IDs: ACN-003–ACN-006.

## Reproducible transitions

| Before | Input or event | Observed result | Claims |
| --- | --- | --- | --- |
| The upper-gallery door is closed and its handle is indicated | Address the handle with a tracked hand and grip | The door opens and the gallery is traversable | ACN-002 |
| The raised floor hatch exposes the lower approach | Move through the floor opening to the antechamber | Reach the lower floor. That objective is credited before crossing the library | ACN-001–ACN-002 |
| The lower library is occupied and the tutorial asks for an unseen crossing | Lower the avatar and move through the bookcases toward the marked passage | The low viewpoint and intervening cover separate the route from the nearby guards | ACN-003–ACN-005 |
| Ezio is still undetected near the far library opening | Cross into the adjoining space | The memory continues and a checkpoint save is shown | ACN-005–ACN-006 |
| A guard fully detects the avatar before the crossing is credited | Tutorial-defined failure condition | The last checkpoint is restored according to the prompt. This result was not triggered in the admitted captures | ACN-005 |

## Strategic and experiential structure

The door and floor hatch determine where the avatar can go. The
crouch changes what is exposed on the next part of the route. The
player controls travel continuously while the guards independently
move or look around. A point marker shows where to make progress.
The tutorial separately explains what counts as detection during that
progress. The lower floor credit, library crossing and eventual
completion of the whole memory are different events.

## Replay and variation

Start The Auditore Blade and walk to the upper-gallery door. Follow
the local handle prompt, reach the lower floor through the observed
hatch, and compare the low viewpoint on the route from the library
entrance to the facing passage. Witness the local save before advancing
to the next tutorial. The button and physical lowering are documented
alternatives. Full detection reset, exact sound levels and differences
among comfort presets were not reproduced here.

## Adjacent systems and history

The allowed crossing demonstrates noncombat entry and exit for one
room. The broader released game includes distractions, combat and
other ways of moving that may change guard responses or traversal.
The chosen evidence ends before those lessons. The earlier room and
subsequent palazzo are part of the same memory.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-202, ACT-1079 | Change posture and operate a reachable handle by tracked hand |
| System Behaviour | SYS-369, SYS-1431 | Restore the checkpoint after declared failure and open a passage |
| Constraint | CON-077 | Bound visual detection by facing and intervening cover |
| Information | INF-792 | Anchor local instructions to the relevant place and distinguish the current task |
| Objective | OBJ-448 | Complete the occupied room's undetected crossing |
| Time | TIM-003 | Move and adjust posture while the room remains live |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `917` (`GAME-0001`–`GAME-0917`).
- Exact genome matches: none.
- Tied near matches: `GAME-0339` — Metal Gear Solid (`4 / 21 = 0.190476`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Metal Gear Solid (GAME-0339)](../m-r/metal-gear-solid.md) | ACT-202, CON-077, SYS-369, TIM-003 | Both use a lower posture, directed perception and a checkpoint in live space. Metal Gear Solid's opening route exposes its guard and alert conditions through radar and has vent entry. Nexus VR uses a hand-operated door, a floor descent and a specifically undetected library crossing taught in world space. | Near, `0.190476`. |

## Taxonomy impact

Reuse five genes and add three. The spatial grip on the handle,
the placed tutorial and the route's undetected completion condition
capture distinct mechanics.

## Negative results

- `ACT-758` makes the tracked hands of one actor operate scenery while
  independently directing a different avatar. Here Ezio's hands and
  travel belong to the same controlled actor. `ACT-787` carries a loose item.
- `ACT-341` describes a generic contextual interaction. The observed
  title uses a placed hand and a handle grip for access.
- `INF-298` exposes evolving awareness as a directional alert.
  The new gene describes the spatial teaching and objective cues,
  without a claim about a complete live awareness meter.
- `OBJ-026` requires arrival at a reachable endpoint. Here discovery
  inside the room separately invalidates travel to that endpoint.
- No eligible combination covers the reviewed signature. The
  observed floor aperture was already open. Neither capture establishes
  an exact guard sensor threshold or that every guard is always visible.

## Delta summary

Hand interaction and the lowered body solve different portions of
one route. Arrival on the lower level precedes the stealth requirement.
The library exit preserves progress when the guard detection gate
stays clear.

## New facts

- [Observation | Corroborated | High] A reachable handle opens the
  gallery route, and a separate descent reaches the lower floor
  (ACN-002–ACN-003).
- [Confirmed | Corroborated | High] The game teaches two crouch inputs and
  explicitly distinguishes avoiding detection from simply reaching the exit
  (ACN-003–ACN-006).

## New genes

- [Observation | Corroborated | High] ACT-1079, INF-792 and OBJ-448.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Taxonomy Change 656](../../../research/taxonomy-changes/TAXONOMY_CHANGE_656.md).

## New questions

- Does a deliberate discovery near the exit restore exactly the same
  guard positions and posture state as first entering the lower library?
- How visibly does the waypoint react when the player selects an
  alternate permitted locomotion mode before the same crossing?

## Next recommended game

- [Hypothesis | Limited | Medium] Klonoa: Door to Phantomile, original
  Japanese PlayStation release.
- Optimisation criterion: capture and release a local enemy to reach
  one required passage.
- Expected information gain: separate treating an enemy as a held
  object from spending it to change traversal reach.
- Backlog impact: continue Selection 086 in its approved order.

## Why this game

- [Hypothesis | Limited | Medium] A complete room in the first memory
  isolates hand-operated access, body posture and detection while the
  rest of the campaign's combat systems stay outside the comparison.
