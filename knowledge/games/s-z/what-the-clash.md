---
game_id: GAME-0982
slug: what-the-clash
game_title: "WHAT THE CLASH?"
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-021
  system:
    - SYS-2429
    - SYS-2430
  constraint: []
  information:
    - INF-823
  objective: []
  time:
    - TIM-003
---

# Game: WHAT THE CLASH? — Select ICE, reveal CURLING and score past an open end

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
An ordinary TENNIS round uses a net and a small bouncing ball.
Between rounds, the chosen ICE card combines with the opponent's LONG
card. The next exchange uses sliding coloured stones and a shared ball.

## Analysis scope

- Version / ruleset: full Apple Arcade release for iPhone, May 1,
  2025, App Store ID `1668359542`, `PLAT-IOS`. Scope uses the
  launch-window phone touch interface. The exact build number and
  iPhone model of the run are not shown.
- Entry: play the first ordinary TENNIS round in the sampled match.
  Begin the detailed comparison in the closing live exchange, where
  teal is defending the near side and controls its hand by touch.
- Primary decision loop: resolve the ordinary net rally, then
  commit ICE from the offered cards. The opposing LONG card is
  revealed alongside it and the game announces CURLING. Observe
  the first scored point on the rail-bounded lane and the local
  ball restart before continuing.
- Exit: red scores after the white ball goes beyond the near edge.
  The ball resets and the point marker settles. Stop at the new
  state for the next point, before the later result and new cards.
- Included: touch-controlled positioning, the ordinary point and
  round win, one nonterminal card transition, both revealed card
  identities, the altered contact and scoring space, and the
  first new point and local restart.
- Excluded: exhaustive card combinations, season or cosmetic
  progression, other activities, later controller and shared-screen
  updates, and live network timing.
- Direct-play status: no independent iPhone session. The launch
  window is supported by Apple and Triband. R1 shows a portrait
  iOS touch run from the release window and the complete scoped
  transition. No build checksum, exact touch coordinates, or
  adjudication branches outside the observed exchange are claimed.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| CLH-001 | Apple and Triband released WHAT THE CLASH? for Apple Arcade on May 1, 2025. iPhone supports the touch play used by the scoped release-window evidence. | Confirmed | Corroborated | High | P1, P2, P3, R1 |
| CLH-002 | Ordinary TENNIS uses touch positioning with a racket, net and small bouncing ball. In the closing baseline rally teal returns the ball over the net; it passes the far receiver and the round awards teal one trophy. | Confirmed | Corroborated | High | R1, S1, S2 |
| CLH-003 | Between rounds the player chooses ICE from the visible offer. The two committed cards are revealed as ICE and the opponent's LONG. The resulting pre-round screen names CURLING and displays both icons. | Confirmed | Corroborated | High | P2, R1, S1, S2 |
| CLH-004 | CURLING loads a netless track with side rails, small coloured stones and a large white shared ball. A red stone contacts the white ball and sends it toward the near side. | Confirmed | Direct | High | R1 |
| CLH-005 | The white ball passes the near end without a return. Red receives the point, the white ball returns to the middle and a final-point warning appears. The point marker represents a new in-round score, distinct from the preceding round award. | Confirmed | Direct | High | R1 |

## Basic data

- Release / origin: developed and published by Triband.
- Mechanical family: `FAM-016`, rule and interface manipulation.
  Decisions on two card offers select the playable rules for the next
  round. That selection ends before ordinary live movement resumes.
