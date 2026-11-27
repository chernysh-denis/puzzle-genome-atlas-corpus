---
game_id: GAME-0773
slug: loom
game_title: "Loom"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-341
    - ACT-532
  system:
    - SYS-2103
    - SYS-2104
  constraint:
    - CON-911
  information:
    - INF-674
  objective:
    - OBJ-387
  time:
    - TIM-002
---

# Loom

## Analysis scope

- Version / ruleset: English-language commercial MS-DOS disk release,
  1990, displayed in EGA, with Practice proficiency and mouse input.
  Later CD-ROM and other platforms belong to separate editions. The
  witnesses do not authenticate the installed binary or DOS environment.
- Structured analysis target: `PLAT-DOS`. See the
  [platform metadata](../../platforms/games.json).
- Entry: recover control in the Elders' sanctuary after the Elders
  leave and the distaff and closed swan's egg are both on the floor.
- Primary decision loop: pick up the distaff to gain the note interface.
  Address the egg and approach it until its name appears. Examine it to
  learn Opening. Repeat E C E D on the distaff while the egg is selected.
- Positive exit: the egg opens and Hetchel emerges in bird form. Stop at
  the ensuing conversation. The later departure from the island is outside
  this local objective.
- Negative branch: addressing the egg to examine it supplies the phrase;
  the shell stays closed. A partial response has not completed the draft.
  The manual documents Esc to cancel partial entry and deselect a target.
  No wrong-note, out-of-range or cancel input was personally tested.
- Included: contextual pickup and examination, named reachable object,
  available notes, four-note discovery and entry, Practice's readout and
  replay action, and the opening state change.
- Excluded: the opening tribunal's scripted transformation, launch copy
  protection, reversing other drafts, individual sound-device output,
  other puzzles, the ending and later ports. Standard and Expert are
  compared only to explain which aids belong specifically to Practice.
- Direct-play status: no personal execution or input trial of the DOS
  release. The original-edition accounts and manuals accompany an English
  EGA recording with a Practice readout. A second EGA recording in Spanish
  and Expert corroborates hatching via the distaff with the aid absent.
  Only background frames were inspected, with audio muted.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| LOOM-001 | Lucasfilm Games released this adventure in 1990. The DOS disk release includes the IBM/Tandy display option for EGA and the original proximity-based mouse interaction. | Confirmed | Corroborated | High | P1; P2 pp. 4–6; P3 pp. 1–3; R1 pp. 47–49 |
| LOOM-002 | Bobbin starts this playable stretch without the distaff interface. Picking up Atropos's dropped distaff adds the distaff and the initial C, D and E note positions in Practice. | Observation | Corroborated | High | P2 pp. 5–6; W1 07:48–07:57 |
| LOOM-003 | The object icon can appear before arrival. Its displayed name indicates that Bobbin is close enough to examine or play a draft on the target. Double-clicking the egg, or clicking its icon, invokes examination while in reach. | Observation | Corroborated | High | P2 pp. 5–6; W1 07:58–08:01 |
| LOOM-004 | Examining the egg discloses Opening as E C E D, with illuminated note positions and the cumulative four-note record in Practice. The shell remains intact after the demonstration. | Observation | Corroborated | High | P2 pp. 4, 6; R1 p. 48; W1 08:00–08:08 |
| LOOM-005 | The player may enter the notes in order or click the Practice box to replay the recorded notes. Standard retains the lit positions and staff without the box; Expert suppresses the heard-note indications and staff. | Confirmed | Corroborated | High | P2 pp. 4, 6; W1 08:08–08:14; W2 09:58–10:08 |
| LOOM-006 | Completing Opening against the held egg target opens the shell and reveals Hetchel as a bird. Selecting the egg or observing the reference alone has not achieved that result. | Observation | Corroborated | High | P2 p. 6; W1 08:00–08:24; W2 09:58–10:20 |
| LOOM-007 | The manual provides Esc for deselection and for stopping a partly entered draft. The witnessed reference remains ready after its playback ends while Bobbin waits for the next command. This does not establish every wrong-note or cancellation outcome. | Observation | Corroborated | High | P2 p. 6; W1 08:04–08:09 |

## Basic data

