---
game_id: GAME-0839
slug: the-past-within
game_title: The Past Within
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-077
    - ACT-099
    - ACT-341
    - ACT-532
  system:
    - SYS-2214
    - SYS-2215
    - SYS-2216
  constraint:
    - CON-151
    - CON-940
  information:
    - INF-726
  objective:
    - OBJ-031
  time:
    - TIM-002
---

# Game: The Past Within

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: commercial English-language iOS release, App Store
  product 1642601792, launched November 2, 2022. Chapter 1, Butterfly
  variant. The exact installed build and physical device of the recording
  are unverified.
- Structured target: PLAT-IOS. Two copies of the commercial game and a
  way for the participants to communicate. Select Past on one copy and
  Future on the other. Both choose Butterfly.
- Entry: first controllable room after role and variant setup, with a
  sealed letter and locked box in Past and the switched-off Cubical
  Device in Future.
- Primary decision loop: extract the year from the letter and relay it to
  the other role. Enter the year on the device, then relay the resulting
  spatial clue back. Match the clue on the box and report the opening to
  the device operator, who answers the local confirmation prompt.
- Exit: Past has taken the matches from the opened box. Future has
  confirmed its opening and taken a switch from the matchbox that
  appeared. Stop before fitting the switch to solve the picture panel.
- Included: asymmetric setup, contextual inspection and pickup, numeric
  entry, addressed box buttons, spatial clue exchange and local
  confirmation of the remote outcome.
- Excluded: later picture, stove and clock puzzles, the Bee solutions,
  the second chapter, achievements, demo, other platform builds,
  mismatched-variant behaviour and packet-level transport.
- Potential scoped modules: the next exchange across the two picture
  panels, or a comparison of position codes between Butterfly and Bee.
- Direct-play status: no personal iOS session or device input trace.
  The developer and store identify the ruleset and release. We inspected
  both sides of a launch-period recording as silent background frames
  and corroborated the opening with a written route. The actual spoken
  exchange and behaviour under deliberate mismatch were unobserved.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `TPW-001` | Rusty Lake launched the commercial iOS product on November 2, 2022. Two participants need separate copies and a way to communicate. One controls each era and the setup asks both to choose the same variant. The primary witness selects Butterfly. | Observation | Corroborated | High | P1, P2, P3, W1 0:11–0:33. |
| `TPW-002` | Past opens the envelope and reads a date in January 1926. Future powers on the Cubical Device, pages through its prompts and enters the year with its arrow controls, submitting with Enter. The accepted year reveals a 3 × 3 position clue that the device asks the operator to pass back. | Observation | Corroborated | High | W1 0:36–1:19, W2 Butterfly Chapter 1 opening. |
| `TPW-003` | Past presses addressed buttons on the 3 × 3 box to match the received pattern. The box opens and exposes the matches, which can be taken independently of the subsequent Future prompt. | Observation | Corroborated | High | W1 1:16–1:20, W2 Butterfly Chapter 1 opening. |
| `TPW-004` | Future advances from the pattern to a prompt asking whether Past opened the box. Choosing Yes is a local operation. A matchbox then appears beside the device, and a switch can be taken from it. The witness does not try a false Yes or prove communication transport. | Observation | Corroborated | High | W1 1:20–1:40, W2 Butterfly Chapter 1 opening. |
| `TPW-005` | The setup partitions the room and device between players. The opening resolves through their inputs, with reading and communication intervals and no displayed countdown for the scoped dependency chain. A developer interview describes the separation of the room and puzzle box. | Observation | Corroborated | High | P1, P3, W1 0:11–1:40. |

## Basic data

- Origin: developed and published by Rusty Lake.
- Family: FAM-015. Different players read and act in separate views
  and their reports connect the actions.
