---
game_id: GAME-0948
slug: the-house-of-da-vinci-3
game_title: "The House of Da Vinci 3"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-085
    - ACT-087
    - ACT-089
  system:
    - SYS-112
    - SYS-2379
  constraint:
    - CON-136
  information: []
  objective:
    - OBJ-454
  time:
    - TIM-002
---

# Game: The House of Da Vinci 3 — Repair the Catacombs winch rail

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The bent guide rail is a part of the stalled corridor winch.
A nearby press can straighten that same part, but its plate
pattern and actuation are separate steps. The repaired rail
only helps once it is installed back in the corridor and
the crank is turned.

## Analysis scope

- Version / ruleset: full iPhone App Store release by Blue Brain
  Games, launched in July 2022. Use Chapter 1, Catacombs, at
  Sacra di San Michele in 1508, with touch controls.
- Structured analysis target: `PLAT-IOS`, the iPhone build
  under App Store product 1469235524.
- Entry: the hidden workshop is already accessible, the screwdriver
  is held and the bent rail is still fixed into the corridor winch
  near the previously repaired wall lever. The chandelier operation
  that made the workshop accessible precedes this trace.
- Primary decision loop: identify the removable obstruction, take the
  bent rail with the screwdriver, set the workshop press to its square
  pattern, fit the damaged rail and pull the press lever. Take the
  straightened rail, refit it to its original fixture and test the
  winch by turning the crank.
- Exit: the refitted winch releases the incomplete Oculus cover and
  bent cogwheel, and the player takes them. This is the end of the
  repair trace inside the chapter.
- Included: addressed removal and pickup, visible press plates,
  fitting and actuation, the change to the rail, reinstallation,
  crank operation and the two available parts.
- Excluded: opening the workshop, straightening the cogwheel,
  completing the Oculus Perpetua, time travel, the chapter exit,
  hints and exact restart or incorrect-input feedback.
- Direct-play status: no independent iPhone session. Release
  identity comes from the publisher, App Store and launch coverage.
  The iOS-era route evidence and separate illustrated guides
  corroborate the press pattern and restored winch sequence.
  Switch guide images corroborate geometry and state, while the
  released iPhone evidence governs the touch inputs.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| HDV3-001 | Blue Brain Games launched the full iPhone edition in July 2022. The release walkthrough labels its first chapter Catacombs at Sacra di San Michele. | Confirmed | Direct | High | P1, P2, P3, S1 |
| HDV3-002 | The corridor control fails to lower the target while its guide rail is bent. The screwdriver releases the distinct fastener and the bent rail can be taken to the workshop. | Confirmed | Corroborated | High | S3, S4, S5 |
| HDV3-003 | At the workshop press the player manipulates the plates to form the square pattern for the rail, seats the bent rail, then operates the separate side lever. | Confirmed | Corroborated | High | S3, S4 |
| HDV3-004 | Actuating that setup straightens the same recovered part and leaves a usable rail to collect. The later cogwheel uses the circular setting, outside this scoped trace. | Confirmed | Corroborated | High | S3, S4 |
| HDV3-005 | The straightened rail goes back into the original corridor mechanism. Working its crank releases the incomplete Oculus cover and bent cogwheel, which the player collects as distinct parts. | Confirmed | Corroborated | High | S3, S4 |

## Basic data

- Release / origin: Blue Brain Games, commercial iPhone release, July 2022.
- Platform: iPhone, separate from iPad, desktop and console control variants.
- Mechanical family: `FAM-013`, inventory and fixture dependencies.
  A part acquired from an addressed device must be altered in one
  fixture and placed in another before it enables the intended operation.
