---
game_id: GAME-0782
slug: monster-train-2
game_title: Monster Train 2
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-125
    - ACT-126
  system:
    - SYS-087
    - SYS-163
    - SYS-809
    - SYS-2114
    - SYS-2115
    - SYS-2116
    - SYS-2117
  constraint:
    - CON-021
    - CON-174
  information:
    - INF-680
  objective:
    - OBJ-391
  time:
    - TIM-005
---

# Monster Train 2

## Analysis scope

- Version / ruleset: commercial English Windows Steam base game,
  app 2742830, released 21 May 2025. Use the release-period first-run
  tutorial encounter Dominion's Preservation with Fel and the supplied
  starting cards. The two independent recordings were published at launch.
  Exact Steam depot builds and recording systems were not authenticated.
- Structured analysis target: `PLAT-WINDOWS-PC`. See
  [platform metadata](../../platforms/games.json).
- Entry: first playable Deployment Phase in Dominion's Preservation.
  The starting Pyre has 80 health. The deployment hand holds Fel and
  two Shield Stewards, with four available Ember and no boarded enemies.
- Primary decision loop: place the restricted starting units by floor
  capacity and front position before enemies enter. On normal turns
  compare the visible combat forecast, hand, Ember and remaining threats.
  Place further Stewards and use targeted effects to strengthen the
  blocking line or damage an enemy. Commit the turn to resolve floor
  fights and let surviving attackers move up. Tackle the final boss
  before its repeated attacks consume every defending line.
- Positive exit: defeat the named encounter's final boss while the
  Pyre remains alive and reach the battle victory report. End before
  collecting spoils or choosing a route. Both recordings retain 80
  Pyre health at victory with different defender placements.
- Negative branch: unchanged Ember cannot pay a larger cost and a
  unit cannot be deployed into insufficient floor capacity. Surviving
  enemies can reach the Pyre above the combat floors and attack it.
  Destruction of the Pyre fails the attempt. Neither witness measures
  a losing trace or exact damage in the Pyre room.
- Included: deployment hand and extra Ember, unit capacity and order,
  current hand and cost, printed starter spell effects, combat preview,
  allied and hostile strikes, consecutive waves, upward enemy movement,
  Relentless combat and first-battle victory or Pyre loss.
- Excluded: later battles, choosing starting clans or Pyre Hearts,
  balancing later variants, new card rewards and deck upgrades, other
  champions, trial rewards, active abilities absent from this Fel packet,
  undo and restart, DLC, demo rules, plus exact scoring and drop formulas.
- Direct-play status: no local game launch. Rules were checked against
  publisher documentation and English in-game teaching prompts in both
  recordings. Frames were inspected in the background without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MT2-001 | The commercial Windows Steam release began on 21 May 2025. The first witnessed tutorial battle is Dominion's Preservation, which begins at 80 Pyre health with Fel chosen by the lesson. | Confirmed | Corroborated | High | P1, P2, W1 1:58–2:05, W2 7:43–7:59 |
| MT2-002 | Deployment draws the champion and eligible banner units before ordinary enemies enter. The tutorial hand has Fel and two Shield Stewards. Deployment starts with four Ember and the first ordinary planning turn shows three. | Confirmed | Corroborated | High | P3, W1 1:58–2:38, W2 7:47–8:54 |
| MT2-003 | A unit card consumes its printed capacity on the addressed floor and is playable once per battle in this starter setup. Placement sets the front and rear order. A later legal card can again alter that order. | Confirmed | Corroborated | High | W1 2:04–2:26, 2:38–2:48, 4:38–4:42; W2 7:53–8:54, 12:22–12:30 |
| MT2-004 | End Turn commits automatic, floor-local attacks. An ordinary attack engages the opposing front unit. Survivors from below enter the next room while a new wave appears below. The same deployed allied defenders persist unless removed or explicitly moved. | Observation | Corroborated | High | P2, W1 2:48–2:58, 3:12–3:20; W2 9:14–9:40 |
| MT2-005 | Starter spell targeting and payment precede combat. One-cost Firestarter resolves a point of damage before applying two stacks of Pyregel. One-cost Just Cause moves an eligible addressed unit to the front of its room and grants two Valor. | Observation | Corroborated | High | W1 2:38–2:48, 3:00–3:08, 4:04–4:10; W2 12:22–12:30 |
| MT2-006 | Unused hand cards are discarded between ordinary turns. The next hand is provided with the new turn budget, and discard is recycled for a later draw in W1. The UI marks predicted casualties before commitment. | Observation | Corroborated | High | W1 2:46–2:58, 4:06–4:14, 4:32–4:38; W2 12:22–12:42 |
| MT2-007 | Relentless repeats combat on the boss floor until one side loses its local line. When the bottom defenders fall in W1, the injured boss advances and can be prepared for again. W2 holds and defeats it on the current floor. | Confirmed | Corroborated | High | W1 3:54–4:00, 4:10–4:50; W2 12:30–12:47 |
| MT2-008 | The lesson directs the player to defeat the boss and keep the Pyre alive. Enemies that reach the top threaten its health. Both independent results report battle victory at 80 Pyre health. Ordinary enemy elimination does not require a separate report after the boss falls. | Confirmed | Corroborated | High | P1, P2, W1 2:28–2:36, 3:54–4:00, 4:46–4:51; W2 9:13–9:23, 12:44–12:51 |

