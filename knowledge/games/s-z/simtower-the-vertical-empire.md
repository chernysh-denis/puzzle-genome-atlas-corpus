---
game_id: GAME-0989
slug: simtower-the-vertical-empire
game_title: "SimTower: The Vertical Empire"
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-1133
    - ACT-1134
  system:
    - SYS-031
  constraint:
    - CON-989
  information:
    - INF-098
    - INF-830
  objective: []
  time:
    - TIM-003
---

# Game: SimTower: The Vertical Empire — Open an elevator stop at an early office

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The first standard elevator can be present in the lobby while an office on
the next floor has no passenger elevator access. Extending the shaft brings
the floor within reach. The stop can then be disabled without moving the shaft.

## Analysis scope

- Version / ruleset: North American commercial Macintosh edition released
  November 1994, `PLAT-CLASSIC-MAC-OS`. Tested the full English
  Macintosh 1.2 build in a browser-hosted Macintosh II emulator running
  System 7.5.3. This is a maintenance version of the full game.
- Entry: a one-star New Tower has a lobby, one office on Floor 2,
  and one standard shaft with its first car at Floor 1. There are no
  built stairs or other passenger lifts serving the office.
- Primary decision loop: extend the shaft by one story. Leave the new
  stop enabled and let the weekday simulation run. Read the cab and office
  state, then compare the same geometry before and after disabling Floor 2.
- Exit: the existing shaft still reaches Floor 2 after confirming the stop
  closure, but the control panel crosses out the stop. Restore the stop and
  verify that its floor number returns.
- Included: endpoint drag, geometrically covered and separately enabled
  landings, automatic passenger service with one cab, office and control
  panel feedback, the loss-of-route warning and live weekday time.
- Excluded: measuring typical commute duration or stress, pricing decisions,
  construction economics, advanced scheduling, additional cars, transfers,
  express and service elevator configurations, star advancement and ports.
- Direct-play status: controlled mouse sequence in emulated Macintosh 1.2,
  with before, after, disabled and restored screen states. Native hardware,
  the exact 1994 launch binary and numerical parity with other editions
  were not checked.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| STW-001 | Maxis published SimTower commercially for Macintosh in the United States in November 1994. R1 uses the English 1.2 Macintosh edition on an emulated Mac II. | Confirmed | Corroborated | High | P1, P3, R1, S1 |
| STW-002 | Installing a standard lift at the lobby initially serves Floor 1 only. Dragging the upper machinery one story upward adds Floor 2 to the same shaft. | Observation | Corroborated | High | P2, R1 |
| STW-003 | In the second weekday, the first cab is shown at Floor 2 with passenger silhouettes. The adjacent office is then inspected as Occupied and the tower population reads six. | Observation | Direct | High | R1 |
| STW-004 | Floor 2 can be disabled separately from the shaft geometry. Attempting to close the indispensable stop warns of losing a key route before asking for confirmation. Confirmation crosses out Floor 2. | Observation | Corroborated | High | P2, R1, S2 |
| STW-005 | Clicking the crossed-out position restores Floor 2 in the same physical shaft. Floor 1 remains the cab’s waiting floor, which the manual describes as ineligible for disabling. | Confirmed | Corroborated | High | P2, R1 |
| STW-006 | Weekday time advances across the operation. Traffic and occupancy observations must be compared at appropriate times, since building access and actual passenger demand are separate. | Observation | Corroborated | High | P2, R1 |

## Basic data

- Release / origin: Yutaka Saitō and OPeNBooK created the original
  Japanese Tower. Maxis published the North American Macintosh release.
- Mechanical family: `FAM-005`, route and network construction.
  A connected vertical segment and its enabled stops provide service
  to a previously uncovered destination.
