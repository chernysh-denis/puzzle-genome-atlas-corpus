---
game_id: GAME-0965
slug: soul-blazer
game_title: "Soul Blazer"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
  system:
    - SYS-2413
    - SYS-2414
  constraint: []
  information:
    - INF-179
  objective:
    - OBJ-029
  time:
    - TIM-003
---

# Game: Soul Blazer — Seal a lair to restore the old woman's house

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Six enemies emerge from a floor lair. Defeating its last monster
makes the floor tile green. Physically entering that tile seals the
lair and restores an old woman and her house in Grass Valley.

## Analysis scope

- Version / ruleset: the original full 1992 North American English
  Super Nintendo cartridge `SNS-SO-USA`, `PLAT-SUPER-NINTENDO`.
  First visit to Underground Castle west, in Grass Valley. The
  selected encounter is the second lair after the entrance.
- Entry: acquire and equip Sword of Life in the earlier Trial Room.
  In Underground Castle west, clear and step onto the first lair to
  open the passage through the wooden barrier. Start the analysed
  loop at the next flashing floor lair to its east. The old woman's
  house is still absent from the relevant part of the village.
- Primary decision loop: move the hero and press B for the sword
  swing when an emerging Cherry Head is within reach. Stay near
  the lair so its remaining monsters can emerge. Defeat all six
  assigned monsters and wait for the tile to turn green. Walk onto
  the green tile to seal it and trigger the linked restoration.
- Exit: the village cutaway shows the old woman's release and the
  appearance of her red-roofed house. Control returns to the same
  dungeon by the spent lair. Stop before any later lair or the
  conversation inside her house.
- Included: live movement and sword range, finite source-specific
  roster, the green readiness state, separate entry activation,
  world-state restoration and return to the dungeon.
- Excluded: a full Trial Room analysis, selecting equipment or using
  magic after entry, quest XP optimisation, unrelated respawning
  enemies, healing and later dialogue, and clearing the whole castle.
- Direct-play status: no independent cartridge session. The manual
  and two walkthroughs corroborate the rules and local destination.
  An English NTSC recording shows the encounter, green tile, cutaway
  and return; recording hardware and exact frame timing were not
  independently verified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SBL-001 | Quintet's North American English Super Nintendo cartridge was published by Enix America in 1992. Retail identification is SNS-SO-USA. | Confirmed | Corroborated | High | P1, S1, S2 |
| SBL-002 | The Sword of Life can defeat the Cherry Heads in live local melee. B swings; a hit requires contact within the swing's reach. | Confirmed | Corroborated | High | P1, S3, S4 |
| SBL-003 | The first lair opens the eastern way. The next lair supplies six Cherry Heads. Defeating the assigned group changes the second lair into a green floor tile. | Confirmed | Corroborated | High | P1, S3, S4, S5 |
| SBL-004 | Exhausting the group makes the tile ready. Stepping onto it is a separate action that seals the lair. | Confirmed | Corroborated | High | P1, S3, S4, S5 |
| SBL-005 | The sealed second lair releases the village chief's wife, shown as an old woman, and restores her house in Grass Valley. The cutaway returns the player to the dungeon beside the spent lair. | Confirmed | Corroborated | High | S3, S4, S5 |

## Basic data

- Release / origin: Quintet and Enix America, original 1992 North
  American cartridge. The year and cartridge ID are stable across
  the records used here. Public databases differ on the month;
  the scoped edition does not depend on a more precise date.
- Mechanical family: `FAM-017`, dependency chains. Clearance arms
  the source's floor trigger. Contact then produces a different
  persistent result in the settlement.
