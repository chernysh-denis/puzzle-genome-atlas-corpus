---
game_id: GAME-0936
slug: a-normal-lost-phone
game_title: A Normal Lost Phone
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-532
  system:
    - SYS-112
  constraint:
    - CON-953
  information:
    - INF-802
  objective: []
  time:
    - TIM-002
---

# Game: A Normal Lost Phone — Opening the inbox through Melren Wi-Fi

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
An existing message identifies the kind of value to find. A separate
app supplies that value. An accepted entry changes what the
simulated phone can show.

## Analysis scope

- Version / ruleset: full commercial English-language Android
  release, developed by Accidental Queens and published by
  Plug in Digital on 26 January 2017. The opening is corroborated
  by a launch-window Android review and release walkthroughs.
  No exact application build or Android version is established.
- Structured analysis target: `PLAT-ANDROID`. Work entirely inside
  the fictional phone interface. The host device is outside the rule.
- Entry: the fresh game has handed over control of Sam's phone.
  Messages and Weather can be read and the simulated network
  is disconnected.
- Primary decision loop: find the public network and the input
  it asks for. Read an existing conversation with Rachel or Teo
  to learn that the password is Melren's postcode. Read the
  Melren entry in Weather and recall the digits. Return to the
  in-game network dialogue, submit that value and observe the
  connection. Open the now-accessible inbox.
- Exit: the first display of the existing inbox after the accepted
  connection, before opening or sending a draft and before any
  account login. This is a local observation boundary.
- Included: choosing the relevant message, binding it to the named
  place and postcode in a different app, entering and submitting
  the ordered sequence and the separately opened inbox. Reading a
  clue alone leaves the phone disconnected.
- Excluded: the game-jam prototype, other releases, later logins,
  banking or telecommunications outside the fiction, forum and
  calculator puzzles, sending messages and the ending. Rejection
  copy, retry counters and re-launch persistence were not measured.
- Direct-play status: no independent Android execution. The
  Android review confirms the first connection gate. Release-era
  guides independently provide the clue sources, the exact value
  and the distinction between connection and opening the inbox.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- |
| LP-001 | The full commercial game launched for Android in January 2017. Its operational surface is a simulated phone with game-authored messages and applications. | Confirmed | Corroborated | High | P1, P2, S1 |
| LP-002 | The opening connection requires the town Wi-Fi password. An existing Rachel or Teo conversation identifies it as Melren's postcode. The relevant Weather record supplies the digits. Reading the records does not connect the phone. | Confirmed | Corroborated | High | S1–S4 |
| LP-003 | The intended entry in the named Melren network prompt is the five digits in the order displayed for Melren, followed by confirmation. An unaccepted entry leaves the connection unavailable. No specific error copy or retry count is established. | Observation | Corroborated | High | S1–S4 |
| LP-004 | The accepted simulated connection enables existing email to be read by opening Mail. It does not itself log in to the later account or compose a message. | Confirmed | Corroborated | High | S1–S4 |
| LP-005 | Reading and switching between these sources is self-paced. The puzzle depends on the submitted value, with no evidenced deadline in the scoped sequence. | Observation | Corroborated | Medium | P2, S1–S3 |

## Basic data

- Release / origin: 2017, Accidental Queens, published by Plug in
  Digital, commercial Android release in English.
- Mechanical family: `FAM-012`, knowledge and evidence progression.
  The conversation supplies the referent and the other app
  supplies a usable value.
