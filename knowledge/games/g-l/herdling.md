---
game_id: GAME-0808
slug: herdling
game_title: Herdling
analysis_status: reviewed
reviewed: 2026-12-02
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-341
    - ACT-991
    - ACT-992
    - ACT-993
  system:
    - SYS-045
    - SYS-2164
    - SYS-2165
  constraint:
    - CON-923
  information:
    - INF-179
    - INF-697
  objective:
    - OBJ-026
    - OBJ-399
  time:
    - TIM-003
---

# Game: Herdling

## Analysis scope

- Version / ruleset: English commercial Xbox Series X|S base game,
  Xbox Store product 9NNHK7K8RV9C, launched August 21, 2025.
  A first-hand Series X guide specifies v1.1.2. A Series S capture
  shows v1.1.2 in its game menu and package 1.1.2.0 in console
  management. Physical entitlement and remapping were not inspected.
- Structured analysis target: Chapter I, City. Begin after the
  first Calicorn joins and receives a name, before approaching
  the littered lane into the first parking lot. End with the
  three witnessed herd members through the gate into Countryside
  before starting the next traversal task.
- Primary decision loop: change where the handler stands, issue
  a short or held guide signal and watch the animals move away.
  Use the slower pace or stop to reposition before a tight turn.
  Open the enclosure from its handle side, approach the two smaller
  Calicorns when eligible and tame them. With the herd present,
  push the container together, guide the group through the
  cone-lined S-bend and open the countryside gate.
- Local success: reach the countryside via the opened gate. The
  documented route brings all three City Calicorns. Keeping every
  City traffic cone upright is the independent Careful Pedestrian
  challenge. The route does not require that challenge's award.
- Loss boundary: a cone can topple if the handler or a Calicorn
  contacts it. This spoils the challenge, while the street remains
  physically traversable. No restart or later animal injury or
  mortality rule is inferred from this early route.
- Included: local locomotion and cues, away-from-handler guidance,
  pace and stop, handle-side access, drawing a hidden creature out,
  taming and naming, the herd-assisted container, cone clearance
  and the gate into Chapter II.
- Excluded: first bucket rescue, optional car-damage score, exact
  radii, pitch and timing, autosave recovery, later stampedes,
  flower power, feeding, decorative rewards, mortality settings
  and platform or demo parity.
- Direct-play status: no own Xbox session, executable inspection
  or controller recording. A Series X v1.1.2 field guide supplies
  the route and control distinctions. Observed release captures
  corroborate the sequence, including a version-visible Series S
  exit sample and a French keyboard corroboration of route geometry
  only. Frames were inspected in the background without sound.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| HD-001 | The commercial game is available on Series X and Series S, with v1.1.2 evidenced for the target family. | Observation | Corroborated | High | P1, P2, R1, W3 |
| HD-002 | A guide signal moves responsive animals away from the handler. A held right trigger sustains the guidance, while the displayed trace and animal cue indicate local direction. The animals continue their own movement. | Observation | Corroborated | High | P3, R1, W1, W2 |
| HD-003 | Holding B slows the herd. Double-tapping B stops its immediate advance so the player can reposition and then issue another guide signal. | Observation | Corroborated | High | R1, R2, W1 |
| HD-004 | The handler can bypass the closed enclosure over the pile beside it. Forward movement into the blue handle on the far face opens the gate. An admitted herd member enters and the hidden Calicorn comes out. | Observation | Corroborated | High | R1, W1, W2 |
| HD-005 | Hold the contextual interaction near an eligible untamed Calicorn, then confirm its name. The two local recruits can join in different orders. The demonstrated route continues with three animals. | Observation | Corroborated | High | P3, R1, W1, W2 |
| HD-006 | At the blue handle of the freight container, the handler maintains a push and nearby animals assist until the blocking container is displaced. The minimum admitted roster for this specific push was not isolated. | Observation | Corroborated | High | R1, W1, W2 |
| HD-007 | The handler and the three Calicorns traverse the S-bend. Upright cones affect the separate citywide award, not completion of the passage. The country gate opens through its local handle. | Observation | Corroborated | High | P4, R1, W1, W2, W3 |

