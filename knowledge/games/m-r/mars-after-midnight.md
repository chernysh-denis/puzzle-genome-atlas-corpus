---
game_id: GAME-0845
slug: mars-after-midnight
game_title: Mars After Midnight
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-1023
    - ACT-1024
    - ACT-1025
    - ACT-1026
  system:
    - SYS-2234
    - SYS-2235
  constraint:
    - CON-021
    - CON-946
  information:
    - INF-003
    - INF-732
    - INF-733
  objective:
    - OBJ-411
  time: []
---

# Game: Mars After Midnight

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: original English commercial Playdate Catalog
  release, first published March 12, 2024. The near-launch capture
  identifies the Catalog product. Its binary revision is unknown.
- Structured target: PLAT-PLAYDATE, single-player. Scope the first
  Cyclops Anger Management session. The door instruction, table
  lesson and attended session belong to the same opening shift.
- Entry: the operator reaches the inside of the door with the
  illustrated admission rules and the first shutter instruction.
- Primary decision loop: at the knock, lift the viewing shutter
  and look around the same face. Compare its visible eyes and
  expression against the pictured rule. Hold A to invite or lower
  the shutter to reject. After a guest uses the table, collect the
  dishes and food into liftable groups. Sweep the exposed surface
  and restore the working arrangement to the wall reference.
- Exit: the room has completed the session, the departing
  attendees pass the help-assessment counter, and the game shows
  its clear screen before the next session is selected.
- Included: inspection versus admission, selective sightline, the
  first posted trait check, optional food stop, lifted dish
  groups, crank-operated sweep, reference arrangement, displayed
  room capacity and distinct refreshment and help contributions.
- Excluded: prerelease demos, later session rules and gadgets,
  planning and poster budgets, cartridge pricing, nightly
  population optimisation, untested iris counts, exact waiting
  times, inferred spawn schedules and exact credit formulas.
- Potential scoped modules: compare a wrong invitation with a
  correct one on the same released build, then compare service
  with identical food and different table readiness.
- Direct-play status: no personal Playdate session, raw button
  capture or matched executable. The Catalog, press kit and
  release-day post anchor the release. Two English recordings
  were inspected silently in the background. The opening
  tutorial and settled outcome are traced in W1; W2
  corroborates the shipped screening and work loop
  in a later session. Independent hands-on notes corroborate
  the cleaning sequence and its connection to refreshment tips.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `MA-001` | The commercial single-player Playdate Catalog release dates to March 12, 2024. The ship supports D-pad, buttons and crank. | Observation | Corroborated | High | P1, P2, P3, P5. |
| `MA-002` | The opening sign pictures a frowning one-eyed face and crosses out two eyes and a smile. The shutter's reveal and the directional change of view expose parts of the same visitor. | Observation | Corroborated | High | P4 window design, W1 3:47–3:59 and 4:27–4:39, S1. |
| `MA-003` | The two-eyed caller is rejected by winding the shutter down. The next caller can be invited by holding A at the open hatch. The inspection and admission states are distinct. | Observation | Corroborated | High | W1 4:39–4:55, W2 later door checks, S1. |
| `MA-004` | A guest may help themselves to pie. Afterward the left tentacle has its own B lift/drop and the right its own A lift/drop. Dishes can be consolidated and raised in two groups. | Observation | Corroborated | High | P4 service loop, W1 5:06–5:26 and 6:04–7:13, S1. |
| `MA-005` | The table lesson asks for the loads to be lifted together before the crank sweeper appears. After the sweep, the diagram supplies a separate placement target for the plates, pie and utensils. | Observation | Corroborated | High | W1 7:09–7:58, S1. |
| `MA-006` | A departing table-service guest can give a refreshment contribution before taking their place in the room. The room displays occupied places over capacity. The late status shows five of six before the session phase. | Observation | Corroborated | High | W1 5:38–5:50, 9:03–9:15 and 13:20–13:42, S1. |
| `MA-007` | The room changes to an in-progress session and later asks for donations. Attendees pass the help-assessment counter before the session clear. This is distinct from paying for the refreshments. | Observation | Direct | High | W1 13:34–13:44 and 14:24–15:20. |

## Basic data

- Release / origin: created by Lucas Pope, published by 3909 LLC
  on March 12, 2024, distributed through Panic's Playdate Catalog.
