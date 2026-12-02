---
game_id: GAME-0801
slug: police-quest-ii-the-vengeance
game_title: 'Police Quest II: The Vengeance'
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-087
    - ACT-089
    - ACT-341
    - ACT-984
  system:
    - SYS-1440
    - SYS-2154
  constraint:
    - CON-136
  information:
    - INF-003
    - INF-692
  objective:
    - OBJ-396
  time: []
---

# Game: Police Quest II: The Vengeance

## Analysis scope

- Version / ruleset: Sierra On-Line's original English commercial MS-DOS
  game from 1988. The revision-qualified witness reports game version
  1.002.011 under DOSBox 0.74 with Tandy emulation. The separate DOS
  playthrough showing the complete game messages does not establish its
  binary. Both show the same score transition during the scoped procedure.
- Structured analysis target: `PLAT-DOS`, the early Oak Tree Mall
  investigation, from control after the parking-lot briefing through
  the first credited fingerprint from the recovered car.
- Entry: officer Haines has identified the corrections officer's car.
  Sonny is on foot. The field kit is in the unmarked police car's trunk.
  The captured routes show 48 of 300 points at this boundary.
- Primary decision loop: retrieve the kit, approach the identified
  car and address its passenger-side opening. In the interior view,
  look for a usable surface. Submit a text command to reveal a trace
  on the glove-box panel, read whether it is worth taking, and submit
  a separate command to lift it. The lid controls access to the
  interior while the outer surface can be processed with the lid shut.
- Positive exit: the game has acknowledged the lift and credited the
  trace, raising the displayed score by three in the witnessed routes.
  Stop before gathering the separate box contents, interviewing the
  witness or reporting on the radio.
- Local setback: attempting to inspect the contents with the lid
  shut returns a rejection and leaves the score unchanged. From the
  same view the player can still process the outside of the lid.
- Included: local movement, separate containers and their access,
  kit retrieval, typed action and target, preparation, collection,
  distinct text feedback and score settlement.
- Excluded: the preceding station and jail, fixed parser vocabulary
  beyond observed commands, scores for other optional evidence,
  scene-wide timer claims, later evidence booking and conclusions,
  custom patches, other ports, hardware and sound-card comparisons.
  This is one optional in-game evidence result.
- Direct-play status: no local MS-DOS run, disk inspection or input
  capture. Sierra's manual establishes the interface and kit.
  Two independently filmed DOS routes supply the observed lift and
  score. One gives its game and emulator versions. Frames were
  inspected in the background without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `PQ2-001` | Sierra's original game is an English MS-DOS commercial release from 1988. The attributed repeat uses 1.002.011. The current licensed collection provides a separate distribution. | Observation | Corroborated | High | P1, P2, W2, C1 |
| `PQ2-002` | Sonny retrieves the kit from the police car and opens the door of the recovered car to access a separate interior view. The manual documents typed commands and final submission. | Observation | Corroborated | High | P1, W1, W2 |
| `PQ2-003` | The closed glove box blocks a command to inspect its contents. The outside of the same box can be prepared and lifted while closed. Opening it after preparation is also compatible with a successful lift. | Observation | Corroborated | High | W1, W2 |
| `PQ2-004` | The preparation reports a usable trace while the score remains 48. An eligible tape command lifts it and the score settles at 51. This gain is separate from collecting items inside the compartment. | Observation | Corroborated | High | P1, W1, W2, C2 |
| `PQ2-005` | The recorded point result belongs to securing the sample. Later evidentiary handover and campaign passage are distinct authored decisions. | Observation | Corroborated | High | P1, W1, W2, C2, C3 |

## Basic data

- Release / origin: Jim Walls and Sierra On-Line, 1988.
- Platform: English commercial MS-DOS base game with typed commands and
  direct character navigation.
- Mechanical families: knowledge and evidence progression (`FAM-012`),
  inventory and fixture dependencies (`FAM-013`) and ordered dependency
  sequencing (`FAM-017`). Use one contained kit in the car view and
  sequence a trace's preparation and transfer before receiving credit.

### Sources and limits

