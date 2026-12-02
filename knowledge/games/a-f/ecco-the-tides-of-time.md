---
game_id: GAME-0807
slug: ecco-the-tides-of-time
game_title: "Ecco: The Tides of Time"
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-571
    - ACT-990
  system:
    - SYS-543
    - SYS-578
    - SYS-1137
    - SYS-2163
  constraint:
    - CON-460
    - CON-922
  information:
    - INF-075
    - INF-422
  objective:
    - OBJ-026
  time:
    - TIM-003
---

# Game: Ecco: The Tides of Time

## Analysis scope

- Version / ruleset: the original English North American commercial
  Sega Genesis cartridge, 1994, retail product 1553 and header
  serial MK-1553-00. The cartridge manual establishes the basic
  rules. Exact capture ROMs, region settings and starting
  difficulty selections were not verified.
- Structured analysis target: the present-day half of Two Tides,
  from the opening scene at the water surface after Fault Zone
  through the meeting with Trellia. The loss of the Asterite's
  protection in Fault Zone explains why the air meter is now active.
- Primary decision loop: swim through local rock geometry, inspect
  the returned sonar map when needed, and reach air before breath
  expires. Learn the key glyph's song, open the first barrier and
  obtain the song again. Get the turtle over the current and
  follow its descending shell to the lower branch. Open the
  remaining barrier and swim to the meeting.
- Local success: the second barrier is passable and reaching the
  far end of the channel engages Trellia's scene. Stop there
  before the future half of the stage.
- Loss boundary: exhausted air or exhausted vitality ends live
  control. The cartridge booklet describes a level retry and
  a separate exception for stages with activated Milestone Glyphs.
  No death branch or milestone intervention is included here.
- Included: steering, sonar and its local map, the air supply
  relationship of submersion and refill, separate health, key
  song learning and reuse of its source, two gates, contact
  with the turtle and following the shell against the current.
- Excluded: the future half, Pulsar acquisition, exact movement
  and drain coefficients, damage-count breakpoints and
  detailed combat. The disc and handheld editions, passwords
  and tool-assisted level skips are outside the reconstruction.
- Direct-play status: no own cartridge run, binary inspection or
  input recording. The original booklet and a first-hand route
  support two English Genesis recordings. The first recording
  discloses savestate assistance. Only continuous local state
  transitions were used, not retry or difficulty behavior.
  Frames were examined in the background without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| ETT-001 | Sega issued the English cartridge commercially. Near the end of Fault Zone the preceding underwater protection is lost. The lower meter is live at Two Tides entry. | Observation | Corroborated | High | P1, P2, W1, W2 |
| ETT-002 | Air declines during ordinary submerged travel. A breach fills it rapidly and a reachable bubble stream refills it gradually. Health is separate; compatible food restores it after harm. | Observation | Corroborated | High | P1, W1, W2 |
| ETT-003 | Short directional sonar addresses a local target. Holding the input requests a returned local feature map, which can distinguish routes, air and glyph positions. | Observation | Corroborated | High | P1 |
| ETT-004 | The first route learns a song at a key glyph and uses it to pass a matching barrier. The same key source is revisited before addressing the second barrier. | Observation | Corroborated | High | P1, W1, W2, R1 |
| ETT-005 | In this route one available key song release is spent on its gate. Opening the second barrier requires reacquiring the song from the still-present source. No permanent unlock of both gates is assumed. | Observation | Corroborated | Medium | R1, W1, W2 |
| ETT-006 | Approach the swimming turtle as it crosses above the current. The turtle retracts, descends as a shell, and creates a moving sheltered line the dolphin can follow down to the lateral exit. | Observation | Corroborated | High | W1, W2, R1, R2 |
| ETT-007 | After the shell descent the route crosses a second glyph beyond the lower wreck. The far channel leads into a meeting with Trellia that ends the bounded present-day segment. | Observation | Corroborated | High | W1, W2, R1 |

## Basic data

- Release / origin: Novotrade, published by Sega, original North
  American Genesis cartridge in 1994.
- Platform: `PLAT-SEGA-GENESIS`, English retail cartridge.
- Mechanical families: real-time system pressure (`FAM-010`)
  and ordered dependency sequencing (`FAM-017`).

### Sources and limits

