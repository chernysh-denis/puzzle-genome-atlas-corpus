---
game_id: GAME-0920
slug: songs-of-conquest
game_title: "Songs of Conquest"
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-484
    - ACT-1080
  system:
    - SYS-356
    - SYS-945
    - SYS-2344
  constraint:
    - CON-653
  information:
    - INF-361
  objective:
    - OBJ-344
  time:
    - TIM-001
---

# Game: Songs of Conquest — The Gold Mine and Clouded Vision

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
In Cecilia's opening campaign, fight the Rebel Militia guarding
the Gold Mine. Let troop turns build the Wielder's essence, then
spend Order and Creation to cut one enemy stack's shooting range.

## Analysis scope

- Version / ruleset: Lavapotion's Windows full release 1.0, May 20,
  2024, keyboard and mouse. The Song of Stoutheart, A New Baroness,
  optional Gold Mine fight against Rebel Militia.
- Structured analysis target: `PLAT-WINDOWS-PC`, Steam launch rules.
- Primary decision loop: read the next troop turns and the
  ranged threat, resolve legal hex moves or attacks, and keep
  accumulating typed essence. Once Order and Creation both cover
  Clouded Vision, select a ranged Militia stack, spend the essence
  and continue resolving troop turns against the shortened reach.
- Entry and exit: after the Corvus Reserves join, accept the
  Gold Mine fight and manually deploy the army. Start at that
  deployment screen. End at the Victory result after the last
  rebel troop falls, before taking a level-up choice or the mine.
- Included: initial stack position, hex reach, initiative, troop
  commands, regular stack damage and casualties, shared typed
  essence, spell targeting and payment, and victory.
- Excluded: recruitment and exploration before deployment,
  map-level mine ownership and income, level-up decisions,
  auto-resolve, other fights and other spell tiers.
- Potential scoped module: an opposing Wielder battle where both
  sides generate and spend essence.
- Direct-play status: no independent Windows session. Muted
  storyboard inspection of two launch-week captures, checked
  against the release announcement and contemporary rules guides.
  The recording's exact depot manifest, every click and full
  essence ledger are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SOC-001 | The full PC release launched May 20, 2024. A New Baroness contains the optional Gold Mine Rebel Militia fight after the Corvus Reserves can join. | Confirmed | Corroborated | High | P1–P2, W1 19:46–21:15, S1 |
| SOC-002 | The player deploys stacks before manual combat. Current troop, turn queue, legal hexes, stack identities and attack outcomes are disclosed during initiative-driven play. Damage can remove creatures within a stack before removing its last member. | Observation | Corroborated | High | W1 20:26–21:15, 21:45–22:05, 24:35–25:34, W2 05:47–07:26, S2 |
| SOC-003 | On entry to an allied troop turn the troop credits its typed contribution to the Wielder's shared balance. The balance carries into later activations and can make new spells available. Opening-round Wielder contributions are separate from troop contributions. | Observation | Corroborated | High | W1 22:25–23:35, 25:34–26:14, S2, S4 |
| SOC-004 | Basic Clouded Vision needs three Order and three Creation. With both affordable, the Wielder spends those two amounts to apply a temporary reduction to the range of one eligible enemy ranged troop. Possessing the sum in only one type cannot meet the cost. | Confirmed | Corroborated | High | W1 25:54–27:04, S2–S4 |
| SOC-005 | The Clouded Vision commitment and the dark cloud on a rebel stack occur while the selected Footmen retain battlefield control. The spell is distinct from their ordinary move or attack and does not eliminate the target. | Observation | Corroborated | High | W1 26:34–27:14, S2–S3 |
| SOC-006 | Clearing the rebel stacks settles the encounter into Victory. The result shows the two sides' losses before the subsequent level-up panel. The level-up and the mine on the adventure map are separate decisions. | Observation | Corroborated | High | W1 28:24–29:03, W2 07:26–08:15, S1 |

## Basic data

- Release / origin: Lavapotion, Coffee Stain Publishing, full Windows
  release May 20, 2024.
- Mechanical family: `FAM-009`. Time a spell that changes hostile
  ranged coverage while preserving legal troop actions.
