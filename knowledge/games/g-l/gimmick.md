---
game_id: GAME-0999
slug: gimmick
game_title: "Gimmick!"
analysis_status: reviewed
reviewed: 2026-12-11
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1141
  system:
    - SYS-146
    - SYS-2452
  constraint: []
  information: []
  objective: []
  time:
    - TIM-003
---

# Game: Gimmick! — Ride a rebounding star to the upper shelf

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Form a star above Yumetaro on the left step and send it into the
recess. After it rebounds from the floor, land on the moving star
and use its rise to reach the small upper shelf on the right.

## Analysis scope

- Version / ruleset: original Japanese Family Computer cartridge,
  January 31, 1992, `SUN-GMK-6200`. The registry groups this cartridge
  with the Nintendo Entertainment System platform family
  `PLAT-NINTENDO-ENTERTAINMENT-SYSTEM`. The selected recording is attributed
  to the Japanese Famicom ruleset. Its cartridge checksum is unverified.
- Entry: the outside section of Stage 1, above the ordinary downward
  entrance. Yumetaro is by the top of the striped ramp on the left
  of a shallow recess, with the upper shelf visible on the right.
- Primary decision loop: form the star, release it into the recess,
  follow its arc to the floor, move to intercept its upward rebound
  and use the moving contact as support. Depart toward the high shelf.
- Exit: Yumetaro stands on the small upper right shelf. Stop before
  leaving the screen to follow the higher route.
- Included: movement and airborne positioning, B hold and release,
  one star's ballistic fall and floor rebound, support on the same
  moving body, and the final transfer to solid ground.
- Excluded: exact charge, velocity and collision coefficients, full
  stage clear, star combat, enemy behaviour, collecting the flower
  and the ending requirements, PAL timing and reissue features.
- Direct-play status: no local cartridge session. The Japanese manual
  confirms the controls. The full Famicom-attributed recording shows
  the selected bounce, interception and shelf landing.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| GIM-001 | Sunsoft released the original Famicom cartridge in Japan on January 31, 1992. The Japanese product is identified as SUN-GMK-6200. | Confirmed | Corroborated | High | P1, P2 |
| GIM-002 | The original manual assigns jumping to A and star formation to holding B. Releasing B sends the formed star away. | Confirmed | Direct | High | P3 |
| GIM-003 | In the selected first-stage traversal the star leaves the left step, falls into the recess and rebounds from its floor. | Observation | Direct | High | R1 |
| GIM-004 | Yumetaro meets the same star from above and gains elevation during contact. He leaves the moving support and comes to rest on the higher right shelf. | Observation | Corroborated | High | R1, S1 |
| GIM-005 | This shelf leads into the upper branch. The selected ride does not establish the entire treasure route, a minimum jump height or exact collision timing. | Observation | Corroborated | High | R1, R2, S1 |

## Basic data

- Release / origin: developed and published by Sunsoft for the
  original Japanese Family Computer cartridge.
- Mechanical family: `FAM-007`, physics and object manipulation.
  Terrain contact changes a released body's path. That same body
  becomes a moving foothold when the player meets it from above.
