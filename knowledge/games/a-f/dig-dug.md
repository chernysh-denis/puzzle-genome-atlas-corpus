---
game_id: GAME-0754
slug: dig-dug
game_title: "Dig Dug"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
  system:
    - SYS-037
    - SYS-045
    - SYS-911
    - SYS-2063
    - SYS-2064
    - SYS-2065
    - SYS-2066
    - SYS-2067
    - SYS-2068
  constraint:
    - CON-183
    - CON-767
  information:
    - INF-001
  objective:
    - OBJ-002
    - OBJ-382
  time:
    - TIM-003
---

# Game: Dig Dug — settle the first underground maze

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The four monsters, three rocks, four soil colours and carrot are parameters
of the opening round.

## Analysis scope

- Version / ruleset: Namco's 1982 commercial arcade game, original
  cabinet rules with English status text, single-player Round 1.
  The lead capture is attributed to the Namco revision 2 arcade
  program under Mame32Plus 0.116 with rapid-fire input. Rapid fire
  is a recording configuration. It does not change the admitted
  input rule, which follows the original operator instructions.
  The Atari booklet describes the licensed arcade game. The other
  witness revisions and cabinet switch settings are not established.
- Structured analysis target: `PLAT-ARCADE-CABINET`; see
  [platform metadata](../../platforms/games.json).
- Primary decision loop: steer into a tunnel or cut new ground at
  a slower rate. Read the mobile enemies, the reachable straight
  pump line and the rocks. Pump one enemy to hold it or finish
  inflating it, or draw multiple bodies under a boulder and leave
  its drop column. Choose whether to intercept the final fleeing
  enemy or let it go while retaining lives.
- Entry: the first Player 1 Ready clears after the automatic
  entry shaft, with three Pookas, one Fygar and three rocks.
- Positive terminal: no unresolved enemy remains, the credited
  score carries forward and the changed layout identifies Round 2.
  Stop before a new controlled move in that layout.
- Failure and retry: a lethal enemy, flame or rock contact takes
  a life. The first round may resume if stock remains. Exhausting
  the stock ends the credit. The reviewed failure trace resumes
  the existing maze.
- Included: cardinal excavation and retained passages, the pump
  and reversible inflation, hostile locomotion and ghost form,
  horizontal flame, boulder release and its impact, life accounting,
  optional carrot from the documented two-rock threshold, score,
  inspection of the complete current field and the round transition.
- Excluded: attract-mode routine as a player attempt, alternate
  coin and life-switch settings as experimental variables, bonus-life
  accrual beyond the observed scores, paid Continue, later layouts,
  two-player turns, home ports, later reissues and ROM-level collision
  or timing formulas.
- Potential scoped module: later rounds with several boulders,
  independent carrot recovery and alternative enemy compositions.
- Direct-play status: no personal play on a cabinet or emulator.
  The original operating booklet and three attributed traces were
  reviewed. Frames were sampled in the background without audio.
  Rapid-fire settings and unverified ROM revisions limit exact
  input, latency and cross-revision claims.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| DIG-001 | The original 1982 arcade opening starts with four enemies and three rocks, after a central entry shaft and Ready prompt. | Confirmed | Corroborated | High | P1; M1 pp. 1-12 to 1-13; W2 0:27–0:35; W3 0:38–0:45 |
