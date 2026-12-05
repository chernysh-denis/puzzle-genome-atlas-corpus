---
game_id: GAME-0828
slug: seaman
game_title: Seaman
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-048
  system:
    - SYS-036
  constraint:
    - CON-935
  information:
    - INF-714
  objective: []
  time: []
---

# Game: Seaman

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: the commercial North American English Sega
  Dreamcast GD-ROM, product 51048, released in August 2000. The
  disc preservation record identifies revision 1.001. The recording
  shows the English release. Its exact disc revision is unverified.
- Structured target: PLAT-DREAMCAST. Attach the controller to Port A.
  Insert the Visual Memory Unit in socket 1 and the microphone in
  socket 2. An initial habitat needs at least 64 free blocks and creates
  SM2000US._VM for the food store and SM2000US.USR for the habitat.
- Entry: resume an established aquarium with its original VMU,
  a living Gillman and at least one food pellet in the storage matrix.
  Start at the hand-controlled aquarium view before taking the pellet.
- Primary decision loop: switch to the storage matrix with L, move
  the cursor to a food pellet, then hold X and R to take it. Keep the
  grip while pressing L to return to the aquarium. Let go to drop
  the pellet into the water. The player can observe the offering
  before deciding whether to spend more of the supply.
- Exit: the held-item icon clears and the released pellet moves in the
  aquarium. The subsequent low-resolution frames do not resolve an
  individual bite. The packet stops before measuring a feeding effect.
- Included: correct accessories and habitat as preconditions, the finite
  starting supply, the visible storage slots and held-item indicator,
  one controller-mediated transfer and pellet motion in the tank.
- Excluded: temperature and oxygen tuning, egg incubation, cannibalism,
  microphone interaction and speech recognition, timed evolution, alternate
  food and VMU-to-VMU transfer, save persistence internals, clock advances,
  other regions and versions, and any detailed consumption or growth test.
- Potential scoped modules: voice exchanges, habitat maintenance,
  rearing insect feed and the later habitat transitions.
- Direct-play status: no owned Dreamcast session, physical accessory
  test or native input trace. English-release video frames were inspected
  silently in the background. Sega's booklet documents the controls and
  accessory requirements. The recording and first-hand accounts
  corroborate the local feeding path. The longer recording advances
  the clock between visits. The selected interval is one visit.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `SEAM-001` | Sega published this English Dreamcast edition in August 2000. Original retail product 51048 is documented as revision 1.001. | Observation | Corroborated | High | P1, D1, D2. The disc revision of W1 is unverified. |
| `SEAM-002` | Play requires the controller in Port A, the habitat VMU in slot 1 and a microphone in slot 2. A fresh VMU needs 64 free blocks. Pellet transfer uses only controller inputs. | Observation | Corroborated | High | P1 peripherals, P2 pp. 4–5, 8–11 and 20–21, W1 42:59–43:03. No accessory removal was tested. |
| `SEAM-003` | The storage matrix initially contains eleven pellets. A pellet is a single selectable object, and there is a separate held-item display after acquiring one. | Observation | Corroborated | High | P2 pp. 10–13, 20–21 and 24–25, W1 around 3:30 and 42:59–43:02. |
| `SEAM-004` | One grip survives the transition from storage into the habitat. Releasing the grip leaves the pellet in the aquarium independently of the cursor and it moves through the water. | Observation | Corroborated | High | P2 controls and feeding, W1 42:59–43:20. Exact forces and input telemetry are unavailable. |
| `SEAM-005` | The pellet is offered for the Gillman to eat. The video establishes release into the shared habitat, with insufficient detail to identify an unambiguous individual bite. | Observation | Corroborated | Medium | P2 pp. 20–21, W1 around 43:02–43:22, S1, S2. |

## Basic data

- Origin: Vivarium and Sega of America.
- Family: FAM-007. The grip, spatial release and resulting pellet
  motion connect the food store to an autonomous recipient.
