---
game_id: GAME-0996
slug: ninja-gaiden-ragebound
game_title: "NINJA GAIDEN: Ragebound"
analysis_status: reviewed
reviewed: 2026-12-11
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
  system:
    - SYS-2448
    - SYS-2449
  constraint: []
  information:
    - INF-836
  objective: []
  time: []
---

# Game: NINJA GAIDEN: Ragebound — Carry Hypercharge across Ryu’s lesson

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
In Ryu’s Test, Kenji first strikes the small marked dummy to his
right. The acquired charge travels with him to a separate upright
timber blocker on his left. The powered strike opens the passage.

## Analysis scope

- Version / ruleset: complete Nintendo Switch digital release,
  `PLAT-NINTENDO-SWITCH`, July 31, 2025. The English Switch recording
  shows the early training route. Its exact patch is unverified.
- Entry: the start of Ryu’s Hypercharge instruction in stage 1-1,
  after the prologue and the earlier movement lessons. Kenji stands
  between the small aura-marked dummy and the left timber blocker.
- Primary decision loop: recognise the source, reach it and strike
  it with the blade. Read the acquired charge, turn left and carry
  it to the timber. Strike while powered and inspect the opened gap.
- Exit: the first timber falls apart, the charge effect subsides
  and Kenji can move through. Stop before the next linked obstacles.
- Included: directed movement and blade contact, source eligibility,
  acquired charge feedback, temporary carry, charge use and removal
  of the first physical obstruction.
- Excluded: precise charge duration, whiff consumption, player-hit
  cancellation, vitality-paid charge, later Kumori attack matching,
  later lesson targets, bosses, prologue and performance modes.
- Direct-play status: no local Switch play. The in-game explanation
  and Switch-attributed recording show this lesson. A Switch Lite
  review and the stage guide corroborate acquisition and application.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| NGR-001 | Nintendo lists the full Switch download from July 31, 2025, and Dotemu confirms Switch in the commercial launch. | Confirmed | Corroborated | High | P1, P2 |
| NGR-002 | In this lesson a blade strike destroys the marked small dummy and grants an immediately visible Hypercharge. | Observation | Corroborated | High | R1, S1, S2 |
| NGR-003 | Kenji keeps the visible charge as he turns and moves to the separate timber to the left. | Observation | Corroborated | High | R1, S1 |
| NGR-004 | The powered strike breaks the intact timber, spends the acquired state and makes the passage available without clearing the whole tutorial. | Observation | Corroborated | High | R1, S1 |
| NGR-005 | Ryu teaches a separate manual vitality cost later in the route. It is outside the first marked-source sequence. | Observation | Corroborated | High | R1, S1 |

## Basic data

- Release / origin: developed by The Game Kitchen, published by
  Dotemu for the Switch release.
- Mechanical family: `FAM-017`, ordered dependency sequencing.
  The player secures a transient resource at one target, then
  spends it on a second target in a mechanically necessary order.
