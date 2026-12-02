---
game_id: GAME-0811
slug: mario-and-luigi-partners-in-time
game_title: "Mario & Luigi: Partners in Time"
analysis_status: reviewed
reviewed: 2026-12-02
combination_ids: []
gene_ids:
  action:
    - ACT-019
    - ACT-222
    - ACT-223
  system:
    - SYS-358
    - SYS-736
    - SYS-1357
    - SYS-2171
    - SYS-2172
  constraint:
    - CON-269
    - CON-926
  information:
    - INF-142
    - INF-700
  objective:
    - OBJ-029
  time:
    - TIM-051
---

# Game: Mario & Luigi: Partners in Time — Bowser's Castle piggyback lesson

## Analysis scope

- Version / ruleset: original English commercial United States
  Nintendo DS cartridge NTR-ARME-USA, released November 28, 2005.
  Two retail playthroughs show the matching English scene.
  Their cartridge revisions and input hardware were not established.
  Nintendo's English PAL booklet corroborates the controls and
  battle rules in scope. It does not establish the US damage tables.
- Entry and exit: start at Stuffwell's first piggyback battle instruction
  after Kamek initiates the Bowser's Castle tutorial, with the younger
  brothers carried. Follow the coached jump and Green Shell, then the
  independently commanded Goomba-and-Boo finale. Stop at the first
  EXP and coin payout before any level-up choice.
- Primary decision loop: choose the active adult's attack and an eligible
  target at the command menu. During the attack, read the motion and use
  the right participant's button at the right point. When a grounded
  target is available, spend one Green Shell to start its repeated
  return kicks and use the rider to add damage at contact. During the
  enemy attack, time a separate defensive jump by the threatened adult.
- Completion: defeat the last summoned Goomba and Boo and reach the
  payout. Defeating a coached target does not finish the whole tutorial.
  A hit can reduce party HP. The booklet says a brother with zero HP
  cannot fight. The recording did not test a party wipe or recovery.
- Included: the tutorial's current required action, player command
  and target choice, paired stomp, Green Shell inventory and upper-screen
  demonstration, alternating return kicks and optional rider impact,
  ground-level reach, reactive jump, and the final finite clearance.
- Excluded: the earlier castle switches and party separation, hammer
  training, other Bros. Items, exact HP and damage tables, timing
  frames, initiative formula, equipment, level-up bonus selection,
  later castle routes, remapped controls, Wii U and the pre-release demo.
- Direct-play status: no own cartridge session, executable inspection
  or controller trace. Two full retail castle segments, a separate
  Green Shell demonstration, the original booklet and firsthand written
  encounter reports establish the stated boundaries. Frames were
  inspected in the background without sound.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| PT-001 | Nintendo records a November 28, 2005 American release. The US Nintendo DS cartridge is catalogued as NTR-ARME-USA. | Observation | Corroborated | High | P1, P3, D1 |
| PT-002 | The coached fight requires paired jump and Green Shell actions before the independent Goomba-and-Boo exchange. The last two enemies must be cleared before settlement. | Observation | Corroborated | High | W1, W3, R1, R2 |
| PT-003 | A carried baby can contribute to the same adult's attack. The coached jump uses Baby Mario's X then Mario's A, or Baby Luigi's Y then Luigi's B, at successive moments of one selected attack. | Observation | Corroborated | High | P2, W1, W3, R1, R2 |
| PT-004 | One Green Shell starts a sequence of adult kicks. A timely return with the receiving adult extends that sequence. Pressing the initiating adult's baby's button at enemy contact can add damage independently of the return kick. | Observation | Corroborated | High | P2, W1, W2, W3, R1, R2 |
| PT-005 | Green Shell stock is shown as a count, with one copy used for an entire selected attack. While choosing it, the upper screen demonstrates the kicks and the rider's impact input. | Observation | Corroborated | High | P2, W1 |
| PT-006 | The Green Shell travels at ground level. It can strike the Goomba; the floating Boo needs a different attack. The written routes establish ineffective contact, not the exact behaviour of the target selector. | Observation | Corroborated | High | W1, W3, R1, R2 |
| PT-007 | An incoming attack presents a separate jump timing window to the threatened adult. A clean jump avoids contact; landing on the attacker can also damage it. Missing the evasion window can lose HP. | Observation | Corroborated | High | P2, W1, W3, R1 |
| PT-008 | The command menu and live response windows have separate authority. Timing changes an executing action or a defence without opening a new command menu or granting another turn. | Observation | Corroborated | High | P2, W1, W2 |

