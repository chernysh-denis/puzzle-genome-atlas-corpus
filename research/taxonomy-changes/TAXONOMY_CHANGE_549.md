# Taxonomy Change 549 — Finite mixed programs and their projected firing pose

- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Date: 2026-12-02
- Scope: [GAME-0809](../../knowledge/games/a-f/faselei.md),
  the initial command exchanges of Dawn Giant.
- Decision: reuse four definitions and add five.

| Rule | Operational boundary |
| --- | --- |
| ACT-994 | Edit an append-and-pop row of repeatable movement and weapon chips. ACT-065 edits prepared attacks and allows reordering, rather than constructing the scoped mixed turn. |
| CON-924 | One action row must reach the unit's required number of slots before explicit commitment becomes available. CON-096 merely caps an attack row and permits a shorter eligible attack sequence. |
| INF-698 | The draft row gives a prospective endpoint and heading, and the highlighted weapon region is anchored there. INF-577 presents current unit reach, not a weapon footprint from a future pose. INF-018 requires an exact scrubbed world trajectory. |
| SYS-2166 | A forward step is applied to the previous heading and a turn changes the heading for later commands. It does not push a supplied world axis into a queue or resolve an uninterrupted sequence of attacks. |
| SYS-2167 | An executing weapon instruction selects its installed slot and evaluates eligible targets from the state reached at that moment. A fired burst debits the same slot. The preview does not settle any damage or forecast the enemy response. |

Reuse CON-001 for fixed addresses, INF-179 for the current field,
OBJ-007 for removal of the declared training target and TIM-033 for
the committed automatic round with both actors valid in the same
window. Exact slot count, equipment model and individual damage
values are parameters. The recorded exchanges leave general combat
initiative and target selection among several opponents unresolved.
