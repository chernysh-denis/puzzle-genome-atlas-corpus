# Taxonomy Change 706 — Separate hose supply from releasing a fire-gated exit

- Date: 2026-12-10.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Nuclear Blaze, GAME-0970](../../knowledge/games/m-r/nuclear-blaze.md).
- Evidence: NBL-002–NBL-005. Switch capture, creator rule documentation
  and published rules reviews.

| Gene | Action | Boundary |
| --- | --- | --- |
| SYS-2419 | Add | Spray spends a bounded carried water supply that a fixed fixture restores. |
| OBJ-462 | Add | Removing the last spreading hazard releases a sector exit that still needs to be crossed. |
| ACT-008, TIM-003 | Reuse | Move through the room and position shots as the fire continues in real time. |
| SYS-862, SYS-2202 | Reuse | Propagate fire across eligible material and suppress what the directional hose can reach. |

## Boundaries against existing genes

- `SYS-1344` concerns local interaction with a supply source
  for compatible carried stocks. The distinctive closed loop here
  joins continuous hose operation, a finite carried water tank
  and a dedicated fixed refill point along the firefighting route.
- `SYS-2202` explains which flame a hose footprint can reach.
  The amount of water spent or restored belongs to `SYS-2419`.
- `OBJ-007` removes a declared board element set. This condition
  tests the live hazard state of a sector whose fires can
  propagate, then requires the player to take its released exit.
- `OBJ-461` clears a moving swarm against a local timer for a
  separate artifact award. The scoped fire exit has no displayed
  deadline, and its success grants passage.
