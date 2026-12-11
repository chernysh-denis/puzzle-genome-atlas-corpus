---
game_id: GAME-0917
slug: syndicate
game_title: Syndicate
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-096
    - ACT-164
    - ACT-1078
  system:
    - SYS-123
    - SYS-2342
    - SYS-2343
  constraint:
    - CON-977
  information:
    - INF-791
  objective:
    - OBJ-447
  time:
    - TIM-003
---

# Game: Syndicate — The Milk Run

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Approach two scientists with the Persuadertron selected. Keep the
autonomous followers with the team until they reach the pickup area.

## Analysis scope

- Version / ruleset: Bullfrog's original 1993 base campaign for MS-DOS,
  Scandinavia, the personnel-acquisition mission titled The Milk Run.
- Structured analysis target: `PLAT-DOS`. Start with one deployed agent
  carrying a Persuadertron at the assigned drop-off.
- Primary decision loop: locate the indicated scientist on the scanner,
  route the selected agent or team near the scientist with the device
  active, then follow the next indicated objective. Once both scientists
  are following, lead them back to the evacuation area.
- Entry and exit: begin at the outdoor drop-off before either scientist is
  persuaded. End at debriefing with the mission reported complete.
- Included: individual and group movement commands, a live navigation
  surface, selection of the carried device, proximity-dependent
  persuasion, autonomous following, scanner signals and evacuation of
  the two designated scientists.
- Excluded: the Western Europe opening mission, other campaigns and
  versions, gear purchases, the wider upgrade economy, ordinary
  combat resolution, vehicle transport, formulas for persuading
  specialised targets and captured-agent roster effects.
- Potential scoped module: compare one ordinary civilian and one guard with
  the same agent and device setup, including any required prior followers.
- Direct-play status: no independent MS-DOS session. Compared the
  contemporary DOS manual with muted background frames of a DOS
  longplay, a separate PC playthrough and written mission evidence.
  Capture executable revisions and exact persuasion radii are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SYN-001 | In the original PC campaign, The Milk Run is the Scandinavia personnel-acquisition mission. The briefing names two scientists. The observed team begins outside at the drop-off. | Confirmed | Corroborated | High | P1, W1 04:05–04:13, W2 24:50–25:12, S1, S2 |
| SYN-002 | Select a numbered agent or group the agents, then select a destination. The agents move to the indicated point along the street network without step-by-step steering. The carrying agent's equipment selector is distinct from the movement command. | Observation | Corroborated | High | P2 pp. 11, 31, 34–35 and 38, W1 07:40–08:47 and 10:03–10:28 |
| SYN-003 | An eligible individual within short range of the active Persuadertron changes from independently moving to following its operator. Selecting the device and approaching the scientist supplies the activation sequence for this route. The manual documents separate resistance rules for other actor classes. | Observation | Corroborated | High | P2 pp. 47–48, W1 08:42–10:11, S1 and S3 |
| SYN-004 | The scanner locates the current mission subject using its marker and radar pulse, and can track persuaded actors. The guidance changes from the first scientist to the second and then to evacuation. | Observation | Corroborated | High | P2 pp. 33–34 and 36, W1 04:14–04:43 and 07:40–10:23, S1, S2 |
| SYN-005 | Both scientists must reach the evacuation area. In the DOS recording the agents return on foot, followers trail behind, and the mission continues at the drop-off until the group converges. The ensuing debrief is marked complete. | Observation | Corroborated | High | P2 pp. 33–34, W1 11:15–11:47, S1, S2 |
| SYN-006 | While movement commands are available, actors and followers move on the live mission clock. The return can include waiting for followers to close the gap. There is no demonstrated mission expiry on this route. | Observation | Corroborated | High | P2 pp. 34–35, W1 10:03–10:35 and 11:15–11:37, S1 |

## Basic data

- Release / origin: Bullfrog Productions, published by Electronic Arts,
  1993 base campaign for MS-DOS.
- Mechanical family: `FAM-015`, coordinate agents and autonomous followers
  through changing roles and a shared extraction area.
