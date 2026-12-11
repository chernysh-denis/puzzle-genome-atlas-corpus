---
game_id: GAME-0928
slug: crow-country
game_title: "Crow Country"
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-341
  system:
    - SYS-112
    - SYS-2354
    - SYS-2355
  constraint: []
  information:
    - INF-179
    - INF-798
  objective: []
  time:
    - TIM-003
---

# Game: Crow Country — Fairy Pond to Haunted Hilltop

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Raise the pressure, then use the pump while the needle is in the white
band. The clear pond reflects a target. Hitting it brings up the key
bearer. Collect the Bronze Key and take it to the matching park gate.

## Analysis scope

- Version / ruleset: commercial English-language PlayStation 5 base game
  released 9 May 2024 by SFB Games, Survival Horror mode.
- Structured analysis target: `PLAT-PLAYSTATION-5`. The Fairy Pond puzzle
  and the first main-path use of the Bronze Key.
- Primary decision loop: inspect the pressure dial and use the separate
  valve to raise its needle. Traverse to the pump as pressure falls and
  activate while the needle is in the marked white band. Inspect the
  restored reflection and hit its indicated target. Interact with the
  Great Fairy to collect the key, then use it at the park's hub gate.
- Entry and exit: the Great Fairy has opened the Fairy Pond approach.
  Enter the pond room. End with the first entry into Haunted Hilltop,
  before its internal puzzles.
- Included: local movement and interactions, valve and pump timing,
  failed activation and vent override, the clue in the clear water,
  targeted hit and separate key acquisition, and the compatible gate.
- Excluded: prior keypad and dialogue, exact timing and hitbox,
  later locks for this key, optional side rooms, deliberate combat on
  the return route, alternate modes and other releases. Guides report
  a hostile in the hub on return. Its defeat is outside the gate
  prerequisite being analysed.
- Potential scoped modules: independently measure which impact points can
  trigger the Fairy and how later Bronze Key locks use the same item.
- Direct-play status: no independent PS5 session. The platform release
  and mode are documented, and published routes corroborate the puzzle.
  Exact recording binaries, the timing window and the legal hit area
  were not independently measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| CC-001 | The PS5 commercial base game launched on 9 May 2024. The selected play route uses Survival Horror and starts after the Great Fairy permits access to Fairy Pond. | Confirmed | Corroborated | High | P1, P2, S1 |
| CC-002 | Operating the valve raises the needle. It falls in live time, so Mara must reach the separate control and activate the filter while the needle is in the white band. | Confirmed | Corroborated | High | S1–S4 |
| CC-003 | Excessive valve use or a mistimed activation can create a hazard. The vent override is an available recovery interaction; antidote can treat poisoning. | Observation | Corroborated | Medium | S2–S4, with the override and antidote described in S4 |
| CC-004 | Successful filtration clears the pond, making the reflected target readable. A qualifying hit brings the Fairy up holding the key. Receiving it requires a separate interaction. The guides agree on the clue and result but describe the impact position differently. | Confirmed | Corroborated | High | S1–S5. S5 specifies above the waterline, whereas S1, S3 and S4 refer to the target in or beneath the water. |
| CC-005 | The Bronze Key lets Mara unlock the matching gate from the main hub to Haunted Hilltop. Key acquisition and this gate interaction are separate steps. | Confirmed | Corroborated | High | S1–S5 |

## Basic data

- Release / origin: SFB Games, 9 May 2024, English PlayStation 5 base game.
- Mechanical family: `FAM-013`, inventory and fixture dependencies.
  The pump exposes information needed to reveal the key bearer, and
  the key is applied at a different fixture to gain access.
