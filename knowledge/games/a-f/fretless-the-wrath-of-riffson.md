---
game_id: GAME-0835
slug: fretless-the-wrath-of-riffson
game_title: "Fretless – The Wrath of Riffson"
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-065
    - ACT-222
    - ACT-1012
  system:
    - SYS-165
    - SYS-358
    - SYS-2204
    - SYS-2205
  constraint:
    - CON-043
  information:
    - INF-061
    - INF-142
  objective:
    - OBJ-029
  time:
    - TIM-051
---

# Game: Fretless – The Wrath of Riffson

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: the commercial English Windows Steam
  launch on July 17, 2025, app 2429050. A PC recording
  published on release day witnesses this starting encounter.
  The executable, depot revision and device were not checked.
  The recording shows gamepad prompts.
- Structured target: PLAT-WINDOWS-PC, the first scripted
  single-Percushroom lesson outside Rob's home, with the
  starting Acoustic Guitar. The monster interrupts the
  dialogue with Doctor Strum.
- Entry: the first draw tutorial, Rob at 100 health and
  the Percushroom at 70. Follow the tutorial prompts to
  submit and execute the first riff.
- Primary decision loop: read the available riffs and the
  enemy's next move. Arrange an eligible subset, confirm
  Shred and respond to the live attack highlights. Time a
  block during the enemy's turn or absorb its hit with
  previously built shield. Repeat with the next hand.
- Exit: the Percushroom is defeated and normal dialogue
  with Doctor Strum resumes. Stop before opening a chest
  or entering the following forest encounter.
- Included: six drawn riffs, a three-riff submission cap,
  provisional target assignments, committed resolution,
  attack timing, enemy intent, a reactive block and shield
  lasting through the enemy reply.
- Excluded: later guitar passives, modifying a riff or
  building a deck outside battle, Crescendo, consumables,
  multiple enemies, boss rules, alternate accessibility
  and calibration, demo and later patches.
- Potential scoped modules: test Crescendo as a later
  rhythm attack or compare how multi-target riffs branch
  in a two-enemy encounter.
- Direct-play status: no personal Windows session, input
  trace or executable inspection. The release-day PC
  encounter was examined as silent frames in the
  background. The displayed tutorial explains the beat
  input. Audio cadence and exact windows were not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `FR-001` | The commercial Windows Steam release is dated July 17, 2025. W1 identifies the full PC game and was posted on launch day. | Observation | Corroborated | High | P1, P2, W1. |
| `FR-002` | The lesson presents six riffs per turn and allows up to three in the Arrangement Bar. Targeted riffs carry the chosen recipient and Shred sends the staged list into execution. | Observation | Corroborated | High | P1 announces riff-deck combat, W1 3:16–3:30, 3:47–4:12 and 4:29–4:40. |
| `FR-003` | Yellow marks the timed attack opportunity, green the accepted bonus. The first Bounding Impact takes enemy health from 70 to 58. Its later card view states base damage 8. | Observation | Direct | High | W1 3:30–3:41 and 4:34–4:36. |
| `FR-004` | The red note forecasts a 5-damage attack. The first enemy reply takes Rob from 100 to 95. The taught reactive block shows Blocked and takes him from 95 to 93. | Observation | Direct | High | W1 3:41–3:55 and 4:16–4:27. |
| `FR-005` | Harmonic Guard adds a separate 10 shield. A later five-point hit leaves 5 shield and health at 93. Remaining shield disappears at the following turn boundary. | Observation | Direct | High | W1 4:33–4:52. |
| `FR-006` | A later sequence executes attacks against the remaining 25 health. The final observed Bounding Impact defeats the target. The combat interface closes while a guard riff was still queued and dialogue resumes. | Observation | Direct | High | W1 4:52–5:13. |

## Basic data

- Origin: Ritual Studios. The contemporary launch
  announcement identifies the release date and platform.
- Family: FAM-010. The input opportunities within a turn
  depend on the live execution phase and its timing cues.
