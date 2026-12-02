---
game_id: GAME-0788
slug: potionomics-masterwork-edition
game_title: "Potionomics: Masterwork Edition"
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-125
    - ACT-219
    - ACT-973
  system:
    - SYS-163
    - SYS-2127
    - SYS-2128
    - SYS-2129
    - SYS-2130
  constraint:
    - CON-914
  information:
    - INF-682
  objective: []
  time: []
---

# Game: Potionomics: Masterwork Edition

## Analysis scope

- Version / ruleset: commercial English Masterwork Edition for Xbox
  Series X|S, released 22 October 2024. Fresh single-player story on
  Classic, within Day 1. The exact executable revision is unverified.
- Structured analysis target: `PLAT-XBOX-SERIES`. The publisher's
  demonstration and an attributed Xbox Series X play account establish
  the shared shop rules. A full Switch Masterwork Classic trace
  illustrates the numerical route. Exact Xbox ingredient and settlement
  figures are not separately captured.
- Entry: the first Day 1 brewing lesson with the Wooden Cauldron, before
  any freshly brewed potion is available for sale. The earlier scripted
  negotiation with Helene precedes this scope.
- Primary decision loop: add ingredients to reach the recipe's resource
  ratio and a viable total. Start the batch and use a shop opening to
  advance shared time. Collect the brewed bottles, place them on the
  sale shelf, then play interest cards within the buyer's remaining
  Patience. Close a deal and verify the change in cash.
- Exit: cash credited for the first sold bottle from the newly brewed
  health-potion batch. The morning session on older stock advances the
  cauldron's clock but does not fulfill the exit.
- Included: editable ingredient choice, tooltip previews, the ratio and
  total of Magimins, cauldron limits, batch countdown and bottling,
  shelf placement, haggling, interest, the live quote, finite buyer
  patience, Close Deal and a Closer card.
- Excluded: exact quality-bonus odds, general rounding formula, fuel
  optimization, the later mana recipe, stress-induced deck changes,
  relationship progression, competition results, Endless, the other
  difficulties and downloadable content.
- Direct-play status: no local Xbox or Switch execution. Xbox storefront
  and publisher footage, an Xbox Series X play account, and muted stills
  from a Switch Masterwork release recording supply the evidence. The
  older Windows footage supplies only a calculation-independent
  comparison. No patch or complete platform-parity claim follows.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `POM-001` | Voracious Games' Masterwork Edition is a full Xbox Series product, released 22 October 2024. Classic is the standard story difficulty used by W1. | Confirmed | Direct | High | P1, P2, W1 0:00–0:08 |
| `POM-002` | The wooden cauldron stages chosen ingredients before committing a brew. Ingredients contribute typed Magimins. The formula's ratio and total are displayed separately from the count and capacity of ingredients. | Observation | Corroborated | High | P3 0:10–0:23, W1 11:40–12:51 |
| `POM-003` | The W1 health preview with two Feyberries and one Mandrake Root shows 12 red and 6 green, with an unstable balance and one bottle. A second root yields 12 red and 12 green, perfect balance and two previewed bottles. | Observation | Direct | High | W1 12:35–12:43 |
| `POM-004` | Brew sets a two-slot countdown in the W1 cauldron. Opening the morning shop on old stock advances two shop time slots. At zero the new batch can be bottled and its two potions moved into inventory. | Observation | Corroborated | High | P3 0:18–0:25, W1 12:43–13:00 and 18:25–18:42, S1 The shop element |
| `POM-005` | Placing finished potions on the sale shelf makes them available at Open Shop. Cards operate on the current buyer and product rather than replacing the recipe. | Observation | Corroborated | High | P1, P3 0:03–0:10 and 0:26–0:49, W1 20:40–21:15, S1 |
| `POM-006` | Interest determines the live quote. Playing cards and ending turns can spend buyer Patience, which does not refill at an ordinary turn change. No sale results if the buyer walks at exhaustion. | Observation | Corroborated | High | P3 0:26–0:49, W1 15:00–17:45 and 21:05–21:29, S1 |
| `POM-007` | In W1 the first freshly brewed health potion starts at 39 coins. The quote reaches 43 before Close It Out. The Closer raises interest and applies a 5% closing modifier. The settled sale is 49 coins, with cash changing from 164 to 213. | Observation | Direct | High | W1 21:07–21:31 |
| `POM-008` | The shop display separates customer Interest, Patience, the next response category, the live offer and the current cash balance. | Observation | Corroborated | High | P3 0:26–0:49, W1 21:05–21:31, S1 |

## Basic data

- Release / origin: Voracious Games, with XSEED Games and Marvelous,
  original commercial Xbox Series Masterwork release in 2024.
