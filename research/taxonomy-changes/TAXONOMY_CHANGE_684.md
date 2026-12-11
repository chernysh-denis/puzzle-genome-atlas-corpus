# Taxonomy Change 684 — Configurable press repair and refitted-device output

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [The House of Da Vinci 3, GAME-0948](../../knowledge/games/s-z/the-house-of-da-vinci-3.md).
- Evidence: HDV3-002–HDV3-005, the illustrated Catacombs sequence and iOS corroboration.

| Gene | Action | Boundary |
| --- | --- | --- |
| SYS-2379 | Add | Set a fixture to a workpiece-specific surface pattern and commit its lever operation to restore the fitted part before collecting it. |
| OBJ-454 | Add | Repair the removed part elsewhere, refit it in the original mechanism and secure the released local contents. |
| ACT-085, ACT-087, ACT-089 | Reuse | Move exposed mechanism components, fit held items and take reachable parts. |
| SYS-112, CON-136, TIM-002 | Reuse | Expose an authored output after persistent prerequisites through self-paced steps. |

## Boundaries against existing genes

- `ACT-086` and `CON-137` model the configuration of the
  carried item before a fixed receiving fixture. Press preparation
  here changes the fixture.
- `SYS-329` models repeated live processing. `SYS-700` models
  contextual held-item transformation. The selected press operation
  has a separate machine setting, mounting and lever commitment.
- `OBJ-043` is an enclosure opening, and `OBJ-358` requires a
  lamp replacement and observed light. The restored winch releases
  authored parts after the same rail has been repaired elsewhere.
- Earlier definitions and signatures stay intact. The later circular
  setting corroborates compatibility and has no separate play unit here.
