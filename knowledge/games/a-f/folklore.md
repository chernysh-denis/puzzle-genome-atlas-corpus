---
game_id: GAME-0868
slug: folklore
game_title: Folklore
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-1042
    - ACT-1043
  system:
    - SYS-1365
    - SYS-2267
    - SYS-2268
  constraint:
    - CON-269
  information:
    - INF-752
  objective: []
  time: []
---

# Game: Folklore — pull two ready Ids in one capture

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Folk species, controller labels and the observed multiplier are parameters.

## Analysis scope

- Version / ruleset: English North American PlayStation 3 launch release,
  retail disc BCUS-98147, announced October 9, 2007. The English commercial
  capture witnesses the gameplay packet. Its disc region and installed
  revision are not independently established.
- Structured target: `PLAT-PLAYSTATION-3`. Ellen's single-player prologue
  in the Faery Realm, the first narrow path in W1 where two ordinary
  enemies are separately prepared and taken in one pull. Begin after
  Scarecrow's scripted gift of the first two powers, with ordinary control
  and the starter attacks already assigned.
- Primary decision loop: position Ellen, invoke a Folk assigned to a face
  button and allow the attack reserve to recover between uses. Weaken each
  enemy to expose its eligible pink-red Id. Face both, hold R1 to make
  both capture links, then pull the SIXAXIS controller to absorb the Ids
  together. Read the experience award and resume movement.
- Positive terminal: the two linked Ids leave their bodies together and
  the HUD displays an experience multiplier of 1.2. The opening scripted
  gift and the combat capture are two different ways Ids enter Ellen's cloak.
- Excluded: earlier dialogue selection, remapping of powers, unobserved
  exact capture geometry and cost or time constants, repeat-spawn schedules,
  later karma unlocks, death and retry, other sorts of motion-based
  extraction, bosses, Keats, downloadable content and later chapters.
- Direct-play status: no personal PS3 session. Muted frame samples from
  the published English prologue document the combat state and reward.
  Sony describes motion capture and power reuse. Controller signals,
  edition parity, the single-pull tolerance and late-capture behavior
  were not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| FLK-001 | Sony released the North American PS3 edition in October 2007. It supports motion extraction and subsequent use of a Folk's attack. | Confirmed | Corroborated | High | P1, C1. |
| FLK-002 | The prologue gives Ellen two mapped starter powers through the cloak scene. Live invocation uses a mapped attack and briefly reduces a shared reserve that then refills. | Observation | Corroborated | High | W1 21:25–22:46 and 22:55–23:04. R1, R2. |
| FLK-003 | The starting attack can expose a blue/cyan Id during the damage transition. A distinct pink-red appearance is the ordinary capture cue. Two eligible cues coexist before the pull. | Observation | Corroborated | High | W1 22:56–23:03 and W1 description. R3. |
| FLK-004 | Holding R1 links eligible visible Ids in front. A distinct motion input pulls the currently attached group. W1 shows two links contracting to Ellen. | Observation | Corroborated | High | P1, W1 23:03–23:06 and recording description, R1. |
| FLK-005 | This two-Id pull is credited jointly and displays `Exp ×1.2`. That observed quantity does not establish the full bonus table or leveling rule. | Observation | Direct | High | W1 23:06–23:09. R4 corroborates a joint bonus without the multiplier. |

## Basic data

- Game Republic's single-player fantasy game for PlayStation 3. Sony issued
  the North American retail edition. `FAM-010` covers the witnessed
  real-time pressure from hostile motion, spending and recovering the
  attack reserve, and preparing both Ids before making one capture.
