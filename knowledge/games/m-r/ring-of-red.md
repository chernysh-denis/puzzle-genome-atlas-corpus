---
game_id: GAME-0991
slug: ring-of-red
game_title: Ring of Red
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-189
    - ACT-1136
  system:
    - SYS-2443
    - SYS-2444
  constraint:
    - CON-991
  information:
    - INF-832
  objective: []
  time:
    - TIM-003
---

# Game: Ring of Red — Carry a grid position into a live aiming exchange

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Moving one unit on the operation grid changes where an opponent can meet it.
An ensuing attack opens a live engagement at a range set by the two squares.
The defending player can change that range and choose when to fire.

## Analysis scope

- Version / ruleset: North American commercial PlayStation 2 release,
  March 2001, `PLAT-PLAYSTATION-2`, NTSC-U/C disc `SLUS-20145`.
  Mechanics are checked against Konami's English North American manual
  and an attributed English recording of the retail PS2 campaign.
- Entry: the early campaign exercise after the first scripted clashes.
  Ryoko has 208 HP. On Day 1 at 17:40, a river square is in her
  highlighted movement range and the map shows two hostile units ahead.
- Primary decision loop: choose the river destination and commit the
  observed move with Recovery. When one Loyal Army vehicle moves from
  the bridge to attack Ryoko from an adjacent square, start the live
  encounter at Short range, retreat to Medium range, let the gun
  become ready, select VS AFW, and decide when to fire as accuracy rises.
- Exit: Ryoko's first ordinary shot in this engagement hits for 58 and
  the opponent's HP falls from 200 to 142. The live encounter continues.
- Included: one committed destination, the opponent's approach and target,
  the opening range carried from the grid, live retreat, gun loading,
  the target sight, firing and the visible result of that shot.
- Excluded: general terrain and recovery formulas, tactical standby
  scheduling, the intermediary move of the other friendly pilot, the
  rest of the encounter and mission, infantry, special shells, Maximum
  Attacks, close combat and other editions.
- Direct-play status: no direct play. The North American booklet identifies
  the ruleset, while English PS2 footage supports the scoped sequence.
  The video does not expose its disc serial, inputs or native timing.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| ROR-001 | Konami sold the North American commercial release for NTSC-U/C PlayStation 2 in March 2001. Release catalogues identify it as SLUS-20145. | Confirmed | Corroborated | High | P1, P2, S1, S2 |
| ROR-002 | On Day 1 at 17:40 Ryoko selects the River destination, uses Recovery and ends on the selected cell with 228 HP instead of 208. | Observation | Corroborated | High | P1, R1 |
| ROR-003 | The Loyal Army walker approaches from the bridge and attacks across a shared cell edge. The matchup card and opening live view report Short. The manual maps edge adjacency to Short and diagonal adjacency to Medium. | Observation | Corroborated | High | P1, R1 |
| ROR-004 | The live retreat takes the range from Short to Medium. A ready gun enables VS AFW, which opens the opposing walker in the target sight. | Observation | Corroborated | High | P1, R1, S3 |
| ROR-005 | The opposing shot does not reduce Ryoko's visible 228 HP in this exchange. After the view returns to her aim, Medium stays constant and the displayed accuracy rises from 70.11% at 26:42 to 80.85% at 26:45.25. | Observation | Corroborated | High | P1, R1 |
| ROR-006 | The player fires after the 80.85% frame. The impact displays 58, and the returning live panel shows 142 HP on the Loyal Army side and renewed loading. | Observation | Direct | High | R1 |

## Basic data

- Release / origin: developed and published by Konami. The North American
  retail disc and booklet establish the platform and commercial ruleset.
- Mechanical family: `FAM-009`, tactical forecast and counterplay.
  Commitment on the grid changes the opening of a fight where the player
  then manages exposure, current separation and timing.
