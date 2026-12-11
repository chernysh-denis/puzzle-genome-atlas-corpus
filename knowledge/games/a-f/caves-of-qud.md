---
game_id: GAME-0972
slug: caves-of-qud
game_title: Caves of Qud
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-1121
  system:
    - SYS-2420
  constraint:
    - CON-021
  information:
    - INF-117
  objective: []
  time: []
---

# Game: Caves of Qud — Settle Tam’s item offer with carried fresh water

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Choose the goods in Tam's trade window before committing them.
The offer is priced in drams, and the completed purchase debits
fresh water held in containers as the goods enter the inventory.

## Analysis scope

- Version / ruleset: full Windows 1.0 base release of December 5,
  2024, `PLAT-WINDOWS-PC`, Steam product `333640`. Freehold
  identifies Windows launch build `2.0.209.29` in its release
  announcement. No later patch or DLC feature is required.
- Entry: start in Joppa with water carried in compatible vessels
  and open trade with Tam, the dromad merchant in the southeast
  tent. The recorded example already has 96 drams of fresh water.
- Primary decision loop: inspect the offered prices and owned
  inventory. Mark the quantities on Tam's side and read the
  staged total without altering the current water balance.
  Initiate Trade, review the whole-dram debit and agree if the
  payment is affordable. Compare the remaining water and items
  in the inventory after settlement.
- Exit: the single exchange is complete. The four bought lines
  are now in the buyer's inventory and the water balance is 24.
  Stop before equipping the gear or leaving Joppa.
- Included: item quantities and both trade columns, fractional
  preview and whole-dram debit, carried fresh water, water-vessel
  capacity and the updated inventories. The capacity rule for
  receiving water is documentary context, not another executed sale.
- Excluded: water ritual, drinking, other liquids as merchandise,
  exact pricing modifiers across characters, restocking, later
  travel and combat, seeded stock portability, Early Access builds
  and later platform ports.
- Direct-play status: no independent Windows session. The
  launch-day publisher tutorial gives the recorded transaction
  and balance. The release note identifies the Windows package.
  The video does not show a package checksum or build identifier.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| CQ-001 | The full Windows 1.0 game launched December 5, 2024. Freehold lists Windows build 2.0.209.29 in its launch announcement. | Confirmed | Direct | High | P1, P2 |
| CQ-002 | Rat Ear Jim opens trade with Tam in Joppa. Each side has its own item list, quote and pending selection. The buyer starts the sample with 96 drams. | Confirmed | Direct | High | P3, S1 |
| CQ-003 | The selected goods are 22 lead slugs, one leather armor, two witchwood bark and one musket. Tam's side shows 71.95 drams and no items are offered by the buyer. | Confirmed | Direct | High | P3 |
| CQ-004 | The confirmation requests 72 drams of fresh water. After agreement the items change inventory and the carried balance is 24 drams. | Confirmed | Direct | High | P3, S2 |
| CQ-005 | Spendable fresh water occupies finite carried vessels. An empty waterskin adds storage space but no funds. A sale paying fresh water can only fill compatible space. | Confirmed | Corroborated | High | P3, S2, S3 |

## Basic data

- Release / origin: Freehold Games, published by Kitfox Games,
  Windows 1.0 launch build with standard trading.
- Mechanical family: `FAM-013`, inventory and fixture dependencies.
  The balance available for this fixture is derived from the
  contents of owned compatible vessels.
