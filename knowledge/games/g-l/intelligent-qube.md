---
game_id: GAME-0797
slug: intelligent-qube
game_title: Intelligent Qube
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-006
    - ACT-008
    - ACT-980
  system:
    - SYS-2144
    - SYS-2145
    - SYS-2146
    - SYS-2147
  constraint: []
  information:
    - INF-690
  objective:
    - OBJ-007
  time:
    - TIM-003
---

# Game: Intelligent Qube

## Analysis scope

- Version / ruleset: original North American English PlayStation retail disc,
  SCUS-94181, 1997. The scoped rules are solo Stage 1 with the manual's
  default controller mapping. The route capture identifies NTSC and the
  North American release, but its exact revision and level setting are
  unverified. An independent North American-language capture shows
  the default mapping and a separate Normal, Level 0 example.
- Structured analysis target: `PLAT-PLAYSTATION`, first three rolling
  sections of Stage 1's opening group.
- Entry: the opening `1ST STAGE` message clears, the player stands on
  the four-lane Grid and the first section begins to roll toward them.
  Section here means a group of cubes rolling together, not the whole stage.
- Primary decision loop: move to a tile in a wanted cube's lane, mark
  that floor tile with Cross and time a second Cross for the cube above
  it. A captured green cube charges its tile. Use Triangle to release
  a stored neighborhood clear when it covers playable cubes while the
  black cubes remain outside it. Let the black cubes fall, taking
  account of the remaining Grid length and the section's rotation count.
- Exit: the third opening section's black cube goes over the end, the
  `Perfect!` result appears and the runway grows by one row. Stop
  before acting on the next incoming section.
- Included: direct movement, formation advance and acceleration, ordinary
  and green captures, color-dependent effects, the outfall and crush
  branches, Grid length, the live readouts and the per-section award.
- Excluded: later sections and stages, 2P, custom patterns, ranking,
  memory-card data, controller remaps, difficulty comparisons, score-route
  optimization, demo discs, PAL Kurushi, PlayStation Classic hardware,
  and PS4/PS5 conversion features and timing.
- Direct-play status: no original console run or verified input trace.
  Restored from the contemporary US booklet and an NTSC-attributed
  route reviewed in silent background frames. The second recording
  corroborates the separate controls and live marker sequence. Neither
  executable was verified. Failure branches described below are from
  the booklet unless explicitly marked as seen.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `IQ-001` | The target is the 1997 commercial North American PlayStation disc, SCUS-94181. The later store product adds conveniences such as rewind that are excluded. | Observation | Corroborated | High | P1, P3, C1, W1 |
| `IQ-002` | The avatar moves under direct control on a four-lane Grid during the captured opening. Sections roll in one direction one row at a time independently of capture. Square accelerates the rolls. The retail booklet reports that a crush carries the remaining cubes forward and can present the section again without restoring lost rows. | Observation | Corroborated | High | P1, P2, W1, W2 |
| `IQ-003` | Cross marks the avatar's Grid tile blue, and a second Cross under an aligned cube removes it. The armed tile is a world position distinct from the moving avatar and cube. | Observation | Corroborated | High | P1, P2, W1, W2 |
| `IQ-004` | Capturing a green cube leaves a charge at the site. Triangle releases a clear centered on the green square, reaching its on-Grid neighbors including diagonals. A blue-marked tile in that footprint is an exception to the area capture, documented by the booklet. | Observation | Corroborated | High | P1, P2, W1 |
| `IQ-005` | Black cubes are safe to let fall. The booklet documents one lost end row per black capture and counts playable falls toward another row loss, one miss beyond the full scale. Falling with the last row or being unable to fit the section can end play. This route shows safe black outfall, and does not demonstrate the miss threshold or a black capture. | Observation | Corroborated | High | P1, P2, W1 |
| `IQ-006` | A clean section clears the playable cubes and leaves the forbidden cubes alone. The first and third results show `Perfect!` and visibly add one row. The booklet tiers the score award by rotations against TRN and starts the rotation count at the first capture. | Observation | Corroborated | High | P1, P2, W1 |
| `IQ-007` | Cube colors, blue and green floor setup, the red activation footprint, current and typical rotations, miss ticks and running score are distinct observable states. The footage does not reveal sub-frame acceptance windows. | Observation | Corroborated | High | P1, P2, W1, W2 |

## Basic data

- Release / origin: G-Artists and Sony Computer Entertainment, 1997.
  Retail North American PlayStation disc, SCUS-94181. The year and disc
  serial are used here because secondary sources disagree about the day.
- Platform: PlayStation, North American English. A recorded platform
  attribution does not establish original console capture hardware.
