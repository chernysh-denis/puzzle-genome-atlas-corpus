---
game_id: GAME-0919
slug: klonoa-door-to-phantomile
game_title: "Klonoa: Door to Phantomile"
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-911
  system:
    - SYS-036
    - SYS-045
    - SYS-1966
  constraint: []
  information:
    - INF-192
  objective:
    - OBJ-026
  time:
    - TIM-003
---

# Game: Klonoa: Door to Phantomile — The first cliff return

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Catch one Zippoe below the cliff step. Jump with it held, then
release it downward to gain the height needed for the right-hand path.

## Analysis scope

- Version / ruleset: Namco's original Japanese PlayStation retail
  release, SLPS-01010, December 11, 1997. Vision 1-1, Breezegale,
  the first raised stone path below the Lephise statue.
- Structured analysis target: `PLAT-PLAYSTATION`, original
  Japanese disc rules and standard platform controls.
- Primary decision loop: read the lip of the raised path, wait for a
  local purple Zippoe to come within range of the ring, capture it,
  jump while holding it and spend it downward in the air. Steer to
  supported ground on the higher right-hand stone path.
- Entry and exit: begin in the final dip of the first curved cliff
  path before the capture, after the approach's stones have been
  passed. End on the raised right-hand path after the gap, before
  using the next enemy or reaching the Memory Clock.
- Included: the limited rolling view, direct horizontal movement,
  support and jump height, autonomous Zippoe movement, temporary
  one-enemy carry, second-jump release and the competing manual throw.
- Excluded: collectible credit, the optional heart-bearing shelf as a
  goal, Memory Clock activation, wind from Fan Grass, finding the
  tower entrance, later enemies, remakes and reissues as evidence of
  the Japanese retail ruleset.
- Potential scoped module: start behind the tower and test the
  airborne rescue route with the green flying enemy and its
  different initial position.
- Direct-play status: no independent PlayStation session. Reviewed
  muted frames of a Japanese-language PS1 recording and a separate
  English NTSC PS1 recording. Compared them with the original-era
  PlayStation booklet and original edition sources. The exact disc
  presses behind the captures and frame counts of inputs are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| KDP-001 | The Japanese first retail title is the 1997 PlayStation release SLPS-01010. Vision 1-1 is the Wind Village. The cliff below the statue includes a lower dip, a higher right-hand path and a small separate shelf with a heart. | Confirmed | Corroborated | High | P1, P2, C1, W1 04:14–04:18, W2 04:35–04:40, S1–S2 |
| KDP-002 | A local Zippoe moves on the curved route while Klonoa is on the lower approach. The pulse and raised route are visible at the scale relevant to the current jump. In the Japanese run a Zippoe descends toward the lower path before the capture. | Observation | Corroborated | High | P3 pp. 9–10, 16, W1 04:17–04:19, W2 04:40–04:43 |
| KDP-003 | A short directed ring pulse hitting the compatible purple enemy inflates it and gives Klonoa one temporary overhead load. The same enemy is still in the hold during takeoff. | Observation | Corroborated | High | P3 pp. 9–10, W1 04:18–04:20, W2 04:41–04:45 |
| KDP-004 | The additional jump input is available while in the air with the enemy held. The held body drops, the character rises, and the higher route can be reached while empty-handed. The Japanese capture also shows an unassisted rise falling short of the high lip. | Observation | Corroborated | High | P3 pp. 9–10, W1 04:16–04:24, W2 04:44–04:48, S1 |
| KDP-005 | A separate throw releases the same held enemy in the chosen direction instead of granting the second jump. The contemporary English booklet also disallows ear flapping during the held state. The Japanese clip demonstrates the downward branch. | Confirmed | Corroborated | High | P3 pp. 9–10, W1 04:18–04:21, S1 |
| KDP-006 | Both recorded traversals reach the stone path to the right of the optional small shelf before the next encounter. The optional heart and Dream Stone totals are outside the specified arrival condition. | Observation | Corroborated | High | W1 04:20–04:23, W2 04:45–04:48, S1–S2 |

## Basic data

- Release / origin: Namco, original Japanese PlayStation retail,
  December 11, 1997. Japanese title romanisation: Kaze no Klonoa:
  Door to Phantomile.
- Mechanical families: `FAM-007`, convert a live body into a
  carried spatial resource; `FAM-010`, acquire and spend it
  while the route and jump remain live.
