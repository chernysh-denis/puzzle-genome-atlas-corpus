---
game_id: GAME-0894
slug: ogre-battle-64
game_title: "Ogre Battle 64: Person of Lordly Caliber"
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-189
    - ACT-870
  system:
    - SYS-2302
    - SYS-2303
    - SYS-2304
  constraint:
    - CON-959
  information:
    - INF-245
    - INF-770
  objective:
    - OBJ-436
  time:
    - TIM-003
---

# Game: Ogre Battle 64: Person of Lordly Caliber — Tenne Plains

Use the canonical [vocabulary, genome signature and comparison
rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary). Parameters describe
gene instances.

## Analysis scope

- Version / ruleset: original commercial Japanese Nintendo 64 cartridge,
  released July 14, 1999. The operation is Prologue Episode 1, Southern
  Frontier (南部辺境), on Tenne Plains (テニー平原). The original publisher
  page, manual and scenario guide identify the ruleset and stage.
- Structured analysis target: PLAT-NINTENDO-64.
- Primary decision loop: put named members in formation slots, check what
  their rows allow, dispatch the prepared unit and give it a destination.
  Field contact starts an automatic exchange. After the field resumes,
  direct a unit into a neutral or opposing stronghold to secure it as a separate step.
- Entry and exit: start with the units available for preparation and
  dispatch in the first operation. Follow Sora's opening encounters and
  Magnus's occupation of neutral Billney, before the mission's boss clear.
- Included: named members, three rows and size limits, class-and-row attack
  profiles, unit destination orders, live field time and pause, the ordinary
  automatic encounter, damage comparison, field recoil and stronghold
  allegiance, morale, liberation and occupation.
- Excluded: measuring the exact alignment tolerance, special intervention
  or summoning, recruiting wild creatures, trading and resting at occupied
  strongholds, treasure, Legions, long-term class progression, and the
  scripted trigger for enemy reinforcements.
- Potential scoped modules: investigate attacks from asymmetric sides with
  matched formations, or the recovery and regrouping loop at an allied site.
- Direct-play status: no independent Nintendo 64 session. Japanese-language
  footage supplied the observed formation, field approach, battle
  sequence and occupation; the recording did not identify its hardware or executable
  revision. The original printed manual and contemporary Nintendo stage
  guide establish release-specific rules. A later Nintendo Virtual Console
  explanation is corroboration only.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| OB64-001 | Quest's Japanese Nintendo 64 game was published by Nintendo in July 1999. The first scenario is Southern Frontier in Tenne Plains. | Confirmed | Corroborated | High | P1, P2 cover, P3, S1 |
| OB64-002 | Assign named members in a nine-slot formation with up to five members including the leader. A large member takes two small members' space. The class and effective row determine attack type and repetitions. Contact direction can turn the prepared arrangement. | Confirmed | Corroborated | High | P2 pp. 18–19, 32–37, P1, P4 formation and classes, W1 13:54–14:52, 18:40–19:20 |
| OB64-003 | A destination order sends the whole formation along a route on a clock that advances for both sides. Pause supports issuing orders. Settlement cards expose allegiance, population and morale. | Observation | Corroborated | High | P2 pp. 16–22, P3, W1 16:45–18:05, 20:20, 21:43–21:49 |
| OB64-004 | When the formations touch, separate members take their actions automatically under their battle policy. Each position square shows current HP and the leader marker. If both units survive, the group taking less damage wins and the losing group is moved back on the map. | Observation | Corroborated | High | P2 pp. 24–29, P4 battle, W1 18:00–19:35, 20:55–21:36 |
| OB64-005 | Magnus occupies neutral Billney when his unit reaches it. The entering unit's alignment and a hostile site's morale distinguish liberation from occupation. The original manual depicts a Bourdeux liberation. Both results change local control independently of the mission boss. | Observation | Corroborated | High | P2 p. 22, P3, P4 field and classes, W1 around 24:00, S2 |

## Basic data

- Developer: Quest. Publisher: Nintendo.
- Analysis target: `PLAT-NINTENDO-64`, Japan cartridge code `NUS-NOBJ-JPN`.
  `NUS-P-NOBJ` is the official software-page designation.
- Mechanical family: `FAM-009`, tactical forecast and counterplay. Individual
  slots govern the local automatic exchange, while the unit's route
  determines where the exchange and the territorial step can occur.
