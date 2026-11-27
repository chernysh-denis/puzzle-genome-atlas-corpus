---
game_id: GAME-0772
slug: shovel-knight-pocket-dungeon
game_title: "Shovel Knight Pocket Dungeon"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-341
  system:
    - SYS-011
    - SYS-063
    - SYS-2098
    - SYS-2099
    - SYS-2100
    - SYS-2101
    - SYS-2102
  constraint:
    - CON-001
    - CON-910
  information:
    - INF-001
    - INF-673
  objective:
    - OBJ-386
  time:
    - TIM-003
    - TIM-049
---

# Shovel Knight Pocket Dungeon

## Analysis scope

- Version / ruleset: the English commercial PlayStation 4
  base game released on 13 December 2021, one solo Adventure
  round on Plains as Shovel Knight with Single Stock. Use
  the launch-era rules supported by the publisher's manual.
  Installed build and native hardware are unverified.
- Structured analysis target: `PLAT-PLAYSTATION-4`. See
  the [platform metadata](../../platforms/games.json).
- Entry: the Plains board after the initial tutorial and
  campsite. Begin at controllable arrival above the starting
  lower rows. This is a regular round, outside the tutorial's
  scripted rescue.
- Primary decision loop: choose one cardinal step. A bump
  into a hostile cell resolves a hit. Manage counterdamage
  by finishing foes and reaching potions. Hit an orthogonally
  linked group to resolve each eligible member and make room
  for the resulting column collapse. Defeats advance the exit
  track. Take and reserve a key for the falling locked door.
- Positive exit: spend one carried key at the door, then
  enter the opened cell. Stop at Level Complete with the
  stage counters, before play in Pridemoor Keep.
- Negative branch: under Single Stock, falling in combat
  or the field filling ends the run. The exit can be
  open while the stage is still active. The advancing
  crusher also reduces usable rows after the door appears.
  The two scoped successes do not test terminal contact.
- Included: 8 × 8 cell occupancy, ordinary step and
  directional contact, chain damage and vertical settling,
  potion contact, timed replenishment, progress track,
  carried key, exit, and visible ceiling compression.
- Excluded: tutorial stock and rescue logic, Infinite
  Stock retries, exact optimal spawn timing, relic and item
  builds as separate systems, true-ending fragments, boss
  doors, alternate knights, DLC, and other platforms as
  analysis targets. The witnessed temporary attack and
  defence modifiers are noted where relevant.
- Direct-play status: no personal PS4 execution or input
  trial. The PS4-marked Plains witness begins at 10 maximum
  HP and 5 base attack. This is a modified-stat trace.
  A launch-era Windows capture with 5 HP and 1 opening
  attack corroborates the ordinary Plains sequence. A
  second PS4 trace supports ordinary contact indicators.
  Frames were reviewed in the background without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SKPD-001 | Vine and Yacht Club Games co-developed the title. The commercial PS4 base game launched on 13 December 2021. The local target is Adventure Plains with Single Stock after the tutorial. | Confirmed | Corroborated | High | P1; P2; P3; W1 03:37–04:02 |
