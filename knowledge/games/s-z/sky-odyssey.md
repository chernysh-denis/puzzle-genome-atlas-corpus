---
game_id: GAME-0967
slug: sky-odyssey
game_title: Sky Odyssey
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-321
  system:
    - SYS-556
    - SYS-822
    - SYS-1773
  constraint:
    - CON-472
  information:
    - INF-818
  objective:
    - OBJ-460
  time:
    - TIM-003
---

# Game: Sky Odyssey — Fly through the ravines and land in Eden

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
A fixed-wing flight can reach its destination with rings still
uncredited. The first Adventure mission settles on an accepted
landing in Eden and then evaluates how the player flew.

## Analysis scope

- Version / ruleset: original English North American PlayStation 2
  retail disc `SLUS-20134` (2000), `PLAT-PLAYSTATION-2`. Adventure
  mode, first mission The Adventure Begins, base Swordfish Mk.I
  biplane, normal Type-A controls as documented for reproduction.
- Entry: start the first mission from the Adventure intermission.
  Read the briefing and begin at the starting strip with the
  starter aircraft. Keep the ordinary chase instruments on.
- Primary decision loop: raise throttle and lift off after the
  speed indication permits it. Fly northwest toward Arcadie Island, then follow its ravine and tunnel route,
  using bank, pitch, rudder and throttle to keep clearance.
  Use visible rings, live radar and the paused map to check
  direction. Take useful rings while preserving the position and
  speed needed for the next turn. At Eden, align with the marked
  landing area, reduce power and speed, and settle onto grass.
- Exit: verify Mission Clear and its scored result for that same
  flight. Stop before accepting the successor mission or collecting
  any equipment reward.
- Included: hand-flown takeoff, normal flight and manual air
  braking, terrain and contact, sea-level altitude versus
  ground-relative clearance, ordinary ring scoring, approach to
  the correct landing area, and mission-settled evaluation.
- Excluded: tutorial and Target mode, air combat, flight
  instructor mode, optional hidden strips and part rewards,
  unlock progression, custom configurations, minimising time,
  decoding internal grade formulas, and later missions.
- Direct-play status: no independent console or disc session.
  The North American booklet and release/catalogue records fix
  edition and documented inputs. Two English gameplay recordings
  show the scoped geometry, instrument readings and landing result.
  The exact revision and hardware of those recordings are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SKO-001 | Activision issued the original North American English PlayStation 2 disc as SLUS-20134 in 2000. | Confirmed | Corroborated | High | P1, S1, S2 |
| SKO-002 | Under Normal Type-A, directional input controls pitch and roll, L1/R1 control the rudder, and Square/Cross adjust throttle. Holding L1 and R1 together applies the air brakes. | Confirmed | Direct | High | P1 |
| SKO-003 | The first Adventure sortie follows a live terrain-bound route in the Swordfish. Approach and flight control must preserve airspeed, attitude and clearance. | Confirmed | Corroborated | High | P1, S3, S4, S5 |
| SKO-004 | The HUD presents separate heights above sea level and above the ground. Radar and the paused local map help the pilot place the aircraft relative to the route and rings. | Confirmed | Corroborated | High | P1, S4 |
| SKO-005 | The Eden landing is the ordinary terminal of this route. A recorded clear earned credit for 20 of 24 rings and zero time bonus. Finishing therefore does not require completing the entire ring set or earning the bonus. | Confirmed | Corroborated | High | P1, S3, S6 |
| SKO-006 | Settling a completed Adventure attempt displays the ring result, time bonus, damage bonus and aerobatic points with an overall grade. | Confirmed | Corroborated | High | P1, S3, S6 |

## Basic data

- Release / origin: Cross and other development contributors,
  North American edition published by Activision. November 2000
  release reports disagree on the day; the analysis uses the disc
  ID and the original retail ruleset.
- Mechanical family: `FAM-007`, physics and object manipulation.
  Attitude, energy and the available space change what manoeuvres
  can keep the same airframe flying or bring it safely to ground.
