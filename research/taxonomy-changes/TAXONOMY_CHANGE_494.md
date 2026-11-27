# Taxonomy Change 494 — Settle and reward an occupied group fare

- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Date: 2026-11-27
- Scope: [GAME-0751](../../knowledge/games/a-f/crazy-taxi-2.md),
  original Dreamcast Around Apple under Normal Rules.
- Decision: admit SYS-2058, SYS-2059 and SYS-2060. The corpus
  contains 5,011 definitions, including 4,953 Active genes.

| Gene | Accepted boundary | Nearest reuse considered |
| --- | --- | --- |
| SYS-2058 | One boarded passenger group, separate destinations, one deadline and payment after all stops. | SYS-1102 closes one individual fare. SYS-708 advances independently authored taxi jobs. SYS-1700 exchanges passenger waves at bus stops without the same unpaid group deadline. |
| SYS-2059 | Multiply a pending trick tip by the number still aboard. Intermediate drop-off changes the multiplier. | SYS-1103 covers the collision-breakable trick combo. It does not change tip value when a passenger leaves. |
| SYS-2060 | Credit the already active overall run counter during boarding before any payment. | SYS-1104 awards time for a prompt paid delivery. SYS-1981 requires an interim cargo receipt rather than accepting a fare. CON-701 distinguishes the timers and does not increase them. |

Reuse ACT-308 for the commanded hop rather than inventing a cab-only
jump definition. Each new boundary has specific trial evidence.
The pickup event, in-progress tip, intermediate address and eventual
payments remain distinct. Keep the prior single-passenger signature
intact. The exact amount of boarding time, the priority at exact
expiry and any broader reuse are outside this decision.
