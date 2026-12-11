---
game_id: GAME-0988
slug: cryptmaster
game_title: Cryptmaster
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-819
    - ACT-1132
  system:
    - SYS-2440
    - SYS-2441
  constraint:
    - CON-988
  information:
    - INF-003
    - INF-829
  objective: []
  time:
    - TIM-003
---

# Game: Cryptmaster — Recover and use Joro’s first skill

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Naming the concealed helmet supplies letters for a second word. Completing
that word teaches a skill, and submitting it later in combat uses the skill.

## Analysis scope

- Version / ruleset: full digital PlayStation 5 edition
  (`PLAT-PLAYSTATION-5`), released October 3, 2024. English
  controller input and the real-time mode selected at the start of R1.
- Entry: the first chest in the opening crypt holds an unnamed
  six-letter object. The host asks how to inspect it.
- Primary decision loop: use an inspection word or enter the object’s
  name. Read the revealed positions in Joro’s memory, submit its full
  word outside the chest, then submit the acquired skill in combat.
- Exit: the first registered HIT against Oz removes the Z from OZ.
  The later disappearance of Oz and appearance of the drop selection
  corroborate the combat context. Drop collection is outside scope.
- Included: direct movement between scenes, a bounded supply of
  descriptive clues, the exact object answer in the observed run,
  partial memory positions, learning outside combat, the first active
  attack and the live combat clock.
- Excluded: exhaustive accepted synonyms, timing constants, exact
  cooldown rules, voice input, physical keyboard, turn-based combat,
  other skills and later dungeon systems.
- Direct-play status: one third-party recording with PlayStation glyphs
  and an onscreen keyboard, supported by the platform listing, the
  PS5 review and independent guides. No native console run or
  verification that other patches have identical rules.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| CRY-001 | The commercial PS5 edition launched October 3, 2024. R1 selects Realtime and displays PlayStation single-word submission controls. | Confirmed | Corroborated | High | P1, P2, R1, S1 |
| CRY-002 | The first chest shows six empty answer slots. Recognised inspection commands can expose properties of the concealed item. The visible clue stack dwindles across descriptive responses. | Observation | Corroborated | High | R1, S2 |
| CRY-003 | The answer HELMET is accepted. After its letters are distributed, Joro displays H and T with an empty middle slot. | Observation | Corroborated | High | R1, S2, S3 |
| CRY-004 | A complete submitted HIT outside the chest produces a skill discovery notice for Joro with an effect of one damage. It registers the skill before the fight begins. | Observation | Corroborated | High | P2, R1, S2 |
| CRY-005 | R1 composes HIT with Oz in the active fight. Just after the submission, OZ shows only O and Joro has a changing circular timer. The enemy hourglass is visible while the keyboard is active. | Observation | Direct | High | R1 |
| CRY-006 | Typing a pending fragment or an unrecognised response outside of combat does not show the skill discovery. The actual discovery notice follows the complete response. | Observation | Direct | High | R1 |

## Basic data

- Release / origin: Paul Hart and Lee Williams, published by Akupara
  Games. This unit covers the PS5 release, not the earlier Windows launch.
- Mechanical family: `FAM-012`, knowledge and evidence progression.
  The result of one guess gives positional evidence for a different
  word that can become an executable ability.
