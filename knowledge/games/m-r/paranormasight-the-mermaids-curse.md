---
game_id: GAME-0849
slug: paranormasight-the-mermaids-curse
game_title: "PARANORMASIGHT: The Mermaid’s Curse"
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-008
  system:
    - SYS-2240
  constraint:
    - CON-460
  information:
    - INF-372
    - INF-737
  objective:
    - OBJ-413
  time:
    - TIM-003
    - TIM-053
---

# Game: PARANORMASIGHT: The Mermaid’s Curse

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: commercial English Nintendo Switch eShop
  base game, released February 19, 2026. Use the launch-period
  rules before the April 1.1 update. The March Switch recording
  corroborates the route. The installed build number, console
  revision and account region are unverified.
- Structured target: PLAT-NINTENDO-SWITCH, solo main story,
  Yuza Minakuchi's opening return to the Southern Sea dive.
- Entry: the Storyteller addresses the player after the first
  failed story outcome and prepares the return to the opening dive.
  The preceding tutorial and town conversations establish context.
- Primary decision loop: read the direction suggested after the
  dead end and return to the earlier dive. Use the available
  view and movement controls to turn from the usual gathering
  direction. Approach the question-mark opening in the seabed
  while air remains. Follow the authored scene through to its
  first settled post-encounter choice.
- Positive terminal: after approaching the marked opening,
  the submerged encounter and opening titles play, then the
  scripted Dive Failed menu offers Retry and Stop Diving. Stop
  before choosing either command. A normal gather-and-return
  resolves its harvest without completing this lead.
- Included: the Storyteller's directional clue and return,
  ordinary dive continuation as a control case, rotating the
  view and swimming, local prompts, air while steering,
  the marked approach and takeover, and the witnessed handoff.
- Excluded: earlier dialogue choices, route-wide harvesting or
  skill optimisation, exact swim and air constants, proving the
  marker is gated by any hidden chapter flag, branch access via
  the Story Chart, later seal and Recollection puzzles, endings,
  other platforms and later patches.
- Potential scoped modules: test approach without receiving the clue
  on an authenticated release, or compare the regular buoy-to-boat
  return against the later dive that revisits the same opening.
- Direct-play status: no personal Switch execution, build digest,
  or controller telemetry. A post-release Switch playthrough was
  reviewed through silent background frames. A post-launch guide
  and official product material corroborate the observed boundary.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `PM-001` | The standalone commercial title released digitally for Nintendo Switch on February 19, 2026. Its publisher describes panning to find clues and underwater movement under an oxygen constraint. | Observation | Corroborated | High | P1, P2, P3. |
| `PM-002` | After the first fatal outcome, the Storyteller tells the player the path is unchanged, returns play to the earlier diving experience and suggests checking behind the initial heading next time. | Observation | Corroborated | High | W1 1:24:27–1:26:55, S1 opening chapters. |
| `PM-003` | The returned sequence still allows ordinary gathering. The observed ordinary sortie ends by surfacing to the boat and reports eight items and 212 points. The next dive again starts on the ordinary seabed with air available. | Observation | Direct | High | W1 1:26:55–1:28:26; P3 describes underwater gathering generally. |
| `PM-004` | Turning from the starting heading exposes a different lane beside the line and a yellow-orange question mark among rocks. Swimming to the marked opening leads to an authored descent and encounter with a likeness of the diver. The blue air bar has charge near the approach. | Observation | Corroborated | High | W1 1:28:21–1:28:59, S1 dive reprise, P1 released product premise. |
| `PM-005` | The encounter plays into the opening title and then triggers the familiar Dive Failed surface. The failed-dive menu exposes both stop and retry choices. This is a witnessed story transition and local terminal, independent of earning harvest points. | Observation | Corroborated | High | W1 1:28:41–1:29:36, S1 dive reprise. |

## Basic data

- Release / origin: Square Enix, February 19, 2026, digital base title.
- Platform or physical form: Nintendo Switch eShop, English
  presentation, one player. The recorded build was not inspected.
- Puzzle families: FAM-011 for returning to the earlier scene with
  a new instruction and FAM-012 for using that information in a
  spatial search. The common air budget still governs ordinary
  movement before the authored encounter.