- Primary sources:
  - **P1** [Electronic Arts product page](https://www.ea.com/games/syndicate/syndicate-1993),
    original game identity and a briefing image for The Milk Run.
  - **P2** [Contemporary DOS manual](https://dosdays.co.uk/media/games/syndicate/synd_manual_dos.pdf),
    numbered agent slots, direct and group movement, live scanner,
    evacuation and Persuadertron rules. Page references follow printed pagination.
  - **W1** [DOS all-missions recording](https://www.youtube.com/watch?v=nayv67CzjHk&t=241s),
    Scandinavia chapter, from briefing to completed debrief.
  - **W2** [Marstead PC playthrough](https://www.youtube.com/watch?v=wKgTBaY_ymE&t=1490s),
    a second run of Scandinavia, used to cross-check the street layout
    and agent and item controls.
- Secondary sources:
  - **S1** [Scandinavia PC mission dossier and Acorn Arcade route](https://syndicate.lubiki.pl/synd/walkthrough/synd_map32_scandinavia.php),
    ordered scientist signals, device selection and return on foot.
  - **S2** [ABCgames mission walkthrough](https://www.abcgames.cz/?id=3886&p=navody_zobraz),
    distinguishes Western Europe from the two-scientist evacuation.
  - **S3** [Super Adventures in Gaming, MS-DOS](https://superadventuresingaming.blogspot.com/2016/04/syndicate-ms-dos.html?m=1),
    eyewitness corroboration of automatic proximity conversion in DOS.
- Claim IDs: SYN-001–SYN-006.

## Mechanical decomposition

### Action Genes

- `ACT-096`: left-click a reachable point on the ground or scanner
  to order the controlled agent or squad there.
- `ACT-164`: select the carried Persuadertron in the agent's item strip
  so it becomes the active tool.
- `ACT-1078`: address movement commands to one numbered agent or switch
  to the group of deployed controllable agents.
- Claim IDs: SYN-002–SYN-003.

### System Behaviour Genes

- `SYS-123`: agents follow traversable routes to the commanded point,
  including the bends on the approach and the route back.
- `SYS-2342`: the active Persuadertron changes a susceptible nearby
  individual into an autonomous follower of its operator.
- `SYS-2343`: resolving the current named persuasion target makes the
  next required target current. After the second succeeds, guidance
  changes to the evacuation area.
- Claim IDs: SYN-002–SYN-005.

### Constraint Genes

- `CON-977`: the device must be active and its operator within effective
  range of a susceptible target. A signal on the scanner alone cannot
  make the scientist follow.
- Claim IDs: SYN-003–SYN-004.

### Information Genes

- `INF-791`: the live scanner distinguishes the current target signal
  from follower contacts, then locates the evacuation area with the
  locator signal.
- Claim IDs: SYN-004–SYN-005.

### Objective Genes

- `OBJ-447`: bring both designated persuaded scientists alive to the
  shared evacuation area with the departing agents.
- Claim IDs: SYN-001 and SYN-005.

### Time Genes

- `TIM-003`: the mission advances in real time while commands are
  issued. The team can stop and let following actors catch up.
- Claim IDs: SYN-005–SYN-006.

## Reproducible transitions

| Before | Input or event | Observed result | Claims |
| --- | --- | --- | --- |
| The old drop-off is behind the team; the first scientist is current | Follow the scanner pulse, choose the carrying agent or group, and select the device | The carrying agent has the device active and reaches the scientist's vicinity | SYN-001–SYN-004 |
| The first scientist is within range of the active device | Approach on the walkable route | The scientist follows the operator and the locator singles out the second scientist | SYN-003–SYN-004 |
| The team approaches the second scientist | Reach device range | Both subjects can now follow. The mission interface shows the evacuation objective | SYN-003–SYN-005 |
| The group heads back and followers trail it | Lead them to the original drop-off and give them time to arrive | The route settles at the intended area and leads to a completed debrief | SYN-005–SYN-006 |

## Strategic and experiential structure

The same street route has different roles on the way out and the way
back. First it brings the operator within range of individual targets.
Then it has to carry a following group to the exit. Numbered agents
receive player orders. Persuaded scientists use their own movement and
can lag behind those orders. The location signal remains useful when
the target is indoors.

## Replay and variation

Choose Scandinavia in the original campaign after Western Europe. Take
the device on at least one deployed agent. For a comparison inside this
one mission, observe the scanner while approaching the first scientist,
again after conversion, and while both targets follow toward the drop-off.
The evidence supports a route arriving on foot. It does not establish a
minimum carry distance, an exact collision envelope or an exhaustive
list of legal detours.

## Adjacent systems and history

Guard encounters may affect whether the team and scientists finish the
route alive. Their combat and alert rules are outside this analysis.
The witnessed debrief includes additional outcomes for other people
persuaded, but the briefing objective identifies two specific scientists.
The record does not treat every persuaded civilian as a mandatory exit
actor or equate controlling one agent with recruiting a follower.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-096, ACT-164, ACT-1078 | Pick a destination, activate a carried device and address orders to one agent or the group |
| System Behaviour | SYS-123, SYS-2342, SYS-2343 | Walk to the selected point, change nearby individuals into followers and advance the current target |
| Constraint | CON-977 | Require an active device, proximity and susceptibility |
| Information | INF-791 | Locate the current subject, followers and evacuation area |
| Objective | OBJ-447 | Evacuate both designated scientists with the agents |
| Time | TIM-003 | Resolve travel and pursuit between real-time commands |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `916` (`GAME-0001`–`GAME-0916`).
- Exact genome matches: none.
- Tied near matches: `GAME-0888` — SimAnt (`3 / 20 = 0.150000`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [SimAnt (GAME-0888)](simant.md) | ACT-096, SYS-123, TIM-003 | Both let the player select reachable ground while a live system advances the path. SimAnt calls colony workers and releases them into autonomous colony tasks. Syndicate brings specific outsiders into following range and requires those individuals at the shared exit. | Near, `0.150000`. |

## Taxonomy impact

Reuse four genes and add six. Separate addressing the squad, converting
an individual, updating the mission pointer and completing evacuation.
The device and the scanner each have a distinct role.

## Negative results

- `ACT-317` changes a group's formation or stance. The group control
  here changes who receives the next order.
- `SYS-1590` recruits idle members of an existing flock through an
  explicit call. The active device acts on previously independent
  outsiders as its operator approaches.
- `INF-495` describes a filtered local threat sensor with a separate
  off-range objective bearing. The scanner here distinguishes recruited
  contacts and reuses its locator for the next subject and evacuation.
- `OBJ-022` requires fixed exits for directly controlled actors.
  The two scientists remain autonomous. `OBJ-420` is about a helper
  retrieving their companion. Neither scientist serves as a rescuer here.
- Recruiting one scientist alone is not completion. The sequence does
  not establish a general requirement to recruit every eligible civilian,
  empirical resistance thresholds or exact timing of an invalid attempt.

## Delta summary

Select whom to command, guide the device carrier into range of both
scientists, and bring the two resulting followers to the exit together.

## New facts

- [Observation | Corroborated | High] The mission's active contact becomes
  a follower and the scanner moves on to the next scientist or exit
  (SYN-003–SYN-004).
- [Observation | Corroborated | High] The squad can reach the original
  drop-off ahead of the followers. Success follows convergence there
  (SYN-005–SYN-006).

## New genes

- [Observation | Corroborated | High] ACT-1078, SYS-2342, SYS-2343,
  CON-977, INF-791 and OBJ-447.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Taxonomy Change 655](../../../research/taxonomy-changes/TAXONOMY_CHANGE_655.md).

## New questions

- How does a change in equivalent agent load affect its maximum lead over
  one scientist on the same return route?
- When two agents with active devices enter range together, which one
  becomes the follow target?

## Next recommended game

- [Hypothesis | Limited | Medium] Assassin’s Creed Nexus VR, released
  Meta Quest 3 version.
- Optimisation criterion: complete one stealth route using tracked hands.
- Expected information gain: distinguish visibility, player-directed
  body movement and explicitly handled equipment in one bounded route.
- Backlog impact: continue Selection 086 in its approved order.

## Why this game

- [Hypothesis | Limited | Medium] Two specific living targets show
  why ordering a group to go somewhere differs from bringing along
  another actor that moves on its own.
