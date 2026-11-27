# Taxonomy Change 489 — Physical turn and local tool sweep

- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Date: 2026-11-27
- Scope: [GAME-0744](../../knowledge/games/s-z/warioware-twisted.md),
  the original Game Boy Advance opening Cutting It Close microgame.
- Decision: admit ACT-955 and SYS-2054. The corpus contains 5,002
  definitions, including 4,944 Active genes.

| Gene | Accepted boundary | Nearest reuse considered |
| --- | --- | --- |
| ACT-955 | Physical turn in the screen plane maps to a bounded tool arc around an anchored target. Reversal changes the sweep direction. | ACT-058 rotates an agent with an attached footprint. ACT-519 changes the slope that moves a rolling body. ACT-589 offsets an auto-runner. ACT-735 resets a neutral orientation. |
| SYS-2054 | Reaching fixed targets with the locally swept tool removes them individually through the remaining attempt. | SYS-2000 uses a separate live orb's contacts to remove obstacles and enemies. OBJ-007 defines the all-target condition and does not encode how each target disappears. |

Reuse INF-001, OBJ-007, SYS-1061, SYS-1063 and TIM-003. Preserve the
existing gene definitions, earlier game signatures and combination memberships.
