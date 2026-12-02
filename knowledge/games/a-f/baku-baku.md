---
game_id: GAME-0803
slug: baku-baku
game_title: Baku Baku
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-005
    - ACT-006
  system:
    - SYS-006
    - SYS-007
    - SYS-009
    - SYS-011
    - SYS-012
    - SYS-2157
    - SYS-2158
  constraint:
    - CON-001
    - CON-008
  information:
    - INF-001
    - INF-005
    - INF-693
  objective:
    - OBJ-398
  time:
    - TIM-003
---

# Game: Baku Baku

## Analysis scope

- Version / ruleset: original commercial English North American
  Sega Saturn disc, released in 1996 as Baku Baku on the packaging.
  The documented disk identity is 81501 / MK-81501, version 1.004.
  The filmed routes are English Saturn sessions without a disk hash.
- Structured analysis target: `PLAT-SEGA-SATURN`, Arcade Mode 1P
  Polly, Expert, stage 1 against Silver Angela. W1 sets CPU
  Difficulty to Easy before choosing the separate Expert path.
  W2 does not expose the same setting. No shared seed is assumed.
- Entry: the first pair becomes controllable after the opening
  ready signal. Both fields are initially empty.
- Primary decision loop: inspect the current pair and the ordered
  strip. Shift or turn it during descent. Place an
  animal next to its own food or bring compatible food to a
  settled animal. Use the falling blocks above the cleared
  group to form another eligible contact.
- Positive exit: in W2, a rabbit clears carrots. The monkeys and
  panda fall to bananas and bamboo, respectively. A pending
  quantity of 23 on the rival side precedes the incoming drop.
  End the detailed trace at that delivery. A separate same-round
  endpoint confirms the rule for winning against the rival.
- Included: lateral and rotational placement, accelerated descent,
  separate bounded fields, typed match and release, support
  loss, automatic continuation, incoming attack warning and receipt,
  and entry-space loss as the round objective.
- Excluded: exact attack formula, target-column allocation,
  next-block generator, BB Coins, settings outside the witnessed
  runs, other modes, later stages, ST-V hardware and other ports.
- Direct-play status: no own launch, disk inspection or controller
  capture. Sega's original instruction booklet and two English
  Saturn recordings support the scoped rules. The recordings
  establish visible transitions but not dump identity. Frames
  were inspected in the background without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `BBK-001` | Sega sold the original English North American Saturn disc in 1996 as Baku Baku. Separate disc documentation identifies 81501 and version 1.004. | Observation | Corroborated | High | P1, R1, R2 |
| `BBK-002` | A pair falls in the active well and can shift, rotate or accelerate before settling. The ordered next-block strip and the current wells are visible. The successor arrives after settlement and local resolution. | Observation | Corroborated | High | P1, W1, W2 |
| `BBK-003` | Orthogonal contact with the appropriate animal activates consumption of the reached group of connected food. The animal and participating food leave the field; unconnected food can remain. | Observation | Corroborated | High | P1, W1, W2 |
| `BBK-004` | Removal opens supporting cells. The blocks above fall, and newly valid contacts can clear again without another placement. One witnessed carrot clearance leads to both banana and bamboo removal. | Observation | Corroborated | High | P1, W1, W2 |
| `BBK-005` | A qualifying clear or cascade queues an attack. The receiving side shows the pending count before ordinary animal or food blocks fall into its well. W2 shows 23 before the large delivery, then zero with new occupancy. | Observation | Corroborated | High | P1, W2 |
| `BBK-006` | The round result follows a blocked rival board. The winning field can contain blocks and the numerical score is accounted separately. | Observation | Corroborated | High | P1, W2 |

## Basic data

- Release / origin: Sega AM3, Sega, 1996. US box SKU 81501.
  The documented disc title adds *Animal: World Zookeeper Contest*.
- Platform: Sega Saturn, the native commercial NTSC-U disc.
- Mechanical families: matching and combination (`FAM-004`),
  spatial assembly and packing (`FAM-006`), real-time system
  pressure (`FAM-010`) and ordered dependency sequencing (`FAM-017`).

### Sources and limits

