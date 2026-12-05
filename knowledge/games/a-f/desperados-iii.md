---
game_id: GAME-0850
slug: desperados-iii
game_title: "Desperados III"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1030
  system:
    - SYS-2241
  constraint:
    - CON-951
  information:
    - INF-372
    - INF-738
  objective:
    - OBJ-414
  time:
    - TIM-003
    - TIM-054
---

# Game: Desperados III

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: commercial English Xbox One base game,
  released June 16, 2020. Scope the launch-period campaign with
  pausing in Showdown Mode. The contemporary Xbox One press
  recording predates the store release by one day. Its build
  hash and any differences from retail are unverified. The
  publisher and independent playthrough corroborate the lesson rules.
- Structured target: PLAT-XBOX-ONE, solo main campaign, first
  Dual Shot lesson in Running Late on Payday at Byers Pass.
- Entry: Cooper crosses the roof of the railway carriage and
  encounters the optional Dual Shot tutorial panel before
  dealing with the two guarded targets below.
- Primary decision loop: close the tutorial and open Showdown Mode.
  Assign one target per firearm slot while the main scene is held.
  Read the two pending target lines and use the shared execution
  command. Observe the rescue scene and the expanded character ring.
- Positive terminal: after the authored interlude the character
  selector presents Cooper and McCoy and switches its selection to
  McCoy. Stop at that first selectable roster, before using his bag.
- Included: roof movement and contextual access cue, paused
  planning, addressing independent targets, pending-action feedback,
  shared execution and rescue progression.
- Excluded: earlier train routes, later team combinations, detection
  thresholds, damage and ammo constants, exact animation frames,
  unobserved replacement and cancellation rules, unpaused presets,
  later missions, DLC, patches and other platform editions.
- Potential scoped modules: run the lesson with the pause setting off
  on a verified retail build, or compare a two-member plan later in
  the same mission against the single actor's two slots here.
- Direct-play status: no personal Xbox One session, installed build
  hash or controller telemetry. The Xbox One press footage was
  inspected through silent background frames. The product and publisher
  records and the published mission route corroborate the commercial scope.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `D3-001` | Xbox One received a commercial base edition on June 16, 2020. The analysed route is a solo campaign lesson in the launch-period product. | Observation | Corroborated | High | P1, P2, W1. |
| `D3-002` | Cooper traverses the carriage roof under live control. The tutorial describes two targets and a shared release. The return to the field exposes a contextual jump-down command at the edge. | Observation | Corroborated | High | W1 11:50–12:04, S1. |
| `D3-003` | Showdown presentation distinguishes planning from the running scene. The planning interface accepts target selections while the three characters in the clearing hold their positions. The publisher describes the default pause and a separately configurable live option. | Observation | Corroborated | High | W1 12:05–12:18, P3. |
| `D3-004` | One firearm is paired with the farther target first; the other can then select the nearer target. The first pairing persists. At 12:13–12:17 both pairings are visible with lines and individual pending markers. Cooper is the single controlled actor in this plan. | Observation | Corroborated | High | W1 11:57–12:00 and 12:07–12:18, S1. |
| `D3-005` | Beginning the shared release resolves both prepared actions in the same presented sequence and starts a scene with the freed ally. The returned character ring permits selection of McCoy alongside Cooper. | Observation | Corroborated | High | W1 12:18–12:21 and 14:14–14:25, P3, S1, S2. |

## Basic data

- Release / origin: Mimimi Games and THQ Nordic, June 16, 2020.
- Platform or physical form: Xbox One, commercial base game, English
  presentation, one player. Store ID BRRC2X2GQGC7.
- Puzzle families: FAM-009 for planning two positional actions before a
  single commit against the local adversary setup.
