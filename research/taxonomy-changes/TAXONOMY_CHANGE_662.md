# Taxonomy Change 662 — Blocking lane trial in Alundra

- Proposal status: Accepted
- Date: 2026-12-08.
- Source: [GAME-0925](../../knowledge/games/a-f/alundra.md), AL-002–AL-004.
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High

## Decision

- Admit `ACT-1083` for the controlled step between parallel paths at a
  physical connector. `ACT-127` requires choosing a disclosed encounter node.
  `ACT-106` encodes directions without traversing the route.
- Admit `SYS-2350` for a wrong lane changing the local geometry and a
  separate approach switch restoring the trial. `CON-657` requires a carried
  or inspectable clue encoding the route. The sourced normal crossing
  instead exposes rejection through the obstacle itself.
- Admit `INF-797` for the visible local rejection boundary. The slabs expose
  the failed continuation without marking past attempts or revealing later
  lane choices. `INF-032` requires permanent categorical probe labels.
- Reuse `ACT-049`. Stepping on the approach switch changes the linked
  apparatus, and Alundra can walk away after activation.
- Leave previous definitions, memberships and verified combinations intact.
  These observations make no claim about external novelty.
