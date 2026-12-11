---
game_id: GAME-0953
slug: the-movies
game_title: "The Movies"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-036
    - ACT-1110
  system:
    - SYS-045
    - SYS-046
    - SYS-2393
    - SYS-2394
    - SYS-2395
    - SYS-2396
  constraint: []
  information:
    - INF-812
  objective:
    - OBJ-457
  time:
    - TIM-003
---

# Game: The Movies — Cast, shoot and preview the first tutorial film

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Move the first script into casting, assign its principal roles
and check the recruited crew. Let the group rehearse, then
commit the shoot. Watch the finished film privately before
choosing whether to release it.

## Analysis scope

- Version / ruleset: full original North American standard
  Windows retail release, November 8, 2005, published by
  Activision. Structured target `PLAT-WINDOWS-PC`.
  Use one solo 1920 Story Mode tutorial production in the
  base game. This specifies the edition and starting route,
  without claiming an inspected executable revision.
- Entry: the first tutorial-supplied script is available
  at the studio gates. The studio has its casting and
  production facilities, hired talent and a hired crew
  pool. The required sets can be prepared if needed.
- Primary decision loop: inspect the script's requirements.
  Put the project into Begin Casting in the Casting Office.
  Assign its main actor or actors and director to the named
  roles. Check that available extras and crew fill the
  remaining requirements. Wait for rehearsal readiness,
  check required sets and move the same project to Shoot It.
  The cast and crew travel and film automatically.
- Exit: after shooting finishes, the completed project
  is available at the Production Office. Put it into
  Movie Player to verify the private playable film.
  Stop before using Release.
- Included: script routing, manual role assignment, the
  available crew and extra pool, rehearsal and set readiness,
  travel and autonomous scene production, and the finished
  project before release.
- Excluded: building the initial office network, staffing
  the whole studio, authoring a second script, editing
  scenes or sound, publicity, the theatrical release and
  reviews, proceeds, stress and maintenance management
  beyond noting a blocked set, later eras, Mac and the
  Stunts & Effects expansion.
- Direct-play status: no independent Windows session.
  The retail booklet, original developer interview and
  published walkthroughs corroborate the selected route.
  The exact tutorial script title, staff count, named set,
  stage duration and binary revision were not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| TMO-001 | Lionhead's full Windows game reached North American retail under Activision on November 8, 2005. The standard release is distinct from the Premiere Edition and the later expansion. | Confirmed | Direct | High | P1, S1 |
| TMO-002 | The tutorial supplies a script at the studio gates. The script can be put into Begin Casting. Right-click information discloses the required personnel and sets. | Confirmed | Direct | High | P2 |
| TMO-003 | Primary actors and the director can be assigned to the project through corresponding casting slots. From available staff the game can fill crew and extras. Automatic assignment does not hire workers. | Confirmed | Corroborated | High | P2, P3, S2, S3 |
| TMO-004 | Rehearsal precedes shoot readiness. The player moves the rehearsed project explicitly to Shoot It. A missing, damaged or occupied required set is shown in red before the applicable shoot step can proceed. | Confirmed | Corroborated | High | P2, S2, S3 |
| TMO-005 | The committed personnel go to a required set and film autonomously. When shooting ends, the completed film is available at the Production Office. | Confirmed | Corroborated | High | P2, P3, S2, S4 |
| TMO-006 | Dropping the completed project into the Production Office's Movie Player permits viewing before release. Release is a separate operation. | Confirmed | Direct | High | P2 |

## Basic data

- Release / origin: Lionhead Studios and Activision, 2005.
- Platform: standard commercial North American Windows
  edition. The manual is hosted on Steam's public CDN and
  documents the original commercial PC rules.
- Mechanical family: `FAM-017`, ordered dependency
  sequencing. One script's cast, rehearsal and usable set
  are prerequisites for the same film's completed output.
