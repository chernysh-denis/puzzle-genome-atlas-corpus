---
game_id: GAME-0923
slug: the-last-express
game_title: "The Last Express"
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-044
    - ACT-341
    - ACT-491
    - ACT-1081
  system:
    - SYS-2346
    - SYS-2347
  constraint: []
  information:
    - INF-179
    - INF-794
  objective:
    - OBJ-451
  time:
    - TIM-003
---

# Game: The Last Express — Schmidt's first appointment

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Reach the Green Car's first compartment ahead of a scheduled visitor.
Prepare Cath to take Tyler's place, then approach Schmidt while their
first business conversation is available.

## Analysis scope

- Version / ruleset: original English Brøderbund three-CD game running
  under MS-DOS, 1997. This analysis follows solo play in Chapter 1.
- Structured analysis target: `PLAT-DOS`. The first evening on the
  Orient Express, from boarding to the initial business exchange
  with August Schmidt.
- Primary decision loop: consult the running train's clock and occupants,
  reach Compartment 1, handle the visible scene before admitting
  anyone, and switch to Tyler's clean green jacket before contacting
  Schmidt. Use Schmidt's current location to seek the conversation.
- Entry and exit: start at the first controllable view from the
  Green Car platform after boarding, around 19:35 in the guide.
  End when the first business exchange with Schmidt resolves and
  Cath can continue aboard under Tyler's identity, or an early
  discovery ends that attempt.
- Included: selecting views and fixtures, the bed concealment route
  and its window alternative, the jacket swap, Schmidt's independently
  scheduled request and changing contact opportunity, speaking through
  the door, the contextual cursor and the documented egg-clock recovery.
- Excluded: later bed-making and the police stop in Epernay, later
  encounters with Schmidt, the passenger-list theft as a separate
  objective, optional inventory investigations, the equipment deal
  itself, fights, exact clock speed, full rewind-branch mechanics,
  the DotEmu Gold Edition, and the story after this exchange.
- Potential scoped module: test the later bed-making visit with the
  berth still occupied and compare the two documented interruptions.
- Direct-play status: no independent executable or CD-ROM session.
  Inspected background stills from an attributed original DOS CD-ROM
  recording and an independent original-PC recording. The latter's
  operating mode and both exact disc revisions remain unverified.
  The alternate and failed paths use the original manual and guide.
  The guide's times are in-world estimates, separate from video offsets.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| TLE-001 | The original game is Brøderbund's three-CD 1997 release with documented MS-DOS support. At the first playable scene Cath joins the Green Car and Compartment 1 is Tyler's. Movement and interaction use contextual click targets. | Confirmed | Corroborated | High | P1, P2, P3 PDF pp. 45–48, W1 2:45–4:50 |
| TLE-002 | Schmidt waits in the dining car for Tyler. Around 20:00, Schmidt's request can travel from headwaiter to trainmaster to Mertens, who takes it to the compartment between about 20:00 and 20:10. Mertens can discover the scene and end the attempt if Cath fails to reach it first. | Confirmed | Corroborated | High | P3 PDF pp. 48–50, P4 pp. 7–8 for the on-site delivery |
| TLE-003 | If Cath is inside, the speech cursor at the closed door lets him receive Mertens's message without admitting him. Nearby interaction availability changes with the visitor's presence and the addressed object. | Confirmed | Corroborated | High | P2 pp. 10–11, 13, P3 PDF p. 49, P4 pp. 7–8 |
| TLE-004 | Tyler can remain hidden in the closed berth or leave the compartment by the window. Handling him stains Cath's jacket. Choosing Tyler's green jacket changes Cath's appearance before the social exchange. The berth option remains discoverable during a later visit. | Confirmed | Corroborated | High | P3 PDF pp. 51–53, P4 pp. 7–8, W1 5:38–6:43, 7:47–8:02, W2 3:20–4:36 |
| TLE-005 | Cath can meet Schmidt after making the compartment safe for the immediate encounter and changing jackets. In the restaurant an unprepared greeting makes Cath identify himself and can send Schmidt to discover the scene. Schmidt also visits or waits in Compartment 1 and moves to his own compartment, offering other timed contact locations. | Confirmed | Corroborated | High | P3 PDF pp. 56–59, P4 pp. 9–12, W1 21:57–22:27, W2 9:15–10:19 |
| TLE-006 | The egg interface pauses the game and shows the story time. The manual describes selecting a retained earlier point and resuming with different actions. A premature ending returns there at an earlier point from which the cause can be changed. | Confirmed | Direct | High | P2 pp. 16–19 |

## Basic data

- Release / origin: Smoking Car Productions and Brøderbund, original
  English 1997 CD-ROM for MS-DOS.
- Mechanical family: `FAM-010`, real-time system pressure. The
  passenger's request pulls staff toward the very room Cath needs
  to reach first, and passenger availability changes while he prepares.