- Primary sources:
  - **P1** [Maxis annual report, fiscal 1995](https://arbesman.net/maxis_annual_report.pdf#page=17),
    lists the Macintosh release among product introductions.
  - **P2** [Maxis SimTower user manual](https://manuals.plus/m/a433f22aaf4c1fedd7d2cd5fdcf38572160626e08c2d600f073e684e3869ca5f.pdf).
    Printed pages 13–15 describe installation and extension. Pages 38–41
    cover the control panel, enabled stops and warnings. Page 51 describes
    standard passenger service and distinguishes service staff.
  - **P3** [Maxis advertisement, February 1995 Macworld](https://vintageapple.org/macworld/pdf/MacWorld_9502_February_1995.pdf#page=75),
    confirms commercial Macintosh positioning and distinguishes the Power Macintosh update.
- Direct and recorded play:
  - **R1** Controlled run in a fresh headless browser session with muted
    Mini vMac. The preservation host identifies its media as Macintosh
    SimTower 1.2. Use the 640 by 480 System 7.5.3 desktop. Choose New
    Tower, drag a lobby on Floor 1, put one office directly above,
    and install a standard lift under that office. Preserve the view
    around the lift. Move the upper machinery from the first-floor
    span to one floor above using the Finger tool. Observe Floor 2 on
    the shaft, then let the second weekday reach daylight. The cab
    appears level with Floor 2 and its door view shows occupants.
    Inspect the office with the Magnifying Glass and verify Occupied.
    Inspect the shaft, try the Floor 2 entry, confirm the route-loss
    warning, then click the crossed-out row to restore the number.
    No other facilities or routes were changed during this comparison.
  - **R2** [The Rarest Gamer, Macintosh capture](https://www.youtube.com/watch?v=vO2akzjnqg0&t=25s),
    0:25–0:56. A standard shaft is shown across an early office stack,
    with numbered floors and a visible car. At 1:44 the car is at an upper
    office floor. This corroborates the Macintosh presentation, without
    isolating the one-stop intervention or identifying the binary version.
- Supporting sources:
  - **S1** [MobyGames release catalogue](https://www.mobygames.com/game/312/simtower-the-vertical-empire/releases/),
    United States Macintosh release in November 1994 and separate ports.
  - **S2** [Contemporary Macintosh FAQ, December 1995 mirror](https://groups.google.com/g/comp.sys.mac.games/c/-j3C8l5JX2A),
    section 6, distinguishes disabled destinations and restoration of service.
  - **S3** [MacEmu configuration notes](https://macemu.com/run/simtower/),
    lists the preserved 68k build, system version and emulator used
    in R1. This third-party deployment is evidence about the test
    environment and does not establish a current authorised storefront.

## Mechanical decomposition

### Action genes

- `ACT-1133`: drag the existing elevator’s machinery endpoint to
  include another floor in its vertical span.
- `ACT-1134`: change one already covered landing’s service setting.
  Confirm disabling this key route, then re-enable the stop in the same panel.

### System behaviour genes

- `SYS-031`: the cab runs automatically once the route is available.
  Its location and visible passengers change through the live commute;
  the player does not steer it or specify each trip.

### Constraint genes

- `CON-989`: a landing must be inside the physical shaft and enabled
  for passenger service. Geometric coverage persists when the stop is off.
  The waiting floor has protection documented in the manual.

### Information genes

- `INF-098`: the floor numbers, crossing mark and cab location expose
  different parts of current transit state. The office panel independently
  confirms occupancy.
- `INF-830`: an attempted removal of the key landing prompts a warning
  before it changes service. The player can decline or confirm.

### Time genes

- `TIM-003`: time and automatic traffic advance in the live edit view.
  The later daytime state reveals use of the physical route. The
  interval from construction to occupancy was not controlled.

## Reproducible transitions

| Before | Action | Observed resolution | What it establishes | Claim |
| --- | --- | --- | --- | --- |
| One office is built above a lobby-only shaft | Drag the upper machinery one story higher | Floor 2 appears in the shaft and the same car remains at the lobby | Construction of an office and coverage by the lift are separate | STW-002 |
| The car has a route to Floor 2 and the office is still dark at night | Let the next weekday advance | The cab appears at Floor 2 with passengers and the office reads Occupied on inspection | Service is used without a manual cab command | STW-003, STW-006 |
| The operating Floor 2 stop is the only player-built route to the office | Try to deactivate Floor 2 in the elevator panel | The game asks for confirmation and warns of losing an important route | The impact can be seen before committing the change | STW-004 |
| The warning is visible | Confirm, then restore the stop by selecting its row again | A red cross replaces 2 on deactivation. Selecting that row restores 2, with the shaft geometry unchanged | Service is an editable setting inside an existing physical span | STW-004, STW-005 |

## Strategic and experiential structure

- Building upward creates potential destinations. The player still has to
  carry the occupied footprint into a connected service network.
- Extending a shaft and invalidating a stop alter different aspects of
  the route. Their separate controls matter while people are using it.
- A served stop does not imply instant occupancy, a full cab, or a
  shorter wait. Observe a cab and office state over the same working period.

## Replay and variation

- Use the same two-floor geometry with one standard lift and no constructed
  staircase. Compare lift coverage before and after the one-story extension.
- When the office is occupied, compare the same floor with the stop on
  and off, then restore it. Read the warning, floor marker, cab location
  and office status rather than treating the width of the shaft as access.
- A later comparison may add stairs, hold the time of day constant and
  observe route choice. That branch was not executed here.

## Adjacent systems and history

- The office leases and shows demand independently of the car’s assigned
  waiting floor. Long-run rent, rating and the stress formula are outside scope.
- Express service, staff-only lifts and the broader scheduling panel have
  their own rules. They are not inferred from this one-car weekday trace.

## Normalised genome

| Type | Active gene IDs | Scope |
| --- | --- | --- |
| Action | `ACT-1133`, `ACT-1134` | Extend the shaft and edit the enabled landing |
| System behaviour | `SYS-031` | Automatic passenger travel on the operating route |
| Constraint | `CON-989` | Covered floor and enabled stop are both necessary |
| Information | `INF-098`, `INF-830` | Visible service and cab state, plus prospective route-loss warning |
| Objective | none | The chosen check ends before any tower rating objective |
| Time | `TIM-003` | The running weekday advances as traffic uses the new route |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `988` (`GAME-0001`–`GAME-0988`).
- Exact genome matches: none.
- Tied near matches: `GAME-0973` — Bulk Slash (`1 / 10 = 0.100000`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0973` Bulk Slash | `TIM-003` | A live clock also runs during the Saturn stage, where the player steers and attacks targets. SimTower edits a passenger network that serves the office automatically. The match covers only live time. | Near, `0.100000`. |

- New genes: `ACT-1133`, `ACT-1134`, `CON-989`, `INF-830`.
- Classification result: `New gene`.
- Evidence and reasoning: extension changes coverage, toggling changes
  service and the warning guards the latter action. The car reuses the
  existing automatic passenger model.

### Preserved research notes

- New genes: `ACT-1133`, `ACT-1134`, `CON-989`, `INF-830`.
- Classification result: `New gene`.
- Evidence and reasoning: extension changes coverage, toggling changes
  service and the warning guards the latter action. The car reuses the
  existing automatic passenger model.

## Taxonomy impact

- Registry changes: four Active genes and three reused genes.
- Taxonomy-change record: [Taxonomy Change 725](../../../research/taxonomy-changes/TAXONOMY_CHANGE_725.md).
- Candidate terms: shaft span, landing service switch, key route warning.

## Negative results

- The presence of an office above the lobby does not extend the lift.
- Deactivation keeps the shaft and the office in place. The population
  readout remained six across the short toggle sequence, so this test
  does not establish eventual relocation or vacancy.
- No verified combination is a proper subset of the scoped genome.

## Delta summary

Scope: extend a lobby-only Macintosh lift to Floor 2, observe a
passenger stop and toggle that landing without changing the shaft.

## New facts

- [Observation | Corroborated | High] Floor coverage and enabled
  passenger service can change separately. STW-002–STW-005.

## New genes

- [Observation | Corroborated | High] `ACT-1133`, `ACT-1134`, `CON-989`, `INF-830`.

## New combinations

- [Observation | Direct | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_725`.

## New questions

- Does adding a nearby, built staircase suppress the same warning when the
  floor is served by both routes?

## Next recommended game

- [Hypothesis | Limited | Medium] *Dungeons of Eternity*, full Meta Quest release.
- Optimisation criterion: one selected chamber encounter from a tracked grip
  through the first visibly resolved weapon use.
- Expected information gain: separate tracked manipulation, usable weapon
  state and the registered encounter change.