- Primary source:
  - **P1** [North American Activision instruction booklet](https://www.videogamemanual.com/PS2/Sky%20Odyssey%20%28USA%29.pdf).
    Printed pp. 3–5 for Type-A controls, takeoff and landing.
    Pp. 8–9 for the HUD and distinct altitude instruments.
    Pp. 12–15 for Adventure mode, briefing, route map and evaluation.
- Secondary sources:
  - **S1** [PSX DataCenter disc and box record](https://psxdatacenter.com/psx2/games2/SLUS-20134.html)
    and [GameFAQs release table](https://gamefaqs.gamespot.com/ps2/429819-sky-odyssey/data),
    original North American disc, publisher and catalogue context.
  - **S2** [GameSpot North American launch coverage](https://www.gamespot.com/articles/sky-odyssey-buzzes-to-north-american-shores/1100-2655667/)
    and [contemporary publishing announcement coverage](https://ps.vgf.com/news/2000/actsky.htm),
    the commercial launch and publisher.
  - **S3** [JankedJesus's Eden sortie](https://www.youtube.com/watch?v=MW-zPwipLY0).
    The recording shows the yellow biplane in the ravine around
    1:54 and in the enclosed route around 3:09–3:38. The approach
    at 5:40–5:54 ends over grass beside stone ruins. At 6:10, the
    Mission Clear screen displays 20/24 rings and no time bonus.
  - **S4** [Video Game Galaxy's English longplay](https://www.youtube.com/watch?v=k1L3Ds4dAAE&t=306s).
    The briefing at 3:00–3:30 identifies The Adventure Begins
    and the northwest route to Arcadie Island. The flight shows
    a ring-passage credit around 5:06
    and separate sea-level and local-altitude readings around 5:30.
  - **S5** [Gameranx account of the opening Adventure route](https://gameranx.com/features/id/21260/article/sky-odyssey-spelunky-and-flavors-of-difficulty/),
    identifies the mission and narrow terrain hazards.
  - **S6** [JaZoNkRoLl's Adventure and scoring guide](https://gamefaqs.gamespot.com/ps2/429819-sky-odyssey/faqs/18586),
    the opening mission's distinct ring score and optional alternate
    strip. [Eden landing discussion](https://www.neoseeker.com/forums/1128/t130598-eden-evil-flowers/)
    corroborates landing at the indicated target.
- Claim IDs: SKO-001–SKO-006.

## Mechanical decomposition

### Action Genes

- `ACT-321`: directly set power, pitch, bank and rudder. Raise
  the nose for takeoff after building airspeed, then combine
  reduced throttle and air brakes on the final approach.
- Claim IDs: SKO-002, SKO-003.

### System Behaviour Genes

- `SYS-556`: thrust, pitch and bank produce live changes to
  aircraft speed and path. Air braking supports descent and
  an approach at a speed compatible with ground contact.
- `SYS-1773`: the opening through an airborne checkpoint ring
  credits that checkpoint to the current attempt. A later total
  records credited rings separately from landing completion.
- `SYS-822`: the mission grades the attempt after completing it.
  Its ring ratio, time bonus, damage bonus and aerobatics remain
  visible as separate inputs or reports on the result screen.
- Claim IDs: SKO-002–SKO-006.

### Constraint Genes

- `CON-472`: takeoff, turns in the ravine, and the final
  landing are viable only with compatible speed, attitude and
  clearance. A turn that puts a wing into the wall can end
  the attempt even when the nose points roughly along the route.
- Claim IDs: SKO-002, SKO-003.

### Information Genes

- `INF-818`: compare the sea-level altitude with the separate
  height above ground. Over raised terrain and on final approach,
  the same sea-level altitude need not leave the same clearance.
- Claim IDs: SKO-003, SKO-004.

### Objective Genes

- `OBJ-460`: bring the aircraft down in the designated Eden
  landing area and verify Mission Clear. Ring credit is evaluated
  independently. The capture establishes an accepted landing but
  does not isolate the final internal speed predicate.
- Claim IDs: SKO-005, SKO-006.

### Time Genes

- `TIM-003`: while not paused, the aircraft continues moving
  between control inputs. Corrections must be made before it
  loses viable clearance or gets too close to the ground.
- Claim IDs: SKO-002–SKO-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Swordfish Mk.I on the starting strip | Raise throttle. When the speed indicator turns white, raise the nose | The aircraft leaves the strip under direct flight control | SKO-002, SKO-003 |
| Terrain turns ahead and the aircraft still has safe clearance | Compare the route and both height readings. Adjust attitude and throttle, then level out | The biplane follows the bend without running into the next wall or ground | SKO-002–SKO-004 |
| An uncredited ring is accessible on the line of flight | Pass through its opening | The game acknowledges the checkpoint credit. Flight continues | SKO-004, SKO-006 |
| Aircraft is clear of the enclosed passage and near the Eden destination | Align with the eligible grassy area. Reduce throttle, use the air brakes as needed, and hold a controlled shallow approach | The aircraft reaches accepted ground contact in the target area | SKO-002, SKO-003, SKO-005 |
| The game accepts the landing | Allow the scene to settle and read the result | Mission Clear and the separate ring, time, damage and aerobatic readout are shown | SKO-005, SKO-006 |

## Strategic and experiential structure

A checkpoint can help the pilot choose a line and improve the
evaluation, but a risky detour can use up clearance needed for
the next turn. Choose stable flight over a difficult optional
ring when the airframe is low or already out of alignment.
Switch from following the canyon to planning a low-speed
landing only when the landing area can be reached without
contacting water, terrain or the ruins.

## Replay and variation

Pause for the map when the forward view hides the next part
of the route. On final approach compare current airspeed and
ground clearance, and keep enough space to correct alignment
before contact. The ordinary landing area illustrated here is
different from the optional hidden strip for a part. A mission
can clear with a lower rank than a fast, low-damage flight
through more of its rings. The exact minimum ring count and
deadline conditions are not inferred from one trace.

## Adjacent systems and history

Training covers other manoeuvres and Target mode uses a
distinct completion predicate with numbered aerial targets.
An alternate strip in the opening mission can award a Shinden
part. These routes and the subsequent refill from a moving
train remain outside this game unit.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-321 | Hand-fly the biplane through takeoff, turns and approach |
| System Behaviour | SYS-556, SYS-822, SYS-1773 | Resolve flight and contact, ring credit and the mission grade |
| Constraint | CON-472 | Keep a viable speed, attitude and clearance |
| Information | INF-818 | Read separate heights above sea level and above ground |
| Objective | OBJ-460 | Settle the mission by an accepted destination landing |
| Time | TIM-003 | Fly and correct the aircraft while the simulation runs |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `966` (`GAME-0001`–`GAME-0966`).
- Exact genome matches: none.
- Tied near matches: `GAME-0661` — Pilotwings (`3 / 13 = 0.230769`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Pilotwings (GAME-0661)](../m-r/pilotwings.md) | CON-472, SYS-556, TIM-003 | Both require managing a live fixed-wing approach within the speed and clearance envelope. Pilotwings scores a guided runway trial through a full stop using prescribed touchdown and stopping measures. Sky Odyssey first leads the aircraft through a ravine, then checks a landing in the destination area. Ring, time, damage and aerobatic evaluation follow the clear. | Near, `0.230769`. |

## Taxonomy impact

- Add `INF-818` and `OBJ-460`. Reuse six existing genes.
  See [Taxonomy Change 703](../../../research/taxonomy-changes/TAXONOMY_CHANGE_703.md).
- Keep the location and eligibility of landing separate from
  scoring, and the two height readings separate from a suggested
  path or automated flight.
- No supported combination subset.

## Negative results

- Reaching Eden's airspace is not sufficient for Mission Clear.
- A reported ring total below 24 and zero time bonus can occur
  on a cleared attempt.
- The scope is not Target mode and does not import its required
  fraction of targets.
- Landing in this mission is not parking, shutdown and logbook
  acceptance.

## Delta summary

Trade speed, height and alignment to stay clear of the ravine.
Land in the marked grass area in Eden to finish. A different
ring total changes the evaluation without requiring a perfect
run through all rings.

## New facts

- [Confirmed | Corroborated | High] The vertical readings use
  two different references and both matter over rising terrain
  (SKO-004).
- [Confirmed | Corroborated | High] A successful Eden landing
  can settle a flight with missed rings and zero time bonus
  (SKO-005, SKO-006).

## New genes

- [Observation | Corroborated | High] `INF-818`, show sea-level
  altitude and ground clearance separately.
- [Observation | Corroborated | High] `OBJ-460`, clear a transit
  flight by landing in its designated area.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_703` adds
  two distinctions and records six reuses.

## New questions

- What contact-state threshold distinguishes an accepted landing
  in Eden from a brief inside-zone bounce?
