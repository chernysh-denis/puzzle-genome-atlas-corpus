---
game_id: GAME-0823
slug: nioh-3
game_title: Nioh 3
analysis_status: reviewed
reviewed: 2026-12-02
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-089
    - ACT-161
    - ACT-190
    - ACT-436
    - ACT-438
    - ACT-460
    - ACT-1004
  system:
    - SYS-215
    - SYS-798
    - SYS-2193
    - SYS-2194
    - SYS-2195
  constraint:
    - CON-282
    - CON-604
  information:
    - INF-119
    - INF-268
    - INF-342
  objective:
    - OBJ-026
  time:
    - TIM-003
---

# Game: Nioh 3

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: English commercial PlayStation 5 Standard Edition,
  released 6 February 2026. PlayStation Store concept `10014010` lists the
  PS5 Standard Edition as the base game. The English launch-day console
  witness does not show an installed patch number or a territory SKU.
- Structured analysis target: PLAT-PLAYSTATION-5 in
  `knowledge/platforms/games.json`. Use a new solo game and the tutorial's
  combined Style Shift and Burst Break prompt.
- Entry: Hattori Hanzo teaches Style Shift in *The Fall of Edo Castle*,
  before the first switch requested by that lesson. The Samurai style is
  active and the Ninja weapon has yet to be selected.
- Primary decision loop: switch to Ninja style and take one offered weapon,
  then work through the attacks in the courtyard. Follow the local prompts
  for Mist after an attack and spend available Ninjutsu uses. Use Samurai
  attacks and Ki recovery or the Ninja response according to the current
  style. Watch the enemy and its red Burst Attack cue; time the shared
  Style Shift input to interrupt, then use the opening the interruption
  creates. Pass the ladder and the next stretch to the underground well.
- Exit: descend into the underground passage at the designated well.
  Stop before the confrontation with Tokugawa Kunimatsu below.
- Included: local movement, selecting an offered Ninja weapon, target lock,
  close attacks, Samurai Ki expenditure, evasion and post-attack refund,
  live style changes, Ninja Mist and Ninjutsu, the red Burst Break window
  and its documented yokai modifier, visible resources and staged
  instruction, and the ladder-to-well route.
- Excluded: the earlier Samurai drill as a progression task, arts-gauge
  spending, skill-tree unlocks, shrine rest and death recovery, optional
  loot or equipment optimisation, the cellar duel and later maps,
  multiplayer, PC, demos and DLC. Exact frame windows, gauge gain, damage,
  stagger duration and patch equivalence are unmeasured.
- Potential scoped modules: the later duel and its authored outcome;
  a yokai arena with repeated max-Ki depletion; comparing the separate
  input setting where the exact version supports it.
- Direct-play status: no own PlayStation 5 session or installed-patch
  inspection. Launch-day PS5 footage was sampled silently in the
  background. The official manual supplies input semantics, outcomes
  and constraints, and a written walkthrough corroborates the route.
  The footage does not independently measure every resource change.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `N3-001` | The commercial Standard Edition shipped on PS5 on 6 February 2026. It supports live switching between two distinct combat styles. | Observation | Corroborated | High | P1, P2, P3 and W1. Excludes the demo and does not identify the precise captured patch. |
| `N3-002` | The Style Shift lesson requests a switch to Ninja while the player is still in Samurai. The switch changes usable combat capabilities and their HUD. Hanzo has the player select one offered Ninja weapon before the teaching fight. | Observation | Corroborated | High | P3 and W1 about 22:35–23:26, S1 steps 6–10. |
| `N3-003` | The character moves and exchanges attacks in real time. Target lock is shown on a specific foe. Life and Ki remain visible and Samurai Ki spent on eligible attacks can be partially restored by the post-attack Ki Pulse. The recovery opportunity is visually indicated. | Observation | Corroborated | High | P3, P4 and W1 22:40–24:27 and 28:55–30:09. Exact expenditures and individual pulse quality unmeasured. |
| `N3-004` | Ninja Mist is available after an eligible attack without spending Ki. Close use leaves a temporary attention-diverting decoy. The manual and tutorial rule out Ki recovery and Yokai Realm purification by Mist. | Observation | Corroborated | High | P5, W1 23:54–24:04 tutorial and S1. Exact decoy range and duration unmeasured. |
| `N3-005` | A Ninjutsu use spends stock. Qualifying attacks and evasions charge its gauge. The HUD switches to show equipped Ninjutsu and remaining uses in Ninja style. | Observation | Corroborated | High | P5, P6 and W1 24:30–25:03. Individual stock deltas are not reconstructed from the video. |
| `N3-006` | A red aura announces an eligible incoming Burst Attack. With the lesson's combined input, a correctly timed Style Shift interrupts it and deals Life and Ki damage. For a yokai that counter also reduces its maximum Ki. The ordinary switch works without any incoming red attack. | Observation | Corroborated | High | P3, W1 22:35–22:53 and 26:15–27:09 and about 29:58–30:09, S1. W1 shows a red cue and combat response; outcome components and separable controls are attributed to the manual. |
| `N3-007` | Defeat the lesson enemies and take the ladder Hanzo lowers. The next portion leads to the marked well. The witness uses the well and appears in the underground passage before the duel. | Observation | Corroborated | High | S1 steps 10–13, W1 27:00–29:27 and 30:10–30:46. A particular Burst Break tally is not established as an exit prerequisite. |

