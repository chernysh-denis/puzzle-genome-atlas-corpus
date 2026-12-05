---
game_id: GAME-0864
slug: star-wars-zero-company
game_title: "Star Wars Zero Company"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-014
    - ACT-019
    - ACT-1040
  system:
    - SYS-534
    - SYS-2263
    - SYS-2264
  constraint:
    - CON-011
  information:
    - INF-043
    - INF-749
  objective:
    - OBJ-423
  time: []
---

# Game: Star Wars Zero Company — operate the crane and recover squad initiative

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The named operators, crane, local cells and observed meter values are parameters.

## Analysis scope

- Version / ruleset: English North American digital PlayStation 5
  Standard Edition, UP0006-PPSA18054_00-BRUNOSTANDGAME00, released August
  27, 2026. This packet uses launch-day PS5 footage. Its exact build,
  difficulty and entitlement were not independently verified.
- Structured target: `PLAT-PLAYSTATION-5`. Single-player landing-pad
  tutorial in The Serolonis Job. Start in tactical view with Aurelio
  assigned to the crane and the console tile available for inspection.
- Primary decision loop: read INTERACTIONS, address the console for
  Aurelio and confirm the route. Observe the cargo move, the Striker
  arrival and the resulting change of roster and instructions. Read
  ADV, select Hawks's ordinary shot against that opponent and commit.
- Positive terminal: the recorded hit damages the attacker, brings
  ADV from 9 to 10 and offers Use Trick's Rocket Strike.
- Negative branch: a highlighted but unconfirmed path leaves the crane
  idle. The scripted loss of Aurelio does not end the mission.
- Excluded: later rocket attacks, mission settlement, other weapon
  classes, loadouts, bonds, regular permadeath rules, exact attack-roll
  formulas, later patches and other platforms.
- Direct-play status: no personal PS5 session. Background frame review
  of the launch-day PS5 run verified the console marker and confirmation,
  cargo movement, Striker entry, Aurelio's loss, the shot cost, the ADV
  change and Trick's offer. No audio was sampled. EA's published rules
  describe the two resources. A second video with unverified platform
  corroborates the sequence. Exact executable was not inspected.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| ZC-001 | The Standard Edition is a released single-player PS5 product. The attributed launch-day PS5 run shows the English landing-pad objectives and DualSense prompts. | Observation | Corroborated | High | P1, P2, W1 around 32:40–33:36. |
| ZC-002 | With Aurelio assigned, the cursor addresses the crane console. The selected route shows a three-AP move in W1. Confirming routes him to the console and starts the cargo movement. | Observation | Corroborated | High | W1 around 33:16–33:30, W2 first 25 seconds, R1. |
| ZC-003 | A Striker enters behind the operator after the cargo movement. The tutorial marks Aurelio dead and hands the response to the surviving squad instead of ending the mission. | Observation | Corroborated | High | W1 around 33:32–33:47, W2 about 00:25–00:36, R1. |
| ZC-004 | The available operators have visible separate AP. The shared ADV row is separate. Ordinary actions spend personal AP and the tutorial credits one Advantage when the squad damages an enemy. | Observation | Corroborated | High | P3, W1 about 33:47–34:06, including the ADVANTAGE card and one-AP FIRE BLASTER RIFLE. |
| ZC-005 | Hawks's damaging hit credits +1 Advantage in the current sequence, reaches ADV 10 from 9, leaves the target standing and changes the instruction to Trick's special action. | Observation | Direct | High | W1 about 34:05–34:12, HUD before selection and after impact. |
| ZC-006 | The local move preview draws a path and reachable boundary around the landing-pad obstacles. Selected destinations use traversable cells, and fixed walls or open wells are barriers. | Observation | Corroborated | High | W1 around 33:03–33:20, W2 at initial movement preview, P3. |

## Basic data

- Origin: Bit Reactor with Respawn Entertainment and Lucasfilm Games.
  Published by Electronic Arts on August 27, 2026.
- Platform and product: North American PlayStation Store English digital
  Standard Edition, UP0006-PPSA18054_00-BRUNOSTANDGAME00.
