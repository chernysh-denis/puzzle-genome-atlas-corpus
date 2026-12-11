---
game_id: GAME-0911
slug: shadowrun
game_title: Shadowrun
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-107
    - ACT-232
  system:
    - SYS-2333
  constraint:
    - CON-970
  information:
    - INF-786
  objective:
    - OBJ-444
  time:
    - TIM-002
---

# Game: Shadowrun — Tenth Street keyword inquiry

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Learn a subject outside the morgue, take it to the Grim Reaper Club
and follow up on the manager's answer.

## Analysis scope

- Version / ruleset: original English-language North American
  Super Nintendo release of 1993, published by Data East USA.
  The recordings identify their editions as NTSC and US. The precise
  cartridge revisions and reproduction hardware are unverified.
- Structured analysis target: `PLAT-SUPER-NINTENDO`, from the first
  red-haired witness to the manager's Shadowrunners reply at Grim Reaper Club.
- Primary decision loop: listen for a marked term, open the learned
  vocabulary at an eligible speaker, and choose the question whose
  answer will supply a useful successor.
- Entry and exit: begin when Jake meets the red-haired witness
  outside the morgue. End after selecting Shadowrunners at the club
  manager and receiving his follow-up on armed help.
- Included: local movement and choice of speaker, Talk versus
  Ask about, marked words, automatically acquired terms, reuse
  across conversations, held vocabulary and untimed menu choices.
- Excluded: the separate torn paper and equipment clues inside
  the morgue, combat and growth during traversal, companion contracts,
  the later ticket-and-morgue route to The Cage, the Matrix, and the
  distinct Sega Genesis adaptation. No claim about the shortest route.
- Potential scoped module: follow Tickets to Grinder through the
  social eligibility and physical access conditions at the morgue and club.
- Direct-play status: no independent SNES session. Checked silent
  background frames against the printed manual and independent routes.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SRN-001 | The North American Data East release is the 1993 Beam Software SNES game. | Confirmed | Corroborated | High | P1, S1, S2 |
| SRN-002 | The first witness warns Jake about the hitmen. Talk adds firearms. Ask about then lists Firearms and HitMen. | Observation | Corroborated | High | W1 03:31–03:46; W2 04:06–04:27; P1 |
| SRN-003 | Marked words are automatically retained. Ask about allows a selection from the alphabetically ordered vocabulary. Talk supplies a general line without submitting a word. | Confirmed | Corroborated | High | P1 pp. 29–30; W1 03:36–03:51 and 24:58–25:10 |
| SRN-004 | HitMen gets a warning from the witness. The manager recommends Shadowrunners in response to the same term and the new word becomes selectable beside older entries. | Observation | Corroborated | High | W1 03:42–03:51 and 25:02–25:10; S3, S4 |
| SRN-005 | Selecting Shadowrunners at the manager gives a follow-up about armed help and returns to the dialogue commands. The sampled menu has no visible countdown or forced selection. | Observation | Corroborated | High | W1 25:09–25:16; P1 pp. 29–30 |

## Basic data

