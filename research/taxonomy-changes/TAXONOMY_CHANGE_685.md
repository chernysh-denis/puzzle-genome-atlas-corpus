# Taxonomy Change 685 — Released-shot charge, cadence retention and cause credit

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Armed Police Batrider, GAME-0949](../../knowledge/games/a-f/armed-police-batrider.md).
- Evidence: APB-002–APB-005, Eighting's control page and stage accounts.
  Numeric car credits rely on the specialist target table.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1104 | Add | Release the primary shot to charge. Steer with the charged aura or re-press and hold to use a stronger shot. |
| SYS-2380 | Add | Sustain the firing cadence set by ordinary taps while the shot input remains held. |
| SYS-2381 | Add | Convert a no-fire interval into a damaging aura and a separately triggered, finite strong shot state. |
| SYS-2382 | Add | Award a target's authored destruction score according to its credited damage source. |
| ACT-161, ACT-562, SYS-215, OBJ-002, TIM-003 | Reuse | Controlled steering and combat within a live scrolling segment for score. |

## Boundaries against existing genes

- `ACT-1075` starts charging while held and commits on release.
  Here release starts charging and the next hold requests the strong shot.
- `SYS-1494` supports independent recharge. This charge is
  conditional on stopping ordinary inputs on the shared button.
- `SYS-1878` scales a decaying multiplier with destruction.
  The car credit applies directly from a target-and-source table.
- No earlier definitions, signatures or verified combinations change.
