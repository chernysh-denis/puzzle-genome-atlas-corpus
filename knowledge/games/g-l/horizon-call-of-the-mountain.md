---
game_id: GAME-0934
slug: horizon-call-of-the-mountain
game_title: "Horizon Call of the Mountain"
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-114
  system:
    - SYS-2362
  constraint:
    - CON-978
  information:
    - INF-258
  objective: []
  time:
    - TIM-003
---

# Game: Horizon Call of the Mountain — Brightdawn handhold transfer

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Keep one hand on a marked rock hold, secure the other hand above it
and pull down against the fixed point to move Ryas up to the ledge.

## Analysis scope

- Version / ruleset: full English PS5 base game for PlayStation VR2,
  developed by Guerrilla and Firesprite, published by Sony Interactive
  Entertainment on 22 February 2023. Use the Brightdawn story mission
  with the two tracked Sense controllers, ordinary reach and
  Disable Falling While Climbing switched off.
- Structured analysis target: `PLAT-PLAYSTATION-5`. The execution
  platform is PS5 and the headset and Sense pair are required hardware.
  Launch-window evidence does not certify an exact installed patch.
- Entry: after the opening boat ride, take the bare-hand climbing
  route in Brightdawn before reaching the barrel with the first bow.
  Observe one exposed marked rock-face stretch from the first firm
  handhold on that stretch.
- Primary decision loop: aim a free tracked hand at a reachable
  marked hold and grip with that hand's trigger. Pull that controller
  down against the fixed contact to move the body up. Maintain at
  least one effective anchor as the other hand reaches. Repeat on
  the wall's authored holds and use the higher top-out hold above
  the lip to pull onto the walking surface.
- Exit: stable walkable footing above that climb, with the last
  anchor released once footing supports the body. Stop before
  taking the bow. This is a local boundary within the mission.
- Included: separate hand position and grip inputs, a missed or late
  contact, alternating support, inverse pull motion, mark and grip
  feedback, deliberate release and the change to upper footing.
- Excluded: the boat sequence, bow acquisition and use, climbing axes,
  rope swings, jumps, accessibility changes to reach and falling,
  exact reach or motion gain, fall recovery, later chapters and trials.
- Direct-play status: no independent PlayStation VR2 session. The
  production notes and launch-period reviews establish the rules,
  and the published Brightdawn route establishes the local boundary.
  Exact tracking tolerances and the captured launch binary were not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| HC-001 | The full PS5 game shipped for PlayStation VR2 in February 2023 and uses two Sense controllers. Brightdawn's opening climb precedes the first bow on a barrel. | Confirmed | Corroborated | High | P1–P2, S1, S3 |
| HC-002 | Moving a Sense controller positions the matching hand. With a usable hold within reach, L2 or R2 supplies the intended hand's grip. Hands can act alternately. | Confirmed | Corroborated | High | S2–S4 |
| HC-003 | With a grip secured, pulling the controller downward shifts Ryas upward relative to the hold. The other hand can reach while the first remains attached. A missed grip supplies no new anchor. | Observation | Corroborated | High | S2–S5 |
| HC-004 | White marks disclose eligible parts of the rock. Visible hand attachment and, when enabled, controller feedback can confirm contact. Losing both grips while unsupported can cause a fall. With fall prevention enabled, the game can retain position between pulls. | Observation | Corroborated | High | P1, S2–S5 |
| HC-005 | The developers added holds above the edge so a player can pull onto a standing surface. Taking one of those holds is part of the climb's end, with release safe after the upper footing is reached. | Confirmed | Corroborated | High | P3, S3. The exact top-out thresholds were not disclosed. |

## Basic data

- Release / origin: original PS5 full game for PlayStation VR2,
  February 2023. English launch-period story controls, with two
  PlayStation VR2 Sense controllers.
- Mechanical family: `FAM-007`, physics and object manipulation.
  The movement is spatially coupled to a held support and changes
  when contact is transferred or lost.
