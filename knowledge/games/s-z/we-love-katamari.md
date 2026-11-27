---
game_id: GAME-0774
slug: we-love-katamari
game_title: "We Love Katamari"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-341
  system:
    - SYS-1022
  constraint:
    - CON-068
    - CON-680
  information:
    - INF-383
    - INF-675
  objective:
    - OBJ-218
  time:
    - TIM-003
---

# We Love Katamari

## Analysis scope

- Version / ruleset: the original English North American PlayStation 2
  commercial disc, SLUS-21230, shipped 20 September 2005. One-player
  roll with the Prince. The exact installed binaries in the captures
  have not been authenticated.
- Structured analysis target: `PLAT-PLAYSTATION-2`. See the
  [platform metadata](../../platforms/games.json).
- Entry: after the movement tutorial, approach Rainbow Girl in
  Select Meadow and accept her first request to see the Royal Rainbow.
  The resulting room attempt starts with a 5 cm katamari. The King
  sets a 15 cm target and a three-minute clock.
- Primary decision loop: steer with both analog sticks, attach reachable
  objects small enough for the current ball, then use the growth to
  collect larger things. Check the current diameter and remaining time.
  Keep rolling after the threshold to increase the final size.
- Positive exit: the countdown reaches zero on a successful roll,
  the Royal Rainbow appears, and the King separately reports final
  diameter and when the objective was reached. The fan acknowledges the
  rainbow. The accepted ball enters the Cosmos.
- Negative branch: an object above the local pickup threshold remains
  outside the ball. An undersized result at expiry fails the size
  request. The latter branch is corroborated by the stated rule;
  both witnessed attempts succeeded.
- Included: fan selection and confirmation, direct steering, contact
  adhesion, relative pickup eligibility, continual clock, final size
  check and separate milestone and result readouts.
- Excluded: repeat time-attack variants, meteor thresholds, exact
  size or collision parameters, tutorial tasks, optional presents and
  cousins, other fan objectives, cooperative play and the 2023 remaster.
- Direct-play status: no local PS2 execution or controller trial.
  One English NTSC longplay and one English original PS2 capture
  with a stated hardware chain show independently played attempts.
  Frames were inspected in the background with audio muted.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| WLK-001 | Namco's sequel shipped in North America in September 2005 on PlayStation 2. This analysis uses the original disc's English rules, outside the separately released remaster. | Confirmed | Corroborated | High | P1; P2; P3; P4; W1 edition metadata |
| WLK-002 | Approach the fan in Select Meadow, open her dialogue and confirm Yes. Her first request to see the Royal Rainbow leads to the indoor 15 cm timed roll. | Observation | Corroborated | High | P2 Select a Request; W1 14:36–14:53 and 15:25–15:42; W2 14:40–15:20 |
| WLK-003 | Both sticks control continuous solo rolling. Eligible contacted items remain attached and grow the ball, changing what can be collected. | Confirmed | Corroborated | High | P1 solo controls and growth; P2 How to Play; W1 15:43–16:14 and 17:29–17:46; W2 16:05–16:21 |
| WLK-004 | The live display shows current diameter, goal and clock. The attempt begins at 5 cm with a declared minimum of 15 cm and three minutes to roll. | Observation | Corroborated | High | P2 How to Play; W1 15:34–15:43; W2 16:04–16:13 |
| WLK-005 | The attempt continues after the minimum. Ordinary pickups raise the same measured diameter while the clock continues. | Observation | Corroborated | High | W1 17:36–17:45 and 18:20–18:42; W2 18:56–19:14 |
| WLK-006 | Expiry ends a successful roll with a rainbow and a separate result. The final diameter and elapsed time to the displayed objective are distinct values. | Observation | Corroborated | High | W1 18:42–19:55; W2 19:12–20:04 |
| WLK-007 | Current diameter constrains adhesion. The player can move from small stationery to larger fruit and other objects. The stated deadline requires reaching the size goal, though a failure and attachment shedding were not isolated in the two runs. | Observation | Corroborated | High | P1 controls and solo rules; W1 17:27–17:46 and 18:20–18:37; W2 18:58–19:12; R1 first request |

## Basic data

- Developer: Namco. North American publisher: Namco Hometek.
- Commercial target: PlayStation 2 North American English disc, 2005.
- Mechanical families: FAM-007 and FAM-010. Physical aggregation
  changes the effective scale of a rolling body under time pressure.
