---
game_id: GAME-0986
slug: eternal-strands
game_title: Eternal Strands
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1130
  system:
    - SYS-1365
    - SYS-2437
    - SYS-2438
  constraint: []
  information:
    - INF-119
  objective:
    - OBJ-026
  time:
    - TIM-003
---

# Game: Eternal Strands — Cool a path through the burning trees

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
A directed frost cast leaves solid footholds and reduces the fire along
part of the trail. Brynn still has to move through the opening while
fire burns nearby.

## Analysis scope

- Version / ruleset: full English-language Xbox Series X|S digital
  release of January 28, 2025, Xbox catalogue ID `9NNKJNRKFT0G`.
  The principal recording is labelled Xbox Series X, posted the day
  after launch, and displays build `1.0.12.8195`. The build string
  also occurs in the developer's PC demo notes and by itself cannot
  identify the installed package. This unit targets the commercial
  Xbox lesson corroborated by contemporaneous release sources.
- Structured analysis target: `PLAT-XBOX-SERIES`.
- Entry: after the cave encounter in *The Veil*, stop at the first
  stand of burning trees when the tutorial directs Brynn to use frost.
- Primary decision loop: select Ice Wall, prepare it, aim at the route
  through the fire and cast. Use the formed chunks as stepping support,
  applying frost farther along where needed. Move to the ground beyond
  the flames while managing the replenishing casting reserve.
- Exit: the instruction about cooling the trees advances to reaching the
  patrol path back to the caravan. Stop before the next fight.
- Included: spell selection and aim as setup for its cast, local fire
  suppression, formed ice as footing, direct traversal, the separate
  health and magic displays, magic expenditure and recovery, and the
  objective change.
- Excluded: the earlier telekinesis material puzzle, the cave encounter,
  enemy pinning, later weather, other spells, equipment and upgrades,
  and the later prologue boss. Ice lifetime and post-patch behaviour
  remain outside the measured boundary.
- Direct-play status: evidence comes from publicly recorded play and
  contemporaneous descriptions. Independent Xbox execution, installer
  identity, exact cast cost, thermal radius and ice lifetime are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| ES-001 | Yellow Brick Games released the full Xbox Series X/S game on January 28, 2025. | Confirmed | Corroborated | High | P1, P2 |
| ES-002 | The lesson names Ice Wall and separates preparation with LT from casting with RT. Once frost is selected, the power icon changes and the cast acts at the visible aim. | Confirmed | Corroborated | High | R1, S1 |
| ES-003 | The spatial cast forms solid ice. The recording shows Brynn using raised ice as footing while more ice forms farther along the trail. | Confirmed | Corroborated | High | R1, P3, S2 |
| ES-004 | Frost locally reduces the burning obstruction and the footage shows fire persisting beside the treated line. The red health indicator falls as Brynn passes through this exposure. | Confirmed | Corroborated | High | R1, S1, S2 |
| ES-005 | The blue casting reserve drops during the sequence and starts filling again after the last visible cast. A distinct indicator shows health. | Confirmed | Corroborated | High | R1, S3 |
| ES-006 | The objective advances to the patrol path after the observed traversal. The furnace-like glow near the fire gives way to the cool lighting of the continuation. | Observation | Direct | High | R1 |

## Basic data

- Release / origin: Yellow Brick Games, full digital Xbox release.
- Mechanical family: `FAM-014`, world topology and perspective.
  An aimed cast supplies local physical footing and changes a traversable
  connection through otherwise dangerous terrain.
