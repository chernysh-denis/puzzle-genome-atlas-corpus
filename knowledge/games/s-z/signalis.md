---
game_id: GAME-0908
slug: signalis
game_title: SIGNALIS
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-087
    - ACT-089
    - ACT-1069
  system:
    - SYS-1431
    - SYS-2327
  constraint:
    - CON-967
  information:
    - INF-179
    - INF-782
    - INF-783
  objective:
    - OBJ-442
  time:
    - TIM-003
---

# Game: SIGNALIS — B1 Reeducation to Classroom 4C

Use the canonical [vocabulary and signature rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Carry a pistol and a microfilm card through a hostile wing, then
turn the recovered information into access to another classroom.

## Analysis scope

- Version / ruleset: full Xbox One release of October 27, 2022,
  scoped to its launch-era six-slot rules. The detailed witness is the
  commercial Xbox build recorded on Xbox Series X on the release day.
  The Xbox One product and rules are supported by the storefront,
  developer and contemporaneous Xbox evidence.
- Structured analysis target: `PLAT-XBOX-ONE`, English full release.
  B1 Reeducation, from the visit to the injured STAR unit in Aula
  through the first entrance into Classroom 4C.
- Primary decision loop: plan what to carry, acquire and equip
  the pistol if taking the combat branch, and decide whether to spend
  scarce rounds against the moving threat. Use the acquired card to
  read a code at the Library viewer, open the separate safe and carry
  its key to the addressed door.
- Entry and exit: begin on the Aula visit with movement available
  and no Classroom Key. Finish when the Aula door has been unlocked
  with the Classroom Key and the player controls Elster inside 4C.
- Included: authored connected rooms, contextual pickups and card
  use, shared carried slots, the distinct loaded ammunition and
  reserve supply, equip, held aiming and firing, local hostile motion,
  observation of the reader, the 4B safe and the separate 4C door.
- Excluded: the Penrose prologue, the drop to the next floor, later
  radio and key puzzles, storage routing as a separate strategy,
  enemy revival probabilities, later inventory modes, and exact
  Xbox hardware performance or hidden ammunition formulas.
- Potential scoped modules: compare evasion against firing on a
  return trip, or track a full-inventory route with a storage detour.
- Direct-play status: no independent Xbox One session. Inspected
  muted stills of a launch-day Series X capture. Its six-slot interface
  and controller prompts are visible. An exact executable revision
  and performance parity between console models are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SIG-001 | SIGNALIS is the rose-engine game released for Xbox One on October 27, 2022. The observed route opens in B1 Reeducation. | Confirmed | Corroborated | High | P1; P2; W1 23:29–24:42 |
| SIG-002 | The Protektor Key from Aula opens Observation. The Library reader can be inspected before the card is found. Observation holds the pistol and the aperture card. | Observation | Corroborated | High | W1 24:22–25:55 and 26:20–29:08; S1 |
| SIG-003 | The launch build shows six shared slots. The selected pistol shows ten loaded rounds in a single position with the photograph and aperture card elsewhere. The in-world manual explains equipping, targeting, firing, reloading and conserving rounds. | Observation | Corroborated | High | W1 27:02–27:40 and 28:43–28:52; P1; S2 |
| SIG-004 | The equipped pistol sets a targeting state. A hostile closes in the corridor, a target indicator is visible and the player fires. The corridor allows movement and the threat can be avoided with suitable spacing. | Observation | Corroborated | High | W1 29:35–29:55; P1; S1 |
| SIG-005 | Using the aperture card at the Library viewer shows a separate safe manual, with the default code 204512. The 4B service request says its safe reverts to the default. | Observation | Corroborated | High | W1 21:17–21:36 and 31:32–32:35; S1 |
| SIG-006 | In 4B the shown code is entered and confirmed. A separate handle action opens the safe and the 4C Classroom Key can be picked up. | Observation | Corroborated | High | W1 32:55–33:25; S1 |
| SIG-007 | Back in Aula, a distinct ten-round 10mm reserve pickup is offered while the six-position occupancy is shown. The Classroom Key is used at the north door, and control resumes in 4C. | Observation | Corroborated | High | W1 35:11–35:49; S1 |

## Basic data

- Release / origin: rose-engine, published by Humble Games on Xbox,
  October 27, 2022.
- Platform: Xbox One, using launch-era rules. The main route witness
  uses Series X and the English Xbox interface.
- Mechanical family: `FAM-013` for typed carried objects that gate
  distinct fixtures, and `FAM-010` for a closing threat that constrains
  live movement and ammunition decisions.
- Primary sources:
  - **P1** [rose-engine press kit](https://rose-engine.org/press/Presskit_SIGNALIS.html),
    release platforms, use of codes and items, and trade-off between
    firing and running under limited ammunition.
  - **P2** [Xbox product page](https://www.xbox.com/en-US/games/store/p/9PLF2RS7JRZL),
    Xbox One and Xbox Series X|S platforms, release date and publisher.
  - **W1** [Xbox Stadium launch-day Series X first look](https://www.youtube.com/watch?v=aG4uRLZnIvo&t=1390s),
    selected sequence and in-game manual with Xbox control prompts.
- Secondary sources:
  - **S1** [GamerBraves launch walkthrough](https://www.gamerbraves.com/guide-signalis-first-playthrough-walkthrough-minimal-spoilers/)
    and [Installation Aeon route index](https://signalis.wiki.gg/wiki/Part_2%3A_Intro),
    the separate Observation, Library, 4B and 4C gates.
  - **S2** [Instruction Manual](https://signalis.wiki.gg/wiki/Instruction_Manual)
    for carried inventory, and a [contemporaneous Xbox account](https://www.elotrolado.net/hilo_juegos-completados-2022_2444367_s900)
    for slot pressure and using movement to save ammunition.
- Claim IDs: SIG-001–SIG-007.

## Mechanical decomposition

### Action Genes

- `ACT-008`: direct Elster through rooms and around live hazards.
- `ACT-087`: apply a carried object to its compatible fixture,
  including the viewer's use of the aperture card.
- `ACT-089`: accept a selected object, such as the pistol,
  from its current location into the carried inventory.
- `ACT-1069`: equip the carried pistol, then hold targeting
  to make a separate eligible shot in the active scene.
- Claim IDs: SIG-002–SIG-004 and SIG-007.

### System Behaviour Genes

- `SYS-1431`: using the eligible credential changes a local locked
  door into traversable passage. Observation and 4C require their
  corresponding keys.
- `SYS-2327`: confirm the keypad code, then operate the enabled
  handle to expose the separate item inside the safe.
- Claim IDs: SIG-002 and SIG-005–SIG-007.

### Constraint Genes

- `CON-967`: six carried positions are shared by gear, progression
  items and separate stacked supply. The loaded rounds belong to
  the weapon.
- Claim IDs: SIG-002, SIG-003 and SIG-007.

### Information Genes

- `INF-179`: the local room presents visible hazards, objects
  and exits needed for the immediate move.
- `INF-782`: acquire the default code by reading the film at a
  compatible reader and connect it to the separate safe.
- `INF-783`: check the loaded count apart from the shared carrying
  occupancy and the offered reserve quantity.
- Claim IDs: SIG-002–SIG-007.

### Objective Genes

- `OBJ-442`: read the film, secure the key in the safe and pass
  through the door into Classroom 4C.
- Claim IDs: SIG-005–SIG-007.

### Time Genes

- `TIM-003`: at the hostile corridor the threat can close
  while the player moves, aims or delays the shot.
- Claim IDs: SIG-004.

## Reproducible transitions

| Before | Input or event | Observed result | Claims |
| --- | --- | --- | --- |
| STAR injured in Aula, Observation locked | Take the Protektor Key and use it at Observation | The door admits Elster to the desk and drawers | SIG-002 |
| Observation drawer offers a pistol and a film card | Collect both, inspect inventory and equip the pistol | The pistol has ten loaded rounds. Photograph, pistol and film occupy three positions | SIG-002–SIG-003 |
| Armed Elster in the corridor with a closing hostile | Enter targeting mode and fire | A shot occurs in the ongoing room. No complete expenditure count is inferred from the sampled strip | SIG-004 |
| Library viewer reached with the aperture card | Use the card and read the final page of the projected safe manual | Code 204512 becomes available as information. The safe remains a separate interaction | SIG-005 |
| Safe in 4B is shut, and the default code is known | Enter and confirm the code, turn the handle and collect its contents | The safe opens and the 4C Classroom Key enters carried inventory | SIG-006 |
| Back in Aula with the Classroom Key | Observe the optional 10mm pickup and use the key at the north door | A separate ten-round supply is offered. Elster enters 4C and can move there | SIG-007 |

## Strategic and experiential structure

The film helps with a lock elsewhere, so a player has to retain
the information and travel back to the safe. Carrying the pistol
introduces an alternative to slipping past a hostile and uses a slot
that could otherwise carry a route object. Shooting spends from the
loaded count, and keeping additional ammunition competes for a slot.
Opening the safe only completes one step. The key inside still has
to reach the correct door.

## Replay and variation

- Start the Aula sequence in the six-slot Xbox rules. Check the
  reader before getting the card, obtain both drawer items and inspect
  the pistol's loaded count and occupied positions.
- In the approach to the Library, compare the fire branch with an
  avoidance branch. Do not assume a fixed number of shots to drop
  every hostile.
- Record the viewer's code, confirm it at the 4B safe, operate the
  handle, take the key and use it at the Aula door. Stop inside 4C.

## Adjacent systems and history

The following floor introduces other keys, tools and route choices.
A later patch added inventory options in some distributions.
Neither those settings nor a complete campaign-wide loadout
comparison are part of this record.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-087, ACT-089, ACT-1069 | Move, apply held object, take addressed pickup, equip and shoot |
| System Behaviour | SYS-1431, SYS-2327 | Distinct door unlock and validated safe-opening sequence |
| Constraint | CON-967 | One carried-slot cap for gear, supply and progression items |
| Information | INF-179, INF-782, INF-783 | Local room state, separate reader and distinct load disclosure |
| Objective | OBJ-442 | Read the code, retrieve the key and enter 4C |
| Time | TIM-003 | Live decisions while a corridor threat closes |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `907` (`GAME-0001`–`GAME-0907`).
- Exact genome matches: none.
- Tied near matches: `GAME-0599` — Sword of the Sea (`4 / 18 = 0.222222`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Sword of the Sea (GAME-0599)](sword-of-the-sea.md) | ACT-008, INF-179, SYS-1431, TIM-003 | Both use direct travel through locally readable space, active movement decisions and enabled passages. Sword of the Sea uses board momentum and room restoration to reach its next passage. SIGNALIS asks which gear to carry and when to shoot, then links a reader, encoded instructions, a keypad and a separate physical key. | Near, `0.222222`. |

## Taxonomy impact

Reuse six active genes and admit six for the aimed-fire sequence,
shared capacity, loaded-round information and the reader-to-door
dependency. No verified combination is supported by the full scan.

## Negative results

- `CON-284` separates equipment and backpack positions. Here the
  pistol and puzzle carrier share a limit with comparable pickups.
- `CON-867` specifically excludes the routine reload boundary where
  separate reserve stock is carried. No trick-earned replenishment
  loop applies to this pistol.
- `SYS-063` requires contact-based acquisition and barrier
  consumption. Pickups and the two Xbox door uses are contextual.
- `ACT-183` is documented as an available command in the manual.
  A transfer from a tracked reserve was not confirmed in this
  route and is not part of the admitted signature.

## Delta summary

The route joins two resource decisions. A pistol provides an option
against the corridor threat, but shares the carried-slot cap with
the film and other objects used for progress.

## New facts

- [Observation | Corroborated | High] Carrying the pistol and
  aperture card uses positions in the same six-slot inventory
  (SIG-003).
- [Observation | Corroborated | High] The aperture card yields
  information at the reader. The validated safe code permits a
  separate opening action, revealing the key for 4C (SIG-005–SIG-007).

## New genes

- [Observation | Corroborated | High] ACT-1069, SYS-2327,
  CON-967, INF-782, INF-783 and OBJ-442.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 646](../../../research/taxonomy-changes/TAXONOMY_CHANGE_646.md).

## New questions

- Under the exact same starting loadout, where can the hostile
  be bypassed without spending rounds on this route?
- Which observed reserve stacks remain legal when all six slots
  are occupied and an eligible stack is already carried?

## Next recommended game

- [Hypothesis | Limited | Medium] Sakura Wars, original Japanese Sega Saturn.
- Optimisation criterion: follow the approved era and platform
  rotation into a timed dialogue and its tactical encounter.
- Expected information gain: compare active threat timing against
  a dialogue selection deadline followed by discrete tactical turns.
- Backlog impact: continue Selection 085 in its approved order.

## Why this game

- [Hypothesis | Limited | Medium] One connected route shows
  how a common carry cap can bind both combat preparation and a
  chain of clues, locks and tools.
