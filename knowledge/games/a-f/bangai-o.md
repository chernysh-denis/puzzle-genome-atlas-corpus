---
game_id: GAME-0791
slug: bangai-o
game_title: Bangai-O
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-975
  system:
    - SYS-215
    - SYS-2133
    - SYS-2134
    - SYS-2135
    - SYS-2136
  constraint: []
  information:
    - INF-684
  objective:
    - OBJ-288
  time:
    - TIM-003
---

# Game: Bangai-O

## Analysis scope

- Version / ruleset: full commercial North American Dreamcast disc
  T-40217N, English release in March 2001, single-player Level 1.
  The North American booklet defines the controls. Video attribution
  does not authenticate an executable, input preset or console.
- Structured analysis target: `PLAT-DREAMCAST`, initial sky station
  from the first controllable launch through the Sabu clear,
  Level 1 score settlement and first controllable Level 2 state.
- Entry: fresh Level 1 begun from the level selector, before the
  first shot. W1 begins with 300 on the clock and two ready units.
- Primary decision loop: fly to a useful opening and choose the
  current pilot mode. Fire at a nearby threat or station object.
  Decide when to spend a stored Scatter Bomb unit as hostile shots
  approach. Overlapping explosions can refill the reserve and
  improve the score pickups. Defeat Sabu, read the recorded
  bonus, then begin Level 2.
- Exit: after the Level 1 result, the successor selector is available
  and the player launches into ordinary Level 2 control. The next
  level's routes and combat are not analysed.
- Included: direct flight and aim, mode toggle, the local danger-to-burst
  relation, finite destruction-recharged reserve, live explosions,
  fruit pickup, the boss gate and the witnessed result.
- Excluded: exact projectile weights and detection radius, exhaustive
  fruit breakpoints, invulnerability effects, independent VMU testing,
  exact overtime deductions, later levels, the Nintendo 64 rules
  and both later franchise games.
- Direct-play status: no local console or emulator execution. Read
  the North American booklet and inspected silent frames from an
  English Dreamcast capture and a separate French PAL corroboration.
  Exact disc revision, runtime settings and regional parity are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `BGO-001` | Treasure's North American Dreamcast commercial disc is T-40217N. Conspiracy Entertainment is credited by the US booklet and release catalogues in March 2001. | Confirmed | Corroborated | High | P1 cover, warranty and p. 5, P2, S1 |
| `BGO-002` | Direct planar flight and directional firing are separately controlled. The chosen pilot changes ordinary and Scatter Bomb output between Riki homing missiles and Mami ricocheting lasers. | Observation | Corroborated | High | P1 pp. 7–8, 11 and 13; W1 1:23–1:41 and 2:05–2:12; S2 controls |
| `BGO-003` | An eligible Scatter Bomb samples hostile projectile proximity, number and speed at activation. Its output varies. Movement and normal shooting briefly let the burst resolve. | Confirmed | Direct | High | P1 p. 11; W1 2:07–2:09 and 3:50–3:52 show releases, without an input trace |
| `BGO-004` | Destruction and overlapping explosions refill the meter toward a ready unit, up to five stored. Spent stock and partial charge are separately visible. | Observation | Corroborated | High | P1 pp. 13–14; W1 1:47–2:08, 3:46–3:52 |
| `BGO-005` | Current explosions count defeated targets, shot cancellation and destructible scenery. More overlap can yield higher-value fruit. A fruit is collected for score after it has appeared. | Confirmed | Direct | High | P1 pp. 13–15; W1 1:28–1:41, 2:17–2:24 show drops and pickup labels |
| `BGO-006` | W1 clears Level 1 after Sabu's boss gauge empties, with uncollected fruit still visible. The result displays Explosion 30, Points 56,190, Explosions-Bonus 3,000 and total 59,190. Level 2 is then available and begins. | Observation | Corroborated | High | P1 p. 12; W1 3:30–4:14, 4:20 and 4:42–4:53; W2 11:50–12:20 |
| `BGO-007` | The visible clock runs during ordinary flight and combat. The observed English clear retains time. An attributed account reports that expiry affects scoring rather than ending the run by itself. | Observation | Corroborated | Medium | P1 p. 13, W1 1:23–4:13, S2 Game Screen and S3 End-Of-Level Results |

## Basic data

- Release / origin: Treasure, 2001 North American Dreamcast release.
- Platform: English single-player retail GD-ROM T-40217N.
- Mechanical family: real-time system pressure (`FAM-010`). The
  player manoeuvres amid projectiles and chooses the release moment
  while the threat state and scoring opportunity continue to change.

### Sources and limits

