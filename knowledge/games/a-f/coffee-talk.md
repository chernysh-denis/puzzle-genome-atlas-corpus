---
game_id: GAME-0831
slug: coffee-talk
game_title: Coffee Talk
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-446
    - ACT-1009
  system:
    - SYS-2200
  constraint: []
  information:
    - INF-716
    - INF-717
  objective:
    - OBJ-407
  time: []
---

# Game: Coffee Talk

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: the commercial English Nintendo
  Switch download edition released January 29, 2020,
  identified by Nintendo UK's listing for eShop product
  70010000019678. The release-period Switch recording
  shows English text and Switch controller prompts.
  Its regional SKU and exact executable version are
  unverified.
- Structured target: PLAT-NINTENDO-SWITCH, Story mode
  of the original Coffee Talk on the commercial release.
- Entry: September 22, the opening story day, after Lua
  has left the café and Baileys asks for his second
  drink. He wants a green tea latte and the brew
  interface presents a fresh composition.
- Primary decision loop: read Baileys's named order
  and consult Brewpad if needed. Select green tea in
  the first slot, then milk in each of the other two.
  The pending slots and flavour bars are visible
  before selecting Brew. Inspect the prepared cup,
  optionally add a foam mark, and explicitly serve it.
- Exit: Baileys has received the cup and thanks the
  barista. Stop before the rest of the conversation
  and the next order.
- Included: the open request, recipe reference, staged
  ordered ingredients, attribute feedback, the brew
  commit, decorative milk application and the witnessed
  serving and reply.
- Excluded: Baileys's preceding cappuccino, later
  relationship or ending flags, negative service
  branches, attempted discard limits, alternate
  recipes, the demo, other platforms and later Coffee
  Talk games.
- Potential scoped modules: a same-order comparison
  between a matched and mismatched cup, or an isolated
  experiment in the standalone brew challenge.
- Direct-play status: no personal Switch session,
  installed-package inspection or controller trace.
  The attributed Switch recording was examined as
  silent frames in the background. Nintendo and
  Toge Productions establish the release and central
  service rule. Two published player guides corroborate
  the opening order and the three-ingredient recipe.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `CT-001` | Nintendo lists a commercial Nintendo Switch download dated January 29, 2020, with English support. The release-period witness labels its gameplay as Nintendo Switch. | Observation | Corroborated | High | P1, W1 description and visible controls |
| `CT-002` | During his second order on the opening day, Baileys asks for a green tea latte. The line stays readable above the waiting customer during drink composition. | Observation | Corroborated | High | W1 23:11–23:28, R1 day 1 |
| `CT-003` | Brewpad shows the named drink beside green tea, milk and milk. Consulting the entry leaves the brew slots unfilled. | Observation | Corroborated | High | W1 23:27–23:51, R2 green-tea section |
| `CT-004` | Start with green tea in the base slot and assign milk to both following slots. Before brewing, the active slots and the Warm, Cool, Sweet and Bitter bars are visible and respond to staged choices. Brew acts on the completed composition. | Observation | Corroborated | High | W1 23:33–24:02, R1 and R2 recipe |
| `CT-005` | The brew presents a green cup. A separate decoration view has a milk-pour action, moves the application cursor and adds white material to the existing surface before service. | Observation | Direct | High | W1 24:02–24:25, controller legend and changing surface |
| `CT-006` | After the explicit serve action the scene shows the barista presenting the named cup. Baileys raises it, takes a sip and thanks the barista. The developer identifies service as a means of choosing narrative outcomes. | Observation | Corroborated | High | W1 24:23–24:33, P2, R1 |

## Basic data

- Origin: Toge Productions. Nintendo UK's listing credits
  Chorus Worldwide Games as publisher for the listed
  European release.
- Family: FAM-004. The player matches a named drink to
  an ordered composition, then commits those compatible
  selections to obtain the prepared cup.
