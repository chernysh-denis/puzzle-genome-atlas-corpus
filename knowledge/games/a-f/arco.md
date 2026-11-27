---
game_id: GAME-0765
slug: arco
game_title: "Arco"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-019
    - ACT-189
  system:
    - SYS-1963
    - SYS-2081
    - SYS-2082
  constraint:
    - CON-351
  information:
    - INF-061
  objective: []
  time:
    - TIM-048
---

# Arco

## Analysis scope

- Version / ruleset: English commercial Windows Steam base game,
  released on 15 August 2024. Act 1, Pilgrimage, the first moving
  target, attacking reply and interrupt phases of the enclosed
  practice bout with Father. Both captures show mouse commands
  in the full game's Act 1. The installed executable revisions
  and recording hosts remain unverified.
- Structured analysis target: `PLAT-WINDOWS-PC`. See the
  [platform metadata](../../platforms/games.json).
- Entry: finish the preceding dummy drill, then enter the father's
  first moving-target lesson. Tecolotl, called Teco in dialogue,
  and Father are the two active participants on the sand.
- Primary decision loop: inspect the opponent's cue in the frozen
  planning state. Choose a move destination, wait in place or
  choose a close attack and its target. The chosen action starts
  one interval in which both actors carry out their actions in
  continuous space. Use distance or an early interrupt to limit
  the reply, then reassess position and Magia when planning returns.
- Positive exit: land the close strikes in the interrupt phase
  and reach Father's acknowledgment before the lesson with
  thrown tomatoes. Neither the exact internal step counter nor
  a universal damage requirement is inferred.
- Negative branch: an attack aimed at the ground stays directed
  at that location even if the target moves. With Father already
  adjacent, starting a retreat while his attack resolves can leave
  insufficient time to get clear. An interrupt relies on an
  eligible hit before the pending hostile effect. The two captures
  establish the successful lesson successor, not all timing failures.
- Included: point and opponent targeting, ordinary movement and
  waiting, the displayed Magia tradeoff, movement-coupled close
  strikes, limited intent disclosure, overlap and interrupt.
- Excluded: the preceding dummy-drill outcome, the following
  tomato lesson, curved projectile avoidance, skills unlocked
  later, guilt spirits, other chapters, demo, ports, assist mode,
  global death or checkpoint policy and exact timing measurements.
- Direct-play status: no personally executed Steam copy or input.
  The release pages, developer interview and silent background
  frames of two full-release recordings were reviewed.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| ARC-001 | The commercial Windows Steam base game launched on 15 August 2024 with simultaneous turn-based combat. | Confirmed | Corroborated | High | P1; P2 |
| ARC-002 | In the scoped spar, command selection stops ordinary movement. Committing one Move, Wait or attack opens a common execution interval for both actors before the next planning state. | Observation | Corroborated | High | P2; P3; W1 5:57–6:04 and 7:05–7:21; W2 10:27–10:51 |
| ARC-003 | Point-targeting fixes an attacked spot; selecting Father makes the close attack pursue him and try to strike once in reach. A dedicated move supplies a position without the attack. | Observation | Corroborated | High | W1 6:55–7:22; W2 10:12–10:51 |
| ARC-004 | Attacks spend Magia. The preceding help specifies one recovered on Move and three on Wait; selecting the avatar's current location with Move invokes Wait. The spar shows a costed Running Punch and the available reserve on the HUD. | Observation | Corroborated | High | W1 6:17–6:26 and 7:10–7:16; W2 11:59–12:07 |
| ARC-005 | The red action marker warns of an attacking intent. Inspection can show Father’s action and damage, including a displayed zero-damage practice attack. Spacing and execution still determine contact. | Observation | Corroborated | High | W1 7:25–7:45; W2 11:28–11:42 and 12:02–12:09 |
| ARC-006 | An eligible Interrupt can stop a pending action on contact. The recorded first close answer produces visible knockback, then successful further contact brings Father’s acknowledgment. | Observation | Corroborated | High | W1 7:53–8:18; W2 11:47–12:25 |

## Basic data

