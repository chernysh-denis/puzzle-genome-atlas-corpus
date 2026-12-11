# Taxonomy Change 725 — Separate elevator span, service and a route-loss warning

- Date: 2026-12-10.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [SimTower: The Vertical Empire, GAME-0989](../../knowledge/games/s-z/simtower-the-vertical-empire.md).
- Evidence: STW-002–STW-005, controlled Macintosh 1.2 run and Maxis manual.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1133 | Add | Drag an installed shaft end to resize its vertical span in whole floors. |
| ACT-1134 | Add | Toggle one covered landing independently of the shaft geometry. |
| CON-989 | Add | A floor needs both shaft coverage and an enabled stop to receive service. |
| INF-830 | Add | Warn about losing a key route and prompt before applying the service change. |
| SYS-031, INF-098, TIM-003 | Reuse | Automatic passenger travel, current transit information and live time. |

## Boundaries against existing genes

- `ACT-023` edits the ordered nodes of a named line. SimTower
  changes contiguous physical coverage with a shaft endpoint and
  edits independent landing availability with a separate control.
  It cannot swap the order of the floors within the shaft.
- `ACT-786` extends an authored guide path while an interaction is
  held. Here position of the dragged endpoint determines how many
  floors an installed structure physically spans.
- `CON-237` couples a vehicle to a compatible mode and network.
  `CON-989` adds the per-landing enable condition inside an already
  connected span, with the same cab and physical geometry.
- `INF-098` reports current service, stops and vehicles. `INF-830`
  describes a prospective access loss before the proposed service
  edit is applied, distinct from the status after accepting it.
