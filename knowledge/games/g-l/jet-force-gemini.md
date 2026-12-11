---
game_id: GAME-0921
slug: jet-force-gemini
game_title: "Jet Force Gemini"
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
  system:
    - SYS-2345
  constraint:
    - CON-402
  information:
    - INF-179
    - INF-793
  objective:
    - OBJ-449
  time:
    - TIM-003
---

# Game: Jet Force Gemini — The seven Tribals of Outset

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Protect the seven Tribals in Goldwood: Outset, reach them alive,
then take the regional exit with every rescue recorded.

## Analysis scope

- Version / ruleset: original North American English Nintendo 64
  Game Pak NUS-NJFE-USA, October 1999, ordinary solo play as Juno.
- Structured analysis target: `PLAT-NINTENDO-64`. Goldwood:
  Outset, the first armed settlement approach and all seven local
  rescues through the exit report.
- Primary decision loop: read the position of Drones and
  vulnerable Tribals. Clear required shooters from a line that
  leaves Tribals alive, reach each living Tribal by contact,
  and check how many remain before taking the region exit.
- Entry and exit: begin when control returns in the armed
  forest approach past the introductory guidance and flyover,
  before the first Tribal near the tree sniper. End on the
  Outset results screen after crossing the exit marker
  toward Interior.
- Included: free movement, aimed fire and its risk to the rescue
  subjects, the finite Drone condition on the Life Force Door,
  optional local route detours to find the full roster, live
  contact rescue, separate casualty counts and regional settlement.
- Excluded: the opening landing and conversations, collectible
  tokens, exact pistol capacity/recharge, later character gates,
  Interior's own Tribals, the campaign-wide rescue requirement,
  other multiplayer modes and reissue controls.
- Potential scoped module: revisit a region with character-specific
  barriers and compare its rescue report across separate attempts.
- Direct-play status: no independent cartridge session. Checked
  muted frames from a North American NTSC longplay, a separate
  original-hardware capture and an earlier NTSC recording. The
  physical cartridge revisions behind the captures, exact aim
  trajectory and behaviour after loading a save were unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| JFG-001 | Rare's original North American cartridge is NUS-NJFE-USA, from October 1999. Juno is the first playable solo character. The scoped Outset route has seven Tribals. | Confirmed | Corroborated | High | P1, P2, C1, W3 14:20, S1 |
| JFG-002 | The player navigates Juno directly and aims the pistol at live Drones. Under the documented normal controls, holding R enables the precision reticle and Z fires. Tribal safety changes where and when the player can safely take a shot. | Confirmed | Corroborated | High | P1 pp. 8–9, 18–20, W1 10:00–10:40, W2 12:14–13:13, S1 |
| JFG-003 | An unresolved living Tribal is rescued when Juno reaches contact. No separate carry, shot or escort is required. If a Tribal dies first, the game counts the loss separately. Drones can kill Tribals and the player's indiscriminate fire can hit them too. | Confirmed | Corroborated | High | P1 pp. 18–20, W1 10:40–10:50, 11:40–11:50, W3 10:20–10:50, S1 |
| JFG-004 | The ordinary Life Force Door through the village opens after its required local Drones are cleared. Its status cue and passable opening are separate from the Tribal count. Branching beyond it allows a detour to additional Tribals before the regional marker. | Observation | Corroborated | High | P1 pp. 16–17, W1 10:50–12:10, W3 10:50–11:40, S1 |
| JFG-005 | Rescue or death briefly reveals three regional counts: rescued, killed and remaining. The Pause menu's Tribals view preserves the region's best result. The sampled route shows six rescued, zero killed and one remaining before its last rescue. | Observation | Corroborated | High | P1 pp. 12–13, 18–20, W1 13:10, W3 12:10 |
| JFG-006 | Taking the region marker settles the attempt and reports the Tribal outcomes. The complete Outset visit records seven rescued, zero killed and zero remaining. The all-rescued result is separate from the immediate door unlock or ability to leave. | Observation | Corroborated | High | P1 pp. 16–20, W3 13:50–14:30, W2 18:21–18:40, S1 |

## Basic data

- Release / origin: Rare's 1999 original Nintendo 64 cartridge.
- Mechanical family: `FAM-009`, tactical forecast and counterplay.
  Pick firing positions and approach timing that preserve the
  neutral group while dealing with active hostiles.
