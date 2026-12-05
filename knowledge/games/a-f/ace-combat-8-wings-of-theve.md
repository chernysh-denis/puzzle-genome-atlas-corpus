---
game_id: GAME-0858
slug: ace-combat-8-wings-of-theve
game_title: "Ace Combat 8: Wings of Theve"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-161
    - ACT-392
  system:
    - SYS-215
  constraint:
    - CON-578
  information:
    - INF-489
    - INF-662
  objective:
    - OBJ-406
  time:
    - TIM-003
---

# Game: Ace Combat 8: Wings of Theve — final intercept in Jokers Wild

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The fixed fighter, target model, escort type, remaining ammunition and
individual credit values are parameters of the sortie.

## Analysis scope

- Version / ruleset: the commercial Windows Steam base campaign,
  App 2288340, launched October 2, 2026 at 00:00 CEST. Steam's listing
  dates it October 1. The admitted rule trace is launch-period full
  Campaign Mission 01, Jokers Wild, Operation Seabird, with the fixed
  F/A-18C. The released PC recording identifies Steam and Japanese
  text. A separate English capture corroborates the HUD and result.
  Exact installed builds and difficulty are unverified.
- Structured target: `PLAT-WINDOWS-PC` in the
  [platform record](../../platforms/games.json). As checked December 4,
  the public Steam branch is reported as build 26581806, pushed
  December 1. The publisher identifies its December update as
  1.02.000. That build is distribution context. The dated traces do
  not verify its executable or later patch parity.
- Entry: the earlier reconnaissance drones are cleared, and the live
  mission update reveals a final contact. A-50 has the required TGT
  marker amid selectable MiG-21bis escorts.
- Primary decision loop: read the radar and the selected contact's
  name. Turn and change speed to keep the required contact readable,
  select it and commit an attack when its firing cue is available.
  Confirm that destruction is credited before leaving the mission flow.
- Positive terminal: the A-50 destruction is credited, the game shows
  MISSION ACCOMPLISHED, and the run proceeds through the outcome to
  Mission 02, Nomad. No player-controlled landing is required in this
  witnessed handoff. The escort defeats are not required. The A-50
  alone explains the recorded final score increase.
- Excluded: prologue, carrier launch, optional tutorial stages,
  earlier drones as a separate unit, difficulty-dependent enemy
  counts, exact guidance timing, individual killing-projectile
  attribution, aircraft unlocks, Free Mission, optional ace, ranking
  optimisation, Nomad gameplay, other platforms, early-access or
  preview footage, DLC and online modes.
- Direct-play status: no personal Windows install or session. The
  two attributed records were sampled as still frames in the
  background with no audio. An independent walkthrough supports the
  optional-escort boundary. The English recording's platform is
  not asserted. No exact input telemetry or current-build retest.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| AC8-001 | The full Windows campaign is available from Steam, with the platform, app identity and release timing attested separately from the build used in footage. | Observation | Corroborated | High | P1, P2, P3, P4, W1 metadata. |
| AC8-002 | Pitch, roll, yaw and throttle controls affect the live flight. Radar, heading, speed, altitude, countdown and target selection remain visible during the approach. | Observation | Corroborated | High | W1 28:24–29:04, W2 37:35–38:05. |
| AC8-003 | After the earlier drone credit, the mission update discloses the reconnaissance aircraft. The player can select a MiG-21bis escort, while a separate TGT identifies the required A-50. | Observation | Corroborated | High | W1 28:24 and 28:38–29:04; W2 36:45, 37:35–37:48; S1. |
| AC8-004 | The English HUD marks the chosen A-50, then shows SHOOT on the closer pass. The 4AAM stock drops from 16 to 12 across the attack in both traces. The English run also spends one standard missile. The exact projectile credited with the A-50 hit is unresolved. | Observation | Corroborated | High | W1 29:04–29:36; W2 37:43–38:32. |
| AC8-005 | The A-50 is shown burning on the PC trace. Its listed 940-point credit explains the whole increase from 400 to 1340 on both traces, with no escort defeat credited to the player in that interval. The sortie settles without a separate landing action and Nomad follows. | Observation | Corroborated | High | W1 29:02–30:00, W2 37:43–39:37, S1. |

