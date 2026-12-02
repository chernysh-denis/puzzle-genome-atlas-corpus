---
game_id: GAME-0784
slug: before-your-eyes
game_title: Before Your Eyes
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-970
    - ACT-971
  system:
    - SYS-2119
  constraint: []
  information:
    - INF-372
    - INF-681
  objective: []
  time: []
---

# Game: Before Your Eyes — the first coastal memory on PS VR2

The [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary)
distinguishes the player's confirmation, what is aimed at, and
which current scene accepts that input.

## Analysis scope

- Version / ruleset: English commercial PlayStation 5 digital
  release from 10 March 2023 with the required PS VR2 headset.
  Ordinary eye-detection play with the headset active after
  setup. The captured software revision and tracking parameters
  are unverified.
- Structured analysis target: `PLAT-PLAYSTATION-5`, with PS VR2
  required. PS VR2 is a mandatory accessory of this release.
  The original 2021 PC and later mobile versions are outside
  this comparison.
- Primary decision loop: align the headset-directed view with
  the eye symbol at the start of the first memory and blink to
  reveal the coast. Turn the head to inspect the sea and sun.
  Watch for the separate metronome symbol. Once it appears,
  holding off on blinking keeps the current scene going.
  A detected blink advances to the next beach vignette.
- Entry and exit: start after the boat introduction and title
  when the first memory's eye symbol is available. End when the
  pink sky, beach and the seated woman with the umbrella in the
  following vignette become visible. No interaction in that
  vignette is needed to complete this observation.
- Included: head-directed camera orientation, the visible
  eye target and blink opening, the initial live coastal view,
  later skip readiness, staying after readiness, and the
  blink-driven replacement of that view. The two traces use
  different amounts of the available scene before the cut.
- Excluded: calibration tuning, controller alternative, boat
  tutorial authority, later targeted objects and branches,
  replay controls, chapter selection and full-story endings.
  The exact recognition interval, maximum possible linger,
  automatic fallback and branch persistence are unverified.
- Direct-play status: no researcher execution. First-party
  release and control descriptions, written PS VR2 play
  testimony and two independent headset captures are used.
  Frames and visible captions were reviewed silently in the
  background. Neither headset tracking samples nor game
  inputs were directly recorded by the researcher.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| BYE-001 | The commercial PS5 release requires PS VR2. After startup, head movement controls the view and a detected real blink can commit an interaction without a controller button. | Observation | Direct | High | P1; P2 |
| BYE-002 | At the first memory's dark entry, the eye symbol identifies a directed interaction. Align and blink to reveal the daylight coastal view in growing visible patches. | Observation | Corroborated | High | P2; P3; W1 8:24–8:30; W2 7:10–7:15 |
| BYE-003 | Looking up reveals the sun and looking back reveals the water and sails in the same memory. Orientation changes do not themselves move the scene forward. | Observation | Corroborated | High | P2; P3; W1 8:29–8:38; W2 7:15–7:23, 7:27–7:32 |
| BYE-004 | Once the coast is visible, its initial content runs before the metronome appears. The metronome is a distinct readiness cue for a scene cut, even during the current dialogue. | Observation | Corroborated | High | P3; P4; W1 8:29–8:41; W2 7:15–7:25 |
| BYE-005 | The current scene can continue after the metronome appears. A detected blink at this boundary replaces the daylight coast with the next pink-sky beach scene. No targeting of the metronome is required by the published rule. | Observation | Corroborated | High | P3; W1 8:40–8:52; W2 7:25–7:43 |

## Basic data

- Release / origin: GoodbyeWorld Games, published by Skybound
  on 10 March 2023 on PS5 with PS VR2. The 2021 copyright
  date in the Store is not the PS5 port release date.
- Platform or physical form: commercial digital PS5 game,
  headset required, seated one-player mode. The Store marks PS
  VR2 Sense controllers optional; the analysis uses the eye-
  detection mode and no controller commitment after startup.
- Mechanical family: `FAM-017`, ordered dependency sequencing.
  The first addressed reveal comes before the available
  continuation cue, and the cut follows that cue and an input.
- Sources accessed 2026-12-01.

### Sources and limits

