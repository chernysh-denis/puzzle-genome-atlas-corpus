---
game_id: GAME-0882
slug: dino-crisis-2
game_title: "Dino Crisis 2"
analysis_status: reviewed
reviewed: 2026-12-05
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-341
    - ACT-1049
  system:
    - SYS-2285
    - SYS-2286
    - SYS-2287
  constraint:
    - CON-285
  information:
    - INF-179
  objective:
    - OBJ-026
  time: []
---

# Game: Dino Crisis 2 — raptor credit and the next jungle route

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Dylan can advance through the jungle or stay long enough to add
successive defeats to his points. Climbing out of the area settles
a separate reward for having taken no damage.

## Analysis scope

- Version / ruleset: original North American English PlayStation CD,
  Capcom, `SLUS-01279`, 2000. Analysis target `PLAT-PLAYSTATION`.
  The serial is verified independently of the captures. The
  main witness selects Normal before the opening. Exact disc
  revisions, capture devices and the corroborating witness's
  difficulty are unverified.
- Packet: single-player opening jungle. Begin as Dylan enters
  Jungle/North Route 1 through the fence gate and confronts the first
  Velociraptors with his starting shotgun. End with the ladder
  transition and restored movement in Jungle/North Route 2.
- Primary decision loop: read the approaching raptors and the route
  surface. Move to retain enough room to bring the shotgun to bear.
  Hold the ready command, optionally retarget, and fire at a reachable
  raptor. Read the credited defeat, combo or counter, then decide
  whether to stay for more points or continue to the exit ladder.
- Success: descend the route-boundary ladder, see the room result and
  resume control in North Route 2. Surviving the route is required
  for the observed traversal. Earning a no-damage award is optional.
- Included: character-relative movement, shotgun readiness and ammunition,
  selectable target while readied, defeat points, successive-defeat
  credit, counter recognition, area bonus and the ladder exit.
- Excluded: exact damage, aiming priority, combo expiry in frames,
  counter bonus amount, exact no-damage scaling, injured play, health item
  handling, purchases themselves, later encounters, PCs and reissues.
- Direct-play status: no personal PlayStation or emulation session.
  Inspected the original English manual, one authored route and two
  attributed recordings in the background, without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| DC2-001 | The North American English original is the Capcom PlayStation CD `SLUS-01279` from 2000. The linked PS4/PS5 edition is a later distribution. | Confirmed | Corroborated | High | P1 booklet front matter, P2 disc and package data, P3 storefront and P4 corporate report. |
| DC2-002 | Dylan can move with his weapon readied. The default ready input is R1, L1 retargets during readiness, and a separate Square or X input fires. The opening shotgun displays a finite count falling on successive shots. | Observation | Corroborated | High | P1 printed pp. 4–5 and 16–17; W1 opening exchange around 07:19–07:24; W2 inventory and Support File. |
| DC2-003 | The first visible credit above Dylan is 100 points with 99 rounds shown. Two more distinct defeats during the active credit window produce Combo 02 and Combo 03; 98 and 97 rounds are visible respectively. The support file ties extension to another defeat during the live points display. Defeat points are spendable at save/shop fixtures. | Observation | Corroborated | High | P1 pp. 20–21; W1 around 07:19–07:24; W2 Support File pages 2 and 4 and later field pop-ups. |
| DC2-004 | A hit timed against an active enemy attack can be accepted as a counter and earn separate bonus points. The orange Counter label can be present simultaneously with the purple Combo label. There is no separate required counter command in the documented rule. | Observation | Corroborated | High | P1 p. 20; W1 around 08:04–08:09, with both markers readable. |
| DC2-005 | Crossing the ladder to North Route 2 settles the area. The filmed result finishes counting up to No Damage 6,000, Max Combo 10 and Room Total 9,710. The original manual requires five or more defeats and no damage before exit for the separate award. Dylan then moves below the ladder in the next area. | Observation | Corroborated | High | P1 p. 20; W1 around 08:39–08:48; W2 named North Route 2 and G1 jungle route. |

## Basic data

