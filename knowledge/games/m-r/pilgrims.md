---
game_id: GAME-0897
slug: pilgrims
game_title: Pilgrims
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-089
    - ACT-890
    - ACT-1057
  system:
    - SYS-2306
  constraint:
    - CON-076
  information:
    - INF-772
  objective:
    - OBJ-437
  time: []
---

# Game: Pilgrims — reclaim Granny’s cottage

Use the canonical [vocabulary, genome signature and comparison
rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary). Parameters describe
gene instances.

## Analysis scope

- Version / ruleset: the full commercial iPhone App Store edition from
  Amanita Design, standalone from April 17, 2024, App Store ID `1636850850`.
  The storefront lists version 1.1.5. The paid full-game unlock is assumed.
- Structured analysis target: `PLAT-IOS`, touch controls on iPhone.
- Primary decision loop: select a traveller and then an item for the
  current cottage scene. Distract the witch so she releases the broom,
  then recover the broom separately. Stage Granny, use the broom and
  follow its reaction with the pot of water to recover her home.
- Entry and exit: begin outside the occupied cottage with Granny recruited,
  a mushroom and a pot of water already available and the witch still
  holding the broom. End when the witch is displaced and Granny takes
  up residence, before any further interaction with the bird or inside
  the reclaimed cottage.
- Included: scene protagonist selection, hand of acquired item cards,
  pictured account of the occupied house, the mushroom distraction,
  separate broom pickup, Granny’s confrontation and the water response.
  The Devil’s rope is an alternative at the same broom acquisition boundary.
- Excluded: recruiting travellers, collecting the initial ingredients,
  cooking other mixtures, routes across the map, other character quests,
  trophy collection as an objective and the later bird hand-in.
- Direct-play status: no independent session on the 2024 paid iPhone
  build. The App Store and mobile launch material identify the target.
  The cottage was cross-checked with release-period mobile reporting,
  an older recorded iOS build and separately recorded full-game routes.
  Exact device, build and entitlement are unverified for the full-game
  cottage captures. The published standalone mobile opening recording
  ends at the purchase prompt before the cottage sequence.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| PLG-001 | Amanita’s independent April 2024 iPhone App Store release offers the complete game through its full-game unlock. The promotional material and mobile coverage show travellers and tools as separate selected cards. | Confirmed | Corroborated | High | P1–P3, W1 00:05–00:26, S1 |
| PLG-002 | At a cottage visit, choose a party-member card to place that character in the scene. Unspent items remain in the shared tray when the player changes characters. Granny’s pictorial exchange depicts her connection to the occupied house rather than revealing the item sequence. | Observation | Corroborated | High | W2 14:34–15:08, W3 13:51–15:04, S1–S3 |
| PLG-003 | When Granny presents a mushroom, the witch takes it inside to cook, leaving the broom on the ground. Pick it up as its own action. An alternative witnessed approach uses the Devil and the rope to make the holder drop the same broom. The first route and the final confrontation need not use the same traveller. | Observation | Corroborated | High | W3 14:09–14:33 and 01:07:26–01:07:48, S2–S4 |
| PLG-004 | Play the recovered broom with Granny active. The witch reacts and her eyes flare. A subsequent water item resolves the reaction, displacing the witch and allowing Granny to take up residence. The broom transfer by itself does not settle the quest. | Observation | Corroborated | High | W3 14:36–15:30, S2–S4 |
| PLG-005 | The standalone mobile opening shows the same card interaction vocabulary before an explicit offer to buy the game; this recording does not document the later cottage states. | Observation | Direct | High | P1, W4 09:46–10:30 |

## Basic data

- Developer and publisher: Amanita Design.
- Analysis target: `PLAT-IOS`. Full licensed iPhone App Store edition.
  The PC release and the original Apple Arcade edition are separate
  distribution targets.
- Mechanical family: `FAM-013`, inventory and fixture dependencies.
  The inhabitant and the state of the recovered tool govern which
  authored actions become useful.
