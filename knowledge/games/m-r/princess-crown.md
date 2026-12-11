---
game_id: GAME-0906
slug: princess-crown
game_title: Princess Crown
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-131
    - ACT-164
    - ACT-295
    - ACT-296
    - ACT-1066
  system:
    - SYS-2322
    - SYS-2323
    - SYS-2324
  constraint:
    - CON-604
  information:
    - INF-209
    - INF-780
  objective:
    - OBJ-441
  time:
    - TIM-003
    - TIM-057
---

# Game: Princess Crown — Kwein's courtyard practice duel

Use the canonical [vocabulary and signature rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Leave enough Power to defend after attacking. An upward finisher can
create distance but leaves Gradriel briefly unable to exploit it.

## Analysis scope

- Version / ruleset: original Japanese commercial Sega Saturn
  release, December 11, 1997, catalogue code T-14418G. The two
  Japanese-language Saturn recordings do not show a disc matrix
  or exact revision. The witnessed changes below are shared
  evidence for the bounded rules, with no revision parity claim.
- Structured analysis target: `PLAT-SEGA-SATURN`, original
  Japanese retail release. Single-player Gradriel story.
- Primary decision loop: judge Kwein's reach and wind-up, then
  close for a sword attack, guard, or choose a reactive evasion.
  Spend the same Power on attacks and defence. Leave space to
  recover after a strong attack, and select a carried item if its
  effect will help. Repeat until Kwein is defeated.
- Entry and exit: talk to Kwein in the castle courtyard after
  the introduction. Begin when a level 1 Gradriel at 80/80 HP
  and level 10 Kwein at 120/120 HP are set apart in the arena.
  End after the final hit and return to Kwein's acknowledgement
  in the same courtyard. The complete branch covers one win.
- Included: live approach and retreat, grounded and aerial
  sword strikes and follow-ups, sustained guard, reactive
  Back Step, shared recovering Power, low-Power breathlessness,
  HP and status cues, carried throwing sword and healing fruit
  used in the recorded bout, and its local story settlement.
- Excluded: loss or rematch, inventory acquisition, exact combo
  length, enemy counter schedules, later build/gear effects,
  magic, exploration, levelling, later fights and story chapters,
  the PSP/PS4 versions, fan translation, and exact frame data.
- Potential scoped modules: measure inputs across matched full
  and empty Power, and separately trace the rematch admission and
  whether a loss changes the next Kwein's starting HP.
- Direct-play status: no independent Saturn session. Two Japanese
  Saturn recordings were inspected as still frames in the
  background. Control explanations come from original Saturn
  guides, not a raw input log. A Japanese cross-version guide
  is used for encounter identification and scope checks.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| PC-001 | Sega's Japanese Saturn catalogue dates the original Atlus title to December 11, 1997 and lists T-14418G. Kwein is the named level 10 courtyard training opponent in Gradriel's opening. | Confirmed | Corroborated | High | P1, W1 14:50–15:00, S1 bestiary, S3 opening |
| PC-002 | In the scoped bout the camera shows both fighters, their spacing and poses. Separate HP counters begin at 80/80 and 120/120. The violet Power gauge appears only under Gradriel's HP in the battle overlay. | Observation | Corroborated | High | W1 14:59–15:04, W2 13:20–13:37, S2 combat |
| PC-003 | Ordinary sword attacks, continuations, successful guard and defensive evasion use Power. Holding away during an attack requests a guard. The recorded defence at 15:32 still costs two HP, with an explicit guard message. A legal successful guard can reduce a strike without making it harmless. | Observation | Corroborated | High | W1 15:02–15:10, 15:32, S1 controls and S2 attack/defence |
| PC-004 | The strong upward cut launches its opponent and forces a breathless recovery. At 15:44–15:47 Kwein falls to 6/120, Gradriel stays at 76/80, Power drops low, and POWER CHARGE appears before the reserve visibly lengthens. Saturn documentation describes ordinary movement and sword commands as temporarily unavailable. Exact reserve values and input rejection frames are unknown. | Observation | Corroborated | High | W1 15:44–15:49, S1 controls, S2 attack/Power Charge, S3 basics as corroboration |
| PC-005 | A defensive B-button request in an eligible incoming attack can open a temporary choice between a retreat and passing behind. The action pauses for the choice. The shown Back Step resolves before normal exchanges resume and Gradriel remains at 76/80. A Side Step is documented; the sampled trace does not rely on it. | Observation | Corroborated | High | W1 15:37–15:42, S1 Option Select; S2 defence and Action Select |
| PC-006 | Carried items are selected from the use wheel and committed separately. A carried throwing sword launches without replacing Gradriel's ordinary blade. The healing fruit is selected around the breathless recovery and then used: HP becomes 80/80 on the restoration message. Ordinary Power replenishment and an explicit item heal can be told apart. | Observation | Corroborated | High | W1 15:10–15:15, 15:25–15:28, 15:48–15:52; W2 14:08–14:14; S1 items and S2 inventory |
| PC-007 | With Kwein at 6/120, the final upward strike deals enough displayed damage, triggers a coloured finish and removes the battle overlay. Kwein gets back up, names Gradriel's progress and the scene continues in the same courtyard. | Observation | Corroborated | High | W1 15:54–16:09, S1 walkthrough and S3 opening |

## Basic data

- Release / origin: Atlus, original Japanese Saturn retail release.
- Platform: Sega Saturn. Default Saturn controls in the cited
  guides, including C for sword commands and B for the evasion request.
- Mechanical family: `FAM-010` for managing spend and recovery
  while a close opponent continues to act in real time.
- Primary sources:
  - **P1** [Sega's Saturn software catalogue](https://www.sega.jp/history/hard/segasaturn/software_l.html),
    1997 entry for the Japanese retail product and code.
  - **W1** [Japanese Saturn chapter recording, Game Memories](https://www.youtube.com/watch?v=PDFwKGzxbnY&t=890s).
    Castle sparring from 14:50, focused evidence through 16:09.
    The side panels belong to the capture presentation. The
    in-game battle HUD and dialogue are within its central frame.
  - **W2** [Independent first Japanese Saturn playthrough](https://www.youtube.com/watch?v=bb-ma6t-9Zo&t=800s).
    First courtyard bout, sampled at 13:20–13:37 and 14:08–14:39.
    Corroborates the two HP and one Power display, different
    spacing, guard and item selection in the same encounter.
- Secondary sources:
  - **S1** [Saturn controls and walkthrough by Castellan](https://gamefaqs.gamespot.com/saturn/574569-princess-crown/faqs/5300),
    June 1998, and [Saturn guide by akwan_tarot](https://gamefaqs.gamespot.com/saturn/574569-princess-crown/faqs/43259),
    controls, items and the Kwein practice entry.
  - **S2** [Jeuxvideo.com Saturn combat instructions](https://www.jeuxvideo.com/wikis-soluce-astuces/455563/manuel-d-instructions-combattre.htm),
    for automatic recovery, heavy-cut recovery, guard, the
    paused defensive choice and permitted item commands.
  - **S3** [Pluto's Gradriel opening](https://www.pluto-dm.com/pc/chart01.html)
    and [basic rules](https://www.pluto-dm.com/pc/base.html), a
    guide that also covers PSP. The numeric rematch rules and
    PSP button names are outside the Saturn claim.
  - **S4** [Satakore release record](https://www.satakore.com/sega-saturn-game,,T-14418G,,Princess-Crown-JPN.html),
    which identifies two disc header versions and the later
    Saturn Collection SKU separately.
- Claim IDs: PC-001–PC-007.

## Mechanical decomposition

### Action Genes

- `ACT-008`: directly manage spacing on the shared horizontal
  playfield, walking, dashing or jumping with local controls.
- `ACT-295`: enter an actionable sword command. Context and
  timing separate a grounded cut, a jumping cut, a follow-up
  and a held-command upward finisher.
- `ACT-296`: request defence by holding away from Kwein
  during the strike; releasing the input ends the guard request.
- `ACT-1066`: open a response choice during an incoming attack,
  then select the represented displacement. The record shows
  Back Step; Side Step is supported by the Saturn controls guide.
- `ACT-164`: select the carried sword or fruit from the use
  wheel before committing its particular effect.
- `ACT-131`: use that finite carried item. Throwing the sword
  contributes damage, and consuming the fruit restores HP.
- Claim IDs: PC-002–PC-007.

### System Behaviour Genes

- `SYS-2322`: charge attack, guard and reaction requests
  against one recoverable personal Power reserve. Non-spending
  time can grow it independently of HP.
- `SYS-2323`: after the committed upward finisher, enter the
  visibly breathless interval, then recover ordinary readiness.
  The item path remains available as a separate command class.
- `SYS-2324`: resolve connected attacks against the target's
  health and reaction. A successful guard can substitute
  reduced residual damage. A knockdown alone does not settle a win.
- Claim IDs: PC-003–PC-007.

### Constraint Genes

- `CON-604`: the eligible evasion and guard depend on available
  Power. Emptying the shared reserve can withdraw both options.
  The shared role of sprinting is not carried over from another game.
- Claim IDs: PC-003–PC-005.

### Information Genes

- `INF-209`: the side view exposes spacing, facing and each
  combatant's current attack, guard, aerial or grounded reaction.
- `INF-780`: two health displays and one independently measured
  Power gauge keep health, expenditure and fatigue readable.
- Claim IDs: PC-002–PC-005.

### Objective Genes

- `OBJ-441`: reduce the court's designated practice opponent's
  vitality to defeat, then finish at his scripted acknowledgement.
- Claim IDs: PC-001 and PC-007.

### Time Genes

- `TIM-003`: approach, spend or wait while the opponent's
  weapon motion and the reserve continue on the live clock.
- `TIM-057`: the reactive evasion choice briefly suspends the
  current threat. Resume with the selected displacement on the
  same live timeline.
- Claim IDs: PC-003–PC-005.

## Reproducible transitions

| Before | Action or event | Result | Claims |
| --- | --- | --- | --- |
| Opening story finished, Kwein waiting | Accept the sparring invitation | Both enter the courtyard bout: Gradriel 80/80 and Kwein 120/120 | PC-001–PC-002 |
| Kwein within sword range, Power available | Close and strike. Add a follow-up while available | Kwein loses HP and changes pose; Gradriel spends Power | PC-002–PC-004 |
| Gradriel facing the incoming hit | Hold away at contact | The guard message appears and HP can still fall, from 78/80 to 76/80 in the shown late guard | PC-003 |
| An eligible new incoming attack | Open the response and select Back Step | Brief choice followed by a backward evasion. The defence message appears and HP remains 76/80 | PC-005 |
| Kwein at 20/120 shortly before the upward finisher | Commit the heavy cut, then let the short recovery run | Kwein is displaced and goes to 6/120. POWER CHARGE appears with low Power and Gradriel remains at 76/80 | PC-004 |
| Two HP stocks and one recovering Power display still present | Select and use the fruit from the carried wheel | The explicit heal takes Gradriel to 80/80. Kwein remains at 6/120 | PC-006 |
| Final striking window with Kwein at 6/120 | Connect with the finishing strike | The overlay disappears, Kwein rises and acknowledges the training result | PC-007 |

Observed values are display readings, not inferred internal reserve fractions.
Some exact attack costs and replay timing vary with the chosen exchange.

## Strategic and experiential structure

Extended pressure can create damage or force a new spacing state,
but it draws from the same Power available to respond defensively.
The recovery after a strong cut can overlap the separation it
created. An opponent may still approach. A carried heal can
restore HP while the Power economy remains independently useful.

## Replay and variation

- Enter Kwein's training bout in the opening of Gradriel's story.
  Record both vitality denominators before the first attack.
- Compare the narrow Power bar before and after an ordinary
  sequence, a held guard and an upward finisher. Check HP at
  each step.
- Observe a successful reaction choice during a telegraphed hit.
  Separate menu entry, chosen displacement and the ensuing swing.
- End at the acknowledgement after the final hit. A controlled
  miss test and a loss followed by retry require separate captures.

## Adjacent systems and history

The original Saturn retail SKU and later reissue contain
separately reported disc headers. The first story later adds
equipment, travel, magic and repeated enemy encounters. Those
systems are independent future scope. The basic guide describes
rematch assistance, but its numerical progression is not adopted.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-131, ACT-164, ACT-295, ACT-296, ACT-1066 | Space, choose/use items, attack, guard, select reactive evasion |
| System Behaviour | SYS-2322, SYS-2323, SYS-2324 | Shared Power, breathless recovery and residual guarded damage |
| Constraint | CON-604 | Remaining exertion for defence |
| Information | INF-209, INF-780 | Live fighter state, separate bars and explicit recovery |
| Objective | OBJ-441 | Win practice and reach Kwein's acknowledgement |
| Time | TIM-003, TIM-057 | Live exchange and local reactive pause |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `905` (`GAME-0001`–`GAME-0905`).
- Exact genome matches: none.
- Tied near matches: `GAME-0351` — Street Fighter II: The World Warrior (`5 / 25 = 0.200000`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Street Fighter II: The World Warrior (GAME-0351)](../s-z/street-fighter-ii-the-world-warrior.md) | ACT-008, ACT-295, ACT-296, INF-209, TIM-003 | Both traces expose fighter spacing, direct attacks and a held directional guard under live pressure. The arcade Street Fighter II scope settles multiple timed rounds with its own strike and throw outcomes. Castle practice balances sword sequences, guard and reaction against recovering Power, permits carried-item use and ends in local dialogue. | Near, `0.200000`. |

## Taxonomy impact

Reuse eight genes and add seven. The shared Power reserve,
committed finisher recovery, guarded contact, evasion choices,
brief decision pause, split HUD and local training settlement
receive distinct boundaries.

## Negative results

- `SYS-798` also requires sprint to consume the reserve.
  The evidence supports prices for weapon sequences, defence
  and reactive choices. It does not establish a sprint debit.
- `SYS-1416` describes dodges outside that melee/guard budget.
  Here a requested evasion uses the same Power.
- `SYS-520` describes specific Drive stocks, Burnout and corner
  stun. The courtyard uses continuous expenditure and a scoped
  breathless recovery after a finisher.
- No exact costs, universal counter threshold, rematch scaling
  or exact Saturn revision equivalence is inferred.

## Delta summary

One Japanese Saturn training bout now has a reproducible trace of
shared combat reserve, finisher recovery and authored settlement.

## New facts

- [Observation | Corroborated | High] The finisher can reduce
  Kwein's HP as Gradriel's Power drops without costing her HP
  in that exchange (PC-004).
- [Observation | Corroborated | High] The directional guard
  can leave residual HP damage. A reaction choice instead
  selects a displacement during the same incoming attack (PC-003, PC-005).
- [Observation | Corroborated | High] The healing fruit and
  ordinary Power recovery affect separate values in the
  inspected interval (PC-004, PC-006).

## New genes

- [Observation | Corroborated | High] ACT-1066, SYS-2322,
  SYS-2323, SYS-2324, INF-780, OBJ-441 and TIM-057.

## New combinations

- [Observation | Corroborated | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High]
  [Taxonomy Change 644](../../../research/taxonomy-changes/TAXONOMY_CHANGE_644.md).

## New questions

- At what visible reserve values do each guard and evasion
  become available after the same committed finisher?
- What changes between the first and second attempts after a
  defeat on the specific original Saturn pressing?

## Next recommended game

- [Hypothesis | Limited | Medium] The approved 18-game horizon
  closes here. Select a new batch in a separately approved unit.
- Optimisation criterion: preserve released-edition evidence
  with varied platforms and mechanically distinct tasks.
- Expected information gain: route any newly reviewed requests
  into that distinct selection before assigning game IDs.
- Backlog impact: no new game or publication is authorised by
  the completed research horizon.

## Why this game

- [Hypothesis | Limited | Medium] The first courtyard bout makes
  recovery after committed offence visible within a single arena
  interaction and separates it from healing the player.
