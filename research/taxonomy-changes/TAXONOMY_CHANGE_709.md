# Taxonomy Change 709 — Separate the flight controls from the designated-target gate

- Date: 2026-12-10.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Bulk Slash, GAME-0973](../../knowledge/games/a-f/bulk-slash.md).
- Evidence: BS-002–BS-005. Japanese-rules footage and the
  original-edition controls and first mission guide.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-161 | Reuse | Aim and use the controlled machine’s weapon directly on the eligible object. |
| SYS-2421 | Add | Remap local movement between jumping ground robot and pitched, speed-controlled aircraft in the same mission. |
| OBJ-463 | Add | Destroy the finite set of designated stationary targets to admit a distinct boss in the same sortie. |
| TIM-003 | Reuse | Take local actions while the current objective clock advances. |

## Boundaries against existing genes

- `ACT-170` activates flight, sail or warp according to the
  mecha's unlocked Dyson Sphere Program regime. The retained
  distinction here is a reversible change of chassis and movement
  controls mid-objective. Both Bulk Slash forms remain available
  during the same local search, without progression unlocks.
- `ACT-1058` and `SYS-2308` address form cycling and distinct
  movement and targeting while the controlled body remains
  airborne. Bulk Slash restores the ground-jump command when
  switching back, and replaces that command with speed control
  in flight.
- `OBJ-029` completes a bounded combat by incapacitating its
  finite hostile set. Bulk Slash uses designated installations
  distinct from incidental hostiles. The last credited object
  opens a new encounter in the same scenario.
- `OBJ-154` requires a closed target set, exit and a retained
  scored terminal report. The gate in Grün ends the search
  portion and brings out the boss, with the mission still active.
- `CON-282` describes ordering prerequisites across encounters.
  The local objective tracks state of a specific stationary
  set and its immediate boss transition.
