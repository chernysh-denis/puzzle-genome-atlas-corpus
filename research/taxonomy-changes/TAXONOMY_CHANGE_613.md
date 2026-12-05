# Taxonomy Change 613 — MotorStorm: Arctic Edge and surface cooling

- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Date: 2026-12-04.
- Evidence: [GAME-0874, Snowgod Canyon](../../knowledge/games/m-r/motorstorm-arctic-edge.md).

| ID | Decision | Evidence and boundary |
| --- | --- | --- |
| `SYS-2277` | Add | MAE-004. Eligible contact changes engine heat on the race line. `SYS-1421` describes the heat cycle that already exists on ordinary ground. `SYS-2159` banks spendable charge, while `SYS-738` is a weapon heat and cooling rule. Neither is the contact contribution to the engine temperature. |
| `INF-758` | Add | MAE-004. The cooling colour signals the active condition while the filled extent still carries heat. `INF-491` carries readiness and current destructive-heat warnings. The cooling colour can change even while substantial heat remains. |
| `ACT-290`, `ACT-293`, `ACT-308`, `ACT-350`, `ACT-694`, `ACT-695` | Reuse | MAE-001–MAE-005. Direct driving, event and vehicle commitment, air orientation, requested recovery and boost. |
| `SYS-320`, `SYS-515`, `SYS-516`, `SYS-1421`, `SYS-1424` | Reuse | MAE-002–MAE-006. Vehicle dynamics, live field, lap settlement, boost heat and local course recovery. |
| `CON-784`, `INF-205`, `INF-208`, `INF-491` | Reuse | MAE-003 and MAE-006. Initial gate, live standings, classified result and readiness/heat indicators. |
| `OBJ-257`, `TIM-003` | Reuse | MAE-006. A live standalone race is won by classified first place. No post-race progression threshold is needed. |

`FAM-010` applies to the running field and the simultaneous thermal
pressure. No older signature, definition or lifecycle is changed.
All 873 preceding signatures were compared. MotorStorm is the sole
nearest result, and no existing verified combination qualifies as
a proper subset. See the game's Corpus comparison section.
