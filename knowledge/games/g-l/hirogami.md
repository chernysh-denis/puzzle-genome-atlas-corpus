---
game_id: GAME-0946
slug: hirogami
game_title: "Hirogami"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1100
    - ACT-1101
  system:
    - SYS-2376
    - SYS-2377
  constraint: []
  information: []
  objective: []
  time: []
---

# Game: Hirogami — Free the ramp with an armadillo roll

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Folding into the armadillo makes rolling available. A roll into the
wooden prop removes it and makes the supported ramp usable. Moving
up that ramp is a separate step.

## Analysis scope

- Version / ruleset: full English PlayStation 5 download released
  September 3, 2025. The scoped section is Chapter 1-1, Rolling
  Reckoning. No patch-specific speed or input timing is asserted.
- Structured analysis target: `PLAT-PLAYSTATION-5`. Use the full
  PlayStation release rather than the Steam event demo.
- Entry: after cleansing the first armadillo and acquiring its fold
  in Chapter 1-1, approach the wooden prop holding up the ramp to
  the right in the waterfall area. The prop is still intact.
- Primary decision loop: choose the unlocked armadillo form,
  face and roll toward the wood, check that the prop is removed,
  then go up the released ramp.
- Exit: reach the upper continuation supported by the ramp.
  Stop before the later tunnel, wooden obstacles and cannon.
- Included: retained form selection, initiating and guiding a roll,
  compatible impact on ordinary wood and the changed ramp route.
  Fold acquisition and the fan's separate use establish the boundary.
- Excluded: the fight that grants the fold, optional chests, other
  animal forms, Upward Spin, cannon launch, mission rewards,
  exact momentum and unsupported alternative routes.
- Direct-play status: no independent PlayStation 5 session.
  PlayStation and the developers establish the edition and retained
  transformations. Full-game guides identify the section and the
  wooden support. PlayStation 5 reviews verify the form distinction.
  The route guide does not identify the installed build or controller.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| HIRO-001 | The full PlayStation 5 version was released September 3, 2025. The game assigns different movement and interaction options to its body forms. | Confirmed | Direct | High | P1, P2 |
| HIRO-002 | The first armadillo encounter in Chapter 1-1 precedes access to the Armadillo Fold. After acquisition, the player can select the retained form again and use its movement ability. | Confirmed | Corroborated | High | P2, S1, S2 |
| HIRO-003 | In armadillo form the avatar can begin a travelling roll. The roll breaks eligible ordinary wooden obstacles on impact. The form itself gives a different move set from Hiro's fan and normal movement. | Confirmed | Corroborated | High | P1, S1, S3, S4 |
| HIRO-004 | After acquiring the fold, the illustrated route puts a wooden block under the ramp to the right of the waterfall area. Removing that block makes the ramp available for ascent. | Observation | Limited | Medium | S1 |
| HIRO-005 | The walkthrough uses a later roll through the tunnel and a cannon beyond the opened ramp. Those are later decisions than releasing and ascending the first ramp. | Observation | Corroborated | Medium | S1, S2 |

## Basic data

- Release / origin: Bandai Namco Studios Singapore and Bandai Namco
  Studios Malaysia, published by Kakehashi Games.
- Platform: full PlayStation 5 digital release, English.
- Mechanical family: `FAM-007`, physics and object manipulation.
  The roll contacts a structural prop. Removing it opens a
  continuous supported route to higher ground.
