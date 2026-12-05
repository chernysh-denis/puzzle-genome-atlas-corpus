---
game_id: GAME-0854
slug: lonely-mountains-snow-riders
game_title: "Lonely Mountains: Snow Riders"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1031
  system:
    - SYS-1181
    - SYS-2247
  constraint: []
  information:
    - INF-179
    - INF-741
    - INF-742
    - INF-743
  objective:
    - OBJ-418
  time:
    - TIM-003
---

# Game: Lonely Mountains: Snow Riders — Blue Eisige Allee

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The route, skis, number of splits and thresholds are parameters.

## Analysis scope

- Version / ruleset: the English commercial Xbox Series X|S
  digital base game from Megagon Industries, released January 21,
  2025, Xbox product 9PF3MC3V9Q27. The primary release-period witness
  is labelled Xbox Series X review-code footage. It does not expose
  the package build, which is not inferred from a PC patch.
- Structured target: PLAT-XBOX-SERIES. Solo timed descent, Tannenstein,
  Eisige Allee, Blue Slope, with starting Lynx skis.
- Entry: select the trail and inspect its targets, then start from
  the first of six sections. Local training supplies the available
  commands independently of the main descent footage.
- Primary decision loop: read snow, ledges and rocks in the immediate
  downhill view, steer and choose the line while moving, cross split
  boundaries and recover from a crash. The current segment clock
  restarts at the credited boundary. Previously credited time and the
  added fall stay recorded.
- Positive terminal: cross the finish and reach the six-section Times
  result. The launch-period capture reports 02:03.52 and four crashes.
  Optional challenge marks and the route unlock are separate output.
- Excluded: online competition, Zen and its placed flag, later
  Free Ride and Trick Mode, daily play, alternate equipment, other
  trails, replays and the review's performance montage. This report
  records one observed ruleset without extrapolating its listed
  thresholds to other witnesses or installed revisions.
- Direct-play status: no personal Xbox Series execution, build
  authentication or recorded controller inputs. The launch-period
  captures were inspected as background frames with audio off.
  The lead capture contains a labelled settings montage before the
  finish segment. The end result is visible. The footage does not
  continuously record every intervention of that descent.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `LM-001` | The Xbox base product is a solo or multiplayer ski descent game. The selected witness enters Tannenstein, Eisige Allee, Blue Slope with Lynx skis. | Observation | Corroborated | High | P1, W1 1:38–2:08. |
| `LM-002` | Xbox training identifies RT for movement, A for crouch and LT for brake. It distinguishes a short jump by holding RT in flight and a long jump by releasing it in flight. | Observation | Direct | High | W2 2:40–5:25, especially the jump prompt at 4:50. |
| `LM-003` | The course card lists independent time and fall targets and a paired target. In the moving run, the HUD separates the course index, elapsed run time, elapsed split time and fall count. | Observation | Direct | High | W1 1:44–1:48, 2:08 and 3:21–3:31. |
| `LM-004` | The crash in section 3 produces a retry. The return brings total time back from about 0:38 to about 0:26, restarts the split clock and leaves the counter at two falls. The section remains 3/6. | Observation | Corroborated | High | W1 3:21–3:31. W3 10:30–10:38 shows the equivalent boundary later in the same named trail. |
| `LM-005` | Marks from earlier approaches remain visible in the snow beside the retry route. The trace supplies visible history. Its effect on contact physics is unmeasured. | Observation | Corroborated | High | W1 3:24–3:32, W3 10:31–10:38. |
| `LM-006` | The lead recording crosses the finish, displays six split times, then shows 02:03.52 and four crashes. The challenge tab displays the Weinender Wald unlock. It also marks the combined row despite the finish time being above its displayed 01:42 threshold. | Observation | Direct | High | W1 8:33–9:07, compared with its 1:44 course card. |
| `LM-007` | A second witness on the same named trail finishes with 02:16.03 and eleven crashes while two fall-related challenge rows remain unchecked. A recorded finish can stand without every optional mark. | Observation | Corroborated | Medium | W3 11:42–11:50, corroborating separation from W1. W3 hardware and the reason for its different time target are unverified. |

## Basic data

- Origin: Megagon Industries, January 2025.
- Platform: commercial Xbox Series X|S base product. The main
  recordings identify Series X. Exact binaries were not obtained.
- Puzzle families: FAM-007 for the contact and momentum on alternative
  lines, and FAM-010 for interventions during continuous descent.
