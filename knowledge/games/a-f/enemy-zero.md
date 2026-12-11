---
game_id: GAME-0981
slug: enemy-zero
game_title: Enemy Zero
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
  system:
    - SYS-215
    - SYS-2428
  constraint:
    - CON-767
  information:
    - INF-822
  objective:
    - OBJ-029
  time:
    - TIM-003
---

# Game: Enemy Zero — Read the VPS and release one close charged shot

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The empty corridor can contain an approaching hostile. The detector
reports its relative sector and proximity in separate audible changes.
The energy gun adds a short ready interval and an independent range limit.

## Analysis scope

- Version / ruleset: full original Japanese Sega Saturn first issue,
  WARP, December 13, 1996, `T-30001G`, `PLAT-SEGA-SATURN`.
  Disc 1 on the recorded Normal setting.
- Entry: after the locker-room weapon pickup, approach the first
  corridor defeat on basement level B1F. Laura already wears the VPS.
- Primary decision loop: use pitch to identify the relative direction
  and pulse spacing to judge the approach. Turn to face the unseen
  threat, hold to charge, and release while the gun is ready and the
  target is close enough.
- Exit: one close burst resolves the first local threat and Laura
  continues in the green-lit basement passages. Stop before the
  subsequent room and terminal tasks.
- Included: direct corridor movement and facing, the VPS cue in this
  exchange, one timed hold and release, short range and local defeat.
- Excluded: the Disc 0 tutorial as a campaign encounter, room-search
  operations, exact damage values and timings, gun-station refill and
  save-recorder budgets, later weapons, later multiple-enemy encounters,
  the Satakore reissue's Special Easy setting and the Windows port.
- Direct-play status: no independent Saturn session or disc checksum.
  A creator-identified original-Japanese-disc Normal capture on a
  Saturn shows the encounter. A muted inspection sampled the audio
  spectrum and frames with no device output. Button state, engine
  timing and numerical detection thresholds were not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| EZ-001 | RCGS catalogs the four-disc first Japanese Saturn issue as T-30001G, released December 13, 1996. The scoped encounter is on Disc 1 at recorded Normal difficulty. | Confirmed | Corroborated | High | P1, P2, R1 |
| EZ-002 | In live passages Laura can move and turn. The approaching threat remains unrendered as an ordinary aimed target before impact. | Confirmed | Corroborated | High | P2, R1, R2 |
| EZ-003 | VPS pitch tells front, either side or rear relative to facing. A head turn can change the cue without walking. Pulse spacing decreases with proximity. Its shared side tone does not identify left versus right by itself. | Confirmed | Corroborated | High | P2, P3, R1 |
| EZ-004 | A held attack prepares the early energy gun. Release fires only in its ready interval. A continued hold beyond that interval loses the ready charge and needs another charge. | Confirmed | Corroborated | High | P2, P3, R1, S2 |
| EZ-005 | An eligible burst still has short attack range. The B1F sample shows a close shot flash, a brief impact effect, and return to traversal. The target's approach and the charge state advance as real time elapses. | Confirmed | Corroborated | High | P2, P3, R1, R2, S1 |

## Basic data

- Release / origin: developed and published by WARP in Japan.
- Mechanical family: `FAM-010`, real-time system pressure. The
  target's approach and the held gun's readiness continue while
  the player reads tones, changes facing and chooses the release.