- P1: [Sony's October 2007 retail announcement](https://sony.mediaroom.com/2007-10-09-Folklore-Delivers-the-Perfect-Blend-of-Mystery-and-Adventure-on-PLAYSTATION-3-PS3)
  documents the release, SIXAXIS pulling and subsequent use of unique attacks.
- C1: [North American disc catalogue](https://www.gametdb.com/PS3/BCUS98147)
  identifies the target as BCUS-98147.
- W1: [Recorded English Ellen prologue](https://www.youtube.com/watch?v=XbCJ8UdKBPM).
  Frame sampling covered the cloak scene, approaching enemies, separate
  preparation, two pink-red Ids, two simultaneous links and the award.
  The author's description separately provides the facing, camera and R1
  instructions. The visible Id colors depend on the capture and display.
- R1: [GameSpot's contemporary hands-on](https://www.gamespot.com/articles/folklore-hands-on/1100-6170898/)
  describes the mapped face-button powers and held R1 plus motion pull.
  It is preview support for controls. W1 supplies the commercial outcome.
- R2: [Independent play account](https://leftbrainrighttrigger.wordpress.com/2014/02/10/folklore/)
  attributes the bar below health to the shared rechargeable magic-consumption
  reserve. The observed decrease and refill independently distinguish
  reserve change from the health line.
- R3: [Retail review of the absorption controls](https://www.gamerstemple.com/vg/games34/003689/003689r02.asp)
  distinguishes the initial blue appearance from the later red capture cue.
- R4: [Contemporary preliminary hands-on](https://www.psu.com/news/folklore-hands-on/)
  describes the bonus for multi-Id extraction in the Japanese demo.
  The English prologue supplies the local award and value.

## Mechanical decomposition

### Action Genes

- `ACT-1042` — Invoke a previously captured creature's assigned attack
  from the current repertoire. The creature's attack resolves while Ellen
  remains the controlled character. The introductory story has prepared
  the initial assignments. FLK-001–FLK-002.
- `ACT-1043` — Hold the capture input to attach the qualified Ids, then
  make one controller pull with the group attached. The first input
  defines the subset and the second commits it. FLK-004.

### System Behaviour Genes

- `SYS-1365` — Paying for a Folk attack reduces the shared blue reserve.
  Unspent running time restores it separately from health. FLK-002.
- `SYS-2267` — Damage prepares each ordinary enemy independently. The
  prepared enemy exposes a capturable Id; hitting it and extracting
  the Id are separate events. FLK-003–FLK-004.
- `SYS-2268` — A pull resolves the attached Ids as a group. W1 shows two
  taken together and the bonus readout after the pull. FLK-004–FLK-005.

### Constraint Genes

- `CON-269` — An invocation depends on its current assignment and usable
  reserve. Capture is a different action with a compatible, ready Id and
  local target eligibility. The exact angles, thresholds and time constants
  remain outside the measured scope. FLK-002–FLK-004.

### Information Genes

- `INF-752` — The emerging Id and capture-ready Id are visually distinct.
  Lines show attachment and the experience display follows settlement.
  The color is a readiness cue, while the lines mark the current selection.
  FLK-003–FLK-005.

### Objective and Time Genes

- No separately mandated two-Id objective or clock is assigned. The
  observed bonus drives the local tradeoff. Refilling the reserve remains
  part of the cast behavior.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| The scripted gift has installed two starting powers | Return to live movement below the cloak scene | Two slots display usable Folk icons. The protagonist and enemies remain distinct. | FLK-002 |
| Ellen approaches two active enemies on the path | Invoke a mapped attack against each | In W1 the blue resource falls during use and refills. Early blue/cyan flashes give way to pink-red Ids over each target. | FLK-002, FLK-003 |
| Two pink-red Ids remain in the same forward view | Hold R1 to attach the qualified pair | W1 shows two luminous lines leading from Ellen to distinct Ids. Damage alone has not credited the group award. | FLK-003, FLK-004 |
| Both lines are attached | Make the SIXAXIS pull | The lines contract toward the cloak. W1 shows the characters settle and the joint experience readout appears. | FLK-004, FLK-005 |
| The pull has settled | Read the experience award and return to moving | W1 displays the multiplier 1.2. It does not establish multi-Id payouts for any other group size. | FLK-005 |

## Strategic and experiential structure

Separate preparation creates a choice about when to stop attacking and
select the exposed targets. One may take an individual opportunity or
spend more attack reserve and reposition to combine eligible Ids. The
capture cue distinguishes an enemy damaged by a summon from one ready to
select. The number of visible tethers explains which Ids participate in
the next pull. This encounter rewards grouping, but no bonus schedule
beyond the witnessed pair was inferred.

## Replay and variation

On an identified North American disc, replay from the scripted cloak scene.
At the narrow path, compare taking the first ready Id immediately with
attaching both before one pull. W1 supplies the latter route and also
shows isolated early summons. A matched single-target payout, empirical
release tolerance and retries remain open tests.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-1042`, `ACT-1043` | Mapped Folk and maintained-selection motion pull |
| System Behaviour | `SYS-1365`, `SYS-2267`, `SYS-2268` | Shared reserve, individual vulnerability and joint credit |
| Constraint | `CON-269` | Assignment, reserve and eligible target |
| Information | `INF-752` | Color, tethers and settled award |
| Objective | None | No compulsory bonus target |
| Time | None | No separate timed rule admitted |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `867` (`GAME-0001`–`GAME-0867`).
- Exact genome matches: none.
- Tied near matches: `GAME-0425` — Black & White (`1 / 15 = 0.066667`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0425` — Black & White | `CON-269` | Both gate abilities by their usable state and the applicable target. Black & White combines a miracle reserve and valid targets in the village task. Folklore first uses a mapped attack, then gathers separately exposed Ids into a joint motion pull during live combat. | Near, `0.066667` |

## Taxonomy impact

Reuse the capped reserve and ability predicate. Separate temporary
creature invocation, the player-controlled hold and pull, individual Id
exposure, grouped settlement and its information feedback. See
[Taxonomy Change 607](../../../research/taxonomy-changes/TAXONOMY_CHANGE_607.md).
No existing signatures or definitions change.

## Adjacent systems and history

The starting cloak scene grants powers by story progression, while live
capture requires preparing and selecting current enemies. Later enemies
may ask for different motion patterns. The record does not generalise one
ordinary pull to every Folk or include progression unlocked by repeated
capture.

## Delta summary

Two ordinary enemies can be weakened individually and taken together with
one prepared motion input. The joint experience readout establishes a
different reward boundary from the individual hits.

## New facts

- FLK-002 separates Folk invocation from reserve recovery and health.
- FLK-003–FLK-004 separate vulnerability, attachment and extraction.
- FLK-005 records the witnessed joint credit.

## New genes

- `ACT-1042`, `ACT-1043`, `SYS-2267`, `SYS-2268` and `INF-752`.

## New combinations

- None. The scan found no verified proper subset.

## Taxonomy changes

- Five additions and two reuses. See
  [Taxonomy Change 607](../../../research/taxonomy-changes/TAXONOMY_CHANGE_607.md).

## Negative results

- No independent controller trace or exact footage disc identity.
- No inferred bonus table, hard capture angle or general motion rule.

## Follow-up

Compare the same two enemies taken separately and together on the target
disc. Isolate the bonus multiplier from any per-species base experience.

## Next recommended game

- [Cobalt Core](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_080.md)
  changes the decision boundary to card-directed ship movement and a forecast
  attack. Its Nintendo Switch commercial scope must be verified in that unit.
