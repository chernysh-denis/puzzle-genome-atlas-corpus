---
game_id: GAME-0900
slug: zillion
game_title: Zillion
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-1061
    - ACT-1062
  system:
    - SYS-2312
  constraint:
    - CON-961
  information:
    - INF-179
    - INF-774
  objective:
    - OBJ-026
  time: []
---

# Game: Zillion — four symbols to the lower-left door

Use the canonical [vocabulary and signature rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The player combines four local observations with a separately held ID
card, then crosses the passage authorized by the terminal.

## Analysis scope

- Version / ruleset: original Japanese commercial Sega Mark III Gold
  Cartridge, Sega `G-1325`, May 24, 1987. Single-player ordinary rules.
  Sega's Japanese catalogue identifies the cartridge. The Japanese
  title and instruction screens identify the observed ruleset. The
  exact runtime and cartridge revision of the capture remain unverified.
- Structured analysis target: `PLAT-SEGA-MARK-III`.
- Primary decision loop: navigate the reachable ledges, fire at the
  breakable cylinders, and inspect each opened shell at close range.
  Recall the four observed symbols, access the terminal with a held
  ordinary ID card, select the four glyphs and submit. Leave the
  monitor and cross the opened route.
- Entry and exit: use the blue chamber in the Japanese recording
  after its previously shown Warp A return and corridor approach.
  Enter from the right with an available ordinary ID. The terminal
  is on the lower level, left of the interior divider. The lower-left
  passage begins barred, and the upper two cylinders remain intact
  in the successful trace. Stop on the first screen to the left
  after crossing the newly opened lower passage.
- Included: room geometry, local aimed shots, opened-shell inspection,
  one glyph at a time, four-symbol submission and result, ID
  authorization and return, route opening and ordinary traversal.
- Excluded: how the run obtained its earlier card or weapon state,
  combat in neighbouring rooms, upper barrier timing and auxiliary
  commands as playable goals, elevators elsewhere, the exact random
  seed or revisit rules, broader map, rescued partners, floppy disks
  and the main computer.
- Potential scoped modules: independently rerun the passage with a
  reordered submission and compare unused or incorrectly spent IDs
  on the same verified Japanese cartridge.
- Direct-play status: no independent Japanese Mark III session.
  Muted background frame review traced the Japanese release footage
  and its in-game briefing. The official catalogue provides the
  hardware and edition boundary. The Japanese route guide and
  the US booklet supply separately attributed rule corroboration.
  The witness records one successful submission after the four reads,
  in the same order as observed. Arbitrary order is documented, with
  no separate permutation experiment on the reviewed Japanese run.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| ZIL-001 | Sega lists the original Japanese Gold Cartridge as G-1325 on May 24, 1987, in its Mark III software catalogue. Sega documents the Mark III as a distinct original hardware model. | Confirmed | Corroborated | High | P1, P2, S1 |
| ZIL-002 | In the scoped blue chamber, the four required capsules lie at different reachable heights. Opening a capsule by a shot precedes addressing the remaining shell. Facing its opened contents produces one local command glyph. | Observation | Corroborated | High | P3, W1 05:18–05:31, S1, S2 |
| ZIL-003 | A held ordinary ID card permits access to the local computer. Four selections enter a buffer from the displayed palette. The monitor has a separate confirmation control, a backspace control and an exit. | Observation | Corroborated | High | W1 01:44–01:53 and 05:31–05:42, P3, S1 |
| ZIL-004 | The ordinary opening operation accepts the four required room symbols as a group. A Japanese walkthrough explicitly permits any order, corroborated by the US manual and guide. The one witnessed successful submission preserves the collection order. | Observation | Corroborated | High | W1 01:50–01:54, 05:20–05:42, P3, S1, S3 |
| ZIL-005 | The opening result acknowledges the returnable ID and permits returning from the monitor. The lower-left grille is gone upon return, and the player crosses left into an adjacent blue chamber. | Observation | Corroborated | High | W1 05:41–05:47, P3, S1 |
| ZIL-006 | The Japanese briefing distinguishes the door-opening card return from paid auxiliary commands and the special red main-computer card. In the reviewed room the returned card is announced by the monitor. Exact wrong-code penalties on the Japanese cartridge remain open. | Observation | Corroborated | High | W1 01:44–01:54 and 05:41–05:44, P3, S1, S2 |

## Basic data

- Release / origin: Sega Enterprises' May 24, 1987 Gold Cartridge for
  the Japanese Mark III, domestically titled Akai Koudan Zillion.
  Zillion is the established short catalogue title. Later regional
  editions and the separate Tri Formation game sit outside this unit.
- Platform: Japanese Sega Mark III cartridge `G-1325`. Sega lists
  Japanese Master System compatibility separately from the choice of
  a Mark III analysis target.
- Mechanical family: `FAM-016`, rule and interface manipulation. A
  separately operated symbolic interface changes the room's passability.
- Sources, checked 2026-12-07:
  - P1: [SEGA Mark III software catalogue](https://www.sega.jp/history/hard/segamark3/software.html),
    1987, May 24 row, G-1325, original release record.
  - P2: [SEGA Mark III hardware record](https://www.sega.jp/history/hard/segamark3/),
    SG-1000M3 and original cartridge form.
  - P3: [Sega US booklet transcript](https://www.smspower.org/seganotebook/zillion/manual/zillionm.html),
    Computer Cylinders and Activate Computer. The text documents
    inspection, ID authorization, four glyphs, submission, return and
    the order rule for that regional booklet. The Japanese witnesses
    supply the target-specific corroboration.
  - W1: [Game Sanran Channel Akatsuki Japanese walkthrough](https://www.youtube.com/watch?v=0vDrVGZFYbk&t=318s)
    as indexed by its Japanese Mark III title. The Japanese mission
    briefing at 01:44–01:54 explains ID use and the local command.
    At 05:18–05:30 the player moves between ledges and reads the
    four code shells. At 05:31–05:43 the monitor receives and
    accepts the glyph group. At 05:44–05:47 the agent crosses the
    released lower-left passage. The title and briefing distinguish
    the Japanese version from a US cartridge capture.
  - W2: [SEGA Hardware Ending Collection](https://www.youtube.com/watch?v=DHvoOqHNYu8),
    attributed Japanese Mark III footage. The title and opening at
    00:10–01:35 corroborate the Japanese presentation and briefing route.
  - S1: [SSSG Japanese route and command notes](https://sesesega.hatenablog.jp/entry/zillion),
    release, breakable containers, local symbols, order independence,
    paid global commands and the distinction between code and item boxes.
  - S2: [Japanese Game Catalogue overview](https://w.atwiki.jp/gcmatome/pages/6947.html),
    console family, code entry, ID and auxiliary operations.
  - S3: [Nebu's US Master System route](https://gamefaqs.gamespot.com/sms/588176-zillion/faqs/8371),
    capsule investigation, order-rule corroboration and returnable ID.
    Its particular room route is a different witness.

## Mechanical decomposition

### Action Genes

- `ACT-008`: walk and jump between the room's ledges, approach the
  terminal and later traverse the ground-level opening.
- `ACT-161`: aim an ordinary science-fiction shot across a reachable
  line to fracture a container. The target changes visually and remains
  a separate local interaction.
- `ACT-1062`: issue the inspection input at an already opened shell
  to expose its local glyph. The display appears when the character
  turns toward the wall at the addressed shell.
- `ACT-1061`: select the required four glyphs from the palette,
  with backspace available for editing. Submit the assembled group
  through the distinct confirmation control. The palette of selectable
  symbols remains visible on the monitor.
- Parameters: reach, capsule position, palette, number of selections,
  cursor and confirmation. ZIL-002–ZIL-005.

### System Behaviour Genes

- `SYS-2312`: validate the completed local symbol group without
  requiring particular slot order, acknowledge the ordinary Door Open
  command and make the addressed exit traversable. A successful
  receipt appears before ordinary traversal resumes.
- The witnessed palette-position shorthand was 8, 2, 9, 5, numbered
  1 to 0 from the left. It is a description of one room instance.
  The rules record requires checking the actual four local displays.
- Parameters: current room symbols, comparison rule, confirmation,
  acknowledged action and affected passage. ZIL-003–ZIL-005.

### Constraint Genes

- `CON-961`: admission requires an ordinary ID. It is temporarily
  engaged for the terminal operation. The door-opening result returns
  it, while the briefing identifies auxiliary commands as paid uses
  of the same resource.
- Parameters: current card possession, operation class, return and
  consumption. ZIL-003, ZIL-005, ZIL-006.

### Information Genes

- `INF-179`: the room view presents the ledges, reachable shells,
  terminal, barred exits and the upper electrical hazard together.
- `INF-774`: the single local glyph is shown by the inspected shell.
  Walking to another item or entering the terminal replaces that
  display with ordinary room or monitor information. The terminal
  shows the player's entered symbols, separately from the clues.
- Claim IDs: ZIL-002–ZIL-005.

### Objective Genes

- `OBJ-026`: complete the bounded route by traversing the released
  lower-left opening into the next chamber. The receipt and the
  character's crossing are separate observable end states.
- Claim IDs: ZIL-004, ZIL-005.

### Time Genes

- No separate time gene is required for this room's recognized
  group and route-opening predicate. The upper electrical hazard
  is visible in the room. Its timing and auxiliary commands are
  excluded from the verified passage.

## Reproducible transitions

| Before | Action | Resolved state | Claim ID |
| --- | --- | --- | --- |
| Visible intact cylinder on a reachable ledge | Aim and shoot the shell | The cracked container remains at the same spot for inspection | ZIL-002 |
| Opened shell, character adjacent | Use the local inspect input | One temporary glyph appears by that shell, separately from the terminal buffer | ZIL-002 |
| Four glyphs known, ID held and lower-left exit barred | Approach the terminal, select each glyph and submit | The monitor identifies Door Open and directs the player to take the ID | ZIL-003–ZIL-006 |
| Result confirmed on the monitor, route still unvisited | Exit the monitor and walk through the lower-left boundary | The former grille permits crossing, changing to the adjacent screen | ZIL-005 |

## Strategic and experiential structure

The route requires moving to several evidence positions, then
remembering a group while travelling back to a separate receiver.
Because order is free, any convenient ledge route can supply the
same answer. The relevant constraint is access to the receiver
with a held ID card. A successful opening preserves the ability
to tackle a later terminal.

## Replay and variation

- Use the local glyphs in the current attempt. The literal palette
  order seen in the witness is an observation, not a reusable
  answer for every room and visit.
- Exact reseeding and mistake penalties require a marked Japanese
  retest. Overseas documentation is useful for designing it.
- Leaving two high containers untouched in the witness isolates
  the clue requirement from clearing all of the room's loot.

## Adjacent systems and history

The Japanese guide and retrospective catalogue compare the release
with early exploratory action games where progress combines traversal
and local investigation. The atlas comparisons use admitted mechanics.
A resemblance to another game's setting or story does not enter
the signature.

## Normalised genome

| Type | Active gene IDs | Candidate genes or parameters |
| --- | --- | --- |
| Action | ACT-008, ACT-161, ACT-1061, ACT-1062 | Room movement, breakable shell, addressed inspection, glyph selection and submission |
| System Behaviour | SYS-2312 | Current required group, acceptance and local passage update |
| Constraint | CON-961 | Ordinary ID and settlement by operation class |
| Information | INF-179, INF-774 | Local geometry and separate fragment display |
| Objective | OBJ-026 | Cross the opened lower-left passage |
| Time | None | Scope has no admitted deadline |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `899` (`GAME-0001`–`GAME-0899`).
- Exact genome matches: none.
- Tied near matches: `GAME-0882` — Dino Crisis 2 (`4 / 15 = 0.266667`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Dino Crisis 2 (GAME-0882)](../a-f/dino-crisis-2.md) | ACT-008, ACT-161, INF-179, OBJ-026 | Both units combine direct movement with aimed shots, visible room knowledge and a further traversable destination. Dino Crisis 2 uses camera-defined action, recovery, armed enemy pressure and resource settlement on its route. Zillion uses the shot to expose an inspectable clue for a separate ID-gated receiver. | Near, `0.266667`. |

## Taxonomy impact

Reuse four genes and admit five. Separate inspecting a broken shell
from its information display, entering a group from the validator,
and the temporary ID requirement from the glyph predicate.

## Negative results

- `ACT-532` and `CON-953` describe a required ordered credential.
  Here the selection occupies visible positions, but the gate uses
  the complete room group without a position requirement.
- `OBJ-273` describes a campaign-scale fragmented password leading
  to a deadline-bound control room. This unit stops at a single
  local passage.
- Information from a broken capsule is not a carried item. The
  local display is distinct from a card inventory item or a
  persistent clue journal.
- The opened passage follows confirmed submission. Merely exposing
  the clue has no such route-settlement effect.

## Delta summary

Added a Japanese Mark III research entry in which ordered-looking
input controls accept an unordered local credential.

## New facts

- [Observation | Corroborated | High] A broken shell can be separately
  addressed to disclose one command glyph (ZIL-002).
- [Observation | Corroborated | High] One ordinary ID supports a
  completed opening and is returned, with actual traversal following
  monitor exit (ZIL-003–ZIL-006).

## New genes

- [Observation | Corroborated | High] ACT-1061, ACT-1062, SYS-2312,
  CON-961 and INF-774.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 638](../../../research/taxonomy-changes/TAXONOMY_CHANGE_638.md).

## New questions

- Can the same lower-left gate in the exact Japanese cartridge
  be opened with a different input order of the same four symbols
  under a controlled repeat of the room's entry state?
- At what boundary does an inspected clue change on return to the
  same chamber in the Japanese release?

## Next recommended game

- [Hypothesis | Limited | Medium] Wildermyth: Console Edition on Switch.
- Optimisation criterion: move from a textual local receiver to a
  spatial dependency between an actor and a scene object.
- Expected information gain: trace a connection to nearby scenery
  and the attack made available by that link.
- Backlog impact: continue Selection 084 without reordering.

## Why this game

- [Hypothesis | Limited | Medium] Local symbol discovery and temporary
  credentials provide a useful boundary between navigation, discovery
  and authorization in a single playable room.
