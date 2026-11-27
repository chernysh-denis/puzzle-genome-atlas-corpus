---
game_id: GAME-0744
slug: warioware-twisted
game_title: "WarioWare: Twisted!"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-955
  system:
    - SYS-1061
    - SYS-1063
    - SYS-2054
  constraint: []
  information:
    - INF-001
  objective:
    - OBJ-007
  time:
    - TIM-003
---

# Game: WarioWare: Twisted! — sweep the razor around the opening jaw

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The jaw, electric razor and visible stubble patches are instance parameters.

## Analysis scope

- Version / ruleset: English North American Game Boy Advance commercial
  cartridge, code AGB-RZWE-USA, released in May 2005. The cartridge's
  rotation sensor is documented by Nintendo. Exact cartridge pressing,
  capture hardware and physical input angles in the witnesses are unverified.
- Structured analysis target: `PLAT-GAME-BOY-ADVANCE` with the original
  cartridge and Story setup in `knowledge/platforms/games.json`.
- Primary decision loop: read the shaving cue and remaining stubble,
  turn the held device in its screen plane like a steering wheel, and
  sweep the razor around the jaw until the visible target is clear.
- Entry and exit: begin on the opening Cutting It Close prompt in
  Wario's Smorgasbord Sampler in Story. Observe the smile and the
  automatic handoff through the clock. Stop at the next prompt.
- Included: visible cue, stock cartridge rotation input, bounded razor
  path, persistent local removal, visible success and immediate course
  handoff. The manual's re-centering advice describes the setup between
  microgames and is not a second action inside this attempt.
- Excluded: numeric duration, failure and life-stock changes, precise
  collision or angle thresholds, later Story slots and boss, Spindex,
  WarioWatch, unlocks and the physical rumble response.
- Potential scoped modules: Spindex repetitions and WarioWatch timer
  changes need separate traces and their own mode-specific rules.
- Direct-play status: no personal cartridge launch. Two attributed
  recordings were inspected using background still frames with audio
  off. One surrounds the viewport with a presentation frame. The clips
  corroborate the in-game transition, with the retail manual providing
  the original input mapping.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| WWT-001 | The North American May 2005 release is the original Game Boy Advance game with a rotation sensor in the cartridge. The retail manual identifies the original code and the opening sampler. | Observation | Corroborated | High | P1 cover, pp. 12–14, 16; P2; P3 |
| WWT-002 | The original turn control is a rotation of the handheld like a steering wheel. The manual describes a fresh center at the start of each microgame. The opening scene presents a shaving cue and an indicated sweep direction. | Observation | Corroborated | High | P1 pp. 10–11, 14; W1 2:58–3:01; W2 3:39–3:41 |
| WWT-003 | The current screen shows a fixed face, the electric razor and remaining stubble around the jaw. The razor sweeps around that jaw and can reverse direction within the same attempt. | Observation | Corroborated | High | W1 3:00–3:02.5; W2 3:40–3:42 |
| WWT-004 | Stubble disappears progressively along the swept path. The already cleared side stays clear while the razor passes along the remaining side. | Observation | Corroborated | High | W1 3:00–3:02.5; W2 3:40.5–3:42.5 |
| WWT-005 | When the visible stubble is gone, the face smiles before the scene leaves the microgame. This is the observed successful local settlement. | Observation | Corroborated | High | W1 3:02.5–3:03.5; W2 3:42.5–3:43.5 |
| WWT-006 | The live task advances automatically from the settled shaving scene through the clock to the next prompt. The traces contain no reliable numeric deadline or quit-on-expiry result for the selected slot. | Observation | Corroborated | High | P1 pp. 14, 16; W1 3:03–3:06; W2 3:43–3:46 |

## Basic data

- Release / origin: Nintendo's English North American Game Boy Advance
  cartridge release in May 2005. The title on the manual is
  WarioWare: Twisted! and the original hardware contains a rotation sensor.
- Mechanical family: FAM-010 for a short, live task that advances into
  the next prompt independently of menu selection.