- P1: [Rusty Lake's commercial App Store listing](https://apps.apple.com/us/app/the-past-within/id1642601792).
  Identifies the shipping iOS product and separate copies and communication.
- P2: [Rusty Lake's launch announcement](https://blog.rustylake.com/the-past-within-is-out-now/).
  Establishes the commercial release.
- P3: [Rusty Lake's interview about separating the room and device](https://blog.rustylake.com/qa-with-rusty-lake-about-the-past-within-devlog-7/).
  Confirms launch timing, two separate interactive views and intended exchange.
- W1: [SLY MobileGaming's launch-period dual-perspective recording](https://www.youtube.com/watch?v=wqarZOX8tfg&t=11s).
  Observe Butterfly selection at 0:19–0:24, the letter and power-on
  at 0:36–0:49, entry and release at 1:05–1:19, the open box at
  1:19–1:20, and the matchbox arrival and switch at 1:23–1:40.
  The video description links Google Play; the capture device and OS
  are unspecified. It corroborates shared rules and does not certify
  native iOS controls.
- W2: [The Walkthrough King's two-sided written route](https://www.walkthroughking.com/text/pastwithin.aspx).
  Use the first steps under Butterfly Chapter 1. It documents both
  role inputs and the matches and switch. Compare Bee only to identify
  why puzzle solutions must be kept separate.

## Mechanical decomposition

### Action Genes

- `ACT-077`: press an addressed cell on the fixed box grid. Its
  position matters independently of the number pad on the other
  side. Scope is the witnessed presses, with no claim about repeat
  press behaviour. `TPW-003`.
- `ACT-099`: convey a role-exclusive observation or instruction
  through the agreed human channel. Past supplies the year and
  confirms the result. Future supplies the required grid pattern.
  The evidence establishes the need and direction, without an
  audio transcript. `TPW-001`–`TPW-004`.
- `ACT-341`: address and use a contextual object, such as opening
  the letter, powering the device or taking the exposed matches
  and switch from their respective containers. `TPW-002`–`TPW-004`.
- `ACT-532`: set the learned four digits at the addressed year
  interface and submit them. The next clue appears upon accepted
  entry. `TPW-002`.

### System Genes

- `SYS-2214`: accept the received year and expose a position
  pattern intended for the other role's object. The next input
  changes both representation and operator. `TPW-002`, `TPW-003`.
- `SYS-2215`: the local box opens and exposes matches when its
  button positions match the transmitted pattern. The witnessed
  solve verifies the successful state. `TPW-003`.
- `SYS-2216`: a local affirmative answer to the partner-completion
  prompt releases a matchbox in Future. Future can then take the
  switch with a separate interaction. State the observed prompt
  and answer, without assuming behaviour on a false affirmation.
  `TPW-004`.

### Constraint Genes

- `CON-151`: only the Past role has direct access to its letter
  and box. Only Future has direct access to the Cubical Device
  and the local matchbox. The intended route relies on sharing
  evidence and operating the appropriate local object.
  `TPW-001`, `TPW-005`.
- `CON-940`: both participants are instructed to choose the same
  solution variant on their separate copies. Different variants
  have their own puzzle solutions. The recording does not measure
  what a mismatch does. `TPW-001`.

### Information Genes

- `INF-726`: each side holds part of the next actionable evidence.
  The letter gives Future an entry value. Future sees the spatial
  cue after submission and Past acts on it. Neither perspective
  directly presents both sides' changing states. `TPW-002`–`TPW-005`.

### Objective and Time Genes

- `OBJ-031`: complete the bounded opening exchange through both
  the accepted year and the matched box pattern, then act in each
  local scene to take its available tool. Neither acceptance by
  itself completes the exchange. `TPW-002`–`TPW-004`.
- `TIM-002`: read, communicate and submit these discrete steps at
  each player's pace. There is no displayed deadline for the year,
  pattern or confirmation in this scope. `TPW-005`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| New paired session | Select complementary eras and Butterfly on each copy | Both opening perspectives appear | Humans coordinate roles and solution variant | `TPW-001` |
| Past letter sealed and Future device off | Open the letter, power the device and page to the year prompt | Past has 1926 and Future has a year input | The receiving interface and the source of its input are separated | `TPW-002` |
| Year input available | Past relays the date and Future confirms 1926 | Future shows a 3 × 3 cue | A number accepted here provides spatial instructions for the other side | `TPW-002` |
| Past box locked | Future relays the cue and Past presses the corresponding cells | The box opens and Past takes the matches | The clue must be reproduced on a different local object | `TPW-003` |
| Future asks if Past opened the box | Confirm locally, then examine the delivered matchbox | Future takes a switch before advancing to its next panel | A local report is committed explicitly and the exposed object still needs interaction | `TPW-004` |

## Strategic and experiential structure

The players alternate who can act and who can supply evidence. Past can
read the date but only Future can submit the year. Future can see the
resulting pattern but only Past can enter it on the chest. Coordinate how
to describe the cells before committing the pattern, then confirm the
opening when the Future device asks.

## Replay and variation

- Fixed in the witnessed route: the year input precedes the panel clue,
  and the accepted pattern exposes matches before the later picture puzzle.
- Variant: the setup offers Bee or Butterfly. Coordinate the same
  choice. The written routes document variant-specific solutions, so a
  pattern from one route should stay within that route.
- The swap between Chapter 1 and Chapter 2 is outside this signature.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-077`, `ACT-099`, `ACT-341`, `ACT-532` | addressed presses, human relay, local objects, learned digits |
| System | `SYS-2214`, `SYS-2215`, `SYS-2216` | accepted year, copied pattern, local affirmative prompt and object delivery |
| Constraint | `CON-151`, `CON-940` | exclusive local views and coordinated variant |
| Information | `INF-726` | two distinct evidence channels with alternating direction |
| Objective | `OBJ-031` | perform both required branches and obtain their local tools |
| Time | `TIM-002` | self-paced discrete inputs |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `838` (`GAME-0001`–`GAME-0838`).
- Exact genome matches: none.
- Tied near matches: `GAME-0773` — Loom (`3 / 17 = 0.176471`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0773` — Loom | `ACT-341`, `ACT-532`, `TIM-002`: interact with a local object and submit an ordered code at one's own pace. | Loom lets one player hear and reproduce a draft. The Past Within distributes the input interfaces across two players and passes the resulting spatial evidence back across roles. | Near, `0.176471` |

## Taxonomy impact

Reuse seven definitions and admit five operational boundaries for
accepted clues, the box gate, the remote outcome prompt, variant
choice, and reciprocal live evidence. See
[TAXONOMY_CHANGE_579](../../../research/taxonomy-changes/TAXONOMY_CHANGE_579.md).

## Adjacent systems and history

Chapter 1 continues with a four-picture exchange and a different set
of inputs. Later puzzles may support different scoped timing or
information patterns.

## Delta summary

Add the commercial iOS target, its Chapter 1 opening exchange,
and bilingual web and research presentations.

## New facts

- Submitting the year from the Past letter reveals a positional
  cue on Future's device. Past applies that cue to its own box.
- Future commits a local affirmative answer before receiving the
  matchbox containing its switch.

## New genes

- `SYS-2214`, `SYS-2215`, `SYS-2216`, `CON-940` and `INF-726`.

## New combinations

- None. There is no verified proper-subset combination in the signature.

## Taxonomy changes

- Five added definitions. Earlier definitions and game signatures
  stay as recorded.

## Negative results

- No direct iOS session, device checksum, or native touch trace.
- No test of a false Yes, a wrong year submission, or a cross-variant
  acceptance branch.
- No observed network transport or timing thresholds in this scope.

## Follow-up

Compare the first panel under Bee and Butterfly on two documented
iOS copies and test the effects of a mismatched variant and a declined
confirmation in controlled runs.
