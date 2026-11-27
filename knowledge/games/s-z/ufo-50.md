---
game_id: GAME-0748
slug: ufo-50
game_title: "UFO 50"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
  system:
    - SYS-036
    - SYS-911
    - SYS-2056
  constraint: []
  information:
    - INF-003
  objective: []
  time:
    - TIM-003
---

# Game: UFO 50 — Barbuta's first pressure plate and the right-hand room

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The opening plate, stone ceiling, egg display and room boundary are
local instance parameters. This record describes one packet from one game
in the collection.

## Analysis scope

- Version / ruleset: English commercial Windows Steam release of UFO 50,
  app 1147860, released on 18 September 2024. Use the release-era single-player
  opening of Barbuta, catalogue entry 01. The sources predate the Switch
  edition and show the named packet in the Windows release window. Exact
  capture builds and controller mappings are unverified.
- Structured analysis target: `PLAT-WINDOWS-PC` and the Barbuta opening
  in `knowledge/platforms/games.json`.
- Primary decision loop: see the low dais and the slightly different floor
  tile. Decide whether to walk across or jump over it. A grounded approach
  can drop the ceiling segment and spend a life. The clean jump leaves the
  ceiling in place and lets the knight continue right.
- Entry and exit: begin at the first controllable spawn beneath the blue
  arch with six egg icons. End at the first playable entrance to the room
  immediately right, with the same egg count on the successful trace.
  Include the alternative plate contact, lethal fall and local replacement
  egg in the starting chamber.
- Included: direct walking and jumping, the floor plate and overhead fall,
  visible egg-stock loss and emergence of a replacement knight, and the
  right-hand screen transition in the same run.
- Excluded: the later ladders, attacks and spike fields, optional pickups
  and inventory effects, later room or run resets, life refills and
  extinction of the full stock, catalogue completion, terminal codes,
  Switch and the other 49 standard catalogue entries.
- Potential scoped modules: the left room's ladders, the inventory-locked
  routes and the final award need their own evidence.
- Direct-play status: no personal Steam launch, purchase or execution.
  Attributed release-era captures were reviewed as silent background frames.
  The camera captures settled in-game states rather than physical inputs.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| UFO-001 | Mossmouth released the commercial Steam collection on 18 September 2024. Its Windows requirements and English interface are listed. Barbuta is item 01 in the captured catalogue. The visible 1982 date refers to the collection's fiction. | Confirmed | Corroborated | High | P1; P2; W1 42:07–42:42; W3 1:20–1:40 |
| UFO-002 | The opening spawn occupies the low stone dais under a blue arch. The two traces show a slightly distinct tile just to its right and an untimed interface with six egg symbols at entry. The player can approach either side under live control. | Observation | Corroborated | High | W1 42:22–42:38; W2 0:00–0:03; W3 1:38–1:48 |
| UFO-003 | Ground contact at the plate is followed by the overhead stones descending, the disappearance of the knight and loss of one egg symbol. On the clean jump across the tile, the overhead segment stays put. | Observation | Corroborated | High | W1 42:37–42:40; W2 0:00.7–0:02.7; W4 |
| UFO-004 | After the lethal branch the remaining symbols persist at five. An egg appears on the starting dais, breaks and reveals the controllable knight. The dropped stones remain down through that return. Exact return delay and any hatch input are unverified. | Observation | Corroborated | High | W1 42:38.6–42:43; W5 |
| UFO-005 | On the clean branch the knight lands beyond the plate, drops to the lower continuation and takes the right edge into the neighbouring room. The same six symbols remain after the screen change. This is travel within the attempt, with no independent clear award. | Observation | Direct | High | W2 0:01–0:07; W6 corroborates the route instruction |
| UFO-006 | The tile's appearance can be seen before action, but the link between that tile and the lethal ceiling is not explained by an interface cue in the opening. The consequence gives the player evidence that distinguishes the tile from ordinary floor. | Observation | Corroborated | High | W1 42:22–42:43; W4; W6 |

## Basic data

- Release / origin: UFO 50 by Mossmouth, 18 September 2024 on Windows Steam.
  Barbuta is the selected first entry. Its 1982 framing is fictional,
  with no separate historical release implied.