- P1 — [Sierra On-Line, original Homicide Officer's Guide](https://www.mocagh.org/sierra/pq2-manual.pdf).
  Copyright and title identify the commercial game. Printed pp. 6,
  10 and 21 document kit contents, the game's evidence handover and
  entering commands followed by acknowledgement. Its general procedures
  do not establish the mall's exact transitions or score by themselves.
- P2 — [Licensed Police Quest collection on GOG](https://www.gog.com/en/game/police_quest_collection).
  This distribution includes the original sequel among four games.
  Its launcher and compatibility changes do not supply rules for this packet.
- W1 — [NintendoComplete, English DOS playthrough](https://www.youtube.com/watch?v=y22SfchcPE4&t=3223s).
  At 53:24–53:50 Haines identifies the car. At 54:04–54:12 Sonny
  uses the police car's trunk, then opens the recovered car about
  54:27. The box rejects an interior look near 54:47. A usable trace
  is reported at 54:54 with the lid shut. At 54:58 the lift is
  acknowledged, and by 55:00 the score is 51 of 300. The lid opens
  separately about 55:03.
- W2 — [SantaClaus, attributed 1.002.011 MS-DOS route](https://www.youtube.com/watch?v=NCgfHlJAKYQ&t=127s).
  The matching [verified recording entry](https://www.speedrun.com/police_quest_ii_the_vengeance/runs/ylnk6l3z)
  records the build and DOSBox settings. At 2:11–2:17 the kit,
  addressed car, preparation, optional lid opening, tape and
  48-to-51 change appear in sequence. Later points are separate.
  The brief messages are advanced rapidly in this recording.
- C1 — [Sierra SCI version register](https://sciwiki.sierrahelp.com/index.php/Police_Quest_2:_The_Vengeance).
  Lists original DOS revisions separately and records the
  later GOG distribution. There is no claim about disk-byte
  identity with either recording.
- C2 — [T_Hayes, PC walkthrough and point table](https://gamefaqs.gamespot.com/pc/564773-police-quest-2-the-vengeance/faqs/23043)
  and [SantaClaus's own versioned route notes](https://www.speedrun.com/police_quest_ii_the_vengeance/guides/rumul).
  Distinguish the first print from later sources, register the
  car compartment as the target and allocate three points to the lift.
- C3 — [Kuro-chan, documented minimum-score route](https://gamefaqs.gamespot.com/pc/564773-police-quest-2-the-vengeance/faqs/72547).
  Its mall departure skips the print. This corroborates the
  optional nature of the local result. No alternative sequence
  beyond that boundary is admitted here.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Move Sonny to the police car's rear and to the
  other car's passenger side. PQ2-002.
- `ACT-087` — Address the panel with the compatible carried
  kit tool for either preparation or transfer. PQ2-003–PQ2-004.
- `ACT-089` — Take the field kit out of the opened trunk
  into a held inventory. PQ2-002.
- `ACT-341` — Open an authored trunk, vehicle door or lid
  using its local context. PQ2-002–PQ2-003.
- `ACT-984` — Type a verb and target into the command field,
  then submit the composed text. A supported expression can still
  be rejected in the current fixture state. PQ2-002–PQ2-003.

### System Behaviour Genes

- `SYS-1440` — Register the acquired print and post its
  three-point gain separately from its earlier disclosure. PQ2-004.
- `SYS-2154` — Prepare an attached trace on an addressed surface,
  then lift it into a distinct item with a second compatible
  operation. The preparation does not itself collect it. PQ2-004.

### Constraint Genes

- `CON-136` — The available kit and prepared target are
  prerequisites for the capture sequence. The box lid separately
  gates inspecting its contents. PQ2-002–PQ2-004.

### Information Genes

- `INF-003` — The eligible attached trace and the inside contents
  are hidden until the appropriate action. Ordinary interior search
  does not disclose the fingerprint. PQ2-003.
- `INF-692` — The game distinguishes rejected inspection, a usable
  trace, a completed lift and the updated score. PQ2-003–PQ2-004.

### Objective Genes

- `OBJ-396` — Secure and receive credit for the authored trace as one
  discrete evidence item. Story continuation is separate. PQ2-004–PQ2-005.

### Time Genes

- None. The captured fixture transitions are ordered by action and
  response. No deadline specific to the glove-box operation was established.

## Reproducible transitions

| Before | Action | Result | Evidence |
| --- | --- | --- | --- |
| Haines has identified the parked car and the field kit is in the police car. | Approach the police car, open its trunk and retrieve the kit. Walk to the identified car and open its passenger-side door. | The game moves from the lot to a car interior. The kit accompanies Sonny. | PQ2-002, W1 54:04–54:29, W2 2:10–2:16 |
| The passenger door grants the interior view, and the glove-box lid is closed. | Ask to look inside the glove box. | A state-specific rejection leaves the score and lid unchanged. | PQ2-003, W1 54:45–54:49 |
| The closed panel is addressable and the player carries the kit. | Submit the game's preparation command for the box panel. | The game reports a usable trace. The score still displays 48 of 300. | PQ2-003–PQ2-004, W1 54:51–54:56 |
| A prepared trace is on the panel. | Submit the separate lift command. W1 keeps the lid closed. W2 opens it between preparation and lift. | The game acknowledges transfer and credits three points. | PQ2-003–PQ2-004, W1 54:57–55:00, W2 2:17 |
| The print has already been credited. | Continue inspecting the now-open glove box. | Separate content and score events follow outside the admitted endpoint. | PQ2-004, W1 55:03–55:21, W2 2:18–2:23 |

## Strategic and experiential structure

- The same noun has two interaction surfaces. The lid can block looking
  inside while its exterior remains addressable, so a closed-state
  rejection does not invalidate the target.
- Carrying the kit changes what a typed command can accomplish without
  changing the displayed cabin. The preparation message is a cue to
  commit a distinct collection action with the compatible tool.
- Score is an empirical boundary between inspection and acquisition.
  Melded summaries of the steps would hide that the earlier changes give
  no fingerprint points.

## Replay and variation

- The slower witness processes the closed box before opening it.
  The revision-qualified run opens it after preparation, before the lift.
  Both retain the three-point outcome. Neither tests every valid alias
  or every order of lid operations.
- A documented minimum-score run leaves the mall without the sample.
  The scoped success describes a reproducible optional result.

## Adjacent systems and history

- The original manual separates on-site handling from the later
  booking officer's processing. Later evidence, radio dispatch,
  comparisons and case conclusions belong to different scenes.
- The legal collection is a current means to obtain the game.
  The analysis makes no claim of a particular current GOG wrapper build.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-087`, `ACT-089`, `ACT-341`, `ACT-984` | Sonny, carried kit, door and panel, editable typed instruction |
| System Behaviour | `SYS-1440`, `SYS-2154` | Prepared trace, transfer into retained evidence, three points |
| Constraint | `CON-136` | Necessary kit, preparation and current container state |
| Information | `INF-003`, `INF-692` | Concealed trace, rejection, preparation cue, lift and displayed score |
| Objective | `OBJ-396` | One optional credited print in the recovered car |
| Time | none | No independently admitted local timing gate |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `800` (`GAME-0001`–`GAME-0800`).
- Exact genome matches: none.
- Tied near matches: `GAME-0686` — Maniac Mansion (`5 / 17 = 0.294118`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0686` — Maniac Mansion | Acquire an addressed held item, act on a compatible fixture, and use prior states and concealed information to make progress. | Maniac Mansion's doorway packet moves a mat, takes the exposed key and selects words to open the front door. Police Quest II requires typed input and a separate prepared-trace transfer, then credits the evidence without requiring passage through the compartment. | Near, `5 / 17 = 0.294118` |

## Taxonomy impact

- Seven Active definitions reused and four added. See
  [Taxonomy Change 541](../../../research/taxonomy-changes/TAXONOMY_CHANGE_541.md).

## Delta summary

## New facts

- [Observation | Corroborated | High] A closed glove-box lid blocks
  inspection of its contents while allowing preparation and transfer
  on the outside.
- [Observation | Corroborated | High] The three-point award belongs to
  the lift. It follows a separate trace-readiness message.

## New genes

- [Observation | Corroborated | High] `ACT-984`, `SYS-2154`, `INF-692`,
  `OBJ-396`.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_541` adds four
  definitions and retains earlier signatures.

## Negative results

- [Observation | Corroborated | High] Opening the glove-box lid is
  unnecessary for the observed usable trace and lift. The closed-lid
  rejection applies to inspecting the compartment's contents.
- [Observation | Limited | High] Universal timing, exact accepted
  phrasing and byte-identical filmed releases were not established.

## Follow-up

- Continue Selection 072 with
  [I Expect You To Die 3: Cog in the Machine](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_072.md).