- Primary sources:
  - **P1** [App Store product 1469235524](https://apps.apple.com/us/app/the-house-of-da-vinci-3/id1469235524),
    publisher, iPhone availability and full-game context.
  - **P2** [Blue Brain Games product page](https://www.bluebraingames.com/the-house-of-da-vinci-3),
    title and the Oculus Perpetua as wider context.
  - **P3** [Blue Brain Games Chapter 1 walkthrough listing](https://www.youtube.com/watch?v=knlt1rjrZWw),
    dated July 28, 2022, and identifying the Catacombs at Sacra di San Michele.
    The listing establishes provenance and chapter identification.
- Secondary sources:
  - **S1** [TouchArcade iOS launch report](https://toucharcade.com/2022/07/14/the-house-of-da-vinci-3-preorder-price-app-store-iphone-ipad-android-release-date-pc-fall-blue-brain-games),
    the July 28 planned full iOS release.
  - **S2** [AppUnwrapper iOS chapter guide](https://www.appunwrapper.com/2022/07/28/the-house-of-da-vinci-3-walkthrough-guide/),
    contemporaneous chapter, site and build cross-check.
  - **S3** [App Amped Catacombs guide](https://www.appamped.com/the-house-of-da-vinci-3-chapter-1-walkthrough/),
    touch-oriented sequence and matching square and circular press images.
  - **S4** [Stuff! illustrated Catacombs guide](https://do-it-cat.com/2024/01/08/the-house-of-davinci-3-walkthrough-guide/),
    Switch capture used for the fastener and press geometry and repair ordering.
    Its controller prompts are outside the target.
  - **S5** [AppGet opening iOS review and guide](https://appget.com/appli/view/77653/),
    direct manipulation by swipe, the immobilised corridor fixture and the
    workshop press as the way to straighten the metal.
- Claim IDs: HDV3-001–HDV3-005.

## Mechanical decomposition

### Action Genes

- `ACT-085`: directly turn the press plates into their useful local
  orientations, move the press lever and crank the corridor winch.
- `ACT-087`: apply the held screwdriver to the rail fastener, the
  damaged rail to the prepared press and the repaired one to the
  original winch mount.
- `ACT-089`: take the freed bent rail, the corrected rail from the
  press and the two exposed Oculus repair pieces into inventory.
- Claim IDs: HDV3-002–HDV3-005.

### System Behaviour Genes

- `SYS-2379`: resolve one manually committed press operation
  with a matching plate pattern and fitted damaged part. The
  deformed part becomes a collectable usable replacement for itself.
- `SYS-112`: operating the now-working corridor winch releases
  the authored Oculus parts for separate acquisition.
- Claim IDs: HDV3-003–HDV3-005.

### Constraint Genes

- `CON-136`: persistent prerequisites connect removal,
  press preparation and actuation, then reinstallation
  and the corridor release. Holding the repaired rail at
  the bench leaves the corridor operation incomplete.
- Claim IDs: HDV3-002–HDV3-005.

### Information Genes

- The visible bend, distinctive fastener and square pattern are
  cues tied to the physical operations. No separate information
  gene is claimed for this bounded repair.

### Objective Genes

- `OBJ-454`: repair and refit the removed blockage, then
  demonstrate the recovered fixture by running it and taking
  its released contents. The press result alone does not settle
  the local objective.
- Claim IDs: HDV3-002–HDV3-005.

### Time Genes

- `TIM-002`: the player can inspect either fixture and choose
  when to take, transport, place or operate each part. No countdown
  governs this repair sequence.
- Claim IDs: HDV3-002–HDV3-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The screwdriver is available and the corridor winch has a bent guide rail | Inspect the rail, apply the screwdriver to the distinct screw and take the released rail | The bent rail becomes a carried item. The corridor still lacks a working guide | HDV3-002 |
| The bent rail is held at the workshop | Turn the press plates so their lines form the square pattern. Fit the bent rail | The deposited item and the selected pattern are ready for the press lever | HDV3-003 |
| The rail is in the prepared press | Pull the side lever and take the result | The rail can be collected in its straightened state | HDV3-003, HDV3-004 |
| The repaired rail is held | Return to the same corridor winch and install the rail at the old mount | The installed guide allows effective winch operation | HDV3-005 |
| The repaired winch is ready | Turn the crank and then take the two released parts | The incomplete Oculus cover and bent cogwheel are in inventory | HDV3-005 |

## Strategic and experiential structure

The blocked output indicates that the stalled mechanism needs
an intervention beyond repeating the crank gesture. Inspection
finds the damaged removable part. At the workshop, recognition
of a plate pattern determines the available repair, but a lever
still commits the transformation. Carry the changed rail back
to make the repair useful. The next authored workpiece, a bent
cogwheel, is visibly a separate problem.

## Replay and variation

Replay from the chapter and reach the workshop, then take the
screwdriver before returning to the corridor winch. Record the
bent rail in inventory, the square pattern before actuating the
press, the corrected rail after the press and the two parts
after reinstallation and operation. Observe those checkpoints
separately. A future trace can record what the iPhone build shows
when the press is configured differently or attempted without a
rail. There is no measured reset or failure sequence in this record.

## Adjacent systems and history

The next use of the press switches to a circle for the cogwheel.
Treat that documented contrast as corroboration of the workpiece
boundary. The later spherical holder, Oculus assembly and time
travel have independent decisions outside this repair.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-085, ACT-087, ACT-089 | Move local controls, fit a compatible held item and collect an exposed item |
| System Behaviour | SYS-112, SYS-2379 | Resolve the press transformation and the repaired winch's separate release |
| Constraint | CON-136 | Persist the ordered requisites from removal to the winch output |
| Information | None | Observe the physical part and the press geometry |
| Objective | OBJ-454 | Prove the repair by operating the refitted device and taking the released parts |
| Time | TIM-002 | Proceed by self-paced local interactions |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `947` (`GAME-0001`–`GAME-0947`).
- Exact genome matches: none.
- Tied near matches: `GAME-0761` — The Room: Old Sins (`5 / 11 = 0.454545`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [The Room: Old Sins (GAME-0761)](../s-z/the-room-old-sins.md) | ACT-085, ACT-087, CON-136, SYS-112, TIM-002 | Both apply a tool at a persistent local fixture and directly handle nearby controls until a dependent state is exposed. Old Sins requires holding a spring-loaded contact while seating its counterpart and checks light output. Da Vinci carries a bent rail to a separate press, selects the matching geometry and refits it before the original crank yields parts. | Near, `0.454545`. |

## Taxonomy impact

- Add `SYS-2379` for pattern-conditioned fixture repair.
- Add `OBJ-454` for reinstalling a separately serviced part
  and obtaining the original device's working output.
- Reuse six existing genes and keep earlier signatures intact.
  See [Taxonomy Change 684](../../../research/taxonomy-changes/TAXONOMY_CHANGE_684.md).

## Negative results

- `ACT-086` and `CON-137` require reconfiguration of the
  held item before applying it to a fixed match. The player
  configures the workshop fixture while carrying a bent part.
- `SYS-700` covers contextual held-item operations. The rail
  needs a separately actuated press with its own retained setting.
  `SYS-329` describes repeated live material processing, while
  this one operation restores the fitted part.
- `OBJ-043` requires opening the final enclosure. This repair
  settles on operation and acquisition from the refitted winch.
- No verified combination is a proper subset of the signature.

## Delta summary

One part travels from a failed fixture to a configurable repair
fixture and back. Choosing square, pulling the press lever,
reinstalling the changed rail and running the corridor winch
are separate commitments.

## New facts

- [Confirmed | Corroborated | High] The square press setting and
  lever operation straighten the removed rail (HDV3-002–HDV3-004).
- [Confirmed | Corroborated | High] The original fixture yields
  distinct repair components after the rail returns (HDV3-005).

## New genes

- [Observation | Corroborated | High] Isolated the configurable
  press transformation and the refitted-device output objective.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_684` records
  two new boundaries and six reused genes.

## New questions

- What precise feedback appears on iPhone when an offered
  part does not match the set press geometry?
- Which of the intermediate repair states persist after
  leaving the chapter and returning through the saved game?
