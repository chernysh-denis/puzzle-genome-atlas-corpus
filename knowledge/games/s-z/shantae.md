---
game_id: GAME-0771
slug: shantae
game_title: "Shantae"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-106
    - ACT-761
  system:
    - SYS-036
    - SYS-1475
    - SYS-2096
    - SYS-2097
  constraint: []
  information:
    - INF-192
    - INF-501
    - INF-672
  objective:
    - OBJ-385
  time:
    - TIM-003
---

# Shantae

## Analysis scope

- Version / ruleset: original North American English
  Game Boy Color cartridge, first released 2 June 2002.
  Use standard Game Boy Color content. The game's original
  printed booklet identifies the Game Pak and hardware.
  Cartridge bytes and exact playback hardware are unverified.
- Structured analysis target: `PLAT-GAME-BOY-COLOR`. See
  the [platform metadata](../../platforms/games.json).
- Entry: Shantae reaches the upper passage into the
  Dribble Fountain guardian genie's recess, then drops
  down toward the cage. The earlier keyed gate and puzzle
  are already resolved.
- Primary decision loop: reach the guardian and finish
  her teaching exchange. Verify the newly listed dance.
  In Dance mode submit Down then Right, timed to successive
  cues. As the monkey, move to the left wall, grip and
  climb toward the upper passage.
- Positive exit: enter the upper passage and regain
  horizontal movement in the adjoining corridor, still
  as the monkey. The later optional collectibles and
  labyrinth boss are outside the analysed packet.
- Negative branch: the manual specifies that practice
  before teaching carries no magical effect. Learning the
  dance and performing it are separate. The transformed
  sprite at the cage does not yet satisfy the upper arrival.
  The captures do not test exact input tolerance, missed
  beats or a deliberate attempt to ascend as a human.
- Included: controlled fall and movement, local teaching,
  learned directional code, the pause-menu reference,
  live beat cue, changed body and eligible wall climb.
- Excluded: the route to the keyed gate, optional Warp
  Squids and pots, a full labyrinth clear, other dances
  and Talisman attacks, save and reload, Game Boy Advance
  mode, and later rereleases as separate analysis targets.
- Direct-play status: no personal cartridge execution
  or physical button trial. Original controls come from
  the Capcom booklet. The local transitions were reviewed
  in two attributed, silent background captures. Exact
  ROM revision, hardware and controller mapping are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SHA-001 | WayForward developed the original title published by Capcom for Game Boy Color. The developer dates that first release to 2 June 2002. The printed booklet distinguishes the original target from enhanced Game Boy Advance behaviour. | Confirmed | Corroborated | High | P1; P2 |
| SHA-002 | The player drops from the upper approach into the guardian recess. The guardian's teaching sequence adds Down then Right next to the monkey icon in the Dance Menu. The dance can be performed after the exchange ends. | Observation | Corroborated | High | P2 pp. 12–14; W1 32:49–33:45; W2 40:26–41:18; R1 |
| SHA-003 | SELECT enters Dance mode. Each directional move of the learned phrase is due at the note or first-star pulse of its successive group. The repertoire and the live beat are distinct displays. | Confirmed | Corroborated | High | P2 pp. 5, 12–16; W1 33:26–33:50; W2 41:00–41:23; R2 |
| SHA-004 | The accepted Monkey Dance replaces the human body at its local position with a controllable monkey. The manual requires prior teaching for a magical effect. Reselecting the form across later rooms is outside this scope. | Observation | Corroborated | High | P2 pp. 14–16; W1 33:45–33:50; W2 41:18–41:23 |
| SHA-005 | The monkey approaches and grips the left wall from the recess. Moving upward enables return to the upper opening, past the room boundary and into the corridor. | Observation | Corroborated | High | W1 33:50–33:57; W2 41:23–41:31; R1; R2 |
| SHA-006 | The camera follows the changing body position and reveals the near upper route during ascent. The room geometry stays in place across the transformation. | Observation | Corroborated | High | W1 33:45–33:57; W2 41:18–41:31 |

## Basic data

- Developer: WayForward Technologies. Original North American
  publisher: Capcom.
- Target: 2002 English North American Game Boy Color cartridge.
  Its standard Game Boy Color rules are the focus. The booklet
  has separate provisions for the original cartridge in a Game Boy
  Advance. Later digital packages also have their own options.
- Mechanical family: FAM-003. A local transformation changes
  how the controlled body can move across a fixed map.
