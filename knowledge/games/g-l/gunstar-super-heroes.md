---
game_id: GAME-0896
slug: gunstar-super-heroes
game_title: Gunstar Super Heroes
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-295
    - ACT-1056
  system:
    - SYS-036
    - SYS-2305
  constraint: []
  information:
    - INF-318
    - INF-771
  objective:
    - OBJ-329
  time:
    - TIM-003
---

# Game: Gunstar Super Heroes — Pinky Roader on Moon 1

Use the canonical [vocabulary, genome signature and comparison
rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary). Parameters describe
gene instances.

## Analysis scope

- Version / ruleset: original English North American commercial Game Boy
  Advance release, October 25, 2005. The Sega instruction booklet identifies
  the release as `AGB-BHGE-USA`.
- Structured analysis target: `PLAT-GAME-BOY-ADVANCE`. Red on Hard,
  Hunter’s Attack, final area of Moon 1 (Sky Road).
- Primary decision loop: read the walker’s foot placement, cross or
  leave the space under its chassis, and find a height and angle from
  which the selected weapon reaches the body. Monitor enemy health to
  check progress. Switching changes both the attack and the reserve
  available for its enhanced shot.
- Entry and exit: start at the chamber floor after the pyramid descent,
  when the boss receives its visible health reading. End as the
  extraction sequence displays Stage Clear after its defeat.
- Included: ordinary controls during the fight, movement and airborne
  approaches, selectable weapons, separate charge and its display,
  the boss’s real-time steps, health and automatic clear.
- Excluded: Bravoo Man on the summit, attacking debris in the shaft,
  vehicle sections, later bosses and rematches, story variations,
  Blue’s loadout as a separate analysis target and the Genesis original.
- Potential scoped modules: test the two characters’ first weapon
  slots within the same encounter, or study Moon 1’s Air Drift separately.
- Direct-play status: no independent Game Boy Advance session. The
  retail US booklet and contemporaneous guides are joined by muted frame
  review of an attributed North American Red Hard run and separate boss
  captures. The recording hardware, exact ROM revision, controller
  layout and the use of restore points in the selected fight are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| GSH-001 | The North American 2005 retail GBA rules provide Red and Blue and separate difficulty selection. The scoped encounter follows the first Moon’s pyramid descent and is separate from the surface fight against Bravoo Man. | Confirmed | Corroborated | High | P1 cover, pp. 6–7; W1 10:40–13:10; W3 03:30–03:43; S1–S3 |
| GSH-002 | In a normal action area, Red can steer, jump, aim a weapon and choose a directional slide or airborne kick. The walker repeatedly lifts and sets its feet. A side jump brings the body into Fire’s reach, while low shots in the separate Red trace leave the enemy reading unchanged momentarily. | Observation | Corroborated | High | P1 pp. 10–13; W1 13:10–13:32; W3 03:49–04:04; S2–S3 |
| GSH-003 | A shoulder press cycles one of three available weapons during the fight. Force, Fire and Chaser are Red’s distinct slots. Fire uses a short-range explosive shot; switching away does not consume or combine the weapons. | Confirmed | Corroborated | High | P1 pp. 8–13; W1 13:10–13:29; S1–S2 |
| GSH-004 | Eligible attacks against enemies build its own retained Supercharge reserve. Selection exposes that weapon’s icon and meter; a ready meter flashes, and a commanded Supercharge uses that weapon’s form. The booklet lists a charge pickup separately from normal fire. | Confirmed | Corroborated | High | P1 pp. 8–13, 15; W1 13:10–13:30; W2 04:06–04:30; S1–S2 |
| GSH-005 | The entry reading is 500 enemy health in the Red Hard capture. Damage changes the value, the score returns on defeat, and Yellow’s extraction and Stage Clear follow. The green-star charge item is a distinct reward, independent of the clear condition. | Observation | Corroborated | High | P1 pp. 8–9, 15–16; W1 13:10–13:55; W2 04:01–04:30; W3 03:43–04:23; S2–S3 |

## Basic data

- Developer: Treasure. North American publisher: Sega of America.
- Analysis target: `PLAT-GAME-BOY-ADVANCE`, North American booklet code
  `AGB-BHGE-USA`.
- Mechanical family: `FAM-010`, real-time system pressure. Foot presses
  and height changes continue while the player steers and chooses a weapon.
