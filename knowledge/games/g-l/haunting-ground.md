---
game_id: GAME-0931
slug: haunting-ground
game_title: "Haunting Ground"
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-433
    - ACT-1089
  system:
    - SYS-057
    - SYS-2359
  constraint: []
  information:
    - INF-800
  objective: []
  time:
    - TIM-003
---

# Game: Haunting Ground — the Sitting Room pursuit

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Ask Hewie to engage Debilitas, take the stairs and break sight.
Hide in the nursery wardrobe and wait for the search to subside.

## Analysis scope

- Version / ruleset: original North American English PlayStation 2
  release, Capcom, May 2005, disc SLUS-21075. Normal campaign,
  first use of the nursery wardrobe on this route.
- Structured analysis target: `PLAT-PLAYSTATION-2`. The physical disc
  identifies the edition. Walkthroughs establish the route and the
  decisions, without identifying every witness's exact build.
- Entry: Fiona Belli has already reunited with Hewie after the nearby
  corridor trap. Answer the ringing Sitting Room phone and regain
  control after the cutscene as Debilitas enters.
- Primary decision loop: direct Fiona toward the opposite door and main stairs
  while a contextual order sends an available Hewie against Debilitas.
  Recall the dog, break direct sight and use the nursery wardrobe before
  the pursuer sees the entry. While hidden, monitor the search and wait
  for ordinary area music to return before emerging.
- Outcome: Fiona comes out after the local search has ended. Debilitas
  remains alive and can return. If he follows too closely, sees the
  entry or is drawn to the hiding place, concealment can fail. A
  failed attempt can return to pursuit rather than end the campaign.
- Included: independent motion and dog commands, temporary interruption,
  chase and search cues, fixed hiding place and optional joint hiding.
- Excluded: preceding corridor trap and dog's rescue, the separate
  Diorama Room railing event, Debilitas's eventual boss fight, other
  tools, exact panic or trust thresholds, exact AI timers, alternate
  difficulty and re-release rules.
- Direct-play status: no independent session on PlayStation 2.
  Physical media documentation and multiple published walkthroughs
  corroborate the route and controls. Input timings, numerical
  thresholds and AI durations were not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| HG-001 | The North American PlayStation 2 edition is SLUS-21075. The Sitting Room telephone initiates the bounded Debilitas chase with Hewie already available. | Confirmed | Corroborated | High | P1, S1–S4 |
| HG-002 | Right-stick up addresses Hewie with a contextual forward or attack command. In the chase it can engage Debilitas while the player moves Fiona. Right-stick down can break off the attack and recall Hewie. | Confirmed | Corroborated | High | S2, S3, S5 |
| HG-003 | An attack creates an opportunity to gain distance. Hewie's availability and relationship with Fiona affect his response. A dog still visible outside can expose her hiding place. Some compatible situations allow both to hide together. | Observation | Corroborated | High | S2, S3, S6. Exact conditions for joint entry and response are unmeasured. |
| HG-004 | The nursery wardrobe is an authored hiding place. The player can fail to conceal Fiona if the pursuer sees her enter or arrives before she can hide. Observation from hiding can show the stalker's search. Familiar hiding spots may be checked on later uses. | Observation | Corroborated | High | S2–S4, S6 |
| HG-005 | Chase music, nearby search silence and the return of ordinary area music are different cues. Silence on its own does not show that the stalker has left. A failed hiding attempt can return Fiona to pursuit. | Observation | Corroborated | High | S2, S6. The guide describes checking the pursuer as well as listening. |

## Basic data

- Release / origin: Capcom, North American English retail PlayStation 2
  edition, May 2005.
- Mechanical family: `FAM-010`, real-time system pressure. The
  pursuer moves during commands, movement and the decision to emerge.
