---
game_id: GAME-0962
slug: tchia
game_title: "Tchia"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1116
    - ACT-1117
  system:
    - SYS-736
    - SYS-2409
  constraint: []
  information:
    - INF-179
  objective: []
  time:
    - TIM-003
---

# Game: Tchia — Enter a coconut, then release it as a projectile

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
At the Aëmoon campfire, aim the Soul-Jump at a coconut. The jump
moves control into the coconut. Soul-Throw then sends the coconut
along a separate flight path and puts Tchia back on the shore.

## Analysis scope

- Version / ruleset: full base PlayStation 5 release from March 21,
  2023, `PLAT-PLAYSTATION-5`. Chapter III, *Sailing to Ga Ngazo*.
  Standard finite Soul Meter ruleset and default DualSense mappings.
- Entry: after the audience request in Ga Ngazo, follow the objective
  to the beach campfire near Aëmoon. Start after the campfire
  interaction introduces Soul-Jump, before selecting a nearby coconut.
- Primary decision loop: use L1 to enter the slowed targeting view.
  Line up an eligible illuminated coconut to Tchia's right and
  confirm with R2. The jump relocates control to the coconut, whose
  ordinary movement is rolling. A short roll can change the launch
  position, but the lesson does not require a longer traversal.
  Aim from inside the object with L2, then commit Soul-Throw with R2.
  The object receives the throw and continues on its flight path.
  Tchia reappears at the release position, separate from the coconut.
- Exit: the throw satisfies the last prompted action. Stop at the
  story handoff back to the boat bound for Ija Nöj. The sail into
  Chapter IV comes from the scripted transition after the lesson.
  It is distinct from the coconut's physical flight.
- Included: eligible object cue, aimed transfer, prop-specific
  movement, finite possession reserve, ejection coupled with throw,
  live motion and the prompted completion handoff.
- Excluded: chapter I's scripted first use, animal-specific traversal,
  combat, chain re-possession, ordinary hand throws, refill and reserve
  upgrades, the infinite-meter setting and subsequent sailing controls.
- Direct-play status: no independent PS5 session. The platform release,
  early campfire location and lesson are corroborated by release-era
  sources. A PS5 recording shows the lesson opening; a separate launch-era
  capture shows the guided jump and throw.
  Exact patch parity, input timing and a depletion event in this
  particular lesson are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| TCH-001 | Awaceb's full base PS5 game, published by Kepler Interactive, launched March 21, 2023. | Confirmed | Direct | High | P1, P2 |
| TCH-002 | The playable Soul-Jump lesson is at the Aëmoon beach campfire in Chapter III. It uses a coconut beside Tchia and asks for a jump followed by a throw. | Confirmed | Corroborated | High | S1, S2, S3, S7 |
| TCH-003 | The aim mode slows the world, marks available targets and confirms a warp into a selected eligible host. Movement of the possessed coconut uses its rolling body. The finite meter drains during ordinary host control at a rate shaped by host and activity. | Confirmed | Corroborated | High | P3, P4, S4 |
| TCH-004 | Aim inside the prop with L2 and commit Soul-Throw with R2. The release ends control of the prop at the launch origin and restores Tchia while the prop flies separately. | Confirmed | Corroborated | High | P3, P4, S4, S5, S7 |
| TCH-005 | Completing the lesson advances the story sequence and the authored handoff to the boat toward Ija Nöj. | Confirmed | Corroborated | High | S1, S2, S3, S7 |
| TCH-006 | Ordinarily, emptying the Soul Meter ends possession. This is a general fallback rather than an observed outcome of the selected short throw. | Confirmed | Corroborated | Medium | P3, P4, S6 |

## Basic data

- Release / origin: Awaceb, published by Kepler Interactive.
- Platform: North American PS5 digital base product, PlayStation Store
  identifier UP2848-PPSA08244_00-TCHIA000000PS5US. Release-day ruleset
  scope is supported by official material and launch-era walkthroughs.
- Mechanical family: `FAM-007`, physics and object manipulation.
  A nearby world prop provides a new position and locomotion mode.
  The release gives that same prop a flight direction and separates
  its continuing motion from the resumed avatar.
