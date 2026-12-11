---
game_id: GAME-0964
slug: lok-digital
game_title: "LOK Digital"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-255
    - ACT-1119
  system:
    - SYS-2412
  constraint:
    - CON-980
  information:
    - INF-001
  objective:
    - OBJ-168
  time:
    - TIM-002
---

# Game: LOK Digital — Use a spent letter to open the next word

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Three readings of `LOK` on Fire 1-5 change which letters are
consecutive. The first consumes an extra O blocking the next row.
Each accepted reading grants a separate choice of one tile to darken.

## Analysis scope

- Version / ruleset: the full iPhone campaign released on January 23,
  2025 (`PLAT-IOS`, App Store product 6476513210). The App Store lists
  1.0.13 on launch day. Use the authored board 1-5 in the Fire world,
  ordinary touch play and its `LOK` rule.
- Entry: the level shows twelve light tiles. The middle row is
  L, O, O, K, and an unlettered tile. A short vertical `LOK`
  runs upward through the first O in that row. The long vertical
  column through the second O has two light unlettered tiles.
- Primary decision loop: select the short column's L, O, K upward.
  Their tiles darken, including the first middle-row O. Use the
  earned single-tile effect on the unlettered cell just above the
  middle row in the long column. Now select L, the remaining light
  O and K across the middle row, skipping the dark O. Use the next
  effect on the unlettered cell just below the middle row in the
  long column. Read `LOK` down that column from its top L through
  the top O to the bottom K, across the spent middle tiles. Spend
  the last effect on the blank at the right edge.
- Exit: every tile is dark, including the last unlettered tile.
  The positive completion animation hands off to 1-6. The objective
  is the board state, even if the final word has already registered.
- Included: ordered straight-line word selection, available and
  spent tile states, the one-cell effect after a valid word, the
  change to subsequent word geometry, and the all-dark terminal.
- Excluded: other keywords, wildcard or special tiles, gaps outside
  this board, hints, level editor, optional puzzles, and daily mode.
  Undo is a way to recover a mistake, outside the traced clear.
- Direct-play status: no independent iPhone session. The full
  release is corroborated by the store and publisher. An early
  mobile capture displays version 1.0.11. Its 1-5 route is used
  only as corroboration alongside the later mobile walkthrough
  and the publisher's stated campaign parity. Exact patch parity
  and touch-event timing were not independently measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| LKD-001 | Draknek & Friends announced the January 23, 2025 full mobile release. The iPhone App Store entry offers one campaign unlock and lists version 1.0.13 on that date. | Confirmed | Direct | High | P1, P2 |
| LKD-002 | Fire 1-5 has twelve tiles. Its first usable LOK runs upward through the left of the two middle-row Os. The darkened O ceases to be a letter in a later selection. | Confirmed | Corroborated | High | S1, S2, S3 |
| LKD-003 | Resolve the word before choosing a different still-light tile to darken. An unlettered tile on the board can be that target. | Confirmed | Corroborated | High | P3, S1, S2, S3 |
| LKD-004 | The first word opens the horizontal LOK. The two bonus blackouts in the longest column and its O consumed by the horizontal word make the vertical L–O–K readable across spent cells. | Confirmed | Corroborated | High | P3, S1, S2, S3 |
| LKD-005 | The final word leaves one light blank. Its separate blackout makes the whole board dark and the recording advances to 1-6. | Confirmed | Corroborated | High | P3, P4, S1, S2, S3 |
| LKD-006 | Applying the first bonus to the far-right blank leaves both blanks in the long column. With the horizontal word the only remaining legal reading at that point, its one bonus cannot remove both blockers. | Hypothesis | Limited | Medium | S2, S3 |

## Basic data

- Release / origin: Letibus Design and Icedrop Games, published by
  Draknek & Friends. The digital game adapts Blaž Urban Gracar's LOK
  puzzle book. This unit follows the mobile campaign, not the book.
- Mechanical family: `FAM-003`, state transformation. Blackout changes
  the route for the next legal operation. Choice of which remaining
  tile to blacken can make a later word reachable or leave it blocked.
