---
game_id: GAME-0876
slug: metal-arms-glitch-in-the-system
game_title: "Metal Arms: Glitch in the System"
analysis_status: reviewed
reviewed: 2026-12-05
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-052
    - ACT-161
  system:
    - SYS-2279
  constraint:
    - CON-955
  information:
    - INF-759
  objective: []
  time:
    - TIM-003
---

# Game: Metal Arms: Glitch in the System — One Control Tether handoff

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
Aim for the Grunt's data port, transfer direct control, exercise its
weapon and return to Glitch.

## Analysis scope

- Version / ruleset: English North American retail disc for the
  original Xbox, November 2003, target `PLAT-XBOX`. Swingin' Ape
  Studios developed the game. Sierra Entertainment and Vivendi
  Universal Games distributed the release. No disc pressing or
  executable revision is assigned to the gameplay witnesses.
- Packet: the beginning of Campaign mission *You Know the Drill*,
  at the Mil R&D Labs after Glitch receives a portable Control
  Tether. Start with Glitch in the early corridor area, where a
  Grunt is a documented eligible target. End after using the
  occupied Grunt's weapon and returning to Glitch.
- Primary decision loop: position Glitch to see the Grunt's rear
  component, maintain aim until the tool signals readiness, fire
  the tether, use the recipient's controls and release. Choose
  the handoff and position with the active fight and link reach
  in mind.
- Success: produce a direct control transfer, one deliberate
  attack from the recipient and a return to the initial body.
  This is a research boundary within the mission.
- Included: portable tether aim acquisition and commitment,
  visibility of the component and lock, recipient movement and
  fire, anchored reach, release and the change of control mode.
- Excluded: finishing the mission and collecting chips,
  upgrades and exact distance tiers, other robot classes, console
  possession sequences, Recruiter grenades, multiplayer and
  other editions as ruleset targets.
- Direct-play status: no personal Xbox session. Compared the
  Xbox manual, retail materials and two firsthand Xbox guides.
  Inspected official and player-source materials, including
  video frames without foreground playback or audio. An
  Xbox-labelled run supplies location and controller cues; a
  PS2 run supplies corroborating frames of the Grunt episode.
  Exact disc revision, input timing and tether distance were
  not measured.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| MAS-001 | The commercial original-Xbox disc was distributed in North America in November 2003. The early *You Know the Drill* encounter follows acquisition of the portable Control Tether. | Confirmed | Corroborated | High | P1–P3, G1 section 4.17, G2 level 17; W1 around 03:14:20. |
| MAS-002 | An appropriate data port is indicated in pink. Sustaining aim on an eligible port acquires a lock confirmed by green feedback. Commitment is a separate right-trigger press on Xbox. | Observation | Corroborated | High | P1 pp. 20–21; G1 controls and 4.17; W2 00:30–00:38 and W3 00:22–00:31 for supporting visual states. |
| MAS-003 | When the tether connects, ongoing direct control transfers to the targeted body. The relevant movement and weapon are those of the Grunt. Its control view exposes an exit prompt. | Observation | Corroborated | High | P1, G1 4.17 and G2 level 17; W2 00:34–00:53 shows the Grunt move and fire while the prompt stays visible. |
| MAS-004 | A player can fire an aimed weapon from the linked Grunt into the same encounter. The surrounding fight advances while the takeover and attack take place. | Observation | Corroborated | High | G1 4.17 and G2 level 17; W2 00:38–00:53 shows movement, firing and ammunition change in the linked view. |
| MAS-005 | The tether can be severed by holding X on Xbox. Going too far from the connection origin also cuts the signal. Control returns to Glitch. | Observation | Corroborated | High | P1 pp. 20–21 and G1 4.17 corroborate release; W2 around 00:48–00:59 shows the return after a first link and around 01:54–02:07 shows a later weak signal followed by Glitch's view. W2 controller glyphs are PS2-specific. |

## Basic data