- Primary sources:
  - **P1** [Konami North American instruction booklet](https://oldgamesdownload.com/wp-content/uploads/manuals/ring-of-red_ps2_manual_usa_en_b5w.pdf).
    Printed pp. 9–11 cover movement, Attack, Recovery and the opening range.
    Pages 13–15 describe the live HUD, load eligibility and accuracy changes
    while sighting. Page 16 describes the wider battle limit.
  - **P2** [Konami North American catalogue advertisement](https://www.gamingalexandria.com/ps2/Shadow%20of%20Destiny/Shadow%20of%20Destiny%20-%20Manual.pdf#page=1),
    inside the Shadow of Destiny manual, identifies Ring of Red as an
    available PlayStation 2 release and uses NTSC-U/C distribution copy.
- Recorded play:
  - **R1** [Shadow is gonna kill ya, Missions 01 and 02 on PS2](https://www.youtube.com/watch?v=XL8o_K2o0So&t=1530s),
    published July 21, 2019. At 25:33–25:37 the Ryoko map record
    identifies the destination, Recovery selection and resulting location.
    At [25:47–25:52](https://www.youtube.com/watch?v=XL8o_K2o0So&t=1547s)
    the hostile leaves the bridge, stops directly beside Ryoko, and the
    matchup card lists Ryoko 228, Loyal Army 200 and Short. At 26:08
    the retreat arrow is active and the range still reads Short.
    By 26:30 the live battle reads Medium. The sight is present at 26:32,
    followed by the enemy fire animation. In the returned sight around
    [26:42–26:46](https://www.youtube.com/watch?v=XL8o_K2o0So&t=1602s),
    accuracy rises at constant Medium range before the player fires.
    At 26:49 the impact reads 58. At 26:52 enemy HP is 142.
- Supporting sources:
  - **S1** [MobyGames release catalogue](https://www.mobygames.com/game/12467/ring-of-red/releases/).
    Separates the North American retail release from Japanese and European
    editions and the later digital release.
  - **S2** [PCSX2 compatibility record](https://wiki.pcsx2.net/index.php/Ring_of_Red).
    Separates the North American disc serial from the other retail and
    trial builds. It does not identify the disc used to record R1.
  - **S3** [Hardcore Gaming 101 retrospective](https://www.hardcoregaming101.net/ring-of-red/).
    Corroborates map turns, live encounters, loading, and a ready shot
    becoming more accurate with time in the sight.

## Mechanical decomposition

### Action genes

- `ACT-189`: address Ryoko and choose a reachable River destination,
  then commit the route with the selected action.
- `ACT-008`: retreat under local movement controls in the live encounter.
  This changes current separation without moving a map token.
- `ACT-1136`: enter the target sight of the loaded gun and separately
  commit the ordinary shot at the chosen moment.

### System behaviour genes

- `SYS-2443`: the opponent's adjacent map attack opens a separate
  engagement with Short as its starting range. Live movement changes
  that state. The manual documents Medium on the diagonal and Long
  at wider eligible grid offsets.
- `SYS-2444`: current accuracy rises over time in the sight. A shot
  commits with the then-current chance. The manual notes that
  incoming damage can reduce the chance before commitment.

### Constraint genes

- `CON-991`: the gun must be loaded before VS AFW makes the sight
  available. Loading and improving an already available shot are
  separate time intervals.

### Information genes

- `INF-832`: range category, loaded status, clock and sight percentage
  supply different evidence for waiting or firing. After the shot, the
  impact value and opponent HP indicate what actually happened.

### Time genes

- `TIM-003`: local movement, loading and aim responses run during the
  live encounter. The window for waiting is bounded by the opponent
  and the remaining time.

## Reproducible transitions

| Before | Action | Observed resolution | What it establishes | Claim |
| --- | --- | --- | --- | --- |
| Ryoko is active and the River cell is highlighted | Choose that destination and confirm Recovery | She occupies the river cell and has 228 HP | A map choice commits a position before the live exchange | ROR-002 |
| Ryoko is on the River and the enemy is by the bridge | Observe the Loyal Army move and adjacent attack | The matchup opens at Short between those two vehicles | Tactical distance determines the opening condition | ROR-003 |
| Ryoko defends from Short | Retreat, finish loading and enter VS AFW | The live range changes to Medium and the sight displays current accuracy | Live range and aim are distinct from map placement and load readiness | ROR-004 |
| The enemy shot has passed without visible HP loss to Ryoko | Stay in the returned sight for several seconds | The accuracy rises from 70.11% to 80.85% while the range stays Medium | Waiting in aim can improve the current chance without another position change | ROR-005 |
| The sight has reached 80.85% | Commit the normal shot | Impact displays 58 and enemy HP drops from 200 to 142. Reload resumes | The indicated chance preceded a concrete result, with no guarantee implied | ROR-006 |

## Strategic and experiential structure

- The final map distance is meaningful even when the opponent initiates
  the fight. The live retreat can then change its initial condition.
- A full load permits the aim decision. Waiting with a loaded shot trades
  a rising chance against remaining time and enemy actions.
- The enemy's unsuccessful shot demonstrates why aim progress is exposed
  during a two-sided encounter. This packet observed no actual aim loss
  from a hit to Ryoko.

## Replay and variation

- Use the recorded campaign state before the river move. Check the same
  two map positions and the initial range before starting the fight.
- Compare the final seconds of the same sight at unchanged Medium range.
  For another trial, commit earlier and record the visible chance and
  result. The observed hit does not estimate a success distribution.

## Adjacent systems and history

- The Recovery choice also raises Ryoko's starting HP in the observed
  exchange. Recovery amount and action-delay formulas are outside this
  signature. Formation, shell and crew effects were not varied.
- The 2011 digital rerelease and the other retail regions are distinct
  products and were not treated as evidence for platform parity.

## Normalised genome

| Type | Active gene IDs | Scope |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-189`, `ACT-1136` | Live retreat, map destination and deliberately timed fire |
| System behaviour | `SYS-2443`, `SYS-2444` | Carry map distance into combat and raise aimed accuracy |
| Constraint | `CON-991` | Full load before target sight |
| Information | `INF-832` | Range, load, clock, chance and result are visible distinctly |
| Objective | none | Ends with the first ordinary hit in this encounter |
| Time | `TIM-003` | Battle time continues while the player acts |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `990` (`GAME-0001`–`GAME-0990`).
- Exact genome matches: none.
- Tied near matches: `GAME-0391` — Uncharted 2: Among Thieves (`2 / 11 = 0.181818`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0391` Uncharted 2: Among Thieves | `ACT-008`, `TIM-003` | Both accept local motion while events progress. The suspended-train escape uses unstable support and a cliff destination. Ring of Red inherits the map distance, changes it under live pressure and commits a probability-bearing shot. | Near, `0.181818`. |

- New genes: `ACT-1136`, `SYS-2443`, `SYS-2444`, `CON-991`, `INF-832`.
- Classification result: `New gene`.
- Evidence and reasoning: opening range, load eligibility, accumulated
  accuracy, discharge choice and information have distinct boundaries.

### Preserved research notes

- New genes: `ACT-1136`, `SYS-2443`, `SYS-2444`, `CON-991`, `INF-832`.
- Classification result: `New gene`.
- Evidence and reasoning: opening range, load eligibility, accumulated
  accuracy, discharge choice and information have distinct boundaries.

## Taxonomy impact

- Registry changes: five Active genes and three reused genes.
- Taxonomy-change record: [Taxonomy Change 727](../../../research/taxonomy-changes/TAXONOMY_CHANGE_727.md).
- Candidate terms: inherited opening range, separate load and aim time,
  and current fire chance.

## Negative results

- The Short start does not lock the encounter to the same range.
- A higher displayed accuracy does not demonstrate an automatic or
  guaranteed hit, and the first player hit does not end the fight.
- No verified combination is a proper subset of the scoped genome.

## Delta summary

Scope: follow Ryoko's chosen River position through an adjacent enemy
attack, a live retreat and a first ordinary hit after waiting in the sight.

## New facts

- [Observation | Corroborated | High] The grid supplies the opening range.
  Inside the engagement, current separation, load and aim evolve separately.
  ROR-003–ROR-006.

## New genes

- [Observation | Corroborated | High] `ACT-1136`, `SYS-2443`, `SYS-2444`, `CON-991`, `INF-832`.

## New combinations

- [Observation | Direct | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_727`.

## New questions

- How does a confirmed damaging hit during this same Medium-range
  sight change the displayed accuracy before the player fires?

## Next recommended game

- [Hypothesis | Limited | Medium] *Tangle Tower*, full Android release.
- Optimisation criterion: use one clue in an early deduction and record the
  investigation action that becomes available.
- Expected information gain: distinguish a clue's availability, its
  admission into a deduction and the ensuing investigation permission.
