---
game_id: GAME-0758
slug: meteos
game_title: "Meteos"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-011
  system:
    - SYS-2072
    - SYS-2073
    - SYS-2074
  constraint:
    - CON-001
  information:
    - INF-001
  objective:
    - OBJ-329
  time:
    - TIM-003
---

# Game: Meteos — carry a stack into space on Anasaze

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Anasaze, the element colours, the first opponent and the timer are
parameters of this match.

## Analysis scope

- Version / ruleset: 2005 commercial Nintendo DS base game, English
  interface, first Star Trip stage on the Straight route at Simple
  difficulty. The selected run encounters Anasaze first. The original
  English cartridge booklet establishes controls and rules. The lead
  capture identifies Nintendo DS and shows the mode and choices. Exact
  playback hardware, region and cartridge revision are unverified.
- Structured analysis target: `PLAT-NINTENDO-DS`; see
  [platform metadata](../../platforms/games.json).
- Entry: begin at the first Anasaze READY/GO with a three-minute
  timer and a single CPU adversary. Work on P1's current field while
  the opponent and the streams of blocks advance.
- Primary decision loop: move a tile within its column to form a
  run of at least three equal tiles. Use the resulting thrust to
  lift the run and its load. If the load is still in reach, a new
  run within it can add thrust. Move tiles past the top to clear
  space and supply the outbound attack. Keep the local stack below
  prolonged top pressure.
- Positive terminal: defeat that opponent and receive the visible
  victory. The route advances toward Freaze afterward. End before
  the second battle begins.
- Negative branch: a lift may fall back if it cannot reach the
  launch boundary. The booklet also describes losing the planet
  when the stack stays too high. The lead match shows the positive
  result before timeout. Timeout adjudication and precise top-out
  intervals are unverified in this packet.
- Included: occupied vertical exchange, ongoing arrivals, matching
  and support, planetary propulsion, outgoing attack storage and
  dispatch, attacker/defender pressure, field visibility and victory.
  The manual covers the optional dispatch control. The capture
  supplies no input trace to identify exactly which attacks used it.
- Excluded: Fusion, unlocked planets, alternate routes and modes,
  items, speed controls, multiplayer, the later stages, and scoping
  the Xbox sequel or a later distribution.
- Direct-play status: no personal execution of the Nintendo DS
  cartridge. The original instruction booklet, Nintendo's release
  material and commercial game witnesses were inspected. Frames
  were reviewed in the background without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MET-001 | The 2005 retail Nintendo DS title supports the Straight Star Trip route. In the witnessed English run the first enemy is Anasaze, after the Straight/Simple selection; the clock starts at 3:00. | Confirmed | Corroborated | High | P1, P2; M1 pp. 18–19; W1 0:13–0:30 |
| MET-002 | One tile can be slid up or down within its column. Adjacent occupied exchange is also available through the cursor and Swap control. A contiguous run of at least three of one type, across a row or column, initiates propulsion. | Confirmed | Corroborated | High | M1 pp. 6–11 and 22–23; W1 0:30–0:35; W2 early Geolyte |
| MET-003 | A live match lifts the matched run and the stack above it. If the lift runs out below the top, it returns toward the floor. The game permits further matches inside an airborne mass, which can raise it again. The booklet lists a planet-specific bottom-layer propulsion bonus for Anasaze. | Confirmed | Corroborated | High | P1, M1 pp. 10–11, 22–23, 26–27, 32–33; W1 0:31–0:35 and 0:46–0:51 |
| MET-004 | The launch boundary and a separate attack gauge distinguish a hop from an ejection. Stored attacks are sent after an interval or through a gauge tap. The witness shows credited ejections and distinct flashes on the opposing planet. Numeric attack and timing formulas are unverified. | Confirmed | Corroborated | High | M1 pp. 12–15; W1 0:31–0:36, 0:56–0:59 and 1:19–1:26 |
| MET-005 | The player can inspect current tiles, empty cells, active thrust and the attack and opponent readouts alongside a match clock. Prolonged top pressure can end the planet's run. At about 1:27 the lead capture shows VICTORY with roughly 1:59 remaining, followed by the Straight route advancing toward Freaze. | Observation | Corroborated | High | M1 pp. 10–15; W1 1:24–1:33 |

