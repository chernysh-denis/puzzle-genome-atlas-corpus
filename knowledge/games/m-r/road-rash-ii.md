---
game_id: GAME-0907
slug: road-rash-ii
game_title: Road Rash II
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1067
    - ACT-1068
  system:
    - SYS-515
    - SYS-519
    - SYS-2325
    - SYS-2326
  constraint:
    - CON-966
  information:
    - INF-205
    - INF-781
  objective:
    - OBJ-150
  time:
    - TIM-003
---

# Game: Road Rash II — Level 1 Alaska after a recoverable spill

Use the canonical [vocabulary and signature rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Qualify in starter-stock Alaska while the rider, motorcycle and race
can each change state independently after a fall.

## Analysis scope

- Version / ruleset: Electronic Arts' North American Sega Genesis
  retail rules from the commercial 1992 release. The original US
  instructions and English Genesis footage support the local rules.
  One recording's title screen includes a 1993 copyright year. A raw
  cartridge fingerprint and launch-pressing parity were not verified.
- Structured analysis target: `PLAT-SEGA-GENESIS`, North American
  *Road Rash II*, solo, Level 1 Alaska on the starting Shuriken 400.
- Primary decision loop: steer and regulate speed against bends, road
  traffic and rival spacing. Use close combat only in its eligible
  context. If a spill separates the rider and bike, run back to that
  operable motorcycle and regain speed as rival positions continue to
  change. Recover to finish third or better and retain the result.
- Entry and exit: start with Level 1 Alaska offered, fresh balance
  of $1,000 and the starting Shuriken 400. End after the sampled third
  place is classified and the same level returns with balance $1,800
  and Tennessee offered as the next race. The race display reaches
  03:03 in the selected trace.
- Included: timed start, steering, throttle and brake, hills, bends,
  local traffic and CPU rivals, nearby opponent addressing and combat,
  separate rider and bike condition, physical recovery on foot, remount,
  live rank, and one qualifying place and cash settlement. The wreck
  branch bounds recoverability through the printed rules.
- Excluded: second race, upgrade purchases, level advancement, nitro
  bikes, multiplayer, drop or capture timing for specific weapons,
  detailed police arrest rules, password restoration, and regional
  timing or release revision equivalence.
- Potential scoped modules: same-track fourth-place and wreck outcomes,
  separately test the weapon-interception window with tracked inputs.
- Direct-play status: no independent Genesis session. Two English
  Genesis runs were inspected as silent background frames. The exact
  controller states, revision checksums and original retail hardware
  for those recordings are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| RR-001 | Electronic Arts published Road Rash II on North American Genesis in 1992. The starter balance is $1,000 and the starter is a Shuriken 400. Level 1 Alaska is the observed first choice. | Confirmed | Corroborated | High | P1 pp. 2–4, 15; P2; W1 00:18–00:23; W2 01:16–01:25 |
| RR-002 | Steering, braking and acceleration control the mounted bike. The countdown leads into a moving CPU rival field on the same road. The solo HUD exposes place, elapsed time, mileage, speed and mirrors. | Observation | Corroborated | High | P1 pp. 2–3 and 10–11; W1 00:22–00:34; W2 01:23–01:37 |
| RR-003 | Nearby rival riders and road traffic occupy the same path. The dashboard identifies the nearest rival and exposes their condition separately from the player's stamina and bike condition. It can update the rival identity while the rider is still racing or leave that field blank after separation. | Observation | Corroborated | High | P1 pp. 10–12; W1 00:41–01:22, 02:10–02:29; W2 03:54–04:02 |
| RR-004 | A dedicated attack command addresses the nearest eligible opponent. The manual specifies ordinary punches, directional variants and context-dependent weapon interception. Nearby side exchanges can alter rival condition. No exact weapon-interception input window was established for the chosen run. | Observation | Corroborated | High | P1 pp. 2 and 12–13; W2 03:54–04:08 |
| RR-005 | A nonterminal fall leaves rider and bike separate. The rider physically returns to the assigned machine and re-enters mounted control. In the measured spill, speed falls from around 120 to 0, the clock advances, and the place deteriorates to fifth after the restart of movement. | Observation | Corroborated | High | P1 pp. 2 and 10–12; W1 02:12–02:21 |
| RR-006 | The manual distinguishes rider stamina from the bike condition lowered by crashes. If the bike is wrecked, the race ends and a repair cost applies. The selected recoverable fall remains in the continuing race. | Observation | Corroborated | High | P1 pp. 10 and 14; W1 02:12–02:21 |
| RR-007 | The printed qualification cut is third place or better. In W1 the finished display shows third and 03:03, then the menu shows $1,800, Level 1 and Tennessee. W2 independently reaches first in a separate Alaska run. | Observation | Corroborated | High | P1 pp. 3 and 13–14; W1 03:24–03:28 and 03:46–03:48; W2 04:15–04:20 |

## Basic data

- Release / origin: Electronic Arts, North American 1992
  commercial Sega Genesis cartridge.
- Platform: Sega Genesis. English three-button controls from
  the printed manual, with no faster model selected in scope.
- Mechanical family: `FAM-010` for a live race whose rivals,
  traffic and clock continue to constrain the rider's decisions.
- Primary sources:
  - **P1** [Electronic Arts manual hosted by Sega](https://manuals.sega.com/genesismini/pdf/ROAD_RASH_II.pdf),
    printed pp. 2–4 and 10–15. Controls, qualifying place,
    two condition meters, mirrors, running back and settlement.
  - **P2** [Electronic Arts 1992–93 catalogue](https://device.report/m/0000be4d3ac9d4efef9ee05f75bb07f3252f967ffd24dd7f5aa82f7338019e13.pdf#page=12),
    original Genesis product listing.
  - **W1** [Optified Genesis capture, first Alaska race](https://www.youtube.com/watch?v=IqpeJm84_vk&t=18s).
    Illustrated Genesis side borders are outside the game viewport.
    This trace supplies the recoverable fall and third-place settlement.
  - **W2** [Independent English NTSC Genesis longplay](https://www.youtube.com/watch?v=2AiGxqD8mSo&t=84s).
    The route and HUD match the scoped rules and independently
    show first place. The uploader's release-date attribution
    is not evidence for the North American launch date.
- Secondary sources:
  - **S1** [MobyGames release record](https://www.mobygames.com/game/6642/road-rash-ii/releases/),
    and [Bosnan Retro Archive](https://www.bosnan.net/games/road-rash-ii)
    for the original Genesis release and the sequels' boundary.
- Claim IDs: RR-001–RR-007.

## Mechanical decomposition

### Action Genes

- `ACT-1068`: steer, brake and accelerate when mounted.
  After a fall, reach the same usable motorcycle on foot to
  re-enter mounted control.
- `ACT-008`: guide the unmounted rider around local obstacles
  while the automatic foot approach can be redirected or halted.
- `ACT-1067`: issue a distinct close attack while still mounted.
  Its eligible nearest-rival target does not require hand aim.
- Claim IDs: RR-002–RR-005.

### System Behaviour Genes

- `SYS-515`: the solo rival field advances continuously with the
  Level 1 competition rule. Road traffic is a separate hazard.
- `SYS-2325`: a recoverable crash separates rider from vehicle,
  leaving the track, clock and field active until a local remount.
- `SYS-2326`: record rider and machine condition separately.
  The motorcycle's condition can make a later crash terminal.
- `SYS-519`: settle the classified race into retained cash and
  a track result without leaving the five-race Level 1.
- Claim IDs: RR-002–RR-007.

### Constraint Genes

- `CON-966`: retrieve the original motorcycle only if it remains
  operable after a fall. A wreck ends the race.
- Claim IDs: RR-005 and RR-006.

### Information Genes

- `INF-205`: read current place, mileage, elapsed time and
  threats from the road view and mirrors.
- `INF-781`: read three separate conditions: own stamina, bike
  condition and the named nearby rival's stamina.
- Claim IDs: RR-002 through RR-005.

### Objective Genes

- `OBJ-150`: finish the Alaska race within the three qualifying
  places and retain the resulting progression and payout.
- Claim IDs: RR-001 and RR-007.

### Time Genes

- `TIM-003`: race decisions and the on-foot retrieval occur
  while elapsed race time and other entrants keep advancing.
- Claim IDs: RR-002 and RR-005.

## Reproducible transitions

| Before | Input or event | Observed result | Claims |
| --- | --- | --- | --- |
| Level 1 menu, $1,000, Alaska offered | Start the solo race, retaining the starting bike | A countdown at zero speed gives way to racing and the live place field | RR-001–RR-002 |
| Mounted player closes on a tight group on the active road | Steer between the rivals or request an eligible close strike | The local rival name can change between nearby riders. A car approaching from ahead remains separate traffic | RR-002–RR-004 |
| Rider near the front at 01:50 and 120 mph shown | A spill occurs in the next observed frames | Rider and same bike are visibly apart. At 01:54 speed is zero and fourth place is displayed | RR-005 |
| Rider still in the continuing race, bike still present | Run to the original motorcycle, then accelerate | In-race time passes 01:56 and the bike shows 8 mph. By 01:58 it shows 48 mph and fifth place | RR-005–RR-006 |
| Back on the road among the leaders | Maintain a line through turns and cross the Alaska finish | Display reads Finished, third place and 03:03 | RR-007 |
| Classified third place with $1,000 starting balance | Finish settlement and return to the main menu | Balance reads $1,800, Level 1 remains and Tennessee is offered | RR-007 |

The footage identifies the sequence but does not isolate whether the
spill's initiating contact was a particular attack or road collision.

## Strategic and experiential structure

The race asks for forward progress and local lateral spacing at once.
Remaining near another rider enables the combat branch and reduces
space to react to traffic. A recoverable crash can cost several places
because the rider must physically return and regain speed. The third
place is enough without catching the two riders ahead.

## Replay and variation

- Begin with starter balance, bike and Alaska at Level 1.
- Track the nearest name while overtaking, then compare the attached
  bike, separated rider and remounted states after a nonterminal fall.
- Compare the place cut and balance before selecting a second track.
  Test wreck and fourth separately if their outcome is needed.

## Adjacent systems and history

The original cartridge's later levels extend the course and change
payouts and opponent pressure. Nitro requires an eligible motorcycle.
Police fines, weapon types, shop purchases and password retention are
documented but do not decide the selected result.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-1067, ACT-1068 | On-foot steering, nearest-rival strike and direct bike control |
| System Behaviour | SYS-515, SYS-519, SYS-2325, SYS-2326 | Autonomous field, payout, separated recovery and independent condition |
| Constraint | CON-966 | Usable same bike required after falling |
| Information | INF-205, INF-781 | Live race, condition and nearest-rival view |
| Objective | OBJ-150 | Qualify in one race |
| Time | TIM-003 | Live running clock and rivals |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `906` (`GAME-0001`–`GAME-0906`).
- Exact genome matches: none.
- Tied near matches: `GAME-0242` — Asphalt Legends (`5 / 25 = 0.200000`); `GAME-0276` — Forza Horizon 5 (`4 / 20 = 0.200000`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Asphalt Legends (GAME-0242)](../a-f/asphalt-legends.md) | INF-205, OBJ-150, SYS-515, SYS-519, TIM-003 | Both races classify a qualifying place and retain the result in a competitive field. Asphalt's scoped Classic event asks for timed choice of TouchDrive lines, with nitro as a separate stock. Alaska asks for direct bike steering, close combat and physical recovery of the same bike. | Near, `0.200000`. |
| [Forza Horizon 5 (GAME-0276)](../a-f/forza-horizon-5.md) | INF-205, SYS-515, SYS-519, TIM-003 | Both run an autonomous field with live instrumentation and retain a settled driving result. Forza's opening uses ordered checkpoint passes and a first-place objective; Alaska classifies a top-three point-to-point result even with the rider temporarily on foot. | Near, `0.200000`. |

## Taxonomy impact

Reuse six genes. Admit six for dedicated mounted strikes, embodied
bike controls, separate vehicle and rider recovery, independent damage
and visible condition, and the operable-bike rule.

## Negative results

- `ACT-696` depends on the shared attack action having a documented
  non-attack fallback. The Genesis attack button is a dedicated
  combat command. Missing local eligibility does not promise a stunt.
- `SYS-1424` resolves a reset-to-track request. Here the separated
  rider returns to the original bike through traversable road space.
- `SYS-979` concerns a living companion with autonomous escape
  after dismount. The object left on Alaska's road is the motorcycle.
- No exact spill trigger, hidden stamina coefficient or measured
  equivalence between regional releases is claimed.

## Delta summary

Alaska supplies a complete race where the clock and live field
continue through a physically recovered motorcycle and a top-three finish.

## New facts

- [Observation | Corroborated | High] The fall temporarily
  replaces mounted control with a foot approach to the same bike
  (RR-005).
- [Observation | Corroborated | High] Finishing third of the
  observed Alaska race qualifies and raises the displayed cash
  balance from $1,000 to $1,800 (RR-007).

## New genes

- [Observation | Corroborated | High] ACT-1067, ACT-1068,
  SYS-2325, SYS-2326, CON-966 and INF-781.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 645](../../../research/taxonomy-changes/TAXONOMY_CHANGE_645.md).

## New questions

- How many matched recoverable spills lead to a wreck on the
  original starter bike, and can the result be reproduced?
- Does a fourth-place finish in the same race retain any cash but
  leave the route unqualified?

## Next recommended game

- [Hypothesis | Limited | Medium] SIGNALIS, full Xbox One release.
- Optimisation criterion: follow the approved genre and platform
  rotation with a limited-inventory route.
- Expected information gain: contrast live racing loss with the
  choice to reserve ammunition and carry a required object.
- Backlog impact: continue Selection 085 in its approved order.

## Why this game

- [Hypothesis | Limited | Medium] Qualifying after a genuine
  on-foot recovery demonstrates how a racing result can depend on
  a separate embodied rider without restarting the attempt.
