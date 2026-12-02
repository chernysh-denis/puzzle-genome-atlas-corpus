---
game_id: GAME-0812
slug: absolum
game_title: Absolum
analysis_status: reviewed
reviewed: 2026-12-02
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-140
    - ACT-161
    - ACT-190
    - ACT-223
  system:
    - SYS-467
    - SYS-915
    - SYS-2173
    - SYS-2174
    - SYS-2175
  constraint:
    - CON-269
  information:
    - INF-119
    - INF-142
    - INF-701
  objective:
    - OBJ-029
  time:
    - TIM-003
---

# Game: Absolum — Roncevalles cavern and prisoner convoy

## Analysis scope

- Version / ruleset: commercial PlayStation 4 base game, PlayStation
  Store concept 10014070, released October 9, 2025. Follow Galandra's
  solo prologue with Karl present as the story companion. The attributed
  PS4 recordings are from the release window and May 2026 respectively.
  Their installed executable revisions are unknown. Shared sequence and
  action boundaries are used without equating patches, exact values or
  accessibility configurations.
- Entry and exit: begin on the blue cavern ledge in the Pass of
  Roncevalles, Grandery, above the first Clutshroom group. Follow the
  Mana lesson, the first Exiled at the cave mouth and the convoy atop
  the burning plateau. Stop when the last Exiled is gone, Mother's
  capsule is empty and the rightward route resumes, before the next
  Crimson Order confrontation.
- Primary decision loop: line up on the combat plane and land strikes
  or a Skill to build Mana. Spend a ready charge on Arcana when the
  enemies are in reach. Read the red shot and time either a Deflect
  dash or a Skill that meets the shot for a return. Use a compatible
  Skill on a fallen foe to reopen follow-up hits. At the convoy, bind
  one Ritual and clear the local attackers to advance the rescue.
- Completion: clear the required local group to trigger the prison
  scene and continue. Taking an uncovered hit can cost health. The
  reviewed route does not isolate local death, restart or the following
  Crimson Wizard's result.
- Included: direct movement and strike, Mana from hits, Arcana cost,
  hit-count feedback and named reactions, Exiled projectile response,
  the downed-target opening, the one-Ritual choice and local clearance.
- Excluded: the earlier character-selection or initial ledge tutorial,
  alternate heroes' full kits, the boss after the convoy, cooperative
  input, exact damage or frames, a global chart of clashable moves,
  later branches, persistent upgrades, demo and post-prologue systems.
- Direct-play status: no own console session, build inspection or
  controller capture. Firsthand PS4 recordings and two additional
  retail recordings were reviewed through silent background frames.
  Published material confirms the product and general combat premise.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| AB-001 | Absolum shipped commercially on PS4 on October 9, 2025. The observed prologue is the Pass of Roncevalles. | Observation | Corroborated | High | P1, P2, W1, W2, W3 |
| AB-002 | Landed attacks charge Mana. A ready charge allows an Arcana cast, which spends a charge while adding contacts within the running sequence. | Observation | Corroborated | High | P3, W1, W2, W3 |
| AB-003 | The cave-mouth Exiled telegraphs a red shot. A timed dash can resolve as Deflect. A compatible Skill hitting an incoming spell can reflect that same projectile as a separate counter. | Observation | Corroborated | High | P3, W1, W2, W4 |
| AB-004 | A compatible Skill hitting a fallen opponent registers a Tech hit and can return the target to a hittable follow-up. | Observation | Corroborated | High | W2, W4 |
| AB-005 | At the captive's capsule the tutorial presents a choice of one Ritual. Fiery Arcana is described as adding a revolving fire effect to a subsequent cast. The Ritual choice is distinct from casting. | Observation | Corroborated | High | W2, W3 |
| AB-006 | After the convoy attackers are defeated, a separate story event leaves the capsule empty and movement through the route resumes. The two observed completions have different combat tallies. | Observation | Corroborated | High | W2, W3 |
| AB-007 | The HUD exposes health, charge and current build separately from the rising hit count, named responses and later grade. The guide shows a different melee Clash case away from the convoy. | Observation | Corroborated | High | W1, W2, W3, W4 |

## Basic data

- Developers: Dotemu, Guard Crush Games and Supamonks. Publisher: Dotemu.
- Analysis platform: `PLAT-PLAYSTATION-4`, PlayStation Store base title.
  English PS4 sequence with a Spanish-language PS4 release witness.
- Family: tactical forecast and counterplay (`FAM-009`).

### Sources and limits

