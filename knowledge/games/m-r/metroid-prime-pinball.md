---
game_id: GAME-0969
slug: metroid-prime-pinball
game_title: Metroid Prime Pinball
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-895
  system:
    - SYS-146
    - SYS-2418
  constraint: []
  information: []
  objective:
    - OBJ-002
    - OBJ-461
  time:
    - TIM-003
---

# Game: Metroid Prime Pinball — Start the Pirate Frigate’s timed parasite challenge

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
On the Pirate Frigate, send the live ball into the illuminated
receiver when it offers Parasite Purge. The targets move while the
clock runs. Hits and points can accumulate without earning the
artifact for clearing the attack.

## Analysis scope

- Version / ruleset: original North American Nintendo DS retail card,
  released October 24, 2005, `NTR-AP2E-USA`, `PLAT-NINTENDO-DS`.
  Default left and right shoulder flippers. The card code comes from
  release records, and the recorded run is labelled as the US version.
- Entry: select Multi Mission on a fresh run and start Pirate Frigate.
  Start with the first ball and the board in its ordinary scoring state.
- Primary decision loop: use a flipper at contact to keep the live
  ball in play and send it toward the upper table. Bumper contact can
  cycle the hologram receiver's offer. Send the ball into the receiver
  while it offers Parasite Purge. Its entry closes and the clock replaces
  the running score display. Return the ball toward the moving parasites.
  The direct route toward the targets competes with spending a shot
  against the closed receiver to extend the remaining time.
- Exit: the first Parasite Purge attempt settles. Focus on the path
  actually shown in the recording, in which the countdown runs out
  with a parasite still present. Keep the documented clear condition
  separate from this observed timeout.
- Included: ball and flipper contact, regular scoring, the receiver
  selecting and then starting a challenge, moving targets, timer,
  documented clear condition, and timeout with ordinary play continuing.
- Excluded: other challenge starts, optional pickup and nudge tactics,
  artillery, tilt behaviour, multiball, advanced and expert levels,
  bosses, travel, Single Mission scoring strategy and wireless play.
- Direct-play status: no independent Nintendo DS session. The
  publisher's booklet and two table guides document the controls and
  rules. On-screen evidence is a US-version capture. It shows the first
  start and timeout, and does not identify a build checksum.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MPP-001 | Fuse Games developed the Nintendo release. The North American retail release was October 24, 2005. | Confirmed | Corroborated | High | P2, P3, S1, S2 |
| MPP-002 | L and R actuate their respective flippers. A live ball can rebound and score independently of the table's current challenge. | Confirmed | Corroborated | High | P1, S3, S5 |
| MPP-003 | Bumper hits cycle the offered hologram challenge. Entry into its receiver with Parasite Purge offered starts the timed Level 1 attack. | Confirmed | Corroborated | High | S3, S4, S5 |
| MPP-004 | Shoot the live moving targets before time expires. More parasites can arrive, and contact with the raised receiver wall can add five seconds in a timed challenge. | Confirmed | Corroborated | High | S3, S4 |
| MPP-005 | A successful Parasite Purge clear can earn an artifact in Multi Mission. The recorded first attempt times out with a target still present and resumes showing points without an artifact-award message. | Confirmed | Corroborated | High | P1, S3, S4, S5 |

## Basic data

- Release / origin: Fuse Games, published by Nintendo.
  North American Nintendo DS card, October 24, 2005.
- Mechanical family: `FAM-007`, physics and object manipulation.
  The table's ordinary flippers and physical contacts remain the means
  of directing shots during the temporary challenge.