- Sources checked 2026-11-27.

### Sources and limits

- P1. [WayForward's original-release history](https://wayforward.com/news/the-original-shantae-is-now-available-on-ps4-ps5/)
  identifies the initial Game Boy Color date and transformation,
  and distinguishes the optional enhanced mode from the original
  standard mode. The announcement itself concerns later ports.
- P2. [Capcom instruction booklet CGB-B3AE-USA](https://emubox.net/resources/GAME/5501/yG6J5yS2.pdf).
  Cover and credits identify Capcom and WayForward. Printed
  pp. 4–5 distinguish standard and enhanced modes and list
  SELECT. Pages 12–16 explain the reference menu, learning
  requirement and note/star timing. Page 22 separately
  identifies Talisman attacks outside the present scope.
- W1. [VICIOGAME Retro Games, Game Boy Color complete gameplay](https://www.youtube.com/watch?v=lnPX4FqNNtA).
  Around 32:53 the character drops to the guardian in the
  blue chamber with purple steps. By 33:30 the lit monkey
  entry shows Down then Right. Around 33:45–33:50 she
  dances and transforms, then climbs and returns as the
  monkey to the upper corridor around 33:54. Decorative
  sidebars are outside the game frame. The capture labels
  the platform, without authenticating the physical device.
- W2. [World of Longplays, ScHlAuChi, Game Boy Color](https://www.youtube.com/watch?v=oPExkCFzuO4).
  The guardian teaches during the 40-minute segment. At 41:02
  the menu shows the two arrows. From 41:18–41:23 the avatar
  moves through dance and transformation. Around 41:24–41:28
  the monkey grips and climbs the left surface and returns
  to the adjoining passage. The channel's general save-state
  disclaimer does not establish the device or an intervention
  within this continuous rule slice.
- R1. [GuideWriter1984's firsthand Game Boy Color walkthrough](https://gamefaqs.gamespot.com/gbc/550864-shantae/faqs/79133),
  first Dribble Fountain route and transformation table.
  Links the guardian to the specific code and wall return.
- R2. [ValgoreCL1's firsthand Game Boy Color walkthrough](https://gamefaqs.gamespot.com/gbc/550864-shantae/faqs/77735),
  Dribble Fountain section. Separates tuned dance inputs
  from the ability to grip, climb and jump off a wall.

## Mechanical decomposition

### Action Genes

- `ACT-008`: steer the directly controlled character
  along the entry, fall, approach and upper corridor. SHA-002, SHA-005.
- `ACT-106`: enter Down then Right as symbolic dance
  inputs while ordinary movement input is repurposed. SHA-002–SHA-004.
- `ACT-761`: guide the attached monkey along the left
  wall, then move into the reachable upper opening. No separate
  held grip button or displayed stamina reserve is required in the
  observed sequence. SHA-005.

### System Behaviour Genes

- `SYS-036`: gravity carries the avatar down the recess
  after leaving the upper floor. Jumps carry the active
  body to the wall before attachment. SHA-002, SHA-005.
- `SYS-1475`: a local authored teaching exchange adds the
  dance to the retained repertoire. Ending the exchange
  restores control and leaves the move usable. SHA-002.
- `SYS-2096`: resolve a learned ordered phrase only when
  the command inputs occupy successive accepted beat slots.
  Success activates the corresponding replacement body
  in the present scene. SHA-003, SHA-004.
- `SYS-2097`: contact with the compatible vertical face
  in the transformed body enables controlled upward
  traversal. The same surrounding geometry remains in
  place. SHA-005, SHA-006.

### Information Genes

- `INF-192`: the scrolling local view reveals the upper
  edge and corridor as the monkey rises. SHA-006.
- `INF-501`: the repeated first-star or note pulse supplies
  the timing reference. It does not dictate which input to
  enter. SHA-003.
- `INF-672`: the paused reference menu shows the exact
  ordered inputs beside the learned form icon. The same
  menu leaves unavailable entries blank. SHA-002, SHA-003.

### Objective Genes

- `OBJ-385`: learn the alternate traversal form from the
  local guardian, perform it, and reach the upper return
  passage through movement the new body enables. SHA-002, SHA-005.

### Time Genes

- `TIM-003`: fall and jump motion resolve live. The dance
  phase has an advancing beat while it accepts inputs.
  The pause-menu reference is outside the live phrase. SHA-003, SHA-005.

## Reproducible transitions

| Start | Action | Result | Evidence |
| --- | --- | --- | --- |
| Upper corridor with a drop into the guardian recess | Move off the lip and down toward the guardian | The character lands beside the cage and the teaching exchange begins. | W1 32:49–32:57; W2 40:22–40:35 |
| Monkey entry not yet available | Complete the guardian's teaching sequence | A monkey icon now has Down then Right in the Dance Menu. Control returns at the same recess. | P2 pp. 12–14; W1 32:56–33:45; W2 40:30–41:18 |
| Human form after teaching | Enter Dance mode and time Down then Right to consecutive note pulses | The human sprite is replaced by the monkey near the current position. | P2 pp. 14–16; W1 33:45–33:50; W2 41:18–41:23 |
| Monkey at the floor of the recess | Approach and jump to the left wall, then climb | The monkey moves upward along the left face as the view reveals the upper passage. | W1 33:50–33:53; W2 41:23–41:27 |
| Monkey at the upper opening | Steer into the passage | The adjacent corridor loads with the monkey still controllable. | W1 33:53–33:57; W2 41:27–41:31 |

## Strategic and experiential structure

The taught sequence is an input recipe with a timing condition.
Its completion changes traversal, not room geometry. The drop
and return use asymmetric movement: the human falls to the
teacher and the monkey gains vertical contact with the return
wall. The upper passage settles the inspected route.

## Replay and variation

Both traces show Down then Right in the same menu slot and
perform the transformation in the same recess. Their
approaches are not frame-identical, but both travel up the
left wall and return through the upper passage. Neither is a
systematic before-teaching or mistimed-input trial.

## Adjacent systems and history

Later forms bring their own types of traversal. Warp Dances
and talisman attacks are separately identified by the manual.
This record stops before the optional Warp Squid beyond the
upper corridor and the Dribble Fountain boss.

## Normalised genome

- Action: ACT-008, ACT-106, ACT-761.
- System Behaviour: SYS-036, SYS-1475, SYS-2096, SYS-2097.
- Constraint: none.
- Information: INF-192, INF-501, INF-672.
- Objective: OBJ-385.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `770` (`GAME-0001`–`GAME-0770`).
- Exact genome matches: none.
- Tied near matches: `GAME-0755` — The Messenger (`4 / 16 = 0.250000`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [The Messenger (GAME-0755)](the-messenger.md) | ACT-008, INF-192, SYS-036, TIM-003 | Both steer live movement and jumps within a limited side view. The Messenger restores an airborne jump after an eligible attack hit. Shantae learns a timed dance that switches her body, then uses a vertical wall grip to regain a prior ledge. | Near, `0.250000`. |

## Taxonomy impact

Reuse symbolic directional entry, automatic-grip climbing,
local retained teaching, side-view obstacles, recurring beat
feedback and live movement. Record linked but distinct rules
for rhythm-qualified transformation, form-specific surface
attachment, the paused recipe and the return objective.
See [TAXONOMY_CHANGE_513](../../../research/taxonomy-changes/TAXONOMY_CHANGE_513.md).

## Negative results

- The menu displays instructions and does not execute them.
- The note and first star disclose timing without showing
  the next required direction in the live HUD.
- No frame window, locomotion acceleration constant,
  mandatory exact approach path or later persistence proof
  is admitted from the clips.

## Delta summary

Add the first teaching, monkey transformation and return
to the upper corridor in original Game Boy Color Shantae.

## New facts

- The Dribble Fountain guardian teaches the two-direction
  Monkey Dance. The menu records the ordered inputs.
- Correctly timed commands switch to a body with different
  contact and traversal at the same room position.
- The renewed route uses that body's wall grip and ascent
  before ordinary corridor control resumes.

## New genes

SYS-2096, SYS-2097, INF-672 and OBJ-385.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

Two system behaviours, one information rule and one objective.
See [TAXONOMY_CHANGE_513](../../../research/taxonomy-changes/TAXONOMY_CHANGE_513.md).

## New questions

With original controls and a repeatable save, compare
missed-slot reset behaviour and valid wall approach angles.

## Next recommended game

Continue Selection 068 with Shovel Knight Pocket Dungeon,
commercial PlayStation 4 release.

## Why this game

One room shows how a taught input becomes an executable
transformation and changes the player's route through fixed geometry.

## Review status

Reviewed 2026-11-27. The official booklet and two released-game
captures support the qualified transition. The native device,
binary and exact timing tolerance remain unverified.
