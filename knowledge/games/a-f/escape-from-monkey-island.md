---
game_id: GAME-0977
slug: escape-from-monkey-island
game_title: Escape from Monkey Island
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-341
  system:
    - SYS-112
  constraint:
    - CON-985
  information:
    - INF-820
  objective:
    - OBJ-426
  time:
    - TIM-061
---

# Game: Escape from Monkey Island — Ready one temporary tool and choose the story-closing target

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The prologue fixes Guybrush to the mast but leaves short local
movements and contextual commands. The brazier changes the
available objects. A momentarily held coal changes the verbs.
Choosing the loaded cannon then advances the story.

## Analysis scope

- Version / ruleset: original English North American Windows
  CD-ROM retail release, November 2000, `PLAT-WINDOWS-PC`.
  Start a new game and use the first playable ship scene.
- Entry: Guybrush is tied to the mast. He can take short
  steps around it, inspect scene objects and use his feet.
  The brazier is upright and the coal is still inside it.
- Primary decision loop: move to expose a useful command,
  commit the brazier interaction to make a separate pile,
  ready a coal with the feet and turn to the intended target
  before that short hold is lost. Select the named command
  and observe the scripted effect.
- Exit: the ship interaction has triggered its scripted
  resolution and ordinary local control returns on
  Mêlée Island in the first act.
- Included: contextual command identification, mast-bound
  movement, exposing and readying a scene object, brief
  availability for the next use, loaded-target selection
  and the prologue-to-Act-I transition.
- Excluded: alternate-target outcomes beyond the evidence,
  duration of the ready hold in frames, exact movement
  bounds, version-specific key remapping, the mansion
  catapult puzzle, later inventory and dialogue systems,
  and ports or compatibility-wrapper differences.
- Direct-play status: no independent Windows CD-ROM run.
  A recorded PC playthrough shows the prompts, success
  and successor. The original Windows manual and strategy
  guide corroborate the controls and required operation.
  Contemporary PC guides report the missed timing window.
  The capture does not show the executable checksum.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| EMI-001 | LucasArts released the full commercial PC edition in North America in November 2000. The original manual describes installation from CD. | Confirmed | Corroborated | High | P1, S1 |
| EMI-002 | The tied actor moves around the mast. Current scene and facing affect which named actions the sentence lines offer. Selection precedes commitment. | Confirmed | Corroborated | High | P1, R1 |
| EMI-003 | Using the brazier knocks it over and exposes an addressable pile. A separate pickup puts a coal at the feet and substitutes coal-use commands for inspection. | Confirmed | Corroborated | High | P2, R1, S2 |
| EMI-004 | The prologue solution commits the kick command naming the loaded cannon. Other listed targets do not certify completion. The accepted command initiates the scripted ship resolution while the actor is still tied. | Confirmed | Corroborated | High | P2, R1, S2, S3 |
| EMI-005 | Delaying the addressed use too long causes Guybrush to release the coal. The precise time threshold is unmeasured. | Confirmed | Corroborated | Medium | P2, S2, S3 |
| EMI-006 | The scripted ship resolution leads to the Act I title and then playable control outside the governor's mansion on Mêlée Island. | Confirmed | Corroborated | High | R1, S2 |

## Basic data

- Release / origin: LucasArts developed and published the
  original North American Windows release.
- Mechanical family: `FAM-017`, ordered dependency
  sequencing. The brazier exposes the needed input.
  Readying it enables the target command. Only the
  accepted pairing resolves the prologue.