- Primary sources:
  - **P1** [North American instruction booklet, NUS-NJFE-USA](https://www.videogamemanual.com/n64/Jet%20Force%20Gemini%20%28USA%29.pdf),
    controls, door and marker types, contact rescue and statistics.
    [Accessible transcription](https://www.world-of-nintendo.com/manuals/nintendo_64/jet_force_gemini.shtml).
  - **P2** [Nintendo's Nintendo 64 catalogue](https://www.nintendo.com/en-gb/Games/Nintendo-64/Jet-Force-Gemini-269503.html)
    identifies the platform and original Rare title. The listed UK
    date is regional and is not used for the North American version.
  - **W1** [LongplayArchive NTSC HD recording](https://www.youtube.com/watch?v=vak_weTcVNo&t=600s),
    10:00 through the Outset boundary. Supports the village route,
    targeting view, intermediate rescue counts and return through
    the caverns.
  - **W2** [Original-hardware Goldwood capture](https://www.youtube.com/watch?v=3akDv_HQoyw&t=728s),
    the armed approach through the Outset marker and result.
  - **W3** [Earlier NTSC longplay](https://www.youtube.com/watch?v=tIFLQYTnxuk&t=600s),
    with the readable Outset result at 14:20.
- Catalogue and secondary sources:
  - **C1** [North American retail catalogue entry](https://gamefaqs.gamespot.com/n64/197682-jet-force-gemini/data)
    identifies NUS-NJFE-USA and the October 1999 release.
  - **S1** [Region-specific Tribal guide](https://gamefaqs.gamespot.com/n64/197682-jet-force-gemini/faqs/33582),
    sections 1–3A, distinguishes the forest subject, two at the
    village and four on the detour after the smaller door.
- Claim IDs: JFG-001–JFG-006.

## Mechanical decomposition

### Action Genes

- `ACT-008`: move Juno between the forest approach, village,
  branch and regional boundary. Close the distance to each
  living Tribal under direct control.
- `ACT-161`: aim the equipped firearm at nearby Drones and
  commit a shot. The documented targeting mode lets the player
  aim separately from Juno's movement.
- Claim IDs: JFG-002–JFG-004.

### System Behaviour Genes

- `SYS-2345`: move a distinct unresolved Tribal to rescued
  on live player contact or to killed on a lethal hit before
  that contact. Neither event pays twice for the same subject
  in the current visit.
- Claim IDs: JFG-003, JFG-005.

### Constraint Genes

- `CON-402`: admission through the Life Force Door depends on
  the required local hostile set. Contacting Tribals does not
  satisfy the door's separate requirement.
- Claim IDs: JFG-004.

### Information Genes

- `INF-179`: the visible field separates the orange trail,
  nearby Drones, small living Tribals, scoped branching paths
  and marked door or exit in its current state.
- `INF-793`: transient rescue accounting shows all three
  outcomes. The pause ledger and report let the player identify
  an incomplete region after the pop-up is gone.
- Claim IDs: JFG-002, JFG-004–JFG-006.

### Objective Genes

- `OBJ-449`: carry the all-alive result for the authored roster
  through the regional marker. The player can leave a visit with
  an incomplete tally, while the all-rescued result requires
  all seven living contacts within the resolved visit.
- Claim IDs: JFG-005–JFG-006.

### Time Genes

- `TIM-003`: Juno acts while Drones can move or shoot.
  Choosing when to approach and when to fire affects whether
  the rescue subject is still alive when Juno reaches it.
- Claim IDs: JFG-002–JFG-003.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The first living Tribal and tree sniper occupy the forest approach | Aim and deal with the nearby Drone without hitting the survivor | The local threat can be removed while the Tribal remains available | JFG-002–JFG-003 |
| One living unresolved Tribal is within walking reach | Move Juno into contact | The Tribal is credited and the live display briefly advances the rescue tally | JFG-003, JFG-005 |
| A Tribal is alive and uncredited | A lethal hit arrives before contact, as defined in the booklet | The region records a casualty rather than a rescue | JFG-003, JFG-005 |
| The village Life Force Door is still held by nearby Drones | Clear the remaining required hostiles | It permits traversal with rescue accounting still independent | JFG-004 |
| The forest and village rescues are partly complete | Follow the branch detour and reach the outstanding Tribals alive | The intermediate 6 rescued, 0 killed, 1 remaining state can reach a complete set | JFG-004–JFG-005 |
| The Outset roster is complete | Return toward the marked region boundary and cross | The report records 7 rescued, 0 killed and 0 remaining before ordinary play in Interior | JFG-006 |

## Strategic and experiential structure

The same aim-and-fire action that clears a route can also damage
a potential rescue. Reposition to isolate a Drone from the living
Tribal, then approach the survivor. The first visit crosses open
forest, the village door and a detour into the connected caverns.
A cleared door verifies hostile clearance. The rescue tallies
verify whether the detour still contains an uncredited Tribal.
The boundary report separates the two claims.

## Replay and variation

Use the normal starting character. At the first tree, resolve the
nearby threat and reach the living Tribal. In the village, check
both spaces between houses. After the smaller Life Force Door,
take the side branch through to the remaining four and return
to the exit direction. Compare live counters with the regional
result. Shot spacing and overlay visibility can vary by route.
The selected traces establish the terminal counts without
establishing how a particular saved file handles every revisit.

## Adjacent systems and history

The original Banjo-Kazooie also assigns a finite group of named
rescue subjects to an area. In Outset the subjects can be killed
before contact and are accounted for as separate outcomes at a
regional exit. The optional regional result differs from the
later whole-campaign requirement. The Rare Replay and Switch
reissues are outside this comparison.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-161 | Navigate Juno and aim at the local Drones |
| System Behaviour | SYS-2345 | Convert living contact or lethal loss into separate outcomes |
| Constraint | CON-402 | Gate the Life Force Door by required local hostiles |
| Information | INF-179, INF-793 | See the active field and read the three rescue outcomes |
| Objective | OBJ-449 | Settle the visit at the region marker with the entire roster rescued alive |
| Time | TIM-003 | Choose firing and approach while the encounter advances |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `920` (`GAME-0001`–`GAME-0920`).
- Exact genome matches: none.
- Tied near matches: `GAME-0818` — Minecraft Dungeons II (`5 / 12 = 0.416667`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Minecraft Dungeons II (GAME-0818)](../m-r/minecraft-dungeons-ii.md) | ACT-008, ACT-161, CON-402, INF-179, TIM-003 | Both scopes use direct movement and attacks in a changing field, with route access controlled by finite hostile clearance. The selected Minecraft Dungeons II route adds a fixture interaction, action channels and cooldowns. Outset asks the player to keep a neutral roster alive for contact and to settle its three outcomes separately at the region exit. | Near, `0.416667`. |

## Taxonomy impact

- Add `SYS-2345`, `INF-793` and `OBJ-449`.
- [Taxonomy Change 658](../../../research/taxonomy-changes/TAXONOMY_CHANGE_658.md)
  distinguishes the live-subject transition, its information surface
  and the full rescue outcome after leaving.
- No existing game signature or combination changes.

## Negative results

- `SYS-906` uses a compatible strike to liberate a stranded ally.
  Here the qualifying trigger is living contact, and a strike can
  permanently lose the rescue opportunity for this attempt.
- `SYS-1044` emits a reward when all eligible members are credited.
  Here the objective is a clean roster in the exit report.
- `OBJ-377` requires one designated rescue before a mission
  terminal. The current exit can report unfinished rescues and the
  scoped goal asks for the full living region roster.
- `OBJ-164` models the ordinary transition independent of an
  amount collected. The scoped result asks for verified rescue credit
  at that point, rather than arrival alone.
- No verified combination matches the scoped signature as a proper subset.

## Delta summary

Surviving Tribals turn contact into rescue credit. The distinct
casualty outcome gives ordinary aimed shots different consequences
from clearing the door, and the exit report can verify the full roster.

## New facts

- [Confirmed | Corroborated | High] A living unresolved Tribal can be
  credited by contact. If it is killed first, the casualty column
  records a different outcome (JFG-003).
- [Observation | Corroborated | High] The Outset region settles a
  complete visit as 7 rescued, 0 killed and 0 remaining (JFG-006).

## New genes

- [Observation | Corroborated | High] SYS-2345, INF-793 and OBJ-449.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] TAXONOMY_CHANGE_658.

## New questions

- Which contacts can be intercepted by reinforcements on new routes?
- How does the stored best result settle equal rescue counts with
  different remaining and casualty values in two incomplete visits?

## Next recommended game

- [Hypothesis | Limited | Medium] Towerborne, Xbox Series X|S 1.0.
- Optimisation criterion: trace one encounter to its declared settlement.
- Expected information gain: distinguish actions inside the encounter
  from the result that terminates its threat sequence.
- Backlog impact: continue Selection 086 in order.

## Why this game

- [Hypothesis | Limited | Medium] A single region separates combat
  clearance, non-hostile survival and banked rescue progress.
