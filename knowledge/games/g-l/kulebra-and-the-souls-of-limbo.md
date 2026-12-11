---
game_id: GAME-0942
slug: kulebra-and-the-souls-of-limbo
game_title: "Kulebra and the Souls of Limbo"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-1094
    - ACT-232
  system:
    - SYS-2373
  constraint: []
  information:
    - INF-055
  objective: []
  time:
    - TIM-059
---

# Game: Kulebra and the Souls of Limbo — A night clue for the next morning

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The flower shop's old routine returns at daylight. The player can change
that visit by acting on a conversation heard outside the shop at night.

## Analysis scope

- Version / ruleset: full English Nintendo Switch digital release,
  launched 16 May 2025. Chapter 1, A Blessing Within a Curse, in
  Dead Valley. The present eShop listing carries the name of the
  later Closure Edition update. The analysis uses the 2025 base
  story and does not presume parity with all later builds.
- Structured analysis target: `PLAT-NINTENDO-SWITCH`. The launch
  Switch review establishes schedules and bench resting on that platform.
  The detailed route is corroborated by commercial-release accounts.
- Entry: night at Rosa's flower shop. Flora has already mentioned the
  missing garden key during the previous evening. The player has
  opened the exterior staircase and has yet to listen at the upstairs
  crack. The lower shop door is closed and Rosa and Flora are inside.
- Primary decision loop: approach the upstairs wall and listen from
  outside. Use a bench to pass to tomorrow. Return when Flora is back
  behind the counter and propose looking beneath Rosa using the clue
  heard the previous night.
- Exit: Flora acts on the proposal and can continue in Rosa's Garden,
  west of the shop. Stop before the scissors and herbicide request.
- Included: night and daytime availability at the shop, listening at
  the wall, one player-requested day rollover, and application of
  the retained information in the daytime response.
- Excluded: buying the flower, the boulder's gifts and autograph,
  dismantling the stair padlock, the optional bird and chest,
  the herbicide errand, the valley exit, other loops and quest-specific
  variations such as Soul Marks. No global inventory or lock reset
  rules are inferred.
- Direct-play status: no independent Switch session. Nintendo and
  Fellow Traveller establish the commercial edition. The Switch
  launch review and 2025 release walkthroughs support the scoped
  transitions. Exact installed build and phase lengths were not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| KSL-001 | The full game launched on Nintendo Switch on 16 May 2025. The free Closure Edition update followed in 2026. | Confirmed | Direct | High | P1–P2 |
| KSL-002 | Days have ordered daytime, evening and night periods. Flora runs the shop during the day. The door is closed during the night visit and the exchange is available through the upstairs wall. | Confirmed | Corroborated | High | P2–P3, S1–S3 |
| KSL-003 | After access to the stair is open, pressing against the cracked wall listens to Flora and Rosa and reveals a lead involving the place where Rosa is sitting. | Observation | Corroborated | High | S2–S4 |
| KSL-004 | A bench allows an explicit advance to a later period, including tomorrow after the night segment. The next day returns the shop to its daytime routine. | Confirmed | Corroborated | High | P2–P3, S1–S3 |
| KSL-005 | The morning conversation permits raising the missing-key issue and proposing where Flora should look using the information from the previous night. The suggestion leads to garden progress. | Observation | Corroborated | High | P3, S1–S3 |
| KSL-006 | The scene advances by choosing an offered response. Kulebra does not select a carried garden key as payment for this dialogue. | Observation | Corroborated | High | S1–S3 |

## Basic data

- Release / origin: Galla Games, published by Fellow Traveller.
- Platform: full English Nintendo Switch digital release, May 2025.
- Mechanical family: `FAM-012`, knowledge and evidence progression.
  A lead from one period changes the available inquiry at the same
  site in the following iteration.