- P1: [Nintendo UK download listing](https://www.nintendo.com/en-gb/Games/Nintendo-Switch-download-software/Coffee-Talk-1707809.html?nsuid=70010000019678)
  identifies the Switch download and its release,
  publisher and supported languages.
- P2: [Toge Productions' Coffee Talk page](https://www.togeproductions.com/project/coffee-talk/)
  identifies player-controlled drink service as the
  decision channel that can affect the story. Entire
  arcs and their triggers are outside the selected sample.
- R1: [TrueAchievements player walkthrough](https://www.trueachievements.com/game/Coffee-Talk/walkthrough).
  Its day-one sequence identifies Baileys's second order
  and the qualifying green tea and two milks. Used as an
  independent account of the order. Platform evidence is
  supplied by P1 and W1.
- R2: [EliseArainai619's launch-period drink reference](https://steamcommunity.com/sharedfiles/filedetails/?id=1983350902).
  The green-tea list gives the same three ingredient
  positions. The primary evidence for the Switch
  interface is W1.
- W1: [Handheld Players' Switch gameplay](https://www.youtube.com/watch?v=xTNDS1wBpMU&t=1391s).
  The scene changes from a named request to the in-game
  recipe reference and manual selection, then a
  prepared cup and decoration, followed by drink
  service. The witness does not identify its
  storefront region or exact build.

## Mechanical decomposition

### Action Genes

- `ACT-1009` assigns available ingredients to successive
  recipe positions before committing the brew. Here
  the green tea base comes first, and each subsequent
  position receives milk. The repeated ingredient is
  entered twice. `CT-004`.
- `ACT-446` directs the milk stream at the surface of
  the existing drink in the separate decoration view.
  Moving the application point while pouring produces
  the visible foam mark. `CT-005`.

### System Genes

- `SYS-2200` resolves the fully staged named recipe
  into a pending drink when the player commits Brew.
  The three slots produce a green tea latte; the later
  service is a separate event. The alternative
  tuple results and ingredient stock balance were
  not tested. `CT-004`, `CT-005`, `CT-006`.

### Information Genes

- `INF-716` keeps the current order readable next to the
  live composition. The four labelled bars display how
  the staged ingredients change the pending flavour
  profile. No native scoring formula is inferred.
  `CT-002`, `CT-004`.
- `INF-717` supplies a reference recipe with product
  identity and successive ingredient entries. Brewpad
  can be read beside the brewing controls, and the
  player still fills all three positions. `CT-003`.

### Objective Genes

- `OBJ-407` describes the service objective in a single
  authored customer turn. The matching ready cup is
  intermediate. Commit service to Baileys and observe
  his acceptance in the resumed conversation.
  `CT-006`.

### Constraints and Time Genes

- The three filled positions and explicit brew commit
  are included within the recipe transition. The
  witness establishes no separate time limit, failure
  threshold or quantitative flavour constraint.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Baileys asks for his next drink | Advance into the service screen | His green tea latte order remains above him with an empty station beside it | Authored order persists through composition | `CT-002` |
| Empty position for the base | Open Brewpad and find Green Tea Latte | The recipe lists green tea followed by two milk entries; no slot fills | Recipe reference separate from application | `CT-003` |
| Ingredient shelf and empty composition | Choose green tea, then milk and milk | Three slots and the four flavour bars show the pending composition; Brew is available | Ordered positions permit a repeated ingredient | `CT-004` |
| All three recipe positions are filled | Select Brew | The brew sequence produces the green cup before service | Commit yields a pending drink | `CT-004`, `CT-005` |
| Prepared cup in the separate decoration view | Move the cursor and pour milk as witnessed | A white mark appears on the green surface; the cup remains ready for service | Directed application changes the surface | `CT-005` |
| Completed drink is still on the preparation side | Select Serve It | The barista offers the green tea latte; Baileys drinks and thanks them | Acknowledged delivery closes this order sample | `CT-006` |

## Strategic and experiential structure

Baileys names the result. Brewpad gives the player a
way to translate that name into three ordered choices.
The visible flavour bars update during selection, and
the decorated cup can still be examined before handing
it over. The reply supplies the clear terminal for the
service turn.

## Replay and variation

- Fixed in the witnessed turn: customer, named request,
  recipe, available ingredient roles and ordinary handoff.
- Variable: consulting the reference, cursor movement,
  decoration and when to commit the completed drink.
- Other documents report alternative service consequences.
  No alternative first-day reply, retry limit or exact
  drink recognition for a permuted tuple was verified
  in the scoped Switch sample.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-446`, `ACT-1009` | directed stream on the cup surface; three successive ingredient roles |
| System | `SYS-2200` | ordered composition, Brew and an unserved cup |
| Constraint | — | no separate admitted constraint |
| Information | `INF-716`, `INF-717` | persistent request and live taste bars; consultable exact recipe |
| Objective | `OBJ-407` | matched cup, service input and customer's response |
| Time | — | no distinct admitted timing mechanic |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `830` (`GAME-0001`–`GAME-0830`).
- Exact genome matches: none.
- Tied near matches: `GAME-0279` — PowerWash Simulator (`1 / 15 = 0.066667`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0279` — PowerWash Simulator | `ACT-446`: aim a continuous applicator at a surface and change the covered area. | PowerWash uses spray coverage to remove dirt from required vehicle areas and reach its cleaning settlement. Coffee Talk resolves the prepared drink from ordered ingredients, can apply a mark to its surface and completes the sampled request when the customer accepts the served cup. | Near, `0.066667` |

## Taxonomy impact

Reuse one definition and admit five for separate recipe
staging, brewing, live information, reference and service.
See [TAXONOMY_CHANGE_571](../../../research/taxonomy-changes/TAXONOMY_CHANGE_571.md).

## Adjacent systems and history

The in-game reference and later story branches extend beyond
one named drink. Standalone brew modes and the differently
released follow-up games require separate scope and evidence.

## Delta summary

Add the six-gene Nintendo Switch sample, bilingual player
presentation and original artwork focused on the ordered
parts and unserved cup.

## New facts

- The order and live taste preview remain readable while
  the player stages the three recipe choices.
- A correctly prepared drink can remain pending through
  the decoration interface before service confirms it
  in the conversation.

## New genes

- `ACT-1009`, `SYS-2200`, `INF-716`, `INF-717` and `OBJ-407`.

## New combinations

- None. No verified combination is a proper subset of the
  sampled genome.

## Taxonomy changes

- Five definitions accepted for the operational boundaries
  above.

## Negative results

- No regional SKU or build string confirmed in the witness.
- No claim that the foam shape changes this order's outcome.
- No inference about later dialogue flags or what happens
  if the ingredient positions are permuted.

## Follow-up

Use the same customer and order to compare the response to
a different prepared drink in a separately documented run.