- P1 — [North American Bangai-O instruction booklet](https://ia600804.us.archive.org/18/items/SEGADreamcastManuals_201812/Bangai-O%20%28USA%29.pdf).
  Printed pp. 5–8 cover the disc and controls. Printed pp. 11–15
  specify the burst, terminal boss, explosion count and fruit.
  The available scan skips printed pages 9–10. Reviewed the relevant
  surviving pages as images. The booklet is not an executable source.
- P2 — [Treasure catalogue, Dreamcast section](https://www.treasure-inc.co.jp/products/products_main.html).
  Identifies the underlying commercial Dreamcast edition in Japan in
  1999. The North American date and serial come from P1 and S1.
- S1 — [GameFAQs release data for T-40217N](https://gamefaqs.gamespot.com/dreamcast/196683-bangai-o/data)
  and [MobyGames release credit](https://www.mobygames.com/game/6485/bangai-o/releases/).
  The latter separates Conspiracy as publisher and Crave as distributor.
- S2 — [MrMonkeyMan's North American Dreamcast walkthrough](https://gamefaqs.gamespot.com/dreamcast/196683-bangai-o/faqs/15629).
  Controls and Game Basics support the documented behaviour. Its
  detailed thresholds are not independently replicated here.
- S3 — [CJayC's 1999 Dreamcast account](https://gamefaqs.gamespot.com/dreamcast/196683-bangai-o/faqs/6211).
  Its results section describes a peak explosion bonus and an
  overtime deduction. W1 corroborates one English result, without
  authenticating the entire Japanese scoring table for the US disc.
- W1 — [The last game standing exp, English Dreamcast longplay](https://www.youtube.com/watch?v=oCwPzJ4TsL0).
  Level 1 begins near 1:12. The HUD and opening controls appear
  around 1:23–1:26. Sampled the burst at 2:07–2:09, boss and
  second burst around 3:30–4:14, clear at 4:20 and Level 2 near 4:42.
  English presentation is visible. The exact disc identity is unverified.
- W2 — [Étienne Périn, French Dreamcast run](https://www.youtube.com/watch?v=VJ9UqfrKQRM).
  The level selector and route use French. Early first-level
  approach starts near 8:20, with the corresponding boss and
  result around 11:50–12:20. Used as evidence of visible shared
  states. The French result shows 113 explosions and an 11,300 bonus
  added to 45,010 points for a total of 56,310.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Fly left, right, up, down or diagonally around the
  stations and across open spans. Move to change the spacing
  from targets and projectiles. Evidence: BGO-002.
- `ACT-161` — Send a normal directed shot at a reachable enemy or
  breakable object. Aim can differ from travel. Evidence: BGO-002.
- `ACT-975` — Swap the active fire mode on the same mech. The
  mode applies to normal fire and the special release.
  Evidence: BGO-002.

### System Behaviour Genes

- `SYS-215` — Real-time threats and directly commanded fire
  resolve together as the avatar and boss lose vitality.
  Evidence: BGO-002, BGO-006.
- `SYS-2133` — A stocked counter release uses the projectiles
  immediately surrounding the craft to shape its outgoing fan.
  The amount depends on their distance, number and speed at
  release. Current mode selects the projectile type. Movement
  and normal fire pause briefly during output. Evidence: BGO-003.
- `SYS-2134` — One release spends a ready unit. Concurrent
  destruction progress fills the separate gauge and grants a new
  stored unit at its threshold, within a cap. Evidence: BGO-004.
- `SYS-2135` — The active explosion count affects the kind of fruit
  spawned by destroyed objects. Collection credits that distinct item
  to score. Bomb recharge follows destruction. Evidence: BGO-004–BGO-005.
- `SYS-2136` — The clear uses the highest recorded explosion count
  for a separate bonus. W1's 30 yields 3,000 added to 56,190. W2's
  higher peak of 113 yields a distinct 11,300 award.
  Evidence: BGO-006.

### Constraint Genes

- The one-unit requirement, five-unit cap and brief loss of movement
  are carrier parameters of the reserve and release rules above.

### Information Genes

- `INF-684` — Use the mode portrait, vitality bar, live score, active
  explosion count, ready stock, partial refill and clock as distinct
  display signals. Evidence: BGO-002, BGO-004–BGO-007.

### Objective Genes

- `OBJ-288` — Defeat Sabu, accept the credited clear and enter
  controllable Level 2. Remaining fruit does not block that
  transition. Evidence: BGO-006.

### Time Genes

- `TIM-003` — Direct input continues as threats move and the clock
  changes. Pressing into a closer threat state alters the eventual
  burst. The clock is not asserted to be an unconditional failure
  timer. Evidence: BGO-003, BGO-007.

## Reproducible transitions

| Before | Action | Visible or documented result | Evidence |
| --- | --- | --- | --- |
| The mech is in an open station span | Steer independently of aimed fire and switch the pilot | An ordinary strike uses the new mode's homing or reflecting pattern. The portrait changes | BGO-002 |
| Four ready units and visible approaching hostile shots | Commit a Scatter Bomb while the shots are close | W1 around 2:08 shows the radial output, three remaining units and new explosions. P1 describes sampling the local threats at the release | BGO-003–BGO-004 |
| Scenery and hostile shots are resolving together | Continue fighting and watch the gauge fill | Destruction progress earns more ready units up to five. Fruit appears separately and can be collected for points | BGO-004–BGO-005 |
| Sabu has a small amount of vitality and fruit remains nearby | Defeat the boss and allow the clear to settle | W1 shows the empty gauge and loose fruit, then 30 explosions, 56,190 points, a 3,000 explosion bonus and 59,190 total | BGO-006 |
| First clear settled | Select the newly available Level 2 and start | Ordinary control returns with the successor clock and a fresh stage score | BGO-006 |

## Strategic and experiential structure

- Repositioning is both travel and preparation for the counter. Holding
  a ready unit longer can improve output while allowing hostile shots
  closer to the current body.
- Riki's output and Mami's output favour different geometry. The
  player can choose direct tracking or make use of nearby walls.
- Score optimisation values overlapping explosions and collecting
  the resulting fruit. Clearing requires winning the boss fight.

## Replay and variation

- The two witnesses differ in pilot choices, route speed and live
  score. The P1 description determines which variables matter,
  without requiring the same explosion count on every clear.
- The witness shows the recorded result in the game interface.
  VMU persistence across resets and alternative presets remain untested.

## Adjacent systems and history

- The earlier Nintendo 64 game is closely related. Its fruit and
  counter accounting are outside this Dreamcast scope.
- The local danger-derived discharge is distinct from holding
  a charge for a fixed time or simply reversing an incoming shot.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161`, `ACT-975` | positional flight, direction, active pilot |
| System Behaviour | `SYS-215`, `SYS-2133`, `SYS-2134`, `SYS-2135`, `SYS-2136` | real-time encounter, local danger, stored reserve, fruit grading, peak bonus |
| Constraint | none | stock cap and release interruption belong to the corresponding system |
| Information | `INF-684` | pilot, health, stock, refilling gauge, explosions, score and clock |
| Objective | `OBJ-288` | Sabu clear, score, Level 2 control |
| Time | `TIM-003` | continuous combat and clock |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `790` (`GAME-0001`–`GAME-0790`).
- Exact genome matches: none.
- Tied near matches: `GAME-0789` — Ninja Baseball Bat Man (`4 / 15 = 0.266667`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0789` — Ninja Baseball Bat Man | Direct navigation, directed strikes, continuous hostile combat and live timing. | Ninja Baseball Bat Man advances from confirmed close hits through a local shutter. Bangai-O times a projectile-responsive burst with a destruction-recharged reserve, then settles a boss result and moves to the next level. | Near, `4 / 15 = 0.266667` |

## Taxonomy impact

- Five definitions reused and six added. See
  [Taxonomy Change 532](../../../research/taxonomy-changes/TAXONOMY_CHANGE_532.md).
- No previous definition, signature, combination or platform change.

## Negative results

- The realised spread is not derived solely from the current stock.
  The ready unit grants eligibility and the current projectile field
  informs magnitude. No exact formula is claimed.
- Fruit appearing, fruit being collected, and the explosion bonus are
  separate events. The clear occurs with uncollected fruit visible.
- The recording does not estimate the exact danger radius, the
  full fruit table, the overtime rate, or a universally optimal route.

## Delta summary

## New facts

- [Observation | Corroborated | High] Counter availability and
  magnitude depend on separate values. Destruction can restore
  a ready unit later.
- [Observation | Corroborated | High] The observed 3,000 explosion bonus
  is added separately to the in-level 56,190.

## New genes

- [Observation | Corroborated | High] Alternate fire mode,
  local danger-responsive release, destruction-funded stock,
  fruit grading, peak bonus and separate live display.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_532` adds
  six definitions with existing boundaries retained.

## New questions

- What does the exact Dreamcast calculation count as an adjacent shot?
- Which destruction orders make a higher-value fruit reproducible
  in the opening encounter without unsafe timing?

## Next recommended game

- [Hypothesis | Limited | Medium] GAME-0792 30 Birds on the commercial
  macOS Steam release. Follow a lantern interaction through its
  view or route change and recorded clue.

## Why this game

- [Observation | Corroborated | High] The first level separates a local
  risk-dependent discharge, overlapping destruction, optional score
  opportunities and separately credited boss completion.
