---
game_id: GAME-0922
slug: towerborne
game_title: "Towerborne"
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-295
  system:
    - SYS-215
    - SYS-407
  constraint: []
  information:
    - INF-179
  objective:
    - OBJ-450
  time:
    - TIM-003
---

# Game: Towerborne — The fight at the Umbra shrine

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Choose lanes and attack openings as the Sentinel while Ryx fights
independently. Clear the shrine encounter and advance the closing
exchange to see the mission result.

## Analysis scope

- Version / ruleset: Towerborne 1.0 full release, Xbox Series X|S,
  26 February 2026. Ordinary solo campaign with the Sentinel selected.
- Structured analysis target: `PLAT-XBOX-SERIES`. The Umbra shrine
  clearing during the fall of the City of Numbers.
- Primary decision loop: read the enemies' positions relative to
  the Sentinel and Ryx. Align the Sentinel's ground lane and engage
  an enemy within the sword's reach. Reposition as either the enemy
  or Ryx moves, and keep clearing hostiles until the closing shrine
  exchange replaces combat.
- Entry and exit: start at the end of the approach dialogue with
  Ryx by the pale arch, just before the first enemies enter the
  clearing. End when the Victory result appears after advancing the
  post-combat shrine exchange. The earlier street fights and the
  next mission are outside this decision loop.
- Included: direct movement along and across lanes, player-initiated
  sword attacks, ordinary hit reactions and enemy removal, the
  independent ally, successive hostile groups, local battle cues
  and the shrine exchange that precedes mission settlement.
- Excluded: class selection itself, exact timing and hitbox data,
  resource formulas, advanced combos and skills, acquiring or
  equipping an Umbra as a separate loadout action, later boss fights,
  progression, replay rewards, co-op, and Xbox Game Preview.
- Potential scoped module: compare the observed Sentinel encounter with
  a single alternate class at the same shrine.
- Direct-play status: no independent Xbox session. Xbox release and
  shared 1.0 rules come from the publisher, Stoic and an Xbox Series
  review. The timestamped transition evidence comes from a launch-window
  recording with keyboard prompts and a corroborating controller trace.
  The latter recording's host platform and exact patch were unverified.
  Xbox-specific bindings, frame counts and loss or restart behaviour
  are outside the conclusions.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| TB-001 | The full Xbox Series console release was available on 26 February 2026. Its reworked opening visits the falling City of Numbers and allows a class choice. The Sentinel uses sword and shield. | Confirmed | Corroborated | High | P1, P2, S1, W1 9:20–9:36 |
| TB-002 | The directly controlled Sentinel can move along the arena and change its depth lane. Weapon contact depends on reaching the live target. The field and ground rings let the player distinguish their own fighter from Ryx as positions change. | Observation | Corroborated | High | S1, W1 7:57–8:47, W2 5:45–6:37 |
| TB-003 | The player initiates sword attacks while opposing fighters also move and attack. Visible weapon contact can damage or displace a target, and defeated foes stop contesting the lane. | Observation | Corroborated | High | P2, S1, W1 8:07–8:47, W2 5:45–6:37 |
| TB-004 | Ryx fights as a distinct authored ally beside the solo player. Ryx can approach or strike a different nearby hostile while the player repositions or attacks. | Observation | Corroborated | High | P2, S1, W1 7:57–8:46, W2 5:45–6:37 |
| TB-005 | The shrine fight continues beyond the first orange creatures. Green spectral fighters take part before the enemy field is cleared. The shrine itself remains a fixture, and striking it is not part of the recorded victory. | Observation | Corroborated | High | W1 7:57–8:46, W2 5:45–6:37 |
| TB-006 | After the fight, the view returns to the arch with Ryx and the revealed small spirit. Advancing that separate scripted exchange leads to Victory and the mission report without a separate exit traversal. | Observation | Corroborated | High | W1 8:56–9:36, W2 6:52–7:26 |

## Basic data

