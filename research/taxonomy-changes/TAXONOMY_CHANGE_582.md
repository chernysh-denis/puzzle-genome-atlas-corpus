# Taxonomy Change 582 — Route movement and pigment through the first shade

- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Date: 2026-12-03
- Scope: [GAME-0842](../../knowledge/games/s-z/wizball.md), the
  solo first-shade route of Wizball on Commodore 64.

| Rule | Operational boundary |
| --- | --- |
| ACT-1019 | Steering goes to the companion only during a held fire input and returns on release. ACT-228 selects a different current protagonist, and SYS-929 dispatches an autonomous partner. Neither describes this shared single-stick routing without relinquishing the primary firing body. |
| SYS-2223 | Spin initially affects horizontal movement at a bounce. Successive upgrades give horizontal then vertical authority. SYS-495 maps one vertical control to two authored modes. ACT-910 charges and releases a stationary dash. Neither encodes the staged change from spin-at-contact to direct two-axis steering. |
| SYS-2224 | A hit releases falling pigment into the field without crediting it. SYS-037 credits the subsequent contact. The colour-sphere hit is also distinct from a stationary upgrade pearl dropped by a qualifying casualty. |
| SYS-2225 | Credit is limited to the target's required portion of each pigment. Filling the target automatically starts a bonus wave and reward room before restoring one shade. SYS-2127 assesses quality and potential output of a prepared batch against a ratio. SYS-117 restores a world service after all subordinate collection groups are complete. |
| CON-943 | Only the cat collector can credit pigment, though Wizball acquires pearls and shoots colour spheres. SYS-037 covers contact pickup and does not impose the role split between the firing and pigment-collecting bodies. |
| INF-728 | Character supply indicators and the target's running fill are simultaneously visible. INF-355 exposes the selected character and upgrade gauge plus roster assignments; it has no separate credited recipe meter. |
| OBJ-409 | The terminal is regained control in the same landscape with the first shade credited after the interlude. The remaining shades and eventual exit lie beyond it. |

Reuse ACT-161, ACT-480, SYS-037, INF-192 and TIM-003 for the
applicable established rules. The field gauge in ACT-480 includes
the commitment and not acquisition. No verified combination is
added. The exact recorded game binaries remain unverified.
