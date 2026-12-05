---
game_id: GAME-0852
slug: griftlands
game_title: "Griftlands"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-107
    - ACT-125
    - ACT-126
    - ACT-128
  system:
    - SYS-087
    - SYS-163
    - SYS-164
    - SYS-165
    - SYS-2243
    - SYS-2244
    - SYS-2245
  constraint:
    - CON-094
    - CON-174
  information:
    - INF-740
  objective:
    - OBJ-416
  time:
    - TIM-005
---

# Game: Griftlands

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: commercial English Nintendo Switch base game,
  released June 4, 2021. Use the launch-period Sal story negotiation
  recorded the following day. The capture's installed build,
  region and input telemetry are unverified.
- Structured target: PLAT-NINTENDO-SWITCH. Sal's Day 1 stolen-goods
  inquiry, the observed Convince Tiq encounter in the Gutted Yote.
  This is the first negotiation in the witnessed run.
- Entry: Sal confronts Tiq about goods taken from Bennawem.
  Begin with the transition into Convince Tiq and the offered
  first-negotiation tutorial. Her witnessed starting Resolve is
  30 out of 30 and Health is 58 out of 58. The field starts with
  the pet contribution and no player cards yet spent.
- Primary decision loop: read the current hand, action allowance,
  core arguments and target-specific incoming intents. Play a
  legal card to address an argument or add protection. End the
  turn to let the notified intents resolve and refresh the hand.
  Reduce Tiq's core Resolve, settle the reward and read the clue.
- Positive terminal: the final card defeats Tiq's core argument,
  the negotiation-success screen offers a reward, and returning
  to dialogue yields the buried-goods location. Stop once
  Buried Goods is visible on the map, before travelling there.
- Included: the scoped card hand and action refresh, single
  addressed card effects, separate arguments, target-specific
  intentions, Composure, Tiq's growing Impatience, surviving
  Resolve and its distinction from Health, the single reward
  choice and the disclosed destination.
- Excluded: other jobs and initiators, the preceding physical
  fight, pet acquisition and upkeep, full relationship and
  prestige systems, day-wide deck optimisation, flourish use,
  exact card variance distributions, later fights, ports,
  later updates and unobserved loss branches.
- Potential scoped modules: compare deliberately defending the
  pet's argument against allowing it to fall. Separately trace
  the result of conceding on an authenticated Switch build.
- Direct-play status: no personal Switch execution, installed
  build hash or input trace. The first negotiation and its
  tutorial were inspected as silent background frames from
  published Switch footage. The tutorial uses a separate
  illustrated example to explain the general rules.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `GL-001` | Klei released the full Switch title on June 4, 2021. The official product description separates negotiation and battle decks. The observed Day 1 encounter is the captured run's first negotiation. | Observation | Corroborated | High | P1, P2, P3, W1 18:28–18:46. |
| `GL-002` | The on-screen tutorial describes a draw of five cards, three actions, a per-card cost and discarding the hand at turn end. The live play shows one-action cards consuming that allowance and the next player phase restoring it. | Observation | Corroborated | High | W1 18:50–19:01 and 20:08–20:47. |
| `GL-003` | Core and ordinary arguments are separate targets. At the first turn boundary Tiq's shown two-point responses address the player-side pet argument. It disappears across those responses while Sal's core is still at 30 as the next hand appears. | Observation | Corroborated | High | W1 19:15–19:32, 20:08–20:38. |
| `GL-004` | On Turn 2 a four-point response is displayed against Sal's core. Deflection adds three Composure to the one already displayed. The ensuing four-point response shows zero uncovered damage and leaves the core at 30. The tutorial describes Composure as a one-turn property that can apply to a friendly argument. | Observation | Direct | High | W1 19:30–19:42 and 20:38–20:55. |
| `GL-005` | Tiq's Impatience grows across the captured turns. At three stacks the tooltip specifies increased damage when intents and arguments are deployed and increased Resolve when arguments are deployed. It is marked invulnerable. | Observation | Direct | High | W1 20:38–21:40, including the Turn 4 tooltip. |
| `GL-006` | The last Threaten targets Tiq's one-point core while other Tiq icons remain. That play yields success. Sal retains 22 out of 30 Resolve and 58 out of 58 Health after the encounter. | Observation | Corroborated | High | W1 guide at 19:02–19:12 and live outcome at 21:34–21:48. |
| `GL-007` | Success offers a choice of one of three negotiation cards or money. The player drafts Build Rapport, returns to Tiq's disclosure and then sees the Buried Goods destination on the map. | Observation | Direct | High | W1 21:48–22:26, P1 for separate deck families. |

## Basic data

