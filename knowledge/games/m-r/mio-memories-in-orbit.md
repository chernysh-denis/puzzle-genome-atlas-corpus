---
game_id: GAME-0800
slug: mio-memories-in-orbit
game_title: 'MIO: Memories in Orbit'
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-341
    - ACT-361
  system:
    - SYS-398
    - SYS-1386
    - SYS-1750
    - SYS-2153
  constraint:
    - CON-269
    - CON-349
  information:
    - INF-119
    - INF-192
    - INF-268
  objective:
    - OBJ-026
  time:
    - TIM-003
---

# Game: MIO: Memories in Orbit

## Analysis scope

- Version / ruleset: the commercial single-player digital release
  for Nintendo Switch 2, January 20, 2026, English. The target is the
  native edition's early Hairpin rules. Its build-specific acquisition
  timing and exact button bindings were not established. The attributed
  docked 1.1.0.0 showcase establishes early Vessel context only.
- Structured analysis target: `PLAT-NINTENDO-SWITCH-2`, Strange Tube,
  first Hairpin memory and the immediate icy shaft in Dwellings.
- Entry: Egis has been defeated. MIO can approach and address the
  Strange Tube in the next chamber. Hairpin and the later energy-on-hit
  ability, Harvester, have yet to be acquired on the documented route.
- Primary decision loop: open the tube, receive Hairpin from Samsk and
  use it in the schematic memory. In each gap, judge whether the basic
  jumps reach safe footing or whether to cast to a reachable shard.
  A cast spends the meter. Land on a safe surface long enough for the
  meter to refill before the next cast. Time each jump and pull to clear
  the red surfaces. After the memory, apply the retained capability
  to the nearby shaft's raised anchors.
- Positive exit: return from the memory to the same tube chamber, then
  clear the first icy shaft with Hairpin and land on upper footing.
  Stop before re-entering Egis's arena.
- Local setback: touching a red surface during the witnessed memory
  interrupts the crossing and returns MIO to recent safe footing.
  Global death and save-point rules stand outside this packet.
- Included: the tube interaction and named acquisition, the double
  jump, eligible tether targets, discrete cast expenditure and grounded
  refill, local red-surface retry, current prompts, meter and geometry,
  and one immediate traversal use in the Vessel.
- Excluded: the Egis fight before entry, combat and its damage values,
  exact range and recharge timings, whether every ledge requires
  Hairpin, accessibility assists, movement exploits, Harvester,
  later modules and modifiers, alternate endings, technical behavior
  of the demo, and differences between native Switch 2 patches.
- Direct-play status: no own console play or input capture. Nintendo
  and Focus establish release identity. A firsthand Switch 2 review
  reports baseline double jump and using Hairpin on anchors and enemies.
  Two release playthroughs corroborate the complete acquisition
  sequence and local conditions. Their recordings do not pin the
  console executable, so their specific control glyphs are not
  transferred to Nintendo Switch 2. Video frames were examined
  silently in the background.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `MIO-001` | The digital Nintendo Switch 2 base game released January 20, 2026 as a single-player product. | Confirmed | Corroborated | High | P1, P2 |
| `MIO-002` | Opening the Strange Tube below the defeated guardian begins the Samsk installation and playable memory. After the memory, MIO returns to the same chamber with Hairpin available. | Observation | Corroborated | High | W2, W3, C1 |
| `MIO-003` | Ordinary jumping includes a second aerial impulse. The separate cast, when ready near an eligible shard, pulls the avatar toward the shard. A supported landing gives a new opportunity to jump. | Observation | Corroborated | High | W1, W2, W3, R1, C1 |
| `MIO-004` | The successful early cast spends the full energy meter. The empty meter blocks the next cast while MIO is unsupported, and fills on safe ground. The memory changes its current instruction from the cast command to a recharge state and back. No frame threshold was measured. | Observation | Corroborated | High | W2, W3, C1 |
| `MIO-005` | The scrolling side view distinguishes the safe contours, red surfaces, bright points and current jump or cast state. One filmed contact with red ground returns the player to the preceding ledge inside the memory. Exact reset cost and universality are unverified. | Observation | Limited | Medium | W2, W3 |
| `MIO-006` | The last part of the memory leads back to the installation room. The adjacent route shows Hairpin in the ordinary Vessel view, pulling MIO upward through a shaft of pipes and ledges. | Observation | Corroborated | High | W2, W3, R1, C1 |

## Basic data

- Release / origin: Douze Dixièmes and Focus Entertainment, 2026.
- Platform: native Nintendo Switch 2 commercial download, one controlled MIO.
- Mechanical families: real-time system pressure (`FAM-010`) and ordered
  dependency sequencing (`FAM-017`). Airborne motion continues while the
  player selects a target, and the learned movement, compatible anchor
  and recovered resource must be available before the next pull.

