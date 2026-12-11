---
game_id: GAME-0947
slug: battle-golfer-yui
game_title: "Battle Golfer Yui"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-717
    - ACT-1022
    - ACT-1102
    - ACT-1103
  system:
    - SYS-146
    - SYS-1490
    - SYS-2378
  constraint: []
  information:
    - INF-808
  objective:
    - OBJ-014
    - OBJ-294
  time:
    - TIM-001
---

# Game: Battle Golfer Yui — Prepare ordinary shots and settle one hole

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The next shot starts from the current lie. The player sets the
club, contact point and aim before timing one power decision.
The ball settles at a new lie or enters the cup. The hole credits
the strokes relative to its own par.

## Analysis scope

- Version / ruleset: full original Japanese Sega Mega Drive
  release, cartridge G-4040, published February 15, 1991.
- Structured analysis target: `PLAT-SEGA-GENESIS`, with the
  original Japanese Mega Drive edition and three-button controls.
- Entry: the first tee after selecting Golf Play Mode,
  Stroke Play and the single-player start. Use ordinary shots.
  The initial menu and shot starting position require no
  adventure progression or learned special techniques.
- Primary decision loop: inspect the course and current wind,
  select a club and explicit contact point, set bearing, start
  the meter, stop it to hit, then use the resulting lie for
  the next stroke. On the green, switch to the putting loop.
- Exit: the same ball enters the first cup and the hole's stroke
  result is visible. The complete eighteen-hole card belongs
  to the end of the longer round. Stop before the second tee shot.
- Included: course inspection, displayed club guidance,
  FACE setting, aim, first and subsequent ordinary shots,
  the putting-specific view and cup and par scoring.
- Excluded: adventure dialogues, rivals and rewards, special
  shots disabled in Stroke Play, specific first-hole yardage,
  exact hazard penalty amounts and complete round scoring.
- Direct-play status: no independent cartridge or emulator
  session. The original Japanese booklet's solo path and
  illustrated controls establish the sequence. Review accounts
  corroborate full-shot setup, bar use and terrain consequences.
  No actual stroke count for the scoped first hole was measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| BGY-001 | Sega lists the original Mega Drive cartridge as G-4040, released February 15, 1991. The Japanese manual includes a one-player Stroke Play option distinct from Match Play and adventure. | Confirmed | Direct | High | P1, P2 pp. 14–15 |
| BGY-002 | From the current lie, the menus disclose remaining distance, par, wind direction and strength and reference distance by club. The reference club numbers assume specific conditions and do not specify the exact landing. | Confirmed | Corroborated | High | P2 pp. 18–23, S1, S2 |
| BGY-003 | Select CLUB and choose the point of impact on the ball with FACE before selecting GO. The contact adjustment can curve the resulting flight. Aim left or right, then press A or C to bring up the power bar and press again at the desired moment to hit. | Confirmed | Corroborated | High | P2 pp. 21–23, S1, S3 |
| BGY-004 | The ordinary ball travels subject to the launch choice and course conditions. A legal rest becomes the next playable lie. Course hazards can alter or penalise the outcome. | Confirmed | Corroborated | High | P2 pp. 18–23, S1, S2 |
| BGY-005 | Reaching the green changes the view and restricts the club to the putter. Aim, start the meter and commit pace with one timed press. The manual advises reading the grass grain. | Confirmed | Direct | High | P2 pp. 25–26 |
| BGY-006 | Entering the cup displays the hole score. Birdie and bogey distinguish strokes below or above its par. The solo objective is to minimise total strokes, while the final Stroke Play card follows eighteen holes. | Confirmed | Direct | High | P2 pp. 15, 26–27 |

## Basic data

- Release / origin: Santos, published by Sega in Japan in 1991.
- Platform: full Japanese Mega Drive cartridge G-4040.
- Mechanical family: `FAM-007`, physics and object manipulation.
  A committed stroke moves a ball through course geometry
  and carries the settled lie into the next choice.
