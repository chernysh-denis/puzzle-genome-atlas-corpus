---
game_id: GAME-0881
slug: the-last-clockwinder
game_title: "The Last Clockwinder"
analysis_status: reviewed
reviewed: 2026-12-05
combination_ids: []
gene_ids:
  action:
    - ACT-787
    - ACT-1048
  system:
    - SYS-2283
    - SYS-2284
  constraint: []
  information: []
  objective:
    - OBJ-428
  time: []
---

# Game: The Last Clockwinder — recorded harvesting in Blusher Garden

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Record a reach and release once. A gardener repeats those inputs on
new fruit in the same room. Loading the receiver and extracting juice
are separate steps toward paying for another room.

## Analysis scope

- Version / ruleset: English commercial controller release on Meta
  Quest 2, launched June 2, 2022. Pontoco is the developer, with Cyan
  Ventures and Robot Teddy named as publishing partners. Analysis
  target: `PLAT-META-QUEST`. The exact build in the Quest 2 capture
  is not disclosed. The later corroborating video does not establish
  the headset or build.
- Packet: single-player Blusher Garden, from a mature Blusher and a
  recorded gardener's reach through fruit release, receipt, lever
  operation and the first payable Storage Locker destination. The
  recording tutorial establishes the input before the packet.
- Primary decision loop: position yourself near the renewable source.
  Start a bounded recording, grip a ready fruit, and release it into
  the receiver or toward a waiting catcher. See what the gardener
  actually picks up when it repeats. Operate the receiver with its
  lever. Supply the locker key to the globe selector and spend juice
  to call the room up.
- Success: the replay changes live fruit placement and supplies a
  harvestable receiver. Juice pays the keyed storage destination,
  and the recording proceeds into Storage Locker.
- Included: recorded controller gesture, new live fruit in reach,
  repeat execution, hopper count, local harvest lever, separate
  spendable juice and the adjacent keyed access purchase.
- Excluded: exact physics, growth and lever timing, maximum clone
  count, achievement rates and clone targets, other fruit recipes,
  the separate balcony toll, seed pouch behaviour inside Storage
  Locker, later controller-free hand tracking and other platforms.
- Direct-play status: no personal Meta Quest 2 session. The product
  and replay mechanism use developer evidence and firsthand Quest 2
  reviews. Selected frames from two recordings were inspected in
  the background without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| CLK-001 | Pontoco released the title on Meta Quest 2 and SteamVR on June 2, 2022. The analysis uses the Quest 2 controller rules and English presentation. | Confirmed | Corroborated | High | P1 factsheet, P2 product, W1 platform label, headset and controllers. |
| CLK-002 | A prospective recording captures a finite segment of live controller input to establish an automaton; the Quest 2 review describes selectable lengths of one, two or four cycles. The repeat then runs without mirroring the player's current hands. | Observation | Corroborated | High | P1 gloves description, P3 input buffers, R2 handling, W1 about 14:10–15:03. |
| CLK-003 | The gardener repeats hand input against current world objects. In Blusher Garden it grasps a live Blusher and releases it toward the receiver repeatedly, including while the player looks away from the stem. The recording does not duplicate a fruit or its previous credit. | Observation | Corroborated | High | P3 simulated controllers; R1 firsthand chain; W2 about 11:23–11:55 and 12:05–12:59. |
| CLK-004 | The receiver has its own local fruit count. Operating its separate lever harvests loaded fruit into usable juice. Fruit shown above the receiver and the juice stock used for passage are different states. The sampled Quest 2 run shows 18 on the receiver before 11 with the lever displaced; the intervening batch size is not measured. | Observation | Corroborated | High | R1 firsthand account, R2 fruit processing and globe access, W1 about 18:04–18:10 and 18:19, W2 about 12:22–12:55 and 14:35–14:43. |
| CLK-005 | The Storage Locker destination needs its matching key at the globe selector and a committed Blusher payment. Both recordings show a quote of 15 on the Storage Locker node. W2 shows a subsequent 15-juice debit. A developer's June 4 Steam reply describes this destination costing 25; the same price is not assumed for all releases or builds. | Observation | Corroborated | High | P4 developer directions, R2 room-selection structure; W2 about 14:37–14:44 through arrival, W1 about 18:30 and 19:38–19:56. |

## Basic data

