---
game_id: GAME-0924
slug: card-shark
game_title: "Card Shark"
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-448
    - ACT-1082
  system:
    - SYS-2348
    - SYS-2349
  constraint: []
  information:
    - INF-795
    - INF-796
  objective:
    - OBJ-452
  time:
    - TIM-003
---

# Game: Card Shark — The Bottle of Cahors

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Read the opponent's most common suit while serving wine.
Stop the pour, signal the suit with a wipe and check the
first live round against the opponent's mounting suspicion.

## Analysis scope

- Version / ruleset: Card Shark full commercial English macOS
  release on Steam, released 2 June 2022. Solo story using the
  opening lesson and one ordinary live execution, with no skip.
- Structured analysis target: `PLAT-MACOS`. The Bottle of Cahors
  in the opening tavern, from practice with the Comte de
  Saint-Germain to one settled table round.
- Primary decision loop: control the pour while identifying the
  suit that appears most often in the briefly visible hand.
  End the pour without overflowing the glass, retain the suit
  after the hand leaves view, then commit the corresponding
  wiping motion before the growing suspicion prevents the trick.
- Entry and exit: start when the Comte offers the first suit
  signal lesson after the initial service. Practise the pour and
  signals, then begin the evening table's first live instance.
  Stop at the first completed round's result, with Round Won in
  the release-day trace, or at rejection of that round if exposed.
- Included: the controlled pour, the limited reveal of the
  opponent's hand, four wiping patterns, feedback during the
  wipe, release as a separate commitment, and the first live
  suspicion and settlement state.
- Excluded: counting hands tied for most frequent suit, later
  signals by quantity or rank, other opponents and live rounds,
  escalating stakes, tutorial skip settings, exact numerical
  suspicion rates, the scripted confrontation after the round,
  and prerelease demos as the target.
- Potential scoped module: measure the same live round at two
  difficulty settings and test the effect of a controlled late
  release on suspicion and the round separately.
- Direct-play status: no independent macOS or controller session.
  The Steam product establishes the native macOS target. Release-day
  PC and a second full-release recording were inspected as
  silent stills for the shared base-game sequence. Their Mac
  hardware, exact build identifiers, bindings and exact meter
  values were not verified. Contemporary play reports and Nerial's
  guidance corroborate the suspicion rule.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| CS-001 | The Steam full game launched on 2 June 2022 and lists native macOS support. The Bottle of Cahors is taught before its live execution in the opening tavern. | Confirmed | Corroborated | High | P1, S1, W1 3:15–5:50, W2 3:35–6:30 |
| CS-002 | While the server pours, the angle reveals the opponent's card faces. The player must identify the most frequent suit while controlling the rising wine level. Stopping the pour and signalling are distinct phases. | Confirmed | Corroborated | High | S1, S2, W1 4:40–5:13 and 6:20–6:39, W2 6:50–7:10 |
| CS-003 | The wiping lesson teaches clockwise for hearts, counter-clockwise for spades, vertical for diamonds and horizontal for clubs. During a held wipe the detected suit can change with the motion. Releasing commits the detected signal for the Comte. | Confirmed | Corroborated | High | S1–S3, W1 3:19–4:09, W2 4:09–5:32 |
| CS-004 | The live table exposes a suspicion gauge independent of the currently recognised wipe. Taking too long or mishandling the service increases the risk of exposure. The buildup rate depends on difficulty, and filling the gauge can expose the trick. | Confirmed | Corroborated | High | P2, S2, S4, W2 6:39–7:30 |
| CS-005 | The player supplies information while the Comte plays the round. The launch-day trace proceeds from the pour and signal to a displayed Round Won. This establishes success for that round with no exposure before settlement, not an exact suspicion value or the later story outcome. | Observation | Corroborated | High | S1, W1 6:20–7:22, W2 6:50–7:30 |

## Basic data

- Release / origin: Nerial and Devolver Digital. Original commercial
  macOS release via Steam, 2 June 2022.
- Mechanical family: `FAM-010`, real-time system pressure.
  Keep the serving action credible while extracting usable information
  and sending it before the opponent's suspicion fills.