## Basic data

- Origin: Q Entertainment and Bandai with Nintendo publishing the
  international Nintendo DS cartridge in 2005.
- Mechanical families: FAM-004 for deliberate matching; FAM-010 for
  arranging the field while new Meteos arrive and both sides advance.
- Evidence checked 27 November 2026.

### Sources and limits

- P1. [Nintendo's original Nintendo DS catalogue entry](https://www.nintendo.com/en-gb/Games/Nintendo-DS/Meteos-271672.html).
  Identifies the commercial release and describes vertical slides, rockets
  and the different gravity of visited planets. Its release date is for Europe.
- P2. [Nintendo of America's contemporary shipping announcement, archived by Nintendo World Report](https://www.nintendoworldreport.com/pr/10635/meteos-ships-to-retailers).
  Establishes commercial Nintendo DS distribution and the development credit.
- M1. [Original English Nintendo DS instruction booklet, mirror](https://romtail.net/wp-content/uploads/2025/06/nintendo-ds-manual-Meteos.pdf).
  Printed pages 10–15 cover moving tiles, ignition, the danger condition,
  the displays and attack dispatch. Pages 18–19 identify the campaign and
  three routes. Pages 22–27 cover interacting launches and propulsion
  bonuses. Pages 32–33 cover Anasaze. Separate Simple match rule settings
  are not applied to the campaign just because its difficulty reads Simple.
- W1. [Patrick So, English Nintendo DS Star Trip recording](https://www.youtube.com/watch?v=pYttfNq9Rok&t=13s).
  Straight/Simple selection at 0:13–0:16, Anasaze introduction and entry
  by about 0:26, short and later sustained launches at 0:31–0:36 and
  0:46–0:59, late credited ejections at 1:21–1:26 and victory at 1:27.
  Sequence continues toward Freaze around 1:33. Frame times are rounded
  video timestamps, without underlying tick or control timing.
- W2. [ChronoCache, English Nintendo DS gameplay](https://www.youtube.com/watch?v=CJPatTfZe3Q).
  Inspected background frames from the early Geolyte section. This
  separate stock match corroborates basic column rearrangement and
  propulsion. Its terrain, timer settings and terminal state are not
  used as evidence for Anasaze in Star Trip.

## Mechanical decomposition

### Action

- `ACT-011`: trade two adjacent occupied positions in a column.
  A continuous touch slide permits selecting and moving a block
  along its column. Horizontal exchanges are unavailable. The
  discrete occupied exchange is the reused rule. MET-002.

### System behaviour

- `SYS-2072`: an eligible matched line ignites and becomes a source
  of upward thrust, moving retained tiles above the matched group.
  Partial ascents return toward the board if they lose upward
  movement below the launch edge. MET-002–MET-004.
- `SYS-2073`: a fresh line arranged inside an already airborne
  group can ignite again. Its added thrust changes what height that
  same mass can reach. Bottom-layer bonuses are a separate planet
  parameter. MET-003.
- `SYS-2074`: tiles counted past the launch boundary supply an
  outgoing attack gauge. Automatic dispatch or the manual gauge
  command transfers accumulated pressure to the opponent's board.
  The hop beforehand earns no ejection credit by itself. MET-004.

### Constraint and information

- `CON-001`: current tile contents occupy a field of fixed
  individually addressable cells, with a defined upper edge.
- `INF-001`: the current local match field is visible, including
  settled tiles and the position of airborne loads. The upper
  screen and gauges show opponent and dispatch feedback. This
  does not disclose the future tile sequence. MET-005.

### Objective and time

- `OBJ-329`: require defeat of the single current stage opponent
  and show victory without a separate exit or pickup. Route
  progression follows the win. MET-005.
- `TIM-003`: accept player rearrangements while tiles arrive,
  the active load moves and the stage clock counts down.
  MET-001, MET-003, MET-005.

## Reproducible transitions

| From | Player decision | Observed or documented successor | Evidence |
| --- | --- | --- | --- |
| Active local stack | Bring matching tiles into a row or column using vertical rearrangement | A matching portion lights and starts lifting part of the stack. In the early sample the lift is visible while the launch count is still zero. | W1 0:30–0:32; M1 pp. 10–11 |
| Live thrust with loaded tiles over the ignition | Work on a still-reachable portion or let the ascent settle | Some lifted tiles are still within the field when the stack returns. The booklet permits a fresh line inside the lifted mass to give it another push. | W1 0:46–0:51; M1 pp. 10–11, 26–27 |
| Higher lift still below the top edge | Raise a large section toward the boundary | Visible ejection changes the launch count and opens space. At about 1:24–1:26 the stack largely clears, with the visible count rising from 120 to 146. | W1 1:23–1:26; M1 pp. 10–15 |
| Outgoing pressure and the active rival | Keep launching while monitoring local height | The opponent's planet flashes and the match shows victory with time remaining; Straight advances to the next planet. A specific individual launch is not identified as the final cause. | W1 1:24–1:33 |

## Strategic and experiential structure

Choose a match by where its thrust starts and which tiles it will
carry. A high load can become part of the next setup if it returns
before crossing the upper edge. Anasaze favours low ignitions
according to its original planet note. There is pressure to clear
space now and build attacks while watching the next incoming tiles.

## Replay and variation

The Straight campaign can choose different first planets. The
route and Simple difficulty are visible in this run. The rule
does not imply that Anasaze is always first or that another
planet has the same thrust, fall rate or bonuses. The record
does not require an exact spawn seed or the recorded playing speed.

## Adjacent systems and history

The original game's docking, item handling, targeting with multiple
opponents, route branching and Fusion resources are separate packets.
Meteos Wars is a separate Xbox 360 product. The recorded P2 planet
status and P1 attack gauges do not expose complete internal match state.

## Normalised genome

- Action: ACT-011.
- System Behaviour: SYS-2072, SYS-2073, SYS-2074.
- Constraint: CON-001.
- Information: INF-001.
- Objective: OBJ-329.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `757` (`GAME-0001`–`GAME-0757`).
- Exact genome matches: none.
- Tied near matches: `GAME-0749` — Panel de Pon (`3 / 15 = 0.200000`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Panel de Pon (GAME-0749)](panel-de-pon.md) | ACT-011, CON-001, INF-001 | Both use adjacent occupied exchanges on a visible, addressed board. The Panel de Pon packet limits the player to one horizontal swap and lets matches clear on contact before gravity drops unsupported panels. This Meteos stage uses vertical exchanges in real time. A match becomes propulsion and can retain usable cargo until it crosses the boundary or falls. | Near, `0.200000`. |

## Taxonomy impact

Reuse five genes and add three system rules. A matched line
causes payload lift, a midair match can add thrust to that payload,
and ejection supplies a separate dispatch gauge. See
[TAXONOMY_CHANGE_501](../../../research/taxonomy-changes/TAXONOMY_CHANGE_501.md).

## Negative results

- Adjacent occupied exchange is reused; it does not imply permission
  to move sideways or that the swap itself must make a match.
- Ordinary chain clears and vertical settling after deletion do not
  describe the distinct thrust and ejection phases.
- An increasing launch counter and a separate opponent defeat are
  observed. No exact credit formula or time-expiry result is inferred.
- Anasaze's propulsion note does not establish equal strength for
  all orientations, routes or planets.

## Delta summary

Add the first Anasaze battle with in-column decisions, support-linked
thrust, optional midair reinforcement, attack dispatch and stage victory.

## New facts

- A matched line can lift unlike blocks without clearing them at ignition.
- Lifting and ejecting are distinct. A new match during ascent can add
  enough thrust to change the outcome of a launch.
- Ejection contributes to competitive pressure through a separate gauge.

## New genes

SYS-2072, SYS-2073 and SYS-2074.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

Three system behaviours. See
[TAXONOMY_CHANGE_501](../../../research/taxonomy-changes/TAXONOMY_CHANGE_501.md).

## Next recommended game

Continue Selection 067 with Shadow Gambit: The Cursed Crew, commercial
Xbox Series X|S.

## Why this game

A successful match begins motion. The player can keep manipulating
the lifted stack before it leaves play or drops back into the field.

## Review status

Reviewed 2026-11-27. The original booklet and lead capture separate
ignition, launch accounting and the final victory. Cartridge revision,
exact opponent internals and timeout settlement remain unverified.