- Primary sources:
  - **P1** [PlayStation Store, full US PS5 product](https://store.playstation.com/en-us/product/HP3620-PPSA29173_00-0647071670056701/),
    platform, release date, armadillo roll and distinct transformation abilities.
  - **P2** [Bandai Namco Studios developer interview](https://www.bandainamcostudios.com/en/behind-the-game/3032),
    released platforms, retained ability to choose a learned form
    and differences in movement and controls.
- Secondary sources:
  - **S1** [Into Indie Games, chapters 0 and 1](https://intoindiegames.com/walkthroughs/hirogami-walkthrough-chapters-0-and-1/),
    the first armadillo, nearby waterfall, wooden ramp prop
    and later tunnel in Rolling Reckoning.
  - **S2** [Neoseeker Chapter 1-1 walkthrough](https://www.neoseeker.com/hirogami/Chapter_1-1),
    the armadillo unlock and subsequent use of the new roll
    on wooden obstacles on that route.
  - **S3** [Push Square full PS5 review](https://www.pushsquare.com/reviews/ps5/hirogami),
    the roll as a different solution to obstacles from the fan,
    glide and jumps.
  - **S4** [Finger Guns full PS5 review](https://fingerguns.net/reviews/2025/09/02/hirogami-review-ps5-knowing-when-to-fold/),
    the armadillo's compact roll, deliberate transformation and
    different action sets on PlayStation.
- Claim IDs: HIRO-001–HIRO-005.

## Mechanical decomposition

### Action Genes

- `ACT-1100`: select the learned armadillo body and expose its
  distinct movement action. Morphing changes capabilities.
- `ACT-1101`: deliberately enter the travelling roll in that
  body and direct its line toward the wooden prop. Already
  being an armadillo does not resolve the collision by itself.
- `ACT-008`: move along the approach and up the ramp after
  the route becomes usable.
- Claim IDs: HIRO-002–HIRO-004.

### System Behaviour Genes

- `SYS-2376`: active rolling contact in the compatible body
  destroys susceptible wooden objects. No minimum measured
  speed or general hardness threshold is inferred.
- `SYS-2377`: when the prop under the ramp is removed,
  the ramp becomes a traversable surface from the approach
  to the higher route. It remains usable as a surface.
- Claim IDs: HIRO-003, HIRO-004.

### Constraint Genes

- No separate gene. Current form, rolling state and eligible
  prop material are the conditions of the scoped contact rule.

### Information Genes

- No separate gene. The exposed wood prop, ramp and
  waterfall identify the authored scene. No exact prompt is asserted.

### Objective Genes

- No separate objective trigger. Reaching the upper side ends the
  trace before the chapter's own clear condition.

### Time Genes

- No independent time gate is asserted for this obstruction.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The first armadillo has been cleansed and the fold is available | Select the armadillo form from the current body | An active roll is available while the body retains its new form | HIRO-002, HIRO-003 |
| The intact wooden prop occupies the space beneath the near ramp edge | Begin the roll and aim it at the prop from the open side | The rolling avatar reaches the eligible wooden support | HIRO-003, HIRO-004 |
| Active armadillo roll reaches the support | Let the collision resolve | Wood is removed. The ramp is released and can be ascended | HIRO-003, HIRO-004 |
| The ramp can now be approached from below | Guide the avatar up the ramp | The higher route is reachable before the subsequent tunnel and cannon | HIRO-004, HIRO-005 |

## Strategic and experiential structure

First choose a body with a useful verb. Then line up that verb
against the object that holds the traversal surface. The block
does not simply occupy the climbing route. Breaking it changes
the ramp, so the avatar can reach a different elevation after
the impact. The useful output is a route that stays available,
rather than a larger jump or a collectible from a broken block.

## Replay and variation

In the full PS5 release, enter Chapter 1-1 and acquire the first
Armadillo Fold. In the area by the waterfall, identify the single
wooden prop below the right-hand ramp. Compare an approach in
Hiro's ordinary form with a deliberate roll after selecting the
armadillo. Separate the transformation from the onset of the roll
and record whether the block and ramp change at the contact.
Proceed up the released ramp, before rolling into the next tunnel.
A later chapter's spin upgrade is unnecessary for this replay.

## Adjacent systems and history

The prologue uses a flattened sheet to pass narrow gaps and ride
updrafts. Later parts of Chapter 1-1 use wooden barriers, cannons
and bramble gates. The first supported ramp isolates a single
route effect without needing those other fold-dependent decisions.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-1100, ACT-1101 | Navigate locally, choose a retained fold and direct a roll |
| System Behaviour | SYS-2376, SYS-2377 | Break compatible wood by contact and release a traversable surface |
| Constraint | None | Form, contact and prop eligibility belong to the current rule |
| Information | None | The authored objects locate the obstruction |
| Objective | None | Ascent delimits this trace |
| Time | None | No independent clock is claimed |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `945` (`GAME-0001`–`GAME-0945`).
- Exact genome matches: none.
- Tied near matches: `GAME-0391` — Uncharted 2: Among Thieves (`1 / 9 = 0.111111`); `GAME-0700` — Planet of Lana II: Children of the Leaf (`1 / 9 = 0.111111`); `GAME-0759` — Shadow Gambit: The Cursed Crew (`1 / 9 = 0.111111`); `GAME-0857` — Hired Guns (`1 / 9 = 0.111111`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Uncharted 2: Among Thieves (GAME-0391)](../s-z/uncharted-2-among-thieves.md) | ACT-008 | Both require direct movement across reachable supports. In Uncharted, the train's authored shifts remove supports during an escape. Hirogami lets the player open an upward route by smashing one prop. | Near, `0.111111`. |
| [Planet of Lana II: Children of the Leaf (GAME-0700)](../m-r/planet-of-lana-ii.md) | ACT-008 | Both take an avatar from a lower approach to a higher surface. Lana needs a companion to keep a plate occupied for a temporary foothold. Hiro permanently removes a local prop within the scoped state. | Near, `0.111111`. |
| [Shadow Gambit: The Cursed Crew (GAME-0759)](../s-z/shadow-gambit-the-cursed-crew.md) | ACT-008 | Both navigate immediately before using an ability on a higher route. Afia targets a guard and relocates by blinking. Hiro breaks a prop and then travels over the newly usable surface. | Near, `0.111111`. |
| [Hired Guns (GAME-0857)](../g-l/hired-guns.md) | ACT-008 | Both use direct control for the last approach. Hired Guns credits distinct actors entering an available threshold. Hiro uses one changing avatar and makes a new surface reachable before ascending. | Near, `0.111111`. |

## Taxonomy impact

- Add `ACT-1100`, `ACT-1101`, `SYS-2376` and `SYS-2377`.
  Reuse `ACT-008`. See
  [Taxonomy Change 682](../../../research/taxonomy-changes/TAXONOMY_CHANGE_682.md).
- Earlier signatures remain unchanged.

## Negative results

- `ACT-202` covers bodily posture. The retained animal form changes
  which actions are available, including an active roll in place
  of the ordinary form's fan interactions.
- `ACT-910` requires stationary charge and release. Neither is
  established as a prerequisite of the scoped roll.
- `SYS-1846` gates breaking by a running state. The tracked
  condition here is a transformation-specific roll, without a
  disclosed run buildup. The impact then changes a second object.
- `SYS-147` requires a damage cascade. The supported surface here
  remains an intact way upward rather than becoming damaging debris.
- No verified combination is a proper subset of the signature.

## Delta summary

Form selection gives the avatar an active impact move. The move
breaks the prop. A separate environmental transition makes the
ramp usable from the approach.

## New facts

- [Confirmed | Corroborated | High] The armadillo's available roll
  changes which obstacles the avatar can break (HIRO-002, HIRO-003).
- [Observation | Limited | Medium] Removing a wooden prop
  makes a distinct surviving surface available for ascent (HIRO-004).

## New genes

- [Observation | Corroborated | High] Separated form selection,
  roll action, eligible impact and support-dependent route release.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_682` records
  four additions and one reuse.

## New questions

- Does every full PS5 patch use the same steering during impact?
- Which later objects use the same prop-removal transition?

## Next recommended game

- [Hypothesis | Limited | Medium] Battle Golfer Yui, original
  Japanese Mega Drive release.
- Optimisation criterion: preserve the approved era and platform rotation.
- Expected information gain: separate club choice, shot commitment
  and credited strokes for one hole.
- Backlog impact: continue Selection 089 at its fifth game.

## Why this game

- [Hypothesis | Limited | Medium] The wooden prop connects a
  transformation-specific ability to a distinct route change
  visible before the player climbs.
