---
game_id: GAME-0814
slug: overboard
game_title: Overboard!
analysis_status: reviewed
reviewed: 2026-12-02
combination_ids: []
gene_ids:
  action:
    - ACT-232
  system:
    - SYS-2177
    - SYS-2178
  constraint: []
  information:
    - INF-148
    - INF-703
    - INF-704
  objective: []
  time:
    - TIM-043
---

# Game: Overboard! — The steward's morning visit

## Analysis scope

- Version / ruleset: commercial English iOS release by inkle, App Store
  product 1557505849, released June 2, 2021. The principal source is a
  release-day iOS recording. Apple lists version 1.2.0 on that date,
  but the recording does not display its installed version. A second
  recording from the launch week and an authored iPad 1.4.2 account
  support the observed scene. These sources do not establish binary
  parity or a complete dialogue graph.
- Entry and exit: begin in Veronica Villensey's cabin when the steward
  knocks at 08:06. Stop when he leaves and the game offers independent
  cabin activity or departure. The overnight prologue and the rest of
  the crossing fall outside the packet.
- Primary decision loop: read the current reply choices and ship time.
  Decide whether to talk through the door or invite the steward in.
  Follow his next question and decide what account he hears. Check the
  notification about what Veronica said or what he believes. Further
  exchanges spend authored minutes and may reveal different replies.
- Completion: the steward departs and the cabin options return. In
  the impersonation example, the game records both the attempted
  identity and the claim about seeing Malcolm that morning. In the
  invited visit, the steward leaves with a different belief after a
  different reply sequence. Neither recording isolates the effect
  of changing only the door choice.
- Included: offered dialogue and tagged speaker presentation, the
  immediate response tree, attributable witness state, temporary
  feedback, current room and clock, and time spent on replies.
- Excluded: cabin searches and travel, every possible opening reply,
  the reveal at the meeting, numerical suspicion, daily timetables,
  rewind, repeated-run hints, later examples of item use and endings.
  Later testimony is evidence of carry-forward only.
- Direct-play status: no own device session or installed build
  inspection. Release evidence, studio descriptions and attributed
  iOS play were compared. Video frames were reviewed in the background
  without sound. The observed inputs are inferred from the selection
  states and spoken text shown on screen.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| OB-001 | inkle released Overboard! as a commercial iOS game on June 2, 2021. The first steerable cabin scene begins with the morning knock. | Observation | Corroborated | High | P1, P2, P3, W1, W3 |
| OB-002 | The current reply set follows the way Veronica answers the steward. Speaking as Malcolm presents further imitation replies, while inviting the steward in opens an exchange in which he questions Veronica about her husband. | Observation | Corroborated | High | P3, W1, W2 |
| OB-003 | The cabin clock advances with authored parts of the exchange. The camera can remain on an offered choice without matching elapsed recording time to ship minutes. | Observation | Corroborated | High | P2, W1, W2, W3 |
| OB-004 | The game shows distinct notices about what was said, the impersonation and the steward's belief. The exact belief depends on the spoken account. | Observation | Corroborated | High | P2, P3, W1, W2, W3 |
| OB-005 | The steward can carry the morning account into a later inconsistency check if Veronica gives a conflicting account. The authored iOS accounts describe this carry-forward beyond the reviewed scene. | Observation | Corroborated | High | P2, P3, W3, W4 |
| OB-006 | Both observed replies end with the steward gone and a free cabin choice. A participant can change what he knows without blocking ordinary departure. | Observation | Corroborated | High | W1, W2, W3 |

## Basic data

- Development and publication: inkle.
- Analysis platform: `PLAT-IOS`. Commercial English App Store release.
- Family: knowledge and evidence progression (`FAM-012`).

### Sources and limits

