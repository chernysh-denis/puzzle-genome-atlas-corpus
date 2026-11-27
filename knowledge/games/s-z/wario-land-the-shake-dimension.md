---
game_id: GAME-0769
slug: wario-land-the-shake-dimension
game_title: "Wario Land: The Shake Dimension"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-965
  system:
    - SYS-036
    - SYS-037
    - SYS-1846
    - SYS-2090
    - SYS-2091
    - SYS-2092
    - SYS-2093
  constraint:
    - CON-068
  information:
    - INF-192
  objective:
    - OBJ-377
  time:
    - TIM-003
---

# Wario Land: The Shake Dimension

## Analysis scope

- Version / ruleset: original English European Nintendo Wii
  retail release, 26 September 2008. Stonecarving City,
  the first Ratl Ruins stage, from the final approach to its
  Merfle cage through the first timely return. The supported
  North American `Wario Land: Shake It!` trace corroborates the
  same local transitions. Disc bytes, native hardware and
  configured video mode are unverified.
- Structured analysis target: `PLAT-NINTENDO-WII`. See the
  [platform metadata](../../platforms/games.json).
- Entry: Wario reaches the ledge just right of the cage,
  with the red return blocks still present and no visible
  countdown. The earlier stage traversal is outside the scope.
- Primary decision loop: reach and grab the cage, which arms
  the timed return. Shake the Wii Remote while holding the
  cage to free the Merfle. Follow the newly available drop,
  take the left-facing dash launcher and steer and jump at
  speed through the changed route back to the starting gate.
- Positive exit: return through that gate with time remaining.
  Stop at the Stonecarving City stage-clear report with its
  separate time, coins, treasures and mission marks. The
  map's next enabled stage only corroborates settlement.
- Negative branch: merely reaching the cage and triggering
  the warning leaves the creature captive. Freeing it does not
  clear the stage. If the return countdown expires before
  reaching the starting gate, the manual specifies failure.
- Included: directly steered route movement and supported
  jumps, context-dependent held-cage shake, alarm before
  release, return-phase passages, dash launcher, compatible
  high-speed impacts, optional coin contact and timely exit.
- Excluded: entire outbound route, Ground Punch and its
  recovery gauge, bags and thrown enemies, the opening ship,
  mission optimization, retry specifics, bosses, swimming,
  other regions as analysis targets, and the Wii U reissue.
- Direct-play status: no personal Wii execution or native
  motion input trial. Nintendo's European manual explains the
  gesture. The local transitions were cross-checked with
  silent background frames from two attributed recordings.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| WSD-001 | Good-Feel developed the game Nintendo released for Wii in Europe on 26 September 2008. The analysed sequence is the first Ratl Ruins stage's captive and return. | Confirmed | Corroborated | High | P1; P2; P3; W1 18:18–18:56 |
| WSD-002 | Initial contact and grip light the alarm. The countdown starts after the warning while the cage is still intact. The observed initial allowance shows 2:30.00. | Observation | Corroborated | High | P2 pp. 14–15; W1 18:19–18:24; W2 13:16–13:21 |
| WSD-003 | Shaking while gripping bursts the cage and releases the Merfle. It then indicates the return route. This is separate from triggering the countdown. | Observation | Corroborated | High | P2 pp. 14–15, 20; W1 18:22–18:27; W2 13:20–13:25 |
| WSD-004 | The red supports by the cage are solid while it is held, then disappear when it opens. Beyond the resulting drop, a solid blue barrier blocks the nearby upper route. | Observation | Corroborated | High | W1 18:19–18:27; W2 13:17–13:24 |
| WSD-005 | Entering the left-facing dash machine sends Wario left at speed. He can retain the high-speed state while jumping, collect coins and break compatible route blocks by contact. | Observation | Corroborated | High | P2 pp. 23–25; W1 18:28–18:46; W2 13:25–13:42 |
| WSD-006 | The return ends successfully only at the original gate before expiry. The stage report distinguishes ordinary completion from optional missions. The PAL sample leaves two missions incomplete. | Observation | Corroborated | High | P2 pp. 14–15; P3; W1 18:46–19:02; W2 13:42–13:54 |

## Basic data

- Developer: Good-Feel. Publisher: Nintendo.
- Target: commercial European Wii disc, English presentation.
  The official product page also lists the later Wii U
  release. This record covers the original Wii rules only.
- Mechanical family: FAM-010. The active countdown and
  breakable route constrain live movement after the rescue.
- Sources checked 2026-11-27.

### Sources and limits

