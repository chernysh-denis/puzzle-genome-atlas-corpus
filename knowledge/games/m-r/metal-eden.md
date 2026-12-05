---
game_id: GAME-0843
slug: metal-eden
game_title: Metal Eden
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-131
    - ACT-161
    - ACT-1020
  system:
    - SYS-2226
    - SYS-2227
    - SYS-2228
    - SYS-2229
    - SYS-2230
  constraint:
    - CON-944
  information:
    - INF-729
  objective:
    - OBJ-410
  time:
    - TIM-003
---

# Game: Metal Eden

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: English commercial Xbox Series X|S release,
  Microsoft Store product 9PP1WHRP17BK, launched September 2, 2025.
  Use the September release-period rules evidenced by Xbox Series X
  footage. Installed build and difficulty were not authenticated.
- Structured target: PLAT-XBOX-SERIES. Solo Mission 0, *Crash Course*,
  from the first extraction lesson through the first armoured
  training encounter. The intervening corridor and fights connect
  the two lessons. Only ordinary positioning and aimed combat
  between the core actions are represented.
- Entry: the core-extraction instruction appears when control
  returns after ASKA restores the ability. No core is held and
  the extraction count has yet to advance.
- Primary decision loop: approach an eligible live machine and
  extract its core. Decide how to spend the carried core while
  extraction recovers. In the first lesson, throw it into the
  group and credit three extractions. In the armour lesson, use
  an unarmoured source, hold the core input to consume it, close
  on the armoured target and commit the prepared punch.
- Exit: the first prepared punch connects with a green-armoured
  target in the early armour lesson. This is the scoped terminal,
  before clearing later waves or leaving the bay.
- Included: target approach, ordinary fire and melee commitment,
  contextual extraction, resource and cooldown, impact ammunition,
  consumption and health, armour eligibility, on-screen state and
  the authored extraction quota.
- Excluded: demo and other prerelease versions, preceding ability
  unlock and preceding fights, traversal mechanics between the
  lessons, subsequent room clearance, later Core modules, weapon
  upgrades, exact damage, distance and recharge constants, platform
  performance and subsequent missions.
- Potential scoped modules: test the next Core module that changes
  the number of empowered punches, or isolate recharge recovery
  with and without the field charge.
- Direct-play status: no personal Xbox session or controller-input
  trace. The Xbox product, developer launch statement and
  publisher instructions anchor the rules. Two Xbox Series X
  recordings and one Steam recording were inspected as silent
  frames. The Steam recording corroborates the lesson sequence
  without establishing Xbox build, tuning or input bindings.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `ME-001` | Microsoft identifies the commercial Xbox Series X and Series S product. The developer dates launch to September 2, 2025, and Deep Silver distinguishes the full release from the demo. | Observation | Corroborated | High | P1, P2, P3. |
| `ME-002` | A live unarmoured opponent in range can be extracted when ready, without first being forced into a separate temporary stagger. The source is defeated and its red core appears in the left hand. | Observation | Corroborated | High | P4 Extract, W1 6:44–7:14, W3 4:02–4:15. |
| `ME-003` | The initial lesson credits extracts from the opponents. The counter advances on pickup into the hand before the second command, and reaches 3/3 in both lesson traces. | Observation | Corroborated | High | W1 7:14, 7:22 and 7:58–8:08. W3 4:12–4:51. |
| `ME-004` | Press the core command again to throw the held core, clearing that stock. An impact deals area damage and provides an opportunity to collect ammunition. The recorded rounds credit is distinct from extraction. | Observation | Corroborated | High | P4 Throw, W1 lesson at 6:44–6:57, held state and ammunition credit at 7:22–7:36. W2 3:18–3:24 supports carrying and spending in later combat. W3 4:31–4:36 and 4:45–4:50. |
| `ME-005` | An extraction spends its readiness. After the held item is thrown, the HUD can still show cooldown. The instruction identifies live recovery and the separate core-charge pickup as recovery sources. Exact recovery rates and the contribution of one pickup are outside the trace. | Observation | Corroborated | High | W1 lesson at 6:44–6:57 and cooldown at 7:29; W3 lesson at 4:03–4:08 and cooldown at 4:27–4:43. |
| `ME-006` | Hold the core input in the armour lesson to consume the held resource, restore health and prime a separate Super Punch. The core leaves the hand before the punch command, so that unit is unavailable to throw. | Observation | Corroborated | High | P4 Consume, W1 11:05–11:23 and W3 6:24–6:48. |
| `ME-007` | Intact green armour resists kinetic damage and bars extraction. The armour lesson identifies the prepared punch as a way of breaking susceptible armour. The strike connects after closing distance, with no new shot fired, and has distinct visual impact feedback. The rule is not universal to every enemy. | Observation | Corroborated | High | P4 and W1 10:29–10:47, 11:19–11:23. W3 6:19–6:22, 6:42–6:49. |

