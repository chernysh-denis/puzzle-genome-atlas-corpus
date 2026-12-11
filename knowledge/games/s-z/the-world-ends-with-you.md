---
game_id: GAME-0941
slug: the-world-ends-with-you
game_title: "The World Ends with You"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-1092
    - ACT-1093
  system:
    - SYS-215
    - SYS-2370
    - SYS-2371
    - SYS-2372
  constraint: []
  information: []
  objective:
    - OBJ-344
  time:
    - TIM-003
---

# Game: The World Ends with You — One Noise battle on two screens

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The player alternates attention between two command schemes. A shared
health reserve and a transferable bonus connect decisions across the screens.

## Analysis scope

- Version / ruleset: full North American English Nintendo DS cartridge
  NTR-AWLE-USA, released 22 April 2008. Use Shiki Day 2 in the West Exit
  Bus Terminal, after unlocking the phone menu. Equip Pyrokinesis and
  Shockwave in Neku's two available slots. Use the initial difficulty.
- Structured analysis target: `PLAT-NINTENDO-DS`. Use the original
  upper-screen direction commands and lower touch screen. Control Shiki
  directly during the recorded command sequences.
- Entry: after the conversation with Beat and Rhyme, talk to the wall
  Reaper and select one ordinary red Noise symbol. Use a group encounter
  before clearing the wall. The orange wall-related symbol and green
  challenge symbol are outside this route.
- Primary decision loop: direct Neku's equipped attacks by stylus on the
  lower screen. Follow Shiki's directional combo chart on the upper
  screen. Watch the Light Puck and shift attention to its current holder
  for the next qualifying finisher. Account for the shared health gauge
  and let a spent pin recover while other actions remain available.
- Exit: the last Noise in the selected encounter is defeated while
  the pair is still viable and the battle settles to its result.
- Included: simultaneous live combat, the two control schemes, local
  pin depletion and reboot, shared HP, Light Puck relay, and ordinary
  single-encounter settlement.
- Excluded: autoplay, chaining, reaper wall conditions, Pig Noise, later
  Fusion and ESP Cards, other partners, trends and equipment bonuses,
  exact damage or recovery timings, later encounters, and remixes.
- Direct-play status: no independent DS cartridge session. Publisher
  and developer descriptions establish the intended two-screen design.
  Original-edition walkthroughs and reviews corroborate the entry,
  inputs and combat consequences. Native timing was not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| TWEWY-001 | The North American Nintendo DS release was on 22 April 2008. Shiki Day 2 opens the phone menu and ordinary red Noise in the West Exit Bus Terminal before the wall is cleared. | Confirmed | Corroborated | High | P1, S1, S5 |
| TWEWY-002 | Neku uses the lower touch screen. Dragging from empty ground can produce Pyrokinesis and an eligible crossing stroke on a visible Noise can produce Shockwave with the corresponding pins equipped and ready. | Confirmed | Corroborated | High | P1–P2, S1–S3 |
| TWEWY-003 | Shiki uses direction inputs on the upper screen. Choose the opponent's side and follow the displayed combo chart to perform a finisher. Neku and the upper screen remain in the same live fight. | Confirmed | Corroborated | High | P1–P2, S1–S2, S4 |
| TWEWY-004 | Hits on either partner reduce a shared health reserve. The Noise appear on both screens, potentially in different positions. | Confirmed | Corroborated | High | S2, S4 |
| TWEWY-005 | A qualifying finisher by the Light Puck holder passes it to the other partner. Timely returns can extend the damage bonus. | Confirmed | Corroborated | High | S1–S4 |
| TWEWY-006 | Continuing Pyrokinesis consumes its pin's own gauge. An exhausted pin enters a timed reboot before it can supply that attack again. This does not suspend the encounter or make every other pin unavailable. | Confirmed | Corroborated | High | S1–S3 |
| TWEWY-007 | Selecting an ordinary red Noise opens a bounded encounter. Removing its required group of Noise while the pair survives settles that battle to the results. | Observation | Corroborated | High | S1–S2, S4 |

## Basic data

- Release / origin: Square Enix and Jupiter. North American Nintendo
  DS release published by Square Enix in 2008.
- Platform: Nintendo DS, original full North American English release.
- Mechanical family: `FAM-010`, real-time system pressure. The two
  active views keep advancing while the player directs attacks, watches the
  shared gauge and chooses which combatant to attend to next.
