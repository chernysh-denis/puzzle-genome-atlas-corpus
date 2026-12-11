# Taxonomy Change 694 — Capture and replay an avatar's path from a new position

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [MotionRec, GAME-0958](../../knowledge/games/m-r/motionrec.md).
- Evidence: MREC-002–MREC-004, Windows game listing, time-coded official
  walkthrough and independent Windows review.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1114 | Add | Capture the controlled body's finite traversal as a reusable spatial trace. |
| SYS-2405 | Add | Apply that trace to the same body from a new origin in continuous playback. |
| INF-817 | Add | Show the prospective trace and endpoint translated to the body's current start. |
| ACT-008, OBJ-026, TIM-003 | Reuse | Manual positioning, destination arrival and live movement. |

## Boundaries against existing genes

- `ACT-1048` writes recorded input into a newly placed actor.
  MotionRec retains a movement trace for the original robot.
- `SYS-2283` loops recorded input through an independent actor.
  MotionRec advances the original body once through the selected clip.
- `ACT-044` restores earlier simulation state. MotionRec preserves
  the new location and applies the previously recorded relative motion.
- `INF-017` projects an autonomous route during paused planning.
  The tape preview translates along with the current robot position.
