---
game_id: GAME-0975
slug: tempest-2000
game_title: Tempest 2000
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
  system:
    - SYS-2422
    - SYS-2423
  constraint:
    - CON-983
  information: []
  objective:
    - OBJ-029
  time:
    - TIM-003
---

# Game: Tempest 2000 — Intercept power-ups on the rim and between webs

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Steering along the first web's rim selects the lane of ordinary
fire. An eligible kill sends out a separate power-up. Contact
as the first web clears can also change the reward on the next one.

## Analysis scope

- Version / ruleset: original 1994 Atari Jaguar cartridge,
  `PLAT-ATARI-JAGUAR`. Atari's 1994 retail catalogue lists
  model J9010E. Select one-player Tempest 2000 mode and the
  first web. Atari's April 13 shipping announcement names
  the Jaguar cartridge and its four modes.
- Entry: start the first blue circular web at zero score
  with the standard Blaster on the rim.
- Primary decision loop: choose a rim corridor, fire inward
  as enemies advance, and move into the outward path of a
  released pickup. Continue against the finite wave. With
  the web clear, observe the additional pickup contact
  during departure and check its effect on the next web.
- Exit: the ship has entered the second, square web.
  Collect its first available power-up to verify the
  carried override, then stop before continuing that wave.
- Included: steering and matched inward firing, live enemy
  approach, the distinct first Particle Laser pickup,
  ordinary enemy clearance, descent and the exit pickup's
  one-time A.I. Droid override. The recording shows other
  rewards on the first web. Their full sequence, thresholds
  and tactical branch rules are outside this trace.
- Excluded: subsequent combat on the second web, later
  enemy classes, all-bonus completion, key saves, exact
  hitboxes or drop counts, other cartridge modes, later
  ports and compilations.
- Direct-play status: no independent Jaguar session. The
  original Jaguar-rules longplay shows the mode's pickups
  and level advance. Atari's manual identifies the controls.
  The capture does not verify hardware, controller inputs
  or a cartridge checksum.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| T2K-001 | Atari shipped the 1994 cartridge for Jaguar. Its 1994 product catalogue lists J9010E. The cartridge includes Tempest 2000 as a distinct mode. | Confirmed | Direct | High | P1, P2, P3 |
| T2K-002 | Left and right move the ship along the rim; default B fires inward through the addressed corridor. Flippers climb from the core and may change corridor. | Confirmed | Corroborated | High | P1, R1 |
| T2K-003 | An eligible kill releases a separate outward pickup. The first observed pickup changes the current gun to Particle Laser on contact, after the preceding defeat has already scored. | Confirmed | Corroborated | High | P1, R1, S1, S2 |
| T2K-004 | After the circular web's finite wave ends, the ship descends through its core. The following square web appears with the retained score and recharged SuperZapper. | Confirmed | Corroborated | High | P1, R1, S1 |
| T2K-005 | A pickup intercepted during departure triggers the exit acknowledgement. The next web's first collected pickup grants an A.I. Droid instead of the ordinary opening effect. | Confirmed | Corroborated | High | R1, S1 |

## Basic data

- Release / origin: Llamasoft developed the Jaguar game and
  Atari Corporation published the original cartridge.
- Mechanical family: `FAM-010`, real-time system pressure.
  Enemy ascent and an outward pickup continue while the
  player moves along the rim and fires.
