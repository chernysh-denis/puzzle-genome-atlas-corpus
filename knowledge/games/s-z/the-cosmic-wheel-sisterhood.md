---
game_id: GAME-0766
slug: the-cosmic-wheel-sisterhood
game_title: "The Cosmic Wheel Sisterhood"
analysis_status: reviewed
reviewed: 2026-11-27
combination_ids: []
gene_ids:
  action:
    - ACT-232
    - ACT-961
    - ACT-962
    - ACT-963
  system:
    - SYS-2083
    - SYS-2084
  constraint:
    - CON-909
  information:
    - INF-002
    - INF-117
  objective: []
  time:
    - TIM-002
---

# The Cosmic Wheel Sisterhood

## Analysis scope

- Version / ruleset: English commercial Nintendo Switch eShop base
  game, released 16 August 2023. Opening Lessons sequence from
  selecting components for the first divination card to the
  accepted interpretation of the first question in Ábramar's
  practice reading. The released Switch account and creator interview
  establish the shared rules. Detailed transitions come from separate
  full-release PC recordings, identified as such. No exact Switch
  installation or input behaviour was inspected.
- Structured analysis target: `PLAT-NINTENDO-SWITCH`. See the
  [platform metadata](../../platforms/games.json).
- Entry: Fortuna has opened the creation lesson and the first
  Sphere catalogue. The game shows a budget in elemental energy and
  authored component costs. The prior summoning dialogue is outside
  the boundary.
- Primary decision loop: select a Sphere, an Arcane and a Symbol
  that fit the remaining typed energy. Arrange the supplied images
  and finish the card. After the intervening tutorial and further
  deck construction, reveal a card and assign it to the current
  question. Inspect offered readings and their elemental values,
  then commit one interpretation to speak it and receive its grant.
- Positive exit: `Read` commits the selected interpretation for
  the first occupied question and Ábramar responds. The witnessed
  questions and chosen lines differ. No exact minimum deck size
  or count of available interpretations is inferred.
- Negative branch: a component whose price exceeds the available
  energy in a required element cannot be selected. High stock in
  another element does not satisfy that cost. A composed card
  left unfinished has not been registered in the deck. The
  offered interpretations are not arbitrary player-authored text.
- Included: typed part choice, artwork editing, card retention
  for the draw, hidden draw identity, question assignment,
  contextual choices, accepted reading and spendable reward.
- Excluded: the prior summoning, separate terms of the pact,
  later questions and visitors, refunds from destroying a card,
  library progression, political branches, final fates, demos,
  exact randomisation and Switch-specific gestures.
- Direct-play status: no personal Switch execution or controller
  input. Reviewed release documents, a firsthand Switch account,
  the creators' explanation and silent background frames from two
  recordings of the released PC game.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| CWS-001 | Devolver Digital released Deconstructeam's full Switch and PC game on 16 August 2023. The Switch account reports the same elemental crafting, hidden draws, category assignment and interpretive rewards. | Confirmed | Corroborated | High | P1; P2; W1 |
| CWS-002 | The editor requests one Sphere, one Arcane and one Symbol in order. The displayed typed energy costs can prevent selection. Eligible parts supply the material for the card. | Observation | Corroborated | High | W1; W2 creation; W3 14:58–19:56 |
| CWS-003 | The composite layout is separately editable. Finish retains a card with a legend and reported meanings for the deck. Position and depth changes do not separately purchase another component class. | Observation | Corroborated | High | P3; W2 16:25–16:47; W3 19:56–23:30 |
| CWS-004 | The card identity is concealed before its random draw. After reveal the player can inspect the legend and commit Assign to the specific question. Assign starts the interpretation choice without already speaking one. | Observation | Corroborated | High | W1; W2 22:30–22:53; W3 39:10–39:33 |
| CWS-005 | The assigned card's elemental composition and the question jointly govern the offered authored interpretations. The alternatives can display different typed rewards. Read commits one line before the response and earns its reward. | Observation | Corroborated | High | P3; W1; W2 22:53–23:20; W3 39:33–41:03 |

## Basic data

- Developer: Deconstructeam. Publisher: Devolver Digital.
- Target: original Nintendo Switch download software,
  English opening campaign. See the official launch material
  and Nintendo's commercial listing.
