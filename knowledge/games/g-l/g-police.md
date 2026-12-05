---
game_id: GAME-0830
slug: g-police
game_title: G-Police
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-550
    - ACT-1008
  system: []
  constraint: []
  information:
    - INF-299
    - INF-715
  objective:
    - OBJ-406
  time: []
---

# Game: G-Police

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: the original commercial English UK PAL
  PlayStation release from October 1997, with disc serials
  SLES-00082 and SLES-10082 in the launch jewel case. The
  first mission uses the first disc. The walkthrough and
  footage show the original English PlayStation mission.
  They do not establish the region or disc revision of the
  running game. Disc hashes, 50 Hz timing and installed code
  were not tested.
- Structured target: PLAT-PLAYSTATION, the UK PAL launch
  discs and a standard PlayStation controller layout.
- Entry: the closing pursuit under the Devorr dome in the
  first campaign mission, Keynesian Economics. The previous
  cargo inspection and the search among trucks have already
  identified the smuggler. The target can leave the craft's
  view or selection while the pursuit is still active.
- Primary decision loop: steer the Havoc along the city
  street, reacquire the marked truck and read its illegal
  status in the live display. Choose an active weapon and
  align a shot with the moving truck. Follow the result
  through the mission-completion message and objective list.
- Exit: the terminal debrief for Mission 1 credits finding
  and destroying the smuggler as a completed primary
  objective. Stop at the report before continuing.
- Included: direct steering and height/thrust control, truck
  selection and classification cue, in-flight choice between
  the cannon and rockets, the observed interception and
  debrief.
- Excluded: training, the details of crate scanning, timed
  escape and friendly-fire tolerances, the encounter that
  protects Ground Team Epsilon, later missions, other regions
  and platforms, the sequel, digital emulation features and
  campaign password persistence.
- Potential scoped modules: detect illegal contents in the
  cargo inspection or protect Ground Team Epsilon from its
  separate assault.
- Direct-play status: no original disc session, region check
  of the witness or captured controller input. Silent frames
  from an original PlayStation gameplay recording were
  inspected in the background. Original UK packaging,
  disc-label scans and a reference for the PAL controls
  identify the target. The independent PlayStation mission
  account corroborates the sequence.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `GP-001` | Psygnosis issued an English UK PAL PlayStation launch edition with discs SLES-00082 and SLES-10082. The later Classics release has additional playback features. | Observation | Corroborated | High | P1, P2, P3 |
| `GP-002` | The player steers the Havoc, adjusts thrust and commands upward or downward hover separately. The video shows low flight with changes of heading and height over a city road. | Observation | Corroborated | High | P2 controls, R1 §2-02, W1 14:17–14:38 and 14:59–15:05 |
| `GP-003` | The control layout distinguishes target toggle, weapon cycle and fire. Reacquisition brings up the target box and the live illegal classification for the selected truck. | Observation | Corroborated | High | P2 controls, R1 §2-02 and §4-01, W1 15:04–15:08 |
| `GP-004` | The selected weapon changes from cannon to rockets while the truck remains selected. Rockets are expended by later fire, with visible impacts near the retreating target. The guide separately identifies the cannon as aimed and fired via the HUD crosshair. | Observation | Corroborated | High | P2 controls, R1 §2-04, W1 15:05–15:20 |
| `GP-005` | The closing pursuit ends with the mission-accomplished message and the report confirms that the smuggler was destroyed under primary objectives. Cargo inspection is also primary and the successful Epsilon protection appears on the secondary list. | Observation | Corroborated | High | R1 §4-01, W1 15:32, 15:48–16:04 |

## Basic data

- Origin: Psygnosis.
- Families: FAM-009 for choosing an intercept position and
  committing aimed attacks against a moving, identified
  opponent in live combat.
