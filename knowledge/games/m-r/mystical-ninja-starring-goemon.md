---
game_id: GAME-0939
slug: mystical-ninja-starring-goemon
game_title: Mystical Ninja Starring Goemon
analysis_status: reviewed
reviewed: 2026-12-08
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-341
    - ACT-361
  system:
    - SYS-398
    - SYS-653
  constraint:
    - CON-349
    - CON-693
  information:
    - INF-317
  objective:
    - OBJ-026
  time: []
---

# Game: Mystical Ninja Starring Goemon — The right-hand crossing to Oedo Castle

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
The broken bridge stays broken. Mokubei's Chain Pipe lets Goemon
pull himself to a marked block on the castle side of the canal.

## Analysis scope

- Version / ruleset: original English North American Nintendo 64
  cartridge NUS-NG5E-USA, released 16 April 1998. Use the regular
  early route to the transformed Oedo Castle.
- Structured analysis target: `PLAT-NINTENDO-64`. Use Goemon and
  the right-hand castle approach from the signed canal crossing.
  Leave the left-hand Fortune Doll platform outside the trace.
- Entry: reach the broken bridge approach from Nihon Bashi in Oedo
  Town before acquiring the Chain Pipe. Read the emergency sign
  at the crossing and identify the marked block on the far side.
- Primary decision loop: identify what the ordinary Pipe cannot
  reach, obtain the Chain Pipe from Mokubei and come back to the
  same break. Face the right-hand marked block from a reachable
  position, select the Chain Pipe and use it to pull Goemon across.
- Exit: Goemon has reached the right-hand supported castle path
  and can continue on foot toward the entrance.
- Included: guidance at the approach, the permanent tool award at
  Mokubei's house, the ordinary weapon selection and attachment,
  and the return to supported movement on the other side.
- Excluded: detailed Mt. Fuji climb, left-hand collection branch,
  entering the castle interior, midair chains later in the dungeon,
  combat effects, Impact's Chain Pipe, exact reach and collision
  parameters, glitches and other editions.
- Direct-play status: no independent cartridge session. The North
  American manual confirms controls and tool use. The English
  script and independent walkthroughs establish the award, sign
  and crossing route. No exact cartridge timing was measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| GOE-001 | Konami's North American cartridge NUS-NG5E-USA is the 16 April 1998 Nintendo 64 release. The manual assigns change weapon to C-Left and weapon use to B in standard stages. | Confirmed | Corroborated | High | P1 pp. 10–13; S1 |
| GOE-002 | The ordinary approach toward Oedo Castle has a break, with a sign naming the emergency Star Block and the Chain Pipe as the intended crossing. The right-hand branch goes toward the castle. | Observation | Corroborated | High | S2, S3, S5 |
| GOE-003 | Ask Mokubei at the summit of Mt. Fuji about a pipe. He awards Goemon the retained Chain Pipe, which attaches to blocks bearing the Star Mark. | Observation | Corroborated | High | P1 p. 13; S2–S4 |
| GOE-004 | Face the accessible marked block and use the selected Chain Pipe to pull Goemon toward that fixture. The ordinary Pipe or a cast without a compatible reachable block does not provide this crossing. | Observation | Corroborated | High | P1 pp. 12–13; S2–S5 |
| GOE-005 | The right-hand attachment gains the walkable route to the castle entrance. The tool remains available after arrival and can be reused at later Star Blocks. | Observation | Corroborated | High | P1 p. 13; S2, S3, S5 |

## Basic data

- Release / origin: Konami Computer Entertainment Osaka and Konami.
  Original Japanese release in 1997. The scoped North American
  cartridge followed in April 1998.
- Platform: Nintendo 64, original North American English release.
- Mechanical family: `FAM-013`, inventory and fixture dependencies.
  A retained acquired tool is applied to the addressed fixture.
