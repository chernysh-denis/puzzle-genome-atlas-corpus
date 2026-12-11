---
game_id: GAME-0890
slug: cubivore-survival-of-the-fittest
game_title: "Cubivore: Survival of the Fittest"
analysis_status: reviewed
reviewed: 2026-12-06
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-494
    - ACT-1051
  system:
    - SYS-215
    - SYS-2297
  constraint:
    - CON-956
  information:
    - INF-179
    - INF-766
  objective:
    - OBJ-433
  time:
    - TIM-003
---

# Game: Cubivore: Survival of the Fittest — first Colormeat hunt

Use the canonical [vocabulary, genome signature and comparison
rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary). Parameters describe
gene instances without entering the signature.

## Analysis scope

- Version / ruleset: North American English GameCube retail edition, Atlus
  U.S.A., disc product DOL-GCVE-USA (2002). The footage identifies the NTSC
  GameCube release and shows the English presentation. The hardware and
  exact revision used to record it are unverified.
- Structured analysis target: PLAT-NINTENDO-GAMECUBE, one-flap Mighty Mite's
  first Colormeat hunt in Paw Dunes.
- Primary decision loop: approach the yellow prey, hold L to lock on and
  pounce with A. Judge the new distance and the prey's remaining Stomach
  points before the next approach. Once the prey is down, lock back on and
  bite with A. Hold the Control Stick downward while attached to tear off and
  eat its yellow flap. Read the new body form and mutation count.
- Entry and exit: start where the first yellow opponent is introduced beyond
  the toadstool practice area. End after Tirejack Pale and the first mutation
  count are visible, before engaging the next coloured opponent.
- Included: live movement, lock and attack, separate depletion and bite,
  sustained pull, transfer of coloured meat into the current body and visible
  first-form credit. The hunter starts with one uncoloured flap and ends with
  one yellow flap.
- Excluded: the earlier training and pickups; exact range, damage and recovery
  formulas; deliberate escape or loss of a flap; subsequent colours and
  multi-flap recipes; bosses, Raw-Meat abilities, offspring and EZ-Mutation;
  stage clear and the final mutation requirement.
- Potential scoped modules: test the downed prey's recovery and bite escape or
  follow a two-flap colour sequence in a separate packet.
- Direct-play status: no independent GameCube or emulator session. Frames of
  the attributed walkthrough were inspected in the background without audio.
  The US manual establishes controls and the Japanese publisher materials
  corroborate the shared hunt and colour boundaries.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| CUB-001 | Atlus published the English North American GameCube edition in November 2002. | Confirmed | Corroborated | High | P1, P2, S1, W1 00:00–00:59 |
| CUB-002 | Hold L to lock onto eligible prey and use A to pounce. The opening hunt shows a range prompt and the target's Stomach falling from 2/2 through 1/2 to 0/2. | Observation | Corroborated | High | P1 pp. 12–13, W1 06:16–06:25 |
| CUB-003 | Depleting the target opens a separate approaching, relocking and biting step. While the bite holds, downward Control Stick input pulls the flap off. The capture shows an attached bite before Colormeat is awarded. | Observation | Corroborated | High | P1 pp. 12–14, P3, W1 06:23–06:34 |
| CUB-004 | The plain single-flap body incorporates the prey's pale-yellow Colormeat and settles into the active Tirejack Pale form. The mutation count displays 1. | Observation | Corroborated | High | P1 pp. 17–19, P4, W1 06:27–06:44, S2 § CV5.1 |
| CUB-005 | The new body is playable in the same field. The following HUD shows Stomach 10/10 after 8/8 at hunt entry. The recording does not isolate the respective contributions of food and body form to the change in maximum. | Observation | Direct | Medium | P1 pp. 12 and 30, W1 06:21, 06:44–06:48 |

## Basic data

- Release / origin: Saru Brunei's game, licensed to and released in the US by
  Atlus U.S.A. The release catalogue records November 5, 2002.
- Mechanical family: FAM-003. The sequence converts a bounded body-colour
  configuration into a reachable playable form.
