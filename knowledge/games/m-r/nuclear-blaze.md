---
game_id: GAME-0970
slug: nuclear-blaze
game_title: Nuclear Blaze
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-008
  system:
    - SYS-862
    - SYS-2202
    - SYS-2419
  constraint: []
  information: []
  objective:
    - OBJ-462
  time:
    - TIM-003
---

# Game: Nuclear Blaze — Refill above the corridor and clear its fire-gated exit

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
One early corridor in Storage Site 16 is reached by a ladder from
a water station. Refill the tank, turn the hose toward the flames
you can reach and clear the remaining fire before taking the exit.

## Analysis scope

- Version / ruleset: European Nintendo Switch retail card
  `HAC-P-A9E7A`, cartridge revision `000` (recorded as 1.0.0 in
  the cartridge catalogue), from the 2023 Switch release by Red Art
  Games, `PLAT-NINTENDO-SWITCH`. Standard campaign with default
  water supply and fire spread. April 28, 2023 is the Switch
  platform launch date.
- Entry: Storage Site 16, on the approach to the blue water
  fixture above the early lower corridor. Reach the upper level
  with the introductory hose. No optional rescue is required.
- Primary decision loop: take water from the fixed fixture, turn
  and bring the stream within reach of a fire patch, then stop
  spraying on the cleared floor to conserve the tank. Descend and
  work toward the shutter, checking both sides of the ladder so
  remaining fire cannot spread into the route behind you. Refill
  above if needed. Advance toward the exit only after the last
  required flame is out.
- Exit: the fire-cleared cue and green chevron appear at the
  right shutter. Cross it and reach the next checkpoint. Stop
  before investigating the next shaft.
- Included: facing, movement and effective hose reach, fire
  propagation, visible tank drain and replenishment and the
  condition on this particular fire-gated shutter.
- Excluded: the 48-hour prototype, the PC and other console
  editions, altered accessibility settings, Kid Mode, Hold My
  Beer, optional cats, weapons, later hose upgrades, electrical
  hazards, sprinkler networks and keycard or backdraft doors.
- Direct-play status: no independent Switch session. Switch
  footage shows the station, suppression and exit sequence.
  It does not identify the medium, build number or every settings
  value. Nintendo, Red Art and a cartridge catalogue identify the
  retail target. Published rules corroborate finite water and the
  fire-clear condition. No code from the game-jam build is used
  as proof of this release.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| NBL-001 | The full Switch game launched on April 28, 2023. Red Art distributed a boxed edition, and a cartridge catalogue records A9E7A revision 000 as 1.0.0. | Confirmed | Corroborated | High | P1, P2, S1, S2 |
| NBL-002 | At the station the visible tank refills. Spraying in the corridor spends that carried water, while the fixture remains in place. | Confirmed | Corroborated | High | P3, S3, S4 |
| NBL-003 | Turn and spray toward a patch from within reach. The stream removes contacted flames, and fire can propagate across nearby eligible material while suppression is incomplete. | Confirmed | Corroborated | High | P3, S3, S4, S5 |
| NBL-004 | This shutter remains closed with fire present. Clearing the remaining flame changes the room cue and reveals the green exit chevron. Crossing the right side then reaches a checkpoint. | Confirmed | Corroborated | High | P3, S4, S5 |
| NBL-005 | Clearing an approach or refilling the tank does not satisfy the shutter condition by itself. Continued manual movement is required after the cue appears. | Confirmed | Corroborated | High | S4, S5 |

## Basic data

- Release / origin: Deepnight Games, with the Switch port by
  Red Art Studios and publishing by Red Art Games.
- Mechanical family: `FAM-010`, real-time system pressure.
  The fire can continue to spread while the player moves between
  the water station and the area still burning.