## Basic data

- Developer: Shiny Shoe. Publisher: Big Fan Games.
- Platform: commercial Windows Steam base product. Single player.
- Families: tactical forecast and counterplay (`FAM-009`), because
  forecasts and formation choices can mitigate threatened losses, and
  ordered dependency sequencing (`FAM-017`), because survivors from a
  lower floor become the next floor's threat only after combat.
- Sources checked 2026-12-01.

### Sources and limits

- P1. [Commercial Steam product](https://store.steampowered.com/app/2742830/Monster_Train_2/).
  Provides date, publisher, developer and Windows requirements. The
  base release is separate from the demo and later downloadable content.
- P2. [Big Fan Games release and three-tier combat description](https://www.bigfangames.com/games/monster-train-2).
  Shows the split between fighting floors and defence of the Pyre.
  Describes features outside this particular battle, including
  Equipment and Room cards and later Pyre Hearts.
- P3. [Shiny Shoe's post-launch FAQ](https://steamcommunity.com/app/2742830/discussions/0/599654566727845730/).
  Confirms that Deployment precedes the first enemy wave and provides
  phase-specific extra Ember. It does not authenticate the recordings'
  depot builds or require later run features in this lesson.
- W1. [Aco Silicon's 22 May 2025 full commercial tutorial trace](https://www.youtube.com/watch?v=955Ski80KDw).
  At 1:58 the Deployment tutorial appears with the restricted
  hand and four Ember. At 2:12 Fel stands on the second floor, a
  Shield Steward goes in front and a second takes the floor below
  by 2:26. The first wave appears below at 2:28 and the ordinary
  hand and three Ember are visible by 2:38. At 2:50, the bottom
  Shield Steward takes a hit and the enemy front survives. At 2:54,
  enemies are shown in the second room and a new pair occupies the
  first. The boss arrives by 3:58. After defeating the bottom line,
  it carries damage into the second floor by 4:30. The victory
  overlay appears around 4:50. Card stats are observations for that
  trace, not inventory for every version.
- W2. [Rand118's 22 May 2025 release stream, published 23 May](https://www.youtube.com/watch?v=fruyTtMAW9M).
  At 7:43–8:15 the tutorial and first hand independently corroborate
  the prior-to-enemies placement, and the allocation at 8:50 shows
  Fel on the bottom floor with a Steward and a second Steward above.
  At 9:14 the same enemy entry rule is explained. At 12:26–12:30
  the spell tooltip and resulting positions expose Advance and Valor.
  From 12:38–12:44 the boss attacks repeatedly in its current room.
  Victory appears at 12:46 with the Pyre still at 80. No systems,
  raw executables or exact build identifiers were verified on either
  recording. Timing describes footage, not game clocks.

## Mechanical decomposition

### Action Genes

- `ACT-125`: play a held unit into an allowed position within a floor
  or cast a held spell at its permitted target after payment. Putting
  Fel or a Steward down and using Just Cause to change an existing
  formation are different effects of the same addressed card action.
- `ACT-126`: commit the Deployment Phase or the ordinary player turn.
  The former releases the initial wave. The latter resolves the fights
  with the current placements and committed card effects.
- Claims MT2-002–MT2-006.

### System Behaviour Genes

- `SYS-087`: carry eligible undeployed cards through the ordinary
  draw/discard cycle. Unused cards leave the hand at the turn boundary.
  When the draw pile is too short, recycle discard to fill the hand.
- `SYS-163`: execute the played card's clauses before accepting new
  planning input. Firestarter combines immediate damage and a
  follow-on vulnerability. Just Cause moves the target to the front of
  its current room and applies Valor. Valor raises attack and can
  grant Armor to the front unit after combat. Neither card's text implies
  movement to another floor.
- `SYS-809`: release consecutive authored starting formations
  into the same lowest room as the turn sequence progresses. A surviving
  lower wave does not have to be destroyed for another to arrive.
- `SYS-2114`: start an isolated pre-wave deployment phase with the
  champion and banner-eligible units. Give it an increased budget,
  then transition to the ordinary hand and budget when committed.
- `SYS-2115`: resolve the opposing persistent lines within the
  currently occupied room. An ordinary attack addresses the first live
  opposing unit. Defeated front units expose the unit behind them.
- `SYS-2116`: advance surviving ordinary boarders by one adjacent
  tier after the committed floor combat. Damage and eligible statuses
  follow those units while standing defenders continue to hold their room.
- `SYS-2117`: the final Relentless boss repeats the fight in a room
  during the same combat phase until the boss falls or the defending
  line there is gone. A surviving boss climbs to the next tier and
  gives the next room its own planning and engagement.
- Claims MT2-002–MT2-007.

### Constraint Genes

- `CON-021`: each addressed friendly floor has its own occupancy
  capacity in pips. The selected unit must fit in the remaining pips
  of that floor. Another floor's unused pips cannot pay for it.
- `CON-174`: even with space, a card needs its current Ember cost
  and an eligible target. An ordinary turn's card reserve is separate
  from that one floor's physical capacity.
- Claims MT2-002, MT2-003, MT2-005.

### Information Genes

- `INF-680`: the current engagement forecast marks predicted unit
  deaths before ending the turn. Costs, attack, health, capacity,
  enemy positions and Pyre health give context for revising the line.
  The mark is a prediction and can change after another legal card.
- Claims MT2-003–MT2-008.

### Objective Genes

- `OBJ-391`: defeat the scheduled local boss while the protected
  Pyre remains above zero. Local defenders can be lost and an enemy
  can advance without ending the attempt. The positive state settles
  in the battle report before reward selection.
- Claims MT2-007, MT2-008.

### Time Genes

- `TIM-005`: several card decisions fit in one ordinary planning
  phase. After commitment, the scheduled fights, attacks, movement and
  draw resolve before returning to flexible input. A Relentless exchange
  does not reopen that planning window between successive strikes.
- Claims MT2-004–MT2-007.

## Reproducible transitions

| Before | Action | Resolution or bounded branch | Claim |
| --- | --- | --- | --- |
| Deployment with no enemies, Fel, two Shield Stewards and four Ember | Put Fel behind a Steward in the second room and another Steward below | Pips and card costs limit each placement. The standing line remains ready while the hand still belongs to deployment. | MT2-002, MT2-003 |
| Deployment setup complete | End Turn with potential unused Ember | First hostile line boards the lowest room. Ordinary planning supplies its own hand and three Ember. | MT2-002, MT2-004 |
| Two defenders on one floor, one in front | Cast Just Cause on the other | The chosen unit takes the front and receives Valor, changing the next ordinary attack target and the combat forecast. | MT2-003, MT2-005, MT2-006 |
| Ordinary wave at bottom and defenders on two levels | End Turn | Fights play out in occupied rooms. Surviving bottom attackers climb while a new pair enters below. | MT2-004 |
| Bottom defenders face Relentless | End Turn and observe the exchanges | Repeat inside the boss room. If the defenders collapse first, the injured boss reaches the next floor and another planning window opens. | MT2-007 |
| Boss defeated with Pyre health above zero | Receive the battle report | Victory settles independently of collecting rewards or completing the entire run. | MT2-008 |

## Strategic and experiential structure

- One room can absorb the early attacks while another preserves a
  strong line for the surviving wave or boss. With the same opening
  hand, the independent traces choose different floors for Fel.
- Just Cause can expose Fel to enemy attacks to trigger her Revenge
  benefit. Putting a Shield Steward first instead protects Fel from
  the default strike while she attacks from behind. These choices
  consume the same small turn budget as damage spells.
- A forecasted death can be a reason to move the front or remove
  the attacker now. The next wave and the Pyre are independent
  reasons to preserve room capacity for later cards.

## Replay and variation

- The two release traces agree on the starting encounter and layout
  rules. They choose different floor allocations and spell timings.
- W1 defeats the boss in the second room after losing its ground
  defenders. W2's repeated fight ends without the equivalent extra
  floor advance. Both outcomes protect the Pyre and finish this node.
- Ordinary route, draw orders across variants, later clan cards and
  the fail-state damage trace require separate evidence.

## Adjacent systems and history

- Slay the Spire also converts a held hand and turn budget into
  prepared effects before End Turn. Its scoped fights settle enemy
  intents and feed a retained route state, without placing
  persistent allied front lines across a rising enemy route.
- Bloons TD 6 has scheduled recurring waves and empty-route breaks.
  Its scoped ordinary success counts the defence stock at the
  schedule terminal. The train fight needs a living Pyre and a
  defeated boss, and boarders can create further combat on arrival.
- The publicly available Monster Train 2 demo and later DLC expose
  other run packets. Neither is used to infer exact lesson stats.

## Normalised genome

| Type | Active gene IDs | Candidate genes or parameters |
| --- | --- | --- |
| Action | ACT-125, ACT-126 | held card, target, printed clause, turn commit |
| System Behaviour | SYS-087, SYS-163, SYS-809, SYS-2114, SYS-2115, SYS-2116, SYS-2117 | pre-wave hand and budget, line order, wave index, ascent and repeated boss combat |
| Constraint | CON-021, CON-174 | room pips, current Ember and eligibility |
| Information | INF-680 | forecast, input state and current threat |
| Objective | OBJ-391 | named first boss and protected Pyre |
| Time | TIM-005 | flexible planning followed by committed resolution |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `781` (`GAME-0001`–`GAME-0781`).
- Exact genome matches: none.
- Tied near matches: `GAME-0120` — Slay the Spire (`6 / 37 = 0.162162`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0120` — Slay the Spire | Held-card play and explicit commitment, declared effect resolution, hand turnover, cost and target checks, flexible planning before committed combat | Its scoped fight has single-area hostile intents and persistent route health. Monster Train 2 opens with a restricted deployment stage, holds allied lines across vertically ordered rooms and settles the node when the boss falls with the Pyre intact. | Near, `6 / 37 = 0.162162` |

### Preserved research notes

- New genes: SYS-2114, SYS-2115, SYS-2116, SYS-2117, INF-680, OBJ-391.

## Taxonomy impact

- Eight active definitions are reused. Six are added because the
  pre-contact hand, independent formation fights, ordered vertical
  movement, repeated boss exchange, casualty forecast and boss/Pyre
  terminal have distinct inputs or accountable state changes.
- [Taxonomy Change 523](../../../research/taxonomy-changes/TAXONOMY_CHANGE_523.md)
  records the boundary decisions. Earlier signatures are retained.

## Negative results

- No route selection, equipment or deck reward gene is imported into
  a scope that ends before claiming the first reward.
- An ordinary turn's card payment does not purchase extra floor capacity.
- Advance changes the front of the same room. The adjacent-tier move is
  a separate transition driven by enemy survival and turn commitment.
- Killing all initial enemies or seeing a temporarily empty room is
  insufficient for victory before the boss encounter.
- Neither the demo nor ordinary later Covenant variants justify exact
  tutorial stats or a failed exploration of the Pyre room.

## Delta summary

## New facts

- [Confirmed | Corroborated | High] Deployment reserves eligible units
  and extra Ember before the initial wave, then changes to the
  ordinary hand and resource budget.
- [Observation | Corroborated | High] The two traces place Fel
  differently. W1's injured boss climbs after local defeat of
  the allied formation. Both preserve 80 Pyre health at victory.

## New genes

- [Observation | Corroborated | High] Four system boundaries separate
  deployment, ordered local combat, ascending survivors and a repeated
  boss engagement. The predicted-death display and joint victory
  outcome add one information and one objective gene.

## New combinations

- [Observation | Direct | High] No proper-subset combination in the
  canonical combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_523` adds
  six definitions. Prior signatures and stable IDs are retained.

## New questions

- Which failed first-battle placements carry the boss all the way
  to the Pyre? The exact branch should be measured on a native build.
- How much did launch and later updates change preview behaviour under
  edge cases without changing the selection and ascent rules?

## Next recommended game

- [Hypothesis | Limited | Medium] GAME-0783 Dynamite Headdy on Sega Genesis.
- Measure an early acquired head by following the resulting command
  and in-level transition. Keep the Selection 070 order.

## Why this game

- [Observation | Corroborated | High] A visible three-floor route
  turns surviving enemies into the next room's problem. The scope
  isolates that transition from ordinary card payment, positioning
  and the special repeated boss resolution.