- P1: [Original English Capcom PlayStation manual](https://db.hfsplay.fr/files/2019/08/05/Dino_Crisis_2_Spain_NiKTvmD.pdf).
  The publisher imprint and DualShock setup are from the original
  English booklet despite the host's filename. Printed pp. 4–5 and
  16–17 separate readying, target change, firing and ladder use.
  Pages 18–21 document inventory, point credit and separate bonuses.
- P2: [Redump original USA disc metadata](https://redump.info/disc/460)
  and [certified retail packaging](https://www.cgcvideogames.com/en-US/cert-lookup/results?certNumber=1023484007).
  The recorded serial matches the photographed retail product. The
  disc executable timestamp is not treated as the retail day.
- P3: [PlayStation Store authorised reissue](https://store.playstation.com/en-us/product/UP0102-PPSA38465_00-CLASSICDINO20001).
  PlayStation lists Capcom and the 2026 distribution for PS4 and PS5.
  It is a legal product link outside the selected analysis fixture.
- P4: [Capcom annual report 2001](https://www.capcom.co.jp/ir/english/data/pdf/Annual2001.pdf#page=6).
  Capcom identifies the original PlayStation sequel in its 2000–2001
  sales report. Only the original release year is asserted here.
- G1: [TWalton's contemporary PlayStation route](https://gamefaqs.gamespot.com/ps/913995-dino-crisis-2/faqs/9098).
  Sections 3b and 4a describe the controls, three-enemy ambush,
  optional later engagements, ladders and the first save/shop.
- W1: [LongplayArchive, NTSC PlayStation run](https://www.youtube.com/watch?v=MTYSVezQ1Bg&t=405s),
  July 16, 2026. Normal is selected near 00:22. Inspect the first
  named route entrance near 06:51,
  the shotgun and three initial credits about 07:18–07:24, the
  simultaneous counter and combo near 08:07, and the outgoing
  ladder and resumed movement around 08:39–08:48.
- W2: [Dfactor Longplays, PlayStation no-damage route](https://www.youtube.com/watch?v=MvMzO3Ef2uE&t=700s),
  December 22, 2023. The video shows the English inventory and
  Support File near 11:40–12:52, then the same ambush and continued
  point credits in the jungle. The North Route 2 map is visible
  around 15:57. The upload identifies PS1; the exact region and
  disc mastering are not exposed in the sampled frames.
- Family: `FAM-009`. Position and retarget in response to approaching
  enemies while retaining the option to leave the current fight.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Move or turn Dylan through the local trail as raptors
  arrive. Use the changing views of the same traversable area to
  reach the ladder. DC2-002, DC2-005.
- `ACT-161` — Fire the readied shotgun at a reachable hostile.
  The weapon event and the confirmed defeat are distinct. DC2-002–DC2-003.
- `ACT-341` — Address the usable ladder and take the contextual
  traversal action. DC2-005.
- `ACT-1049` — Request a different automatic target while readiness
  remains engaged. The next target choice precedes the separate
  firing input. DC2-002.

### System Behaviour Genes

- `SYS-2285` — Credit a defeat with spendable points. An eligible
  subsequent defeat during live credit increases the chain and
  adds distinct bonus credit. The observed count advances for
  defeated actors rather than ordinary hits. DC2-003.
- `SYS-2286` — Evaluate the room at exit using its defeat tally and
  damage history. Apply a separate award if the documented minimum
  is met and Dylan has remained unharmed. DC2-005.
- `SYS-2287` — Recognise the attack against a hostile in its own
  attack interval as a counter. Counter feedback is independent
  of the succession marker and can overlap it. DC2-004.

### Constraint Genes

- `CON-285` — The current main weapon and readiness state must
  admit a shot, and shotgun rounds are finite. The documented
  sub-weapon input is separate. DC2-002.

### Information Genes

- `INF-179` — The fixed local field views disclose the currently
  visible raptors, obstacles and ladders. Threats can move
  between views. Read the live credit and the eventual room
  result as separate feedback channels. DC2-002–DC2-005.

### Objective Genes

- `OBJ-026` — Reach the exit ladder and continue into North
  Route 2. The no-damage result is an additional scoring outcome,
  distinct from route entry. DC2-005.

### Time Genes

- None isolated. The active credit interval and the hostile attack
  window are parameters of their respective settlement behaviours.
  No exact interval length is inferred from footage.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| Dylan enters North Route 1 and the local raptors approach | Ready the shotgun and fire at an available target | The first observed defeat shows 100 points and 99 rounds. The original manual distinguishes the ready, change-target and fire inputs. | DC2-002–DC2-003 |
| The first defeat's credit is live and another raptor is still available | Fire on successive distinct raptors | Combo 02 appears with 98 rounds and Combo 03 with 97. The next movement view briefly displays 360 points; that pop-up is not the room total or a universal three-defeat formula. | DC2-003 |
| A raptor attacks within the live fight | Time an ordinary attack to the hostile's attack interval | The capture shows Counter alongside the active Combo marker. The exact counter payout and internal timing are not separated from the mixed credit. | DC2-004 |
| Dylan reaches the ladder after the credited defeats, without damage in the recorded area | Use the ladder to descend to North Route 2 | The outgoing area result settles at 6,000 No Damage points, Max Combo 10 and Room Total 9,710. Dylan resumes movement at the foot of the ladder in the next section. | DC2-005 |

## Strategic and experiential structure

Time spent fighting can produce spendable points but costs ammunition
and lets more threats approach. Moving out keeps the traversal goal
separate from maximising the reward. The room can report a high
combo and no damage at the same boundary, with each value preserving
different information about the route.

## Replay and variation

The two recordings use different positioning and time spent near the
first approach. The W1 numbers establish an example rather than a
route-wide payout table. The booklet gives an example of additive
combo bonuses. No full accounting reconciles each time-dependent
pop-up, counter award and final room total.

## Adjacent systems and history

The manual and in-game Support File establish that defeat points
purchase supplies. Shop transactions, equipment upgrades and later
encounters are outside this packet. The first Dino Crisis corpus
record uses a different opening objective involving the generator
and pursuit; sequel branding does not supply a signature match.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161`, `ACT-341`, `ACT-1049` | Dylan, shotgun, ladder input and readied target change |
| System Behaviour | `SYS-2285`, `SYS-2286`, `SYS-2287` | Spendable defeat credit, combo window, exit settlement and counter |
| Constraint | `CON-285` | Compatible current weapon, readiness and finite rounds |
| Information | `INF-179` | Visible local threat and route geometry |
| Objective | `OBJ-026` | Descent and resumed control in North Route 2 |
| Time | None | Credit display interval and hostile attack phase remain parameters |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `881` (`GAME-0001`–`GAME-0881`).
- Exact genome matches: none.
- Tied near matches: `GAME-0796` — MOUSE: P.I. For Hire (`5 / 15 = 0.333333`).
- Supported combination subsets: none.
- Scan date: 2026-12-05.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0796` — MOUSE: P.I. For Hire | `ACT-008`, `ACT-161`, `ACT-341`, `CON-285`, `OBJ-026` | Both position an armed avatar and use a contextual route exit. MOUSE's scoped Micer sequence distinguishes the loaded rounds, carried reserve, reload and resupply before an elevator. Dylan uses target change while the weapon stays readied and can improve the separately settled room reward through eligible successive defeats, counters and avoiding all damage. | Near, `0.333333` |

## Taxonomy impact

[Taxonomy Change 621](../../../research/taxonomy-changes/TAXONOMY_CHANGE_621.md)
records retargeting under readiness and three distinct scoring
transitions. The colour of the markers, exact points and chosen
ladder are carrier parameters.

## Delta summary

A normal shot can complete a defeat and continue a temporary sequence.
A counter and an exit bonus apply on separate predicates. The exit
bonus depends on the history of this area through its boundary.

## New facts

- DC2-003 records the separate defeat and combo readouts alongside
  finite ammunition.
- DC2-004 shows counter recognition alongside a live combo.
- DC2-005 records the fully settled score and resumed traversal.

## New genes

- `ACT-1049`, `SYS-2285`, `SYS-2286` and `SYS-2287`.

## New combinations

- None. No verified proper subset matches the packet.

## Taxonomy changes

- Four additions and six reuses. See
  [Taxonomy Change 621](../../../research/taxonomy-changes/TAXONOMY_CHANGE_621.md).

## Negative results

- The sampled frames do not establish the duration of targeting or
  scoring windows, the reason each base credit changes, the no-damage
  scaling function or an exact North American retail day.
- The final room total is not attributed to the last shot or to the
  largest displayed combo alone.

## Follow-up

Hold the route and starting weapon fixed, then compare a five-defeat
exit without damage with a matched exit after damage and healing.
A separate instrumented run could isolate the counter amount from
the same defeat's other credit.
