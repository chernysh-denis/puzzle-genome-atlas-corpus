---
game_id: GAME-0884
slug: popful-mail
game_title: Popful Mail
analysis_status: reviewed
reviewed: 2026-12-05
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-161
    - ACT-228
  system:
    - SYS-1365
    - SYS-2288
  constraint: []
  information:
    - INF-119
    - INF-179
  objective:
    - OBJ-080
  time: []
---

# Game: Popful Mail — Tatt against Boney Rubbler

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
In Fossil Rock, Tatt can send a shot at the mounted guardian's head
from a jump before the sword reaches him. A hit can break the mount
apart temporarily, changing the threat on the next pass.

## Analysis scope

- Version / ruleset: Working Designs' commercial North American English
  Sega CD release, disc family T-127035, February 1995. Sega adapted
  the Falcom original. Select the US release without a balance patch.
  The two recordings do not identify a physical pressing, executable
  checksum, emulator or exact hardware configuration.
- Entry: Fossil Rock, on the cave approach to Boney Rubbler after
  Tatt has joined. Mail and Tatt are available through Player.
  Equip Tatt's Dyno Cane for the guide's reproducible route. Its
  exact equipment name is specified by G1; the footage shows the
  projectile and HUD rather than a labelled item inspection.
- Primary decision loop: select Tatt, take a viable position on
  the cave floor and track the mounted attacker's returning passes.
  Face the approach, jump to line up a shot with the rider's head
  and fire across the gap. Watch the mount's state, enemy HP and
  recovering Arms before choosing whether and when to repeat.
- Success: the guardian's displayed HP reaches zero and the defeat
  is acknowledged. The Prison Key notice follows. Walk right to
  reach the captive Gaws and their dialogue. Stop at that handoff.
- Included: transfer of direct control, local running and jumping,
  the cane projectile, the regenerating Arms bar, the reversible
  change in the guardian's body and dangerous pass, defeat and
  the separate walk to the captives.
- Excluded: the earlier recruitment and ladder errands as decision
  loops, shop prices and upgrades, exact hit regions and recovery
  timers, late weapons, the disjoint key for Wind Cave, subsequent
  village conversations, other platforms and the Japanese Mega-CD
  version. Mail-only tactics are not established by this packet.
- Direct-play status: no personal Sega CD or emulator play. The
  original US booklet, contemporaneous guide and two attributed
  English gameplay recordings support the sequence. The game
  recordings were inspected as background frames without audio.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| PM-001 | The target is Working Designs' North American Sega CD release, disc family T-127035, in English. Sega handled the CD adaptation of the Falcom original. The 1994 copyright is distinct from the February 1995 US release record. | Confirmed | Corroborated | High | M1 US guidebook and credits, R1 disc catalogue, G1 publisher interview and credits, W3 release and hardware account. |
| PM-002 | The Action Menu's Player command becomes available when another character joins. Selecting the available Tatt moves direct control from Mail to Tatt without starting a different run. His cane fires a ranged projectile. | Observation | Corroborated | High | M1 PDF pp. 12–13 and 21, W1 at about 1:16:27–1:16:33, G1 printed pp. 5 and 26. |
| PM-003 | A shot with an expendable weapon reduces Arms. When the bar empties, that weapon cannot fire; it recovers with waiting. Tatt can jump and send a shot toward Boney Rubbler's head from outside sword reach. The HUD separately shows active character HP, Arms and enemy HP after contact. | Observation | Corroborated | High | M1 PDF p. 15, G1 printed p. 26, W1 about 1:16:42–1:17:57, W2 about 1:01:25–1:02:05. |
| PM-004 | Eligible head hits separate the mounted attacker. The visible horse front and sword-bearing rider no longer operate as a single attacking body. The joined mounted form can return if the player allows an opening, so a partial break can be worth maintaining even though HP remains above zero. | Observation | Corroborated | High | G1 printed pp. 26–27 and W1 about 1:16:57–1:17:35, W2 about 1:01:33–1:01:57. Exact recovery conditions are not derived from the sampled frames. |
| PM-005 | Enemy HP reaches zero and a named defeat receipt follows. The Prison Key is acknowledged in W2 before the player moves right to the prisoners and starts dialogue. The separate key later used in Wind Cave is outside this fight. | Observation | Corroborated | High | W1 about 1:17:50–1:18:19, W2 about 1:02:04–1:02:50, G1 printed pp. 26–27. |

## Basic data

