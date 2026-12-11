---
game_id: GAME-0910
slug: new-pokemon-snap
game_title: New Pokémon Snap
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-502
    - ACT-507
  system:
    - SYS-045
    - SYS-2141
    - SYS-2330
    - SYS-2331
    - SYS-2332
  constraint:
    - CON-673
    - CON-674
    - CON-675
  information:
    - INF-299
    - INF-378
  objective:
    - OBJ-214
  time:
    - TIM-003
---

# Game: New Pokémon Snap — First daylight Park expedition

Use the canonical [vocabulary and signature rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Frame living subjects from the moving NEO-ONE, select submissions
and settle the first Park (Day) appraisal.

## Analysis scope

- Version / ruleset: the commercial English-language Nintendo
  Switch game released April 30, 2021, using the base stock and
  initial Park (Day) route. Launch-era published sources and two
  Switch captures support the scoped behaviour. The detailed
  witness was uploaded in 2023. Its exact installed patch is unknown.
- Structured analysis target: `PLAT-NINTENDO-SWITCH`,
  Florio Nature Park (Day), the first Research Level 1 expedition.
- Primary decision loop: aim and time the shutter while the
  NEO-ONE carries the player along the route. Choose when to spend
  one of 72 exposures on a passing subject. At the lab, select one
  image per species for behaviour classification and composition
  scoring. File the evaluated subjects and settle course research.
- Entry and exit: begin with field control and 72 exposures at
  the start of the first Park (Day) run after the camera lesson.
  End after the professor's appraisal and expedition settlement
  reach Research Level 2 for the same course. Use the captured
  Comfey example to make the scoring boundary reproducible.
- Included: automatic carrier movement, independently controlled
  framing, moving or briefly available subjects, shutter and exposure
  budget, recognised frames and current-session selection, one-per-species
  submission, six scoring categories, separate behaviour stars and
  score colour, Photodex registration and course-level advancement.
- Excluded: the introductory stationary camera lesson, subsequent
  Park runs, scan tools, lures, Illumina effects and night variants,
  later route branches, archive replacement choices in repeated runs,
  exact research-point formulas for old records, editing, online
  sharing, and added courses or portability to another platform.
- Potential scoped modules: compare two pictures of the same
  species at different behaviour tiers, or compare the cleared
  level with the next expedition while holding shot timing constant.
- Direct-play status: no independent Switch session. The detailed
  English Switch trace and an independent launch-period capture were
  inspected as muted background frames. Controller configuration,
  exact binary revision and end-of-roll behaviour were not tested.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| NPS-001 | The game released on Nintendo Switch on April 30, 2021. Its opening Park (Day) expedition is a moving camera route after the separate control lesson. | Confirmed | Corroborated | High | P1, P2, P3; W1 09:54–10:25; W2 10:27–11:32 |
| NPS-002 | The carrier advances as the player frames the scene. The HUD starts with 72 exposures, displays recognised subjects, and updates the count and recently captured thumbnail as photos are taken. W1 shows Bidoof and a brief Magikarp opening at a rock in the pond. | Observation | Corroborated | High | P2; W1 10:24–10:54 and 12:50–12:55; W2 11:20–15:00; S2 |
| NPS-003 | The goal ends this run with exposures unused. The lab shows 59 photographs and 13 Pokémon photographed for W1's first Park (Day) attempt. | Observation | Corroborated | High | W1 13:51–14:23 |
| NPS-004 | After the route, selectable recognised photos are grouped by species. One frame per species can be submitted, even when the trip produced several candidates or tiers. The submitted picture is appraised after selection. | Observation | Corroborated | High | W1 14:20–15:00; W2 15:23–17:30; S1 |
| NPS-005 | The appraisal distinguishes captured behaviour tier, shown by one to four stars, from a quality score, shown numerically and by colour. The components are pose, size, direction, placement, other Pokémon and background. | Confirmed | Corroborated | High | P2; W1 15:00–17:24; S1 |
| NPS-006 | W1's accepted Comfey photo has one gold star and scores 3,575: 500 pose, 1,332 size, 869 direction and 874 placement, with zero other-Pokémon points and no background bonus. The reviewed subject is stored in its species-and-star Photodex slot. | Observation | Corroborated | High | W1 17:11–17:24; P3 and S1 |
| NPS-007 | After appraisal W1 shows +44,803 expedition points and Research Level 2 for Park (Day). A later expedition at a new course level can present different behaviour or positions. The exact breakpoints and repeat-credit formulas are outside this trace. | Observation | Corroborated | High | W1 17:29–17:59; P2, P3 and S3 |

## Basic data

- Release / origin: Bandai Namco Studios. Commercial release
  for Nintendo Switch, April 30, 2021.
- Platform: Nintendo Switch, English, Park (Day) at its
  first level with the standard NEO-ONE route.
- Mechanical family: `FAM-010` for fleeting photo opportunities on
  an advancing route, independent of the later lab selection.
- Primary sources:
  - **P1** [Nintendo Switch product page](https://www.nintendo.com/en-gb/Games/Nintendo-Switch-games/New-Pokemon-Snap-1799500.html?nsuid=70010000037990),
    platform, commercial release date and core photography loop.
  - **P2** [The Pokémon Company launch release](https://press.pokemon.com/en/NEW-POKEMON-SNAP-AVAILABLE-NOW),
    NEO-ONE, expedition research and the distinct rating meanings.
  - **P3** [Official Photodex guide](https://newpokemonsnap.pokemon.com/en-ca/create-photodex/),
    behaviour tiers, quality factors and course research.
  - **W1** [English Nintendo Switch Park (Day) capture](https://www.youtube.com/watch?v=-n2JRIk2USA&t=620s),
    starting allowance, the selected expedition, appraisal and
    settlement. The video title identifies the Switch release.
  - **W2** [Launch-period Switch walkthrough](https://www.youtube.com/watch?v=FinUJ23KTJw&t=650s),
    independent corroboration of the first day route and selection.
    Its other runs and actual scores are not part of W1's sample.
- Secondary sources:
  - **S1** [Serebii photo evaluation reference](https://www.serebii.net/newpokemonsnap/photorating.shtml),
    one candidate per species, four behaviour categories, six
    composition factors and the numerical colour bands.
  - **S2** [Meristation launch review](https://as.com/meristation/2021/04/28/analisis/1619615248_978317.html),
    72 exposures and independent aim during on-rails movement.
  - **S3** [Nintendo Life guide](https://www.nintendolife.com/guides/new-pokemon-snap-walkthrough-tips-hints-complete-pokedex-photodex),
    research-level-specific encounters. Later examples are contextual.
- Claim IDs: NPS-001–NPS-007.

## Mechanical decomposition

### Action Genes

- `ACT-502`: frame the current view and commit a shutter exposure
  during one moving opportunity.
- `ACT-507`: pick a single recognised picture for each submitted
  species after returning to the lab.
- Claim IDs: NPS-002–NPS-004.

### System Behaviour Genes

- `SYS-045`: the vehicle and visible subjects advance on the live
  simulation without a separate movement command for each step.
- `SYS-2141`: a recognised shutter exposure produces a named,
  selectable photo and lets the route continue.
- `SYS-2330`: appraisal gives the observed behaviour a tier and
  independently evaluates the quality of the picture.
- `SYS-2331`: the resulting Photodex slot is keyed by species
  and behaviour tier.
- `SYS-2332`: accepted expedition points advance the research
  level of the completed course.
- Claim IDs: NPS-002 and NPS-004–NPS-007.

### Constraint Genes

- `CON-673`: independent camera aim does not steer the NEO-ONE.
- `CON-674`: one expedition allows 72 shutter exposures.
- `CON-675`: submit a maximum of one exposure per species per
  appraisal, across all behaviour tiers.
- Claim IDs: NPS-002–NPS-004.

### Information Genes

- `INF-378`: read recognition and remaining exposure count
  in the moving viewfinder.
- `INF-299`: use the result's individual point categories,
  total and visible star presentation after the course.
- Claim IDs: NPS-002 and NPS-005–NPS-007.

### Objective Genes

- `OBJ-214`: finish the moving photo course, select a usable frame
  and obtain its appraisal. Comfey provides the observed result.
- Claim IDs: NPS-003–NPS-007.

### Time Genes

- `TIM-003`: the field moves as the player aims. Waiting can improve
  a pose or close the opportunity before the shutter is used.
- Claim IDs: NPS-002 and NPS-003.

## Reproducible transitions

| Before | Input or event | Observed result | Claims |
| --- | --- | --- | --- |
| The camera lesson is finished and Park (Day) is available | Start the first expedition | NEO-ONE enters the moving course with 72 exposures | NPS-001–NPS-002 |
| A subject is available near the route | Re-aim and use the shutter while it is visible | A thumbnail and named subject appear. The displayed allowance later reads 34 at the Magikarp by the rock | NPS-002 |
| NEO-ONE approaches the course exit | Let it reach the end-of-course portal | In W1, thirteen exposures remain near the exit. The lab reports 59 photographs and 13 Pokémon photographed | NPS-003 |
| The session has multiple pictures of some species | Select one candidate per species and submit them for appraisal | The view switches from the curation grid to named photo evaluations | NPS-004 |
| W1's new Comfey photo is under appraisal | Read its component scores and accepted image | One gold star and 3,575 points. The sum is 500 + 1,332 + 869 + 874, with no other-subject or background bonus | NPS-005–NPS-006 |
| The appraisal has settled | Continue through the course-results screen | The Park (Day) result shows +44,803 expedition points and Research Level 2 | NPS-007 |

## Strategic and experiential structure

A camera opportunity depends on where the carrier and the subject
are when the shutter fires. Saving film gives flexibility later
on the route, but extra shots of one species only expand the
subsequent choice of candidate. In a category that has already
been documented, a large, well-placed image can score well. A
different behaviour can fill another category even if its score
is lower. The observed gold one-star Comfey illustrates the two
independent aspects of appraisal.

## Replay and variation

- Begin after the camera lesson, before the first Park (Day)
  expedition, at Research Level 1 with the default tools.
- Check the starting allowance, track a named subject near
  the water and compare the remaining count before the goal.
- Select one frame per species and read the component values.
  A different exposure can change the result. The 3,575-point
  Comfey and 44,803-point settlement describe the recorded attempt.

## Adjacent systems and history

The original Nintendo 64 game shares the moving capture and
delayed selection loop. This Switch game divides the record by
behaviour tier and scores future course research. The introductory
Park route is available before the later free routes listed in
[Nintendo's update history](https://en-americas-support.nintendo.com/app/answers/detail/a_id/55164/~/how-to-update-new-pok%C3%A9mon-snap).

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-502, ACT-507 | Live shutter and later species-level selection |
| System Behaviour | SYS-045, SYS-2141, SYS-2330, SYS-2331, SYS-2332 | Moving field, selectable record, independent rating axes, slots and course levels |
| Constraint | CON-673, CON-674, CON-675 | Fixed route, finite roll and one submission per species |
| Information | INF-299, INF-378 | Field recognition, exposure count and detailed appraisal |
| Objective | OBJ-214 | Reach the goal and submit a scored subject |
| Time | TIM-003 | Live windows while the vehicle advances |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `909` (`GAME-0001`–`GAME-0909`).
- Exact genome matches: none.
- Tied near matches: `GAME-0371` — Pokémon Snap (`10 / 17 = 0.588235`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Pokémon Snap (GAME-0371)](pokemon-snap.md) | ACT-502, ACT-507, CON-673, CON-674, CON-675, INF-299, INF-378, OBJ-214, SYS-045, TIM-003 | Both give independent camera direction on a moving course, a finite roll, one submitted shot per species, and later appraisal. The earlier Beach scope includes food-lure response and best-per-species Report retention. The first Switch expedition files an evaluated photo by behaviour tier, uses a separate quality colour, and upgrades the completed course's research level. | Near, `0.588235`. |

## Taxonomy impact

Reuse eleven active genes. Admit three for separate behaviour
and composition measures, species-and-tier filing, and course
research settlement. Keep the earlier game's food-lure and
single best-record rules within their scopes.

## Negative results

- `ACT-506` and `SYS-1008` describe a placed lure and its
  response. The first daylight run uses the available camera
  and observes behaviour without the later lure.
- `SYS-1009` compares and retains the best picture for a subject
  type. It does not model four separate behaviour slots.
- `SYS-299` changes a character's level. The displayed threshold
  in this scope belongs to the completed course.
- Exact return-on-empty-roll timing, hidden scoring coefficients,
  and the scoring effect of a photo edit are outside the evidence.
  Re-Snap is not the source used for these lab appraisals.

## Delta summary

Photography on a moving course separates capture and curation.
The new appraisal supplies independent behaviour and quality
judgments plus retained research credit for that course.

## New facts

- [Observation | Corroborated | High] The selected Comfey
  image earns one gold star and 3,575 points (NPS-006).
- [Observation | Corroborated | High] The first Park (Day) run
  earns 44,803 points and reaches Research Level 2 (NPS-007).

## New genes

- [Observation | Corroborated | High] SYS-2330, SYS-2331 and SYS-2332.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 648](../../../research/taxonomy-changes/TAXONOMY_CHANGE_648.md).

## New questions

- Can a matched pair of Comfey pictures from the same course
  expose a higher behaviour tier but a lower composition score?
- Which opportunities in the same Park section change after
  the new research level, given the same framing and timing?

## Next recommended game

- [Hypothesis | Limited | Medium] Shadowrun, original North
  American SNES release of 1993.
- Optimisation criterion: continue the approved platform and era
  rotation with the opening keyword investigation.
- Expected information gain: compare evidence appraisal with
  learning and reusing dialogue keywords on an investigation route.
- Backlog impact: continue Selection 085 in its approved order.

## Why this game

- [Hypothesis | Limited | Medium] The Switch route retains the
  original live shutter and post-course curation loop while
  making captured behaviour and quality separately visible.