- P1: [Pontoco factsheet and game overview](https://pontoco.com/the-last-clockwinder-presskit).
  Lists release date, launch platforms, publishing partners and the
  gloves-to-automaton interaction.
- P2: [Meta Quest commercial listing](https://www.meta.com/experiences/the-last-clockwinder/4837365566303714/).
  The current listing includes later input support; its current features
  are not used to infer launch control rules.
- P3: [John Austin explains controller recording and replay](https://www.gamedeveloper.com/design/interview-how-knitting-inspired-the-clone-based-gameplay-of-i-the-last-clockwinder-i-),
  September 28, 2022. The developer describes raw input buffers and a
  simulated device for each clone during playback. His
  [2023 GDC session abstract](https://gdcvault.com/play/1029318/-Stuck-in-a-Loop)
  corroborates that timing and coordinated choreography are design
  problems. No audio or talk video was used.
- P4: [Developer's Storage Locker instructions, June 4, 2022](https://steamcommunity.com/app/1755100/discussions/0/3418808280400143367/).
  The reply by the account marked as developer identifies the key,
  selector and purchase. It quotes 25 Blushers for the case discussed.
  The sample in W2 has a different quote.
- R1: [Use a Potion's firsthand Quest 2 review](https://www.useapotion.com/2022/06/the-last-clockwinder-quest-2-review/),
  June 1, 2022. Describes separately recording a fruit picker, a
  relay into the processing bin and a robot operating the harvest
  lever. The review build number is not given.
- R2: [Scott Hayden's firsthand Quest 2 review for Road to VR](https://roadtovr.com/the-last-clockwinder-review-quest-2-steam/),
  May 26, 2022. The gameplay section describes recording lengths,
  role choreography, fruit renewal, accumulated output and room
  access. Maximising production is optional in the described route.
- W1: [Game Bytes, Quest 2 launch-day recording](https://www.youtube.com/watch?v=TxCUCsz6HYQ&t=850s),
  June 2, 2022. Video-only frames show hands recording a motion around
  14:10–14:46, a new gardener handling a fruit near 15:00, and the
  receiver reading and harvest prompt near 18:04, a changed lever
  angle near 18:10 and the locker quote near 18:30 and 19:38. The player and
  controllers at the left of the capture identify the input setup.
- W2: [Lance Akiro, Blusher Garden recording](https://www.youtube.com/watch?v=CPQMyuxTzrA&t=680s),
  January 10, 2023. Video-only frames trace the repeated grip and
  release toward the receiver around 11:23–12:59. The globe displays
  the locker destination and spends 15 juice around 14:37–14:44.
  Recording attribution and rule trace are retained independently
  of the unidentified headset and build.
- Family: `FAM-008`. The player authors reusable behaviour in space
  and observes autonomous execution against an ongoing goal.

## Mechanical decomposition

### Action Genes

- `ACT-787` — With an independently tracked hand, grip one reachable
  fruit and choose where to release it. The live move can stage the
  same interaction for the replaying gardener. CLK-002–CLK-003.
- `ACT-1048` — Start capturing a bounded interval of controller
  movements and interactions. Completing the interval places the
  replay agent for that recorded input sequence. CLK-002.

### System Behaviour Genes

- `SYS-2283` — Replay one bounded input clip repeatedly through an
  independent simulated actor. Each grip and release is applied
  to the world then present. A cycle supplies fruit only if its
  hands find and move a valid target. CLK-003.
- `SYS-2284` — Let a typed receiver hold the deposited crop before
  harvest. A distinct lever operation processes the loaded fruit
  into an available resource. The local pending count and the
  currency used at the access control are separate. CLK-004.
- Resolution order: record live interaction, instantiate the repeater,
  resolve grips and throws against live objects, receive fruit, harvest
  the load, then pay for the selected destination.

### Constraint Genes

- None isolated. Reach, fruit eligibility and the matched key are
  parameters of the observed mechanisms. No general reach or
  contact-radius rule was derived.

### Information Genes

- None isolated. The hopper count, harvest prompt and globe quote
  expose different parts of the pipeline. The exact display refresh
  or hidden intermediate state was not instrumented.

### Objective Genes

- `OBJ-428` — Offer the compatible access key to the room selector
  and commit the displayed charge from already processed resources.
  Enter the unlocked destination after the payment. CLK-005.

### Time Genes

- None isolated. A finite recording length and periodic repetition
  are integral to the action and replay rules. Exact clock phases and
  tolerances remain outside the packet.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| A mature red Blusher is within tracked-hand reach | Begin capture and perform a bounded reach, grip and release | W1 records controller input in place and later shows the gardener handling a fruit by the same planter. The Quest 2 review documents one, two or four cycles as the capture choices. | CLK-002 |
| A gardener is at the stem and the receiver remains in the room | Let the recording cycle while the player changes view | W2 shows the actor taking and releasing new fruit across repeated passes. Fruit is present in the actor's grip and in flight toward the receiver. | CLK-003 |
| The receiver holds fruit with the local count showing 18 in W1 | Operate the separate red harvest lever | The prompt points to the lever. With the lever displaced, a later frame shows 11 at the receiver. The two values bracket distinct moments of ongoing production and do not establish the conversion yield of one pull. The Quest 2 account separately confirms lever processing. | CLK-004 |
| The globe can address Storage Locker and shows a price of 15 in both videos | Commit the destination after supplying its key | The W2 confirmation reports 15 juice spent, the environment changes and the recording proceeds to the locker. The P4 quote of 25 applies only to the documented case. | CLK-005 |

## Strategic and experiential structure

A movement that works once by hand can miss in a later repeat if
there is no fruit within reach at that phase. A placement beside
the planter and receiver can avoid a relay, or another recorded
agent can handle a throw or the lever. The decision has a visible
output distinct from the movement itself: grow the stock used for
the available room. An optional production rate is not the room's
currency requirement.

## Replay and variation

R1 describes a picker, relay and lever puller. The witnesses show
different positioning and rates. The evidence supports replaying
actions against the current scene. It does not establish that both
recordings used identical builds, input clips or production timing.

## Adjacent systems and history

The room selector is distinct from the separate large balcony door and
its toll. No rule for that door is inferred from the locker quote.
Current hand-tracking support does not change the controller fixture
documented for this packet.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-787`, `ACT-1048` | Tracked hand, reachable fruit, clip start and bounded interval |
| System Behaviour | `SYS-2283`, `SYS-2284` | Replaying gardener, live fruit, fixed receiver, lever and juice account |
| Constraint | None | Grip eligibility and key match remain local parameters |
| Information | None | Local hopper count and destination quote |
| Objective | `OBJ-428` | Storage Locker key, amount of Blusher juice and committed room access |
| Time | None | Recorded interval and repeat phase |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `880` (`GAME-0001`–`GAME-0880`).
- Exact genome matches: none.
- Tied near matches: `GAME-0689` — Shadow Point (`1 / 9 = 0.111111`).
- Supported combination subsets: none.
- Scan date: 2026-12-05.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0689` — Shadow Point | `ACT-787` | Both require spatial grip and release. Shadow Point's scoped piece must satisfy a projected shadow predicate to settle a puzzle. In Blusher Garden the player authors a replaying input clip, and the resulting delivery and lever operation accumulate the resource used to purchase access. | Near, `0.111111` |

## Taxonomy impact

[Taxonomy Change 620](../../../research/taxonomy-changes/TAXONOMY_CHANGE_620.md)
separates authoring a recording, simulating it against the live scene,
lever-mediated processing and purchasing a keyed room. Fruit colour,
cadence and displayed prices remain carrier parameters.

## Delta summary

A finite movement authors an autonomous source of repeated live
interactions. A separate receiver stage turns continued deliveries
into usable progression currency.

## New facts

- CLK-002–CLK-003 distinguish recorded input from the actual effect of
  each repeat.
- CLK-004 requires separate lever-mediated processing after receipt.
- CLK-005 documents access through both the keyed selector and a charge.

## New genes

- `ACT-1048`, `SYS-2283`, `SYS-2284` and `OBJ-428`.

## New combinations

- None. No verified proper subset matches the packet.

## Taxonomy changes

- Four additions and one reuse. See
  [Taxonomy Change 620](../../../research/taxonomy-changes/TAXONOMY_CHANGE_620.md).

## Negative results

- The video samples do not disclose an exact controller build,
  raw frames per recording or a universal storage price.
- No clone-count ceiling, throughput requirement or fruit respawn
  interval is inferred from a successful relay.

## Follow-up

A controlled Quest 2 session could log the hopper and juice accounts
immediately before and after a single isolated lever pull, then
measure actual alignment when the second actor receives a throw.
