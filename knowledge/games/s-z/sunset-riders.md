---
game_id: GAME-0799
slug: sunset-riders
game_title: Sunset Riders
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-983
  system:
    - SYS-045
    - SYS-215
    - SYS-911
    - SYS-2151
    - SYS-2152
  constraint:
    - CON-183
  information:
    - INF-192
    - INF-235
  objective:
    - OBJ-080
  time:
    - TIM-003
---

# Game: Sunset Riders

## Analysis scope

- Version / ruleset: Konami's commercial 1991 arcade release, original
  English four-seat-capable cabinet rules, one active player as Steve
  during Stage 1. The original-board-attributed recording exposes the
  four seats and one active player. Its exact region, ROM revision,
  cabinet difficulty and life settings were not independently established.
- Structured analysis target: `PLAT-ARCADE-CABINET`, Stage 1 from the
  burning bridge approach to the Simon Greedwell stage handoff.
- Entry: Steve reaches the left approach to the wooden bridge after
  the earlier farm and herd. The stage is in normal live play. Take
  the current weapon state and remaining lives from that arrival.
- Primary decision loop: choose where to run, jump or change height as
  the bridge fire, cattle and ordinary foes move. Drop through the
  indicated bridge opening to travel below the flames. Clear the next
  herd by shifting height and moving across the available footing.
  At Greedwell's fixed upper doorway, reposition to address his cover
  and then fire into an exposed interval, while avoiding projectiles,
  falling barrels and the ordinary window attackers.
- Positive exit: defeat Greedwell, let the displayed bounty settle into
  score and reach the next wanted-poster presentation. Stop before
  controlling the next stage.
- Negative exit: exhaust the available lives without a paid continue.
  A single lethal hit can spend one life even in the same encounter.
- Included: direct movement and fire, directional changes of height,
  moving hazards, hostile approach, separately breakable and renewable
  barrel cover, local response cues, the current life budget, and
  a first-boss payout that gates the next stage.
- Excluded: the earlier badge and doorway acquisitions, picking a
  character, alternative weapons as separate mechanics, measured
  slide collision frames, exact damage values, required weak-point
  claims, multiplayer, coin/continue economics, later stage play,
  SNES and Mega Drive conversions and reissue menu features.
- Direct-play status: no local cabinet or verified input trace. The
  Konami operator booklet supplies controls and life rules. One silent
  sampled recording is attributed to real Konami hardware and includes
  cabinet control views. A separate MAME route uses Cormano in a
  two-seat presentation and corroborates only the shared stage geometry,
  hazards and boss transitions. Its ROM and settings are also unknown.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `SR-001` | The target is Konami's 1991 arcade game with four independently addressed seats and one active Steve in W1. The later licensed Arcade Archives versions are different distributions. | Observation | Corroborated | High | P1, P2, P3, W1 |
| `SR-002` | The lever addresses movement and aim, distinct buttons commit fire and jump, and up or down with jump changes floors at the matching positions. The bridge cue indicates the downward route and the player traverses below fire that remains above. | Observation | Corroborated | High | P1, W1, W2 |
| `SR-003` | Scripted cattle cross the local stretch. The backs can provide brief moving footing while lower contact is dangerous. The route prompt points right and the threat passes without defeating the herd. | Observation | Corroborated | High | P1, W1, W2 |
| `SR-004` | Greedwell occupies the elevated center opening behind two independently addressed barrels. A shot can dislodge a barrel, which drops into the lower lane, and the boss can be hit through the uncovered path. A barrel can be restored while the same encounter continues. Precise timing, cover replacement conditions and every legal attack angle were not isolated. | Observation | Corroborated | High | P1, W1, W2 |
| `SR-005` | Ordinary enemies attack from ground and side openings while the center target remains in place. Their elimination and the boss's defeat are separate. Local flashes, projectiles and barrel position expose the changing firing geometry. | Observation | Corroborated | High | W1, W2 |
| `SR-006` | Hazard or projectile contact can remove a life. The separate route shows recovery to the same local fight with remaining stock. Original operator life counts are configurable. Neither witness establishes the default configuration for every board. | Observation | Corroborated | High | P1, W1, W2 |
| `SR-007` | The posted first reward is 10,000 score units styled as dollars. W1 shows the target's defeat, the separate reward count-up and the next wanted poster. The recorded endpoint does not establish a minimum required barrel count. | Observation | Corroborated | High | P1, W1, W2 |

## Basic data

