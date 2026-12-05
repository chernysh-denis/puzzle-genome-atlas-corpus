---
game_id: GAME-0827
slug: a-fishermans-tale
game_title: A Fisherman's Tale
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-787
  system:
    - SYS-127
    - SYS-128
    - SYS-1431
    - SYS-2198
  constraint:
    - CON-934
  information:
    - INF-046
  objective:
    - OBJ-022
  time: []
---

# Game: A Fisherman's Tale

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: the English commercial standalone release for
  the original Oculus Quest, announced November 27, 2019. Quest app
  ID 2299967930057156. The launch-period recording is explicitly
  attributed to Oculus Quest. Its installed build and controller
  settings are unverified. The current store listing identifies the
  product and does not establish exact parity with the launch build.
- Structured target: PLAT-META-QUEST, the existing platform family.
  Use the original Oculus Quest edition with tracked controllers.
- Entry: Chapter I, The Fearful One, after the anchor is moved, the
  model is open and the crab has received the required life ring and
  hat. Start at the shelf when the crab's shell can be taken. The
  ordinary cabin door is still locked.
- Primary decision loop: grasp the shell containing the small key.
  Carry it across the edge into the exposed miniature cabin and
  release it where the surrounding counterpart will be accessible.
  Use the matching geometry to locate the larger shell beside the
  model table. Grab the now usable key inside it and insert it into
  the ordinary door lock.
- Exit: the ordinary door swings open with the key in its lock.
  Approach the exposed passage until the chapter handover begins.
  Stop before the next interactive cabin. The fade obscures the
  exact crossing frame.
- Included: the reachable shell and key, controller-mediated grab,
  release and insertion, simultaneous room scales, the shell moving
  across the model boundary with its content, visible lock release
  and the departure through the opened route.
- Excluded: providing the ring and hat, clearing boards and anchor,
  alternate key routes and nonmatching lock tests, later pipe and
  boat puzzles, trophies, configurable locomotion comparisons, PC
  and PlayStation editions and the sequel.
- Potential scoped modules: route clearance by moving the small
  anchor, shrinking a carried hat and the later mix of unequal
  pipe pieces.
- Direct-play status: no owned headset session, installed build
  or controller trace. The launch-period Quest capture was reviewed
  in silent background frames. Creator and publisher sources establish
  the recursive scene and product identity. Pre-Quest first-hand
  accounts corroborate the linked shell and key at a rule level.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `AF-001` | Meta announced the commercial standalone debut on Oculus Quest on November 27, 2019. The Quest application is 2299967930057156. | Observation | Corroborated | High | P1, P2, P3. The installed build in W1 is unverified. |
| `AF-002` | The model and the occupied cabin show corresponding geometry across adjacent scales. The player can reach into the exposed model without switching bodies. | Observation | Corroborated | High | P1 developer interview, P3, W1 14:03–14:10. |
| `AF-003` | The shelf shell becomes available to grasp after the crab exchange. The player carries it into the tabletop model and releases it. A larger corresponding shell appears near the ordinary cabin's table. | Observation | Corroborated | High | W1 13:47–14:13, S1 chapter 1. Placing a shell directly into the model is shown. |
| `AF-004` | A separate, usable key is taken from the enlarged shell. The smaller key's failure to match the ordinary lock is described by a first-hand account of the earlier release. | Observation | Corroborated | Medium | W1 14:13–14:19, S1, S2. W1 demonstrates acceptance at the enlarged scale and does not isolate a failed Quest insertion. |
| `AF-005` | The key seats in the ordinary lock and the door opens. The player subsequently approaches the passage and the chapter handover begins. | Observation | Corroborated | High | W1 14:19–14:38 and around 15:16, S1 chapter 1. The fade obscures the exact crossing frame. |

## Basic data

- Origin: InnerspaceVR, Vertigo Games and ARTE France.
- Families: FAM-007 for manipulating the shell across scale and
  FAM-014 for making an otherwise blocked route traversable through
  a change of scale.
