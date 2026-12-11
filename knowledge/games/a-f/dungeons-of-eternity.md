---
game_id: GAME-0990
slug: dungeons-of-eternity
game_title: Dungeons of Eternity
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1135
  system:
    - SYS-2442
  constraint:
    - CON-990
  information:
    - INF-831
  objective: []
  time:
    - TIM-003
---

# Game: Dungeons of Eternity — A held blade meets an approaching skeleton

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
At an arch beside a statue, a solo player turns with a sword already in
hand. The approaching skeleton remains active until the blade crosses
into contact. The skeleton then falls apart and disappears.

## Analysis scope

- Version / ruleset: full Meta Quest release of October 5, 2023,
  `PLAT-META-QUEST`. The solo Quest 3 capture identifies its build as
  1.0.2999 RELEASE. This is a maintenance build after commercial launch.
- Entry: the player has a held sword at the statue-room arch and an armed
  skeleton is approaching from the recessed space beyond.
- Primary decision loop: reposition with the readied weapon, let the
  enemy approach within reach, move the blade across its path, and
  read contact and the resulting enemy state.
- Exit: the armed skeleton has broken apart and its fallen remains
  dissolve. A separate enemy later enters play.
- Included: ready held blade, local movement and live approach, tracked
  strike, reachable contact and the defeated enemy’s visible transition.
- Excluded: earlier bow fighting, the separate pale enemy, full room
  clearance, co-op effects, weapon inventories, quantitative damage
  or speed rules, locomotion options and later editions.
- Direct-play status: no direct play. The analysis uses a frame review
  of recorded solo commercial Quest 3 play corroborated by contemporary
  reporting and the publisher. The capture does not show the exact
  physical grip input or the tracked controller outside the game.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| DOE-001 | Othergate released the game commercially on Meta Quest on October 5, 2023. The solo retail capture displays build 1.0.2999 RELEASE. | Confirmed | Corroborated | High | P1–P3, R1 |
| DOE-002 | The hand-held melee weapon follows the tracked controller. The sword is in the foreground before the selected enemy comes within reach. | Observation | Corroborated | High | P2, R1, S1–S3 |
| DOE-003 | The armed skeleton advances toward the opening while the player moves and draws the held sword across the available space. The contact effect appears when the blade reaches the skeleton. | Observation | Direct | High | R1 |
| DOE-004 | After the contact the skeleton ceases its approach. Its bones and gear separate, fall and dissolve, leaving a different incoming enemy outside this comparison. | Observation | Direct | High | R1 |
| DOE-005 | A short bright outline identifies the hit. The subsequent loss of the assembled, active skeleton is separate evidence of defeat. | Observation | Corroborated | High | R1, S1 |

## Basic data

- Release / origin: Othergate developed and published the standalone
  Quest dungeon crawler. The commercial initial release supports solo
  play and co-op. This case is one solo melee exchange.
- Mechanical family: `FAM-007`, physics and object manipulation. The
  carried weapon’s hand-driven path determines its encounter contact.
