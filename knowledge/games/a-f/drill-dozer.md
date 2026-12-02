---
game_id: GAME-0793
slug: drill-dozer
game_title: Drill Dozer
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-303
    - ACT-977
  system:
    - SYS-2139
    - SYS-2140
  constraint: []
  information:
    - INF-687
  objective:
    - OBJ-026
  time:
    - TIM-003
---

# Game: Drill Dozer

## Analysis scope

- Version / ruleset: full commercial North American English Game Boy
  Advance cartridge AGB-V49E-USA, February 2006. The North American
  booklet specifies the rules. Its digital host is Nintendo's European
  site. Only the retail cartridge rules are admitted.
- Structured analysis target: `PLAT-GAME-BOY-ADVANCE`, Area 1-1
  Skullker Hideout from ordinary control after the pit fall through the
  first self-repairing barrier and the next addressed doorway.
- Entry: Jill is in the controllable Drill Dozer after the scripted fall.
  Only the starting gear is available. The first drill lesson and brittle
  wall lie ahead before the hideout.
- Primary decision loop: walk or jump to a reachable obstacle. Hold a
  drill direction and use the tool against the constructed surface.
  When the first self-repairing barrier blocks the floor route, climb to
  the red gearbox and obtain the second gear. Return to the barrier.
  Hold the initial spin until the shift cue, release and re-press the
  same shoulder button on the cue and keep holding on the higher gear.
  Wait for successful breach before walking to the next door.
- Exit: the first self-repairing barrier is gone. Jill has opened the
  nearby separate doorway and regained ordinary control in the next
  room. The following encounter does not enter this analysis.
- Included: local walking and jumps, drilling reachable walls and the
  gearbox, area-local gear eligibility, temporary active gear, drill
  gauge and shift window, barrier resistance and credited passage.
- Excluded: the setup cinematics, collecting optional chips and treasure,
  later encounters and fixtures, third-gear acquisition, area settlement
  and repeated stages, precise internal timing and repair rates,
  rumble implementation, codes and later regional or digital editions.
- Direct-play status: no local cartridge or emulator execution. The
  serial-specific booklet and two attributed English recordings establish
  the scoped sequence. Their exact binaries, physical input timing and
  capture hardware are unverified. Media was inspected silently in frames.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `DD-001` | Game Freak's full English North American Drill Dozer is Nintendo's February 2006 Game Boy Advance cartridge AGB-V49E-USA. | Confirmed | Corroborated | High | P1 cover, P2, D1, D2 |
| `DD-002` | Jill walks and jumps to reachable surfaces. Holding R or L spins the drill in the corresponding direction, and directional movement is possible while drilling. Ordinary brittle walls and tutorial blocks in the opening yield to first gear. | Observation | Corroborated | High | P1 pp. 8–15, W1 2:50–4:09, W2 3:40–5:28, C1 |
| `DD-003` | Drilling open the red gearbox and taking its gear grants the ability to shift again. The gear is available while ordinary non-drilling control continues. The in-progress drill spin must still be shifted from its starting gear. | Confirmed | Corroborated | High | P1 pp. 10–11, 18–19, W1 4:38–5:25 and 5:56–6:01, W2 6:08–7:21 |
| `DD-004` | Continuing a lower-gear spin fills the drill gauge and exposes a short shift opportunity. Briefly release and press the same shoulder button at the cue, then hold again to sustain the newly active gear. Pressing the opposite shoulder changes drill direction and serves a separate rule. | Confirmed | Corroborated | High | P1 pp. 10–11, W1 5:04–5:25, W2 6:39–7:25 and 7:55–7:58 |
| `DD-005` | The first barrier can repair itself while being drilled, as Gearmo explains on approach. Sustained second-gear contact exhausts its remaining durability, removes the barrier and lets Jill continue. The exact repair rate and a controlled first-gear failure are unmeasured. | Observation | Corroborated | High | W1 4:17–4:35, 5:41–5:48; W2 5:32–6:01, 7:54–8:01; C1 |
| `DD-006` | The drill's gear markers, current shift gauge and the barrier's lower remaining-durability bar occupy different display channels. The first demolition has a subsequent acknowledgement, walk and authored doorway before the next room's ordinary control. | Observation | Corroborated | High | P1 pp. 12–13, 18–19, W1 5:41–6:11, W2 7:55–8:30 |

## Basic data

- Release / origin: Game Freak, Nintendo of America, early February 2006.
  Catalogue listings give February 6 and the reproduced Nintendo shipping
  announcement was published February 7.