- P1. [Nintendo's European launch notice](https://www.nintendo.com/en-gb/News/2008/In-shops-tomorrow-Wario-Land-The-Shake-Dimension-250559.html)
  is dated 25 September 2008 and announces the original Wii
  commercial release for the following day.
- P2. [Nintendo of Europe English instruction booklet, RWLP](https://m1.nintendo.net/docvc/RVL/EUR/RWLP/RWLP_E.pdf).
  Printed pp. 14–15 distinguish the contact-initiated alarm,
  the held shake, the captive's guidance, timed exit and
  failure. Pages 20–21 distinguish the held shake from Ground
  Punch. Pages 23–25 describe the dash launcher and trajectory.
- P3. [Nintendo Online Magazine's developer interview](https://www.nintendo.com/en-gb/News/2008/Running-through-The-Shake-Dimension-250775.html)
  identifies the independent stage missions and ordinary goal.
  This establishes the intended difference between ordinary
  completion and optional records.
- W1. [World of Longplays, Mariofan98, European game](https://www.youtube.com/watch?v=IYYlZRiRtlQ).
  At 18:19 the cage is touched. The warning gives way to a
  visible 2:30.00 clock while it is still held. It breaks near
  18:24, the red blocks are gone immediately afterward, and
  Wario leaves the old screen by the drop. The launch is visible
  at 18:29–18:32 and the starting gate at 18:46–18:50. The
  report presents 2:07.20 remaining. The channel's general
  save-state disclaimer does not identify the underlying device
  or a specific intervention in this continuous slice.
- W2. [LongplayArchive, North American counterpart](https://www.youtube.com/watch?v=gCRuSHlpAt4).
  The uploader identifies the NTSC Wii ruleset. At 13:17–13:21
  the alarm, intact cage and release appear in the same order.
  The left launch follows near 13:28, with gate settlement
  around 13:44 and the report by 13:53. This corroborates the
  local sequence without establishing cross-region binary identity.

## Mechanical decomposition

### Action Genes

- `ACT-008`: move through the opened gap, then steer the
  dash and jump across the visible leftward return. WSD-004–WSD-006.
- `ACT-965`: shake the physical controller while the
  character is already gripping the captive cage. The cage
  responds in that held context. WSD-003.

### System Behaviour Genes

- `SYS-036`: jumping carries current horizontal motion and
  gravity across gaps between support surfaces. WSD-005.
- `SYS-037`: touching coins during the return credits loot
  without stopping the run. WSD-005.
- `SYS-1846`: a qualifying speed state breaks eligible
  blocks upon impact, allowing movement through them.
  The route's launch provides the initial speed. WSD-005.
- `SYS-2090`: initial grip on the intact cage arms a warning
  and return clock before the creature is freed. WSD-002.
- `SYS-2091`: shaking the held cage breaks it into debris
  and releases the captive, which supplies directional
  guidance on the subsequent route. WSD-003.
- `SYS-2092`: the completed release changes nearby solid
  return geometry. The red row stops blocking the drop, and
  the solid blue barrier channels movement away from the
  upper passage. WSD-004.
- `SYS-2093`: entry into the directional launch machine
  starts a high-speed ground run, with route control returned
  while the speed is still active. WSD-005.

### Constraint Genes

- `CON-068`: the post-contact allowance is an authoritative
  deadline. Zero before the exit fails the attempt under
  the booklet rule. No timeout experiment was conducted. WSD-002, WSD-006.

### Information Genes

- `INF-192`: the moving side view reveals the next local
  gap, platform and barriers. The freed Merfle adds a
  route cue and the remaining time is displayed. WSD-003–WSD-006.

### Objective Genes

- `OBJ-377`: credit the authored rescue and traverse back
  through the starting gate during the same attempt. The
  release alone leaves the return unresolved. WSD-006.

### Time Genes

- `TIM-003`: the return clock and movement advance in
  real time during steering and jumping. WSD-002–WSD-006.

## Reproducible transitions

| Start | Action | Result | Evidence |
| --- | --- | --- | --- |
| Cage intact and red blocks solid | Touch and grab the cage | The alarm lights. After the warning the timer starts while the captive is still held inside. | W1 18:19–18:23; W2 13:16–13:20 |
| Intact cage held during the countdown | Shake the Wii Remote | Cage fragments scatter, Merfle emerges, and the drop through the former red row becomes available. | P2 pp. 14–15, 20; W1 18:22–18:25; W2 13:20–13:23 |
| Drop open and blue row blocking the upper lane | Descend and enter the left-facing dash machine | Wario is propelled left in a steerable high-speed run. The Merfle points onward. | W1 18:25–18:33; W2 13:23–13:31 |
| Fast state active | Carry speed across the successive ledges and through compatible blocks | The avatar jumps and clears obstacles on contact while optional coin pickups credit loot. | W1 18:34–18:46; W2 13:31–13:42 |
| Merfle released and time still positive | Reach the original starting gate | The scene settles as cleared. Time, loot, treasures and independent mission results appear. | W1 18:46–19:02; W2 13:42–13:54 |

## Strategic and experiential structure

The cage creates an interval in which time can be spent
without the escape route yet being available. Once the captive
is freed, the old ledge no longer defines the same route. The
player needs the newly open drop and then controls how the
launch speed is carried into successive jumps. The clock and
local view guide decisions. Optional loot does not replace
the rescue and on-time exit.

## Replay and variation

Both traces start the clock at 2:30.00 and use the same
cage, drop, launch and original gate. The PAL trace reaches
the report at 2:07.20 remaining; the NTSC trace reports
2:08.50. The optional loot and mission results differ. These
are observed display values, not a measurement of elapsed
real time or regional clock equivalence.

## Adjacent systems and history

The controller also serves for Ground Punch and applies
different actions to thrown objects, swing fixtures and
vehicles. The move here is a context-specific held shake.
An independent analysis can cover the outbound puzzles,
other missions, checkpoint recovery or the Subwarine
exception without broadening this record.

## Normalised genome

- Action: ACT-008, ACT-965.
- System Behaviour: SYS-036, SYS-037, SYS-1846, SYS-2090,
  SYS-2091, SYS-2092, SYS-2093.
- Constraint: CON-068.
- Information: INF-192.
- Objective: OBJ-377.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `768` (`GAME-0001`–`GAME-0768`).
- Exact genome matches: none.
- Tied near matches: `GAME-0692` — Klonoa 2: Lunatea's Veil (`5 / 17 = 0.294118`); `GAME-0746` — Bonk's Adventure (`5 / 17 = 0.294118`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Klonoa 2: Lunatea's Veil (GAME-0692)](../g-l/klonoa-2-lunateas-veil.md) | ACT-008, INF-192, SYS-036, SYS-037, TIM-003 | Both combine direct side-view movement, live arcs, limited lookahead and incidental pickups. Klonoa carries a captured walker and spends it during a jump to reach a higher ledge. Wario's held shake releases an independent captive and enables a timed return through changed geometry. | Near, `0.294118`. |
| [Bonk's Adventure (GAME-0746)](../a-f/bonks-adventure.md) | ACT-008, INF-192, SYS-036, SYS-037, TIM-003 | Both require live timing across gaps with visible local hazards and optional pickups. Bonk changes airborne movement through repeated attack input and proceeds in the forward direction. Wario enters a preset launcher after the rescue and has to bring the timed attempt back to the starting gate. | Near, `0.294118`. |

## Taxonomy impact

Admit a held controller shake, a pre-release alarm, a
released guide, the rescue-linked route change and the
steerable fast state initiated by a stage fixture. Reuse
the existing attack-independent speed collision rule and
the rescue-then-extract objective. See
[TAXONOMY_CHANGE_511](../../../research/taxonomy-changes/TAXONOMY_CHANGE_511.md).

## Negative results

- Gripping the cage and seeing the warning do not yet
  free the Merfle or remove the red blocks.
- The scope does not treat the timed return as a ranking
  requirement or money-draining overtime.
- The samples do not establish the exact speed decay,
  every brake or hazard, or all contracts for red and blue
  blocks across later stages.

## Delta summary

Add Stonecarving City's European retail cage interaction
through its timed return to the starting gate.

## New facts

- The countdown is running before the held cage breaks.
- The released captive directs movement through a newly
  available route, while the settlement is still pending.
- The preset dash launch supplies speed while leaving subsequent
  jumps and route decisions to the player.

## New genes

ACT-965 and SYS-2090–SYS-2093.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

One action and four separate system behaviours. See
[TAXONOMY_CHANGE_511](../../../research/taxonomy-changes/TAXONOMY_CHANGE_511.md).

## New questions

With an original controller and a repeatable test save, delay
the shake after the warning to measure the independent deadline,
then test which landing, direction and collision conditions
actually cancel the launcher run.

## Next recommended game

Continue Selection 068 with Open Roads, the commercial
Xbox Series X|S release.

## Why this game

The same stage fixture prompts three different consequences:
an alarm at contact, a release through the held gesture and
a physical return still to be completed.

## Review status

Reviewed 2026-11-27. The Nintendo booklet and the two
recorded releases establish the qualified sequence. The
hardware, disc bytes and negative timeout remain untested.