| DIG-002 | Cardinal travel into dirt creates a retained tunnel more slowly than travel in already open ground. New excavation credits points. | Confirmed | Corroborated | High | M1 pp. 1-12 and 1-14; W2 0:35–0:47; W3 0:45–0:48 |
| DIG-003 | A straight pump hit attaches to one enemy. Inflation holds it temporarily. Continuing can burst it, while stopping early allows it to shrink and move again. | Observation | Corroborated | High | M1 p. 1-13; W1 1:42–1:45; W2 0:48–0:52; W3 0:48–0:52 |
| DIG-004 | Enemies can leave chambers by changing into eyes and travelling through dirt. The eyes re-form as an ordinary opponent in an open route. Fygar can instead project a horizontal flame through thin earth. | Confirmed | Corroborated | High | M1 p. 1-13; W1 1:53–1:56; W2 0:38–0:50; W3 0:55–1:02 |
| DIG-005 | Clearing under a boulder and leaving its column releases a falling hazard. One drop can crush several enemies at once for a shared reward. W2 scores 6,000 for all four, and W3 scores 2,500 for two. | Observation | Corroborated | High | P1; M1 pp. 1-13 to 1-14; W2 0:52–0:58; W3 1:02–1:06 |
| DIG-006 | A lethal contact spends a life and returns the player to Ready in the same round if stock remains. W1 retains the dug passages, score and earlier enemy removal. | Observation | Corroborated | High | M1 p. 1-13; W1 1:54–2:04 |
| DIG-007 | The booklet records one optional carrot after the second rock drop in Round 1. Touching it within its limited window gives bonus points. The single-rock clear in W2 does not trigger it. | Confirmed | Corroborated | Medium | M1 pp. 1-13 to 1-14; W2 recorder's description and 0:52–0:58; P1 |
| DIG-008 | Bursting or crushing all required enemies starts the next round. The last remaining enemy may flee to the upper-left surface exit when not intercepted. That documented alternate does not award a defeat. | Confirmed | Corroborated | High | M1 pp. 1-12 to 1-14; P2; W2 0:55–0:58; W3 1:06–1:12 |

## Basic data

- Developer and original publisher: Namco. Atari manufactured an
  original North American arcade edition under licence.
- Platform: original 1982 arcade cabinet. Round 1 has one flower marker,
  three Pookas, one Fygar and three stones.
- Evidence checked: 27 November 2026.

### Sources and limits

