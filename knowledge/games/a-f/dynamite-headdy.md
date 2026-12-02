---
game_id: GAME-0783
slug: dynamite-headdy
game_title: Dynamite Headdy
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-969
  system:
    - SYS-036
    - SYS-2118
  constraint:
    - CON-746
  information:
    - INF-192
  objective:
    - OBJ-026
  time:
    - TIM-003
---

# Game: Dynamite Headdy — the low route in Toys N the Hood

The [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary)
separates aim, live selection, body clearance and arrival. HeadCase,
Pin Head and the stonework are implementation parameters.

## Analysis scope

- Version / ruleset: commercial North American English Sega Genesis
  cartridge, 1994, default controls, ordinary one-player campaign.
  Retail booklet evidence for shared controls is paired with two
  records of the western scene. Exact cartridge print and console
  provenance of the human trace are unverified. The other trace is
  an explicitly tool-assisted Genesis recording.
- Structured analysis target: `PLAT-SEGA-GENESIS`, scene 2–2,
  Toys N the Hood, from the HeadCase fork after the green machine
  sequence to reaching the outdoor slope through the low maze.
  Other releases remain unaudited.
- Primary decision loop: look for the low passage and watch HeadCase
  cycle its options. Aim and throw Headdy's head when the helper is
  showing Pin Head. Use the resulting small body to walk under the
  low right-hand ceiling, jump up the internal shaft and follow the
  maze to the outdoor slope.
- Entry and exit: start with normally sized Headdy able to approach
  the HeadCase fork after the preceding machine encounter. End upon
  stepping onto the outdoor slope reached by the lower maze, before
  transitioning into the next fight. The upper route corroborates
  the fork but is outside the tested route.
- Included: left and right movement, jumping and landing, a
  directional head strike, HeadCase changing its displayed option
  over time, acquisition by hitting the matching display, physical
  fit and locally visible route geometry.
- Excluded: the preceding fight and destructible helpers, the
  Spike Head upper path and Snake Eyes, the next scene's boss,
  secret points, health accounting and all other heads' effects.
  The exact selection period, hit timing, size ratio and trigger
  for returning to normal size are unmeasured. The manual's general
  cancellation advice is not attributed specifically to Pin Head.
- Direct-play status: no native or emulated execution by the
  researcher. The original instruction booklet, a route written
  by a player, and frames from independent human and tool-assisted
  runs were reviewed. Frames were extracted silently in the
  background. No button log, game code or collision dimensions
  were independently measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| DH-001 | D-Pad directs ordinary movement and head aim. The default B button throws the head and C jumps. The throw is a reusable action and the avatar continues after the head returns. | Observation | Corroborated | High | P1 pp. 4–7; W1 3:47–3:51 |
| DH-002 | HeadCase shows interchangeable options in live play. A strike when the desired head is shown selects that head; walking beside the helper alone leaves the original body in place. | Observation | Corroborated | High | P1 p. 9; W1 3:47–3:50; W2 3:23–3:26 |
| DH-003 | Pin Head reduces Headdy's whole visible body. The small body goes through the low right route beneath the fixed masonry. The separate upper route uses a different head. | Observation | Corroborated | High | P1 pp. 10–11; W1 3:49–3:53; W2 3:25–3:27; R1; R2 |
| DH-004 | Walk in under the right-hand ceiling, then jump through a narrow internal shaft. The scrolling view reveals only the current bend, shaft and next stretch of masonry. | Observation | Corroborated | High | W1 3:51–3:56; W2 3:25–3:29; R1; R2 |
| DH-005 | Leaving the lower maze reaches the outdoor descending ledge and reconnects the ordinary onward route before the next scene. Clearing the upper-path mini-boss is not necessary on this route. | Observation | Corroborated | High | W1 4:08–4:17; W2 3:40–3:46; R1 |

## Basic data

- Release / origin: Treasure's 1994 commercial game for Sega.
  The publisher's anniversary uses the original Japanese Mega Drive
  debut. It does not determine the exact North American day of release.