- Primary sources:
  - **P1** [Nintendo UK Switch product](https://www.nintendo.com/en-gb/Games/Nintendo-Switch-games/Nuclear-Blaze-2338837.html),
    full release identity, Switch launch date and mode distinction.
  - **P2** [Red Art Games boxed Switch edition](https://www.redartgames.com/nintendo-switch/629-nuclear-blaze-nintendo-switch.html),
    evidence for the retail object and publisher.
  - **P3** [Deepnight Games press kit](https://deepnight.net/files/presskit/nuclearBlaze/),
    authored full-game rules for spread, hose use, fire clearance
    and the distinction from the later alternate campaign.
- Secondary sources:
  - **S1** [Nintendo Insider launch report](https://www.nintendo-insider.com/tackle-an-inferno-in-nuclear-blaze-on-nintendo-switch/),
    April 2023 release announcement, roles and physical distribution.
  - **S2** [Switch cartridge revision catalogue](https://www.benoitren.be/switch-cartridgerevisions.html),
    product code A9E7A, revision 000, label version 1.0.0.
  - **S3** [Nintendo Life Switch review](https://www.nintendolife.com/reviews/switch-eshop/nuclear-blaze),
    limited tank, fixed refills, hose upgrades and the default
    difficulty consequences of fire contact.
  - **S4** [Nintendo Switch gameplay capture](https://www.youtube.com/watch?v=gwbUtxf3qNE&t=145s).
    At 2:25–2:29 the firefighter reaches the WATER fixture in
    the upper alcove and the blue tank meter refills. At 2:30
    the firefighter drops to the lower corridor while fire
    remains. At 2:32 and 2:35–2:37, the stream is directed to
    specific patches and the water bar drops. The orange door
    is still shut at 2:37. At 2:38 the room turns blue and a
    green chevron appears at the shutter. At 2:40 the door
    has opened and the next checkpoint appears after crossing.
    No installed revision or assist settings are displayed.
  - **S5** [Prima Games rules review](https://primagames.com/reviews/nuclear-blaze-review),
    confirms the clear-then-exit structure. This review covers
    the PC release, so it is corroboration for the rule description
    and does not establish the Switch revision or layout.

## Mechanical decomposition

### Action Genes

- `ACT-008`: approach the upper supply, descend by the shaft
  and walk to bring the remaining flame patches within hose reach.
  Claims NBL-002–NBL-005.

### System Behaviour Genes

- `SYS-862`: a remaining fire can reach eligible adjacent
  surfaces. Water suppresses the burning area it reaches.
  Claims NBL-003, NBL-004.
- `SYS-2202`: spraying from the wrong side or too far away
  does not remove a patch. Facing and distance govern contact
  between the hose footprint and each flame. Claim NBL-003.
- `SYS-2419`: spraying consumes the carried extinguishing supply.
  Visiting the fixed water fixture restores that supply up to its
  tank cap and allows additional spraying. Claims NBL-002, NBL-003.

### Objective Genes

- `OBJ-462`: reach a fire-free state across the gated sector
  and take the released exit. Neither an isolated clear patch
  nor arriving at the exit with fire present is the goal.
  Claims NBL-004, NBL-005.

### Time Genes

- `TIM-003`: fire can change during movement and shooting.
  There is no scored countdown in this corridor. Claims NBL-003–NBL-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The upper alcove is reachable and the tank is partially used | Approach the water fixture under the WATER label | The blue carried-water gauge refills while the fixture remains | NBL-002 |
| The tank has water and part of the floor still burns | Descend and turn the hose into the nearby active patch before moving to the next one | The contacted flame recedes and the finite water level falls while spraying | NBL-002, NBL-003 |
| One patch has been cleared while fire remains elsewhere | Move into reach of the next patch and spray toward it | Unreached flames can persist or spread until suppressed. The visible shutter stays shut | NBL-003, NBL-004 |
| Only the far end still burns | Aim at the remaining fire until the last required flame disappears | Cool lighting replaces the danger tint and a green chevron marks the released exit | NBL-004 |
| The exit has become available | Walk through the right shutter | The next checkpoint is reached | NBL-005 |

## Strategic and experiential structure

The water station is above and the unfinished fire is below.
Splitting the work into reachable patches gives time to move
without wasting water on empty floor. Stopping with part of
the room safe is temporary when fire remains close enough to
spread. The green exit cue distinguishes full clearance from
merely being able to stand safely.

## Replay and variation

Start the standard campaign and revisit the supply alcove in
Storage Site 16. The arrangement of flames during the approach
can differ because elapsed time and suppression affect spread.
The model requires neither the exact final gauge height seen
in the capture nor a fixed order of spraying every patch.

## Adjacent systems and history

Possible doors in the full game include breakable panels,
switch-controlled gates, keycard locks and backdraft doors.
This record covers only the fire-gated corridor shutter and
does not transfer its clearance rule to those other fixtures.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008 | Reach the supply fixture, position for the hose and cross the exit |
| System Behaviour | SYS-862, SYS-2202, SYS-2419 | Propagate fire, suppress flames within reach and refill spent hose supply at a fixture |
| Objective | OBJ-462 | Eliminate the remaining sector fire and take the released exit |
| Time | TIM-003 | Keep moving and suppressing fire while it can spread |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `969` (`GAME-0001`–`GAME-0969`).
- Exact genome matches: none.
- Tied near matches: `GAME-0834` — The Firemen (`3 / 9 = 0.333333`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [The Firemen (GAME-0834)](../s-z/the-firemen.md) | ACT-008, SYS-2202, TIM-003 | Both games require moving to deliver a hose footprint that reaches the fire while the scene keeps running. On the scoped Metrotech floor, select the appropriate spray height and let Danny execute the rescue. At Storage Site 16, refill a finite tank and remove the spreading fire before crossing the gated shutter. | Near, `0.333333`. |

## Taxonomy impact

- Add `SYS-2419` and `OBJ-462`. Reuse four existing genes.
  See [Taxonomy Change 706](../../../research/taxonomy-changes/TAXONOMY_CHANGE_706.md).
- No supported combination subset.

## Negative results

- Refilling does not remove the fire below the station.
- Spraying toward an already clear patch spends supply without
  suppressing distant fire.
- An open path to the end of the corridor does not release the
  shutter while its sector still burns.
- The capture does not establish cartridge hash, exact spread
  coefficients or the behavior of later door types.

## Delta summary

Carry water down from a permanent station, position a directional
hose against the remaining flames and leave through the shutter
after the whole active sector cools.

## New facts

- [Confirmed | Corroborated | High] Hose use spends carried water
  that the upper fixture can replenish (NBL-002).
- [Confirmed | Corroborated | High] Clearing the remaining fire and
  taking the released passage are distinct steps (NBL-004, NBL-005).

## New genes

- [Observation | Corroborated | High] `SYS-2419`, spend the carried
  hose supply while spraying and replenish it at a fixed fixture.
- [Observation | Corroborated | High] `OBJ-462`, release and
  traverse a sector exit by removing the last spreading hazard.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_706`
  records two additions and four gene reuses.

## New questions

- Which wall and floor boundaries block propagation in this
  compartment at every available spread setting?
