---
game_id: GAME-0995
slug: sin-and-punishment
game_title: Sin and Punishment
analysis_status: reviewed
reviewed: 2026-12-11
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-810
    - ACT-1139
  system:
    - SYS-215
    - SYS-2174
  constraint: []
  information:
    - INF-835
  objective: []
  time:
    - TIM-003
---

# Game: Sin and Punishment — Return a Near Zero missile with the blade

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Keep the reticle on the gunship while a missile comes close.
The same trigger used for firing can call the blade in this context.
The missile changes appearance and flies back toward the aimed point.

## Analysis scope

- Version / ruleset: original full Japanese Nintendo 64 cartridge,
  `PLAT-NINTENDO-64`, Nintendo product `NUS-NGUJ-JPN`, released
  November 21, 2000. The game is titled *Tsumi to Batsu: Hoshi no
  Keishōsha* in Japan. The main recorded trace identifies Normal
  difficulty. The booklet describes the Type 1 mapping.
- Entry: late in the first story stage, 1-1, with the named Near Zero
  aircraft fighting Saki on the elevated roadway, gunfire active and
  the pair of faceted missiles in flight.
- Primary decision loop: move laterally and keep independent aim on
  the gunship. For the selected missile, let it reach close range,
  re-press the trigger for the blade interaction and follow the returned
  missile toward the reticle. Check the aircraft's health after contact.
- Exit: after the selected orange return reaches Near Zero and its
  displayed health changes. Stop before the next pair is intercepted
  and the boss is defeated later in the same recording.
- Included: movement and aim, the shared input, short interception
  window, eligible missile redirection, visual return cue, aircraft
  damage feedback and live timing.
- Excluded: full boss victory as a requirement of this sample, exact
  damage attribution, all attack patterns, all projectile classes,
  aim-mode damage ratios, other stage routes, later releases and
  character or multiplayer differences.
- Direct-play status: no direct cartridge play. The official Japanese
  booklet establishes the command and effect. Two Japanese-language
  recordings attributed to the Nintendo 64 show the encounter, including
  one clear return. The captured cartridge revisions are unverified.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SNP-001 | Nintendo published the Japanese Nintendo 64 cartridge as NUS-NGUJ-JPN on November 21, 2000. | Confirmed | Corroborated | High | P1, P2, S1 |
| SNP-002 | In Type 1, directional controls move the player independently of the stick's aim; holding Z fires, and pressing again in close engagement selects a sword swing. | Confirmed | Corroborated | High | P1, P3 |
| SNP-003 | A blade counter just before a compatible missile would reach the player sends it in the reticle direction. Near Zero's faceted missiles support this interaction. | Confirmed | Corroborated | High | P1, P3, R1, S2, S3 |
| SNP-004 | In the selected Normal trace a close blue missile becomes an orange return, approaches the aimed hull and is followed by a drop in the aircraft's health while the fight continues. | Observation | Corroborated | High | R1, P1, S2 |
| SNP-005 | The same early encounter also allows sustained direct fire while missiles pass the player, and a later stage handoff can follow a separate victory. | Observation | Corroborated | High | R1, R2, S2 |

## Basic data

- Release / origin: developed by Treasure with Nintendo, and published
  by Nintendo. The later Virtual Console editions are separate releases.
- Mechanical family: `FAM-009`, tactical forecast and counterplay.
  An incoming attack becomes a response opportunity if the player
  aligns the return and lands a close action before contact.
