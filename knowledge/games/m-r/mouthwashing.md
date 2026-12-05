---
game_id: GAME-0866
slug: mouthwashing
game_title: "Mouthwashing"
analysis_status: reviewed
reviewed: 2026-12-04
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-072
    - ACT-532
  system:
    - SYS-112
    - SYS-2265
  constraint:
    - CON-953
  information:
    - INF-035
  objective:
    - OBJ-026
  time:
    - TIM-002
---

# Game: Mouthwashing — read the cargo credential and cross the threshold

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The number and the relative story dates are parameters of this scene.

## Analysis scope

- Version / ruleset: English base game for Nintendo Switch, Nintendo eShop
  release of October 29, 2026, European Nintendo catalogue ID
  70010000095446. The witness is an English Switch-family recording of this
  port. Its precise patch, eShop region and console model are unverified.
- Structured target: `PLAT-NINTENDO-SWITCH`. Start by the first closed Cargo
  Hold door in the initial Two Months After the Crash scene, with Jimmy
  already carrying an inactive Code Scanner and the cargo objective pending.
- Primary decision loop: switch the scanner on from inventory and direct
  the light onto the obscured part of the sign beside the door. Remember
  the displayed digits. Move focus to the separate keypad, enter them in
  order and confirm. Wait for the hatch to provide a traversable passage,
  then walk inside.
- Positive terminal: Jimmy reaches the cargo interior. After the first view
  of its stacked boxes, the game cuts to Seven Days Before the Crash and
  begins Curly's exchange with Anya. The limit is the arrival in that scene.
- Negative branch: exposing the clue or filling the display alone leaves
  the accepted opening unresolved. A mismatched submission does not satisfy
  the prescribed gate. W1 shows a correct submission and does not establish
  exact wrong-code feedback or buffer reset behavior on Switch.
- Excluded: acquiring the already-carried scanner, medical errands and crew
  detours, late returns to this compartment, revealing the boxes' contents,
  achievements, save/reload, other ports and any real access-control system.
- Direct-play status: no personal Switch session. Inspected English frames
  from the Switch-family capture in the background without audio. The
  official listing establishes the target release. The video shows the
  sign, scanner, typed digits, hatch and flashback. A written route
  corroborates the local sequence. No console patch or capture hardware
  was independently verified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MOU-001 | The English commercial Switch port is available as of October 29, 2026. The scoped scene uses first-person movement and focus on physical props. | Observation | Corroborated | High | P1, P2, R1, W1. |
| MOU-002 | An inactive inventory scanner becomes a directed violet light. The dark patch on the left sign exposes the existing digits only under the light, while the door remains shut. | Observation | Corroborated | High | W1 around 17:08–17:21, G1. |
| MOU-003 | A separate right-side keypad shows four positions filled in order. After 4517 is entered, the hatch is still closed until the green control commits the input. | Observation | Corroborated | High | W1 around 23:29–23:35, G1. |
| MOU-004 | Correct confirmation initiates the hatch movement. Walking inside exposes the stocked room, then the fixed handoff starts Curly's earlier scene with Anya. | Observation | Corroborated | High | W1 around 23:34–24:04, G1, W2 corroboration only. |
| MOU-005 | The local code task proceeds through player choices without a measured deadline. The light can leave the plate before entry. Exact rejection timing, buffer behavior and scanner-possession bypass on Switch remain untested. | Observation | Corroborated | Medium | W1 separates the scan from later entry. G1 describes the accepted submission. G2 is a different platform. |

## Basic data

- Origin: Wrong Organ with CRITICAL REFLEX. Nintendo Switch digital base
  game has English among its supported languages.
