---
game_id: GAME-0983
slug: espn-nfl-2k5
game_title: ESPN NFL 2K5
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-1125
    - ACT-1126
  system:
    - SYS-2431
    - SYS-2432
  constraint: []
  information:
    - INF-116
    - INF-178
    - INF-824
  objective: []
  time:
    - TIM-003
---

# Game: ESPN NFL 2K5 — Set and convert one post-touchdown kick

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Formation selection puts a holder and a kicker behind the line. The player
prepares the kick before the snap. A successful kick adds one point and
hands off to a new play call at a separate kickoff spot.

## Analysis scope

- Version / ruleset: the July 2004 North American commercial Xbox release
  (`PLAT-XBOX`), using the ordinary televised view and the documented Xbox
  special-teams settings. R1 shows the original Xbox-family controls and
  team state. Exact disc revision, hardware and settings are unverified.
- Entry: control Oakland in a game against Denver. After Oakland's first
  touchdown in R1, the play-call header shows Oakland 6, Denver 0, 0:50 in
  the first quarter, `PAT` (point after touchdown) and `DEN 2`. Select the
  `Field Goal` formation and the ordinary `Field Goal` call among its plays.
- Primary decision loop: inspect the posts, aiming arrow and wind indicator.
  Set a bearing with the directional input if needed. Start the meter and
  set the power before the snap, then follow the automatic snap, hold
  and kick. Read the one-point credit and the next kickoff spot.
- Exit: the next play-call screen confirms the kick is good, Oakland
  leads 7–0 and the kickoff is set at `OAK 30`. Stop before choosing or
  executing that kickoff.
- Included: formation and play selection, the pre-snap aiming and power
  choices, running play clock, held-ball placement and kicker execution,
  successful conversion credit and the separate kickoff handoff.
- Excluded: the touchdown that supplied the try, alternative fake and
  two-point plays, failed or blocked tries, other drive rules, later
  kickoff execution, audible variants, season management, roster editing,
  Crib rewards and other editions.
- Direct-play status: no independent Xbox session. The published Xbox
  control guide corroborates the captured power and snap sequence. The
  capture shows the aim indicator and live meter. Directional-stick
  input or a change in bearing during this try is unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| NFL-001 | Visual Concepts' finished ESPN NFL 2K5 shipped for the original Xbox in North America in July 2004. | Confirmed | Corroborated | High | P1, S1 |
| NFL-002 | At DEN 2, the PAT header and formation diagram precede the three distinct calls in the Field Goal group. The ordinary kick is selected; the field loads the line, holder and kicker. | Confirmed | Direct | High | R1 |
| NFL-003 | The stationary kick can be aimed, starts a moving power meter with A, and sets power and commits the kick with the next A. The aim, wind and meter are distinct cues. In R1 the play clock continues while the try is being prepared. | Confirmed | Corroborated | High | P2, R1, S2 |
| NFL-004 | The chosen ordinary kick executes through a snap, the holder's ground placement and the kicker's approach. The ball crosses above the crossbar between the uprights. | Confirmed | Direct | High | R1 |
| NFL-005 | The successful try adds one point to Oakland. LAST PLAY credits Janikowski's successful extra point; the next call is Kickoff at OAK 30. | Confirmed | Direct | High | R1 |

## Basic data

- Release / origin: Visual Concepts, with Sega and Take-Two's Global Star
  label handling the commercial issue.
- Mechanical family: `FAM-010`, real-time system pressure. A separate play
  clock runs during the dead-ball setup, and the kick power changes
  while the player decides when to commit.