- P1: [Steam commercial Windows listing](https://store.steampowered.com/app/2429050/Fretless_-_The_Wrath_of_Riffson/).
  It separates the commercial release from its demo and
  names turn-based riff attacks.
- P2: [Ritual Studios' release announcement](https://steamcommunity.com/app/2429050/announcements/).
  The July 17 launch and July 29 patch are separate posts.
  This study uses the witness recorded around launch.
- W1: [Zoddronite's release-day PC walkthrough](https://www.youtube.com/watch?v=9kyxpNSHucE&t=194s).
  The full-game recording shows the opening tutorial and
  handback. The inspected frame sequence starts at 3:14
  and continues until Doctor Strum speaks again by 5:13.

## Mechanical decomposition

### Action Genes

- `ACT-065`: select a held riff, confirm its legal
  recipient when requested and put it in the Arrangement
  Bar. The bar shows Undo and the selection remains
  provisional until Shred. `FR-002`.
- `ACT-222`: perform the separate timed input while
  an already selected riff animates. The lesson teaches
  the yellow flash and displays the successful green
  response. `FR-003`.
- `ACT-1012`: tap the taught block input to the
  attacking opponent's highlight during its own turn.
  This is independent of placing Harmonic Guard in a
  friendly arrangement. `FR-004`, `FR-005`.

### System Genes

- `SYS-2204`: Shred executes the staged list in order.
  One witnessed list uses Acoustic Blast, Harmonic
  Guard, then Bounding Impact. A later lethal sequence
  ends combat before the trailing guard resolves.
  `FR-002`, `FR-005`, `FR-006`.
- `SYS-358`: attack-time success enhances the chosen
  riff's effect. Bounding Impact lists 8 and the first
  successful timing sample deals 12. A later unenhanced
  impact shows 8. No universal damage multiplier is
  inferred. `FR-003`, `FR-006`.
- `SYS-2205`: a successful reactive block reduces the
  pending hit and may still leave health damage. The
  taught block loses 2 from a nominal 5 attack. The
  frames do not establish a separate perfect tier.
  `FR-004`.
- `SYS-165`: ordinary incoming damage consumes
  temporary shield before health. Harmonic Guard
  creates 10 shield, a hit takes 5 shield without
  reducing health and the remainder clears by the next
  player turn. `FR-005`.

### Constraint Genes

- `CON-043`: the tutorial presents a visible draw
  of six riffs and an arrangement limited to three
  per turn. This scope does not verify the draw-pile
  recycling algorithm. `FR-002`.

### Information Genes

- `INF-061`: a red note with 5 forecasts the category
  and magnitude of the next hostile attack before
  Rob submits. `FR-004`.
- `INF-142`: the yellow acting character marks the
  timing, the green flash confirms accepted timing
  and Blocked reports the defence. Use this reactive
  feedback apart from the forecast number. `FR-003`,
  `FR-004`.

### Objective and Time Genes

- `OBJ-029`: defeat the sole required Percushroom
  before Rob is defeated. Doctor Strum's dialogue resumes.
  `FR-006`.
- `TIM-051`: alternate the discrete planning and
  hostile action phases. Live timed inputs occur during
  selected riff playback and the enemy's attack.
  `FR-002`–`FR-005`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| First hand, opponent health 70 | Stage Bounding Impact, confirm Shred, tap at yellow | Green confirms the successful input, then 12 damage leaves 58 | A chosen riff and its execution timing are distinct | `FR-002`, `FR-003` |
| Second opponent reply, Rob health 95, red note shows 5 | Time the reactive block to the enemy's yellow highlight | The interface reports Blocked. Rob reaches 93 after the hit | Accepted reactive defence can leave residual damage | `FR-004` |
| Later player phase, Percushroom health 49 | Commit Acoustic Blast, Harmonic Guard and Bounding Impact in that order | Attacks reduce the enemy to 25, and a 10 shield is ready for the next reply | The arranged riffs execute before a surviving enemy acts | `FR-005` |
| Rob health 93, shield 10 | Receive the pending five-point reply | Shield falls to 5 and health stays 93. Shield clears before the new hand | Shield is consumed before health and expires at the turn boundary | `FR-005` |
| Final arrangement contains two attacks and a trailing guard | Confirm Shred | A lethal impact removes the sole enemy and the battle interface closes before another turn | A lethal riff settles the encounter within the prepared sequence | `FR-006` |

## Strategic and experiential structure

The visible intent helps decide whether to spend an
arrangement slot on shield or choose another attack.
Choosing attacks determines the opening effects. The
timed input modifies them once playback has started.
A timed block helps conserve health during the enemy
reply even when no shield was prepared.

## Replay and variation

- Fixed for this lesson: first Percushroom, first
  in-game instructions, six-riff draw and three-riff
  maximum in the observed configuration.
- Variable: the arranged subset and targets, execution
  timing, shield and health at each handoff.
- No claim about later instruments, repeated-deck draw
  order, damage rounding or general blocking percentages.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-065`, `ACT-222`, `ACT-1012` | draft a riff, time the chosen action, time an enemy-phase block |
| System | `SYS-165`, `SYS-358`, `SYS-2204`, `SYS-2205` | temporary shield, attack bonus, ordered execution and reactive mitigation |
| Constraint | `CON-043` | six visible riffs and at most three staged |
| Information | `INF-061`, `INF-142` | attack intent 5, yellow timing and green confirmation |
| Objective | `OBJ-029` | sole Percushroom defeated before Rob |
| Time | `TIM-051` | discrete turns and live windows inside execution |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `834` (`GAME-0001`–`GAME-0834`).
- Exact genome matches: none.
- Tied near matches: `GAME-0811` — Mario & Luigi: Partners in Time (`5 / 21 = 0.238095`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0811` — Mario & Luigi: Partners in Time | `ACT-222`, `SYS-358`, `INF-142`, `OBJ-029`, `TIM-051`: a finite fight combines discrete commands, live cues and execution-sensitive effects. | Partners in Time selects a command and executes jump or shell patterns while separate defensive responses depend on the paired characters. Fretless stages a limited set of riffs, reads a numeric attack intent and can layer an expiring shield over a partial rhythmic block. | Near, `0.238095` |

## Taxonomy impact

Reuse nine definitions. Add the specific block command,
the committed riff list's lifecycle and reactive partial
damage reduction. See
[TAXONOMY_CHANGE_575](../../../research/taxonomy-changes/TAXONOMY_CHANGE_575.md).

## Adjacent systems and history

The commercial game has later riffs, linked effects,
instrument changes and Crescendo. This scope is the
first regular riff and defence lesson only.

## Delta summary

Add the first commercial Windows battle, a reviewed
bilingual presentation and one illustration of the
successful timing of an acoustic riff.

## New facts

- The first Bounding Impact earns bonus damage after
  a distinct timing input on a chosen riff.
- Timed blocking and temporary shield are separate.
  One reduces a hostile hit, while the other absorbs
  damage as a numbered resource.

## New genes

- `ACT-1012`, `SYS-2204` and `SYS-2205`.

## New combinations

- None. No verified combination is a proper subset of this
  genome.

## Taxonomy changes

- Three operational definitions accepted as described above.

## Negative results

- No verified depot, input frame counts, universal attack
  multiplier, universal block percentage, perfect tier
  or damage-rounding rule.
- No inferred ordering or effects for later instruments
  and no inferred deck-exhaustion algorithm.

## Follow-up

Compare an explicit later Crescendo sequence with the
ordinary timing bonuses of this lesson.
