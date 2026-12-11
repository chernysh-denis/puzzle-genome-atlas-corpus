---
game_id: GAME-0929
slug: evo-search-for-eden
game_title: "E.V.O.: Search for Eden"
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1086
    - ACT-1087
  system:
    - SYS-215
    - SYS-2356
    - SYS-2357
  constraint: []
  information:
    - INF-119
  objective: []
  time:
    - TIM-003
---

# Game: E.V.O.: Search for Eden — The first jaw evolution

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Bite jellyfish and separately swallow their food in the Ocean of Origin.
Spend the evolution points on a stronger jaw, then use that jaw against
another jellyfish in the same water.

## Analysis scope

- Version / ruleset: original English North American Super NES cartridge
  SNS-46-USA, commercial 1993 Enix America release.
- Structured analysis target: `PLAT-SUPER-NINTENDO`. Chapter 1, the Ocean of
  Origin. Use ordinary inputs with the starting fish and no codes.
- Entry and exit: select the Ocean of Origin from the initial map and take
  control of the original fish. End after the first ordinary jellyfish
  defeated and eaten after applying Kuraselache's Jaws, while still in
  the same stage.
- Primary decision loop: position and bite the jellyfish within reach.
  Swallow its remaining food to earn Evolution Points and recover HP.
  Backtrack for more prey as needed. Open Evolution with Select, choose
  Jaws and spend 200 Evolution Points on Kuraselache's Jaws. Swim to another
  jellyfish and apply the stronger bite before claiming its food.
- Included: first jellyfish guidance, swimming, bite reach and contact
  risk, defeat and food as distinct states, the two resource displays,
  the cost and replacement of one body part, recovery from evolution
  and the resulting bite.
- Excluded: other body purchases, crystals and alternate forms, leaving
  for Cave of Guidance, chapter transfers, saved forms, arbitrary
  grinding times, exact respawn triggers, zero-HP retry penalties and
  the Japanese release or PC-98 predecessor.
- Potential scoped modules: compare repeated replacements and the
  recovery benefit, or study when the later lure changes prey approach.
- Direct-play status: no independent cartridge or emulator session.
  The original North American manual and independent SNES guides
  establish the route and inputs. Per-frame timing and collision
  geometry were not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| EVO-001 | The commercial North American target is SNS-46-USA. The playable opener in this build starts with one fish in Ocean of Origin. | Confirmed | Corroborated | High | P1, P2, S1–S3, W1 index at 2:50 |
| EVO-002 | The directional pad swims. Y attacks at the jaws and can also eat. X is an explicit swallowing input. Ordinary jellyfish take two landed bites with the original jaws. Contact can damage the fish. | Confirmed | Corroborated | High | P1 pp. 3–4, S1–S4 |
| EVO-003 | A defeated jellyfish leaves a piece of food. Swallowing it adds 10 Evolution Points and can restore up to 2 HP. Published first-stage routes report revisiting the water for more jellyfish. The defeat itself is separate from taking the resource. | Confirmed | Corroborated | High | P1 pp. 3–4, S2–S4, S5 creature table |
| EVO-004 | Select opens the in-stage command menu. Evolution then Jaws presents the priced part. Spending 200 Evolution Points replaces the current jaws with Kuraselache's Jaws in the same stage and recovers missing HP. An unaffordable choice cannot apply the part. | Confirmed | Corroborated | High | P1 pp. 5–6, S1 menu and stat table, S4, S5 evolution chart |
| EVO-005 | Published stats give the untouched fish 1 bite power, the new jaws a +2 change and the ordinary jellyfish 2 HP. Together with the guide's triple-strength description and one-bite result on the adjacent 3-HP sea worm, that supports one landed bite against the next ordinary jellyfish. | Hypothesis | Corroborated | Medium | S1 fish table, S4 early route, S5 creature table, P1 p. 5 |

## Basic data

- Release / origin: Almanic, Enix America, 1993 North American Super NES
  cartridge SNS-46-USA. The Japanese product record is linked separately.
- Mechanical family: `FAM-003`, state transformation. A local payment
  changes one slot of the same playable body and its immediate capabilities.
