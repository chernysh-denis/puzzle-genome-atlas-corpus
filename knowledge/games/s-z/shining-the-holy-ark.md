---
game_id: GAME-0836
slug: shining-the-holy-ark
game_title: Shining the Holy Ark
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-019
    - ACT-341
    - ACT-1013
  system:
    - SYS-2206
    - SYS-2207
    - SYS-2208
  constraint:
    - CON-756
    - CON-937
  information:
    - INF-722
  objective:
    - OBJ-029
  time:
    - TIM-033
---

# Game: Shining the Holy Ark

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: the commercial English North
  American Sega Saturn disc, product 81306, released in
  1997. Disc catalogues record version 1.003. Sega of
  America's booklet defines the control and battle rules.
  The English recording matches those rules. Its exact
  region, disc revision and playback hardware were not
  verified.
- Structured target: PLAT-SEGA-SATURN, the initial
  Desire Mine visit, with Arthur, Rodi and Melody.
  Follow the Muran recruitment and one later ordinary
  Bat-and-Ghost encounter near the EXIT sign.
- Entry: the wall recess that holds Muran. Face it and
  use Check. Establish the single recruited Succubus
  and her icon before approaching the sampled fight.
  Intervening routine fights are outside this packet.
- Primary decision loop: orient through the mine and
  retain an available helper type. Use the enemy
  arrival direction to decide whether to deploy the
  active pixie during the opening window. Then assign
  each eligible party member's command for the ordinary
  round. Resolve remaining hostiles and read the rewards.
- Exit: Bat's group is defeated and its ordinary
  and pixie reward lines complete. Stop when dungeon
  movement resumes, before healing or the next fight.
- Included: first-person local movement and facing,
  one wall Check, permanent recruitment, active type
  indication, direction-qualified timely deployment,
  damage before the round, normal command batching
  and the resulting gold and experience readouts.
- Excluded: earlier plot battle, intervening encounters,
  further recruits, grouping several pixies of one type,
  item-drop odds, exact damage and reward formulas,
  other dungeon sections, other regional rulesets,
  cheats, modifications and later media.
- Potential scoped modules: compare a mismatched type
  and missed launch, or compare one helper with a
  larger group under repeatable encounter inputs.
- Direct-play status: no personal Saturn session,
  controller trace or disc inspection. The printed North
  American rules were compared with silent frames of
  an English playthrough in the background.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `SHA-001` | The North American retail disc is labelled 81306 and the disc record identifies version 1.003. The observed playthrough is English. | Observation | Corroborated | High | P1 cover, P2 disc documentation, W1 title and game text. |
| `SHA-002` | Facing the recess and using Check reveals Muran. The text identifies her as a Succubus, confirms she joins and a corresponding icon stays available in the corridor. | Observation | Corroborated | High | P1 printed pp. 7 and 16, W1 30:27–30:54 and 32:08–32:11. |
| `SHA-003` | The handbook permits one correctly timed pre-round launch of an available type that matches an enemy approach. Succubus matches left. It also allows one matching type for a mixed arrival. | Observation | Corroborated | High | P1 printed p. 16, W1 32:10–32:19. |
| `SHA-004` | Muran scores 9 on Bat and 9 on Ghost before the first command screen in the sampled fight. Successful activation reaches the observed group. | Observation | Direct | High | W1 32:11–32:20. |
| `SHA-005` | Eligible characters choose a command before the round. The manual specifies agility-based round order. The sample contains party and hostile actions, a second Fight menu and the final hostile defeat. | Observation | Corroborated | High | P1 printed pp. 13–15, W1 32:19–32:37. |
| `SHA-006` | The fight reports 31 gold and 5 experience, with separately attributed pixie lines of 2 gold and 5 experience. The route and helper availability resume. | Observation | Corroborated | High | P1 printed p. 16, W1 32:37–32:42. |

## Basic data

