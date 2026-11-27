---
game_id: GAME-0775
slug: emio-the-smiling-man-famicom-detective-club
game_title: "Emio – The Smiling Man: Famicom Detective Club"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-107
  system:
    - SYS-1280
    - SYS-2105
  constraint: []
  information:
    - INF-393
    - INF-676
  objective:
    - OBJ-335
  time:
    - TIM-002
---

# Emio – The Smiling Man: Famicom Detective Club

## Analysis scope

- Version / ruleset: the commercial Nintendo Switch base release
  of 29 August 2024, with English on-screen text and the original
  Japanese voice option. Exact installed build, controls and save are
  unverified. The separately distributed demo is outside this target.
- Structured analysis target: `PLAT-NINTENDO-SWITCH`. See the
  [platform metadata](../../platforms/games.json).
- Entry: the beginning of Chapter 1, The Urban Legend, in the
  Utsugi Detective Agency. The protagonist can ask Shunsuke
  Utsugi about the victim and the older cases after the introductory
  conversation.
- Primary decision loop: select Ask/Listen and an available subject.
  Continue the exchange to hear further details. Use Think to check
  a current inference and revisit a relevant subject while earlier
  replies remain part of the inquiry.
- Positive exit: Open Notebook becomes available. Inspect the
  populated entry for Eisuke Sasaki, close the notebook and resume
  the agency conversation. Ayumi arrives, bringing a new speaker
  into the same scene. End before her next authored inquiry.
- Negative branch: in the English trace an early Think produces a
  prompt to stay focused on Utsugi. It returns to the current scene
  without opening the notebook. The exact mandatory input count,
  universal command sequence and consequences of all other
  choices remain unverified.
- Included: selected subjects, follow-up testimony, contextual
  reflection, automatic note registration, index and dossier
  navigation, and the handoff to Ayumi.
- Excluded: the prologue's crime-scene examination, phone pickup,
  the later office Review questionnaire, travel, the police
  interview, demo chapter boundaries and the case solution.
- Direct-play status: no local Switch execution or input trial.
  The full English longplay and a separate full French
  walkthrough show the same office opening and journal handoff.
  Frames were inspected in the background with audio muted.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| EMT-001 | Nintendo released the base Switch game on 29 August 2024. Its commercial product offers English on-screen text and Japanese voices. | Confirmed | Direct | High | P1; P2; P3 |
| EMT-002 | In the Chapter 1 agency scene, Ask/Listen presents currently relevant subjects. Asking about the victim establishes Eisuke Sasaki's identity. Asking about older cases supplies a comparison. | Observation | Corroborated | High | P2; W1 16:00–18:22; W2 18:20–21:25; R1 CH-01 |
| EMT-003 | Revisiting existing subjects in another conversation state can return further testimony. The available subject label can stay the same even when the witness's reply changes. | Observation | Corroborated | High | W1 17:50–22:00; W2 20:20–23:13; R1 CH-01 |
| EMT-004 | Think produces the protagonist's reflection on the current inquiry. An early use suggests attending to Utsugi. A later reflection contrasts the current victim with the earlier victims and supports a follow-up. | Observation | Corroborated | High | W1 18:18–18:24 and 19:49–20:29; W2 21:37–22:01; R1 CH-01 |
| EMT-005 | An explicit tutorial says important information is automatically recorded. Open Notebook then exposes an index of registered persons and the victim's populated dossier, including a photograph and written notes. | Observation | Corroborated | High | P1; P2; W1 22:06–23:06; W2 23:18–24:20 |
| EMT-006 | Closing the notebook returns to the office conversation. A further Think and Ask/Listen sequence leads to Ayumi's arrival, without settling the case. | Observation | Corroborated | High | W1 23:06–24:00; W2 24:35–25:25; R1 CH-01 |
| EMT-007 | Selecting an early reflection returns control at the same interview without a notebook entry screen or forced deadline. The observed menu and dialogue advance through discrete inputs. | Observation | Corroborated | Medium | W1 18:18–18:24 and 23:06–23:28; W2 21:37–22:01 |

## Basic data

- Developers: Nintendo and MAGES. Publisher: Nintendo.
- Target: commercial Nintendo Switch base game, English text,
  Chapter 1 at the Utsugi Detective Agency.
- Mechanical family: FAM-012. Acquiring and consulting case facts
  enables follow-up inquiry while the case remains unresolved.
