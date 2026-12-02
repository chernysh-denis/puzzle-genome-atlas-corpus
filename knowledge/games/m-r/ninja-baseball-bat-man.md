---
game_id: GAME-0789
slug: ninja-baseball-bat-man
game_title: Ninja Baseball Bat Man
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
  system:
    - SYS-215
    - SYS-2131
  constraint:
    - CON-915
  information:
    - INF-683
  objective:
    - OBJ-392
  time:
    - TIM-003
---

# Game: Ninja Baseball Bat Man

## Analysis scope

- Version / ruleset: Irem's full commercial 1993 M92 arcade release,
  English World set (`nbbatman` in MAME's board register), one player
  controlling Captain Jose. Switched cabinet settings and exact
  identity of the binaries used by the recordings remain unverified.
- Structured analysis target: `PLAT-ARCADE-CABINET`, original credit
  at the start of Stage 1 in Seattle through the first hangar threshold.
- Primary decision loop: move across the exterior floor to line up
  within reach of a hostile. Connect with the opening attack and choose
  the next strike while the current string is eligible. Reposition when
  a contact goes down or another approaches. Follow the advance cue and
  use the physical opening when the shutter breaks away.
- Entry: fresh solo Captain Jose credit, on the apron before the first
  live combat. The recorded health bar, `REST 1` and countdown at 99
  describe W1, without specifying universal cabinet defaults.
- Exit: Jose moves from the ochre apron across the first hangar doorway
  onto the interior floor after the shutter fragments separate. The
  original credit continues. The next interior fight is beyond this cut.
- Included: continuous planar movement, current contact reach, branching
  basic ground strikes, opposing pressure, countdown, the advance cue
  and physical release of the witnessed threshold.
- Excluded: other characters as play targets, multiplayer, advanced
  specials and their vitality costs, later encounters, Windy Plane,
  continues, operator settings, exact input windows, hitboxes and proof
  of the internal shutter trigger.
- Direct-play status: no local cabinet or emulator execution. Muted
  frame review of a solo Irem-credit recording grounds the observed
  route. The written move list grounds button branches. A separate US
  co-op recording corroborates the visible cue and doorway sequence
  without establishing identical combat thresholds or timings.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `NBB-001` | The original commercial game is Irem's 1993 arcade title. The M92 register distinguishes the World, US and Japanese sets. | Confirmed | Corroborated | High | P1, P2, S1 |
| `NBB-002` | The player can move across the apron and along its depth before striking a nearby opponent. Attack and Jump are separate controls. | Observation | Corroborated | High | P2, W1 1:10–1:25, S2 sections 1–3 |
| `NBB-003` | Jose's opening ground attack must hit to expose the next branch. A and forward+A select different continuations. Successive links similarly require the preceding hit. | Observation | Limited | Medium | S2 section 3.1 for inputs. W1 1:35–1:38 shows strikes and reactions without an input trace |
| `NBB-004` | In the solo sample the live HUD shows Jose's score, health, reserve and a decreasing timer. The upper-right advance cue appears before the shutter releases. | Observation | Corroborated | High | W1 1:11, 1:27 and 1:37.7, W2 near 1:09 |
| `NBB-005` | The foreground entry shutter is visibly closed during the last exterior exchanges, breaks into pieces, then leaves room for Jose to cross under player control. | Observation | Corroborated | High | W1 1:35–1:40.7, W2 1:12–1:14 |
| `NBB-006` | The solitary capture shows a last foreground hit and a displaced opponent before the shutter animation. The exact internal event that removes collision is undetermined. | Observation | Limited | Medium | W1 1:37.3–1:38.3, sampled at about one third of a second |

## Basic data

- Release / origin: Irem, 1993, coin-operated arcade.
- Platform: original M92-based cabinet World release, published by Irem.
- Mechanical family: real-time system pressure (`FAM-010`).
  The player chooses spacing and a follow-up while opponents and the
  current timer can change the situation.

### Sources and limits

- P1 — [Drew Maniscalco's creator history](https://ninjabaseballbatman.com/the-history-of-nbbm/).
  The original project creator identifies the physical commercial arcade
  game, development history and players. This is not a source for hitboxes.
- P2 — [Irem's original sales flyer](https://flyers.arcade-museum.com/videogames/show/98).
  Printed promotion describes the cabinet and stylised batting combat.
  The archive provides the flyer image, not a playable copy.
- S1 — [MAME's M92 board implementation](https://github.com/mamedev/mame/blob/master/src/mame/irem/m92.cpp).
  The `GAME` registrations distinguish `nbbatman` (World),
  `nbbatmanu` (US), and `leaguemn` (Japan). No game binary is used.
- S2 — [Goh_Billy's arcade move list, v5.0](https://gamefaqs.gamespot.com/arcade/568361-ninja-baseball-bat-man/faqs/53661).
  Sections 2 and 3.1 document common controls and Jose's ground branch
  conditions. Exact input sequences depend on this attributed player
  account and are not demonstrated by the footage alone.
- W1 — [AL82 solo arcade playthrough](https://www.youtube.com/watch?v=Ecf3Aedcujc).
  Title sequence carries Irem Corp. credit. The Seattle opening shows
  solo Jose, ordinary contact, the upper-right cue and the first
  doorway. Examined stills from 1:08–1:42 with finer steps near the shutter.
  The uploader does not provide an input trace or binary checksum.
- W2 — [Overall Games' Jose and Roger arcade clear](https://www.youtube.com/watch?v=t6-xe25oNUI).
  US Irem America title credit and two active players. Early cues,
  fragments and traversal are corroborating evidence for visible states.
  Differences in hardware identity, number of opponents and release
  timing are outside this capture comparison.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Move Jose directly across and into the depth of the
  current apron. Position near the target before selecting a strike or
  move through the exposed doorway. Evidence: NBB-002, NBB-005.
- `ACT-161` — Face a reachable opponent and swing the current bat in
  real time. Starting from a different lane can leave it outside reach.
  Evidence: NBB-002–NBB-003.

### System Behaviour Genes

- `SYS-215` — Jose and hostile bodies continue to act while strikes
  resolve against their current position and state. A hit can interrupt
  or displace a target. Evidence: NBB-002, NBB-005–NBB-006.
- `SYS-2131` — A connected basic hit exposes the next link. In Jose's
  standing sequence the neutral A and forward+A variants can choose
  different links. A missed opener cannot supply the required hit.
  Evidence: NBB-003.

### Constraint Genes

- `CON-915` — An encounter-linked shutter has a closed state and
  a later fragmented state. Travel across its actual threshold is
  available after release. A proximity cue by itself is insufficient
  to establish that the physical boundary has released.
  Evidence: NBB-004–NBB-006.

### Information Genes

- `INF-683` — Direction/advance feedback appears during ongoing play.
  The shutter and visible floor geometry distinguish that guidance
  from the actual travel opening. The same view shows the current
  credit's score, health, reserve and clock. Evidence: NBB-004–NBB-005.

### Objective Genes

- `OBJ-392` — Reach the interior across the first local combat
  threshold after it releases while the same credit stays live.
  Crossing, rather than the cue or animation, is the exit of this
  packet. Evidence: NBB-004–NBB-005.

### Time Genes

- `TIM-003` — The countdown decreases while the player repositions and
  attacks. W1 goes from 99 to 92 in the bounded footage. Terminal timeout
  resolution lies outside the observed packet. Evidence: NBB-004–NBB-005.

## Reproducible transitions

| Before | Action | Resolution | Evidence |
| --- | --- | --- | --- |
| First live approach with one hostile within local reach | Move into its lane and face it | The current bat can meet the hostile and produce a hit reaction | NBB-002 |
| Jose standing with no confirmed hit | Press A from reach | The opening hit can expose a continuation. An opener that misses cannot expose that hit-dependent choice | NBB-003 |
| The opener has hit | Press neutral A or forward+A while the link remains eligible | S2 reports an eye-poke branch or a bat uppercut, respectively. Future branches still require the latest hit | NBB-003 |
| Advance cue is flashing while the exterior shutter is closed | Read the cue and continue to fight at the jamb | At 1:37.7 the route cue and shutter fragments are visible alongside a displaced hostile. The cue also appeared while the shutter was still closed | NBB-004–NBB-006 |
| The shutter fragments clear the threshold | Move Jose onto the other floor texture | W1 crosses around 1:40.7 with the same score and reserve, timer at 92 and no stage-result screen | NBB-005 |

## Strategic and experiential structure

- Step into effective reach before spending the opening swing. Reposition
  if a hit sends its target away or another hostile threatens from a
  different depth.
- Choosing the continuation is local and conditional on a successful
  previous strike. The recorded route advances under pressure as the
  encounter opens, without a separate menu confirmation.
- The visual cue identifies progress, and the physical shutter tells
  the player whether the apron-to-interior route is ready.

## Replay and variation

- This study fixes solo Jose. The US co-op capture observes other
  actions and a different elapsed time with the same doorway geometry.
- The route witness does not establish exact enemy counts as gate
  inputs, region parity or universal console-independent timings.

## Adjacent systems and history

- The target precedes modern licensed archive presentations. Such
  releases can carry different controls or runtime options.
- Hit-gated branching differs from an unconditional attack cycle.
  Advance feedback also differs from an immediately released path.

## Normalised genome

| Type | Active gene IDs | Parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161` | planar traversal, facing, direct bat strike |
| System Behaviour | `SYS-215`, `SYS-2131` | real-time contact and hit-confirmed input branch |
| Constraint | `CON-915` | physical shutter state |
| Information | `INF-683` | advance prompt and independent visible entry state |
| Objective | `OBJ-392` | continuing credit through the hangar threshold |
| Time | `TIM-003` | live countdown |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `788` (`GAME-0001`–`GAME-0788`).
- Exact genome matches: none.
- Tied near matches: `GAME-0550` — Ghost of Yōtei (`4 / 13 = 0.307692`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0550` — Ghost of Yōtei | Direct movement, aimed attacks, continuous hostile combat and real-time input. | Here a hit branches a short basic strike string and an authored shutter opens to a continuing route. Ghost of Yōtei scopes ordered responses and the health of a named opposing duellist. | Near, `4 / 13 = 0.307692` |

## Taxonomy impact

- Four definitions reused and four added. See
  [Taxonomy Change 530](../../../research/taxonomy-changes/TAXONOMY_CHANGE_530.md).
- No existing game signature, combination or platform definition changes.

## Negative results

- The advance cue cannot prove that every required enemy is defeated
  or that the shutter is passable. The earlier cue and closed shutter
  can coexist.
- The footage after the final exterior strike does not isolate whether
  collision, a defeat flag or an authored script triggers the destruction.
  It supports the state transition only.
- W2 does not supply solo execution, identical enemy counts or an exact
  parity claim across regions.

## Delta summary

## New facts

- [Observation | Corroborated | High] The advance cue and the release
  of the physical shutter are distinct events, NBB-004–NBB-005.
- [Observation | Limited | Medium] Jose branches from a prior landed
  strike according to the chosen button and direction, NBB-003.

## New genes

- [Observation | Corroborated | Medium] Added a hit-confirmed ground
  string, encounter-bounded shutter, advance feedback and continuing
  credit at the physical threshold.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | Medium] `TAXONOMY_CHANGE_530`
  adds four definitions while preserving the earlier corpus.

## New questions

- Does shutter destruction use a final-hit flag, a collision, a camera
  threshold or a separate encounter-state event?
- What exact input windows separate standing follow-ups from a new opener?

## Next recommended game

- [Hypothesis | Limited | Medium] GAME-0790 Kena: Bridge of Spirits
  on the full commercial PS4 base release. Trace the first Rot
  command that changes a fixture or the traversable route.

## Why this game

- [Observation | Corroborated | High] The bounded exterior links local
  hit-confirmation with a separate visual and physical passage state.
