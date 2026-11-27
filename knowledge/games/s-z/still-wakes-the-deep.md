---
game_id: GAME-0743
slug: still-wakes-the-deep
game_title: "Still Wakes the Deep"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-954
  system:
    - SYS-2053
  constraint: []
  information:
    - INF-179
  objective:
    - OBJ-026
  time:
    - TIM-003
---

# Game: Still Wakes the Deep — recover the Under Rig beam crossing

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The yellow beam, left trigger and landing are local instance parameters.

## Analysis scope

- Version / ruleset: English Xbox Series X commercial digital base game,
  Xbox product `9N88DFRX8WCJ`, first released on 18 June 2024.
  This scope uses the release-era crossing with the active grip prompt.
  The recordings identify Xbox Series X. Exact installed builds
  and accessibility options are unverified.
- Structured analysis target: `PLAT-XBOX-SERIES` with the Series X
  setup and base-game boundary in `knowledge/platforms/games.json`.
- Primary decision loop: read the narrow exposed crossing, move onto
  the beam, respond to the interruption with the displayed hold, regain
  footing, then keep moving to the far landing.
- Entry and exit: begin on the railed approach to the first narrow
  yellow beam beyond the padlocked gate under Beira D. Stop when Caz
  reaches the far landing and ordinary walking continues on its deck.
- Included: visual beam and landing geometry, first-person movement
  along the beam, the authored jolt and visible hanging state, grip-hold
  prompt and visual progress, restored control and landing.
- Excluded: opening the preceding gate, exact failing input, fall or
  checkpoint penalty, numeric recovery window, repeated-tap supposition,
  later ladder and overhead-rail grips, the flame valve, enemy stealth,
  Story Mode or accessibility comparisons, other platforms and Siren's Rest.
- Potential scoped modules: the later ladder grip and overhead rail
  change handholds. They need separate footage and definitions.
- Direct-play status: no personal Xbox or cloud session. Two attributed
  Xbox Series X recordings were inspected as background still frames
  without audio. Exact installed build and controller telemetry were
  unavailable. The control name comes from the displayed prompt.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SWD-001 | The Chinese Room's base game was released commercially for Xbox Series X and Series S on 18 June 2024. The scoped title is the original digital product, outside its later expansion. | Observation | Corroborated | High | P1, P2, P3 |
| SWD-002 | The railed platform gives onto an unrailed yellow beam above open seawater. The far metal landing is visible as the avatar approaches and steps along the beam. | Observation | Corroborated | High | W1 23:21–23:27, W2 27:03–27:11 |
| SWD-003 | During the normal forward crossing, a jolt interrupts the steady view. Caz is shown holding the same beam from below its top face. The beam remains in place as a support. | Observation | Corroborated | High | W1 23:27–23:30, W2 27:10–27:13 |
| SWD-004 | The slip exposes a hold-to-recover cue with the left trigger icon and a circular grip indicator. Its arc changes during the successful response, giving the player progress feedback without a numeric time. | Observation | Corroborated | High | W1 23:29–23:32, W2 27:11–27:14 |
| SWD-005 | The successful response transitions from hanging back onto the same beam. The view resumes above it, with the destination in front and no reload, teleport or substitute crossing in the successful traces. | Observation | Corroborated | High | W1 23:31–23:34, W2 27:13–27:16 |
| SWD-006 | The player still travels forward after recovering, steps onto the far landing and can walk along its rail. A separate flame hazard is ahead and is not resolved by this recovery. | Observation | Corroborated | High | W1 23:33–23:39, W2 27:14–27:20 |

## Basic data

- Release / origin: The Chinese Room and Secret Mode. The original
  commercial Xbox Series X and Series S digital release dates to
  18 June 2024. Xbox Series X is the analysis target.
- Mechanical family: FAM-010 for an active recovery response during
  traversal over an exposed hazard.
