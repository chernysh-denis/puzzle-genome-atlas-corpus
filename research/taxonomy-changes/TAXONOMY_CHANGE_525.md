# Taxonomy Change 525 — Separate tracked blink, view and scene readiness

- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Date: 2026-12-01
- Scope: [GAME-0784](../../knowledge/games/a-f/before-your-eyes.md),
  from the first eye marker through the first coastal cut on PS VR2.
- Decision: retain INF-372 and add four active definitions.

| Rule | Operational distinction |
| --- | --- |
| ACT-970 | Tracking accepts a discrete physical blink as commitment. ACT-649 uses an expiring scripted explicit command, and a remapped controller button has no tracked closure. |
| ACT-971 | Head orientation changes a fixed first-person observation angle. ACT-769 moves vulnerable collision position in tracked combat. ACT-760 inspects occluded miniature geometry with an independently controlled avatar. |
| SYS-2119 | A local blink can reveal an addressed scene and an independently enabled global blink can cut to the authored successor. SYS-1659 advances between cleared combat vignettes and realigns their transforms, without the two blink contexts or voluntary linger. |
| INF-681 | A separate advance-ready cue announces the untargeted input. INF-372 remains the local addressed marker. Neither cue establishes a score or the duration of the next episode. |

The PS VR2 captures show independent sequences with the same
stage order and different lingering durations. The first coastal
cut does not establish a maximum wait, exact sensitivity or
path selection. The prior genome definitions and signatures
are retained and no verified proper-subset combination matches.
