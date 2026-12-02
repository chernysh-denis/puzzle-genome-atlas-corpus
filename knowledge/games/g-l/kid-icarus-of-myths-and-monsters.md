---
game_id: GAME-0785
slug: kid-icarus-of-myths-and-monsters
game_title: "Kid Icarus: Of Myths and Monsters"
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
  system:
    - SYS-036
    - SYS-037
    - SYS-2120
    - SYS-2121
    - SYS-2122
  constraint: []
  information:
    - INF-192
  objective: []
  time:
    - TIM-003
---

# Game: Kid Icarus: Of Myths and Monsters — opening tower and first Bat Chamber

See the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Wing animation, arrow size, individual enemies and door sprites
are carrier parameters.

## Analysis scope

- Version / ruleset: North American commercial English Game Boy
  cartridge in 1991. Ordinary New Game, default controls, bow,
  no carried Feather flight power. Original Game Boy rules are
  reconstructed from the release booklet and two attributed
  English Game Boy recordings. Exact installed images, cartridge
  revisions and capture hardware are unverified.
- Structured analysis target: `PLAT-GAME-BOY`. Initial foothold
  through the first visit and return from the Bat Chamber in
  area 1-1 of the Under World Tower. The 3DS and Switch releases
  are outside this analysis.
- Primary decision loop: inspect the next ledges and enemies
  as the view scrolls. Jump and steer between footholds, using
  repeated A presses in flight for a gentler landing or a longer
  jump as documented. Aim the bow at the current threat. Choose
  to enter the first Bat Chamber, shoot bats, collect reachable
  hearts and return through its entrance to the tower.
- Entry and exit: start at the initial Under World foothold
  after New Game. End at the first return from the Bat Chamber,
  with the entrance barred and the collected counter retained.
  The earlier Information Centre is a separately visited room
  and an evidentiary waypoint. Its hammer advice does not imply
  hammer acquisition in this scope.
- Included: direct movement and jumping, repeated A during a
  jump, fall and land, local viewport, ordinary arrow shots,
  bounded live encounter, collectible currency before and inside
  the bat room, and closure of that chamber entrance after its
  visit. The normal climb resumes upon returning to the tower.
- Excluded: shop purchases, hammered walls, training, treasure
  jars, recovery items, pause panning, final checkpoint, saving,
  later rooms and boss and Feather flight. No failed re-entry
  input was recorded. Exact airborne speed, input count,
  retargeting range and per-frame enemy logic are unmeasured.
- Direct-play status: no researcher execution. The Nintendo
  booklet and period Nintendo Power coverage were compared to
  two independent recordings via silent background frame
  extraction. Their gameplay frames establish the order and
  outcomes. They do not furnish a synchronized button trace.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| KI-001 | Move sideways with the directional pad, jump with A, and press B to release an arrow. Up aims the bow upwards in an appropriate stance. | Observation | Direct | High | P1 pp. 7–8; W1 0:43–0:59 |
| KI-002 | Repeated A presses within a jump soften the landing and enable a longer jump. The observations show ordinary live descent and support; they do not measure the effect of any individual tap. | Observation | Direct | High | P1 pp. 7, 26; W1 0:41–1:00; W2 1:28–2:11 |
| KI-003 | The opening tower scrolls through successive ledges with only the nearby support and hazards exposed. The first information door and the later Bat Chamber entrance are different locations. | Observation | Corroborated | High | P1 pp. 11, 24; P2 area 1-1 map; W1 0:34–1:02; W2 1:18–2:15 |
| KI-004 | Bat Chamber entry replaces the tower view with a bounded interior. Bats start flying while Pit can move and shoot. Arrows can defeat them and leave collectible half hearts. The door is visible during the fight. | Observation | Corroborated | High | P1 pp. 13, 24, 29; P2 area 1-1 notes; W1 1:02–1:12; W2 2:15–2:26 |
| KI-005 | Touching the dropped hearts credits spendable stock separately from defeating enemies. W1 moves from 4 to 34 hearts and W2 from 41 to 81 in this room. Those amounts carry back outside. | Observation | Corroborated | High | P1 p. 13; P2 bat room notes; W1 1:02–1:20; W2 2:15–2:38 |
| KI-006 | Leaving through the same door returns to the previous tower position with the chamber entrance visibly barred. Nintendo Power describes this chamber as a single visit. Durability across continue and reset is unverified. | Observation | Corroborated | High | P2 area 1-1; W1 1:17–1:20; W2 2:36–2:38 |

## Basic data

- Release / origin: Nintendo's original Game Boy sequel released
  in North America in 1991. Cartridge and booklet identity are
  attributed to the North American product record. The exact
  retail day is unnecessary for this scope.
