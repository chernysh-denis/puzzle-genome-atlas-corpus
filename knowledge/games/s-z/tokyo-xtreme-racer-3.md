---
game_id: GAME-0957
slug: tokyo-xtreme-racer-3
game_title: "Tokyo Xtreme Racer 3"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-290
    - ACT-341
  system:
    - SYS-045
    - SYS-519
    - SYS-1738
    - SYS-1739
    - SYS-2404
  constraint:
    - CON-843
  information:
    - INF-204
    - INF-816
  objective:
    - OBJ-459
  time:
    - TIM-003
---

# Game: Tokyo Xtreme Racer 3 — Finish the Rolling Guy rematch

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Approach Rolling Guy No. 1 from behind and flash your lights. When
Rolling Guy No. 2 joins, watch both opponents' Spirit Point (SP) bars.
Build and keep a gap ahead of both until their reserves are exhausted.

## Analysis scope

- Version / ruleset: North American retail PlayStation 2 disc
  SLUS-20831, November 18, 2003. Platform target `PLAT-PLAYSTATION-2`.
- Entry: use Quest in an existing save on Tokyo's C1 Inner Loop. Find
  the eligible, previously defeated Rolling Guy No. 1. Close behind
  him and use the headlight command. The recorded entry is a rematch
  at Takebashi JCT, after the first team encounter has been unlocked.
- Primary decision loop: steer, accelerate and brake on the running
  expressway. Pull ahead, avoiding other traffic and barriers. When
  No. 1's reserve drops to half, a short autopilot transition brings
  in No. 2. A new countdown starts the three-car phase. Read each
  rival's fresh bar, build a gap again and keep your own SP positive.
- Exit: deplete both opponents' reserves and read the win and credit
  settlement. Stop when free driving resumes before another challenge.
- Included: close-range re-challenge, manual driving and live traffic,
  gap and impact attrition, threshold entry of a named second rival,
  the updated HUD and timer, joint depletion and credit settlement.
- Excluded: first unlocking route, other teams, sequential endurance
  races, tuning, garage purchases, other routes and region-specific
  differences, exact gap/impact values and the unobserved transition
  branch where the player's SP is below half.
- Direct-play status: no independent PlayStation 2 session. The
  North American disc and booklet establish the edition and controls.
  An English-language recording with MPH and the named rivals shows
  the rematch and settlement. The recording does not expose the disc
  serial or the exact numerical gap and attrition formula.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| TXR3-001 | Crave released the North American full game on PlayStation 2 in November 2003. The disc identifier is SLUS-20831. | Confirmed | Corroborated | High | P1, S1, S2 |
| TXR3-002 | In Quest, an eligible nearby rival can be challenged with a headlight flash from behind. The observed No. 1 has the already-defeated map marker. | Confirmed | Corroborated | High | P2, S3, S6 0:02–0:10 |
| TXR3-003 | The live race has direct driving, traffic, gap-based attrition and reserve loss from qualifying impacts. Speed, gear, route and battle time remain separately visible. | Confirmed | Corroborated | High | P2, S3, S6 0:10–0:29 |
| TXR3-004 | When No. 1 reaches half SP, No. 2 joins after an autopilot transition. The next countdown resets the battle timer and shows full bars for both rivals. The observed player's bar stays partially spent. | Observation | Corroborated | High | S4, S5, S6 0:29–0:41 |
| TXR3-005 | No. 1 can run out before No. 2 while the challenge continues. The second named bar then drains as the player stays ahead. A win settles when both are exhausted and the player still has SP. | Observation | Corroborated | High | P2, S5, S6 0:54–1:28 |
| TXR3-006 | The results panel records the win, credit components and the updated total. | Confirmed | Corroborated | High | P2, S6 1:28–1:31 |

## Basic data

- Release / origin: Genki, published in North America by Crave Entertainment.
- Platform: PlayStation 2 retail disc.
- Mechanical family: `FAM-010`, real-time system pressure. A growing
  gap affects the reserves while decisions continue on a live road.