- Release documentation, checked 2026-11-27:
  - **P1:** [Nintendo’s North American cartridge manual, AGB-RZWE-USA](https://www.videogamemanual.com/gba/WarioWare%20-%20Twisted%21%20%28USA%29.pdf).
    Cover and product code, control guide pp. 10–11, opening sampler
    p. 13, cartridge sensor and re-centering p. 14, Story p. 16.
  - **P2:** [Nintendo’s WarioWare: Snapped! development interview](https://iwataasks.nintendo.com/interviews/ds/dsi/4/0/).
    The footnote corroborates the earlier game's platform and release month.
  - **P3:** [GB Hardware Database original cartridge and sensor board](https://gbhwdb.gekkio.fi/cartridges/AGB-RZWE-0/3615retro-1.html).
    The photographs show an original English cartridge and its sensor board.
- Attributed gameplay traces:
  - **W1:** [Zephiel810, 2:58–3:06](https://www.youtube.com/watch?v=h77eqrAssS4&t=178s).
    Shows `Shave!`, the reversing sweep, the smile after removal,
    the intervening clock and `Lure!`. The surrounding overlay is outside the game view.
  - **W2:** [LongplayArchive, played by Terua, 3:39–3:46](https://www.youtube.com/watch?v=3Cu7EEq8p5U&t=219s).
    The two remaining stubble areas and the direction cues are readable at about
    3:40. The last area goes clear by 3:42.5, with the smile before the clock returns.
- Editorial identifier: [Cutting It Close](https://www.mariowiki.com/Cutting_It_Close)
  corroborates the microgame name and screenshot. Its reported bonus-time
  values for Spindex are outside the scope.
- Claim IDs: WWT-001 to WWT-006.

## Mechanical decomposition

### Action Genes

- ACT-955: physically turn the handheld in its screen plane to steer
  the razor along the anchored arc around the jaw (WWT-002 to WWT-004).

### System Behaviour Genes

- SYS-1061: after the independently cued shaving task settles, the
  course shows the clock and supplies the next short task (WWT-006).
  No assumption is made about choosing later slots.
- SYS-1063: the smile marks the successful local settlement of the
  shaving task before the handoff (WWT-005, WWT-006). Exact failure and
  penalties were not observed for this slot.
- SYS-2054: a passing razor removes individual stubble patches, and
  removed stubble stays gone through the reversal (WWT-003, WWT-004).

### Constraint Genes

None admitted. The visible path bounds this tool. Exact angular limits,
time allowance and failure consequences are unverified.

### Information Genes

- INF-001: cue, shaver and all currently remaining stubble can be read
  in the active view; the visible state shows which area still needs a
  sweep (WWT-002 to WWT-004).

### Objective Genes

- OBJ-007: remove all visible stubble from the jaw within the local
  attempt. After the last patch is removed the face smiles
  (WWT-004, WWT-005).

### Time Genes

- TIM-003: the microgame advances in real time while accepting rotation.
  Success is shown before the automatic clock and next task. The exact
  available time is out of scope (WWT-003 to WWT-006).

## Reproducible transitions

| Before | Action | Deterministic resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| The first sampler task presents `Shave!` and stubble on the jaw | Turn the held device toward one side | The on-screen razor moves along the jaw toward the remaining stubble | Rotation steers the tool arc | WWT-002, WWT-003 |
| One side remains unshaven while the other side has cleared | Reverse the sweep to cross the remaining area | The previous area stays clear while the razor removes the stubble in its new path | The change is local and persists through reversal | WWT-003, WWT-004 |
| The last surviving area lies on the facing side of the jaw | Sweep the razor over the last area | The visible stubble is gone and the face smiles | Completion produces visible local success | WWT-004, WWT-005 |
| The microgame has settled with the visible smile | Let the scene advance | The clock reappears and the next prompt replaces it | The course proceeds without a menu action | WWT-006 |

## Strategic and experiential structure

Track which side of the jaw still has stubble and reverse the turn once
the tool clears its current side. The face remains the pivot for the
short path. A pass becomes useful where it reaches the stubble, and the
clear areas show exactly where another pass is unnecessary.

## Replay and variation

The two attributed successes show different passes through the same
ordered states. Exact starting angle, turn amplitudes and degree of
calibration are not recoverable from the screenshots.

## Adjacent systems and history

The original WarioWare's Crazy Cars likewise settles one brief cue before
the next task. Its jumps use a button. Cutting It Close uses sustained
physical orientation to place a tool along an arc. Tilt-driven stage and
runner controls affect different parts of the game state.

## Normalised genome

- Action: ACT-955.
- System Behaviour: SYS-1061, SYS-1063, SYS-2054.
- Constraint: none admitted.
- Information: INF-001.
- Objective: OBJ-007.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `743` (`GAME-0001`–`GAME-0743`).
- Exact genome matches: none.
- Tied near matches: `GAME-0114` — Peggle Deluxe (`3 / 11 = 0.272727`); `GAME-0465` — Boom Blox (`3 / 11 = 0.272727`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Peggle Deluxe (GAME-0114)](../m-r/peggle-deluxe.md) | INF-001, OBJ-007, TIM-003 | The active task exposes the targets and requires all the designated ones. Peggle uses separate aimed launches and subsequent ricochets with a finite ball stock. The shaving task lets the player keep steering a tool that clears targets immediately along its path. | Near, `0.272727`. |
| [Boom Blox (GAME-0465)](../a-f/boom-blox.md) | INF-001, OBJ-007, TIM-003 | Both expose the remaining targets. Boom Blox uses a motion-controlled throw to disturb a structure and grades the number of throws. Cutting It Close places the razor with a reversible direct turn and ends on removing the visible stubble. | Near, `0.272727`. |

## Taxonomy impact

Separate how physical orientation steers the tool from what the tool
removes. The visible microgame settlement and the course handoff reuse
the existing rules.

## Negative results

- The observed sweep does not change the field slope or steer an avatar.
- The current traces give no exact input threshold or failure penalty.
- The smile identifies success. No numerical score, life debit or bonus
  time is established for this Story slot.

## Delta summary

Add the original Game Boy Advance opening shave, from its visible
instruction to its successful settlement and the next prompt.

## New facts

- The original cartridge's physical turn steers the razor around a
  fixed visible jaw.
- The shaved areas remain clear through reversal. Clearing the last
  visible patch is followed by a smile and a separate course handoff.

## New genes

ACT-955 and SYS-2054.

## New combinations

None. The genome was checked against all 274 verified combinations.

## Taxonomy changes

[Taxonomy Change 489](../../../research/taxonomy-changes/TAXONOMY_CHANGE_489.md)
records the physical turn control and target-by-target tool sweep.

## Next recommended game

Continue Selection 065 with SteamWorld Heist II on Nintendo Switch.
Review the homepage editorial pairs at 745 games.

## Why this game

A small motion-controlled task exposes a clear distinction between
physical steering, local removal and course progression.

## Review status

Reviewed 2026-11-27 for the opening gyro microgame on the English
North American Game Boy Advance release rules. No direct hardware
launch, verified build capture or failure trace.
