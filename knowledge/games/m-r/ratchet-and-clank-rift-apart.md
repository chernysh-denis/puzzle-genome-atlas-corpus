---
game_id: GAME-0739
slug: ratchet-and-clank-rift-apart
game_title: "Ratchet & Clank: Rift Apart"
analysis_status: reviewed
reviewed: 2026-11-26
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-952
  system:
    - SYS-1363
    - SYS-2051
  constraint:
    - CON-908
  information:
    - INF-043
  objective:
    - OBJ-026
  time:
    - TIM-003
---

# Game: Ratchet & Clank: Rift Apart — Megalopolis crane crossing

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
This scope reconstructs the three mandatory destination-rift transfers
between the train-side platform and station interior in Megalopolis.

## Analysis scope

- Version / ruleset: English commercial PlayStation 5 Standard Edition,
  released 2021 by Sony Interactive Entertainment, Insomniac Games.
  Ordinary campaign, standard controller labels. Exact patch, settings
  and installed build are unverified.
- Structured analysis target: `PLAT-PLAYSTATION-5`, exact product link in
  `knowledge/platforms/games.json`.
- Primary decision loop: face the next destination, read whether its
  rift is accessible, wait or align on the current support, then commit
  the transfer when the marker turns gold. Settle on the cargo and
  repeat. Finish on solid ground inside the station.
- Entry and exit: start with control on the train-side exterior
  platform under the first crane after leaving the train. End with
  ordinary control on the interior floor after the third required
  transfer. Identifying the side rift does not imply taking it.
- Included: ordinary local positioning, suspended cargo motion and
  support, visible rift access, the three ordered transfers and the
  moving obstruction at the final destination.
- Excluded: previous train and combat, the earlier broken-bridge
  tutorial, optional Raritanium detours, subsequent taxi and combat,
  rewards, failure recovery, other releases and numeric timing or
  geometry thresholds.
- Potential scoped modules: earlier tutorial, optional right or side
  ledge and later combat-targeted relocation require separate review.
- Direct-play status: no personal PS5 or emulator session. The two
  attributed traces were inspected as still frames in the background
  with no audio. The release identity and control are corroborated
  independently. Capture patch, exact timing and unobserved failed
  button presses remain unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| RA-001 | The PS5 commercial edition supports Rift Tether as a player-controlled means of relocation. | Observation | Corroborated | High | P1, P2 |
| RA-002 | The first suspended container moves without a player crane command. Its rift changes from cool blue when unavailable to gold when accessible. Approach and face the marker from the exterior platform. | Observation | Corroborated | High | W1 00:04–00:12, W2 16:14–16:19, S1 |
| RA-003 | L1 is the documented Rift Tether command. An available first marker can be addressed from the platform, and the transfer settles on top of the moving cargo. | Observation | Corroborated | High | S1, S2, W1 00:10–00:14, W2 16:18–16:21 |
| RA-004 | The first cargo carries the supported character toward the second, which can be selected once its marker turns gold. The first ride does not itself settle the second crossing. | Observation | Corroborated | High | W1 00:13–00:20, W2 16:20–16:31, S1 |
| RA-005 | The final station rift becomes accessible when the vertical obstacle exposes it. Its gold cue precedes a separate command from the second container. | Observation | Corroborated | High | W1 00:19–00:23, W2 16:30–16:35, S1 |
| RA-006 | The third accepted transfer settles Ratchet on the station's interior floor and restores usual steering. | Observation | Corroborated | High | W1 00:23–00:25, W2 16:35–16:37, S1, S2 |

## Basic data

- Release / origin: Insomniac Games, Sony Interactive Entertainment.
  The scope is English commercial PS5 Standard Edition.
- Mechanical families: FAM-007 for moving support and spatial
  reach, and FAM-017 for the ordered dependency on landing and
  accessing the next rift.
