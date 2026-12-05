---
game_id: GAME-0832
slug: ultima-underworld-the-stygian-abyss
game_title: "Ultima Underworld: The Stygian Abyss"
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-087
    - ACT-606
  system:
    - SYS-1431
  constraint:
    - CON-788
  information:
    - INF-718
  objective: []
  time: []
---

# Game: Ultima Underworld: The Stygian Abyss

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: the commercial English MS-DOS release
  of the original 1992 game, bounded by Origin's original
  Player's Guide. The attributed recording shows the
  corresponding first-person DOS interface and key procedure.
  The witness does not identify the disk image or executable
  revision. The later GOG product is a DOSBox distribution,
  used here as a modern retail link.
- Structured target: PLAT-DOS, keyboard and mouse controls as
  documented by Origin.
- Entry: the first dungeon level, on the approach to the
  locked wooden door by the Banner of Cabirus on the route
  into the human settlement. The red key has already been
  acquired and is accessible in inventory. Begin before the
  direct opening attempt at the named door.
- Primary decision loop: approach and direct Use at the door.
  Read the lock rejection. In Use mode select the carried red
  key, then target the door with the key cursor. Read the
  confirmation while the leaf remains shut. Use the door
  separately to swing it open, then walk through.
- Exit: the viewpoint crosses the opened threshold into the
  passage beyond. The red key is still visible in inventory.
  Stop there before interacting with another door or person.
- Included: local approach and passage, deliberate Use mode,
  applying the inventory key to one door, the message scroll,
  the unlocked-but-closed state and a separate opening.
- Excluded: finding the key, the distinct pull-chain door,
  attacks on doors, spell or lockpick procedures, exact reach
  distances, combat, dialogue, later areas, survival timers,
  save behavior, console ports, remakes and the sequel.
- Potential scoped modules: compare the earlier linked
  pull-chain fixture with the keyed door, or address a
  settlement resident and follow one barter outcome.
- Direct-play status: no personal MS-DOS session or original
  disk or installed file verification. Silent frames from an
  attributed playthrough were inspected in the background.
  Origin's guide and reference card establish the explicit
  interaction sequence. The build and medium used for the
  recording are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `UU-001` | The original is the commercial MS-DOS adventure by Blue Sky Productions and Origin, released in 1992. The contemporary manual documents mouse-driven Use. | Observation | Corroborated | High | P1 starting section, P2, P3. |
| `UU-002` | At the chosen entrance, walking turns the avatar toward the wooden door. Use on the closed, locked door produces a lock rejection and leaves the passage shut. | Observation | Corroborated | High | P1 opening-doors section and W1 22:24–22:31. |
| `UU-003` | Select Use and apply the red key from the inventory to the door with a second targeting input. The message scroll shows that a key target is pending and the pointer depicts the key. | Observation | Corroborated | High | P1 pp. 12–13, P2 Use, W1 22:31–22:34. |
| `UU-004` | The compatible key changes the lock state and leaves the leaf closed. The key is still visible in inventory immediately after success. | Observation | Corroborated | High | P1 pp. 12–13 for the lock-before-opening procedure, W1 22:34–22:35 for both closed leaf and retained key. |
| `UU-005` | A separate Use on the now-unlocked door swings it aside. The player navigates through the cleared aperture with the key still present. | Observation | Corroborated | High | P1 pp. 12–13 and 16, W1 22:35–22:39. |

## Basic data

- Origin: Blue Sky Productions and Origin Systems.
- Family: FAM-013. The carried red key and the persistent
  door are separate addressed objects. Their compatibility
  changes the accessible route through the fixture.
