---
game_id: GAME-0899
slug: deck-of-haunts
game_title: Deck of Haunts
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-125
    - ACT-126
    - ACT-1060
  system:
    - SYS-087
    - SYS-163
    - SYS-2309
    - SYS-2310
    - SYS-2311
  constraint:
    - CON-094
    - CON-174
    - CON-960
  information:
    - INF-323
    - INF-773
  objective:
    - OBJ-020
  time:
    - TIM-005
---

# Game: Deck of Haunts — the Bell Tower and the second visitation

Use the canonical [vocabulary and signature rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
A daytime room can change what the house can do at night without taking
a card from the next combat hand.

## Analysis scope

- Version / ruleset: full English-language commercial Xbox One digital
  release, US Xbox Store product `9NZWQ5CK8XK3`, dated October 8, 2026.
  Ordinary solo campaign opening with the building and night tutorials
  enabled. The exact installed Xbox One build and console-specific numbers
  remain unverified. Use the recorded PS5 Pro opening as the attributed
  console witness and the Xbox evidence for transfer of shared rules.
- Structured analysis target: `PLAT-XBOX-ONE`. Day 2 construction and the
  immediately following Night 2 visitation.
- Primary decision loop: price and position the Bell Tower off the
  existing route. Commit the connected plan. During the intrusion, watch
  the movement cue, Health, Sanity and Tension of each visitor. Use an
  affordable card on the right target, then end the turn to refresh
  options if an active visitor remains.
- Entry and exit: start in Day 2 with the building interface, Bell Tower
  available and the first visitation already settled. Finish on the
  Night 2 recap after both recorded visitors cease to threaten the Heart,
  before selecting the next reward.
- Included: priced room placement, draft affordability and connection,
  building handoff, the Bell Tower creature and local Tension, ordered
  night cards and limited action points, visitor movement, escape
  warning, two routes to incapacitation, the Heart and Essence gained.
- Excluded: the first night as a played scenario, later days, Pathfinder
  bypasses, special modes, totems, meta-progression, shop and reward
  selection, exact room-size navigation constants on Xbox One, and
  changes after the scoped release as evidence for numerical parity.
- Potential scoped modules: compare room sizes against one intruder
  path at a verified Xbox One build, or compare the same opening with
  and without the Bell Tower while holding the draw and route fixed.
- Direct-play status: no independent Xbox One session. The Xbox Store
  record establishes the release and publisher. Two Xbox Series reviews
  corroborate the shared phase, card, navigation and room rules.
  Muted background frame review followed the commercial PS5 Pro review
  copy. Prices, action-point values, named visitors and the outcome
  below describe that recording. The exact Xbox One executable and
  frame-for-frame parity with the footage remain unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| DOH-001 | The US Xbox Store commercial product lists Xbox One and Xbox Series consoles, with an October 8, 2026 release and publisher material for the console update. | Confirmed | Corroborated | High | P1, P2 |
| DOH-002 | Daytime tools position rooms next to the existing house. The daytime tutorial describes common tiles of the same type merging when placed next to each other. The fixed-footprint Bell Tower shows a location quote, then occupies the chosen space when placed. | Observation | Corroborated | High | P1, P2, W1 02:43–03:28, S1, S2 |
| DOH-003 | Building previews retain a running cost. The console witness shows a red over-budget state with End building unavailable, followed by a payable commit which settles Essence and begins Night 2. Publisher notes document feedback for disconnected rooms and a constraint on funding the final draft. | Observation | Corroborated | High | P3, W1 03:24–04:05, S1 |
| DOH-004 | The Bell Tower's placement tooltip declares a roaming witch which increases Tension in occupied rooms she visits. The Night 2 recording shows a pale mobile figure reposition and a visitor's Tension increase. The witness does not isolate the source of every later Tension change. | Observation | Corroborated | Medium | P2, W1 03:05–03:28 and 04:53–05:18, S1, S2 |
| DOH-005 | A held night card declares a cost and an eligible human or room. Cards spend the shared action points and resolve their effects in order. End Turn advances human movement and refreshes the player's hand and action points. A highlighted door indicates an imminent adjacent-room transition. | Observation | Corroborated | High | P1, W1 04:24–05:17, S1, S2 |
| DOH-006 | Physical Damage and Sanity Drain change separate visitor tracks. The target's accumulated Tension can amplify Drain and the application spends that conditioning. A fleeing human shows a warning with turns until escape. The selected Triskaphobia repeats Drain and incapacitates the last active visitor before that exit. | Observation | Corroborated | High | P1, W1 04:24–05:21, S1, S2, S3 |
| DOH-007 | The Heart's remaining health and Essence are distinct. The PS5 Pro witness has the Heart at 8/8, credits the killed visitor and the visitor driven insane as 30 and 25 respectively, and shows 55 Essence gained in the Night 2 recap. The earlier trophy banner is corroboration, with the recap as the in-game outcome. | Observation | Corroborated | High | P1, W1 04:14–05:22, S1, S2 |

## Basic data

- Release / origin: developed by Mantis Games and published by DANGEN
  Entertainment. Commercial Xbox release on October 8, 2026, US page.
  The 2025 commercial PC release is a different product and earlier rules
  history. Console materials document the enlarged room and visitor system.
- Analysis target: Xbox One, US Xbox Store full base product `9NZWQ5CK8XK3`.
- Mechanical family: `FAM-009`, tactical forecast and counterplay. Read
  impending visitor actions and choose a target and card before handing
  movement to the automatic phase.
- Primary and attributed sources:
  - P1: [US Xbox Store product](https://www.xbox.com/en-us/games/store/deck-of-haunts/9nzwq5ck8xk3),
    commercial edition, developer, publisher, target hardware, layout,
    cards, Heart and Essence.
  - P2: [DANGEN's console release announcement](https://www.gamespress.com/Deck-of-Haunts-Brings-Its-House-of-Horrors-to-Consoles-October-8),
    October 8 console release and shared expansion of rooms, creatures
    and human navigation.
  - P3: [Mantis V1.32 building feedback notes](https://store.steampowered.com/news/posts/?enddate=1776947997&feed=steam_community_announcements),
    PC development documentation for draft solvency and connection.
    The console tutorial and witness provide separate implementation evidence.
  - P4: [Mantis V1.41 navigation and room-building notes](https://steamdb.info/patchnotes/25058014/),
    developer announcement preserved by SteamDB. Documents the shift
    from a flat room-traversal assumption to size-sensitive navigation.
    Exact PC constants remain outside the Xbox One scope.
  - W1: [Kevin Chen's PS5 Pro gameplay](https://www.youtube.com/watch?v=d4cMLJxS1OI&t=163s),
    identified by the [associated review](https://seekingtech.com/deck-of-haunts-on-ps5-pro-first-impressions/).
    Frames reviewed silently: 02:43–02:59 building tutorial; 03:13–03:27
    placement preview, rejection and installed tower; 03:48–04:08
    aggregate price and nocturnal handoff; 04:14–04:40 Essence and
    door cue; 04:53–05:21 tension, warning and final Drain; 05:21–05:22
    Night 2 recap. Frame positions are rounded to the displayed second.
- Secondary sources:
  - S1: [Xboxygen Xbox Series X review](https://www.xboxygen.com/Tests/371425-test-deck-of-haunts-la-peur-habite-les-lieux-la-routine-aussi),
    day construction, creatures, card budget, damage tracks and Heart defeat.
  - S2: [TheXboxHub Xbox Series review](https://www.thexboxhub.com/deck-of-haunts-review/),
    room quotes and access, the Belltower's roaming output, separate
    Damage and Drain, turn hand, and an in-run construction currency.
  - S3: [Deck of Haunts Wiki gameplay](https://deckofhaunts.wiki.gg/wiki/Gameplay),
    target types, Tension and live-to-inactive transitions. Exact historical
    multipliers in the wiki remain outside the scope.

## Mechanical decomposition

### Action Genes

- `ACT-1060`: select the available Bell Tower plan and confirm its
  footprint at the addressed edge of the current house. The green
  preview can be moved before it becomes a draft room. The placed
  tower is a new spatial occupant.
- `ACT-125`: play one held effect card on the legal human or other
  declared target. In the final action the player selects focused
  Triskaphobia and commits it on the fleeing visitor.
- `ACT-126`: hand off the current night card window to visitor movement,
  giving up unused ordinary plays before the fresh hand when play continues.
- Parameters: plan template, anchor and price; card, target and cost;
  phase commit and remaining actions. DOH-002, DOH-005, DOH-006.

### System Behaviour Genes

- `SYS-2309`: the placed tower backs the autonomous witch, whose
  movement can move her local Tension effect to other rooms.
- `SYS-2310`: Drain converts current Tension into an amplified
  Sanity application and consumes the available modifier. The
  remaining hits resolve in sequence. The analysis leaves exact
  scaling across consecutive applications open.
- `SYS-2311`: an incapacitation class is credited as a spendable
  Essence gain during the assault. The tally distinguishes killing and exhausting Sanity.
- `SYS-163`: the selected card resolves its declared clauses, including
  repeated Drain, and moves to the used pile. `SYS-087`: turn handoff
  replaces the ordinary hand and recycles the supply. At 05:10–05:14
  one witness shows the counts changing from 0 draw and 10 used to
  5 draw and 0 used with 5 currently held.
- Parameters: room and spawned actor, affected room, Tension, damage
  channel, repeated clauses, Essence table, deck and used pile. DOH-004–DOH-007.

### Constraint Genes

- `CON-960`: the layout can contain provisional changes with an
  invalid aggregate price. A connected, affordable layout is needed
  for the daytime handoff into the active night.
- `CON-094`: ordinary Haunt cards draw on the same renewable pool of
  night action points. `CON-174`: current cost and card-specific target
  eligibility are both part of legal play.
- Parameters: starting Essence, quoted total and retained connection;
  hand, live action points and declared target. DOH-002, DOH-003, DOH-005.

### Information Genes

- `INF-323`: the same defence display shows Day or Night index, Heart
  health and remaining Essence. Its nightly recap situates the resolved
  assault in the campaign calendar.
- `INF-773`: the explorer's escape countdown makes the remaining
  opportunities visible. The preview door and the coloured symbols
  help distinguish one imminent movement from the time left to react.
- Claim IDs: DOH-005–DOH-007.

### Objective Genes

- `OBJ-020`: repel the bounded visitation while the Heart remains
  viable. The two witnessed visitors stop being active through separate
  channels. One has no Health and the other no Sanity. The successful
  recorded outcome collected Essence for both.
- An escaped human can threaten a later night. Universal escape and completion rules stay outside this unit.
  Claim IDs: DOH-006, DOH-007.

### Time Genes

- `TIM-005`: card plays belong to a flexible player phase within the night. The committed human movement then resolves
  before another ordinary hand. The witnessed approach and escape
  warnings are expressed in turns. DOH-005, DOH-006.

## Reproducible transitions

| Before | Action | Resolved state | Claim ID |
| --- | --- | --- | --- |
| Day 2, Bell Tower plan available and the current layout intact | Preview on the exterior and choose the green footprint next to a connected room | The plan becomes a placed tower, and the displayed total at that placement is 15 Essence | DOH-002 |
| Daytime draft cost exceeds the shown 30 Essence | Revise the draft, then hold End building on an affordable layout | The price settles to zero remaining Essence in the witness and Night 2 starts with the constructed layout | DOH-003 |
| Night 2, explorer initially marked as using a highlighted door | End Turn after the current card plays | The explorer changes rooms and the next card-play window opens while the tower's witch can roam | DOH-004, DOH-005 |
| Last active guest has a one-turn escape warning with Tension visible | Select Triskaphobia, confirm the guest and spend two current points | Repeated Drain exhausts Sanity. The guest is driven insane and adds 25 Essence | DOH-006, DOH-007 |
| One guest previously dead, the other no longer active, Heart viable | Let the final card animation finish | Night 2 ends. The recap records one killed, one driven insane and 55 Essence gained | DOH-007 |

## Strategic and experiential structure

The room placement determines where an automatic help source enters
the house. The relevant use of the tower is its roaming effect,
independent of the player drawing a creature card. The player can
combine those visits with a card hand, a doorway cue and a remaining
escape window. The end-of-night itemisation relates each neutralisation
method to a later building budget.

## Replay and variation

- The same early visitor can be addressed through Health or Sanity, and
  a hand can open different sequences from the same layout.
- Connected placements and their quotations change the daytime choice.
  The tower witnesses one placement and one night; it provides no
  controlled estimate of the best position or threat-routing policy.

## Adjacent systems and history

- The PC release precedes the console edition. Its published navigation
  updates are relevant boundary evidence for geometry and card eligibility.
- Both Xbox reviews relate the premise to earlier base-building and
  route-defence games. The trace establishes the scoped rules without
  inferring influence or licensing any game assets.
- The recurring night structure and later visitor traits can support a
  separate campaign-wide record. Placement in this unit covers Day 2.

## Normalised genome

| Type | Active gene IDs | Candidate genes or parameters |
| --- | --- | --- |
| Action | ACT-125, ACT-126, ACT-1060 | Plan, anchor, current card, target and phase handoff |
| System Behaviour | SYS-087, SYS-163, SYS-2309, SYS-2310, SYS-2311 | Card supply, room source, roaming recipient, conditioning, award class |
| Constraint | CON-094, CON-174, CON-960 | Points, cost, eligible target, connected draft and aggregate Essence |
| Information | INF-323, INF-773 | Heart, currency, schedule position and turns to escape |
| Objective | OBJ-020 | Bounded visitation and surviving defended core |
| Time | TIM-005 | Ordered card play, visitor movement and next decision |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `898` (`GAME-0001`–`GAME-0898`).
- Exact genome matches: none.
- Tied near matches: `GAME-0852` — Griftlands (`7 / 24 = 0.291667`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Griftlands (GAME-0852)](../g-l/griftlands.md) | ACT-125, ACT-126, CON-094, CON-174, SYS-087, SYS-163, TIM-005 | The cards use a renewable budget, declared eligibility and a handoff before the new hand. Griftlands resolves arguments around core Resolve during a negotiation. Deck of Haunts also commits a house plan which later supplies an autonomous effect, while visitors use that map and can flee on their own timeline. | Near, `0.291667`. |

## Taxonomy impact

Nine existing genes are reused and six added. The three daytime
boundaries are room placement, payment eligibility and a retained
room acting as the source of a mobile effect. Separate night rules
describe conversion of Tension, conversion of incapacitation into
Essence and disclosure of the escape window.

## Negative results

- `CON-836` describes claimed floor and gold in Dungeon Keeper. The
  Bell Tower adds an exterior room to an editable draft whose cost and
  connection are validated at the handoff.
- `TIM-041` describes elapsed day and defence timing in a live stage.
  The captured day ends by explicit building commitment and the night
  moves by turns until threats resolve.
- The initial-room tutorial and the early PC guide are period-specific.
  Applying an exact PC multiplier, threshold or old layout to Xbox One
  requires separate versioned evidence.
- The PS5 Pro footage establishes the witnessed result. Matching Xbox
  One statistics and control prompts remain open.

## Delta summary

The entry adds a room-linked encounter, where topology and the
source of a card modifier can be studied within the same cycle.

## New facts

- [Observation | Corroborated | High] The Day 2 plan prices and places a
  Bell Tower, then settles with the layout for the second visitation
  (DOH-002, DOH-003).
- [Observation | Corroborated | High] The Night 2 recap distinguishes
  two neutralisation routes and credits them separately (DOH-006, DOH-007).

## New genes

- [Observation | Corroborated | High] ACT-1060, SYS-2310, SYS-2311,
  CON-960 and INF-773.
- [Observation | Corroborated | Medium] SYS-2309, local effect from a
  roaming occupant produced by a placed room.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 637](../../../research/taxonomy-changes/TAXONOMY_CHANGE_637.md).

## New questions

- At a verified Xbox One build, when does the witch's movement change
  the legal target for a room effect relative to the human's chosen door?
- How do multiple Drain clauses apply current Tension when the first
  clause already exhausts Sanity?

## Next recommended game

- [Hypothesis | Limited | Medium] Zillion, original Japanese Sega Mark III.
- Optimisation criterion: shift to a bounded symbol-collection and
  code-entry scenario in a fixed world.
- Expected information gain: isolate collecting required symbols from
  entering the corresponding code to open a passage.
- Backlog impact: continue the approved Selection 084 order.

## Why this game

- [Hypothesis | Limited | Medium] A shared card cadence can support
  encounter decisions whose decisive setup occurs in a separate
  construction phase. Day 2 through the recap exposes both sides.
