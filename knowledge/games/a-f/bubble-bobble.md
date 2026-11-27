---
game_id: GAME-0767
slug: bubble-bobble
game_title: "Bubble Bobble"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-964
  system:
    - SYS-036
    - SYS-037
    - SYS-045
    - SYS-1925
    - SYS-2085
    - SYS-2086
    - SYS-2087
  constraint:
    - CON-183
  information: []
  objective:
    - OBJ-029
  time:
    - TIM-003
---

# Bubble Bobble

## Analysis scope

- Version / ruleset: Taito's original commercial 1986 arcade
  release, English-text solo Normal game, Round 1. The 1986
  sales flyer and licensed Romstar cabinet instructions identify
  the arcade target. W1's Normal segment anchors the reconstruction.
  W2 and W3 corroborate shared transitions under the stated limits. No ROM
  revision, operator difficulty or cabinet hardware was verified.
- Structured analysis target: `PLAT-ARCADE-CABINET`. See the
  [platform metadata](../../platforms/games.json).
- Entry: a fresh single-player credit reaches Round 1 after
  the opening story. Bub can act on the lower floor; three
  free enemies descend into the fixed-screen tiered room.
- Primary decision loop: steer and jump across the ledges,
  approach a free enemy along a short firing line, blow a
  bubble to contain it and follow the rising captive to
  rupture it with body contact. Use a bubble as a foothold when
  helpful. Group ruptures for score or finish captives sooner.
  Repeat until the required enemy set is defeated.
- Positive exit: the last enemy is defeated, the score and
  remaining lives are carried forward and Round 2 loads
  automatically. Optional surviving score items do not block
  advancement. Stop at the successor's readiness display.
- Negative branch: a captive still counts until defeated.
  Waiting can let one escape and force another capture.
  Free enemies remain dangerous; losing the finite life
  reserve ends the current credit without a successful clear.
- Included: live steering and jumps, enemy motion, local
  bubble shot, rising captive, contact burst and bounce,
  higher grouped burst score, contact score pickups, finite
  life reserve and automatic clear of the three-enemy round.
- Excluded: attract-mode control, Super or code-altered modes,
  a second player, purchased continuation, exact escape or
  round-time thresholds, scoring tables, particular item-drop
  formulas, later rounds and endings, console ports and bundled
  recreation features.
- Direct-play status: no personal cabinet execution or input
  check. Contemporary release and operator material was
  compared with silent background frames from three
  recordings of the arcade rules.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| BB-001 | Taito released Bubble Bobble commercially for arcades in 1986. The target is a fresh solo Round 1 of the standard rules. | Confirmed | Corroborated | High | P1; P2; P3; W1 01:17–01:23 |
| BB-002 | The player uses lateral movement, Jump and a distinct Bubble button. A close, directed bubble can capture a moving enemy. A captive rises with the bubble while other enemies move. | Observation | Corroborated | High | P2 p. 7; W1 01:21–01:26; W2 00:29–00:39; W3 01:16–01:19 |
| BB-003 | Contact with a held enemy's bubble can burst it and defeat the enemy. The Jump rule also permits bouncing on bubbles, including the player's. | Observation | Corroborated | High | P2 p. 7; P4; W1 00:14–00:25 and 01:22–01:29; W2 00:37–00:45 |
| BB-004 | Bursting several occupied bubbles together can yield a higher score. Optional scoring objects occupy the field and credit points when touched. | Observation | Corroborated | High | P2 p. 7; W1 00:19–00:25; W2 00:43–00:48; W3 01:18–01:29 |
| BB-005 | The last required enemy's defeat completes the round. The next room loads automatically with the current score and life reserve, including when an optional pickup is still on the old field. | Observation | Corroborated | High | W1 00:29–00:32 and 01:27–01:36; W2 00:44–00:55; W3 01:26–01:34 |
| BB-006 | Captivity has a limited duration; free enemies threaten the player's finite credit. The exact release time, enrage trigger and full life-loss boundary were not isolated in the sampled round. | Observation | Limited | Medium | P2 arcade settings; W1 and W3 live reserve; W4 game description; W1 written notes |

## Basic data

- Developer and original arcade publisher: Taito. Romstar
  distributed a licensed commercial cabinet kit in the United States.
- Target: original 1986 arcade Round 1. The authorised Arcade
  Archives product link establishes legal availability for
  interested players. That reissue is outside the analysis target.
- Mechanical family: FAM-010. Enemies and bubbles move under
  a live clock while the player positions to trap and rupture.
- Sources checked 2026-11-27.

### Sources and limits