- P1 — [Sega's North American Genesis cartridge instruction booklet](https://segaretro.org/images/3/35/Ecco_The_Tides_Of_Time_MD_US_Manual.pdf).
  The cover identifies the Genesis manual. Printed pp. 6–8 cover
  movement, singing, charge, returned map and speed. Pages
  11–13 cover health, breathable sources and the opening
  exemption from breath loss. Pages 14–17 distinguish local
  map features, key/crystal behavior and the checkpoint exception.
  Neither capture's button state or executable is part of the booklet.
- P2 — [North American cartridge release and serial record](https://titlescreen.org/release/rd14fjr0/ecco-the-tides-of-time).
  Identifies MK-1553-00 and Sega's commercial cartridge.
  Its catalogued ROM identity does not authenticate either recording.
- R1 — [mnb_0000's written Genesis Two Tides route](https://gamefaqs.gamespot.com/genesis/586157-ecco-the-tides-of-time/faqs/18385).
  Two Tides describes the right-hand key glyph, a nearby air pocket,
  the first barrier, return to the key, the turtle at the current
  and the second barrier before the future. Fault Zone identifies
  the prior change in breathing rules.
- R2 — [CPredator's Genesis level guide](https://gamefaqs.gamespot.com/genesis/586157-ecco-the-tides-of-time/faqs/2776).
  The Two Tides section corroborates approaching the turtle at
  the outflow and using the retracted shell as cover. Its route
  notes are adapted from a printed guide. No cheats are included.
- W1 — [Jon Hall's Genesis playthrough, Two Tides](https://www.youtube.com/watch?v=e5FU14H_j_M&t=412s).
  At 6:34–6:36, Fault Zone already shows the lower meter
  and explains the lost protection. At 6:48.5 the stage title
  appears. Around 7:34–7:36 the dolphin reaches the first key
  glyph, then at 7:55.5–7:58.5 rises to the surface and
  dives again with a replenished air row. At 8:04.5 the
  first barrier is visible. At 8:10.5 the same key glyph
  is addressed again. At 8:32.5 Ecco closes on the turtle,
  at 8:33.5 the shell is beneath him, and at 8:35–8:41.5
  he stays above it while descending. At 8:42.5 he turns
  into the lower right route. The next barrier is visible
  at 8:44.5–8:45.0 and behind the cleared route by 8:46.5.
  The far channel leads to Trellia at 8:54–8:59.
  The uploader discloses savestate assistance; no timing
  comparison or persistence rule relies on it.
- W2 — [Independent English Sega Genesis walkthrough](https://www.youtube.com/watch?v=-QqJwFET88E&t=325s).
  At 5:16–5:20 Fault Zone explains the lost power and the
  need to surface. The Two Tides title appears at 5:26.
  At 6:21–6:23 the key interaction appears at the same
  location. At 6:37.5–6:43.5 the dolphin holds near the
  orange bubble source and the air row refills in steps.
  At 6:51–6:53 the route passes the first barrier, then revisits
  the original key at 7:02–7:03.5. A second visit to the bubble
  source at 7:19–7:29.5 raises the air row again. At 7:40–7:49 the
  turtle shell descends and Ecco turns into the right branch.
  At 7:52 a visible sonar wave reaches the second barrier and
  the dolphin passes it. Trellia is visible by 8:04. The English
  presentation and stage sequence are visible; cartridge hashes
  are not.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Steer in open water, through the rock passages
  and across the surface for air. ETT-002–ETT-004.
- `ACT-571` — Direct a short sonar song at a glyph or hold
  the song to request a local echo map. ETT-003–ETT-004.
- `ACT-990` — Swim into interaction range just as the turtle
  passes above the shaft, eliciting the shell response on contact.
  ETT-006. The independent recorder has no button overlay.

### System Behaviour Genes

- `SYS-543` — Lose air while submerged and refill at
  breathable locations. Surface and bubble stream are
  alternatives with different recovery profiles. ETT-001–ETT-002.
- `SYS-578` — Compatible harm and food resolve on the same
  health pool. It remains separate from the air supply. ETT-002.
- `SYS-1137` — Gain the key glyph's song and address an
  eligible barrier with that song to make it passable.
  ETT-004–ETT-005.
- `SYS-2163` — A timely turtle interaction creates a descending
  shell that suppresses the opposing flow locally. Stay close
  behind it to descend, then leave through the branch. ETT-006.

### Constraint Genes

- `CON-460` — A submerged excursion must preserve enough
  air to reach a replenishment position before exhaustion.
  ETT-001–ETT-002.
- `CON-922` — One taught instance of a key song is used by
  one compatible barrier opening. The full route needs a
  return to the still-present teaching glyph. ETT-004–ETT-005.

### Information Genes

- `INF-075` — Two visible meter rows distinguish health and
  air as the independently relevant reserves. ETT-001–ETT-002.
- `INF-422` — The held sonar action returns a partial local
  map of nearby routes, air and glyph features. It is documented
  for this mode; neither traced branch requires requesting it.
  ETT-003.

### Objective Genes

- `OBJ-026` — Reach the traversable far channel and trigger
  Trellia's meeting after opening the second barrier. ETT-007.

### Time Genes

- `TIM-003` — Choose where to swim or sing while breath
  drains and the turtle's position changes. ETT-002, ETT-006.

## Reproducible transitions

| Before | Action | Result | Evidence |
| --- | --- | --- | --- |
| Two Tides starts near the surface after the protection loss. | Descend past the wreck into the right-hand channel and address the key glyph. | The route obtains its key song while the air reserve drops over the dive. | ETT-001–ETT-004, W1 7:16–7:36 |
| The first key source has been reached and air has declined. | Return to the bubble stream or breach the surface. | The bubble vent replenishes the air row step by step. The surface breach supplies a full row for the next leg. | ETT-002, W1 7:55.5–7:58.5, W2 6:37.5–6:43.5 |
| A key song is available and the first barrier blocks the left route. | Address the barrier, then circle back to the original key glyph. | The first gate is passable and the key source supplies the song for a further release. | ETT-004–ETT-005, W1 8:04.5–8:10.5, R1 |
| The turtle passes above the upward current. | Nudge it and turn down directly behind the shell. | The shell descends independently. Staying near it enables the dolphin to descend too, until the lower right branch becomes reachable. | ETT-006, W1 8:32.5–8:42.5, R1, R2 |
| In the lower branch with a fresh key song. | Face the second barrier, sing and swim to the far end. | The glyph yields and the playable present-day section gives way to Trellia's scene. | ETT-007, W1 8:44.5–8:59, R1 |

## Strategic and experiential structure

- A detour for breathable space lengthens the route but increases
  the margin for reacquiring the key song or waiting for the turtle.
- The useful shelter moves as the turtle descends.
  When the turtle reaches the mouth of the shaft, the correct
  contact position and follow distance allow progress through the flow.
- Reaching the second gate has two separate prerequisites. The
  repeat key visit supplies the required capability and the shell
  route supplies spatial access.

## Replay and variation

- The captured paths refill in different places. The surface breach
  and the bubble stream are both permitted by the cartridge rules.
- The guide separates difficulty variants elsewhere and describes
  the same Two Tides path for both variants it discusses.
  The footage verifies local choices rather than difficulty parity
  for the rest of the title.

## Adjacent systems and history

- The Fault Zone protection loss precedes this packet and is
  retained as entry evidence, not a separate genetic rule here.
- Trellia's future traversal, temporary later gates and water tubes
  are separate scoped mechanics. No complete level win is claimed
  at the cutscene.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-571`, `ACT-990` | Steer, short/held sonar, eligible turtle contact |
| System Behaviour | `SYS-543`, `SYS-578`, `SYS-1137`, `SYS-2163` | Breath depletion/refill, health, matching song, moving flow shelter |
| Constraint | `CON-460`, `CON-922` | Reachable air, separate song availability per gate |
| Information | `INF-075`, `INF-422` | Live reserve rows and requested returned echo map |
| Objective | `OBJ-026` | Reach Trellia through the released gate |
| Time | `TIM-003` | Live swim, breath loss and turtle timing |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `806` (`GAME-0001`–`GAME-0806`).
- Exact genome matches: none.
- Tied near matches: `GAME-0433` — Ecco the Dolphin (`9 / 13 = 0.692308`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0433` — Ecco the Dolphin | Direct swimming, active song, returned echo, breath access and refill, visible reserves, matched glyph release, live timing and a reachable destination. | The earlier Bay of Medusa scope ends after one taught-sound gate. Two Tides asks the player to revisit the song source for a second release, then follow a moving shell down the opposing flow. It also admits the separate health pool with its recovery rule. | Near, `9 / 13 = 0.692308` |

## Taxonomy impact

- Ten definitions reused and three added. See
  [Taxonomy Change 547](../../../research/taxonomy-changes/TAXONOMY_CHANGE_547.md).

## Delta summary

## New facts

- [Observation | Corroborated | High] The two captures use different
  refill sites before the matching gate sequence.
- [Observation | Corroborated | High] A turtle converts into a
  moving obstruction that shelters downward travel along the shaft.

## New genes

- [Observation | Corroborated | High] `ACT-990`, `SYS-2163`.
- [Observation | Corroborated | Medium] `CON-922`.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_547`
  preserves previous signatures, including both earlier Ecco records.

## Negative results

- [Observation | Limited | High] No executable version, precise flow
  speed, breath duration, consumed-song timing or loss branch measured.
- [Observation | Corroborated | High] Health and breath recover
  from different sources. The shell neither replenishes breath nor
  turns off the whole current.

## Follow-up

- Continue [Selection 073](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_073.md)
  with Herdling on Xbox Series X|S.
