---
game_id: GAME-0747
slug: monument-valley-3
game_title: "Monument Valley 3"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-085
    - ACT-096
  system:
    - SYS-122
    - SYS-123
  constraint:
    - CON-144
  information:
    - INF-001
  objective:
    - OBJ-026
  time:
    - TIM-002
---

# Game: Monument Valley 3 — rotate the opening bridge and reach the mentor

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The wheel, cream walkway, sea and mentor's landing are local instance
parameters.

## Analysis scope

- Version / ruleset: English standalone commercial iOS App Store edition,
  app 6443563379, distributed from 3 December 2025. The first two
  chapters are playable before the full-game unlock. The Apple listing
  establishes the iOS release and the developer dates the mobile return.
  The two standalone mobile walkthroughs identify the release line but
  do not establish their individual device, OS or build.
- Structured analysis target: `PLAT-IOS`, the standalone edition and
  opening architecture in `knowledge/platforms/games.json`.
- Primary decision loop: read the fixed view, turn the marked local
  bridge to align the path, then select reachable walking surfaces.
  Continue to the occupied upper landing.
- Entry and exit: begin at controllable Noor on the lower path with
  the handle and the waiting mentor already visible. Stop on first
  arrival beside the mentor, before their shared platform separates.
- Included: one local in-world rotary control, the visible disconnected
  and aligned configurations, the stable route and separate destination
  commands, automatic walking between bends and arrival by the mentor.
- Excluded: the later platform separation and lighthouse interaction,
  boat navigation, additional chapters, the full unlock, the Garden of
  Life expansion and the separately identified Netflix application.
  The exact rotation limit, input queuing, inaccessible tap response
  and navigation mesh are outside the evidence.
- Direct-play status: no personal app launch, purchase or device
  measurement. Two attributed standalone mobile traces and one older
  Netflix comparison were inspected as muted stills in the background.
  The latter witnesses only continuity of the opening sequence.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MV3-001 | The iOS App Store lists a standalone application by ustwo games with its own identifier and two chapters playable before unlock. The developer identifies the standalone mobile return on 3 December 2025. | Observation | Corroborated | High | P1 listing and version history; P2 date and distribution links; P4 earlier product |
| MV3-002 | The lower walkable run and the occupied upper landing are visible together. A marked in-world wheel turns the intervening bridge, with the resting landings and viewpoint fixed during the manipulation. | Observation | Corroborated | High | P3 monument manipulation; W1 0:08–0:24; W2 0:39–0:51 |
| MV3-003 | A turning bridge passes through angled intermediate poses. The subsequent stable pose joins the lower and upper runs in projection, and Noor walks across the aligned joins. The traces establish the working settled orientation. They do not test a tap during rotation or reveal depth coordinates. | Observation | Corroborated | Medium | P3 perspective framing; W1 0:20–0:34; W2 0:45–1:01; W3 opening comparison |
| MV3-004 | The on-screen instruction prompts tapping a path to move Noor. After alignment, Noor walks across intervening bends toward selected points while the bridge stays put. The witnesses show staged progress and need not use identical waypoint counts. | Observation | Corroborated | High | W1 0:12–0:15 and 0:25–0:40; W2 0:39–1:08 |
| MV3-005 | Noor reaches the occupied upper landing before the scripted separation. The two witnesses spend different times at the disconnected geometry without a puzzle timer, forced move or failed attempt. | Observation | Corroborated | High | W1 0:02–0:22 and 0:38–0:53; W2 0:23–0:46 and 1:03–1:16 |
| MV3-006 | The instructional copy and pulsing wheel mark an action and its control. The recorded sequence does not isolate a changing highlight that distinguishes currently admissible destinations before selection. | Observation | Corroborated | Medium | W1 0:08–0:15 and 0:24–0:40; W2 0:39–1:08 |

## Basic data

- Origin: Monument Valley 3 by ustwo games. The December 2024 Netflix
  mobile release and the December 2025 commercial iOS distribution are
  distinct distribution targets.
- Mechanical family: FAM-014 for a local physical transform that changes
  route connectivity under the same projection.
