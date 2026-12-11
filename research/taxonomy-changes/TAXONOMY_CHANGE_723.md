# Taxonomy Change 723 — Bound a magnetic race turn and its active connection

- Date: 2026-12-10.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Jet Moto, GAME-0987](../../knowledge/games/g-l/jet-moto.md).
- Evidence: JM-002–JM-006, original PlayStation manual and two
  North American Joyride captures.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1131 | Add | Hold to request a nearby magnetic attachment and release it at the desired departure heading. |
| SYS-2439 | Add | A moving vehicle is drawn into a turn around the active fixed pole. |
| CON-987 | Add | Active equipment, a nearby compatible fixture and available energy govern the connection. |
| INF-828 | Add | A remaining-energy indicator and visible active link communicate separate states. |
| ACT-290, SYS-036, SYS-788, INF-205, TIM-003 | Reuse | Direct along-course driving, moving-body dynamics, independent replenishment, race feedback and live progression. |

## Boundaries against existing genes

- `ACT-531` aims and reels a traversal line on a suspended character.
  This control requests proximity attachment without a separate
  targeting or reel command.
- `SYS-1055` models an adjustable line length while gravity and lateral
  input change a swing. The observed radius here is a consequence of
  a racing attraction to the fixed pole, with no reel or measured
  fixed-length constraint.
- `CON-693` requires an aimed compatible target. The racing grapple
  attaches in range and the manual permits its line through obstacles.
- `SYS-788` already models gradual recovery of an idle ability channel.
  Turbo is indicated separately and has its own replenishment rule.
