---
game_id: GAME-0760
slug: heart-of-darkness
game_title: "Heart of Darkness"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-761
  system:
    - SYS-369
    - SYS-2076
  constraint: []
  information:
    - INF-258
  objective: []
  time:
    - TIM-003
---

# Game: Heart of Darkness — jump out of the fossil jaw before it shuts

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The skull, rib approach, right-hand wall and visible timing
are parameters of this encounter.

## Analysis scope

- Version / ruleset: the 1998 commercial PlayStation release with
  English presentation. Interplay's English booklet describes the
  original console controls. Two attributed PlayStation recordings
  show the successful crossing and a third shows failure, return and
  retry from the commercial disc on a backward-compatible PS3.
  The recordings do not establish an exact regional disc revision
  or a duration shared by all difficulty settings.
- Structured analysis target: `PLAT-PLAYSTATION`; see
  [platform metadata](../../platforms/games.json).
- Entry: after the earlier tail ascent, begin at the last ribbed
  approach where Andy can climb into the open fossil jaw in the
  Canyon of Death. The opposing rock face is on the right.
- Primary decision loop: climb into the open mouth and use the lower
  jaw as a brief foothold. Jump right while the opening is clear,
  catch the eligible sandstone face and climb out of jaw reach.
  If the mouth shuts with Andy still inside, start again from the
  returned rib-screen checkpoint.
- Positive terminal: Andy is attached to and moving up the right-hand
  wall while the jaw closes behind him. The next screen above confirms
  passage but belongs to a separate challenge with a loose bone.
- Negative terminal: the jaw closes with Andy still in the opening,
  the attempt ends, and the earlier rib screen is restored. The
  continuous disc trace shows a second, successful crossing afterward.
- Included: ordinary direct jump and steer, transfer onto a climbable
  face, current geometry and body feedback, changing jaw clearance,
  and the local retry. There is no separate stage objective in this
  crossing.
- Excluded: starting companion and spacecraft, combat and weapon loss,
  the preceding tail ascent, wall sections before the rib checkpoint,
  the bone bridge above, other falls and enemies, memory-card saves,
  later powers, desktop ports and emulated timing comparisons.
- Direct-play status: no personal console or disc execution. The
  commercial PlayStation booklet, creator-era release material and
  attributed commercial play were reviewed. Visual frames were
  inspected in the background without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| HOD-001 | Amazing Studio's 1998 commercial game includes a PlayStation CD-ROM release. The English console manual distinguishes walking, jumping, attaching and climbing. | Confirmed | Corroborated | High | P1, P2, M1 pp. 6–9 and 13 |
| HOD-002 | Andy climbs from the ribs into the open jaw, jumps right and catches the climbable rock face. Both success traces show further upward movement from that attachment. | Observation | Corroborated | High | M1 pp. 6–9; W1 11:16–11:23; W2 10:19–10:27; G1 |
| HOD-003 | The lower jaw briefly supports departure. Staying inside until the mouth closes ends the attempt. Once Andy is attached to the right face, the same closure occurs without ending it. | Observation | Corroborated | High | W1 11:17–11:22; W2 10:20–10:26; W3 19:38–19:44 and 19:50–19:55; G1, G2 |
| HOD-004 | The captured failed attempt returns to the preceding screen with the ribs and diagonal bone, arriving below the jaw screen. The next attempt can reach the same open mouth again. | Observation | Corroborated | High | M1 pp. 10–11; W3 19:41–19:55 |
| HOD-005 | The open versus shut geometry and Andy's hanging pose show the current opportunity and result. The footage shows intervals in the capture but does not measure a fixed universal deadline or a precisely triggered frame. | Observation | Corroborated | High | W1–W3, same transition |

## Basic data

- Developer: Amazing Studio. The contemporary North American source
  identifies Interplay's Tantrum label. The museum catalogue documents
  a separate Infogrames PlayStation disc in its collection.
- Release: 1998, original PlayStation CD-ROM. The North American
  announcement is dated 8 September 1998. The selected analysis
  is bound to the commercial console scene rather than a date
  inferred from the upload metadata.
