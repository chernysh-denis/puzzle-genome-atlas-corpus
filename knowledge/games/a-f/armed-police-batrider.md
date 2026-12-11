---
game_id: GAME-0949
slug: armed-police-batrider
game_title: "Armed Police Batrider"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-161
    - ACT-562
    - ACT-1104
  system:
    - SYS-215
    - SYS-2380
    - SYS-2381
    - SYS-2382
  constraint: []
  information: []
  objective:
    - OBJ-002
  time:
    - TIM-003
---

# Game: Armed Police Batrider — Charge through the first street-car group

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Tapping the main shot establishes ordinary fire. Holding
after repeated taps sustains their rate. Releasing the
same button starts another possibility: going without
forward fire builds a short-range aura and prepares a
limited strong shot that starts on the next hold.

## Analysis scope

- Version / ruleset: original European arcade program
  dated February 13, 1998. On a new single-player
  Normal Course credit, select Single and Shorty with A,
  the Type A configuration. Use the normal joystick
  orientation and the normal vulnerable state.
- Structured analysis target: `PLAT-ARCADE-CABINET`,
  European arcade board, eight-way stick and main shot A.
- Entry: the first street cars scroll into reach in
  Manhattan City, before the later car dealer and
  Conflict boss. Start another equivalent credit for
  each branch. Keep the same pilot and avoid changing
  shot or option levels during the comparison.
- Primary decision loop: line up the craft within the
  moving view, either use ordinary fire and sustain its
  cadence or leave A released long enough to charge.
  Approach with the charged aura for contact, or hold A
  again to start the brief stronger shot. Check the
  target outcome and score before proceeding.
- Exit: the opening group is destroyed or scrolls past
  the engagement. A missed car yields no destruction
  credit in this trace. Stop before the next group.
- Included: two-axis steering, ordinary taps and
  held cadence, the no-fire charge, close damage,
  re-press and held strong fire, and the score
  difference documented for an ordinary car.
- Excluded: B bombs, option-item acquisition, player
  loss, dynamic rank formulas, service-mode commands,
  hidden triggers, the first boss and the home editions.
- Direct-play status: no independent arcade or emulator
  session. Eighting specifies the shot input and regional
  records identify the program. The stage guides
  corroborate the target class and scoring. There is
  no measured charge duration or captured score
  difference from an independent test of this program.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| APB-001 | The game is a 1998 Eighting/Raizing vertical arcade shooter. The European board listing identifies the February 13, 1998 program, normal orientation and Player Select availability. | Confirmed | Corroborated | High | P1, P2, P4, S1 |
| APB-002 | Manhattan City opens with breakable street cars and separate motorcycles, before the car dealer and the Conflict fight. Shorty's bike is Carry Carry. | Confirmed | Corroborated | High | P3, P5, S2, S3 |
| APB-003 | The eight-way stick moves the craft. Press A to shoot. After repeated ordinary taps, continuing to hold A sustains the firing cadence. Tapping to adjust cadence is separate from charging. | Confirmed | Corroborated | High | P2, P4, S1, S4 |
| APB-004 | Charge accumulates with A released. At charge, the visible near-nose aura can damage close targets while A is still up. Pressing and holding A again starts a temporarily stronger shot. | Confirmed | Corroborated | High | P2, S2, S4, S5 |
| APB-005 | The published Manhattan City enemy table assigns normal cars 100 points for shot or piercing destruction and 1,000 for aura destruction. A stronger ranged shot is not automatically credited as aura contact. | Confirmed | Corroborated | Medium | S2, S3, S5 |

## Basic data

- Release / origin: Eighting/Raizing, commercial arcade, 1998.
- Platform: European February 13, 1998 board program.
  This is the program date in the regional listing.
  Eighting's product page separately gives its catalogue date.
- Mechanical family: `FAM-010`, real-time system pressure.
  The same continuously advancing view supplies targets,
  limits approach time and makes withholding fire a live choice.
