---
game_id: GAME-0834
slug: the-firemen
game_title: The Firemen
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1011
  system:
    - SYS-2202
    - SYS-2203
  constraint: []
  information:
    - INF-721
  objective: []
  time:
    - TIM-003
---

# Game: The Firemen

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: the commercial 1995 European PAL SNES
  cartridge, SNSP-AFMP-EUR, English text and standard Normal
  rules with the manual's default controls. The witness is
  identified as PAL by its author. Its cartridge, input
  device and configuration were not inspected. The scoped
  sequence uses normal water power with two bomb icons.
- Structured target: PLAT-SUPER-NINTENDO, Stage 1 on 1F of
  Metrotech, first injured survivor after crossing the
  exterior waterway. Control Pete. The game controls Danny.
- Entry: enter the smoky room just after the detector
  indicates a nearby survivor. The HUD is around 08:42
  and the room shows both taller flames and ground fire.
- Primary decision loop: move Pete to find a safe line,
  choose the forward upper spray or the near downward
  spray by flame height, and advance as the path clears.
  Follow the life detector and bring the survivor into
  view. Wait for Danny's rescue sequence to return control.
- Exit: the first survivor and Danny leave the shot and
  Pete can move again. The HUD drops from the rescue's
  fixed 08:08 to 08:07. End before the next encounter.
- Included: direct movement, both standard hose commands,
  height-dependent suppression, visual detector states,
  live time on the approach and the automatic rescue
  interruption. The stage timer and life gauge remain
  visible. The party does not have to extinguish every
  visible flame to rescue this survivor.
- Excluded: other survivors, stage clear, control robot
  and later bosses, bomb effects, Hyper Water, crawling,
  alternate difficulty, damage or time depletion outcomes,
  full stage ranking, later editions, prototypes and sequel.
- Potential scoped modules: compare ordinary spray with
  Hyper Water or follow one stage timer through expiry.
- Direct-play status: no personal SNES session, cartridge
  inspection or controller trace. The original PAL manual
  and the independent PAL recording were examined. Video
  evidence was limited to silent frames in the background.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `TF-001` | The published European cartridge is SNSP-AFMP-EUR. The sample footage presents the English PAL game according to its author. | Observation | Corroborated | High | P2 physical label, W1 introduction and description. |
| `TF-002` | Pete moves in eight directions. Default Y projects the forward upper spray, while default B directs it down nearby. The two sprays address different heights. | Observation | Corroborated | High | P1 printed pp. 4–5, W1 4:46–5:09. |
| `TF-003` | A forward stream hits taller flame. A low patch remains after the longer sweep, then a short downward spray suppresses it. | Observation | Corroborated | High | P1 printed p. 4, W1 4:50–4:57 and 5:02–5:06. |
| `TF-004` | A visual life detector signals nearby survivors. The HUD timer decreases through live movement and spraying. | Observation | Corroborated | High | P1 printed pp. 6 and 8, W1 4:38–4:47 and 5:14–5:20. |
| `TF-005` | Once the survivor is in view, Danny approaches for the automatic rescue. Pete and the camera stay fixed during the dialogue. The timer holds at 08:08, then resumes after the survivor and Danny leave the shot. | Observation | Corroborated | High | P1 printed pp. 9–10, W1 5:18–5:47. |

## Basic data

- Origin: Human Entertainment.
- Family: FAM-010. The stage clock runs while Pete seeks
  a safe approach and selects the appropriate stream.
