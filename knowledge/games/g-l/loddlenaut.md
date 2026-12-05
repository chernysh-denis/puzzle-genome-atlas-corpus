---
game_id: GAME-0847
slug: loddlenaut
game_title: Loddlenaut
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-089
    - ACT-164
    - ACT-219
  system:
    - SYS-2237
  constraint:
    - CON-949
  information:
    - INF-734
    - INF-735
  objective:
    - OBJ-412
  time: []
---

# Game: Loddlenaut

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: the commercial English single-player macOS Steam
  release launched on November 16, 2023. Steam app 1644940,
  macOS depot 1644942. Two release-period captures show the same
  local tutorial. Their installed binaries and operating systems
  are unverified.
- Structured target: PLAT-MACOS, Steam base game, fresh Home Cove
  tutorial, with the displayed keyboard controls used as witness
  evidence. No executable-specific measurement is assumed.
- Entry: first control of the diver after the landing sequence in
  Home Cove.
- Primary decision loop: swim to reachable litter, use the bubble
  gun to collect it into carried stock, and return to the
  recycling robots. Read the active slot and recipient symbol
  before depositing. Recover and redirect an ejected piece.
  Choose another local sweep and return when the stock runs out.
- Exit: the fifteenth credited piece completes the recycling
  objective and the new Find Ripple Reef assignment appears.
  Stop in Home Cove before taking the outgoing route.
- Included: three-dimensional swimming, targeted loose-litter
  pickup, active inventory selection, typed deposit and recoverable
  rejection, fixture signs and gauges, and the shared tutorial tally.
- Excluded: prerelease and demo rules, later content updates,
  controller mappings, the optional storage and crafting interfaces,
  exact stack capacity and material conversion rates, goop and air
  management in Ripple Reef, loddle care, and the global cleanup loop.
- Potential scoped modules: compare accepted recycling amounts for
  different items, or follow the subsequent Ripple Reef excursion
  with its separate air and surface cleaning rules.
- Direct-play status: no personal macOS session, authenticated
  launch binary or raw inputs. The publisher establishes a Mac
  commercial release. Gameplay observations use attributed release-era
  recordings inspected as silent background frames. The tutorial
  boundaries were checked in both witnesses.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `LD-001` | The commercial base game shipped on Steam for PC and Mac on November 16, 2023. The gameplay traces depict the early Home Cove tutorial. | Observation | Corroborated | High | P1, P2, S1, W1 0:09–0:49 and W2 1:09–1:59. |
| `LD-002` | During the opening sweep the diver moves horizontally and vertically, targets loose litter with the bubble gun, and collects it into inventory. The carried type and quantity remain visible while the diver returns to the fixtures. | Observation | Corroborated | High | P1, P2, W1 2:08–2:32 and 3:34–4:25, W2 2:49–3:39. |
| `LD-003` | Nearby recycling robots expose a deposit command and controls for the currently selected carried type. Each robot has an intake symbol. Accepted items leave the carried stock. The yellow meters report separate intake progress. | Observation | Corroborated | High | P2, W1 2:39–3:04 and 6:14–6:38, W2 3:36–4:34. |
| `LD-004` | A blue plastic ring deposited at the red metal receiver is ejected into the water and can be collected again. In the second witnessed rejection the tutorial stays at 2/15. | Observation | Direct | High | W1 2:41–2:47 and 5:58–6:09. |
| `LD-005` | Accepted deposits at different robots contribute to one displayed requirement of fifteen pieces. At completion the current objective is replaced by the instruction to find Ripple Reef. | Observation | Corroborated | High | W1 2:53–3:04 and 6:14–6:49, W2 4:29–4:48. |

## Basic data

- Release / origin: Moon Lagoon developed the game. Secret Mode
  published the full PC and Mac Steam release on November 16, 2023.
- Platform or physical form: commercial macOS Steam base app.
  Steam lists both Apple Silicon and Intel requirements. The
  analysis does not assign either architecture to a witness.
- Puzzle family: inventory and fixture dependencies. The player
  brings typed litter to labelled fixed recyclers to fulfil a
  common tutorial requirement.