- Primary sources:
  - **P1** [Crave's North American announcement](https://worthplaying.com/article/2003/10/27/news/13388-tokyo-xtreme-racer-3-ps2-announced/),
    preserved by WorthPlaying, describes the original retail release.
  - **P2** [North American instruction booklet](https://www.videogamemanual.com/PS2/Tokyo%20Xtreme%20Racer%203%20%28USA%29.pdf),
    printed pages 6 and 9–11, covers controls, Quest markers, SP and
    credit settlement.
- Secondary sources:
  - **S1** [GameFAQs regional release data](https://gamefaqs.gamespot.com/ps2/919121-tokyo-xtreme-racer-3/data),
    November 18 release date and North American PlayStation 2 edition.
  - **S2** [PSX DataCenter North American disc list](https://psxdatacenter.com/psx2/ulist2.html),
    matches the executable/disc identifier to the title.
  - **S3** [GameSpot's contemporary review](https://www.gamespot.com/reviews/tokyo-xtreme-racer-3-review/1900-6085670/),
    describes closing behind a rival, flashing the lights and losing
    SP to separation or impacts.
  - **S4** [WidgeonInfantry's walkthrough](https://gamefaqs.gamespot.com/ps2/919121-tokyo-xtreme-racer-3/faqs/30608),
    Tokyo Stage 1 team roster and original access to the team leader.
  - **S5** [Three-car battle reference](https://tokyoxtremeracer3.carrd.co/),
    names the Rolling Guy pair and distinguishes concurrent opponents
    from separate endurance legs.
  - **S6** [MrSmashboy28's three-car battle recording](https://www.youtube.com/watch?v=nd1L8pSQqHQ),
    the first segment. At 0:02 the rival is already defeated in the map
    legend. Near 0:33–0:39 autopilot and a new countdown lead to two
    full rival bars and a reset timer. At 1:22–1:25 the upper
    rival bar is exhausted while the lower one remains. The result
    panel around 1:28 shows the win and total credits.
- Claim IDs: TXR3-001–TXR3-006.

## Mechanical decomposition

### Action Genes

- `ACT-290`: steer and control the moving car through the approach
  and both battle phases.
- `ACT-341`: use the headlight flash to challenge the eligible named
  driver in the current road state.
- Claim IDs: TXR3-002, TXR3-003.

### System Behaviour Genes

- `SYS-045`: traffic and rivals continue along the road as the player
  steers. Their trajectories are not queued by the player.
- `SYS-1738`: in the opening duel, open and keep a qualifying gap to
  wear down the trailing rival's SP.
- `SYS-1739`: qualifying impacts separately reduce SP.
- `SYS-2404`: at half SP, No. 1 gains a concurrent teammate in the
  same challenge. The transition displays a new countdown, starts
  the battle timer anew and gives both rivals full reserves.
- `SYS-519`: the accepted result adds the calculated CP prize to the
  retained balance.
- Claim IDs: TXR3-003–TXR3-006.

### Constraint Genes

- `CON-843`: the manual flash requires a qualifying approach behind
  the eligible rival.
- Claim IDs: TXR3-002.

### Information Genes

- `INF-204`: read steering context, speed, gear and the route from
  the current driving display.
- `INF-816`: after the new countdown, read the individually labelled
  bars for both rivals beside the player's bar.
- Claim IDs: TXR3-003–TXR3-005.

### Objective Genes

- `OBJ-459`: win this joint challenge only after depleting both rival
  reserves while the player's reserve remains positive.
- Claim IDs: TXR3-005, TXR3-006.

### Time Genes

- `TIM-003`: the expressway and competitive resource loss advance in
  continuous time during active driving.
- Claim IDs: TXR3-003–TXR3-005.

## Reproducible transitions

| State | Decision or transition | Observable outcome |
| --- | --- | --- |
| Eligible No. 1 ahead in free driving | Close behind him and flash with the default R2 binding | Quest opens the two-driver SP contest |
| Opening contest | Drive ahead and maintain a gap | No. 1's SP runs down toward half |
| Threshold | Observe the brief autopilot transition | No. 2 joins. A fresh countdown and zeroed time precede the three-car leg |
| Both opponents active | Maintain a lead and avoid traffic or barrier impacts | Each rival bar can run down. One empty bar does not settle the contest |
| Last opposing reserve depleted | Keep the player's SP above zero | Win and updated CP total, then return to free driving |

The guide ties the transition to No. 1 crossing half. The recorded
case corroborates the transition and the separate bars. The general
gap rule explains the decision to keep a lead. The exact three-car
drain calculation and the player's below-half transition are unmeasured.

## Strategic and experiential structure

A close approach is useful only until the challenge begins. Once
the cars are competing, the useful position opens into a wider
lead. The first bar reaching half is a phase change rather than
a finish. After the transition, the player again needs a gap and
must preserve their own reserve until the last opposing bar empties.

## Replay and variation

Select the re-challenge branch with No. 1 near Takebashi JCT on C1 Inner.
The car, opponent approach and road traffic can change the precise
timing. Reproduce the before-and-after reserve displays and settlement
rather than a fixed elapsed time or distance. An immediate mandatory
challenge at the original team unlock is outside the manual-entry
scope, even if it plays the same reinforced race.

## Adjacent systems and history

The team roster and earlier wins determine when No. 1 first appears.
Some later challenges stage separate consecutive SP battles. Those
do not require handling two simultaneous opponents in this way.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-290, ACT-341 | Drive the car and flash to challenge |
| System Behaviour | SYS-045, SYS-519, SYS-1738, SYS-1739, SYS-2404 | Live traffic, credit settlement, gap/impact attrition and reinforcement |
| Constraint | CON-843 | Start a manual rematch within the approach window |
| Information | INF-204, INF-816 | Read the driving instruments and both named rival bars |
| Objective | OBJ-459 | Finish the combined reserve challenge |
| Time | TIM-003 | Driving and attrition continue in real time |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `956` (`GAME-0001`–`GAME-0956`).
- Exact genome matches: none.
- Tied near matches: `GAME-0590` — Tokyo Xtreme Racer (`8 / 15 = 0.533333`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Tokyo Xtreme Racer (GAME-0590)](tokyo-xtreme-racer.md) | ACT-290, ACT-341, CON-843, INF-204, SYS-045, SYS-1738, SYS-1739, TIM-003 | Both start with a close flash and turn the road gap into reserve pressure while impacts remain costly. The 2025 case resolves one two-car duel. The PS2 case adds a second rival mid-event, reports the new reserves, requires both to run out and records a credit settlement. | Near, `0.533333`. |

## Taxonomy impact

- Add `SYS-2404`, `INF-816` and `OBJ-459`. Reuse nine existing
  genes. See
  [Taxonomy Change 693](../../../research/taxonomy-changes/TAXONOMY_CHANGE_693.md).

## Negative results

- `OBJ-322` settles one two-driver reserve duel. Emptying the first
  of two rival bars is insufficient in the selected PS2 team challenge.
- `INF-556` addresses two competitors with two reserves in a live
  duel. The added display here identifies a third competitor and
  shows both rival reserves independently.
- No combination is a proper subset of this signature.

## Delta summary

A half-reserve trigger interrupts a moving duel and adds one named
rival. Separate bars and a two-rival win condition make the second
part of the same event a concurrent pressure test.

## New facts

- [Observation | Corroborated | High] Half SP triggers the second
  rival and a fresh countdown (TXR3-004).
- [Observation | Corroborated | High] One depleted rival does not
  settle the challenge. Depleting the other wins and pays CP
  (TXR3-005, TXR3-006).

## New genes

- [Observation | Corroborated | High] Threshold reinforcement,
  distinct rival reserves and joint depletion.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_693` records
  three new boundaries and nine reuses.

## New questions

- How does the transition handle player SP below half on this branch?
- Which relative gaps determine SP drain when the player is between
  the two rivals?
