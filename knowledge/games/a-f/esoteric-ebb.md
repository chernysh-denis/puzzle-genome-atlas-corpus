---
game_id: GAME-0841
slug: esoteric-ebb
game_title: Esoteric Ebb
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-232
  system:
    - SYS-2220
    - SYS-2221
    - SYS-2222
  constraint:
    - CON-942
  information:
    - INF-321
    - INF-727
  objective:
    - OBJ-408
  time:
    - TIM-043
---

# Game: Esoteric Ebb

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: English commercial Windows Steam release, app
  2057760, launched March 3, 2026. The primary witness was published
  on release day. A March 24 witness provides a second build of
  the character, with binaries and local settings unverified.
- Structured target: PLAT-WINDOWS-PC. Day 1, the opening conversation
  in the stone chamber of the Lichhouse after the credits.
- Entry: the character has just awoken and the first wake-up
  dialogue is available. Earlier character creation and Jor's
  interrogation supply context outside the scoped dialogue.
- Primary decision loop: ask what the job is, read which named
  faculties pass or fail their passive thresholds, continue
  through the interruption, then select a Chime follow-up exposed
  by a high attribute. Check for the experience award in the
  dialogue and the running total before closing the conversation.
- Exit: leave the internal exchange and recover direct control
  in the same room. Stop before handling the apple or moving to
  the next fixture. Later inspections of the character sheet
  are used solely to corroborate the two witnessed scores.
- Included: authored choice, passive comparisons, attributed
  commentary, optional Chime follow-up, experience, health loss
  and displayed game time in this dialogue.
- Excluded: the demo and opt-in branches, the preceding interrogation,
  subsequent movement, puzzles, combat, spell preparation, skill
  rerolls, other quest branches, persistence after reloading,
  and the exact distribution of the vitality roll.
- Potential scoped modules: repeat the same dialogue on fresh
  controlled builds differing only in Dexterity or trace the
  first active check in a later conversation.
- Direct-play status: no personal Windows session or input trace.
  The product and release come from Valve and the developer.
  Two release-period recordings were inspected as silent frames
  in the background, with the variable branches corroborated by
  a written route. The paired builds also differ in other scores.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `EE-001` | Valve lists the commercial Windows game under app 2057760 with a March 3, 2026 release. Christoffer Bodegård describes conversations whose availability and results depend on attributes and past choices. | Observation | Corroborated | High | P1, P2, P3. |
| `EE-002` | Asking about work advances the dialogue to the exploded tea shop. Dexterity can pass and Wisdom can fail separate checks in the same scene. The displayed name, difficulty number and outcome distinguish these from neutral narration. | Observation | Corroborated | High | W1 6:22–6:52, W2 6:18–6:50, W3 opening stone chamber. |
| `EE-003` | In the primary route, selecting the response recognising this as a job passes a passive Dexterity comparison at 10 and adds five experience. The meter shows 0/300 before and 5/300 afterwards. The second route advances the scene without taking that response or earning those points. | Observation | Corroborated | High | W1 6:46–7:12, W2 6:46–7:00, W3 awakening. |
| `EE-004` | Both recordings continue through a narrated interruption and lose health. The primary route shows a 1d4 loss of two points from 5/8 to 3/8. The comparison route falls from 5/8 to 4/8. Passive Constitution output follows the decline. The response text does not establish that this loss is a punishment for a failed check. | Observation | Corroborated | High | W1 7:34–7:46, W2 7:00–7:20, W3 interruption. |
| `EE-005` | A high Dexterity Chime offers the distinct response “Propaganda?”. In W1 the nearby sheet shows Dexterity 17. W2 passes an earlier Dexterity 16 check and its sheet shows 16, but its later response list has “My bones?” under a Strength-oriented build and no “Propaganda?” entry. The written route identifies Dexterity 17 as the threshold for the first response. | Observation | Corroborated | High | W1 8:10–8:20 and 8:50, W2 7:46–7:58 and 8:14, W3 Chimes. |
| `EE-006` | Selecting “Propaganda?” produces an immediate +5 XP entry and the total changes from 5/300 to 10/300 while the next dialogue is still available. The regular leave action restores control in both captures. Extra later rewards are separate. | Observation | Corroborated | High | W1 8:14–8:31 and 8:38–8:42, W2 7:56–8:10, W3 Chimes. |
| `EE-007` | The Day 1 clock is visible. The game explains that new dialogue choices advance time. The player can read the current options before choosing without a real-time countdown on that menu. | Observation | Corroborated | High | W1 6:56–7:18 and 8:12–8:20, W2 5:36–7:58, W4. |