- P1: [Oculus Quest launch announcement and developer interview](https://www.meta.com/blog/just-docked-nautical-puzzler-a-fishermans-tale-now-available-on-oculus-quest/).
  Dates the release and describes the nested architecture and the
  Quest control refinements.
- P2: [Official Quest product page](https://www.meta.com/experiences/a-fishermans-tale/2299967930057156/).
- P3: [InnerspaceVR's game page](https://www.innerspacevr.com/a-fishermans-tale)
  and [Vertigo Games' publisher page](https://www.vertigo-games.com/games/a-fishermans-tale/).
  Identify the original game and its model-based actions.
- W1: [Oculus Quest Play's December 2019 walkthrough](https://www.youtube.com/watch?v=spNnXJkHq_0&t=827s).
  Subsecond silent frame samples from 13:47 to 14:37 and the
  following handover. The video description identifies the headset.
- S1: [DaKaTotal's first-hand early PlayStation route](https://www.trophies.de/forum/thema/157083-schritt-f%C3%BCr-schritt-guide-incl-troph%C3%A4e-sparsamkeit/),
  January 2019, chapter 1 steps 19 and 20. Corroborates putting the
  shell in the model and taking the key from its outer counterpart.
- S2: [Samuel Horti's first-hand early PC account](https://www.pcgamer.com/vr-puzzler-a-fishermans-tale-doesnt-live-up-to-a-brilliant-premise/),
  January 2019. Corroborates that the initial key is too small for
  the required lock and the larger representation fits.
- Claim IDs: `AF-001`–`AF-005`.

## Mechanical decomposition

### Action Genes

- `ACT-787` uses the tracked hand to grasp and release the shell,
  then grasp the enlarged key and bring it to the lock. This requires
  selecting tangible props and placing them in space. `AF-003`–`AF-005`.

### System Behaviour Genes

- `SYS-127` relates the positioned object in the model to its
  corresponding state at the other scale. The visible result supports
  a causal correspondence. Internal identity and simulation storage
  are not established. `AF-002`, `AF-003`.
- `SYS-128` changes the shell's usable scale by moving it from the
  occupied cabin into its miniature instance. The enclosing room
  shows the upsized counterpart without a move to a new avatar.
  `AF-003`, `AF-004`.
- `SYS-2198` preserves the shell and key relationship across the
  change in scale. The key remains in the larger shell and can be
  taken out as a separate object. The observed transition does not
  settle whether this uses attachment, collision or a scripted
  special case. `AF-003`, `AF-004`.
- `SYS-1431` resolves the accepted key insertion into the physical
  opening of the ordinary door. `AF-005`.

### Constraint Genes

- `CON-934` requires this key to be at the matching physical scale
  for the ordinary lock. The launch-period Quest witness shows the
  larger successful case. The too-small case comes from the earlier
  account, so no exact Quest tolerance is stated. `AF-004`, `AF-005`.

### Information Genes

- `INF-046` exposes the cutaway model and ordinary cabin together.
  Matching walls, fixtures and route geometry help the player predict
  where to find the transformed object. `AF-002`, `AF-003`.

### Objective Genes

- `OBJ-022` bring the controlled puppet to the fixed cabin exit
  after using the newly fitting key. The opening is visible. The
  subsequent handover confirms departure, with the crossing frame
  obscured by the fade. `AF-005`.

### Time Genes

- The packet has no demonstrated deadline or independently timed
  decision. Swinging doors and the chapter transition are outcomes.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Crab has left its shell and the model is already open | Grip the shell on the shelf | The hand can move the shell through the ordinary cabin | Entry and portable tool | `AF-003` |
| The original shell is held outside the miniature | Put it inside the model and release it | A corresponding larger shell becomes accessible beside the table | Cross-scale transfer | `AF-002`, `AF-003` |
| The ordinary lock requires the larger scale | Inspect the larger shell and take the key | That key can be manipulated separately from the shell | Carried content and matching size | `AF-004` |
| Door closed, larger key held | Seat the key in the lock | The key stays in the lock as the door swings open | Route access from the key operation | `AF-005` |
| Passage open | Approach the opened route | The cabin fades into the chapter handover | Observed departure boundary | `AF-005` |

## Strategic and experiential structure

The small room is a manipulation surface for the larger one.
Placing the shell at a reachable model location matters because the
result must remain accessible at ordinary scale. The cavity preserves
the relationship between the shell and the key as they change scale.
The too-small condition concerns the key and lock, while grip reach
concerns the hand and the shell. They can be reasoned about separately.

## Replay and variation

- Fixed: Chapter I, exposed model, available shell, ordinary keyhole.
- Variable: exact release pose, reachable placement and how the
  player approaches the now opened door.
- No global recursion depth, arbitrary payload support, all shell
  positions or hardware-specific collision measurements are established.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-787` | tracked hand, shell, key and physical receiver |
| System | `SYS-127`, `SYS-128`, `SYS-1431`, `SYS-2198` | corresponding pose, adjacent scale, lock state, contained key |
| Constraint | `CON-934` | key and lock size compatibility |
| Information | `INF-046` | simultaneously visible scales and landmarks |
| Objective | `OBJ-022` | fixed exit and departure |
| Time | — | no distinct admitted timing mechanic |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `826` (`GAME-0001`–`GAME-0826`).
- Exact genome matches: none.
- Tied near matches: `GAME-0096` — Maquette (`4 / 14 = 0.285714`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0096` — Maquette | `INF-046`, `OBJ-022`, `SYS-127`, `SYS-128`: recognise homologous geometry, transfer a prop across adjacent scales and use the opened route. | Maquette's key acts as a bridge at one scale and the house key at another. A Fisherman's Tale transports the containing shell, retrieves the fitting key from it and unlocks the normal cabin door using a tracked hand. | Near, `0.285714` |

## Taxonomy impact

Six existing genes and two new definitions. The new boundaries
separate the carried content from the containing prop's scale
transition and the lock's size constraint from body or hand reach.
See [TAXONOMY_CHANGE_567](../../../research/taxonomy-changes/TAXONOMY_CHANGE_567.md).

## Adjacent systems and history

The Quest launch followed the early desktop and PlayStation editions.
The creator interview identifies changes to handling and collision.
The earlier accounts corroborate the selected conceptual rule while
the timed Quest recording supplies the observed route.

## Delta summary

Add eight genes to the bounded cabin departure signature. Record a
new carrier for the reusable scale transformations and simultaneous
views. No prior signature or platform definition changes.

## New facts

- A player can move the shell into the model and recover a usable
  larger key from its surrounding counterpart.
- Acceptance at the normal lock opens the door before the visible
  handover.

## New genes

- `CON-934` and `SYS-2198`.

## New combinations

- None. The existing Maquette combination also requires elements
  outside this packet, including its pickup scale envelope.

## Taxonomy changes

- Two definitions accepted for the operational boundaries above.

## Negative results

- The video provides no rejected undersized Quest insertion, exact
  collision tolerances, source code, controller telemetry or numerical
  scale factor.
- No tested result is attributed to a headset or build outside the
  defined edition.

## Follow-up

Study the separate hat-size reduction or a later independent pipe
section as a new bounded packet if it becomes a recorded unit.