- Official-source documents reviewed 2026-11-27:
  - **P1:** [Apple App Store, standalone Monument Valley 3](https://apps.apple.com/us/app/monument-valley-3/id6443563379).
    Identifies the seller, supported hardware, English language, first
    two chapters and in-app full unlock. Version history lists 1.5 on
    3 December 2025. That date does not identify the footage's build.
  - **P2:** [ustwo games, December 2025 commercial distribution trailer](https://www.youtube.com/watch?v=_QwzT6YP-5U).
    The developer's date and description identify the mobile return
    and point to the standalone product. The trailer's expansion
    images do not establish the opening sequence.
  - **P3:** [ustwo games, Monument Valley 3 product overview](https://ustwogames.co.uk/our-games/monument-valley-3/).
    Identifies Noor, perspective-dependent scenery and environmental
    manipulation. Sailing has a separate description.
  - **P4:** [ustwo games, original 2024 launch announcement](https://ustwogames.co.uk/news/monument-valley-3-is-here/).
    Identifies the earlier Netflix distribution separately.
- Attributed gameplay traces:
  - **W1:** [TA Plays Games, December 2025 standalone mobile opening](https://www.youtube.com/watch?v=7wWKqHDwhTk&t=8s).
    Shows a marked wheel, tutorial text, its turn around 0:22, and
    Noor beside the mentor around 0:40.
  - **W2:** [All iN oNe 68 Gaming, December 2025 standalone mobile opening](https://www.youtube.com/watch?v=jkZ74hyWey0&t=39s).
    Shows the waiting geometry, turn around 0:46–0:51, walking and
    arrival before the two platforms separate.
  - **W3:** [App Unwrapper, earlier Netflix mobile walkthrough](https://www.youtube.com/watch?v=EjXQPUj7M5g&t=8s).
    The separate release is identifiable through the opening and its
    [author's walkthrough page](https://www.appunwrapper.com/2024/12/10/monument-valley-3-complete-walkthrough-guide/).
    It is a continuity comparison only.
- Claim IDs: MV3-001 to MV3-006.

## Mechanical decomposition

### Action Genes

- ACT-085: turn the marked in-world handle to operate the attached
  bridge. The landings and the viewing frame stay put during the
  manipulation (MV3-002, MV3-003).
- ACT-096: choose a reachable path point with a tap. Noor can cover
  several intermediate bends between selected points (MV3-004).

### System Behaviour Genes

- SYS-122: the settled title-local bridge pose makes the visibly
  projecting joins traversable. The early disconnected orientation
  and intermediate turn remain visibly distinct. The graph is a
  rule model of the observed transition, not a claim about shipped
  code or coordinates (MV3-002, MV3-003).
- SYS-123: a path selection sends Noor along the connected run.
  Walking across its intermediate segments is automatic (MV3-004).

### Constraint Genes

- CON-144: the demonstrated new traversal uses the settled connected
  arrangement. An intermediate wheel gesture is visually distinct
  from the committed walking state. This classification describes the
  observed route; input rejection or buffering is untested (MV3-003).

### Information Genes

- INF-001: the initial position, occupied target, intervening
  geometry and marked handle are visible together. The same frame
  exposes the connection after the turn (MV3-002, MV3-003).

### Objective Genes

- OBJ-026: connect the route and take Noor to the waiting mentor on
  the upper landing. Arrival there is the end of this packet, before
  the separate scripted transition (MV3-005).

### Time Genes

- TIM-002: the disconnected geometry waits for the player to act.
  The puzzle's sequence advances at the player's pace. Water and
  tutorial animation remain presentation (MV3-002, MV3-005).

## Reproducible transitions

| Before | Action | Local resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Noor stands on the lower run with the mentor above | Read the path and marked wheel | Upper landing stays isolated in the fixed view | A separate route change is required | MV3-002 |
| The gap is visible and the handle is accessible | Turn the wheel within its local travel | One bridge turns across intermediate poses and aligns at rest | Projection at the settled pose admits the shown connection | MV3-003 |
| The bridge is aligned and Noor is below | Tap a connected point beyond the initial segment | Noor walks via the intermediate bends | Selecting a target delegates route steps | MV3-004 |
| Noor has a connected route to the upper landing | Continue choosing reachable points toward the waiting figure | Noor arrives beside the mentor before the deck separates | The opening architecture task has a local completion | MV3-005 |

## Strategic and experiential structure

Read the gap from the unchanged view. The wheel is the route-changing
affordance. Once the bridge aligns, focus shifts from arranging the
path to choosing a reachable destination. Waiting at the first state
does not consume a play resource or close the attempt.

## Replay and variation

Both recordings show the same authored approach and landing, with a
different time spent before the turn. The captures do not establish
the exact maximum direct walking command or a unique waypoint count.

## Adjacent systems and history

[Monument Valley](monument-valley.md) also connects projected nodes
with a local rotary mechanism before a destination command. Its
record separately documents changing reachability marks. The
sequels' shared perspective vocabulary alone does not establish
feature parity. [Fez](../a-f/fez.md) changes the global viewing frame.

## Normalised genome

- Action: ACT-085, ACT-096.
- System Behaviour: SYS-122, SYS-123.
- Constraint: CON-144.
- Information: INF-001.
- Objective: OBJ-026.
- Time: TIM-002.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `746` (`GAME-0001`–`GAME-0746`).
- Exact genome matches: none.
- Tied near matches: `GAME-0093` — Monument Valley (`8 / 9 = 0.888889`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Monument Valley (GAME-0093)](monument-valley.md) | ACT-085, ACT-096, CON-144, INF-001, OBJ-026, SYS-122, SYS-123, TIM-002 | Both pair a local bridge turn and settled projected join with a destination-commanded walk. The first game has evidence of changing reachability marks. The third game's bounded traces do not establish that additional rule. | Near, `0.888889`. |

## Taxonomy impact

Reuse the original rotary bridge and destination vocabulary. Keep
pre-selection eligibility marking separate from a prompt or mechanism
highlight.

## Negative results

- The rotation is local to the bridge. This passage supplies no
  independent change in the global camera angle.
- No separate pre-selection reachability overlay was isolated in the
  bounded captures. No claim is made about all later scenes.
- The trace ends before the shared platform separates or a boat or
  lighthouse becomes a new task.

## Delta summary

Add one reviewed commercial iOS opening from the visible gap through
the mentor arrival, with two localized game presentations.

## New facts

- The marked wheel changes the bridge state while the projection
  remains fixed.
- In the aligned state, path selection produces automatic walking
  across the bends, reaching the mentor before the next sequence.

## New genes

None. Eight existing genes account for the scoped rules.

## New combinations

None. COMB-0093 requires explicit pre-selection reachability marking. Its other rules appear in the opening, but the additional information rule is unconfirmed.

## Taxonomy changes

No definition change. The observed signature reuses the established
rotation, projection, destination and arrival boundaries.

## Next recommended game

Continue Selection 066 with UFO 50 on Windows.

## Why this game

The early bridge gives a short release-visible instance of local
rotation, projected connectivity and destination-commanded travel.

## Review status

Reviewed 2026-11-27 for the standalone iOS opening. The evidence
combines publisher records and platform-labelled mobile witnesses.
Exact recording devices, build and untested input cases remain open.
