# Time Genes

## TIM-058 — Suspend the outer day while a nested expedition runs in real time

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Entering the separate expedition stops the enclosing day clock while movement and autonomous tasks inside the expedition continue on their own live clock. Returning settles the expedition and hands day scheduling back to the outer state, which may advance the day by a separate event.
- Includes: On the final floor of Emergence Cave, Pikmin grow and carry while the surface clock is suspended. This first safe exit then triggers a scripted day closure.
- Excludes: Pausing the whole simulation, continuing to advance the surface clock at a slower rate, or ending the day through time spent on an outdoor task.
- Parameters: Outer day counter, expedition entry, local live time, exit settlement and outer event.
- Evidence: [First Park (Day) expedition](../games/m-r/pikmin-2.md), PK2-004 and PK2-006.
- Novelty: first isolated for `GAME-0913`. See [Taxonomy Change 648](../../research/taxonomy-changes/TAXONOMY_CHANGE_648.md). No external novelty claim.

## TIM-057 — Hold one incoming attack while a reactive displacement choice is open

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: An accepted defensive request suspends the live exchange at its incoming attack while the player selects or cancels a reactive displacement. The same encounter resumes with the response before ordinary real-time attacks advance.
- Includes: The Princess Crown Back Step choice momentarily holds Kwein’s swing, then play returns to the same exchange and the evasion settles.
- Excludes: Pausing from any state to plan, a global turn-combat clock, retiming every attack or a command that rewinds the fight.
- Parameters: Incoming attack, eligible response request, suspended opponent action, option or cancellation and resumption.
- Evidence: [Kwein practice duel](../games/m-r/princess-crown.md), PC-005.
- Novelty: first isolated for `GAME-0906`. See [Taxonomy Change 644](../../research/taxonomy-changes/TAXONOMY_CHANGE_644.md). No external novelty claim.

## TIM-056 — Suspend a committed route at its turn marker and resume it next turn

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: When a committed move reaches its declared turn-stop marker, it preserves the pending remainder without a new route decision. The following turn resumes the same move and its retained destination.
- Includes: In The Banished Vault, the surface maneuver stops midway and proceeds after End Turn with the original destination and allocation.
- Excludes: Cancelling the route, selecting each leg as a separate maneuver, losing one action in place without retained movement and a hazard that must be resolved first.
- Parameters: Committed route, turn marker, suspended remainder, turn advancement, unchanged destination and resumed move.
- Evidence: [Construction tutorial, Portal Two to Water](../games/s-z/the-banished-vault.md), BV-003 and BV-004.
- Novelty: first isolated for `GAME-0905`. See [Taxonomy Change 643](../../research/taxonomy-changes/TAXONOMY_CHANGE_643.md). No external novelty claim.

## TIM-055 — Allow one swift command before later swift commands cost a point

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Reset a single swift allowance at the start of the actor’s turn. The first eligible swift command uses the allowance without spending a normal Action Point. Subsequent swift commands require a normal point.
- Includes: The lookout mystic links a bookshelf with the remaining ordinary Action Point intact, then spends the point when adding a second link in the same turn.
- Excludes: A command that is always free, a free extra player phase and action refresh on hostile defeat.
- Parameters: Actor, turn boundary, swift tag, unused allowance and ordinary action points.
- Evidence: [Lookout tutorial](../games/s-z/wildermyth-console-edition.md), WIL-004 and WIL-007.
- Novelty: first isolated for `GAME-0901`. See [Taxonomy Change 639](../../research/taxonomy-changes/TAXONOMY_CHANGE_639.md). No external novelty claim.

## TIM-054 — Hold the live field while drafting independently targeted slot actions

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A tactical planning mode can hold ordinary live field progression while accepting separate target assignments into multiple pending slots. A later shared execution command releases the held plan into active resolution.
- Includes: In the paused Showdown lesson, positions hold while Cooper addresses both targets, then the plan resolves together.
- Excludes: An inactive pause menu without target assignment, live world action during the unpaused timing variant and an ordered projection that applies each draft action to a simulated board.
- Parameters: Pause variant, field progression, accepted target assignments, shared commit and resumed progression.
- Evidence: [Byers Pass Dual Shot lesson](../games/a-f/desperados-iii.md), D3-003 and D3-005.
- Novelty: first isolated for `GAME-0850`. See [TAXONOMY_CHANGE_590](../../research/taxonomy-changes/TAXONOMY_CHANGE_590.md). No external novelty claim.

## TIM-053 — Return from a settled story dead end to an earlier controllable activity with a lead

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: When an authored narrative dead end has settled, the game returns to a specific earlier playable activity and supplies a lead to apply during the new passage. A fresh choice can diverge while the ordinary local action remains available.
- Includes: The Storyteller addresses the player after the first fatal outcome and returns play to the opening dive with a different direction to investigate.
- Excludes: Scrubbing an editable continuous simulation, loading an arbitrary manual save and repeating an ordinary failed activity with only the same initial information.
- Parameters: Settled story branch, authored return point, disclosed lead, restored control and permitted divergence.
- Evidence: [Southern Sea dive return](../games/m-r/paranormasight-the-mermaids-curse.md), PM-002 and PM-003.
- Novelty: first isolated for `GAME-0849`. See [TAXONOMY_CHANGE_589](../../research/taxonomy-changes/TAXONOMY_CHANGE_589.md). No external novelty claim.

## TIM-052 — Commit an editable party projection to playback before the hostile response

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The game successively projects planned friendly commands on a temporary board that remains editable. A separate commit starts the accepted party sequence from the turn’s live initial state. The surviving opponents respond after that execution, before a fresh planning phase.
- Includes: The first harbour draft shows two projected defeats. Holding Action returns to the pre-plan battle state for resolution, registers the two defeats during Action and then lets enemies act.
- Excludes: A forecast of enemy attacks before commit. One immediate effect per final player input. A live defence prompt inside the committed animation. Undoing an already completed turn.
- Parameters: Planning state, provisional sequence, commit, separate resolution, surviving opponents and successor phase.
- Evidence: [First harbour planning turn](../games/a-f/demonschool.md), DS-006–DS-008.
- Novelty: first isolated for `GAME-0816`. See [TAXONOMY_CHANGE_556](../../research/taxonomy-changes/TAXONOMY_CHANGE_556.md). No external novelty claim.

## TIM-051 — Open a live timing window inside discrete combat turns

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A discrete command phase hands off to an executing action that accepts timed player inputs before the next command phase. A hostile action can likewise grant a live defensive window without a separate player turn.
- Includes: Select Jump or a shell, perform the active button sequence, then time a jump on an enemy action before receiving the next command menu.
- Excludes: Fully automatic command resolution, a continuously running readiness gauge, or opposing players exchanging priority over a stack.
- Parameters: Command boundary, executing action, live input window, current actor and next selection.
- Evidence: [Castle piggyback lesson](../games/m-r/mario-and-luigi-partners-in-time.md), PT-008.
- Novelty: first isolated for `GAME-0811`. See [TAXONOMY_CHANGE_551](../../research/taxonomy-changes/TAXONOMY_CHANGE_551.md). No external novelty claim.

## TIM-050 — Freeze selected world states while avatar and stage clock advance

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A player-triggered limited effect temporarily holds the environment in its current state while ordinary avatar movement and the elapsed stage clock continue. The effect uses its own remaining-duration measure. Expiration resumes ordinary eligible world progression.
- Includes: Pause preserves the statue approach while Blinx moves to the medal and the elapsed stage counter advances. Once Pause ends, the statue can collapse.
- Excludes: A menu that stops avatar control and the stage clock, playback of retained history, slowing the world without stopping the relevant state, and freezing the final elapsed result.
- Parameters: Frozen environment state, free avatar input, independent stage clock, remaining effect and resumption.
- Evidence: [Blinx: The Time Sweeper decomposition](../games/a-f/blinx-the-time-sweeper.md), BTS-003–BTS-005. The ledger separates observed outcomes from booklet variants.
- Novelty: first isolated for `GAME-0795`. See [TAXONOMY_CHANGE_536](../../research/taxonomy-changes/TAXONOMY_CHANGE_536.md). No external novelty claim.

## TIM-049 — Advance drops faster on movement while allowing slower idle progression

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: In a running board, the next incoming pieces advance on a slower schedule while the player stands still. Moving the controlled actor advances the same drop schedule more quickly. Neither ordinary stance is a pause.
- Includes: New Plains pieces continue to appear while the knight waits and arrive more quickly during movement.
- Excludes: A purely turn-based spawn with no idle progress, a fixed real-time rate, one explicit pause and a manually chosen turbo rate as the only accelerator.
- Parameters: Action-linked progression, idle progression, shared drop process and remaining board capacity.
- Evidence: [Shovel Knight Pocket Dungeon decomposition](../games/s-z/shovel-knight-pocket-dungeon.md), SKPD-002. The developer describes both rates and the release captures show live arrivals between actions.
- Novelty: first isolated for `GAME-0772`. See [TAXONOMY_CHANGE_514](../../research/taxonomy-changes/TAXONOMY_CHANGE_514.md). No external novelty claim.