## Basic data

- Developer: AlphaDream. Publisher: Nintendo.
- Analysis platform: `PLAT-NINTENDO-DS`, US cartridge NTR-ARME-USA,
  English, single player.
- Families: tactical forecast and counterplay (`FAM-009`) and
  ordered dependency sequencing (`FAM-017`).

### Sources and limits

- P1 — [Nintendo annual release schedule filed with the SEC](https://www.sec.gov/Archives/edgar/vprr/0601/06014789.pdf#page=36).
  Gives the November 2005 American release date.
- P2 — [Nintendo's English Nintendo DS instruction booklet](https://www.nintendo.com/eu/media/downloads/games_8/emanuals/nintendo_ds_21/Manual_NintendoDS_MarioAndLuigiPartnersInTime_EN.pdf),
  printed pp. 20–25 and 30–31. Explains command and target
  selection, carried participation, action timing, the upper-screen
  demonstration, Green Shell kicks, recovery and battle settlement.
  This is a PAL booklet. Use its shared controls only where observable
  in the English retail footage or corroborated in the encounter routes.
- P3 — [Nintendo's original-system product entry](https://www.nintendo.com/en-gb/Games/Nintendo-DS/Mario-Luigi-Partners-in-Time-271595.html).
  Identifies AlphaDream, Nintendo, the Game Card and the paired timing
  premise. Its European date and separate Wii U listing are outside scope.
- D1 — [US cartridge distribution observation](https://gamefaqs.gamespot.com/ds/928290-mario-and-luigi-partners-in-time/data).
  Associates NTR-ARME-USA and the American retail date.
- W1 — [JavTendo Gaming's castle playthrough](https://www.youtube.com/watch?v=ic9DSjklbDU&t=686s),
  August 14, 2025. At 11:28–11:58 Stuffwell coaches the two
  paired jumps against Boo. At 12:25–12:29 selecting the shell shows
  16 copies and an upper-screen demonstration. At 12:30–12:42
  Baby Mario rides, X is cued near contact, and B and A are cued
  for Luigi's and Mario's return kicks. At 12:49 the stock is 15,
  and at 12:52–12:59 Baby Luigi rides the next shell. At 13:09–13:25
  both final enemies appear, and the Green Shell menu shows 14 copies.
  At 13:34–13:39 Boo appears near Luigi, who takes a hit in the
  observed reply. At 13:45–13:49 the EXP and coin payout settles.
  These are route observations; starting resources and harm values
  are not generalised.
- W2 — [Zephiel810's Green Shell demonstration](https://www.youtube.com/watch?v=0TxJH5RBaF0),
  June 23, 2017, at 0:03–0:14. In a later encounter, one adult selects
  the target and kicks, the baby rides, and the shell returns to an
  adult and strikes again. This independently checks repeated shell
  contact, not the castle's exact target or reward script.
- W3 — [aWiibo's full retail playthrough](https://www.youtube.com/watch?v=huuca5hWuKI&t=2751s),
  October 7, 2024. At 45:51–46:08 the same carried jump lesson
  enters with different party health. At 46:25–46:55 the two
  Green Shell lessons lead into a final Goomba and Boo. At
  47:09–47:14 the shell damages the ground target while Boo
  remains available for Jump. At 47:24.25–47:25.25 Luigi jumps
  across Boo's approach, lands on it and shows a damage popup by
  Boo while Luigi's HP is unchanged. At 47:31–47:33 the fight pays out.
- R1 — [Bubba582's firsthand castle walkthrough](https://gamefaqs.gamespot.com/ds/928290-mario-and-luigi-partners-in-time/faqs/41726),
  castle tutorial section. Distinguishes the paired jump, the two shell
  lessons and the final two foes. Describes why Boo is not reached by
  the shell and how contact on a defensive jump can damage it.
- R2 — [KeyBlade999's independent castle route](https://gamefaqs.gamespot.com/ds/928290-mario-and-luigi-partners-in-time/faqs/63607),
  castle tutorial section. Confirms the actor bindings, return and
  impact timing, and jump against the floating Boo. Numerical enemy
  stats in the guides are not treated as shared evidence.

## Mechanical decomposition

### Action Genes

- `ACT-019` — Choose the acting adult's Jump or Bros. Item
  command and then address an enemy. PT-003–PT-006.
- `ACT-222` — During the decided action time the child and adult
  presses for the stomp, or the adult kicks and child's impact press
  for the shell. PT-003–PT-004.
- `ACT-223` — During Boo's attack use the targeted brother's jump
  at the chosen moment. PT-007.

### System Behaviour Genes

- `SYS-358` — Grade timed offensive inputs, modifying the stomp or
  the damage of a Green Shell contact. PT-003–PT-004.
- `SYS-736` — Advance the coached lesson from the paired jumps to
  the shell demonstrations before releasing the final exchange. PT-002.
- `SYS-1357` — A timely receiving kick continues the same attack to
  another pass. Losing the continuation window ends it. PT-004.
- `SYS-2171` — A carried participant supplies an additional timed
  contribution to the acting adult's move without choosing a separate
  action or adding a turn. PT-003–PT-004.
- `SYS-2172` — A defensive leap resolves as avoidance on clearance
  and can also damage the attacker if the defender lands on it.
  Failed clearance can instead cost health. PT-007.

### Constraint Genes

- `CON-269` — Green Shell attacks require a copy in stock. One is
  spent for the committed action, with the remaining kicks and
  optional impact belonging to the same use. PT-004–PT-005.
- `CON-926` — A rolling shell's travel stays at floor level. Use a reachable Goomba rather than expecting chain
  timing to make it reach an airborne Boo. PT-006.

### Information Genes

- `INF-142` — The battle shows descent, the returning shell, nearby
  enemy movement and contextual button cues to time the response.
  PT-003–PT-004, PT-007.
- `INF-700` — The upper screen shows an animated technique example
  with distinct inputs while the lower screen retains the stocked
  command selection. Watching it consumes nothing. PT-005.

### Objective Genes

- `OBJ-029` — Clear the final Goomba and Boo after the scripted
  lesson stages, then settle the encounter. PT-002.

### Time Genes

- `TIM-051` — Command choices are discrete. The running attack or
  enemy action accepts a nested real-time response without authorising
  a second command. The next turn selects a new action. PT-008.

## Reproducible transitions

| Current state | Operation | Next state or check | Evidence |
| --- | --- | --- | --- |
| Stuffwell starts the piggyback lesson with the babies carried. | Choose Jump against Boo. Time X then A for Mario's pair; in Luigi's lesson use Y then B. | The carried brother contributes within the chosen Jump. The tutorial advances to the shell lesson. | PT-002–PT-003, W1 11:28–12:05 |
| Goomba available and the first Green Shell is in stock. | Highlight the Green Shell, inspect the upper display, then commit it against the target. | A baby rides the moving shell. The first attack has one item cost. | PT-004–PT-005, W1 12:25–12:32 |
| The shell approaches a grounded enemy, then returns. | Use X or Y at contact for the rider. Use A or B for the adult receiving it on return. | Impact timing adds damage. The return kick keeps the action live; a failed continuation ends the chain. | PT-004, W1 12:32–12:42 and 12:52–12:59 |
| The final Goomba and floating Boo appear together. | Use ground reach for a grounded enemy and Jump to reach Boo. When attacked, jump on the threatened adult's button. | Attacks resolve in their own windows. The observed Boo hit costs Luigi HP; a timely jump can avoid or counter it. | PT-006–PT-008, W1 13:09–13:39, W3 47:09–47:26 |
| Final Goomba and Boo have been defeated. | Allow the battle's result to settle. | Experience and coins are credited. End before level-up choices. | PT-002, W1 13:45–13:49 |

## Strategic and experiential structure

- Committing an item spends stock. Continuing its passes relies instead
  on the timely receiving kick. The rider's bonus input is a separate
  opportunity. It can be skipped while concentrating on maintaining
  the adult returns.
- Choose for reach before choosing for execution. An airborne target
  is a different problem from getting more contacts on a grounded one.
- Offensive and defensive timing share the character buttons and live
  motion, but the opportunity and result belong to different actors'
  actions. A jump that merely clears an incoming body differs from a
  jump that lands on it.

## Replay and variation

- The recordings establish the same staged lesson. W1 shows two shells
  spent in its required uses. W3 also spends a shell during the free
  exchange and shows a different defence result. There is no fixed
  starting inventory or HP in the signature.
- The written traces agree on the principal target difference and
  paired inputs. Their numerical claims do not define the local model.
  Exact movement frames and the outcome of no-input runs remain open.

## Adjacent systems and history

- Later hammer commands and other Bros. Items use different controls
  and target relations. Field movement, ledges, separating the pairs,
  Time Holes, save state and overworld switches are separate systems.
- The published PAL booklet and Wii U product record locate the game
  historically. The selected target is the original US DS cartridge.

## Normalised genome

| Type | Genes |
| --- | --- |
| Action | `ACT-019`, `ACT-222`, `ACT-223` |
| System behaviour | `SYS-358`, `SYS-736`, `SYS-1357`, `SYS-2171`, `SYS-2172` |
| Constraint | `CON-269`, `CON-926` |
| Information | `INF-142`, `INF-700` |
| Objective | `OBJ-029` |
| Time | `TIM-051` |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `810` (`GAME-0001`–`GAME-0810`).
- Exact genome matches: none.
- Tied near matches: `GAME-0577` — People of Note (`7 / 22 = 0.318182`).
- Supported combination subsets: none.
- Scan date: 2026-12-02.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0577` — People of Note | Both select an eligible skill and target, use live timing to improve the action or defend, and clear a finite encounter. | People of Note budgets BP and resolves the visible musical measure before later ones. Partners in Time spends a single item to start a chain, delegates different presses to the adult and carried baby, and checks return and impact separately. | Near, `7 / 22 = 0.318182` |

## Taxonomy impact

- Reuse nine definitions and add five. Distinguish reachable height,
  independent animated instruction, paired contribution, a contact-dependent
  defensive counter and live windows nested in menu-based turns. Prior
  signatures and verified combinations are retained.

## Delta summary

## New facts

- [Observation | Corroborated | High] An adult participant can kick
  the shell onward, while the riding baby separately increases impact
  damage. The appropriate buttons depend on the participating characters.
- [Observation | Corroborated | High] The final field mixes a grounded and
  a floating target, so reach matters before spending shell stock.

## New genes

- `CON-926`, `INF-700`, `SYS-2171`, `SYS-2172`, `TIM-051`.

## New combinations

- None supported by the verified combination scan.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_551` separates
  the menu clock, animation window and carried actor's task from
  ordinary automatic turns, simultaneous team commands and active reserve.

## Negative results

- [Observation | Limited | High] One observed route cannot establish
  the target selector's rejection behavior, the precise attack clock
  or global initiative ordering.
- [Observation | Limited | High] The documented commands do not prove
  uniform damage or compatibility across regional cartridge revisions.

## Follow-up

- Continue [Selection 073](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_073.md)
  with Absolum on PlayStation 4.
