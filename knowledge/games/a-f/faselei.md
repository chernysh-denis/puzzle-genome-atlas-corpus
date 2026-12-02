---
game_id: GAME-0809
slug: faselei
game_title: Faselei!
analysis_status: reviewed
reviewed: 2026-12-02
combination_ids: []
gene_ids:
  action:
    - ACT-994
  system:
    - SYS-2166
    - SYS-2167
  constraint:
    - CON-001
    - CON-924
  information:
    - INF-179
    - INF-698
  objective:
    - OBJ-007
  time:
    - TIM-033
---

# Game: Faselei! — Dawn Giant opening

## Analysis scope

- Version / ruleset: the original English United Kingdom commercial Neo Geo
  Pocket Color cartridge, SNK product NEOP0090, 2000. The dated rules hold
  the target to the English retail booklet and corroborating English
  play traces. No cartridge image, ROM hash or manufacturing revision
  was inspected.
- Structured analysis target: the opening sequence of Dawn Giant on
  the fresh campaign's starting Ronin. Start at the first five-slot
  command prompt at the supply-base approach. End at the restored
  empty action row after the first planned attack against a tank.
  The satellite dish is a required training target within that route.
- Primary decision loop: read the tile positions and current heading;
  build a complete order row from the installed chips; inspect the
  projected endpoint and the highlighted area of the numbered weapon;
  confirm the row; then inspect positions, damage and remaining
  ammunition after execution before planning again.
- Local success: remove the designated antenna and complete a
  post-training command row that brings a tank into reach and hits it.
  This is an analysis boundary, independent of the full chapter's
  supply-container objective. The tank can still be on the board at
  the boundary.
- Loss boundary: the booklet gives a destroyed TS and an impossible
  objective as general failure conditions. No loss or restart branch
  was reproduced in this training and first-exchange trace.
- Included: one-cell forward commands, quarter turns, tile occupancy,
  duplicate chips, editing and confirmation, movement and range
  projections, initial weapon-slot meanings, conditional resolution,
  ammunition debits, removal of the dish and the first tank exchange.
- Excluded: the rest of Dawn Giant, general enemy priority and
  speed formulae, statistical hit and damage calculations, pickup
  contents, reload and inventory management, equipping chips in the
  Dock, other chassis, Task, link play and other regional editions.
- Direct-play status: no own cartridge session, ROM inspection or
  controller capture. The British booklet anchors the rules; a
  complete English tutorial capture and a separate English Mednafen
  capture show the same queue and field behavior. Their exact
  cartridge images were not identified. Frame inspection ran
  in the background without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| FS-001 | NEOP0090 identifies the UK English commercial cartridge for Neo Geo Pocket Color, released in 2000. | Observation | Corroborated | High | P1, R1, R2 |
| FS-002 | A adds chips from the available row to the action row in entry order; B removes the latest entry. Repeated movement or weapon chips can share the same row. Ronin's five slots must be filled before a separate confirmation at OK begins execution. | Observation | Corroborated | High | P1, W1, W2 |
| FS-003 | A forward chip advances one tile along the current heading and a turn chip changes heading without taking a forward step. The planning marker changes before the vehicle's actual state does. | Observation | Corroborated | High | P1, W1, W2 |
| FS-004 | Inspecting a weapon chip shows footprint tiles from the position and heading projected after earlier entries. A proposed tile footprint does not settle the later hit. | Observation | Corroborated | High | W1, W2, R3 |
| FS-005 | Confirmed instructions run in order. An active opponent can act during the same resolution window. Instructions are unavailable during resolution, and a fresh queue returns when the exchange settles. Instructional dialogue can punctuate the demonstration. | Observation | Corroborated | High | P1, W1, W2, R3 |
| FS-006 | W1 and W2 call separate equipped weapon slots. Eligible fire depends on the state at the time of that instruction. Actual rifle bursts spend its loaded rounds, while the other slot retains its own ammunition. | Observation | Corroborated | High | P1, W1, W2, R3 |
| FS-007 | The tutorial removes the fixed dish before active enemy pressure. In a later exchange a tank changes heading while the programmed row resolves, takes damage, and remains on the field when planning returns. | Observation | Corroborated | High | W1, W2 |
| FS-008 | The full chapter has a distinct supply objective, and the general game can fail on loss of the controlled TS or an impossible objective. The chosen trace contains no overall mission verdict. | Observation | Corroborated | Medium | P1, W1, W2, R3 |

## Basic data

- Developer / publisher: Sacnoth / SNK; UK cartridge release year 2000.
- Platform: `PLAT-NEO-GEO-POCKET-COLOR`, Neo Geo Pocket Color.
- Mechanical families: tactical forecast and counterplay
  (`FAM-009`) and ordered dependency sequencing (`FAM-017`).

### Sources and limits

