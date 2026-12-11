---
game_id: GAME-0994
slug: sumerian-six
game_title: Sumerian Six
analysis_status: reviewed
reviewed: 2026-12-11
combination_ids: []
gene_ids:
  action:
    - ACT-161
    - ACT-189
    - ACT-491
    - ACT-1138
  system:
    - SYS-215
    - SYS-2447
  constraint:
    - CON-077
  information:
    - INF-420
    - INF-670
  objective: []
  time:
    - TIM-003
---

# Game: Sumerian Six — Exchange places to open the castle stair

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Isabella can exchange the upper sentry's position with her own place
on the stair. Sid can address the displaced guard during the temporary
stun, while the other guards still have their own live viewcones.

## Analysis scope

- Version / ruleset: full English Windows PC release for Steam,
  `PLAT-WINDOWS-PC`, app `1429850`, released September 2, 2024.
  The September 10 walkthrough does not display a build number.
- Entry: in mission 1 at Löwenfels Castle, after Isabella joins Sid,
  approach the exclamation point on the outside stair. The local
  Swap Places prompt introduces the sentry beside the upper railing.
- Primary decision loop: choose Isabella, inspect the offered swap
  and target the upper soldier from the stair. After the exchange
  puts Isabella above and stuns the same soldier below, select Sid and
  resolve the close strike. In the recorded route Sid moves the body
  down the steps and approaches again under the remaining guard's
  visible sight region.
- Exit: the exchanged soldier is down on the lower steps, Isabella
  is already on the upper walkway, and the next soldier's divided
  viewcone is displayed as Sid ascends. Stop before addressing that
  second soldier.
- Included: individually addressed movement and attack, the valid
  target cue, position exchange and temporary stun, moving the body,
  near and far sight around cover, and live progression during the
  commands.
- Excluded: exact difficulty and patch number in the September 10
  capture, how long the stun lasts if left alone, other uses of
  Swap Places, alarm recovery, Action Planner, the optional study
  objective, later guard encounters and other platforms.
- Direct-play status: no direct Windows play. Official release and
  ability documentation and a post-launch recording establish this
  route. A full-game early review copy corroborates the tutorial
  prompt. It does not establish an identical binary.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SUM-001 | Artificer and Devolver Digital released the complete Windows PC game on Steam on September 2, 2024. | Confirmed | Corroborated | High | P1, P2 |
| SUM-002 | The outside-stair prompt introduces Swap Places after Isabella joins Sid. The first valid upper target receives a highlight and an arc from Isabella on the stairs. | Observation | Corroborated | High | P3, R1, R2 |
| SUM-003 | The accepted cast exchanges the actors' locations. The selected soldier appears on the stair with a temporary stun and is still available as a separate target. | Observation | Corroborated | High | P3, R1 |
| SUM-004 | The player selects Sid, uses his close strike on the displaced soldier, and then puts the body farther down the stairs. Isabella stays on the upper walkway as Sid approaches again. | Observation | Corroborated | High | P3, R1 |
| SUM-005 | The next selected soldier shows a facing-sensitive green region divided into solid and striped parts. Crouching removes exposure in the far striped region, subject to the other live observers. | Observation | Corroborated | High | R1, S1 |

## Basic data

- Release / origin: developed by Artificer and published by Devolver
  Digital. The full Steam release is separate from Steam demo app
  2981640.
- Mechanical family: `FAM-015`, agent routing and coordination.
  One agent moves an observer to a different route position at
  which the other agent can act.