- Mechanical family: FAM-013, since the authored parts create
  a typed card that the reading slot uses to admit interpretive choices.
- Sources checked 2026-11-27.

### Sources and limits

- P1. [Nintendo UK commercial release](https://www.nintendo.com/en-gb/Games/Nintendo-Switch-download-software/The-Cosmic-Wheel-Sisterhood-2429672.html)
  identifies the Switch product, date and card creation and divination.
- P2. [Devolver launch announcement distributed by Cosmocover](https://www.cosmocover.com/newsroom/shape-your-gate-in-the-cosmic-wheel-sisterhood-available-now/)
  confirms availability of the full game on both platforms.
- P3. [Deconstructeam design interview](https://www.gamedeveloper.com/design/how-the-cosmic-wheel-sisterhood-uses-player-crafted-tarot-cards-to-better-connect-them-to-the-story).
  Paula González distinguishes the visual collage pieces from their
  authored meanings. Jordi de Paco describes the per-slot,
  composition-dependent access to interpretations for a scene.
- W1. [Ashley Bardhan's firsthand Switch account](https://kotaku.com/cosmic-wheel-sisterhood-switch-cozy-games-steam-romance-1850780918),
  28 August 2023. It distinguishes the three components, four
  balances, hidden random draw, assignment by question and
  spendable elemental reward. It does not identify an installed
  executable or give a full timestamped tutorial trace.
- W2. [fgw, launch-day full PC recording](https://www.youtube.com/watch?v=CY7XxPUnHIg&t=1349s).
  The first crafted card, Standing Ovation, is inspected at
  16:25–16:47. At 22:29–23:20, that card is drawn and assigned to
  Desire. The player compares the reply about power with another
  about acceptance, presses Read and receives Ábramar's response.
  Only the frames and written dialogue were used.
- W3. [marsverb, post-launch opening recording](https://www.youtube.com/watch?v=5tlGr6sarJ4&t=2338s).
  The first creation runs from the Sphere list at 14:58 through
  the collage and legend near 23:00. At 39:10–41:03 the second
  crafted card, Lethargy, is drawn for Past, assigned, inspected
  and read. This records a different question and pair of
  interpretation offers from W2. It corroborates the shared
  flow without establishing binary identity with Switch.

## Mechanical decomposition

### Action Genes

- `ACT-961`: choose one available background Sphere, central Arcane
  and Symbol set from their successive catalogues. CWS-002.
- `ACT-962`: adjust the arrangement of supplied illustrations on
  the card. Changing depth, size and position is separate from
  buying the corresponding component class. CWS-003.
- `ACT-963`: commit Assign on the revealed card to occupy the
  current reading question. CWS-004.
- `ACT-232`: commit one offered interpretation with Read, changing
  the spoken line and ensuing exchange. CWS-005.

### System Behaviour Genes

- `SYS-2083`: the question and the assigned card's typed
  composition filter the authored reading options available
  after assignment. CWS-005.
- `SYS-2084`: the accepted reading grants its associated elemental
  amounts into separate spendable balances. Different offered
  readings can carry different pips. CWS-005.

### Constraint Genes

- `CON-909`: component selection checks each required type against
  the corresponding remaining elemental balance while the card
  is being assembled. CWS-002.

### Information Genes

- `INF-002`: the next random draw identity is unavailable before
  the card is revealed. The card's legend can be inspected
  once it is visible. CWS-004.
- `INF-117`: the interface displays the balances and candidate
  component costs before the corresponding commitment.
  Interpretation options show their elemental grants. CWS-002, CWS-005.

### Objective Genes

The first question's spoken interpretation and response give
the local endpoint. No puzzle grade, correct prediction predicate
or score is inferred.

### Time Genes

- `TIM-002`: the observed editor and reading allow sequential,
  self-paced deliberation and commitment. CWS-002–CWS-005.

## Reproducible transitions

| Start | Action | Result | Evidence |
| --- | --- | --- | --- |
| First Sphere screen with spendable elemental energy | Inspect a cost that requires unavailable energy | Selection remains unavailable. Browse to an affordable offer. | CWS-002 |
| Compatible Sphere, Arcane and Symbol selected | Arrange the parts and finish the card | The card is named and shows its legend and meaning set. It is available to the later deck draw. | CWS-003, CWS-004 |
| First question visible and card identity still concealed | Advance to the draw, inspect the revealed card and press Assign | The card enters the addressed slot and opens the reading alternatives. | W2 22:30–22:53; W3 39:10–39:33 |
| An occupied slot with selectable interpretations | Browse offers | Text and typed pips can differ between the available readings. | W2 22:53–23:04; W3 39:33–40:10 |
| Chosen interpretation still pending | Press Read | Fortuna speaks the committed line, the grant is associated with that reading and Ábramar responds. | W1; W2 23:04–23:20; W3 40:40–41:03 |

## Strategic and experiential structure

Crafting and reading put different decisions on opposite sides
of an uncertain draw. Before building, choose components that the
current typed balances can cover. In the editor, aesthetic choices
change the image without enabling unrestricted new elements. In
the reading, decide which offered narrative answer to give while
considering the different energy return. The draw can bring up an
earlier card instead of the one most recently made.

## Replay and variation

W2 assigns Standing Ovation to Desire. W3 assigns Lethargy to
Past. These traces show that one observed answer is not a
universal output of the opening scene. The developer interview
supports the general card-and-slot gate independently of these
two choices. They do not isolate the exact contribution of an
individual component or the distribution of draws.

## Adjacent systems and history

The first crafting scene also introduces names and legend lore.
Later deck maintenance, larger spreads and consequences of
predictions require separate scopes. The released game's
controller layout and patch parity are outside this comparison.

## Normalised genome

- Action: ACT-232, ACT-961, ACT-962, ACT-963.
- System Behaviour: SYS-2083, SYS-2084.
- Constraint: CON-909.
- Information: INF-002, INF-117.
- Objective: none separately established.
- Time: TIM-002.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `765` (`GAME-0001`–`GAME-0765`).
- Exact genome matches: none.
- Tied near matches: `GAME-0343` — The Secret of Monkey Island (`3 / 22 = 0.136364`).
- Supported combination subsets: none.
- Scan date: 2026-11-27.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [The Secret of Monkey Island (GAME-0343)](the-secret-of-monkey-island.md) | ACT-232, INF-117, TIM-002 | Both offer self-paced narrative replies and visible transaction information. Guybrush exchanges ordinary currency and items while pursuing authored trial dependencies. Fortuna assembles a permanent divination card from typed components, then the hidden draw and assigned question decide which interpretations and elemental rewards are offered. | Near, `0.136364`. |

## Taxonomy impact

Add three distinct player operations, the typed component gate,
contextual interpretation selection and the interpretation's
resource grant. Reuse four available genes. See
[TAXONOMY_CHANGE_508](../../../research/taxonomy-changes/TAXONOMY_CHANGE_508.md).

## Negative results

- An unaffordable component cannot be chosen simply because it
  appears in the catalogue.
- Revealing or assigning the card does not commit an interpretation.
- Repositioning an illustration has no demonstrated independent
  effect on the options admitted by its underlying component set.
- The exact seed, elemental weights, start-of-reading deck
  minimum, long-term narrative results and platform input parity
  are not inferred from the observed branches.

## Delta summary

Add the commercial Switch opening from the first component
choice to the first spoken, rewarded interpretation for Ábramar.

## New facts

- The same meaning-bearing card can be carried forward into
  the reading after the editable collage is finished.
- The assigned question and card define the offered
  interpretations. The chosen line also pays a typed reward.

## New genes

ACT-961, ACT-962, ACT-963, CON-909, SYS-2083 and SYS-2084.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

Three actions, one constraint and two system behaviours. See
[TAXONOMY_CHANGE_508](../../../research/taxonomy-changes/TAXONOMY_CHANGE_508.md).

## New questions

An unchanged card tested in two eligible slots, or two cards
differing in only one eligible component, would help isolate the
individual conditions on interpretation availability. The two
witnessed routes change several variables.

## Next recommended game

Continue Selection 068 with Bubble Bobble on the original
arcade release. Follow an authored round through trapping,
bursting and the credited next round.

## Why this game

A constructed deck transports the parts a player paid for
into authored interpretation decisions. The opening reading
makes that transition observable within a localized scope.

## Review status

Reviewed 2026-11-27. Nintendo and the release announcement
identify the commercial target. A Switch firsthand account,
the creator interview and released-game PC traces support the
scoped rules. Exact hardware and patch parity remain unverified.