- Primary sources:
  - **P1** [Jordan Mechner's original game page](https://www.jordanmechner.com/en/games-movies/the-last-express/),
    identifies the 1997 original CD edition and its setting, and
    links to the legal PC edition separately from the remake.
  - **P2** [Brøderbund's original manual](https://www.mocagh.org/broderbund/lastexpress-manual.pdf),
    DOS installation, contextual pointer, unwieldy inventory
    items, egg clock, rewind and endings.
  - **P3** [Official strategy guide, Chapter 1](https://mocagh.org/broderbund/lastexpress-hintbook.pdf#page=45),
    the waiting passenger, staff relay, threatening arrival,
    documented alternatives and recognition branches.
  - **P4** [Jordan Mechner's linear screenplay](https://www.jordanmechner.com/downloads/library/tle-game-linearscreenplay.pdf#page=8),
    an authored example of speaking through the door, changing
    jackets and keeping the dinner appointment. It describes one
    narrative ordering. The guide supplies other game paths.
  - **W1** [1997 DOS CD-ROM walkthrough](https://www.youtube.com/watch?v=fWQyuaZYbrI&t=281s),
    reaches the room, uses the berth and changes jackets before
    the evening contact with Schmidt.
  - **W2** [Independent original PC walkthrough](https://www.youtube.com/watch?v=L0dLiSQmxfA&t=196s),
    resolves the compartment by the window alternative and
    records the restaurant conversation.
- Claim IDs: TLE-001–TLE-006.

## Mechanical decomposition

### Action Genes

- `ACT-008`: navigate the coach and cross between the
  Green Car, other cars and the dining room by directional clicks.
- `ACT-044`: from the egg clock, pick a retained earlier time
  and resume before the failed contact or discovery.
- `ACT-341`: address the compartment's door, berth and jacket
  by the contextually offered action.
- `ACT-491`: lift Tyler, carry him as the one held body and
  place him in the reachable opened berth. His presence remains
  discoverable there. This describes the berth path specifically.
- `ACT-1081`: select the speech cursor at the closed door to
  speak to the visitor while leaving the door closed.
- Claim IDs: TLE-001, TLE-003–TLE-006.

### System Behaviour Genes

- `SYS-2346`: a passenger's scheduled request propagates among
  mobile staff and produces a visit to Cath's current objective
  location regardless of his progress.
- `SYS-2347`: disturbing Tyler's body visibly stains the controlled
  character's clothing. The replacement removes the suspicious
  presentation and supports the authored impersonation branch.
- Claim IDs: TLE-002, TLE-004–TLE-005.

### Constraint Genes

- None admitted separately. The converging visit and contextual
  recognition outcomes belong to the relay and first-appointment
  objective. The timings are parameters of those rules.
- Claim IDs: TLE-002–TLE-005.

### Information Genes

- `INF-179`: the current view shows people, doors and the
  active interaction through the context-sensitive pointer.
- `INF-794`: the paused egg clock shows the current or selected
  retained story time, visibly distinct from the running carriage.
- Claim IDs: TLE-001, TLE-003, TLE-006.

### Objective Genes

- `OBJ-451`: prepare the room and the impersonation, then
  complete the context-sensitive meeting with Schmidt as Tyler.
- Claim IDs: TLE-002, TLE-004–TLE-005.

### Time Genes

- `TIM-003`: movement and local actions occur while Schmidt
  and staff follow their own schedule in the live scene.
- Claim IDs: TLE-002, TLE-005–TLE-006.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Cath has just boarded the Green Car | Traverse to Compartment 1 before the messenger | Cath gains control of the room and can address its scene before the visit | TLE-001–TLE-002 |
| Schmidt is still waiting for Tyler in the restaurant | The guide's timed request proceeds through the staff | Mertens arrives at Compartment 1 independently of whether Cath has reached it | TLE-002 |
| Cath is inside and Mertens knocks with the message | Click the speech interaction at the closed door | Cath hears where Schmidt is waiting without allowing Mertens into the room | TLE-003 |
| Tyler is still exposed in the room | Open the berth, lift Tyler and place him inside, then close the berth | The body remains hidden and discoverable there. Cath's worn jacket is stained | TLE-004 |
| The selected route has handled the body and Cath's jacket is stained | Select the clean green jacket hanging in the room | Cath presents Tyler's clothing before seeking the conversation | TLE-004–TLE-005 |
| Cath is prepared and Schmidt is available in the dining room | Address Schmidt in the restaurant | Their first business conversation plays and ordinary train control returns | TLE-005 |
| Cath has yet to prepare the room and impersonation | Speak to Schmidt early as described in the guide, or let Mertens reach Tyler first | Discovery can end the attempt. The manual's ending path restores an earlier egg-clock point | TLE-002, TLE-005–TLE-006 |

## Strategic and experiential structure

An early restaurant visit can have a worse outcome than the same
conversation after preparation. The invitation starts in the dining
room yet drives the messenger toward the Green Car. The player's
priority is to reach the room so that a knock can be answered from
inside, then prepare the role. Schmidt's first location is useful
only while he is there. Read the person and time together instead
of treating a visit to the dining car as sufficient.

## Replay and variation

From boarding, take the corridor to Compartment 1 and approach the
opened berth route as described by the guide. If Mertens knocks,
inspect the speech affordance without opening the door. Change jackets
and find Schmidt in the restaurant. The window route also reaches a
successful conversation in the second recording. The guide describes
a different later police consequence for that route outside this scope.
The manual's egg clock allows a replay at an earlier time if the
preparation is missed.

## Adjacent systems and history

The original manual distinguishes taking an ordinary item into
inventory from carrying an unwieldy object in the scene. The
compartment's later bed service is a separate schedule event with
different branching conditions. The historic Orient Express schedule
and the Gold Edition interface do not supply mechanical timing
for the original release.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-044, ACT-341, ACT-491, ACT-1081 | Travel, rewind, use fixtures, place the body and answer through the door |
| System Behaviour | SYS-2346, SYS-2347 | Relay a scheduled request and change social presentation after handling evidence |
| Constraint | — | No independent restriction isolated |
| Information | INF-179, INF-794 | Read the current scene and check retained story time on the paused clock |
| Objective | OBJ-451 | Reach the first business exchange under the prepared identity |
| Time | TIM-003 | Act while the train's roster moves on its own schedule |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `922` (`GAME-0001`–`GAME-0922`).
- Exact genome matches: none.
- Tied near matches: `GAME-0615` — Skate Story (`4 / 16 = 0.250000`); `GAME-0818` — Minecraft Dungeons II (`4 / 16 = 0.250000`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Skate Story (GAME-0615)](skate-story.md) | ACT-008, ACT-341, INF-179, TIM-003 | Both scopes require live movement, contextual fixtures and a visible local field. Skate Story's crests require a spatially qualified ollie before the portal opens. Cath must prepare a social role and find a moving passenger at the appropriate time. | Near, `0.250000`. |
| [Minecraft Dungeons II (GAME-0818)](../m-r/minecraft-dungeons-ii.md) | ACT-008, ACT-341, INF-179, TIM-003 | Both scopes use a changing visible field and addressed interactions. Minecraft Dungeons II binds progress to live combat, a fixture and clearing hostiles. Schmidt's encounter depends on a staff relay and the room and clothing presented when he is approached. | Near, `0.250000`. |

## Taxonomy impact

- Add `ACT-1081`, `SYS-2346`, `SYS-2347`, `INF-794` and `OBJ-451`.
  [Taxonomy Change 660](../../../research/taxonomy-changes/TAXONOMY_CHANGE_660.md)
  records the tested boundaries.
- Six existing genes reused. Existing signatures and combinations are unchanged.

## Negative results

- `SYS-1279` describes the clock opening and closing access to
  town actors and services. This episode's authored request explicitly
  passes through multiple staff members before the visit.
- `SYS-775` compares recognition against an observer's own witness
  history and role exceptions. Here the recorded interaction changes
  after handling evidence and swapping the stained clothing.
- `ACT-422` requires neutralising the actor whose outfit is acquired.
  Tyler is already dead at the start of the scoped room scene.
- `INF-461` describes a current watch and calendar for daily visits.
  The egg clock also presents a selected earlier state while paused.
- No verified combination is a proper subset of the scoped signature.

## Delta summary

An ordinary dinner invitation moves independently toward the
room the player needs to reach. The player can preserve the door
boundary during the first reply, then prepare an impersonated
conversation when the passenger is locally available.

## New facts

- [Confirmed | Corroborated | High] Schmidt's request is passed
  through three staff roles before the visit (TLE-002).
- [Confirmed | Corroborated | High] Reaching Schmidt early can
  lead to a different conversation and discovery (TLE-005).

## New genes

- [Observation | Corroborated | High] ACT-1081, SYS-2346, SYS-2347,
  INF-794 and OBJ-451.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] TAXONOMY_CHANGE_660.

## New questions

- What exact clock guards govern the initial relay after alternate early
  conversations?
- How does later bed service react if the conductor has previously
  received a reply through the compartment door?

## Next recommended game

- [Hypothesis | Limited | Medium] Card Shark, original macOS full release.
- Optimisation criterion: complete one card trick and trace the suspicion outcome.
- Expected information gain: distinguish the accuracy of a covert signal
  from observation and escalation.
- Backlog impact: finish Selection 086 in order.

## Why this game

- [Hypothesis | Limited | Medium] A bounded appointment separates the
  live schedule from the state that makes a conversation viable.
