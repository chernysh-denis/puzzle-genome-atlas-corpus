---
game_id: GAME-0963
slug: herzog-zwei
game_title: "Herzog Zwei"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-380
    - ACT-1118
  system:
    - SYS-551
    - SYS-2410
    - SYS-2411
  constraint:
    - CON-417
  information:
    - INF-117
  objective: []
  time:
    - TIM-003
---

# Game: Herzog Zwei — Deliver infantry to take a relay base

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Buy a soldier and assign a separately priced order. Fly it to open
ground near the relay and set it down. The soldier approaches the
base on its own. The fourth eligible entry changes ownership.

## Analysis scope

- Version / ruleset: Technosoft's full Japanese Mega Drive cartridge
  `T-18023`, December 15, 1989, `PLAT-SEGA-GENESIS`. One-player
  Abgrund Type A, with the red side and ordinary controls.
- Entry: the starting headquarters is friendly. From the long-range
  radar, choose an uncontested neutral relay as the local target. At
  deployment, choose traversable ground from which that relay is the
  nearest capturable base.
- Primary decision loop: press C for the strategy window and use the
  directional pad to choose `INFANTRY` and `AT-101`. The latter
  prioritises enemy units before heading for a nearby neutral or
  hostile relay. The isolated route starts with no immediate hostile
  interruption. Check the 2,000 G total and press A to order on the
  Japanese controls. Return to the field and wait for readiness.
  Hover over the centre of the friendly headquarters or a friendly
  relay and press A to take one cargo unit. Fly to the chosen ground
  and press A to unload. The infantry unit continues under its order.
- Exit: the relay changes ownership on the fourth infantry entry for
  the same side. Verify its side colour rather than treating production,
  unloading or proximity as progress by itself. Stop after this one
  relay settles.
- Included: priced command, short production and ready state, direct
  flight and explicit transfer, autonomous ordered approach and the
  ownership threshold.
- Excluded: recapture disputes, selection ties, enemy engagement
  outcomes, precise production frames, fuel and repairs after capture,
  destruction of a headquarters and match victory.
- Direct-play status: no independent session on the Japanese cartridge.
  A Mega Drive recording with unspecified region shows Abgrund A,
  itemised prices, readiness, transport and a release beside a relay.
  The Japanese manual establishes the Japanese controls and documents
  the fourth-entry condition. The sampled footage does not establish
  the ordinal of that specific delivery or record all four entries.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| HZ-001 | Technosoft released Japanese Mega Drive cartridge T-18023 on December 15, 1989. | Confirmed | Direct | High | P1 |
| HZ-002 | A unit and its behaviour order have separate prices. INFANTRY costs 500 G and AT-101 costs 1,500 G. The Japanese controller's A button confirms production from the strategy window. | Confirmed | Corroborated | High | P2, S1, S2 |
| HZ-003 | A pending unit becomes ready after production. A hovering jet picks it up at a friendly base with A. A over eligible ground releases the retained cargo. | Confirmed | Corroborated | High | P2, S1, S2 |
| HZ-004 | A released unit uses the assigned order. AT-101 prioritises attacking and then heads for a nearby neutral or enemy relay. AT-101H reverses that priority and costs 1,800 G. | Confirmed | Corroborated | High | P2, S1, S3 |
| HZ-005 | A relay becomes friendly once four of the side's infantry enter. The surface and long-range radar distinguish neutral and held relays by colour. | Confirmed | Corroborated | High | P2, S1 |
| HZ-006 | An Abgrund A recording shows the 2,000 G pair at 1:07, readiness at 1:27, flight to the relay at 1:29–1:31, then a red infantry unit on the ground at 1:32. | Observation | Direct | High | S2 |

## Basic data

- Release / origin: Technosoft, original Japanese retail cartridge.
  The manual read from Sega's reissue archive is the original Japanese
  booklet. The European guide corroborates rules but its printed
  production button differs. Use the Japanese booklet for input.
- Mechanical family: `FAM-015`, agent routing and coordination.
  The player flies and chooses where to release. The infantry soldier
  then independently completes the ground leg according to its order.
