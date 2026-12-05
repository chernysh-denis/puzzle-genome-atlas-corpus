# Taxonomy Change 626 — Carried food, scent and local supply

- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Date: 2026-12-05.
- Evidence: [GAME-0888, SimAnt's first food return](../../knowledge/games/s-z/simant.md), SA-002–SA-006.

| ID | Decision | Evidence and boundary |
| --- | --- | --- |
| `ACT-1050` | Add | SA-005. Preset group recruitment and partial or full release are actual leader commands. `ACT-408` addresses one specific follower. `ACT-051` is a local recall from an autonomous task, not the combined group call and controlled release scope. |
| `SYS-2295` | Add | SA-004. Work changes the local field that guides following workers. `SYS-1590` follows the moving body; `SYS-066` executes an addressed target task. |
| `SYS-2296` | Add | SA-002–SA-003. Identical food can be eaten or become cargo based on a condition comparison. `SYS-214` models hunger, health and regeneration without choosing the item's disposition. |
| `INF-764` | Add | SA-004. The selected scent layer exposes world signals without affecting their use by the simulation. `INF-331` marks unresolved target state at an on-demand highlight, not an independent cue for workers. |
| `INF-765` | Add | SA-002. Compare the health bar against a visible setpoint to predict whether pickup will consume the food. Colony health, stock and personal health are different information. |
| `OBJ-431` | Add | SA-003, SA-006. The local food return ends when the unit is available inside the nest. `OBJ-021` requires banking an expedition result before defeat, and `OBJ-246` requires a watched teaching action. |
| `ACT-048`, `ACT-096`, `CON-177`, `INF-179`, `SYS-123`, `SYS-549`, `TIM-003` | Reuse | SA-002–SA-006. Mobile physical load, destination command, capacity, local view, intervening route, worker extraction and live simulation already have suitable boundaries. |

`FAM-015` applies through the coordination of the controlled actor and
independent collectors. No earlier signature changes.