- Primary sources:
  - **P1** [Atari's original cartridge manual](https://static.atariage.com/manual_html_page.php?SoftwareID=2528),
    default controls, labelled web geometry, Flippers,
    separate power-up contact and Particle Laser effect.
  - **P2** [Atari's April 13, 1994 shipping announcement](https://www.neperos.com/article/pqo01832d89c3ed9),
    as archived in Central Atari Information Network.
  - **P3** [Atari's 1994 retail catalogue at AtariAge](https://atariage.com/catalog_overview.php?CatalogID=69&SystemID=JAGUAR),
    p. 8 listing and model identity. The catalogue alone is
    insufficient to show release for its other announced titles.
- Recorded play:
  - **R1** [Georgc3's original Jaguar-rules longplay](https://www.youtube.com/watch?v=1Bj3GM148OM&t=101s).
    At 1:44 the regular Blaster is on the circular web.
    At 1:47–1:48 the score already reads 150 while the
    pickup approaches separately. By 1:49 the Particle Laser
    message appears after contact. The continuing wave and
    further rewards remain on the circular web. At 2:35,
    the score settles at 9,750. At 2:36–2:37 the departing
    Blaster meets a remaining pickup and receives the
    repeated Yes acknowledgement. At 2:42–2:45 the game
    reports recharged SuperZapper. The square successor is
    visible at 2:47–2:49. At 2:54 its first acquired
    pickup awards an A.I. Droid.
- Secondary sources:
  - **S1** [BHodges080's Jaguar FAQ](https://gamefaqs.gamespot.com/jaguar/586908-tempest-2000/faqs/55664),
    power-up effects, per-web recharge and the special first
    reward after exit contact.
  - **S2** [Atari Explorer Online, issue 5, 1994](https://www.neperos.com/article/pwn9dx7ab93f8557),
    original-era review of the Jaguar rules, including
    power-up interception and ordinary first reward.

## Mechanical decomposition

### Action Genes

- `ACT-008`: steer the Blaster around the playable rim.
  Claims T2K-002–T2K-003.
- `ACT-161`: fire the current weapon at an aligned hostile.
  Aim is determined by movement. Claim T2K-002.

### System Behaviour Genes

- `SYS-2422`: eligible defeat releases a travelling pickup.
  It takes separate contact to obtain the current effect.
  Claim T2K-003.
- `SYS-2423`: a departure pickup sets a one-time override
  for the first collected power-up of the following web.
  It does not change which web loads. Claims T2K-004–T2K-005.

### Constraint Genes

- `CON-983`: ordinary fire travels inward in the corridor
  at the currently occupied rim segment. Claim T2K-002.

### Objective Genes

- `OBJ-029`: ordinary completion requires the finite
  wave to be eliminated before leaving the opening web.
  Claim T2K-004.

### Time Genes

- `TIM-003`: threats and released pickups continue moving
  while the pilot moves or fires. Claims T2K-002–T2K-004.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| First web, standard gun, hostile in a different corridor | Steer left or right along the rim and fire with default B when aligned | The shot travels inward in the currently addressed lane | T2K-002 |
| A qualifying enemy is destroyed | Wait for the released pickup and steer into its outward path | The separate contact changes ordinary fire to Particle Laser | T2K-003 |
| The finite wave's final enemies remain | Defeat the remaining hostiles | The ordinary exit begins through the centre of the round web | T2K-004 |
| A released pickup still intersects the departing ship | Make contact during the transition | The repeated Yes acknowledgement records the next-web override | T2K-005 |
| The successor square web is active | Obtain its first pickup | An A.I. Droid is awarded at pickup. The wave continues on the successor web | T2K-004, T2K-005 |

## Strategic and experiential structure

Steering serves both as navigation and as the way to aim.
A lane can offer a vulnerable advancing target or a pickup
moving toward the rim. Destroying the target and catching its
drop are separate events. The transition adds one last
opportunity: a remaining pickup can improve the opening
of the next web without changing that web's identity.

## Replay and variation

Start from the first web in solo Tempest 2000. Check what
receives the score when a hostile is destroyed and watch
the separate released item. Move to intercept it and look
for the Particle Laser acknowledgement. Finish the ordinary
wave. If an item meets the Blaster during departure, check
the repeated Yes acknowledgement and the first reward on the
square web. The trace does not prescribe a guaranteed move
sequence, spawn schedule or interception angle.

## Adjacent systems and history

The same cartridge contains modes with different power-up
availability. Ordinary descent differs from collecting enough
warp tokens to enter a bonus stage, and from a power-up that
ends a web early. Both are outside the selected exit. Atari 50
offers a legal later edition containing the title. Its wrapper
and control mapping are outside this cartridge analysis.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-161 | Move along the rim and fire directly at an aligned hostile |
| System Behaviour | SYS-2422, SYS-2423 | Release an outward pickup on defeat and override the next first reward after departure contact |
| Constraint | CON-983 | Ordinary inward fire uses the occupied rim corridor |
| Objective | OBJ-029 | Eliminate the finite wave for ordinary departure |
| Time | TIM-003 | Both threats and available pickups advance while the player acts |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `974` (`GAME-0001`–`GAME-0974`).
- Exact genome matches: none.
- Tied near matches: `GAME-0965` — Soul Blazer (`4 / 10 = 0.400000`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Soul Blazer (GAME-0965)](soul-blazer.md) | ACT-008, ACT-161, OBJ-029, TIM-003 | Soul Blazer links clearing a lair to stepping onto its green tile and restoring a resident and house. Tempest 2000 aligns ordinary shots by rim corridor and resolves travelling pickups separately. The normal wave finish starts descent, where a last pickup can change the successor web's first reward. | Near, `0.400000`. |

## Taxonomy impact

- Add `CON-983`, `SYS-2422` and `SYS-2423`. Reuse four
  existing genes. See [Taxonomy Change 711](../../../research/taxonomy-changes/TAXONOMY_CHANGE_711.md).
- No supported combination subset.

## Negative results

- Defeat score appears before the power-up is obtained.
- Scope does not claim the kill count or precise trigger
  for the whole power-up schedule.
- The first wave finishes before the exit pickup.
  The exit pickup changes an award on the next web.
- The first web's droid does not follow the ship as
  the next reward. The next award resolves separately.

## Delta summary

Move to aim from the rim, intercept a travelling upgrade
after a qualifying defeat, then finish the wave. Contact
during descent can override the next web's first pickup.

## New facts

- [Confirmed | Corroborated | High] Ordinary targeting uses
  the addressed radial lane and takes place during enemy
  ascent (T2K-002).
- [Confirmed | Corroborated | High] An eligible power-up
  requires separate contact, and contact on departure can
  replace a later reward (T2K-003–T2K-005).

## New genes

- [Observation | Corroborated | High] `CON-983`, ordinary fire
  binds to the occupied rim corridor.
- [Observation | Corroborated | High] `SYS-2422`, sent pickup
  and separate contact credit after a qualifying defeat.
- [Observation | Corroborated | High] `SYS-2423`, exit pickup
  defers an override to the first acquired successor reward.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_711`
  records three additions and four reuses.

## New questions

- Which contact frame bounds pickup eligibility in the
  original cartridge's ordinary exit transition?
