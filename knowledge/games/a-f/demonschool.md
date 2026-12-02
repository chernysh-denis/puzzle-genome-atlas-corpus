---
game_id: GAME-0816
slug: demonschool
game_title: Demonschool
analysis_status: reviewed
reviewed: 2026-12-02
combination_ids: []
gene_ids:
  action:
    - ACT-062
    - ACT-998
  system:
    - SYS-020
    - SYS-2181
  constraint:
    - CON-001
    - CON-927
  information:
    - INF-001
    - INF-705
  objective: []
  time:
    - TIM-052
---

# Game: Demonschool — First harbour planning turn

## Analysis scope

- Version / ruleset: commercial English PlayStation 5 base game, PlayStation
  Store product `UP2251-PPSA15170_00-0685588062806723`, released November 19,
  2025. The first-turn rules are reconstructed from a December 12 PS5
  recording with PlayStation prompts and corroborating release-window
  sources. The installed PS5 build is unknown.
- Entry and exit: start on the harbour grid in the first gangster fight,
  when the tutorial asks Faye to plan her first kick with Namako present.
  Stop when the first Action phase has resolved, surviving opponents have
  responded and Planning returns. The later rewind prompt in this same
  battle corroborates the draft's edit boundary.
- Primary decision loop: inspect the grid, select a student and plan a
  straight approach into a target. Use the resulting draft positions to
  plan the next action. Spend shared action points by alternating students
  when useful. Set up a pull, stun or collision, then hold Action and
  watch the party sequence resolve before the enemy response.
- Completion: the reviewed plan spends seven of eight shared points.
  The display projects two defeats. Action begins from the pre-plan
  combat state, and the two defeats register during playback. The game
  returns to Planning with surviving and newly arrived opponents.
- Included: fixed cells, occupied positions, candidate paths, the selected
  student's next cost and shared pool, contextual attacks, Namako's
  normal pull and stun, Faye's push and collision, pre-commit revision
  and the separation between party resolution and the hostile response.
- Excluded: later sidesteps, special points and attack variants, ally
  elemental combos, the exact opponent deployment schedule, battle-ending
  threshold and portal entry, rank rewards, school schedule, relationships,
  stat development and expansion content. The `2/8` counter is evidence
  of the first turn's state, without a complete test of battle settlement.
- Direct-play status: no own PS5 session or installed-build inspection.
  Background silent frame review compared an attributed PS5 recording,
  a release-week capture and developer rules. Capture labels and prompts
  support platform identification without proving a specific installed
  version or current-build parity.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| DS-001 | The scoped packet uses the released PS5 base game and opens at the harbour's first guided two-student fight. | Observation | Corroborated | High | P1, P2, W1 |
| DS-002 | The player selects a student and a target tile. The ordinary command follows a straight line and deals the student's contextual effect if an eligible target is in the path. | Observation | Corroborated | High | P2, W1, W2 |
| DS-003 | The first three ordinary commands of one student in a turn cost one, two and three points from the shared pool. One unspent point cannot buy a two-point command. | Observation | Corroborated | High | P3, W1, W2 |
| DS-004 | A normal Faye hit pushes one tile. After a push into a second gangster, both can take collision damage and the second is pushed. | Observation | Corroborated | High | W1, W2 |
| DS-005 | Namako's ordinary pass-through does not deal direct damage. It pulls the target one tile, stuns it and reduces its defence for the following attack. | Observation | Corroborated | High | W1, W2 |
| DS-006 | Planning shows provisional positions, targets, points and defeats. Holding Action begins a separate phase with the draft sequence resolving before surviving enemies act. | Observation | Corroborated | High | P2, W1, W2 |
| DS-007 | Rewind removes the last proposed step and permits another one before commit. The next harbour draft demonstrates this. It does not undo the finished first turn. | Observation | Corroborated | High | P1, P2, W1 |
| DS-008 | The first planning display reaches 2/8, but Action opens with 0/8 and the counter reaches 2/8 again as attacks settle. The next Planning transition follows the hostile movement. | Observation | Direct | High | W1 |

## Basic data

- Release / origin: Necrosoft Games tactical RPG published by Ysbryd Games.
  The PS5 storefront launched the base game on November 19, 2025.