- Primary sources:
  - **P1** [Square Enix North American release announcement](https://www.nintendoworldreport.com/pr/15338/square-enix-to-release-the-world-ends-with-you-for-ds-in-april),
    release date, two simultaneously controllable characters and
    input-specific equipped pins.
  - **P2** [Square Enix creator roundtable, part 1](https://www.khinsider.com/the-world-ends-with-you/interviews/square-enix-members-creators-roundtable-part-1),
    design intent and parallel upper and lower combat.
- Secondary sources:
  - **S1** [Original DS walkthrough, Shiki Days 1–3](https://gamefaqs.gamespot.com/ds/935689-the-world-ends-with-you/faqs/53749),
    early tutorials, pins, actions and the order of unlocks.
  - **S2** [GameSpot original DS review](https://www.gamespot.com/reviews/the-world-ends-with-you-review/1900-6189661/),
    shared health, simultaneous Noise, pin gestures and damage bonus.
  - **S3** [DS Fanboy original DS review](https://www.dsfanboy.com/2008/04/28/ds-fanboy-review-the-world-ends-with-you/),
    empty-ground fire stroke, pin depletion and the relay.
  - **S4** [Nintendo Life original DS review](https://www.nintendolife.com/reviews/2010/06/world_ends_with_you_ds),
    encounter initiation, directional chart and finisher-based transfer.
  - **S5** [North American DS software data](https://gamefaqs.gamespot.com/ds/935689-the-world-ends-with-you/data),
    cartridge identifier and regional release date.
- Claim IDs: TWEWY-001–TWEWY-007.

## Mechanical decomposition

### Action Genes

- `ACT-1092`: choose an eligible equipped attack through the shape and
  addressed surface of the current touch input. Drag across empty
  ground for the fire trail or slash across an enemy for Shockwave.
- `ACT-1093`: choose a side and follow the upper screen's displayed
  directions to advance an attack branch to its finisher.
- Claim IDs: TWEWY-002, TWEWY-003.

### System Behaviour Genes

- `SYS-2370`: the current Light Puck holder can pass its timed benefit
  to the partner by landing a qualifying finisher. Sustained
  back-and-forth passes can strengthen the bonus.
- `SYS-2371`: a successful hit on either player-controlled partner
  reduces the same remaining HP, regardless of which view shows the hit.
- `SYS-2372`: a pin can exhaust its own gauge and reboot during live
  combat. Independently ready pins can still be used.
- `SYS-215`: directly commanded hits and enemy responses progress together
  until the present exchange is settled.
- Claim IDs: TWEWY-003–TWEWY-007.

### Constraint Genes

- No separate gene. Pin eligibility and temporary exhaustion belong
  to the admitted gesture and reboot rules.

### Information Genes

- No separate gene. The visible chart and puck are integral to the
  command branch and transferable bonus respectively.

### Objective Genes

- `OBJ-344`: remain viable and defeat the required group of Noise
  to settle the ordinary encounter to its result.
- Claim IDs: TWEWY-007.

### Time Genes

- `TIM-003`: both active views and pin reboot advance in real time
  while inputs are accepted.
- Claim IDs: TWEWY-003, TWEWY-005, TWEWY-006.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Both pins ready and the ordinary encounter has begun | Draw Pyrokinesis from empty ground, then try an eligible Shockwave stroke through a Noise | The fire traces the ground gesture. The crossing stroke calls for the equipped slash | TWEWY-001, TWEWY-002 |
| Shiki is ready on the top screen | Start left or right toward a Noise and follow the available directional route | Accepted commands advance through attacks toward a finisher | TWEWY-003 |
| One combatant holds the Light Puck | Land a qualifying finisher with the holder, then follow the puck to the other screen | The other partner receives the current benefit and can relay it back with an eligible finisher | TWEWY-005 |
| The pair has positive HP while both views are active | Observe a clean hit on either partner | The same shared gauge is debited in either case. The other partner remains an active participant while HP is positive | TWEWY-004 |
| Fire pin has remaining energy | Hold its action until the gauge empties, then give it time to reboot while using an available action | The fire pin is temporarily unavailable. Combat continues. Reboot restores that pin's availability | TWEWY-002, TWEWY-006 |
| Only the last required Noise remains in the ordinary encounter | Defeat it while the pair still has HP | The battle settles to the result without clearing the nearby reaper wall | TWEWY-007 |

## Strategic and experiential structure

When the puck arrives, the receiving actor offers a reason to shift
attention. The other view still advances, so an attack there can reduce
the shared reserve. On the lower screen, matching a gesture to a ready
pin is a separate question from choosing a branch on the upper screen.
A spent fire pin changes which attacks are immediately available,
while the pair's health remains a common constraint.

## Replay and variation

Use the original English Nintendo DS release and reach Shiki Day 2.
Keep the two attack pins in separate slots after the phone menu opens.
From the West Exit Bus Terminal, talk to the wall Reaper and touch one
ordinary red Noise symbol. For the first comparison, alternate a
fire trail from open ground and a slash through a target when each
pin is ready. For a second comparison, use direct direction inputs
on Shiki's chart and compare a step short of the finisher with a
qualifying finishing hit while she holds the Light Puck. Track
the transfer rather than estimating a numeric multiplier. Observe
the lower attack gauge while it is spent and again after reboot.
Wait for the result after the last required defeat. Actual HP and
pin timings depend on the live state and are outside this record.

## Adjacent systems and history

Fusion and the ESP Cards tutorial are introduced after this early
route. Later partners use their own chart rules. The ability to link
multiple symbols makes retained HP and rewards relevant across several
fights. This record describes a single encounter in the original
two-screen version.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-1092, ACT-1093 | Match an equipped power's touch gesture or follow a directional attack branch |
| System Behaviour | SYS-215, SYS-2370, SYS-2371, SYS-2372 | Resolve live combat, relay the puck, debit shared HP and reboot a spent pin |
| Constraint | None | Pin eligibility and exhaustion are represented in their own rules |
| Information | None | Chart and puck identify the active command and transfer state |
| Objective | OBJ-344 | Clear the required Noise group and settle the encounter |
| Time | TIM-003 | Advance both views and recovery during live input |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `940` (`GAME-0001`–`GAME-0940`).
- Exact genome matches: none.
- Tied near matches: `GAME-0922` — Towerborne (`2 / 13 = 0.153846`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Towerborne (GAME-0922)](towerborne.md) | SYS-215, TIM-003 | Both accept inputs during live hostile combat. Towerborne scopes a shrine fight with a directly controlled Sentinel and an independently acting Ryx, followed by a mandatory closing exchange. The DS encounter instead alternates different input methods, transfers a benefit between two active actors and debits their shared HP. | Near, `0.153846`. |

## Taxonomy impact

- Add `ACT-1092` for a surface- and gesture-selected equipped attack,
  `ACT-1093` for a displayed directional attack branch, `SYS-2370`
  for a finisher-driven bonus relay, `SYS-2371` for a shared combat
  health reserve and `SYS-2372` for a depleted active pin's reboot.
  See [Taxonomy Change 677](../../../research/taxonomy-changes/TAXONOMY_CHANGE_677.md).
- Reuse three earlier genes. Earlier game signatures are unchanged.

## Negative results

- `ACT-831` describes the specific sword slash gesture in a single
  moveset. The admitted choice here distinguishes two equipped powers
  by their touch gestures and compatible targets.
- `SYS-864` spends from a common stock of ability units.
  `SYS-1381` starts a cooldown from each cast. A pin's budget can
  remain usable until depleted, and each pin owns its own recovery.
- `SYS-1817` recovers the reserve of a holstered or inactive weapon.
  The scoped pin remains equipped while it reboots.
- A Fusion trigger and an upper-screen card match are outside the scope.
- No verified combination is a proper subset of the signature.

## Delta summary

Two input schemes run in one fight. The Light Puck rewards timely
handoffs, while either actor can spend the pair's remaining health by
taking a hit. The touch screen's pin recharge continues through the relay.

## New facts

- [Confirmed | Corroborated | High] One combatant follows buttons on
  the upper screen while the other selects a ready power by touch
  gesture. An attack branch and pin readiness are separate choices
  (TWEWY-002, TWEWY-003, TWEWY-006).
- [Confirmed | Corroborated | High] Finishing attacks can hand off
  the active bonus. Damage to either partner settles in the same
  reserve (TWEWY-004, TWEWY-005).

## New genes

- [Confirmed | Corroborated | High] Five operational boundaries
  separate equipped gesture dispatch, branching directional attacks,
  bonus handoff, shared HP and pin exhaustion/reboot.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_677` records
  the five distinctions and the rejected alternatives.

## New questions

- How do other partners' charts change the available finishing routes?
- What exact release-specific conditions change the puck's live window?

## Next recommended game

- [Hypothesis | Limited | Medium] Kulebra and the Souls of Limbo,
  full Nintendo Switch release.
- Optimisation criterion: continue the approved platform and era rotation.
- Expected information gain: follow a single loop and verify what
  knowledge changes the next pass.
- Backlog impact: finish Selection 088 at its eighteenth game.

## Why this game

- [Hypothesis | Limited | Medium] The early Nintendo DS encounter makes
  two concurrent command schemes observable before later card-based
  systems add more states to the same fight.