## TIM-048 — Resolve one committed command with opposing actions in the same interval

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Ordinary combat movement pauses for the player to choose one action. Committing it starts one bounded interval in which player and opponent execute their actions concurrently in continuous space. If the encounter continues, the next decision opens after the interval settles.
- Includes: In Arco’s opening spar, a Move, Wait or aimed punch starts a shared execution window. Relative travel and contact can alter the result of the opposing action within that window.
- Excludes: A multi-command allied phase followed by a hostile phase, a complete party batch resolved in initiative order, an exact public timeline and discretionary live input throughout execution.
- Parameters: Planning state, command commitment, overlapping travel and effects, interval end and next planning state.
- Evidence: [Arco decomposition](../games/a-f/arco.md), ARC-002. The developer account and the two released Act 1 traces distinguish freeze, overlap and return to planning.
- Novelty: first isolated for `GAME-0765`. See [TAXONOMY_CHANGE_507](../../research/taxonomy-changes/TAXONOMY_CHANGE_507.md). No external novelty claim.

## TIM-047 — Alternate complete combat phases with a fresh opposing roll after handoff

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Resolve the current side’s selected actions as they are committed. If both sides survive, hand off control and obtain the next side’s own newly rolled supply before it chooses actions.
- Includes: Warrior equipment actions followed by End Turn and the autonomous Marshmallow’s rolled reply.
- Excludes: Simultaneous commitment, a preselected enemy move simply executed on handoff, and interleaved readiness-ordered turns.
- Parameters: side order, refresh event, turn transfer and defeat interrupt.
- Evidence: [Dicey Dungeons decomposition](../games/a-f/dicey-dungeons.md), DD-004, DD-006, DD-007. Mobile reference footage and the cited equipment, status or progression evidence support this boundary. The exact Android executable was not measured.
- Novelty: first isolated for `GAME-0664`. See [TAXONOMY_CHANGE_410](../../research/taxonomy-changes/TAXONOMY_CHANGE_410.md). No external novelty claim.

## TIM-046 — Suspend both combatants and shared readiness while choosing an encounter command

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Opening the combat command window freezes hostile and player combat progression and the acting unit’s shared readiness accrual. The player may inspect or choose an affordable command. Commitment or cancellation returns control to live combat.
- Includes: Check the cost and select the gun with the command window open. No readiness accrues until the live battle resumes.
- Excludes: A pause with no orders, a menu that allows the enemy or gauge to keep advancing, or automatic alternation of turns.
- Parameters: Live encounter, paused command interface, player and enemy progression, shared gauge and commitment or cancellation.
- Evidence: [Panzer Dragoon Saga decomposition](../games/m-r/panzer-dragoon-saga.md), PDS-004 and PDS-005. The original Sega booklet and attributed disc 1 recordings delimit the scope.
- Novelty: first isolated for `GAME-0647`. See [TAXONOMY_CHANGE_393](../../research/taxonomy-changes/TAXONOMY_CHANGE_393.md). No external novelty claim.

## TIM-045 — Complete bounded discussion rounds before opening a separate ballot

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The system advances a staged discussion through a finite visible round count. Each round may contain a statement and responses or a silent continuation. The ballot and its settlement follow that discussion phase, with their own controls rather than a running discussion clock.
- Includes: Five visibly numbered Day 2 discussion rounds before the dedicated first-loop ballot in Gnosia.
- Excludes: Real-time debate timeout, freely reopening a settled ballot, voting during every statement or assuming an exact rule for all future debates.
- Parameters: Discussion round, admissible response opportunities, final round, ballot entry and settlement.
- Evidence: [Gnosia decomposition](../games/g-l/gnosia.md), GN-003, GN-004. The launch notices and attributed Japanese PlayStation Vita traces support the scoped behavior as specified in the claim ledger.
- Novelty: first isolated for `GAME-0630`. See [TAXONOMY_CHANGE_376](../../research/taxonomy-changes/TAXONOMY_CHANGE_376.md). No external novelty claim.

## TIM-044 — Allow one bonus action per player phase after a perfect pattern placement

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: A skill placement that meets the perfect-hit predicate grants a bonus action within the current player phase. A second perfect placement during that bonus action does not make another bonus available in the same phase.
- Includes: Perfect Hit granting Extra Turn in the first Keep Driving Tractor event, followed by a further perfect hit and the Road Phase.
- Excludes: An unconditional two-action turn, an unlimited combo chain, a refund of the skill’s activation cost, or a guaranteed bonus for partial alignment.
- Parameters: Current player phase, qualifying placement, bonus availability, extra action and next road resolution.
- Evidence: [Keep Driving decomposition](../games/g-l/keep-driving.md), KD-003–KD-006. The retail-period Windows openings support the scoped behavior as specified in the claim ledger.
- Novelty: first isolated for `GAME-0628`. See [TAXONOMY_CHANGE_374](../../research/taxonomy-changes/TAXONOMY_CHANGE_374.md). No external novelty claim.

## TIM-043 — Advance the case clock on selected time-priced interactions

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: the investigation calendar advances in declared time increments when a time-priced interaction is committed. The player can move between relevant positions or review a currently open comparison without continuously consuming that clock, letting action choice budget time before the case deadline.
- Includes: Opening a marked examination can spend an in-game minute. Select evidence details inside the open comparison and read the deduction without the displayed minutes continuously decreasing.
- Excludes: A continuous real-time timer, a clock advanced once per input regardless of type, a duration that has no deadline implications or claiming all pauses and rooms share identical time rules.
- Parameters: Case clock, priced interaction, time increment, free inspection phase, route context and due time.
- Evidence: [The Séance of Blake Manor decomposition](../games/s-z/the-seance-of-blake-manor.md), BM-002, BM-003, BM-010. The commercial Steam capture and firsthand route report support the scoped rules as specified in the claim ledger.
- Novelty: first isolated for `GAME-0606`; see [TAXONOMY_CHANGE_352](../../research/taxonomy-changes/TAXONOMY_CHANGE_352.md). No external novelty claim.

## TIM-042 — Suspend local real time to place individual defenders and resume combat

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: A tactical command view pauses the active stage while the player cycles the available defenders and issues positional orders within the view. Leaving the view resumes the phase clock and ordinary movement and combat.
- Includes: Open the villager Command Screen during Myoko Pass, assign a new Woodcutter position and return to Soh.
- Excludes: The system pause menu without orders, attack-power selection alone, global omniscient placement, or switching the whole battle to discrete turns.
- Parameters: Command view, paused stage clock, selected defender, target location, eligible range and resume event.
- Evidence: [Kunitsu-Gami decomposition](../games/g-l/kunitsu-gami-path-of-the-goddess.md), KG-004, KG-006. The full-release Capcom manual and corroborating PS5 and release-game evidence establish the conditional transition. Exact timings and internal values are not measured.
- Novelty: first isolated for `GAME-0583`; see [TAXONOMY_CHANGE_329](../../research/taxonomy-changes/TAXONOMY_CHANGE_329.md). No external novelty claim.

## TIM-041 — Alternate timed preparation and defence until the stage operation completes

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: A live stage alternates daytime preparation and night defence at phase boundaries. During preparation the player can accelerate time, while night releases attackers toward the protected actor until day returns. Surviving dawn restores preparation with the same stage progress.
- Includes: Prepare Myoko Pass by day, defend Yoshiro after dusk, and extend the preserved route again at dawn.
- Excludes: An ecological cosmetic cycle, fixed manually started waves independent of a clock, clearing solely by defeating the last hostile, or exact elapsed seconds inferred from recordings.
- Parameters: Current phase, remaining phase time, optional daytime acceleration, hostile release, preserved progress and stage terminal.
- Evidence: [Kunitsu-Gami decomposition](../games/g-l/kunitsu-gami-path-of-the-goddess.md), KG-005, KG-006, KG-008. The full-release Capcom manual and corroborating PS5 and release-game evidence establish the conditional transition. Exact timings and internal values are not measured.
- Novelty: first isolated for `GAME-0583`; see [TAXONOMY_CHANGE_329](../../research/taxonomy-changes/TAXONOMY_CHANGE_329.md). No external novelty claim.

## TIM-040 — Alter live scene and avatar tempos with independently held effects

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: A player-held effect reduces the ongoing scene’s rate while interactions remain live. A second learned effect can accelerate the avatar’s movement and attacks. Their overlap can preserve world slowdown while mitigating the player’s movement slowdown, without converting the sequence to discrete turns.
- Includes: Hold Slow for a falling drop or strike window, use Mach Speed for accelerated movement, and hold both for movement during active Slow.
- Excludes: Moving to control global time; pausing; rewinding solved actions; merely disabling input; assigning a fixed rate or frame data.
- Parameters: Mode availability, held inputs, affected scene and actor processes, overlap, release and shared readiness.
- Evidence: [Viewtiful Joe decomposition](../games/s-z/viewtiful-joe.md), VJ-002, VJ-005, VJ-006. Capcom’s GameCube manual and corroborating route evidence establish the conditional transition. Exact timings and internal values are not measured.
- Novelty: first isolated for `GAME-0580`; see [TAXONOMY_CHANGE_326](../../research/taxonomy-changes/TAXONOMY_CHANGE_326.md). No external novelty claim.

## TIM-039 — Resolve each reached measure before committing a later measure

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: The battle progresses through a shown sequence of action measures. At a selectable allied measure the player chooses and resolves the current action, including its eligible live timing window, before choosing a later measure. Scheduled hostile measures resolve when reached.
- Includes: Resolve a timed Cadence attack, inspect the changed BP and health, then choose the eligible actor and command for the next allied measure.
- Excludes: Batching all allied commands before any resolution, a real-time readiness gauge racing during menu reading, or a fixed single-input automatic round.
- Parameters: Current measure, eligible actor, chosen command, live resolution, hostile slot and next decision state.
- Evidence: [People of Note decomposition](../games/m-r/people-of-note.md), PON-002, PON-003, PON-006. Developer accounts, Switch 2 release reviews and source-attributed battle stills establish the scoped transitions. Exact console build and timing limits are qualified in the game record.
- Novelty: first isolated for `GAME-0577`; see [TAXONOMY_CHANGE_323](../../research/taxonomy-changes/TAXONOMY_CHANGE_323.md). No external novelty claim.

