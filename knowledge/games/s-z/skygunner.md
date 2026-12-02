---
game_id: GAME-0817
slug: skygunner
game_title: SkyGunner
analysis_status: reviewed
reviewed: 2026-12-02
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-496
    - ACT-691
    - ACT-999
  system:
    - SYS-1411
    - SYS-2182
  constraint:
    - CON-928
  information:
    - INF-706
  objective: []
  time:
    - TIM-003
---

# Game: SkyGunner — Femme's first fighter interception

## Analysis scope

- Version / ruleset: original North American English-text PlayStation 2
  commercial disc, NTSC U/C, product `SLUS-20384`. Atlus announced
  shipment in June 2002. The disc revision in the recordings is unknown.
- Entry and exit: begin when Femme is told to shoot the Merveilleux
  hangar door in Story scene 1. Exit the hangar, then follow the first
  attack against the Premier fighters. Stop after the first Fireworks
  salvo pays the observed five-hit award, before the next pass.
- Primary decision loop: break the door with gunfire and boost out.
  In the dogfight, use the selected target as a camera reference.
  Steer into position or use Active Turn to bring the nose around.
  Hold the optional-weapon control over eligible fighters to acquire
  locks, then release it to launch Fireworks. Watch temperature and
  ammunition separately from earned cash.
- Completion: the hangar opens and Femme reaches the fighters. In the
  reviewed trace the Fireworks counter drops from 20 to 17 as the first
  salvo launches. An explosion displays five hits and a 7,500 award.
  The aircraft keeps moving after the award.
- Included: continuous pitch and bank, camera targeting and tail view,
  available Active Turn and speed boost, gunfire debit, finite Fireworks
  volley and shared engine-heat gate. Threshold and recovery rules come
  from the original booklet. The first trace does not exhaust the heat
  budget.
- Excluded: exact acquisition time, steering rates, heat and cooling
  coefficients, forced replacement-target algorithm, boss stages, later
  phases of scene 1, alternative pilots, full scene settlement, failure
  and continue, and the PS4/PS5 emulated reissue.
- Direct-play status: no own disc or PS2 session. The original printed
  control diagrams and publisher description were compared with English
  PS2 footage inspected in silent background frames. The capture
  hardware report is attributed to the recorder. Disc revision, region
  lock, or pad input cannot be independently recovered from the video.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SG-001 | The original North American retail disc is an English-text PS2 product, distinct from the later emulated PlayStation Store release. | Observation | Corroborated | High | P1, P2, P3, P4 |
| SG-002 | Shoot the closed hangar door with the machine gun. With the opening clear, speed boost carries Femme outside. | Observation | Corroborated | High | P1 pp. 3, 9, W1, S1 |
| SG-003 | Camera targeting keeps the selected subject on screen. Short Triangle changes the eligible target and a held Triangle changes the view. Independent pitch and bank orient the plane. Active Turn explicitly turns Femme toward the target. | Observation | Corroborated | High | P1 pp. 3, 10–13, P3, W1, S1 |
| SG-004 | Hold Circle with the sight over eligible targets to acquire pending optional-weapon locks. Release it to launch. Square fires the machine gun. The weapon display and acquired marks are separate from the camera's target display. | Observation | Corroborated | High | P1 pp. 3, 9, 11–13, W1, S1 |
| SG-005 | Optional weapons and the special manoeuvre raise engine temperature. An overheat disallows boost, special manoeuvres and optional weapons until sufficient cooling. | Observation | Corroborated | Medium | P1 pp. 9, 13, 15, W1, S1 |
| SG-006 | Ordinary machine-gun use debits the running prize total, which also receives defeat awards. The opening door fire precedes a red negative total. | Observation | Corroborated | High | P1 p. 14, W1, S1 |
| SG-007 | The first fighter pass in W1 shows Fireworks marks, a 20-to-17 ammunition change and a five-hit award. At least one attack and its credit settle separately from acquisition. | Observation | Direct | High | W1 |
| SG-008 | While the player steers or acquires locks, the aircraft and fighters continue moving and the chance to hit changes live. | Observation | Corroborated | High | P1 pp. 10–13, W1, S1 |

## Basic data

- Release / origin: PixelArts game published by Atlus in North America.
  Atlus announced shipment of the PS2 base game in June 2002.
