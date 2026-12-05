---
game_id: GAME-0857
slug: hired-guns
game_title: "Hired Guns"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-008
  system:
    - SYS-2249
  constraint: []
  information:
    - INF-179
    - INF-746
  objective:
    - OBJ-022
  time: []
---

# Game: Hired Guns — evacuate the squad from Abandoned Depot

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The depot, roster, four-pane layout and coloured threshold are
parameters of the witnessed route.

## Analysis scope

- Version / ruleset: English 1993 retail floppy edition for Amiga,
  developed by DMA Design and published by Psygnosis. The museum
  accession establishes the edition. Physical hardware, exact
  installed revision and disk hash in the recordings are unknown.
- Structured target: `PLAT-AMIGA`, full campaign, Log Entry 7,
  Abandoned Depot. Solo control of CIM, CIM-Lite, Bonden and
  Kiurcher, all four alive. The unit starts in the exit corridor
  with the threshold available.
- Primary decision loop: inspect the first-person view of each
  body, use that pane's local movement inputs to route it to the
  marked exit, then address a remaining body. An EXIT sign seen
  inside an active pane identifies the approach. A replaced pane
  marks the individual exit as credited.
- Positive terminal: three credited exits leave the last actor
  able to navigate and inspect their Store. After the last actor
  reaches the threshold, the map returns and labels the depot
  AREA COMPROMISED. Stop before selecting another area.
- Excluded: opening the exit, optional Auto-leader movement,
  F1–F4 return execution, death or a depleted roster, training,
  multiplayer, other maps, equipment effects, challenge rules,
  exact timing and ports or unreleased Amiga editions.
- Direct-play status: no personal Amiga or emulator session.
  Psygnosis's manuals document controls and map state. Two
  recordings by the same player and a separately attributed
  Amiga still gallery were examined in the background without
  audio. The two recordings are not independent witnesses.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| HG-001 | The English 1993 retail Amiga floppy edition and full campaign are attested. The traces identify Abandoned Depot as Log Entry 7 with a four-person roster. | Observation | Corroborated | High | P1, P2, W1 description, W2 11:32. |
| HG-002 | The solo mouse addresses each actor in its own live first-person pane. A movement hot zone steps one tile relative to that actor; a separate rotation zone turns in place. | Observation | Corroborated | High | P2, S1, W1 05:43–05:53. |
| HG-003 | The EXIT placard and coloured layer can be visible in a live pane before any credit in that pane. On credit it becomes a dedicated EXIT card showing an actor-slot F-key for return. | Observation | Corroborated | High | W1 04:14–04:19 and 05:30–05:53, S2. |
| HG-004 | With the other three panes credited, the remaining actor can still inspect Store and move in the depot. The campaign map has not taken over. | Observation | Direct | High | W1 05:50–05:53, W2 11:05–11:20. |
| HG-005 | The last approach is followed by a return to the campaign map with AREA COMPROMISED at Abandoned Depot. The capture is degraded at the last crossing. The all-present crew exit rule is corroborated by the partial state and independent play account. | Observation | Corroborated | High | W2 11:20–11:32, P3 campaign map, S2, S3. |

## Basic data

- Origin: DMA Design, Psygnosis, 1993.
- Platform and form: English released Amiga retail floppy game.
- Family: FAM-015. Address and route separate bodies through
  the same spatial target while monitoring their individual progress.
