---
game_id: GAME-0844
slug: hot-shots-golf-3
game_title: Hot Shots Golf 3
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-717
    - ACT-1021
    - ACT-1022
  system:
    - SYS-146
    - SYS-1490
    - SYS-2231
    - SYS-2232
    - SYS-2233
  constraint:
    - CON-945
  information:
    - INF-730
    - INF-731
  objective:
    - OBJ-014
    - OBJ-294
  time:
    - TIM-001
    - TIM-003
---

# Game: Hot Shots Golf 3

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: English North American commercial PlayStation 2
  release, SCUS-97130. Sony announced release on March 12, 2002.
  Redump identifies original retail revision 1.01. Capture
  executables and mastering revisions remain unverified.
- Structured target: PLAT-PLAYSTATION-2. Spring at Aloha Beach
  Resort, Hole 1, the displayed par four at 386 yd. Follow Pete
  in the witnessed solo VS match against Stacey with short-putt
  assistance active. A same-hole Stroke Play capture uses a
  different route for corroboration.
- Entry: Pete can play his first stroke from the opening tee.
  The hole, current club, lie band and wind display are visible.
- Primary decision loop: read the ball lie, remaining distance and
  wind. Set bearing, choose power on the outward gauge pass and
  time impact on the return. Make the next shot from the legal
  resting lie. On the green, use the slope grid and cup distance
  to select the line and pace, then let the putt resolve.
- Exit: Pete's score is settled for Hole 1. In the primary trace
  the fifth shot leaves a short return and a conceded sixth
  stroke records double bogey. The parallel trace finishes
  with a manual birdie putt. Stop before playing Hole 2.
- Included: tee, sand and rough lies, full-shot gauge and impact,
  ball flight and rest, putting preparation and roll, the eligible
  short concession and the par-relative hole result.
- Excluded: demo and prototype, Japanese and later releases,
  other holes and round settlement, full opponent AI and match
  termination, unlocked equipment and power-shot stock,
  advanced spin commands, out-of-bounds and water relief, and
  exact meter speeds or launch coefficients.
- Potential scoped modules: repeat the same tee shot on two
  verified builds with one deliberate impact difference, or
  compare penalty drops on separate hazard trials.
- Direct-play status: no personal PlayStation 2 session, raw
  button capture or retail-disc hash. The release is anchored to
  Sony and the disc catalogue. The three English gameplay
  recordings were inspected silently in the background. The
  contemporaneous guide supplies input details, including the
  rule for the short concession.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `HG-001` | Sony's North American release notice dates the commercial game to March 12, 2002. The original English PlayStation 2 retail disc is SCUS-97130, v1.01. The witnessed Aloha first hole is par four, 386 yd. | Observation | Corroborated | High | P1, P2, W1 3:04, 3:33–4:04, W2 0:39–1:18. |
| `HG-002` | One shot direction can be prepared from a fixed lie before starting the full-shot meter. Start it, make a power stop on the outward pass and time impact on the return. Nominal club range and environmental readouts remain visible. | Observation | Corroborated | High | P1, G1 controls and swing meter, W1 4:02–4:06, W2 1:13–1:21. |
| `HG-003` | The drive from the 99–100% tee lie settles in sand with 159 yd remaining. The next shot has an 80–100% lie band and a displayed 142 yd 7-iron. Its separate impact and flight leave a playable rough lie around 31 yd from the cup. | Observation | Corroborated | High | W1 4:02–4:17, 4:48–5:01, G1 lie and swing sections. |
| `HG-004` | Each ordinary shot is prepared from the latest legal resting point. A rough approach shows 75–100% and a 60 yd sand wedge. It remains in rough from the other side at 13 yd, and a separate 15 yd approach settles on the green. The percentages bound power transfer; they do not predict exact carry. | Observation | Corroborated | High | W1 4:58–5:06, 5:12–5:25, G1 lie and short approach. W2 1:29–1:54 corroborates a fairway origin. |
| `HG-005` | On the green, the grid and its moving markers communicate slope. The interface adds target feet, elevation and pace scale. Starting and stopping the putting meter commits one selected pace without a second impact stop. The ordinary wind display is absent. | Observation | Corroborated | High | P1 putting grid, G1 Putting, W1 5:25–5:40, W2 1:56–2:04. |
| `HG-006` | Pete's putt starts at 6.2 ft, rolls past the cup and stops 2.2 ft away. The alternative Stroke Play route starts its putt at 8.2 ft and holes it for birdie on the third stroke. A putt can therefore stop at a later playable point or settle the cup. | Observation | Corroborated | High | W1 5:35–5:44, W2 1:54–2:11. W3 1:03–1:38 shows a different two-putt par. |
| `HG-007` | The primary trace shows the three-foot gimme after the fifth stroke and registers a sixth for double bogey. The guide describes an enabled concession for a ball within three feet when the next stroke is for bogey or worse. It excludes the tournament modes. | Observation | Corroborated | High | W1 5:40–5:49 and G1 Options. W2's manually holed birdie supplies a different terminal. |

