---
game_id: GAME-0842
slug: wizball
game_title: Wizball
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-161
    - ACT-480
    - ACT-1019
  system:
    - SYS-037
    - SYS-2223
    - SYS-2224
    - SYS-2225
  constraint:
    - CON-943
  information:
    - INF-192
    - INF-728
  objective:
    - OBJ-409
  time:
    - TIM-003
---

# Game: Wizball

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: original commercial 1987 Ocean release for
  Commodore 64, with the English UK PAL retail edition as the target.
  The archived English manual covers both cassette and disk. The
  recorded C64 executables and their media and machine settings are unverified.
- Structured target: PLAT-COMMODORE-64. Solo play, Level 1, first red shade.
- Entry: choose one player and begin the grey first landscape with
  the bouncing Wizball and empty colour cauldrons.
- Primary decision loop: shoot enemies for upgrade pearls, then
  commit the highlighted movement upgrades and Catelite. Shoot red
  spheres and hold fire to guide Catelite into falling pigment.
  Track the matching contribution until the first shade is complete.
- Exit: pass the bonus wave and Wiz-Lab, then regain control with
  the first red stripe present in Level 1. Stop before entering
  another landscape or gathering pigment for a second shade.
- Included: joystick steering before and after upgrades, pearl gauge,
  shot targets, cat control and collection, pigment display, shade
  completion, bonus-to-lab sequence and recolouring.
- Excluded: other platforms and later independent remakes, two-player
  joystick assignments, later recipes, pipe traversal, bonus scoring,
  upgrade carryover after death and exact engine frame constants.
- Potential scoped modules: compare a second recipe that needs
  pigment from other landscapes or test a permanent lab perk through
  losing a life.
- Direct-play status: no personal Commodore 64 session or input trace.
  Ocean's printed instructions, two silent C64 frame sequences and
  an independently labelled code reading establish the scoped route.
  The releases can be identified from archival metadata. The captures
  do not authenticate their specific disk or cassette dumps.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `WB-001` | Ocean's C64 documentation covers cassette and disk loading and solo play. An archived working UK retail disk is identified as English PAL, 1987. | Observation | Corroborated | High | P1, P2. |
| `WB-002` | The unaided ball repeatedly bounces. Left or right changes its spin, which affects horizontal travel at a bounce. Thrust adds more direct horizontal control. The second choice in that slot, Anti Grav, stops automatic bouncing and gives vertical control. | Observation | Corroborated | High | P1 controls and Icon 1, W1 0:32–0:48, W2 3:50–4:18, T1 movement routines. |
| `WB-003` | Certain defeated enemies leave a stationary green pearl. Contact by Wizball collects it and advances the highlight along the ordered upgrade icons. A left-right waggle commits the highlighted option. | Observation | Corroborated | High | P1 icons and joystick controls, W1 0:35–0:47, W2 3:56–4:16 and 4:34–4:46. |
| `WB-004` | Thrust and Anti Grav occupy successive choices at the first slot. The third slot supplies Catelite. The small companion is absent at entry and visible before the first collected red pigment. | Observation | Corroborated | High | P1 icons 1 and 3, W1 0:39–1:05, W2 4:10–4:56. |
| `WB-005` | In solo play holding fire hands directional steering to Catelite after it becomes available. Wizball remains on the field and can keep firing. Releasing fire returns directional control to Wizball. | Observation | Corroborated | High | P1 controls, W1 0:56–1:06 and 1:17–1:26, W2 4:50–5:10, T1 controls. Motion corroborated by both recordings; the exact button sequence comes from P1 and T1. |
| `WB-006` | Hitting a red colour sphere separates falling drops from the target. Catelite can intercept the drops to add red pigment. Wizball's pearl pickup is a different contact and does not collect pigment. Other landscapes supply different pigments. | Observation | Corroborated | High | P1 gameplay, W1 0:56–1:08 and 1:19–1:26, W2 4:52–5:12 and 6:20–6:32, T1 colour stock. |
| `WB-007` | The bottom indicators separate three base stocks from the target shade. The first recipe accepts red. The code reading shows that excess of one pigment cannot satisfy another ingredient's share. The playfield leaves for the first bonus wave as the target fills. | Observation | Corroborated | High | P1 gameplay and display, W1 1:20–1:32, W2 6:20–6:38, T1 recipe and target-fill routine. The component cap comes from the code reading. |
| `WB-008` | A bonus wave follows the first completed shade, then the lab offers a permanent feature or points. On return a red strip is visible in Level 1 while most terrain is still grey. Full landscape completion requires all three shades. | Observation | Corroborated | High | P1 gameplay and Wiz-Lab, W1 1:29–1:54, W2 6:32–7:14. Persistence across later deaths was outside the trace. |

