---
game_id: GAME-0795
slug: blinx-the-time-sweeper
game_title: "Blinx: The Time Sweeper"
analysis_status: reviewed
reviewed: 2026-12-01
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-713
    - ACT-979
  system:
    - SYS-2143
  constraint: []
  information:
    - INF-689
  objective:
    - OBJ-394
  time:
    - TIM-003
    - TIM-050
---

# Game: Blinx: The Time Sweeper

## Analysis scope

- Version / ruleset: original commercial English North American Xbox
  disc release, October 2002. The boxed-game booklet and contemporary
  route sources define the target. No equivalence is claimed for the
  later Platinum Hits reissue, digital release or compatibility hosts.
- Structured analysis target: `PLAT-XBOX`, Time Square Stage 1,
  from the first crystal passage to the silver Cat Medal below
  the first collapsing statue.
- Entry: Blinx has the starter sweeper and ordinary control near
  the initial batch of time crystals. There is no ready Pause
  charge and the statue has not yet collapsed. The packet starts
  before the first crystal enters the batch.
- Primary decision loop: use the sweeper on the blue crescents
  and one other time crystal. Read the one-use Pause credit when
  the fourth crystal resolves the batch. Hold B, choose the
  stocked Pause and release B to spend it. With the statue
  arrested in its accessible state, run toward the recess and
  collect the medal before the effect runs out.
- Exit: the optional medal is credited while Pause is active.
  Subsequent frames show the effect end and the statue collapse.
  The ordinary monster-clearing route, portal and stage result
  are outside this local objective.
- Included: directed movement, held suction and typed batch
  selection, stocked command selection, the frozen statue and
  mobile avatar, separate stage timer and remaining effect,
  medal acquisition, and the lost access when the statue falls
  on the ordinary approach.
- Excluded: introductory scenes and unrelated ammunition tutorial,
  fight and exit requirements, buying time holders, stock overflow,
  death and recovery, exact collision and pause-duration tolerances,
  repeated visits, unlocking later bonuses, alternative Rewind
  solutions, other time controls and platform differences.
- Potential scoped modules: restoring a collapsed structure with
  Rewind, and opening a simultaneous two-switch route with Record.
- Direct-play status: no local original Xbox execution. Microsoft's
  booklet and the contemporary route guide provide the rule source.
  Two English play recordings were examined as silent frames.
  One lists the US Xbox release and leaves hardware unverified.
  The other specifies Xbox One compatibility. Exact binaries,
  game saves and physical button traces were not authenticated.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| `BTS-001` | Microsoft released Artoon's full game for Xbox in North America in October 2002. The modern digital listing is a separate release record. | Confirmed | Direct | High | P1, P2, P4 |
| `BTS-002` | Held suction collects the nearby time crystals. Four close the batch, with three matching yielding one matching control, four matching yielding two, and no credit below three alike. Collection order is immaterial. Gold is outside this batch. The initial mixed group gives exactly one Pause. | Confirmed | Corroborated | High | P2 pp. 6, 8–11 and back cover, P3 p. 15, W1 5:35–5:53, W2 3:37–3:49 |
| `BTS-003` | The player holds B to select a stocked time control and releases B to use it. Confirming Pause spends the ready use and shows a separate effect gauge. The staged prompt at the first crystal batch teaches this sequence. | Observation | Corroborated | High | P2 pp. 8–11, P3 pp. 6 and 15, W1 5:51–6:05, W2 3:48–4:05 |
| `BTS-004` | During active Pause, the statue stays in place while Blinx approaches its base. The stage clock still advances and the effect gauge falls. | Observation | Corroborated | High | P2 pp. 8–11, P3 pp. 6 and 15, W1 6:03–6:15, W2 4:04–4:15 |
| `BTS-005` | Both observed routes reach the silver Cat Medal below the statue and display its acquisition during the active Pause. The statue later collapses on the normal timeline. | Observation | Corroborated | High | P3 p. 15, W1 6:07–6:24, W2 4:06–4:20, C1, C2 |
| `BTS-006` | Waiting for the statue to collapse blocks the medal route without a separate intervention. Written routes also describe restoring it with Rewind. That is another path, outside the observed Pause solution. | Observation | Corroborated | High | P3 p. 15, C1, C2, W1 6:17–6:24 |
| `BTS-007` | The four-identical and invalid-batch outcomes are documented, while both selected captures use the three-plus-one batch. Exact effective duration is not measured across the tutorial prompts. | Observation | Direct | High | P2 pp. 10–11, W1, W2 |

## Basic data

- Release / origin: Artoon and Microsoft Game Studios, commercial
  North American Xbox release from October 2002.
- Platform: original Xbox English disc rules. Compatibility capture
  is corroborating behaviour evidence, not a change of target platform.
