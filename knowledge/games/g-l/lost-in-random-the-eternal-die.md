---
game_id: GAME-0837
slug: lost-in-random-the-eternal-die
game_title: 'Lost in Random: The Eternal Die'
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-356
    - ACT-1014
    - ACT-1015
  system:
    - SYS-215
    - SYS-2209
    - SYS-2210
    - SYS-2211
  constraint:
    - CON-269
    - CON-938
  information:
    - INF-119
    - INF-723
  objective:
    - OBJ-029
  time:
    - TIM-003
---

# Game: Lost in Random: The Eternal Die

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: the English commercial base game,
  Xbox Series X|S, released June 17, 2025, Xbox product
  9N72G399183F. Use the opening rules witnessed in the
  July 2025 Game Pass recording. Xbox listings also include
  Windows. The recording uses Xbox prompts, but the exact
  console model, runtime platform and build number are
  unverified. The publisher's developer walkthrough is
  corroborating footage and does not establish console parity.
- Structured target: PLAT-XBOX-SERIES, observed opening-run
  equipment with the sword, Fortune and Orb of Voids, in
  the first hostile room following the card pedestal in W1.
  The recorded difficulty selection is Normal.
- Entry: after taking Orb of Voids, enter the first hostile
  stone room from the adjoining passage with Fortune carried.
  The first dark arrival brings a red-bladed enemy into view.
  The earlier tutorials establish controls and are outside
  the encounter interval.
- Primary decision loop: position relative to enemies and
  spikes, then choose the sword, a throw or a charged card
  attack. Read where Fortune stops and choose when to
  approach for another throw. During a safe window, convert
  sword hits into card energy and spend it on an opening.
  Repeat until no required enemies remain.
- Exit: after the last required enemies are defeated, the Relic
  Coffer appears and its Open prompt is available. Stop before
  opening the coffer.
- Included: direct movement, the sword and dash, aimed
  area damage driven by Fortune's roll, physical recovery,
  the card's charge and release window, weapon hits supplying
  energy, visible ground spikes, vitality and local victory.
- Excluded: demo, Advanced Access and later Gauntlet rules,
  the original Lost in Random, other platforms, alternative
  builds, recall upgrades, relic placement, other rooms, the
  coffer contents, death and Sanctuary investment. No exact
  odds, scaling factors, damage overlap or cooldown lengths
  are derived from the recording.
- Potential scoped modules: hold enemy and equipment
  conditions fixed to test face-to-damage mapping; separately
  test matching relic lines and charge recovery under pressure.
- Direct-play status: no personal Xbox session, input log or
  measured build. Combat states were sampled from background,
  silent frames of a released Game Pass playthrough. Xbox
  Series release and broad mechanics come from platform,
  publisher and developer sources.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `LED-001` | The 2025 base product targets Xbox Series X and S. The Game Pass recording shows English Xbox prompts and selects Normal before the opening. Hardware and build remain unresolved. | Observation | Corroborated | High | P1, P3, W1 0:45–1:02 and 3:27–4:04. |
| `LED-002` | The weapon tutorial distinguishes a normal press from a held charge. Dash moves through the space and can avoid a hostile attack. During the sampled room, sword strikes and hostile movement continue in real time. | Observation | Corroborated | High | P2 tips 4 and 10, W1 3:27–3:48 and 7:01–7:10. |
| `LED-003` | The throw is aimed and produces an area effect around Fortune's landing. The publisher gives roll-dependent damage. The room shows a circle, impact, damage and the die apart from Aleksandra. | Observation | Corroborated | High | P2 tip 6, W1 3:49–4:04 and 7:10–7:13, W2 0:56–1:00. |
| `LED-004` | The dropped die remains marked while sword and card attacks remain usable. Approaching the marked die restores its carried state and a subsequent throw is observed. The sample does not test all retrieval options. | Observation | Direct | High | W1 7:12–7:17 and 7:22–7:24, W2 1:13–1:19. |
| `LED-005` | Card Attacks consume Energy Charges. Weapon hits supply Energy Shards. Holding and releasing during the flash qualifies a Perfect Card Attack. The room shows an Orb of Voids release and a fall in the charge display. | Observation | Corroborated | High | P2 tips 2 and 5, W1 5:49–6:15 and 7:14–7:17. |
| `LED-006` | At a floor trap, red circles appear before spikes extend. Exposed enemies remain active and attacks lower displayed vitality. A camera view shows where the die is lying. | Observation | Direct | High | W1 7:02–7:10, 7:12–7:17 and 7:21–7:25. |
| `LED-007` | The final enemies disappear, a Relic Coffer appears, and approaching it shows a separate Open prompt. | Observation | Corroborated | High | W1 7:25–7:32, W2 1:16–1:20. |