- M1: [Working Designs North American Sega CD booklet](https://segaretro.org/images/c/c7/Popfulmail_mcd_us_manual.pdf).
  Scanned English original. PDF pages 12–13 identify Action Menu
  equipment, status and Player selection. Page 15 documents the
  Arms bar and alternating enemy HP display; page 21 lists
  Tatt's cane weapons. Page numbers here count the scanned cover.
- P1: [Sega's archival Popful Mail product page](https://www.sega.jp/mdmini2/soft/popful-mail.html).
  Labels the Japanese Mega-CD edition, not the North American disc.
  The linked Japanese manual credits the Falcom original and Sega's
  adaptation. Its balance and timing are outside this analysis.
- R1: [Release and disc identity catalogue](https://titlescreen.org/release/rt0c12yk/popful-mail).
  Records the US release family T-127035 and multiple date fields.
  The detected RE disc hash does not authenticate either recording.
  The scoped identity uses the month and year agreed by W3 and
  the [commercial release record](https://www.mobygames.com/game/12664/popful-mail/releases/).
- G1: [Popful Mail: The Official Strategy Guide](https://segaretro.org/images/6/69/Popful_Mail_Official_Strategy_Guide.pdf#page=28),
  J. Douglas Arnold and Brian Goss, 1995. Printed pp. 26–27
  document the Fossil Rock approach, Tatt's Dyno Cane, the
  positional head shot, temporary loss of the horse front and
  the captive Gaws beyond the fight. Credits and Victor Ireland's
  publisher interview are contextual sources for the US adaptation.
- W1: [Última Vida's complete Sega CD playthrough](https://www.youtube.com/watch?v=Lz9f24nuHsE&t=4586s),
  May 11, 2023. Shows Mail on the approach, Player selected near
  1:16:27 and Tatto in the HUD after the menu around 1:16:31.
  Shows repeated shots, changing body state, defeat and the
  conversation with the Gaws. The on-screen game text is English.
- W2: [NintendoComplete's Working Designs playthrough](https://www.youtube.com/watch?v=6UXDfwT2xDo&t=3685s),
  April 11, 2019. Enters as Tatt and reaches zero enemy HP near
  1:02:04. The named defeat is followed by a Prison Key notice
  near 1:02:19 and the captive dialogue by 1:02:50.
- W3: [Elijah Miller's hardware run and commentary](https://speeddemosarchive.com/PopfulMail.html),
  July 14, 2008. Identifies North American retail context and a
  Model 1 Sega CD with a Model 2 Genesis. Explains his first
  switch to Tatt at Boney Rubbler. Used as a written witness.
- Family: `FAM-009`. Choose a live attack position and
  maintain a more favourable opponent state across its next passes.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Move on the cave floor, jump to align the weapon
  with the elevated target and walk onwards after victory. PM-003,
  PM-005.
- `ACT-161` — Face the incoming rider and release the current
  cane's projectile from an aligned height. PM-002–PM-004.
- `ACT-228` — Use Player to transfer direct control to the
  available Tatt on the same route. PM-002.

### System Behaviour Genes

- `SYS-1365` — The cast spends Arms rather than the character's
  survival HP. Wait between bursts to recover the weapon reserve.
  Another shot is unavailable at an empty bar. PM-003.
- `SYS-2288` — A compatible head hit separates the moving
  opponent's mounted body. This removes the assembled sword
  pass for the interval. The linked body can re-form if the
  pressure lapses, and a renewed hit can break it again. PM-004.

### Constraint Genes

- None isolated. Depletion and eligibility are already part of
  the reserve and hit-resolution behaviours. Exact hit bounds
  and timers were not independently measured.

### Information Genes

- `INF-119` — The HUD shows who is controlled, which weapon is
  readied, remaining health and Arms. The contextual enemy panel
  lets the player distinguish a body-state change from defeat. PM-002–PM-005.
- `INF-179` — The visible cave floor, current heading, shot
  flight and intact or separated silhouette guide the next approach.
  The camera does not disclose every off-screen turn. PM-003–PM-005.

### Objective Genes

- `OBJ-080` — Defeat the guardian, take the opened route to the
  right and reach the captive Gaws as the next authored handoff. PM-005.

### Time Genes

- None separately isolated. Real-time passes and the recovery
  opportunity participate in PM-003 and PM-004 without warranting
  an independently measured deadline gene.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| Tatt has joined, Mail is controlled and the fight remains ahead | Open Action Menu and choose Tatt through Player | The cave state continues with Tatto in the HUD and the cane available. | PM-002 |
| The mounted sword carrier approaches along the cave floor | Face its approach, jump to head height and fire the aligned shot | The projectile can land before close sword range. Arms falls and the hit updates enemy feedback. | PM-003 |
| The target is alive after an eligible hit | Let the resulting pass continue and read the separate shapes | The horse front and sword-bearing section can pass separately. The intact rider may return when the shot pressure lapses. | PM-004 |
| The enemy remains alive with a low Arms bar | Wait with space for another pass, then realign and shoot again | Arms recovers while health is a separate value. Repeated head hits reduce the live enemy total and can repeat the separation. | PM-003–PM-004 |
| An eligible shot reaches the final remaining HP | Observe the named defeat and Prison Key, then walk right | Tatt reaches the captive Gaws and their dialogue. The key notice does not move the player there. | PM-005 |

## Strategic and experiential structure

Tatt's projectile makes the jump an aiming decision. The purpose is
to align with the rider while retaining enough space before the sword
approach. A separated horse front can still move through the cave,
so losing the assembled sword threat is distinct from the enemy
ceasing to move. More shots drain Arms; leaving an opening to refill
can let the mounted form return. Both witnesses show a successful
Tatt route. They establish neither a mandatory character nor a
guaranteed no-hit strategy.

## Replay and variation

W1 enters after a visible protagonist switch and keeps full
displayed health through the sampled exchange. W2 enters already
as Tatt with 90 HP. Both show partial body changes at positive
enemy HP and a later defeat receipt. Their gold totals and exact
shot timings differ. No cross-region damage ratio or fixed cadence
is inferred from these recordings.

## Adjacent systems and history

The prior rescue errands are entry context. Mail's other
weapons and Gaw's later playable movement give separate
comparison subjects. The later Wind Cave gate uses a different
key as documented by the Fossil Rock guide. That gate, the
rest of the campaign and later hardware editions are not
part of this genome.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-161`, `ACT-228` | Ground approach, jump alignment, cane shot and available protagonist transfer |
| System Behaviour | `SYS-1365`, `SYS-2288` | Arms reserve and reversible linked-body breakup after an eligible hit |
| Constraint | None | Reserve checks and compatible impacts are represented with their behaviours |
| Information | `INF-119`, `INF-179` | Active character, health and weapons plus visible cave and rider states |
| Objective | `OBJ-080` | Guardian result and separate arrival at the captive Gaws |
| Time | None | Enemy passes and Arms recovery without a measured independent clock |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `883` (`GAME-0001`–`GAME-0883`).
- Exact genome matches: none.
- Tied near matches: `GAME-0612` — Pipistrello and the Cursed Yoyo (`4 / 17 = 0.235294`); `GAME-0695` — Terranigma (`4 / 17 = 0.235294`).
- Supported combination subsets: none.
- Scan date: 2026-12-05.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0612` — Pipistrello and the Cursed Yoyo | `ACT-008`, `ACT-161`, `INF-179`, `OBJ-080` | Both place a player-directed tool and an encounter before route handoff. Pipistrello first learns a detached yo-yo throw and uses it on crossing switches before the sealed hammer-foe room. Popful Mail transfers control to a currently available mage and uses his recovering ranged weapon to split one live guardian. | Near, `0.235294` |
| `GAME-0695` — Terranigma | `ACT-008`, `ACT-161`, `INF-119`, `INF-179` | Both use displayed resources, visible positions and direct weapon strikes. Terranigma moves Ark and his spear around four rolling Huballs to open a restoration chamber. Popful Mail alternates shots and waits against one returning mounted rival whose sword threat can be temporarily disrupted. | Near, `0.235294` |

## Taxonomy impact

`SYS-2288` captures a reversible linked-body loss of offensive
function. The remaining body can continue to traverse the field.
Ordinary hit stun, exposed hitboxes and permanent scored part
destruction do not express that split and recovery. The active
character transfer, reserve and eventual route completion reuse
existing definitions.

## Delta summary

Choosing Tatt trades a close approach for shots that can meet the
rider's head from a distance. Breaking the joined horse changes
the threat temporarily, while defeat and the captive handoff
remain additional steps.

## New facts

- PM-002 observes a protagonist transfer at the cave approach.
- PM-003–PM-004 show separate Arms and HP values and linked-body
  breakup before the guardian is defeated.
- PM-005 places the acknowledged Prison Key between victory and
  the later dialogue in W2.

## New genes

- `SYS-2288` — Temporarily split a hostile assembly and suppress its joined attack.

## New combinations

- None. No verified proper subset matches the eight-gene packet.

## Taxonomy changes

- [Taxonomy Change 622](../../../research/taxonomy-changes/TAXONOMY_CHANGE_622.md).

## Negative results

- No proof that Tatt is the only legal fighter, that every part
  takes the same damage or that a missed pass always reforms
  the horse after an exact number of frames.
- No evidence that Arms zero defeats the player or that the
  change of silhouette alone wins the encounter.
- No claim about the disc pressing, window timing equivalence
  between Japanese and North American copies or the earlier
  computer releases.

## Follow-up

Continue Selection 081 with [GAME-0885, Promise Mascot Agency](../../../docs/RESEARCH_PLAN.md)
on its commercial Windows Steam release. Trace a scheduled job
from assignment to settlement or intervention.
