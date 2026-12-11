# Taxonomy Change 714 — Separate surf, scan feedback and reward pickup

- Date: 2026-12-10.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Echo Point Nova, GAME-0978](../../knowledge/games/a-f/echo-point-nova.md).
- Evidence: EPN-002–EPN-006, launch-window Windows recording, release materials and independent reviews.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-008 | Reuse | Steer the explorer across reachable geometry. |
| ACT-161 | Reuse | Aim and commit an independent attack at a visible hostile. |
| ACT-341 | Reuse | Commit the local scan interaction at the selected terminal. |
| ACT-361 | Reuse | Request a grappling approach at an eligible terrain point. |
| ACT-1123 | Add | Hold surf for separate traversal while retaining the usable active weapon. |
| SYS-653 | Reuse | Resolve the successful attachment as movement of the explorer toward the anchor. |
| SYS-2425 | Add | Final scan credit opens the prescribed chest and leaves the perk for separate collection. |
| INF-821 | Add | Display pre-activation count, live remainder and the post-clear pickup direction. |
| OBJ-029 | Reuse | Settle a finite hostile encounter after its required set is defeated. |
| TIM-003 | Reuse | Accept movement and attack inputs while hostile actions continue. |

## Boundaries against existing genes

- `ACT-904` holds an ordinary traversal boost into suitable
  geometry. `ACT-1123` engages independent board movement while
  the aimed weapon remains available. Tethered approach is
  separately represented by `ACT-361` and `SYS-653`.
- `SYS-1082` changes the light state of a ghost room and reveals a
  progression-key chest. Here the scan releases a perk from its
  authored chest, with pickup and later loadout selection separate.
- `INF-354` exposes an exact count only in a late search.
  This scan shows the total before it starts and changes the
  active remainder into a reward instruction when it settles.