## Basic data

- Origin: Stormteller Games, published by Thunderful Publishing.
- Family: FAM-010. Attacks and hazards progress while the player
  decides when it is safe to recover the reusable die.
- P1: [Xbox base product 9N72G399183F](https://www.xbox.com/en-US/games/store/game/9n72g399183f).
  Confirms release, supported platforms and weapon, card and die channels.
- P2: [Stormteller and Thunderful launch tips on Xbox Wire](https://news.xbox.com/en-us/2025/06/13/lost-in-random-the-eternal-die-launch-tips/).
  Tips 4–6 and 10 document charge attacks, card release timing,
  face-dependent dice damage and dash use. Dated June 13.
- P3: [Thunderful's commercial launch notice](https://thunderfulgames.com/lost-in-random-the-eternal-die-out-now/).
  Identifies the June 17 full release and the official walkthrough.
- W1: [Tench Froast's Game Pass playthrough](https://www.youtube.com/watch?v=vIUUjg2_OkI&t=418s).
  Inspect 3:27–4:04 for the field inputs, 5:49–6:15 for Orb
  of Voids and Energy Charges, and 6:58–7:32 for the target room.
- W2: [Stormteller's official playthrough](https://www.youtube.com/watch?v=vB811ZT-9is&t=54s).
  Inspect 0:54–1:20 for another opening-room throw, spent
  state, weapon follow-up, die movement and a coffer. The
  equipped ability and exact encounter placement can differ.

## Mechanical decomposition

### Action Genes

- `ACT-008`: move directly around the small room's columns
  and floor hazards. Returning to the die's landing tile
  requires movement within the same live arena. `LED-004`.
- `ACT-161`: strike the reachable enemy with the sword.
  The field tutorial distinguishes normal and held charge
  inputs. Basic strikes stay available while the die is
  detached. `LED-002`, `LED-004`.
- `ACT-356`: dash into, out of or across a threatened
  position. The documented avoidance does not establish
  an exact startup or protection interval. `LED-002`.
- `ACT-1014`: aim the carried die and release toward
  a point. The target is an area of the floor, rather
  than a locked enemy or a selected face. `LED-003`.
- `ACT-1015`: charge an equipped live card attack and
  release in the flash for its Perfect branch. Orb of
  Voids lists an extra shockwave that inflicts Weak for
  its Perfect attack. The footage shows the release and
  expanding effect. It does not expose a button trace
  or grade for the specific input. `LED-005`.

### System Genes

- `SYS-215`: resolve hostile swings and the player's
  short-range attacks as both sides move. The opening
  exchange reduces the player's displayed vitality while
  the enemy remains engaged. `LED-002`, `LED-006`.
- `SYS-2209`: resolve the thrown die's landing as a
  local area hit whose damage depends on the sampled
  face. One resolution leaves the die in the room,
  distinct from the sword and card channels. No damage
  coefficient is derived. `LED-003`, `LED-004`.
- `SYS-2210`: add collectible energy from weapon
  hits and credit the pool used by equipped card attacks.
  A card attack reduces the visible charge. The tutorial
  states the cross-channel source. `LED-005`.
- `SYS-2211`: a set of holes displays red warnings,
  extends the spikes and later retracts them. Damage in a
  live trap area can overlap an enemy attack, so the
  clip does not assign every health loss to the trap.
  Trigger cause and exact duration remain open. `LED-006`.

### Constraint Genes

- `CON-269`: a Card Attack requires sufficient Energy
  Charges. The card is available as a separate channel
  during Fortune's recovery gap. `LED-004`, `LED-005`.
- `CON-938`: one reusable die alternates between a
  carried ready state and a separate landed object.
  The local route to another launch goes through recovery.
  The scope admits physical recovery and draws no
  conclusion about recall alternatives. `LED-003`, `LED-004`.

### Information Genes

- `INF-119`: the card icon, yellow charge reserve and
  red vitality display expose which resource is in short
  supply. Coloured effects in the room are separate
  from these displays. `LED-005`, `LED-006`.
- `INF-723`: the throw area appears before resolution.
  After resolution a pale cube and blue floor marker
  show where the die can be recovered. Those local
  cues guide aim and the return path without forecasting
  the face. `LED-003`, `LED-004`.

### Objective and Time Genes

- `OBJ-029`: survive and finish the current required
  enemy group, including arrivals during the fight, until
  the coffer is available. `LED-007`.
- `TIM-003`: enemies and traps continue to progress while
  the player aims, spends charges or changes route toward the
  die. The next attack or hazard can close a safe window.
  `LED-002`, `LED-004`, `LED-006`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Enter with Fortune carried, sword ready and Orb of Voids equipped | Move into range, strike and back away from the first red-bladed enemy | Sword contact registers and the hostile answers in the same real-time exchange | Attacking and choosing where to stand are interleaved | `LED-002` |
| More hostiles and floor warnings, die still available | Aim and throw Fortune at the enemy group | At about 7:11, a bright impact resolves within the target area. The die comes to rest and stays visibly separate | Aimed area damage creates a recoverable world state | `LED-003`, `LED-006` |
| Die is on the floor and enemies remain active | Use the sword, then release Orb of Voids while still outside pickup range | A sword hit precedes the purple attack. The visible yellow reserve is spent as the orb expands | The other attack channels remain available during the recovery gap | `LED-004`, `LED-005` |
| Die is still marked away from the player | Cross toward it when room permits and continue the fight | Around 7:17 the marker is no longer separate and Fortune moves alongside Aleksandra. Around 7:23 a second throw resolves with a nearby enemy | Returning to the die makes another throw available | `LED-003`, `LED-004` |
| Remaining small enemies are advancing around the trap | Use the sword to finish the enemies and approach the coffer | Around 7:27 a Relic Coffer appears. By 7:30 there is a distinct Open prompt | The finite encounter closes before the reward is opened | `LED-006`, `LED-007` |

## Strategic and experiential structure

Throwing Fortune trades immediate area damage for a
return trip through the same live arena. A safe die
landing can admit another throw sooner. The sword both
pressures the enemies and feeds an independently spent
card resource. The release cue offers another reason to
make space before the next swing or spike extension.

## Replay and variation

- Fixed scoped rules: aim the carried die, let its face
  affect the area hit, retrieve the same die, earn Energy
  Shards through weapon hits and spend the charge on a card.
- Variable: combat arrangement, enemy positions, roll
  result and current vitality. The documented route is one
  witnessed opening, without a seed claim or identical
  room layout guarantee.
- The frames contain different damage readouts without
  a controlled fixed-loadout comparison. They do not show
  the die's probability distribution, exact damage scaling
  or a universal boss interaction.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161`, `ACT-356`, `ACT-1014`, `ACT-1015` | local movement, sword reach, dash, aimed throw, card release flash |
| System | `SYS-215`, `SYS-2209`, `SYS-2210`, `SYS-2211` | live hits, landed face and area, energy transfer, local spike states |
| Constraint | `CON-269`, `CON-938` | card charges and possession of the one die |
| Information | `INF-119`, `INF-723` | vitality, energy, aim area and pickup marker |
| Objective | `OBJ-029` | last required hostile defeated |
| Time | `TIM-003` | enemies and spikes progress while the player acts |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `836` (`GAME-0001`–`GAME-0836`).
- Exact genome matches: none.
- Tied near matches: `GAME-0550` — Ghost of Yōtei (`6 / 18 = 0.333333`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0550` — Ghost of Yōtei | `ACT-008`, `ACT-161`, `SYS-215`, `INF-119`, `OBJ-029`, `TIM-003`: move and strike amid live enemies with visible combat condition and a finite defeat goal. | Ghost of Yōtei uses held guard and directional danger cues in a fixed opening fight. The Eternal Die uses a spent die that occupies a separate position, a roll-dependent area hit and a card resource replenished by the sword. | Near, `0.333333` |

## Taxonomy impact

Reuse eight definitions and admit seven operational
boundaries for throw and card inputs, roll damage,
cross-channel energy, local spikes, die possession
and spatial feedback. See
[TAXONOMY_CHANGE_577](../../../research/taxonomy-changes/TAXONOMY_CHANGE_577.md).

## Adjacent systems and history

Longer routes add relic combinations, new weapons
and changes carried through Sanctuary. Those effects
do not determine the recorded room's first coffer prompt.

## Delta summary

Add one released Xbox target and a bilingual
presentation of the first hostile-room die cycle.

## New facts

- One die can remain separate from the player through
  sword and card actions, then be recovered for another
  throw in the same encounter.
- The coffer appears on clearance and can be opened
  by a distinct later interaction.

## New genes

- `ACT-1014`, `ACT-1015`, `SYS-2209`, `SYS-2210`,
  `SYS-2211`, `CON-938` and `INF-723`.

## New combinations

- None. No verified combination is a proper subset of
  this signature.

## Taxonomy changes

- Seven boundaries accepted for this unit. Existing
  definitions and game memberships are preserved.

## Negative results

- No exact Xbox package version or playback hardware
  was independently inspected.
- No per-face hit model, probability or trap timing
  was measured from the one fight.
- No coffer content, alternative recall or no-charge
  control attempt was tested in this encounter.

## Follow-up

Test more rolls against the same enemy and equipment
configuration. Examine relic placement separately.
