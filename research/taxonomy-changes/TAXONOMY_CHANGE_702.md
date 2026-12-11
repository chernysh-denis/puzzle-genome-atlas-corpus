# Taxonomy Change 702 — Gate crop growth by watering and fuel production by diversity

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Rusty's Retirement, GAME-0966](../../knowledge/games/m-r/rustys-retirement.md).
- Evidence: RRT-002–RRT-005. Commercial release description,
  illustrated early guides and game-data reference.

| Gene | Action | Boundary |
| --- | --- | --- |
| SYS-2415 | Add | Successive discrete watering actions remove individual stops on a live crop growth clock. |
| SYS-2416 | Add | Select inputs by different eligible type per slot and sum their values into biofuel once the batch resolves. |
| ACT-139, ACT-213 | Reuse | Choose a service station footprint and sow a chosen seed at a compatible crop tile. |
| SYS-046, INF-131, TIM-003 | Reuse | Creating the station assigns a specialist, the preview shows its work area, and farm progress runs while the player acts. |

## Boundaries against existing genes

- `SYS-257` covers environmental water, depth and contamination.
  Here a plant reaches repeated care stops that require a discrete
  watering, without any terrain hydrology.
- `SYS-1162` evaluates whether the day qualifies for growth. The
  analysed farm has live growth delays and several requested
  waterings during one crop's progress, without a day advance.
- `SYS-156` repeatedly resolves a declared machine recipe. The
  analysed converter accepts different kinds of harvest without
  requiring fixed named ingredients. Eligibility and output value
  are separate. Wheat fills a slot and contributes zero fuel.
- `CON-139` requires a specific typed hand-in set. The converter
  accepts a variable set of three distinct types.
- `CON-253` puts both the drone's interaction and resource under
  a commander's coverage. The Water Bot's station bounds the
  target crop, and its well refill follows a separate search.
- `OBJ-253` requires a scheduled paid shipment within a season.
  Harvest parts and conversion fuel are separate immediate
  outcomes of their own finished operations in this scope.