- Platform or physical form: English North American Sega Genesis
  cartridge. The original booklet identifies the platform and the
  modern Sega preservation is a document source, not the analyzed
  executable.
- Mechanical family: `FAM-007`, physics and object manipulation.
  Fit changes with the avatar's scale despite the unchanged masonry.
- Sources accessed on 2026-12-01:
  - **P1:** [Sega's preserved original Genesis instruction booklet](https://manuals.sega.com/genesismini/pdf/DYNAMITE_HEADDY.pdf),
    control and attack pages 4–7, HeadCase page 9, Pin Head pages
    10–11. Gives the mechanism, not the scene's precise geometry.
  - **P2:** [Sega's release anniversary](https://social.sega.com/articles/treasure-gem-dynamite-headdy-first-launched-on-the-mega-drive/),
    identifies Treasure, the year and Japanese debut.
  - **W1:** [Tyler Larsen's complete recorded run](https://speeddemosarchive.com/demo.pl?DynamiteHeaddy_4117=).
    The reviewed human trace first passes the helper at normal
    size, then shows the strike, small body and route. Recording
    hardware, cartridge revision and command timing are not verified.
  - **W2:** [Independent tool-assisted recording, publication 3599](https://tasvideos.org/3599M),
    [playback](https://www.youtube.com/watch?v=_1WELvHk88Q&t=204s),
    BizHawk 2.2 with a western Genesis cartridge image according to
    the submission. Confirms the order of events on the same route,
    not human timing or hardware parity.
  - **R1:** [Larsen's route notes](https://speeddemosarchive.com/DynamiteHeaddy.html),
    scene 2–2 covers the Pin Head lower maze and Spike Head fork.
    Same player as W1, so it is not a second independent run.
  - **R2:** [MintyFreshDeath's route account](https://gamefaqs.gamespot.com/genesis/586154-dynamite-headdy/faqs/12406),
    scene 2–2, names the small form Mini-Head and describes the
    rightward mini-maze. Use Sega's Pin Head label for the same role.

## Mechanical decomposition

### Action Genes

- `ACT-008`: steer the persistent puppet along platforms and jump
  into an internal shaft. Switching heads leaves the route directly
  controlled. DH-001, DH-004.
- `ACT-969`: aim and throw the avatar's own returning body part
  while the avatar remains a separate body. The throw can strike
  a fixture such as HeadCase. It does not require manual recall.
  DH-001, DH-002.

### System Behaviour Genes

- `SYS-036`: the small body jumps, falls and lands against local
  support while traversal continues in real time. The positional
  sequence is visible, the numerical physics are unmeasured. DH-004.
- `SYS-2118`: each displayed candidate is temporarily available
  from the same fixture. An eligible strike grants the currently
  displayed capability. Pin Head changes the body carried into
  the maze. Contact, waiting alone and selecting a menu item do
  not reproduce the recorded transition. DH-002, DH-003.

### Constraint Genes

- `CON-746`: the body must fit under the passage ceiling. Pin Head
  changes avatar clearance and leaves the corridor itself fixed.
  Sources identify the fit and both traces show success. A deliberate
  normal-size collision test was not observed. DH-003, DH-004.

### Information Genes

- `INF-192`: the scrolling view shows the branching sign, low
  entrance, shaft and nearby platforms as Headdy advances. It does
  not reveal the whole maze. DH-004.

### Objective Genes

- `OBJ-026`: reach the outdoor ledge by making the low inner route
  traversable and then walking and jumping through it. Getting the
  head only changes access. The task settles at the location rather
  than at a score threshold or a kill count. DH-003–DH-005.

### Time Genes

- `TIM-003`: the active head option changes during ordinary,
  unpaused character control. Aim and land the strike during the
  desired offer. Jumps and landings continue on the same live
  schedule. DH-002–DH-004.

## Reproducible transitions

| Before | Input or event | Result in scope | Claim |
| --- | --- | --- | --- |
| Normal Headdy approaches the fork | Move near the helper without striking | The carousel continues and the body remains normal size | DH-002 |
| HeadCase shows Pin Head | Aim and throw at the helper while the desired option is available | The strike grants Pin Head and the avatar becomes visibly smaller | DH-001–DH-003 |
| Small body beside the right-hand gap | Hold right | Walk under the low ceiling along the existing passage | DH-003, DH-004 |
| Small body reaches the foot of the shaft | Jump and steer onto the next support | Ascend into the maze and expose the next enclosed bend | DH-004 |
| Inside the lower maze | Traverse to the right-side opening | Reach daylight and the outdoor ledge before the scene transition | DH-005 |

## Strategic and experiential structure

Read the fork before taking a head. The low chamber tests size as
well as aim: acquiring the small form creates access but does not
move the puppet through the maze. The upper fork supplies context
for selecting the correct offer. Legal route choices for the entire
stage are broader than the lower route selected here. Neither trace
requires a clearance measurement, a prescribed speed or a score target.

## Replay and variation

Both records approach, strike and traverse in slightly different
ways but reach the same lower passage and exit. The tool-assisted
record confirms the state order independently and supplies no
generalizable action window. Cycle period, repeated strikes on an
already small body and the loss or cancellation of Pin Head require
a separate reproduction.

## Adjacent systems and history

LocoRoco changes a living aggregate's clearance by dividing and
reuniting it. Headdy keeps one body and changes its dimensions by
striking a switchable helper. The scope does not transfer the
aggregation rules or the upgrade ladders of other games. The
publisher's later reissues supply preserved product documentation.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-969` | movement, jumping, separate head and throw direction |
| System Behaviour | `SYS-036`, `SYS-2118` | live support, timed options and strike sampling |
| Constraint | `CON-746` | small body and fixed overhead clearance |
| Information | `INF-192` | side view and local route geometry |
| Objective | `OBJ-026` | conditional connection and arrival at the outdoor ledge |
| Time | `TIM-003` | live cycling, impact window and unpaused traversal |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `782` (`GAME-0001`–`GAME-0782`).
- Exact genome matches: none.
- Tied near matches: `GAME-0692` — Klonoa 2: Lunatea's Veil (`5 / 12 = 0.416667`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0692` — Klonoa 2: Lunatea's Veil | Direct movement, continuous body dynamics, side-view lookahead, arrival through a newly usable route and live input | Klonoa catches and spends an enemy as a jump resource. Headdy strikes a cycling helper to change his own clearance beneath fixed masonry. | Near, `5 / 12 = 0.416667` |

### Preserved research notes

- New genes: ACT-969, SYS-2118.

## Taxonomy impact

- Six active definitions are reused. Two are added to distinguish
  how the player strikes the helper from when the helper grants the
  chosen capability.

## Negative results

The lower route supplies no evidence for defeating the other route's
mini-boss, inferring a level-wide exact timing rule, or collecting a
head by walking beside its helper. The exact return-to-size trigger
is outside the admitted evidence.

## Delta summary

## New facts

- [Observation | Corroborated | High] A timed hit gives the body
  the clearance needed for the right-hand passage.
- [Observation | Corroborated | High] Walking under that ceiling
  is followed by a jump inside the passage and arrival outdoors.

## New genes

- [Observation | Corroborated | High] The returning body-part strike
  and hit-selected capability separate input and resolution.

## New combinations

- [Observation | Direct | High] No proper-subset combination in the
  canonical combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_524`
  adds two definitions and preserves the existing stable IDs.

## New questions

- What conditions restore ordinary size at the end of the small route?
  This needs controlled trials on the original cartridge.
- When during a throw does the selector finalize its displayed type?
  The record supports impact sampling, without a measured frame window.

## Next recommended game

- [Hypothesis | Limited | Medium] GAME-0784 Before Your Eyes on PS5
  with PS VR2. Bound one early memory around blink selection and a
  visible state change under the retail eye-tracking rules.

## Why this game

- [Observation | Corroborated | High] The impact selects a form in
  live play. Once small, the puppet can walk through unchanged
  masonry that limits ordinary body clearance.