- P1. [HAMSTER's licensed Dig Dug product history](https://www.arcadearchives.com/en/title/aca-218/).
  Names Namco and 1982 and explains the pump, shared rock impacts and
  vegetable score items. The modern wrapper is not the analysis target.
- M1. [Atari original arcade operating manual](https://www.mamechannel.it/files_free/arcade_manuals_unpacked/digdugat.pdf),
  pp. 1-12–1-14. Atari's play rules and scoring table for the licensed
  machine. This is not evidence of identical code across revisions.
- P2. [Atari Coin Connection, April/May 1982](https://www.atarimania.com/mags/pdf/atari-coin-connection-vol-06-num-03.pdf#page=2).
  Atari's launch operator bulletin explicitly allows a round to end with
  one enemy escaping. It describes the enemy appearing in the next round.
  The identity of a carried opponent was not tested in the Namco replay.
- W1. [Old Classic Retro Gaming, play after attract](https://www.youtube.com/watch?v=FqGV76RcL50&t=90s).
  The first credited maze starts after the attract demo. The capture
  shows the first death and continued excavated layout at 1:55–2:04.
  The first round finishes with a pump at about 2:28 and Round 2 at 2:31.
- W2. [Replay Burners, KIN playing Namco revision 2](https://www.youtube.com/watch?v=rzdEOqinvFQ&t=26s).
  The caption identifies Mame32Plus and rapid fire. Both the machine
  display and the separate frame legend distinguish the round, and
  the 6,000 credit is visible in the machine display. The 0:35–0:58
  route gathers all four enemies and drops a single rock. Use the
  manual for cabinet button semantics, not the replay's input rate.
- W3. [hirudov, arcade longplay](https://www.youtube.com/watch?v=emJHrI6GVTg&t=38s).
  A distinct labelled Round 1. The recording shows a vertical pump
  defeat, a two-enemy rock hit, a final pump and Round 2. The exact
  arcade program revision and running hardware are not specified.

## Mechanical decomposition

### Actions

- `ACT-008`: Move the digger along one cardinal axis and choose
  the turns through the resulting tunnel network. DIG-002.
- `ACT-161`: Face one reachable enemy and extend the equipped pump
  to that target. The player controls the attack, whereas the
  inflation state and the boulder's fall resolve separately. DIG-003.

### System behaviour

- `SYS-2063`: Movement into accepted earth opens a retained passage
  at the moving body's face. It adds excavation score and slows
  the digger relative to already open tunnel. DIG-002.
- `SYS-2064`: The hose only holds one enemy. A short inflation can
  stall that body and allow passage. With continued pumping it bursts.
  If left below the burst threshold, it shrinks back to ordinary
  movement. The pumping player is not insulated from other enemies.
  DIG-003.
- `SYS-2065`: An isolated monster can use an invulnerable eyes state
  to traverse solid earth, including diagonal motion. Entry to a
  tunnel restores the ordinary body and ordinary threat. DIG-004.
- `SYS-2066`: Dig beneath a fixed rock. In the vertical approach
  the digger can hold the rock up while directly underneath.
  Leaving the drop column enables the downward fall. Enemies and
  the player can be crushed. A group under the same rock shares one
  award. DIG-005.
- `SYS-2067`: Fygar emits a horizontal damaging flame that can cross
  thin soil. A closed bit of dirt is not necessarily cover. It does
  not mean the ordinary enemy body crosses by the same rule. DIG-004.
- `SYS-2068`: Dropping the second rock makes one carrot available
  in the central tunnel, with a documented ten-second window.
  The threshold counts dropped rocks rather than enemies hit.
  This optional branch is established by the rules, with the
  earlier no-carrot one-drop state observed. DIG-007.
- `SYS-037`: Contact removes the live carrot and credits its 400
  points under the published table. The optional pickup supplies
  points rather than requiring a new clearance condition. DIG-007.
- `SYS-045`: The enemies move along their current passages while
  the player digs, retreats or pumps. They do not wait for a
  player turn or movement command. DIG-002–005.
- `SYS-911`: A lethal contact removes the digger and spends one life.
  The return with stock starts a new life at the same maze's entry,
  retaining the observed dug paths and score. DIG-006.

### Constraints and information

- `CON-183`: The finite life stock bounds whether the current
  credit can continue after a lethal contact. DIG-006.
- `CON-767`: The pump requires a target within its current directed
  reach. Facing across the route and lining up with a reachable
  target are separate from pumping it repeatedly. DIG-003.
- `INF-001`: Current earth, rock locations, excavated passages,
  inflation or eyes, live enemies, scores, life markers and round
  marker appear on the single live field. The interface does not
  reveal future pursuit or hidden timing constants. DIG-001–008.

### Objectives and time

- `OBJ-382`: Settle the remaining enemy set by bursting or crushing
  it, or allowing the last survivor its declared escape. With the
  field unresolved while an enemy is still present, Round 2 is a
  separate clearance result. DIG-008.
- `OBJ-002`: Increase the cumulative score through optional
  choices of depth, pump direction, rocks and optional pickup.
  Deeper bursts pay more and horizontal Fygar bursts pay more than
  vertical ones of the same depth under the booklet's table. Score
  is retained at the round handoff. No score minimum opens Round 2.
  DIG-002, DIG-005, DIG-007–008.
- `TIM-003`: While control is live, the enemies, flame, inflation
  and rock descent progress in real time. The readiness segment
  separates the rounds. No exact frame count is claimed. DIG-002–008.

## Reproducible transitions

| Entry | Action or event | Settled successor | Witness |
| --- | --- | --- | --- |
| Player 1 Ready finishes in the central pocket. | Steer out into intact soil. | The new corridor remains open behind the digger as score advances. | W2 0:35–0:47; W3 0:45–0:48 |
| A Pooka occupies the left vertical passage. | Face up and continue the pump. | The hose attaches, the body expands and bursts, then its score replaces it. | W3 0:48–0:52 |
| Fygar approaches from below and three Pookas enter from different routes. | Pump Fygar briefly and continue up toward the rock. | Inflation delays Fygar without a credited pump defeat. Trailing bodies converge in the same lower shaft. | W2 0:48–0:53 |
| A boulder is overhead and four enemies remain. | Move up to clear the soil below it. Turn sideways out of that column. | The falling rock removes all four. The shared 6,000 reward appears and the total becomes 6,310. | W2 0:52–0:56 |
| A Pooka reaches the digger after crossing soil as eyes and resuming its ordinary form. | Let lethal contact settle. | The spare-life display drops by one. Ready returns in Round 1, preserving the excavated layout and the 340 score. | W1 1:54–2:04 |
| In the alternate clear, the last Pooka has survived one two-enemy rock impact. | Catch it on a straight passage and pump to completion. | The total rises from 2,850 to 3,150. Round 2 displays a new maze. | W3 1:05–1:12 |
| W2's all-rock clear leaves no remaining target. | Let the transition complete. | Round 2 and its two flowers appear. The 6,310 score carries forward. | W2 0:55–0:59 |

## Strategic and experiential structure

An excavated shortcut can become the enemy's approach. Opening the
space under a rock therefore changes both the player's exit and the
timing of bodies in the falling lane.

## Replay and variation

In W3, a direct early pump burst and a two-enemy rock hit precede an intercepted survivor.
The four-body rock route shows a higher recorded first-round score,
without implying the same routing always catches all four. A final
enemy may flee under the documented rule. Neither sampled finish
waits for the exit.

## Adjacent systems and history

The optional first-round vegetable, paid continuation and operator
switch variants are not needed for the two completed routes. The
carrot rule remains part of the round, but the exact expiry and a
successful first-round pickup were not measured in the sampled runs.
Later maze rates, score thresholds for more lives and ports are separate.

## Normalised genome

- Action: ACT-008, ACT-161.
- System Behaviour: SYS-037, SYS-045, SYS-911, SYS-2063, SYS-2064, SYS-2065, SYS-2066, SYS-2067, SYS-2068.
- Constraint: CON-183, CON-767.
- Information: INF-001.
- Objective: OBJ-002, OBJ-382.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `753` (`GAME-0001`–`GAME-0753`).
- Exact genome matches: none.
- Tied near matches: `GAME-0342` — PAC-MAN (`8 / 25 = 0.320000`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [PAC-MAN (GAME-0342)](../m-r/pac-man.md) | ACT-008, CON-183, INF-001, OBJ-002, SYS-037, SYS-045, SYS-911, TIM-003 | Both expose a live maze with autonomous enemies, finite lives, score and optional touch pickups. PAC-MAN clears a fixed dot set and uses pellets for a temporary role reversal. Dig Dug makes its own passages and clears by settling enemies with the pump, gravity or the last enemy's exit. | Near, `0.320000`. |

## Taxonomy impact

Reuse ten definitions and admit six system rules and one objective.
The triggering action, resulting terrain, support loss, conditional
damage and terminal enemy depletion remain distinct. See
[TAXONOMY_CHANGE_497](../../../research/taxonomy-changes/TAXONOMY_CHANGE_497.md).

## Negative results

- Minor inflation need not earn a defeat or remove the target.
- One dropped rock can eliminate four enemies, but it does not create
  the carrot simply because the kill count exceeded two.
- No minimum score, player exit or complete excavation is required.
- The original button's exact repeat rate, release delay and collision
  margins were not inferred from the recorded MAME rapid fire.

## Delta summary

Add a complete first-round arcade signature for the ordinary
excavation, pump and rock routes and their terminal enemy set.

## New facts

- The same drop column can settle several still-live enemies after
  the player has left it. Their shared score is separate from the
  tally of rocks that have fallen.
- In the first lost life witnessed, the same one-flower maze retains
  the cut passages and score at the next Ready. The second flower
  instead marks a completed round and the new authored layout.

## New genes

SYS-2063, SYS-2064, SYS-2065, SYS-2066, SYS-2067, SYS-2068 and OBJ-382.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

Six system behaviours and one objective. See
[TAXONOMY_CHANGE_497](../../../research/taxonomy-changes/TAXONOMY_CHANGE_497.md).

## Next recommended game

Continue Selection 066 with The Messenger on Xbox One.

## Why this game

A passage is the result of movement and the cause of later enemy
routes. A retreat can finish the round while releasing a trap,
without one direct defeat action per enemy.

## Review status

Reviewed 2026-11-27. The recorded rules agree on the witnessed
first-round transitions. Cabinet settings, exact input timing,
the final exit variant and carrot timing remain source-bounded.
