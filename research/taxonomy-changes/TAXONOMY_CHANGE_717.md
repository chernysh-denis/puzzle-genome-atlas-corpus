# Taxonomy Change 717 — Separate detector pitch, pulse spacing and expiring readiness

- Date: 2026-12-10.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Enemy Zero, GAME-0981](../../knowledge/games/a-f/enemy-zero.md).
- Evidence: EZ-002–EZ-005, Japanese Saturn instructions, launch rules corroboration and B1F recording.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-008 | Reuse | Move and reorient the directly controlled explorer. |
| ACT-161 | Reuse | Aim and commit a direct energy burst. |
| SYS-215 | Reuse | Resolve the real-time encounter while the target can approach. |
| SYS-2428 | Add | Require release in the interval after readiness and before charge expiry. |
| CON-767 | Reuse | A discharged burst can only land against a target its reach intersects. |
| INF-822 | Add | The detector encodes relative sector by pitch and proximity by pulse spacing. |
| OBJ-029 | Reuse | Defeat the one hostile in the observed exchange. |
| TIM-003 | Reuse | Threat and readiness advance while input is accepted. |

## Boundaries against existing genes

- `INF-172` supplies approximate proximity from a terror-radius effect.
  `INF-582` supplies the hostile's own characteristic sound as a warning.
  `INF-822` requires a detector to use discrete pitches for sectors
  relative to facing and a separate cadence for proximity.
- `ACT-1075` isolates the held gesture for a separate charged shot.
  `SYS-2428` determines whether a release can fire at all, including
  loss of ready charge without release. `SYS-1355` changes retained
  equipment performance with use and drawn posture. That reserve does
  not define this short interval.
- `CON-767` is applied independently of the fire gate. A shot can be
  emitted and still land short of the indicated target.