| SKPD-002 | A cardinal step moves the actor on the 8 × 8 field or commits the current adjacent contact. Pieces enter from above while time is active, and movement advances their tempo faster than standing still. | Observation | Corroborated | High | P3 Controls and Movement; W1 04:01–04:25; W2 06:00–06:32 |
| SKPD-003 | A damaging bump hurts the directly contacted foe and a surviving ordinary target can retaliate. A lethal ordinary hit suppresses that target's ordinary retaliation. On-death effects such as Blorb poison remain separate. | Observation | Corroborated | High | P3 Combat and Taking Damage; W1 05:01–05:03; W2 06:04–06:09; W3 01:44–01:51 |
| SKPD-004 | A hit can affect matching targets joined by shared cell edges, including a bent component. The 3CHAIN dirt-block example clears all three and leaves vacancies. Pieces over a cleared vacancy may drop along their columns. | Observation | Corroborated | High | P3 Chains and Consider Chains; W1 05:01–05:03; W2 06:44–06:48 |
| SKPD-005 | An ordinary potion contacted on the board restores up to two health within the player's maximum. The current player and focus-target indicators show health, attack and contact results. | Observation | Corroborated | High | P3 Recovering health, Taking Damage and HUD; W1 05:09–05:12; W2 06:21–06:24; W3 01:53–01:57 |
| SKPD-006 | Defeats advance the visible top progress track until a locked door falls into the board. An already acquired key remains available for either an eligible chest or the exit. | Observation | Corroborated | High | P3 Chests & Keys, Doors and Mini-map; W1 04:24–04:53; W2 06:19–07:15 |
| SKPD-007 | After Exit is announced, a toothed ceiling appears and descends through upper rows. The avatar must still reach the exit. No fixed onset time or complete crusher failure was measured. | Observation | Corroborated | High | W1 04:48–05:15; W2 07:12–07:43 |
| SKPD-008 | Contact spends one key and opens the door. A distinct move through the open door ends Plains even with other objects still present. Clearing all foes and blocks is a separate gem bonus. | Observation | Corroborated | High | P3 Doors and Level Clear; W1 05:04–05:20; W2 07:38–07:47 |
| SKPD-009 | The selected Single Stock rule ends the attempt on combat defeat or a filled field. The success trace does not exercise either failure. | Confirmed | Corroborated | High | P3 Stock Mode; W1 03:37–03:44 |

## Basic data

- Developers: Vine and Yacht Club Games. Publisher: Yacht Club Games.
- Target: commercial English-language PS4 base game. PS5
  compatibility does not make this a separate native PS5 target.
- Mechanical families: FAM-004, FAM-010 and FAM-013. Linked matching
  cells, live pressure and a carried key determine the return.
- Sources checked 2026-11-27.

### Sources and limits

