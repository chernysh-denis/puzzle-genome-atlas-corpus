# Taxonomy Change 615 — Control Tether acquisition and anchored use

- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Date: 2026-12-05.
- Evidence: [GAME-0876, One Control Tether handoff](../../knowledge/games/m-r/metal-arms-glitch-in-the-system.md).

| ID | Decision | Evidence and boundary |
| --- | --- | --- |
| `CON-955` | Add | MAS-002–MAS-003. A compatible component and completed acquisition gate the separately committed shot. `CON-811` bounds traversal from the current host core; it does not require aim to acquire the component before a tether shot. |
| `SYS-2279` | Add | MAS-003–MAS-005. Position after transfer is bounded by the original anchor, and explicit release or loss of reach restores the earlier locus. `SYS-1540` instead recalculates eligible destinations at the moving host's position. `SYS-1588` retains the processor condition through body occupation and leaves an inactive shell. |
| `INF-759` | Add | MAS-002–MAS-005. The valid port, ready aim lock and release prompt communicate three distinct decisions. `INF-517` marks possessable cores and occupied commands but does not establish the separate aim-acquisition state. |
| `ACT-008`, `ACT-052`, `ACT-161`, `TIM-003` | Reuse | MAS-002–MAS-005. Direct movement, unique control transfer, aiming and firing the recipient's own weapon, and the continuing real-time encounter remain within their existing boundaries. `ACT-055` is the merged alias of `ACT-052`. |

`FAM-015` fits control transfer, agent role and spatial bounds.
No prior definition or signature changes. Metal Warriors is the
unique nearest prior entry. No verified combination qualifies as a
proper subset of the packet.