- Primary sources:
  - **P1** [Activision's retail launch announcement](https://investor.activision.com/news-releases/news-release-details/activision-and-lionheadr-studios-moviestm-premieres-retail),
    release date, standard Windows edition and Story Mode.
  - **P2** [Activision's English PC instruction booklet](https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/7900/manuals/manual_english.pdf?t=1447351040#page=7),
    printed pp. 8–13. The visual spreads and extracted
    Quick Start text identify the project icons, role
    slots, Shoot It, set readiness and private Movie Player.
  - **P3** [Lionhead producer Brynley Gibson interview](https://www.shacknews.com/article/39083/the-movies-interview),
    standard script, explicit main casting and automatic
    assignment of extras and technical staff.
- Secondary sources:
  - **S1** [GameFAQs original PC release data](https://gamefaqs.gamespot.com/pc/561567-the-movies/data),
    North American publisher and retail timing.
  - **S2** [GameSpot Windows walkthrough](https://www.gamespot.com/articles/the-movies-walkthrough/1100-6140049/),
    casting and rehearsing, automatic staffing, travel,
    unavailable sets and the completed project icon.
  - **S3** [Fatality4u PC guide](https://gamefaqs.gamespot.com/pc/561567-the-movies/faqs/40327),
    Casting Office section corroborates explicit principals,
    default staff fill and the later Shoot It drop.
  - **S4** [madbird2u PC walkthrough](https://gamefaqs.gamespot.com/pc/561567-the-movies/faqs/41198),
    illustrates cast, crew and set assembly in a separate
    early non-tutorial script. Its scene count and
    completion time are not imported to the tutorial.
- Claim IDs: TMO-001–TMO-006.

## Mechanical decomposition

### Action Genes

- `ACT-036`: select a hired actor or director and drop
  that person into the project's corresponding role slot.
- `ACT-1110`: move the same project icon to casting
  and, after rehearsal, the explicit shoot room. A separate
  addressed room lets a completed project play privately.
- Claim IDs: TMO-002–TMO-004, TMO-006.

### System Behaviour Genes

- `SYS-045`: once sent to film, assigned members walk
  across the lot rather than teleporting to the set.
- `SYS-046`: personnel act out assigned filmmaking
  work without player control of every movement or take.
- `SYS-2393`: automatically fill eligible support
  positions from available hired extras and crew while
  the principal performer and director are explicitly
  cast.
- `SYS-2394`: advance rehearsal once the necessary
  personnel are in place, then expose the project as
  ready for an explicit shooting order.
- `SYS-2395`: required set availability and team
  assembly govern when a committed shoot can run.
  Missing sets, needed repair or another active shoot
  can block the relevant set.
- `SYS-2396`: completed shooting makes the same film
  available at the Production Office, eligible for
  separate viewing and release commands.
- Claim IDs: TMO-003–TMO-006.

### Constraint Genes

- The staffed roles, script-defined set identity and
  availability are parameters of staffing, rehearsal and
  scene admission. No exact worker total is asserted.

### Information Genes

- `INF-812`: the project's information shows which
  categories and counts of personnel are required and
  which sets it needs. A red set entry flags an issue
  without by itself identifying its cause.
- Claim IDs: TMO-002, TMO-004.

### Objective Genes

- `OBJ-457`: turn the first available script into a
  finished film and verify playback before a separate
  release decision.
- Claim IDs: TMO-005, TMO-006.

### Time Genes

- `TIM-003`: rehearsals, travel and film production
  advance while the studio clock runs. Inspection can
  be paused. The later shooting order is independent
  of elapsed rehearsal time.
- Claim IDs: TMO-004, TMO-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The first supplied script has appeared and the offices are ready | Inspect the project's requirements and put the script into Begin Casting | The project enters casting with a retained identity and named assignment slots | TMO-002 |
| The opened project has main roles and recruited personnel are available | Drop the actor and director into the corresponding rooms and verify the crew and extras as required | Main roles record the chosen stars. Available eligible support staff can be assigned automatically | TMO-003 |
| The required roles are staffed and the studio clock runs | Allow rehearsal to finish | The project can be sent to film. Finishing rehearsal alone does not start the shoot | TMO-004 |
| A required set entry is red | Inspect whether the set is missing, damaged or reserved by another production | The set needs attention before its filming step can run. Red is a problem indicator rather than a determinate cause | TMO-004 |
| The project has rehearsed and a usable set is available | Put its icon into Shoot It | Assigned personnel leave casting, travel to the set and assemble | TMO-004, TMO-005 |
| The assigned group is filming on its set | Allow the required scenes to finish on the running simulation | The completed film becomes available at the Production Office | TMO-005 |
| The finished project is waiting at the Production Office | Drop its icon into Movie Player | The finished film plays privately, separate from the Release operation | TMO-006 |

## Strategic and experiential structure

The production dependency chain controls a single project.
A filled cast does not complete its rehearsal, and a
rehearsed project still needs a deliberate filming order.
The order commits people to travelling and filming on a
usable set. Completion leaves a film that can be checked
before the studio spends more effort on selling it.

## Replay and variation

Start the retail game's tutorial and preserve the first
supplied script. Hire candidates and crew outside the
measured boundary. Record its details before and after
casting, and note readiness before using Shoot It.
Watch the assigned people leave the office and start
filming when assembled. When the film can be found at
the Production Office, verify the separate Movie Player
operation. To study bad set state separately, inspect a
required set in red before attempting to shoot. No exact
time, minimum cast or forced reset is inferred here.

## Adjacent systems and history

Custom script authoring controls scenes and characters
before filming. Post Production can edit a completed
film, while Production Office can release it and
expose reviews. Those decisions remain outside the
first playable-film objective.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-036, ACT-1110 | Choose principal staff and move a project to its addressed operation |
| System Behaviour | SYS-045, SYS-046, SYS-2393, SYS-2394, SYS-2395, SYS-2396 | Staff a project, rehearse, assemble at eligible sets, film and expose the finished output |
| Constraint | None | Staffing counts and set availability belong to their stage rules |
| Information | INF-812 | Disclose staffing and set requirements and flag blocked sets |
| Objective | OBJ-457 | Produce and preview one unreleased film |
| Time | TIM-003 | Rehearse and shoot on the live studio clock |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `952` (`GAME-0001`–`GAME-0952`).
- Exact genome matches: none.
- Tied near matches: `GAME-0025` — Lemmings (`4 / 18 = 0.222222`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Lemmings (GAME-0025)](../g-l/lemmings.md) | ACT-036, SYS-045, SYS-046, TIM-003 | Both assign roles to people who then move and act on a running clock. In Lemmings the skills change a hazard route and rescue the required proportion of walkers. The Movies fills a project's staff, rehearses, then explicitly sends that group to film on usable sets and produces a private playable output. | Near, `0.222222`. |

## Taxonomy impact

- Add `ACT-1110`, `SYS-2393`–`SYS-2396`, `INF-812` and
  `OBJ-457`. Reuse four existing genes. See
  [Taxonomy Change 689](../../../research/taxonomy-changes/TAXONOMY_CHANGE_689.md).

## Negative results

- `ACT-316` queues a new structure or unit. The object
  here persists as one identified project across
  casting, shooting, and viewing.
- `CON-185` describes bounded reassignment of a finite
  worker population. This record distinguishes the game's
  default use of available support staff from manual
  principal casting without claiming all concurrency rules.
- `SYS-2128` exposes a finished timer batch for a separate
  collection action. This project becomes available in
  the Production Office on completed scene work.
- `OBJ-054` requires launching a terminal project.
  The successful private preview here is deliberately
  before release.
- No combination is a proper subset of the signature.

## Delta summary

Move one script through casting and rehearsal. Commit
the shoot separately, let assigned people carry it out,
and use the preserved project to view the finished film.

## New facts

- [Confirmed | Corroborated | High] Main cast choices
  coexist with default support staffing, rehearsal and
  a separate shoot order (TMO-003, TMO-004).
- [Confirmed | Direct | High] The finished film can
  play before the separate release operation (TMO-006).

## New genes

- [Observation | Corroborated | High] Isolated project
  routing, support staffing, rehearsal readiness, set
  admission, completed film handoff, project information
  and the preview boundary.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_689`
  records seven new boundaries and four reuses.

## New questions

- Which exact shortfall in extras still permits rehearsal
  in the original tutorial?
- What happens to the shot work if a set becomes
  unavailable after the team begins filming?
