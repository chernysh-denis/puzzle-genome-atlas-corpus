---
game_id: GAME-0779
slug: actraiser
game_title: "ActRaiser"
analysis_status: reviewed
reviewed: 2026-11-30
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-599
    - ACT-967
  system:
    - SYS-215
    - SYS-2109
    - SYS-2110
    - SYS-2111
  constraint:
    - CON-912
  information:
    - INF-224
    - INF-318
  objective:
    - OBJ-029
  time:
    - TIM-003
---

# ActRaiser

## Analysis scope

- Version / ruleset: the English-language North American commercial
  Super NES cartridge released in 1991, ordinary single-player story.
  The 1991 Enix America booklet anchors the controls and rules.
  Exact ROM revision, capture hardware and internal timing are
  unverified. No native execution or physical cartridge inspection.
- Structured analysis target: `PLAT-SUPER-NINTENDO`. See
  [platform metadata](../../platforms/games.json).
- Entry: ordinary control of the Master at the Centaur Knight
  encounter on the first Fillmore action stage.
- Primary decision loop: close a sword opening while reading the
  enemy's remaining health and the action clock. After the credited
  clear, control the Angel around the shrine. Hear the settlers'
  request, choose a settlement development direction, and use
  Lightning to clear obstructing shrubs where needed. Let the
  settlers extend their road and develop beside it.
- Positive exit: the first confirmed direction has produced a visible
  road extension and the first roadside development credited by
  the local population display. Stop before completing any lair seal.
- Negative branch: the scene can contain a living Angel and cleared
  shrubs while the shrine still has no road extension. In the capture
  that initially chooses a clear direction, a road begins before any
  Lightning is cast. Casting and directing are separate interventions.
- Included: final Act I combat, clear and mode handoff, movement and
  arrows in initial simulation, settlement request, bounded direction
  order, automatic road and initial building, lightning clearing and
  its SP cost, and the relevant live displays.
- Excluded: earlier traversal within Act I, exact combat coefficients,
  later lair sealing, bridges, offerings, later population and level
  milestones, Act II, Professional mode, regional port changes and
  Actraiser Renaissance.
- Direct-play status: no local game launch, ROM acquisition or
  controller trial. The original booklet and two independent
  English-language captures were inspected as silent stills.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| AR-001 | Enix's original commercial North American SNES booklet identifies the 1991 English release and separates its action and simulation controls. | Confirmed | Corroborated | High | P1 pp. 2–3, 16–23; P2; W1, W2 |
| AR-002 | The Master moves and attacks the Centaur Knight in a live side-view fight. Player and enemy condition and time are visible. Defeat of the guardian credits Fillmore Act I. | Confirmed | Corroborated | High | P1 pp. 16–18; W1 5:35–6:09; W2 3:35–4:24 |
| AR-003 | The Act I clear sequence opens Fillmore's separate overhead simulation. God-side commands and Angel movement replace side-view sword control. The opening shrine has two local inhabitants. | Confirmed | Corroborated | High | P1 pp. 6–7, 20–23; P2; W1 6:09–6:30; W2 4:24–4:48 |
| AR-004 | Settlers ask for help with obstructing bushes. The player may select a local Lightning target by cursor. A valid cast spends 10 SP and removes compatible vegetation. The treated site does not itself issue a road order. | Confirmed | Corroborated | High | P1 pp. 23–24, 32; W1 7:21–7:33, 8:11–8:17 and 8:23–8:25; W2 5:37–6:05 |
| AR-005 | Building Direction commits an endpoint from a bounded development cursor. Settlers extend the road over live time. Buildings and population can appear along it while the Angel continues to act. | Confirmed | Corroborated | High | P1 pp. 23, 32; W1 7:45–8:45; W2 7:15–7:42 |
| AR-006 | Lairs release live enemies near the settlement. The Angel is separately directed and can fire arrows while the road job remains active. First road development can precede any seal. | Observation | Corroborated | High | P1 pp. 20–21, 28–32; W1 8:05–8:45; W2 6:09–6:25 |

## Basic data

- Developer: Quintet. North American publisher: Enix America.
- Target: 1991 North American commercial Super NES cartridge.
- Mechanical families: route and network construction (`FAM-005`)
  through the extension order, real-time system pressure (`FAM-010`)
  during combat and construction, and agent routing and coordination
  (`FAM-015`) through directing settlers while moving the Angel.
- Sources checked 2026-11-30.

### Sources and limits

