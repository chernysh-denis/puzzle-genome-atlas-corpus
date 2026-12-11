# Taxonomy Change 697 — Ridden die tipping and face-dependent group size

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Devil Dice, GAME-0961](../../knowledge/games/a-f/devil-dice.md).
- Evidence: DDI-002–DDI-005, full Stage 001 trace, manual and
  contemporary solution.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1115 | Add | Tip the ridden cube through a shared edge into empty space, changing its top and carrying its rider. |
| SYS-2408 | Add | Require at least as many connected equal-top pieces as their common top-face value. |
| ACT-008, CON-020 | Reuse | Reposition the actor without moving dice and price the selected dice transitions against the finite allowance. |
| INF-001, OBJ-007, TIM-002 | Reuse | Inspect the planning state, remove the staged targets and choose the timing of the next direction. |

## Boundaries against existing genes

- `ACT-009` pushes a piece from an adjacent contact cell. The
  actor on a support travels with the cube and changes its
  orientation. Walking to another support still uses `ACT-008`.
- `SYS-010` handles ordinary qualifying-match removal before
  further input. This record isolates the face-driven threshold
  and onset of removal. Extensions of already sinking groups
  and the special one-pip rule remain outside scope.
- `CON-131` requires exact size in a static labelled region.
  The pip threshold is a lower bound in a live removable group.
- The two new boundaries are independent. A tip can produce a
  nonmatching face. A match can contain unchanged neighbours.