- Mechanical families: real-time system pressure (`FAM-010`) and state
  transformation (`FAM-003`). One advancing arrangement is transformed
  through captures and edge exits, with local floor state persisting between
  moves and the length of the run affected by section results.

### Sources and limits

- P1 — [Sony's North American retail booklet, scanned copy](https://www.videogamemanual.com/ps1/I.Q%20-%20Intelligent%20Qube%20%28USA%29.pdf).
  Printed pp. 3–12 cover default inputs, normal and Advantage Qubes,
  forbidden captures, the rotation benchmark, board changes and the
  recoverable crush branch. The scan is hosted externally.
- P2 — [Sony's republished English PlayStation Classic booklet](https://secure.cdn.us.playstation.com/manuals/classic/games/intelligent-qube-manual-en.pdf).
  PDF pp. 2–5 corroborate the core controls and rules. It does not identify
  the hardware running either recording. The US retail booklet supplies
  the fuller crush and retry distinction.
- P3 — [Official PlayStation Store conversion](https://store.playstation.com/en-us/concept/10004410/).
  Credits the 1997 PlayStation original and identifies the later product,
  including enhanced output, quick save and rewind.
- C1 — [North American disc and case scans](https://www.psxdatacenter.com/games/U/I/SCUS-94181.html).
  The photographed disc and case corroborate the serial and English
  packaging, distinct from the PAL title. Only the retail product
  identification is drawn from this catalogue.
- W1 — [SpectreBull NTSC route, published by LongplayArchive](https://www.youtube.com/watch?v=Ig8YydPxNUA&t=71s).
  Reviewed frames from 1:14 to 2:04. At about 1:21–1:23 the first green
  capture and area result are separate. A blue tile is visible in the
  right lane around 1:24–1:26. The first section gains a row at 1:32.
  Around 1:46–1:48 the left green floor tile clears into the next
  group while black remains. At 1:51–1:53 the right green capture
  and neighborhood effect leave the left black cube in play.
  The black cube drops at about 2:00–2:01 and the third section grows
  the Grid at about 2:02. Timing is from video, not a controller log.
- W2 — [Kawaii Games commercial PlayStation route](https://www.youtube.com/watch?v=V1a2e47VYmw&t=95s).
  English US title branding, controller settings around 1:39, visible
  Normal and Level 0 settings around 1:47, and the blue marking and
  separate result around 2:39–2:43. Its section layout is a distinct
  example. The video is upscaled. Disc binary and capture hardware
  are unknown.

## Mechanical decomposition

### Action Genes

- `ACT-006` — Accelerate the same rolling process with Square, for example
  when only unwanted black cubes remain. IQ-002, IQ-005.
- `ACT-008` — Run directly between floor lanes and stand clear of
  rolling blocks and the falling edge. IQ-002.
- `ACT-980` — Choose a Grid cell by standing on it and mark it blue.
  Trigger the marked site while a wanted cube overlaps it. IQ-003.

### System Behaviour Genes

- `SYS-2144` — The current section advances in regular forward rolls.
  Captures leave holes in the remaining formation. A crush can consume
  the remaining section and present another attempt. IQ-002.
- `SYS-2145` — Let a manual capture of a green cube establish a
  floor-anchored charge. Trigger that local area separately while its
  footprint holds playable cubes and excludes black. IQ-004.
- `SYS-2146` — Black capture immediately costs a physical row. Playable
  outfalls are instead accumulated on the Block Scale before a row is
  lost. A black cube falling normally adds no miss. IQ-005.
- `SYS-2147` — Clean section settlement adds a row and awards points.
  The bonus tier uses the benchmark and the roll count started by
  the first capture. IQ-006.

### Constraint Genes

- No standalone definition. The typed capture and variable support
  boundaries are owned by the state transitions above. `CON-001`
  requires fixed persistent occupancy capacity and does not apply.

### Information Genes

- `INF-690` — Read target identities and tile setup directly on the Grid.
  Read the current/target rotation pair, the miss ticks and the credited
  score separately. IQ-007.

### Objective Genes

- `OBJ-007` — Remove every playable cube in the section for the clean
  result. Allow forbidden cubes to pass instead. IQ-005–IQ-006.

### Time Genes

- `TIM-003` — Moving the actor and preparing or triggering a capture
  remain possible while the formation progresses. IQ-002–IQ-004.

## Reproducible transitions

| Before | Action | Result | Evidence |
| --- | --- | --- | --- |
| An ordinary capture is unarmed and a green cube is advancing toward a reachable tile. | Stand on that floor tile, press Cross and trigger again while the cube crosses it. | The normal setup is blue. Removing the green cube creates an Advantage Square at the capture site. | IQ-003–IQ-004, W1 at 1:21 and W2 for the blue mark |
| The left Advantage Square is lit and the next section is just short of the black cube reaching its footprint. | Trigger Triangle with playable cubes in the footprint. | Red feedback appears over the local area. The affected playable cubes disappear while the left black cube remains. | IQ-004, W1 at 1:46–1:48 |
| The right lane's green cube arrives ahead of the surviving left black cube. | Capture the right green cube, then trigger its resulting green tile. | The right-hand area flashes red and clears playable neighbors. The left black cube remains available to pass out. | IQ-004–IQ-005, W1 at 1:51–1:53 |
| The black cube reaches the far edge after the last playable cubes are gone. | Leave it untouched to complete its forward rolls. | Black falls, the miss ticks stay unchanged, and the `Perfect!` settlement adds one row. | IQ-005–IQ-006, W1 at 2:00–2:03 |
| A black cube is instead destroyed, or a playable cube falls after the miss display is already full. | Resolve the prohibited capture or the extra playable miss. | The final row collapses and cannot support the avatar. The booklet describes these alternatives. | IQ-005, P1 and P2 |

## Strategic and experiential structure

- An ordinary prepared tile can be placed while the intended target is
  still approaching. Its effective trigger depends on alignment with that
  tile and does not require the avatar to stay there.
- The green state gives a different later choice. Its usefulness changes
  at each advance, as playable and forbidden cubes enter and leave the
  footprint. A hit on a forbidden cube can take away future maneuvering
  space even when the remaining targets are cleared.
- The first capture starts the counted rolls. It can be worth setting up
  geometry before committing, while the platform edge still limits how
  long the player can wait and where the actor can stand.

## Replay and variation

- W1 and W2 use visibly different opening layouts. The examples do not
  determine how the retail game sources or samples patterns.
- The original manual describes slower, matching and faster clean
  settlements relative to TRN. The footage shows the geometry and
  awards on one route. It does not establish input windows in frames.

## Adjacent systems and history

- The US booklet distinguishes a recoverable crush and section retry
  from losing floor support and falling. No repeat, counter reset, or
  alternative in-place recovery is inferred from the successful sample.
- Later modes and the newer conversion's rewind, filters and quick
  save are separate from this early original-disc scope.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-006`, `ACT-008`, `ACT-980` | forward acceleration, body movement, Cross floor setup and capture |
| System Behaviour | `SYS-2144`, `SYS-2145`, `SYS-2146`, `SYS-2147` | roll and crush, green footprint, outfall and row loss, clean tier and added row |
| Constraint | none | typed and geometric restrictions are carried by the corresponding systems |
| Information | `INF-690` | colored cubes and tiles, rotation pair, misses, score |
| Objective | `OBJ-007` | capture playable class and preserve forbidden class until it leaves |
| Time | `TIM-003` | live positioning and activation during incoming rolls |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `796` (`GAME-0001`–`GAME-0796`).
- Exact genome matches: none.
- Tied near matches: `GAME-0734` — Nex Machina (`3 / 18 = 0.166667`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0734` — Nex Machina | Direct character movement during live pressure and removal of every required target in the scoped scene. | Nex Machina clears enemies by directional fire while separately recovering humans and awaiting wave settlement. Intelligent Qube resolves aligned cubes by a prepared floor cell or its earned local area effect, while forbidden cubes must be allowed to pass. | Near, `3 / 18 = 0.166667` |

## Taxonomy impact

- Four Active definitions reused. Six definitions added for floor setup
  and capture, coordinated incoming sections, the earned green tile,
  variable runway loss and award, and the separate signals that guide
  those decisions. See
  [Taxonomy Change 537](../../../research/taxonomy-changes/TAXONOMY_CHANGE_537.md).

## Delta summary

## New facts

- [Observation | Corroborated | High] A single green capture is followed
  by a distinct stored area discharge. The left and right discharges
  leave the third section's forbidden cube available to pass safely.
- [Observation | Corroborated | High] A clean, accepted section increases
  the future traversable runway by one row, as seen twice in the sample.

## New genes

- [Observation | Corroborated | High] `ACT-980`, `SYS-2144`, `SYS-2145`,
  `SYS-2146`, `SYS-2147` and `INF-690` are mechanically distinct
  within the reviewed scope.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_537` admits six
  definitions and preserves all earlier signatures.

## Negative results

- [Observation | Corroborated | High] An untouched black cube falling is
  distinct from destroying it, and is distinct from a playable miss.
- [Observation | Limited | High] The observed route does not establish
  exact input windows, the setting of W1 or the exact source binary.
  The original booklet supplies the failed-capture and crush branches.

## Follow-up

- A later packet can measure a failed branch and same-section recovery
  on a verified original console, including miss-counter reset,
  allowance prediction, and the exact capture frame window.