## TIM-038 — Advance a shared discrete clock until an actor’s delay reaches zero

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: When the current activation ends, advance the shared tactical clock through pending delays until an eligible actor reaches zero. That actor can activate before others whose delays remain positive.
- Includes: With pending delays 8, 3 and 5, advance three units. The actor at zero becomes ready while the others still have delays 5 and 2.
- Excludes: Fixed alternating rounds, real-time filling gauges during input or assuming an undocumented priority for simultaneous equal delays.
- Parameters: Pending per-actor delays, common discrete clock, zero threshold and eligible actor.
- Evidence: [Metal Gear Acid decomposition](../games/m-r/metal-gear-acid.md), MGA-003. The original manual and launch-period PSP play accounts establish the scoped transitions. Region and runtime limits are qualified in the game record.
- Novelty: first isolated for `GAME-0575`; see [TAXONOMY_CHANGE_321](../../research/taxonomy-changes/TAXONOMY_CHANGE_321.md). No external novelty claim.

## TIM-037 — Scale active world progression with tracked player movement

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: During live embodied play, tracked player movement controls how quickly the hostile and projectile simulation progresses. Remaining still strongly slows that progression; moving to aim, reach or evade advances the world as well as changing the player pose. This is neither a fixed independent action clock nor a discrete player/enemy turn exchange.
- Includes: Original SUPERHOT VR movement-linked slow time. No exact zero-motion floor, pose-channel weighting, native sampling or universal head-turn threshold is inferred from the slogan about time moving only when the player moves.
- Excludes: A manual pause; an optional consumable slow-time button; a fixed-duration dodge; assuming every tiny tracking twitch advances time equally or that stillness guarantees perfect zero progression.
- Parameters: Tracked movement, active simulation interval, movement-to-time relation, stillness floor, projectile/hostile progression and pose.
- Evidence: [SUPERHOT VR decomposition](../games/s-z/superhot-vr.md), SHV-002. Official Quest launch material, developer statements and qualified released-version accounts support the common rules; no native Quest binary, exact time floor or recovery coefficient was measured.
- Novelty: first isolated for `GAME-0567`; see [TAXONOMY_CHANGE_313](../../research/taxonomy-changes/TAXONOMY_CHANGE_313.md). No external novelty claim.

## TIM-036 — A manual field save retains the area-entry snapshot instead of the live position

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: An allowed manual save request during field play records the state from entry into the current area rather than the latest live position and progression; later continuation therefore cannot be treated as exact suspension of the moment when Save was requested.
- Includes: The original Boktai manual’s area-entry saving rule, alongside its explicit event exceptions and area-entry Continue rule.
- Excludes: A continuous live-position save; a one-use exact suspend; player-selectable reversible time; asserting per-field rollback or a native save experiment not performed.
- Parameters: Current area, entry snapshot, save request, restricted event, persisted record and resumed boundary.
- Evidence: [Boktai decomposition](../games/a-f/boktai-the-sun-is-in-your-hand.md), BOK-011. Native sensor, exact coefficients and field-by-field persistence are not reproduced; source limits remain in the game record.
- Novelty: first isolated for `GAME-0557`; see [TAXONOMY_CHANGE_303](../../research/taxonomy-changes/TAXONOMY_CHANGE_303.md). No external novelty claim.

## TIM-035 — Stop the rescue clock for host transfers and resume it for live object tricks

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The player switches between a frozen phase for inspection and transfers between nearby hosts and a running phase for object commands and their consequences. Transfers can complete without advancing the rescue clock.
- Includes: Enter Ghost World to reach the fan, return to the live scene to start it, and stop time again to switch to the flag.
- Excludes: A pause with no traversing input, queueing powers while an unrelated combat radial is open, or editing historical event frames.
- Parameters: Mode, clock progression, location transfer, live command and world event settlement.
- Evidence: [Ghost Trick decomposition](../games/g-l/ghost-trick-phantom-detective.md), GT-003–GT-007.
- Novelty: first isolated for `GAME-0533`; see [TAXONOMY_CHANGE_280](../../research/taxonomy-changes/TAXONOMY_CHANGE_280.md).

## TIM-034 — Resume an unsaved field level only from its boundary snapshot

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: ordinary quit and reload during a field level discard its unsaved progression and resume the retained state at that level's entry boundary rather than the latest live position; separately permitted home saves and abandonment-to-home remain distinct persistence paths.
- Includes: Pacific Drive PC 1.4.0 Quit to Menu losing current-level progress and resuming from its start, contrasted with garage saving and Abandon, Save, Quit.
- Excludes: A mid-field suspend continuation; continuous rewind to arbitrary moments; automatic return with an abandonment penalty; deleting the whole campaign; claiming the hidden recording options are proven.
- Parameters: Current level, entry snapshot, unsaved progression, quit, reload, permitted home save and distinct abandonment path.
- Evidence: [Pacific Drive decomposition](../games/m-r/pacific-drive.md), P2 official PC 1.4.0 Quit to Menu versus Abandon Save Quit; 2025 Suspend Run excluded. Source-specific limits remain in the claim ledger; no native execution or current-binary parity.
- Novelty: first isolated for `GAME-0500`; counterexamples reviewed in [`TAXONOMY_CHANGE_237`](../../research/taxonomy-changes/TAXONOMY_CHANGE_237.md). No external novelty claim.

## TIM-033 — Complete party planning before an interleaved automatic round

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `Medium`
- Definition: combat waits while the player inspects and assigns the eligible party’s commands; only after the complete batch is committed does one automatic interleaved allied/hostile round settle, returning to party planning if the encounter remains open.
- Includes: original Golden Sun’s complete party command entry followed by agility-ordered resolution.
- Excludes: an ATB gauge advancing during selection; one input followed by the whole resolution; freely executing a player phase before a separate hostile phase; a real-time deadline on menu deliberation.
- Parameters: eligible party, command-entry sequence, commitment boundary, automatic round and next planning state.
- Evidence: [Golden Sun decomposition](../games/g-l/golden-sun.md), original Nintendo booklet pp. 34–44; GS-001.
- Novelty: first isolated for `GAME-0489`; command entry and action execution are separate without a live readiness clock.

