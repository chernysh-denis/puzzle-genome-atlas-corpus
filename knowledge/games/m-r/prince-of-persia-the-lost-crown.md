---
game_id: GAME-0750
slug: prince-of-persia-the-lost-crown
game_title: "Prince of Persia: The Lost Crown"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-190
    - ACT-223
  system:
    - SYS-215
    - SYS-578
    - SYS-799
    - SYS-2057
  constraint:
    - CON-324
    - CON-617
  information:
    - INF-119
    - INF-142
    - INF-319
  objective:
    - OBJ-029
  time:
    - TIM-003
---

# Game: Prince of Persia: The Lost Crown — Uvishka's opening duel

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The named boss, his mount, cue colours and arena are local parameters.

## Analysis scope

- Version / ruleset: English commercial base game on PlayStation 5, released
  on 18 January 2024. The target is the launch-era single-player Story
  encounter with General Uvishka in The Battle of Persepolis. Use Sargon's
  existing paired blades and the healing potion granted before the arena.
  The storefront identifies the commercial product. The post-release PS5
  trace does not expose the installed patch, difficulty preset, custom timing
  sliders or physical input.
- Structured analysis target: `PLAT-PLAYSTATION-5` and the
  Standard Edition in `knowledge/platforms/games.json`.
- Primary decision loop: move into sword reach and strike during openings.
  Time parries against eligible attacks and move clear of the red dive.
  Read the yellow rush after mounted damage, parry at contact and continue
  against the dismounted general until the duel settles.
- Entry and exit: start at the first controllable mounted exchange when the
  named health bar appears after the introduction. End when the last on-foot
  blade hits exhaust the general's bar and the encounter yields to the
  victory sequence. The subsequent transition confirms the result.
- Included: lateral position, jumps and slides used for spacing, sword
  contact, the available single healing charge, personal health, enemy
  vitality, timed defence and attack-class legality, the yellow counter,
  the mounted-to-foot change and the duel verdict.
- Excluded: earlier battlefield traversal, the charged door strike, the
  palace and its item award, later special powers and equipment, later
  bosses, the demo, DLC, bonus modes and non-PS5 releases. Difficulty
  configuration, invulnerability duration, failed-attempt restoration and
  exact damage values are outside the comparison.
- Direct-play status: no personal PS5 session. The official product and
  rules pages, time-coded silent stills and first-hand written traces support
  the record. W2 is an attributed PS5 review-access comparison only.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| TLC-001 | Ubisoft released the commercial base game on PS5 on 18 January 2024. The PS5 Standard Edition is identified by the PlayStation storefront. The observed single-player opening presents Uvishka as the first boss. | Confirmed | Corroborated | High | P1; P2; W1 7:30–8:01; W3 |
| TLC-002 | While mounted, Uvishka swings and can launch a red-signalled diving slam. Sargon can get out of reach, then close and land sword hits. Red excludes a parry response even if the player reads the impact time. | Observation | Corroborated | High | W1 8:01–8:24; W2 6:55–7:17; W3 mounted phase; W4 |
| TLC-003 | With the mounted health bar reduced to around half, the general shows a gold cue and rushes. A correctly timed parry on the yellow attack triggers the Vengeful Counter. The authored cinematic strike unseats the general and the same fight resumes on foot with retained health-bar damage. | Observation | Corroborated | High | P3; P4; W1 8:23–8:39; W2 7:17–7:30; W3 and W4 |
| TLC-004 | After dismount, the general's on-foot thrust and broad swing replace mounted movement. An ordinary eligible parry can stop a thrust without invoking a second cinematic dismount. The final sustained blade strikes settle the duel. | Observation | Corroborated | High | W1 8:38–8:55; W2 7:29–7:38; W3 on-foot phase; W4 |
| TLC-005 | Sargon's HUD exposes remaining health and one healing potion going into this duel. Drinking it restores missing health. The post-release trace clears the encounter with the charge still displayed. | Observation | Corroborated | High | W1 7:10, 8:01, 8:43 and 8:50; W5 healing item walkthrough |
| TLC-006 | A yellow cue alone does not dismount the boss. W1 shows several seconds of marked mounted movement before the accepted interception, during which the mount remains present. The fate of a full phase attempted without any accepted yellow parry is unverified. | Observation | Direct | High | W1 8:24–8:31; W2 7:17–7:23 |

## Basic data

- Developer: Ubisoft Montpellier. Publisher: Ubisoft.
- Local target: English PS5 Standard Edition, single-player base campaign.
- Shipping date: 18 January 2024.
- Analysed arena: General Uvishka in The Battle of Persepolis.
- Evidence review: 27 November 2026.

### Source notes

