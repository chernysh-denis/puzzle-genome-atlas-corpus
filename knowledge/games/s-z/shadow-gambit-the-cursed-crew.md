---
game_id: GAME-0759
slug: shadow-gambit-the-cursed-crew
game_title: "Shadow Gambit: The Cursed Crew"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
  system:
    - SYS-2075
  constraint: []
  information:
    - INF-670
  objective:
    - OBJ-383
  time: []
---

# Game: Shadow Gambit: The Cursed Crew — Blink up to the first marked guard

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Afia, the exact height of the ledge and the wording of the teaching step
are parameters of the witnessed transition.

## Analysis scope

- Version / ruleset: commercial English Xbox Series X|S base game,
  released 17 August 2023. English Xbox Series X capture with
  controller prompts. Exact installed build and difficulty are
  unverified. The selected introduction is in Red Marley Rising on
  Morrow's Reach. Use Xbox controller input rules for the scoped case.
- Structured analysis target: `PLAT-XBOX-SERIES`; see
  [platform metadata](../../platforms/games.json).
- Entry: After the earlier climb, Afia regains control on the lower
  bank below a guard on the raised shoreline ruin. Start at the
  first Blink instruction when the active step is to use Blink on the
  guard. The guard still occupies the upper shelf.
- Primary decision loop: select Blink. Approach on the lower bank
  while looking at the marked elevated guard. Look for the line
  giving an available controller shortcut, then commit Blink at
  the addressed guard. Confirm that Afia reaches his height,
  the guard is down and the next instruction is active.
- Positive terminal: the Blink step gains credit and Afia regains
  movement beside the guard's old position on the upper shelf.
  The successor instruction points toward the tower ruin.
  Stop before handling the body or continuing to the tower.
- Negative branch: the visible guard initially has no shortcut line
  from the lower opening position. The instruction permits either
  approaching until the line appears or aiming with the cursor.
  There is no observed out-of-range command rejection; its handling
  and exact targeting range are unverified.
- Included: direct controller movement, selection of one named
  skill, its target availability cue, coupled dash and strike,
  and the replacement of the current lesson instruction on success.
- Excluded: the earlier dock guard and climb, alternate kills,
  body handling after the action, later tower encounters, crew
  selection and coordination, Shadow Mode, memory capture and
  restore, ability upgrades, DLC and trial builds. The alternate
  mouse-interface witness corroborates geometry and settlement,
  without determining controller controls or Xbox release identity.
- Direct-play status: no personal execution of the console game.
  The Xbox Store entry and developer's controller account establish
  product and inputs. Commercial game frames were inspected in the
  background without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SGC-001 | Xbox lists an English-capable commercial base game for Xbox Series X and Series S that released on 17 August 2023. The lead capture attributes Xbox Series X and shows Xbox button prompts in the first Blink lesson. | Confirmed | Corroborated | High | P1, P2; W1 2:26–2:28 |
| SGC-002 | In the Xbox lesson, Blink can be selected in the skill wheel and aimed at the guard. The lower-bank approach offers a direct shortcut when a thin line connects Afia to the target at sufficient proximity. This is a cue before commitment. | Confirmed | Corroborated | High | P2 controller controls; W1 2:26–2:28.5 |
| SGC-003 | The demonstrated Blink moves Afia from the bank to the occupied upper shelf and strikes the addressed guard there. The game displays a downed guard and Afia on the upper walkable surface. | Observation | Corroborated | High | P2; W1 2:28.5–2:31; W2 9:10–9:16 |
| SGC-004 | The named Blink objective receives a check and the instruction to reach the tower ruin becomes active. The guard and terrace are local teaching parameters, and the transition occurs before mission completion. | Observation | Corroborated | High | W1 2:27–2:31; W2 9:10–9:16 |

## Basic data

- Developer and publisher: Mimimi Games.
- Release: Xbox Series X|S commercial digital base game, 17 August 2023.
- Mechanical family: FAM-009. A local position and a visible action
  cue let the player judge the commitment against an elevated guard.
- Evidence checked 27 November 2026.

### Sources and limits

