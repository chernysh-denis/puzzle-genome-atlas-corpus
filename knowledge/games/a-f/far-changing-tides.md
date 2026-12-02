---
game_id: GAME-0780
slug: far-changing-tides
game_title: "FAR: Changing Tides"
analysis_status: reviewed
reviewed: 2026-11-30
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-085
    - ACT-968
  system:
    - SYS-036
    - SYS-2112
    - SYS-2113
  constraint:
    - CON-913
  information:
    - INF-192
    - INF-679
  objective:
    - OBJ-390
  time:
    - TIM-003
---

# FAR: Changing Tides

## Analysis scope

- Version / ruleset: the commercial Xbox One base game released on
  1 March 2022. English single-player opening, pre-engine sailing leg.
  Original Xbox One hardware, installed revision and controller timing
  have not been authenticated. The closest filmed console witness
  is a release-era Xbox Series S copy under Smart Delivery.
- Structured analysis target: `PLAT-XBOX-ONE`. See
  [platform metadata](../../platforms/games.json).
- Entry: Toe is aboard with the wind rig available. Start with the
  sail driving the ship toward the first low steel bridge on the
  open-water approach to the sawmill, after the earlier scrap obstruction.
- Primary decision loop: read wind and the approaching overhead span.
  Move to the sail controls, release the sail from its catch, and use
  the mast control to lower the rig. Let the hull glide beneath the
  fixed bridge. Once the rig has cleared the far side, raise the
  mast, hoist the sail separately, secure it and adjust its angle.
- Positive exit: the same ship is beyond the overhead span and sails
  again under restored wind drive, before arriving at the sawmill.
- Negative branch: the raised rig takes up more vertical space and
  risks hitting the span. Lowering it is a change to the boat's
  clearance, not an opening of the bridge. No raised-rig collision
  trace or damage threshold is asserted in the studied positive routes.
- Included: directly moving Toe between deck points, the mast and
  sail-angle controls, hooking and releasing the sail, current wind
  feedback, propulsion, drawdown of momentum, rig height and passage.
- Excluded: first module installation, the earlier scrap obstruction,
  sawmill puzzle, repairs, engine and fuel, diving equipment, submerged
  operation, later bridges, optional achievements and exact hydrodynamics.
- Direct-play status: no local game launch or controller trial. The
  release listing, developer account and independent walkthroughs were
  inspected. Video evidence was checked in background stills with audio off.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| FCT-001 | Xbox released the commercial base game on Xbox One and Xbox Series consoles through Smart Delivery on 1 March 2022. | Confirmed | Corroborated | High | P1, P2 |
| FCT-002 | Toe moves to and operates reachable ship fixtures. A physical control changes mast incline. The separate sail rope is pulled down and secured, and it can be released again. | Confirmed | Corroborated | High | P3, R1, R2; W1 12:51–12:59, 13:35–13:54; W2 8:54–9:27 |
| FCT-003 | The set fabric captures the wind according to its angle. A separate rig lever changes that angle, and mast-side visual cues expose wind and trim rather than requiring internal physics measurements. | Observation | Corroborated | High | P3, R1; W1 12:18, 12:42, 13:54–14:06; W2 8:38–8:54, 9:26–9:38 |
| FCT-004 | With the sail released and the mast lowered, the hull stays afloat and moves forward under the fixed bridge on carried motion. Compact rig height gives clearance rather than issuing a bridge command. | Confirmed | Corroborated | High | R2; W1 12:59–13:22; W2 9:02–9:10 |
| FCT-005 | Forward passage leaves the vessel and its controls available. Erecting the mast and setting the sail are separate actions on the far side, where wind-driven travel resumes. | Confirmed | Corroborated | High | P3, R2; W1 13:18–14:06; W2 9:10–9:38 |
| FCT-006 | The high rig has an overhead collision risk. Neither traced crossing establishes a damage amount, stopping threshold or recovery rule for a failed high approach. | Observation | Corroborated | Medium | R2, R3; W1 12:51–13:16; W2 8:54–9:14 |

## Basic data

- Developer: Okomotive. Publisher at launch: Frontier Foundry.
- Target: commercial Xbox One base game, English single player.
- Mechanical families: physics and object manipulation (`FAM-007`),
  real-time system pressure (`FAM-010`), and ordered dependency
  sequencing (`FAM-017`).
- Sources checked 2026-11-30.

### Sources and limits

