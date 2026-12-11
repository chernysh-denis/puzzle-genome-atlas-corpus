---
game_id: GAME-0979
slug: samurai-shodown
game_title: Samurai Shodown
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-295
    - ACT-296
  system:
    - SYS-215
    - SYS-522
    - SYS-2426
    - SYS-2427
  constraint: []
  information:
    - INF-209
    - INF-210
  objective:
    - OBJ-099
  time:
    - TIM-003
---

# Game: Samurai Shodown — Absorb hits, fill POW and strike while enraged

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Damage costs vitality and moves the recipient toward temporary
rage. Reaching MAX automatically strengthens ordinary attacks for
a limited time. The fighter still has to find and land a hit.

## Analysis scope

- Version / ruleset: the original Japanese July 7, 1993 Neo Geo
  MVS release, titled Samurai Spirits (サムライスピリッツ),
  `PLAT-NEO-GEO-MVS`. The recorded setting is MVS Level 4.
- Entry: start the first CPU bout in the observed route as Haohmaru
  against Earthquake in the canyon. Each has vitality and POW.
- Primary decision loop: read incoming movement, close or hold
  distance, guard or commit a slash. Read the vitality cost and
  the separate POW response to being hit. After automatic MAX,
  find an eligible hit before rage expires.
- Exit: the second round times out with Haohmaru ahead in vitality.
  The second round marker settles the bout.
- Included: ordinary direct attacks and guard, recipient-side POW from
  damage, automatic rage and a slash during rage, round clock and result.
- Excluded: exact multipliers, character-specific meter rates, weapon
  loss and special inputs, item drops, later bouts, the AES and CD ports,
  and later entries' deliberate rage activation and weapon-breaking moves.
- Direct-play status: no independent cabinet or emulator run.
  Japanese MVS-branded emulated play, the original operator manual
  and SNK's title archive support the scope. The game ROM checksum
  and an equal-hit damage comparison are unavailable.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SS1-001 | SNK dates the full Japanese MVS Samurai Spirits to July 7, 1993. The recorded title screen is Japanese and the play capture displays Level 4. | Confirmed | Corroborated | High | P1, P2, R1 |
| SS1-002 | Move or guard relative to the other fighter and commit attacks separately. The side view shows spacing and poses. The HUD shows vitality, POW, shared clock and won rounds. | Confirmed | Corroborated | High | P1, P2, R1 |
| SS1-003 | Damage advances the struck fighter's separate POW gauge. In round two Earthquake's attacks reduce Haohmaru's vitality and bring Haohmaru to the visibly enlarged rage indicator. | Confirmed | Corroborated | High | P1, P2, R1 |
| SS1-004 | Reaching MAX automatically raises ordinary attack power for a limited interval. Haohmaru's slash hits airborne Earthquake while his rage indicator is still active. This trace does not isolate the damage multiplier. | Confirmed | Corroborated | High | P1, P2, R1, S1 |
| SS1-005 | A finishing strike settles round one. Vitality and clock restart for round two. The clock expires with Haohmaru ahead and awards his second round marker. | Confirmed | Corroborated | High | P2, R1 |

## Basic data

- Release / origin: SNK's original weapons-based arcade duel.
- Mechanical family: `FAM-010`, real-time system pressure. Both
  fighters can change position and threaten attacks as the shared
  clock advances. A contact outcome can create an immediate
  opportunity to switch from defence to attack.