### Sources and limits

- P1 — [Nintendo US, native digital Switch 2 store entry](https://www.nintendo.com/us/store/products/mio-memories-in-orbit-switch-2/).
  Establishes commercial platform, date, English support, one player
  and publisher-described Hook use. Also confirmed by the
  [Nintendo UK entry](https://www.nintendo.com/en-gb/Games/Nintendo-Switch-2-games/MIO-Memories-in-Orbit-2993758.html).
- P2 — [Focus Entertainment release announcement](https://www.focus-entmt.com/en/news/mio-memories-in-orbit-est-disponible-sur-consoles-pc).
  Identifies the full release and separates the Switch and Switch 2 editions.
- W1 — [Handheld Players, Nintendo Switch 2 gameplay](https://www.youtube.com/watch?v=JbQsytmBYXM&t=1394s).
  The [recording notes](https://www.handheldplayers.com/2026/01/29/mio-memories-in-orbit-nintendo-switch-2-gameplay-impressions/)
  identify a publisher review copy, docked Switch 2, 1.1.0.0. At
  23:14–23:52 the witness traverses early Dwellings. This is
  platform-specific context before the installation.
- W2 — [BeardBear full-game recording](https://www.youtube.com/watch?v=xvmXWGUGK7w&t=1658s).
  At 27:38–28:33 the Strange Tube interaction leads to the memory.
  At 28:35–28:47 the cast cue, lit meter, spent meter and recharging
  prompt alternate. At 28:57 an upward cast operates over red
  ground. At 29:17–29:23 the memory closes and the tube room
  reappears. At 29:44–29:56 MIO leaves right, grapples up the icy
  shaft and passes the upper ledges.
- W3 — [NeatPick full-game recording](https://www.youtube.com/watch?v=zu6KTGFwIzw&t=1909s).
  A different recorded route reaches the same installation at
  around 31:49. The memory begins around 32:34. At 33:02–33:04
  the player lands and waits for the cast cue. At 33:07–33:10
  MIO drops into a red contour and reappears at the preceding
  platform. The player crosses on the next attempt and returns
  to the tube room by about 33:44.
- R1 — [Nintendo Life, firsthand Switch 2 review](https://www.nintendolife.com/reviews/nintendo-switch-2/mio-memories-in-orbit).
  Independently reports built-in double jump and a learned Hairpin
  that approaches anchors and enemies, distinct from later airborne
  replenishment. This testimony does not pin version 1.1.0.0.
- C1 — [Hairpin documentation with reproduced in-game description](https://mio.wiki.gg/wiki/Hairpin)
  and [movement and energy reference](https://mio.wiki.gg/wiki/Mio).
  Cross-checks the item, target class and ground refill. The
  community time estimate is outside the accepted numeric claims.
  The [route guide](https://games.gg/mio-memories-in-orbit/guides/mio-memories-in-orbit-walkthrough-part-1/)
  independently places the acquisition and first return after Egis.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Move and jump through the memory and the adjacent shaft.
  Choose a launch position and aim for the next safe surface. MIO-003.
- `ACT-341` — Open the reachable Strange Tube to initiate the local
  authored encounter that installs Hairpin. MIO-002.
- `ACT-361` — Commit a tethered approach to a reachable eligible
  energy source. The visible motion is a pull toward the target. MIO-003.

### System Behaviour Genes

- `SYS-398` — Retain the learned Hairpin when the memory ends and
  ordinary play resumes in the tube chamber. MIO-002, MIO-006.
- `SYS-1386` — Use the extra midair jump and renew it at a
  safe supported landing. MIO-003.
- `SYS-1750` — Contact with the red floor in the sampled memory
  attempt returns the body to recent safe footing with the lesson
  still active. MIO-005.
- `SYS-2153` — Spend the full meter on a successful cast and let
  it refill over time while on eligible footing. Mere airborne
  waiting does not provide that refill in this packet. MIO-004.

### Constraint Genes

- `CON-269` — The scoped cast needs an eligible reachable target
  and a full energy meter to pull MIO toward it. MIO-003–MIO-004.
- `CON-349` — The authored anchor-based movement edge becomes usable
  once the compatible movement ability has been acquired and addressed
  at that position. This does not require every nearby ledge to be
  impossible by another route. MIO-002, MIO-006.

### Information Genes

- `INF-119` — Read protection and the separate energy meter
  out of the corner and bottom of the active view. MIO-004–MIO-005.
- `INF-192` — Use the local side view to distinguish gaps, red
  surfaces, possible landings and anchors. MIO-005.
- `INF-268` — The memory exposes the immediately applicable
  cast instruction and reports the charging state between
  uses, instead of giving the whole route at entry. MIO-004.

### Objective Genes

- `OBJ-026` — Traverse to the terminal recess, return to the
  Vessel and reach the upper footing on the nearby shaft route.
  The acquisition enables the observed route. MIO-002, MIO-006.

### Time Genes

- `TIM-003` — Airborne movement and gravity continue as the player
  selects jumps, cast timing and landing positions. MIO-003–MIO-005.

## Reproducible transitions

| Before | Action | Result | Evidence |
| --- | --- | --- | --- |
| Egis has been defeated and MIO approaches the tube. | Open the Strange Tube and follow the cutscene. | Samsk installs the named capability and a schematic memory becomes playable. | MIO-002, W2 27:38–28:33 |
| A safe ledge and a reachable shard are ahead, with a full meter. | Jump and hold the cast input within reach of the shard. | The filament pulls MIO toward the shard and the energy meter is spent. | MIO-003–MIO-004, W2 28:35–28:47 and 28:57 |
| MIO has landed after a cast, with energy below full. | Stay on the safe surface until the display is ready. | The recharging state gives way to the cast instruction and the next eligible anchor can be used. | MIO-004, W3 33:02–33:04 |
| The previous safe support is behind MIO and the drop path intersects red terrain. | Miss the landing and contact the red floor. | The witnessed attempt resumes at that support. A second attempt continues the memory. | MIO-005, W3 33:07–33:15 |
| MIO reaches the final recess of the training passage. | Complete the passage, leave the tube chamber to the right and use Hairpin on the raised targets in the adjacent shaft. | The new movement remains available after the visual mode changes. MIO gains upper footing. | MIO-006, W2 29:17–29:56 |

## Strategic and experiential structure

- A valid target establishes an approach line, while a safe landing
  resets the decision about when to spend energy again. Landing is
  useful before the meter is ready even when another shard is visible.
- The red contours matter along the entire trajectory. An available
  target does not settle whether the line or ensuing fall clears them.
- The intervening memory teaches the cast in a simplified view. The
  returning route tests the same reachable-anchor choice against
  pipes and solid platforms in the ordinary side view.

## Replay and variation

- Both runs reach the same tube and revisit the same training geometry.
  One visibly retries the red-floor segment. Compare the observed state
  transitions independently of the runners' elapsed times.
- The evidence establishes the observed route, not optimal movement
  or an exhaustive list of reachable shortcuts across builds.

## Adjacent systems and history

- Egis combat and the earlier approach establish entry only. Optional
  coatings and modifiers can change protection, but their acquisition
  is outside the analysed scene.
- Later modules can change what an airborne attack can recover. The
  initial Hairpin loop does not generalise to post-Harvester loadouts.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-341`, `ACT-361` | MIO, Strange Tube, held Hairpin input, reachable shard |
| System Behaviour | `SYS-398`, `SYS-1386`, `SYS-1750`, `SYS-2153` | Learned movement, extra jump, recent safe support and cast metering |
| Constraint | `CON-269`, `CON-349` | Full energy, selected target class, route edge and acquired ability |
| Information | `INF-119`, `INF-192`, `INF-268` | Protection, energy bar, hazard outlines and cast cue |
| Objective | `OBJ-026` | Terminal recess and upper shaft footing after the return |
| Time | `TIM-003` | Live trajectory and action timing |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `799` (`GAME-0001`–`GAME-0799`).
- Exact genome matches: none.
- Tied near matches: `GAME-0718` — A Highland Song (`6 / 19 = 0.315789`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0718` — A Highland Song | Side-view live navigation, local interactions and visible instruction guide arrival at a designated position. | A Highland Song uses a surveyed sketch, position matching and on-site verification to reveal a path to the wooded ridge. MIO adds a retained targeted pull with a full-energy requirement and repeated ground recovery between aerial traversals. | Near, `6 / 19 = 0.315789` |

## Taxonomy impact

- Thirteen Active definitions reused and one added. See
  [Taxonomy Change 540](../../../research/taxonomy-changes/TAXONOMY_CHANGE_540.md).

## Delta summary

## New facts

- [Observation | Corroborated | High] The learned pull survives
  leaving its training geometry and opens an immediate route up
  above the installation chamber.
- [Observation | Corroborated | High] The early cast and grounded
  recovery form separate decisions even when an anchor is visible.

## New genes

- [Observation | Corroborated | High] `SYS-2153`.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_540` retains earlier
  signatures and isolates the full-use, support-gated refill rule.

## Negative results

- [Observation | Limited | High] No exact energy restoration duration,
  eligible target radius, universal hazard-reset cost or identical
  timing on all Nintendo Switch 2 binaries was established.
- [Observation | Corroborated | High] The later strike-to-replenish
  lesson is separate evidence. It does not make a base Hairpin cast
  an airborne refill.

## Follow-up

- Continue Selection 072 with
  [Police Quest II: The Vengeance](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_072.md).