- P1 — [SNK/Sacnoth English cartridge booklet, NEOP0090](https://device.report/m/862cf3321535e871a15a6466c4191566c5aa07e847a35bff9126a07aed0a3a35).
  The scanned booklet and transcription identify the product and give
  controls, the Command Guide, Program Chips and TS Status. These cover
  insertion, deletion, capacity and confirmation, the shared execution
  window, weapon assignments and hit points. The playback's on-screen
  Forward 1 label verifies the starting chip's one-tile move separately
  from the accelerated forward variants in the booklet's chip table.
- R1 — [UK NGPC Master List](https://www.neo-geo.com/pocket/ngpc_masterlist__uk_ngpc_list.htm).
  The UK list identifies Sacnoth, title, year 2000 and code 0090.
- R2 — [The original SNK release entry](https://gamefaqs.gamespot.com/ngpc/916538-faselei/data).
  The EU commercial SKU is NEOP0090. A year is supported; no month
  or day is needed to identify the target.
- R3 — [CypressDahlia's field guide](https://gamefaqs.gamespot.com/ngpc/916538-faselei/faqs/79533),
  gameplay and section 3.1. Attested play distinguishes attack
  eligibility and finite shots, five starting AP, the dish and
  the later supply containers. It does not establish hardware parity.
- W1 — [Toneman's English opening capture](https://www.youtube.com/watch?v=b-9rELc2eHo&t=189s).
  At 3:10 the first five slots are empty. At 3:14 the row
  starts with RT followed by three Fw chips, with one slot still
  empty. At 3:38–3:42 the fourth draft chip is removed. The body remains stationary while the blue marker turns
  right. At 3:26–3:38 the dish segment shows the projected
  position and weapon tiles before resolution. At 3:50 the row
  shows three Fw followed by two W1 and OK. At 3:54–4:00 the
  Ronin has advanced east, the dish is removed, and the rifle
  display decreases from 30 to 24 while slot 2 remains at 03.
  At 5:35–5:36 the next traced full row is Fw, Fw, RT, W1, W1.
  At 5:39–5:42 the tank turns and receives visible damage in
  that same playback window. By 5:52 the next row is empty, the
  tank remains and the rifle display reads 18. The input values
  are observable through the UI, with no physical pad or dump visible.
- W2 — [smbhax 2000’s English capture](https://www.youtube.com/watch?v=NXEMPA2eMR0&t=4708s).
  The description identifies Mednafen. At 1:18:30–1:18:36
  the row has five slots and shows a turn and advance preview.
  The dish segment at 1:18:51–1:19:06 shows three Fw, the
  same projected weapon footprint, destruction and 30 to 24
  in the rifle slot. The player consults the in-game menu near
  1:20:23 and subsequently resolves a different approach by
  using weapon slot 2, which drops from 03 to 02 near 1:21:08.
  This English sequence corroborates command and weapon separation.
  It does not identify the exact binary used.

## Mechanical decomposition

### Action Genes

- `ACT-994` — Append one available program chip to the end of the
  action row or remove the last entry before commitment. Duplicate
  movement and weapon symbols can be entered. FS-002.

### System Behaviour Genes

- `SYS-2166` — Interpret a movement operation using the current
  heading. Turns change heading; the following forward chip advances
  from that revised pose. Terrain and actual tile positions still
  matter. FS-003, FS-005.
- `SYS-2167` — At its place in the executed row, a numbered weapon
  chip calls the corresponding weapon, uses the actual eligible
  target state and spends that slot's ammunition on firing. FS-004,
  FS-006–FS-007.

### Constraint Genes

- `CON-001` — Fixed field tiles retain their addresses during
  planning, simulated movement and committed movement. FS-003–FS-004.
- `CON-924` — The active action row has a fixed required capacity.
  Here there are five slots; a complete row enables explicit OK
  confirmation. A partial row is editable. FS-002.

### Information Genes

- `INF-179` — Terrain, the Ronin and the present target are readable
  from the local field, with a radar view outside active selection.
  FS-003–FS-004, FS-007.
- `INF-698` — A projected blue position and heading update after
  planned motion; the inspected weapon paints an area from that
  projected pose. The row, weapon counts and the actual body remain
  distinguishable. FS-003–FS-004, FS-006.

### Objective Genes

- `OBJ-007` — Remove the specifically called-out satellite dish
  on the board to clear that tutorial target and proceed to the
  active enemy exchange. No full-chapter clear is attributed to
  the first hit on a tank. FS-007–FS-008.

### Time Genes

- `TIM-033` — Plan the complete row for the eligible controlled
  force, here the single Ronin, and confirm a committed exchange.
  The tank can act during that same automatic resolution window.
  A fresh plan becomes available after the scripted exchange. FS-002,
  FS-005, FS-007.

## Reproducible transitions

| Current state | Operation | Next state or check | Evidence |
| --- | --- | --- | --- |
| Fresh campaign at the first supply-base command prompt. Body faces the approach. | Inspect the empty row, enter RT and advance chips. Before committing, inspect or undo the tail of the draft. | Turning and subsequent forward motion change the preview while the body is still at its original coordinate. Only a complete row offers OK. | FS-002–FS-003, W1 3:10–3:14 and W2 1:18:30–1:18:36 |
| After the first movement, the dish sits forward and one tile to the side of the projected firing position. | Put Fw three times in the new row, inspect W1 and append it twice. Confirm the full row with A. | The projected marker leads east. The red footprint includes the dish from the projected pose while the body is still to the west. | FS-002–FS-004, W1 3:26–3:50 and W2 1:18:51–1:18:57 |
| Execution begins with 30 rifle rounds and 03 in slot 2. | Let the scripted interruptions advance and the remaining commands settle. | Ronin moves first. Fire comes from the resulting position. The visible dish disappears; the rifle count is 24 and the other slot still reads 03. | FS-005–FS-007, W1 3:52–4:00 and W2 1:19:00–1:19:06 |
| The nearby tank is visible north of a lane. Ronin is facing left. | In W1 enter Fw, Fw, RT, W1, W1. Check the northern footprint and confirm. | The camera follows Ronin west and then up-facing. The tank has changed heading during playback and takes damage; rifle rounds fall from 24 to 18. | FS-003–FS-007, W1 5:26–5:42 |
| The first tank exchange ends. | Advance the field guidance until command entry resumes. | The fresh rows have five empty slots. The tank remains, so the next plan starts from a new field state. End here. | FS-005, FS-007–FS-008, W1 5:43–5:52 |

## Strategic and experiential structure

- The key planning choice is the pose at the time that a weapon
  command will take effect. Moving or turning later in the row cannot
  retroactively aim an earlier command. Consecutive Fw chips pass
  along a tile corridor; a turn in the middle changes how later chips
  read the same map.
- A full action row is a different resource from loaded ammunition.
  Repeating a fire instruction uses slots regardless of what is in
  range when each executes. The settled shot and its debit are a
  consequence of execution, not of highlighting or inserting the chip.
- Tank motion makes the attack region informational rather than a
  guarantee of damage. Projectile accuracy, the exact concurrent order
  and the general closest-target rule are deliberately left unresolved.

## Replay and variation

- Retain the initial equipment and retry the authored dish row before
  experimenting against the tanks. The footage supports the indicated
  result there, not a claim that it is the only legal successful row.
- The second trace takes a different movement and weapon approach to
  the first group of tanks. It corroborates the independent slot counts
  without requiring that both histories or damage rolls match.
- General reload, item placement and exact inventory rules remain
  outside the recorded segment.

## Adjacent systems and history

- Outside this segment the booklet describes chip installation,
  separate weapon assignments, larger command sets, field items and
  the chapter's settled campaign progression. The guide places the
  five containers later than the antenna demonstration. Those
  conditions are not additional genes for this trace.
- No claims about equivalence with other regional cartridges, later
  distributor copies or part substitutions enter the scoped model.

## Normalised genome

| Type | Genes |
| --- | --- |
| Action | `ACT-994` |
| System behaviour | `SYS-2166`, `SYS-2167` |
| Constraint | `CON-001`, `CON-924` |
| Information | `INF-179`, `INF-698` |
| Objective | `OBJ-007` |
| Time | `TIM-033` |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `808` (`GAME-0001`–`GAME-0808`).
- Exact genome matches: none.
- Tied near matches: `GAME-0070` — Inertia (`2 / 15 = 0.133333`); `GAME-0741` — Isles of Sea and Sky (`2 / 15 = 0.133333`).
- Supported combination subsets: none.
- Scan date: 2026-12-02.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0070` — Inertia | Both use fixed addresses and a declared set of targets to clear. | Inertia credits contact with gems as directional travel settles. Ronin removes the antenna by executing an eligible numbered weapon command after moving into range. | Near, `2 / 15 = 0.133333` |
| `GAME-0741` — Isles of Sea and Sky | Both expose local obstacles and targets on a fixed board so positions can be planned. | Isles of Sea and Sky settles navigation and object interactions as the player acts. Ronin's projected pose is deferred until the entire row is confirmed. A tank can respond during execution. | Near, `2 / 15 = 0.133333` |

## Taxonomy impact

- Reuse four definitions. Add five for the mixed editable instruction
  row, required full commitment, relative unit movement, projected
  weapon geometry and slot-specific execution. No edits to prior
  definitions or memberships.

## Delta summary

## New facts

- [Observation | Corroborated | High] The five-slot row supports
  repeated movement and firing operations. Its preview can expose
  firing geometry at a pose the unit has not yet visited.
- [Observation | Corroborated | High] A single execution window
  contains both the Ronin's planned sequence and an active tank's
  action in the scoped field exchange.

## New genes

- `ACT-994`, `CON-924`, `INF-698`, `SYS-2166`, `SYS-2167`.

## New combinations

- No verified combination is admitted from this single record.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_549` adds
  five definitions after comparison with ready attack queues,
  separate hostile phases and exact whole-world projections.

## Negative results

- [Observation | Limited | High] Footprint shading does not show
  the future tank pose, the ammunition debit or a guaranteed hit.
- [Observation | Limited | High] The record does not establish
  an initiative formula, complete enemy targeting priority or the
  required number of turns to complete the full chapter.

## Follow-up

- Continue [Selection 073](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_073.md)
  with Skin Deep on Windows Steam.
