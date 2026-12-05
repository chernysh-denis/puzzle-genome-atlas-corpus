---
game_id: GAME-0870
slug: rocket-robot-on-wheels
game_title: "Rocket: Robot on Wheels"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-048
    - ACT-201
  system:
    - SYS-2270
  constraint: []
  information:
    - INF-754
  objective:
    - OBJ-026
  time: []
---

# Game: Rocket: Robot on Wheels — a sheep makes the next foothold

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The sheep, vines and HoverSplat are the carriers of the local rules.

## Analysis scope

- Version / ruleset: North American English Nintendo 64 cartridge
  NUS-NSUE-USA, published by Ubi Soft in 1999. Structured target:
  `PLAT-NINTENDO-64`. W1 is attributed to the NTSC edition. The exact
  cartridge revision, hardware, inputs and save configuration are unverified.
- Packet: the first HoverSplat pedestal in Paint Misbehavin', from
  ordinary control in the entrance courtyard with sheep available to
  reaching the cap, activating the vehicle and steering off the cap.
- Primary decision loop: approach a sheep, use Rocket's short-range
  tractor beam to hold it, aim a throw toward the ivy-covered side and
  release. Check whether a normal approach can reach the attached
  sheep. If the step is too high, take hold and place it lower. Jump
  via the attached sheep to the cap, then jump into the HoverSplat.
- Success: the first activation message names the HoverSplat and
  supplies its controls. Rocket is visibly seated and drives it away
  from the cap after dismissing the message. No ticket pickup is part
  of this vehicle-access task.
- Included: reachable pickup, persistent held state, aimed release and
  its provisional guide, attachment to the vines, the reachable
  intermediate footing, the higher failed jump, and the credited
  transition from ordinary movement to vehicle control.
- Excluded: entry requirements for the entire world, collecting spare
  tokens, general vehicle driving or painting challenges after the
  first activation, other sheep routes, global attachment physics,
  alternate upgrades, and any exact jump height or input timing.
- Direct-play status: no personal Nintendo 64 session. Reviewed frame
  samples from the longplay without audio, the original booklet and an
  independent throwing demonstration. The successful path uses one
  attached sheep. Input durations and alternative shortcut eligibility
  were not independently measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| RRW-001 | The target is the 1999 North American Ubi Soft Nintendo 64 release, NUS-NSUE-USA. | Observation | Corroborated | High | P1 cover, C1, W1 attribution. |
| RRW-002 | A near eligible body enters the held state via Rocket's tractor beam. Holding is distinct from taking aim and committing the throw. The preview can change while the sheep remains held. | Observation | Corroborated | High | P1 printed pp. 8–9. W1 20:40–20:45. W2 3:20–3:38. |
| RRW-003 | A sheep deposited against the vines remains attached as a prospective support. Height still matters: the observed jump to the higher position returns Rocket to the courtyard. A lower attachment gives contact footing. | Observation | Corroborated | High | W1 20:41–20:46, first and second local attempts. S1, G1. |
| RRW-004 | Rocket jumps from the lower attached sheep to the cap. A separate jump into the HoverSplat produces its activation message and vehicle control. | Observation | Corroborated | High | W1 20:45–20:55. G1 corroborates the intended route. |

## Basic data

