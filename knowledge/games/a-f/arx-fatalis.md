---
game_id: GAME-0821
slug: arx-fatalis
game_title: Arx Fatalis
analysis_status: reviewed
reviewed: 2026-12-02
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-089
    - ACT-106
    - ACT-1003
  system:
    - SYS-2185
    - SYS-2186
  constraint:
    - CON-931
  information:
    - INF-709
  objective:
    - OBJ-402
  time: []
---

# Game: Arx Fatalis

Comparison uses the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Rune identities, button mappings and local lights are parameters of this scope.

## Analysis scope

- Version / ruleset: the original North American commercial Xbox disc,
  DreamCatcher Games, English, December 2003. Disc catalogues identify
  DC-002 and title ID 44430002. Use the original directional magic
  scheme, the teaching corridor below the goblin prison and its first
  Ignite lesson. The capture does not identify the precise disc revision.
- Structured analysis target: PLAT-XBOX in
  `knowledge/platforms/games.json`. The contemporary North American
  shipping announcement identifies the retail product. The developer's
  Xbox diary distinguishes the original magic scheme from Arcade Magic.
- Entry: after the prison trapdoor descent, take control in the lower
  dungeon, before transferring the Aam and Yok rune stones from the corpse.
  The nearby dark corridor and the two still unlearned runes are the starting
  state. The preceding prison escape is preparation outside the scope.
- Primary decision loop: find and transfer the stones, use both through
  the inventory ring to add their rune identities to the Spell Book,
  inspect and memorize the Ignite formula, then enter magic mode.
  Submit Aam and Yok in that order with the directional pad, request
  Ignite, position near the corridor torches and confirm the ready spell.
  Check the local lights and the lesson result.
- Exit: the first successful Ignite lights the adjoining corridor sources
  and the lesson acknowledges the cast, before any precast instruction
  is acted on or the player advances to the elevator.
- Included: local movement and camera, corpse loot transfer, using rune
  items to learn casting components, the displayed recipe and its optional
  visible reference, the original directional input and separate cast
  confirmation, regional light-state change and the teaching result.
- Excluded: the earlier prison escape and character allocations, the
  elevator, subsequent combat, scrolls, precast storage, long-term
  persistence, exact mana debit and ignition radius, Arcade Magic as
  the analysed input route, PC controls, Arx Libertatis and prototypes.
- Potential scoped modules: a cast saved for later use, a separately
  acquired spell beyond the lesson, or the rope-powered elevator room.
- Direct-play status: no own Xbox session or inspection of a physical
  disc. Silent background frames were reviewed. The directional trace
  is attributed by its author to original Xbox 1.5 hardware, with a
  stretched presentation. A later same-author xemu capture confirms
  nearby objects and illumination via Arcade Magic. The latter is
  contextual evidence for the objects, not evidence of directional input.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `AF-001` | DreamCatcher announced shipment of the original Xbox game to North American stores in December 2003. The catalogued retail disc is DC-002. | Observation | Corroborated | High | P1 and S1. Announcement and catalogues date distribution differently, so use the month. |
| `AF-002` | The lower corridor holds a corpse with two separately transferable rune stones. After taking them, using each stone from the inventory ring places that rune in the Spell Book before the lesson's Ignite entry is available. | Observation | Corroborated | High | W1 9:03–9:24; W2 8:10–8:32; S2 opening route and Magic. |
| `AF-003` | Highlighting Ignite in the Spell Book shows Aam followed by Yok. Inspecting the runes provides their directional inputs, and Memorize Spell displays the recipe in the live view while the player enters it. | Observation | Direct | High | W1 9:24–9:45, including the two icons on the book and in the upper-right corner. |
| `AF-004` | The Xbox tutorial enters original magic mode with X and asks for each rune to be recognized in order before the player presses X to request the spell. The supported Aam input is Right, and the Yok input is Down, Right, Up. | Observation | Corroborated | High | W1 9:38–9:56, P2 and S2 Magic. No controller telemetry, invalid-input test or timing window measurement. |
| `AF-005` | Recognition and a cast request produce an Ignite preview with an explicit final Cast or Cancel prompt. The player can reposition while the prompt remains visible. The shown final Cast control is A. | Observation | Direct | High | W1 9:56–10:12, before and after illumination. |
| `AF-006` | The book describes Ignite as affecting flammable sources within a radius. The completed directional cast in the lesson lights a wall torch and a separate floor source together, illuminating the adjacent masonry and opening a success hint. | Observation | Corroborated | High | W1 9:36 and 10:11–10:16; W2 8:46–9:01; S2. No exact radius or distant-source behaviour measured. |
| `AF-007` | The Xbox release has a separate menu-based Arcade Magic route for known spells. Its interface can reach the same ready Ignite state and ignite the lesson's torch without the directional sequence. | Observation | Corroborated | High | P2 and W2 8:25–8:50. This is a separate input mode. |

