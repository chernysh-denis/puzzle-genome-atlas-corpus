---
game_id: GAME-0787
slug: omega-boost
game_title: Omega Boost
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-972
  system:
    - SYS-215
    - SYS-2124
    - SYS-2125
    - SYS-2126
  constraint: []
  information:
    - INF-489
  objective:
    - OBJ-288
  time:
    - TIM-003
---

# Game: Omega Boost

## Analysis scope

- Version / ruleset: original English North American commercial PlayStation
  disc, SCUS-94449, 1999. Campaign Play on Normal, using the manual's
  Standard control model and default button assignments as reference.
- Structured analysis target: `PLAT-PLAYSTATION`, first campaign zone through
  credited completion and the return of ordinary flight in the next zone.
- Entry: a fresh Normal campaign at the `1ST ZONE` opening, with the level-one
  craft still at its initial fighting capability.
- Primary decision loop: read the nearest enemy bearing, use Scan to turn
  toward a contact or maneuver around it and release Scan to restore its
  precision. Aim at enemies to acquire laser targets. Press Attack for
  homing fire when targets are locked or for forward Vulcan fire when none
  is locked. Survive the waves and defeat the terminal boss. Read the result
  and return to ordinary flight in the next zone.
- Exit: terminal boss defeated, `COMPLETED` shown with elapsed time,
  destruction ratio and pilot rank, then ordinary level-two flight in the
  observed successor zone. The observed clear did not require every kill.
- Included: Standard direct steering, Scan and its hold/release consequence,
  the lock-on indicator and shared attack input, current combat and the
  first boss clear, performance settlement and observed level increase.
- Excluded: Training and Zone Play as playable packets, alternate controls,
  later zones, level-three Viper Boost, replay retention, death and continues,
  cheat settings, exact input windows, damage formulas and AP thresholds.
- Direct-play status: no local disc execution and no audio playback.
  Visually reviewed the North American booklet and mute stills from two
  independent Normal campaign recordings. One is labelled US. Exact disc
  revision, input traces and hardware identity are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `OB-001` | This target is the 1999 North American full retail PlayStation release, SCUS-94449, developed by Polyphony Digital and published by Sony. | Confirmed | Corroborated | High | P1 printed credits and back cover, P2, S1 |
| `OB-002` | The D-pad or left stick steers the craft. Standard carries forward motion, with separate acceleration and brake commands. | Confirmed | Direct | High | P1 printed pp. 8–9 |
| `OB-003` | The lower-left Scan Guide points toward the nearest enemy. L1 turns toward that bearing. Holding L1 allows movement around the indicated enemy. | Confirmed | Direct | High | P1 printed pp. 8–10 |
| `OB-004` | Holding Scan shrinks its displayed perimeter and gradually makes acquisition less precise. Releasing the button restores precision. | Confirmed | Direct | High | P1 printed pp. 10, 24 |
| `OB-005` | Aiming at eligible enemies builds laser locks. Pressing Attack fires directed homing lasers with a lock or Vulcan forward without one. The lock gauge reports availability, acquisition and firing. | Confirmed | Corroborated | High | P1 printed pp. 8–9, 11–12, W1 10:10–10:40, W2 6:30–7:20 |
| `OB-006` | The first zone moves from groups of enemies through a mid-zone opponent and a terminal boss. The terminal boss defeat settles the zone. | Observation | Corroborated | High | P1 printed p. 16; W1 10:00–12:10, W2 6:10–8:50 |
| `OB-007` | W2 shows `COMPLETED` with 2:33.43, 87% (50/57), Rank A and Level 2. The next zone begins with Level 2. W1 independently shows a clear and a Boost Level increase. | Observation | Corroborated | High | W1 12:00–12:20, W2 8:50–9:20 |
| `OB-008` | The clear assesses time and destruction proportion. Ability Points from zone performance can raise Boost Level. A higher level can hold more laser locks in later combat. | Confirmed | Corroborated | High | P1 printed pp. 12, 17–18, 25; W1 12:00–12:20, W2 8:50–9:20 |

## Basic data

- Release / origin: Polyphony Digital, Sony Computer Entertainment,
  North American PlayStation, 1999.
