---
game_id: GAME-0867
slug: steambot-chronicles
game_title: "Steambot Chronicles"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-048
    - ACT-1041
  system:
    - SYS-2266
  constraint:
    - CON-954
  information:
    - INF-751
  objective:
    - OBJ-026
  time: []
---

# Game: Steambot Chronicles — clear the beach road and confirm departure

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The model, arm names, passenger, place and controller labels are parameters.

## Analysis scope

- Version / ruleset: English North American PlayStation 2 retail disc
  SLUS-21344, published by Atlus on May 23, 2006. The recording shows the
  English Atlus build and is attributed to a physical PS2 Slim. Its disc
  revision and controller inputs were not independently verified.
- Structured target: `PLAT-PLAYSTATION-2`. The first Seagull Beach departure
  in the single-player story. Start with Vanilla and Connie already seated
  in the found Trotmobile as the first ordinary driving controls become
  available after the spoken instruction.
- Primary decision loop: use the two analogue sticks to steer and move.
  Approach debris or the obstructing boulder until the red lift indicator
  appears. Lift the eligible object with the arm control, carry it or throw
  it aside and steer through the cleared passage. At the named exit choose
  Continue to enter Egret Brook, Downstream.
- Positive terminal: the loading view names Egret Brook, Downstream, both
  riders arrive in the same vehicle and ordinary driving resumes there.
  W1 reaches the confirmation carrying the boulder. It is no longer held
  when world control resumes in the new area.
- Negative branch: a blocked approach still needs the target brought into
  reach. Driving into the boulder alone does not register arrival. The
  exit prompt offers Cancel in addition to Continue. W1 selects Continue
  and establishes no measured Cancel or return behavior.
- Excluded: the earlier shipwreck investigation and on-foot choices, the
  standalone Tutorial menu, attacks, the following ambush, refinements of
  fuel or boost tuning, later deliveries, part changes, save/reload and
  other regional discs.
- Direct-play status: no personal PS2 session. Examined frames without audio
  from the attributed NTSC English console recording. The original manual
  documents inputs and the lift cue. The frame sequence establishes the
  road, held object, confirmation and first arrival. It does not establish
  controller telemetry or exact capture revision.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| STC-001 | The scoped game is the English Atlus retail PS2 edition SLUS-21344. | Observation | Corroborated | High | P1, C1, C2, W1 title and capture attribution. |
| STC-002 | Two analogue movement channels steer the occupied Trotmobile. Movement and arm manipulation are separate. | Observation | Corroborated | High | P1 pp. 2–3, W1 about 12:38–13:07, R1. |
| STC-003 | A suitable prop within front reach becomes liftable. A red marker shows the current opportunity and the corresponding stick click addresses an arm to lift or throw. | Observation | Corroborated | High | P1 pp. 3, 24; W1 about 13:15–13:38 and 15:24–15:35. |
| STC-004 | Initial debris and the larger uphill boulder obstruct the beach route. The boulder can be raised clear of the path and carried while steering toward the exit. | Observation | Corroborated | High | W1 about 13:34–14:09 and 15:23–15:44; R1, G1. |
| STC-005 | Occupying the exit exposes a separate named Continue choice. Accepted travel loads Egret Brook and resumes ordinary driving with both occupants and without the previous boulder attached. | Observation | Direct | High | W1 about 15:42–16:09; G1 corroborates route ordering. |

## Basic data

- Release: Irem's PS2 game, North American publication by Atlus. This is the
  first beach departure in the main story with the initial machine.
- Family: `FAM-007`. Putting a loose rigid object in a carried state changes
  which part of the ground is available for traversal.