- Developer and original publisher: Lucasfilm Games. Design: Brian Moriarty.
- Commercial target: English original MS-DOS disk game, EGA output, 1990.
- Mechanical families: FAM-012 and FAM-013. Reuse a discovered musical
  sequence on a world fixture after acquiring the necessary instrument.
- Sources checked 2026-11-27.

### Sources and limits

- P1. [Lucasfilm's retrospective on Loom](https://www.lucasfilm.com/news/lucasfilm-games-rewind-loom/),
  published 16 July 2024. Establishes the 1990 title and the distaff-based
  interaction design.
- P2. [Lucasfilm Games' original manual](https://www.mocagh.org/lucasfilm/loom-manual.pdf),
  pp. 4–6. Explains modes, what the item icon and name mean, how to
  operate the distaff, and the sequence of sanctuary actions.
- P3. [Lucasfilm Games' IBM/Tandy reference card](https://www.bestoldgames.net/download/games/loom/loom-dos-refcard.pdf),
  pp. 1–3. Original PC documentation specifying EGA and mouse input.
- R1. [Dragon #159, The Role of Computers, July 1990](https://pied.nu/dragon/files/Drmg159.pdf),
  pp. 47–49. The reviewers identify their MS-DOS EGA setup and identify
  E C E D as an Opening sequence already printed in the Book of Patterns.
  The period review is firsthand corroboration for the commercial DOS
  edition and the fixed opening phrase.
- W1. [World of Longplays' original EGA walkthrough by puttputt131](https://www.youtube.com/watch?v=FoqOUMNwndY).
  The capture is labelled original EGA and identifies Game Blaster audio.
  At 07:52–07:55 Bobbin picks up the distaff. At 07:59 the egg icon is
  visible before its name. By 08:04.5 the box shows E C E D. Near 08:09
  the pointer comes to the box, followed by the successive E, C, E and D
  distaff highlights. The hatch starts near 08:15 and Hetchel speaks
  as a bird. The channel gives a general save-state disclaimer.
- W2. [Atrapa2Games' Spanish EGA DOS capture](https://www.youtube.com/watch?v=rINGNPabpqE).
  The description identifies Expert and physical DOS hardware. Around
  09:58–10:02 the target is named and examined. Around 10:06 onward
  the distaff lights during entry and hatching follows around 10:10.
  The mode lacks the staff and box in this trace. It corroborates the
  opening state change, not the English Practice display or sound.

## Mechanical decomposition

### Action Genes

- `ACT-341`: pick up the dropped distaff and examine a reachable named
  egg in the sanctuary. The first action adds the instrument; the
  second action calls up its local clue. LOOM-002–LOOM-004.
- `ACT-532`: while the egg is addressed, enter four learned
  non-directional pitches through the distaff in order. Practice can
  issue the learned phrase through its replay control. LOOM-004–LOOM-006.

### System Behaviour Genes

- `SYS-2103`: acquisition of the dropped instrument makes its new
  scene-control interface available with its initial vocabulary.
  LOOM-002.
- `SYS-2104`: a complete ordered phrase maps its effect to the
  currently addressed compatible target. Opening changes the selected
  egg into an open shell and a visible character. LOOM-004–LOOM-006.

### Constraint Genes

- `CON-911`: the target must be in interaction reach before
  examination or phrase application. Its name is the documented
  indication of reach. LOOM-003.

### Information Genes

- `INF-674`: Practice exposes the cumulative note sequence and can
  replay the displayed notes as the player's response. The indication
  of a heard pitch, the recorded phrase and an actual applied result
  are separate observations. LOOM-004–LOOM-006.

### Objective Genes

- `OBJ-387`: recover the tool, apply the disclosed phrase to the
  closed egg and reach the hatching and conversation state. LOOM-002–LOOM-006.

### Time Genes

- `TIM-002`: after the scene yields control, discrete note and target
  decisions can be made at the player's pace. Playback and walking
  have animations. The witnessed phrase remains usable after its
  demonstration finishes, without a running puzzle deadline.
  LOOM-003–LOOM-007.

## Reproducible transitions

| Start | Action | Result | Evidence |
| --- | --- | --- | --- |
| Sanctuary after the Elders depart, empty tool interface | Approach and pick up the dropped distaff | The distaff becomes usable and the first three pitches are marked under it | P2 pp. 5–6; W1 07:48–07:57 |
| Distaff acquired, closed egg in the scene | Address the egg and let Bobbin approach | The egg icon is labelled, indicating that Bobbin can use it | P2 pp. 5–6; W1 07:58–08:01 |
| Egg named and closed | Examine the egg | The close-range interaction presents E C E D. Practice records the sequence. The egg is still closed | P2 pp. 4, 6; W1 08:00–08:08 |
| Recorded phrase complete, egg remains selected | Click the four distaff positions in order or click the Practice record | The response applies Opening after the fourth pitch and starts hatching | P2 pp. 4, 6; W1 08:08–08:16; W2 10:03–10:12 |
| The applied draft has started hatching | Let the animation resolve | Hetchel is visible in bird form and speaks to Bobbin | W1 08:14–08:27; W2 10:10–10:23 |

## Strategic and experiential structure

The world target doubles as the source of the clue. Its
demonstration tells the player which pitches to reuse, while
the return action binds the phrase to the selected scene
object. The instrument must be acquired before it can perform
that second action. The Practice display offloads remembering
and re-entering the shown notes, while preserving the
addressed target requirement and distinct application.

## Replay and variation

The user manual states that many drafts can vary between new
games. Opening is already documented as E C E D in the
contemporary disk-edition account. Other phrases and their
exact variability are outside this unit. Expert changes which
cues the player sees; its captured success corroborates the
same world transition without the Practice readout.

## Adjacent systems and history

The tribunal and initial transformation precede the scoped
player interaction. The later tent, docks and forest contain
other draft uses beyond this first hatch.

## Normalised genome

- Action: ACT-341, ACT-532.
- System Behaviour: SYS-2103, SYS-2104.
- Constraint: CON-911.
- Information: INF-674.
- Objective: OBJ-387.
- Time: TIM-002.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `772` (`GAME-0001`–`GAME-0772`).
- Exact genome matches: none.
- Tied near matches: `GAME-0683` — Last Window: The Secret of Cape West (`2 / 13 = 0.153846`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Last Window: The Secret of Cape West (GAME-0683)](last-window-the-secret-of-cape-west.md) | ACT-341, TIM-002 | Both involve reaching world objects for contextual actions without a running response deadline. Last Window couples a finite option choice with authored feedback. Loom obtains a four-pitch cue and applies it with an acquired scene interface to open its source object. | Near, `0.153846`. |

## Taxonomy impact

Reuse the contextual interaction, entered learned phrase and
self-paced decision rules. Distinguish the instrument's activation,
the phrase-to-world effect, local eligibility, the replayable
readout and the authored hatching objective.
See [TAXONOMY_CHANGE_515](../../../research/taxonomy-changes/TAXONOMY_CHANGE_515.md).

## Negative results

- Highlighting the egg and hearing the example leave the shell closed.
- The complete displayed phrase is a cue until deliberately applied.
- The four pitches have meaningful identities and order. The scoped
  replay does not require performing them on timed beat slots.
- Neither recording establishes the precise reach radius or the
  consequences of every malformed phrase.

## Delta summary

Add one bounded original DOS episode from acquiring the distaff to
opening Hetchel's egg.

## New facts

- The instrument appears as a control interface only after pickup.
- The same named object provides the target cue and can receive it.
- Practice gives a clickable record of the phrase.

## New genes

SYS-2103, SYS-2104, CON-911, INF-674 and OBJ-387.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

Two system behaviours, a constraint, an information rule and an
objective. See [TAXONOMY_CHANGE_515](../../../research/taxonomy-changes/TAXONOMY_CHANGE_515.md).

## New questions

Test cancellation and movement away during a partial phrase on the exact
DOS edition. Compare same-target and different-target reuse in a later scope.

## Next recommended game

Continue Selection 068 with We Love Katamari, original PlayStation 2 release.

## Why this game

The opening puzzle makes a world object both a source of
information and the target of the command learned from it.

## Review status

Reviewed 2026-11-27. The DOS release rules are supported by the
original instructions, release-era firsthand review and recorded
play. A personally run binary and exact input timing remain unverified.
