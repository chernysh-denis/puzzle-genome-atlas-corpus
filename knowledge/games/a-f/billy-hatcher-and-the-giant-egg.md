---
game_id: GAME-0859
slug: billy-hatcher-and-the-giant-egg
game_title: "Billy Hatcher and the Giant Egg"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-341
    - ACT-1035
  system:
    - SYS-2250
    - SYS-2251
  constraint: []
  information:
    - INF-747
  objective:
    - OBJ-025
  time: []
---

# Game: Billy Hatcher and the Giant Egg — hatch Oma-Oma’s golden egg

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The egg's colour, contents, reserve, fruit positions and Emblem are
parameters of this mission.

## Analysis scope

- Version / ruleset: the original English North American 2003
  retail GameCube release, product DOL-GEZE-USA. Story Mode,
  Forest Village, Mission 1, Save Chicken Elder Oma-Oma.
  The box and disc establish the retail edition. The lead
  capture identifies NTSC GameCube. Its exact executable
  revision and physical capture hardware are unverified.
- Structured target: `PLAT-NINTENDO-GAMECUBE`. The North
  American booklet covers Rooster Call, food, the Egg Gauge,
  the elder and progression. Nintendo's UK catalogue supports
  the general mechanics and a separate regional release.
- Entry: the final hill guard has been defeated, and the
  unique golden egg is available at night. Billy already has
  the Legendary Chicken Suit. The chosen egg starts intact
  and below the threshold, with food available along the path.
- Primary decision loop: continuously guide the separate egg
  across fruit and read the resulting size and Egg Gauge.
  Once the full egg signals readiness, face it and use
  Rooster Call. Then speak to the elder and approach the reward.
- Positive terminal: the call opens that closed egg, freeing
  Oma-Oma and bringing daylight. After speaking to him,
  collect the Emblem of Courage. MISSION RESULT then confirms
  completion and Mission 2 becomes available.
- Negative branch: approaching an unready egg or satisfying
  only the growth stage leaves the rescue pending. The
  booklet specifies the maturity and facing prerequisites.
  The observed run does not intentionally break the golden
  egg or execute an early call. The precise failure and
  reset policy are outside the scope.
- Excluded: obtaining the suit, the earlier switches, hoops
  and guard encounters, alternate eggs or companions, exact
  fruit weights and counts, scoring formulas, bosses, other
  missions, multiplayer, GBA link and the Windows port.
- Direct-play status: no personal GameCube or emulator
  session. Read the original manual and observed attributed
  GameCube still frames in the background without audio.
  Two separate firsthand written routes corroborate the
  egg and Emblem order.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| BH-001 | The English retail GameCube edition and the Forest Village elder are attested. Mission 1 presents a golden egg containing Oma-Oma after the last guard. | Observation | Corroborated | High | P1, P2 pp. 6–7, 14, W1 06:16–06:31, S1, S2. |
| BH-002 | Billy remains a controllable body separate from the egg. Approach the egg and steer it in sustained contact along a supported route. The contextual R input is Dash while rolling and Rooster Call when facing the ready egg. | Observation | Corroborated | High | P2 pp. 8–10, P3, W1 06:32–07:10. |
| BH-003 | Rolling the same golden egg into loose food consumes the pickups and advances its individual growth. The Egg Gauge and changing size expose progress. Larger pickups advance growth faster in the original general rule. | Observation | Corroborated | High | P2 pp. 10, 13–14, P3, W1 06:35–07:10. |
| BH-004 | At full size, distinct rays and a highlighted full gauge appear while the egg is still intact. Hatching requires the separately addressed call when facing the mature egg. | Observation | Corroborated | High | P2 p. 10, W1 07:10–07:17. |
| BH-005 | The golden egg releases Oma-Oma. Light returns before the resumed talk prompt and before the emblem. The restored daylight changes the scene prior to mission settlement. | Observation | Corroborated | High | P2 pp. 6–7, W1 07:15–07:37, S1, S2. |
| BH-006 | Billy speaks with the elder, then takes the Emblem of Courage on the hill. MISSION RESULT and the following Mission 2 show the clearance after collection. | Observation | Corroborated | High | P2 pp. 12–14, W1 07:57–09:07, S1, S2. |