## Basic data

- Origin: Bandai Namco Aces, Bandai Namco Entertainment, 2026.
- Platform and form: purchasable Windows Steam base game, App 2288340.
- Family: FAM-010. The moving contacts, plane and running clock
  make the next decision depend on the live flight state.
- P1: [Steam base game and Windows requirements](https://store.steampowered.com/app/2288340/).
- P2: [Bandai Namco full-release timetable](https://en.bandainamcoent.eu/ace-combat/news/ace-combat-8-wings-of-theve-all-you-need-know),
  distinguishing October 2 CEST from earlier entitlement access.
- P3: [Publisher 1.02.000 notice](https://store.steampowered.com/news/app/2288340/view/684145804398560521)
  and [December 1 confirmation](https://steamcommunity.com/app/2288340/allnews/).
- P4: [SteamDB Windows depot and public branch](https://steamdb.info/app/2288340/depots/),
  a secondary distribution observation, reviewed December 4.
- W1: Cinematic Gameplay, [PC Steam campaign, Mission 01](https://www.youtube.com/watch?v=GdP1QtKkFd0&t=1704s),
  published October 2. PC and Steam are identified by the author.
  The cockpit frames and cutaway contain the arrival and destruction
  of the A-50. Japanese dialogue is corroborative context only.
- W2: MarcoMeatball, [English campaign, Mission 01](https://www.youtube.com/watch?v=r3XPyk5yDKI&t=2255s),
  published October 2. Read the in-game prompts and clock, then the
  next mission. Platform and installed version are unspecified.
- S1: [Neoseeker's Jokers Wild walkthrough](https://www.neoseeker.com/ace-combat-8-wings-of-theve/walkthrough/Mission_1%3A_Jokers_Wild)
  corroborates the roster and mandatory versus optional outcomes.

## Mechanical decomposition

### State and objects

The player steers the fixed fighter through the live airspace.
The A-50 and MiG-21bis escorts are distinct moving contacts.
The radar provides bearing before the aircraft are easy to see.
The HUD identifies the currently selected aircraft separately
from the TGT marker on the required aircraft. Both ordinary and
special missiles have their own stock displays. Both traces expose the 4AAM stock during the approach. The
English HUD also exposes its remaining standard missiles.

### Actions and controls

Pitch, roll, yaw and throttle change fighter attitude or flight
path. The selected contact changes via the target-switch command.
A visible firing cue gives another basis for committing an attack.
Use the final target label and read the ensuing result rather than
treating a lock or a launch as success. Camera focus is observed
as a separate prompt, outside the causal scope of the clear.

### Rules, constraints and timing

Attack resolution and aircraft motion continue while the sortie
clock counts down. The actual stock observed on the special-weapon
line before and after the approach is 16 and 12. The English
standard missile count separately goes from 117 to 116. The paper
route does not infer a lock range, contact priority formula, fixed
volley size in all contexts or guaranteed impact. The tutorial
interruption in W2 briefly interrupts the clock, outside ordinary
live control.

### Information and objectives

The earlier drones yield a subtotal of 400. The mission update
reveals the A-50. Its required marker is distinct from the escorts'
ordinary selectable markers and from a weapon firing cue. The
English HUD shows the A-50 as worth 940, and a 1340 result follows.
The HUD and mission handoff credit the target's destruction.
No additional escort credit appears in either observed run.

## Reproducible transitions

| Before | Action or read | Observed result | Claim |
| --- | --- | --- | --- |
| Drones settled, score 400 | Read the live mission update and nearby radar return | W1 at 28:24 introduces the recon contact. The later target display distinguishes that contact from the escorts. | AC8-002, AC8-003 |
| A MiG-21bis is selectable while TGT remains active | Use target selection and read the newly selected name | W2 around 37:43 shows A-50 +940. Its TGT label is separate from ordinary air contacts. | AC8-003 |
| A-50 selected while still distant | Follow the increasing proximity and commit the final flight's attack | By W2 38:00 the A-50 remains marked with SHOOT present and special stock reads 12 down from 16. A launch is still an intermediate state. | AC8-004 |
| The recon aircraft is struck | Watch destruction and the return to the live instrument view | W1 around 29:20–29:36 shows the burning A-50 and then score 1340. That change is exactly its 940 points. | AC8-005 |
| Score 1340 after the recon defeat | Follow the scripted exit from the sortie and its result | W2 around 38:32 shows MISSION ACCOMPLISHED. The debrief follows around 38:46, then NEXT MISSION is offered at 39:30 before the opening of Nomad. | AC8-005 |

## Strategic and experiential structure

A readily selectable escort and the aircraft required by the
mission answer different questions. The approaching pilot can see
what needs to be defeated before committing to the shot. A large
score or a visible launch is insufficient confirmation. The switch
from active flight to the mission outcome verifies which action
advanced the campaign.

## Replay and variation

Play the full base Campaign on Windows in Mission 01 with the
fixed fighter. Reach the final reconnaissance update after the
four preceding drones. Note the current score, the target names
and the special stock. Read one escort's targeting state, select
the A-50 and wait for its usable weapon cue. Pursue only the
required credit in the final group. Confirm MISSION ACCOMPLISHED
and the Nomad handoff. Use the exact launch-period captures as
reference for the two reported results. The score and loadout
guide a replay, with fixture timing and exact patch parity open.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-161`, `ACT-392` | Directly commit the onboard attack and steer the fighter in three dimensions. |
| System Behaviour | `SYS-215` | Resolve target, compatible attack, damage and destruction during live flight. |
| Constraint | `CON-578` | Pay from the selected missile type's finite reserve. |
| Information | `INF-489`, `INF-662` | Relative radar bearing, reticle, acquisition cues and the required A-50 marker. |
| Objective | `OBJ-406` | Destroy the identified final reconnaissance aircraft and reach the authored result. |
| Time | `TIM-003` | Contacts, flight and the countdown advance during ordinary controls. |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `857` (`GAME-0001`–`GAME-0857`).
- Exact genome matches: none.
- Tied near matches: `GAME-0237` — Serious Sam HD: The First Encounter (`4 / 17 = 0.235294`); `GAME-0404` — Ratchet & Clank (`4 / 17 = 0.235294`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0237` — Serious Sam HD: The First Encounter | `ACT-161`, `CON-578`, `SYS-215`, `TIM-003` | Sand Canyon uses ground movement, ammo pickups and a temple arrival after clearing its mandatory room. Jokers Wild asks for the marked airborne contact and settles at that credit. | Near, `0.235294` |
| `GAME-0404` — Ratchet & Clank | `ACT-161`, `CON-578`, `SYS-215`, `TIM-003` | The Novalis route alternates the wrench and finite Bomb Glove, clears the final guards, then requires a conversation for the reward. The fighter flies to the required contact and hands off after its destruction. | Near, `0.235294` |

## Taxonomy impact

Reuse eight definitions. OBJ-406 covers an identified interception
target, while INF-662 accounts for what distinguishes its marker
from other legal contacts. The final scope does not require a
separate target-selection gene or a new implementation of missile
guidance. No active definition or combination is modified.

## Adjacent systems and history

The campaign includes other aircraft, wingman orders, optional
replay objectives and end-of-sortie ranking. The final contact
can be addressed without admitting any of those as an additional
condition. Subsequent patches are documented as distribution
context only.

## Delta summary

The sortie switches from a cleared drone wave to a final required
reconnaissance aircraft. The HUD leaves other targets selectable
while naming the sole remaining mandatory one. Its credit, followed
by the next mission, closes the scope.

## New facts

- A selected MiG-21bis can coexist with the A-50's required marker.
- The selected special stock falls from 16 to 12 in the witnessed approach.
- The recorded score change is accounted for by the A-50 credit alone.

## New genes

- None.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- No changes. Earlier signatures and definitions are retained.

## Negative results

- No exact installed-build, difficulty or current-patch parity claim.
- No tested guidance formula or conclusive identification of the killing projectile.
- No requirement for an escort defeat, a manual landing or a particular rank.

## Follow-up

Repeat in a current Windows installation and record which compatible
weapon alone can reproduce the same terminal on the selected difficulty.