- Mechanical family: `FAM-007`, physics and object manipulation.
  Traversal depends on jump trajectory and landing support
  before the player repositions to shoot moving targets.
- Sources accessed 2026-12-01.

### Sources and limits

- **P1:** [North American Nintendo instruction booklet, DMG-KA-USA-1](https://www.sprintinglegs.com/gbdb/manuals/manualdata?id=217),
  controls pp. 7–8, the first tower p. 11, hearts p. 13,
  chambers p. 24, jumping p. 26 and bats p. 29. The
  [archived Nintendo booklet page images](https://flyingomelette.com/kidicarus/kidicarusscans.html)
  and matching [Australian English transcription](https://www.world-of-nintendo.com/manuals/game_boy/kid_icarus_myths_and_m.shtml)
  provide page-level checks. Edition roles remain separate.
- **P2:** [Nintendo Power No. 30, November 1991](https://fliphtml5.com/zrdmcs/rmae/),
  Game Boy coverage and the first map. Its [area 1-1 scan](https://flyingomelette.com/kidicarus/scans/npreview-pg2.jpg)
  identifies the Bat Chamber and explains single visits and
  five-heart bat drops. The map depicts later rooms that are
  outside this packet.
- **W1:** [LongplayArchive's NTSC Game Boy playthrough](https://www.youtube.com/watch?v=la9M1CRapUM&t=30s).
  From 0:31 to about 1:20 it enters Don's room, climbs
  with four hearts, enters the Bat Chamber, hits bats
  from nearby ledges and returns with 34.
- **W2:** [NintendoComplete's 1991 Game Boy playthrough](https://www.youtube.com/watch?v=QKYQwlTyCN4&t=78s).
  Its first foothold is visible at 1:18. It earns more
  hearts outside before entering the same chamber with
  41 at about 2:15. The right exit is approached at 2:36
  with 81, which remain visible back outside around 2:38.
- Nintendo's [current Game Boy collection](https://www.nintendo.com/us/store/products/game-boy-nintendo-classics-switch/)
  provides an authorized later way to access the title.
  Cartridge and emulated release features are not equated.

## Mechanical decomposition

### Action Genes

- `ACT-008`: steer Pit along platforms and through jumps between
  heights. The same movement repositions him relative to
  the open chamber doorway and the collectible drops. KI-001,
  KI-003, KI-005.
- `ACT-161`: direct the current bow at a reachable target and
  fire. A horizontal shot from a ledge and the documented
  upward aim cover different angles. KI-001, KI-004.

### System Behaviour Genes

- `SYS-036`: Pit traverses the change in height through live
  falling and landing on physical support. KI-002, KI-003.
- `SYS-037`: contact with the separate drop removes it and
  credits the heart count while play continues. KI-005.
- `SYS-2120`: repeating the jump command while airborne
  softens the current descent and can lengthen the same jump.
  It does not require the optional flying Feather. KI-002.
- `SYS-2121`: an available optional chamber accepts a visit
  from the tower, provides a return, and visibly bars the
  outer entrance afterward. No early reward is automatically
  reset for a second visit. KI-003, KI-006.
- `SYS-2122`: eligible defeated enemies yield physical tokens
  for a separate spendable reserve. The manual's half hearts
  are currency even though a separate bar tracks vitality.
  The value is acquired through the distinct contact rule.
  KI-004, KI-005.

### Constraint Genes

- None separately encoded. The witnessed entry becoming
  barred is part of SYS-2121. Exact jump dimensions and
  arrow reach are scene parameters.

### Information Genes

- `INF-192`: the changing side view shows current support,
  nearby ledges, enemies and the entrance as Pit climbs.
  The viewport does not display the entire tower. KI-003.

### Objective Genes

- None separately encoded. Collecting currency is an optional
  immediate benefit. Finishing the room with a quota or
  defeating all of its bats is not an evidenced exit test.

### Time Genes

- `TIM-003`: world movement and enemy flight continue while
  the player chooses when to jump, fire and collect. The
  scope has no measured countdown. KI-002, KI-004, KI-005.

## Reproducible transitions

| Before | Action or event | Resolution | Claim |
| --- | --- | --- | --- |
| Pit on the initial tower floor | Jump and steer to the next landing | View follows movement and reveals the next local height | KI-001–KI-003 |
| Normal jump in progress | Repeat A during the same jump | The booklet specifies a gentler landing and extended reach. Exact press count is unmeasured | KI-002 |
| First Bat Chamber doorway available | Approach and enter | Replace the tower view with a chamber containing ledges and live bats | KI-003, KI-004 |
| Bat crosses a reachable firing line | Fire the bow | Eligible defeat removes the bat and leaves a collectible half heart | KI-001, KI-004 |
| Heart remains in the chamber | Contact the drop | Increase spendable hearts, separate from the health display | KI-005 |
| Pit has collected some drops | Use the return doorway | Resume the tower with retained currency and the used entrance visually barred | KI-005, KI-006 |

## Strategic and experiential structure

A ledge offers a firing position at the cost of reaching
moving drops elsewhere. A long jump can help cross the climb
or return to the chamber's door. The side room offers several
closely spaced enemies and multiple pickup opportunities,
but visiting the room and retaining its currency are separate
events. The two players leave with different gains. Neither
trace purchases an item inside the room.

## Replay and variation

Both runs visit the same room and leave through the same side.
They reach it with different reserves and collect different
amounts. The displayed door change establishes this return.
Admission on a new life, saved-game restore or another regional
binary requires separate evidence, as does the exact timing of
every flap.

## Adjacent systems and history

Bonk's Adventure also lets an airborne input change lateral
reach, but its attack input produces rotations and has a
distinct dive and hit rule. Here the A jump input softens the
same ongoing jump, while bow fire is separate. The original
NES Kid Icarus and later Nintendo emulation suite cannot
supply undocumented Game Boy fall or save behaviour.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161` | steer, jump, aim and bow release |
| System Behaviour | `SYS-036`, `SYS-037`, `SYS-2120`, `SYS-2121`, `SYS-2122` | gravity and support, contact pickup, repeated A, consumed visit and currency drop |
| Constraint | none | chamber closure included in its system transition |
| Information | `INF-192` | bounded side view of supports and threats |
| Objective | none | optional resource collection and return boundary |
| Time | `TIM-003` | live movement with available input |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `784` (`GAME-0001`–`GAME-0784`).
- Exact genome matches: none.
- Tied near matches: `GAME-0692` — Klonoa 2: Lunatea's Veil (`5 / 13 = 0.384615`); `GAME-0746` — Bonk's Adventure (`5 / 13 = 0.384615`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0692` — Klonoa 2: Lunatea's Veil | Direct steering, live body motion, contact pickups and a local side view | Klonoa takes and spends a captive enemy for a jump. Pit can prolong the current jump with repeated input and defeats bats to spawn currency in a one-visit room. | Near, `5 / 13 = 0.384615` |
| `GAME-0746` — Bonk's Adventure | Direct steering, live body motion, contact pickups and a local side view | Bonk repeats an airborne attack spin, can dive and uses temporary power states. Pit repeats the jump input and separately aims a bow for spendable drops. | Near, `5 / 13 = 0.384615` |

### Preserved research notes

- New genes: SYS-2120, SYS-2121, SYS-2122.

## Taxonomy impact

- Six retained definitions and three new Active definitions
  separate continuing a jump, consuming one visit and
  spawning a currency token from a qualifying enemy.
- [Taxonomy Change 526](../../../research/taxonomy-changes/TAXONOMY_CHANGE_526.md)
  records the operational boundaries without revising earlier games.

## Negative results

- The manual states repeated A can soften descent. It does
  not establish a second independent jump, sustained free
  flight or a measured button frequency in the current capture.
- Bat hearts add currency and do not fill the vitality bar.
- A visibly closed return door and the period account do not
  establish a general persistence rule across credits or saves.

## Delta summary

## New facts

- [Observation | Corroborated | High] The earliest Bat Chamber
  follows the opening ledges. Both traces return with currency
  gained in the room and the outside door visibly closed.
- [Observation | Direct | High] The release booklet separates
  the longer, gentler ordinary jump from later temporary flight.

## New genes

- [Observation | Corroborated | High] Reapplying the jump input,
  resolving the optional chamber visit and emitting a spendable
  enemy drop are separate transitions.

## New combinations

- [Observation | Direct | High] No verified proper-subset
  combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_526`
  adds SYS-2120 through SYS-2122 and preserves earlier signatures.

## New questions

- Does leaving the room with live bats preserve the same
  access closure? The observed runs do not test early exit.
- Which precise inputs extend the jump's safe range on stock
  original hardware?

## Next recommended game

- [Hypothesis | Limited | Medium] GAME-0786 SteamWorld Build on
  Nintendo Switch. Follow the first infrastructure chain that
  supplies a settlement requirement or mine gate.

## Why this game

- [Observation | Corroborated | High] The optional room changes
  the immediate threats and ways to earn currency from the
  opening climb. The return provides a visible access change
  and a retained resource outcome.