## Basic data

- Origin: Sonic Team, Sega, 2003.
- Platform and form: North American Nintendo GameCube retail
  optical disc, DOL-GEZE-USA, United States release dated
  September 23, 2003 in the edition catalogue.
- Family: FAM-007. Steering a separate rolling object to eat
  spatially placed food transforms that object's usable state.
- P1: [North American retail disc scan](https://www.vgmuseum.com/scans/gc/bhge-3.jpg)
  and [edition record](https://gamefaqs.gamespot.com/gamecube/914614-billy-hatcher-and-the-giant-egg/data).
- P2: [Sega of America GameCube instruction booklet](https://www.video-games-museum.com/en/manual/GameCube/29199_us-Billy-Hatcher-and-the-Giant-Egg.pdf#page=7),
  printed pp. 6–14 for the elder, controls, growth, maturity,
  Story Mode and award. Printed page 10 explains the explicit call.
- P3: [Nintendo official GameCube title page](https://www.nintendo.com/en-gb/Games/Nintendo-GameCube/Billy-Hatcher-and-the-Giant-Egg-267796.html),
  explaining food contact and egg growth. Its October 31 date
  is for the UK release.
- W1: LongplayArchive, [NTSC GameCube Forest Village](https://www.youtube.com/watch?v=Mj8b9Hc-3G4&t=376s),
  published May 3, 2020. Sampled the initial dialogue, small
  and partly grown states, full cue, emergence, daylight,
  the Emblem approach and result.
- S1: [Sunhawk firsthand GameCube walkthrough, Forest Village 1.1](https://gamefaqs.gamespot.com/gamecube/914614-billy-hatcher-and-the-giant-egg/faqs/29458),
  for obtaining the golden egg after its guard and using food
  near and below the hill.
- S2: [WishingTikal firsthand GameCube walkthrough, Forest Village Mission 1](https://gamefaqs.gamespot.com/gamecube/914614-billy-hatcher-and-the-giant-egg/faqs/67282),
  for hatching, morning return, speaking and collecting the Emblem.

## Mechanical decomposition

### State and objects

Billy is separate from the golden egg. He can guide its
supported rolling path by approaching from the side and
staying engaged. Fruit exists as separate world pickups.
Contact with the guided egg removes food and changes that
egg's scale and readiness. Its contents are authored, with
the golden egg holding the region's elder.

### Actions and controls

Guide movement with the Control Stick. The manual lists R
as Dash during rolling and Rooster Call when facing the
ready egg. Route the egg over visible food until the gauge
is full and the new glow appears. Address the egg with
the call. When the daylight scene returns ordinary control,
use the elder's talk interaction and move Billy, unencumbered,
toward the placed Emblem.

### Rules, constraints and timing

The food has to contact the egg. A larger pickup can confer
more growth. The threshold changes readiness while leaving
the shell closed, and the release is a separate facing
interaction. The official guidance gives a visible glow as
the positive readiness criterion. The trace does not support
precise thresholds, pickup values or a special timing window.
The on-screen elapsed time is not a causal gate here.

### Information and objectives

Read the Egg Gauge and physical scale as food is consumed.
The mature egg gains a distinct radiating highlight. Its
ordinary golden reflection is already present before growth.
The emergence and daylight show the local rescue consequence.
The conversation places the Emblem, and reaching it credits
the mission separately.

## Reproducible transitions

| Before | Action or read | Observed result | Claim |
| --- | --- | --- | --- |
| Guard cleared, golden egg newly available | Read the instruction and address the small egg | W1 at 06:20–06:37 shows the egg containing the elder and the gauge below full. | BH-001, BH-002 |
| Intact egg, visible loose fruit ahead | Steer the egg across the fruit along the path | W1 at 06:35–07:10 shows an enlarged egg and progressively filled gauge as fruit is collected. | BH-003 |
| Fully grown golden egg, still intact | Read the cue, stand facing it and use the separate call | At 07:10 a radiating glow highlights the full gauge. The following call opens the egg and Oma-Oma emerges around 07:16. | BH-004, BH-005 |
| Oma-Oma released, no Emblem collected | Return to ordinary movement after the daylight transition and talk to him | The resumed approach around 07:32 is in daylight. The dialogue then places the Emblem, distinct from the rescue. | BH-005, BH-006 |
| Red Emblem visible on the hill | Move Billy into the Emblem | W1 around 08:15–08:34 shows collection followed by MISSION RESULT. Mission 2 appears around 09:02–09:05. | BH-006 |

## Strategic and experiential structure

Choose a route for the egg itself so it touches useful food.
Progressively increasing size and gauge fill show that the
route is working. The distinct final light signals that
feeding has done its part. Use a separate call, leave the
rolling state, talk to the released actor and then pick up the
placed reward. The first appearance of daylight still leaves
a final player-controlled task.

## Replay and variation

Use the North American retail Story Mode and enter the first
Forest Village mission. After the hill guard is gone, take
the golden egg back down the path over the loose food. Compare
its ordinary highlight with the mature radiating cue. Use
Rooster Call while facing it, observe the scenery change and
then talk to the elder. Follow the Emblem marker uphill and
touch the reward. Verify the mission result and stop before
playing Mission 2. Exact distribution of fruit and scoring
contribution for the special egg stay outside the rule.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-341`, `ACT-1035` | Move Billy on foot, address the mature egg or freed elder, and steer the separate rolling egg through contact with the ground. |
| System Behaviour | `SYS-2250`, `SYS-2251` | Food grows the egg, then a separate call frees its authored occupant. |
| Constraint | None | Maturity, intactness and facing are carried in the explicit release rule. |
| Information | `INF-747` | Scale, gauge fill and the separate mature glow identify different action states. |
| Objective | `OBJ-025` | Contact the placed Emblem to credit the mission. |
| Time | None | The elapsed timer does not delimit the selected egg's readiness or outcome. |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `858` (`GAME-0001`–`GAME-0858`).
- Exact genome matches: none.
- Tied near matches: `GAME-0440` — Scribblenauts (`3 / 13 = 0.230769`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0440` — Scribblenauts | `ACT-008`, `ACT-341`, `OBJ-025` | Maxwell writes a noun and directs the resulting object to satisfy a wanderer's need, then collects the Starite. Billy steers an existing container across food, waits for the readiness cue and opens it before the conversation and separate reward. | Near, `0.230769` |

## Taxonomy impact

Reuse walking, addressed interaction and contact with an authored
progress token. Add guided rolling of a separate prop, bounded
food-contact growth, commanded release from a mature container and
its readiness cue. See
[Taxonomy Change 598](../../../research/taxonomy-changes/TAXONOMY_CHANGE_598.md).

## Adjacent systems and history

Ordinary eggs can release different items or Egg Animals. The
golden egg is the authored exception containing this elder.
Combat, shell durability, alternate pickups and later egg
abilities are outside the admitted route. The displayed stage
score does not establish how ordinary hatch bonuses work.

## Delta summary

One existing rolling container has a growth resource separate
from ordinary movement. A visible threshold enables an explicit
release, whose local outcome changes the scene. A later dialogue
and token acquisition close the mission.

## New facts

- Fruit contact enlarges the golden egg and fills its gauge.
- A fully highlighted gauge can coexist with an unopened shell.
- Daylight returns before the mission's Emblem is collected.

## New genes

- `ACT-1035`, `SYS-2250`, `SYS-2251` and `INF-747`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Four additions and three reuses. Earlier signatures remain unchanged.

## Negative results

- No native play or exact disc revision.
- No direct test of early call rejection or golden-egg reset.
- No automatic hatch at the first visible mature state.

## Follow-up

Compare an early call, a mature call and a destroyed golden
egg on the same known retail revision. Identify exact resets
only after observing them.