## Basic data

- Release / origin: Okomotive, published by Panic, released
  August 21, 2025.
- Platform: `PLAT-XBOX-SERIES`, English Xbox Series X|S digital
  base game. Series X and Series S platform evidence is separately
  identified below.
- Mechanical families: agent routing and coordination (`FAM-015`)
  and ordered dependency sequencing (`FAM-017`).

### Sources and limits

- P1 — [Xbox commercial base product](https://www.xbox.com/en-us/games/store/herdling/9NNHK7K8RV9C).
  Release date, publisher, credited developer and console compatibility.
- P2 — [Panic's published release listing](https://games.panic.com/herdling/).
  Confirms the commercial Xbox release alongside separately listed ports.
- P3 — [Okomotive's Xbox Wire account of the herd design](https://news.xbox.com/en-us/2025/02/27/how-we-got-the-herd-in-herdling/).
  Explains moving individuals, herd response and specific naming.
  This development account does not establish timing or release inputs.
- P4 — [Publisher-supplied achievement listing on Epic](https://store.epicgames.com/achievements/herdling-2314b8).
  Defines Careful Pedestrian as preserving the City cones.
  Xbox behavior is corroborated by R1 and W1 rather than inferred
  from the PC listing alone.
- R1 — [First-hand Xbox Series X v1.1.2 walkthrough](https://www.trueachievements.com/game/Herdling/walkthrough),
  Controls and Chapter I. Documents RT, B hold and double tap, the
  near-side obstruction, opening the gate from inside, entry of an
  admitted Calicorn, contextual Y and naming, the two animal helpers
  at the container, and the cone award and final gate.
- R2 — [Richard Dobson’s first-hand Xbox release review](https://www.thexboxhub.com/herdling-review/).
  Independently describes rear-position RT guidance, its visible cursor,
  the double-tap B stop and held Y to tame.
- W1 — [The ShailRaveN's English release walkthrough](https://www.youtube.com/watch?v=It4Up5CiKEc&t=455s).
  At 7:35–7:50 the existing Calicorn moves down the lane. At
  8:15 the front facing Y prompt addresses the smaller yard
  animal and by 8:26 its name panel is visible. At 8:32–8:44
  the handler climbs the bypass and reaches the inside blue
  handle. Movement at the handle opens the gate by 8:47.
  Around 9:05–9:17 the animal from the enclosure emerges,
  accepts the approach and opens its own naming panel. The
  three-member award appears around 9:20. At 10:23–10:30
  the handler and herd move the freight container. By 11:06
  the held RT prompt is visible. At 11:18–11:36 the group
  takes the cone-lined turns. At 13:33 the cone award appears,
  separately from the gate reached at about 13:48. Xbox-style
  input glyphs are visible. The recording alone does not
  establish Xbox hardware or installed version.
- W2 — [Fredericma45 Gaming's French commercial walkthrough](https://www.youtube.com/watch?v=FLEaEP4Gcx8&t=710s).
  The enclosed animal hides at 11:50. The handler opens the
  gate from the far face at 12:02–12:08. The tamed large
  animal enters and approaches the shelter by 12:20, and
  the small one is interactable at 12:24. This order differs
  from W1. The other small animal's naming scene is visible
  around 14:40–15:01. At 18:15–18:27 all three take the
  same cone bend. The chapter gate is open by 21:12.
  Keyboard glyphs make this a geometry and sequence check,
  not evidence for the Xbox buttons.
- W3 — [Fuzion's Series S gameplay sample](https://www.youtube.com/watch?v=PM0JfK_mxbE&t=12s).
  The console management screen at 0:12 shows package 1.1.2.0;
  the title menu at 0:20 gives version 1.1.2. Continuation
  opens on the city-end approach with one large and two smaller
  Calicorns by 0:52. The edited clip corroborates that console
  and transition, including the gate opening at 1:49–1:53 and
  the following title at 2:01. It does not cover recruitment
  or the whole cone challenge. Framerate overlays are outside scope.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Move the handler through the street, around the herd
  and along the climbable route beside the enclosure. HD-002, HD-004.
- `ACT-341` — Address a reachable blue handle and continue pushing
  forward to open or displace its obstacle. HD-004, HD-006–HD-007.
- `ACT-991` — Emit a brief or sustained guide signal from behind
  the intended line so the tamed animals move away from the
  handler into available space. HD-002.
- `ACT-992` — Hold the pace input to slow, or double tap it to
  interrupt the group's advance while repositioning. HD-003.
- `ACT-993` — Hold the currently offered taming interaction
  at an eligible animal, then settle its name. HD-005.

### System Behaviour Genes

- `SYS-045` — Each active animal moves through the scene on the
  live clock relative to the group's position and local guidance.
  Steering does not transfer direct control. HD-002–HD-003.
- `SYS-2164` — Once the gate connects the two areas, an already
  tamed animal can enter and attract the hidden recruit out of
  shelter, enabling the handler's separate taming action. HD-004.
- `SYS-2165` — The handler's sustained on-site push and animal
  assistance shift the large barrier into its open position.
  The group remains in the same world as the displaced object.
  HD-006.

### Constraint Genes

- `CON-923` — The group remains outside the closed gate while
  the handler takes a bypass to the usable handle on the other
  side. Shared passage requires the gate to be physically open.
  HD-004.

### Information Genes

- `INF-179` — The current view exposes the animals, cone gaps,
  handles, the local climbable route and gate status. It does
  not reveal an untamed animal behind every obstruction. HD-002–HD-007.
- `INF-697` — The local guide trace and animal markers expose
  which bodies are addressed and the direction in which the
  signal will guide them before their path has played out. HD-002.

### Objective Genes

- `OBJ-026` — Reach and traverse the open country gate into
  the first countryside area. HD-007.
- `OBJ-399` — Earn the independent City award only if all of its
  traffic cones remain upright through the evaluated city route.
  Failure of the optional predicate still allows ordinary exit. HD-007.

### Time Genes

- `TIM-003` — Intervene as group positions continue changing.
  The approaching turn, cone spacing and stopping window are
  time-sensitive within live movement, without a stage countdown.
  HD-002–HD-003, HD-007.

## Reproducible transitions

| Before | Action | Result | Evidence |
| --- | --- | --- | --- |
| One adult is tamed and the downhill lane is ahead. | Stand behind the animal and use RT. Reposition to change its next direction. | The guide cue and the direction of movement change with the handler. Ordinary locomotion remains separate. | HD-002, R1, W1 7:35–7:50 |
| The enclosure is closed from the approaching side. | Take the wooden bypass and push forward into the inner handle. | The gate opens, allowing the admitted animal to enter. The recruit emerges from the shelter. | HD-004, W1 8:32–9:05, W2 11:50–12:24 |
| An eligible smaller Calicorn faces the handler. | Hold the taming prompt and confirm a name. Repeat for the other recruit when available. | The animal joins the retained herd. The third total recruit earns the corresponding taming achievement. | HD-005, W1 8:15–9:20, W2 12:24 and 14:40–15:01 |
| The three animals reach the container, still across the street. | Approach the blue handle and maintain forward pressure. | Nearby Calicorns join the push and the container moves enough to release the route. | HD-006, R1, W1 10:23–10:30 |
| The clear lane bends between cones, with the herd moving toward it. | Adjust the rear angle. Hold B for the slower pace or double-tap B to stop when realignment is needed. Guide again through both bends. | The bodies pass the narrow route. Moving a cone loses the optional criterion but does not close this lane. | HD-002–HD-003, HD-007, R1, W1 11:18–11:36 and W2 18:15–18:27 |
| The herd reaches the hillside road beyond the cones. | Continue to the handle and open the countryside gate. | The route crosses the chapter boundary. The cone award is evaluated separately beforehand. | HD-007, R1, W1 13:33–13:54, W2 21:06–21:12, W3 1:49–2:01 |

## Strategic and experiential structure

- Steering succeeds by moving the handler to the correct side,
  while the animals keep their individual positions. Slowing or
  stopping before the cone turn preserves room to reorient.
- Demarcated solo access and herd assistance solve different
  obstructions. The handler reaches the far side of the enclosure
  alone. The container is moved with the group already present.
- There is no route reward for moving cones. Keeping them upright
  turns broad progress through the same street into a precision
  challenge without adding a new gate.

## Replay and variation

- W1 tames the accessible yard animal before releasing the enclosed
  one. W2 opens the enclosure and tames its recruit first. The same
  three bodies are present before the freight obstacle in both.
- Cone avoidance permits many handler positions and pass speeds.
  The accepted route does not establish an optimal pace or a
  deterministic individual ordering.

## Adjacent systems and history

- The prerequisite adult Calicorn and earlier bucket rescue are
  entry context. The full individual name, herd style and later
  companion care remain outside this scope.
- Pausing and reloading are documented as troubleshooting in
  guides. No checkpoint rollback, mutation rules or persistence
  claims enter the scoped model.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-341`, `ACT-991`, `ACT-992`, `ACT-993` | Move, handles, guide position, pace gestures, held taming |
| System Behaviour | `SYS-045`, `SYS-2164`, `SYS-2165` | Live groups, coax a hidden recruit, sustained shared push |
| Constraint | `CON-923` | Bypass and far-side gate handle |
| Information | `INF-179`, `INF-697` | Local obstacles and guide cue |
| Objective | `OBJ-026`, `OBJ-399` | Chapter gate, optional upright-cone condition |
| Time | `TIM-003` | Adjustable real-time travel |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `807` (`GAME-0001`–`GAME-0807`).
- Exact genome matches: none.
- Tied near matches: `GAME-0615` — Skate Story (`5 / 18 = 0.277778`).
- Supported combination subsets: none.
- Scan date: 2026-12-02.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0615` — Skate Story | Both use direct avatar movement, a contextual route interaction, visible local geometry, live pacing and arrival beyond a released boundary. | In Skate Story, the player directly controls the board and performs an ollie at each qualifying crest to open the portal. In Herdling, the handler repositions to guide separate animals, admits two into the herd and pushes an obstruction with their help before the tight street crossing. | Near, `5 / 18 = 0.277778` |

## Taxonomy impact

- Six definitions reused and eight added. See
  [Taxonomy Change 548](../../../research/taxonomy-changes/TAXONOMY_CHANGE_548.md).

## Delta summary

## New facts

- [Observation | Corroborated | High] Handler-relative drive and
  separate pace control shape movement through the narrow route.
- [Observation | Corroborated | High] The far-side handle releases
  the enclosure, and the current herd helps make the hidden
  candidate approachable. The two recruits can be joined in
  different orders.

## New genes

- [Observation | Corroborated | High] `ACT-991`, `ACT-992`,
  `ACT-993`, `CON-923`, `INF-697`, `OBJ-399`, `SYS-2164`,
  `SYS-2165`.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_548`
  records eight additions and preserves all prior signatures.

## Negative results

- [Observation | Corroborated | High] Cone damage is a separate
  optional-condition failure even when the route can still be crossed.
- [Observation | Limited | High] The successful multi-animal push
  does not establish a universal or exact minimum herd size.
- [Observation | Limited | High] The observed stop and reposition
  do not establish a particular controller timing threshold or
  a shared internal steering vector across all actors.

## Follow-up

- Continue [Selection 073](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_073.md)
  with Faselei! on Neo Geo Pocket Color.
