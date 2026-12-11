# Taxonomy Change 696 — Gunner heat overflow and a first-hit bullet

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [StarVaders, GAME-0960](../../knowledge/games/s-z/starvaders.md).
- Evidence: STV-002–STV-005, release-build review with the starting
  frame, baseline card index and release-era rule corroboration.

| Gene | Action | Boundary |
| --- | --- | --- |
| SYS-2406 | Add | A play above shared heat capacity resolves, burns the card and closes the turn. Reaching capacity is ordinary. |
| SYS-2407 | Add | A basic bullet stops at the first invader in line. A present shield absorbs the hit and is consumed. |
| ACT-061, ACT-125 | Reuse | Choose a landing cell with held Shift or play the targetless Fire! effect. |
| SYS-087, TIM-005 | Reuse | Player-phase handoff, ordinary discarding and next hand. |
| INF-179, OBJ-029 | Reuse | Inspect occupied cells and remove the finite required invader set. |

## Boundaries against existing genes

- `CON-174` governs a hard play limit. This card can overrun the
  threshold and expend its own future availability. `SYS-738` and
  `SYS-1432` describe weapon and environmental heat mechanisms with
  distinct cooling or interruption conditions.
- `SYS-2269` applies the committed shot column to ship parts at
  hostile resolution. The immediate bullet here stops at the first
  hostile on a shared board. `SYS-1927` focuses on shield renewal.
- The two additions describe independent rules. Overheat can happen
  on movement without a shot, and an ordinary bullet can break a shield
  at any legal heat total.
