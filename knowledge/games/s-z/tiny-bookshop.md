---
game_id: GAME-0944
slug: tiny-bookshop
game_title: "Tiny Bookshop"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-1096
    - ACT-1097
  system:
    - SYS-2375
  constraint:
    - CON-021
  information:
    - INF-806
  objective: []
  time: []
---

# Game: Tiny Bookshop — Recommend one book from the remaining stock

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Stock the shelf by genre before opening. When a reader asks for help,
compare their request with individual books still on the shelf and
offer one title. The reader's response determines whether it sells.

## Analysis scope

- Version / ruleset: full English Nintendo Switch download, released
  on 7 August 2025. Use the early recommendation system after it is
  introduced, with one fitted shelf. No build-specific tuning assumed.
- Structured analysis target: `PLAT-NINTENDO-SWITCH`. Nintendo lists
  this as a Switch title and reports consistent behaviour on Switch 2.
- Entry: before an early trading day at Café Liberté with the
  recommendation feature available, one shelf and stock in multiple
  genres. Establish the set of genres and copies stocked before opening.
- Exit: a walk-in reader's first chosen recommendation is accepted
  with a sale or rejected without the sale. The readout includes the
  customer response and the individual sale outcome.
- Primary decision loop: stock genre quantities, open one reader’s
  request, inspect available books, offer one title and observe whether
  the sale settles.
- Scope boundary: genre quantities, current shelf capacity and
  available books, the current reader's verbal request, per-title
  inspection, selection and reaction. Track earlier autonomous sales
  only insofar as they change the live shelf. Exclude missed request
  timing, exact bonus percentages and durations, numbered day
  assumptions, named character quests, decorations, seasonal goals,
  other platforms' inputs and long-term stock purchases.
- Direct-play status: no independent Switch session. Nintendo confirms
  the edition, and launch-period Switch accounts describe the inventory,
  recommendation interface and sale branches. A timestamped walkthrough
  identifies the early café tutorial as a replay location. Its platform
  is unspecified and it does not establish Switch-exclusive controls.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| TB-001 | The full Switch download was released August 7, 2025. Nintendo describes stocking distinct genres and recommending books to readers. | Confirmed | Direct | High | P1 |
| TB-002 | The fitted shelf bounds the number of copies. The bookseller chooses how many to stock per genre. Individual titles available to recommend come from the stock on the shelf when the request is addressed. | Confirmed | Corroborated | High | P1, S1, S2, S3 |
| TB-003 | A reader may ask for help. Open their prompt and inspect a title's author, subject through the blurb, genre and length alongside the reader's preferences before committing. | Confirmed | Corroborated | High | S1, S2, S3, S4 |
| TB-004 | The offer names one title from the open shelf. Even a book outside the requested stock genre can be offered. A favourable or neutral reaction can complete a sale. A negative reaction leaves the sale unmade. | Confirmed | Corroborated | High | P1, S1, S2 |
| TB-005 | An early documented tutorial at Café Liberté demonstrates a recommendation involving crime fiction followed by other customer requests. The stock and request pairings are examples. | Observation | Corroborated | Medium | S4, S5 |

## Basic data

- Release / origin: developed by neoludic games, published by Skystone
  Games. Full Switch download in August 2025.
- Platform: commercial Nintendo Switch release in English.
- Mechanical family: `FAM-013`, inventory and fixture dependencies.
  Offering a stocked object to an addressed reader tests its suitability,
  and changes the shelf and shop balance if a sale goes through.
