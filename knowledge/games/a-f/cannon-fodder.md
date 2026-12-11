---
game_id: GAME-0927
slug: cannon-fodder
game_title: "Cannon Fodder"
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-189
    - ACT-1085
  system:
    - SYS-215
    - SYS-2352
    - SYS-2353
  constraint: []
  information:
    - INF-179
  objective:
    - OBJ-166
  time:
    - TIM-003
---

# Game: Cannon Fodder — The Sensible Initiation

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Send the lead trooper to a point, let the second follow, and separately
direct their fire. Clear the three opposing troopers to settle the mission
and promote the survivors.

## Analysis scope

- Version / ruleset: original 1993 English-language Commodore Amiga
  floppy release published by Virgin Interactive. Solo campaign mission 1,
  The Sensible Initiation, its sole phase It's a Jungle Out There.
- Structured analysis target: `PLAT-AMIGA`. Two-button mouse, on-foot
  opening with the original pair Jools and Jops kept in one troop.
- Primary decision loop: inspect the one-screen field and pick a destination
  for the lead trooper. The other trooper follows without a second order.
  Point at the desired firing location and issue a separate fire command.
  Repeat while hostile actions resolve, until the declared hostile set is
  cleared or the attempt fails.
- Entry and exit: enter the first new-campaign briefing and deploy Jools
  and Jops. The sampled successful clear ends with Mission Complete
  and the two survivors promoted before the next mission. A failed or
  surrendered attempt is a separate exit from live play.
- Included: the bounded opening roster, mouse destination and aimed fire,
  lead-and-follow movement, live hostile fire and hit results, the visible
  field, removal of the three declared enemies and survivor promotion.
- Excluded: splitting and regrouping troops, vehicles, grenades and
  bazookas, other terrain mechanics, the campaign's later recruitment and
  personal-score table, disk saving, measured trajectories and timing, the
  CD32 and other ports, and the Open Fodder reimplementation.
- Potential scoped modules: compare splitting the starting troop, or
  analyse a later multi-phase mission to separate phase survival from
  the moment promotion is applied.
- Direct-play status: no independent session from the original Amiga
  disks. The contemporary manual and Amiga play reports establish the
  controls and result. The model of capture hardware and exact disk
  revision are not known for every witness. Projectile trajectories and
  timing were not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| CF-001 | The original commercial game shipped on Amiga floppy in 1993. Mission 1 has a single jungle phase. Jools and Jops start against three opponents. | Confirmed | Corroborated | High | P1–P2, S1–S3, W1 chapter starting at 9:04 |
| CF-002 | On foot, a left click issues the destination to the leader. The remaining trooper follows. Right click changes the pointer to a crosshair and commands firing toward the same cursor's position. | Confirmed | Corroborated | High | P1 pp. 6–7, S1–S3 |
| CF-003 | The playfield remains live while the player chooses an order. Enemy fire can remove a named trooper from the active pair. A right-click fire order is a spatial shot, distinct from assigning a destination or locking an opponent. | Confirmed | Corroborated | High | P1 pp. 6–7 and 11, S1–S2, S4 |
| CF-004 | The opening declares Kill All Enemy. Clearing the three opponents completes its only phase and the mission; the next mission becomes available. Surrender via Esc can end an attempt and retain live troopers for retry. | Confirmed | Corroborated | High | P1 pp. 11–12, S1–S3 |
| CF-005 | Survival is attached to named troopers. The manual separates surviving a phase from applying a promotion at mission completion, and an Amiga trace shows the first mission's survivor promotions. | Confirmed | Corroborated | High | P1 p. 6, S2, S4 |

## Basic data

- Release / origin: Sensible Software, Virgin Interactive, commercial
  Commodore Amiga floppy edition, 1993.
- Mechanical family: `FAM-015`, agent routing and coordination. A destination
  addresses the leader and the follower moves along with that troop; a
  separate pointer command handles its fire.
