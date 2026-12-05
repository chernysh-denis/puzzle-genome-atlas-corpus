---
game_id: GAME-0848
slug: pokemon-pinball
game_title: Pokémon Pinball
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-895
  system:
    - SYS-146
    - SYS-2238
    - SYS-2239
  constraint:
    - CON-068
    - CON-950
  information:
    - INF-736
  objective:
    - OBJ-252
  time:
    - TIM-003
---

# Game: Pokémon Pinball

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: original English North American Game Boy Color
  cartridge DMG-VPHE-USA, released June 28, 1999. Nintendo of America's
  booklet anchors the rules. English-language retail-rules captures
  corroborate the sequence; their cartridge bytes, exact region and
  input hardware are unverified.
- Structured target: PLAT-GAME-BOY-COLOR, solo Red Field, standard
  right-loop and Bellsprout entry into Catch 'em Mode. The reference
  sequence begins at Vermilion Seaside and captures Pidgey.
- Entry: the first live lower-field control after the serve and
  opening location announcement. Leave the ball in play and follow
  the first regular capture opportunity in the witnessed run.
- Primary decision loop: time a flipper against the approaching ball,
  read the right-loop arrows, then send the ball into Bellsprout once
  ready. With the capture clock running, aim for the upper Voltorb
  bumpers to uncover the target, then redirect the ball to the exposed
  creature on the lower field. Land the separate capture contact
  before the timer expires.
- Positive terminal: the capture confirmation and the retained
  caught tally upon return to normal Red Field play. Stop there.
  Expiry of Catch 'em Mode ends that attempt without a capture.
- Included: continuous ball travel across the upper and lower views,
  flippers, ordinary capture qualification and entry, the shared
  capture countdown, six bumper contacts, the three preparation
  contacts and the final capture contact, and the credited catch.
- Excluded: serving technique, tilt and ball-saver formulas, the
  Blue Field, other species as separate routes, evolution, travel,
  slot-triggered capture, bonus rooms, ball upgrades and score
  optimisation, persistent cartridge retention tests after power-off,
  other regions and later Pokémon pinball games.
- Potential scoped modules: reproduce the Red Field deadline miss,
  compare its two- and three-arrow encounter outcomes, or run the
  separate Blue Field mouth-and-bumper sequence.
- Direct-play status: no personal cartridge run, binary authentication
  or input telemetry. The North American booklet and retail references
  establish the ruleset. Two independent Red Field sequences were
  inspected through silent background frames. The second recording
  carries a general save-state disclosure; only visible local rule
  outcomes were used.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `PP-001` | The 1999 English North American Game Pak is DMG-VPHE-USA. The booklet names the Red and Blue Fields and the controls. The references depict the Red Field with English catch labels. | Observation | Corroborated | High | P1 controls and field diagrams, P2, R1, W1 0:18–0:26 and W2 0:36–0:46. |
| `PP-002` | The left and right flippers strike only on local contact. The camera follows the one pinball between lower flippers and upper bumpers. Rebounds continue between inputs. | Observation | Corroborated | High | P1 pp. 2–3 and 6–9, W1 0:24–0:48 and 1:04–1:30. |
| `PP-003` | Right-loop passages add capture arrows; two are lit at a fresh start. At least two qualify Bellsprout intake. A third affects the encounter pool weighting. Intake starts the mode on release and the clock starts at 2:00. | Observation | Corroborated | High | P1 pp. 16–17, S1 section 3.1, W1 0:18–0:20 and 0:51–0:54, W2 1:27–1:36. |
| `PP-004` | Six accepted Voltorb bumper contacts reveal the image piece by piece. The revealed creature then appears as the lower-field contact target. | Observation | Corroborated | High | P1 Catch 'em section, S1 section 3.1, W1 0:54–1:03, W2 1:32–3:03. |
| `PP-005` | The successive creature contacts build up the catch cue. The completed cue after three hits leaves the creature in play; the next contact catches it. Both the earlier progress cue and the time remaining are visible before this contact. | Observation | Corroborated | High | S1 section 3.1, W1 1:03–1:31, W2 3:01–3:31. |
| `PP-006` | Pidgey's capture confirmation appears with 1:30 left and then the table resumes with the caught tally increased from zero to one. W2 credits Magikarp at 0:21. Nintendo documents registration of caught creatures in the Pokédex. | Observation | Corroborated | High | P1 pp. 6–7, P2, W1 1:30–1:41, W2 3:25–3:39. |

