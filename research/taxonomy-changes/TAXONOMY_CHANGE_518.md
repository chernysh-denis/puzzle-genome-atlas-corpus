# Taxonomy Change 518 — Amnesia: The Bunker

- Proposal status: Accepted
- Claim status: Observation
- Evidence quality: Corroborated
- Confidence: High
- Date: 2026-11-28
- Reviewed for `GAME-0776`.
- Source: [first generator sequence](../../knowledge/games/a-f/amnesia-the-bunker.md),
  ABK-002–ABK-005. Edition and witness limitations are in the record.
- Scope: three new Active operational definitions and three reuses.
  No signature migration, lifecycle change or new combination.

## Reused rules

- `ACT-087`: the supply action requires a compatible carried object and
  an addressed fixture. Fuel is applied directly to the generator.
- `ACT-341`: operating the lever is a separate contextual action on a
  stateful fixture with no Fuel item being applied at that moment.
- `TIM-003`: the lighting window advances while movement and other
  inputs remain possible. Expiry removes lighting without an immediate
  terminal failure.

## New operational boundaries

| Gene | Boundary | Nearest alternatives and exclusions |
| --- | --- | --- |
| SYS-2106 | A separately enabled stationary source consumes finite compatible fuel to maintain connected lighting which can change threat exposure. | SYS-593 also requires a bounded light-and-heat field with direct darkness consequences. SYS-1487 persists local light and suppresses later spawns after a single match. SYS-1375 tracks a disposable carried or released flare. SYS-1376 requires fuel transfer involving a retained portable reservoir. None captures the observed fixed power and separate start. |
| INF-677 | One operating reserve is legible at the source and as corresponding remaining running time on a carried instrument away from the source. | INF-079 concerns local coal, heat and stress at Frostpunk's generator controls. INF-486 adds heat fulfilment and Overdrive stress. INF-315 reports the worn equipment's own protected-breath duration. |
| OBJ-388 | Establish and verify the temporary lit departure state by supplying then starting the installed source. | OBJ-358 restores a navigation beacon through lamp service and start. OBJ-173 establishes and retains a powered claimed shelter. Temporary illumination for departure is a different success state from both. |

## Counterchecks

The stopped but supplied machine establishes two different accepted
actions. There is no empty-start input trial, and no inferred
per-door power gate. Duration is qualitative, and illuminated areas
do not imply immunity to every encounter. The game-specific record
distinguishes source-local reserve, separately possessed readout and
objective completion on the illuminated local route.