- Primary sources:
  - **P1** [Nintendo Switch eShop](https://www.nintendo.com/us/store/products/kulebra-and-the-souls-of-limbo-closure-edition-switch/),
    platform, May 2025 date, three periods, schedule and replay rules.
  - **P2** [Fellow Traveller launch announcement](https://www.fellowtraveller.games/blog/kulebra-and-the-souls-of-limbo-is-out-now)
    and [Closure Edition announcement](https://www.fellowtraveller.games/blog/kulebra-and-the-souls-of-limbo-closure-edition-is-live),
    release boundary and the separate free 2026 update.
  - **P3** [Galla Games developer account of the loop](https://www.fellowtraveller.games/blog/galla-developer-blog-1),
    intended behaviour of recurring schedules, retained knowledge and
    exceptions where Soul Marks preserve a resident's memory. Use the
    2025 release accounts to establish the specific Chapter 1 state.
- Secondary sources:
  - **S1** [Switch launch review](https://switchitongaming.com/2025/05/16/kulebra-and-the-souls-of-limbo-nintendo-switch-review/),
    changes in location and service, and the player's choice to rest
    at a bench to reach the desired period.
  - **S2** [July 2025 full-game chapter guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3519524225),
    night staircase and conversation, bench, next-day proposal and
    Flora's move to the garden.
  - **S3** [July 2025 Chapter 1 account](https://nosomosnonos.com/2025/07/03/kulebra-and-the-souls-of-limbo-cap-1/),
    steps and screenshots for the listening point, next-day response,
    recovery of the key by Flora and garden follow-up.
  - **S4** [Into Indie Games Chapter 1 walkthrough](https://intoindiegames.com/walkthroughs/kulebra-and-the-souls-of-limbo-walkthrough-chapter-1/),
    corroborates the positioning and sequence. Some illustrations
    have early-build filenames. Use their geometry as a reference
    alongside the release accounts, without treating them as a
    Nintendo Switch capture.
- Claim IDs: KSL-001–KSL-006.

## Mechanical decomposition

### Action Genes

- `ACT-1094`: approach the wall's authored listening point and lean
  into the crack to hear the operational part of two other actors'
  conversation from outside the room.
- `ACT-232`: choose the missing-item topic and the specific suggestion
  to look under Rosa. The selected line commits a new dialogue branch.
- Claim IDs: KSL-003, KSL-005, KSL-006.

### System Behaviour Genes

- `SYS-2373`: return a resident and local service to their earlier
  phase-specific positions and availability after the recurring day
  rolls over. The visitor's retained lead remains usable.
- Claim IDs: KSL-002, KSL-004, KSL-005.

### Constraint Genes

- No separate gene. The matching period and physical listening point
  are conditions within the admitted recurrence and listening rules.

### Information Genes

- `INF-055`: the prior night's operational lead is exposed through
  the available morning proposal. The character does not have to
  return to the crack to hear it again.
- Claim IDs: KSL-003, KSL-005.

### Objective Genes

- No separate authored completion condition is asserted. Flora
  resuming her garden work is the exit selected for this analysis.

### Time Genes

- `TIM-059`: sit at a bench and choose a named future period.
  Selecting tomorrow from night advances through the rollover.
- Claim IDs: KSL-004.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The shop is closed at night and the exterior stair is already accessible | Compare the door and the accessible wall, then approach the upstairs crack | The ordinary counter conversation is unavailable. The night conversation is accessible from the landing | KSL-002, KSL-003 |
| Kulebra is beside the crack near the two speakers | Press against the wall and complete the listening exchange | Kulebra learns a usable clue about where Rosa was sitting | KSL-003 |
| The clue is known and it is still night | Rest at a bench and choose the next day | The player returns to the beginning of the day with the clue still usable | KSL-004, KSL-005 |
| The shop has returned to its daytime routine | Approach Flora's counter and raise the missing item | The prior lead is available as a response about where to look | KSL-004–KSL-006 |
| The specific proposal is available | Suggest that Flora check beneath Rosa | Flora can recover the garden key. The next interaction is in the garden | KSL-005, KSL-006 |

## Strategic and experiential structure

Knowing whom to ask is insufficient while the shop is closed.
Knowing the night clue gives the next daytime visit a choice it did
not previously offer in this route. The bench lets the player reach
the appropriate part of the schedule on demand. The rollover restores
the service with the lead still available to the player.

## Replay and variation

Reach the night visit in Chapter 1 after opening the side staircase.
Record the shop entrance and the location of the two voices. Listen
at the cracked wall and note the clue about Rosa's sitting place.
Find a bench and choose to rest until tomorrow. Observe the shop
counter before raising the missing possession. Choose the suggestion
about Rosa and follow Flora to the garden. Use a separate replay from
before the night conversation to compare the offered topics without
the lead. That negative control is a replay instruction, not a claim
that every optional route or persistence flag was inspected.

## Adjacent systems and history

The garden interaction leads to separate item and mixing rules.
Later, approved narrative changes can persist as Soul Marks and
change a resident's ordinary response to the loop. The restored
shop period in this segment only establishes the local behaviour,
alongside reuse of the recorded clue.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-1094, ACT-232 | Listen at the evidence site and choose the actionable reply |
| System Behaviour | SYS-2373 | Restore the scheduled local routine across a new day |
| Constraint | None | Period and listening-site conditions are embedded in the corresponding rules |
| Information | INF-055 | Expose the retained lead at the later conversation |
| Objective | None | Flora's move to the garden defines the bounded exit |
| Time | TIM-059 | Advance to a chosen future period from a bench |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `941` (`GAME-0001`–`GAME-0941`).
- Exact genome matches: none.
- Tied near matches: `GAME-0576` — The Forgotten City (`2 / 16 = 0.125000`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [The Forgotten City (GAME-0576)](../s-z/the-forgotten-city.md) | ACT-232, INF-055 | Both expose a retained lead in a conversation after an iteration changes. In The Forgotten City the player crosses an opened portal and brings medicine from a prior city state. Here an ordinary bench advances to morning and the player acts on a night conversation at a shop. | Near, `0.125000`. |

## Taxonomy impact

- Add `ACT-1094` for gaining a clue from a spatial listening point
  during another pair's conversation, `SYS-2373` for recurring
  local availability and `TIM-059` for an explicit bench advance
  to a named future period.
  See [Taxonomy Change 678](../../../research/taxonomy-changes/TAXONOMY_CHANGE_678.md).
- Reuse two existing genes. Earlier signatures remain unchanged.

## Negative results

- `ACT-107` covers concluding an exchange with a speaker. The
  source clue here is acquired by listening from outside.
- `SYS-140` restores the embodied world broadly while carrying
  learned facts. The documented local routine is sufficient here
  without a claim about inventory, already opened locks or all residents.
- `SYS-1691` requires an opened portal and carries items and
  learned facts. This route uses a selectable bench rest.
- `TIM-016` requires an authored fixed-duration terminal event.
  This route uses a chosen rollover and does not establish the ordinary
  live duration of each period.
- No verified combination is a proper subset of the signature.

## Delta summary

Leaving the listening site and returning the next day preserves the
lead but changes the shop's availability. The knowledge can be acted
on as an offered suggestion without carrying a garden key.

## New facts

- [Observation | Corroborated | High] An authored listening point
  in the night schedule provides a clue that remains available as
  a response in the restored daytime routine (KSL-002–KSL-005).
- [Confirmed | Corroborated | High] Bench rest lets the player
  choose a later window directly
  (KSL-004).

## New genes

- [Observation | Corroborated | High] Distinguish spatial listening,
  repeatable resident availability and deliberate period selection.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_678` records
  the three distinct rules above.

## New questions

- Which local physical changes survive a rollover before a Soul Mark?
- How do the new Closure Edition scenes interact with the earlier loop rules?

## Next recommended game

- This unit completes the approved 925–942 horizon. The next
  selection remains open for maintainer review.
- Optimisation criterion: retain a varied mix of platforms and eras
  and check the current intake before selecting the next horizon.

## Why this game

- [Hypothesis | Limited | Medium] One building exposes a clear
  comparison between a restored routine and a changed question,
  with no need to analyse the entire time-loop campaign.