- Primary sources:
  - **P1** [Apple's release announcement](https://www.apple.com/newsroom/2025/04/what-the-clash-joins-apple-arcade-in-may-among-five-new-games/),
    May 1 release, iPhone touch control, and card combinations.
  - **P2** [Triband press kit](https://triband.notion.site/WHAT-THE-CLASH-Press-Kit-1bbfc709d90a80d6a347e07c664f4a3b),
    developer, publisher, release date and minigame effects.
  - **P3** [Official App Store listing](https://apps.apple.com/us/app/what-the-clash/id1668359542),
    iPhone compatibility and later changes in Version History. The
    current listing offers later rules, so it cannot date the
    recorded control behaviour to a current installed build.
- Recorded play:
  - **R1** [ANDROOSGAMEPLAY, Apple Arcade iOS release-window run](https://www.youtube.com/watch?v=ZPxe2_7Vyvo&t=230s),
    portrait touch capture. At 3:50–3:54 the small ball moves
    across the net on the orange table. By 3:55 the outgoing ball
    passes the far receiver and YOU WON appears. At 3:56.5 the
    trophy band credits the teal side. At 4:07 the visible near
    hand is selecting ICE. Around 4:10 LONG and ICE are shown
    together. At 4:13 the result screen reads CURLING. By 4:18
    the large white ball waits in the center of the netless lane.
    Around 4:20–4:21 the red stone reaches it and the white ball
    moves toward teal. Around 4:22.25 the ball passes the open
    end onto the near side. By 4:23.75 the red marker is lit,
    FINAL POINT is showing and the white ball has reset near
    the center. Times locate playback states, not engine frames.
- Secondary sources:
  - **S1** [Digital Trends launch play report](https://www.digitaltrends.com/gaming/apple-arcades-latest-multiplayer-game-is-light-silly-family-fun/),
    touch steering and resolution from both players' card choices.
  - **S2** [Kurisiro Tumugi's May 2025 play notes](https://note.com/kurisiro_tumugi/n/n81b83f32e31a?hl=en),
    ordinary table tennis and example rule changes involving ICE.
    That account independently corroborates the ice-linked
    Curling family, while R1 identifies the exact partner card.

## Mechanical decomposition

### Action Genes

- `ACT-008`: use touch motion to reposition the current hand in
  relation to the active ball and contact tool. CLH-002, CLH-004.
- `ACT-021`: commit one currently offered modifier between
  local rounds. CLH-003.

### System Behaviour Genes

- `SYS-2429`: use both competitors' committed cards to select the
  next authored variant inside the continuing match. CLH-003, CLH-004.
- `SYS-2430`: when the shared ball leaves one defended open end,
  award the point to its opponent and reset the ball if play
  continues. CLH-004–CLH-005.

### Information Genes

- `INF-823`: disclose the two inputs and name their result before
  the new playfield starts. CLH-003.

### Time Genes

- `TIM-003`: accept live positioning while the current ball and
  opponent's contacts continue moving. CLH-002, CLH-004–CLH-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Ordinary TENNIS, teal on the last point it needs for the round | Line the racket up with the small bouncing ball and return it over the net | The ball passes the far receiver. Teal wins the round and receives a trophy | CLH-002 |
| Round settled, visible card offer | Commit ICE. The opponent commits LONG | The two cards appear together and select the named CURLING round | CLH-003 |
| CURLING begins with a large white ball and no net | The red competitor sends its coloured stone down the lane and contacts the ball | The large white ball travels toward the near teal end along the bounded surface | CLH-004 |
| White ball continues beyond the near end | The near side fails to redirect it back | Red receives a point. The white ball returns to the middle and play remains in CURLING | CLH-005 |

## Strategic and experiential structure

The card is a choice about what the next rally will ask of both
players. Aiming a racket at a small airborne ball and intercepting
a large rolling ball with a sliding stone require different
positions. The narrow side boundaries and open ends also change
which approach trajectories must be defended.

## Replay and variation

Start an ordinary TENNIS round and watch one last return and
the awarded trophy. To reproduce the scoped successor, arrange
for ICE and LONG from the opposite offers. Read the pair and
variant title, then follow the first coloured stone contact.
Compare the score marker before and after the white ball leaves
an end. The later point and round are outside this observation.
A different partner card can produce a different variant.

## Adjacent systems and history

The same game uses card pairs across other activities. This scope
does not generalise the CURLING geometry or points to those
activities. Later updates rename some cards, reorder onboarding
and add same-screen play. Use the capture to identify the dated
interaction rather than to assert current availability of its
exact card offer.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-021 | Steer the hand by touch and commit one offered card |
| System Behaviour | SYS-2429, SYS-2430 | Resolve the contrasting offers into a round and award/resume on a ball exit |
| Information | INF-823 | Show both selected cards and the named variant |
| Time | TIM-003 | Accept steering during active exchanges |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `981` (`GAME-0001`–`GAME-0981`).
- Exact genome matches: none.
- Tied near matches: `GAME-0391` — Uncharted 2: Among Thieves (`2 / 9 = 0.222222`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Uncharted 2: Among Thieves (GAME-0391)](uncharted-2-among-thieves.md) | ACT-008, TIM-003 | Both accept direct navigation as the scene continues. Uncharted 2 opens with a collapsing train and demands sequential traversal to safety. WHAT THE CLASH? selects the next opposed sport round from committed cards, then awards points after a shared ball crosses an open end. | Near, `0.222222`. |

## Taxonomy impact

- Add `SYS-2429`, `SYS-2430` and `INF-823`. Reuse three existing genes.
  See [Taxonomy Change 718](../../../research/taxonomy-changes/TAXONOMY_CHANGE_718.md).

## Negative results

- One card alone does not identify the exact observed next round.
  The displayed recipe includes the opponent's input.
- The slip of a coloured stone is a contact opportunity. The first
  CURLING point is awarded when the shared white ball leaves the
  defended end.
- That point does not itself trigger another card selection.
  The same variant continues after the local ball reset.

## Delta summary

A card choice changes the next playing surface and the way both
sides direct the ball. The scored exit and return of the shared
ball are separate from replacing the round rules.

## New facts

- [Confirmed | Corroborated | High] The observed ICE and LONG
  reveal selects the CURLING round in a continuing TENNIS match
  (CLH-003).
- [Confirmed | Direct | High] The white ball leaving the near end
  awards red a point and resets the ball within the round
  (CLH-004–CLH-005).

## New genes

- [Observation | Corroborated | High] `SYS-2429`, select an
  authored successor round by evaluating the two opponents' choices
  as a pair of rule inputs.
- [Observation | Direct | High] `SYS-2430`, award the opposing
  point at a defended-end ball exit and restart the ball when
  the round is still live.
- [Observation | Corroborated | High] `INF-823`, reveal both
  contributed cards and the named variant before that variant plays.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_718` records
  three additions and three reuses.

## New questions

- Which other ICE pairings change the scoring target or court
  boundaries instead of just the movement and contact tools?
