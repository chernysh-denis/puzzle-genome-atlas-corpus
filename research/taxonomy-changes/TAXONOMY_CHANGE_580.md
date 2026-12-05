# Taxonomy Change 580 — Change the street and return projectiles with a hammer

- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Date: 2026-12-03
- Scope: [GAME-0840](../../knowledge/games/g-l/hammerin-harry.md),
  the first original arcade stage through its first time bonus.

| Rule | Operational boundary |
| --- | --- |
| ACT-1018 | A direction modifies the unusual tool operation at the strike input. ACT-161 still captures choosing a reachable target for a direct blow. ACT-386 addresses a fixture for a role-specific operation. |
| SYS-2217 | A committed blow can push a loose prop into a different position while it remains in the world. SYS-706 requires attributed damage from an impact after launch, which a change in obstruction positions alone does not prove. |
| SYS-2218 | Break a stocked route box to expose its independent pickup. SYS-934 materialises linked geometry after a switch crate hit. The reward here exists at the broken box and still has to be collected. |
| SYS-2219 | A strike against the ground affects eligible enemies beyond tool contact, with stun or damage depending on hammer form. ACT-637 uses a whole ground bump to launch its inhabitants and does not supply this equipment-dependent result. |
| CON-941 | One lethal event spends a worn item and preserves the active body. SYS-911 consumes a spare life and replaces the body after loss. This protection is single-use and does not restore by delay. |

Reuse ACT-008 and ACT-161 for basic control, SYS-037 for pickup,
SYS-1029 for time settlement, SYS-2174 for an actively returned
shot, INF-192 and INF-453 for the viewport and status strip,
OBJ-329 for the boss terminal, and TIM-003 for live timing.
Clock expiry, precise damage and an exclusive boss weakness
remain unresolved.