- Primary sources:
  - P1: [Secret Mode launch announcement](https://wearesecretmode.com/news/cozy-ocean-cleanup-adventure-loddlenaut-launches-today-on-pc-and-mac),
    for launch, supported platforms and the cleaning loop.
  - P2: [Loddlenaut Steam listing](https://store.steampowered.com/app/1644940/Loddlenaut/),
    for the legal base product, Mac requirements, bubble gun and
    recycling resources. Later store-update notes are outside the scope.
- Gameplay witnesses:
  - W1: [DOGe deAF, published November 23, 2023](https://www.youtube.com/watch?v=ZFKOHShoD5M).
    The [uploader's Steam Community entry](https://steamcommunity.com/sharedfiles/filedetails/?id=3093365428)
    identifies the full commercial playthrough. The annotated view uses
    the 2:08–3:04 collection and teaching sequence, then 5:58–6:49 for
    rejection, recovery and the settled count.
  - W2: [Gab Smolders launch-day playthrough, November 16, 2023](https://www.youtube.com/watch?v=XyWIh25NGIg).
    Sponsored coverage used for the filmed controls, deposit and
    transition states at 1:39–4:48.
- Independent corroboration:
  - S1: [SteamDB macOS depot 1644942](https://steamdb.info/depot/1644942/),
    distribution corroboration. The live metadata does not identify
    the original binaries in either witness.
  - S2: [GameSpew release-day review](https://www.gamespew.com/2023/11/loddlenaut-review/),
    for the relationship between seabed litter and returning it to
    recycling facilities.

## Mechanical decomposition

### Action Genes

- `ACT-008`: swim through the three-dimensional cove with separate
  ascent and descent. The introductory overlay also shows a boost
  input. `LD-002`.
- `ACT-089`: use the bubble gun on addressed, reachable litter.
  The selected piece leaves the field and joins carried inventory.
  `LD-002`.
- `ACT-164`: select the active carried item before an addressed
  deposit. The count and selected slot are visible. `LD-003`.
- `ACT-219`: commit one compatible carried object to the robot.
  A successful deposit is irreversible locally and registers
  at the recycler. The game documents the use of recycling
  materials to make equipment. `LD-003`.

### System Genes

- `SYS-2237`: when the fixture ejects a wrong-type deposit, the
  piece moves from carried stock to a recoverable world object.
  The task gains no credit. `LD-004`.

### Constraint Genes

- `CON-949`: a recycler only counts eligible material. In the
  first cove, tins, bottles and plastic rings have separate
  recipients. `LD-003`, `LD-004`.

### Information Genes

- `INF-734`: each fixed robot displays an intake symbol and
  its own yellow progress gauge independently of the diver's
  carried count. `LD-003`.
- `INF-735`: the objective shows credited items over the
  shared requirement. Nearby pickup, possession and a rejected
  deposit leave that count unchanged. `LD-004`, `LD-005`.

### Objective Genes

- `OBJ-412`: get different eligible pieces accepted through
  their corresponding fixtures until the shared quota is met.
  This closes the lesson and announces the next route. `LD-005`.

## Reproducible transitions

| Before | Action | Observed resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Diver in Home Cove with loose litter nearby | Close the distance, address the piece and use the bubble tool | The piece joins inventory while the diver remains free to swim | Pickup enables transport without settling delivery | `LD-002` |
| Diver carries a tin, a bottle and plastic rings | Approach the marked fixture and change the active item | Different slot and count are highlighted before the deposit | Receiver choice and carried selection are separate | `LD-003` |
| The red fixture is addressed and plastic rings are selected | Deposit the wrong type | A ring comes back into the water and the objective remains at 2/15 | Rejection is visible and recoverable | `LD-004` |
| Ring remains in the water after being expelled | Recover it and carry it to the blue fixture | Compatible deposits accumulate there, with a yellow meter and shared credited progress | The same material can count after redirection | `LD-003`, `LD-004`, `LD-005` |
| Several types have been accepted and the requirement is nearly full | Finish depositing the remaining eligible rings | The tally briefly shows 15/15, then the next assignment replaces it | The sum across fixtures closes the tutorial | `LD-005` |

## Strategic and experiential structure

Separate collection from settlement when planning a sweep.
A mixed load is useful because multiple recyclers contribute
to the same goal, but each stop still requires the right active
item. The player can recover from a wrong choice without finding
a replacement elsewhere.

## Replay and variation

- The two witnesses collect and sort in different orders, then
  receive the same next assignment after finishing the tutorial.
- The wrong-type example records ejection in the cove. It
  establishes neither a global overflow policy nor later recycling
  capacities.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-089`, `ACT-164`, `ACT-219` | swim, collect, select carried type and deposit |
| System | `SYS-2237` | world ejection, reacquisition and no credit |
| Constraint | `CON-949` | recipient material class and validity |
| Information | `INF-734`, `INF-735` | per-fixture cue and meter, shared accepted count and requirement |
| Objective | `OBJ-412` | aggregate accepted items across matching fixtures, then receive the next assignment |
| Time | None | no timer-driven condition in this segment |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `846` (`GAME-0001`–`GAME-0846`).
- Exact genome matches: none.
- Tied near matches: `GAME-0307` — Slime Rancher (`3 / 18 = 0.166667`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0307` — Slime Rancher | `ACT-008`, `ACT-164`, `ACT-219`: local movement, active carried slot and an eligible exchange at a fixture. | Slime Rancher feeds slimes to make sale goods, converts them into spendable currency and buys a corral upgrade. Loddlenaut collects debris, routes it to different material receivers, and needs fifteen accepted pieces in total to finish training. | Near, `0.166667` |

## Taxonomy impact

Reuse four established boundaries and add five for the ejection,
typed intake, local and shared progress displays, and credited
tutorial quota. See
[TAXONOMY_CHANGE_587](../../../research/taxonomy-changes/TAXONOMY_CHANGE_587.md).

## Adjacent systems and history

W2 crosses to Ripple Reef at 5:08–5:29. The air gauge and removal
of attached goop appear outside the analysed interval. The Steam
listing describes later upgrades and creature care.

## Delta summary

Add the launch-era macOS Steam target and the starting loop
from local collection through accepted deposits and the next
assignment.

## New facts

- The red metal receiver spits out a selected blue plastic ring,
  and the local task credits nothing.
- Different compatible receivers contribute to the fifteen-piece
  requirement. The outgoing assignment appears at completion.

## New genes

- `SYS-2237`, `CON-949`, `INF-734`, `INF-735` and `OBJ-412`.

## New combinations

- None. The genome has no verified proper combination subset.

## Taxonomy changes

- Five operational boundaries added. Prior definitions retained.

## Negative results

- No authenticated Mac installation, exact executable or raw
  input capture for either gameplay witness.
- No quantified range, stack cap, output rate or verified recipe
  threshold. First exit travel and Reef rules were excluded.

## Follow-up

On the corresponding release, repeat a plastic rejection at the
metal fixture, then compare intake movement with a valid plastic
deposit and an accepted deposit of another material.
