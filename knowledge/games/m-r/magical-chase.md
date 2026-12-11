---
game_id: GAME-0935
slug: magical-chase
game_title: Magical Chase
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-161
    - ACT-562
    - ACT-1091
  system:
    - SYS-215
    - SYS-2363
    - SYS-2364
  constraint: []
  information:
    - INF-115
  objective: []
  time:
    - TIM-003
---

# Game: Magical Chase — Two star controls in Wall Town

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Alter where the two stars travel with Ripple and where they fire as
two separate decisions while Wall Town keeps scrolling.

## Analysis scope

- Version / ruleset: first Japanese PC Engine HuCard, Palsoft
  production code PL91001, developed by Quest and released
  15 November 1991. Use a fresh single-player game on
  Wakuwaku, the standard difficulty, with the initial weapons.
- Structured analysis target: `PLAT-TURBOGRAFX-16`, the Japanese
  PC Engine branch of the platform family. The North American
  cartridge and later Japanese reprint are separate evidence targets.
- Entry: the first controllable flight in 1st Seal, Wall Town.
- Primary decision loop: steer Ripple while the stage scrolls.
  Use movement to set the free stars' arrangement and obtain the
  intended shot line. Press I with II released to toggle whether
  the stars keep their current relative positions. Hold II to fire
  and press I during that hold to toggle whether they keep their
  current shot direction. Steer around the next visible threat
  while observing what the selected lock keeps across the move.
- Exit: stop at the first shop balloon once it enters the visible
  playfield, before any contact with it or purchase.
- Included: two-axis screen placement in the automatic scroll, main
  and star fire under the same held input, the two distinct star
  locks, visible enemy and shot lines, and screening eligible
  incoming rounds with a star. Screening is a conditional rule,
  with no required contact as an acceptance criterion for this route.
- Excluded: crystal routing and score optimisation, special magic
  from a double press, purchases, equipment changes, terrain crush
  details, deliberate lives or continues, the first boss, later
  stages and ports. The manual mentions enemies that can break
  a lock, but does not place that exception in this opening sample.
- Direct-play status: no independent cartridge session or input
  trace. Rules come from the original instructions and a separate
  Japanese account. The published Japanese run and the manual
  identify the stage boundary. Exact lock state in any recording,
  hitbox size and neutral-input implementation are unmeasured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MC-001 | The Japanese 1991 PC Engine release starts on Wall Town after difficulty selection. The early route has a shop balloon, which enters the shop on contact. First visibility provides a reproducible boundary before transactions. | Confirmed | Corroborated | High | P1 pp. 3–4, 13; P2; S1; W1 |
| MC-002 | The directional pad moves Ripple in the scrolling view. A continued II press fires both her initial normal shot and the stars' shots. Her initial shot runs forward while the stars can cover other directions. | Confirmed | Corroborated | High | P1 pp. 5–8; S2, S3 |
| MC-003 | Pressing I while II is up fixes or frees where the stars sit relative to Ripple. Pressing I while holding II fixes or frees their shot direction instead. With aim free the star shot direction responds opposite to movement. | Confirmed | Corroborated | High | P1 pp. 5, 7–8; S2, S3, S4 |
| MC-004 | A star can screen only an eligible hostile round that reaches it; the manual identifies rounds with a dark outline. Visible position, incoming direction and shot paths inform which side to cover. | Confirmed | Direct | High | P1 pp. 6–8 |
| MC-005 | The manual warns that some enemy attacks can undo star fixation. The opening procedure neither needs such an attack nor claims universal motion, damage or lock persistence across stages. | Confirmed | Direct | High | P1 p. 8 |

## Basic data

- Release / origin: Quest, Palsoft, 1991, Japan.
- Platform: Japanese PC Engine, first HuCard PL91001.
- Mechanical family: `FAM-010`, real-time system pressure. Upcoming
  enemies and projectiles change while the player reconfigures cover.