- Release / origin: Stoic's Towerborne, published by Xbox Game Studios.
  Full Xbox Series X|S release on 26 February 2026.
- Mechanical family: `FAM-009`, tactical forecast and counterplay.
  Reposition between live attacking lanes and commit to a strike
  without losing track of the second hostile group.
- Primary sources:
  - **P1** [Xbox Wire full-release announcement](https://news.xbox.com/en-us/2026/02/26/towerborne-launch-full-version-available-now/),
    release date, console availability and solo story play.
  - **P2** [Stoic's launch notes and overview](https://steamcommunity.com/app/2458830/allnews/?l=english),
    23 February 2026 entries on the new prologue, NPC allies, lane
    movement and the range of combat options in version 1.0.
  - **W1** [Launch-window Sentinel recording](https://www.youtube.com/watch?v=3HENHFCP1cg&t=457s),
    posted 2 March 2026. The keyboard prompts identify this as
    corroboration for the shared campaign sequence.
  - **W2** [Controller walkthrough](https://www.youtube.com/watch?v=DiA3uv0LEeI&t=330s),
    posted 28 March 2026. The sampled opening segment independently
    shows the same shrine sequence, with a different weapon silhouette.
- Secondary sources:
  - **S1** [TheXboxHub Xbox Series review](https://www.thexboxhub.com/towerborne-review/),
    confirms the full release's opening with Ryx, combat depth lanes,
    Sentinel armament and attack choices.
- Claim IDs: TB-001–TB-006.

## Mechanical decomposition

### Action Genes

- `ACT-008`: steer the Sentinel into or out of a depth lane and
  close on a reachable target using ordinary direct movement.
- `ACT-295`: commit a live Sentinel attack with a light or heavy
  attack input. No remote target order substitutes for the strike.
- Claim IDs: TB-002–TB-003.

### System Behaviour Genes

- `SYS-215`: resolve committed sword strikes and hostile attacks
  as real-time contacts, reactions, damage and defeat.
- `SYS-407`: Ryx independently closes with and attacks local
  enemies beside the directly controlled Sentinel.
- Claim IDs: TB-003–TB-005.

### Constraint Genes

- None admitted. A separate route lock, stamina cost or exact
  precondition for reinforcement arrival was not isolated.
- Claim IDs: TB-002, TB-005.

### Information Genes

- `INF-179`: the arena view shows the figures' ground
  positions, approaching enemies and the shrine. The Sentinel's
  blue ring is distinct from Ryx's light ring.
- Claim IDs: TB-002, TB-004–TB-005.

### Objective Genes

- `OBJ-450`: clear the shrine's hostile encounter and advance
  the resulting on-site exchange to settle Victory.
- Claim IDs: TB-005–TB-006.

### Time Genes

- `TIM-003`: enemies and Ryx act while the Sentinel is moving or
  attacking. Select the moment to commit a strike as the live
  field changes.
- Claim IDs: TB-002–TB-004.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The Sentinel and Ryx are by the pale arch in the approach exchange | Advance the last line and remain in the clearing | Combat resumes. The first creatures enter the arena around the shrine | TB-005 |
| An enemy and the Sentinel occupy offset ground lanes | Move across the arena depth and into sword reach | The controlled fighter can address that foe with an ordinary attack | TB-002–TB-003 |
| Ryx and the Sentinel have different nearby opponents | Steer or strike with the Sentinel | Ryx continues to approach or attack a local enemy independently | TB-003–TB-004 |
| Orange creatures are in combat or recently defeated | Continue clearing active opponents | Green spectral fighters join the encounter before it settles | TB-005 |
| The last local opponent has fallen | Complete the ensuing exchange at the arch | Victory and then the mission result appear. No exit traversal intervenes | TB-006 |

## Strategic and experiential structure

A position can be close along the horizontal axis and still be
out of a sword's effective lane. Shift across the depth of the
clearing first. Ryx can occupy another opponent while the Sentinel
closes or reacts to the newly arrived fighters. Track combat and
settlement separately: the field clears before the shrine exchange
and the result appears after it.

## Replay and variation

Use version 1.0 solo with the Sentinel. Advance to the pale arch
with Ryx in the City of Numbers opening and finish the dialogue.
Watch the blue and light ground rings through two separate attack
positions. Observe the orange creatures, the spectral fighters and
the return to the arch. Advance the exchange and wait for the
Victory screen. The traces show different timings and equipment.
They do not establish ammunition, invulnerability frames or a
fixed number of foes across every difficulty.

## Adjacent systems and history

Stoic substantially reworked the prologue for the full release.
That update also introduces authored supporting allies in certain
missions. The shrine trace supports one bounded local sequence.
Later Umbra equipment and co-op interactions are separate modules.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-295 | Align the ground lane and commit a controlled strike |
| System Behaviour | SYS-215, SYS-407 | Resolve live combat and Ryx's independent actions |
| Constraint | — | No separate restriction isolated |
| Information | INF-179 | Read fighters, approach lanes and the fixed shrine |
| Objective | OBJ-450 | Clear the fight and complete the local exchange to settle Victory |
| Time | TIM-003 | Act while allies and enemies change the combat state |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `921` (`GAME-0001`–`GAME-0921`).
- Exact genome matches: none.
- Tied near matches: `GAME-0742` — Guardian Heroes (`4 / 9 = 0.444444`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Guardian Heroes (GAME-0742)](../g-l/guardian-heroes.md) | ACT-008, ACT-295, INF-179, TIM-003 | Both scopes require directing strikes and movement against a visible, changing side-view field. Guardian Heroes uses an explicit depth-plane switch and settles its opening escape. Towerborne allows movement across ground lanes, runs Ryx alongside the player and settles the shrine fight after its closing exchange. | Near, `0.444444`. |

## Taxonomy impact

- Add `OBJ-450` for settlement through an exchange after shared
  encounter clearance. See [Taxonomy Change 659](../../../research/taxonomy-changes/TAXONOMY_CHANGE_659.md).
- Reuse six genes. No existing signature or combination changes.

## Negative results

- `OBJ-344` settles the arena at the final defeat. The sampled
  shrine result still follows the separate exchange.
- `OBJ-441` returns to the same practice opponent. The shrine
  exchange involves an existing ally and a revealed subject after
  fighting multiple hostiles.
- `OBJ-414` requires adding a named ally to a selector in the
  successor playable state of the same mission. Ryx is already
  present and the scoped result ends the mission.
- `ACT-953` is a discrete plane switch. The Sentinel lines up
  with the target by directly moving across the ground.
- `SYS-2131` requires a connected hit before the next ground
  attack branch. The footage does not establish that precondition.
- No verified combination is a proper subset of the scoped signature.

## Delta summary

A live companion changes the positioning problem while two
different sets of hostiles occupy the shrine. Clearing the field
returns the player to the arch exchange before the mission settles.

## New facts

- [Observation | Corroborated | High] Ryx can attack separately from
  the directly controlled fighter (TB-004).
- [Observation | Corroborated | High] The local fight leads through a
  separate script-controlled exchange to the mission result (TB-006).

## New genes

- `OBJ-450`: settle a cleared encounter through its required on-site exchange.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] TAXONOMY_CHANGE_659.

## New questions

- What exact attack links are shared between the Sentinel and Ryx
  in this arena, and how do they change on another class?
- Does the authored wave timing change at a different difficulty?

## Next recommended game

- [Hypothesis | Limited | Medium] The Last Express, original MS-DOS.
- Optimisation criterion: follow one time-sensitive episode aboard the train.
- Expected information gain: distinguish live schedule progression from
  a local action that changes the episode's outcome.
- Backlog impact: continue Selection 086 in order.

## Why this game

- [Hypothesis | Limited | Medium] The shrine makes it possible to
  distinguish live lane alignment, an independently fighting ally
  and an explicit post-clear step in one short encounter.