- Primary sources:
  - **P1** [Enix instruction booklet, SNS-SO-USA](https://www.gamesdatabase.org/Media/SYSTEM/Nintendo_SNES/Manual/formated/Soul_Blazer_-_1992_-_Enix_Corporation.pdf).
    Rules and monster sections describe the change to green, entry
    onto the new tile and finite lair enemies. The sword section
    gives the ordinary swing and its reach. The [preserved text](https://world-of-nintendo.com/manuals/super_nes/soul_blazer.shtml)
    provides a second readable form of the same booklet.
- Secondary sources:
  - **S1** [SNES Central cartridge, PCB and box record](https://snescentral.com/article.php?id=0620),
    Japanese and US names and the regular North American label.
  - **S2** [GameFAQs release record](https://gamefaqs.gamespot.com/snes/588673-soul-blazer/data),
    developer, US publisher and product ID.
  - **S3** [Terrafire's Underground Castle west account](https://gamefaqs.gamespot.com/snes/588673-soul-blazer/faqs/41803),
    two six-enemy lairs, the fence, the old woman and the house.
  - **S4** [LongplayArchive's English NTSC recording](https://www.youtube.com/watch?v=ltUq6qQ6tJ0&t=319s).
    The first tile is green at 5:20. The second lair is active beyond
    the logs by 5:26. The combat at 5:38 precedes a green tile and
    removal effect at 5:39. The cutaway shows the release and the
    red-roofed house at 5:44–5:52. The dungeon is visible again at 5:56.
  - **S5** [RPGClassics' Grass Valley walkthrough](https://shrines.rpgclassics.com/snes/sb/textwalkthrough.shtml)
    and [Mike's RPG Center](https://mikesrpgcenter.com/soulblazer/walkthrough.html),
    the distinct effects of the first two lairs and the identity of
    the resident. RPGClassics calls these enemies Goblins.
- Claim IDs: SBL-001–SBL-005.

## Mechanical decomposition

### Action Genes

- `ACT-008`: navigate the controlled hero through the opening
  in the logs, into sword reach, and finally onto the green tile.
- `ACT-161`: bring the Sword of Life within reach of an active
  Cherry Head and commit the ordinary B-button swing.
- Claim IDs: SBL-002–SBL-004.

### System Behaviour Genes

- `SYS-2413`: the addressed lair emits a finite roster. After
  the final monster from that source is defeated, the lair
  becomes an armed floor tile.
- `SYS-2414`: physical entry on the armed tile exhausts that
  lair and commits its authored restoration to the village.
  The restoration is shown by a cutaway before dungeon control resumes.
- Claim IDs: SBL-003–SBL-005.

### Information Genes

- `INF-179`: the visible field exposes the logs, current enemies
  and their source. The lair's green state makes the new action
  legible after the last enemy dies.
- Claim IDs: SBL-003, SBL-004.

### Objective Genes

- `OBJ-029`: defeat the six hostiles belonging to this lair
  while the hero survives. This settles the encounter and
  makes the restoration step available.
- Claim IDs: SBL-002–SBL-004.

### Time Genes

- `TIM-003`: the lair releases enemies and they move while the
  hero can reposition and swing. The approach and sword inputs
  occur in the live encounter.
- Claim IDs: SBL-002, SBL-003.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The first lair's gate is open and the protagonist has the Sword of Life | Move east through the fence gap toward the second floor source | The next Cherry Heads appear from the selected lair | SBL-002, SBL-003 |
| The source still has required enemies | Position within swing range and defeat the emerging Cherry Heads | The source remains active until its own roster is exhausted | SBL-002, SBL-003 |
| The final Cherry Head is defeated and the hero is still outside the tile | Wait for the indicator change | The floor tile turns green. The house restoration is still pending | SBL-003, SBL-004 |
| Green tile is armed | Step onto the tile | The game registers the seal and cuts to Grass Valley | SBL-004, SBL-005 |
| The village cutaway begins | Advance its acknowledgement | An old woman is released and her house appears. The hero resumes in the dungeon beside the spent source | SBL-005 |

## Strategic and experiential structure

Victory supplies access to an operation rather than directly
changing the village. The source's colour shows when it can be
used. The preceding lair illustrates a different authored result:
it clears a gap in the same dungeon, while this one reconstructs
a home in another map.

## Replay and variation

Keep enough space to avoid body contact and use the blade's reach
as each monster approaches from the source. Waiting clear of the
new green tile preserves the choice to activate it. The cutaway
does not give the hero an opportunity to move about the village;
it shows the restoration and returns to the recorded dungeon spot.
The booklet contrasts finite lair rosters with enemies that are not
bound to a lair, so a kill elsewhere does not satisfy this roster.

## Adjacent systems and history

The resident can be visited separately later. The Trial Room's
magician release and the many other dungeon lairs use related
structures with different linked results. The later bridge, mill
and elevator dependencies are beyond this one release.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-161 | Move directly and strike reachable enemies |
| System Behaviour | SYS-2413, SYS-2414 | Exhaust a local monster roster, then step on the armed tile to restore a remote home |
| Information | INF-179 | Read current enemies, geometry and the change to green |
| Objective | OBJ-029 | Defeat the finite encounter group |
| Time | TIM-003 | Move and fight while the lair and enemies advance |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `964` (`GAME-0001`–`GAME-0964`).
- Exact genome matches: none.
- Tied near matches: `GAME-0921` — Jet Force Gemini (`4 / 11 = 0.363636`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Jet Force Gemini (GAME-0921)](../g-l/jet-force-gemini.md) | ACT-008, ACT-161, INF-179, TIM-003 | Both use visible terrain and live direct attacks to resolve a local encounter. Jet Force Gemini requires reaching a surviving Tribal directly; the door unlock remains a separate threshold. Soul Blazer changes a source tile to a trigger after the assigned group is exhausted, and contact restores the resident and home in another map. | Near, `0.363636`. |

## Taxonomy impact

- Add `SYS-2413` and `SYS-2414`; reuse five existing genes.
  See [Taxonomy Change 701](../../../research/taxonomy-changes/TAXONOMY_CHANGE_701.md).
- Record finite source depletion and the contact-booked restoration
  separately so a ready seal is not treated as a used seal.
- No supported combination subset.

## Negative results

- No general fixed time or required pickup settles the lair.
- The last enemy defeat does not itself restore the village.
- Merely watching the house does not mean the conversation with
  the old woman or the region's boss is complete.

## Delta summary

Fight a counted group, then trigger the authored reward by entering
the source. This specific seal persists and restores a building and
resident on a different map.

## New facts

- [Confirmed | Corroborated | High] The second lair has six assigned
  enemies and a separate green ready state (SBL-003, SBL-004).
- [Confirmed | Corroborated | High] The contact trigger restores the
  old woman and her house before dungeon play resumes (SBL-005).

## New genes

- [Observation | Corroborated | High] `SYS-2413`, exhaust a finite
  roster to arm its floor source.
- [Observation | Corroborated | High] `SYS-2414`, step onto a spent
  enemy source to restore its linked presence on another map.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_701` adds
  two distinctions and records five reuses.

## New questions

- Which unsealed lairs retain readiness if a player leaves only
  after defeating their last enemy?
