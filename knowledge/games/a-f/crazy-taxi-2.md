---
game_id: GAME-0751
slug: crazy-taxi-2
game_title: "Crazy Taxi 2"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-290
    - ACT-308
  system:
    - SYS-320
    - SYS-365
    - SYS-1103
    - SYS-1104
    - SYS-2058
    - SYS-2059
    - SYS-2060
  constraint:
    - CON-700
    - CON-701
  information:
    - INF-408
  objective:
    - OBJ-002
  time:
    - TIM-003
---

# Game: Crazy Taxi 2 — settle the first group fare in Around Apple

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Driver, cab, addresses, marker colours, quoted fares and starting time are
instance parameters.

## Analysis scope

- Version / ruleset: original English commercial Sega Dreamcast disc,
  released in 2001, single player, standard controller. Select Around
  Apple and Play by Normal Rules. Use the rules documented by Sega's
  English booklet. The English-language footage does not establish
  the exact disc territory, revision or runtime. A second trace
  identifies Japanese software on a PAL Dreamcast at 60 Hz and
  corroborates transitions, not release identity.
- Structured analysis target: `PLAT-DREAMCAST` and the original
  Dreamcast disc in [platform metadata](../../platforms/games.json).
- Primary decision loop: approach a numbered waiting group, stop
  inside its pickup ring and wait for boarding. Follow the current
  destination cue through moving traffic. Hop or pass cars for
  qualifying tips when safe, stop in the green zone, and follow the
  new destination with the same group countdown. Collect the earned
  fare only after the last required stop.
- Entry and exit: start when the taxi is controllable on the early
  run with no passengers and the chosen numbered group available.
  In the main witness, take the first four-person group with
  Cinnamon. End once the last passenger leaves, the paid total
  settles, and the taxi can seek another customer. The separate
  two-person trace reproduces the same partial and final states.
- Included: steering, accelerator, braking, gear selection, the
  commanded Crazy Hop, road contact and traffic, group marker and
  stop zones, boarding wait and run-clock credit, a shared customer
  deadline, destination updates, passenger-scaled tips, collision-
  broken combos, all-stop payment, and the completed fare's money
  and promptness bonus. The cumulative total gives the local score
  objective. Compare failure at expiry as a documented branch.
- Excluded: an earlier or later independent solo fare, other routes,
  the full run and final licence, Small Apple, the fixed-duration
  modes, Crazy Pyramid, replay, online ranking, Rally Wheel and PSP
  Fare Wars. Exact collision thresholds, clock-credit formula and
  unobserved option settings are outside the claims.
- Potential scoped modules: a solo fare under the same rules, a
  fixed-time run and a named Crazy Pyramid driving challenge.
- Direct-play status: no personal Dreamcast, disc or emulator
  session. Sega's booklet was text-extracted and checked against
  two attributed recordings sampled in the background without sound.
  No physical keypress timing is inferred from the pictures.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| CT2-001 | This is Hitmaker and Sega's commercial 2001 Dreamcast sequel. Around Apple and Play by Normal Rules are distinct from Small Apple and the fixed-duration rules. | Confirmed | Corroborated | High | P1 pp. 5–7, 12; P2; W1 0:20–0:25 |
| CT2-002 | A complete stop in the group's ring commits the numbered group. The overall clock continues through boarding and visibly receives time before payment. On departure a separate customer countdown and destination arrows are visible. | Observation | Corroborated | High | P1 pp. 7–8, 10; W1 1:05–1:15; W2 0:34–0:40 |
| CT2-003 | After a timely marked stop an intermediate rider leaves, the route retargets and the remaining riders share the continuing customer deadline. The cumulative earnings stay unchanged until the final delivery. Drop-off briefly freezes the overall clock while control is unavailable. | Confirmed | Corroborated | High | P1 pp. 7–8, 10; W1 1:53–1:57, 2:14–2:19, 2:26–2:31; W2 1:12–1:16 |
| CT2-004 | Timely delivery of the final rider credits the group fare and any underlying pending earnings. When settlement is graded Speedy under Normal Rules the run clock can receive five more seconds. Expiry with any rider undelivered forfeits the fare by rule. No observed expiry of the selected group is claimed. | Observation | Corroborated | High | P1 pp. 10–12; W1 2:39–2:45; W2 1:25–1:31; W3 |
| CT2-005 | The taxicab can be made airborne by a hop command without a ramp. Qualifying near passes, aerial manoeuvres and drifts while carrying riders add pending tips. The number still aboard scales those tips, and hitting a car or object breaks the combo. | Observation | Corroborated | High | P1 pp. 2–4, 11; P2; W1 1:27–1:49, 2:33–2:41; W3 |
| CT2-006 | The main trip serves the botanic garden, the art museum, the factory and the university in the route shown by the game. A detour off the route can be recovered before the deadline. The second recording serves Burger King and then the supermarket. | Observation | Corroborated | High | W1 1:05–2:45; W2 0:34–1:31; P1 pp. 7–8 for the routing rule |

