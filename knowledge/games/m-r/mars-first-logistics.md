---
game_id: GAME-0984
slug: mars-first-logistics
game_title: Mars First Logistics
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1127
    - ACT-1128
  system:
    - SYS-036
    - SYS-1118
    - SYS-2433
    - SYS-2434
  constraint: []
  information:
    - INF-825
    - INF-826
  objective:
    - OBJ-014
  time: []
---

# Game: Mars First Logistics — Build a servo lifter and deliver the watering can

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The first delivery couples workshop configuration to live contact. One
servo turns a flat lifting finger through the handle of a loose can.
The destination accepts the can while the rover still supports it.

## Analysis scope

- Version / ruleset: full Windows Steam 1.0 release, September 25, 2025
  (app 1532200, `PLAT-WINDOWS-PC`). Scope follows the 1.0 launch-window
  keyboard and mouse recording. Its exact installed binary and hardware
  are unverified.
- Entry: the first watering-can contract is active. Approach Habitat
  with the four-wheel Basic Rover. Locate the detached green can at the
  pickup kiosk and open the vehicle editor when the game offers the
  Watering Can Lifter blueprint.
- Primary decision loop: build the supplied design to fit one servo
  and a flat lifting finger to the rover. Restore live control, place
  the finger through the can's loop handle, then rotate it upward
  to pick up the can. Steer the laden rover to the Greenhouse and
  guide the can into the marked receiving volume.
- Exit: the receiving volume accepts the can while it is supported.
  The can disappears, the interface reports 30 funds earned and
  opens the crate contract. Stop before starting the crate delivery.
- Included: alternate vehicle design and deployment, local drive and
  servo controls, contact-based load support, travel with the load,
  marked receiving volume, automatic contract credit and the immediate
  reward and next-contract notice.
- Excluded: custom alternative builds, unrelated outpost fast travel,
  optional recovery actions, later tools and deliveries, custom input
  logic, co-op and pre-release variants.
- Direct-play status: no independent Windows session. R1 shows
  the build and handoff in launch-window PC footage. Steam and Shape
  Shop identify full release and the editor and physics rules. The
  exact receiving collider and unobserved failure thresholds are unknown.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MFL-001 | Shape Shop's full Windows Steam 1.0 release followed Early Access on September 25, 2025. | Confirmed | Corroborated | High | P1, P2 |
| MFL-002 | Habitat has a loose watering can near its marked pickup. The offered Watering Can Lifter entry can be built in the editor and replaces the working rover layout with the servo-and-finger design. | Confirmed | Direct | High | R1 |
| MFL-003 | The fitted Servo exposes forward and reverse input on channel 1. The player lines its rigid finger up with the can's handle and rotates it, lifting the can on physical support. | Confirmed | Corroborated | High | P1, R1 |
| MFL-004 | The can hangs on the tool while direct wheel control brings the rover from Habitat to Greenhouse. The drop-off is marked independently of the rover. | Confirmed | Direct | High | R1 |
| MFL-005 | Entering the Greenhouse volume with the required can still on the tool triggers visual acceptance, removes the can, reports 30 funds earned and offers Deliver Crate. | Confirmed | Direct | High | R1 |

## Basic data

- Release / origin: developed by Shape Shop and published by Shape Shop
  and Outersloth.
- Mechanical family: `FAM-007`, physics and object manipulation.
  The required load is supported in the world by a tool shaped to fit
  its handle. The receiver tests the location of the physically moved load.
