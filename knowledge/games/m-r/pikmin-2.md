---
game_id: GAME-0913
slug: pikmin-2
game_title: Pikmin 2
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-050
    - ACT-051
    - ACT-341
    - ACT-1073
  system:
    - SYS-045
    - SYS-066
    - SYS-067
    - SYS-068
    - SYS-1346
    - SYS-2335
  constraint:
    - CON-972
  information:
    - INF-021
  objective:
    - OBJ-023
  time:
    - TIM-003
    - TIM-058
---

# Game: Pikmin 2 — Recovering the Spherical Atlas

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Build enough weighted carrying strength to lift one cave treasure,
deliver it to the Research Pod and bring the haul back to the surface.

## Analysis scope

- Version / ruleset: original North American Nintendo GameCube
  commercial release of August 30, 2004, disc family DL-DOL-GPVE-USA.
  The product identity is corroborated by the box and disc records.
  Exact revisions and hardware used for the two captures are unverified.
- Structured analysis target: `PLAT-NINTENDO-GAMECUBE`,
  Emergence Cave sublevel 2, first successful Spherical Atlas recovery.
- Primary decision loop: compare required strength with committed
  strength. Recall insufficient carriers, convert existing Red
  Pikmin into Purple sprouts, pluck them, and assign a mixed team.
  Let it carry the Atlas to the local pod, then confirm a safe exit.
- Entry and exit: begin after landing on the second and final
  sublevel with a Red squad and before the first Violet Candypop
  Bud conversion. End at the successful geyser return with the
  200-Poko treasure in the salvage tally. The decoded Sphere
  Chart is a separate retained result of this same recovery.
- Included: local leader movement, recall and context-based
  assignment, two conversion plants, sprouts and recruitment,
  active headcount versus weighted carrying strength, live
  route and intake, a suspended surface clock, and separate
  pod credit and safe return. Other sublevel objects appear
  only to reconcile the recorded balance.
- Excluded: credit for the first floor's other treasures as
  independent objectives, combat optimisation, rotation between
  leaders, attack and hazard specialisations, growth by pellets
  on the surface, later cave generation, time rewind, debt
  completion and the separate Wii and Switch releases.
- Potential scoped module: compare a geyser return and manual
  emergency departure with identical received cave treasure.
- Direct-play status: no independent GameCube session. Reviewed
  muted background frames of two routes through the original
  game and corroborated them with GameCube guides. No personal
  test of an aborted expedition, weight exactness across ports,
  or carrier speed at different strengths.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| PK2-001 | The original North American commercial GameCube release dates to August 30, 2004. Emergence Cave's second sublevel holds the Spherical Atlas and two conversion plants in the first visit. | Confirmed | Corroborated | High | P1, S1, S2, S3; W1 16:43–19:24; W2 30:09–32:09 |
| PK2-002 | The Atlas requires 101 carrying strength. An ordinary Red contributes one, and the active field allows 100 individuals. W1 attaches 59 strength and cannot move the globe with that assignment. | Observation | Corroborated | High | W1 17:35–17:55; S2, S3 |
| PK2-003 | A Violet Candypop Bud takes existing Pikmin and plants Purple sprouts rather than adding squad members immediately. Each of the two buds can convert up to five Reds on the first visit. Plucking makes the new Purple followers available, with a carrying contribution of ten each. | Observation | Corroborated | High | W1 19:57–21:27; W2 32:09–33:19; S2, S4 |
| PK2-004 | A mixed assignment advances from 84 to 125 carrying strength in W1 and takes the globe along the cave floor toward the pod. Later the display reads 147 while the visible floor population remains 70. The advancing carrier team does not require step-by-step steering. | Observation | Corroborated | High | W1 22:09–22:55; W2 33:39–34:19; S2, S3 |
| PK2-005 | The pod receives the Spherical Atlas and shows 200 Pokos. Its appraisal decodes geographic data into the Sphere Chart, which unlocks Awakening Wood after return. | Observation | Corroborated | High | W1 22:55–23:53; W2 34:19–35:09; S2, S3 |
| PK2-006 | The surface clock is suspended while the cave simulation moves. A confirmed geyser exit retains the received treasures. W1's salvage rows list the 200-Poko Atlas, two earlier treasures and separate 22-Poko non-treasure credit, for 502 from the cave and 952 of 10,000 overall. Manual abandonment forfeits the cave treasure. This first successful exit ends the day. | Observation | Corroborated | High | W1 25:07–25:35 and 26:48–27:04; W2 35:39–36:19; S2, S3, S5 |

## Basic data

- Release / origin: Nintendo EAD and Nintendo, 2004.
- Platform: original North American Nintendo GameCube.
- Mechanical family: `FAM-015`, coordinating agents that must
  become available, be assigned and cooperatively route a load.
