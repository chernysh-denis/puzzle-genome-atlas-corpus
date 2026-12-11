# Taxonomy Change 672 — Position and fire control in Magical Chase

- Date: 2026-12-08.
- Proposal status: Accepted
- Claim status: Confirmed
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Magical Chase, GAME-0935](../../knowledge/games/m-r/magical-chase.md).
- Evidence: MC-002–MC-005, including the original Japanese instructions
  pp. 5 and 7–8.

## Decision

- Add `ACT-1091` for routing a single press between placement and firing
  direction toggles based on held fire. `ACT-823` toggles whether the
  player can move while aiming and entails weapon energy and posture.
  `ACT-810` allows independent aiming without retaining the existing
  star shot direction by a context-sensitive toggle.
- Add `SYS-2363` for independently retained support formation and shot
  direction. `SYS-2338` equips aligned pickup pods, while these stars
  start equipped and can aim separately from the main shot.
- Add `SYS-2364` for interception that depends on both eligible shot
  class and positional contact with a companion. `SYS-2338` includes
  interception along with pickup, aligned fire and enemy contact.
  Here dark-outlined shot eligibility is evidenced without any of
  those other required operations. No separate constraint is needed.
- Reuse `ACT-161`, `ACT-562`, `SYS-215`, `INF-115` and `TIM-003`.
  Existing signatures and combinations remain intact. No external
  novelty is claimed.