- Primary sources:
  - **P1** [Meta Horizon Store](https://www.meta.com/en-gb/experiences/dungeons-of-eternity/6341779295861881/).
    Product identity, developer, platform and full release.
  - **P2** [Othergate launch notice, October 5, 2023](https://www.gamespress.com/uk-UA/Embark-on-an-Endless-Adventure-in-Dungeons-of-Eternity-Now-Available-o).
    Describes motion-based sword fighting, physics and solo availability.
  - **P3** [Othergate updates](https://www.othergate.com/updates) and the
    [October build announcement](https://www.reddit.com/r/DungeonsOfEternityVR/comments/173pg8e).
    Identify maintenance build 1.0.2999 after initial launch.
- Recorded play:
  - **R1** [GNQ Gaming, first solo Quest 3 run](https://www.youtube.com/watch?v=vlp6XAlRaUI&t=42s),
    October 21, 2023. At 0:42 the title scene shows the build string.
    At [8:45–8:48](https://www.youtube.com/watch?v=vlp6XAlRaUI&t=525s),
    use the arch and statue plinth as landmarks. The sword is visible
    around 8:46.55 and the armed skeleton walks through the arch.
    Around 8:48.65–8:48.85 the blade sweeps across the foreground and the
    enemy lights at contact. At 8:49–8:51 its equipment and separated
    bones fall and the remains dissolve. The dark weapon on the
    right falls with the skeleton, which distinguishes it from the
    player’s held sword.
- Supporting sources:
  - **S1** [Use a Potion, Quest 2 review, October 6, 2023](https://www.useapotion.com/2023/10/dungeons-of-eternity-quest-2-review/).
    Describes physical sword swings and visible enemy reaction.
  - **S2** [UploadVR, Quest 3 review, October 20, 2023](https://www.uploadvr.com/dungeons-of-eternity-review/).
    Describes holding weapons and an optional holster interaction.
  - **S3** [Zona the Gamers, Quest 2 review, October 5, 2023](https://zonathegamers.com/dungeons-of-eternity-analisis-para-meta-quest-2/).
    Distinguishes a moving strike from stationary contact qualitatively.

## Mechanical decomposition

### Action genes

- `ACT-008`: move the player’s position at the opening before the swing.
- `ACT-1135`: drive the already equipped sword through a continuous
  path with the controlling hand. The move is the tracked swing.

### System behaviour genes

- `SYS-2442`: defeating the skeleton ends its attack and replaces the
  assembled hostile with falling parts that disappear after a short time.

### Constraint genes

- `CON-990`: the held blade must reach the hostile through its swing.
  A sword already in hand does not itself resolve an attack.

### Information genes

- `INF-831`: local outline and the later fall of the body communicate
  contact and defeat separately. The capture provides no damage number
  for this exchange.

### Time genes

- `TIM-003`: the skeleton closes distance in real time as the player
  moves and brings the blade across. Draw speed and reaction windows
  were not measured.

## Reproducible transitions

| Before | Action | Observed resolution | What it establishes | Claim |
| --- | --- | --- | --- | --- |
| The camera turns near the statue and the sword is already held | Move near the arch and watch the opening | The armed skeleton advances through the recess toward the player | Readiness, movement and enemy approach coexist before contact | DOE-002, DOE-003 |
| The armed skeleton is near the arch | Move the blade across its path | A short highlight appears on the enemy at contact | Reachable swept motion, rather than readiness alone, produces the observed hit | DOE-003, DOE-005 |
| The skeleton has just reacted to contact | Observe the body over the next seconds | Bones and gear separate, fall and dissolve | The active threat has ended and the room can present a different enemy | DOE-004, DOE-005 |

## Strategic and experiential structure

- The skeleton moves while the ready weapon is still being positioned.
  Space at the opening determines when the held blade can meet it.
- The short contact cue and the defeated body provide distinct evidence
  for what happened to this one target.
- A local defeat leaves further threats possible in the same room.

## Replay and variation

- Review R1 from 8:45 with the sword, the plinth and the arch in frame.
  Advance through contact and continue until the falling remains dissolve.
- A controlled replay could vary sword starting angle or distance with
  the same enemy. The present footage does not measure thresholds or
  establish which such variations succeed.

## Adjacent systems and history

- Launch play also includes ranged and co-op combat. The capture’s
  earlier bow sequence and the later enemy are outside this signature.
- The headset view establishes the weapon is ready. It does not establish
  which physical grip control or holster setting was used to ready it.
  An explicit draw/holster gene was therefore not assigned.

## Normalised genome

| Type | Active gene IDs | Scope |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-1135` | Reposition and swing the held sword through tracked motion |
| System behaviour | `SYS-2442` | Defeated skeleton changes into transient falling remains |
| Constraint | `CON-990` | The moving held blade needs reachable contact |
| Information | `INF-831` | Local contact and body cues distinguish hit from defeat |
| Objective | none | The scope ends with one local enemy outcome |
| Time | `TIM-003` | The approach and blade movement take place in real time |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `989` (`GAME-0001`–`GAME-0989`).
- Exact genome matches: none.
- Tied near matches: `GAME-0391` — Uncharted 2: Among Thieves (`2 / 9 = 0.222222`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0391` Uncharted 2: Among Thieves | `ACT-008`, `TIM-003` | Both scenes let the player reposition while the game progresses. Uncharted 2’s train-car escape continues through moving support and staged danger. Dungeons of Eternity uses the held blade’s tracked path and resolves the enemy locally. | Near, `0.222222`. |

- New genes: `ACT-1135`, `SYS-2442`, `CON-990`, `INF-831`.
- Classification result: `New gene`.
- Evidence and reasoning: wielded motion, eligible contact, enemy state
  change and the cues that expose it are distinct.

### Preserved research notes

- New genes: `ACT-1135`, `SYS-2442`, `CON-990`, `INF-831`.
- Classification result: `New gene`.
- Evidence and reasoning: wielded motion, eligible contact, enemy state
  change and the cues that expose it are distinct.

## Taxonomy impact

- Registry changes: four Active genes and two reused genes.
- Taxonomy-change record: [Taxonomy Change 726](../../../research/taxonomy-changes/TAXONOMY_CHANGE_726.md).
- Candidate terms: tracked blade path, swept contact, transient remains
  and contact versus defeat cue.

## Negative results

- A blade in hand and an approaching target precede the observed strike.
- Bright contact alone does not establish defeat. The subsequent
  disappearance of this active enemy is visible.
- No verified combination is a proper subset of the scoped genome.

## Delta summary

Scope: follow an already held sword during one Quest 3 solo exchange,
from live approach through the dissolution of the defeated skeleton.

## New facts

- [Observation | Corroborated | High] The tracked blade registers the
  observed hit near the arch, followed by a distinct defeated-body state.
  DOE-002–DOE-005.

## New genes

- [Observation | Corroborated | High] `ACT-1135`, `SYS-2442`, `CON-990`, `INF-831`.

## New combinations

- [Observation | Direct | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_726`.

## New questions

- How does an otherwise comparable nonterminal contact read before the
  skeleton resumes attacking?

## Next recommended game

- [Hypothesis | Limited | Medium] *Ring of Red*, North American PlayStation 2.
- Optimisation criterion: one tactical move through the resulting live
  aiming exchange.
- Expected information gain: separate map position, battle initiation
  and real-time attack commitment.