- Platform or physical form: `PLAT-PLAYSTATION-2`, NTSC U/C retail
  disc `SLUS-20384`. Original English text.
- Mechanical families: `FAM-010` for continuous autonomous movement,
  moving alignment opportunities and cooling during live input.
- Primary sources accessed 2026-12-02:
  - P1: [North American retail instruction booklet scan](https://www.videogamemanual.com/PS2/SkyGunner%20%28USA%29.pdf).
    Printed p. 3 specifies the controls, pp. 9–13 the display, camera,
    lock acquisition and special tools, and pp. 14–15 price and heat
    rules. Use the photographed Circle and Square glyphs. A machine
    transcription can swap them in the battle tips.
  - P2: [PS2 disc and packaging record](https://psxdatacenter.com/psx2/games2/SLUS-20384.html).
    The artifact scans identify the English North American disc.
  - P3: [Atlus original product overview](https://web.archive.org/web/20060219011753/http://www.atlus.com/sg/)
    and [June 26 shipment bulletin](https://worthplaying.com/article/2002/6/26/news/4444-skygunner-ps2-ships-to-stores/).
    Publisher materials identify the commercial edition and Femme's
    target-oriented manoeuvre. June 26 is the bulletin date.
  - P4: [PlayStation Store PS4/PS5 product](https://store.playstation.com/en-us/concept/10011230).
    The separate commercial emulated release includes added save and
    rewind features. No version equivalence is claimed.
- Firsthand records accessed 2026-12-02:
  - W1: [pewDmew, SkyGunner Femme PS2 recording](https://www.youtube.com/watch?v=WpIBVHU1hg4&t=293s).
    Published July 24, 2022 and attributed to original PS2 hardware.
    At 04:53–05:03 the door prompt, gunfire and opening appear.
    At about 05:13–05:24 the exit prompt and powered departure
    appear. Around 06:25–06:31 the fighter objective gives way to
    flight. The plane banks and lock markers appear from roughly
    06:34–06:40. The ammunition change and impact follow, with the
    five-hit credit visible at 06:43–06:46.
  - W2: [World of Retro Gameplay, USA PS2 First Look](https://www.youtube.com/watch?v=UPNEcccoWIo&t=254s).
    Separate English USA-labelled capture. Around 04:21 the settings
    show camera-targeting and control options. Around 04:50 the
    aircraft selection identifies Femme, Branché and Active Turn.
    It corroborates setup rather than the exact five-hit event.
- Supplementary contemporary account accessed 2026-12-02:
  - S1: [Kewne3000 mechanics and walkthrough](https://gamefaqs.gamespot.com/ps2/471626-skygunner/faqs/18471),
    controls, prize money and Femme scene 1. Used to cross-check the
    separate camera and weapon inputs and the hangar sequence.

## Mechanical decomposition

### Action Genes

- `ACT-008`: directly pilot Branché with pitch and bank while its position
  changes. The player flies the approach instead of ordering a destination.
- `ACT-496`: trigger an authored aircraft manoeuvre. The hangar exit
  shows the speed boost. Active Turn is Femme's available discrete
  way to turn the nose toward the selected target.
- `ACT-691`: hold the optional-weapon control while aligning the sight
  with eligible aircraft. Release that control to launch the pending
  Fireworks volley.
- `ACT-999`: choose an eligible live subject for camera tracking, then
  steer the aircraft separately. Tail view remains available. Choosing
  a camera subject alone does not commit the aircraft's attack.

### System Behaviour Genes

- `SYS-1411`: accumulate qualifying target locks before release. The
  salvo then flies and resolves. The five-hit award through blast and
  damage does not count the number of acquired locks.
- `SYS-2182`: the basic gun charges the signed live prize ledger for
  firing. A defeat awards money on the same ledger. The opening door
  sequence can leave a negative running amount before any award.

### Constraint Genes

- `CON-928`: heat from optional weapons and the special manoeuvre
  accumulates against one engine threshold. An overheat blocks optional
  weapons, the special manoeuvre and boost until the engine cools.

### Information Genes

- `INF-706`: the view's current target and the nose sight's separate
  optional-weapon marks identify two different relations. The stock
  count and engine thermometer show what can be spent or readied.

### Objective Genes

- None independently scoped. The encounter announces defeat of the enemy
  fighters. The packet stops after one award, not full scene clearance.

### Time Genes

- `TIM-003`: the fighters and the player aircraft move in real time.
  The current alignment and firing opportunity change during the input.

## Reproducible transitions

| Before | Choice or event | Bounded resolution | Claim |
| --- | --- | --- | --- |
| Door blocks the hangar passage | Use the forward machine gun | Gunfire breaks the door. The live prize balance can decrease before any fighter is defeated. | SG-002, SG-006 |
| Open hangar | Use boost on the departure path | Branché moves outside before the first fighter engagement. | SG-002 |
| Fighter selected by the target display | Bank or pitch, or request the available Active Turn | The camera can retain the chosen fighter while the nose comes around. Weapon alignment is its own step. | SG-003 |
| Sight near eligible aircraft | Hold Circle and line up the sight | Pending weapon marks appear. The target display and ammunition remain distinct. | SG-004 |
| Pending Fireworks locks | Release Circle and allow the volley to travel | The footage shows 20 to 17 shots, then the five-hit and 7,500 credit display. | SG-004, SG-007 |
| Heat approaches its limit | Allow cooling before demanding more special actions | The booklet defines the shared temporary restriction. W1 shows temperature rising, not a full lockout and recovery test. | SG-005 |

## Strategic and experiential structure

Select a useful camera subject, then work the approach with steering and
the available manoeuvre. The separate sight is what makes the Fireworks
salvo possible. Gunfire immediately spends prize money and an optional
salvo spends ammunition and raises heat. The target cue, shot readiness
and reward arrive at different points in one live pass.

## Replay and variation

The booklet verifies both camera views and the independently acquired
optional shots. W1 supplies one successful coupled approach and award.
The separate settings footage does not prove a particular controller
configuration for W1. Repeated locks on one fighter, the exact blast
contribution from each weapon and thresholds for subsequent chains
remain outside the claim.

## Normalised genome

| Type | Genes |
| --- | --- |
| Action | `ACT-008`, `ACT-496`, `ACT-691`, `ACT-999` |
| System behaviour | `SYS-1411`, `SYS-2182` |
| Constraint | `CON-928` |
| Information | `INF-706` |
| Objective | None scoped independently |
| Time | `TIM-003` |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `816` (`GAME-0001`–`GAME-0816`).
- Exact genome matches: none.
- Tied near matches: `GAME-0391` — Uncharted 2: Among Thieves (`2 / 12 = 0.166667`).
- Supported combination subsets: none.
- Scan date: 2026-12-02.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0391` — Uncharted 2: Among Thieves | `ACT-008` and `TIM-003`. Both require direct movement while the encounter progresses. | Uncharted 2's recorded route centres on immediate on-foot movement and authored interaction. SkyGunner couples continuous flight with camera framing, independently acquired optional-weapon locks and engine heat. | Near, `2 / 12 = 0.166667` |

## Taxonomy impact

- Reuse five definitions and add four. The additions distinguish
  camera subject from attack commitment, heat-gated flight and armament,
  the separate HUD signals, and the cost of firing on a signed reward ledger.

## Adjacent systems and history

Panzer Dragoon supplies a prior example of held acquisition and released
homing fire, but its scoped route advances under rail control. Crimson
Skies supplies discrete authored manoeuvres within steerable flight.
The camera subject, aircraft aim and prize ledger form a separate group
of decisions in this PS2 scene. The later PlayStation Store reissue
adds emulation features and is outside the original rules packet.

## Delta summary

## New facts

- [Observation | Corroborated | High] A chosen camera subject and a
  pending optional-weapon lock are independently controlled.
- [Observation | Corroborated | High] Machine-gun fire can debit the
  same live balance that successful attacks fund.
- [Observation | Direct | High] The first recorded Fireworks volley
  spends three rounds and settles into a five-hit display.

## New genes

- `ACT-999`, `CON-928`, `INF-706` and `SYS-2182`.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_557` documents
  the reused volley taxonomy and four narrower operational additions.

## Negative results

- [Observation | Limited | High] No native input, timing or disc
  verification. The brief pass shows heat accumulation without the full
  threshold and recovery sequence.
- [Observation | Corroborated | High] Visible target framing does not
  establish weapon acquisition, an exact lock count or a hit.

## Follow-up

- Continue [Selection 074](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_074.md)
  with Minecraft Dungeons II on the commercial Xbox Series X|S release.