- Primary sources:
  - **P1** [Namco's release chronology](https://www.bandainamcoent.co.jp/corporate/press/namco/48/48-036.pdf#page=2),
    original Japanese day and platform.
  - **P2** [PlayStation Japan's release retrospective](https://blog.ja.playstation.com/2022/07/07/20220707-klonoa/),
    names the original PlayStation release and distinguishes later editions.
  - **P3** [Original-era North American PlayStation booklet](https://www.gamesdatabase.org/Media/SYSTEM/Sony_Playstation/Manual/formated/Klonoa-_Door_to_Phantomile_-_1998_-_Namco_Limited.pdf),
    corroborates capture, alternate release, double jump and the Zippoe label.
    Its regional button labels are not treated as Japanese defaults.
  - **W1** [Game Sanran PS1 Japanese recording](https://www.youtube.com/watch?v=64am1-IrWqg&t=254s),
    shows the early cliff return in the original Japanese presentation.
  - **W2** [LongplayArchive NTSC PS1 recording](https://www.youtube.com/watch?v=adPKqoPhmug&t=275s),
    an independent English capture, used for rule and route corroboration.
- Catalogue and secondary sources:
  - **C1** [Original Japanese disc, catalogue and box](https://www.gavas.jp/products/detail.php?product_id=7254)
    and [serial record](https://psxdatacenter.com/games/J/K/SLPS-01010.html).
  - **S1** [PlayStation Vision 1-1 route guide](https://gamefaqs.gamespot.com/ps/197741-klonoa-door-to-phantomile/faqs/79124/vision-1-1-the-beginnings-of-gale-breezegale-the-wind-village),
    locates the Zippoe and the high path below the statue.
  - **S2** [Japanese Vision 1-1 route index](https://kazenokuronoa-phantomile.kouryaku.red/entry1.html),
    distinguishes the optional heart and the succeeding clock.
- Claim IDs: KDP-001–KDP-006.

## Mechanical decomposition

### Action Genes

- `ACT-008`: move along the local curved stone path and steer the
  jump into the raised right-hand landing.
- `ACT-911`: face a nearby compatible Zippoe and hit it with a
  directed Wind Bullet, rather than trying to use it on body contact.
- Claim IDs: KDP-002–KDP-004.

### System Behaviour Genes

- `SYS-036`: a supported takeoff produces a controllable airborne
  trajectory. The character must clear the lip and return to
  supported ground on the upper route.
- `SYS-045`: the living Zippoe moves independently before the
  ring pulse. Its approach changes the moment of legal capture.
- `SYS-1966`: the second jump spends the held enemy downward
  and adds upward motion. A regular throw spends the same held
  enemy without the lift.
- Claim IDs: KDP-002–KDP-005.

### Constraint Genes

No separate constraint gene is required. Range and target
eligibility are part of capture. Holding exactly one body and
requiring it for the second jump are part of the release system.

### Information Genes

- `INF-192`: the locally scrolling side view follows the
  curved cliff path, revealing the destination lip, optional
  ledge and moving Zippoe separately.
- Claim IDs: KDP-001–KDP-002 and KDP-006.

### Objective Genes

- `OBJ-026`: reach the first supported section of the right-hand
  path above the lower dip.
- Claim IDs: KDP-004 and KDP-006.

### Time Genes

- `TIM-003`: choose the capture moment while the Zippoe
  moves. Commit the second jump before the current arc settles.
- Claim IDs: KDP-002–KDP-004.

## Reproducible transitions

| Before | Input or event | Observed result | Claims |
| --- | --- | --- | --- |
| Klonoa is below the high right lip without cargo | Take an unassisted jump in the Japanese trace | He returns below the right lip | KDP-004 |
| A Zippoe approaches the dip | Face it and connect a local Wind Bullet | The purple body inflates and rides above Klonoa | KDP-002–KDP-003 |
| Klonoa is supported and holds the enemy | Jump, retaining the load on the way up | Initial ascent keeps the enemy overhead | KDP-003–KDP-004 |
| Klonoa is airborne and still holds the Zippoe | Commit the second jump | The Zippoe falls, Klonoa rises, and his hold clears | KDP-004–KDP-005 |
| Klonoa is above the lower approach with no load | Steer to the right-hand path and land | The next section can be traversed; the Memory Clock remains ahead | KDP-006 |

## Strategic and experiential structure

The local Zippoe is first an approaching obstacle and then a
one-use movement resource. Its release creates a second opportunity
to adjust the trajectory. The low attempt establishes the practical
difference between ordinary jump height and this route's extra lift.
The small heart shelf provides a visible landmark. The recorded goal
is stable contact with the upper path, independent of pickup credit.

## Replay and variation

Start in Vision 1-1 and approach the first bend under the large
statue. Identify the higher right path and the purple enemy.
Observe when the enemy moves within reach, the change to the
overhead carry state and the downward release after takeoff.
The Japanese trace catches a descending local Zippoe. The English
capture brings a Zippoe from the nearer side before jumping.
Both reach the same supported passage. The exact timing
window and the best repeatable capture position remain open.

## Adjacent systems and history

The clock and its recovery behaviour come later. The near sequel
also has a short enemy capture and downward release, but its first
Sea of Tears ledge adds contact pickup to the bounded packet.
The distinction follows the admitted routes rather than a claim
that the whole games share or differ in every rule.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-911 | Steer the avatar and capture a live enemy with the ring |
| System Behaviour | SYS-036, SYS-045, SYS-1966 | Resolve jumps and support, move the uncaptured Zippoe, spend the held body |
| Constraint | None | Eligibility is expressed in capture and expenditure |
| Information | INF-192 | Show the next cliff lip and approaching enemy in local view |
| Objective | OBJ-026 | Land on the raised stone path |
| Time | TIM-003 | Act during autonomous movement and the running jump |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `918` (`GAME-0001`–`GAME-0918`).
- Exact genome matches: none.
- Tied near matches: `GAME-0692` — Klonoa 2: Lunatea's Veil (`8 / 9 = 0.888889`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Klonoa 2: Lunatea's Veil (GAME-0692)](klonoa-2-lunateas-veil.md) | ACT-008, ACT-911, INF-192, OBJ-026, SYS-036, SYS-045, SYS-1966, TIM-003 | Both use a live target as a temporarily held choice between throw and height. The sequel's Sea of Tears route also admits contact credit for the star and stones along the upper bridge. The original's scoped path ends at the raised stone landing, without a reward requirement. | Near, `0.888889`. |

## Taxonomy impact

Reuse eight existing genes. The original PlayStation route adds
independent evidence for the capture and downward release already
defined using the sequel. It requires neither a new gene nor a
signature revision for any older game.

## Negative results

- `SYS-1966` covers the mutually exclusive uses of the held enemy.
  The reviewed jump is neither an inherent second jump with empty
  hands nor an automatic bounce on a free enemy.
- `SYS-037` can describe nearby collectibles elsewhere in Vision 1-1.
  This crossing has a spatial terminal before pickup becomes a goal.
- The alternate throw is documented. The exact range, recapture
  rules, damage and Memory Clock recovery are outside the packet.
- No verified combination is a proper subset of this scoped genome.

## Delta summary

A short-range hit changes the approaching enemy into a choice about
how to move. Keep it until airborne, spend it downward and steer
onto the previously unreached path.

## New facts

- [Observation | Corroborated | High] An ordinary jump falls below
  this ledge in the Japanese trace. Capturing a nearby Zippoe and
  releasing it downward gives the recorded higher crossing
  (KDP-002–KDP-004).
- [Observation | Corroborated | High] The crossing leaves the carry
  empty and ends at supported ground before a later enemy or clock
  is addressed (KDP-004–KDP-006).

## New genes

- [Observation | Corroborated | High] No new genes.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- No registry changes. ACT-911 and SYS-1966 retain their existing
  boundaries and now have a second game's scoped evidence.

## New questions

- How early or late can the player release the Zippoe on this arc
  and still pass above the right lip?
- Under which original rules can the previous capture source be
  regained after an early forward throw?

## Next recommended game

- [Hypothesis | Limited | Medium] Songs of Conquest, full Windows
  1.0 release.
- Optimisation criterion: document essence generation and spending
  across a single battle.
- Expected information gain: distinguish unit activation's contribution
  to a shared resource from the decision of which spell spends it.
- Backlog impact: continue Selection 086 in its approved order.

## Why this game

- [Hypothesis | Limited | Medium] A single cliff isolates holding,
  expenditure and the added lift. The original also tests whether
  the sequel's mechanic boundaries survive a different local route.