## Basic data

- Release / origin: Team NINJA, published by Koei Tecmo.
- Puzzle family: FAM-009, tactical forecast and counterplay. The red tell
  exposes a conditional answer while ordinary movement and the two styles
  leave other responses available.
- P1: [PlayStation Store PS5 Standard Edition listing](https://store.playstation.com/en-us/concept/10014010).
- P2: [Koei Tecmo release announcement](https://www.koeitecmoamerica.com/news/open-the-gates-of-hell-and-conquer-the-crucible-in-koei-tecmos-nioh-3-now-available/).
- P3: [Official common combat manual](https://www.gamecity.ne.jp/manual/nioh3/eng/3100.html).
- P4: [Official Samurai style manual](https://www.gamecity.ne.jp/manual/nioh3/eng/3200.html).
- P5: [Official Ninja style manual](https://www.gamecity.ne.jp/manual/nioh3/eng/3300.html).
- P6: [Official HUD and progression manual](https://www.gamecity.ne.jp/manual/nioh3/eng/4100.html).
- W1: [All The Shinies launch-day PS5 run](https://www.youtube.com/watch?v=QvmQz_bYgCU&t=1355s).
  Inspect stills from the teaching and approach to the well, with audio
  excluded. The upload spans earlier and later scenes that do not enter this
  analysis.
- S1: [GameTrek, The Fall of Edo Castle](https://gmtreks.com/nioh3/main-mission/2).
  Independent written route corroborates ordered instructions and the well.
- Claim IDs: `N3-001`–`N3-007`.

## Mechanical decomposition

### Action Genes

- `ACT-008` moves the avatar around the courtyard, along the approach and
  into the well route. `N3-002`, `N3-003`, `N3-007`.
- `ACT-089` collects one addressed Ninja weapon offered in the scene.
  `N3-002`.
- `ACT-161` commits direct strikes with the current weapon. `N3-003`.
- `ACT-190` invokes one available Ninjutsu ability. `N3-005`.
- `ACT-436` commits an exertion-priced evasive move in Samurai style.
  Mist is handled by its distinct rule. `N3-003`, `N3-004`.
- `ACT-438` locks the view and facing to a selected opponent. `N3-003`.
- `ACT-460` requests the timed Samurai Ki refund after an eligible attack.
  `N3-003`.
- `ACT-1004` changes the active style and its usable combat kit while
  retaining control of the same avatar. With the combined input it also
  supplies the trigger that Burst Break evaluates. `N3-002`, `N3-006`.

### System Behaviour Genes

- `SYS-215` resolves the direct, real-time exchange of attacks, movement
  and defence. `N3-003`.
- `SYS-798` prices ordinary Samurai exertion and recovers Ki during
  disengagement. Conditional refunds are separate. `N3-003`.
- `SYS-2193` resolves the shared style switch as a damaging interruption
  within an eligible red attack window. It reduces maximum Ki on a yokai.
  `N3-006`.
- `SYS-2194` resolves a post-attack Mist step for Ninja, spending no Ki
  and diverting nearby enemy attention with a decoy when in range.
  `N3-004`.
- `SYS-2195` replenishes Ninjutsu availability through qualifying attacks
  and evasions and spends availability on uses. `N3-005`.

### Constraint Genes

- `CON-282` orders the lesson and continuation through the active style
  instruction, weapon choice, combat and opened ladder. `N3-002`, `N3-007`.
- `CON-604` limits ordinary Samurai evasion and guard through Ki.
  The rule does not price Ninja Mist. `N3-003`, `N3-004`.

### Information Genes

- `INF-119` shows current Life, Ki and selected combat kit. Ninjutsu slots
  and remaining uses are style-relevant feedback. `N3-003`, `N3-005`.
- `INF-268` advances the current lesson, showing the next request and
  the applicable input or ability. `N3-002`, `N3-004`–`N3-007`.
- `INF-342` exposes enemy Ki and the red Burst Attack cue.
  `N3-003`, `N3-006`.

### Objective Genes

- `OBJ-026` connects the route at the ladder and follows movement to
  the well and into the tunnel. `N3-007`.

### Time Genes

- `TIM-003` keeps attacks advancing in real time outside modal instruction.
  The reactive window passes whether the player responds or not. `N3-006`.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Hanzo's switch instruction and no enemy Burst Attack | Use Style Shift | The same avatar enters Ninja style; the next instruction asks for a weapon. | The action has a result without a counter opportunity. | `N3-002`, `N3-006` |
| One of the scene's offered Ninja weapons is selected | Confirm the pickup and continue the lesson | The combat lesson follows with the chosen weapon available. | Equipment choice belongs to one style and precedes the live drill. | `N3-002` |
| In Ninja after an eligible attack | Request Mist | The lesson explains the free evasive step and the near-enemy decoy. | Position qualifies the additional distraction; the result grants no Ki refund. | `N3-004` |
| Ninja kit has an available move | Use a Ninjutsu and make further qualifying combat actions | The stock is spent by use and the gauge can be charged by attacks or evasion. | The reserve couples spending and replenishment to ordinary combat. | `N3-005` |
| A red-cued attack is underway | Time the combined shift input against that attack | Officially, successful timing interrupts and damages Life and Ki, with a yokai maximum-Ki reduction. | The same input is evaluated against the attack window. | `N3-006` |
| Lesson clear and ladder opened | Take the ladder, cross to the well and enter | The captured player reaches the passage before the cellar duel. | The scoped finish requires movement after the combat segment. | `N3-007` |

## Strategic and experiential structure

The active style determines the player’s post-attack option. Samurai can
reclaim part of the spent Ki. Ninja can step away without spending Ki and
draw nearby attention to a decoy, or use separately stocked Ninjutsu.
The red cue changes the value of switching now rather than using the
currently selected kit. A visible normal shift without an incoming attack
does not establish an interruption. `N3-002`–`N3-006`.

## Replay and variation

Use the teaching sequence starting at Hanzo. Select an offered Ninja
weapon, finish the teaching encounter and inspect one red-cued attack
during the approach to the well. Weapon reach, attack choice and timing
may vary. Exact no-counter and alternate-weapon routes were not run.
The manual describes separating the inputs in options; the sampled
lesson uses the combined prompt.

## Normalised genome

| Type | Gene IDs |
| --- | --- |
| Action | `ACT-008`, `ACT-089`, `ACT-161`, `ACT-190`, `ACT-436`, `ACT-438`, `ACT-460`, `ACT-1004` |
| System behaviour | `SYS-215`, `SYS-798`, `SYS-2193`, `SYS-2194`, `SYS-2195` |
| Constraint | `CON-282`, `CON-604` |
| Information | `INF-119`, `INF-268`, `INF-342` |
| Objective | `OBJ-026` |
| Time | `TIM-003` |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `822` (`GAME-0001`–`GAME-0822`).
- Exact genome matches: none.
- Tied near matches: `GAME-0299` — Nioh 2 (`13 / 41 = 0.317073`).
- Supported combination subsets: none.
- Scan date: 2026-12-02.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0299` — Nioh 2 | `ACT-008`, `ACT-161`, `ACT-190`, `ACT-436`, `ACT-438`, `ACT-460`, `CON-282`, `CON-604`, `INF-119`, `INF-342`, `SYS-215`, `SYS-798` and `TIM-003`: real-time Ki-priced strikes and evasions, lock-on, timed Ki recovery, active abilities and a readable enemy cue on an ordered route. | The Nioh 2 first mission covers weapon stances, Anima-funded counters, a shrine and grave loop and Mezuki's gate. Nioh 3 switches between different combat kits, enables a red-attack response within the shared switch command and gives Ninja an evasive decoy and a distinct replenishing ability stock. | Near, `0.317073` |

## Taxonomy impact

[Taxonomy Change 563](../../../research/taxonomy-changes/TAXONOMY_CHANGE_563.md)
adds the live style command and separates its reactive overlay, the Mist
decoy and Ninjutsu replenishment. Sixteen active definitions are reused.

## Adjacent systems and history

The preceding Samurai drill introduces basic control before this packet.
Later inputs, unlocks, shrine loops and the underground encounter would
require their own entry, decisions and exit.

## Delta summary

## New facts

- [Observation | Corroborated | High] The default style transition works in an
  ordinary state and doubles as Burst Break within a valid attack window.
- [Observation | Corroborated | High] Ninja Mist and Samurai Ki Pulse offer
  distinct outcomes after attacks. Ninjutsu has separately tracked availability.

## New genes

- `ACT-1004`, `SYS-2193`, `SYS-2194`, `SYS-2195`.

## New combinations

- None.

## Taxonomy changes

- [Taxonomy Change 563](../../../research/taxonomy-changes/TAXONOMY_CHANGE_563.md).

## Negative results

- [Observation | Corroborated | High] Ninja Mist neither restores spent Ki
  nor purifies a local Yokai Realm pool. `N3-004`.
- [Observation | Corroborated | High] A style switch by itself does not
  establish a successful Burst Break. `N3-002`, `N3-006`.

## Follow-up

- Continue [Selection 075](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_075.md)
  with `GAME-0824`, Snatcher for Sega CD.