- Primary sources:
  - **P1** [PlayStation Store](https://store.playstation.com/en-us/product/UP2848-PPSA08244_00-TCHIA000000PS5US/),
    full standard PS5 product and its publication date.
  - **P2** [Awaceb's PlayStation launch announcement](https://blog.playstation.com/2023/02/23/tchia-sets-sail-on-ps4-and-ps5-on-march-21-as-part-of-playstation-plus-extra-and-premium/),
    March 21, 2023, release and platform.
  - **P3** [Phil Crifo's Soul-Jumping explanation](https://blog.playstation.com/2021/12/09/how-soul-jumping-in-tchia-lets-you-play-as-anything/),
    design rationale and rules for eligible targets, coconut movement,
    meter costs and simultaneous object release and exit. The
    earlier projected release date is superseded by P1 and P2.
  - **P4** [PlayStation's launch-series traversal and Soul-Jumping overview](https://www.youtube.com/watch?v=10Q5Xy956fk)
    and [Awaceb's launch-era feature note](https://blog.playstation.com/?p=377276),
    post-selection controls and host-dependent meter costs.
- Secondary sources:
  - **S1** [Gamer Guides, Chapter III walkthrough](https://www.gamerguides.com/tchia/guide/walkthrough/main-story/chapter-iii-sailing-to-ga-ngazo),
    targeted coconut, required jump then throw, and boat handoff.
  - **S2** [SuperSoluce's Chapter III guide](https://www.supersoluce.com/soluce/tchia/chapitre-3-naviguer-vers-ga-ngazo?support=ps5),
    campfire trigger and first lesson on the PlayStation release.
  - **S3** [Siliconera's launch-day campfire guide](https://www.siliconera.com/HOW-TO-FIND-THE-CAMPFIRE-NEAR-AEMOON-IN-TCHIA/),
    physical location, Soul-Throw lesson and automated travel handoff.
  - **S4** [Prima's Soul-Jump controls](https://primagames.com/tips/how-to-soul-jump-tchia-answered)
    and [Soul-Throw controls](https://primagames.com/tips/tchia-how-to-soul-throw-objects),
    confirm activation buttons and meter display under the standard
    controller controls.
  - **S5** [PS5 recording of a Soul-Throw and separate re-entry](https://www.youtube.com/watch?v=68cR09DwE3g)
    corroborates that occupation ends when the throw is committed.
    Its re-entry is outside this unit.
  - **S6** [Tchia Wiki's Soul Meter rule](https://tchia.fandom.com/wiki/Soul-Meter)
    and [journal description of Soul-Throw](https://tchia.fandom.com/wiki/Soul-Throw),
    corroborate what ends occupation and where a throw separates the
    controlled bodies.
  - **S7** [GameGem's PS5 campfire route](https://www.youtube.com/watch?v=FGd8feoptxg&t=224s),
    scene and DualSense jump instruction. [Zoddronite's launch-era run](https://www.youtube.com/watch?v=l2DKa1mGpdU&t=2242s)
    shows both instruction panels, selection of a nearby coconut and
    the live aim, release, return and checked throw at 38:06–38:12.
    The recording does not name its exact platform and patch.
- Claim IDs: TCH-001–TCH-006.

## Mechanical decomposition

### Action Genes

- `ACT-008`: control local movement as the occupied coconut. This
  changes the launch spot by rolling along the beach. It is an
  available adjustment, not a separate required lesson check.
- `ACT-1116`: aim at the eligible coconut and enter that exact
  world object. Tchia's controls transfer to its physical position.
- `ACT-1117`: aim and launch the currently occupied coconut. Tchia
  exits on the spot and the coconut travels independently.
- Claim IDs: TCH-002–TCH-004.

### System Behaviour Genes

- `SYS-736`: the campfire lesson moves from the jump prompt to the
  throw prompt and settles once the instructed throw is credited.
- `SYS-2409`: the possession reserve ordinarily drains while
  steering the host. Host type and activity affect the cost.
  An empty reserve forces exit. The guided route ends by throwing.
- Claim IDs: TCH-002, TCH-003, TCH-005, TCH-006.

### Information Genes

- `INF-179`: the current field exposes the campfire and nearby
  usable prop. The jump targeting view highlights the available
  objects. The HUD exposes the remaining possession allowance.
- Claim IDs: TCH-002, TCH-003.

### Time Genes

- `TIM-003`: targeting slows the live scene while accepting aim
  input. Ordinary control resumes in the host, and occupied
  movement and resource drain run in real time.
- Claim IDs: TCH-003, TCH-004.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Rest interaction at Aëmoon beach and jump instruction visible | Enter Soul-Jump mode with L1 and aim at a nearby eligible coconut | Targeting slows the scene. The coconut can be highlighted before commitment | TCH-002, TCH-003 |
| Target cue identifies one selected coconut | Press R2 | Tchia warps into the selected prop. That prop becomes the controlled body | TCH-002, TCH-003 |
| Coconut occupied with reserve remaining | Optionally direct a short roll | The coconut moves along the surface, changing where a later throw starts | TCH-003 |
| Coconut is occupied and throw is available | Aim with L2 and press R2 | The coconut launches toward the aim and keeps flying. Tchia exits at the release location | TCH-004 |
| Required throw credited | Let the lesson's closeout play | The story returns Tchia to the boat toward Ija Nöj | TCH-002, TCH-005 |

## Strategic and experiential structure

The initial target fixes the new controlled position and movement
profile. Steering the prop can change the launch point at a cost to
the available interval. The target of the throw determines the
coconut's path, while Tchia's route ends at the release position.
This distinguishes gaining a short relocation from sending a loose
object farther ahead.

## Replay and variation

Use the Chapter III route to the campfire trigger. Start from the
default controls with the ordinary resource setting. The demonstrated
throw is made along the beach, facing a nearby table. The throw
objective changes to complete on release. The footage does not establish
an independent, required collision target. Unlimited
meter is a separate accessibility setting.

## Adjacent systems and history

Later throw-and-re-entry chains can carry Tchia farther, and other
hosts can cross terrain the coconut cannot. The early scripted Soul-Jump
in Chapter I is prior narrative evidence, whereas Chapter III supplies
the controllable lesson. This record does not claim one tutorial
implements every target type or a whole story playthrough.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-1116, ACT-1117 | Roll a host, warp into it or send it flying while exiting |
| System Behaviour | SYS-736, SYS-2409 | Progress the prompted lesson and sustain possession from a finite reserve |
| Information | INF-179 | Inspect eligible objects and the visible current state |
| Time | TIM-003 | Aim in a slowed live view and steer while time and cost advance |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `961` (`GAME-0001`–`GAME-0961`).
- Exact genome matches: none.
- Tied near matches: `GAME-0742` — Guardian Heroes (`3 / 10 = 0.300000`); `GAME-0743` — Still Wakes the Deep (`3 / 10 = 0.300000`); `GAME-0757` — Mina the Hollower (`3 / 10 = 0.300000`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Guardian Heroes (GAME-0742)](../g-l/guardian-heroes.md) | ACT-008, INF-179, TIM-003 | Both use visible live positions to steer the current actor. Han changes fighting lanes to alter sword reach and escape the encounter. Tchia changes the controlled prop and chooses its separate flight path on release. | Near, `0.300000`. |
| [Still Wakes the Deep (GAME-0743)](still-wakes-the-deep.md) | ACT-008, INF-179, TIM-003 | Both read the current terrain and move during live resolution. Caz stays with the beam and reacts to a slip before reaching stable ground. Tchia temporarily moves from within a selected world prop and parts from it on the throw. | Near, `0.300000`. |
| [Mina the Hollower (GAME-0757)](../m-r/mina-the-hollower.md) | ACT-008, INF-179, TIM-003 | Both change local movement options in a live field. Mina stays in her own body and burrows under a fence until she emerges. Tchia enters an existing object and regains ordinary movement by releasing it. | Near, `0.300000`. |

## Taxonomy impact

- Add `ACT-1116`, `ACT-1117` and `SYS-2409` and reuse four
  existing genes. See [Taxonomy Change 698](../../../research/taxonomy-changes/TAXONOMY_CHANGE_698.md).

## Negative results

- `ACT-052` switches among bodies that stay present under separate
  rules. Soul-Jump relocates the avatar into a world object and does
  not keep a standing avatar at the departure position.
- `ACT-729` traces from a currently occupied core to a different
  core. The lesson enters a nearby prop from the ordinary body.
- `SYS-1540` rides a host moved by ordinary world motion in order
  to reach other cores. The scoped coconut is directly steered
  and then launched while the avatar exits.
- `TIM-035` stops an authoritative rescue clock. The Soul-Jump
  view is a slowed live aiming mode.
- `SYS-368` uses a player body's special ability modifier. The
  scoped reserve sustains control in an external host instead.
- No combination is a proper subset of this signature.

## Delta summary

Move control into an available nearby prop. From inside it, choose
a launch direction. Throwing returns Tchia to ordinary control where
the prop was launched, while the prop's route continues independently.

## New facts

- [Confirmed | Corroborated | High] The coconut lesson teaches
  selection, occupation and release in the same local event
  (TCH-002–TCH-004).
- [Confirmed | Corroborated | High] The first throw advances the
  guided lesson into the story handoff to the boat (TCH-005).

## New genes

- [Observation | Corroborated | High] Occupy an aimed external host
  without keeping a standing avatar at the departure point.
- [Observation | Corroborated | High] Launch the occupied prop while
  the ordinary avatar reappears at the point of release.
- [Observation | Corroborated | High] Use a host-dependent reserve that
  drains during control and ends it on exhaustion.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_698` records
  three local boundaries and four reuses.

## New questions

- How does an ordinary prop's prior linear momentum affect the
  Soul-Throw trajectory after a moving release?
- Which re-entry sequences remain possible at the initial meter size?