## Basic data

- Release / origin: Nintendo published the North American cartridge.
  Nintendo's launch-era history credits HAL Laboratory and Jupiter
  alongside the Pokémon rights holders.
- Platform or physical form: original rumble Game Pak on Game Boy
  Color. The printed booklet documents additional hardware compatibility.
  This research analyses the colour playfield only.
- Families: FAM-007 for timed flipper impacts and spatial routing;
  FAM-010 for live ball interception under the capture deadline.
- P1: [North American instruction booklet, English scan](https://pkproject.net/juegos/manual/manual-GBC-Pokemon-Pinball-EN.pdf#page=10).
  The pages on controls, Red Field and Catch 'em Mode establish
  input functions and the capture order.
- P2: [Nintendo's English product overview](https://www.nintendo.com/en-gb/Games/Game-Boy/Pokemon-Pinball-266087.html).
  This is the later European product page. Use it for table structure,
  legal external reading and the documented Pokédex settlement.
  The North American release date comes from the retail record.
- P3: [Nintendo's original Japanese release page](https://www.nintendo.co.jp/n02/dmg/vphj/index.html).
  Corroborates original hardware, credited companies and the rumble
  carrier. Its April date refers to Japan.
- R1: [North American retail identifier and release entry](https://gamefaqs.gamespot.com/gbc/198309-pokemon-pinball/data).
  The original US release is DMG-VPHE-USA with barcode 045496730901.
- W1: [Terua's English Red Field recording via LongplayArchive](https://www.youtube.com/watch?v=UJbWjcXjO54&t=18s).
  Inspect 0:18–1:41 for the opening, Vermilion Seaside, Pidgey's
  reveal and capture. The uploader's April date corresponds to
  Japan; the filmed English labels do not identify the exact cartridge.
- W2: [SCHLAUCHI's English Red Field recording via World of Longplays](https://www.youtube.com/watch?v=x5y5xEbLD2o&t=85s).
  Inspect the Pallet Town scenario from 1:27–3:39 for the same phases
  and a credited Magikarp. No input precision was inferred from it.
- S1: [Ryan Ammerman's guide, first published in July 1999](https://gamefaqs.gamespot.com/gbc/198309-pokemon-pinball/faqs/5902).
  The Red Field capture section corroborates six bumper contacts,
  three hits to prepare the catch and a separate completing hit.

## Mechanical decomposition

### Action Genes

- `ACT-895`: choose a side-specific flipper and swing it when
  the moving ball reaches its local contact region. `PP-002`.

### System Genes

- `SYS-146`: a live ball rebounds off rails, flippers and upper
  bumpers. It remains the same ball as the view follows it up
  or down the table. `PP-002`.
- `SYS-2238`: one eligible upper bumper impact reveals one
  piece of the lower portrait. Completing the pieces changes
  the lower field from a clue image to a hittable creature.
  `PP-004`.
- `SYS-2239`: the first three live target hits build the capture
  cue. A further target contact settles the catch, advances its
  count and returns to ordinary play. `PP-005`, `PP-006`.

### Constraint Genes

- `CON-068`: the capture clock is local to this attempt.
  The ball must complete the catch before it expires.
  `PP-003`, `PP-005`.
- `CON-950`: the same traversal loop advances a threshold
  of two capture arrows, initially met on the fresh field.
  Entry into the separate receiving mouth triggers the timed
  encounter. A third arrow is optional for entry. `PP-003`.

### Information Genes

- `INF-736`: arrows show qualification, portrait pieces and
  letters show the current catch phase, and the countdown
  shows the time still available. `PP-003`, `PP-004`, `PP-005`.

### Objective Genes

- `OBJ-252`: make one wild encounter yield a credited capture.
  The ordinary game remains active after this terminal.
  `PP-006`.

### Time Genes

- `TIM-003`: ball travel and the live catch allowance continue
  while the player chooses the next flipper input. `PP-002`, `PP-005`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Ball live on Red Field, two or more capture arrows lit | Send the ball into Bellsprout's mouth | After release the catch starts and the active timer shows 2:00 in W1 at 0:52.5 | Qualification and activation are separate | `PP-003` |
| Target remains a silhouette on the lower panel | Route the ball upward through the Voltorb bumpers | An upper contact reveals one segment. The fully revealed target appears on the lower field at 1:03 in W1 | Bumper hits reveal and instantiate a distinct target | `PP-004` |
| Revealed Pidgey remains in play | Land three target contacts before expiry | W1 shows partial letters at 1:04.5 and 1:24.0, then the completed catch cue by 1:26 | Visible readiness precedes successful capture | `PP-005` |
| Full catch cue, target still on the field | Land the next eligible target contact | W1 at 1:30–1:32 shows capture settlement at 1:30 remaining and the confirmation names Pidgey | Final contact is the credited action | `PP-005`, `PP-006` |
| Confirmation and jackpot feedback are visible | Wait until the same field returns to its ordinary panel | The tally shows one catch and the ball resumes normal motion. W2 repeats settlement for Magikarp | Credited catch is distinct from a high score or end of the full table | `PP-006` |

## Strategic and experiential structure

A good flipper return changes purpose three times. First the ball
needs the correct intake, then the upper bumpers, then the target
on the lower field. Seeing the revealed portrait helps identify the
encounter. The completed catch cue tells the player the next eligible
contact will settle it if time remains.

## Replay and variation

- W2 catches Magikarp under the same Red Field procedure, with
  a different opening location and 0:21 remaining. No exact
  encounter weighting or guaranteed species is inferred.
- The manual distinguishes seeing a creature from owning it.
  The timed local capture is the reviewed outcome, and the
  study makes no claim about save behaviour after power-off.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-895` | timed left or right flipper contact |
| System | `SYS-146`, `SYS-2238`, `SYS-2239` | ball rebounds, six reveal segments and three preparation hits plus one catch hit |
| Constraint | `CON-068`, `CON-950` | 2:00 catch allowance, two qualification arrows and separate input mouth |
| Information | `INF-736` | arrows, tiled portrait, catch letters and clock |
| Objective | `OBJ-252` | one credited wild capture |
| Time | `TIM-003` | play while trajectory and catch clock advance |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `847` (`GAME-0001`–`GAME-0847`).
- Exact genome matches: none.
- Tied near matches: `GAME-0704` — Alien Crush (`3 / 15 = 0.200000`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0704` — Alien Crush | `ACT-895`, `SYS-146`, `TIM-003`: time a flipper against the live ball and route its rebounds. | Alien Crush uses all four distinct upper gate lamps and the Tentacloid Lock to settle a local points award. Pokémon Pinball qualifies a separate timed mode, uncovers a creature with upper bumper hits and credits it only after a further contact following target preparation. | Near, `0.200000` |

## Taxonomy impact

Five prior rules are reused. Four boundaries describe optional extra
qualification before intake, progressive exposure through different
contacts, separate preparation and capture, and cues for the timed
sequence. See
[TAXONOMY_CHANGE_588](../../../research/taxonomy-changes/TAXONOMY_CHANGE_588.md).

## Adjacent systems and history

The same cartridge offers a Blue Field, evolution, map travel and
additional score modes. The documented slot bonus can independently
start a catch. This genome records the standard Red Field intake.

## Delta summary

Add one original Game Boy Color capture attempt with timer, the
changed routing phase and the separately credited result.

## New facts

- Six upper contacts expose the lower creature.
- The full catch cue appears before the final qualifying contact.
  In the observed Pidgey run the follow-up hit settles at 1:30.

## New genes

- `SYS-2238`, `SYS-2239`, `CON-950` and `INF-736`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Four operational boundaries added. Earlier definitions retained.

## Negative results

- No exact cartridge hash, installed capture region, press duration,
  physics constants or timing measurements beyond the visible clock.
- No independent repeat of a timer expiry, a three-arrow probability
  estimate or an authenticated post-power-cycle Pokédex test.

## Follow-up

Record a Red Field attempt that runs past the deadline, preserving the
ready arrows, the displayed clock and the next ordinary table state.