## Basic data

- Developer: Hitmaker. Publisher: Sega.
- Release: original commercial Dreamcast product, 2001.
- Target rules: Around Apple, Play by Normal Rules, one player.
- Evidence checked: 27 November 2026.

### Sources and limits

- P1. [Sega's original English Dreamcast booklet](https://www.digitpress.com/library/manuals/dreamcast/crazy_taxi_2.pdf),
  scan hosted by DigitPress, 17 PDF pages, SHA-256
  `f5ca9c0e892cdc67b7b4f9bb72be1600b0057dede10d4cd6595e92119c6fa929`.
  Printed pp. 2–4 and 6–12 establish inputs, customer marks,
  the drop-off rule and time bonuses.
- P2. [Hitmaker's historical series page, archived mirror](https://backup.segakore.fr/hitmaker/game/crazy_taxi/site/history.html).
  Distinguishes the 2001 Dreamcast original and the 2003 Japanese
  reissue, and names the newly introduced hop. Its date is for
  Japan and does not date the English disc by day.
- W1. [MrCoconuts64, Around Apple with Cinnamon](https://www.youtube.com/watch?v=U-oYFGbPFS4&t=60s).
  English screens show Normal Rules at 0:23 and the four-person
  trip at 1:05–2:45. The author names the Dreamcast title. Exact
  hardware and region are not established by the recording.
- W2. [Saturnochrome, Around Apple with Iceman](https://www.youtube.com/watch?v=p0K5JzF60Kc&t=34s).
  The author identifies original PAL hardware at 60 Hz with Japanese
  game software. The two-person trip at 0:34–1:31 is a behavioural
  cross-check rather than the English release target.
- W3. [Jeff Gerstmann's played Dreamcast review](https://www.gamespot.com/reviews/crazy-taxi-2-review/1900-2766530/).
  Independently describes a shared group deadline, full-group payment
  and scaling of tips by occupants. Exact timing and numerical
  engine formulas are beyond these sources.

## Mechanical decomposition

### Actions

- `ACT-290` gives a continuous steering, accelerator, brake and
  gear control surface for the dedicated taxi. Stopping in the
  correct location is as important as reaching it. CT2-002–004.
- `ACT-308` gives a separate vehicle jump command. Sega assigns
  Crazy Hop to Y on the standard controller. The car can leave
  a level road to clear a nearby obstruction, distinct from
  merely cresting a ramp. CT2-005.

### System behaviour

- `SYS-320` resolves steering, vehicle speed, ground contact and
  collisions. W1 runs onto grass, turns on the road and has to
  steer around traffic. No damage gauge is implied. CT2-002–006.
- `SYS-365` keeps cars and pedestrians moving in the live street.
  Traffic changes the safe line and opportunity for a near pass.
  CT2-003 and CT2-005.
- `SYS-1103` raises uncredited tips on qualifying driving tricks.
  Successive tips build a combo until a collision with an eligible
  body or object resets it. CT2-005.
- `SYS-1104` describes the final payment's separate promptness
  bonus. At W2's final stop a Speedy judgement adds five seconds
  to overall game time. There is also a remaining-time fare
  contribution in money. CT2-004.
- `SYS-2058` boards a marked group and creates one all-stop
  service instance. Each valid intermediate stop removes one
  rider, retargets the route and retains the unsettled fare.
  CT2-002–004.
- `SYS-2059` multiplies the individual pending tip event by the
  number of riders currently aboard. A successful intermediate
  stop reduces that count for later tricks. It does not by
  itself credit money to the paid total. CT2-003 and CT2-005.
- `SYS-2060` credits run time at boarding before any money is
  settled. W2 shows game time 44 on approach and 124 while
  boarding settles, with total earned still zero. W1 shows
  40 then 125. The values are readings, not the amount of a
  universal transition. CT2-002.

### Constraints

- `CON-700` checks a complete stop in the marked zone to board or
  unload. Passing through a green boundary does not itself pay.
  CT2-002–003.
- `CON-701` separates the local service deadline from the overall
  run limit. The local timer is shared by the still-active
  group; exhausting it forfeits the group fare. The global
  limit instead ends the run. CT2-003–004.

### Information, objective and time

- `INF-408` exposes customer marks, arrow guidance, both clocks,
  the pending fare, the earned total and the result grade. The
  group numeral counts riders, and the arrow is directional
  guidance rather than a prescribed street itinerary. CT2-002–006.
- `OBJ-002` rewards accumulating paid fare. The selected group
  is optional; the sequence is one contribution to the score
  and does not require an entire run or a licence threshold. CT2-004.
- `TIM-003` runs both active countdowns during driving. During
  boarding the overall clock continues despite unavailable steering.
  Sega documents a brief overall-clock stop during disembarkation.
  CT2-002–003.

## Reproducible transitions

| Entry | Decision or event | Settled successor | Evidence |
| --- | --- | --- | --- |
| Empty taxi approaches a numbered group. Total earned is zero. | Stop next to the group within its marked ring. | The group boards together. The overall timer rises before any payment. The destination and shared customer timer appear. | W1 1:05–1:15; W2 0:34–0:40 |
| Several riders aboard; the arrow points to the current address. | Take a road or a legal grass detour, avoiding traffic. Brake in the first green destination. | One rider gets out. The next address is active, and total earned stays zero. Control returns with the same unsettled group fare. | W1 1:43–1:57; W2 1:12–1:16 |
| The car carries fewer riders. Their remaining route continues. | Use a qualifying passing manoeuvre without a collision when it fits the deadline. | The manoeuvre changes pending tips; the rule uses the remaining onboard count, not the starting number. | P1 p. 11; W1 2:33–2:41 (visible late tips) |
| The last rider is still in the taxi and the customer timer is positive. | Stop in the final destination. | The game advances the paid total, clears the pending fare and returns the empty taxi to service. Both recordings show Speedy and the run-time bonus at settlement. | W1 2:39–2:45; W2 1:25–1:31 |
| Modelled alternative after an intermediate stop; one rider is still aboard. | Let the shared customer limit expire before the required last stop. | Forfeit this fare under the documented group rule. No timed-out version of the selected trip was observed. | P1 pp. 7 and 10 |

## Strategic and experiential structure

The cab can take a long group fare to gain a large early allowance, but
crediting money requires finishing every stop. Tips can be larger while
more riders remain, so a diversion has an opportunity cost under the same
deadline. The displayed address updates as the group is served, and the player
chooses how to reach it. These traces do not establish whether a stop
in a different order is accepted.

## Replay and variation

The four-person and two-person routes have different stops and displayed
times. They both retain the unpaid state after an intermediate delivery.
The manual establishes the available hop and tip rules. No exact grade
threshold beyond the displayed awards or universal starting time is inferred.
A missed final stop is a documented counterexample, not an observed outcome.

## Adjacent systems and history

The original Crazy Taxi shares independent clocks and one-stop service.
The sequel's separate map, challenges, and alternate modes need separate
scopes. A PSP compilation or later console title is neither the tested
edition nor evidence for its numbers.

## Normalised genome

- Action: ACT-290, ACT-308.
- System Behaviour: SYS-320, SYS-365, SYS-1103, SYS-1104, SYS-2058, SYS-2059, SYS-2060.
- Constraint: CON-700, CON-701.
- Information: INF-408.
- Objective: OBJ-002.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `750` (`GAME-0001`–`GAME-0750`).
- Exact genome matches: none.
- Tied near matches: `GAME-0415` — Crazy Taxi (`10 / 15 = 0.666667`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Crazy Taxi (GAME-0415)](crazy-taxi.md) | ACT-290, CON-700, CON-701, INF-408, OBJ-002, SYS-320, SYS-365, SYS-1103, SYS-1104, TIM-003 | Both commit service by stopping, keep local and overall clocks, reward risk with provisional tips and may extend overall time on a prompt paid delivery. The original comparison scope settles each passenger independently. The sequel packet retains multiple destinations and one unpaid amount, scales tricks by how many riders remain and has a separate commanded vehicle hop. | Near, `0.666667`. |

## Taxonomy impact

Admit SYS-2058 for shared deadline and all-stop settlement, SYS-2059
for scaling each pending tip by remaining passengers, and SYS-2060
for pre-settlement time credit. None changes an earlier game record.
See [TAXONOMY_CHANGE_494](../../../research/taxonomy-changes/TAXONOMY_CHANGE_494.md).

## Negative results

- An intermediate arrival does not pay part of the group fare, even
  though the planned next destination is available immediately afterward.
- The paid Speedy bonus and the boarding clock credit are separate
  events. The footage does not give a universal boarding-credit formula.
- The expiry rule is documented. Alternative stop order and handling
  at the exact simultaneous expiry and braking frame are unverified.

## Delta summary

Add the original Dreamcast group-fare packet through the banked result.

## New facts

- All assigned group stops share one deadline and settle one payment.
- The number still aboard determines the multiplier on an individual
  pending tip. The overall time credit can precede the paid result.

## New genes

SYS-2058, SYS-2059 and SYS-2060. Eleven definitions are reused.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

Three system behaviours under
[TAXONOMY_CHANGE_494](../../../research/taxonomy-changes/TAXONOMY_CHANGE_494.md).

## Next recommended game

Continue Selection 066 with WHAT THE GOLF? on iOS via Apple Arcade.

## Why this game

A paid trip now has intermediate destinations that matter without paying
individually. That makes the passenger count, accumulated tips and time
spent between stops matter in the same decision.

## Review status

Reviewed 2026-11-27. Exact disc revision, option values, button timing
and simultaneous-deadline ordering are unverified.