- Mechanical family: FAM-010. The brief moving support gives way while
  the player still has to jump and grip the next surface.
- Evidence checked 27 November 2026.

### Sources and limits

- P1. [Original Tantrum / Interplay launch release, archived](https://heartofdarkness.ca/HOD_pr090898.html).
  Identifies the launch associated with the North American commercial
  product. The release does not specify this obstacle's timing.
- P2. [Centre for Computing History collection entry](https://www.computinghistory.org.uk/det/6803/Heart-of-Darkness/).
  Records a physical 1998 PlayStation copy, Infogrames edition
  SLES 00461. Use this as the lawful public catalogue link.
  Its accession does not establish the disc used in either video.
- M1. [English Interplay PlayStation instruction booklet, scan](https://www.thealmightyguru.com/Wiki/images/6/63/Heart_of_Darkness_-_PS1_-_USA_-_Manual.pdf).
  Printed pp. 6–9 and 13 distinguish jump, attachment and climbing.
  Pages 10–11 distinguish progress restart points from separate
  Memory card operations. The booklet does not index this jaw's
  restart screen by name.
- W1. [LongplayArchive / Spazbo4, PlayStation longplay](https://www.youtube.com/watch?v=Cx2Ehg63Q8Y&t=676s).
  The author attributes an NTSC PlayStation copy, with capture hardware
  unverified. Around 11:18.5 Andy leaves the open mouth for the right
  wall. Around 11:20.5 the jaw is closing while he is already outside.
- W2. [Viable Solutions, PlayStation playthrough](https://www.youtube.com/watch?v=ESCRA-HIx40&t=619s).
  Independent PlayStation-attributed trace. At about 10:21 Andy is in
  the open jaw; at 10:23 he is on the right face; at 10:25 the jaw is shut.
  Exact installation and difficulty were unverified.
- W3. [PlayStationPaul, commercial disc playthrough on Hard](https://www.youtube.com/watch?v=jTronGZA6wI&t=1177s).
  The recorder reports using the original PlayStation disc on PS3.
  In the first attempt Andy remains in the mouth as it closes, then
  the rib screen returns at about 19:45. Later he jumps out and
  continues up that same right-hand rock face. Timestamps are video
  positions and provide no controller or engine tick trace.
- G1. [Keith Breazeale, PlayStation walkthrough](https://www.supercheats.com/playstation/walkthroughs/heartofdarkness-walkthrough01.txt).
  Describes leaving promptly to the right and holding jump to acquire
  the rock when transferring. Use the captured movement for the result.
- G2. [Bert Jamin's September 1998 walkthrough](https://cdn.nivoli.com/the-spoiler/ACTION/Amazing.studios/heart.of.darkness.3/hod.htm).
  Identifies the open mouth, right-hand grip and crush consequence.
  This guide corroborates the route rather than a console-specific
  input map or a specific retail revision.

## Mechanical decomposition

### Actions

- `ACT-008`: direct the avatar from the lower jaw across the short
  local gap. The input controls the attempted movement.
  HOD-001–HOD-002.
- `ACT-761`: after catching the eligible right wall, direct the
  attached character upward. The same surface carries the climb
  until another transfer is needed. This is not inference of a
  stamina or individual-hand budget. HOD-001–HOD-002.

### System behaviour

- `SYS-2076`: the lower jaw provides a temporary foothold while the
  articulated mouth is open. Closure makes the same space a lethal
  pinch. The departure must finish outside the closing mouth.
  The runtime trigger and exact duration are unmeasured. HOD-003.
- `SYS-369`: the failed branch ends and restores control at the
  preceding ribbed approach. The jaw is available again when the
  route is repeated. This is a local checkpoint, separate from
  saving or loading a Memory card. HOD-004.

### Constraints and information

- `INF-258`: visible opening and body pose show the temporary
  foothold and the catch on the adjacent rock. The interface gives
  geometry and motion feedback without a countdown or solved route.
  HOD-005.
- The reachable foothold and closing space are instance parameters
  of the jaw rule rather than additional access genes.

### Objectives and time

- `TIM-003`: the mouth progresses toward closure as the player
  chooses when to jump and attach. A long wait at the launch point
  does not hold the current world state fixed. HOD-003.
- The endpoint is local movement beyond a hazard. There is no
  separate award or stage-completion check at the wall.

## Reproducible transitions

| From | Decision | Observed successor | Evidence |
| --- | --- | --- | --- |
| Upper route on the rib approach | Continue up into the mouth while it is open | The lower jaw becomes the local support and the facing rock remains within the view. | W1 11:16–11:18; W2 10:19–10:22 |
| Temporary support inside the open fossil mouth | Jump right and catch the eligible rock | Andy is attached to the rock before the upper jaw closes. Subsequent input moves him farther up the rock. | W1 11:18–11:23; W2 10:21–10:27 |
| Open mouth with Andy still inside | Leave the avatar in the opening during closure | The mouth fully closes and the attempt ends. | W3 19:38–19:44 |
| Failed attempt at the mouth | Let the restored scene resume and repeat the climb | Control returns on the previous rib screen. The next attempt reaches the mouth again and continues onto the right face. | W3 19:44–19:55 |

## Strategic and experiential structure

Treat the open lower jaw as a launch point. Finishing the move means
acquiring the far support and continuing up it before the space
closes. The failed attempt reuses the same approach, so the player
can repeat the transfer with different timing.

## Replay and variation

The crossing completes in three differently paced traces. The
Hard disc witness directly shows a failed attempt and successful retry.
No input stream or common game-time deadline was measured. The
shots used as evidence are original game captures, not an external
recreation of the collision.

## Adjacent systems and history

The living tail transition below, combat in the first canyon screens,
and the movable bone bridge above require distinct packets. The
scope neither attributes this trap to a region-exclusive variant
nor imports the later magic rules.

## Normalised genome

- Action: ACT-008, ACT-761.
- System Behaviour: SYS-369, SYS-2076.
- Constraint: none separately isolated.
- Information: INF-258.
- Objective: none separately isolated.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `759` (`GAME-0001`–`GAME-0759`).
- Exact genome matches: none.
- Tied near matches: `GAME-0709` — Baby Steps (`3 / 11 = 0.272727`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Baby Steps (GAME-0709)](../a-f/baby-steps.md) | ACT-008, INF-258, TIM-003 | Both use direct movement, body and terrain feedback and live progression. Baby Steps uses alternating foot placement and balance, with a stumble settled by the body's recovery. At the jaw, a jump catches a separate climbable wall in a short opening, and lethal closure restores the rib checkpoint. | Near, `0.272727`. |

## Taxonomy impact

Reuse five genes and add one system rule for a temporary foothold
whose articulated closure ends an attempt still inside it. See
[TAXONOMY_CHANGE_503](../../../research/taxonomy-changes/TAXONOMY_CHANGE_503.md).

## Negative results

- Climbing into the mouth does not finish the crossing.
- The failure branch returns to the ribs below, with no evidence
  that it forces a new game or a memory-card reload.
- The lead trace shows the jaw shutting after a successful exit,
  too. A successful crossing does not turn the mechanism off.
- There is no measured timer constant, complete range table or
  proof that all difficulty settings have equal timing.

## Delta summary

Add the first canyon's fossil-mouth passage and its local retry.
The same jaw changes from supported launch area to closing hazard.

## New facts

- A rightward jump and wall catch retain the new position while
  the jaw closes behind the player.
- The failure resets to the rib approach, below the actual hazard.

## New genes

SYS-2076.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

One system behaviour. See
[TAXONOMY_CHANGE_503](../../../research/taxonomy-changes/TAXONOMY_CHANGE_503.md).

## Next recommended game

Continue Selection 067 with The Room: Old Sins on commercial Android.

## Why this game

A surface can support the jump and become the hazard a moment
later. The player must secure a new hold before that change.

## Review status

Reviewed 2026-11-27. The attributed English console material
documents both outcomes. Exact timing, region and dependency
on difficulty remain open.
