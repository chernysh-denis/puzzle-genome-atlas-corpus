---
game_id: GAME-0915
slug: viewpoint
game_title: Viewpoint
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-161
    - ACT-562
    - ACT-1075
    - ACT-1076
  system:
    - SYS-215
    - SYS-794
    - SYS-2337
    - SYS-2338
    - SYS-2339
  constraint:
    - CON-974
    - CON-975
  information:
    - INF-789
  objective:
    - OBJ-288
  time:
    - TIM-003
---

# Game: Viewpoint — Charge timing on the first arcade stage

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Carry a charged shot through a moving passage and choose when to let it
go along the ship's forward firing line.

## Analysis scope

- Version / ruleset: original 1992 Neo Geo MVS arcade cartridge,
  production code NGM-051. The capture uses single-player arcade
  play. Exact BIOS, cabinet configuration and board revision are unverified.
- Structured analysis target: `PLAT-NEO-GEO-MVS`; one Stage 1 credit
  through the Snapping Turtle King, clear bonus and Stage 2 control.
- Primary decision loop: fire regular shots at nearby targets or hold
  A for a stronger wave. While holding, move to an opening between
  blockers and line up with the intended target. Release along the ship's
  fixed heading. Repeat as the course and enemy attacks advance.
- Entry and exit: start with the first Stage 1 READY over the industrial
  deck. End upon regained control in the water stage after the first
  clear. The sampled route does not lose a ship in this interval.
- Included: live course progression, fixed heading, tap versus hold
  and release, time-dependent wave power, nose cue, moving barriers
  and their gaps, pickup side pods, finite typed bomb use, independently
  removed boss guns and credited clear.
- Excluded: maximising the full-credit score, exact charge frame
  thresholds and damage values, repeat-credit and checkpoint outcomes,
  two-player switches and the separate AES, Neo Geo CD, Mega Drive
  and PlayStation editions.
- Potential scoped module: compare how much of the first boss a charged
  pass can statefully remove using shots with and without both side pods.
- Direct-play status: no independent arcade session. Sampled muted
  background frames of an attributed MVS run and an arcade cabinet
  review, checked the arcade flyer,
  and separated advertised weapon rules from measured run events.
  Timing references identify video positions and do not specify authoritative
  simulation frame counts.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| VP-001 | NGM-051 is the 1992 Neo Geo MVS arcade release. Stage 1 advances across an isometric industrial deck while the player can reposition within the view. | Confirmed | Corroborated | High | P1, S1; W1 00:18–00:34 |
| VP-002 | A permits repeatable normal shots and a held, released wave. The arcade flyer describes four power steps determined by hold time, with no rapid fire in wave mode. It describes penetration of weak enemies. The ordinary and wave paths originate along the ship's forward heading. | Confirmed | Corroborated | High | P1, S1; W1 00:19–00:28 and 01:10–01:17 |
| VP-003 | The ready blue-white orb travels with the nose through the moving passage at about 01:04–01:11. After the ship is alongside the barrier near an open line, a blue projectile separates and advances. The nose state clears. Walls constrain the route but the flyer distinguishes wall contact from damage. No precise threshold can be inferred from the continued presence of a ready orb. | Observation | Corroborated | High | W1 01:04–01:17; W2 02:44–03:12; P1 |
| VP-004 | Collected options lead to two side pods and add outer lines of fire. The flyer also describes contact damage to enemies and screening some incoming fire. Button B spends a single stored bomb colour. The red effect is an advancing wall of fire; the sampled use removes the red stock mark while the green and blue marks remain. Separate later effects include the expanding disc and homing group. | Observation | Corroborated | High | W1 00:26–00:36, 00:47–00:52, 01:24–01:32 and 02:15–02:24; P1, S1, S2 |
| VP-005 | Snapping Turtle King has two outer weapon units. In the sampled battle one side is removed while the shell continues attacking. The other also disappears before destruction of the central body. The record shows 2,500 points per side here. No evidence that a full charge is mandatory for the boss. | Observation | Corroborated | High | W1 02:40–03:18; P1, S2 |
| VP-006 | The destroyed boss advances the run into the Stage 1 clear. W1 shows 53,550 before the clear bonus and 6,500 bonus. The water-stage opening has 60,050. No exit item is collected. | Observation | Corroborated | High | W1 03:33–03:49; S2 |

## Basic data

- Release / origin: Sammy / Aicom, 1992.
- Platform: Neo Geo MVS arcade, cartridge NGM-051.
- Mechanical family: `FAM-010`, real-time choices under uninterrupted
  route and hostile pressure.
