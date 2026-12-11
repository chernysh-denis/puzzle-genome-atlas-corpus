# Taxonomy Change 731 — Contextual blade input and visible projectile return

- Date: 2026-12-11.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Sin and Punishment, GAME-0995](../../knowledge/games/s-z/sin-and-punishment.md).
- Evidence: SNP-002–SNP-005, the original Japanese Nintendo manual
  and the recorded Near Zero missile return.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1139 | Add | Re-press the shared ranged trigger for a close sword action in the qualifying context. |
| INF-835 | Add | The outgoing returned object remains traceable via its changed appearance amid simultaneous attacks. |
| ACT-008, ACT-810, SYS-215, SYS-2174, TIM-003 | Reuse | Direct movement, independent aim, live damage, active return and a running encounter clock. |

## Boundaries against existing genes

- `ACT-425` explicitly commands a parry. Here a fresh press of the
  same firing trigger invokes the active close blade in context.
- `SYS-2174` already covers an active strike on an incoming
  projectile that becomes a retaliatory shot. The aim direction is
  a return parameter. `SYS-994` instead requires an active held guard.
- `INF-667` previews a trajectory through a future reflection.
  `INF-835` distinguishes the already redirected moving object
  from the hostile projectiles in view. It does not promise a hit.