- P1: [Nintendo's Switch product listing](https://www.nintendo.com/en-gb/Games/Nintendo-Switch-download-software/PARANORMASIGHT-The-Mermaid-s-Curse-3016608.html),
  for product boundary, languages, release date and encounter premise.
- P2: [Square Enix North America product record](https://press.na.square-enix.com/PARANORMASIGHT-The-Mermaids-Curse),
  for commercial origin, released platform and date.
- P3: [Square Enix product mechanics notes](https://www.square-enix.com/asia/newsportal/en/topics/paranormasight-tmc/post03.html),
  for scene observation, underwater gathering, air and named encounter context.
- P4: [Publisher's later Version 1.1 notes in its Steam announcements](https://store.steampowered.com/news/posts/?enddate=1776309343&feed=steam_community_announcements),
  for separating later puzzle and hint adjustments. The notes do
  not establish a change to this specific Switch route.
- W1: [Drimezan's commercial-era Switch playthrough](https://www.youtube.com/watch?v=8zDs2zhpglg&t=5040s),
  published March 13, 2026. The analysed excerpt is 1:24:27–1:29:36.
  The normal first post-cue dive and alternate second approach are
  separate. Silent frame review preserves the player's on-screen
  decisions without interpreting real-world button timing.
- S1: [Zhiqing Wan's release-week playthrough guide](https://retconmagazine.com/paranormasight-the-mermaids-curse-full-walkthrough/),
  the sections on the opening boat and the following dive. The
  written route independently supports the directional cue,
  marked opening, takeover, titles and failure-screen sequence.

## Mechanical decomposition

### Action Genes

- `ACT-008`: turn the view and actively swim toward the chosen
  area. The new target is off the initial forward route. `PM-004`.

### System Genes

- `SYS-2240`: entering the neighbourhood of the marked opening
  hands the movement and framing to the authored descent sequence.
  The resulting local failure display follows the story encounter.
  `PM-004`, `PM-005`.

### Constraint Genes

- `CON-460`: before takeover, ordinary underwater action
  consumes a finite air reserve. Returning to the boat takes
  a traversable ascent and lets gathering settle. `PM-003`, `PM-004`.

### Information Genes

- `INF-372`: the underwater view shows the movement context,
  return action and local points of interest. The question-mark
  cue becomes visible near the unfamiliar opening. `PM-003`, `PM-004`.
- `INF-737`: after the path's fatal outcome, the Storyteller
  gives a directional clue for the earlier state that the player
  will revisit. It guides where to look within the dive.
  `PM-002`.

### Objective Genes

- `OBJ-413`: follow the replay clue to the marked alternate
  encounter and settle its successor scene. Completion in the
  analysed sequence is the reached narrative handoff, with a
  local failure label and no harvest award required. `PM-005`.

### Time Genes

- `TIM-003`: air and movement advance while the diver chooses
  the direction and controls the approach. `PM-003`, `PM-004`.
- `TIM-053`: a completed dead-end narrative path returns to
  an earlier controllable situation with a newly supplied lead.
  The player can choose a changed action there. `PM-002`, `PM-003`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| First story outcome has settled | Continue the Storyteller's explanation | A direction to check is disclosed before control returns to the early dive | Information crosses the return to an earlier scene | `PM-002` |
| Earlier surface setup is available again | Follow the ordinary gathering route and return to the boat | The run reports eight items and 212 points, with Dive still available | A normal dive can settle without doing the narrative task | `PM-003` |
| Fresh underwater control faces the ordinary route | Turn and swim into the rocky lane beyond the line | A yellow-orange question mark marks the opening in W1 near 1:28:36 | The clue directs a spatial search outside the initial view | `PM-004` |
| Diver approaches the marked lip with air remaining | Continue toward the opening | At about 1:28:40–1:28:42 the free-swim view gives way to an authored descent and encounter | Physical approach leads into the separate scene | `PM-004` |
| Authored encounter has played | Continue the title sequence until the next actionable menu | Dive Failed shows Stop Diving and Retry at 1:29:34 | The story transition is complete before the next independent dive choice | `PM-005` |

## Strategic and experiential structure

The early dead end changes the information available to the
player. The important decision after the return is where to
search, even though gathering remains legal. The marker,
last live air display and new scene give separate evidence
for orientation, physical approach and story progress.

## Replay and variation

- W1 visibly completes an ordinary gather-and-return after the cue
  before trying the changed direction. A different witness order is
  not required to compare the two outcomes.
- The evidence supports approaching the opening from the other side
  of the initial view. It does not isolate an exact yaw, activation
  radius or controller button frame.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-008` | local heading and swimming |
| System | `SYS-2240` | marked approach, authored motion and handoff |
| Constraint | `CON-460` | finite air and return access during live swimming |
| Information | `INF-372`, `INF-737` | world action, local marker and directional clue carried by the player |
| Objective | `OBJ-413` | trigger the alternate encounter and settle the narrative handoff |
| Time | `TIM-003`, `TIM-053` | live air before transition and authored return to earlier control |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `848` (`GAME-0001`–`GAME-0848`).
- Exact genome matches: none.
- Tied near matches: `GAME-0433` — Ecco the Dolphin (`3 / 14 = 0.214286`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0433` — Ecco the Dolphin | `ACT-008`, `CON-460`, `TIM-003`: choose live underwater movement with finite air before the next handoff. | Ecco maintains a swimming route through air pockets, threats and rock geometry to an ordinary level exit. PARANORMASIGHT returns the player to early diving with a directional lead. Reaching the marked opening yields an authored encounter and then ends the dive. | Near, `0.214286` |

## Taxonomy impact

Reuse four established rules. Add four for the authored return,
directional lead, proximity handoff and its narrative objective.
See [TAXONOMY_CHANGE_589](../../../research/taxonomy-changes/TAXONOMY_CHANGE_589.md).

## Adjacent systems and history

The route later reaches boat dialogue and a Recollection prompt.
Those later chapter mechanics do not participate in the first
post-encounter result analysed here. Version 1.1 adjusted hints
and puzzles generally. This analysis does not extend to its
revised build.

## Delta summary

Add the commercial Switch opening replay and its clue-led
underwater transition.

## New facts

- The earlier setting remains playable after the directional cue,
  and an ordinary sortie can still end with a harvest result.
- Approaching the marked opening from the changed direction
  starts the authored encounter before visible air is gone.

## New genes

- `SYS-2240`, `INF-737`, `OBJ-413` and `TIM-053`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Four operational boundaries added. Previous signatures and
  definitions are preserved.

## Negative results

- No authenticated console session, exact installed version,
  controller trace or independent threshold measurements.
- No proof that reading the Storyteller's line is an internal
  prerequisite for the opening's presence.

## Follow-up

Compare the same opening before and after the directional cue
on a verified retail build. Capture the eligible input,
air reading and first frame of automatic camera control.
