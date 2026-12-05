---
game_id: GAME-0885
slug: promise-mascot-agency
game_title: Promise Mascot Agency
analysis_status: reviewed
reviewed: 2026-12-05
combination_ids: []
gene_ids:
  action:
    - ACT-125
    - ACT-743
  system:
    - SYS-2289
    - SYS-2290
    - SYS-2291
    - SYS-2292
  constraint:
    - CON-020
    - CON-174
  information:
    - INF-761
  objective:
    - OBJ-429
  time:
    - TIM-003
---

# Game: Promise Mascot Agency — To-Fu's first shop job

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
An accepted assignment can continue while Michi drives. A trouble
notice offers a separate intervention, and the help result is
settled with the original job rather than replacing it.

## Analysis scope

- Version / ruleset: English commercial Windows Steam base release,
  App 2585830, released April 10, 2025, from Kaizen Game Works.
  Use the first Peaceful Books tutorial job and its supported
  intervention. The main recording reports Steam; its exact depot
  build and full settings are unknown. The livestream's Agency Boss
  Assist Mode banner identifies the shown intervention.
- Entry: To-Fu has been recruited, the two first Hero Cards are
  available and Osamu Endo has opened Turning Over a New Page.
  Start with the offer available in Jobs and To-Fu free to dispatch.
- Primary decision loop: inspect the job's Safety request, listed
  rewards and stamina checklist. Send To-Fu, let the job advance,
  then respond when it appears in Incidents. In the Normal Sized
  Door intervention, read the obstacle's Environment icon and
  remaining health after the mascot acts. Pay for suitable Hero
  Cards with the remaining actions, and inspect the separate
  livestream result and job settlement.
- Success: the matching card effects exhaust door health within
  the intervention budget. End after the job receipt shows base
  rewards, the incident, type fit and the agreed mascot share.
- Failure boundary: the tutorial instruction ends an unsuccessful
  intervention if the action allowance is exhausted while the
  obstacle survives. The earlier call describes lower rewards
  and worse mascot results for letting the incident go badly.
  No failure route was executed by the Atlas.
- Included: a named live offer and eligible worker, passage of
  job hours and temporary unavailability, the incident response,
  opening mascot damage, priced Hero Cards, type-matched effect,
  the action budget, current feedback and itemised settlement.
- Excluded: recruiting and bargaining, client discovery, driving
  physics, later cards and redraws, exact timer-pause/expiry rules,
  later job frequencies or payouts, route-wide debt and town
  progression, the demo and other platforms.
- Direct-play status: no personal Windows session or save inspection.
  The release trace and studio preview were inspected as background
  frames without audio. The developer's transcribed interview
  and an independent screenshot account corroborate the sequence.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| PMA-001 | The studied product is Kaizen Game Works' commercial Windows Steam release, App 2585830, dated April 10, 2025. The selected packet is the first Peaceful Books job, not the demo or a later difficulty tier. | Confirmed | Corroborated | High | P1, P2, W1 upload context and English capture. |
| PMA-002 | Turning Over a New Page at Peaceful Books initially offers a six-hour job with a Safety preference. Available To-Fu satisfies the visible type and stamina checks. Confirming moves the job to In Progress. The assigned mascot is unavailable for another job during the scheduled work. | Observation | Corroborated | High | W1 36:38–37:03, W2 choice/checklist, D1 12:43–13:12. |
| PMA-003 | The job's trouble appears as a timed Incident with rewards at risk while it is still in progress. Choosing to help leads to Normal Sized Door. The tutorial describes the choice of whether to help and reduced returns when trouble goes unresolved. | Observation | Corroborated | High | W1 38:50–40:40, W2 trouble prompt, D1 13:08–14:06. |
| PMA-004 | The door begins at 25.0 HP in W1. To-Fu's happiness, popularity, motivation and favourable Environment factor produce a displayed 2.8 opening damage before the player commits any Hero Card, leaving 22.2 HP. | Observation | Corroborated | High | W1 40:49–40:58, D1 16:31–17:28 and the corresponding P3 preview demonstration. |
| PMA-005 | The live hand begins with Pinky and Shiori, two available actions and a local clock. Each shown card costs one action. The door bears the Environment footprints. Pinky's matching +14 lowers 22.2 to 8.2; Shiori's matching +10 clears the remaining amount. The other printed effect values are not added to the door damage. | Observation | Corroborated | High | W1 40:56–41:20, W2 matching icon and action explanation, D1 17:28–18:23. |
| PMA-006 | The tutorial says exhausting actions before defeating the obstacle loses the intervention. The shown second play clears the door, so spending the last action alone is not failure. The live seconds display and support actions are distinct. | Observation | Corroborated | High | W1 41:07–41:23, W2 action counter, D1 17:56–18:23. Timeout edge not observed. |
| PMA-007 | The success screen first separates the intervention gain and minimum guarantee. After returning to the job results, the ledger identifies the base offer, occurred incident, good mascot type match, To-Fu's negotiated cut and buffs. In W1 the net agency amount is ¥10,550 and the fame increase is 16. | Observation | Corroborated | High | W1 41:38–42:32, W2 settlement stills, D1 13:38–14:06. Numbers are one witnessed outcome. |

