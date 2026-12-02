---
game_id: GAME-0790
slug: kena-bridge-of-spirits
game_title: "Kena: Bridge of Spirits"
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-726
    - ACT-974
  system:
    - SYS-1987
    - SYS-2132
  constraint:
    - CON-916
  information:
    - INF-630
  objective: []
  time: []
---

# Game: Kena: Bridge of Spirits

## Analysis scope

- Version / ruleset: commercial English PlayStation 4 Standard Edition,
  September 2021 release, single-player campaign. W1 is a launch-window
  PS4 recording. Its exact patch and difficulty settings are unspecified.
- Structured analysis target: `PLAT-PLAYSTATION-4`, original tutorial
  ruins through the first non-combat Deadzone Heart and the log crossing.
- Entry: the end of Find the Rot, as Kena approaches the last recruit
  for the first five-member roster in the witnessed PS4 route. The
  other four are already collected.
- Primary decision loop: collect the last Rot to unlock the command,
  approach the Heart, and send the Rot after its local prompt appears.
  Move within Pulse range while the Heart is still present. Use
  Spirit Pulse once the helpers have prepared it, then climb and
  traverse the log in the restored clearing.
- Exit: Kena reaches the ordinary forest path beyond the first
  restored clearing's moss-covered trunk. Play remains under ordinary
  movement control. The second deadzone and its combat lesson are excluded.
- Included: first command unlock at five recruits, selecting the local
  fixture, delegated preparation, separate Pulse, restoration and
  traversal of the exposed route.
- Excluded: earlier recruit routes, prologue cave enemies, the subsequent
  Courage tutorial, combat actions, Sprout, stone transport, Forest Tear,
  later team sizes, exact distances, later builds and expanded modes.
- Direct-play status: no local PS4 execution. Reviewed silent stills
  from a dated PS4 recording and a separate PS5 recording. The publisher
  establishes the product and the environment-changing companion role.
  The recorded scenes, help panel and corroborating walkthrough support
  the local operation. No claim of full cross-platform parity.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `KEN-001` | Ember Lab's commercial Standard Edition launched on PS4 and PS5 on September 21, 2021. This packet uses the PS4 base campaign. | Confirmed | Direct | High | P1, P2 |
| `KEN-002` | Once the first roster reaches five, the help panel introduces one available Rot Action and shows the square input for addressing world objects. | Observation | Corroborated | High | W1 9:24–9:30, S1 |
| `KEN-003` | At the first Heart, the local Use Rot prompt corresponds to the target on the trunk. Sending the group leaves the Heart and contamination present and changes the target glow from red to blue. | Observation | Corroborated | High | W1 9:49–9:53, W2 10:54–10:59 |
| `KEN-004` | The prepared Heart awaits a separate L1 Pulse. Near the trunk the visible Pulse precedes destruction of the Heart and revival of the surrounding clearing. | Observation | Corroborated | High | W1 9:50–9:58, W2 10:56–11:04, S1, P3 |
| `KEN-005` | After restoration, Kena climbs the stump, crosses the trunk and reaches the ordinary path beyond it. No combat or result screen intervenes inside this packet. | Observation | Corroborated | High | W1 9:57–10:07, W2 11:04–11:12, S1 |

## Basic data

- Release / origin: Ember Lab, September 21, 2021.
- Platform: commercial PlayStation 4 Standard Edition.
- Mechanical families: agent routing and coordination (`FAM-015`) and
  ordered dependency sequencing (`FAM-017`). Autonomous helpers prepare
  the fixture and the controlled actor provides the finishing operation.

### Sources and limits