- P1 — [PlayStation Store product](https://store.playstation.com/en-us/concept/10014070).
  Lists the PS4 base title and release date. The concept also contains
  PS5; that SKU does not define the analysis rules.
- P2 — [Dotemu's dated gameplay announcement](https://www.dotemu.com/absolum-gameplay-trailer-shows-brawler-genre-evolution/).
  Identifies the team and confirms October 9, 2025 PS4 availability.
- P3 — [Official gameplay description](https://playabsolum.com/).
  Distinguishes combo chains, spells and magical counters. It does not
  give exact hit timing, costs or reflected damage.
- W1 — [Game Effect MX's release-day PS4 review](https://www.youtube.com/watch?v=Q_hoqAWekJM&t=100s),
  October 9, 2025. At 1:41–1:49 the blue cavern shows Galandra's growing
  hit sequence, the large Arcana sweep and Karl's response. At
  1:52–1:55 it shows the red projectile in the Deflect lesson.
  The footage is edited, so it does not establish one uninterrupted
  path or identify the installed PS4 version.
- W2 — [ChronoCache's continuous PS4 prologue](https://www.youtube.com/watch?v=vc2GVj5110Y&t=187s),
  May 30, 2026. At 3:08–3:22 landed strikes raise both the counter and
  the blue reserve. At 3:34–3:36 the Arcana prompt is followed by a
  sweep, 5 to 17 hits and the blue charge being spent. At 4:02–4:04.25
  the red shot travels left; the dash shows Deflect and the shot is
  gone. At 4:14–4:15 the Exiled sequence shows Tech hit. At
  5:25–5:31 the scene offers one Ritual, with Fiery Arcana's description
  visible. At 5:35–6:10 the convoy wave plays out. At 6:10–6:20
  Mother is present, then the capsule is empty and the party moves
  right. The footage is later than launch and does not show a build ID.
- W3 — [NeatPick's publisher-supplied full retail playthrough](https://www.youtube.com/watch?v=47b62MFt6fs&t=165s),
  October 9, 2025. Karl is selected and Galandra is the companion.
  At 2:45–3:05 the cavern combat ends after Arcana. At 3:13–3:37
  the first Exiled is settled and the route continues. At 4:40–5:08
  the rescue sequence offers a Fire Ritual before Exiled appear.
  At 5:39–5:55 Mother's dialogue and empty capsule precede the next
  encounter. Use this witness for shared structure, not for Galandra's
  numerical values, input device or installed PS4 version.
- W4 — [Firsthand technique demonstration with convoy footage](https://www.youtube.com/watch?v=ZpPo4v4uvTU&t=31s),
  January 19, 2026. At 0:08–0:13 a Skill reaches a fallen Exiled.
  At 0:31.7–0:36.0 Galandra meets the convoy spell with a Skill and
  the attack-contact effects accompany the projectile return.
  The separate forest clip at 0:15–0:22 depicts a melee Clash and
  follow-up. It is context, not evidence that the convoy requires
  a melee Clash. The device and patch are unspecified.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Reposition across the floor to align a strike, evade the
  shot path and move right after the scene. AB-003, AB-006.
- `ACT-140` — Bind one of the offered Fire Rituals after reaching the
  capsule. AB-005.
- `ACT-161` — Face the reachable Clutshroom or Exiled and land a
  direct sword strike. AB-002–AB-004.
- `ACT-190` — Commit a Skill or spend Mana to activate Arcana.
  AB-002–AB-004.
- `ACT-223` — Time the Deflect dash in the red shot's approach.
  AB-003.

### System Behaviour Genes

- `SYS-467` — Apply the bound Fire Ritual to its declared action.
  The Fiery Arcana card identifies the cast-triggered flame ring.
  AB-005.
- `SYS-915` — Local clearance releases further traversal after the
  authored battle and story handoff. AB-006.
- `SYS-2173` — Convert confirmed attack hits into Mana and debit a
  ready charge on a cast. AB-002.
- `SYS-2174` — Resolve overlap between a qualifying active attack and
  the incoming projectile by returning the projectile as a counter.
  AB-003.
- `SYS-2175` — Hit a downed opponent with an eligible Skill and reopen
  a follow-up opportunity. AB-004.

### Constraint Genes

- `CON-269` — Cast Arcana when a charge is available. Ordinary
  strikes remain available before the charge is built. AB-002.

### Information Genes

- `INF-119` — Read health, blue charge and selected Ritual separately.
  AB-002, AB-005, AB-007.
- `INF-142` — The Exiled's wind-up and the moving red light show
  when the projectile is approaching. AB-003.
- `INF-701` — Read the growing hit count and named Deflect or
  Tech hit notices. A later grade settles the displayed chain.
  AB-007.

### Objective Genes

- `OBJ-029` — Clear the finite wave beside the capsule to resolve
  the local rescue route. AB-006.

### Time Genes

- `TIM-003` — Attack sequences and enemy shots advance in live
  time while movement and suitable responses remain available.
  The authored tutorial instructions can pause the demonstration.
  AB-002–AB-004.

## Reproducible transitions

| Current state | Operation | Next state or check | Evidence |
| --- | --- | --- | --- |
| Galandra is above the first cavern group without a visible ready charge. | Drop into melee and land direct strikes. | The hit counter grows and successful attacks fill Mana. | AB-002, W2 3:08–3:22 |
| Mana is ready as the Clutshrooms bunch. | Cast Arcana into the live sequence. | A full-charge segment is spent while several hits register. The count grows from 5 to 17 in this trace. | AB-002, W2 3:34–3:36 |
| An Exiled winds up and sends a red shot through the cave mouth. | Time the dash as the shot arrives. | Deflect appears. A separate counter with a Skill at projectile contact is demonstrated at the convoy. | AB-003, W2 4:02–4:04.25, W4 0:31.7–0:36.0 |
| A struck target is lying on the floor. | Use a compatible Skill to hit it again. | The contact displays Tech hit and offers further hits in the same combat. | AB-004, W2 4:14–4:15, W4 0:08–0:13 |
| Mother is visible inside the capsule and two Fire Rituals are offered. | Inspect the trigger and bind one. | The chosen effect joins the build; the local Exiled encounter proceeds. | AB-005, W2 5:25–5:35 |
| Exiled remain around the capsule. | Defeat the final group and allow the story handoff. | Mother is no longer inside the capsule and the party continues right. | AB-006, W2 6:10–6:20, W3 5:39–5:55 |

## Strategic and experiential structure

The player can accumulate Mana by continuing a strike sequence and commit
it before a moving target escapes the current attack lane. A downed
opponent may still admit pressure through the right Skill. As a spell
approaches, a Deflect and an offensive projectile return use different
inputs and lead to different outcomes. Ground position and the current
attack matter because the enemy's shot continues while the player acts.
The Ritual can change a later cast without making that cast a universal
requirement for the rescue.

## Replay and variation

The two continuous runs agree on the sequence. They vary by selected hero,
recording period and combat sequence length. The release-day PS4 excerpt
supports the same Galandra attack and reactive lesson. Hit counts and
available resources are states of the observed runs. No item roll,
precise counter frame or guarantee of successful defence is inferred.

## Adjacent systems and history

The later Crimson Wizard fight and the transition to Uchawi's Hearth are
outside the rescue. Additional characters, ritual recipes, overpressure
and later route permutations require their own evidence. [Developer
update notes](https://steamcommunity.com/app/1904480/announcements/) record
later balance and clash changes. No compatibility assumption is made for
every patch or edition.

## Normalised genome

| Type | Genes |
| --- | --- |
| Action | `ACT-008`, `ACT-140`, `ACT-161`, `ACT-190`, `ACT-223` |
| System behaviour | `SYS-467`, `SYS-915`, `SYS-2173`, `SYS-2174`, `SYS-2175` |
| Constraint | `CON-269` |
| Information | `INF-119`, `INF-142`, `INF-701` |
| Objective | `OBJ-029` |
| Time | `TIM-003` |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `811` (`GAME-0001`–`GAME-0811`).
- Exact genome matches: none.
- Tied near matches: `GAME-0750` — Prince of Persia: The Lost Crown (`8 / 23 = 0.347826`).
- Supported combination subsets: none.
- Scan date: 2026-12-02.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0750` — Prince of Persia: The Lost Crown | Both use direct movement, timed defence, live attack and health cues, active skills and finite combat clearance. | Sargon's marked parry itself deals counter damage to the general. Galandra can meet a spell with a Skill to return the projectile, spend Mana built by hits, and bind one effect before clearing the convoy. | Near, `8 / 23 = 0.347826` |

## Taxonomy impact

- Reuse twelve definitions and add four. Separate Mana gained on hit,
  projectile return by an attack, downed-target follow-up and readable
  hit-chain feedback. Prior signatures and combinations remain intact.

## Delta summary

## New facts

- [Observation | Corroborated | High] A timed dash and a Skill can
  answer the Exiled projectile in distinct ways. Arcana charge
  and the current hit count are separate state.
- [Observation | Corroborated | High] The single Ritual selection
  and final hostile clearance precede the local story handoff.

## New genes

- `INF-701`, `SYS-2173`, `SYS-2174`, `SYS-2175`.

## New combinations

- None supported by the verified combination scan.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_552` records
  the distinction between hitting a shot and parrying its caster,
  and between a combo display and the resource funding Arcana.

## Negative results

- [Observation | Limited | High] Exact clash frames, hit-count cash-out
  formulae and binary parity among the recordings were not established.
- [Observation | Limited | High] One reflected shot does not establish
  immunity to ranged attacks, a guaranteed hit on the caster, or
  equivalent behavior for all Arcana.

## Follow-up

- Continue [Selection 073](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_073.md)
  with Excitebike 64 on Nintendo 64.
