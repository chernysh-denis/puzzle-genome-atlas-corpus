# Taxonomy Change 698 — Aim into a host and launch it on exit

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Tchia, GAME-0962](../../knowledge/games/s-z/tchia.md).
- Evidence: TCH-002–TCH-006. Release-era Aëmoon lesson, official
  mechanic descriptions and controller guidance.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1116 | Add | Select an eligible existing body or object and warp from the avatar's body into its controls without leaving a separate parked avatar. |
| ACT-1117 | Add | Choose a launch direction while occupying a prop. Release it as an independent projectile and exit at the release point. |
| SYS-2409 | Add | Occupation drains a host- and action-dependent resource. Zero resource terminates possession independently of manual exit. |
| ACT-008, INF-179 | Reuse | Direct movement of the occupied coconut and field cues for nearby targets. |
| SYS-736, TIM-003 | Reuse | Prompt-gated training sequence and slowed live aiming before real-time control of the chosen host. |

## Boundaries against existing genes

- `ACT-052` changes control among individually maintained
  bodies. `ACT-1116` warps the avatar into an existing external
  target and changes its local body and controls.
- `ACT-729` transfers from one eligible core to another. The
  jump here starts in the ordinary avatar and can enter a free
  prop visible in aim mode.
- `ACT-1117` differs from throwing a carried prop. The release
  abandons the very body that is launched. The avatar exists
  at the release point while the prop has a separate trajectory.
- `SYS-368` consumes a reserve for a modifier on the character's
  ordinary body. `SYS-2409` bounds time in the outside host,
  and its drain depends on the host and the movement used.
- The lesson's exit shows a voluntary release. The empty-meter
  branch follows the regular finite-meter description.
