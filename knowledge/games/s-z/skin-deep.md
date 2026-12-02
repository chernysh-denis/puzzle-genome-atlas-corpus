---
game_id: GAME-0810
slug: skin-deep
game_title: Skin Deep
analysis_status: reviewed
reviewed: 2026-12-02
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-341
    - ACT-995
    - ACT-996
  system:
    - SYS-063
    - SYS-916
    - SYS-2168
    - SYS-2169
    - SYS-2170
  constraint:
    - CON-925
  information:
    - INF-179
    - INF-699
  objective:
    - OBJ-400
  time:
    - TIM-003
---

# Game: Skin Deep — Periwinkle first rescue

## Analysis scope

- Version / ruleset: commercial English Windows Steam base game
  (app 301280), April 30, 2025 release; bounded to the early May
  retail encounter documented before Update01. SteamDB records
  launch build 18258534. The recordings do not show their exact
  installed manifests or accessibility settings. No equivalence
  across later builds is assumed.
- Structured analysis target: Periwinkle, the Laundromat Barge.
  Begin at the black pepper dispenser near Lost and Found with
  the crew counter at zero of two. End at the release of Dusty,
  the first recorded rescue, by the Lobby airlock. This is one
  local objective and leaves the ship's second captive and
  extraction outside the scope.
- Primary decision loop: take and use a portable prop, assess the
  stimulus and guard response, use the radio to call off an
  eligible search, and choose where to create the next pepper
  cloud. Exploit the guard's stun window, manage the separated
  recovery object, then use a Cat Key at the captive's cage.
- Local success: the cage releases Dusty and the crew tally
  advances from zero of two to one of two. The selected route
  includes clearing a self-caused alert and removing Walter's
  Skullsaver; the rescue does not itself require those actions
  as universal prerequisites.
- Loss boundary: getting heard can trigger the combat alert
  without terminating the attempt. Letting an intact Skullsaver
  reach a working regeneration point can return that pirate.
  Player death, regeneration, checkpoint restoration and exact
  damage or battery capacities were not isolated.
- Included: the pepper container and cloud, the exposed actor
  reaction, local Interest Point and alert, radio search closure,
  the nearby response at the Bridge, pounce and brief control,
  trash chute disposal and the first Cat Key and cage.
- Excluded: the first pod's deployment, exact sound radii and
  priorities, visibility formulae, prop placement automation,
  duct dust, decompression, later reinforcement, the second cat
  and extraction, alternate hacking, replay modes and the demo.
- Direct-play status: no own Steam play session, executable
  inspection or controller capture. Two early full-game route
  recordings show the encounter. A post-release developer
  account and subsequently published source are used to explain
  corroborated transitions, with no claim that the public
  source is the retail binary. Frames were inspected in the
  background without sound.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SD-001 | The full Windows Steam base game launched April 30, 2025. The analysed ship is the early retail Periwinkle. | Observation | Corroborated | High | P1, P2, D1, W1, W2 |
| SD-002 | The carried pepper container can create a local cloud. Nina's exposure fills the sneeze indicator and can emit a noise. On a pirate the cloud can produce a temporary stun with a pounce opportunity. | Observation | Corroborated | High | C1, C2, W1, W2 |
| SD-003 | The sneeze generates a local stimulus. Gladys is credited with hearing it and starting the combat alert in W1. A separate impact is attributed to Walter's hearing in W2. | Observation | Corroborated | High | P3, C2, W1, W2 |
| SD-004 | Using the carried radio in the observed alert calls off the search. An active alert, charge and no unit on the nearby radar delimit that route in the explanatory source. The branch does not release a captive. | Observation | Corroborated | High | C3, W1 |
| SD-005 | Walter's stun permits a pounce and limited rider control. His body's defeat produces a Skullsaver. Disposal at an enabled trash chute is recorded separately as permanent elimination during the encounter. | Observation | Corroborated | High | P2, C4, W1, W2 |
| SD-006 | Taking a Cat Key into carried state and using the nearby cage opens it, spends the key and credits Dusty once. One more captive remains. | Observation | Corroborated | High | C5, W1 |
| SD-007 | The live notice log keeps the cloud, heard stimulus, listener, alert or elimination and rescue distinct. The alert and objective readouts remain separate. | Observation | Corroborated | High | P3, W1, W2 |

