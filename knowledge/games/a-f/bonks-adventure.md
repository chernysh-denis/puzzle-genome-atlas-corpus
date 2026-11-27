---
game_id: GAME-0746
slug: bonks-adventure
game_title: "Bonk's Adventure"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-295
  system:
    - SYS-036
    - SYS-037
    - SYS-902
    - SYS-2055
  constraint: []
  information:
    - INF-192
  objective:
    - OBJ-164
  time:
    - TIM-003
---

# Game: Bonk's Adventure — turn a jump into a head-first attack in field 1-1

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The orange signs, terraced soil, creature positions and button labels are local
instance parameters.

## Analysis scope

- Version / ruleset: English North American TurboGrafx-16 commercial
  TurboChip (HuCard), released in 1990. The NEC booklet and both recordings'
  English 1990 title screens establish the regional ruleset. Cartridge pressing,
  recording hardware and physical button timing are unverified.
- Structured analysis target: `PLAT-TURBOGRAFX-16` with original physical
  release and field boundary in `knowledge/platforms/games.json`.
- Primary decision loop: read the next ledge and approaching creature, move
  and jump under live control, then choose a head-first drop or use repeated
  attack input to keep the jump moving through the air. Continue to the
  rightward boundary of the field.
- Entry and exit: start when Bonk becomes controllable by the 1-1 marker
  after starting a new game from the North American title screen. Stop at
  the first appearance of Bonk by the 1-2 marker after the screen transition.
- Included: directed horizontal movement and supported jumps, an optional
  airborne head-first attack and repeated rotation, local enemy interaction,
  bounded side view, optional contact pickups, visible meat-state change and
  the 1-2 arrival. Distinguish documented control rules from visible motions.
- Excluded: special flower and wall-climb rule inventory, exact inertia or
  rotation counts, score optimization and life-stock thresholds, every
  damage and power branch, hidden bonus fields, events inside 1-2, the first
  boss Huey, later ports, remakes, sequels and the Japanese PC Genjin release.
- Potential scoped modules: wall climbing, bonus-stage spin scoring and the
  first boss have separate preconditions and need their own traces.
- Direct-play status: no personal console or emulator session. Two attributed
  North American TurboGrafx-16 gameplay recordings were examined as muted
  background stills. Neither establishes device identity, Turbo switch setting
  or recorded controller presses. The input mapping comes from the NEC booklet.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| BONK-001 | The English 1990 North American edition is an NEC TurboChip release for TurboGrafx-16. Both witnesses show the English title, NEC and the 1990 date. Nintendo's later catalogue identifies this title separately from the subsequent download dates. | Observation | Corroborated | High | P1 pp. 1–3 and back cover; P2; W1 0:07–0:16; W2 0:04–0:12 |
| BONK-002 | Horizontal direction controls locomotion; Button I starts a jump and holding it permits a higher jump. The first field affords ordinary forward movement and individually navigated approaches to raised soil ledges as the viewport follows. | Observation | Corroborated | High | P1 pp. 2–3; W1 0:18–0:41; W2 0:30–0:58 |
| BONK-003 | After takeoff, Button II changes the jump into an aerial attack that can come down head first. The manual separately documents using repeated Button II taps for longer airborne travel. The recorded poses include upright, rotating and inverted states within live jumps. | Observation | Corroborated | High | P1 pp. 2–3; W1 0:39.8–0:41.7; W2 0:54.5–0:55.6 and 1:03.3–1:05.3 |
| BONK-004 | A contact near the green shelled creature at the first steps shows a flash, the creature leaving its walking contact state and a smiley appearing. Bonk continues on the ledges after the impact. The manual warns of a short vulnerability on a missed jumping head-butt, with no precise interval supplied. | Observation | Corroborated | High | P1 pp. 2–3; W1 0:40.0–0:42.0; W2 0:54.5–0:58.6 |
| BONK-005 | Nearby food and smiley pickups can be approached or left behind while the field stays active. A visible food pickup can disappear with immediate point feedback. A meat pickup changes the displayed avatar state, and the manual documents its temporary effect. | Observation | Corroborated | High | P1 pp. 3, 6–7; W1 0:33–0:37 and 1:17–1:32; W2 1:08–1:10 and 1:44–1:52 |
| BONK-006 | The final orange arrow stays in the old field as Bonk moves to the right and leaves the view. The screen fades and the 1-2 marker appears with playable Bonk in the new area. This route has no separate boss or all-enemy tally at that boundary. | Observation | Corroborated | High | W1 1:38–1:47; W2 2:04–2:14 |