- P1: [Original North American instruction booklet](https://manuals.plus/m/dc78f76f5f2ea4a46318ef69ce79e54cf496fdbd11f6c2a2d828b2196262bd91.pdf#page=6).
  The booklet identifies the cartridge and distinguishes pickup, a held
  object, throw aim, throw commitment, cancellation and dropping.
- C1: [North American release listing](https://gamefaqs.gamespot.com/n64/198506-rocket-robot-on-wheels/data),
  which identifies NUS-NSUE-USA and the regional edition. Release catalogues
  differ on the day, so the version is identified by year and cartridge code.
- W1: [LongplayArchive's attributed NTSC capture](https://www.youtube.com/watch?v=Avz_ZrKmMak&t=1235s).
  The Paint Misbehavin' chapter begins at 20:35. The courtyard,
  placements, successive jumps, activation and drive-off occur in the
  first twenty seconds of that chapter.
- W2: [Independent throwing demonstration](https://www.youtube.com/watch?v=5L8Gg90yJZM&t=200s),
  sampled to confirm the visible aim arc for a held sheep in the same
  level. This speedrun route is not the basis for route completion.
- S1: [Nintendo 64 screenshot of the sheep on brambles](https://www.mobygames.com/game/3789/rocket-robot-on-wheels/screenshots/n64/170243/).
- G1: [Jamie's 2000 walkthrough](https://gamefaqs.gamespot.com/n64/198506-rocket-robot-on-wheels/faqs/6610),
  its Paint Misbehavin' and vehicle sections for the intended sheep-to-HoverSplat route.
- Family: `FAM-007`. Player-directed release and compatible surface
  contact turn a movable body into support that changes the available route.

## Mechanical decomposition

### Action Genes

- `ACT-048` — Acquire the sheep at handling distance and use its held
  state to choose the approach. Release the same body toward the
  pedestal. The sheep is a portable body in this task, with no
  opponent throw or damage objective. RRW-002.
- `ACT-201` — Jump into the reached vehicle and gain direct steering
  authority. The first control message precedes the witnessed move
  away from the cap. Later paint use is outside the packet. RRW-004.

### System Behaviour Genes

- `SYS-2270` — Contact between the released sheep and compatible vines
  retains it on the face as support at that placement. Adhesion does
  not ensure that the resulting step is within reach. A lower
  placement supports the two-jump climb. RRW-003–RRW-004.

### Constraint Genes

- None added. The booklet's near pickup condition and variable jump
  input are recorded as action and reach parameters. The branch supports
  a local reach distinction without establishing numerical thresholds.

### Information Genes

- `INF-754` — Aim mode shows a provisional arc before release. The
  illustrated path helps place the sheep toward a surface rather than
  committing the throw by entering aim mode. RRW-002.

### Objective Genes

- `OBJ-026` — Create a reachable intermediate surface, reach the
  vehicle on the raised cap and demonstrate its activation. Merely
  leaving a sheep on the vines has no local completion message. RRW-003–RRW-004.

### Time Genes

- None assigned. The task settles by position and active control.
  The media times identify observations, with no timed success claim.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| A free sheep is within tractor-beam reach | Press B close enough to pick it up | A movable body is held and can be brought to the pedestal. The booklet states that releasing B keeps the body held. | RRW-002 |
| The sheep is held | Bring up throw aim, adjust it, then commit the throw | The separate pre-release cue helps choose the contact point. The sheep can leave the held state and attach to the vines. | RRW-002, RRW-003 |
| The higher sheep is attached | Attempt the approach jump used in W1 | This attempted jump falls back to the courtyard. It does not credit reaching the top. | RRW-003 |
| Rocket is back beside the high placement | Take hold and send the sheep onto a lower part of the vine face | W1 shows a lower attached body usable as contact footing. | RRW-003 |
| The sheep protrudes within reach on the face | Jump onto it and then to the cap | The underside position becomes a traversable chain of two jumps. Rocket reaches the parked vehicle. | RRW-003, RRW-004 |
| Rocket is on the cap with the vehicle unoccupied | Jump into it, dismiss the explanation and steer | The game names the HoverSplat activation and Rocket drives it off the cap. | RRW-004 |

## Strategic and experiential structure

Treat attachment and usable support as separate checks. A high placement
can lower the remaining climb while making the first jump fail. Moving the
intermediate step lower can make both jumps feasible at once. The visible
arc supports choosing a contact point. The player can compare the resulting
attached height against the robot's reach before committing another jump.

## Replay and variation

Enter Paint Misbehavin' and locate the raised vehicle at the entrance
courtyard. Use one sheep on the face and compare W1's first placement,
failed approach and lower foothold. This evidence establishes the witnessed
heights qualitatively. Other approaches, an unassisted route and a jump
without any previously acquired upgrades remain untested.

## Adjacent systems and history

The booklet distinguishes ordinary jumps and a later spring upgrade.
W1 shows the available movement in this visit. The packet does not
isolate which upgrades have already been obtained. A vehicle can also
present further uses after boarding. The terminal here is the
displayed first activation and witnessed direct control.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-048`, `ACT-201` | Hold and throw a sheep, then enter and steer the HoverSplat |
| System Behaviour | `SYS-2270` | Contact adhesion gives a locally placeable foothold |
| Constraint | None | Pickup and jump reach remain scoped action parameters |
| Information | `INF-754` | Trajectory before release |
| Objective | `OBJ-026` | Reach the cap and confirm vehicle control |
| Time | None | No timed completion rule |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `869` (`GAME-0001`–`GAME-0869`).
- Exact genome matches: none.
- Tied near matches: `GAME-0867` — Steambot Chronicles (`2 / 9 = 0.222222`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0867` — Steambot Chronicles | `ACT-048`, `OBJ-026` | Both manipulate a loose body and reach a newly traversable destination. The Trotmobile moves a blocker out of the travel line and then confirms transport. Rocket sends a body into the travel line as a new elevated foothold and activates the vehicle on the reached cap. | Near, `0.222222` |

## Taxonomy impact

Reuse holding and releasing a portable body, switching into a controllable
vehicle, and reaching an altered route's destination. Separate the
throw preview and adhesive footing in
[Taxonomy Change 609](../../../research/taxonomy-changes/TAXONOMY_CHANGE_609.md).

## Delta summary

One sheep can bridge two separate jump heights if its attached position
is usable. First vehicle access supplies the credited terminal.

## New facts

- RRW-002 distinguishes the held state, aim and release.
- RRW-003 records one unsuccessful high approach and the lower foothold.
- RRW-004 records separate boarding and direct vehicle movement.

## New genes

- `SYS-2270` and `INF-754`.

## New combinations

- None. The scan found no verified proper subset.

## Taxonomy changes

- Two additions and three reuses. See
  [Taxonomy Change 609](../../../research/taxonomy-changes/TAXONOMY_CHANGE_609.md).

## Negative results

- No tested global attachment surface list or measured takeoff threshold.
- No independent capture of cartridge revision, controller signals or save state.

## Follow-up

Test pickup, release and failed contact with a neighboring bare
surface in the same courtyard. Check the reach envelope without prior
jump upgrades before claiming a minimum path.

## Next recommended game

- [MULLET MADJACK](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_080.md)
  shifts from constructed footing to the replenishment of a live
  time reserve on Xbox Series X|S.