## Basic data

- Origin: Sensible Software and Ocean Software.
- Family: FAM-007. The player uses spin and bounce physics to reach
  pickups, upgrades direct steering, and intercepts falling pigment
  with a second body.
- P1: [Ocean's printed Commodore 64/128 instructions](https://www.gamebox64.com/game/wizball-ocean-tape/scans/instructions).
  Read the English panel of the first scan for joystick controls,
  coloured capsules, icon selection, cauldrons and Wiz-Lab. Use the
  remaining panels only to verify illegible sections.
- P2: [C64 preservation catalogue, source 1](https://preservation64.de/index.php?title=Wizball&oldid=61321).
  This entry identifies an archived working 1987 UK retail PAL disk.
  Metadata only. No disk image was obtained or executed.
- W1: [MontyMole1976's C64 recording](https://www.youtube.com/watch?v=uK82X9VlE38&t=32s).
  Level 1 around 0:32. Catelite appears around 0:47. See falling
  red pigment around 0:59, the full-cauldron announcement at 1:29,
  the lab at 1:38–1:47 and a partly red Level 1 around 1:50.
- W2: [AL82 Retrogaming Longplays' independent C64 recording](https://www.youtube.com/watch?v=xpivZP2O0Qg&t=220s).
  Solo play begins after 3:40. Both green bodies are visible at
  4:16. Red drops and a filling cauldron are visible around
  4:52–5:12. The colour completion notice is shown around 6:34.
  The lab appears around 6:58. Stop on returning before its
  travel through the pipe around 7:14.
- T1: [Published C64 program tracing study](https://gamesexplained.com/c64/wizball/).
  Use the movement routines at `$7F62` and `$818E`, the solo
  control description, and the colour-mix routine at `$9E2C`.
  The site identifies its labels and prose as machine-assisted.
  Treat them as a technical reading, corroborated for the
  observable transitions by the manual and two recordings.

## Mechanical decomposition

### Action Genes

- `ACT-161`: aim and commit a shot at a reachable enemy or
  colour sphere. Only specific targets yield upgrade pearls or
  pigment. `WB-003`, `WB-006`.
- `ACT-480`: commit the highlighted upgrade instead of
  collecting another pearl and advancing the selection. Thrust
  and Anti Grav occupy the same slot on successive uses. `WB-003`,
  `WB-004`.
- `ACT-1019`: use the held fire input to move Catelite in solo
  play. The primary ball remains active, and releasing fire
  gives back its directional control. `WB-005`.

### System Genes

- `SYS-037`: contact credits the appropriate moving body's
  collectible. Wizball takes an upgrade pearl, and Catelite
  takes the liberated pigment. `WB-003`, `WB-006`.
- `SYS-2223`: horizontal steering initially changes spin for
  the next bounce. Thrust allows more direct horizontal control.
  Anti Grav then ends automatic bouncing and grants vertical
  control. `WB-002`, `WB-004`.
- `SYS-2224`: the qualifying colour sphere emits falling red
  drops that can be acquired separately. `WB-006`.
- `SYS-2225`: make progress to the shade by matching its
  required pigments. A full target automatically starts the
  bonus-to-lab sequence, and play resumes with the shade
  incorporated in the landscape. `WB-007`, `WB-008`.

### Constraint Genes

- `CON-943`: only Catelite touches and credits the pigment
  stock. Shooting the sphere or touching an upgrade pearl
  does not qualify Wizball as a pigment collector. `WB-006`.

### Information Genes

- `INF-192`: the scrolling side view exposes the floor,
  obstacles and nearby targets in time to plan a shot and
  move a collector toward the drop. `WB-002`, `WB-006`.
- `INF-728`: separate red, green and blue cauldrons and a
  target cauldron show stock versus recipe progress. The
  first target uses red. `WB-007`.

### Objective and Time Genes

- `OBJ-409`: match and settle the first shade and regain
  control in Level 1 with part of the landscape recoloured.
  Two more shades remain beyond the scoped terminal. `WB-008`.
- `TIM-003`: bouncing, shots, incoming targets and falling
  drops advance while the player steers or remains idle.
  A drop needs interception during its available interval.
  `WB-002`, `WB-006`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Fresh solo landscape, no movement upgrades | Move the stick left or right | Wizball spins while retaining automatic bounce; horizontal travel updates at ground contact | Spin and direct steering have distinct response rules | `WB-002` |
| A killed enemy leaves a stationary pearl | Touch it and waggle the stick at the first highlight | The upgrade gauge advances and the committed feature adds horizontal control. Repeating at that slot with Thrust active gives Anti Grav | Collecting advances the gauge; deliberate selection commits it | `WB-003`, `WB-004` |
| Catelite is absent and the gauge is reset | Advance to the third icon and commit it | A smaller companion enters the field. Holding fire now moves that body and releasing fire returns Wizball steering | One joystick has two conditional steering recipients | `WB-004`, `WB-005` |
| Red colour sphere is within the firing path | Shoot it and guide Catelite into a falling drop | The sphere emits pigment before contact. The red stock and first target rise with collection | Release, collision eligibility and ingredient credit are distinct | `WB-006`, `WB-007` |
| Red stock and the first target are almost full | Intercept enough red drops to fill the target | Colour completion interrupts Level 1 and starts its bonus wave | The authored shade, rather than the disappearance of the last target, gates the interlude | `WB-007` |
| First bonus wave has finished | Use the lab offer and leave | The first terrain stripe is red on resumption while the rest remains uncoloured | The first shade is credited before full level completion | `WB-008` |

## Strategic and experiential structure

An early pearl can be spent on steering or left to count toward a
later slot. Thrust and Anti Grav reduce the time needed to line up
a shot; the cat gives the player a reason to aim the shot and plan
the subsequent interception separately. An intact colour sphere
and a falling drop demand different body positions. The first shade
gives visible evidence of progress before the level is cleared.

## Replay and variation

- Both witnesses move from a solo grey landscape and no companion
  to an active Catelite and the first red colour completion.
- W1 reaches the same shade sooner; the exact time and the later
  perk chosen are outside the rule for colour credit.
- A later recipe requiring different pigments and a death with
  a chosen lab perk are potential separate units.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-161`, `ACT-480`, `ACT-1019` | commit shot, highlighted slot and temporarily steer companion |
| System | `SYS-037`, `SYS-2223`, `SYS-2224`, `SYS-2225` | contact, bounce response, pigment release, credited shade |
| Constraint | `CON-943` | companion-only pigment collection |
| Information | `INF-192`, `INF-728` | local terrain, separate pigment stocks and target fill |
| Objective | `OBJ-409` | credit the first shade and return through the lab |
| Time | `TIM-003` | continuous motion and limited drop interception |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `841` (`GAME-0001`–`GAME-0841`).
- Exact genome matches: none.
- Tied near matches: `GAME-0785` — Kid Icarus: Of Myths and Monsters (`4 / 17 = 0.235294`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0785` — Kid Icarus: Of Myths and Monsters | `ACT-161`, `SYS-037`, `INF-192`, `TIM-003`: aim at local targets, collect by contact and act under real-time scrolling pressure. | Pit's route climbs a stage with its own viewport boundary, enemy and exit rules. Wizball instead spends pearls to change steering and delegates contact with pigment to a companion to restore one landscape shade. | Near, `0.235294` |

## Taxonomy impact

Reuse five definitions for aimed fire, ordered upgrade selection,
contact pickup, the viewport and real-time progression. Add seven
boundaries for two steering recipients, the staged movement response,
pigment release and eligibility, shade settlement, its indicators and
its objective. See [TAXONOMY_CHANGE_582](../../../research/taxonomy-changes/TAXONOMY_CHANGE_582.md).

## Adjacent systems and history

Tutorial text describes other icons, mixed recipes and links among
landscapes. The first shade precedes the first trip for another pigment
and does not require a particular lab perk or score award.

## Delta summary

Add the first colour restoration on the original Commodore 64
release and its bilingual presentation, from pearl upgrades and
Catelite control to colour credit after the lab.

## New facts

- A stationary green pearl advances the selectable feature, while
  pigment drops fall and can only be credited through Catelite.
- The first red target triggers the interlude and a partial Level 1
  recolouring while two other shades remain.

## New genes

- `ACT-1019`, `SYS-2223`, `SYS-2224`, `SYS-2225`, `CON-943`, `INF-728` and `OBJ-409`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Seven new boundaries are supported within this unit. Existing
  definitions and signatures are preserved.

## Negative results

- No personal C64 session, byte-verified recording build or exact
  button-input log.
- No new combination, observed later recipe test, or lab-perk
  persistence tested across a death.

## Follow-up

Isolate a mixed recipe after the first restored shade and compare
the three base cauldrons with the target before leaving and returning
through an authored tube.
