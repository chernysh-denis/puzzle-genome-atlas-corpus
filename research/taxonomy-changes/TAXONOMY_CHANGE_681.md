# Taxonomy Change 681 — Formation roles, front command and general result

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Dragon Force, GAME-0945](../../knowledge/games/a-f/dragon-force.md).
- Evidence: DF-002–DF-006, Working Designs instruction booklet and
  independent Saturn guides and battle accounts.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1098 | Add | A pre-round template partitions one company into an ordered front and a standing guard. |
| ACT-1099 | Add | A live advance addresses the front implicitly and preserves the guard assignment. |
| SYS-051 | Reuse | Soldiers choose and engage nearby opponents during the advance. |
| INF-807 | Add | Troop radar and numbers, separate general HP and current time remain simultaneously readable. |
| OBJ-453 | Add | The pair settles after one general is defeated or withdraws. A clock cutoff can produce a draw. |
| TIM-003 | Reuse | An active round continues during ordinary battle play and pauses in menus. |

## Boundaries against existing genes

- `ACT-317` sets formation and stance on a chosen unit group.
  `ACT-1098` establishes the internal division and guard before the
  round starts. `ACT-1099` orders the resulting predefined group
  without selecting individuals, a destination tile or a new stance.
- `SYS-554` paths a directly selected group to an ordered location.
  `SYS-051` captures the contact and target-acquisition layer needed here.
- `INF-245` includes a regiment's leadership and rout. `INF-807` keeps
  side-wide troop losses separate from both general HP readouts and a
  single bounded round clock.
- `OBJ-443` requires an initial clear to unlock a second-stage commander.
  Both generals in this scope are present from the outset, with one
  leader result independent of the need to clear every soldier.
- No earlier definitions or signatures were rewritten. No verified
  combination is inferred from the new signature.