- Commercial Windows Steam English base game. Developers: Franek
  Nowotniak, Max Cahill, José Ramón García and Antonio Uribe.
  Publisher: Panic. Steam app 2366970.
- Mechanical family: FAM-009. Spacing and qualified interruption
  let the player counter a disclosed attack category while
  preserving the option available on the next planning beat.
- Sources checked 2026-11-27.

### Sources and limits

- P1. [Steam commercial game page](https://store.steampowered.com/app/2366970/Arco/).
  Identifies the base product, Windows support and release date.
- P2. [Official Arco press kit](https://arco.game/presskit/).
  Establishes the commercial release and simultaneous combat
  structure. The landing page is used as text evidence.
- P3. [Developer interview, 15 August 2024](https://www.gamedeveloper.com/design/why-fuck-around-and-find-out-became-the-backbone-of-arco-s-combat).
  The developers describe selecting a command during a freeze and
  the co-execution of actions. Their account separates the
  released planning model from a discarded timeline prototype.
- W1. [The Collector's Hubs, full commercial Act 1](https://www.youtube.com/watch?v=E5eOspMYyYM&t=415s).
  The creator-supplied Steam copy covers the complete route.
  5:57–6:28 includes preceding rule explanations. 6:55–8:18
  shows moving-target practice, the damaging-action cue and
  interrupt practice through the acknowledgment.
- W2. [tomix9tomix, Pilgrimage](https://www.youtube.com/watch?v=yq_p6dxb81I&t=610s).
  A separate commercial-release recording shows the same
  target choice (10:12–10:51), spacing feedback (11:28–11:42),
  displayed attack details (12:02–12:09), interrupt and exit
  (12:09–12:25). Mouse commands and the Steam link identify the
  intended ruleset but do not authenticate an installed build.

## Mechanical decomposition

### Actions

- `ACT-019`: choose a currently available attack, then point at
  a fixed spot or the moving opponent. ARC-003.
- `ACT-189`: place a movement endpoint on the sand, away from
  Father if retreating. Delegated motion begins on commitment.
  Confirming Move in place is the separate Wait choice. ARC-002–ARC-004.

### System behaviours

- `SYS-1963`: an addressed attack advances toward Father as
  part of its resolution, attempts melee once in reach and
  leaves the resulting positions in the arena. ARC-003.
- `SYS-2081`: Move and Wait return different amounts to the same
  Magia reserve. Wait gains more but does not change position.
  Attacks spend from that reserve. ARC-004.
- `SYS-2082`: contact from an eligible interrupt can cancel the
  target's action while that action is pending within the shared
  interval. Damage and visible knockback are distinct effects
  of the observed punch; exact collision rules are out of scope. ARC-006.

### Constraints

- `CON-351`: sufficient Magia is needed for a costed attack.
  The scoped Running Punch advertises a cost of one. ARC-004.

### Information

- `INF-061`: the red attack category is shown over the actor.
  Inspection can show the action, damage and Interrupt flag;
  it does not reveal a full spatial timeline or guarantee contact. ARC-005.

### Objectives

The end of the scoped lesson is the recorded acknowledgment.
The teaching rule and the visible handoff establish the boundary
without an independent assertion about its hidden counter.

### Time

- `TIM-048`: one accepted command ends frozen deliberation and
  both participants move or act in a common continuous interval.
  Ordinary planning returns if the spar continues. ARC-002.

## Reproducible transitions

| Start | Action | Observed or qualified successor | Evidence |
| --- | --- | --- | --- |
| Father starts moving in the bounded sand pen | Inspect and distinguish attack on a ground point from attack on Father | A point stays fixed; actor targeting invokes pursuit and then eligible melee contact. | ARC-003 |
| Planning with an attack marker over Father | Choose a clear point away while there is room to move | Both actions resolve in common time; ordinary Move restores one Magia. | ARC-002, ARC-004, ARC-005 |
| Father is already within close reach | Attempt to use distance alone | The tutorial warns that there may be too little time to move clear; this is a conditional warning, not a measured reach threshold. | ARC-005 |
| Plan a close strike against the pending attack | Select a punch with Interrupt and reach contact early | The designated hit can stop the unfinished action. Father is visibly displaced after the close hit. | ARC-006 |
| Successful interrupt phase with further contact | Complete the exchange | Father acknowledges the result, then opens talk for the separate projectile lesson. | W1 8:15–8:20; W2 12:19–12:25 |

## Strategic and experiential structure

Retreat before the attack begins if there is room to create distance.
A move gives up the chance to strike but replenishes Magia and changes
where the next exchange begins. Waiting offers greater recovery when
standing in place is safe. When Father is too close for a safe retreat,
a successful early interrupt can prevent his pending reply. An attack
directed at an actor can spend part of the same interval closing the
distance, so choosing a target does not guarantee arrival in time.

## Replay and variation

Both recordings pass through the same ground-versus-actor targeting
lesson and the same interrupt successor. Their cursor paths and
the time spent inspecting options vary. Animation timing, an exact
maximum target speed, damage in other fights, and what would happen
on every failed commit are not reproduced by these recordings.

## Adjacent systems and history

Outside this authored exercise, projectiles can persist and guilt
spirits can act during planning. The developer account explains
both why the general game has timing exceptions and why the
discarded forecast timeline cannot be assigned to this bout.

## Normalised genome

- Action: ACT-019, ACT-189.
- System Behaviour: SYS-1963, SYS-2081, SYS-2082.
- Constraint: CON-351.
- Information: INF-061.
- Objective: none separately established.
- Time: TIM-048.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `764` (`GAME-0001`–`GAME-0764`).
- Exact genome matches: none.
- Tied near matches: `GAME-0688` — Lunar: Silver Star Story Complete (`2 / 14 = 0.142857`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Lunar: Silver Star Story Complete (GAME-0688)](../g-l/lunar-silver-star-story-complete.md) | ACT-019, SYS-1963 | Both let a selected close attack advance toward its target before striking. Lunar settles a party's declared actions in initiative order. Arco commits one command into a shared interval where the opponent can move or strike at the same time, so the travel before contact matters for an interrupt. | Near, `0.142857`. |

## Taxonomy impact

Separate command-priced recovery, a pending action's interruption
and shared-time execution. Five existing definitions transfer.
See [TAXONOMY_CHANGE_507](../../../research/taxonomy-changes/TAXONOMY_CHANGE_507.md).

## Negative results

- A move chosen while already adjacent is not a guaranteed dodge.
- Selecting a ground point does not bind the attack to a moving actor.
- The one-command overlap does not match TIM-005's separate
  hostile phase or TIM-033's party-wide command batch.
- The precalculated attack timing interface described as a discarded
  idea is absent from the scoped release. INF-009 is not admitted.
- Neither capture proves a zero-Magia selection result from its
  input stream, universal hit timings, a full loss reset or a
  hidden lesson-completion condition.

## Delta summary

Add the released Windows spar from moving-target selection to
Father's acknowledgment of the interrupt exchange.

## New facts

- The rule card specifies one Magia on Move and three on Wait.
  The latter can be selected by confirming Move on Tecolotl.
- An eligible hit can stop a pending action in the same interval.
  The opponent's category marker precedes the player's choice.

## New genes

SYS-2081, SYS-2082 and TIM-048.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

Two system behaviours and one time gene. See
[TAXONOMY_CHANGE_507](../../../research/taxonomy-changes/TAXONOMY_CHANGE_507.md).

## New questions

A separately recorded controlled failure could establish which
contact timing cancels a prepared attack, and whether the teaching
step counts interrupts independently of damage. This analysis
does not infer those predicates from the passing traces.

## Next recommended game

Begin Selection 068 with The Cosmic Wheel Sisterhood on the
commercial Nintendo Switch release. Follow a crafted card from
eligible components through a credited reading boundary.

## Why this game

The spar puts advance, retreat, recovery and interruption in an
observable shared interval while keeping later encounter systems
outside the boundary.

## Review status

Reviewed 2026-11-27. The official release information, developer
interview and two separate release captures support the scoped
sequence. Exact installed builds and private timing coefficients
were not inspected.
