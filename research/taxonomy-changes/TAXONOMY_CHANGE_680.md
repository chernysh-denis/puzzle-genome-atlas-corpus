# Taxonomy Change 680 — Stock categories and recommend an individual book

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Game: [GAME-0944 — Tiny Bookshop](../../knowledge/games/s-z/tiny-bookshop.md)
- Scope: one recommendation and response after opening an early one-shelf
  shop day at Café Liberté, on the full Nintendo Switch ruleset.

| Gene | Action | Boundary | Claim IDs |
| --- | --- | --- | --- |
| ACT-1096 | Add | Choose the number of books per available genre before opening. The player does not choose title identities at this point. | TB-002 |
| ACT-1097 | Add | Submit a title from current stock to the particular reader. Previewing a title is separate from submitting it. | TB-003, TB-004 |
| SYS-2375 | Add | Evaluate the offered book under the reader’s preferences. On acceptance settle a sale. On rejection no sale occurs. | TB-003, TB-004 |
| INF-806 | Add | The active request and candidate metadata, including individual book descriptions, precede the commitment. | TB-003 |
| CON-021 | Reuse | The one fitted shelf has a fixed capacity throughout the scoped day. | TB-002 |

## Boundaries against existing genes

- `CON-021` bounds the container. `ACT-1096` makes category composition
  a controllable setup choice. Unlike `CON-198`, the capacity is
  occupied by physical copies rather than shared preparation points
  spent across character attributes and goods.
- `ACT-091` transfers an accepted carried object. `ACT-219` commits
  a sale with a disclosed return. `ACT-1097` proposes a candidate from
  the current shelf and does not commit a transfer by itself.
- `INF-688` shows stored photographic candidates and a textual clue.
  `INF-806` uses candidate descriptions and several book properties
  to assess a reader’s preferences. `SYS-1603` retains a specimen as
  its identification advances knowledge. `SYS-2375` can sell a finite
  copy and does not author a new identification.
- The corpus comparison uses 943 prior signatures. The highest
  nonzero neighbour is Water Sort through `CON-021` at `1 / 13`.
  No active combination is inferred from the proposed signature.
