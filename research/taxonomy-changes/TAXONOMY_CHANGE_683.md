# Taxonomy Change 683 — Static ball contact and a single-stop full swing

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Battle Golfer Yui, GAME-0947](../../knowledge/games/a-f/battle-golfer-yui.md).
- Evidence: BGY-002–BGY-006, the original Japanese Sega booklet's
  shot and score pages and independent Mega Drive reviews.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1102 | Add | Select a reusable club and independently set the static contact point on the same ball. |
| ACT-1103 | Add | After aim, start the full swing meter and commit the shot on a single stop. |
| SYS-2378 | Add | Apply the chosen club, static contact and one timed power stop at launch. |
| INF-808 | Add | Show nonpredictive course, wind, range and single-meter guidance. |
| ACT-717, ACT-1022 | Reuse | Establish bearing from a fixed lie and time one pace stop when putting. |
| SYS-146, SYS-1490 | Reuse | Resolve ordinary travel and course contact, then inherit the legal resting position. |
| OBJ-014, OBJ-294, TIM-001 | Reuse | Hole the ball, assess strokes against par and finish each discrete travel phase before the next stroke. |

## Boundaries against existing genes

- `ACT-1021` and `SYS-2231` require separate power and impact
  stops. A FACE choice is made statically before aiming here.
  `ACT-1103` still differs from `ACT-1022`, which is tied to
  a putting-only pace meter.
- `ACT-716` changes the class of the thrown projectile. This
  setup changes the striking club and point of contact on
  a retained ball.
- `INF-730` shows a power-transfer band and separate impact zone.
  `INF-505` gives disc selection guidance without this game's
  paired club references and running swing gauge. `INF-808`
  exposes the conditions read during the ordinary setup and
  timing without a landing prediction.
- No earlier definitions or signatures change. No verified
  combination is inferred from the new signature.