- Primary sources:
  - **P1** [App Store product and version history](https://apps.apple.com/us/app/lok-digital/id6476513210).
    The iPhone product supports a full unlock and lists the launch-date patch.
  - **P2** [Draknek & Friends' dated mobile release announcement](https://store.steampowered.com/news/posts/?enddate=1737655391&feed=steam_community_announcements).
    The announcement dates the mobile launch and explicitly identifies
    campaign puzzle parity with the December PC release.
  - **P3** [Apple's iPhone feature](https://apps.apple.com/in/iphone/story/id1792302343).
    Keyword-specific effects, blacking out the field and paths that
    can cross already-filled cells.
  - **P4** [Publisher's description](https://draknek.itch.io/lok-digital)
    and [official game site](https://lok-digital.com/). Word effects,
    blackout and the named design and development credits.
- Secondary sources:
  - **S1** [Gadgetplay's released mobile walkthrough](https://gadgetplay.ru/lok-digital-proxozhdenie-chast-1/).
    The 1-5 figure and adjacent text show the horizontal word and the
    two additional blackouts needed in the long column. The guide
    describes the visual distinction between a usable letter and a
    tile shaded as a separate effect.
  - **S2** [App Unwrapper's mobile recording](https://www.youtube.com/watch?v=lVYdNO-5kQ8&t=128s),
    linked in [the iPhone-oriented walkthrough](https://www.appunwrapper.com/2025/01/20/lok-digital-walkthrough-guide/).
    The title screen shows 1.0.11. At 2:09–2:18 the fresh 1-5
    layout is visible. The short word registers by 2:21,
    the upper blank is dark at 2:27, the row word registers by
    2:30, and the lower blank is dark at 2:32. The last word
    leaves a light blank at 2:34. Every tile is dark at 2:35 and
    the level label changes to 1-6 by 2:36.
  - **S3** [Fredericma45 Gaming’s released PC walkthrough](https://www.youtube.com/watch?v=wA5z8t9qOLY&t=197s),
    indexed from 3:17 for 1-5 in the [chapter listing](https://steamcommunity.com/sharedfiles/filedetails/?id=3382607148).
    Corroborates the board in the predecessor release whose campaign
    puzzles were carried to iPhone. The touch implementation is not
    inferred from mouse input.
- Claim IDs: LKD-001–LKD-006.

## Mechanical decomposition

### Action Genes

- `ACT-255`: select the current ordered adjacent letter cells for
  L–O–K. Here letter adjacency is defined by the first available
  tile along the same row or column, after spent cells are skipped.
- `ACT-1119`: after a word grants its effect, choose one separate
  unspent tile to blacken. Spend the effect on an unlettered blocker
  or on the last unlettered target.
- Claim IDs: LKD-002–LKD-005.

### System Behaviour Genes

- `SYS-2412`: a recognised word darkens its letter cells and grants
  one pending effect. In Fire 1-5, resolving that effect darkens the
  additional selected tile and returns the board to word selection.
- Claim IDs: LKD-002–LKD-005.

### Constraint Genes

- `CON-980`: the word stays on one row or column and reads the next
  still-light cell in its direction. Spent tiles can be crossed and
  have no usable glyph. A light blank blocks the reading until darkened.
- Claim IDs: LKD-002, LKD-004, LKD-006.

### Information Genes

- `INF-001`: the letters, blank tiles, selected cells, spent tiles and
  pending effect are visible before choosing the next input.
- Claim IDs: LKD-002–LKD-005.

### Objective Genes

- `OBJ-168`: every board tile must be dark. The last eligible tile's
  blackout credits 1-5 and leads to the next level.
- Claim ID: LKD-005.

### Time Genes

- `TIM-002`: readings and their follow-up targets are discrete,
  self-paced decisions. The light/dark layout stays until the next input.
- Claim IDs: LKD-002–LKD-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| All twelve tiles light; row reads L–O–O–K then blank | Read L–O–K up the short column through the first row O | Three word tiles go dark and one target effect is pending | LKD-002, LKD-003 |
| The first middle-row O is spent | Darken the blank immediately above the middle row in the long column | This removes one blocker for the last vertical reading and spends the pending effect | LKD-003, LKD-004 |
| Middle row has L, dark O, light O, light K, blank | Read across from L through the light O to K | The spent O is skipped. The three selected tiles darken and another effect becomes available | LKD-003, LKD-004 |
| The long column contains one remaining light blank between O and K | Use the second effect on that blank below the middle row | The top L and O now read straight down to K past the dark tiles | LKD-004 |
| Only the long column's L, O, K and the far-right blank are light | Read down the long column | The third word darkens. The blank still prevents clear | LKD-004, LKD-005 |
| One light blank remains to the right | Choose that tile for the third effect | The board goes fully dark and 1-6 follows | LKD-005 |

## Strategic and experiential structure

The row word is enabled by one letter of the first selection, not by
the extra tap. The extra tap can instead make the later vertical
reading possible. The second word uses the row's remaining O, which
also removes a blocker in the long column. Each step matters both
for the tile it darkens and for what the next word can read.

## Replay and variation

The two blank targets inside the longest column can be considered in
either order in this logical reconstruction. The documented route
uses the upper blank first. Spending that first effect on the
far-right blank instead leaves two blockers in the long column.
Only the second word is available in that state. Its effect has one
target, so that route runs out of words before the long column opens.
This negative branch follows from the visible layout; it was not
played through on the launch patch. A valid alternate letter reading
or a second effect from the horizontal word would reject the prediction.

## Adjacent systems and history

A subsequent world introduces TLAK and other stages add different
tile and adjacency rules. Daily boards and the original book are
outside this result. The Fire progress selector and level animation
identify the scoped clear without treating the whole world as solved.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-255, ACT-1119 | Read an ordered word and choose the earned extra tile separately |
| System Behaviour | SYS-2412 | Accept a recognised word, spend its tiles and open its effect phase |
| Constraint | CON-980 | Read in one axis with spent tiles transparent and light cells enforced |
| Information | INF-001 | See the complete current letter field and effect cue |
| Objective | OBJ-168 | Bring all existing tiles to the target state and clear the stage |
| Time | TIM-002 | Select the word and effect at a self-directed pace |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `963` (`GAME-0001`–`GAME-0963`).
- Exact genome matches: none.
- Tied near matches: `GAME-0064` — SET (`2 / 10 = 0.200000`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [SET (GAME-0064)](../s-z/set.md) | INF-001, TIM-002 | Both inspect a visible field without time pressure. SET selects three cards by comparing their attributes. LOK Digital fixes an ordered spatial reading and spends its effect on another tile, changing which readings can follow. | Near, `0.200000`. |

## Taxonomy impact

- Add `ACT-1119`, `SYS-2412` and `CON-980`. Reuse four genes.
  See [Taxonomy Change 700](../../../research/taxonomy-changes/TAXONOMY_CHANGE_700.md).
- Keep word selection, automatic word resolution and the separately
  selected effect target distinct. The topology is state-dependent.
- No combination is supported by this signature.

## Negative results

- Treating both middle-row Os as readable prevents the horizontal word.
- Spent tiles can be crossed but cannot supply another letter.
- The last recognised word alone does not complete 1-5. The
  remaining blank is a playable board tile that needs its own blackout.

## Delta summary

Read a word and choose what else to darken. Its spent letter tiles
cease to obstruct another reading. Clearing the board depends on
where each bonus is placed as well as which letters form the words.

## New facts

- [Confirmed | Corroborated | High] The first short column spends the
  row's extra O before the row word becomes readable (LKD-002–LKD-004).
- [Confirmed | Corroborated | High] The final blank needs the effect
  earned by the last word (LKD-005).

## New genes

- [Observation | Corroborated | High] Choose one extra light tile using
  the word's pending effect.
- [Observation | Corroborated | High] Accept a word, black out its
  own cells and enter the associated effect phase.
- [Observation | Corroborated | High] Along one fixed axis, read still
  active cells through spent tiles.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_700` adds
  three scoped boundaries and records four reuses.

## New questions

- Do later special tiles admit reusable readings without the
  all-dark timing of the Fire puzzles?