- Primary sources:
  - **P1** [Sega's official Japanese Mega Drive catalogue](https://www.sega.jp/history/hard/megadrive/software.html),
    1991 entry for バトルゴルファー唯.
  - **P2** [Original Japanese Sega booklet](https://archive.org/download/Battle_Golfer_Yui_1991_Sega_JP/Battle_Golfer_Yui_1991_Sega_JP.pdf),
    printed pp. 14–15 for Golf Play Mode, pp. 18–20 for the
    course and status, pp. 21–23 for the full shot, pp. 25–27
    for putting and scoring. The illustrated two-player example
    card is evidence of format, not a measured solo result.
- Secondary sources:
  - **S1** [Sega-16 review of the Mega Drive game](https://www.sega-16.com/2008/08/battle-golfer-yui/),
    club and contact setup, the moving power bar and examples
    of ball terrain response and hazards.
  - **S2** [Sega Does account](https://segadoes.com/2020/01/14/battle-golfer-yui/),
    default club advice, wind, power and playable shots.
    Its narrative play used a translation, so the Japanese
    booklet governs literal labels and edition-specific details.
  - **S3** [MobyGames entry and controls overview](https://www.mobygames.com/game/44798/battle-golfer-yui/),
    direction, club, curve, bar stop and the independent golf modes.
- Claim IDs: BGY-001–BGY-006.

## Mechanical decomposition

### Action Genes

- `ACT-1102`: select a reusable club and independently set
  the intended contact point on the ball in FACE.
- `ACT-717`: adjust the horizontal aim from the current lie
  without taking a counted stroke in preparation.
- `ACT-1103`: start the full-shot power meter after aiming,
  then use one timed stop to commit the swing.
- `ACT-1022`: on the green use the separate putter context
  with one pace stop after starting its meter.
- Claim IDs: BGY-002, BGY-003, BGY-005.

### System Behaviour Genes

- `SYS-2378`: combine the selected club, contact choice,
  aim and timed meter stop into an ordinary launch. Contact
  position can bend the flight away from the initial bearing.
- `SYS-146`: after release the ball travels and encounters
  course surfaces, including sand, trees or fairway.
- `SYS-1490`: the actual legal rest becomes the next lie
  if the ball has not entered the cup.
- Claim IDs: BGY-003, BGY-004.

### Constraint Genes

- No separate constraint gene. The sole putter and the
  unavailability of techniques in Stroke Play define the
  stated shot modes. Hazard penalty rules are not decomposed.

### Information Genes

- `INF-808`: expose map, club reference range, wind and par
  before the shot. A running bar guides the timed strength
  choice without predicting the landing. Use the close green
  view during putting.
- Claim IDs: BGY-002, BGY-003, BGY-005.

### Objective Genes

- `OBJ-014`: send the same ball into its assigned cup to
  settle the local hole.
- `OBJ-294`: rate the hole against the declared par with the
  counted strokes. Lower counts remain preferable. The
  final round aggregates the separate holes.
- Claim IDs: BGY-004, BGY-006.

### Time Genes

- `TIM-001`: for ordinary club shots, travel, terrain response
  and settlement complete before preparing another stroke.
  Explicitly steerable special techniques are outside scope.
- Claim IDs: BGY-003, BGY-004.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The original title menu is open | Select Golf Play Mode, Stroke Play and the single-player start | The first tee is available under counted strokes. Special techniques are unavailable | BGY-001, BGY-003 |
| The ball waits on the tee and the layout is visible | Open Shot, choose the club reference range in CLUB, set neutral or curved contact in FACE and confirm GO | Both settings are held before any counted swing | BGY-002, BGY-003 |
| The aim cursor can be moved | Set bearing left or right. Confirm with A or C, then press A or C once at the chosen meter position | The selected strength commits the club shot. No separate timed impact stop is documented | BGY-003 |
| The ordinary shot has released | Wait for flight, terrain contact and rest | The physical rest on a legal surface becomes the next lie | BGY-004 |
| A later stroke settles on the green | Use the close view to consider grass grain. Set the putting aim and time one pace stop | The putter sends the ball toward the fixed cup. A miss leaves another lie | BGY-005 |
| The ball reaches the cup | Let the game credit the completed hole | The result compares the credited strokes with par and the round proceeds | BGY-006 |

## Strategic and experiential structure

The selected club's range helps choose a landing area, but
it is not a prediction for the current lie and wind. The
player commits one bearing separately from contact curvature
and then waits for the desired power. The next decision is
made from the real result, often with a different club.
Reaching the green changes the shot available. Reaching the
cup settles the count for the hole.

## Replay and variation

On the Japanese edition start `GOLF PLAY MODE` → `STROKE PLAY`
→ `1PLAY START`, and record the displayed par and remaining
distance on the first tee. Inspect the fairway and choose an
ordinary club. Leave the contact cursor centred for the
baseline shot. Set direction, display the gauge and stop
it once, then write down the resting location and current
stroke number. From there choose an approach and repeat as
needed to reach the green. Aim and putt until the cup scores
the ball. If the game has advanced, use the intermediate
score command to inspect the completed first-hole entry.
To compare the effect of contact, restart the same hole,
change only the FACE option if the conditions match, and
compare the actual lie rather than assuming an exact carry.

## Adjacent systems and history

Match Play awards winning holes rather than basing the
competition on the aggregate stroke count alone. Adventure
adds story gates and rewards plus learned abilities that can
change ball movement. The standalone solo mode isolates the
ordinary swing and negative decisions such as hitting rough
without adding adventure conditions.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-717, ACT-1022, ACT-1102, ACT-1103 | Configure club, face and aim, then commit one timed full shot or putt |
| System Behaviour | SYS-146, SYS-1490, SYS-2378 | Resolve parameterised launch, terrain contact and the next legal lie |
| Constraint | None | Keep the solo Stroke Play instance and its ordinary inputs |
| Information | INF-808 | Course and setup information, then visible nonpredictive power |
| Objective | OBJ-014, OBJ-294 | Hole the ball and classify the stroke result against par |
| Time | TIM-001 | Complete ordinary travel and rest before the next shot |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `946` (`GAME-0001`–`GAME-0946`).
- Exact genome matches: none.
- Tied near matches: `GAME-0844` — Hot Shots Golf 3 (`7 / 19 = 0.368421`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Hot Shots Golf 3 (GAME-0844)](../g-l/hot-shots-golf-3.md) | ACT-717, ACT-1022, SYS-146, SYS-1490, OBJ-014, OBJ-294, TIM-001 | Both aim from a fixed position, time a putt and play on from real rests until the ball scores against par. Hot Shots Golf 3 needs separate power and impact stops on a full swing and has an eligible gimme in the compared trace. Battle Golfer Yui sets contact before the swing and commits the full shot with one timed stop. | Near, `0.368421`. |

## Taxonomy impact

- Add `ACT-1102`, `ACT-1103`, `SYS-2378` and `INF-808`.
  Reuse seven earlier genes. See
  [Taxonomy Change 683](../../../research/taxonomy-changes/TAXONOMY_CHANGE_683.md).
- Earlier signatures remain unchanged.

## Negative results

- `ACT-1021` and `SYS-2231` require a second independent
  impact decision on the moving meter. The documented
  full shot instead uses one stop after selecting a
  static contact point and bearing.
- `ACT-716` chooses a projectile class, not a reusable club
  for an unchanged ball and its separately chosen contact.
- `INF-730` requires distinct power and impact zones and a
  lie-transfer band. Neither is established here.
- No verified combination is a proper subset of the signature.

## Delta summary

The shot's path joins distinct decisions about tool, ball
contact, aim and one timed stop. Each legal rest sets the
next lie. Cup entry converts the series into a scored hole.

## New facts

- [Confirmed | Direct | High] One-player Stroke Play and
  Match Play have different result rules, and Stroke Play
  excludes special techniques (BGY-001, BGY-003, BGY-006).
- [Confirmed | Corroborated | High] The timed full shot
  follows a static contact choice and aim. No subsequent
  impact stop is documented (BGY-003).
- [Confirmed | Direct | High] A completed putt shows the
  local hole score before the eventual full card (BGY-005, BGY-006).

## New genes

- [Observation | Corroborated | High] Isolated the separate
  club and contact setup, a one-stop full swing, launch response
  and its decision-visible guidance.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_683` records
  four new decision boundaries and seven reuses.

## New questions

- Which hazard classes set distinct fallbacks and additional strokes?
- How do club class and meter height combine numerically on this edition?

## Next recommended game

- [Hypothesis | Limited | Medium] The House of Da Vinci 3, full
  iPhone release.
- Optimisation criterion: preserve the platform and era rotation.
- Expected information gain: separate individually manipulable
  linked parts from the order that opens one early mechanism.
- Backlog impact: continue Selection 089 at its sixth game.

## Why this game

- [Hypothesis | Limited | Medium] The original Japanese manual
  makes the static contact choice, single meter stop and local
  score distinct, even without adventure powers.