- Release / origin: Konami, 1991 commercial arcade release.
- Platform: original arcade cabinet controls, with a selected solo body
  in the four-seat ruleset. Player color, charge configuration and board
  identifiers are carrier parameters.
- Mechanical families: tactical forecast and counterplay (`FAM-009`)
  and real-time system pressure (`FAM-010`). Live position determines
  both access to alternate support and the shot path across moving threats.

### Sources and limits

- P1 — [Konami arcade instruction manual, part 064400](https://r.mprd.se/MAME/manuals/arcade/ssriders.pdf).
  Printed p. 2 identifies the lever, jump, direction-specific floor changes,
  assignable seat and fire commands, harmful falling barrels and bulls, and
  reward upon stage-boss defeat. Printed p. 4 documents configurable lives.
- P2 — [Konami's product and original-hardware listing](https://www.konami.com/games/jp/ja/products/dl_sunsetriders_arcade_c/).
  Identifies the arcade origin separately from the later downloads.
- P3 — [HAMSTER licensed Arcade Archives listing](https://www.arcadearchives.com/en/title/aca-117/).
  Confirms the 1991 Konami release and documents the 2020 reissue
  separately. Its wrapper features do not supply rules for this packet.
- W1 — [Vectrex4Life original-hardware-attributed run](https://www.youtube.com/watch?v=OVoSAzy4UuE&t=183s).
  The Stage 1 poster and approach begin earlier at about 2:05. The scope
  enters just before the 3:06–3:10 bridge drop, then shows the second cattle
  stretch at about 3:27–3:36. The first boss is in the center at 3:43.
  At 3:57 one barrel visibly falls to street height, and Steve's aimed fire
  reaches Greedwell from below through the ensuing opening. The boss falls
  around 4:06–4:08. The 10,000 reward is shown about 4:16 and the next
  poster starts about 4:20. Hardware attribution is the recorder's.
- W2 — [RETRO GAMEBOX MAME corroboration](https://www.youtube.com/watch?v=R_JZ-HyHEi4&t=188s).
  Cormano's different character and two-seat presentation are visible.
  The bridge geometry appears around 2:30. At about 3:18–3:20 defeat and
  recovery leave the same boss encounter visible. Around 3:24 only the
  left center barrel remains, and around 3:33–3:34 paired cover is again
  visible. This is shared-rule evidence rather than a PCB match.
- C1 — [MAME source enumerating commercial board revisions](https://github.com/mamedev/mame/blob/master/src/mame/konami/tmnt2.cpp).
  Lists separately identified two- and four-player variants. It does
  not identify the binaries in the recordings or supply boss thresholds.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Walk and jump the active avatar through the authored
  street, bridge and arena. SR-002–SR-003.
- `ACT-161` — Address an eligible hostile or barrel with the selected
  shot direction. Reposition before firing if the object is otherwise
  shielded or outside the current line. SR-004–SR-005.
- `ACT-983` — Request a change to the authored upper or lower support
  with lever direction plus Jump. Near the marked bridge position
  descend to the lower route. SR-002.

### System Behaviour Genes

- `SYS-045` — Ordinary foes, including those approaching from ground
  and side openings, move according to their own live paths. SR-005.
- `SYS-215` — The avatar, ordinary hostile attacks and boss shots
  exchange separate effects in live play. SR-004–SR-005.
- `SYS-911` — A lethal hit spends a live body and remaining stock
  can return an active body in the encounter. SR-006.
- `SYS-2151` — An eligible hit can dislodge each barrel from the
  boss's elevated cover. Its fall enters the lower route. The opening
  gives a separate shot opportunity and cover can return. SR-004.
- `SYS-2152` — The active ground-level cattle stream advances with
  a harmful low approach and temporarily usable backs. Use a jump
  and continuing movement to traverse it. SR-003.

### Constraint Genes

- `CON-183` — With no further usable life, the current credit can
  end. No continue is part of the scoped run. SR-006.

### Information Genes

- `INF-192` — Read nearby geometry and its height-change cue from the
  local side view, including the supports above and below the bridge.
  SR-002–SR-003.
- `INF-235` — Read the current enemies, emitted shots, barrel
  positions and hit flashes in the running view. SR-004–SR-005.

### Objective Genes

- `OBJ-080` — Defeat the required elevated guardian and settle the
  payout to cross into the next stage presentation. SR-007.

### Time Genes

- `TIM-003` — Movement, traversal choices and fire remain available
  while hazards and the boss state change. SR-002–SR-005.

## Reproducible transitions

| Before | Action | Result | Evidence |
| --- | --- | --- | --- |
| Steve stands on the bridge approach and flames occupy the upper route. | Travel to the downward cue and use Down with Jump. | The avatar can move below the platform while the upper hazard remains. | SR-002, W1 at 3:06–3:10 |
| The later cattle line crosses the reachable ground. | Jump above the approaching animals and move over or between the passing backs. | Upper contact can briefly support Steve. Lower contact is hazardous. | SR-003, W1 at 3:30–3:35 |
| Greedwell is in the elevated opening with barrels in front of him. | Align an upward line with a barrel and continue to avoid lower falling objects. | An addressed barrel drops into the street. The exposed path permits different shots from the blocked one. | SR-004, W1 about 3:57 |
| The boss remains active after one barrel was removed. | Continue fighting while trackable cover changes. | The two-seat witness shows paired cover present again. The exact replacement timer and triggers remain unestablished. | SR-004, W2 at 3:24–3:34 |
| Ordinary foes are still separate from the required guardian. | Land sufficient shots on Greedwell during exposure and allow settlement. | He falls and the reward is credited separately before the next wanted poster. | SR-005, SR-007, W1 at 4:06–4:20 |

## Strategic and experiential structure

- Lower and upper routes are mutually relevant options. The lower bridge
  lane clears the fire without requiring the fire to be disabled.
- The falling cover is temporarily an obstacle at two different heights.
  A successful displacement changes the aim opportunity but can worsen
  the street path under the boss.
- The active cattle are moving positional hazards rather than a set of
  mandatory defeated targets. The bounty, in contrast, needs its distinct
  guardian defeated.

## Replay and variation

- The captures use different player bodies, weapon behavior and seat
  presentation. Only shared route and boss geometry support observations
  across these records. Exact speed, enemy count and damage are unmeasured.
- A route that loses lives or permits the cover to renew can show different
  final positions and timing while retaining the same progression rule.

## Adjacent systems and history

- The operator booklet documents additional slide and badge rules. The
  working shots carried into this packet do not establish exact pickup
  behavior outside the bounded section.
- Console ports and the licensed reissue may package the stage with
  different settings or menus. The digital link is a legal related release.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161`, `ACT-983` | movement, jump, aimed shot, up/down plus Jump |
| System Behaviour | `SYS-045`, `SYS-215`, `SYS-911`, `SYS-2151`, `SYS-2152` | hostile movement, live damage, life return, cover and cattle |
| Constraint | `CON-183` | finite lives on one credit |
| Information | `INF-192`, `INF-235` | local terrain cue, subjects, shots and cover state |
| Objective | `OBJ-080` | required boss, 10,000 bounty display and next-stage handoff |
| Time | `TIM-003` | live advance of threats and positional player input |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `798` (`GAME-0001`–`GAME-0798`).
- Exact genome matches: none.
- Tied near matches: `GAME-0462` — Metal Slug 3 (`9 / 22 = 0.409091`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0462` — Metal Slug 3 | Direct traversal and aimed attacks, live foes, finite-body replacement, local route and combat cues, and a guardian-opened next stage. | Metal Slug 3's documented first-mission branch uses a moving boat, finite special ammunition and a controllable damage-buffered tank. Sunset Riders uses an under-bridge route, cattle backs and shootable cover that falls out of an elevated boss position. | Near, `9 / 22 = 0.409091` |

## Taxonomy impact

- Ten Active definitions reused and three added. See
  [Taxonomy Change 539](../../../research/taxonomy-changes/TAXONOMY_CHANGE_539.md)
  for height-change input, falling renewable cover and moving support hazard.

## Delta summary

## New facts

- [Observation | Corroborated | High] The downward bridge route preserves
  ordinary movement and firing while the upper flames remain.
- [Observation | Corroborated | High] Shootable cover can enter the street
  as a separate falling hazard, and restored cover can re-block the boss
  while the same encounter is still running.

## New genes

- [Observation | Corroborated | High] `ACT-983`, `SYS-2151`, `SYS-2152`.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_539` admits three
  definitions and preserves earlier game signatures.

## Negative results

- [Observation | Limited | High] No controlled proof of exact barrel
  durability, frame windows, required barrel count or placement rules
  across revisions and characters.
- [Observation | Corroborated | High] Ordinary window enemies remain
  distinct from the mandatory posted target. The payout follows the
  boss defeat, not the first dislodged barrel.

## Follow-up

- Inspect a verified cabinet revision for cover replacement, exact impact
  windows and a branch with different angles or life-stock outcomes.
