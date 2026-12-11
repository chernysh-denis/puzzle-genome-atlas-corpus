---
game_id: GAME-0945
slug: dragon-force
game_title: "Dragon Force"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-1098
    - ACT-1099
  system:
    - SYS-051
  constraint: []
  information:
    - INF-807
  objective:
    - OBJ-453
  time:
    - TIM-003
---

# Game: Dragon Force — Send the front group and read the round result

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The opening formation splits soldiers into a commanded front group
and a protective rear group. Advance sends the front group toward
the enemy general. The soldiers resolve their own encounters, and
the game credits the result at the level of the two generals.

## Analysis scope

- Version / ruleset: full English North American Sega Saturn release,
  published by Working Designs in 1996, disc T-12703H.
- Structured analysis target: `PLAT-SEGA-SATURN`, the North
  American retail game with its original English battle command menus.
- Entry: the first selected Highland clash with Hilga's party in
  the village northwest of Highland Castle, after entering Attack
  and selecting a Highland general with ordinary close-range troops.
  The opponent is whichever general the game selects for that round.
- Primary decision loop: read the opposing general and company,
  choose the basic offensive formation, issue Advance once, and
  follow the autonomous approach and contacts through the result.
- Exit: the first credited general-versus-general round ends by
  defeat, withdrawal or time expiry with both generals still active.
  A troop clash can continue into a duel if both companies are gone.
  Attacks within that duel and its acceptance are outside the trace.
- Included: opening formation and subdivision, live order scope,
  autonomous engagement and casualty visibility, general HP and the
  round cutoff. The autonomous enemy can issue its own commands.
- Excluded: player spells, manual duel choices, troop-type matchup
  tables, exact collision and timing frames, campaign movement after
  the result, later rounds and army-wide settlement.
- Direct-play status: no independent session on the US retail disc.
  The Working Designs manual supplies the controls, round readout and
  opening Highland route. Contemporary guides corroborate order scope
  and distinguish the result from a wider army victory. Specific
  attrition and the winner in this replay were not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| DF-001 | Working Designs published the English North American Sega Saturn release under T-12703H in 1996. | Confirmed | Corroborated | High | P1, S1, S2 |
| DF-002 | In the Highland opening, Wein's force can meet Hilga's party northwest of Highland Castle. The opposing selection precedes the choice of a Highland general. The player then chooses a formation for the selected company. | Confirmed | Direct | High | P1 pp. 29–31, 42–43 |
| DF-003 | The basic offensive formation allocates nominally 70 percent to the front and 30 percent to protection. The front responds to Advance. The rearguard keeps its protective assignment. | Confirmed | Corroborated | High | P1 pp. 38–39, S2, S3 |
| DF-004 | Front soldiers move toward the opposing general and engage encountered opponents on their own. The combat display distinguishes troop positions and surviving counts from each general's HP and the round timer. | Confirmed | Corroborated | High | P1 pp. 31–33, S2, S3, S4 |
| DF-005 | Defeat or retreat of a general can settle the individual round. Running out of time with neither general defeated can end the round in a draw. A single result need not finish the wider fight if other generals are eligible. | Confirmed | Corroborated | High | P1 pp. 32–33, S2, S4, S5 |
| DF-006 | The battlefield advances in real time outside command menus. The reviewed guide reports a 90-second round with the clock interrupted in menus or during spells. No frame-level measurement is asserted. | Confirmed | Corroborated | High | P1 pp. 31–33, S3 |

## Basic data

- Release / origin: Sega and J-Force, published in North America by
  Working Designs in 1996.
- Platform: commercial English Sega Saturn disc T-12703H.
- Mechanical family: `FAM-015`, agent routing and coordination.
  The template establishes two troop roles and the live command moves
  only the designated group.
