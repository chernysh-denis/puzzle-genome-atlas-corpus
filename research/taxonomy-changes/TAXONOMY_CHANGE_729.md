# Taxonomy Change 729 — Handoff at rest, cargo display and distinct vehicle duties

- Date: 2026-12-11.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Toy Commander, GAME-0993](../../knowledge/games/s-z/toy-commander.md).
- Evidence: TOY-002–TOY-005, North American Sega booklet,
  English Dreamcast capture and two independent Dreamcast walkthroughs.

| Gene | Action | Boundary |
| --- | --- | --- |
| CON-993 | Add | Stop or land the currently controlled vehicle before transferring to another existing vehicle. |
| INF-834 | Add | The current spatial marker and the currently carried pieces have separate live representations. |
| OBJ-465 | Add | Distinct tasks across successive vehicles must be credited within one attempt. |
| SYS-2446 | Add | Ramp transitions preserve supported driving across wall and ceiling surfaces. |
| ACT-008, ACT-048, ACT-052, TIM-003 | Reuse | Direct navigation, physical pickup and release, transfer of direct control, and live time progression. |

## Boundaries against existing genes

- `CON-929` gates leaving and boarding cars via a driver on foot.
  `CON-993` gates transfer of the direct control locus without an
  intervening dismount or approach.
- `INF-345` exposes cargo condition and delivery settlement. The
  Training HUD pairs a spatial target marker with separate occupied
  slots and no scoped cargo-damage mechanic.
- `OBJ-014` treats delivery to a fixed receiver as the end of the
  bounded attempt. Training credits the cup as an intermediate task.
  A separate third vehicle must then make the last contact.
- `SYS-125` reorients the global gravity frame around a selected surface.
  The pickup uses a local route that includes overhead support.
  The room is not rotated as a whole.