- Primary sources:
  - **P1** [Nintendo eShop product record](https://www.nintendo.com/us/store/products/ninja-gaiden-ragebound-switch/).
    Commercial platform, publisher and date.
  - **P2** [Dotemu release announcement](https://www.dotemu.com/ninja-gaiden-ragebound-is-launching-on-july-31th/).
    Gives the studio relationship and Switch commercial release date.
- Recorded play:
  - **R1** [Nintendo Switch 1 Gameplay in 4K, English training trace](https://www.youtube.com/watch?v=mWAuNVFL-84&t=466s).
    At 7:46–7:50 Ryu introduces Hypercharge and explains that
    defeating an aura-bearing target gives an enhanced attack.
    At 7:50.5 the small marked dummy stands to the right and the
    large timber is intact at the left. At 7:51.5–7:52.25 the
    blade attack breaks the dummy and a bright effect is visible
    around Kenji. At 7:52.75 he has moved left toward the still
    intact blocker. At 7:53.25–7:53.75 the timber splits and Kenji
    has cleared the place it occupied. A later instruction at
    approximately 8:30 teaches a separate source of charge. The
    capture identifies Switch 1; the executable version is unknown.
- Supporting sources:
  - **S1** [Neoseeker stage 1-1 guide](https://www.neoseeker.com/ninja-gaiden-ragebound/1-1_Ryu%27s_Test).
    Describes destroying the smaller right dummy, using the
    charge on the left log and reaching further lessons.
  - **S2** [Finger Guns Switch Lite review](https://fingerguns.net/reviews/2025/08/15/ninja-gaiden-ragebound-review-switch-flip-around-and-find-out/).
    Corroborates the transient power and aura-matched attacks in the release.

## Mechanical decomposition

### Action genes

- `ACT-008`: approach the source, turn and move to the blocker
  under direct positional control.
- `ACT-161`: direct Kenji’s blade first into the reachable marked
  dummy and then into the intact timber.

### System behaviour genes

- `SYS-2448`: a qualifying defeat grants a temporary charged
  state that stays with Kenji between the two targets.
- `SYS-2449`: the later charged hit spends that state and splits
  the standing timber, opening movement to the left.

### Constraint genes

No separate constraint gene is admitted. Blade eligibility, charge
availability and target reach belong to the scoped transitions.

### Information genes

- `INF-836`: read the aura on the source and then the acquired-charge
  effect on Kenji before deciding to attack the next target.

### Objective genes

No separate objective gene is admitted. The local opening is a
physical route change, without an independently observed credit flag.

### Time genes

No separate time gene is admitted. The finite carry period is a
property of the charge. Its limit was not measured.

## Reproducible transitions

| Before | Action | Observed resolution | What it establishes | Claim |
| --- | --- | --- | --- | --- |
| Kenji stands between the small marked dummy and the intact timber | Move right and strike the small dummy with the sword | The small dummy breaks and a bright charge cue appears on Kenji | The source grants a state before the other target is hit | NGR-002 |
| Charge is visible and the timber remains intact | Turn and move left to blade reach | The effect follows Kenji across the floor | The grant can be carried to a different target | NGR-003 |
| Kenji is charged and is beside the left blocker | Commit a sword strike against the timber | The wood splits, the charge cue subsides and the former obstruction is passable | The charged impact spends the acquired state and opens the local route | NGR-004 |

## Strategic and experiential structure

- The source and the application target are on opposite sides.
  Repositioning matters between the two blade contacts.
- The source’s aura signals where to acquire the charge. The
  effect on Kenji indicates when the follow-up is ready.
- The timber’s split is physical feedback. Additional lesson
  opportunities follow after the first passage opens.

## Replay and variation

- Repeat the released Switch first-stage lesson. Start with the
  small marked dummy intact and the left timber still blocking the
  route. Use the blade against the dummy, turn back and strike the
  timber during the visible charge.
- This positive trace does not measure expiry, whiff consumption or
  the effect of an ordinary blade hit on intact timber.
- Ryu later teaches a vitality-paid charge. That variant is not an
  alternative execution of the same source transition.

## Adjacent systems and history

- The game also uses other aura and attack types later. The
  sample precedes their use, so the evidence supports the
  current sword lesson only.
- Platform and patch concerns are documented on the game’s
  commercial and review pages. The scoped inference rests on
  visible rule changes during the recorded Switch lesson.

## Normalised genome

| Type | Active gene IDs | Scope |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161` | Reach and strike the two separate objects |
| System behaviour | `SYS-2448`, `SYS-2449` | Acquire a transient charge, then spend it on the route blocker |
| Constraint | none | Reach and eligibility are parameters of the two transitions |
| Information | `INF-836` | Read source aura and carried readiness |
| Objective | none | Local physical opening within ongoing training |
| Time | none | Finite carry described without a separate timer mechanism |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `995` (`GAME-0001`–`GAME-0995`).
- Exact genome matches: none.
- Tied near matches: `GAME-0759` — Shadow Gambit: The Cursed Crew (`2 / 8 = 0.250000`).
- Supported combination subsets: none.
- Scan date: 2026-12-11.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0759` Shadow Gambit: The Cursed Crew | `ACT-008`, `ACT-161` | Both position an embodied character before a direct attack. Shadow Gambit uses Blink to reach and strike the marked guard and receives a new authored prompt. Kenji first obtains temporary power from one object and spends it to physically clear another. | Near, `0.250000`. |

- New genes: `SYS-2448`, `SYS-2449`, `INF-836`.
- Classification result: `New gene`.
- Evidence and reasoning: the source can be destroyed before the
  obstacle is touched. The charge and its cues are separately observable
  across both contacts.

### Preserved research notes

- New genes: `SYS-2448`, `SYS-2449`, `INF-836`.
- Classification result: `New gene`.
- Evidence and reasoning: the source can be destroyed before the
  obstacle is touched. The charge and its cues are separately observable
  across both contacts.

## Taxonomy impact

- Registry changes: three Active genes and two reused genes.
- Taxonomy-change record: [Taxonomy Change 732](../../../research/taxonomy-changes/TAXONOMY_CHANGE_732.md).
- Candidate terms: marked-source charge, charged obstruction clearance,
  and visible charge readiness.

## Negative results

- The recording does not establish behaviour if the attack misses
  or the charge expires before impact.
- No stage-clear or named-ability credit is observed at the first
  timber apart from access through the local obstruction.
- No verified combination is a proper subset of the scoped genome.

## Delta summary

Scope: the first marked dummy, the carried charge and the first
left timber blocker in the released Switch training stage.

## New facts

- [Observation | Corroborated | High] The short-lived source reward
  can be carried across the training room and spent on the first local
  obstacle. NGR-002–NGR-004.

## New genes

- [Observation | Corroborated | High] `SYS-2448`, `SYS-2449`, `INF-836`.

## New combinations

- [Observation | Direct | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_732`.

## New questions

- Which commit or contact event consumes the charge on a swing
  that never connects?

## Next recommended game

- [Hypothesis | Limited | Medium] *Dune II: The Building of a Dynasty*,
  original North American DOS release.
- Optimisation criterion: reproduce a first-mission refinery unload.
- Expected information gain: distinguish transported spice from
  spendable credits and first-mission objective progress.