- Sources checked 2026-11-27.

### Sources and limits

- P1. [Namco's original PS2 press announcement](https://www.bandainamcoent.co.jp/corporate/press/namco/51/51-020.pdf),
  No. 51-020, p. 1. The Japanese release announcement specifies two-stick
  control, size-dependent adhesion and timed size objectives. Its
  Japanese July date and packaging do not specify the North American
  copy.
- P2. [Original Namco instruction pages as transcribed by RetroGold](https://retro.gold/game/44670/we-love-katamari_playstation_2_US#manual),
  How to Play and Select a Request. Establishes the control and readout
  legend and the fan selection rule. Only the manual material, with
  corroboration, is used. The catalogue metadata above it mixes editions.
- P3. [Namco's North American disc label, archived by MobyGames](https://www.mobygames.com/game/19849/we-katamari/cover/group-21450/cover-52861/)
  supplies the disc identity. [Contemporary reporting on Namco's
  shipment announcement](https://www.gamespot.com/articles/retail-loves-katamari/1100-6133917/)
  supplies the shipping date. Neither authenticates a video's disc.
- P4. [Bandai Namco's 2023 publisher notice](https://en.bandainamcoent.eu/katamari/news/we-love-katamari-reroll-royal-reverie-rolls-all-consoles-today)
  distinguishes the later remaster and its additional Royal Reverie
  challenges from the 2005 game.
- R1. [JagYui's firsthand PS2 stage guide](https://gamefaqs.gamespot.com/ps2/921111-we-love-katamari/faqs/41303),
  ALAP1. Supports the ordinary 15 cm clear threshold and the route
  progression from stationery and strawberries to spools, mandarin
  oranges and tennis balls. Its later rating and bonus thresholds
  are outside this unit.
- W1. [LongplayArchive's English NTSC PS2 capture](https://www.youtube.com/watch?v=Av-sMirmAXU).
  Confirm the Rainbow Girl request near 14:49. At 15:36 the briefing
  shows 15 cm and three minutes. The panel shows 5 cm before first
  control around 15:42. At 17:36–17:40 the ball exceeds 15 cm and
  continues rolling. At 18:42–18:49 the clock ends at 28 cm 2 mm and
  the rainbow appears. From 19:17 onward the report shows 1:54
  elapsed to the objective. The fan acknowledges the rainbow around
  19:37, and Homework Uranus appears around 19:55.
- W2. [Game Footage Archive's original PS2 hardware capture](https://www.youtube.com/watch?v=D9pNn8o1GZw).
  The recorder identifies a PS2 Slim and component capture. The same
  fan is approached around 14:40–15:20. At 16:05 the briefing shows
  three minutes and 15 cm. At 16:08–16:13 the HUD shows 5 cm before
  rolling. At 19:14 the stage stops at 21 cm 3 mm. The rainbow
  appears near 19:30, then the summary at 19:54 displays an objective
  time of 1:35. The two witnessed runs reach opposite rankings on
  threshold speed and final diameter.

## Mechanical decomposition

### Action Genes

- `ACT-008`: apply paired analog stick input to steer the same rolling
  body through the room. WLK-003.
- `ACT-341`: approach the fan and confirm her contextual request
  to initiate the corresponding first stage. WLK-002.

### System Behaviour Genes

- `SYS-1022`: a compatible contact attaches the item to the ball.
  The acquired item becomes part of the moving mass and increases
  the displayed size. WLK-003, WLK-007.

### Constraint Genes

- `CON-068`: the three-minute deadline terminates the current attempt.
  The declared target must be reached within it. WLK-004–WLK-007.
- `CON-680`: when the ball is small, only sufficiently small objects
  attach. Growth expands the eligible class along the same floor and
  furniture route. WLK-003, WLK-007.

### Information Genes

- `INF-383`: the live HUD discloses current diameter, target and
  clock during control. WLK-004, WLK-005.
- `INF-675`: the end report carries the earlier objective completion
  time separately from the final diameter. This preserves evidence of
  early attainment after play continues to expiry. WLK-005, WLK-006.

### Objective Genes

- `OBJ-218`: grow the ball past the minimum by expiry. The successful
  fan-request result shows the requested rainbow and the King sends the
  collected ball into the Cosmos as a named star. WLK-002, WLK-005, WLK-006.

### Time Genes

- `TIM-003`: physical rolling, item contacts and the mission clock
  progress concurrently during play. WLK-003–WLK-006.

## Reproducible transitions

| Start | Action | Result | Evidence |
| --- | --- | --- | --- |
| Select Meadow, Rainbow Girl available | Approach her, open her request and select Yes | The King loads the indoor roll with a declared 15 cm goal and three minutes | P2 Select a Request; W1 14:36–15:42 |
| Fresh 5 cm ball | Steer into an eligible small item | Its pickup indicator appears, it attaches and measured size increases | P1 controls; W2 16:08–16:21 |
| The ball has grown through smaller items | Steer through compatible larger items | Spools and later fruit or larger props join the same ball | R1 ALAP1; W1 17:29–17:46 and 18:20–18:37 |
| Displayed diameter first passes 15 cm before time runs out | Keep rolling | The goal has been met. The clock and further collection remain active | W1 17:36–18:42; W2 18:56–19:14 |
| Clock at zero after a successful roll | Observe the rainbow and continue through the report | The King reports final diameter and the earlier goal time separately. The fan acknowledges the rainbow | W1 18:42–19:55; W2 19:14–20:04 |

## Strategic and experiential structure

Each new item can change which nearby things the ball can attach next.
Time spent circling big objects early can be used to pick up reachable
small items instead. The minimum diameter resolves one part of the
request. The remaining clock lets the player improve the final ball.
The two result fields support comparison of threshold speed and final
growth without collapsing them into one value.

## Replay and variation

Both witnessed runs follow the first ordinary Rainbow Girl request.
They take different routes and produce different objective times and
final diameters. Later visits can offer a different timing objective.
Neither repeat timing nor meteor eligibility was evaluated.

## Adjacent systems and history

The Prince has a practice tutorial before the fan task. The supported
rolling vocabulary transfers from the original series design. Later
requests can change what success means and need individual scopes.

## Normalised genome

- Action: ACT-008, ACT-341.
- System Behaviour: SYS-1022.
- Constraint: CON-068, CON-680.
- Information: INF-383, INF-675.
- Objective: OBJ-218.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `773` (`GAME-0001`–`GAME-0773`).
- Exact genome matches: none.
- Tied near matches: `GAME-0376` — Katamari Damacy REROLL (`7 / 10 = 0.700000`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Katamari Damacy REROLL (GAME-0376)](../g-l/katamari-damacy-reroll.md) | ACT-008, CON-068, CON-680, INF-383, OBJ-218, SYS-1022, TIM-003 | Both steer a growing physical ball against a live size goal and deadline. The sequel's scope begins with a named fan's confirmed request and preserves objective time independently of final size. The REROLL scope admits impact shedding. The present witnesses do not isolate that branch. | Near, `0.700000`. |

## Taxonomy impact

Reuse eight rules for contextual request selection, steering,
adhesion, pickup eligibility, timed play and size evaluation. Add
one information rule for the distinct result fields. See
[TAXONOMY_CHANGE_516](../../../research/taxonomy-changes/TAXONOMY_CHANGE_516.md).

## Negative results

- First attainment of 15 cm did not stop either ordinary attempt.
- Neither attempt needed every item or a specific item category.
- The display and observed route do not reveal the exact pickup
  threshold for each object.
- The scoped frames do not isolate attachment shedding or the
  failed-run scene. They do not establish any meteor threshold.

## Delta summary

Add one original PS2 fan request from Yes through the measured roll
and the successful Rainbow Girl outcome.

## New facts

- Rainbow Girl's first request starts at 5 cm and asks for 15 cm
  in three minutes.
- The target can be reached before the end and further items can
  still be collected.
- The result distinguishes time at the objective from final size.

## New genes

INF-675.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

One new information rule. See
[TAXONOMY_CHANGE_516](../../../research/taxonomy-changes/TAXONOMY_CHANGE_516.md).

## New questions

Test an expired undersized run, an isolated shedding event and a new
attempt that falls below 15 cm after attaining it. Record the
retained milestone and final result separately.

## Next recommended game

Start Selection 069 with Emio – The Smiling Man: Famicom Detective Club
on Nintendo Switch.

## Why this game

The size of the object being controlled changes what it can collect.
Reaching the minimum and improving the final output are separate
decisions within one timed physical route.

## Review status

Reviewed 2026-11-27 against the release-era announcement, original
instructions and two independent play recordings. No local PS2 input
trial or binary verification.
