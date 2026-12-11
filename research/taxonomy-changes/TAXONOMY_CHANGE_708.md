# Taxonomy Change 708 — Separate staging a bundle from settling its liquid balance

- Date: 2026-12-10.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Caves of Qud, GAME-0972](../../knowledge/games/a-f/caves-of-qud.md).
- Evidence: CQ-002–CQ-005. The launch-day transaction frames
  and trade and container documentation.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1121 | Add | Edit quantities on two inventory lists and separately confirm the staged bundle. |
| SYS-2420 | Add | Read the balance in whole compatible liquid units, transfer it and settle the selected lots. |
| CON-021 | Reuse | Store liquid within the capacity of each separate compatible container. |
| INF-117 | Reuse | Display offers, holdings and transaction values before commitment. |

## Boundaries against existing genes

- `ACT-130` buys one offered asset immediately. The distinct
  action here edits a bundle across two inventories before
  commitment. Neither the water nor the goods move during staging.
- `ACT-541` offers supplies at a route stop and spends a day
  through barter. This exchange is local, and its item value
  difference is settled in a specific liquid.
- `SYS-201` joins timed caravan arrival with brokerage and
  exchange. Tam is present in the settlement, and the scoped
  decision does not model caravan travel or arrival.
- `CON-021` establishes per-vessel volume bounds. It does not
  select the payment type, round the trade balance or settle
  the corresponding item transfers.