- Origin: credited to Sonic Software Planning in
  Sega's North American manual. Published by Sega.
- Family: FAM-015. The party uses a recruited helper
  for a separate timed role before direct commands.
- P1: [Sega of America's instruction booklet](https://archive.org/download/Shining_The_Holy_Ark_1997_U/Shining_The_Holy_Ark_1997_U.pdf),
  printed pp. 7, 13–16. It ties Check to the front area,
  describes the one-command party round and maps helper
  types to encounter-entry directions.
- P2: [North American package and disc listing](https://www.satakore.com/sega-saturn-game%2C%2C81306%2C%2CShining-the-Holy-Ark-USA.html)
  and [disc preservation catalogue](https://redump.info/discs?dumper=Specialt1212&letter=S&sort=serial).
  They identify the serial and the catalogued 1.003
  release. No exact retail day is used.
- W1: [NintendoComplete's English full playthrough](https://www.youtube.com/watch?v=87bCXG2m-EM&t=1827s).
  Inspect recruitment at 30:27–30:54 and the bounded
  Bat-and-Ghost encounter at 32:08–32:42. The witness
  is used for the observed outputs, while input
  bindings and the full direction table come from P1.

## Mechanical decomposition

### Action Genes

- `ACT-008`: directly move and turn the party's
  first-person view through the mine passages.
  Turning changes the accessible frontal Check target.
  `SHA-002`.
- `ACT-341`: face the correct wall recess and
  commit Check. The resulting interaction opens
  Muran's recruitment message. `SHA-002`.
- `ACT-1013`: preselect an available helper type
  with L or R when needed, then use A or C as the
  monsters first appear. In this sample Muran's
  Succubus type is available before arrival. The
  recording does not identify the physical button.
  `SHA-003`, `SHA-004`.
- `ACT-019`: choose the ordinary unit command and
  its foe or ally, as required. The party selects
  actions for the remaining Bat and Ghost. `SHA-005`.

### System Genes

- `SYS-2206`: a timely, direction-qualified helper
  launch applies damage before ordinary commands
  become available. Although only one group is
  launched, the Bat and Ghost each receive 9.
  The sample does not assign each opponent a
  separately observed approach direction. `SHA-004`.
- `SYS-2207`: victory after support shows a
  separately attributed gold and experience return.
  The visible report distinguishes regular reward
  lines from the pixies' contribution. No stacking
  rule or rate is derived. `SHA-006`.
- `SYS-2208`: uncovering the hidden pixie adds
  her to an available support type beyond the
  discovery scene. Muran's icon returns after
  the encounter. `SHA-002`, `SHA-006`.

### Constraint Genes

- `CON-937`: at most one type contributes a single
  opening launch. The active type must be available
  and match at least one of the arrival directions.
  The rule distinguishes front Pixie, above Fairy,
  left Succubus, right Incubus and ground Leprechaun.
  Only Succubus success is observed here. `SHA-003`.
- `CON-756`: before normal resolution, one command
  can be scheduled for each active eligible party
  member. The pixie opener belongs to an earlier
  opportunity. `SHA-005`.

### Information Genes

- `INF-722`: the view shows the arriving enemy
  motion and the current helper icon. Together they
  indicate whether the prepared launch is appropriate.
  The animation supplies the opportunity rather than
  an exact countdown. `SHA-002`, `SHA-003`.

### Objective and Time Genes

- `OBJ-029`: defeat both required monsters before
  the party is defeated to settle this encounter.
  `SHA-005`, `SHA-006`.
- `TIM-033`: after the special opening, select the
  ordinary party batch, then resolve the actors'
  interleaved actions. If a foe remains, planning
  returns. `SHA-005`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| First visit, wall recess ahead | Face the recess and use Check | The game reveals Muran, identifies her as a Succubus and adds her to the group | A local directional check makes persistent support available | `SHA-002` |
| Near EXIT, Muran is active and the two monsters arrive | Launch the active type during the appearance window | Muran sweeps in before the command menu. Bat and Ghost each receive 9 | Entry direction and timing gate a single early support attack | `SHA-003`, `SHA-004` |
| The two monsters remain after the early hit | Use Fight and commit the party's ordinary commands | Bat falls, Ghost remains into the next round and both sides act during normal resolution | The helper attack precedes a separate command round | `SHA-005` |
| Final Ghost survives into the next command round | Commit the final attack and acknowledge the result | Ghost is exhausted. Read 31 gold and 5 experience, plus the pixies' lines of 2 gold and 5 experience, then resume movement | The completed encounter reports the support contribution separately | `SHA-005`, `SHA-006` |

## Strategic and experiential structure

The corridor view determines what Check addresses, and
the direction of arrival determines whether the prepared
helper can intervene. The launch has a short opportunity
before the turn menu. Successful support reduces starting
hostile health and adds a separately reported reward.
Ordinary command selection still determines who finishes
the encounter and whether the party survives.

## Replay and variation

- Fixed rules: one active helper type at a time, a
  direction match and timed launch, separate ordinary
  rounds and a finite encounter group.
- Variable: the encountered roster, arrival, helper
  roster and party health at the room boundary. The
  specific route and battle are witnessed, not promised
  on every passage into the corridor.
- No timer length, opponent generation formula,
  damage scaling, payout cap or item-drop probability
  is inferred from the sample.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-019`, `ACT-341`, `ACT-1013` | local facing, party command and target, Check and helper launch |
| System | `SYS-2206`, `SYS-2207`, `SYS-2208` | early damage, separate support proceeds and retained recruit |
| Constraint | `CON-756`, `CON-937` | one command each; one matching support onset |
| Information | `INF-722` | active type icon and relative approach |
| Objective | `OBJ-029` | both Bat and Ghost defeated |
| Time | `TIM-033` | party batch followed by interleaved automatic round |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `835` (`GAME-0001`–`GAME-0835`).
- Exact genome matches: none.
- Tied near matches: `GAME-0688` — Lunar: Silver Star Story Complete (`4 / 16 = 0.250000`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0688` — Lunar: Silver Star Story Complete | `ACT-019`, `CON-756`, `OBJ-029`, `TIM-033`: choose one command per eligible ally, resolve an interleaved round and clear a finite hostile set. | Lunar's sampled battle uses field position, target reach and visible damage states to plan the round. Shining the Holy Ark recruits a separate helper in the corridor and can use its arrival-matched attack before the first command menu. | Near, `0.250000` |

## Taxonomy impact

Reuse six definitions and admit six for the support
input, timing and direction gate, feedback, retained
recruitment, early damage and separate reward. See
[TAXONOMY_CHANGE_576](../../../research/taxonomy-changes/TAXONOMY_CHANGE_576.md).

## Adjacent systems and history

The booklet documents all five pixie types and
points out that members of a type can accumulate.
Additional recruits and other encounter rules are
outside this single-helper packet.

## Delta summary

Add the North American rules for one supported
mine encounter with English and Ukrainian web and
research records and original art of the opening.

## New facts

- Muran is retained after discovery and can be
  sent when the arrival is compatible.
- The supportive opening damages both sampled
  opponents and is followed by a separate
  ordinary battle and reward.

## New genes

- `ACT-1013`, `SYS-2206`, `SYS-2207`, `SYS-2208`,
  `CON-937` and `INF-722`.

## New combinations

- None. No verified combination is a proper subset of this
  genome.

## Taxonomy changes

- Six operational definitions accepted as described above.

## Negative results

- No physical controller, console capture configuration
  or disc checksum verified for the witness.
- No universal target coverage or exact formula derived
  from this single successful two-target launch.
- No failed timing or wrong-type comparison was recorded
  for the same Bat-and-Ghost group.

## Follow-up

Compare matched and mismatched helper types against the
same entry, then record the effects of a larger group.
