# Taxonomy Change 677 — Two concurrent input schemes and the Light Puck

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [The World Ends with You, GAME-0941](../../knowledge/games/s-z/the-world-ends-with-you.md).
- Evidence: TWEWY-002–TWEWY-007, original DS combat descriptions
  and the early-game walkthrough.

## Decision

- Add `ACT-1092` for choosing among equipped attacks through
  touch gesture and addressed surface. `ACT-831` isolates a crossing
  stroke that maps to a sword slash. The choice here separates that
  sort of gesture from the empty-ground drag while both pins are
  equipped, with no separate active weapon selection for the gesture.
- Add `ACT-1093` for issuing inputs along a visible directional
  attack branch to reach a finisher. `INF-142` exposes timing cues during an
  executing attack. The chart declares available continuations.
- Add `SYS-2370` for a short-lived combat bonus relayed by its
  holder's qualifying finisher. The recipient changes and continued
  relays can strengthen the benefit. An ordinary score combo or a
  same-actor chain without a recipient change is a different rule.
- Add `SYS-2371` for one health reserve shared by two concurrently
  controllable combatants in separate views. `SYS-1315` shares energy
  across different systems of a single craft and is not the combat
  penalty for a hit on either embodied partner.
- Add `SYS-2372` for a pin's personal gauge and depletion-triggered
  reboot while still equipped. `SYS-864` shares reusable units,
  `SYS-1381` starts a cooldown per cast and `SYS-1817` depends on
  inactive reserves.
- Reuse `SYS-215`, `TIM-003` and `OBJ-344`. No previous gene
  definition or game signature is changed. No external novelty is claimed.
