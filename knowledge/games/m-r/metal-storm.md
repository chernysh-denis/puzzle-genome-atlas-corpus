---
game_id: GAME-0943
slug: metal-storm
game_title: "Metal Storm"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1095
  system:
    - SYS-036
    - SYS-2374
  constraint:
    - CON-113
  information: []
  objective: []
  time:
    - TIM-003
---

# Game: Metal Storm — Cross the Stage 1 spikes by landing on the ceiling

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The flip changes the fall direction while the stage keeps its shape.
Crossing the spike strip still requires safe contact with the ceiling.

## Analysis scope

- Version / ruleset: original full English North American Nintendo
  Entertainment System cartridge, released in February 1991. Begin
  a Normal game with the original default controls.
- Structured analysis target: `PLAT-NINTENDO-ENTERTAINMENT-SYSTEM`.
  Use the original Irem America cartridge. The Japanese Famicom
  edition and the 2019 English reissue use a different default input
  and are separate targets.
- Entry: Stage 1-1, after reaching the raised orange block via the
  staggered approach platforms before the floor spike strip. Enter
  the scoped transfer without a Gravity FireBall or armour. The
  preceding fights can be cleared during setup.
- Primary decision loop: inspect the orange starting ledge, the
  fixed spikes below and the reachable ceiling above. Jump if
  needed to put the mech on the clear side of the ledge. Use Up + A
  to direct the fall upward. After contact, walk to the right on the
  ceiling until beyond the spikes.
- Exit: the mech has stable ceiling footing past the spike strip.
  For the reversal check, wait until an ordinary floor surface is
  below before using Down + A. The Stage 1-2 reactor battle is
  outside the boundary.
- Included: direct movement and takeoff, upward and downward
  gravity selection, timed fall and contact, the shared response
  of susceptible patrols, fixed spikes and the live stage clock.
- Excluded: exact jump heights and lockout frames, midair repeat
  sequences, equipment-assisted invulnerability, armour, the boss,
  stage completion, passwords, Expert and later gravity shutters.
- Direct-play status: no independent NES cartridge session. The
  original Irem booklet and Nintendo's contemporary illustrated guide
  establish the controls, hazards and transfer. North American route
  references corroborate the opening geometry. Exact input frames and
  play on hardware were not verified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MS-001 | Irem's original North American NES edition shipped in February 1991. The later Japanese ruleset has a different default flip input. | Confirmed | Corroborated | High | P1, P3 |
| MS-002 | An ordinary A press jumps. The length of the press affects height. Up + A sets upward gravity and Down + A restores downward gravity in the scoped edition. A flip can also take effect during a jump. | Confirmed | Direct | High | P1 pp. 5, 7, 11, P2 |
| MS-003 | After reversal the mech actually falls toward the upper support and can walk on its underside after landing. Susceptible corridor drones also respond to the changed direction. The corridor and spike arrangement stay fixed in the scoped section. | Confirmed | Corroborated | High | P1 pp. 7, 11, P2, S2 |
| MS-004 | Stage 1-1 leads from staggered platforms to the raised orange block above or before a floor spike strip. The normal route reverses to the ceiling to bypass that strip. Contact with the visible spikes ends the unprotected pass through the obstacle. | Observation | Corroborated | High | P2, S1 |
| MS-005 | The ordinary passage accepts movement during live falling and the bounded stage timer. Landing on the ceiling does not pause movement or make the floor safe for an immediate return. | Confirmed | Corroborated | High | P1 pp. 5–7, P2, S1–S2 |

## Basic data

- Release / origin: Tamtex, published by Irem America for Nintendo
  Entertainment System in North America in 1991.
- Platform: full original North American NES Game Pak with the
  original direction-plus-jump controls.
- Mechanical family: `FAM-014`, world topology and perspective. The
  different gravity orientations make opposite faces navigable within
  unchanged geometry.
