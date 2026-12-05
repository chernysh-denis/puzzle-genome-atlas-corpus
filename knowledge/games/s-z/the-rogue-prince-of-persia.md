---
game_id: GAME-0829
slug: the-rogue-prince-of-persia
game_title: The Rogue Prince of Persia
analysis_status: reviewed
reviewed: 2026-12-03
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-1007
  system:
    - SYS-2199
  constraint:
    - CON-936
  information:
    - INF-375
  objective:
    - OBJ-164
  time: []
---

# Game: The Rogue Prince of Persia

Use the [canonical vocabulary and comparison rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).

## Analysis scope

- Version / ruleset: the English commercial Xbox Series X|S 1.0
  release generation, launched August 20, 2025. The launch-window Xbox
  Series X capture shows build label `V1.0.1: c3ffdb73d` in the
  lower-left corner of the aura lesson. This is the on-screen
  game label. The Xbox package identity and installed data are
  unverified. The store product is 9P7M1VCXKQVD.
- Structured target: PLAT-XBOX-SERIES. Use the controller layout and
  launch-window Zagros prologue evidenced by the recording.
- Entry: first visit to Zagros Village, after obtaining a weapon
  and ranged tool. Start on the approach to the protective-aura lesson.
  A loose rock sits before a spike pit and a protected enemy occupies
  the far ledge. The nearby raised ledges and later bridge remain ahead.
- Primary decision loop: read the blue aura cue before closing on
  the protected enemy. Face the rock and kick it toward the enemy
  across the spikes. When its impact clears the protection, cross the gap,
  strike the exposed enemy and continue along the ledges. Use the
  backing wall to gain height toward the bridge and fight through
  the remaining witnessed encounters. Advance past Paachi and
  interact with the named exit.
- Exit: accept the Ruined Aqueduct exit. Loading progresses from
  Zagros Village to Ruined Aqueduct, and the Prince appears on the
  aqueduct's first platform with his equipment and gold. Stop there.
- Included: the authored aura lesson and rock, the pit crossing,
  direct attacks after impact, wall-supported movement in the
  following route and one confirmed biome transition.
- Excluded: combat before the aura setup, analytics and cloud-save
  behavior, equipment acquisition and tool energy rules, the first
  hours' later rework, other regions and platforms, alternate
  exits, biome generation, repeat-run death, boss battles and
  medallion synergies.
- Potential scoped modules: an early vault behind an attacking foe,
  tool energy recovery on melee hits and a separate death-to-Oasis loop.
- Direct-play status: no owned Xbox session, installed-package
  inspection or physical input trace. Launch-window Xbox Series X
  footage was reviewed as silent frames in the background. The
  visible version label identifies the game build shown in the
  recording. Publisher and developer material corroborate the 1.0
  boundary and the mechanics, with later versions kept outside.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `RPP-001` | The commercial 1.0 generation reached Xbox Series X&#124;S on August 20, 2025. The August 23 Xbox Series X recording shows `V1.0.1: c3ffdb73d`. | Observation | Corroborated | High | P1, P2, P3, W1 at 9:33. |
| `RPP-002` | The authored lesson identifies blue protective aura, resistance to usual attacks and immunity to a direct kick. It teaches kicking an eligible prop or unprotected enemy into that defence. | Observation | Direct | High | W1 9:31–9:38, both tutorial panels. P2 describes the prop-independent kick and collision concept. |
| `RPP-003` | The kick sends the loose rock ahead of the Prince over the pit. On contact, the target flashes and the blue protection gives way to the exposed enemy. The player has yet to cross and begin melee. | Observation | Corroborated | High | W1 9:38.4–9:40.2, P2. |
| `RPP-004` | The Prince crosses the spike pit after the rock and strikes the exposed enemy at close range. Visible attack effects and defeat confirmation distinguish this follow-up from the earlier aura impact. | Observation | Corroborated | High | W1 9:40–9:42.5, P2. No universal kill count is claimed. |
| `RPP-005` | The Prince can use an eligible wall behind the movement plane to move while airborne. A backing wall supports the ascent to the bridge on the selected path. | Observation | Corroborated | High | P2, P4, W1 earlier movement instruction around 3:39–3:50 and approach to the bridge around 9:48.8–9:49.6. |
| `RPP-006` | After the conversation near the rightward exit, the visible Ruined Aqueduct prompt leads to the next area and retains the witnessed equipment and gold. | Observation | Direct | High | W1 10:57–11:02 and 11:08–11:19. Dismissing a cloud-sync error allows the arrival to be seen. Persistence is out of scope. |