- Sources checked 2026-11-27.

### Sources and limits

- P1. [Nintendo's commercial Switch product page](https://www.nintendo.com/en-gb/Games/Nintendo-Switch-games/Emio-The-Smiling-Man-Famicom-Detective-Club-2615498.html)
  states the release date, languages, feature scope and notebook
  role. Its demo description concerns a separate distribution.
- P2. [Nintendo of America's launch notice](https://www.nintendo.com/us/whatsnew/join-the-utsugi-detective-agency-and-begin-your-investigation-into-a-bizarre-crime/)
  establishes the available commercial game, named command examples,
  notebook access and investigation progression.
- P3. [Nintendo's Ask the Developer interview, part three](https://www.nintendo.com/us/whatsnew/ask-the-developer-vol-12-emio-the-smiling-man-famicom-detective-club-part-3/)
  describes the production work and the effect of asking a question
  at a particular point in a command-driven conversation.
- W1. [LaTanaDiMrX's full English-text longplay, played by Chiara](https://www.youtube.com/watch?v=Fteu0f_ky4o).
  Chapter 1 reaches the office around 16:00. Around 17:50 the
  player selects the historical subject. At 18:06 another topic
  and at 18:18 Think are visible. The early reflection sends
  attention back to Utsugi. At 19:49–20:29 a later reflection
  contrasts the cases. The victim subject is chosen again around
  20:37, and the ensuing discussion still uses that label at 22:00. At 22:12 a tutorial says information
  is recorded automatically, and at 22:33 Open Notebook appears
  with an update notice. At 22:42 the Eisuke dossier shows the
  earlier photograph and the newly stated identity. Around
  23:06 the menu resumes and a later reflection prompts the
  23:27 Ask/Listen response. Utsugi recognises Ayumi at the door.
  No hardware model or installed build is established.
- W2. [Loup Moustachu's full French-text Switch walkthrough, part one](https://www.youtube.com/watch?v=XnRqBbu2QeI).
  Chapter 1 starts at 17:55 and Chapter 2 at 1:11:07. Around
  20:20–21:33 the office player uses victim and historical
  subjects, with the earlier victims compared against the new
  one. Think at 21:37–22:01 frames the discrepancy. The follow-up
  under the victim topic precedes a notebook tutorial near 23:26
  and a visible dossier near 24:00. The notebook closes and
  Ayumi appears around 25:20. This supports the rule order and
  outcome, while literal English menu labels come from W1.
- R1. [Chibischala's played English Switch route](https://gamefaqs.gamespot.com/switch/474232-emio-the-smiling-man-famicom-detective-club/faqs/81555),
  CH-01, Utsugi Detective Agency. Corroborates victim inquiry,
  historical follow-up, Think, notebook access and Ayumi's
  arrival. The written route uses the historical subject at
  its final follow-up. The recordings also show the victim
  subject in that stretch, so neither proves a unique order.

## Mechanical decomposition

### Action Genes

- `ACT-107`: ask Utsugi an available question about the case.
  Completed dialogue reveals the victim's name and comparable
  facts for subsequent inquiry. EMT-002, EMT-003, EMT-005.

### System Behaviour Genes

- `SYS-1280`: the completed inquiry retains important facts in
  the case notebook and advances available inquiry subjects.
  EMT-002, EMT-005, EMT-006.
- `SYS-2105`: previously used visible subjects can be addressed
  again as the local conversation state advances, yielding new
  testimony under the same label. EMT-003.

### Constraint Genes

No independent constraint is admitted. The captures establish
a working sequence and one unproductive early reflection.
They do not establish the exact required command count or
eviction of all alternate routes.

### Information Genes

- `INF-393`: the case notebook exposes previously registered
  people and evidence, indexed by person. The current dossier
  contains the photograph and known details. EMT-005.
- `INF-676`: Think reveals context-sensitive internal reasoning
  about the current conversation. Its response can identify a
  relevant discrepancy or prompt further listening while the
  player retains control of the next action. EMT-004, EMT-007.

### Objective Genes

- `OBJ-335`: receive the initial case briefing and review its
  retained facts. Return to investigative control and observe
  the handoff to the next speaker with the case still open.
  EMT-002, EMT-005, EMT-006.

### Time Genes

- `TIM-002`: the local decisions are discrete and self-paced.
  A prompt can leave the same inquiry pending; no running
  deadline is shown in this scene. EMT-004, EMT-007.

## Reproducible transitions

| Start | Action | Result | Evidence |
| --- | --- | --- | --- |
| Chapter 1 office with Utsugi and no open notebook | Ask/Listen about the victim | Utsugi identifies Eisuke Sasaki and supplies the relevant case context | R1 CH-01; W1 16:00–17:30 |
| The inquiry includes the current case and the earlier ones | Revisit relevant subjects through Ask/Listen | Utsugi continues the testimony and details the older victims | W1 17:50–22:00; W2 20:20–23:13 |
| Current comparison is unresolved | Select Think and return to relevant questioning | The assistant's reflection can direct attention to Utsugi or state the discrepancy. The next inquiry remains under the player's control | W1 18:18–18:24 and 19:49–20:29; W2 21:37–22:01 |
| Important facts collected and the notebook tutorial appears | Open Notebook, then choose the victim's indexed name | The case page shows the photograph, identity and already recorded notes | W1 22:12–22:48; W2 23:26–24:05 |
| Case notebook reviewed | Close it, reflect and resume Ask/Listen | The office returns to conversational control and Ayumi arrives | W1 23:06–24:00; W2 24:35–25:25 |

## Strategic and experiential structure

The player chooses where to direct the inquiry, including
whether to revisit a familiar subject. The relevant fact can
become clearer after reflecting on the current testimony.
The retained dossier lets the player consult accumulated
information independently of the active speech box.

## Replay and variation

The English recording, the French recording and the written
route reach the same notebook and colleague handoff. They
show different timings and intervening subject choices. The
local scope does not require a demonstrated exact minimum
number of questions.

## Adjacent systems and history

The prior scene supplies the photographed clue. Later in
the same chapter the player can receive a phone, complete
a distinct Review and travel to the police station. Those
actions are outside this interview packet.

## Normalised genome

- Action: ACT-107.
- System Behaviour: SYS-1280, SYS-2105.
- Constraint: none.
- Information: INF-393, INF-676.
- Objective: OBJ-335.
- Time: TIM-002.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `774` (`GAME-0001`–`GAME-0774`).
- Exact genome matches: none.
- Tied near matches: `GAME-0624` — Paradise Killer (`4 / 10 = 0.400000`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Paradise Killer (GAME-0624)](../m-r/paradise-killer.md) | ACT-107, INF-393, OBJ-335, TIM-002 | Both opening briefings transfer facts to a retained case interface and return investigative control. Paradise Killer includes local traversal and distinct reference and incident records. Emio instead layers repeated subject choices and local reflection into the first office exchange. | Near, `0.400000`. |

## Taxonomy impact

Reuse the operational dialogue, retained inquiry, case notebook,
opening briefing and self-paced choice rules. Admit the distinct
repeat-subject progression and contextual reasoning prompt.
See [TAXONOMY_CHANGE_517](../../../research/taxonomy-changes/TAXONOMY_CHANGE_517.md).

## Negative results

- Selecting Think does not by itself register the case dossier
  in the early English trace.
- Opening the dossier reads previously recorded information.
  It does not require copying old testimony by hand.
- Neither witness establishes a universal order of all options,
  a hidden elapsed-time limit or a verdict within this scope.

## Delta summary

Add the original commercial Switch office interview from
the first questions to the notebook and Ayumi handoff.

## New facts

- A subject already encountered can still provide new details.
- Think responds to the stage of the inquiry.
- The notebook automatically records important testimony and
  lets the player inspect it separately.

## New genes

SYS-2105 and INF-676.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

One system behaviour and one information rule. See
[TAXONOMY_CHANGE_517](../../../research/taxonomy-changes/TAXONOMY_CHANGE_517.md).

## New questions

On an isolated commercial build, compare opening the notebook
with attempting to leave the interaction immediately. Record
what is required and which repeated subject choices are equivalent.

## Next recommended game

Continue Selection 069 with Amnesia: The Bunker on Xbox Series X|S.

## Why this game

The active conversation develops even when visible subject
labels recur. The independent record preserves the evidence
the player needs to ask a more specific next question.

## Review status

Reviewed 2026-11-27. The publisher material and full-play
captures support the bounded sequence. A local Switch run
and exact installed binary remain unverified.
