---
game_id: GAME-0853
slug: shenmue-ii
game_title: Shenmue II
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-107
    - ACT-341
  system:
    - SYS-1280
    - SYS-2246
  constraint: []
  information:
    - INF-179
    - INF-372
    - INF-393
    - INF-498
  objective:
    - OBJ-417
  time: []
---

# Game: Shenmue II — Wong's directions to Room 203

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The room number, button, landmarks and street names are parameters.

## Analysis scope

- Version / ruleset: the 2001 European commercial Dreamcast PAL
  release, Disc 1 in English-text Free Quest. The measured boundary is
  the quest scene after the bag recovery and the ensuing lodging route.
  Physical product code MK-51184-50. The captured disc hash, hardware
  and refresh mode are unverified.
- Structured target: PLAT-DREAMCAST. The official Steam link refers to
  Sega's later authorised re-release, outside the analysed release.
- Entry: Wong has returned Ryo's bag in Aberdeen. The cash is missing.
  Begin with Ryo showing the address and asking about Wan Chai.
  Observe the reply, hand-drawn map and subsequent Free Quest control.
- Primary decision loop: use the named quarter and inspect the drawing
  for landmarks on the current leg. Match the drawn turn and crossing to visible
  streets and travel through them. In Green Market, identify the
  lodging and hear Joy's recommendation. Complete the exchange at
  the counter, take the assigned key and go to the matching door.
- Positive terminal: the lodging exchange assigns room 203 and Ryo
  physically enters it. End at the first settlement in that room,
  before the return to the counter and the separate earnings inquiry.
- Included: registered address and notebook notes, the distinct route
  sketch and ordinary visual bearings, local movement and district
  crossing, the lodging conversation, the key and matching room.
- Excluded: the preceding theft, chase and free battle; optional pawn
  shop/photo visits, other guidance routes and optional map stands;
  rent collection, work, nightly sleep, later Disc 1 leads and ports.
  No claim that a phase-specific entrance closes at a given hour.
- Potential scoped modules: compare a missed-clue route or other arrival
  time with this admission; separately trace first earnings and the
  later apartment inquiry.
- Direct-play status: no personal Dreamcast or emulator execution, disc
  hash or input telemetry. The rule sequence was inspected as silent
  background frames of the European Dreamcast longplay, with the Sega
  booklet and Dreamcast play accounts. The capture's publisher lists
  an English-dub modification as a separate bonus. Audio was not played. No claim about the installed disc
  image is inferred from the displayed subtitles.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `SII-001` | Sega's 2001 Dreamcast title has a European retail edition. Disc 1 is the initial game disc, and Free Quest supports local movement, conditional action icons and a notebook. | Observation | Corroborated | High | P1, P2, P3. |
| `SII-002` | After receiving his bag, Ryo shows his address. Wong directs him to the Come Over Guest House in Green Market, draws a map and tells him Wan Chai is across King's Road. The game grants the item under Wong's name and displays the drawing in Ryo's hand. | Observation | Corroborated | High | W1 27:40–28:40, S1, S2. |
| `SII-003` | The drawing can be reopened during the relevant route. The position map is a different surface. Travel requires steering out through the physical zone connections past Pigeon Park, Queen's Street and King's Road. | Observation | Corroborated | High | P1 Free Quest and maps, W1 28:38–28:47 and 31:20–32:07, S1. |
| `SII-004` | Entering Green Market brings up the same sketch with an arrival-specific reminder. The drawn street diagram and guesthouse are already visible in Aberdeen. The route continues through the quarter to the guesthouse. Joy asks Ryo to mention her name there. | Observation | Corroborated | High | W1 32:08–32:19 and 32:40–33:44, S1, S2. |
| `SII-005` | Inside the guesthouse, Ryo invokes Joy’s advice. The host assigns room 203 and gives him the key. Ryo goes upstairs, opens the door marked 203, puts his bag away and resumes control before the separate rent conversation. | Observation | Corroborated | High | W1 35:10–37:02, S1, S2. |
| `SII-006` | The retained notes distinguish finding the lodging, the next day's meeting with Joy and the assigned room. The later rent and earnings lead is a distinct recorded stage. | Observation | Corroborated | High | P1 notebook, S3 pp. 30–33, S2, W1 34:54 and 37:18. |

