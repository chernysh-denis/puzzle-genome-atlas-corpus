# Taxonomy Change 711 — Separate rim aim, pickup contact and successor reward

- Date: 2026-12-10.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Tempest 2000, GAME-0975](../../knowledge/games/s-z/tempest-2000.md).
- Evidence: T2K-002–T2K-005. Original manual, recorded circular web,
  particle pickup, departure acknowledgement and square-web reward.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-008 | Reuse | Advance the controlled Blaster along the rim. |
| ACT-161 | Reuse | Commit an aimed shot at a reachable hostile. |
| CON-983 | Add | Ordinary inward shot path takes its lane from the current rim segment. |
| SYS-2422 | Add | Eligible defeat releases an outward-moving pickup. Contact separately grants its current effect. |
| SYS-2423 | Add | Exit contact arms a one-time override for the first pickup on the unchanged successor web. |
| OBJ-029 | Reuse | Defeat the finite wave before ordinary departure. |
| TIM-003 | Reuse | Movement and firing occur while threats and pickups advance in real time. |

## Boundaries against existing genes

- `ACT-074` sends a probe from a boundary location into a concealed
  board and returns an observation. In Tempest 2000 the defender
  is directly moved around a visible rim to aim live fire.
- `CON-975` ties a forward-only attack to a moved actor.
  Here the geometric dependency is the occupied segment's
  connected corridor, rather than a freely aimed body heading.
- `SYS-1508` needs a successful shot at the released support target.
  The released Tempest 2000 object is acquired by contact.
- `SYS-1680` produces a designated weapon card for later use.
  This pickup moves outward through a live lane and applies
  the current effect on contact, without an inventory card.
- `SYS-2423` describes a later reward override. `SYS-2422`
  covers the ordinary travelling pickup even when no exit
  override is armed. The next droid arrives on the new web's
  first collection and is distinct from the one on the prior web.
