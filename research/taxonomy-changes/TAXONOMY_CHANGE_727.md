# Taxonomy Change 727 — Separate map range, gun load and timed aim

- Date: 2026-12-10.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [Ring of Red, GAME-0991](../../knowledge/games/m-r/ring-of-red.md).
- Evidence: ROR-002–ROR-006, North American manual pp. 9–15 and English retail footage.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1136 | Add | Open an eligible target sight and separately choose the moment of ordinary fire. |
| SYS-2443 | Add | Map offset becomes the initial range class of a separately controlled live engagement. |
| SYS-2444 | Add | Time in the target sight raises the current chance and damage received can lower it. |
| CON-991 | Add | An ordinary vehicle sight requires an already loaded gun. |
| INF-832 | Add | Current range, time, load and accuracy are distinct visible cues. |
| ACT-008, ACT-189, TIM-003 | Reuse | Move locally, choose a map destination and act during live progression. |

## Boundaries against existing genes

- `ACT-956` involves free aim from a stationed tactical actor.
  `ACT-1136` selects an eligible vehicle in a dedicated sight and
  distinguishes entry from confirmation while the chance rises.
- `SYS-813` alternates one discrete command with a live evasion
  phase. `SYS-2443` transfers positions into the opening class of a
  live encounter that accepts sustained movement and fire decisions.
- `SYS-776` tightens a free-aim reticle with sustained ready aim.
  `SYS-2444` changes a displayed shot chance in the selected target
  sight, with an explicit incoming-damage penalty in the manual.
- `CON-488` requires a legal ballistic solution and a loaded
  ground-vehicle gun. `CON-991` gates opening the sight on loading,
  before the distinct wait for accuracy. It asserts no physical
  shot geometry, dispersion model or ammunition formula.
- `INF-463` couples naval position, condition and broadside readiness.
  `INF-832` separates the ground encounter's range band and load
  from the current percentage in the dedicated sight.