- Primary sources:
  - **P1** [Official Steam product page](https://store.steampowered.com/app/867210/Songs_of_Conquest/)
    identifies the release, platforms and link between troops and spells.
  - **P2** [Lavapotion's launch trailer](https://www.youtube.com/watch?v=2qgiYK_JLyE)
    and [publisher launch release](https://www.mynewsdesk.com/uk/swipe-right/pressreleases/songs-of-conquest-catapults-into-1-dot-0-today-launching-on-consoles-in-fall-2024-3324017)
    date the 1.0 boundary.
  - **W1** [May 22 full-release First Song recording](https://www.youtube.com/watch?v=mPkX-Cnaf0s&t=1226s),
    before the [1.0.1 update](https://steamdb.info/patchnotes/14481827/).
    Deployment, spell panel, Clouded Vision and Victory are visible.
  - **W2** [Independent May 20 first-mission recording](https://www.youtube.com/watch?v=Og3ZoXgLaos&t=330s),
    corroborates the encounter and result. It is not used to assert
    the same spell sequence.
- Secondary references:
  - **S1** [The First Song route](https://gamerwalkthroughs.com/songs-of-conquest/the-first-song-the-song-of-stoutheart/)
    identifies the optional mine separately from the barricade.
  - **S2** [Wielders and spells](https://www.gamepressure.com/songs-of-conquest/wielders-and-spells/z4fc74)
    documents troop-turn essence, the round contribution and the
    division between spellcasting and the active troop's action.
  - **S3** [Spell costs and effects](https://www.gamepressure.com/songs-of-conquest/best-spells/z01144f)
    documents the 3 + 3 cost and halved shooting range.
  - **S4** [Magic rule reference](https://songsofconquest.fandom.com/wiki/Magic)
    corroborates typed payment and target restrictions. Later spells,
    balance revisions and advanced tiers are outside scope.
- Claim IDs: SOC-001–SOC-006.

## Mechanical decomposition

### Action Genes

- `ACT-484`: use the current troop's move, attack or legal
  defer/defend option on the battlefield.
- `ACT-1080`: activate Clouded Vision from the Wielder's spell
  panel and commit one eligible ranged opponent as the target.
  The selected Footmen are still the active troop.
- Claim IDs: SOC-002, SOC-004–SOC-005.

### System Behaviour Genes

- `SYS-356`: advance the disclosed initiative queue over surviving
  troops until a battle terminal settles.
- `SYS-945`: resolve stack damage, losing creatures and reducing
  the stack's subsequent attack capacity before final removal.
- `SYS-2344`: the active friendly troop contributes its disclosed
  types to the shared Wielder pool. Accepted spells deduct every
  required type. Remaining balances stay available in this battle.
- Claim IDs: SOC-002–SOC-006.

### Constraint Genes

- `CON-653`: the active troop's move and attacks obey hex reach,
  obstructions, its current weapon and valid targets. Shortened
  shooting range changes this action set. Type affordability is
  already part of SYS-2344.
- Claim IDs: SOC-002, SOC-004–SOC-005.

### Information Genes

- `INF-361`: show the current stack, queue and hex movement or
  target previews before a troop action. Essence counts and
  available spells identify the current casting choices.
- Claim IDs: SOC-002–SOC-005.

### Objective Genes

- `OBJ-344`: clear the finite Rebel Militia roster and reach
  the combat result while Cecilia's army still has a surviving stack.
- Claim IDs: SOC-006.

### Time Genes

- `TIM-001`: resolve a committed step, attack or spell before
  another deliberate input. The initiative queue separately
  tracks which troop currently has command authority.
- Claim IDs: SOC-002, SOC-005–SOC-006.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Gold Mine combat has been accepted | Set initial positions and start the manual battle | Enter the hex board with a current friendly stack and an initiative queue | SOC-001–SOC-002 |
| A scheduled allied troop becomes active | Begin its activation | Its own essence contribution joins the Wielder balance before an ordinary troop action | SOC-003 |
| The selected troop still has its move or attack and a spell price is affordable | Open the Wielder's spell panel and select Clouded Vision | Targeting starts. The active troop does not change | SOC-004–SOC-005 |
| One eligible Rebel Militia stack is selected | Confirm Clouded Vision | Spend three Order and three Creation. A dark cloud marks the ranged stack and its shooting reach is reduced | SOC-004–SOC-005 |
| One or more enemy stacks remain | Continue scheduled moves and attacks until the last falls | The combat settles to Victory with losses shown for both sides | SOC-002, SOC-006 |

## Strategic and experiential structure

A troop is both a local combat piece and a recurring provider
of essence. Its next activation matters before it lands a hit.
The player chooses between spending a single type earlier or
retaining both types for a dual-school effect. Clouded Vision
changes the threat from one ranged stack. The friendly stack's
ordinary action remains available for positional follow-up.
Damage forecasts and current casualties support the decision
without claiming an exact result from a sampled preview.

## Replay and variation

Follow A New Baroness from the Corvus Reserves to the optional
Gold Mine. Deploy and fight manually. Compare the Wielder's
two counters when successive friendly turns begin and after the
spell. Before committing it, compare the current ranged threat
with the approaching Footmen. A different setup or turn order can
change when the spell is affordable. Neither capture establishes
an exact replay of all losses or the full random damage generator.

## Adjacent systems and history

Heroes of Might and Magic III: Complete also schedules creature
stacks on hexes, previews legal attacks and converts stack
damage into casualties. Its scoped Homecoming result includes
map capture and hero carryover. The Gold Mine packet settles
at the local result and depends on a Wielder's troop-funded
typed spending.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-484, ACT-1080 | Commit a scheduled troop command or a Wielder spell |
| System Behaviour | SYS-356, SYS-945, SYS-2344 | Advance initiative, process casualties, credit and debit typed essence |
| Constraint | CON-653 | Restrict troop action by reach and valid target |
| Information | INF-361 | Read the active stack, board and current target state |
| Objective | OBJ-344 | Clear the required stacks and reach the battle result |
| Time | TIM-001 | Resolve each committed operation |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `919` (`GAME-0001`–`GAME-0919`).
- Exact genome matches: none.
- Tied near matches: `GAME-0332` — Heroes of Might and Magic III: Complete (`5 / 33 = 0.151515`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Heroes of Might and Magic III: Complete (GAME-0332)](../g-l/heroes-of-might-and-magic-iii-complete.md) | ACT-484, CON-653, INF-361, SYS-945, TIM-001 | Both present scheduled stack commands, local reach and visible casualties. Homecoming's recorded scope continues through map capture and hero carryover. The Gold Mine stops at the single battle result and uses troop turns to finance a timed two-type ranged debuff. | Near, `0.151515`. |

## Taxonomy impact

- Add `ACT-1080` and `SYS-2344`.
- [Taxonomy Change 657](../../../research/taxonomy-changes/TAXONOMY_CHANGE_657.md)
  separates casting from ordinary troop action and typed pool accrual
  from party dice and personal mana.
- No prior canonical signature changes.

## Negative results

- `SYS-585` clears ordinary typed mana at phase boundaries. The
  Wielder may hold essence across multiple troop activations.
- `SYS-2184` needs a settled mana-producing face. Here troop
  activation credits essence before the battlefield command.
- `SYS-1453` credits a single actor's personal pool at its turn
  end. That does not describe the Wielder's shared balance.
- `SYS-944` also binds speed to a specific wait, defend and
  retaliation rule. Reuse the initiative queue without
  importing the full Heroes of Might and Magic III behaviour.
- No verified combination is a proper subset of this scope.

## Delta summary

An ordinary troop turn grows the spell budget before the troop
acts. Bank the correct pair of types, shorten a shooter's range,
then use the remaining battlefield command.

## New facts

- [Observation | Corroborated | High] Troop activations supply
  the same Wielder pool used by the spell choice (SOC-003–SOC-005).
- [Observation | Corroborated | High] The cast visibly changes an
  enemy ranged stack while the Footmen remain active (SOC-005).

## New genes

- [Observation | Corroborated | High] ACT-1080 and SYS-2344.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] TAXONOMY_CHANGE_657.

## New questions

- How does the timing of the same spell change when the ranged
  stack leads the initiative queue?
- Which state transition distinguishes a voluntary deferred
  activation from one that can credit its essence again?

## Next recommended game

- [Hypothesis | Limited | Medium] Jet Force Gemini, Nintendo 64.
- Optimisation criterion: isolate one complete Tribal rescue segment.
- Expected information gain: separate reaching a Tribal from
  preserving it through the rescue segment.
- Backlog impact: continue Selection 086 in the approved order.

## Why this game

- [Hypothesis | Limited | Medium] The optional battlefield
  isolates troop-funded magic before adventure-map economy
  and later campaign choices can affect the result.
