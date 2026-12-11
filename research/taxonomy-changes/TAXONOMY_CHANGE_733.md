# Taxonomy Change 733 — Docked conversion and a spendable credit objective

- Date: 2026-12-11.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Dune II, GAME-0997](../../knowledge/games/a-f/dune-ii-the-building-of-a-dynasty.md).
- Evidence: D2-002–D2-006, the DOS manual and recorded first Atreides mission.

| Gene | Action | Boundary |
| --- | --- | --- |
| SYS-2450 | Add | The compatible receiver processes the docked load into spendable credits, bounded by storage. |
| INF-837 | Add | Cargo, facility stock and current money are distinct visible states. |
| OBJ-466 | Add | Accepted production advances a live credit objective. A sub-threshold receipt leaves the scenario active. |
| ACT-318, SYS-549 | Reuse | The selected worker receives a resource order and carries a finite world resource to a compatible receiver. |

## Boundaries against existing genes

- SYS-549 owns spatial collection and return. SYS-2450 owns the
  conversion to spendable income while the vehicle docks, including
  the observed possibility of storage overflow on a later trip.
- SYS-2284 requires an explicit second local actuation to process a
  receiver's buffered produce. The described refinery accepts the
  returning Harvester and processes the load on docking.
- INF-345 describes cargo condition and a delivery settlement.
  INF-837 distinguishes vehicle fullness, currently inspectable
  facility stock and shared purchasing balance in the live economy.
- OBJ-369 counts accepted marked cargo at a designated physical
  intake. OBJ-466 concerns a credit-denominated production goal and
  subsequent success evaluation in the live economy.
