---
game_id: GAME-0877
slug: norco
game_title: NORCO
analysis_status: reviewed
reviewed: 2026-12-05
combination_ids: []
gene_ids:
  action:
    - ACT-107
    - ACT-1047
  system:
    - SYS-1280
    - SYS-2280
  constraint: []
  information:
    - INF-043
    - INF-571
  objective: []
  time:
    - TIM-002
---

# Game: NORCO — From Blue's thought to the Mausoleum

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
An inquiry adds a follow-up to the mind map. Reading it adds a
destination to the separate world map.

## Analysis scope

- Version / ruleset: English commercial Xbox One digital release,
  November 17, 2022, target `PLAT-XBOX-ONE`. Geography of Robots
  developed the game, and Raw Fury published it. Xbox product
  9NZFZXDRZQLR also serves other platforms. The original March
  computer launch is not the Xbox One launch.
- Packet: early Act 2, *Refinery Eyes*. Begin with Kay able to
  question Duck at Dimes and with Blue's profile already available
  from the initial inquiry. End when Kay enters the exterior
  scene labelled *Mausoleum Entrance* through the world map.
- Primary decision loop: ask Duck about Catherine's funeral, read
  the new thought in Blue's profile, check that it adds the
  Mausoleum, return to the world map and select that destination.
- Success: the map admits the Mausoleum as a selectable destination
  and Kay arrives in the corresponding exterior scene. This
  is local discovery and travel credit within the act.
- Included: authored inquiry, retained follow-up, separate
  mind-map and travel-map states, new destination feedback,
  geographic destination selection and self-paced progression.
- Excluded: initial appearance of Blue's profile, the rest of
  Duck's dialogue, the operation and exact prerequisites of the
  library drone terminal, retrieving the prybar, prying open
  the crypt, the ring and any achievement, later locations
  and other editions as ruleset targets.
- Direct-play status: no personal Xbox One session. Verified
  the console release with the developer's announcement and
  the Xbox Store. Inspected Game Pass and independent Steam
  video frames in the background without audio. The frames
  demonstrate the dialogue, thought and destination sequence.
  The Game Pass capture hardware, exact build and button stream
  remain unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| NOR-001 | NORCO's commercial Xbox One digital release became available November 17, 2022, distinct from the March PC launch. | Confirmed | Direct | High | P1 developer's dated notice and P2 Xbox Store platform listing. |
| NOR-002 | In the early Act 2 inquiry, Kay can ask Duck about Catherine's funeral. His reply enables a follow-up about Blue in the existing mind map. | Observation | Corroborated | High | G1, G2; W1 51:10–51:24 shows the question and response. |
| NOR-003 | Blue's profile is retrieved in the investigation graph, and the player selects the authored thought identifying the mausoleum. The expanded thought adds the named location and reports the addition. | Observation | Corroborated | High | W1 55:46–56:04 and W2 13:10–13:25; G1 and G2 identify the same thought. |
| NOR-004 | The geographic world map offers the newly registered marker separately. Choosing it is a second action after reading the thought. | Observation | Corroborated | High | W1 55:31–55:43 before the thought and 56:42–56:49 after it; W2 13:59 onward; G1 and G2. |
| NOR-005 | Selecting the map destination changes the active view to the Mausoleum entrance. There is no demonstrated steering or timer between selecting the marker and arriving. | Observation | Corroborated | High | W1 56:44–56:53; W2, G1 and G2. |
| NOR-006 | The bounded dialogue, thoughts and travel selection accept separate input without a visible deadline. Both recorded routes progress the library terminal before opening this thought. | Observation | Corroborated | High | W1 51:10–56:53; W2 around 12:20–14:40. The route order does not establish whether the terminal is a necessary gate. |

## Basic data