- P1. [Xbox product record](https://www.xbox.com/en-US/games/store/far-changing-tides/9N29VZ9LRNNQ).
  Lists the commercial Xbox One game, developer, publisher and date.
- P2. [Xbox release announcement](https://news.xbox.com/en-us/2022/03/01/far-changing-tides-is-now-available-for-xbox-one-and-xbox-series-xs/).
  Distinguishes the Xbox One and Series versions delivered through
  the same product. It does not authenticate the recordings' builds.
- P3. [Okomotive's launch-day sail design account](https://news.xbox.com/en-us/2022/03/01/designing-the-sails-in-far-changing-tides/).
  Establishes the mast actuator, independent sail hoist and
  angle-dependent wind capture. Later optimisation and the exact
  interval for auxiliary sails are outside this record.
- R1. [Learning to Sail route](https://intoindiegames.com/walkthroughs/far-changing-tides-walkthrough-part-3-learning-to-sail/).
  Describes the rope catch, the trim control and the mast flag and
  coloured trim reference. The route was checked against footage.
- R2. [First bridge and sawmill route](https://intoindiegames.com/walkthroughs/far-changing-tides-walkthrough-part-4-sawmill/).
  Identifies releasing the hook and lowering the mast separately;
  the sawmill itself is beyond the scoped exit.
- R3. [Sawmill approach witness](https://www.neoseeker.com/far-changing-tides/Sawmill).
  Independently warns about sail and mast strikes on the approach.
  It separates the earlier wreck and the bridge; no exact damage
  quantification is inferred from its description.
- W1. [Dreamaise's launch-era Xbox Series S capture](https://www.youtube.com/watch?v=YmSmjup24dY).
  The uploader identifies Series S, not Xbox One hardware. At
  12:18 the sail is carrying the ship, at 12:51 the bridge is
  close and the rig is still high, and by 12:54 the loose cloth
  is low while the mast is still erect. At 12:59 the mast is
  rotating down. At 13:04 to 13:10 the ship moves through the
  span with the mast low. By 13:18 it has cleared on the
  far side. At 13:36 the mast is upright and the canvas is
  still down. At 13:54 canvas is up again. The trip continues.
- W2. [Search Games' launch-week full walkthrough](https://www.youtube.com/watch?v=eXSVkNm4ZO0).
  The uploader links the Steam edition; actual recording hardware
  and revision are unverified. A raised mast and wind-driven sail
  approach between 8:38 and 8:54. At 8:58 the cloth is down and
  the mast still upright. At 9:02 to 9:10 the lowered mast and
  moving hull are visible underneath. At 9:14 the mast starts
  rising beyond the low span, fully upright by 9:18. The canvas
  is raised by 9:26 and the ship is sailing again at 9:38.
  These timestamps are recording points, not a repeatable clock.

## Mechanical decomposition

### Action Genes

- `ACT-008`: move Toe along the deck and to the reachable
  rig fixtures as the boat travels. FCT-002.
- `ACT-085`: push the bounded mast actuator or move the sail
  rotation lever to set the corresponding physical orientation.
  FCT-002, FCT-003.
- `ACT-968`: pull the sail rope to the matching deck catch and
  attach it to sustain the hoist after leaving control. Unhook
  it before lowering for the bridge. FCT-002.

### System Behaviour Genes

- `SYS-036`: the afloat hull retains forward motion as the
  lowered rig ceases taking driving wind. Boat motion and
  changing position continue while Toe operates the ship. FCT-004.
- `SYS-2112`: the mast actuator changes the hinge incline and
  hence the rig's vertical profile separately from canvas hoist.
  The low setting remains through the crossing. FCT-002, FCT-004, FCT-005.
- `SYS-2113`: the secured raised sail provides wind drive
  according to its trim relative to the wind. FCT-003, FCT-005.

### Constraint Genes

- `CON-913`: the boat's current vertical rig profile must fit
  under the fixed overhead span to pass without striking it.
  The hull alone is insufficient to judge safe clearance. FCT-004, FCT-006.

### Information Genes

- `INF-192`: the moving side-view exposes Toe and the boat
  with bounded lookahead to the bridge's overhead span. FCT-004, FCT-006.
- `INF-679`: a mast-side wind flag and relative trim reference
  make the current wind alignment legible for the next adjustment.
  FCT-003.

### Objective Genes

- `OBJ-390`: take the same occupied vessel beyond the fixed low
  bridge in its compact rig profile and restore sailing beyond it.
  FCT-004, FCT-005.

### Time Genes

- `TIM-003`: choose the intervention while the hull approaches.
  The rig incline changes and the hull keeps moving during Toe's
  physical commands. FCT-002–FCT-005.

## Reproducible transitions

| Start | Action | Result | Evidence |
| --- | --- | --- | --- |
| Moving vessel and bridge ahead, rig raised | Move to the rope catch, unhook and return to the mast control | The sail comes down while the mast may still be upright | P3, R2; W1 12:51–12:56; W2 8:54–8:58 |
| Sail released and clearance already closing | Lower the mast before the beam is reached | The rig rotates to a low profile and the leading hull reaches the span | P3, R2; W1 12:59–13:04; W2 8:58–9:02 |
| Afloat ship entering the fixed span with a compact rig | Leave the rig low while the moving ship goes underneath | Both traces carry the ship to the far side without a bridge activation | W1 13:04–13:18; W2 9:02–9:14 |
| Same boat beyond the span with the wind rig still usable | Raise the mast, hoist and secure the cloth, adjust trim | The mast rises before the cloth. Wind-driven movement resumes toward the sawmill | P3, R1; W1 13:36–14:06; W2 9:18–9:38 |

## Strategic and experiential structure

The crew member's position and the current rig state matter at the
same time. An open sail maintains approach speed. Releasing and
lowering early enough buys clearance, while existing forward motion
can complete the crossing. The far-side restoration is separately
observable because an upright mast by itself still leaves the sail down.

## Replay and variation

The witnesses differ in approach speed and time spent between deck
controls. They retain the same sequence of released sail, lowered
mast, clear passage and two distinct actions to sail away. The
record does not establish a minimum starting speed for every safe
crossing or precise engine timing.

## Adjacent systems and history

Okomotive explicitly separates the mast and sail controls while
discussing its predecessor. The later engine and dive systems
change the set of traversal options. They are excluded here.
Damage, workshop tools and rig repair belong to later or separate packets.

## Normalised genome

- Action: ACT-008, ACT-085, ACT-968.
- System Behaviour: SYS-036, SYS-2112, SYS-2113.
- Constraint: CON-913.
- Information: INF-192, INF-679.
- Objective: OBJ-390.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `779` (`GAME-0001`–`GAME-0779`).
- Exact genome matches: none.
- Tied near matches: `GAME-0755` — The Messenger (`4 / 15 = 0.266667`).
- Supported combination subsets: none.
- Scan date: 2026-11-30.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [The Messenger (GAME-0755)](../s-z/the-messenger.md) | ACT-008, INF-192, SYS-036, TIM-003 | Both keep local control and real-time physical motion in a side view with bounded lookahead. The Messenger renews the jumping avatar's reach by slashing a lantern. FAR puts intervention on separate ship fixtures and changes the rig profile to clear the overhead span. | Near, `0.266667`. |

## Taxonomy impact

Reuse five existing definitions and add six for the sail catch,
mast geometry, trim-dependent drive, overhead clearance, visual
wind and trim feedback, and completion with the same vessel.
See [Taxonomy Change 522](../../../research/taxonomy-changes/TAXONOMY_CHANGE_522.md).

## Negative results

- The mast can already be up while the cloth remains down.
- Releasing the sail does not open the bridge or instantly freeze
  the hull. The crossing stays a live physical movement.
- These two successes do not license a universal low-state
  coast distance or an exact failure outcome for a full-height strike.

## Delta summary

Add the pre-engine bridge crossing and resumption of sail from the
commercial Xbox One ruleset, with release-era supporting footage.

## New facts

- Canvas hoist and mast inclination are separately observable.
- Lowering the rig changes overhead clearance while the hull remains afloat.
- The sail can be restored once the same vessel clears the span.

## New genes

ACT-968, SYS-2112, SYS-2113, CON-913, INF-679, OBJ-390.

## New combinations

None. No existing combination is a proper subset of the admitted genome.

## Taxonomy changes

See [Taxonomy Change 522](../../../research/taxonomy-changes/TAXONOMY_CHANGE_522.md).

## New questions

On a verified Xbox One executable, compare late versus early folding
and starting speeds at the same bridge. Measure the strike and recovery
states separately from successful clearance. Validate any held-catch
rejection and precise wind-feedback transition before claiming a threshold.

## Next recommended game

Continue Selection 070 with GAME-0781, F-Zero X on Nintendo 64.
Trace an early commercial race through its boost eligibility,
vehicle reserve and credited finish.

## Why this game

Operating a visible ship as a place makes movement and puzzle setup
run together. A single bridge shows a useful trade between the sail
that moves the hull and the compact configuration that clears the span.

## Review status

Reviewed 2026-11-30. Official release and design evidence and two
independent full-route witnesses delimit the study. Native Xbox One
execution, exact build parity and damage coefficients were not verified.