- P1: [Origin Systems' 1992 Player's Guide](https://www.mocagh.org/origin/uuw-guide.pdf).
  Its start instructions identify the DOS release. Its
  tutorial documents the keyed sequence explicitly on
  pp. 12–13 and specifies the westward route around its
  conversation example on p. 16.
- P2: [Origin Systems' 1992 Reference Card](https://www.mocagh.org/origin/uuw-refcard.pdf).
  The diagram and controls distinguish the Use verb
  from the object selected in the world or inventory.
- P3: [EA's original game page](https://www.ea.com/games/ultima/ultima-underworld-the-stygian-abyss)
  identifies the original title and year. The
  [GOG retail listing](https://www.gog.com/en/game/ultima_underworld_1)
  distinguishes its modern DOSBox distribution.
- W1: [Lord Fenton's original-game walkthrough, first part](https://www.youtube.com/watch?v=qUUCJyOS6ok&t=1346s).
  The chapter starting around 21:55 identifies the red-key
  settlement approach. Frames at 22:30 show the rejected
  opening. Around 22:32–22:35 the red key cursor precedes
  the unlock confirmation, and the closed leaf remains
  visible. The door swings aside around 22:36; the
  viewpoint has entered the passage by 22:39.
  The executable build and original medium are unverified.

## Mechanical decomposition

### Action Genes

- `ACT-008` directly moves and turns the avatar in the
  corridor. Approach the door, then walk through once it
  swings clear. `UU-002`, `UU-005`.
- `ACT-087` uses the carried red key on the addressed
  locked door. Selecting the inventory key leaves the
  target pending until the player points it at the
  specific door. `UU-003`.
- `ACT-606` selects an ongoing Use mode separately from
  the click on an inventory or world object. The same
  interface also offers other verbs such as Look.
  `UU-002`, `UU-003`.

### System Genes

- `SYS-1431` resolves the door from locked and shut to
  unlocked and shut, followed by a separate opening
  operation on the same leaf. The resulting state changes
  local visibility and availability of the passage. The
  compatible key remains visible after use.
  `UU-004`, `UU-005`.

### Constraint Genes

- `CON-788` distinguishes eligibility to open and physical
  passage. The lock blocks ordinary opening at first.
  After unlocking, the shut leaf still blocks the aperture
  until the next Use swings it aside. `UU-002`,
  `UU-004`, `UU-005`.

### Information Genes

- `INF-718` distinguishes a rejected operation, a pending
  item target and the confirmed change through the message
  scroll. The key-shaped pointer marks the pending target
  phase and the closed leaf remains visible even after the
  success message. `UU-002`, `UU-003`, `UU-004`.

### Objective and Time Genes

- The stopping point is a scoped observation. No separate
  game-awarded objective or timing rule is required in
  this operation.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Closed wooden door near the banner on the settlement route | Step into reach and use the door | The message scroll reports the lock and the leaf stays shut | The initial rejection is specific to the locked state | `UU-002` |
| Red key in inventory, door still locked | Select the key in Use mode | The scroll asks for a target and the pointer takes the key's form | Inventory selection prepares a targeted operation | `UU-003` |
| The item operation awaits a target | Target the door with the key | Unlock success is reported; the door remains visibly shut and the key is still in inventory | The lock changes before the door physically opens | `UU-004` |
| Door unlocked, leaf still closed | Use the door directly | The hinged leaf swings and reveals the passage | Opening is a distinct operation | `UU-005` |
| Open passage visible | Walk through the door | The viewpoint reaches the corridor on the other side | The opened aperture supports actual movement | `UU-005` |

## Strategic and experiential structure

Read the rejected opening as information about the lock.
Select the item, commit it at the door, then check the
leaf before walking. The displayed key and door state
separate a successful item use from completed traversal.

## Replay and variation

- Fixed in the sampled route: the addressed entrance,
  compatible red key, unlock feedback and physical opening.
- Variable: direct approach and the player's choice of when
  to prepare and apply the key.
- The witness shows one positive key use. It does not establish
  what other key types fit, whether another operation toggles
  the lock, or which alternate entrances resolve the same route.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-087`, `ACT-606` | movement, selected carried key, addressed fixture and prepared verb |
| System | `SYS-1431` | lock state then hinged opening and route accessibility |
| Constraint | `CON-788` | lock rejection and cleared aperture |
| Information | `INF-718` | reject, pending target, and committed-result feedback |
| Objective | — | no separate admitted award |
| Time | — | no distinct admitted time mechanism |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `831` (`GAME-0001`–`GAME-0831`).
- Exact genome matches: none.
- Tied near matches: `GAME-0599` — Sword of the Sea (`3 / 13 = 0.230769`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0599` — Sword of the Sea | `ACT-008`, `CON-788`, `SYS-1431`: direct movement and an addressed barrier whose state controls the passage. | The Wraith uses Resonate at the tutorial fixture and rides through its gate to the stairs. Ultima Underworld first prepares the carried key and selects the door. The unlock message precedes a separate Use and body passage. | Near, `0.230769` |

## Taxonomy impact

Reuse five definitions and admit one for the information
difference between a pending targeted item operation and
the confirmed outcome. See
[TAXONOMY_CHANGE_572](../../../research/taxonomy-changes/TAXONOMY_CHANGE_572.md).

## Adjacent systems and history

The original guide also describes a separate linked
pull-chain door and different ways to handle some locks.
The selected key sample has no asserted universal door rule.
The GOG listing is a modern DOSBox distribution and does
not determine the original build used in the witness.

## Delta summary

Add the six-gene first-floor interaction, the existing DOS
target, complete bilingual presentation and an original
illustration of the key awaiting application.

## New facts

- The item-target prompt precedes the unlock message.
- Unlocking leaves the door closed and the key visible.
  Actual passage follows a separate Use and forward movement.

## New genes

- `INF-718`.

## New combinations

- None. No verified combination is a proper subset of this
  sample.

## Taxonomy changes

- One information definition accepted for target commitment
  and result feedback in the message scroll.

## Negative results

- No native disk image, executable revision or input trace.
- No test of all locked doors, exact range or use with
  the wrong key.

## Follow-up

Document the separate first-corridor pull-chain door, where
the remote fixture itself can open the local barrier.
