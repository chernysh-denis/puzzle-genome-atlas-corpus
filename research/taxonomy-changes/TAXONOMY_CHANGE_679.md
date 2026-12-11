# Taxonomy Change 679 — Directional reversal and a shared vertical field

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Metal Storm, GAME-0943](../../knowledge/games/m-r/metal-storm.md).
- Evidence: MS-002–MS-005, Irem America manual, Nintendo Power's
  opening route and independent NES controls accounts.

## Decision

- Add `ACT-1095` for choosing one of two fixed vertical fall directions
  with a directional chord, independently of the ordinary jump input.
  `ACT-097` requires selecting the particular orthogonal surface and
  `ACT-618` requires floating and aiming a personal fall.
- Add `SYS-2374` for reversing the vertical acceleration of the mech
  and eligible patrols together while stage geometry stays fixed.
  This captures shared reversal without the selected surface frame
  from `SYS-125`. A shared field is outside `SYS-1222`'s avatar-only scope.
- Reuse `ACT-008`, `CON-113`, `SYS-036` and `TIM-003`. An unprotected
  attempt can fail by contacting a visible hazard during the transfer.
  No older gene definition or signature is changed. No external
  novelty is claimed.
