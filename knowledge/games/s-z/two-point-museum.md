---
game_id: GAME-0798
slug: two-point-museum
game_title: Two Point Museum
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-981
    - ACT-982
  system:
    - SYS-2148
    - SYS-2149
    - SYS-2150
  constraint:
    - CON-062
    - CON-185
  information:
    - INF-131
    - INF-691
  objective:
    - OBJ-395
  time:
    - TIM-003
---

# Game: Two Point Museum

## Analysis scope

- Version / ruleset: English commercial macOS Steam base game,
  application 2185060, released March 4, 2025. The packet reconstructs
  the launch-period base tutorial from firsthand desktop recordings and
  developer materials. The publisher lists native macOS support. The
  precise recorded binaries and native macOS parity are unverified.
- Structured analysis target: `PLAT-MACOS`, Memento Mile's
  repeat expedition to Greasy Fields and exhibition of the return.
- Entry: the earlier Greasy Fields return and Amber are already credited in
  the witnessed save. There are four Prehistory exhibits on display.
  During `Tarred & Weathered`, return to the helipad and select the
  unlocked Greasy Fields location on the Bone Belt map.
- Primary decision loop: review the destination, assign an eligible
  Prehistory Expert, compare the trip approaches and choose cargo against
  the possible events. Commit the priced trip. The assigned worker boards
  and leaves while the museum continues to run. Open the crate after the
  helicopter returns, then choose whether to place the exhibit or store it.
  Confirm a compatible location for the placed exhibit.
- Exit: the returned Helix Fossil occupies an accepted dry floor location
  and the display objective reaches five Prehistory exhibits. Stop
  before the next mapped site is addressed.
- Included: destination and role requirements, approach and rank preview,
  one typed cargo intervention, priced dispatch and autonomous elapsed
  trip, returned crate reveal and storage alternative, spatial placement,
  local display feedback and display-objective credit.
- Excluded: the pre-placed tutorial crate, the first Amber expedition,
  staff-room building and hiring as independent systems, new-site unlock
  rules, multi-part skeleton assembly, replenishing cargo, decorative
  optimization, visitor economy, injury treatment, loans, DLC, early
  access to the Explorer Edition as a target, and post-launch survey
  revisions and guaranteed exhibit selection.
- Direct-play status: no local execution, controlled save, or verified
  input trace. The primary recording is attributed to PC and published
  after the commercial base launch. The corroborating tutorial was
  published during Explorer Edition's advance access. Its ordinary
  Greasy Fields route is used only where it agrees with the released
  commercial route. Both reviewed as silent background frames.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `TPM-001` | The commercial base product is available on macOS via Steam. Memento Mile is the opening Prehistory location. The footage does not prove native macOS execution or build identity. | Observation | Corroborated | High | P1, P2, P3, W1, W2 |
| `TPM-002` | Greasy Fields shows a Prehistory Expert requirement, discovered finds and survey information. Setup selects a named roster member and an approach. In the witnessed panels Safe has seven days and +5% survey, while Detailed previews fourteen days and +15% survey. | Observation | Corroborated | High | W1, W2 |
| `TPM-003` | Choosing First Aid Kit during setup removes an injury event. The `Stepped in Tar` card changes to the prevented state while the other possible events remain. This prevents a listed event before departure and does not heal a current injury. | Observation | Corroborated | High | W1, C1 |
| `TPM-004` | A separate Start command launches the configured trip, debits the displayed cost and sends the assigned staff member toward the helicopter. The off-site task advances on the running museum clock, during which other management remains possible. | Observation | Corroborated | High | P3, W1, W2 |
| `TPM-005` | After the return, opening the physical crate reveals the expedition result and offers place now or send to inventory. Both observed repeat trips disclose Helix Fossil. This does not establish the full rule that selects the reward or its quality. | Observation | Corroborated | High | P3, W1, W2 |
| `TPM-006` | Direct placement moves the revealed exhibit into a floor preview. Invalid placement can be rejected. The scoped display is accepted on dry clear floor. Its description distinguishes base Buzz, conditional bonus and the dry climate check. | Observation | Corroborated | High | W1, W2, P4 |
| `TPM-007` | The objective counts placed Prehistory exhibits. During the repeat trip the tracker has four of five; after placement it shows the completed line and advances the tutorial prompt. Merely opening the crate does not establish a placed exhibit. | Observation | Corroborated | High | W1, W2 |

## Basic data

- Release / origin: Two Point Studios, published by SEGA, 2025.
- Platform: macOS Steam, English base game. PC-attributed
  presentation in the recordings supplies rule evidence under the
  separate macOS product documentation.
