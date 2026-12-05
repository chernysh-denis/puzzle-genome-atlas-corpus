---
game_id: GAME-0871
slug: mullet-madjack
game_title: MULLET MADJACK
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-1045
  system:
    - SYS-215
    - SYS-369
    - SYS-578
    - SYS-1556
    - SYS-2271
    - SYS-2272
  constraint:
    - CON-068
  information:
    - INF-179
    - INF-755
  objective:
    - OBJ-424
  time:
    - TIM-003
---

# Game: MULLET MADJACK — buy enough lifetime to reach the checkpoint

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Jack's remaining life is the local clock. Read the credit due for what
you do in this corridor and decide where to spend the seconds.

## Analysis scope

- Version / ruleset: English-language commercial Xbox Series X|S edition
  of March 13, 2025, by HAMMER95 and Epopeia Games. Target:
  `PLAT-XBOX-SERIES`. W1 identifies Xbox Series X and shows the Normal
  preset with ten seconds of life and a two-second ordinary kill award.
  Exact installed update, storage entitlement and input timing are unverified.
- Packet: the timed tail of the Floor 01 Nakamura Plaza tutorial. Start
  at the tutorial's item-finisher setup immediately before the ten-second
  lifespan briefing and its release to the live corridor. Take the two
  observed attempts through the failed jump approach and the successful
  checkpoint. Earlier untimed lessons only identify inputs and route cues.
- Primary decision loop: use the picked-up item and nearby robot for the
  first dash finisher. Read remaining time and the next corridor or target.
  Move, use direct shots or eligible close attacks to gain seconds, and
  choose whether a soda machine is worth approaching. Keep moving toward
  yellow doors. Jump the marked step and reach the checkpoint before zero.
- Success: approach and enter the final marked door while alive. The
  screen changes to `CHECKPOINT` and explicitly credits the tutorial.
  Killing an enemy and getting more time leaves the corridor live.
- Failure: the first approach reaches zero before the jump and exit,
  produces the failure display and returns to the lesson on confirmation.
  The retry restores the ten-second starting allotment and finisher setup.
- Included: direct movement, jump and contextual attacks, the temporary
  item finisher, combat exchanges, one shared life clock, observed time
  awards, soda, short-chain bonus, deadline, retry and credited exit.
- Excluded: later floors and upgrades, global kill or weapon tables,
  random generation, boss health, offline and no-timer modes, other
  difficulties, exact damage amounts and unmeasured input windows.
- Direct-play status: no personal Xbox session. Reviewed frame sequences
  from two attributed Xbox Series X recordings in the background without
  audio, the official store entry and the developer's digital manual.
  W2 uses fifteen seconds, so only shared route structure transfers.
  P2 describes general rules and gives example amounts that differ from W1.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MMJ-001 | The released console target is Series X&#124;S. The observed Normal preset declares ten seconds of life and a two-second ordinary reward. | Observation | Corroborated | High | P1, W1 2:00–2:10; W2 identifies a different allowance. |
| MMJ-002 | Pick up the offered item and apply the dash-finisher prompt at an eligible close robot. The sequence removes it, displays the finisher credit and hands back movement with the ten-second cap. | Observation | Corroborated | High | P2 dash and item sections; W1 6:20–6:37. |
| MMJ-003 | Normal play drains one life clock. Hostile harm can cut the same reserve. Ordinary pistol defeat credits two seconds, and credited special hits or finishes can award a different amount. Displayed time tops out at ten in these attempts. | Observation | Corroborated | High | W1 5:56–6:14 and 6:36–6:46. P2 corroborates the causal rule, with different example awards. |
| MMJ-004 | Kick the life-soda fixture to use the can. A ten-second credit restores the shown clock to ten while the route remains live. | Observation | Corroborated | High | W1 soda lesson around 4:52; retry 6:44–6:46, can animation and cap. |
| MMJ-005 | Closely spaced defeats can show a separate chain bonus. The retry shows a second-link bonus of one second alongside the two-second kick reward. | Observation | Corroborated | High | W1 6:47–6:49; P2 describes a short continuation interval. |
| MMJ-006 | Zero ends the attempt before the exit. Confirming the failure restarts the lesson with its early route and ten-second allotment. | Observation | Corroborated | High | W1 6:13–6:24 and 6:24–6:37; P2 life display and expiry. |
| MMJ-007 | Read the current corridor and its next marked door. Jump the raised step, then enter the terminal with positive time. The checkpoint screen and Xbox tutorial achievement credit completion. | Observation | Corroborated | High | W1 4:54–4:58, 6:49–6:59; W2 4:25–4:32 shows the same terminal. |