## Basic data

- Release / origin: Arkane Studios, original Xbox release shipped by
  DreamCatcher in North America. The Windows original predates this disc.
- Puzzle family: FAM-017, ordered dependency sequencing. The transfer,
  learning, ordered recognition, committed cast and room change are
  distinct states with their own prerequisites.
- P1: [contemporary North American ship announcement](https://rpgdot.rpgwatch.com/localhost/rpgdot.rpgwatch.com/httpdocs/index44b5-3.html?hsaction=10077&newsid=24144).
  Preserves the publisher's statement of retail shipment on 22 December.
- P2: [Julien Roby's Xbox development diary, part four](https://rpgdot.rpgwatch.com/localhost/rpgdot.rpgwatch.com/httpdocs/indexbd3c-2.html?ID=764&hsaction=10053&prstyle=1).
  Explains the controller version, original and Arcade Magic inputs and
  the separate inventory ring. The shipped game is established by P1.
- S1: [U.S. original Xbox disc metadata](https://titlescreen.org/release/r2pgjx1t/arx-fatalis)
  and [original Xbox title identifier catalogue](https://www.mobcat.zip/XboxIDs/).
  Used to identify the disc label and title ID, not as a game download.
- S2: [antseezee's Xbox walkthrough](https://gamefaqs.gamespot.com/xbox/914557-arx-fatalis/faqs/28139).
  The opening route and Magic section describe the corpse, learning,
  directional inputs and ignition. The route misspells Yok in one
  place. The separate Magic section and the game spell it Yok.
- W1: [Ermacgerd's original Xbox gameplay](https://www.youtube.com/watch?v=v3C4WVFgZ1g&t=543s).
  Published June 2020. The author names Xbox 1.5 hardware, but the disc
  revision is not identified. Overlay, formula, directional entry,
  ready state and result are visible between 9:03 and 10:16.
- W2: [Ermacgerd's later xemu Xbox longplay](https://www.youtube.com/watch?v=bqjGexqc9dY&t=490s).
  Published July 2026. Repeats the corpse and floor and wall light
  state changes through Arcade Magic, a useful comparison across modes
  but not an independent author or a directional-input verification.
- Claim IDs: `AF-001`–`AF-007`.

## Mechanical decomposition

### Action Genes

- `ACT-008` moves the character and camera from the drop to the corpse,
  and later from the recipe and ready state toward the dark torches.
  `AF-002`, `AF-005`.
- `ACT-089` transfers the two addressed rune objects from the corpse
  into held inventory. Other available loot is irrelevant to Ignite.
  `AF-002`.
- `ACT-106` enters symbolic controller directions while in casting mode.
  Use the string for Aam before the one for Yok. These inputs specify
  glyphs instead of walking the avatar along a path. `AF-004`.
- `ACT-1003` confirms the named ready spell from the live room view.
  Preparation leaves a separate final command with a cancel option.
  `AF-005`.

### System Behaviour Genes

- `SYS-2185` changes a used physical rune item into its known symbol in
  the Spell Book. Pickup makes the stone available to use. The use
  changes the available casting repertoire. `AF-002`, `AF-003`.
- `SYS-2186` lights unlit eligible sources in the spell's local reach and
  changes the surrounding light. The scene exposes an existing wall
  torch and floor source after the cast. `AF-006`.

### Constraint Genes

- `CON-931` accepts the ordered recipe for the named spell using the
  corresponding learned runes. It separates a complete recognized
  entry from a partial sequence or a candidate merely pinned in the
  corner. Exact recognition tolerances and reverse-order outcomes
  are unmeasured. `AF-002`–`AF-005`.

### Information Genes

- `INF-709` exposes both the ordered component recipe and each
  component's input sequence. The memorized reference remains visible
  during directional entry, with luminous tracing and a named ready
  state for cast confirmation. `AF-003`–`AF-005`.

### Objective Genes

- `OBJ-402` credits the local teaching objective after the requested
  spell lights the corridor sources. Opening the book and recognizing
  the spell are intermediate states. The success hint introduces a
  later operation outside this scope. `AF-006`.

### Time Genes

- No independent time gene is established. The camera and room can be
  traversed while Ignite is ready, but the record supplies no timer or
  penalty for waiting during the scoped lesson. `AF-005`.

## Reproducible transitions

| Before | Action | Observed resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Lower dungeon below the trapdoor, unsearched corpse | Move to the body and open Search | The two rune stones appear as loot. Transfer moves them to personal inventory. | Acquisition is a deliberate object operation. | `AF-002` |
| Rune stones carried but unlearned | Select each from the inventory ring and Use | Both rune icons appear in the Spell Book beside the available Ignite entry. | Using an item teaches a component and changes spell availability. | `AF-002`, `AF-003` |
| Ignite available but no current cast | Inspect Ignite and its runes, then memorize the recipe | Aam and Yok appear as a two-component recipe and can stay visible over the room view. | The reference and actual input are distinct. | `AF-003` |
| Dark world view with recipe pinned | Enter magic mode, input Right and then Down, Right, Up, request the spell | The witness shows the separate traced shapes followed by the named Ignite ready state and final Cast or Cancel controls. | Direction strings recognize component symbols; a recognized spell still awaits final application. | `AF-004`, `AF-005` |
| Ignite ready, two local sources still dark | Move within reach and confirm Cast | The wall torch and floor light ignite and the success hint appears. | One regional spell changes existing world objects and settles the teaching step without a locked-door transition. | `AF-005`, `AF-006` |

## Strategic and experiential structure

The lesson starts with a difference between carrying a stone and knowing
its rune. The book connects the spell name to components and controller
operations. It reduces memory load without placing the finished spell
into the room. The separate ready state gives the player a chance to
approach the source or cancel before spending the cast. Lighting shows
where the effect landed, and the next hint confirms the application.
`AF-002`–`AF-006`.

## Replay and variation

To reproduce the original control path, use the directional magic setting
with no learned Aam or Yok yet. The Xbox release's menu path provides a
useful comparison of the same scene with a different input prerequisite.
The exact sensitivity, recognition timeout, revision parity and maximum
number or distance of sources lit have not been determined. `AF-004`–`AF-007`.

## Normalised genome

| Type | Gene IDs |
| --- | --- |
| Action | `ACT-008`, `ACT-089`, `ACT-106`, `ACT-1003` |
| System behaviour | `SYS-2185`, `SYS-2186` |
| Constraint | `CON-931` |
| Information | `INF-709` |
| Objective | `OBJ-402` |
| Time | None |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `820` (`GAME-0001`–`GAME-0820`).
- Exact genome matches: none.
- Tied near matches: `GAME-0756` — Flashback (`2 / 13 = 0.153846`).
- Supported combination subsets: none.
- Scan date: 2026-12-02.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0756` — Flashback | `ACT-008` and `ACT-089`. Both involve local avatar movement and taking an addressed item into inventory. | Flashback uses a stepped descent to reach the Holocube and view its recorded briefing. Arx Fatalis turns held components into a learned alphabet and uses a recognized recipe to apply a separate world effect. | Near, `0.153846` |

## Taxonomy impact

[Taxonomy Change 561](../../../research/taxonomy-changes/TAXONOMY_CHANGE_561.md)
separates learned runes, recognition, application, readable recipe and
lit-room teaching success. Three active definitions are reused.

## Adjacent systems and history

The developer redesigned the interface for the controller and added the
menu-based alternative. The present record uses the original directional
scheme. Both paths were commercially shipped, and the latter is a useful
counterexample to treating directional entry as universal across settings.
`AF-007`.

## Delta summary

## New facts

- [Observation | Corroborated | High] A looted rune is used to teach
  a reusable component. A formula can then be shown without executing it.
- [Observation | Corroborated | High] A recognized local ignition spell
  offers a separate confirmation, then lights existing eligible sources
  and credits the instruction after the room changes.

## New genes

- `ACT-1003`, `CON-931`, `INF-709`, `OBJ-402`, `SYS-2185`, `SYS-2186`.

## New combinations

- None.

## Taxonomy changes

- [Taxonomy Change 561](../../../research/taxonomy-changes/TAXONOMY_CHANGE_561.md).

## Negative results

- [Observation | Corroborated | High] The menu-driven Xbox path cannot
  prove the original directional entry sequence. The original Xbox
  directional capture and its on-screen tutorial support that boundary.
- [Observation | Direct | High] The first cast lights local sources. No
  physical seal opens in this observed lesson, and the later elevator has
  its own separately documented prerequisite.

## Follow-up

- Continue [Selection 074](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_074.md)
  with the commercial PS5 version of Wanderstop.
