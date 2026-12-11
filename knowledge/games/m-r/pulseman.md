---
game_id: GAME-0902
slug: pulseman
game_title: Pulseman
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1064
  system:
    - SYS-2315
    - SYS-2316
  constraint:
    - CON-963
  information:
    - INF-179
    - INF-776
  objective:
    - OBJ-026
  time:
    - TIM-003
---

# Game: Pulseman — the first upper walkway crossing

Use the canonical [vocabulary and signature rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Run until the body is primed, spend that state on a separate diagonal
launch and regain ordinary control over the receiving deck.

## Analysis scope

- Version / ruleset: Sega's original Japanese Mega Drive retail
  cartridge G-4098, July 22, 1994. Ordinary single-player Stage 1:
  Japan, initial city section, default input names from the
  original Japanese booklet.
- Structured analysis target: `PLAT-SEGA-GENESIS`, original Japanese
  Mega Drive commercial cartridge. The registry shares a family
  identity with Genesis; the scoped product is the Japanese edition.
- Primary decision loop: build Sparkling with movement on the raised
  path, preserve it through the approach, then trigger Volteccer
  near the right lip so the diagonal path clears the break before
  the body returns to ordinary movement.
- Entry and exit: begin on the raised purple shutter walkway after
  clearing the preceding street obstacle and reaching its floor.
  Use the first launch shown from its right lip to the blue-brick
  deck with railings. End on the first stable ordinary stride on
  that deck, before the next gap. The witness shows an upper route;
  the record makes no claim of a mandatory route or a void death.
- Included: direct walk, jump and steering; ordinary acceleration
  and the documented Lightning Dash charging alternative, stored
  Sparkling readiness, its visible cue, the distinct launch and
  form change, the unsupported span and landing.
- Excluded: the preceding enemy exchange, reserve attacks as combat
  goals, longer rebound routes, wire riding, damage immunity tests,
  pickups, lower-route and jump-only alternatives, the subsequent
  stage sections, bosses, bonus stages, reissues and glitches.
- Potential scoped modules: test a controlled wall impact and
  launch termination at the same cartridge revision. Compare
  jump, dash and Volteccer from matched positions at the gap.
- Direct-play status: no independent Mega Drive session. W1 shows the
  Japanese ruleset's city geometry and a successful crossing in
  recorded footage. W2 corroborates the opening city and active
  electrical form in a capture attributed to Retro Freak. W1's
  capture hardware, cartridge revision and exact button inputs
  are unknown. The original manual resolves the default controls.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- |
| PUL-001 | Sega lists Pulseman G-4098 for Japanese Mega Drive on July 22, 1994. The scoped city is the first outdoor portion of Stage 1, Japan. | Confirmed | Corroborated | High | P1, P2, W1 02:41–02:58 |
| PUL-002 | Continuing to run produces the sparking ready state. Lightning Dash provides a documented short acceleration route to readiness. The visible sparks are on the moving body. | Observation | Corroborated | High | P2 pp. 10, 13 and 15, P3, W1 03:04–03:07 |
| PUL-003 | The default A input starts Volteccer using the stored state and sends the body diagonally upward in the chosen travel direction. A new power launch needs readiness again. | Observation | Corroborated | High | P2 pp. 11 and 15, P3, S1 |
| PUL-004 | The original manual defines finite unreflected travel and cancellation by a face-button input. Solid contact can alter and prolong an active Volteccer in other routes. The observed crossing does not need a reflection. | Observation | Corroborated | High | P2 p. 11, P3, W1 03:06–03:08 |
| PUL-005 | The witness runs along the purple floor, launches near the right lip, shows a single electric ball above the span, returns to ordinary form in the air and resumes running on the railed deck. Exact activation and end inputs are unavailable. | Observation | Corroborated | High | W1 03:05–03:08, P2 pp. 10–11 |
| PUL-006 | The previous ledge, open break, receiving rail and ordinary body state are visible without a separate route planner. Launch position and travel time limit the reach of the powered crossing. | Observation | Corroborated | High | W1 03:05–03:08, P2 pp. 11 and 14, S1 |
| PUL-007 | Pulseman's later Virtual Console release reduced screen brightness. Its official description corroborates Volteccer rules while the original manual and Japanese footage anchor the scoped edition. | Confirmed | Corroborated | High | P1, P2, P3, W1, W2 |

## Basic data

- Release / origin: Game Freak and Sega. Japanese release,
  July 22, 1994, G-4098.
- Platform: Sega Mega Drive, Japanese retail cartridge. Platform
  evidence uses the publisher's original catalogue.
- Puzzle family: real-time system pressure, `FAM-010`.
- Primary sources:
  - **P1** [Sega Mega Drive catalogue](https://www.sega.jp/history/hard/megadrive/software.html),
    1994 row for July 22 and G-4098.
  - **P2** [Original Japanese instruction booklet scan](https://segaretro.org/images/6/65/Pulseman_md_jp_manual.pdf),
    pages 10–11 and 13–15. Acceleration, Sparkling, Volteccer,
    alternative Lightning Dash, facing technique and charge use.
  - **P3** [Sega's official Pulseman description](https://vc.sega.jp/vc_pulseman/),
    Japanese Virtual Console page, separates the reissue's brightness
    change and corroborates diagonal launch and reflection.
- Secondary sources:
  - **W1** [VICIOGAME Retro Games Mega Drive recording](https://www.youtube.com/watch?v=LPxAJUe3fXs&t=185s),
    Japanese opening text, Stage 1 selection 02:41 and city’s
    upper walkway from 03:05 to 03:08. No controller overlay.
  - **W2** [実況しないにゃんこ Retro Freak capture](https://www.youtube.com/watch?v=KI8hQlDbWrU&t=61s),
    platform and capture method attributed by the uploader. Early
    city and orb form as secondary corroboration, with a different
    route, score and vitality.
  - **S1** [tankMage's walkthrough using the Japanese release](https://retromaggedon.com/index.php/1186-2/),
    default controls, standing charge cue, launching and limited travel.
  - **S2** [TASVideos movement notes](https://tasvideos.org/GameResources/Genesis/Pulseman),
    competing button labels and version-specific internal timing reports.
    Neither overrides the documented default. Its exact timings are not
    used to infer the cause of reversion in W1.
- Claim IDs: PUL-001–PUL-007.

## Mechanical decomposition

### Action Genes

- `ACT-008`: direct side-view navigation on the runway and ordinary
  steering after the powered crossing. Ordinary jumps use the
  player's movement control.
- `ACT-1064`: press the dedicated launch command once the actor has
  charge and is aligned toward the other deck. The input sends the
  avatar itself diagonally upward.
- Parameters: position, runway, charge flag, horizontal direction,
  separate launch command and destination floor.
- Claim IDs: PUL-002, PUL-003, PUL-005 and PUL-006.

### System Behaviour Genes

- `SYS-2315`: sustained acceleration makes the body Sparkling.
  The booklet also supplies a short Lightning Dash method when
  running space is limited. W1 proves readiness on approach and
  does not supply a controller trace of the exact accelerative input.
- `SYS-2316`: Volteccer replaces the body with a moving electric
  orb during a finite burst. When the burst ends or is cancelled,
  the ordinary body returns at its reached position. In W1 it
  returns above the deck before the feet settle.
- Claim IDs: PUL-002–PUL-005.

### Constraint Genes

- `CON-963`: a full Volteccer requires the already charged body.
  Activating it uses the ready state. The booklet also identifies
  Slash Arrow as a competing consumer, documented for distinguishing
  charge use from the launch command.
- Parameters: ready state, consumer, launched form and next charge.
- Claim IDs: PUL-002 and PUL-003.

### Information Genes

- `INF-179`: the scrolling current field exposes the canopy, departure
  lip, clear air and receiving deck. Inspect where the body can
  return to ordinary movement and still have floor beneath it.
- `INF-776`: electricity on the ordinary body signals readiness.
  A bright orb and trail indicate active propulsion. The observed
  restoration to normal form precedes touchdown.
- Claim IDs: PUL-002, PUL-005 and PUL-006.

### Objective Genes

- `OBJ-026`: reach stable ordinary movement on the far walkway.
  This is the verified local route target rather than the overall
  stage clear.
- Claim IDs: PUL-005 and PUL-006.

### Time Genes

- `TIM-003`: live movement and flight continue while the player
  commits near the edge and regains ordinary aerial control. The
  launch window follows spatial progress off the raised runway.
  No overall stage deadline or measured countdown is required.
- Claim IDs: PUL-004–PUL-006.

## Reproducible transitions

| Before | Action or event | Resolved state | Claims |
| --- | --- | --- | --- |
| Ordinary body on the raised shutter walkway | Keep moving right to gain or confirm Sparkling | The retained ready cue is visible during the approach | PUL-002, PUL-005 |
| Ready body near the right lip with space ahead | Press A with the default control mapping while moving toward the right | The ready state is spent and the avatar launches diagonally upward | PUL-003, PUL-005 |
| Orb clears the break beside the receiving edge | Let the burst complete or cancel it when safe | The body returns to its ordinary form at the reached airborne position. W1 does not expose which specified end condition occurred | PUL-004, PUL-005 |
| Ordinary body above the receiving deck | Settle on the deck and continue right | First stable stride on the railed blue walkway completes the fixture | PUL-005, PUL-006 |

A launch spent too early can leave the player short of the far floor.
A reachable ordinary jump or a lower route would be a different
trace. The manual's rebound and wired branches do not appear in
the witnessed crossing.

## Strategic and experiential structure

Movement prepares a resource that remains separate from the later
command. The player judges the horizontal break and next floor,
then uses the charge while there is enough powered travel to clear
the leading edge. Returning to ordinary movement at height is a
distinct condition from actually landing.

## Replay and variation

- Use the visible raised route near the opening of Stage 1 rather than
  the later exchanges near the monitor. In W1, score 200 and zero
  spark balls help identify the trace. Scoring is outside the unit.
- A longer run or the documented shorter dash can supply fresh
  readiness. Test those alternatives separately when matching
  starting position and velocity matter.
- Exact live timing and the outcome of a direct jump across this
  break require controlled input on the scoped version.

## Adjacent systems and history

The original booklet treats ordinary acceleration, Lightning Dash,
Volteccer, Slash Arrow and wired traversal as distinct operations.
The later release description mentions reduced brightness. This
record uses the Japanese original's route and default labels while
using the later manufacturer explanation for corroboration.

## Normalised genome

| Type | Active gene IDs | Candidate genes or parameters |
| --- | --- | --- |
| Action | ACT-008, ACT-1064 | Direct movement and dedicated powered launch |
| System Behaviour | SYS-2315, SYS-2316 | Movement-derived readiness and temporary orb motion |
| Constraint | CON-963 | Stored charge eligibility and one launch spend |
| Information | INF-179, INF-776 | Live terrain and distinct charge and active state cues |
| Objective | OBJ-026 | Arrive and step on the receiving deck |
| Time | TIM-003 | Position and real-time launch opportunity |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `901` (`GAME-0001`–`GAME-0901`).
- Exact genome matches: none.
- Tied near matches: `GAME-0743` — Still Wakes the Deep (`4 / 11 = 0.363636`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Still Wakes the Deep (GAME-0743)](../s-z/still-wakes-the-deep.md) | ACT-008, INF-179, OBJ-026, TIM-003 | Both units inspect the local route, move across a break under live time and settle on the next surface. Still Wakes the Deep holds a contextual committed crossing against a route hazard. Pulseman uses movement to prime a separate launch that changes the body for the airborne leg. | Near, `0.363636`. |

## Taxonomy impact

Reuse four genes and admit five. Separate the movement that earns
readiness, the dedicated launch command, the charge spend, the
temporary moving form and its displayed cues.

## Negative results

- `ACT-856` and `CON-869` describe charging with a held attack
  input and releasing it. Pulseman's readiness comes from movement
  and is used by a separate dedicated command.
- `SYS-1856` describes an active rebound. The manual confirms such a
  branch in Pulseman, and the chosen route is a single direct flight
  without a documented wall contact.
- `SYS-2159` grants charge on contact with a designated course
  surface. The ordinary deck supplies running space in this trace.
- Neither weapon damage nor a forced physics requirement for
  Volteccer is inferred from one successful passage.

## Delta summary

Added a Japanese Mega Drive city crossing that separates movement
charge, manual launch, temporary electrical motion and ordinary landing.

## New facts

- [Observation | Corroborated | High] Qualifying movement charges the
  actor for a separate upward launch (PUL-002–PUL-003).
- [Observation | Corroborated | High] The ordinary body returns before
  stable footing on the receiving platform (PUL-004–PUL-006).

## New genes

- [Observation | Corroborated | High] ACT-1064, SYS-2315, SYS-2316,
  CON-963 and INF-776.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 640](../../../research/taxonomy-changes/TAXONOMY_CHANGE_640.md).

## New questions

- Where are the latest safe launch position and earliest safe reversion
  for the same raised span, tested from a marked approach?
- Under the same version and start position, can an ordinary jump or
  Lightning Dash reach the same walkway without the powered diagonal?

## Next recommended game

- [Hypothesis | Limited | Medium] Severed Steel for Windows.
- Optimisation criterion: follow a launch-based crossing with a
  different live movement system inside a bounded encounter.
- Expected information gain: isolate acrobatic movement, slow time
  and encounter clearance.
- Backlog impact: continue Selection 084 without reordering.

## Why this game

- [Hypothesis | Limited | Medium] A narrow crossing reveals when the
  player can move to prepare a power, then spend it on the body itself.
