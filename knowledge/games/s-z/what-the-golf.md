---
game_id: GAME-0752
slug: what-the-golf
game_title: "WHAT THE GOLF?"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-957
  system:
    - SYS-146
    - SYS-369
    - SYS-1490
    - SYS-2061
  constraint: []
  information:
    - INF-668
  objective:
    - OBJ-014
  time:
    - TIM-001
---

# Game: WHAT THE GOLF? — send the golfer to the opening flag

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The human figure, white ball, orange flag, tee position and victory text
parameterise one hole.

## Analysis scope

- Version / ruleset: the English iPhone touch edition of the
  commercial Apple Arcade release from September 2019 (App Store
  ID `1415190483`). Use the launch-era opening hole whose successful
  message reads OUCH. This is the third opening vignette in the
  counted W1 recording, following HOLE and FLAG. The app listing
  identifies the product. The installed build, exact iPhone model
  and OS revision in the recorded sequence are unverified.
- Structured analysis target: `PLAT-IOS` with the commercial Apple
  Arcade iPhone edition in [platform metadata](../../platforms/games.json).
- Primary decision loop: drag back to set direction and strength,
  then release. The golfer tumbles forward while the white ball
  remains at the start on the first shot. Continue from a legal
  resting point. Aim the figure toward the flagged target, adjusting
  the next release to keep the body on the course.
- Entry and exit: start immediately after the previous vignette
  transitions away from FLAG and before the first control gesture
  beside the golfer and ball. End when the golfer reaches the flag,
  confetti and OUCH acknowledge completion, and the opening sequence
  moves on. An unwanted fall restores the same opening hole.
- Included: the touch aim and release, the visible aim and strength
  guide, scripted choice of the moving body, physical travel and
  collision, new stroke origin at rest, automatic reset after a
  fall, and flagged arrival. The adjacent HOLE and FLAG outcomes
  identify the entry route and provide contrast only.
- Excluded: the other opening holes as mechanical packets, lab
  exploration, post-opening challenges and variations, stroke-count
  medals, score leaderboards, daily episodes, later updates and
  non-iPhone input schemes. The exact shot curve, input-readiness
  threshold and terminal contact radius were not measured.
- Potential scoped modules: the earlier reversed flag-and-ball
  hole and later lab challenges need separate evidence.
- Direct-play status: no personal iPhone play. Apple's catalogue and
  editorial description, Triband's material and attributed launch
  footage were reviewed. The footage was sampled in the background
  without audio. W1 and the iPad witness corroborate transitions,
  while W2 expressly identifies an iPhone recording.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| WTG-001 | The launch-era mobile title was distributed through Apple Arcade and was available on iPhone in September 2019. The early footage shows the authored golfer variant. | Confirmed | Corroborated | High | P1; P2; P3; P4; W1–W3 |
| WTG-002 | Aim is prepared by dragging, and releasing commits one shot. The guide changes heading and extent during preparation. It is a current direction and strength cue, not a forecast of the full landing. | Observation | Corroborated | High | W1 0:50–0:54, 1:31–1:33; W2 0:56–0:58; W4 |
| WTG-003 | In the selected hole, the first release propels the golfer, leaving the original tiny white ball behind. The figure becomes the continuing payload and tumbles through the course rather than walking under successive movement commands. | Confirmed | Corroborated | High | P2; W1 0:52–0:56, 1:00–1:06; W2 0:39–0:52; W3 0:33–0:45 |
| WTG-004 | An in-bounds stop leaves the figure where it came to rest, so the next aim starts there. Exiting the course edge instead triggers a transition and returns the golfer beside the ball in the same opening vignette. | Observation | Corroborated | High | W1 0:54–1:00, 1:03–1:13, 1:29–1:33; W2 0:54–0:58 |
| WTG-005 | Getting onto the putting surface alone does not complete the hole. The figure reaches the flag and the game shows confetti and OUCH before revealing the next opening vignette. | Observation | Corroborated | High | W1 1:31–1:36; W2 0:55–1:01; W3 around 0:50 |
| WTG-006 | The sources establish the two settled outcomes. They do not reveal the exact success collider, the numeric drag-to-speed formula or whether every in-motion input timing is rejected. | Observation | Limited | High | W1–W4 |