- P1: [Original North American player manual](https://steambot-chronicles.com/manual?page=4),
  Atlus booklet preserved by an independent archive. Printed pages 2–3
  document the riding controls and the lift marker. Printed page 24 covers
  lift, throw and the optional dash and jump controls.
- C1: [North American retail-disc details](https://gamefaqs.gamespot.com/ps2/924661-steambot-chronicles/data),
  English product identity, date and distinction from the PAL edition.
- C2: [NTSC-U disc catalogue and packaging](https://psxdatacenter.com/psx2/games2/SLUS-21344.html),
  independent citation for the disc ID and May date.
- W1: [Game Footage Archive's PS2 Slim recording](https://www.youtube.com/watch?v=DePp4u9rSQ4),
  which identifies its capture path and shows the English Atlus title.
  The initial vehicle instruction and beach exit were sampled from about
  12:20–16:10. No inference is made from audio.
- R1: [Contemporary GameSpot hands-on](https://www.gamespot.com/articles/steambot-chronicles-hands-on/1100-6142429/),
  a preview used to corroborate the steering and roadblock, not to establish
  final-release transition details.
- G1: [JulieSu's June 2006 release walkthrough](https://gamefaqs.gamespot.com/ps2/924661-steambot-chronicles/faqs/43159),
  Seagull Beach and Egret Brook, Downstream sections, for the debris-to-rock
  ordering and the successor location.

## Mechanical decomposition

### Action Genes

- `ACT-048` — Lift a reachable rigid obstacle, navigate with the object
  offset above the machine and release it if needed. W1 shows both lifting
  and a separate release before the final carried approach. STC-003–STC-004.
- `ACT-1041` — Combine the two side-specific stick commands to steer and
  walk one occupied two-legged machine. The manual separates movement from
  arm commands, rather than using the second stick as free camera during
  this control mode. STC-002.

### System Behaviour Genes

- `SYS-2266` — Offer a named transition at the reached exit and settle it on
  explicit confirmation. The successor restores the occupied machine under
  control without the loose obstacle attached. No global disappearance or
  return persistence is claimed. STC-005.

### Constraint Genes

- `CON-954` — Lifting a world prop is available only when a compatible prop
  is within the front reach of the vehicle's handling action. The rule does
  not supply precise thresholds. STC-003.

### Information Genes

- `INF-751` — A transient red marker above the machine identifies a current
  lift opportunity. It does not indicate that the prop is held or that
  the route is already clear. STC-003–STC-004.

### Objective Genes

- `OBJ-026` — Make the exit reachable by moving the blockers, then drive
  into the named downstream area. Moving a rock without reaching the exit
  is an intermediate success. STC-004–STC-005.

### Time Genes

- None assigned. Driving is continuous, but the scoped route does not
  expose a mandatory decision clock that settles the exit.

## Reproducible transitions

| Before | Action or read | Result and basis | Claim |
| --- | --- | --- | --- |
| Vanilla and Connie are seated in the found machine | Finish the short on-board instruction and take control | W1 names the use of both sticks. The riding view and local vehicle HUD appear. | STC-002 |
| Loose debris is ahead and the machine is within reach | Read the red marker and use the associated lift input | An eligible object leaves the ground. Relocating it opens room for the vehicle to move. | STC-003, STC-004 |
| Large rock blocks the narrow beach outlet | Approach until the lift marker appears, then lift the rock | W1 shows the boulder raised above the machine. The cleared ground can be crossed while it is still held. | STC-003, STC-004 |
| The active machine is near the opened threshold, still holding the rock in W1 | Choose Continue on the named Egret Brook prompt | The loading screen identifies the destination. W1 confirms with the rock still in the machine’s grasp after the final lift. | STC-005 |
| Egret Brook, Downstream has loaded | Observe the returned ordinary driving view | Both riders arrive in the initial machine. The beach boulder is not attached in the new area. | STC-005 |

## Strategic and experiential structure

Vehicle steering and object handling use the same controller in different
ways. The local cue permits a lift, which changes occupied space and opens a
drivable route. The player can carry the obstacle away from the aperture
rather than having to break it. A named confirmation separates reaching a
physical exit from actually committing to travel.

## Replay and variation

Use a new story on the North American release and resume at the first
vehicle control. Compare the forward-reach cue against a position just
outside reach. In the witnessed route, the boulder is raised, released
once and raised again before arriving at the prompt. Keep the alternate
Cancel branch and later returns separate from the observed positive path.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-048`, `ACT-1041` | Held prop and paired vehicle-side controls |
| System Behaviour | `SYS-2266` | Explicit region choice and resumed driving |
| Constraint | `CON-954` | Front reach and compatible loose target |
| Information | `INF-751` | Local lift opportunity indicator |
| Objective | `OBJ-026` | Newly traversable departure and physical arrival |
| Time | None | No admitted clock gate |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `866` (`GAME-0001`–`GAME-0866`).
- Exact genome matches: none.
- Tied near matches: `GAME-0112` — Human: Fall Flat (`2 / 12 = 0.166667`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0112` — Human: Fall Flat | `ACT-048`, `OBJ-026` | Both move a rigid object to make a route traversable and then reach the connected location. Human: Fall Flat drives a body and its hands through its free physics scene. The beach route uses two side-specific vehicle movement inputs, a lift marker and a named travel prompt that settles the exit. | Near, `0.166667` |

## Taxonomy impact

Reuse the established physical pickup and connected-destination definitions.
Add the paired vehicle action, forward-reach predicate, lift marker and
confirmed travel with a separate handling-state boundary. See
[Taxonomy Change 606](../../../research/taxonomy-changes/TAXONOMY_CHANGE_606.md).

## Adjacent systems and history

The optional Tutorial at the title and the first story departure have
different boundaries. Later vehicle combat, carrier attachments, deliveries
and music are outside the opening road packet. The Japanese and PAL releases
are separate evidence targets.

## Delta summary

A single machine uses paired movement commands and can alter a blocked
route through its own arms. Steering through the passage leads to an
explicitly confirmed transition and restored control in the next area.

## New facts

- STC-002 records the two analogue movement controls.
- STC-003 records the lift cue and compatible local grab.
- STC-005 records the choice and arrival separately from moving the boulder.

## New genes

- `ACT-1041` for paired side-specific walking-vehicle controls.
- `CON-954` for a front-reach handling predicate.
- `INF-751` for the current lift opportunity.
- `SYS-2266` for explicit travel and local loose-prop handoff.

## New combinations

- None. The scan found no verified proper subset.

## Taxonomy changes

- Four additions and two reuses. See
  [Taxonomy Change 606](../../../research/taxonomy-changes/TAXONOMY_CHANGE_606.md).

## Negative results

- No independent disc-revision or stick-signal verification.
- No exact lift radius, weight limit, or motion coefficient.
- No tested Cancel or return-to-beach outcome.
- No evidence that throwing away the boulder is required for departure.

## Follow-up

On an identified North American disc, compare accepting the Egret Brook
prompt with and without the carried boulder. Verify what the Cancel option
does before testing whether the object is restored on a return trip.