- Release / origin: Klei Entertainment, Nintendo Switch digital
  release of June 4, 2021.
- Platform or physical form: Nintendo Switch eShop. English
  interface. The installed binary and console revision of the
  capture were not inspected.
- Puzzle family: FAM-009 for explicit phase commitments in
  response to visible, target-specific intent markers.
- P1: [Nintendo Switch eShop product listing](https://www.nintendo.com/en-gb/Games/Nintendo-Switch-download-software/Griftlands-1864803.html),
  showing edition, date and separate negotiation and combat decks.
- P2: [Klei's console availability record](https://support.klei.com/hc/en-us/articles/360044519952-Where-can-I-buy-Griftlands),
  last updated June 4, 2021, for the commercial hardware boundary.
- P3: [Klei's official game overview](https://www.klei.com/games/griftlands),
  for Sal's campaign and the role of negotiation in progression.
- W1: [Handheld Players' launch-period Switch recording](https://www.youtube.com/watch?v=32raVrBOQow&t=1109s),
  published June 5, 2021. The inspected negotiation starts
  around 18:30 and returns to the actionable map around 22:25.
  The tutorial after entry uses a separate illustrated opponent
  and is evidence for the text of the rules, not Tiq's stats.

## Mechanical decomposition

### Action Genes

- `ACT-107`: finish the post-success exchange to obtain the
  location of the buried goods. The map makes the fact actionable.
  `GL-007`.
- `ACT-125`: play one legal held card with the cost and target
  currently shown. Examples include Deflection on Sal's core
  and the last Threaten on Tiq's core. `GL-002`, `GL-004`, `GL-006`.
- `ACT-126`: commit End Turn to allow Tiq's responses and the next
  hand. Unspent ordinary plays end with that hand. `GL-002`, `GL-003`.
- `ACT-128`: take one offered negotiation card, or leave the
  card offer for money. The captured draft adds Build Rapport.
  `GL-007`.

### System Genes

- `SYS-087`: ending the turn clears ordinary cards and feeds
  the discard pile. The next player phase draws a replacement
  hand, with discard recycling when there is insufficient draw
  supply. `GL-002`, `GL-003`.
- `SYS-163`: pay for a specific card and resolve its text before the
  next play. Deflection adds three Composure and Threaten resolves
  its shown damage range. `GL-004`, `GL-006`.
- `SYS-164`: the opposing intent executes when the player ends
  the phase. The first two marked replies stay on their shown
  pet-argument target. `GL-003`, `GL-004`.
- `SYS-165`: on this target, temporary Composure is consumed before
  lasting Resolve. Four Composure absorbs the shown four-point
  reply on Sal's core. `GL-004`.
- `SYS-2243`: a core and its ordinary auxiliary arguments can
  coexist as separately damageable objects. A depleted ordinary
  argument can be removed while its owner still has a core.
  `GL-003`, `GL-006`.
- `SYS-2244`: uncovered core Resolve loss is reflected in the
  post-negotiation resource separately from bodily Health.
  `GL-004`, `GL-006`, `GL-007`.
- `SYS-2245`: Tiq's persistent stack raises the value of newly
  deployed intents and arguments, with an additional Resolve
  increase for arguments. `GL-005`.

### Constraint Genes

- `CON-094`: ordinary card plays share an action allowance.
  The witnessed recurring turn supplies three actions. `GL-002`.
- `CON-174`: the card needs sufficient remaining actions and the
  appropriate target. A defensive target and an opposing target
  are different choices. `GL-002`, `GL-004`, `GL-006`.

### Information Genes

- `INF-740`: the pending response identifies the affected
  argument and magnitude before End Turn. Separate red
  markers distinguish the pet argument's replies from the
  later four-point response to the core. `GL-003`, `GL-004`.

### Objective Genes

- `OBJ-416`: destroy the opponent's core argument and settle
  the resulting conversation to register the requested
  next location. Tiq's other arguments need not all disappear
  before this branch resolves. `GL-006`, `GL-007`.

### Time Genes

- `TIM-005`: play a bounded set of cards before ending the
  player phase. The announced replies occur before the next
  planning hand. `GL-002`, `GL-003`, `GL-004`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Sal approaches Tiq on the stolen-goods job | Enter Convince Tiq and open the tutorial | The Switch interface shows the rules and opens the negotiation hand with separate cores | The chosen dialogue invokes its own card phase | `GL-001`, `GL-002` |
| A player phase has available actions and legal held cards | Select an effect card and confirm the indicated eligible argument | The card resolves and debits the shown action cost | Card payment and resolution occur before End Turn | `GL-002`, `GL-004` |
| Tiq has two shown attacks assigned to the pet argument | End the first player turn | Tiq's sequence removes the auxiliary argument and Sal still has 30 core Resolve | An argument can be depleted independently of the core | `GL-003` |
| A four-point reply targets Sal's core with one Composure | Apply Deflection then finish Turn 2 | Composure reaches four. The reply shows zero uncovered damage and the core stays at 30 | Temporary protection is counted against the named target | `GL-004` |
| Later rounds continue without a terminal | Inspect Tiq's Impatience | Three stacks display an increase to deployed damage and argument Resolve | Waiting exposes future plays to greater pressure | `GL-005` |
| Tiq's core has one Resolve, with other icons remaining | Resolve Threaten against the core | The reward screen declares success. Sal has 22 out of 30 Resolve and 58 out of 58 Health | The core governs success and the two resources are distinct | `GL-006` |
| The card reward and final dialogue are available | Draft Build Rapport and continue talking | Tiq discloses the location and Buried Goods appears on the map | The success opens a concrete next destination | `GL-007` |

## Strategic and experiential structure

The player can choose to address a pending threat or spend actions
to reach Tiq's core sooner. End Turn commits that choice. Letting an
ordinary argument fall can preserve actions to use against the core.
As Impatience grows, defending indefinitely becomes less attractive.
The recorded success still costs some Resolve for later negotiations.

## Replay and variation

- The same tutorial describes installing or defending ordinary
  arguments, so another hand or target choice could change which
  arguments survive. The snapshot is one recorded path.
- The displayed attack ranges leave individual damage outcomes
  variable. No random-generator, pre-draw or timing implementation
  was inspected.
- The alternative money reward is visible. Its uptake and any
  later card performance were outside the captured decision.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-107`, `ACT-125`, `ACT-126`, `ACT-128` | clue, single-card target and payment, End Turn and one reward card |
| System | `SYS-087`, `SYS-163`, `SYS-164`, `SYS-165`, `SYS-2243`, `SYS-2244`, `SYS-2245` | new hand, card and intent resolution, Composure, separated arguments, retained Resolve and escalation |
| Constraint | `CON-094`, `CON-174` | shared actions per turn and eligible targets |
| Information | `INF-740` | target and magnitude of a pending reply |
| Objective | `OBJ-416` | deplete the opposing core and open the buried-goods destination |
| Time | `TIM-005` | player card phase and subsequent committed replies |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `851` (`GAME-0001`–`GAME-0851`).
- Exact genome matches: none.
- Tied near matches: `GAME-0120` — Slay the Spire (`10 / 35 = 0.285714`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0120` — Slay the Spire | `ACT-125`, `ACT-126`, `ACT-128`, `CON-094`, `CON-174`, `SYS-087`, `SYS-163`, `SYS-164`, `SYS-165`, `TIM-005`: pay for individual cards, defend against announced replies, redraw and inspect an offered deck addition. | Slay the Spire spends lasting Health as the player advances through a combat climb. Griftlands assigns protection and pressure to distinct arguments, tracks Resolve separately and opens a named map destination after settling this one conversation. | Near, `0.285714` |

## Taxonomy impact

Reuse eleven existing definitions and add five for ordinary
argument separation, Resolve carryover, Tiq's pressure stack,
argument-specific intent disclosure and the core-to-clue terminal.
See [TAXONOMY_CHANGE_592](../../../research/taxonomy-changes/TAXONOMY_CHANGE_592.md).

## Adjacent systems and history

The tutorial and capture confirm that battle and negotiation have
their own card surfaces. Travelling to the buried goods and the
fight at that destination are separate units. The commercial
Switch release was selected after the original alpha and PC
Early Access periods.

## Delta summary

Add the commercial Switch negotiation from the first tutorial
prompt through the hand and argument exchange to the revealed
Buried Goods marker.

## New facts

- Targeted replies can remove an auxiliary argument without
  reducing the player's core in the same turn.
- Part of a successful negotiation can leave an enduring Resolve
  cost even though bodily Health is unchanged.

## New genes

- `SYS-2243`, `SYS-2244`, `SYS-2245`, `INF-740` and `OBJ-416`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Five operational boundaries added. Prior signatures and
  definitions are preserved.

## Negative results

- No authenticated Switch session, build digest, frame-level button
  traces or measured card probabilities.
- No observed settlement of the concession or defeat variants.
- No ordinary battle or campaign-terminal genes inferred merely
  from a card interface or a depleted Resolve value.

## Follow-up

Record another Tiq negotiation on a verified Switch release.
Compare a defended pet argument with the preserved-actions path,
then capture the altered reply and post-negotiation Resolve.