## Basic data

- Origin: Christoffer Bodegård, with publisher Raw Fury.
- Family: FAM-012. The player reconstructs the job from internal reports,
  then follows a lead that a particular attribute made available.
- P1: [Steam's commercial product](https://store.steampowered.com/app/2057760/Esoteric_Ebb/).
  Confirm the store app, release date and Windows requirements.
- P2: [Christoffer Bodegård's release announcement](https://steamcommunity.com/games/2057760/announcements/detail/563648694026502275).
  The post identifies the public date, separates demo and commercial
  releases, and documents story variables and attribute effects.
- P3: [Official Esoteric Ebb site](https://esotericebb.com/).
  Corroborates the protagonist, tea shop case and dialogue design.
- W1: [The Collector's Hubs launch-day recording](https://www.youtube.com/watch?v=NBpOsSr9KE8&t=346s).
  Use 5:46–8:42 for the full exchange. The trace shows the
  job response around 7:06, the health loss around 7:36,
  the experience gain around 8:18, and a Dexterity 17 sheet
  check around 8:50 after the dialogue.
- W2: [Zhain Gaming's March 24 PC recording](https://www.youtube.com/watch?v=Ic8okXKgNeo&t=340s).
  Use 5:40–8:10 for the second route. The offered choices around
  7:56 and the Dexterity 16, Strength 17 sheet around 8:14
  distinguish an earlier threshold result from Chime availability.
- W3: [Lichhouse opening route and attribute table](https://www.neoseeker.com/esoteric-ebb/Intro).
  Use Awakening and The Chimes for the thresholds and the interruption.
  It supplies the Dexterity 17 prerequisite and the optional experience.
  The visible panels in W1 and W2 bear out the two different offers.
- W4: [Into Indie Games Day 1 witness](https://intoindiegames.com/walkthroughs/esoteric-ebb-walkthrough-part-1/).
  Use its opening room overview and account of optional XP and
  the health loss. Its suggested link between selected tone and health
  is an interpretation and is not a rule admitted here.

## Mechanical decomposition

### Action Genes

- `ACT-232`: choose an available authored response. The Cleric can
  advance the job discussion, request the Dexterity Chime follow-up
  when offered or dismiss the internal exchange. The option matters
  because a selected response can change the experience total or
  release control. `EE-002`, `EE-003`, `EE-005`, `EE-006`.

### System Genes

- `SYS-2220`: a passive comparison at the current node evaluates a
  displayed attribute against its own difficulty and can continue
  with either success or failure commentary. Dexterity 16 can pass
  the earlier 16 comparison even when the higher follow-up never
  becomes available. There is no visible die or committed check
  action for these passive comparisons. `EE-002`, `EE-005`.
- `SYS-2221`: an eligible selected response credits experience in
  the conversation. The primary witness first earns 5 XP from the
  job response and later obtains 5 more from the optional Chime.
  The lead itself is not the award. `EE-003`, `EE-006`.
- `SYS-2222`: an authored interruption during the exchange applies
  a small rolled health loss. W1 shows the die notation for the
  loss and its HP counter decreases by two. W2's different preceding
  response still leads to a loss. Neither continues through combat
  in the scope. `EE-004`.

### Constraint Genes

- `CON-942`: the optional response list can require a current
  attribute threshold different from a preceding passive check.
  The Dexterity Chime response is available at the documented
  value 17. A different qualifying attribute exposes a different
  response without barring exit from the scene. `EE-005`,
  `EE-006`.

### Information Genes

- `INF-321`: distinguish an assertion from Wisdom, Dexterity or
  another named faculty by its label. More than one faculty
  can contribute during the same exchange. `EE-002`, `EE-005`.
- `INF-727`: passive feedback can identify the checked attribute,
  difficulty and success or failure in the conversation. A
  separate experience entry and meter show the awarded total
  after the optional choice. Do not infer a hidden probability
  from the difficulty label. `EE-002`, `EE-003`, `EE-006`.

### Objective and Time Genes

- `OBJ-408`: finish the authored awakening dialogue, with the
  immediate job identified, to obtain direct control in the same
  chamber. Taking a Chime discussion for extra experience is an
  optional objective inside that sequence. `EE-002`, `EE-006`.
- `TIM-043`: the investigation clock advances at qualifying
  dialogue inputs. The current choice can be read before paying
  that time. Exact increments for each possible reply are
  untested. `EE-007`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Freshly awake in the stone chamber | Ask about the job and follow the internal exchange | The tea shop case is explained, with a failed Wisdom check and separate Dexterity success visible in the history | Passive results change observations inside an exchange | `EE-002` |
| Job known, XP meter at 0/300 in the primary trace | Choose the ordinary response recognising the job | Dexterity 10 succeeds and +5 XP is reported; the total reads 5/300 | An optional dialogue action can have a numeric reward before movement | `EE-003` |
| Approach the end of the job conversation in either route | Continue through the interruption | W1 drops from 5/8 to 3/8 HP and W2 from 5/8 to 4/8; the dialogue resumes | Vitality can change within the conversation independently of that optional Chime reward | `EE-004` |
| Chimes introduced, W1 Dexterity 17 and W2 Dexterity 16 | Read the offered responses | W1 offers “Propaganda?”; W2 gives a Strength response with no corresponding Dexterity follow-up | Passing Dexterity 16 earlier is distinct from qualifying for the optional response | `EE-005` |
| W1 has 5/300 XP and “Propaganda?” is offered | Select it and read the result | +5 XP and 10/300 are visible in the next state; the dialogue remains active | A chosen attribute-enabled option has a recorded consequence | `EE-006` |
| Either dialogue has reached its end option | Leave the exchange | Direct control returns in the same room. The alternate trace reaches it with no optional experience | The optional Chime is not necessary to clear the awakening scene | `EE-006` |

## Strategic and experiential structure

A passive check can let a faculty comment without offering a new
response. A higher attribute can give the player an extra choice, and
selecting that choice is what adds experience. Waiting to read has
different implications from opening more lines of dialogue when the
campaign clock matters. The two builds are independent witnesses
rather than a controlled intervention on one score.

## Replay and variation

- Both routes identify the tea shop job and return direct control.
- Attribute differences and selected responses yield different
  internal comments, offers and experience awards.
- The two health deductions are witnessed instances. No weighted
  roll, save manipulation or later critical hit rule is inferred.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-232` | authored responses, optional Chime and leave |
| System | `SYS-2220`, `SYS-2221`, `SYS-2222` | passive threshold, experience award, interruption loss |
| Constraint | `CON-942` | attribute threshold on offer presence |
| Information | `INF-321`, `INF-727` | named voice, visible threshold and result, experience receipt |
| Objective | `OBJ-408` | complete awakening and obtain direct control |
| Time | `TIM-043` | displayed clock and new dialogue steps |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `840` (`GAME-0001`–`GAME-0840`).
- Exact genome matches: none.
- Tied near matches: `GAME-0814` — Overboard! (`2 / 14 = 0.142857`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0814` — Overboard! | `ACT-232`, `TIM-043`: commit authored conversation choices while relevant interactions advance the case clock. | Veronica decides what to say and how to use the remaining time before the ship's inquiry. The Cleric reads attributed passive results, while an attribute threshold affects which optional XP-producing branch can be chosen. | Near, `0.142857` |

## Taxonomy impact

Reuse three already scoped definitions and admit six for passive
threshold feedback and resolution, numeric dialogue rewards, the
interruption, the response gate and regaining field control. See
[TAXONOMY_CHANGE_581](../../../research/taxonomy-changes/TAXONOMY_CHANGE_581.md).

## Adjacent systems and history

Later scenes expose chosen dice checks, a finite reroll resource and a
quest tree. None is needed to establish the passive Chime branch and
receipt in this opening.

## Delta summary

Add the commercial Windows Steam introduction, the attribute and
experience transition, and a paired bilingual presentation.

## New facts

- A Dexterity 16 passive result and the Dexterity 17 optional response are
  separate events.
- The primary response awards +5 XP, visible as 10/300 in the next state.

## New genes

- `SYS-2220`, `SYS-2221`, `SYS-2222`, `CON-942`, `INF-727` and `OBJ-408`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Six new boundaries are supported by the bounded dialogue. Previous
  definitions and signatures are preserved.

## Negative results

- No exact executable build, direct Windows input trace or personal
  save provenance.
- No single-variable rerun, repeated award test, critical check or
  claim that the observed award survives reload.
- No evidence that the phrasing of the previous reply causes the
  health loss or that the passive difficulty is a random roll.

## Follow-up

Vary only Dexterity in a later paired trial on a named build, and
measure one active roll and its retry resource in a separate scene.