- Platform or physical form: native handheld, single-player.
  The software response to crank input is scoped. The exact
  input angles and binary revision of the captures are unknown.
- Puzzle family: state transformation and ordered dependency
  sequencing. Screen the visitor by posted traits, then change
  the tabletop layout to free the cleaning pass and restore it.
- Primary sources:
  - P1: [Playdate Catalog](https://play.date/games/mars-after-midnight/),
    for publication date, product identity and advertised inputs.
  - P2: [Lucas Pope and 3909 press kit](https://www.marsaftermidnight.com/presskit/),
    for authorship, platform, single-player scope and release.
  - P3: [Panic's release-day announcement](https://news.play.date/news/mars-after-midnight/),
    for the commercial Catalog release.
  - P4: [Playdate Podcast episode 29 transcript](https://podcast.play.date/episodes/s01e29/transcript/),
    for Pope's explanation of inspecting a face, table service and
    the cleaning loop. The interview was recorded before release,
    so shipped outcomes use the dated captures.
  - P5: [Panic's Playdate hardware description](https://play.date/),
    for the handheld display and physical crank.
- Shipped gameplay witnesses:
  - W1: [andoink, March 15, 2024, opening session](https://www.youtube.com/watch?v=3FJ3O7-KpYw&t=199s).
    Check 3:47–5:26 for the sign, rejection and pie service;
    6:04–7:58 for the tabletop lesson; 13:20–15:20 for session
    state and settlement. Livestream frame evidence without audio.
  - W2: [Crazy Burger, March 15, 2024](https://www.youtube.com/watch?v=YlfHvXj9v0s&t=337s).
    Catalog and commercial game. Its later topic illustrates the
    same shutter and table context. It supplies no evidence for
    the opening visitor predicates or final tally.
- Independent hands-on corroboration:
  - S1: [Adrian Hon, March 19, 2024](https://mssv.net/2024/03/19/mars-after-midnight/),
    for the shipped sequence of crank, invite or reject, cleanup,
    layout and the refreshment contribution.

## Mechanical decomposition

### Action Genes

- `ACT-1023`: rotate the crank to expose more or less of the
  visitor while retaining the closed entrance. `MA-002`, `MA-003`.
- `ACT-1024`: hold the invite or close the inspection shutter.
  These inputs commit different terminal outcomes for the
  presented caller. `MA-003`.
- `ACT-1025`: lift or set down separate selected loads with each
  tentacle. One can hold its load while the other rearranges
  support. `MA-004`.
- `ACT-1026`: while the objects are lifted clear, crank the
  sweeper across the exposed surface. `MA-004`, `MA-005`.

### System Genes

- `SYS-2234`: accepted guests may take food autonomously and
  leave depletion, displaced objects and crumbs. `MA-004`, `MA-006`.
- `SYS-2235`: the refreshments and the later session each
  have their own contribution step. Suitable table service
  and help from the meeting have separate roles. `MA-006`, `MA-007`.

### Constraint Genes

- `CON-021`: the session room reports a bounded local capacity,
  with a visible denominator of six. Five occupied places
  are shown before the in-progress state. The trace does not
  establish a capacity-triggered closing rule. `MA-006`.
- `CON-946`: the posted trait predicates together define a
  fitting visitor. The invite control can be used before
  correct classification has been established. `MA-002`, `MA-003`.

### Information Genes

- `INF-003`: the present caller is concealed behind the
  lowered shutter until the operator reveals the face. `MA-002`.
- `INF-732`: the pictograms show matching and nonmatching
  faces. Directional viewing can resolve a cropped trait
  while the visitor remains the same. `MA-002`, `MA-003`.
- `INF-733`: visible crumbs and item locations expose the
  table's present state. A separate wall diagram provides
  the target positions. `MA-005`, `MA-006`.

### Objective Genes

- `OBJ-411`: conduct the advertised meeting through settlement.
  The help result follows the meeting itself. `MA-006`, `MA-007`.

### Time Genes

No time gene is assigned. The observed progression from a knock
through the session does not establish a timer, a real-time
admission cutoff or a fixed per-action time charge.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Shutter down with the rule card visible | Turn the crank | The view opens without admitting a caller | Inspection and invitation are different states | `MA-002` |
| First caller outside the open shutter | Look down and back up, then lower the shutter | The caller has two eyes; the next caller is presented separately | View changes support an explicit rejection | `MA-002`, `MA-003` |
| Frowning cyclops visible outside | Hold A | The guest can enter and visit the pie table | Admission commits separately from visual access | `MA-003`, `MA-004` |
| Dirty table with displaced dish groups | Lift and rearrange separately with B and A | Both movable loads can be held clear together | Each hand has its own held state and release | `MA-004`, `MA-005` |
| Loads raised over the residue | Sweep with the crank, then use the wall reference | Crumbs clear and dish placement remains to be restored | The sweep and layout completion are different tasks | `MA-005` |
| Late check-in shows five of six in the room | Continue the witnessed session | Session in progress, donation request, help counter, clear | Registration and refreshment responses precede the help assessment | `MA-006`, `MA-007` |

## Strategic and experiential structure

A closed shutter hides the relevant face even after a knock.
Revealing it gives information without committing a wrong
invitation. After an invitation, an unattended food stop can
change the table before the operator acts again. Restoring
service requires both temporarily lifting or stacking items
and returning them to the prescribed arrangement after a
sweep. Cleaning mainly affects the service leg; selecting
people for the appropriate meeting affects the help leg.

## Replay and variation

- Inspect versus admit is reproducible from the first door
  lesson. The two-eyed rejection and qualifying invitation
  provide two observed paths in the same session.
- The full original build could test falsely admitting a
  smiling cyclops, delaying an answer during cleanup and
  replaying a dirty-table visit. Those controls were unavailable.
- Later topics offer different eligibility conditions and
  equipment. Their individual rules remain outside this record.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-1023`–`ACT-1026` | shutter, binary disposition, two independent loads and separate sweep |
| System | `SYS-2234`, `SYS-2235` | self-service changes the table; contributions settle at two stages |
| Constraint | `CON-021`, `CON-946` | announced capacity and joint traits for the session |
| Information | `INF-003`, `INF-732`, `INF-733` | concealed caller, pictograms and sightline, current and target table |
| Objective | `OBJ-411` | finish the meeting and reach its help assessment |
| Time | None assigned | no confirmed clock governing admission |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `844` (`GAME-0001`–`GAME-0844`).
- Exact genome matches: none.
- Tied near matches: `GAME-0748` — UFO 50 (`1 / 17 = 0.058824`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0748` — UFO 50 | `INF-003`: relevant contents are concealed until a reveal. | The scoped Barbuta opening in UFO 50 conceals a floor-triggered ceiling trap that can be avoided by jumping. The Playdate shift inspects traits before committing an invitation or rejection and restoring a service surface. | Near, `0.058824` |

Papers, Please is a thematic comparison because both put an
admission decision in the player's hands. Its document marking,
delayed citation and work clock have different operational boundaries.

## Taxonomy impact

Reuse two definitions. Add ten for the separate shutter and invite,
two manipulations, autonomous table-service consequences, staged
contributions, visitor qualification, visibility and layout cues,
and the meeting's settlement. See
[TAXONOMY_CHANGE_585](../../../research/taxonomy-changes/TAXONOMY_CHANGE_585.md).

## Adjacent systems and history

The physical Playdate crank serves as an aperture control at the
door and as a cleaning control at the table. The broader game
also lets the operator select topics, locations and refreshments,
creating rules that have to be studied on their own shifts.

## Delta summary

Record the commercial Playdate introduction through its settled first
session, including new platform identity and bilingual presentation.

## New facts

- The playable screening view reveals the visitor. The player still
  chooses separate invitation and rejection commands.
- Cleanup combines two independent loads, a sweep and a target
  arrangement. The help counter appears after the meeting itself.

## New genes

- `ACT-1023`–`ACT-1026`, `SYS-2234`, `SYS-2235`,
  `CON-946`, `INF-732`, `INF-733` and `OBJ-411`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Add ten scoped boundaries. Prior definitions and game signatures
  are preserved.

## Negative results

- No direct Playdate session or authentication of the capture
  executable or raw inputs.
- No attempted invalid invitation, deliberate service comparison,
  additional iris-count case or evidence for the exact arrival and
  accounting formulas. The recorded room capacity is not the
  measured closing trigger.

## Follow-up

Replay two otherwise identical opening sessions with a different
visitor verdict or table condition and compare the separate results.
