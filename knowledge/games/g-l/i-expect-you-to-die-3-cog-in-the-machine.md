---
game_id: GAME-0802
slug: i-expect-you-to-die-3-cog-in-the-machine
game_title: 'I Expect You To Die 3: Cog in the Machine'
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-787
    - ACT-965
    - ACT-985
    - ACT-986
  system:
    - SYS-2155
    - SYS-2156
  constraint:
    - CON-136
  information:
    - INF-003
    - INF-271
  objective:
    - OBJ-397
  time: []
---

# Game: I Expect You To Die 3: Cog in the Machine

## Analysis scope

- Version / ruleset: Schell Games' English native commercial Meta
  Quest 2 release from August 17, 2023. W2 records the complete
  reveal after the Quest launch and does not name its headset.
  W3 identifies Quest 2 in its post-launch submission and shows
  the room's props and alternate path. W1 identifies Quest 2 in
  launch-eve review footage. Its detailed frames corroborate the
  visible sequence only. No recording attests the executable revision.
- Structured analysis target: `PLAT-META-QUEST`; first mission,
  House Call, the developer's local Find a password objective.
- Entry: the room is under ordinary player control and its props
  can be brought within reach. The Important Notes sheet has a
  heading and ruling but the sought words are not legible.
- Primary decision loop: bring the props into useful positions,
  inspect the clue on the bottle near the couch and measure the
  indicated in-game ingredients into the shaker. Shake the loaded
  vessel. Open its top and aim the prepared mixture onto the note
  by tilting the vessel.
- Positive exit: the previously concealed inscription becomes
  legible on the same sheet. Using the information at the
  computer is a separate objective.
- Local setback: a partly blank note can be read and moved
  without revealing the credential. The player goes back to the
  recipe and the vessel rather than treating the visible heading
  as the answer. The sources do not enumerate all failed or
  alternative mixtures.
- Included: remote grasp and repositioning, tracked-hand handling,
  measured loading, shaking, directed transfer and the note's
  visible state.
- Excluded: obtaining the key, licence contents outside the base
  app, voice phrase entry, computer startup, the remainder of
  the mission, optional collectibles, SteamVR and other headset
  builds. No claim of dose tolerance, mixing-order enforcement,
  motion thresholds or a real-world liquid effect.
- Direct-play status: no own Quest 2 run, binary inspection or
  input capture. Developer guidance names the recipe and goal.
  The post-launch walkthrough shows the surface change, also
  visible in the launch-eve Quest 2 clip. An independently
  attributed retail Quest 2 recording shows prop use and a
  known-answer bypass. Frames were inspected in the background
  without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `IE3-001` | The native commercial game launched for Meta Quest 2 and Pro on August 17, 2023. The retail storefront gives access independently of the recorded build. | Observation | Corroborated | High | P1, P2, W2, W3 |
| `IE3-002` | With the player in place, an addressed prop moves on a visible telekinesis cue. Nearby props can also be held and released with a tracked hand. | Observation | Corroborated | High | P1, W1, W2, W3 |
| `IE3-003` | The bottle near the couch states the revealing recipe. The player measures typed portions with separate props and adds them to the shaker. The developer prescribes two parts lemon and one of tonic for this in-game step. | Observation | Corroborated | High | P3, W1, W2 |
| `IE3-004` | The prescribed loading precedes agitation of the shaker. The mixture remains available for separate delivery. No exact control threshold or exhaustive rejection conditions are established. | Observation | Corroborated | High | P3, W1, W2 |
| `IE3-005` | Tipping the open vessel over the sheet makes its previously hidden writing legible after the liquid reaches it. The same paper retains the revealed content when raised. | Observation | Corroborated | High | P3, W1, W2 |
| `IE3-006` | Find a password ends analytically at readable source information. The developer designates use of the retrieved words at the computer as its own objective. | Observation | Corroborated | High | P3, W1, W2 |
| `IE3-007` | A post-launch Quest 2 route enters the known phrases and starts using the computer with the note still blank. Revealing the note is a discovery objective with a reachable bypass. | Observation | Limited | Medium | W3 |

## Basic data

- Release / origin: Schell Games, 2023. Native Meta Quest base app
  4676322075753574.
- Platform: English Meta Quest 2, seated first-person VR and tracked
  controllers. This scope uses the room as an object workspace.
- Mechanical families: physics and object manipulation (`FAM-007`),
  knowledge and evidence progression (`FAM-012`) and ordered
  dependency sequencing (`FAM-017`).