- P1: [English Xbox booklet, Control Tether, printed pp. 20–21](https://mktplassets.xbox.com/NR/rdonlyres/25A867DC-599A-40A8-92BF-643FFA2EBCC6/0/MA_English.pdf#page=11).
  This official manual describes the required port, aim lock,
  trigger, fibre connection, unique recipient capabilities
  and both break conditions.
- P2: [Contemporaneous November 19 shipping announcement](https://worthplaying.com/article/2003/11/19/news/13849-metal-arms-glitch-in-the-system-ngcps2xbox-ships-to-stores/).
  Confirms retail distribution at the original release and
  identifies possession as a player-controlled mechanic. The
  shipment announcement does not establish a universal shelf date.
- P3: [US Xbox retail release, disc and packaging archive](https://vgpavilion.com/releases/2003/xbox/us/metal-arms-glitch-in-the-system/).
  Catalogues the original release and preserves the product
  materials that identify the platform and publishers.
- G1: [Cold_NRG's Xbox walkthrough](https://gamefaqs.gamespot.com/xbox/914688-metal-arms-glitch-in-the-system/faqs/28754).
  Controls and section 4.17 describe how to secure and use
  a Grunt in the mission and release the connection.
- G2: [Donald Wood's Xbox walkthrough](https://gamefaqs.gamespot.com/xbox/914688-metal-arms-glitch-in-the-system/faqs/28719),
  expanded level 17 account. Reports using the first Grunt
  against the Sentry and other nearby enemies, then comments
  on the short reach of the tether reception in that approach.
- W1: [CORE MEMORY UNLOCKED, Xbox-labelled mission trace](https://www.youtube.com/watch?v=Qed0epX2YOE&t=11660s).
  The lab's early corridors and enemy setup are visible
  after 03:14:20. The store prompt uses Y and the preceding
  settlement shows A/B. This witness supplies location and
  interface context for the original Xbox rules, not a
  complete first-Grunt trace.
- W2: [Ross Mahon, You Know the Drill](https://www.youtube.com/watch?v=VO4VT4YKCf4&t=29s).
  The early corridor Grunt acquires a controlled view,
  fires and gives way to Glitch. A later takeover shows a
  signal warning and another return. Store and exit glyphs
  show PS2 controls. The trace applies a tether upgrade
  first. It supplies the action and state order without
  establishing unupgraded timing or reach on Xbox.
- W3: [Avohkii's Predator tether trace](https://www.youtube.com/watch?v=i9pQvCtghLk&t=20s).
  The visible green lock and following host interface
  independently illustrate the two phases. The target is
  a different robot class and is outside the signature.
- Family: `FAM-015`. Position the original agent, move the
  unique locus of control to a recipient with a different
  action profile, and operate within a shared spatial bound.

## Mechanical decomposition

### Action Genes

- `ACT-008` — Navigate Glitch toward the corridor's eligible
  port, then navigate directly as the recipient after the
  handoff. MAS-002–MAS-004.
- `ACT-052` — A completed link moves the single locus of direct
  control from the original body to a persistent actor. It
  can return to the original body after the link ends.
  MAS-003 and MAS-005.
- `ACT-161` — Aim the occupied Grunt's weapon and commit a shot
  at an eligible hostile in the lab encounter. MAS-003–MAS-004.

### System Behaviour Genes

- `SYS-2279` — The link binds the current control to the Grunt's
  own action profile and an operating radius from the original
  connection point. Exit input or break in range returns control
  to Glitch. MAS-003 and MAS-005.
- Resolution order: eligible port, sustained aim, ready signal,
  tether shot, control handoff, independent robot action,
  then release and return.

### Constraint Genes

- `CON-955` — An aim-acquired lock on a compatible port gates the
  link. An ordinary attack at the front of a Grunt does not
  establish any tether. MAS-002–MAS-003.

### Information Genes

- `INF-759` — Port indication, confirmed lock and occupied-view
  exit prompt distinguish target eligibility, readiness and
  active control. The marks guide different player decisions.
  MAS-002–MAS-005.

### Objective Genes

- None assigned. Exercising and releasing one takeover bounds
  this analysis. The mission continues without a completion
  credit for that exact sequence.

### Time Genes

- `TIM-003` — The nearby encounter advances while the player
  aligns and fires. Positioning, transfer and the recipient's
  attack occur in the same live scene. MAS-002–MAS-004.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| Glitch has the portable tether and can reach a Grunt's rear | Read the marked port and sustain aim on it | The ready cue confirms an acquired component. Glitch still holds control. | MAS-002 |
| Lock cue present, tether equipped | Commit the connection with the right trigger on Xbox | Direct inputs and the follow view transfer to the existing Grunt. | MAS-003 |
| Grunt controlled and exit prompt visible | Move, aim and use the Grunt's own weapon | The shot resolves from the temporary body's position in the same fight. | MAS-003–MAS-004 |
| Link still active after an attack | Hold X on Xbox | The session ends and control returns to Glitch. Exceeding link reach is a separate documented break condition. | MAS-005 |

## Strategic and experiential structure

The same input shifts to a new body with a different point of view
and weapon. The useful spatial choices start before the handoff:
reach the port, choose a place that gives the Grunt enough operating
room, and decide when a shot has served its purpose. A deeper push
can lose the connection before the desired action.

## Replay and variation

G1 and G2 describe using a taken-over Grunt to help clear nearby
Mils. W1 takes an alternative path through the early encounter,
which establishes that the specific possession sequence is optional.
The evidence supports a ready state but no numeric lock duration,
fixed radius, precise sightline formula or universal detection timer.

## Adjacent systems and history

The campaign also has fixed consoles that address a scripted remote
body. Earlier examples in G1 and G2 show console control. That object
does not require Glitch to line up the portable device on an exposed
port. The Recruiter grenade can change autonomous allegiance while
keeping Glitch as the direct locus. Neither substitutes for the
handheld aim-then-transfer rule in this packet.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-008`, `ACT-052`, `ACT-161` | Original and recipient bodies, direct movement and recipient weapon |
| System Behaviour | `SYS-2279` | Anchor, bounded recipient capabilities, range or manual break, original fallback |
| Constraint | `CON-955` | Eligible component and completed aim acquisition |
| Information | `INF-759` | Eligible port, ready signal and exit prompt |
| Objective | None | One local takeover and return as the analysis boundary |
| Time | `TIM-003` | Live encounter during alignment, transfer and use |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `875` (`GAME-0001`–`GAME-0875`).
- Exact genome matches: none.
- Tied near matches: `GAME-0728` — Metal Warriors (`3 / 11 = 0.272727`).
- Supported combination subsets: none.
- Scan date: 2026-12-05.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0728` — Metal Warriors | `ACT-008`, `ACT-161`, `TIM-003` | Both allow navigating and firing during a live encounter. The bounded Metal Warriors packet centres on breaking terrain and moving the same occupied Nitro through its extraction route. Metal Arms requires a ready lock on another active robot and limits the borrowed control by the tether origin. | Near, `0.272727` |

## Taxonomy impact

[Taxonomy Change 615](../../../research/taxonomy-changes/TAXONOMY_CHANGE_615.md)
adds separate rules for acquiring a compatible port, remaining in
and leaving the connected state, and reading the acquisition and
release cues. Four other genes transfer without changing definitions.

## Delta summary

A controlled robot provides a second reusable locus in the existing
scene. Its readied port determines when the handoff is legal, and
the original connection position still constrains what can be done.

## New facts

- MAS-002 establishes a ready lock followed by a separately
  committed connection.
- MAS-003–MAS-004 establish use of the persistent recipient's
  native action profile.
- MAS-005 distinguishes manual release from leaving the
  link's permitted distance.

## New genes

- `CON-955`, `SYS-2279`, `INF-759`.

## New combinations

- None. No verified proper subset matches the packet.

## Taxonomy changes

- Three additions and four reuses. See
  [Taxonomy Change 615](../../../research/taxonomy-changes/TAXONOMY_CHANGE_615.md).

## Negative results

- No universal robot eligibility or guarantee of remaining undiscovered.
- No numeric lock duration, exact radius or upgrade multiplier.
- No assertion that the voluntary exit alone completes a mission objective.
- Console control and autonomous recruiting fall outside the chosen packet.

## Follow-up

A direct Xbox capture of the unupgraded handoff could isolate
the warning, manual exit and distance-cut feedback on the exact target.