- Primary sources:
  - **P1** [Steam product page](https://store.steampowered.com/app/1532200/Mars_First_Logistics/),
    release date, platform, developer and publisher, functional parts and
    physics-dependent delivery.
  - **P2** [Shape Shop's 1.0 announcement](https://steamcommunity.com/games/1532200/announcements/detail/532110628895064195),
    with [archived announcement text](https://steamdb.info/patchnotes/20107821/).
    Dates the full launch and documents fitted part controls. Later
    virtual-port automation is outside this starting delivery.
- Recorded play:
  - **R1** [MazaVS, 1.0 gameplay for PC](https://www.youtube.com/watch?v=yJF8h2bRfLE&t=65s).
    At 1:05 the Basic Rover reaches the Habitat pickup. About 1:12–1:20
    shows the blueprint and deployed build. At 1:23–1:36 the capture shows
    the highlighted servo and the finger supporting the can. At
    2:03–2:10 the marked Greenhouse zone accepts the load and pays out.

## Mechanical decomposition

### Action genes

- `ACT-008`: steer the single active remote rover locally. The
  player controls the approach angle at the handle and movement
  carrying the can across the ground.
- `ACT-1127`: explicitly build the offered Watering Can Lifter
  blueprint in the editor. Selecting or viewing its preview by itself
  does not place the assembly in the active world.
- `ACT-1128`: command the fitted servo forward or reverse independently
  of driving. Vehicle pose and finger angle can be corrected separately.

### System behaviour genes

- `SYS-036`: both machine and payload remain physical bodies. Load
  movement continues with geometry, gravity and contact during traversal.
- `SYS-1118`: the instantiated parts determine what the rover can do.
  The fitted hinge makes the new arm an independently movable tool.
- `SYS-2433`: with the rigid finger through the opening, the top of
  the loop bears on it when raised. The can can hang and shift on that
  support. No enclosing jaws or carried inventory are visible.
- `SYS-2434`: after the receiver accepts the required cargo, it
  removes the delivered object, settles the funds award and exposes
  the next contract. These consequences follow the delivery test.

### Information genes

- `INF-825`: the live control overlay highlights the actual fitted
  servo, names its forward and reverse actions, and shows the selected
  control channel.
- `INF-826`: the two site indicators identify the required cargo at
  the pickup and the physical volume where it will be accepted.

### Objective genes

- `OBJ-014`: settle this delivery by moving the one designated can
  inside the Greenhouse receiver. Reaching the station with an empty
  rover would leave the essential payload condition unsatisfied.

## Reproducible transitions

| Before | Move or event | After | Evidence |
| --- | --- | --- | --- |
| Basic Rover at Habitat, watering can loose | Open editor, choose the supplied lifter and use Build blueprint | One connected four-wheel assembly with inclined support, servo and lifting finger is available to drive | MFL-002 |
| Lifter on the ground, can tipped near pickup | Steer into alignment and use the servo to send the finger through the handle | Rigid finger intersects the open loop space without enclosing the can body | MFL-003 |
| Finger through the handle | Rotate the finger up and keep it supporting the loop | The can leaves the ground and hangs on the finger | MFL-003 |
| The rover supports the can | Drive toward the Greenhouse and steer the load into its marked volume | The receiver flashes and the can clears from the scene while the tool remains raised | MFL-004–MFL-005 |
| The required cargo has been accepted | Finish automatic contract settlement | The game reports 30 funds earned and opens Deliver Crate | MFL-005 |

## Strategic and experiential structure

The tool choice changes the contact available later. The flat base
can approach the can, while the built lifter places a separately
commanded rigid finger at a usable height. Actual pickup still
depends on the handle alignment. The player then preserves support
through motion and positions the load, with the station arrival
and delivery recognised separately.

## Replay and variation

Start a new solo game with the 1.0 starting tutorial and accept Deliver
Watering Can. At the Habitat pickup, open the editor, select the named
lifter under Blueprints and build it. Return to driving. Use the fitted
servo controls to align the finger and use the rover's steering to put
it through the open handle. Raise the finger and check the can no
longer touches the pad. Drive to the Greenhouse, using a path that
keeps the load on the arm. Align the can inside the stripe-marked
volume. Do not manually drop it to reproduce the observed acceptance.

If the opening is missed, the finger can continue rotating without
supporting the load. Adjust the rover position or servo angle before
trying to transport it. The recorded run does not measure the exact
limits of eligible docking, collision, angle or retention.

## Adjacent systems and history

Other tools can be built from available parts. Their legality and
mechanics, later official automation, persistent blueprint libraries
and long-distance infrastructure do not enter this delivery signature.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-1127, ACT-1128 | Drive the rover, build the blueprint and operate the fitted joint |
| System Behaviour | SYS-036, SYS-1118, SYS-2433, SYS-2434 | Body dynamics, operational parts, physical support and contract settlement |
| Information | INF-825, INF-826 | Servo channel and input directions, cargo and receiver markers |
| Objective | OBJ-014 | Deliver the designated watering can to its receiver |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `983` (`GAME-0001`–`GAME-0983`).
- Exact genome matches: none.
- Tied near matches: `GAME-0423` — Banjo-Kazooie: Nuts & Bolts (`3 / 17 = 0.176471`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Banjo-Kazooie: Nuts & Bolts (GAME-0423)](../a-f/banjo-kazooie-nuts-and-bolts.md) | OBJ-014, SYS-036, SYS-1118 | Both let attached functional parts change how a driven vehicle moves a physics payload to a receiver. Banjo uses a scoop or trolley to push three hot rocks into water before a time limit. The rover instantiates a lifter, inserts the finger through one handle, carries the can and earns funds when the marked receiver accepts it. | Near, `0.176471`. |

## Taxonomy impact

- Add six genes and reuse four. See
  [Taxonomy Change 720](../../../research/taxonomy-changes/TAXONOMY_CHANGE_720.md).

## Negative results

- Installing the lifter does not automatically attach the cargo.
- The can is not carried in inventory or closed between moving jaws.
- The footage shows acceptance from the tool, without a required
  manual unloading command.
- Fast-travel unlock and delivery credit are separate events.

## Delta summary

Blueprint installation creates a usable servo tool, physical alignment
makes it support the cargo, and an independent receiver accepts that
cargo for settlement. Each boundary is visible in one continuous delivery.

## New facts

- [Confirmed | Direct | High] The named blueprint changes the live
  rover from a simple chassis into a lifting vehicle (MFL-002).
- [Confirmed | Direct | High] The can is still on the arm at acceptance.
  The result pays 30 funds and exposes the next contract (MFL-005).

## New genes

- [Observation | Corroborated | High] `ACT-1127`, `ACT-1128`,
  `SYS-2433`, `SYS-2434`, `INF-825` and `INF-826`.

## New combinations

- None.

## Taxonomy changes

- [Taxonomy Change 720](../../../research/taxonomy-changes/TAXONOMY_CHANGE_720.md)

## New questions

- Which other fitted tool geometries can keep the same handle
  supported during rougher traversal?
- Does each later destination allow acceptance while the carrier
  retains physical support?