## Basic data

- Origin: Evil Empire and Ubisoft.
- Families: FAM-007 for using a freestanding object to break the aura
  through contact and FAM-009 for selecting position and attack form
  against an enemy with a readable defence.
- P1: [Xbox store product and console availability](https://www.xbox.com/en-US/games/store/the-rogue-prince-of-persia/9P7M1VCXKQVD)
  and [Ubisoft's 1.0 console release announcement](https://newsroom.ubisoft-press.com/the-rogue-prince-of-persia-version-10-ist-jetzt-fur-pc-und-konsole-verfugbar).
- P2: [Evil Empire's Xbox launch guide](https://news.xbox.com/en-us/2025/08/20/the-rogue-prince-of-persia-surprise-release-starting-tips/).
  The author identifies the wall run and situational kick effects,
  including hitting one enemy with another.
- P3: [Ubisoft's August 20 commercial release bulletin](https://news.ubisoft.com/en-gb/article/6WGOcXVetzia8X0l129DHC/the-rogue-prince-of-persia-available-now-on-consoles-and-pc).
  It independently identifies the Xbox launch and the role of
  wall-supported movement in positioning for kicks and strikes.
- P4: [Ubisoft's interview on background-wall traversal](https://news.ubisoft.com/en-us/article/50BEgIWDER8qtc0tD3N26h).
  The game director identifies the background wall as a support
  for horizontal or upward running. This earlier account describes
  the design. W1 corroborates it on the console release.
- P5: [Evil Empire's post-release update announcements](https://steamcommunity.com/app/2717880/announcements/).
  The studio describes changes to pacing and early-biome traversal
  after the target release. Exact current console parity is untested.
- W1: [The8Bittheater's August 23 Xbox Series X prologue capture](https://www.youtube.com/watch?v=r9-IfC-FK8g&t=568s).
  Silent frames around 9:31–9:38 show the two protective-aura panels.
  From 9:38–9:43 the launched rock crosses the gap ahead of the
  Prince and the exposed enemy is defeated. The route through the
  ledges and dialogue ends at the visible Ruined Aqueduct exit.
  The destination is confirmed by the loading title and game view.

## Mechanical decomposition

### Action Genes

- `ACT-008` directly moves the Prince across the ledges and over
  the spike pit. The player stays in control through jumps and
  changes in height. `RPP-004`, `RPP-005`.
- `ACT-161` applies deliberate close-range weapon strikes against
  the exposed guard after landing on its ledge. `RPP-004`.
- `ACT-1007` gives the kick its own target and outcome. Stand
  near the loose rock, face the opposing edge and kick. The
  rock continues toward the guard while the Prince remains on
  the near side. `RPP-002`, `RPP-003`.

### System Genes

- `SYS-2199` uses an eligible backing wall as support for directed
  airborne running. This makes a reachable height beside a bridge
  accessible through movement along the backing plane. The earlier
  endpoint jump instruction supplies the context for the movement.
  `RPP-005`.

### Constraint Genes

- `CON-936` makes the visible aura resist normal attacks and
  reject the direct kick. A kicked independent object can break
  it on contact and expose the target to follow-up. The authored
  lesson also describes launching an unprotected enemy. The
  playable example here uses a rock. `RPP-002`, `RPP-003`.

### Information Genes

- `INF-375` shows the blue protective layer above the enemy and
  distinguishes it from remaining ordinary health. The tutorial
  identifies the protection's type before commitment. The red
  bar after impact makes the change in follow-up readable.
  `RPP-002`, `RPP-003`.

### Objective Genes

- `OBJ-164` describes continuing through the named exit to a new
  region while eligible carried run state remains visible. The
  observed route includes combat before the exit, with no
  universal enemy quota inferred. `RPP-006`.

### Time Genes

- Combat and movement update live. The evidence does not put a
  separate timer or time threshold on this packet's decisions.

## Reproducible transitions

| Before | Action | Observed or documented resolution | What it establishes | Claim ID |
| --- | --- | --- | --- | --- |
| Rock on the near edge, protected guard on the far edge | Approach until the two lesson panels appear | The lesson identifies the blue aura and collision counter | Advance notice of different attack eligibility | `RPP-002` |
| Guard protected across the spike gap | Face the rock and use the displayed kick | The loose rock travels independently over the spikes | Indirect attack from the near side | `RPP-003` |
| Rock intersects the protected guard | Observe the impact before taking off | The blue protection clears and the guard remains on the landing ledge | Separation of protection and remaining vitality | `RPP-003` |
| Exposed guard across the gap | Jump to the far ledge and commit close weapon strikes | The guard is defeated there | Distinct close-range follow-up | `RPP-004` |
| Approach below and left of the raised bridge | Ascend along supporting wall geometry and continue through the bridge encounters | The Prince gains the bridge's height and proceeds right | Backing-plane traversal under live conditions | `RPP-005` |
| Dialogue by the visible exit completed | Interact at Ruined Aqueduct | The destination loads with equipment and the 467 gold visible before and after | Retained state across the biome exit | `RPP-006` |

## Strategic and experiential structure

The loose rock allows the player to solve the defensive layer from
the safer side of the gap. The target then becomes an ordinary
melee problem on the landing ledge. Supporting walls and changes
in height determine how the Prince reaches later opponents. The
exit commits the run to the next biome after the selected route.

## Replay and variation

- Fixed in the launch-window witness: rock, spike gap, first
  protected guard, bridge approach and named exit.
- Variable: exact position before the kick, jump trajectory and
  timing or direction of strikes after the aura clears.
- The footage does not test every collision, bypass routes or a
  requirement to defeat every guard before using the exit.

## Normalised genome

| Type | Codes | Key parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161`, `ACT-1007` | controlled crossing, direct weapon strike and directional kick of an eligible loose body |
| System | `SYS-2199` | compatible backing surface, directed airborne travel and departure |
| Constraint | `CON-936` | protected target, attack class and protection-clearing impact |
| Information | `INF-375` | blue aura cue and exposed vitality display |
| Objective | `OBJ-164` | named biome exit, arrival and retained equipment and currency |
| Time | — | no distinct admitted timing mechanic |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `828` (`GAME-0001`–`GAME-0828`).
- Exact genome matches: none.
- Tied near matches: `GAME-0759` — Shadow Gambit: The Cursed Crew (`2 / 10 = 0.200000`).
- Supported combination subsets: none.
- Scan date: 2026-12-03.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0759` — Shadow Gambit: The Cursed Crew | `ACT-008`, `ACT-161`: directly position the controlled character and strike a reachable hostile. | Shadow Gambit's scoped lesson checks Blink's addressed guard and carries Afia to its raised position with the strike. The Prince first sends a rock over the hazard, then crosses to attack and takes a separate biome exit. | Near, `0.200000` |

## Taxonomy impact

Reuse four definitions and admit three. Distinguish the player's
kick, the enemy's remaining protection and travel supported by
geometry behind the movement plane. See
[TAXONOMY_CHANGE_569](../../../research/taxonomy-changes/TAXONOMY_CHANGE_569.md).

## Adjacent systems and history

Evil Empire continued to develop the first hour after the 2025
commercial release. The retained sample comes from the earlier
console build label in W1. Later mandatory wall-running sections
and altered biome pacing should be sampled separately.

## Delta summary

Add the seven-gene route, Xbox Series target and bilingual
presentation. Preserve the distinction between aura break and
enemy defeat.

## New facts

- The opening lesson presents an indirect rock strike as the
  usable response to the protected guard across the spikes.
- In the witness, the named exit leads to a successfully loaded
  Ruined Aqueduct with the carried 467 gold and equipment visible.

## New genes

- `ACT-1007`, `SYS-2199` and `CON-936`.

## New combinations

- None. No active combination is a proper subset of the sampled genome.

## Taxonomy changes

- Three definitions accepted for the operational boundaries above.

## Negative results

- No test of universal shield regeneration, exact movement
  coefficients, native controls or current console patch parity.
- The footage shows a cloud-save warning during loading. It provides
  no evidence about persistent saves or offline entitlement.
- No evidence for a rule that the observed guard or every enemy is
  individually required by the exit interaction.

## Follow-up

A separate unit could test vault safety, energy recovery on eligible
melee strikes or an intentional death and return to Oasis.
