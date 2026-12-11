---
game_id: GAME-0914
slug: heavens-vault
game_title: Heaven's Vault
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-232
    - ACT-1074
  system:
    - SYS-2336
  constraint:
    - CON-973
  information:
    - INF-788
  objective:
    - OBJ-446
  time: []
---

# Game: Heaven's Vault — Reading one passage from the Annals

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Build a provisional reading of an Ancient passage, then use it as a
question in the investigation.

## Analysis scope

- Version / ruleset: original commercial PlayStation 4 edition, released
  April 16, 2019. The launch-era recording identifies PS4. Its patch
  number, controller and hardware revision are unverified.
- Structured analysis target: `PLAT-PLAYSTATION-4`; Huang's passage
  from the Annals of Mazwai at the University of Iox.
- Primary decision loop: focus a group of signs, compare its offered
  glosses and related words, assemble a tentative reading, and use
  it to ask about the period.
- Entry and exit: begin by accepting Huang's invitation to read the
  passage. End with the proposed reading discussed and the passage
  recorded in the timeline. No required dictionary confirmation.
- Included: addressed groups of Ancient signs, the first word gloss
  already proposed, supplied alternatives, related-word cues, the review
  step, a contextual dialogue response, and separate recording of a find.
- Excluded: establishing a definitive historical verdict, later
  corroboration of these exact words, unread inscriptions, sailing,
  other branches in the conversation, and New Game Plus or port rules.
- Potential scoped module: compare two readings of the same discovered
  passage against a later independent occurrence of a disputed word.
- Direct-play status: no independent PS4 session. Reviewed muted
  background frames from a May 2019 PS4 playthrough and the developer's
  PS4 footage. The latter corroborates the translation interface using
  a different inscription. Only one choice path in the Annals was witnessed.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| HV-001 | The commercial PS4 release dates to April 16, 2019. Huang offers an Ancient passage from the Annals of Mazwai at the University of Iox. | Confirmed | Corroborated | High | P1, P2; W1 12:45–13:00 and 13:47–13:58 |
| HV-002 | The first gloss in the displayed passage is already proposed as Empress and marked with a question mark. The next focused group offers buried and banished. Selecting banished fills that group and exposes the next slot. | Observation | Corroborated | High | W1 12:51–13:27; P3, S1 |
| HV-003 | The last group offers robots, machines, rebels and powers. Related words can appear below the highlighted suggestion. Robots is chosen. The reading appears together with question marks and review/continue options. | Observation | Corroborated | High | W1 13:27–13:43; P3, W2 00:08–00:13 |
| HV-004 | Continuing returns the proposed words to the conversation as Aliya's question. The ensuing options let her pursue the Empress or robots, or defer. The recorded robot branch raises a historical doubt about the existence of robots at that time. This is contextual evidence within the conversation. It does not certify any of the three word meanings. | Observation | Corroborated | High | W1 13:43–14:06; P3, S1 |
| HV-005 | The passage discovery has its own timeline entry even though the translation is provisional. A prior word-learning event appears separately in the timeline. The wider game can confirm a word with later evidence. The observed passage does not show a new word confirmation. | Observation | Corroborated | High | W1 13:47–14:38; P1, S2 |

## Basic data

- Release / origin: inkle, 2019.
- Platform: PlayStation 4 commercial digital edition.
- Mechanical family: `FAM-012`; read authored evidence, record a
  provisional interpretation and use it to ask a narrower question.