- Primary sources:
  - **P1** [Virgin Interactive Amiga manual](https://www.gamesdatabase.org/Media/SYSTEM/Commodore_Amiga/Manual/formated/Cannon_Fodder_-_Virgin_Interactive.pdf),
    print pages 6–7 for follower movement, the pointer, firing and rank;
    pages 11–12 for pause, surrender, end-of-mission saving and objectives.
  - **P2** [Centre for Computing History floppy accession CH69534](https://www.computinghistory.org.uk/det/69534/Cannon%20Fodder/),
    platform, floppy medium, year and studio. The museum credits Sensible
    Software, the developer. The [Amiga release catalogue](https://www.mobygames.com/game/210/cannon-fodder/releases/amiga/)
    supplies Virgin Interactive's publishing role.
- Secondary sources:
  - **S1** [The Pixel Empire's Amiga review](https://www.thepixelempire.net/cannon-fodder-ami-review.html),
    the one-screen first mission, three enemies and the two mouse commands.
  - **S2** [Super Adventures in Gaming Amiga play report](https://superadventuresingaming.blogspot.com/2012/08/cannon-fodder-amiga.html),
    opening objective, separate movement and firing, the single phase and
    the promotions after clearance.
  - **S3** [Spillhistorie Amiga run](https://spillhistorie.no/2023/10/24/25-og-26-runde-i-nm-i-amiga-spill/),
    names both deployed troopers and reaches the mission result after three
    opponents. Its duplicated right-button statement is a prose mistake
    for movement, contradicted by the manual and two independent reports.
  - **S4** [Amiga Power 32, December 1993, review](https://amigaland.com/dataz/press_magazine/AMIGA_Power/PDF_originals/Amiga_Power_Issue_32_1993_Dec.pdf#page=32),
    contemporary documentation of rank and ongoing hostile action.
  - **W1** [Amiga 1200 capture](https://www.youtube.com/watch?v=20zBF6jM7qM&t=544s),
    chapter index identifies the first mission and hardware. Exact input
    frames and the disk hash were not measured.
- Claim IDs: CF-001–CF-005.

## Mechanical decomposition

### Action Genes

- `ACT-189`: click a reachable position to give the lead trooper a
  movement order instead of steering each step.
- `ACT-1085`: use the separate pointer fire button to command the
  active troop to shoot toward a field position.
- Claim IDs: CF-002–CF-003.

### System Behaviour Genes

- `SYS-215`: the game resolves the commanded shots and independently
  advancing hostile attacks on the live field.
- `SYS-2352`: the other trooper follows the leader in rank and file
  under the same destination order, without user-supplied member routes.
- `SYS-2353`: a survivor earns rank through phase survival. Completing
  the mission applies the promotion to the retained named trooper.
- Claim IDs: CF-002–CF-005.

### Constraint Genes

- No independent constraint admitted. The intact troop is the selected
  configuration for this unit, and splitting remains a separate rule.
- Claim IDs: CF-001–CF-003.

### Information Genes

- `INF-179`: the one-screen field displays the troop, the visible
  opponents and foliage. The pointer identifies the destination or firing
  position, and the panel identifies the troop and its members.
- Claim IDs: CF-001–CF-003.

### Objective Genes

- `OBJ-166`: eliminate all three declared opponents to complete the
  mission and retain access to the next mission. Successful clearance and
  retaining both original troopers are separate results.
- Claim IDs: CF-004–CF-005.

### Time Genes

- `TIM-003`: on the unpaused field the troop and hostile state advance
  continuously between player orders.
- Claim IDs: CF-002–CF-003.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Mission 1 briefing is open | Start the only phase | Jools and Jops deploy on the one-screen jungle field with three opposing units and the declared elimination objective | CF-001, CF-004 |
| The named starting pair is active in one troop | Left-click a reachable point on the field | The leader moves toward it and the follower follows in file, without a separate order | CF-002 |
| A field point is under the pointer | Press the right mouse button | The pointer becomes a crosshair and the troop fires at that position. This is not a movement destination | CF-002–CF-003 |
| A shot removes one of the opponents and others remain | Continue the unpaused sequence | The troop can still receive commands, and the objective stays open while any declared opponent remains | CF-003–CF-004 |
| The last of the three opponents is removed and the starting pair survived | Let the result settle | Mission Complete resolves the only phase and the original troopers receive their promotions | CF-004–CF-005 |
| An attempt remains live with at least one survivor | Surrender with Esc | The attempt ends without clearance. Surviving troopers are available to try the phase again | CF-004 |

## Strategic and experiential structure

Movement changes where the leader and follower will be. Firing is a
separate cursor command aimed at what is currently on the field. The
player can clear the mission once every declared opponent is gone, and
the named survivors are also evaluated for promotion. Those two
conditions are distinct even though the sampled success retained both.

## Replay and variation

Start a fresh campaign in the Amiga floppy edition and keep Jools and
Jops together. At the first movement command, record who moves first
and whether the second trooper needed another input. Try a fire command
on a different visible ground point and distinguish it from the previous
destination. Verify the last opposing unit is gone before recording
clearance. Check the two names and the assigned ranks on the result.
The manual's surrender path provides a second terminal condition to
verify independently of a successful result.

## Adjacent systems and history

The side panel supports splitting later troops and distributing
explosives. Larger missions may contain several phases, terrain barriers
and different objectives. Those rules change the state beyond this
one-screen demonstration and are outside the selected packet.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-189, ACT-1085 | Give a movement destination or separately command fire toward the pointer |
| System Behaviour | SYS-215, SYS-2352, SYS-2353 | Resolve live combat, follow the leader and promote surviving troopers at mission close |
| Constraint | — | No independent constraint admitted for the intact configuration |
| Information | INF-179 | Read the field, pointer and named status rows |
| Objective | OBJ-166 | Clear the declared set and retain the next mission |
| Time | TIM-003 | Orders and hostile actions use the live field |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `926` (`GAME-0001`–`GAME-0926`).
- Exact genome matches: none.
- Tied near matches: `GAME-0922` — Towerborne (`3 / 12 = 0.250000`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Towerborne (GAME-0922)](../s-z/towerborne.md) | INF-179, SYS-215, TIM-003 | Both expose a live combat field and resolve commanded attacks while threats advance. Towerborne directly moves one fighter while Ryx attacks independently and an arch advances after clearance. Cannon Fodder directs the leader to a point, has a named follower mirror the movement and settles survivor rank at mission end. | Near, `0.250000`. |

## Taxonomy impact

- Add `ACT-1085`, `SYS-2352` and `SYS-2353`. See
  [Taxonomy Change 664](../../../research/taxonomy-changes/TAXONOMY_CHANGE_664.md).
- Reuse five active genes. Existing signatures and combinations remain intact.

## Negative results

- `ACT-008` requires direct movement rather than a destination command.
- `SYS-554` assigns formation slots and uses stance-governed target
  response. The opening troop follows its leader in file, and firing is
  explicitly commanded.
- `CON-071` makes the commander-led squad persist as an indivisible
  command unit. Cannon Fodder can repartition the roster outside this
  intact-troop route.
- `SYS-123` requires documented pathing across a navigation graph. The
  original sources in the scope establish movement toward a point and
  followers, without a measured graph or route-search boundary.
- No verified combination is a proper subset of the signature.

## Delta summary

A single destination moves a leader with a following named partner.
A different mouse input fires toward the pointer. The mission clear and
the advancement of survivors are distinct effects of the settled result.

## New facts

- [Confirmed | Corroborated | High] One movement destination propagates
  through a leader and follower. Fire has its own spatial command, and
  surviving named troopers are promoted at mission close (CF-002–CF-005).

## New genes

- [Observation | Corroborated | High] Three genes isolate the firing
  command, rank-and-file following and the promotion boundary.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_664` records the
  reviewed boundaries.

## New questions

- How does the active leader change after a casualty in the Amiga build?
- Which obstacle and timing cases change how far the second trooper remains
  behind during a legal movement command?

## Next recommended game

- [Hypothesis | Limited | Medium] Crow Country, full PlayStation 5 release.
- Optimisation criterion: continue the approved platform and genre rotation.
- Expected information gain: isolate one typed item and fixture whose use
  changes the set of reachable rooms.
- Backlog impact: continue Selection 087 at its fourth game.

## Why this game

- [Hypothesis | Limited | Medium] The opening isolates a direct spatial
  fire command from leader-following movement and connects the mission's
  tactical result to persistent named troopers.
