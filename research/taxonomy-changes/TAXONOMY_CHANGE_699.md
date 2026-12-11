# Taxonomy Change 699 — Purchase an infantry order and complete a relay capture

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Herzog Zwei, GAME-0963](../../knowledge/games/g-l/herzog-zwei.md).
- Evidence: HZ-002–HZ-006. The original Japanese booklet describes the
  purchase, flight, command priorities and capture, supported by the
  European booklet and footage of an Abgrund A delivery.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1118 | Add | Buy one produced unit with a separately priced compatible behaviour order. |
| SYS-2410 | Add | At deployment a persistent order makes the unit act on nearby eligible targets according to assigned combat and capture priorities. |
| SYS-2411 | Add | A relay changes sides when enough eligible infantry enter the same location. |
| ACT-008, ACT-380 | Reuse | Direct flight and explicit collection and release of the transported infantry. |
| SYS-551, CON-417 | Reuse | Production advances to readiness. Funds and compatibility determine whether the order is legal. |
| INF-117, TIM-003 | Reuse | Show spendable balance and offers, and take inputs while world movement continues. |

## Boundaries against existing genes

- `ACT-130` is a scoped asset purchase. `ACT-1118` records the
  paired order selector and price, with the order changing what
  the unit does after leaving the carrier. The generic purchase is
  not assigned separately here.
- The ready state under `SYS-551` is distinct from `SYS-2410`.
  The first completes paid production, the second selects behaviour
  after physical release. Generic continuous motion under `SYS-045`
  would not preserve the distinct capture and combat priorities.
- `SYS-703` counts capture progress by vehicles staying in an area,
  with interruptions such as damage. `SYS-2411` counts completed
  individual infantry entries and immediately changes the relay state
  at the threshold.
- `OBJ-427` settles a battle on eligible occupation of an opposing
  camp or force elimination. This relay is an intermediate field
  asset. Its transfer does not end the match.