## Basic data

- Developer: Triband. Launch distribution through Apple Arcade.
- Target: original English iPhone touch release in the 2019
  launch-era campaign opening.
- Observed objective: reach the standing flag with the propelled
  figure on the hole that displays OUCH.
- Evidence checked: 27 November 2026.

### Sources and limits

- P1. [Apple App Store listing](https://apps.apple.com/us/app/what-the-golf/id1415190483),
  app ID 1415190483. Establishes the iOS product and Apple Arcade
  distribution. Current updates and provider metadata do not
  identify the old installed build.
- P2. [Apple editorial feature](https://apps.apple.com/td/ipad/story/id1504311028).
  Describes an early shot that sends the golfer forward instead
  of the ball. It does not name an ordinal or supply collision
  values.
- P3. [Triband's product page](https://lvl.whatthegolf.com/).
  Establishes the genre and release platform. Later platform links
  are not evidence for touch input.
- P4. [Apple's 2019 Arcade announcement](https://www.apple.com/newsroom/2019/09/apple-arcade-invites-you-to-play-something-extraordinary/).
  Dates the service launch to 19 September on iOS. The dated
  recordings establish the game's presence that week.
- W1. [Neville Ridley-Smith, launch-era Apple Arcade first play](https://www.youtube.com/watch?v=XErNTv5F_Og&t=50s),
  22 September 2019. Its index identifies opening vignette 3 at
  0:50. Silent stills from that window show a fall, re-entry, new
  shots from in-bounds positions and the successful flag contact.
- W2. [lonniedos, launch-era iPhone Apple Arcade first play](https://www.youtube.com/watch?v=Iw0khhY6WDo&t=39s),
  20 September 2019. The trace from 0:39 to 1:01 identifies the
  iPhone target and reproduces the golfer shot and OUCH result.
- W3. [App Unwrapper, iPad first play](https://www.youtube.com/watch?v=HiN9bjYai80&t=32s),
  19 September 2019. Early frames corroborate the substituted
  object and result. The iPad recording is not used to claim
  exact iPhone configuration or rendering.
- W4. [App Unwrapper, played controls account](https://www.appunwrapper.com/2019/09/20/apple-arcade-unwrapped-september-20-2019/),
  20 September 2019. Describes pulling back to aim and releasing
  the touchscreen gesture. The capture is the source for shot
  order and the on-screen guide.

## Mechanical decomposition

### Action and information

- `ACT-957`: Current position supplies the origin. Draw back on
  the screen to set one opening direction and strength. Let go to
  launch once. The next legal position can be well off the original
  tee, so this is not a fixed-launcher replenishment. WTG-002, WTG-004.
- `INF-668`: Before release, the dynamic guide represents the
  prepared heading and magnitude. A visible white ball beside the
  golfer is not by itself evidence for which body receives the
  current stroke. The guide does not guarantee the eventual resting
  position. WTG-002–003.

### System behaviour

- `SYS-2061`: The course supplies the effective target of the
  normal stroke. This vignette applies it to the human figure and
  leaves the apparent ball behind. Subsequent strokes on this
  vignette continue to propel the figure. WTG-003.
- `SYS-146`: The released figure rolls and tumbles under the
  game's physical motion. The slope edge can let it fall, while
  a tree and rocks can interrupt the route. The trace shows no
  separately commanded traversal during a shot. WTG-003–004.
- `SYS-1490`: If the figure stops in bounds away from the flag,
  its position is the origin of the next shot. W2 aims from a
  resting position on the green beside the flag. WTG-004.
- `SYS-369`: An off-course fall ends the active try and restores
  the opening configuration of this hole. W1 first drops over
  the left margin and then shows the original standing pose by
  the white ball. The fall grants no completion. WTG-004.

### Objective and time

- `OBJ-014`: Propel the designated dynamic payload to the fixed
  receiving target at the flag. The golfer in this sequence is a
  launched payload, with no ordinary avatar locomotion. It need
  not disappear into a cup. Reaching the putting surface while
  away from the pole leaves the objective incomplete. WTG-005.
- `TIM-001`: Each release is one discrete decision followed by
  automatic motion and settlement, whether in-bounds rest, a
  restored course or the final result. This describes the witnessed
  cadence, without a measured velocity threshold for re-aiming.
  WTG-002, WTG-004–006.

## Reproducible transitions

| Entry | Action or event | Settled successor | Witness |
| --- | --- | --- | --- |
| The standing figure, white ball and distant target enter the opening hole after FLAG. | Drag back and release once. | The figure launches while the ball stays near the start. The camera follows the figure. | W1 0:50–0:55; W2 0:39–0:48 |
| The launched body leaves the left edge in the first W1 attempt. | Let the fall resolve. | The hole closes briefly and restores the standing figure and white ball at the start. | W1 0:55–1:00 |
| The golfer is on the green but offset from the pole. | Aim a new shot from the figure's in-bounds resting point. | Its new path reaches the flag, confetti displays and OUCH settles the hole. | W2 0:54–0:59; W1 1:31–1:35 |
| The same hole shows its result. | Let the transition complete. | A new course with multiple small platforms appears. This distinguishes OUCH from a fall failure. | W1 1:34–1:38; W2 0:58–1:01 |

## Strategic and experiential structure

Start with the same pull and release that the opening has already
demonstrated. When the figure moves, revise how much strength to use
for its position. Aim away from the nearby edge in the first stroke,
then use a shorter stroke from a safe rest to reach the flag.

## Replay and variation

W1 shows failures and re-aiming. The attributed iPhone trace reaches
the target in several discrete releases without the same first fall.
The repeatable result is the substituted golfer and the successful
flagged arrival. The sources do not claim a fixed stroke count.

## Adjacent systems and history

Triband uses other objects, camera orientations and rule substitutions
elsewhere. The previous flag vignette is a useful external contrast
for object roles. Its rules do not form part of this signature.

## Normalised genome

- Action: ACT-957.
- System Behaviour: SYS-146, SYS-369, SYS-1490, SYS-2061.
- Constraint: none independently admitted.
- Information: INF-668.
- Objective: OBJ-014.
- Time: TIM-001.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `751` (`GAME-0001`–`GAME-0751`).
- Exact genome matches: none.
- Tied near matches: `GAME-0521` — Wii Sports Resort (`3 / 18 = 0.166667`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Wii Sports Resort (GAME-0521)](wii-sports-resort.md) | OBJ-014, SYS-1490, TIM-001 | Both commit successive deliveries to a fixed target and carry a legal resting point into the next delivery. The prior scope throws a chosen disc with motion, wind and scoring conditions. This hole uses a touch gesture, a course-selected human body and a flag verdict with no demonstrated par condition. | Near, `0.166667`. |

## Taxonomy impact

Admit ACT-957 for a pull-and-release shot from the current lie,
SYS-2061 for the course-selected replacement payload and INF-668
for the live preparation vector. See
[TAXONOMY_CHANGE_495](../../../research/taxonomy-changes/TAXONOMY_CHANGE_495.md).

## Negative results

- The setup's visible ball does not receive the first shot.
- A legal rest on the green away from the target is not enough.
- A fall resumes the same opening rather than contributing to
  completion. The exact trigger volume remains unverified.

## Delta summary

Add one original iPhone launch-era physics vignette from a readied
shot to verified marked completion and its next vignette.

## New facts

- A common shot gesture can operate a different body by authored hole.
- Legal rest carries the body position forward. A fall restores the
  starting setup. Contact at the flag is the separate success boundary.

## New genes

ACT-957, SYS-2061 and INF-668. Five definitions are reused.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

One action, one system behaviour and one information definition,
recorded in [TAXONOMY_CHANGE_495](../../../research/taxonomy-changes/TAXONOMY_CHANGE_495.md).

## Next recommended game

Continue Selection 066 with Fire Emblem: Path of Radiance on GameCube.

## Why this game

The surprise shows how an unchanged gesture still changes its tactical
meaning when the course swaps which body should reach the target.

## Review status

Reviewed 2026-11-27. Personal play, installed build, physical input
timing, exact physics constants and success radius remain unverified.