### Sources and limits

- P1 — [Schell Games, Quest launch announcement](https://schellgames.com/blog/i-expect-you-to-die-3-cog-in-the-machine-is-now-available-on-meta-quest-2-and-meta-quest-pro).
  Dated August 17, 2023. Names Quest 2 and Quest Pro, seated play,
  gadget use and telekinesis. The commercial native Quest launch
  has a separate date from SteamVR.
- P2 — [Meta Horizon Store product](https://www.meta.com/experiences/i-expect-you-to-die-3/4676322075753574/).
  Licensed base app and product identity. Current distribution
  does not attest the recorded revision.
- P3 — [Schell Games' House Call strategy guide](https://iexpectyoutodie.schellgames.com/hints/ieytd-3/mission-1).
  Its second objective identifies the source bottle, two types and
  quantities, shaker agitation and application to the note. The
  third objective explicitly regards use at the computer as another
  task. The guide does not document tolerated alternatives.
- W1 — [GamingTrend, August 16 Quest 2 footage](https://www.youtube.com/watch?v=TL8SXbzDaMc&t=1620s)
  linked by the [review](https://gamingtrend.com/reviews/i-expect-you-to-die-3-cog-in-the-machine-review-wound-too-tight/).
  At 3:46–3:52 the tutorial shows a distant retrieval with a
  teal contact effect. At 25:30–25:57 the player measures and
  transfers ingredients. The partly blank sheet and bottle are
  visible at 27:00–27:14. At 27:28–27:46 the player works
  at the vessels and brings the sheet toward the cart. At
  27:46–27:54 the shaker is manipulated and opened. The open
  vessel tilts and its contents contact the sheet around 27:56.
  By 27:59–28:03 the same sheet is held up with readable lines.
  The hardware is attributed by the reviewer. Publication one day
  before the official launch limits it to corroborating details
  also supported by the developer and release-window witness.
- W2 — [99thVR, August 23 launch-window walkthrough](https://www.youtube.com/watch?v=_pJfvBF2Opk&t=1415s).
  The blank body of the note appears at 23:35–23:40, the tipped
  liquid reaches it around 23:43 and the exposed writing is
  visible by 23:47. Phrase entry occurs later, after discovery.
  Publication precedes the [announced SteamVR release](https://schellgames.com/blog/i-expect-you-to-die-3-cog-in-the-machine-launch-dates).
  The second witness corroborates the visible sequence. Its
  headset and binary are unspecified.
- W3 — [Deformed, August 26 Quest 2 House Call run](https://www.speedrun.com/I_Expect_You_To_Die_3_Cog_in_the_Machine/runs/zpwj0wry)
  and its [video](https://www.youtube.com/watch?v=jMsK-HcWx6A).
  The verified submission records the date, Quest 2 and native
  hardware. At 0:03–0:15 the remote prop cues and phrase panel
  appear. The run enters the known words before working the board
  around 0:18–0:24. The note's blank body is still visible near
  0:36. This confirms the separate known-answer path on Quest 2.
  It does not show the recipe reveal or identify a binary revision.

## Mechanical decomposition

### Action Genes

- `ACT-787` — Take a nearby prop with a tracked hand and reposition
  it for access to the mixing station or note. IE3-002–IE3-005.
- `ACT-965` — Shake the vessel while the tracked grip is maintained.
  The action is separate from grasping or tipping it. IE3-004.
- `ACT-985` — Aim at and bring a movable note or bottle toward the
  workstation with telekinesis. IE3-002.
- `ACT-986` — Tip the open vessel in space to aim an outgoing
  stream, first between vessels and then onto the note. IE3-003–IE3-005.

### System Behaviour Genes

- `SYS-2155` — Prescribed measured ingredient contributions combine
  after agitation and remain in the shaker for use. IE3-003–IE3-004.
- `SYS-2156` — The delivered prepared liquid makes authored writing
  visible on its original paper. IE3-005.

### Constraint Genes

- `CON-136` — The targeted reveal depends on prior preparation
  and contact with the designated source. IE3-003–IE3-005.

### Information Genes

- `INF-003` — The authored password is concealed on an already
  available sheet. IE3-005.
- `INF-271` — The telekinesis effect and moving prop expose the
  current manipulation relation. IE3-002.

### Objective Genes

- `OBJ-397` — Make the hidden password readable on the designated
  note before attempting computer access. IE3-005–IE3-006.

### Time Genes

- None. No independent deadline or exact agitation duration was
  established for the scoped reveal.

## Reproducible transitions

| Before | Action | Result | Evidence |
| --- | --- | --- | --- |
| Props are within the room but outside hand reach. | Aim at a portable target and bring it toward the workstation. | The effect and changing pose expose which prop is being moved. | IE3-002, W1 27:34–27:52 |
| The sheet is partly blank and the bottle carries an authored recipe. | Read the bottle and measure the indicated lemon and tonic in the station. Transfer the portions into the shaker. | Its separate inputs are loaded for agitation. | IE3-003, P3, W1 27:06–27:43 |
| The shaker carries the relevant quantities. | Shake, stop shaking and open the vessel. | The handheld result is available for delivery without an automatic change on the distant sheet. | IE3-004, P3, W1 27:46–27:55 |
| The prepared vessel is open and the note is present. | Position and tip the outlet so the mixture reaches the paper. | Visible writing appears where the document previously concealed it. | IE3-005, W1 27:55–28:03, W2 23:39–23:47 |
| The paper now bears the readable credential. | Read the revealed source. | The information needed for a subsequent separate entry task is available. | IE3-006, P3, W2 23:47–24:11 |

## Strategic and experiential structure

- Telekinesis addresses reach. Direct grip and vessel angle
  address transfer. A player can move props into useful positions
  before committing reagents or aligning the final outflow.
- The prepared material is the intermediate mechanical result.
  The readable note is the evidentiary result. The input device
  for the password is a separate recipient.
- The game teaches from the initial and revealed states of the
  same prop. Reading the initial sheet can expose that information
  is absent without yielding the words themselves.

## Replay and variation

- W1 moves the sheet onto the cart after initially inspecting it.
  W2 handles the paper above the work area and brings it up for
  reading after application. Both expose the same content after
  application. Spatial handling differs within that result.
- The developer prescribes a successful formula. Exact tolerances,
  mandatory ingredient ordering and all other delivery poses remain
  unverified.
- W3 uses the already known answer without revealing the note.
  That route does not alter the process needed to expose the
  inscription in the analysed discovery objective. IE3-007.

## Adjacent systems and history

- The developer gives computer access its own objective after
  finding the password. It uses a different apparatus and is beyond
  the admitted endpoint.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-787`, `ACT-965`, `ACT-985`, `ACT-986` | Tracked grip, held shake, distant target and vessel angle |
| System Behaviour | `SYS-2155`, `SYS-2156` | Measured portions, agitated batch, liquid contact and original note |
| Constraint | `CON-136` | Prepared compatible mixture and addressed paper |
| Information | `INF-003`, `INF-271` | Concealed credential, visible targeting effect and prop response |
| Objective | `OBJ-397` | Readable password at its source |
| Time | none | No independently admitted deadline in this task |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `801` (`GAME-0001`–`GAME-0801`).
- Exact genome matches: none.
- Tied near matches: `GAME-0680` — Ghost Town (`3 / 18 = 0.166667`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0680` — Ghost Town | Tracked-hand portable grip, retained prerequisites and concealed state. | Ghost Town reveals a spare bulb, installs it, raises the lamp housing and verifies readiness before powering the beacon. House Call prepares a mixture in a portable vessel and delivers it to a note to make the writing visible. | Near, `3 / 18 = 0.166667` |

## Taxonomy impact

- Five Active definitions reused and five added. See
  [Taxonomy Change 542](../../../research/taxonomy-changes/TAXONOMY_CHANGE_542.md).

## Delta summary

## New facts

- [Observation | Corroborated | High] The developer's specified
  portions are loaded and agitated before the resulting liquid is
  directed onto the note.
- [Observation | Corroborated | High] The sheet reveals the authored
  password before the separate entry step.

## New genes

- [Observation | Corroborated | High] `ACT-985`, `ACT-986`,
  `SYS-2155`, `SYS-2156`, `OBJ-397`.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_542` adds
  five definitions and retains earlier signatures.

## Negative results

- [Observation | Corroborated | High] Handling and reading the initial
  sheet yields no visible password.
- [Observation | Limited | Medium] W3 bypasses discovery using the
  answer at the receiver. The bypass is not a required stage of the
  discovery sequence.
- [Observation | Limited | High] Binary identity, numeric tolerances
  and a unique valid input order were not established.

## Follow-up

- Continue Selection 072 with
  [Baku Baku](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_072.md).