- Primary sources:
  - **P1** [LucasArts Windows manual](https://www.mocagh.org/lucasfilm/mi4-manual.pdf),
    CD installation, character movement and the sentence
    line, cycling and explicit command execution.
  - **P2** [Pack-in Prima quick-path guide](https://mocagh.org/lucasfilm/mi4-hintbook.pdf#page=2),
    the opening brazier, coal, prompt timing and loaded
    cannon sequence, followed by the first island chapter.
- Recorded play:
  - **R1** [GAMESPUB's PC playthrough](https://www.youtube.com/watch?v=Q0qpU2VkA9I&t=236s).
    At 3:56 the tied actor can address several objects.
    At 4:21–4:29 the cannon near the alternate position has
    a different label from the loaded one. At 4:41 the
    tipped brazier has spilled the coals. At 4:50 the pile
    can be inspected. By 4:54 the foot-held coal changes
    the sentence list. At 4:56–4:57 the grate and pirate
    remain alternative targets and the loaded cannon command
    becomes highlighted. The scene leaves the command list
    at 4:58. The scripted impact is visible by 5:08.
    The Act I title appears at 5:42, followed by arrival.
    At 10:13, selectable dialogue outside the mansion confirms
    player control in the successor scene.
- Secondary sources:
  - **S1** [MobyGames release chronology](https://www.mobygames.com/game/2606/escape-from-monkey-island/releases/),
    original retail release and distinction from the later ports.
  - **S2** [Kete's December 2000 Windows walkthrough](https://gamefaqs.gamespot.com/pc/913819-escape-from-monkey-island/faqs/10140),
    mast and pickup behaviour, delayed drop and first
    playable mansion exterior.
  - **S3** [Timber's Windows walkthrough](https://gamefaqs.gamespot.com/pc/913819-escape-from-monkey-island/faqs/9612),
    the loaded target and involuntary release when the hold lasts too long.

## Mechanical decomposition

### Action Genes

- `ACT-008`: sidestep around the mast to change the
  addressed part of the deck. Claim EMI-002.
- `ACT-341`: commit the current authored local command
  to tip the brazier, ready the coal or address a visible
  target with the held coal. Claims EMI-003–EMI-004.

### System Behaviour Genes

- `SYS-112`: the accepted brazier use leaves a new,
  separately selectable pile on the deck. Claim EMI-003.

### Constraint Genes

- `CON-985`: the prologue-closing use needs the loaded
  cannon target. The interface exposes other addresses
  for the same ready object. Claim EMI-004.

### Information Genes

- `INF-820`: actor orientation changes the available
  lines. Readying the coal exposes commands containing
  both that object and a target. Claims EMI-002–EMI-004.

### Objective Genes

- `OBJ-426`: resolve the opening's authored interactions
  and closing sequence through the first playable state
  of Act I. Claims EMI-004 and EMI-006.

### Time Genes

- `TIM-061`: the coal is a brief ready state. Delaying
  its use causes involuntary release according to the
  PC guides. Claim EMI-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Tied actor and upright brazier | Move around the mast until the brazier can be addressed, then use it | The brazier tips over and the coal pile becomes a separate scene address | EMI-002, EMI-003 |
| Coal pile exposed | Commit pickup at the pile | The actor readies one coal with the feet and the sentence line offers coal actions | EMI-003 |
| Coal readied and wrong side of the mast | Turn toward the loaded target and cycle the current commands | The loaded cannon becomes an addressable target. Changing the highlight alone leaves the scene open | EMI-002, EMI-004 |
| Coal readied | Delay addressed use until the temporary hold expires | The actor releases the coal without that use. This branch is documented by the PC guides | EMI-005 |
| Coal still available and loaded cannon command selected | Commit the selected command | The scripted ship sequence starts and the game reaches playable Act I | EMI-004, EMI-006 |

## Strategic and experiential structure

The player works out which operations are locally available,
then changes the scene so a new operation can appear. Ready
the object only after identifying the useful target, because
the window starts with pickup. The list identifies possible
actions and the story advances when the required one resolves.

## Replay and variation

Start at the first interactive mast scene. Turn around it
and compare the look commands on each side. Use the brazier
and compare its new address with that of the pile. Pick up a
coal, compare the new list at two positions and select the
loaded cannon line. On a separate attempt, the guides
suggest delaying with the coal readied to check involuntary
release. The successful recording alone cannot measure
the expiry threshold or the outcome of every other target.

## Adjacent systems and history

The Windows manual covers direct character controls and
a separate inventory view. The tied scene uses short
local movement and a temporary object. The mansion
catapult and its distraction chain belong to Act I and
are outside this prologue stop point. Steam offers a
legitimate later download of the title.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-341 | Move around the mast and commit the currently addressed interaction |
| System Behaviour | SYS-112 | Expose a new pile as a separately selectable object after tipping the brazier |
| Constraint | CON-985 | Address the loaded fixture with the temporarily ready tool |
| Information | INF-820 | Rebuild command sentences from current position, facing and held state |
| Objective | OBJ-426 | Resolve the prologue into the first playable successor act |
| Time | TIM-061 | Use the temporarily ready object before it is involuntarily released |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `976` (`GAME-0001`–`GAME-0976`).
- Exact genome matches: none.
- Tied near matches: `GAME-0928` — Crow Country (`3 / 12 = 0.250000`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Crow Country (GAME-0928)](../a-f/crow-country.md) | ACT-008, ACT-341, SYS-112 | Crow Country times filtration to reveal a reflection clue, then acquires a separate key and opens a matching gate. Escape from Monkey Island exposes an expendable scene tool and uses a time-limited hold and a named fixture state to close the prologue. | Near, `0.250000`. |

## Taxonomy impact

- Add `CON-985`, `INF-820` and `TIM-061`. Reuse four
  existing genes. See [Taxonomy Change 713](../../../research/taxonomy-changes/TAXONOMY_CHANGE_713.md).
- No supported combination subset.

## Negative results

- Tipping the brazier does not itself select a coal.
- Multiple highlighted targets are visible before the
  accepted command. Merely highlighting it does not resolve
  the opening.
- The successful footage does not establish what every
  wrong-target kick does or measure the hold duration.

## Delta summary

Expose the coal pile, ready one coal and use the changing
sentence line to address the loaded target. The script
resolves the ship scene and opens the first act.

## New facts

- [Confirmed | Corroborated | High] Turning at the mast
  exposes different command lines. Brazier use exposes
  the separate pile and coal pickup replaces inspection
  commands with object-to-target operations (EMI-002–EMI-003).
- [Confirmed | Corroborated | High] The loaded-target
  command starts the scripted route into Act I (EMI-004, EMI-006).
- [Confirmed | Corroborated | Medium] A readied coal is
  released when held too long, as recorded in the guides (EMI-005).

## New genes

- [Observation | Corroborated | High] `CON-985`,
  require the loaded fixture state for the closing use.
- [Observation | Corroborated | High] `INF-820`,
  rebuild selectable command sentences from facing and
  transient object readiness.
- [Observation | Corroborated | Medium] `TIM-061`,
  involuntary release at the end of a temporary hold.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_713`
  records three additions and four reuses.

## New questions

- How long is the ready hold in the exact retail executable?
- Which alternative kick commands consume the ready state,
  and do any have a persistent local outcome?
