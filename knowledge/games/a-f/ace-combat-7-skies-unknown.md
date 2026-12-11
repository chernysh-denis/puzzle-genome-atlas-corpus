---
game_id: GAME-0940
slug: ace-combat-7-skies-unknown
game_title: "Ace Combat 7: Skies Unknown"
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-161
    - ACT-392
  system:
    - SYS-215
    - SYS-2368
    - SYS-2369
  constraint:
    - CON-578
  information:
    - INF-489
    - INF-805
  objective:
    - OBJ-406
  time:
    - TIM-003
---

# Game: Ace Combat 7: Skies Unknown — A standard missile in Charge Assault

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Selecting a contact, obtaining a missile lock, spending a shot,
and receiving the mission's destruction credit are separate states.

## Analysis scope

- Version / ruleset: full English PlayStation 4 base campaign, as
  released in Europe on 18 January 2019. Use Mission 01, Charge
  Assault, Operation Deer Horn, with the starting F-16C and standard
  missiles selected. Use Normal for the replay boundary.
- Structured analysis target: `PLAT-PLAYSTATION-4`. Use the
  ordinary flat-screen campaign and default controller assignments.
  The North American English PS4 mission guide and the Japanese
  PS4 control manual corroborate the scoped English edition.
- Entry: already airborne over Fort Grays Island, while the first
  marked bomber is still an active contact. Takeoff and the
  scripted introduction are outside the analysed route.
- Primary decision loop: choose a required bomber using the radar
  and target display. Allow the seeker and target container to
  coincide, and read the red lock cue. If a standard launcher is
  ready, commit one missile. Compare the remaining stock, launcher
  readiness and resolved target before committing another attack.
- Exit: the last required bomber is credited and the mission gives
  way to its result and debrief. No player-operated landing is
  needed by this success path.
- Included: ordinary airborne control, distinct selected and required
  contacts, automatic single-target acquisition, standard missile
  expenditure and readiness refill, resolved hits, and final credit.
- Excluded: special weapons, multiple simultaneous locks, exact
  numerical lock range, rearm interval, damage coefficients,
  optional performance ranks, the optional named ace, retry and
  checkpoint details, later missions, VR, DLC and multiplayer.
- Direct-play status: no independent PS4 execution. The official
  control and HUD pages establish the documented rules and an
  English PS4 guide corroborates the opening sortie and debrief.
  No native timings, patch parity
  or exact per-hit damage were verified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| AC7-001 | The European PS4 full release was on 18 January 2019. Charge Assault is the first base campaign sortie and the F-16C is available there. | Confirmed | Corroborated | High | P1, P2 pp. 3, 8; S1–S3 |
| AC7-002 | The default PS4 controls can switch the selected contact with Triangle and use the selected missile with Circle. Near a compatible contact, seeker and target container overlap automatically acquires lock, turning the container red. Guided fire follows a separate input. | Confirmed | Direct | High | P2 pp. 5–6, 9 |
| AC7-003 | The standard missile reserve counter and the left and right armament readiness gauges are distinct. One launch spends a missile and empties one gauge. That gauge refills with time, and a launch requires a full gauge as well as remaining stock. | Confirmed | Direct | High | P2 p. 8 |
| AC7-004 | The HUD and radar separately identify required TGT contacts. An escort can be selected and attacked but provides no substitute for a required bomber defeat. | Confirmed | Corroborated | High | P2 pp. 6, 8–9; S1–S3 |
| AC7-005 | The English PS4 mission trace distinguishes a damaged first bomber from a credited defeat. When all required bombers are defeated, the sortie proceeds to a replay and debrief, even with optional escorts remaining. | Observation | Corroborated | High | S1–S3 |
| AC7-006 | During ordinary flight, steering, time, firing readiness and moving contacts keep updating before the mission terminates. | Confirmed | Corroborated | High | P2 pp. 5–9; S1 |

## Basic data

- Release / origin: Project Aces and Bandai Namco Entertainment, 2019.
- Platform: PlayStation 4, full English European base release.
- Mechanical family: `FAM-010`, real-time system pressure. The
  contacts and remaining time change while the player reads and
  acts on target and launcher state.
