# Taxonomy Change 676 — Target lock, launcher readiness and mission marks

- Date: 2026-12-08.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Ace Combat 7: Skies Unknown, GAME-0940](../../knowledge/games/a-f/ace-combat-7-skies-unknown.md).
- Evidence: AC7-002–AC7-005, official PS4 manual pp. 5–9 and
  independent PS4 mission accounts.

## Decision

- Add `SYS-2368` for automatically acquiring the selected contact
  when the seeker reaches its displayed target container. A separate
  launch can guide the missile toward that contact. Do not claim
  `SYS-1434`'s exact reticle hold and loss intervals or `SYS-2125`'s
  switch to direct fire.
- Add `SYS-2369` for two readiness gauges backed by one compatible
  finite supply. A launch pays stock and clears one gauge. Its
  later refill returns readiness without replenishing stock.
  `CON-578` still governs payment. `SYS-864` excludes ammunition
  and `SYS-1271` replaces an empty typed magazine, not one channel.
- Add `INF-805` for the visible designation of a required contact
  independently of current selection or lock. It applies while
  multiple required contacts remain. `INF-662` covers the last
  required hostile cue, and `INF-575` also requires a live count
  against a fixed total.
- Reuse `ACT-161`, `ACT-392`, `CON-578`, `INF-489`, `OBJ-406`,
  `SYS-215` and `TIM-003`. No older record changes and no external
  novelty is claimed.