- Primary and product sources:
  - **P1** [Enix America instruction booklet](https://device.report/m/65c6c0c4414266e310c8251e544124b99bbde396248eb65f67d72c20f5178a4d),
    printed pp. 3–6 for inputs, defeat-to-food, current and maximum HP,
    Evolution Points, part choice, recovery and bite capability.
  - **P2** [North American cartridge and packaging record](https://chromagi.com/collection/nintendo/sfc-snes/sns-46-usa/),
    cartridge edition, region, roles and 1993 date. The
    [publisher catalogue](https://www.jp.square-enix.com/game/detail/46oku/)
    identifies the Japanese edition, separate from this analysis target.
- Secondary sources:
  - **S1** [MrTuvai's SNES walkthrough and stat table](https://gamefaqs.gamespot.com/snes/588313-evo-search-for-eden/faqs/17062),
    the menus, refusal when unaffordable, initial ocean, early 200-point
    upgrade and fish bite statistics.
  - **S2** [Snow Dragon's SNES route](https://gamefaqs.gamespot.com/snes/588313-evo-search-for-eden/faqs/25808),
    the initial two bites, jellyfish food values and revisiting the same
    water for prey.
  - **S3** [Jet2x5's SNES route](https://gamefaqs.gamespot.com/snes/588313-evo-search-for-eden/faqs/42754),
    the two actions with jellyfish, contact damage and repeat acquisition
    in Ocean of Origin.
  - **S4** [RPGClassics first-stage route](https://shrines.rpgclassics.com/snes/evo/walkthrough.shtml),
    the 200-point jaw upgrade before leaving the first stage, the increase
    in bite power and the early sea-worm comparison.
  - **S5** RPGClassics [evolution chart](https://shrines.rpgclassics.com/snes/evo/evolutionchart.shtml)
    and [creature table](https://shrines.rpgclassics.com/snes/evo/enemies2.shtml),
    the price and the ordinary jellyfish's 2 HP, 10 Evolution Points and
    2 HP recovery.
  - **W1** [NTSC Super NES longplay index](https://www.youtube.com/watch?v=riiSveZgOEY&t=170s),
    the chapter boundary at 2:50. The index and attribution identify the
    scene and platform, without authenticating a specific recording binary.
- Claim IDs: EVO-001–EVO-005.

## Mechanical decomposition

### Action Genes

- `ACT-008`: swim directly in two axes to face prey and reach food, or
  backtrack within the same field.
- `ACT-1086`: face reachable living prey and use the current jaws for a
  locally aimed bite. Use the same action after the change of jaws.
- `ACT-1087`: explicitly swallow the separate piece of food in reach.
  The sampled input is X. Y can also eat in the appropriate context.
- Claim IDs: EVO-002–EVO-003, EVO-005.

### System Behaviour Genes

- `SYS-215`: distance, facing, live movement, hostile contact and landed
  bites determine the result of the local exchange.
- `SYS-2356`: a defeated jellyfish leaves food. The declared Evolution
  Points and healing are applied on swallowing the food.
- `SYS-2357`: an affordable menu selection spends the displayed price,
  changes the current jaw choice, recovers health and applies the new
  bite capability when ordinary play resumes.
- Claim IDs: EVO-002–EVO-005.

### Constraint Genes

- No separate gene admitted. Reach and the budget check are part of the
  bite, food and evolution transitions, respectively.
- Claim IDs: EVO-002–EVO-004.

### Information Genes

- `INF-119`: read current HP and Evolution Points in the action scene,
  the available choices and prices in Evolution, and personal stats
  under Capabilities.
- Claim IDs: EVO-003–EVO-005.

### Objective Genes

- No independent objective admitted. The upgrade and its first use
  define the evidence boundary. The stage does not require that purchase.
- Claim IDs: EVO-004–EVO-005.

### Time Genes

- `TIM-003`: reachable positions and contact risks change in live
  swimming. The command menu is a distinct decision surface.
- Claim IDs: EVO-002, EVO-004.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| New fish map marker is on the first available stage | Press B to enter Ocean of Origin, then swim toward the first ordinary jellyfish | The starting body is controllable and the opening jellyfish guidance becomes available | EVO-001–EVO-002 |
| An ordinary jellyfish remains within reachable bite distance | Land two bites using the original jaws | The jellyfish disappears as live prey and leaves a piece of food | EVO-002–EVO-003 |
| The food remains in front of the mouth | Swallow with X | The food disappears and the player gains 10 Evolution Points and up to 2 HP | EVO-003 |
| Fewer than 200 Evolution Points are held | Try the 200-point jaw choice in Evolution | The unaffordable part does not apply. Keep the existing jaws and return to gathering food | EVO-004 |
| At least 200 Evolution Points are held | Choose Select → Evolution → Jaws → Kuraselache's Jaws | Pay 200 points, change the jaw and recover health within the same stage | EVO-004 |
| The stronger jaws are active and a fresh ordinary jellyfish is in reach | Land a bite, then swallow the dropped food | The reported damage and prey HP predict one successful bite for the defeat. Food acquisition is still separate | EVO-003, EVO-005 |

## Strategic and experiential structure

Food is useful twice: it repairs damage and funds a deliberate body
change. The same attack becomes more effective after replacing one
part. A player therefore decides whether to continue the original
route or remain in the first stage for enough food to change the next
encounter. Menu selection preserves the field and the other body parts.

## Replay and variation

Use the North American cartridge rules, the original fish and no
shortcuts. Verify the initial bite count, then swallow the food and
read the point increase separately. Try the purchase below cost.
Revisit the shallows for ordinary prey, avoiding the right-hand stage
exit. At 200 points choose the stronger jaws, then repeat the bite
against fresh prey at comparable reach. Compare landed hits rather
than total button presses. The prediction fails if an otherwise untouched
ordinary jellyfish needs a second landed bite with the upgraded jaw.
The twenty pieces needed from a zero-point start follow from the 10-point
value, without guaranteeing a number of visits or the replenishment period.

## Adjacent systems and history

The later yellow crystal explains the parts but is outside the first
in-stage purchase. Later body slots, temporary crystal forms, reused
recorded forms and chapter-boundary changes extend the transformation
system beyond this one controlled comparison.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-1086, ACT-1087 | Position the fish, bite living prey and explicitly swallow food |
| System Behaviour | SYS-215, SYS-2356, SYS-2357 | Resolve the live exchange, credit resources from food and apply a priced part change |
| Constraint | — | The sampled reach and affordability conditions belong to the coupled rules |
| Information | INF-119 | Read the resource and capability values |
| Objective | — | End the evidence window after using the new body part |
| Time | TIM-003 | Move and act while the underwater field advances |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `928` (`GAME-0001`–`GAME-0928`).
- Exact genome matches: none.
- Tied near matches: `GAME-0550` — Ghost of Yōtei (`4 / 13 = 0.307692`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Ghost of Yōtei (GAME-0550)](../g-l/ghost-of-yotei.md) | ACT-008, INF-119, SYS-215, TIM-003 | Both expose player resources and let movement and attacks resolve against live threats. The Snake duel uses a held block and light sword cuts through a bounded fight. E.V.O. earns its purchase from separately swallowed food and changes the same bite command through a new jaw while the stage stays open. | Near, `0.307692`. |

## Taxonomy impact

- Add `ACT-1086`, `ACT-1087`, `SYS-2356` and `SYS-2357`. See
  [Taxonomy Change 666](../../../research/taxonomy-changes/TAXONOMY_CHANGE_666.md).
- Reuse four active genes. Existing signatures and combinations remain intact.

## Negative results

- `ACT-161` addresses a hostile using an equipped weapon or tool. The
  bite here is generated by the controlled creature's current anatomy.
- `ACT-165` consumes carried food or food from a fixture. In this route
  the loose food stays in world space until the direct mouth interaction.
- `SYS-1014` uses mouth contact to credit food and growth. An explicit
  swallow is required here, and Evolution Points fund a separate choice.
- `SYS-1017` applies the authored layout of a saved body editor. Here an
  in-stage menu replaces a part in a fixed category at a stated cost.
- `CON-956` requires the target to be depleted before attaching a bite.
  E.V.O. bites live prey to defeat it, then swallows the loose result.
- No verified combination is a proper subset of the signature.

## Delta summary

A landed bite changes a live enemy into an available food object.
Swallowing it credits a bank that can buy a new jaw. The new jaw affects
the next attack while the same field remains active.

## New facts

- [Confirmed | Corroborated | High] In-stage evolution spends Evolution
  Points on a selected part. In the first stage, a stronger jaw can be
  obtained without first visiting the cave that teaches evolution (EVO-003–EVO-004).

## New genes

- [Observation | Corroborated | High] Separate the bite, swallowing,
  credit for eaten prey and application of a priced body part.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_666` specifies the
  action and system boundaries with adjacent feeding and body-editing rules.

## New questions

- How does physical distance affect the set of eligible bite points?
- Which movement boundaries restore a defeated jellyfish in the first stage?

## Next recommended game

- [Hypothesis | Limited | Medium] Bits & Bops, full 2025 Windows release.
- Optimisation criterion: continue the approved platform and genre rotation.
- Expected information gain: trace a single scored rhythm minigame from its
  auditory cue to the judged input.
- Backlog impact: continue Selection 087 at its sixth game.

## Why this game

- [Hypothesis | Limited | Medium] The first ocean makes a causal comparison
  possible within one body and one stage. Feeding funds an intentional
  replacement whose effect can be isolated on repeated ordinary prey.