- Primary sources:
  - **P1** [Freehold Games' 1.0 release and package record](https://freeholdgames.itch.io/cavesofqud/devlog/845582/caves-of-qud-10-out-now),
    dates the launch and names the Windows package version.
  - **P2** [Caves of Qud on Steam](https://store.steampowered.com/app/333640/Caves_of_Qud/),
    release, Windows support and publisher.
  - **P3** [Kitfox's launch-day guide by SBPlaysGames](https://www.youtube.com/watch?v=jFtvzwK2jzY&t=365s).
    At 6:09–6:13 Rat Ear Jim meets Tam and opens Trade,
    showing 96 available drams. At 6:21 the ammunition and
    musket are marked and the staged total is 41.00. At 6:28
    the offer is 71.95 and the confirmation requests 72.
    At 6:31 the trade window has cleared its selections, the
    four lines appear on the player's side and the balance is
    24. The message log at 6:35 lists the received quantities.
    The inventory at 6:43 confirms the new stock. The capture
    uses a decimal quote and a separate integer payment prompt.
- Secondary sources:
  - **S1** [Official wiki, Tam](https://wiki.cavesofqud.com/wiki/Tam%2C_dromad_merchant),
    merchant identity and location in a Joppa start.
  - **S2** [Official wiki, Trading](https://wiki.cavesofqud.com/wiki/Trading),
    item values, directional net balance, fresh-water settlement,
    trader-favouring rounding and receiving capacity. Exact
    pricing inputs are not asserted from that evolving reference.
  - **S3** [Qudzoo interface guide](https://www.qudzoo.com/advice/novice/ui),
    explains the spendable-water display and the 64-dram water
    container capacity. The trade frame shows empty vessels
    and only the aggregate water balance, not the per-vessel debit.

## Mechanical decomposition

### Action Genes

- `ACT-1121`: stage quantities from the two inventory lists.
  In this purchase only the merchant's side is selected. Trade
  and its confirmation commit the pending bundle together.
  Claims CQ-002–CQ-004.

### System Behaviour Genes

- `SYS-2420`: settle the value difference in carried fresh
  water. Here a 71.95 preview becomes a 72-dram debit, and
  the supplier's selected goods move to the buyer.
  Claims CQ-003–CQ-005.

### Constraint Genes

- `CON-021`: distinct vessels bound the volume of water that
  can be carried or received. Capacity is not interchangeable
  with the amount of fresh water currently available to pay.
  Claim CQ-005.

### Information Genes

- `INF-117`: the separate stock lists, quotes, staged totals
  and current balance reveal the pending exchange. The final
  confirmation provides the actual payment quantity.
  Claims CQ-002–CQ-004.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The buyer is beside Tam with carried water | Choose to trade from the conversation | Tam's and the buyer's item lists open. The displayed current balance is 96 in the capture | CQ-002 |
| No items are committed | Select 22 lead slugs, the leather armor, two witchwood bark and the musket on Tam's side | The pending offer displays 71.95 drams and the water balance stays at 96 | CQ-003 |
| The merchant's selected goods are worth more than the buyer's empty offer | Invoke Trade | The confirmation requests 72 drams of fresh water | CQ-004 |
| The buyer has the requested fresh water | Agree to the payment | The selected stock crosses into the buyer's inventory, the pending offer clears and 24 drams remain | CQ-004 |
| A different exchange would credit water to the buyer | Check the compatible vessels before accepting | Retained water is bounded by compatible free capacity. This branch is documented rather than reproduced in this purchase | CQ-005 |

## Strategic and experiential structure

Items can be inspected and staged without spending water.
The offer total shows the upcoming exchange, whereas the
balance records the water actually carried. Reviewing the
whole-dram request avoids confusing the fractional price
preview with a payment of fractional liquid. The same
containers that carry drinkable water constrain how much
can be kept after receiving a credit.

## Replay and variation

Speak to Tam in a fresh Joppa start and inspect his goods.
Compare the staged quote, the payment prompt and the actual
inventory and water deltas. The exact selection and amounts
apply to the published example. When stock or selling terms
differ, use an affordable selection and read its live quote.
No seed-independent claim is made for 96 starting drams.

## Adjacent systems and history

Drinking can use water from the same stock. Ritual payments,
capacity warnings and selling goods to receive excess water
are separate uses or branches. The record does not assert
a per-container drainage order, or reproduce a sale that
accepts less than the full credit.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-1121 | Stage item quantities and separately commit a bundled offer |
| System Behaviour | SYS-2420 | Settle selected stock and round the fresh-water balance in whole drams |
| Constraint | CON-021 | Hold liquid in vessels with individual capacity |
| Information | INF-117 | Inspect owned stock, quoted value and balance before confirming |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `971` (`GAME-0001`–`GAME-0971`).
- Exact genome matches: none.
- Tied near matches: `GAME-0944` — Tiny Bookshop (`1 / 8 = 0.125000`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Tiny Bookshop (GAME-0944)](../s-z/tiny-bookshop.md) | CON-021 | A fitted shelf limits copies available to recommend in Tiny Bookshop. The customer judges one offered title against their request. In Caves of Qud the vessels cap liquid, item quantities are staged in both lists, and the quote is settled in fresh water when accepted. | Near, `0.125000`. |

## Taxonomy impact

- Add `ACT-1121` and `SYS-2420`. Reuse two existing genes.
  See [Taxonomy Change 708](../../../research/taxonomy-changes/TAXONOMY_CHANGE_708.md).
- No supported combination subset.

## Negative results

- Marking inventory rows does not itself transfer them.
- A fractional trade preview does not imply fractional liquid
  settlement. Use the whole-dram payment requested by the game.
- Empty water storage does not provide spendable fresh water.
- The video establishes the aggregate debit only. It does not
  identify the drainage order or prove that one vessel held all 96.

## Delta summary

Stage goods at Tam's tent, inspect their fractional quote,
confirm the whole-dram payment and check the moved inventory
and the fresh-water balance after the exchange.

## New facts

- [Confirmed | Direct | High] The offer's 71.95-dram preview
  asks for 72 in the payment confirmation (CQ-003, CQ-004).
- [Confirmed | Direct | High] The selected items are received,
  and the water balance falls from 96 to 24 (CQ-004).

## New genes

- [Observation | Corroborated | High] `ACT-1121`, edit both
  staged item quantities before one confirmation.
- [Observation | Corroborated | High] `SYS-2420`, settle
  the net value of committed lots in whole drams of carried water.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_708`
  records two additions and two reuses.

## New questions

- In the launch build, in what order are several partially
  filled vessels debited when no single one can pay an offer?
