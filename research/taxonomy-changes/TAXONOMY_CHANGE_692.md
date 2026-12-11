# Taxonomy Change 692 — Mobile squadron interception and Hull damage

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Crying Suns, GAME-0956](../../knowledge/games/a-f/crying-suns.md).
- Evidence: CS-002–CS-006, Android combat screens and mobile design notes,
  class and starting-weapon guides.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1113 | Add | Launch a ready squadron into an eligible home hex at combat execution. |
| SYS-2402 | Add | Cyclic advantages modify the ongoing exchange between basic squadron classes. |
| SYS-2403 | Add | Valid section attacks can affect battleship condition separately from field combat. |
| INF-815 | Add | Read the board, deployment information and independent ship condition together. |
| ACT-019, ACT-096, CON-071, SYS-045, OBJ-029, TIM-030 | Reuse | Place orders for groups, select weapon targets and deplete the required hostile vessel in pausable combat. |

## Boundaries against existing genes

- `ACT-346` arranges a formation before a battle. This deploys a ready
  squadron within the battle loop.
- `SYS-1875` compares sequenced groups by subtraction. This matchup
  applies during continuous exchanges with possible intervention.
- `SYS-1107` describes FTL-specific shield, room and hull effects.
  The selected scenario uses a field squadron and a compatible weapon
  against one targetable section.
- Earlier definitions and combinations retain their boundaries.