- P1: [Xbox Store base game](https://www.xbox.com/en-US/games/store/desperados-iii/brrc2x2gqgc7),
  for the product boundary, language availability and Xbox One release.
- P2: [THQ Nordic release and explanation trailer announcement](https://thqnordic.com/news/despera-what-new-explanation-trailer-tells-you-everything-about-desperados-3),
  for full-release platforms, commercial date and developer/publisher roles.
- P3: [THQ Nordic launch FAQ](https://steamcommunity.com/app/610370/discussions/0/2451595501488396622/),
  Game & Content Questions, for the configurable pause and joint release.
  The default rule is corroborated by the stationary field in W1.
- W1: [TheXboxHub Xbox One launch-period footage](https://www.youtube.com/watch?v=Wq4nBcBybnw&t=710s),
  June 15, 2020, the 11:50–14:25 excerpt. The game is being demonstrated
  before the commercial date. No claim of an authenticated store binary.
- S1: [TrueAchievements Mission 2 route](https://www.trueachievements.com/game/Desperados-III/walkthrough/4),
  for the controller lesson, the two distinct targets and the
  handoff to McCoy. This walkthrough uses Desperado difficulty; its live
  Showdown timing does not support the paused variant.
- S2: [Gamepressure’s McCoy rescue playthrough](https://www.gamepressure.com/desperados-iii/save-mccoy-mission-2-walkthrough/zed064),
  February 23, 2021. Its images and written route distinguish an earlier
  use of two firearms from the Showdown pairing at McCoy’s clearing. The
  documented successor has McCoy playable. This is cross-platform corroboration.

## Mechanical decomposition

### Action Genes

- `ACT-008`: advance Cooper on the carriage roof under direct
  controller movement before opening the lesson. `D3-002`.
- `ACT-1030`: choose one firearm slot and nominate an eligible
  target within Showdown. Repeat for the other slot with the
  first pairing still pending. `D3-004`.

### System Genes

- `SYS-2241`: one explicit release dispatches both prepared
  slot actions within the same presented sequence. The authored
  scene follows the settled outcomes. `D3-005`.

### Constraint Genes

- `CON-951`: each of Cooper's two compatible firearm slots
  accounts for one pending target in this lesson. Preparing the
  second uses the other slot. `D3-004`.

### Information Genes

- `INF-372`: Cooper's position on the carriage exposes the
  available contextual jump-down command. `D3-002`.
- `INF-738`: the planning field keeps each queued pairing
  visible with a target marker and its projected line before
  execution. `D3-004`.

### Objective Genes

- `OBJ-414`: resolve the local threats around the named ally
  and regain control with the rescued ally selectable in the
  same campaign mission. `D3-005`.

### Time Genes

- `TIM-003`: ordinary navigation takes place while the world
  runs in real time. `D3-002`, `D3-003`.
- `TIM-054`: the scoped Showdown setting holds live opposition
  while the player prepares independent slot actions. A shared
  commit resolves the plan with play resumed. `D3-003`, `D3-005`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Cooper can move on the carriage roof | Approach the lesson and close its instruction panel | The field and contextual Jump Down choice are visible again at 12:01 | The player keeps the current elevated position and has a local movement option | `D3-002` |
| Cooper has both firearm slots available | Open Showdown Mode with the pause setting enabled | The planning view appears around 12:05, and placements hold during the draft | Live simulation and target selection can be separated | `D3-003` |
| No pairings are set | Address one guard with each firearm slot | The first pairing persists when the second is filled, with both marked by 12:13 | Two independent pending actions share the same actor | `D3-004` |
| Both pairings are visible | Use the common execution command | The paired actions resolve in the 12:18–12:21 sequence and the rescue interlude begins | One commitment releases the two retained selections | `D3-005` |
| The interlude has played | Enter the available character selector and select McCoy | The ring displays both characters and changes focus to McCoy by 14:20 | The local outcome adds a selectable character within the mission | `D3-005` |

## Strategic and experiential structure

The pause shifts the immediate choice from reaction to target
assignment. The visible markers let the player check both pairings
before release. The confined lesson gives one controllable actor
two pending actions. The following roster shows the reward as a
new available actor, rather than the end of the mission.

## Replay and variation

- P3 documents an alternate setting that leaves the world live
  during Showdown. S1 uses that style while corroborating the same
  two-target tutorial and the next controllable character.
- Two pending markers and one commit are established. The recording
  does not resolve exact same-frame contacts, retargeting priority
  or every alternate way to reach the interlude.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-1030` | live steering and independent target assignment |
| System | `SYS-2241` | one explicit release for both retained actions |
| Constraint | `CON-951` | two typed pending slots and one target per slot |
| Information | `INF-372`, `INF-738` | contextual jump cue, target markers and plan lines |
| Objective | `OBJ-414` | rescue the ally and make him selectable within the mission |
| Time | `TIM-003`, `TIM-054` | live roof movement, held planning and resumed execution |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `849` (`GAME-0001`–`GAME-0849`).
- Exact genome matches: none.
- Tied near matches: `GAME-0849` — PARANORMASIGHT: The Mermaid’s Curse (`3 / 14 = 0.214286`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0849` — PARANORMASIGHT: The Mermaid’s Curse | `ACT-008`, `INF-372`, `TIM-003`: navigate an active real-time scene and read a contextual command before its transition. | Desperados III adds a held planning state, two retained targets and a shared commit before a new actor joins. PARANORMASIGHT uses a narrative return, a directional clue and a marked dive approach. | Near, `0.214286` |

## Taxonomy impact

Reuse three established rules. Add six for pairing and releasing
the two pending slots, their limit and visible feedback, the
rescued ally terminal and the held world.
See [TAXONOMY_CHANGE_590](../../../research/taxonomy-changes/TAXONOMY_CHANGE_590.md).

## Adjacent systems and history

The following lesson introduces the Doctor's Bag and actions from
both characters. It is a separate unit. Desperado difficulty and
custom settings can change the pause without removing the documented
planning feature.

## Delta summary

Add the Xbox One Dual Shot lesson from the roof approach to the
first expanded character ring.

## New facts

- Both slots remain pending together in the observed plan.
- The lesson's authored handoff returns with McCoy selectable.

## New genes

- `ACT-1030`, `SYS-2241`, `CON-951`, `INF-738`, `OBJ-414` and `TIM-054`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Six operational boundaries added. Prior gene definitions and
  combination signatures are preserved.

## Negative results

- No authenticated Xbox One session, exact installed version or
  controller trace.
- No measured simultaneous-contact order or tested alternate routes
  past the two guards.

## Follow-up

Compare the first tutorial with the pause disabled and an authenticated
Xbox One release. Record independent slot edits and the first live
state after the shared execution control.