- Platform or physical form: commercial North American PlayStation CD-ROM.
- Mechanical family: real-time system pressure (`FAM-010`).
  The craft intentionally maneuvers while enemies and damage continue.
- Primary interaction: steer and redirect, weigh whether to keep scanning,
  acquire targets, then decide when to fire and when to evade.

### Sources and limits

- P1 — [Sony's North American Omega Boost manual](https://www.videogamemanual.com/ps1/Omega%20Boost%20%28USA%29.pdf).
  Printed pp. 8–12 cover the display, Scan, Vulcan and laser.
  Printed pp. 16–18 and 24–25 cover zone flow, completion, Scan precision
  and points. Read the scanned source pages as images. The case and
  booklet establish the retail product; no unauthorised game copy is used.
- P2 — [Polyphony Digital's studio profile](https://www.polyphony.co.jp/message/).
  Independently identifies the title among the studio president's work.
  It does not specify the disc version or combat mechanics.
- W1 — [MadMatty, US PlayStation longplay](https://www.youtube.com/watch?v=K3YFLlD-b_s).
  The Normal campaign starts in the 9:10 chapter, after Training footage.
  First-zone combat appears around 9:50–11:50 and its clear around
  12:00. The channel allows save states. Its later bonus segments
  disclose cheats and remain outside scope. The earlier capture establishes
  visible transitions only.
- W2 — [NintendoComplete, Normal PlayStation run](https://www.youtube.com/watch?v=dT39UbpmSUY).
  The opening zone starts near 6:10. A `WARNING` appears around 7:50.
  Around 8:50 the result shows 2:33.43 and 50/57. Ordinary successor flight
  follows with Level 2. The author reports no cheats. The metadata
  does not identify an executable revision.
- S1 — [North American retail record and disc photography](https://www.psxdatacenter.com/games/U/O/SCUS-94449.html).
  The disc scan ties SCUS-94449 to this retail presentation. Exact production
  batch and screen-recording binaries remain unverified.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Direct steering answers nearby threats while the craft
  travels within the battlefield. Standard flight is not fixed to the
  lateral slice of a predetermined corridor. Evidence: OB-002.
- `ACT-972` — Actuate Scan to turn toward the nearest indicated
  hostile. Hold Scan and apply directional input to move around it.
  Evidence: OB-003.

### System Behaviour Genes

- `SYS-215` — Active flight combat resolves aimed damage and incoming
  threats against current vitality. A final boss attack can clear the
  current zone. Evidence: OB-005–OB-007.
- `SYS-2124` — Sustained Scan deteriorates its precision. Release to
  restore the detector before the next use. Evidence: OB-004.
- `SYS-2125` — Aim establishes laser locks before the shared Attack
  press. That press chooses homing output if targets are acquired
  and a forward direct shot otherwise. Evidence: OB-005.
- `SYS-2126` — The completed combat zone evaluates elapsed time and
  counted destruction. Performance can raise the carried weapon
  level and its possible simultaneous lock-ons. Evidence: OB-007–OB-008.

### Constraint Genes

- No separate gene for the current lock limit. The change of capacity
  with credited weapon level is part of the settlement system. No fixed
  universal number of targets or mandatory kill ratio is asserted.

### Information Genes

- `INF-489` — Read the nearest threat bearing, aim marker and current
  lock-on gauge while judging where to steer and when to fire.
  Evidence: OB-003–OB-005.

### Objective Genes

- `OBJ-288` — Defeat the terminal boss, accept the result and reach
  ordinary flight in the successor zone. Optional kills can change
  the result without being required for clearing. Evidence: OB-006–OB-008.

### Time Genes

- `TIM-003` — Movement and combat continue while scanning and aiming.
  The elapsed time becomes a reported performance component.
  Evidence: OB-002–OB-008.

## Reproducible transitions

| Initial state | Action | Visible result | Evidence |
| --- | --- | --- | --- |
| Offscreen enemy in the opening zone | Press Scan according to the lower-left guide | Craft turns toward the indicated enemy | OB-003 |
| Scan held and direction applied | Maneuver around that enemy, then release Scan | Relative movement uses the indicated contact; the next Scan can use restored precision | OB-003–OB-004 |
| No acquired laser target | Press Attack | Vulcan fire travels in the facing direction | OB-005 |
| Eligible enemies under aim | Acquire targets, then press Attack | The gauge shows firing and guided lasers pursue acquired enemies | OB-005 |
| Terminal ship still active | Continue attacking while surviving the return fire | Terminal damage resolves and the result credits the zone | OB-006–OB-007 |
| First zone completed in W2 | Allow the result and transition to finish | 2:33.43, 50/57, Rank A. Ordinary second-zone flight shows Level 2 | OB-007–OB-008 |

## Strategic and experiential structure

- The player can reorient without spending a guided shot. Holding Scan
  gives a place to maneuver around the contact but makes prolonged
  detection less precise.
- Aimed acquisition changes the result of the next Attack press.
  Delay to capture more targets or fire and reposition while threats
  continue. The machine's current level bounds how many locks are possible.
- Finishing quickly and destroying more enemies can both matter to the
  carried capability. The terminal boss still determines the local clear.

## Replay and variation

- The two runs preserve the first zone's major sequence. Individual
  attacks and the credited destruction report depend on player choices.
- No universal rank threshold or damage estimate is inferred from
  the two captures. Exact hand inputs are not readable from the stills.

## Adjacent systems and history

- Training teaches Scan practice but the normalized scenario begins in
  Campaign Play. A successor zone is observed only to verify the handoff.
- Higher levels, Viper Boost, alternate editions and route-wide rankings
  require separate analysis.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-972` | direct flight and expected enemy bearing |
| System Behaviour | `SYS-215`, `SYS-2124`, `SYS-2125`, `SYS-2126` | damage, Scan precision, attack selection and performance carryover |
| Constraint | none | lock capacity is included in the level transition |
| Information | `INF-489` | threat guide, reticle and current lock indication |
| Objective | `OBJ-288` | first boss, credited clear and successor control |
| Time | `TIM-003` | live flight and combat |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `786` (`GAME-0001`–`GAME-0786`).
- Exact genome matches: none.
- Tied near matches: `GAME-0550` — Ghost of Yōtei (`3 / 15 = 0.200000`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0550` — Ghost of Yōtei | ACT-008, SYS-215 and TIM-003. Direct navigation and active combat inside a progressing encounter. | The scoped Yōtei encounter uses signalled attack responses on the ground. Omega Boost steers around indicated aerial threats, aims for laser acquisition and carries graded capacity into the next zone. | Near, `3 / 15 = 0.200000` |

### Preserved research notes

- New genes: ACT-972, SYS-2124, SYS-2125, SYS-2126.

## Taxonomy impact

- Five definitions reused and four added. Existing flight and combat
  terms cover steering, live combat, threats and credited handoff.
- [Taxonomy Change 528](../../../research/taxonomy-changes/TAXONOMY_CHANGE_528.md)
  records where Scan, fired output and capability settlement differ from
  related rules. Earlier signatures and definitions remain in place.

## Negative results

- Scan guides and turns the craft. Laser targets require aim, and a mark
  alone does not damage the target.
- The two fired outputs use the same Attack press. The observed scheme
  does not require holding and releasing the attack button to commit a volley.
- The observed 50/57 clear rules out a universal all-enemies condition
  for the first Normal zone. It does not establish how every possible
  enemy enters the reported denominator.

## Delta summary

## New facts

- [Observation | Corroborated | High] The first Normal zone settles
  incomplete destruction with a successful result and level-two flight.

## New genes

- [Confirmed | Direct | High] Dedicated enemy-bearing Scan and its
  held deterioration and release recovery are given distinct records.
- [Confirmed | Corroborated | High] Contextual Attack and graded
  capacity settlement supply two additional transitions.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_528` adds four
  definitions for this bounded first-zone signature.

## New questions

- What Scan precision curve and switch policy apply to multiple live contacts?
- Which exact AP thresholds separate the two early weapon levels?

## Next recommended game

- [Hypothesis | Limited | Medium] GAME-0788 Potionomics: Masterwork Edition
  on Xbox Series X|S. Follow a potion through brewing and credited pricing.

## Why this game

- [Observation | Corroborated | High] The first zone connects directional
  information to steering and attack selection, and connects a battle outcome
  to the weapon capacity available in the next encounter.
