---
game_id: GAME-0973
slug: bulk-slash
game_title: Bulk Slash
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-161
  system:
    - SYS-2421
  constraint: []
  information: []
  objective:
    - OBJ-463
  time:
    - TIM-003
---

# Game: Bulk Slash — Change travel form and clear the marked installations in Grün

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
A single machine can run through the streets or become a fighter.
In the first mission, crossing the city brings the machine within
range of assigned targets. Destroying the entire set brings out the boss.

## Analysis scope

- Version / ruleset: the full Japanese Sega Saturn retail edition,
  `PLAT-SEGA-SATURN`, disc `T-14310G`, released July 11, 1997.
  Select Stage 1, Grün, from the Japanese stage screen.
- Entry: accept the briefing. The robot enters the city on a street
  with a ten-minute clock. The recorded route first collects the
  navigator Reone from the nearby M.I.S.S. pickup.
- Primary decision loop: use the target marks and navigator bearing
  to find the designated installations. Switch to the fighter when
  a route benefits from flight, then aim and fire from an available
  position. Continue through the marked set as the clock counts down.
- Exit: the last installation is credited. The boss appears in
  the same city with its own health bar. Stop at that handoff.
- Included: robot and fighter forms, in-place transition, their
  different movement and jump/throttle controls, target guidance,
  firing at marked installations, the shared pre-boss timer and
  the boss reveal after the last installation.
- Excluded: defeating the boss, later missions and stage-order
  unlocks, navigator growth and endings, weapon upgrade thresholds,
  exact projectile damage, timeout branches and fan-patched controls.
- Direct-play status: no independent Sega Saturn session. The
  original Japanese-rules capture shows both forms, credited targets
  and the boss reveal. The mapped button behavior is documentary.
  The recording does not prove the disc checksum or hardware.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| BS-001 | The Japanese full Sega Saturn retail release is T-14310G, July 11, 1997. CAProduction developed it and Hudson Soft published it. | Confirmed | Direct | High | P1, P2, S1 |
| BS-002 | Stage 1 begins in Grün with a robot, marked installations and an active ten-minute clock. The recorded route collects Reone and uses the bearing she provides. | Confirmed | Corroborated | High | P3, S2, S3 |
| BS-003 | A changes the same machine between robot and fighter. C is a jump for the robot and speed control for the fighter. The directional pad moves the robot forward or back and pitches the fighter. Both forms retain the current mission. | Confirmed | Corroborated | High | P3, S2 |
| BS-004 | B fires in either form. The recording returns from air travel to robot form at street level and credits a marked installation after attacking it. Ordinary combat can occur before target credit. | Confirmed | Corroborated | High | P3, S2 |
| BS-005 | The finite set of designated targets gates the boss. After the final target falls during the recorded approach, the clock holds at 08:26.91 and a distinct boss health bar appears. | Confirmed | Corroborated | High | P3, S2, S3 |

## Basic data

- Release / origin: CAProduction (Computer Artist Production),
  published by Hudson Soft in Japan. The retail packaging and disc
  identify the original Saturn product.
- Mechanical family: `FAM-010`, real-time system pressure. In
  Grün, transit and target destruction consume the live pre-boss clock.