- Primary sources:
  - **P1** [Nintendo eShop, Canadian English edition](https://www.nintendo.com/en-ca/store/products/tiny-bookshop-switch/),
    release date, platform, stocking and the premise of recommendations.
- Secondary sources:
  - **S1** [Switch It On Gaming, Nintendo Switch review, August 2025](https://switchitongaming.com/2025/08/17/tiny-bookshop-nintendo-switch-review/),
    limited shelf and current genre supply, alternate suggestions and
    customer reactions.
  - **S2** [Pure Nintendo, Nintendo Switch review](https://purenintendo.com/review-tiny-bookshop-nintendo-switch-2/),
    titled candidate data, ordinary autonomous purchasing and
    different reactions that settle a recommendation.
  - **S3** [GosuGamers, launch-edition review using Switch 2 compatibility](https://www.gosugamers.net/entertainment/news/77091-review-tiny-bookshop-is-the-cosiest-game-a-bookworm-can-play-in-2025),
    quantity-by-genre preparation versus later individual-title choice.
  - **S4** [Superealm recommendation guide](https://www.superealm.com/tiny-bookshop-guide-to-book-recommendations/),
    early tutorial, reading the request, inspecting candidates and
    offering a book. PC controls and later guide edits are out of scope.
  - **S5** [Gamer's Intuition chapter index](https://www.youtube.com/watch?v=L5A4izM1VVI&t=1274s),
    Café Liberté and the 21:14 tutorial cue. The public chapter summary
    is used as a route reference only.
- Claim IDs: TB-001–TB-005.

## Mechanical decomposition

### Action Genes

- `ACT-1096`: allocate shelf space by choosing the number of copies
  in genre categories. The title identities are not selected at stocking.
- `ACT-1097`: choose one individual title from the live shelf and
  submit it as a recommendation to the reader with the active request.
- Claim IDs: TB-002–TB-004.

### System Behaviour Genes

- `SYS-2375`: evaluate the proposed book against that reader's
  preferences. Accepted offers settle the sale. A negative response
  leaves the possible sale unrealised. Stocking matching genres alone
  does not settle this transaction.
- Claim IDs: TB-003, TB-004.

### Constraint Genes

- `CON-021`: the one fitted bookshelf has a fixed per-shelf
  copy capacity in the scoped day. Additional stock in one genre
  competes with other genres for those places.
- Claim IDs: TB-002.

### Information Genes

- `INF-806`: the request gives descriptive criteria. The inspectable
  shelf candidates show individual book metadata and a blurb before
  committing. Those are the visible clues for assessing suitability.
- Claim IDs: TB-003.

### Objective Genes

- No authored mandatory objective is asserted. Finishing the
  addressed sale attempt isolates the decision under study.

### Time Genes

- The trading day advances. The time to answer an unopened request
  and time behaviour inside the prompt are not part of this signature.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| One shelf is installed and multiple book genres are in reserve | Allocate space to at least two genres, choose the early café location and open the shop | A finite set of actual books is available for sale | TB-001, TB-002 |
| The store is serving walk-ins | Let ordinary sales proceed until a reader asks for guidance | Bought copies are no longer candidates. The current request supplies criteria beyond genre alone | TB-002, TB-003 |
| A request is open | Inspect a current title, read its blurb, category and length, then inspect another available title | The selection can be narrowed without offering either book | TB-003 |
| A plausible book remains | Recommend that title | A positive or neutral customer response can settle a sale of the recommended book | TB-004 |
| The preferred genre has sold out, or a plausible alternative is doubtful | In a separate request, recommend one available adjacent title | It may satisfy the reader, or trigger a negative response and no sale | TB-002, TB-004 |

## Strategic and experiential structure

Preparation chooses the breadth of a future choice set. The individual
decision is one level more specific: two books from the same genre
can differ in length, tone or subject. A reader can arrive after a
promising copy sold to an ordinary shopper. Compare the active request
with the current shelf, using the individual description before
committing a recommendation.

## Replay and variation

Use the full Switch edition with the recommendation feature available.
Begin an early trading day at Café Liberté, with one shelf. Note the
genre quantities before opening. Open one ordinary reader's request
and record its criteria, the inspected candidates and the reaction to
one committed title. Where possible, compare an early request that
has a plausible candidate with a later request after that genre
sells out. The walkthrough's first café recommendation includes a
crime-fiction prompt. Copy composition and future reader requests can
vary, so choose an actually available title for the replay.

## Adjacent systems and history

Visible decorations can alter expected clientele or sales. Named
characters have separate progression tasks. Buying boxes supplies
inventory for future days. The recommendation branch uses one current
reader under one current stock state, so none of those larger loops
is required to explain it.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-1096, ACT-1097 | Allocate genre counts and propose one live title |
| System Behaviour | SYS-2375 | Evaluate suitability and settle or forego its sale |
| Constraint | CON-021 | Bound shelf occupancy per installed shelf |
| Information | INF-806 | Read expressed preferences and inspect individual candidate metadata |
| Objective | None | Stop at the observed outcome for this reader |
| Time | None | Timing gates outside this choice are excluded |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `943` (`GAME-0001`–`GAME-0943`).
- Exact genome matches: none.
- Tied near matches: `GAME-0010` — Water Sort (`1 / 13 = 0.076923`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Water Sort (GAME-0010)](water-sort.md) | CON-021 | Each container has limited capacity. Water Sort constrains an individual pour by the exposed colours and solves a fixed arrangement. Tiny Bookshop uses capacity to stock a finite assortment whose individual items face a reader's request only after opening. | Near, `0.076923`. |

## Taxonomy impact

- Add `ACT-1096`, `ACT-1097`, `INF-806` and `SYS-2375`; reuse
  `CON-021`. See [Taxonomy Change 680](../../../research/taxonomy-changes/TAXONOMY_CHANGE_680.md).
- Earlier signatures remain unchanged.

## Negative results

- `ACT-091` is a carried-item delivery. This offer asks the reader
  to evaluate a book and can fail without any transfer.
- `ACT-219` is a committed exchange for a disclosed return.
  A proposed book is still subject to acceptance.
- `INF-688` concerns a textual clue and archived image candidates.
  Here prose and separate metadata describe the books' fit.
- `SYS-1603` retains a specimen and advances authored knowledge.
  On acceptance, the bookstore sale transfers a stocked copy.
- No verified combination is a proper subset of the signature.

## Delta summary

One decision changes the kinds of books that can be on the shelf.
The other reads a specific person's needs and offers a specific
remaining book. Acceptance or refusal settles whether that copy sells.

## New facts

- [Confirmed | Corroborated | High] Stocking operates on genre counts.
  An addressed recommendation operates on available titles (TB-002–TB-004).
- [Confirmed | Corroborated | High] The same shelf can support
  ordinary sales and discretionary recommendations with a rejection
  branch (TB-003, TB-004).

## New genes

- [Confirmed | Corroborated | High] Separate genre-quantity preparation,
  individual-book proposal, prospectively inspectable book information
  and suitability-based sale resolution.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_680` records
  four new boundaries and one reuse.

## New questions

- Which preference categories are evaluated strictly on Switch?
- How does recommendation timing differ between the unread bubble
  and the open inspection panel across full releases?

## Next recommended game

- [Hypothesis | Limited | Medium] Dragon Force, North American Sega Saturn.
- Optimisation criterion: preserve the approved platform and era rotation.
- Expected information gain: separate formation selection, command,
  troop engagement and credited battle outcome.
- Backlog impact: continue Selection 089 at its third game.

## Why this game

- [Hypothesis | Limited | Medium] A specific buyer and a finite shelf
  expose the difference between choosing a category mix and interpreting
  a particular reader's request.