- Primary sources:
  - **P1** [Bandai Namco European launch notice](https://en.bandainamcoent.eu/ace-combat/news/ace-combat-7-skies-unknown-available-today-playstation-4-and-xbox-one),
    platform, date and separation between the base campaign and VR.
  - **P2** [Official Japanese PS4 manual](https://ps4-ace7.channel.or.jp/).
    Pages 5–6 establish controls and automatic acquisition, page 8
    separates remaining ammunition from readiness, and page 9
    explains mandatory radar marks and the range display.
  - **P3** [Bandai Namco product page](https://en.bandainamcoent.eu/ace-combat/ace-combat-7-skies-unknown),
    commercial game and platform identity.
- Secondary sources:
  - **S1** [English PS4 Mission 1 playthrough notes](https://gamefaqs.gamespot.com/ps4/184015-ace-combat-7-skies-unknown/faqs/76903/mission-1),
    first Tu-95, optional escorts, campaign result and debrief.
  - **S2** [SuperCheats Charge Assault walkthrough](https://www.supercheats.com/ace-combat-7-skies-unknown/walkthrough/mission-01-charge-assault),
    late mission objective and the role of escort defeats in scoring.
  - **S3** [Ace Combat Wiki mission index](https://acecombat.wiki.gg/wiki/Ace_Combat_7%3A_Skies_Unknown/Missions),
    identifies Charge Assault as the first campaign mission.
- Claim IDs: AC7-001–AC7-006.

## Mechanical decomposition

### Action Genes

- `ACT-392`: continuously control the airborne fighter to bring
  the chosen contact into the current attack view.
- `ACT-161`: use the currently selected standard missile with
  a separate press after selecting and acquiring the contact.
- Claim IDs: AC7-002, AC7-006.

### System Behaviour Genes

- `SYS-2368`: automatic acquisition requires the seeker and selected
  target container to coincide within usable range. A separate
  fire command can then send a guided missile toward the lock.
- `SYS-2369`: a launched missile empties one of the two readiness
  gauges. That gauge recovers in time without crediting new stock.
- `SYS-215`: resolve the flying shot and possible contact. Damage
  does not necessarily destroy the current target.
- Claim IDs: AC7-002, AC7-003, AC7-005.

### Constraint Genes

- `CON-578`: each standard launch spends from the bounded compatible
  reserve. Waiting for the gauge does not replenish that reserve.
- Claim IDs: AC7-003.

### Information Genes

- `INF-489`: use radar bearings, the target container and the lock
  cue to read the current flight and attack sector.
- `INF-805`: the required TGT mark remains distinguishable from
  the current selected contact and the red acquisition cue.
- Claim IDs: AC7-002, AC7-004.

### Objective Genes

- `OBJ-406`: complete the interception by getting destruction
  credit for the previously identified required bombers. With the
  last required bomber defeated, the sortie settles to a report.
- Claim IDs: AC7-004, AC7-005.

### Time Genes

- `TIM-003`: live flight and the countdown continue during target
  selection and attacks. Readiness can recover during that flight.
- Claim IDs: AC7-003, AC7-006.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Airborne with a visible mandatory bomber | Select that contact and compare its box with the other returns | The bomber carries TGT. Target selection alone is not confirmation of lock | AC7-001, AC7-002, AC7-004 |
| Selected contact in reach | Let the missile seeker and the target container coincide | The container changes to red, confirming the automatic lock | AC7-002 |
| Lock active, one launcher ready and at least one standard missile in stock | Press Circle once with standard missiles selected | Launch one guided missile. Stock decreases by one and one ready gauge empties | AC7-002, AC7-003 |
| One gauge empty while the mission continues | Wait for it to refill while retaining flight control | That launcher becomes ready again. Previously spent stock is not restored | AC7-003, AC7-006 |
| Missile has launched against a required target | Read whether contact, damage and destruction were credited | A surviving bomber still counts as a requirement. Launch or damage alone cannot clear the target | AC7-004, AC7-005 |
| Last required bomber remains alongside optional escorts | Defeat the last required bomber and follow the game result | The mission advances to replay and debrief. Escort clears are not required | AC7-004, AC7-005 |

## Strategic and experiential structure

The visible mission tag makes it possible to distinguish a useful
interception from an optional engagement. The acquisition cue then
answers a separate question about the current selected weapon.
Finally, the two readiness gauges show which shots are immediately
available while the reserve only counts what remains for the sortie.
Under this bookkeeping, a launch spends capacity before the outcome
can be known. A damage event does not yet justify leaving a required
contact.

## Replay and variation

Start the English base PS4 campaign on Normal. Use the F-16C and
stay on the standard missile line. After takeoff, note the active
target name, the required marker and the separate reserve and
readiness displays. Compare the selected bomber before and after
the lock cue. From a state with a ready launcher and available stock,
press Circle once. Check the reserve immediately and the gauge
when it recovers. Check whether the target is still present before
choosing another launch. Repeat on the required bombers as the
sortie continues, then observe the result after the last mandatory
defeat. The official HUD illustration shows 70 missiles in its
example; read the live count without assuming a fixed remaining
amount at any later point.

## Adjacent systems and history

A special weapon can have a different selection and acquisition
pattern. The in-mission replay and debrief also compute rewards
from other variables, including time and optional targets.
They do not replace the distinct conditions for acquiring, firing
and clearing the scoped mission. VR has separate missions.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-161, ACT-392 | Fly the current aircraft and commit a standard shot |
| System Behaviour | SYS-215, SYS-2368, SYS-2369 | Acquire single-target lock, resolve attacks and restore readiness |
| Constraint | CON-578 | Standard weapon spends from its finite reserve |
| Information | INF-489, INF-805 | Bearing, current lock and independent required-contact marker |
| Objective | OBJ-406 | Credit mandatory intercepts and the last target's mission transition |
| Time | TIM-003 | Approach, clock and rearming progress in real time |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `939` (`GAME-0001`–`GAME-0939`).
- Exact genome matches: none.
- Tied near matches: `GAME-0858` — Ace Combat 8: Wings of Theve (`7 / 11 = 0.636364`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Ace Combat 8: Wings of Theve (GAME-0858)](ace-combat-8-wings-of-theve.md) | ACT-161, ACT-392, CON-578, INF-489, OBJ-406, SYS-215, TIM-003 | Both scope directly controlled flight, resource-paid attacks, visible contacts and a credited mandatory intercept. Ace Combat 8 isolates one final reconnaissance aircraft after the drone phase. Charge Assault carries a marked bomber set and documents the regular weapon's automatic lock and readiness gauges separately. | Near, `0.636364`. |

## Taxonomy impact

- Add `SYS-2368` for automatic single-target seeker acquisition
  and `SYS-2369` for two rearming launch channels backed by finite
  stock. Add `INF-805` for the independent required-contact marker.
  See [Taxonomy Change 676](../../../research/taxonomy-changes/TAXONOMY_CHANGE_676.md).
- Reuse seven earlier genes. Existing game signatures are unchanged.

## Negative results

- `SYS-1434` requires a declared aim-held acquisition interval
  and delayed loss. The manual confirms seeker coincidence, with
  exact interval and lock-loss timing unverified.
- `SYS-2125` switches between different guided and direct weapons
  on one input. No such fallback rule was admitted here.
- `SYS-864` concerns reusable ability units. A charged weapon
  gauge does not replenish spent standard missiles.
- `INF-662` marks the final required hostile. Charge Assault
  shows the required status while several bombers remain.
- No verified combination is a proper subset of the signature.

## Delta summary

A visible marker identifies the required contact before firing.
Lock and readiness determine the current attack, while target
destruction and the final required credit are decided separately.

## New facts

- [Confirmed | Direct | High] The standard PS4 HUD shows compatible
  missile stock and separately rearming launcher gauges. The target
  container signals a valid lock before the fire command (AC7-002, AC7-003).
- [Observation | Corroborated | High] The debrief follows the required
  bomber set, with optional escorts outside the success predicate
  (AC7-004, AC7-005).

## New genes

- [Confirmed | Corroborated | High] Separate observable mechanics
  for automatic acquisition, stock-backed readiness and required
  target identity.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_676` adds
  the three boundaries above without changing older signatures.

## New questions

- What is the exact launcher refill interval for this loadout?
- Which later weapons change the acquisition or readiness rule?

## Next recommended game

- [Hypothesis | Limited | Medium] The World Ends with You,
  original English Nintendo DS release.
- Optimisation criterion: continue the approved platform and era rotation.
- Expected information gain: separate touch and directional choices
  in one Noise battle.
- Backlog impact: continue Selection 088 at its seventeenth game.

## Why this game

- [Hypothesis | Limited | Medium] Charge Assault places the resource
  debit and credited defeat in the same sortie with an independent,
  consistently identified mandatory target set.