- Mechanical families: FAM-002 for the authored trap relation learned from
  partial cues and consequences, FAM-010 for live approach and contact timing.
- Publisher and platform material reviewed 2026-11-27:
  - **P1:** [Mossmouth's Windows Steam product listing](https://store.steampowered.com/app/1147860/UFO_50/).
    Supplies product identity, publisher, release date, interface language,
    Windows requirements and the collection boundary.
  - **P2:** [Mossmouth's official UFO 50 overview](https://50games.fun/).
    Separates the September 2024 Steam release from the August 2025 Switch
    release and contextualizes the fictional catalogue chronology.
- Attributed witnesses:
  - **W1:** [Gravier Era Live, game selection and Barbuta opening](https://www.youtube.com/watch?v=2b-IrgJQNUE&t=2542s).
    Stream dated 28 November 2024. Advance to 42:37–42:43 for the
    clean-looking floor, falling ceiling, one-life cost and egg return.
    The commentary language differs from the English game display.
  - **W2:** [sylvie, Barbuta speedrun](https://www.youtube.com/watch?v=EMQbrX-Cl6Y).
    This recording starts with the rightward jump. At 0:01–0:03 the
    knight clears the plate, then crosses the boundary by about 0:06
    with all six eggs still shown. Later speedrun choices are excluded.
  - **W3:** [Vinesauce: The Full Sauce, launch-day opening](https://www.youtube.com/watch?v=WPhVtvr8zqM&t=94s).
    Stream dated 18 September 2024. Shows the catalogue selection,
    six eggs and the distinct left-hand room. It witnesses starting
    state and fixed-screen travel, with its route outside the right branch.
  - **W4:** [Lizstar, Barbuta firsthand retrospective](https://lizstar64.github.io/reviews/2024/10/03/UFO50-1.html).
    Describes stepping on the start-room switch and dying under the fall.
  - **W5:** [Tatra, firsthand Steam control and life guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3350227767).
    Describes the jump control and tapping a control to hatch from the
    replacement egg. The recording does not establish the exact input.
  - **W6:** [Release-week owners' plate-bypass exchange](https://steamcommunity.com/app/1147860/discussions/0/4852154959746326166/?ctp=4).
    A reply recommends jumping over the specific trigger block and the
    original player acknowledges the solution. The frame sequence in W2
    supplies the observed room arrival.
- Claim IDs: UFO-001 to UFO-006.

## Mechanical decomposition

### Action Genes

- ACT-008: steer the knight locally on the dais. For the right branch,
  jump before the tile and continue right after landing (UFO-002, UFO-005).

### System Behaviour Genes

- SYS-036: the jump and drop carry the knight through space over time and
  return it to supported stone. Exact velocity and input windows are not
  measured (UFO-002, UFO-005).
- SYS-2056: a grounded hit on the plate releases a dormant overhead mass
  into the same route. Passing above the plate without contacting it
  leaves the mass in the ceiling (UFO-003).
- SYS-911: the lethal fall removes the body, consumes one of the six visible
  life marks and brings back the knight via a local replacement egg while
  five remain (UFO-003, UFO-004).

### Constraint Genes

No distinct constraint admitted. The successful and failed traces show contact,
clearance and one stock debit. Exhaustion of the stock and a complete run reset
are beyond this packet.

### Information Genes

- INF-003: the tile and ceiling are visible as terrain, while their operative
  link is concealed before the player triggers the plate or learns it from
  evidence. The recorded fall discloses that already-authored relation
  (UFO-002, UFO-003, UFO-006).

### Objective Genes

No independent objective gene admitted. The right-hand arrival is the
analysis endpoint of this room sample. The game awards no local clear or
separate result there (UFO-005).

### Time Genes

- TIM-003: the knight and the falling mass change position in real time.
  Placement of the jump relative to the plate controls the ongoing approach.
  There is no evidenced countdown for leaving this room (UFO-002, UFO-003,
  UFO-005).

## Reproducible transitions

| Before | Action | Local resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| The knight starts on the dais with six visible egg icons | Move right and make ground contact with the plate | The overhead stones drop into the approach and the knight disappears | The plate releases the hazard before any egg-stock consequence | UFO-002, UFO-003 |
| The knight is gone and the ceiling segment is down | Allow the witnessed return sequence | One life mark is gone and the local egg hatches into the knight | The attempt survives the loss of its current body | UFO-004 |
| In a fresh opening the tile is still untouched | Jump over the tile and land on stone beyond it | The overhead segment remains in the ceiling and all six egg marks persist | Crossing the tile's horizontal position in the air bypasses its trigger | UFO-003, UFO-005 |
| The knight is safely right of the tile | Continue right after the short drop beyond the dais | The next fixed room loads with the same six egg marks | Passing through the edge continues the run without a local clear award | UFO-005 |

## Strategic and experiential structure

A small difference in a floor tile distinguishes ordinary walking from a
life debit. A player who reads the consequence can choose a jump on a fresh
attempt. The jump changes which surface the knight touches, preserving both
the ceiling state and the reserve. The small cost of a trial is visible in
the same interface before the attempt continues.

## Replay and variation

The death and clean traces use the same starting layout. Their outcome
differs at ground contact with the tile. The independent launch-day
leftward route demonstrates that the right branch is optional within
Barbuta. The exact tile geometry and any later re-arming rule are untested.

## Adjacent systems and history

[Vagrant Story](vagrant-story.md) also conceals a floor interaction until the
player discovers it, but its Wine Cellar panel repertoire and detection
mechanisms are outside this packet. [Battletoads](../a-f/battletoads.md)
similarly spends a life and replaces the controlled body, with different
damage, enemy and stage logic. The recurring distinction here is floor
contact releasing an initially inert moving obstruction.

## Normalised genome

- Action: ACT-008.
- System Behaviour: SYS-036, SYS-911, SYS-2056.
- Constraint: none admitted.
- Information: INF-003.
- Objective: none admitted.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `747` (`GAME-0001`–`GAME-0747`).
- Exact genome matches: none.
- Tied near matches: `GAME-0391` — Uncharted 2: Among Thieves (`3 / 8 = 0.375000`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Uncharted 2: Among Thieves (GAME-0391)](uncharted-2-among-thieves.md) | ACT-008, SYS-036, TIM-003 | Both use direct live movement and body dynamics to escape falling geometry. Barbuta's approach can leave the ceiling seated and spends one egg on the witnessed lethal branch. Drake escapes supports that fail in an authored sequence and must attain a stable exit. | Near, `0.375000`. |

## Taxonomy impact

A ground-triggered release of an initially fixed overhead hazard is a separate
system from jump dynamics, inaccessible trigger information and the loss
and replacement of a body. See [Taxonomy Change 492](../../../research/taxonomy-changes/TAXONOMY_CHANGE_492.md).

## Negative results

- The successful trajectory avoids plate contact. It supplies no advance
  disarm, overhead attack or pressure plate toggle.
- The observed egg return leaves the fallen segment in place. This does
  not establish persistence after leaving and re-entering the room.
- A normal rightward room transition is not a completion mark for Barbuta
  or for the collection.

## Delta summary

Add the release-era Windows Barbuta opening of UFO 50 with a recorded
grounded loss branch and an independent clean crossing trace.

## New facts

- Stepping on the plate and jumping over its horizontal position have
  distinct effects on the dormant ceiling.
- One witnessed death consumes one egg mark and replaces the knight
  in the same room with the stones still down.

## New genes

SYS-2056.

## New combinations

None. No existing verified combination is a proper subset of the six admitted genes.

## Taxonomy changes

Admit SYS-2056 for a grounded plate releasing an overhead hazard, with
the scope ending before unrelated traversals and catalogue progression.

## Next recommended game

Continue Selection 066 with Panel de Pon on Super Famicom.

## Why this game

The first chamber pairs a short, repeatable trap consequence with a
safe route that preserves lives, making the causal boundary visible in
the same starting layout.

## Review status

Reviewed 2026-11-27. Targeted the English 2024 commercial Windows release
using the two publisher sources and attributed witnesses. Build, physical
input timing and later trap persistence remain unverified.
