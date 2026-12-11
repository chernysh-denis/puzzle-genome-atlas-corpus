---
game_id: GAME-0932
slug: fantasian
game_title: "FANTASIAN"
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-1090
  system:
    - SYS-2360
  constraint:
    - CON-351
  information:
    - INF-801
  objective: []
  time:
    - TIM-001
---

# Game: FANTASIAN — one Holy cast at the Money-Money Tree

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Bend Kina's Holy toward both the tree and its Gold Fruit.
Check which targets are in the spell's path before spending the turn.

## Analysis scope

- Version / ruleset: the original commercial English iPhone release
  by Mistwalker on Apple Arcade. Part One was released in April 2021.
  Use the ordinary story fight and touchscreen controls.
- Structured analysis target: `PLAT-IOS`. Public sources support the
  Part One rules, not a checksum for any specific build.
- Entry: the Money-Money Tree fight in Southern Forest is underway.
  The tree and a live Gold Fruit are present as separate targets.
  Kina has an active turn, Holy is available and she has sufficient MP.
- Primary decision loop: select Holy, swipe to adjust its curved aim
  and compare the projected path with the two targets. Commit when the
  path includes both. Observe the damage assigned to each and the one
  MP cost. A path that includes only the tree leaves the fruit intact.
- Exit: one Holy cast settles and the next action becomes available.
  Removing a fruit in this interval requires sufficient actual damage.
  An intact fruit can still be used for the tree's stronger throw;
  the throw itself lies beyond the measured cast.
- Included: touch aiming, a revisable path preview, eligible path
  intersections, MP affordability, one turn's commitment and damage.
- Excluded: the forest route and quest reward, the full sequence of
  boss attacks, other spells and elements, precise collision volumes,
  exact HP and MP values, low-MP alternatives, Dimengeon encounters,
  Part Two additions and Neo Dimension rules.
- Direct-play status: no independent session on iPhone. The original
  release review, control coverage, encounter guide and still evidence
  support the scope. Build identity, touch tolerance and numerical
  damage were not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| FA-001 | Mistwalker released FANTASIAN Part One commercially on Apple Arcade in April 2021, including iPhone. | Confirmed | Corroborated | High | P1–P3, S2 |
| FA-002 | Kina has Holy in Part One. On her turn, a touchscreen swipe can alter the visible aiming line of a curving attack before commitment. | Confirmed | Corroborated | High | P3, S2–S4, S6 |
| FA-003 | In the Southern Forest fight, the tree and an active Gold Fruit can both take damage from one Holy path. Changing the aim changes which eligible targets the spell intersects. An omitted fruit is unharmed by that cast. | Observation | Corroborated | High | S1–S4, S7 |
| FA-004 | Hitting both targets uses the command and MP for one cast, with damage then resolved separately for the struck targets. The scoped turn cost is distinct from the number of hits. | Observation | Corroborated | High | S1–S2, S4, S6 |
| FA-005 | The enemy can use an intact Gold Fruit for a more dangerous throw. Damaging the fruit only removes that option for that fruit if the damage defeats it. | Observation | Corroborated | Medium | S1, S5. No exact full-boss attack schedule is established here. |

## Basic data

- Release / origin: Mistwalker, commercial English iPhone release of
  FANTASIAN, Apple Arcade Part One, April 2021.
- Mechanical family: `FAM-009`, tactical forecast and counterplay.
  Read the current placement and choose an attack that also covers
  the vulnerable prerequisite of an incoming enemy threat.