- Primary sources checked 2026-11-26:
  - **P1:** [PlayStation commercial product page](https://www.playstation.com/en-us/games/ratchet-and-clank-rift-apart/).
    Identifies the release and platform.
  - **P2:** [Insomniac developer coverage of weapons and traversal](https://blog.playstation.com/2021/05/18/welcome-to-zurkon-jr-s-almost-launch-party-for-ratchet--clank-rift-apart/).
    Officially distinguishes rift relocation from evasive dashing.
- Attributed gameplay traces:
  - **W1:** [Guides Gamepressure, crane puzzle, June 2021](https://www.youtube.com/watch?v=7Zw6ELB7dU8).
    Shows first acceptance, moving support, second transfer and the
    uncovered door. Its upload description says R1 while both written
    walkthroughs specify L1. The route observations use the visible
    video state, not that conflicting description label.
  - **W2:** [YTSunny PS5 launch walkthrough, 16:08–16:39](https://www.youtube.com/watch?v=jGOaC3B6HC0&t=968s).
    Shows the ordinary approach through the three landings and walking
    inside the station, without the optional detour.
- Written walkthroughs:
  - **S1:** [Gamepressure, Pursue Dr. Nefarious](https://www.gamepressure.com/ratchet-clank-rift-apart/pursue-dr-nefarious/zae88e).
    Gives L1 and independently describes the waiting conditions.
  - **S2:** [GameFAQs, Corson V — Megalopolis](https://gamefaqs.gamespot.com/ps5/292801-ratchet-and-clank-rift-apart/faqs/79320/corson-v-megalopolis).
    Specifies L1 at the earlier tutorial and confirms the crane route.
- Claim IDs: RA-001 to RA-006.

## Mechanical decomposition

### Action Genes

- ACT-008: position and steer Ratchet locally on the exterior and on
  supported surfaces (RA-002, RA-004, RA-006).
- New ACT-952: address a current eligible rift with the remote transfer
  command while supported away from it (RA-002 to RA-005).

### System Behaviour Genes

- SYS-1363: the moving first container carries the supported Ratchet
  along the crane path (RA-002, RA-004).
- New SYS-2051: rift transfer settles Ratchet on the destination's
  authored support. The transfer and the support's continued motion
  are distinguishable (RA-003 to RA-006).

### Constraint Genes

- New CON-908: the addressed rift must be locally accessible.
  The crane position and later obstruction affect access without
  creating a new destination (RA-002, RA-004, RA-005).

### Information Genes

- INF-043: the visible destination cue distinguishes an accessible
  gold rift from an unavailable blue state in the current view
  (RA-002, RA-004, RA-005).

### Objective Genes

- OBJ-026: reach the station interior by completing the short
  connected route (RA-006). No separate score or prize is evidenced
  at this scope boundary.

### Time Genes

- TIM-003: the position of the cargo or the obstruction changes in
  live time while local positioning and the transfer input are
  available (RA-002, RA-004, RA-005).

## Reproducible transitions

| Before | Action | Deterministic resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| On the station exterior with first cargo still distant | Face the container and wait or approach | The cargo advances and the first marker can turn gold | Position and time change eligibility before any transfer | RA-002 |
| First marker is gold | Use Rift Tether | Settle on top of the moving first container | The action begins at a distance and arrives on its marked support | RA-003 |
| On moving cargo with the second rift unavailable | Remain supported and face the next cargo | The first carrier changes departure position and the next rift can turn gold | Riding and commanding the next transfer are separate | RA-004 |
| Second marker is gold | Use Rift Tether again | Settle on the second container | The intermediate support is now the next origin | RA-004 |
| On second cargo with the final marker obscured | Wait until the obstacle exposes the marker | The final marker becomes gold when accessible | Obscuration can close the next command window from the same support | RA-005 |
| Final marker is gold | Use Rift Tether | Stand inside the station and regain ordinary control | The interior arrival, rather than sight of the doorway, settles the route | RA-006 |

## Strategic and experiential structure

The player reads current rift access while standing on a stable surface or
a moving container. It is useful to keep the next candidate in view and
commit during its reachable phase. The checkpoint of interest is the
inside landing. The optional viewpoint and detour are not part of
completion (RA-002, RA-004 to RA-006).

## Replay and variation

- The two traces use the same three required targets and settle on the
  same supports. Their waiting intervals and camera directions differ.
- No procedural choice, universal range, minimum press duration,
  exact reset location or one-cycle time requirement is admitted.
- Claim IDs: RA-002 to RA-006.

## Adjacent systems and history

The borrowed controller label also appears in other traversal contexts.
The crane crossing has a transfer to a remote marker and its attached
landing. Earlier ordinary grabs, configurable controller mappings and
combat use remain separate scopes.

## Normalised genome

- Action: ACT-008, ACT-952.
- System Behaviour: SYS-1363, SYS-2051.
- Constraint: CON-908.
- Information: INF-043.
- Objective: OBJ-026.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `738` (`GAME-0001`–`GAME-0738`).
- Exact genome matches: none.
- Tied near matches: `GAME-0098` — Hyperbolica (`3 / 12 = 0.250000`).
- Supported combination subsets: none.
- Scan date: 2026-11-26.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Hyperbolica (GAME-0098)](../g-l/hyperbolica.md) | ACT-008, OBJ-026, TIM-003 | Both require local control in live space and arrival at a designated destination. Hyperbolica's bounded maze asks the player to build an understanding of curved geometry and physically reach the crystal. The Megalopolis crossing depends on visible rift availability, a moving first support and three remote transfers. | Near, `0.250000`. |

## Taxonomy impact

The player selects a remote destination but settles on the moving local
support associated with it. The system's timed support transport,
available-marker cue and transfer outcome have different state roles.

## Negative results

- Seeing a distant or blue rift does not establish that it accepts
  transfer from the current position.
- Standing on the first cargo does not automatically take the next rift.
- The camera effect does not establish a physical grappling line, a
  freely placeable source portal or a crane-control input.
- No numerical range, opening duration or unsuccessful button press
  was measured.

## Delta summary

Add the three-rift Megalopolis crane crossing as a bounded PS5
traversal record, with three new boundaries for activation,
eligibility and landing. Keep the preceding and following routes outside
this signature. The remainder of Selection 065 follows separately.

## New facts

- The moving first container changes the next departure position while
  Ratchet remains supported (RA-002, RA-004).
- A gold rift cue appears before separate transfers to the two containers
  and to the interior (RA-002 to RA-006).

## New genes

- ACT-952
- CON-908
- SYS-2051

## New combinations

None. No verified combination is a proper subset of the signature.

## Taxonomy changes

[Taxonomy Change 485](../../../research/taxonomy-changes/TAXONOMY_CHANGE_485.md).

## Next recommended game

Analyse the original PlayStation Gran Turismo 2 licence exercise
assigned by Selection 065.

## Why this game

The moving first container changes the possible next destination.
The crossing connects moving support, a temporary affordance and
arrival without making the crane a player-controlled vehicle.

## Review status

Reviewed 2026-11-26 for the released PS5 game and the bounded
Megalopolis crane sequence.