- Primary sources:
  - **P1** [Palsoft Japanese instructions](https://culturejv.com/m/games/pcengine/manuals/Magical%20Chase.pdf),
    printed pp. 3–8 and 13. The control table distinguishes the
    two uses of I. The options pages show attacks from several
    sides and conditional defensive contact.
  - **P2** [Basiscape catalogue and original track notes](https://basiscape.com/store_magicalchase.html),
    identifies the original Quest release, its date and Wall Town
    as stage one. Audio was unnecessary for this review.
- Secondary sources:
  - **S1** [PC Engine Software Bible](https://www.pcengine.co.uk/HTML_Games/Magical_Chase.htm),
    explains Japanese first issue versus reprint and star support.
  - **S2** [Japanese rules account](https://pricono.blog.jp/archives/51931901.html),
    supplies the two input contexts and initial straight normal shot.
  - **S3** [PC Engine Japanese import review](https://www.supagemu.com/reviews/magical-chase),
    describes steering against scroll, inverse fire direction and keeping the
    twin stars as cover. Its date differs by a day from the original
    composers' catalogue, which controls the date here.
  - **S4** [Japanese game catalogue controls](https://w.atwiki.jp/gcmatome/pages/4750.html),
    corroborates relative star position and shot direction changing separately.
- Replays:
  - **W1** [World of Longplays Japanese run](https://www.youtube.com/watch?v=sdDl7rRHUV0),
    opening Wall Town flight and first balloon. The run supplies route
    context, while the stated controls and screen model come from P1.
- Claim IDs: MC-001–MC-005.

## Mechanical decomposition

### Action Genes

- `ACT-562`: place Ripple horizontally and vertically within the active
  scrolling passage.
- `ACT-161`: line up the current shot path with a hostile and fire
  the initial weapon by holding II.
- `ACT-1091`: press I under the chosen II state to retain or free
  either the stars' relative placement or their firing direction.
- Claim IDs: MC-002, MC-003.

### System Behaviour Genes

- `SYS-215`: live contact of effective fire changes hostile and
  player combat state while enemies and shots continue moving.
- `SYS-2363`: the two stars follow Ripple. The relative placement
  and shot direction are separately retainable. When a direction
  is locked the subsequent change of flight line does not,
  by itself, turn the stars' shots.
- `SYS-2364`: one star between Ripple and an incoming eligible
  projectile can intercept it. Ordinary star placement is a
  spatial choice because screening depends on contact.
- Claim IDs: MC-002–MC-005.

### Constraint Genes

- No separate constraint admitted. The dark-outline eligibility is
  the contact predicate of the screening transition, rather than
  a separately selected legal action.
- Claim IDs: MC-003, MC-004.

### Information Genes

- `INF-115`: read the present enemy approach, star positions and
  visible projectiles. A shot line can be inferred from recent
  fire. Nothing displays a complete future route or coming wave.
- Claim IDs: MC-002–MC-004.

### Objective Genes

- No independent objective admitted. First visibility of the
  shop is the observation boundary. The stage does not clear there.
- Claim IDs: MC-001.

### Time Genes

- `TIM-003`: the opening advances during live movement, firing and
  star adjustments rather than waiting for a selection.
- Claim IDs: MC-001–MC-003.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| First controllable flight, the stars can move with Ripple | Steer to create a useful relative placement and observe a free shot line | The viewport advances, Ripple changes screen position and free star fire can point opposite her movement | MC-001–MC-003 |
| Stars arranged on a useful side, II released | Press I and steer | The star pair retains its relative placement as Ripple moves | MC-003 |
| Star shots have the intended direction and II remains held | Press I and then move in a different direction | The current star shot direction stays fixed; Ripple still steers and her starting main fire still goes forward | MC-002, MC-003 |
| A position or direction lock is active | Press I again in the same II context | The selected lock is released and that part of star behavior responds normally again | MC-003 |
| An eligible outlined hostile shot crosses a star's position | Maintain the star between Ripple and that shot | The star can screen that contact. A missed or ineligible shot receives no screening from it | MC-004 |
| The first shop balloon appears | Stop the observation without touching the balloon | The trial ends before shopping, with flight still active | MC-001 |

## Strategic and experiential structure

Sustained fire is useful but changes what the next press of I does.
Release II to change the cover placement. Hold it to change the auxiliary
firing direction. One star formation can cover a vulnerable side while
the shot direction addresses another lane. Keeping both decisions
clear is especially useful when the scroll leaves little time to realign.

## Replay and variation

Start a fresh Wakuwaku credit with the two original stars and initial
weapons. Steer left briefly to send unlocked star fire forward, then
right to send it back. At one chosen position release II and press I,
and note how the pair follows across a vertical move. Resume holding
II and press I while the desired shot line is visible. Shift flight
direction again, and compare the shots with those from the first
free-direction pass. Press I again in the same held-II context to free
aim. Repeat on another credit if the balloon appears before all
checks fit. Do not rapidly tap II or touch the balloon.

## Adjacent systems and history

The original manual also describes special magic, upgrades and stage
completion by defeating a boss. The Japanese reissue and North American
cartridge have their own release histories. None substitutes for the
initial Japanese rules here.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-161, ACT-562, ACT-1091 | Fire ordinary shots, steer in the scroll and toggle the intended star lock |
| System Behaviour | SYS-215, SYS-2363, SYS-2364 | Live combat, separate retention of placement and aim, and conditional screening |
| Constraint | — | Screening eligibility belongs to its contact rule |
| Information | INF-115 | Read the current threats and coverage from the active view |
| Objective | — | No game-authored completion before the balloon |
| Time | TIM-003 | Threats advance during control changes |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `934` (`GAME-0001`–`GAME-0934`).
- Exact genome matches: none.
- Tied near matches: `GAME-0424` — Star Fox 64 (`4 / 14 = 0.285714`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Star Fox 64 (GAME-0424)](../s-z/star-fox-64.md) | ACT-161, ACT-562, SYS-215, TIM-003 | Both pilots steer and fire on an independently advancing route. Ripple places two companions and retains their shot direction for coverage. Fox lines up the Arwing with the Corneria arch sequence to unlock its routed successor. | Near, `0.285714`. |

## Taxonomy impact

- Add `ACT-1091`, `SYS-2363` and `SYS-2364`. See
  [Taxonomy Change 672](../../../research/taxonomy-changes/TAXONOMY_CHANGE_672.md).
- Reuse five active boundaries. Existing signatures and combinations
  remain intact.

## Negative results

- `ACT-823` concerns an alternative mode which holds the player's body
  for aiming. Ripple can continue moving under either companion lock.
- `ACT-810` uses an independent attack direction input. In the present
  scope the stars take an existing direction as a value to retain.
- `SYS-2338` requires acquired, aligned pods. The stars start equipped,
  can fire elsewhere and screen only eligible incoming rounds.
- The 934-game scan yielded one selected neighbour. No verified
  combination is a proper subset of the signature.

## Delta summary

Placement governs where the two stars can intercept. Aim governs
where their next shots travel. The held-fire state selects which
of those values to retain as the scrolling route brings a new threat.

## New facts

- [Confirmed | Corroborated | High] The current fire-button state
  selects which lock the I button changes. The stars can also
  screen outlined shots on contact (MC-002–MC-004).

## New genes

- [Confirmed | Corroborated | High] Separate input routing,
  independently retained companion values and eligible
  projectile interception add three canonical boundaries.

## New combinations

- No new combinations.

## Taxonomy changes

- [Confirmed | Corroborated | High] `TAXONOMY_CHANGE_672` records
  the evidence and distinguishes companion locks from normal aim
  and pickup-mounted or permanently aligned options.

## New questions

- Which later attacks cancel which lock?
- Does free aim read raw input or clamped motion at a screen edge?

## Next recommended game

- [Hypothesis | Limited | Medium] A Normal Lost Phone on Android.
- Optimisation criterion: retain the approved platform and era rotation.
- Expected information gain: verify an access decision that depends on
  reading a fact elsewhere on the phone.
- Backlog impact: continue Selection 088 at its third game.

## Why this game

- [Hypothesis | Limited | Medium] The first flight exposes independent
  placement and fire coverage decisions before shopping changes the kit.