- Primary sources:
  - **P1** [Steam's full Windows product](https://store.steampowered.com/app/1429850/Sumerian_Six/).
    Identifies the developer, publisher, commercial release date and
    Windows platform.
  - **P2** [Devolver Digital launch trailer](https://www.youtube.com/watch?v=m6UYpAC_qhw),
    September 2, 2024. Confirms the full launch and its storefronts.
  - **P3** [Artificer and Devolver Digital's official field manual](https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1429850/manuals/4d16cc6afdc1254d6fb20befa8e333254c31fc57/Sumerian_Six_Manual__English_.pdf#page=5).
    Printed pp. 7–8 give Isabella's ability, the exchanged enemy's
    brief stun and the separate teammate follow-up.
- Recorded play:
  - **R1** [GameVhai, PC Löwenfels Castle walkthrough](https://www.youtube.com/watch?v=XsEo-waEtgg&t=875s),
    September 10, 2024. Both portraits are available on the stair.
    The prompt appears at 14:35–14:41; a green ability arc reaches the
    highlighted upper soldier at 14:44. At 14:45.5 the swap effect
    marks both locations and the soldier is on the steps. Sid's
    close strike targets him around 14:46.75. At 14:48–14:55 Sid
    carries and sets the body down below. At
    [15:00](https://www.youtube.com/watch?v=XsEo-waEtgg&t=900s)
    the next soldier's cone is shown as Sid approaches the upper
    level again.
  - **R2** [NeatPick, Hard Mission 1 full-game review copy](https://www.youtube.com/watch?v=rzO0IRUS2ew&t=900s),
    published before launch. Around 15:00, the same stair prompt
    and dialogue identify Swap Places and Sid's intended follow-up.
    This is corroboration for the tutorial, not release provenance.
- Supporting source:
  - **S1** [Saving Content's PC launch review](https://www.savingcontent.com/2024/09/02/sumerian-six-review/).
    Describes the castle opening, the solid and dashed visibility
    difference, and the character abilities.

## Mechanical decomposition

### Action genes

- `ACT-161`: choose Sid's close strike and address the soldier who
  has arrived on the stair.
- `ACT-189`: issue a destination order to the selected agent as
  Sid approaches the stair and climbs again.
- `ACT-491`: take the fallen soldier into the carried state and
  put him down farther along the lower steps.
- `ACT-1138`: use Isabella's offered ability on the individual
  upper soldier. His occupied location supplies the destination.

### System behaviour genes

- `SYS-215`: Sid's selected strike resolves on the soldier in
  the live world after the position exchange.
- `SYS-2447`: the exchange moves both existing actors and briefly
  stuns the displaced hostile, leaving him separately addressable.

### Constraint genes

- `CON-077`: the remaining soldier can see within a directed
  region clipped by the masonry. The solid and striped portions
  differ by the crouched actor's visibility.

### Information genes

- `INF-420`: selecting an observer shows his current divided
  sight region; nearby unselected observers still exist.
- `INF-670`: a distinct contextual arc and icon identify the
  available exchange target before the cast.

### Objective genes

No objective gene is admitted. The scoped objective is local route
access and an observed follow-up, with no separate scored verdict.
The visible study objective is still tracked independently.

### Time genes

- `TIM-003`: the actor selection, position exchange, stun and
  follow-up occur in live time in this route.

## Reproducible transitions

| Before | Action | Observed resolution | What it establishes | Claim |
| --- | --- | --- | --- | --- |
| Both agents reach the lower stair; the sentry waits above | Read the Swap Places prompt, select Isabella and aim at the soldier | A contextual arc and target highlight are visible before the actor positions change | The cast addresses an occupied world target | SUM-002 |
| Isabella is on the steps and the marked soldier is above | Confirm the cast | Isabella appears by the upper railing and the soldier appears on the steps with a stun cue | Both occupied locations change, and the target remains independently actionable | SUM-003 |
| Sid is below the displaced soldier | Select Sid and use his close strike on the stunned soldier | The target falls and becomes available to carry | The exchange and follow-up are two separately addressed actions | SUM-004 |
| The two agents are separated by elevation and the fallen body is on the stair | Move the body lower, then approach the top while inspecting the next observer | Isabella stays above, the body stays below and a second, divided viewcone appears | Passing one observer leaves the next observer's perception active | SUM-004, SUM-005 |

## Strategic and experiential structure

- The target's position is an input to two movements. It determines
  where Isabella arrives and which opponent ends up near Sid.
- The initial spell preview answers whether the target is available.
  The other soldier's viewcone answers whether the next route is
  exposed. Those overlays answer different questions.
- The old and new positions remain relevant after the swap. The
  selected opponent is temporarily disabled, while nearby soldiers
  keep their own sight constraints and the body remains a world object.

## Replay and variation

- Repeat the first outside stair after Isabella joins. Identify each
  actor before and after the exchange, and identify the displaced
  soldier when Sid selects him. Then locate the body and the remaining
  observer independently.
- The marked ability accepts this elevated target from the shown
  position. This does not establish the general range, what other
  occluders it accepts, or whether the encounter requires this route.
- The official manual describes a short stun. The selected positive
  run resolves the follow-up promptly and does not measure the duration.

## Adjacent systems and history

- Action Planner can coordinate commands elsewhere. The selected
  operation is sequential in live time.
- A separate optional objective counts study guards. It supplies
  no evidence for a mandatory score check on this stair.

## Normalised genome

| Type | Active gene IDs | Scope |
| --- | --- | --- |
| Action | `ACT-161`, `ACT-189`, `ACT-491`, `ACT-1138` | Aim the close strike, order movement, relocate the body and address the swap |
| System behaviour | `SYS-215`, `SYS-2447` | Settle the separate strike; exchange two occupied positions and stun the hostile |
| Constraint | `CON-077` | Directed, occluded sight with posture-sensitive exposure |
| Information | `INF-420`, `INF-670` | Inspect an observer separately from an eligible ability target |
| Objective | none | Bounded local route with no observed dedicated verdict |
| Time | `TIM-003` | Commands, movement and stun resolve in live time |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `993` (`GAME-0001`–`GAME-0993`).
- Exact genome matches: none.
- Tied near matches: `GAME-0429` — Commandos: Behind Enemy Lines (`7 / 19 = 0.368421`).
- Supported combination subsets: none.
- Scan date: 2026-12-11.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0429` Commandos: Behind Enemy Lines | `ACT-161`, `ACT-189`, `ACT-491`, `CON-077`, `INF-420`, `SYS-215`, `TIM-003` | Both expose one selected observer's near and far vision while separately commanding specialist movement, strikes and body handling. Commandos uses a shared raft crossing and an explosive relay objective. Sumerian Six uses a target-specific preview and changes which two positions are occupied, producing an allied follow-up on the displaced soldier. | Near, `0.368421`. |

- New genes: `ACT-1138`, `SYS-2447`.
- Classification result: `New gene`.
- Evidence and reasoning: directed sight and local commands reuse
  established boundaries. The addressed positional exchange is
  distinct from its two-actor movement and stun result.

### Preserved research notes

- New genes: `ACT-1138`, `SYS-2447`.
- Classification result: `New gene`.
- Evidence and reasoning: directed sight and local commands reuse
  established boundaries. The addressed positional exchange is
  distinct from its two-actor movement and stun result.

## Taxonomy impact

- Registry changes: two Active genes and eight reused genes.
- Taxonomy-change record: [Taxonomy Change 730](../../../research/taxonomy-changes/TAXONOMY_CHANGE_730.md).
- Candidate terms: remote hostile exchange partner, paired
  relocation and a separate temporary stun follow-up.

## Negative results

- The ability preview does not commit the exchange.
- The cast alone does not defeat the exchanged soldier or remove
  the other observers' perception.
- No verified combination is a proper subset of the scoped genome.

## Delta summary

Scope: outside-stair Swap Places prompt, the first exchange and
separate strike, then renewed movement while a second soldier's
vision remains active.

## New facts

- [Observation | Corroborated | High] An existing hostile changes
  positions and remains separately attackable while stunned. SUM-002–SUM-005.

## New genes

- [Observation | Corroborated | High] `ACT-1138`, `SYS-2447`.

## New combinations

- [Observation | Direct | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_730`.

## New questions

- Which occluders deny the cast independently of the target's
  distance and the stance of the caster?

## Next recommended game

- [Hypothesis | Limited | Medium] *Sin and Punishment*, Japanese Nintendo 64.
- Optimisation criterion: isolate an early projectile interaction
  with the close-range blade and verify what happens to the projectile.
- Expected information gain: distinguish ammunition aimed from
  the current character from an incoming object redirected by contact.