## Basic data

- Developer: Blendo Games. Publisher: Annapurna Interactive.
- Platform: `PLAT-WINDOWS-PC`, English Steam base game, app
  301280. Early May retail rules for the selected encounter.
- Families: tactical forecast and counterplay (`FAM-009`) and
  ordered dependency sequencing (`FAM-017`).

### Sources and limits

- P1 — [Commercial Steam listing](https://store.steampowered.com/app/301280/Skin_Deep/).
  Product, Windows requirements, credits and release date.
- P2 — [Blendo's launch announcement and news feed](https://steamcommunity.com/app/301280/allnews/).
  Distinguishes the commercial launch from the demo and identifies
  the dated update boundary. Later notes clarify disposable
  chute visuals and acknowledge fixes in other situations.
- P3 — [Blendo's Enemy Brains design account](https://www.blendogames.com/news/post/2025-07-07-skindeepenemybrains/).
  Describes typed local Interest Points and audible investigation.
  Nearby units must perceive the stimulus. The post's general
  rules do not identify W1's patrol geometry or exact distances.
- D1 — [Distribution observation for launch build 18258534](https://steamdb.info/patchnotes/18258534/).
  Associates the full release with the build independently of
  the captured installations.
- C1 — [Published source, carried pepper behavior](https://github.com/blendogames/SkinDeep/blob/04840ea158128d2e33f4bc95af825604d4a53c59/d3xp/bc_pepperbag.cpp#L56-L112).
  Separate interactions can create the same local pepper effect.
- C2 — [Published source, player sneeze](https://github.com/blendogames/SkinDeep/blob/04840ea158128d2e33f4bc95af825604d4a53c59/d3xp/Player.cpp#L29100-L29151).
  The player sneeze emits an Interest Point at the current
  position. Affirms the event seen in W1.
- C3 — [Published source, radio battery and interaction](https://github.com/blendogames/SkinDeep/blob/04840ea158128d2e33f4bc95af825604d4a53c59/d3xp/bc_walkietalkie.cpp#L152-L254).
  The normal search-ending branch checks the active state,
  nearby radar count and battery. A distinct scheduled check-in
  branch is outside the encounter.
- C4 — [Published source, Skullsaver movement and return](https://github.com/blendogames/SkinDeep/blob/04840ea158128d2e33f4bc95af825604d4a53c59/d3xp/bc_skullsaver.cpp#L537-L720).
  The retained recovery object can travel to a valid point and
  restore the enemy. The trace shows disposal before return.
- C5 — [Published source, Cat Key requirement and cage settlement](https://github.com/blendogames/SkinDeep/blob/04840ea158128d2e33f4bc95af825604d4a53c59/d3xp/bc_catcage.cpp#L801-L865).
  The interaction checks the inventory requirement before releasing
  the captive. W1 shows the actual decrement and tally.
- C0 — [Public source release and scope](https://blendogames.com/news/post/2025-06-26-skindeepsourcecode/).
  C1–C5 are a read-only examination of the published implementation
  at the linked commit. Gameplay transitions are matched against
  W1 and W2; no commercial assets or map data were redistributed.
- W1 — [fgw's early retail Periwinkle run](https://www.youtube.com/watch?v=rlKFDOybxPQ&t=743s),
  published May 14, 2025, with later campaign chapters. At
  12:23–12:28 the dispenser route brings the pepper into hand.
  At 12:30–12:33 the visible order is pepper cloud, sneeze, Gladys
  hearing and combat alert. Gladys is off the player camera during
  the alert initiation, so her travel path is unspecified. At
  12:52–12:55 the held radio reports that the search ended and
  the display becomes Clear with zero captives freed. At
  13:51–13:54 pepper in the Bridge approach stuns Walter and
  offers Pounce. At 13:54–14:04 rider control ends in his body's
  defeat. At 14:05–14:12 the chute network is unlocked, his
  recovery object is fed into a blue trash chute, and permanent
  removal is credited. At 14:14–14:21 the counter key enters a
  carried slot and is spent at Dusty's cage. The tally becomes
  one of two.
- W2 — [4 AM Culture's independent early retail Periwinkle run](https://www.youtube.com/watch?v=EDp-UU6NhE8&t=1790s),
  published May 9, 2025. At 29:58–30:10 the Bridge approach
  shows an impact that Walter hears, a pepper effect and the
  stun, followed by mounted control. The player then carries the
  separated Skullsaver toward the airlock route at 30:22–30:40.
  This is a different ordering; the footage does not prove that
  the two recordings run the same binary.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Directly navigate the waiting room, stairwell
  and Lobby while adjusting distance from the cloud and pirates.
  SD-002–SD-005.
- `ACT-341` — Address the dispenser, network switch, chute,
  free key or cage and commit its contextual interaction.
  SD-002, SD-005–SD-006.
- `ACT-995` — Use the held irritant container to place a local
  cloud without requiring a throw or a direct hit. SD-002.
- `ACT-996` — Activate the held radio to stop the current
  hostile search when it is eligible. SD-004.

### System Behaviour Genes

- `SYS-063` — Carry the separate Cat Key from the counter to the
  compatible cage; the release interaction uses the key from
  inventory. SD-006.
- `SYS-916` — Capitalize on the stun by pouncing onto Walter.
  The brief rider state gives movement and impact opportunities
  through that opponent. SD-005.
- `SYS-2168` — Apply a local irritant to each exposed actor under
  its own rule. The player builds sneeze pressure and can emit
  a noise; an exposed pirate can become briefly stunned. SD-002.
- `SYS-2169` — Register a local, typed disturbance that an
  eligible pirate can hear separately from sight. The resulting
  response can escalate the shared alert. SD-003.
- `SYS-2170` — Leave enemy recovery available through a separate
  world object after body defeat. Remove the recovery object
  through the chute to settle the elimination. SD-005.

### Constraint Genes

- `CON-925` — Search cancellation requires an active alert, a
  usable radio charge and no nearby responding unit on the radio
  display. This is the bounded search-ending branch. SD-004.

### Information Genes

- `INF-179` — The field exposes the dispenser, carried item,
  doorway, stunned guard, key and captive's fixture. SD-002,
  SD-005–SD-006.
- `INF-699` — The event log exposes the causal emitter, perceived
  stimulus, listener and consequent change. Alert and crew tally
  separately expose their current values. SD-003, SD-007.

### Objective Genes

- `OBJ-400` — Release a named captive from its cage and retain
  that member's credit against the ship's crew count. A partial
  tally leaves the remaining rescue live. SD-006.

### Time Genes

- `TIM-003` — Live exposure, alert and stun advance while
  movement and tool use remain possible. The player moves before
  the stun window expires. SD-002–SD-005.

## Reproducible transitions

| Current state | Operation | Next state or check | Evidence |
| --- | --- | --- | --- |
| Periwinkle waiting room near Lost and Found, crew zero of two. | Take pepper from the dispenser. Use it where the player remains in its local cloud. | The sneeze indicator fills. The event log attributes the sneeze's sound to Gladys's perception, and a combat alert begins. | SD-002–SD-003, W1 12:23–12:33 |
| Alert active and the radio can be selected in the nearby waiting area. | Take the radio and invoke its search-ending action with no nearby unit registered. | Clear replaces Combat. The objective remains zero of two. | SD-004, W1 12:48–12:55 |
| Walter approaches around the Bridge stairwell. | Place pepper near him and pounce while the stun prompt remains available. | The target changes to Stunned and the player rides him briefly before his body's defeat. | SD-002, SD-005, W1 13:51–14:04, W2 29:58–30:16 |
| A separated Skullsaver remains in the scene. | Enable the chutes via the Lobby switch and send that object down a chute. | The ship reports the unlocked network, and Walter's elimination is acknowledged after disposal. | SD-005, W1 14:05–14:12 |
| The counter key is within reach, and Dusty's cage is still locked. | Take the Cat Key and interact at the cage with the key available. | The key leaves the carried row, Dusty is credited and the tally becomes one of two. Stop here. | SD-006–SD-007, W1 14:14–14:21 |

## Strategic and experiential structure

- The same held item changes the options of either actor standing
  in its cloud. Position the cloud so the nearby enemy is exposed
  while the player can leave the affected area.
- A noisy stimulus and the ultimate rescue are different
  transitions. The radio can remove an eligible alert without
  resolving a cage. Pouncing converts a short status window into
  brief control, and subdued and permanently removed are separate.
- A key and a rescued member are accounted separately. Possession of
  the key leaves the objective unchanged until the local release.

## Replay and variation

- W1 includes an early self-exposure and radio correction. W2
  varies the Bridge approach and uses an impact as a separate
  stimulus. Both expose a temporary opportunity around Walter.
- The developer's design notes allow other noise, smell and sight
  sources to create a stimulus. The scoped record reconstructs the
  shown noise and alert rather than claiming complete priority or
  pathfinding coverage.

## Adjacent systems and history

- The objective display promises the remaining crew task. The
  mission exit, alternative key recovery, automatic radio
  check-ins and salvage or decompression systems are separate.
- The patch history supplies release context. No demo or update
  equivalence, patrol timings, or advanced enemy priorities are
  included as established facts for the scope.

## Normalised genome

| Type | Genes |
| --- | --- |
| Action | `ACT-008`, `ACT-341`, `ACT-995`, `ACT-996` |
| System behaviour | `SYS-063`, `SYS-916`, `SYS-2168`, `SYS-2169`, `SYS-2170` |
| Constraint | `CON-925` |
| Information | `INF-179`, `INF-699` |
| Objective | `OBJ-400` |
| Time | `TIM-003` |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `809` (`GAME-0001`–`GAME-0809`).
- Exact genome matches: none.
- Tied near matches: `GAME-0615` — Skate Story (`4 / 19 = 0.210526`).
- Supported combination subsets: none.
- Scan date: 2026-12-02.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0615` — Skate Story | Both use direct locomotion, visible local geometry and a stateful fixture interaction while time continues. | Skate Story directly steers its board and times ollies at crests to open a route. Skin Deep makes a local stimulus, handles the guard's response and spends a carried key to credit one captive. | Near, `4 / 19 = 0.210526` |

## Taxonomy impact

- Reuse six definitions and add eight. The new entries separate
  the emitted cloud, exposure, perceived noise, the eligible radio
  response, recovery-object handling, event readouts and captive
  credit. Prior signatures and verified combinations are retained.

## Delta summary

## New facts

- [Observation | Corroborated | High] The same pepper cloud can
  put Nina in an unwanted alert and open Walter's temporary
  pounce window.
- [Observation | Corroborated | High] The first rescue credits a
  named crew member after a separate inventory action.

## New genes

- `ACT-995`, `ACT-996`, `CON-925`, `INF-699`, `OBJ-400`,
  `SYS-2168`, `SYS-2169`, `SYS-2170`.

## New combinations

- None supported by the verified combination scan.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_550` records
  boundaries against harmless lures, perpetual alert, ordinary
  checkpoints and full-mission rescue/extraction.

## Negative results

- [Observation | Limited | High] The alert evidence does not
  establish the first listener's exact patrol route or maximum
  hearing radius. Alert does not imply that the guard saw Nina.
- [Observation | Limited | High] The flow does not establish a
  mandatory kill before the cage or prove every launch build
  applies later implementation details.

## Follow-up

- Continue [Selection 073](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_073.md)
  with Mario & Luigi: Partners in Time on Nintendo DS.