- Primary sources:
  - **P1** [Nintendo of America instruction booklet](https://metroid.retropixel.net/games/mppinball/manual/mppinball_manual.pdf),
    printed pages 4 and 6 for the flippers and the difference between
    Multi Mission progression and Single Mission high-score play.
  - **P2** [Nintendo product overview](https://www.nintendo.com/en-gb/Games/Nintendo-DS/Metroid-Prime-Pinball-271705.html),
    platform, publisher and the full product's table and mission structure.
    The European listing is not the date for the selected edition.
  - **P3** [Nintendo annual report for fiscal 2006](https://www.sec.gov/Archives/edgar/vprr/0601/06014789.pdf#page=36),
    North American launch date in Nintendo’s regional release table.
- Secondary sources:
  - **S1** [MobyGames Nintendo DS releases](https://www.mobygames.com/game/21714/metroid-prime-pinball/releases/nintendo-ds/),
    North American release entry.
  - **S2** [GameFAQs release data](https://gamefaqs.gamespot.com/ds/928291-metroid-prime-pinball/data)
    and [VGDB retail record](https://www.vgdb.com.br/nintendo-ds/jogos/metroid-prime-pinball/),
    date, developer, publisher and territory-specific card code.
  - **S3** [Metroid Recon table guide](https://metroid.retropixel.net/games/mppinball/tables.php),
    receiver selection, receiver wall, target arrivals and the difference
    between score and artifact rewards.
  - **S4** [Heffenfeffer's table guide](https://gamefaqs.gamespot.com/ds/928291-metroid-prime-pinball/faqs/39711),
    Pirate Frigate Holodeck Hijinks and Multi-Mission artifact sources.
  - **S5** [LongplayArchive US-version recording](https://www.youtube.com/watch?v=V0A9ZjArKIQ&t=70s).
    At 1:10–1:17 the table displays the score. At 1:18 the ball
    reaches the lit receiver, and at 1:19 the Parasite Purge Level 1
    banner and countdown are visible. At 1:21 the first targets are
    visible up-table. At 2:21–2:23 a moving target remains beside
    the active clock, which shows about three seconds at 2:23.
    At 2:26 the panel shows points again. Later awards in the same
    run are outside this traced attempt.

## Mechanical decomposition

### Action Genes

- `ACT-895`: time the side-specific flipper against a descending
  live ball. A good contact both prevents a drain and can send the
  ball toward a target or the receiver. Claims MPP-002, MPP-003.

### System Behaviour Genes

- `SYS-146`: the ball continues under gravity and rebounds off
  the table and contacted fixtures between player-controlled contacts.
  Claims MPP-002, MPP-003.
- `SYS-2418`: bumper contacts can advance the offered hologram.
  Entering the offered challenge's receiver switches the live table
  from regular scoring to the timed encounter. Claims MPP-003, MPP-004.

### Objective Genes

- `OBJ-002`: ordinary table matches can accumulate points before
  the local timer starts and while the timed challenge is active.
  Score is restored on the display after the attempt. Claims MPP-002, MPP-005.
- `OBJ-461`: the progression reward requires clearing the
  currently active moving target swarm before expiry. A partial clear
  with points leaves that condition unmet. Claims MPP-004, MPP-005.

### Time Genes

- `TIM-003`: the state of the moving ball, target positions and
  the active countdown advance while flipper inputs are accepted.
  Claims MPP-002, MPP-004, MPP-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Multi Mission opens on Pirate Frigate | Serve the first ball and time either flipper at contact | The ball stays live and ordinary hits can already add points | MPP-002 |
| The receiver is offering a challenge | Hit a cycling bumper if needed, then send the ball into the receiver while it offers Parasite Purge | The receiver closes. Parasite Purge Level 1 starts at sixty seconds | MPP-003, MPP-004 |
| Parasites move across the upper table before time expires | Direct flipper shots toward the upper playfield. A hit on the closed receiver face can buy five seconds | Contacts can remove individual targets, and more targets can enter while one remains | MPP-004 |
| One or more parasites remain on the table | Let the clock expire, as in the recorded first attempt | The attempt ends. The display returns to points without showing an artifact award | MPP-005 |
| The active target set can still be cleared in time | Hit the remaining required targets before expiry | Documented alternative: the game can award an artifact in Multi Mission | MPP-004, MPP-005 |

## Strategic and experiential structure

The receiver selects a problem and changes the value of the
next shot. A bumper impact can score and cycle its offer. An
entry at the offered hologram instead starts a countdown.
After entry, flipper timing, target movement and time pressure
still share one table. Shot selection alternates between
keeping the ball in play, increasing the time remaining when
possible, and cutting down the current swarm.

## Replay and variation

The exact rebounds and number of targets present before expiry
depend on shot timing. Return to Pirate Frigate in a fresh Multi
Mission run to reproduce the start condition. The documented
successful branch requires a full clear. The inspected failed
attempt demonstrates the distinction between earning points and
satisfying that objective.

## Adjacent systems and history

The same table hosts several different hologram and ramp
challenges. The remaining artifact routes, Single Mission rewards
and later unlocks require their own analysis.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-895 | Time the live flipper at contact |
| System Behaviour | SYS-146, SYS-2418 | Resolve the free ball and activate the selected receiver challenge |
| Objective | OBJ-002, OBJ-461 | Accumulate points and separately clear a moving timed swarm |
| Time | TIM-003 | Move, collide and count down between player contacts |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `968` (`GAME-0001`–`GAME-0968`).
- Exact genome matches: none.
- Tied near matches: `GAME-0704` — Alien Crush (`4 / 11 = 0.363636`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Alien Crush (GAME-0704)](../a-f/alien-crush.md) | ACT-895, OBJ-002, SYS-146, TIM-003 | Both use timed flipper contacts, table rebounds and score. In Alien Crush, the main-table rollovers qualify a subsequent capture at the lock. On this Pirate Frigate attempt, the offer shown at the receiver decides which live challenge starts. Earning the artifact requires clearing the moving targets against their clock. | Near, `0.363636`. |

## Taxonomy impact

- Add `SYS-2418` and `OBJ-461`. Reuse four genes.
  See [Taxonomy Change 705](../../../research/taxonomy-changes/TAXONOMY_CHANGE_705.md).
- Receiver entry, scoring hits and the progression award are distinct.
- No supported combination subset.

## Negative results

- A flipper command without ball contact does not direct the ball.
- An ordinary bumper score does not by itself start or clear Parasite Purge.
- A partial sweep and ordinary score gains can coexist with timeout.
- The first attempt does not prove how later levels change their target mix.
- The code and full name of the retail release do not establish a recorded
  ROM checksum or direct independent hardware observation.

## Delta summary

Use a rolling ball to start the displayed timed challenge and
aim the live rebounds at moving targets. An incomplete attempt
can add points while leaving the artifact objective unfulfilled.

## New facts

- [Confirmed | Corroborated | High] Entry at the offered receiver
  begins its table challenge (MPP-003).
- [Confirmed | Corroborated | High] Time and targets constrain the
  artifact branch separately from normal points (MPP-004, MPP-005).

## New genes

- [Observation | Corroborated | High] `SYS-2418`, start the selected
  live table challenge by entering the receiver.
- [Observation | Corroborated | High] `OBJ-461`, clear the moving
  timed swarm to earn the mission's progression reward.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_705`
  adds two scoped distinctions and records four reuses.

## New questions

- What conditions change the target-arrival schedule between the
  three Parasite Purge levels, and which transitions survive a drain?
