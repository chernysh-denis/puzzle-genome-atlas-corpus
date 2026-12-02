---
game_id: GAME-0792
slug: 30-birds
game_title: 30 Birds
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-107
    - ACT-976
  system:
    - SYS-1280
    - SYS-2137
    - SYS-2138
  constraint: []
  information:
    - INF-685
    - INF-686
  objective:
    - OBJ-004
    - OBJ-378
  time: []
---

# Game: 30 Birds

## Analysis scope

- Version / ruleset: full commercial macOS Steam base game, App 1708770,
  English solo story. Steam reports November 27, 2024. ARTE announced
  November 28. The recorded launch-period play is used for the scoped
  English rules. Depot metadata establishes the distribution target.
- Structured analysis target: `PLAT-MACOS`, Steam macOS depot 1708772,
  College Lantern after the merchant leaves the shop during the
  music encounter, through Hoop's rescue and recorded contact.
- Entry: return to ordinary walking on College Lantern after the
  music scene. The merchant is visible near Rudy outside the shop.
  The cage remains inside and Hoop is absent from Zig's bird contacts.
- Primary decision loop: walk along the supported lantern faces and use
  the exposed route to reach the caged bird in the merchant's room.
  Open the cage's local puzzle. Compare the current pattern with the
  sample and adjust the tracks for the active panel. Carry each accepted
  match forward until all four are credited. Complete the encounter
  with Hoop and reopen Zig's phone to verify her first contact and
  the actionable follow-up about Ameer.
- Exit: verify Hoop's portrait and the count of one in the phone's
  Birds view, read the next lead and regain walking control before
  playing Ameer or taking a route out of College Lantern.
- Included: local walking, accessible face changes, the authored
  conversation and clue, the bounded cage, panel targets and confirmation,
  release and contact registration. Both recordings show the same
  post-music location of the merchant. No alternate way to make
  the cage available was tested.
- Excluded: the train tutorial and festival decisions, a complete
  lantern map, pickups and preparation of the witnessed music
  distraction, Ameer and later
  recruits, patch-specific inputs, slider tolerance, save/reload,
  demo and other-platform editions.
- Direct-play status: no local launch or input capture. Steam identifies
  a commercial macOS build. Two independent English full-release
  recordings corroborate the visible sequence. Their runtime OS,
  executable and input configuration are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `TB-001` | Steam App 1708770 is the commercial 2024 30 Birds title by RAM RAM Games and Business Goose Studios, published by ARTE France. The commercial product supports macOS and has its own macOS depot. | Confirmed | Corroborated | High | P1, P2, D1 |
| `TB-002` | On College Lantern, ordinary local walking can cross an eligible joined side. The lantern pivots in the view and the next planar walkable area is exposed. The avatar remains locally controlled through the handoff. | Observation | Corroborated | High | P1, W1 11:17–11:41 and 24:03–24:20, W2 38:50–39:20 and 44:20–45:20 |
| `TB-003` | The merchant is shown away after the music encounter. Addressing the cage in the shop then enters a bounded matching view with separate lock progress, motif sample and panel-specific controls. | Observation | Corroborated | High | W1 21:00–21:20, 23:45–25:37, W2 45:20–45:55, 49:00–53:35, C1 |
| `TB-004` | Each accepted panel credits a previously dark indicator while earlier credits remain. Four credited panels yield the release and return to the merchant room. The first uses one horizontal rail, the middle two show two vertical rails each, the last uses both vertical rails and one horizontal rail. | Observation | Corroborated | High | W1 24:33–25:50, W2 49:50–53:50 |
| `TB-005` | The post-release conversation leads to a separate contact award. The Birds page shows Hoop's portrait and one credited contact. Unfilled portrait slots still appear as silhouettes. | Observation | Corroborated | High | P1, W1 28:07–28:36, W2 55:40–56:55 |
| `TB-006` | Hoop points Zig toward Ameer and the quest log's lead, then introduces the phone map. The map consultation leaves walking as the means of continuing the current local route. | Observation | Corroborated | High | W1 28:32–29:45, W2 56:40–57:40 |

## Basic data

- Release / origin: RAM RAM Games and Business Goose Studios, ARTE
  France, macOS Steam commercial base release, 2024.
- Platform: English single-player game, Steam App 1708770,
  macOS depot 1708772. Exact installed revision is unknown.
- Mechanical families: state transformation (`FAM-003`), knowledge and
  evidence progression (`FAM-012`) and ordered dependency sequencing
  (`FAM-017`). The player transforms the visible motif, follows a
  recorded lead and resolves the cage panels before the contact award.

### Sources and limits

