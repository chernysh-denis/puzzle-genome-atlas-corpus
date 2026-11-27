---
game_id: GAME-0753
slug: fire-emblem-path-of-radiance
game_title: "Fire Emblem: Path of Radiance"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-014
    - ACT-019
  system:
    - SYS-299
    - SYS-1285
    - SYS-2062
  constraint:
    - CON-001
    - CON-011
    - CON-034
    - CON-767
  information:
    - INF-119
    - INF-409
    - INF-625
  objective:
    - OBJ-029
  time:
    - TIM-018
---

# Game: Fire Emblem: Path of Radiance — settle the prologue bout with Greil

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The starting HP values, clearing, Trainer weapons and combat forecast are
parameters of the scoped tactical exercise.

## Analysis scope

- Version / ruleset: original English-language commercial Nintendo GameCube
  edition from 2005, Hard difficulty, solo, in the prologue Mercenaries.
  Use the training bout with Greil after Boyd steps aside. Nintendo's
  North American booklet establishes the English controls and Hard label.
  W1 is a GameCube capture and W2 starts the GameCube title through Wii
  compatibility. The exact disc revision and region of each recording
  were not established.
- Structured analysis target: `PLAT-NINTENDO-GAMECUBE`; see
  [platform metadata](../../platforms/games.json).
- Primary decision loop: inspect Ike's HP, the reachable tiles and Greil's
  reach. Choose a legal cell and decide whether to use a Vulnerary or
  confirm Attack with the Trainer. Read both sides of the forecast.
  Let the initiating hit and any eligible reply resolve, then account
  for who has the next phase if Greil remains standing.
- Entry and exit: start on the same clearing after Boyd withdraws and
  Mist supplies a Vulnerary, just before Ike's first usable order
  against Greil. End when Greil reaches zero HP, Ike remains above zero,
  the experience and level result settles, and the prologue closeout
  starts. Boyd and Mist can remain visible as bystanders.
- Included: the exclusive tactical grid, move followed by one command,
  local weapon reach, ordered player and opponent phases, manual item
  recovery, unit status and two-sided forecast, a surviving defender's
  reply and its suppression at defeat, and credited sparring victory.
- Excluded: the Boyd fight as a playable module, other chapters and
  mission goals, difficulty comparisons, weapon triangle modifiers,
  equip tradeoffs, ally loss outside the bout, skills across the campaign,
  terrain damage modifiers, imported save perks and later reissues.
  Here both use Trainer swords on the selected plain. The forecast
  shows no variation of hit or critical chance on the witnessed exchanges.
- Potential scoped modules: the first bandit map for group tactics, or
  a later chapter with a controlled sword, axe and lance comparison.
- Direct-play status: no personal execution of the GameCube release.
  The publisher's original booklet, product listing and two attributed
  Hard-mode runs were reviewed. The recorded sequences were sampled in
  the background without audio. Physical input timings and numeric
  internal formulas were not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| FER-001 | The 2005 GameCube product has an English Hard setting. The scoped bout is against Greil, after Boyd stops fighting and Mist hands Ike a Vulnerary. | Confirmed | Corroborated | High | P1; M1 pp. 7–10; W1 5:09–5:51; W2 9:00–9:39 |
