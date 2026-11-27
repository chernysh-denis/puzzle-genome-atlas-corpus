# Taxonomy Change 497 — Dig, inflate, and settle the arcade enemy set

- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: Medium
- Date: 2026-11-27
- Scope: [GAME-0754](../../knowledge/games/a-f/dig-dug.md), original
  1982 arcade Round 1.
- Decision: admit SYS-2063 through SYS-2068 and OBJ-382. There are
  5,022 definitions and 4,964 Active genes.

| Admitted gene | Boundary | Closest earlier behaviour considered |
| --- | --- | --- |
| SYS-2063 | Normal movement into diggable material authors a retained passage at lower speed. | ACT-475 issues a separate digging action. SYS-1681 assigns digging and later ownership. Lode Runner opens a temporary brick. |
| SYS-2064 | An attached pump temporarily holds one body, with reversible inflation below the burst threshold. | ACT-161 chooses the direct hit. SYS-2035 affects a wall side's hostiles without target-specific inflation or deflation. |
| SYS-2065 | An ordinary enemy phases through intact ground as eyes and re-forms in a passage. | PAC-MAN's SYS-961 returns eyes after defeat. Dig Dug's eyes can precede any hit or defeat. |
| SYS-2066 | Excavating below and leaving the column releases a falling rock that can crush multiple bodies and credit them together. | SYS-1241 uses tower-block face support. SYS-2034 settles a horizontally sweeping block at its stop. |
| SYS-2067 | A horizontal hostile flame can cross an intervening thin soil span. | Direct hostile locomotion and ordinary body contact do not model the flame crossing the barrier. |
| SYS-2068 | The second fallen rock creates a timed optional pickup independently of the targeted bodies. | SYS-963 uses required collection milestones. SYS-037 handles contact after the pickup exists. |
| OBJ-382 | Every remaining enemy must resolve. The final survivor can leave through its exit in place of a defeat. | OBJ-029 requires incapacitation. OBJ-380 follows the player's escape with unresolved hostiles. |

No collision formula, exact button repeat rate, unsupported defeat
award for escape or rewritten prior definition is admitted. The
two-rock bonus is documented in the operator booklet. The parent
record distinguishes its eligibility rule from the observed
one-rock clear and the documented last-enemy exit.