- Primary sources:
  - **P1** [PlayStation Store](https://store.playstation.com/en-us/product/UP6093-PPSA19067_00-0438761103283229),
    PS5 commercial product and launch date.
  - **P2** [PlayStation Blog interview with SFB Games](https://blog.playstation.com/2024/05/02/crow-country-retro-original-playstation-era-gameplay-stylings-meet-modern-horror/),
    PS5 launch, exploration, puzzles and available modes.
- Secondary sources:
  - **S1** [PowerPyx PlayStation walkthrough](https://www.powerpyx.com/crow-country-walkthrough/),
    steps 2 and 17–21 for mode, access, pump, target, discrete acquisition
    and using the Bronze Key at the next gate.
  - **S2** [GamesRadar valve and Bronze Key route](https://www.gamesradar.com/games/adventure/crow-country-bronze-key/),
    live pressure decay, the white range and usable gate.
  - **S3** [Dot Esports valve guide](https://dotesports.com/crow-country/news/crow-country-how-to-solve-the-valve-puzzle-and-get-the-bronze-key),
    overpressure risk, the visible target and the route opened by the key.
    Its turn count is a worked route, not a pressure constant.
  - **S4** [Pro Game Guides walkthrough](https://progameguides.com/crow-country/crow-country-walkthrough/),
    the separate controls, timed range, recovery, returning hostile and
    the Haunted Hilltop gate.
  - **S5** [Independent Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3244641516),
    corroborates the reflection and key route from PC. Its more specific
    impact description is unverified on the scoped PS5 build.
  - **W1** [PS5-labelled walkthrough index](https://www.youtube.com/watch?v=IEytBzpJ5wg&t=691s),
    Bronze Key chapter at 11:31. Only the index and label were consulted.
- Claim IDs: CC-001–CC-005.

## Mechanical decomposition

### Action Genes

- `ACT-008`: directly walk Mara between valve, pump, pond, hub and gate.
- `ACT-341`: address the fixtures separately. Once the Great Fairy
  holds the Bronze Key, interact again to receive it. Address the hub
  gate with the key acquired.
- Claim IDs: CC-002–CC-005.

### System Behaviour Genes

- `SYS-112`: the compatible key interaction opens the authored gate and
  permits physical entry into Haunted Hilltop.
- `SYS-2354`: raising pressure starts a live approach problem. A pump
  activation inside the marked band clears the water. A failed attempt
  can engage the vents, which have a separate override.
- `SYS-2355`: a qualifying hit on the revealed target changes the Fairy
  into an interactable key bearer, with acquisition still pending.
- Claim IDs: CC-002–CC-005.

### Constraint Genes

- No separate gene admitted. The valid pressure range and matching gate
  prerequisite are already represented by their state transitions.
- Claim IDs: CC-002, CC-005.

### Information Genes

- `INF-179`: the local view shows the valve, pump and needle after
  opening the curtain, and exposes the visible hub fixtures and path.
- `INF-798`: the clarified reflecting surface shows the target position.
  This clue becomes available only after filtration.
- Claim IDs: CC-002, CC-004–CC-005.

### Objective Genes

- No independent objective admitted. The selected endpoint is traversal
  after a key interaction, without a separate mission settlement.
- Claim IDs: CC-004–CC-005.

### Time Genes

- `TIM-003`: pressure continues falling during the approach and waiting.
  The player can move and use the pump during that interval.
- Claim IDs: CC-002–CC-003.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Mara enters with the pond opaque and the pump obscured by its curtain | Expose the dial, then operate the separate valve | Gauge needle rises and subsequently falls during ordinary play | CC-001–CC-002 |
| Needle is above, inside or approaching the central white band | Reach the pump and activate within the band | Filtration clears the pond and the reflection discloses the target | CC-002, CC-004 |
| Activation is mistimed and vents have engaged | Use the vent override and, if poisoned, use an antidote | The hazard can be stopped and the attempted filtration can be retried | CC-003 |
| The clear pond shows the target clue | Hit the indicated target | The Great Fairy rises with a key available, awaiting interaction | CC-004 |
| The key bearer is reachable | Interact with the Great Fairy | Mara receives the Bronze Key | CC-004 |
| The Bronze Key is carried and Haunted Hilltop's hub gate is locked | Address the matching gate and cross | The gate opens and Mara enters Haunted Hilltop | CC-005 |

## Strategic and experiential structure

Use the live dial to decide when to leave the valve and when to trigger
the pump. Successful operation changes what the water tells the player.
The reflected clue, its qualifying hit, the actual key pickup and the
action that opens the gate are separate observable steps.

## Replay and variation

Start inside Fairy Pond in Survival Horror. Open the pump curtain and
raise the needle enough to allow for transit. Observe whether it falls
into the band before activating. On a successful activation, compare the
pond before and after the filter, then record the Fairy's emergence,
the next interaction that awards the key and the hub gate opening.
On a separate attempt, record one out-of-band activation that starts
the vents and use the override. Record hit coordinates by build before
generalising acceptable shot positions.

## Adjacent systems and history

Other Bronze Key doors, the Fairy's passphrase, park combat, other hints
and Haunted Hilltop's internal quest are separate scopes. Later or
alternate-mode balance and input tolerances remain untested.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-341 | Move across the room and address fixtures and the key bearer |
| System Behaviour | SYS-112, SYS-2354, SYS-2355 | Open the compatible gate, time the pressure-driven filter and expose the separate key interaction |
| Constraint | — | The timed range and key prerequisites are part of the system transitions |
| Information | INF-179, INF-798 | Read the visible room and the clue in the newly clear water |
| Objective | — | The packet ends on first passage through the compatible gate |
| Time | TIM-003 | Pressure changes during movement and while waiting |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `927` (`GAME-0001`–`GAME-0927`).
- Exact genome matches: none.
- Tied near matches: `GAME-0615` — Skate Story (`4 / 13 = 0.307692`); `GAME-0818` — Minecraft Dungeons II (`4 / 13 = 0.307692`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Skate Story (GAME-0615)](../s-z/skate-story.md) | ACT-008, ACT-341, INF-179, TIM-003 | Both require live movement to an addressed fixture. Skate Story uses a taught Ollie at marked crests to open a portal. Crow Country times a pump, uses a reflection and brings a separate key to the hub gate. | Near, `0.307692`. |
| [Minecraft Dungeons II (GAME-0818)](../m-r/minecraft-dungeons-ii.md) | ACT-008, ACT-341, INF-179, TIM-003 | Both end the sampled route at a gate opened through a context action. Minecraft Dungeons II requires the declared group of zombies defeated before the gate lever becomes useful. Crow Country uses a typed key recovered from a separate puzzle. | Near, `0.307692`. |

## Taxonomy impact

- Add `SYS-2354`, `SYS-2355` and `INF-798`. See
  [Taxonomy Change 665](../../../research/taxonomy-changes/TAXONOMY_CHANGE_665.md).
- Reuse five active genes. Existing signatures and combinations remain intact.

## Negative results

- `ACT-087` requires separately selecting a held object. The witnesses
  support the context interaction at the gate, without establishing an
  independent item-selection step.
- `SYS-063` requires contact pickup and key consumption at the barrier.
  The route shows distinct addressed interactions, and the same key is
  documented for several doors.
- `SYS-1237` uses separate aimed shots to reveal and claim an item. Here
  the pressure operation exposes the clue, a hit exposes the bearer
  and an interaction acquires the item.
- `OBJ-442` requires a carried credential and secured container before
  a separate key. The preceding Fairy phrase is outside this scope and
  the selected room uses a pressure-dependent clue.
- No verified combination is a proper subset of the signature.

## Delta summary

The time-sensitive filter makes a spatial clue readable. The target hit
and the key transfer are distinct states, and only use of the key at the
matching gate changes the surveyed route.

## New facts

- [Confirmed | Corroborated | High] A marked pressure band gates
  filtration. The clear water reveals a cue that leads through a separate
  key interaction to a typed park gate (CC-002, CC-004–CC-005).

## New genes

- [Observation | Corroborated | High] Three genes isolate pressure-timed
  filtration, the reflected clue and the hit-to-bearer transition.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_665` records the
  operational comparisons and the limit on impact position claims.

## New questions

- Can the same PS5 build accept more than one effective target position?
- Which later doors consume a separate item versus reusing the Bronze Key?

## Next recommended game

- [Hypothesis | Limited | Medium] E.V.O.: Search for Eden, original SNES.
- Optimisation criterion: continue the approved platform and genre rotation.
- Expected information gain: isolate one acquisition and adaptation loop
  and its immediate effect on the playable route.
- Backlog impact: continue Selection 087 at its fifth game.

## Why this game

- [Hypothesis | Limited | Medium] A small route joins timed operation,
  spatial information and typed-item access while keeping their state
  changes observable and independently testable.