- Primary sources:
  - **P1** [Original GameCube product page from Nintendo](https://www.nintendo.com/en-gb/Games/Nintendo-GameCube/Pikmin-2-268544.html),
    hardware and design context. Its displayed date is for Europe.
  - **W1** [RealYoshiller first Emergence Cave route](https://www.youtube.com/watch?v=44aIUmyvTxo&t=1003s),
    initial insufficient load, Purple recruitment, mixed carry and
    cave salvage. The final floor is the source for the figures.
  - **W2** [Nintendo GameCube walkthrough](https://www.youtube.com/watch?v=D6nHiyPknPs&t=1809s),
    independent witnessed route through the same final floor.
    Tricks elsewhere in this longplay do not establish rules here.
- Secondary sources:
  - **S1** [North American retail metadata](https://ogdb.eu/index.php?gameid=51517&section=game),
    August 30, 2004 and DL-DOL-GPVE-USA.
  - **S2** [Contemporary GameCube walkthrough](https://www.gamespot.com/articles/pikmin-2-walkthrough/1100-6108652/),
    sublevel, mixed load and new-area outcome, and
    [contemporary field-limit reference](https://gamefaqs.gamespot.com/gamecube/589374-pikmin-2/faqs/32449).
  - **S3** [Spherical Atlas record](https://www.pikminwiki.com/Spherical_Atlas),
    101 strength, 200 Pokos, hemisphere and return consequence.
  - **S4** [Violet Candypop Bud reference](https://www.pikminwiki.com/Violet_Candypop_Bud),
    recruitable output, two first-visit plants and five per bud.
  - **S5** [Cave timing and exits](https://www.pikminwiki.com/Cave#Mechanics),
    surface clock, geyser retention, and abandonment.
- Claim IDs: PK2-001–PK2-006.

## Mechanical decomposition

### Action Genes

- `ACT-008`: move the active captain between the load, plants, pod and exit.
- `ACT-050`: dispatch an existing Pikmin to a conversion plant or the load.
- `ACT-051`: whistle nearby carriers into the squad for reassignment
  when the initial allocation stalls.
- `ACT-341`: activate the reachable geyser and confirm the surface return.
- `ACT-1073`: pluck the grounded Purple sprouts to recruit those units.
- Claim IDs: PK2-002–PK2-004 and PK2-006.

### System Behaviour Genes

- `SYS-045`, `SYS-066`: assigned followers choose the contextual task
  and move along the corridor without individual movement orders.
- `SYS-067`: compare summed attached strength with the object's weight
  and begin cooperative carry at or above the requirement.
- `SYS-068`: the Research Pod receives the delivered Atlas, credits its
  value, removes the load and releases the carriers.
- `SYS-1346`: successful surface return banks the current cave collection
  and its result. The Sphere Chart survives as a successor credential.
- `SYS-2335`: convert the input follower into a planted replacement of
  another type, with no increase in roster headcount.
- Claim IDs: PK2-002–PK2-006.

### Constraint Genes

- `CON-972`: the 100-individual field cap includes sprouts. Strong Purple
  followers each occupy one place just like Reds. A 101-weight object
  cannot be lifted by a legal Red-only field roster.
- Claim IDs: PK2-002–PK2-004.

### Information Genes

- `INF-021`: the load displays required strength above applied strength.
  The values can exceed the number of bodies visible in the floor roster.
- Claim IDs: PK2-002 and PK2-004.

### Objective Genes

- `OBJ-023`: use autonomous carriers to deliver the Spherical Atlas to
  the pod and see its paid result retained after a safe return.
- Claim IDs: PK2-005–PK2-006.

### Time Genes

- `TIM-003`: agents and their carry tasks advance in real time below ground.
- `TIM-058`: the enclosing surface day clock is suspended during
  the nested live expedition. This first return is followed by a
  scripted day closure.
- Claim IDs: PK2-004–PK2-006.

## Reproducible transitions

| Before | Input or event | Observed result | Claims |
| --- | --- | --- | --- |
| The Atlas is on the cave floor | Assign Red Pikmin and read the load display | Required 101, applied 59 in W1. The globe remains on the ground | PK2-002 |
| The initial assignment is insufficient | Recall workers and throw Reds into the two Violet Candypop Buds | The plants produce grounded Purple sprouts for later recruitment | PK2-003 |
| Sprouts and the Atlas are both still on the floor | Pluck the sprouts and throw or lead the stronger workers onto the load | The applied display passes 101. W1 shows 125 on the moving load, then 147 after more assignment | PK2-003–PK2-004 |
| The carriers are moving autonomously | Let the Atlas reach the Research Pod beam | The pod receives the load. The Atlas is valued at 200 and yields the Sphere Chart | PK2-004–PK2-005 |
| The treasure is received, with the party still below ground | Confirm the geyser exit | The surface-return tally includes the 200-Poko Atlas. W1 settles 502 for the cave and 952 overall | PK2-006 |

## Strategic and experiential structure

The headcount limit is a limit on bodies rather than strength.
A player can solve the 101 threshold by changing the mix of the squad,
not by merely adding ordinary followers. Ten Purple Pikmin supply
100 strength, so they still need at least one ordinary point or
another stronger carrier. That arithmetic is an illustrative legal
assignment; the captured run uses more strength. Pod intake changes
the local haul immediately, while the safe exit secures that haul.

## Replay and variation

- Enter Emergence Cave for the first time and reach its final floor
  with Red Pikmin available. The two buds are a first-visit fact.
- Attach Reds first and inspect the two numbers. Switch the
  effective lifting strength through conversion and recruitment.
  Wait for transport around the corner and into the pod.
- Compare the received Atlas line to the exit tally. Surface
  numbers depend on the prior balance and other objects banked.

## Adjacent systems and history

The Atlas is the northern half-globe. The later Geographic Projection
uses a distinct object, cave, chart and destination. No assumption about
other cave layouts or later plants is needed for the observed recovery.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-050, ACT-051, ACT-341, ACT-1073 | Move, assign, recall, activate return and pluck recruits |
| System Behaviour | SYS-045, SYS-066, SYS-067, SYS-068, SYS-1346, SYS-2335 | Autonomous work, weight threshold, intake, retained salvage and conversion |
| Constraint | CON-972 | Field headcount separate from total lifting strength |
| Information | INF-021 | Required and applied strength on the target |
| Objective | OBJ-023 | Deliver and retain the designated treasure |
| Time | TIM-003, TIM-058 | Live expedition while the surface clock is suspended |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `912` (`GAME-0001`–`GAME-0912`).
- Exact genome matches: none.
- Tied near matches: `GAME-0035` — Pikmin 4 (`10 / 24 = 0.416667`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Pikmin 4 (GAME-0035)](pikmin-4.md) | ACT-008, ACT-050, ACT-051, INF-021, OBJ-023, SYS-045, SYS-066, SYS-067, SYS-068, TIM-003 | Both assign and recall followers and check weighted carrying before autonomous delivery. The earlier indexed Pikmin 4 packet is a surface operation with a separate type cap, Oatchi and checkpoint rewinding. The Pikmin 2 cave suspends the surface clock, makes stronger recruits through conversion and requires safe return to keep the received treasure. | Near, `0.416667`. |

## Taxonomy impact

Reuse twelve active genes and admit four. Do not change the later
game's scoped signature.

## Negative results

- `CON-080` couples headcount with an active type-slot allowance.
  Here the critical cap is the number of individuals, while changing
  type changes strength. The required `CON-080` therefore does not
  support `COMB-0035` in this scope.
- `TIM-031` models indoor pauses inside the same farm day. The live
  expedition has its own active timeline and this first safe return
  triggers the day closure instead of restoring ordinary outdoor control.
- `ACT-044` and `TIM-007` would require an authoritative branchable
  rewind, absent from this route.
- The verified return preserves all received treasures in the
  sampled cave. An abort was not executed in either recorded scope;
  the forfeiture boundary is corroborated by the guide.

## Delta summary

The conversion changes what each body contributes, not the number
of bodies. Pod intake and exit settlement are distinct events.

## New facts

- [Observation | Corroborated | High] The Atlas moves only after
  assigned strength reaches 101 (PK2-002–PK2-004).
- [Observation | Corroborated | High] The received Atlas appears in
  the recovered stock with a value of 200 Pokos (PK2-005–PK2-006).

## New genes

- [Observation | Corroborated | High] ACT-1073, SYS-2335, CON-972 and TIM-058.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 651](../../../research/taxonomy-changes/TAXONOMY_CHANGE_651.md).

## New questions

- Which of the appraised chart, treasure record and initial Poko
  balance survive an emergency departure from this exact sublevel?
- How does an equal weighted strength with a different mix of
  Purples and Reds change speed over the same carrying path?

## Next recommended game

- [Hypothesis | Limited | Medium] Heaven's Vault on PlayStation 4.
- Optimisation criterion: trace one inscription to an interpretation.
- Expected information gain: distinguish committing a hypothesis
  from confirmation by later contextual evidence.
- Backlog impact: continue Selection 085 in its approved order.

## Why this game

- [Hypothesis | Limited | Medium] The first Atlas makes the difference
  between a population limit and task capacity physically observable.