- Primary sources:
  - **P1** [Nintendo's original Japanese Nintendo 64 booklet](https://m1.nintendo.net/docvc/NUS/JPN/NGUJ/NGUJ_J.pdf#page=10).
    The control reference and printed pp. 12–13 describe the separate
    movement and reticle controls, trigger hold and re-press, and the
    three-step counter example from aim to collision. The illustrated
    example is a different encounter. Printed p. 22 describes the HUD.
  - **P2** [Nintendo's reissue reference](https://www.nintendo.com/jp/titles/20010000017471.html).
    Identifies the original 2000 Nintendo 64 game and links its booklet.
  - **P3** [Nintendo's Japanese controls reference](https://www.nintendo.co.jp/wii/vc/vc_tb/vc_tb_04.html).
    The later digital manual restates the aim-relative counter rule.
    Original controller details come from P1.
- Recorded play:
  - **R1** [ichisuke, Japanese Nintendo 64 Normal run](https://www.youtube.com/watch?v=j7EtLShmydE&t=543s),
    June 2022. Near Zero is named over a live health bar from
    approximately 8:44. Around 9:04.25 two faceted missiles approach
    on smoky paths. At 9:04.50 the close blade effect crosses the left
    missile. At 9:04.75 the large orange return is visible by Saki.
    At [9:05.25–9:05.50](https://www.youtube.com/watch?v=j7EtLShmydE&t=545s)
    it reaches the gunship amid resumed gunfire and the displayed
    health passes from 92 to 59. The life gauge remains full in that
    sequence. This span does not isolate exact return damage.
  - **R2** [N64 Archive, Nintendo 64 longplay](https://www.youtube.com/watch?v=RvP3_SzpNpM&t=521s),
    April 2022. At about 8:41.5–8:42.5 the reticle remains on Near
    Zero and two faceted missiles travel out toward the foreground as
    normal gunfire continues. The craft explodes at 8:54. This trace
    corroborates the encounter geometry and distinct attack streams.
- Supporting sources:
  - **S1** [GameFAQs regional release data](https://gamefaqs.gamespot.com/n64/366184-sin-and-punishment/data).
    Gives the Japanese cartridge product code and November 2000 date.
  - **S2** [AstroBlue's Nintendo 64 guide](https://gamefaqs.gamespot.com/n64/366184-sin-and-punishment/faqs/14085).
    Covers the separate controls, the counter, and the Near Zero
    encounter at the end of stage 1-1.
  - **S3** [d0wner's Nintendo 64 Normal guide](https://gamefaqs.gamespot.com/n64/366184-sin-and-punishment/faqs/14393).
    Identifies Near Zero's two large missiles as returnable and
    distinguishes other attack types.

## Mechanical decomposition

### Action genes

- `ACT-008`: use lateral movement to position Saki along the road
  while the camera and the aircraft govern the forward encounter.
- `ACT-810`: direct repeated gunfire with the reticle while shifting
  Saki independently along that road.
- `ACT-1139`: release and re-press the same trigger for the nearby
  blade action. The eligible missile can be met before its impact.

### System behaviour genes

- `SYS-215`: direct fire and the returned projectile deal separately
  resolved damage against the still-active gunship.
- `SYS-2174`: a sword contact converts the eligible incoming missile
  into a live outgoing attack. The booklet specifies the reticle
  direction at the return.

### Constraint genes

No separate constraint gene is admitted. Close reach, projectile
eligibility and contact timing are parameters of the scoped attack
and return.

### Information genes

- `INF-835`: distinguish the pale incoming missile, visible close
  effect and orange outgoing body before reading the changes in
  the aircraft's health bar.

### Objective genes

No separate objective gene is admitted. This bounded outcome is one
return and its contact with the ship, within a boss fight that continues.

### Time genes

- `TIM-003`: the countdown and projectile flight advance together
  while the player moves, aims and times the close strike.

## Reproducible transitions

| Before | Action | Observed resolution | What it establishes | Claim |
| --- | --- | --- | --- | --- |
| Near Zero remains active in the roadway, with reticle and player position distinct | Keep the aircraft under aim as a pair of faceted missiles approaches | Smaller gunfire and the larger smoky missile pair are simultaneously visible | The candidate return can be followed apart from ordinary fire | SNP-002, SNP-003 |
| The near missile is still hostile and entering the blade's immediate area | Press the shared Type 1 trigger again for the close action | A blade effect intersects the left missile and an orange body appears at close range | Contact changes the missile state, rather than merely removing it | SNP-003, SNP-004 |
| The orange body has turned toward the reticle on the aircraft | Follow its flight during resumed firing | The orange body reaches the hull, the craft registers damage, and the visible health drops as the fight continues | A returned projectile can reach the aimed enemy in the active encounter | SNP-004 |

## Strategic and experiential structure

- The projectile's position determines when to act. Reticle position
  determines where it goes after that contact.
- The blade attack uses a fresh press. Holding the trigger to deal
  ordinary ranged damage leaves the player with a different action at
  the moment the missile reaches close range.
- The visual change happens near Saki before the return gets to the
  hull. It separates successful interception from the later hit.

## Replay and variation

- Use the same gunship encounter in the original Type 1 mapping.
  Keep the reticle on the craft when an eligible missile reaches
  close range, and check the projectile's returned state before
  interpreting the aircraft's subsequent health readout.
- The separate longplay shows sustained direct fire while a pair
  passes. The game does not require the chosen return as a gate.
- The recorded hit overlaps resumed gunfire. The return is observable,
  but the exact isolated damage and contact-frame window are unmeasured.

## Adjacent systems and history

- The booklet exposes manual and lock-on aiming. The record depends
  only on the chosen aim direction shown during this return.
- The stage countdown can affect life at expiry under the original
  rules. Neither time expiry nor retry is reached in this segment.

## Normalised genome

| Type | Active gene IDs | Scope |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-810`, `ACT-1139` | Move, aim sustained fire and re-press the shared trigger for the blade |
| System behaviour | `SYS-215`, `SYS-2174` | Resolve live attacks and return the eligible missile |
| Constraint | none | Contact timing and eligibility are scoped attack parameters |
| Information | `INF-835` | Identify the returned projectile as it changes visual state |
| Objective | none | One observed return inside an unfinished fight |
| Time | `TIM-003` | Movement, countdown and missiles progress together |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `994` (`GAME-0001`–`GAME-0994`).
- Exact genome matches: none.
- Tied near matches: `GAME-0922` — Towerborne (`3 / 11 = 0.272727`).
- Supported combination subsets: none.
- Scan date: 2026-12-11.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0922` Towerborne | `ACT-008`, `SYS-215`, `TIM-003` | Both move an embodied player and commit attacks as a hostile encounter advances. Towerborne aligns the Sentinel with enemy lanes while Ryx fights independently. Sin and Punishment instead independently positions the reticle while the shared trigger can turn a close hostile missile back. | Near, `0.272727`. |

- New genes: `ACT-1139`, `INF-835`.
- Classification result: `New gene`.
- Evidence and reasoning: the collision-to-return rule is already
  represented by SYS-2174. The context-sensitive trigger and the
  visible change of the returned body's state add separate boundaries.

### Preserved research notes

- New genes: `ACT-1139`, `INF-835`.
- Classification result: `New gene`.
- Evidence and reasoning: the collision-to-return rule is already
  represented by SYS-2174. The context-sensitive trigger and the
  visible change of the returned body's state add separate boundaries.

## Taxonomy impact

- Registry changes: two Active genes and five reused genes.
- Taxonomy-change record: [Taxonomy Change 731](../../../research/taxonomy-changes/TAXONOMY_CHANGE_731.md).
- Candidate terms: contextual trigger re-press and visible projectile
  conversion after the strike.

## Negative results

- Return conversion does not award the selected sample a standalone
  victory or imply that all hostile shots can be returned.
- The health difference is not a clean measurement of the missile's
  individual damage.
- No verified combination is a proper subset of the scoped genome.

## Delta summary

Scope: one eligible Near Zero missile from its visible approach
to the remote damage feedback after the sword return.

## New facts

- [Observation | Corroborated | High] The returned close missile
  changes appearance before its aim-directed collision. SNP-002–SNP-005.

## New genes

- [Observation | Corroborated | High] `ACT-1139`, `INF-835`.

## New combinations

- [Observation | Direct | High] No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_731`.

## New questions

- How much health does one return remove from Near Zero on Normal
  when no other attack reaches it during the same interval?

## Next recommended game

- [Hypothesis | Limited | Medium] *NINJA GAIDEN: Ragebound*, Nintendo Switch full release.
- Optimisation criterion: follow a single Hypercharge opportunity
  from its trigger to the target it clears.
- Expected information gain: distinguish generating a temporary
  offensive state from its application to a separate target.