- P1 — [Official commercial Steam listing](https://store.steampowered.com/app/1708770/30_Birds/).
  Developer and publisher credits, macOS requirements, solo full-game
  product, and the official description of rotating lanterns and
  phone contacts. Its date field is November 27, 2024.
- P2 — [ARTE's production page](https://www.arte.tv/digitalproductions/en/30-birds/).
  Publisher announcement for November 28 and the roles of Zig, Hoop
  and the rotating lantern city. The date is an announcement, kept
  separate from the storefront date.
- D1 — [Steam depot projection](https://steamdb.info/app/1708770/depots/).
  Lists separate Windows 1708771 and macOS 1708772 depots. Its public
  branch listing shows build 22615497 on April 2, 2026, checked
  December 1, 2026. The metadata does not identify the binary in
  either 2024 recording.
- W1 — [Zoddronite's English full-game capture](https://www.youtube.com/watch?v=TQZDCoRizpQ).
  Sampled the reversible local face crossing near 11:19–11:33
  as spatial corroboration. After the festival within scope,
  inspected the initial shop at 20:30–21:20, the merchant at
  the music encounter at 23:45–24:03, the route back to the cage
  at 24:03–24:25, panel transitions,
  release at roughly 25:41, contact registration at 28:12 and the
  Birds and Map views through 29:45.
- W2 — [TrooperBari's English full-release recording](https://www.youtube.com/watch?v=I82Z9fM0hmQ).
  The capture identifies the full release independently of the
  earlier demo, the incident near 34:50 and first rescue near 53:50.
  Inspected post-incident exploration, the merchant outside the
  shop at 49:00–49:20, the cage from about 49:45,
  contact registration near 55:50 and phone guidance through 57:40.
  Both recordings were sampled as silent frames in the background.
- C1 — [Gaming Outlaw's contemporary review](https://gamingoutlaw.com/30-birds-review/).
  Corroborates the first mandatory rescue and the matching of
  a pattern by manipulating the drawn lines. No control binding
  or macOS executable claim is derived from it.
- The [creator's prototype page](https://ramramstudio.itch.io/30-birds)
  labels a demo and lists a prototype control scheme. It was used
  to distinguish the selected commercial release. Its bindings
  are not used as retail macOS evidence.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Move Zig through the current planar district to
  the position where an exit, resident or cage can be addressed.
  Evidence: TB-002, TB-003.
- `ACT-107` — Complete the exchange that gives Zig an actionable
  next contact and updates the follow-up in the phone.
  Evidence: TB-005, TB-006.
- `ACT-976` — Select an available rail and translate its
  knob along the permitted axis to reshape the editable motif.
  Track count and axis arrangement depend on the displayed panel.
  Evidence: TB-003, TB-004.

### System Behaviour Genes

- `SYS-1280` — The conversation logs the follow-up lead and
  gives a next inquiry topic. Hoop's portrait award and the
  quest's direction can be read afterward in the phone.
  Evidence: TB-005, TB-006.
- `SYS-2137` — Advancing across an eligible joined lantern edge
  pivots the traversed surface into the foreground. The next side
  offers its authored local route from the reached approach.
  The recording shows repeated crossings in both directions.
  Evidence: TB-002.
- `SYS-2138` — Evaluate the active editable pattern against
  its own reference. Credit the accepted panel while retaining
  the earlier matches. The complete four-panel set resolves
  the cage and returns to the room. Evidence: TB-003, TB-004.

### Constraint Genes

- Joined edges, available slider axes and four required matches
  are parameters of `SYS-2137`, `ACT-976` and `SYS-2138`.

### Information Genes

- `INF-685` — Read the reference motif, editable panel, currently
  available tracks and retained lock indicators separately.
  Evidence: TB-003, TB-004.
- `INF-686` — Read current registered identities in the phone's
  Birds view. Hoop's acquired portrait and count of one differ
  from the silhouettes of contacts still missing.
  Evidence: TB-005.

### Objective Genes

- `OBJ-004` — Bring each editable motif to its declared
  visual arrangement. Partial resemblance alone does not
  produce the observed panel credit. Evidence: TB-003, TB-004.
- `OBJ-378` — Free the caged bird inside the addressed puzzle
  and return to the merchant room with Hoop released. The
  later contact receipt records the successor exchange.
  Evidence: TB-004, TB-005.

### Time Genes

- No timing requirement is established for the cage. The recorded
  adjustment durations differ and the tracks remain available
  across unsuccessful positions.

## Reproducible transitions

| Before | Action | Visible result | Evidence |
| --- | --- | --- | --- |
| The avatar is on a supported College Lantern face. | Walk across an eligible joined edge. | The neighbouring face turns into view with its own reachable paths. Crossing back returns to the earlier face. | TB-002 |
| The merchant remains outside by Rudy and Zig can address the cage in the shop. | Interact at the cage. | The local view shows a reference above the editable motif and four initially dark indicators. | TB-003 |
| The first motif is editable. | Move its horizontal slider to the accepted alignment. | The first indicator is credited. The next motif offers two vertical tracks, with the prior credit visible. | TB-004 |
| Three panels have been credited. | Set the remaining motif through the two vertical tracks and the lower horizontal track. | The fourth indicator lights and the release animation returns the scene to the shop. | TB-004 |
| Hoop has been visibly released. | Complete the ensuing exchange and open the Birds page. | A separate award adds Hoop and the page shows her portrait and count one. Ameer becomes the next recorded lead. | TB-005, TB-006 |
| The phone view is open and the lead is available. | Check the map and close the phone. | Ordinary local walking resumes without playing the Ameer encounter. | TB-006 |

## Strategic and experiential structure

- The corner makes an already joined surface legible. Walking the
  seam changes the visible paths without granting a remote move.
- Each local motif supplies its own feedback. A wrong knob position
  leaves the current lock uncredited. Earlier accepted locks make
  completion legible independently of the currently selected rail.
- The released bird, registered contact and designated next inquiry
  are three visible states. Visiting the shop or completing only one
  motif does not produce the recorded contact.

## Replay and variation

- W1 and W2 spend different amounts of time on the current motifs
  and take different detours. Both show the four credits and the
  distinct reward. They do not isolate the precise trigger for the
  merchant's departure, slider values, a forced reset or reload persistence.

## Adjacent systems and history

- The release loop and role of the phone differ from changing an
  optical projection to make two disconnected surfaces connect.
- The demo's input instructions and later minigames belong outside
  the analysed commercial opening packet.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-107`, `ACT-976` | local walking, actionable conversation, available rail and displacement |
| System Behaviour | `SYS-1280`, `SYS-2137`, `SYS-2138` | recorded lead, joined side, current motif and accepted count |
| Constraint | none | coverage, adjacency and rail axes carried above |
| Information | `INF-685`, `INF-686` | sample and live pattern, lock progress, registered identities |
| Objective | `OBJ-004`, `OBJ-378` | visual alignment, captive release, room return |
| Time | none | no duration gate established |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `791` (`GAME-0001`–`GAME-0791`).
- Exact genome matches: none.
- Tied near matches: `GAME-0624` — Paradise Killer (`2 / 15 = 0.133333`); `GAME-0775` — Emio – The Smiling Man: Famicom Detective Club (`2 / 15 = 0.133333`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0624` — Paradise Killer | Directly navigate a district and acquire an actionable fact in dialogue. | The Paradise Killer scope deliberately consults case leads around Syndicate HQ. Zig crosses connected lantern faces and earns a new contact through her own local pattern manipulation and release. | Near, `2 / 15 = 0.133333` |
| `GAME-0775` — Emio – The Smiling Man: Famicom Detective Club | Complete a fact-bearing exchange and record the investigation's next subject. | Emio advances office topics, reflection and notebook review. Zig first completes a physical cage's pattern set, freeing the speaker before registering her and receiving the next topic. | Near, `2 / 15 = 0.133333` |

## Taxonomy impact

- Five definitions reused and five added. See
  [Taxonomy Change 533](../../../research/taxonomy-changes/TAXONOMY_CHANGE_533.md).
- No earlier definitions, signatures, platforms or combination records changed.

## Negative results

- Moving around the seam exposes a neighbouring surface. It does not
  supply evidence for edits to the authored route graph.
- Opening the cage and recording the contact are distinct events.
  Four indicators settle the rescue before the phone award is visible.
- No exact slider tolerance, universal control preset or bypass
  through the map was established.

## Delta summary

## New facts

- [Observation | Corroborated | High] A one-rail opening and
  three-rail last panel are evaluated against distinct visual targets.
- [Observation | Corroborated | High] The rescue precedes the phone
  receipt and next actionable investigation lead.

## New genes

- [Observation | Corroborated | High] Axial motif editing,
  joined lantern-face handoff, staged motif acceptance, local matching
  feedback and partial revealed contact roster.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_533` accepts
  five definitions. Existing boundaries remain authoritative.

## New questions

- Which underlying tolerance and coupling produce the last motif's
  observed acceptance?
- Which documented patches changed the launch-era macOS cage input
  mapping, if any?

## Next recommended game

- [Hypothesis | Limited | Medium] GAME-0793 Drill Dozer on the
  North American commercial Game Boy Advance release. Trace an early
  gear shift through a route or fixture that requires it.

## Why this game

- [Observation | Corroborated | High] The lantern approach and small
  cage separate world face exposure, local configuration acceptance
  and the later registration of a recruited contact.