- P1: [UK launch jewel case and disc-label scans](https://www.psxpaldb.com/variants/g-police/00082-uk-original-full-jewel-pal-hologram-a/).
  Original artefacts identify the two discs and UK release.
- P2: [PAL discs and PlayStation controller reference](https://psxdatacenter.com/games/SLES-00082.html).
  Uses the same two serials and lists the digital and
  analogue controller layouts. The controls are documented
  rather than measured from the footage.
- P3: [Sony's G-Police Classics listing](https://store.playstation.com/en-gb/concept/10008137).
  Identifies the original PlayStation release and names
  enhancements belonging to the separate digital package.
- R1: [Khoa Vuong's PlayStation guide](https://gamefaqs.gamespot.com/ps/197417-g-police/faqs/18741).
  Sections 2-02 and 2-04 separate flight, selecting a target,
  cycling weapons and shooting. Section 4-01 establishes the
  four-truck search, final hostile truck and objective
  categories. The guide's recommended button remapping is
  separate from the PAL layout in P2.
- W1: [PlayStationPaul's mission-one recording](https://www.youtube.com/watch?v=2KmCQMM9ATU&t=899s).
  Around 15:04–15:05 the HUD goes from no selected target
  to a box and an illegal classification. From 15:08 the
  active weapon reads rockets, with ensuing shots and
  impacts. Mission accomplishment is visible by 15:32 and
  the debrief lists the results around 15:48–16:04.
  The capture establishes the original PlayStation sequence,
  with no visible disc-region identifier.

## Mechanical decomposition

### Action Genes

- `ACT-008` directly navigates the Havoc under the dome.
  Direction and thrust change the approach while hover
  commands make height independently adjustable.
  `GP-002`.
- `ACT-161` commits a deliberate aimed attack with the
  active weapon. The player positions the craft and fires
  while pursuing the ground target. `GP-004`.
- `ACT-550` changes the active mounted weapon separately
  from firing. The witness switches from cannon to rockets,
  then spends rockets through later shots. `GP-004`.
- `ACT-1008` assigns a current contact with a separate target
  command while direct flight remains available. The truck
  remains the selected contact as the weapon changes.
  Target selection and shooting are distinct. `GP-003`, `GP-004`.

### Information Genes

- `INF-715` puts the selected contact's current classification
  in the live flight display. The truck's illegal status
  appears when reacquired, with a world-facing target box.
  The classification is separate from damage and from the
  weapon currently selected. `GP-003`, `GP-004`.
- `INF-299` exposes the completed and failed objective
  categories alongside performance figures, including
  enemy and civilian kills and hit ratio, in the terminal
  report after the mission-accomplished notice. `GP-005`.

### Objective Genes

- `OBJ-406` requires the destruction of the identified
  smuggler as a distinct primary resolution. The earlier
  required crate scan does not satisfy it. The witnessed
  successful attack settles into the mission report, which
  credits the interception and lists the separate Epsilon
  objective. No manual return to an exit is shown.
  `GP-005`.

### System, Constraint and Time Genes

- Flight and attacks update live. The packet establishes
  no distinct native timing, universal scan duration
  or underlying heat, damage, or evasion equation.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Smuggler pursuit active, Havoc moving above the road | Change heading, thrust or hover height to follow the road | Live vehicle control continues while approaching the target | Player-directed pursuit | `GP-002` |
| Truck nearby, display shows no current target | Bring the truck back into view and reacquire it | Target box, selected-target readouts and illegal classification appear | Selection gives information that aiming alone does not supply | `GP-003` |
| Truck selected, cannon active | Cycle the weapon | Rockets become active while the truck remains selected | Independent weapon and contact states | `GP-004` |
| Rockets active, identified target moving along the street | Follow and aim, then fire the selected weapon | Rocket stock drops and successive impacts are visible in the pursuit | Firing expends the armed stock after selection | `GP-004` |
| Interception resolved after the earlier required inspection | Continue to the first mission's debrief | Accomplishment is shown; the report credits both primary objectives and lists protection under secondary completion | Mission credit separate from acquiring or hitting a target | `GP-005` |

## Strategic and experiential structure

Flying above the roads makes it possible to keep up with the
moving truck and remain in position to read the selected
contact. Switching weapons carries the current selection
forward. The objective report is a separate check that the
pursuit actually ended with the required result.

## Replay and variation

- Fixed for this mission account: cargo inspection and a final
  identified smuggler, with the protection objective listed
  separately.
- Variable: approach height, heading, weapon choice and
  commitment of shots. The witness's count of shots and
  damage received is one run.
- The evidence does not support a universal lock duration,
  scan radius, shot count, grade threshold or timing window.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161`, `ACT-550`, `ACT-1008` | directed flight, aimed fire, active weapon and selected contact |
| System | — | no distinct admitted implementation rule |
| Constraint | — | no distinct confirmed numerical cutoff |
| Information | `INF-299`, `INF-715` | debrief categories and current selected-contact classification |
| Objective | `OBJ-406` | identified mandatory target, destruction credit and automatic closeout |
| Time | — | no distinct admitted timing mechanism |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `829` (`GAME-0001`–`GAME-0829`).
- Exact genome matches: none.
- Tied near matches: `GAME-0759` — Shadow Gambit: The Cursed Crew (`2 / 10 = 0.200000`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0759` — Shadow Gambit: The Cursed Crew | `ACT-008`, `ACT-161`: directly position the controlled actor and commit an aimed attack. | Afia's Blink lesson resolves a displacement and strike against the addressed guard. The Havoc keeps live flight, contact selection and mounted weapon choice separate, then receives mission credit for destroying the moving smuggler. | Near, `0.200000` |

## Taxonomy impact

Reuse four definitions and admit three for separate contact
selection, the disclosed live classification and the required
interception result. See
[TAXONOMY_CHANGE_570](../../../research/taxonomy-changes/TAXONOMY_CHANGE_570.md).

## Adjacent systems and history

Sony's later digital Classics edition adds rewind, quick save,
video filters and up-rendering. The original boxed release
remains the analysis target.

## Delta summary

Add the seven-gene mission segment, the existing PlayStation
platform target and its bilingual presentation.

## New facts

- After reacquisition, the selected truck's illegal status is
  visible independently of the current weapon choice.
- The post-mission report credits destruction of the smuggler
  as primary and Epsilon protection as secondary.

## New genes

- `ACT-1008`, `INF-715` and `OBJ-406`.

## New combinations

- None. No active combination is a proper subset of this genome.

## Taxonomy changes

- Three definitions accepted for the boundaries above.

## Negative results

- No lock-on steering or rocket homing inferred from a target box.
- No exact PAL runtime, physical input trace or disc dump checked.
- No failure threshold or result of skipping Epsilon observed.

## Follow-up

Sample the cargo scan as its own packet with neutral and illicit
containers, or follow the squad-protection branch separately.