## Basic data

- Origin: Reikon Games, published by Deep Silver.
- Family: FAM-010. Robotic targets keep moving between opportunities.
  The player needs a source in range, a ready extraction and a
  position from which to spend the core while under live pressure.
- P1: [Xbox product 9PP1WHRP17BK](https://www.xbox.com/en-us/games/store/metal-eden/9PP1WHRP17BK).
  Use the full commercial edition and supported platform fields.
- P2: [Reikon's release-day Xbox Wire article](https://news.xbox.com/en-us/2025/09/02/metal-eden-parkour-fps/).
  The developer identifies the Xbox launch and ASKA's reactive combat.
- P3: [Deep Silver's release announcement](https://www.deepsilver.com/games/metal-eden/news/metal-eden-is-out-now-on-all-platforms).
  The page separates the commercial launch from the opt-in demo.
- P4: [Deep Silver's gameplay mechanics](https://www.deepsilver.com/games/metal-eden/news/gameplay-mechanics).
  The core section describes extraction, throw and consume.
  Use the release-period tutorial to scope any general claim.
- W1: [Ermacgerd's commercial Xbox Series X playthrough](https://www.youtube.com/watch?v=WycToVKhruc&t=404s).
  Published September 5, 2025. Use 6:44–8:08 for the first
  lesson. Use 10:29–11:23 for the armour and consume tutorial,
  the green recovery cue and the first prepared strike.
- W2: [Fuzion Xbox Testing's launch-day Series X recording](https://www.youtube.com/watch?v=DcMZJfxRJ8Y&t=198s).
  Use 3:18–3:24 for an independent Xbox-held core and use
  sequence later in play. The channel discloses a publisher review
  code. This segment does not locate or time the tutorial quota.
- W3: [Gamer's Little Playground's Steam campaign recording](https://www.youtube.com/watch?v=IT7ArgOhyas&t=240s).
  First lesson 4:02–4:51 and armour application 6:19–6:49.
  Confirms the same tutorial landmarks and the different
  keyboard bindings. Only Xbox footage supports console bindings.

## Mechanical decomposition

### Action Genes

- `ACT-008`: steer ASKA directly to enter a live robot's
  extraction range or close on an armoured target. `ME-002`, `ME-007`.
- `ACT-131`: spend one current carried core. A press throws
  it. Holding the command in the later lesson consumes it.
  The same unit cannot serve both uses. `ME-004`, `ME-006`.
- `ACT-161`: aim conventional fire or the prepared strike at
  a reachable target. The strike can affect armour separately
  from extraction. `ME-004`, `ME-007`.
- `ACT-1020`: aim at the eligible live source and commit
  extraction when it is ready. `ME-002`, `ME-003`.

### System Genes

- `SYS-2226`: defeat the source immediately and carry its
  core to the next spend decision. `ME-002`, `ME-003`.
- `SYS-2227`: clear the held slot on throw. The projectile's
  impact deals local damage and can leave ammunition to
  recover separately. `ME-004`.
- `SYS-2228`: consume the held resource for health recovery
  and a prepared strike that needs its own command. `ME-006`.
- `SYS-2229`: spend extraction readiness on the rip. It
  recovers through elapsed time or the tutorial's separate
  charge source. `ME-005`.
- `SYS-2230`: apply the powered strike to break susceptible
  armour, which removes extraction protection independently of
  whether the same hit defeats that target. `ME-007`.

### Constraint Genes

- `CON-944`: intact target armour denies extraction even
  within reach. Armour loss restores ordinary eligibility
  checks. `ME-007`.

### Information Genes

- `INF-729`: the contextual marker, held-core commands,
  cooldown, quota and armed punch prompt disclose distinct
  states of the sequence. `ME-003`–`ME-006`.

### Objective and Time Genes

- `OBJ-410`: fill the first three-extraction quota and
  demonstrate a prepared strike on an armoured target in the
  later lesson. `ME-003`, `ME-006`, `ME-007`.
- `TIM-003`: movement, enemy attacks and recovery advance
  during ordinary live inputs; the tutorial panel's pauses
  are outside that interval. `ME-002`, `ME-005`, `ME-007`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| No held unit, an ordinary robot is approaching | Close the distance, aim and activate the visible extraction | The opponent falls, a red core enters the hand and the objective count advances | A live source becomes a held decision resource | `ME-002`, `ME-003` |
| One core held and other robots nearby | Press the core input again toward the group | The core leaves the hand and impacts. Separate rounds are awarded on pickup while the left hand is empty | Spending the resource and resupplying occur at different moments | `ME-004` |
| The last core has been thrown, with extraction recently committed | Remain in active combat until the next ready opportunity | An empty hand can coincide with the cooldown indicator. Live time or a core-charge pickup supplies recovery | Empty carry is separate from available extraction | `ME-005` |
| Two accepted extractions are credited | Extract from another eligible robot | The instruction advances to 3/3 before that core has to be thrown | The counted action is extraction, regardless of the later spend | `ME-003` |
| An opponent still has green armour and ASKA holds a core from another | Hold the core command until it is consumed | The core disappears, health is recoverable and the separate armed-strike prompt appears | One held resource can fund a different use with its own later command | `ME-006`, `ME-007` |
| Punch prepared, armoured target reachable | Aim and commit the punch | The armour impact appears with the firearm count unchanged. The tutorial specifies that eligible armour breaks from this hit | The release of the punch is distinct from both gunfire and the original extraction | `ME-007` |

## Strategic and experiential structure

The ordinary enemy is both a threat and a potential resource. Throwing
its core can affect a group and replace ammunition through a pickup.
If armour blocks extraction from another enemy, consuming that same
resource prepares a close-range answer and can restore health. Holding
the core does not remove pressure during the recharge interval. Leaving
a suitable ordinary source alive can preserve the next opportunity.

## Replay and variation

- The Xbox and Steam tutorials show the same authored count and the
  move from an initially thrown core to the later choice of consumption.
- Timing and targeting differ. The corpus does not infer exact cooldown
  duration, the effect of a build modifier or Xbox frame timing from
  the parallel recordings.
- Other damage can affect armour. The scoped verification does not
  claim a universal one-hit armour rule or that one hit always kills.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-131`, `ACT-161`, `ACT-1020` | approach, spend, aim and extract |
| System | `SYS-2226`, `SYS-2227`, `SYS-2228`, `SYS-2229`, `SYS-2230` | defeat and transfer, impact and ammo, health and charge, recovery, armour break |
| Constraint | `CON-944` | intact armour refusal |
| Information | `INF-729` | target, held choice, count and recovery |
| Objective | `OBJ-410` | settle the extraction quota and apply the armed strike |
| Time | `TIM-003` | live combat and renewed opportunities |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `842` (`GAME-0001`–`GAME-0842`).
- Exact genome matches: none.
- Tied near matches: `GAME-0728` — Metal Warriors (`3 / 17 = 0.176471`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0728` — Metal Warriors | `ACT-008`, `ACT-161`, `TIM-003`: steer a live actor through traversable geometry and make aimed attacks while threats continue. | Metal Warriors uses held flight and destructible route obstacles to reach a captive and extract. Metal Eden instead defeats a living source through a contextual extraction, then spends the held resource either at range or on a later strike that breaks armour. | Near, `0.176471` |

## Taxonomy impact

Reuse four standing definitions for approach, carried-unit expenditure,
aimed attacks and live time. Admit nine for the bounded extraction
action, its carried output and spending results, recharge, armour,
the UI and the training objective. See
[TAXONOMY_CHANGE_583](../../../research/taxonomy-changes/TAXONOMY_CHANGE_583.md).

## Adjacent systems and history

The published product also includes later suit and weapon upgrades,
parkour and other missions. The Xbox Wire pre-release demo date and
the developer's later commercial launch refer to different milestones.
The scoped chronology uses the full release as the target.

## Delta summary

Add researched coverage of the first extract-and-throw lesson and the
first green-armour application, including the bilingual presentation and
original illustration of the held-core decision.

## New facts

- Three extracted cores, rather than three landed throws, fill the
  first lesson's counter.
- A spent field core and a spent extraction action are represented
  separately. A consumed core primes a distinct strike instead of
  triggering that strike on consumption.

## New genes

- `ACT-1020`, `SYS-2226`–`SYS-2230`, `CON-944`, `INF-729` and `OBJ-410`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Nine new boundaries at the scoped training sequence. Previous
  definitions and game signatures are preserved.

## Negative results

- No personally controlled console session, numerical frame test or
  verified executable identity for the captures.
- No exact prerequisite threshold, scope across all armoured enemies,
  Core module modifier or completed later wave is inferred.

## Follow-up

Run a controlled trial from the armour lesson with the same equipped
weapon and no upgrades, comparing eligibility before and after an
empowered hit and measuring the extraction indicator after one charge.
