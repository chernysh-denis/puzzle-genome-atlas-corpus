---
game_id: GAME-0776
slug: amnesia-the-bunker
game_title: "Amnesia: The Bunker"
analysis_status: reviewed
reviewed: 2026-11-28
combination_ids: []
gene_ids:
  action:
    - ACT-087
    - ACT-341
  system:
    - SYS-2106
  constraint: []
  information:
    - INF-677
  objective:
    - OBJ-388
  time:
    - TIM-003
---

# Amnesia: The Bunker

## Analysis scope

- Version / ruleset: the commercial Xbox Series X|S base release
  of 6 June 2023, with English on-screen text. The platform and full
  campaign are evidenced. Exact installed build and difficulty
  selection are unverified. No parameters dependent on those settings
  are admitted.
- Structured analysis target: `PLAT-XBOX-SERIES`. See
  [platform metadata](../../platforms/games.json).
- Entry: reach the generator room adjoining Administration in the
  opening Central Bunker, with at least one Fuel item in inventory.
- Primary decision loop: commit carried Fuel to the stopped generator,
  check its gauge, start it with the separate lever, and read the
  available light and remaining operating reserve before leaving the
  immediate area.
- Positive exit: powered fixtures are visibly lit beyond the generator
  room. The Xbox trace also shows the portable watch raised for a
  reserve check. Finish before operating the lockdown wheel.
- Negative branch: after adding Fuel and before moving the lever,
  the gauge has advanced while the machine remains stopped and the
  generator room has its earlier dim red illumination.
- Included: typed use of carried Fuel, separate start, the generator
  gauge, optional watch, and exposure to the ending of powered light.
- Excluded: the demo, later variants such as Shell Shock and Custom
  difficulty, generator-dependent facilities farther away, the lockdown
  mechanism, combat, scripted sightings, full campaign escape, and any
  exact fuel lifetime or creature detection formula.
- Direct-play status: no local Xbox execution or controller input
  trial. This is a reconstruction from observable frames and published
  rules. Both video windows were inspected in the background without
  playing audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| ABK-001 | Frictional Games released the commercial game on 6 June 2023. The Microsoft catalogue lists Xbox Series X and S optimisation and English is visible in the Xbox Series X capture. | Confirmed | Direct | High | P1; P2; W1 |
| ABK-002 | The in-game prompt distinguishes supplying Fuel from pulling the generator lever. Applying carried Fuel changes the gauge while the generator remains off. | Observation | Corroborated | High | W1 12:52–13:06; W2 12:57–13:25 |
| ABK-003 | The separate lever starts the fuelled generator. Nearby powered lighting then becomes visible. The Xbox player can leave the machine and inspect a carried pocket watch. | Observation | Corroborated | High | W1 13:08–13:26; W2 13:26–13:33 |
| ABK-004 | An operating generator provides light while it has fuel. The gauge is local and the pocket watch reports the remaining running time remotely. The operating window advances during ordinary movement. | Observation | Corroborated | High | P2; W1 13:08–13:38; R1; R2 |
| ABK-005 | Frictional describes powered lights as reducing creature danger. An independent played review likewise describes reduced risk without unconditional immunity. Neither inspected launch sequence measures an encounter rate. | Observation | Corroborated | Medium | P2; R1; W1 13:08–13:38 |

## Basic data

- Developer and publisher: Frictional Games.
- Target: commercial Xbox Series X|S base game, English text,
  first fuel-and-start sequence by Administration.
- Mechanical families: FAM-010 for live reserve depletion and
  FAM-013 for using consumable stock at an addressed fixture.
- Sources checked 2026-11-28.

### Sources and limits