- Mechanical family: ordered dependency sequencing (`FAM-017`).
  A selected site, eligible expert, remote trip, reveal and
  compatible placement must be settled in order to credit the display.

### Sources and limits

- P1 — [Steam commercial base application](https://store.steampowered.com/app/2185060/Two_Point_Museum/).
  Identifies the purchasable release, app, publisher and macOS requirements.
- P2 — [SEGA launch and platform FAQ](https://support.sega.com/hc/en-gb/articles/33034332924689-GENERAL-FAQs).
  Explicitly lists Apple macOS via Steam and separates the March 4 base release
  from the five-day Explorer advance-access window.
- P3 — [Two Point Studios launch article](https://www.twopointstudios.com/it/node/2314).
  Identifies Memento Mile, expedition discovery and museum display.
- P4 — [Developer on placement and discovery updates](https://www.twopointstudios.com/index.php/pl/node/2378).
  Later update documents exhibit placement bounds and changes to discovery,
  strengthening the distinction between release and later rules.
- P5 — [Later guaranteed-choice feature](https://www.twopointstudios.com/pl/node/2559).
  Selecting a specific previously found exhibit at maximum survey is
  documented for a later update and remains outside the launch tutorial.
- W1 — [Matty Hills commercial launch-period PC route](https://www.youtube.com/watch?v=B4Iym76C15k&t=622s).
  The earlier 7:49–7:57 views compare Safe and Detailed. Around 10:25 the
  repeat destination shows one of four finds and 15% survey. At 10:33–10:37
  the cargo changes the injury card, Walter Portillo is assigned and a
  Safe seven-day trip for 1,000 is ready. At 10:39 the cash is 1,000 lower
  and the staff movement phase is shown. At 11:24–11:30 the crate and
  Helix Fossil appear. Between 11:36 and 11:40 the floor placement is
  accepted and the display objective completes.
- W2 — [Power Plays opening tutorial witness](https://www.youtube.com/watch?v=FLiw8HC3Tac&t=929s).
  Alternate recording published February 27, 2025. The map and approach
  panel are visible around 7:25–9:00. The repeat return is visible at
  15:29–15:37 and the Helix Fossil is placed on a different floor location
  at roughly 15:41–15:49. The 17:53 Rip Row crate is a different expedition.
- C1 — [Independent written Memento Mile route](https://www.neoseeker.com/two-point-museum/Memento_Mile1).
  Describes the repeat setup and First Aid Kit mitigation. Use the film for
  the observed choices and results.

## Mechanical decomposition

### Action Genes

- `ACT-981` — Select the addressed expedition as a site, a compatible
  crew member, one approach and cargo, then authorize it with Start.
  TPM-002–TPM-004.
- `ACT-982` — Choose Place Exhibit and confirm where the owned fossil
  goes in the museum. This is a site selection for a recovered object.
  TPM-005–TPM-006.

### System Behaviour Genes

- `SYS-2148` — Dispatch the assigned worker and helicopter on a paid
  autonomous trip. Settle the outing, then return its crate. TPM-004.
- `SYS-2149` — Open the returned package to show an identified specimen.
  Offer display planning and inventory storage as separate next states.
  TPM-005.
- `SYS-2150` — Attach the First Aid Kit to remove one matching injury
  event from the departure forecast. Other possible cards remain. TPM-003.

### Constraint Genes

- `CON-062` — The display footprint needs clear, compatible position in
  the facility. The museum can reject positions overlapping an existing
  fixture. TPM-006.
- `CON-185` — The trip must be staffed by a compatible available museum
  worker. Assigned staff are occupied while the selected trip is under way.
  TPM-002, TPM-004.

### Information Genes

- `INF-131` — The exhibit preview shows placement feedback. Dry climate
  is checked separately from the area's attraction bonus. TPM-006.
- `INF-691` — Expose site survey and discoveries, crew fit, the updated
  date/cost forecast, and event cards before commitment. TPM-002–TPM-003.

### Objective Genes

- `OBJ-395` — Count compatible placed public exhibits toward the local
  target. In this case the fifth displayed Prehistory object crosses
  the threshold, after expedition and reveal have already occurred.
  TPM-007.

### Time Genes

- `TIM-003` — Running museum simulation advances the expedition while
  the player can edit the floor and manage other objects. TPM-004.

## Reproducible transitions

| Before | Action | Result | Evidence |
| --- | --- | --- | --- |
| In the launch-period tutorial at Greasy Fields before committing the repeat. | Open Setup, fill the Prehistory staff slot and inspect the Safe forecast. | The staffed Safe configuration shows seven days, 1,000 and +5% survey. The earlier Detailed preview on the same site shows fourteen days and +15%. | TPM-002 |
| The crew choice is ready and `Stepped in Tar` is a possible injury. | Choose First Aid Kit in the cargo slot. | The one injury card is marked as prevented. Other possible results remain in the forecast. | TPM-003 |
| Safe has an eligible expert assigned and its remaining choices have been confirmed. | Start the trip and keep the museum clock running. | The cash changes from 102,032 to 101,032 in the captured transition. The worker heads for the helicopter. The museum keeps operating until the crate comes back. | TPM-004 |
| The return is complete and a closed crate is available. | Inspect and use Open. | Helix Fossil is revealed. Place Exhibit and Send to Inventory become distinct choices. | TPM-005 |
| Four Prehistory objects are displayed and the fifth is a preview. | Confirm the new fossil on a usable dry floor position. | The fossil persists on the floor and the Prehistory display line is checked. The tutorial shows the next prompt. | TPM-006–TPM-007 |

## Strategic and experiential structure

- The travel approach changes what is being traded away before the job
  starts. At the observed destination a longer plan can increase survey
  progress even though the available exhibit quality cap is still shown.
- Cargo changes the available future event pool. It is chosen before the
  funding and staff time are committed. Its effect on the injury card is
  visible independently of which unblocked event eventually appears.
- A discovery can be held for later. A currently displayed exhibit adds
  to the tutorial count only after a compatible position is finalized.

## Replay and variation

- Both routes place Helix Fossil following the repeat Greasy Fields trip.
  They choose different display locations. This does not establish a
  universal scripted reward or an exact probability for any named find.
- The first journey in W1 returns a different exhibit. It is an entry
  prerequisite in the observed save, not part of this timed round trip.

## Adjacent systems and history

- The next tutorial goal reveals a different destination. Its unlock
  and partial skeleton rules are separate from this packet.
- Update 2.0 changes survey behavior and Update 10.0 describes explicit
  selection of a known reward at full survey. Those settings do not supply
  assumptions about the early launch witnesses.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-981`, `ACT-982` | location, worker, approach, cargo, confirmation, floor placement |
| System Behaviour | `SYS-2148`, `SYS-2149`, `SYS-2150` | paid timed trip, crate reveal and routing, injury-card suppression |
| Constraint | `CON-062`, `CON-185` | legal footprint, available expert and staffed slot |
| Information | `INF-131`, `INF-691` | live exhibit feedback, planned trip and event forecast |
| Objective | `OBJ-395` | five displayed Prehistory exhibits |
| Time | `TIM-003` | running museum clock and independent work |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `797` (`GAME-0001`–`GAME-0797`).
- Exact genome matches: none.
- Tied near matches: `GAME-0265` — Bloons TD 6 (`3 / 23 = 0.130435`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0265` — Bloons TD 6 | Static object footprint and visual placement feedback while a simulation can keep advancing. | Bloons TD 6 places purchased defenders against threats on a fixed path. The museum commissions an away team, opens its returned crate and places the owned specimen to credit a display target. | Near, `3 / 23 = 0.130435` |

## Taxonomy impact

- Reuse four Active definitions. Add seven for the expedition setup,
  autonomous operation, returned exhibit routing, cargo intervention,
  observable forecast, compatible exhibit placement and display
  objective. See
  [Taxonomy Change 538](../../../research/taxonomy-changes/TAXONOMY_CHANGE_538.md).

## Delta summary

## New facts

- [Observation | Corroborated | High] First Aid Kit removes a displayed
  compatible injury event before departure. The visible objective is tied
  to placement of the returned object rather than its crate reveal.
- [Observation | Corroborated | High] A crew member undertakes the paid
  trip without direct field control. The rest of the museum continues.

## New genes

- [Observation | Corroborated | High] `ACT-981`, `ACT-982`, `SYS-2148`,
  `SYS-2149`, `SYS-2150`, `INF-691` and `OBJ-395`.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_538` records the
  seven definitions. Older definitions and game signatures remain unchanged.

## Negative results

- [Observation | Limited | High] No tested probability or complete quality
  rule. The two outcomes and the available rewards menu do not prove that
  every repeat expedition will uncover the same exhibit.
- [Observation | Corroborated | High] Scouted location, completed trip,
  revealed item and accepted placement can be observed as distinct states.

## Follow-up

- Repeat the route on a controlled native macOS build before assessing
  launch-to-current parity, survey thresholds and unsupported-floor behavior.