- Primary and release sources:
  - **P1** [Nintendo’s Famicom chronology](https://www.nintendo.com/jp/famicom/history/index.html).
    Gives the original title, date, publisher and Yumetaro's ability
    to summon stars and jump.
  - **P2** [NesCartDB’s Japanese cartridge record](https://nescartdb.com/profile/view/2695/gimmick).
    Documents the NTSC Japanese product code and the Sunsoft 5B board.
  - **P3** [Original Japanese instructions, scanned](https://gamemanual.midnightmeattrain.com/entry/Gimick%EF%BC%81).
    The controller spread distinguishes left/right movement, A jump,
    and B hold to form the star with release to launch it. It also
    identifies a separate item-use chord outside this scope.
- Recorded play:
  - **R1** [NintendoComplete, Famicom playthrough](https://www.youtube.com/watch?v=ACUAD8d5pzM&t=103s),
    August 2023. At approximately 1:43.66 the white star is ready above
    Yumetaro at the left step. Around 1:43.94–1:44.04 the star is clearly
    separate and moves down and to the right. At 1:44.14–1:44.17 it
    reaches the bottom and changes to an upward path, ahead of the
    falling character. Around 1:44.20–1:44.26 the character meets
    the rising star from above. At 1:44.29–1:44.42 the actor is already
    rising away while that star remains visible below. By 1:44.86 he
    reaches the small striped shelf on the right wall. The light
    triangular backdrop can obscure the white star. Consecutive
    frames against the fixed backdrop make the rebound traceable.
  - **R2** [Frank Cifaldi, annotated opening longplay](https://www.youtube.com/watch?v=zYcf2yUgblc&t=96s),
    January 2010. Corroborates the layout of the opening upper route
    before 1:48. The recording is used for geometric corroboration,
    with its cartridge revision unassigned.
- Supporting sources:
  - **S1** [Yakuza's Stage 1 route walkthrough](https://gamefaqs.gamespot.com/nes/575288-mr-gimmick/faqs/2955).
    Describes using a charged star to rise from the recess and then
    jumping off it to the shelf before entering the upper route.
    This is a route reference, not proof of regional timing.

## Mechanical decomposition

### Action genes

- `ACT-008`: move and jump Yumetaro to intercept the rising star,
  then move off the temporary support toward the fixed shelf.
- `ACT-1141`: hold B to gather the visible star and release the same
  button to send it away as a separate moving body.

### System behaviour genes

- `SYS-146`: gravity and terrain contact produce a falling arc and
  upward rebound as the released star advances without steering.
- `SYS-2452`: the launched star also carries the actor on
  top contact. The rebound creates a higher point to jump from.

### Constraint genes

No separate constraint gene is admitted. The compatible top contact
and reachable intercept belong to the moving support rule.

### Information genes

No separate information gene is admitted. The visible star and
terrain geometry supply the observed positions, without a path forecast.

### Objective genes

No separate objective gene is admitted. Reaching this shelf is a
local traversal outcome. The wider treasure route remains outside the unit.

### Time genes

- `TIM-003`: the star advances and rebounds while Yumetaro moves.
  The player must intercept it during its brief reachable passage.

## Reproducible transitions

| Before | Action | Observed resolution | What it establishes | Claim |
| --- | --- | --- | --- | --- |
| Yumetaro is at the striped step left of the recess | Hold B to form the star and release B | A separate star moves right and descends into the lower space | The star is produced and released from the actor | GIM-002, GIM-003 |
| The star approaches the bottom ahead of the actor | Follow the falling arc and move to intercept | The same visible star reverses its vertical component at the floor and rises to the right | Solid contact changes the route before boarding | GIM-003 |
| The star is rising below Yumetaro | Approach from above and use its motion as support | Yumetaro changes from descent to ascent while the star continues underneath | A moving projectile can be a foothold | GIM-004 |
| Yumetaro has gained height and the upper shelf is within reach | Jump away toward the right wall | The actor separates from the star and comes to rest on the narrow striped shelf | The moving support enables transfer to fixed terrain | GIM-004, GIM-005 |

## Strategic and experiential structure

- Releasing the star sooner or farther from the recess changes
  where its upward path can be met. The sample verifies one release.
- The player coordinates two bodies at once: their own jump and
  an independently moving star whose floor contact changes its path.
- The raised star gives a moving takeoff point before the final
  landing. The patterned backdrop does not act as the observed foothold.

## Replay and variation

- Find the striped ramp and the right-hand recess in Stage 1 before
  using the ordinary lower passage. Form a star on the left step.
- Release toward the recess, approach the rebound from above and
  transfer from the star to the small shelf on the right.
- The frames demonstrate one successful route. They do not isolate
  the exact A-button press or the shortest contact interval. There is
  no controlled measurement of an ordinary unassisted jump.

## Adjacent systems and history

- The discovered shelf is an entrance to the upper branch rather than
  the hidden flower itself. The rest of the branch is outside this unit.
- The manual also describes the star as an attack. Enemy collisions and
  the differing regional versions were not used to infer this motion rule.

## Normalised genome

| Type | Active gene IDs | Scope |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-1141` | Navigate, form and release the star |
| System behaviour | `SYS-146`, `SYS-2452` | Resolve the ballistic rebound and ride the moving body |
| Constraint | none | Reach and top contact are parameters of support |
| Information | none | Visible actors and ground geometry, no independent forecast |
| Objective | none | Reach one fixed foothold within the ongoing stage |
| Time | `TIM-003` | Match the live star crossing with player movement |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `998` (`GAME-0001`–`GAME-0998`).
- Exact genome matches: none.
- Tied near matches: `GAME-0391` — Uncharted 2: Among Thieves (`2 / 8 = 0.250000`).
- Supported combination subsets: none.
- Scan date: 2026-12-11.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0391` Uncharted 2: Among Thieves | `ACT-008`, `TIM-003` | Both require body movement while a reachable support is changing. Drake escapes an authored falling carriage by navigating handholds. Yumetaro generates the star himself and meets the rebound of that separate ballistic body. | Near, `0.250000`. |

- New genes: `ACT-1141`, `SYS-2452`.
- Classification result: `New gene`.
- Evidence and reasoning: the ballistic rebound already has a
  canonical gene. Formation on the held control and using the
  same rebound as bodily support add distinct rule boundaries.

### Preserved research notes

- New genes: `ACT-1141`, `SYS-2452`.
- Classification result: `New gene`.
- Evidence and reasoning: the ballistic rebound already has a
  canonical gene. Formation on the held control and using the
  same rebound as bodily support add distinct rule boundaries.

## Taxonomy impact

- Registry changes: two Active genes and three reused genes.
- Taxonomy-change record: [Taxonomy Change 735](../../../research/taxonomy-changes/TAXONOMY_CHANGE_735.md).
- Candidate terms: held star formation and self-launched projectile support.

## Negative results

- The played route does not show the exact frame of the jump input
  or prove that every contact with a star grants support.
- The recorded transfer does not complete the stage or acquire
  the later treasure by itself.
- No verified combination is a proper subset of the scoped genome.

## Delta summary

Scope: one charge, floor rebound and supported rise into a
fixed upper shelf in the first Japanese Famicom stage.

## New facts

- [Observation | Corroborated | High] The actor can use the already
  released star as moving support after it rebounds. GIM-002–GIM-004.

## New genes

- [Observation | Corroborated | High] `ACT-1141`, `SYS-2452`.

## New combinations

- [Observation | Direct | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_735`.

## New questions

- Which relative velocities permit reliable contact on a rising star,
  and how does changing the point of release affect that window?

## Next recommended game

The approved catalogue horizon ends at 999 games. A further subject
requires a fresh maintainer selection.
