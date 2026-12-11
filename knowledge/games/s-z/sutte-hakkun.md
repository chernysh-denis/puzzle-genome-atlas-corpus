---
game_id: GAME-0955
slug: sutte-hakkun
game_title: "Sutte Hakkun"
analysis_status: reviewed
reviewed: 2026-12-09
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1112
  system:
    - SYS-1363
    - SYS-2400
    - SYS-2401
  constraint: []
  information:
    - INF-814
  objective:
    - OBJ-458
  time:
    - TIM-003
---

# Game: Sutte Hakkun — Reuse the red lift for both Stage 1-2 shards

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Ride the red block, take back its colour while it is high and inject the colour
again to raise the lift's starting position. Reach the left shard, then make a
lift with the other block to reach the remaining shard.

## Analysis scope

- Version / ruleset: full Japanese Super Famicom retail cartridge,
  June 25, 1999, `SHVC-BSHJ-JPN`. Use the ordinary Stage 1-2 in the
  first island, with no hint or quick save used. The console family
  maps to `PLAT-SUPER-NINTENDO`.
- Entry: reset Stage 1-2. The lower area starts with one red block
  and an intervening ledge. A second, transparent block is near the
  higher wall on the right. The two required Rainbow Shards are on
  separate high ledges.
- Primary decision loop: jump between reachable surfaces. Use a red
  block as a lift, remove red at a useful height, then inject it back
  to start a two-block vertical cycle from the new position. Reach
  the left shard. Reclaim the same red and apply it to the second
  block for the right shard.
- Exit: touch the second required shard and end the ordinary stage.
  An optional score improvement or a separate exit is outside the
  clear condition.
- Included: direct movement and jump, colour uptake and injection,
  the red path, moving support, stopping and re-anchoring by removing
  and reapplying paint, the live counter and the two-shard clear.
- Excluded: physically carrying an entire block, blue and yellow routes,
  red Makkun's different effect, unrelated stages and bonus routes,
  high scores, hint penalties and version-specific replay features.
- Direct-play status: no independent cartridge session. Nintendo's
  stage images and rules, the developer's dated record, the archived
  stage map and a cartridge-era walkthrough support the boundary.
  Exact contact, movement frame counts and speedrun variants are unmeasured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| SH-001 | The standalone Japanese Super Famicom cartridge was released on June 25, 1999, after the Nintendo Power release. | Confirmed | Direct | High | P1, P2, S1 |
| SH-002 | The ordinary Stage 1-2 contains two rainbow shards on opposing ledges and two blocks, with one already red. | Confirmed | Corroborated | High | P3, S2, S3 |
| SH-003 | Hakkun moves and jumps under direct control and can use the default beak input to withdraw and inject colour. A red block supports Hakkun during vertical travel. | Confirmed | Corroborated | High | P3, P4, S2 |
| SH-004 | A red block repeatedly rises two block heights from the injection position and returns. Removing its red stops it transparent at the current position. Reapplying red creates a cycle from that preserved height. | Confirmed | Corroborated | High | P4, S2 |
| SH-005 | The documented route uses the first block and renewed red to reach the left shard, then reuses the red on the second block for the right shard. | Confirmed | Corroborated | High | P3, S2, S3 |
| SH-006 | The stage shows remaining shards. Acquiring all the required shards clears it. The displayed points can fall with actions without imposing a time-out that ends the attempt. | Confirmed | Corroborated | High | P1, P4, P5, S2 |

## Basic data

- Release / origin: Nintendo and indieszero.
- Platform: the Japanese retail ROM cartridge for Super Famicom,
  `SHVC-BSHJ-JPN`, retail barcode `4902370504095`.
- Mechanical family: `FAM-007`, physics and object manipulation. The
  altered motion and supported height of a block make a new jump reachable.
