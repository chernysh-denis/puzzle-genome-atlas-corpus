---
game_id: GAME-0875
slug: arranger-a-role-puzzling-adventure
game_title: "Arranger: A Role-Puzzling Adventure"
analysis_status: reviewed
reviewed: 2026-12-05
combination_ids: []
gene_ids:
  action:
    - ACT-1046
  system:
    - SYS-061
    - SYS-2278
  constraint:
    - CON-011
  information:
    - INF-179
  objective:
    - OBJ-026
  time:
    - TIM-002
---

# Game: Arranger: A Role-Puzzling Adventure — Mayor's foyer plate

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The object enters from outside and holds the route open once Jemma
moves away. The first foyer crossing is the completion boundary.

## Analysis scope

- Version / ruleset: the July 2024 commercial iPhone release distributed
  with a Netflix membership through the App Store, Apple app 6450325217,
  English selection, target `PLAT-IOS`. Furniture & Mattress developed
  it. The App Store lists both versions 1.0.7 and 1.0.9 on July 25, 2024.
  The recording does not identify which of these builds it runs.
- Packet: start on the exterior tiles at the entrance to the Mayor's
  house, with the movable flowerpots nearby. Include inspection of the
  foyer plate, the return outside, one pot delivered through the
  doorway, and the upper corridor crossing. End on the first controllable
  tile in the adjoining room.
- Primary decision loop: read the current floor and object positions,
  choose one orthogonal step, then read where the coupled line and
  loose object settle. Reposition on perpendicular lines when needed.
  Align a prop with the entrance, follow its shift into the foyer,
  then place it on the fixed plate and route Jemma around it to the exit.
- Success: the plate retains an eligible occupant while Jemma
  traverses the restored upper floor and enters the next room.
  Standing on the plate alone opens the route only while occupied.
- Included: coupled row and column movements, one-cell alignment,
  separate fixed and movable parts, the linked room seam, pressure
  occupancy, the restored floor and self-paced progression.
- Excluded: the rest of the Mayor's house, dialogue with the Mayor,
  whether any specific later quest can be bypassed, combat, time and
  step-counter overlays, assist-based skips, persistence after reload,
  other platform variants and the separate paid App Store app.
- Direct-play status: no personal iPhone session. Reviewed the App
  Store history, Netflix's device and subscription information and
  the developer's mechanic description. Inspected release-era
  mobile frames and a supporting non-mobile trace in the background
  without audio. The exact capture device, App Store build and swipe
  stream were not independently verified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| ARR-001 | The target is the 2024 Arranger NETFLIX iPhone title, Apple app 6450325217, with English available through a Netflix membership. | Confirmed | Direct | High | P1 App Store listing and version history; P2. |
| ARR-002 | One orthogonal avatar step addresses its current row or column and shifts eligible aligned contents by one cell. Fixed fixtures such as the pressure plate stay in place. | Observation | Corroborated | High | P1, P3; W1 14:18–14:21 shows vertical alignment and then the coupled left step. |
| ARR-003 | Jemma alone can light the plate and restore the missing part of the upper path. On leaving the plate, the path closes again while no other body occupies it. | Observation | Corroborated | High | W1 13:38–13:49, including occupied and vacated views; G1 corroborates the need for a continuing occupant. |
| ARR-004 | When aligned with the foyer entrance, a loose flowerpot travels from the street onto the interior floor via successive shifts, without pickup. | Observation | Corroborated | High | W1 14:10–14:19; G1 describes moving an exterior prop through this threshold; P3 confirms the grid rather than an item inventory. |
| ARR-005 | With the pot one cell to the right of the plate and Jemma one cell farther right, the leftward shift moves the pot onto the plate. Its lit border and continuous upper floor remain after Jemma leaves that line. | Observation | Corroborated | High | W1 14:19–14:25; G1; W2 corroborates the same foyer approach. |
| ARR-006 | A separate step sequence takes Jemma up the right-hand corridor and into the adjoining room while the pot stays on the plate. There is no deadline shown for the foyer shifts. | Observation | Corroborated | High | W1 14:22–14:28; W2 10:10–10:32 for subsequent room entry; P3 describes the puzzle structure. |

## Basic data