- P1: [Human Entertainment PAL instruction booklet](https://archive.org/download/snes_manual_archive/Firemen%2C%20The%20%28%20PAL%20%29.pdf),
  printed pp. 4–6 and 8–10. The control diagrams establish
  spray height and limits. The HUD and rescue sections
  describe the detector, Danny's role and loss of movement
  during rescue.
- P2: [European cartridge label and hardware record](https://snescentral.com/article.php?id=0829),
  including a first-hand scan of the retail label and
  a board carrying the PAL mask ROM SPAL-AFMP-0. The
  manual's copyright date is distinct from the PAL
  release year. No exact retail day is claimed.
- W1: [NintendoComplete's labelled PAL playthrough](https://www.youtube.com/watch?v=g-ZWkzVwtJY&t=286s).
  The 4:46–5:47 frames follow a single room-to-rescue
  sequence. The video shows output animation, positions
  and HUD state. Default bindings come from P1.

## Mechanical decomposition

### Action Genes

- `ACT-008` moves Pete directly through the first-floor
  corridor and through the entrance to the open tiled area.
  His position changes the area he can spray and how close
  he is to the survivor. `TF-002`, `TF-004`.
- `ACT-1011` selects one of two hose commands without
  changing tools. Y gives the forward upper stream.
  B aims the stream toward nearby ground. `TF-002`.

### System Genes

- `SYS-2202` applies the spray to compatible fire within
  the current direction, reach and height. Around 5:03
  the long stream leaves the low patch present. At
  5:04–5:05 the short spray overlaps it and the patch
  disappears by 5:06. Other flames remain. `TF-003`.
- `SYS-2203` interrupts movement when Danny acts on an
  eligible visible survivor. The rescue holds the HUD
  timer and camera in this sampled exchange. The game
  then removes the survivor and resumes playable time.
  The manual documents a life increase and a contribution
  to ranking. The life gauge is already full in this
  sample, so no increase is measured. `TF-005`.

### Information Genes

- `INF-721` exposes a visual proximity reading on the
  life detector. The manual distinguishes no reading,
  approaching and very close with waveform examples.
  The visible reading can guide movement before the
  survivor appears on screen. No exact distance or audio
  cadence was measured. `TF-004`.

### Time Genes

- `TIM-003` keeps the state advancing while movement
  and spray are under live control. The timer pause
  belongs to the separate rescue interruption. `TF-004`,
  `TF-005`.

### Constraint and Objective Genes

- The applicable height and reach are part of the hose's
  suppression rule. The local rescue result is a system
  transition. It does not settle Stage 1.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Enter the smoky 1F room with visible taller and lower flames | Orient Pete toward a taller fire and use the forward stream | The water travels past close ground and tall flames are suppressed in the targeted line | Forward reach and target height | `TF-002`, `TF-003` |
| Short floor patch remains after the longer spray around 5:03 | Move within reach and direct the hose down | The short fan hits the patch and the low fire disappears while fire elsewhere persists | The downward command changes local coverage | `TF-003` |
| Detector gives a nearby response and the survivor is not yet visible | Advance into the tiled area | A prone survivor appears and Danny moves toward him | The detector provides an approach cue before visual contact | `TF-004`, `TF-005` |
| Danny is beside the injured survivor, clock reads 08:08 | Wait through the automatic rescue and dialogue | The camera holds; the survivor and Danny leave the shot, the timer resumes and Pete moves with other flames still present | The rescue settles locally and returns control | `TF-005` |

## Strategic and experiential structure

Use distance and flame height to decide where to stand
and which spray to use. The detector can redirect movement
toward a survivor before the camera shows him. A successful
approach hands the rescue to Danny and temporarily changes
the game from live navigation to an automatic sequence.

## Replay and variation

- Fixed in the scope: the first-floor approach, detector
  interface, height-specific commands and the survivor's
  rescue exchange.
- Variable: the route through the room, time consumed and
  amount of fire suppressed before the rescue. The sample
  does not establish every legal route or whether every
  nearby fire can be left burning.
- The PAL manual documents other conditions at zero time
  and after taking damage. They were outside the observed run.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-1011` | eight-way navigation; upper Y or near downward B |
| System | `SYS-2202`, `SYS-2203` | spray volume and flame height; partner rescue and control handback |
| Constraint | — | height and reach are part of suppression |
| Information | `INF-721` | proximity levels, no exact coordinate |
| Objective | — | local rescue within a continuing stage |
| Time | `TIM-003` | real-time suppression and travel, rescue interruption |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `833` (`GAME-0001`–`GAME-0833`).
- Exact genome matches: none.
- Tied near matches: `GAME-0391` — Uncharted 2: Among Thieves (`2 / 9 = 0.222222`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0391` — Uncharted 2: Among Thieves | `ACT-008`, `TIM-003`: direct local movement while the state advances. | The suspended-train route uses unstable supports and jumps. The Firemen changes reachable hazards by selecting a height-specific stream and pauses movement when Danny handles the rescue. | Near, `0.222222` |

## Taxonomy impact

Reuse the existing local movement and real-time definitions.
Admit four definitions for the two independent hose commands,
their suppression, the life detector and the partner rescue.
See [TAXONOMY_CHANGE_574](../../../research/taxonomy-changes/TAXONOMY_CHANGE_574.md).

## Adjacent systems and history

The manual covers bomb stock, Hyper Water, crouched movement,
backdrafts, later objectives and a final rank. This unit
only addresses the published PAL edition and first rescue.

## Delta summary

Add the six-gene PAL room-to-rescue loop, a bilingual
presentation and an original illustration showing a low
spray with separate taller fire.

## New facts

- The elongated upper stream and tight downward fan have
  different practical targets even within the same room.
- Rescue interrupts live movement and time. Unextinguished
  flames remain when direct control comes back.

## New genes

- `ACT-1011`, `SYS-2202`, `SYS-2203` and `INF-721`.

## New combinations

- None. No verified combination is a proper subset of this
  genome.

## Taxonomy changes

- Four operational definitions accepted as described above.

## Negative results

- No controller trace, exact detector distance or required
  extinguished percentage for the room.
- The already full life gauge cannot demonstrate the size
  of the documented rescue health increase.
- The tested rescue is not the settlement of Stage 1.

## Follow-up

Test a later survivor whose appearance requires a separate
interaction, then compare that prerequisite with this
visible first-floor rescue.
