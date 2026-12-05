---
game_id: GAME-0840
slug: hammerin-harry
game_title: Hammerin’ Harry
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-1018
  system:
    - SYS-037
    - SYS-1029
    - SYS-2174
    - SYS-2217
    - SYS-2218
    - SYS-2219
  constraint:
    - CON-941
  information:
    - INF-192
    - INF-453
  objective:
    - OBJ-329
  time:
    - TIM-003
---

# Game: Hammerin’ Harry

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: the original English-language 1990 Irem arcade
  release. Reference: the World M81 game listed as hharry in MAME's
  Irem driver. The US cabinet wiring and Japanese bilingual flyer
  document the controls and held items. The English recordings
  corroborate the scoped rules but do not identify their ROM sets,
  emulator settings or physical boards.
- Structured target: PLAT-ARCADE-CABINET. Solo first loop, Stage 1,
  Needless Markup Maul.
- Entry: first player-controlled street view after the stage title,
  before the initial barriers, workers and boxes.
- Primary decision loop: choose when to jump or close in, use the mallet
  to move or break an obstruction, and use the route's exposed pickups
  to prepare for the supervisor. Read the thrown sacks at the fenced
  arena and time a strike to return them.
- Exit: the supervisor has fallen, the time bonus is credited and the
  Stage 2 title appears. Stop before moving in Stage 2.
- Included: direct platform movement, nearby strikes and directional
  hammer inputs, movable and breakable boxes, contact acquisition,
  the helmet's single protection, sack return, side-view information,
  the live clock and stage-clear score.
- Excluded: subsequent stages and loops, the console conversions,
  cabinet DIP variants, continues, full item tables, exact damage,
  frame data and the consequence of running the stage clock out.
- Potential scoped modules: compare the normal and upgraded ground
  strike on the same route, or verify an unprotected hit and recovery
  on a documented board.
- Direct-play status: no personal cabinet session or input trace.
  Original Irem material and two attributed English arcade recordings
  were compared. The frames were examined in the background without
  audio. Capture boards, checksums and service settings are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `HH-001` | Irem's 1990 product has a horizontal joystick-and-buttons cabinet interface. The US manual names separate Hammer and Jump inputs. MAME identifies World M81 hharry separately from the US M84 and Japanese sets. The reference set is defined independently of the recordings. | Observation | Corroborated | High | P1, P2 panel wiring, P3 board notes and GAME declarations. |
| `HH-002` | The first stage opens on a side-view city street. Direct horizontal movement and jumps pass barriers, ledges and workers while the visible stage clock decreases and the view scrolls. The score and remaining life display are visible alongside the clock. | Observation | Corroborated | High | P1 control box, W1 0:41–0:52 and 1:44–2:06, W2 0:27–0:43. |
| `HH-003` | Directions change the effect of a hammer command. The flyer distinguishes level and upward strikes from striking the ground with Down and Hammer. The latter sends a local tremor that temporarily stuns eligible enemies. The upgraded variant is documented to cause damage by vibration. | Observation | Corroborated | High | P1 back, W1 1:37–1:42 and 2:28, W2 2:05 and 2:13. |
| `HH-004` | Close blows can move street props and break boxes. Certain green and yellow boxes contain items. The first shop-front boxes show chips, displacement and a pickup that is separate from the hammer contact. The footage and flyer do not prove that all boxes contain an item. | Observation | Corroborated | High | P1 back, W1 0:48–0:58 and 1:19–1:24, W2 0:40–0:59. |
| `HH-005` | Irem describes the safety helmet as cancelling one knockout. Harry acquires one before the arena. In the first recording the helmet is present during the boss, disappears around the last exchange and Harry remains in play. | Observation | Corroborated | High | P1 back, W1 1:19–1:25 and 2:29–2:33, W2 2:21–2:26. |
| `HH-006` | The supervisor throws sacks. Striking a reachable incoming sack can send it back into him. At the end of the exchange he falls from the arena, Harry celebrates and the game starts the time settlement. This route does not prove that only returned sacks can hurt him. | Observation | Corroborated | High | W1 2:08–2:34, especially 2:27–2:31, W2 2:03–2:28, W3. |
| `HH-007` | The clear screen converts remaining time into points before Stage 2. W1 settles at 74 × 100 = 7,400 in its displayed time units. W2 shows 67 × 100 = 6,700. The player did not collect an exit token. | Observation | Corroborated | High | W1 2:36–2:43, W2 2:29–2:37. |

## Basic data

- Origin: Irem, arcade, 1990.
- Family: FAM-007. Hammer contact moves or opens local objects and can
  return a hostile projectile into the adversary's path.