- Primary sources:
  - **P1** [Steam commercial release and macOS requirements](https://store.steampowered.com/app/1371720/Card_Shark/),
    product 1371720, release date and platforms.
  - **P2** [Nerial's game announcements and tips](https://steamcommunity.com/app/1371720/allnews/),
    29 November 2022 entry on practice, hints and difficulty-dependent
    buildup. The June patch notes distinguish a later wine-pour issue
    in a different venue from the opening observations.
  - **W1** [Release-day full PC capture](https://www.youtube.com/watch?v=V3TGzECfF4o&t=195s),
    first tavern training and the first Round Won display around 7:10.
  - **W2** [Independent full-release Chapter 1 capture](https://www.youtube.com/watch?v=GAhOjxLPLt0&t=220s),
    posted 4 June 2022. Confirms the practice sequence and shows the
    live suspicion tutorial over the opening table.
- Secondary sources:
  - **S1** [PC Gamer's review](https://www.pcgamer.com/card-shark-review/),
    identifies the first trick, suit plurality and the later variants.
  - **S2** [God is a Geek review](https://godisageek.com/reviews/card-shark-review/),
    covers the pour-versus-look conflict and the live suspicion gauge.
  - **S3** [Nintendo Insider review](https://www.nintendo-insider.com/card-shark-review/),
    describes the four signal mappings. Only the shared logical motions
    are used here. Its controller bindings are Switch-specific.
  - **S4** [Launch-day Phenixx review](https://web.phenixxgaming.com/2022/06/02/card-shark-switch-review/),
    distinguishes suspicion buildup from a completed trick under the
    ordinary rules.
- Claim IDs: CS-001–CS-005.

## Mechanical decomposition

### Action Genes

- `ACT-448`: keep pouring while the glass fills and end
  the input at the intended level. Lingering to read the
  opponent's hand can put the level over the rim.
- `ACT-1082`: move the held cloth in the signal pattern
  selected from the hand, then release to send the result.
- Claim IDs: CS-002–CS-003.

### System Behaviour Genes

- `SYS-2348`: interpret the live cloth motion as one of the
  four signals and commit the selected suit at release.
- `SYS-2349`: advance suspicion on the live table before
  the round settles. Delay and conspicuous service increase
  exposure independently of which suit was observed.
- Claim IDs: CS-003–CS-005.

### Constraint Genes

- None admitted separately. Vessel level, the observing window
  and suspicion limit are parameters of the pour and exposure rules.
- Claim IDs: CS-002–CS-004.

### Information Genes

- `INF-795`: the pour simultaneously exposes the liquid level
  and the held card faces for a limited viewing window.
- `INF-796`: the recognised signal and the opponent's suspicion
  are separate feedback channels, with a separate round result.
- Claim IDs: CS-002–CS-005.

### Objective Genes

- `OBJ-452`: pass the observed most frequent suit under the
  cover action and reach a won round before suspicion exposes it.
- Claim IDs: CS-002–CS-005.

### Time Genes

- `TIM-003`: wine level and live suspicion continue to
  change while the player samples information and moves the cloth.
- Claim IDs: CS-002, CS-004.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| The Comte is still teaching the trick | Practise pouring and demonstrate the wiping patterns | Recognised suit feedback can be read before playing for a live result | CS-001–CS-003 |
| The server is beside the opponent with the glass ready | Start pouring and inspect the newly exposed faces | The glass fills while the player identifies the most frequent suit | CS-002 |
| One suit has been identified and the level approaches the target | End the pour | The player can continue to the wipe without overflowing the glass | CS-002 |
| The wipe is still held | Change from a vertical pattern to a horizontal one before release | The recognised suit can change from diamonds to clubs while the signal remains pending | CS-003 |
| The current wipe displays the observed suit | Release without letting suspicion fill | The Comte can act on the sign. The sampled first live round reaches Round Won | CS-003–CS-005 |
| The table is in a live action window | Delay or make a conspicuous serving error | Suspicion can rise separately from signal accuracy and can ultimately expose the trick | CS-004 |

## Strategic and experiential structure

Looking for more certainty consumes time that also changes the
glass level and the opponent's suspicion. Reading the cards does
not select a suit automatically. The player has to retain the
plurality and send it in a different action. The recognition
feedback can correct the wiping motion before release, while the
separate suspicion gauge limits time for corrections.

## Replay and variation

Repeat the Comte's introduction in the first tavern. Practise the
four signals, then use the first evening pour. Select a hand
with a single most frequent suit for comparison. The taught
clockwise, counter-clockwise, vertical and horizontal signals
represent hearts, spades, diamonds and clubs respectively. Record
where the shown suit first agrees with the observed hand and
whether the round settles before exposure. The sampled success
does not prove the same timing allowance at another difficulty.

## Adjacent systems and history

Later wine variants add the number or rank of cards as distinct
information. Nothing in the current round requires supplying
those. Practice, the repeated live trick and the tavern's later
story scene are separate boundaries. Version-specific hints and
later changes to other venues are outside the scope.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-448, ACT-1082 | Control the pour and perform a held wiping signal |
| System Behaviour | SYS-2348, SYS-2349 | Recognise and commit the suit while suspicion advances separately |
| Constraint | — | No independent restriction isolated |
| Information | INF-795, INF-796 | Read cards and wine level, then watch sign and suspicion separately |
| Objective | OBJ-452 | Settle a won round through an accurate covert signal before exposure |
| Time | TIM-003 | Observe and signal under the running state |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `923` (`GAME-0001`–`GAME-0923`).
- Exact genome matches: none.
- Tied near matches: `GAME-0278` — DAVE THE DIVER (`2 / 24 = 0.083333`); `GAME-0391` — Uncharted 2: Among Thieves (`1 / 12 = 0.083333`); `GAME-0833` — UNBEATABLE (`1 / 12 = 0.083333`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [DAVE THE DIVER (GAME-0278)](../a-f/dave-the-diver.md) | ACT-448, TIM-003 | Both require stopping a live pour at a useful level. DAVE THE DIVER's restaurant tutorial evaluates the drink as a service output. Card Shark also uses the pour as the window for reading an opponent's hand before a distinct signal. | Near, `0.083333`. |
| [Uncharted 2: Among Thieves (GAME-0391)](../s-z/uncharted-2-among-thieves.md) | TIM-003 | Both let the player act while a live state advances. The train escape loses handholds along a physical route and ends at the cliff. The tavern instead pressures a memory and communication task through suspicion. | Near, `0.083333`. |
| [UNBEATABLE (GAME-0833)](../s-z/unbeatable.md) | TIM-003 | Both resolve inputs against a changing live field. UNBEATABLE judges a note's height and attack timing. Card Shark selects a signal from an opponent's briefly visible hand and judges the round separately. | Near, `0.083333`. |

## Taxonomy impact

- Add `ACT-1082`, `SYS-2348`, `SYS-2349`, `INF-795`,
  `INF-796` and `OBJ-452`. See
  [Taxonomy Change 661](../../../research/taxonomy-changes/TAXONOMY_CHANGE_661.md).
- Two existing genes reused. Existing signatures and combinations are unchanged.

## Negative results

- `ACT-572` applies a touch gesture to prepare food. The cloth
  movement here addresses a separate information receiver.
- `SYS-373` changes hostile detection into an active combat
  state. Table suspicion can expose the trick without establishing
  any active search or combat loop in this bounded round.
- `INF-298` exposes the direction of nearby hostile attention.
  Here the gauge reports the current opponent's overall suspicion, while
  a separate cue reports the interpreted suit.
- No verified combination is a proper subset of the scoped signature.

## Delta summary

The same continuous pour limits two observations. The player
then converts a retained majority suit into an ordinary-looking
surface gesture before the opponent notices the trick.

## New facts

- [Confirmed | Corroborated | High] Pouring and signalling are
  separate commitments, with a temporary card-reading window (CS-002–CS-003).
- [Observation | Corroborated | High] The first live result can settle
  while the opponent remains below exposure (CS-004–CS-005).

## New genes

- [Observation | Corroborated | High] ACT-1082, SYS-2348, SYS-2349,
  INF-795, INF-796 and OBJ-452.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] TAXONOMY_CHANGE_661.

## New questions

- Which hand ties have a separate accepted signal in the opening?
- How much of the live cue can be revised after an incomplete circle?

## Next recommended game

- No additional subject has been accepted for this expansion.
  Selections 085 and 086 end at GAME-0924.

## Why this game

- [Hypothesis | Limited | Medium] Pouring, reading and covert
  communication expose three decisions inside a single round.