- Primary sources:
  - **P1** [Sega Japanese Mega Drive software catalogue](https://www.sega.jp/fb/segahard/md/soft_licensee.html),
    Technosoft, date and cartridge identifier.
  - **P2** [Japanese retail booklet](https://www.sega.jp/genesismini2/jp/assets/manual/pdf/JP_Herzog-Zwei.pdf).
    Printed pp. 10–14 describe mode selection, itemised strategy prices,
    production, collection and placement. Pp. 16–17 cover radar and
    relay ownership. Pp. 20–23 identify infantry costs, orders and Abgrund.
- Secondary sources:
  - **S1** [European retail booklet](https://www.sega.jp/mdmini2/en/assets/manual/pdf/EU_Herzog-Zwei.pdf).
    Printed pp. 38–42 corroborate the order/ready/collection chain.
    Pp. 46–48 and 56–60 corroborate ownership, infantry and command
    priorities. The production button printed on p. 40 is not used for
    the Japanese controls.
  - **S2** [Heartscar Gaming, Abgrund A recording](https://www.youtube.com/watch?v=7bd-7FCyfCg&t=65s).
    At 0:06–0:08 the map selector identifies the setup. At 0:35 and
    1:05–1:07, the same infantry type can carry differently priced
    orders. At 1:27 the ready panel identifies infantry with AT-101.
    The jet approaches at 1:29–1:31 and an infantry figure appears on
    land near both jet and relay at 1:32. This recording does not identify
    the cartridge region or isolate all entries at that relay.
  - **S3** [CTVector's retail-game guide](https://gamefaqs.gamespot.com/genesis/473001-herzog-zwei/faqs/35412),
    corroborates order choices and the transfer of control at a relay.
- Claim IDs: HZ-001–HZ-006.

## Mechanical decomposition

### Action Genes

- `ACT-008`: fly the aircraft by local steering and choose the infantry's
  release position near the target relay.
- `ACT-380`: collect one ready infantry unit at a friendly location
  and release it onto eligible ground using the aircraft.
- `ACT-1118`: select an infantry unit and a separately priced action
  order in the strategy window. Commit the pair as one production
  purchase.
- Claim IDs: HZ-002–HZ-006.

### System Behaviour Genes

- `SYS-551`: the paid production order advances to a ready-to-collect
  state at a friendly location. Readiness comes before pickup.
- `SYS-2410`: after release, the unit executes its programmed priority.
  The deployment position determines which capturable relay is closest
  when the base-seeking part of the order applies.
- `SYS-2411`: count infantry entries at the same relay. Ownership
  changes when the side has sent four inside.
- Claim IDs: HZ-003–HZ-006.

### Constraint Genes

- `CON-417`: the production transaction needs enough funds for the unit
  and a compatible selected order. Ready stock enables collection.
- Claim IDs: HZ-002, HZ-003.

### Information Genes

- `INF-117`: inspect the unit price, order price, combined total and
  current funds before a purchase. The ready unit is shown separately.
- Claim IDs: HZ-002, HZ-003, HZ-006.

### Time Genes

- `TIM-003`: the aircraft accepts steering during the live battle.
  Once released, the soldier can progress on its order while the
  aircraft flies away. There is no turn-end action to advance it.
- Claim IDs: HZ-003, HZ-004, HZ-006.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Red headquarters is friendly and a neutral relay can be targeted | Use C and the direction buttons to pick INFANTRY and AT-101 | Inspect the 500 G unit, 1,500 G order and 2,000 G combined price | HZ-002 |
| Funds cover the combined price | Press A in the Japanese strategy window. Return to the map using C | The purchase spends the total. Production advances to a ready state | HZ-002, HZ-003 |
| Infantry is ready at a friendly base | Hover in jet form at the centre and press A | The aircraft takes one infantry unit as cargo | HZ-003 |
| Infantry is in flight; the relay is the nearest capturable target from available land | Steer over to the open ground and press A | Infantry starts the ground leg according to AT-101 | HZ-003, HZ-004, HZ-006 |
| The same neutral relay has received fewer than three friendly entrants | Repeat the purchase, loading and release as necessary and allow entry | Entries accumulate and the relay remains neutral through three | HZ-005 |
| Three friendly entrants at that same relay | Let the fourth infantry unit enter | The relay turns to the friendly side; the radar can confirm the acquired position | HZ-005 |

## Strategic and experiential structure

A landing site matters twice. It must accept the cargo and it places
the autonomous soldier relative to eligible targets. Buying another
unit with the same movement cannot replace the need to pay for a
compatible order. A landed soldier advances ownership only by
getting inside the target relay.

## Replay and variation

Read the neutral radar marker and fly a short route to its nearby
solid ground. Repeat while keeping the selected relay uncontested. The
documented four-entry route with AT-101 costs 8,000 G in purchases
before any other costs or income; the footage buys other items, so
its balance is not the budget of this reconstruction. AT-101H costs
300 G more per soldier and prioritises the nearest eligible base over
combat. BDF-1SD is a cheaper stationary order and will not carry out
the walk from an adjacent landing site. These two orders are
manual-derived contrasts, not observed alternate completions.

## Adjacent systems and history

Captured relays can supply energy, ammunition and repairs and provide
a location for collecting new units. This unit stops before using
those services. Destroying the opposing headquarters settles the
larger match. The player-controlled ground form is separate from the
purchased infantry used to take a relay.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-380, ACT-1118 | Steer, collect and unload, buy an infantry and order pair |
| System Behaviour | SYS-551, SYS-2410, SYS-2411 | Produce to readiness, apply the order after release, transfer relay ownership after entries |
| Constraint | CON-417 | Funds and compatible options gate the purchase |
| Information | INF-117 | Read funds and itemised prices before committing |
| Time | TIM-003 | Make flight decisions while the battle resolves |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `962` (`GAME-0001`–`GAME-0962`).
- Exact genome matches: none.
- Tied near matches: `GAME-0307` — Slime Rancher (`3 / 18 = 0.166667`); `GAME-0391` — Uncharted 2: Among Thieves (`2 / 12 = 0.166667`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Slime Rancher (GAME-0307)](../s-z/slime-rancher.md) | ACT-008, INF-117, TIM-003 | Both steer a body in real time and expose prices. Slime Rancher brings back slimes and feeds them to earn from plorts. Herzog Zwei pays for behaviour before airlifting a soldier into an autonomous ground approach. | Near, `0.166667`. |
| [Uncharted 2: Among Thieves (GAME-0391)](../s-z/uncharted-2-among-thieves.md) | ACT-008, TIM-003 | Both expose live route choices. Drake moves from handhold to handhold before support falls. The aircraft transports an independently acting unit to ground from which it can reach a base. | Near, `0.166667`. |

## Taxonomy impact

- Three new genes and six reuses. See [Taxonomy Change 699](../../../research/taxonomy-changes/TAXONOMY_CHANGE_699.md).
- The paid action-order pair, the resulting deployment priority and
  the relay's infantry-entry threshold describe separate transitions.
- No combination is supported by a complete proper subset of this
  genome. No registry combination or family definition changes.

## Negative results

- Producing four infantry or releasing one immediately outside the
  target is insufficient. Entries must reach the same relay.
- Unloading alone does not initiate a walk if the assigned order is
  stationary. Terrain and enemy encounters may prevent arrivals.
- This route does not establish a region-specific timer, mixed-side
  occupation counting, or the transport's maximum operational range.

## Delta summary

Choose both a soldier and what it will do after landing. Make the
air leg directly, then let the soldier take the ground leg. Four
eligible infantry arrivals at the same place transfer the relay.

## New facts

- [Confirmed | Corroborated | High] The unit and command are separately
  priced components of the production purchase (HZ-002).
- [Confirmed | Corroborated | High] The assigned order distinguishes
  enemy-first and base-first choices (HZ-004).
- [Confirmed | Corroborated | High] Relay capture requires entry by
  four infantry from the claiming side (HZ-005).

## New genes

- [Observation | Corroborated | High] `ACT-1118`, buy a unit with a
  separately priced behaviour order.
- [Observation | Corroborated | High] `SYS-2410`, follow assigned
  capture and engagement priorities after deployment.
- [Observation | Corroborated | High] `SYS-2411`, change relay
  ownership after enough infantry enter.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_699`
  adds three scoped genes and records six reuses.

## New questions

- How does the original game resolve a tie between equally near relays?
- How does opposing infantry affect entries already registered at a relay?
