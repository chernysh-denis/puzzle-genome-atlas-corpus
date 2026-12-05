---
game_id: GAME-0880
slug: military-madness
game_title: "Military Madness"
analysis_status: reviewed
reviewed: 2026-12-05
combination_ids: []
gene_ids:
  action:
    - ACT-014
    - ACT-019
  system:
    - SYS-2282
  constraint:
    - CON-001
    - CON-034
    - CON-702
  information:
    - INF-409
  objective:
    - OBJ-427
  time:
    - TIM-018
---

# Game: Military Madness — bridge support and the REVOLT camp capture

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
A second formation can strengthen an attack without firing. Taking the
opposing prison camp can settle the battle while an enemy remains.

## Analysis scope

- Version / ruleset: North American English TurboGrafx-16 TurboChip
  `TGX030015`, developed by Hudson Soft and published by NEC.
  Konami currently lists the English release as 1990. The original
  booklet bears a 1989 copyright and some later catalogues use 1989.
  The exact North American retail day is not established here.
  Analysis target `PLAT-TURBOGRAFX-16`.
- Packet: single-player Start, basic Map 1, REVOLT. Begin with the
  opening approach to the bridge and focus on the first allied
  Bison-on-Bison exchange of Turn 2. Continue the recorded attempt
  through Charlie's capture of the opposing camp and entry to the
  ICARUS map screen.
- Primary decision loop: inspect a formation's reachable hexes and
  terrain, then move an eligible group or choose a direct attack.
  Commit attacks from a formation that can receive local support.
  Let each exchange settle before choosing another group. Use End
  to hand control to the opposing side. Move an eligible infantry
  group onto the opposing camp when its approach is open.
- Success: enter the opposing camp with Charlie while a green
  formation remains, see the prisoner-release result and the
  combat graph, then reach the named successor map.
- Included: fixed lunar hexes, Shift and Attack, formation order
  limits, terrain-dependent route cost and displayed defence,
  the bridge support effect, the two persisted counts and
  explicit side handoff, infantry camp entry and the documented
  alternative of eliminating all opposing groups.
- Excluded: exact support eligibility for every geometry or unit,
  counterfire order and casualty formulas, separate encirclement
  modifiers, precise Zone of Control costs, factories, transport,
  indirect fire, passwords, later maps, two-player and Mini-specific
  behaviour. No 50-turn loss or alternate clear is reproduced.
- Direct-play status: no personal cartridge or emulation session.
  Reviewed the English booklet visually, regional product evidence
  and two independent firsthand guides. Inspected an attributed
  English ruleset recording in the background without audio.
  The exact cartridge revision and playback hardware are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MMAD-001 | TGX030015 is the North American English TurboGrafx-16 TurboChip. Konami lists Military Madness as 1990 and the original booklet prints a 1989 copyright. | Confirmed | Corroborated | High | P1 front matter, P2 English game line-up, P3 photographed retail packaging. |
| MMAD-002 | Shift exposes a connected range for the selected group and commits a legal destination. Class and terrain constrain the route. Direct Attack targets an adjacent group. End hands the command phase to the opposing side. | Observation | Corroborated | High | P1 printed pp. 4–7 and 10–11; G1/G2; W1 about 00:32–01:04, 01:11–01:21 and 04:00–04:10. |
| MMAD-003 | The first Turn 2 Bison exchange starts at eight elements per group. The Support Effect display raises the allied attack value from 400 to 600 while the enemy's displayed attack stays 400. Terrain separately shows 5% and 0%, with the allied defence display changing from 320 to 336. | Observation | Corroborated | High | W1 about 01:02–01:10; P1 printed pp. 10–11 distinguishes support and terrain; G1 discusses the bridge formation. |
| MMAD-004 | The two groups return to the board with six allied and five opposing elements. The selected enemy group remains on the bridge, which is labelled with 0% terrain protection. | Observation | Direct | High | W1 about 01:09–01:13, compared with the two eight-element groups before the exchange. |
| MMAD-005 | Charlie enters the opposing prison camp on Turn 5 while one opposing formation remains. The prisoner-release message and graph mark the win, and the next operation map is ICARUS. Destroying all opponents is a separate winning test documented in the booklet. | Observation | Corroborated | High | W1 about 04:10–04:22; P1 printed pp. 2–3 and 10; G1 REVOLT route. |