- Primary source:
  - **P1** [Capcom US package and disc scans](https://crimson-ceremony.net/lostreleases/item.php?id=hggame_hg1-ps2-usa1),
    contemporary physical evidence hosted by Lost Releases.
- Secondary sources:
  - **S1** [MobyGames retail release records](https://www.mobygames.com/game/18429/haunting-ground/releases/),
    platform, release region, Capcom and date.
  - **S2** [Marie Roberts's PlayStation 2 walkthrough](https://gamefaqs.gamespot.com/ps2/924655-haunting-ground/faqs/52427),
    the Sitting Room chase, alternate routes, hiding, Hewie and music.
  - **S3** [Save State's chapter 1 guide](https://save-state.dev/en/haunting-ground/guide/chapter-1/),
    the phone, attack while escaping and nursery wardrobe route.
  - **S4** [ButterzV's 2005 walkthrough](https://gamefaqs.gamespot.com/ps2/924655-haunting-ground/faqs/36873),
    independent phone, staircase and nursery route.
  - **S5** [Sharmineishak's 2005 walkthrough](https://gamefaqs.gamespot.com/ps2/924655-haunting-ground/faqs/36786),
    English in-game control reference for ordering and recalling Hewie.
  - **S6** [GameSpot's firsthand 2005 preview](https://www.gamespot.com/articles/haunting-ground-preview/1100-6122301/),
    sight, learning familiar hiding spots, temporary dog intervention,
    trust and audio context. Used as corroboration alongside retail guides.
- Claim IDs: HG-001–HG-005.

## Mechanical decomposition

### Action Genes

- `ACT-008`: control Fiona's movement through the opposite door, along
  the main stairs and into the nursery.
- `ACT-433`: enter, remain inside and deliberately leave the wardrobe.
- `ACT-1089`: use a contextual intervention order and recall for
  autonomous Hewie while retaining direct control of Fiona.
- Claim IDs: HG-002–HG-004.

### System Behaviour Genes

- `SYS-057`: once the chase is active, the stalker can follow Fiona on
  seeing her and continue to search when sight is broken. The phone
  event itself is scripted and is distinct from perception.
- `SYS-2359`: an available animal companion can interrupt the stalker
  long enough for Fiona to gain distance. State and trust affect the
  response. The dog's position can also expose the occupied hiding
  place, so recall and concealment have consequences of their own.
- Claim IDs: HG-002–HG-005.

### Constraint Genes

- No independent constraint admitted. Reach and occupancy already
  belong to entering the hiding place. Trust is a condition of the
  companion's response, with no numeric gate established here.
- Claim IDs: HG-002–HG-004.

### Information Genes

- `INF-800`: distinguish active chase, a search that can go quiet and
  the return of ordinary area music. Observe the nearby stalker when
  the hiding camera reveals his search before deciding to leave.
- Claim IDs: HG-004–HG-005.

### Objective Genes

- No independent objective gene admitted. Escaping the current search
  is the analytical endpoint and can be reversed by being discovered.
  There is no demonstrated completion screen or credited boss defeat.
- Claim IDs: HG-004–HG-005.

### Time Genes

- `TIM-003`: the pursuer moves while Fiona crosses rooms, commands
  Hewie and waits in the wardrobe.
- Claim IDs: HG-002–HG-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Ringing phone, Hewie available, preceding trap already passed | Answer and regain control after the scene | Debilitas enters and the local chase begins | HG-001 |
| Fiona has a route to the opposite door and Hewie can respond | Give the contextual attack order, then move Fiona toward the stairs | Hewie can occupy Debilitas briefly while Fiona gains distance | HG-002–HG-003 |
| Fiona reaches the nursery route | Call Hewie back and break the stalker's line of sight | Dog can rejoin and Fiona can approach the wardrobe unseen | HG-002–HG-004 |
| Fiona reaches the available wardrobe before Debilitas sees the entry | Use the wardrobe | Fiona hides. Compatible joint concealment is possible when Hewie is close | HG-003–HG-004 |
| Entry is observed or the hiding place is exposed | Stalker checks the occupied place | The concealment attempt can fail and the chase can resume | HG-003–HG-005 |
| Fiona remains hidden and the search goes quiet | Wait, observe and listen for ordinary area music | The fading pursuit theme alone is insufficient. Leave once the search has subsided | HG-004–HG-005 |

## Strategic and experiential structure

Hewie's attack buys room to move. Fiona still needs a route out of
sight, enough time to enter the wardrobe and an indication that the
search has ended. Calling the dog back can bring him to the hiding
route; leaving him conspicuous outside can give away Fiona's position.
After entry, the timing question shifts from reaching the wardrobe
to deciding when it is safe to leave.

## Replay and variation

Use the original English North American disc and a save before the
Sitting Room call with Hewie already available. Take the opposite
door, order one intervention, run to the stairs and call Hewie back
along the nursery route. Note whether Fiona enters out of sight, where
Hewie stops and whether the ordinary music returns. On separate attempts,
compare a late entry or a conspicuous dog outside with the first use.
Record the chase and search separately. Do not infer an exact trust
threshold from one refusal or from one shared hiding attempt.

## Adjacent systems and history

The preceding trap explains why Hewie has to be available at entry.
The nearby railing incident is an alternative scripted interruption.
Long-term training, the panic condition and the eventual boss fight
change decisions but lie outside this chase attempt.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-433, ACT-1089 | Move Fiona, use a fixed hiding place and separately order or recall Hewie |
| System Behaviour | SYS-057, SYS-2359 | Perception-led pursuit and search, with conditional companion intervention |
| Constraint | — | Hiding reach and companion response have no independent rule admitted here |
| Information | INF-800 | Read pursuit, nearby search and clearance cues before leaving |
| Objective | — | Exit from one search is the analytic endpoint |
| Time | TIM-003 | Events progress through movement, orders and waiting |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `930` (`GAME-0001`–`GAME-0930`).
- Exact genome matches: none.
- Tied near matches: `GAME-0391` — Uncharted 2: Among Thieves (`2 / 10 = 0.200000`); `GAME-0653` — A Quiet Place: The Road Ahead (`3 / 15 = 0.200000`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Uncharted 2: Among Thieves (GAME-0391)](../s-z/uncharted-2-among-thieves.md) | ACT-008, TIM-003 | Both move under live pressure. The train escape times traversal against collapsing supports and ends on a stable ledge. The nursery route uses an independently commanded ally and hides from a searching stalker. | Near, `0.200000`. |
| [A Quiet Place: The Road Ahead (GAME-0653)](../a-f/a-quiet-place-the-road-ahead.md) | ACT-008, SYS-057, TIM-003 | Both evade an autonomous creature during live movement. The hospital route manages footing, ambient sound and sound measurement. Fiona uses a dog intervention, authored concealment and the cues of a continuing search. | Near, `0.200000`. |

## Taxonomy impact

- Add `ACT-1089`, `SYS-2359` and `INF-800`. See
  [Taxonomy Change 668](../../../research/taxonomy-changes/TAXONOMY_CHANGE_668.md).
- Reuse four active genes. Existing signatures and combinations remain intact.

## Negative results

- `ACT-189` addresses a selected unit with a world destination or attack
  target. The contextual order here addresses a persistent separate dog
  while Fiona remains under direct control. Recall changes his task
  without selecting a destination.
- `ACT-051` gathers affected followers to a leader's squad. It does not
  capture the paired contextual intervention and recall used here.
- `SYS-373` needs an accumulating suspicion threshold. The observed
  search and recovery can be described without one.
- `INF-582` signals an initially concealed hostile's presence by its sound.
  Here the pursuer is already known, and near-search silence and ordinary
  music support different decisions.
- No verified combination is a proper subset of the signature.

## Delta summary

A separately commanded companion can create a short opening.
The hiding place, dog position and evidence that the search has ended
determine whether Fiona can use that opening to escape the chase.

## New facts

- [Observation | Corroborated | High] One attack order can buy time to take
  the stairs. Calling the same dog back matters because a conspicuous
  companion can expose Fiona at the hiding place (HG-002–HG-004).

## New genes

- [Observation | Corroborated | High] Three genes distinguish the
  companion command, its conditional effect and the information
  available while the pursuit gives way to search.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_668` distinguishes
  companion intervention and deliberate emergence from ordinary chase.

## New questions

- Which differences in distance and prior treatment affect whether Hewie
  responds or joins Fiona inside a given wardrobe?
- How does previous use alter a checked hiding spot in a repeatable save?

## Next recommended game

- [Hypothesis | Limited | Medium] FANTASIAN, original iPhone Apple Arcade
  release.
- Optimisation criterion: continue the approved platform and genre rotation.
- Expected information gain: trace one spell trajectory against the
  selected set of enemies.
- Backlog impact: continue Selection 087 at its eighth game.

## Why this game

- [Hypothesis | Limited | Medium] The phone-to-wardrobe route separates
  the player's escape, the dog's intervention and the stalker's recovery
  in one short interval with an observable outcome.