- P1. [PlayStation Store, US PS4 product](https://store.playstation.com/en-us/product/UP2200-CUSA24212_00-SKPOCKETDUNGEON1/)
  supplies the commercial edition and platform date.
- P2. [Yacht Club Games on PlayStation.Blog](https://blog.playstation.com/2021/12/10/five-things-youll-dig-in-shovel-knight-pocket-dungeon/),
  10 December 2021. The developer's account describes the original
  PS4 launch and the falling-board contact design.
- P3. [Yacht Club Games' release-era instruction manual](https://www.yachtclubgames.com/blog/shovel-knight-pocket-dungeon-instruction-manual/),
  dated 23 November 2021. Controls, Movement, Combat, Chains,
  Taking Damage, Recovering health, Stock Mode, Doors and
  Mini-map establish the rule boundaries.
- W1. [1UP Wonders' PS4-labelled release capture](https://www.youtube.com/watch?v=c89ATaVB0po).
  Single Stock is selected around 03:38. Plains starts near
  04:01 with 10 health pips and attack 5. The video shows a
  carried key by 04:25, Exit and the dropped door around
  04:48–04:52, the 3CHAIN dirt clear around 05:02, the
  opened door around 05:06 and Level Complete near 05:18.
  The result panel shows 101 steps, 67 KO, 6,382 gems and
  01:12. This does not establish the threshold value. The
  capture modifies combat values and takes chests along
  the way. Those values and temporary equipped modifiers
  are not assumed to be the launch defaults.
- W2. [iconoclast's launch-era Windows Steam adventure](https://www.youtube.com/watch?v=5fCK60RdJ0Y).
  Plains starts near 06:00 with 5 health pips and attack 1.
  The 06:04–06:09 exchange, 06:22 potion contact and
  06:45–06:47 three-block chain corroborate local rules
  under ordinary opening stats. The door enters around
  07:11–07:13, followed by the visible ceiling and
  a successful departure around 07:44. A carried key
  stack drops from three to two at exit. This does not
  verify PS4 input timings or exact build parity.
- W3. [Video Chums' release-era PS4 recording](https://www.youtube.com/watch?v=4JxbC5N0t5c).
  Around 01:44–01:51 the later Pridemoor board shows the
  ordinary attack-1 contact and separate health indicators.
  Near 01:55 the potion panel and gain corroborate the
  ordinary restorative contact. This corroborates contact
  on PS4, outside the scoped map and stock setting.

## Mechanical decomposition

### Action Genes

- `ACT-008`: direct the knight one cell in a cardinal
  direction at a time. Free spots accept movement. SKPD-002.
- `ACT-341`: address an adjacent eligible fixture by
  stepping into it. An owned key enables the locked exit's
  contextual opening action. SKPD-006, SKPD-008.

### System Behaviour Genes

- `SYS-011`: clearing a supported group opens vertical
  vacancies and retained pieces settle along the corresponding
  columns. SKPD-004.
- `SYS-063`: contact acquires a carried, single-use key.
  Contact at the exit spends one and opens that barrier.
  SKPD-006, SKPD-008.
- `SYS-2098`: ordinary enemy bump damage checks whether
  the target survives before its ordinary retaliation.
  Blorb poison remains a separate on-death effect. SKPD-003.
- `SYS-2099`: one bump delivers the hit to the current
  edge-connected group of compatible pieces. The dirt
  example forms a bend, so it is neither a line clear
  nor an automatic resolution triggered by adjacency. SKPD-004.
- `SYS-2100`: defeats advance the authored stage track
  until its locked exit becomes an incoming board piece.
  SKPD-006.
- `SYS-2101`: after the exit is available, the descending
  ceiling progressively takes away usable upper rows.
  Opening the door does not stop it. SKPD-007, SKPD-008.
- `SYS-2102`: bumping an ordinary board potion consumes it
  and restores up to two HP. The contact itself heals
  without equipping it for later activation. SKPD-005.

### Constraint Genes

- `CON-001`: the numbered cell identities implied by the
  visible eight rows and eight columns persist. Temporary
  occupation and the ceiling restrict usable space on the
  same grid. SKPD-002, SKPD-007.
- `CON-910`: Single Stock requires both a surviving
  knight and remaining room. Combat defeat or a filled
  board ends the adventure. SKPD-009.

### Information Genes

- `INF-001`: the knight, current tiles, obstacles and
  landed or visible incoming pieces appear in a single
  field, while future arrivals are outside the local
  visible state. SKPD-002.
- `INF-673`: the current player HUD and adjacent-target
  view disclose the current combat quantities. The pip
  effects preview or show the consequence for the
  selected local exchange. SKPD-003, SKPD-005.

### Objective Genes

- `OBJ-386`: earn the door drop by defeating foes,
  allocate a key to open the exit and physically enter
  it while the stage remains viable. The optional clear
  bonus uses a separate condition. SKPD-006–SKPD-009.

### Time Genes

- `TIM-003`: actor input coexists with a live stream
  of falling pieces and later the crusher. SKPD-002, SKPD-007.
- `TIM-049`: the drop schedule advances more rapidly
  during movement, with slower progress during idle. That
  means both action and deliberation consume board space
  on different schedules. SKPD-002.

## Reproducible transitions

| Start | Action | Result | Evidence |
| --- | --- | --- | --- |
| Knight and occupied lower rows on Plains | Choose a cardinal step toward free floor or a foe | Free floor admits movement. A hostile contact resolves attack and, for a surviving ordinary foe, retaliation. | P3 Controls, Combat; W2 06:04–06:09 |
| Mixed pieces have settled | Bump one member of the three connected dirt blocks | The bent group takes one hit per member and clears, so retained pieces can fall in affected columns. | W1 05:01–05:03; W2 06:44–06:48 |
| Health is below its maximum | Contact a potion | The potion disappears and the HUD reflects up to two restored HP. | P3 Recovering health; W1 05:09–05:12 |
| Exit track still incomplete | Defeat additional foes while preserving space | The track reaches the exit phase and a locked door arrives. The ceiling begins restricting space while departure is pending. | W1 04:25–05:04; W2 07:11–07:33 |
| Door locked and key already carried | Bump the door | One key is spent and the door is visibly open. In W1 the player makes other moves afterward. | W1 05:04–05:07; P3 Doors |
| Open door, viable board, pieces remain | Move through the doorway | Level Complete settles Plains. The remaining pieces do not have to be cleared. | W1 05:14–05:20; W2 07:41–07:47 |

## Strategic and experiential structure

The same cardinal decision selects movement, combat or
restoration according to the addressed cell. The knight can
improve a chain by clearing existing support and allowing
the columns to fall. A key spent on an optional chest
cannot also open the exit. Unlocking the door solves only
one part of the route as the ceiling continues to close in.

## Replay and variation

The PS4 witness begins with higher combat stats than the
Windows witness. Each takes temporary equipment at different
times. Both show connected dirt removal, a held key and an
exit left available as upper rows close in. The exact kill
count at first door availability and the calibrated spawn
and crusher clocks are unverified.

## Adjacent systems and history

The regular Plains round follows the staged tutorial. The
tutorial contains a rescue sequence that ends differently.
Later expansion systems, shrine fragments and boss contact
patterns are outside this research unit.

## Normalised genome

- Action: ACT-008, ACT-341.
- System Behaviour: SYS-011, SYS-063, SYS-2098, SYS-2099,
  SYS-2100, SYS-2101, SYS-2102.
- Constraint: CON-001, CON-910.
- Information: INF-001, INF-673.
- Objective: OBJ-386.
- Time: TIM-003, TIM-049.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `771` (`GAME-0001`–`GAME-0771`).
- Exact genome matches: none.
- Tied near matches: `GAME-0029` — HUMANITY (`4 / 24 = 0.166667`); `GAME-0528` — The Neverhood (`5 / 30 = 0.166667`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [HUMANITY (GAME-0029)](../g-l/humanity.md) | ACT-008, CON-001, INF-001, TIM-003 | Both show a bounded visible field and live system progression while a directly controlled actor moves. HUMANITY leaves route commands for a moving crowd. Pocket Dungeon instead resolves each adjacent contact from the active knight's cell. | Near, `0.166667`. |
| [The Neverhood (GAME-0528)](the-neverhood.md) | ACT-008, ACT-341, CON-001, INF-001, TIM-003 | Both combine avatar steering, contextual interaction and visible fixed puzzle positions. The Neverhood's scoped sequence manipulates authored fixtures including a timed passage. Pocket Dungeon replenishes enemies and advances an exit drop through defeats, then spends a carried key to leave. | Near, `0.166667`. |

## Taxonomy impact

Reuse finite occupancy, local navigation, contextual use,
column settling, carried-key consumption and live visible
play. Admit separate contact, chain, exit-credit, crusher,
healing, stock, information, exit-objective and tempo rules.
See [TAXONOMY_CHANGE_514](../../../research/taxonomy-changes/TAXONOMY_CHANGE_514.md).

## Negative results

- No match-three swap, drag or automatic clear is required
  for the three-block chain. The directional bump starts it.
- The observed exit does not require all remaining pieces
  to disappear before reaching the door.
- Defeating the last foe for the exit track and seeing its
  door does not settle the round. Neither does unlocking it.
- The records do not establish exact spawn distribution,
  tick constants, damage ordering in all mixed chains, or
  the effect of terminal crusher contact in this setup.

## Delta summary

Add one regular Plains round from first control through the
keyed PS4 stage exit.

## New facts

- The player can activate a connected group with one bump
  even when the group bends around a corner.
- Exit availability and exit settlement are separate, with
  continuing ceiling pressure between them.
- The same key stock competes between optional chests and the
  necessary door.

## New genes

SYS-2098–SYS-2102, CON-910, INF-673, OBJ-386 and TIM-049.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

Five system behaviours and one constraint, information rule,
objective and time rule. See [TAXONOMY_CHANGE_514](../../../research/taxonomy-changes/TAXONOMY_CHANGE_514.md).

## New questions

On controlled native PS4 repetitions, measure the idle
drop schedule and compare mixed-health chains when the
direct target dies but another member survives.

## Next recommended game

Continue Selection 068 with Loom, original commercial MS-DOS release.

## Why this game

An attack on the board changes both occupancy and how close
the player is to the escape. Even after the escape exists,
clearing a path and allocating a key determine whether the
knight reaches it.

## Review status

Reviewed 2026-11-27. The publisher manual and release captures
corroborate the bounded rules. Local PS4 execution and the
installed build remain unverified.