- P1. [Xbox Store base game listing](https://www.xbox.com/en-US/games/store/shadow-gambit-the-cursed-crew/9pgrfrjrq28f).
  Establishes distribution, platform, release date and publisher.
  The commercial base product is distinct from the Complete Edition bundle.
- P2. [Mimimi Games' account of the controller design on Xbox Wire](https://news.xbox.com/en-us/2023/08/22/shadow-gambit-the-cursed-crew-on-xbox-series-xs/).
  Head of Design Moritz Wagner describes direct gamepad control,
  the distance-crossing sabre skill and automatic targeting with
  manual adjustment. The developer also describes pause-to-plan,
  which is outside this single-character demonstration.
- W1. [Skycaptin5, Xbox Series X gameplay](https://www.youtube.com/watch?v=9Wi8hRRhvgM&t=146s).
  The in-game instruction appears at about 2:26–2:27.
  Local movement and the green line are visible before 2:28.5.
  The violet move begins on the low bank, reaches the guard by
  about 2:29 and is followed by the next objective and retained
  upper-shelf control. Platform is attributed by the recorder.
  The interface does not reveal physical button timing.
- W2. [Gamer Walkthroughs, Red Marley Rising commercial walkthrough](https://www.youtube.com/watch?v=SDX9SzU9kOI&t=541s).
  English mouse-interface recording, device and installed build
  unverified. The lesson appears around 9:01–9:06 and the guard
  is addressed and reached at about 9:10–9:16. Use the Xbox
  material for controller input and the lead version attribution.

## Mechanical decomposition

### Actions

- `ACT-008`: directly steer Afia on the lower approach, where the
  visible guard can be brought into the shortcut condition. Resume
  supported movement on the upper shelf after the action.
  SGC-002–SGC-003.
- `ACT-161`: commit the selected sabre ability to the addressed
  hostile. The player can use the controller's available shortcut
  on the shown target or aim manually. This action does not describe
  the system's movement to that target. SGC-002–SGC-003.

### System behaviour

- `SYS-2075`: a successful Blink resolves both rapid displacement
  toward the elevated guard and the targeted strike. It leaves Afia
  at the destination on the guard's ledge, where normal movement
  resumes. The two effects belong to the same skill activation.
  SGC-003.

### Constraints and information

- `INF-670`: the Xbox display produces an in-world line and local
  command cue when the selected skill offers a direct activation
  at the current target. Relative position affects shortcut
  availability. The cues do not disclose a numeric range or
  guarantee a separate future hit. SGC-002.
- Sufficient proximity for the shortcut is established. A universal
  sight, obstruction or maximum-height legality test is not
  established separately.

### Objectives and time

- `OBJ-383`: the active teaching step credits the successful use
  of the named ability on its marked guard, then exposes the next
  authored instruction. This is a local acceptance boundary.
  SGC-004.
- The samples show the cue, commitment and arrival in order.
  They establish no separate countdown, pause plan or time-loss
  objective in this packet.

## Reproducible transitions

| From | Input | Observed or documented successor | Evidence |
| --- | --- | --- | --- |
| Lower bank, Blink selected, guard visible above | Move on the lower approach until the shortcut line appears | The live field connects Afia to the guard and offers the direct command. The guard has not yet been struck. | W1 2:27–2:28.5; P2 |
| The local shortcut offered | Confirm Blink at the marked guard | The violet move leaves the bank and reaches the guard's ledge. The strike resolves at the destination. | W1 2:28.5–2:30; W2 9:10–9:15 |
| Afia on the upper shelf beside the downed guard | Observe credit and regain movement | The Blink teaching step is checked, and the tower-ruin instruction appears. Afia can move on the higher surface. | W1 2:29–2:31; W2 9:13–9:16 |

## Strategic and experiential structure

Reposition first and use the line as evidence that the shortcut is
available. The selected target is also the endpoint of the coupled move.
A shot from the original bank would leave the player on a lower level.
The visible progress change confirms that the lesson accepted the use.

## Replay and variation

The Xbox prompt documents cursor aiming as an alternative to the
proximity shortcut. The mouse-interface witness shows the same elevation
transition with a different selection presentation. These traces neither
set the exact targeting volume nor establish how an attempted use fails.

## Adjacent systems and history

The developer identifies shared plan execution and memory restoration
as features of the game. Neither is caused by this Blink or required by
the bounded coaching step. The preceding and subsequent guard decisions
belong to different encounters.

## Normalised genome

- Action: ACT-008, ACT-161.
- System Behaviour: SYS-2075.
- Constraint: none separately isolated.
- Information: INF-670.
- Objective: OBJ-383.
- Time: none separately isolated.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `758` (`GAME-0001`–`GAME-0758`).
- Exact genome matches: none.
- Tied near matches: `GAME-0728` — Metal Warriors (`2 / 10 = 0.200000`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Metal Warriors (GAME-0728)](../m-r/metal-warriors.md) | ACT-008, ACT-161 | Both position the controlled actor and direct an attack at a reachable hostile. Metal Warriors sustains pilot flight through held thrust and checks an encounter rescue and exit. Afia instead targets a guard from below and has movement and a sabre strike resolved by one accepted Blink, which advances the teaching step. | Near, `0.200000`. |

## Taxonomy impact

Reuse two action genes. Add one resolution rule, one information rule
and one objective for the credited teaching step. The targeting line,
the actual transfer and strike, and the lesson verdict are distinct.
See [TAXONOMY_CHANGE_502](../../../research/taxonomy-changes/TAXONOMY_CHANGE_502.md).

## Negative results

- A visible guard and an offered shortcut are separate states.
- The line shows an opportunity before commitment. It neither moves
  the body nor awards the teaching step.
- The strike and repositioning arise from one named use. There is no
  claim that ordinary melee can be initiated from the same bank.
- No exact recharge, range, forced wait, guard retaliation or general
  traversal through barriers follows from this one route.

## Delta summary

Add the first commercial Xbox Blink lesson, from lower-bank positioning
and automatic readiness feedback through the strike and taller ground.

## New facts

- The Xbox shortcut cue appears while Afia and the target still occupy
  different elevations.
- The accepted Blink settles the current instruction and makes the
  higher shelf Afia's location.

## New genes

SYS-2075, INF-670 and OBJ-383.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

One system behaviour, one information rule and one objective. See
[TAXONOMY_CHANGE_502](../../../research/taxonomy-changes/TAXONOMY_CHANGE_502.md).

## Next recommended game

Continue Selection 067 with the original PlayStation Heart of Darkness.

## Why this game

The target of the chosen attack determines where the player can move
next. The console cue gives the decision a visible eligibility boundary.

## Review status

Reviewed 2026-11-27. Two commercial witnesses agree on the ledge and
credited Blink. Controller-specific eligibility is established by the
Xbox instruction and first-party description. Exact installed build and
failure handling remain outside the evidence.
