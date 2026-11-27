---
game_id: GAME-0742
slug: guardian-heroes
game_title: "Guardian Heroes"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-295
    - ACT-953
  system: []
  constraint: []
  information:
    - INF-179
  objective:
    - OBJ-380
  time:
    - TIM-003
---

# Game: Guardian Heroes — Awakening, the headquarters escape

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The hero, enemy equipment and number of depth lanes are instance parameters.

## Analysis scope

- Version / ruleset: English North American 1996 Sega Saturn retail
  release, product 81035. Story Mode, solo Samuel Han at Normal
  difficulty. The recording shows the English scenario and this
  setup. Its physical hardware and exact disc pressing are unverified.
- Structured analysis target: `PLAT-SEGA-SATURN` in
  `knowledge/platforms/games.json`. The US booklet supplies original
  default controls. The Xbox Live Arcade version is outside the scope.
- Primary decision loop: read the enemy's depth and horizontal
  approach, jump to a different lane when appropriate, then move
  along the new lane to strike or disengage toward the escape.
- Entry and exit: begin when control returns after the introductory
  headquarters dialogue of Stage 01, Awakening. End at the group's
  first appearance outside after the departure. The later street
  sequence and its route decisions fall outside this encounter.
- Included: direct movement, normal strikes, three discrete depth
  lanes, default depth commands, visible positions and vitality,
  continuing enemy movement, and the actual headquarters departure.
- Excluded: the opening dialogue choices before control, exact
  hitboxes or invulnerability, specific inputs inferred from poses,
  later street or automaton fights, allocation of level-up points,
  Undead Warrior commands, Versus, co-op, speedrun exploits, other
  regions as targets, and the Xbox edition. The Japanese trace is
  corroboration of the local handoff only.
- Potential scoped modules: branch choices, magic reach across lanes
  and control of the Undead Warrior require distinct boundaries.
- Direct-play status: no personal Sega Saturn or emulator session.
  Two attributed captures were inspected as stills in the background
  without audio. Only the English Han recording supplies the selected
  setup. Neither capture proves physical hardware or disc pressing.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| GH-001 | The original North American commercial Sega Saturn release is 81035 from 1996. The lead trace selects Normal and Han by himself before Stage 01, Awakening. | Observation | Corroborated | High | P1, P2, S1, W1 02:44–03:08 |
| GH-002 | The arena has three discrete fighting lanes. The booklet separates moving along the screen and ordinary jumps from the default L and R commands, which jump one depth lane farther or nearer respectively. | Observation | Corroborated | High | P1, P2 |
| GH-003 | Han closes horizontally, jumps from the nearer floor position to a farther one, and resumes ordinary sword action at the new depth. The switch changes whom he can engage. The booklet describes using depth jumps to evade attacks. | Observation | Corroborated | High | P1 pp. 4, 20; W1 04:08.5–04:11.5 |
| GH-004 | Visible combat continues while the player changes position. Current bodies, stance, impact effects and combat gauges expose the developing exchange. The reviewed evidence does not give universal lane-specific hit masks. | Observation | Corroborated | High | P1 pp. 13–14; W1 04:11–04:36 |
| GH-005 | Han fights the knights, then moves toward the right edge. Immediately before his departure dialogue, two opposing icons still show positive green vitality. The earlier local knockdown is not the terminal. | Observation | Direct | High | W1 04:33.3–04:39 |
| GH-006 | The dialogue at the escape side is followed by leaving the headquarters and the next street scene. The Japanese Nicole trace reaches the same handoff with a shorter approach and without clearing the enemy roster. | Observation | Corroborated | High | W1 04:38–04:54; W2 03:49–04:05 |
| GH-007 | The scoped result is the escape handoff, not a full Stage 01 clear. The English trace continues into the street sequence while still following the same opening stage. Neither trace measures an exact escape threshold or shows that a specific attack must land first. | Observation | Corroborated | High | P1 pp. 13–14; W1 04:38–05:15; W2 03:49–04:05 |

## Basic data

- Release / origin: Treasure and Sega. The North American 1996
  Sega Saturn product is addressed by serial 81035.
- Mechanical families: FAM-009 for depth-aware tactical responses
  and FAM-010 for a live enemy exchange during the decision.
