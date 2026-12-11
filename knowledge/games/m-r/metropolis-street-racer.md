---
game_id: GAME-0892
slug: metropolis-street-racer
game_title: Metropolis Street Racer
analysis_status: reviewed
reviewed: 2026-12-06
combination_ids: []
gene_ids:
  action:
    - ACT-290
    - ACT-1053
  system:
    - SYS-320
    - SYS-2242
    - SYS-2299
    - SYS-2300
  constraint: []
  information:
    - INF-204
    - INF-205
    - INF-768
  objective:
    - OBJ-435
  time:
    - TIM-003
---

# Game: Metropolis Street Racer — the first Chapter 1 Timed Run

Use the canonical [vocabulary, genome signature and comparison
rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary). Parameters describe
gene instances.

## Analysis scope

- Version / ruleset: commercial European Dreamcast PAL release, Sega
  `MK-51022-50`, November 2000. The UK manual documents the rules. The
  principal footage runs on a real Dreamcast with GDEMU. A separate
  witness identifies a retail disc on a PAL Dreamcast and shows this same
  event. Exact disc revisions remain unverified.
- Structured analysis target: PLAT-DREAMCAST, Street Racing, Chapter 1,
  event 4: first Timed Run, Great George Street East II, St James’s Park,
  London. Clear weather, one round, three laps.
- Primary decision loop: accept or tighten the offered clock, steer the
  car through the circuit and slower traffic, and read the separate
  credit for beating the target and the awards and deductions for driving.
- Entry and exit: start at the unlocked event’s introduction and setup.
  End at the final Kudos receipt and return to the completed event tile.
- Included: target selection, standing countdown, live course, clock,
  traffic and lap displays, and settlement for the recorded run. The
  documentation establishes the positive and negative driving rules.
- Excluded: other stages, multi-round carryover, Jokers, retry replacement
  and version-specific faults, car trading or acquisition, multiplayer,
  Time Attack, exact point formulas and disc-revision equivalence.
- Potential scoped modules: compare an ordinary repeated attempt with
  earlier credited Kudos in a single identified retail revision.
- Direct-play status: no independent Dreamcast session. Three recordings
  were inspected using muted background stills and cross-checked against
  the regional manual and a period event guide.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MSR-001 | Bizarre Creations developed the original Sega Dreamcast release. The full retail PAL product is MK-51022-50, published in November 2000. | Confirmed | Corroborated | High | P1, S1, S2 |
| MSR-002 | Chapter 1 event 4 is one three-lap Timed Run at Great George Street East II. The MX-5 setup offers 1:31.0 and accepts the player's reduction to 1:16 before racing. The PAL manual links a smaller successful allowance to a greater award. | Observation | Corroborated | High | P1 pp. 14–15, W1 13:46–14:08, W2 48:17–49:37, W3 20:19–20:31, S3 event 4 |
| MSR-003 | A standing countdown releases steering through moving traffic on a marked circuit. Speed, gear, remaining target time and lap progress stay visible. Intermediate crossings carry the run on with a renewed elapsed lap timer. | Observation | Corroborated | High | P1 pp. 2–3, 14–15, W1 14:14–15:28, W2 49:55–50:03, W3 21:09–22:19, S3 event 4 |
| MSR-004 | The UK manual distinguishes driving-style gains, such as clean laps and eligible slides, from collision and scrape penalties. Its K feedback marks in-run gains or losses. The retail PAL run displays a live penalty next to the running clock. | Observation | Corroborated | High | P1 pp. 6–8, 22–23, W3 21:19, 22:19 |
| MSR-005 | The witnessed run crosses the third finish with 5.5 seconds left. Result accepts the drive, then shows Skill, Style and Penalty before a final 119.0 Kudos. The rating moves from 546.6 to 665.6, the interface signals a new race, and the event tile records completion. | Observation | Direct | High | W1 15:27–16:13, W3 22:45–22:55; P1 pp. 6–7 for rating progress |

## Basic data

- Release / origin: Bizarre Creations and Sega, Dreamcast, commercial European
  release in November 2000.
- Mechanical family: FAM-010. Drive and react to traffic while the selected
  countdown keeps decreasing.