- P1: [Arranger NETFLIX on the US App Store](https://apps.apple.com/us/app/arranger-netflix/id6450325217).
  Its version history lists July 25, 2024 for 1.0.7 and 1.0.9. Its
  English listing identifies iPhone, Netflix membership and the
  interconnected grid.
- P2: [Netflix game support](https://help.netflix.com/en/node/134271).
  Confirms the iPhone distribution and Furniture & Mattress credit.
- P3: [Co-founder Nick Suttner's description of the grid](https://blog.playstation.com/2024/02/21/arranger-a-role-puzzling-adventure-revealed-for-ps5/).
  Describes movement-coupled rows, columns and eligible looping edges,
  with world items handled in place. Its platform announcement is
  cross-edition design evidence. It does not identify the mobile build.
- W1: [App Unwrapper's release-era mobile trace](https://www.youtube.com/watch?v=Kuy2XXV3EwI&t=815s).
  The exact upload gives both mobile systems in its title. The touch
  interface and iOS-style home indicator are visible. From about
  13:35–13:59 Jemma tests the empty foyer. At 14:05–14:19 she brings
  in the pot. Around 14:20 the aligned push settles. At about 14:24
  she ascends, and around 14:26 the next room is visible.
- W2: [GuyLinkBrush Gaming's release-era supporting trace](https://www.youtube.com/watch?v=tpRRhOFFoSM&t=600s).
  Around 10:10–10:32 it supplies the outside location and later
  adjoining-room geometry. Its controller labels distinguish it from
  the touch input witness.
- G1: [Jenni Lada's firsthand Mayor-room account](https://www.siliconera.com/REVIEW-ARRANGER-MAKES-YOU-CONSIDER-EVERY-ACTION/).
  Identifies the purpose of moving suitable street props across this
  threshold. The account allows alternatives to the recorded pot.
- Family: `FAM-003`. Local shifts change an arrangement until a
  particular occupancy makes a traversable route available.

## Mechanical decomposition

### Action Genes

- `ACT-1046` — Choose an orthogonal step by repositioning Jemma. The
  row or column through her addresses eligible props and advances
  them with her. The final leftward step moves both Jemma and the
  aligned pot. ARR-002, ARR-004–ARR-005.
- Candidate genes: independent line selection and a separate
  pickup or placement command are absent from this sequence.

### System Behaviour Genes

- `SYS-2278` — Preserve the movable prop across the linked exterior
  and interior seam. Its arrival creates a new reachable position
  for the same world object, with no pickup or equip stage. ARR-004.
- `SYS-061` — Occupation by Jemma or a suitable prop actuates the
  fixed plate and supplies the missing corridor cell. Vacating the
  plate without a replacement closes the gap again. ARR-003–ARR-006.
- Resolution order: step, coupled object shift, occupancy on the
  fixed fixture, linked floor availability, then a separate
  traversal action. No engine update order is inferred beyond the
  visible before and after states. ARR-002–ARR-006.

### Constraint Genes

- `CON-011` — Jemma and loose objects settle in separate cells.
  Fixed obstacles and non-traversable gaps restrict moves. The
  fixed plate is part of the floor, so a loose object can share its
  location as occupant while the fixture remains. ARR-002–ARR-005.
- Scarce space: usable alignment from the doorway into the room,
  and an approach to the right corridor that leaves the pot alone.

### Information Genes

- `INF-179` — The current room view exposes the shifting object,
  fixed plate, lit border and corridor gap or continuous floor.
  The player can check the arrangement before choosing the next
  shift. ARR-003–ARR-006.
- No future route preview or automatic target solution is assumed.

### Objective Genes

- `OBJ-026` — Reach the adjoining room through the opened corridor.
  Delivering the flowerpot activates the required link. Jemma must
  still move through the opening to reach the bounded exit.
  ARR-005–ARR-006.

### Time Genes

- `TIM-002` — The held arrangement gives time to plan the next
  orthogonal step. No visible countdown compels an action.
  ARR-002 and ARR-006.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| First foyer plate empty and an upper gap interrupting the corridor | Step Jemma onto the plate, then step off again | The gap fills while she stands on it and reappears when she leaves it empty. | ARR-003 |
| Outside the foyer with an eligible flowerpot | Align the pot one cell at a time and shift across the entrance | The pot appears on the interior floor and remains available for further shifts. | ARR-004 |
| Inside, plate fixed at the leftmost cell of the top row | Align pot one cell to the right of the plate. Place Jemma immediately to the right of the pot. | Plate, pot and Jemma occupy that left-to-right order, with one gap still in the corridor. | ARR-002 and ARR-005 |
| Plate, pot and Jemma aligned left to right | Step left once | The pot moves onto the plate and Jemma moves into the pot's former cell. The plate lights and the upper floor connects. | ARR-005 |
| Pot settled on plate, upper-right route available | Route Jemma to the right-hand corridor while preserving plate occupancy | The pot stays over the plate as Jemma walks into the next room. | ARR-006 |

## Strategic and experiential structure

Walking toward a goal can also change its supporting arrangement.
The flowerpot solves the timing conflict at the entrance: Jemma
cannot occupy the plate and cross the separated corridor in the
same local position, but the movable prop can continue pressing it.
Planning begins outside the room because the needed support is
on the connected street grid.

## Replay and variation

W1 exercises the opening first with Jemma and then with a flowerpot.
G1 describes suitable alternative props, so the recorded flowerpot
is a representative occupant instead of a named key consumed by
the plate. The scope does not establish the eligibility of every
possible prop or persistence of the open path after a save and reload.

## Adjacent systems and history

P3 confirms that eligible edges in this game's broader grid can
loop occupants to the opposite side. The selected crossing is
an interior link held by occupancy, with sufficient direct evidence
from the observed alignment and final crossing. No general
wall-wrap predicate or later movement variant is inferred from it.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-1046` | Current avatar row or column and one-cell shift |
| System Behaviour | `SYS-061`, `SYS-2278` | Pressure occupancy, linked floor and doorway transfer |
| Constraint | `CON-011` | Fixed obstacles and exclusive loose occupants |
| Information | `INF-179` | Room positions, plate indication and visible route |
| Objective | `OBJ-026` | Upper corridor and entry into the adjoining room |
| Time | `TIM-002` | Self-paced step commitment |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `874` (`GAME-0001`–`GAME-0874`).
- Exact genome matches: none.
- Tied near matches: `GAME-0741` — Isles of Sea and Sky (`3 / 12 = 0.250000`).
- Supported combination subsets: none.
- Scan date: 2026-12-05.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0741` — Isles of Sea and Sky | `INF-179`, `OBJ-026`, `TIM-002` | Both open a visible route for a separate step-controlled crossing. Isles of Sea and Sky puts a block in a pit as footing and triggers an obstruction removal at a separate switch. Arranger shifts the aligned line to bring an exterior pot into the foyer and leaves it holding the same reversible plate that restores the path. | Near, `0.250000` |

## Taxonomy impact

[Taxonomy Change 614](../../../research/taxonomy-changes/TAXONOMY_CHANGE_614.md)
adds the avatar-addressed shift and the cross-threshold object
movement. The other five genes transfer without changed definitions.

## Delta summary

The useful change is leaving a displaced object on the target,
freeing the avatar to use the route supplied by its occupied state.

## New facts

- ARR-003 identifies the failed solo crossing setup after release.
- ARR-004 shows that a prop already on the outdoor grid becomes an
  indoor loose object without inventory mediation.
- ARR-005–ARR-006 separate the lit plate from the later room-entry
  result and fix a witnessed before and after sequence.

## New genes

- `ACT-1046`, `SYS-2278`.

## New combinations

- None. No verified proper subset matches this packet.

## Taxonomy changes

- Two additions and five reuses. See
  [Taxonomy Change 614](../../../research/taxonomy-changes/TAXONOMY_CHANGE_614.md).

## Negative results

- Standing briefly on the plate does not latch the corridor open.
- No claim that the flowerpot is the only eligible prop or that
  arbitrary thresholds can shift props.
- No exact platform input polling, save persistence or universal
  shortcut rules inferred.

## Follow-up

Compare the flowerpot with one of the alternative props reported
by G1. Separately test whether reversing the pot's final shift
after crossing changes the same corridor on a return visit.

## Next recommended game

`GAME-0876` — Metal Arms: Glitch in the System, North American
Xbox release. Trace one supported control takeover and robot action.