- Mechanical family: `FAM-012`, using an authored local fact to advance.
- P1: [Nintendo's English product entry](https://www.nintendo.com/en-gb/Games/Nintendo-Switch-download-software/Mouthwashing-3225542.html?nsuid=70010000095446)
  identifies the release, region listing and base-game language support.
- P2: [CRITICAL REFLEX launch announcement](https://www.youtube.com/watch?v=oZJw3uWKFmI),
  publisher metadata confirming Switch availability. Its trailer was not
  used to infer the route or capture build.
- R1: [Hands-on Switch review](https://www.ps4blog.net/2026/10/nintendo-switch-mouthwashing-review/),
  firsthand control and world context. The review's plot interpretation is
  not used to assign responsibility for the crash.
- R2: [Nintendo Life Switch eShop review](https://www.nintendolife.com/reviews/switch-eshop/mouthwashing),
  independent handheld Switch play and console context.
- W1: [Nindie Spotlight's attributed Switch-family capture](https://www.youtube.com/watch?v=-DrqvebJ2RY),
  November 10, 2026, linked from the recorder's Switch coverage. English
  visuals around 17:08–17:21 and 23:27–24:04 establish the scoped sequence.
  The intervening optional route is outside the mechanical packet.
- W2: [CatPlay's original PC walk-through](https://www.youtube.com/watch?v=hjmrzdRt4dM),
  September 26, 2024, end of the first Two Months After the Crash segment,
  used only to compare the same narrative boundary.
- G1: [Neoseeker's written cargo-hold route](https://www.neoseeker.com/mouthwashing/Opening_the_Cargo_Hold),
  corroborates the clue, exact digits, confirmation and transition. Mouse
  instructions do not establish Switch bindings.
- G2: [TrueAchievements Xbox route](https://www.trueachievements.com/game/mouthwashing/walkthrough/3),
  documents an early code-entry alternative before acquisition on that
  platform. This distinguishes a route clue from a proof of possession and
  is not treated as a tested Switch shortcut.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Walk in the corridor and across the opened hatch threshold.
  MOU-001, MOU-004.
- `ACT-072` — Activate the addressed green submission control to request its
  attached door operation once the digits are pending. MOU-003–MOU-004.
- `ACT-532` — Enter the observed ordered sequence at the separate local
  keypad, with each digit appended to its own visible position. MOU-003.

### System Behaviour Genes

- `SYS-112` — The accepted keypad operation opens the linked physical
  enclosure and exposes the route to its interior. MOU-004.
- `SYS-2265` — Traversal into the newly available compartment settles the
  current scene and starts a fixed earlier episode with different actors.
  Viewing the opened hatch alone leaves the current scene in place.
  MOU-004.

### Constraint Genes

- `CON-953` — The door receiver checks the submitted ordered credential
  against its authored value. Displaying the clue or entering it without
  confirmation does not actuate the hatch. MOU-002–MOU-005.

### Information Genes

- `INF-035` — The original plate shows its hidden code in the active
  scanner's illuminated region. Moving the light away removes the view
  without committing the code or changing the plate. MOU-002, MOU-005.

### Objective Genes

- `OBJ-026` — Reach the first cargo interior by making the closed passage
  traversable and walking into the stocked space. MOU-004.

### Time Genes

- `TIM-002` — Take time to read, remember and enter the digits. The cargo
  gate checks the submitted input. The scripted door animation and cut
  are consequences of committed actions. MOU-003–MOU-005.

## Reproducible transitions

| Before | Action or read | Result and basis | Claim |
| --- | --- | --- | --- |
| Closed cargo hatch with a dark patch on the left sign | Turn on the already-carried Code Scanner in inventory and aim it at the patch | In W1 the digits appear on the same surface in violet light. The hatch does not open. | MOU-002 |
| Scanner has exposed the code | Leave the plate and address the keypad to the right | The independent display begins with four dashes. Earlier clue viewing supplies information, not an automatic entry. | MOU-002, MOU-003 |
| Four-position input buffer is empty | Select 4, 5, 1 and 7 in order | W1 shows each filled position and then 4517 while the hatch is still closed. | MOU-003 |
| The correct digits are visible | Press the green confirmation control | The hatch opens after an authored movement interval. W1 does not test a wrong submission. | MOU-003, MOU-004 |
| The passage is physically open | Walk through into the hold | Box stacks appear around Jimmy, then the first authored cut resumes as Curly seven days before the crash. | MOU-004 |

## Strategic and experiential structure

Separate clue presentation from the receiver's state. The scanner supplies
the literal credential without filling the keypad. The local success signal
then changes from a display to a traversable opening. Crossing the threshold
ends play in this period and begins a playable scene earlier in the story.
The packet isolates that one authored jump. It does not establish optional
time travel, persistent chapter selections or a rewritable timeline.

## Replay and variation

Observe the cargo objective with the scanner available but inactive.
Alternate the beam between the targeted patch and the surrounding surface.
For the documented route, compare the filled keypad display before
confirmation, the door opening and the subsequent walk inside. Wrong-code
feedback and entering the code with no scanner in inventory remain separate
Switch tests.

## Normalised genome

| Type | IDs | Witness boundary |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-072`, `ACT-532` | Movement, addressed confirmation, ordered symbolic entry |
| System Behaviour | `SYS-112`, `SYS-2265` | Physical passage opens separately from threshold-triggered flashback |
| Constraint | `CON-953` | Exact ordered credential and explicit submission |
| Information | `INF-035` | Active tool reveals the fixed clue locally |
| Objective | `OBJ-026` | Reach the cargo interior |
| Time | `TIM-002` | Untimed clue and entry sequence |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `865` (`GAME-0001`–`GAME-0865`).
- Exact genome matches: none.
- Tied near matches: `GAME-0702` — Escaping Wonderland (`4 / 13 = 0.307692`).
- Supported combination subsets: none.
- Scan date: 2026-12-04.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0702` — Escaping Wonderland | `ACT-008`, `ACT-072`, `OBJ-026`, `SYS-112` | Both move through connected geometry after operating an addressed fixture. Wonderland uses explicitly manipulated local objects and shaped affordances. The freighter separates the scanner-revealed clue from the keypad and leaves the current story period upon entry. | Near, `0.307692` |

## Taxonomy impact

Reuse the instrument-gated visual layer from The Room, the ordered
non-directional input from Majora's Mask and the existing compatible fixture
and traversable-destination boundaries. Introduce two definitions. The
credential predicate differs from automatically using a previously registered
launch code. Being admitted to the earlier episode differs from repeatable
period jumps in 1000xRESIST and from entering a dialogue menu. The scope
assigns no new gene for the name of the tool, the numerical code itself or
the dates of the two scenes.

See [Taxonomy Change 605](../../../research/taxonomy-changes/TAXONOMY_CHANGE_605.md).
Neither a new combination nor a revision of a prior signature is warranted.

## Reproduction notes

- Read MOU-002 and MOU-003 against the distinct screen regions in W1.
- Compare the filled display while the door is still shut with the later
  interior frames and the Seven Days Before the Crash title.
- Treat the target platform's exact button remapping, capture model, native
  patch and alternate entry conditions as unverified.

## Adjacent systems and history

The original PC release predates the console port. Its matching scene is a
comparison witness. The port's other periods, inventory objectives, optional
achievements and late cargo revisit do not affect this local gate.

## Delta summary

A directed light exposes a fixed clue. An independent keypad releases the
passage, and reaching the interior starts a separate earlier scene.

## New facts

- MOU-002: the dark plate becomes readable while lit by the carried scanner.
- MOU-003: the filled keypad waits for separate confirmation.
- MOU-004: the route opens before movement into the next authored scene.

## New genes

- `CON-953` for exact ordered credential submission.
- `SYS-2265` for entry into an unlocked interior triggering a fixed earlier scene.

## New combinations

- None. The scan found no verified proper subset.

## Taxonomy changes

- Two additions and seven reuses. See [Taxonomy Change 605](../../../research/taxonomy-changes/TAXONOMY_CHANGE_605.md).

## Negative results

- W1 does not identify the exact Switch patch or capture hardware.
- No locally tested wrong-code feedback, no-scanner bypass or save retention.
- No success on reading alone, and no asserted score or time threshold.

## Follow-up

On an identified current Switch version, compare a wrong submission with
correct entry, then test whether prior scanner possession is checked.
Keep the first cargo entry separate from the later return to the hold.