- P1. [Microsoft's commercial Xbox listing](https://www.xbox.com/en-US/games/store/amnesia-the-bunker/9PC15H56NGJK)
  identifies the date, developer, publisher and optimised platform.
- P2. [Frictional Games' release article](https://blog.playstation.com/2023/06/01/amnesia-the-bunker-launches-june-6/),
  written by creative director Thomas Grip. It describes keeping the
  generator fuelled and powered lighting's protective value. The
  platform announcement is for PlayStation. Xbox distribution comes
  from P1 and the Xbox-specific rule witness from W1.
- W1. [AMHarbinger's full Xbox Series X campaign](https://www.youtube.com/watch?v=5jUudp2-EpM),
  published 7 June 2023. At 12:52 the tutorial names fuel and lever
  input. At 12:56–13:06 the player applies Fuel, the gauge moves and
  the room stays dim. The lever moves at about 13:08. At 13:14 the
  watch tutorial is visible on the stairs, at 13:18 the player raises
  the watch, and at 13:26 several wall fixtures in the route are lit.
  The platform is identified by the uploader. No exact installed build
  is visible in these windows.
- W2. [Cultured Vultures' full commercial-game walkthrough](https://www.youtube.com/watch?v=wc_rvVDAMQY),
  published 5 June 2023 with publisher-supplied access. Around 12:59
  and 13:20 the player applies Fuel to the generator in its dim state.
  The later pour changes the gauge. At about 13:26 an independent
  lever input starts the machine, and nearby lights are visible at
  13:28–13:33. The frame inspection corroborates the sequence.
  Its platform and build are unverified.
- R1. [Ted Litchfield's played PC review](https://www.pcgamer.com/amnesia-the-bunker-review/),
  5 June 2023. Corroborates fuel economy, the watch and the qualitative
  reduction in risk, with no exact Xbox timing claim.
- R2. [Matt Villei’s written generator guide](https://gameranx.com/features/id/467193/article/amnesia-the-bunker-generator-system-explained/).
  Published 5 June 2023. Corroborates the fuel gauge, watch and depletion behaviour. Settings,
  exact lifetimes and placements in other runs are outside this record.

## Mechanical decomposition

### Action Genes

- `ACT-087`: equip acquired Fuel and apply it to the compatible,
  reachable generator fixture. The gauge advances. ABK-002.
- `ACT-341`: address the generator's separate lever after supplying
  Fuel. The start changes the machine's state and powered lighting
  follows. This is independent of the carried item command. ABK-003.

### System Behaviour Genes

- `SYS-2106`: a stationary source with a compatible fuel store spends
  that reserve while running, maintaining connected lighting until
  supply ends or the source is shut down. Lighting changes exposure to
  the bunker creature. ABK-003–ABK-005.

### Constraint Genes

No separate constraint is admitted. The successful branch and the
intermediate fuelled state establish distinct actions. Starting the
completely empty machine was not trialled in either selected window.
The lockdown wheel's dependency on the power network remains outside
scope.

### Information Genes

- `INF-677`: the local gauge reports the generator's reserve. A
  separately carried pocket watch exposes the corresponding remaining
  powered time away from the machine. ABK-002–ABK-004.

### Objective Genes

- `OBJ-388`: restore temporary lighting for the initial departure by
  supplying the installed source and starting it. The witnessed exit
  is the lit route past the generator room, not a completed escape
  objective or a permanent power upgrade. ABK-002, ABK-003.

### Time Genes

- `TIM-003`: movement and further inputs can continue while the fuelled
  machine runs and its remaining operating window elapses. Running out
  changes lighting rather than imposing an immediate run failure.
  ABK-003–ABK-005.

## Reproducible transitions

| Start | Action | Result | Evidence |
| --- | --- | --- | --- |
| Stopped generator by Administration and compatible Fuel in inventory | Select Fuel and use it on the generator | The gauge advances while the machine remains off | W1 12:56–13:06; W2 12:59–13:25 |
| Fuelled generator still stopped | Activate its separate lever | The source runs and powered lights appear nearby | W1 13:08–13:26; W2 13:26–13:33 |
| Generator running and pocket watch available | Leave the machine and raise the watch | The portable display makes the remaining powered window inspectable | W1 13:14–13:18; R1; R2 |
| Running machine with dwindling supply | Continue moving while the operating window elapses | The qualitative decision is how long to stay away before connected light is lost | P2; W1 13:18–13:38; R1; R2 |

## Strategic and experiential structure

Fuel can be placed in the generator before committing to an operating
window. Once it runs, moving through the bunker spends part of that
window. The watch shifts the decision from guessing at the remaining
reserve to checking it in the field. The supported protection is
qualitative and local to powered lighting.

## Replay and variation

The two captures use different timings and intervals between adding
Fuel and starting the machine. Neither supplies a reliable universal
number of cans or a difficulty-specific burn rate. Use the gauge and
current watch reading for the observed run.

## Adjacent systems and history

Permanent markers on the map, a save lamp, portable lighting and the
lockdown wheel support the larger opening route. The witness includes
some of them outside the selected window. They do not establish that
starting the generator directly opens a barred passage.

## Normalised genome

- Action: ACT-087, ACT-341.
- System Behaviour: SYS-2106.
- Constraint: none.
- Information: INF-677.
- Objective: OBJ-388.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `775` (`GAME-0001`–`GAME-0775`).
- Exact genome matches: none.
- Tied near matches: `GAME-0615` — Skate Story (`2 / 13 = 0.153846`); `GAME-0774` — We Love Katamari (`2 / 13 = 0.153846`).
- Supported combination subsets: none.
- Scan date: 2026-11-28.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Skate Story (GAME-0615)](../s-z/skate-story.md) | ACT-341, TIM-003 | Both take contextual actions under live progression. Skate Story resolves timed skating actions and route objectives, while the bunker has an independently replenished lighting reserve and a watch. | Near, `0.153846`. |
| [We Love Katamari (GAME-0774)](../s-z/we-love-katamari.md) | ACT-341, TIM-003 | Both use a contextual action within a live system. Katamari's bakery challenge grows a rolling object under a stage deadline. The bunker starts a fuel-powered light window whose expiry changes risk. | Near, `0.153846`. |

## Taxonomy impact

Reuse the typed item application, contextual interaction and
live-time input rules. Admit stationary fuel-fed lighting, the portable
readout for a fixed source and the bounded objective of starting that
source for temporary lighting. See
[TAXONOMY_CHANGE_518](../../../research/taxonomy-changes/TAXONOMY_CHANGE_518.md).

## Negative results

- Adding Fuel advances the gauge without immediately starting the
  machine. The lever action is separate in both witnesses.
- The sources do not establish one safe duration for every run or
  invulnerability in powered areas.
- No direct mechanical dependency is asserted between the first
  generator start and the lockdown wheel.

## Delta summary

Add the commercial Series release's first generator preparation and
light-restoration sequence with distinct supply, start and readout.

## New facts

- A supplied but stopped state can be seen before the lever is used.
- Powered fixtures become visible after starting the source.
- The player can inspect remaining operating time away from the machine.

## New genes

SYS-2106, INF-677 and OBJ-388.

## New combinations

None. No verified combination is a proper subset.

## Taxonomy changes

One system behaviour, one information rule and one objective. See
[TAXONOMY_CHANGE_518](../../../research/taxonomy-changes/TAXONOMY_CHANGE_518.md).

## New questions

On an isolated Series build, measure fuel and watch positions after the
same elapsed movement and after deliberately turning off the machine.
Record difficulty, route and installed version separately.

## Next recommended game

Continue Selection 069 with the original 1997 Windows Age of Empires.

## Why this game

The player controls when the running window begins and can inspect its
remaining duration away from the source. The same window that enables
visibility also changes the qualitative risk of staying out longer.

## Review status

Reviewed 2026-11-28. Commercial Xbox release verified. The launch sequence
was reconstructed from separate captures and corroborated published rules.
No native execution, exact build or numerical depletion curve is claimed.