| FER-002 | Select Ike, move to a legal cell and then choose an eligible command. Weapon reach is evaluated from that position. After the only controllable unit's command, the opposing phase can proceed. | Confirmed | Corroborated | High | M1 pp. 10 and 15–16; W1 6:05–6:17, 6:49–6:52; W2 10:37–10:48, 10:58–11:06 |
| FER-003 | An item command deliberately restores bound HP. W1 moves adjacent and heals from 11 to 19. W2 uses the same item from farther away and goes from 3 to 13. Greil does not land a hit that enemy phase in W2. | Observation | Corroborated | High | M1 pp. 10 and 12; W1 6:06–6:20; W2 10:38–10:58 |
| FER-004 | Before Attack confirmation, the selected opponent and Ike have separate HP, Mt, Hit and Crit forecasts. In the observed plain-to-plain exchange the margins were 9 for Ike and 6 for Greil, with both showing 100 Hit and 0 Crit. | Observation | Corroborated | High | M1 p. 15; W1 6:37–6:39; W2 11:01–11:06, 11:42–11:44 |
| FER-005 | The initiator's strike comes first, then a surviving in-range defender can respond automatically in that exchange. W2's final player-initiated hit denies a response. W1 defeats Greil on a reply during the enemy phase. | Observation | Corroborated | High | W1 6:19–6:28, 6:39–7:07; W2 11:09–11:18, 11:30–11:51 |
| FER-006 | Greil at zero and Ike at one settle the bout in both traces, including a level increase before the post-bout dialogue. Neither route requires a further command to claim the objective. | Observation | Corroborated | High | W1 6:58–7:35; W2 11:48–12:23 |
| FER-007 | The booklet documents chapter loss if Ike falls, but neither trace takes that branch. No general aggression priority, hit-rate formula, follow-up threshold or exact regional binary is inferred. | Confirmed | Limited | High | M1 p. 10; W1; W2 |

## Basic data

- Developer: Intelligent Systems. Publisher: Nintendo.
- Target: 2005 Nintendo GameCube English retail rules, Hard, prologue
  Mercenaries and its final sparring opponent.
- Observed objective: Defeat Boss, with Greil as the last required
  opponent and Ike surviving.
- Evidence checked: 27 November 2026.

### Sources and limits

