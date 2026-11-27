---
game_id: GAME-0757
slug: mina-the-hollower
game_title: "Mina the Hollower"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-815
  system:
    - SYS-2071
  constraint:
    - CON-855
  information:
    - INF-179
  objective: []
  time:
    - TIM-003
---

# Game: Mina the Hollower — burrow under the first east fence

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
This crossing is in the Blighted Docks part of Loner's Landing. The
fence, soil and landing pocket are parameters of the route.

## Analysis scope

- Version / ruleset: Nintendo Switch 2 Edition, English commercial
  base game, 2026, version 1.0.2 as shown in the lead recording.
  Single player from a new profile. The witness supplies no controller
  trace. The unit uses the ordinary Burrow and Burrow Jump commands,
  with no dependence on an equipped traversal upgrade.
- Structured analysis target: `PLAT-NINTENDO-SWITCH-2`; see
  [platform metadata](../../platforms/games.json).
- Entry: in Loner's Landing, Blighted Docks, stand on the dry strip
  to the west of the vertical metal fence after the introductory
  boulder and Germlin. The east pocket is visible, with solid ground
  on both sides of the fence and wet patches farther west.
- Primary decision loop: align with the dry approach, hold the jump
  control to burrow, steer east under the intact fence, then release
  once the body is across. Land in the east pocket and resume
  ordinary movement.
- Positive terminal: Mina emerges and has ordinary supported
  control to the east of the same intact fence. End before clearing
  the plants or taking the next northward crossing.
- Negative branch: a surface approach does not pass through the
  fence. A short burrow bounds the time to cross. The witnesses do
  not exhaust the duration while directly beneath the fence, so
  the forced-emergence position in that case is unverified.
- Included: direct steering, the short underground movement state,
  different collision at the fence by depth, return through a jump,
  landing and visible route feedback. The incidental Bones count
  change does not determine the crossing and is not analysed.
- Excluded: the preceding boulder and enemy as part of this
  transition, the next fence and later rooms, weapon upgrades,
  shield behavior, wall burrowing, standing water, buried pickups
  as a separate task, underwater swimming, manual movement
  modifiers, demo rules, and later versions' extreme jump distances.
- Direct-play status: no personal execution of the Switch 2 build.
  The lead commercial Switch 2 capture, its on-screen instructions,
  the publisher's description and an independent walkthrough were
  inspected. Frames were reviewed in the background without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MINA-001 | The commercial Nintendo Switch 2 Edition released on 29 May 2026. The lead English capture shows version 1.0.2 at the options screen and a new game. | Confirmed | Corroborated | High | P1, P2; W1 2:12–3:12 |
| MINA-002 | Holding the Jump control starts the brief Burrow state. The state allows rapid ground travel below the surface on eligible coordinates. | Confirmed | Corroborated | High | P2, M1; W1 11:05–11:07 and 11:42.6–11:43.2 |
| MINA-003 | Dry earth on both sides of the first east metal fence is traversably joined while burrowed. The fence remains standing after the crossing. | Observation | Corroborated | High | M1; W1 11:40–11:44; W2 6:14.75–6:16.75 |
| MINA-004 | Releasing Jump while burrowed commands Burrow Jump. The witnessed emergence on the east side is followed by supported movement. The manual distinguishes the resulting jump from a standard jump by its larger reach. | Confirmed | Corroborated | High | M1; W1 11:43.2–11:44; W2 6:15.75–6:17 |
| MINA-005 | The field exposes the fence and landing pocket together, while a moving earth effect and reappearing body distinguish below-ground travel and emergence. The route does not require a wall, fence or floor to be destroyed. | Observation | Corroborated | High | W1 11:42–11:44; W2 6:15–6:17 |

## Basic data

- Developer and publisher: Yacht Club Games.
- Commercial product: Mina the Hollower, Nintendo Switch 2 Edition.
  Release date: 29 May 2026. Scope build: 1.0.2 shown in W1.
- Location: Loner's Landing, Blighted Docks, after the shipwreck.
  Evidence checked 27 November 2026.

### Sources and limits

