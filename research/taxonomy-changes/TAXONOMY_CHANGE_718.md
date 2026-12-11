# Taxonomy Change 718 — Separate paired round rules, exit scoring and the recipe reveal

- Date: 2026-12-10.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [WHAT THE CLASH?, GAME-0982](../../knowledge/games/s-z/what-the-clash.md).
- Evidence: CLH-002–CLH-005, full iOS release-window match and primary gameplay description.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-008 | Reuse | Steer the persistent hand character by touch. |
| ACT-021 | Reuse | Commit one presented card between rounds. |
| SYS-2429 | Add | Use the opposing commitments as one input pair for the next authored round. |
| SYS-2430 | Add | Award the opposing point for a shared ball's defended-end exit and restart a continuing round. |
| INF-823 | Add | Report both inputs and the named changed round before play. |
| TIM-003 | Reuse | Accept position changes while the ball and opponent continue moving. |

## Boundaries against existing genes

- `SYS-731` applies a claimed fixture modifier across a live match
  scope. `SYS-2429` uses one commitment from each opponent to choose
  the next authored round variant, with no fixture contest or separated
  personal effects.
- `SYS-1676` depends on net and legal bounce rules for a racket rally.
  `SYS-1646` gives zone-dependent goals or a flat drop a separate score
  in a disc duel. `SYS-2430` covers a shared live ball that exits a
  defended open end and returns to its start if the round is still active.
- `INF-278` reports acquisition of one live shared modifier. `INF-823`
  displays both contributed cards and their named authored output
  before that output starts.