- Primary sources:
  - **P1** [Working Designs US instruction booklet](https://archive.org/details/Dragon_Force_1997_Sega_US_a),
    printed pp. 29–33 on preparation, commands and round result,
    pp. 38–39 on formation diagrams and pp. 42–43 on the Highland
    opening. The archive's metadata dates the scan 1997.
- Secondary sources:
  - **S1** [Satakore disc entry T-12703H](https://www.satakore.com/sega-saturn-game,,T-12703H,,Dragon-Force-USA.html),
    platform, regional disc identity and release year.
  - **S2** [M. Trinidad's Saturn FAQ, 1997](https://gamefaqs.gamespot.com/saturn/197149-dragon-force/faqs/5163),
    offensive front and guard, Advance, opening opponent and draws.
  - **S3** [Sandslice's Saturn guide](https://gamefaqs.gamespot.com/saturn/197149-dragon-force/faqs/28528),
    sections 5.3 and 6 on command scope, troop allocation, autonomous
    contacts and the bounded active clock.
  - **S4** [SEGA SATURN, SHIRO! battle account](https://www.segasaturnshiro.com/2024/09/25/dragon-force-the-soul-of-the-sega-saturn/),
    formation control, leader HP and the division into rounds. This
    later account corroborates general mechanics, not US-specific inputs.
  - **S5** [The Fury of the Storm, Saturn review](https://gamefaqs.gamespot.com/saturn/197149-dragon-force/reviews/100034),
    distinctions between a timed-out pair and the wider battle.
- Claim IDs: DF-001–DF-006.

## Mechanical decomposition

### Action Genes

- `ACT-1098`: name a prepared deployment pattern for one general.
  The basic offensive template gives part of the company a fixed
  rear-protection role and the rest a commanded front role.
- `ACT-1099`: issue a tactic to the active command group. Advance
  sends the assigned moving soldiers toward the opposing general
  without changing the protection assignment of the rear group.
- Claim IDs: DF-002, DF-003.

### System Behaviour Genes

- `SYS-051`: soldiers resolve contacts using their autonomous
  target acquisition and attacks during the advance. The chosen
  command does not commit each individual strike.
- Claim IDs: DF-003, DF-004.

### Constraint Genes

- No separate constraint gene for the nominal split. It is a
  parameter of the selected template. The trace does not measure
  the matchup matrix or exact percentage rounding.

### Information Genes

- `INF-807`: radar dots and troop counts give the location and
  attrition of both companies. Separate HP bars and the round
  timer show whether a winning or unresolved ending is near.
- Claim IDs: DF-004, DF-006.

### Objective Genes

- `OBJ-453`: the scoped round credits the side that defeats
  its opposing general or forces withdrawal. Clearing one company's
  soldiers alone does not credit a round before its general falls
  or exits. The clock can end the round without awarding victory.
- Claim IDs: DF-004, DF-005.

### Time Genes

- `TIM-003`: movement and encounters continue in live combat time,
  bounded by the round clock. A menu can interrupt that clock and
  the result is resolved after returning to live play.
- Claim IDs: DF-004, DF-006.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| In the Highland opening, the game assigns Hilga's first opposing general | Choose Attack and deploy one Highland general with an existing company | The pre-combat selection fixes who is being sent into this round | DF-002 |
| The selected company awaits its initial arrangement | Pick the basic offensive formation | The larger front group receives orders. A smaller group guards the general | DF-003 |
| The troops occupy that deployment and the live round is open | Commit Advance from Tactics and return to the field | The front group advances toward the opposing general. The rear group's assignment stays protective | DF-003, DF-006 |
| The advancing front meets hostile soldiers | Observe the radar, count and general bars during contact | Soldiers attack autonomously. Troop losses and general damage are tracked separately | DF-004 |
| The opposing general is defeated or withdraws | Let the resulting state settle | The remaining general wins that round. Other eligible generals can still enter the wider battle | DF-005 |
| Both generals remain active through a round's time cutoff | Let the clock expire | The pair can draw. The leading troop count alone does not force a win | DF-005, DF-006 |

## Strategic and experiential structure

The player chooses both the scope and the purpose of the order.
The opening formation determines how many units can act on it.
The live command determines where the front group goes. The
rearguard remains a separate resource, so the advance can draw
contacts toward the enemy without treating every soldier as part
of the push. Reaching the enemy general matters more than
merely reducing the opposing troop count.

## Replay and variation

Start a new Highland game and follow the booklet's approach to
Hilga's party. In the first round, record the selected generals and
their starting troop counts. Choose the basic offensive formation,
issue Advance once and watch the front group move on the radar.
Record the surviving troop counts, both general HP bars and the
round result. In a separate replay, compare what the same order
controls if the basic defensive formation is selected instead.
Reject any comparison in which the opponent or troop class changed.
The replay does not assume a particular winner or a guaranteed
timed-out state. If a separate duel is offered, stop at that boundary.

## Adjacent systems and history

Retreating in the battle preparation screen ends a wider encounter,
whereas withdrawing from live combat can concede one general's
round. Spells use a separate readiness mechanism. Castle ownership,
captivity and recruitment are campaign consequences outside this
trace. The game's later Japanese PlayStation 2 version is outside
the hardware target.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-1098, ACT-1099 | Choose the subdivision template and issue an order to its command group |
| System Behaviour | SYS-051 | Let soldiers acquire and fight eligible opponents |
| Constraint | None | Treat troop fractions as template parameters |
| Information | INF-807 | Read troop location and attrition, general HP and the cutoff |
| Objective | OBJ-453 | Resolve the pair at general defeat, withdrawal or live-time expiry |
| Time | TIM-003 | Let movement and contact progress within a live round |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `944` (`GAME-0001`–`GAME-0944`).
- Exact genome matches: none.
- Tied near matches: `GAME-0027` — Bad North: Jotunn Edition (`2 / 16 = 0.125000`); `GAME-0407` — Plants vs. Zombies (`2 / 16 = 0.125000`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Bad North: Jotunn Edition (GAME-0027)](../a-f/bad-north.md) | SYS-051, TIM-003 | Both delegate the immediate contacts to troops within a live encounter. Bad North moves individually selected squads to terrain on an island. Dragon Force assigns a pre-combat split and sends only its command group with Advance. A particular opposing general anchors the result. | Near, `0.125000`. |
| [Plants vs. Zombies (GAME-0407)](../m-r/plants-vs-zombies.md) | SYS-051, TIM-003 | Both let defenders and attackers interact while the decision window is live. Plants vs. Zombies builds a stationary row defence and protects the house across a wave. Dragon Force moves an allocated part of a company and can settle the round when its rival general falls. | Near, `0.125000`. |

## Taxonomy impact

- Add `ACT-1098`, `ACT-1099`, `INF-807` and `OBJ-453`.
  Reuse `SYS-051` and `TIM-003`. See
  [Taxonomy Change 681](../../../research/taxonomy-changes/TAXONOMY_CHANGE_681.md).
- Earlier signatures remain unchanged.

## Negative results

- `ACT-317` sets an independently selected group's formation and
  combat stance. Here a template defines subgroup membership and
  rearguard policy first. The subsequent command addresses the
  implied moving group, with no new stance selection.
- `SYS-554` maps the members of a selected group to a formation and
  paths it toward an ordered destination. Here one fixed opposing
  general anchors Advance and the guard remains independently active.
- `OBJ-443` needs clearance of an initial force to release a
  second-stage commander. The general in Dragon Force is present
  from the beginning of the round. His soldiers have a distinct count.
- No verified combination is a proper subset of the signature.

## Delta summary

One formation selection establishes the front and reserve. The
next command moves only the front. The game resolves individual
contacts automatically and settles one general's round through
a separate result condition.

## New facts

- [Confirmed | Corroborated | High] The basic offensive template
  binds command scope to a subgroup rather than the entire company
  (DF-003, DF-004).
- [Confirmed | Corroborated | High] General HP, active soldiers
  and the clock carry separate meanings for the result (DF-004–DF-006).

## New genes

- [Observation | Corroborated | High] Isolated template-based
  assignment, implicit subgroup command, separate round readouts
  and leader-level settlement.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_681` records
  four additions and two reuses.

## New questions

- How does the original release round fractional formation sizes?
- How do different enemy command choices affect an identical advance?

## Next recommended game

- [Hypothesis | Limited | Medium] Hirogami, full PlayStation 5 release.
- Optimisation criterion: preserve the platform and era rotation.
- Expected information gain: isolate one form transformation and
  the capability it makes available at a traversal obstacle.
- Backlog impact: continue Selection 089 at its fourth game.

## Why this game

- [Hypothesis | Limited | Medium] The basic offensive formation
  clearly separates assigning a role from later ordering movement
  and from crediting the outcome of one round.