- Primary source:
  - **P1** [North American Konami instruction manual](https://gamegear.net/media/canonical/console/n64/manual/mystical-ninja-starring-goemon-usa__18048.pdf),
    pp. 10–13, standard movement and weapon controls and the
    Chain Pipe attaching to certain blocks for traversal.
- Secondary sources:
  - **S1** [GameFAQs Nintendo 64 release data](https://gamefaqs.gamespot.com/n64/198022-mystical-ninja-starring-goemon/data),
    cartridge identifier, region and date.
  - **S2** [Ushiwaka's walkthrough](https://gamefaqs.gamespot.com/n64/198022-mystical-ninja-starring-goemon/faqs/26153),
    early Oedo, Mokubei at the summit, right-hand canal crossing
    and continuation to the entrance.
  - **S3** [BFish's contemporary walkthrough](https://gamefaqs.gamespot.com/n64/198022-mystical-ninja-starring-goemon/faqs/3276),
    independent confirmation of the right-hand Star Block route.
  - **S4** [Zeality's English game-script transcription](https://gamefaqs.gamespot.com/n64/198022-mystical-ninja-starring-goemon/faqs/45558),
    emergency sign, Mokubei's award and explicit Star Mark hook.
  - **S5** [Lich85's route guide](https://gamefaqs.gamespot.com/n64/198022-mystical-ninja-starring-goemon/faqs/37234),
    the pull toward marked blocks, with repeat use on the later
    continuation. Only the ordinary entrance crossing is admitted.
- Claim IDs: GOE-001–GOE-005.

## Mechanical decomposition

### Action Genes

- `ACT-008`: move Goemon to the signed crossing, line up on the
  right-hand block and continue on foot after landing.
- `ACT-341`: talk to Mokubei and choose the contextual pipe inquiry
  to obtain the tool.
- `ACT-361`: point Goemon toward an eligible Star Block and use the
  selected Chain Pipe to commit a tethered approach.
- Claim IDs: GOE-001–GOE-005.

### System Behaviour Genes

- `SYS-398`: the award retains the Chain Pipe and the ability to
  use it at compatible fixtures. Crossing does not consume it.
- `SYS-653`: contact with the compatible block attaches the chain
  and pulls Goemon toward it over the gap.
- Claim IDs: GOE-003–GOE-005.

### Constraint Genes

- `CON-349`: the right-hand crossing is available through the
  acquired Chain Pipe at the appropriate world location.
- `CON-693`: a cast needs a reachable Star Block to attach.
  A wall beside the intended block does not act as that target.
- Claim IDs: GOE-002–GOE-005.

### Information Genes

- `INF-317`: the fixed emergency sign names the Star Block and
  Chain Pipe at the blocked approach, before the player tries
  the crossing.
- Claim IDs: GOE-002, GOE-004.

### Objective Genes

- `OBJ-026`: use the newly available edge to reach the designated
  supported castle path. Acquiring the pipe alone does not
  complete the local traversal.
- Claim IDs: GOE-002, GOE-005.

### Time Genes

- No time gene admitted. Choose an origin and facing on the
  near side. There is no asserted deadline or adjustable release
  timing for this grounded use of the tool.
- Claim IDs: GOE-004, GOE-005.

## Reproducible transitions

| Before | Input or event | Result | Claims |
| --- | --- | --- | --- |
| Town side of the broken approach, without Chain Pipe | Approach and read the emergency sign | The crossing names the required tool and marked fixture. The ordinary Pipe has no tethered crossing | GOE-001, GOE-002 |
| At Mokubei's house on Mt. Fuji | Ask him about a pipe | The award adds the Chain Pipe and discloses the purpose of the Star Mark | GOE-003 |
| Back at the same canal with the Chain Pipe | Line up toward ordinary scenery instead of the marked block and use the tool | No matching anchor attaches for the crossing. Goemon must align with the valid fixture | GOE-004 |
| On the near side, facing the right-hand Star Block | Select Chain Pipe, then use the weapon at the block | Attachment pulls Goemon across toward the block | GOE-001, GOE-004 |
| Supported on the right-hand castle path | Resume ordinary movement toward the entrance | The route is gained and the Chain Pipe remains available | GOE-005 |

## Strategic and experiential structure

Seeing the castle does not make the route available. The local
sign turns the blockage into a tool requirement, and the return
to the same spot tests what the acquired tool changes. The player
still has to choose the correct bank, align, and use the pipe.
The stage geometry and the target remain in place during the pull.

## Replay and variation

From Oedo Town's Nihon Bashi crossing, approach the signed broken
bridge to the castle before visiting Mt. Fuji. Follow the ordinary
Kai Highway and summit route to Mokubei, accept the tool, and return.
At the canal take the right-hand branch rather than the left route
to the Fortune Doll. Keep Goemon active and line up toward the
marked block. C-Left cycles the current weapons and B uses the
selected one. If the chain does not attach, reposition and face
the marked block again. Stop on the supported castle path before
entering the building. The exact activation range was not measured.

## Adjacent systems and history

The Chain Pipe later serves combat and can be used in midair at
other gaps. The large robot Impact uses a similarly named device
in a different control mode. The Game Boy title with the same name
and the later Nintendo 64 sequel are distinct releases.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-341, ACT-361 | Align a body, request a local tool grant, then commit a tethered pull |
| System Behaviour | SYS-398, SYS-653 | Retain the tool and resolve the accepted attachment |
| Constraint | CON-349, CON-693 | Acquired capability and eligible reachable fixture |
| Information | INF-317 | Local sign explains the intended crossing |
| Objective | OBJ-026 | Reach the supported castle path |
| Time | — | No separate timing rule admitted |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `938` (`GAME-0001`–`GAME-0938`).
- Exact genome matches: none.
- Tied near matches: `GAME-0394` — LittleBigPlanet 2 (`6 / 16 = 0.375000`).
- Supported combination subsets: none.
- Scan date: 2026-12-08.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [LittleBigPlanet 2 (GAME-0394)](../g-l/littlebigplanet-2.md) | ACT-008, ACT-341, CON-349, CON-693, OBJ-026, SYS-398 | Both keep a traversal tool gated by a compatible anchor and move a controlled avatar to a newly reachable destination. LittleBigPlanet 2 lets the player swing and choose a release trajectory. The chain here pulls Goemon toward a marked block and returns him to normal movement by the castle. | Near, `0.375000`. |

## Taxonomy impact

- Reuse nine active genes across five types. The weapon name,
  Star Block identity, and acquisition actor are parameters.
- Add no genes, combinations or taxonomy revision. Existing
  signatures are unchanged.

## Negative results

- `SYS-1055` requires an adjustable anchor-bound swing. The
  supported result here is a pull toward the block.
- `SYS-1443` uses the anchor to complete a crossing whose destination
  is separate from the anchor. Here the pull heads toward the block.
- `CON-533` uses a finite carried grapple stock. The Chain Pipe is
  a retained tool.
- No verified combination is a proper subset of the signature.

## Delta summary

The traversable route changes because a retained tool binds the
avatar to a far-side fixture. The acquisition and the successful
local attachment are two distinct conditions.

## New facts

- [Observation | Corroborated | High] Mokubei's tool provides a
  retained attachment capability. The right-hand Star Block lets
  Goemon pass the missing bridge span toward the castle
  (GOE-002–GOE-005).

## New genes

- No new genes. Use the existing acquisition, targeting,
  tether movement and designated destination boundaries.

## New combinations

- No new combinations.

## Taxonomy changes

- No taxonomy revision.

## New questions

- How do midair use and differing heights change the reachable
  anchors in later rooms?
- What exact misalignment or range prevents first attachment?

## Next recommended game

- [Hypothesis | Limited | Medium] Ace Combat 7: Skies Unknown
  on the full PlayStation 4 release.
- Optimisation criterion: continue the approved platform and era rotation.
- Expected information gain: trace a target acquisition, a shot and
  a mission result within a bounded weapon state.
- Backlog impact: continue Selection 088 at its sixteenth game.

## Why this game

- [Hypothesis | Limited | Medium] A broken link seen before and
  after the award isolates tool-enabled traversal from unrelated
  combat and castle-room logic.