- Primary sources:
  - **P1** [Ritsumeikan Center for Game Studies package record](https://collection.rcgs.jp/page/PACKAGE0002204),
    Japanese release, package code, media count and publisher.
  - **P2** [Original Japanese instruction sheet, scan pages 5–6](https://archive.org/download/Enemy_Zero_1996_J_color/Enemy_Zero_1996_J_color.pdf#page=5),
    corridor movement, the diagrams of the three angular tone classes
    and spacing, and the hold-to-prepare and release-to-fire rule.
  - **P3** [North American Saturn manual, printed pages 11–13](https://segaretro.org/images/1/1e/Enemyzero_sat_us_manual.pdf#page=13),
    corroborates movement, the VPS and short range. It explicitly
    distinguishes holding beyond the ready interval from firing too
    far away. Uses the separate region only to corroborate those rules.
- Recorded play:
  - **R1** [HIGE-OJI/Higemaru, Japanese Saturn hardware run](https://www.youtube.com/watch?v=P3usbbFcID4&t=2485s).
    The author identifies a first issue, Normal difficulty and the
    standard controller. The first Disc 1 corridor defeat occurs at
    about 41:54. At 41:25–41:43 Laura walks and turns near crates and
    green-lit walls while the VPS tones change. Audio analysis of
    the published soundtrack detects a repeatable change between
    two prominent pitch bands in this part of the approach.
    At 41:45 the weapon is raised. Around 41:47 and 41:53 visible
    particles surround the raised gun, separated by a reorientation.
    The white discharge flash near 41:54 and the short impact effect
    at 41:55 are followed by a brief animation. The clip returns
    to live basement movement by 42:20. The digitized pitch bands
    are evidence in this capture, not a calibration of the detector.
  - **R2** [Marukatsu Retro Game, Japanese Saturn Disc 1 capture](https://www.youtube.com/watch?v=KDYm4CW7YQc&t=1771s),
    chapter labelled finding and defeating the enemy by sound. It
    supplies an independent view of the first defeat before Kimberly.
- Secondary sources:
  - **S1** [Sega Saturn Life's Japanese route guide](https://segasaturn-life.com/enemy-zero-game-guide/),
    identifies the B1F defeat after the locker-room visit. It is used
    for route identification, not to assign the difficulty of R1.
  - **S2** [Game Catalogue's Japanese system account](https://w.atwiki.jp/gcmatome/pages/2507.html),
    distinguishes the shared left/right cue from front and rear,
    early or late holds from a useful release, and the short range
    from charge and ammunition.

## Mechanical decomposition

### Action Genes

- `ACT-008`: walk and turn in the active corridor to change position
  and relative facing. EZ-002, EZ-003.
- `ACT-161`: aim the carried gun along the inferred approach and
  commit one direct burst at the reachable threat. EZ-004, EZ-005.

### System Behaviour Genes

- `SYS-215`: a valid aimed discharge can defeat the live hostile
  before its approach ends Laura's attempt. EZ-002, EZ-005.
- `SYS-2428`: the held charge opens a bounded ready interval.
  Releasing too early cannot fire. Holding too long loses readiness
  without a shot. EZ-004.

### Constraint Genes

- `CON-767`: an enemy ahead must also intersect the burst's short
  reach to be hit. This is distinct from the emission gate. EZ-005.

### Information Genes

- `INF-822`: the worn detector reports relative sector in pitch and
  approach in pulse density, without a rendered target position.
  EZ-002, EZ-003.

### Objective Genes

- `OBJ-029`: clear the local exchange by defeating its one scoped
  hostile, then resume movement. EZ-005.

### Time Genes

- `TIM-003`: accept turn, charge and release while the hostile
  continues its approach. EZ-003–EZ-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Laura in B1F with the detector and gun | Walk, stop and turn as the VPS sounds | Facing changes which pitch class represents the unseen threat. Shorter spacing signals increasing proximity | EZ-002, EZ-003 |
| The target is ahead but the gun is unready | Hold the fire input | A full charge opens a brief ready interval. A release before it cannot discharge | EZ-004 |
| Gun ready and threat still beyond effective range | Release too soon spatially, or keep holding past the ready interval | A burst can fall short in the first case. In the second the charge expires without firing | EZ-004, EZ-005 |
| Ready charge and very close frontal approach | Release the input before expiry | The close hit ends the observed threat and Laura can continue in B1F | EZ-005 |

## Strategic and experiential structure

The pitch reports a sector, so a side cue alone cannot decide
left versus right. A turn can resolve that ambiguity without
walking farther. The timing decision aligns two ranges: the
ready interval of the gun and the very short reach of the burst.

## Replay and variation

On the Japanese first release use Disc 1 and the ordinary Normal
route. At the matching B1F corridor approach listen for repeated
signals while turning. Notice the difference between changing
pitch with facing and changing cadence with distance. Charge as
the enemy approaches and release in the short overlap between
readiness and reach. The successful run shows the result of that
overlap. Early-release and expiry branches are documented in the
rules and compared descriptions, with no measured in-engine cutoff.

## Adjacent systems and history

Disc 0 offers practice and is separate from this encounter.
Station refills restore the weapon's stock, an operation separate
from preparing a burst with a held input. Multiple tracks may
overlap later, and later weapons or releases can change other
parts of the rule. Those variations stay outside this first shot.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-161 | Turn and move, then aim and release a direct shot |
| System Behaviour | SYS-215, SYS-2428 | Resolve the hostile exchange and maintain a bounded ready interval |
| Constraint | CON-767 | Require the unseen enemy to be inside the energy burst's reach |
| Information | INF-822 | Encode relative sector by pitch and proximity by pulse cadence |
| Objective | OBJ-029 | Defeat one hostile in the scoped exchange |
| Time | TIM-003 | Accept decisions while the enemy closes and readiness advances |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `980` (`GAME-0001`–`GAME-0980`).
- Exact genome matches: none.
- Tied near matches: `GAME-0550` — Ghost of Yōtei (`5 / 12 = 0.416667`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Ghost of Yōtei (GAME-0550)](../g-l/ghost-of-yotei.md) | ACT-008, ACT-161, OBJ-029, SYS-215, TIM-003 | The Snake is a visible duel opponent with visual attack cues, readable condition and a separate parry response. Enemy Zero supplies a sector and proximity from tones and makes the attempted shot depend on a brief held-charge window and very short range. | Near, `0.416667`. |

## Taxonomy impact

- Add `SYS-2428` and `INF-822`, reuse six existing genes and add no
  combination. See [Taxonomy Change 717](../../../research/taxonomy-changes/TAXONOMY_CHANGE_717.md).

## Negative results

- A side cue doesn't distinguish left from right on its own.
- A ready weapon and a frontal bearing don't guarantee that the target
  is close enough for the burst.
- Waiting indefinitely after charging does not bank the shot.

## Delta summary

Separate the two acoustic cues and turn without waiting for a visual
target. Release one burst when charge readiness overlaps short reach.

## New facts

- [Confirmed | Corroborated | High] Pitch and pulse spacing report
  different parts of the unseen approach (EZ-003).
- [Confirmed | Corroborated | High] The held charge's ready interval
  and the shot's range are independent gates (EZ-004, EZ-005).

## New genes

- [Observation | Corroborated | High] `SYS-2428`, hold to enter
  a ready interval and lose readiness on continued hold past expiry.
- [Observation | Corroborated | High] `INF-822`, encode relative
  sector and proximity in separate acoustic parameters.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_717` records two
  additions and six reuses.

## New questions

- How reliably can the player separate two simultaneously active VPS
  rhythms while turning? The observation only tests one scoped exchange.