- P1. [Nintendo's commercial Switch 2 listing](https://www.nintendo.com/us/store/products/mina-the-hollower-nintendo-switch-2-edition-switch-2/).
  Confirms the edition, English language, player count and release date.
- P2. [Yacht Club Games' product page](https://www.yachtclubgames.com/games/mina-the-hollower/).
  The developer identifies burrowing beneath hazards as a navigation
  rule. The product description is not a measurement of this crossing.
- M1. [Burrow and Burrow Jump in the game's manual, transcribed](https://meowdb.com/db/mina-the-hollower/manual/burrow)
  and [the fence instruction from the same manual](https://minathehollower.wiki.gg/wiki/Manual).
  The published in-game instruction as reproduced by the two archives
  establishes the hold, short duration and release meanings. Use W1
  for the Switch button and actual route. No independent Switch 2
  binary verification follows from the transcription.
- W1. [justonegamr, launch-day Nintendo Switch 2 Edition play](https://www.youtube.com/watch?v=kcUo3xykqY8&t=700s).
  Publisher-provided code, platform attributed by the recorder, English
  options and version visible at 2:20. Cappy identifies holding B to
  burrow at 11:05–11:07. The intact east-fence crossing is at 11:42–11:44.
- W2. [IGN Guides, prologue walkthrough](https://www.youtube.com/watch?v=9SXvEQPSAUo&t=374s).
  The independent trace repeats the intact east-fence crossing at
  6:15–6:17. Hardware and build are not attributed in the video description,
  so W2 corroborates the route rather than the Switch 2 version.
- P3. [Yacht Club Games' update notes](https://www.yachtclubgames.com/blog/mina-the-hollower-update-notes/).
  A later revision lists a long-jump fix. Do not backdate numerical
  jump range or claim release-build parity with later versions.

## Mechanical decomposition

### Actions

- `ACT-008`: direct the persistent body on the west approach and
  steer east as it changes depth. Resume local movement from supported
  ground on the far side. MINA-002–MINA-004.
- `ACT-815`: on eligible ground, issue the depth-changing command
  and choose an emergence position after lateral movement below.
  The documented hold and release are this game's input parameters.
  MINA-002–MINA-004.

### System behaviour

- `SYS-2071`: holding the jump command admits a short underground
  locomotion state on suitable ground. Releasing it while in the
  state launches a higher-reach Burrow Jump. The witnessed launch
  emerges past the fence and settles back on solid ground. The
  available duration is short. No exact charge or displacement
  limit is inferred. MINA-002–MINA-004.

### Constraints and information

- `CON-855`: the same fence coordinates block ordinary surface
  travel but admit the aligned underground route. Both entry
  and exit use the local soil surface. The supported pocket
  is not reached by moving the fence itself. MINA-003.
- `INF-179`: the player can see the fence, dry approach, landing
  pocket and active movement cue in the current field. Dust and
  the body reappearance distinguish burrowed movement and the
  return to normal control. MINA-005.

### Objectives and time

- No separate stage-clear objective settles at this local arrival.
- `TIM-003`: make directional and release decisions while the
  temporary burrow remains live. An unlimited waiting state
  while below the fence is not an option in the described rule.
  MINA-002–MINA-004.

## Reproducible transitions

| From | Player action | Observed successor | Evidence |
| --- | --- | --- | --- |
| Dry west strip with surface control | Approach the intact vertical fence from the west | The direct surface route remains blocked | W1 11:40–11:42.6; M1 fence instruction |
| Near the fence on dry soil | Hold Jump and direct east | The visible body yields to a moving soil effect, initially on the west side | W1 11:42.6–11:43; W2 6:15–6:15.5; MINA-002 |
| In Burrow beside the fence | Continue east while below the surface | The soil effect passes through the fence's projected position. The fence remains in place | W1 11:43–11:43.4; W2 6:15.25–6:16 |
| Beyond the fence on viable soil | Release Jump while burrowed and settle on the east side | Mina returns above ground and moves in the east pocket. The fence is still intact | W1 11:43.4–11:44; W2 6:15.75–6:17; MINA-004 |

## Strategic and experiential structure

The obvious line on the screen exists only for the underground movement
state. Start close enough to the fence to finish the pass inside the
short burrow, but finish on the far side where there is a usable
landing. The important operation is a reversible change to the body,
with the obstacle and its surface function intact after the crossing.

## Replay and variation

Both captures approach the same fence, change depth, cross and emerge
on the east side. The exact paths through the pocket differ. No
measured per-frame reach, deadline, forced surface location, failed
jump cost or reward from destroying the fence was established.

## Adjacent systems and history

The Spark Generator campaign, weapon choices and island
tools are outside the chosen passage. The early Cappy dialogue
mentions burrowing to grab objects, but the boulder behavior is
not a prerequisite of the state transition at the selected fence.
The patch history makes exact jump distances version-sensitive.

## Normalised genome

- Action: ACT-008, ACT-815.
- System Behaviour: SYS-2071.
- Constraint: CON-855.
- Information: INF-179.
- Objective: none separately isolated.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `756` (`GAME-0001`–`GAME-0756`).
- Exact genome matches: none.
- Tied near matches: `GAME-0614` — Mole Mania (`5 / 11 = 0.454545`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Mole Mania (GAME-0614)](mole-mania.md) | ACT-008, ACT-815, CON-855, INF-179, TIM-003 | Both use coordinate-aligned depth to pass an intact obstruction. Mole Mania chooses entry and exit sites on two persistent room layouts to reposition around a required surface ball. Mina's short held burrow can terminate in a release-triggered launch and grants a crossing without repositioning a prop. | Near, `0.454545`. |

## Taxonomy impact

Reuse five definitions and add one system rule for the connection
between temporary depth and a release-triggered longer jump. It is
distinct from the action that chooses depth, the fence's
permeability and the view of the current route. See
[TAXONOMY_CHANGE_500](../../../research/taxonomy-changes/TAXONOMY_CHANGE_500.md).

## Negative results

- The fence does not have to be opened or removed. No persistent
  excavated route or object inventory is produced by the crossing.
- The temporary underground state does not establish passage
  through every obstacle or an absence of all damage.
- The witness does not include a measured failure timing or an
  exact maximum jump range.
- The release is a route into ordinary play on the far side,
  without a generator award, stage clear or score threshold.

## Delta summary

Add the first east-fence crossing, grounded entry, temporary
burrow, depth-dependent obstruction and the release back to supported
travel on the far side.

## New facts

- The dry route connects across the same fence in the burrow state.
- Both traces return to above-ground movement on the east side
  with the fence still present.

## New genes

SYS-2071.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

One system behaviour. See
[TAXONOMY_CHANGE_500](../../../research/taxonomy-changes/TAXONOMY_CHANGE_500.md).

## Next recommended game

Continue Selection 067 with Meteos on the original commercial
Nintendo DS cartridge.

## Why this game

A brief change of depth changes which visible obstruction is
passable, while the return to the surface supplies a second kind
of movement for the same held control.

## Review status

Reviewed 2026-11-27. The commercial lead trace and the independent
walkthrough agree on the movement states and intact fence. Exact
timing, forced emergence and build-to-build parity remain out of scope.