- Primary evidence:
  - **P1** [Japanese retail disc and package scans](https://www.satakore.com/sega-saturn-game,,T-14310G,,Bulk-Slash-JPN.html),
    original product number and release data.
  - **P2** [Japanese retail edition listing](https://www.gavas.jp/products/detail.php?product_id=1506),
    corroborates product identity and release date.
  - **P3** [LongplayArchive, original Japanese text and stage HUD](https://www.youtube.com/watch?v=HlWG8zYFPCs&t=130s).
    Stage select and briefing appear at 2:10–2:25. The robot is
    on the street by 2:31 and airborne as the fighter by 2:50.
    At 3:24, a street attack has a destruction acknowledgement.
    At 3:34 the machine is above the buildings and at 3:44 it is
    back near a marked object at street level. At 4:12–4:16 the
    final street exchange ends and the timer holds at 08:26.91.
    The boss reveal is visible at 4:31 and its separate bar at
    4:43. Only evidence up to that handoff supports the signature.
- Secondary sources:
  - **S1** [GameFAQs release data](https://gamefaqs.gamespot.com/saturn/574065-bulk-slash/data),
    independent catalogue corroboration.
  - **S2** [SuperDeadite's Japanese-disc walkthrough](https://gamefaqs.gamespot.com/saturn/574065-bulk-slash/faqs/43038),
    robot/fighter controls, Stage 1 targets, optional navigator
    pickup and the boss condition. Published before the fan patch.
  - **S3** [Hardcore Gaming 101's original release account](https://www.hardcoregaming101.net/bulk-slash/),
    first-stage structure, ten-minute mission limit and target guidance.

## Mechanical decomposition

### Action Genes

- `ACT-161`: aim and fire on an eligible marked object. On the
  street the robot still needs to fire after reaching the target.
  Claims BS-003–BS-004.

### System Behaviour Genes

- `SYS-2421`: change the local movement affordances of one
  persistent machine. The robot's jump and planar movement give
  way to fighter pitch and speed control. The current stage and
  target progress continue through both modes. Claim BS-003.

### Objective Genes

- `OBJ-463`: destroy every designated installation to admit the
  boss in the same sortie. Acknowledgement of one target is
  distinct from resolving the entire set. Claims BS-004–BS-005.

### Time Genes

- `TIM-003`: move, change form and fire while the pre-boss mission
  clock runs. The visible countdown stops when the target portion
  ends in the capture. Claims BS-002–BS-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Intro briefing is complete | Start Stage 1 | The robot is on a street in the timed city objective | BS-002 |
| Robot on the street with navigation bearing | Press A and steer over the water | The same machine is a fighter. Pitch and speed replace ground movement and jump | BS-002, BS-003 |
| Fighter returns over the city | Press A and approach an installation in robot form | Street movement is available, with the target still present and the clock still running | BS-003, BS-004 |
| A marked object is in range | Aim and fire with B | An eligible hit damages the object. On destruction the objective credits that target | BS-004 |
| Some designated installations remain | Repeat against the remaining marked targets | The last credited destruction opens the boss encounter in the same city | BS-005 |

## Strategic and experiential structure

Flying can cross the gap between city districts without using the
streets. The robot can approach a target along the road. Both
choices spend the same clock while the designated set is open.
The bearing helps choose where to travel. Reaching the site still
leaves a separate local firing decision. After the last target,
the encounter changes from traversing several sites to facing a
single boss with a dedicated health bar.

## Replay and variation

Use the original Japanese disc and the Stage 1 briefing. After
optionally collecting the navigator, cross a stretch of water in
fighter form, return to robot form by a marked object and attack
it. Compare HUD and movement before and after switching. Continue
with the marked set and stop after the boss becomes active.
Use live target marks if the route differs from the capture.

## Adjacent systems and history

The original has later stages with shielding, escort and other
objectives. Their rules do not apply to these opening targets.
Navigator pickup is part of the recorded route and supplies
guidance. Definition of the target set does not depend on proving
a separate attempt without the navigator.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-161 | Aim and fire at an eligible installation |
| System Behaviour | SYS-2421 | Switch the same machine between ground movement and piloted flight with different controls |
| Objective | OBJ-463 | Destroy the entire marked installation set before a distinct boss enters |
| Time | TIM-003 | Keep acting while the opening objective clock runs |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `972` (`GAME-0001`–`GAME-0972`).
- Exact genome matches: none.
- Tied near matches: `GAME-0728` — Metal Warriors (`2 / 9 = 0.222222`); `GAME-0876` — Metal Arms: Glitch in the System (`2 / 9 = 0.222222`); `GAME-0965` — Soul Blazer (`2 / 9 = 0.222222`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Metal Warriors (GAME-0728)](../m-r/metal-warriors.md) | ACT-161, TIM-003 | Pilot Nitro under held thrust, breach intervening walls and find Marissa before the exit. Bulk Slash switches to a controllable fighter regime in the open city and uses the full installation set to reveal a boss. | Tied near, `0.222222`. |
| [Metal Arms: Glitch in the System (GAME-0876)](../m-r/metal-arms-glitch-in-the-system.md) | ACT-161, TIM-003 | A Control Tether takes over a different robot through a rear port with a link to protect. Bulk Slash retains the same machine and changes the functions of its movement controls. Its target set gates the boss. | Tied near, `0.222222`. |
| [Soul Blazer (GAME-0965)](../s-z/soul-blazer.md) | ACT-161, TIM-003 | Defeat the six spawned enemies and step onto the cleared lair tile to restore a resident and house. Bulk Slash credits the destruction of installations and starts its boss phase without a separate tile interaction. | Tied near, `0.222222`. |

## Taxonomy impact

- Add `SYS-2421` and `OBJ-463`. Reuse `ACT-161` and
  `TIM-003`. See [Taxonomy Change 709](../../../research/taxonomy-changes/TAXONOMY_CHANGE_709.md).
- No supported combination subset.

## Negative results

- Switching to flight and arriving near a mark do not credit a target.
- An ordinary hit or incidental enemy destruction does not show
  that every designated installation has been removed.
- The observed first boss appearance admits a new encounter.
  It gives no evidence of a completed mission at that boundary.
- The capture cannot establish the hardware's input timing or
  damage values, or the behavior on timer expiry.

## Delta summary

Switch from street traversal to piloted flight and back as
needed, attack the designated structures and finish the set
to make the boss appear in the live city.

## New facts

- [Confirmed | Corroborated | High] A reversible form change
  remaps jump to fighter speed control and trades street
  movement for pitch while the stage continues (BS-003).
- [Confirmed | Corroborated | High] The last designated
  installation opens a separate boss encounter (BS-005).

## New genes

- [Observation | Corroborated | High] `SYS-2421`, replace
  ground movement controls with piloted flight and back while
  keeping the same machine and mission.
- [Observation | Corroborated | High] `OBJ-463`, destroy the
  complete designated installation set to admit the boss.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_709`
  records two additions and two reuses.

## New questions

- Does the unpatched Japanese release's timeout branch change
  after the last target but before the boss introduction?