- Primary sources:
  - **P1** [Eighting arcade catalogue](https://www.8ing.co.jp/en/titles/batrider-ac/),
    arcade product and 1998 identity.
  - **P2** [Eighting's Japanese controls and game guide](https://www.8ing.co.jp/museum/prd/batrider/game.html),
    ordinary fire, sustained cadence, charge without A and
    renewed hold for strong temporary fire.
  - **P3** [Eighting's stage guide](https://www.8ing.co.jp/museum/prd/batrider/stage.html),
    M.CITY and its separate Conflict encounter.
  - **P4** [Original arcade service manual scan](https://pixelsarcadegames.com/wp-content/uploads/2025/07/Armed_Police_Batrider_-_1998_-_Raizing.pdf),
    control panel, joystick and cabinet settings.
  - **P5** [Eighting character and craft guide](https://www.8ing.co.jp/museum/prd/batrider/chara.html),
    identifies Shorty and her Carry Carry.
- Secondary sources:
  - **S1** [ArcadeRTFM European board entry](https://arcadertfm.com/m/batrider),
    program label, cabinet input and defaults.
  - **S2** [Stage-by-stage player account](https://www.socksmakepeoplesexy.net/index.php?a=batrider),
    Single selection, the opening cars and the separate later
    car lot and boss, plus examples of close aura damage.
  - **S3** [Manhattan City target score table](https://shmups.wiki/library/Armed_Police_Batrider/Enemy_list#Manhattan_City),
    distinguishes cars, motorcycles and patrol cars, with
    values by destruction source.
  - **S4** [Shmups Wiki controls and firing frequency](https://shmups.wiki/library/Armed_Police_Batrider#Controls),
    charge, close aura, normal fire, cadence and selection styles.
  - **S5** [Eighting-Raizing specialist wiki](https://eightingraizing.fandom.com/wiki/Armed_Police_Batrider),
    independent explanation of the charge effect and source context.
- Claim IDs: APB-001–APB-005.

## Mechanical decomposition

### Action Genes

- `ACT-562`: steer the same airbike locally along two screen
  axes while the vertical stage scrolls.
- `ACT-161`: line up ordinary fire on one reachable car
  and commit shots without relying on automatic aiming.
- `ACT-1104`: leave A released to prepare charge, choose
  the moment to make close aura contact or reapply A,
  and hold it to use the stronger shot.
- Claim IDs: APB-002–APB-004.

### System Behaviour Genes

- `SYS-215`: resolve contact or projectile damage to
  eligible targets during live flight.
- `SYS-2380`: retain the cadence entered by repeated
  ordinary taps while the player keeps A held.
- `SYS-2381`: a sufficient gap in ordinary fire
  provides a close damaging aura. Re-pressing and
  holding A instead produces a finite strong shot state.
- `SYS-2382`: credit each eligible target destruction
  by its target identity and the damage source that
  destroyed it. In the opening car class, shots and
  aura contact use different score values.
- Claim IDs: APB-003–APB-005.

### Constraint Genes

- No separate constraint gene. The finite approach and
  shared fire control are included in the time and
  charge transitions.

### Information Genes

- The visible flare indicates the short-range aura.
  Its presence and damage are part of the charged state,
  with no separate information gene claimed here.

### Objective Genes

- `OBJ-002`: accumulate score by destroying eligible
  cars. Choosing close contact can raise the credited
  score for a car at the cost of a different approach.
- Claim IDs: APB-002, APB-005.

### Time Genes

- `TIM-003`: the street continues to scroll during
  movement, charging and shooting. A car left behind
  ends that particular engagement without a hit.
- Claim IDs: APB-002–APB-004.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The first cars begin scrolling into reach | Steer in two axes to place Shorty below a selected car and press A without an established charge | Ordinary forward fire reaches the car if it remains in line | APB-002, APB-003 |
| Ordinary taps have established a cadence | Keep A held after the tap sequence | Software repeat maintains ordinary fire at its established rate | APB-003 |
| A fresh equivalent approach still has the target in view | Release A and steer toward the car while leaving the button up | There is no new ordinary fire. Charge becomes available as the stage keeps moving | APB-003, APB-004 |
| The short aura is ready and the selected car approaches its near edge | Keep A released and move into aura range | The aura deals close damage. An aura-attributed destruction uses the aura value | APB-004, APB-005 |
| The aura is ready and the remaining target is farther ahead | Reapply A and hold while steering | Stronger forward fire is available for a limited period. A destroyed target's score depends on the registered source | APB-004, APB-005 |
| The current car was destroyed or passed beyond the engagement | Observe the result, keeping any unrelated damage and score outside the sample | The chosen target has a credited destruction or leaves without it | APB-002, APB-005 |

## Strategic and experiential structure

Ordinary fire avoids the wait and can reach a car from
farther back. The close branch offers a larger score on
the selected target class, but it needs time off fire
and a suitable position near the car. Once charged, the
player can keep the close aura or trade it for a brief
strong shot. The choice is evaluated against continuing
scroll and movement rather than from a stopped menu.

## Replay and variation

On the European board choose Normal Course and Shorty
Type A on Single. Replay the same opening stretch with
one ordinary-shot approach, one with a no-fire aura
approach and one with re-pressed charge. Use the same
ordinary car and avoid unrelated shots in the aura
sample. Observe charge readiness, source of damage and
the score change for that car in each branch. This
protocol isolates attribution without treating the
documented 100 and 1,000 as a measured score total.

## Adjacent systems and history

The Japanese guide separately describes fixed teams,
custom teams and special weapons. The later dealership
targets, cue-producing order and boss provide their own
problems. The European board has additional enabled
selection settings, but this scope only uses an ordinary
initial pilot. The home inclusion and later re-release
context do not supply the analysed ruleset.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-161, ACT-562, ACT-1104 | Steer and shoot, or let go to prepare a re-pressed stronger attack |
| System Behaviour | SYS-215, SYS-2380, SYS-2381, SYS-2382 | Resolve damage, hold tapped cadence, convert an idle-fire interval and credit the cause |
| Constraint | None | Keep the same shot input, pilot and bounded engagement |
| Information | None | Read the ready aura as part of the charged state |
| Objective | OBJ-002 | Accumulate destruction scores |
| Time | TIM-003 | Make the choice before the live scroll carries the target away |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `948` (`GAME-0001`–`GAME-0948`).
- Exact genome matches: none.
- Tied near matches: `GAME-0935` — Magical Chase (`4 / 13 = 0.307692`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Magical Chase (GAME-0935)](../m-r/magical-chase.md) | ACT-161, ACT-562, SYS-215, TIM-003 | Both steer and fire during advancing threats. Magical Chase separately orients or fixes its paired stars and intercepts eligible bullets on the opening route. Batrider's shared shot control switches from ordinary cadence to a released-button charge, then close contact or a re-pressed burst, with cause-specific credit on the cars. | Near, `0.307692`. |

## Taxonomy impact

- Add `ACT-1104` for release-to-charge and renewed hold.
- Add `SYS-2380`, `SYS-2381` and `SYS-2382` for cadence
  retention, aura and burst state, and credited source.
- Reuse five prior genes. See
  [Taxonomy Change 685](../../../research/taxonomy-changes/TAXONOMY_CHANGE_685.md).

## Negative results

- `ACT-1075` prepares a shot while the fire input stays
  held and releases it by lifting. Batrider charges
  while the control is released and fires on re-press.
- `SYS-1494` covers a separate alternate shot's recharge
  independent of primary gunfire. Here the shared input
  must remain released to build charge.
- `SYS-1878` requires a fading multiplier. The documented
  car values depend on the damage source without needing
  that system.
- No verified combination is a proper subset of the signature.

## Delta summary

Tap cadence, release-to-charge, contact damage and
re-pressed stronger fire explain distinct outcomes on
the same short scrolling encounter.

## New facts

- [Confirmed | Corroborated | High] The publisher documents
  tapped cadence retained under A and charge gained when
  A is released (APB-003, APB-004).
- [Confirmed | Corroborated | Medium] The documented car
  scoring distinguishes the close aura from the ranged
  destruction class (APB-005).

## New genes

- [Observation | Corroborated | High] Isolated the input
  cycle, held repeat behaviour and the two charge outcomes.
- [Observation | Corroborated | Medium] Isolated the
  authored target-and-damage-source score table.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_685`
  records four new boundaries and five reused genes.

## New questions

- What are the measured first-charge and strong-fire durations
  on this European program at its default frame rate?
- Under a controlled overlap, which source does the program
  credit if ordinary fire and the aura both damage the same car?