## Basic data

- P1: [Official Steam product](https://store.steampowered.com/app/2585830/Promise_Mascot_Agency/).
  Gives the commercial Windows app, release date, studio and the
  Hero Card premise.
- P2: [Kaizen Game Works' game page](https://kaizengameworks.com/portfolio-items/promise-mascot-agency/).
  The developer describes recruitment, assignments, pay, experience
  and intervention as separate activities.
- P3: [Kaizen's gameplay deep dive](https://www.youtube.com/watch?v=Jz59zaBmjL0&t=265s),
  July 31, 2024. At about 4:25–6:20 it demonstrates the first
  Peaceful Books job, To-Fu's initial contribution, two Hero
  Cards and a success. This is pre-release context. W1 verifies
  the 2025 retail route and the values used here.
- D1: [Oli Clarke Smith interview transcript](https://tokyogamelife.com/episode/promise-mascot-agency-with-oli-clarke-smith-nintendo-osaka-switch-2-direct-analysis).
  The developer describes assignment fit at 12:43–14:06, then
  timed jobs, the mascot's initial damage, card types and
  priced support at 16:31–18:23. It does not identify the filmed
  Steam depot.
- W1: [Random Nurse's Bricks and Games, Steam walkthrough](https://www.youtube.com/watch?v=Q35Ak2tkiCo&t=2198s),
  April 18, 2025. Shows dispatch, the first incident, two cards
  played starting with Pinky, the success receipt and the job
  settlement in English before about 42:32.
- W2: [sae's illustrated retail play account](https://note.com/sae_hanamodoki/n/n0b6d1f399df0),
  August 8, 2025. The Japanese screenshots and original account
  show job selection and the To-Fu dispatch, obstacle, same-type
  support, limited actions and a separate settlement. The account
  describes a line that ends with Pinky. Exact localized phrasing
  and numerical identity with W1 are not asserted.
- Families: `FAM-010` and `FAM-015`. Assignment is to an
  autonomous employee. The running job exposes a bounded
  opportunity to intervene in its outcome.

## Mechanical decomposition

### Action Genes

- `ACT-125` — Select a held Hero Card and pay its current cost
  to apply its indicated effect against the single shown obstacle.
  PMA-005–PMA-006.
- `ACT-743` — Fill the offered job's mascot slot with available
  To-Fu and confirm the dispatch. PMA-002.

### System Behaviour Genes

- `SYS-2289` — Run the assigned job and make its trouble an
  available intervention while the original job remains active.
  To-Fu is committed while the job is running. PMA-002–PMA-003.
- `SYS-2290` — Use the effect magnitude for the obstacle's
  marked type. For the Environment door, the two card values
  of 14 and 10 resolve against the remaining health. PMA-005.
- `SYS-2291` — Settle an assignment from the offer and incident
  result, adding a fit adjustment and deducting the mascot's
  agreed share, with separately attributed agency and mascot
  changes. PMA-007.
- `SYS-2292` — Resolve the assigned mascot's own stat-based
  opening damage before spending any support action. PMA-004.

### Constraint Genes

- `CON-020` — Start the shown intervention with two actions.
  Spending the last one can win if the same play clears the
  door. An exhausted allowance with door health left loses
  the intervention. PMA-005–PMA-006.
- `CON-174` — A held Hero Card must fit the currently spendable
  action count. This packet addresses the single active obstacle
  and shows no separate target-selection step. PMA-005–PMA-006.

### Information Genes

- `INF-761` — Read the assignment, current time and worker
  suitability before dispatch, the risk and response availability
  after the incident, then compare the current obstacle and matching
  card values with the remaining actions. PMA-002–PMA-006.

### Objective Genes

- `OBJ-429` — Complete one accepted job through its supported
  incident and read the separately attributed job settlement.
  PMA-005–PMA-007.

### Time Genes

- `TIM-003` — The active job advances while the player is
  free to travel and respond. The intervention also shows a separate
  seconds display during the card input phase. The observation
  does not assume both displays advance through every modal.
  PMA-002–PMA-003, PMA-005–PMA-006.

## Reproducible transitions

| Before | Action or read | Observed result and boundary | Claim |
| --- | --- | --- | --- |
| Turning Over a New Page is available, with a Safety preference and To-Fu eligible | Choose the job, select To-Fu and confirm | The named job appears under In Progress with six hours remaining. To-Fu is committed to it. | PMA-002 |
| The job is running while Michi is out in town | Open the reported Trouble entry and choose to help | The Incidents row lists the original job, a remaining-hours display and rewards at risk. The support scene shows the same To-Fu facing Normal Sized Door. | PMA-003 |
| The door shows 25.0 HP before the hand becomes actionable | Inspect To-Fu's opening contribution | The stat breakdown shows 2.8 damage. The resulting obstacle health is 22.2 with both support actions still ready. | PMA-004 |
| Environment is marked and the starter cards are held | Play Pinky, then Shiori | The first play spends one action and applies 14, leaving 8.2. The other card's matching 10 defeats the door with the remaining action. | PMA-005–PMA-006 |
| The door is overcome and the livestream reports Success | Leave the livestream result and inspect the Job Results | The first result separates success additions and minimum guarantee. The job ledger then records the offer, incident, type match and To-Fu cut, with net agency and mascot outcomes. | PMA-007 |

## Strategic and experiential structure

A suitable assignment improves the packet but does not prevent its
authored trouble. To-Fu contributes before the player's first support
card. Read the Environment values against the remaining health and
preserve enough actions to finish. Successful help restores the job's
prospects; the later ledger still accounts for the employee's share.

## Replay and variation

The launch-window English recording plays Pinky first. The later
Japanese play account describes Pinky as its last available card.
Both clear the door and reach settlement. The payoff depends on the
registered conditions. Exact values are retained only for W1. The
preview illustrates the same concept without authenticating its build.

## Adjacent systems and history

The job starts after the recruitment negotiation and client
introduction. Purchased aid, free traversal, deck development,
later mascots, fame-gated offers and the main debt schedule are
separate packets. No matching type is assumed sufficient for every
job and no general incident rate is implied by the first lesson.

## Normalised genome

| Type | Active gene IDs | Carrier parameters |
| --- | --- | --- |
| Action | `ACT-125`, `ACT-743` | Held Hero Card, accepted offer and eligible mascot |
| System Behaviour | `SYS-2289`, `SYS-2290`, `SYS-2291`, `SYS-2292` | Live job and support branch, Environment effect, final credit and opening mascot contribution |
| Constraint | `CON-020`, `CON-174` | Finite action stock and effective cost of each held card |
| Information | `INF-761` | Fit, booking, risk, obstacle health, icon and available help |
| Objective | `OBJ-429` | Supported paid assignment and itemised agency and mascot outcome |
| Time | `TIM-003` | Live job hours and a separate on-screen support clock |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `884` (`GAME-0001`–`GAME-0884`).
- Exact genome matches: none.
- Tied near matches: `GAME-0782` — Monster Train 2 (`2 / 23 = 0.086957`).
- Supported combination subsets: none.
- Scan date: 2026-12-05.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| `GAME-0782` — Monster Train 2 | `ACT-125`, `CON-174` | Both ask whether a held effect is worth its currently payable cost. The train's tutorial uses Ember for floor-local battles and a separate End Turn. The mascot job uses a finite intervention hand after an autonomous assignment with a distinct financial result. | Near, `0.086957` |

## Taxonomy impact

Four new behaviours distinguish the active assignment, matching
effect, ledger settlement and opening contribution. The new
information and objective definitions delimit the same job from
offer to net result. Neither adds an unmeasured success formula.
The existing card, budget, dispatch and live-time definitions
cover the remaining steps.

## Delta summary

An available job commits a mascot and advances locally. Timely
help can clear an obstacle using the mascot's first contribution
and paid support. The intervention result and net compensation
are separate steps in the job.

## New facts

- PMA-002–PMA-003 show the tutorial fit check followed by an
  incident against the already assigned job.
- PMA-004–PMA-006 show stat-derived damage before consuming
  an action, then matching card values and the zero-action rule.
- PMA-007 shows the minimum guarantee, incident outcome, type
  match and negotiated share attributed to different results.

## New genes

- `SYS-2289` — Offer a support intervention within a running assignment.
- `SYS-2290` — Resolve only the chosen card's matching obstacle effect.
- `SYS-2291` — Settle a job's incident, fit and worker share into net credit.
- `SYS-2292` — Apply the assigned worker's opening contribution before support.
- `INF-761` — Expose dispatch fit, current risk and compatible support.
- `OBJ-429` — Complete a supported assignment and receive its net settlement.

## New combinations

- None. No verified proper subset matches the eleven-gene packet.

## Taxonomy changes

- [Taxonomy Change 623](../../../research/taxonomy-changes/TAXONOMY_CHANGE_623.md).

## Negative results

- The favourable type does not bypass the first incident.
- Support card totals do not sum across incompatible types.
- No general formula for starting damage, timeouts, random job
  incidents or paid shares across other job types is derived.
- The livestream's successful clearance does not by itself
  describe the net agency credit.

## Follow-up

Continue Selection 082 with GAME-0886, Elevator Action Returns,
on the original arcade release.
