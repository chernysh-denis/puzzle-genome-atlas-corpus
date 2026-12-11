# Taxonomy Change 716 — Use mediated device controls with retained avatar movement

- Date: 2026-12-10.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [American Arcadia, GAME-0980](../../knowledge/games/a-f/american-arcadia.md).
- Evidence: ARC-002–ARC-005, Switch facade-lift trace and independent descriptions.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-008 | Reuse | Directly steer Trevor to the lift and out at the top. |
| ACT-302 | Reuse | Enter an available live observation feed. |
| ACT-1124 | Add | Address a marked scene device through the feed while the avatar remains steerable. |
| SYS-065 | Reuse | The triggered lift traverses its authored path with its supported passenger. |
| CON-076 | Reuse | Device interaction and traversal belong to complementary roles. |
| INF-493 | Reuse | Expose part of the live scene through a chosen camera angle. |
| OBJ-026 | Reuse | Reach the formerly disconnected upper ledge. |

## Boundaries against existing genes

- `ACT-302` describes entering a feed and operating the observation device.
  `ACT-700` isolates limited view selection while retaining the observer's
  body. Neither operates a different scene fixture from its visible control.
- `ACT-072` activates a linked trigger without specifying a live mediated
  view or retained independent avatar movement. `ACT-1124` requires these
  conditions. `ACT-341` covers contextual interaction with a reachable
  entity. Trevor need not reach the lift to command its empty descent.
- `ACT-648` uses a vertical command from the occupied platform.
  `SYS-065` applies here because the motion follows an addressed switch,
  including while the platform is unoccupied. `SYS-1363` applies to
  an automatically moving support without this switch-direction rule.