- Release / origin: Beam Software and Data East USA, 1993.
- Platform: original North American Super Nintendo Entertainment System.
- Mechanical family: `FAM-012`, for gathering and reusing authored facts.
- Primary sources:
  - **P1** [Data East SNES manual, transcription](https://www.world-of-nintendo.com/manuals/super_nes/shadowrun.shtml),
    pp. 8–9 and 29–30. [Manual scan index](https://sneslab.net/wiki/Manual_Quick_Links/Shadowrun).
  - **W1** [NTSC capture](https://www.youtube.com/watch?v=5MxTR7I8yyU&t=207s),
    including the manager exchange starting at 24:55.
  - **W2** [World of Longplays US SNES capture](https://www.youtube.com/watch?v=mhDqSSONgXA&t=243s),
    independent opening encounter with the witness.
- Secondary sources:
  - **S1** [MobyGames release record](https://www.mobygames.com/game/8662/shadowrun/releases/),
    North American Data East edition and other releases.
  - **S2** [SNES Central cartridge documentation](https://snescentral.com/article.php?id=0604),
    North American board and product identity.
  - **S3** [RPGClassics SNES walkthrough](https://shrines.rpgclassics.com/snes/shadowrun/walkthrough.shtml),
    two local speakers and the Hitmen inquiry.
  - **S4** [GameFAQs SNES walkthrough](https://gamefaqs.gamespot.com/snes/588651-shadowrun/faqs/38833),
    route and list of reusable questions.
- Claim IDs: SRN-001–SRN-005.

## Mechanical decomposition

### Action Genes

- `ACT-008`: walk between the witness and the club manager.
- `ACT-107`: get an actionable word through dialogue.
- `ACT-232`: choose the authored topic to submit to the current speaker.
- Claim IDs: SRN-002–SRN-005.

### System Behaviour Genes

- `SYS-2333`: retain a marked word as a dialogue input at other speakers.
- Claim IDs: SRN-002–SRN-004.

### Constraint Genes

- `CON-970`: Ask about only accepts words already learned.
- Claim IDs: SRN-003–SRN-005.

### Information Genes

- `INF-786`: marked terms in speech and the currently known word list.
- Claim IDs: SRN-002–SRN-005.

### Objective Genes

- `OBJ-444`: use the first witness's term to get and test a successor
  topic at the second speaker.
- Claim IDs: SRN-004–SRN-005.

### Time Genes

- `TIM-002`: the sampled dialogue selects discrete choices at the
  player's pace. This does not apply to the hostile street simulation.
- Claim IDs: SRN-003 and SRN-005.

## Reproducible transitions

| Before | Input or event | Observed result | Claims |
| --- | --- | --- | --- |
| Jake meets the witness outside the morgue | Receive the greeting and select Talk | HitMen and Firearms are exposed. Both are available in Ask about | SRN-002–SRN-003 |
| The witness is still speaking | Select HitMen | He warns Jake about the attackers and returns to the dialogue commands | SRN-004 |
| Jake has moved to Grim Reaper Club | Address the Club Manager and open Ask about | HitMen is still selectable. Shadowrunners is absent before the manager's answer | SRN-003–SRN-004 |
| The manager's vocabulary menu is open | Select HitMen and reopen Ask about | The manager recommends Shadowrunners, which joins the earlier terms | SRN-004 |
| Shadowrunners is available | Select the new term | The manager explains how they can help and waits at the dialogue commands | SRN-005 |

## Strategic and experiential structure

Learning a term gives Jake another possible question. It does not
show who can give a useful answer. The witness warns of danger,
whereas the manager suggests armed help. Checking the vocabulary
again reveals which part of the reply can be acted on.

## Replay and variation

- Start a fresh North American game. Compare the witness's greeting,
  his Talk line and the words shown in Ask about.
- Use HitMen at the witness and the manager. Compare the manager's
  topic list before and after the reply and select the new word.
- Check that older terms remain available after the follow-up.
  Recruiting and paying companions are separate later decisions.

## Adjacent systems and history

The nearby torn paper is a physical item. Inspecting it in W1 shows
a warehouse reference that is absent from the first Ask about list.
A readable noun is not necessarily a selectable topic. The Genesis
release shares the licence but is a separate adaptation.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-107, ACT-232 | Reach the contact, learn a fact and choose a query |
| System Behaviour | SYS-2333 | Retain the marked spoken topic across speakers |
| Constraint | CON-970 | Only known vocabulary is selectable |
| Information | INF-786 | Mark spoken terms and list current questions |
| Objective | OBJ-444 | Learn and test a successor question with a second speaker |
| Time | TIM-002 | Player-paced dialogue choices |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `910` (`GAME-0001`–`GAME-0910`).
- Exact genome matches: none.
- Tied near matches: `GAME-0624` — Paradise Killer (`3 / 12 = 0.250000`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Paradise Killer (GAME-0624)](../m-r/paradise-killer.md) | ACT-008, ACT-107, TIM-002 | Both use movement and self-paced exchanges to gather actionable facts. Paradise Killer seeds a dated case record and a physical reference sample. Shadowrun makes the learned term a portable question and expands that list through the reply. | Near, `0.250000`. |

## Taxonomy impact

Reuse four active genes and admit four. No earlier signature changes.

## Negative results

- `SYS-1559` is triggered by inspecting an eligible evidence detail.
  Here the operative terms come from dialogue.
- `SYS-1280` registers a retained note or destination. This evidence
  shows selectable terms without a record of the full line or its source.
- `CON-093` constrains case-local answer slots. This trace has no
  sentence blanks or deduction judged as a submitted answer.
- `SYS-2105` requires that a repeated label change its reply as the
  inquiry advances. This comparison uses different people.
- No inference about the fastest route or how every speaker
  answers every available word.

## Delta summary

A word gained through conversation becomes an input at another speaker,
who can return a successor that enters the same vocabulary.

## New facts

- [Observation | Corroborated | High] HitMen stays selectable when
  Jake moves between the witness and the manager (SRN-002–SRN-004).
- [Observation | Corroborated | High] The manager adds Shadowrunners
  before Jake asks the follow-up (SRN-004–SRN-005).

## New genes

- [Observation | Corroborated | High] SYS-2333, CON-970, INF-786 and OBJ-444.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 649](../../../research/taxonomy-changes/TAXONOMY_CHANGE_649.md).

## New questions

- What condition unlocks the cabinet when Jake asks about Grinder?
- Does a saved game always retain the exact vocabulary at this point?

## Next recommended game

- [Hypothesis | Limited | Medium] Spin Rhythm XD on PlayStation 5.
- Optimisation criterion: continue Selection 085 with one music track.
- Expected information gain: isolate chart timing, wheel alignment,
  input edges and settlement on the same track.
- Backlog impact: continue the approved order.

## Why this game

- [Hypothesis | Limited | Medium] The opening makes questions portable
  across speakers and gives them an observable effect on what can be asked.