- Primary sources checked December 6, 2026:
  - **P1:** [North American Atlus instruction booklet](https://www.notice-facile.com/en/manual/2741079/nintendo%2Bcubivore),
    Game Screen, Hunting and Being Hunted, Life Forms and Mutation. The
    printed copyright line identifies the US edition.
  - **P2:** [Atlus US announcement reproduced by Nintendo World Report](https://www.nintendoworldreport.com/news/7616/atlus-brings-animal-leader-stateside),
    contemporary Nintendo GameCube launch and release region.
  - **P3:** [Nintendo's original hunting explanation](https://www.nintendo.co.jp/ngc/gdbj/howto/karu/index.html),
    corroboration for the staged attack, bite and pull in the Japanese edition.
  - **P4:** [Nintendo's original colour and mutation explanation](https://www.nintendo.co.jp/ngc/gdbj/howto/hentai/index.html),
    corroboration of colour acquisition into body flaps. Multi-flap cases
    shown there remain outside this analysis.
- Witness:
  - **W1:** [LongplayArchive, NTSC GameCube release](https://www.youtube.com/watch?v=HkAMtj-o0HI&t=363s),
    one recorded opening hunt. Follow the first yellow prey tutorial at
    06:03–06:44, then verify mobile control as Tirejack Pale at 06:44–06:48.
- Secondary sources:
  - **S1:** [GameFAQs release record](https://gamefaqs.gamespot.com/gamecube/533283-cubivore-survival-of-the-fittest/data),
    US disc identifier and date.
  - **S2:** [Matthew McIntyre's walkthrough](https://www.supercheats.com/gamecube/walkthroughs/cubivore-walkthrough01.txt),
    CV2 Hunting and CV5.1 Paw Dunes for the opening Tirejack.
- Claim IDs: CUB-001–CUB-005.

## Mechanical decomposition

### Action Genes

- ACT-008: directly walk or hop into range in the ravine. The player can
  reposition after the initial pounce without losing the episode (CUB-002).
- ACT-494: hold L to acquire a reachable target and commit A toward that
  retained target. Use the ordinary jump outside the locked action context
  (CUB-002).
- ACT-1051: bite the downed prey, then hold a downward stick input while
  the avatar remains attached. This commits the tear separately from both
  the prior pounce and the bite that establishes the hold (CUB-003).

### System Behaviour Genes

- SYS-215: resolve directly commanded pounces against the moving opponent and
  debit its Stomach. The target remains in the field when Stomach reaches
  zero, leaving a follow-up in the same encounter (CUB-002, CUB-003).
- SYS-2297: consume the torn flap and place its colour in the hunter's body.
  The sole flap supplies the required pale yellow. The active body changes
  from Mighty Mite No Color to Tirejack Pale and play continues (CUB-004, CUB-005).

### Constraint Genes

- CON-956: ordinary bite acquisition requires this target's depleted Stomach,
  a reachable downed body and renewed lock. Pulling further requires the
  established bite. The advanced running harvest is excluded (CUB-003).

### Information Genes

- INF-179: the field shows the hunter, the moving prey, distance, ledges and
  local movement options while choosing an approach (CUB-002).
- INF-766: the active form name and flap colours in the HUD identify the
  hunter's composition. The selected prey has its own Stomach readout.
  Together with the mutation result, they distinguish an attack that changes
  the prey's state from a completed change of the hunter's form (CUB-002–CUB-005).

### Objective Genes

- OBJ-433: acquire and register the first distinct body form through the
  ordinary prey-colour transfer. The tutorial result credits the mutation
  while the larger stage remains open (CUB-004, CUB-005).

### Time Genes

- TIM-003: position and attack while the opponent moves and the contact
  opportunity changes. The trace shows that the player reacquires approach
  distance between pounces during live play (CUB-002, CUB-003).

## Reproducible transitions

| Before | Action | Resolved state | Evidence |
| --- | --- | --- | --- |
| Uncoloured Mighty Mite and one pale-yellow prey in the ravine | Approach and enter lock range with L held | The prey is selected and its initial Stomach reads 2/2 | CUB-002 |
| Prey selected, Stomach still positive | Pounce with A, close again as needed and pounce a second time | Hits take the selected Stomach through 1/2 to 0/2, leaving the prey down in the field | CUB-002, CUB-003 |
| Prey down with yellow flap still attached | Move close, lock on again and press A | The hunter visibly holds the yellow flap in its mouth | CUB-003 |
| Both bodies remain present and the bite is attached | Hold the Control Stick downward | The yellow flap is removed and Colormeat is credited | CUB-003, CUB-004 |
| Colormeat incorporated into the hunter's one flap | Let the result settle and resume movement | Tirejack Pale and the first mutation are displayed. The new form moves in the same field before the next hunt | CUB-004, CUB-005 |

## Strategic and experiential structure

The first pounce changes the opponent's available state. The next choice
is whether the hunter can get close for a bite and hold the pull long enough
to take the flap. The prey's colour is a reason to hunt it because the
consumed material supplies the next actively controlled form. The player can
read the prey's remaining vitality and the hunter's new composition separately.

## Replay and variation

The documented first hunt uses an uncoloured single-flap starting body.
Attack angles and intervening approach moves can vary. The witnessed two hits
and the observed change from 8/8 to 10/10 describe this example only. Exact
control timing and pursuit or exit alternatives have not been measured.

## Adjacent systems and history

[Spore's Cell Stage](../s-z/spore.md) can unlock body parts through collected
markers for a later editor visit. Here the captured colour enters the active
body immediately during the ordinary hunt. A subsequent generation change
is a separate system outside this packet.

## Normalised genome

- Action: ACT-008, ACT-494, ACT-1051.
- System Behaviour: SYS-215, SYS-2297.
- Constraint: CON-956.
- Information: INF-179, INF-766.
- Objective: OBJ-433.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `889` (`GAME-0001`–`GAME-0889`).
- Exact genome matches: none.
- Tied near matches: `GAME-0818` — Minecraft Dungeons II (`4 / 15 = 0.266667`).
- Supported combination subsets: none.
- Scan date: 2026-12-06.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Minecraft Dungeons II (GAME-0818)](../m-r/minecraft-dungeons-ii.md) | ACT-008, INF-179, SYS-215, TIM-003 | Both let the player approach visible moving enemies and attack in real time. In the compared camp, enemies are removed by ordinary strikes or bow shots and fighting clears access to the later gate interaction. The downed Tirejack retains a biteable flap, and a separate pull changes the hunter's active body by transferring its colour. | Near, `0.266667`. |

## Taxonomy impact

Reuse five genes and add five bounded genes. Distinguish the continuous
pull, its precondition, the colour transfer, visible state and the credited
first form. Earlier signatures retain their existing definitions.

## Negative results

- Stomach depletion alone does not transfer the colour or award a mutation.
- Here one flap changes colour without increasing the number of flaps.
- Ordinary Colormeat confers no boss Raw-Meat ability in the observed packet.
- The video and manual do not determine a universal hit count, exact
  lock radius, or the downed opponent's time to recover.

## Delta summary

The opening hunt is a two-phase encounter whose second phase moves one colour
from the target into a new playable form. The scoped outcome is a mutation
rather than a stage clear.

## New facts

The English tutorial first shows an uncoloured Mighty Mite with eight
Stomach points, a wounded yellow opponent and then an attached bite.
The tear is followed by Colormeat feedback, Tirejack Pale and one mutation.

## New genes

- ACT-1051 — Tear a bitten flap by sustaining a directional pull.
- SYS-2297 — Incorporate eaten flap colour into the active body form.
- CON-956 — Gate an ordinary prey bite on a reachable depleted target.
- INF-766 — Expose prey vitality and the hunter's form and flap colours.
- OBJ-433 — Register a first playable form obtained by eating a prey flap.

## New combinations

None. No previously verified proper subset is supported by this genome.

## Taxonomy changes

[Taxonomy Change 628](../../../research/taxonomy-changes/TAXONOMY_CHANGE_628.md)
records the five additions and the rejected adjacent fits.

## Follow-up

Compare ordinary hunting with a witnessed escape before the pull and with
two different coloured flaps. A second unit would need to review recovery
rules, colour assignment order and form matching independently.

## Next recommended game

`GAME-0891` — The Operator on commercial Windows.
