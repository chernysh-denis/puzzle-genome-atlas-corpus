---
game_id: GAME-0898
slug: panzer-dragoon-orta
game_title: Panzer Dragoon Orta
analysis_status: reviewed
reviewed: 2026-12-07
combination_ids: []
gene_ids:
  action:
    - ACT-161
    - ACT-562
    - ACT-690
    - ACT-691
    - ACT-1058
    - ACT-1059
  system:
    - SYS-1411
    - SYS-1412
    - SYS-2307
    - SYS-2308
  constraint:
    - CON-782
  information:
    - INF-318
    - INF-489
  objective:
    - OBJ-329
  time:
    - TIM-003
---

# Game: Panzer Dragoon Orta — the flight around Vermana

Use the canonical [vocabulary, genome signature and comparison
rules](../../../docs/ARCHITECTURE.md#canonical-vocabulary). Parameters describe
gene instances.

## Analysis scope

- Version / ruleset: English North American retail disc for the original
  Xbox, Sega catalogue number `64023`, January 2003. Use solo Main Game
  on Normal with the standard game controls. Frame captures support the
  shared encounter rules with the evidence limits recorded below.
- Structured analysis target: `PLAT-XBOX`. Episode 1, City in the Storm,
  at the first Assault Carrier Vermana fight.
- Primary decision loop: read the active view and carrier progress, turn
  the attack view when hardware passes out of sight, and choose a form
  whose firing and manoeuvring fit the new angle. Use short gun attacks
  on incoming projectiles and hold then release a grouped homing shot
  on eligible carrier weapons, shutters or hull. At a threatened angle,
  use Base Wing or Glide Wing to spend available Glide energy for a speed
  change before committing to the next attack.
- Entry and exit: start when control and the boss health bar appear
  after the approach under the searchlight. End on the defeat which
  triggers the Vermana’s crash, before acting in the next episode.
- Included: three live forms, their usable attacks and pitch/side movement,
  quarter-turn views, lateral steering in the forward view, Glide speed
  changes relative to the carrier, target acquisition, visible attack
  progress and the boss defeat.
- Excluded: the city, canyon and cog encounters before the boss, farming or
  comparing levels, Berserk as a separate attack system, total episode
  grades and save handling, the Episode 8 rematch, bonus games and
  later digital or emulated editions as reproduction targets.
- Potential scoped modules: compare the Base and Heavy volleys at the
  same form levels, or measure the separate boss approaches when
  deliberately spending or withholding Glide.
- Direct-play status: no independent North American hardware session.
  The North American instruction booklet and licensed US guide identify
  the controls and encounter. Muted background frame review covered
  an English Xbox playthrough with a visible Normal start and a
  separately labelled PAL run.
  The English video’s exact region, disc revision, hardware and controller
  inputs were not authenticated. The PAL run only corroborates shared
  mechanics. No timing or damage equivalence is inferred between regions.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| PDO-001 | The North American original Xbox retail disc is Sega 64023, released in January 2003. City in the Storm finishes its live route at the Vermana’s crash. | Confirmed | Corroborated | High | P1 pp. 12–15 and warranty; P2 pp. 24–26; P3; W1 00:39–00:46 and 09:05–14:21; S1 |
| PDO-002 | In live combat, Y advances Base Wing to Heavy Wing, then Glide Wing, then Base Wing again. Base Wing can take more simultaneous homing locks than the Heavy Wing at a matched level. Heavy Wing exchanges manoeuvrability and lock capacity for stronger attack. Glide Wing uses its larger gun sight rather than the held multi-lock laser. | Confirmed | Corroborated | High | P1 pp. 6–11; P2 pp. 8–11; W1 10:49–11:26 and 11:37–12:41; W2 11:10–12:39; S1 |
| PDO-003 | A short gun input fires without acquiring a volley. Base and Heavy Wing can hold A, sweep eligible targets and release the retained group as an aimed homing attack. Radar, sight readiness and target marks expose the pending operation. An acquired target is not itself damage. | Confirmed | Corroborated | High | P1 pp. 6–9; P2 pp. 4–9, 24–25; W1 10:49–11:26; W2 11:10–11:48; S1–S3 |
| PDO-004 | Left and right triggers quarter-turn the aiming view. The same stick steers the dragon laterally and vertically in the forward view and aims without ordinary body steering from another sector. Over the carrier path, different views reveal and track platform weapons, bay shutters and the hull. | Observation | Corroborated | High | P1 pp. 6–9; P2 pp. 24–26; W1 10:49–12:41; W2 11:10–12:39; S2–S3 |
| PDO-005 | Base and Glide Wing can spend replenishing Glide energy to accelerate or decelerate and alter relative position around a boss. Heavy Wing has no such speed change. A Glide Wing acceleration is a documented response to the carrier’s approaching mines while the authored boss flight continues. | Confirmed | Corroborated | High | P1 pp. 8–11; P2 pp. 7–9, 25–26; W1 11:37–12:41; S1–S3 |
| PDO-006 | Carrier vitality decreases through accepted damage across passes. At defeat the carrier crashes and the boss encounter closes without a separate exit object. The visible enemy bar is distinct from the dragon’s reserve and life. | Observation | Corroborated | High | P1 pp. 7, 13–15; P2 pp. 25–26; W1 09:05–14:21; W2 11:10–13:15 |

## Basic data

- Developer: Smilebit. North American publisher: Sega of America.
- Analysis target: `PLAT-XBOX`, North American retail product `64023`,
  UPC `010086640236`.
- Mechanical family: `FAM-010`, real-time system pressure. Each approach
  exposes a short opportunity to fire at one part of the carrier while
  the dragon can also act against incoming projectiles.
- Primary sources checked December 7, 2026:
  - **P1:** [Original North American Sega instruction booklet](https://manuals.plus/m/368fb2fdddafab52ade0838515ab9a1eef2949a2fc033dedf47c276f3877d306.pdf).
    Printed pages 6–11 distinguish both attack inputs, form availability,
    targeting feedback, body steering, Glide and relative positions.
    The credits and warranty identify the U.S. and Canadian Xbox disc.
  - **P2:** [Prima’s licensed US strategy guide](https://segaretro.org/images/8/86/PanzerDragoonOrta_OSG_Book_US.pdf).
    Printed pages 4–11 explain flight controls and form tradeoffs.
    Pages 24–26 document the carrier’s side shutters, frontal weapons,
    mines and defeat. The parameter table separates Base and Heavy
    simultaneous acquisition limits by level.
  - **P3:** [North American physical release details](https://gamefaqs.gamespot.com/xbox/537421-panzer-dragoon-orta/data).
    Identifies Sega 64023 and UPC 010086640236. The
    [Sega entry in Microsoft’s Xbox Store](https://www.xbox.com/en-us/games/store/panzer-dragoon-orta/c3lnp2q4422j)
    is the later backward-compatible digital edition and supplies the
    legal play link. It is not the date or media of the analysed release.
- Main witnesses:
  - **W1:** [Riptide Longplays, English commercial Xbox flight](https://www.youtube.com/watch?v=86ULuttwWYM&t=649s).
    At 00:39–00:46 the New Game menu confirms Normal. The
    searchlight scene is visible at 09:05. At about 10:25, three
    curving violet trails head toward marks on the carrier’s side.
    Around 10:38 the crew reports its damaged shutters and the
    interrupted airship launch. At 10:49–11:05 the view follows the
    carrier body at close range, then its platform weapons ahead. Around 11:13–11:26 the
    dragon silhouette, sight and bottom-left indicators differ as the
    attack continues. Around 11:37 the crew announces remote mines.
    The subsequent flank shots and the visibly changing reserve and
    weapon feedback permit comparison across forms. By about 14:18
    the carrier begins its defeat sequence. The uploader lists the
    release dates without documenting the running binary.
  - **W2:** [LongplayArchive, PAL Xbox route](https://www.youtube.com/watch?v=NgcxLXIzTLY&t=670s).
    Around 11:10–11:48 this run shows more than one marked carrier
    weapon, successive rounded or larger sights and the ship passing
    above the dragon. From 12:00 the hull passes through the attack
    view while the crew reports damage. The cited segment corroborates
    the player-facing sequence, with exact PAL timing excluded from
    the North American claim.
- Corroborating sources:
  - **S1:** [Greg Kasavin’s January 2003 Xbox review](https://www.gamespot.com/reviews/panzer-dragoon-orta-review/1900-2908662/).
    Contrasts the Base Wing spread, Heavy Wing’s few stronger grouped
    attacks and Glide Wing’s wide automatic gunfire and agility.
  - **S2:** [Thuyker’s original Xbox route](https://gamefaqs.gamespot.com/xbox/537421-panzer-dragoon-orta/faqs/23055),
    Episode 1. Covers the opening weapons, subsequent hull and shutters,
    and the decision between shooting and moving when threatened.
  - **S3:** [AGBear’s Xbox boss route](https://gamefaqs.gamespot.com/xbox/537421-panzer-dragoon-orta/faqs/22874),
    notes on alternative form choices and attacking different weapon
    positions as the flight swings around the carrier.
- Claim IDs: PDO-001–PDO-006.

## Mechanical decomposition

### Action Genes

- ACT-161: fire short rider-gun attacks at reachable projectiles and
  exposed hardware when preparing a longer lock input would cost
  the available time (PDO-003, PDO-004).
- ACT-562: change the dragon’s horizontal and vertical line within
  the corridor in the forward view as the pattern passes (PDO-004).
- ACT-690: turn the attack view by a quarter-turn to keep the
  carrier’s current side in sight (PDO-004).
- ACT-691: hold the acquisition input, sweep the reticle across
  accepted positions and release the input to launch a volley
  in Base Wing or Heavy Wing (PDO-002, PDO-003).
- ACT-1058: advance one step through Base, Heavy and Glide Wing
  with a live morph command (PDO-002).
- ACT-1059: command an eligible speed change to gain or give up a
  position around the moving carrier without simply turning to
  look at a different sector (PDO-004, PDO-005).

### System Behaviour Genes

- SYS-1411: held locks accumulate before the homing release,
  and accepted targets take damage only when the attack reaches
  them (PDO-003).
- SYS-1412: the view governs whether the directional aiming input
  also provides ordinary steering authority to the dragon
  (PDO-004).
- SYS-2307: validated Glide inputs spend available reserve
  for speed changes. It replenishes over time. Capacity and
  eligibility depend on form, with no Glide in Heavy Wing (PDO-005).
- SYS-2308: morphing replaces the current form’s combined
  flight and attack behavior. Base can field a broader group,
  Heavy has fewer stronger locks, and Glide uses its larger
  gun sight and its different movement without the grouped laser
  (PDO-002, PDO-003, PDO-005).

### Constraint Genes

- CON-782: each held multi-lock release has a finite capacity under
  its selected form and level. The guide’s level-one examples
  are eight Base entries and three Heavy entries, with no
  corresponding multi-lock entry in Glide Wing (PDO-002, PDO-003).

### Information Genes

- INF-318: the carrier’s distinct bar lets the player separate
  progress toward defeat from the dragon’s life and Glide reserve
  (PDO-006).
- INF-489: the radar shows threats in relation to the current
  sector. Sight and target marks expose the pending attack
  (PDO-003, PDO-004).

### Objective Genes

- OBJ-329: defeat the active Vermana to cause the boss encounter’s
  settlement and crash. No separate exit pickup is required (PDO-006).

### Time Genes

- TIM-003: the authored flight, carrier movement and projectile
  approach continue as the player aims or morphs. Each angle offers
  a bounded opportunity to hit the exposed part (PDO-003–PDO-006).

## Reproducible transitions

| Before | Action | Resolved state | Evidence |
| --- | --- | --- | --- |
| The carrier’s weapon platform comes into view | Hold acquisition, pass the sight over the weapons, then release in Base Wing | Pending marks become a grouped homing attack; progress is visible only after damage resolves | PDO-002, PDO-003, PDO-006 |
| A shutter or hull face appears from a flank | Turn the view and cycle to Heavy Wing, then acquire and release | The new view exposes the part to aim at. Heavy Wing uses a smaller stronger group of locks | PDO-002–PDO-004 |
| Heavy Wing is current and the carrier launches a threat | Cycle to Glide Wing and spend ready Glide energy on a speed change | Movement can change relative position and threat exposure. The selected gun replaces the multi-lock laser | PDO-002, PDO-005 |
| The threat moves past and contact with the carrier resumes | Select a lock-capable form and release attacks across the subsequent opening | Further damage drains the carrier bar; exhausting it triggers the crash | PDO-002, PDO-003, PDO-006 |

## Strategic and experiential structure

Changing the attack view exposes a target but leaves the dragon
on its current flight line. A speed change affects position relative
to the carrier. Form selection determines the next available
attack and whether that second kind of movement is an option.
A pilot can enter a side pass in Heavy Wing for damage or prepare
a Glide Wing exit while the next waves are still approaching.

## Replay and variation

Different forms handle the same platform or hull opening, and the
guides describe different choices when facing a new set of
projectiles. Keep a left or right position statement tied to its
current view and approach. The record does not make a guaranteed
starting side or an exact mine-evasion timing a rule.

## Adjacent systems and history

The [original Panzer Dragoon](panzer-dragoon.md) also rotates its
attack view and releases a held group of homing targets. Its
Episode 1 analysis keeps the authored flight authority and complete
credit closeout in scope. Orta shifts an eligible dragon’s speed
relative to the boss and changes the available weapons together with
its handling while the fight remains live.
[Panzer Dragoon Saga](panzer-dragoon-saga.md) uses deliberate
relative combat sectors and command readiness, with a pause for
command selection. Neither that pause nor its part of the role-playing
progression is required here.

## Normalised genome

- Action: ACT-161, ACT-562, ACT-690, ACT-691, ACT-1058, ACT-1059.
- System Behaviour: SYS-1411, SYS-1412, SYS-2307, SYS-2308.
- Constraint: CON-782.
- Information: INF-318, INF-489.
- Objective: OBJ-329.
- Time: TIM-003.

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `897` (`GAME-0001`–`GAME-0897`).
- Exact genome matches: none.
- Tied near matches: `GAME-0505` — Panzer Dragoon (`9 / 25 = 0.360000`).
- Supported combination subsets: none.
- Scan date: 2026-12-07.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Panzer Dragoon (GAME-0505)](panzer-dragoon.md) | ACT-161, ACT-562, ACT-690, ACT-691, CON-782, INF-489, SYS-1411, SYS-1412, TIM-003 | Both use live sector changes, bounded steering and a held homing group. Orta chooses between different weapon and movement envelopes and can alter its relative position through Glide. The Saturn analysis continues through the episode’s continue-credit settlement and next ordinary flight. | Near, `0.360000`. |

## Taxonomy impact

Eleven existing genes are reused and four added. The new input
boundaries separate live body-form cycling and positional speed
commands from view rotation and shot release. The system additions
cover Glide energy and the change of attack and movement capability
as a bundle.

## Negative results

- A larger Glide Wing sight does not enable the held,
  multi-target homing laser.
- Boss-relative Glide does not turn the encounter into free flight.
- Empty Glide energy prevents the speed operation temporarily.
  Heavy Wing does not gain it merely by waiting in that form.
- Target acquisition and boss vitality are separate signals.
- The footage does not establish every missile and mine’s
  interceptability, a guaranteed damage amount, or exact
  North American timing from the PAL witness.
- The modern Xbox Store release date describes the digital
  distribution and does not date the original disc.

## Delta summary

Read the carrier in the current sector, morph for the needed
attack or speed change, and deal damage during the next pass.

## New facts

Changing the camera and changing the dragon’s relative position
are different actions. Body form controls the kind of targeting,
how much can be acquired in a group, and the availability of
the speed change.

## New genes

- ACT-1058 — Cycle retained flight forms during a live encounter.
- ACT-1059 — Request a speed change to alter relative boss position.
- SYS-2307 — Fund relative speed changes from a recovering form-limited reserve.
- SYS-2308 — Replace flight and targeting behavior together with form.

## New combinations

None. The corpus scan found no supported proper subset.

## Taxonomy changes

[Taxonomy Change 636](../../../research/taxonomy-changes/TAXONOMY_CHANGE_636.md)
sets the boundaries of the added genes and the reuse of earlier flight rules.

## Follow-up

Measure the three form levels and energy states at the same
Vermana opening on an identified original North American system,
with button input and side/forward view recorded separately.

## Next recommended game

`GAME-0899` — Deck of Haunts, full commercial Xbox One release.
