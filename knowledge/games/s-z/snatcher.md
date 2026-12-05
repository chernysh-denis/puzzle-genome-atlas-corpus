---
game_id: GAME-0824
slug: snatcher
game_title: Snatcher
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-1005
    - ACT-1006
  system:
    - SYS-680
    - SYS-2196
  constraint:
    - CON-136
  information:
    - INF-711
  objective:
    - OBJ-404
  time: []
---

# Game: Snatcher

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: Konami's English North American retail Sega CD disc
  `T-95035`, the 1994-marked edition. Catalogues disagree about the precise
  first US shelf date. The identifier and English disc boundary take
  precedence over a day-level release claim. The recorded witness does not
  independently expose a disc hash or running revision.
- Structured analysis target: PLAT-SEGA-CD in
  `knowledge/platforms/games.json`. Use the ordinary gamepad and an Act 1
  state with the JUNKER ID and Gibson's house available.
- Entry: at Gibson's house, immediately after exiting the Turbocycle.
  Katrina has not opened the door and the study evidence is unregistered.
  Gibson's and Katrina's personnel facts may be read on Jordan beforehand.
- Primary decision loop: investigate the house and follow the new knock
  and conversation options. Show the carried ID and read Katrina's
  separate questions. Enter the age and the successive answers about
  her distinguishing mark, using the in-game file facts as a reference.
  Once admitted, move to the study, look at the desk to expose individual
  targets, then investigate the bottle to identify its contents and the
  shop on the sticker. Observe Metal Gear registering the obtained item.
- Exit: Metal Gear confirms it stored the investigated sunscreen and the
  study commands resume. Stop before the next independent evidence task
  or the backyard sequence.
- Included: context-sensitive menus and scene movement, distinguishable
  Look and Investigate operations, visible proof and successive numeric
  and alphabetic answers, observed acceptance, object-specific analysis
  and acquisition of the labelled bottle.
- Excluded: the route that first gets the ID and unlocks Gibson's house,
  the Jordan lookup operation itself, alternative answer spellings and
  exhaustive wrong-answer effects, the PC68 and disk, photograph and chess
  inquiries, the backyard and later cases, shooter and light-gun sequences,
  other regional ports, demos and modifications.
- Potential scoped modules: the headquarters disk retrieval and PC68
  playback, the informant call and password, and the factory escape.
- Direct-play status: no own session, disc dump or input testing.
  North American Sega CD hardware footage was sampled as muted background
  frames. The printed manual supports the command interaction and the
  written route corroborates the door and study investigation.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `SN-001` | Konami distributed an English North American Sega CD product with catalogue serial T-95035. The European disc has a separate serial. The 1994 disc marking is distinguished from the disputed exact shelf date. | Observation | Corroborated | High | P1 and P2, P3. Conflicting retail calendar detail is left unresolved. |
| `SN-002` | Investigating the house yields an entrance clue and exposes Knock; approaching and talking advances to a request for proof. Showing the held JUNKER ID acknowledges the identification and opens the question path, while the door is still closed. | Observation | Corroborated | High | W1 52:59–53:59, P1 command pages, S1 and S2. |
| `SN-003` | The first question submits an age with a numeric keypad. The second question requests the kind, shape and location of a mark in separate alphabetic entries. The demonstrated values are 55, BIRTHMARK, HEART and THIGH. Acceptance of the last answer opens the door and transitions to the interior. | Observation | Corroborated | High | W1 53:56–56:00, S1 and S2. Accepted aliases and internal token matching are not measured. |
| `SN-004` | Jordan's case-relevant dossiers can supply the answers. At the door the game refers back to that source. A completed lookup is not used here as a demonstrated flag prerequisite; the tested witness enters the correct answers and written guidance reports that guessing works. | Observation | Corroborated | High | P1 Jordan section, W1 54:22–54:31, S2 house section. |
| `SN-005` | In the study, looking at the desk makes the bottle and photograph addressable. Looking at the bottle describes its outside state. Investigating it identifies sunscreen and a shop sticker and culminates in the companion confirming storage. | Observation | Corroborated | High | W1 58:01–58:59, S2. The photograph and other study interactions are not needed to define this local terminal. |

## Basic data

- Release / origin: Konami.
- Puzzle family: FAM-012, knowledge and evidence progression. Facts from
  personnel records answer an access challenge and object examination
  then turns a visible bottle into a named retained lead.