- P1. [PlayStation Store Standard Edition](https://store.playstation.com/en-us/product/UP0001-PPSA10067_00-MEMSTDED00000000).
  Confirms package, PS5 shipping and release context. Does not identify the
  build installed by a recorder.
- P2. [Ubisoft game release page](https://www.ubisoft.com/en-sg/game/prince-of-persia/the-lost-crown).
  Confirms the release; the current Complete Edition offer is outside scope.
- P3. [Ubisoft, The First Hours](https://www.ubisoft.com/en-gb/game/prince-of-persia/news-updates/6cuK4uHyLd5H4mhMl5yKnE).
  Distinguishes a timed ordinary parry from the yellow Reckless Attack
  reversal. Its general guidance does not establish the exact boss threshold.
- P4. [Ubisoft developer Q&A](https://www.reddit.com/r/PrinceOfPersia/comments/1984ujt/).
  The development team identifies direct payoff from a yellow parry, with
  boss damage rather than a universal instant defeat.
- W1. [RabidRetrospectGames, post-release PS5 recording](https://www.youtube.com/watch?v=xDv_9i6dVJQ&t=477s),
  published 19 January 2024. Sampled video frames from the start of the
  encounter, red dive, yellow rush, dismount and terminal. No audio reviewed.
- W2. [FazyGaming, attributed PS5 capture](https://www.youtube.com/watch?v=b27K4BNZ_cU&t=412s).
  The description identifies review access. The mounted red hit near 7:15,
  gold cue and reversal at 7:17–7:29 and ordinary on-foot block effect near
  7:32 corroborate sequencing. It does not define the release edition.
- W3. [David Craddock's firsthand encounter account](https://www.shacknews.com/article/138281/how-to-beat-general-uvishka-prince-of-persia-the-lost-crown),
  15 January 2024. Separates the red leap, reaction to yellow and on-foot
  attack set. Describes the threshold approximately.
- W4. [Mahmud Munazil Rahman's firsthand walkthrough](https://intoindiegames.com/walkthroughs/prince-of-persia-the-lost-crown-100-walkthrough-part-1/).
  Its encounter stills and notes reproduce the phase transition and final
  story handoff. The 50-percent account is consistent with the observed
  portion of the bar and is not treated as an exact internal value.
- W5. [Dave Acuña's prologue walkthrough](https://sirusgaming.com/prince-of-persia-the-lost-crown-walkthrough-prologue/).
  Records the potion and its manual use, the charged rush and the dismount.

## Mechanical decomposition

### Actions

- `ACT-008` moves Sargon in the arena so the attack and target can line up.
  Use the floor and the body positions to choose a safe side. A slide used
  to clear danger is not evidence for an exact invulnerability timer. TLC-002.
- `ACT-161` commits a facing- and reach-sensitive blade strike to the
  mounted or dismounted opponent. Blade hits in a recovery gap reduce
  the shared encounter bar. TLC-002–004.
- `ACT-190` is the manual potion command while its charge is available.
  Restoration is documented and may be useful after a hit. A potion
  use or input-interruption test was not observed within W1. TLC-005.
- `ACT-223` commits a timed answer to a hostile attack. Compare keeping
  out of the red landing area, parrying a regular swing and waiting to
  intercept the yellow sweep. TLC-002–004.

### System behaviour

- `SYS-215` resolves active attacks in real time. Closing range to swing
  leaves Sargon exposed when Uvishka prepares his own attack. TLC-002.
- `SYS-578` accounts for Sargon's current health as a shared damage and
  restoration pool across the two phases. The potion is finite and
  separate from that pool. Exact restore amount, defeat screen and restart
  behaviour are outside this trace. TLC-005.
- `SYS-799` links accumulated boss damage to a further attack phase of the
  same encounter. At the threshold, Uvishka offers the yellow rush. In the
  witnessed route the accepted counter removes the mounted form and the
  fight continues against the general's on-foot thrust and swing. TLC-003–004.
- `SYS-2057` is the extra resolution of a qualified parry against the marked
  rush: the counter damage belongs to the same accepted defensive response,
  without a separate attack command. The authored dismount is this
  encounter's local consequence, not a universal rule of the counter.
  TLC-003 and TLC-006.

### Constraints

- `CON-324` constrains the chosen defensive answer by contact timing.
  The gold light marks eligibility while the approaching swing supplies
  the timing. An input on cue onset alone is not guaranteed to intercept.
  TLC-002–004.
- `CON-617` distinguishes eligible attacks from the red-class slam.
  A timely parry is still the wrong action against the red strike. Getting
  clear of its landing area avoids that interaction. TLC-002 and TLC-003.

### Information

- `INF-119` exposes the player's health and potion charge. The named enemy
  bar independently shows that the second phase continues already reduced.
  TLC-003–005.
- `INF-142` describes how wind-up, movement and strike animation provide
  the relative moment to respond. It does not name exact frames. TLC-002–004.
- `INF-319` distinguishes what can parry from what must be avoided. Here
  yellow announces a counter-capable rush, red discloses the excluded slam
  class and ordinary eligible moves also remain parryable. TLC-002–004.

### Objective and time

- `OBJ-029` settles the bounded encounter once the same general is beaten
  in both of his forms. The first phase's dismount does not satisfy the
  objective; depletion and the victory sequence do. TLC-003–004.
- `TIM-003` lets locomotion, attacks and responses arrive while enemy
  motion continues through the ordinary live exchanges. The camera sequence
  after the accepted counter is a result, not a separate reaction minigame.
  TLC-002–004.

## Reproducible transitions

| Entry | Decision or event | Settled successor | Witness |
| --- | --- | --- | --- |
| The named general and full red bar enter the side-on arena. Sargon has two blades and one visible potion. | Approach, leave the spear's reach and attack in recovery. | The mounted opponent remains the same target and the bar falls. | W1 8:01–8:23 |
| A red warning appears as the mounted attack launches upward. | In the success route, move outside the landing area. W2 instead shows a failed evasion/contact in the corresponding red dive. | The ordinary attack lands in the arena. W2 shows hit feedback and reduced player vitality. Neither red branch grants the yellow counter. | W1 8:09–8:12; W2 7:13–7:16; W3 |
| The mounted bar is roughly half spent and the yellow light appears. | Wait for the sweeping spear to reach an interception opportunity and parry. | The game shows the counter strike. The mounted configuration is removed and on-foot control resumes in the same arena. | W1 8:24–8:39; W2 7:17–7:30 |
| Uvishka fights on foot with his remaining bar. | Intercept or avoid the thrust or swing and follow with blade hits in range. | The last hits empty the remaining bar. The fight interface disappears and the victory sequence begins. | W1 8:38–8:51; W2 7:29–7:38; W3 |

## Strategic and experiential structure

The cue answers two questions. Colour narrows the usable response, while
the attack's motion tells the player when to commit it. Only the eligible
yellow interception pays out the damaging reversal. An ordinary parry
leaves a brief opening; the player still has to choose an attack.

## Replay and variation

Position changes attack overlap and recovery openings in the witnessed
encounter. Ubisoft documents configurable timing and difficulty in the
[Accessibility Spotlight](https://www.ubisoft.com/en-us/game/prince-of-persia/the-lost-crown/news-updates/5nGZiBSFtcEzFd93QlTotS/prince-of-persia-the-lost-crown-accessibility-spotlight).
Neither frame sequence establishes identical presets or an exact universal
parry window. Reproduce the phase order and cue types, not a damage total.

## Adjacent systems and history

The palace story successor, later Athra techniques, equipment and Mount Qaf
are future scope. The 2024 prelaunch demo and later Boss Rush are separate
targets. The checked product and traces do not supply patch claims for them.

## Normalised genome

- Action: ACT-008, ACT-161, ACT-190, ACT-223.
- System Behaviour: SYS-215, SYS-578, SYS-799, SYS-2057.
- Constraint: CON-324, CON-617.
- Information: INF-119, INF-142, INF-319.
- Objective: OBJ-029.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `749` (`GAME-0001`–`GAME-0749`).
- Exact genome matches: none.
- Tied near matches: `GAME-0277` — Cuphead (`11 / 18 = 0.611111`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Cuphead (GAME-0277)](../a-f/cuphead.md) | ACT-008, ACT-161, ACT-190, ACT-223, CON-324, CON-617, INF-119, OBJ-029, SYS-215, SYS-799, TIM-003 | Both keep one live arena through multiple attack phases and require a correctly timed response to eligible threats. In Cuphead, a contact parry against a pink object uses an airborne action and can fill the super meter while otherwise avoiding the projectile family. In the sampled Uvishka fight, a marked incoming weapon attack is parried to inflict immediate counter damage on the attacker and change his combat form. | Near, `0.611111`. |

## Taxonomy impact

Admit `SYS-2057` for the action-qualified defensive-to-damage conversion.
Its contrast is an ordinary parry followed by a separately commanded
strike, or an ordinary health threshold without a counter. See
[TAXONOMY_CHANGE_493](../../../research/taxonomy-changes/TAXONOMY_CHANGE_493.md).

## Negative results

- The red plunge and normal thrust do not demonstrate the special counter
  branch. The yellow indication does not sustain invulnerability.
- The same named bar persists across dismount. Dismount is not the
  terminal result and does not create a new encounter.
- Neither trace proves the exact internal threshold or what happens if
  the player deliberately refuses every yellow opportunity indefinitely.

## Delta summary

Add the released PS5 prologue duel, from the first mounted exchange to
the victory sequence, with the ordinary and yellow parries separated.

## New facts

- The gold rush discloses an extra automatic counter effect. In this fight
  it makes a consequential mounted-to-foot transition.
- The ordinary response, the excluded red strike and the phase-changing
  reversal have distinct rules despite all being part of the same arena.

## New genes

SYS-2057. Fourteen definitions are reused.

## New combinations

None. In particular Cuphead's verified pink-object encounter structure
requires the separate contact-parry effect that is absent here.

## Taxonomy changes

One new system behaviour under
[TAXONOMY_CHANGE_493](../../../research/taxonomy-changes/TAXONOMY_CHANGE_493.md).

## Next recommended game

Continue Selection 066 with Crazy Taxi 2 on Sega Dreamcast.

## Why this game

The boss offers a small, readable distinction between avoiding an
ineligible attack, deflecting an ordinary strike and triggering a
damaging reversal as part of the defence itself.

## Review status

Reviewed 2026-11-27. Personal play, exact version, settings and a complete
missed-counter path were not verified.