- Platform or physical form: Xbox Series X|S download, English.
- Mechanical families: matching and combination (`FAM-004`) and ordered
  dependency sequencing (`FAM-017`). Magimin balance and the offer to
  a customer connect staged outputs with the next step.
- Primary interaction: test a known formula with different inputs, finish
  the material batch, and decide when to settle a variable price.

### Sources and limits

- P1 — [Xbox storefront for Potionomics: Masterwork Edition](https://www.xbox.com/en-us/games/store/potionomics-masterwork-edition/9MX5J32HS2XH).
  Identifies the exact commercial console product and broad player actions.
- P2 — [Marvelous's Masterwork release announcement](https://marvelousgames.com/news/potionomics-masterwork-edition-out-now).
  Identifies the launch and distinguishes the new difficulty options.
- P3 — [XSEED's Potionomics 101 Masterwork demonstration](https://www.youtube.com/watch?v=dzTUaWkyIs0).
  Muted frames show inventory, editable formula ingredients, brewing time and
  card negotiation for the console edition. It is edited and includes later
  recipes. It does not attest one continuous Xbox playthrough of Day 1.
- S1 — [Daniel Waite's Xbox Series X play account](https://moviesgamesandtech.com/2025/04/02/review-potionomics/).
  Uses a publisher-supplied review copy and identifies the reviewed hardware.
  Time-slot budgeting, brewing, shelf inventory, the card exchange and its
  buyer constraints are firsthand. The article gives no recipe or payout log.
- W1 — [Handheld Players' Switch Masterwork gameplay](https://www.youtube.com/watch?v=mkABW6Khrk0).
  Classic is selected at 0:03–0:05. The day-one route shows ingredient
  changes at 12:35–12:51, bottling at 18:30–18:42, and the freshly brewed
  bottle moving from inventory to the shelf near 20:45. The observed
  payment appears around 21:30. Its arithmetic is reported as Switch
  evidence, not a measurement of Xbox.
- W2 — [Unbuliebubble's released Windows playthrough](https://www.youtube.com/watch?v=EOEu6UO31es),
  not the earlier demo advertised separately in the description. The first
  day independently shows sale cards and the cauldron-to-shelf sequence
  in the 2022 edition. Its interface and figures do not establish
  modern Xbox values.

## Mechanical decomposition

### Action Genes

- `ACT-125` — Play a card from the current hand to address the buyer.
  A card's listed Patience cost belongs to this negotiation.
  Evidence: POM-005–POM-007.
- `ACT-219` — Commit the offered bottle to a sale at the resulting quote.
  The ordinary Close Deal button or a Closer can settle the exchange.
  Evidence: POM-006–POM-007.
- `ACT-973` — Add or remove ingredient units in the cauldron preview and
  commit the resulting arrangement to the brew. Evidence: POM-002–POM-004.

### System Behaviour Genes

- `SYS-163` — Execute the chosen card's effects in order. In the observed
  closer the Interest change precedes completion. Evidence: POM-005–POM-007.
- `SYS-2127` — Evaluate typed resource balance and aggregate strength
  separately from the identities of individual ingredients. In W1 the
  additional root changes ratio status and preview yield. Evidence: POM-002–POM-003.
- `SYS-2128` — Committed brew runs on a shared slot clock. Other shop
  activity can advance it and a separate Bottle action collects ready
  outputs. Evidence: POM-004.
- `SYS-2129` — As current Interest reaches a new price band, recompute
  the live offer from the displayed product value. Evidence: POM-006–POM-008.
- `SYS-2130` — A Closer can resolve its own change to interest, add a
  closing price modifier and settle the same offered bottle as cash.
  Evidence: POM-007.

### Constraint Genes

- `CON-914` — The finite Patience of one buyer limits proposals and
  turn endings across that encounter. Exhaustion before settlement lets
  the buyer leave without paying. Evidence: POM-006.

### Information Genes

- `INF-682` — Current Interest, Patience, indicated buyer move and
  separate current quote support the choice to persist or settle now.
  Evidence: POM-006–POM-008.

### Objective Genes

- No separate gene. Receipt for one newly brewed bottle defines the
  analytical exit rather than the game's story victory.

### Time Genes

- No separate gene. Shop time's observed effect on this batch is recorded
  in `SYS-2128`. Negotiation turns and Patience are distinct from that clock.

## Reproducible transitions

| Initial state | Action | Visible result | Evidence |
| --- | --- | --- | --- |
| Wooden Cauldron with three staged ingredients in W1 | Add the second Mandrake Root | 12 red and 12 green, perfect balance, two planned bottles | POM-002–POM-003 |
| Valid recipe preview | Start the brew | The committed batch shows two slots remaining | POM-004 |
| Batch pending, existing bottles on sale shelf | Open shop and finish the morning session | Shared time advances and the pending brew reaches zero | POM-004 |
| Brewed batch at zero | Bottle the batch and display the products | Two newly made health potions enter inventory then become available to buyers | POM-004–POM-005 |
| Fresh bottle offered at 39, buyer still patient | Play interest-producing actions | Quote rises to 43 before the closer | POM-006–POM-007 |
| Quote 43 and Patience remains | Play Close It Out | Its own Interest change and closing bonus apply, and cash rises from 164 to 213 | POM-007 |
| Another negotiation with exhausted Patience | Let the impasse resolve | The buyer leaves and the displayed cash does not rise | POM-006 |

## Strategic and experiential structure

- More ingredients can improve the recipe's balance or make it worse.
  Compare relative quantities and overall strength before committing.
- Open the shop on earlier inventory while the cauldron is busy. Existing
  wares preserve a use for that time and permit collecting the new batch.
- Interest is opportunity and Patience is a limit. Turning one more card
  into a higher quote may be less valuable than securing the current one.

## Replay and variation

- Customer choice, card draw, carried traits and displayed prices belong
  to the recorded state. No fixed 49-coin tariff is claimed for the product.
- The two selected input arrangements evidence both the ratio and
  quantities. They do not enumerate all viable health-potion recipes.

## Adjacent systems and history

- The same ingredient and negotiation interface is used in the Masterwork
  edition. Additional difficulties, expansion mechanics and later potions
  are beyond this portion of the first day.
- W2 predates Masterwork. The official product and Xbox account determine
  eligibility, with W1 supplying the illustrative route.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-125`, `ACT-219`, `ACT-973` | hand, sale choice, ingredient units and brew commitment |
| System Behaviour | `SYS-163`, `SYS-2127`, `SYS-2128`, `SYS-2129`, `SYS-2130` | card order, composition, parallel batch time, live quote and closer settlement |
| Constraint | `CON-914` | buyer patience during a pending sale |
| Information | `INF-682` | buyer state, indicated response and current quote |
| Objective | none | bounded sale receipt |
| Time | none | slot advancement included in batch behaviour |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `787` (`GAME-0001`–`GAME-0787`).
- Exact genome matches: none.
- Tied near matches: `GAME-0782` — Monster Train 2 (`2 / 22 = 0.090909`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0782` — Monster Train 2 | Select a held effect card and resolve its text in order. | Monster Train 2 composes floor fights against ascending waves. Potionomics changes a buyer's current price with an expiring negotiation budget, after the product has been made separately. | Near, `2 / 22 = 0.090909` |

### Preserved research notes

- New genes: ACT-973, SYS-2127, SYS-2128, SYS-2129, SYS-2130, CON-914,
  INF-682.

## Taxonomy impact

- Three definitions reused and seven added. The additions separate
  editable ingredient composition, ratio review, elapsed batch time,
  stepped quote, closing settlement, patience and the display that
  supports the decision to stop.
- [Taxonomy Change 529](../../../research/taxonomy-changes/TAXONOMY_CHANGE_529.md)
  preserves earlier signatures, definitions and combinations.

## Negative results

- Matching a ratio alone does not identify a unique set of ingredients.
  The recipe also reports total resource and cauldron capacity.
- A high quote is not a completed sale. Continuing can let the buyer
  leave before receiving the bottle or paying.
- The Closer's named 5% modifier is separate from interest and the
  combined change in the observed quote. No universal rounding or
  pricing formula is implied by this transaction.
- The Switch financial values do not establish executable parity with
  Xbox Series X|S. No other Edition is substituted for the analysis target.

## Delta summary

## New facts

- [Observation | Corroborated | High] The brew and sale clocks represent
  distinct costs. An ordinary shop activity can finish a pending brew
  while individual haggles use the buyer's finite Patience.
- [Observation | Direct | High] After the first freshly produced health
  potion moved onto the shelf, the observed customer paid 49 coins.

## New genes

- [Observation | Corroborated | High] Composition and its evaluation,
  shared batch time, dynamic quote, closing effect, patience and current
  price visibility cover the route.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_529` adds seven
  definitions while preserving established rules.

## New questions

- Which exact Xbox launch and current builds reproduce the W1 values?
- Which ratio and total thresholds preserve quality across substitute
  ingredient sets in the default cauldron?

## Next recommended game

- [Hypothesis | Limited | Medium] GAME-0789 Ninja Baseball Bat Man
  on the original Irem arcade release. Trace the first bounded arena
  through one character's repeated actions and the release of the route.

## Why this game

- [Observation | Corroborated | High] What happens before the store opens
  determines the ware. Decisions after it opens determine the price and
  whether the sale actually settles.