- Primary sources checked December 7, 2026:
  - **P1:** [Nintendo's original Japanese N64 product listing](https://www.nintendo.co.jp/n01/n64/software/nus_p_nobj/index.html).
    Establishes the actual platform, publisher, developer, date and formation
    and live field rules.
  - **P2:** [Nintendo's original Japanese Nintendo 64 booklet](https://m1.nintendo.net/docvc/NUS/JPN/NOBJ/NOBJ_J.pdf).
    Printed pp. 16–23 describe orders, allegiance, field time and entry.
    Page 22 shows Dio reporting that Bourdeux (ポードル) has been liberated.
    Pages 24–29 describe contact and automatic exchanges. Pages 30–37
    cover named assignments, class-by-row actions, the five-member cap
    and the large-member placement rule.
  - **P3:** [Nintendo's Tenne Plains scenario guide](https://www.nintendo.co.jp/n01/n64/software/nus_p_nobj/conquest/map01.html).
    Traces a direct approach across the forest toward Mulsuk (ムルズク) or
    another approach via already-friendly Hou (ホー) toward Bourdeux.
    It identifies the wizard unit near the first contested approach and
    distinguishes taking territory from the final boss.
  - **P4:** Nintendo's Japanese Virtual Console descriptions of the
    [field](https://www.nintendo.co.jp/wii/vc/vc_ob64/vc_ob64_06.html),
    [battle](https://www.nintendo.co.jp/wii/vc/vc_ob64/vc_ob64_07.html),
    [formation](https://www.nintendo.co.jp/wii/vc/vc_ob64/vc_ob64_09.html),
    and [character alignment](https://www.nintendo.co.jp/wii/vc/vc_ob64/vc_ob64_10.html).
    These corroborate the retreat of a losing side with survivors and the
    distinction between liberation and occupation. They are not the
    platform or version analysed here.
- Main witness:
  - **W1:** [マグナス, Japanese sequence from the opening to Episode 1](https://www.youtube.com/watch?v=TeR6YEAijgI&t=1060s).
    The formation editor is shown around 13:54–14:52. The 17:40 card
    for Hou shows population 167 and morale 45. Contact
    near 18:00 is followed by Sora (ソーラ) facing the wizard-led red
    formation. Around 18:40–19:20 the two position squares show four
    figures on the player side and three on the rival side. The squads
    return to the same map and meet again around 20:55. Around 21:45
    Mulsuk is selected as a destination, with battle settlement and the
    movement order shown separately. Around 24:01 Magnus's separate
    unit reaches neutral Billney (ビルニヌコニ) and reports occupation.
    The visit screen follows after selection of the stronghold command.
- Corroborating sources:
  - **S1:** [Online Games Datenbank Japanese cartridge record](https://ogdb.eu/index.php?gameid=18562&section=game).
    Supports the cartridge label and product code.
  - **S2:** [Japanese Episode 1 route diary](https://www.ogre-battle64.org/2018/06/1.html)
    and [Tenne Plains settlement and unit data](https://ogrebattle64.net/missions/1-tenne-plains/).
    Corroborate the site-alignment distinction and village identities.
    Treat differences in explanations of the reinforcement trigger as
    outside this scope.
- Claim IDs: OB64-001–OB64-005.

## Mechanical decomposition

### Action Genes

- ACT-189: select the prepared unit, mark a map destination and confirm.
  The unit travels there as a single agent under its current orders
  (OB64-003).
- ACT-870: assign a named member to a front or rear slot within the unit.
  This game also permits a middle row, whose effect is covered by the
  class-and-row rule (OB64-002).

### System Behaviour Genes

- SYS-2302: a member's class supplies separate front, middle and rear
  action entries. The current row selects the kind and number of
  attacks in the ordinary encounter (OB64-002, OB64-004).
- SYS-2303: when both units survive an ordinary exchange, compare
  total damage received and displace the losing unit upon the return
  to the field (OB64-004).
- SYS-2304: taking a site classifies the result using the group's
  alignment and the site's morale. Liberation and occupation both
  transfer control. The neutral-site route has only occupation
  (OB64-005).

### Constraint Genes

- CON-959: only five members including the leader fit the nine-slot unit.
  A large creature occupies the space of two small members and blocks
  surrounding choices according to its footprint (OB64-002, OB64-004).

### Information Genes

- INF-245: during the exchange, the red and blue position displays show
  opposing formations, member HP and leadership, while the battlefield
  shows which member is acting (OB64-004).
- INF-770: inspect a stronghold on the map to see its allegiance, morale
  and population before committing a destination order (OB64-003).

### Objective Genes

- OBJ-436: bring an eligible friendly group into a chosen neutral or opposing
  stronghold to change its allegiance during the operation. Securing
  the route through a clash does not finish this local objective
  (OB64-005).

### Time Genes

- TIM-003: deployed groups travel and encounter enemies as the field
  clock runs. An order can change the path before contact. Pause
  interrupts progression and leaves map planning available (OB64-003).

## Reproducible transitions

| Before | Action | Resolved state | Evidence |
| --- | --- | --- | --- |
| Named members and open formation slots | Choose positions and inspect their class entries | Formation is ready, with row-specific attack allowances and a legal size footprint | OB64-002 |
| A unit is deployed on Tenne Plains | Select a destination and resume the field | The whole unit follows its route on the shared clock; hostile contact changes the view to an encounter | OB64-003, OB64-004 |
| Sora's group meets the wizard-led group | Let the ordinary battle policy resolve its actions | The member positions and HP are visible. When both sides survive, damage comparison decides the winner and the loser is displaced | OB64-004 |
| The map resumes and neutral Billney is reachable | Bring Magnus’s formation to Billney | On arrival Magnus reports occupation. The ensuing visit is a separate stronghold command | OB64-005 |

## Strategic and experiential structure

An order moves the whole group, yet location inside its formation still
affects each participant's ability to act. A large figure changes both
the available positions and the set of members the unit can bring.
When ordinary encounters end, keeping damage low can win enough space
to advance with enemies still alive. The group best suited for combat
may differ from the group whose alignment suits the next town.

## Replay and variation

The published Tenne Plains routes allow a direct forest approach to
Mulsuk or a second route through Hou to Bourdeux. A different facing,
row assignment or approaching unit can change an exchange. A different
unit can produce occupation where a more compatible group would
produce liberation. The published neutral case supports occupation only.

## Adjacent systems and history

[Unicorn Overlord](../s-z/unicorn-overlord.md) likewise gives autonomous
field orders to formed units made of named combatants. Its conditional
skill tactics, per-unit field resources and final defeat of a designated
enemy define a different window from class-and-row attack counts,
recoil and local stronghold transfer in Tenne Plains.

## Normalised genome

- Action: ACT-189, ACT-870.
- System Behaviour: SYS-2302, SYS-2303, SYS-2304.
- Constraint: CON-959.
- Information: INF-245, INF-770.
- Objective: OBJ-436.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `893` (`GAME-0001`–`GAME-0893`).
- Exact genome matches: none.
- Tied near matches: `GAME-0658` — Unicorn Overlord (`3 / 17 = 0.176471`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Unicorn Overlord (GAME-0658)](../s-z/unicorn-overlord.md) | ACT-189, ACT-870, TIM-003 | Both assign named fighters to squad slots and command squads on the moving field. Tenne Plains derives attacks from class and effective row, displaces the loser of an ordinary exchange, and treats taking a stronghold as its own action and result. The Call to Action stage uses conditional skill tactics and ends with the designated foe's defeat. | Near, `0.176471`. |

## Taxonomy impact

Four genes reused and six added. The additions keep attack profile,
ordinary damage settlement, the cadence of territorial resolution,
slot capacity, territorial information and the local objective distinct.

## Negative results

- Field routing and member placement operate at different scales.
- Damage comparison with survivors is a separate case from destroying the
  opposing unit and does not itself transfer the site.
- Do not generalize the reserve roster's editing limits to every
  deployed formation. The original manual documents constraints on
  which slots can be changed on the field.
- The evidence does not establish the exact morale tolerance, the exact
  trigger ordering for reinforcements or the capture's cartridge revision.

## Delta summary

Prepare three-row units by class and physical footprint. A field
encounter uses the resulting attack profiles and can end with a losing
formation forced back. Enter a stronghold to take control separately,
with alignment and local morale distinguishing the outcome.

## New facts

An action profile depends on class and the effective encounter row.
The side that takes less damage can win without wiping out its opponent.
An independent territorial step transfers the site and classifies that transfer.

## New genes

- SYS-2302 — Resolve class-specific attacks and allowances from a formation row.
- SYS-2303 — Settle a surviving exchange by damage received and displace the loser.
- SYS-2304 — Classify stronghold control by unit alignment and local morale.
- CON-959 — Limit a slot formation by member count and large-member footprint.
- INF-770 — Reveal stronghold allegiance and local morale before entry.
- OBJ-436 — Secure a designated stronghold separately from winning nearby combat.

## New combinations

None. The scan found no supported proper subset.

## Taxonomy changes

[Taxonomy Change 632](../../../research/taxonomy-changes/TAXONOMY_CHANGE_632.md)
records the new rules and their boundaries.

## Follow-up

Use matched formations to isolate contact direction from class, row
and ordinary battle policy on the original Japanese release.

## Next recommended game

`GAME-0895` — Sable, commercial Xbox Series X|S release.