- P1 — [PlayStation Store Standard Edition](https://store.playstation.com/en-us/product/UP4364-PPSA01746_00-KENAAMST00000005).
  Confirms the PS4/PS5 product, publisher and September 2021 release.
  The shared entitlement does not identify the observed executable build.
- P2 — [Ember Lab's product account](https://emberlab.com/bridge/).
  Identifies the recruitable Rot and their role in changing surroundings.
- P3 — [Ember Lab developer interview on Unreal Engine](https://www.unrealengine.com/developer-interviews/the-magic-of-creating-kena-bridge-of-spirits?lang=en-US).
  Josh Grier describes real-time restoration of deadzones. The interview
  does not establish the release build's exact first-heart interaction.
- W1 — [CasuallyDeep, PS4 gameplay part 1, September 22, 2021](https://www.youtube.com/watch?v=EFA7ZJwnRLo).
  Stills show the fifth recruit at 9:24 and the help panel at 9:30,
  the first Heart from 9:49, Pulse at about 9:54 and traversal by 10:07.
  Platform attribution comes from the uploader. No exact patch is stated.
- W2 — [RabidRetrospectGames, PS5 playthrough, September 23, 2021](https://www.youtube.com/watch?v=tx93DL8oaTQ).
  The first Heart is red at about 10:54 and already prepared around
  10:56. Pulse and restoration follow around 11:00–11:04.
  The log and first steps beyond it appear around 11:08–11:12.
  Used to corroborate the visible transition, not to substitute for PS4.
- S1 — [Aleph, Introduction to Rot](https://www.digitaltq.com/kena-bridge-of-spirits-introduction-rot-walkthrough-part1).
  The illustrated Find the Rot route states the square command,
  the separate Pulse and climbing route. The later battle and
  pillar movement documented there are outside the current packet.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Directly move Kena to the Heart's approach, close the
  remaining distance and climb from the stump onto the trunk.
  Evidence: KEN-003–KEN-005.
- `ACT-726` — Address the displayed Heart with square and have the
  Rot approach and prepare the fixture without directly steering them.
  Evidence: KEN-002–KEN-003.
- `ACT-974` — Emit Spirit Pulse locally around Kena. Use it after the
  fixture is prepared and within reach of the visible Pulse interaction.
  Evidence: KEN-004.

### System Behaviour Genes

- `SYS-2132` — The companions put the Heart into a distinct ready state.
  The follow-up Pulse is a second input by the main actor. Until then,
  the Heart and the attached contamination remain. Evidence: KEN-003–KEN-004.
- `SYS-1987` — Completing the first Heart removes the attached deadzone
  and restores the clearing. The addressable traversal is the trunk
  beside the restored stump. Evidence: KEN-004–KEN-005.

### Constraint Genes

- `CON-916` — The command at this point becomes available with the fifth
  retained companion. This is an initial roster threshold. No exact count
  for later operations or combat meter is implied. Evidence: KEN-002.

### Information Genes

- `INF-630` — Read Use Rot and its controller glyph at the Heart.
  After dispatch, the target glows blue and the tutorial names Pulse as
  the next operation. The two cues address different actors.
  Evidence: KEN-002–KEN-004.

### Objective Genes

- No separate objective gene. Crossing the restored trunk marks the
  analysis boundary without introducing a separately credited result.

### Time Genes

- No separate time gene. The observed gap between dispatch and Pulse
  establishes separate inputs. No active timer, cooldown or expiry window
  is established in the scoped clearing.

## Reproducible transitions

| Before | Action | Visible result | Evidence |
| --- | --- | --- | --- |
| Four companions retained and the fifth is reachable | Recruit the last Rot | A count of five and the Rot Action tutorial appear. The help panel reports one action now available | KEN-002 |
| The red Heart is still attached and displays the Rot prompt | Press square in the local target context | Rot arrive, the Heart glows blue, the red growth persists, and Pulse is prompted | KEN-003 |
| The Heart is prepared and Kena can close the distance | Move close and press L1 for Spirit Pulse | A local blue volume expands, the Heart breaks and the deadzone's plant growth fades | KEN-004 |
| The stump and adjacent trunk are clear | Climb the stump and traverse the trunk | Kena reaches the next forest path under ordinary control, without a separate result screen | KEN-005 |

## Strategic and experiential structure

- The first deadline-free clearing teaches command availability and
  causal ordering. The useful cue is the change from a red fixture
  carrying Use Rot to a blue prepared fixture asking Kena to Pulse.
- The helpers do the remote preparation while Kena can move. Kena
  executes the final input, then crosses the restored route herself.
- The new traversal is the visible consequence of operating the
  fixture. The following combat chapter adds conditions that are
  absent from this first operation.

## Replay and variation

- W1 and W2 take different paths during collection. Both end with a
  prepared Heart, a separate Pulse and traversal across the trunk.
- The PS4 and PS5 recordings give similar state order. They do not
  establish identical input timing, ranges, collision or later rules.

## Adjacent systems and history

- The next clearing introduces Courage under enemy pressure. No
  Courage collection or meter calculation is used in the first Heart.
- A later command makes the Rot carry a stone. That operation has a
  different result and is not modelled as a form of Heart purification.

## Normalised genome

| Type | Active gene IDs | Parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-726`, `ACT-974` | direct movement, addressed helper operation and actor-centred Spirit Pulse |
| System Behaviour | `SYS-1987`, `SYS-2132` | restoration after attached corruption clears, prepared Heart and separate Pulse |
| Constraint | `CON-916` | first five-member roster and initial Rot Action |
| Information | `INF-630` | local target and button cue |
| Objective | none | climb and traverse the restored trunk |
| Time | none | separate inputs, no evidenced expiry |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `789` (`GAME-0001`–`GAME-0789`).
- Exact genome matches: none.
- Tied near matches: `GAME-0684` — REANIMAL (`3 / 13 = 0.230769`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0684` — REANIMAL | Direct movement, asking an autonomous companion to operate a fixture and a contextual cue for the companion command. | REANIMAL pairs a companion-operated stop with two travellers crossing and reuniting. Kena delegates preparation and supplies a second Pulse to restore terrain for her own crossing. | Near, `3 / 13 = 0.230769` |

## Taxonomy impact

- Reused four definitions and added three. See
  [Taxonomy Change 531](../../../research/taxonomy-changes/TAXONOMY_CHANGE_531.md).
- No prior signature, platform definition or combination changes.

## Negative results

- Sending the Rot alone does not destroy the first Heart. In the
  intervening frames the blue glow, attached Heart and corrupted
  ground are visible together.
- The first five-member threshold is a command unlock. It does not
  establish exactly five visible workers at the fixture or universal
  capacity for later commands.
- First Heart restoration does not imply that every Heart can be
  addressed before combat or that use of Pulse requires a prior kill.

## Delta summary

## New facts

- [Observation | Corroborated | High] The prepared Heart remains in
  place with a blue cue until Kena applies the separate Pulse.
- [Observation | Corroborated | High] The first five recruits enable
  the initial command. The cleared trunk is crossed in ordinary play.

## New genes

- [Observation | Corroborated | High] Actor-centred environmental
  Pulse, the helper-prepared target and the initial roster threshold.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_531` adds three
  rules and leaves earlier definitions and signatures intact.

## New questions

- What is the exact permitted Pulse distance at the first Heart?
- Can preparation revert if Kena leaves the clearing before finishing?

## Next recommended game

- [Hypothesis | Limited | Medium] GAME-0791 Bangai-O on the
  North American commercial Dreamcast disc. Follow an early
  score-and-clear decision through movement and a response burst.

## Why this game

- [Observation | Corroborated | High] The first Heart separates a
  progress unlock, an autonomous helper task and the controlled
  actor's second input in one reproducible route change.