- P1: [Konami's North American Sega CD instruction booklet, archived scan](https://r.mprd.se/Sega%20CD/Manuals/Snatcher%20%28U%29.pdf),
  menu and operation pages 20–25. Establishes the interface and Jordan.
- P2: [Sega CD release catalogue](https://gamefaqs.gamespot.com/segacd/563492-snatcher/data)
  and [Junker HQ disc identifier comparison](https://junkerhq.net/Snatcher/Sample98/).
  The original US disc serial distinguishes it from the EU and sample discs.
- P3: [Sega hardware archive for Mega-CD](https://www.sega.jp/history/hard/mega-cd/index.html).
  Establishes the add-on hardware and CD format.
- W1: [North American Sega CD hardware walkthrough](https://www.youtube.com/watch?v=a93maYZPhZw&t=3179s),
  attributed to マイリュック and reviewed as silent stills. The evidence window
  is 52:59 through the first stored bottle around 58:59, excluding optional
  conversation details.
- S1: [Chris Hoffman's Sega CD walkthrough](https://gamefaqs.gamespot.com/segacd/563492-snatcher/faqs/4594).
- S2: [Shotgunnova's Sega CD play guide](https://gamefaqs.gamespot.com/segacd/563492-snatcher/faqs/61949).
  Its comments on guessing and inventory supplement the successful path.
- Claim IDs: `SN-001`–`SN-005`.

## Mechanical decomposition

### Action Genes

- `ACT-1005` chooses an available contextual command and follows its
  submenu to an executable leaf. Investigation, knocking, talking,
  showing the card and moving to the study are handled by current menus.
  `SN-002`, `SN-005`.
- `ACT-1006` builds and submits a candidate answer in the current input
  palette. Age uses digits; the successive mark questions use letters.
  The typed entry is different from picking a displayed answer option.
  `SN-003`.

### System Behaviour Genes

- `SYS-680` converts the eligible desk and bottle inquiries into registered
  progress: sunscreen and its shop origin are identified and the physical
  clue is stored after examination. `SN-005`.
- `SYS-2196` acknowledges the already held credential and tests the
  separate answers in an authored order before allowing access.
  Showing the ID does not by itself change the occupied scene.
  `SN-002`–`SN-004`.

### Constraint Genes

- `CON-136` requires local discovery of the relevant addressable state.
  Investigating the house precedes the new Knock action and examining the
  desk makes the bottle an eligible target for separate investigation.
  `SN-002`, `SN-005`.

### Information Genes

- `INF-711` exposes the present contextual actions and their named
  targets, then updates the displayed set when the relevant scene
  discovery changes. Later or deeper targets are not all visible at
  entry. `SN-002`, `SN-005`.

### Objective Genes

- `OBJ-404` finishes the bounded local inquiry when the examined bottle's
  identity is known and Metal Gear confirms its acquisition as evidence.
  The door alone and the outside description of the bottle do not satisfy
  the same endpoint. `SN-005`.

### Time Genes

- The witnessed section resolves its actions and prompts on menu input.
  No independent deadline or automatic challenge timer was established.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| House exterior, before a knock is offered | Investigate House | The entrance is described and Knock appears. | A contextual action is exposed by inspection. | `SN-002` |
| Katrina requests proof through the door | Choose Possessions, Show and the JUNKER ID | Katrina recognises the ID and asks for Gibson's age. The scene is still outside. | Item presentation starts a separate knowledge check. | `SN-002`, `SN-003` |
| Age prompt and then mark prompts | Enter the accepted number and confirm each successive word | First the age is acknowledged; after the kind, shape and location pass, the door opens. | Access depends on ordered accepted answers. | `SN-003` |
| Study with a desk already shown | Look at the desk and then at the bottle | The bottle and photo become addressable; the bottle is described as full. | Looking exposes choices and gives a shallow reading. | `SN-005` |
| Bottle is exposed | Investigate the bottle and advance the response | Metal Gear identifies sunscreen, notes the shop's sticker and confirms storage. | Detailed examination gives a distinct retained lead. | `SN-005` |

## Strategic and experiential structure

Knock and Show are context choices. The credential gives Katrina reason to
continue questioning. Reading the personnel records supplies the needed
facts, and the different answer palettes distinguish factual recall from
ordinary menu navigation. In the study, the prompt and inventory state
make a later inquiry available. `SN-002`–`SN-005`.

## Replay and variation

Start from the specified Act 1 state and use the gamepad. The reviewed
witness answers the door prompts successfully. The written guide reports
that wrong answers can be retried; no independent retry count or timeout
was measured. A guess and a fact read on Jordan can yield the same accepted
entry. The deeper investigation changes what the player knows and carries.

## Normalised genome

| Type | Gene IDs |
| --- | --- |
| Action | `ACT-1005`, `ACT-1006` |
| System behaviour | `SYS-680`, `SYS-2196` |
| Constraint | `CON-136` |
| Information | `INF-711` |
| Objective | `OBJ-404` |
| Time | None |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `823` (`GAME-0001`–`GAME-0823`).
- Exact genome matches: none.
- Tied near matches: `GAME-0606` — The Séance of Blake Manor (`2 / 20 = 0.100000`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0606` — The Séance of Blake Manor | `CON-136` and `SYS-680`: earlier discoveries qualify later inquiry actions; examination builds authored investigation progress. | Blake Manor structures evidence through an accumulating investigation graph, conversations, and a fiction clock. Snatcher's bounded scene presents a credential, tests separate typed answers and credits a specific object after examining it through contextual menus. | Near, `0.100000` |

## Taxonomy impact

[Taxonomy Change 564](../../../research/taxonomy-changes/TAXONOMY_CHANGE_564.md)
adds the contextual command, answer entry, staged access check, menu
disclosure and credited object outcome. Two active definitions are reused.

## Adjacent systems and history

The PC68 readout, photograph and chess piece become other study leads.
The inspected bottle is enough to observe the distinct item registration.
The game later brings the shop and its other uses into the investigation.

## Delta summary

## New facts

- [Observation | Corroborated | High] The ID produces questions before
  access to the house. A numeric entry and a run of alphabetic entries
  settle separate questions.
- [Observation | Corroborated | High] Looking at a desk exposes targets.
  The subsequent investigation of the bottle identifies and stores it.

## New genes

- `ACT-1005`, `ACT-1006`, `INF-711`, `OBJ-404`, `SYS-2196`.

## New combinations

- None.

## Taxonomy changes

- [Taxonomy Change 564](../../../research/taxonomy-changes/TAXONOMY_CHANGE_564.md).

## Negative results

- [Observation | Direct | High] The recognised credential and age answer
  still leave the door closed. `SN-002`, `SN-003`.
- [Observation | Direct | High] The bottle's shallow description is
  distinct from the credited investigation result. `SN-005`.

## Follow-up

- Continue [Selection 075](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_075.md)
  with `GAME-0825`, Islands of Insight in Windows Steam offline mode.