- Primary source checked December 7, 2026:
  - **P1:** [Sega’s original US printed instruction booklet](https://archive.org/download/NintendoGameBoyAdvanceManuals/Gunstar%20Super%20Heroes%20%28USA%29.pdf).
    The cover identifies the edition. Printed pages 6–9 cover character,
    difficulty and status display. Pages 10–13 describe normal action
    controls, shoulder-button weapon selection and the independent
    Supercharge gauges. Pages 15–16 distinguish the charge item and the
    stage result. The Normal A controls supply a documented example.
- Main witnesses:
  - **W1:** [Tsunao’s North American Red Hard longplay](https://www.youtube.com/watch?v=HUQsmqa9TII&t=790s).
    Around 13:10 the chamber shows 500 enemy health. The player changes
    the highlighted weapon, and the corresponding reserve changes.
    Around 13:26 Red is alongside the walker body, while nearby
    ground-level hazards remain visible. The enemy reading is 303
    before it returns to the score. Around 13:43 the extraction is
    visible; the Moon 1 result follows. The channel discloses that it
    often uses restore points, without identifying one in this local fight.
  - **W2:** [Riptide’s Blue boss recording, Pinky Roader on Hard](https://www.youtube.com/watch?v=W3CygpcfiJk&t=235s).
    Around 04:07 the selected short-range Fire has a short meter.
    By 04:13 the blue Lightning icon and a full meter are visible, and
    around 04:19 a body hit reduces enemy health. A distinct green-star
    item appears after defeat. This is corroboration for the shared
    weapon and charge rules, with Blue’s first slot outside the signature.
  - **W3:** [Separate English Red boss capture](https://www.youtube.com/watch?v=joHkgkaYn0A&t=212s).
    The prior surface fight ends before the descent. At 03:43 the
    chamber displays the starting enemy value of 500. Around
    03:49–03:56 Red runs below the raised chassis while the feet
    alternate. A side jump and orange impacts around 03:59–04:03
    accompany reductions to 466 and 227. The walker discolours on
    defeat and the extraction follows. The capture does not document
    its exact setup or difficulty.
- Corroborating sources:
  - **S1:** [Greg Mueller’s October 2005 GameSpot review](https://www.gamespot.com/reviews/gunstar-super-heroes-review/1900-6136554/).
    Identifies Force, Fire and Chaser, their different ranges, the
    live slot change and the selected weapon’s different enhanced shot.
  - **S2:** [Spatvark’s commercial GBA walkthrough](https://gamefaqs.gamespot.com/gba/927525-gunstar-super-heroes/faqs/39601),
    Moon 1, Hunter’s Attack. Identifies the separate boss, movement
    under a lifted foot, attacks around the cockpit and the charge
    reward after the walker falls.
  - **S3:** [Ziggle’s November 2005 route and Hard Red script](https://gamefaqs.gamespot.com/gba/927525-gunstar-super-heroes/faqs/39548).
    Corroborates the route from descent to the 500-health fight,
    taking attacks to the body from the side and the subsequent clear.
- Claim IDs: GSH-001–GSH-005.

## Mechanical decomposition

### Action Genes

- ACT-008: steer the runner across the chamber floor under the lifted
  foot or onto the nearer side of the walker (GSH-002).
- ACT-161: aim the selected firearm at the reachable chassis. Use the
  short-range Fire at a height and distance it can reach (GSH-002, GSH-003).
- ACT-295: use a directly entered sliding strike or directional kick
  as alternate approaches to the chamber’s contact windows (GSH-002).
- ACT-1056: press L during live action to step to the next weapon slot.
  The other two remain available for later selection (GSH-003, GSH-004).

### System Behaviour Genes

- SYS-036: the jump changes height while the player steers, and the
  runner returns to the floor unless movement finds another support.
  The chassis moves on its separate stepping cycle (GSH-002).
- SYS-2305: each weapon keeps its own combat-earned Supercharge.
  Ordinary fire remains available below readiness. An enhanced shot
  draws on the selected gauge; picking another weapon exposes its own
  reserve. The manual documents retention across areas (GSH-003, GSH-004).

### Constraint Genes

None isolated in this scope.

### Information Genes

- INF-318: the enemy health readout exposes the loss of vitality
  while the walker is active and gives way to score on defeat (GSH-005).
- INF-771: one highlighted weapon and its gauge show the active
  reserve. Its flash announces readiness for that one enhanced
  attack; the other slots retain their own amounts (GSH-003, GSH-004).

### Objective Genes

- OBJ-329: defeat Pinky Roader to initiate the scripted extraction and
  Stage Clear. The dropped charge item is not an exit key (GSH-005).

### Time Genes

- TIM-003: foot lift, travel and landing advance while steering and
  attacking remain available. The current path under the hull closes
  when the foot comes down, independent of slot selection (GSH-002, GSH-003).

## Reproducible transitions

| Before | Action | Resolved state | Evidence |
| --- | --- | --- | --- |
| The chamber shows the walker and 500 enemy health | Move while reading the nearest foot’s lift and descent | The runner reaches the edge or passes underneath during a usable gap | GSH-001, GSH-002, GSH-005 |
| The runner is low near the feet with Fire selected | Jump toward the chassis from the side and aim at close range | A visible orange impact at body height lowers the enemy reading | GSH-002, GSH-003, GSH-005 |
| The selected weapon has a partial charge | Cycle to the other slot during the fight | The highlight and gauge switch to that slot’s own amount; the former charge is retained | GSH-003, GSH-004 |
| One gauge reaches readiness | Command that slot’s Supercharge | The enhanced attack follows that weapon’s behaviour and draws on its reserve | GSH-004 |
| Pinky Roader has remaining health | Deal the remaining damage | The walker enters defeat, the score reappears and the scripted extraction clears Moon 1 | GSH-005 |

## Strategic and experiential structure

A short-range weapon can inflict damage once Red reaches the body’s
height, even when standing below the same body has been ineffective.
Movement is useful both to avoid a descending foot and to create
a firing angle. Weapon selection changes that angle’s practical reach
and determines which reserve can fund an enhanced attack.

## Replay and variation

The written routes describe a slide under a lifted foot, a jump toward the
body, or an uppercut as alternative inputs. The selected recordings show
different lines and speeds. Read the HUD to distinguish a slot change
from earning or spending charge. The comparison recordings do not
establish identical damage per hit, difficulty parity or a complete
collision map.

## Adjacent systems and history

The [Genesis Gunstar Heroes](gunstar-heroes.md) retains two channels
and can fire them together. This GBA sequel brings three already
available slots and gives each its own enhanced shot. [Alien Soldier](../a-f/alien-soldier.md)
pauses the avatar’s attacks and movement inside its selector and governs
ordinary fire through finite, passively recovering Force Energy.
The scoped GBA fight cycles straight to the next slot while active and
uses its reserve for enhanced fire.

## Normalised genome

- Action: ACT-008, ACT-161, ACT-295, ACT-1056.
- System Behaviour: SYS-036, SYS-2305.
- Constraint: none.
- Information: INF-318, INF-771.
- Objective: OBJ-329.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `895` (`GAME-0001`–`GAME-0895`).
- Exact genome matches: none.
- Tied near matches: `GAME-0755` — The Messenger (`4 / 14 = 0.285714`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [The Messenger (GAME-0755)](../s-z/the-messenger.md) | ACT-008, ACT-295, SYS-036, TIM-003 | Both combine live steering, airborne movement and committed attacks. The Messenger pays attention to support, crossing gaps and renewing a cloudstep. Here a moving guardian opens brief passes and the selected firearm brings its own range and charged attack. | Near, `0.285714`. |

## Taxonomy impact

Seven genes reused and three added. The new genes separate the
input that cycles presets, the reserve retained by each preset, and
the display of the selected reserve. The signature uses the existing
real-time movement and encounter-clear genes.

## Negative results

- Switching does not produce a hybrid weapon or spend ammunition.
- The Supercharge reserve does not determine whether ordinary shots
  are available.
- A visible explosion below the walker is insufficient evidence of
  damage. The enemy number or defeat state corroborates progress.
- The optional green charge reward is distinct from the story gem and
  the stage-clear condition.
- The captures do not establish exact frame windows, charge yields,
  the full hitbox map or an invulnerable position.

## Delta summary

Read a walking guardian’s footing, use jumps or slides to find the
body, and choose a weapon for the available firing distance and charge.

## New facts

The shoulder control selects one of three retained weapons without
opening a blocking selector. The display shows the charge of that
weapon only. A nearby explosion must coincide with a change in
enemy state to establish damage.

## New genes

- ACT-1056 — Cycle preset weapons directly during live control.
- SYS-2305 — Retain a separate combat-earned enhanced attack reserve for each weapon.
- INF-771 — Show the active weapon’s separate charge and readiness.

## New combinations

None. The corpus scan found no supported proper subset.

## Taxonomy changes

[Taxonomy Change 634](../../../research/taxonomy-changes/TAXONOMY_CHANGE_634.md)
records the boundaries of the three additions and the reused rules.

## Follow-up

Compare Red’s Force and Blue’s Lightning from equivalent starts in
the same chamber, with difficulty and both starting reserves documented.

## Next recommended game

`GAME-0897` — Pilgrims, full commercial iPhone App Store edition.
