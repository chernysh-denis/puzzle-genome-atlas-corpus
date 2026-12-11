---
game_id: GAME-0891
slug: the-operator
game_title: The Operator
analysis_status: reviewed
reviewed: 2026-12-06
combination_ids: []
gene_ids:
  action:
    - ACT-030
    - ACT-109
    - ACT-1052
  system:
    - SYS-680
    - SYS-2298
  constraint:
    - CON-957
  information:
    - INF-767
  objective:
    - OBJ-434
  time:
    - TIM-002
---

# Game: The Operator — the Bar case’s first name handoff

Use the canonical [vocabulary, genome signature and comparison
rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary). Parameters describe
gene instances.

## Analysis scope

- Version / ruleset: commercial English Windows release, Bureau 81, Steam
  app 1771980. Published July 22, 2024. This packet uses the released first
  day shown in full-game and PC footage and contemporary walkthroughs. The
  exact installed build and capture operating system are unverified.
- Structured analysis target: PLAT-WINDOWS-PC, Day 1, first Bar request.
- Primary decision loop: inspect the supplied surveillance footage, pause
  when the car is visible through the doorway and select it with the
  analyser. Select the readable plate in the resulting close-up. Read the
  matching CarDB record. Activate the name task, select its Owner value
  and send the resulting report to Pendell.
- Entry and exit: start with Pendell's Bar files and the outstanding name
  task available. End when the owner report is sent and the address task
  replaces the name task.
- Included: fixed clip playback and inspection, the video-derived plate
  close-up, a direct lookup into the vehicle database, field selection
  under the current task and the separate agent message. The unsuccessful
  face crop is a witnessed alternate inquiry within the same footage.
- Excluded: login and practice lookup, the full list-of-names inquiry, the
  later HumanDB address response, later cases, Terminal, ChemScan, any
  real-world facial or vehicle identification, and alternate release ports.
- Potential scoped modules: verify a rejected field selection and retry,
  or trace the separate follow-up address answer.
- Direct-play status: no independent Windows session. Reviewed muted frames
  from two attributed playthroughs in the background. Cross-checked the
  route against contemporary walkthroughs and the developer listing.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- |
| TOP-001 | Bureau 81's 2024 commercial Windows release offers a video analyser and an in-game vehicle database for field-agent support. | Confirmed | Direct | High | P1, P2 |
| TOP-002 | In the first Bar case the supplied CAM_02 clip can be replayed. Selecting the visible car in a paused frame yields a separate plate close-up. The reviewed face inquiry instead shows a low-quality face and no identification. | Observation | Corroborated | High | W1 08:08–09:39, W2 10:20, S1 Day 1, S2 Case 1 |
| TOP-003 | Selecting the legible plate in the close-up opens a CarDB record for that same plate. Its fields display the owner Ray Wells and no theft report. | Observation | Corroborated | High | W1 09:38–09:42, W2 10:20–10:43, S1 Day 1, S2 Case 1 |
| TOP-004 | Selecting the current name objective enters field-picking mode. Choosing the CarDB Owner field yields a checkmark and makes an owner statement available to Pendell. Opening the vehicle record alone leaves the name request pending. | Observation | Corroborated | High | W1 09:41–09:51, S1 Day 1, S2 Case 1 |
| TOP-005 | Sending the prepared statement to Pendell settles the name handoff and exposes an address request. The car-owner record functions as a lead in this scene. | Observation | Corroborated | High | W1 09:51–10:00, W2 10:43–11:06, S1 Day 1 |
| TOP-006 | The examined video and evidence mode are self-paced in this packet. The displayed workstation time does not create a scored completion deadline in the observed route. | Observation | Direct | Medium | W1 08:08–10:00 |

## Basic data

- Release / origin: developed by Bureau 81 and published by Bureau 81 and
  indienova for PC in 2024.
- Mechanical family: FAM-012. Selecting evidence across authored tools and
  passing an accepted fact advances an inquiry.
