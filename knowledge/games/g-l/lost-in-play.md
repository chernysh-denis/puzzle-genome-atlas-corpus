---
game_id: GAME-0974
slug: lost-in-play
game_title: Lost in Play
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-002
    - ACT-087
    - ACT-089
  system:
    - SYS-112
  constraint:
    - CON-982
  information: []
  objective: []
  time: []
---

# Game: Lost in Play — Use the picnic key and complete the sun lock

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The tea party yields a key for the red door. The key starts
the door interaction, which still needs two overlapping parts
of a circular lock to conceal all the blue rays. The opened
door gives access to a watering can for the picnic.

## Analysis scope

- Version / ruleset: the full Android edition from July 2023,
  `PLAT-ANDROID`, Google Play package `com.snapbreak.lip`.
  Opening dream episode, with the touchscreen inventory and dial.
- Entry: Gal carries the key earned at the tea party. The red
  door is closed at the top of a ladder in the meadow.
- Primary decision loop: go back to the door and apply the
  key from the inventory. Rotate the two tabbed overlays
  around the centre, using the remaining blue rays to judge
  the visible coverage. Complete the red sun and take the
  watering can offered after the door opens.
- Exit: Gal has collected the moon-marked can and can return
  to the tea party. Stop before applying it to the cups.
- Included: the key's inventory-to-door input, independent
  rotation of the two overlays, visible gaps and completed
  sun, lock release and the offered item's separate pickup.
- Excluded: getting the cups and earning the key, pouring
  into the cups, dream exit, other episodes, optional hints
  and exact angle tolerances.
- Direct-play status: no independent Android session. The
  July 2023 Android-labelled Episode 1 capture corroborates
  the visible transitions. A contemporary mobile guide
  corroborates the gestures. The video does not show the
  installed package revision or the full-game entitlement.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| LIP-001 | Happy Juice Games' mobile release arrived in July 2023. Snapbreak published Android package com.snapbreak.lip through Google Play. | Confirmed | Direct | High | P1, P2, P3 |
| LIP-002 | The tea party yields a carried key. Dragging it from the bag to the elevated red door makes the lock interaction available. The door is still closed when the dial appears. | Confirmed | Corroborated | High | R1, S1, S2 |
| LIP-003 | Two separately draggable overlays turn about the common keyhole axis. Blue rays left uncovered mark an incomplete configuration. The completed red sun glows. | Confirmed | Corroborated | High | R1, S1, S2 |
| LIP-004 | The key enters the lock and the door opens, exposing a hand with a moon-marked watering can. A separate pickup transfers the can to Gal. | Confirmed | Corroborated | High | R1, S1, S2 |

## Basic data

- Release / origin: Happy Juice Games developed Lost in Play.
  Snapbreak published the Android and iOS port. The developer's
  fact sheet dates mobile availability July 11, 2023. The
  publisher announced it as released on July 12.
- Mechanical family: `FAM-013`, inventory and fixture dependencies.
  The player uses the acquired key at the addressed door, then
  works the exposed mechanism to obtain a second item.