- Mechanical families: matching and combination (`FAM-004`), real-time
  system pressure (`FAM-010`) and ordered dependency sequencing
  (`FAM-017`). The selected batch buys a power that preserves a
  fleeting route while the avatar and stage timer progress.

### Sources and limits

- P1 — [Microsoft's October 2002 launch account](https://news.microsoft.com/source/2002/10/16/blinx-the-time-sweeper-fast-forwards-onto-store-shelves-nationwide/).
  The publisher establishes the original Xbox release, developer
  and separate time-control functions.
- P2 — [Microsoft's North American Xbox instruction booklet](https://db.hfsplay.fr/files/2020/06/02/Blinx_The_Time_Sweeper_2002_Microsoft_US_cL1IULK.pdf).
  Read the printed pages 6–11, 13 and the back-cover combinations.
  The scan attests the original controls, three-plus-one and
  four-alike outcomes, incorrect groups, clock and indicators.
- P3 — [Prima guide, The Time Sweeper Handbook and first Time Square stage](https://ogxbox.co.uk/media/com_eshop/attachments/Blinx_The_Time_Sweeper_Strategy_Guide_2004.pdf#page=17).
  The printed pages 6 and 15 describe the stage timer, initial
  three blue crystals and yellow crystal, and the statue route.
- P4 — [Microsoft's later commercial digital product](https://www.xbox.com/en-US/games/store/x/BRG51C5MWFSG).
  Links to a lawful current listing. Its 2018 storefront date
  is distinct from the 2002 target.
- W1 — [RickyC, World of Longplays English US Xbox capture](https://www.youtube.com/watch?v=3VlKav9RoE4).
  The holder is empty before collection at 5:35–5:40.
  One Pause appears at 5:51–5:53. Pause is active at 6:03,
  the medal credit appears around 6:09, and by 6:21 the
  statue is disintegrating after play returns to ordinary time.
  The recorder's [catalogue record](https://longplays.org/infusions/longplays/longplays.php?cat_id=8&longplay_id=8369)
  attributes the game to Xbox. The capture hardware is unverified.
- W2 — [WishingTikal, English play on Xbox One compatibility](https://www.youtube.com/watch?v=p9_lgiIXWx8).
  The batch resolves around 3:48. Control selection is visible
  at 4:02–4:03 and the effect at 4:04. The elapsed clock changes
  from about eight to ten seconds between 4:06 and 4:08
  while Pause is active. The medal notice appears around 4:09.
  Ordinary colour and time return around 4:20. The cut does
  not by itself establish native-disc or overall timing parity.
- C1 — [Isa's December 2002 Time Square notes](https://gamefaqs.gamespot.com/xbox/561518-blinx-the-time-sweeper/faqs/19690).
  Identifies the medal as silver and documents Pause before
  collapse or a separate Rewind recovery.
- C2 — [Meyerboy14's original Xbox Time Square notes](https://gamefaqs.gamespot.com/xbox/561518-blinx-the-time-sweeper/faqs/19727).
  Independently corroborates the lower silver-medal position
  and the two routes.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Follow the crystal path and descend to the
  reachable statue base under direct movement. BTS-002, BTS-004.
- `ACT-713` — Hold the sweeper to pull reachable time crystals
  into the current batch. Aim and approach choose eligible objects.
  The temporary batch is separate from ordinary ammunition. BTS-002.
- `ACT-979` — Hold the command input, select an eligible
  stocked time control and release to activate it at the
  chosen moment, spending one use. BTS-003.

### System Behaviour Genes

- `SYS-2143` — Resolve a full four-crystal batch by its
  matching multiplicity. Clear the batch and award the
  appropriate typed stock for a valid group. BTS-002, BTS-007.

### Constraint Genes

- The batch size, control stock and moment of access
  parameterise the admitted actions and responses. No new
  persistent inventory-capacity rule is inferred.

### Information Genes

- `INF-689` — Distinguish collected crystal slots, ready
  uses of each control, highlighted choice and the separate
  remaining effect gauge. The stage elapsed time remains visible
  on its own readout. BTS-002–BTS-004.

### Objective Genes

- `OBJ-394` — Collect the authored silver medal at the base
  during the preserved access window. The local acquisition is
  credited separately from the stage exit. BTS-005–BTS-006.

### Time Genes

- `TIM-003` — Approach and decide before the ordinary
  progression of the statue closes the route. BTS-004–BTS-006.
- `TIM-050` — Temporarily freeze environment progression
  without stopping avatar movement, stage elapsed time or the
  effect's own expiration. BTS-003–BTS-005.

## Reproducible transitions

| Before | Action | Result | Evidence |
| --- | --- | --- | --- |
| No ready Pause and fewer than four crystals held. | Sweep the four reachable crystals yielding three blue crescents and one other. | The completed batch clears and one Pause is stocked. | BTS-002 |
| The statue has not collapsed and one use is ready. | Hold B, choose Pause and release B. | That ready use is spent. The statue stays in place and the effect gauge starts. | BTS-003–BTS-004 |
| The low recess is open while the effect is active. | Move the avatar to the silver medal. | The pickup credit appears before effect expiration. The stage clock has continued during the approach. | BTS-004–BTS-005 |
| The temporary freeze has ended. | Continue in ordinary time. | The statue can collapse. The credited local pickup has already occurred. | BTS-005–BTS-006 |
| A hypothetical fourth crystal completes another batch. | Close a four-identical or a no-majority group. | The booklet specifies two same-type uses for four alike and no award below three alike. Alternate outcomes are not attributed to the filmed route. | BTS-002, BTS-007 |

## Strategic and experiential structure

- Keep the third blue crescent eligible when selecting a fourth
  input. The same four items resolve together regardless of order.
- Commit the stocked use before the passage closes and while there
  is enough remaining effect to approach the medal. Waiting out
  the freeze does not stop the overall stage clock.
- The medal is a local alternative objective. The nearby monsters
  and end portal remain a separate route even after it is collected.

## Replay and variation

- The two recorded routes have different tutorial and approach
  timings. Both display the same local acquisition during Pause.
- The alternate Rewind route described in print motivates a
  separate experiment on already collapsed geometry.
- First-visit prompts interrupt recorded wall time. They are
  not used as a measurement of the effect's numeric duration.

## Adjacent systems and history

- The booklet distinguishes lost oldest time stock at capacity from
  the separate sweeper ammunition limit. The first batch does
  not reach either capacity boundary.
- The later commercial listing records the digital release date.
  It does not establish the revisions or game state of the 2002
  disc. Rewind and Record remain separate modules.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-713`, `ACT-979` | movement, sweeper intake, held command and release |
| System Behaviour | `SYS-2143` | four inputs, matching multiplicity, typed output |
| Constraint | none | local accessibility, batch and ready stock parameters |
| Information | `INF-689` | crystal slots, use counter, choice and effect gauges |
| Objective | `OBJ-394` | named local optional medal and short access window |
| Time | `TIM-003`, `TIM-050` | ordinary collapse, separate clock and world freeze |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `794` (`GAME-0001`–`GAME-0794`).
- Exact genome matches: none.
- Tied near matches: `GAME-0391` — Uncharted 2: Among Thieves (`2 / 11 = 0.181818`).
- Supported combination subsets: none.
- Scan date: 2026-12-01.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0391` — Uncharted 2: Among Thieves | Direct traversal under changing real-time geometry. | Drake must use the remaining holds before the suspended train drops them and pull onto stable ground. Blinx constructs a consumable from matching crystals, stops the statue in place and retrieves a separate optional medal while the clock runs. | Near, `2 / 11 = 0.181818` |

## Taxonomy impact

- Three definitions reused and five added. See
  [Taxonomy Change 536](../../../research/taxonomy-changes/TAXONOMY_CHANGE_536.md).
- This addition changes no earlier signatures, combinations,
  definitions or platform registry entries.

## Delta summary

## New facts

- [Observation | Corroborated | High] The observed three-blue
  four-input batch grants one Pause.
- [Observation | Corroborated | High] The stage clock keeps
  advancing while a ready Pause holds the medal route open.

## New genes

- [Observation | Corroborated | High] Stocked time-control
  commitment, batch-majority settlement, the display split,
  local optional medal acquisition and a live-avatar world freeze.

## New combinations

- [Observation | Direct | High] No verified proper-subset combination matches.

## Taxonomy changes

- [Observation | Corroborated | High] `TAXONOMY_CHANGE_536`
  accepts the five additions within this packet.

## Negative results

- [Observation | Corroborated | High] The stage clock does
  not freeze with the statue. Selecting or spending Pause
  by itself does not credit the medal.
- [Observation | Limited | Medium] The route cannot establish
  the precise effect duration, timeout tolerance or binary parity
  between the original disc and Xbox One compatibility.

## Open questions

- Can an original-hardware capture isolate the four-identical
  and invalid-batch outcomes without tutorial interruptions?
- Does a controlled post-collapse Rewind reproduce access to
  the same silver medal before the player approaches it?

## Next recommended game

- This unit completes Selection 071 and the approved 795-game
  horizon. The next game awaits a separately selected goal.

## Why this game

- [Observation | Corroborated | High] The bounded route joins
  resource formation, a deliberately spent time control and a
  visible change in which spatial reward remains accessible.