- Mechanical families: `FAM-009` for local tactical action and response,
  `FAM-017` for the ordered fixture objective and credited successor.
- P1: [PlayStation Store Standard Edition](https://store.playstation.com/en-us/product/UP0006-PPSA18054_00-BRUNOSTANDGAME00)
  identifies the product, platform, release and base edition.
- P2: [EA's release announcement](https://news.ea.com/press-releases/press-releases-details/2026/Star-Wars-Zero-Company-Now-Available-On-PC-PlayStation-5-and-XBOX-Series-Consoles/default.aspx)
  independently confirms the commercial launch.
- P3: [EA's turn-based tactics and combat basics](https://help.ea.com/hu/articles/star-wars/zero-company/turn-based-tactics-basics/)
  documents ordinary AP per operator, legal moves, cover and shared
  Advantage. The launch footage independently shows the tutorial rule.
- W1: [AntDaGamer's launch-day PS5 walkthrough](https://www.youtube.com/watch?v=PUoXDNMiuyU),
  August 27, 2026. See Head To The Landing Pad and the captured
  sequence from about 32:40 to 34:12. The channel discloses EA Creator
  Network access. The footage shows PS5 input prompts.
- W2: [PazarGamingGuides' crane walkthrough](https://www.youtube.com/watch?v=3B8Z57j6ZRg),
  August 27, 2026. Corroborates the fixture, death and response sequence.
  Platform is unverified and does not establish PS5 input or build.
- R1: [All Things How's walkthrough of the crane](https://allthings.how/star-wars-zero-company-how-to-operate-the-crane-with-aurelio/)
  describes the designated character, shifted container and tutorial
  handoff. Its examples are taken from W2.

## Mechanical decomposition

### State and objects

The active scene has selected operator, other controllable operators,
displayed health and AP for each portrait, a movement surface with
static deck boundaries and usable tiles, ordinary attacks, authored
objective and console state, and squad Advantage. The recipient of the
fixture command is assigned in the objective. The script inserts a hostile
after crane feedback and changes one squad slot to the defeated state.

### Actions and controls

A player can move the cursor across the tactical surface to inspect an
available destination and the local path. The console interaction selects
Aurelio and uses the PlayStation confirmation prompt to commit the move
and fixture operation together. The visible cost in the recorded preview
is three AP. On return with Hawks selected, choose FIRE BLASTER RIFLE
against the Striker. W1 records a one-AP cost for this shot.

### Rules, constraints and timing

Movement uses legal traversable destinations and the console is an
eligible authored goal for the named unit. The crane changes cargo state.
The opponent entry and loss occur as part of that scripted handoff, with
no observed separate End Turn. Personal AP exists within the squad phase
and can be spent by the selected operator. Advantage accumulates separately
for the squad on a damaging action. The scoped shot leaves the target
present with less health. The next instruction names a special action
powered by Advantage. The packet ends before that next action is used.

### Information and objectives

The destination marker and confirmation prompt distinguish a selectable
console from a committed route. The objective names the required operator.
The roster and ADV row separately explain what actions remain. A defeat
banner establishes that Aurelio is no longer available. The change of
instruction from the crane to Hawks's response and Trick's next action
provides explicit objective credit. It is independent of full mission
clearance.

## Reproducible transitions

| Before | Action or read | Result and basis | Claim |
| --- | --- | --- | --- |
| The tutorial objective names Aurelio and highlights the crane | Put the cursor on the eligible console and inspect the approach | INTERACTIONS explains select and confirm. In W1 near 33:16 the MOVE preview shows AP3 beside OPERATE CRANE. A preview alone leaves the current objective pending. | ZC-001, ZC-002, ZC-006 |
| A console move is selected with Aurelio | Confirm with the control prompt | Aurelio reaches the console and the crane visibly shifts the cargo in W1 around 33:25–33:30. No separate post-arrival action is selected. | ZC-002 |
| Aurelio is at the console after the cargo moves | Observe the authored opposition response | The Striker enters behind him and the capture shows AURELIO HAS DIED around 33:37. The response objective appears and the squad remains playable. | ZC-003 |
| Hawks is selected with ADV 9 and the opponent still active | Read the ADVANTAGE tutorial and select FIRE BLASTER RIFLE | W1 shows AP1 to confirm. The tutorial specifies one shared Advantage for damaging an enemy. The text and HUD distinguish the resources. | ZC-004 |
| The ordinary shot is still a preview | Confirm the shot and inspect the result | Around 34:10 the target is still standing after taking damage and ADV reaches 10. The instruction changes to Use Trick's Rocket Strike; Trick is selected with the same ADV value. | ZC-005 |

## Strategic and experiential structure

This tutorial frames a clear action cost and immediate competing
consequence. An assigned operator's environmental action does not
guarantee a stable position or mission completion. Losing that one
operator changes choices without removing the rest of the squad. The
response turns a personal action into a resource a different operator can
spend in the next tactical decision.

## Replay and variation

Reach the landing pad in the released PS5 Standard Edition. Compare
the highlighted console before confirmation with the state after cargo
movement. Record the assigned slot, any persistent deployment restrictions
and remaining AP. Note the actor loss and check whether the next objective
and attacker are present before the response. Compare the pre-shot ADV
and the display after damage before using Trick's next action. No general
claim is made about misses in this tutorial, whether a different operator
can bypass the scripted route, or the normal AI's target formula.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-014`, `ACT-019`, `ACT-1040` | Tactical destination, available actor and attack, compound console move. |
| System Behaviour | `SYS-534`, `SYS-2263`, `SYS-2264` | Individual AP, authored opposition and roster loss, shared hit credit. |
| Constraint | `CON-011` | Available cells, well and deck boundaries. |
| Information | `INF-043`, `INF-749` | Available destinations, portrait AP and shared ADV. |
| Objective | `OBJ-423` | Assigned fixture, surviving shooter's credited response, next instruction. |
| Time | None | The sampled opposition event is authored; it does not require a generic end-phase rule. |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `863` (`GAME-0001`–`GAME-0863`).
- Exact genome matches: none.
- Tied near matches: `GAME-0745` — SteamWorld Heist II (`4 / 18 = 0.222222`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0745` — SteamWorld Heist II | `ACT-014`, `ACT-019`, `INF-043`, `SYS-534` | Both show reachable tactical positions and require spending individual action authority when targeting a shot. SteamWorld Heist II lets a player aim a ceiling ricochet before progressing to Wesley. Zero Company's assigned console command triggers a scripted roster loss, then credits Hawks's hit to a reserve used by the remaining squad. | Near, `0.222222` |

## Taxonomy impact

Reuse movement, target selection, static barriers, movement information
and personal AP. Isolate the compound fixture command, authored attack and
loss, damage credit to a shared reserve, its independent display, and the
objective handoff. See [Taxonomy Change 603](../../../research/taxonomy-changes/TAXONOMY_CHANGE_603.md).

## Adjacent systems and history

The campaign permits ordinary enemy phases, Overwatch, other abilities
and an optional permadeath policy. Those features are not needed to
establish the tutorial transition. The next rocket is a different attack
and later mission or campaign outcomes remain outside this unit.

## Delta summary

A required tactical move can activate its fixture on arrival and trigger
a scripted local loss while the mission continues. A survivor's ordinary
hit advances the objective and gives the next selected unit access to
the same shared reserve.

## New facts

- ZC-002: the selected crane move includes its activation once confirmed.
- ZC-003: crate movement triggers an authored hostile entry and roster loss.
- ZC-005: damage raises the shared resource and advances the tutorial.

## New genes

- `ACT-1040`, `INF-749`, `OBJ-423`, `SYS-2263` and `SYS-2264`.

## New combinations

- None. No verified combination was a proper subset of the signature.

## Taxonomy changes

- Five new rules and five reuses. Existing signatures and definitions remain intact.

## Negative results

- No personal PS5 session, verified capture build or confirmed difficulty.
- No general permadeath or ordinary enemy-phase claim from the crane event.
- No claim that the next Rocket Strike or whole mission was completed at the
  terminal boundary.

## Follow-up

On an identified PS5 build, record which appearances of the console marker
can be confirmed and how the preview changes with selection. Capture the
same ADV meter around Hawks's response and the offered cost for Trick's
special before moving on.