- Release documentation, checked 2026-11-27:
  - **P1:** [Xbox Store base-game listing](https://www.xbox.com/en-US/games/store/still-wakes-the-deep/9N88DFRX8WCJ).
    Identifies the product, platform, release date and language.
  - **P2:** [The Chinese Room release-date announcement](https://www.thechineseroom.co.uk/news/still-wakes-the-deep-release-date-announcement).
    Corroborates the base game's 18 June 2024 release.
  - **P3:** [The Chinese Room game page](https://www.thechineseroom.co.uk/games/still-wakes-the-deep).
    Describes the Beira D setting and identifies Siren's Rest separately.
- Attributed gameplay traces:
  - **W1:** [DayOne / XboxEra, Xbox Series X, 23:21–23:39](https://www.youtube.com/watch?v=YqYaPVPMGwM&t=1401s).
    The close view of the UI gives the control and shows progress,
    the pull-up and subsequent movement on the far platform.
  - **W2:** [Skycaptin5, Xbox Series X, 27:03–27:20](https://www.youtube.com/watch?v=PQA9M5aqV1A&t=1623s).
    Independently follows the same structure from the railed approach
    through the beam interruption and onto the far landing.
- Claim IDs: SWD-001 to SWD-006.

## Mechanical decomposition

### Action Genes

- ACT-008: walk from the approach onto the beam, then move across the
  remaining beam and onto the landing after the grip incident
  (SWD-002, SWD-005, SWD-006).
- ACT-954: sustain the displayed left-trigger input while the recovery
  prompt is active on the interrupted crossing (SWD-003 to SWD-005).

### System Behaviour Genes

- SYS-2053: the jolt interrupts ordinary walking and sets the hanging
  state. Successful response restores control on the same support
  without ending the local route (SWD-003 to SWD-006).

### Constraint Genes

None admitted. The exposed beam bounds ordinary footing, but the observed
successes do not isolate legal balance corrections, release timing or
exact failure and restart rules.

### Information Genes

- INF-179: the visible route shows the narrow beam, open water and far
  landing. During the incident the hanging posture, prompt and grip arc
  make the current action and progress readable (SWD-002 to SWD-006).

### Objective Genes

- OBJ-026: reach the designated far landing with Caz. Recovering grip
  makes the remaining route traversable for the avatar again. A separate
  movement onto the deck is still needed (SWD-005, SWD-006).

### Time Genes

- TIM-003: movement, the jolt and progress during the hold resolve in
  real time. The shown recovery is a live response without an exposed
  numeric deadline (SWD-003 to SWD-005).

## Reproducible transitions

| Before | Action | Deterministic resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Caz stands on the railed approach in front of the yellow beam | Move forward along the beam | The avatar advances over the visible water toward the far metal landing | The beam is the support for this crossing | SWD-002 |
| Caz is partway across | Continue the ordinary approach until the authored jolt | Walking is interrupted into hanging on the same beam, and a grip prompt appears | The support remains even though normal movement is interrupted | SWD-003, SWD-004 |
| The avatar is hanging and the prompt identifies the left trigger | Hold the displayed control through the response | The grip arc advances and Caz pulls back onto the same support | This is a live recovery inside the same traverse | SWD-004, SWD-005 |
| Caz is back on the beam and the far landing remains ahead | Move forward onto the metal landing | Ordinary walking resumes on the far railed deck | Grip recovery and reaching the safe deck are separate events | SWD-005, SWD-006 |

## Strategic and experiential structure

The beam initially makes the route easy to identify and dangerous to cross.
The interruption changes the immediate task from walking to sustaining the
recovery input. The successful hold restores footing without completing the
journey. The player still uses the visible landing to finish the crossing.

## Replay and variation

Both release-era captures show the same ordered sequence of running states.
The amount of time spent walking before and after recovery differs. No
input-rejection trace was used, so hold duration, tolerance and death
recovery remain open.

## Adjacent systems and history

Original [Tomb Raider](tomb-raider-1996.md) supports a manually retained
ledge grip and chosen shimmy or pull-up. The selected Under Rig event begins
after an authored interruption. It provides a recovery through the current
grip and allows ordinary movement after the pull-up.

## Normalised genome

- Action: ACT-008, ACT-954.
- System Behaviour: SYS-2053.
- Constraint: none admitted.
- Information: INF-179.
- Objective: OBJ-026.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `742` (`GAME-0001`–`GAME-0742`).
- Exact genome matches: none.
- Tied near matches: `GAME-0615` — Skate Story (`4 / 11 = 0.363636`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Skate Story (GAME-0615)](skate-story.md) | ACT-008, INF-179, OBJ-026, TIM-003 | Both use visible local cues and live movement to reach a continuation after restoring access. Skate Story teaches an ollie, checks four positions and opens a portal. Under Rig interrupts the current crossing, restores footing on the same beam through a hold and still requires walking to the far deck. | Near, `0.363636`. |

## Taxonomy impact

Admit the prompted hold and the local result separately. Preserve the
distinction from optional manual climbing grips and from a checkpoint
or retained-position return after a settled fall.

## Negative results

- The recovered crossing does not replace or remove the yellow beam.
- Finishing the held response does not itself reach the far landing.
- The two successes do not establish the exact insufficient-input result,
  time tolerance, accessibility variant or failure checkpoint.

## Delta summary

Add the Xbox Series X Under Rig beam crossing from its visible approach
through the hang, active recovery and far-deck arrival.

## New facts

- The yellow beam remains in place during the scripted slip.
- A held action indicated by the left trigger cue restores supported
  control, then the player walks farther to reach the landing.

## New genes

ACT-954 and SYS-2053.

## New combinations

None. No verified combination is a proper subset of this signature.

## Taxonomy changes

[Taxonomy Change 488](../../../research/taxonomy-changes/TAXONOMY_CHANGE_488.md)
records the recovery action and support restoration.

## Next recommended game

Continue Selection 065 with WarioWare: Twisted! on Game Boy Advance.

## Why this game

The transfer from normal walking to a prompted hold and back makes a
small, independently observable traversal recovery.

## Review status

Reviewed 2026-11-27 for the bounded Xbox Series X base-game route.
The sources establish visible control cues and outcomes, with no
direct launch, controller telemetry or independent build verification.
