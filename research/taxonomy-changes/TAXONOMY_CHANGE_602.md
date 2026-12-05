# Taxonomy Change 602 — Mr. Driller's first handheld level

- Date: 2026-12-04.
- Proposal status: `Accepted`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Review unit: [GAME-0863](../../knowledge/games/m-r/mr-driller.md).
- Decision: isolate the eight bounded rules in the Game Boy Color 2500ft
  Challenge first-level signature. Reuse three existing genes.
- Evidence: the original English GBC instruction booklet and the recorded
  retail US/EU ruleset through the first floor. The record names the
  unverified region of the capture and the parts evidenced by the booklet.

## Decision boundaries

| Rule | Closest prior candidate | Reason |
| --- | --- | --- |
| `ACT-1039` | `ACT-829`, `ACT-008` | An aimed adjacent strike from the current cell is separate from steered traversal while drilling or from simply walking. |
| `SYS-2258` | `SYS-2099`, `SYS-1894` | The drill directly clears the connected ordinary colour group rather than propagating a per-target bump hit or matching projectile colour to blocks. |
| `SYS-2259` | `SYS-011`, `SYS-1241`, `SYS-2066` | Live vertical falling threatens the avatar and can be arrested by a supported same-colour block. It does not require finish-before-input resolution, a moved tower block or a separately released individual rock. |
| `SYS-2260` | `SYS-012`, `SYS-2099` | Eligible groups disappear through a new connection after a fall and a declared count, with no further hit. Generic repeat-to-stability alone does not state that condition. |
| `SYS-2261` | `SYS-543`, `SYS-1714` | The resource is restored by consuming a contacted capsule during the same active descent. Refill does not require surface breathing or a separate stationary supply action. |
| `SYS-2262` | `SYS-2021`, `SYS-2261` | The marked block waits through multiple tool strikes, then spends the same reserve when broken. The timer and pickup rule alone does not account for that debit. |
| `INF-748` | `INF-601`, `INF-428` | The GBC display distinguishes numeric depth, level, air and lives and warns of low air. The existing mower scale and gunfight clock use different decision cues. |
| `OBJ-422` | `OBJ-012`, `OBJ-002` | The depth milestone needs its distinct breakable level floor. It settles an intermediate section as the same longer challenge continues. |

Retain `ACT-008`, `CON-183` and `TIM-003`. No earlier definition,
translation or signature changed. No verified combination is a proper
subset of the signature. The nearest result is recomputed from the
full set of 862 earlier signatures. No external novelty claim is made.
