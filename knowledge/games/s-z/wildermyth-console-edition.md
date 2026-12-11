---
game_id: GAME-0901
slug: wildermyth-console-edition
game_title: "Wildermyth: Console Edition"
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-014
    - ACT-019
    - ACT-1063
  system:
    - SYS-534
    - SYS-537
    - SYS-2313
    - SYS-2314
  constraint:
    - CON-011
    - CON-455
    - CON-962
  information:
    - INF-220
    - INF-775
  objective:
    - OBJ-329
  time:
    - TIM-055
---

# Game: Wildermyth: Console Edition — a spell cast from scenery

Use the canonical [vocabulary and signature rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The mystic's position determines which scenery can be connected.
The position and material of that source then determine the spell.

## Analysis scope

- Version / ruleset: commercial Nintendo Switch digital Console Edition,
  released October 22, 2024 in Nintendo's US listing. Solo opening of
  Age of Ulstryx with the ordinary tutorial rules and an unupgraded
  mystic. The launch-day Switch witness presents the interface and
  complete fight. It does not expose an exact patch or store region.
- Structured analysis target: `PLAT-NINTENDO-SWITCH`, Console Edition,
  the single-mystic introduction fight in the tower. Briskplum Lookout
  is the visible instance name in W1.
- Primary decision loop: choose a reachable standing tile and select
  scenery for Interfuse, compare the cast enabled by the linked material
  and its own footprint, and commit a cast from the object while the
  mystic can still act. If the foe survives, plan again after its response.
- Entry and exit: begin as the solo mystic takes control at the lookout
  with one Rager and a board of linkable scenery after the creature card.
  End when defeat of that foe yields the Victory receipt, before
  selecting a promotion ability or proceeding to Reunion.
- Included: bounded grid movement and occupancy, ordinary action points
  and swift allowance, object linking and source-dependent targeting,
  information and combat odds, destructive Splinterblast, the Rager's
  automatic turns, the optional adjacent strike and direct victory.
- Excluded: the previous two-hero fight, character creation and story
  choices, later party combat and campaign travel, other mystic
  promotions, exact difficulty tuning, the full material catalogue,
  numerical range and probability formulas, advances after Victory,
  co-op, other releases and campaign consequences of defeat.
- Potential scoped modules: interaction of active link limits with
  Withdraw, allied positioning and cover in the next multi-hero fight.
- Direct-play status: no independent Switch session. Muted frame
  review follows an attributed launch-day Switch copy. The official
  release listing and rules wiki corroborate the scoped decisions
  within the stated platform and revision limits.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| WIL-001 | The digital commercial Console Edition lists Nintendo Switch and October 22, 2024. The scoped introductory fight has a single mystic and Rager in the captured instance. | Confirmed | Corroborated | High | P1, P2, P3, W1 10:09–10:29 |
| WIL-002 | The tutorial asks the player to connect to a scene object first and use the resulting action separately. Ordinary movement still commands the mystic. | Observation | Corroborated | High | W1 10:18–10:40, 10:45–11:00, P4 |
| WIL-003 | Legal scene sources are indicated in the linking overlay with material and cast previews. The battlefield marks an established link separately. The cupboard and bookshelf disclose the wood cast, metal exposes Shackle and textiles expose Constrict. | Observation | Corroborated | High | W1 10:45–11:16, 11:44–11:54, P4, S1 |
| WIL-004 | The link permits a later cast whose target geometry depends on the object. The mystic retains control and position. A scene object in initial link reach and a legal target for the object's projected effect are two checks. | Observation | Corroborated | High | W1 10:45–11:00, 11:30–11:35, 11:44–11:55, P4 |
| WIL-005 | The ordinary wood cast uses up the linked wood source. The witnessed Turn 3 hit does two damage and shreds one armor while the foe survives. | Observation | Corroborated | High | W1 11:31–11:40, P4 |
| WIL-006 | Turn 4 links to a fresh prop next to the moved foe and previews its options. A second Splinterblast deals two damage and the sole hostile falls, leading to Victory. | Observation | Corroborated | High | W1 11:44–12:01, P3, P4 |
| WIL-007 | Ordinary points and the first swift allowance are distinct. The first link leaves the remaining ordinary point available, and the second link on Turn 1 spends the point. Basic Splinterblast is labelled turn-ending. | Observation | Corroborated | High | W1 10:46–11:21, 11:31–11:36, 11:44–11:57, P5 |
| WIL-008 | When the mystic finishes acting, the Rager responds before control and points refresh. The recorded direct staff strike on Turn 2 is blocked. Damage and hit previews do not guarantee the result. | Observation | Corroborated | High | W1 11:16–11:31 and 11:35–11:46, P5, S1 |
| WIL-009 | Movement is a tile choice under occupancy and access constraints. The interface shows affordable paths, the personal turn budget and attack readouts. | Observation | Corroborated | High | W1 10:17–10:33, 11:20–11:35 and 11:40–11:55, P5, S1 |

## Basic data

- Release / origin: Worldwalker Games' Wildermyth, adapted for commercial
  console release by Auroch Digital. P1 and P2 establish the target
  edition and 2024 digital launch.
- Platform: Nintendo Switch digital Console Edition. Console edition
  scope only. The wiki's rules supplement the observed Switch interface
  and the capture version or exact region remains unverified.
- Puzzle family: tactical forecast and counterplay, `FAM-009`.
- Primary sources:
  - **P1** [Nintendo US digital product](https://www.nintendo.com/us/store/products/wildermyth-console-edition-switch/),
    platform, product and release date.
  - **P2** [Auroch Digital console product](https://aurochdigital.com/wildermyth-console-edition),
    console release and tactics overview.
  - **P3** [Official Age of Ulstryx guide](https://www.wildermyth.com/wiki/Age_of_Ulstryx),
    tutorial campaign and introduction event order.
  - **P4** [Official Interfuse rule reference](https://www.wildermyth.com/wiki/Interfuse),
    link eligibility, object-derived geometry, active links and wood destruction.
  - **P5** [Official Action Point reference](https://www.wildermyth.com/wiki/Action_point),
    first swift exemption, further swift cost and ordinary turn-ending actions.
- Secondary sources:
  - **W1** [Handheld Players, launch-day Nintendo Switch capture](https://www.youtube.com/watch?v=AT-BstcFfLg&t=609s),
    dated October 22, 2024. Publisher-supplied review copy as disclosed
    by the uploader. Introductory solo fight about 10:09–12:01.
  - **S1** [Andrew Logue, GameBlur Switch review](https://gameblur.net/reviews/game-reviews/wildermyth-console-edition-nintendo-switch-review/),
    confirms grid-based combat and object-infusing mystic on Switch.
- Claim IDs: WIL-001–WIL-009.

## Mechanical decomposition

### Action Genes

- `ACT-014`: move the active mystic to an affordable listed tile.
  Repositioning changes which scene sources become reachable.
- `ACT-1063`: select and confirm Interfuse on one eligible piece
  of scenery. The mystic stays where they are and the source remains
  on the board for a separate command.
- `ACT-019`: select a specific action and its target or area from
  the available menu. This includes the attempted staff strike and
  the wood cast after linking. Destruction and hits are outcomes.
- Parameters: moving actor, current position, candidate tiles,
  link target, source identity, command and target footprint.
- Claim IDs: WIL-002–WIL-004, WIL-008 and WIL-009.

### System Behaviour Genes

- `SYS-534`: refresh the mystic's personal ordinary points at the
  player phase, pay for movement or actions and consume remaining
  authority on a declared finishing cast. One ordinary starting
  mystic has two points and participates alone in this fixture.
- `SYS-537`: the surviving Rager's own automatic phase follows player
  authority. It changes position before the next player preview.
- `SYS-2313`: an active link grants the appropriate object-material
  cast from the object's origin. Wood affords Splinterblast.
  Metal offers Shackle and textile offers Constrict in this capture.
- `SYS-2314`: resolve the selected wood cast across its area,
  consuming the linked item. A successful hit can damage the hostile
  and shred armor. This effect is separate from establishing a link.
- Claim IDs: WIL-003–WIL-009.

### Constraint Genes

- `CON-011`: legal destinations respect occupancy and the room's
  walls. Shattering furniture changes the availability of that
  optional scenery source within the same tactical grid.
- `CON-455`: a command must fit remaining points and its own movement
  and target legality. A finishing cast forfeits remaining ordinary
  authority in the normal starting budget.
- `CON-962`: the caster first needs an eligible link target in reach.
  The later cast uses a live link and an effect-specific target
  boundary from the connected prop. Those checks can differ after
  the enemy moves or a prop is destroyed.
- Claim IDs: WIL-002–WIL-007 and WIL-009.

### Information Genes

- `INF-220`: movement bands, remaining points, actor health,
  attack preview and damage values inform the choice before
  committing. The shown eighty percent in the observed preview
  is instance-specific.
- `INF-775`: candidate objects and their material cast preview are
  identifiable during Interfuse targeting. Purple ground marking and
  the drawn connection show the active source in the normal view.
- Claim IDs: WIL-003, WIL-004 and WIL-007–WIL-009.

### Objective Genes

- `OBJ-329`: defeat the single required Rager to close the fight.
  The Victory receipt follows the lethal wood cast immediately.
  The tutorial instructs the player to use a remote cast. Whether a
  different finishing method would be credited is untested here.
- Claim IDs: WIL-001 and WIL-006.

### Time Genes

- `TIM-055`: the first swift action can use its own per-turn
  allowance instead of an ordinary point. After the swift indicator
  is spent, an additional swift action costs an ordinary point.
  This is a timing and ordering choice beside the normal budget.
- Claim IDs: WIL-004 and WIL-007.

## Reproducible transitions

State: actor and foe positions, occupiable tiles, each live scenery
object and material, current links, normal points, swift availability,
remaining foe health and armor, active side and victory flag.

| Before | Command or event | After | Claims |
| --- | --- | --- | --- |
| Solo mystic, Rager, intact sources and movement bands on Turn 1 | Select an affordable tile | Actor relocates and pays ordinary movement; the available source selection follows the new position | WIL-001, WIL-002, WIL-009 |
| One ordinary point and swift allowance remain | Confirm Interfuse on the bookshelf | Link marker and Splinterblast appear. The ordinary point remains | WIL-002–WIL-004, WIL-007 |
| First link active and swift allowance spent | Commit a second link in the same turn | The second link spends the last normal point. The hostile responds before Turn 2 refreshes the mystic | WIL-003, WIL-007, WIL-008 |
| Rager still active, Turn 2 | Commit the adjacent staff strike | The observed strike is blocked; the fight continues | WIL-008 |
| Wood link active, Rager in the previewed footprint on Turn 3 | Confirm Splinterblast | The source is used up, hit deals two damage and shreds one armor, cast ends the mystic's turn, foe survives | WIL-004, WIL-005, WIL-007 |
| Foe has moved and Turn 4 offers available scenery | Link to a new nearby prop, then aim its available Splinterblast | Preview is renewed from the selected source; the final blast delivers two damage and Victory follows | WIL-003, WIL-004, WIL-006 |

Edge cases: an eligible link target does not guarantee an eligible
attack placement. Leaving a target preview does not cast the spell.
Only the witnessed standard budget and the instance's attacks are
claimed. Source loss removes that particular cast even if the
Rager survives. The record leaves exact distance thresholds,
over-budget exceptional actions and all result rolls open.

### Reproduction protocol

1. Start the Switch Console Edition's solo tutorial introduction.
   Advance to the lone mystic's tower fight after the story event
   titled Wildermyth. Stop on the first turn after dismissing the
   Rager's creature card. The captured fixture reads Briskplum Lookout.
2. Open Move and pick a nearby legal tile. Dismiss the Interfusion
   tutorial, choose Interfuse and inspect one of the available
   wooden objects. Confirm the bookshelf link. Observe the status
   marker and follow-up cast while the mystic remains in place.
3. Use the move and link previews to tell the mystic's reachable
   positions apart from the source-relative cast footprint. Inspect a
   metal or textile object to contrast its command. Note the separate
   swift indicator and ordinary points.
4. Target the Rager from a linked wood object when its tile falls
   in the legal effect area. Check hit odds, resulting damage and
   source removal separately. If the Rager survives and moves,
   link to an available source near its new position.
5. Observe the lone foe's final defeat and the Victory receipt.
   End before choosing a promotion. This protocol reproduces
   the decision structure and permits different hit outcomes.

## Strategic and experiential structure

The mystic can reposition to reach another source or reserve the
remaining action to cast from an existing link. A chosen target tile can differ from the cast’s source tile. Destroying wood is a tactical
commitment because a later turn cannot repeat the cast from that object.

## Replay and variation

- Use the visible enemy and scenery positions in the current fixture.
  The tower name, hero name, probability preview and exact sequence of
  observed hits are witness-specific.
- Retain the first swift action for the most useful link when making
  multiple choices in the same turn. If an attack misses or the foe
  moves, renew the source and effect previews rather than assuming
  the same fixture can be reused.

## Adjacent systems and history

Worldwalker's original computer release and Auroch's later console port
share the idea of using terrain as a spell source. The selected witness
establishes this Switch fixture. Party management, story branch choices,
aging and later promotions sit outside the recorded fight.

## Normalised genome

| Type | Active gene IDs | Candidate genes or parameters |
| --- | --- | --- |
| Action | ACT-014, ACT-019, ACT-1063 | Tile relocation, action target, scene link |
| System Behaviour | SYS-534, SYS-537, SYS-2313, SYS-2314 | Authority refresh, foe response, material cast, destructive blast |
| Constraint | CON-011, CON-455, CON-962 | Occupancy, budget and two spatial checks |
| Information | INF-220, INF-775 | General combat preview and source link state |
| Objective | OBJ-329 | Defeat the single Rager and obtain Victory |
| Time | TIM-055 | One swift exemption for the current actor turn |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `900` (`GAME-0001`–`GAME-0900`).
- Exact genome matches: none.
- Tied near matches: `GAME-0745` — SteamWorld Heist II (`5 / 21 = 0.238095`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [SteamWorld Heist II (GAME-0745)](steamworld-heist-ii.md) | ACT-014, ACT-019, CON-455, SYS-534, SYS-537 | Both units rearrange a position, choose a legal attack, spend personal turn authority and let the foe respond. SteamWorld Heist II uses its equipped weapon's free-aim line, ricochet and mission extraction. Wildermyth first binds scenery and projects a material-dependent cast from it. | Near, `0.238095`. |

## Taxonomy impact

Reuse eight existing genes and admit six. Isolate the acquisition of a
scene link, the material-based availability and origin, destruction of an
object by its area cast, link and effect legality, link information and the
first swift allowance as separate causal facts.

## Negative results

- `ACT-729` transfers direct control to a different object. The
  mystic remains the controlled actor while the scenery supplies a cast.
- `SYS-1743` changes a fixture's traversal state by a tether.
  A terrain link here grants a later attack from the selected source.
- `ACT-131` spends a carried item. Splinterblast destroys fixed scene
  scenery within the encounter.
- `TIM-005` describes already committed hostile responses.
  This trace does not show such a forecast for the Rager.
- Shackle and Constrict are displayed alternatives. The unit owns
  the material-dependent menu, with no claim that either resolved
  against the Rager, and admits no new slow or pin genes.
- The wood source at the last cast is the highlighted right-side prop
  in the trace. The cabinet is confirmed as an eligible example by
  the preview, rather than identified as the prop used for the final hit.

## Delta summary

Added a Switch tactical battle research entry with a move, a swift
scene link, a separately aimed remote area cast and visible scene loss.

## New facts

- [Observation | Corroborated | High] Nearby scenery has material-specific
  casts selected from the connected source (WIL-002–WIL-004).
- [Observation | Corroborated | High] The wood blast removes the source,
  and the lethal second hit closes the fixture at Victory (WIL-005–WIL-006).

## New genes

- [Observation | Corroborated | High] ACT-1063, SYS-2313, SYS-2314,
  CON-962, INF-775 and TIM-055.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 639](../../../research/taxonomy-changes/TAXONOMY_CHANGE_639.md).

## New questions

- Can an ordinary staff strike land the final hit in this exact Switch
  introduction and still clear its displayed tutorial objective?
- At what positions does the Switch build de-link the first source on
  a longer traverse through the same encounter?

## Next recommended game

- [Hypothesis | Limited | Medium] Pulseman on Japanese Mega Drive.
- Optimisation criterion: follow a completed terrain-derived combat
  action with a fixed movement obstacle shaped by stored charge.
- Expected information gain: separate charging, committing the
  Volteccer and passage across one obstacle.
- Backlog impact: continue Selection 084 without reordering.

## Why this game

- [Hypothesis | Limited | Medium] The tutorial isolates an attack whose
  origin and action menu depend on fixed material scenery, while the
  caster remains the active tactical unit.