- **P1:** [PlayStation Store product UP2908-PPSA13412_00-BEFOREYOUREYESVR](https://store.playstation.com/en-us/product/UP2908-PPSA13412_00-BEFOREYOUREYESVR).
  Digital product, release date, hardware requirements, seated
  mode and optional controllers. Its camera description is
  marketing language, not evidence for a specific sensor path.
- **P2:** [Graham Parkes on PlayStation.Blog](https://blog.playstation.com/2023/02/23/a-closer-look-at-ps-vr2-narrative-adventure-before-your-eyes-ahead-of-its-march-10-launch/),
  23 February 2023. The game's writer and co-director identifies
  tracked head control and blinking as distinct inputs for the
  PS VR2 edition.
- **P3:** [PlayStation.Blog's Japanese PS VR2 play report](https://blog.ja.playstation.com/2023/03/23/20230323-beforeyoureyes/),
  23 March 2023, sections one through three. Firsthand play
  distinguishes the aligned eye marker from the metronome
  and identifies the introductory coastal memory. Its later
  story assertions are outside the scope.
- **P4:** [2021 interview with the GoodbyeWorld creators](https://primagames.com/featured/before-your-eyes-interview-goodbyeworld-games).
  The creators explain why the metronome separates the initial
  part of a scene from the portion players can cut short. This
  is evidence for the design rationale only. P3 and both
  headset witnesses establish the PS VR2 sequence independently.
- **W1:** [A Wolf in VR's launch-era PS VR2 playthrough](https://www.youtube.com/watch?v=l2qoARhHPxE&t=502s).
  The eye opens the blue water view. Visible captions continue
  after the metronome becomes available at about 8:40. Black at
  about 8:46 gives way to the pink sky and umbrella vignette.
  Captions, not soundtrack or commentary, support the mid-
  dialogue observation.
- **W2:** [Broman Entertainment's independent PS VR2 playthrough](https://www.youtube.com/watch?v=D0BuFbbswQA&t=430s).
  Selects eye detection in the setup. The eye marker at about
  7:10 opens the blue view. A metronome is visible around
  7:25 and still present at 7:36 while the view moves. The next
  pink sky appears after black around 7:37–7:38. Both runs
  corroborate the same order. Timestamps locate evidence,
  rather than specify rules, input latency or a minimum time.

## Mechanical decomposition

### Action Genes

- `ACT-970`: use one detected eyelid closure and reopening as
  the commitment input. In this episode it first acts on the
  addressed eye marker and later advances during readiness.
  The same physical gesture can be spontaneous. BYE-001,
  BYE-002, BYE-005.
- `ACT-971`: turn the headset-directed view, keeping the
  narrative viewpoint anchored in the scene. Looking from sea
  to sun is a separate action from closing the eyes, and
  looking itself need not trigger the cut. BYE-001, BYE-003.

### System Behaviour Genes

- `SYS-2119`: dispatch the detected blink according to current
  interaction state. The opening blink is addressed to a marker
  to reveal the scene. After the automatic readiness event, the
  next recognized blink cuts to the authored successor without
  a target selection. The current material can continue in the
  meantime. BYE-002, BYE-004, BYE-005.

### Constraint Genes

- None separately encoded. The addressed reveal and input
  availability are distinct stages of SYS-2119.

### Information Genes

- `INF-372`: the eye symbol identifies the current addressed
  local interaction before it is committed. It is available
  against darkness at the first opening. BYE-002.
- `INF-681`: the metronome signals that the next recognized
  blink can advance the scene. Its appearance communicates a
  new input meaning independently of the eye hotspot. The
  rotating hand is not an evidenced music judgment or a
  remaining-time display. BYE-004, BYE-005.

### Objective Genes

- None separately encoded. Seeing the successor establishes
  the research boundary and is not a scored scene objective.

### Time Genes

- None separately encoded. The scene's post-readiness retention
  belongs to SYS-2119. No deadline or rate alteration is inferred.

## Reproducible transitions

| Before | Input or event | Observed result | Claim |
| --- | --- | --- | --- |
| Dark opening with addressed eye marker | Orient to the marker, then blink | The blue coast expands into view from the interaction | BYE-001, BYE-002 |
| Coastal view, advance cue absent | Look up and back toward the horizon | View changes within the same scene | BYE-003 |
| Coast established | Let initial scripted material continue | The metronome appears without leaving the scene | BYE-004 |
| Cue visible with pending coastal material | Continue looking without committing the cut | The sea and current material remain. The cue can stay visible while the head turns | BYE-005 |
| Cue visible after a longer or shorter stay | Blink | The view goes dark, then the following pink sky and beach appear. It is not a scored response to the pendulum | BYE-005 |

## Strategic and experiential structure

The player can inspect a new part of the current view while
the narrative proceeds. After the metronome appears, blinking
chooses how much more of the current vignette to experience,
within the limits of the watcher's ordinary physical blinking.
The two runs show a different length of observable linger.
The early cut does not require pointing the head at the
metronome's pendulum.

## Replay and variation

The captures open the same coastal view, expose the same readiness
cue, and reach the same following vignette with different linger
durations. Calibration, forced advancement after a very long
wait and backward navigation in a later playthrough would need
separate scoped evidence.

## Adjacent systems and history

Ocarina of Time displays a context marker before a legal local
command. That explains the shared information role of the eye
symbol. The metronome conveys the availability of a distinct
scene-wide transition. A timed Shenmue prompt solicits a specific
temporary button and can register a failure; the supported
coastal rule can remain active during a longer look. This
retail PS VR2 view also differs from a desktop pointing device.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-970`, `ACT-971` | recognized eye closure and reopening, tracked head orientation and anchored view |
| System Behaviour | `SYS-2119` | addressed reveal, automatic readiness, continuing scene and authored cut |
| Constraint | none | resolved within interaction state |
| Information | `INF-372`, `INF-681` | eye target and metronome |
| Objective | none | successor arrival marks the research boundary |
| Time | none | voluntary hold duration, with no measured deadline |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `783` (`GAME-0001`–`GAME-0783`).
- Exact genome matches: none.
- Tied near matches: `GAME-0629` — Dark Cloud (`1 / 13 = 0.076923`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0629` — Dark Cloud | A contextual mark previews the current available interaction | Dark Cloud addresses fixtures and opens paths in a mobile dungeon with inventory and floor state. Before Your Eyes uses head orientation and a tracked blink, then arms a separate cut between memories. | Near, `1 / 13 = 0.076923` |

### Preserved research notes

- New genes: ACT-970, ACT-971, SYS-2119, INF-681.

## Taxonomy impact

- One active definition is reused and four are added. The role
  of the eye marker is distinct from the readiness of an
  untargeted cut. Camera motion and eyelid closure are separate
  action channels.

## Negative results

- The metronome does not establish a scored timing objective.
- Turning the viewport does not establish controllable actor
  locomotion, vulnerable-body collision or a teleport.
- The coast-to-beach cut does not establish an adjustable system
  clock, a backward jump or a permanent branch choice.

## Delta summary

## New facts

- [Observation | Corroborated | High] The addressed eye opens
  the earliest memory. A separate later cue permits a scene cut
  while the vignette still has material.
- [Observation | Corroborated | High] Both captures keep the
  blue coastal view beyond initial readiness and then see
  the pink beach sequence.

## New genes

- [Observation | Corroborated | High] Blink confirmation, anchored
  view orientation, phase-dependent blink dispatch, and global
  advance readiness have independently observed roles.

## New combinations

- [Observation | Direct | High] No verified proper-subset
  combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_525`
  adds four definitions while preserving earlier IDs and signatures.

## New questions

- When does the game identify a closure as one accepted blink?
- Does a very long uninterrupted stay alter advance eligibility
  after the observed scene's available material ends?

## Next recommended game

- [Hypothesis | Limited | Medium] GAME-0785 Kid Icarus: Of Myths and
  Monsters on the North American Game Boy cartridge. Follow
  a bounded part of the opening climb. Review the homepage
  examples at the recorded 785-game threshold.

## Why this game

- [Observation | Corroborated | High] The first minutes separate
  focusing and confirming a local interaction from committing a
  ready narrative cut. Keeping the view open carries an immediate
  experiential consequence without adding a score or survival meter.
