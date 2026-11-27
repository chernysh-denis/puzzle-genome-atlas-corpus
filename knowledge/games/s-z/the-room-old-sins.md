---
game_id: GAME-0761
slug: the-room-old-sins
game_title: "The Room: Old Sins"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-085
    - ACT-087
    - ACT-959
  system:
    - SYS-112
    - SYS-2077
  constraint:
    - CON-136
  information:
    - INF-003
  objective: []
  time:
    - TIM-002
---

# Game: The Room: Old Sins — hold one spotlight contact and seat the other

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The attic, screwdriver, spring and contact geometry are parameters
of the first spotlight repair.

## Analysis scope

- Version / ruleset: commercial Android base game, released on Google
  Play on 19 April 2018. The lead recording is an attributed Android
  device capture with a German interface and visible physical touches.
  An independent English mobile trace corroborates the fixture.
  The exact installed builds are unverified.
- Structured analysis target: `PLAT-ANDROID`; see
  [platform metadata](../../platforms/games.json).
- Entry: in the opening attic tutorial, return to the dark spotlight
  with its rear access cover still closed and the screwdriver already
  in inventory. The earlier attempt to switch on the lamp is prior
  context, outside the packet.
- Primary decision loop: apply the screwdriver to the rear fastener
  and turn it; the cover swings away. Move the horizontal contact
  aside, raise the lower catch and hold it up with one touch. Move
  the other contact into it while maintaining the first touch.
  Watch the assembled contacts and the spotlight.
- Positive terminal: the contacts remain seated as the player lifts
  the fingers and the spotlight lights the dollhouse. Stop at the
  illuminated view, before operating the gate or entering the house.
- Negative branch: lifting the catch and releasing it before the
  other contact is seated lets it settle back down. The lamp stays
  dark and the exposed circuit is still available to solve.
- Included: compatible inventory use, a captive turn at the rear
  fastener, hinged exposure of the circuit, constrained sliding of
  contacts, sustained independent touches and the lit successor.
- Excluded: getting the screwdriver from the case, reading the book,
  the front gate, later eyepiece and scale shifts, actual entry into
  the Foyer, later rooms, cloud progress, platform gesture variants
  and exact build or touch-tolerance comparisons.
- Direct-play status: no personal Android installation or input.
  Fireproof's release notice, Play listing and commercial gameplay
  recordings were reviewed, including background frames without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| OSN-001 | Fireproof released the commercial Android base game on Google Play on 19 April 2018. The product's package is com.FireproofStudios.TheRoom4 and it has direct touch manipulation. | Confirmed | Corroborated | High | P1–P3; W1 |
| OSN-002 | Commit the existing screwdriver to the rear fixture and turn it in place. The hinged cover opens and exposes the prepared circuit, which was unavailable while covered. | Observation | Corroborated | High | W1 3:03–3:17; W2 1:55–2:05; G1–G2 |
| OSN-003 | With the top contact moved aside, lifting the lower catch without seating the top one does not close the circuit. The raised catch returns toward its separated pose upon release. | Observation | Corroborated | High | W1 3:25–3:34; G1–G2 |
| OSN-004 | Keep the lower catch raised while moving the upper contact into it. The Android player's two fingers overlap and can lift after the connection. The closed-circuit result remains in place for the transition. | Observation | Corroborated | High | W1 3:34–3:38; W2 2:06–2:10; G1–G2 |
| OSN-005 | The accepted contact connection turns on the lamp. The resulting beam reveals the dollhouse before any separate gate or eyepiece action. | Observation | Corroborated | High | W1 3:39–3:46; W2 2:11–2:18; G1–G2 |

## Basic data

- Developer and publisher: Fireproof Games, published under
  Fireproof Studios Ltd on Google Play.
- Release: commercial standalone Android product, 19 April 2018.
- Families: FAM-013 for the held tool applied to a typed fixture,
  FAM-017 for the ordered exposed mechanism, held preparation,
  stable connection and lit output.
- Sources checked 27 November 2026.

### Sources and limits