- Primary source checked December 6, 2026:
  - **P1:** [Sega’s UK instruction manual](https://www.manualslib.com/manual/318236/Sega-Metropolis-Street-Racer.html).
    Printed pp. 2–3: controller. Printed pp. 6–8: rating, Skill, Style and
    penalties. Printed pp. 14–15: Timed Run. Printed pp. 22–23: K feedback.
    See the corresponding scans of [Kudos](https://www.easymanua.ls/sega/metropolis-street-racer/manual?p=4),
    [penalties](https://www.easymanua.ls/sega/metropolis-street-racer/manual?p=5),
    [Timed Run](https://www.easymanua.ls/sega/metropolis-street-racer/manual?p=8)
    and [the K indicator](https://www.easymanua.ls/sega/metropolis-street-racer/manual?p=12).
- Attributed witnesses:
  - **W1:** [The SEGAGuys, Chapter 1 on Dreamcast hardware](https://www.youtube.com/watch?v=YTUczn3KNPo&t=826s).
    Setup moves through 1:31, 1:30, 1:17 and 1:16. The first circuit crossing
    is around 14:44. Follow the finish and successive score entries through
    the completed event tile. The author identifies the hardware and
    controller without identifying the loaded image’s exact revision.
  - **W2:** [rynogt4, Chapter 1 first Timed Run](https://www.youtube.com/watch?v=i4vwsMrMWA0&t=2897s).
    The setup and launch corroborate the same circuit, traffic and timing
    structure with a Barchetta and a separately chosen 1:13 target. It
    finishes with 0.4 seconds left around 51:32. Region and revision are
    unverified here.
  - **W3:** [Justin Towell, Sega Sundays on a retail PAL Dreamcast](https://www.youtube.com/watch?v=XY_MRfAabP4&t=1219s).
    The author identifies a retail disc and PAL hardware with HDMI output.
    The same event shows the MX-5 and an offered 1:31, a 1:19 countdown on
    the grid and a live penalty on lap 1. This drive completes with 8.8
    seconds left and records 99.3 Kudos by 22:53. The disc pressing is
    unverified.
- Secondary sources:
  - **S1:** [Museo Dreamcast retail release record](https://www.museodreamcast.com/juegos/msr-metropolis-street-racer/),
    European release, credits, box and product identifier.
  - **S2:** [The Dreamcast Junkyard’s PAL revision account](https://www.thedreamcastjunkyard.co.uk/2015/04/the-bugs-of-msr.html),
    distinguishing PAL revisions and historical faults. These faults are
    outside the witnessed run.
  - **S3:** [Delta’s contemporary Dreamcast FAQ](https://gamefaqs.gamespot.com/dreamcast/197914-metropolis-street-racer/faqs/13058),
    Chapter 1, race 4: course identity, weather, three laps and standing start.
- Claim IDs: MSR-001–MSR-005.

## Mechanical decomposition

### Action Genes

- ACT-290: from the standing start, control the assigned MX-5 with direct
  steering, acceleration and braking while slower cars occupy the course.
  Gearing and a handbrake are documented for the controller (MSR-002, MSR-003).
- ACT-1053: lower the offered Timed Run allowance during setup. Commit the
  chosen target by starting the race (MSR-002).

### System Behaviour Genes

- SYS-320: vehicle motion, braking, position and road contact respond
  during the live run. Score penalties for contact are evaluated separately.
  This packet does not establish a persistent damage meter (MSR-003, MSR-004).
- SYS-2242: an intermediate crossing records the previous lap time and
  restarts the lap clock, while the car stays in motion and the selected
  run countdown keeps advancing (MSR-003).
- SYS-2299: eligible driving earns Style Kudos. Contact and other penalised
  driving can create deductions during the same timed run (MSR-004, MSR-005).
- SYS-2300: the result settles target-based Skill, Style and Penalty into a
  signed stage amount. This amount contributes to the persistent rating
  that gates further events (MSR-002, MSR-005).

### Information Genes

- INF-204: the driving display couples speed and gear with the visible
  route and corner direction barriers (MSR-003).
- INF-205: remaining goal time, lap index and times, and traffic positions
  support line and pace decisions (MSR-003).
- INF-768: the live K symbol and messages distinguish gaining and losing
  driving points, and the successive result screens show Skill, Style,
  Penalty and the final amount separately (MSR-004, MSR-005).

### Objective Genes

- OBJ-435: finish every required lap within the committed time and accept
  the credited result. The observed target succeeds with time left even
  though the receipt includes a deduction (MSR-002, MSR-005).

### Time Genes

- TIM-003: advance the live allowance on a real-time schedule while the
  car is still accepting inputs at each corner and intermediate line
  crossing (MSR-003).

## Reproducible transitions

| Before | Action | Resolved state | Evidence |
| --- | --- | --- | --- |
| First Timed Run unlocked with the MX-5 and an offered 1:31.0 | Open setup, reduce the target and start | The event is launched with 1:16 and a standing three-lap start | MSR-002, MSR-003 |
| Lap 1 still live, with a separate remaining-time counter | Cross the intermediate line | Lap 2 begins with a fresh lap timer and the running overall allowance | MSR-003 |
| The car has one last lap to complete | Cross the line before time expires | The result accepts the run with 5.5 seconds remaining | MSR-005 |
| The timed result is accepted and the previous rating is 546.6 | Continue through Skill, Style and Penalty | The stage settles at 119.0 Kudos, bringing the total to 665.6 | MSR-005 |
| The final credit is visible | Return to the chapter menu | The event tile is completed and shows 119.0; a new race has been gained | MSR-005 |

## Strategic and experiential structure

The setup trades safety margin against the reward for beating the chosen
target. On the road the same line choice affects elapsed time, space to pass
traffic and the risk of a penalty. At settlement the success of the timed
objective and the quality of the driving remain separately visible.

## Replay and variation

The witnessed runs use different cars and accepted time targets. They
support the common setup and timer structure without isolating how car
performance, target reductions and driving determine exact point amounts.
The manual documents the consequences of replaying a prior result. This
packet covers a first attempt and leaves comparison of replacement scores
and revision-dependent cases to later work.

## Adjacent systems and history

[Project Gotham Racing 2](project-gotham-racing-2.md) distinguishes a
temporary style Stash from a Bank, with a short window for linked moves.
This Timed Run supports signed driving feedback and a stage receipt.
The later Stash and Combo Bonus rule has no demonstrated counterpart here.

## Normalised genome

- Action: ACT-290, ACT-1053.
- System Behaviour: SYS-320, SYS-2242, SYS-2299, SYS-2300.
- Constraint: none isolated.
- Information: INF-204, INF-205, INF-768.
- Objective: OBJ-435.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `891` (`GAME-0001`–`GAME-0891`).
- Exact genome matches: none.
- Tied near matches: `GAME-0851` — Virtua Racing (`6 / 16 = 0.375000`).
- Supported combination subsets: none.
- Scan date: 2026-12-06.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Virtua Racing (GAME-0851)](../s-z/virtua-racing.md) | ACT-290, INF-204, INF-205, SYS-2242, SYS-320, TIM-003 | Both runs carry the driving state and deadline across the next lap while showing speed, gear and progress. The Big Forest packet covers a checkpoint time extension and credits the opening lap while the race continues. Great George Street East II uses the chosen allowance across three laps and then settles a distinct Skill, Style and Penalty receipt. | Near, `0.375000`. |

## Taxonomy impact

Six genes reused and five added. Split the setup decision, signed driving
evaluation, settlement, separate feedback channels and committed timed
objective. Reuse the existing circuit-crossing and driving primitives.

## Negative results

- Vehicle play continues across intermediate lap lines. The accepted whole
  run result appears after the third crossing.
- An accepted timed result still receives a Penalty line.
- Traffic must be negotiated, but there is no classified-place requirement
  for success in this Timed Run.
- There was no witnessed failure at precisely zero, so the packet does
  not assign a gene for truncating live play at the exact expiry frame.
- No best-of-replays rule or universal point formula was established.

## Delta summary

One event follows the player’s selection of a tighter target to a three-lap
run with separate Skill, Style and Penalty accounting. Its credited result
feeds the Street Racing chapter state.

## New facts

The observed MX-5 run accepts 1:16, completes with 5.5 seconds remaining and
credits 119.0 Kudos. Stage success, the score components and chapter
availability are separate visible outputs.

## New genes

- ACT-1053 — Commit a shorter timed driving target before launch.
- SYS-2299 — Award driving style and assess driving penalties during a timed run.
- SYS-2300 — Settle objective skill, driving style and penalties into a stage rating.
- INF-768 — Expose signed driving feedback and an itemised stage result.
- OBJ-435 — Finish the declared laps under a chosen time target and credit the result.

## New combinations

None. The scan found no supported proper subset.

## Taxonomy changes

[Taxonomy Change 630](../../../research/taxonomy-changes/TAXONOMY_CHANGE_630.md)
records the boundaries and adjoining concepts.

## Follow-up

Compare two scored attempts of the same event on an identified PAL
pressing to verify replacement of the earlier Kudos credit.

## Next recommended game

`GAME-0893` — Puzzling Places, PlayStation VR2.
