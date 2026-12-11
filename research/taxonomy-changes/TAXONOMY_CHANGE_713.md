# Taxonomy Change 713 — Address an eligible fixture with a temporary scene object

- Date: 2026-12-10.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: Medium
- Evidence boundary: high confidence for the visible operations and target
  sequence. The guide-reported hold expiry has medium confidence.
- Affected game: [Escape from Monkey Island, GAME-0977](../../knowledge/games/a-f/escape-from-monkey-island.md).
- Evidence: EMI-002–EMI-006, original Windows instructions, PC capture and contemporaneous guides.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-008 | Reuse | Move directly around the mast to reach different scene targets. |
| ACT-341 | Reuse | Commit the scene-specific brazier, coal and target commands in order. |
| SYS-112 | Reuse | Accepted brazier interaction exposes a separately addressable pile of coals. |
| CON-985 | Add | The closing command names the loaded fixture among other listed targets. |
| INF-820 | Add | Orientation and readiness change the selectable command sentences before commitment. |
| OBJ-426 | Reuse | The accepted command resolves the prologue and enters the named playable first act. |
| TIM-061 | Add | The ready hold is lost if the use is delayed too long. |

## Boundaries against existing genes

- `ACT-089` persists an object in discrete inventory.
  Here the scene action readies the coal at the feet.
  `ACT-087` applies an acquired inventory item to a fixture.
  Neither is needed to describe this temporary local interaction.
- `ACT-1007` kicks a loose prop in a chosen direction.
  The coal kick selects a named command and delegates its animation.
- `INF-590` previews a pointer-addressed item operation.
  `INF-711` shows the discovered commands at a scene and inquiry depth.
  `INF-820` describes the visible simultaneous options rebuilt from
  actor orientation and temporary object readiness.
- `SYS-114` tracks decay inside a composite tool. `TIM-061`
  models a limited hold even when the object has no constituents.