- Primary sources checked December 7, 2026:
  - **P1:** [Pilgrims on the iPhone App Store](https://apps.apple.com/us/app/pilgrims/id1636850850).
    Identifies the standalone listing, full-game purchase, iPhone
    support, history from version 1.1.0 and the character/item play.
  - **P2:** [Amanita Design’s official game page](https://amanita-design.net/games/pilgrims.html).
    Provides the creator’s release links and outlines the different
    characters, items and available solutions.
  - **P3:** [Amanita Design’s Ukrainian App Store listing](https://apps.apple.com/ua/developer/amanita-design-s-r-o/id423984213?l=uk).
    Supplies the Ukrainian title and the names Tramp, Granny, Bandit
    and Devil for the two-locale presentation.
- Main witnesses:
  - **W1:** [Amanita Design’s April 2024 mobile launch trailer](https://www.youtube.com/watch?v=GHu4vqiXtKQ).
    Shows separate portrait and item cards, the regional map, handoffs
    and scene reactions. The trailer jointly promotes the standalone
    App Store and Android releases.
  - **W2:** [rrvirus’s recorded commercial Apple Arcade edition](https://www.youtube.com/watch?v=toA4lsUS97c&t=878s).
    Around 14:39 Granny is active outside the cottage. Around 14:44–14:57
    the illustrated conversation identifies the occupied house. The
    Witch and Granny remain on opposite sides of the threshold. This
    corroborates the local setup and touch interface, and predates the
    standalone distribution. The exact capture hardware is unspecified.
  - **W3:** [Herbal Jokers Night Program’s full-game achievement routes](https://www.youtube.com/watch?v=RS3DqL80HDU&t=835s).
    In the first visit, select the Devil with the witch present and
    play the rope. The broom is released near the cottage entrance.
    Change to Granny, play the broom and see the glow at about 15:12.
    The water card is followed by the witch leaving and Granny
    entering the cottage around 15:19–15:25. In a later separate
    [mushroom route](https://www.youtube.com/watch?v=RS3DqL80HDU&t=4047s),
    Granny presents the raw mushroom, the witch moves inside and the
    broom becomes a distinct pickup near 01:07:42. Its icon subsequently
    appears in the tray. The recording uses a landscape layout, and
    the full game’s capture platform is not identified by the uploader.
  - **W4:** [MobileGameplaysTV’s standalone mobile opening](https://www.youtube.com/watch?v=v3O9Y5tD2us&t=586s).
    The tray and scene response are visible before the paywall. The
    uploader lists both mobile storefronts without identifying its
    capture device. The footage supplies no unrecorded paid-route claim.
- Corroborating sources:
  - **S1:** [Jack Brassell’s April 2024 Pocket Gamer review of the mobile release](https://www.pocketgamer.com/pilgrims/review/).
    Describes choosing a character and then an item from cards, picture
    bubbles in place of verbal directions and the cottage broom
    distraction. It does not specify exact capture hardware.
  - **S2:** [Kim Snaith’s full-game cottage walkthrough](https://www.gamespew.com/2025/07/pilgrims-walkthrough/).
    Traces Granny’s mushroom offer, separate broom capture, the
    broom reaction and the pot of water through the restored house.
  - **S3:** [The Walkthrough King’s commercial full-game guide](https://www.walkthroughking.com/text/pilgrims.aspx).
    Describes the broom choice, including the mushroom and rope, and the
    shared finale. Lists a later visit for the flower separately.
  - **S4:** [AppUnwrapper’s earlier Apple Arcade guide](https://www.appunwrapper.com/2019/10/05/pilgrims-walkthrough-guide/).
    Independently documents the alternate broom acquisitions and
    separates the broom strike from extinguishing the witch’s flare.
- Claim IDs: PLG-001–PLG-005.

## Mechanical decomposition

### Action Genes

- ACT-089: once the witch releases the broom, tap it as a reachable
  scene object and add the broom’s icon to the inventory (PLG-003).
- ACT-890: release an acquired item card into the current scene.
  Granny performs the authored broom or pot action for the
  encounter. The player commits the item, not the path of the
  character or the aim of the water (PLG-002, PLG-004).
- ACT-1057: select a recruited character by placing their portrait
  card in the local scene. In the rope alternative, change the
  current character from the Devil to Granny before using the
  recovered broom (PLG-001–PLG-004).

### System Behaviour Genes

- SYS-2306: an accepted occupation-specific distraction leaves the
  holder’s current tool as a separate pickup. The mushroom leads
  the witch indoors to cook. The Devil’s rope uses a different
  reaction to produce the same recoverable broom (PLG-003).

### Constraint Genes

- CON-076: character choice changes which authored use advances a
  scene. The Devil and rope give one tool acquisition route.
  Select Granny for the story confrontation at her cottage, with the
  broom and water carried as shared items (PLG-002–PLG-004).

### Information Genes

- INF-772: an encounter’s picture bubble identifies the local
  relationship or unresolved situation. The illustrated account
  shows Granny’s history with the house, without naming the required
  item sequence. The separate flare then identifies the condition
  the water acts on (PLG-002, PLG-004).

### Objective Genes

- OBJ-437: resolve the occupant confrontation for the companion who
  belongs at the location. Granny enters her reclaimed cottage after
  the water action. The broom pickup is a prerequisite, and the
  later optional flower or other travellers’ quests are separate
  (PLG-003, PLG-004).

### Time Genes

None isolated in this scope. The traces establish ordering and an
observed reaction state, with no measured action deadline.

## Reproducible transitions

| Before | Action | Resolved state | Evidence |
| --- | --- | --- | --- |
| The witch holds the broom and Granny is in the party | Select Granny and present a mushroom from the item tray | The witch takes it through the doorway and leaves the broom as a loose scene item | PLG-002, PLG-003 |
| The witch still holds the broom on another playthrough | Select the Devil and use the rope | The different reaction also exposes the held broom | PLG-003 |
| The broom lies in the scene | Tap the broom as a separate pickup | There is now a broom card available for a later action | PLG-003 |
| Granny is active, the witch is present and the broom is available | Play the broom card | The witch’s eyes flare and the confrontation can be followed by a new item use | PLG-004 |
| The eyes flare and the pot contains water | Play the pot card with Granny still active | The witch is driven away, and Granny enters the cottage | PLG-004 |

## Strategic and experiential structure

The first choice is about the holder’s behaviour. The witch can
abandon her broom in response to an offer or a different traveller’s
action. Picking up the broom creates a tool for the next choice,
which depends on staging Granny and following the new reaction.
The authored gestures and pictures let the player reason about this
sequence without a verbal list of required items.

## Replay and variation

The mushroom and rope routes change the reaction that introduces
the broom. Both leave it as an object to claim before the later
confrontation. The chosen route follows the evidence for Granny
and the mushroom without claiming a complete item response table.
The water must be available to use. The evidence does not establish
a temperature requirement or measurable expiry for the flare.

## Adjacent systems and history

[The Drifter](../s-z/the-drifter.md) also makes an interrupted holder
release a useful tool that has to be taken separately. Its tarp
interaction is tied to covering the holder. Pilgrims permits distinct
local reactions resolved by the selected character and item.
[Machinarium](../m-r/machinarium.md) uses drawn bubbles for exact
requested-item clues. Here the house scene gives relationship and
objective context while leaving the actionable items to be inferred.

## Normalised genome

- Action: ACT-089, ACT-890, ACT-1057.
- System Behaviour: SYS-2306.
- Constraint: CON-076.
- Information: INF-772.
- Objective: OBJ-437.
- Time: none.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `896` (`GAME-0001`–`GAME-0896`).
- Exact genome matches: none.
- Tied near matches: `GAME-0756` — Flashback (`1 / 12 = 0.083333`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Flashback (GAME-0756)](../a-f/flashback.md) | ACT-089 | Both require taking a visible item into inventory. Flashback’s pickup opens a recorded briefing on an authored traversal route. Pilgrims first makes the held broom available through a character and item choice, then uses it to resolve a separate local confrontation. | Near, `0.083333`. |

## Taxonomy impact

Three genes reused and four added. Character staging and item play
are separate actions. Convergent distractions produce the same scene
pickup. A picture can identify a companion’s local concern without
giving an exact item request. The objective is the companion’s
restored occupancy, beyond possession of the recovered tool.

## Negative results

- A character card sets the scene’s actor. It does not steer the actor
  through the animation or equip the character with a different tool set.
- The usable broom does not enter inventory when the witch first leaves it.
- The evidence does not establish an exhaustive table of rejected items
  or unobserved actor and item combinations.
- The flare is a prompt from the current reaction. The evidence cannot fix
  its exact duration or prove whether the water has a hidden heat condition.
- The original Apple Arcade capture alone does not establish standalone
  entitlement behaviour or exact parity across builds.
- The cottage settlement is a local narrative outcome, separate from
  the bird’s completed collection and the game’s final crossing.

## Delta summary

Choose who enters the scene, make the witch give up her broom
temporarily, then use that tool and water with Granny to recover
the cottage.

## New facts

The character and item actions are separate. Different distractions
expose the same broom without awarding it automatically. The
recovered broom starts a second response rather than resolving
Granny’s story on pickup.

## New genes

- ACT-1057 — Stage the current actor with a recruited portrait card.
- SYS-2306 — Resolve distinct distractions into the same relinquished tool.
- INF-772 — Depict a local character concern through a pictorial exchange.
- OBJ-437 — Restore a companion to their occupied home through its resolved encounter.

## New combinations

None. The corpus scan found no supported proper subset.

## Taxonomy changes

[Taxonomy Change 635](../../../research/taxonomy-changes/TAXONOMY_CHANGE_635.md)
records the added boundaries.

## Follow-up

Compare the legal broom acquisition routes on the same purchased
iPhone installation and check whether heated and unheated water
resolve the last reaction identically.

## Next recommended game

`GAME-0898` — Panzer Dragoon Orta, original North American commercial Xbox disc.
