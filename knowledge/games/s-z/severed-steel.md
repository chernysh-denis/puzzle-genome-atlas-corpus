---
game_id: GAME-0903
slug: severed-steel
game_title: Severed Steel
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-229
  system:
    - SYS-215
    - SYS-755
    - SYS-1845
    - SYS-2317
  constraint: []
  information:
    - INF-179
    - INF-777
  objective:
    - OBJ-438
  time:
    - TIM-003
---

# Game: Severed Steel — Waste Management terminal and hatch

Use the canonical [vocabulary and signature rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
A stunt changes how the game resolves enemy fire. Slow motion is a
separate choice with a visible reserve. In this encounter, the
terminal gives way to a new objective: enter the hatch.

## Analysis scope

- Version / ruleset: commercial Windows release, September 17, 2021.
  Single-player campaign, first Waste Management terminal-and-hatch
  encounter. Interpret the finite-resource rules documented at launch
  for Tempered Steel and Severed Steel. The launch recording does
  not establish its exact build, difficulty or accessibility settings.
- Structured analysis target: `PLAT-WINDOWS-PC`, launch-era Steam
  Windows edition.
- Primary decision loop: in the blue-lit room, choose ordinary or
  protected movement, spend available slow time to adjust an action,
  then continue through the room. The exit objective replaces the
  destruction objective only after the terminal breaks.
- Entry and exit: begin at the tutorial panel immediately before
  entering the room with `Destroy the terminal` displayed. End when the
  avatar reaches the marked white opening and the next scene begins.
- Included: live movement and hits, documented protection against
  enemy bullets during stunts, finite slow-time use and recovery,
  visible slow-time reserve, one terminal destruction and the
  separate hatch traversal.
- Excluded: the preceding weapon-collection lesson, exact movement,
  damage and resource values, exact input timings of the witness,
  weapon economy, explosive or impact immunity, an all-enemy
  requirement, Firefight, modifiers, infinite slow time, later levels,
  patches, ports and persistence across relaunch.
- Potential scoped modules: replay the same room under matched
  difficulty with automatic slow motion off and compare a marked
  dive and an ordinary traversal. Record the input and meter if
  testing the precise start and end of either state.
- Direct-play status: no independent Windows session. Reviewed
  launch-day footage in silent background frames. The tutorial text
  and attributed release descriptions support the rules. No raw
  key record, save/relaunch evidence or executable fingerprint.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SS-001 | The commercial PC release dates to September 17, 2021. The launch rules describe earned recovery and finite slow time on Tempered Steel and Severed Steel, with unlimited slowdown and automatic vitality recovery on Cold Steel. | Confirmed | Corroborated | High | P1, P2, S1 |
| SS-002 | The opening tutorial identifies dive, slide and wall run as stunts during which enemy bullets miss. Its protection is a property of the stunt state, separate from the slowdown setting. | Observation | Corroborated | High | W1 02:06–02:10, S2 |
| SS-003 | The player can use a finite reserve to slow the encounter while still moving and aiming. Eligible defeats refill the reserve on the scoped finite-resource rules. An arc at the reticle represents the capacity. | Observation | Corroborated | High | P2, S1, S2, S3, W1 02:09–02:32 |
| SS-004 | The witness moves across the multi-level room, changes view angle during stunts, lands aimed hits and takes return fire at points in the sequence. The captured frames do not resolve exactly when a protected interval begins or ends. | Observation | Corroborated | High | W1 02:09–02:34, S1, S2 |
| SS-005 | Shortly after the avatar reaches the target console, the console visibly breaks and the mission prompt changes from terminal destruction to entering the hatch. | Observation | Corroborated | High | W1 02:41–02:48 |
| SS-006 | The witness subsequently routes toward the marked overhead opening, approaches it and advances to the next scene. This is a separate arrival after destruction. No independent proof of a clean room, an early hatch attempt or post-relaunch retention. | Observation | Corroborated | High | W1 02:47–02:53, W2 chapter markers |
| SS-007 | Later patch notes changed the duration of some stunts. Exact durations from later footage are not applied to the launch encounter. | Confirmed | Direct | High | P3 |

## Basic data

- Release / origin: Greylock Studio. Commercial Windows release,
  September 17, 2021.
- Platform: Windows PC, Steam release.
- Puzzle family: real-time system pressure, `FAM-010`.
- Primary sources:
  - **P1** [Steam product listing](https://store.steampowered.com/app/1227690/Severed_Steel/),
    official release date, Windows requirements and the division
    between movement, time control and breakable scenery.
  - **P2** [Developer's September 16, 2021 launch announcement](https://store.steampowered.com/news/posts/?enddate=1631820272&feed=steam_community_announcements),
    difficulty descriptions for Cold Steel, Tempered Steel and Severed Steel.
  - **P3** [Published January 2022 patch notes, mirrored on SteamDB](https://steamdb.info/patchnotes/8051010/),
    version boundary for stunt duration changes.
- Secondary sources:
  - **W1** [Indie James's launch-day Windows capture](https://www.youtube.com/watch?v=oNmbHvR4jVM&t=126s),
    tutorial and blue-lit room from 02:06 to 02:53. The prompt
    changes around 02:47 and the cut follows around 02:51.
  - **W2** [Encrypted Duck's later Windows walkthrough](https://www.youtube.com/watch?v=rMcrMlqRNZo&t=214s),
    chapter markers explicitly name Waste Management and its successor, Redhouse.
    Used as corroboration only, without adopting later settings.
  - **S1** [Finger Guns PC release review](https://fingerguns.net/reviews/2021/10/03/severed-steel-review-pc-running-hot/),
    player-set slowdown, the reticle meter and recovery.
  - **S2** [Save or Quit PC release review](https://saveorquit.com/2021/09/28/review-severed-steel/),
    protection during stunts, optional automatic slow motion and
    the player's slowdown control.
  - **S3** [Rapid Reviews UK PC release review](https://www.rapidreviewsuk.com/severed-steel-review/),
    development of pressure, objective prompts and recovery from
    defeating hostiles.
- Claim IDs: SS-001–SS-007.

## Mechanical decomposition

### Action Genes

- `ACT-008`: directly steer through the room and toward the
  currently marked objective.
- `ACT-161`: aim and fire a currently held in-game weapon.
  The same class of commanded action can address a hostile
  or the eligible mission fixture.
- `ACT-229`: choose to use slow time while readiness remains.
  The optional automatic setting is outside the manual-control
  branch. Frames alone cannot identify the activation keypress.
- Claim IDs: SS-002–SS-006.

### System Behaviour Genes

- `SYS-215`: direct hits and hostile responses resolve while the
  room is live. Damage and defeat matter outside the protected
  state.
- `SYS-755`: qualifying damage breaks the designated console and
  visibly replaces the live objective. Exact durability and hit
  count are not established.
- `SYS-1845`: a finite, renewable time reserve slows the live
  scene while the player retains permitted commands.
- `SYS-2317`: game enemy bullets miss during an eligible stunt.
  The tutorial identifies several qualifying moves. Slowing the
  scene alone supplies no documented protection.
- Claim IDs: SS-002–SS-005.

### Constraint Genes

- No standalone constraint added. Stunt eligibility belongs to
  the protection rule, and the required order of terminal and
  hatch belongs to the objective.
- Claim IDs: SS-002, SS-005 and SS-006.

### Information Genes

- `INF-179`: the live field exposes different floors, doorways,
  nearby threats and the marked way out.
- `INF-777`: the arc beside the aiming reticle exposes the
  currently available budget for slow time. It is a different
  quantity from health and from a weapon's current aim accuracy.
- Claim IDs: SS-003–SS-006.

### Objective Genes

- `OBJ-438`: fulfil the destruction objective, then physically
  reach the designated hatch. The second phase is an explicit
  objective update, and the camera advances to the next scene
  after the hatch approach.
- Claim IDs: SS-005 and SS-006.

### Time Genes

- `TIM-003`: the room continues to update during ordinary and
  slowed movement. The player can act throughout the changing
  geometry, rather than queueing moves in a stopped scene.
- Claim IDs: SS-003–SS-006.

## Reproducible transitions

| Before | Action or event | Resolved state | Claims |
| --- | --- | --- | --- |
| Entry corridor with the instruction panel and destruction prompt | Enter the blue-lit room and begin an eligible dive, slide or wall run | Movement changes and enemy bullets miss during the accepted stunt under the tutorial rule | SS-002, SS-004 |
| Active encounter with some slow-time capacity | Use the time control, continue moving or aiming, and resolve an eligible defeat when possible | Scene progression slows while inputs remain usable. Available slow time is spent during use and a defeat can refill it | SS-003, SS-004 |
| Terminal still intact and destruction prompt displayed | Apply eligible in-game damage to the terminal | Fixture visibly breaks and the prompt changes to entering the hatch | SS-005 |
| Hatch objective visible after the terminal event | Approach and enter the marked white opening | The interaction advances play to the next scene | SS-006 |

The recording supplies a successful path. Attempts to reach the
hatch early or to bypass every enemy were not independently tested.

## Strategic and experiential structure

A stunt determines the rule for incoming enemy bullets. The separate
slow-time reserve increases the time available for live adjustment.
The encounter changes what must be reached when the console breaks,
while movement and threat resolution continue in the same space.

## Replay and variation

- Identify the same room by the blue-lit floor edges, tutorial panel
  and the terminal objective. Follow through to the white hatch.
- Keep finite-resource difficulty and the slowdown setting fixed
  when comparing ordinary movement and stunts.
- Test exact protection edges, depletion, recovery size and early
  hatch entry as separate trials with inputs visible.

## Adjacent systems and history

The wider game offers challenge modes, different difficulty
rules, optional automatic slowdown, later abilities and more
destructible objects. This trace uses only the launch campaign
room and its two objective states. Later footage helps label the
boundary but supplies no timing or input assumptions.

## Normalised genome

| Type | Active gene IDs | Candidate genes or parameters |
| --- | --- | --- |
| Action | ACT-008, ACT-161, ACT-229 | Direct movement, aim and strike, separate time control |
| System Behaviour | SYS-215, SYS-755, SYS-1845, SYS-2317 | Combat, fixture damage, finite slow time and protection during stunts |
| Constraint | None | Eligibility and ordering already assigned to system and objective |
| Information | INF-179, INF-777 | Live surroundings and reticle-adjacent remaining time reserve |
| Objective | OBJ-438 | Break the mission fixture, then enter the separate hatch |
| Time | TIM-003 | Continuously advancing encounter with live inputs |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `902` (`GAME-0001`–`GAME-0902`).
- Exact genome matches: none.
- Tied near matches: `GAME-0818` — Minecraft Dungeons II (`5 / 15 = 0.333333`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Minecraft Dungeons II (GAME-0818)](../m-r/minecraft-dungeons-ii.md) | ACT-008, ACT-161, INF-179, SYS-215, TIM-003 | Both sampled encounters have direct live movement, aimed hits and visible local threats. Minecraft Dungeons II checks local hostile clearance. Severed Steel uses stunt protection and renewable time control while advancing from a breakable mission target to a separate hatch approach while the scene continues. | Near, `0.333333`. |

## Taxonomy impact

Reuse eight genes. Add three for the protected stunt interval,
the time-capacity cue and the ordered destruct-then-exit objective.

## Negative results

- `SYS-456` resolves an eligible dodge's protected opening
  interval. The tutorial here applies its bullet-specific rule
  across accepted stunt states including sliding and wall running.
- `INF-303` reports weapon focus which affects shot results.
  This arc reports the remaining ability to slow the scene.
- `CON-402` and `OBJ-029` require clearing a hostile roster.
  The observed prompt instead depends on a designated fixture.
- `OBJ-185` settles the scoped mission by destroying the structure
  itself. Here, entering the hatch remains a separate objective.
- The hatch prompt and successful transition do not establish
  collision behaviour during an early hatch attempt.

## Delta summary

Added a launch-era Windows encounter with separate movement-based
protection, finite slow time and an explicit change of objective.

## New facts

- [Observation | Corroborated | High] Accepted stunts have a
  bullet-specific protection rule distinct from slow time
  (SS-002–SS-004).
- [Observation | Corroborated | High] Breaking the console
  switches the objective to entering the hatch (SS-005–SS-006).

## New genes

- [Observation | Corroborated | High] SYS-2317, INF-777 and OBJ-438.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 641](../../../research/taxonomy-changes/TAXONOMY_CHANGE_641.md).

## New questions

- Does approaching the hatch while the terminal is intact
  initially block entry or merely withhold the completion transition?
- What is the exact in-game start and end of stunt protection in
  a matched launch build with the slowdown setting held fixed?

## Next recommended game

- [Hypothesis | Limited | Medium] Dark Cloud 2 on North American
  PlayStation 2.
- Optimisation criterion: compare a live room and sequential exit with
  the way a different action RPG tracks a resource and its required use.
- Expected information gain: distinguish resource acquisition from the
  corresponding settlement requirement.
- Backlog impact: continue Selection 084 in its approved order.

## Why this game

- [Hypothesis | Limited | Medium] A single scene demonstrates why
  slower time, an accepted acrobatic state and the clearance rule
  should appear separately in the Atlas.