- Primary sources:
  - **P1** [SNK's Japanese Samurai Spirits title archive](https://samuraianiv.snk-corp.co.jp/title/samurai-spirits1/index.php),
    release, four-button inputs and the automatic full rage rule.
  - **P2** [Original SNK MVS operator manual](https://culturejv.com/m/games/neogeo/manuals/samsho.pdf),
    duel display and round rules, and the gauge explanation on
    printed page 17.
- Recorded play:
  - **R1** [Replay Burners / KIN, Japanese MVS recording](https://www.youtube.com/watch?v=MhhqCtf_IBA&t=114s),
    emulated on MAME32Plus! 0.100 according to the upload. At 1:54
    Haohmaru's final slash empties Earthquake's vitality in round one.
    At 2:15 both begin round two with restored vitality. At 2:40
    Earthquake extends the chain toward the guarding Haohmaru. At
    2:58–3:00 Haohmaru loses vitality as the enlarged rage indicator appears.
    Around 3:04.5–3:05.2 the screen flashes as Haohmaru catches airborne
    Earthquake with a slash. Haohmaru's score rises from 17,930 to 17,980,
    Earthquake's small remaining vitality falls, and Haohmaru's red
    rage display remains visible. At about 3:10 time runs out.
    The two won-round markers are both visible by 3:16.
- Secondary source:
  - **S1** [Scott Fujimoto's Samurai Shodown FAQ](https://www.neo-geo.com/wiki/index.php?title=Samurai_Shodown_FAQ_by_Scott_Fujimoto),
    basic combat inputs and character-specific relative changes
    in attack strength during rage.
- Official access: [SNK's Samurai Shodown NeoGeo Collection](https://www.snk-corp.co.jp/us/games/ssngc/)
  includes a selectable Japanese MVS version.

## Mechanical decomposition

### Action Genes

- `ACT-008`: move to change distance along the fighting floor. SS1-002.
- `ACT-295`: commit a directly controlled ordinary attack. SS1-002, SS1-004.
- `ACT-296`: guard relative to the opponent's side. SS1-002.

### System Behaviour Genes

- `SYS-215`: resolve an attack against live opponent position and guard,
  including contact, vitality loss and knockback. SS1-002–SS1-004.
- `SYS-522`: settle a round by depletion or clock and restore the
  combat state for the next round when needed. SS1-005.
- `SYS-2426`: a hit that harms a fighter advances that fighter's
  dedicated rage meter toward MAX. SS1-003.
- `SYS-2427`: MAX starts temporary enhanced ordinary attack power
  automatically. The timer can run out without a landed attack. SS1-004.

### Information Genes

- `INF-209`: show facing, relative reach and attack or guard posture in
  the shared side view. SS1-002.
- `INF-210`: expose both vitality bars and POW states, as well as the
  shared clock and won-round markers. SS1-002, SS1-005.

### Objective Genes

- `OBJ-099`: win the required round count against the same opposing
  fighter. SS1-005.

### Time Genes

- `TIM-003`: movement, attacks and guarding resolve in real time
  as the round clock continues. SS1-002, SS1-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| First round, both fighters active | Move relative to the opponent, hold guard or strike within reach | Spacing and defensive posture affect how the attack resolves | SS1-002 |
| Earthquake near depletion | Haohmaru lands the ending slash | The first round marker is credited. Both fighters start round two with full vitality | SS1-005 |
| Haohmaru below MAX in round two | Earthquake hits Haohmaru during the late exchange | Haohmaru loses vitality and his own POW reaches the automatically activated rage state | SS1-003, SS1-004 |
| Haohmaru recovered and visibly enraged | Catch airborne Earthquake with a slash before expiry | The hit lands during the enhanced-attack window. The display stays active afterward | SS1-004 |
| Clock about to expire, Haohmaru ahead in vitality | The clock reaches zero | Haohmaru wins round two and the bout | SS1-005 |

## Strategic and experiential structure

Being struck reduces the vitality that determines survival and the
timeout comparison. It also advances a separate chance to threaten
stronger attacks. The MAX flash marks a finite window, while spacing
and guard still determine whether an ordinary strike will land.

## Replay and variation

Select the original Japanese arcade rules and Haohmaru. When paired
with Earthquake, compare the vitality and rage displays immediately
before and after received hits. At MAX, let the fighter recover and
look for an opening before the red display ends. For a clean damage
measurement, compare the same normal attack with matching opponent,
guard and contact conditions. The recorded duel supplies the state
transitions and an eligible hit, with no controlled damage comparison.

## Adjacent systems and history

Later Samurai Shodown entries add distinct ways to activate rage
or manage weapons. This early release raises attack strength at the
meter threshold automatically. The MVS manual also describes greater
susceptibility during rage. That claim is unisolated in the observed
exchange and excluded from this genome.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-295, ACT-296 | Reposition, attack and guard |
| System Behaviour | SYS-215, SYS-522, SYS-2426, SYS-2427 | Resolve hostile hits and rounds, accumulate the struck fighter's POW and activate temporary attack power at MAX |
| Information | INF-209, INF-210 | Expose relative poses and distance, vitality, POW, clock and won rounds |
| Objective | OBJ-099 | Win the required round count |
| Time | TIM-003 | Both fighters act in real time |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `978` (`GAME-0001`–`GAME-0978`).
- Exact genome matches: none.
- Tied near matches: `GAME-0351` — Street Fighter II: The World Warrior (`9 / 17 = 0.529412`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Street Fighter II: The World Warrior (GAME-0351)](street-fighter-ii-the-world-warrior.md) | ACT-008, ACT-295, ACT-296, INF-209, INF-210, OBJ-099, SYS-215, SYS-522, TIM-003 | Both stage live guard and attacks inside finite rounds. Street Fighter II separately analyses attack strength selection, special commands and stun. Samurai Shodown adds received-damage POW and a timed, automatically activated boost to normal attacks. | Near, `0.529412`. |

## Taxonomy impact

- Add `SYS-2426` and `SYS-2427`. Reuse nine existing genes.
  See [Taxonomy Change 715](../../../research/taxonomy-changes/TAXONOMY_CHANGE_715.md).

## Negative results

- MAX appears on reaching the gauge threshold during received damage
  without a separate player activation.
- The recorded rage state remains after an ordinary successful slash.
- The sampled hits use different positions and opponent states, so a
  damage ratio derived from their HUD changes would be uncontrolled.

## Delta summary

A received hit affects separate survival and rage states. Autotriggered
MAX raises ordinary attack power during a finite window. A normal attack
still requires suitable spacing and contact.

## New facts

- [Confirmed | Corroborated | High] The recipient's POW rises from
  taking damage (SS1-003).
- [Confirmed | Corroborated | High] At MAX, enhanced attack power
  comes into effect automatically and is time-limited (SS1-004).

## New genes

- [Observation | Corroborated | High] `SYS-2426`, increase the recipient's
  rage gauge from damage.
- [Observation | Corroborated | High] `SYS-2427`, automatically activate
  temporary ordinary-attack power at rage MAX.

## New combinations

- None.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_715` records
  two additions and nine reuses.

## New questions

- How much does the same clean hit change for each fighter under
  identical spacing and victim conditions at normal and maximum POW?