## Basic data

- P1: [Official Xbox store listing](https://www.xbox.com/en-US/games/store/mullet-madjack/9PG8TV30NN9H).
  The commercial listing supplies the supported generation, developer,
  publisher and March 13, 2025 Xbox release date.
- P2: [HAMMER95 English digital manual](https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2111190/manuals/3129079a7d06753277020faaf2b19dad5d42fcc5/MANUAL_english.pdf).
  See the difficulty, scores, interface and dash-finisher sections.
  The manual's examples use a three-second ordinary kill. W1 is the
  source for the selected console preset and observed two-second award.
- W1: [VGC Xbox Series X capture](https://www.youtube.com/watch?v=zDwGucgFh5k&t=354s),
  published March 15, 2025. The opening shows the difficulty selection.
  The paired attempts show the same local route through failure and credit.
- W2: [Independent Xbox Series X capture](https://www.youtube.com/watch?v=BveQHFHaMBM&t=235s).
  This edited recording corroborates the phone-based briefing and the
  same checkpoint terminal at a different starting allowance.
- Family: `FAM-010`. Local choices are made under continuing depletion,
  with separate opportunities to buy more time before reaching the exit.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Steer along the marked corridors and jump the step while
  controlling the same actor. MMJ-007.
- `ACT-161` — Aim and fire the starter pistol at a visible robot, or attack
  a compatible close target or fixture. MMJ-003–MMJ-004.
- `ACT-1045` — Apply the picked-up finisher item by dashing toward the
  compatible nearby robot. It replaces the ordinary movement or kick
  outcome at that target, with a committed finisher. MMJ-002.

### System Behaviour Genes

- `SYS-215` — Directed shots, close attacks and hostile responses settle as
  live combat while the player can reposition. MMJ-003.
- `SYS-369` — Failure followed by confirmation returns the lesson to
  its authored entry with restored starting lifetime. MMJ-006.
- `SYS-578` — Hostile harm and recovery change the same survival pool,
  denominated in seconds here. This packet shows no second health
  balance settling separately from the clock. MMJ-003–MMJ-004.
- `SYS-1556` — The soda interaction produces a typed ten-second award and
  restores the live clock to its cap. This observation does not distinguish
  overflow arithmetic from a full refill at higher capacities. MMJ-004.
- `SYS-2271` — A defeated robot's credited finish class determines an
  immediate allowance on the running clock. The witnessed ordinary pistol
  defeat and the item finisher show different amounts. MMJ-002–MMJ-003.
- `SYS-2272` — Rapid successive defeats can credit a separate short-chain
  time bonus on top of the later finish award. MMJ-005.

### Constraint Genes

- `CON-068` — Once the briefing releases the player, the authoritative
  countdown reaches terminal failure if it expires before the checkpoint.
  Gains can change the remainder without changing the zero rule. MMJ-006.

### Information Genes

- `INF-179` — Read the current corridor's geometry, visible hostiles, soda
  fixture, jump prompt and yellow route marking. Later rooms are not
  disclosed by those cues. MMJ-004, MMJ-007.
- `INF-755` — Read remaining lifetime and each credited event separately.
  The phone and lower display show the remaining budget; nearby feedback
  identifies a source, amount or chain award. MMJ-003–MMJ-005.

### Objective Genes

- `OBJ-424` — Reach the authored exit of a live combat corridor with
  positive replenishable lifetime and receive its terminal credit. The
  scoped endpoint is the acknowledged first tutorial checkpoint. MMJ-007.

### Time Genes

- `TIM-003` — Aim, fire, move and jump while the clock keeps advancing in
  the active corridor. The scripted briefing, failure and checkpoint
  are separate interface states. MMJ-002–MMJ-007.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| First item in reach before the enabled clock section | Acquire the item and use the displayed finisher input on the close robot | Finisher credit removes it. The ten-second briefing gives way to live control. | MMJ-002 |
| Live route with a firing line to an ordinary robot | Aim and defeat it with the pistol | An ordinary two-second award appears; movement and depletion continue in the same attempt. | MMJ-003 |
| Time has fallen below the maximum near the vending fixture | Kick the fixture at close range and take the soda | The can animation and ten-second credit restore the clock to ten. The pickup does not settle the checkpoint. | MMJ-004 |
| Two eligible defeats occur in quick succession | Read the second kick's event feed | The ordinary two-second action reward and a separate one-second second-link bonus appear together. | MMJ-005 |
| An early attempt is approaching the raised jump at low time | Continue the approach until the remainder reaches zero | Live action terminates before exit entry. Confirmation returns to a new ten-second attempt in the lesson. | MMJ-006 |
| Retried approach reaches the step with positive time | Jump forward and go through the last marked door | The game switches to the checkpoint presentation and credits the tutorial. | MMJ-007 |

## Strategic and experiential structure

Consider the time it takes to reach a robot or soda as well as the
seconds it can return. A plain defeat can buy the next few strides
without stopping depletion. An item finisher has a larger reward but
requires the item and a reachable target. Soda is useful while the
reserve is low, and additional time is clipped by the witnessed cap.
The first failure illustrates that even a recently credited kill can
leave too little time for the remaining movement.

## Replay and variation

Select Normal and begin Nakamura Plaza with the tutorial playable.
The W1 packet enters after the earlier untimed movement, door, dash
and breakable-glass prompts. Compare the first approach at 6:12–6:16
with the same jump at 6:49–6:52 in the retry. Use the visible two-second
ordinary award and the checkpoint credit as separate observations.
Timer-free modes and W2's different allowance do not supply Normal values.

## Adjacent systems and history

Weapon upgrades, procedurally varied later floors, online rankings
and the full rescue objective continue beyond the checkpoint.
They do not establish any requirement for this tutorial's credit.
The frame sample does not isolate the exact damage or the matching
radius of the item-finisher prompt.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161`, `ACT-1045` | Corridor movement, aim, shot, jump and acquired item finisher |
| System Behaviour | `SYS-215`, `SYS-369`, `SYS-578`, `SYS-1556`, `SYS-2271`, `SYS-2272` | Live combat, retry, shared life budget, soda, defeat credit and chain bonus |
| Constraint | `CON-068` | Positive remaining lifetime through terminal arrival |
| Information | `INF-179`, `INF-755` | Visible threats and route, current lifetime and separate award feedback |
| Objective | `OBJ-424` | Authored timed corridor exit and tutorial credit |
| Time | `TIM-003` | Real-time action under ongoing depletion |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `870` (`GAME-0001`–`GAME-0870`).
- Exact genome matches: none.
- Tied near matches: `GAME-0818` — Minecraft Dungeons II (`5 / 18 = 0.277778`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0818` — Minecraft Dungeons II | `ACT-008`, `ACT-161`, `INF-179`, `SYS-215`, `TIM-003` | Both support steering, targeted attacks and immediate threat reads in live action. Minecraft Dungeons II's selected combat beat structures its response around a committed dodge roll and distinct assigned weapon inputs. Jack converts credited attack outcomes into seconds of life and has to reach a marked checkpoint before that reserve expires. | Near, `0.277778` |

## Taxonomy impact

[Taxonomy Change 610](../../../research/taxonomy-changes/TAXONOMY_CHANGE_610.md)
separates the item-enabled finisher, capped defeat awards, chain bonus,
award display and time-funded checkpoint. Nine existing genes model
the supporting mechanics. Earlier signatures and combinations are unchanged.

## Delta summary

An ordinary robot defeat adds seconds to the same clock that can
end the attempt. A distinct route arrival settles the tutorial.

## New facts

- MMJ-003 separates Normal's two-second ordinary award from the larger
  special award and observed ten-second ceiling.
- MMJ-005 records the separate rapid-defeat bonus.
- MMJ-006 and MMJ-007 distinguish expired approach, authored retry and
  the positive-time checkpoint transition.

## New genes

- `ACT-1045`, `SYS-2271`, `SYS-2272`, `INF-755`, and `OBJ-424`.

## New combinations

- None. No verified proper subset is supported.

## Taxonomy changes

- Five additions and nine reuses. See
  [Taxonomy Change 610](../../../research/taxonomy-changes/TAXONOMY_CHANGE_610.md).

## Negative results

- The companion manual's particular ordinary kill amount does not
  transfer to the captured Xbox Normal preset.
- The timed tutorial establishes no exhaustive required-enemy count.
- The exact update, internal combo duration and damage amounts are unverified.
  A separately timed release or cross-difficulty equivalence is not inferred.

## Follow-up

Test whether the same terminal credits with a bypassed robot, and compare
a capped soda with a modified maximum before inferring its overflow arithmetic.

## Next recommended game

- [Lady Sia](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_080.md)
  shifts to a bounded rescue and stage-completion rule on Game Boy Advance.
