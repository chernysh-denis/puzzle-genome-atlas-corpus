---
game_id: GAME-0872
slug: lady-sia
game_title: Lady Sia
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-341
    - ACT-759
  system:
    - SYS-037
    - SYS-112
    - SYS-215
    - SYS-369
    - SYS-755
    - SYS-935
    - SYS-1363
    - SYS-2273
    - SYS-2274
  constraint:
    - CON-269
  information:
    - INF-119
    - INF-179
    - INF-756
  objective:
    - OBJ-425
  time:
    - TIM-003
---

# Game: Lady Sia — free the griffin to finish The Castle

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The prisoners contribute to one level result. The bird on the rooftop
controls a separate transition to that result.

## Analysis scope

- Version / ruleset: English selection of the 2001 North American Game
  Boy Advance cartridge, booklet code AGB-ALDE-USA. RFX Interactive
  developed it and TDK Mediactive published it. Target:
  `PLAT-GAME-BOY-ADVANCE`. The manufacturer booklet identifies the
  target rules. The recorded hardware and cartridge revisions are unverified.
- Packet: the main stage The Castle in Athorre, from control in the
  opening jail corridor with the guide and the lever ahead until the
  rooftop griffin's release, mounted departure, rating and return to
  stage selection. The earlier escape scene has no separate rating in
  this packet. The later playable flight is outside the packet.
- Primary decision loop: read the current ledges and hazards, walk
  quietly past the sleeper, open the passage with its lever and choose
  a way up. Jump, climb or ride a moving support. Decide whether to detour
  to a prisoner, diamond or refill before reaching the tethered bird.
  Use the available sword and limited magic to get through the relevant
  obstacles. Reach the rooftop, free the bird and board to leave.
- Success: the rooftop encounter releases the named exit carrier, Sia
  boards and the rating appears. The stage map then offers Algambiade.
  The 46-point route reaches it with zero credited human prisoners.
- Included: the lever-linked door, ledge catches, moving hooks and
  platforms, local attacks and breakable barriers, checkpoint mist,
  limited magic, collectible and captive credits, the bird departure,
  and the four-component rating with separate elapsed time.
- Excluded: later elemental spells, the boss and bonus stages, playable
  flight outside this exit sequence, hardware timing, invulnerability
  durations, exact resource persistence after power loss and shortcuts
  that depend on glitches. The bonus condition is recorded as documented
  follow-on context only.
- Direct-play status: no personal Game Boy Advance session. Reviewed the
  North American booklet, the publisher's shipping notice, a detailed
  route account and muted frame samples from three published captures.
  The fast route corroborates only its visible rating and normal map
  transition. It does not validate tricks or exact regional capture parity.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| LS-001 | The target is the AGB-ALDE-USA Game Boy Advance edition from 2001, with English selected. | Observation | Corroborated | High | P1 front cover and language options, P2. |
| LS-002 | Use the lever beyond the sleeping guard to open the lower passage. A compatible edge can catch Sia and permit a pull-up or drop. Moving platforms and hooks carry her along their own course. | Observation | Corroborated | High | P1 pp. 10–14; W1 2:52–3:24 and 4:29–5:48; G1. |
| LS-003 | Sword strikes defeat relevant threats or break compatible obstructions. The crouched or quiet approach is available before fighting. Directed energy shots spend the magic reserve; a compatible hit on the barrel clears the tower route. | Observation | Corroborated | High | P1 pp. 7, 10–14; W1 2:52–3:26; W2 8:33–8:48; G1. |
| LS-004 | Cut one bound prisoner's ropes and immediately see the individual count rise. Each freed prisoner contributes five rating points and the fifth rescue grants one additional life. | Observation | Corroborated | High | P1 pp. 6, 8 and 19; W1 4:38–4:45 and result; W2 result. |
| LS-005 | Contact with diamonds grants collection credit. The nineteenth diamond has a separate extra-life reward. Checkpoint mist records the current condition for a death return. | Observation | Corroborated | High | P1 pp. 8–9; W1 visible credits and checkpoint; G1. No death-persistence test performed. |
| LS-006 | The rooftop bird is freed in the exit sequence. Sia mounts, after which the rating and map appear. Human rescue count is not an access quota for the same exit. | Observation | Corroborated | High | W1 11:24–11:57; W2 9:15–9:46; W3 1:59–2:15. |
| LS-007 | The rating uses separately weighted diamond, prisoner, remaining health and remaining magic contributions. Elapsed time is shown separately. | Observation | Corroborated | High | P1 pp. 6, 8–9; W1 11:54; W2 9:41; W3 2:04. |

## Basic data