- P1: [Irem's original bilingual arcade flyer](https://flyers.arcade-museum.com/videogames/show/4058).
  Read the back for the directional hammer commands, hammer-size
  effects and item panel. Japanese product material supports shared
  rules corroborated by the English footage.
- P2: [Irem America's owner's manual](https://pixelsarcadegames.com/wp-content/uploads/2025/07/Daiku_no_Gensan_-_1990_-_Irem.pdf#page=14).
  The cabinet wiring names Hammer and Jump separately.
- P3: [MAME's Irem board driver](https://github.com/mamedev/mame/blob/master/src/mame/irem/m72.cpp).
  The board notes and game declarations distinguish World M81 from
  the US M84, Japanese versions and bootlegs. Documentation is not
  evidence of the recordings' exact hardware.
- W1: [RETRO DANUART's English arcade recording](https://www.youtube.com/watch?v=ngzfq2rbtGA&t=40s).
  Inspect 0:40–2:43. Use 0:48–0:58 for route objects,
  1:19–1:25 for subsequent acquisition, 2:08–2:33 for the arena
  and 2:36–2:43 for settlement and the next stage title.
- W2: [Casual Gamer Danny's English arcade recording](https://www.youtube.com/watch?v=KGGTL9w43XU&t=27s).
  The first course shows the same local structures and another successful
  boss sequence, clear result and transfer at 2:03–2:37.
- W3: [Firsthand arcade play account and boss discussion](https://greatestgames.substack.com/p/the-16-bit-arcade-and-console-era-948).
  The author documents returning the boss's thrown bags with the hammer.
  Later-level and continue claims are outside this record.

## Mechanical decomposition

### Action Genes

- `ACT-008`: move Harry horizontally and jump through the first street,
  raised sections and the arena entrance. The joystick and Jump
  provide distinct movement inputs. `HH-001`, `HH-002`.
- `ACT-161`: close to a reachable worker, route prop or returning
  opportunity and commit a hammer blow. The first boxes and boss
  sacks show different responses to a connected strike.
  `HH-004`, `HH-006`.
- `ACT-1018`: choose a hammer operation by adding a direction to its
  attack input. The flyer distinguishes level attack, Up with
  Hammer to strike above, and Down with Hammer to hit the ground.
  The controller does not choose an inventory weapon for these
  operations. `HH-001`, `HH-003`.

### System Genes

- `SYS-037`: after opening an eligible item box, contact its exposed
  item to acquire it. A contact acquisition and the prior hammer
  contact are separate events. `HH-004`, `HH-005`.
- `SYS-1029`: the stage terminal pays a time contribution on the
  settlement screen. The two witnessed clear displays show
  different remaining time and point amounts. `HH-007`.
- `SYS-2174`: a connected hammer blow can send an incoming sack back
  into the supervisor's half of the arena. Subsequent contact
  supplies the boss hit. It is unresolved whether the bag return
  is the exclusive way to damage him. `HH-006`.
- `SYS-2217`: a strike moves an eligible street prop away from
  its opening position while it remains a world object. This
  changes the local obstacle arrangement without requiring a
  different carried tool. `HH-004`.
- `SYS-2218`: breaking an eligible stocked box exposes its item for
  a separate contact pickup. Some other props can be moved with
  no item released. `HH-004`.
- `SYS-2219`: the downward hammer blow affects nearby enemies through a
  ground tremor. The flyer describes a brief stun with the normal
  hammer and damage through vibration with its stronger variant.
  No exact area, stun time or boss interaction is inferred.
  `HH-003`.

### Constraint Genes

- `CON-941`: a held safety helmet can absorb one otherwise lethal
  event and is consumed by it. The actor continues with the
  replacement-life count unaffected for that absorbed event.
  The supported capacity is one knockout, not persistent armour
  or immunity to every hazard class. `HH-005`.

### Information Genes

- `INF-192`: the scrolling side view shows nearby workers, obstacles,
  potential supports and farther ground within the current frame.
  It reveals more of the street as Harry advances. `HH-002`.
- `INF-453`: the top strip displays the current score, visible
  reserve lives and remaining time alongside the active scene.
  The helmet is separately visible on Harry himself. `HH-002`,
  `HH-005`.

### Objective and Time Genes

- `OBJ-329`: defeat the first stage's required supervisor to settle
  the stage and proceed. Remaining sacks in the arena do not have
  to be collected or destroyed after the boss goes down.
  `HH-006`, `HH-007`.
- `TIM-003`: workers, falling objects, the supervisor's throws and
  the stage clock continue while Harry moves or waits. Strike
  timing matters before the sack passes his reach. `HH-002`,
  `HH-006`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| First street, opening barriers and arriving workers | Move right, jump where the ground is obstructed and close on the first yellow prop | Harry advances and the side view exposes the first shop-front group of boxes | Direct movement exposes local opportunities without stopping the clock | `HH-002` |
| A box obstructs the horizontal route | Strike an eligible crate from the near side | Props move and break; stocked pieces can expose a distinct pickup | An obstruction can be changed with a blow, and pickup is a separate operation | `HH-004` |
| Hammer ready and workers nearby | Use Down with Hammer | Ground impact produces a tremor; the flyer specifies temporary stun for eligible nearby enemies | Attack direction changes the effect and can reach beyond a direct body strike | `HH-003` |
| Acquired helmet, supervisor throwing sacks | Stay within the reach of a thrown sack and time the mallet strike | A return travels to the supervisor; around the last exchange Harry loses the helmet without falling out of play | Offence through the projectile is distinct from the single protection | `HH-005`, `HH-006` |
| Supervisor defeated, sacks still lie to the right | Let the result sequence complete | The bonus adds points from remaining time and Stage 2 starts without a separate token | Boss defeat is the stage terminal and the bonus is a settlement | `HH-006`, `HH-007` |

## Strategic and experiential structure

Closing for a hit gives the same mallet two jobs: remove an obstruction
and create room to advance past a waiting worker. The helmet makes an
incoming mistake survivable once. At the supervisor, distance opens a
different decision: wait for a sack to enter reach so it can be sent
back. Time spent on that setup reduces the bonus available on success.

## Replay and variation

- Fixed within the sampled first stage: the local street route, the
  supervisor and the result transition after defeat.
- Variable across the witnessed runs: attacks and jump timing, use
  of some props and pickups, time remaining at settlement.
- No result is claimed for an expired clock, different cabinet
  settings, later required props or other rounds.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161`, `ACT-1018` | move and jump, contact swing, directional hammer operation |
| System | `SYS-037`, `SYS-1029`, `SYS-2174`, `SYS-2217`, `SYS-2218`, `SYS-2219` | contact pickup, remaining time score, sack return, prop displacement, exposed contents, tremor |
| Constraint | `CON-941` | one absorbed knockout with helmet |
| Information | `INF-192`, `INF-453` | bounded forward view, score, lives and clock |
| Objective | `OBJ-329` | supervisor defeat and immediate stage settlement |
| Time | `TIM-003` | concurrent movement, hazards, projectile and clock |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `839` (`GAME-0001`–`GAME-0839`).
- Exact genome matches: none.
- Tied near matches: `GAME-0785` — Kid Icarus: Of Myths and Monsters (`5 / 18 = 0.277778`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0785` — Kid Icarus: Of Myths and Monsters | `ACT-008`, `ACT-161`, `INF-192`, `SYS-037`, `TIM-003`: move through the live local viewport, attack, and collect by contact. | Pit adjusts descent and aims arrows while collecting hearts and moving in and out of a side room. Harry uses a close mallet to move props or return the boss's sacks and settles the stage by defeating the supervisor. | Near, `0.277778` |

## Taxonomy impact

Reuse nine definitions and admit five for directional hammer commands,
movable and stocked props, the ground tremor, and consumable protection.
See [TAXONOMY_CHANGE_580](../../../research/taxonomy-changes/TAXONOMY_CHANGE_580.md).

## Adjacent systems and history

The flyer documents additional types of boots, power-ups, extra lives
and blocking. Later levels use other objects and hazards. Those rule
families are leads for future scoped work.

## Delta summary

Add the original arcade scope, its first-stage route and confirmation
of the boss-to-time-bonus transition, with bilingual presentations.

## New facts

- A hammer strike can move a street obstruction or open a stocked
  box for a separate pickup.
- A successful return of a thrown sack can damage the supervisor.
  Its defeat advances to the time bonus without a separate exit item.

## New genes

- `ACT-1018`, `SYS-2217`, `SYS-2218`, `SYS-2219` and `CON-941`.

## New combinations

- None. No registered verified combination is a proper subset.

## Taxonomy changes

- Five operational boundaries admitted. Earlier game genomes and
  canonical definitions are preserved.

## Negative results

- No personal cabinet input trace or confirmed ROM of either capture.
- No verified clock-expiry result, universal rebound eligibility,
  damage amount, or proof that only returned sacks harm the boss.
- No claim of parity with the console ports.

## Follow-up

Trace the helmet loss and resulting unprotected contact on known
original hardware, then test threat and time expiry precedence.
