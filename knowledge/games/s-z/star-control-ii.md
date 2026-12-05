---
game_id: GAME-0838
slug: star-control-ii
game_title: Star Control II
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-041
    - ACT-1016
    - ACT-1017
  system:
    - SYS-037
    - SYS-2212
    - SYS-2213
  constraint:
    - CON-886
    - CON-939
  information:
    - INF-724
    - INF-725
  objective:
    - OBJ-021
  time:
    - TIM-003
---

# Game: Star Control II

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: the English North American
  commercial 3DO disc, catalogued in 1994. The US box
  record identifies 61040-C and UPC 765979610406.
  Crystal Dynamics' 3DO booklet defines the scoped
  actions. The English visual witness uses RetroArch
  with the Opera core according to its author. Its
  disc checksum, region and core version are unverified.
- Structured target: PLAT-3DO, the first dispatched
  Mercury sortie of a new campaign in the Sol system.
  The earlier Luna landing and conversation at the
  Earth Starbase only establish context.
- Entry: at Mercury orbit before executing the first
  scan. One lander is available and the flagship Crew
  display shows 50 in the witnessed route.
- Primary decision loop: scan for deposits and check
  the landing fuel requirement. Pick a landing point
  near useful deposits. Steer over minerals while
  monitoring cargo and remaining lander crew.
  Recall the craft before the next pickup risks
  losing the whole carried load.
- Exit: the first lander has been recalled and the
  Mercury orbit scan/menu is visible again. The flagship
  shows 43 crew after return. Stop before the next
  landing setup and later trip to the Earth Starbase.
- Included: orbital survey modes, target placement,
  fuel-paid dispatch, control of the lander, contact
  pickups, live hazards, temporary cargo and crew,
  recall and restored flagship control.
- Excluded: the initial Ilwrath encounter, Luna's
  installation, second Mercury sortie, the Earth
  Starbase hand-off and trade, ship configuration,
  interstellar travel and combat, other regions,
  the DOS edition, and The Ur-Quan Masters port.
  No correction to the advertised 3DO fuel display or
  independent measurement of its internal decimal rounding.
- Potential scoped modules: compare two landings with
  the same crew and different terrain parameters or
  trace a separate return of radioactive cargo to the
  Earth Starbase.
- Direct-play status: no personal 3DO session or
  controller trace. The edition's booklet was visually
  compared with silent emulator frames inspected in
  the background. The successful return is witnessed.
  The total-loss branch follows the booklet.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `SC2-001` | Crystal Dynamics' 3DO booklet names the product and 3DO hardware. The US box catalogue associates 61040-C and UPC 765979610406 with 1994. The witness declares a 3DO emulator; its disc identity is unresolved. | Observation | Corroborated | High | P1 cover, P2, W1 description and video. |
| `SC2-002` | Orbit permits general and specialised scans. The sampled Auto Scan reveals marks on Mercury. The dedicated mineral scan encodes location, size and type; Energy Scan looks for an unshielded source. | Observation | Corroborated | High | P1 pp. 13–16, W1 10:10–10:34. |
| `SC2-003` | A landing point can be adjusted before dispatch. Mercury shows Fuel Use 0.7. The first confirmed dispatch splits 12 off from the flagship's 50 crew and opens the surface view with a separate crew panel. | Observation | Corroborated | High | P1 pp. 14, 16 and 21, W1 10:34–10:42 and 10:54–11:03. |
| `SC2-004` | Steering over a deposit removes it and shows collected mineral feedback, including Uranium. Temporary lander cargo is bounded; the flagship has its own hold and manifest. | Observation | Corroborated | High | P1 pp. 16–17 and 19, W1 11:05–11:23. |
| `SC2-005` | Hazards progress on the surface. The Mercury sortie shows hot spots and the green crew indicators falling from twelve to five. The manual documents total loss of that craft and its load if its whole crew is eliminated. | Observation | Corroborated | High | P1 p. 17, W1 11:12–11:24 and 11:30–11:35. |
| `SC2-006` | Recall ends surface control with surviving crew. The flagship Crew display goes from 38 while the lander is deployed to 43 in orbit. The manual explains that returning offloads the lander's materials; this trace ends before opening the manifest. | Observation | Corroborated | High | P1 pp. 16–17 and 19, W1 11:34–11:39. |

## Basic data