## Basic data

- Origin: Clap Hanz, published in North America by Sony Computer Entertainment America.
- Family: FAM-007. A strike provides initial movement, then lie,
  surface and geometry affect the ball's path and the next shot.
- P1: [Sony's North American release announcement](https://sony.mediaroom.com/2002-03-12-Hot-Shots-Golf-3-Tees-Up-a-Hole-in-One-on-PlayStation-2).
  The release notice identifies the developer, platform, mode
  and lie-sensitive swing meters and the putting grid.
- P2: [Redump original SCUS-97130 disc catalogue entry](https://redump.info/disc/16758).
  Use the serial, revision and edition metadata. The recording
  builds cannot be matched to that catalogue's hash.
- W1: [GamePlayStation's original-console capture](https://www.youtube.com/watch?v=JXLqz_959Ig&t=184s).
  Selection of Aloha Beach Resort at 3:04–3:33. The first drive
  and sand resolution are at 4:02–4:17. The sand and rough
  recovery are at 4:48–5:25. Use 5:35–5:49 for the manual
  putt, three-foot concession and six-stroke result.
- W2: [NawidNation's same Aloha Beach hole in Stroke Play](https://www.youtube.com/watch?v=J0YC_ZaWoSo&t=68s).
  Use 1:08–2:11 for the same par four, the fairway lie,
  the approach to 8.2 ft and the manually achieved birdie.
  The capture has streamer overlays and an unauthenticated runtime.
- W3: [10min Gameplay's original-console capture](https://www.youtube.com/watch?v=O7Q2I-XJLOE&t=62s).
  Use 1:02–1:44 for a putt that leaves 4.6 ft, followed
  by a later counted putt and par on another course. It does
  not authenticate the Aloha course geometry or gimme setting.
- G1: [Voltanis's contemporary full-game guide](https://gamefaqs.gamespot.com/ps2/470804-hot-shots-golf-3/faqs/16448).
  Use Controls, Taking a Shot, Putting, Options and the
  Aloha Beach Resort section. Use W1 and W2 for the actual
  values, movement and outcomes on this hole.

## Mechanical decomposition

### Action Genes

- `ACT-717`: set direction from the settled lie before starting
  the gauge. Direction preparation does not add a stroke.
  `HG-002`, `HG-005`.
- `ACT-1021`: use three presses to start a non-putting swing,
  stop power and then confirm impact. The two stops make
  distinct decisions in a single shot. `HG-002`, `HG-003`.
- `ACT-1022`: while putting, start the gauge and stop it for
  one pace. There is no additional return-pass impact decision.
  `HG-005`, `HG-006`.

### System Genes

- `SYS-146`: the launched ball travels and contacts the ground
  before resting. The player prepares the strike before flight.
  `HG-003`, `HG-004`.
- `SYS-1490`: a legal point short of the cup becomes the
  next stroke's fixed origin. The first sand recovery plays
  from the actual sand lie. `HG-003`, `HG-004`, `HG-006`.
- `SYS-2231`: the club and power establish a base shot, while
  impact affects departure and quality separately. Lie transfer
  modifies the shot. `HG-002`–`HG-004`.
- `SYS-2232`: the ball rolls on the green after the player
  chooses pace and line. The slope affects that unsteered
  roll. A short miss can settle on the other side. `HG-005`, `HG-006`.
- `SYS-2233`: an allowed short gimme adds one stroke while
  completing the hole. The credited stroke is the sixth
  after the primary route's fifth stroke. `HG-007`.

### Constraint Genes

- `CON-945`: the ball's surface defines a displayed power
  transfer band independently of the selected club or gauge
  stop. Upper and lower thresholds can differ by lie.
  `HG-003`, `HG-004`.

### Information Genes

- `INF-730`: read wind, remaining distance, nominal club range,
  the lie band and the power and impact phases. The Result and
  Replay views disclose resolved travel separately.
  `HG-002`–`HG-004`.
- `INF-731`: use moving slope markers on the green grid with the
  flag distance, profile and meter scale. The grid is guidance for
  bearing and pace. `HG-005`, `HG-006`.

### Objective Genes

- `OBJ-014`: the same required ball must settle in the cup
  or be adjudicated holed by the permitted concession.
  `HG-006`, `HG-007`.
- `OBJ-294`: the result evaluates the counted strokes against
  par. Six qualify as two over par four in the primary route;
  three qualify as one under in the other route.
  `HG-006`, `HG-007`.

### Time Genes

- `TIM-001`: after the committed stroke, travel and rest
  resolve before preparing the next stroke. `HG-003`, `HG-004`.
- `TIM-003`: once activated, the moving gauge progresses
  while awaiting the timed stops. `HG-002`, `HG-005`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Pete on the first tee with a 99–100% band | Prepare and commit the drive | The ball flies and settles into sand. The remaining distance reads 159 yd | The resting point changes the available full-shot lie | `HG-002`, `HG-003` |
| 7-iron nominal 142 yd in an 80–100% sand lie | Stop power and then impact | The recovery shot settles in rough with roughly 31 yd remaining | The displayed nominal club range is separate from realised travel and remaining distance | `HG-003` |
| Rough after the sand recovery | Use the currently selected wedge ranges on successive approaches | The first approach leaves another rough lie, 13 yd away. The later approach leaves 6.2 ft on the green | Each legal rest fixes the next origin and approach context | `HG-004`, `HG-006` |
| Green, 6.2 ft to cup | Read the grid and commit one pace stop | The fifth stroke misses and the ball rests 2.2 ft from the cup | A valid putt can overshoot and leave a new lie | `HG-005`, `HG-006` |
| A qualifying 2.2 ft return under assistance | Let the gimme resolve | The game records stroke six and double bogey | Assisted completion retains a stroke cost | `HG-007` |
| Same hole, separate Stroke Play route and 8.2 ft birdie attempt | Use one pace stop and let the ball roll | The ball enters the cup and the third stroke records birdie | A manually completed hole settles by strokes versus par | `HG-005`, `HG-006` |

## Strategic and experiential structure

The club yardage is a planning reference. A poor landing changes the
next origin and transfer band, so equal meter selections need not
produce equal shots. The approach also changes the encoding of
distance when play moves from an airborne stroke to a putt. On the
green, pace and bearing must account for the surface, while a
conceded finish is a ruleset decision and counts toward the result.

## Replay and variation

- The same par-four hole supports a bunker and two rough lies in
  the VS trace, and a fairway-to-green sequence in Stroke Play.
- The two traces differ in wind, preparation and format. They
  show distinct valid outcomes without isolating the percentage
  effect of one impact or a hidden trajectory coefficient.
- The gimme applies only in documented eligible formats and score
  situations. The primary route finishes at six strokes with it.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-717`, `ACT-1021`, `ACT-1022` | prepare bearing, stop power and impact, stop pace |
| System | `SYS-146`, `SYS-1490`, `SYS-2231`, `SYS-2232`, `SYS-2233` | flight and rest, inherited lie, launch, putt roll and concession |
| Constraint | `CON-945` | lie-bounded power transfer |
| Information | `INF-730`, `INF-731` | conditions, shot phases, green grid and pace scale |
| Objective | `OBJ-014`, `OBJ-294` | hole the ball, settle strokes against par |
| Time | `TIM-001`, `TIM-003` | discrete stroke resolution and live gauge timing |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `843` (`GAME-0001`–`GAME-0843`).
- Exact genome matches: none.
- Tied near matches: `GAME-0521` — Wii Sports Resort (`5 / 23 = 0.217391`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0521` — Wii Sports Resort | `ACT-717`, `SYS-1490`, `OBJ-014`, `OBJ-294`, `TIM-001`: aim from a fixed lie, inherit legal rest and deliver the payload to a receiver, counting discrete attempts against par. | Wii Sports Resort uses motion-sampled disc release, disc families and a terminal target contact. Hot Shots Golf 3 instead sets power and impact in separate stops, changes transfer by playable lie and uses a slope-guided one-stop putting meter with an optional counted concession. | Near, `0.217391` |

## Taxonomy impact

Reuse seven boundaries and add eight for the distinct meter actions,
club-shot and putt resolution, the counted assistance, lie transfer
and the two preparation displays. See
[TAXONOMY_CHANGE_584](../../../research/taxonomy-changes/TAXONOMY_CHANGE_584.md).

## Adjacent systems and history

Other courses expose different hazards, while later unlocks can alter
clubs, balls and shot ranges. The stated capture neither measures
those effects nor equates this edition with other Hot Shots titles.

## Delta summary

Add the first Aloha Beach Resort hole as a complete scoped unit and
the bilingual presentation of lie, swing, putt and counted concession.

## New facts

- The same hole gives different subsequent shot decisions after
  a sand, rough or fairway landing.
- A 2.2-foot concession can count as a sixth stroke after a
  fifth-shot miss.

## New genes

- `ACT-1021`, `ACT-1022`, `SYS-2231`–`SYS-2233`, `CON-945`, `INF-730` and `INF-731`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Eight new boundaries apply at the declared scope. Previous
  definitions and game signatures are preserved.

## Negative results

- No personal game session, verified installed disc for the
  recordings or raw controller trace.
- No inferred swing-meter duration, exact launch formula,
  water-relief placement, advanced spin or score persistence after reset.

## Follow-up

Keep Pete, club, ball, tee and wind fixed on a verified retail disc.
Vary impact timing across comparable launches and measure travel and
dispersion, or replay the short-putt boundary with the concession off.