- P1. [Fireproof's April 19 Android release notice](https://www.fireproofgames.com/2018/04/out-now-on-android).
  Identifies the actual Google Play launch.
- P2. [Commercial Android product on Google Play](https://play.google.com/store/apps/details?id=com.FireproofStudios.TheRoom4).
  Identifies the package, provider, languages and touch interface.
  The current listing is not a capture of the initial binary.
- P3. [Fireproof's game page](https://www.fireproofgames.com/games/theroomoldsins).
  Describes the tactile attic dollhouse and the nested puzzle premise.
- W1. [Null 48's physical Android recording](https://www.youtube.com/watch?v=5UJgFVJpO8o&t=182s).
  Published November 2023 and attributed to Android, with a Xiaomi
  11T 5G and Android 13 specified in the production notes. The
  on-screen German tutorial is distinct from the device attribution.
  Installation revision and exact OS settings used for gameplay
  were not inspected. The failed one-finger lift and the successful
  two-finger operation are visible on the filmed screen.
- W2. [World of Mobile Games, independent English recording](https://www.youtube.com/watch?v=3Lo5SCLxF24&t=114s).
  The contact assembly and two touch indicators precede the visible
  light. The description links both commercial mobile stores, so
  this establishes the shared visible fixture behaviour without
  independently identifying the Android device or build.
- G1. [Gamezebo, tutorial and attic walkthrough](https://www.gamezebo.com/walkthroughs/the-room-old-sins-walkthrough-tutorial-and-attic/).
  Its firsthand route distinguishes applying and turning the tool,
  joining the two contacts with two fingers, and the lit result.
  Treat it as corroboration of the puzzle sequence.
- G2. [The Room Guide, Chapter 1](https://theroomguide.com/the-room-old-sins/chapter-1-foyer-room-old-sins/).
  Describes the upper-left preparation, held lower catch, mating
  move and successor. Its account does not establish a particular
  Android version.

## Mechanical decomposition

### Actions

- `ACT-087`: bring the held screwdriver from inventory to the
  compatible spotlight fastener. Its later rotation is separate.
  OSN-002.
- `ACT-085`: turn the screwdriver in the fixture and move the
  contacts along their fixed local guides. The player operates
  existing parts instead of selecting a result from a menu.
  OSN-002–OSN-004.
- `ACT-959`: keep the first touch on the raised catch while
  using a second touch to seat the other contact. Both contacts
  have independent controls. OSN-003–OSN-004.

### System behaviour

- `SYS-112`: the accepted rear fastener operation exposes a
  previously inaccessible mechanism. Completing its contact rule
  persistently changes the lamp and room view. OSN-002, OSN-005.
- `SYS-2077`: an independently raised catch returns towards
  its resting separation if released before seating. Correctly
  seating the guided contact retains the connection through
  release and hands off to the powered result. OSN-003–OSN-005.

### Constraints and information

- `CON-136`: fitting and turning the compatible tool opens the
  cover before the nested contacts are available. The accepted
  connection precedes the lit dollhouse state. OSN-002–OSN-005.
- `INF-003`: the two-part circuit is authored behind the closed
  cover. Exposure shows its existing parts and guides before the
  player manipulates either contact. OSN-002.

### Objectives and time

- `TIM-002`: the player chooses when to make each move. The
  catch's response follows release or connection rather than an
  independent running deadline. Holding two controls for one step
  does not create a stage timer. OSN-002–OSN-004.
- The terminal is a local powered fixture and newly visible object.
  No Foyer or chapter completion is attributed to the repair.

## Reproducible transitions

| From | Input | Observed successor | Evidence |
| --- | --- | --- | --- |
| Dark lamp, rear cover closed and screwdriver held | Fit the tool to the rear fixture and turn it | The cover opens at its hinge. The two contacts are exposed and the light remains off. | W1 3:03–3:17; W2 1:55–2:05 |
| Top contact moved away and lower catch free | Raise the lower contact, then let go before seating | The catch returns to the separated position. The circuit is exposed and still unpowered. | W1 3:25–3:34 |
| Contacts separated, lower catch reachable | Hold the catch up and slide the other contact into it | The contacts join while both touches are active and remain joined as the touches lift. | W1 3:34–3:38; W2 2:06–2:10 |
| Accepted connection | Observe visible output | The lamp lights and its beam reveals the dollhouse. The gate is still a separate later action. | W1 3:39–3:46; W2 2:11–2:18 |

## Strategic and experiential structure

First get access to the fixture and make room for the catch.
Treat the first hand's position as temporary until the second
contact has seated. A release before that event can be retried
with the same visible parts. The lamp's beam confirms the
connection more clearly than a momentary motion of the catch.

## Replay and variation

The same lid and accepted contact configuration are visible in
the German physical Android trace and English companion trace.
The cue language and action speed differ. The documented failure
is release before seating, without an exhaustive search over
every possible touch or every mobile build.

## Adjacent systems and history

The opened toolbox yields the screwdriver by an earlier action.
The iron gate, hidden eyepiece and dollhouse transition puzzle
are separate authored state chains after the light comes on.
There is no dependence on the later Windows port in this packet.

## Normalised genome

- Action: ACT-085, ACT-087, ACT-959.
- System Behaviour: SYS-112, SYS-2077.
- Constraint: CON-136.
- Information: INF-003.
- Objective: none separately isolated.
- Time: TIM-002.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `760` (`GAME-0001`–`GAME-0760`).
- Exact genome matches: none.
- Tied near matches: `GAME-0085` — The Room (`6 / 13 = 0.461538`); `GAME-0680` — Ghost Town (`6 / 13 = 0.461538`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [The Room (GAME-0085)](the-room.md) | ACT-085, ACT-087, CON-136, INF-003, SYS-112, TIM-002 | Both open captive mechanisms through typed tools and persistent prerequisites. The first Room reshapes an inventory key, then uses an optical layer and three aligned rings to unlatch a safe. The attic spotlight requires keeping a movable catch raised while seating the other contact. | Near, `0.461538`. |
| [Ghost Town (GAME-0680)](../g-l/ghost-town.md) | ACT-085, ACT-087, CON-136, INF-003, SYS-112, TIM-002 | Both use a tool-dependent exposed lamp assembly and finish with illumination. Ghost Town replaces a bulb, resets captive housing and rotation, then switches on a separately prepared beacon. Old Sins joins two existing contacts while one is held, and their connection produces the light. | Near, `0.461538`. |

## Taxonomy impact

Reuse six definitions and add the sustained independent manipulation
and the released-or-retained contact state. See
[TAXONOMY_CHANGE_504](../../../research/taxonomy-changes/TAXONOMY_CHANGE_504.md).

## Negative results

- Opening the cover does not by itself turn on the spotlight.
- Raising the lower contact and releasing it before the mating
  move is insufficient. No extra inventory part is consumed by it.
- There is no separate final power-control input after the
  accepted bridge in these witnesses.
- Revealing the dollhouse does not count as opening its iron gate
  or entering the Foyer.

## Delta summary

Add the attic spotlight repair from held screwdriver through the
opening and two-contact connection to the revealed dollhouse.

## New facts

- The lower catch rolls back from an unfinished lift. A second
  independently moved contact holds the completed configuration.
- A seated connection changes the visible output of the room
  before entry into the house.

## New genes

ACT-959 and SYS-2077.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

One action and one system behaviour. See
[TAXONOMY_CHANGE_504](../../../research/taxonomy-changes/TAXONOMY_CHANGE_504.md).

## Next recommended game

Continue Selection 067 with Dr. Mario 64 on the original
commercial Nintendo 64 cartridge.

## Why this game

The mechanism changes from a sequence of single-part operations
to a moment where preparing one part only works while another
is moved into place.

## Review status

Reviewed 2026-11-27. The lead commercial Android recording
preserves the rejected release and the successful connection.
The English mobile recording and contemporary guides corroborate
the transition. Exact build and touch tolerance remain unverified.