- Platform or physical form: `PLAT-PLAYSTATION-5`, English-language digital
  base release. The first recorded cycle retains the authored tutorial prompts.
- Mechanical families: `FAM-009` for draft dispositions, projected command
  costs, displacement setup and responses after committing a plan.
- Primary sources accessed 2026-12-02:
  - P1: [PlayStation Store base product](https://store.playstation.com/en-us/product/UP2251-PPSA15170_00-0685588062806723),
    official PS5 product, release date and the planning rewind feature.
  - P2: [Necrosoft Games, Demonschool press kit](https://press.necrosoftgames.com/demonschool/)
    and [the developer's mechanical overview](https://necrosoftgames.com/demonschool/).
    These describe motion-triggered context, editable planning and a
    separate Action phase. The release build is checked against W1.
  - P3: [Developer interview at PAX West](https://www.videogamesgood.com/post/demonschool-delivers-active-tactics-rpg-necrosoft-ysbryd-pax-west-2023-hands-on-interview),
    attributed explanation of per-character cost increments. The
    interview predates launch. The release tutorial and spent pool in
    W1 and W2 establish the values for this packet.
- Firsthand records accessed 2026-12-02:
  - W1: [piep91, Demonschool PS5 gameplay](https://www.youtube.com/watch?v=LVFsh4k3TEI&t=345s),
    posted December 12, 2025. At about 05:45–06:00 the tutorial explains
    the first kick and point cost. Around 06:15–06:27 Namako's first
    command moves through the target. Around 06:30–06:46 Faye's next
    two commands exploit the lowered defence and the line of enemies.
    At 06:46 the forecast is two defeats with one point remaining.
    At approximately 06:52–07:06 the counter resets for playback, the
    two defeats register, enemies move and Planning returns.
    At 07:50–07:57 the next draft teaches removal of the last step.
  - W2: [Zoddronite release-week full game capture](https://www.youtube.com/watch?v=Qr2jjNS1P40&t=375s),
    November 23, 2025. Around 06:15–06:33 the starting kick and initial
    cost appear. Around 06:51–06:59 the other student's first attack
    is selected and described. By 07:33 the first Action has advanced
    to the enemy response with two defeats registered. The description
    lists multiple systems and does not establish the capture platform.

## Mechanical decomposition

### Action Genes

- `ACT-998`: select a student and one legal destination on a straight
  path. An eligible target on the path converts the advance into
  that student's contextual attack without selecting a separate normal
  attack from a menu.
- `ACT-062`: during planning, remove the last provisional move and
  change the subsequent sequence. The next harbour draft directly shows
  the rewind and the replacement with a setup from Namako.

### System Behaviour Genes

- `SYS-020`: Faye's normal hit pushes its target. If that target collides
  with another gangster in the shown line, both take damage and the second
  can be pushed onward. The next choice can use the resulting positions.
- `SYS-2181`: Namako travels through an eligible target, draws it one
  cell toward her approach and applies stun and defence reduction. Her
  normal move is preparation without direct damage. Faye's next hit
  benefits from the weakened defence.

### Constraint Genes

- `CON-001`: the dock's finite grid exposes persistent selectable cells
  and their occupants. The straight path and collision depend on this
  addressing.
- `CON-927`: the shared pool pays a separate escalating tariff for each
  student. Faye's three commands cost one, two and three. Namako's first
  costs one even after Faye has acted. A remaining point cannot pay her
  next cost of two.

### Information Genes

- `INF-001`: inspect the current tile positions and exposed unit state
  before choosing the approach. Later enemy choices are not disclosed
  as a complete precommitted intent table.
- `INF-705`: the path highlights, damage or status indicators and
  current draft board show what has been proposed. Separate AP cost
  marks and pool tokens show the next price and available points.
  The first draft's rising defeat counter is provisional.

### Objective Genes

- None independently scoped. The encounter displays eight required
  defeats and a target of three turns. The reviewed cycle supplies
  two defeats. A full objective and rank trial is outside the packet.

### Time Genes

- `TIM-052`: the game successively projects a changeable party draft.
  Hold Action to resolve its sequence from the actual starting state.
  Surviving opponents respond afterward. The next Planning phase receives
  the settled state and a renewed ordinary pool.

## Reproducible transitions

| Before | Choice or event | Bounded resolution | Claim |
| --- | --- | --- | --- |
| First harbour planning grid, eight AP | Select Faye and the marked line | The draft kick pushes the target one tile. Faye's next price becomes two. | DS-002–DS-004 |
| Namako has no drafted move | Select her marked path through the target | One point is assigned. The target is pulled, stunned and weakened without direct normal attack damage. | DS-003, DS-005 |
| Weakened target within Faye's next path | Plan her second hit | Two points are assigned. The prior status affects the forecast damage. | DS-003, DS-005 |
| Two gangsters aligned in Faye's line | Plan her third hit | Three points are assigned. Collision harms both and moves the second. The draft shows two defeated and one unused point. | DS-003, DS-004, DS-008 |
| Accepted plan awaiting Action | Hold the Action command | Playback starts from the live pre-plan state and records two defeats. The hostile response precedes renewed Planning. | DS-006, DS-008 |
| A tentative strike in the following draft | Use the prompted Rewind command | The provisional strike is removed. A new Namako setup can replace it within the current draft. | DS-007 |

## Strategic and experiential structure

A direction can spend points on both travel and an attack. A prior
move can make a later route useful by putting a unit somewhere else
or leaving it vulnerable. The shared pool favours comparing the next
price of each student against the value of keeping the same attacker.
The provisional kill display helps judge the plan before Action.

## Replay and variation

W1 and W2 contain the same opening lesson and support the initial moves.
The PS5 run establishes the particular two-defeat sequence and the
next-draft rewind. This evidence does not establish a free choice at
every forced tutorial prompt, the exact AI selection algorithm or the
result of moving all units at once in a different encounter.

## Adjacent systems and history

The later harbour prompts introduce a lateral step, special points and
elemental ally combinations. They occur after the first cycle and have
separate costs and eligibility. In its December 19 patch notes the
developer separately reports distribution to PS5 and publishes computer
build numbers. Those numbers do not identify the reviewed PS5 recording.
See the [developer update history](https://steamcommunity.com/app/1900250/allnews/).

## Normalised genome

| Type | Genes |
| --- | --- |
| Action | `ACT-062`, `ACT-998` |
| System behaviour | `SYS-020`, `SYS-2181` |
| Constraint | `CON-001`, `CON-927` |
| Information | `INF-001`, `INF-705` |
| Objective | None scoped independently |
| Time | `TIM-052` |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `815` (`GAME-0001`–`GAME-0815`).
- Exact genome matches: none.
- Tied near matches: `GAME-0048` — Tactical Breach Wizards (`4 / 19 = 0.210526`).
- Supported combination subsets: none.
- Scan date: 2026-12-02.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0048` — Tactical Breach Wizards | `ACT-062`, `CON-001`, `INF-001` and `SYS-020`. Both show an addressable current board, permit tactical draft revision and use attack displacement. | Tactical Breach Wizards offers distinct unit abilities and a Foresee step that simulates the hostile response. Demonschool uses the target of a straight movement command to select the normal attack. Its party pays escalating costs, then replays the accepted draft before enemies move. | Near, `4 / 19 = 0.210526` |

## Taxonomy impact

- Reuse four definitions and add five. The additions separate
  directional context, movement through and pulling a weakened
  target, shared escalating prices, draft information and the
  boundary between planning, Action and enemy response.

## Delta summary

## New facts

- [Observation | Corroborated | High] Normal commands derive
  contextual attacks from the selected path and the acting student.
- [Observation | Corroborated | High] The shared pool pays per-student
  escalating prices. The observed draft can finish with one unusable
  point remaining.
- [Observation | Direct | High] Two projected defeats precede the
  actual Action phase, where the same two defeats settle.

## New genes

- `ACT-998`, `CON-927`, `INF-705`, `SYS-2181` and `TIM-052`.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_556` records
  the five independent boundaries and the reused tactical genes.

## Negative results

- [Observation | Limited | High] The recording does not identify its
  installed PS5 version or establish exact AI selection and reinforcement
  predicates.
- [Observation | Corroborated | High] The action points are shared.
  The cost progression is counted separately for each student.

## Follow-up

- Continue [Selection 074](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_074.md)
  with SkyGunner on the original North American PlayStation 2 disc.
