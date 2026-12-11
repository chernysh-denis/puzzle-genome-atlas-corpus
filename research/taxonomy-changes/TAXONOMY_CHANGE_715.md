# Taxonomy Change 715 — Separate recipient rage gain from automatic maximum POW

- Date: 2026-12-10.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Samurai Shodown, GAME-0979](../../knowledge/games/s-z/samurai-shodown.md).
- Evidence: SS1-002–SS1-005, original SNK rule sources and the observed Japanese MVS exchange.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-008 | Reuse | Reposition the fighter on the shared plane. |
| ACT-295 | Reuse | Commit an ordinary directly commanded attack. |
| ACT-296 | Reuse | Hold guard relative to the opponent. |
| SYS-215 | Reuse | Resolve a live clash according to attack, guard and contact. |
| SYS-522 | Reuse | Settle and reset finite rounds. |
| SYS-2426 | Add | Received damage advances the recipient's separate rage gauge. |
| SYS-2427 | Add | Maximum rage activates a timed ordinary-attack boost automatically. |
| INF-209 | Reuse | Show positions and fighter poses from the side. |
| INF-210 | Reuse | Expose paired vitality and POW, clock and won rounds. |
| OBJ-099 | Reuse | Reach the required round count against one opponent. |
| TIM-003 | Reuse | Both combatants act while the round advances. |

## Boundaries against existing genes

- `SYS-381` encodes a combat resource for chosen spending.
  `SYS-2426` isolates a gauge advancing on damage to its
  owner. It leaves threshold activation and any resulting
  power change to a separate rule.
- `SYS-2397` reverses progress under a boss's specific mode.
  POW is a separate meter. Its gain does not restore lost vitality.
- `SYS-1954` replaces actions during a form or state change.
  `SYS-2427` modifies ordinary attack strength on an automatic
  threshold and expires with time. It has no additional input
  and does not require a hit to consume the window.