- Primary sources:
  - **P1** [Nintendo's original cartridge product page](https://www.nintendo.co.jp/n02/shvc/bshj/index.html),
    release boundary, role of blocks and stage pickups.
  - **P2** [indieszero release chronology](https://indieszero.co.jp/product/01),
    confirms the full June 25, 1999 release and separates earlier broadcast
    and writeable versions.
  - **P3** [Nintendo's original Stage 1 series screenshots](https://www.nintendo.co.jp/n02/shvc/bshj/gam1.html),
    especially the Stage 1-2 image and its red block, ledges and transparent block.
  - **P4** Nintendo's later Virtual Console reference for original play,
    [stage rules](https://www.nintendo.co.jp/wii/vc/vc_sh/vc_sh_03.html)
    and [colours](https://www.nintendo.co.jp/wii/vc/vc_sh/vc_sh_05.html).
    Distinguish the rules documented there from any emulation features.
  - **P5** [Nintendo's Japanese manual, gameplay section](https://www.nintendo.co.jp/data/software/manual/man_JCRJ_00.pdf#page=9),
    identifies the score, colour and outstanding shard indicators.
- Secondary sources:
  - **S1** [GameFAQs Japanese cartridge release entry](https://gamefaqs.gamespot.com/snes/571535-sutte-hakkun/data),
    product code, date and retail barcode.
  - **S2** [Aisien's Super Famicom walkthrough](https://gamefaqs.gamespot.com/snes/571535-sutte-hakkun/faqs/56632),
    controls, untimed clearance and the left-then-right red reuse in Stage 1-2.
  - **S3** [Vervalkon's stage map](https://www.vgmaps.com/Atlas/SuperNES/SutteHakkun(J)-Stage1-2.png),
    checks the starting block positions and the two ledges.
- Claim IDs: SH-001–SH-006.

## Mechanical decomposition

### Action Genes

- `ACT-008`: move Hakkun to each reachable support and jump from it
  to reach the next ledge or shard.
- `ACT-1112`: take colour with the beak, carry the colour and inject
  it into the same or another reachable transparent block.
- Claim IDs: SH-003–SH-005.

### System Behaviour Genes

- `SYS-1363`: the cyclic platform carries Hakkun while he remains
  on top. He can leave it by jumping when the ledge is in reach.
- `SYS-2400`: red converts the transparent block to a lift with a
  two-block rising stroke and return from the point of injection.
- `SYS-2401`: remove colour to leave the block at its current height.
  Reapplying colour starts from there, so the next top can be higher.
- Claim IDs: SH-003–SH-005.

### Constraint Genes

- Reach, jumping geometry, colour eligibility and the two-block stroke
  belong to their actions and rules. No movement length in frames is asserted.

### Information Genes

- `INF-814`: see whether the block is coloured and what motion to
  expect. Check the required shard count separately from the score.
- Claim IDs: SH-003, SH-006.

### Objective Genes

- `OBJ-458`: acquire both required shards. The second pickup clears
  the stage without travelling to another destination.
- Claim IDs: SH-002, SH-005, SH-006.

### Time Genes

- `TIM-003`: land or withdraw colour at a useful phase while the
  block travels. This local timing window repeats, and the stage has
  no deadline.
- Claim IDs: SH-003–SH-006.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| A red block is below the intervening ledge | Jump onto the support while it is in reach | The block lifts Hakkun, making a higher landing accessible | SH-002, SH-003 |
| The first red block is currently high | Withdraw the colour while in reach | The transparent block holds its current height, and red is carried | SH-003, SH-004 |
| The block stands transparent at that height | Put the red back into it | Its path starts at the higher position and reaches higher on the next ascent | SH-004, SH-005 |
| The first lift puts the left ledge in reach | Jump off and touch the left shard | The shard credits and one remains. The stage is still in progress | SH-005, SH-006 |
| The first shard is credited, red is recoverable and the other block is transparent | Recover red, descend and apply it to the second block | The second block moves vertically and acts as a lift for the right ledge | SH-004, SH-005 |
| The right shard is the only remaining one | Jump from the second lift to reach it | The last pickup clears Stage 1-2 | SH-005, SH-006 |

## Strategic and experiential structure

The initial red block is both transport and the source of a reusable
capability. Taking its red interrupts the live cycle without undoing the
gained height. Reapplying red can raise the useful range, and transferring it
to the second block changes which ledge is accessible. The visible shard
count distinguishes partial progress from the clear.

## Replay and variation

Start the unmodified cartridge at Stage 1-2. Watch one complete red cycle
from a safe ledge. Compare taking the colour near the bottom with taking
it near the top, then apply it again from the resulting position.
Reach the left shard, recover red and apply it at the other block.
Do not count a score change as a shard pickup. The documented sequence
shows a valid route without claiming a unique solution or minimum input count.

## Adjacent systems and history

Blue produces horizontal motion and yellow produces diagonal motion.
Those colours and colour-sensitive creatures have distinct routes outside
Stage 1-2. The cartridge has a score challenge, but a smaller remaining
score does not by itself prevent a two-shard clear.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-1112 | Move and jump while retrieving and applying colour |
| System Behaviour | SYS-1363, SYS-2400, SYS-2401 | Carry a supported rider, set a cycle by colour and restart from a new origin |
| Constraint | None | Reach and colour eligibility are parameters of the scoped actions |
| Information | INF-814 | Read the block state and remaining shards |
| Objective | OBJ-458 | End the level at the last required pickup |
| Time | TIM-003 | Act at a chosen phase of live block movement |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `954` (`GAME-0001`–`GAME-0954`).
- Exact genome matches: none.
- Tied near matches: `GAME-0739` — Ratchet & Clank: Rift Apart (`3 / 13 = 0.230769`).
- Supported combination subsets: none.
- Scan date: 2026-12-09.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Ratchet & Clank: Rift Apart (GAME-0739)](../m-r/ratchet-and-clank-rift-apart.md) | ACT-008, SYS-1363, TIM-003 | Both move directly on timed platforms that carry the rider. Rift Apart uses authored support routes and a tether to its rift landing. Sutte Hakkun can stop its lift by withdrawing colour, start a new vertical path there and transfer red to another block for the remaining shard. | Near, `0.230769`. |

## Taxonomy impact

- Add `ACT-1112`, `SYS-2400`, `SYS-2401`, `INF-814` and `OBJ-458`.
  Reuse three existing genes. See
  [Taxonomy Change 691](../../../research/taxonomy-changes/TAXONOMY_CHANGE_691.md).

## Negative results

- `ACT-549` resolves an inhaled body by swallowing or expelling a projectile.
  Here Hakkun withdraws colour and injects it into a retained world object.
- `OBJ-328` requires collection before expiry. Stage 1-2 has no such
  deadline. The score is separate.
- `OBJ-025` uses one fixed progress token to credit the room. The first shard
  here is insufficient because another member of the same local set remains.
- No combination is a proper subset of this signature.

## Delta summary

Use red to create a vertical support, stop and recast it from an elevated
position, then reuse the red on another block to reach the final shard.

## New facts

- [Confirmed | Corroborated | High] Extracting colour holds the block
  in place and allows the next injection to start a new path (SH-004).
- [Confirmed | Corroborated | High] The full level needs both local
  shards. Reaching the first is only partial progress (SH-005, SH-006).

## New genes

- [Observation | Corroborated | High] Colour transfer, route activation,
  position retention and re-anchoring, the readout and the local clear.

## New combinations

- No new combinations.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_691` records five
  new boundaries and three reuses.

## New questions

- What exact nearby positions allow colour transfer while a block is moving?
- Do both shard orders admit the same minimum action cost?
