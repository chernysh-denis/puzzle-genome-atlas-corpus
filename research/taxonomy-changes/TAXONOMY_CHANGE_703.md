# Taxonomy Change 703 — Separate altitude references and the destination landing

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Sky Odyssey, GAME-0967](../../knowledge/games/s-z/sky-odyssey.md).
- Evidence: SKO-002–SKO-006. North American instruction booklet,
  an English recording showing the first mission's Eden landing and
  its result, and contemporary player documentation.

| Gene | Action | Boundary |
| --- | --- | --- |
| INF-818 | Add | The display provides simultaneous heights above sea level and above local ground for different adjustments. |
| OBJ-460 | Add | Accepted landing in a named destination area settles the transit mission even if some scoring rings were missed. |
| ACT-321, SYS-556, CON-472, TIM-003 | Reuse | Manually control a fixed-wing craft while power, attitude, speed, terrain clearance and contact update. |
| SYS-1773, SYS-822 | Reuse | Credit the passed checkpoint rings and report a grade after the mission clears. |

## Boundaries against existing genes

- `INF-226` groups instrument state in a powered cockpit. The new
  boundary is two vertical references which answer different
  questions even in the chase camera. `INF-609` depicts a suggested
  glide path and a zoomed near-ground scale. Neither action is
  required for the two-height display.
- `OBJ-350` settles a graded runway exercise at a complete stop.
  Here the evidenced predicate is an accepted landing within
  an authored destination area. The capture does not expose a
  stop-speed threshold.
- `OBJ-326` requires a qualifying badge from route and touchdown
  scoring. The first Adventure mission can clear with missed
  rings. Its grade is reported after the landing.
- `OBJ-104` includes parking, shutdown and independent verification
  of a native logbook entry. This unit ends at Mission Clear.
- `ACT-392` excludes fixed-wing runway operations. The launch and
  approach share `ACT-321` with other hand-flown fixed-wing games.