- Primary sources:
  - **P1** [Google Play product listing](https://play.google.com/store/apps/details?id=com.snapbreak.lip),
    package, publisher and Android storefront.
  - **P2** [Happy Juice Games' press kit](https://www.happyjuice.games/press-kit),
    developer, dated mobile release and platform names.
  - **P3** [Snapbreak's mobile launch announcement](https://www.gamespress.com/zh-CN/Lost-in-Play-has-just-been-released-on-mobile),
    dated July 12, 2023 and links to both mobile products.
- Recorded play:
  - **R1** [Dark Terminal's July 16 Android-labelled Episode 1 capture](https://www.youtube.com/watch?v=Do4Bn47sheQ&t=246s).
    At 4:06 the guest presents the key, which is in the bag
    at 4:24. At 4:32–4:37 the winged key is near the closed
    red door. The dial is visible at 4:38. At 4:42 and 5:10
    different positions leave blue rays in view, and at 5:24
    the red sun glows. The key is at the lock at 5:27, and
    the open door offers the can at 5:28–5:30. At 5:34 Gal
    collects it. The touch sequence is corroborated by S1.
- Secondary sources:
  - **S1** [App Amped's 2023 mobile walkthrough](https://www.appamped.com/lost-in-play-chapter-1-chapter-4-walkthrough/),
    key drag, rotary pieces and watering can access. The opening
    episode can be demonstrated without establishing purchase
    entitlement for the rest of the game.
  - **S2** [Just Adventure's GOG walkthrough](https://www.justadventure.com/walkthrough/lost-in-play-2/),
    independent geometry and pickup corroboration. Its pointer
    instructions do not establish the mobile touch gesture.

## Mechanical decomposition

### Action Genes

- `ACT-087`: take the acquired key from the bag and use it
  on the red door. Its accepted target is the addressed lock.
  Claim LIP-002.
- `ACT-002`: drag a tab to rotate one rigid group of rays around
  the keyhole. The other overlay's angle is controlled separately.
  Claim LIP-003.
- `ACT-089`: collect the newly offered can after release.
  This is a separate addressed action at the open door.
  Claim LIP-004.

### System Behaviour Genes

- `SYS-112`: a compatible fixture operation exposes dependent
  state. Using the key admits the close-up. Resolving the lock
  gives access to the offered can. Claims LIP-002–LIP-004.

### Constraint Genes

- `CON-982`: the sun pattern needs coverage of all contrasting
  rays at once. A partly covered dial remains incomplete.
  Claim LIP-003.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Gal has the picnic key and the elevated door is closed | Return to the door and drag the key from the bag to it | The separate rotary lock interaction is available | LIP-002 |
| Two tabbed overlays and blue rays are visible | Drag one tab about the keyhole | Its sectors rotate together and change how much blue is covered | LIP-003 |
| Some blue is still visible | Turn the overlays until all the blue rays are covered | The completed red sun lights up | LIP-003 |
| The sun is complete | Finish the interaction at the keyhole | The key enters the fixture. The open door exposes an offered watering can | LIP-004 |
| The can is still in the doorway | Select it for pickup | Gal takes the can and can carry it to the picnic | LIP-004 |

## Strategic and experiential structure

The key supplies the missing object for an addressed fixture.
The opened dial shifts the decision to reading and covering
its remaining contrast. A rotation can hide one blue section
while exposing another. The completion cue is the whole red
sun, not a count of turns. The player must still collect the
offered object before returning to the picnic.

## Replay and variation

Use the released Android edition and advance Episode 1 to the
key at the tea party. Go back to the elevated door. Experiment
with either tab and compare the visible blue region before and
after rotation. Use the illuminated sun as completion evidence.
Take the offered can and stop there. No unique angle sequence,
required number of moves or tap-to-release tolerance is claimed.

## Adjacent systems and history

The teacup pickup and the order of the tea party interactions
are earlier tasks. Bringing the can to the picnic and using it
to exit the dream are later tasks. Neither changes the door
predicate. The footage was published after the commercial
mobile release. The opening state is shared with the free
entry portion of that product.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-002, ACT-087, ACT-089 | Rotate a rigid group, apply the key and collect the offered item |
| System Behaviour | SYS-112 | Compatible fixture operations expose the lock and the offered can |
| Constraint | CON-982 | Cover all contrasting radial rays with the rotated overlays |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `973` (`GAME-0001`–`GAME-0973`).
- Exact genome matches: none.
- Tied near matches: `GAME-0948` — The House of Da Vinci 3 (`3 / 10 = 0.300000`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [The House of Da Vinci 3 (GAME-0948)](../s-z/the-house-of-da-vinci-3.md) | ACT-087, ACT-089, SYS-112 | The Catacombs puzzle configures a press to straighten a bent rail. Refitting that rail and operating the winch yields two parts. Lost in Play uses an unchanged key, then requires the rotating overlays to conceal a fixed radial target before one offered item can be collected. | Near, `0.300000`. |

## Taxonomy impact

- Add `CON-982`. Reuse `ACT-002`, `ACT-087`, `ACT-089`
  and `SYS-112`. See [Taxonomy Change 710](../../../research/taxonomy-changes/TAXONOMY_CHANGE_710.md).
- No supported combination subset.

## Negative results

- Possession of the key alone leaves the door closed.
- An accepted key does not substitute for the sun configuration.
- A partial red sun does not expose the watering can.
- Door release reveals the item before its separate collection.
- Neither the recording nor the documentary sources establish
  the tested Android build identifier, angular tolerance or
  whether a completed lock always opens with the same gesture.

## Delta summary

Use the picnic key at the red door, cover the visible blue
rays with the two rotating overlays and collect the can
after the lock releases.

## New facts

- [Confirmed | Corroborated | High] The compatible key leads
  to a distinct rotary lock interaction (LIP-002).
- [Confirmed | Corroborated | High] Full coverage is visible as
  an illuminated red sun and the door exposes a can (LIP-003–LIP-004).

## New genes

- [Observation | Corroborated | High] `CON-982`, complete
  simultaneous radial coverage with independently rotated overlays.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_710`
  records one addition and four reuses.

## New questions

- What angular tolerance does the original Android release
  use on each overlay before it credits complete coverage?