- Primary sources:
  - **P1** [inkle press kit](https://www.inklestudios.com/press/heavensvault/),
    PS4 release date and how translations feed the story.
  - **P2** [PlayStation Store](https://store.playstation.com/en-us/concept/232038)
    and [inkle's PS4 launch post](https://blog.playstation.com/?p=209985),
    edition, publisher and launch date.
  - **P3** [Narrative director's explanation of the PS4 game](https://blog.playstation.com/2018/02/27/decipher-an-ancient-language-in-sci-fi-archaeology-adventure-heavens-vault-coming-soon-to-ps4/),
    covers contextual uncertainty and choosing a provisional meaning.
  - **W1** [Games Freezer's May 2019 PS4 playthrough](https://www.youtube.com/watch?v=pzCdQlq9LnI&t=765s),
    exact Annals scene with platform control labels and timeline.
  - **W2** [inkle's Withering Palace gameplay capture with PS4 UI](https://assets.inklestudios.com/file/inkle-assets/heavens-vault/30s-footage.mp4),
    corroborates supplied alternatives and uncertainty on a separate inscription.
- Secondary sources:
  - **S1** [Game Developer interview with inkle](https://www.gamedeveloper.com/design/how-inkle-developed-its-own-ancient-language-for-i-heaven-s-vault-i-),
    word construction and returning interpretations into narrative.
  - **S2** [Contemporary PlayStation 4 review](https://www.ps4blog.net/2019/04/playstation-4-heavens-vault-review/),
    distinguishes word confirmation and mistaken hypotheses.
- Claim IDs: HV-001–HV-005.

## Mechanical decomposition

### Action Genes

- `ACT-232`: accept Huang's offer and choose the robot follow-up in
  the conversation. The follow-up yields a question about the period.
- `ACT-1074`: assign an offered gloss to the focused group of signs,
  then continue with the collected reading as a proposal.
- Claim IDs: HV-002–HV-004.

### System Behaviour Genes

- `SYS-2336`: bring the assembled provisional wording directly into
  the conversation and offer follow-up topics from the reading. Record
  the discovery without converting the proposal into a confirmed translation.
- Claim IDs: HV-003–HV-005.

### Constraint Genes

- `CON-973`: restrict each focused group to its own supplied choices.
  The second group offers two words, while the last offers four.
- Claim IDs: HV-002–HV-003.

### Information Genes

- `INF-788`: show the focused signs, related-word cues for some choices
  and question marks for proposed glosses. The interface keeps the
  difference between a working reading and a settled one visible.
- Claim IDs: HV-002–HV-003 and HV-005.

### Objective Genes

- `OBJ-446`: advance one discovered inscription into a contextual
  inquiry. The event is recorded and the resulting interpretation can
  be raised in dialogue before its words are proven.
- Claim IDs: HV-004–HV-005.

## Reproducible transitions

| Before | Input or event | Observed result | Claims |
| --- | --- | --- | --- |
| Huang offers the passage | Take the reading option | The displayed Ancient groups include a tentative Empress gloss | HV-001–HV-002 |
| Second group is focused | Compare buried and banished, select banished | Its gloss is filled and focus advances to the final group | HV-002 |
| Final group offers four alternatives | Browse related-word cues and choose robots | Review shows all three proposed glosses, with uncertainty still marked | HV-003 |
| Proposed reading is assembled | Continue and ask about robots | Aliya repeats the interpretation as a question. The follow-up raises a chronological doubt | HV-004 |
| Conversation proceeds | Observe the discovery notification and timeline | The named passage is recorded separately from confirmed word learning | HV-005 |

## Strategic and experiential structure

Glyph grouping and related words narrow what can be tried, while the
historical conversation tests whether the chosen reading makes sense
in context. The end of the observed scene supports taking the robot
interpretation as a working question. The source does not establish it
as an accepted translation of the passage.

## Replay and variation

Revisit Huang at Iox before departing and accept the Annals reading.
Compare the choices in the focused middle and last groups. Observe the
review state before continuing. Alternative choices are visible; their
consequences and exact availability on another playthrough are unverified.

## Adjacent systems and history

Earlier word-learning events and other inscriptions can provide grounds
for later revision. Their wider lineage and a full dictionary solve
are outside the bounded inquiry.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-232, ACT-1074 | Choose a contextual response and attach a proposed word |
| System Behaviour | SYS-2336 | Carry the tentative interpretation into dialogue |
| Constraint | CON-973 | Use the group-specific choice set |
| Information | INF-788 | See related forms and unresolved gloss markers |
| Objective | OBJ-446 | Use one recorded reading to ask a contextual question |
| Time | — | No scoped timer or scheduled rule governs inscription decisions |

## Combination membership

No verified combination. The scan of 274 existing combinations found
no proper subset of this six-gene signature.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `913` (`GAME-0001`–`GAME-0913`).
- Exact genome matches: none.
- Tied near matches: `GAME-0478` — 80 Days (`1 / 12 = 0.083333`); `GAME-0814` — Overboard! (`1 / 12 = 0.083333`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [80 Days (GAME-0478)](../0-9/80-days.md) | ACT-232 | Choice in authored dialogue. Its scoped travel depends on clock, route and resources. The Annals hinges on an editable interpretation of supplied signs. | Near, `0.083333`. |
| [Overboard! (GAME-0814)](../m-r/overboard.md) | ACT-232 | Choice in authored dialogue. Its scoped alibi depends on testimony, positions and schedules. The Annals hinges on an inscription and a historical question. | Near, `0.083333`. |

## Taxonomy impact

Reuse ACT-232 and add five active mechanics. Preserve all existing
signatures and combination definitions.

## Negative results

- [Chants of Sennaar](../a-f/chants-of-sennaar.md) is a conceptual
  comparison. Its free-text provisional glossary and fixed illustrated
  proof pages impose different inputs and boundaries. This passage
  uses supplied possibilities and permits a working reading.
- INF-051 requires recurring identical unknown glyphs across distinct
  contexts. The focused example establishes supplied related words and
  uncertainty but does not test that recurrence for a specific unknown.
- No elapsed deadline, procedural gate on an exact translation, or
  independently witnessed final word confirmation is assigned here.

## Delta summary

Record the interpretation as a question even while the proposed
words remain uncertain. Record the find separately from its proof.

## New facts

- [Observation | Corroborated | High] The last sign group in the
  recorded route presents four alternative glosses, with related
  forms visible on some candidates (HV-003).
- [Observation | Corroborated | High] The proposed words produce
  a contextual follow-up and the passage appears in the timeline
  without a new confirmation event (HV-004–HV-005).

## New genes

- [Observation | Corroborated | High] ACT-1074, SYS-2336, CON-973,
  INF-788 and OBJ-446.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 652](../../../research/taxonomy-changes/TAXONOMY_CHANGE_652.md).

## New questions

- Which later contextual occurrences can disambiguate this exact
  passage on an original PS4 playthrough?
- How does raising the Empress topic change the conversational
  evidence that follows the same initial reading?

## Next recommended game

- [Hypothesis | Limited | Medium] Viewpoint on original Neo Geo MVS.
- Optimisation criterion: follow the first stage and a charged shot.
- Expected information gain: distinguish preparation by holding
  fire from the release and subsequent projectile effect.
- Backlog impact: continue Selection 085 in its approved order.

## Why this game

- [Hypothesis | Limited | Medium] A single documented passage makes
  the difference between a proposed word and historical proof visible.

## Evidence limitations

The render shows what was offered and selected in one PS4 recording.
A spoken-context objection is evidence to reconsider a hypothesis.
Exact patch level, the result of another branch and a later confirmation
of this passage's wording were not independently reproduced.