- Primary sources:
  - **P1** [Irem America instruction booklet](https://www.thegameisafootarcade.com/wp-content/uploads/2017/02/Metal-Storm-Game-Manual.pdf),
    printed pp. 5–7 and 11–12 on controls, live countdown, airborne
    flips and stage context.
  - **P2** [Nintendo Power, no. 22, March 1991](https://fliphtml5.com/zrdmcs/nadc/),
    the Gravity Control and Pluto Base entrance sections, illustrating
    the spike bypass, upward fall and susceptible patrols.
  - **P3** [Licensed Retro-Bit release timeline](https://www.retro-bit.com/metal-storm/),
    North American date and documented separation from the Japanese
    rules and their reissue. The product on that page is the reissue.
- Secondary sources:
  - **S1** [Normal-mode NES walkthrough](https://gamefaqs.gamespot.com/nes/587450-metal-storm/faqs/39084),
    Stage 1-1 from the staggered platforms to the orange block and
    ceiling path above spikes.
  - **S2** [8 Bit Horse controls and mechanics account](https://8bithorse.blogspot.com/2011/04/metal-storm.html),
    reversal for the mech and eligible enemies, unchanged facing
    possibilities and the scope of the standard NES controls.
- Claim IDs: MS-001–MS-005.

## Mechanical decomposition

### Action Genes

- `ACT-008`: align with the approach ledge, move across the floor or
  ceiling and apply lateral correction during the transfer.
- `ACT-1095`: commit either vertical gravity direction with a
  distinct direction-plus-jump chord. Separate it from pressing
  jump alone.
- Claim IDs: MS-002, MS-005.

### System Behaviour Genes

- `SYS-036`: the body progresses through a continuous arc under
  acceleration and stops in support upon eligible surface contact.
- `SYS-2374`: one reversal changes the active vertical field for the
  mech and susceptible corridor drones while fixed terrain stays in
  position. The new support is the reachable face in the fall direction.
- Claim IDs: MS-002, MS-003, MS-005.

### Constraint Genes

- `CON-113`: contact with the visible floor spikes ends the
  unprotected attempt through the crossing before the safe side can
  be reached.
- Claim IDs: MS-004.

### Information Genes

- No separate gene. The row of spikes and the reach of the ceiling are
  the authored geometry of this route. No target-lock display is asserted.

### Objective Genes

- No separate authored objective trigger is asserted at the edge of the
  strip. Crossing it on stable support is the exit of the analysis.

### Time Genes

- `TIM-003`: the position, collision possibilities and stage clock
  continue to advance during the live input window.
- Claim IDs: MS-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The mech is on a safe orange approach block in normal gravity | Press A as a normal jump while steering clear of the block edge | The mech rises on a jump arc. Without reversal, its fall is still downward | MS-002, MS-003 |
| The upper face is reachable and the floor route leads into spikes | Commit Up + A | The field points upward. The mech travels through the intervening space toward a possible support | MS-002, MS-003 |
| An eligible patrol survives in the corridor | Reverse gravity with a clear lateral lane | The patrol and the player are both affected. Fixed terrain and mounted obstacles retain their positions in the scoped section | MS-003 |
| The inverted mech reaches the solid ceiling | Let it contact the upper support and move right along it | The ceiling carries the mech above the unchanged floor spikes | MS-003–MS-005 |
| The mech is over the spike strip with its downward route exposed | Let a downward fall contact the spikes in an unprotected trial | The pass fails before the crossing completes | MS-004 |
| The mech is supported past the spikes and clear of the hazardous tiles | Use Down + A with clear floor below | Ordinary downward acceleration returns and the mech can settle onto the floor | MS-002–MS-005 |

## Strategic and experiential structure

The upward command selects a field direction. The result depends on
the surfaces and actors along the fall. A safe crossing therefore uses
two different checks: a clear transfer to the ceiling and enough
ceiling travel to clear the spike strip before restoring normal down.
An eligible patrol can enter the transfer lane when the shared field
changes, so the near side and far side are both relevant.

## Replay and variation

Use the original North American release and begin a Normal game.
Climb the staggered platforms to the orange approach block.
For a controlled comparison, observe where an ordinary jump
would land without changing gravity. In the crossing pass, move
clear of the block's edge and use Up + A to reach the ceiling.
Follow the support from above the visible spikes until they are
behind the mech. Try the opposite chord with safe floor underneath
in a separate pass. If testing a drone's response, leave a patrol
active and keep adequate lateral room. The guides describe different
midair switching limits, so the replay does not depend on a second
flip during the same transfer.

## Adjacent systems and history

The original booklet describes directional platforms, different
weapons and the Gravity FireBall's separate attack on a flip.
Later stages use a flip to operate barriers. Those rules are distinct
from using a fixed overhead face in this crossing.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-1095 | Move or jump locally and choose one of two fall directions |
| System Behaviour | SYS-036, SYS-2374 | Resolve the fall and apply the shared vertical field to eligible moving actors |
| Constraint | CON-113 | Visible spikes terminate an unprotected pass |
| Information | None | Visible geometry gives route context |
| Objective | None | Safe footing past the strip is the boundary of the analysis |
| Time | TIM-003 | Falling, movement and the stage clock continue in real time |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `942` (`GAME-0001`–`GAME-0942`).
- Exact genome matches: none.
- Tied near matches: `GAME-0391` — Uncharted 2: Among Thieves (`3 / 8 = 0.375000`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Uncharted 2: Among Thieves (GAME-0391)](../s-z/uncharted-2-among-thieves.md) | ACT-008, SYS-036, TIM-003 | Both keep body motion and local input live during a precarious traversal. Drake chooses handholds as authored parts of a suspended train shift. The mech chooses which way to fall and can use a stable ceiling above a fixed floor hazard. | Near, `0.375000`. |

## Taxonomy impact

- Add `ACT-1095` for a directional chord that selects one of two
  opposed gravity directions, and `SYS-2374` for the shared vertical
  reversal with fixed terrain. See
  [Taxonomy Change 679](../../../research/taxonomy-changes/TAXONOMY_CHANGE_679.md).
- Reuse four earlier genes. Earlier signatures remain unchanged.

## Negative results

- `ACT-097` requires selecting an orthogonal surface to establish the
  gravity normal. `ACT-618` has a deliberate aiming and float phase.
  This control assigns one of two vertical directions directly.
- `SYS-1222` isolates a change to the controlled body. Corridor drones
  are affected here too. `SYS-125` requires surface selection and
  its corresponding world frame, outside this two-direction selector.
- No verified combination is a proper subset of the signature.

## Delta summary

The same room offers two routes depending on which face can serve
as ground. The chosen flip starts the transfer. Contact and subsequent
movement across the underside complete the bypass.

## New facts

- [Confirmed | Direct | High] The original controller sets opposite
  gravity directions with distinct chords. A normal jump still resolves
  along the current gravity field (MS-002).
- [Observation | Corroborated | High] The ceiling route passes above
  fixed Stage 1 spikes, and eligible corridor patrols respond to the
  same reversal (MS-003, MS-004).

## New genes

- [Observation | Corroborated | High] Isolated directional admission
  of a binary reversal and the shared fall it produces.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_679` records
  the two new rules and the differences from earlier gravity genes.

## New questions

- Which enemy types ignore reversal in later stages?
- Which releases and input states permit an immediate midair second reversal?

## Next recommended game

- [Hypothesis | Limited | Medium] Tiny Bookshop, full Nintendo Switch release.
- Optimisation criterion: preserve the approved platform and era rotation.
- Expected information gain: distinguish selection of a book from
  the outcome of the customer recommendation.
- Backlog impact: continue Selection 089 at its second game.

## Why this game

- [Hypothesis | Limited | Medium] The first spike strip makes the input,
  change in acceleration and final supported crossing separately visible.
