---
game_id: GAME-0861
slug: thief-ii-the-metal-age
game_title: "Thief II: The Metal Age"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-202
    - ACT-341
    - ACT-708
    - ACT-1037
  system:
    - SYS-373
    - SYS-797
    - SYS-1451
    - SYS-1452
    - SYS-2255
  constraint:
    - CON-077
    - CON-335
    - CON-794
  information:
    - INF-115
    - INF-316
    - INF-480
    - INF-498
  objective:
    - OBJ-420
  time: []
---

# Game: Thief II: The Metal Age — prepare Basso’s basement route

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The named room, guards, torch, call distance and characters are parameters.

## Analysis scope

- Version / ruleset: original English commercial Windows CD-ROM,
  2000, using the unpatched 1.07 rules for Running Interference,
  Normal. The original manual and an identified retail 1.07
  play account agree on the relevant rules. No native executable
  or disc bytes were examined. The visual comparison run confirms
  the displayed Normal objective contract and return, with its
  exact build unverified.
- Structured target: `PLAT-WINDOWS-PC`. The legal current Steam
  storefront is a separate access link. It does not identify the
  executable used as the original rules target.
- Entry: at the west door of the basement kitchen, with access
  to the earlier passage established. The player has a water
  arrow, blackjack and Birdcall. The other interference on
  Basso's documented route has already been cleared. The next
  chamber has a lit torch and the far passage a live archer.
- Primary decision loop: spend a water arrow to dim the doorway,
  check the guard and the Visibility Gem, then wait and choose
  when the passage can be cleared without killing. Find the
  captive's locked door, return near the waiting helper, signal
  and keep the exterior rendezvous until the pair arrives.
- Positive terminal: Basso responds, follows the route, unlocks
  Jenivere's door, and brings her back outside. The signal objective
  is separately credited. Both of them and Garrett must be outside
  with the no-killing objective still satisfied.
- Negative branch: darkness reduces visual exposure but can leave
  footsteps audible. The guard can become suspicious, search or
  pursue; seeing Garrett does not by itself settle the mission as
  failed. The no-kill condition remains mandatory. A signal from
  too far away can go unanswered, and a live guard can interrupt
  the helper. Exact signal radius and detection thresholds are
  outside the inspected evidence.
- Excluded: other rooms' clearance and equipment pickup steps,
  full loot and knockout quotas on other difficulties, optional
  wedding rings, 1.18 and community patches, door-noise bypasses,
  later missions and current digital executable equivalence.
- Direct-play status: no personal Windows run. Eidos's manual,
  written firsthand accounts and asynchronously extracted silent
  frames document the rules and selected visible outcomes. The
  exact recording build and adverse branches were not replayed.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| T2-001 | The commercial Windows rules originate in the Looking Glass and Eidos CD-ROM. Normal's three required objectives are the signal, joint escape and no killing. | Observation | Corroborated | High | P1 pp. 2–3, 10–11; P2; S1; W1 03:41 and 21:40. |
| T2-002 | A compatible water arrow extinguishes a torch. The Normal-compatible basement route puts out the torch through the kitchen's west door to prepare the far doorway. | Observation | Corroborated | High | P1 pp. 16–18, 22–23; S2 steps 7–9. |
| T2-003 | The Visibility Gem responds to current illumination and posture. Movement and floor material contribute separately to audible stimuli. Patrol direction and observation gate a quiet approach. | Observation | Corroborated | High | P1 pp. 16–19; S2 steps 2 and 7; W1 05:40–08:05. |
| T2-004 | Suspicious sound, visibility or evidence can prompt investigation or pursuit. An eligible unaware guard can be disabled nonlethally. That intervention does not itself breach the no-killing objective. | Observation | Corroborated | High | P1 pp. 18–21; S1; S2 steps 7–9; W1 Normal result. |
| T2-005 | Basso's plan marks the route and notes Jenivere's locked door. The Normal instructions separate signalling the ally from returning with both rescued actors. | Observation | Corroborated | High | P1 pp. 10–11, 14–15; S2 steps 8–9; W1 04:55 and 21:40. |
| T2-006 | A deliberate Birdcall near waiting Basso starts his autonomous route. A call outside the currently eligible proximity may go unanswered. An early eligible call can send him into unresolved hazards. | Observation | Corroborated | High | W1 21:40 signal credit; S1; S2 step 9; S3 signalling section; S4 Normal 1.07 observation. |
| T2-007 | Basso opens the locked room and brings Jenivere back. Releasing her is earlier than joint exit and mission success. Garrett may wait outside for their return. | Observation | Corroborated | High | S1; S2 step 9; S3 signalling section; W1 21:40–22:10. |

