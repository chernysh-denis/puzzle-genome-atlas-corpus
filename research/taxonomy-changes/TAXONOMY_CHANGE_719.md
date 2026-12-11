# Taxonomy Change 719 — Separate an extra-point kick call, setup, execution and restart

- Date: 2026-12-10.
- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Affected game: [ESPN NFL 2K5, GAME-0983](../../knowledge/games/a-f/espn-nfl-2k5.md).
- Evidence: NFL-002–NFL-005, the Xbox guide and its recorded July 2004 ruleset.

| Gene | Action | Boundary |
| --- | --- | --- |
| ACT-1125 | Add | Choose one authored play in an offered formation and deploy the assigned roles. |
| ACT-1126 | Add | Aim and use a single power stop to commit a place kick. |
| SYS-2431 | Add | Execute the ordered snap, holder's placement and kicker's contact. |
| SYS-2432 | Add | Credit the successful post-touchdown kick and switch to the scoring side's next kickoff spot. |
| INF-824 | Add | Show the aim, wind and pending power as separate pre-kick cues. |
| INF-116 | Reuse | Display score, clocks and phase state. |
| INF-178 | Reuse | Keep the nearby roles, control marker, field and posts visible. |
| TIM-003 | Reuse | Accept choices before the active time and power intervals settle. |

## Boundaries against existing genes

- `ACT-884` chooses lineup and team shape for a match. `ACT-1125` commits
  an authored call for one attempt, after entering its formation group.
- `ACT-1021` includes a distinct impact stop on a return pass after
  fixing power. The observed place kick uses the single power stop to
  launch the sequence. `ACT-839` acts on a nearby loose ball, without
  the setup, power meter or snap-to-holder prerequisite.
- `SYS-459` coordinates continuously moving non-controlled teammates.
  `SYS-2431` executes three ordered role actions triggered by one
  command. `SYS-2432` evaluates the resulting flight and changes the
  match and restart state. A ball can leave the holder without scoring.
- `INF-730` shows golf club range and swing state. `INF-824` retains
  the kick bearing, wind and power separately while a place kick is
  being set. `INF-116` and `INF-178` already cover match information
  and the spatial picture.