## Basic data

- P1: [Original English Military Madness TurboGrafx-16 booklet](https://r.mprd.se/TurboGrafx-16/TG16-PCE/EXTRAS/Manuals/Military%20Madness%20%28U%29.pdf).
  Printed pp. 2–3 give both winning predicates. Pages 4–7 show Shift,
  Direct Attack, the board readouts and End. Pages 10–11 separate
  terrain, support, encirclement and zones of control.
- P2: [Konami's English TurboGrafx-16 title line-up](https://www.konami.com/games/pcemini/lineup/jp/en/).
  Konami dates the English title to 1990 and distinguishes it from
  Nectaris in its Japanese list. The Mini is an authorised later
  distribution and is not the hardware used to establish this analysis.
- P3: [Original TurboChip and package photographs with catalogue data](https://nectaris.tg-16.com/intro-nectaris-pcengine-military_madness-turbografx.html).
  The photographed regional issue identifies the NEC product.
  The archive explicitly leaves the 1989/1990 shipping boundary open.
- W1: [Raoh Retro's English TurboGrafx-16 walkthrough](https://www.youtube.com/watch?v=GYrVJ9UCsJ8&t=58s),
  January 5, 2023. The English REVOLT board and Bison/Charlie labels
  are visible. Watch the first Turn 2 attack and results from about
  01:02–01:13. The camp capture is around 04:11–04:16, with the graph
  around 04:18 and the ICARUS card around 04:21.
- G1: [gam3fr3ak13's TurboGrafx-16 walkthrough](https://gamefaqs.gamespot.com/tg16/589030-military-madness/faqs/47773).
  Sections 1.7–1.9 separate terrain, control, support and encirclement.
  Section 2.2.1 documents the bridge and camp route for REVOLT.
- G2: [Clovershroom's walkthrough for the English game](https://gamefaqs.gamespot.com/tg16/589030-military-madness/faqs/53871).
  Its gameplay sections corroborate choosing a viable Shift hex,
  direct-attack highlighting, infantry camp eligibility and separate
  terrain effects. No numerical support formula is taken from it.
- Family: `FAM-009`. Choose positions in response to the opposing
  formations and retain an infantry route to the alternate terminal.

## Mechanical decomposition

### Action Genes

- `ACT-014` — Select one available formation and use Shift to
  occupy an eligible destination. On Turn 5, Charlie chooses the
  camp hex this way. MMAD-002, MMAD-005.
- `ACT-019` — Select an available Bison and commit its Direct
  Attack against an eligible adjacent group. MMAD-002–MMAD-003.

### System Behaviour Genes

- `SYS-2282` — A separate eligible allied formation contributes
  local support to the committed direct exchange. Its contribution
  changes combat strength without taking a separate attack order.
  Terrain is evaluated separately in the same display. The
  supporting Bison neighbour is distinct from the acting Bison's
  current group count. MMAD-003–MMAD-004.
- Resolution order: commit the target, display combat strength and
  modifiers, settle and retain the numbers of surviving elements,
  return to the map. A subsequent qualifying camp entry settles
  the stage rather than opening another exchange.

### Constraint Genes

- `CON-001` — A fixed array of lunar hexes provides stable
  identities for the formations, terrain and camp. MMAD-002.
- `CON-034` — An ordinary grounded formation has its own movement
  and direct-attack allowance. It can move before committing the
  attack. Other allied formations still have their own commands.
  No generalisation to artillery, transports or buggies. MMAD-002.
- `CON-702` — The selected group's budget is evaluated against
  terrain costs and restrictions. A bridge preserves road-style
  movement, while off-road choices change the available route.
  Exact individual movement costs remain outside scope. MMAD-002.

### Information Genes

- `INF-409` — Read unit count, current position, order state and
  terrain, and show reachable hexes for the selected formation.
  The displayed modifiers on commitment are evidence for the
  rule rather than advance disclosure of final losses. MMAD-002–MMAD-004.

### Objective Genes

- `OBJ-427` — Settle the map immediately on eligible infantry's
  capture of the opposing prison camp, even with an opposing
  formation still active. The alternative is elimination of the
  entire opposing force. MMAD-005.

### Time Genes

- `TIM-018` — Use any legal subset of orders across the acting
  side's formations. End passes control. The next allied phase
  returns after the computer's separate phase. MMAD-002.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| REVOLT shows the opening groups and the road across the valley | Select an Allied group in Shift and inspect the connected hexes | The overlay identifies currently eligible destinations. Commit a hex to advance one group; other groups retain commands. | MMAD-002 |
| Turn 2, allied Bison on 5% terrain, an allied Bison beside the approach and an opposing Bison on the bridge | Commit the marked adjacent enemy in Attack | Support changes the allied attack display from 400 to 600; terrain is separately displayed as 5% versus 0%. | MMAD-003 |
| Eight elements on each side of the selected exchange | Allow the exchange to resolve | The allied group has six elements and the opposing group has five. Both remain on the map. | MMAD-004 |
| Turn 5, Charlie next to the opposing camp and an opposing group still active | Confirm Shift into the vacant camp hex | The recording still shows one opposing group when Charlie enters. The result credits freeing prisoners without an additional attack. The combat graph and ICARUS follow. | MMAD-005 |

## Strategic and experiential structure

Support comes from the location of another formation rather than stacking
all vehicles into the one selection. The supported exchange still costs
allied elements. The later victory follows infantry reaching the camp.
The evidence does not claim the exact first exchange is required for that
capture or that five turns is the earliest possible clear.

## Replay and variation

The booklet documents full enemy elimination as a separate positive
terminal. The two guides describe bridge and camp paths, but unit
selection and combat results can vary. No comparison of repeat runs
with identical orders and no deterministic damage law is claimed.

## Adjacent systems and history

The original booklet describes factories, repairs, transport and
encirclement as separate mechanisms. The recorded exchange isolates a
displayed support increase without requiring the encirclement rule.
The PlayStation update and the Japanese Nectaris release are different
fixtures, irrespective of shared setting or rules.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-014`, `ACT-019` | Formation, chosen hex, Direct Attack, opponent |
| System Behaviour | `SYS-2282` | Nearby allied contribution at the bridge, separate terrain display, retained elements |
| Constraint | `CON-001`, `CON-034`, `CON-702` | Stable hexes, individual order limits, terrain and movement class |
| Information | `INF-409` | Reachable cells, terrain percentage, current formation count and activity |
| Objective | `OBJ-427` | Infantry entry to opposing prison camp or elimination |
| Time | `TIM-018` | Ordered whole-side command intervals and End |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `879` (`GAME-0001`–`GAME-0879`).
- Exact genome matches: none.
- Tied near matches: `GAME-0416` — Advance Wars (`7 / 14 = 0.500000`).
- Supported combination subsets: none.
- Scan date: 2026-12-05.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0416` — Advance Wars | `ACT-014`, `ACT-019`, `CON-001`, `CON-034`, `CON-702`, `INF-409`, `TIM-018` | Both expose terrain and selectable destinations before unit orders, then hand off the acting side. In scoped Terrain Intel, surviving units fight from square cells and completing the mission requires eliminating the hostile set. In REVOLT an eligible nearby group can raise direct attack strength, and infantry can complete the objective by entering the camp while hostiles remain. | Near, `0.500000` |

## Taxonomy impact

[Taxonomy Change 619](../../../research/taxonomy-changes/TAXONOMY_CHANGE_619.md)
records local support and the camp-or-elimination terminal. Terrain
grades, bridge orientation and recorded numbers are parameters.

## Delta summary

Local allied presence contributes distinct strength to the first
battle instance. The camp is a separate winning route that does not
wait for combat on the rest of the map.

## New facts

- MMAD-003 discloses the support contribution before the terrain line.
- MMAD-004 retains different surviving counts with both groups active.
- MMAD-005 witnesses the alternate terminal with an opposing group visible.

## New genes

- `SYS-2282` and `OBJ-427`.

## New combinations

- None. No verified proper subset matches the packet.

## Taxonomy changes

- Two additions, seven reuses. See
  [Taxonomy Change 619](../../../research/taxonomy-changes/TAXONOMY_CHANGE_619.md).

## Negative results

- No exact retail day or ROM revision has been inferred from copyright.
- The record gives no categorical list of supporting hexes outside the example.
- No elimination clear, exact casualty formula or 50-turn outcome was tested.

## Follow-up

An instrumented replay could hold the two attacking groups and their
terrain fixed, then move only the supporting formation to bound the
support region and the change in combat strength.