## Basic data

- Release / origin: original North American Bonk's Adventure on NEC
  TurboGrafx-16, 1990. The regional manual and title screen credit
  Hudson Soft, Atlus and Red. NEC distributed the TurboChip edition.
- Mechanical families: FAM-007 for the changed aerial path and physical
  contact, FAM-010 for choosing the point of rotation in a live route
  with moving hazards.
- Official-source documents reviewed 2026-11-27:
  - **P1:** [NEC North American TurboChip instruction booklet](https://www.manualslib.com/manual/4320645/Nec-Bonk-S-Adventure.html)
    and [same booklet in a searchable scan](https://r.mprd.se/TurboGrafx-16/TG16-PCE/EXTRAS/Manuals/Bonk%27s%20Adventure%20%28U%29.pdf).
    The back cover prints NEC 1990 and the booklet marks Button I and
    Button II, special techniques, pickups and the distinction between
    the complete level and its individual fields.
  - **P2:** [Nintendo's Bonk's Adventure historical catalogue entry](https://www.nintendo.com/en-gb/Games/TurboGrafx/Bonk-s-Adventure--276467.html).
    Points to the original side-scrolling title with separate Wii and
    Wii U catalogue dates. The download releases are outside this scope.
- Attributed gameplay traces:
  - **W1:** [LongplayArchive, played by KAGE-008, NTSC TurboGrafx-16](https://www.youtube.com/watch?v=_oem44ZyqSE&t=17s).
    Shows the 1-1 opening, the ledge contact around 0:40, and the
    final arrow and 1-2 arrival around 1:44.
  - **W2:** [Retro Nick, TurboGrafx-16](https://www.youtube.com/watch?v=sXUACsUEe0s&t=31s).
    The English title screen identifies the release. The trace shows
    contact near the first steps at 0:55, rotation off the plateau and
    the first green field with the 1-2 sign at roughly 2:12.
- Claim IDs: BONK-001 to BONK-006.

## Mechanical decomposition

### Action Genes

- ACT-008: use horizontal direction to approach and Button I to leave
  support. Steer through and land on the terraced first field
  (BONK-002, BONK-006).
- ACT-295: with Bonk already airborne, use the declared attack input
  to enter the head-first sequence. The same button can be repeated
  during the jump to produce a different traversal outcome
  (BONK-003, BONK-004).

### System Behaviour Genes

- SYS-036: in the live field the supported jump develops into an
  airborne arc and returns Bonk to valid footing. The player can
  adjust the approach while the creature keeps moving
  (BONK-002 to BONK-004).
- SYS-037: eligible point pickups respond to direct overlap and
  disappear without interrupting the attempt (BONK-005).
- SYS-902: eligible meat changes the platform avatar's capability and
  visible state temporarily. The booklet describes restoration toward
  ordinary vulnerability. The traces do not establish exact duration
  or every damage-demotion branch (BONK-005, BONK-006).
- SYS-2055: after takeoff the attack input changes aerial posture and
  permits a head-first hit. Repeated input can sustain rotation and
  extend travel during that same jump, with missed contact carrying
  the documented brief vulnerability (BONK-003, BONK-004).

### Constraint Genes

None separately admitted. The body is bounded by live footing, posture and
contact. The observed route does not isolate a distinct timer, fixed step
allowance or exact attack-window threshold.

### Information Genes

- INF-192: the side view shows Bonk's posture, the current ground
  profile, the creature or optional items ahead and the end marker as
  they enter the visible slice (BONK-002 to BONK-006).

### Objective Genes

- OBJ-164: take the rightward field transition into 1-2 within the
  ongoing run. The marker supplies direction, and entering the new
  field establishes arrival independently of optional encounters or
  pickups (BONK-006).

### Time Genes

- TIM-003: movement, hazards, aerial posture and possible contact
  progress during the live jump and between inputs (BONK-002 to BONK-005).

## Reproducible transitions

| Before | Action | Local resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Bonk stands near the 1-1 marker on flat ground | Move right and jump from support toward the terraced ground | The view advances and the avatar rises before returning toward footing | A jump can be used for locomotion without an attack | BONK-002 |
| Bonk is already airborne at a ledge with a nearby green creature | Trigger the airborne attack at the approach | The active body changes posture and can contact head first. The successful trace shows the enemy's walking state interrupted and a smiley appearing | The attack is a choice made during a jump | BONK-003, BONK-004 |
| A jump still has room before the next landing | Repeat the airborne attack input | The manual describes longer lateral reach and time in the air during the same repeatedly rotated jump | Repetition changes travel without requiring another takeoff | BONK-003 |
| Optional food is visible while the route is still active | Move into the pickup | The contacted item is collected and traversal continues. Meat can separately start a visible temporary state | Pickup and arrival are separate events | BONK-005 |
| The final orange arrow is at the right of the old field | Continue moving right beyond the marker | After a fade, Bonk appears in the new field beside the 1-2 sign | The bounded objective settles at the successor arrival | BONK-006 |

## Strategic and experiential structure

Choose whether the next jump is simply to the ledge or becomes an attack.
A head-first approach can settle a local threat, while repeated rotation
lets the player use more of the same airtime for travel. The rightward
boundary remains the route objective even if pickups or enemies are left
behind.

## Replay and variation

The witnesses vary in how often they jump, how they pursue pickups and the
timing of the ledge approaches. Both show a successful encounter near the
first steps, optional capability change later in the field and the same
successor. The stills do not give a controlled distance or time delta for
identical jumps.

## Adjacent systems and history

Original [Sonic the Hedgehog](../s-z/sonic-the-hedgehog.md) includes a
jump-spin as an attack state and ongoing platforming. Here a separate
in-air command changes the purpose and posture of an already started jump.
Do not import Sonic's launch state, a passive Mario stomp or a later Bonk
release's control rules into the original TurboGrafx-16 field.

## Normalised genome

- Action: ACT-008, ACT-295.
- System Behaviour: SYS-036, SYS-037, SYS-902, SYS-2055.
- Constraint: none admitted.
- Information: INF-192.
- Objective: OBJ-164.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `745` (`GAME-0001`–`GAME-0745`).
- Exact genome matches: none.
- Tied near matches: `GAME-0692` — Klonoa 2: Lunatea's Veil (`5 / 13 = 0.384615`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Klonoa 2: Lunatea's Veil (GAME-0692)](../g-l/klonoa-2-lunateas-veil.md) | ACT-008, INF-192, SYS-036, SYS-037, TIM-003 | Both expose local ledges and pickups while the player guides a live jump. Klonoa captures and spends a Moo for extra lift to a bridge. Bonk changes the posture and reach of an existing jump through the attack input and continues through the rightward transition into 1-2. | Near, `0.384615`. |

## Taxonomy impact

Admit the live post-takeoff posture and repeated rotation rule separately
from the input, ordinary trajectory, collectible and temporary meat state.

## Negative results

- An ordinary takeoff is not itself the full head-first input sequence.
- Neither route demonstrates an exact spin distance increase or a
  measurement of the missed-attack vulnerability interval.
- The 1-2 arrival does not settle the whole first level or Huey's boss fight.

## Delta summary

Add the North American first marked playing field, from its opening sign
through ordinary and head-first jumps to the next marked arrival.

## New facts

- The documented airborne attack and repeated spinning share Button II
  but make different uses of the same existing jump.
- The right edge of the first field carries the running state to 1-2.

## New genes

SYS-2055.

## New combinations

None. The genome was checked against all 274 verified combinations.

## Taxonomy changes

[Taxonomy Change 491](../../../research/taxonomy-changes/TAXONOMY_CHANGE_491.md)
records the post-takeoff spin and head-first descent.

## Next recommended game

Continue Selection 065 with Monument Valley 3 on iOS.

## Why this game

The first field provides a short, reproducibly marked route where the
same airborne input alters both attacking posture and traversal reach.

## Review status

Reviewed 2026-11-27 for the original English North American TurboGrafx-16
first marked field. No personal launch, exact hardware audit or measured
airtime counterfactual.