- Primary release documentation, checked 2026-11-27:
  - **P1:** [Original US Saturn manual](https://segaretro.org/images/7/76/Guardianheroes_sat_us_manual.pdf),
    pp. 4, 13–15, 20. The Sega booklet documents default movement,
    Story Mode, battlefield gauges, Han and the defensive lane jump.
  - **P2:** [Sega's Guardian Heroes overview](https://segauniverse.sega.jp/en/).
    Identifies the original Saturn release and three-line battle system.
  - **S1:** [Satakore's North American product record](https://www.satakore.com/sega-saturn-game%2C%2C81035%2C%2CGuardian-Heroes-USA.html).
    Records the product serial and retains the physical release evidence.
- Attributed gameplay traces:
  - **W1:** [NintendoComplete, Han at Normal difficulty](https://www.youtube.com/watch?v=s1ktYZhrLmI&t=164s).
    Normal appears in options before the hero selection. The relevant
    footage is the headquarters action and departure at 04:05–04:54.
  - **W2:** [Japanese Saturn capture, Nicole at Easy difficulty](https://www.youtube.com/watch?v=NXxsYP_ViEw&t=229s).
    The title and option sequence differentiate this from the target.
    Its exit is visible at 03:49–04:05.
- Claim IDs: GH-001 to GH-007.

## Mechanical decomposition

### Action Genes

- ACT-008: move the directly controlled Han along the fighting lane,
  then approach the right end of the room (GH-003, GH-005).
- ACT-295: commit Han's sword attacks while positioned to engage
  the visible knights (GH-003, GH-004).
- ACT-953: issue a separate depth command to jump onto a different
  fighting lane. The relevant output is a new fighting position,
  with the live encounter continuing through the move (GH-002 to GH-004).

### System Behaviour Genes

None admitted. The frames establish attack and departure outcomes.
They leave the underlying hit-resolution sequence and departure
predicate undetermined.

### Constraint Genes

None admitted. The input documentation establishes the discrete lane
action. It leaves lane-specific collision limits, immunity and exact
departure prerequisites undetermined.

### Information Genes

- INF-179: distinguish actors by their current depth and pose and
  match their icons to the visible combat gauges (GH-004, GH-005).

### Objective Genes

- OBJ-380: reach the headquarters escape approach alive and advance
  through the dialogue-led departure to the street. Positive opposing
  vitality can remain before the handoff (GH-005 to GH-007).

### Time Genes

- TIM-003: change position and attack while enemy movement, attacks and
  their effects continue in real time (GH-003, GH-004).

## Reproducible transitions

| Before | Action | Deterministic resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Introductory exchange ends and live combat resumes in the timber hall | Move Han horizontally | Han closes with the opponents while the field remains active | This is the controllable encounter before the departure | GH-001, GH-003 |
| Opponents and Han occupy different depths | Use an eligible depth command, then resume along the destination lane | Han lands on the changed lane and can approach or make a local strike there | A depth change creates a different engagement position | GH-002 to GH-004 |
| Local knights have been fought and hostile gauges can still have green vitality | Move to the right-hand escape approach | In the reviewed trace the live display gives way to the departure dialogue | Removing the entire roster is not required for this observed transition | GH-005 |
| Departure dialogue takes over at the edge | Continue through that authored sequence | The party leaves the headquarters and appears on the street | The room handoff is separate from Stage 01's later route decision | GH-006, GH-007 |

## Strategic and experiential structure

Horizontal distance and depth are independent decisions. Going farther to
the left or right stays on the current line. Going deeper or nearer switches
the line, which changes the available engagement. The local escape can end
the initial encounter even while enemies remain. The wider stage then
continues, so its later enemy and routing decisions are evaluated elsewhere.

## Replay and variation

Han's Normal trace fights groups briefly before moving toward the escape.
Nicole's Japanese Easy trace corroborates the same local transition after
less fighting. Different character and difficulty prevent using that latter
trace as evidence for a fixed enemy count or the exact timing of the US run.

## Adjacent systems and history

[Tomba!](../s-z/tomba.md) uses a depth jump at authored transfer positions
for traversing the world. This encounter uses dedicated depth inputs in
ordinary live combat. The line switch remains independent of horizontal
movement and the scripted departure.

## Normalised genome

- Action: ACT-008, ACT-295, ACT-953.
- System Behaviour: none admitted.
- Constraint: none admitted.
- Information: INF-179.
- Objective: OBJ-380.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `741` (`GAME-0001`–`GAME-0741`).
- Exact genome matches: none.
- Tied near matches: `GAME-0625` — Ninja Gaiden Dragon Sword (`3 / 10 = 0.300000`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Ninja Gaiden Dragon Sword (GAME-0625)](../m-r/ninja-gaiden-dragon-sword.md) | ACT-008, INF-179, TIM-003 | Both show directly controlled fighters in an authored real-time space and continue into a successor scene without an all-foes clear. The Dragon Sword record's first duel is a stylus-controlled practice spar. In Guardian Heroes the player jumps between live fighting lanes during the hostile headquarters encounter and approaches a side escape. | Near, `0.300000`. |

## Taxonomy impact

Document the dedicated combat depth switch separately from ordinary depth
steering or a traversal transfer point. Keep the headquarters departure
separate from arena clearance and from no-victory practice.

## Negative results

- The lead trace retains visible hostile vitality just before the exit dialogue.
- The earlier knockdown does not settle the encounter.
- The headquarters departure does not complete the full stage.
- No exact attacker-mask, invulnerability or departure threshold is established.

## Delta summary

Add the original Saturn release's initial Story Mode encounter, with its
depth change, local strike and route departure.

## New facts

- The dedicated depth command changes the fighting lane in one
  discrete jump during the witnessed encounter.
- The observed escape into the street can follow live hostile presence
  without an all-enemies defeat verdict.

## New genes

ACT-953 and OBJ-380.

## New combinations

None. No verified combination is a proper subset of this signature.

## Taxonomy changes

[Taxonomy Change 487](../../../research/taxonomy-changes/TAXONOMY_CHANGE_487.md)
records the separate combat depth action and escape objective.

## Next recommended game

Continue Selection 065 with Still Wakes the Deep on Xbox Series X.

## Why this game

The first encounter distinguishes choosing whom you can engage from
choosing whether to continue fighting before leaving.

## Review status

Reviewed 2026-11-27 for the North American Saturn scope.
Exact hardware, pressing and native input telemetry are unverified.