- Primary sources:
  - **P1** [Accidental Queens press kit](https://accidentalqueens.com/press/a_normal_lost_phone/),
    Android launch date, original store reference and commercial
    release distinct from the prototype.
  - **P2** [Accidental Queens title page](https://accidentalqueens.com/anormallostphone/),
    authored applications and text messages presented as an
    investigative interface. This is a reference link.
- Secondary sources:
  - **S1** [Chris Scullion's launch-window Android review](https://tiredoldhack.com/2017/02/13/a-normal-lost-phone-android-review/),
    corroborates a town network gate before further story material
    and the role of text conversations.
  - **S2** [AppUnwrapper's release walkthrough](https://www.appunwrapper.com/2017/01/25/a-normal-lost-phone-walkthrough-guide-and-passwords/),
    step 1, identifies the Rachel conversation, Weather value and
    email becoming available.
  - **S3** [LtEmi's guide for the commercial game](https://gamefaqs.gamespot.com/android/446002-a-normal-lost-phone/faqs/74410),
    parts 1–3, confirms Rachel or Teo and the same code. GameFAQs
    lists it for Android, but the walkthrough heading says iOS.
    It corroborates the logic and is not an Android recording.
  - **S4** [Pocket Gamer's released-game walkthrough](https://www.pocketgamer.com/a-normal-lost-phone/walkthrough-all-the-codes-and/),
    reports the same Weather source, password and mailbox result.
    Its separate account stories are outside the unit.
- Claim IDs: LP-001–LP-005.

## Mechanical decomposition

### Action Genes

- `ACT-532`: address the simulated town network and enter
  the ordered digits learned from another application.
- Claim IDs: LP-002, LP-003.

### System Behaviour Genes

- `SYS-112`: successful activation changes the shared
  connection state and permits access to Mail on a subsequent
  view. Navigating from the network prompt to Mail does not
  require submitting the value again within the scoped sequence.
- Claim IDs: LP-003, LP-004.

### Constraint Genes

- `CON-953`: the game accepts the ordered credential in
  the appropriate dialogue upon submission. Reading the value
  or typing part of it does not satisfy that gate.
- Claim IDs: LP-002–LP-004.

### Information Genes

- `INF-802`: two separately readable authored records
  disclose the role of a value and the value bound to the
  named reference. Messages points to Melren's postcode,
  while Weather supplies the digits under Melren.
- Claim IDs: LP-002, LP-003.

### Objective Genes

- No independent objective admitted. Opening the inbox marks
  the analysis boundary while the larger investigation continues.
- Claim IDs: LP-001, LP-004.

### Time Genes

- `TIM-002`: the player reads and revisits the existing
  evidence at their pace before deciding what to submit.
- Claim IDs: LP-002, LP-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Phone unlocked in the fiction, connection absent | Open the named town network control | The in-game prompt requires a credential, and the inbox remains inaccessible | LP-001–LP-003 |
| The role of the requested value is unknown | Read the relevant existing conversation with Rachel or Teo | Learn that the requested value is Melren's postcode. Connection state remains unchanged | LP-002 |
| The postcode is not yet known | Find the named Melren entry in Weather | The five digits become readable. Connection state remains unchanged | LP-002, LP-003 |
| One sequence is entered but has not been committed | Inspect or edit the entry | No accepted connection follows from the edit by itself | LP-003 |
| A submitted sequence is not accepted | Return to the clue sources or revise the candidate | No inbox access through the failed attempt. Specific feedback and attempt counts remain unverified | LP-003, LP-004 |
| The intended postcode is supplied at the network prompt | Confirm the input, then open Mail | The phone connects and its existing inbox becomes accessible | LP-003, LP-004 |

## Strategic and experiential structure

The inbox is an immediate reason to investigate the offline apps.
The dialogue indicates what the player needs, the conversation
identifies a particular place and field, and Weather provides its
value. The game advances by using the already available evidence
in a different interface, with no verified requirement to visit
the two clue sources in a fixed order.

## Replay and variation

Begin an already available copy of the full Android game in English
from its opening. Open the in-game town network prompt and inspect
the clue in Messages, then look up Melren in Weather. For an
exact reproduction, the displayed postcode is `29064`. Enter it in
the Melren prompt and confirm. Open Mail once and stop on the
inbox. Run the navigation in the opposite source order to separate
reading from commitment. For a negative comparison, a mistyped
sequence should leave the connection unavailable. Check the
offline state, without assuming the wording of any response.

## Adjacent systems and history

Later parts reuse facts across emails, an account and other
in-game applications. They add gates beyond this one. The original
Android listing linked by the developer returned HTTP 404 at review
time. The studio's title and release information were available.
The unit makes no claim about current acquisition or compatibility.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-532 | Enter the learned postcode at the addressed network prompt |
| System Behaviour | SYS-112 | The accepted connection exposes dependent inbox access |
| Constraint | CON-953 | Submit the exact ordered value to satisfy the active gate |
| Information | INF-802 | Read the requested field and its value in separate records |
| Objective | — | Opening Mail bounds the observation |
| Time | TIM-002 | Read and submit at the player's pace |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `935` (`GAME-0001`–`GAME-0935`).
- Exact genome matches: none.
- Tied near matches: `GAME-0866` — Mouthwashing (`4 / 10 = 0.400000`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Mouthwashing (GAME-0866)](../m-r/mouthwashing.md) | ACT-532, CON-953, SYS-112, TIM-002 | Both require a learned exact value and give persistent access after a self-paced submission. On the phone, ordinary records supply the clue and value, then a simulated connection permits inbox access. On the ship, an instrument reveals the room credential and crossing the open doorway advances an earlier scene. | Near, `0.400000`. |

## Taxonomy impact

- Add `INF-802` for a named reference that binds the clue in one
  authored record to a value in another. See
  [Taxonomy Change 673](../../../research/taxonomy-changes/TAXONOMY_CHANGE_673.md).
- Reuse four active genes. Other signatures remain unchanged.

## Negative results

- `ACT-104` requires presenting a relation between selectable facts.
  Here the player makes the connection mentally and submits only
  a value at a separate interface.
- `INF-056` describes clues outside the ordinary game-world view.
  Messages and Weather are both ordinary in-game views.
- `SYS-1034` checks a marked visual answer region instead of
  maintaining access through an accepted symbolic credential.
- No verified combination is a proper subset of the signature.

## Delta summary

The slot's accepted value is fixed. The meaningful choice is
which field refers to the right place, using a conversation and
a different application before proceeding to the inbox.

## New facts

- [Confirmed | Corroborated | High] A conversation identifies
  the field and place. Weather provides the postcode, which
  the simulated network uses to permit access to Mail (LP-002–LP-004).

## New genes

- [Observation | Corroborated | High] Add the split-reference
  information boundary in `INF-802`.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_673`
  distinguishes authored reference binding from a selected
  contradiction or an instrument-revealed code.

## New questions

- What exact rejection message and editing behavior do
  different Android builds expose?
- Which later modules depend on connection state alone, and
  which add independent account conditions?

## Next recommended game

- [Hypothesis | Limited | Medium] Final Fantasy Tactics Advance
  for the original Game Boy Advance.
- Optimisation criterion: continue the approved platform and era rotation.
- Expected information gain: trace a tactical turn while an active
  law changes the choices the player can make safely.
- Backlog impact: continue Selection 088 at its fourth game.

## Why this game

- [Hypothesis | Limited | Medium] The first connection isolates
  one referent, one value and one persistent access change
  without exposing the later story.