## Basic data

- Origin: Looking Glass Studios, Eidos Interactive, 2000.
- Platform: English commercial Windows CD-ROM and its
  unpatched 1.07 rules. Current storefront provides legal access.
- Families: `FAM-010` for an autonomously advancing patrol that
  changes the feasible approach, and `FAM-015` for preparing a
  route and assigning the release to a separate autonomous ally.
- P1: [Original Eidos Windows manual](https://images.wikia.com/thief/images/0/08/Thief_2_PC_manual.pdf#page=9),
  printed pp. 2–3 for CD setup, pp. 10–11 for objectives,
  pp. 14–15 for navigation and items, pp. 16–23 for perception,
  movement noise, blackjack and water arrows.
- P2: [Publisher storefront listing](https://store.steampowered.com/app/211740/Thief_II_The_Metal_Age/),
  confirming title, developer, publisher and 2000 release.
- S1: [IT-HE firsthand retail 1.07 account](https://www.it-he.org/theef2.php),
  opening identifies the Sold Out edition. Running Interference and
  Silent Running corroborate the close-range repeatable signal and
  no-kill boundary. Its later shortcut experiments are excluded.
- S2: [Brother Karras, Windows route](https://gamefaqs.gamespot.com/pc/192511-thief-ii-the-metal-age/faqs/22120),
  `mis01d` steps 7–9 document extinguishing the torch, waiting,
  clearing the route, identifying the correct door and signalling.
  The guide distinguishes 1.07-era and 1.18 loot, which is outside
  this packet.
- S3: [Radnorak, Windows route](https://gamefaqs.gamespot.com/pc/192511-thief-ii-the-metal-age/faqs/25682),
  `MissioN_01` documents using the signal from closer range if needed,
  Basso's lock operation and the ordinary return. Its full route
  is for a higher-difficulty loot goal.
- S4: [Speed Demos Archive firsthand mission notes](https://kb.speeddemosarchive.com/Thief_2/Game_Mechanics_and_Glitches#Running_Interference).
  The runner reports eligible immediate activation and a variable
  unaided rescue on Normal in 1.07. A fully cleared path is this
  route's prepared condition, not a verified hard signal gate.
- W1: [worldoflongplays, Windows mission footage](https://www.youtube.com/watch?v=jVTJiBacHx0&t=121s).
  Read frames from a Normal run. It shows separate goal states
  after the call, both actors coming outside and the result with
  no recorded killings. No precise original build attribution
  is made.

## Mechanical decomposition

### State and objects

The kitchen branch contains a lit torch in an adjoining room,
a farther door, and an archer patrolling beyond it. The route map
marks the destination and Basso's work. The visibility indicator
describes Garrett's current visual exposure. He can equip the
water arrow and blackjack, and carry a reusable Birdcall.
Basso and Jenivere remain separate autonomous actors.

### Actions and controls

Move Garrett directly. Use the appropriate water arrow on the
eligible flame, open the far door and observe the patrol. Crouch
to lower visibility. Wait for a viable opening and clear the
guard with the in-game nonlethal tool. Confirm Jenivere's door
on the route, return outside and use the equipped Birdcall near
Basso. Garrett can wait outside while Basso performs the rescue.

### Rules, constraints and timing

Changing illumination adjusts visual exposure in the local
geometry. Guard direction and intervening walls matter. Local
sound follows movement and floor material independently of the
visibility cue. Suspicion can grow into search or pursuit.
The nonlethal action requires an eligible nearby target. No
timer for the route was established. No killing is a mission
constraint, whereas remaining completely undetected is not a
listed requirement. Basso is free to start before the route is
clear if he can receive the signal, so safe preparation and
signal acceptance are separate.

### Information and objectives

Read the authored route map and compass for orientation, the
Visibility Gem for exposure, and the local view and spatial
sound for immediate guard state. The objective sheet separately
records the Birdcall and group extraction. The escort only
settles when the named pair has returned outside where Garrett
also is.

## Reproducible transitions

| Before | Action or read | Result and basis | Claim |
| --- | --- | --- | --- |
| Lit chamber off the west kitchen door | Use one water arrow on the torch | The flame goes out and the chamber is darker. Eidos manual and S2 step 7 document this response. | T2-002 |
| Darkened approach, far door shut and guard active | Open the door and wait before entering | There is time to act after the patrol turns. Light and direction govern visual exposure while movement can still be audible. | T2-003, T2-004 |
| Guard approaches and turns in the open passage | Use the eligible in-game nonlethal intervention | The ordinary route clears that local obstruction without violating the no-kill condition. Premature exposure can attract pursuit instead. | T2-004 |
| Locked captive room verified, route prepared | Return near Basso and use the Birdcall | The actor starts toward the room. W1 around 21:40 shows the signal ticked while joint extraction is still pending. | T2-005, T2-006 |
| Basso enters and the player can return outside | Allow Basso to release Jenivere and lead her back | At about 21:58 the pair is seen outside, followed by Mission Complete and Normal statistics recording no killings. | T2-007 |

## Strategic and experiential structure

Extinguishing the lamp offers a better base for watching the
doorway and timing the approach. It does not stop live patrols
or remove movement noise. Sight, sound, the guard's current
direction and known escape geometry all matter. The player
prepares the route once, then commits the signal and lets the
two actors traverse it.

## Replay and variation

On the original commercial Windows 1.07 rules, use Normal
and reproduce the kitchen preparation boundary. Observe the
gem before and after quenching the torch, and compare waiting
with the unprepared bright approach on a separate attempt.
Return near Basso after identifying Jenivere's door and
clearing the local passage. Check the signal entry on the
objective sheet and wait for both actors outside. Keep the
no-killing condition. Do not treat a specific call distance,
patrol period or alternate unsafe outcome as a known constant.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161`, `ACT-202`, `ACT-341`, `ACT-708`, `ACT-1037` | Direct movement, nonlethal tool, posture, doors, directed water shot and separate Birdcall. |
| System Behaviour | `SYS-373`, `SYS-797`, `SYS-1451`, `SYS-1452`, `SYS-2255` | Sensing escalation, local light pressure, flame extinction, movement sound, scripted release and return. |
| Constraint | `CON-077`, `CON-335`, `CON-794` | Visual occlusion, legal close intervention and no human killing. |
| Information | `INF-115`, `INF-316`, `INF-480`, `INF-498` | Local guard cues, gem, objectives and the authored map. |
| Objective | `OBJ-420` | Garrett, Basso and Jenivere at the exterior extraction. |
| Time | None | No separate deadline is evidenced for the selected route. |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `860` (`GAME-0001`–`GAME-0860`).
- Exact genome matches: none.
- Tied near matches: `GAME-0513` — Thief: The Dark Project (`16 / 46 = 0.347826`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0513` — Thief: The Dark Project | `ACT-008`, `ACT-161`, `ACT-202`, `ACT-341`, `ACT-708`, `CON-077`, `CON-335`, `CON-794`, `INF-115`, `INF-316`, `INF-480`, `INF-498`, `SYS-1451`, `SYS-1452`, `SYS-373`, `SYS-797` | Both adjust light, move through patrol perception and preserve no-kill eligibility. Lord Bafford's Manor requires Garrett to steal a named scepter and enough loot before leaving. Here he prepares a route for a separately signalled helper to free Jenivere, and all three must leave. | Near, `0.347826` |

## Taxonomy impact

Reuse sixteen rules for perception, action, conduct and information.
Isolate the reusable proximity signal, separate helper action and
joint extraction. See
[Taxonomy Change 600](../../../research/taxonomy-changes/TAXONOMY_CHANGE_600.md).

## Adjacent systems and history

The Normal mission does not require the Expert loot and nonlethal
count thresholds. The 1.18 patch changes other details, including
a coin available in the earlier rules. The story or authored map
does not establish permanent immunity for the helper. Unintended
door-noise bypasses are excluded.

## Delta summary

The chosen guard encounter establishes the conditions for a
different actor to traverse the route. Preparing the passage,
commissioning the rescue and completing a joint extraction are
three distinct states.

## New facts

- A darkened doorway remains subject to movement noise and guard state.
- The signal can be credited while both allies are still inside.
- No killing and joint exit are independent requirements on Normal.

## New genes

- `ACT-1037`, `SYS-2255` and `OBJ-420`.

## New combinations

- None. No verified proper subset matched.

## Taxonomy changes

- Three additions and sixteen reuses. Prior signatures remain unchanged.

## Negative results

- No native Windows run, measured radii or captured executable identity.
- The water arrow changes exposure rather than erasing all detection.
- No tested guarantee of rescue on an intact hostile route.

## Follow-up

On the identified retail binary, compare one prepared route and
one premature call with the same Normal start. Confirm which
objective changes before the pair crosses the exterior boundary.
