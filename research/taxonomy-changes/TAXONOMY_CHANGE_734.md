# Taxonomy Change 734 — Directional rotation judgement on a handheld device

- Date: 2026-12-11.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Rotaeno, GAME-0998](../../knowledge/games/m-r/rotaeno.md).
- Evidence: ROT-002–ROT-005, the launch-era iPhone tutorial and developer
  documentation of rotation cue timing.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1140 | Add | One quick physical turn of the held device answers the charted direction. |
| SYS-2451 | Add | A rotation event is graded against its direction and timed arrival, with hit credit only on acceptance. |
| INF-838 | Add | Radial arrows convey the turn and arrival time, and an individual grade identifies the result. |
| TIM-003 | Reuse | The next chart event continues toward its scheduled evaluation as input is accepted. |

## Boundaries against existing genes

- ACT-519 steers a rolling body by changing the stage's tilt continuously.
  ACT-1140 is a short directed sensor action at a scheduled cue.
- ACT-768 requires rotating stylus contact around a surface marker.
  The physical device itself turns in ACT-1140.
- SYS-1905 checks an analog aiming sector and a separate strum.
  The Rotaeno note grades the direction and timing of the same
  motion-sensor action.
- INF-588 shows outward cues against paired spatial or pose targets.
  INF-838 uses the ring as a time reference and the directional arrows
  as a prompt for turning the held device.
