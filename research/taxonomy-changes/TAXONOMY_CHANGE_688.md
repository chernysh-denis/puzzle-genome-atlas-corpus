# Taxonomy Change 688 — Tracked slide and separately timed sound

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Trombone Champ: Unflattened!, GAME-0952](../../knowledge/games/s-z/trombone-champ-unflattened.md).
- Evidence: TCU-002–TCU-006, Quest 3 launch reviews, illustrated play
  and publisher update notes.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1108 | Add | Keep the horn braced with one hand while physically translating the tracked slide with the other. |
| ACT-1109 | Add | Use a separate trigger to start, sustain and stop the pitched sound. |
| SYS-2389 | Add | Map slide depth to current pitch and vertical marker position regardless of sound input. |
| SYS-2390 | Add | Judge sounded timing and pitch alignment across the current authored segment. |
| SYS-2391 | Add | Exhaust breath during a prolonged sound, limiting continued emission despite a held input. |
| SYS-2392 | Add | Credit an accuracy streak into a multiplier and a separate CHAMP meter. |
| INF-811 | Add | Show advancing note pitch and duration beside current pitch and performance feedback. |
| OBJ-002, TIM-003 | Reuse | Improve a scored performance while responding to a fixed live timeline. |

## Boundaries against existing genes

- `ACT-879` steers an angular sector with a stick, not
  a tracked slider along a relative depth axis.
- `SYS-1905` judges an angular input and strum timing.
  Here the performed pitch and sound span can both vary.
- `SYS-1011` specifies what a miss does to a multiplier.
  The Quest sources support accrual to both a multiplier and
  a separate meter without pinning exact miss arithmetic.
- `SYS-1012` has a separate Star Power activation.
  This review supplies no such trigger for CHAMP.
- Prior definitions and combinations remain stable.
