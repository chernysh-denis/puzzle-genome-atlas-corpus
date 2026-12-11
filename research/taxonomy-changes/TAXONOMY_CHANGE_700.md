# Taxonomy Change 700 — Read a word through spent letters

- Date: 2026-12-09.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [LOK Digital, GAME-0964](../../knowledge/games/g-l/lok-digital.md).
- Evidence: LKD-002–LKD-006. Release and rules descriptions, mobile
  1-5 footage and independently recorded campaign solutions.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1119 | Add | Select one further still-light tile using the pending word effect. |
| CON-980 | Add | Read consecutive unspent letters along one fixed axis, skipping spent tiles. |
| SYS-2412 | Add | Accept the word, consume its letter cells and enter the word's separate effect phase. |
| ACT-255 | Reuse | Select an ordered sequence of current letter neighbours and submit the word. |
| INF-001, OBJ-168, TIM-002 | Reuse | Use the visible field, bring every playable tile to its declared state and advance at a self-directed pace. |

## Boundaries against existing genes

- `ACT-255` is the input for an ordered word. `ACT-1119` targets
  a different tile only after the word is recognised. The follow-up
  cell never supplies a letter to the word that awarded the effect.
- `ACT-077` selects a cell for a positional effect regardless of
  its binary state. The LOK follow-up addresses only an unspent tile
  and is unavailable before an accepted word.
- `CON-029` allows legal consecutive route positions according to
  topology. `CON-980` specifies the straight direction and that
  state changes which cells are consecutive. The general route
  requirement is not counted independently here.
- `SYS-427` classifies a Strands submission against authored answer
  paths. `SYS-2412` consumes the contributing symbols and opens a
  targetable operation. Fire 1-5 reuses the same word in three places.
- `OBJ-085` covers the complete board by authored word paths.
  Fire 1-5 also needs cells blackened outside all words. `OBJ-168`
  accounts for the complete target state regardless of which legal
  action produced it.