- P1: [Sega of America's archived Dreamcast product page](https://web.archive.org/web/20031219001448/http:/www.sega.com/games/dreamcast/post_dreamcastgame.jhtml?PRODID=194).
  Describes the North American release, the bundled microphone and
  repeated feeding in a single-player habitat.
- P2: [Sega's original North American instruction booklet](https://www.digitpress.com/library/manuals/dreamcast/seaman.pdf).
  Printed pp. 4–5 establish the controller, memory and microphone setup.
  Pp. 8–13 cover entering the habitat, toggling the storage matrix and
  maintaining a grip across views. Pp. 20–21 specify pellet feeding and
  its supply. Pp. 24–25 identify the compartments and a separate transfer
  between two memory units that falls outside the analysed cycle.
- D1: [Scans of retail product 51048](https://archive.org/details/Seaman-Dreamcast-CompleteScans).
  Packaging identifies the physical edition and required accessories.
- D2: [Redump's original retail disc inventory](https://redump.info/discs?dumper=gorelord4e&letter=S).
  Identifies the original English USA disc as 51048 revision 1.001.
- W1: [MKM Features' recorded English Dreamcast playthrough](https://www.youtube.com/watch?v=Oq-SbNG4sy0&t=2578s).
  Silent frames show the early food matrix around 3:30 and the selected
  transfer around 42:59–43:03. At about 43:03–43:09 the released object is
  visible separately in the aquarium. Later frames around 43:20–43:22
  do not identify a bite.
- S1: [Voice_Guy's contemporary North American play account](https://gamefaqs.gamespot.com/dreamcast/198567-seaman/faqs/8791).
  Describes giving a pellet to a Gillman by dropping it from storage.
- S2: [Xevo's contemporary Dreamcast walkthrough](https://gamefaqs.gamespot.com/dreamcast/198567-seaman/faqs/8562).
  Distinguishes the feeding needs of young Gillmen from Mushroomers and
  describes changing the food source after the early pellet supply.

## Mechanical decomposition

### Action Genes

- `ACT-048` Take one visible pellet with the cursor, keep it in hand
  while switching views and release it into the active aquarium.
  The pellet remains a portable object rather than a stat increment
  applied by selecting an item. `SEAM-003`, `SEAM-004`.

### System Genes

- `SYS-036` A released pellet moves freely through the aquarium.
  The player chooses the release location and the subsequent motion
  continues without steering it with the cursor. No particular
  physics formula is inferred. `SEAM-004`.

### Constraint Genes

- `CON-935` An initial allotment of eleven pellets keeps repeated
  use of this source finite. Taking one leaves fewer in the current
  storage allotment unless it is returned or externally supplied.
  The rule does not rule out a later source of food. `SEAM-003`.

### Information Genes

- `INF-714` Occupied compartments show which pellet can be selected.
  A separate icon shows the currently held prop after selecting it
  and survives the switch to the aquarium while the grip is held.
  These two displays let the player distinguish taking from dropping.
  `SEAM-003`, `SEAM-004`.

### Objective Genes

- Releasing one pellet defines the observed packet's exit. No authored
  feed quota, discrete stage-clear goal or victory gate is established.

### Time Genes

- Aquarium motion continues while the player watches. The scope
  excludes elapsed days, clock adjustment and any time-to-starvation rule.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Established aquarium with a live Gillman and stored feed | Press L | The storage matrix replaces the habitat view | Food source and view switch | `SEAM-002`, `SEAM-003` |
| Pellet visible in an occupied cell | Move the hand onto it, then hold X and R | That cell is empty and the held icon shows one pellet | Discrete stock and pending object | `SEAM-003` |
| Pellet still held in storage view | Keep X and R down and press L | Aquarium returns and the pellet remains shown as held | Cross-view grip continuity | `SEAM-004` |
| Held pellet over the water | Release the grip | Held icon disappears and the pellet moves in space independently | World placement | `SEAM-004` |

## Strategic and experiential structure

The player controls supply and placement. The Gillman controls the
approach. The view change is part of delivering the held object,
so seeing the pellet in the held indicator distinguishes possession
from release. Observing the first offering before committing a second
preserves a finite ration. The packet ends at release. A subsequent
feeding response, saved state and new growth stage remain separate.

## Replay and variation

- Fixed: controller path, storage-to-habitat transition and capped
  initial supply before a later food source.
- Variable: pellet slot, release location and creature position.
- No guarantee of immediate feeding, nonfeeding threshold or exact
  creature trajectory is measured.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-048` | cursor, grip, pellet, view transition and release location |
| System | `SYS-036` | independent motion after release |
| Constraint | `CON-935` | initial supply of eleven pellets and deployable units remaining |
| Information | `INF-714` | occupied storage cells and separate held item indicator |
| Objective | — | research exit is one pellet released into water |
| Time | — | no distinct admitted timing mechanic |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `827` (`GAME-0001`–`GAME-0827`).
- Exact genome matches: none.
- Tied near matches: `GAME-0112` — Human: Fall Flat (`2 / 10 = 0.200000`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0112` — Human: Fall Flat | `ACT-048`, `SYS-036`: take a rigid object and release it into a scene where it keeps moving under the local physics. | Human: Fall Flat uses graspable moving objects for locomotion and route completion during active physical traversal. Seaman transfers one unit of finite feed from a separate store and releases it where a creature can take it on its own. | Near, `0.200000` |

## Taxonomy impact

Reuse two genes and add two for limited initial feed
and the held-object display across the view change. See [TAXONOMY_CHANGE_568](../../../research/taxonomy-changes/TAXONOMY_CHANGE_568.md).

## Adjacent systems and history

Sega's guide pairs controller-based physical care with microphone-based
interaction. Later development introduces another food source. Both
have separately testable state changes and fall outside this packet.

## Delta summary

Add the four-gene sample, existing Dreamcast target and bilingual
feeding presentation. No earlier game signature or platform changes.

## New facts

- Keep one feed pellet in hand while changing from the storage matrix
  to the aquatic habitat.
- The released pellet is a separate object in the water. More feed
  can be kept in storage for a later visit.

## New genes

- `CON-935` and `INF-714`.

## New combinations

- None. No established combination is a proper subset of this genome.

## Taxonomy changes

- Two definitions accepted for the demonstrated boundaries above.

## Negative results

- No physical hardware test, exact capture disc revision, addressable
  feeding command, numerical hunger measurement or time limit was established.
- The packet has no evidence of a guaranteed response to any
  particular verbal cue or of automatic replenishment of the initial stock.

## Follow-up

Test a separately scoped conversation with the microphone and record
the distinct accept, ignore and clarification responses before
considering speech genes.
