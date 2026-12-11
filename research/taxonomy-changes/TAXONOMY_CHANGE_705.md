# Taxonomy Change 705 — Separate a live table offer from a timed swarm clear

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Metroid Prime Pinball, GAME-0969](../../knowledge/games/m-r/metroid-prime-pinball.md).
- Evidence: MPP-002–MPP-005. Nintendo controls and mode descriptions, table
  guides, and the recorded first Pirate Frigate attempt.

| Gene | Action | Boundary |
| --- | --- | --- |
| SYS-2418 | Add | Change the offer by playfield contacts and enter the receiver when it shows the desired live challenge. |
| OBJ-461 | Add | Clear the temporary moving swarm before its clock expires for separate progression credit. |
| ACT-895, SYS-146 | Reuse | A timed flipper contact redirects the live ball. Gravity and collisions carry it between contacts. |
| OBJ-002, TIM-003 | Reuse | Accumulate points while the ball and the active timed state advance. |

## Boundaries against existing genes

- `CON-894` qualifies a subsequent lock through a set of rollover
  lamps. Here a hit can cycle the receiver's current offer, and entry
  starts the task shown at that time.
- `OBJ-029` clears the members of a finite hostile encounter before
  defeat. Parasite Purge can add targets, and the mission can end by
  expiration while the ball remains live on the same table.
- `OBJ-002` tracks points. The displayed total and the artifact
  condition can diverge on a partial or timed-out attempt.