- Platform: North American Game Boy Advance English retail Game Pak
  AGB-V49E-USA. The booklet identifies built-in rumble. Its intensity
  and hardware behaviour are outside the scoped crossing.
- Mechanical families: real-time system pressure (`FAM-010`) and
  ordered dependency sequencing (`FAM-017`). A recovering obstacle
  gives the timed tool action a purpose. The route orders the
  acquisition, active shift, sustained contact and crossing.

### Sources and limits

- P1 — [Nintendo's AGB-V49E-USA instruction booklet](https://www.nintendo.com/eu/media/downloads/games_8/emanuals/game_boy_advance_8/Manual_GameBoyAdvance_DrillDozer_EN.pdf).
  The cover identifies the edition, pp. 8–15 explain commands and tool
  timing, and pp. 18–19 explain gear availability and area boundaries.
  Viewed the relevant printed spreads as page images. Gear loss at area
  completion is documented, outside the selected route.
- P2 — [Nintendo of America's shipping announcement, preserved by Nintendo World Report](https://www.nintendoworldreport.com/pr/11040/noa-ships-drill-dozer).
  Confirms the shipped Game Boy Advance product and Game Freak.
- D1 — [Photographed North American cartridge](https://gbhwdb.gekkio.fi/cartridges/AGB-V49E-0/).
  The cartridge and board images attest the physical release identity.
  No captured executable is matched to that individual cartridge.
- D2 — [Release catalogue](https://www.mobygames.com/game/21288/drill-dozer/releases/).
  Supports the North American date and distinguishes the Wii U release.
- W1 — [isnt's Longplays, English GBA capture](https://www.youtube.com/watch?v=QU3koSgMbg8).
  Sampled the first blocks at 3:15–4:06, the barrier explanation from
  about 4:17, red gearbox break and pickup at 4:44–4:49, shift lesson
  and live gate break at 5:42–5:45. A new first-gear spin is visible
  past the broken gate near 5:57. The next room is reached after
  the transition near 6:03–6:06. The description's 2005 date
  refers to original release history rather than the retail US date.
- W2 — [xRavenXP, English US-labelled GBA capture](https://www.youtube.com/watch?v=v1XtGIDu86Y).
  Sampled the barrier and detour from 5:29, the gear and instructional
  exchange at 6:10–7:25, the resumed shift at 7:55–7:57, barrier loss
  by 7:58 and ordinary movement beyond the following door near 8:30.
  Distinct timings from W1 corroborate rule order. Neither capture
  identifies a hash or records physical button contacts.
- C1 — [Grawl's contemporaneous walkthrough, Area 1-1](https://gamefaqs.gamespot.com/gba/928398-drill-dozer/faqs/41529).
  Corroborates the first self-repairing barrier, gearbox detour,
  shift and doorway. Its later hazard tactics are outside scope.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Walk and jump to directly position Jill's machine
  beside ordinary walls, the upper gearbox and the first fixed barrier.
  Evidence: DD-002, DD-005.
- `ACT-303` — Bring the held rotating drill to an eligible constructed
  surface and sustain its effect to breach it. Fragile walls and boxes
  can yield in first gear. This barrier needs the higher output.
  Evidence: DD-002, DD-005.
- `ACT-977` — Fill the gauge with the current spin, release and
  reapply its button at the displayed shift window, then keep it
  held to continue the shifted drill's work. Evidence: DD-003–DD-004.

### System Behaviour Genes

- `SYS-2139` — Breaking the red casing exposes its gear. Collection
  raises the maximum available tier for the current area. A fresh
  spin begins at first gear even while the second remains available.
  Evidence: DD-003, DD-006.
- `SYS-2140` — The barrier can restore durability during attempted
  contact. In the witnessed solution, the higher gear sustains enough
  effective damage to complete the breach and leave the route open.
  Evidence: DD-005.

### Constraint Genes

- Tool contact and the supported second-gear shift are carried by
  the work and eligibility rules. No numeric minimum gear value
  beyond this particular documented gate is generalised.

### Information Genes

- `INF-687` — Read separately the owned gear marks, active gear and
  fill-to-shift gauge, and the target's local remaining durability.
  Evidence: DD-003–DD-006.

### Objective Genes

- `OBJ-026` — Open and cross the connected route to the next
  reachable room. Owning the gear or hearing the shift lesson alone
  leaves the local traversal unfinished. Evidence: DD-005–DD-006.

### Time Genes

- `TIM-003` — The drill and target continue processing while the player
  times the next press and sustains contact. No overall stage deadline
  is inferred. Evidence: DD-004–DD-005.

## Reproducible transitions

| Before | Action | Visible or documented result | Evidence |
| --- | --- | --- | --- |
| Ordinary control with one available gear after the pit. | Reach a brittle constructed wall and hold the local drill. | The wall collapses and the first hideout rooms become reachable. | DD-002 |
| The first self-repairing barrier interrupts the floor route. | Take the nearby raised route, drill the red casing and collect the loose gear. | The second gear is now available. Further work still starts with first gear. | DD-003, DD-005 |
| The drill is spinning in first and a second gear is available. | At the cue, briefly release and re-press the same shoulder, then hold. | The active gear becomes two. Continued drilling keeps the higher output during that spin. | DD-004 |
| The barrier remains in contact during second gear. | Sustain the drill until the lower barrier gauge empties. | The column disappears and the scene acknowledges the breach. | DD-005, DD-006 |
| The first barrier is gone. | Walk beyond it and use the contextual command at the separate door. | The next room becomes controllable with the second gear still owned. | DD-006 |

## Strategic and experiential structure

- Recognising a regenerating barrier redirects the player to the
  gearbox. The visible reward raises the ceiling and does not solve
  the timing step on contact with the barrier.
- The local cue relates timing to the same input already driving the
  drill. The player must separate a deliberate re-press from holding
  too long or changing the drill's direction.
- Retryable local execution follows from the observed new first-gear
  spin with the second gear still owned. Neither recording samples
  every failed input window, nor a controlled defeat or reload.

## Replay and variation

- The clips spend different amounts of time on dialogue and movement
  but show the same route dependency and the two separate gauges.
  Only the first gate's second-gear outcome is claimed.
- The booklet says area completion removes the acquired gears.
  That statement delimits the capability without implying the
  recorded room transition is a new area.

## Adjacent systems and history

- Later socket lifts and recoil movement apply drill rotation to
  other fixtures. They do not establish conditions for this gate.
- The Wii U Virtual Console release is a separate distribution.
  The release metadata and controls used here specify the US Game Pak.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-303`, `ACT-977` | grounded and airborne locomotion, tool contact, same-button re-press |
| System Behaviour | `SYS-2139`, `SYS-2140` | current-area gear capacity, new-spin state, regeneration and breach |
| Constraint | none | contact and gate resistance carried by the work rules |
| Information | `INF-687` | owned gears, active spin and shift cue, remaining barrier durability |
| Objective | `OBJ-026` | floor crossing and ordinary control beyond the separate door |
| Time | `TIM-003` | live shift and contact window |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `792` (`GAME-0001`–`GAME-0792`).
- Exact genome matches: none.
- Tied near matches: `GAME-0743` — Still Wakes the Deep (`3 / 11 = 0.272727`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0743` — Still Wakes the Deep | Direct movement, a bounded destination and live timing on the route. | Still Wakes the Deep uses a physical reach and held support around a failing rig. Drill Dozer commits a timed shift with a locally found gear and removes a regenerating obstruction by sustained tool contact. | Near, `3 / 11 = 0.272727` |

## Taxonomy impact

- Four definitions reused and four added. See
  [Taxonomy Change 534](../../../research/taxonomy-changes/TAXONOMY_CHANGE_534.md).
- No earlier definitions, signatures, platforms or combinations changed.

## Negative results

- Opening a gearbox grants shift eligibility and does not immediately
  spin the drill at the highest owned gear.
- The active gear, spin gauge and barrier bar represent separate state.
  The cue marks an available action and does not show breach settlement.
- The scope does not estimate the recovery rate, exact timing
  tolerance, alternate barrier solutions or cartridge-specific rumble.

## Delta summary

## New facts

- [Observation | Corroborated | High] Pickup raises the area's available
  tier, while an ordinary fresh spin still starts at first gear.
- [Observation | Corroborated | High] Following the live cue can activate
  enough drill output to remove the first self-repairing barrier.

## New genes

- [Observation | Corroborated | High] Same-input timed upshift,
  area-local eligibility, breach against self-repair and separate
  eligibility, timing and target displays.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_534` accepts
  four definitions.

## New questions

- What is the exact same-button shift window on documented North
  American hardware?
- How quickly does this first barrier repair under controlled lower
  gear and interrupted attempts?

## Next recommended game

- [Hypothesis | Limited | Medium] GAME-0794 OPUS: Prism Peak.
  Follow one camera decision and its explicit result on the native
  commercial Nintendo Switch 2 release.

## Why this game

- [Observation | Corroborated | High] The first gate connects item
  acquisition, a short input transition, tool contact and a
  distinct route result inside a single reproducible packet.