- Primary sources:
  - **P1** [Take-Two manufacturing announcement](https://ir.take2games.com/static-files/33dc6f5c-12a2-4252-a6fc-d0c5ec066402),
    July 15, 2004, announcing retail availability the weekend of July 23.
  - **P2** [Xbox in-game guide mirror](https://www.scribd.com/document/462282764/Eguide-for-ESPN-NFL-2K5-pdf),
    printed page 16, Special Teams: Kicking Team. Direction selects aim.
    Two brief A inputs initiate the meter and commit the chosen power.
- Recorded play:
  - **R1** [igcompany, Xbox gameplay](https://www.youtube.com/watch?v=XOWqpgz_z0Y&t=249s),
    4:09–4:12 play call, 4:16–4:19 pre-snap arrow and power meter,
    4:19–4:23 snap through score, and 4:25 subsequent kickoff header.
- Secondary checks:
  - **S1** [GameSpot July 20 shipping report](https://www.gamespot.com/articles/espn-nfl-2k5-ships/1100-6103045/),
    confirming the Xbox issue was shipping to retailers.
  - **S2** [Xbox control reference by JPaterson000](https://www.supercheats.com/xbox/walkthroughs/espnnfl2005-walkthrough01.txt),
    Kicking Team section, corroborating the aiming input and second press
    to commit power.

## Mechanical decomposition

### Action genes

- `ACT-1125`: commit the ordinary call within an offered formation. The
  neighbouring feint plays share this menu and are not the selected call.
- `ACT-1126`: aim the place kick, start its power meter, and stop it with
  the input that commits the kick. Aim is a separate setting. The power
  stop is also the kick command, with no separate return pass to time.

### System behaviour genes

- `SYS-2431`: when the place kick is committed, the snap transfers the
  ball to the holder, the holder places it, and the kicker strikes it.
  The operator does not have to manually take over each participant.
- `SYS-2432`: successful conversion of this try adds one point, records
  a good kick and opens the kickoff for the scoring side at the rule's
  restart spot. It does not replay the preceding touchdown.

### Information genes

- `INF-116`: opposing totals, own attempt and phase, first-quarter clock,
  and the active play clock are visible. The next header distinguishes
  the kickoff phase from the extra-point attempt.
- `INF-178`: the field view shows the two fronts, holder, kicker's
  control ring, ball and posts. These provide spatial context before
  the kick and during its resolution.
- `INF-824`: a projected aiming arrow, wind direction and strength,
  and pending power are displayed separately. The numbers and arrows
  are evidence about setup, not a guarantee of the outcome.

### Time genes

- `TIM-003`: preparation occurs while the play clock counts down, and
  the power progresses between the first press and the commit. The
  match clock stays at 0:50 during this try in R1.

## Reproducible transitions

| Before | Move or event | After | Evidence |
| --- | --- | --- | --- |
| Extra point available at DEN 2, Oakland 6 | Select Field Goal formation and the ordinary Field Goal card | Kick formation with holder and kicker behind the front | NFL-002 |
| Players aligned and the ball is stationary | Use the aiming input as needed and start the kick meter | Aim remains visible while the power indicator advances, before the snap | NFL-003 |
| The meter is in motion | Commit the currently indicated power | Snap, ground placement by the holder and strike execute in sequence | NFL-003–NFL-004 |
| Ball travelling toward the uprights | Successful passage above the crossbar and inside both uprights | Oakland gains one point; the next play call confirms the extra point and displays Kickoff at OAK 30 | NFL-004–NFL-005 |

## Strategic and experiential structure

The chosen formation sets roles before the ball is live. Aim and time
the power independently while play-clock time is still available. The
planned bearing does not disclose whether the resulting kick will score.
The next call resolves at a known restart spot after the result is set.

## Replay and variation

In an ordinary Xbox game, score a touchdown and enter the PAT state.
For the equivalent observed context, use Oakland against Denver and read
the opponent's two-yard spot before choosing the ordinary kick. Use the
left stick or D-pad if the kick direction needs correction. Press A once
to begin power, then press A again to stop it and commit before the play
clock expires. Follow the snap, hold and kick. Compare the new team total,
the LAST PLAY result and the new field spot with their pre-kick values.

The first A press starts the meter without immediately snapping the
ball. A successful PAT from the opponent's two does not move the ball
downfield as an ordinary gain. The next play uses the scoring team's
own kickoff placement. The scenario does not require reproducing the
sample's wind, game-clock value or preceding pass.

## Adjacent systems and history

The same play-call group offers different actions, including fake calls.
A kickoff also has a kicking meter but begins from a separate field
state. Neither execution is part of the scoped try. The quarter clock,
play clock and power meter operate at different levels.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-1125, ACT-1126 | Commit formation and call; aim and commit power |
| System Behaviour | SYS-2431, SYS-2432 | Execute snap, hold and kick; settle score and kickoff |
| Information | INF-116, INF-178, INF-824 | Match and field state; aim, wind and power |
| Time | TIM-003 | React under the live clock and advancing meter |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `982` (`GAME-0001`–`GAME-0982`).
- Exact genome matches: none.
- Tied near matches: `GAME-0564` — Windjammers (`3 / 23 = 0.130435`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Windjammers (GAME-0564)](../s-z/windjammers.md) | INF-116, INF-178, TIM-003 | Both give current match information, court or field context and time-sensitive input. Windjammers accepts live throws during a returning exchange and credits target zones. NFL 2K5 commits a positioned special-teams kick before the snap and settles one point and a new restart spot. | Near, `0.130435`. |

## Taxonomy impact

- Add five locally isolated genes and reuse three prior ones. See
  [Taxonomy Change 719](../../../research/taxonomy-changes/TAXONOMY_CHANGE_719.md).

## Negative results

- The leading six points precede the kick. Its success accounts for the
  seventh point only.
- A moving meter does not by itself release the kick. The documented
  second press commits its power and starts execution.
- A long preceding touchdown pass is not a yardage award on the PAT.
  The next recorded spot belongs to the kickoff from the other half.

## Delta summary

Separates a formation-level play call, live pre-snap power choice and
automatic snap–hold–strike execution. A qualifying result changes score
and initializes a restart at a different spot.

## New facts

- [Confirmed | Direct | High] The scoped attempt starts at DEN 2 and
  settles at a kickoff from OAK 30 following the credited extra point
  (NFL-002, NFL-005).
- [Confirmed | Corroborated | High] Two presses handle live power
  preparation and commitment. A separate timing press for strike
  accuracy is not required in this scope (NFL-003).

## New genes

- [Observation | Corroborated | High] `ACT-1125`, `ACT-1126`,
  `SYS-2431`, `SYS-2432` and `INF-824`, with boundaries and
  alternatives recorded in Taxonomy Change 719.

## New combinations

- None.

## Taxonomy changes

- [Taxonomy Change 719](../../../research/taxonomy-changes/TAXONOMY_CHANGE_719.md)

## Negative results added

- Do not attribute the PAT point to the previous touchdown.
- Do not infer an unrelated timing-accuracy stop from the meter.
- Do not classify the touchdown pass, fake or following kickoff as part
  of the admitted PAT signature.

## Next recommendation

- Candidate: `GAME-0984`, *Mars First Logistics*.
- Expected information gain: separate rover tool construction from
  positioning, actuation and delivery credit for one early contract.

## New questions

- Which failed-try branches share this exact handoff?
- Which two-point calls use a different snap-to-decision boundary?