## Basic data

- Release / origin: Sega AM2, Sega, 2001. European PAL retail
  Dreamcast edition. Catalogues disagree about the exact November
  day; the analysis depends only on product, region and year.
- Platform or physical form: original Dreamcast, retail Disc 1,
  English subtitles and interface. PC and console ports and other
  re-releases supply no evidence for this trace.
- Puzzle family: FAM-012. A retained clue lets the player navigate to
  an authored local interaction, which produces the next recorded
  investigation state.
- P1: [Sega's European Dreamcast booklet](https://manuals.plus/m/10bd1931de872f5bbbaec5ea09f6f2fefb460fdd1f55406c725d3c2d2cf6b346.pdf#page=3),
  English pp. 22–43 for Disc 1, Free Quest, conversation, the watch
  and compass, purchased maps, and the notebook.
- P2: [Sega Sammy Integrated Report 2018](https://www.segasammy.co.jp/cms/wp-content/uploads/pdf/en/ir/ssh_ar18e_web_1025.pdf#page=53),
  p. 51, for the original 2001 Dreamcast product distinct from the
  2018 re-release.
- P3: [European Dreamcast product and packaging record](https://www.vgcollect.com/item/17583),
  for region and commercial identification. Use the product code as
  an edition identifier, not an assertion about the filmed disc image.
- W1: [Spazbo4's European Dreamcast longplay](https://www.youtube.com/watch?v=nYsA8-3sIV4&t=1660s),
  uploaded by World of Longplays, December 11, 2023. Use the opening
  European run and visible action and text only.
- S1: [Crazyreyn's Dreamcast walkthrough](https://gamefaqs.gamespot.com/dreamcast/458064-shenmue-ii/faqs/26765),
  Disc 1 bag recovery, Come Over Guest House route and controls.
- S2: [etjester's Dreamcast walkthrough](https://gamefaqs.gamespot.com/dreamcast/458064-shenmue-ii/faqs/52892),
  Disc 1 scenes 7–10, through room assignment and the later rent discussion.
- S3: [PeterC138's Dreamcast notebook record](https://gamefaqs.gamespot.com/dreamcast/458064-shenmue-ii/faqs/72014),
  pages 30–33, distinguishing Dreamcast wording from Xbox.

## Mechanical decomposition

### State and objects

The lead starts once the recovered bag is back with Ryo, with the
original address still actionable. It carries a named destination,
one hand-drawn route with landmarks on both sides of the crossing, references in the notebook,
Ryo's current physical position and the assignment state for room
203. The ordinary minimap, when available, is a separate position
display. A sketch is not the room key.

### Actions and controls

Move through Free Quest geometry with the normal movement controls.
Use the context-sensitive icon to talk or address a local door.
The eligible sketch uses X; the same button can open the notebook
under ordinary context instead. The report does not assign both
outcomes to the same visible state.

### Rules, constraints and timing

Leave Aberdeen along the connected streets and cross King's Road
to the Green Market district in Wan Chai. Consult the same drawing when it resurfaces with the reminder
that the guesthouse is nearby. The market and guesthouse require ordinary traversal after the
clue is acquired. Enter the guesthouse and complete the host scene.
Open the assigned upstairs door. Route readiness and room
assignment are different states. The watch advances during town
travel, but this trace demonstrates no countdown failure or a
tested opening-hour boundary.

### Information and objectives

Read the given place, the relevant sketch, the current world view
and context icons to decide the next movement. The retained notebook
can be reviewed after the exchange and records the authored
successor information. Completion for this unit is reaching room
203 after check-in, with the broader address investigation still open.

## Reproducible transitions

| Before | Action | Observed or documented result | Claim |
| --- | --- | --- | --- |
| Bag recovered, address still being pursued | Complete the exchange with Wong | The guesthouse and its quarter are named. Wong's sketch is registered. | SII-002 |
| Back in Free Quest in Aberdeen | Inspect the sketch and compare it to the street | A drawn route shows the next physical leg. No automatic relocation occurs. | SII-003 |
| Aberdeen leg remains current | Travel past the park and cross King's Road | Ryo reaches the next district. Ryo checks the same map with a reminder about the last stretch. | SII-003, SII-004 |
| Green Market entered | Read the local drawing and approach the lodging | Joy gives advice on the same establishment. The outside encounter precedes check-in. | SII-004 |
| Guesthouse reached, no room assigned yet | Enter and complete the exchange at the desk | The host assigns room 203 and hands over the key. | SII-005 |
| Room assigned and key obtained | Reach the matching upstairs door and enter | The assigned room is reached and the game's room state settles. | SII-005, SII-006 |

## Strategic and experiential structure

The clue gives a direction, not transport. The player matches a
drawn layout to nearby streets, checks the handoff at the district
boundary and finds the correct frontage. Local conversations refine
the instructions, while the retained notebook and room assignment
prevent the player from depending on remembering spoken information.

## Replay and variation

Use Disc 1 and a new-game state with the same bag-return sequence.
Record the named clue, both legs, arrival and the room assignment
separately. A documented optional detour can add a photo reference;
it is not the prerequisite for getting the key. Approaching at a
different hour and approaching with different carried cash were
not compared. No universal restriction or necessity for those
untested paths is claimed.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-107`, `ACT-341` | Direct legs on foot, named advice, local entry. |
| System Behaviour | `SYS-1280`, `SYS-2246` | Retained notes and the arrival-triggered inspection of the same drawing. |
| Constraint | None | Exact monetary and opening-time predicates were not isolated here. |
| Information | `INF-179`, `INF-372`, `INF-393`, `INF-498` | Street view, active icons, notebook and a fixed partial sketch with compass bearings. |
| Objective | `OBJ-417` | Lodging clue becomes actual admission and arrival in room 203. |
| Time | None | A running clock is visible; no necessary countdown or wait is established. |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `852` (`GAME-0001`–`GAME-0852`).
- Exact genome matches: none.
- Tied near matches: `GAME-0485` — Shenmue (`7 / 22 = 0.318182`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0485` — Shenmue | `ACT-008`, `ACT-107`, `ACT-341`, `INF-179`, `INF-372`, `INF-393`, `SYS-1280`: local movement, inquiry, icons, visible surroundings and retained notes. | The sailors inquiry depends on clocked bar access and two scripted prompt encounters. This lead follows a fixed diagram shown again at the district boundary and needs arrival inside the room assigned during check-in. | Near, `0.318182` |

## Taxonomy impact

Reuse eight existing definitions. Add the arrival-triggered sketch inspection
and the lodging-to-assigned-room terminal as separate boundaries. See
[Taxonomy Change 593](../../../research/taxonomy-changes/TAXONOMY_CHANGE_593.md).

## Adjacent systems and history

Free Quest continues into jobs and the original address investigation.
The paid position maps, unrelated bag chase, general economy, waits
and save management are adjacent systems. The 2018 re-release is
labelled independently in the site link.

## Delta summary

The recovered bag's follow-up produces a portable direction clue.
The player uses it to reach and enter lodging, then reaches the room
allocated by the host.

## New facts

- The same hand-drawn route is shown in Aberdeen and after the Green Market crossing. The contextual reminder changes.
- Notebook entries and room access represent distinct kinds of progress.
- The room can be assigned before the separate earnings lead.

## New genes

- `SYS-2246` and `OBJ-417`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Two additions and eight reuses. Earlier signatures remain unchanged.

## Negative results

- No verified executable, save replay, inputs, or build-identical test.
- No immediate rental payment or daily time limit inferred as a
  prerequisite for entering room 203.
- No map-based teleport, live shortest-path solver, or route painting
  inferred from the authored drawing.

## Follow-up

Use an authenticated retail disc and retain the notebook, inventory
and clock across another arrival. Check what changes if the room is
approached before the reception exchange.