## TIM-032 — Suspend campaign time in live duels and prize selection but not sea battle

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `Medium`
- Definition: the campaign calendar advances during the live naval phase at its declared battle rate, but remains suspended during live captain duels and untimed prize menus; a frozen campaign calendar does not turn the duel into discrete turns.
- Includes: original Windows Sid Meier's Pirates! ordinary sea encounter. Sea battle advances campaign time; fencing remains live while that calendar stops.
- Excludes: A real-world calendar; one universal clock for all phases; a turn-based duel inferred from frozen campaign time; exact unmeasured conversion rates.
- Parameters: phase, campaign calendar, naval rate, suspended phases, duel live time and menu time.
- Evidence: [Sid Meier's Pirates! decomposition](../games/s-z/sid-meiers-pirates.md), publisher PC manual; claim PIR-013. Exact executable revision, timings and direct play remain uninspected.
- Novelty: first isolated for `GAME-0487`; transfer tests in `TAXONOMY_CHANGE_224` preserve prior boundaries.

## TIM-001 — Discrete turn with automatic resolution

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the player supplies one discrete input, after which the system
  completes all resulting state changes before accepting the next input.
- Includes: one 2048 direction followed by movement, merges, scoring and spawn;
  one Minesweeper reveal followed by zero-region expansion; one Royal Match
  move followed by all match, power-up, collapse, refill and cascade effects;
  one Water Sort source-destination choice followed by maximal pouring; one
  Baba Is You direction followed by movement and rule recalculation; one
  Threes swipe followed by one-step shift, merging and successor insertion; one
  Balatro play or discard followed by evaluation and hand refill; one Peg
  Solitaire jump followed by removal of the intervening peg; one Dorfromantik
  tile placement followed by edge, group, quest, score and supply resolution;
  one Stephen's Sausage Roll move or turn followed by fork contact, sausage
  slide / roll, cooking and failure / completion checks; one A Good Snowman Is
  Hard to Build movement followed by snow depletion, growth, stack transfer
  and completion checks; one Snakebird head step followed by body propagation,
  fruit growth, exit activation, unsupported falling and death / completion;
  one Hexcells Infinite binary assertion followed by immediate truth
  adjudication, mistake handling and completion checking; one turn-costing
  Shogun Showdown movement, queue edit or queue activation followed by all
  player and hostile state advancement; one A Monster's Expedition push
  followed by the complete log tip or maximal roll, bridge settlement and
  arrival check; one Bonfire Peaks input followed by the complete carried-
  footprint movement, fire consumption and completion check; one Golf Peaks
  card-direction commitment followed by complete staged ball travel, terrain
  response, settlement and hole-entry evaluation; one inbento placement
  followed by footprint validation, inventory consumption, covered-cell
  overwrite and exact-recipe evaluation; one KAMI seed-and-colour commitment
  followed by complete component recolouring, same-class coalescence, move
  accounting and whole-field evaluation; one HOOK trigger press followed by
  complete linked retraction, removal or collision-and-reset adjudication; one
  Inertia direction followed by the complete straight slide, transit
  collection, stopping and mine / completion checks.
- Excludes: real-time input and simultaneous unresolved planning.
- Evidence: [2048 decomposition](../games/0-9/2048.md) and
  [Minesweeper decomposition](../games/m-r/minesweeper.md), and
  [Royal Match decomposition](../games/m-r/royal-match.md), and
  [Water Sort decomposition](../games/s-z/water-sort.md), and
  [Baba Is You decomposition](../games/a-f/baba-is-you.md), and
  [Threes decomposition](../games/s-z/threes.md), and
  [Balatro decomposition](../games/a-f/balatro.md), and
  [Peg Solitaire decomposition](../games/m-r/peg-solitaire.md), and
  [Dorfromantik decomposition](../games/a-f/dorfromantik.md), and
  [Stephen's Sausage Roll decomposition](../games/s-z/stephens-sausage-roll.md),
  [A Good Snowman Is Hard to Build decomposition](../games/a-f/a-good-snowman-is-hard-to-build.md),
  [Snakebird decomposition](../games/s-z/snakebird.md), and
  [Hexcells Infinite decomposition](../games/g-l/hexcells-infinite.md), and
  [Shogun Showdown decomposition](../games/s-z/shogun-showdown.md), and
  [Can of Wormholes decomposition](../games/a-f/can-of-wormholes.md), and
  [A Monster's Expedition decomposition](../games/a-f/a-monsters-expedition.md), and
  [Bonfire Peaks decomposition](../games/a-f/bonfire-peaks.md), and
  [Golf Peaks decomposition](../games/g-l/golf-peaks.md), and
  [inbento decomposition](../games/g-l/inbento.md), and
  [KAMI decomposition](../games/g-l/kami.md), and
  [HOOK decomposition](../games/g-l/hook.md), and
  [Inertia decomposition](../games/g-l/inertia.md).
- Additional support: [Darkest Dungeon decomposition](../games/a-f/darkest-dungeon.md),
  for one committed skill, shift or pass input per hero turn followed by automatic resolution and interleaved hostile turns until the next hero input.
- Additional support: [Pokémon Red Version decomposition](../games/m-r/pokemon-red-version.md),
  for each committed battle command settling its ordered player/opponent effects
  before the next command menu accepts input.
- Novelty: not assessed.

## TIM-002 — Self-paced sequential action

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the player may pause between discrete actions, and each completed
  action changes state without a time-driven system step.
- Includes: an untimed physical Rubik's Cube solve; a printed Sudoku solved
  without an external competition timer; a classic Sokoban level without a
  timer or automatic motion; classic FreeCell with manual card transfers; a
  printed Nonogram solved without an external timer; Return of the Obra Dinn
  ship exploration, frozen-memory inspection and book revision; Gorogoa's
  ordinary view exploration, layer separation and panel composition; Patrick's
  Parabox movement, pushes and containment transitions; tracing and revising
  an untimed foundational The Witness panel path; rearranging Carto map
  fragments and walking through the resulting world without a forced clock;
  drafting, inspecting and traversing Blue Prince rooms without a real-time
  deadline inside the room;
  inspecting, extracting terms and revising the event Scroll in The Case of the
  Golden Idol; drawing, retracting and redrawing LYNE routes without a forced
  clock or time-driven board step; assigning and revising Hexologic pip values
  without a forced clock or automatic world step; inspecting and selecting a
  valid triple from a fixed SET solitaire field without a deadline; completing
  Mastermind proposals against one fixed code without a deadline; entering
  Wordle guesses without a per-row deadline; pressing Lights Out buttons
  without a forced clock or autonomous board change between presses; assigning
  and revising Slant diagonals without a deadline; placing and revising Tents
  occupancy marks without a forced clock; placing and revising Dominosa pairs;
  cycling and revising Bridges link multiplicities; assigning and revising
  Light Up bulbs without autonomous change or a deadline; selecting and
  revising Loopy edges without a forced clock or time-driven board step;
  assigning and revising Map region colours without autonomous progression;
  drawing and revising Galaxies region boundaries without a forced clock;
  assigning and revising Filling digits without a deadline; assigning and
  revising Keen digits without a deadline; rotating, locking and revising Net
  tiles without a forced clock or autonomous network change; shifting and
  revising Netslide lines without automatic progression between moves;
  inspecting and manipulating The Room's first safe without a forced clock;
  reassembling Josef in Machinarium's scrapyard without autonomous progression
  between committed interactions; handing Day of the Tentacle's battery
  ingredients to Red Edison without partial-set decay or a deadline; rotating
  Monument Valley's Chapter I bridge and selecting Ida's destination without a
  deadline or independent world progression between commands; annotating,
  matching and revising Chants of Sennaar glyph hypotheses while the world
  waits for the next discrete input.
- Excludes: competition timing as an external scoring condition; automatic
  post-action resolution; continuous real-time state change.
- Parameters: action granularity and any externally imposed solve timer.
- Evidence: [Rubik's Cube decomposition](../games/m-r/rubiks-cube.md) and
  [Sudoku decomposition](../games/s-z/sudoku.md), and
  [Sokoban decomposition](../games/s-z/sokoban.md), and
  [FreeCell decomposition](../games/a-f/freecell.md), and
  [Nonogram decomposition](../games/m-r/nonogram.md), and
  [Chess decomposition](../games/a-f/chess.md), and
  [Flow Free decomposition](../games/a-f/flow-free.md), and
  [LYNE decomposition](../games/g-l/lyne.md), and
  [Return of the Obra Dinn decomposition](../games/m-r/return-of-the-obra-dinn.md),
  [Gorogoa decomposition](../games/g-l/gorogoa.md), and
  [Patrick's Parabox decomposition](../games/m-r/patricks-parabox.md), and
  [The Witness decomposition](../games/s-z/the-witness.md),
  [Carto decomposition](../games/a-f/carto.md),
  [The Case of the Golden Idol decomposition](../games/s-z/the-case-of-the-golden-idol.md), and
  [Hexologic decomposition](../games/g-l/hexologic.md), and
  [Rush Hour decomposition](../games/m-r/rush-hour.md), and
  [SET decomposition](../games/s-z/set.md), and
  [Mastermind decomposition](../games/m-r/mastermind.md), and
  [Wordle decomposition](../games/s-z/wordle.md), and
  [Lights Out decomposition](../games/g-l/lights-out.md), and
  [Slant decomposition](../games/s-z/slant.md), and
  [Tents decomposition](../games/s-z/tents.md), and
  [Bridges decomposition](../games/a-f/bridges.md), and
  [Light Up decomposition](../games/g-l/light-up.md), and
  [Loopy decomposition](../games/g-l/loopy.md), and
  [Map decomposition](../games/m-r/map.md), and
  [Galaxies decomposition](../games/g-l/galaxies.md), and
  [Filling decomposition](../games/a-f/filling.md), and
  [Keen decomposition](../games/g-l/keen.md), and
  [Pearl decomposition](../games/m-r/pearl.md), and
  [Signpost decomposition](../games/s-z/signpost.md), and
  [Net decomposition](../games/m-r/net.md), and
  [Netslide decomposition](../games/m-r/netslide.md), and
  [The Room decomposition](../games/s-z/the-room.md), and
  [Machinarium decomposition](../games/m-r/machinarium.md), and
  [Day of the Tentacle decomposition](../games/a-f/day-of-the-tentacle.md),
  [The Talos Principle decomposition](../games/s-z/the-talos-principle.md), and
  [Monument Valley decomposition](../games/m-r/monument-valley.md), and
  [Chants of Sennaar decomposition](../games/a-f/chants-of-sennaar.md).
- Novelty: not assessed.

## TIM-003 — Real-time input during forced progression

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the system advances the decision state on a real-time schedule
  while accepting player inputs during the bounded interval before the current
  state becomes fixed.
- Includes: moving, rotating or accelerating an NES Tetris tetromino while
  gravity continues to schedule descent and eventual lock; placing Pipe Dream
  pieces while Flooz advances through the constructed pipeline; editing a Mini
  Metro network while stations, demand and vehicles progress on the running
  simulation clock; cutting Cut the Rope supports while the candy continues to
  swing, fall and collide under live physics; composing a Gorogoa panel during
  its single developer-identified moving timing puzzle; attaching World of Goo
  nodes while gravity, elasticity, buoyancy and loose-ball traversal continue;
  issuing Bad North squad orders while carriers, soldiers and combat advance,
  with selection slowdown as a parameter; placing Loop Hero cards and replacing
  equipment while the hero, day clock and encounters progress, with pause as a
  planning control; navigating and editing a HUMANITY trial while gates release
  people and the crowd advances, with stop-time and fast-forward controls;
  repositioning Tin Hearts routing devices while soldiers walk and collide,
  with pause and fast-forward as rate controls; moving and firing portals while
  Portal body physics continues; running, jumping or operating switches while
  Braid enemies and platforms advance; dispatching and recalling Pikmin while
  surface tasks, transport, combat and the day clock advance; creating and
  swapping The Swapper bodies while slowed gravity and collision continue;
  moving, jumping and stamping images while Viewfinder body physics remains
  live; combining and applying The Longest Journey's fishing instrument while
  its unpatched inflated ducky continues to lose air toward clamp closure;
  moving, aiming and releasing a Superliminal chess piece while held-pose
  updates and released-body gravity remain live; changing Manifold Garden's
  gravity frame or steering a periodic fall while body physics continues;
  carrying, dropping and crossing Maquette's recursive key while held pose,
  collision and avatar motion remain live; placing, configuring or removing
  Factorio factory entities while mining, transport, crafting, research,
  electricity, pollution and hostile agents continue to advance on the live
  simulation clock; editing SimCity 4 or Cities: Skylines roads, zones,
  services and policy while development, traffic and finances continue on the
  running clock; navigating, aiming, fighting, hacking and driving while
  Cyberpunk 2077 world agents and combat continue in real time; moving,
  attacking, healing, casting and contesting while Marvel Rivals combat and
  objective clocks remain live; navigating, striking, casting, binding and
  evading while Hollow Knight: Silksong enemies and hazards continue in real
  time; moving, grappling, operating switches, piloting and firing while Split
  Fiction Chapter 1 hazards, vehicles and hostiles continue in real time;
  directing Farrah while motives, mood, autonomy and social activity continue
  in The Sims 4 Live Mode; moving, passing, shooting, switching and tackling
  while the EA SPORTS FC 26 ball, players, referee and match clock continue;
  pressing or holding Geometry Dash's one vertical control while Stereo
  Madness continues its automatic travel, physics and authored level clock;
  moving, attacking, guarding, throwing or spending Drive while both Street
  Fighter 6 combatants, projectiles, recovery states and the round clock remain
  live; moving, observing, breaching, shooting, using gadgets and planting or
  disabling the defuser while Rainbow Six Siege phase clocks and opponents
  advance; revising Football Manager 26 roles, instructions and substitutions
  while the autonomous match, player condition and clock continue; steering,
  jumping, boosting and contacting the ball while all Rocket League cars, ball
  physics, pad opportunities and the match clock continue; steering, braking,
  boosting and ramming during Need for Speed Payback while the carrier,
  Enforcers, traffic, damage and mission pressure continue; steering, braking
  and crossing waypoints in Trackmania while car motion and the attempt clock
  continue; steering and braking in Need for Speed Underground while the three
  rivals, collision state and opening Circuit clock continue; steering,
  drifting, using items and collecting coins in Mario Kart 8 Deluxe while
  eleven CPU rivals, item threats and course position continue.
- Excludes: a discrete input followed by completed automatic resolution;
  self-paced actions with no time-driven state change; an external timer that
  only measures performance.
- Parameters: update frequency, input-repeat timing, pause rule and speed
  progression. A pause command may provide unbounded planning time without
  changing the fact that running simulation time independently mutates state.
- Evidence: [Factorio decomposition](../games/a-f/factorio.md).
- Evidence: [Tetris decomposition](../games/s-z/tetris.md),
  [Pipe Mania decomposition](../games/m-r/pipe-mania.md), and
  [Mini Metro decomposition](../games/m-r/mini-metro.md), and
  [Cut the Rope decomposition](../games/a-f/cut-the-rope.md), and
  [Gorogoa decomposition](../games/g-l/gorogoa.md), and
  [Lemmings decomposition](../games/g-l/lemmings.md), and
  [World of Goo decomposition](../games/s-z/world-of-goo.md), and
  [Bad North decomposition](../games/a-f/bad-north.md), and
  [Loop Hero decomposition](../games/g-l/loop-hero.md), and
  [HUMANITY decomposition](../games/g-l/humanity.md), and
  [Tin Hearts decomposition](../games/s-z/tin-hearts.md),
  [Portal decomposition](../games/m-r/portal.md), and
  [Braid decomposition](../games/a-f/braid.md), and
  [Pikmin 4 decomposition](../games/m-r/pikmin-4.md),
  [The Swapper decomposition](../games/s-z/the-swapper.md),
  [Viewfinder decomposition](../games/s-z/viewfinder.md),
  [The Longest Journey decomposition](../games/s-z/the-longest-journey.md),
  [Fez decomposition](../games/a-f/fez.md), and
  [Echochrome decomposition](../games/a-f/echochrome.md), and
  [Superliminal decomposition](../games/s-z/superliminal.md), and
  [Manifold Garden decomposition](../games/m-r/manifold-garden.md), and
  [Maquette decomposition](../games/m-r/maquette.md), and
  [Antichamber decomposition](../games/a-f/antichamber.md),
  [SimCity 4 Deluxe Edition decomposition](../games/s-z/simcity-4-deluxe-edition.md)
  [Cities: Skylines decomposition](../games/a-f/cities-skylines.md), and
  [Cyberpunk 2077 decomposition](../games/a-f/cyberpunk-2077.md), and
  [Marvel Rivals decomposition](../games/m-r/marvel-rivals.md), and
  [Hollow Knight: Silksong decomposition](../games/g-l/hollow-knight-silksong.md), and
  [Monster Hunter Wilds decomposition](../games/m-r/monster-hunter-wilds.md), and
  [Split Fiction decomposition](../games/s-z/split-fiction.md),
  [The Sims 4 decomposition](../games/s-z/the-sims-4.md) and
  [Pokémon Legends: Z-A decomposition](../games/m-r/pokemon-legends-z-a.md), and
  [Dead by Daylight decomposition](../games/a-f/dead-by-daylight.md), and
  [EA SPORTS FC 26 decomposition](../games/a-f/ea-sports-fc-26.md), and
  [The Binding of Isaac: Rebirth decomposition](../games/s-z/the-binding-of-isaac-rebirth.md), and
  [Geometry Dash decomposition](../games/g-l/geometry-dash.md), and
  [Street Fighter 6 decomposition](../games/s-z/street-fighter-6.md), and
  [Rainbow Six Siege decomposition](../games/s-z/tom-clancys-rainbow-six-siege.md),
  [Football Manager 26 decomposition](../games/a-f/football-manager-26.md), and
  [Rocket League decomposition](../games/m-r/rocket-league.md), and
  [Age of Empires II: Definitive Edition decomposition](../games/a-f/age-of-empires-ii-definitive-edition.md), and
  [War Thunder decomposition](../games/s-z/war-thunder.md), and
  [Need for Speed Payback decomposition](../games/m-r/need-for-speed-payback.md),
  [Trackmania decomposition](../games/s-z/trackmania.md), and
  [Need for Speed Underground decomposition](../games/m-r/need-for-speed-underground.md).
- Evidence: [Terraria decomposition](../games/s-z/terraria.md).
- Additional support: [Don't Starve Together decomposition](../games/a-f/dont-starve-together.md),
  for simultaneous two-player input while survival, fuel, clock and ecology advance.
- Additional support: [Team Fortress 2 decomposition](../games/s-z/team-fortress-2.md),
  for simultaneous team input while combat, cart, respawn waves and clock advance.
- Additional support: [Left 4 Dead 2 decomposition](../games/g-l/left-4-dead-2.md),
  for simultaneous Survivor, bot, Infected, channel and Director evolution.
- Additional support: [Destiny 2 decomposition](../games/a-f/destiny-2.md),
  for simultaneous Guardian, hostile, projectile, objective and readiness evolution.
- Additional support: [Brawlhalla decomposition](../games/a-f/brawlhalla.md),
  for simultaneous fighter, weapon, damage, recovery and match-clock evolution.
- Additional support: [Command & Conquer Remastered Collection decomposition](../games/a-f/command-and-conquer-remastered-collection.md),
  for simultaneous production, power, movement, combat and trigger evaluation
  while further commands remain available.
- Additional support: [Forza Horizon 5 decomposition](../games/a-f/forza-horizon-5.md),
  for simultaneous car input, Drivatar motion and race-state progression.
- Additional support: [Cuphead decomposition](../games/a-f/cuphead.md),
  for simultaneous movement, firing, parry input, projectiles and phase combat.
- Additional support: [Resident Evil 2 (2019 remake) decomposition](../games/m-r/resident-evil-2-2019.md),
  for zombie approach, focus, reload and damage advancing while input remains available.
- Additional support: [Resident Evil: Director's Cut decomposition](../games/m-r/resident-evil-directors-cut.md),
  for movement, zombie approach, shots and damage advancing in real time outside paused status, map and save selection.
- Additional support: [Dead Cells decomposition](../games/a-f/dead-cells.md),
  for enemies, projectiles, traps, the recovery drain, the protection cooldown and the run timer advancing while inputs are accepted.
- Additional support: [TEKKEN 8 decomposition](../games/s-z/tekken-8.md),
  for both fighters, attacks, recovery states, the Heat timer, Rage and the round clock advancing while inputs are accepted.
- Additional support: [Cities: Skylines II decomposition](../games/a-f/cities-skylines-ii.md),
  for road, zoning, facility and speed commands accepted while construction,
  occupancy, demand, utility flow, the monthly upkeep charge and the
  periodic progression tick advance on the live clock.
- Additional support: [DEATH STRANDING DIRECTOR'S CUT decomposition](../games/a-f/death-stranding-directors-cut.md),
  for load sway, stamina, terrain, water and weather exposure advancing while
  traversal and bracing inputs remain available.
- Additional support: [Halo 3 decomposition](../games/g-l/halo-3.md),
  for movement, combat, shield-delay and reinforcement state advancing continuously.
- Additional support: [Gran Turismo decomposition](../games/g-l/gran-turismo.md),
  for continuous vehicle motion and a running B-1 test clock while throttle and
  braking inputs remain open.
- Additional support: [StarCraft II decomposition](../games/s-z/starcraft-ii.md),
  for live pathing, sight, combat, reinforcements and mission evaluation while
  further unit commands remain available.
- Additional support: [Battletoads decomposition](../games/a-f/battletoads.md),
  for live hostile movement, attacks, damage, healing, riding and boss volleys
  while new movement and combat inputs remain available.
- Additional support: [Warcraft III: Reign of Chaos decomposition](../games/s-z/warcraft-iii-reign-of-chaos.md),
  for live group pathing, sight, combat, mana and mission gates advancing while
  further unit commands remain available.
- Additional support: [Duck Hunt decomposition](../games/a-f/duck-hunt.md),
  for the visible duck continuing to move toward timeout while Zapper aim and
  trigger input remain available.
- Novelty: not assessed.

- Additional support: [Super Metroid decomposition](../games/s-z/super-metroid.md),
  for movement, aiming, combat, Morphing Ball and Bomb placement while enemies,
  hazards and the Ceres self-destruct clock continue in real time.
- Additional support: [Space Invaders decomposition](../games/s-z/space-invaders.md),
  for lateral movement and fire while the formation and opposing projectiles
  continue on the running arcade schedule.

## TIM-004 — Alternating adversarial turns

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: two opposing decision-makers take exclusive turns in a fixed
  order, and each completed action hands control of the next decision to the
  other side.
- Includes: White moving first and White and Black then alternating in chess.
- Excludes: automatic system response; simultaneous planning; one player taking
  every turn; real-time action without exclusive turns.
- Parameters: side count, starting side, turn order and extra-turn exceptions.
- Evidence: [Chess decomposition](../games/a-f/chess.md).
- Novelty: not assessed.

## TIM-005 — Planning phase before committed hostile resolution

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the player may issue a bounded set of unit commands in flexible
  order during one planning phase, then ends that phase and observes already
  committed hostile and scheduled system events resolve before planning again.
- Includes: the Into the Breach player phase followed by environment and Vek
  attack phases; a Fights in Tight Spaces card-play phase followed by ordered
  primed hostile attacks and the next hand; a Slay the Spire player phase with
  flexible card and potion use followed by End Turn, hostile intents and the
  next hand.
- Excludes: one player input followed immediately by full resolution;
  alternating moves selected by two human decision-makers; simultaneous hidden
  planning.
- Parameters: commands per phase, intra-phase order, resolution order and undo
  availability.
- Evidence: [Into the Breach decomposition](../games/g-l/into-the-breach.md),
  [Fights in Tight Spaces decomposition](../games/a-f/fights-in-tight-spaces.md),
  and [Slay the Spire decomposition](../games/s-z/slay-the-spire.md).
- Novelty: not assessed.

## TIM-006 — Editable design before resettable automatic run

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the player edits a persistent machine design and any authored
  command schedule without time pressure, then starts a deterministic multi-
  cycle run in which design edits are unavailable until execution stops,
  fails, completes or is reset.
- Includes: Opus Magnum's repeated build-program-test-revise loop; SpaceChem's
  self-paced route / symbol editing followed by committed cyclic reactor tests;
  Infinifactory's self-paced conveyor layout followed by a committed factory
  simulation with pause, stop and reset.
- Excludes: editing while a live simulation continues; one input followed by
  one completed automatic response; a bounded tactical planning phase followed
  by hostile resolution and another in-mission planning phase.
- Parameters: stepping and speed controls, pause semantics, reset state,
  success horizon and whether execution can be stopped manually.
- Evidence: [Opus Magnum decomposition](../games/m-r/opus-magnum.md) and
  [SpaceChem decomposition](../games/s-z/spacechem.md), and
  [Infinifactory decomposition](../games/g-l/infinifactory.md).
- Novelty: not assessed.

## TIM-007 — Branchable player-reversible simulation history

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the system retains prior world states across continuous
  progression, lets the player restore one and permits a new intervention whose
  continuation replaces the previously observed future.
- Includes: rewinding Tin Hearts to before a soldier falls, moving a routing
  block and resuming along a different path; rewinding Timelie to before
  capture, changing a timestamped command and seeking the replacement future;
  rewinding already lived Braid states and resuming different local movement,
  with marked entity exceptions as a parameter; restoring a retained Pikmin 4
  autosave from minutes earlier and replaying different task assignments;
  rewinding Viewfinder to before a fall or destructive photograph placement
  and continuing with a different pose; restoring a Cyberpunk 2077 manual or
  autosave and making different combat, dialogue or route choices.
- Excludes: restarting a level from its initial state; undoing one discrete
  move in a self-paced puzzle; watching a non-interactive replay.
- Parameters: history horizon, rewind rate, restoration granularity, editable
  paused state and branch-commit rule.
- Evidence: [Tin Hearts decomposition](../games/s-z/tin-hearts.md) and
  [Timelie decomposition](../games/s-z/timelie.md), and
  [Braid decomposition](../games/a-f/braid.md),
  [Pikmin 4 decomposition](../games/m-r/pikmin-4.md), and
  [Viewfinder decomposition](../games/s-z/viewfinder.md), and
  [Cyberpunk 2077 decomposition](../games/a-f/cyberpunk-2077.md).
- Additional support: [Resident Evil 2 (2019 remake) decomposition](../games/m-r/resident-evil-2-2019.md),
  for twenty manual slots and one auto slot that restore prior states for a different continuation.
- Additional support: [Resident Evil: Director's Cut decomposition](../games/m-r/resident-evil-directors-cut.md),
  for memory-card files that restore a prior mansion state and permit a replacement continuation.
- Additional support: [Prince of Persia: The Sands of Time decomposition](../games/m-r/prince-of-persia-the-sands-of-time.md),
  for restoring a bounded already-lived history through the Dagger and
  resuming a replacement continuation under Sand Tank and Time Circle limits.
- Novelty: not assessed.

## TIM-008 — Random-access editable deterministic action timeline

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: one cursor addresses past, current and prospective simulation
  times; the player may inspect deterministic resolution and edit actor commands
  at the selected time without entering a separate locked execution phase.
- Includes: Timelie's media-player timeline, where commands for the girl and cat
  can be inserted or cleared after seeking backward or forward.
- Excludes: a machine design edited only before a locked run; live real-time
  intervention with pause; replay controls that cannot alter the plan.
- Parameters: timeline horizon, seek direction and speed, command persistence,
  edit granularity, recomputation boundary and playback mode.
- Evidence: [Timelie decomposition](../games/s-z/timelie.md).
- Novelty: not assessed.

## TIM-009 — Self-paced transport-layout design before locked one-shot traversal

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the player authors one complete spatial transport layout without
  time pressure, then starts one deterministic traversal during which layout
  edits remain unavailable until the vehicle set succeeds, fails, stops or is
  reset.
- Includes: drawing a Cosmic Express entrance-to-exit track, starting the train
  and revising the route only after the run finishes or is reset; arranging a
  Railbound rail layout before starting all numbered carriages together.
- Excludes: editing a network while vehicles continue running; a cyclic machine
  repeatedly executing an instruction schedule; one discrete input followed by
  one immediate automatic response.
- Parameters: layout-completion requirement, vehicle count, start control,
  execution speed, pause / stop permission, reset state and success / failure
  boundary.
- Evidence: [Cosmic Express decomposition](../games/a-f/cosmic-express.md) and
  [Railbound decomposition](../games/m-r/railbound.md).
- Novelty: not assessed.

## TIM-010 — Editable tactical draft with forecast before commit

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the player flexibly sequences a bounded tactical turn, invokes
  exact automatic consequence simulation, may restore and revise earlier draft
  steps, then commits one accepted outcome before the next turn begins.
- Includes: Tactical Breach Wizards action / Foresee / rewind / commit timing,
  with hostile movement creating the next turn's circumstances afterward.
- Excludes: hostile attacks committed before planning and executed after it;
  random-access editing across several simulated times; machine design before a
  locked run; ordinary discrete undo without a forecast phase.
- Parameters: commands per draft, forecast depth, rewind horizon, commit
  gesture, post-commit hostile movement and allowance refresh.
- Evidence: [Tactical Breach Wizards decomposition](../games/s-z/tactical-breach-wizards.md).
- Novelty: not assessed.

## TIM-011 — Editable network with repeatable bounded traffic evaluation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the player edits a persistent network without a forced planning
  deadline, then runs a bounded automatic traffic evaluation; after the result
  or a jam, the same retained design can be revised and evaluated again.
- Includes: completing a Freeways network, running its accelerated simulated
  day, then undoing or adding roads and rerunning the evaluation.
- Excludes: editing continuously while an endless score simulation advances;
  a deterministic cyclic production machine locked during its test; one fixed
  route consumed by a single traversal.
- Parameters: whether light traffic appears during construction, evaluation
  horizon, speed control, edit lock during evaluation, reset scope and retained
  best design.
- Evidence: [Freeways decomposition](../games/a-f/freeways.md).
- Novelty: not assessed.

## TIM-012 — Alternating automatic presentation and player reproduction

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: play alternates between an automatic phase that serially presents
  the complete current target with no player choice and a response phase in
  which the system stops adding cues and accepts ordered player inputs; exact
  completion returns control to automatic presentation.
- Includes: Simon presenting a light sequence, waiting for its reproduction,
  then presenting the retained sequence plus one new cue.
- Excludes: simultaneous real-time intervention in an advancing world; an
  editable planning phase followed by a locked run; one ordinary discrete
  input with immediate consequence resolution; a required response deadline.
- Parameters: phase boundary, input gating, cue tempo, transition delay and
  response-time policy.
- Evidence: [Simon decomposition](../games/s-z/simon.md).
- Novelty: not assessed.

## TIM-013 — Completed progression schedules next-day world update

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: satisfying the current progression predicate records completion
  immediately, but its persistent world-state consequence resolves only across
  the end-of-day boundary and is available on the following play day.
- Includes: Stardew Valley marking the Boiler Room complete when its last bundle
  is filled, showing the Junimo minecart repair overnight and enabling minecart
  travel the next day.
- Excludes: an immediate automatic consequence before the next input; a real-
  time deadline; a fixed number of tactical turns; cosmetic day-night change
  with no new capability.
- Parameters: completion instant, scheduled boundary, intervening cutscene,
  skipped-scene behaviour, activation day and persistence after activation.
- Evidence: [Stardew Valley decomposition](../games/s-z/stardew-valley.md).
- Additional support: [Animal Crossing: New Horizons decomposition](../games/a-f/animal-crossing-new-horizons.md),
  for a placed Blathers site becoming occupied only on the following calendar day.
- Novelty: not assessed.

## TIM-014 — Real-time shift gates admission of new cases

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a work clock advances while the player inspects sequential cases;
  reaching the shift cutoff normally prevents another case from entering but
  permits the currently open case, or a required scripted minimum, to finish.
- Includes: Papers, Please running from 6am to 6pm, allowing the current
  entrant to be completed after the clock darkens and extending the day when a
  minimum scripted entrant has not yet been processed.
- Excludes: a terminal attempt deadline; a live world simulation that mutates
  the current case; an external speedrun timer; a fixed action count.
- Parameters: shift duration, clock scale, new-case gate, open-case completion,
  scripted minimum, paid-after-cutoff policy and pauses.
- Evidence: [Papers, Please decomposition](../games/m-r/papers-please.md).
- Novelty: not assessed.

## TIM-015 — Short inactivity terminates buffered code entry without world penalty

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: once a symbolic input sequence has begun, too much real-time
  inactivity clears its unfinished buffer, but leaves the world target and
  player state intact so the complete sequence can be attempted again.
- Includes: pausing too long between Holy Cross directions in TUNIC and then
  restarting the fountain-door code; Sequence Assist removes this timing demand.
- Excludes: a terminal attempt countdown; a world that advances while idle; a
  fixed turn budget; an exact duration claim not established by evidence.
- Parameters: inactivity threshold, reset feedback, assist override, target
  scope, buffer-prefix policy and whether wrong symbols also restart the buffer.
- Evidence: [TUNIC decomposition](../games/s-z/tunic.md).
- Novelty: not assessed.

## TIM-016 — Fixed real-time world cycle terminates in loop reset

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: after the repeating simulation begins, its world continues to
  evolve while player input remains available until an authored fixed-duration
  terminal event ends the current iteration and starts the next one.
- Includes: Outer Wilds' approximately 22-minute post-pairing solar-system cycle
  ending in the supernova and a new campfire awakening.
- Excludes: a timer that merely scores performance; a work-shift cutoff that
  leaves the current case open; a resettable automatic run locked against input.
- Parameters: cycle start, duration, pause policy, terminal event, alternate
  early-death trigger and next-iteration delay.
- Evidence: [Outer Wilds decomposition](../games/m-r/outer-wilds.md).
- Novelty: not assessed.

## TIM-017 — Advance authoritative time while the player is absent

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the shared world continues under server time while one player is
  disconnected, so upkeep, decay, sleepers and adversarial actions may change
  that player's recoverable state before return.
- Includes: Rust offline persistence and raiding within a wipe cycle.
- Excludes: a paused single-player world; active real-time choice while logged
  in; deletion at the scheduled wipe itself.
- Parameters: disconnect interval, server tick, sleeper, upkeep, decay, hostile
  action and reconnect state.
- Evidence: [Rust decomposition](../games/m-r/rust.md).
- Novelty: not assessed.

## TIM-018 — Alternate sequential multi-command polity turns

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: one polity at a time receives an open decision interval in which
  it may issue any legal subset of unit, hero, settlement, economy, research or
  diplomacy commands; End Turn passes authority, and any shared day or round
  settles after all polities act.
- Includes: Rome and its fixed rivals in Civilization VI; sequential kingdoms
  inside a Heroes of Might and Magic III campaign day.
- Excludes: one-action alternating turns; simultaneous hidden orders; a live
  world that advances while the player deliberates.
- Parameters: participant order, turn or day number, command set, optional
  omissions, settlement boundary, refresh and next participant.
- Evidence: [Sid Meier's Civilization VI decomposition](../games/s-z/sid-meiers-civilization-vi.md).
- Novelty: first isolated for `GAME-0166`; earlier turn genes bound one action,
  one phase or simultaneous commitment rather than a whole empire command set.

## TIM-019 — Alternate active turns with nested priority windows

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: players alternate which one owns the active turn, but both may
  act inside that turn whenever the rules grant them priority; consecutive
  passes resolve one stack object or advance the current phase or step.
- Includes: the scoped two-player MTG Arena game with main-phase actions,
  combat declarations and instant-speed responses on either player's turn.
- Excludes: one-action alternating turns; simultaneous hidden orders; one
  player planning before an autonomous hostile phase; unrestricted real time.
- Parameters: active player, turn order, phase, step, priority holder, response
  window, consecutive passes, stack settlement and next turn.
- Evidence: [Magic: The Gathering Arena decomposition](../games/m-r/magic-the-gathering-arena.md).
- Novelty: first isolated for `GAME-0185`; turn ownership and immediate action
  authority are separate clocks joined by repeated response windows.

## TIM-020 — Alternate phased turns with closed Chain windows

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: players alternate active turns through fixed phases, while an
  eligible activation temporarily alternates response authority until a closed
  Chain resolves every link backward and returns control to the current phase.
- Includes: the scoped Master Duel Tutorial duel.
- Excludes: MTG priority and one-object stack settlement; simultaneous hidden
  orders; one planning phase followed by an autonomous hostile phase.
- Parameters: active player, turn, phase, activation, responder, Chain closure,
  reverse resolution and phase continuation.
- Evidence: [Yu-Gi-Oh! Master Duel decomposition](../games/s-z/yu-gi-oh-master-duel.md).
- Novelty: first isolated for `GAME-0206`; short alternating response windows
  suspend one active phase until their complete rule queue settles backward.

## TIM-021 — Autosave-only campaign persistence with no reloadable earlier state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: the game writes the campaign's current state automatically at
  declared transitions, exposes no manual save and no load of an earlier
  state, and resumes the single retained history when the campaign profile is
  reopened, so a committed loss or death cannot be undone by reloading.
- Includes: the Darkest Dungeon campaign profile that autosaves the Old Road
  tutorial and the first Hamlet arrival, documented by the publisher's notes
  and the product premise as resuming the retained state when the profile is
  reopened; the exact save moments are parameters, not part of the boundary.
- Excludes: branchable player-reversible history through manual or automatic
  saves (`TIM-007`); a run that restarts from an initial state on defeat; an
  optional ironman toggle inside a game that otherwise permits reloads; a
  checkpoint restore after failure (`SYS-369`); a claim that a write follows
  every individual input.
- Parameters: save triggers, quit-save behaviour, profile slots, cloud sync
  and any save-deletion failure condition.
- Evidence: [Darkest Dungeon decomposition](../games/a-f/darkest-dungeon.md).
- Novelty: first isolated for `GAME-0281`; the persistence structure is the
  negation of `TIM-007`'s reversible branching, evidenced as documented rules
  rather than an executed reload.

## TIM-022 — Advance through authored calendar segments after mandatory activity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: completing the currently mandatory story activity advances the
  campaign to its next authored calendar date or day period, with no free
  scheduling choice available inside the bounded sequence.
- Includes: Persona 5 Royal's fixed progression from arrival on 9 April through
  the first school days and Palace visits to the first Safe Room on 12 April.
- Excludes: choosing among freely available activities that each consume a time
  slot; a continuous world clock; a recurring next-day simulation update; a
  calendar label with no state transition.
- Parameters: date, day period, mandatory activity, completion predicate,
  intervening scene and next authored segment.
- Evidence: [Persona 5 Royal decomposition](../games/m-r/persona-5-royal.md).
- Novelty: first isolated for `GAME-0291`; the opening calendar advances as an
  authored sequence before the later discretionary scheduling game begins.

## TIM-023 — Start a kitchen countdown on first accepted service

- Lifecycle: `Active`
- Claim status: `Hypothesis`
- Evidence quality: `Limited`
- Confidence: `Low`
- Definition: in a bounded service kitchen, retain an untimed preparation
  interval until the first correctly served dish, then start the fixed main
  kitchen countdown while subsequent orders and inputs proceed in real time.
- Includes: the reported first-sashimi service trigger before Overcooked! 2
  kitchen 1-1's main interval; current original Switch build parity is open.
- Excludes: a clock that begins on level entry; each ticket's separate wait
  allowance; a practice mode with no countdown; New Game+ scoring.
- Parameters: pre-start state, first accepted service, main interval,
  countdown display, pause policy and terminal event.
- Evidence: [Overcooked! 2 decomposition](../games/m-r/overcooked-2.md),
  using the level-specific written guide; no Switch run was performed.
- Novelty: first isolated for `GAME-0300`; the player's first valid service
  commits the kitchen from staging into its finite scored interval.

## TIM-024 — Alternate drafting turns then settle walls together

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: players alternate complete public-offer drafts until factories
  and centre are empty; only then does a shared round phase move completed
  pattern lines, score walls and floors, check the terminal and renew offers.
- Includes: the two-player Azul base game's drafting and wall-tiling cycle.
- Excludes: wall settlement after each individual draft; simultaneous public
  offer selection; a real-time or timed response interval.
- Parameters: player order, offer exhaustion, round phase, wall settlement,
  terminal check and next-round start.
- Evidence: [Azul decomposition](../games/a-f/azul.md), official rules.
- Novelty: first isolated for `GAME-0304`; turn-local staging and delayed
  shared settlement split one round into causally distinct phases.

## TIM-025 — Synchronise a persistent world to the real-world calendar

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: advance a persistent single-player world's date, clock, daylight
  and calendar-dependent state from its configured real-world civil-time source across
  both active play and absence, without requiring player-authored turns.
- Includes: ordinary no-time-travel island time in Animal Crossing: New Horizons;
  the battery-backed Game Boy Color cartridge clock selecting original Pokémon Gold Version's time-of-day encounter eligibility.
- Excludes: authored story dates; a remote server clock independent of the player's local civil time;
  elapsed-play timers; a configurable accelerated day/night cycle; manually
  changing system time to skip progression.
- Parameters: configured host or cartridge clock, time zone, date, time, hemisphere, active/absent
  update, rollover, daylight, season and calendar-dependent systems.
- Evidence: [Animal Crossing: New Horizons decomposition](../games/a-f/animal-crossing-new-horizons.md),
  using Nintendo's product and beginner guidance; [Pokémon Gold Version decomposition](../games/m-r/pokemon-gold-version.md), original manual and pinned Gold clock code.
- Novelty: first isolated for `GAME-0320`; external civil time directly owns
  persistent world progression rather than merely labelling an authored day.

## TIM-026 — Fill concurrent actor readiness before command commitment

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: every eligible combatant advances an actor-local readiness gauge
  under the active battle clock; a full gauge grants that actor one command
  commitment while other gauges and queued effects follow the selected pause
  policy rather than a fixed alternating turn order.
- Includes: Final Fantasy VII's Active Time Battle scheduling, in which ally and
  enemy Time gauges race to readiness and a ready party member accepts one
  Attack, Magic, Item, Defend or Limit command.
- Excludes: strict alternating turns; a visible fixed future queue; action-point
  turns with no independently advancing readiness; live direct-control combat
  without command readiness.
- Parameters: combatants, initial readiness, fill rate, speed statistic, battle
  mode, pause policy, queued effects, ready command and post-action reset.
- Evidence: [Final Fantasy VII decomposition](../games/a-f/final-fantasy-vii.md),
  using the original PlayStation manual's direct ATB description.
- Novelty: first isolated for `GAME-0338`; the corpus previously had strict
  turns, visible queues and live simultaneous input, but no independently
  filling command-readiness clocks for both player and enemy actors.

## TIM-027 — Pause live combat while selecting radial squad commands

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: holding the tactical command radial suspends the ordinary
  real-time combat clock while the player inspects targets and commits
  available squad powers or equipment choices; closing the radial returns
  those commitments to live resolution.
- Includes: Mass Effect 2's power and weapon wheels during the bounded
  Lazarus and Freedom's Progress encounters, including one queued power for
  each eligible squadmate while the power wheel is open.
- Excludes: permanent turn conversion; a pause menu that accepts no tactical
  orders; a cooldown which continues independently of live combat; movement
  or shooting while the radial remains held.
- Parameters: wheel state, paused clock, visible target, squadmate, queued
  power, equipment choice and resume event.
- Evidence: [Mass Effect 2 (Legendary Edition) decomposition](../games/m-r/mass-effect-2-legendary-edition.md),
  using the official Xbox manual and EA's Legendary Edition update account.
- Novelty: first isolated for `GAME-0367`; this is a reversible time boundary
  inside a directly controlled shooter, not an actor-readiness turn or merely
  a slow-motion power.

## TIM-028 — Alternate timed team turns after physical settlement

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: teams receive exclusive command windows in rotation under a
  running turn countdown; after a shot or expiry, physical motion must settle
  before the next team's timed command window begins.
- Includes: two-team non-network Worms Armageddon artillery turns.
- Excludes: chess's one discrete action per alternating turn (`TIM-004`),
  simultaneous input, real-time cross-team movement or an unsettled projectile
  continuing through the opponent's decision window.
- Parameters: side order, turn limit, post-shot retreat, motion settlement,
  auto-handoff and separate round clock.
- Evidence: [Worms Armageddon decomposition](../games/s-z/worms-armageddon.md),
  Team17 manual pp. 3, 8 and 33–35.
- Novelty: first isolated for `GAME-0379`; a timed multi-input worm turn
  completes its ballistic response before control alternates.

## TIM-029 — Advance simulated days after journey choices

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: let the player deliberate without a running deadline in a
  journey menu, then advance one or more simulated days for travel, rest,
  hunt, trade, wait or crossing and settle daily conditions before the next
  choice.
- Includes: A-157's first Independence-to-Kansas interval.
- Excludes: forced real time while the menu is open (`TIM-003`); timeless
  puzzle action (`TIM-002`); real-world calendar synchronisation.
- Parameters: choice, day cost, date, daily updates and next decision point.
- Evidence: [The Oregon Trail decomposition](../games/s-z/the-oregon-trail.md),
  MECC A-157 booklet, Program Preview pp. 9–12 and model pp. 35–36.
- Novelty: first isolated for `GAME-0402`; decisions price days differently
  and each elapsed day exposes the party to shared upkeep.

## TIM-030 — Pause ship combat for orders and resume live resolution

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a reversible player pause stops the ongoing ship-combat simulation while the player inspects state and issues eligible crew, power or targeting orders; unpausing lets shots, movement, repairs, hazards and charge timers resume.
- Includes: the original 2012 FTL real-time-with-pause combat control described by Subset Games.
- Excludes: turn alternation; time continuing during a paused order; a non-interactive system menu; Mass Effect 2's held radial power wheel with squadmate-specific queued powers (`TIM-027`).
- Parameters: pause state, frozen combat clock, eligible orders, committed targets and resume event.
- Evidence: [FTL: Faster Than Light decomposition](../games/a-f/ftl-faster-than-light.md), Subset Games' official feature description.
- Novelty: first isolated for `GAME-0418`; the entire ship command overview accepts several kinds of order while a reversible pause halts a continuously running battle.

## TIM-031 — Run the daily clock outdoors but pause it indoors

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the farm day's authoritative clock advances while the player
  works or travels outdoors, but entering an interior suspends that clock
  during indoor planning and interaction; returning outside resumes the same
  day rather than starting a new one.
- Includes: original PlayStation *Harvest Moon: Back to Nature* farmhouse,
  store and other interior visits within the first-spring farm loop.
- Excludes: pausing every outdoor action; voluntarily sleeping into the next
  day; freezing the whole game permanently; real-world calendar sync.
- Parameters: indoor/outdoor location, current date and hour, clock step,
  entry, exit and sleep boundary.
- Evidence: [Harvest Moon: Back to Nature decomposition](../games/g-l/harvest-moon-back-to-nature.md), original PlayStation manual's Game Screens and farm-building guidance.
- Novelty: first isolated for `GAME-0444`; the location itself changes
  whether ordinary decision time is charged, unlike an optional pause key.

## TIM-059 — Advance to a selected future day period at a rest point

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: At an eligible rest point the player chooses one offered future period, and the clock advances to that window. A next-day choice crosses the recurring day boundary and restores the ordinary period schedule.
- Includes: Rest on a bench at night and choose tomorrow to reach the next daytime flower-shop visit.
- Excludes: Waiting with no time-selection command, rewinding to an arbitrary moment, teleporting without changing time, or returning after a mandatory narrative failure.
- Parameters: Rest point, present period, offered future periods, chosen period, rollover and resumed control.
- Evidence: [A night clue for the next morning](../games/g-l/kulebra-and-the-souls-of-limbo.md),
  KSL-002–KSL-006.
- Novelty: first isolated for `GAME-0942` in
  [Taxonomy Change 678](../../research/taxonomy-changes/TAXONOMY_CHANGE_678.md).

## TIM-060 — Seek a fixed past while retaining movement to time-gated inspection points

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The player seeks within a fixed local past without changing the present avatar’s position or rewriting the event. Reaching an authored time can expose a local anomaly that must be entered with present movement before its evidence can be inspected.
- Includes: Rewind the Green Tower tree event to its marked moment. Then walk into the visible anomaly to examine the residue while the past record holds at that time.
- Excludes: Rewinding the live world, editing past actor commands, a cutscene without present avatar movement, and time selection that by itself registers a spatial clue.
- Parameters: recording interval, cursor direction, eligible moments, present actor position, anomaly volume, evidence interaction and retained investigation state.
- Evidence: [Green Tower first generator reconstruction](../games/m-r/nobody-wants-to-die.md),
  NWD-002–NWD-005.
- Novelty: first isolated as a local boundary for `GAME-0968`.
  See [Taxonomy Change 704](../../research/taxonomy-changes/TAXONOMY_CHANGE_704.md).

## TIM-061 — Expire a temporary scene-object hold if its addressed use is delayed

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: A temporary hold begins when the actor readies a scene object. Its addressed uses remain available only until the hold expires. If the player delays too long, the actor releases the object without committing the selected use.
- Includes: Escape from Monkey Island guides report that holding the hot coal with the feet for too long ends the attempt before it can be kicked at the required target.
- Excludes: A whole-scene deadline, a cooldown after successful use, a countdown that merely changes a score or decay of a constituent inside an assembled tool.
- Parameters: hold start, elapsed interval, handling animation, pending use and expiry-driven release.
- Evidence: [The mast and the first chapter transition](../games/a-f/escape-from-monkey-island.md),
  EMI-005.
- Novelty: first isolated as a local boundary for `GAME-0977`.
  See [Taxonomy Change 713](../../research/taxonomy-changes/TAXONOMY_CHANGE_713.md).
