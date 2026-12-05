# Taxonomy Change 624 — A required fixture holds the scroll frontier

- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Date: 2026-12-05.
- Evidence: [GAME-0886, the Red After Image route](../../knowledge/games/a-f/elevator-action-returns.md).

| ID | Decision | Evidence and boundary |
| --- | --- | --- |
| `SYS-2293` | Add | EAR-003–EAR-004. The pending data visit can hold the next scrolling section while the current floor remains playable. `CON-593` checks the complete set at mission exit. `SYS-1669` installs exit-ladder tiles after resolving an outstanding set, while this gate leaves the original fixtures in place. |
| `INF-762` | Add | EAR-003–EAR-004. The display distinguishes red, blue and visited doors and can direct the player back to a missed visit. `INF-179` covers local spatial information. The targeted reminder and the credited response require the state of one designated fixture. |
| `ACT-008`, `ACT-161`, `ACT-341`, `ACT-648`, `CON-593`, `INF-179`, `OBJ-026`, `SYS-755`, `TIM-003` | Reuse | EAR-002–EAR-006. Navigation, current weapon, fixture use, occupied vertical lift, full set, local view, reached exit, destructible objects and live time use existing definitions. |

`FAM-010` applies to decisions about moving cabins, active
threats and the required detour. No earlier signature changes.