- Origin: Toys for Bob. Crystal Dynamics published the 3DO edition.
- Family: FAM-010. Surface hazards constrain how long to collect before recall.
- P1: [Crystal Dynamics' 3DO instruction booklet](https://www.digitpress.com/library/manuals/3do/star_control_2.pdf).
  Use the actual scanned cover and printed pp. 13–17, 19 and 21 for orbit,
  the scans, the lander control list, cargo and fuel. The reference is
  an archived retail document.
- P2: [US boxed release in the catalogue](https://www.retroplace.com/en/games/44596--star-control-ii).
  The box code and UPC identify the target. No exact release day
  or disc version is inferred from the collector entry.
- W1: [caboose967's 3DO campaign recording](https://www.youtube.com/watch?v=AH4IvEsFXkk&t=610s).
  Use 10:10–11:39 for Mercury orbit, scan, a preview exited without
  launch, the first dispatch, pickups, hazard exposure and return.
  The capture does not prove physical disc or console parity.

## Mechanical decomposition

### Action Genes

- `ACT-1016`: while in orbit, invoke a particular
  scan or Auto Scan. The chosen layer determines
  what spatial evidence appears before committing
  a landing. Mercury shows the mineral and other
  scan modes. `SC2-002`.
- `ACT-1017`: choose Lander. Adjust the target point
  on the orbital surface map and confirm dispatch.
  The first target preview was closed before the later
  committed descent. `SC2-003`.
- `ACT-008`: directly rotate and thrust the lander
  through the local surface. Steer over the deposits
  rather than selecting a location for automatic
  collection. `SC2-004`.
- `ACT-041`: voluntarily recall the intact craft.
  The 3DO booklet specifies C or Left Shift.
  The sampled return at Mercury ends the active
  surface expedition while five crew remain.
  `SC2-006`.

### System Genes

- `SYS-037`: moving the craft over a mineral marks it
  collected and shows the material name while surface
  control continues. The video visibly reports Uranium.
  `SC2-004`.
- `SYS-2212`: return the surviving lander personnel
  and acquired cargo to the flagship when the lander
  is recalled. The main crew total regains five of the
  twelve originally dispatched. The footage does not
  itemise the cargo held after this first return.
  `SC2-006`.
- `SYS-2213`: hazards can reduce the deployed crew
  independently of the crew remaining in orbit. If the
  entire deployed crew is lost, the craft and carried
  load are lost. The film shows partial loss; the booklet
  supplies the terminal condition. `SC2-005`.

### Constraint Genes

- `CON-886`: departure into the selected sortie costs
  fuel and requires reserve for the shown charge.
  Planetary gravity determines landing cost in the
  booklet. The Mercury preview displays 0.7. A
  preview by itself did not dispatch the craft.
  `SC2-003`.
- `CON-939`: the lander cannot take more minerals
  when its own cargo is full. The flagship separately
  caps retained minerals by its holds. The documented
  full condition requires unloading before resuming
  collection; neither inventory was proven full in
  the first sortie. `SC2-004`, `SC2-006`.

### Information Genes

- `INF-724`: the overhead scan locates deposits
  by marks. The mineral dot's size and colour encode
  stock size and material class. This disclosure
  supports landing choice without collecting the
  material or predicting future hazard positions.
  `SC2-002`.
- `INF-725`: the interface shows separate flagship
  crew, lander crew and lander cargo, plus a reported
  fuel charge during target selection. The actively
  steered surface view has a separate overview below.
  `SC2-003`–`SC2-006`.

### Objective and Time Genes

- `OBJ-021`: collect useful minerals and end the
  sortie with enough crew to bring them back. The
  bounded objective is return to the flagship
  rather than clearing the Mercury map or completing
  the Starbase request. `SC2-004`–`SC2-006`.
- `TIM-003`: while the lander steers, hot spots
  can emerge and the crew can fall further. Waiting
  or trying another deposit can close the chance
  to leave with the load. No fixed countdown was
  measured. `SC2-005`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Mercury orbit, survey not yet run | Invoke the general Scan menu and Auto Scan | Planet statistics appear and the mineral sweep reveals positioned marks of different sizes and colours | The orbital survey changes what the player knows before landing | `SC2-002` |
| Map visible, flagship Crew 50, lander ready | Open Lander, move the target near deposits and confirm | The menu previews Fuel Use 0.7. The confirmed descent displays 38 on the flagship and twelve green crew marks for the lander | The separate crew commits only with launch and landing uses the shown fuel | `SC2-003` |
| First surface area, small deposits near the lander | Steer into the deposit | The deposit disappears, with Uranium visibly named around 11:09. Movement remains available | Collection is physical and its result goes into the temporary sortie cargo | `SC2-004` |
| Deposits remain and the lander has suffered crew losses | Decide whether to pursue another deposit or recall | Crew marks fall to five. The player recalls without waiting for the surface to be cleared | The loss of local crew changes the value of staying in the field | `SC2-005`, `SC2-006` |
| Active lander with five crew, flagship shows 38 | Recall the craft | The orbital view resumes and the flagship shows 43. The booklet documents offloading its material upon return | Return preserves the surviving crew and settles the lander cargo into the flagship | `SC2-006` |

## Strategic and experiential structure

The scan tells the player where to take a risk. It
does not deliver the material. A useful landing is
near visible deposits but leaves steering room when
hazards appear. While the player steers, failed
avoidance can turn a useful load into a complete loss.
A voluntary return secures the load and preserves the
surviving crew for the rest of the campaign.

## Replay and variation

- Fixed: scans resolve before the surface collection,
  the lander carries its own temporary cargo, and
  survivors and material return on successful recall.
- Variable: landing position, individual deposits chosen,
  surface losses and how early recall is used.
- The Mercury trace supplies one cost display and a
  single partial loss example. It does not set a universal
  launch cost, cargo quantity or hazard period.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-041`, `ACT-1016`, `ACT-1017` | direct steering, orbital scan, target placement, launch and recall |
| System | `SYS-037`, `SYS-2212`, `SYS-2213` | physical mineral contact, landed cargo transfer, crew hazards and terminal loss |
| Constraint | `CON-886`, `CON-939` | fuel-paid departure and two cargo capacities |
| Information | `INF-724`, `INF-725` | surveyed deposits, fuel quote, local cargo and separate crew |
| Objective | `OBJ-021` | secure materials and return the surviving craft |
| Time | `TIM-003` | continuing surface activity before recall or crew loss |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `837` (`GAME-0001`–`GAME-0837`).
- Exact genome matches: none.
- Tied near matches: `GAME-0605` — Outtrigger (`3 / 19 = 0.157895`); `GAME-0607` — Mischief Makers (`3 / 19 = 0.157895`); `GAME-0692` — Klonoa 2: Lunatea's Veil (`3 / 19 = 0.157895`); `GAME-0706` — Kula World (`3 / 19 = 0.157895`); `GAME-0746` — Bonk's Adventure (`3 / 19 = 0.157895`); `GAME-0785` — Kid Icarus: Of Myths and Monsters (`3 / 19 = 0.157895`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0605` — Outtrigger | `ACT-008`, `SYS-037`, `TIM-003`: local movement into collectible positions under live progression. | Outtrigger races a countdown to collect three required medals. Mercury lets the lander recall with a useful partial load, while fuel and crew constrain more collecting. | Near, `0.157895` |
| `GAME-0607` — Mischief Makers | `ACT-008`, `SYS-037`, `TIM-003`: directly move through a live world and touch pickups. | Shaking the worm produces an optional gem and throwing it advances a fight. Mercury reveals deposits from orbit and risks the returning cargo load while gathering them. | Near, `0.157895` |
| `GAME-0692` — Klonoa 2: Lunatea's Veil | `ACT-008`, `SYS-037`, `TIM-003`: move through the live field and collect by contact. | Klonoa spends a grabbed enemy to reach a high bridge and its pickups. The lander spends fuel to reach the surface, then can leave with the load from its current ground position. | Near, `0.157895` |
| `GAME-0706` — Kula World | `ACT-008`, `SYS-037`, `TIM-003`: use live local movement to make collectible contact. | Kula World reorients its supporting face and requires its key to open the exit. Mercury begins with a view from orbit and a successful recall can occur with uncollected deposits. | Near, `0.157895` |
| `GAME-0746` — Bonk's Adventure | `ACT-008`, `SYS-037`, `TIM-003`: move and reach pickups while other events progress. | Bonk adjusts airborne movement and enemy contact to reach the rightward boundary. The lander stays within a local survey area and must get surviving crew and materials back to the flagship. | Near, `0.157895` |
| `GAME-0785` — Kid Icarus: Of Myths and Monsters | `ACT-008`, `SYS-037`, `TIM-003`: direct movement and contact pickups during live play. | Pit uses controlled descent, arrows and a side room to earn hearts before returning through its doorway. Mercury exposes mapped minerals and leaves by recall with hazards still present. | Near, `0.157895` |

## Taxonomy impact

Reuse six definitions and admit seven operational
boundaries for orbit surveying and dispatch, crew
hazards and settlement, cargo capacity and observed
survey and vehicle states. See
[TAXONOMY_CHANGE_578](../../../research/taxonomy-changes/TAXONOMY_CHANGE_578.md).

## Adjacent systems and history

The manual also covers biological samples, the flagship
manifest and offloading to the Earth Starbase. Those
make separate mechanical questions after the sampled
first planetary return.

## Delta summary

Add the North American 3DO target, proof of one Mercury
sortie and bilingual web and research presentations.

## New facts

- The orbit view previews a fuel price and supports a
  distinct landing point selection.
- A hazard can reduce the dispatched crew without removing
  the flagship crew still in orbit. Successful recall rejoins
  the survivors and unloads the minerals into the flagship.

## New genes

- `ACT-1016`, `ACT-1017`, `SYS-2212`, `SYS-2213`,
  `CON-939`, `INF-724` and `INF-725`.

## New combinations

- None. The signature contains no verified proper-subset
  combination.

## Taxonomy changes

- Seven operational boundaries accepted. Earlier
  signatures and gene definitions remain unchanged.

## Negative results

- No independently verified 3DO disc checksum, hardware
  setup or physical input trace.
- No full-cargo refusal or total crew loss in this sortie.
  The 3DO booklet supplies those rules.
- No isolated first-sortie flagship manifest was shown.
  A later trip or dialogue would conflate its load with
  the next landing.

## Follow-up

Verify the material count on an immediate manifest screen
and compare two fully documented landings on the same disc.