- P1: [North American AGB-ALDE-USA instruction booklet](https://findmymanual.org/api/manuals/1111/file).
  Printed p. 6 describes the rating, pp. 7–9 cover health, magic, lives,
  collectibles and checkpoints, and pp. 10–14 cover Sia's controls.
- P2: [TDK Mediactive shipping notice, September 27, 2001](https://www.nintendoworldreport.com/news/6522/lady-sia-ships).
  This dates the publisher's shipment announcement. Retail catalogues
  report different days, so the cartridge target is identified by year and code.
- W1: [Kawaii Games' complete-clear recording](https://www.youtube.com/watch?v=XJ7Jfu4kPsA&t=159s).
  The Castle chapter runs from 2:39 to 11:57. At closeout the four
  components are each 25, the time is 07:23 and the rating reads `PERFECT!`.
- W2: [VICIOGAME Retro Games' conventional Castle route](https://www.youtube.com/watch?v=Gbq4wEcZsWI&t=545s).
  This closeout has 24 diamonds and all five human rescues. The displayed
  rating is 99 with a 06:01 elapsed time and the next stage opens.
- W3: [Any-percent player capture of a zero-rescue exit](https://www.youtube.com/watch?v=5sTtSJoHcB8&t=118s).
  At closeout, 6 diamond points, 0 prisoner points, 15 health points and
  25 magic points sum to 46. Sia enters Algambiade after the map. The
  capture's fast traversal is outside the ordinary route model.
- G1: [WishingTikal's firsthand Castle walkthrough](https://gamefaqs.gamespot.com/gba/473916-lady-sia/faqs/41061),
  section C1-1. Corroborates the hook, the lever, the tower obstruction,
  the five prisoner locations and the final bird.
- Family: `FAM-017`. Addressed opening, support access and the bird
  release occur in order. Optional score detours branch off that route.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Steer Sia, choose a quieter gait near the sleeper, jump
  between roofs and climb the provided ladders. LS-002–LS-003.
- `ACT-161` — Direct normal sword and energy attacks at an eligible
  hostile, breakable object or restraint. Use the sword for the bound
  prisoner rather than merely touching him. LS-003–LS-004.
- `ACT-341` — Address the authored lever to operate its linked passage.
  Manual targeting of the visible fixture is separate from approaching
  the opened route. LS-002.
- `ACT-759` — An eligible edge automatically catches Sia. Choose to
  pull up or drop instead of holding a separate grip input. LS-002.

### System Behaviour Genes

- `SYS-037` — Contact with a diamond removes it from the route and credits
  the current level's diamond count. The stage remains live. LS-005.
- `SYS-112` — Pulling the addressed jail lever opens the otherwise blocked
  lower passage. Its visible open state enables the return below. LS-002.
- `SYS-215` — Sia's directed sword and projectile attacks settle against
  live hostile responses while she traverses. LS-003.
- `SYS-369` — The mist checkpoint records Sia's condition for return after
  death, as documented by the booklet. The stage's mist was observed,
  without a death test proving transient fields beyond that description. LS-005.
- `SYS-755` — Eligible attack damage can remove the gate or detonate the
  barrel at the tower. The second event opens a changed route. LS-003.
- `SYS-935` — The nineteenth collected diamond grants a separate extra
  life according to the booklet. It is not the level rating trigger. LS-005.
- `SYS-1363` — Board or grasp an authored carrier and move with it until
  letting go or jumping to a destination. LS-002.
- `SYS-2273` — Cutting a bound person's restraint gives immediate,
  separate rescue credit. Reaching the level's fifth credited person
  also grants an extra life. LS-004.
- `SYS-2274` — The collected diamonds and freed prisoners contribute
  alongside remaining health and magic to the settled rating. One point
  per diamond and magic unit, five per freed prisoner and health unit.
  Elapsed time is a separate recorded value. LS-007.

### Constraint Genes

- `CON-269` — An eligible magic attack requires enough current energy.
  Expenditure can change both available ranged options and the result's
  remaining-magic component. LS-003, LS-007.

### Information Genes

- `INF-119` — Sia's current health and magic have separate visible
  indicators, enabling a refill or expenditure decision. LS-005, LS-007.
- `INF-179` — Read the current enemies, platforms, ladders, prisoners
  and nearby pickups before choosing a route. LS-002–LS-005.
- `INF-756` — The result panel reports the four weighted contributions,
  aggregate rating and separately labelled elapsed time. Prisoner points
  are not a count of people. LS-007.

### Objective Genes

- `OBJ-425` — Release the captive exit mount and depart on it to obtain
  the stage result and return to the map. The independently rated human
  rescues do not replace this terminal. LS-006–LS-007.

### Time Genes

- `TIM-003` — Choose movements and attacks while the moving supports and
  threats progress in real time. Dialogue and the end report are separate
  interface states. LS-002–LS-003, LS-006.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| The jail passage below is blocked | Walk past the sleeping guard and pull the reachable lever | The door below opens, allowing the return under the ledge and escape to the exterior. | LS-002 |
| One bound person is on the upper walkway | Climb and use the shown B-button slash on the bindings | The person is freed and the first prisoner icon shows one; the level stays in play. | LS-004 |
| The chosen path has an interrupted span or height gap | Catch the edge or hold the moving hook until the next takeoff | The edge gives a pull-up choice. The hook carries Sia until the jump or drop. | LS-002 |
| The upper route has a breakable gate and a tower by an explosive barrel | Apply eligible damage to the gate and hit the barrel at the tower | The gate opens by breaking. The nearby tower falls, changing the route. | LS-003 |
| The griffin is still tethered on the last roof | Approach the bird and resolve its release and boarding sequence | Sia mounts and the scene advances to the result screen. | LS-006 |
| The clear is settled with different route totals | Compare equal-resource runs with 25 and 24 diamonds, then the zero-rescue run | The first earns perfect, the second 99, and the third 46. All three reach stage selection; elapsed time has its own field. | LS-006, LS-007 |

## Strategic and experiential structure

At a split in the walkways, a prisoner detour can raise the eventual
rating and help reach the extra life. A diamond and a health refill
affect different parts of the score. Spending magic to remove a
barrier can trade remaining-magic points for a safer route, so the
optional refill detour remains useful. The griffin exit instead
settles whichever totals the player brings to the roof.

## Replay and variation

Begin The Castle with the standard cartridge rules. Observe the
first upper-walkway prisoner show a rescue credit after the slash.
For the comparison, reach the same rooftop exit after choosing
different treasures and rescues; read the four component values
before using the map. The frame samples show successful 100, 99
and 46 point routes. They do not establish an exact minimum possible
rating or which precise attack input is mandatory in the final
approach from every position.

## Adjacent systems and history

Perfect ratings on every ordinary level in a world unlock its bonus
level according to the booklet. This is a different gate from leaving
The Castle. The selected exit mounts the griffin as part of a
scripted transition. Direct control of it in later stages is outside
the recorded packet.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161`, `ACT-341`, `ACT-759` | Gait, jump, climb, compatible hit, lever and caught ledge |
| System Behaviour | `SYS-037`, `SYS-112`, `SYS-215`, `SYS-369`, `SYS-755`, `SYS-935`, `SYS-1363`, `SYS-2273`, `SYS-2274` | Pickups, passage, combat, condition snapshot, breakage, extra-life milestone, moving support, rescue and rating |
| Constraint | `CON-269` | Available magic for an eligible attack |
| Information | `INF-119`, `INF-179`, `INF-756` | Resource display, local route and allocated result points |
| Objective | `OBJ-425` | Free and board the exit mount |
| Time | `TIM-003` | Live travel and combat while supports move |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `871` (`GAME-0001`–`GAME-0871`).
- Exact genome matches: none.
- Tied near matches: `GAME-0558` — Moss (`9 / 28 = 0.321429`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0558` — Moss | `ACT-008`, `ACT-161`, `ACT-341`, `ACT-759`, `SYS-037`, `SYS-1363`, `SYS-369`, `SYS-755`, `TIM-003` | Both openings steer a character across ledges and changing supports and allow attacks on compatible targets. Moss uses Reader manipulation to prepare a traversable destination for Quill. Sia opens her own path and chooses prisoner and resource detours that feed a rating when she releases and boards the exit creature. | Near, `0.321429` |

## Taxonomy impact

[Taxonomy Change 611](../../../research/taxonomy-changes/TAXONOMY_CHANGE_611.md)
separates restraint and life credit, the mixed rating, its component display
and the rescued mount terminal. Fifteen existing definitions transfer.

## Delta summary

Sweep the castle for a higher rating or take the shorter route. The
bird departure settles either outcome and exposes the same successor.

## New facts

- LS-004 distinguishes immediate human rescue credit from the life
  awarded at the documented count.
- LS-006 shows advancement with zero credited human prisoners.
- LS-007 confirms the missing-diamond penalty and four-way point breakdown.

## New genes

- `SYS-2273`, `SYS-2274`, `INF-756`, `OBJ-425`.

## New combinations

- None. The complete scan supports no verified proper subset.

## Taxonomy changes

- Four additions and fifteen reuses. See
  [Taxonomy Change 611](../../../research/taxonomy-changes/TAXONOMY_CHANGE_611.md).

## Negative results

- The score is not a necessary completion quota.
- No proof of zero-score feasibility, hidden minimum-time constraint, or
  field-level checkpoint restoration beyond the booklet scope.
- The captures do not prove a precise controller event or cartridge revision.

## Follow-up

Test a natural approach to the bird with and without an explicit sword input
from the same position. Test whether prisoner credit survives a deliberate
death before and after the mist checkpoint.

## Next recommended game

- [Slay the Princess: The Pristine Cut](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_080.md)
  shifts from physical rescue and stage settlement to a released PS5
  dialogue and action branch with a recorded successor.