- P1 — [Sega's original North American Saturn instruction booklet](https://manualzz.com/doc/25204231/sega-baku-baku-animal-video-game-user-manual).
  Printed pp. 4–5 identify controls. Game Rules and Screen Signals
  on pp. 8–9 describe orthogonal food groups, falling blocks,
  preview and the attack indicators. Arcade Mode explains the
  two-field verdict. The Common Combo diagram on p. 15 removes a
  carrot below a monkey, allowing it to reach bananas. The screen
  section describes block removal and chains while the combo tip
  refers to food counts. This packet does not derive a formula.
- R1 — [Museo del Videojuego preservation catalog](https://www.museodelvideojuego.com/juegos/sega-saturn/usa/baku-baku).
  Catalogs the licensed US Saturn CD, 1996, reference 81501.
  The specific date differs from the
  [GameFAQs release listing](https://gamefaqs.gamespot.com/saturn/196682-baku-baku/data).
  Both identify the same year and reference.
- R2 — [Redump original USA disc record](https://redump.info/disc/26572).
  Gives English disc 81501, internal number MK-81501 and version
  1.004. The dated executable header identifies the mastered
  disc. The filmed builds have no reported hashes.
- W1 — [LongplayArchive, NTSC Saturn capture by nikodem123asdf](https://www.youtube.com/watch?v=LEFIb_FDvLg&t=125s).
  The English Saturn attract guide at 2:09–2:53 shows
  rotation, an eligible food match and collapses with different
  initiating groups. Settings and the Expert path are visible
  at 3:45–4:11. Silver Angela and the running fields appear
  at 4:16–4:25. At 4:39–4:45, a right-side dog consumes a
  compatible block while other icons remain in their cells.
  The description only specifies NTSC. Its April date is not
  independently accepted as the North American retail date.
- W2 — [NintendoComplete, English Saturn playthrough](https://www.youtube.com/watch?v=lrVuiiY41uA&t=2000s).
  Expert begins at 33:20, and the first pair enters about 33:38.
  At 33:44–33:47, the left field places a carrot below a panda
  over the rabbit. Carrots leave first, and falling monkeys and
  panda reach bananas and bamboo around 33:48–33:50. At
  33:49–33:51 the right-side heart reads 23 before the large
  receipt. At 33:52 it reads zero and a new pile occupies the
  right side. The round verdict at 35:15–35:20 follows a later
  top obstruction with occupied cells still visible on the left.
  The capture attributes Saturn and shows the English release's
  menu and stage labels. No input log or disk revision is given.

## Mechanical decomposition

### Action Genes

- `ACT-005` — Slide and rotate the descending two-cell pair.
  Position the carrot below the panda before reaching the
  resting rabbit. BBK-002.
- `ACT-006` — Use the downward control to hasten descent while
  the pair keeps its active direction and later settlement. BBK-002.

### System Behaviour Genes

- `SYS-006` — The active pair moves downward under live gravity.
  BBK-002.
- `SYS-007` — Reaching support makes the placed blocks part of
  the well. No separately confirmed placement is required. BBK-002.
- `SYS-009` — The next falling pair takes over after placement
  and local resolution. BBK-002.
- `SYS-011` — Removing carrots withdraws support and drops the
  retained blocks to reachable lower positions. BBK-004.
- `SYS-012` — Re-evaluate compatible contacts after the fall so
  bananas and bamboo can clear without another active pair. BBK-004.
- `SYS-2157` — Detect the animal's eligible food contact, then
  follow shared edges throughout that food group and remove the
  participating blocks. BBK-003–BBK-004.
- `SYS-2158` — Convert a qualifying result into a pending batch
  and add those blocks to the other board through a later
  descent. BBK-005.

### Constraint Genes

- `CON-001` — Both fields have fixed occupiable cells. Removing
  one block opens space in its own well. BBK-002–BBK-004.
- `CON-008` — Occupied entry space can end the affected field's
  attempt to play another pair. BBK-006.

### Information Genes

- `INF-001` — See the board, falling pair and settled cells on
  both sides during placement. BBK-002.
- `INF-005` — Read the ordered next-block identities. No
  claim about the sequence beyond the strip. BBK-002.
- `INF-693` — Read how many attack blocks are due on the
  receiving side before they settle there. BBK-005.

### Objective Genes

- `OBJ-398` — Win the duel by keeping your entry usable after
  the rival runs out of entry space. BBK-006.

### Time Genes

- `TIM-003` — Choose the landing while the pair continues to
  fall. BBK-002.

## Reproducible transitions

| Before | Action | Result | Evidence |
| --- | --- | --- | --- |
| The Expert stage 1 wells are empty. | Position the first paired tiles as live descent begins. | Settled blocks start the two independently occupied fields, and the preview advances. | BBK-002, W1 4:19–4:30, W2 33:37–33:44 |
| The left rabbit is alongside a stack with lower bamboo, carrots above it and monkeys above those. | Rotate and land the panda/carrot pair with the carrot below the panda, above the rabbit and to the side of the other carrots. | The rabbit removes the connected carrots while the monkey and panda blocks are still present. | BBK-003, W2 33:46–33:48 |
| The carrot clearance leaves vertical gaps. | Let the surviving blocks settle. | Monkeys reach the banana column and the panda reaches bamboo. Those contacts resolve as further food clears without another player placement. | BBK-004, P1 Common Combo, W2 33:48–33:50 |
| The right field still has a sparse stack and its normal active pair. | Let the queued response resolve. | The right indicator first shows 23, then returns to zero as a batch of new animal and food blocks arrives. | BBK-005, W2 33:49–33:52 |
| Later in the same round, the right stack reaches the entry region while the left field retains space. | Resolve the final delivered stack. | Player 1 receives the win message with occupied cells still visible on the left. | BBK-006, P1 Arcade Mode, W2 35:14–35:20 |

## Strategic and experiential structure

- Food alone can sit exposed across several pairs. The useful placement
  bridges the correct animal and its existing connected food. The
  visible upcoming identities help choose whether to store food or
  trigger a known clearance.
- The supporting carrots serve as a temporary separator. Their
  removal improves the player's well and also transports other
  blocks to eligible food. The resulting attack puts separate
  occupancy pressure on the opponent through a later delivery.
- The visible pending attack quantity distinguishes the time to
  prepare for a hit from the actual new arrangement. It does not
  give a preview of the landing columns and types.

## Replay and variation

- The two Expert recordings give different openings and documented
  settings. They corroborate the general placement and match rules.
  The 23-block delivery is an observed W2 instance.
- A manual Common Combo gives an independent, small positive
  example of the support-removal mechanism with a different stack.
  No thresholds or allocation law are inferred from that example.

## Adjacent systems and history

- The manual separates coin clears from ordinary attacks. Coin
  timing and settings are outside the detailed trace.
- This is the North American Saturn edition. Arcade hardware,
  alternate Saturn editions and handheld rules remain separate.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-005`, `ACT-006` | Pair translation, rotation and expedited descent |
| System Behaviour | `SYS-006`, `SYS-007`, `SYS-009`, `SYS-011`, `SYS-012`, `SYS-2157`, `SYS-2158` | Live gravity, lock, successor, fall and check, typed food group, pending rival batch |
| Constraint | `CON-001`, `CON-008` | Finite wells and terminal obstruction of entry |
| Information | `INF-001`, `INF-005`, `INF-693` | Visible fields, ordered preview and pending attack quantity |
| Objective | `OBJ-398` | Continue after the opposing field blocks entry |
| Time | `TIM-003` | Input while the pair is descending |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `802` (`GAME-0001`–`GAME-0802`).
- Exact genome matches: none.
- Tied near matches: `GAME-0452` — Dr. Mario (`12 / 23 = 0.521739`); `GAME-0762` — Dr. Mario 64 (`12 / 23 = 0.521739`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0452` — Dr. Mario | Live paired descent, shift and rotation, soft drop, visible field and preview, limited entry, lock, successor and falling cascades. | The NES single-player bottle clears same-colour lines and requires clearing anchored viruses. Baku Baku joins a typed animal to a food component and turns cascades into extra occupancy for the rival. | Near, `12 / 23 = 0.521739` |
| `GAME-0762` — Dr. Mario 64 | Live paired descent, shift and rotation, soft drop, visible field and preview, limited entry, lock, successor and falling cascades. | Its reviewed Classic bottle starts with fixed viruses and clears a same-colour run, with surviving capsule halves or bonds governed by support. Baku Baku uses a different contact predicate and a paired-field loss condition. | Near, `12 / 23 = 0.521739` |

## Taxonomy impact

- Twelve definitions reused and four added. See
  [Taxonomy Change 543](../../../research/taxonomy-changes/TAXONOMY_CHANGE_543.md).

## Delta summary

## New facts

- [Observation | Corroborated | High] One settled carrot can connect
  a rabbit to a larger food group, and removal can expose
  independent later food contacts.
- [Observation | Corroborated | High] The resulting pending quantity
  appears before the receiving well visibly gains new blocks.
  The reviewed delivery shows 23 before settlement.

## New genes

- [Observation | Corroborated | High] `SYS-2157`, `SYS-2158`,
  `INF-693`, `OBJ-398`.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_543` adds
  four definitions; earlier signatures are preserved.

## Negative results

- [Observation | Corroborated | High] Same food alone, or
  diagonal-only adjacency, does not supply the admitted animal contact.
- [Observation | Limited | High] Exact attack arithmetic, placement
  of incoming attack blocks and binary identity across recordings
  are unverified.

## Follow-up

- Finish Selection 072 with
  [Hot Wheels Unleashed 2: Turbocharged](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_072.md).