- Primary sources:
  - **P1** [Apple's April 2021 release announcement](https://www.apple.com/newsroom/2021/04/apple-arcade-expands-its-award-winning-catalog-to-more-than-180-games/),
    arrival in the Apple Arcade Originals catalogue.
  - **P2** [Original FANTASIAN App Store listing](https://apps.apple.com/us/app/fantasian/id1517339045),
    Mistwalker, supported hardware, languages and Part One history.
  - **P3** [Mynavi's developer interview and preview](https://news.mynavi.jp/article/20210303-1764501/),
    Sakaguchi on distinct trajectories, including curving an attack
    to reach several targets. Part One release mechanics are
    corroborated separately.
- Secondary sources:
  - **S1** [DigitalTQ's 2021 Southern Forest guide](https://www.digitaltq.com/fantasian-southern-forest-walkthrough),
    the exact tree-and-fruit encounter and joint Holy hit.
  - **S2** [MobileSyrup's April 2021 Part One review](https://mobilesyrup.com/2021/04/12/fantasian-apple-arcade-review/),
    touchscreen arc, Kina's curved Holy and MP efficiency.
  - **S3** [Famitsu's original touch-controls test](https://app.famitsu.com/20210812_1834345/),
    swiping changes a live projected line, and fine adjustment
    can be needed even when the target positions are unchanged.
  - **S4** [HardwareZone's Part One review](https://www.hardwarezone.com.sg/entertainment/gaming/review-fantasian-apple-arcade),
    multiple targets on one trajectory for one MP cost.
  - **S5** [AppMedia's Money-Money Tree encounter notes](https://appmedia.jp/fantasian/78357278),
    the stronger fruit-dependent throw. Later edition account
    used only where the 2021 guide already corroborates it.
  - **S6** [DigitalTQ's 2021 character skills](https://www.digitaltq.com/fantasian-character-skills),
    Holy in Kina's early command set. Its battle display and turn
    order are documented in the [factory guide](https://www.digitaltq.com/fantasian-thaumatech-factory-walkthrough).
  - **S7** [GamerBraves's original encounter still](https://gamerbraves.sgp1.cdn.digitaloceanspaces.com/2021/04/Fantasian8.jpg),
    a still of the tree fight in the 2021 release review. It shows
    the two party members, a fruit and Holy in the menu, with no
    recorded sequence of post-cast damage.
- Claim IDs: FA-001–FA-005.

## Mechanical decomposition

### Action Genes

- `ACT-1090`: with Holy selected on Kina's turn, adjust an authored
  curved trajectory using touch. Confirm it once it includes the
  intended target set.
- Claim IDs: FA-002–FA-003.

### System Behaviour Genes

- `SYS-2360`: settle one valid cast by applying damage to each
  eligible target intersected by the accepted curve. Including one
  target does not automatically include the other.
- Claim IDs: FA-003–FA-005.

### Constraint Genes

- `CON-351`: Kina needs sufficient personal MP to use Holy.
  The committed action spends one spell cost regardless of the
  number of targets hit.
- Claim IDs: FA-002, FA-004.

### Information Genes

- `INF-801`: expose an adjustable projected path before commitment
  so the placements of the tree and fruit can be compared against
  the same line. The path is a targeting preview, without promising
  a particular damage result.
- Claim IDs: FA-002–FA-004.

### Objective Genes

- No independent objective gene admitted. Hitting both targets is the
  local tactical aim. It need not win the battle or grant a reward.
- Claim IDs: FA-003–FA-005.

### Time Genes

- `TIM-001`: finish the committed cast's damage and costs before the
  next action. Editing the pending path is part of the current turn.
- Claim IDs: FA-002–FA-004.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Kina's turn, sufficient MP, tree and Gold Fruit present | Select Holy | An aim can be prepared for the current cast | FA-002, FA-004 |
| The preview would intersect only the tree | Change the line with a swipe | A revised path can also intersect the Gold Fruit before commitment | FA-002–FA-003 |
| Aim includes tree and fruit | Commit one Holy | Both eligible targets can take damage, with one MP payment and one committed turn | FA-003–FA-004 |
| Aim includes only the tree | Commit the single-target path | This cast leaves the Gold Fruit undamaged and it can still be spent by the enemy later | FA-003, FA-005 |
| The fruit is struck | Apply its actual damage result | A defeated fruit is unavailable to throw. A surviving fruit still poses its own threat | FA-003–FA-005 |
| One cast has settled | Proceed to the next eligible action | The completed turn has no second opportunity to adjust the cast | FA-002–FA-004 |

## Strategic and experiential structure

The tree is the durable target and its fruit creates a more immediate
threat. Moving the same line before confirming can address both with
one action and one MP cost. The preview answers which targets lie on
the path. Whether the fruit survives still depends on the resolved hit.

## Replay and variation

Load the original iPhone release before the Southern Forest boss.
Bring Kina into her active turn with Holy available and MP sufficient
after the first Gold Fruit appears. Record one projected path that
includes only the tree and a second path that intersects both. On
separate comparable attempts, commit each and compare observed target
damage and MP cost. Record a surviving and defeated fruit separately
where the player's available damage permits it. End the interval
after one cast, before the enemy's next behaviour is assessed.

## Adjacent systems and history

The next enemy turn can make removing the Gold Fruit valuable.
Other spells may use straight paths, single targets or area rules.
Dimengeon batches, their power-ups and later Growth Map progression
do not determine the Holy trajectory in this story fight. Later
release balance and controller differences remain outside this unit.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-1090 | Adjust and commit a curved aim |
| System Behaviour | SYS-2360 | Apply one cast independently to eligible targets along the curve |
| Constraint | CON-351 | Require and debit personal MP once per cast |
| Information | INF-801 | Read the pending trajectory without locking the action |
| Objective | — | Dual coverage is a tactical aim, not a formal settlement |
| Time | TIM-001 | Finish the committed cast before supplying another command |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `931` (`GAME-0001`–`GAME-0931`).
- Exact genome matches: none.
- Tied near matches: `GAME-0059` — KAMI (`1 / 11 = 0.090909`); `GAME-0060` — HOOK (`1 / 11 = 0.090909`); `GAME-0626` — Fuga: Melodies of Steel (`1 / 11 = 0.090909`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [KAMI (GAME-0059)](../g-l/kami.md) | TIM-001 | Both settle a confirmed action before the next input. KAMI chooses a region and recolours it to contract adjacency under a move limit. Holy chooses a paid spatial path and damages separate targets on it. | Near, `0.090909`. |
| [HOOK (GAME-0060)](../g-l/hook.md) | TIM-001 | Both settle a selected operation before the next input. HOOK retracts authored pieces in an order that avoids obstructions. The spell instead allows a player-shaped curve to change which targets are hit together. | Near, `0.090909`. |
| [Fuga: Melodies of Steel (GAME-0626)](fuga-melodies-of-steel.md) | TIM-001 | Both finish a committed command in a turn. Fuga chooses a gun that matches a weakness to postpone a target's pending turn, then settles the tank battle. Holy's key choice is geometrical coverage within one cast. | Near, `0.090909`. |

## Taxonomy impact

- Add `ACT-1090`, `SYS-2360` and `INF-801`. See
  [Taxonomy Change 669](../../../research/taxonomy-changes/TAXONOMY_CHANGE_669.md).
- Reuse two active genes. Existing signatures and combinations remain intact.

## Negative results

- `ACT-1080` uses a separate Wielder command and preserves an active
  troop's ordinary action. Here the selected actor spends her active turn.
- `INF-667` previews a pending boundary reflection. Holy's trajectory
  is bent during targeting without a reflected leg.
- A proximity blast around a first target does not explain the result.
  In this scope each target has to be included by the chosen path.
- No formal turn objective, exact numeric collision rule or verified
  combination subset is established by this interval.

## Delta summary

Changing one projected curve changes the set of enemies affected by
a single spell, even when its caster, declared cost and element stay
the same.

## New facts

- [Observation | Corroborated | High] One curved Holy path can
  include both Money-Money Tree and its Gold Fruit (FA-002–FA-004).

## New genes

- [Observation | Corroborated | High] Three genes separate path
  commitment, path-based resolution and readable pre-commitment aim.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_669` separates
  one editable winding path from a preselected target or area around it.

## New questions

- Where exactly does the original touch aiming model admit a marginal
  intersection at the edge of a target?
- Which legal curves hit the fruit but skip the tree, and what determines
  how much steering adjustment is available before commitment?

## Next recommended game

- [Hypothesis | Limited | Medium] The Settlers II: Veni, Vidi, Vici, the
  original MS-DOS release.
- Optimisation criterion: continue the approved platform and genre rotation.
- Expected information gain: follow one production order through road
  construction and material delivery.
- Backlog impact: continue Selection 087 at its ninth game.

## Why this game

- [Hypothesis | Limited | Medium] A separately hittable enemy resource
  shows why a curved spell with multiple eligible intersections creates
  a different decision from selecting the largest opponent.