- P1: [Xbox commercial store record](https://www.xbox.com/en-us/games/store/lonely-mountains-snow-riders/9PF3MC3V9Q27),
  for product, platform, release date and supported play modes.
- P2: [Megagon Industries on the July 2025 update](https://news.xbox.com/en-us/2025/07/02/lonely-mountains-snow-riders-gets-new-tricks/),
  for the subsequent standalone Free Ride and Trick Mode and changed input options.
- W1: [I Fuzion XPro I, Xbox Series X launch-period play](https://www.youtube.com/watch?v=mZ5U1qrtaqo),
  for solo selection, checkpoints, result and optional challenge card.
- W2: [CrazyGamingMonkey, Xbox Series X training](https://www.youtube.com/watch?v=FlxWXuPGxZ8&t=160s),
  for the training commands. The subsequent Zen example is another mode.
- W3: [Game Pass Indie Gem, same named trail](https://www.youtube.com/watch?v=7GRjQ9Lqe0A&t=630s),
  for an extra fall and accepted finish without all optional targets.
  It does not independently establish the hardware.

## Mechanical decomposition

### State and objects

The scoped state contains the downhill terrain, rider and approach,
the reached split, credited elapsed time, live split time, and
accumulated fall count. Tracks disclose earlier lines. The next
route and colours belong to challenge progression outside the live
rider state.

### Actions and controls

Steer and use speed or brake before a contact opportunity. A ramp or
ledge can take the skier airborne. The training prompt assigns the
same movement trigger two in-flight states: holding RT shortens
travel and releasing RT lengthens it. The release used on a specific
taken jump cannot be read from the main video. After falling, use the
displayed X retry to return to the last split without erasing the fall.

### Rules, constraints and timing

Advance continuously over the authored terrain. Direction, support,
momentum and contact govern which line is traversable at the current
speed. Passing a section boundary credits time. The crash return
discards the time after that boundary and preserves the newly
recorded fall. There is no established hard time-out for this finish.

### Information and objectives

The world gives the nearby approach and the retained grooves. The
HUD separates time and falls throughout the run. The pre-entry card
lists time-only, fall-only and combined rewards. Use the finish line
and the Times result to verify completion. Exact reward logic for
the inconsistent combined row remains open.

## Reproducible transitions

| Before | Action | Observed or documented result | Claim |
| --- | --- | --- | --- |
| Solo selection | Choose the Blue Slope on Eisige Allee and Lynx | Targets are visible before starting section 1/6. | LM-001, LM-003 |
| Section 1 live | Fall before reaching a split and retry | The skier returns to the start and the fall remains recorded. | LM-003, LM-004 |
| Two splits credited | Try the ledge in 3/6 | A crash stops the attempt and produces the X retry prompt. The run display is about 0:38. | LM-004 |
| Section 3 retry offered and two falls recorded | Press X | The skier returns at about 0:26 total and a fresh split time. Two falls remain, and prior tracks are visible. | LM-004, LM-005 |
| Section 6/6 in the final segment | Cross the last line | Six splits, 02:03.52 and four crashes settle in the Times tab. | LM-006 |
| Finish has settled | Inspect challenges | Weinender Wald shows as unlocked. The paired row is checked despite the time discrepancy. A second witness finishes with unchecked rows. | LM-006, LM-007 |

## Strategic and experiential structure

A more aggressive line can clear a gap faster but can add a crash
even when its wasted seconds roll back. After a return, visible
tracks distinguish a failed approach from an available correction.
The separate metrics reward a different decision from a single
continuous clock or a mandatory perfect run.

## Replay and variation

Select the same solo route, difficulty and skis. Record the HUD
values immediately before a crash and after the retry. Test these
values at the start and again after at least one credited split.
Compare aligned takeoffs using RT held and released. Capture the
target card and finish screen together when examining unlock logic.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-1031` | Direct steering and two states of the movement trigger in flight. |
| System Behaviour | `SYS-1181`, `SYS-2247` | Authored downhill contact and a retry that preserves earlier time and cumulative falls. |
| Constraint | None | No lower-level thresholds or mandatory time-out inferred. |
| Information | `INF-179`, `INF-741`, `INF-742`, `INF-743` | Visible terrain, retained ski tracks, distinct live counters and targets preview. |
| Objective | `OBJ-418` | Physically finish the named descent and obtain the split, total time and fall record. |
| Time | `TIM-003` | Continuous live motion and decisions between checkpoints. |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `853` (`GAME-0001`–`GAME-0853`).
- Exact genome matches: none.
- Tied near matches: `GAME-0742` — Guardian Heroes (`3 / 13 = 0.230769`); `GAME-0743` — Still Wakes the Deep (`3 / 13 = 0.230769`); `GAME-0757` — Mina the Hollower (`3 / 13 = 0.230769`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0742` — Guardian Heroes | `ACT-008`, `INF-179`, `TIM-003`: move in a visible scene that continues in real time. | The headquarters escape uses lateral lane changes and close combat to reach the exit. The skier uses momentum and a line through terrain, with timed split recovery. | Near, `0.230769` |
| `GAME-0743` — Still Wakes the Deep | `ACT-008`, `INF-179`, `TIM-003`. | The deck crossing requires a shown grip action to recover footing on the beam. The descent retry restores a distinct recorded split and retains the crash. | Near, `0.230769` |
| `GAME-0757` — Mina the Hollower | `ACT-008`, `INF-179`, `TIM-003`. | Mina can pass beneath the intact fence using a burrow with suitable footing. The skier must stay on or travel over the terrain and can vary travel after takeoff. | Near, `0.230769` |

## Taxonomy impact

Reuse four existing definitions. Add six rules that isolate in-flight
control, selective recovery and the information and objective states.
See [Taxonomy Change 594](../../../research/taxonomy-changes/TAXONOMY_CHANGE_594.md).

## Adjacent systems and history

Zen uses a placeable checkpoint in the other documented example.
July 2025 adds distinct modes and changes control options. Neither
observation implies the setup or routes of the measured solo challenge.

## Delta summary

The downhill line determines contact and section progress. A retry
selectively reverses time while preserving accumulated falls, so time
and error history remain independently inspectable at the finish.

## New facts

- After a failed section, the previous split's time is restored and the fall persists.
- Approaches made before retrying are still visible in the snow.
- The game records the entire course apart from its optional challenge marks.

## New genes

- `ACT-1031`, `SYS-2247`, `INF-741`, `INF-742`, `INF-743` and `OBJ-418`.

## New combinations

- None. No verified proper subset was found.

## Taxonomy changes

- Six additions and four reuses. Earlier signatures remain unchanged.

## Negative results

- Exact build, raw controller telemetry and continuous pre-finish recording are unavailable.
- No universal explanation for the checked combined row or different target in W3.
- No tested collision or friction caused by the retained tracks themselves.

## Follow-up

Use an authenticated Xbox build to record the full route together with its
challenge state, and compare the same controlled landing with RT held
and released.