- P1. [Enix America ActRaiser instruction booklet](https://www.retrogames.cz/manualy/SNES/ActRaiser_-_SNES_-_Manual.pdf),
  original English booklet, printed pp. 2–3, 6–7,
  16–24 and 28–33. The action and command guides specify
  separate controls. The Fillmore instructions explain the clearing
  action, moving the target cursor up to eight blocks, and cessation
  of the current road job when its selected point is reached.
  The [transcription](https://www.world-of-nintendo.com/manuals/super_nes/actraiser.shtml)
  is another reading of the same booklet.
- P2. [Nintendo's catalogue description of the English version](https://www.nintendo.com/en-gb/Games/Virtual-Console-Wii-/ActRaiser-English-Version--276071.html).
  The publisher describes the Act–Simulation cycle and credits
  Quintet. This is a later listing. Its Wii availability and release
  date do not establish the North American cartridge date or capture build.
- W1. [Knossig's Fillmore capture](https://www.youtube.com/watch?v=L9tO81Lspn0).
  The enemy health bar is shown at 5:35. The clear is visible at 6:09,
  then the shrine map and Angel at 6:30. At 7:21 the settlers disclose
  the shrub obstruction. At 7:45 the direction interface is visible,
  at 7:57 the cursor lies over the northwestern lair area and at
  8:05 the instruction is accepted. A new road is visible at 8:07,
  ahead of the first Lightning choice at 8:11. Around 8:23–8:25
  another cast drops SP from 14 to 4. The local display advances
  from 002 to 006 during construction at 8:37. At 8:45 the road,
  a home, a field and the visible open lair coexist.
- W2. [Valzoa's Archive full Actraiser capture](https://www.youtube.com/watch?v=axRoFs_8x5U).
  At 3:38 the Centaur fight is active. Act I clear is shown at 4:24,
  the shrine at 4:48 and the first request at 5:37. At 6:01 the
  tile cursor covers shrubs east of the shrine. At 6:05 the burn
  effect and a ten-point SP debit are visible and no road extends
  east from the shrine. At 6:25 the Angel aims toward airborne
  enemies around an intact lair. At 7:15 Building Direction is
  open, at 7:18 the order is accepted, and at 7:24 the new road
  projects north from the shrine. The local reading rises to six
  and a field and a house can be seen by 7:42. The first lair
  remains open in this interval. Its strategy differs from W1's. Neither witness authenticates a physical
  cartridge revision or exact input frame.

## Mechanical decomposition

### Action Genes

- `ACT-008`: position the Master near the guardian and later
  directly steer the Angel to a useful location. AR-002, AR-003.
- `ACT-161`: time the sword strike in reach of the guardian and
  later fire the Angel's arrows at reachable airborne enemies. AR-002, AR-006.
- `ACT-599`: select Lightning from Miracles, place its ground
  cursor and accept the world-level effect. AR-004.
- `ACT-967`: select Building Direction, choose an eligible nearby
  development endpoint and confirm the settlers' extension order. AR-005.

### System Behaviour Genes

- `SYS-215`: direct movement and attacks resolve damage against
  the guardian while its live attack and the timer advance. AR-002.
- `SYS-2109`: the first action clear transitions into playable
  settlement simulation in the same region. Controller authority,
  viewpoint and available commands change together. AR-003.
- `SYS-2110`: settlers extend from the existing road network
  according to the accepted direction, and develop along the new road
  without the player's placing each segment or building. AR-005.
- `SYS-2111`: an accepted addressed miracle removes eligible
  obstructing vegetation and leaves the targeted ground available
  to subsequent development. AR-004.

### Constraint Genes

- `CON-912`: a priced simulation miracle requires the current
  bounded SP reserve to cover its cost. Lightning's charge is ten
  in this ruleset. The terrain effect is a separate result. AR-004.

### Information Genes

- `INF-224`: the simulation exposes local population, SP,
  Angel condition, command selection and active road/building
  progress through the display and markers. AR-003–AR-005.
- `INF-318`: the enemy meter tracks remaining guardian health
  during the live sword encounter. AR-002.

### Objective Genes

- `OBJ-029`: defeat the Centaur Knight before losing the current
  combatant. The bounded encounter settles on this required enemy. AR-002.

### Time Genes

- `TIM-003`: move and strike under the combat clock. In
  simulation the town and hostile flight can advance while the Angel
  moves and takes shots outside the command windows. AR-002, AR-005, AR-006.

## Reproducible transitions

| Start | Action | Result | Evidence |
| --- | --- | --- | --- |
| Centaur Knight encounter with a remaining enemy bar | Move into sword range and land enough strikes while the encounter is live | The enemy disappears, Act I is credited and the overhead simulation opens | P1 pp. 16–20; W1 5:35–6:30; W2 3:38–4:48 |
| Inhabited shrine beside blocking shrubs | Hear the request and confirm an eligible shrub patch with Lightning selected | Bushes burn and the SP reserve drops by ten. Removing them does not issue a direction order | P1 pp. 23–24, 32; W1 8:23–8:25; W2 5:37–6:05 |
| Shrine with two local inhabitants and room to extend north | Confirm a cursor endpoint through Building Direction and resume live simulation | The road grows from the shrine and building work begins without tile-by-tile placement | P1 pp. 23, 32; W1 7:45–8:37; W2 7:15–7:30 |
| Growing road, open lair and live Angel | Continue ordinary movement and protection while the settlers work | The local reading reaches six and a house and field stand beside the road before the first lair is sealed | W1 8:05–8:45; W2 7:18–7:42; P1 pp. 20–23, 28–32 |

## Strategic and experiential structure

Direct sword positioning earns the right to develop this region.
The new set of controls separates what settlers do autonomously
from what the player authorises. Clear ground can support growth
once there is a direction. An open direction can start a road
before any miracle, leaving SP available for a later obstruction.
Lair activity creates pressure while the player waits for the
first development result.

## Replay and variation

W1 chooses an open northern corridor before the first cast.
W2 clears east-side vegetation before a visible road has been
ordered. The demonstrators use different routes and combat timing,
so the sample timings and first construction layout are not a
fixed scenario clock or an asserted universal build pattern.

## Adjacent systems and history

Road completion to a lair and subsequent citizen sealing are
later stages of the same map. The carrier stops at the first
development response, so no population threshold for sealing, all-lair
condition, bridge technology or Act II transition is assessed here.
The remake has different systems and is outside the scope.

## Normalised genome

- Action: ACT-008, ACT-161, ACT-599, ACT-967.
- System Behaviour: SYS-215, SYS-2109, SYS-2110, SYS-2111.
- Constraint: CON-912.
- Information: INF-224, INF-318.
- Objective: OBJ-029.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `778` (`GAME-0001`–`GAME-0778`).
- Exact genome matches: none.
- Tied near matches: `GAME-0550` — Ghost of Yōtei (`6 / 16 = 0.375000`).
- Supported combination subsets: none.
- Scan date: 2026-11-30.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Ghost of Yōtei (GAME-0550)](../g-l/ghost-of-yotei.md) | ACT-008, ACT-161, INF-318, OBJ-029, SYS-215, TIM-003 | Both position a controlled fighter around a required sword opponent with visible remaining health and live attacks. The Snake duel has a defensive exchange before the travel handoff. Fillmore changes to an indirect building mode, where a cursor order grows a road and an adjusted terrain state can enable later construction. | Near, `0.375000`. |

## Taxonomy impact

Reuse eight defined rules. Distinguish the development order, its
execution, the clear-to-simulation transition, paid intervention and
terrain response. See
[Taxonomy Change 521](../../../research/taxonomy-changes/TAXONOMY_CHANGE_521.md).

## Negative results

- Paying for a miracle on shrubs does not confirm Building Direction.
- The first road in W1 is already visible before Lightning is chosen.
- The observed 002-to-006 reading does not establish a general
  formula linking each newly placed property to population.
- The sample stops before lair sealing and provides no boundary test
  for the minimum settlement eligibility for sealing.

## Delta summary

Add the original commercial Fillmore first-act handoff through
one confirmed direction and visible development.

## New facts

- Defeating the first guardian changes which commands and mode are live.
- The initial development order grows a road and properties over time.
- A ten-SP Lightning intervention clears compatible shrubs separately.

## New genes

ACT-967, SYS-2109, SYS-2110, SYS-2111, CON-912.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

[Taxonomy Change 521](../../../research/taxonomy-changes/TAXONOMY_CHANGE_521.md)
records why the indirect growth and phase handoff have new boundaries.

## New questions

On an authenticated cartridge, compare the same confirmed endpoint
with its first obstructing shrub intact versus cleared. Observe the
precise rejection or stall state, 9 versus 10 SP, and each direction
whose cursor approaches the eight-block limit.

## Next recommended game

Continue Selection 070 with GAME-0780, FAR: Changing Tides on Xbox One.
Trace a ship operation through changed traversal state and a crossing.

## Why this game

The two opening modes give a directly visible change in who acts on
the player's inputs. A legal world intervention removes an obstruction,
and a distinct accepted order starts development by autonomous settlers.

## Review status

Reviewed 2026-11-30. Original booklet and two English-language
captures establish the scoped sequence. Revision, hardware and exact
button timings in the captures remain unverified.