- Primary sources:
  - **P1** [PlayStation's full game listing](https://www.playstation.com/en-us/games/horizon-call-of-the-mountain/),
    release date, PS5, required headset and controllers, optional
    haptics and standard movement-based play.
  - **P2** [Guerrilla's launch announcement](https://blog.playstation.com/2023/02/22/horizon-call-of-the-mountain-launches-today-on-ps-vr2/),
    credits Guerrilla and Firesprite and confirms the commercial
    PS VR2 launch.
  - **P3** [Developer account of top-out holds in Road to VR](https://roadtovr.com/horizon-call-of-the-mountain-behind-the-scenes-insights-artwork-guerrilla-firesprite/4/),
    design director Alex Barnes describes deliberate holds above
    the ledge that let the player pull into a standing position.
- Secondary sources:
  - **S1** [PowerPyx's launch-period Brightdawn itinerary](https://www.powerpyx.com/horizon-vr-call-of-the-mountain-collectibles-locations-guide/#mission-1-brightdawn),
    climbing precedes the barrel with the first bow.
  - **S2** [PSX Brasil's release review](https://psxbrasil.com.br/horizon-call-of-the-mountain-review/),
    hand-specific L2 and R2 grips and the white chalk cues.
  - **S3** [PlayStation Universe's release review](https://www.psu.com/reviews/horizon-call-of-the-mountain-review-psvr2/),
    applied pulling motion, felt grip, the boat-to-climb opening
    and chained pull-ups.
  - **S4** [Game*Spark's firsthand report](https://www.gamespark.jp/article/2023/02/24/127411.html),
    visually marked rock, left anchor and right-hand reach, plus
    the effect of letting go with both hands and the assistance modes.
  - **S5** [Access-Ability's launch-period settings review](https://access-ability.uk/2023/02/17/horizon-call-of-the-mountain-accessibility-review/),
    fall prevention and reach multiplier change the relevant predicates.
- Claim IDs: HC-001–HC-005.

## Mechanical decomposition

### Action Genes

- `ACT-114`: position each of Ryas's hands independently and
  engage the corresponding trigger on a reachable hold. Releasing
  one trigger frees just its hand to reposition.
- Claim IDs: HC-002–HC-004.

### System Behaviour Genes

- `SYS-2362`: treat the held world contact as an anchor while active
  tracked hand displacement in one direction moves the supported
  view and body in the opposite direction. Pull downward to rise or
  draw back on the higher hold at the rim to reach upper footing.
- Claim IDs: HC-003, HC-005.

### Constraint Genes

- `CON-978`: the aimed surface must admit contact within reach.
  While hanging in the unaided rule set, at least one grip must
  remain effective to keep supported. Both hands need not remain
  attached throughout the transfer. Loss of all grips off the ground
  permits a fall. The documented fall-prevention setting is an
  exception, outside the target configuration.
- Claim IDs: HC-002–HC-005.

### Information Genes

- `INF-258`: read the chalk-marked rock and hand response to select
  the next opportunity. Controller feedback can support checking a
  grip if enabled. Visible marks do not show which hand will be
  better placed for the next reach.
- Claim IDs: HC-002–HC-005.

### Objective Genes

- No independent objective gene admitted. Reaching standing footing
  is this analysis's boundary. It does not itself settle Brightdawn.
- Claim IDs: HC-001, HC-005.

### Time Genes

- `TIM-003`: movement, maintained support and release are resolved
  throughout the motion. No turn or fixed animation duration is
  used to choose the next reachable contact.
- Claim IDs: HC-002–HC-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Ryas is at the first usable hold on the selected wall stretch | Reach and engage the corresponding trigger | The reached world point becomes a usable grip for that hand | HC-002, HC-004 |
| One hand is secured to the rock | Move its controller downward while maintaining grip | Ryas moves upward relative to the fixed handhold | HC-003 |
| The first grip bears the body and a higher mark is within free-hand reach | Reach and grip with the other hand before releasing the lower hand | A new usable anchor is available and the released hand can move next | HC-002–HC-004 |
| A hand attempts to grip beyond reach or away from an eligible surface | Apply its trigger without secured contact | No new effective anchor. Continue to rely on the maintained grip | HC-002–HC-004 |
| Ryas is hanging with no footing, fall prevention off | Release both usable handholds | Hanging support ends and a fall is possible | HC-004 |
| The body is supported just below an upper lip | Secure the higher hold and pull into the standing area | Upper footing becomes available, after which the final hand can release | HC-003, HC-005 |

## Strategic and experiential structure

The usable holds establish where Ryas can attach. The player
chooses which hand is free and when changing the available
anchor is safe. Keeping a hand attached lets the other reach
without giving up support. The visible upper lip does not replace
the final movement into a standing position.

## Replay and variation

Begin a full PS5 campaign on PS VR2. In Brightdawn after the boat
ride, before taking the first bow, select a marked bare-hand rock
stretch with a top-out hold. Keep ordinary reach, note whether
controller feedback is enabled and turn fall prevention off.
Record the initial grip, movement of the held controller, a free-hand
reach and the transfer at each successful next grip. Compare a
missed contact while still anchored and observe the final standing
state. Track any unsupported release separately from deliberate
releasing onto stable footing. Assistance can be evaluated as its
own replay and should be recorded explicitly.

## Adjacent systems and history

Other segments introduce yellow rope, jumps and climbing axes.
The opening rock uses bare hands, before these later tools enter
the decision. Assisted reach and falling options alter climb access
but need not alter the structure of the bare-hand pull. No specific
assisted mode parity or trigger remapping is claimed here.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-114 | Position and grip with either tracked hand |
| System Behaviour | SYS-2362 | Move the body against the maintained hand anchor |
| Constraint | CON-978 | Reach an eligible hold and keep support while unaided |
| Information | INF-258 | Read marked climbing opportunities and the attachment response |
| Objective | — | Stable footing ends this local analysis |
| Time | TIM-003 | Progress and attachment resolve in live time |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `933` (`GAME-0001`–`GAME-0933`).
- Exact genome matches: none.
- Tied near matches: `GAME-0760` — Heart of Darkness (`2 / 9 = 0.222222`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Heart of Darkness (GAME-0760)](heart-of-darkness.md) | INF-258, TIM-003 | Both read nearby surfaces in a continuous traversal sequence. Andy climbs an automatically retained authored surface and can restore a checkpoint after failure. Ryas must grip with an individually tracked hand and move against a retained anchor. | Near, `0.222222`. |

## Taxonomy impact

- Add `SYS-2362` and `CON-978`. See
  [Taxonomy Change 671](../../../research/taxonomy-changes/TAXONOMY_CHANGE_671.md).
- Reuse three active genes. Existing signatures and combinations remain intact.

## Negative results

- `ACT-362` describes a different action with a stamina-priced grip.
  Here there are separate channels for two articulated hands.
- `CON-165` includes ragdoll leverage and mass. The evidence for
  this scope supports reachable authored contacts and the need for
  one maintained grip when suspended, with neither mass nor
  joint-load calculations established.
- `SYS-036` models force-constrained body dynamics. The analysed
  progression depends on pulling against an authored grip, with no
  measurement of an underlying physics integrator.
- No new combination is a verified proper subset of the signature.

## Delta summary

Ryas's movement depends on the displacement of a hand whose world
position is anchored. A second reachable contact allows the player
to change support without dropping away from the wall.

## New facts

- [Observation | Corroborated | High] A downward pull on a secured
  hand can raise the player before the free hand takes the next
  marked hold (HC-002–HC-005).

## New genes

- [Observation | Corroborated | High] Two genes distinguish counter-
  motion against a held anchor and support gated by at least one
  usable, independently placed contact.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_671` records
  the contrast between an authored support transfer and a separately
  priced or simulated grip.

## New questions

- How is controller displacement combined when both grips remain held
  and the hands move by different amounts?
- What is the envelope of the upper transition before stable footing
  replaces the last hand anchor?

## Next recommended game

- [Hypothesis | Limited | Medium] Magical Chase, the original Japanese
  PC Engine release.
- Optimisation criterion: continue the approved platform and genre rotation.
- Expected information gain: follow a stage segment with distinct
  option-formation controls for its two familiars.
- Backlog impact: continue Selection 088 at its second game.

## Why this game

- [Hypothesis | Limited | Medium] The opening bare-hand climb isolates
  support transfer, motion against an anchor and the transition to
  footing without adding combat or placement of climbing tools.