- P1: [Console launch note by NORCO developer Yuts](https://news.xbox.com/en-us/2022/11/17/norco-available-now-with-game-pass-on-xbox-one-xbox-series-xs-and-pc/).
  Announces Xbox One availability on November 17, 2022 and
  distinguishes it from the March computer release.
- P2: [NORCO Xbox Store product 9NZFZXDRZQLR](https://www.xbox.com/en-US/games/store/norco/9NZFZXDRZQLR).
  Establishes the Xbox One product coverage and company credits.
  The shared listing's March date describes the earlier launch;
  P1 establishes the console launch. The September prerelease
  announcement's projected October 20 date is not used as evidence
  of availability.
- W1: [The Welsh Hunter's NORCO Game Pass walkthrough](https://www.youtube.com/watch?v=LvPd2dJ4jYg&t=3070s).
  At about 51:10–51:24 Kay asks about the funeral and receives
  Duck's response. Around 55:31–55:43 the map is shown before the
  thought is opened. At 55:46–56:04 she selects Blue's mausoleum
  thought. At about 56:46 she highlights the named marker and
  around 56:51 the exterior appears. The recording is identified
  by distribution, with no exact Xbox hardware attribution.
- W2: [Steam achievement walkthrough, part 2](https://www.youtube.com/watch?v=MZ4uzKuWTKc&t=790s).
  Around 13:10–13:25 Blue's thought is selected and the screen
  confirms the Mausoleum addition. The walkthrough later uses
  that marker. This is a corroborating PC witness.
- G1: [Neoseeker, Act Two: Refinery Eyes](https://www.neoseeker.com/norco/walkthrough/Act_Two_-_Refinery_Eyes).
  Identifies the funeral question, the update under Blue and
  the independent world-map destination.
- G2: [The Walkthrough King, Act 2](https://www.walkthroughking.com/text/norco.aspx).
  Sequences Duck's investigation, the named thought and the map
  visit. It preserves the separation between the new destination
  and the later prybar interaction.
- Family: `FAM-012`. Acquiring and consulting a specific piece of
  knowledge changes the player's available destinations.

## Mechanical decomposition

### Action Genes

- `ACT-107` — Complete the offered inquiry about Catherine's
  funeral. The fact is available for later use in an authored
  investigation record. NOR-002–NOR-003.
- `ACT-1047` — Select a named, available geographic marker on
  the world map to enter the attached local scene. The command
  does not choose a walking step or an outgoing route edge.
  NOR-004–NOR-005.

### System Behaviour Genes

- `SYS-1280` — The authored inquiry registers a retained
  follow-up under Blue. Dialogue choice and later inspection
  play distinct roles. NOR-002–NOR-003.
- `SYS-2280` — Reading the newly available mausoleum thought
  adds that place to the selectable world-map set. This
  leaves the player in the current interface until a
  separate journey is chosen. NOR-003–NOR-005.
- Resolution order: ask, register available follow-up, read
  the thought, confirm destination registration, choose
  its world-map marker, then arrive.

### Constraint Genes

- None assigned separately. The observed map admission is
  represented by `SYS-2280`. The recording does not establish
  all predicates for the thought or for accessing the map.

### Information Genes

- `INF-043` — The regional map marks the available locations.
  Focusing the new marker shows the Mausoleum label before
  commitment. NOR-004–NOR-005.
- `INF-571` — The connected investigation graph exposes
  named profiles and related leads. Blue's recorded thought
  can be revealed and read from this graph. NOR-002–NOR-003.

### Objective Genes

- None assigned. The game acknowledges a destination and
  shows arrival. Arrival outside the Mausoleum does not by
  itself complete the ring task or the act.

### Time Genes

- `TIM-002` — The player advances question, thought and
  destination separately. A countdown or rule-changing
  automatic step is not visible in this exchange or map
  selection. NOR-005–NOR-006.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| Kay speaks to Duck about Catherine at Dimes | Ask whether he attended her funeral and advance his reply | A follow-up becomes available under Blue. The question does not move Kay. | NOR-002 |
| The authored thought is available, and the Mausoleum detour has not been registered | Open the mind map, select Blue and choose the mausoleum thought | The thought expands and the game confirms that the Mausoleum was added to the map. | NOR-003 |
| The destination has been registered; the player remains in the inquiry interface | Return to the separate world map and focus the new marker | The marker can be selected and the Mausoleum label identifies its target. | NOR-004 |
| The Mausoleum marker is selected as destination | Commit the map choice | The local exterior appears, labelled *Mausoleum Entrance*. Stop before the crypt. | NOR-005 |

## Strategic and experiential structure

The clue has two roles. Duck's reply gives Kay something to
follow up, while reading the particular thought commits the
place to the geographic map. The player can leave and revisit
the inquiry record before deciding where to travel. The
registration message makes it clear what changed.

## Replay and variation

W1 and W2 both move from the inquiry to the thought and the
geographic selection, with intervening activity in the library.
The mausoleum marker can be used on a later map opening, as
shown when the recorded route visits home in between.
The observations do not establish every optional conversation
required, exact eligibility for revisiting the destination in
later acts or whether the catalogue of map nodes is saved after
reloading at this specific point.

## Adjacent systems and history

The world map, mind map and drone terminal each present a
different interaction. The drone screen is used before this
thought in the recordings, but the destination confirmation
appears in the thought interface. No claim that the terminal
is a prerequisite independent of the observed order is made.
The prybar, crypt and ring are subsequent interactions.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-107`, `ACT-1047` | Funeral question and authored world-map destination |
| System Behaviour | `SYS-1280`, `SYS-2280` | Profile follow-up and registration in a second map |
| Constraint | None separately | Availability as observed before and after lead registration |
| Information | `INF-043`, `INF-571` | Named map markers and connected profile record |
| Objective | None | Geographic arrival is the analysis stop boundary |
| Time | `TIM-002` | Manual progression of thought and journey inputs |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `876` (`GAME-0001`–`GAME-0876`).
- Exact genome matches: none.
- Tied near matches: `GAME-0775` — Emio – The Smiling Man: Famicom Detective Club (`3 / 11 = 0.272727`).
- Supported combination subsets: none.
- Scan date: 2026-12-05.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0775` — Emio – The Smiling Man: Famicom Detective Club | `ACT-107`, `SYS-1280`, `TIM-002` | Both make a deliberate inquiry register facts and follow-ups at the player's pace. Emio's scoped episode uses its authored inquiry routine and settlement in successor access. In NORCO the player separately opens one thought to register a geographic destination and can choose that marker to arrive. | Near, `0.272727` |

## Taxonomy impact

[Taxonomy Change 616](../../../research/taxonomy-changes/TAXONOMY_CHANGE_616.md)
adds explicit transfer from a read lead to a world-map location
and a geographic marker action distinct from walking and route-edge choice.

## Delta summary

A thought can bridge an investigation interface and a navigation
interface. The player then chooses whether and when to visit.

## New facts

- NOR-002 identifies the funeral inquiry feeding Blue's follow-up.
- NOR-003 locates the destination credit at thought selection.
- NOR-004–NOR-005 establish marker availability followed by local arrival.

## New genes

- `ACT-1047`, `SYS-2280`.

## New combinations

- None. No verified proper subset matches the packet.

## Taxonomy changes

- Two additions and five reuses. See
  [Taxonomy Change 616](../../../research/taxonomy-changes/TAXONOMY_CHANGE_616.md).

## Negative results

- The two maps serve separate purposes. The clue view itself
  does not transport Kay.
- No conclusion about the necessity of the drone terminal,
  every way to expose Blue's thought or any exact controller input.
- Ring acquisition and act completion are outside the selected boundary.

## Follow-up

A direct Xbox One comparison before and after the funeral question
without operating the drone terminal would isolate additional
unlock prerequisites.