- P1. [Taito's 1986 Japanese arcade sales flyer](https://flyers.arcade-museum.com/videogames/show/145),
  held by the International Arcade Museum, identifies the
  original arcade product.
- P2. [Licensed Romstar arcade manual, 1986](https://manuals.plus/m/24d0c2f7143264e09419789a4f27e4ad4e0872e8350deccaa0487b42132b4bc8).
  Its Game Operation section on printed p. 7 documents the
  ordered capture, burst and collect sequence and jumping on
  bubbles. The control panel and settings identify separate
  inputs and operator-adjustable stock and awards.
- P3. [Hamster's authorised Arcade Archives listing](https://www.arcadearchives.com/en/title/aca-035/)
  identifies Taito, 1986, and the arcade game's subsequent
  authorised release. Reissue conveniences are excluded.
- P4. [Numskull and Taito Quarter Arcade manual](https://device.report/m/17aaf9f0e89eb32781099b15849c8e99f817d1fb2e45a226567c190ded2ec709)
  confirms the held button in its explanation of bouncing
  on bubbles. It documents a recreation, so the operator
  manual and original arcade display establish the target rule.
- W1. [AL82 Retrogaming Longplays, Normal arcade segment](https://www.youtube.com/watch?v=kTR0xqRCfUk).
  The video's first 32 seconds show the game's own instructional
  attract sequence. The played Round 1 is separately visible
  after 01:17. At 01:21–01:28 the left-hand group is captured,
  rises and is burst. Round 2 appears by 01:35. The uploader
  describes the normal segment and later Super segment
  separately. The written commentary mentions escapes and
  contact danger. No hardware provenance is asserted.
- W2. [Replay Burners, solo run by ZEK](https://www.youtube.com/watch?v=72hZwt_7KLs).
  Captured with MAME32 0.61. Normal is selected around 00:15,
  but the uploader reports using all three title-screen codes.
  Use this only to corroborate shared bubble transitions.
  At 00:30–00:43 three
  occupied bubbles rise on the left, later gathering near
  the ceiling. A long rupture group at 00:44 clears the
  remaining enemies. At 00:52–00:55 the next layout and
  Round 2 readiness appear. The later ending and attract
  label do not supply rules for this opening.
- W3. [Arcade Playthrough recording](https://www.youtube.com/watch?v=4rahO3SY628).
  The uploader notes using a MAME cheat on some stages. At
  01:14–01:34 Round 1 visibly follows ordinary captures and
  rupture-based defeats. Use it only as a supplementary
  witness to the pickup and handoff transition. A banana remains at the old floor after the
  enemies are gone. The round changes regardless. The border
  around the captured screen is outside the original playfield.
- W4. [ArcadeItalia Japan v0.1 catalogue description](https://adb.arcadeitalia.net/dettaglio_mame.php?game_name=bublbobl).
  Its arcade rules describe delayed escape and the finite
  life reserve. The round samples do not time a single
  captive through full expiry.

## Mechanical decomposition

### Action Genes

- `ACT-008`: steer Bub and jump among the three tiers and
  the floor, including following a captive up a side shaft.
  BB-002.
- `ACT-964`: fire a short-range capture bubble in the facing
  direction independently of jumping. A compatible target must
  intersect it before the capture window passes. BB-002.

### System Behaviour Genes

- `SYS-036`: live jumps rise, fall and land according to
  support and body motion. BB-002.
- `SYS-037`: overlap a free score collectible with Bub to
  collect it and credit the score before the successor loads.
  BB-004.
- `SYS-045`: free enemies traverse ledges and descend through
  the side gaps without player input. BB-002.
- `SYS-1925`: once captured, the enemy remains inside the
  rising moving bubble and leaves its free walking route.
  BB-002, BB-006.
- `SYS-2085`: a qualifying body contact ruptures an occupied
  bubble and settles the contained enemy's defeat. Firing and
  capture alone have not satisfied the defeat. BB-003.
- `SYS-2086`: the jump state enables an intact bubble to act
  as temporary elastic support for the player. BB-003.
- `SYS-2087`: grouped ruptures of occupied bubbles can
  increase the defeat score before any pickup. BB-004.

### Constraint Genes

- `CON-183`: the current credit is limited by its finite
  life reserve. Later continue or bonus settings cannot be
  inferred from the sampled Round 1. BB-006.

### Information Genes

No separate information rule was isolated. The occupied
bubble and visible counters inform the live route. The
remaining lifetime of an individual bubble is not given
as a numeric timer.

### Objective Genes

- `OBJ-029`: finish the local round by defeating its
  complete required hostile set while the credit remains
  viable. Optional score items are not members. BB-005.

### Time Genes

- `TIM-003`: the scene keeps advancing between inputs.
  Enemies walk and bubbles rise while the player aims,
  jumps and approaches a contact. BB-002, BB-006.

## Reproducible transitions

| Start | Action | Result | Evidence |
| --- | --- | --- | --- |
| Round 1 begins with three moving enemies | Approach the left shaft and fire across an enemy's current height | A bubble changes from shot to visible moving captive. The other enemies continue on their route. | W1 01:21–01:25; W3 01:16–01:19 |
| An enemy is enclosed and rising | Leave it unpopped while changing ledges | The enemy remains counted and moves with the bubble. No next round begins. | W2 00:31–00:43 |
| The bubble is intact below the route | Hold Jump on approach to ride the contact upwards | The bubble can act as a foothold instead of the ordinary burst during the contact. | P2 p. 7; P4; W1 00:23–00:25 |
| Two or more captives gather within reach | Move the avatar into burst contact with the group | Multiple occupied bubbles rupture in the same sequence and award grouped score. Field pickups can follow. | W1 00:19–00:25; W2 00:43–00:46 |
| Last enemy is gone and optional score food remains | Leave the food untouched until the transition | The cleared screen scrolls away and Round 2 becomes active with the accumulated score. | W3 01:28–01:34 |

## Strategic and experiential structure

The position where a bubble is fired is not usually the
position where the enemy is finished. A shot buys a short
separation from that enemy, but the player must reach the
bubble before losing the opportunity. With several captives
rising in one shaft, there is a reason to wait and approach
the group rather than burst the first one alone. A live,
untrapped enemy can still interrupt that approach. Score
items reward a reachable detour without defining clearance.

## Replay and variation

W1 and W3 approach the initial set at the left of the upper
tiers and clear it before the bubbles stay together long.
W2 waits for all three captives to rise, adds more bubbles
and bursts the group near the ceiling. All three reach
Round 2. They differ in points, intermediate pickups and
room colour, so neither route nor the resulting number is
treated as the single standard outcome.

## Adjacent systems and history

Cabinet settings can affect starting reserves and extra-life
awards. The official manual also discusses elemental and
charm effects. This record stops at the first round's
ordinary capture loop and does not generalise those items,
dual-player contact or the late-game route.

## Normalised genome

- Action: ACT-008, ACT-964.
- System Behaviour: SYS-036, SYS-037, SYS-045, SYS-1925,
  SYS-2085, SYS-2086, SYS-2087.
- Constraint: CON-183.
- Information: none separately established.
- Objective: OBJ-029.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `766` (`GAME-0001`–`GAME-0766`).
- Exact genome matches: none.
- Tied near matches: `GAME-0692` — Klonoa 2: Lunatea's Veil (`5 / 16 = 0.312500`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Klonoa 2: Lunatea's Veil (GAME-0692)](../g-l/klonoa-2-lunateas-veil.md) | ACT-008, SYS-036, SYS-037, SYS-045, TIM-003 | Both combine directed live movement, airborne arcs, autonomous walkers and contact pickups. Klonoa holds a struck Moo next to his body and spends it to gain height at a particular ledge. Bub lets his captive rise independently, separately jumps or bounces to reach it, then bursts it to clear the finite hostile set. | Near, `0.312500`. |

## Taxonomy impact

Admit the directed capture shot separately from its contact
settlement, the alternative use of bubbles as support and
the incentive to rupture nearby captives together. Reuse the
existing rising-bubble rule, since the contained enemy moves
with the parent bubble as in the earlier carrier case.
See [TAXONOMY_CHANGE_509](../../../research/taxonomy-changes/TAXONOMY_CHANGE_509.md).

## Negative results

- A captured enemy is not removed by capture alone.
- A missed or empty bubble does not count toward the required
  hostile set.
- Optional food does not have to be taken before advancement.
- The early recordings do not isolate a precise timing,
  combo-score function, hitbox or operator setting.

## Delta summary

Add the arc from a fresh Round 1 start to the Round 2
handoff under Taito's standard solo arcade rules.

## New facts

- A projectile bubble can move an enemy onto a new route
  while keeping it in the required hostile set.
- The player can use an intact bubble as support or burst
  a captive as the input and contact conditions allow.
- Grouped defeats reward positioning but food pickup is
  optional for stage clearance.

## New genes

ACT-964, SYS-2085, SYS-2086 and SYS-2087.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

One action and three live system behaviours. See
[TAXONOMY_CHANGE_509](../../../research/taxonomy-changes/TAXONOMY_CHANGE_509.md).

## New questions

Test whether a fully isolated first-round captive always
escapes at the same age with the operator settings fixed.
Use matched input traces to distinguish jump support, upward
body contact and multi-bubble propagation at the same height.

## Next recommended game

Continue Selection 068 with Knights in Tight Spaces, on
the released Windows Steam base game.

## Why this game

The same object is a capture tool, a moving container and
a step. The opening screen makes these roles and the separate
defeat boundary visible with little campaign context.

## Review status

Reviewed 2026-11-27. Primary arcade manuals and three silent
first-round recordings establish the main loop and successor.
Underlying board revisions and exact time thresholds remain
unverified.
