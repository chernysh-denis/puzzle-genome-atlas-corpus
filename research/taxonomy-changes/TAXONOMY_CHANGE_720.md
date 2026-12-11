# Taxonomy Change 720 — Separate a rover blueprint, servo operation, physical support and delivery

- Date: 2026-12-10.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Mars First Logistics, GAME-0984](../../knowledge/games/m-r/mars-first-logistics.md).
- Evidence: MFL-002–MFL-005, full Steam 1.0 rules and launch-window capture.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-008 | Reuse | Directly move the persistent rover under local inputs. |
| ACT-1127 | Add | Build the named layout explicitly and take over the resulting vehicle. |
| ACT-1128 | Add | Physically rotate one fitted tool in either direction independently of driving. |
| SYS-036 | Reuse | Keep the vehicle and can as live bodies under contact and gravity. |
| SYS-1118 | Reuse | The physically assembled parts determine operating capability. |
| SYS-2433 | Add | Suspend the loose can on the inserted rigid lifting finger. |
| SYS-2434 | Add | Remove accepted cargo, pay the contract and open its successor. |
| INF-825 | Add | Expose the live addressed actuator, bindings and channel. |
| INF-826 | Add | Identify field cargo at origin and its separate physical receiver. |
| OBJ-014 | Reuse | Complete a bounded attempt by placing the designated physical cargo at its receiver. |

## Boundaries against existing genes

- `ACT-561` covers manual placement or revision of individual vehicle parts.
  The recorded branch uses a single blueprint build command. `ACT-133`
  pastes an existing factory region rather than assuming control of one
  functioning mobile assembly.
- `ACT-048` acquires an object and holds it at a commanded offset. The
  observed geometry supports, but does not lock, the loop on the servo
  arm. `SYS-036` supplies continuous dynamics, while `SYS-2433` names
  the open mechanical support relation that makes the transport viable.
- `OBJ-014` already captures the location test. `SYS-2434` retains the
  separate consequences of acceptance. `SYS-171` counts shape quotas
  toward a milestone; the recorded rover delivery settles one addressed
  contract and one successive offer.
- `INF-415` describes numeric vehicle ratings in an editor, not the
  part's visible input bindings in the world. `INF-200` is a delivery
  GPS and job-progress display. Here the pickup and on-site receiver
  boundary identify the two ends of the physical delivery.