- P1 — [Apple App Store, product 1557505849](https://apps.apple.com/us/app/overboard/id1557505849).
  Identifies inkle, iPhone/iPad availability and dated iOS history.
- P2 — [inkle's Overboard! press kit](https://www.inklestudios.com/press/overboard/)
  and [product description](https://www.inklestudios.com/overboard/).
  The launch entry lists iOS on June 2, 2021. The description explains
  independent actors and their distinct remembered observations.
- P3 — [Apple's interview with the developers](https://developer.apple.com/news/?id=fkelkwzq),
  September 12, 2022. The team describes the first decision at the
  steward's knock and separate player and non-player knowledge in the
  finished game. This is evidence about authored design, not a claim
  that one particular production build was captured.
- W1 — [AppUnwrapper's iOS launch-day trace](https://www.youtube.com/watch?v=sP8P6RtMVOk&t=125s),
  June 2, 2021. At 2:05 the cabin time reads 08:06 at the first
  question. At 2:17 it reads 08:10 when breakfast and the arrival
  time are announced. The time still reads 08:10 around 2:27–2:31
  with the choice available. Around 2:33–2:43, the imitation
  produces an identity notice, the steward addresses the apparent
  Mr. Villensey and the continued imitation choices appear at 08:12.
  At 2:45–2:55 the follow-up receives a separate morning-sighting
  notice. At 3:07 the steward is gone and cabin choices are available
  at 08:14. The trace shows the notice, not the stored fields.
- W2 — [AppUnwrapper's later launch-week iOS trace](https://www.youtube.com/watch?v=0v1c53Wdazw&t=79s),
  linked from the [June 7 walkthrough](https://www.appunwrapper.com/2021/06/07/overboard-walkthrough-guide/).
  At 1:22–1:30 the invitation brings the steward into view and
  he gives the arrival time. At 1:34–1:50 he asks about Malcolm
  and Veronica says she does not think he came back that night.
  At 1:54–1:58 the game reports that he believes Malcolm disappeared
  overnight. At 2:02 the cabin choices are available around 08:14.
  This was a later attempt by the same player, not a controlled
  one-input comparison with W1.
- W3 — [Stories in Play, firsthand iPad account](https://storiesinplay.com/2025/03/03/overboard/),
  March 3, 2025. Identifies iPad version 1.4.2 b354ec and documents
  the 08:06 knock, dialogue minutes and the steward's account being
  usable later when he learns it was inconsistent. Timing and build
  identifiers are specific to the source.
- W4 — [AppUnwrapper's launch-week iOS review](https://www.appunwrapper.com/2021/06/04/overboard-review/),
  June 4, 2021. In the authored account, feigning Malcolm's voice
  and subsequently claiming he has not been seen since overnight
  can be recognized as incompatible. The scope ends before that check.

## Mechanical decomposition

### Action Genes

- `ACT-232` — Select one offered response or invitation. The response
  can update the interlocutor's account and lead to a different reply
  set. OB-002, OB-004.

### System Behaviour Genes

- `SYS-2177` — Record the particular account the current listener
  acquires. The witness can use it to evaluate a conflicting
  statement later. OB-004, OB-005.
- `SYS-2178` — The selected impersonation changes who the listener
  addresses and which follow-up replies the player sees, though the
  controlled character remains Veronica. OB-002.

### Constraint Genes

No separate conversation-time cap or door-detection predicate is asserted.
The current offered response set provides the observed choice boundary.

### Information Genes

- `INF-148` — The visible reply set marks when the player is
  offered a line in the imitation context. OB-002.
- `INF-703` — A notice tells the player about an account or belief
  the selection registered, separately from the spoken reply.
  OB-004.
- `INF-704` — Cabin name and current ship time share the scene
  header. The time can be checked before and after a reply. OB-003.

### Objective Genes

The packet ends at the meaningful transition to free cabin choice.
Neither that transition nor the visible account notice constitutes a
verified ending, score or successful cover story.

### Time Genes

- `TIM-043` — Selected dialogue transitions advance the ship clock
  in authored minutes. Leaving the reply open does not automatically
  spend the same number of minutes as real-world waiting. OB-003.

## Reproducible transitions

| Current state | Operation | Next state or check | Evidence |
| --- | --- | --- | --- |
| The steward knocks at 08:06. | Ask who is at the door, then ask what he wants. | Breakfast and the arrival time are announced. The cabin clock reaches 08:10. | W1 2:05–2:23, OB-001 and OB-003 |
| The steward is still outside at 08:10. | Read the available reply choices briefly. | The display retains the same ship time while the choice awaits selection. | W1 2:27–2:31, OB-003 |
| The imitation choice is available. | Speak as Malcolm and continue from the follow-up menu. | The steward addresses the apparent Mr. Villensey. The game separately reports the imitation and the morning sighting claim. | W1 2:33–2:55, OB-002 and OB-004 |
| Veronica instead invites the steward in. | Say that Malcolm probably did not return that night. | The game reports that the steward believes Malcolm disappeared overnight. | W2 1:22–1:58, OB-002 and OB-004 |
| The steward's last line finishes. | Let the exchange conclude. | The figure or raised hand disappears and the game offers examining the cabin or leaving. | W1 2:58–3:07, W2 1:58–2:02, OB-006 |

## Strategic and experiential structure

The player spends time and also decides what the steward can repeat.
The immediate branch changes which role the player is speaking in.
The notification provides enough feedback to plan subsequent dialogue
around the acquired account. The clock advance and the later potential
contradiction create separate consequences of continuing the exchange.

## Replay and variation

Two launch-week recordings show the same entry and exit with different
statements along the way. The impersonation and invitation examples
also differ in selected replies and prior attempt context. They establish
two feasible routes and recorded states. They do not establish that
inviting the steward in always gives him one particular belief.

## Adjacent systems and history

The notified account can affect later dialogue or testimony. Exact
hearing thresholds and the other passengers' authored paths need their
own evidence. The App Store lists story-flow changes after launch, so
no unsupported claim of identical lines on every version is made.

## Normalised genome

| Type | Genes |
| --- | --- |
| Action | `ACT-232` |
| System behaviour | `SYS-2177`, `SYS-2178` |
| Constraint | None scoped independently |
| Information | `INF-148`, `INF-703`, `INF-704` |
| Objective | None scoped independently |
| Time | `TIM-043` |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `813` (`GAME-0001`–`GAME-0813`).
- Exact genome matches: none.
- Tied near matches: `GAME-0654` — Hotel Dusk: Room 215 (`2 / 16 = 0.125000`).
- Supported combination subsets: none.
- Scan date: 2026-12-02.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0654` — Hotel Dusk: Room 215 | `ACT-232` and `INF-148`. Both expose and accept authored replies during a bounded exchange. | In Hotel Dusk a specific reply opens a picture reconstruction that gives a physical clue. In Overboard! the witness acquires an account and the conversation spends minutes of the ship's clock. | Near, `2 / 16 = 0.125000` |

## Taxonomy impact

- Reuse three definitions and add four. The immediate impersonation,
  witness's retained account, confirmation notice and room-time display
  occupy separate change points.

## Delta summary

## New facts

- [Observation | Corroborated | High] Impersonation changes the
  steward's form of address and the next available lines.
- [Observation | Corroborated | High] The two traced accounts result
  in distinct notices. The same independent cabin choices return.
- [Observation | Corroborated | High] Offered replies can stay on
  screen at 08:10. The committed branch reaches later ship minutes.

## New genes

- `SYS-2177`, `SYS-2178`, `INF-703` and `INF-704`.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_554` separates
  retained witness statements from accumulated favour and distinguishes
  attributed voice from recognizability by sight.

## Negative results

- [Observation | Limited | High] Exact per-line costs, save-state
  semantics and automatic time changes outside the reviewed exchange
  were not established.
- [Observation | Limited | High] The two traces cannot establish
  the isolated effect of opening the door or all later sanctions.

## Follow-up

- Continue [Selection 074](../../../research/selection/SEARCH_DEMAND_GAME_SELECTION_074.md)
  with Wario World on GameCube.
