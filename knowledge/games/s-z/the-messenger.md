---
game_id: GAME-0755
slug: the-messenger
game_title: "The Messenger"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-295
  system:
    - SYS-036
    - SYS-2069
  constraint:
    - CON-767
    - CON-854
  information:
    - INF-192
  objective: []
  time:
    - TIM-003
---

# Game: The Messenger — chain two Cloudsteps in Ninja Village

Use the [canonical vocabulary and genome rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Ninja Village, its two lanterns and the heights of the terraces are
parameters of this authored training route.

## Analysis scope

- Version / ruleset: the English commercial Xbox One base game released
  in 2020, single player, opening Ninja Village. The launch-week Xbox One
  witness uses French text. The independent English guide corroborates
  the sequence on a different platform. No exact binary or control
  remapping is claimed.
- Structured analysis target: `PLAT-XBOX-ONE`; see
  [platform metadata](../../platforms/games.json).
- Entry: the player controls the ninja on the wide near terrace,
  past the one-lantern demonstration. The first two-lantern crossing
  and the smaller right terrace lie ahead.
- Primary decision loop: steer off the terrace, align an aerial slash
  with the first lantern and request a fresh jump while airborne.
  Repeat at the second lantern, then aim for the far grass-topped
  terrace. Read the next target before using the available jump.
- Positive terminal: the ninja lands with support on the smaller
  right terrace as the village route continues. End before jumping
  off that terrace into the following three-lantern crossing.
- Recoverable negative state: if the trajectory goes below the
  lanterns or the right terrace edge, the lower grass floor can
  take the landing. A slash in empty air does not grant another jump.
  There is no observed loss of life or visible failure screen on
  the scoped crossing.
- Included: local steering and jump, the character-owned sword slash,
  spatial contact, live aerial descent and landing on support,
  lantern-triggered jump renewal and bounded side-view lookahead.
- Excluded: the previous single-lantern lesson as a route,
  later practice sections and village scenes, enemies as jump
  sources, the projectile upgrade, the later time-period system,
  shops, challenge rooms, Picnic Panic, exact button timing,
  air-input buffering and code-level collision constants.
- Direct-play status: no personal execution of the Xbox One game.
  Xbox lists the commercial edition; the designer explains the
  rule, and attributed Xbox One and English PC footage show the opening
  passage. Frames were reviewed silently in the background.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MES-001 | The 2020 commercial base SKU is for Xbox One. The scoped crossing starts after the single-lantern demonstration. | Confirmed | Corroborated | High | P1, P2; W1 2:48–2:59; W2 0:35–0:37 |
| MES-002 | A successful eligible sword hit while airborne restores the ability to request another jump without first reaching support. The player still supplies the jump input. | Confirmed | Corroborated | High | P3; W1 2:59–3:02; W2 0:37–0:40 |
| MES-003 | A jump can be followed by an aerial slash at each of the two lanterns in order. Each hit can furnish the following jump, and landing on the far terrace ends the observed passage. | Observation | Corroborated | High | W1 2:59–3:02.5; W2 0:37–0:40.5 |
| MES-004 | Support is at the terrace or grass floor, not the lantern head. A slash without eligible contact is insufficient to renew a jump. The visible course has a lower floor rather than a bottomless gap. | Confirmed | Corroborated | High | P3; W1 2:59–3:02.5; W2 0:37–0:40.5 |
| MES-005 | The moving side view exposes the controlled body, adjacent lanterns and portions of the surfaces ahead while play continues. | Observation | Corroborated | High | W1 2:58–3:03; W2 0:36–0:41 |
| MES-006 | The designer documents enemies as additional Cloudstep targets and projectile contact after an upgrade elsewhere. Neither extends the first two-lantern crossing. | Confirmed | Direct | High | P3; W1 2:59–3:02.5 |

## Basic data

- Developer: Sabotage Studio. Xbox One publisher: Devolver Digital.
- Xbox One base SKU: `9P5C81K094KW`. Xbox Store release date: 25 June 2020.
- Mode: single player, opening Ninja Village, before Autumn Hills.
- Evidence checked: 27 November 2026.

### Sources and limits

- P1. [Xbox Store commercial product](https://www.xbox.com/en-US/games/store/The-Messenger/9P5C81K094KW).
  Platform, commercial SKU, developer, publisher and store release date.
- P2. [Xbox Wire launch notice](https://news.xbox.com/en-us/2020/06/24/the-messenger-is-now-available-for-xbox-one-and-include-with-xbox-game-pas/).
  Contemporary announcement dated 24 June. The product page separately
  identifies the Xbox Store release date.
- P3. [Thierry Boulanger's first-person design account](https://www.gamedeveloper.com/design/game-design-deep-dive-re-imagining-the-double-jump-in-i-the-messenger-i-).
  Sabotage's director describes an airborne recharge on successful
  attack, with lanterns, enemies and later projectile eligibility.
  The article establishes the command rule. It does not identify the
  Xbox revision or imply all design prototypes are shipped behaviour.
- W1. [Xbox Live FR launch-week Xbox One gameplay](https://www.youtube.com/watch?v=qI0KpY3VCck&t=168s).
  French UI, posted 27 June 2020. Dialogue before the first ledge
  identifies the three inputs, followed by the first demonstration.
  Time-marked frames verify the second crossing and landing.
- W2. [The Triple S League, English Ninja Village guide](https://www.youtube.com/watch?v=TuCpEwjjPxE&t=36s).
  Attributed English PC-associated guide, recorded before the Xbox
  launch. Use as independent sequence and terminology evidence, not
  as evidence of running the English Xbox edition.

## Mechanical decomposition

### Actions

- `ACT-008`: steer and jump the same controlled body through the
  terrace geometry. The approach to the first lantern determines
  which portion of the remaining course is reachable. MES-003.
- `ACT-295`: enter the ordinary airborne character slash. The
  action can be started without guaranteed contact, and it neither
  selects a lantern in a menu nor automatically jumps. MES-002.

### System behaviour

- `SYS-036`: the body rises, descends and meets blocking or supporting
  terrain between commands. A later jump changes its vertical
  trajectory again while horizontal travel continues. MES-003–MES-004.
- `SYS-2069`: success on an eligible aerial hit renews the
  separate air jump. A later jump spends the opportunity by
  launching again. Another successful attack can repeat the
  sequence before any supported landing. MES-002–MES-003.

### Constraints and information

- `CON-767`: the lantern must overlap the effective slash reach.
  Visibility alone does not make a successful hit. MES-002–MES-004.
- `CON-854`: the local jumps finish on a compatible supported
  surface. The lantern heads grant the opportunity through
  contact with the slash, while the terrace and lower floor can
  support the body. MES-003–MES-004.
- `INF-192`: a tracking side view shows imminent terrace edges, gaps
  and lantern geometry without disclosing all village screens. MES-005.

### Objectives and time

- The landing is the bounded analysis endpoint. This ledge has no
  discrete score award, inventory requirement, gate settlement or
  stage-clear notification that merits an additional objective gene.
- `TIM-003`: approach and attack during live travel and descent,
  before the body falls below the contact or landing window. MES-003.

## Reproducible transitions

| From | Player action | Observed successor | Evidence |
| --- | --- | --- | --- |
| Near terrace after the first lesson | Move right and take off toward the first lantern | Airborne approach to the lantern head above the cut | W1 2:59.25–3:00; W2 0:37–0:37.5 |
| Airborne next to the first lantern | Slash while it intersects reach, then jump | Strike effect near the first pole and renewed upward travel into the gap | W1 3:00–3:00.75; W2 0:37.5–0:38.5 |
| Still airborne, approaching the farther pole | Slash within range and request the next jump | Another turn upwards without contact with grass or a rooftop | W1 3:01–3:01.75; W2 0:38.5–0:39.5 |
| Above the far lip | Steer right and descend onto it | Supported on the narrow far terrace, next passage visible | W1 3:02–3:02.5; W2 0:39.5–0:40.5 |
| Aerial path out of reach | Swing without matching an eligible target | No new Cloudstep from that swing. Descend toward an available surface | P3 rule; lower support visible in W1 3:00–3:02 |

## Strategic and experiential structure

The two lanterns are opportunities to renew height. Their placement makes
the current trajectory useful when it approaches a reachable hit and
the next jump starts early enough to reach the next pole or landing.
Spending a jump changes where the following slash can connect. The
crossing teaches two deliberate inputs with different effects: hit for
renewal, then use that renewal to change the route.

## Replay and variation

Two recordings show the same fixtures in the same local order. They
do not measure the input buffer, hitbox size or time spent with a jump
available. Going down to the lower floor changes the starting height
of a retry. No random lantern placement or upward boost from merely
touching a pole is supported.

## Adjacent systems and history

The Xbox port shipped after the original 2018 release. The creator
describes extending the base rule to enemies and, later, projectiles
with an upgrade. The opening crossing can be analysed with only
lanterns, ordinary steering, jump and slash.

## Normalised genome

- Action: ACT-008, ACT-295.
- System Behaviour: SYS-036, SYS-2069.
- Constraint: CON-767, CON-854.
- Information: INF-192.
- Objective: none within the scoped passage.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `754` (`GAME-0001`–`GAME-0754`).
- Exact genome matches: none.
- Tied near matches: `GAME-0746` — Bonk's Adventure (`5 / 12 = 0.416667`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Bonk's Adventure (GAME-0746)](../a-f/bonks-adventure.md) | ACT-008, ACT-295, INF-192, SYS-036, TIM-003 | Both steer a continuously moving avatar and use an airborne character attack in a scrolling route. Bonk can repeat an airborne rotation to extend its movement and resolve a head-first contact. The Messenger's next jump depends on landing the slash and must be commanded separately. | Near, `0.416667`. |

## Taxonomy impact

Reuse seven definitions and admit one system rule. In Bonk's Adventure,
re-entering the airborne attack state itself extends airtime
(`SYS-2055` is not inferred). In The Messenger, an eligible strike
makes a separate jump action available. See
[TAXONOMY_CHANGE_498](../../../research/taxonomy-changes/TAXONOMY_CHANGE_498.md).

## Negative results

- A slash input in empty air does not renew the jump.
- A successful hit is not an automatic bounce and does not turn a
  lantern head into ground. No support-based double-jump reset is
  admitted.
- The lower floor prevents interpreting a short trajectory on this
  crossing as a necessarily lethal fall.
- No bonus item, kept score, enemy defeat or next-stage gate is
  required to settle this crossing.
- An English guide and French Xbox frames do not establish exact
  parity across Xbox builds or prove exact controller timing.

## Delta summary

Add the complete scoped two-lantern route, separating body control,
slash input, hit eligibility, renewed jump and landing.

## New facts

- Two airborne lantern hits can feed two separate jump inputs
  before either supported surface is contacted.
- The lower grass floor offers support below the direct route.
  A short approach does not inherently end the attempt.

## New genes

SYS-2069.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

One system behaviour. See
[TAXONOMY_CHANGE_498](../../../research/taxonomy-changes/TAXONOMY_CHANGE_498.md).

## Next recommended game

Close Selection 066 with Flashback, commercial Mega Drive release, 1993.

## Why this game

The result of a timed attack is a fresh movement option, which changes
which next target or platform the player can approach.

## Review status

Reviewed 2026-11-27. The designer's rule and the two observed
crossings agree. Exact Xbox build, hit geometry and command timing
remain outside the reviewed evidence.