- P1. [Nintendo GameCube product page](https://www.nintendo.com/en-gb/Games/Nintendo-GameCube/Fire-Emblem-Path-of-Radiance-268082.html).
  The original system, year, publisher and developer. Its date is for
  the European listing and does not date the discs in the recordings.
- M1. [Nintendo of America's retail instruction booklet](https://www.gamingalexandria.com/gc/Fire%20Emblem%20-%20Path%20of%20Radiance/Fire%20Emblem%20-%20Path%20of%20Radiance%20-%20Cleartype.pdf).
  Nintendo's own instructions from a preserved scan, especially the sections
  on difficulty, chapter objectives, army phases, unit HP, item use and unit
  orders. The named values for the duel are from the recorded play.
- W1. [OdysseyRPG's GameCube prologue capture](https://www.youtube.com/watch?v=1JQRsBCv0Fg&t=344s).
  Describes the original GameCube, Difficult/Hard, random level-up
  and enabled combat animation. At 6:07–6:20 the selected order
  heals while adjacent. At 6:50–7:00 Greil initiates and Ike's
  surviving reply closes combat.
- W2. [MegamanNG's English Hard prologue](https://www.youtube.com/watch?v=Npc17V1tgE8&t=637s).
  Identifies the three-star Hard setting and launches the GameCube
  title from the Wii menu. The combat window and grid are visible.
  Healing and stand-off occur at 10:38–10:58. The first attack and
  enemy reply sequence are at 11:01–11:38 and the final confirmation
  and result at 11:42–11:52.

## Mechanical decomposition

### Action

- `ACT-014`: Select Ike on the map and move him to a highlighted legal
  destination. W2 first stays outside immediate sword contact, then
  steps next to Greil on the following player phase. FER-002–003.
- `ACT-019`: Choose Items and confirm the Vulnerary on Ike, or choose
  Attack, the Trainer and the eligible opponent. Selection alone
  does not spend the attack before confirmation. FER-002–004.

### System behaviour

- `SYS-1285`: The designated item command uses a Vulnerary and
  restores up to ten missing HP in the witnessed use. W1 reaches
  the maximum of 19 from 11. W2 gains ten from 3. Neither is
  passive recovery at the next phase. FER-003.
- `SYS-2062`: A confirmed attack resolves its initiator's strike
  before a possible immediate reply from the eligible defender.
  Who initiates changes with the active side. W1 shows Ike
  surviving the last opening hit and subsequently bringing Greil
  to zero on a reply. W2 shows the opposite ordering at closure:
  Ike's initiating hit defeats Greil, so Greil's forecasted
  six-point attack does not occur. FER-004–005.
- `SYS-299`: Completed exchanges grant experience. Both records
  show Ike's Ranger level increase following the finishing exchange.
  The resulting stat increments differ, while the observed bout
  still resolves the same way. FER-006.

### Constraint

- `CON-001`: The clearing supplies fixed, individually addressed
  cells for movement and attack selection. FER-002.
- `CON-011`: Each chosen destination is a separate eligible
  unoccupied map cell. The highlighted region is bounded by map
  terrain and opponent occupancy. No path-cost formula is claimed.
  FER-002.
- `CON-034`: Ike may move once before consuming one command.
  Using a Vulnerary uses that command and the single controlled
  unit becomes spent. A return strike in the opponent's phase
  does not constitute another manual order. FER-002–005.
- `CON-767`: The Trainer's displayed Range 1 allows selection of
  the opponent on an orthogonally neighbouring tile. Visible
  Greil across a spare tile is still beyond current direct sword
  contact. Both witnesses attack only at eligible reach. FER-002–005.

### Information

- `INF-409`: Read the blue reachable tiles, the distinction
  between move and attack coverage, and the current Plain
  inspection and order status. Range is not future enemy intent.
  FER-002.
- `INF-119`: Ike's status exposes available items, use count,
  HP, class and experience. The level result and current HP
  can be read independently of the opponent's forecast. FER-003–006.
- `INF-625`: The pre-confirmation columns show both current HP
  values and separate Mt, Hit and Crit for the two potential hits.
  The defender column describes a possible reply, not a simultaneous
  subtraction if the defender falls first. FER-004–005.

### Objective and time

- `OBJ-029`: Settle the required encounter by defeating the one
  remaining sparring opponent while Ike survives. Greil's zero HP
  is a bout verdict in this training scene. FER-006–007.
- `TIM-018`: The player and opponent have separate command phases.
  Ike can move and choose a command while his side is active.
  The booklet allows manual End or automatic handoff after the
  last owned order. The remaining enemy phase can produce an
  exchange before another player decision. FER-002–005.

## Reproducible transitions

| Entry | Action or event | Settled successor | Witness |
| --- | --- | --- | --- |
| Boyd leaves the active bout. Mist gives Ike a Vulnerary and Greil takes up his position. | Complete the prompt until Ike can issue an order. | Greil has 22 HP and is the remaining required opponent. Ike carries the medicine and Trainer. | W1 5:39–6:05; W2 9:17–9:39, 10:26 |
| W2 Ike has 3 HP and stays separated from Greil. | Move without closing the spare square. Choose Items and use one Vulnerary. | Ike has 13 HP on the next player phase. The intervening enemy phase in this trace does not produce a damaging exchange. | W2 10:38–10:58 |
| W2 Ike: 13 HP. Greil: 22 HP. | On turn 3, move adjacent and confirm the Trainer attack with both forecasts visible. | Greil drops to 13 from Ike's strike. Greil remains eligible to reply and Ike drops to 7. | W2 10:58–11:18 |
| W2 Ike: 7 HP. Greil: 13 HP. | Greil initiates in the opposing phase while adjacent. | Greil hits first. Ike survives with 1 and replies, leaving Greil at 4. | W2 11:24–11:38 |
| W2 Ike: 1 HP. Greil: 4 HP. | On turn 4, confirm the adjacent Trainer attack with 9 and 6 still displayed. | Greil reaches zero before a reply. Ike stays at 1, earns experience and reaches level 2. | W2 11:40–12:05 |
| W1 instead used the Vulnerary while adjacent and reached 19 HP. Two exchanges leave Ike at 7 and Greil at 4. | Let Greil take the next enemy-phase attack. | Ike survives the opening hit at 1 HP and the automatic reply finishes Greil. The level and prologue closeout follow. | W1 6:06–6:29, 6:37–6:50, 6:50–7:34 |

## Strategic and experiential structure

Estimate health after the opening hit before assuming the other
column matters. From 7 HP, Ike can survive Greil's six and answer.
To finish directly from 1 HP, Ike initiates and drops the four-HP
opponent before Greil can reply. Remaining outside immediate reach during recovery produces
a different ordering than using the same item adjacent to Greil.

## Replay and variation

Both traces bring Ike to one HP and complete the same objective.
The medicate-then-approach trace finishes on an active attack. The
adjacent-heal trace finishes on an automatic reply. Initial injury
and the level-up stat result vary between those recordings.

## Adjacent systems and history

Terrain, weapon relationships, phase participants and victory
conditions can change on later maps. Nintendo's booklet describes
them at the product level. The selected duel does not stress every
branch. Boyd's Practice Axe is present before the accepted entry.
It is not evidence of a weapon-type advantage in the two-Trainer bout.

## Normalised genome

- Action: ACT-014, ACT-019.
- System Behaviour: SYS-299, SYS-1285, SYS-2062.
- Constraint: CON-001, CON-011, CON-034, CON-767.
- Information: INF-119, INF-409, INF-625.
- Objective: OBJ-029.
- Time: TIM-018.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `752` (`GAME-0001`–`GAME-0752`).
- Exact genome matches: none.
- Tied near matches: `GAME-0679` — Jeanne d'Arc (`10 / 18 = 0.555556`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Jeanne d'Arc (GAME-0679)](../g-l/jeanne-darc.md) | ACT-014, ACT-019, CON-001, CON-011, INF-119, INF-625, OBJ-029, SYS-1285, SYS-299, TIM-018 | Both use alternating tactical phases on exclusive cells, command-based recovery and separate attack and reply forecasts. In this sparring bout a hit from a living defender resolves inside the active exchange, and the finishing hit ends it. Jeanne's armour can renew the same actor's entire opportunity after a defeat within one phase. The selected bout has no such reactivation or armlet timer. | Near, `0.555556`. |

## Taxonomy impact

Reuse the observed command, movement, range, forecast, recovery and
progression boundaries. Admit SYS-2062 for ordering the initiator
and the surviving defender within the same board-game exchange.
See [TAXONOMY_CHANGE_496](../../../research/taxonomy-changes/TAXONOMY_CHANGE_496.md).

## Negative results

- The two forecast columns do not subtract simultaneously.
- The opponent's six-point forecast remains visible before a hit
  that prevents it from occurring.
- The one-tile Trainer reach is a weapon parameter. No weapon triangle
  outcome, range-two counter, doubling threshold or battle RNG formula
  was established for the selected duel.
- Ike's loss is booklet-derived and was not deliberately reproduced.

## Delta summary

Add the original Hard prologue's final GameCube duel. Separate
manual approach and healing from the automated replies and terminal
result inside each exchange.

## New facts

- Moving before recovery changes whether the observed opposing phase
  immediately brings a return exchange.
- Both active and reactive finishes award the prologue result when
  Greil has zero HP and Ike survives.

## New genes

SYS-2062. Thirteen definitions are reused.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

One system behaviour. See
[TAXONOMY_CHANGE_496](../../../research/taxonomy-changes/TAXONOMY_CHANGE_496.md).

## Next recommended game

Continue Selection 066 with the original arcade Dig Dug.

## Why this game

The two columns invite the player to reason about sequential HP
changes across both phases. A small health margin stays useful
only while the unit survives long enough to make its reply.

## Review status

Reviewed 2026-11-27. Personal play, exact disc identities, AI priorities
and internal combat formulas remain unverified.