- Primary sources checked December 6, 2026:
  - **P1:** [Bureau 81’s Steam product page](https://store.steampowered.com/app/1771980/The_Operator/),
    release date, Windows availability and investigative tool roles.
  - **P2:** [Bureau 81’s launch announcement](https://www.gamespress.com/nl/Intense-Conspiracy-Puzzler-The-Operator-Launches-On-Steam-July-22nd),
    commercial release and distinct video and vehicle tools.
- Attributed witness:
  - **W1:** [Atiseum Gaming, full English release playthrough](https://www.youtube.com/watch?v=xW89RMdStEU&t=486s).
    Inspect CAM_02 from about 08:08, the plate and CarDB windows at
    09:39–09:43, field confirmation from 09:45 and the next task at 10:00.
  - **W2:** [English PC playthrough, Part 1](https://www.youtube.com/watch?v=KxWQaLYzu_E&t=620s).
    The author identifies PC hardware. The 10:20–11:06 segment corroborates
    the plate lookup and the stage change without establishing the exact OS.
- Secondary sources:
  - **S1:** [Kim Snaith’s launch-day GameSpew walkthrough](https://www.gamespew.com/2024/07/the-operator-walkthrough/),
    Day 1 corroborates the plate-to-CarDB lookup and agent handoff.
  - **S2:** [The Walkthrough King’s Steam walkthrough](https://www.walkthroughking.com/text/operator.aspx),
    Case 1: Bar, corroborates pausing at the doorway and selecting the
    plate to open its CarDB result.
- Claim IDs: TOP-001–TOP-006.

## Mechanical decomposition

### Action Genes

- ACT-030: choose a car or face within a fixed displayed frame and inspect
  the resulting detail. The pictured event remains fixed (TOP-002).
- ACT-109: open and seek within the indexed surveillance recording.
  Playback revisits evidence without changing the represented event (TOP-002).
- ACT-1052: activate the current request and choose the relevant value in
  the original tool window. Confirm the resulting reply in the field agent's
  conversation as a separate action (TOP-004, TOP-005).

### System Behaviour Genes

- SYS-2298: recognition on the plate close-up transfers the read identifier
  to the matching tool. CarDB opens the keyed record without a manually
  transcribed query in the witnessed path (TOP-002, TOP-003).
- SYS-680: the authored investigation accepts a selected source fact and
  makes the corresponding report available. Sending that report advances
  the objective to the next authored inquiry (TOP-004, TOP-005).

### Constraint Genes

- CON-957: inspect and bind are distinct states. The task must be activated
  for a source field to satisfy that request. After the accepted match the
  report must still be sent before the next inquiry appears (TOP-004, TOP-005).

### Information Genes

- INF-767: the original clip, derived crop, database record, current request
  and acceptance mark distinguish available evidence from the submitted
  reply. The plate identifier appears on both the crop and the resulting
  vehicle record (TOP-002–TOP-005).

### Objective Genes

- OBJ-434: answer the first name request with the matched vehicle's Owner
  field and send the resulting statement to Pendell. The arrival of the
  separate address request witnesses the handoff's completion (TOP-004, TOP-005).

### Time Genes

- TIM-002: seek and pause the recording, inspect the derived evidence
  windows and send the drafted reply in a self-paced order. Behaviour in
  other time-sensitive sequences remains outside this packet (TOP-006).

## Reproducible transitions

| Before | Action | Resolved state | Evidence |
| --- | --- | --- | --- |
| Bar case files available and the first name request is pending | Open CAM_02 and inspect playback | The bar recording can be revisited and paused when the car is visible through the doorway | TOP-002 |
| A selected paused frame exposes the car | Select the car for analysis | A separate close-up presents the front plate | TOP-002 |
| Readable plate in the newly derived close-up | Select that plate | CarDB opens the exact corresponding vehicle record. Its Owner row shows Ray Wells | TOP-003 |
| Owner field visible and name task still pending | Activate the name task and select the Owner value | The task-to-field link receives a checkmark. Pendell's conversation offers an owner statement | TOP-004 |
| Owner statement available but unsent | Send that statement to Pendell | She acknowledges the lead and the new address task appears | TOP-005 |

## Strategic and experiential structure

The difficult choice is which visible feature can carry the inquiry into the
next tool. The face scan reveals the quality limit in the source footage.
The front plate is a readable link into the vehicle roster. The player must
still identify the field that answers the outstanding question and send its
prepared reply to the assigned agent.

## Replay and variation

The same authored clip can be revisited while the name request remains open.
In the reviewed route the car close-up is reached after a detour through
unsuccessful face inspection. The walkthroughs corroborate a direct approach
via the plate. The trace establishes a successful paused frame and leaves
the exact window of eligible frames and an invalid field's consequences
unmeasured.

## Adjacent systems and history

[Her Story](../g-l/her-story.md) retrieves fixed clips through words the
player supplies to a transcript index. The Bar case begins from a supplied
clip, then uses its selected plate as a machine-routed lookup key into a
structured roster.

## Normalised genome

- Action: ACT-030, ACT-109, ACT-1052.
- System Behaviour: SYS-680, SYS-2298.
- Constraint: CON-957.
- Information: INF-767.
- Objective: OBJ-434.
- Time: TIM-002.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `890` (`GAME-0001`–`GAME-0890`).
- Exact genome matches: none.
- Tied near matches: `GAME-0541` — The Incident at Galley House (`2 / 13 = 0.153846`).
- Supported combination subsets: none.
- Scan date: 2026-12-06.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [The Incident at Galley House (GAME-0541)](../s-z/the-incident-at-galley-house.md) | ACT-030, TIM-002 | Both let the player inspect fixed authored evidence at their own pace. Galley House requires composing a scene number, place and participant set to open an archived conversation. The Operator extracts a single readable plate as a lookup key and then binds a fact from the retrieved record to an outstanding request. | Near, `0.153846`. |

## Taxonomy impact

Four genes reused, five added. The additions distinguish explicit source
selection, the cross-tool lookup, the task gate, visible evidence provenance
and an acknowledged reply. The bounded packet does not revise earlier records.

## Negative results

- The observed face crop returns a quality warning without identifying the
  suspect. It opens no owner record.
- The plate result can remain open while the name objective is pending.
- Selecting the source field and delivering the prepared reply leave
  different visible states. Only the reply advances the inquiry.
- The first name handoff neither closes the case nor verifies the next address.

## Delta summary

One transition joins a video-derived identifier to a named vehicle record.
A second transition binds a visible field and reports it to the requesting
agent. These separable steps constitute the bounded inquiry.

## New facts

CAM_02, its derived car close-up and the resulting CarDB record coexist on
the fictional workstation. The Owner value has an explicit accepted link to
the name task. Pendell's follow-up supplies a separate next objective.

## New genes

- ACT-1052 — Bind a result field to a request and send the prepared reply.
- SYS-2298 — Route a recognised visual identifier into its keyed lookup.
- CON-957 — Require an active request and accepted source before reporting.
- INF-767 — Expose a source crop, matched record and accepted field link.
- OBJ-434 — Deliver one accepted evidence-field reply to a requesting agent.

## New combinations

None. No verified proper subset is supported.

## Taxonomy changes

[Taxonomy Change 629](../../../research/taxonomy-changes/TAXONOMY_CHANGE_629.md)
records the new boundaries and their adjacent candidates.

## Follow-up

A separate verified packet could examine how unrecognised evidence is
represented and how the subsequent person query provides a new report field.

## Next recommended game

`GAME-0892` — Metropolis Street Racer, original Dreamcast PAL release.