- Primary sources:
  - **P1** [PlayStation Store, PS5 edition](https://store.playstation.com/en-us/concept/10011419/), release, platform and supported product languages.
  - **P2** [Akupara Games, Cryptmaster](https://www.akuparagames.com/game/cryptmaster/), credits, console date and the relation between recovered words and combat.
- Recorded play:
  - **R1** [Lutfi Barakat, Cryptmaster Chapter 1](https://www.youtube.com/watch?v=_QFpzZAuAUw).
    At 0:55 Realtime is highlighted before the game begins. At 1:25
    the interface shows a word and the R2 enter prompt. At 5:03 six
    answer slots are empty. The 5:29 description gives surface and
    material clues beside a reduced card stack. At 6:53 the helmet
    answer is accepted. At 7:06 the normal view is restored with
    Joro’s outer two letters visible. At 16:18 a short input is rejected.
    At 16:23 HIT is visible in the keyboard overlay, and at 16:26 the
    discovery notice shows one damage. At 17:30 the encounter displays
    OZ, with HI in the input and T highlighted. At 17:31 only O remains
    and Joro’s timer is visible. At 17:55 Oz is gone and the drop
    display follows. Drop selection is outside this unit.
- Supporting sources:
  - **S1** [Press Play Media, PS5 review](https://pressplaynews.net/2024/10/07/cryptmaster-review-ps5/), PlayStation controller typing.
  - **S2** [Pro Game Guides, Chapter 1 sequence](https://progameguides.com/cryptmaster/cryptmaster-walkthrough/), helmet, skill discovery and first toad encounter. Used to corroborate the route and puzzle rules, not PlayStation bindings.
  - **S3** [Indiecator, opening skills and missed-HIT branch](https://indiecator.org/2025/08/31/cryptmaster-achievement-guide/), H and T as clues after the chest. The missed-skill branch was not reproduced in R1.

## Mechanical decomposition

### Action genes

- `ACT-008`: directly navigate through short corridors and doors from
  the chest to the hostile encounter.
- `ACT-819`: address a selected object through an inspection channel
  such as touch. The response describes the object without naming it.
- `ACT-1132`: compose a word on the keyboard overlay, then submit it.
  The scene determines what the word addresses.

### System behaviour genes

- `SYS-2440`: the named helmet releases letters into compatible
  memory positions. The three-slot word for Joro remains incomplete.
- `SYS-2441`: complete the memory by entering HIT outside combat.
  The skill stays available, and using HIT in the active fight
  removes one enemy letter.

### Constraint genes

- `CON-988`: the chest offers a limited number of descriptive clues.
  The observed stack changes during inspection rather than timing the
  player’s input. Receipt of a clue varies with the submitted word.

### Information genes

- `INF-003`: the chest’s fixed object identity is hidden initially.
  The clues and length help determine its name.
- `INF-829`: Joro’s partially filled cells are evidence for a
  guess. The discovery notice separately identifies HIT and its damage.

### Time genes

- `TIM-003`: combat progresses on a real-time clock while the player
  uses the keyboard overlay. The exact timer duration and effects of
  other settings are outside this unit.

## Reproducible transitions

| Before | Action | Observed resolution | What it establishes | Claim |
| --- | --- | --- | --- | --- |
| The first chest has an unnamed six-letter object | Ask to inspect its properties | The item is described and the clue stack becomes smaller | Inspection gives information without solving the chest | CRY-002 |
| The chest is still unsolved | Submit HELMET | The answer is acknowledged and Joro’s memory shows H and T with a blank between | Identifying one word reveals only part of another | CRY-003 |
| The chest is closed and the memory is incomplete | Submit HIT in the corridor | The skill discovery notice lists one damage | The word registers a skill before an eligible target is present | CRY-004 |
| Oz is in the active encounter with two visible letters | Enter and submit the learned HIT | The Z disappears, leaving O. Joro’s timer becomes visible | Use in combat changes the target and follows discovery as a separate event | CRY-005 |

## Strategic and experiential structure

- The length of the object name is available before spending descriptive
  clues. The player can combine length, material and use to guess the name.
- Story information becomes an operational hint when H and T land in
  memory positions. Completing the remaining position changes the
  available repertoire.
- A complete word matters independently of predictive suggestions. Once
  combat is active, composing it occupies time while the encounter advances.

## Replay and variation

- At the first chest, compare identifying the object immediately with
  first requesting one descriptive property. Record the clue stack
  and partially revealed memory after a correct answer.
- Before walking into Oz, record the partial memory and submit HIT
  in the corridor. Record the same word again inside the live encounter,
  with time and letters visible. The recorded play did not test the
  no-skill branch or a different input method.

## Adjacent systems and history

- The note screen explains keyboard assistance and suggests guessing
  other skills. The note and possible guesses are separate from an
  accepted action and do not add additional genes here.
- The title menu offers a turn-based mode alongside real-time combat.
  This unit establishes only the real-time PlayStation trace.

## Normalised genome

| Type | Active gene IDs | Scope |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-819`, `ACT-1132` | Direct navigation, sensory requests and single-word submission |
| System behaviour | `SYS-2440`, `SYS-2441` | Answer letters fill memory positions and the completed memory unlocks a skill |
| Constraint | `CON-988` | The object inspection has a bounded clue allowance |
| Information | `INF-003`, `INF-829` | Hidden object and distinct partial-memory and discovery feedback |
| Objective | none | No longer-term quest or victory condition is measured |
| Time | `TIM-003` | Live combat while words are entered |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `987` (`GAME-0001`–`GAME-0987`).
- Exact genome matches: none.
- Tied near matches: `GAME-0748` — UFO 50 (`3 / 12 = 0.250000`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0748` UFO 50 | `ACT-008`, `INF-003`, `TIM-003` | Barbuta’s opening hides a floor-triggered fall and uses direct movement to pass the trap. Cryptmaster derives positions of a second word from the named object and registers an action when that word is solved. | Near, `0.250000`. |

- New genes: `ACT-1132`, `SYS-2440`, `SYS-2441`, `CON-988`, `INF-829`.
- Classification result: `New gene`.
- Evidence and reasoning: the core of this scope is the chain from
  object identification through positional evidence to a word with
  a reusable effect. Generic inspection, hidden state, movement
  and real-time timing reuse existing genes.

### Preserved research notes

- New genes: `ACT-1132`, `SYS-2440`, `SYS-2441`, `CON-988`, `INF-829`.
- Classification result: `New gene`.
- Evidence and reasoning: the core of this scope is the chain from
  object identification through positional evidence to a word with
  a reusable effect. Generic inspection, hidden state, movement
  and real-time timing reuse existing genes.

## Taxonomy impact

- Registry changes: five Active genes and four reused genes.
- Taxonomy-change record: [Taxonomy Change 724](../../../research/taxonomy-changes/TAXONOMY_CHANGE_724.md).
- Candidate terms: single-word submission, answer-to-memory letter
  transfer, learned memory command, clue allowance, partial skill pattern.

## Negative results

- A sensory description alone does not give the complete answer.
- The accepted chest answer reveals part of HIT. It does not
  automatically register Joro’s skill.
- The first discovery notice is separate from the event that removes
  the Z from Oz.
- No verified combination is a proper subset of the scoped genome.

## Delta summary

Scope: the first chest and Joro’s first use of HIT in the opening
PS5 real-time encounter.

## New facts

- [Observation | Corroborated | High] HELMET exposes two positions
  of HIT, which has to be completed independently to register the skill.
  The first combat use removes one enemy letter. CRY-003–CRY-005.

## New genes

- [Observation | Corroborated | High] `ACT-1132`, `SYS-2440`,
  `SYS-2441`, `CON-988`, `INF-829`.

## New combinations

- [Observation | Direct | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_724`.

## New questions

- Compare when an identical submitted combat word advances the
  encounter in real-time and turn-based play on the same PS5 build.

## Next recommended game

- [Hypothesis | Limited | Medium] *SimTower: The Vertical Empire*,
  North American Macintosh release.
- Optimisation criterion: one occupied early floor and one elevator
  connection.
- Expected information gain: distinguish reachable placement from
  actual elevator access and user transfer.