- P1: [Centre for Computing History retail accession](https://www.computinghistory.org.uk/det/10885/Hired%20Guns/)
  and [Amiga box and disk scans](https://www.oldgames.sk/en/collection/vejce/705).
- P2: [Psygnosis character-control booklet](https://www.mocagh.org/miscgame/hiredguns-rules.pdf),
  single-player mouse guide, character view, Store and Amiga
  control section. The archived booklet covers Amiga and PC.
- P3: [Psygnosis game manual](https://www.mocagh.org/miscgame/hiredguns-manual.pdf#page=8),
  roster and campaign map, including active and compromised areas.
- W1: JIMBATRON, [Abandoned Depot, Log Entry 7](https://www.youtube.com/watch?v=GOXl6eMc-NY&t=310s).
  The description identifies the squad. The partial exit sequence
  shows the meaning of each dark EXIT panel before the clip ends.
- W2: JIMBATRON for World of Longplays,
  [Amiga longplay](https://www.youtube.com/watch?v=Gr0tczfK4-A&t=660s).
  Read the remaining live pane and then the first full campaign map.
- S1: [Amiga Power, October 1993 review](https://worldofstuart.excellentcontent.com/ap27th/Amiga%20Power%20Issue%2030%20%28Oct%201993%29.pdf#page=44).
  Contemporary firsthand account of step movement and separate actors.
- S2: Jan Borsodi, [independent Amiga still series](https://www.mobygames.com/game/6742/hired-guns/screenshots/),
  including the first character at the exit, approach to the light
  and a subsequent log.
- S3: [CRPG Addict play account](https://crpgaddict.blogspot.com/2025/04/brief-hired-guns-1993.html).
  Corroborates the all-characters exit rule. The account includes
  more than one platform. Amiga presentation is read from W1, W2
  and S2.

## Mechanical decomposition

### State and objects

Four authored characters have separate positions and headings
in a shared tiled depot. The one mouse can address each active
pane. A live character's local view shows the surrounding
corridors. The status of the extraction is per actor. At three
credited exits, one character still has local controls and
the character's Store tab remains usable.

### Actions and controls

Use directional hot zones on the character pane to step
relative to that character's heading. Separate hot zones turn
the character through 90 degrees on the same square. Approach
the fixed extraction strip with each remaining character.
Where a pane becomes an EXIT panel, read the displayed F-key
as a return prompt. Return itself is outside the executed trace.

### Rules, constraints and timing

Individual entries remove bodies from ordinary corridor
control without settling the location. The observed four-person
roster requires the fourth exit even after the first three
have been credited. The final approach leads to the campaign
map and committed area state. No timing cutoff is established
for this extraction or assumed from the game's real-time combat.

### Information and objectives

A live pane shows floor, nearby walls, signs and the luminous
threshold from that actor's position. The same pane can
become an EXIT card with the return key assigned to its slot.
A sign in the corridor is neither that card nor mission
completion. The settled map identifies Abandoned Depot as
AREA COMPROMISED after the last live actor approaches the exit.

## Reproducible transitions

| Before | Action or read | Observed result | Claim |
| --- | --- | --- | --- |
| Several actors active at W1 04:14–04:19 | Follow the top-right pane by the EXIT placard and coloured strip | The pane still shows its position in the corridor. | HG-002, HG-003 |
| Squad converging, W1 05:43–05:47 | Address the approaching panes at the threshold | Two panes now show EXIT cards. The others still show first-person views. | HG-003 |
| Two credited exits around W1 05:47 | Continue one approaching character toward the strip | By W1 05:50, the three credited panes show F3, F2 and F4 respectively. The top-left pane remains live. | HG-003, HG-004 |
| Three credited, one still active in W2 11:05 | Open the remaining actor's Store, then return to movement | The depot remains playable for that actor. There is still no map return. | HG-004 |
| One actor remains, W2 around 11:20 | Follow its approach into the threshold | The next stable map at 11:32 shows AREA COMPROMISED for Abandoned Depot. The crossing moment is partially obscured by recording artefacts. | HG-005 |

## Strategic and experiential structure

Choose a pane using its own geometry, not a shared view of
the squad. Once a body is credited its position view stops
being the route you need to manage. The remaining view and
three credited panels direct attention to the last route.
Getting the first body to safety gives visible progress
without settling the location.

## Replay and variation

Use the English Amiga Full Campaign with four living crew
members. In Abandoned Depot bring three to the marked strip
one at a time, distinguishing the sign from the full EXIT
card. While three are credited, confirm that the fourth can
still access Store or take another step. Bring the fourth
through and check the campaign map. Repeat in any other
arrival order only as a follow-up. The recorded run does not
execute F-key return or test a reduced crew.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008` | Step the addressed character relative to its own heading using the local pane. |
| System Behaviour | `SYS-2249` | Stage bodies out individually, leaving the depot live while any required actor remains. |
| Constraint | None | The full-roster terminal condition is carried by OBJ-022. |
| Information | `INF-179`, `INF-746` | Separate local geometry from the per-pane credited exit and its return cue. |
| Objective | `OBJ-022` | Evacuate all four required actors to the marked fixed threshold. |
| Time | None | No observed timing-dependent transition in the chosen exit sequence. |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `856` (`GAME-0001`–`GAME-0856`).
- Exact genome matches: none.
- Tied near matches: `GAME-0742` — Guardian Heroes (`2 / 9 = 0.222222`); `GAME-0743` — Still Wakes the Deep (`2 / 9 = 0.222222`); `GAME-0757` — Mina the Hollower (`2 / 9 = 0.222222`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0742` — Guardian Heroes | `ACT-008`, `INF-179` | Han reads opponents across three depth lanes and can change lanes before the party's story departure. No independent slot credit is required. | Near, `0.222222` |
| `GAME-0743` — Still Wakes the Deep | `ACT-008`, `INF-179` | Caz responds to a grip prompt and regains footing on the same beam. His landing is a single-body traversal result. | Near, `0.222222` |
| `GAME-0757` — Mina the Hollower | `ACT-008`, `INF-179` | Burrowing changes Mina's collision with the intact fence and ends in a normal landing, with no parallel actor states. | Near, `0.222222` |

## Taxonomy impact

Reuse local movement, local spatial information and the
full-roster exit objective. Add separate per-body exit
settlement and its per-pane status display. See
[Taxonomy Change 597](../../../research/taxonomy-changes/TAXONOMY_CHANGE_597.md).

## Adjacent systems and history

The original booklet documents temporary Auto-leader groups,
combat, the scanner and equipment. No combination of Auto-leader
settings is needed to state the observed individual credits.
The analysis ends at the returned map before choosing the next
destination.

## Delta summary

One character crosses while the other characters can still act.
Their individual EXIT cards document progress toward a shared
terminal condition. The campaign map reappears after the last
actor reaches the threshold.

## New facts

- Looking at an EXIT sign from a corridor is not credited exit.
- Three exit cards coexist with the remaining actor's usable Store.
- The returned map marks the location AREA COMPROMISED.

## New genes

- `SYS-2249` and `INF-746`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Two additions and three reuses. Earlier signatures remain unchanged.

## Negative results

- No native run, disk hash or hardware identity.
- No evidence that only one actor can be directly controlled under a persistent selection.
- No executed return or death scenario in the admitted extraction.

## Follow-up

Repeat with a captured Amiga input trace and test the displayed
return command before the fourth exit. Delimit reduced-roster
rules separately.