- Primary sources:
  - **P1** [Xbox Store](https://www.xbox.com/en-US/games/store/game/9NNKJNRKFT0G),
    dated full release and supported platform.
  - **P2** [Xbox Wire launch feature](https://news.xbox.com/en-us/2025/01/27/eternal-strands-game-pass/),
    January 27, 2025, confirms the January 28 launch and describes
    terrain and objects reacting to strand magic.
  - **P3** [Yellow Brick Games developer update 3](https://www.eternalstrandsgame.com/news/dev-update3),
    developer account of using environmental magic for traversal.
  - **P4** [Yellow Brick Games' PC demo patch notes](https://steamcommunity.com/app/1491410/discussions/0/592887157683721377/),
    qualify the build string. Demo footage is not the target edition.
- Recorded play:
  - **R1** [BasicHaddock4, Xbox Series X walkthrough](https://www.youtube.com/watch?v=ixYl7hiG8fg&t=770s),
    published January 29, 2025. Title screen at 1:00, power lesson at
    12:50–13:11, first ice and approach at 13:13–13:18, continued casts
    across fire at 13:23–13:27 and the objective change by 13:29.
    The blue resource gauge recovers as Brynn walks away through 13:35.
- Supporting sources:
  - **S1** [The Review Geek, The Veil](https://www.thereviewgeek.com/eternalstrands-theveil-walkthrough/),
    contemporary account identifying the aimed frost crossing after the cave.
  - **S2** [Selphie1999Gaming, The Veil](https://selphie1999gaming.com/game-guides/eternal-strands/eternal-strands-the-veil-walkthrough/),
    separately identifies the fire obstruction and Ice Wall's effect on passage.
  - **S3** [gameblur Xbox Series review](https://gameblur.net/reviews/game-reviews/eternal-strands-xbox-series-review/),
    corroborates the rechargeable shared mana pool and physical ice footholds.

## Mechanical decomposition

### Action genes

- `ACT-008`: steer Brynn directly from the burning approach onto
  the new foothold and back to the ordinary trail.
- `ACT-1130`: prepare and aim the selected material-forming power,
  then cast into the burning path. Redirecting aim changes where
  the next ice is laid.

### System behaviour genes

- `SYS-1365`: spending magic draws down the capped blue reserve.
  When no longer casting, Brynn can move while reserve recovers.
- `SYS-2437`: the cast creates raised solid ice at its application
  point. Brynn can stand on the new geometry.
- `SYS-2438`: frost suppresses fire in a bounded part of the trail.
  Other patches keep burning, and traversal remains exposed to them.

### Information genes

- `INF-119`: the selected power, remaining magic and health are
  visible. The blue casting reserve and the red health reserve
  respond differently while crossing.

### Objective genes

- `OBJ-026`: move through the treated obstruction and reach the path
  beyond it. The next instruction identifies the patrol path.
  Preparing or casting the spell leaves the obstacle objective active.

### Time genes

- `TIM-003`: fire exposure and spell-resource recovery proceed while
  the player is free to aim, cast or move. The lesson is untimed.

## Reproducible transitions

| Before | Action | Observed resolution | Boundary established | Claim |
| --- | --- | --- | --- | --- |
| Fire occupies the uphill path after the cave | Read the frost lesson and select Ice Wall | The frost icon and the burning-tree instruction are visible | Selection prepares a later cast | ES-002 |
| Brynn is on the approach | Aim at nearby fire and cast | Blue ice forms at the targeted patch. The standing fire extends beyond it | A cast produces local rather than global change | ES-002, ES-003, ES-004 |
| One patch is treated but the line still passes through fire | Move onto the formed ice and cast farther along the trail | Raised footing supports Brynn. Other flames persist and the health indicator falls | Solid support and protection from heat are separate | ES-003, ES-004 |
| Near the far side with very little casting reserve | Stop casting and move onward | Blue reserve begins to refill. The objective advances to the patrol path | Resource recovery and route completion have separate causes | ES-005, ES-006 |

## Strategic and experiential structure

- The authored route supplies a local spatial decision. Apply frost
  where the forward line is still hot and use the ice as a step.
  Exact safe lanes, ideal cast count and zero-damage routes are unmeasured.
- The visible reserves support immediate decisions about another cast
  or continuing on foot. Larger spell choices, upgrade economies and
  alternative elemental interactions require separate scopes.

## Replay and variation

- The same authored hazard and exit support comparison across runs.
  Aim, exposure and the shape of the formed ice can vary with input.
  Evidence for procedural variation in this lesson is unavailable.

## Adjacent systems and history

- The tutorial describes bridges and ledges as other uses of Ice Wall.
  This trace concerns the grounded frost chunks in the burning trail.
  The publisher later noted changes to walking on constructed ice
  bridges. Exact parity with those later builds is outside this unit.
  See the [developer's patch announcements](https://steamcommunity.com/app/1491410/announcements/).

## Normalised genome

| Type | Active gene IDs | Scope |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-1130` | Direct movement and aimed material formation |
| System behaviour | `SYS-1365`, `SYS-2437`, `SYS-2438` | Replenishing magic, ice footing and local cooling |
| Constraint | none | The observed spending rule belongs to the reserve behaviour |
| Information | `INF-119` | Health, mana and active power display |
| Objective | `OBJ-026` | Walk to the ground past the flames |
| Time | `TIM-003` | Act during continuing hazard exposure and recovery |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `985` (`GAME-0001`–`GAME-0985`).
- Exact genome matches: none.
- Tied near matches: `GAME-0743` — Still Wakes the Deep (`3 / 11 = 0.272727`); `GAME-0958` — MotionRec (`3 / 11 = 0.272727`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0743` Still Wakes the Deep | `ACT-008`, `OBJ-026`, `TIM-003` | Steer across the existing exposed beam and recover from a slip with its hold input. Here the player puts new footing in the route and changes the live hazard before crossing. | Tied near, `0.272727`. |
| `GAME-0958` MotionRec | `ACT-008`, `OBJ-026`, `TIM-003` | Record a walk on level ground and replay its relative motion from a ledge to clear a gap. Here the avatar remains under ordinary control and changes local geometry and heat with a cast. | Tied near, `0.272727`. |

- New genes: `ACT-1130`, `SYS-2437`, `SYS-2438`.
- Classification result: `New gene`.
- Evidence and reasoning: the same cast produces two individually useful
  effects, solid support and local suppression of burning. Either effect
  can be discussed without treating a frost spell as a universal cooldown.

### Preserved research notes

- New genes: `ACT-1130`, `SYS-2437`, `SYS-2438`.
- Classification result: `New gene`.
- Evidence and reasoning: the same cast produces two individually useful
  effects, solid support and local suppression of burning. Either effect
  can be discussed without treating a frost spell as a universal cooldown.

## Taxonomy impact

- Registry changes: three Active boundaries supported by the lesson.
- Taxonomy-change record: [Taxonomy Change 722](../../../research/taxonomy-changes/TAXONOMY_CHANGE_722.md).
- Candidate terms affected: addressable material-forming cast, frost
  footing and local cooling of a burning route.

## Negative results

- The observed first patch does not extinguish the whole cluster of
  burning trees. A position on ice does not establish immunity from
  adjacent fire.
- The selected sequence did not require a reward, jump across a chasm,
  or a mechanically verified combination.

## Delta summary

Scope: the first directed frost crossing in the full Xbox prologue.

## New facts

- [Confirmed | Corroborated | High] Ice Wall forms solid footing and
  locally suppresses the burning route. ES-002–ES-004.
- [Observation | Direct | High] Moving past the obstruction advances
  the route objective. ES-006.

## New genes

- [Observation | Corroborated | High] `ACT-1130`, `SYS-2437`, `SYS-2438`.

## New combinations

- [Observation | Direct | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_722`.

## New questions

- How does later weather change ice persistence at comparable cast sites?
  A separate timed trial would need an identified build and matched path.

## Next recommended game

- [Hypothesis | Limited | Medium] *Jet Moto* on North American PlayStation.
- Optimisation criterion: capture one course segment with a tether turn.
- Expected information gain: separate the existing track geometry from
  temporary vehicle constraint introduced by a grapple.

## Why this game

- [Hypothesis | Limited | Medium] The frost lesson gives a compact
  example of traversal through both constructed footing and local
  suppression of a still-active hazard.