- Primary sources:
  - **P1** [1992 arcade flyer from the International Arcade Museum](https://flyers.arcade-museum.com/videogames/show/2146),
    especially [the weapons and boss notes on the back](https://flyers.arcade-museum.com/videogame-flyers/2/viewpoint-02144-02.jpg).
    Documents four wave strengths, ordinary fire, option effects,
    wall contact and three bomb types.
  - **W1** [Replay Burners MVS run](https://www.youtube.com/watch?v=u-7mz60_whM&t=18s).
    The [uploader's arcade record](https://replayburners.blog.jp/archives/31906238.html)
    identifies MVS and fixes the witnessed run, not its physical setup.
    Timestamps refer to the 2018 60 fps upload rather than the later edit.
  - **W2** [Gekiseki Dreams cabinet review](https://www.youtube.com/watch?v=Co38lJCwYkM&t=164s),
    disclosed MVS hardware, firsthand wall passage and a second
    recording of the charge cue through the obstacle gap.
- Secondary sources:
  - **S1** [MVS catalogue record NGM-051](https://www.arcade-history.com/game/3071),
    arcade controls A and B, platform and the three bomb behaviours.
  - **S2** [Neo Geo rule and stage account](https://www.neo-geo.com/reviews/neo-reviews/viewpoint/viewpoint.html),
    corroborates side pods, bomb capacity, boss identity and the water-stage successor.
- Claim IDs: VP-001–VP-006.

## Mechanical decomposition

### Action Genes

- `ACT-161`: tap to fire directly at hostiles lined up ahead.
- `ACT-562`: move the ship along both screen axes inside the automatically
  advancing route to evade bullets, approach targets and pass gate gaps.
- `ACT-1075`: start and maintain the wave charge on the ordinary fire
  input, then release at a chosen position.
- `ACT-1076`: trigger an available stored special bomb with the separate
  control. The stored type determines the effect.
- Claim IDs: VP-001–VP-004.

### System Behaviour Genes

- `SYS-215`: flight combat continues live as attacks and targets
  meet, including pink enemy fire through the first boss.
- `SYS-794`: destroy an outer gun unit while the central encounter
  continues. The removed unit does not rejoin the next attacks.
- `SYS-2337`: resolve the held interval into one tiered forward wave
  on release. This is the main gun, independent of bomb stock.
- `SYS-2338`: equip the side pods through pickup so that player fire
  gains outside trajectories and the pods interact with enemies and shots.
- `SYS-2339`: consume a typed bomb from a bounded carried supply and
  resolve its moving, expanding or homing effect.
- Claim IDs: VP-002–VP-005.

### Constraint Genes

- `CON-974`: block passage at occupied segments of moving nonlethal
  scenery. Align with a current gap while the deck continues to scroll.
- `CON-975`: the main shot's direction is fixed to the stage-forward
  axis. Shift the whole ship to change its launch line.
- Claim IDs: VP-001–VP-003.

### Information Genes

- `INF-789`: the charged nose glow follows the ship, visibly preceding
  the blue projectile. The two images expose different weapon states.
- Claim IDs: VP-002–VP-003.

### Objective Genes

- `OBJ-288`: survive the authored first flight, defeat the Snapping
  Turtle King, accept the clear bonus and resume control in the next stage.
- Claim IDs: VP-005–VP-006.

### Time Genes

- `TIM-003`: scrolled movement, attacks and geometry continue as the
  charge is held and while the player chooses a release moment.
- Claim IDs: VP-001–VP-003 and VP-005.

## Reproducible transitions

| Before | Input or event | Observed result | Claims |
| --- | --- | --- | --- |
| The ship is in the approaching lane | Tap A or sustain it briefly | Ordinary shots form separate small projectiles. A longer hold exposes a glow at the nose | VP-001–VP-002 |
| The charge is visible and the deck is moving | Continue holding and steer around the moving crossbars | The ready orb moves with the ship without travelling away as a shot | VP-003 |
| A clear shot line becomes available past the obstruction | Release the held control | The emitted blue wave advances diagonally along the fixed forward line. The nose cue clears | VP-002–VP-003 |
| The ship carries a red, green and blue bomb | Use B for the red effect near the incoming group | A fire wall travels ahead and one red mark is consumed | VP-004 |
| The turtle boss still has side units | Land fire on the outer units and the central body | The outer guns are removed separately. The boss continues until its own defeat | VP-005 |
| The boss is defeated | Allow the clear bonus to settle | 53,550 plus 6,500 gives 60,050 at the beginning of the water stage in W1 | VP-006 |

## Strategic and experiential structure

A ready charge can be carried while steering. Keeping it loaded trades
a stream of immediate normal shots for the opportunity to release a
stronger single attack along a useful line. Since the screen moves before
and after the release, preparing before a gap is different from
waiting to begin charging after the intended target lines up. The bomb
supply and side fire provide distinct alternatives. Neither is an input
cost of the wave.

## Replay and variation

Start one single-player arcade credit. Compare firing immediately
against holding before the gated stretch. Hold the nose cue while changing
position, then release down an available line and inspect the separated
projectile. Compare the side-gun loss with the final boss settlement.
Use the clear bonus as an observed check for the evidenced run;
faster clears and different optional kills may produce other totals.

## Adjacent systems and history

The flyer describes four wave strengths but gives no frame table.
The reviewed sequence cannot time the first press from video alone.
The geometry is isometrically displayed; the packet uses its observed
planar flight, with no player camera rotation or altitude mechanic.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-161, ACT-562, ACT-1075, ACT-1076 | Direct fire, flight placement, charge release and separate bomb use |
| System Behaviour | SYS-215, SYS-794, SYS-2337, SYS-2338, SYS-2339 | Live fire, component loss, tiered wave, side pods and typed bombs |
| Constraint | CON-974, CON-975 | Gap navigation and fixed-heading main fire |
| Information | INF-789 | Nose glow for stored charge |
| Objective | OBJ-288 | Defeat the first boss and enter the successor |
| Time | TIM-003 | Live course and combat during charge |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `914` (`GAME-0001`–`GAME-0914`).
- Exact genome matches: none.
- Tied near matches: `GAME-0650` — Einhänder (`5 / 24 = 0.208333`); `GAME-0697` — Radiant Silvergun (`5 / 24 = 0.208333`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Einhänder (GAME-0650)](../a-f/einhander.md) | ACT-161, ACT-562, OBJ-288, SYS-215, TIM-003 | Both steer and fight under fixed route progress to a terminal boss. Einhänder mounts stolen weapons with separate ammunition and positioning. Viewpoint reads a held-charge cue while aligning a fixed wave shot past moving scenery. | Near, `0.208333`. |
| [Radiant Silvergun (GAME-0697)](../m-r/radiant-silvergun.md) | ACT-161, ACT-562, OBJ-288, SYS-215, TIM-003 | Both make positional shooting choices before a first boss clear. Radiant Silvergun uses simultaneous-button weapon choices, colour chains and weapon experience. Viewpoint times a single button's charged release and tracks distinct carried bomb effects. | Near, `0.208333`. |

## Taxonomy impact

Reuse six approved mechanics and add eight. The action and result of
the charged shot describe separate player and system boundaries.

## Negative results

- ACT-856 uses a charged bodily launch with chosen direction. ACT-744
  requires a homing extinguishing pulse and the corresponding fire
  suppression behaviour. Neither supplies this weapon boundary.
- CON-869 is a full-charge gate for a rocket action. The flyer documents
  multiple charged power steps here without an exact full-charge gate.
- No evidence that the moving barriers require an enemy clear or a shot to
  advance. The charged ship remains armed while flying around the observed
  gaps. No claim about every collision or invulnerability state.
- The separate bomb action cannot identify a thin-projectile tap as a
  bomb and does not prove automatic selection or a global simultaneous
  clear. The three effects have different geometry.
- The drawn depth does not show three-axis flight, aim reticles or
  camera authority. It does not meet SYS-1410's three-dimensional route.

## Delta summary

The charged attack is delayed but steerable before release. Use the nose
to tell whether the wave is still available and the gap to time release.

## New facts

- [Observation | Corroborated | High] The stored orb stays with the nose
  through a barrier approach and separates into a forward wave after
  the release (VP-002–VP-003).
- [Observation | Corroborated | High] The turtle's side guns can be lost
  before the central body, after which the clear can still be credited
  through the ordinary boss settlement (VP-005–VP-006).

## New genes

- [Observation | Corroborated | High] ACT-1075, ACT-1076, SYS-2337,
  SYS-2338, SYS-2339, CON-974, CON-975 and INF-789.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 653](../../../research/taxonomy-changes/TAXONOMY_CHANGE_653.md).

## New questions

- What minimum held intervals separate the four wave strengths on this
  commercial hardware?
- Which of the boss's angles make a charged projectile land on the side
  gun instead of the surviving main body?

## Next recommended game

- [Hypothesis | Limited | Medium] Paper Trail, iPhone Netflix Games.
- Optimisation criterion: follow one fold puzzle from its initial paper
  layout through the fold to a completed crossing.
- Expected information gain: separate changed adjacency from the avatar's
  movement after the fold.
- Backlog impact: continue Selection 086 in its approved order.

## Why this game

- [Hypothesis | Limited | Medium] The opening route shows the opportunity
  cost of firing early, before a ready shot and an open line coincide.
