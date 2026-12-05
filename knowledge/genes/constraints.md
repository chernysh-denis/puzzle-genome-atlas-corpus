# Constraint Genes

## CON-955 — Require a completed aim lock on an eligible port before connecting

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A portable takeover tool can establish a link only after sustained aim acquires a compatible target component at an eligible position. The player can commit the link after the ready state appears.
- Includes: Glitch equips the Control Tether and aims at a Mil Grunt’s rear data port until the green lock. Firing then creates an eligible link.
- Excludes: A generic hostile aim assist, a remote console with an assigned target, shooting an unmarked body part, or the distance bound after a link already exists.
- Parameters: Tool, target component, component eligibility, sightline, aiming interval, acquisition range and explicit commit.
- Evidence: [One Control Tether handoff](../games/m-r/metal-arms-glitch-in-the-system.md), MAS-002–MAS-003.
- Novelty: first isolated for `GAME-0876`. See [Taxonomy Change 615](../../research/taxonomy-changes/TAXONOMY_CHANGE_615.md). No external novelty claim.

## CON-954 — Require a compatible loose prop in forward handling reach

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A ridden machine can take a loose world prop into its handling grip only if the prop is compatible and within front reach of its current grab interaction.
- Includes: Approach the Seagull Beach debris or the large boulder until it is within the Trotmobile’s lift reach.
- Excludes: Colliding with a prop, collecting an inventory token by touch, choosing a distant board position, and assuming a universal mass or distance threshold.
- Parameters: Machine, prop class, current relative position, facing and available grab
- Evidence: [Clear the beach road and confirm departure](../games/s-z/steambot-chronicles.md), STC-003.
- Novelty: first isolated for `GAME-0867`. See [TAXONOMY_CHANGE_606](../../research/taxonomy-changes/TAXONOMY_CHANGE_606.md). No external novelty claim.

## CON-953 — Require the exact ordered credential at an explicit submission

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: An addressed receiver admits the operation only when the submitted symbol sequence exactly matches its fixed credential. Editing or reading a candidate sequence does not by itself submit it.
- Includes: In the first Cargo Hold scene, enter the four displayed digits in order and confirm with the green keypad control before the door opens.
- Excludes: Using an automatically registered learned flag, matching a carried key by object identity, accepting several equivalent layouts and inferring exact wrong-input feedback or scanner ownership requirements.
- Parameters: Receiver, expected sequence, pending buffer, submission control and gate
- Evidence: [Read the cargo credential and cross the threshold](../games/m-r/mouthwashing.md), MOU-002–MOU-005.
- Novelty: first isolated for `GAME-0866`. See [TAXONOMY_CHANGE_605](../../research/taxonomy-changes/TAXONOMY_CHANGE_605.md). No external novelty claim.

## CON-952 — Match the incident endpoint-value sum at each marked vertex

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A marked vertex must equal its target using the values currently assigned to its ends of all incident edges. The other end of each edge contributes its paired value to the neighbour. A final solution satisfies all marked vertices simultaneously.
- Includes: Fern must receive 4 and 2 to make 6 on Lantern Harbor board 2. The orientation that gives Fern 4 also gives Gull 1, leaving a further obligation at Gull and Reed.
- Excludes: Counting incident links or parallel bridge copies, choosing one independent number from each bank with no linked neighbour, and matching a single target while other targets can remain wrong.
- Parameters: Fixed marked vertices, endpoint contribution pair, current orientation, per-vertex target and exact simultaneous equality.
- Evidence: [Lantern Harbor board 2](../games/m-r/number-puzzles-sumbriska.md), SUM-002, SUM-004 and SUM-005.
- Novelty: first isolated for `GAME-0856`. See [TAXONOMY_CHANGE_596](../../research/taxonomy-changes/TAXONOMY_CHANGE_596.md). No external novelty claim.

## CON-951 — Limit each compatible pending action slot to one addressed target

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The shared plan allocates a separate target entry to each compatible action slot. A slot accounts for one pending target. Preparing another concurrent pairing requires another available slot.
- Includes: Cooper’s two firearm slots settle two pairings in the lesson: one addressed target for each firearm.
- Excludes: One shared untyped list of pending targets, the area reached by a single effect and the size of an equipped inventory.
- Parameters: Compatible slot, actor, pending target capacity and concurrent assignment.
- Evidence: [Byers Pass Dual Shot lesson](../games/a-f/desperados-iii.md), D3-004.
- Novelty: first isolated for `GAME-0850`. See [TAXONOMY_CHANGE_590](../../research/taxonomy-changes/TAXONOMY_CHANGE_590.md). No external novelty claim.

## CON-950 — Meet a repeated-loop minimum before a separate receiver starts the encounter

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Repeat passages through the same authored loop can fill sequential qualification marks. The required minimum makes a separate entry receiver eligible before every mark is filled. Enter the receiver with the moving ball to start the local encounter.
- Includes: Two capture arrows qualify the Bellsprout mouth in Red Field. A third arrow can change which encounter is drawn but is unnecessary for entering the mouth.
- Excludes: Completing all distinct lane flags, entering immediately on the qualifying lap and opening a mouth by hitting that same mouth repeatedly.
- Parameters: Revisited loop, prior marks, minimum count, optional extra mark, receiver entry and local encounter.
- Evidence: [Red Field Catch encounter](../games/m-r/pokemon-pinball.md), PP-003.
- Novelty: first isolated for `GAME-0848`. See [TAXONOMY_CHANGE_588](../../research/taxonomy-changes/TAXONOMY_CHANGE_588.md). No external novelty claim.

## CON-949 — Match a carried material class to the addressed fixed intake

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Fixed intakes recognise separate material classes. For a deposit to count, the selected carried item must have a compatible class for the addressed intake.
- Includes: Select a tin for the metal robot, a bottle for the glass robot, or plastic rings for the corresponding plastics robot.
- Excludes: Simultaneously submitting an unsorted load for automatic routing, dropping loose pieces into open jars without a carried selection and requiring a unique named item rather than its material class.
- Parameters: Fixed intake, material class, selected carried item, compatibility and credited deposit.
- Evidence: [Home Cove recycling tutorial](../games/g-l/loddlenaut.md), LD-003 and LD-004.
- Novelty: first isolated for `GAME-0847`. See [TAXONOMY_CHANGE_587](../../research/taxonomy-changes/TAXONOMY_CHANGE_587.md). No external novelty claim.

## CON-948 — Gate an optional in-level teleport by the collected coin threshold

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A local bonus teleport accepts an avatar only when its visible coin balance meets that fixture’s threshold. Insufficient coins leave the destination unavailable while the main route can continue.
- Includes: Beside a twenty-coin bonus warp in Dungeon Dilemma, the observed approach reports fourteen more required, and the player continues along the dungeon floor.
- Excludes: A compulsory exit toll, a separate stage purchase that unlocks a menu destination and assuming how much currency is debited without a witnessed successful transfer.
- Parameters: Coin balance, required threshold, approached fixture, shortfall, optional destination and main route.
- Evidence: [Dungeon Dilemma on Hard](../games/g-l/jazz-jackrabbit-2.md), JJ-006.
- Novelty: first isolated for `GAME-0846`. See [TAXONOMY_CHANGE_586](../../research/taxonomy-changes/TAXONOMY_CHANGE_586.md). No external novelty claim.

## CON-947 — Require a downward stomp to break a marked floor cap

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A marked cap remains solid under ordinary support contact. It opens its underlying lane when struck with the qualifying downward stomp, as specified by the block’s destruction class.
- Includes: The exclamation-mark blocks over the narrow spring shafts break under a stomp, opening access to the springs below.
- Excludes: Cracking a block by accumulated shot damage, destroying it at running speed and a fall-through platform that requires no destructive contact.
- Parameters: Block class and glyph, downward attack state, collision and resulting access.
- Evidence: [Dungeon Dilemma on Hard](../games/g-l/jazz-jackrabbit-2.md), JJ-003 and JJ-005.
- Novelty: first isolated for `GAME-0846`. See [TAXONOMY_CHANGE_586](../../research/taxonomy-changes/TAXONOMY_CHANGE_586.md). No external novelty claim.

## CON-946 — Use the posted conjunction of visible traits to qualify a visitor

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Count a visitor as suited to the advertised session when their observed bodily traits and expression satisfy its posted requirements together. This qualification is distinct from whether the player can physically extend an invitation.
- Includes: For the opening session, match the posted frowning one-eyed face. The crossed-out examples reject extra eyes and a smile.
- Excludes: A document validity conjunction, one admirable trait compensating for a disqualifying trait and a hard door lock that makes an incorrect invitation impossible.
- Parameters: Active session, visible trait set, posted accepted and rejected classes, qualifier and invitation.
- Evidence: [Cyclops Anger Management opening session](../games/m-r/mars-after-midnight.md), MA-002 and MA-003.
- Novelty: first isolated for `GAME-0845`. See [TAXONOMY_CHANGE_585](../../research/taxonomy-changes/TAXONOMY_CHANGE_585.md). No external novelty claim.

## CON-945 — Bound shot power transfer by the current lie’s displayed band

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The current playable lie establishes a bounded range for how much of the selected full-shot power can reach the ball. An otherwise legal swing can be weakened even when the chosen power on the gauge is unchanged.
- Includes: The observed sand lie shows 80–100% and the rough shows 75–100%, while the initial tee shows 99–100%.
- Excludes: A prohibition on attempting the shot, a universal reduction for every surface, a fixed penalty stroke, and changing the club’s nominal distance.
- Parameters: Current lie, displayed lower and upper transfer, selected force and resolved transfer.
- Evidence: [Aloha Beach Resort Hole 1](../games/g-l/hot-shots-golf-3.md), HG-003 and HG-004.
- Novelty: first isolated for `GAME-0844`. See [TAXONOMY_CHANGE_584](../../research/taxonomy-changes/TAXONOMY_CHANGE_584.md). No external novelty claim.

## CON-944 — Intact enemy armour rejects core extraction from its bearer

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A nearby living enemy that carries intact protective armour cannot be extracted from even with the ability ready. Removing that armour permits the ordinary range and readiness evaluation again.
- Includes: Obtain a core from a less protected opponent and use its charged punch to remove the green armour from another.
- Excludes: A spatial range gate alone, a hostile stagger timer, and armour that only reduces damage without blocking extraction.
- Parameters: Armour type, intact state, extraction refusal, armour break and remaining eligibility.
- Evidence: [Mission 0 core and armour lessons](../games/m-r/metal-eden.md), ME-007.
- Novelty: first isolated for `GAME-0843`. See [TAXONOMY_CHANGE_583](../../research/taxonomy-changes/TAXONOMY_CHANGE_583.md). No external novelty claim.

## CON-943 — Only the companion can collect airborne pigment for the restoration supply

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The pigment drop can enter the ingredient stock only through contact with the companion collector. The primary body’s ability to release pigment or pick up other rewards does not grant that collection role.
- Includes: The Wizball shoots a sphere and collects green upgrade pearls. Catelite must touch the fallen pigment while it is available.
- Excludes: Any actor collecting the same drop, automatic reward on a hit and one character’s ownership of all pickups.
- Parameters: Drop type, eligible collector, primary body, contact and credited stock.
- Evidence: [Solo Level 1 through the first red shade](../games/s-z/wizball.md), WB-003 and WB-006.
- Novelty: first isolated for `GAME-0842`. See [TAXONOMY_CHANGE_582](../../research/taxonomy-changes/TAXONOMY_CHANGE_582.md). No external novelty claim.

## CON-942 — Gate the presence of a follow-up reply on a separate attribute threshold

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: An optional reply appears when a current attribute reaches its own authored threshold. A previously displayed or successful passive check can have a different threshold and does not itself grant the reply.
- Includes: The Dexterity response about propaganda is available at 17. A Dexterity 16 character can pass the previous difficulty 16 check and receive a different optional response.
- Excludes: A visible check that can always be attempted, a single shared prerequisite across all choices and a condition that permanently blocks leaving the scene.
- Parameters: Optional reply, qualifying score, previous check threshold, alternative options and repeat offer state.
- Evidence: [Day 1 Lichhouse awakening](../games/a-f/esoteric-ebb.md), EE-005 and EE-006.
- Novelty: first isolated for `GAME-0841`. See [TAXONOMY_CHANGE_581](../../research/taxonomy-changes/TAXONOMY_CHANGE_581.md). No external novelty claim.

## CON-941 — Spend worn protection to prevent one otherwise lethal hit

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A worn protective item is available for one otherwise lethal event. Resolving that event removes the item while the current controllable actor remains active.
- Includes: The acquired safety helmet cancels a knockout and is no longer worn after the impact.
- Excludes: Recharging armour, permanent damage reduction, the spare life consumed when the body is removed, and indefinite invulnerability.
- Parameters: Worn item, eligible lethal event, single-use capacity, item loss and continued control.
- Evidence: [Stage 1 street and supervisor](../games/g-l/hammerin-harry.md), HH-005.
- Novelty: first isolated for `GAME-0840`. See [TAXONOMY_CHANGE_580](../../research/taxonomy-changes/TAXONOMY_CHANGE_580.md). No external novelty claim.

## CON-940 — Coordinate the same solution variant on separate copies

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Before jointly solving a puzzle, each participant selects the same named solution variant in a separate copy. The selected variant determines which authored solution data is relevant.
- Includes: Both eras choose Butterfly before entering Chapter 1.
- Excludes: One host unilaterally selecting a networked level, a cosmetic toggle and claiming an observed error on mismatch.
- Parameters: Variant names, independent selection, equality and affected clue contents.
- Evidence: [Chapter 1 Butterfly opening](../games/s-z/the-past-within.md), TPW-001.
- Novelty: first isolated for `GAME-0839`. See [TAXONOMY_CHANGE_579](../../research/taxonomy-changes/TAXONOMY_CHANGE_579.md). No external novelty claim.

## CON-939 — Limit sortie pickups and flagship storage through separate holds

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Acquired minerals fill the deployed lander’s local hold up to its capacity. Further pickup needs local space, while unloading the accepted load is separately constrained by the flagship’s installed hold capacity.
- Includes: A full lander must return and unload before taking more minerals. Adding storage bays changes the flagship limit rather than the local load that can be carried at once.
- Excludes: One shared inventory across both craft, a typed equipment socket, no persistent destination hold and a claim that the two capacities are numerically equal.
- Parameters: Temporary load, local capacity, current flagship stock, installed cargo bays and transfer.
- Evidence: [First Mercury lander sortie](../games/s-z/star-control-ii.md), SC2-004 and SC2-006.
- Novelty: first isolated for `GAME-0838`. See [TAXONOMY_CHANGE_578](../../research/taxonomy-changes/TAXONOMY_CHANGE_578.md). No external novelty claim.

## CON-938 — Require possession of the same die before another combat throw

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: One reusable combat die is either carried and eligible for a throw or deployed in the arena and unavailable. Recovery restores possession of that same object before a later eligible throw.
- Includes: Move to the marked Fortune on the floor and recover it before throwing again during the same fight.
- Excludes: A conjured fresh projectile, waiting for a cooldown on an inexhaustible ability, a manual reroll of a face still in inventory and a general claim that no alternative recall exists.
- Parameters: One die, held state, deployed point, recovery rule and throw eligibility.
- Evidence: [First hostile room in The Eternal Die](../games/g-l/lost-in-random-the-eternal-die.md), LED-003 and LED-004.
- Novelty: first isolated for `GAME-0837`. See [TAXONOMY_CHANGE_577](../../research/taxonomy-changes/TAXONOMY_CHANGE_577.md). No external novelty claim.

## CON-937 — Gate the single helper opener by arrival direction and timing

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Only one available helper type may resolve an opening strike. It must match an eligible arrival direction relative to the party and be launched during encounter onset, before ordinary planning.
- Includes: A prepared Succubus is eligible for an arrival from the left, while another type requires its own corresponding direction.
- Excludes: A permanent weakness based on an opponent’s final facing, a successful launch after the opening or sequentially resolving multiple support types for one arrival.
- Parameters: Arrival sectors, prepared type, matching requirement, live window and one-launch limit.
- Evidence: [Muran and the Desire Mine encounter](../games/s-z/shining-the-holy-ark.md), SHA-003.
- Novelty: first isolated for `GAME-0836`. See [TAXONOMY_CHANGE_576](../../research/taxonomy-changes/TAXONOMY_CHANGE_576.md). No external novelty claim.

## CON-936 — Break a direct-kick-resistant aura with a launched body

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A foe under the declared aura resists ordinary attacks and cannot be displaced by a direct kick. Impact from an eligible separately launched object or unprotected foe can remove the aura and leave the guarded foe available for normal follow-up.
- Includes: The rock sent over the spike pit in the Zagros prologue breaks the first guard’s blue aura before the Prince crosses.
- Excludes: Physical armour on a specified body part, a damage threshold on a normal health bar, a shield that expires only by waiting and a weapon swing directly removing the demonstrated aura.
- Parameters: Protection state, incoming attack type, eligible launched body, collision and exposed target.
- Evidence: [Zagros Village aura lesson and exit](../games/s-z/the-rogue-prince-of-persia.md), RPP-002, RPP-003 and RPP-004.
- Novelty: first isolated for `GAME-0829`. See [TAXONOMY_CHANGE_569](../../research/taxonomy-changes/TAXONOMY_CHANGE_569.md). No external novelty claim.

## CON-935 — Limit feeding from a fixed starting supply of individual portions

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The starting feed store contains a fixed number of separate portions. Taking one removes it from the store and repeated taking can exhaust this initial supply. Continued feeding then requires obtaining food elsewhere.
- Includes: The eleven start-of-habitat food pellets in Seaman’s storage matrix before the alternate food source.
- Excludes: An automatically refilling feeder, a carried stat meter, an unlimited dispenser and the later acquisition or transfer of more food.
- Parameters: Feed type, starting quantity, active storage, current remaining portions and other supply routes.
- Evidence: [Storage matrix pellet transfer](../games/s-z/seaman.md), SEAM-003 and SEAM-004.
- Novelty: first isolated for `GAME-0828`. See [TAXONOMY_CHANGE_568](../../research/taxonomy-changes/TAXONOMY_CHANGE_568.md). No external novelty claim.

## CON-934 — Require a recursive key to match the physical scale of its lock

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: A lock accepts the designated portable key only when the key’s effective physical scale fits the addressed lock. Another scale of the same key can be visible and graspable yet fail the size requirement.
- Includes: Retrieve the larger version of the crab’s key from the enlarged shell before applying it to the ordinary cabin door.
- Excludes: Finding any key of an abstract class, a purely numeric ownership flag, restrictions on whether a hand can lift the key, and scaling the actor to fit through a doorway.
- Parameters: Key identity, occupied world scale, lock scale, handled key representation and acceptance outcome.
- Evidence: [Chapter I shell and cabin lock](../games/a-f/a-fishermans-tale.md), AF-004, AF-005, W1 and S2.
- Novelty: first isolated for `GAME-0827`. See [TAXONOMY_CHANGE_567](../../research/taxonomy-changes/TAXONOMY_CHANGE_567.md). No external novelty claim.

## CON-933 — Connect each of two assigned colour classes through shared cell edges

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: In a complete two-colour cell assignment, each colour induces one connected region under shared-edge adjacency. Both tests apply to the same assignment.
- Includes: The final First Echoes Logic Grid accepts a fully coloured board when every dark cell can reach every other dark cell and every light cell can reach every other light cell by side steps within its own colour.
- Excludes: Diagonal contact, connecting specified endpoints only, choosing explicit links between fixed vertices, and connecting one colour while leaving the other unconstrained.
- Parameters: Field topology, two values, assigned cell set, given cells and side adjacency.
- Evidence: [First Echoes Logic Grid](../games/g-l/islands-of-insight.md), II-002, II-003 and II-005.
- Novelty: first isolated for `GAME-0825`. See [TAXONOMY_CHANGE_565](../../research/taxonomy-changes/TAXONOMY_CHANGE_565.md). No external novelty claim.

## CON-932 — Qualify a living hybrid by the local seed pattern

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The current hybrid recipe requires eligible basic plants at the specified relative world positions. Plant identities and relative placement determine which hybrid class can form.
- Includes: In Wanderstop three blue positions in a straight line qualify the small hybrid. One central blue position with three blue positions in the shown triangle qualifies the large hybrid.
- Excludes: A slot-based crafting grid, water availability after the egg exists, an unordered material total, or a fixed crop placed from a single seed.
- Parameters: Plant class, seed identity, relative offsets and output class.
- Evidence: [First tea lesson](../games/s-z/wanderstop.md), WS-003.
- Novelty: first isolated for `GAME-0822`. See [TAXONOMY_CHANGE_562](../../research/taxonomy-changes/TAXONOMY_CHANGE_562.md). No external novelty claim.

## CON-931 — Require learned rune components in the recognized recipe order

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The directional casting scheme admits a spell recipe only from its recognized component runes in the required order, after those component identities have been learned. Holding their physical items or displaying a reference does not itself admit the spell.
- Includes: In Arx Fatalis on Xbox, learn the two runes and submit the recognized Aam component followed by the recognized Yok component to ready Ignite.
- Excludes: Entering a physical seal’s single key string, having the stones without using them, pressing an ordinary action button, or displaying a recipe without supplying the ordered recognized input.
- Parameters: Learned rune alphabet, component identities, recognized input, relative order and eligibility.
- Evidence: [Directional Ignite lesson](../games/a-f/arx-fatalis.md), AF-002–AF-005.
- Novelty: first isolated for `GAME-0821`. See [TAXONOMY_CHANGE_561](../../research/taxonomy-changes/TAXONOMY_CHANGE_561.md). No external novelty claim.

## CON-930 — Allow one ordinary activation from each settled hero face

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: In the use phase the hero’s own settled nonblank die face supplies one ordinary direct activation. A spent face is unavailable for further ordinary use unless eligible undo, an explicit reuse rule or a new roll restores it.
- Includes: After the Fighter attacks the Rat in Slice & Dice, the Fighter’s used sword side is dim; an unused Healer face can still be played.
- Excludes: Spending mana on a separate spell, one use per independent item for any compatible die, treating blanks as attacks, or assuming special reuse and roll-triggered effects cannot exist.
- Parameters: Hero, settled face, blank predicate, spent state and restoring transition.
- Evidence: [Full Classic Normal battle](../games/s-z/slice-and-dice.md), SD-005, SD-008.
- Novelty: first isolated for `GAME-0820`. See [TAXONOMY_CHANGE_560](../../research/taxonomy-changes/TAXONOMY_CHANGE_560.md). No external novelty claim.

## CON-929 — Require stationary vehicles for voluntary exit and entry

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The controlled driver can voluntarily leave the occupied road vehicle only when it has stopped. A separate eligible vehicle can be entered from the world only when that vehicle is stationary. Reach and other eligibility conditions can still apply.
- Includes: Stop Tanner’s pickup, exit it, approach the stationary marked car and board it in Driver 2.
- Excludes: An allowed moving dismount, an instant remote transfer, or a stop required only for mission settlement.
- Parameters: Occupied vehicle, target vehicle, stopped predicates, eligible entry and local approach.
- Evidence: [Beat the Train](../games/a-f/driver-2.md), D2-003.
- Novelty: first isolated for `GAME-0819`. See [TAXONOMY_CHANGE_559](../../research/taxonomy-changes/TAXONOMY_CHANGE_559.md). No external novelty claim.

## CON-928 — Suspend thrust boost and special armament at one engine overheat threshold

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: Optional weapon launches and special flight manoeuvres add to shared engine heat. At overheat that state suspends speed boost, the special manoeuvre and optional armament together until cooling restores eligibility.
- Includes: SkyGunner’s common temperature restraint on boost, Branché’s Active Turn and Fireworks missiles while basic machine guns remain a separate action.
- Excludes: An empty reserve, boost-only heat, a cooled single weapon barrel, or independent cooldown timers for the gated actions.
- Parameters: Engine temperature, heat-producing action, threshold, disallowed action set and cooling.
- Evidence: [First fighter interception](../games/s-z/skygunner.md), SG-004, SG-005.
- Novelty: first isolated for `GAME-0817`. See [TAXONOMY_CHANGE_557](../../research/taxonomy-changes/TAXONOMY_CHANGE_557.md). No external novelty claim.

## CON-927 — Pay escalating per-actor costs from one shared turn pool

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Ordinary planned moves draw from one finite team pool. The price is the current actor’s next ordinal command in that turn. The first command costs one, the second two and the third three. A command is unavailable when the shared remainder cannot meet its own price.
- Includes: Faye schedules three commands at one, two and three points. Namako’s first costs one point from the same pool, leaving one point that cannot fund either student’s next ordinary command.
- Excludes: Separate AP accounts for each actor. A fixed price for every unit move. Stage-wide failure for spending the final point. Later special and sidestep exceptions.
- Parameters: Turn, shared remainder, acting student, previously drafted commands and next quoted cost.
- Evidence: [First harbour planning turn](../games/a-f/demonschool.md), DS-003, DS-008.
- Novelty: first isolated for `GAME-0816`. See [TAXONOMY_CHANGE_556](../../research/taxonomy-changes/TAXONOMY_CHANGE_556.md). No external novelty claim.

## CON-926 — Keep a floor-travelling attack below a floating target’s reach

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: An attack that follows the floor can strike a grounded target but cannot damage a floating target above that path. Timed continuation does not change the attack’s vertical reach.
- Includes: Use the Green Shell against the grounded Goomba and Jump against Boo.
- Excludes: A restriction on highlighting an enemy, a positional damage multiplier for compatible targets, or a specific defence value.
- Parameters: Attack path, enemy height and damaging contact.
- Evidence: [Castle piggyback lesson](../games/m-r/mario-and-luigi-partners-in-time.md), PT-006.
- Novelty: first isolated for `GAME-0811`. See [TAXONOMY_CHANGE_551](../../research/taxonomy-changes/TAXONOMY_CHANGE_551.md). No external novelty claim.

## CON-925 — Require a live alert, radio charge and an empty nearby-unit readout

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The search cancellation is available only during an eligible alert, with charge and no nearby unit detected by the radio.
- Includes: Use the charged radio while the search is active and its nearby-unit readout is clear.
- Excludes: A timer-only reset, a battery check without encounter conditions, or a scheduled call outside an alert.
- Parameters: Current alert, charge and nearby-unit count.
- Evidence: [Periwinkle first rescue](../games/s-z/skin-deep.md), SD-004.
- Novelty: first isolated for `GAME-0810`. See [TAXONOMY_CHANGE_550](../../research/taxonomy-changes/TAXONOMY_CHANGE_550.md). No external novelty claim.

## CON-924 — Require every slot to be filled before explicit program commitment

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: An actor has a fixed number of command positions for this turn. All of them must hold commands before a separate confirm control can enter execution. Reaching capacity alone does not begin execution.
- Includes: Fill all five positions in Ronin’s row and then confirm at OK.
- Excludes: A maximum that permits execution with an incomplete row, a spend-as-you-go action-point phase and automatic release when the last command is inserted.
- Parameters: Actor slot capacity, fill guard, confirmation input and execution phase.
- Evidence: [Dawn Giant decomposition](../games/a-f/faselei.md), FS-002.
- Novelty: first isolated for `GAME-0809`. See [TAXONOMY_CHANGE_549](../../research/taxonomy-changes/TAXONOMY_CHANGE_549.md). No external novelty claim.

## CON-923 — Reach an obstructed gate’s operable face by a separate route

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: An initially closed gate only offers its working handle on the far face. The handler can bypass the barrier by a separate route and operate it there to release the ground passage.
- Includes: Climb over the pile beside the City enclosure and push the blue handle from the inner side.
- Excludes: A two-sided gate, a remote switch, and bypassing a gate permanently without opening the passage.
- Parameters: Blocked near face, traversal bypass, far-face handle and released passage.
- Evidence: [City passage decomposition](../games/g-l/herdling.md), HD-004.
- Novelty: first isolated for `GAME-0808`. See [TAXONOMY_CHANGE_548](../../research/taxonomy-changes/TAXONOMY_CHANGE_548.md). No external novelty claim.

## CON-922 — Renew a learned release after one compatible barrier uses it

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: One available instance of a learned song or equivalent authorization is spent on one compatible barrier release. The durable teaching source can supply another instance for a later barrier.
- Includes: After removing the first barrier in Two Tides, return to the same key glyph to obtain the song for the second barrier.
- Excludes: Permanently reusable credentials, consuming the physical source itself and automatically unlocking a whole set with one response.
- Parameters: Teaching source, available use, compatible barrier and renewal requirement.
- Evidence: [Two Tides decomposition](../games/a-f/ecco-the-tides-of-time.md), ETT-004–ETT-005.
- Novelty: first isolated for `GAME-0807`. See [TAXONOMY_CHANGE_547](../../research/taxonomy-changes/TAXONOMY_CHANGE_547.md). No external novelty claim.

## CON-921 — Any single allied combatant’s defeat fails the encounter

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The bounded encounter fails when any one of its allied combatants dies, even with other allied combatants and the defended resource still present.
- Includes: The first academy defence wave lists any ally death as a loss independently of generator destruction.
- Excludes: Losing only after a squad wipe or death of a designated escort, and optional casualty-free bonuses.
- Parameters: Set of allied combatants and encounter failure event.
- Evidence: [The Hundred Line decomposition](../games/s-z/the-hundred-line-last-defense-academy.md), HL-002.
- Novelty: first isolated for `GAME-0806`. See [TAXONOMY_CHANGE_546](../../research/taxonomy-changes/TAXONOMY_CHANGE_546.md). No external novelty claim.

## CON-920 — Fatigue limits an actor’s subsequent movement within the same turn

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: Using a regular skill reduces that actor’s available movement for the remainder of the allied turn. Further legal skills remain available when their costs can be paid.
- Includes: One tile of movement after an ordinary academy defence skill. The restriction clears on the next allied turn.
- Excludes: Ending all command access, charging a separate per-actor action allowance, and permanent movement reduction.
- Parameters: Triggering skill, remaining range and reset phase.
- Evidence: [The Hundred Line decomposition](../games/s-z/the-hundred-line-last-defense-academy.md), HL-005.
- Novelty: first isolated for `GAME-0806`. See [TAXONOMY_CHANGE_546](../../research/taxonomy-changes/TAXONOMY_CHANGE_546.md). No external novelty claim.

## CON-919 — Spend one shared renewable allowance on allied commands

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Eligible ordinary commands debit the same current-turn reserve across allied actors. Any legal actor can spend what remains, including an actor that has already used a command. The allowance refreshes on returning to the allied phase.
- Includes: Three shared AP at the start of the academy turn. Exhaustion blocks ordinary spending while ending the current turn remains possible.
- Excludes: Independent per-unit activations, an extra action earned by the acting unit alone, and conserved spending pools with no ordinary turn renewal.
- Parameters: Shared reserve, costs, refresh phase and command eligibility.
- Evidence: [The Hundred Line decomposition](../games/s-z/the-hundred-line-last-defense-academy.md), HL-002–HL-006.
- Novelty: first isolated for `GAME-0806`. See [TAXONOMY_CHANGE_546](../../research/taxonomy-changes/TAXONOMY_CHANGE_546.md). No external novelty claim.

## CON-918 — Keep character entry exclusive to one unresolved target

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: While a selected target has only a partial accepted character prefix, character input belongs to that entry alone. A different target can receive an entry after the selected entry finishes or the cancellation command clears it.
- Includes: In The Typing of the Dead, a partially entered 3D retains focus until D is accepted or targeting is cancelled.
- Excludes: Concurrent per-target progress from one input stream, free retargeting with a retained prefix and a particular tie-break for labels with equal first characters.
- Parameters: Actor, current target, accepted prefix, completion and cancellation.
- Evidence: [The Typing of the Dead decomposition](../games/s-z/the-typing-of-the-dead.md), TTD-003.
- Novelty: first isolated for `GAME-0805`. See [TAXONOMY_CHANGE_545](../../research/taxonomy-changes/TAXONOMY_CHANGE_545.md). No external novelty claim.

## CON-917 — Fund forward boost, jump and side dash from one reserve

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Forward boost, a commanded vehicle jump and a commanded side dash all debit one finite driving reserve. Spending it on one action can reduce availability for the others until it is replenished.
- Includes: In Hot Wheels Unleashed 2: Turbocharged, spending Boost Charge for a side dash leaves less for acceleration or a later deliberate jump.
- Excludes: Fuel for throttle alone, three separate action meters, an ordinary airborne launch from a track ramp and an assumption that costs are identical.
- Parameters: Shared cap, current charge, eligible spend, ability consumed and replenishment.
- Evidence: [Hot Wheels Unleashed 2: Turbocharged decomposition](../games/g-l/hot-wheels-unleashed-2-turbocharged.md), HW2-003–HW2-004.
- Novelty: first isolated for `GAME-0804`. See [TAXONOMY_CHANGE_544](../../research/taxonomy-changes/TAXONOMY_CHANGE_544.md). No external novelty claim.

## CON-916 — Require a first retained companion-count threshold to enable a command

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The initial availability of a contextual companion command is gated by reaching a declared retained roster count. Below that threshold the player has no enabled instance of this command. The count describes unlocked eligibility rather than the number of visible participants in one use.
- Includes: In Kena: Bridge of Spirits the first five retained Rot enable one Rot Action for the local environment.
- Excludes: Temporary helpers gathering only for one rescue, a maximum squad size, a cost debited for each use, a specific named recruit by itself and repeated capacity growth at later thresholds.
- Parameters: companion roster, first count threshold, credited recruit and enabled command.
- Evidence: [Kena: Bridge of Spirits decomposition](../games/g-l/kena-bridge-of-spirits.md), KEN-002. Release-window PS4 footage and the source boundaries in the claim ledger apply.
- Novelty: first isolated for `GAME-0790`. See [Taxonomy Change 531](../../research/taxonomy-changes/TAXONOMY_CHANGE_531.md). No external novelty claim.

## CON-915 — Block a live encounter threshold with a shutter until its visible release

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A physical shutter bounds an ongoing local encounter. Crossing that threshold requires the shutter to release into a traversable state. The release condition is distinct from a mere on-screen suggestion to advance and does not require inferring the precise internal release trigger.
- Includes: The first Seattle hangar entrance is closed during exterior combat, and it becomes passable after the shutter breaks apart.
- Excludes: A fence that stays impassable, an invisible camera limit with no physical passage state, automatic movement to a new level, and claims that the shutter necessarily checks every visible enemy.
- Parameters: local threshold, closed barrier, release, remaining fragments and accessible floor.
- Evidence: [Ninja Baseball Bat Man decomposition](../games/m-r/ninja-baseball-bat-man.md), NBB-004–NBB-006. See source-specific limitations in the claim ledger.
- Novelty: first isolated for `GAME-0789`. See [Taxonomy Change 530](../../research/taxonomy-changes/TAXONOMY_CHANGE_530.md). No external novelty claim.

## CON-914 — Spend the buyer’s unreplenished patience until sale or departure

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: One buyer supplies a finite patience budget for the currently offered item. Charged card plays and turn endings consume from that budget across turns. If patience is exhausted before the deal settles, the buyer may leave without purchasing.
- Includes: Potionomics charges card and End Turn patience costs during a negotiation, and the tutorial shows a customer leaving without credit when patience expires.
- Excludes: A player hand-size cap, a renewable per-turn energy budget, Sylvia’s Stress, the shared day-slot clock and a required minimum price.
- Parameters: buyer, patience budget, card and turn charges, exhausted state, settlement and departure.
- Evidence: [Potionomics: Masterwork Edition decomposition](../games/m-r/potionomics-masterwork-edition.md), POM-006. Publisher demonstration, attributed Xbox play and Switch Masterwork frames as specified.
- Novelty: first isolated for `GAME-0788`. See [Taxonomy Change 529](../../research/taxonomy-changes/TAXONOMY_CHANGE_529.md). No external novelty claim.

## CON-913 — Require the current installed rig height to fit beneath a fixed span

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A locally operated vehicle can transit a fixed overhead passage without impact only when its collision-relevant fitted rig lies within the current vertical clearance. The height of the hull alone is insufficient to establish safe passage.
- Includes: FAR: Changing Tides lowers the mast and sail before the first low steel bridge, then raises them beyond it.
- Excludes: A keyed or commanded opening, a tested clearance for the hull alone, mandatory loss of the whole vehicle on any contact, or a rotating free span requiring lateral gap tests.
- Parameters: fitted rig, variable vertical profile, fixed span, approach, safe crossing and impact boundary.
- Evidence: [FAR: Changing Tides decomposition](../games/a-f/far-changing-tides.md), FCT-004 and FCT-006, the bridge route and independent low-profile traces.
- Novelty: first isolated for `GAME-0780`. See [Taxonomy Change 522](../../research/taxonomy-changes/TAXONOMY_CHANGE_522.md). No external novelty claim.

## CON-912 — Require the shared simulation reserve to cover a priced terrain intervention

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A world intervention that clears a local surface obstruction is available only when the current bounded simulation reserve covers the declared price. An accepted intervention debits that reserve independently of the separate development order.
- Includes: Fillmore Lightning needs ten SP. Its accepted cast spends ten while the road direction is set separately.
- Excludes: Personal weapon ammunition, a free direction command, assuming every intervention costs the same, and any fixed reserve restoration formula inferred from one recording.
- Parameters: intervention type, current reserve, capacity, required amount, debit and accepted invocation.
- Evidence: [ActRaiser decomposition](../games/a-f/actraiser.md), AR-004, printed SP price and observed exact debits in both Fillmore captures.
- Novelty: first isolated for `GAME-0779`. See [TAXONOMY_CHANGE_521](../../research/taxonomy-changes/TAXONOMY_CHANGE_521.md). No external novelty claim.

## CON-911 — Require an object to be within reach for examination and draft application

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A selectable world object must be within the controlled actor’s interaction reach before the player can examine it or apply the instrument’s phrase to it. An icon can identify the object before reach is satisfied.
- Includes: Approach the egg until its name appears under its icon, then examine it and apply the draft while it is addressed.
- Excludes: Hovering alone, global playback without a world target, an inventory-only combination and requiring the avatar to enter a timed safe window.
- Parameters: Scene object, controlled actor, interaction reach, icon, arrived name display and addressed command.
- Evidence: [Loom decomposition](../games/g-l/loom.md), LOOM-003. The manual describes the proximity requirement and the capture distinguishes bare icon from labelled target.
- Novelty: first isolated for `GAME-0773`. See [TAXONOMY_CHANGE_515](../../research/taxonomy-changes/TAXONOMY_CHANGE_515.md). No external novelty claim.

## CON-910 — End a single-stock run on combat defeat or a filled board

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The selected single-stock rule requires both a living controlled actor and sufficient playfield capacity. Combat defeat or a filled field ends the run and returns to the hub.
- Includes: In the Single Stock adventure, either losing the knight in combat or letting the field fill ends the attempt.
- Excludes: An infinite respawn rule, a reserve-life debit with another attempt, a full board that merely blocks one action and a score condition.
- Parameters: Stock mode, controlled actor, combat defeat predicate, filled-field predicate and return destination.
- Evidence: [Shovel Knight Pocket Dungeon decomposition](../games/s-z/shovel-knight-pocket-dungeon.md), SKPD-009. The published manual and selected Stock Mode panel state both independent loss conditions.
- Novelty: first isolated for `GAME-0772`. See [TAXONOMY_CHANGE_514](../../research/taxonomy-changes/TAXONOMY_CHANGE_514.md). No external novelty claim.

## CON-909 — Require sufficient energy of each priced component type

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Adding a design component is legal only when the remaining balance covers its declared cost separately for every required resource type. Spending one type can prevent a later component choice without substituting a surplus of a different type.
- Includes: The Sphere, Arcane and Symbol screens display coloured costs. An unavailable element keeps a candidate disabled even if another element still has stock.
- Excludes: An aggregate untyped budget, an aesthetic quality check, a fixed list of inventory ingredients and an extra cost for duplicating an image from an already selected set.
- Parameters: Typed balance, component price, staged expenditure, affordability and disabled choice.
- Evidence: [The Cosmic Wheel Sisterhood decomposition](../games/s-z/the-cosmic-wheel-sisterhood.md), CWS-002. The currency display and insufficient-energy state identify the component-level eligibility boundary.
- Novelty: first isolated for `GAME-0766`. See [TAXONOMY_CHANGE_508](../../research/taxonomy-changes/TAXONOMY_CHANGE_508.md). No external novelty claim.

## CON-908 — Accept remote rift transfer only while the addressed destination is locally accessible

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A destination rift must be an eligible authored marker and currently accessible from the player’s position and facing. Carrier motion and intermittent occlusion can open or close the transfer opportunity while the destination persists.
- Includes: At the cranes in Megalopolis, take the first gold rift when the moving cargo approaches. From the next container, wait for the vertical obstruction to uncover the exit marker.
- Excludes: Approaching an always-active portal through contact, a choice gated only by inventory, and an arbitrary generalisation to all scenery or a numerical line-of-sight threshold.
- Parameters: Destination marker, avatar position, orientation, distance relation and intervening obstruction
- Evidence: [Ratchet & Clank: Rift Apart decomposition](../games/m-r/ratchet-and-clank-rift-apart.md), RA-002, RA-004 and RA-005. The official release documentation and the attributed opening captures delimit this rule.
- Novelty: first isolated for `GAME-0739`. See [TAXONOMY_CHANGE_485](../../research/taxonomy-changes/TAXONOMY_CHANGE_485.md). No external novelty claim.

## CON-907 — Restrict ordinary leap landings to reachable marked support

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: An ordinary aimed leap requires a reachable accepted point on the marked support set. Unmarked solid faces and empty space do not provide equivalent attachment points under the same movement rule.
- Includes: In Dandara’s Void, aim across the channel at an available white salt band rather than the bare masonry or the orange shooting target.
- Excludes: Open air as an unrestricted destination, taking every solid wall as grip, ordinary floor-only jumping and powered special travel with different eligibility.
- Parameters: Marked surface, origin, accepted point, reachable region and distinct non-traversal targets
- Evidence: [Dandara: Trials of Fear Edition decomposition](../games/a-f/dandara-trials-of-fear-edition.md), DF-002–DF-004. The official release documentation and the attributed opening captures delimit this rule.
- Novelty: first isolated for `GAME-0738`. See [TAXONOMY_CHANGE_484](../../research/taxonomy-changes/TAXONOMY_CHANGE_484.md). No external novelty claim.

## CON-906 — Cap each fixed-axis slab at its own maximum extension

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Each applicable slab has a bounded range on its depth axis from the common retracted face. A successful grip move may reach the outermost slot. The rule admits no farther ordinary depth position for that slab and leaves the other slabs independently movable.
- Includes: Pullblox Lesson 3 allows three outward steps from flush. Having used the bottom slab’s full reach, pull the middle and top to shallower depths for the staircase.
- Excludes: A finite shared move budget, a cost that limits how many times a player can edit, an arbitrary position in three axes and an extension measured anew from the last grab.
- Parameters: Slab identity, retracted origin, depth slots, maximum and independent neighbouring slabs
- Evidence: [Pullblox decomposition](../games/m-r/pullblox.md), PB-003, PB-004. The original game manual, attributed Lesson 3 captures and paired release documentation support the bounded behaviour.
- Novelty: first isolated for `GAME-0737`. See [TAXONOMY_CHANGE_483](../../research/taxonomy-changes/TAXONOMY_CHANGE_483.md). No external novelty claim.

## CON-905 — Limit each traversal tool to its own nonrefilling attempt stock

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The attempt supplies separate finite counts for distinct route-changing tools. Each successful use debits only its own count. A spent tool cannot change the route again during that attempt, but movement and other tools remain available.
- Includes: Toki Tori Forest Falls Level 5 supplies two bridge builds and one warp. After warping, both builds remain available, and after both builds the character can still move to the eggs.
- Excludes: A shared meter across all tools, ammunition that can be restored during the attempt, a timer expressed in moves and an inventory whose exhaustion immediately ends the attempt.
- Parameters: Attempt boundary, tool identity, initial count, successful application, zero-use cutoff and unaffected actions
- Evidence: [Toki Tori decomposition](../games/s-z/toki-tori.md), TT-002, TT-004, TT-005. The original US cartridge replay and original-version guides support the bounded behaviour.
- Novelty: first isolated for `GAME-0735`. See [TAXONOMY_CHANGE_481](../../research/taxonomy-changes/TAXONOMY_CHANGE_481.md). No external novelty claim.

## CON-904 — Require one common ordered attribute across the complete row

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: For an ordering predicate to accept a completed row, all eligible objects must participate and the value of one shared comparable attribute must follow the accepted direction throughout the row.
- Includes: Arrange all nine books so their heights descend, or use the separate predicate in which all spine thicknesses descend. Each accepted arrangement is judged with one attribute consistently.
- Excludes: Extending a repeated pattern, matching an externally shown token sequence, accepting disjoint sorted runs with different attributes and requiring both possible attribute orders at once.
- Parameters: Complete item set, comparison attribute, axis orientation, ordering direction and comparison across every adjacent pair
- Evidence: [A Little to the Left decomposition](../games/a-f/a-little-to-the-left.md), AL-003. The released puzzle traces and independent player guide corroborate the scoped transitions. Exact capture hardware and revision are unverified.
- Novelty: first isolated for `GAME-0730`. See [TAXONOMY_CHANGE_476](../../research/taxonomy-changes/TAXONOMY_CHANGE_476.md). No external novelty claim.

## CON-903 — Sort loose hardware by type into the current compatible receptacles

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The local sorting task assigns distinct classes of loose hardware to separate compatible receptacles. An incompatible drop does not count as putting away the piece. Accepted pieces leave the loose supply until the sorting stage is settled.
- Includes: Sort the screws, nuts and small pegs into the three open jars in the first table scene of Miniatures: Familiar.
- Excludes: Satisfying a minimum stock count without selecting a destination, freely arranging objects on a surface, filling a receptacle with any type and a later room-wide validation pass.
- Parameters: Loose item type, eligible receptacle, compatible drop, rejected attempt and remaining unsorted set
- Evidence: [Miniatures decomposition](../games/m-r/miniatures.md), MT-002. Released gameplay records support the local interactions. Capture host and executable revision are unverified.
- Novelty: first isolated for `GAME-0727`. See [TAXONOMY_CHANGE_473](../../research/taxonomy-changes/TAXONOMY_CHANGE_473.md). No external novelty claim.

## CON-902 — Require proximity to the reached travel marker for pickup

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The ordinary regional transport call can be confirmed at a reached local travel marker. Its availability depends on the avatar’s proximity to that marker before a different destination is selected.
- Includes: In QuackShot, use Call the Airplane by the Duckburg and Mexico checkpoint flags before choosing the next region on the map.
- Excludes: Unrestricted map travel, a gate based only on combat engagement, automatic departure on reaching the marker, and marking the later destination.
- Parameters: Local avatar position, reached checkpoint, transport call and map access after departure
- Evidence: [QuackShot Starring Donald Duck decomposition](../games/m-r/quackshot-starring-donald-duck.md), QS-003 and QS-004. The North American retail instructions and two Genesis route recordings support the stated boundary. Exact cartridge revision and numerical timing are unverified.
- Novelty: first isolated for `GAME-0722`. See [TAXONOMY_CHANGE_468](../../research/taxonomy-changes/TAXONOMY_CHANGE_468.md). No external novelty claim.

## CON-901 — Permit at most one eligible autonomous helper while keeping solo play legal

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The supported avatar may continue with no companion or with one eligible living helper from its available roster. Replacing the selected helper changes that single active presence while ordinary avatar control remains available.
- Includes: Alisia Dragoon offers four helpers in one active position and includes a none-selected state.
- Excludes: A roster that forces a battler at every moment, simultaneous autonomous helpers, a cosmetic pet, and a rule that no helper makes the current route fail.
- Parameters: Roster, living eligibility, optional active slot, replacement and solo-control state
- Evidence: [Alisia Dragoon decomposition](../games/a-f/alisia-dragoon.md), AD-005 and AD-006. The retail instruction booklets and two attributed Genesis recordings corroborate the boundary. Exact ranges, rates and ROM revision were not measured.
- Novelty: first isolated for `GAME-0719`. See [TAXONOMY_CHANGE_465](../../research/taxonomy-changes/TAXONOMY_CHANGE_465.md). No external novelty claim.

## CON-900 — Confirm a route sketch only at its matching physical location

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Confirmation of the carried route clue is legal when the avatar is in the specific area described by that clue and invokes the local examination. An estimated spot selected from afar can guide the approach but does not by itself meet the condition.
- Includes: In A Highland Song Moira can approximate a landmark from a peak, then open the journal or inspect the exact site on foot to confirm the sketch.
- Excludes: Possessing the clue by itself, clicking an exact spot from the summit as a complete solution, a portable key consumed at an interchangeable lock, or a route unlocked by accumulated distance.
- Parameters: Selected clue, authored matching location, avatar presence, examination and confirmation predicate
- Evidence: [A Highland Song decomposition](../games/a-f/a-highland-song.md), AHS-005, AHS-006. The inkle navigation notes and two commercial release-window records corroborate the boundary. Exact builds and confirmation radius were not measured.
- Novelty: first isolated for `GAME-0718`. See [TAXONOMY_CHANGE_464](../../research/taxonomy-changes/TAXONOMY_CHANGE_464.md). No external novelty claim.

## CON-899 — Keep the designated terminal piece at its authored placement while allowing it to fall

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The declared terminal piece cannot be acquired for relocation, while base pieces can be carried and seated in other legal positions. The terminal piece still responds to toppling contact at its fixed placement.
- Includes: The three-striped Trigger stays on the far right in Pushover while the ant carries a plain block into the gap. The Trigger can subsequently topple there.
- Excludes: Indestructible walls, inert stoppers, fixed scenery that never participates in the chain, or initially fixed pieces that can be picked up after moving them.
- Parameters: Piece class, authored position, pickup eligibility and later toppling contact
- Evidence: [Pushover decomposition](../games/m-r/pushover.md), PU-002 and PU-004. The Amiga manual, contemporary sources and two recordings are delimited in the claim ledger.
- Novelty: first isolated for `GAME-0715`. See [TAXONOMY_CHANGE_461](../../research/taxonomy-changes/TAXONOMY_CHANGE_461.md). No external novelty claim.

## CON-898 — Permit exactly one initiating manual topple per attempt

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: An accepted hand push spends the attempt’s only manual toppling action. Relocating upright pieces before it and subsequent topples from propagated contacts do not spend additional pushes.
- Includes: In Pushover the ant rearranges the ordinary blocks, then uses the one allowed push to start the chain.
- Excludes: An action limited only by a timer, one input per turn with a refreshed budget, or automatically generated contacts counted as input.
- Parameters: Attempt boundary, manual push allowance, accepted input and automatic successor contacts
- Evidence: [Pushover decomposition](../games/m-r/pushover.md), PU-003. The Amiga manual, contemporary sources and two recordings are delimited in the claim ledger.
- Novelty: first isolated for `GAME-0715`. See [TAXONOMY_CHANGE_461](../../research/taxonomy-changes/TAXONOMY_CHANGE_461.md). No external novelty claim.

## CON-897 — Treat orb escape through the lower breach as a loss of life

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A live orb can escape through an opening left by the breakable lower barrier. This consumes one life independently of the controlled striker’s remaining health. Reaching zero health is a separate loss condition.
- Includes: In Firestriker the booklet describes losing one life when the Trialight leaves through the broken bottom blocks even though the character health gauge is separate.
- Excludes: Any contact with an intact lower wall, ordinary loss of one heart, scoring a valid upper exit or automatic return from a defended lane.
- Parameters: Orb position, lower block state, escape boundary, remaining lives and independent health
- Evidence: [Firestriker decomposition](../games/a-f/firestriker.md), FST-005. The DTMC instruction booklet and both SNES traces are delimited in the claim ledger.
- Novelty: first isolated for `GAME-0713`. See [TAXONOMY_CHANGE_459](../../research/taxonomy-changes/TAXONOMY_CHANGE_459.md). No external novelty claim.

## CON-896 — Restrict each movable deflector to its authored berths

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Each movable physical deflector is permitted to occupy the marked berths assigned to its local placement area. Moving it changes which authored point intercepts the projectile.
- Includes: In ELOH Level 1 the only movable percussion block can occupy the upper marked berth or the marked lower berth on the incoming diagonal. Level 2 gives its two blocks separate placements.
- Excludes: A freely positioned reflector, a movable body that stays anywhere along a continuous rail, a general occupancy maximum, or a fixed reflector.
- Parameters: Block identity, berth set, occupied berth, visibility and local shift
- Evidence: [ELOH decomposition](../games/a-f/eloh.md), ELH-002, ELH-007. The Google Play video and Android-attributed footage are delimited in the claim ledger.
- Novelty: first isolated for `GAME-0711`. See [TAXONOMY_CHANGE_457](../../research/taxonomy-changes/TAXONOMY_CHANGE_457.md). No external novelty claim.

## CON-895 — Require matching road joins and an equipped start before accepting a custom circuit

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The completed circuit needs connected section ends with matching widths and heights and a usable start and finish section that places the competitor vehicles. Temporary mismatches may be placed during editing and must be corrected before accepting the course.
- Includes: In Racing Destruction Set a flat replacement next to the raised road elicits Modify or Drop. The editor can later accept the connected layout with a start and finish piece carrying cars.
- Excludes: Demanding that every intermediate draft be valid, charging for new pieces, checking racing checkpoint order, or confining a running car to a road edge.
- Parameters: Road end position, width, height, connection completeness, equipped start and draft acceptance
- Evidence: [Racing Destruction Set decomposition](../games/m-r/racing-destruction-set.md), RDS-003–RDS-004. The Electronic Arts manual and the C64-attributed footage are delimited in the claim ledger.
- Novelty: first isolated for `GAME-0710`. See [TAXONOMY_CHANGE_456](../../research/taxonomy-changes/TAXONOMY_CHANGE_456.md). No external novelty claim.

## CON-894 — Require a complete rollover-lamp set and a separate eligible lock entry for a local award

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A local physical-ball award requires simultaneous completion of its discrete rollover indicators and a subsequent entry into the separately eligible receiver. Completing the indicators alone or seeing an open receiver with an incomplete set does not satisfy that award.
- Includes: In Alien Crush the four Upper Gate lamps qualify the upper bonus, and physical capture must still occur at the sometimes-open Tentacloid Lock.
- Excludes: Repeatedly hitting one local lock target, a portal that accepts unconditionally, or an award issued as soon as the last qualifying contact occurs.
- Parameters: Distinct rollover flags, joint completion, receiver eligibility, physical capture and affected award
- Evidence: [Alien Crush decomposition](../games/a-f/alien-crush.md), ALC-004–ALC-005. The original English booklet and the two attributed TurboGrafx-16 witnesses are delimited in the claim ledger.
- Novelty: first isolated for `GAME-0704`. See [TAXONOMY_CHANGE_450](../../research/taxonomy-changes/TAXONOMY_CHANGE_450.md). No external novelty claim.

## CON-893 — Join matching terminal classes with continuously aligned physical pipe ports

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A multisection repair must join its matching authored terminal pair using a continuous chain of sections. Their port positions and orientation must make end-to-end joins in three-dimensional space. Visual proximity or joining a different terminal class does not satisfy that pair.
- Includes: In Escaping Wonderland the gray straight sections and elbows must bridge each matching marked pair on the steam panel.
- Excludes: Tracing independent colored paths on a flat grid, merely causing one flow to reach any endpoint, or fitting a single keyed item into a socket with no assembled route.
- Parameters: Terminal type, pair identity, port position and orientation, chosen sections, continuity and accepted join range
- Evidence: [Escaping Wonderland decomposition](../games/a-f/escaping-wonderland.md), EW-003–EW-004. The retail materials and the two timed Quest route witnesses are delimited in the claim ledger.
- Novelty: first isolated for `GAME-0702`. See [TAXONOMY_CHANGE_448](../../research/taxonomy-changes/TAXONOMY_CHANGE_448.md). No external novelty claim.

## CON-892 — Stop offering candidate inspection when the initial party is full

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A fixed entry-party limit governs admission and access to the remaining world-bound candidate reviews. Completing the last available slot leaves the unchosen candidates present in the world but unavailable for inspection through the intake interface.
- Includes: The Dungeon Master Hall of Champions allows at most four. After the fourth admission, the guide says the party can no longer inspect the remaining champions.
- Excludes: A full inventory that permits item previews, paid recruitment gated by currency, a preset party, or an interchangeable reserve used after recruitment.
- Parameters: Party cap, admitted members, remaining fixtures, inspection eligibility and initial intake stage
- Evidence: [Dungeon Master decomposition](../games/a-f/dungeon-master.md), DM-004. The manual, contemporary account and Atari ST witnesses are delimited in the claim ledger.
- Novelty: first isolated for `GAME-0699`. See [TAXONOMY_CHANGE_445](../../research/taxonomy-changes/TAXONOMY_CHANGE_445.md). No external novelty claim.

## CON-891 — Allocate one offered unit either to personal stock or to the follower

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: One available story-conditioned unit has mutually exclusive settlements. Crediting it to the current player prevents retaining the same unit for a successor. Leaving it retains it with the offerer and does not add it to personal stock.
- Includes: Nahe’s single offered Ozen in Tides of Tomorrow is taken for the Tidewalker or left with her for a following player.
- Excludes: Donating an item already carried, replenishing fixed stock independently for each actor, or choosing whether to spend a personal unit that remains available to both branches.
- Parameters: offered unit, availability, holder, current stock, branch and successor eligibility
- Evidence: [Tides of Tomorrow decomposition](../games/s-z/tides-of-tomorrow.md), TOT-004–TOT-005. The PS5 Pro traces and developer evidence are delimited in the claim ledger.
- Novelty: first isolated for `GAME-0696`. See [TAXONOMY_CHANGE_442](../../research/taxonomy-changes/TAXONOMY_CHANGE_442.md). No external novelty claim.

## CON-890 — Count each harvested ore unit against one common carrying limit

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Different ore types share a common inventory capacity counted in units. Acceptance of another unit requires sufficient capacity for that unit, even if its count appears in an existing type row.
- Includes: The base three-unit inventory in A Game About Digging A Hole fills with two stones and one coal, and reaching the current cap causes the inventory-full warning.
- Excludes: A free grid cell, a remaining typed stack position, weight and bulk, and combat equipment slots with compatibility restrictions.
- Parameters: ore unit quantity, carried total, current capacity, material line and full warning
- Evidence: [A Game About Digging A Hole decomposition](../games/a-f/a-game-about-digging-a-hole.md), DIG-002–DIG-004. The selected Windows observations and their limits are documented in the claim ledger.
- Novelty: first isolated for `GAME-0694`. See [TAXONOMY_CHANGE_440](../../research/taxonomy-changes/TAXONOMY_CHANGE_440.md). No external novelty claim.

## CON-889 — Require one compatible mote in every separate linked socket

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Each required socket accepts its own compatible energy mote. The fixture cannot open while any required socket remains empty, even after a different socket has accepted its mote.
- Includes: Fill the single chapel receiver. At the paired gate, the first accepted mote leaves the other socket empty and the barrier shut until the second transfer.
- Excludes: One key that enables every lock, one slot that cycles through several tokens, continuous standing on pressure plates or a specific left-to-right source order.
- Parameters: Required sockets, compatible energy key, distinct occupancy, partial state and linked barrier.
- Evidence: [Metroid Prime 4: Beyond decomposition](../games/m-r/metroid-prime-4-beyond.md), MPB-004, MPB-005. Nintendo and the two Switch 2 recordings support the scoped boundary.
- Novelty: first isolated for `GAME-0678`. See [TAXONOMY_CHANGE_424](../../research/taxonomy-changes/TAXONOMY_CHANGE_424.md). No external novelty claim.

## CON-888 — Accept a locomotive only at its colour-compatible destination

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A destination is eligible for an approaching locomotive only if its displayed route identity matches that locomotive’s colour.
- Includes: Send red into the red destination and blue into the blue destination, even though both approach from the same track segment.
- Excludes: Coupling numbered vehicles behind a common engine, entering any reachable shed or requiring a universal colour arrival order.
- Parameters: Locomotive colour, destination identity, approach and accepted arrival.
- Evidence: [Teeny Tiny Trains decomposition](../games/s-z/teeny-tiny-trains.md), TTT-002, TTT-006. The launch-window iOS trace, in-game tutorial and creator sources support the scoped boundaries.
- Novelty: first isolated for `GAME-0675`. See [TAXONOMY_CHANGE_421](../../research/taxonomy-changes/TAXONOMY_CHANGE_421.md). No external novelty claim.

## CON-887 — Require physical checkpoint passage before each block expires

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The rider must pass through the relevant checkpoint opening before its current block countdown expires. Expiry ends the attempt without retaining its accrued score.
- Includes: Ride through the next checkpoint arch at Lost Temple Lagoon with time left to remain in the scored lap.
- Excludes: Touching a nearby ordinary point ring, passing late for reduced score, invoking a restart checkpoint or applying a fixed overall lap timer alone.
- Parameters: Current gate, physical opening, block, deadline, timeout transition and score retention.
- Evidence: [Wave Race: Blue Storm decomposition](../games/s-z/wave-race-blue-storm.md), WBS-004. The North American booklet and the two scoped attempt traces support the boundary described in the game record.
- Novelty: first isolated for `GAME-0674`. See [TAXONOMY_CHANGE_420](../../research/taxonomy-changes/TAXONOMY_CHANGE_420.md). No external novelty claim.

## CON-886 — Require and debit the declared fuel for a chosen trip

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Departure on a selected route needs at least the displayed fuel cost and subtracts that amount from the current fuel stock. The route unlock and supplies can be separate.
- Includes: After buying the coordinates, confirm the Conway Signal vector at a cost of two fuel units.
- Excludes: A route unlocked only by coordinates, a fare that does not draw from fuel or requiring a positive operating supply stock to depart.
- Parameters: Chosen vector, preview cost, current fuel, required threshold and departure debit.
- Evidence: [Citizen Sleeper 2 decomposition](../games/a-f/citizen-sleeper-2-starward-vector.md), CS2-002, CS2-006. The official product documentation and recorded contract traces support the boundary described in the game record.
- Novelty: first isolated for `GAME-0673`. See [TAXONOMY_CHANGE_419](../../research/taxonomy-changes/TAXONOMY_CHANGE_419.md). No external novelty claim.

## CON-885 — Require prior target hits and subsequent physical capture for a bonus entrance

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A physical entrance opens once its local target has accumulated the required contacts. Separate physical entry of the moving body into the now-eligible receiver is needed for transfer.
- Includes: Hit the lower Dragon’s Head enough to open its mouth, then route the pinball into that mouth to reach Bonus Stage 1.
- Excludes: An entrance that transfers immediately on the last hit, an unconditional portal, a key spent from inventory or choosing a bonus round from a menu.
- Parameters: Target contacts, qualifying count, open receiver, moving body entry and destination.
- Evidence: [Devil's Crush decomposition](../games/a-f/devils-crush.md), DCR-002. The original booklet or the cross-checked retail-rules traces support the boundary described in the game record.
- Novelty: first isolated for `GAME-0672`. See [TAXONOMY_CHANGE_418](../../research/taxonomy-changes/TAXONOMY_CHANGE_418.md). No external novelty claim.

## CON-884 — Join only matching image neighbours at their relative edge positions

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: An edge join requires actual adjacent tile identities from the same target image and correspondence with their authored relative offset. The location of the whole assembly on the floor is free.
- Includes: Adjacent Braeburn fragments join only into their true picture relationship, while extra tiles stay loose even in the same work area.
- Excludes: Neighbouring arbitrary squares, joins based on shared colour or nominal shape alone and inserting every piece into a fixed traced outline.
- Parameters: Tile identities, image membership, relative displacement and connecting edge.
- Evidence: [Wilmot Works It Out decomposition](../games/s-z/wilmot-works-it-out.md), WWO-004. Publisher documentation, the creator interview and the released-game traces support the stated boundaries. The traces are cross-platform corroboration for the macOS target.
- Novelty: first isolated for `GAME-0669`. See [TAXONOMY_CHANGE_415](../../research/taxonomy-changes/TAXONOMY_CHANGE_415.md). No external novelty claim.

## CON-883 — Gate event-item selection by current use location

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: An owned event item is eligible for cursor selection in the use menu only while the avatar occupies an authored activation location for that item.
- Includes: The Furious Tornado is acquired at the mailbox but is selectable for fog removal at the eligible ledge in Tomba!.
- Excludes: Inventory possession alone, restrictions based only on an item’s internal condition and confirming the item then checking where its projectile lands.
- Parameters: Held item identity, authored space, avatar position, use menu and selection eligibility.
- Evidence: [Tomba! decomposition](../games/s-z/tomba.md), TOM-004. The North American manual and recorded retail play support the boundary in the claim ledger. Physical button telemetry and flags in executable memory were unavailable.
- Novelty: first isolated for `GAME-0668`. See [TAXONOMY_CHANGE_414](../../research/taxonomy-changes/TAXONOMY_CHANGE_414.md). No external novelty claim.

## CON-882 — Expose a protected core by clearing the current linked targets

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: While the protected combat phase is active, the guardian core rejects damage until its currently required linked targets have been destroyed. A later substage can restore the requirement or replace it with continuous exposure.
- Includes: Break Prophet’s addressed plants to open the central eye in the first two stages. The final confined corridor uses an open eye instead of that plant gate.
- Excludes: A periodic defence that opens on a timer alone, a player shield, a single armour statistic, or summons that only appear at one health break and do not define recurring core access.
- Parameters: Phase, required target set, remaining targets, core opening and subsequent phase.
- Evidence: [SAROS decomposition](../games/s-z/saros.md), SAR-005, SAR-006. Housemarque’s control notes and the PS5-attributed combat traces support the scope indicated in the ledger. Exact runtime coefficients were not measured.
- Novelty: first isolated for `GAME-0667`. See [TAXONOMY_CHANGE_413](../../research/taxonomy-changes/TAXONOMY_CHANGE_413.md). No external novelty claim.

## CON-881 — Require contact with a prepared cap from a reachable shelf

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: An ordinary movement input can use a mushroom crossing only where a ready cap lies on a reachable approach with a suitable far landing. A dormant cap, a mark on nearby scenery and an unrelated prepared fixture do not satisfy this local route.
- Includes: Approaching the painted lower cap leftward from the right shelf to reach the opposite shelf in the first Supper Woods clearing.
- Excludes: Any painted terrain becoming traversable, auto-crossing from a remote cursor position, a freely aimed ordinary jump, or a permanent unlock that guarantees every approach.
- Parameters: Current foothold, eligible cap, ready state, side of approach and supported landing.
- Evidence: [Chicory: A Colorful Tale decomposition](../games/a-f/chicory-a-colorful-tale.md), CHIC-003–CHIC-005. The Xbox Series-attributed trace and the Xbox route guide establish this local boundary. Controller telemetry and the installed build were not verified.
- Novelty: first isolated for `GAME-0666`. See [TAXONOMY_CHANGE_412](../../research/taxonomy-changes/TAXONOMY_CHANGE_412.md). No external novelty claim.

## CON-880 — Remap the same football buttons by the marked player’s ball context

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Resolve a shared command button as a different legal action depending on whether the directly controlled footballer carries the ball, defends without it or is a goalkeeper holding it.
- Includes: A as shot or slide by possession, and B as pass, shoulder challenge or near distribution by a holding keeper.
- Excludes: Switching controller presets, choosing a camera, and grading the timing of an already-selected kick.
- Parameters: current holder, controlled role, handling state, button and applicable restart.
- Evidence: [Sega Worldwide Soccer '97 decomposition](../games/s-z/sega-worldwide-soccer-97.md), WWS-003, WWS-005. The North American instruction manual and the separately scoped trace establish the available boundary. Exact pad inputs were not measured.
- Novelty: first isolated for `GAME-0665`. See [TAXONOMY_CHANGE_411](../../research/taxonomy-changes/TAXONOMY_CHANGE_411.md). No external novelty claim.

## CON-879 — Renew independent equipment-use limits at the owner’s next turn

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: During one owner phase, disallow a piece of equipment after it reaches its allowed use count even if a legal die remains, and renew its uses on the owner’s next turn.
- Includes: One Sword, Battle Axe or Bump activation per turn, as compared with reusable Matchstick and Combat Roll’s own three uses.
- Excludes: A shared use count, an elapsed cooldown, consumables permanently lost after use and value predicates on dice.
- Parameters: equipment-specific ceiling or reuse, ownership, refresh boundary and visibility of exhausted cards.
- Evidence: [Dicey Dungeons decomposition](../games/a-f/dicey-dungeons.md), DD-003, DD-004. Mobile reference footage and the cited equipment, status or progression evidence support this boundary. The exact Android executable was not measured.
- Novelty: first isolated for `GAME-0664`. See [TAXONOMY_CHANGE_410](../../research/taxonomy-changes/TAXONOMY_CHANGE_410.md). No external novelty claim.

## CON-878 — Require an equipment-specific numerical predicate on the selected die

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Accept the selected rolled die only when its current value satisfies the declared predicate for that equipment socket.
- Includes: An upper bound of four on Battle Axe, even faces on Matchstick and Fireball, odd faces on Snowball, and no face restriction on Sword.
- Excludes: Checking a total across an entire pool, choosing a compatible equipment category and limiting the number of times a socket can be used.
- Parameters: face, predicate, separate use allowance and rejected input boundary.
- Evidence: [Dicey Dungeons decomposition](../games/a-f/dicey-dungeons.md), DD-002, DD-005. Mobile reference footage and the cited equipment, status or progression evidence support this boundary. The exact Android executable was not measured.
- Novelty: first isolated for `GAME-0664`. See [TAXONOMY_CHANGE_410](../../research/taxonomy-changes/TAXONOMY_CHANGE_410.md). No external novelty claim.

## CON-877 — Require symbol identity only in the defensive phase of a shared control scheme

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The phase sets the eligibility relation for the same set of face buttons. One of them can serve as the strum for an aligned phrase, but a defensive symbol accepts its own face-button identity within its time window.
- Includes: The Type-A Gitaroo Man scheme accepts any one of the four face buttons for a played phrase. Guard requires the specific icon at the centre.
- Excludes: Changing controller presets between phases, allowing a generic button to guard every icon, or requiring each phrase orientation to use its own face button.
- Parameters: Phase, controller preset, face-button set, symbol identity, timing and eligible input.
- Evidence: [Gitaroo Man decomposition](../games/g-l/gitaroo-man.md), GM-002, GM-003, GM-005. The printed North American booklet and two recorded PS2 routes support this boundary. Exact controller sampling and executable revision were not measured.
- Novelty: first isolated for `GAME-0663`. See [TAXONOMY_CHANGE_409](../../research/taxonomy-changes/TAXONOMY_CHANGE_409.md). No external novelty claim.

## CON-876 — Limit relative-card fields to separate supplied and sourced candidate pools

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Each field on a relative card accepts candidates only from its own selector. Names and occupations are supplied as separate lists, while portraits become eligible by registration from evidence. Occupations need not be unique across cards.
- Includes: Use a listed name, a listed occupation and a registered face for one Roottree sibling. Model is available for more than one accepted sibling.
- Excludes: Unrestricted answer text, a single vocabulary extracted entirely from evidence, role metadata attached permanently to a name and a uniqueness requirement for occupations.
- Parameters: Candidate source, field class, portrait registration, list filtering and occupation reuse.
- Evidence: [The Roottrees are Dead decomposition](../games/s-z/the-roottrees-are-dead.md), RT-002, RT-004, RT-005. The commercial listing, publisher context and attributed recordings support the bounded route. The exact installed depot was unverified.
- Novelty: first isolated for `GAME-0660`. See [TAXONOMY_CHANGE_406](../../research/taxonomy-changes/TAXONOMY_CHANGE_406.md). No external novelty claim.

## CON-875 — Accept a rigid picture fragment only in its compatible gap and orientation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Each loose fragment belongs to a fixed part of the target image. A placement fills that gap only when both the addressed position and the allowed rigid orientation match. All outstanding gaps must be filled to finish the picture.
- Includes: Rotate and drag each of the five available stairway jigsaw pieces to restore the missing parts of the illustration.
- Excludes: An arbitrary gapless tessellation with interchangeable pieces, a complete picture made only by reordering whole panels, or filling a scalar piece count regardless of pose.
- Parameters: Fragment identity, target gap, placement orientation, remaining pieces and accepted coverage.
- Evidence: [Hotel Dusk: Room 215 decomposition](../games/g-l/hotel-dusk-room-215.md), HD-004. The original Nintendo documentation and two attributed DS recordings corroborate this scope. Physical inputs and binary identity were unverified.
- Novelty: first isolated for `GAME-0654`. See [TAXONOMY_CHANGE_400](../../research/taxonomy-changes/TAXONOMY_CHANGE_400.md). No external novelty claim.

## CON-874 — Restrict ordinary orthogonal movement to panels owned by the acting side

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Ordinary steps are confined to the acting side’s currently owned panels of a finite grid. Opposing ownership limits movement independently of whether an attack can cross the boundary.
- Includes: In the classroom encounter MegaMan moves among the left three columns and his buster crosses to an enemy panel on the same row.
- Excludes: Treating the entire grid as shared ground, an attack-range limit that also blocks traversal of friendly panels or an edge inferred from a decorative camera crop.
- Parameters: Side, panel ownership, legal orthogonal steps, boundary and independent attack reach.
- Evidence: [Mega Man Battle Network decomposition](../games/m-r/mega-man-battle-network.md), BN1-004. The original Game Boy Advance manual and attributed cartridge-era recordings support the scoped sequence.
- Novelty: first isolated for `GAME-0652`. See [TAXONOMY_CHANGE_398](../../research/taxonomy-changes/TAXONOMY_CHANGE_398.md). No external novelty claim.

## CON-873 — Admit a bounded group whose combat chips share one name or code

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Sending more than one option requires the selected group to share a declared name or an identifier code. The transfer has its own bounded entry count even when more options are visible.
- Includes: Group Cannon chips by their name, or different Battle Chips by one identical letter code, within the five-chip transmission limit.
- Excludes: Any arbitrary subset of the visible offer, eligibility based only on damage or element, or treating the widened offer as a larger transfer capacity.
- Parameters: Names, codes, visible options, compatible group, and separate send capacity.
- Evidence: [Mega Man Battle Network decomposition](../games/m-r/mega-man-battle-network.md), BN1-002, BN1-005. The original Game Boy Advance manual and attributed cartridge-era recordings support the scoped sequence.
- Novelty: first isolated for `GAME-0652`. See [TAXONOMY_CHANGE_398](../../research/taxonomy-changes/TAXONOMY_CHANGE_398.md). No external novelty claim.

## CON-872 — Limit changes of plane to the active portals of the exposed spread

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Crossing between the represented page and the physical exterior is legal at an active authored portal in that open spread. Exterior movement can connect different portal positions on the same spread. Arbitrary paper contact does not select an arrival point.
- Includes: Leave through the left spiral and re-enter at the right one, beyond a route barrier in the illustrated terrain.
- Excludes: Free switching of display mode, placing an arbitrary endpoint, remote arrival selected on a map or turning the page without reaching a portal.
- Parameters: Open spread, active authored portal, represented position, physical position and reachable destination portal.
- Evidence: [The Plucky Squire decomposition](../games/s-z/the-plucky-squire.md), PLUCK-002, PLUCK-003. The developer material and attributed PS5 footage support the scoped sequence.
- Novelty: first isolated for `GAME-0651`. See [TAXONOMY_CHANGE_397](../../research/taxonomy-changes/TAXONOMY_CHANGE_397.md). No external novelty claim.

## CON-871 — Limit recoverable armament to two live weapon channels without duplicate types

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The aircraft admits up to two recovered weapon types across its active channels. Recovering a type already fitted serves the existing weapon instead of creating another copy or spare channel.
- Includes: Astraea carries Vulcan and Spreader separately. A recovered matching type feeds its existing instance.
- Excludes: A spare inventory outside the two live mounts, unrestricted stacking of duplicate instances or combining the two entries into one weapon.
- Parameters: Channel count, current weapon types, same-type eligibility and available mount.
- Evidence: [Einhänder decomposition](../games/a-f/einhander.md), EIN-004, EIN-005. The printed manual and attributed PlayStation footage support the scoped sequence.
- Novelty: first isolated for `GAME-0650`. See [TAXONOMY_CHANGE_396](../../research/taxonomy-changes/TAXONOMY_CHANGE_396.md). No external novelty claim.

## CON-870 — Bound the active work path to the current lateral pass

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The tool is directed along its current crosswise working path. Forward access to later working paths depends on advancing through the preceding passes rather than selecting any path directly.
- Includes: Move across the current band of the mowing scene and continue across successive bands before the mower reaches the flowers.
- Excludes: Unrestricted planar steering on the entire area, rotating the camera to change available targets, or assuming the exact motor or input boundary from these recordings.
- Parameters: Current path, eligible lateral motion, order of paths and final target access.
- Evidence: [Thank Goodness You're Here! decomposition](../games/s-z/thank-goodness-youre-here.md), TGY-003, TGY-004. The Nintendo Switch store and two attributed captures support the scoped encounter.
- Novelty: first isolated for `GAME-0648`. See [TAXONOMY_CHANGE_394](../../research/taxonomy-changes/TAXONOMY_CHANGE_394.md). No external novelty claim.

## CON-869 — Require full held charge before a rocket release

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A release qualifies for the directional or local rocket action only after the held charge reaches the full mark. The player can use ordinary attack without meeting this gate.
- Includes: Wait for the energy gauge to fill before releasing into a rocket ascent through the castle.
- Excludes: Every release producing a lower strength rocket, a quantity of separately banked uses or a cooldown that refills without holding the attack input.
- Parameters: Current held charge, full mark, release event and branch eligibility.
- Evidence: [Rocket Knight Adventures decomposition](../games/m-r/rocket-knight-adventures.md), RK-003. The North American manual and attributed captures delimit the scope.
- Novelty: first isolated for `GAME-0643`. See [TAXONOMY_CHANGE_389](../../research/taxonomy-changes/TAXONOMY_CHANGE_389.md). No external novelty claim.

## CON-868 — Cook the upper racks only when their arrangement lets steam pass

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The stacked cooking arrangement must leave steam paths available to upper layers for those layers to cook. A stack can be inserted and heated even when its configuration is unsuitable for full completion.
- Includes: The first idli attempt can cook the bottom plate only. Rearranging the racks during loading can allow a later attempt to cook the full stack.
- Excludes: Rejecting every incorrect placement at the moment of insertion, matching a visible colour alone, a single mandatory order for otherwise independent preparation steps or certifying an exact angle from one accepted run.
- Parameters: Stack order, rack orientations, moulds and vents, reachable upper layers and cook outcome.
- Evidence: [Venba decomposition](../games/s-z/venba.md), VB-004 and VB-005. The Xbox release listing, developer interview and attributed captures delimit the scope.
- Novelty: first isolated for `GAME-0642`. See [TAXONOMY_CHANGE_388](../../research/taxonomy-changes/TAXONOMY_CHANGE_388.md). No external novelty claim.

## CON-867 — Block further shots at empty magazine while the live attempt continues

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A fired shot spends the current weapon’s bounded round stock, and zero rounds blocks further fire. The player retains other actions and can bring the same weapon back into use in the current attempt.
- Includes: Dual Pistols showing the empty warning in Rollerdrome while skating and tricks remain available and can restore the spent rounds.
- Excludes: An unrecoverable empty firearm, shared exhaustion that terminates an attempt, or a separately carried stock that delays current fire only during a routine magazine swap.
- Parameters: Current count, finite cap, fired action, no-ammo condition, retained actions and recovery eligibility.
- Evidence: [Rollerdrome decomposition](../games/m-r/rollerdrome.md), DROME-003. The Roll7 description and attributed PS4 captures delimit the scope.
- Novelty: first isolated for `GAME-0639`. See [TAXONOMY_CHANGE_385](../../research/taxonomy-changes/TAXONOMY_CHANGE_385.md). No external novelty claim.

## CON-866 — Limit traversal to the experiencer’s available remembered spaces

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A destination can exist in the school’s geography yet remain unavailable in the active remembered period when the memory supplies none of the experiencer’s experience of it. Access depends on the memory state.
- Includes: The gym entrance reached during Temperature Days that Secretary says the current memory cannot supply.
- Excludes: A conventional key or inventory lock, a dialogue promise that itself opens the destination, and assuming that the same room is unavailable in every period.
- Parameters: Memory experiencer, current remembered period, destination and its available contents.
- Evidence: [1000xRESIST decomposition](../games/0-9/1000xresist.md), RES-002. The publisher, developer and two attributed Nintendo Switch recordings support the scoped behavior as specified in the claim ledger.
- Novelty: first isolated for `GAME-0635`. See [TAXONOMY_CHANGE_381](../../research/taxonomy-changes/TAXONOMY_CHANGE_381.md). No external novelty claim.

## CON-865 — Select a player height reference for judging shaker positions

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Before play, select the active player’s height bracket. Position judgements for their tracked shakers depend on a suitable height reference.
- Includes: The per-player Height Select in the Dreamcast Maracas controls.
- Excludes: An abstract difficulty setting, display scaling, controller button remapping or a measured sensor calibration formula.
- Parameters: Player, height selection and correct detection of each vertical band.
- Evidence: [Samba de Amigo decomposition](../games/s-z/samba-de-amigo.md), SAM-002. The Sega Dreamcast manual and attributed maraca footage support the scoped behavior as specified in the claim ledger.
- Novelty: first isolated for `GAME-0634`. See [TAXONOMY_CHANGE_380](../../research/taxonomy-changes/TAXONOMY_CHANGE_380.md). No external novelty claim.

## CON-864 — Require the target creature family’s recovered whistle before charm

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The player must have the recovered whistle assigned to the target family to start a charm attempt. Observing and identifying a member can precede that unlock. Eligibility is family-specific and does not itself grade the song.
- Includes: Recovering the Bewl whistle before initiating charm with the known Basking Bewl in Flock.
- Excludes: A whistle consumed on each use, one universal permission for every animal, a species guide entry on its own, or a rank threshold that applies to all targets.
- Parameters: Creature family, tool identity, recovered status, eligible interaction and existing observation.
- Evidence: [Flock decomposition](../games/a-f/flock.md), FLK-002, FLK-003. The documented Xbox release and its attributed gameplay traces support the scoped behavior as specified in the claim ledger.
- Novelty: first isolated for `GAME-0633`. See [TAXONOMY_CHANGE_379](../../research/taxonomy-changes/TAXONOMY_CHANGE_379.md). No external novelty claim.

## CON-863 — Prevent terrain-floor contact while retaining collisions with protruding obstacles

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: The ordinary flight control law bounds descent above the local ground surface, even when further descent is requested. Terrain features or objects that rise into the allowed flight space can still collide with the controlled craft.
- Includes: Blue Lightning’s flight computer prevents flight into the ground but does not prevent collision with raised terrain or discrete obstacles.
- Excludes: Full terrain collision immunity, a manual brake or landing command, a lower invisible screen edge without a terrain relation, or a separate scripted landing.
- Parameters: Local ground, flight floor, descent request, object height, solid contact and override phase.
- Evidence: [Blue Lightning decomposition](../games/a-f/blue-lightning.md), BL-005. The Atari instructions and Lynx traces support the scoped behavior as specified in the claim ledger.
- Novelty: first isolated for `GAME-0623`; see [TAXONOMY_CHANGE_369](../../research/taxonomy-changes/TAXONOMY_CHANGE_369.md). No external novelty claim.

## CON-862 — Admit powered in-plane traversal only through designated drillable material

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: A body with the active drilling movement mode can occupy and cross eligible material in the current play plane. Ordinary movement cannot use those in-material paths, and the drilling mode does not make fixed surrounding rock permeable.
- Includes: The distinct soft-ground pockets and outcrops are drill routes through the Lost Claim section; ordinary rocky walls bound those routes.
- Excludes: A wall removed permanently for later traffic, a separate underground plane entered at a valid tile, material harvested for inventory or universal passage through all solid geometry.
- Parameters: Local material class, movement mode, contiguous eligible route and boundary with fixed collision.
- Evidence: [Pepper Grinder decomposition](../games/m-r/pepper-grinder.md), PG-002. The Devolver booklet and Switch traces support the scoped behavior as specified in the claim ledger.
- Novelty: first isolated for `GAME-0622`; see [TAXONOMY_CHANGE_368](../../research/taxonomy-changes/TAXONOMY_CHANGE_368.md). No external novelty claim.

## CON-861 — Reserve the live course-branch choice to the racer leading at the gate

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: Only the participant occupying first place at the designated opening-lap decision is entitled to choose between its two offered course branches. Other participants follow the shared outcome regardless of their own subsequent rank.
- Includes: A racer in first place settles the Travel Ring branch in an ordinary Sonic Racing: CrossWorlds Grand Prix round.
- Excludes: Each racer independently choosing a gate, a vote, the later race winner retroactively selecting the route, or a fixed next track with no choice.
- Parameters: Live rank, decision instant, branching gate availability, designated chooser and following field.
- Evidence: [Sonic Racing: CrossWorlds decomposition](../games/s-z/sonic-racing-crossworlds.md), SRC-003, SRC-004. The Sega rules and the post-launch race traces support the scoped behavior as specified in the claim ledger.
- Novelty: first isolated for `GAME-0621`; see [TAXONOMY_CHANGE_367](../../research/taxonomy-changes/TAXONOMY_CHANGE_367.md). No external novelty claim.

## CON-860 — Prepare four separately selectable weapon slots with duplicate types allowed

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: Before entering live combat, the player fills a fixed kit of four separately selectable weapon slots from the declared types. A type can be selected repeatedly and occupying one slot does not merge it with another.
- Includes: Four prepared Force slots in Alien Soldier may contain repeated Flame or Lancer entries.
- Excludes: A two-component combination system, a shared weapon pool, requiring four distinct types, or replacing the live setup in the selection overlay.
- Parameters: Number of prepared slots, allowed types, duplicates, selected slot and separate reserve identity.
- Evidence: [Alien Soldier decomposition](../games/a-f/alien-soldier.md), ALS-002, ALS-003. The Japanese Sega manual and the opening combat traces support the scoped behavior as specified in the claim ledger.
- Novelty: first isolated for `GAME-0620`; see [TAXONOMY_CHANGE_366](../../research/taxonomy-changes/TAXONOMY_CHANGE_366.md). No external novelty claim.

## CON-859 — Limit excavation to the struck volume and its material response

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: An excavation strike affects only its local reachable impact volume. Material response limits how much opens per strike, and the character still needs connected clearance through the solids that remain.
- Includes: Dirt gives way beneath downward punches, while the stone hiding the Ancient Cave gem takes direct excavation. Nintendo documents differing material responses and stronger punches reducing work on tougher terrain.
- Excludes: A fixed puzzle-wide ground mask, a single addressed tile eligible for tool-based harvest, a lock code or universal removal regardless of material.
- Parameters: Impact reach and direction, affected volume, material response, remaining solid volume and body clearance.
- Evidence: [Donkey Kong Bananza decomposition](../games/a-f/donkey-kong-bananza.md), DKB-002, DKB-003, DKB-006. Nintendo’s rules and the English Switch 2 route traces support the scoped behavior as specified in the claim ledger.
- Novelty: first isolated for `GAME-0619`; see [TAXONOMY_CHANGE_365](../../research/taxonomy-changes/TAXONOMY_CHANGE_365.md). No external novelty claim.

## CON-858 — Confirm the move stage before committing an individual battle command

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: An active unit first chooses a reachable final position or stays on its current cell. A tentative position can still be reconsidered before resolving a battle command. The move-stage decision precedes one committed command or pass, which completes the activation.
- Includes: In the first Shining Force III encounter, confirm a cell for Masqurin, then choose a legal spell. The North American manual allows cancelling the battle menu back to movement before commitment.
- Excludes: Moving after a settled ordinary attack, a freely interleaved squad phase, one shared action-point budget, or skipping targeting rules because a position is reachable on foot.
- Parameters: Scheduled actor, reachable squares, tentative position, confirmation, command availability, resolution and pass.
- Evidence: [Shining Force III decomposition](../games/s-z/shining-force-iii.md), SF3-002, SF3-003. The North American Sega manual and the English battle traces support the scoped behavior as specified in the claim ledger.
- Novelty: first isolated for `GAME-0618`; see [TAXONOMY_CHANGE_364](../../research/taxonomy-changes/TAXONOMY_CHANGE_364.md). No external novelty claim.

## CON-857 — Reject damage to the guardian while its temporary attack shield is active

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: A guardian can make itself temporarily immune to damage during a visible protective attack state. A damaging action must resolve outside that interval to reduce its vitality.
- Includes: In the first Silent Bomber mission, the four-legged weapon briefly encloses itself in a visible shield and is vulnerable again when it disappears.
- Excludes: An always-active armour statistic, a guard that drains its own finite hit points, a one-time story transformation with no repeated vulnerability, or a shield used by the player.
- Parameters: Guardian, shield state, attack-resolution instant and damage eligibility.
- Evidence: [Silent Bomber decomposition](../games/s-z/silent-bomber.md), SBOM-006. The North American manual and game traces support the scoped behavior as specified in the claim ledger.
- Novelty: first isolated for `GAME-0616`; see [TAXONOMY_CHANGE_362](../../research/taxonomy-changes/TAXONOMY_CHANGE_362.md). No external novelty claim.

## CON-856 — Require the taught trick at the addressed practice mark

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: The marked practice target changes state only when the rider executes the designated trick in its eligible local area. The identical move away from the mark, or passing through the area on the ground without the move, does not supply that target’s credit.
- Includes: After learning The Ollie, perform it at a glowing crest in the first Skate Story plaza; ordinary practice ollies elsewhere leave that crest active.
- Excludes: An ordinary pressure switch activated by standing on it, a minimum global score, an arbitrary jump anywhere, a grind on an unmarked rail, or a requirement to aim the board at one unverified angle.
- Parameters: Required trick family, initial availability, active mark, spatial acceptance area and qualifying move event.
- Evidence: [Skate Story decomposition](../games/s-z/skate-story.md), SKST-002–SKST-004. The PS5 release traces and first-party materials support the scoped behavior as specified in the claim ledger.
- Novelty: first isolated for `GAME-0615`; see [TAXONOMY_CHANGE_361](../../research/taxonomy-changes/TAXONOMY_CHANGE_361.md). No external novelty claim.

## CON-855 — Use aligned surface and underground positions with separate terrain legality

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: The surface and underground layers share local coordinates but have different obstructions. The avatar can switch only where the adjacent layer accepts the transition. A reachable point in one layer does not make the corresponding point in the other layer passable or allow the black ball to follow the avatar.
- Includes: Level 1 soft positions admit digging, while hard ground and the underground rock layout bound repositioning. The needed ball remains a surface object.
- Excludes: Free teleportation between marked cells, deleting an entire wall with the dig command, using a fixed ladder to bypass multiple scenes, or switching only the rendering of unchanged geometry.
- Parameters: Layer position, diggable surface, underground rock, emergence eligibility and independent prop layer.
- Evidence: [Mole Mania decomposition](../games/m-r/mole-mania.md), MM-002, MM-003. Nintendo instruction booklet DMG-AMOE-USA and the original-English room traces support the scoped behavior as specified in the claim ledger.
- Novelty: first isolated for `GAME-0614`; see [TAXONOMY_CHANGE_360](../../research/taxonomy-changes/TAXONOMY_CHANGE_360.md). No external novelty claim.

## CON-854 — Require solid supported footing at the end of an ordinary gap jump

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: An ordinary jump can skip an unsupported portion of a local route within its reach. It can end on a compatible dry landing or a deployed support; unsupported water alone cannot serve as the destination for that action.
- Includes: Pippit can jump between tunnel ledges, then uses the deployed bridge for the larger uninterrupted pool.
- Excludes: Swimming, flight without support, sustained travel over liquid after acquiring another trick, or requiring a bridge where a valid ledge jump would suffice.
- Parameters: Takeoff position, jump reach, dry ledge, active support and unsupported surface.
- Evidence: [Pipistrello and the Cursed Yoyo decomposition](../games/m-r/pipistrello-and-the-cursed-yoyo.md), PY-002, PY-003, PY-005. The Nintendo listing, commercial Switch v1.1 frames and independent Switch route account support the scoped rules as specified in the claim ledger.
- Novelty: first isolated for `GAME-0612`; see [TAXONOMY_CHANGE_358](../../research/taxonomy-changes/TAXONOMY_CHANGE_358.md). No external novelty claim.

## CON-853 — Reserve a post-move commitment for a summon or a single eligible territory operation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: An ordinary landing grants a single post-movement commitment. A player may settle one legal summon or use one eligible owned-territory operation but cannot combine those alternatives in that opportunity.
- Includes: After a Dunnan roll, selecting a land upgrade leaves no further ordinary summon that turn. Combat items resolve inside an accepted invasion.
- Excludes: The separate pre-roll spell window, merely inspecting the board, paying a forced toll or responding with an item within combat.
- Parameters: Phase, current action entitlement, summon, territory selection and committed option.
- Evidence: [Culdcept decomposition](../games/a-f/culdcept.md), CUL-003, CUL-006. The North American instructions, English commercial match frames and firsthand route evidence support the scoped rules as specified in the claim ledger.
- Novelty: first isolated for `GAME-0611`; see [TAXONOMY_CHANGE_357](../../research/taxonomy-changes/TAXONOMY_CHANGE_357.md). No external novelty claim.

## CON-852 — Require clearance for the full rotating span throughout a passage

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: A passage is safe only while the current centre pose and the collision-bearing span at its changing angle remain clear of the walls. A valid centre position alone does not establish clearance.
- Includes: For the bends and narrow passages of Grasslands 3, a long rotor can fit lengthwise at one angle and hit the wall at another.
- Excludes: Testing only the central body, a discrete held-object sweep with commanded turns, passage unlocked by a key, or a rotor whose tips are decorative.
- Parameters: Centre path, span, orientation, wall position, crossing duration and refuge protection.
- Evidence: [Kuru Kuru Kururin decomposition](../games/g-l/kuru-kuru-kururin.md), KK-002, KK-004, KK-006. The Nintendo booklet, commercial EU GBA stills and firsthand route analyses support the scoped rules as specified in the claim ledger.
- Novelty: first isolated for `GAME-0609`; see [TAXONOMY_CHANGE_355](../../research/taxonomy-changes/TAXONOMY_CHANGE_355.md). No external novelty claim.

## CON-851 — Require a fixed base and item or category matches for a requested dish

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: A requested dish is eligible only when its named base and designated exact-item and category slots are satisfied. Category slots permit substitutions that still satisfy the order, while mismatched slots cannot count toward it.
- Includes: The Port Zest noodle request specifies a rice-noodle base, seasoning, tomato and lemon entries, and a spicy special component.
- Excludes: An exact physical ingredient arrangement, an unrestricted experimental meal satisfying any request, or a cooking score substituting for the required ingredient type.
- Parameters: Request, base, fixed item, accepted category, selected ingredient, special flavour and eligible dish.
- Evidence: [Dosa Divas decomposition](../games/a-f/dosa-divas.md), DD-008, DD-009, DD-012. The PlayStation listing, commercial PS5 frames and firsthand PS5 route report support the scoped rules as specified in the claim ledger.
- Novelty: first isolated for `GAME-0608`; see [TAXONOMY_CHANGE_354](../../research/taxonomy-changes/TAXONOMY_CHANGE_354.md). No external novelty claim.

## CON-850 — Departure fuel threshold depends on current assembled mass

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: the departure control requires available fuel to meet a cost derived from the assembled transport’s current mass. A heavier layout can raise the required reserve for the same journey.
- Includes: Check Organics against Journey Cost after adding facilities to the mobile base.
- Excludes: A fixed one-unit jump cost, hiring a larger vehicle, launch availability inferred only from engine condition or an exact formula deduced from one displayed threshold.
- Parameters: Assembled mass, fuel reserve, journey cost, requested departure and other readiness conditions.
- Evidence: [The Alters decomposition](../games/s-z/the-alters.md), TA-007, TA-008. The publisher account, walkthroughs and static commercial Xbox frames support these boundaries as specified in the claim ledger.
- Novelty: first isolated for `GAME-0604`; see [TAXONOMY_CHANGE_350](../../research/taxonomy-changes/TAXONOMY_CHANGE_350.md). No external novelty claim.

## CON-849 — A surveyed extractor requires a connected relay path to the base

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: an installed extraction station serves the base only when a continuous permitted chain of local relay links connects the station endpoint to the base endpoint.
- Includes: Place relays across the approach until the first Organics Mining Outpost is connected to the mobile base.
- Excludes: An isolated refinery that needs only stocked input, a continuous mechanical drive shaft, an abstract regional trade rate or extraction straight to carried inventory.
- Parameters: Station endpoint, base endpoint, relay sites, legal link distances and connection completeness.
- Evidence: [The Alters decomposition](../games/s-z/the-alters.md), TA-002. The publisher account, walkthroughs and static commercial Xbox frames support these boundaries as specified in the claim ledger.
- Novelty: first isolated for `GAME-0604`; see [TAXONOMY_CHANGE_350](../../research/taxonomy-changes/TAXONOMY_CHANGE_350.md). No external novelty claim.

## CON-848 — Fit one compatible bicycle part per typed position

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: each declared position of the active bicycle takes one owned compatible part at a time. Installing a component changes that position while leaving the other positions independently fitted.
- Includes: Replace the rusty rear wheel with the offered Commuter Wheel while the front wheel, frame and bars stay fitted.
- Excludes: Consuming a global slot budget, wearing two alternatives in the same position or applying an item directly to the live rider during the race.
- Parameters: Position, part type, owned alternatives, currently fitted component and other positions.
- Evidence: [Wheel World decomposition](../games/s-z/wheel-world.md), WW-003, WW-004. The creative director’s notes and still frames from the two early PC traces support these boundaries.
- Novelty: first isolated for `GAME-0603`; see [TAXONOMY_CHANGE_349](../../research/taxonomy-changes/TAXONOMY_CHANGE_349.md). No external novelty claim.

## CON-847 — Distinguish a controlled pad landing from early or unsafe contact

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: a scored glider landing depends on hitting the designated surface and arriving in a controllable contact state. Route credit alone cannot substitute for contact, and reaching the ground outside the pad is a different outcome.
- Includes: Reach the red-and-white landing pad under a held flare while controlling both the approach and descent. An early flare can bring the pilot down short even after all rings.
- Excludes: An airborne pass through a final ring, a specific speed reading that by itself guarantees success or a wheeled runway stopping condition.
- Parameters: Target surface, point of ground contact, progress of flare, approach velocity, descent and resulting landing state.
- Evidence: [Pilotwings 64 decomposition](../games/m-r/pilotwings-64.md), PW-003, PW-006, PW-008. The original manual, flight stills and independent player accounts support the boundaries. The record distinguishes observed results from supplementary code paths.
- Novelty: first isolated for `GAME-0602`; see [TAXONOMY_CHANGE_348](../../research/taxonomy-changes/TAXONOMY_CHANGE_348.md). No external novelty claim.

## CON-846 — Protect the actively recorded target from defeat until the recording check

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: during the pending recording window the designated target remains a live opponent despite damage that would otherwise defeat it. This protection attaches only during the eligible attempt and does not keep the original alive after its recording check.
- Includes: While a person is actively recording a Dominoth, the documented system will keep the target alive to evaluate the ongoing recording. Continue attacking after resolution to finish the encounter.
- Excludes: Invulnerability to all damage, an immortal target for the entire battle, not starting the recording yet, or removal of the hostile when the tape is created.
- Parameters: Target, active recording window, incoming damage, nonterminal health floor and check boundary.
- Evidence: [Cassette Beasts decomposition](../games/a-f/cassette-beasts.md), CB-004, CB-009. Developer-authored rules, in-game tutorial stills and independent mobile traces support the boundaries. Unobserved edge cases are identified in the record.
- Novelty: first isolated for `GAME-0601`; see [TAXONOMY_CHANGE_347](../../research/taxonomy-changes/TAXONOMY_CHANGE_347.md). No external novelty claim.

## CON-845 — Lose possession on expiry of the configured attempt clock

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: a live attacking possession is constrained by a selected attempt-clock duration. Reaching expiry without an accepted attempt results in a violation and terminates that offensive possession.
- Includes: With the 24-second shot-clock setting, an attack that runs down the countdown without attempting a basket loses possession.
- Excludes: A full-match timer, a special-shot opportunity countdown, a timed score target or a specific release-and-rim reset rule.
- Parameters: Clock option, attacking side, live interval, remaining time and violation result.
- Evidence: [NBA Street Vol. 2 decomposition](../games/m-r/nba-street-vol-2.md), NS-003. Printed PlayStation 2 instructions and independent captures or firsthand accounts support the rule boundaries. Not every branch was visible in the sampled frames.
- Novelty: first isolated for `GAME-0600`; see [TAXONOMY_CHANGE_346](../../research/taxonomy-changes/TAXONOMY_CHANGE_346.md). No external novelty claim.

## CON-844 — Require a distinct replenishing evasion reserve for repeated dodge rolls

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: an otherwise legal dodge consumes its dedicated recoverable reserve. At exhaustion another roll is unavailable until recovery, while ordinary attacks and spell resource rules remain separate.
- Includes: rolling repeatedly against the Miner’s Widow and its accompanying enemies, seeing Out of Stamina, and using other legal movement or attacks until another roll becomes available.
- Excludes: a common attack, sprint and dodge stamina pool; a one-per-airborne-session reset condition (CON-458); the magic reserve that pays placed spells; an unconditional repeatable roll.
- Parameters: evade command, dedicated supply, debit, zero predicate and recovery rate
- Evidence: [Dungeons of Hinterberg decomposition](../games/a-f/dungeons-of-hinterberg.md), DH-008. Launch-window Xbox Series X stills and independent route accounts establish these boundaries. Patch and internal values are not measured.
- Novelty: first isolated for `GAME-0592`; see [TAXONOMY_CHANGE_338](../../research/taxonomy-changes/TAXONOMY_CHANGE_338.md). No external novelty claim.

## CON-843 — Gate an on-road duel by an eligible close approach from behind

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: the moving-world challenge is available only when the selected rival is eligible and the initiating vehicle occupies a qualifying nearby trailing approach. The initiation input outside that window does not start the selected duel.
- Includes: closing behind Timid Challenger and flashing headlights when the first in-road challenge is available.
- Excludes: an arena or menu event chosen without a spatial approach; an opponent automatically engaging on sight; a persistent character-attribute check (CON-337); a contest begun by any passing traffic regardless of its current state.
- Parameters: initiator vehicle, rival identity, eligibility state, relative position, challenge range and command
- Evidence: [Tokyo Xtreme Racer decomposition](../games/s-z/tokyo-xtreme-racer.md), TXR-003. Genki and dated 1.0.0 stills establish the scoped released behavior, with corroborating independent play accounts. Exact coefficients are unmeasured.
- Novelty: first isolated for `GAME-0590`; see [TAXONOMY_CHANGE_336](../../research/taxonomy-changes/TAXONOMY_CHANGE_336.md). No external novelty claim.

## CON-842 — Cap concurrent deployed bombs by their owner’s capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: admit a fresh ordinary bomb only if the number of that contestant’s outstanding bombs is below their current concurrent placement capacity; removal frees the occupied capacity.
- Includes: capacity in the Saturn Bomberman Battle Game, including an ordinary bomb pickup admitting additional simultaneous placements.
- Excludes: a stock of irrecoverable consumables; the component that increases capacity; abuse of a bomb’s physical blocking without an owner budget.
- Parameters: owner, already-deployed bomb count, current cap, release of a resolved bomb
- Evidence: [Saturn Bomberman decomposition](../games/s-z/saturn-bomberman.md), SB-003 and SB-005. The English Sega manual and static original-release battle captures establish the scoped rule. Exact timings and internal values are not measured.
- Novelty: first isolated for `GAME-0584`; see [TAXONOMY_CHANGE_330](../../research/taxonomy-changes/TAXONOMY_CHANGE_330.md). No external novelty claim.

## CON-841 — Require overlapping live fixture flames at a route gate

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: A route gate evaluates a declared set of separately ignitable fixtures. It opens when every required fixture is simultaneously burning. Earlier ignitions that went out cease to satisfy the gate, so sequential actions must still overlap in their effects.
- Includes: All four cellar pillars must be lit together to open the final passage in Joe the Hero Stage 2.
- Excludes: Counting ever-lit fixtures; keeping a plate continuously occupied; a single torch ignition; changing the source of the fire.
- Parameters: Required fixture set, independent ignition windows, expiry and gate evaluation.
- Evidence: [Viewtiful Joe decomposition](../games/s-z/viewtiful-joe.md), VJ-008. Capcom’s GameCube manual and corroborating route evidence establish the conditional transition. Exact timings and internal values are not measured.
- Novelty: first isolated for `GAME-0580`; see [TAXONOMY_CHANGE_326](../../research/taxonomy-changes/TAXONOMY_CHANGE_326.md). No external novelty claim.

## CON-840 — Require an onboard place for every current passenger before departure

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: The departure confirmation is available after every passenger in the current waiting wave is assigned a legal onboard seat or standing spot. Existing riders occupy places, and unresolved personal preferences do not forbid departure.
- Includes: Barcelona Level 4 makes Confirm available for a fully placed bus even while complaints remain.
- Excludes: Require all seats to be occupied; reject every unhappy arrangement; settle the quality score; select which passengers ride.
- Parameters: Current waiting roster, boardable places, retained passengers, confirmation and visible unmet preferences.
- Evidence: [Is This Seat Taken? decomposition](../games/g-l/is-this-seat-taken.md), ST-005. The developer’s stated placement and satisfaction rules, Android stills and the documented four-stop solution establish this transition. Exact event order within an animation is unmeasured.
- Novelty: first isolated for `GAME-0579`; see [TAXONOMY_CHANGE_325](../../research/taxonomy-changes/TAXONOMY_CHANGE_325.md). No external novelty claim.

## CON-839 — A requested remedy needs the exact item and the recipient’s recoverable case

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: To settle a threatened patient’s remedy request, the carried object must match the required treatment while the patient is still in a recoverable state in the current world iteration.
- Includes: Lucretia can use the Silphium Resin to save Iulia while the poisoning can still be treated. Retaining the item alone does not treat her.
- Excludes: Handing over any item of the same category, restoring a patient merely by possessing the cure or assuming that the treatment persists through all subsequent resets.
- Parameters: Treatment identity, holder, authorised recipient, patient state and intervention opportunity.
- Evidence: [The Forgotten City decomposition](../games/s-z/the-forgotten-city.md), TFC-003, TFC-007. Creator interviews and independently documented title-release play establish the scoped transitions. Console build limits are qualified in the game record.
- Novelty: first isolated for `GAME-0576`; see [TAXONOMY_CHANGE_322](../../research/taxonomy-changes/TAXONOMY_CHANGE_322.md). No external novelty claim.

## CON-838 — Limit ordinary card commitments per activation independently of their costs

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: Limit the current actor to a fixed number of ordinary card commitments in its ordinary activation. Each commitment spends one slot irrespective of its numeric Cost. The ordinary allocation renews at the actor’s next activation.
- Includes: Snake’s ordinary turn starts at REST 2/2. A costly attack and a cheap move consume one slot each, and a voluntary End can leave slots unused.
- Excludes: One attack plus an independent movement allowance, one action for every unit of energy, and specialised cards that explicitly increase the ordinary allowance.
- Parameters: Current actor, per-turn slot cap, spent and remaining slots, optional early End.
- Evidence: [Metal Gear Acid decomposition](../games/m-r/metal-gear-acid.md), MGA-003, MGA-004. The original manual and launch-period PSP play accounts establish the scoped transitions. Region and runtime limits are qualified in the game record.
- Novelty: first isolated for `GAME-0575`; see [TAXONOMY_CHANGE_321](../../research/taxonomy-changes/TAXONOMY_CHANGE_321.md). No external novelty claim.

## CON-837 — A reply fragment counts only at its compatible position in the current silhouette

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: A placement contributes to the current reply only where the fragment fits its compatible unfilled location in the authored target. Completion requires all current fragments to form the whole outline together.
- Includes: Set a curved speech fragment in the region of Florence’s balloon that matches its edges, then fill the rest.
- Excludes: Matching speech by text or topic, using any part to spend a scalar quota, collecting parts from prior scenes or accepting an unfinished outline as a reply.
- Parameters: Current target contour, fragment geometry, accepted pose, unfilled area and complete coverage.
- Evidence: [Florence decomposition](../games/a-f/florence.md), FLO-002, FLO-003. Launch-period touch accounts and attributed chapter walkthroughs establish the scoped transitions. Later figure analysis and original-runtime limits are qualified in the game record.
- Novelty: first isolated for `GAME-0574`; see [TAXONOMY_CHANGE_320](../../research/taxonomy-changes/TAXONOMY_CHANGE_320.md). No external novelty claim.

## CON-836 — A room tile requires unlocked type, claimed floor and available gold

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: A functional room tile may be built only when its type is currently available, its target is suitable unbuilt claimed floor and the Keeper can pay that tile price.
- Includes: Build a Treasure Room, Lair or Hatchery tile on dry claimed land in Eversmile.
- Excludes: Painting neutral territory, merely marking rock to dig, an unpaid abstract room label or paying to provision an existing room.
- Parameters: Room type availability, floor ownership and suitability, occupancy and per-tile gold price.
- Evidence: [Dungeon Keeper decomposition](../games/a-f/dungeon-keeper.md), DKE-002, DKE-003. The PC CD-ROM manual and attributed full-campaign play accounts establish the scoped transitions. Exact script constants from secondary sources are qualified in the game record.
- Novelty: first isolated for `GAME-0573`; see [TAXONOMY_CHANGE_319](../../research/taxonomy-changes/TAXONOMY_CHANGE_319.md). No external novelty claim.

## CON-835 — Two distinct weapon-card types and three copies of a type may be held

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: The held ordinary card inventory permits at most two distinct types at once, each with at most three held copies. Copies retain their shared card type for capacity accounting. The reusable base weapon is outside this ordinary-card capacity.
- Includes: Neon White’s carried weapon-card types and per-type stacks, including the Elevate copies acquired along the route.
- Excludes: Three total slots shared across all types, a reserve-ammunition limit, or a deck construction rule applied before the stage.
- Parameters: Distinct type count, copies per type, active type and base weapon exception.
- Evidence: [Neon White decomposition](../games/m-r/neon-white.md), NW-004. Director descriptions and contemporary Switch and stage accounts support the scoped transitions. The specific demon count uses the attributed later stage inventory.
- Novelty: first isolated for `GAME-0572`; see [TAXONOMY_CHANGE_318](../../research/taxonomy-changes/TAXONOMY_CHANGE_318.md). No external novelty claim.

## CON-834 — Require inducted home population to unlock an expedition gate

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: An unopened expedition entrance becomes eligible only when the persistent home has the displayed minimum number of inducted residents. Pending rescues are not inducted labour and are not counted toward this precondition.
- Includes: The first Darkwood gate shows a one-follower requirement, met after the first settlement induction in Cult of the Lamb.
- Excludes: Taking the required residents on the expedition; consuming a counted follower to pay the gate; checking whether the arriving player can defeat the boss; unlocking every region with one follower.
- Parameters: Gate identity, displayed minimum, inducted roster and first-open state.
- Evidence: [Cult of the Lamb decomposition](../games/a-f/cult-of-the-lamb.md), CL-002. Developer material and 2022 play accounts support this scoped launch rule. Exact PS5 package and coefficients were not established.
- Novelty: first isolated for `GAME-0570`; see [TAXONOMY_CHANGE_316](../../research/taxonomy-changes/TAXONOMY_CHANGE_316.md). No external novelty claim.

## CON-833 — Spend a physical gun’s finite unreloadable shots without consuming its prop utility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: A held physical firearm can emit its next shot only while its own remaining supply permits it. This scoped rule offers neither an ammunition refill pickup nor a manual reload; exhaustion disables further shooting from that gun but leaves the same physical object eligible for holding, blocking or throwing.
- Includes: Original SUPERHOT VR ordinary campaign guns, replaced by taking another physical weapon rather than replenishing an abstract compatible reserve.
- Excludes: A magazine-plus-reserve reload loop; ammunition drops; an empty gun vanishing or automatically becoming incapable of blocking; exact undocumented shot capacities.
- Parameters: Physical gun, remaining supply, trigger request, last shot, empty state, replacement and retained prop uses.
- Evidence: [SUPERHOT VR decomposition](../games/s-z/superhot-vr.md), SHV-005. Official Quest launch material, developer statements and qualified released-version accounts support the common rules; no native Quest binary, exact time floor or recovery coefficient was measured.
- Novelty: first isolated for `GAME-0567`; see [TAXONOMY_CHANGE_313](../../research/taxonomy-changes/TAXONOMY_CHANGE_313.md). No external novelty claim.

## CON-832 — Gate pre-battle gadget overcharge by its unlock, water and local station

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: A primary gadget’s manual overcharge is legal only after its enabling upgrade, at its reachable local station, outside the active assault and with the declared water payment available. Buying the enabling node does not itself activate the coming-wave enhancement.
- Includes: The original Dome Keeper Shield overcharge is requested at the left-side generator between attacks after buying its node; the launch-day developer-acknowledged explanation specifies one water per activation.
- Excludes: Paying water merely to run the basic shield; activating the ordinary laser at its weapon console; assuming a post-2024 overcharge rule or automatic overcharge supplement; activation while the assault is active.
- Parameters: Primary gadget, enabling node, keeper reach, station, active phase, water bank, accepted payment and overcharge state.
- Evidence: [Dome Keeper decomposition](../games/a-f/dome-keeper.md), DK-008. No direct play, executable checksum or frame-perfect native reproduction is claimed; the launch-era source and observation limits remain in the game record.
- Novelty: first isolated for `GAME-0565`; see [TAXONOMY_CHANGE_311](../../research/taxonomy-changes/TAXONOMY_CHANGE_311.md). No external novelty claim.

## CON-831 — Require the keeper to occupy dome weapon control for manual defence

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: Manual aim and fire require the keeper to enter the reachable dome weapon station; while the station owns weapon input, the keeper cannot simultaneously navigate and mine elsewhere. Leaving control returns personal movement rather than making the starting laser autonomous.
- Includes: Dome Keeper requires returning from the shaft and selecting battle control at the dome console before manually sweeping the laser.
- Excludes: A remotely commanded autonomous turret; two separately present operators; physically mining and manually firing the dome weapon at the same time; substituting later cooperative control.
- Parameters: Keeper position, station reach, console choice, occupied weapon control, legal input set and exit event.
- Evidence: [Dome Keeper decomposition](../games/a-f/dome-keeper.md), DK-006. No direct play, executable checksum or frame-perfect native reproduction is claimed; the launch-era source and observation limits remain in the game record.
- Novelty: first isolated for `GAME-0565`; see [TAXONOMY_CHANGE_311](../../research/taxonomy-changes/TAXONOMY_CHANGE_311.md). No external novelty claim.

## CON-830 — Terminate the attempt when the defended dome loses all integrity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: The protected dome must remain above its destruction threshold; exhausting its integrity ends the attempt even when the keeper is still elsewhere in the mine. A healthy or unthreatened operator does not substitute for the survival of the defended structure.
- Includes: Dome Keeper can be lost while an overloaded keeper is returning with unbanked resources; the dome, not an independent miner-health bar, owns this terminal boundary.
- Excludes: A living controlled actor’s personal health ending a multi-node route; a recoverable spare-life stock; treating each small shield hit as immediate defeat; end-of-run relic victory.
- Parameters: Defended dome, current integrity, destruction threshold, shield interception, eligible repair and terminal event.
- Evidence: [Dome Keeper decomposition](../games/a-f/dome-keeper.md), DK-007. No direct play, executable checksum or frame-perfect native reproduction is claimed; the launch-era source and observation limits remain in the game record.
- Novelty: first isolated for `GAME-0565`; see [TAXONOMY_CHANGE_311](../../research/taxonomy-changes/TAXONOMY_CHANGE_311.md). No external novelty claim.

## CON-829 — Prevent voluntary court relocation while holding the contest disc

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: Holding the contest disc disables ordinary voluntary locomotion until the disc is released; directional input selects delivery orientation instead. This restriction does not guarantee immunity to forced displacement caused by the incoming reception.
- Includes: Windjammers requires the current holder to throw from the receiving location instead of carrying the disc toward the net, while a powerful catch can still push that holder backwards.
- Excludes: Basketball dribbling; movement slowed only by weight or fatigue; treating the holder as physically immovable under all effects; stopping the match clock while aiming.
- Parameters: Held possession, movement availability, aiming interpretation, release, receiving position and forced-displacement exception.
- Evidence: [Windjammers decomposition](../games/s-z/windjammers.md), WJ-002, WJ-003. No native MVS execution, exact timing windows, threshold-margin rule or complete per-frame contact audit is claimed; source limits remain in the game record.
- Novelty: first isolated for `GAME-0564`; see [TAXONOMY_CHANGE_310](../../research/taxonomy-changes/TAXONOMY_CHANGE_310.md). No external novelty claim.

## CON-828 — Confine each disc athlete to its own half while the shared disc can cross the net

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: Each athlete’s legal locomotion remains inside its assigned half of the bounded court, while the shared disc may cross the separating net and interact with the court’s declared rebound walls and scored end boundaries. A player cannot follow the disc into the rival’s half to seize it there.
- Includes: Windjammers Beach keeps player one on the left and player two on the right; upper/lower walls rebound the disc and left/right ends contain scoring sections.
- Excludes: Football touchlines with throw-ins, unrestricted shared-floor melee, mandatory alternating movement turns or allowing an athlete to run through the center net.
- Parameters: Side assignment, half bounds, center separation, athlete clearance, disc traversal, rebound walls and end zones.
- Evidence: [Windjammers decomposition](../games/s-z/windjammers.md), WJ-002, WJ-003. No native MVS execution, exact timing windows, threshold-margin rule or complete per-frame contact audit is claimed; source limits remain in the game record.
- Novelty: first isolated for `GAME-0564`; see [TAXONOMY_CHANGE_310](../../research/taxonomy-changes/TAXONOMY_CHANGE_310.md). No external novelty claim.

## CON-827 — Orient fixed lock tiles so their dark borders form the required digit glyphs

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: The embedded lock accepts only an orientation arrangement in which the addressed fixed-position blocks’ dark border segments form the required ordered digit glyphs. A verbally equivalent numeral is insufficient when its segment placement does not match the accepted glyph form; blocks are rotated locally rather than freely rearranged into a new board.
- Includes: The reception cabinet’s clue yields the current letter’s adjacent year, and the block lock must actually draw those four digits; a left-sided imitation of a right-sided 1 can fail.
- Excludes: Merely entering a numeric value on an ordinary keypad; permuting whole blocks between positions; an articulated carried key; arbitrary artistic resemblance; claiming every hand-drawn alternative representation is accepted.
- Parameters: Fixed block positions, local orientations, dark segments, ordered digit glyphs, clue-derived target and accepted glyph convention.
- Evidence: [Lorelei and the Laser Eyes decomposition](../games/g-l/lorelei-and-the-laser-eyes.md), LLE-004. No native Switch execution, exact RNG seed, calculator precision or complete save-field audit is claimed; source limits remain in the game record.
- Novelty: first isolated for `GAME-0563`; see [TAXONOMY_CHANGE_309](../../research/taxonomy-changes/TAXONOMY_CHANGE_309.md). No external novelty claim.

## CON-826 — Choose one candidate from each independent number selector to meet an exact sum

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: A local mechanism accepts the current choice only when one value from each of its independently selectable finite number banks contributes to an exact displayed target sum. Choices remain revisable before confirmation; there is no requirement that the selected values be distinct or that they satisfy other overlapping line equations.
- Includes: The gatehouse cabinet’s three number selectors must contribute a total of 2014 before its confirmation opens the garden gate; the current run’s numbers must be read rather than copied from an unrelated guide example.
- Excludes: Keen arithmetic cages with shared all-different grid assignments; intersecting line-sum constraints; matching a prewritten four-digit passcode; a score summed after an already valid move; requiring every candidate in each bank to be used.
- Parameters: Independent banks, one selected candidate per bank, displayed values, target total, revision, confirmation and success predicate.
- Evidence: [Lorelei and the Laser Eyes decomposition](../games/g-l/lorelei-and-the-laser-eyes.md), LLE-003. No native Switch execution, exact RNG seed, calculator precision or complete save-field audit is claimed; source limits remain in the game record.
- Novelty: first isolated for `GAME-0563`; see [TAXONOMY_CHANGE_309](../../research/taxonomy-changes/TAXONOMY_CHANGE_309.md). No external novelty claim.

## CON-825 — Retain at most two independently selectable weapon components with duplicate types allowed

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The current weapon inventory admits no more than two component entries; the same base type may occupy both, and a new claimed weapon must use a vacant entry or replace existing ownership according to the current selection instead of creating a third carried channel.
- Includes: Gunstar may carry two Fire entries or Force plus Fire, but cannot add Chaser as a third simultaneously retained component.
- Excludes: One entry per weapon-wheel class with finite ammunition; ingredients consumed by composition; one weapon of each type allowed only once; two human players required.
- Parameters: Capacity, component types, vacant entry, active single or combined selection and replacement.
- Evidence: [Gunstar Heroes decomposition](../games/g-l/gunstar-heroes.md), GH-003. No native Genesis execution, exact damage, recovery timing or saved fields are claimed; source limits remain in the game record.
- Novelty: first isolated for `GAME-0560`; see [TAXONOMY_CHANGE_306](../../research/taxonomy-changes/TAXONOMY_CHANGE_306.md). No external novelty claim.

## CON-824 — Limit tracked scenery handling to authored targets and their motion envelopes

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Reader manipulation accepts a scenery target only when its authored interactive region is addressed by an eligible tracked grip, and the accepted target remains bounded by its own permitted motion. Unmarked terrain does not become movable merely because Quill needs a path.
- Includes: Marked Clearing stones move through their authored travel, the gate accepts its pull and the wheel accepts its specific braking grip; nearby walls and village buildings are not freely lifted.
- Excludes: Gravity Gun mass and loose-physics trace permissions; a ragdoll’s body-leverage grip; a rule that the Reader may pick up Quill and carry her over every gap; exact hardware tracking tolerances.
- Parameters: Target flags, addressed region, tracked grip, permitted motion and fixed blocking geometry.
- Evidence: [Moss decomposition](../games/m-r/moss.md), MOS-002, MOS-003, MOS-005. Native tracking, exact rates and field-by-field checkpoint persistence are not reproduced; source limits remain in the game record.
- Novelty: first isolated for `GAME-0558`; see [TAXONOMY_CHANGE_304](../../research/taxonomy-changes/TAXONOMY_CHANGE_304.md). No external novelty claim.

## CON-823 — A purification activation requires current external light rather than stored ammunition

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The declared purification device cannot start its ordinary purification while the physical solar sensor reports zero light; a full portable weapon reserve or stored station charge does not satisfy that independent live-input predicate.
- Includes: Fog Castle’s first Pile Driver refusing ordinary start at zero Solar Gauge.
- Excludes: Claiming all dungeon movement needs sunlight; a weapon battery alone funding purification; the final battle’s separately documented exception; an exact zero-light mid-phase escape sequence not measured in the scoped target.
- Parameters: Purification device, current sensor input, positive-light threshold and independent stored energy.
- Evidence: [Boktai decomposition](../games/a-f/boktai-the-sun-is-in-your-hand.md), BOK-002, BOK-007. Native sensor, exact coefficients and field-by-field persistence are not reproduced; source limits remain in the game record.
- Novelty: first isolated for `GAME-0557`; see [TAXONOMY_CHANGE_303](../../research/taxonomy-changes/TAXONOMY_CHANGE_303.md). No external novelty claim.

## CON-822 — An attached dragged burden blocks running and attacks until release

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: While the actor maintains a close held drag connection to the declared world burden, running and ordinary attacks are unavailable; releasing the command or taking a qualifying hit drops the burden back into the world and restores unattached action eligibility.
- Includes: The Fog Castle coffin dragged with held A and the Control Pad.
- Excludes: A treasure held aloft with sidearm access; an unconscious person on the shoulder; passive backpack encumbrance; deleting the burden on release.
- Parameters: Burden, adjacent grip, held command, movement, blocked attack, incoming hit and drop.
- Evidence: [Boktai decomposition](../games/a-f/boktai-the-sun-is-in-your-hand.md), BOK-006. Native sensor, exact coefficients and field-by-field persistence are not reproduced; source limits remain in the game record.
- Novelty: first isolated for `GAME-0557`; see [TAXONOMY_CHANGE_303](../../research/taxonomy-changes/TAXONOMY_CHANGE_303.md). No external novelty claim.

## CON-821 — Require the current botanical request’s accepted specimen identity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A pending recipient is satisfied only by a specimen accepted by that request’s authored identity predicate. A similar silhouette, a player-written name or possession of a relevant reference page is insufficient; the next ordinary visitor remains gated by resolution of the current script.
- Includes: Faye’s request still needs the actual Forest Camphry, while Nora’s mushroom is Wandering Bue even if another pot is labelled with that name.
- Excludes: A time-limited restaurant wait; exact transcription of a specimen label; a requirement to consume the entire unique plant; later story branches that explicitly accept alternative plants.
- Parameters: Pending recipient, specimen identity, request predicate, label independence and next-visitor gate.
- Evidence: [Strange Horticulture decomposition](../games/s-z/strange-horticulture.md), SH-002, SH-003, SH-004.
- Novelty: first isolated for `GAME-0554`; see [TAXONOMY_CHANGE_300](../../research/taxonomy-changes/TAXONOMY_CHANGE_300.md).

## CON-820 — Bind innate traversal and tool verbs to the current persistent actor identity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A directly controlled member may execute only the innate movement and equipment verbs assigned to that persistent actor. Switching control changes which fixed verb set is available without moving the other bodies or transferring their abilities; shared consumable permissions remain separate.
- Includes: Only Erik has the ordinary jump and running wall ram, Baleog has the sword/bow, and Olaf has the two shield orientations in the declared Lost Vikings level.
- Excludes: Assigning a new role to a Lemming; a human communication role; borrowing another member’s jump through an item transfer; an acquired metroidvania capability gate; claiming that only one member can use every consumable.
- Parameters: Persistent actor identity, innate verb set, selected actor, fixed tool, legal input, retained other bodies and consumable exception.
- Evidence: [The Lost Vikings decomposition](../games/s-z/the-lost-vikings.md), LV-002, LV-003.
- Novelty: first isolated for `GAME-0553`; see [TAXONOMY_CHANGE_299](../../research/taxonomy-changes/TAXONOMY_CHANGE_299.md).

## CON-819 — Bound connected climbing reach by finite available rope payout

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A connected climbing route cannot extend beyond the available safety-line payout from its effective anchor. Reeling, returning to support or establishing a new legal attachment must change the tether geometry before further out-of-range movement becomes possible.
- Includes: Jusant’s finite rope while climbing, descending and choosing a wall swing.
- Excludes: A universal numeric rope length; unrestricted flight; accepting an unreachable anchor; stamina capacity by itself; ordinary terrain collision without a tether.
- Parameters: Effective anchor, connected line, current and maximum payout, body position, reel command and reattachment.
- Evidence: [Jusant decomposition](../games/g-l/jusant.md), JUS-005.
- Novelty: first isolated for `GAME-0552`; see [TAXONOMY_CHANGE_298](../../research/taxonomy-changes/TAXONOMY_CHANGE_298.md).

## CON-818 — Gate each next qualifying race by its preceding classified place

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The next race in an authored qualifying sequence is available only after the immediately preceding race is completed within its declared qualifying-place set before its failure deadline. An excellent earlier result cannot compensate for a later nonqualifying finish.
- Includes: Each first-heat R4 race requires third or better before the next race or stage is released.
- Excludes: A cumulative-points cup that can absorb one poor result; a first-place-only rule for every race; success from elapsed time alone; an accumulated generic progression currency.
- Parameters: Ordered race index, valid finish, accepted places, deadline, retry eligibility and successor availability.
- Evidence: [Ridge Racer Type 4 decomposition](../games/m-r/ridge-racer-type-4.md), RR4-004.
- Novelty: first isolated for `GAME-0551`; see [TAXONOMY_CHANGE_297](../../research/taxonomy-changes/TAXONOMY_CHANGE_297.md).

## CON-817 — Confine ordinary locomotion to the current connected inner boundary

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Ordinary directional travel may place the controlled body only along the current arena’s connected inner surface. The open interior is not a freely walkable movement plane; crossing it needs the declared dash traversal and a valid landing boundary.
- Includes: Roto Force’s left/right movement follows the square or nest rim, while an aimed dash crosses to another inner wall.
- Excludes: Free twin-stick movement anywhere in the arena, permanently flying through the interior, walking through a solid obstacle, and treating a following camera rotation as a new traversable surface.
- Parameters: Current arena, connected boundary, accepted foothold, ordinary travel, dash crossing, landing and blocked surface.
- Evidence: [Roto Force decomposition](../games/m-r/roto-force.md), RF-002.
- Novelty: first isolated for `GAME-0549`; see [TAXONOMY_CHANGE_296](../../research/taxonomy-changes/TAXONOMY_CHANGE_296.md).

## CON-816 — Require a local deactivated eligible body for ordinary occupation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Ordinary processor takeover is permitted only for an eligible deactivated body within the local occupation boundary. A living visible animal is not a valid replacement merely because the transfer control is pressed; leaving without a close replacement can instead expose the processor.
- Includes: Deactivate a Smashing Start sheep with the dog before R can occupy it. Exact native distance and transfer grace remain unmeasured.
- Excludes: Any living or visible actor as an unconditional target, a remote consciousness beam, cosmetic transformation without a target shell and inferring exact range from inactive reconstruction code.
- Parameters: Processor state, target species, deactivation, local distance, transfer control, exposed fallback and excluded host classes.
- Evidence: [Space Station Silicon Valley decomposition](../games/s-z/space-station-silicon-valley.md), SSV-002, SSV-003.
- Novelty: first isolated for `GAME-0548`; see [TAXONOMY_CHANGE_295](../../research/taxonomy-changes/TAXONOMY_CHANGE_295.md).

## CON-815 — Require the selected enabling control for tracked putter contact

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: With a hold-to-enable putter setting selected, the club head can affect the ball only while the designated activating control is held. Passing a disabled head through the ball is rehearsal rather than a committed stroke.
- Includes: With Grip to Putt on, current Quest support instructs the player to hold the trigger to activate the Walkabout Mini Golf putter head.
- Excludes: A button-release launch, charging a strength meter, a finite stock cost and assuming that every historical controller uses the same physical button.
- Parameters: Selected setting, enabled state, designated control, held interval, contact and rehearsal.
- Evidence: [Walkabout Mini Golf decomposition](../games/s-z/walkabout-mini-golf.md), WMG-002.
- Novelty: first isolated for `GAME-0547`; see [TAXONOMY_CHANGE_294](../../research/taxonomy-changes/TAXONOMY_CHANGE_294.md).

## CON-814 — Require separate location registration before archive selection

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The player must register a location in a separate catalogue before the address composer offers it as a selectable location. Knowing the code does not itself make the location selectable.
- Includes: Enter QU on the Display so Quail Lane becomes available in the machine’s location selector.
- Excludes: Revealing a map label on sight, submitting the final scene address and automatically including every location mentioned by a transcript.
- Parameters: Registration field, eligible location codes and the separate selector.
- Evidence: [The Incident at Galley House decomposition](../games/s-z/the-incident-at-galley-house.md), IGH-002, IGH-003, IGH-006.
- Novelty: first isolated for `GAME-0541`; see [TAXONOMY_CHANGE_288](../../research/taxonomy-changes/TAXONOMY_CHANGE_288.md).

## CON-813 — Allow only one newly assigned allied command in each turn column

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The draft reserves an eligible time slot when a player command is placed there. The same slot cannot be chosen by another allied actor, regardless of remaining command supply.
- Includes: After putting Vyse’s fire in the opening, assign Drachma’s next command to another available column.
- Excludes: One command per actor without a separate time-slot capacity, automatic initiative collisions, or a claim about when prior projectiles may arrive.
- Parameters: Current-turn columns, ownership by one drafted command, actor availability and occupied-slot rejection.
- Evidence: [Skies of Arcadia decomposition](../games/s-z/skies-of-arcadia.md), SOA-002.
- Novelty: first isolated for `GAME-0535`; see [TAXONOMY_CHANGE_282](../../research/taxonomy-changes/TAXONOMY_CHANGE_282.md).

## CON-812 — Restrict a carried access aid to indicated valid placement sites

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A portable access aid can be carried separately from use. It can be set into its usable position only at a site the task accepts for that aid and exposes as eligible.
- Includes: Carry the ladder to an indicated Removals Van placement site and use the resulting height to reach the roof.
- Excludes: Freely dropping a prop anywhere onto a solid surface, moving the player up a permanent ladder, or snapping decorative furniture to a general grid.
- Parameters: Aid type, carrying state, eligible site, placement cue and access angle.
- Evidence: [PowerWash Simulator 2 decomposition](../games/m-r/powerwash-simulator-2.md), PW2-004.
- Novelty: first isolated for `GAME-0534`; see [TAXONOMY_CHANGE_281](../../research/taxonomy-changes/TAXONOMY_CHANGE_281.md).

## CON-811 — Limit host transfer to an eligible core within range of the presently occupied core

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A host transfer is legal only if its destination has a possessable core within the current host’s local transfer radius. Intermediate hosts and motion can change the next reachable set.
- Includes: Move from the extended ladder to the streetlamp and ball before selecting the claw rather than trying to leap directly from the bicycle.
- Excludes: Free flight, movement to a non-core point, or unrestricted teleportation to any object presently visible.
- Parameters: Occupied core, target permission, current distance and intermediate hosts.
- Evidence: [Ghost Trick decomposition](../games/g-l/ghost-trick-phantom-detective.md), GT-003, GT-005, GT-007.
- Novelty: first isolated for `GAME-0533`; see [TAXONOMY_CHANGE_280](../../research/taxonomy-changes/TAXONOMY_CHANGE_280.md).

## CON-810 — Require a held vessel and a live flow window for fixture intake

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The local collection action requires both a compatible held vessel and an active temporary flow. The local actuator can start flow only while its remote supply is enabled.
- Includes: Bring the Hall beaker, start the fed floor pedal and collect before water stops flowing.
- Excludes: Having only the beaker, an unsupplied floor control, an already expired flow or unlimited fluid collection from a static source.
- Parameters: Held vessel, remote source flag, local actuator, flow interval and accepted intake.
- Evidence: [The Neverhood decomposition](../games/s-z/the-neverhood.md), NH-006.
- Novelty: first isolated for `GAME-0528`; see [TAXONOMY_CHANGE_275](../../research/taxonomy-changes/TAXONOMY_CHANGE_275.md).

## CON-809 — Require a positive charge stock and cap a base held blast’s spend

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: An ability needs at least one stored charge to start. The completed base blast draws on the charges available at detonation, up to its style cap. No exact interrupt or miss accounting follows from the successful-spend rule.
- Includes: Start the base Qi Blast with positive Qi and spend no more than three available charges when it completes.
- Excludes: An ability with one fixed cost regardless of stock, a zero-charge ordinary slash, or a later spell style allowing a different spend.
- Parameters: Current stock, eligibility minimum, style cap, completion and spend.
- Evidence: [Nine Sols decomposition](../games/m-r/nine-sols.md), NS-005.
- Novelty: first isolated for `GAME-0527`; see [TAXONOMY_CHANGE_274](../../research/taxonomy-changes/TAXONOMY_CHANGE_274.md).

## CON-808 — Restrict targetable perspective by the current flight phase

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: A prescribed flight exposes targets within the current phase’s allowed aiming panorama. The player may reorient the view within that envelope without controlling the body’s path or using camera motion to dodge a collision.
- Includes: Aim within the smaller corridor view in Rez and use the wider view during the firewall phase.
- Excludes: Quarter-turn sector steps, camera distance alone, or direct lateral placement of the player body.
- Parameters: Flight phase, orientation envelope, current view, target access and fixed body route.
- Evidence: [Rez decomposition](../games/m-r/rez.md), RZ-002.
- Novelty: first isolated for `GAME-0526`; see [TAXONOMY_CHANGE_273](../../research/taxonomy-changes/TAXONOMY_CHANGE_273.md).

## CON-807 — Require road continuity and reachable storage for site logistics

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: An eligible production site must join the settlement road network and have a reachable inventory depot within its permitted road reach. Network membership does not by itself guarantee practical storage reach. A trading post can serve as the depot.
- Includes: Connect a Spinner to the port network and secure a warehouse within the highlighted road reach.
- Excludes: A global stockpile with no transport path, a straight-line service aura or the absence of labour or input stock.
- Parameters: Site attachment, founded network, path reach, local depot and stock exchange.
- Evidence: [Anno 117: Pax Romana decomposition](../games/a-f/anno-117-pax-romana.md), A117-002, A117-003.
- Novelty: first isolated for `GAME-0525`; see [TAXONOMY_CHANGE_272](../../research/taxonomy-changes/TAXONOMY_CHANGE_272.md).

## CON-806 — Admit oblique corner frontage as a valid road attachment

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A supported diagonal road can attach to a building at an eligible corner angle as well as ordinary edge contacts. Apparent adjacency at a corner does not give the same connection when the required orientation is absent.
- Includes: Attach a Latium building by a 45-degree corner link and observe its live connector.
- Excludes: Allowing every geometric corner touch, connecting two road lanes across elevations, or drawing a purely decorative path.
- Parameters: Grid, footprint corner, allowed road heading and network adjacency.
- Evidence: [Anno 117: Pax Romana decomposition](../games/a-f/anno-117-pax-romana.md), A117-009.
- Novelty: first isolated for `GAME-0525`; see [TAXONOMY_CHANGE_272](../../research/taxonomy-changes/TAXONOMY_CHANGE_272.md).

## CON-805 — Require each independent need category before residence conversion

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The residence upgrade checks a minimum supply value within every declared need category and requires the construction material for commitment. Eligible supplies can substitute within a category but its excess cannot satisfy another category.
- Includes: Supply sardines or porridge for Food, a Market or Tavern for Public Service, and tunics or a hat for Fashion when advancing Liberti housing.
- Excludes: An all-goods checklist, a single aggregate welfare threshold, or automatically advancing when any one category alone is ready.
- Parameters: Residence tier, categories, per-need weights, minima, material cost and commitment.
- Evidence: [Anno 117: Pax Romana decomposition](../games/a-f/anno-117-pax-romana.md), A117-004, A117-005, A117-008.
- Novelty: first isolated for `GAME-0525`; see [TAXONOMY_CHANGE_272](../../research/taxonomy-changes/TAXONOMY_CHANGE_272.md).

## CON-804 — Require return inside the race perimeter before a local grace counter expires

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Crossing the declared outer boundary starts a live grace countdown. Re-entering in time permits the active attempt to continue. Expiry retires the driver independently of route-miss accumulation.
- Includes: Come back inside the pink course markers within the Course Out five-count window.
- Excludes: Instant invalidation on leaving the route, a reset to last checkpoint, or the overall race or stunt timer.
- Parameters: Outer boundary, exit, current grace, re-entry and retirement.
- Evidence: [Wave Race 64 decomposition](../games/s-z/wave-race-64.md), WR-006.
- Novelty: first isolated for `GAME-0524`; see [TAXONOMY_CHANGE_271](../../research/taxonomy-changes/TAXONOMY_CHANGE_271.md).

## CON-803 — Disqualify on a race-wide ceiling of missed directional markers

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: Every counted missed or wrong-side route marker consumes the same finite race allowance. Correct passes and lap changes leave the miss total intact. Reaching the ceiling disqualifies.
- Includes: Miss a fifth buoy across the three Sunny Beach laps even if accepted passes intervened.
- Excludes: A consecutive-failure streak, a missing hard checkpoint invalidating every finish, or a time limit after leaving the race perimeter.
- Parameters: Route marker, miss event, cumulative total, ceiling and disqualification.
- Evidence: [Wave Race 64 decomposition](../games/s-z/wave-race-64.md), WR-004, WR-005.
- Novelty: first isolated for `GAME-0524`; see [TAXONOMY_CHANGE_271](../../research/taxonomy-changes/TAXONOMY_CHANGE_271.md).

## CON-802 — Limit competing activities to one commitment in each eligible named phase

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: An authored calendar phase offers currently eligible alternatives. Completing a phase-spending activity leaves that phase and rules out competing activities that consume the same occurrence. Free exploration can precede the commitment.
- Includes: Choose one eligible household for the current dinner, ending that dinner phase when the visit is complete.
- Excludes: Per-conversation minute increments without a phase boundary, one universal cooldown, or repeated free actions performed within the phase.
- Parameters: Phase identity, eligibility, alternative set, completion, free actions and cut-off.
- Evidence: [Pentiment decomposition](../games/m-r/pentiment.md), PEN-002, PEN-003, PEN-008.
- Novelty: first isolated for `GAME-0523`; see [TAXONOMY_CHANGE_270](../../research/taxonomy-changes/TAXONOMY_CHANGE_270.md).

## CON-801 — Limit the live loadout to one replaceable held firearm

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The active loadout holds at most one usable firearm instance. Accepting another firearm replaces the current one, without granting a carried reserve gun for immediate switching.
- Includes: Take a suitable weapon drop in Returnal and relinquish the current sidearm slot.
- Excludes: A multigun inventory with only one currently selected, a second weapon stored on a mount, or two firing modes of the same gun counted separately.
- Parameters: Current instance, accepted replacement, capacity and relinquished slot.
- Evidence: [Returnal decomposition](../games/m-r/returnal.md), RET-003.
- Novelty: first isolated for `GAME-0522`; see [TAXONOMY_CHANGE_269](../../research/taxonomy-changes/TAXONOMY_CHANGE_269.md).

## CON-800 — Bound an unfinished hole by its counted-delivery ceiling

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Limited`
- Confidence: `Medium`
- Definition: The rule set has an upper limit on the counted deliveries for an unfinished hole. Reaching the terminal boundary can end the hole without placing the payload in its target.
- Includes: Nintendo documents an unfinished Frisbee Golf hole stopping after excessive counted throws. The exact threshold in the analysed disc edition is unverified.
- Excludes: An optional par rating, a shot clock, or a finite total ammunition inventory.
- Parameters: Hole, counted deliveries, ceiling and unsuccessful settlement.
- Evidence: [Wii Sports Resort decomposition](../games/s-z/wii-sports-resort.md), WSR-008.
- Novelty: first isolated for `GAME-0521`; see [TAXONOMY_CHANGE_268](../../research/taxonomy-changes/TAXONOMY_CHANGE_268.md).

## CON-799 — Cap one carried consumable type independently of other inventory

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: The carried count of an identified consumable type cannot exceed its current cap. Items of another type do not occupy space in that cap.
- Includes: In Animal Well opening play, carry at most three firecrackers even while holding a separate match.
- Excludes: One pool of shared consumable slots, cumulative purchases limited only by money, or a global bound on deployed objects.
- Parameters: Consumable type, current count, type-specific capacity and admitted pickup.
- Evidence: [Animal Well decomposition](../games/a-f/animal-well.md), AW-005, AW-008.
- Novelty: first isolated for `GAME-0520`; see [TAXONOMY_CHANGE_267](../../research/taxonomy-changes/TAXONOMY_CHANGE_267.md).

## CON-798 — Gate scenery handling by fixture, reach and fighter capability

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: A scenery interaction is available only when the fixture is in reach and supports that action for the fighter capability in the current form. One fixture may admit different operations for different fighters.
- Includes: Falcon can swing from a Londo pole. A sufficiently strong fighter can lift the removable prop.
- Excludes: Static decoration, free handling of every object, or a move whose eligibility ignores the arena feature.
- Parameters: Scenery class, interaction range, fighter class or form, admitted operation and availability.
- Evidence: [Power Stone decomposition](../games/m-r/power-stone.md), PS-004.
- Novelty: first isolated for `GAME-0519`; see [TAXONOMY_CHANGE_266](../../research/taxonomy-changes/TAXONOMY_CHANGE_266.md).

## CON-797 — Require a local scenery recipe and vacancy for a small habitat

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: The local arrangement of eligible scenery defines a habitat class through its required objects and spatial relation. A new arrival needs an available recognised site with room for it.
- Includes: Use four joined living tall-grass patches in a two-by-two arrangement and keep the intended new site vacant.
- Excludes: Scattered scenery without a valid pattern, a room boundary alone, or an already occupied site with no free place.
- Parameters: Habitat class, eligible scenery, relative arrangement, recognition and available resident place.
- Evidence: [Pokémon Pokopia decomposition](../games/m-r/pokemon-pokopia.md), PP-002, PP-004, PP-007.
- Novelty: first isolated for `GAME-0518`; see [TAXONOMY_CHANGE_265](../../research/taxonomy-changes/TAXONOMY_CHANGE_265.md).

## CON-796 — Require field use of a designated method as well as clearing the assigned targets

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: An exercise clear requires both exhaustion of its designated group and evidence that an eligible participant used the specified tactical setting during engagement.
- Includes: In the first Homeworld formation drill, attack with a qualifying formation and eliminate the target drones.
- Excludes: Counting the clear regardless of method, choosing a setting without using it, or checking only that a setting is currently selected.
- Parameters: Target group, allowable settings, eligible participants, qualifying engagement and depletion.
- Evidence: [Homeworld decomposition](../games/g-l/homeworld.md), HW-005.
- Novelty: first isolated for `GAME-0517`; see [TAXONOMY_CHANGE_264](../../research/taxonomy-changes/TAXONOMY_CHANGE_264.md).

## CON-795 — Limit ordinary move and attack separately but allow affordable casts

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: One actor’s turn allows at most one ordinary movement and one basic attack in either order. A legal additional ability spends its separate casting resource without consuming either ordinary use, and may be repeated while affordable and otherwise eligible.
- Includes: The ranged cat combines a basic move, a paid Roll and a basic shot. The melee cat can cast Spit twice if it has sufficient mana.
- Excludes: One shared action-point budget, a universal cap of one action of any kind, or free repetition of basic moves and attacks. A scripted training retry is an exception.
- Parameters: Ordinary move use, basic attack use, cast resource, ability cost and eligibility.
- Evidence: [Mewgenics first battle](../games/m-r/mewgenics.md), MG-002/004. Documentary launch-day scope; no direct play or exact binary.
- Novelty: first isolated for `GAME-0514`; see [TAXONOMY_CHANGE_261](../../research/taxonomy-changes/TAXONOMY_CHANGE_261.md). No external novelty claim.

## CON-792 — Taking a worn object from a living owner requires reachable unawareness

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a highlighted transferable object worn by a living autonomous owner may be taken only while the controlled collector is within its interaction reach and that owner remains unaware of the collector; the predicate permits transfer without first defeating or incapacitating the owner.
- Includes: Pickpocketing the well guard’s or upper patrol guard’s worn key before any knockout in the original Bafford route.
- Excludes: CON-335 close neutralisation with a positional incapacitation predicate; taking a loose unowned item; looting an already unconscious body; assuming awareness is irrelevant because the key is highlighted.
- Parameters: Living owner, worn object, collector, highlight, interaction reach, owner awareness and transfer permission.
- Evidence: [Original Bafford Expert decomposition](../games/s-z/thief-the-dark-project.md), TH-006; P1 printed 14-15; P2 well-house guard; S1 well and upper-floor key route. Native executable, coefficients, animal/failure timing and saved-state fidelity remain unverified; documentary qualifications stay explicit.
- Novelty: first isolated for `GAME-0513`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_250`](../../research/taxonomy-changes/TAXONOMY_CHANGE_250.md). No external novelty claim.

## CON-793 — Carrying a body or bulky prop blocks ordinary attacks and other-item use

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: while the controlled actor physically carries an eligible body or bulky prop, ordinary weapon attacks and use of other carried items or fixed fixtures are unavailable; placing or releasing that carried object removes this occupied-carry restriction, rather than merely narrowing two-handed weapon choice.
- Includes: A carried unconscious guard or junk object must be put down before attacking, using a selected key or operating a manor door.
- Excludes: CON-644 a two-handed weapon restriction that still permits a compatible sidearm; ordinary inventory bulk without physical carrying; a carried quest token that leaves both hands and fixture use available.
- Parameters: Actor, carried body or bulky object, occupied carry state, blocked attack, blocked item/fixture use and release.
- Evidence: [Original Bafford Expert decomposition](../games/s-z/thief-the-dark-project.md), TH-007; P1 carrying bodies and junk instructions; S1 body hiding; no controlled native refusal replay. Native executable, coefficients, animal/failure timing and saved-state fidelity remain unverified; documentary qualifications stay explicit.
- Novelty: first isolated for `GAME-0513`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_250`](../../research/taxonomy-changes/TAXONOMY_CHANGE_250.md). No external novelty claim.

## CON-794 — A no-kill mission remains eligible only without prohibited human fatalities

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: ordinary mission success remains eligible only while the attempt has caused no fatality in the mission’s prohibited human actor set, including hostile guards as well as harmless residents; a nonlethal incapacitation does not itself violate this predicate.
- Includes: Expert Lord Bafford’s Manor prohibits killing human guards and servants while allowing the documented blackjack route.
- Excludes: CON-330 protecting designated critical allies while ordinary hostile defeat remains legal; scoring a no-kill bonus after an otherwise valid win; a subjective moral preference; claiming a tested animal exemption or exact instantaneous failure timing.
- Parameters: Mission, prohibited actor set, attributed fatality, retained violation, nonlethal incapacity and success eligibility.
- Evidence: [Original Bafford Expert decomposition](../games/s-z/thief-the-dark-project.md), TH-001/008; P1 Expert fellow-human rule; P2 Expert objective; S1 Expert no-kill sheet. Animal boundary and native failure timing unverified. Native executable, coefficients, animal/failure timing and saved-state fidelity remain unverified; documentary qualifications stay explicit.
- Novelty: first isolated for `GAME-0513`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_250`](../../research/taxonomy-changes/TAXONOMY_CHANGE_250.md). No external novelty claim.

## CON-791 — A designated dark passage requires an available personal visibility source

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Limited`
- Confidence: `Medium`
- Definition: the controlled actor’s traversal into an authored initially dark route is refused until the required personal illumination source is available, even though the passage is geometrically connected; this is a local traversal-admission predicate, not damage from unlit occupancy.
- Includes: Grace cannot initially proceed through the dark route without first acquiring the Room 201 lighter in the care-centre introduction.
- Excludes: CON-497 a general live darkness-survival requirement; darkness merely lowering visibility while passage remains legal; a powered fixed field repelling an enemy; requiring every corridor in the product to be illuminated.
- Parameters: Actor, designated dark route, required personal source, availability, refusal and admitted traversal.
- Evidence: [First Grace care-centre decomposition](../games/m-r/resident-evil-requiem.md), RQ-002; S1/S2 initial lighting and Room 201 route; S3 lighter location; this refusal is a documentary reconstruction, not a controlled native test. Exact native coefficients, installed regional/build parity and controlled save/reload remain unverified. Later community documentation remains qualified corroboration.
- Novelty: first isolated for `GAME-0512`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_249`](../../research/taxonomy-changes/TAXONOMY_CHANGE_249.md). No external novelty claim.

## CON-790 — A collection donation requires an eligible carried identity not already credited to its shared exhibit

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the recipient accepts a selected carried specimen only if its species belongs to the collection and the shared exhibit has not already credited it; previously catching that species personally is neither a substitute for donating it nor a reason to reject its first donation.
- Includes: Blathers accepts the first eligible New Leaf museum fish species and refuses another of the same already donated species.
- Excludes: CON-649 a first-island invitation quota excluding permanent museum collection; a fixed recipe needing simultaneous ingredients; an unlimited fungible-currency donation; a specimen merely known in the encyclopedia.
- Parameters: Recipient, carried specimen, eligible species, shared donated set, first contribution and rejection.
- Evidence: [Original New Leaf fishing decomposition](../games/a-f/animal-crossing-new-leaf.md), NL-007; P1 section 11; S2 duplicate exclusion; R1 1860/1875. Exact native coefficients, installed regional/build parity and controlled save/reload remain unverified. Later community documentation remains qualified corroboration.
- Novelty: first isolated for `GAME-0511`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_248`](../../research/taxonomy-changes/TAXONOMY_CHANGE_248.md). No external novelty claim.

## CON-785 — Limit active deployment to available living officers outside treatment

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the active police element has a bounded number of assignable officer positions, and an actor must remain retained, alive and available outside treatment to occupy an eligible deployment slot; reserve identities do not all enter the mission at once.
- Includes: Ready or Not Commander four AI officer positions accompanying Judge and replacement from the retained reserve roster.
- Excludes: CON-277 captured-creature storage overflow; tactical starting-panel placement; automatically replacing a dead officer with the same identity; making therapy unavailable only cosmetically.
- Parameters: Active cap, mandatory leader, officer identity, life, retained roster, treatment availability and reserve.
- Evidence: [Ready or Not decomposition](../games/m-r/ready-or-not.md), RON-002/014; P1 Commander; P2; R1 180/220/1585/1600/1650. No native execution, exact coefficients, original-launch binary checksum or bug-free implementation is claimed; dated source qualifications remain in the game ledger.
- Novelty: first isolated for `GAME-0508`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_245`](../../research/taxonomy-changes/TAXONOMY_CHANGE_245.md). No external novelty claim.

## CON-786 — Share ammunition and deployable preparation slots under the selected armor budget

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: preparation reallocates one finite armor-dependent slot allowance among primary magazines, sidearm magazines, grenades and tactical deployables, so increasing one allocation displaces capacity for another even though compatible equipped weapon classes remain separate.
- Includes: Ready or Not Edit Slots allocation, recorded eleven-slot heavy setup and thirteen-slot light setup.
- Excludes: CON-262 only checking finite carried ammunition during a life; CON-198 skill/animal/item point purchases; an unlimited recommended loadout; transferring extra gear by a cosmetic armor change.
- Parameters: Armor class, available allowance, category allocation, magazine/utility costs, occupied slots and remaining capacity.
- Evidence: [Ready or Not decomposition](../games/m-r/ready-or-not.md), RON-003; R1 480/680/710; S3 Edit Slots. No native execution, exact coefficients, original-launch binary checksum or bug-free implementation is claimed; dated source qualifications remain in the game ledger.
- Novelty: first isolated for `GAME-0508`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_245`](../../research/taxonomy-changes/TAXONOMY_CHANGE_245.md). No external novelty claim.

## CON-787 — Require eligible contact posture and intact restraint access for physical custody

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a physical police-restraint operation requires a reachable eligible contact state and usable restraint access; a resistant active contact is not arrested merely by requesting it, and the released missing-arm exclusion can make ordinary restraint unavailable.
- Includes: Ready or Not restraint of a compliant kneeling contact and 1.0 refusal to arrest a suspect or civilian missing an arm or arms.
- Excludes: Finite PAYDAY civilian cable-tie stock; continuous muzzle coverage as the sole eligibility rule; equating a corpse report with a living arrest; forcing custody of any distant contact.
- Parameters: Contact, reach, compliance/posture, restraint access, arm state and custody operation.
- Evidence: [Ready or Not decomposition](../games/m-r/ready-or-not.md), RON-007/008; P1 missing-arm restriction; R1 900/1470. No native execution, exact coefficients, original-launch binary checksum or bug-free implementation is claimed; dated source qualifications remain in the game ledger.
- Novelty: first isolated for `GAME-0508`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_245`](../../research/taxonomy-changes/TAXONOMY_CHANGE_245.md). No external novelty claim.

## CON-788 — Gate doorway passage by current aperture, lock and wedge state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: ordinary body passage or door opening is permitted only when the addressed aperture and current lock/blocking state support it; an intact closed or wedged door is not bypassed merely because a camera or projectile can inspect or penetrate beyond it.
- Includes: Ready or Not open/closed, locked/Pick Lock and installed-wedge entry distinctions.
- Excludes: A universal trapped-door claim for the gas station; collecting a fictional key for every door; treating projectile penetration as full body passage; freely teleporting through a blocked doorway.
- Parameters: Aperture, closed/open state, lock, wedge, body clearance, compatible unlocking/removal/breach and traversal.
- Evidence: [Ready or Not decomposition](../games/m-r/ready-or-not.md), RON-009; R1 1000 context commands; P3; S3/S6/S10 wedge qualification. No native execution, exact coefficients, original-launch binary checksum or bug-free implementation is claimed; dated source qualifications remain in the game ledger.
- Novelty: first isolated for `GAME-0508`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_245`](../../research/taxonomy-changes/TAXONOMY_CHANGE_245.md). No external novelty claim.

## CON-789 — Condition tactical irritant protection on the selected compatible headwear

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Limited`
- Confidence: `Medium`
- Definition: protection against a qualifying flash or gas exposure depends on the currently fitted compatible headwear rather than armor bulk alone, making headwear selection relevant to the officer own entry and grenade exposure; exact immunity coefficients are not established.
- Includes: Ready or Not anti-flash goggles and gas-mask preparation alternatives to night vision or ballistic face protection.
- Excludes: Universal immunity to every grenade or gunshot; inferring thermal vision; a cosmetic face-cover choice with no exposure effect; importing later ricin-gas missions into this packet.
- Parameters: Headwear, exposure type, fitted compatibility, affected sensory state and unmeasured protection extent.
- Evidence: [Ready or Not decomposition](../games/m-r/ready-or-not.md), RON-010; R1 710 anti-flash equipment; S3/S6 dated release loadouts; S11 earlier explicit protective intent, no native launch exposure measurement. No native execution, exact coefficients, original-launch binary checksum or bug-free implementation is claimed; dated source qualifications remain in the game ledger.
- Novelty: first isolated for `GAME-0508`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_245`](../../research/taxonomy-changes/TAXONOMY_CHANGE_245.md). No external novelty claim.

## CON-784 — Require completed initial engine warm-up before manual racing boost

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: manual racing boost remains unavailable immediately after the race starts until its declared initial engine warm-up completes; ordinary driving is already available during this warm-up, so waiting for boost readiness is not waiting for the starting grid to release movement.
- Includes: Original MotorStorm initial Boost warm-up, including the recorded moving car with a remaining charging count.
- Excludes: CON-689 unlocking F-Zero GX boost only after the first lap; a fuel debit; a per-use spell cooldown; prohibiting all vehicle movement until the race countdown ends.
- Parameters: Race start, initial warm-up state, remaining readiness indication, movement availability and boost legality.
- Evidence: [MotorStorm decomposition](../games/m-r/motorstorm.md), MS-004; P1 printed pp. 12–13; R1 290 shows moving race at 00:01.00 with CHARGING 09. No native execution, exact coefficients, captured patch/region or cross-save terrain history is claimed; documentary qualifications remain in the game ledger.
- Novelty: first isolated for `GAME-0507`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_244`](../../research/taxonomy-changes/TAXONOMY_CHANGE_244.md). No external novelty claim.

## CON-783 — Require an empty or shield-bearing offhand for sustained guard

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: sustained guard against an otherwise blockable incoming attack is available only while the active offhand is empty or holds a compatible shield; a book or second weapon occupying that hand does not grant the same ordinary guard merely because it is owned.
- Includes: Avowed empty-offhand or shield block versus wand/grimoire or dual-weapon preparations.
- Excludes: Weapon/shield possession alone; guaranteed blocking of red-signalled unblockable attacks; a learned timed-parry condition; a rule that every two-handed weapon necessarily loses all defence.
- Parameters: Current offhand assignment, compatible shield, blockable attack class and sustained guard legality.
- Evidence: [Avowed decomposition](../games/a-f/avowed.md), AV-005; actual R2 740 shield and 760 ingame block instruction; S5 block boundary; R2 800/1300/1600 equipment contrast. Native execution, exact coefficients, captured patch/preset and platform parity are not claimed; source conflicts remain in the game ledger.
- Novelty: first isolated for `GAME-0506`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_243`](../../research/taxonomy-changes/TAXONOMY_CHANGE_243.md). No external novelty claim.

## CON-782 — Bound simultaneous acquisition by a fixed pending-target capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a held multi-target acquisition command can retain only the declared finite number of eligible pending hostile target entries before release; additional visible enemies do not imply unbounded simultaneous acquisition.
- Includes: The original Panzer Dragoon manual limit of up to eight enemies targeted at once.
- Excludes: A finite missile ammunition stock; one automatically retained target; an exact unverified policy for reacquiring or duplicating one enemy.
- Parameters: Pending target entries, eligible targets, fixed capacity and release boundary.
- Evidence: [Panzer Dragoon decomposition](../games/m-r/panzer-dragoon.md), PD-003; P2 printed p. 8. Native execution, exact coefficients and disc parity are not claimed.
- Novelty: first isolated for `GAME-0505`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_242`](../../research/taxonomy-changes/TAXONOMY_CHANGE_242.md). No external novelty claim.

## CON-775 — District footprints require cleared connected cells and remaining expansion allowance

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: a district or its expansion is legal only when the required number of compatible non-overlapping cleared cells forms the permitted connected footprint; an expansion must adjoin the existing district and remain inside its declared expansion allowance.
- Includes: Frozen ground and insufficient free adjoining cells prevent the corresponding district commitment in Frostpunk 2.
- Excludes: Assuming all frozen terrain is already buildable; treating one optional neighbour bonus as a placement requirement; unlimited repeated expansion.
- Parameters: Cleared terrain, cell count, connectivity, existing footprint and expansion allowance.
- Evidence: [Frostpunk 2 decomposition](../games/a-f/frostpunk-2.md), FP2-002; P1 7:58–9:25/12:09–12:49; S1. Native execution, exact coefficients and current binary parity are not claimed.
- Novelty: first isolated for `GAME-0504`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_241`](../../research/taxonomy-changes/TAXONOMY_CHANGE_241.md). No external novelty claim.

## CON-776 — District buildings require a compatible host and free unlocked slot

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: a researched or base-available district building can be committed only inside a compatible owned district with an available building slot, and district expansion must unlock that slot when the initial district has none.
- Includes: A Research Institute requires an expanded housing district; a coal-mine building requires a compatible extraction district slot in Frostpunk 2.
- Excludes: Placing every ordinary building freely on world terrain; a technology unlock alone guaranteeing immediate placement; counting an occupied slot as available.
- Parameters: District class, building class, unlocked slots, occupancy and prerequisite expansion.
- Evidence: [Frostpunk 2 decomposition](../games/a-f/frostpunk-2.md), FP2-002/009; P1 12:09–13:26; S1. Native execution, exact coefficients and current binary parity are not claimed.
- Novelty: first isolated for `GAME-0504`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_241`](../../research/taxonomy-changes/TAXONOMY_CHANGE_241.md). No external novelty claim.

## CON-777 — Separate hard district operating requirements from soft city demand

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `Medium`
- Definition: district operation requires its declared workforce and operating-resource requirements to be satisfied; unmet heat or maintenance demand instead contributes to city problems and is not by itself a predicate disabling an otherwise supplied district.
- Includes: A Frostpunk 2 district with fulfilled requirements can continue producing despite a city heat-demand deficit.
- Excludes: Every shortage immediately disabling every district; weather-specific shutdown extrapolated from this requirement rule; assuming soft demand has no delayed consequences.
- Parameters: Operating requirements, allocated workforce/resources, aggregate demand and distinct shortage consequences.
- Evidence: [Frostpunk 2 decomposition](../games/a-f/frostpunk-2.md), FP2-004/006; P1 10:24–11:14, excluding disputed whiteout sentence. Native execution, exact coefficients and current binary parity are not claimed.
- Novelty: first isolated for `GAME-0504`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_241`](../../research/taxonomy-changes/TAXONOMY_CHANGE_241.md). No external novelty claim.

## CON-778 — Regional activities require sufficient free teams and disclosed access conditions

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `Medium`
- Definition: an exploration, harvesting, outpost or colony operation may begin or remain assigned only while its declared eligible-team commitment and location-specific access, resource and connection conditions are satisfied.
- Includes: A difficult region can need more Frostland Teams; an outpost requires a trail whereas an ordinary harvesting area need not in Frostpunk 2.
- Excludes: A trail requirement imposed on every gathering area; unbounded use of the same team across simultaneous activities; a risk label proving the operation is forbidden.
- Parameters: Eligible teams, activity cost, site prerequisites, required trail and reserved assignments.
- Evidence: [Frostpunk 2 decomposition](../games/a-f/frostpunk-2.md), FP2-010/011; P1 15:52–18:58. Native execution, exact coefficients and current binary parity are not claimed.
- Novelty: first isolated for `GAME-0504`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_241`](../../research/taxonomy-changes/TAXONOMY_CHANGE_241.md). No external novelty claim.

## CON-779 — Continue the whole polity only while the capital and governing authority survive

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: the multi-settlement attempt may continue only while the capital’s population and governing authority remain viable; terminal capital collapse or sufficiently lost governing trust ends the attempt even if a colony survives, whereas losing a colony alone does not satisfy that capital-failure predicate.
- Includes: New London’s collapse or the Steward’s deposition ends Frostpunk 2, not the mere existence of a surviving Old Dreadnought colony.
- Excludes: An independent colony win after the capital has failed; the first transient city shortage automatically ending play; identical capital and colony terminal authority.
- Parameters: Capital identity, surviving population, trust/deposition state and local colony losses.
- Evidence: [Frostpunk 2 decomposition](../games/a-f/frostpunk-2.md), FP2-008/013; P1 6:51–7:25/18:58–19:36; S6. Native execution, exact coefficients and current binary parity are not claimed.
- Novelty: first isolated for `GAME-0504`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_241`](../../research/taxonomy-changes/TAXONOMY_CHANGE_241.md). No external novelty claim.

## CON-780 — Settlement shipments are bounded by route capacity and available source resources

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: an inter-settlement resource flow is legal only for a permitted resource through a currently eligible completed connection and may not exceed its route’s current capacity or the supplying settlement’s transferable resource availability.
- Includes: The Old Dreadnought–New London transfer panel’s capacity bounds the configured oil flow in Frostpunk 2.
- Excludes: A configured slider creating absent resources; destination resource identity changing during shipping; a positive production surplus required despite available stored stock.
- Parameters: Allowed resource, live connection, current capacity, source stock/production and committed rate.
- Evidence: [Frostpunk 2 decomposition](../games/a-f/frostpunk-2.md), FP2-012; P1 paused frame 1185 seconds; S1; S5 indexed stock counterexample. Native execution, exact coefficients and current binary parity are not claimed.
- Novelty: first isolated for `GAME-0504`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_241`](../../research/taxonomy-changes/TAXONOMY_CHANGE_241.md). No external novelty claim.

## CON-781 — Wait for governing-session or intervention recovery before reuse

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: a governing vote or a group-directed intervention may be committed only when its applicable session recess or target-specific recovery interval has elapsed, in addition to its distinct support and payment requirements.
- Includes: A Frostpunk 2 council vote cannot be repeated during the post-vote recess, and disclosed faction interventions require their own readiness.
- Excludes: Unilateral permanent law signing and closed exclusive branches; a combatant spell’s target/range gate; inventing one universal intervention recovery duration.
- Parameters: Governance action, chamber or target group, previous commitment, interval and current readiness.
- Evidence: [Frostpunk 2 decomposition](../games/a-f/frostpunk-2.md), FP2-021; S2 ten-week council recess; S4 qualified intervention recovery. Native execution, exact coefficients and current binary parity are not claimed.
- Novelty: first isolated for `GAME-0504`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_241`](../../research/taxonomy-changes/TAXONOMY_CHANGE_241.md). No external novelty claim.

## CON-774 — Bind dance evaluation to one current camera-tracked active player

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: the bodily performance being evaluated must belong to the currently selected tracked player; other visible people do not simultaneously own the same solo evaluation, and entering the camera’s central activation region can transfer which body is active.
- Includes: Original Dance Central’s white active-player helper silhouette and gray inactive silhouettes in a solo Perform It! routine.
- Excludes: Simultaneous two-player dance scoring from Dance Central 2; transferring control to an in-game cloned body; asserting that every visible person contributes points.
- Parameters: Visible bodies, central activation region, active identity and evaluation authority.
- Evidence: [Dance Central decomposition](../games/a-f/dance-central.md), DC-006; P1 printed p. 5/12; S1 original single-active-player limitation. Native execution, exact tracking coefficients and current binary parity are not claimed.
- Novelty: first isolated for `GAME-0503`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_240`](../../research/taxonomy-changes/TAXONOMY_CHANGE_240.md). No external novelty claim.

## CON-772 — Require a defeated body’s remaining close-interaction opportunity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: a defeated-body recovery command is legal only while that body has not disappeared and the avatar satisfies the declared close reach and facing; reducing another living target’s health does not satisfy this gate.
- Includes: The expiring Unravel opportunity after Haint defeat.
- Excludes: A living stagger threshold; ordinary attacks; a permanent corpse-loot menu; an unmeasured universal duration.
- Parameters: Defeat, retained body, expiry, reach and facing.
- Evidence: [South of Midnight decomposition](../games/s-z/south-of-midnight.md), R1 Unravel prompt; S1 defeat/expiry distinction. Exact installed build, captured preset, native input and current binary parity are not established.
- Novelty: first isolated for `GAME-0502`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_239`](../../research/taxonomy-changes/TAXONOMY_CHANGE_239.md). No external novelty claim.

## CON-773 — Require positive current vitality until a declared recovery or retry

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Limited`
- Confidence: `Medium`
- Definition: ordinary living-avatar control requires positive current vitality; reaching zero ends that local attempt and requires its declared retry, even if the route can restore health at a later cleared-encounter boundary.
- Includes: Hazel’s health failure in ordinary non-invincible Chapter 3 play.
- Excludes: A recoverable live downed state; a finite life stock; claiming missing health must persist through every cleared encounter; score loss alone.
- Parameters: Current vitality, incoming harm, zero threshold, available recovery and authored retry.
- Evidence: [South of Midnight decomposition](../games/s-z/south-of-midnight.md), S6 firsthand released route failure description; ordinary R1 combat health and traversal damage. Exact installed build, captured preset, native input and current binary parity are not established.
- Novelty: first isolated for `GAME-0502`; operational counterexamples reviewed in [`TAXONOMY_CHANGE_239`](../../research/taxonomy-changes/TAXONOMY_CHANGE_239.md). No external novelty claim.

## CON-770 — Require exit energy and an outside exclusion radius for remote activation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `Medium`
- Definition: a remote escape site may be activated only while its required typed receiver energy is available and the selected site lies outside the current vehicle-centred exclusion radius; a visible site inside that radius is not yet a legal activation target.
- Includes: The ARC's charged Link Gateway candidates and circular exclusion region during Pacific Drive's first expedition.
- Excludes: A map pin that activates an exit; a road-connectivity path calculation; activation solely from finding an anchor; a universal numerical radius or energy requirement not established for the current site.
- Parameters: Receiver, required energy type and amount, current energy, vehicle position, candidate site, exclusion radius and activation eligibility.
- Evidence: [Pacific Drive decomposition](../games/m-r/pacific-drive.md), R1 1580 requirement 1 kLIM, 4320/4345 charged map and circular selection region; no universal numerical range claimed. Source-specific limits remain in the claim ledger; no native execution or current-binary parity.
- Novelty: first isolated for `GAME-0500`; counterexamples reviewed in [`TAXONOMY_CHANGE_237`](../../research/taxonomy-changes/TAXONOMY_CHANGE_237.md). No external novelty claim.

## CON-771 — Require component class compatibility at one fixed vehicle mount

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a retained vehicle component can be installed only at an addressed mount that accepts its declared class, with at most one occupying component there; possession of the part does not permit arbitrary placement or simultaneous incompatible occupants.
- Includes: A door at a wagon door mount, a tyre at a wheel mount, a headlight at its light mount and the initial cardboard storage at an eligible trunk mount in Pacific Drive.
- Excludes: Free geometric vehicle assembly; the rectangular personal cargo-fit gate; cosmetic appearance selection; a compatible part becoming repaired merely because it is installed.
- Parameters: Vehicle mount, accepted class, part class, occupying part, replacement and installation legality.
- Evidence: [Pacific Drive decomposition](../games/m-r/pacific-drive.md), R1 940/1230/1340/1380/2510 distinct fixed component locations and installed-state surfaces. Source-specific limits remain in the claim ledger; no native execution or current-binary parity.
- Novelty: first isolated for `GAME-0500`; counterexamples reviewed in [`TAXONOMY_CHANGE_237`](../../research/taxonomy-changes/TAXONOMY_CHANGE_237.md). No external novelty claim.

## CON-766 — Require free-hand posture for carried cubes and authored ledge climbing

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: declared rigid-object carry and authored ledge-climb interactions are unavailable while the actor keeps its weapon drawn, even though ordinary locomotion and eligible weapon attacks remain available; sheathing restores the relevant free-hand eligibility.
- Includes: Wine Cellar cube lifting/carrying and wall gripping/climbing outside Battle Mode.
- Excludes: Forbidding all movement with a drawn weapon; held ragdoll-hand leverage; an inventory slot limit; assuming every possible world interaction needs free hands.
- Parameters: Readiness, cube carry, ledge grip/climb, free-hand eligibility and allowed locomotion.
- Evidence: [Vagrant Story decomposition](../games/s-z/vagrant-story.md), M1 p17; P1 p22. Source limitations are retained in its claim ledger; no native execution.
- Novelty: first isolated for `GAME-0499`; counterexamples reviewed in [`TAXONOMY_CHANGE_236`](../../research/taxonomy-changes/TAXONOMY_CHANGE_236.md). No external novelty claim.

## CON-767 — Require a command target part to intersect the current attack range

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an ordinary addressed attack target or part must at least partially intersect the acting weapon or attack's current range volume; merely seeing that target elsewhere in the room does not make it attackable.
- Includes: Wine Cellar targeting sphere varying by current weapon or attack, with obstacles potentially hindering a subsequent attack rather than an asserted universal hard visibility rule.
- Excludes: Every visible enemy being in range; a geometric avatar-body reach substituted for weapon range; a mandatory ammo/exertion/panic conjunction; claiming all obstacle overlap makes selection illegal.
- Parameters: Acting weapon/attack, range volume, target part and partial intersection.
- Evidence: [Vagrant Story decomposition](../games/s-z/vagrant-story.md), M1 pp16-17; P1 p4. Source limitations are retained in its claim ledger; no native execution.
- Novelty: first isolated for `GAME-0499`; counterexamples reviewed in [`TAXONOMY_CHANGE_236`](../../research/taxonomy-changes/TAXONOMY_CHANGE_236.md). No external novelty claim.

## CON-768 — Gate impact responses by learned binding and continuation context

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: an impact response is accepted only from its learned and assigned technique set in the compatible outgoing or incoming context and eligible body state; outgoing chain continuation cannot immediately repeat the same technique, and an incoming defence cannot initiate consecutive defensive links.
- Includes: Separate three-input Wine Cellar chain/defence bindings, alternating successive chain techniques and Numbness disabling Battle Abilities.
- Excludes: Every owned technique being simultaneously active; one fixed always-available guard; immunity from every attack; an asserted numeric reaction-window duration.
- Parameters: Learned list, binding, outgoing/incoming context, body condition and preceding technique.
- Evidence: [Vagrant Story decomposition](../games/s-z/vagrant-story.md), M1 pp12/16-18; S2 no consecutive same chain; no native window measured. Source limitations are retained in its claim ledger; no native execution.
- Novelty: first isolated for `GAME-0499`; counterexamples reviewed in [`TAXONOMY_CHANGE_236`](../../research/taxonomy-changes/TAXONOMY_CHANGE_236.md). No external novelty claim.

## CON-769 — Require one-handed weapon compatibility for a separate shield

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: a separate shield may remain equipped only with a compatible one-handed weapon state; a two-handed weapon uses the corresponding hand availability instead of allowing that independent shield simultaneously.
- Includes: Original Wine Cellar one-handed sword/rapier with eligible shield versus the final chest's two-handed polearm.
- Excludes: A carrying-category capacity limit; attribute-level requirements; a freely independent shield regardless of weapon handedness; equating possession with simultaneous equipment.
- Parameters: Weapon handedness, compatible separate shield and current equipment state.
- Evidence: [Vagrant Story decomposition](../games/s-z/vagrant-story.md), S1 early shield precondition; R1 1640/4080 item handedness corroboration, no native equip rejection reproduced. Source limitations are retained in its claim ledger; no native execution.
- Novelty: first isolated for `GAME-0499`; counterexamples reviewed in [`TAXONOMY_CHANGE_236`](../../research/taxonomy-changes/TAXONOMY_CHANGE_236.md). No external novelty claim.

## CON-764 — Require compatible depot access, service path, terminal and carrying capability

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a purchased vehicle can perform the assigned service only when its depot can reach the line and the route, terminal class and carrying capability are compatible; an ordered stop list or nearby infrastructure alone does not establish working transport.
- Includes: Road freight, road passengers, ore trains and passenger trains in launch-day Transport Fever 2 Mining Miracle.
- Excludes: Abstract teleporting trade; assuming passenger cars can carry ore; silently adding player-managed fuel supply; catchment alone proving depot reach.
- Parameters: Mode, depot connection, service path, stop, terminal class, cargo or passenger capability and current vehicle.
- Evidence: [Transport Fever 2 decomposition](../games/s-z/transport-fever-2.md),
  complete dated Mining Miracle source/transition ledger; no native execution.
- Novelty: first isolated for `GAME-0498`; no external novelty claim.

## CON-765 — Admit local station traffic through street-reachable catchment

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a local producer, receiver or passenger source contributes eligible station traffic only when it is reachable within that station access point's street-distance catchment; geometric proximity or passing railway track alone is insufficient.
- Includes: Industry highlight and street-connected road/rail station access in launch-day Transport Fever 2 Mining Miracle.
- Excludes: A circular rail-station service radius; station reach proving the vehicle depot path; remote industry merely visible on the map; direct cargo ownership.
- Parameters: Station access, street path, bounded street distance, producer, receiver, passenger source and traffic type.
- Evidence: [Transport Fever 2 decomposition](../games/s-z/transport-fever-2.md),
  complete dated Mining Miracle source/transition ledger; no native execution.
- Novelty: first isolated for `GAME-0498`; no external novelty claim.

## CON-757 — Bound cargo purchase by cash, offered stock and unit-specific carriage

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a requested commodity quantity must fit current funds and
  offered stock as well as its native unit-specific carriage rule: tonne
  classes share one hold allowance, while declared small-unit classes use
  separate per-class limits rather than occupying equivalent common slots.
- Includes: Original Elite 20-tonne starting bay and tnpr per-class small-unit
  comparison, where a resulting count of 200 is rejected.
- Excludes: Slot-only inventory; an employer-provided manifest; an unlimited
  stack because mass is small; applying one tonne capacity to every unit
  category.
- Parameters: quantity, price, money, stock, unit category, shared tonnage and
  per-class bound
- Evidence: [Elite decomposition](../games/a-f/elite.md),
  claims EL-002; pinned original _IB_DISC source reconstruction.
- Novelty: first isolated for `GAME-0491`; bound cargo purchase by cash, offered stock and unit-specific carriage.

## CON-758 — Require an undocked nonzero destination within remaining distance fuel

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an inter-system jump request is accepted only while undocked,
  without an already active countdown, to a different selected system whose
  nonzero computed distance does not exceed the finite remaining distance fuel; unused
  maximum tank capacity does not make an unaffordable return jump legal.
- Includes: BBC Micro disc Elite hyp with 7.0-light-year full capacity and
  measured QQ8 distance.
- Excludes: Connected-beacon jumps costing one uniform fuel unit; unlimited
  chart travel; starting hyperspace from inside the hangar; fuel scooping
  without equipment.
- Parameters: docked state, countdown, origin, target, computed distance,
  current fuel and maximum reserve
- Evidence: [Elite decomposition](../games/a-f/elite.md),
  claims EL-005; pinned original _IB_DISC source reconstruction.
- Novelty: first isolated for `GAME-0491`; require an undocked nonzero destination within remaining distance fuel.

## CON-759 — Reject local jump under significant traffic, station or forward celestial proximity

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a local distance-compression request fails when significant
  craft or a station occupies the local bubble, in interstitial misjump space,
  or while facing a celestial body inside its forbidden approach distance;
  minor debris does not by itself impose the same mass lock.
- Includes: BBC Micro Elite WARP significant-ship, SSPR, MJ, forward planet
  and sun checks.
- Excludes: Fuel range between systems; a cooldown regardless of local
  objects; banning every floating cargo object; a fixed authored route
  checkpoint.
- Parameters: local craft class, station, world mode, forward hemisphere, body
  distance and rejection
- Evidence: [Elite decomposition](../games/a-f/elite.md),
  claims EL-006; pinned original _IB_DISC source reconstruction.
- Novelty: first isolated for `GAME-0491`; reject local jump under significant traffic, station or forward celestial proximity.

## CON-760 — Accept manual docking only at a friendly aligned rotating station mouth

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: station contact docks the controlled craft only while the
  station permits entry and current approach, entry cone and relative roll
  align with its rotating mouth; a failed alignment resolves as a damaging
  slow bump or fatal faster collision instead of accepting proximity alone.
- Includes: BBC Micro disc Elite ISDK; its omitted third generic docking check
  is not imported from the cassette explanation.
- Excludes: Docking autopilot; merely entering a large safe-zone radius; a
  universal slow-speed requirement even for an aligned entry; a hostile
  station granting routine trade access.
- Parameters: station hostility, approach vector, entry cone, relative roll,
  contact speed, bump and docking
- Evidence: [Elite decomposition](../games/a-f/elite.md),
  claims EL-013; pinned original _IB_DISC source reconstruction.
- Novelty: first isolated for `GAME-0491`; accept manual docking only at a friendly aligned rotating station mouth.

## CON-756 — Allocate one scheduled command to each eligible party member per round

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `Medium`
- Definition: each eligible controlled party member receives one scheduled command in a round; attacking, using an ability or item, changing its spirit state or defending occupies that same opportunity, and a fallen or otherwise disabled member cannot provide an extra command.
- Includes: original Golden Sun’s pre-resolution party command allocation.
- Excludes: shared action-point conversion; one Move plus one Act; repeated action-free combat spirit toggles; a later sequel’s additional reserve-party commands.
- Parameters: eligible party, command allocation, disabling state and round boundary.
- Evidence: [Golden Sun decomposition](../games/g-l/golden-sun.md), original Nintendo booklet pp. 26–27 and 34–44; GS-001 and GS-009.
- Novelty: first isolated for `GAME-0489`; personal slots constrain the batch independently of its agility scheduler.

## CON-754 — Broadside fire requires a side target and bounded installed-side guns

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `Medium`
- Definition: a naval broadside is eligible only toward a target within an available side firing region and ammunition reach; bow or stern targets are not directly fireable, and at most the installed side’s share of loaded guns can discharge.
- Includes: original Windows Sid Meier's Pirates! ordinary sea encounter. Only side guns can fire; one broadside uses no more than half the installed guns.
- Excludes: Arbitrary full-circle turret aim; bow or stern fire; firing every installed gun from one side; ballistic damage after legal launch.
- Parameters: heading, side region, target, ammunition reach, installed side share and loaded subset.
- Evidence: [Sid Meier's Pirates! decomposition](../games/s-z/sid-meiers-pirates.md), publisher PC manual; claim PIR-002. Exact executable revision, timings and direct play remain uninspected.
- Novelty: first isolated for `GAME-0487`; transfer tests in `TAXONOMY_CHANGE_224` preserve prior boundaries.

## CON-755 — Admit a captured vessel only below the retained fleet cap

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `Medium`
- Definition: retaining a captured vessel is eligible only when the existing owned fleet has a free place under its fixed vessel-count cap, including the flagship; reaching the cap suppresses the keep-vessel option.
- Includes: original Windows Sid Meier's Pirates! ordinary sea encounter. The flagship counts toward the fleet limit; a full fleet cannot keep another prize.
- Excludes: A per-vessel passenger limit; a battle deployment party cap; buying expandable fleet capacity during settlement; automatically replacing an owned vessel.
- Parameters: owned vessels, flagship inclusion, fixed cap, free place and prize-retention option.
- Evidence: [Sid Meier's Pirates! decomposition](../games/s-z/sid-meiers-pirates.md), publisher PC manual; claim PIR-009. Exact executable revision, timings and direct play remain uninspected.
- Novelty: first isolated for `GAME-0487`; transfer tests in `TAXONOMY_CHANGE_224` preserve prior boundaries.

## CON-752 — Limit an individual turn to one movement and one action in either order

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: an active tactical actor may use at most one legal movement and one declared action before ending its turn; either can precede the other, and using one does not manufacture a second copy or require using both.
- Includes: Original Final Fantasy Tactics Move/Act opportunities.
- Excludes: movement locked after acting; shared AP conversion; separate Bonus Action and Reaction refresh; mandatory full expenditure.
- Parameters: actor, used-movement flag, used-action flag, order, legality and turn ending.
- Evidence: [Final Fantasy Tactics decomposition](../games/a-f/final-fantasy-tactics.md), original Square/Sony booklet and original-PS1 written evidence; claims FFT-001–FFT-010. No native executable or direct play was inspected; indexed-source limits remain explicit.
- Novelty: first isolated for `GAME-0486`; transfer tests in `TAXONOMY_CHANGE_223` preserve all earlier boundaries.

## CON-753 — Restrict tactical movement by Move, Jump and traversable height-bearing terrain

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: a requested tactical destination is legal only when its panel is traversable through an eligible path within the actor’s current Move reach and Jump height limits, with declared terrain and mobility exceptions applied.
- Includes: Original Final Fantasy Tactics height-bearing panel movement.
- Excludes: a camera-created path; an asserted universal heavy-sword weight penalty; weapon attack range as movement reach.
- Parameters: actor, Move, Jump, path, panel height, terrain, destination and mobility exception.
- Evidence: [Final Fantasy Tactics decomposition](../games/a-f/final-fantasy-tactics.md), original Square/Sony booklet and original-PS1 written evidence; claims FFT-001–FFT-010. No native executable or direct play was inspected; indexed-source limits remain explicit.
- Novelty: first isolated for `GAME-0486`; transfer tests in `TAXONOMY_CHANGE_223` preserve all earlier boundaries.

## CON-751 — Require current local presence and opening-time eligibility for inquiry service

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: a requested town inquiry or business interaction is available only when its addressed actor is locally present and the relevant service is open at the current game time; reaching a known address alone does not ensure access.
- Includes: original Shenmue's clocked people and bar access during the sailors lead.
- Excludes: a universal night-expiry defeat; remote automatic conversation; every notebook entry being a compulsory door key; an exact undisclosed routine table.
- Parameters: addressed actor, local presence, current hour, service hours and request eligibility.
- Evidence: [Shenmue decomposition](../games/s-z/shenmue.md), original Sega booklet and written Dreamcast routes; claims SH-001–SH-004 and SH-007.
- Novelty: first isolated for `GAME-0485`; location and clock jointly restrict a present service rather than transport fare or route capacity.

## CON-749 — Restrict puzzle-computer activation to corridors or elevators

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `Medium`
- Definition: the pocket puzzle-computer is available only while the controlled agent occupies an eligible corridor or elevator, not inside a guarded room where the same input has its embodied movement meaning.
- Includes: Impossible Mission corridor/elevator editing versus room somersault input.
- Excludes: editing from every room; actor-class-exclusive permissions; a difficulty-gated edit rather than a location gate.
- Parameters: agent location, eligible zone, activation and contextual input.
- Evidence: [Impossible Mission decomposition](../games/g-l/impossible-mission.md), licensed original-rule reproduction and written original-C64 play; claims IM-001–IM-010. No original executable or direct play was inspected.
- Novelty: first isolated for `GAME-0484`; lower-ID transfer tests in `TAXONOMY_CHANGE_221` preserve earlier boundaries.

## CON-750 — Separate same-colour non-overlap joining from complete-card recognition

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `Medium`
- Definition: fragment joining requires equal current colour and non-overlapping occupied portions; mission progress additionally requires the complete required fragment membership and recognition orientation, so a legal partial join can still be globally wrong.
- Includes: Impossible Mission recolourable punch-card fragments and oriented letter solutions.
- Excludes: gapless inventory packing; visual seam continuity into a world route; every pairwise legal join guaranteeing success.
- Parameters: current colour, occupied portions, required fragment count, card membership and orientation.
- Evidence: [Impossible Mission decomposition](../games/g-l/impossible-mission.md), licensed original-rule reproduction and written original-C64 play; claims IM-001–IM-010. No original executable or direct play was inspected.
- Novelty: first isolated for `GAME-0484`; lower-ID transfer tests in `TAXONOMY_CHANGE_221` preserve earlier boundaries.

## CON-748 — Require an eligible retained body and close facing for bounty collection

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: bounty collection is permitted only in its declared close facing and collection mode while a living body remains incapacitated or a dead body remains present; recovery, disappearance or destruction invalidates it.
- Includes: original Stranger's third-person close Bounty Can use.
- Excludes: collecting a still-active hostile; paying an absent corpse; chance-based device eligibility.
- Parameters: mode, reach, facing, incapacitation and retained body.
- Evidence: [Oddworld: Stranger's Wrath decomposition](../games/m-r/oddworld-strangers-wrath.md), original EA Xbox booklet and independently authored original-Xbox routes; claims SW-001–SW-012. No direct play, measured timing or exact executable is claimed.
- Novelty: first isolated for `GAME-0483`; lower-ID transfer tests in `TAXONOMY_CHANGE_220` preserve earlier boundaries.

## CON-746 — Require the current physical body form to fit a passage

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a body can traverse a passage only when its current physical form fits the available clearance; changing that form changes access without rewriting the passage geometry.
- Includes: Dividing a large LocoRoco to pass the first-stage narrow opening.
- Excludes: a key-unlocked door; abstract occupied board cells; arbitrary passage through solid geometry.
- Parameters: body form, passage clearance, deformation and traversal eligibility.
- Evidence: [LocoRoco decomposition](../games/g-l/locoroco.md), original Sony PSP booklet, Sony launch announcement/creator interview and source-limited contemporary first-stage routes; claims LR-001–LR-009. No direct play or exact geometry is claimed.
- Novelty: first isolated for `GAME-0482`; lower-ID transfer boundaries in `TAXONOMY_CHANGE_219` preserve previous definitions.

## CON-747 — Require a declared local living-participant threshold

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Limited`
- Confidence: `Medium`
- Definition: a local group event is eligible only when the number of participating living individuals meets its declared threshold, distinct from body mass or a whole-stage completion quota.
- Includes: A population-gated hidden first-stage MuiMui response in LocoRoco; the written eighteen threshold remains source-limited.
- Excludes: a compulsory all-twenty stage clear; body mass alone; a universally measured threshold.
- Parameters: local event, eligible participants, living count and threshold.
- Evidence: [LocoRoco decomposition](../games/g-l/locoroco.md), original Sony PSP booklet, Sony launch announcement/creator interview and source-limited contemporary first-stage routes; claims LR-001–LR-009. No direct play or exact geometry is claimed.
- Novelty: first isolated for `GAME-0482`; lower-ID transfer boundaries in `TAXONOMY_CHANGE_219` preserve previous definitions.

## CON-745 — Terminate driving on countdown underflow after a zero-control interval

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Limited`
- Confidence: `Medium`
- Definition: the declared original countdown policy suppresses acceleration at displayed zero but permits residual motion until the next authoritative decrement underflows, unless route completion or eligible time credit has already resolved the attempt.
- Includes: Out Run reconstructed original/unfixed signed-BCD deadline branch.
- Excludes: terminating immediately at authoritative zero; an unlimited elapsed-time score; Cannonball's optional corrected timer; an asserted exact original wall-time duration.
- Parameters: counter representation, decrement, zero acceleration suppression, residual motion, checkpoint credit and completion order.
- Evidence: [Out Run decomposition](../games/m-r/out-run.md), original Sega upright manual and official retrospective, plus original-mode source at Cannonball commit `27493ebf62be3498dff93ed6a45e8e2db819bae1`; claims OR-001–OR-009. Rewrite transfer is not original-binary verification.
- Novelty: first isolated for `GAME-0481`; lower-ID transfer tests in `TAXONOMY_CHANGE_218` preserve earlier definitions.

## CON-744 — Gate deity commands by resource, permission and target predicates

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a requested world-level deity intervention is accepted only when its current shared resource threshold, per-side permission and effect-specific target predicates hold, including local friendly presence, flatness or unique leader presence where declared.
- Includes: Populous manna marker, Game Balance permission, near-people height editing, flat-only swamp and leader-dependent magnet.
- Excludes: universal combatant spell cooldown (`CON-269`); assuming all Conquest worlds share one permission preset; the accepted effect's aftermath.
- Parameters: shared resource, threshold, permission, local presence, leader, target and acceptance.
- Evidence: [Populous decomposition](../games/m-r/populous.md), original 1989 Electronic Arts / Bullfrog manual, printed rules and inspected Amiga diagrams; claims POP-001–POP-010.
- Novelty: first isolated for `GAME-0480`; the lower-ID boundary tests and carrier parameters are recorded in `TAXONOMY_CHANGE_217`.

## CON-743 — End a finite score adventure at time expiry or exhausted lives

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: one score adventure accepts continued play only while its live time budget and finite loss allowance remain; either clock expiry or the final allowed lethal loss ends that adventure and its score attempt, without treating normal time settlement as an automatic failed completion goal.
- Includes: original Pitfall!'s twenty-minute adventure or third Harry loss, whichever occurs first.
- Excludes: a completion deadline that necessarily declares failure (`CON-068`); persistent Tour tasks across timed park sessions (`CON-666`); unlimited retries; an unevidenced separate automatic terminal for collecting the last treasure.
- Parameters: initial duration, first-movement start, remaining time, initial lives, losses, terminal precedence and final score.
- Evidence: [Pitfall! decomposition](../games/m-r/pitfall.md), original Activision Atari 2600 booklet AX-018-03, controls, score, hazards, composite HUD and David Crane's route advice.
- Novelty: first isolated for `GAME-0479`; score-run time settlement and finite lethal retries jointly bound one adventure rather than a campaign goal deadline.

## CON-742 — Offered transport, schedule and fare bound an ordinary departure

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: an ordinary journey may be committed only through a presently offered connection under its departure and cost terms; waiting for a future departure consumes time from the continuing wager clock.
- Includes: comparing and taking a known Paris onward service in the original iOS *80 Days*.
- Excludes: treating every visible city as directly reachable; declaring insufficient cash an immediate game-over; claiming every special story route uses an ordinary fare or timetable; imposing a hard end of play at day eighty.
- Parameters: discovered connection, departure time, current time, service availability, cost, remaining money and time spent waiting.
- Evidence: [80 Days decomposition](../games/0-9/80-days.md), inkle's original journey-balancing account and continuous-clock description.
- Novelty: first isolated for `GAME-0478`; a connected destination is not enough without the current service's economic and temporal terms.

## CON-741 — Limit an upward climb to one block of height

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: permit an upward body climb only from a reachable foothold to an adjacent surface one block higher; a taller exposed face requires an intermediate block stair or different route.
- Includes: Vincent's one-block ascent limit in the original *Catherine* first Nightmare.
- Excludes: rejecting a lower or level move; an arbitrary multi-block vertical jump; treating an unreachable tall face as a solution without block rearrangement.
- Parameters: avatar foothold, destination height, one-block limit, reachable face and acceptance.
- Evidence: [Catherine decomposition](../games/a-f/catherine.md), Atlus's contemporary manual and original-PS3 first-stage route.
- Novelty: first isolated for `GAME-0477`; the exact vertical legal-action bound makes the player construct steps from movable blocks.

## CON-740 — Accept a surgical step only for its current tool, target and path

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: a procedural treatment advances only when its instrument, currently exposed target and traced or transferred path satisfy that stage's rule; a mismatched gesture does not complete the step.
- Includes: withdrawing a shard toward entry and into the tray, tracing the guided incision, and covering the full closure in original-DS Trauma Center's first operation.
- Excludes: claiming all wrong inputs have equal penalties; a restriction on possessing tools; real-world treatment rules.
- Parameters: stage, tool, target, path, tray or coverage requirement, acceptance and local error.
- Evidence: [Trauma Center: Under the Knife decomposition](../games/s-z/trauma-center-under-the-knife.md), corroborated first-operation transcript and routes.
- Novelty: first isolated for `GAME-0471`; geometry and stage jointly gate each treatment result.

## CON-737 — Gate carried-tool verbs by two reassigned action-button slots

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a carried tool’s active world verb is available only when that tool occupies one of the two independently reassigned action-button slots; possession of further tools does not add a third simultaneous active verb, while fixed contextual interactions remain separately eligible.
- Includes: Original Link’s Awakening sword, shield and Roc’s Feather competing for A/B assignment.
- Excludes: an inventory storage limit; a permanently dedicated sword button; a fixed third jump input; choosing a different owned weapon without reassignable input slots; changing ordinary dialogue controls.
- Parameters: carried tools, two slots, assigned item, displaced item, action input, contextual exception and inventory pause.
- Evidence: [Link's Awakening decomposition](../games/s-z/the-legend-of-zelda-links-awakening.md), original Nintendo DMG manual and Nintendo Player's Guide, printed pp. 12–16 and 26–29, documentary reconstruction rather than direct play.
- Novelty: first isolated for `GAME-0458`; no external novelty claim or earlier signature change.

## CON-736 — Gate bonus-course continuation by the ordinary-chain result

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `Medium`
- Definition: after completing the ordinary courses in a finite race attempt, access to the bonus course requires the declared superior-result criterion; merely finishing the ordinary final course does not grant every result the extension.
- Includes: Original Sega Rally Championship manual’s superior-result hyper-course access; the museum account identifies first place and Lakeside with lower precision than the manual’s general criterion.
- Excludes: every ordinary finisher accessing a bonus course; buying a later campaign event; a points-based cup winner; an unmeasured exact tie-breaking predicate.
- Parameters: ordinary-chain completion, classified performance, qualifying criterion, bonus eligibility and tie handling.
- Evidence: [Sega Rally Championship decomposition](../games/s-z/sega-rally-championship.md), visually inspected original 1995 Sega twin manual, printed pp. 14–16 and 28; source reconstruction, not cabinet execution.
- Novelty: first isolated for `GAME-0457`; no external novelty claim or earlier definition rewrite.

## CON-734 — Bound collection by total carried item mass

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `Medium`
- Definition: a collection or inventory transfer must keep the sum of retained item masses within a finite carrying limit, independently of any available object slots or equipped-item category.
- Includes: Alone in the Dark source-reported object weights and 700-unit carrying limit; an emptied retained can can still contribute mass.
- Excludes: only a count of inventory entries; category-specific equipment slots without total mass; claiming that the interface displays the hidden mass total.
- Parameters: item mass, carried set, sum, limit, transfer and altered retained mass.
- Evidence: [Alone in the Dark decomposition](../games/a-f/alone-in-the-dark.md), its original DOS CD manual and bounded first-hand written mechanics ledger; reconstruction, not local execution.
- Novelty: first isolated for `GAME-0456`; no external novelty claim or earlier boundary rewrite.

## CON-735 — Gate carried-item verbs by current object state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `Medium`
- Definition: the currently selected collectible exposes and accepts only the operations permitted by its current item-state flags; possession alone does not make every read, use, refill, reload or release operation legal.
- Includes: Alone in the Dark item-specific available verbs and their changes after a compatible operation, including an emptied oil can.
- Excludes: a menu offering all operations for every item; the persistent selection action itself; a fighter stance gate; a recipe ingredient list alone.
- Parameters: selected item, state flags, eligible verb, requested operation and resulting state.
- Evidence: [Alone in the Dark decomposition](../games/a-f/alone-in-the-dark.md), its original DOS CD manual and bounded first-hand written mechanics ledger; reconstruction, not local execution.
- Novelty: first isolated for `GAME-0456`; no external novelty claim or earlier boundary rewrite.

## CON-733 — Constrain lateral opponent-relative fighting to a ring with terminal edges

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: two fighters maintain an opponent-relative approach axis while moving laterally within a finite ring whose exposed edge classifies departure as a round-ending state, so retained vitality alone does not guarantee continued eligibility.
- Includes: Original Dreamcast Soulcalibur's eight-way movement near an open ring edge.
- Excludes: Classic Tekken's explicitly no-ring-out floor; a walled arena with wall-splat transitions; a bounded side-view line; free world traversal without a fixed opponent; exact ring dimensions as separate genes.
- Parameters: Ring geometry, exposed edges, relative axis, movement vector, body displacement, landing and departure predicate.
- Evidence: [Soulcalibur decomposition](../games/s-z/soulcalibur.md), original Namco manual pp. 5, 18 and 20; source reconstruction, not direct execution.
- Novelty: first isolated for `GAME-0455`; no external novelty claim or earlier boundary rewrite.

## CON-730 — Civilization power use requires an unspent grant and permitted target

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a civilization-level power can be committed only while its granted use remains unspent and its target schema is legal; a locally targeted power requires current allied vision, while a declared global power does not.
- Includes: Original Age of Mythology once-only God powers, with unused grants retained across Ages.
- Excludes: rechargeable Retold powers; ordinary unit mana abilities; current vision imposed on expressly global powers; granting a new use merely by waiting.
- Parameters: power, grant, spent state, target class, local or global schema, allied vision and match reset.
- Evidence: [Age of Mythology decomposition](../games/a-f/age-of-mythology.md), Microsoft's original 2002 manuals and the bounded claim ledger.
- Novelty: first isolated for `GAME-0453`; no external novelty claim.

## CON-731 — Additional base foundations require vacant predefined settlement sites

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an additional base of the declared class may be founded only on a currently vacant predefined settlement after its required development tier is reached, not on arbitrary otherwise buildable ground.
- Includes: Original Age of Mythology additional Town Centers on Settlements from the Heroic Age; an enemy Town Center must first be removed.
- Excludes: ordinary building footprint legality alone; capturing a surrounding build territory; requiring ownership of every settlement for Conquest victory.
- Parameters: base class, predefined site, occupancy, required tier, foundation and enemy removal.
- Evidence: [Age of Mythology decomposition](../games/a-f/age-of-mythology.md), Microsoft's original 2002 manuals and the bounded claim ledger.
- Novelty: first isolated for `GAME-0453`; no external novelty claim.

## CON-732 — Enforce concurrent creation caps by object type

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an otherwise legal creation order is unavailable when the owner's live count of that exact capped type already meets its declared limit; removal frees that type's allowance independently of general population space.
- Includes: Ten Greek Houses and one living instance of each Greek hero type in original Age of Mythology.
- Excludes: the aggregate population ceiling; a global scene object meter; a permanent lifetime prohibition after a hero dies; one shared cap for all hero identities.
- Parameters: owner, capped type, live count, type limit, creation and removal.
- Evidence: [Age of Mythology decomposition](../games/a-f/age-of-mythology.md), Microsoft's original 2002 manuals and the bounded claim ledger.
- Novelty: first isolated for `GAME-0453`; no external novelty claim.

## CON-001 — Fixed occupancy capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the playable topology exposes a fixed finite set of individually
  addressable positions whose occupancy identities persist throughout play.
- Includes: the 16 cells of the standard 2048 board; the fixed corner and edge
  positions of the standard 3 × 3 Rubik's Cube; the fixed cells of a
  Minesweeper board; the 10 × 20 visible NES Tetris playfield; the 81 cells of
  a standard Sudoku grid; the fixed floor-and-wall layout of a Sokoban level;
  the fixed rectangular cell grid of a Nonogram; the fixed addressed cells of
  a scoped Royal Match level board; the fixed unit slots of a Water Sort tube
  set; the 64 squares of a standard chessboard; the cells of a classic Flow
  Free board; the fixed cells of a scoped Baba Is You level; the tactical grid
  of an Into the Breach battle; the finite arena cells of a Fights in Tight
  Spaces encounter; the 16 cells of the Threes board; the 33
  addressable holes of the traditional English Peg Solitaire board; the four
  persistent top-level panel slots of Gorogoa's two-by-two workspace; the
  persistent island positions of a Bad North battle; the generated-but-fixed
  route and surrounding placement positions of a Loop Hero expedition; the
  authored terrain, goal and command cells of a HUMANITY trial; the fixed
  addressed reactor cells of a SpaceChem waldo program; the fixed gridded dome,
  passengers, homes, entrance and exit of a scoped Cosmic Express puzzle; the
  authored platform, wall, void and target cells of a Can of Wormholes stage;
  the fixed land, water, rock, stump and target-shore cells of a scoped A
  Monster's Expedition lesson; the 64 addressed cells of a standard Slant
  field; the 64 cells and twelve fixed trees of a standard Tents field; the 56
  addressed numbered cells of the order-six Dominosa control; the fourteen
  fixed island vertices of the scoped Bridges field; the 49 addressed cells,
  41 white positions and eight walls of the scoped Light Up field; the 121
  dots, 220 permitted edges and 100 faces of the scoped Loopy field; the 300
  fixed cells and 30 persistent regions of the scoped Map field; the 49 cells,
  84 internal adjacencies and 12 centre dots of the scoped Galaxies field; the
  117 addressed cells of the scoped Filling field; the 36 cells and 16 fixed
  cage memberships of the scoped Keen field; the 64 cell-centre vertices and
  fixed orthogonal adjacency graph of the scoped Pearl field; the 25 fixed
  positions and immutable tile-shape inventory of the scoped Net field; the
  nine occupied cells and fixed finite tile inventory of scoped Netslide.
- Excludes: a move limit or timer; a board that expands during play; finite
  component count alone; dynamically deep stacks represented by order rather
  than persistent addressed slots, such as FreeCell cascades.
- Parameters: addressed capacity and topology.
- Evidence: [2048 decomposition](../games/0-9/2048.md) and
  [Rubik's Cube decomposition](../games/m-r/rubiks-cube.md), and
  [Minesweeper decomposition](../games/m-r/minesweeper.md), and
  [Tetris decomposition](../games/s-z/tetris.md), and
  [Sudoku decomposition](../games/s-z/sudoku.md), and
  [Sokoban decomposition](../games/s-z/sokoban.md), and
  [Nonogram decomposition](../games/m-r/nonogram.md), and
  [Royal Match decomposition](../games/m-r/royal-match.md), and
  [Water Sort decomposition](../games/s-z/water-sort.md), and
  [Chess decomposition](../games/a-f/chess.md), and
  [Flow Free decomposition](../games/a-f/flow-free.md), and
  [Baba Is You decomposition](../games/a-f/baba-is-you.md), and
  [Into the Breach decomposition](../games/g-l/into-the-breach.md), and
  [Threes decomposition](../games/s-z/threes.md), and
  [Peg Solitaire decomposition](../games/m-r/peg-solitaire.md), and
  [Gorogoa decomposition](../games/g-l/gorogoa.md), and
  [Bad North decomposition](../games/a-f/bad-north.md), and
  [Loop Hero decomposition](../games/g-l/loop-hero.md), and
  [HUMANITY decomposition](../games/g-l/humanity.md), and
  [SpaceChem decomposition](../games/s-z/spacechem.md), and
  [Cosmic Express decomposition](../games/a-f/cosmic-express.md), and
  [Can of Wormholes decomposition](../games/a-f/can-of-wormholes.md), and
  [A Monster's Expedition decomposition](../games/a-f/a-monsters-expedition.md),
  [Tactical Breach Wizards decomposition](../games/s-z/tactical-breach-wizards.md), and
  [Hexologic decomposition](../games/g-l/hexologic.md), and
  [Slant decomposition](../games/s-z/slant.md), and
  [Tents decomposition](../games/s-z/tents.md), and
  [Loopy decomposition](../games/g-l/loopy.md),
  [Map decomposition](../games/m-r/map.md), and
  [Galaxies decomposition](../games/g-l/galaxies.md), and
  [Filling decomposition](../games/a-f/filling.md), and
  [Keen decomposition](../games/g-l/keen.md), and
  [Signpost decomposition](../games/s-z/signpost.md), and
  [Net decomposition](../games/m-r/net.md), and
  [Netslide decomposition](../games/m-r/netslide.md), and
  [The Talos Principle decomposition](../games/s-z/the-talos-principle.md).
- Additional support: [Darkest Dungeon decomposition](../games/a-f/darkest-dungeon.md),
  for the two opposed ordered rank lines of four addressable positions that heroes, brigands and corpses occupy.
- Novelty: not assessed.

## CON-002 — Declared pairwise merge compatibility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: two elements may participate in collision-triggered merging only
  when their current values form a pair in the ruleset's declared compatibility
  relation.
- Includes: equal-value pairs such as `2 + 2` and `4 + 4` in 2048; the `1 + 2`
  base pair and equal ranked pairs from `3 + 3` upward in Threes.
- Excludes: adjacency without merging; arbitrary unequal-value addition; a
  player directly selecting two elements and a result.
- Parameters: compatibility relation, including equality-only, complementary
  base pairs and rank thresholds.
- Evidence: [2048 decomposition](../games/0-9/2048.md) and
  [Threes decomposition](../games/s-z/threes.md).
- Novelty: not assessed; this is part of the baseline genome.

## CON-003 — Single merge participation per resolution

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an element created by a merge cannot merge again during the same
  automatic resolution.
- Includes: `[2, 2, 2, 2]` resolving to `[4, 4]`, not `[8]`, in 2048; a newly
  formed Threes card not merging again during the same swipe.
- Excludes: restrictions that apply across multiple turns.
- Evidence: [2048 decomposition](../games/0-9/2048.md) and
  [Threes decomposition](../games/s-z/threes.md).
- Novelty: not assessed; this is part of the baseline genome.

## CON-004 — Invariant-constrained reachability

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: legal actions preserve global invariants, so only a proper subset
  of otherwise representable component arrangements is reachable.
- Includes: Rubik's Cube parity agreement, total corner-twist and total
  edge-flip constraints; the two independent binary invariants that restrict a
  classic `5 × 5` Lights Out board to one of four reachability classes; the
  even outer-tile permutation class generated by length-three Netslide shifts.
- Excludes: capacity alone; a local collision rule; a target that is difficult
  but not structurally unreachable.
- Parameters: component classes, state representation, orientation or binary
  coordinates and invariant equations.
- Evidence: [Rubik's Cube decomposition](../games/m-r/rubiks-cube.md),
  [Lights Out decomposition](../games/g-l/lights-out.md), and
  [Netslide decomposition](../games/m-r/netslide.md).
- Novelty: not assessed.

## CON-005 — Primitive action reversibility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: every primitive legal state-changing action has a legal inverse
  that restores the immediately preceding state without a random or irreversible
  side effect.
- Includes: a Rubik's Cube face turn followed by the opposite turn; pressing
  the same Lights Out button twice with no intervening input; shifting one
  Netslide line and then shifting that line one step in the opposite direction.
- Excludes: undo supplied as an interface convenience; a move followed by an
  automatic random spawn; recoverability only through a restart.
- Parameters: inverse notation and primitive-action granularity.
- Evidence: [Rubik's Cube decomposition](../games/m-r/rubiks-cube.md),
  [Lights Out decomposition](../games/g-l/lights-out.md), and
  [Netslide decomposition](../games/m-r/netslide.md).
- Novelty: not assessed.

## CON-006 — Terminal hazard exposure

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: exposing any concealed hazard immediately ends the current
  attempt before the completion objective is met.
- Includes: detonating a mine by revealing its Minesweeper cell.
- Excludes: an incorrect marker by itself; a recoverable damage or lives system;
  random setup that does not expose a hazard.
- Parameters: hazard count, any first-action safety exception and terminal
  feedback.
- Evidence: [Minesweeper decomposition](../games/m-r/minesweeper.md).
- Novelty: not assessed.

## CON-007 — Collision-valid active transformation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a commanded transformation of one currently active or selected
  multi-cell element is legal only when its complete transformed footprint and
  required swept region remain inside the permitted field and do not overlap
  other occupancy, except at a separately declared completion boundary.
- Includes: rejecting a tetromino translation or rotation through a wall,
  floor or settled block in NES Tetris; rejecting a Rush Hour vehicle slide
  whose rigid footprint would cross another vehicle or the closed grid wall.
- Excludes: capacity without an active element; global reachability invariants;
  collision that automatically merges compatible elements.
- Parameters: element geometry, field boundary, rotation model, swept-region
  rule, completion-boundary exception and collision sampling time.
- Evidence: [Tetris decomposition](../games/s-z/tetris.md) and
  [Rush Hour decomposition](../games/m-r/rush-hour.md).
- Novelty: not assessed.

## CON-008 — Terminal active-element entry obstruction

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an attempt ends when required fixed occupancy prevents a newly
  introduced active element from establishing a playable placement in its
  entry region.
- Includes: the NES Tetris top-out condition reached when a spawned piece locks
  while overlapping the existing stack.
- Excludes: exposing a concealed hazard; exhausting a move counter; a high
  stack that still permits the incoming element to continue play.
- Parameters: entry region, overlap test and exact termination timing.
- Evidence: [Tetris decomposition](../games/s-z/tetris.md).
- Novelty: not assessed.

## CON-009 — Immutable given assignments

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: some positions begin with visible assigned values that constrain
  the solution and cannot be changed by the player's assignment action.
- Includes: the printed clue digits in a standard Sudoku puzzle; the thirteen
  initially coloured, uneditable regions of the scoped Map control; the 47
  printed digits in the scoped Filling control.
- Excludes: player-entered tentative values; concealed values revealed later;
  fixed obstacles that carry no value from the assignment domain.
- Parameters: number, placement and symmetry of the given assignments.
- Evidence: [Sudoku decomposition](../games/s-z/sudoku.md) and
  [Map decomposition](../games/m-r/map.md), and
  [Filling decomposition](../games/a-f/filling.md).
- Novelty: not assessed.

## CON-010 — All-different unit coverage

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: every declared unit must contain each symbol in the finite domain
  exactly once, so assigning a symbol excludes it from every other position in
  each unit containing that position.
- Includes: the row, column and 3 × 3 block constraints of standard 9 × 9
  Sudoku; the row and column constraints of scoped 6 × 6 Keen; the complete
  16-cell Signpost field covering ordinal labels 1 through 16 exactly once.
- Excludes: approximate totals; pairwise inequality without complete domain
  coverage; exact local counts of concealed hazards.
- Parameters: symbol domain, unit size, unit topology and overlap pattern.
- Evidence: [Sudoku decomposition](../games/s-z/sudoku.md),
  [Keen decomposition](../games/g-l/keen.md), and
  [Signpost decomposition](../games/s-z/signpost.md).
- Novelty: not assessed.

## CON-011 — Exclusive occupancy with static barriers

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each traversable position may contain at most one occupying
  entity, and declared barrier positions cannot be entered or displaced.
- Includes: Sokoban floor cells occupied by at most the keeper or one crate,
  with walls blocking both; Into the Breach units ending on exclusive cells
  while declared terrain and unit traits constrain traversal; Fights in Tight
  Spaces occupants ending on exclusive arena cells while walls and invalid
  boundaries constrain movement; each local
  Patrick's Parabox grid cell holding at most one occupant with walls fixed;
  Stephen's Sausage Roll player, fork and sausage cells requiring exclusive
  compatible occupancy while grills block some entity classes but support the
  sausage; Snakebird terrain and current body cells blocking head entry while
  every ordered body segment occupies a distinct cell; Can of Wormholes walls
  and current worm segments rejecting endpoint entry while segments remain
  exclusively placed; A Monster's Expedition rock and stump cells stopping
  log motion while its monster, log and bridge occupy compatible positions.
- Excludes: finite capacity alone; compatibility-based collision merging;
  invariant restrictions over otherwise representable arrangements.
- Parameters: board topology, barrier geometry and occupying entity classes.
- Evidence: [Sokoban decomposition](../games/s-z/sokoban.md) and
  [Into the Breach decomposition](../games/g-l/into-the-breach.md), and
  [Fights in Tight Spaces decomposition](../games/a-f/fights-in-tight-spaces.md), and
  [Patrick's Parabox decomposition](../games/m-r/patricks-parabox.md), and
  [Stephen's Sausage Roll decomposition](../games/s-z/stephens-sausage-roll.md),
  [Snakebird decomposition](../games/s-z/snakebird.md), and
  [Tactical Breach Wizards decomposition](../games/s-z/tactical-breach-wizards.md), and
  [Can of Wormholes decomposition](../games/a-f/can-of-wormholes.md), and
  [A Monster's Expedition decomposition](../games/a-f/a-monsters-expedition.md).
- Novelty: not assessed.

## CON-012 — Push-only access geometry

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a movable object may change position only when the agent can
  occupy the position immediately behind it and the position immediately ahead
  is free; only one object may be displaced and pulling is unavailable.
- Includes: the single-crate push restriction in Sokoban; reaching the chosen
  side of one A Monster's Expedition log before tipping or rolling it.
- Excludes: direct object selection; pulling from an adjacent cell; pushing a
  chain of two or more objects; automatic gravity.
- Parameters: adjacency topology, object count per push and access direction.
- Evidence: [Sokoban decomposition](../games/s-z/sokoban.md) and
  [A Monster's Expedition decomposition](../games/a-f/a-monsters-expedition.md).
- Novelty: not assessed.

## CON-013 — Irrecoverable objective deadlock

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a legal action can reach a non-terminal state from which the
  completion objective is unreachable, even though other legal actions may
  remain available.
- Includes: pushing a Sokoban crate into a non-goal corner from which it cannot
  be pulled or redirected; making a Peg Solitaire jump that leaves a board
  position from which the one-centre-peg target is unreachable even if legal
  jumps remain; stranding a required Patrick's Parabox occupant from its goal
  within the current world state despite remaining walking moves; consuming
  needed snow or stranding a required A Good Snowman Is Hard to Build ball
  while ordinary monster movement remains available; growing or folding a
  Snakebird into a pose from which fruit or exit is unreachable despite other
  legal head moves; settling the only A Monster's Expedition log in water with
  an orientation that leaves walking possible but denies the target bridge.
- Excludes: an explicit terminal-loss transition; a reversible setback; a state
  that merely requires more moves than expected.
- Parameters: deadlock pattern, target equivalence and whether the system
  detects the deadlock.
- Evidence: [Sokoban decomposition](../games/s-z/sokoban.md) and
  [Peg Solitaire decomposition](../games/m-r/peg-solitaire.md), and
  [Patrick's Parabox decomposition](../games/m-r/patricks-parabox.md), and
  [A Good Snowman Is Hard to Build decomposition](../games/a-f/a-good-snowman-is-hard-to-build.md),
  [Snakebird decomposition](../games/s-z/snakebird.md), and
  [A Monster's Expedition decomposition](../games/a-f/a-monsters-expedition.md).
- Novelty: not assessed.

## CON-014 — Exposed-only stack access

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: only the currently exposed end element of an ordered stack may
  be transferred directly, so deeper elements require removal of every element
  above them.
- Includes: access to the bottom exposed card of a FreeCell cascade; access to
  the contiguous top colour segment of a Water Sort tube.
- Excludes: concealed contents; selecting any visible element regardless of
  depth; moving an already legal ordered run as a state-equivalent macro.
- Parameters: stack orientation, accessible end and whether compound transfers
  are interface shortcuts.
- Evidence: [FreeCell decomposition](../games/a-f/freecell.md) and
  [Water Sort decomposition](../games/s-z/water-sort.md).
- Novelty: not assessed.

## CON-015 — Bounded single-element temporary buffer

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a fixed set of temporary storage zones may each hold at most one
  element and impose no ordering relation among their occupants.
- Includes: the four free cells in standard FreeCell.
- Excludes: a tableau column that may hold an ordered stack; generic finite
  board capacity; a hand whose contents are not individually accessible.
- Parameters: number of buffers, accepted element classes and retrieval rule.
- Evidence: [FreeCell decomposition](../games/a-f/freecell.md).
- Novelty: not assessed.

## CON-016 — Alternating-colour descending tableau build

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an element may be placed on a tableau stack only when its rank is
  exactly one lower than the exposed destination and its colour differs from
  that destination.
- Includes: placing a red five on a black six in standard FreeCell.
- Excludes: same-suit descending construction; any lower rank; foundation
  construction; placement into an empty cascade.
- Parameters: rank step, colour classes and empty-stack acceptance.
- Evidence: [FreeCell decomposition](../games/a-f/freecell.md).
- Novelty: not assessed.

## CON-017 — Same-suit ascending foundation build

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each completion stack accepts cards from one suit in exact
  ascending rank order from its lowest rank to its highest.
- Includes: building a FreeCell foundation from ace through king by suit.
- Excludes: alternating-colour tableau construction; placing a higher card
  before its lower same-suit predecessor; score-only collection zones.
- Parameters: suit classes, rank order and starting rank.
- Evidence: [FreeCell decomposition](../games/a-f/freecell.md).
- Novelty: not assessed.

## CON-018 — Orthogonally coupled ordered-run satisfaction

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: every binary cell assignment must simultaneously belong to a row
  pattern and a column pattern whose filled runs have the declared lengths and
  order, with at least one empty cell between consecutive runs.
- Includes: satisfying every horizontal and vertical clue sequence in a
  classic black-and-white Nonogram.
- Excludes: an exact count that omits run order; a constraint applied along only
  one axis; all-different symbol coverage; the visible clue values themselves.
- Parameters: grid dimensions, line topology, binary values, run sequences and
  minimum separator length.
- Evidence: [Nonogram decomposition](../games/m-r/nonogram.md).
- Novelty: not assessed.

## CON-019 — Match-valid adjacent swap

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an ordinary adjacent-element exchange is accepted as a
  state-changing move only when the resulting board contains a declared
  horizontal or vertical contiguous group of at least the minimum same-type
  size involving the exchange.
- Includes: a Royal Match colour-item swap that creates a group of at least
  three same-coloured items.
- Excludes: activating a board power-up; non-adjacent exchange; a legal swap
  whose result need not match; automatic cascade formation.
- Parameters: minimum group size, line directions, special-element exceptions
  and invalid-swap feedback.
- Evidence: [Royal Match decomposition](../games/m-r/royal-match.md).
- Novelty: not assessed.

## CON-020 — Finite action budget with terminal exhaustion

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an attempt begins with a finite action allowance, accepted
  chargeable actions reduce it, and reaching zero before the completion
  objective is satisfied ends the attempt unsuccessfully.
- Includes: the displayed move limit of a standard Royal Match level; the
  remaining scoring Hands in a Balatro Blind; the ten proposal rows of the
  scoped compact Mastermind board; Wordle's six accepted guess rows.
- Excludes: elapsed real time; optional solution-efficiency scoring; a resource
  that can reach zero without terminating the attempt.
- Parameters: initial allowance, charged action classes, extension rules and
  exact objective-check timing.
- Evidence: [Royal Match decomposition](../games/m-r/royal-match.md) and
  [Balatro decomposition](../games/a-f/balatro.md), and
  [Mastermind decomposition](../games/m-r/mastermind.md), and
  [Wordle decomposition](../games/s-z/wordle.md).
- Novelty: not assessed.

## CON-021 — Per-container occupancy capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each declared container has a fixed unit capacity, and no
  transfer may increase its occupancy beyond that capacity.
- Includes: four-unit tubes in the scoped Water Sort ruleset.
- Excludes: total board capacity without container boundaries; a one-element
  free cell; a move budget; a container whose capacity expands during play.
- Parameters: capacity per container, heterogeneous capacities and whether
  partial transfers are permitted.
- Evidence: [Water Sort decomposition](../games/s-z/water-sort.md).
- Novelty: not assessed.

## CON-022 — Empty-or-matching-top destination compatibility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a container may receive the accessible source type only when it
  is empty or its current exposed top type equals the source type, in addition
  to having remaining capacity.
- Includes: pouring blue water into an empty Water Sort tube or onto exposed
  blue water.
- Excludes: pouring onto a different exposed colour; compatibility based only
  on available capacity; matching elements that merge or disappear.
- Parameters: type domain, empty-container rule and any locked-complete rule.
- Evidence: [Water Sort decomposition](../games/s-z/water-sort.md).
- Novelty: not assessed.

## CON-023 — Side-owned piece control

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: on a participant's turn, only pieces assigned to that participant
  may be selected for movement, while opposing pieces may only be affected
  through declared interaction rules.
- Includes: White moving only white pieces and Black moving only black pieces
  in chess.
- Excludes: a single player controlling every movable piece; temporarily
  acquiring direct control of an opposing piece; turn order itself.
- Parameters: number of sides, ownership classes and control-transfer rules.
- Evidence: [Chess decomposition](../games/a-f/chess.md).
- Novelty: not assessed.

## CON-024 — Piece-class movement and line obstruction

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: each piece class has a declared destination geometry, and pieces
  with line-based movement cannot pass through intervening occupancy unless
  their class explicitly permits it.
- Includes: chess rook, bishop, queen, knight, king and pawn movement, including
  the knight's ability to cross intervening squares; Rush Hour cars and trucks
  remaining on their initial horizontal or vertical axis and stopping before
  intervening vehicles.
- Excludes: one shared adjacency rule for every piece; collision constraints on
  a freely transformed multi-cell object; ownership and king safety.
- Parameters: piece classes, movement vectors, path rule, invariant or mutable
  orientation, directionality and initial-move exceptions.
- Evidence: [Chess decomposition](../games/a-f/chess.md) and
  [Rush Hour decomposition](../games/m-r/rush-hour.md).
- Novelty: not assessed.

## CON-025 — Own-king attack prohibition

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a move is illegal when its resulting position leaves or places
  the moving side's designated royal piece under attack.
- Includes: rejecting a chess move that exposes one's king or fails to answer
  an existing check; attack restrictions on castling transit and destination.
- Excludes: avoiding loss as strategy when the move remains legal; capturing
  the opponent's king; generic collision or occupancy rules.
- Parameters: royal piece, attack relation and compound-move transit test.
- Evidence: [Chess decomposition](../games/a-f/chess.md).
- Novelty: not assessed.

## CON-026 — History-sensitive position rights and counters

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: legal options or terminal evaluation depend on public facts from
  the move sequence that are not recoverable from piece placement alone.
- Includes: chess castling rights, one-reply en-passant eligibility, position
  occurrence count and the count since the last pawn move or capture.
- Excludes: concealed history; current occupancy that fully determines
  legality; an external clock or score counter.
- Parameters: retained event types, expiry rule, equivalence test and threshold.
- Evidence: [Chess decomposition](../games/a-f/chess.md).
- Novelty: not assessed.

## CON-027 — Non-winning terminal draw predicate

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: play can terminate with neither side winning when a declared
  position or public-history predicate is satisfied.
- Includes: chess stalemate, dead position, automatic fivefold repetition and
  the automatic 75-move rule.
- Excludes: a player-negotiated draw; resignation; a temporary state from which
  winning remains legally possible and no threshold has been reached.
- Parameters: terminal predicates, repetition threshold, no-progress threshold
  and precedence of a simultaneous win.
- Evidence: [Chess decomposition](../games/a-f/chess.md).
- Novelty: not assessed.

## CON-028 — Fixed paired-endpoint identity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: immutable labelled endpoints occur in declared pairs, and a
  completed route is valid only when its two ends are the matching pair.
- Includes: connecting the two dots of one colour in Flow Free; joining the two
  hollow terminals of one LYNE shape family.
- Excludes: connecting arbitrary terminals; a route whose destination is not
  fixed by its source identity; movable endpoints.
- Parameters: number of pairs, label domain and endpoint placement.
- Evidence: [Flow Free decomposition](../games/a-f/flow-free.md), and
  [LYNE decomposition](../games/g-l/lyne.md).
- Novelty: not assessed.

## CON-029 — Topology-contiguous simple path

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each route is one unbranched sequence of distinct board positions
  in which every consecutive pair is adjacent under the instance's declared
  path topology.
- Includes: a classic Flow Free pipe turning through horizontally or vertically
  adjacent squares without branching or revisiting a cell; one Cosmic Express
  route traversing logically edge-adjacent isometric grid cells without a
  junction, revisit or self-crossing; a The Witness trace following adjacent
  grid-graph vertices from a start circle to an end cap without branching,
  revisiting or self-crossing; a LYNE route using horizontal, vertical or
  diagonal neighbour links among its displayed shape positions; one Signpost
  sequence visiting distinct cells under directed arrow-ray adjacency; one
  Strands word path changing direction across horizontal, vertical or diagonal
  neighbours without revisiting a letter cell.
- Excludes: adjacency not declared by the instance; branched networks;
  disconnected cells of one route; paths that leave and re-enter the board.
- Parameters: adjacency topology, turn count, route length and board boundary.
- Evidence: [Flow Free decomposition](../games/a-f/flow-free.md) and
  [Cosmic Express decomposition](../games/a-f/cosmic-express.md), and
  [The Witness decomposition](../games/s-z/the-witness.md), and
  [LYNE decomposition](../games/g-l/lyne.md), and
  [Signpost decomposition](../games/s-z/signpost.md), and
  [Strands decomposition](../games/s-z/strands.md).
- Novelty: not assessed.

## CON-030 — Exclusive path-cell occupancy

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: every ordinary board position may belong to at most one completed
  route, so distinct routes cannot cross or overlap there; any explicitly
  shared junction is a separately declared exception with its own capacity.
- Includes: non-crossing, non-overlapping Flow Free pipes on a classic board.
- Includes: LYNE shape positions remaining exclusive except for neutral nexus
  nodes that explicitly admit several route traversals.
- Includes: horizontal and vertical Bridges corridors being unable to occupy
  the same ordinary intervening position.
- Includes: distinct accepted Strands theme-word paths claiming disjoint letter
  cells in the final grid partition.
- Excludes: unrestricted crossing; bridge cells carrying two routes on separate
  layers; ordinary piece occupancy without route continuity.
- Parameters: position capacity, permitted bridge classes and endpoint sharing.
- Evidence: [Flow Free decomposition](../games/a-f/flow-free.md), and
  [LYNE decomposition](../games/g-l/lyne.md), and
  [Bridges decomposition](../games/a-f/bridges.md), and
  [Strands decomposition](../games/s-z/strands.md).
- Novelty: not assessed.

## CON-031 — Shared-input simultaneous controllability

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: membership in a current controlled set makes every member receive
  the same directional or jump input simultaneously, even when only one member
  carries a privileged interaction or viewpoint locus.
- Includes: zero, one or multiple Baba Is You objects controlled through active
  `NOUN IS YOU` rules; every extant The Swapper body receiving the active
  body's movement and jump commands.
- Excludes: permanent control of one designated avatar only; autonomous
  movement without player input; issuing separate commands to selected units.
- Parameters: membership rule, controlled classes or instances, privileged
  locus, input channels and simultaneous collision handling.
- Evidence: [Baba Is You decomposition](../games/a-f/baba-is-you.md) and
  [The Swapper decomposition](../games/s-z/the-swapper.md).
- Novelty: not assessed.

## CON-032 — Property-conditioned movement blocking

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: entry into a cell is blocked by an occupant only while that
  occupant currently bears the declared blocking property; otherwise spatial
  overlap may be permitted.
- Includes: `STOP`-assigned objects blocking movement in Baba Is You until the
  active rule is broken or changed.
- Excludes: permanent static barriers; universal exclusive occupancy; blocking
  caused solely by an unmovable push chain.
- Parameters: blocking property, overlap layers, property precedence and
  interaction with simultaneous movement.
- Evidence: [Baba Is You decomposition](../games/a-f/baba-is-you.md).
- Novelty: not assessed.

## CON-033 — Contiguous push-chain free-end requirement

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a contiguous chain of pushable occupants can shift only when
  every member can move in the commanded direction and the cell beyond the
  chain accepts the final member.
- Includes: pushing several aligned text or `PUSH` objects by one cell in Baba
  Is You.
- Excludes: a push restricted to exactly one object; pulling; chain movement
  through a blocking boundary; remote displacement.
- Parameters: chain length, cell occupancy layers, accepted destination and
  simultaneous pushes.
- Evidence: [Baba Is You decomposition](../games/a-f/baba-is-you.md).
- Novelty: not assessed.

## CON-034 — Per-unit move-then-ability allowance

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: during one player phase, each controlled unit may relocate at
  most once and use at most one ability, with relocation unavailable after
  that unit commits its ability.
- Includes: ordering the movement and weapon or repair action of each available
  mech in Into the Breach.
- Excludes: a shared pool of interchangeable action points; one global move
  limit; real-time cooldowns.
- Parameters: unit count, movement allowance, ability count, action order and
  undo boundary.
- Evidence: [Into the Breach decomposition](../games/g-l/into-the-breach.md).
- Novelty: not assessed.

## CON-035 — Finite mission-round horizon

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a tactical attempt ends successfully after a declared finite
  number of rounds if its protected failure condition has not occurred.
- Includes: surviving the bounded turn count of an Into the Breach battle.
- Excludes: a finite budget of player moves spent one action at a time; an
  endless survival mode; an external speedrun timer.
- Parameters: round count, final-phase boundary and early-completion cases.
- Evidence: [Into the Breach decomposition](../games/g-l/into-the-breach.md).
- Novelty: not assessed.

## CON-036 — Shared infrastructure depletion failure

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: damage to protected infrastructure reduces one shared integrity
  resource, and reaching zero terminates the attempt regardless of how many
  controlled units remain operational.
- Includes: civilian-building damage reducing the Power Grid to zero in Into
  the Breach.
- Excludes: individual unit health; a score that may fall without terminating
  play; the objective of preserving the resource above zero.
- Parameters: starting integrity, damage amounts, resistance exceptions and
  terminal threshold.
- Evidence: [Into the Breach decomposition](../games/g-l/into-the-breach.md).
- Novelty: not assessed.

## CON-037 — Base-complement or equal-rank merge compatibility

- Lifecycle: `Merged`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: historical Threes-specific form of declared pairwise merge
  compatibility, merged into `CON-002` after equality-only and base-complement
  relations were confirmed to be parameters of the same legality predicate.
- Includes: historical references to `1 + 2 → 3`, `3 + 3 → 6` and the
  continuing Threes rank sequence.
- Excludes: new game signatures; use `CON-002` for pairwise collision-merge
  eligibility and `SYS-002` for the automatic replacement transition.
- Parameters: none; preserved as a lifecycle alias.
- Evidence: [Threes decomposition](../games/s-z/threes.md).
- Merged into: `CON-002` by
  [`TAXONOMY_CHANGE_004`](../../research/taxonomy-changes/TAXONOMY_CHANGE_004.md).
- Novelty: not assessed.

## CON-038 — Opposite-edge moved-line spawn eligibility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: after a valid directional shift, a successor may enter only from
  the edge opposite the movement direction and only into a line that changed
  during that shift.
- Includes: the constrained candidate entry cells for a new Threes card.
- Excludes: choosing any empty board cell; a fixed single entry position;
  insertion into a line that did not move or merge.
- Parameters: eligible lines, entry edge and random selection among candidates.
- Evidence: [Threes decomposition](../games/s-z/threes.md).
- Novelty: not assessed.

## CON-039 — Mandatory supplied-head commitment

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the current first element of a supplied sequence must be
  committed before later elements become available; the player may not reorder,
  store, skip or discard it.
- Includes: using the bottom Pipe Dream dispenser piece next; consuming
  Dorfromantik's current tile while visible successors remain preview-only.
- Excludes: choosing any item from a hand; freely skipping an unwanted current
  element; whether the current element may be rotated or transformed before
  commitment, which belongs to the action boundary.
- Parameters: sequence order, preview depth, storage and discard policy.
- Evidence: [Pipe Mania decomposition](../games/m-r/pipe-mania.md) and
  [Dorfromantik decomposition](../games/a-f/dorfromantik.md).
- Novelty: not assessed.

## CON-040 — Port-compatible flow continuation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a flow may advance from one occupied cell to the next only when
  the current tile has an exit toward that neighbour and the neighbouring tile
  has a reciprocal entry port.
- Includes: straight and corner Pipe Dream sections conducting Flooz only
  through their printed connections, with crossover channels continuing
  straight.
- Excludes: visual adjacency without matching ports; branching into every open
  exit; endpoint identity between several player-drawn routes.
- Parameters: port set, directionality, crossover channels and branch policy.
- Evidence: [Pipe Mania decomposition](../games/m-r/pipe-mania.md).
- Novelty: not assessed.

## CON-041 — Flow-locked placed tile

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an ordinary placed tile may be replaced only before the active
  flow enters it; once filled, its position and orientation are immutable for
  the remainder of the attempt.
- Includes: blasting an unfilled Pipe Dream pipe while prohibiting replacement
  after Flooz fills it.
- Excludes: globally immutable givens; undo after a completed attempt; a tile
  locked immediately on placement without a flow boundary.
- Parameters: lock trigger, replaceable tile classes, penalty and replacement
  delay.
- Evidence: [Pipe Mania decomposition](../games/m-r/pipe-mania.md).
- Novelty: not assessed.

## CON-042 — Open-end flow termination

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the current attempt terminates when an advancing flow reaches a
  tile exit without a reciprocal traversable continuation, including a vacant
  cell, incompatible tile or board boundary.
- Includes: a Pipe Dream round ending when Flooz reaches the open end of the
  constructed pipeline.
- Excludes: voluntary early stopping; a recoverable leak that preserves the
  same attempt; completion merely because a target distance was reached.
- Parameters: terminal exit classes, grace period and evaluation order against
  the minimum-distance objective.
- Evidence: [Pipe Mania decomposition](../games/m-r/pipe-mania.md).
- Novelty: not assessed.

## CON-043 — Bounded visible hand and commit size

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the player may hold at most a declared number of visible cards
  and may commit no more than a smaller declared subset in one play or discard.
- Includes: Balatro's ordinary hand-size limit and one-to-five-card play or
  discard selection; Fights in Tight Spaces exposing a bounded current hand
  and committing one held action card per play; Slay the Spire exposing a
  bounded combat hand and committing one held card per ordinary play.
- Excludes: a one-card temporary buffer; hidden hand contents; an unlimited
  subset selected directly from the draw pile.
- Parameters: hand capacity, minimum and maximum commit size and effects that
  alter either limit.
- Evidence: [Balatro decomposition](../games/a-f/balatro.md),
  [Fights in Tight Spaces decomposition](../games/a-f/fights-in-tight-spaces.md),
  and [Slay the Spire decomposition](../games/s-z/slay-the-spire.md).
- Novelty: not assessed.

## CON-044 — Finite non-terminal redraw allowance

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an attempt begins with a finite allowance for discard-and-redraw
  actions; spending the final allowance removes that action option but does not
  itself terminate the attempt.
- Includes: Balatro's displayed Discards count within one Blind.
- Excludes: the scoring-Hand allowance whose exhaustion causes failure;
  unlimited redraw; a discarded card count rather than action count.
- Parameters: initial allowance, cards per discard, modifiers and refresh
  boundary.
- Evidence: [Balatro decomposition](../games/a-f/balatro.md).
- Novelty: not assessed.

## CON-045 — Ranked card-pattern predicates

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: rank, suit, equality and sequence relations define a hierarchy of
  recognised card subsets whose more specific satisfied predicate takes
  precedence over contained lower predicates.
- Includes: Balatro's standard High Card through Straight Flush poker-hand
  relations in the scoped Blind.
- Excludes: the automatic act of classifying a committed subset; betting-hand
  comparison against an opponent; arbitrary player-authored patterns.
- Parameters: rank order, suit set, ace treatment, pattern list and precedence.
- Evidence: [Balatro decomposition](../games/a-f/balatro.md).
- Novelty: not assessed.

## CON-046 — Fixed-capacity ordered modifier tableau

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: persistent modifiers occupy a bounded ordered set of slots, and
  their spatial order may change the result of a later automatic resolution.
- Includes: a Balatro Joker row in which additive and multiplicative scoring
  effects can be reordered within the available Joker slots.
- Excludes: an unordered inventory; modifiers consumed when played as part of
  the scoring hand; visible rule text manipulated into grammar.
- Parameters: slot count, modifier classes, reorder permissions and inactive
  slots.
- Evidence: [Balatro decomposition](../games/a-f/balatro.md).
- Novelty: not assessed.

## CON-047 — Finite reassignable network inventory

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: route, vehicle and infrastructure asset classes exist in finite
  counts, and deployed reusable assets cannot be used elsewhere until removed
  or reassigned.
- Includes: Mini Metro lines, locomotives, carriages, tunnels or bridges and
  interchanges available in inventory or deployed on the map; detachable
  green or Balloon Goo that cannot support another World of Goo location until
  reclaimed from its current attachment; Tin Hearts prism blocks and routing
  devices that must be moved away from one route position before serving at
  another.
- Excludes: a consumable action budget; fixed board occupancy alone; unlimited
  cosmetic route colours.
- Parameters: asset classes, initial counts, reclaim delay and per-map limits.
- Evidence: [Mini Metro decomposition](../games/m-r/mini-metro.md) and
  [World of Goo decomposition](../games/s-z/world-of-goo.md), and
  [Tin Hearts decomposition](../games/s-z/tin-hearts.md).
- Novelty: not assessed.

## CON-048 — Unbranched ordered route topology

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: each named service line is one ordered station sequence traversed
  by its assigned vehicles and cannot contain a branch with three independent
  continuations.
- Includes: open Mini Metro lines and permitted closed loops, with transfers
  formed by multiple named lines sharing a station; circular Cities: Skylines
  public-transport lines whose stops form one ordered route.
- Excludes: arbitrary branching rail graphs within one line; simple paths that
  prohibit shared transfer nodes; pipe-port flow networks.
- Parameters: loop permission, station revisit rule, maximum stops and route
  geometry rendering.
- Evidence: [Mini Metro decomposition](../games/m-r/mini-metro.md) and
  [Cities: Skylines decomposition](../games/a-f/cities-skylines.md).
- Novelty: not assessed.

## CON-049 — Geography-gated crossing consumption

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a route segment that crosses declared impassable geography is
  legal only when it consumes one available crossing asset for as long as that
  segment remains deployed.
- Includes: Mini Metro tunnel or bridge use across map water.
- Excludes: ordinary same-bank segments; visual line intersections at transfer
  stations; permanent walls that no resource can cross.
- Parameters: obstacle regions, crossing count, reclamation and map-specific
  bridge or tunnel terminology.
- Evidence: [Mini Metro decomposition](../games/m-r/mini-metro.md).
- Novelty: not assessed.

## CON-050 — Capacity-bounded passenger pickup

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a vehicle may carry only a bounded number of demand units, so
  eligible waiting units remain queued when available onboard capacity is
  exhausted.
- Includes: Mini Metro locomotive capacity enlarged by assigned carriages; the
  scoped one-seat Cosmic Express carriage leaving another alien waiting until
  its current passenger alights; bounded bus, metro and train vehicle capacity
  in Cities: Skylines.
- Excludes: station crowd capacity; total vehicle inventory; route length.
- Parameters: base capacity, carriage increment, pickup priority and special
  rolling stock.
- Evidence: [Mini Metro decomposition](../games/m-r/mini-metro.md),
  [Cosmic Express decomposition](../games/a-f/cosmic-express.md) and
  [Cities: Skylines decomposition](../games/a-f/cities-skylines.md).
- Novelty: not assessed.

## CON-051 — Type-coded destination completion

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each demand unit names a destination class, and it leaves the
  transport system only upon reaching a service node of the matching class.
- Includes: a square Mini Metro passenger completing its trip at a square
  station, possibly after automatic transfers; a Cosmic Express alien leaving
  the carriage at a compatible same-colour home.
- Excludes: any connected node satisfying delivery; player-selected passenger
  destinations; colour used only to identify a route.
- Parameters: destination-class encoding, rare classes, route choice and
  transfer eligibility.
- Evidence: [Mini Metro decomposition](../games/m-r/mini-metro.md) and
  [Cosmic Express decomposition](../games/a-f/cosmic-express.md).
- Novelty: not assessed.

## CON-052 — Sustained service-node overload termination

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: exceeding a node's waiting-demand capacity starts a visible
  grace countdown, relief can arrest or reverse it, and allowing any countdown
  to fill ends the session.
- Includes: Classic-mode Mini Metro station overcrowding; a Mini Motorways
  destination retaining excess pins until its visible overload timer fills.
- Excludes: immediate failure at the first excess unit; vehicle capacity;
  non-terminal congestion penalties; a fixed external time limit.
- Parameters: station capacity, grace duration, recovery rate, train-presence
  interaction and interchange capacity.
- Evidence: [Mini Metro decomposition](../games/m-r/mini-metro.md) and
  [Mini Motorways decomposition](../games/m-r/mini-motorways.md).
- Novelty: not assessed.

## CON-053 — Occupied-middle empty-landing jump predicate

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a relocation is legal only across three collinear addressable
  positions whose source and adjacent middle positions are occupied and whose
  destination two steps away is empty.
- Includes: horizontal or vertical jumps on the traditional English Peg
  Solitaire board.
- Excludes: diagonal jumps; jumping over an empty middle position; landing on
  an occupied position; moving only one step.
- Parameters: permitted directions, topology and jump distance.
- Evidence: [Peg Solitaire decomposition](../games/m-r/peg-solitaire.md).
- Novelty: not assessed.

## CON-054 — Forward-only monotonic active-set reduction

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: every successful ordinary forward action removes a non-empty
  bounded set of active puzzle elements, and no ordinary forward action
  restores a removed element or increases that active set.
- Includes: traditional Peg Solitaire without reverse jumps, where each jump
  removes exactly one peg; HOOK levels 1–7, where an accepted trigger removes
  its one or several linked line mechanisms.
- Excludes: an interface undo; reversible “unjump” variants; games whose count
  can both increase and decrease through ordinary actions.
- Parameters: initial active set, per-action removal multiplicity, element
  identity and reverse-move policy.
- Evidence: [Peg Solitaire decomposition](../games/m-r/peg-solitaire.md) and
  [HOOK decomposition](../games/g-l/hook.md).
- Novelty: not assessed.

## CON-055 — No-jump terminal exhaustion

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: play terminates when the current occupancy contains no legal
  source-middle-destination jump, whether or not the target configuration has
  been reached.
- Includes: an English Peg Solitaire position with multiple isolated pegs but
  no `occupied–occupied–empty` triple.
- Excludes: a finite move counter; voluntary stopping; a non-terminal state
  with no action from one optional action class.
- Parameters: legal-jump predicate and success evaluation order.
- Evidence: [Peg Solitaire decomposition](../games/m-r/peg-solitaire.md).
- Novelty: not assessed.

## CON-056 — Adjacent-frontier expanding placement

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: every new tile must occupy an empty position sharing at least one
  boundary with the connected placed landscape, while successful placements
  create further addressable frontier positions rather than consuming a fixed
  board capacity.
- Includes: extending Dorfromantik's hex landscape one adjacent tile at a time.
- Excludes: placement anywhere on a fixed grid; tracing through existing cells;
  a pre-declared finite set of board positions (`CON-001`).
- Parameters: cell topology, minimum shared boundaries and any world border.
- Evidence: [Dorfromantik decomposition](../games/a-f/dorfromantik.md).
- Novelty: not assessed.

## CON-057 — Mandatory supply-head commitment with free orientation

- Lifecycle: `Merged`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: historical Dorfromantik-specific form of mandatory supplied-head
  commitment, merged into `CON-039` after orientation was confirmed to be an
  Action parameter rather than a second Constraint boundary.
- Includes: historical references to consuming Dorfromantik's current tile.
- Excludes: new game signatures; use `CON-039` for the shared commitment rule
  and the relevant Action gene for transform permission.
- Parameters: none; preserved as a lifecycle alias.
- Evidence: [Dorfromantik decomposition](../games/a-f/dorfromantik.md).
- Merged into: `CON-039` by
  [`TAXONOMY_CHANGE_002`](../../research/taxonomy-changes/TAXONOMY_CHANGE_002.md).
- Novelty: not assessed.

## CON-058 — Typed shared-edge compatibility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each touching tile boundary compares two typed edge segments;
  compatible types connect into one relation, incompatible types do not or
  make that adjacency illegal, and declared corridor or port types may
  additionally forbid blocked endings.
- Includes: Dorfromantik matching forests, houses, fields, water, rivers and
  railways across adjacent hex edges, including stricter river and rail exits.
- Includes: Carto permitting square map fragments to touch only where their
  road, river, forest, plain or other terrain boundary patterns match.
- Includes: Net requiring a port on one tile edge to face a reciprocal port on
  its orthogonal neighbour, with no outward port at a non-wrapping boundary.
- Includes: Netslide evaluating the same reciprocal tile ports against a
  stationary easy-mode barrier graph after every line permutation.
- Excludes: reciprocal pipe ports carrying a live directed flow whose timing
  and termination matter; colour-only endpoint identity; visual adjacency with
  no mechanical evaluation.
- Parameters: tile topology, edge-type vocabulary, compatibility relation,
  corridor exceptions and whether a mismatch is forbidden or merely penalised.
- Evidence: [Dorfromantik decomposition](../games/a-f/dorfromantik.md),
  [Carto decomposition](../games/a-f/carto.md), and
  [Net decomposition](../games/m-r/net.md), and
  [Netslide decomposition](../games/m-r/netslide.md).
- Novelty: not assessed.

## CON-059 — Replenishable finite supply with exhaustion termination

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: each ordinary action consumes one element from a finite supply,
  qualifying play can add elements back during the same attempt, and the
  attempt terminates only when no supplied element remains to enable another
  action.
- Includes: Dorfromantik Classic mode ending when its tile stack is empty while
  quests and perfect placements can extend that stack.
- Excludes: a strictly decreasing action allowance (`CON-020`); a finite
  optional allowance whose exhaustion leaves other actions available; an
  unlimited creative supply.
- Parameters: initial supply, reward quantities, maximum supply and terminal
  evaluation order.
- Evidence: [Dorfromantik decomposition](../games/a-f/dorfromantik.md).
- Novelty: not assessed.

## CON-060 — Irreversible support-link severing

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a severed support link is permanently removed from the current
  attempt, cannot transmit force again and cannot be restored by another
  ordinary forward action.
- Includes: a cut Cut the Rope rope remaining absent until level restart.
- Excludes: toggling a reusable connection; replacing an unfilled tile;
  interface undo; removing active material on every action regardless of the
  selected target.
- Parameters: cuttable link classes, multi-cut gestures and restart boundary.
- Evidence: [Cut the Rope decomposition](../games/a-f/cut-the-rope.md).
- Novelty: not assessed.

## CON-061 — Terminal required-object boundary escape

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the current attempt fails when a required moving puzzle object
  leaves the playable supported spatial boundary before its completion role is
  satisfied.
- Includes: Cut the Rope ending unsuccessfully when the candy falls outside
  the level canvas; a Stephen's Sausage Roll sausage falling into surrounding
  water before all its faces are correctly cooked; a required Snakebird falling
  beyond supported Level 1 space before entering the exit; a complete required
  Can of Wormholes body dissolving after it loses platform support.
- Excludes: recoverable offscreen motion; fixed-board entry obstruction;
  exposing a concealed hazard; voluntary restart.
- Parameters: boundary geometry, required object, support rule, completion-
  check precedence and restart behaviour.
- Evidence: [Cut the Rope decomposition](../games/a-f/cut-the-rope.md) and
  [Stephen's Sausage Roll decomposition](../games/s-z/stephens-sausage-roll.md),
  [Snakebird decomposition](../games/s-z/snakebird.md), and
  [Can of Wormholes decomposition](../games/a-f/can-of-wormholes.md).
- Novelty: not assessed.

## CON-062 — Static facility-footprint placement compatibility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: persistent machine or facility components may be committed only
  when their declared static footprints and exclusive anchor positions do not
  overlap an incompatible placed component, terrain locus or fixed port.
- Includes: Opus Magnum preventing arm bases, glyphs, tracks and reagent or
  product ports from occupying forbidden shared hexes while allowing declared
  exceptions such as a track beneath an arm base; Infinifactory preventing a
  conveyor or support voxel from overlapping an incompatible component, fixed
  hatch, output device or immutable environment footprint; Factorio rejecting
  a live entity whose footprint overlaps an incompatible entity or terrain;
  Frostpunk rejecting a building that overlaps occupied crater space.
- Additional support: [Bloons TD 6 decomposition](../games/a-f/bloons-td-6.md),
  for a defender refused on the route itself and on unplaceable terrain.
- Excludes: collisions caused later by moving arms or molecules; finite board
  capacity; adjacency requirements between placed tiles.
- Parameters: footprint shapes, orientation, component-pair compatibility and
  allowed overlay exceptions.
- Evidence: [Opus Magnum decomposition](../games/m-r/opus-magnum.md),
  [Infinifactory decomposition](../games/g-l/infinifactory.md), and
  [Factorio decomposition](../games/a-f/factorio.md).
- Novelty: not assessed.

## CON-063 — Kinematic-conflict execution halt

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an automatic machine run halts as invalid when scheduled motion
  would make incompatible physical bodies overlap or impose mutually
  inconsistent movement on one carried assembly.
- Includes: Opus Magnum stopping on atom-to-atom or atom-to-arm-base collision
  and on two arms attempting incompatible motion of the same molecule;
  SpaceChem stopping when a carried molecule intersects another atom or the
  reactor wall.
- Excludes: rejecting an editor placement before execution; harmless path
  crossing at different cycles; terminal loss from a payload leaving bounds.
- Parameters: collision shapes, swept-motion sampling, shared-grip rules,
  diagnostic timing and restart behaviour.
- Evidence: [Opus Magnum decomposition](../games/m-r/opus-magnum.md) and
  [SpaceChem decomposition](../games/s-z/spacechem.md).
- Novelty: not assessed.

## CON-064 — Immutable non-interactive evidence tableau

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: while a bounded event-evidence representation is open,
  represented people, objects, poses and event time cannot be moved, altered or
  advanced; only observation focus and the information interface may change.
- Includes: walking through a frozen Return of the Obra Dinn death scene while
  being unable to manipulate its bodies or resume the event; opening fixed
  people, possessions and documents in a The Case of the Golden Idol tableau.
- Excludes: a paused live simulation that can resume from the same mutable
  state; a static board whose symbols are directly editable; read-only prose.
- Parameters: two- versus three-dimensional representation, viewpoint
  collision, pointer focus, allowed overlays and exit behaviour.
- Evidence: [Return of the Obra Dinn decomposition](../games/m-r/return-of-the-obra-dinn.md)
  and [The Case of the Golden Idol decomposition](../games/s-z/the-case-of-the-golden-idol.md).
- Novelty: not assessed.

## CON-065 — Visual seam-or-overlay composition compatibility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a multi-panel composition becomes mechanically continuous only
  when its current crops, edges, apertures, scale and depicted geometry satisfy
  a authored adjacency or overlay relation.
- Includes: Gorogoa panels joining when a doorway frame overlays a compatible
  destination or when adjacent image edges align into one traversable scene.
- Excludes: any two neighbouring panels interacting regardless of contents;
  typed tile-edge matching on an expanding landscape; mere visual similarity
  with no continuation.
- Parameters: adjacency versus overlay, crop and scale tolerance, orientation,
  matching features and permitted multi-panel count.
- Evidence: [Gorogoa decomposition](../games/g-l/gorogoa.md).
- Novelty: not assessed.

## CON-066 — Cross-panel-only represented-world mutation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the player cannot directly manipulate depicted world objects;
  any puzzle-relevant mutation or movement inside the represented world must
  arise from combining two or more panels in a valid relation.
- Includes: Gorogoa forbidding a direct crank turn or character command while
  allowing a connected counterweight panel to move the represented mechanism.
- Excludes: changing only the panel viewpoint; rearranging panel containers;
  puzzles that mix panel composition with direct in-world object controls.
- Parameters: permitted viewpoint actions, number of contributing panels and
  isolated timing-sequence exceptions.
- Evidence: [Gorogoa decomposition](../games/g-l/gorogoa.md).
- Novelty: not assessed.

## CON-067 — Finite typed role-assignment inventory

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an attempt supplies separate finite stocks for declared agent
  roles, and each accepted assignment consumes one unit of the selected type;
  stock exhaustion blocks that type without itself terminating the attempt.
- Includes: the displayed per-skill counts in an original Lemmings level.
- Excludes: a shared action allowance whose exhaustion ends the attempt; a
  reusable finite infrastructure item that can be detached and reassigned; an
  unlimited ability with a time cooldown.
- Parameters: role types, initial counts, consumption timing and replenishment.
- Evidence: [Lemmings decomposition](../games/g-l/lemmings.md).
- Novelty: not assessed.

## CON-068 — Fixed attempt deadline with terminal expiry

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a declared authoritative time allowance decreases while the
  attempt advances, and reaching zero terminates the attempt unsuccessfully
  unless its completion objective has already been satisfied.
- Includes: the remaining real-time limit of an original Lemmings level; The
  Long Dark's seven in-game-day `Hopeless Rescue` allowance, including time
  advanced by sleep; Super Monkey Ball 2's remaining stage time before
  a failed Story Mode attempt.
- Excludes: an elapsed timer used only for performance scoring; a finite number
  of player actions; a deadline that merely changes rewards while play continues.
- Parameters: initial duration, authoritative clock, time-rate changes, pause
  rule, completion-check order and any time additions.
- Evidence: [Lemmings decomposition](../games/g-l/lemmings.md) and
  [The Long Dark decomposition](../games/s-z/the-long-dark.md).
- Additional support: [Super Metroid decomposition](../games/s-z/super-metroid.md),
  for the visible one-minute Ceres self-destruct countdown whose expiry ends
  the escape attempt.
- Additional support: [Super Monkey Ball 2 decomposition](../games/s-z/super-monkey-ball-2.md),
  for goal entry before the stage clock expires.
- Novelty: not assessed. The authoritative-clock generalisation was accepted in
  [`TAXONOMY_CHANGE_052`](../../research/taxonomy-changes/TAXONOMY_CHANGE_052.md).

## CON-069 — Finite construction-or-extraction population

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an attempt supplies a finite countable population whose members
  may either be committed as structural material or remain available for
  terminal extraction, so each committed member reduces the maximum population
  still able to satisfy the extraction quota.
- Includes: ordinary countable Goo Balls used as World of Goo bridge or tower
  nodes instead of being left loose for pipe extraction.
- Excludes: a separate finite skill inventory applied to agents; construction
  currency that is never counted by the objective; reusable infrastructure
  whose deployment does not reduce a completion population.
- Parameters: countable types, commitment reversibility, extraction threshold
  and whether destroyed structure can return to the loose population.
- Evidence: [World of Goo decomposition](../games/s-z/world-of-goo.md).
- Novelty: not assessed.

## CON-070 — Type-and-range-bounded structural attachment

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a live material node may attach only within a declared distance
  of eligible structural neighbours and may form no more than its type-specific
  maximum number of simultaneous support links.
- Includes: original World of Goo black Goo forming at most two strands and
  green Goo forming at most three within attachment range.
- Excludes: static component footprint non-overlap; typed edge matching on a
  discrete tile grid; unrestricted proximity links with no valence bound.
- Parameters: material types, maximum valence, link distance, neighbour
  priority and compatible node classes.
- Evidence: [World of Goo decomposition](../games/s-z/world-of-goo.md).
- Novelty: not assessed.

## CON-071 — Squad-level command granularity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: player-issued movement and ordinary combat authority addresses a
  persistent commander-led squad as one unit, while its individual members
  cannot receive separate destinations or per-strike commands.
- Includes: selecting and relocating a Bad North squad while its soldiers
  navigate, form and engage autonomously.
- Excludes: selecting any individual autonomous agent for a temporary role;
  directly steering one avatar; controlling each member of a group separately.
- Parameters: squad size, commander role, allowed squad commands, formation
  elasticity and member-level exceptions.
- Evidence: [Bad North decomposition](../games/a-f/bad-north.md).
- Novelty: not assessed.

## CON-072 — Card-type map-zone eligibility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a held world card may be committed only to map positions in its
  declared spatial category, with road, route-adjacent and off-route regions
  remaining mechanically distinct.
- Includes: Loop Hero road cards placed on the circuit, roadside cards beside
  it and landscape cards in eligible surrounding space.
- Excludes: typed edge compatibility after placement; arbitrary static machine
  footprint overlap; mandatory placement at the current expansion frontier.
- Parameters: zone classes, card category, adjacency, occupied-position rule
  and card-specific exceptions.
- Evidence: [Loop Hero decomposition](../games/g-l/loop-hero.md).
- Novelty: not assessed.

## CON-073 — Fixed cyclic traversal route

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: during one attempt, an autonomous actor repeatedly follows one
  closed ordered route in a fixed direction; player world edits may alter the
  route's contents but cannot branch, redirect or reorder its traversal.
- Includes: the predetermined Loop Hero expedition circuit.
- Excludes: an editable transit line; a player-built extraction structure;
  open paths whose endpoint terminates the attempt.
- Parameters: route length, direction, camp position, traversal speed and
  whether temporary stops preserve order.
- Evidence: [Loop Hero decomposition](../games/g-l/loop-hero.md).
- Novelty: not assessed.

## CON-074 — Location-conditioned retreat retention

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: ending an active expedition transfers only the resource share
  associated with the actor's current route state, with a declared safe
  boundary retaining more than mid-route retreat or involuntary defeat.
- Includes: Loop Hero campfire retreat banking all gathered resources while a
  mid-loop exit or death loses a larger share.
- Excludes: fixed death penalty independent of location; escape that preserves
  a combat unit but does not bank expedition resources; optional score bonus.
- Parameters: safe boundary, mid-route share, defeat share, protected resource
  classes and persistent modifiers.
- Evidence: [Loop Hero decomposition](../games/g-l/loop-hero.md).
- Novelty: not assessed.

## CON-075 — Avatar-local world-command placement

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the player may place or edit a persistent world instruction only
  at an eligible position physically reachable by the directly navigated
  command avatar.
- Includes: moving the HUMANITY Shiba Inu through the trial to bark a command
  onto its current grid position.
- Excludes: remote cursor placement anywhere on the visible board; assigning a
  command directly to an agent; route editing with no in-world avatar.
- Parameters: avatar movement rules, placement radius, occupied-support rule,
  vertical reach and time-stop exceptions.
- Evidence: [HUMANITY decomposition](../games/g-l/humanity.md).
- Novelty: not assessed.

## CON-076 — Actor-specific traversal and interaction permissions

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each controlled or commanded actor class can traverse, resist or
  activate only its declared subset of passages, hazards and world
  interactions, so success requires coordinating complementary permissions
  rather than treating all actor classes as substitutes.
- Includes: Timelie's cat using vents and meowing but not operating girl-only
  keypads, while the girl uses those controls but cannot traverse cat vents;
  Pikmin types and Oatchi providing different hazard, traversal and work
  permissions; Split Fiction binding Chapter 1's temporary pilot and gunner
  interactions to different members of the Mio/Zoe pair.
- Excludes: cosmetic character differences; identical units with different
  positions; combat-class effectiveness without traversal or interaction locks.
- Parameters: actor classes, traversal edges, interaction catalogue, carried
  state, switchability and whether permissions can change during a level.
- Evidence: [Timelie decomposition](../games/s-z/timelie.md) and
  [Pikmin 4 decomposition](../games/m-r/pikmin-4.md), and
  [Split Fiction decomposition](../games/s-z/split-fiction.md).
- Novelty: not assessed.

## CON-077 — Directed occlusion-bounded hostile perception

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: hostile detection requires a controlled actor to occupy the
  hostile observer's current directed perception region without an intervening
  opaque barrier.
- Includes: timing Timelie movement outside a robot's facing-dependent sight
  region or behind walls while its patrol direction changes.
- Excludes: global detection independent of geometry; exact hostile-intent
  preview; an explicit sound stimulus that bypasses ordinary sight.
- Parameters: field angle, range, facing update, occluder classes, boundary
  inclusion, detection delay and alert persistence.
- Evidence: [Timelie decomposition](../games/s-z/timelie.md).
- Novelty: not assessed.

## CON-078 — Surface-bounded portal endpoint eligibility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a portal endpoint may persist only where the aimed world surface
  has an eligible material and enough contiguous, suitably planar area for the
  complete aperture footprint.
- Includes: Portal accepting shots on sufficiently large portal-conductive
  chamber panels while rejecting dark, moving, sharply interrupted or too-small
  surfaces.
- Excludes: route occupancy on a discrete board; support validity for a solid
  movable device; collision blocking after a valid portal already exists.
- Parameters: material classes, footprint dimensions, planarity tolerance,
  moving-surface rule, edge clearance and overlapping-endpoint policy.
- Evidence: [Portal decomposition](../games/m-r/portal.md).
- Novelty: not assessed.

## CON-079 — One replaceable endpoint per portal channel

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each portal channel can maintain at most one active endpoint, so
  a valid new placement removes that channel's previous endpoint and traversal
  requires the complementary channel to exist.
- Includes: Portal's single blue and single orange endpoints, with either
  colour replaced independently by firing it again.
- Excludes: capacity limits on interchangeable inventory; networks with any
  number of route nodes; one-use paired teleporters fixed by the level.
- Parameters: channel count, replacement timing, incomplete-pair visibility,
  invalid-shot effect and reset-field behaviour.
- Evidence: [Portal decomposition](../games/m-r/portal.md).
- Novelty: not assessed.

## CON-080 — Finite active follower and type capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: only a bounded number of followers and a bounded number of their
  distinct types may be active in the field, so taking out another member or
  type requires available capacity or returning current followers to reserve.
- Includes: Pikmin 4's upgradable field headcount and maximum of three active
  Pikmin types on an ordinary expedition.
- Excludes: finite role-use stock consumed on assignment; squad command
  granularity with no reserve roster; a limit on simultaneously held objects.
- Parameters: headcount cap, type cap, reserve access points, upgrade schedule,
  Oatchi equivalence and planted-versus-active accounting.
- Evidence: [Pikmin 4 decomposition](../games/m-r/pikmin-4.md).
- Novelty: not assessed.

## CON-081 — Day-end off-squad follower loss

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a fixed field-work interval ends at a declared boundary, and any
  vulnerable follower not returned to the protected squad or base at that
  boundary is permanently removed, while the broader campaign continues.
- Includes: surface Pikmin outside the safe group or base being lost at sunset
  in Pikmin 4.
- Excludes: a deadline whose expiry makes the whole attempt unsuccessful; an
  elapsed timer used only for score; ordinary lethal hazard contact before the
  interval ends.
- Parameters: interval duration, warning phase, protected states, vulnerable
  follower types, automatic gathering exceptions and campaign continuation.
- Evidence: [Pikmin 4 decomposition](../games/m-r/pikmin-4.md).
- Novelty: not assessed.

## CON-082 — Centre-aligned nested-boundary access

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: crossing between a container's parent and child spaces requires
  the source, destination and aperture at the designated centre position of the
  relevant side to be open; clearance elsewhere on that side cannot substitute.
- Includes: entering or exiting an enterable Patrick's Parabox box only through
  its centre-aligned edge mapping.
- Excludes: collision with any point of a continuous portal surface; choosing
  any open edge cell; visual compatibility between adjacent image panels.
- Parameters: grid dimensions, designated aperture cells, inward versus outward
  mapping, participant footprint and chain-transfer clearance.
- Evidence: [Patrick's Parabox decomposition](../games/m-r/patricks-parabox.md).
- Novelty: not assessed.

## CON-083 — Finite created-body capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: only a fixed maximum number of player-created bodies may coexist,
  so another can be instantiated only while an unused slot remains or after an
  existing created body is removed.
- Includes: The Swapper permitting up to four clones at once, in addition to
  the currently occupied body.
- Excludes: a field roster drawn from a persistent reserve; a limit on actor
  types; a consumable creation stock that does not recover when a body dies.
- Parameters: capacity, whether the original body counts, refund timing,
  reserved slots and scope across room transitions.
- Evidence: [The Swapper decomposition](../games/s-z/the-swapper.md).
- Novelty: not assessed.

## CON-084 — Unobstructed targeting path for remote body operation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a remote body operation is legal only when the aimed target lies
  within the operation's range and no opaque world barrier interrupts the
  direct targeting segment from the active body.
- Includes: The Swapper requiring line of sight both to create a clone at an
  aimed position and to transfer control into an existing clone.
- Excludes: hostile perception cones; portal-surface material eligibility;
  pathfinding reachability around corners; visibility used only as information.
- Parameters: range, ray origin, occluder classes, target footprint, boundary
  contact and separate operation channels.
- Evidence: [The Swapper decomposition](../games/s-z/the-swapper.md).
- Novelty: not assessed.

## CON-085 — Region-specific action-channel suppression

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: occupying or targeting a visibly marked spatial region disables
  a declared subset of otherwise available action channels while leaving other
  channels legal according to the region's type.
- Includes: blue The Swapper light preventing clone creation, red light
  preventing control transfer and purple light preventing both.
- Excludes: lethal hazard contact; one universal no-action zone; actor-class
  permissions that remain attached to an actor outside the region.
- Parameters: region geometry, suppressed action channels, source-versus-target
  evaluation, overlap composition, boundary inclusion and visual coding.
- Evidence: [The Swapper decomposition](../games/s-z/the-swapper.md).
- Novelty: not assessed.

## CON-086 — Active-body-exclusive device authority

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: within a synchronized controlled body set, exactly the body that
  currently holds the direct-control locus may originate a declared device
  action, while the other bodies remain movement-responsive but cannot use it.
- Includes: only the currently occupied The Swapper body creating clones or
  firing the swap beam.
- Excludes: permanent actor-class abilities; independent device use by every
  simultaneously controlled body; follower commands retained by several field
  leaders at once.
- Parameters: privileged locus, device channels, origin point, transfer timing,
  simultaneous input order and disabled-body feedback.
- Evidence: [The Swapper decomposition](../games/s-z/the-swapper.md).
- Novelty: not assessed.

## CON-087 — Path-partitioned monochromatic clue regions

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: treating the completed path as barriers between adjacent panel
  cells, every resulting connected region may contain square clues of at most
  one declared colour.
- Includes: drawing a The Witness line so no connected region contains both a
  black square and a white square, while multiple same-colour regions and blank
  cells remain permitted.
- Excludes: requiring the path to visit coloured clues; pairing two coloured
  endpoints; assigning every cell a colour; requiring one region per clue.
- Parameters: colour set, cell adjacency, path-boundary convention, blank
  cells, exterior boundary and interaction with other clue families.
- Evidence: [The Witness decomposition](../games/s-z/the-witness.md).
- Novelty: not assessed.

## CON-088 — Unique persistent map-fragment inventory

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each acquired map fragment is one persistent unique object that
  may be rearranged repeatedly but cannot be duplicated, subdivided or used in
  two map positions simultaneously.
- Includes: Carto solving with the finite set of map pieces found so far, each
  retaining its terrain and attached world contents across relocation.
- Excludes: consuming a tile from a replenishable supply; unlimited copies of a
  terrain brush; fixed board positions whose contents change identity; a limit
  on simultaneously controlled actors.
- Parameters: acquired fragment set, uniqueness identity, off-map storage,
  duplication exceptions, chapter reset and content persistence.
- Evidence: [Carto decomposition](../games/a-f/carto.md).
- Novelty: not assessed.

## CON-089 — Finite branch-local source-image stock

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a puzzle branch exposes only a finite set of source images for
  world placement, and committing one removes that source from the currently
  held stock until an allowed duplication or history restoration supplies it
  again.
- Includes: an early Viewfinder puzzle supplying one found photograph whose
  placement must create the required route; a wrong commitment is revised by
  rewinding to the state in which that image was still available.
- Excludes: persistent Carto fragments that can be lifted and rearranged again;
  reusable network assets reclaimed by detachment; an unlimited image brush;
  a generic action counter whose exhaustion alone terminates the attempt.
- Parameters: source identities, initial count, commitment consumption,
  duplication availability, rewind restoration and cross-level reset.
- Evidence: [Viewfinder decomposition](../games/s-z/viewfinder.md).
- Novelty: not assessed.

## CON-090 — Oriented agent-plus-body sweep clearance

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an oriented agent and one directly coupled front-offset body
  occupy an ordered multi-cell footprint; translation and rotation are legal
  only when every destination and swept clearance cell is compatible.
- Includes: Stephen's Sausage Roll requiring the player cell, current fork,
  future fork and fourth corner of the two-by-two turn area to be clear;
  Bonfire Peaks requiring the avatar, front-carried crate and its swept corner
  to clear walls and occupied stair geometry.
- Excludes: ordinary single-cell avatar collision; viewpoint rotation; a
  held item with no occupied world cell; an independently pushed object; a
  coupled body's separate support or elevation rule.
- Parameters: attachment permanence, coupling action, body identity, offset,
  orientation set, sweep geometry, entity-specific terrain compatibility and
  contact exceptions.
- Evidence: [Stephen's Sausage Roll decomposition](../games/s-z/stephens-sausage-roll.md)
  and [Bonfire Peaks decomposition](../games/a-f/bonfire-peaks.md).
- Novelty: not assessed.

## CON-091 — Exact-once surface heat capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: every identified surface of a required object may receive one
  processing contact, while a second contact on the same surface immediately
  invalidates the attempt.
- Includes: each of four Stephen's Sausage Roll sausage faces being grilled
  once and burning on a repeated cook.
- Excludes: an ordinary goal that an object may leave and revisit; a total move
  budget; optional repeated scoring contact; irreversible processing with no
  penalty for repetition.
- Parameters: face identity set, allowed contact count, terminal timing,
  processed-state persistence and reset / undo behaviour.
- Evidence: [Stephen's Sausage Roll decomposition](../games/s-z/stephens-sausage-roll.md).
- Novelty: not assessed.

## CON-092 — Size-ordered top-access stack geometry

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a ground position may hold an ordered vertical stack of movable
  objects, but only its exposed top object may move and an incoming object is
  legal only when strictly smaller than every object below it.
- Includes: A Good Snowman Is Hard to Build allowing a small snowball on a
  medium or large top ball and a medium one on a large ball, while forbidding
  equal / larger placement and direct stack-to-stack transfer.
- Excludes: exclusive one-entity cell occupancy; unrestricted LIFO containers;
  same-value collision merging; translating a whole contiguous chain.
- Parameters: ordered size domain, maximum depth, top-access rule, incoming
  compatibility, stack-to-stack prohibition and completed-stack mutability.
- Evidence: [A Good Snowman Is Hard to Build decomposition](../games/a-f/a-good-snowman-is-hard-to-build.md).
- Novelty: not assessed.

## CON-093 — Case-local phrase vocabulary and typed answer slots

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: structured hypothesis blanks may be filled only from a finite set
  of terms extracted in the current evidence case, and each blank restricts
  eligible phrases by its declared grammatical or semantic role.
- Includes: The Case of the Golden Idol limiting prologue name, location and
  event Scroll blanks to collected case words and their compatible slot types.
- Excludes: unrestricted free-text entry; a complete roster whose labels may
  be assigned to any subject; ordinary cell symbol domains with global board
  constraints.
- Parameters: vocabulary size, phrase classes, token reuse, slot count,
  grammatical context and whether unused distractors remain.
- Evidence: [The Case of the Golden Idol decomposition](../games/s-z/the-case-of-the-golden-idol.md).
- Novelty: not assessed.

## CON-094 — Shared renewable card-play budget

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: all ordinary cards played during one player phase spend from one
  common numeric resource pool, and the pool restores by a declared amount at
  the next turn boundary rather than being assigned separately to actors.
- Includes: Fights in Tight Spaces movement, attack, defence and repositioning
  cards spending shared Momentum before its next-turn restoration; Slay the
  Spire cards spending shared Energy that ordinarily resets each player turn.
- Excludes: one move and one ability allocated to each controlled unit; a
  finite non-renewing level move count; a card-use predicate based only on
  combo threshold with no shared payment pool.
- Parameters: starting value, maximum value, refresh amount, card costs,
  modifiers and permitted carry-over.
- Evidence: [Fights in Tight Spaces decomposition](../games/a-f/fights-in-tight-spaces.md)
  and [Slay the Spire decomposition](../games/s-z/slay-the-spire.md).
- Novelty: not assessed.

## CON-095 — Per-character independent movement-and-action allowance

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: during one player phase, each controlled character ordinarily
  receives one bounded movement use and one separate action allowance; either
  may be spent first and movement remains available after the action.
- Includes: Tactical Breach Wizards characters moving before or after spending
  their ordinary action point, subject to explicit ability/perk exceptions.
- Excludes: movement becoming unavailable after ability commitment; a shared
  pool of interchangeable actions; real-time locomotion and cooldowns.
- Parameters: unit count, movement distance, action count, interleaving,
  refresh effects, extra actions and rewind restoration.
- Evidence: [Tactical Breach Wizards decomposition](../games/s-z/tactical-breach-wizards.md).
- Novelty: not assessed.

## CON-096 — Bounded prepared-attack queue capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: no more than a fixed number of attack tiles may coexist in the
  player's prepared execution queue.
- Includes: the Shogun Showdown queue limit of three tiles.
- Excludes: a maximum hand size; one action point limiting immediate commands;
  an unbounded editable command timeline.
- Parameters: slot count, empty activation, duplicate eligibility and capacity
  upgrades.
- Evidence: [Shogun Showdown decomposition](../games/s-z/shogun-showdown.md).
- Novelty: not assessed.

## CON-097 — Turn-recharged attack-tile availability

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an attack tile used in execution becomes unavailable for queue
  insertion until a declared number of subsequent turn-clock advances restore
  its readiness.
- Includes: Shogun Showdown attack-tile cooldown pips recharging by one at each
  turn end.
- Excludes: a finite tile consumed permanently; a shared renewable action
  budget; a cooldown measured by continuous real time.
- Parameters: cooldown length, per-turn increment, initial readiness, free-play
  exceptions and upgrades.
- Evidence: [Shogun Showdown decomposition](../games/s-z/shogun-showdown.md).
- Novelty: not assessed.

## CON-098 — Origin class restricts automatic demand service

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an automatically requested service trip may be supplied only by
  a currently available origin-bound vehicle whose declared class matches the
  requesting node's class.
- Includes: a red Mini Motorways destination dispatching a car from a connected
  red house while connected blue-house cars remain ineligible.
- Excludes: a passenger naming the class of destination where it exits;
  unrestricted nearest-vehicle dispatch; colour used only to decorate roads.
- Parameters: class encoding, origin choice, simultaneous requests and
  colour-blind representation.
- Evidence: [Mini Motorways decomposition](../games/m-r/mini-motorways.md).
- Novelty: not assessed.

## CON-099 — Elevation-conditioned road-crossing connectivity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: crossing road strokes connect and exchange traffic only when
  their local elevation bands coincide; a grade-separated crossing preserves
  two independent directed paths.
- Includes: a Freeways ground road forming an intersection with another ground
  road, while a raised ramp passing over it creates no turning connection.
- Excludes: a cosmetic bridge with no routing effect; two non-crossing paths;
  an inventory cost for crossing water.
- Parameters: elevation bands, snapping tolerance, slope limit, same-level
  junction construction and route-graph update order.
- Evidence: [Freeways decomposition](../games/a-f/freeways.md).
- Novelty: not assessed.

## CON-100 — Carried front-offset sweep clearance

- Lifecycle: `Merged`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: historical Bonfire Peaks-specific form of oriented
  agent-plus-body sweep clearance, merged into `CON-090` after reversible
  carrying and permanent attachment were confirmed to be coupling parameters
  rather than different legality predicates.
- Includes: historical references to a carried Bonfire Peaks crate swinging
  around the avatar and being blocked by occupied stair or wall geometry.
- Excludes: new game signatures; use `CON-090` for destination and swept-cell
  clearance, and a separate gene for support or elevation legality.
- Parameters: none; preserved as a lifecycle alias.
- Evidence: [Bonfire Peaks decomposition](../games/a-f/bonfire-peaks.md).
- Merged into: `CON-090` by
  [`TAXONOMY_CHANGE_009`](../../research/taxonomy-changes/TAXONOMY_CHANGE_009.md).
- Novelty: not assessed.

## CON-101 — Carry-conditioned elevation traversal

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the avatar may traverse an adjacent one-step elevation change
  only when both its own destination and the vertically offset destination of
  any front-carried object satisfy the authored clearance relation; carrying
  therefore makes some forward ascents illegal while a differently oriented
  or backward approach remains legal.
- Includes: routing the Bonfire Peaks protagonist and belongings crate up the
  stepped `Burn Your Belongings` structure by respecting the crate's position
  in front of the climber.
- Excludes: unrestricted jumping; flat-grid push access; a global height limit
  unrelated to carried state; continuously simulated climbing physics.
- Parameters: permitted step height, avatar facing, carried-object offset,
  headroom, support cells and forward/backward asymmetry.
- Evidence: [Bonfire Peaks decomposition](../games/a-f/bonfire-peaks.md).
- Novelty: not assessed.

## CON-102 — Collision-free synchronous vehicle occupancy

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: during a shared-clock multi-vehicle traversal, no two uncoupled
  vehicles may occupy or enter one declared conflict region at the same
  resolution step; a temporal conflict fails the bounded attempt even when
  every route is geometrically connected.
- Includes: routing Railbound carriages so they do not crash at a shared tile or
  junction while advancing simultaneously.
- Excludes: static exclusive occupancy without automatic motion; road-traffic
  queues that reduce throughput but remain valid; collision between opponents.
- Parameters: conflict-region geometry, movement step, edge-swap handling,
  junction priority, coupling exception and failure timing.
- Evidence: [Railbound decomposition](../games/m-r/railbound.md).
- Novelty: not assessed.

## CON-103 — Finite non-renewing spatial-command hand

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a bounded spatial puzzle begins with a visible finite multiset of
  selectable command cards; every ordinary forward action permanently removes
  exactly the chosen card identity from that attempt, with no draw, reward or
  replenishment before reset or interface undo.
- Includes: choosing and consuming one exact-distance movement card per shot in
  an ordinary Golf Peaks World 1 hole.
- Excludes: a renewable turn hand; a fixed ordered queue; a numeric move counter
  whose actions are otherwise always available; a replenishable tile supply.
- Parameters: card multiset, selectable order, duplicate identities, target
  parameter, undo restoration, zero-card state and completion priority.
- Evidence: [Golf Peaks decomposition](../games/g-l/golf-peaks.md).
- Novelty: not assessed.

## CON-104 — Finite all-used construction inventory

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a bounded construction puzzle begins with a visible finite
  multiset of persistent pieces; each ordinary forward placement permanently
  consumes exactly the selected identity, no new piece is supplied during the
  attempt, and successful completion requires every supplied identity to have
  been placed.
- Includes: using all food pieces supplied for one Chapter 1 inbento recipe;
  using the collected green `L`, `J` and `Z` exactly once in The Talos
  Principle's first A1 arranger.
- Excludes: an optional finite inventory; a replenishable stack; a hand of
  command cards whose effects do not remain as the constructed output; a move
  counter whose actions are otherwise always available.
- Parameters: initial multiset, duplicate identities, selectable order,
  placement persistence, undo restoration and completion-check priority.
- Evidence: [inbento decomposition](../games/g-l/inbento.md) and
  [The Talos Principle decomposition](../games/s-z/the-talos-principle.md).
- Novelty: not assessed.

## CON-105 — Complete footprint contained by placement boundary

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a rigid multi-position piece may be committed only when every
  non-empty position of its transformed footprint maps to an address inside
  the fixed receiving container; compatible or replaceable existing contents
  do not relax the outer-boundary test.
- Includes: rejecting an inbento food-piece pose if any occupied block lies
  outside the bento grid, while permitting blocks wholly inside to cover food;
  retaining all four cells of each Talos sigil inside its 4 × 3 arranger.
- Excludes: collision-free placement that additionally forbids occupied cells;
  fitting an articulated body to a target; clipping a visual layer at a frame;
  a capacity total with no addressed outer boundary.
- Parameters: footprint geometry, orientation, anchor, container topology,
  empty piece blocks and rejection behaviour.
- Evidence: [inbento decomposition](../games/g-l/inbento.md) and
  [The Talos Principle decomposition](../games/s-z/the-talos-principle.md).
- Novelty: not assessed.

## CON-106 — Unobstructed swept withdrawal path

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a triggered mechanism can be removed successfully only if every
  point of its declared withdrawal sweep is free of every still-active
  blocking line, hook or trigger-linked mechanism.
- Includes: retracting a HOOK line only after the line or hook caught across
  its withdrawal path has already been removed.
- Excludes: static placement overlap; two independently moving vehicles sharing
  a clock; a path that remains legal but slow under congestion; collision after
  a mechanism has already disappeared.
- Parameters: moving footprint, sweep curve, blocking classes, crossing depth,
  simultaneous linked motion and collision-reset policy.
- Evidence: [HOOK decomposition](../games/g-l/hook.md).
- Novelty: not assessed.

## CON-107 — Exact shared-junction traversal capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a declared neutral junction exposes an exact positive traversal
  count, may be shared across otherwise exclusive routes, and is satisfied only
  when the completed route set passes through it exactly that many times.
- Includes: a LYNE nexus carrying two visible pips and receiving exactly two
  route passages from the scoped triangle and diamond families.
- Excludes: an ordinary exclusive path position; an unlimited crossing; two
  routes crossing on separate bridge layers; a maximum capacity that need not
  be filled.
- Parameters: required count, eligible route families, whether one route may
  contribute more than once, entry reuse and displayed notation.
- Evidence: [LYNE decomposition](../games/g-l/lyne.md).
- Novelty: not assessed.

## CON-108 — Typed waypoint inclusion on matched path

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: every ordinary marker of one declared route family must be
  visited by that family's single endpoint-to-endpoint path, and no other
  family may claim that typed marker.
- Includes: one LYNE triangle path visiting every solid triangle between its
  two hollow triangle terminals, and the diamond path doing the same for every
  diamond.
- Excludes: optional waypoints; full occupancy of unmarked board space; pairing
  endpoints without required intermediate markers; neutral shared junctions
  with no route-family identity.
- Parameters: family vocabulary, marker count, endpoint notation, visitation
  multiplicity and whether every board position is a marker.
- Evidence: [LYNE decomposition](../games/g-l/lyne.md).
- Novelty: not assessed.

## CON-109 — Overlapping exact line-aggregate satisfaction

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: every declared line constrains the sum of one numeric value or
  selected-state indicator from each member position to equal one exact target,
  and a position shared by several lines contributes its same single assigned
  value to every such equation.
- Includes: assigning one, two or three pips to Hexologic cells so each visible
  horizontal or diagonal arrow-line reaches its exact edge total; assigning
  tent / non-tent binary states so every Tents row and column contains its
  displayed exact number of tents.
- Excludes: all-different unit coverage; an ordered run-length description; a
  count of concealed members of one target class; inequalities or approximate
  totals; a local count around one vertex or face; independent arithmetic
  questions with no shared assignment.
- Parameters: numeric or binary-indicator domain, selected state, line
  membership, orientation, target total, intersection topology, completeness
  rule, partial-violation feedback and whether targets are unique.
- Evidence: [Hexologic decomposition](../games/g-l/hexologic.md) and
  [Tents decomposition](../games/s-z/tents.md).
- Novelty: not assessed.

## CON-110 — Coordinate-wise ternary same-or-all-different subset predicate

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: exactly three distinct elements form a legal subset only when,
  for every declared three-valued coordinate independently, the three values
  are either all equal or all different.
- Includes: validating three SET cards across number, colour, shape and shading,
  where a two-plus-one split in any attribute rejects the whole candidate.
- Excludes: ordinary equality matching; a ranked hierarchy of card patterns;
  all-different coverage across more than three assigned positions; similarity
  scoring that allows some coordinates to fail.
- Parameters: coordinate count, value labels, eligible element zone, fixed
  subset size and whether a valid subset is removed after acceptance.
- Evidence: [SET decomposition](../games/s-z/set.md).
- Novelty: not assessed.

## CON-111 — Exact cardinality of spatial hypothesis

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a complete spatial occupancy proposal must mark exactly the
  declared number of distinct positions before global adjudication is
  available.
- Includes: default Black Box requiring exactly five guessed ball cells before
  Check can evaluate the layout.
- Excludes: a maximum number of optional annotations; a finite action budget;
  placing all pieces from a visible inventory; exact coverage whose members
  are already revealed.
- Parameters: required count, field size, allowed position classes,
  duplicate-position policy and incomplete-submission feedback.
- Evidence: [Black Box decomposition](../games/a-f/black-box.md).
- Novelty: not assessed.

## CON-112 — Declared-length lexicon membership gate

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an ordered-symbol proposal becomes an eligible query, answer or
  credit only when it satisfies the ruleset's declared length predicate and
  belongs to the system's accepted lexicon; a proposal that fails either test is
  rejected without consuming the attempt or assistance allowance.
- Includes: Wordle accepting a recognised five-letter word as a scored guess
  while rejecting incomplete or unrecognised entries without spending a row;
  Strands accepting recognised traced words of at least four letters while
  rejecting shorter or unrecognised paths from theme and Hint accounting.
- Excludes: unrestricted sequences over a finite symbol vocabulary; typed
  semantic slots with separately visible admissible tokens; a clue-reuse rule
  imposed on otherwise recognised words; whether an eligible word belongs to an
  authored theme answer set; answer frequency as a strategy.
- Parameters: the length predicate and its form, exact or minimum bound,
  language, accepted lexicon, answer-pool relation, normalisation, inflection
  policy, proper-name policy, duplicate handling, the allowance a rejection does
  not consume and rejection feedback.
- Evidence: [Wordle decomposition](../games/s-z/wordle.md).
- Additional support: [Strands decomposition](../games/s-z/strands.md), for a
  minimum-length predicate over traced paths.
- Novelty: first isolated for `GAME-0068`; generalised by
  [`TAXONOMY_CHANGE_021`](../../research/taxonomy-changes/TAXONOMY_CHANGE_021.md)
  — the gate is the conjunction of a declared length predicate and lexicon
  membership, and whether that predicate fixes an exact length or a minimum is a
  parameter both records already listed as their own.

## CON-113 — Visible trajectory hazard contact is terminal

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: if a designated moving body contacts any currently visible
  hazard anywhere along one committed trajectory, the current attempt ends
  before completion can be credited.
- Includes: Inertia's ball entering a displayed mine while sliding, including
  after collecting the final remaining gem earlier in the same move; a
  Stereo Madness cube or ship touching a visible spike before the finish.
- Excludes: exposing a previously concealed hazard; falling beyond a supported
  boundary; recoverable damage; a blocked command that never enters a hazard;
  a hazard that merely removes optional score.
- Parameters: hazard class, contact geometry, completion-versus-failure
  precedence, feedback and recovery interface.
- Evidence: [Inertia decomposition](../games/g-l/inertia.md) and
  [Geometry Dash decomposition](../games/g-l/geometry-dash.md).
- Novelty: not assessed.

## CON-114 — Exact incident-edge degree at marked vertex

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: each marked graph vertex requires the number of selected edges
  terminating at that vertex to equal its displayed integer exactly, while one
  selected edge may contribute to the degree of both endpoints.
- Includes: a numbered Slant intersection requiring exactly zero through four
  incident cell diagonals; a Bridges island requiring the sum of incident
  single and double bridge multiplicities to equal its clue.
- Excludes: an arithmetic sum of values along a line; ordered run lengths; an
  all-different unit; an unmarked vertex with no local degree requirement.
- Parameters: edge domain, maximum boundary degree, clue range, incidence
  geometry, whether every vertex is marked and partial-violation feedback.
- Evidence: [Slant decomposition](../games/s-z/slant.md) and
  [Bridges decomposition](../games/a-f/bridges.md).
- Novelty: not assessed.

## CON-115 — Global acyclicity of selected linkage graph

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: across the entire selected-edge graph, no newly selected linkage
  may connect two vertices already in the same connected component, so every
  completed component remains a tree rather than closing a cycle.
- Includes: forbidding every loop formed by Slant diagonals, including loops
  whose vertices carry no numeric clue; forbidding any closed reciprocal-port
  path in a completed Net or Netslide network.
- Excludes: preventing one traced path from visiting a position twice; a graph
  required to form exactly one cycle; geometric non-crossing without a cycle
  predicate; reachability invariants unrelated to linkage topology.
- Parameters: vertex and edge definitions, component scope, parallel-edge
  policy, whether disconnected trees are allowed and violation feedback.
- Evidence: [Slant decomposition](../games/s-z/slant.md),
  [Net decomposition](../games/m-r/net.md), and
  [Netslide decomposition](../games/m-r/netslide.md).
- Novelty: not assessed.

## CON-116 — Overlapping exact line cardinality

- Lifecycle: `Merged`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: every declared line requires the number of positions assigned one
  selected binary value to equal its displayed integer exactly, while a shared
  position contributes once to every intersecting line that contains it.
- Includes: each Tents row and column containing exactly its displayed number
  of tents.
- Excludes: ordered filled-run descriptions; sums of non-binary numeric values;
  an all-different unit; a local count around one vertex.
- Parameters: line topology, selected value, target range, intersection pattern
  and partial-violation feedback.
- Evidence: [Tents decomposition](../games/s-z/tents.md).
- Replaced by: `CON-109`.
- Novelty: not assessed.

## CON-117 — King-neighbourhood exclusion for selected cells

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: assigning the selected occupancy value to one grid cell forbids
  that same value in every existing horizontally, vertically or diagonally
  neighbouring cell.
- Includes: no two Tents tents sharing an edge or corner.
- Excludes: ordinary single-occupancy capacity; orthogonal-only separation;
  collision between moving footprints; a minimum distance measured outside a
  fixed cell neighbourhood.
- Parameters: neighbourhood topology, selected identity, boundary clipping and
  violation feedback.
- Evidence: [Tents decomposition](../games/s-z/tents.md).
- Novelty: not assessed.

## CON-118 — Adjacency-constrained perfect bipartite matching

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: two complete finite identity sets are valid only when every
  member of each set can participate in exactly one pair and every chosen pair
  satisfies a declared spatial adjacency relation.
- Includes: pairing every Tents tent one-to-one with every tree through
  orthogonal cell adjacency, even when a tent is adjacent to additional trees.
- Excludes: requiring each member to have at least one neighbour without a
  global one-to-one pairing; matching fixed endpoint identities along paths;
  merging equal pieces; nearest-neighbour scoring.
- Parameters: two identity sets, allowed adjacency graph, equality of set
  cardinalities, whether pair identities must be displayed and failure
  feedback.
- Evidence: [Tents decomposition](../games/s-z/tents.md).
- Novelty: not assessed.

## CON-119 — Exact-once adjacent-pair cover

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a complete selection of allowed adjacent two-position relations
  is valid only when every position belongs to exactly one selected relation,
  leaving neither uncovered positions nor shared endpoints.
- Includes: covering all 56 cells of order-six Dominosa with 28 non-overlapping
  orthogonal dominoes.
- Excludes: ordinary one-object-per-cell capacity; covering a region with
  pieces of variable size; matching two pre-existing identity sets; allowing
  optional uncovered cells.
- Parameters: position topology, adjacency relation, pair count, boundary
  conditions and partial-violation feedback.
- Evidence: [Dominosa decomposition](../games/a-f/dominosa.md).
- Novelty: not assessed.

## CON-120 — Complete unordered pair-type usage

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: across a complete set of selected two-member relations, every
  unordered type drawn from a declared finite value domain must occur exactly
  once, including equal-value pairs.
- Includes: using each Dominosa domino type `0-0` through `6-6` exactly once.
- Excludes: using each individual object once without regard to pair type;
  ordered sequence pairs; merely forbidding duplicate pairs without requiring
  the complete type inventory; equality-only matching.
- Parameters: value domain, ordered-versus-unordered identity, treatment of
  doubles, required multiplicity and partial-violation feedback.
- Evidence: [Dominosa decomposition](../games/a-f/dominosa.md).
- Novelty: not assessed.

## CON-121 — Bounded parallel-link multiplicity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: every permitted vertex pair carries one integer linkage
  multiplicity from a fixed finite domain, with parallel links represented by
  increasing that value rather than creating independently addressed edges.
- Includes: each nearest-island pair in scoped Bridges carrying zero, one or
  two bridges.
- Excludes: one binary edge; an unlimited multigraph; several independently
  identified routes sharing endpoints; a visual double line with no numeric
  mechanical effect.
- Parameters: edge eligibility, minimum and maximum multiplicity, contribution
  to endpoint degree and editing cycle.
- Evidence: [Bridges decomposition](../games/a-f/bridges.md).
- Novelty: not assessed.

## CON-122 — Spanning connectivity of required vertices

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the subgraph induced by all required vertices and every selected
  positive-multiplicity linkage must form exactly one connected component.
- Includes: every island in Bridges being reachable from every other island by
  bridges, while cycles remain permitted in the scoped default rules.
- Includes: every fixed Net tile belonging to one reciprocal-port component,
  with acyclicity supplied separately by `CON-115`.
- Includes: every Netslide tile becoming reachable from its fixed centre through
  reciprocal unbarred ports after the line permutation is complete.
- Excludes: merely satisfying local degrees in several components; connecting
  only designated endpoint pairs; requiring acyclicity; connecting optional
  vertices only.
- Parameters: required vertex set, selected-link predicate, directionality,
  treatment of multiplicity and whether cycles are allowed.
- Evidence: [Bridges decomposition](../games/a-f/bridges.md),
  [Net decomposition](../games/m-r/net.md), and
  [Netslide decomposition](../games/m-r/netslide.md).
- Novelty: not assessed.

## CON-123 — Exact orthogonal-neighbour assignment cardinality

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: each marked blocking cell requires exactly its displayed number
  of existing orthogonally adjacent assignable cells to carry one declared
  selected value.
- Includes: a numbered Light Up wall requiring exactly zero through four bulbs
  immediately above, below, left and right.
- Excludes: incident-edge degree; a count across an entire row or column;
  diagonal neighbours; an unnumbered wall with no exact count.
- Parameters: neighbourhood topology, selected value, clue range, boundary
  clipping and partial-violation feedback.
- Evidence: [Light Up decomposition](../games/g-l/light-up.md).
- Novelty: not assessed.

## CON-124 — Mutual source visibility exclusion

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: no two selected source cells may share one unobstructed declared
  line of sight, even though overlapping their propagated effect elsewhere is
  permitted.
- Includes: forbidding two Light Up bulbs in the same wall-bounded row or
  column segment.
- Excludes: ordinary one-object-per-cell occupancy; route crossing exclusion;
  minimum geometric distance; collision between moving bodies.
- Parameters: source class, sight directions, blockers, range, endpoint
  inclusion and violation feedback.
- Evidence: [Light Up decomposition](../games/g-l/light-up.md).
- Novelty: not assessed.

## CON-125 — Complete visibility-ray coverage

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: every required traversable cell must belong to the declared
  propagation set of at least one selected source, including the source cell
  itself when specified.
- Includes: every white Light Up square being illuminated by a bulb in its own
  cell or on an unobstructed orthogonal ray.
- Excludes: occupying every cell with an object; connecting all graph vertices;
  covering only a target subset; revealing concealed contents.
- Parameters: required cell set, propagation geometry, blocker classes,
  source-cell inclusion and overlap allowance.
- Evidence: [Light Up decomposition](../games/g-l/light-up.md).
- Novelty: not assessed.

## CON-126 — Exact selected-edge cardinality around marked face

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: each marked face of a fixed embedded graph requires the number
  of selected boundary edges around that face to equal its displayed integer
  exactly.
- Includes: a numbered square in Loopy requiring exactly zero through three of
  its four sides to belong to the loop.
- Excludes: exact edge degree at a vertex; a count of selected cells in an
  orthogonal neighbourhood; a weighted sum of parallel links; an unmarked face
  with no local count.
- Parameters: face topology, boundary-edge multiplicity, clue range,
  contribution of shared edges and partial-violation feedback.
- Evidence: [Loopy decomposition](../games/g-l/loopy.md).
- Novelty: not assessed.

## CON-127 — Exactly one simple selected-edge cycle

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: every selected edge must belong to one non-empty connected
  component in which every incident vertex has selected degree two, so the
  complete selected subgraph is exactly one simple cycle.
- Includes: Loopy and Pearl accepting one unbroken loop and rejecting branches,
  open paths, isolated extra segments and two disjoint loops even when their
  respective local clues are satisfied.
- Excludes: merely requiring connectivity while permitting branches; global
  acyclicity; one traced endpoint-to-endpoint path; several independent cycles;
  a closed route that may revisit vertices.
- Parameters: selected-edge predicate, vertex and component scope, empty-state
  policy, parallel-edge policy and completion feedback.
- Evidence: [Loopy decomposition](../games/g-l/loopy.md) and
  [Pearl decomposition](../games/m-r/pearl.md).
- Novelty: not assessed.

## CON-128 — Shared-boundary adjacent-class exclusion

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: any two distinct fixed regions sharing a positive-length segment
  of boundary must receive different values from one common assignment domain.
- Includes: every boundary-adjacent pair of Map regions requiring different
  colours among the same four-colour palette.
- Excludes: regions that meet only at one point; all-different coverage across
  a multi-position unit; minimum-distance exclusion between selected cells;
  forbidding visual overlap without assigning region classes.
- Parameters: region topology, shared-boundary predicate, assignment domain,
  diagonal or point-contact policy and partial-conflict feedback.
- Evidence: [Map decomposition](../games/m-r/map.md).
- Novelty: not assessed.

## CON-129 — Exactly one centre marker per edge-bounded component

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: every orthogonally connected cell component induced by the
  selected boundary edges must contain exactly one fixed centre marker, so no
  completed component is markerless or contains multiple markers.
- Includes: every Galaxies region containing its one dot, including dots that
  lie at a cell centre, shared cell edge or grid vertex.
- Excludes: merely requiring one clue of any kind per region; assigning every
  cell directly to a marker without boundary-defined components; allowing a
  marker on a separating edge; requiring one selected object per fixed region.
- Parameters: component adjacency, marker positions, boundary convention,
  centre-cell ownership and partial-violation feedback.
- Evidence: [Galaxies decomposition](../games/g-l/galaxies.md).
- Novelty: not assessed.

## CON-131 — Connected equal-label region area equals label

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: every maximal component of positions joined through the declared
  adjacency relation and carrying one equal numeric label must contain exactly
  as many positions as that label specifies.
- Includes: every orthogonally connected region of digit `n` in Filling having
  exactly `n` cells, including a valid region with no original clue.
- Excludes: equal digits touching only diagonally; a pre-drawn region whose sum
  equals a clue; one clue per component; merely capping component size; a
  label that names a region without encoding its area.
- Parameters: adjacency relation, label domain, component maximality, clue
  requirement, partial-component feedback and completion timing.
- Evidence: [Filling decomposition](../games/a-f/filling.md).
- Novelty: not assessed.

## CON-130 — Half-turn closure about component centre

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: for every cell in a declared component, rotating that cell's
  centre by 180 degrees about the component's fixed centre marker must land on
  a cell in the same component, which may be the original cell at the rotation
  centre.
- Includes: each connected Galaxies region being invariant under a half-turn
  about its own unique dot.
- Excludes: mirror symmetry; visual similarity without exact cell membership;
  rotating the whole board as an action; a symmetric initial layout whose
  completed regions need not preserve symmetry.
- Parameters: transformation angle, centre lattice, cell geometry, component
  definition, outer-boundary clipping and violation feedback.
- Evidence: [Galaxies decomposition](../games/g-l/galaxies.md).
- Novelty: not assessed.

## CON-132 — Exact arithmetic cage evaluation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the assigned numeric values in every fixed connected cage must
  combine under that cage's displayed arithmetic operation to equal its
  displayed target exactly.
- Includes: Keen addition and multiplication cages of two or more cells, and
  two-cell subtraction or division cages whose operand order is unrestricted.
- Excludes: one exact sum over a fixed straight line; a clue that pre-assigns
  one cell; all-different coverage within a cage; arithmetic performed only
  for scoring after an otherwise valid assignment.
- Parameters: cage topology, numeric domain, operation set, target, operand
  order, permitted cage size and partial-conflict feedback.
- Evidence: [Keen decomposition](../games/g-l/keen.md).
- Novelty: not assessed.

## CON-133 — Marked turn flanked by straight path cells

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: every marked path vertex must be a turn, and the immediately
  preceding and following vertices along the selected path must both be
  straight rather than turns.
- Includes: every black Pearl clue lying on a loop corner while both adjacent
  loop cells continue straight.
- Excludes: requiring only that the marked cell be a turn; testing geometric
  neighbours not consecutive on the selected path; requiring merely one
  straight neighbour; a turn prohibition around an unselected marker.
- Parameters: path topology, marker class, turn predicate, along-path adjacency,
  flanking distance and endpoint policy.
- Evidence: [Pearl decomposition](../games/m-r/pearl.md).
- Novelty: not assessed.

## CON-134 — Marked straight adjacent to a path turn

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: every marked path vertex must be straight, and at least one of
  its immediately preceding or following vertices along the selected path
  must be a turn.
- Includes: every white Pearl clue lying on a straight loop segment with a
  corner in at least one adjacent loop cell.
- Excludes: requiring both adjacent path cells to turn; testing every geometric
  neighbour rather than the two path neighbours; requiring only straightness;
  a clue outside the selected path.
- Parameters: path topology, marker class, straight predicate, along-path
  adjacency, existential side condition and endpoint policy.
- Evidence: [Pearl decomposition](../games/m-r/pearl.md).
- Novelty: not assessed.

## CON-135 — Arrow-ray consecutive-successor relation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: for every assigned ordinal value below the domain maximum, the
  position carrying its immediate successor must lie at positive distance on
  the fixed row, column or diagonal ray indicated by the first position.
- Includes: a Signpost cell numbered `n` pointing directly along its displayed
  arrow ray to the cell numbered `n+1`, with any number of intervening cells.
- Excludes: requiring geometric adjacency; merely increasing labels without a
  directional predicate; an arrow that moves an actor until collision; one
  fixed paired endpoint; selecting the nearest target only.
- Parameters: direction vocabulary, ray geometry, ordinal domain, permitted
  distance, endpoint convention and immutable-label positions.
- Evidence: [Signpost decomposition](../games/s-z/signpost.md).
- Novelty: not assessed.

## CON-136 — Persistent prerequisite-gated mechanism dependency

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an addressed mechanism operation is available only while every
  declared earlier exposure, acquisition, assembly or unlock state in its
  authored dependency set persists.
- Includes: The Room requiring the plate before screw removal, the recovered
  lens before eyepiece viewing, the crown-key unlock before ring access and all
  three matched rings before safe-door opening; Machinarium requiring torso
  exposure before assembly, the doll before leg recovery, both tool parts
  before combination and the prepared rig before arm recovery and exit.
  Cyberpunk 2077 likewise gates later main jobs, interactions and mechanisms
  behind persistent prior-job, acquisition and retained-choice state.
- Excludes: an action blocked only by current spatial collision; one fixed
  item–target type match with no earlier state; a purely presentational sequence
  that can be performed in any mechanical order.
- Parameters: dependency graph, prerequisite predicate, persistence, alternate
  branches, skipped states, reset scope and unavailable-action feedback.
- Evidence: [The Room decomposition](../games/s-z/the-room.md),
  [Machinarium decomposition](../games/m-r/machinarium.md),
  [The Longest Journey decomposition](../games/s-z/the-longest-journey.md), and
  [Day of the Tentacle decomposition](../games/a-f/day-of-the-tentacle.md), and
  [Stardew Valley decomposition](../games/s-z/stardew-valley.md), and
  [The Talos Principle decomposition](../games/s-z/the-talos-principle.md), and
  [Cyberpunk 2077 decomposition](../games/a-f/cyberpunk-2077.md).
- Novelty: not assessed.

## CON-137 — Held-item configuration-to-fixture compatibility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: applying one held articulated item to an addressed fixture is
  legal only when the item's committed functional configuration matches that
  fixture's fixed acceptance class.
- Includes: The Room's peculiar key requiring its spiral shape for the side
  lock and its crown shape for the front lock.
- Excludes: matching only item identity regardless of configuration; selecting
  an orientation after an item is already placed; static adjacent-edge matching;
  automatically consuming a carried key at any generic locked barrier.
- Parameters: item configuration domain, fixture class, symmetry equivalence,
  tolerance, rejection feedback, retention and post-use configuration.
- Evidence: [The Room decomposition](../games/s-z/the-room.md).
- Novelty: not assessed.

## CON-138 — Transient held-item state gates composite compatibility and use

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a held object may enter or enable a declared composite only while
  its temporary functional state satisfies compatibility, and the composite's
  addressed use remains legal only while that same state persists.
- Includes: The Longest Journey accepting the rubber ducky into the clamp-line
  assembly only while inflated and retrieving the track key only before the
  unpatched ducky's inflation expires.
- Excludes: permanent configuration-to-fixture matching; mere possession of
  two item identities; a recipe with no stateful constituent; a deadline that
  changes score but not action legality.
- Parameters: constituent identity, required temporary state, combination
  stage, usable interval, expiry transition, rejection feedback and retry rule.
- Evidence: [The Longest Journey decomposition](../games/s-z/the-longest-journey.md).
- Novelty: not assessed.

## CON-139 — Exact distinct typed hand-in set

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a disclosed multi-item commission completes only after one
  addressed recipient has accepted exactly one instance of every required
  distinct item type; unsupported identities, duplicate credit and incomplete
  proper subsets cannot satisfy the set.
- Includes: Day of the Tentacle requiring one oil, one vinegar and one
  gold-plated quill before Red Edison can construct the super-battery.
- Excludes: an unordered inventory retained by the player; a numeric resource
  cost; a single requested item; a recipe accepting substitutes; direct
  combination whose constituents are selected together by the player.
- Parameters: required type set, multiplicity, recipient, acceptance feedback,
  partial-set persistence, order freedom, substitutions and completion edge.
- Evidence: [Day of the Tentacle decomposition](../games/a-f/day-of-the-tentacle.md).
- Novelty: not assessed.

## CON-140 — Typed collection slots with fixed and alternative quotas

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each persistent collection group declares eligible inventory
  identities, per-identity quantities and any minimum quality; completion
  requires its slot quota, which may demand every displayed identity or a
  declared number of distinct choices from a larger displayed option set.
- Includes: Stardew Valley's Blacksmith's Bundle requiring all three displayed
  bars, Geologist's Bundle requiring all four minerals and Adventurer's Bundle
  accepting any two distinct options from Slime, Bat Wing, Solar Essence and
  Void Essence at their shown quantities.
- Excludes: one exact character commission with no substitutes; a scalar price;
  an item recipe selected and resolved atomically; an undisclosed random
  collection target.
- Parameters: eligible type set, required count per identity, minimum quality,
  slot quota, distinctness, fixed-versus-alternative mode and excess handling.
- Evidence: [Stardew Valley decomposition](../games/s-z/stardew-valley.md).
- Novelty: not assessed.

## CON-141 — Gapless non-overlapping finite-footprint exact cover

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a complete arrangement of a declared finite rigid-piece multiset
  is valid only when every receiving-board cell belongs to exactly one placed
  footprint, leaving neither multiply occupied nor uncovered positions.
- Includes: covering The Talos Principle's first A1 4 × 3 arranger with its
  collected green `L`, `J` and `Z` tetrominoes without overlap or gaps.
- Excludes: overwrite-order composition; exact-once cover restricted to
  two-cell adjacency relations; ordinary capacity that permits empty cells;
  matching a typed target while allowing footprints to overlap.
- Parameters: board topology, piece footprints, orientation sets, overlap
  rejection, required coverage, identity multiplicity and acceptance timing.
- Evidence: [The Talos Principle decomposition](../games/s-z/the-talos-principle.md).
- Novelty: not assessed.

## CON-142 — Four cardinal orthographic traversal frames

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: ordinary traversal is evaluated only in one of four horizontal
  axis-aligned orthographic views; a legal view command changes the frame by
  exactly one quarter-turn, and avatar movement is unavailable while the
  transition between settled frames is resolving.
- Includes: Fez limiting Gomez's platforming to four classic 2D perspectives
  and suspending movement and time during a view rotation.
- Excludes: unrestricted 3D camera orbit; eight-direction isometric facing;
  simultaneous movement during a continuously steerable camera turn; rotating
  the physical level as a gravity puzzle.
- Parameters: view count, turn increment, horizontal axis, transition lock,
  input buffering, view-restricted rooms and post-rotation action limits.
- Evidence: [Fez decomposition](../games/a-f/fez.md).
- Novelty: not assessed.

## CON-143 — Camera-only route control over autonomous walker

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the player cannot issue directional locomotion commands to the
  represented walker; useful route control is limited to changing the
  perspective, pausing or resuming its automatic motion and optionally
  accelerating that unchanged motion.
- Includes: Echochrome's Walker advancing and turning under fixed locomotion
  rules while the player guides it by orbiting the stage and using thinking or
  speed controls.
- Excludes: directly steering an avatar; assigning behavioural roles to an
  autonomous population; drawing a route; placing persistent direction signs;
  choosing a remote destination for pathfinding.
- Parameters: default walking direction, dead-end turn rule, pause semantics,
  speed multiplier, fall handling and whether several walkers coexist.
- Evidence: [Echochrome decomposition](../games/a-f/echochrome.md).
- Novelty: not assessed.

## CON-144 — Traversal decisions require settled architecture

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: route connectivity and destination eligibility are evaluated
  only when every relevant manipulated architectural component occupies one of
  its authored snap poses; an intermediate gesture pose is not a legal
  traversal-decision state.
- Includes: Monument Valley waiting for the Chapter I bridge to settle before
  exposing the newly reachable pedestal route.
- Excludes: continuously changing topology while a free camera moves; physics
  traversal over every intermediate rigid-body pose; a turn animation that
  merely hides an already determined global collision slice.
- Parameters: legal pose set, snap tolerance, settle delay, input lock,
  destination invalidation, occupied-component policy and queued commands.
- Evidence: [Monument Valley decomposition](../games/m-r/monument-valley.md).
- Novelty: not assessed.

## CON-145 — Held perspective placement must remain collision-free

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: every live pose of a perspective-rescaled held object is bounded
  by the nearest sampled world geometry along its visible footprint; the object
  may approach that boundary but cannot be committed beyond it or intersect
  the blocking surface.
- Includes: Superliminal limiting a held Induction chess piece to the farthest
  depth at which its enlarged collision volume still clears the wall or other
  background geometry.
- Excludes: a fixed carry offset; a placement grid unrelated to camera depth;
  portal-surface eligibility; overlap removed destructively by a committed
  image; collision checks that occur only after an already accepted release.
- Parameters: ray origin, footprint sampling, occluder classes, safety margin,
  concavity approximation, candidate-pose correction, invalid feedback and
  release tolerance.
- Evidence: [Superliminal decomposition](../games/s-z/superliminal.md).
- Novelty: not assessed.

## CON-146 — Portable cube manipulation requires matching gravity colour

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a colour-addressed portable cube can be picked up and deliberately
  placed only while the currently selected global gravity frame has the same
  colour; in every other frame the cube remains non-manipulable world geometry.
- Includes: moving Manifold Garden's red cube only in red gravity and its blue
  cube only in blue gravity before placing each on a matching fixture.
- Excludes: colour-keyed doors with an inventory key; gravity affecting every
  object identically regardless of type; a cosmetic colour change; a cube that
  can always be carried but activates only a matching receiver.
- Parameters: colour domain, frame-to-colour map, eligible object classes,
  pickup rejection, held-object behaviour during frame change, target matching
  and visual feedback.
- Evidence: [Manifold Garden decomposition](../games/m-r/manifold-garden.md).
- Novelty: not assessed.

## CON-147 — Rigid-object pickup requires avatar-relative manageable scale

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a physical representation can be picked up only while its size
  relative to the current avatar lies inside the authored manipulation
  envelope; a homologous smaller representation may remain reachable even when
  the normal or outer one is too large.
- Includes: moving Maquette's oversized red blocker through its small model
  representation and leaving a giant key bridge fixed while its smaller
  homolog can still be handled.
- Excludes: weight capacity with no scale relation; colour-gated pickup;
  collision-bounded sightline placement; an object that is always portable but
  activates only a size-matched receiver.
- Parameters: avatar scale, minimum and maximum object extent, reach, mass
  override, held clearance, rejection feedback and recursion layer.
- Evidence: [Maquette decomposition](../games/m-r/maquette.md).
- Novelty: not assessed.

## CON-148 — Spatial replacement requires the affected threshold to be unobserved

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an armed authored room or doorway replacement may resolve only
  while the affected threshold is outside the player's current view; continuous
  observation preserves the present destination even when the other trigger
  prerequisites are satisfied.
- Includes: Antichamber preserving the usable `Now You See It` door while the
  player keeps looking at it, but permitting its destination to change after
  the player faces the glass window.
- Excludes: an object that exists only when centred in view; line-of-sight
  targeting; occlusion used only as information; a portal surface that remains
  traversable while watched; world changes hidden only by a cutscene.
- Parameters: visibility volume, occlusion policy, peripheral threshold,
  trigger ordering, minimum unobserved duration and reobservation behaviour.
- Evidence: [Antichamber decomposition](../games/a-f/antichamber.md).
- Novelty: not assessed.

## CON-149 — Order-five square incidence governs local route adjacency

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: traversable surfaces use the regular hyperbolic `{4,5}`
  incidence rule, so five equal regular quadrilateral sectors meet around one
  vertex and produce one more local branch than a flat square grid permits.
- Includes: Hyperbolica's square-tiled hyperbolic ground and maze neighbourhoods
  whose 72-degree square corners close only in groups of five.
- Excludes: four Euclidean squares around a point; five decorative paths that
  do not share a metric vertex; portal edges; periodic copies; an arbitrary
  graph laid out with curved artwork.
- Parameters: Schläfli pair, edge length, polygon angle, collision seams,
  branch labelling, authored obstacles and numerical tolerance.
- Evidence: [Hyperbolica decomposition](../games/g-l/hyperbolica.md).
- Novelty: not assessed.

## CON-150 — Bitruncated order-three heptagonal incidence governs cell adjacency

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the standard traversable cell graph is the bitruncation of the
  regular hyperbolic `{7,3}` tiling, so decision-bearing hexagonal and
  heptagonal cells inherit adjacency from three heptagons meeting at each
  underlying vertex.
- Includes: standard HyperRogue terrain and pursuit on its hyperbolic
  soccer-ball tiling.
- Excludes: the unbitruncated `{7,3}` experiment; a flat `{6,3}` hex grid;
  `{4,5}` square incidence; arbitrary graph art with no rule-bearing tiling;
  projection distortion alone.
- Parameters: source Schläfli pair, bitruncation, cell class, walls, land
  overlays, wrapping, alternate geometry mode and adjacency lookup.
- Evidence: [HyperRogue decomposition](../games/g-l/hyperrogue.md).
- Novelty: not assessed.

## CON-151 — Role-exclusive state and control authority

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: only one declared human role may inspect and manipulate the live
  problem object, while the other role has no direct view or control channel
  to that object and must act through communication.
- Includes: the Defuser alone viewing, rotating and operating the bomb while
  Experts cannot see or touch it.
- Excludes: two players sharing the same board; optional division of labour;
  switching among simulated bodies; an autonomous agent that receives a role.
- Parameters: acting-role count, allowed observers, view-sharing prohibition,
  controller handoff and remote-play medium.
- Evidence: [Keep Talking and Nobody Explodes decomposition](../games/g-l/keep-talking-and-nobody-explodes.md).
- Novelty: not assessed.

## CON-152 — First-applicable ordered module-rule precedence

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a module's accepted control is determined by testing a declared
  ordered list of state predicates and using the first matching branch;
  satisfying a later branch cannot override an earlier applicable one.
- Includes: the colour/count/position cases for Wires and the appearance,
  battery and indicator cases for the Button in Bomb Defusal Manual version 1.
- Excludes: a conjunction where all constraints must hold simultaneously; an
  unordered scoring table; player-authored rule order; random branch choice.
- Parameters: predicate order, inspected state fields, fallback branch,
  selected control and cross-module casing facts.
- Evidence: [Keep Talking and Nobody Explodes decomposition](../games/g-l/keep-talking-and-nobody-explodes.md).
- Novelty: not assessed.

## CON-153 — Finite recoverable-strike allowance

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an attempt permits a fixed positive number of incorrect committed
  controls to accumulate as persistent strikes, and reaching the declared
  strike threshold terminates the whole attempt unsuccessfully even if legal
  controls would otherwise remain.
- Includes: a standard Keep Talking and Nobody Explodes bomb exploding when
  the third strike is recorded.
- Excludes: one immediately terminal hazard; a move budget spent by both correct
  and incorrect actions; mistakes that affect score only; per-unit health.
- Parameters: threshold, starting strikes, persistence across modules, whether
  a mode omits the indicator and the interaction with countdown rate.
- Evidence: [Keep Talking and Nobody Explodes decomposition](../games/g-l/keep-talking-and-nobody-explodes.md).
- Novelty: not assessed.

## CON-154 — Complete one-to-one glyph-to-meaning page mapping

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: one validation page must assign every displayed unknown glyph to
  exactly one distinct illustrated meaning and fill every meaning slot exactly
  once before the mapping can be submitted as a complete interpretation.
- Includes: bijectively matching open, closed and door pictures to the first
  three discovered Devotee glyphs in Chants of Sennaar.
- Excludes: free-text annotation; repeated use of one glyph; a partially filled
  page; ordinary sentence order; an unconstrained many-to-many tag set.
- Parameters: glyph count, meaning-slot count, duplicate policy, empty-slot
  policy, reassignment and submission threshold.
- Evidence: [Chants of Sennaar decomposition](../games/a-f/chants-of-sennaar.md).
- Novelty: not assessed.

## CON-155 — First glyph-page validation gates onward traversal

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the opening tutorial prevents onward world progression until the
  first bounded glyph page has been correctly validated, even if its associated
  environmental mechanism has already been configured.
- Includes: Chants of Sennaar requiring confirmation of open, closed and door
  before the player can continue beyond the tutorial gate.
- Excludes: an optional codex entry; a later page that can be postponed; a door
  opened solely by its world switch; a narrative checkpoint with no answer.
- Parameters: gated threshold, required page, mechanism prerequisite, retry
  policy, hint timing and persistence after success.
- Evidence: [Chants of Sennaar decomposition](../games/a-f/chants-of-sennaar.md).
- Novelty: not assessed.

## CON-156 — Revealed rules remain jointly binding on one mutable answer

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: every rule added to a sequential rule window remains active, and
  the one current mutable answer must satisfy their full conjunction rather
  than only the newest rule.
- Includes: The Password Game retaining Rules 1-9 so a later edit that solves
  one requirement may invalidate an earlier one.
- Excludes: replacing one challenge with the next; independent answer fields;
  optional achievements; a fixed rule set disclosed completely at the start.
- Parameters: rule count, predicate catalogue, shared answer scope, activation
  permanence and treatment of mutually interacting substrings.
- Evidence: [The Password Game decomposition](../games/s-z/the-password-game.md).
- Novelty: not assessed.

## CON-157 — Current-day policy jointly defines case admissibility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: one case may receive the accepting verdict only when its visible
  documents, statements and identity satisfy the complete conjunction of rules
  active for the current workday; that conjunction may be replaced or amended
  at the next day boundary.
- Includes: Papers, Please Day 4 requiring a passport and current documents,
  an entry permit for foreigners, an identity card for Arstotzkans and refusal
  of wanted criminals, even though Day 3 used foreign entry tickets instead.
- Excludes: a rule stack that grows during one mutable answer; one immutable
  ruleset across every session; optional scoring conditions; a single selected
  fact-pair relation.
- Parameters: day, entrant class, required-document predicates, validity
  predicates, bulletin amendments, exceptions and policy replacement order.
- Evidence: [Papers, Please decomposition](../games/m-r/papers-please.md).
- Novelty: not assessed.

## CON-158 — Exact ordered cardinal trace for one patterned seal

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: one addressed seal accepts exactly its authored finite cardinal
  sequence in order; changing, omitting, mirroring or reordering a direction
  does not satisfy that seal.
- Includes: `Down, Right, Up, Left, Up, Right` for TUNIC's scoped door beside
  the Overworld fountain.
- Excludes: any valid route to a destination; an unordered button set; a code
  shared automatically by every seal; possession of the clue page itself.
- Parameters: direction alphabet, sequence, length, symmetry, target identity,
  prefix handling and retry policy.
- Evidence: [TUNIC decomposition](../games/s-z/tunic.md).
- Novelty: not assessed.

## CON-159 — Learned credential gates access without current-loop reacquisition

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: access to one addressed route requires that its exact credential
  already be registered as learned, but does not require a matching inventory
  object or a repeat visit to the credential source in the current iteration.
- Includes: Outer Wilds requiring the launch codes for the launch lift while a
  post-reset Hatchling may use the codes learned from Hornfels in the first loop.
- Excludes: an ungated route; a consumable key; a code that must be manually
  re-entered from memory; a permanent door-open flag retained through reset.
- Parameters: credential identity, acquisition source, route identity, current-
  iteration requirement, inventory substitution and consumption policy.
- Evidence: [Outer Wilds decomposition](../games/m-r/outer-wilds.md).
- Novelty: not assessed.

## CON-160 — Earliest-five visibility cap per archive query

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: one archive query may expose for playback no more than the first
  five records in the system's fixed chronological match order, with no next
  page or repeated-query rotation even when additional records qualify.
- Includes: Her Story requiring a narrower word or phrase to reach matching
  clips beyond a broad query's five visible results.
- Excludes: five actions per attempt; five stored bookmarks; ordinary paginated
  search; a random sample of five; hiding records until a story flag unlocks.
- Parameters: cap value, ordering key, total-count visibility, pagination
  policy, repeat-query behaviour and whether refinement changes eligibility.
- Evidence: [Her Story decomposition](../games/g-l/her-story.md).
- Novelty: not assessed.

## CON-161 — One-to-one typed directional panel-port pairing

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an explicit traversal-panel link is legal only between two
  currently unpaired endpoints on different panels whose transport type and
  directional polarity are complementary.
- Includes: pairing a left-facing door with a right-facing door, or a downward
  ladder endpoint with an upward ladder endpoint, in The Pedestrian.
- Excludes: door-to-ladder links; reusing one endpoint in several links; joining
  ports within one panel; matching touching terrain edges or visual scene seams.
- Parameters: endpoint types, polarity vocabulary, per-port capacity,
  cross-panel rule, line crossing, distance and invalid-link feedback.
- Evidence: [The Pedestrian decomposition](../games/s-z/the-pedestrian.md).
- Novelty: not assessed.

## CON-162 — Mounted compatible world orb gates contained-world entry

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a contained world is enterable from an outer location only while
  its unique orb occupies a compatible world-jump pedestal; a loose, carried or
  mismatched orb does not create that entry, and one orb cannot be both mounted
  and carried.
- Includes: Cocoon rejecting world entry until the orange orb is inserted into
  its receptive jump mechanism and suspending that entry when the orb is taken.
- Excludes: centre-cell clearance for an enterable grid box; surface material
  eligibility for a portal shot; possession of a key that opens a separate door.
- Parameters: orb identity, pedestal acceptance class, occupancy capacity,
  mounted-versus-carried exclusivity, entry side and unavailable feedback.
- Evidence: [Cocoon decomposition](../games/a-f/cocoon.md).
- Novelty: not assessed.

## CON-163 — Unlocked carried orb and compatible locus gate its ability

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an orb-specific world effect may resolve only when that orb's
  ability has been unlocked, the avatar currently carries that exact orb and
  the avatar occupies a compatible authored locus; losing any predicate makes
  the effect unavailable.
- Includes: Cocoon manifesting the orange orb's invisible bridge only after its
  ability is unlocked and while the orb is carried near a receptive route.
- Excludes: a permanent avatar upgrade; any carried object activating every
  receiver; a fixed switch whose state persists after the orb is set down.
- Parameters: unlock source, orb identity, carried-state predicate, locus type,
  activation radius, persistence after leaving and multiple-orb priority.
- Evidence: [Cocoon decomposition](../games/a-f/cocoon.md).
- Novelty: not assessed.

## CON-164 — Finite launched-body stock per attempt

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each committed launch irreversibly consumes one member of a
  visible finite attempt-local projectile stock, and no additional launch is
  available after the stock is exhausted.
- Includes: the ordered bird queue in Angry Birds Classic and the remaining
  ball count in Peggle Deluxe.
- Excludes: ammunition that regenerates during the same attempt; an unlimited
  launcher; a move budget where actions do not consume physical projectiles.
- Parameters: stock size, ordering, free-ball recovery, projectile identity and
  early-completion rule.
- Evidence: [Angry Birds Classic decomposition](../games/a-f/angry-birds-classic.md)
  and [Peggle Deluxe decomposition](../games/m-r/peggle-deluxe.md).
- Novelty: not assessed.

## CON-165 — Grip requires reachable contact and body leverage

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a hand grip exists only while that hand physically reaches an
  eligible surface and the player holds its channel; resulting motion remains
  limited by ragdoll mass, collision and available leverage.
- Includes: Human: Fall Flat ledge climbing and two-hand object manipulation.
- Excludes: magnetic attachment at range; scripted mantle animation; carrying
  an object without articulated contact.
- Parameters: contact distance, eligible materials, hand count, grip release,
  joint limits and body weight.
- Evidence: [Human: Fall Flat decomposition](../games/g-l/human-fall-flat.md).
- Novelty: not assessed.

## CON-166 — Two agents own four independent portal channels

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each of two controlled agents owns one replaceable pair of portal
  channels, and chamber solutions may require traversal through endpoints made
  by either owner while preserving all four identities.
- Includes: ATLAS and P-body in Portal 2's cooperative campaign.
- Excludes: one player controlling a single two-colour pair; two avatars sharing
  one undifferentiated portal pair; decorative team colours.
- Parameters: agent count, channels per agent, cross-owner traversal, placement
  authority and reset behaviour.
- Evidence: [Portal 2 cooperative decomposition](../games/m-r/portal-2-co-op.md).
- Novelty: not assessed.

## CON-167 — Household object must fit an accepted room support

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each unpacked object must occupy non-overlapping space on or in a
  support whose room and affordance classes accept that object.
- Includes: storing kitchenware in kitchen storage and clothes in suitable
  bedroom furniture in Unpacking.
- Excludes: one exact required coordinate; unrestricted decoration; inventory
  use on a single fixed mechanism.
- Parameters: room, support, containment, footprint, stacking and exceptions.
- Evidence: [Unpacking decomposition](../games/s-z/unpacking.md).
- Novelty: not assessed.

## CON-168 — Authored route thresholds delimit narrative choices

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a narrative choice is committed by entering one of the currently
  open authored routes; unavailable branches cannot be invented by free
  movement and a crossed threshold may close alternatives for that run.
- Includes: the two-door decision and downstream branch points in The Stanley
  Parable: Ultra Deluxe.
- Excludes: unconstrained open-world travel; text choices available regardless
  of position; merely missing optional scenery.
- Parameters: open routes, commit threshold, backtracking, branch closure and
  prior-run unlocks.
- Evidence: [The Stanley Parable: Ultra Deluxe decomposition](../games/s-z/the-stanley-parable-ultra-deluxe.md).
- Novelty: not assessed.

## CON-169 — External clue gates an in-world solution

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the information needed to complete an addressed in-world puzzle
  is intentionally absent from the ordinary world view and must be recovered
  from the game-authored external interface artefact.
- Includes: OneShot's host-file or mock-OS clue feeding a later in-game answer.
- Excludes: optional lore outside the game; an ordinary in-world manual; a clue
  available from an unauthorised guide.
- Parameters: clue channel, encoding, in-world receiver, platform equivalent
  and fallback accessibility channel.
- Evidence: [OneShot decomposition](../games/m-r/oneshot.md).
- Novelty: not assessed.

## CON-170 — Zoned development requires access and enabling services

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an authorised urban lot can develop only when its parcel has the
  required transport access and any utility or density prerequisites for that
  development stage.
- Includes: SimCity 4 and Cities: Skylines zones needing road frontage and
  suitable utilities or city conditions for development and upgrading.
- Excludes: aesthetic preference alone; a player-placed civic facility; a route
  that merely improves land value without gating the lot.
- Parameters: frontage, road access, power, water, density, parcel size and abandonment.
- Evidence: [SimCity 4 Deluxe Edition decomposition](../games/s-z/simcity-4-deluxe-edition.md)
  and [Cities: Skylines decomposition](../games/a-f/cities-skylines.md).
- Additional support: [Cities: Skylines II decomposition](../games/a-f/cities-skylines-ii.md),
  for development that requires road frontage on the drawn road graph, which
  is the frontage clause the located sources establish; utility shortage is a
  downstream penalty rather than an asserted universal development
  prerequisite.
- Novelty: not assessed.

## CON-171 — Managed construction and operation require solvency

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: construction requires sufficient treasury and retained managed
  infrastructure, services or staff commit recurring expenditure that must fit
  the domain budget or face its declared deficit consequences.
- Includes: SimCity 4 and Cities: Skylines construction costs, recurring
  upkeep, service-budget reductions and borrowing; RollerCoaster Tycoon
  Deluxe ride, path and stall construction paid from cash-on-hand plus monthly
  ride upkeep, research and staff wages against a bounded bank loan.
- Excludes: an abstract score cost; autonomous private development not paid by
  the player; a single consumable move budget; one personal shop purchase.
- Parameters: managed domain, treasury, build cost, upkeep, wages, borrowing,
  deficit threshold and funding floor.
- Evidence: [SimCity 4 Deluxe Edition decomposition](../games/s-z/simcity-4-deluxe-edition.md)
  and [Cities: Skylines decomposition](../games/a-f/cities-skylines.md).
- Additional support: [Cities: Skylines II decomposition](../games/a-f/cities-skylines-ii.md),
  for road and facility construction paid once from the treasury and for the
  monthly upkeep each retained facility then charges against a treasury that no
  government subsidy replenishes.
- Additional support: [RollerCoaster Tycoon Deluxe decomposition](../games/m-r/rollercoaster-tycoon-deluxe.md),
  for a private managed park whose construction, ride upkeep and staff wages
  use the same solvency boundary without becoming municipal services.
- Novelty: carrier wording generalised by
  [`TAXONOMY_CHANGE_078`](../../research/taxonomy-changes/TAXONOMY_CHANGE_078.md).

## CON-172 — Entity operation requires compatible recipe and flow state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a production or transfer entity performs its declared operation
  only when its entity class accepts that recipe or item, required inputs are
  present and the destination can accept the resulting output.
- Includes: Factorio assembling machines accepting only recipes in their
  crafting category, inserters refusing incompatible or full destinations and
  furnaces waiting when ingredients, fuel or output capacity are unavailable.
- Excludes: insufficient electric satisfaction, which changes operation speed;
  a finite resource patch beneath an extractor; static footprint placement.
- Parameters: entity category, recipe, ingredient inventory, item filter,
  input/output capacity, insertion limit and blocked-result behaviour.
- Evidence: [Factorio decomposition](../games/a-f/factorio.md).
- Novelty: not assessed.

## CON-173 — Extractor placement requires compatible resource locus

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a persistent extraction entity may be placed or operate only
  when its declared coverage intersects a compatible world resource locus and
  any special extraction prerequisites are satisfied.
- Includes: Factorio mining drills requiring mineable ore beneath their mining
  area and pumpjacks requiring an oil well under the attachment point.
- Excludes: ordinary factory footprint clearance; a hand-mining target within
  reach; running out of a previously valid finite reserve.
- Parameters: extractor class, resource type, coverage footprint, attachment
  point, fluid input, mining hardness and exhausted-locus response.
- Evidence: [Factorio decomposition](../games/a-f/factorio.md).
- Novelty: not assessed.

## CON-174 — Card play requires current cost and target compatibility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a held card may be played only when the shared current resource
  can pay its effective cost and every required target satisfies that card's
  current eligibility rule.
- Includes: Slay the Spire cards requiring enough Energy and, for targeted
  attacks or skills, a living eligible enemy.
- Excludes: post-play effect resolution; selecting a card reward; a free-form
  spatial placement constraint.
- Parameters: effective cost, X-cost treatment, target count, target class,
  unplayable status and cost-changing effects.
- Evidence: [Slay the Spire decomposition](../games/s-z/slay-the-spire.md) and
  [The Binding of Isaac: Rebirth decomposition](../games/s-z/the-binding-of-isaac-rebirth.md),
  and [Magic: The Gathering Arena decomposition](../games/m-r/magic-the-gathering-arena.md).
- Novelty: not assessed.

## CON-175 — Persistent health depletion terminates the route or run

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: health lost in one encounter remains lost at later nodes unless
  explicitly restored, and exhausting the declared controlled actor or party
  threshold ends the complete multi-node route or run.
- Includes: Slay the Spire damage persisting between floors and zero player HP
  ending the climb; Final Fantasy VII party HP persisting among Reactor No. 1
  encounters and total party critical injury ending the attempt.
- Excludes: encounter-local health restored automatically after every battle;
  a recoverable life stock; score loss with no terminal survival threshold.
- Parameters: actor or party, maximum health, terminal threshold, healing
  sources, revival exceptions and route- or act-transition treatment.
- Evidence: [Slay the Spire decomposition](../games/s-z/slay-the-spire.md).
- Additional support: [Dead Cells decomposition](../games/a-f/dead-cells.md),
  for health that stays lost between rooms until the Passage fountain and ends the run at zero.
- Additional support: [Final Fantasy VII decomposition](../games/a-f/final-fantasy-vii.md),
  using the original PlayStation manual's HP, recovery and Game Over rules.
- Novelty: not assessed.

## CON-176 — Successor node must follow a visible route edge

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: ordinary progression may select only a node joined by a visible
  outgoing edge from the current route position; unconnected nodes on the next
  floor are inaccessible.
- Includes: Slay the Spire map traversal between connected successive floors.
- Excludes: drawing the route; unrestricted fast travel; choosing among
  outcomes within the current node.
- Parameters: edge direction, floor monotonicity, starting-node choice,
  exceptional route-changing modifiers and act boundary.
- Evidence: [Slay the Spire decomposition](../games/s-z/slay-the-spire.md).
- Novelty: not assessed.

## CON-177 — Bounded carried-consumable slot capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: persistent consumable items occupy a fixed number of carried
  slots, so acquiring another item requires a free slot or explicit disposal.
- Includes: Slay the Spire potion slots in an ordinary Ascension 0 run.
- Excludes: an unlimited general inventory; a bounded card hand replenished
  every turn; persistent passive relics with no shared slot cap.
- Parameters: slot count, empty-slot rule, replacement, disposal timing and
  modifiers.
- Evidence: [Slay the Spire decomposition](../games/s-z/slay-the-spire.md).
- Novelty: not assessed.

## CON-178 — Persistent deck membership defines combat draw supply

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: every ordinary combat begins from the current persistent run
  deck, and additions, removals, transformations and upgrades made between
  encounters change the card identities or versions that can be drawn later.
- Includes: Slay the Spire rebuilding the combat draw pile from the current
  deck at encounter start.
- Excludes: a fixed deck restored after every node; temporary generated cards
  that vanish after combat; drawing from a global collection without first
  adding cards to the run deck.
- Parameters: starting deck, persistent mutations, combat-only additions,
  curses, bottled cards and encounter setup effects.
- Evidence: [Slay the Spire decomposition](../games/s-z/slay-the-spire.md).
- Novelty: not assessed.

## CON-179 — Municipal tools and land purchases require population milestone

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a declared service, zone, policy, finance option or additional
  map-area purchase cannot be used until the current city has reached its
  associated population milestone.
- Includes: Cities: Skylines withholding higher-tier city services, dense
  zones, loans, policies and new area purchases before their milestones.
- Excludes: insufficient treasury after a tool is unlocked; a technology that
  must consume research resources; an authored scenario flag unrelated to
  city population.
- Parameters: threshold schedule, affected catalogue entries, area-purchase
  count, treasury cost after unlock and permanence after population decline.
- Evidence: [Cities: Skylines decomposition](../games/a-f/cities-skylines.md).
- Novelty: not assessed.

## CON-180 — Creature-card play requires open lane and declared cost payment

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a held creature may enter combat only if the selected friendly
  lane is unoccupied and the card's complete current free, Blood or Bone cost
  has been legally satisfied before placement resolves.
- Includes: Act I Inscryption rejecting a Beast card when all four friendly
  lanes are occupied, too few eligible sacrifices exist or the Bone pool is
  below its printed cost.
- Excludes: a target predicate for an immediate effect card; card draw; a
  spatial overworld placement category.
- Parameters: lane capacity, occupancy, cost class, effective amount, free-card
  rule, discounts and rejection feedback.
- Evidence: [Inscryption decomposition](../games/g-l/inscryption.md).
- Additional support: [Space Invaders decomposition](../games/s-z/space-invaders.md),
  for three factory-set bases, a one-time score extension and complete-credit
  Game Over when recoverable stock is exhausted.
- Novelty: not assessed.

## CON-181 — Blood payment requires sufficient eligible sacrifice value

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a pending Blood-cost card cannot be placed until the player has
  committed eligible controlled creatures whose declared sacrifice values meet
  or exceed every printed Blood pip.
- Includes: ordinary Act I Inscryption creatures contributing one Blood when
  sacrificed and Worthy Sacrifice contributing its declared greater value.
- Excludes: Bone costs paid from an accumulated pool; hostile kills; a map
  event that permanently removes a deck card for an upgrade.
- Parameters: required pips, eligible board cards, value modifiers,
  non-sacrificable cards, survival Sigils and overpayment.
- Evidence: [Inscryption decomposition](../games/g-l/inscryption.md).
- Novelty: not assessed.

## CON-182 — Fixed paired combat lanes constrain occupancy and attack relation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each side has one bounded row of mutually exclusive active card
  positions paired by index, and ordinary attacks interact only with the card
  or open scale path in the corresponding opposing lane.
- Includes: the four player and four Leshy active lanes in Act I Inscryption.
- Excludes: unrestricted target selection; multiple cards stacked in one active
  position; adjacency on a free-movement tactical grid.
- Parameters: lane count, paired index, occupancy, queued back row, movement
  Sigils, airborne bypass and multi-lane attacks.
- Evidence: [Inscryption decomposition](../games/g-l/inscryption.md).
- Novelty: not assessed.

## CON-183 — Finite recoverable life stock gates complete run failure

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: losing an encounter consumes one member of a visible finite life
  stock and permits continuation while any remain; losing with none remaining
  terminates and resets the complete run, while declared milestones may refill
  the stock.
- Includes: Act I Inscryption's two candles, ordinary battle loss extinguishing
  one candle, a later loss ending the run and boss progression relighting them.
- Excludes: one persistent health total; an immediate one-error puzzle failure;
  unlimited encounter retries with no run consequence.
- Parameters: starting lives, loss predicate, refill events, boss exceptions,
  tutorial gates and terminal transition.
- Evidence: [Inscryption decomposition](../games/g-l/inscryption.md).
- Novelty: not assessed.

## CON-184 — Settlement building requires an owned design and construction materials

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an ordinary settlement building can be committed and completed
  only when its design is currently owned and every declared construction
  material cost is paid or delivered under that settlement's build process.
- Includes: Against the Storm buildings requiring an acquired blueprint and
  delivered goods, and Frostpunk buildings unlocked by base rules, research or
  law with wood, steel or Steam Core costs.
- Excludes: universally available roads and camps; a machine requiring only
  footprint compatibility; temporary preview ghosts with no material cost.
- Parameters: blueprint source, material list, delivery, construction labour,
  refund and universal-building exceptions.
- Evidence: [Against the Storm decomposition](../games/a-f/against-the-storm.md).
- Novelty: not assessed.

## CON-185 — Finite reassignable population and staffed job slots

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: autonomous work requires assigning members of a finite population
  to bounded compatible job slots, and one worker cannot staff two jobs at once.
- Includes: assigning Against the Storm villagers to camps, production buildings
  and Glade Events.
- Excludes: machines operating without workers; cosmetic residents; direct
  control of one avatar.
- Parameters: species, worker count, job slots, proficiency, reassignment delay
  and housing or service capacity.
- Evidence: [Against the Storm decomposition](../games/a-f/against-the-storm.md).
- Novelty: not assessed.

## CON-186 — Queen's Impatience threshold terminates settlement

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: if the visible failure track reaches its maximum before the
  settlement success track is filled, the current settlement ends in failure.
- Includes: maximum Queen's Impatience ending an Against the Storm settlement.
- Excludes: population reaching zero through departures; abandoning manually;
  losing one timed Glade Event.
- Parameters: maximum, passive growth, event penalties, success reductions and
  difficulty.
- Evidence: [Against the Storm decomposition](../games/a-f/against-the-storm.md).
- Novelty: not assessed.

## CON-187 — Timed event deadline activates declared threat

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: after a hazardous event becomes active, its visible countdown
  continues unless paused by the global time controls, and reaching zero before
  resolution applies the listed adverse effect.
- Includes: unresolved dangerous or forbidden Glade Events in Against the Storm.
- Excludes: a hidden random penalty; a production quota with no failure effect;
  a global run-loss timer.
- Parameters: duration, pause, repeatability, threat effect and removal condition.
- Evidence: [Against the Storm decomposition](../games/a-f/against-the-storm.md).
- Novelty: not assessed.

## CON-188 — Bounded offer permits one persistent exclusive choice

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a declared offer remains unresolved until the player selects the
  permitted number of options, after which unselected alternatives are removed
  and the chosen result persists for its stated scope.
- Includes: one blueprint or cornerstone selected from an Against the Storm
  offer, subject to rerolls; one Grand Theft Auto V terminal Story Mode option;
  one Cyberpunk 2077 terminal alliance and final contract response; one of
  three room plans committed behind a Blue Prince doorway.
- Excludes: buying several affordable shop items; reversible settings; viewing
  options without committing any.
- Parameters: offer size, selections, rerolls, deferral, duration and duplicate
  rules.
- Evidence: [Against the Storm decomposition](../games/a-f/against-the-storm.md)
  [Grand Theft Auto V decomposition](../games/g-l/grand-theft-auto-v.md), and
  [Cyberpunk 2077 decomposition](../games/a-f/cyberpunk-2077.md), and
  [Blue Prince decomposition](../games/a-f/blue-prince.md).
- Novelty: not assessed.

## CON-189 — Event resolution requires compatible goods and staffed work duration

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a selected event resolution cannot complete until its declared
  goods are supplied and assigned workers perform the required uninterrupted or
  cumulatively tracked work.
- Includes: solving an Against the Storm Glade Event with workers and goods.
- Excludes: paying an instantaneous shop price; recipe production without an
  event deadline; a task completed solely by reaching a score.
- Parameters: goods, alternatives, worker slots, duration, interruption and
  consumption timing.
- Evidence: [Against the Storm decomposition](../games/a-f/against-the-storm.md).
- Novelty: not assessed.

## CON-190 — Embark destination must be revealed and within foothold range

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a new bounded run may begin only on a revealed persistent-map tile
  whose distance is inside the embarkation range of a currently valid origin.
- Includes: Against the Storm embarkation from the Smoldering City or a completed
  settlement during one world-map cycle.
- Excludes: unrestricted fast travel; movement inside the run; hidden route
  selection that reveals the destination only after commitment.
- Parameters: origin, range, tile visibility, occupation, cycle and modifiers.
- Evidence: [Against the Storm decomposition](../games/a-f/against-the-storm.md).
- Novelty: not assessed.

## CON-191 — Metaprogression upgrade requires resources and predecessor level

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a persistent upgrade cannot be bought until every listed resource
  cost is affordable and the preceding level or branch prerequisite is owned.
- Includes: Citadel upgrade levels in Against the Storm.
- Excludes: level-gated content that unlocks automatically; run-local trader
  purchases; a technology queue supplied over live time.
- Parameters: currencies, cost, predecessor, branch, level cap and refund.
- Evidence: [Against the Storm decomposition](../games/a-f/against-the-storm.md).
- Novelty: not assessed.

## CON-192 — Errand requires permission, skill and reachable work cell

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an agent may claim a colony errand only if permissions and learned
  skills allow it and a valid path reaches its interaction cell.
- Includes: Oxygen Not Included work blocked by traits, skills, door access or reachability.
- Excludes: relative priority after eligibility; missing recipe inputs; a directly controlled route.
- Parameters: agent, task, permission, skill, path, interaction cell, door and suit.
- Evidence: [Oxygen Not Included decomposition](../games/m-r/oxygen-not-included.md).
- Novelty: not assessed.

## CON-193 — Construction requires compatible cells and delivered material

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a construction plan completes only when its footprint, support
  and orientation remain compatible and the selected material has been delivered.
- Includes: Oxygen Not Included buildings, tiles, pipes, wires and rocket modules.
- Excludes: instant inventory placement; operating recipe inputs; visual-only plans.
- Parameters: footprint, support, rotation, material, mass, delivery, skill and construction time.
- Evidence: [Oxygen Not Included decomposition](../games/m-r/oxygen-not-included.md).
- Novelty: not assessed.

## CON-194 — Conduit and circuit obey capacity and material state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a utility segment transfers only compatible payload within packet
  or wattage limits; overload, blockage or phase change can damage or halt it.
- Includes: Oxygen Not Included pipe packet capacity, bridge direction, wire overload and phase damage.
- Excludes: open-cell fluid movement; recipe storage; unbounded abstract connections.
- Parameters: network, direction, packet, state, wattage, rating, overload and damage.
- Evidence: [Oxygen Not Included decomposition](../games/m-r/oxygen-not-included.md).
- Novelty: not assessed.

## CON-195 — Agent survival requires breathable, fed and thermally viable state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a colony agent remains operational only while oxygen, calories,
  body temperature and health stay above failure thresholds.
- Includes: Oxygen Not Included suffocation, starvation, temperature injury and death.
- Excludes: recoverable stress responses; a colony-wide scripted timer; suit eligibility.
- Parameters: breath, pressure, calories, temperature, health, incapacitation, rescue and death.
- Evidence: [Oxygen Not Included decomposition](../games/m-r/oxygen-not-included.md).
- Novelty: not assessed.

## CON-196 — Trained skills raise individual morale expectation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: every learned skill contributes expectation cost, so training an
  agent without enough morale creates persistent stress pressure.
- Includes: Oxygen Not Included skill tiers and interest-adjusted morale requirements.
- Excludes: research cost; ordinary experience; global difficulty.
- Parameters: skill, tier, interest, expectation increase, morale and stress rate.
- Evidence: [Oxygen Not Included decomposition](../games/m-r/oxygen-not-included.md).
- Novelty: not assessed.

## CON-197 — Building operation requires compatible environment and flows

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a colony building operates only while declared worker, material,
  power, conduit, temperature and output conditions are satisfied.
- Includes: Oxygen Not Included pumps, generators, stations, production and life-support buildings.
- Excludes: construction; personal survival; network-wide capacity damage.
- Parameters: worker, input, output, power, port, temperature, flooding, storage and automation.
- Evidence: [Oxygen Not Included decomposition](../games/m-r/oxygen-not-included.md).
- Novelty: not assessed.

## CON-198 — Embark package shares one finite preparation budget

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: starting skills, items, animals and supplies all spend from one
  fixed preparation allowance before the site begins.
- Includes: Dwarf Fortress seven-dwarf embark preparation points.
- Excludes: free difficulty presets; later caravan purchases; fixed loadouts.
- Parameters: total points, skill costs, item costs, quantities and remainder.
- Evidence: [Dwarf Fortress decomposition](../games/a-f/dwarf-fortress.md).
- Novelty: not assessed.

## CON-199 — Fortress job claim requires labour, path, tool and material

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an autonomous job remains unavailable unless an eligible worker
  can reach its interaction point and every required tool, workshop and
  material is compatible and obtainable.
- Includes: Dwarf Fortress mining, hauling, construction and workshop jobs.
- Excludes: direct unit commands; machine recipes that need no worker.
- Parameters: labour, work detail, worker, path, tool, workshop, material and access.
- Evidence: [Dwarf Fortress decomposition](../games/a-f/dwarf-fortress.md).
- Novelty: not assessed.

## CON-200 — Stockpile filter, capacity and links constrain hauling

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an item may enter storage only if its category is accepted,
  usable capacity remains and any declared source or destination link permits it.
- Includes: Dwarf Fortress stockpile customisation, bins, barrels and links.
- Excludes: workshop recipe compatibility; unrestricted floor dumping.
- Parameters: category, material, quality, container, tile capacity and links.
- Evidence: [Dwarf Fortress decomposition](../games/a-f/dwarf-fortress.md).
- Novelty: not assessed.

## CON-201 — Fortress institutions require declared office, room and status

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: administrative actions and noble progression remain unavailable
  or penalised until a qualified officeholder, required room value and
  settlement threshold are satisfied.
- Includes: Dwarf Fortress manager validation, broker trading, noble quarters,
  mandates and monarch eligibility.
- Excludes: ordinary labour eligibility; cosmetic room labels.
- Parameters: office, appointee, population, wealth, room type, room value,
  mandate, deadline and penalty.
- Evidence: [Dwarf Fortress decomposition](../games/a-f/dwarf-fortress.md).
- Novelty: not assessed.

## CON-202 — Allowed area and policy bound autonomous interaction

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an autonomous resident may perform ordinary work or consumption
  only where its allowed area and current personal policy permit the target.
- Includes: RimWorld allowed areas, forbidden items and food, drug, apparel or medicine policies.
- Excludes: drafted emergency action; pathfinding geometry itself; work priority.
- Parameters: area, resident, target, forbidden state, policy filter and exception.
- Evidence: [RimWorld decomposition](../games/m-r/rimworld.md).
- Novelty: not assessed.

## CON-203 — Mental break suspends ordinary player control

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: once mood remains below a resident-specific break threshold and a
  break fires, ordinary work, area and direct orders are unavailable until recovery or interruption.
- Includes: RimWorld minor, major and extreme mental breaks.
- Excludes: voluntary idling; combat stun; low morale that leaves control intact.
- Parameters: mood, threshold, severity, break type, duration and interruption.
- Evidence: [RimWorld decomposition](../games/m-r/rimworld.md).
- Novelty: not assessed.

## CON-204 — Caravan load and route require viable travelling group

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a world caravan must include a capable colonist and keep carried
  mass, food, movement and route conditions viable for formation and travel.
- Includes: RimWorld caravan membership, carrying capacity, supplies and terrain speed.
- Excludes: local stockpile hauling; an arriving non-player trader.
- Parameters: colonist, mass, nutrition, animals, terrain, weather and destination.
- Evidence: [RimWorld decomposition](../games/m-r/rimworld.md).
- Novelty: not assessed.

## CON-205 — Ship launch requires connected parts and completed reactor startup

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: launch remains unavailable until required connected ship parts
  exist, the reactor survives its startup interval and at least one casket is occupied.
- Includes: the RimWorld base-game constructed-ship ending.
- Excludes: reaching the prebuilt journey-offer ship; DLC endings; reactor activation alone.
- Parameters: parts, connectivity, caskets, occupants, startup duration and reactor survival.
- Evidence: [RimWorld decomposition](../games/m-r/rimworld.md).
- Novelty: not assessed.

## CON-206 — Terrain breaking requires a reachable mutable target and eligible tool

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a terrain-cell break succeeds only when the targeted block, wall
  or placed object is reachable and mutable and the held hand or tool satisfies
  its harvest rule.
- Includes: Minecraft Survival reach- and tool-dependent mining; Terraria tool
  range, pickaxe power, axe class and hammer-dependent wall removal.
- Excludes: unrestricted Creative-mode edits; a factory footprint check; a
  grid-puzzle placement with no embodied reach.
- Parameters: projection, layer, reach, line of sight, hardness, tool class,
  tool tier and protection rule.
- Evidence: [Minecraft decomposition](../games/m-r/minecraft.md) and
  [Terraria decomposition](../games/s-z/terraria.md).
- Novelty: not assessed.

## CON-207 — Crafting result requires exact spatial ingredient arrangement

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a crafting result is available only when a supported grid exposes
  the recipe's exact item identities, required quantities and required cell
  arrangement; missing, substituted or wrongly placed ingredients reject it.
- Includes: Minecraft 2×2 and crafting-table 3×3 recipes.
- Excludes: a queued recipe using ingredients from one inventory; a generic
  combination of two held objects; freeform machine configuration.
- Parameters: grid size, cell pattern, item identity, stack count, recipe-book
  state, result and remainder.
- Evidence: [Minecraft decomposition](../games/m-r/minecraft.md).
- Novelty: not assessed.

## CON-208 — Tile placement requires reachable compatible space and support

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: tile placement is legal only when the addressed cell or footprint
  is within reach, accepts the held tile state, has any required support and is
  not occupied by incompatible world or entity geometry.
- Includes: Minecraft Survival adjacent block placement; Terraria block, wall,
  torch and support-dependent furniture placement.
- Excludes: tool-dependent breaking; unrestricted Creative edits; factory footprints.
- Parameters: projection, layer, reach, anchor, footprint, occupancy, collision,
  tile state and support.
- Evidence: [Minecraft decomposition](../games/m-r/minecraft.md) and
  [Terraria decomposition](../games/s-z/terraria.md).
- Novelty: not assessed.

## CON-209 — Portal activation requires its complete typed frame condition

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a dimension portal activates only when its frame has the required
  type, geometry and completion input for that portal class.
- Includes: Minecraft Nether obsidian-frame ignition and twelve filled End
  portal frame slots, including any Eyes generated already inserted.
- Excludes: entering an active portal; a decorative incomplete frame.
- Parameters: portal class, frame blocks, geometry, filled slots and activator.
- Evidence: [Minecraft decomposition](../games/m-r/minecraft.md).
- Novelty: not assessed.

## CON-210 — Inventory transfer is bounded by typed stack and slot capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: pickup or transfer accepts only item quantities that fit a
  compatible partial stack or free carried slot, leaving any excess outside.
- Includes: Minecraft Survival inventory pickup and carried stack limits.
- Excludes: an unlimited abstract resource counter; one container's fixed unit cells.
- Parameters: item type, stack limit, partial stack, free slot and remainder.
- Evidence: [Minecraft decomposition](../games/m-r/minecraft.md),
  [Monster Hunter Wilds decomposition](../games/m-r/monster-hunter-wilds.md)
  and [Pokémon Legends: Z-A decomposition](../games/m-r/pokemon-legends-z-a.md).
- Evidence: [Terraria decomposition](../games/s-z/terraria.md).
- Additional support: [Don't Starve Together decomposition](../games/a-f/dont-starve-together.md),
  for carried stacks and finite inventory slots.
- Additional support: [Resident Evil 2 (2019 remake) decomposition](../games/m-r/resident-evil-2-2019.md),
  for pickups that require a free inventory slot or a compatible typed ammunition stack.
- Additional support: [Resident Evil: Director's Cut decomposition](../games/m-r/resident-evil-directors-cut.md),
  for handgun, ammunition, key and ribbon pickups competing for Chris's six carried slots.
- Additional support: [Darkest Dungeon decomposition](../games/a-f/darkest-dungeon.md),
  for the sixteen expedition inventory slots and typed stack limits that bound loot pickup.
- Additional support: [Pokémon Red Version decomposition](../games/m-r/pokemon-red-version.md),
  for bounded Bag item slots and Poké Ball quantities, including preserving a
  free slot for Brock's TM34 reward.
- Novelty: not assessed.

## CON-211 — City facility operation requires a street connection to the generator

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a placed city facility can perform its ordinary powered function
  only while an adjacent street connects it through the street network to the
  central generator.
- Includes: Frostpunk workplaces, homes and services requiring street-carried
  heat and power connectivity.
- Excludes: footprint placement; carried-goods transport; heat-zone radius.
- Parameters: facility, adjacent segment, generator root, network continuity
  and disconnected response.
- Evidence: [Frostpunk decomposition](../games/a-f/frostpunk.md).
- Novelty: not assessed.

## CON-212 — Law signing requires cooldown, prerequisite and open branch

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a civic law may be signed only after predecessor conditions are
  satisfied, the signing cooldown has elapsed and no exclusive alternative has
  already closed its branch.
- Includes: Frostpunk Adaptation prerequisites, alternative pairs and exclusive
  Order-versus-Faith Purpose paths.
- Excludes: technology research cost; a temporary event choice; repealing a law.
- Parameters: predecessor, cooldown, branch, exclusive alternative, scenario
  availability and signed state.
- Evidence: [Frostpunk decomposition](../games/a-f/frostpunk.md).
- Novelty: not assessed.

## CON-213 — Critical generator stress permits only its remaining emergency outcome

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: at critical generator stress the run can continue only through a
  currently available declared emergency sacrifice; otherwise the generator
  explodes and the city is lost.
- Includes: Frostpunk's first Steam Core or child repair response and later
  unrecoverable Overdrive explosion.
- Excludes: ordinary coal exhaustion; The Fall of Winterhome's faulty generator.
- Parameters: threshold, rescue count, Steam Core, eligible child, consequence and explosion.
- Evidence: [Frostpunk decomposition](../games/a-f/frostpunk.md).
- Novelty: not assessed.

## CON-214 — Unresolved Hope or Discontent crisis terminates captaincy

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: after Hope approaches zero or Discontent approaches maximum and
  starts its final warning, failure to restore the required track within the
  declared grace period ends the scenario through deposition or banishment.
- Includes: Frostpunk's two-day low-Hope and high-Discontent final warnings.
- Excludes: one unpopular law; population death without a civic crisis.
- Parameters: track, trigger, recovery target, grace period, suppression option
  and terminal consequence.
- Evidence: [Frostpunk decomposition](../games/a-f/frostpunk.md).
- Novelty: not assessed.

## CON-215 — Medical operation requires adequate heat, staff and compatible capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: treatment proceeds only while the facility remains warm enough,
  staffed by eligible workers and has an open bed whose rules accept the
  patient's illness stage.
- Includes: Frostpunk Medical Posts, Infirmaries and law-dependent grave care.
- Excludes: sickness creation; ordinary production; unlimited abstract healing.
- Parameters: heat threshold, staff type, efficiency, bed count, illness stage,
  law and interruption.
- Evidence: [Frostpunk decomposition](../games/a-f/frostpunk.md).
- Novelty: not assessed.

## CON-216 — Scout formation and travel require Beacon capacity and available people

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a scout team can be formed and sent only when a functioning
  Beacon exposes free team capacity, the required available population is
  committed and the destination is currently revealed and reachable.
- Includes: A New Home five-worker scout teams and known Frostland nodes.
- Excludes: arriving refugees; city worker assignment; world-map teleportation.
- Parameters: Beacon, team cap, population cost, team state, destination
  visibility and route availability.
- Evidence: [Frostpunk decomposition](../games/a-f/frostpunk.md).
- Novelty: not assessed.

## CON-217 — Spherical factory placement must fit the current grid band

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a planetary entity or copied layout is legal only when its
  complete footprint maps to compatible unoccupied cells in the current curved
  grid band and satisfies any terrain or latitude-specific requirement.
- Includes: Dyson Sphere Program buildings and blueprints constrained by
  spherical latitude bands, grid warping and foundation state.
- Excludes: extractor-to-resource compatibility; orbital sphere-plan geometry;
  collision-free placement on a uniform flat grid.
- Parameters: planet, latitude band, footprint, orientation, cell alignment,
  terrain, foundation, collision and blueprint span.
- Evidence: [Dyson Sphere Program decomposition](../games/a-f/dyson-sphere-program.md).
- Novelty: not assessed.

## CON-218 — Mecha warp requires unlocked drive, energy and a Space Warper

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the directly controlled mecha may enter warp only after the
  required drive technology is unlocked, sufficient core energy is available
  and one carried Space Warper can be consumed.
- Includes: Dyson Sphere Program Icarus Drive Engine level four warp activation.
- Excludes: ordinary interplanetary sailing; a logistics vessel's station
  dispatch gate; faster ground movement.
- Parameters: drive level, core energy, warper inventory, activation command
  and insufficient-input feedback.
- Evidence: [Dyson Sphere Program decomposition](../games/a-f/dyson-sphere-program.md).
- Novelty: not assessed.

## CON-219 — Logistics dispatch requires a matched slot and eligible carrier

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a station trip starts only when compatible supply and demand
  slots exist, an appropriate carrier and minimum cargo are available, the
  origin can pay its launch energy and the route satisfies range and warper rules.
- Includes: Dyson Sphere Program planetary drones and interplanetary or
  interstellar logistics vessels.
- Excludes: belt movement between adjacent entities; manually withdrawing one
  stack; choosing the station's slot mode.
- Parameters: item, local or remote slot, carrier type, load threshold, station
  charge, route range, warp distance and warper policy.
- Evidence: [Dyson Sphere Program decomposition](../games/a-f/dyson-sphere-program.md).
- Novelty: not assessed.

## CON-220 — Solar-sail launch requires a valid orbit and firing window

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an EM-Rail Ejector launches a supplied solar sail only while a
  configured swarm orbit exists and the ejector's current planetary pose gives
  a legal firing angle to that orbit.
- Includes: Dyson Sphere Program ejectors waiting for target-orbit pitch.
- Excludes: rocket launch toward planned sphere nodes; receiver visibility;
  manually editing the swarm orbit.
- Parameters: orbit, ejector latitude and heading, planet rotation, pitch,
  valid window, sail supply and power.
- Evidence: [Dyson Sphere Program decomposition](../games/a-f/dyson-sphere-program.md).
- Novelty: not assessed.

## CON-221 — Carrier-rocket launch requires unfinished planned structure

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a supplied Vertical Launching Silo launches a Small Carrier Rocket
  only while its selected star has an accessible planned node or frame that
  still requires structural points.
- Includes: Dyson Sphere Program rockets fulfilling an edited Dyson Sphere plan.
- Excludes: launching free-orbit solar sails; producing the rocket in an
  assembler; drawing a new node.
- Parameters: star, layer, plan element, remaining points, silo power, rocket
  supply and target assignment.
- Evidence: [Dyson Sphere Program decomposition](../games/a-f/dyson-sphere-program.md).
- Novelty: not assessed.

## CON-222 — Ray-receiver mode requires continuous access and its unlock

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a Ray Receiver produces only while it has line-of-sight or an
  allowed lens-assisted continuous-receiving state to available swarm or sphere
  output; Critical Photon mode additionally requires its technology unlock.
- Includes: Dyson Sphere Program receiver power and photon-production gates.
- Excludes: connected power-grid satisfaction after generation; solar-sail
  launch visibility; antimatter conversion from stored photons.
- Parameters: receiver pose, line-of-sight, lens, atmosphere, continuous
  receiving, available output, mode and technology.
- Evidence: [Dyson Sphere Program decomposition](../games/a-f/dyson-sphere-program.md).
- Novelty: not assessed.

## CON-223 — Agricultural production requires island fertility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a farm can grow a crop only on an island whose declared fertility
  includes that crop, unless a separately scoped modifier changes the rule.
- Includes: Anno 1800 Old and New World crop fertilities.
- Excludes: mines requiring a spatial mineral deposit; insufficient workforce;
  an input good delivered from another island.
- Parameters: island, crop, fertility set, farm, field and modifier.
- Evidence: [Anno 1800 decomposition](../games/a-f/anno-1800.md).
- Novelty: not assessed.

## CON-224 — Residence upgrade requires needs, occupancy and materials

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a residence may advance to the next population tier only when
  its required basic needs are fulfilled, its occupancy threshold is met and
  the declared construction materials can be paid.
- Includes: Anno 1800 Farmer-to-Worker through Engineer-to-Investor upgrades.
- Excludes: residents moving into the current tier; population milestone
  unlocks; upgrading a production building.
- Parameters: source tier, basic needs, occupancy, destination tier, materials
  and upgrade availability.
- Evidence: [Anno 1800 decomposition](../games/a-f/anno-1800.md).
- Novelty: not assessed.

## CON-225 — Strategic investment requires available influence

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an influence-bearing island claim, ship, defence, propaganda item
  or other strategic asset cannot be committed when its category cost exceeds
  currently unallocated influence.
- Includes: Anno 1800 expansion, military fleet and newspaper influence gates.
- Excludes: treasury or construction-material costs; workforce shortage;
  reputation with an AI competitor.
- Parameters: asset, category, influence cost, available pool, refund and
  temporary commitment.
- Evidence: [Anno 1800 decomposition](../games/a-f/anno-1800.md).
- Novelty: not assessed.

## CON-226 — Trade-route orders require compatible cargo capacity and stock

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a scheduled port instruction transfers only its selected good,
  cannot exceed the assigned ship slot's capacity or island storage, and loading
  cannot reduce stock below an enabled minimum reserve.
- Includes: Anno 1800 slot-specific load and unload orders.
- Excludes: local cart flow; manual transfer without a schedule; influence cost.
- Parameters: good, slot, capacity, requested quantity, island stock, storage
  space, minimum stock and partial transfer.
- Evidence: [Anno 1800 decomposition](../games/a-f/anno-1800.md).
- Novelty: not assessed.

## CON-227 — Expedition departure and continuation require finite ship support

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an expedition must use an eligible assigned ship whose finite
  cargo slots hold the supplies or specialists available to meet events, and
  reaching zero morale forces the voyage to fail or return.
- Includes: Anno 1800's New World discovery expedition.
- Excludes: trade-route cargo orders; direct naval combat; an unlimited skill pool.
- Parameters: ship eligibility, slots, rations, skill, morale, event loss and return.
- Evidence: [Anno 1800 decomposition](../games/a-f/anno-1800.md).
- Novelty: not assessed.

## CON-228 — World’s Fair phases require population, inputs and utilities

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the World’s Fair construction and exhibition progression cannot
  advance until the relevant Investor threshold, phase materials, workforce,
  electricity or timed exhibition supplies are present.
- Includes: Anno 1800's five-stage monument construction and exhibition preparation.
- Excludes: ordinary residence upgrade; a cosmetic festival; DLC monuments.
- Parameters: investors, phase, materials, workforce, electricity, preparation
  window, supplied good and reward threshold.
- Evidence: [Anno 1800 decomposition](../games/a-f/anno-1800.md).
- Novelty: not assessed.

## CON-229 — Water infrastructure obeys terrain and fluid geometry

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a barrier, outlet or extractor operates only where terrain
  support, orientation, depth, intake and opening geometry are compatible.
- Includes: Timberborn dams, levees, floodgates, pumps and valves.
- Excludes: ordinary dry-land footprints; pipe throughput alone.
- Parameters: elevation, support, depth, opening, pressure and direction.
- Evidence: [Timberborn decomposition](../games/s-z/timberborn.md).
- Novelty: not assessed.

## CON-230 — Plant viability requires compatible local water state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a plant grows only on compatible soil or water while irrigation
  or depth is in range and contamination stays below its survival limit.
- Includes: Timberborn terrestrial and aquatic crops and trees.
- Excludes: fixed island fertility; cosmetic vegetation.
- Parameters: plant, soil, irrigation, depth, contamination and viability.
- Evidence: [Timberborn decomposition](../games/s-z/timberborn.md).
- Novelty: not assessed.

## CON-231 — Folktail reproduction is bounded by available housing

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: natural population growth proceeds only while eligible adults
  and unused lodge capacity exist, with maturation and death resolved over time.
- Includes: controlling Timberborn Folktails by building or pausing lodges.
- Excludes: instant residents; Iron Teeth breeding pods; abstract occupancy.
- Parameters: adults, children, beds, free capacity and life-cycle delay.
- Evidence: [Timberborn decomposition](../games/s-z/timberborn.md).
- Novelty: not assessed.

## CON-232 — Powered operation requires connected supply and capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a mechanical consumer operates only while an enabled shaft path
  connects enough current generation or stored discharge for its demand.
- Includes: Timberborn powered workplaces, clutches and Gravity Batteries.
- Excludes: road-range electricity; isolated burner fuel.
- Parameters: connection, clutch, generation, discharge, demand and satisfaction.
- Evidence: [Timberborn decomposition](../games/s-z/timberborn.md).
- Novelty: not assessed.

## CON-233 — Automation requires a compatible signal path and predicate

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a target follows automation only when source and target are
  compatible, the signal graph connects them and configured logic is valid.
- Includes: Timberborn sensors and logic controlling water infrastructure.
- Excludes: manual toggles; decorative links; recipe input gates.
- Parameters: source, target, connection, threshold, logic and fallback.
- Evidence: [Timberborn decomposition](../games/s-z/timberborn.md).
- Novelty: not assessed.

## CON-234 — Construction unlock requires its Science Point price

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a locked construction cannot be planned until prerequisites hold
  and the settlement pays its declared Science Point price once.
- Includes: Timberborn catalogue and Earth Recultivator unlocks.
- Excludes: build materials after unlock; population milestones; queued research.
- Parameters: construction, prerequisite, price, balance and unlocked state.
- Evidence: [Timberborn decomposition](../games/s-z/timberborn.md).
- Novelty: not assessed.

## CON-235 — Earth Recultivator requires exact build and launch supplies

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the Folktails wonder requires 20,000 science, then 2,000 gears,
  2,000 treated planks and 1,500 metal blocks, then 500 Extract and 500 Paper.
- Includes: Timberborn Earth Recultivator first activation.
- Excludes: ordinary buildings; Iron Teeth's wonder; later launches.
- Parameters: science, build goods, launch goods, progress and eligibility.
- Evidence: [Timberborn decomposition](../games/s-z/timberborn.md).
- Novelty: not assessed.

## CON-236 — Real construction requires phase-specific deliveries and work

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a planned structure or network completes only after each active
  phase receives its compatible materials, mechanisms and required workdays.
- Includes: Workers & Resources groundworks and construction phases.
- Excludes: instant ruble/dollar construction or agent-carried single material.
- Parameters: phase, materials, mechanism, workers, workdays and access.
- Evidence: [Workers & Resources: Soviet Republic decomposition](../games/s-z/workers-resources-soviet-republic.md).
- Novelty: not assessed.

## CON-237 — Vehicle service requires compatible network and facilities

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a vehicle can serve a route only when its mode, connected path,
  station, cargo capability, fuel and destination are compatible.
- Includes: Workers & Resources road, rail, ship and aircraft transport.
- Excludes: citizen walking or abstract teleporting trade.
- Parameters: mode, path, station, cargo, fuel, depot and reachability.
- Evidence: [Workers & Resources: Soviet Republic decomposition](../games/s-z/workers-resources-soviet-republic.md).
- Novelty: not assessed.

## CON-238 — Citizen activity requires reachable eligibility within time limits

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a citizen fulfils work or a need only through a reachable eligible
  destination, compatible education or passenger type and declared wait and
  in-vehicle time limits.
- Includes: the one-hour wait and four-hour single-vehicle limits.
- Excludes: cosmetic commuters or fixed job assignment without travel.
- Parameters: purpose, education, capacity, walking reach, wait and ride time.
- Evidence: [Workers & Resources: Soviet Republic decomposition](../games/s-z/workers-resources-soviet-republic.md).
- Novelty: not assessed.

## CON-239 — Office dispatch requires configured remit and suitable fleet

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an office may dispatch only for assigned sources, destinations or
  sites and only with an available vehicle compatible with the task and cargo.
- Includes: construction and distribution offices.
- Excludes: vehicle lines whose stops are explicitly ordered.
- Parameters: remit, threshold, priority, vehicle, cargo and range.
- Evidence: [Workers & Resources: Soviet Republic decomposition](../games/s-z/workers-resources-soviet-republic.md).
- Novelty: not assessed.

## CON-240 — Utility service requires connected capacity and operating state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a building receives a utility only through compatible connections
  with enough generated or imported capacity and acceptable pressure,
  temperature or voltage state.
- Includes: power, heating, water and sewage in Workers & Resources.
- Excludes: isolated machine fuel or decorative coverage.
- Parameters: connection, capacity, loss, pressure, temperature and outage.
- Evidence: [Workers & Resources: Soviet Republic decomposition](../games/s-z/workers-resources-soviet-republic.md).
- Novelty: not assessed.

## CON-241 — Border trade requires compatible gateway and currency state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an import or export settles only at a compatible border gateway
  for its transport or utility and against the matching ruble or dollar balance.
- Includes: customs houses and foreign power connections.
- Excludes: domestic warehouse transfers.
- Parameters: bloc, gateway, mode, resource, currency, price and throughput.
- Evidence: [Workers & Resources: Soviet Republic decomposition](../games/s-z/workers-resources-soviet-republic.md).
- Novelty: not assessed.

## CON-242 — Research requires prerequisites, faculty and staffed workdays

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a project advances only after its prerequisite projects and while
  the correct university has eligible staff producing its required workdays.
- Includes: Workers & Resources nuclear research chain.
- Excludes: a population milestone or instant point purchase.
- Parameters: prerequisites, faculty, staff, workdays and unlock.
- Evidence: [Workers & Resources: Soviet Republic decomposition](../games/s-z/workers-resources-soviet-republic.md).
- Novelty: not assessed.

## CON-243 — Nuclear generation requires staff, fuel, cooling and waste capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a reactor generates only with qualified workers, nuclear fuel,
  operating cooling and free waste handling; failures stop output or create
  radiation risk.
- Includes: Workers & Resources single-reactor nuclear power plant.
- Excludes: ordinary recipe flow or coal generation.
- Parameters: workers, engineers, fuel, cooling, water, power, waste and radiation.
- Evidence: [Workers & Resources: Soviet Republic decomposition](../games/s-z/workers-resources-soviet-republic.md).
- Novelty: not assessed.

## CON-244 — Second campaign completion requires the first and all active branches

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the Soviet Revolution campaign is available after the introductory campaign,
  and its completion requires satisfying every mandatory objective branch.
- Includes: sequential completion of the two released base campaigns.
- Excludes: sandbox survival or optional post-campaign optimisation.
- Parameters: predecessor, branch, objective state and completion flag.
- Evidence: [Workers & Resources: Soviet Republic decomposition](../games/s-z/workers-resources-soviet-republic.md).
- Novelty: not assessed.

## CON-245 — Mine work requires tower coverage and reachable terrain volume

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: excavation or controlled dumping may resolve only inside its
  mine tower's operation area where the designated height and terrain face are
  reachable by the assigned compatible vehicles.
- Includes: Captain of Industry mining and dumping designations, tower areas,
  slopes and vehicle access.
- Excludes: placing a fixed extractor over a deposit; unrestricted cosmetic
  terraforming; storage that does not alter terrain.
- Parameters: tower, rectangular area, designation type, target height,
  material filter, slope, vehicle size and route.
- Evidence: [Captain of Industry decomposition](../games/a-f/captain-of-industry.md).
- Novelty: not assessed.

## CON-246 — Island vehicle job requires compatible load, route and service state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an island vehicle may accept and complete a logistics job only
  when its class can carry the product, both endpoints and route are reachable,
  capacity is reserved and fuel and maintenance permit operation.
- Includes: Captain of Industry pickups, trucks, haul trucks and assigned mine
  vehicles serving machines, storages, construction or dumping.
- Excludes: conveyor or pipe capacity; cargo ships on world routes; a road
  vehicle line with authored stops.
- Parameters: vehicle class, product state, capacity, source, destination,
  terrain clearance, reservation, fuel and maintenance.
- Evidence: [Captain of Industry decomposition](../games/a-f/captain-of-industry.md).
- Novelty: not assessed.

## CON-247 — Settlement survival requires housing and essential supply

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: population can remain and grow only within housing capacity and
  with essential food and waste service, while health determines whether the
  settlement grows or loses people.
- Includes: Captain of Industry housing, food demand, waste collection, health
  and pollution-driven mortality.
- Excludes: finite job slots alone; optional goods that only improve Unity;
  manually controlled individual survival needs.
- Parameters: population, housing capacity, food, waste, health, growth,
  mortality and beacon arrivals.
- Evidence: [Captain of Industry decomposition](../games/a-f/captain-of-industry.md).
- Novelty: not assessed.

## CON-248 — Unity-funded operation requires sufficient recurring balance

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a research lab, world resource, edict, boost or contract remains
  active only while settlement-generated Unity covers its one-time and
  recurring charge.
- Includes: Captain of Industry research, outposts, quick trades, contracts,
  machine boosts and instant recovery.
- Excludes: material recipe inputs; electricity capacity; a foreign currency
  account settled at a border.
- Parameters: Unity income, establishment charge, monthly charge, action cost,
  priority, suspension and recovery.
- Evidence: [Captain of Industry decomposition](../games/a-f/captain-of-industry.md).
- Novelty: not assessed.

## CON-249 — World-node operation requires ship range, strength and support

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a world-map destination can be reached or exploited only when
  the ship can pay the route fuel, defeat any blocking enemy and supply the
  repair, manpower and Unity requirements of the revealed node.
- Includes: Captain of Industry exploration, ship battles and resource locations.
- Excludes: home-island pathfinding; village reputation for contracts; rocket launch.
- Parameters: path, fuel, radar, ship strength, enemy, damage, repair materials,
  workers, Unity and cargo capacity.
- Evidence: [Captain of Industry decomposition](../games/a-f/captain-of-industry.md).
- Novelty: not assessed.

## CON-250 — Island contract requires reputation, depot, ship and Unity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a recurring island trade can begin and cycle only after its
  village reputation gate is met and a compatible cargo module, dedicated ship,
  offered export and Unity costs are available.
- Includes: Captain of Industry product contracts through Cargo Depots.
- Excludes: immediate Trading Dock exchanges; outpost pickups; domestic storage transfers.
- Parameters: village, reputation, offer, module type, ship, export stock,
  import room, establishment Unity and recurring Unity.
- Evidence: [Captain of Industry decomposition](../games/a-f/captain-of-industry.md).
- Novelty: not assessed.

## CON-251 — Industrial research requires lab tier and supplied research equipment

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a queued technology advances only after its prerequisites and
  while a sufficiently advanced staffed lab receives its required equipment,
  power, computing and Unity.
- Includes: Captain of Industry Research Labs Basic through IV and their
  progressively supplied research points.
- Excludes: staffed university workdays; automatic milestone unlocks; infinite
  post-endpoint space research.
- Parameters: technology, prerequisite, lab tier, equipment recipe, workers,
  electricity, computing, Unity and research points.
- Evidence: [Captain of Industry decomposition](../games/a-f/captain-of-industry.md).
- Novelty: not assessed.

## CON-252 — Rocket launch requires level transfer path, propellant and water

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a constructed rocket can launch only if its assembly depot and
  free launch pad share a traversable level route and the pad receives the
  rocket's compatible propellant and launch-water quantities.
- Includes: Captain of Industry Rocket Assembly Depot, specialised transporter
  and Rocket Launch Pad.
- Excludes: merely researching rocketry; repeated space-station supplies;
  launching a rocket assembled wholly inside its silo.
- Parameters: depot elevation, path roughness, pad state, rocket tier, fuel
  type, oxidiser, water, payload and launch command.
- Evidence: [Captain of Industry decomposition](../games/a-f/captain-of-industry.md).
- Novelty: not assessed.

## CON-253 — Drone errand requires commander coverage and reachable resources

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a drone may claim construction, hauling or maintenance work only
  while both its interaction site and required resource lie within a compatible
  commander's service area and a traversable route exists.
- Includes: Surviving Mars: Relaunched rockets, RC Commanders and Drone Hubs
  controlling drones inside adjustable ranges.
- Excludes: a staffed human workplace; globally matched truck delivery;
  direct step-by-step drone control.
- Parameters: commander, service area, drone assignment, task, resource,
  interaction site, route, power and charging state.
- Evidence: [Surviving Mars: Relaunched decomposition](../games/s-z/surviving-mars.md).
- Novelty: not assessed.

## CON-254 — Occupied dome requires sealed life support and food

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: colonists can safely occupy a dome only while housing and food
  are available and connected power, water and oxygen supply or stored reserve
  cover its current demand.
- Includes: Surviving Mars: Relaunched occupied surface domes and their life
  support dependencies.
- Excludes: optional comfort services; an unoccupied dome under construction;
  one abstract settlement-health total.
- Parameters: dome, population, housing, food, power, water, oxygen, storage,
  leak, outage duration, health and death.
- Evidence: [Surviving Mars: Relaunched decomposition](../games/s-z/surviving-mars.md).
- Novelty: not assessed.

## CON-255 — Colonist work requires compatible access, shift and capability

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a staffed building receives productive labour only from an
  eligible working-age colonist who can reach it during an open shift, with
  specialization, traits, health and morale modifying performance.
- Includes: Surviving Mars: Relaunched dome workplaces, outside extractors,
  passages, shuttles and specialist bonuses or penalties.
- Excludes: drone errands; one abstract workforce pool; autonomous unstaffed
  production.
- Parameters: colonist, age, specialization, trait, health, morale, dome,
  route, shift, job slot and performance.
- Evidence: [Surviving Mars: Relaunched decomposition](../games/s-z/surviving-mars.md).
- Novelty: not assessed.

## CON-256 — Mars rocket operation requires vehicle, manifest, fuel and site

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a rocket flight or landing resolves only when an eligible rocket
  can carry the selected manifest, the origin supplies required fuel, the
  destination is currently available and a compatible landing site is reserved.
- Includes: Surviving Mars: Relaunched patch 1.0.7 Earth, Mars, asteroid-capable
  and planetary-project universal rocket operations.
- Excludes: local shuttle flights; a rocket assembled for one terminal launch;
  direct spacecraft piloting.
- Parameters: rocket class, capacity, manifest, fuel, destination, project
  requirements, landing pad, obstruction, automation and return eligibility.
- Evidence: [Surviving Mars: Relaunched decomposition](../games/s-z/surviving-mars.md).
- Novelty: not assessed.

## CON-257 — Mars research requires reveal, prerequisites and point cost

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a technology can enter and advance through the queue only after
  it is revealed and its positional or explicit prerequisites permit access;
  completion requires its full research-point cost.
- Includes: Surviving Mars: Relaunched shuffled fields, anomaly reveals,
  breakthroughs and five-slot queue.
- Excludes: a construction material delivery; an unrevealed technology guessed
  by the player; instant catalogue purchase.
- Parameters: field, shuffled position, reveal source, prerequisite, queue
  capacity, cost, progress and unlock.
- Evidence: [Surviving Mars: Relaunched decomposition](../games/s-z/surviving-mars.md).
- Novelty: not assessed.

## CON-258 — Martian law requires preparation, eligibility and voting support

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a law option can be enacted only after its chamber, preparation
  and state prerequisites are satisfied and the called vote obtains the
  required current faction or seat support.
- Includes: Surviving Mars: Relaunched Council and Assembly laws, negotiated
  promises, locked options and repealable multi-choice laws.
- Excludes: Frostpunk's unilateral permanent signing cooldown; research;
  temporary narrative choices.
- Parameters: chamber, preparation, prerequisite, option, faction support,
  seat allocation, promise, vote threshold, upkeep and repeal rule.
- Evidence: [Surviving Mars: Relaunched decomposition](../games/s-z/surviving-mars.md).
- Novelty: not assessed.

## CON-259 — Martian Assembly transition requires a staffed dome spire

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the Earth Council gives way to Martian governance only after the
  unlocked Assembly spire is built in a compatible dome and the new government,
  representation and opposition rules are selected.
- Includes: Surviving Mars: Relaunched Martian Assembly formation.
- Excludes: early Council sessions; one ordinary service building; independence
  payment after the Assembly exists.
- Parameters: technology, dome size, spire slot, materials, staff, government,
  seat rule, Assembly authority and opposition policy.
- Evidence: [Surviving Mars: Relaunched decomposition](../games/s-z/surviving-mars.md).
- Novelty: not assessed.

## CON-260 — Independence requires colony, mission, law and payment gates

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: sponsor control ends only after the colony meets its disclosed
  stability and population conditions, completes required sponsor and people's
  goals, enacts the declaration law and pays the remaining independence price.
- Includes: Surviving Mars: Relaunched patch 1.0.7 purchased-independence route.
- Excludes: declaration alone; optional post-independence goals; military
  victory or full terraforming.
- Parameters: stability, population, comfort, enacted laws, sponsor goals,
  people's goals, declaration, contribution, price and payment.
- Evidence: [Surviving Mars: Relaunched decomposition](../games/s-z/surviving-mars.md).
- Novelty: not assessed.

## CON-261 — Round purchase requires time, location and currency

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a match item can be purchased only while its buy window remains,
  the player is in the permitted spawn area and the current balance covers its price.
- Includes: Counter-Strike 2 Competitive buy-time purchases.
- Excludes: picking up a dropped weapon; a persistent metagame store.
- Parameters: buy time, zone, price, balance, role and refund eligibility.
- Evidence: [Counter-Strike 2 decomposition](../games/a-f/counter-strike-2.md).
- Novelty: not assessed.

## CON-262 — Round inventory obeys weapon, grenade and ammunition capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a living player may carry only the permitted weapon-slot classes,
  grenade counts and finite magazine/reserve ammunition for the current life.
- Includes: Counter-Strike 2 primary/secondary slots, grenade limits and finite
  ammunition; Helldivers 2 primary, secondary and support weapons, carried
  grenade limit and finite magazine/reserve ammunition; Rainbow Six Siege
  operator weapon, secondary-gadget and finite ammunition/charge capacity.
- Excludes: unlimited abstract score resources; a crafting-grid stack limit.
- Parameters: slots, item class, grenade type/count, magazine and reserve.
- Evidence: [Counter-Strike 2 decomposition](../games/a-f/counter-strike-2.md) and
  [Helldivers 2 decomposition](../games/g-l/helldivers-2.md) and
  [Rainbow Six Siege decomposition](../games/s-z/tom-clancys-rainbow-six-siege.md), and
  [War Thunder decomposition](../games/s-z/war-thunder.md), and
  [Team Fortress 2 decomposition](../games/s-z/team-fortress-2.md).
- Additional support: [Left 4 Dead 2 decomposition](../games/g-l/left-4-dead-2.md),
  for typed weapon/support slots and finite magazine/reserve ammunition.
- Additional support: [Destiny 2 decomposition](../games/a-f/destiny-2.md),
  for three typed weapon slots and finite magazine/reserve ammunition.
- Additional support: [Halo 3 decomposition](../games/g-l/halo-3.md),
  for the two-weapon loadout, typed grenade caps and finite ammunition.
- Novelty: not assessed.

## CON-263 — Elimination suspends control until the next round

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a defeated participant cannot move, attack or operate the
  objective for the remainder of the current round and returns only at the
  following round boundary.
- Includes: Counter-Strike 2 Competitive one-life round participation and
  Rainbow Six Siege final elimination after any eligible injury/revival window.
- Excludes: the temporary incapacitation before final elimination; permanent run death;
  immediate deathmatch respawn.
- Parameters: defeat state, spectator channel, round boundary and re-entry.
- Evidence: [Counter-Strike 2 decomposition](../games/a-f/counter-strike-2.md)
  and [Rainbow Six Siege decomposition](../games/s-z/tom-clancys-rainbow-six-siege.md).
- Novelty: not assessed.

## CON-264 — Planted round-device interaction requires role, site and uninterrupted time

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: planting requires an eligible living attacker with the round
  device inside a valid site, while neutralisation requires an eligible living
  defender at the planted device; interruption prevents channel completion.
- Includes: Counter-Strike 2 C4 plant and kit-sensitive defuse gates; Rainbow
  Six Siege defuser plant and disable gates.
- Excludes: damaging the bomb; instant capture-zone occupancy.
- Parameters: role, device holder, site, range, duration, kit and interruption.
- Evidence: [Counter-Strike 2 decomposition](../games/a-f/counter-strike-2.md)
  and [Rainbow Six Siege decomposition](../games/s-z/tom-clancys-rainbow-six-siege.md).
- Novelty: not assessed.

## CON-265 — Planted round-device objective uses an asymmetric two-stage deadline

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: expiry of the unplanted round clock awards the defenders, but a
  completed plant replaces that deadline with a separate live device timer that
  can be beaten only by a completed neutralisation.
- Includes: Counter-Strike 2 Competitive round/C4 timers and Rainbow Six Siege
  action-phase/defuser timers.
- Excludes: one symmetric attempt timer; overtime match scheduling.
- Parameters: round time, plant completion, device timer, neutralisation duration and winner.
- Evidence: [Counter-Strike 2 decomposition](../games/a-f/counter-strike-2.md)
  and [Rainbow Six Siege decomposition](../games/s-z/tom-clancys-rainbow-six-siege.md).
- Novelty: not assessed.

## CON-266 — Fixed team role bounds objective authority and friendly interaction

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each participant belongs to one current team role that determines
  spawn, equipment access and objective authority while ordinary collision and
  friendly-fire rules still apply among teammates.
- Includes: Counter-Strike 2 Terrorist/Counter-Terrorist roles and Rainbow Six
  Siege attacker/defender roles with configured friendly fire.
- Excludes: hidden traitor roles; individually changing allegiance mid-round.
- Parameters: team, side, spawn, equipment, objective rights and friendly fire.
- Evidence: [Counter-Strike 2 decomposition](../games/a-f/counter-strike-2.md)
  and [Rainbow Six Siege decomposition](../games/s-z/tom-clancys-rainbow-six-siege.md).
- Novelty: not assessed.

## CON-267 — Bomb-match score has a bounded regulation and overtime policy

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the match declares finite regulation halves, a role-swap boundary,
  an early clinch threshold and an explicit draw or bounded-overtime policy.
- Includes: Counter-Strike 2 Competitive MR12 regulation and Rainbow Six Siege
  Pro League twelve-round regulation with finite three-round overtime.
- Excludes: tournament series formats; one isolated round; unbounded scheduling.
- Parameters: half length, maximum rounds, clinch score, role swap, draw,
  overtime rounds and score difference.
- Evidence: [Counter-Strike 2 decomposition](../games/a-f/counter-strike-2.md)
  and [Rainbow Six Siege decomposition](../games/s-z/tom-clancys-rainbow-six-siege.md).
- Novelty: not assessed.

## CON-268 — Each fixed team slot commits one match hero

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a fixed-size team assigns exactly one available match character
  to each player slot, subject to the current roster conflict rule.
- Includes: Dota 2 five-player All Pick commitment; Apex Legends three-player
  non-duplicate Legend commitment; Rainbow Six Siege five-player non-duplicate
  operator commitment subject to current bans.
- Excludes: swapping controlled heroes during live play; cosmetic loadouts.
- Parameters: team size, slot, hero pool, phase and duplicate/conflict rule.
- Evidence: [Dota 2 decomposition](../games/a-f/dota-2.md),
  [Apex Legends decomposition](../games/a-f/apex-legends.md) and
  [Rainbow Six Siege decomposition](../games/s-z/tom-clancys-rainbow-six-siege.md).
- Novelty: not assessed.

## CON-269 — Ability use requires legal target, range, resource and readiness

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a combatant or item ability resolves only when its cast form, target,
  range, mana or charges, cooldown and disabling-state gates are satisfied.
- Includes: Dota 2 targeted, point, vector, channelled, toggle and no-target
  casts; Cyberpunk 2077 quickhacks and active cyberware gated by target, RAM,
  charge or cooldown; Marvel Rivals hero abilities gated by current target,
  reach, charge, cooldown, control and ultimate-energy state; Battlefield 6
  class gadgets gated by target, range, charge, cooldown and combat state;
  Hollow Knight: Silksong Tools, Silk Skills and Bind gated by equipped state,
  reach, Silk, charge and readiness; Helldivers 2 stratagems gated by selected
  loadout, valid target, charges, cooldown, signal state and destroyer support;
  Rainbow Six Siege gadgets gated by operator loadout, target/surface, charges
  and current disabling state.
- Excludes: passive effects; ordinary basic attacks.
- Parameters: cast form, target class, range, mana, charge, cooldown and disable.
- Evidence: [Dota 2 decomposition](../games/a-f/dota-2.md) and
  [Cyberpunk 2077 decomposition](../games/a-f/cyberpunk-2077.md), and
  [Marvel Rivals decomposition](../games/m-r/marvel-rivals.md), and
  [Battlefield 6 decomposition](../games/a-f/battlefield-6.md), and
  [Hollow Knight: Silksong decomposition](../games/g-l/hollow-knight-silksong.md), and
  [Helldivers 2 decomposition](../games/g-l/helldivers-2.md),
  [Pokémon Legends: Z-A decomposition](../games/m-r/pokemon-legends-z-a.md) and
  [Rainbow Six Siege decomposition](../games/s-z/tom-clancys-rainbow-six-siege.md), and
  [Team Fortress 2 decomposition](../games/s-z/team-fortress-2.md).
- Additional support: [Destiny 2 decomposition](../games/a-f/destiny-2.md),
  for Titan grenade, melee, barricade and Super readiness gates.
- Additional support: [Warcraft III: Reign of Chaos decomposition](../games/s-z/warcraft-iii-reign-of-chaos.md),
  for Chain Lightning requiring a learned rank, legal target, sufficient mana
  and current readiness.
- Novelty: not assessed.

## CON-270 — Character build is bounded by level and branch gates

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: character build points can enter only ability ranks or bounded
  talent and attribute choices currently unlocked by that character's level
  and prerequisite state.
- Includes: Dota 2 skill ranks and talent tiers; Clair Obscur: Expedition 33
  attribute allocation and connected skill trees; Cyberpunk 2077 attribute
  thresholds and prerequisite-linked perk ranks.
- Excludes: item purchases; pre-match facet choice; account-wide unlocks.
- Parameters: persistence, level, available point, rank cap, prerequisite,
  talent tier and branch.
- Evidence: [Dota 2 decomposition](../games/a-f/dota-2.md) and
  [Clair Obscur: Expedition 33 decomposition](../games/a-f/clair-obscur-expedition-33.md), and
  [Cyberpunk 2077 decomposition](../games/a-f/cyberpunk-2077.md).
- Additional support: [Warcraft III: Reign of Chaos decomposition](../games/s-z/warcraft-iii-reign-of-chaos.md),
  for the first hero point entering only a rank admitted by Thrall's current
  level and tutorial state.
- Novelty: not assessed.

## CON-271 — Item ownership obeys gold, shop and logistics capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: purchasing, carrying and delivering a match item requires its
  price, eligible shop access and compatible hero, backpack, stash or courier slot.
- Includes: Dota 2 base/secret shop, inventory, backpack, stash and courier.
- Excludes: cosmetic inventory; neutral-item roster details.
- Parameters: gold, shop, stock, item class, slots, stash and courier.
- Evidence: [Dota 2 decomposition](../games/a-f/dota-2.md).
- Novelty: not assessed.

## CON-272 — Death blocks combatant control until return or eligible buyback

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a dead combatant cannot move, attack or use live abilities until
  the current return timer and spawn gates are satisfied, unless its rules
  expose an eligible paid early return.
- Includes: Dota 2 death, level-sensitive respawn and buyback cooldown; Marvel
  Rivals knockout and ordinary timed spawn-room return without buyback;
  Battlefield 6 Conquest death and delayed legal redeployment; Helldivers 2
  death until a teammate's legal Reinforce or depleted-stock recharge return.
- Excludes: one-life match removal; allied units that remain controllable.
- Parameters: death, level, timer, spawn gate, gold, buyback cost, cooldown and
  return point.
- Evidence: [Dota 2 decomposition](../games/a-f/dota-2.md) and
  [Marvel Rivals decomposition](../games/m-r/marvel-rivals.md), and
  [Battlefield 6 decomposition](../games/a-f/battlefield-6.md), and
  [Helldivers 2 decomposition](../games/g-l/helldivers-2.md), and
  [Team Fortress 2 decomposition](../games/s-z/team-fortress-2.md).
- Novelty: not assessed.

## CON-273 — Fog and detection gate actionable hostile state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: current hostile position and ordinary direct targeting require
  allied vision, while invisible entities additionally require eligible detection.
- Includes: Dota 2 fog of war, elevation/trees, invisibility and true sight.
- Excludes: remembered last position; globally revealed objective state.
- Parameters: vision source, occlusion, elevation, invisibility and detection.
- Evidence: [Dota 2 decomposition](../games/a-f/dota-2.md) and
  [Age of Empires II: Definitive Edition decomposition](../games/a-f/age-of-empires-ii-definitive-edition.md).
- Rejected carrier: [Command & Conquer Remastered Collection decomposition](../games/a-f/command-and-conquer-remastered-collection.md);
  its cumulative shroud discovery does not establish this current-sight boundary.
  See [the pinned source audit](../../research/normalisation/P2_CNC_VISIBILITY_SOURCE_AUDIT_001.json).
- Additional support: [StarCraft II decomposition](../games/s-z/starcraft-ii.md),
  for hostile units and the mission structure becoming directly targetable only
  while controlled-unit sight exposes them.
- Additional support: [Warcraft III: Reign of Chaos decomposition](../games/s-z/warcraft-iii-reign-of-chaos.md),
  for ordinary hostile targets becoming directly actionable only under current
  Thrall-or-Grunt sight.
- Novelty: not assessed.

## CON-274 — Base buildings obey ordered protection and backdoor rules

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: inner structures become legally vulnerable only after their
  current predecessor/protection gates, while unsupported attacks may trigger
  backdoor resistance and recovery.
- Includes: Dota 2 tower, barracks and high-ground protection order.
- Excludes: ordinary hero armour; invulnerability from a hero spell.
- Parameters: tier, predecessor, lane pressure, backdoor state and recovery.
- Evidence: [Dota 2 decomposition](../games/a-f/dota-2.md).
- Novelty: not assessed.

## CON-275 — Terminal loss requires a legally exposed Ancient

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the match-ending structure cannot take terminal legal damage
  until its required base protection is removed; hero or barracks loss alone
  never substitutes for Ancient destruction.
- Includes: Dota 2 standard-map Ancient victory gate.
- Excludes: surrender votes; kill-score thresholds; tournament adjudication.
- Parameters: protection structures, Ancient health, legal damage and winner.
- Evidence: [Dota 2 decomposition](../games/a-f/dota-2.md).
- Novelty: not assessed.

## CON-276 — Capture requires an eligible target and available device

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an ordinary capture attempt can resolve only when a carried
  compatible device is legally committed against a capturable wild creature,
  with target health, status and device strength determining rather than
  guaranteeing its chance.
- Includes: Palworld wild-Pal capture with Pal Spheres; Pokémon Legends: Z-A
  wild capture with the selected compatible Poké Ball.
  It also includes Pokémon Red Version's item-menu Ball use against wild
  Pokémon and its rejection against Trainer-owned Pokémon.
- Excludes: trainer-owned or otherwise uncapturable creatures; scripted guaranteed quest capture;
  storage transfers.
- Parameters: target class, health, status, device tier, capture power,
  inventory count and probability.
- Evidence: [Palworld decomposition](../games/m-r/palworld.md) and
  [Pokémon Legends: Z-A decomposition](../games/m-r/pokemon-legends-z-a.md).
- Additional support: [Pokémon Red Version decomposition](../games/m-r/pokemon-red-version.md).
- Novelty: not assessed.

## CON-277 — Companion rosters have distinct bounded capacities

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: captured companions occupy typed storage, active-party or
  ruleset-specific assignment slots, and a transfer or new capture must resolve
  to an available destination under that roster's capacity.
- Includes: Palworld Palbox storage, five-Pal party and base-Pal capacity;
  Pokémon Legends: Z-A Boxes and six-member party capacity.
  It also includes Pokémon Red Version's six-member party and current Box,
  including the full-party transfer and full-Box rejection branches.
- Excludes: carried item stacks; multiplayer Guild membership; cosmetic display slots.
- Parameters: roster, slot count, occupied slots, overflow rule, base level and transfer.
- Evidence: [Palworld decomposition](../games/m-r/palworld.md) and
  [Pokémon Legends: Z-A decomposition](../games/m-r/pokemon-legends-z-a.md).
- Additional support: [Pokémon Red Version decomposition](../games/m-r/pokemon-red-version.md).
- Novelty: not assessed.

## CON-278 — Technology purchase requires level, predecessor and points

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a technology node can be bought only after its player-level and
  predecessor gates are met and enough unspent technology points exist.
- Includes: Palworld ordinary and Ancient Technology unlocks.
- Excludes: recipes granted directly by a mission; base work suitability;
  account DLC ownership.
- Parameters: level, predecessor, point type, cost, known node and unlock.
- Evidence: [Palworld decomposition](../games/m-r/palworld.md).
- Novelty: not assessed.

## CON-279 — Base task requires matching suitability and reachable facility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a base companion may perform a task only when its work
  suitability includes the task type and it can reach the compatible supplied
  facility within the base.
- Includes: Palworld suitability-gated planting, mining, transport and Handiwork.
- Excludes: party combat skills; player hand crafting; priority among tasks
  after eligibility is established.
- Parameters: companion, suitability, task, facility, assignment, path, input and output.
- Evidence: [Palworld decomposition](../games/m-r/palworld.md).
- Novelty: not assessed.

## CON-280 — Base labour depends on food, rest and recoverable condition

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an assigned base companion remains productive only while food,
  rest, sanity and health permit work; starvation, exhaustion, injury or illness
  interrupts or reduces its task execution until supported.
- Includes: Palworld food boxes, beds, hot springs, medicine and Pal work state.
- Excludes: an abstract global workforce count; avatar temperature; cosmetic mood.
- Parameters: hunger, sanity, health, food access, bed, recovery facility,
  illness and treatment.
- Evidence: [Palworld decomposition](../games/m-r/palworld.md).
- Novelty: not assessed.

## CON-281 — Avatar survival depends on compatible protection and reserve state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the avatar's current health and activity remain viable only while
  the ruleset's relevant hunger or blood reserve, hydration, temperature or
  sunlight exposure, fatigue, stamina, carried load, protection and equipment
  state stay within recoverable limits for the current region and action.
- Includes: Palworld food, heat/cold protection, stamina, armour and equipment
  durability; The Long Dark's calories, hydration, Warmth, Fatigue, Stamina,
  carried load, clothing protection and Condition during its timed route; V
  Rising health, blood reserve, direct-sun exposure, shade and mist protection.
- Excludes: companion SAN; custom world-setting multipliers; one boss timer.
- Parameters: hunger or blood reserve, hydration, temperature or sunlight
  exposure, fatigue, protection, stamina, carried load, health, armour,
  durability, food or feeding source, rest and recovery.
- Evidence: [Palworld decomposition](../games/m-r/palworld.md) and
  [Don't Starve Together decomposition](../games/a-f/dont-starve-together.md).
- Additional support: [The Long Dark decomposition](../games/s-z/the-long-dark.md),
  where the same survival state governs long traversal and fixed-rope legality.
- Novelty: not assessed. The hydration, fatigue and load generalisation was
  accepted in
  [`TAXONOMY_CHANGE_053`](../../research/taxonomy-changes/TAXONOMY_CHANGE_053.md);
  blood reserve and sunlight protection were accepted in
  [`TAXONOMY_CHANGE_071`](../../research/taxonomy-changes/TAXONOMY_CHANGE_071.md).

## CON-282 — Main-story encounters require ordered authored gates

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each required main-story encounter starts and advances only after
  its authored prior-mission, discovery, switch, key-item, party, location or
  time-limit conditions are satisfied.
- Includes: Palworld tower access, Sunreach defence modules, Echoing Flute,
  Panthalus party gate and World Tree story sequence; Grand Theft Auto V
  protagonist, setup, location and prior-mission gates on the critical path;
  Cyberpunk 2077 main jobs and their ordered predecessor and choice gates.
- Excludes: optional hard-mode tower rematches; free-roaming Alpha Pals;
  post-story challenge raids.
- Parameters: mission, predecessor, boss, switches, key item, required actor,
  location, timer and completion flag.
- Evidence: [Palworld decomposition](../games/m-r/palworld.md) and
  [Grand Theft Auto V decomposition](../games/g-l/grand-theft-auto-v.md), and
  [Cyberpunk 2077 decomposition](../games/a-f/cyberpunk-2077.md), and
  [Monster Hunter Wilds decomposition](../games/m-r/monster-hunter-wilds.md).
- Additional support: [Resident Evil 2 (2019 remake) decomposition](../games/m-r/resident-evil-2-2019.md),
  for the ordered store, corridor, key, exit, crash, street and station chain.
- Additional support: [Resident Evil: Director's Cut decomposition](../games/m-r/resident-evil-directors-cut.md),
  for the ordered opening, Rebecca/Sword Key, compatible locks, passage crossing and retained typewriter-save chain.
- Additional support: [Halo 3 decomposition](../games/g-l/halo-3.md),
  for the ordered jungle, dam rescue, counterattack and extraction gates.
- Additional support: [Pokémon Red Version decomposition](../games/m-r/pokemon-red-version.md),
  for Oak's grass gate, starter, lab battle, parcel, Pokédex, Viridian route,
  forest and Pewter Gym progression flags.
- Additional support: [Super Metroid decomposition](../games/s-z/super-metroid.md),
  for the ordered Ceres escape, Zebes landing, Morphing Ball, first Missile
  Tank, red door, Bombs, Bomb Torizo and bomb-block exit chain.
- Novelty: not assessed.

## CON-283 — Aircraft route bounds reachable insertion region

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the participant's initial ground region must be reachable from
  the sampled aircraft line through the finite altitude, fall speed, steering
  and parachute glide available after the chosen exit time.
- Includes: PUBG Normal Match landing choice from the current transport plane.
- Excludes: selecting any map coordinate as a spawn; later vehicle travel;
  teammate Recall insertion.
- Parameters: flight line, exit point, altitude, velocity, canopy, glide range,
  collision and landing surface.
- Evidence: [PUBG: BATTLEGROUNDS decomposition](../games/m-r/pubg-battlegrounds.md).
- Novelty: not assessed.

## CON-284 — Backpack capacity and equipment slots bound carried load

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: world-loot transfer succeeds only while its bulk fits current
  carried capacity and its weapon, attachment, armour or backpack class fits an
  available compatible equipment slot.
- Includes: PUBG backpack levels, item capacity values, two primary-weapon
  slots, sidearm, melee, throwable and protection slots; Cyberpunk 2077 carry
  weight and weapon/equipment slot compatibility.
- Excludes: ammunition compatibility inside a weapon; unlimited abstract
  currency; one fixed-grid crafting inventory.
- Parameters: backpack tier, bulk, free capacity, slot class, equipment item,
  replacement and excess quantity.
- Evidence: [PUBG: BATTLEGROUNDS decomposition](../games/m-r/pubg-battlegrounds.md) and
  [Cyberpunk 2077 decomposition](../games/a-f/cyberpunk-2077.md).
- Novelty: not assessed.

## CON-285 — Weapon operation requires compatible live equipment state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: firing, reloading or attaching equipment is legal only when the
  current weapon, ammunition, magazine, attachment slot, fire mode and avatar
  action state satisfy that operation's compatibility rules.
- Includes: PUBG ammunition classes, loaded and reserve rounds, magazines,
  scopes, muzzle, grip and stock restrictions; Cyberpunk 2077 ammunition,
  magazine, weapon-slot and compatible-mod state.
- Excludes: backpack bulk itself; ballistic hit resolution after a legal shot;
  cosmetic weapon skins.
- Parameters: weapon class, ammunition, chamber, magazine, attachment slot,
  fire mode, posture, vehicle lean and action lock.
- Evidence: [PUBG: BATTLEGROUNDS decomposition](../games/m-r/pubg-battlegrounds.md) and
  [Cyberpunk 2077 decomposition](../games/a-f/cyberpunk-2077.md), and
  [Monster Hunter Wilds decomposition](../games/m-r/monster-hunter-wilds.md).
- Additional support: [Resident Evil 2 (2019 remake) decomposition](../games/m-r/resident-evil-2-2019.md),
  for firing that requires a readied weapon with loaded rounds and reloading that requires reserve.
- Additional support: [Resident Evil: Director's Cut decomposition](../games/m-r/resident-evil-directors-cut.md),
  for firing that requires an equipped loaded handgun and automatic empty reload that requires another compatible clip.
- Novelty: not assessed.

## CON-286 — Restorative item requires legal state and uninterrupted cast

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a carried restorative or repair item produces its effect only
  when the matching Health, armour or equipment meter permits use and the
  player completes its live cast without a cancelling movement, weapon or
  damage event.
- Includes: PUBG bandage, First Aid Kit, Med Kit and boost-item restrictions;
  NARAKA: BLADEPOINT Vitalia, Armor Powder and Weapon Repair Kit restrictions.
- Excludes: passive healing; instant armour protection; teammate revival.
- Parameters: item, target meter or equipment, current value, target cap, cast
  duration, allowed movement, cancellation event and environmental interaction.
- Evidence: [PUBG: BATTLEGROUNDS decomposition](../games/m-r/pubg-battlegrounds.md)
  and [NARAKA: BLADEPOINT decomposition](../games/m-r/naraka-bladepoint.md).
- Novelty: not assessed.

## CON-287 — Armour protects only covered regions while durable

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: equipped armour reduces incoming damage only for its declared
  body region and tier while positive durability remains; other regions or
  broken equipment receive no such reduction.
- Includes: PUBG helmets protecting head hits and vests protecting torso hits.
- Excludes: cover blocking the projectile before impact; health restoration;
  a permanent character defence statistic.
- Parameters: armour slot, tier, body region, reduction, penetration, durability
  loss and break state.
- Evidence: [PUBG: BATTLEGROUNDS decomposition](../games/m-r/pubg-battlegrounds.md).
- Novelty: not assessed.

## CON-288 — Vehicle operation requires viable seat, fuel and geometry

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: direct vehicle control requires an accessible compatible seat and
  remaining operating state; terrain, collision, tyres, speed and any exposed
  fuel reserve bound travel and can make an unsafe moving exit injurious.
- Includes: PUBG Erangel land vehicles, seats, fuel, damaged tyres and exit
  risk; Grand Theft Auto V Story Mode road, water and air vehicle operation;
  Cyberpunk 2077 road vehicles, whose operating state has no exposed fuel gate.
- Excludes: the uncontrolled transport aircraft; route-scheduled autonomous
  vehicles; movement on foot.
- Parameters: seat, entry reach, driver role, fuel, tyre, vehicle health,
  terrain, clearance, speed and exit threshold.
- Evidence: [PUBG: BATTLEGROUNDS decomposition](../games/m-r/pubg-battlegrounds.md)
  [Grand Theft Auto V decomposition](../games/g-l/grand-theft-auto-v.md), and
  [Cyberpunk 2077 decomposition](../games/a-f/cyberpunk-2077.md).
- Novelty: not assessed.

## CON-289 — Phased safe areas impose escalating live deadlines

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: each revealed safe circle becomes the next viable region on a
  forced schedule, and remaining outside its contracting Blue boundary incurs
  health loss that grows with uninterrupted exposure.
- Includes: PUBG Update 42.1 Normal Match Blue Zone pressure.
- Excludes: one static arena wall; Red Zone blast risk; a turn-count move limit.
- Parameters: phase, circle, warning, contraction, travel distance, exposure
  duration, damage curve, healing and terminal phase.
- Evidence: [PUBG: BATTLEGROUNDS decomposition](../games/m-r/pubg-battlegrounds.md).
- Novelty: not assessed.

## CON-290 — Solo lethal defeat is permanent for the match

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: once a Solo participant reaches lethal defeat, direct control and
  objective eligibility cannot return during that match through revival,
  Recall, respawn or another round.
- Includes: PUBG Normal Solo elimination.
- Excludes: Duo or Squad DBNO and Recall; Counter-Strike next-round return;
  Minecraft world respawn.
- Parameters: mode, lethal state, self-recovery exception, spectating and match boundary.
- Evidence: [PUBG: BATTLEGROUNDS decomposition](../games/m-r/pubg-battlegrounds.md).
- Novelty: not assessed.

## CON-291 — Terrain deformation requires supported surface and source

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: ground volume changes only on a map region and surface marked as
  destructible, when an eligible tool or explosion reaches it, and never beyond
  the system's maximum range or depth.
- Includes: PUBG Update 41.1 Erangel terrain affected by pickaxe, Frag Grenade,
  Mortar, Panzerfaust, C4 or vehicle explosion, with excluded areas.
- Excludes: building destruction; arbitrary digging on unsupported terrain;
  cosmetic impact marks.
- Parameters: map, surface, protected area, source, range, damage, volume and depth.
- Evidence: [PUBG: BATTLEGROUNDS decomposition](../games/m-r/pubg-battlegrounds.md).
- Novelty: not assessed.

## CON-292 — Building deployment requires a legal clear footprint

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a fixed building or mobile-to-building deployment is legal only
  on compatible allowed terrain or a compatible socket, with its full footprint
  clear and any applicable support, stability or protected-area rule satisfied.
- Includes: Rust foundation, wall, floor and roof placement; Command & Conquer
  mobile construction vehicle deployment and completed-building placement.
- Excludes: free inventory rearrangement; deployables; terrain excavation.
- Parameters: shape, socket, terrain, overlap, orientation, support, stability,
  protected radius, deployment form and preview.
- Evidence: [Rust decomposition](../games/m-r/rust.md) and
  [Command & Conquer Remastered Collection decomposition](../games/a-f/command-and-conquer-remastered-collection.md).
- Novelty: generalised by `TAXONOMY_CHANGE_036`; modular construction and
  mobile-to-building deployment differ in product form, not footprint legality.

## CON-293 — Building grade and repair require material and repair state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a connected block can reach a selected grade or regain health
  only when the player supplies that grade's material and the block is in a
  currently repairable, authorised state.
- Includes: Rust Hammer upgrades and post-damage repairs.
- Excludes: upkeep payment; raid damage; cosmetic skin.
- Parameters: current and target grade, material, cost, privilege, health,
  damage delay and repair amount.
- Evidence: [Rust decomposition](../games/m-r/rust.md).
- Novelty: not assessed.

## CON-294 — Building privilege gates protected construction operations

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: within a connected Tool Cupboard's projected region, ordinary
  building and protected pickup require current authorisation, with only
  explicitly allowed hostile-placement exceptions.
- Includes: Rust BUILDING BLOCKED, authorised pickup, twig-floor and ladder exceptions.
- Excludes: locked-door access; damaging an enemy block; unclaimed terrain.
- Parameters: region, identity, authority, operation, exceptions and overlap.
- Evidence: [Rust decomposition](../games/m-r/rust.md).
- Novelty: not assessed.

## CON-295 — Building protection requires connected ownership-core reserve coverage

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a building or territorial structure receives its declared power
  or decay protection only while connected to the relevant ownership core and
  that core contains enough compatible reserve for the charged interval;
  separately owned structures require their own eligible coverage.
- Includes: Rust Tool Cupboard wood, stone, metal and armoured upkeep shortages;
  V Rising Castle Heart Blood Essence coverage for its claimed castle.
- Excludes: direct raid damage; special external-wall coverage; construction cost.
- Parameters: connection or territory membership, ownership core, protected
  class, reserve, rate, stored quantity, duration and shortage state.
- Evidence: [Rust decomposition](../games/m-r/rust.md) and
  [V Rising decomposition](../games/s-z/v-rising.md).
- Novelty: generalised by
  [`TAXONOMY_CHANGE_071`](../../research/taxonomy-changes/TAXONOMY_CHANGE_071.md);
  the legality invariant is reserve-backed core coverage, while the exact core,
  reserve and shortage effect remain parameters.

## CON-296 — Secured fixture operation requires matching authority

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a locked door, container or ownership fixture exposes its
  protected interaction only to an identity with its current key, code or
  authority, unless the lock or structure is destroyed.
- Includes: Rust Key Locks, Code Locks and locked Tool Cupboards.
- Excludes: building privilege alone; unlocked storage; administrator bypass.
- Parameters: fixture, lock, identity, key, code, authority and destroyed state.
- Evidence: [Rust decomposition](../games/m-r/rust.md).
- Additional support: [Resident Evil 2 (2019 remake) decomposition](../games/m-r/resident-evil-2-2019.md),
  for the gas-station storeroom door that opens only with the Gas Station Key.
- Additional support: [Resident Evil: Director's Cut decomposition](../games/m-r/resident-evil-directors-cut.md),
  for three compatible mansion doors that open only while the retained Sword Key is carried.
- Novelty: not assessed.

## CON-297 — Crafting requires a known recipe, sourced ingredients, station context and output capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a personal craft request is legal only when the requester knows
  the recipe, the required ingredient quantities are available from the sources
  that ruleset admits, every station class, tier, proximity, power or operating
  condition the recipe declares is satisfied, and the declared output can be
  received into eligible carried or placed state; a recipe may declare no
  station requirement.
- Includes: Rust hand-crafting, including Workbench-3 C4; Valheim recipes at an
  eligible covered Workbench; Alien: Isolation's stationless personal Noisemaker
  craft from a known blueprint and compatible carried components; ARC Raiders
  station-tier Speranza crafting from found blueprints and retained persistent
  inventory; Terraria and Don't Starve Together by-hand and station recipes
  drawing on carried, opened and nearby inventories within reach of every
  required station or environmental source; Subnautica Fabricator and Mobile
  Vehicle Bay fabrication requiring a powered operable station and a collectable
  output.
- Excludes: a spatial arrangement of ingredients that is itself the recipe
  (`CON-207`); recipe research or discovery, including a hidden recipe found by
  arbitrary combination; an autonomous machine's or industry line's continuous
  production state (`CON-172`); Furnace smelting; Recycler conversion; Habitat
  Builder placement; Trader stock and cosmetic purchase; a request that
  additionally requires a character skill level, a specific tool and a
  compatible construction placement state (`CON-310`); a station proximity
  requirement that lapses once that survivor has personally prototyped the
  recipe (`CON-498`); an output grade determined by retained process history
  (`CON-581`).
- Parameters: recipe, blueprint or knowledge state, ingredients and quantities,
  the admitted ingredient sources and their priority — carried, opened, nearby
  or persistent — station class, tier, proximity or reach, environmental source,
  power and operating state, whether the recipe declares a station at all,
  queue, output, output capacity or footprint, and blocked feedback.
- Evidence: [Rust decomposition](../games/m-r/rust.md),
  [Valheim decomposition](../games/s-z/valheim.md) and
  [Alien: Isolation decomposition](../games/a-f/alien-isolation.md).
- Additional support: [ARC Raiders decomposition](../games/a-f/arc-raiders.md),
  for a persistent-inventory source and an unlocked station tier;
  [Terraria decomposition](../games/s-z/terraria.md) and
  [Don't Starve Together decomposition](../games/a-f/dont-starve-together.md),
  for opened and nearby inventories and an environmental source; and
  [Subnautica decomposition](../games/s-z/subnautica.md), for a powered station
  class and a rectangular output footprint.
- Additional support: [Animal Crossing: New Horizons decomposition](../games/a-f/animal-crossing-new-horizons.md),
  for known flimsy-tool recipes, branch quantities, Resident Services workbench
  context and inventory receipt.
- Novelty: generalised by
  [`TAXONOMY_CHANGE_025`](../../research/taxonomy-changes/TAXONOMY_CHANGE_025.md)
  — one legality boundary joins recipe knowledge, ingredient supply, station
  context and output capacity, while where the ingredients may come from, what
  class or tier of station is required, whether it needs power, reach or an
  operating state, and whether a station is required at all are parameters.

## CON-298 — Workbench progression requires ordered tiers and fragments

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: each higher Workbench may be crafted only from its predecessor
  plus the current material and blueprint-fragment recipe, so tier-three
  crafting cannot bypass the ordered workstation chain.
- Includes: Rust 2026 Workbench Level 2 and Level 3 recipes.
- Excludes: item research within a tier; module upgrades; custom recipes.
- Parameters: prior workbench, metal fragments, high-quality metal, basic or
  advanced blueprint fragments and resulting tier.
- Evidence: [Rust decomposition](../games/m-r/rust.md).
- Novelty: not assessed.

## CON-299 — Respawn fixture assignment and cooldown bound return

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a player may return at a placed sleeping fixture only while it
  exists, remains assigned to that identity and its shared cooldown has
  expired; otherwise another eligible spawn must be chosen.
- Includes: Rust Sleeping Bag respawn and long cooldown.
- Excludes: teammate revival; one-life elimination; server wipe.
- Parameters: fixture, identity, assignment, cooldown, destruction and alternative spawn.
- Evidence: [Rust decomposition](../games/m-r/rust.md).
- Novelty: not assessed.

## CON-300 — Structural breach requires sufficient material-specific damage

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: unauthorised access through a defended route becomes physically
  possible only after eligible accumulated damage exceeds every intervening
  door, lock or building block's current material health.
- Includes: Rust explosive breach through a locked base envelope.
- Excludes: open-door entry; authorised code use; natural upkeep decay.
- Parameters: route, layers, material, health, damage, resistance and charge count.
- Evidence: [Rust decomposition](../games/m-r/rust.md).
- Novelty: not assessed.

## CON-301 — Disconnected bodies remain vulnerable in the shared world

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: disconnecting does not remove or protect the avatar's sleeping
  body or owned structures; other participants and server processes may damage,
  loot or destroy them before reconnection.
- Includes: Rust offline killing, looting, raiding and decay.
- Excludes: safe logout; paused private save; spectator mode.
- Parameters: body, inventory, structure, disconnect, hostile participant,
  server tick and reconnect state.
- Evidence: [Rust decomposition](../games/m-r/rust.md).
- Novelty: not assessed.

## CON-302 — Scheduled wipe bounds all world persistence

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: every acquired world item, built structure and current island
  position persists for no longer than the server's declared wipe boundary,
  after which a new world cycle supersedes it.
- Includes: Rust default monthly first-Thursday force wipe.
- Excludes: ordinary death; restart without wipe; separately configured account state.
- Parameters: schedule, timezone, next wipe, world state, blueprint reset policy
  and replacement cycle.
- Evidence: [Rust decomposition](../games/m-r/rust.md).
- Novelty: not assessed.

## CON-303 — Occupation and traits require a legal point balance

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: character creation may continue only when one occupation and all
  selected traits satisfy their point costs, incompatibilities and required
  remaining balance.
- Includes: Project Zomboid Build 42 survivor creation.
- Excludes: skill experience earned after spawn; custom sandbox settings.
- Parameters: occupation, trait, cost, refund, incompatibility, balance and
  confirmation.
- Evidence: [Project Zomboid decomposition](../games/m-r/project-zomboid.md).
- Novelty: not assessed.

## CON-304 — Body state constrains movement and action performance

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: carried load, exertion, fatigue, pain, wounds, panic, temperature
  and related moodles may slow, weaken, prevent or make noisier the survivor's
  movement, combat and timed work.
- Includes: Project Zomboid encumbrance, endurance and injury penalties.
- Excludes: terrain collision by itself; cosmetic status; skill gates unrelated
  to current body state.
- Parameters: load, stamina, moodle, body region, severity, action, speed,
  accuracy, noise and prohibition threshold.
- Evidence: [Project Zomboid decomposition](../games/m-r/project-zomboid.md).
- Novelty: not assessed.

## CON-305 — Zombie pursuit requires a perceived cue and reachable route

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a zombie may begin or maintain pursuit only from eligible local
  sight, sound or recent target memory and can reach the survivor only through
  a pathable opening or destructible obstruction.
- Includes: Project Zomboid stealth, alarms, gunshots and barricade pathing.
- Excludes: omniscient global tracking; hit resolution after adjacency.
- Parameters: vision, cue volume, occlusion, memory, route, door, window,
  barricade and path failure.
- Evidence: [Project Zomboid decomposition](../games/m-r/project-zomboid.md).
- Novelty: not assessed.

## CON-306 — Weapon use requires viable body, reach and equipment state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a melee strike, shove, firearm shot or reload is legal and
  effective only when facing, reach, footing, exertion, panic, weapon condition,
  ammunition and current action state permit it.
- Includes: Project Zomboid direct combat and Build 42 precise aiming.
- Excludes: damage adjudication after a legal strike; vehicle collision.
- Parameters: target, facing, range, stance, stamina, panic, weapon, condition,
  sharpness, ammunition, jam and action lock.
- Evidence: [Project Zomboid decomposition](../games/m-r/project-zomboid.md).
- Novelty: not assessed.

## CON-307 — Wound care requires a compatible item and body region

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a treatment changes a wound only when the selected body region,
  injury class, carried medical item, accessibility and current treatment state
  admit that operation.
- Includes: Project Zomboid bandaging, disinfecting, splinting and foreign-body
  removal.
- Excludes: eating; passive healing; curing established Knox Infection.
- Parameters: region, wound, bleeding, item, treatment, prior treatment, skill,
  duration and result.
- Evidence: [Project Zomboid decomposition](../games/m-r/project-zomboid.md).
- Novelty: not assessed.

## CON-308 — Established Knox Infection has no ordinary cure path

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: once the hidden zombie-transmitted infection state is established
  under the canonical preset, bandages, disinfectant, food, sleep and ordinary
  medicine cannot restore that survivor to an uninfected state.
- Includes: Project Zomboid Apocalypse Knox Infection.
- Excludes: ordinary wound infection; sandbox transmission changes; preventing
  exposure before the transmission check.
- Parameters: transmission state, wound source, symptoms, treatments,
  mortality and reanimation.
- Evidence: [Project Zomboid decomposition](../games/m-r/project-zomboid.md).
- Novelty: not assessed.

## CON-309 — Barricading requires a compatible opening, tools and material

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: one defensive layer may be attached only to an eligible reachable
  door or window side with matching carried material, fastening tools and legal
  layer capacity; additional layers may progressively obstruct vision.
- Includes: Project Zomboid wooden and metal barricades.
- Excludes: free-standing walls; curtains; furniture placed nearby.
- Parameters: opening, side, layer capacity, material, tools, fasteners, skill,
  visibility and removal eligibility.
- Evidence: [Project Zomboid decomposition](../games/m-r/project-zomboid.md).
- Novelty: not assessed.

## CON-310 — Crafting and construction require learned reachable inputs

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a recipe or construction request can begin only when its recipe
  knowledge, skill level, tools, workstation or reachable ingredients and
  compatible placement state are all satisfied.
- Includes: Project Zomboid Build 42 crafting, workstations and shelter building.
- Excludes: barricade layer capacity; skill experience gain; autonomous work.
- Parameters: recipe, knowledge, skill, tool, workstation, ingredient, reach,
  placement, duration and output.
- Evidence: [Project Zomboid decomposition](../games/m-r/project-zomboid.md).
- Novelty: not assessed.

## CON-311 — Crop viability requires season, water and elapsed growth

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a planted crop reaches harvest only if its species remains within
  a viable seasonal window and receives enough time, water and health; a crop
  planted in a doomed month cannot gain ordinary yield merely by waiting.
- Includes: Project Zomboid Build 42 seasonal farming.
- Excludes: instant recipe crops; wild foraging; cosmetic garden state.
- Parameters: species, planting month, viable months, doomed months, water,
  disease, phase duration, skill and yield.
- Evidence: [Project Zomboid decomposition](../games/m-r/project-zomboid.md).
- Novelty: not assessed.

## CON-312 — Sleep and accelerated time remain vulnerable to danger

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: sleeping, waiting or accelerated timed work requires an eligible
  current state and does not make the survivor safe; detected threat, injury or
  another interruption returns control under the resulting world state.
- Includes: Project Zomboid single-player sleep and fast-forward.
- Excludes: pausing that freezes the world; invulnerable cutscenes; offline
  server progression.
- Parameters: tiredness, resting place, selected rate, threat, interruption,
  wake state and elapsed time.
- Evidence: [Project Zomboid decomposition](../games/m-r/project-zomboid.md).
- Novelty: not assessed.

## CON-313 — One survivor life cannot respawn after death

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: lethal bodily state permanently ends direct control of the
  current survivor; no checkpoint, bed, inventory item or same-character
  respawn can continue that analytical life.
- Includes: the scoped Project Zomboid Apocalypse life.
- Excludes: starting a different survivor in the retained save; temporary
  unconsciousness; multiplayer revival rules.
- Parameters: lethal threshold, character identity, corpse, save persistence,
  later character and statistics boundary.
- Evidence: [Project Zomboid decomposition](../games/m-r/project-zomboid.md).
- Additional support: [DayZ decomposition](../games/a-f/dayz.md), where the
  scoped official-server identity cannot continue through the respawn command.
- Novelty: not assessed.

## CON-314 — Long-horizon supplies decay under the canonical calendar

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: inherited water, electricity and perishable food cannot be
  assumed indefinitely available: preset time windows may end utilities, while
  elapsed temperature-dependent aging reduces viable stored food.
- Includes: Project Zomboid Apocalypse utility shutoff and spoilage pressure.
- Excludes: player-configured sandbox dates; one fixed match clock; crops as a
  separate growth eligibility rule.
- Parameters: cutoff window, current service, refrigeration, generator, fuel,
  food age, temperature, freshness and spoilage.
- Evidence: [Project Zomboid decomposition](../games/m-r/project-zomboid.md).
- Novelty: not assessed.

## CON-315 — Raid entry obeys augment-shaped loadout capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a prepared raid loadout is legal only when each weapon, shield,
  ammunition, gadget, utility and carried stack fits slots and capacities
  exposed by the selected compatible augment, or by the smaller Free Loadout.
- Includes: ARC Raiders loadout and augment backpack layouts.
- Excludes: stash capacity outside a raid; cosmetic backpack appearance;
  world-loot transfer after all carried capacity is already free.
- Parameters: augment, weapon slots, shield class, quick-use slots, Safe Pocket,
  backpack capacity, item class and Free Loadout layout.
- Evidence: [ARC Raiders decomposition](../games/a-f/arc-raiders.md).
- Novelty: not assessed.

## CON-316 — Protected-pocket transfer requires eligible item and free slot

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an item can receive protected defeat retention only when its
  current class and use state are eligible for an unoccupied Safe Pocket slot
  exposed by the equipped augment.
- Includes: ARC Raiders Safe Pocket transfers and Safekeeper weapon exception.
- Excludes: ordinary backpack storage; post-raid stash placement; exploit-based
  pocketing of an active Snaphook or ineligible weapon.
- Parameters: item class, active state, augment, pocket count, free slot,
  stack compatibility and exception.
- Evidence: [ARC Raiders decomposition](../games/a-f/arc-raiders.md).
- Novelty: not assessed.

## CON-317 — Extraction requires a live reachable endpoint before closure

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: successful return requires the Raider to reach an enabled
  extraction fixture, satisfy its call, key or entry interaction and cross its
  departure boundary before that endpoint or the raid closes.
- Includes: ARC Raiders elevators, metro extraction and Raider Hatches.
- Excludes: menu abandonment; extraction after knockout; reaching an inactive
  fixture without completing its interaction.
- Parameters: endpoint, map state, reach, key, call, arrival, entry zone,
  closure and raid clock.
- Evidence: [ARC Raiders decomposition](../games/a-f/arc-raiders.md).
- Novelty: not assessed.

## CON-318 — Knockout forfeits every unsecured raid item

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: when a Raider is knocked out before extraction, every entered or
  scavenged item outside a valid protected pocket leaves persistent ownership,
  regardless of its prior stash origin.
- Includes: ARC Raiders ordinary loadout and backpack loss on Topside knockout.
- Excludes: Safe Pocket contents; automated Fair Play compensation after a
  confirmed cheater; items already banked in Speranza.
- Parameters: terminal state, entered item, scavenged item, secured flag,
  forfeited inventory and compensation exception.
- Evidence: [ARC Raiders decomposition](../games/a-f/arc-raiders.md).
- Novelty: not assessed.

## CON-319 — Search requires reach and uninterrupted interaction

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a container, husk or disabled-machine search reveals contents
  only while the Raider remains within legal reach and completes its hold or
  continuous interaction without a cancelling equipment or movement change.
- Includes: ARC Raiders Topside container and ARC-remnant searches.
- Excludes: visible ground-loot pickup; already-open inventory inspection;
  remote search through geometry.
- Parameters: target, reach, duration, posture, equipment change, movement,
  interruption and reveal state.
- Evidence: [ARC Raiders decomposition](../games/a-f/arc-raiders.md).
- Novelty: not assessed.

## CON-320 — Workshop output requires station, recipe and retained ingredients

- Lifecycle: `Merged`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: historical product-specific narrowing of the same crafting legality rule now represented by the parameterised active
  boundary `CON-297`.
- Includes: historical references that used `CON-320` before taxonomy change 025.
- Excludes: new game signatures; use `CON-297` with the scoped ingredient-source,
  station-class and output-capacity parameters.
- Parameters: none; preserved as a lifecycle alias.
- Evidence: [ARC Raiders decomposition](../games/a-f/arc-raiders.md).
- Merged into: `CON-297` by
  [`TAXONOMY_CHANGE_025`](../../research/taxonomy-changes/TAXONOMY_CHANGE_025.md).

## CON-321 — Weapon maintenance requires a retained item and repair resources

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a repair or upgrade can change durability only for an owned
  compatible weapon whose current state permits the operation and whose
  declared resource cost is available.
- Includes: ARC Raiders resource-paid repair and upgrade-with-repair.
- Excludes: repairing an item lost Topside; free passive restoration; attaching
  a mod without changing durability.
- Parameters: ownership, weapon, tier, durability, upgrade state, resource,
  cost, repair cap and resulting durability.
- Evidence: [ARC Raiders decomposition](../games/a-f/arc-raiders.md).
- Novelty: not assessed.

## CON-322 — Skill purchase requires a point and predecessor state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a persistent Raider skill node can gain a rank only when an
  unspent skill point exists and all branch, predecessor and rank-cap
  requirements for that node are satisfied.
- Includes: ARC Raiders Conditioning, Mobility and Survival skill trees.
- Excludes: equipment perks; temporary Map Condition effects; automatic level
  benefits that require no choice.
- Parameters: branch, node, predecessor, current rank, cap, point balance and
  purchased modifier.
- Evidence: [ARC Raiders decomposition](../games/a-f/arc-raiders.md).
- Novelty: not assessed.

## CON-323 — Active battle formation is bounded by available expeditioners

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a battle may contain no more than the allowed active party size,
  and only currently recruited, living and story-available expeditioners may
  occupy those slots.
- Includes: the three-member active party in scoped Clair Obscur: Expedition 33.
- Additional support: [Chrono Trigger decomposition](../games/a-f/chrono-trigger.md),
  for the recruited and story-available Crono/Marle roster during Gato and
  Marle's authored removal before Crono crosses the Gate.
- Excludes: switching the visible exploration leader; temporary summons;
  assigning passive abilities.
- Parameters: active slots, reserve roster, availability and defeat state.
- Evidence: [Clair Obscur: Expedition 33 decomposition](../games/a-f/clair-obscur-expedition-33.md).
- Novelty: not assessed.

## CON-324 — Reactive defence requires the matching live timing window

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: dodge, parry or jump negates an incoming attack member only when
  that response is currently unlocked and its input lands inside the attack's
  matching real-time window.
- Includes: Clair Obscur: Expedition 33 defensive timing gates and the wider
  dodge than parry window; Black Myth: Wukong Perfect Dodge timing.
- Excludes: passive evasion chance; an accessibility option that automates a
  prompt; selecting a skill during the character's turn.
- Parameters: response type, unlock, cue, window, difficulty and assist mode.
- Evidence: [Clair Obscur: Expedition 33 decomposition](../games/a-f/clair-obscur-expedition-33.md)
  and [Black Myth: Wukong decomposition](../games/a-f/black-myth-wukong.md).
- Additional support: [Cuphead decomposition](../games/a-f/cuphead.md),
  for the second jump input that must meet a pink hazard's live contact window.
- Novelty: not assessed.

## CON-325 — Picto slots and Lumina points bound passive build

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each character may equip only the allowed number of compatible
  Pictos and may activate only learned Luminas whose combined cost fits that
  character's current Lumina-point capacity.
- Includes: Clair Obscur: Expedition 33 Picto and Lumina loadouts.
- Excludes: weapon compatibility; skill-tree prerequisites; temporary combat AP.
- Parameters: slots, compatible Picto, learned state, passive cost and capacity.
- Evidence: [Clair Obscur: Expedition 33 decomposition](../games/a-f/clair-obscur-expedition-33.md).
- Novelty: not assessed.

## CON-326 — Contextual cover requires reachable protective geometry

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: cover attachment, edge movement and aimed exposure are legal only
  while the controlled protagonist remains beside a compatible surface with a
  supported pose and unobstructed transition.
- Includes: Grand Theft Auto V Story Mode walls, vehicles and low cover.
- Excludes: visual scenery that cannot accept cover; standing behind an object
  without entering contextual cover; invulnerable scripted hiding.
- Parameters: surface, reach, height, edge, posture, clearance and exposure side.
- Evidence: [Grand Theft Auto V decomposition](../games/g-l/grand-theft-auto-v.md).
- Novelty: not assessed.

## CON-327 — Protagonist switching requires current authored availability

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: direct control may transfer only to a currently unlocked, living
  and mission-permitted protagonist; restricted actions, pursuit or authored
  separation can temporarily block a switch.
- Includes: Grand Theft Auto V Story Mode character-wheel locks and scripted
  multi-protagonist switch windows.
- Excludes: selecting an unavailable online avatar; party-member turn order;
  cosmetic character skins.
- Parameters: unlock, survival, mission state, wanted state, activity, distance
  and scripted permission.
- Evidence: [Grand Theft Auto V decomposition](../games/g-l/grand-theft-auto-v.md).
- Novelty: not assessed.

## CON-328 — Wanted clearance requires an unseen search interval

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a non-scripted wanted level clears only after the controlled
  protagonist leaves active police perception and remains undiscovered through
  the complete star-dependent search interval; renewed sight resets pursuit.
- Includes: Grand Theft Auto V Story Mode line-of-sight evasion and flashing-star
  search state; Need for Speed Unbound LPD pursuit-to-search clearance.
- Excludes: GTA Online paid removal; mission scripts that hold a wanted level;
  defeating a fixed enemy encounter.
- Parameters: stars, sight source, search radius, concealment, interval,
  reacquisition and mission override.
- Evidence: [Grand Theft Auto V decomposition](../games/g-l/grand-theft-auto-v.md).
- Novelty: not assessed.

## CON-329 — Heist plan requires a legal approach and complete role roster

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a planned heist can advance only after one available approach is
  committed, every role it requires has an unlocked eligible specialist and
  the approach-specific setup conditions are complete.
- Includes: Grand Theft Auto V Story Mode major-heist planning and setup gates.
- Excludes: free-roam robberies; GTA Online lobby readiness; crew skill effects
  after a valid plan begins.
- Parameters: approach, required roles, candidate availability, setup mission,
  vehicle, equipment and completion state.
- Evidence: [Grand Theft Auto V decomposition](../games/g-l/grand-theft-auto-v.md).
- Novelty: not assessed.

## CON-330 — Mission-critical actors, assets and area must remain viable

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an active authored mission continues only while its controlled or
  protected actors remain alive and close enough, required vehicles or objects
  remain usable and the player does not abandon its permitted operation area.
- Includes: Grand Theft Auto V Story Mode failure from protagonist or ally death,
  abandoned targets, destroyed vehicles and leaving the mission action.
- Excludes: optional medal conditions that do not fail the attempt; free-roam
  property damage; ordinary hostile defeat.
- Parameters: actor, health, distance, area, asset, damage state, abandonment
  timer and checkpoint.
- Evidence: [Grand Theft Auto V decomposition](../games/g-l/grand-theft-auto-v.md).
- Additional support: [StarCraft II decomposition](../games/s-z/starcraft-ii.md),
  for `Liberation Day` continuing only while the mission-critical Raynor unit
  remains alive.
- Additional support: [Warcraft III: Reign of Chaos decomposition](../games/s-z/warcraft-iii-reign-of-chaos.md),
  for `Chasing Visions` continuing only while mission-critical Thrall remains
  viable.
- Novelty: not assessed.

## CON-331 — Carried weapon classes and ammunition have fixed capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the protagonist can retain only the permitted weapon entry per
  weapon-wheel class and no ammunition type above its current finite cap;
  firing and reloading require compatible remaining rounds.
- Includes: Grand Theft Auto V Story Mode weapon wheel, magazines, reserve
  ammunition and ammunition-capacity statistic.
- Excludes: PUBG backpack bulk; Counter-Strike round inventory; cosmetic weapon
  tints with no capacity effect.
- Parameters: weapon class, owned weapon, ammunition type, magazine, reserve,
  capacity statistic and pickup excess.
- Evidence: [Grand Theft Auto V decomposition](../games/g-l/grand-theft-auto-v.md).
- Novelty: not assessed.

## CON-332 — Initial build obeys lifepath and attribute-budget limits

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: campaign entry requires exactly one available lifepath and an
  initial attribute distribution whose values remain within per-attribute
  bounds and the fixed total point budget.
- Includes: Cyberpunk 2077 new-character mechanical setup.
- Excludes: cosmetic appearance; later point spending; difficulty selection.
- Parameters: lifepath count, attribute set, minimum, maximum, budget and
  confirmation.
- Evidence: [Cyberpunk 2077 decomposition](../games/a-f/cyberpunk-2077.md).
- Novelty: not assessed.

## CON-333 — Cyberware loadout obeys slot and capacity limits

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an implant may remain installed only in a compatible unlocked
  body slot and while the complete loadout's declared cost stays within current
  cyberware capacity except for an explicitly unlocked over-cap rule.
- Includes: Cyberpunk 2077 Update 2.0+ cyberware slots, capacity and Edgerunner
  exception.
- Excludes: weapon inventory slots; cosmetic wardrobe outfits; RAM spent by a
  quickhack after installation.
- Parameters: slot, compatibility, unlock, implant cost, capacity, exception,
  health trade-off and replacement.
- Evidence: [Cyberpunk 2077 decomposition](../games/a-f/cyberpunk-2077.md).
- Novelty: not assessed.

## CON-334 — Quickhack requires access, target, RAM and readiness

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a quickhack upload is legal only with a compatible installed
  cyberdeck and hack, an eligible scanned target within access conditions,
  sufficient RAM or an unlocked substitute, and satisfied cooldown and queue
  gates.
- Includes: Cyberpunk 2077 base-game combat and device quickhacks, including
  Overclock's health-for-RAM exception when unlocked.
- Excludes: ordinary scanner information; weapon attacks; scripted story
  interfaces with no build or resource requirement.
- Parameters: cyberdeck, quickhack, target class, range, access, RAM, health
  substitution, cooldown and queue capacity.
- Evidence: [Cyberpunk 2077 decomposition](../games/a-f/cyberpunk-2077.md).
- Novelty: not assessed.

## CON-335 — Stealth neutralisation requires unaware reachable target

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a close stealth neutralisation remains available only while one
  eligible hostile is within the required relative position and has not
  completed detection or entered a disallowing combat or strength state.
- Includes: Cyberpunk 2077 lethal and non-lethal stealth takedowns; Sekiro
  stealth Deathblows from eligible unseen positions.
- Excludes: ordinary melee attacks; remote quickhacks; scripted restrained
  characters.
- Parameters: awareness, position, reach, target class, relative strength,
  combat state and interruption.
- Evidence: [Cyberpunk 2077 decomposition](../games/a-f/cyberpunk-2077.md) and
  [Sekiro decomposition](../games/s-z/sekiro-shadows-die-twice.md).
- Novelty: not assessed.

## CON-336 — Retained quest state gates later branch availability

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a later quest, ally, response or terminal route is offered only
  when its authored prerequisite missions and retained earlier decisions satisfy
  the current branch predicate; incompatible alternatives remain unavailable.
- Includes: Cyberpunk 2077 base-game side-job ending unlocks and the always
  available Arasaka route after the required main jobs.
- Excludes: choosing among already available options; linear prior-mission
  order alone; Phantom Liberty's separate ending path.
- Parameters: prior quest, decision flag, ally state, relationship, offered
  response, terminal route and incompatibility.
- Evidence: [Cyberpunk 2077 decomposition](../games/a-f/cyberpunk-2077.md).
- Novelty: not assessed.

## CON-337 — Attribute threshold gates contextual interaction

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an authored dialogue response or physical, technical or network
  interaction is selectable only when the controlled character's matching
  current attribute meets the displayed or applied threshold.
- Includes: Cyberpunk 2077 Body, Intelligence, Technical Ability, Reflexes and
  Cool contextual checks.
- Excludes: perk-tree prerequisites; weapon stat requirements; lifepath-only
  options with no attribute threshold.
- Parameters: interaction, attribute, threshold, current value, modifier,
  visibility and alternate route.
- Evidence: [Cyberpunk 2077 decomposition](../games/a-f/cyberpunk-2077.md).
- Novelty: not assessed.

## CON-338 — Hero and Team-Up changes require a legal spawn state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: one team slot may control only a currently available hero not
  already occupied by that team, and hero or Team-Up loadout changes take
  effect only through the permitted spawn-room selection state.
- Includes: Marvel Rivals Quick Match team hero uniqueness, initial selection,
  post-knockout swaps and Season 9 Team-Up option changes in spawn.
- Excludes: role queue or a required 2-2-2 composition; a permanent match-long
  draft commitment; cosmetic selection.
- Parameters: team, slot, hero, duplicate state, spawn room, living state,
  partner option and confirmation.
- Evidence: [Marvel Rivals decomposition](../games/m-r/marvel-rivals.md).
- Novelty: not assessed.

## CON-339 — Team-Up enhancement requires the selected allied partner

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a selected Team-Up loadout supplies its hero's base effect, but
  its declared enhanced effect remains inactive unless the corresponding
  designated partner is simultaneously present on the allied team.
- Includes: Marvel Rivals Season 9 two-option Team-Up loadouts and partner-gated
  enhanced hero effects.
- Excludes: ordinary role synergy; a passive that never checks team composition;
  an opponent copying a hero with an ultimate.
- Parameters: selected option, owner, allied partner, base effect, enhanced
  effect, partner arrival, partner departure and spawn change.
- Evidence: [Marvel Rivals decomposition](../games/m-r/marvel-rivals.md).
- Novelty: not assessed.

## CON-340 — Convergence capture and escort obey ordered control gates

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: attackers may escort only after completing the opening mission-area
  capture, and either phase progresses only from eligible objective presence
  without an active opposing contest.
- Includes: Marvel Rivals Convergence capture-before-escort order, vehicle
  checkpoints and contested stops.
- Excludes: free vehicle driving; Domination control percentages; eliminating
  all opponents as an independent terminal win.
- Parameters: phase, objective, eligible side, presence, contest, checkpoint and route.
- Evidence: [Marvel Rivals decomposition](../games/m-r/marvel-rivals.md).
- Novelty: not assessed.

## CON-341 — Overtime requires continuing legal objective pressure

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: clock expiry extends an asymmetric objective phase only while
  attackers maintain that ruleset's current capture, escort or touch-renewal
  condition; once legal pressure clears, defence receives the terminal result.
- Includes: Marvel Rivals Convergence capture-point and mission-vehicle
  overtime; Team Fortress 2 Payload pressure and its five-second renewal window.
- Excludes: automatic extra time with no objective presence; competitive
  tournament tie-break maps; a checkpoint's ordinary time award.
- Parameters: clock, phase, attacker presence, contest, decay, clearance and result.
- Evidence: [Marvel Rivals decomposition](../games/m-r/marvel-rivals.md) and
  [Team Fortress 2 decomposition](../games/s-z/team-fortress-2.md).
- Novelty: not assessed.

## CON-342 — Custom character creation obeys compatible build budgets

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a custom campaign character can be confirmed only when lineage,
  class, background, ability point-buy, bonuses and proficiency choices satisfy
  their current compatibility, minimum, maximum and budget rules.
- Includes: Baldur's Gate 3 custom Tav character creation.
- Excludes: cosmetic appearance; later respec services; fixed Origin builds.
- Parameters: choice set, compatibility, point budget, minimum, maximum,
  proficiency source, duplicate rule and confirmation.
- Evidence: [Baldur's Gate 3 decomposition](../games/a-f/baldurs-gate-3.md).
- Novelty: not assessed.

## CON-343 — Combat turns are bounded by movement and action resources

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: during one creature's combat turn, movement distance and each
  Action, Bonus Action and Reaction may be spent only by a compatible action
  while that resource remains available, unless a declared feature grants or
  substitutes an additional resource.
- Includes: Baldur's Gate 3 ordinary turn action economy.
- Excludes: initiative ordering; spell-slot cost; real-time exploration input.
- Parameters: creature, turn, movement, Action, Bonus Action, Reaction,
  compatible cost, extra resource, substitution and refresh.
- Evidence: [Baldur's Gate 3 decomposition](../games/a-f/baldurs-gate-3.md).
- Novelty: not assessed.

## CON-344 — Spell use obeys preparation, slot and concentration gates

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a spell may resolve only when learned or prepared and when its
  casting, target, slot and class-resource costs are legal; one caster may
  maintain no more than one concentration spell at a time.
- Includes: Baldur's Gate 3 prepared and known spells, spell slots, upcasting
  and concentration replacement.
- Excludes: weapon attacks; item effects with no spell resource; dialogue checks.
- Parameters: caster, known state, prepared state, action cost, slot level,
  target, range, class resource, upcast and concentration occupant.
- Evidence: [Baldur's Gate 3 decomposition](../games/a-f/baldurs-gate-3.md).
- Novelty: not assessed.

## CON-345 — Rest requires legal safety, remaining use or camp supplies

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: rest is unavailable in disallowing danger or authored areas; a
  short rest requires a remaining charge, while a full long rest requires the
  current difficulty's camp-supply threshold and otherwise resolves only a
  partial rest.
- Includes: Baldur's Gate 3 Balanced short-rest charges and 40-supply full rest.
- Excludes: restoration pods; restorative potions; save loading.
- Parameters: danger state, area permission, rest type, remaining charge,
  difficulty, supply threshold, committed supply and partial-rest fallback.
- Evidence: [Baldur's Gate 3 decomposition](../games/a-f/baldurs-gate-3.md).
- Novelty: not assessed.

## CON-346 — Deployment loadout must fit its selected class

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a legal combat loadout must select one class and use only the
  weapons, capability paths, gadget slots, class tools and throwables permitted
  for that class and playlist.
- Includes: Battlefield 6 Open Weapons Conquest loadouts with class-bound
  gadgets, Training Paths and signature equipment; the controlled Team
  Fortress 2 class's always-available stock weapon set in Casual Payload.
- Excludes: cosmetic customisation; switching the active carried weapon;
  Closed Weapons as the scoped playlist.
- Parameters: class, playlist, unlock state, Training Path, weapon availability,
  attachment points, gadget slots and throwable.
- Evidence: [Battlefield 6 decomposition](../games/a-f/battlefield-6.md) and
  [Team Fortress 2 decomposition](../games/s-z/team-fortress-2.md).
- Novelty: not assessed.

## CON-347 — Redeployment requires a ready and legal team source

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: redeployment is legal only after its current delay and at a team
  headquarters, owned point, eligible non-combat squad source, active beacon
  or compatible vehicle with a free usable seat.
- Includes: Battlefield 6 Conquest deployment-map source eligibility.
- Excludes: revival before death; direct walking; enemy-controlled objectives;
  a full or unsafe vehicle seat.
- Parameters: timer, team, source class, ownership, combat state, beacon state,
  vehicle, seat and entry clearance.
- Evidence: [Battlefield 6 decomposition](../games/a-f/battlefield-6.md).
- Novelty: not assessed.

## CON-348 — Control progress requires uncontested eligible presence

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: control-point progress toward one team requires at least one
  eligible living member of that team inside the authored area and no eligible
  opposing presence contesting it.
- Includes: Battlefield 6 Conquest capture and neutralisation on foot or in an
  eligible vehicle.
- Excludes: ticket drain after ownership; a ranged kill outside the area;
  capture-to-escort phase ordering.
- Parameters: area, team, living state, vehicle eligibility, occupancy,
  opposing presence, contest and progress direction.
- Evidence: [Battlefield 6 decomposition](../games/a-f/battlefield-6.md) and
  [War Thunder decomposition](../games/s-z/war-thunder.md).
- Novelty: not assessed.

## CON-349 — Authored route edges require their acquired capability

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an authored movement edge or mechanism is usable only after the
  current save has retained its named traversal or interaction capability and
  the avatar supplies the compatible input at that locus.
- Includes: Hollow Knight: Silksong dash, glide or updraft, wall-cling and
  Needolin gates on the scoped route to the Grand Gate.
- Excludes: an ordinary jump available from the start; a purely narrative flag;
  an optional shortcut that needs no acquired capability.
- Parameters: route edge, mechanism, capability, locus, input and persistence.
- Evidence: [Hollow Knight: Silksong decomposition](../games/g-l/hollow-knight-silksong.md).
- Additional support: [Super Metroid decomposition](../games/s-z/super-metroid.md),
  for Morphing Ball clearance, a five-missile red door and Bomb-compatible
  blocks on the fixed early route.
- Novelty: not assessed.

## CON-350 — Equipped tools must fit the selected Crest's coloured slots

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a tool can become active only in an unlocked slot whose colour
  accepts that tool under the currently selected Crest; changing Crest removes
  assignments that the replacement layout cannot preserve.
- Includes: Hollow Knight: Silksong red, blue and yellow Tool slots, Crest
  layouts and Memory Locket slot unlocks.
- Excludes: unrestricted carried inventory; cosmetic charms; changing only the
  currently held weapon.
- Parameters: Crest, slot colour, unlocked state, tool class, assignment and
  replacement handling.
- Evidence: [Hollow Knight: Silksong decomposition](../games/g-l/hollow-knight-silksong.md).
- Novelty: not assessed.

## CON-351 — Reserve-spending active effects require their declared resource state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each active recovery or learned ability funded by one bounded
  personal reserve is legal only when its declared resource predicate holds and
  consumes the declared amount when its effect is accepted.
- Includes: Hollow Knight: Silksong full-spool Bind, Silkspear and Needolin;
  Hollow Knight Focus requiring enough SOUL for its recovery result.
- Excludes: a cooldown-only ability; passive loadout effects; ordinary attacks
  that generate rather than spend the reserve.
- Parameters: current reserve, capacity, threshold predicate, recovery cost,
  ability cost, consumption point and disabled state.
- Evidence: [Hollow Knight: Silksong decomposition](../games/g-l/hollow-knight-silksong.md)
  and [Hollow Knight decomposition](../games/g-l/hollow-knight.md).
- Additional support: [Prince of Persia: The Sands of Time decomposition](../games/m-r/prince-of-persia-the-sands-of-time.md),
  for requiring available retained history and a filled Sand Tank, then
  consuming one tank for an accepted Power of Revival rewind.
- Novelty: not assessed.
- Change note: wording generalised by
  [`TAXONOMY_CHANGE_034`](../../research/taxonomy-changes/TAXONOMY_CHANGE_034.md)
  from sequel-specific resource and action names to the portable legality rule.

## CON-352 — Only one unrecovered death-currency mark may persist

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the current save may retain only one unrecovered death-currency
  mark; another ordinary death replaces it and permanently loses the currency
  still stored in the earlier mark, including when the new stock is empty.
- Includes: Hollow Knight: Silksong ordinary-mode Cocoon replacement; Hollow
  Knight Shade replacement; Elden Ring replacement of the previous rune mark
  on a later death.
- Excludes: several simultaneously recoverable item piles; permanent Steel
  Soul death; currency protected before death in a separate string.
- Parameters: existing mark, new death, old and new currency stocks,
  replacement, protected currency and recovery state.
- Evidence: [Hollow Knight: Silksong decomposition](../games/g-l/hollow-knight-silksong.md);
  [Hollow Knight decomposition](../games/g-l/hollow-knight.md);
  [Elden Ring decomposition](../games/a-f/elden-ring.md).
- Novelty: not assessed.

## CON-353 — Field weapon loadout contains one active and one mount-carried weapon

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: away from camp the hunter may retain exactly one active weapon
  and one assigned secondary on the Seikret, and may exchange them only through
  the eligible mounted interaction.
- Includes: Monster Hunter Wilds two-weapon Seikret loadout.
- Excludes: unrestricted access to equipment storage; carried consumables;
  cosmetic weapon layers.
- Parameters: active slot, secondary slot, camp assignment, mounted state,
  exchange and weapon compatibility.
- Evidence: [Monster Hunter Wilds decomposition](../games/m-r/monster-hunter-wilds.md).
- Novelty: not assessed.

## CON-354 — Weapon actions require stamina, maintenance and recovery state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a weapon move resolves only when its current stamina, sharpness
  or ammunition requirement and previous-animation recovery state permit it.
- Includes: Monster Hunter Wilds melee stamina and sharpness, ranged ammunition
  and committed weapon animations; Black Myth: Wukong staff, dodge and sprint
  stamina plus committed recovery state.
- Excludes: target-body legality after the move begins; inventory capacity;
  long-term smithy upgrade requirements.
- Parameters: weapon, move, stamina, sharpness, ammunition, charge, recovery
  frame and cancel rule.
- Evidence: [Monster Hunter Wilds decomposition](../games/m-r/monster-hunter-wilds.md),
  [Monster Hunter: World decomposition](../games/m-r/monster-hunter-world.md)
  and [Black Myth: Wukong decomposition](../games/a-f/black-myth-wukong.md).
- Novelty: not assessed.

## CON-355 — Focus Strike requires highlighted reachable body state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a Focus Strike can convert localized body state only when Focus
  Mode exposes a compatible open wound or breakable part within the current
  weapon's legal aim and reach.
- Includes: Monster Hunter Wilds wound and breakable-part Focus Strike gates.
- Excludes: ordinary attacks against intact body regions; passive highlighting;
  a missed finisher outside reach.
- Parameters: focus state, wound, body part, weapon, aim, reach and compatibility.
- Evidence: [Monster Hunter Wilds decomposition](../games/m-r/monster-hunter-wilds.md).
- Novelty: not assessed.

## CON-356 — Hunt must finish before timer or faint allowance failure

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an active quest succeeds only if its declared target condition is
  completed before the quest clock expires or the finite shared faint
  allowance is exhausted.
- Includes: Monster Hunter Wilds early assignment success and failure.
- Excludes: unrestricted expedition play; permanent save deletion; optional
  performance medals after a successful quest.
- Parameters: target, completion form, timer, remaining faints, failure event
  and retry boundary.
- Evidence: [Monster Hunter Wilds decomposition](../games/m-r/monster-hunter-wilds.md)
  and [Monster Hunter: World decomposition](../games/m-r/monster-hunter-world.md).
- Novelty: not assessed.

## CON-357 — Crafting and smithing require recipe inputs and currency

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: creating a carried item or equipment result requires its known
  recipe, every compatible retained material quantity and any declared zenny
  or facility prerequisite.
- Includes: Monster Hunter Wilds field item crafting and smithy equipment
  creation or upgrades.
- Excludes: gathering raw material; a free quest reward; cosmetic DLC delivery.
- Parameters: recipe, ingredient, material category, quantity, zenny, facility,
  prerequisite and result.
- Evidence: [Monster Hunter Wilds decomposition](../games/m-r/monster-hunter-wilds.md).
- Novelty: not assessed.

## CON-358 — Gathering and carving require an eligible finite source

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a material extraction resolves only when the addressed source is
  reachable, eligible in the current state and retains at least one yield or
  carve opportunity within its interaction window.
- Includes: Monster Hunter Wilds field gathering and post-hunt large-monster
  carving.
- Excludes: automatic quest rewards; inventory pickup of an already loose item;
  an exhausted or expired carcass.
- Parameters: source, reach, eligibility, remaining yields, carve count,
  interaction window and result table.
- Evidence: [Monster Hunter Wilds decomposition](../games/m-r/monster-hunter-wilds.md)
  and [Monster Hunter: World decomposition](../games/m-r/monster-hunter-world.md).
- Novelty: not assessed.

## CON-359 — Attribute requirements and equipment load gate combat form

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: effective armament use and dodge form depend on meeting declared
  attributes and remaining within the current equipment-load tier.
- Includes: Elden Ring armament requirements and light, medium or heavy load.
- Excludes: cosmetic weight; temporary slow alone; inventory stack capacity.
- Parameters: requirements, attributes, weight, capacity, ratio and dodge tier.
- Evidence: [Elden Ring decomposition](../games/a-f/elden-ring.md).
- Novelty: not assessed.

## CON-360 — Spirit Ash requires one eligible monument-bounded summon state

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: spirit Ash use is legal only with its bell and resource inside an
  eligible monument area, outside multiplayer and without another active spirit.
- Includes: Elden Ring early field and boss Spirit Ash restrictions.
- Excludes: NPC summon signs; online co-op; unrestricted companion deployment.
- Parameters: bell, cost, area, multiplayer, concurrent spirit and boss state.
- Evidence: [Elden Ring decomposition](../games/a-f/elden-ring.md).
- Novelty: not assessed.

## CON-361 — Only the latest unrecovered death rune mark persists

- Lifecycle: `Merged`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: historical Elden Ring object-specific duplicate of the
  single-unrecovered death-currency-mark constraint represented by `CON-352`.
- Includes: historical references to replacing an unclaimed Elden Ring rune
  mark on a later death.
- Excludes: new game signatures; use `CON-352` with the relevant mark,
  protected-currency and old/new-stock parameters.
- Parameters: none; preserved as a lifecycle alias.
- Evidence: [Elden Ring decomposition](../games/a-f/elden-ring.md).
- Merged into: `CON-352` by
  [`TAXONOMY_CHANGE_011`](../../research/taxonomy-changes/TAXONOMY_CHANGE_011.md).

## CON-362 — Attribute levelling requires its unlocked escalating rune price

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: one attribute increase is legal only after levelling unlock and
  when carried runes meet the displayed price for the next character level.
- Includes: Elden Ring Grace levelling after Melina's accord.
- Excludes: free respec; experience thresholds; weapon reinforcement.
- Parameters: unlock, level, attribute, price curve and carried runes.
- Evidence: [Elden Ring decomposition](../games/a-f/elden-ring.md).
- Novelty: not assessed.

## CON-363 — Ash assignment requires compatible armament and affinity unlock

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an Ash of War or affinity may be assigned only to a compatible
  retained armament and within the affinities enabled by owned whetblades.
- Includes: Elden Ring early Whetstone Knife configuration.
- Excludes: using the skill; spell memorisation; reinforcement upgrading.
- Parameters: ash, armament class, affinity, whetblade and existing skill.
- Evidence: [Elden Ring decomposition](../games/a-f/elden-ring.md).
- Novelty: not assessed.

## CON-364 — Live combat and destination state gate map travel

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: map access or fast travel is unavailable during live hostile
  engagement and travel requires a discovered or explicitly offered eligible
  destination.
- Includes: Elden Ring map combat lock and discovered-Grace fast travel;
  Starfield travel to discovered or tracked quest destinations outside combat.
- Excludes: ordinary walking; scripted transfer; unrestricted teleportation.
- Parameters: combat state, map state, destination, discovery, quest eligibility and local lock.
- Evidence: [Elden Ring decomposition](../games/a-f/elden-ring.md).
- Novelty: not assessed.
- Change note: wording generalised by
  [`TAXONOMY_CHANGE_075`](../../research/taxonomy-changes/TAXONOMY_CHANGE_075.md).

## CON-365 — Finite flask charges are allocated between HP and FP recovery

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a bounded total charge stock is divided between Crimson and
  Cerulean flasks, and each use requires one remaining charge of that type.
- Includes: Elden Ring early sacred-flask allocation and use.
- Excludes: Wondrous Physick mixture; passive regeneration; unlimited potions.
- Parameters: total charges, HP charges, FP charges, remaining uses and refill.
- Evidence: [Elden Ring decomposition](../games/a-f/elden-ring.md).
- Novelty: not assessed.

## CON-366 — Crafting requires recipe inputs and reachable station context

- Lifecycle: `Merged`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: historical product-specific narrowing of the same crafting legality rule now represented by the parameterised active
  boundary `CON-297`.
- Includes: historical references that used `CON-366` before taxonomy change 025.
- Excludes: new game signatures; use `CON-297` with the scoped ingredient-source,
  station-class and output-capacity parameters.
- Parameters: none; preserved as a lifecycle alias.
- Evidence: [Terraria decomposition](../games/s-z/terraria.md) and
  [Don't Starve Together decomposition](../games/a-f/dont-starve-together.md).
- Merged into: `CON-297` by
  [`TAXONOMY_CHANGE_025`](../../research/taxonomy-changes/TAXONOMY_CHANGE_025.md).

## CON-367 — Town housing requires a safe furnished room and valid home tile

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a town NPC may occupy a room only when its frame and safe
  background walls bound an accepted area, required light, entrance, table and
  comfort categories exist, one standing home tile is legal, the room is
  vacant and nearby world evil remains below the invalidation threshold.
- Includes: Terraria ordinary town-NPC housing validity.
- Excludes: a bed-only player spawn room; enemy-proof construction as such;
  biome happiness and price optimisation after admission.
- Parameters: area, frame, wall holes, safe walls, furniture, home tile,
  occupancy, edge distance and evil score.
- Evidence: [Terraria decomposition](../games/s-z/terraria.md).
- Novelty: not assessed.

## CON-368 — Town-NPC arrival requires its milestone and vacant valid housing

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a town NPC can arrive or respawn only after its declared world,
  inventory, currency, health or boss condition persists and at least one
  unoccupied valid house is available under the current time and visibility rules.
- Includes: Terraria Merchant, Nurse, Demolitionist and Dryad arrival gates.
- Excludes: the starting Guide; Traveling Merchant visits; hostile spawn tables.
- Parameters: NPC, milestone, world flag, player state, vacancy, daytime,
  offscreen state and arrival delay.
- Evidence: [Terraria decomposition](../games/s-z/terraria.md).
- Novelty: not assessed.

## CON-369 — Eye encounter requires a legal night summon or natural-spawn state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the Eye of Cthulhu may enter only through one consumed Suspicious
  Looking Eye at night or its unmet-world natural-spawn predicates, cannot be
  duplicated while a boss is active and must be defeated before dawn escape.
- Includes: Terraria 1.4.5.8 manual and natural first-Eye conditions.
- Excludes: later boss summons; keeping the Eye active through daylight;
  Expert-only encounter behaviour.
- Parameters: time, summon item, prior defeat, health, defence, town count,
  active boss, surface presence, countdown and dawn.
- Evidence: [Terraria decomposition](../games/s-z/terraria.md).
- Novelty: not assessed.

## CON-370 — Healing-item use requires missing health and no Potion Sickness

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an immediate healing item may be consumed only while health is
  below its maximum and the current Potion Sickness timer permits another use;
  successful use starts the item's declared lockout.
- Includes: Terraria mushrooms and Lesser Healing Potions before and during the
  first Eye of Cthulhu fight.
- Excludes: passive regeneration; mana-only items; a flask refilled at a checkpoint.
- Parameters: health, maximum, item, healing amount, sickness duration and timer.
- Evidence: [Terraria decomposition](../games/s-z/terraria.md).
- Novelty: not assessed.

## CON-371 — Teammate return requires a survivor and an eligible recovery chain

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: a dead squadmate may return only while the squad still has a
  participating survivor and the current deathbox or Banner, crafting, Beacon,
  range, channel and lockout predicates of the chosen source are satisfied.
- Includes: Apex Legends Core teammate recovery from deathbox state or through
  Legend Banner and eligible Respawn Beacon state.
- Excludes: revival from knocked state; return after full squad elimination;
  the unresolved automatic pre-Ring-4 claim.
- Parameters: survivor count, teammate state, object, expiry, crafting, source,
  reach, channel, interruption and lockout.
- Evidence: [Apex Legends decomposition](../games/a-f/apex-legends.md).
- Novelty: not assessed.

## CON-372 — One weapon accepts only compatible attachments and one corrupted slot

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an attachment may enter a weapon only when its class and current
  slot are compatible, while a corrupted attachment additionally occupies the
  weapon's single corrupted-attachment allowance.
- Includes: Apex Legends Marked ammunition and attachment compatibility, locked
  hop-ups and one corrupted attachment per weapon.
- Excludes: backpack capacity; carrying two weapons as such; cosmetic weapon
  skins; account-level weapon unlocks.
- Parameters: weapon, ammunition class, attachment class, slot, compatibility,
  corrupted flag, occupied allowance and replacement.
- Evidence: [Apex Legends decomposition](../games/a-f/apex-legends.md).
- Novelty: not assessed.

## CON-373 — Combat proxy interaction requires a living eligible proxy state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a proxy-commanded attack or interception is legal only while the
  proxy is alive; interception applies only to the declared incoming damage
  class, and damage beyond remaining proxy health continues to the player.
- Includes: living Osty performing Osty Attacks and absorbing otherwise
  unblocked Attack damage, but not most non-Attacks or direct HP loss, in Slay
  the Spire 2.
- Excludes: player Block absorbing any compatible ordinary damage; a dead proxy
  acting before Summon; autonomous target selection by a persistent companion.
- Parameters: alive state, commanding effect, damage source and type, remaining
  proxy health, overflow, immunity and legal restoration.
- Evidence: [Slay the Spire 2 decomposition](../games/s-z/slay-the-spire-2.md).
- Novelty: not assessed.

## CON-374 — Unresolved Quest card is unplayable and ordinarily irremovable

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: after acceptance and before its declared completion predicate, a
  Quest card remains a persistent deck member that cannot be played or removed
  through ordinary deck-editing services.
- Includes: Slay the Spire 2 Quest cards occupying draw supply until their
  later event or route predicate resolves.
- Excludes: playable Skills that describe an objective; ordinary removable
  Curses; a journal quest with no card object.
- Parameters: Quest identity, accepted state, playability, removal protection,
  transform protection, completion predicate and automatic removal.
- Evidence: [Slay the Spire 2 decomposition](../games/s-z/slay-the-spire-2.md).
- Novelty: not assessed.

## CON-375 — One persistent card object accepts at most one Enchantment

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an eligible persistent deck-card object may hold no more than one
  Enchantment; an existing Enchantment cannot be stacked, removed or replaced
  except when another allowed transformation destroys the affected card object.
- Includes: Slay the Spire 2 run-persistent card Enchantments from Events,
  Ancients and Relics.
- Excludes: ordinary card upgrade level; temporary combat modifiers; several
  independent relics responding to the same played card.
- Parameters: card object, eligibility, Enchantment identity, slot occupancy,
  affected values, removal rule, transformation and copy inheritance.
- Evidence: [Slay the Spire 2 decomposition](../games/s-z/slay-the-spire-2.md).
- Novelty: not assessed.

## CON-376 — Variable-length lexicon membership gate

- Lifecycle: `Merged`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: historical threshold-specific duplicate now represented by the
  parameterised active boundary `CON-112`.
- Includes: historical references that used `CON-376` before taxonomy change
  021.
- Excludes: new game signatures; use `CON-112` with the scoped length-predicate
  and lexicon parameters.
- Parameters: none; preserved as a lifecycle alias.
- Evidence: [Strands decomposition](../games/s-z/strands.md).
- Merged into: `CON-112` by
  [`TAXONOMY_CHANGE_021`](../../research/taxonomy-changes/TAXONOMY_CHANGE_021.md).

## CON-377 — Spanning answer connects opposite grid boundaries

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: one designated answer path in the hidden partition must touch two
  opposite sides of the finite letter grid while obeying the ordinary path
  topology.
- Includes: a Strands spangram connecting top to bottom or left to right and
  summarising the relationship among the other theme answers.
- Excludes: any word touching adjacent sides; a required route between fixed
  point endpoints; all answer paths having to span the grid.
- Parameters: designated answer, accepted opposite-side pairs, endpoint cells,
  path length and whether corners count for both incident sides.
- Evidence: [Strands decomposition](../games/s-z/strands.md).
- Novelty: not assessed.

## CON-378 — Exactly two independently controlled human actors are required

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the scoped ruleset can begin and continue only with two distinct
  human input owners, each controlling one persistent actor; neither an AI
  substitute nor one actor alone can satisfy the ordinary play contract.
- Includes: Split Fiction assigning Mio and Zoe to two local or online human
  players for its tailored two-player cooperative campaign.
- Excludes: optional multiplayer in a solo-capable campaign; one human
  switching between both actors; autonomous companions; two pieces moved by
  one shared input channel.
- Parameters: required human count, actor ownership, local or network mode,
  reassignment policy, disconnect handling and AI availability.
- Evidence: [Split Fiction decomposition](../games/s-z/split-fiction.md).
- Novelty: not assessed.

## CON-379 — Paired progress gate requires both eligible actor inputs

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an authored progression gate resolves only when each of two
  separately controlled actors supplies its declared eligible interaction,
  occupancy or timed prompt; one actor cannot serially impersonate the pair.
- Includes: Split Fiction's simultaneous lift console, separate floor panels,
  paired handles and doors that Mio and Zoe open together.
- Excludes: a single pressure plate that one actor holds for the other; two
  identical switches that the same actor may toggle in sequence; a dual exit
  checked only at room completion; aggregate damage from several players.
- Parameters: actor identities, interaction loci, simultaneous window, held or
  latched state, eligibility and reset when one input is released.
- Evidence: [Split Fiction decomposition](../games/s-z/split-fiction.md).
- Novelty: not assessed.

## CON-380 — Resident interaction requires a compatible live context

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a directed or autonomous resident interaction is offered and can
  complete only while actor, target, relationship, object, lot and current
  state satisfy that interaction's live eligibility rules.
- Includes: The Sims 4 introductions requiring another Sim, home invitations
  requiring an acquaintance, venue travel requiring a destination and social
  options changing with mood, relationship and target state.
- Excludes: a fixed menu command that always resolves; a spatial collision
  rule alone; hidden authored dialogue branching without simulated eligibility.
- Parameters: actor state, target type, relationship, mood, object affordance,
  lot, route, occupancy, cooldown and cancellation.
- Evidence: [The Sims 4 decomposition](../games/s-z/the-sims-4.md).
- Novelty: not assessed.

## CON-381 — Allied bodies remain valid weapon and deployment targets

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: ordinary combat and deployment resolution does not exempt allied
  controlled bodies from compatible damage, area effect or physical impact;
  positioning must therefore account for teammates as valid casualties.
- Includes: Helldivers 2 firearm, grenade and stratagem friendly fire plus a
  descending Hellpod's collision with another Helldiver.
- Excludes: a deliberate revive interaction; reduced self-damage as a distinct
  parameter; opponents being the only legal damage recipients.
- Parameters: source, allied relation, damage type, area geometry, collision,
  mitigation, self-damage and lethal threshold.
- Evidence: [Helldivers 2 decomposition](../games/g-l/helldivers-2.md).
- Additional support: [Left 4 Dead 2 decomposition](../games/g-l/left-4-dead-2.md),
  for Normal Campaign friendly-fire damage among Survivors.
- Novelty: not assessed.

## CON-382 — Teammate return requires a live signal and shared stock

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: ordinary return of a dead squad participant is legal only while
  another participant can complete the return signal and the squad-wide return
  resource or its declared depleted-state recharge is available.
- Includes: Helldivers 2 Reinforce requiring a living caller and one shared use,
  with limited timed replenishment after the initial pool is empty.
- Excludes: self-respawn independent of the squad; reviving a living injured
  body; a private life counter that another participant cannot spend.
- Parameters: living caller, dead target, signal validity, shared stock,
  depletion, recharge delay, squad wipe and objective-completion state.
- Evidence: [Helldivers 2 decomposition](../games/g-l/helldivers-2.md).
- Novelty: not assessed.

## CON-383 — Mission horizon removes support and forces final extraction

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: when the declared mission horizon expires, the remote support
  source withdraws, disabling the ordinary selected support calls and entering
  a bounded automatic departure sequence rather than allowing indefinite play.
- Includes: Helldivers 2's forty-minute scoped mission timer removing Super
  Destroyer stratagem and Reinforce support and automatically calling Pelican.
- Excludes: a soft score penalty; an encounter timer that only spawns enemies;
  manually leaving before the horizon.
- Parameters: horizon, support source, disabled calls, current deployments,
  auto-call, arrival time, landing wait and final departure countdown.
- Evidence: [Helldivers 2 decomposition](../games/g-l/helldivers-2.md).
- Novelty: not assessed.

## CON-384 — Only one eligible party companion is the active commanded battler

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: battle permits exactly one living eligible party member in
  the commanded active slot; replacement must come from another eligible party
  slot, knockout forces replacement and no eligible member leaves the party
  unable to continue.
- Includes: the single active Pokémon and mid-battle party replacement rules in
  Pokémon Legends: Z-A.
  It also includes the active Pokémon, forced replacement and all-party faint
  boundary in Pokémon Red Version.
- Excludes: multi-unit simultaneous control; storage capacity; an inactive
  companion merely following the Trainer.
- Parameters: active slot, party slots, eligibility, health, knockout, forced
  switch and terminal all-unable state.
- Evidence: [Pokémon Legends: Z-A decomposition](../games/m-r/pokemon-legends-z-a.md).
- Additional support: [Pokémon Red Version decomposition](../games/m-r/pokemon-red-version.md).
- Novelty: not assessed.

## CON-385 — Relative awareness gates the battle-opening advantage

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an opening advantage is legal only when the initiator remains
  outside the opponent Trainer's completed awareness, while prior detection can
  instead expose the player's companion to the opposing opening state.
- Includes: concealed or rear approaches granting a critical opening and being
  caught off guard after detection in Pokémon Legends: Z-A.
- Excludes: generic damage from behind with no awareness state; permanent
  invisibility; authored battles that ignore approach.
- Parameters: observer, initiator, sight, cover, facing, detection threshold,
  opening modifier and off-guard recipient.
- Evidence: [Pokémon Legends: Z-A decomposition](../games/m-r/pokemon-legends-z-a.md).
- Novelty: not assessed.

## CON-386 — Battle Zone competition requires the eligible night phase

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: current Z-A Royale Trainer competition and its Ticket Point awards are
  eligible only while the current night phase has instantiated the relevant
  Battle Zone.
- Includes: the first Rank Z nighttime Battle Zone in Pokémon Legends: Z-A.
- Excludes: Wild Zone capture; daylight preparation; a permanent arena with no
  world-phase prerequisite.
- Parameters: phase, Battle Zone, entry, Trainer eligibility, victory and point
  award.
- Evidence: [Pokémon Legends: Z-A decomposition](../games/m-r/pokemon-legends-z-a.md).
- Novelty: not assessed.

## CON-387 — Promotion requires the current ticket and designated-opponent victory

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the next rank can be recorded only when the current rank's
  Challenger's Ticket exists and the player defeats the opponent designated by
  that ticket.
- Includes: using the Rank Y ticket and defeating Zach in Pokémon Legends: Z-A.
- Excludes: ordinary point-awarding Trainer wins; holding enough points without
  receiving the ticket; later promotion opponents.
- Parameters: current rank, ticket identity, designated opponent, complete-party
  victory and next rank.
- Evidence: [Pokémon Legends: Z-A decomposition](../games/m-r/pokemon-legends-z-a.md).
- Novelty: not assessed.

## CON-388 — Standard Trial fixes four Survivor roles against one Killer

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the standard match requires exactly four Survivor participant
  slots and one opposing Killer slot, and each role retains different objective,
  attack, rescue, tracking and escape authority for that Trial.
- Includes: Dead by Daylight standard 1v4 public Trials.
- Excludes: 2v8; a symmetric team contest; hidden allegiance that changes
  during play; Killer-specific Power details.
- Parameters: Survivor count, Killer count, team relation, role authority,
  replacement policy and disconnect handling.
- Evidence: [Dead by Daylight decomposition](../games/a-f/dead-by-daylight.md).
- Novelty: not assessed.

## CON-389 — Five completed Generators gate ordinary Exit Gate use

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: neither standard Exit Gate switch is ordinarily actionable until
  Survivors complete five of the seven Trial Generators; completing fewer
  leaves both gates unpowered despite partial progress elsewhere.
- Includes: the standard Dead by Daylight 1v4 Generator quota and paired gates.
- Excludes: the last-Survivor Hatch-closure exception that powers gates; one
  Generator opening a nearby map-specific door; post-match score goals.
- Parameters: available Generators, completion quota, powered switches, gates
  and exception trigger.
- Evidence: [Dead by Daylight decomposition](../games/a-f/dead-by-daylight.md).
- Novelty: not assessed.

## CON-390 — Survivor work requires compatible reach, body state and channel

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: repair, healing, recovery, unhooking and gate work may progress
  only while the Survivor, target, distance and interaction state are compatible;
  leaving, being hit, grabbed or otherwise interrupted stops the channel.
- Includes: Dead by Daylight Survivor objective and teammate interactions.
- Excludes: one instantaneous Pallet drop; passive regeneration; the Killer's
  own damage or pickup permissions.
- Parameters: actor state, target class and state, reach, duration, movement,
  interruption, co-worker capacity and saved-progress rule.
- Evidence: [Dead by Daylight decomposition](../games/a-f/dead-by-daylight.md).
- Additional support: [Left 4 Dead 2 decomposition](../games/g-l/left-4-dead-2.md),
  for interruptible first-aid and incapacitated-teammate revival channels.
- Novelty: not assessed.

## CON-391 — Health and Hook state bound Survivor control

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the Survivor's current Healthy, Injured, Dying, carried or Hooked
  state determines available locomotion, work, healing, rescue and escape
  interactions; unavailable states cannot be bypassed by ordinary input.
- Includes: full movement/work while Healthy or Injured, Dying crawl/recovery,
  disabled carried control and Hooked rescue dependence in Dead by Daylight.
- Excludes: Perk or Item exceptions; Hook-stage timing itself; a generic low-
  health speed penalty with no discrete interaction authority.
- Parameters: body state, movement set, interaction catalogue, targetability,
  pickup, rescue and escape permission.
- Evidence: [Dead by Daylight decomposition](../games/a-f/dead-by-daylight.md).
- Novelty: not assessed.

## CON-392 — Trial role and obstacle state gate chase traversal

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: window and Pallet use depends on participant role, approach and
  current obstacle state: ordinary Survivors may drop and vault Pallets, while
  ordinary Killers cannot vault a dropped Pallet and must destroy it to pass.
- Includes: blank-loadout Dead by Daylight window and Pallet chase rules.
- Excludes: character-specific Killer Power exceptions; arbitrary walls and
  ordinary collision; a one-role platforming jump.
- Parameters: role, obstacle, upright or dropped state, approach speed, side,
  vault class, collision and break authority.
- Evidence: [Dead by Daylight decomposition](../games/a-f/dead-by-daylight.md).
- Novelty: not assessed.

## CON-393 — Escape or terminal removal ends one Survivor's Trial

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: crossing an eligible gate or Hatch ends direct control as an
  escape, while sacrifice, killing, cumulative bleed-out or Collapse expiry
  permanently removes that Survivor; no ordinary respawn returns the same
  participant before the Trial ends.
- Includes: Dead by Daylight's independent Survivor terminal results and the
  Endgame Collapse deadline.
- Excludes: post-match spectating; later matchmaking; temporary Dying or Hooked
  state rescued before terminal resolution.
- Parameters: exit boundary, escape, sacrifice, kill, bleed-out, Collapse
  timer, remaining participant and spectating state.
- Evidence: [Dead by Daylight decomposition](../games/a-f/dead-by-daylight.md).
- Novelty: not assessed.

## CON-394 — Carried items require compatible rectangular placement

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an item can enter carried state only if its rectangular footprint
  fits unoccupied inventory cells, merges into a compatible stack, or enters a
  matching equipment slot.
- Includes: Path of Exile 2 inventory and equipment placement.
- Excludes: weight-only carrying capacity; unlimited lists; stash organisation
  outside the scoped route.
- Parameters: grid dimensions, footprint, occupied cells, stack identity and
  cap, rotation permission and equipment slot.
- Evidence: [Path of Exile 2 decomposition](../games/m-r/path-of-exile-2.md).
- Novelty: not assessed.

## CON-395 — Equipment and skills require compatible character state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an equipment item or active Skill may contribute its declared
  effects only while the character meets its level and attribute requirements
  and has any required compatible weapon state.
- Includes: Path of Exile 2 equipment, Skill and weapon restrictions.
- Excludes: temporary Mana/readiness checks during use; inventory space;
  cosmetic equipment.
- Parameters: level, Strength, Dexterity, Intelligence, weapon class, hand
  state, requirement source and disabled effect.
- Evidence: [Path of Exile 2 decomposition](../games/m-r/path-of-exile-2.md).
- Novelty: not assessed.

## CON-396 — A Support requires a compatible free Skill socket

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a Support Gem may modify an active Skill only when that Skill has
  a free Support socket, their tags and category are compatible and the build
  satisfies the Support's current attribute budget.
- Includes: Path of Exile 2 Support socketing under the current tier/category
  model.
- Excludes: engraving an Uncut Support; passive-tree allocation; free global
  modifiers that affect every Skill.
- Parameters: Skill tags, socket count, Support tags/category, duplicate rule,
  attribute budget and compatibility feedback.
- Evidence: [Path of Exile 2 decomposition](../games/m-r/path-of-exile-2.md).
- Novelty: not assessed.

## CON-397 — Crafting currency requires an eligible item state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each crafting currency can target only items whose base, rarity,
  affix, socket and corruption state satisfies that currency's preconditions,
  and the result cannot exceed the item's legal bounds.
- Includes: ordinary Path of Exile 2 currency crafting eligibility.
- Excludes: item-drop sampling; trade price; a recipe whose ingredients are
  merely exchanged by a vendor.
- Parameters: currency, item class and level, rarity, affix counts, sockets,
  corruption, eligibility and result bounds.
- Evidence: [Path of Exile 2 decomposition](../games/m-r/path-of-exile-2.md).
- Novelty: not assessed.

## CON-398 — One direct-control locus governs a multi-member side

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a side fields a declared number of role-bearing members, but one
  local human authority holds at most one direct-control locus at a time and
  may only transfer that same unique locus to an eligible member; every
  remaining member stays under team AI, and no input creates a second
  simultaneous locus.
- Includes: one human-controlled home side against a CPU away side across the
  eleven-player pitch in EA SPORTS FC 26 Kick Off; one local human switching
  among the five on-court players in NBA 2K26's scoped exhibition.
- Excludes: simultaneous direct control of every member; two local humans
  sharing one side; commanding a squad through indirect orders; bench or
  persistent roster size as a gene; avatar-only club modes; roster and
  transfer-market construction; the non-controlled team AI itself.
- Parameters: side size and sport, roster, formation or on-court unit, active
  member, switching eligibility and input, transfer target, rejection, keeper
  or specialist state and control side.
- Evidence: [EA SPORTS FC 26 decomposition](../games/a-f/ea-sports-fc-26.md).
- Additional support: [NBA 2K26 decomposition](../games/m-r/nba-2k26.md), for a
  five-player on-court side sharing the same unique control locus.
- Novelty: first isolated for `GAME-0163`; generalised by
  [`TAXONOMY_CHANGE_019`](../../research/taxonomy-changes/TAXONOMY_CHANGE_019.md)
  — the boundary is the uniqueness and transfer of one control locus over a
  multi-member side, and the side's size is a parameter.

## CON-399 — Football play is bounded by field, goal and restart geometry

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: ordinary live play occurs within the marked field; a whole-ball
  crossing of a touchline or goal line stops that phase and determines the
  legal throw-in, goal-kick, corner or goal outcome from crossing location and
  last touch.
- Includes: scoped EA SPORTS FC 26 and Football Manager 26 stadium fields.
- Excludes: a ball merely touching a line; an invisible arena wall that keeps
  every ball live; Rush-specific field geometry.
- Parameters: field dimensions, line, crossing point, last touch, goal frame
  and restart placement.
- Evidence: [EA SPORTS FC 26 decomposition](../games/a-f/ea-sports-fc-26.md)
  and [Football Manager 26 decomposition](../games/a-f/football-manager-26.md).
- Novelty: first isolated for `GAME-0163`.

## CON-400 — Offside restricts eligible attacking involvement

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an attacker in an offside position when a teammate plays the ball
  may not become actively involved before the phase is reset by the rules.
- Includes: interfering with play or an opponent in the scoped match.
- Excludes: being level with the second-last opponent; direct receipt from a
  goal kick, throw-in or corner; tactical formation preference.
- Parameters: ball position, second-last opponent, body parts, pass instant,
  active involvement and restart exception.
- Evidence: [EA SPORTS FC 26 decomposition](../games/a-f/ea-sports-fc-26.md)
  and [Football Manager 26 decomposition](../games/a-f/football-manager-26.md).
- Novelty: first isolated for `GAME-0163`.

## CON-401 — Player contact is bounded by football offence rules

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a possession challenge is legal only while its contact and
  manner remain within football law; an offence can surrender a free kick or
  penalty and can add a caution or dismissal.
- Includes: mistimed standing and sliding tackles, handball configuration and
  professional fouls in EA SPORTS FC 26.
- Excludes: health-based combat damage; tactical pressure without illegal
  contact; post-match suspensions outside the scope.
- Parameters: contact, force, ball timing, location, advantage, sanction and
  handball setting.
- Evidence: [EA SPORTS FC 26 decomposition](../games/a-f/ea-sports-fc-26.md)
  and [Football Manager 26 decomposition](../games/a-f/football-manager-26.md).
- Novelty: first isolated for `GAME-0163`.

## CON-402 — Combat-room exits require finite hostile clearance

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: after an authored combat area is entered or deliberately
  triggered, its declared route exits remain closed until every required
  current hostile and finite reinforcement is defeated.
- Includes: ordinary combat-room door locks in base The Binding of Isaac:
  Rebirth; the mandatory Marsh-Hopper hall in Serious Sam HD: The First
  Encounter; the first Gore Nest lockdown in DOOM (2016).
- Excludes: permanently locked key doors; leaving an already cleared room;
  survival against an endless spawn stream.
- Parameters: room, required set, reinforcement closure, door set, clear state
  and escape exceptions.
- Evidence: [The Binding of Isaac: Rebirth decomposition](../games/s-z/the-binding-of-isaac-rebirth.md).
- Additional support: [Serious Sam HD: The First Encounter decomposition](../games/s-z/serious-sam-hd-the-first-encounter.md)
  and [DOOM (2016) decomposition](../games/a-f/doom-2016.md).
- Additional support: [Halo 3 decomposition](../games/g-l/halo-3.md),
  for route and extraction gates held by required finite hostile groups.
- Additional support: [Super Metroid decomposition](../games/s-z/super-metroid.md),
  for the Bomb Torizo room's grey door remaining unavailable until the finite
  guardian encounter is cleared.
- Novelty: first isolated for `GAME-0164`.

## CON-428 — Only one current supplied contract may be active

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: accepting a currently offered employer job commits its supplied
  truck and cargo to the single active-job slot; another offer cannot coexist in
  that slot before settlement or abandonment.
- Includes: one Euro Truck Simulator 2 Quick Job.
- Excludes: comparing several unaccepted offers; queued autonomous-driver jobs;
  carrying several unrelated quests without a shared vehicle.
- Parameters: offer eligibility, active-job slot, supplied vehicle, acceptance,
  settlement and abandonment.
- Evidence: [Euro Truck Simulator 2 decomposition](../games/a-f/euro-truck-simulator-2.md).
- Novelty: first isolated for `GAME-0169`; earlier job constraints do not bind
  direct vehicle supply and one active commercial load.

## CON-429 — Road rules constrain legal vehicle movement

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the current road's direction, signal state, local regulation and
  posted limit determine which physically possible vehicle movement is legal
  and therefore free of an eligible traffic-offence penalty.
- Includes: Euro Truck Simulator 2 lane direction, traffic lights and speed limits.
- Excludes: collision geometry that makes movement physically impossible;
  informal civilian reactions; a race track boundary with no legal tariff.
- Parameters: jurisdiction, lane direction, signal, stop line, road class,
  posted limit, tolerance, vehicle state and detected offence.
- Evidence: [Euro Truck Simulator 2 decomposition](../games/a-f/euro-truck-simulator-2.md).
- Novelty: first isolated for `GAME-0169`; it distinguishes legal compliance
  from physical traversability inside direct driving.

## CON-430 — Ten driving hours require nine consecutive rest hours

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: with the mandatory-break rule enabled, no more than ten driving
  hours are legal before the driver must complete at least nine consecutive
  rest hours to reset that allowance.
- Includes: Euro Truck Simulator 2 update 1.60 Mandatory Break.
- Excludes: the separately depleting Rest State; an optional short pause; the
  American Truck Simulator fourteen/ten-hour rule.
- Parameters: enabled state, driving limit, remaining allowance, consecutive
  rest minimum, warning, violation and reset.
- Evidence: [Euro Truck Simulator 2 decomposition](../games/a-f/euro-truck-simulator-2.md).
- Novelty: first isolated for `GAME-0169`; prior fatigue rules do not impose
  this separate recoverable legal-hours ratio on a live job.

## CON-431 — Deadline and retained cargo condition bound delivery evaluation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: one delivery is evaluated against its declared completion window
  and the retained truck, trailer and cargo condition rather than merely by
  reaching the destination coordinate.
- Includes: Euro Truck Simulator 2 Quick Job time and damage evaluation.
- Excludes: a traffic fine already debited during travel; owned-truck repair
  after the job; cargo identity with no condition state.
- Parameters: deadline, completion time, overtime, truck damage, trailer damage,
  cargo damage, tolerance and evaluation band.
- Evidence: [Euro Truck Simulator 2 decomposition](../games/a-f/euro-truck-simulator-2.md).
- Novelty: first isolated for `GAME-0169`; earlier delivery constraints do not
  jointly retain articulated load condition and a job deadline.

## CON-432 — Manual trailer delivery requires a valid bay pose

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: when a non-skipped parking treatment is chosen, delivery may
  validate only while the declared trailer occupies the assigned bay within its
  tolerated pose and is eligible for detachment.
- Includes: standard and easier Euro Truck Simulator 2 depot drop-off bays.
- Excludes: the automatic-parking/skip treatment; stopping the tractor without
  its trailer; arbitrary free-roam parking.
- Parameters: bay geometry, trailer footprint, position tolerance, orientation
  tolerance, coupling state, detachment and validation feedback.
- Evidence: [Euro Truck Simulator 2 decomposition](../games/a-f/euro-truck-simulator-2.md).
- Novelty: first isolated for `GAME-0169`; prior spatial receivers do not test a
  directly reversed articulated trailer as a contract-closing condition.

## CON-433 — An anomaly route requires a safe phase or accepted exposure

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: crossing an anomalous field safely requires a route outside active
  trigger volumes or movement through the bounded discharged interval produced
  by a probe.
- Includes: bolt-tested hazards in the S.T.A.L.K.E.R. 2 opening.
- Excludes: an impassable wall; a hazard permanently removed after one trigger;
  ordinary hostile line of fire.
- Parameters: field, route, trigger volume, active phase, discharge interval,
  recovery and tolerated exposure.
- Evidence: [S.T.A.L.K.E.R. 2 decomposition](../games/s-z/stalker-2-heart-of-chornobyl.md).
- Novelty: first isolated for `GAME-0170`; legality depends on a temporary
  environmental phase created by an expendable-free probe.

## CON-434 — Artifact acquisition requires detector range and physical reach

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an anomalous-field artifact cannot be taken until a compatible
  active detector brings the player inside manifestation range and the revealed
  object is physically reachable.
- Includes: Echo Detector acquisition of the Mold artifact.
- Excludes: ordinary visible loot; known map coordinates without an active
  detector; equipping an artifact already in inventory.
- Parameters: detector compatibility, active state, signal range, critical
  range, artifact position, manifestation and pickup reach.
- Evidence: [S.T.A.L.K.E.R. 2 decomposition](../games/s-z/stalker-2-heart-of-chornobyl.md).
- Novelty: first isolated for `GAME-0170`; localisation is a mechanical
  prerequisite for object existence in the player's visible pickup state.

## CON-435 — Survival thresholds restrict movement and continued action

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: bleeding, radiation, hunger, depleted stamina or excessive carried
  weight progressively restrict recovery and locomotion, and lethal body state
  ends the current attempt unless a prior save is restored.
- Includes: Lesser Zone survival and inventory-overload thresholds.
- Excludes: a fixed mission timer; weapon ammunition; reputation-gated dialogue.
- Parameters: status, threshold, movement penalty, stamina regeneration, health
  loss, treatment requirement and lethal boundary.
- Evidence: [S.T.A.L.K.E.R. 2 decomposition](../games/s-z/stalker-2-heart-of-chornobyl.md).
- Novelty: first isolated for `GAME-0170`; it makes radiation and inventory load
  co-govern the same live traversal capacity.

## CON-436 — Artifact loadout requires armour slots and radiation tolerance

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an artifact effect is active only while the item occupies an
  available compatible armour container, and its radiation must be tolerated or
  offset by the current protection and other effects.
- Includes: choosing whether to equip a scoped artifact after collection.
- Excludes: carrying an artifact only for sale; ordinary weapon slots; detector
  compatibility during acquisition.
- Parameters: armour, container count, artifact, slot, effect, radiation,
  protection, stacking and removal.
- Evidence: [S.T.A.L.K.E.R. 2 decomposition](../games/s-z/stalker-2-heart-of-chornobyl.md).
- Novelty: first isolated for `GAME-0170`; one item simultaneously consumes a
  wearable slot and creates a persistent risk-benefit budget.

## CON-425 — Mod installation obeys compatibility, capacity and polarity drain

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a Mod may remain installed only on a compatible equipment item,
  in an eligible slot, and while the polarity-adjusted sum of all installed
  drain does not exceed that item's current capacity.
- Includes: starter Warframe and weapon upgrades during Vor's Prize.
- Excludes: acquiring Mods; cosmetic slots; applying an effect without capacity
  cost; account-wide inventory limits.
- Parameters: item class, Mod compatibility, slot, polarities, base drain,
  adjusted drain, total capacity and rejection feedback.
- Evidence: [Warframe decomposition](../games/s-z/warframe.md).
- Novelty: first isolated for `GAME-0168`; earlier slot limits do not combine
  type compatibility with a polarity-adjusted shared budget.

## CON-426 — Mission objective completion gates extraction settlement

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the extraction endpoint may settle the mission only after the
  current mandatory objective has reached its declared completed state and the
  player reaches the active extraction region.
- Includes: mandatory Vor's Prize mission objectives followed by extraction.
- Excludes: leaving through an arbitrary door; optional pickups; returning to
  the Orbiter by aborting without ordinary reward settlement.
- Parameters: mission type, objective state, extraction activation, player
  presence, settlement eligibility and failure state.
- Evidence: [Warframe decomposition](../games/s-z/warframe.md).
- Novelty: first isolated for `GAME-0168`; earlier exits are not uniformly
  coupled to a procedurally assembled mission objective and persistent rewards.

## CON-427 — Self-revival consumes bounded per-mission stock

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: after health reaches zero and the downed state is not rescued,
  self-revival may resume play only while a finite mission revive remains;
  using it subtracts one, and the stock restores after returning to the ship.
- Includes: the four ordinary self-revives described by Warframe's official
  quick-start guide.
- Excludes: shield regeneration before health depletion; teammate revival;
  unlimited checkpoint respawns.
- Parameters: health, downed timer, teammate state, revive stock, consumption,
  restored stock and mission boundary.
- Evidence: [Warframe decomposition](../games/s-z/warframe.md).
- Novelty: first isolated for `GAME-0168`; prior life constraints do not reset a
  bounded self-revive stock specifically at the persistent hub boundary.

## CON-405 — Horse authority requires a reachable owned saddle state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: calling, mounting, cargo access and primary-horse replacement are
  legal only for a compatible living horse whose ownership, saddle, proximity,
  bond and current mission state permit that interaction.
- Includes: Arthur's primary and temporary horse rules during scoped Chapter 2.
- Excludes: entering an unowned wagon seat; summoning a spectral mount without
  persistent saddle ownership; remote stable management.
- Parameters: horse identity, ownership, saddle, primary or temporary role,
  distance, bond, health, fear, mission permission and cargo access.
- Evidence: [Red Dead Redemption 2 decomposition](../games/m-r/red-dead-redemption-2.md).
- Novelty: first isolated for `GAME-0165`.

## CON-406 — Field weapon access is split between body and saddle capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: sidearms remain on the protagonist while long guns and selected
  alternate equipment are available only within the current bounded loadout or
  while the saddled horse is close enough for transfer.
- Includes: Chapter 2 weapon-wheel and horse-weapon access in Red Dead
  Redemption 2 Story Mode.
- Excludes: one unlimited weapon catalogue accessible everywhere; magazine
  capacity; cosmetic holster selection.
- Parameters: slot class, body loadout, saddle storage, horse proximity,
  mission lock, equipped weapon and transfer.
- Evidence: [Red Dead Redemption 2 decomposition](../games/m-r/red-dead-redemption-2.md).
- Novelty: first isolated for `GAME-0165`.

## CON-407 — Firearm cleaning requires owned condition and available oil

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: personal field cleaning is legal only for an owned inspectable
  firearm below full condition while at least one unit of gun oil is carried
  and the current interaction state allows maintenance.
- Includes: cleaning an eligible Chapter 2 firearm away from a gunsmith.
- Excludes: buying a gunsmith service; reloading ammunition; passive condition
  recovery; maintaining a weapon not currently owned.
- Parameters: ownership, weapon class, condition, oil count, posture, hostile
  interruption and resulting condition.
- Evidence: [Red Dead Redemption 2 decomposition](../games/m-r/red-dead-redemption-2.md).
- Novelty: first isolated for `GAME-0165`.

## CON-408 — Core and outer-meter state bound sustained performance

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: sustained exertion, Dead Eye duration, damage tolerance and
  recovery remain useful only while their outer meter and supporting core
  permit the requested intensity; depletion applies the declared limit.
- Includes: Arthur and horse health, stamina and Dead Eye resource gates in
  scoped Chapter 2.
- Excludes: a fixed cooldown; ammunition capacity; a health bar with no
  separately maintained core.
- Parameters: resource, core, outer meter, requested action, drain, recovery,
  depleted penalty and consumable modifier.
- Evidence: [Red Dead Redemption 2 decomposition](../games/m-r/red-dead-redemption-2.md).
- Novelty: first isolated for `GAME-0165`.

## CON-409 — Camp ledger spending requires unlocks and shared funds

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a camp restock or upgrade can be purchased only after the ledger
  is unlocked, its authored predecessor conditions are met and the shared camp
  balance covers the displayed price.
- Includes: Horseshoe Overlook supply, lodging, leather-tool and service
  purchases available during Chapter 2.
- Excludes: donating value into the camp; Arthur's personal shop balance;
  cosmetic Red Dead Online camp upgrades.
- Parameters: ledger unlock, predecessor, offer, shared balance, price, stock
  state, purchased state and edition discount.
- Evidence: [Red Dead Redemption 2 decomposition](../games/m-r/red-dead-redemption-2.md).
- Novelty: first isolated for `GAME-0165`.

## CON-410 — Unit commands obey movement, terrain and control budgets

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a unit may enter only passable reachable hexes while its current
  turn movement and action authority cover terrain, river, embarkation and zone
  of control costs.
- Includes: Roman civilian and combat-unit movement in Civilization VI.
- Excludes: trader route assignment; city production; unrestricted teleportation.
- Parameters: unit, movement, action, origin, destination, terrain, river,
  passability, zone of control and remaining budget.
- Evidence: [Sid Meier's Civilization VI decomposition](../games/s-z/sid-meiers-civilization-vi.md).
- Novelty: first isolated for `GAME-0166`; it joins hex costs and zone of
  control to a refreshable 4X unit-turn budget.

## CON-411 — Hex stacking permits at most one unit of each broad class

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an occupied hex may not end with two combat units or two civilian
  units belonging to the same side, while one compatible member of each class
  may share it under declared rules.
- Includes: a Warrior and Builder sharing one Roman hex.
- Excludes: district/building occupancy; embarked transport visuals; air-unit capacity.
- Parameters: hex, owner, combat occupant, civilian occupant, support class and transfer.
- Evidence: [Sid Meier's Civilization VI decomposition](../games/s-z/sid-meiers-civilization-vi.md).
- Novelty: first isolated for `GAME-0166`.

## CON-412 — City founding requires legal terrain and minimum spacing

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a Settler may found only on an eligible current hex that is not
  occupied or forbidden and lies at least the declared minimum distance from
  every existing City Center.
- Includes: the base-game three-hex city-distance rule in Civilization VI.
- Excludes: capturing a city; placing a district; razing an existing city.
- Parameters: Settler, hex, terrain, occupancy, existing cities, minimum distance and exception.
- Evidence: [Sid Meier's Civilization VI decomposition](../games/s-z/sid-meiers-civilization-vi.md).
- Novelty: first isolated for `GAME-0166`.

## CON-413 — Citizens work only eligible tiles or slots assigned to their city

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: each population member can contribute through at most one legal
  owned tile within the city's work radius or one available specialist slot,
  and a tile cannot be worked simultaneously by two cities.
- Includes: reassigning overlapping Roman territory in Civilization VI.
- Excludes: border ownership itself; unit stacking; automated rival decisions.
- Parameters: citizen, city, radius, tile ownership, overlap, slot capacity and assignment.
- Evidence: [Sid Meier's Civilization VI decomposition](../games/s-z/sid-meiers-civilization-vi.md).
- Novelty: first isolated for `GAME-0166`.

## CON-414 — District capacity and terrain gate placement

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a city may begin a district only when population permits another
  district and a distinct owned hex satisfies that district's terrain,
  occupancy and feature rules.
- Includes: Campus and Industrial Zone placement and flat-land Spaceports.
- Excludes: buildings inside a completed district; City Center founding;
  neighbourhood Loyalty from expansions.
- Parameters: city population, built districts, district class, hex, terrain,
  feature, ownership, occupancy and exceptions.
- Evidence: [Sid Meier's Civilization VI decomposition](../games/s-z/sid-meiers-civilization-vi.md).
- Novelty: first isolated for `GAME-0166`.

## CON-415 — Builder improvements spend finite charges on eligible hexes

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a Builder may create or remove only an unlocked improvement or
  feature valid for its current hex, and a successful build spends one of the
  unit's finite remaining charges.
- Includes: a three-charge base Builder making farms or mines.
- Excludes: city production of a district; military pillaging; reusable worker labour.
- Parameters: Builder, charge count, hex, terrain, feature, resource,
  technology, improvement and remaining charges.
- Evidence: [Sid Meier's Civilization VI decomposition](../games/s-z/sid-meiers-civilization-vi.md).
- Novelty: first isolated for `GAME-0166`.

## CON-416 — Technology and Civic choices obey prerequisite graphs

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a Technology or Civic can receive current empire progress only
  after all of its declared mandatory predecessors are complete or the rules
  expose it as otherwise selectable.
- Includes: Rocketry before Satellites and required Space Race civics.
- Excludes: the boost trigger itself; unit promotion prerequisites; random discovery.
- Parameters: tree, target, predecessors, completion, selectable state and stored progress.
- Evidence: [Sid Meier's Civilization VI decomposition](../games/s-z/sid-meiers-civilization-vi.md).
- Novelty: first isolated for `GAME-0166`.

## CON-417 — Production and purchases require unlocks, capacity and resources

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an owned production site may produce or buy a target only when
  the required technology, facility, resource, population or instance
  capacity and relevant cost are satisfied.
- Includes: producing resource-gated units and Spaceport projects in a city;
  commissioning a colony ship from an eligible owned starbase shipyard.
- Excludes: selecting the next Technology; working a tile; free founding effects.
- Parameters: owner, production site, target, unlock, facility, resource,
  capacity, currency, production cost and purchase price.
- Evidence: [Sid Meier's Civilization VI decomposition](../games/s-z/sid-meiers-civilization-vi.md)
  and [Stellaris decomposition](../games/s-z/stellaris.md).
- Novelty: first isolated for `GAME-0166`; `TAXONOMY_CHANGE_055` later made the
  city a production-site parameter without changing the predicate.

## CON-418 — Policy cards must fit compatible government slots

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: each active policy card occupies one currently empty slot of its
  matching type or a wildcard slot supplied by the adopted government.
- Includes: military, economic and diplomatic cards in base Civilization VI.
- Excludes: choosing a Civic; equipping a unit; policies not yet unlocked.
- Parameters: government, slot type, card type, wildcard, occupancy and unlock.
- Evidence: [Sid Meier's Civilization VI decomposition](../games/s-z/sid-meiers-civilization-vi.md).
- Novelty: first isolated for `GAME-0166`.

## CON-419 — Trade routes require capacity, trader and reachable destination

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a route can begin only while empire route capacity is free, an
  available trader occupies the origin and the destination is within a legal
  path extended by applicable trading posts.
- Includes: domestic and contacted-rival routes in Civilization VI.
- Excludes: diplomatic resource deals; city-state routes disabled by scope;
  manually moving a Builder.
- Parameters: capacity, trader, origin, destination, path range, trading posts and blockage.
- Evidence: [Sid Meier's Civilization VI decomposition](../games/s-z/sid-meiers-civilization-vi.md).
- Novelty: first isolated for `GAME-0166`.

## CON-420 — Diplomatic actions obey contact and treaty timing gates

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a civilization-level deal, formal relationship, declaration or
  peace agreement is legal only when contact, current war/peace state, required
  elapsed turns and other declared diplomatic prerequisites permit it.
- Includes: declarations of friendship, war and negotiated peace in base Civilization VI.
- Excludes: tactical attacks after war begins; city-state envoys; chat messages.
- Parameters: parties, contact, relationship, war state, treaty, elapsed turns,
  prerequisite and legal actions.
- Evidence: [Sid Meier's Civilization VI decomposition](../games/s-z/sid-meiers-civilization-vi.md).
- Novelty: first isolated for `GAME-0166`.

## CON-421 — Science projects obey Spaceport, technology and launch order

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: each base-game Science Victory project may be produced only in a
  city with a Spaceport after its Technology and all earlier declared launch
  milestones are complete; Mars victory requires all three distinct modules.
- Includes: Satellite, Moon Landing, Mars Reactor, Hydroponics and Habitation.
- Excludes: Gathering Storm's Exoplanet Expedition; arbitrary project order;
  victory merely for researching the technologies.
- Parameters: city, Spaceport, technology, predecessor project, module identity,
  completion and rival terminal state.
- Evidence: [Sid Meier's Civilization VI decomposition](../games/s-z/sid-meiers-civilization-vi.md).
- Novelty: first isolated for `GAME-0166`.

## CON-422 — Vertical input eligibility follows avatar mode and support

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the shared vertical control may start a cube jump only when its
  support/buffer rule permits, while ship input remains eligible in flight; no
  mode grants direct horizontal stopping or reversal.
- Includes: supported cube jumps and airborne ship modulation in Stereo Madness.
- Excludes: freely jumping again in mid-air; two-axis flight steering; direct
  selection of a mode portal; horizontal speed as a player choice.
- Parameters: current mode, support contact, buffered hold, airborne state,
  horizontal authority and rejected-input feedback.
- Evidence: [Geometry Dash decomposition](../games/g-l/geometry-dash.md).
- Novelty: first isolated for `GAME-0167`; earlier action gates do not reuse one
  control across support-gated jumping and continuous ship flight.

## CON-423 — Classic Normal Mode has no in-level checkpoint

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a classic Normal Mode completion is valid only as one continuous
  attempt from the authored 0% origin to the finish; no intermediate position
  may become a respawn source inside that attempt.
- Includes: every Stereo Madness Normal Mode retry beginning as the opening cube.
- Excludes: Practice Mode's automatic or manual checkpoints; platformer-mode
  checkpoints; pausing and resuming the same still-live attempt.
- Parameters: mode, origin, finish, checkpoint count, pause policy and retry.
- Evidence: [Geometry Dash decomposition](../games/g-l/geometry-dash.md).
- Novelty: first isolated for `GAME-0167`; existing checkpoint genes restore
  authored or player-made intermediate state rather than forbid it.

## CON-424 — Safe contact depends on current mode and surface normal

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the icon may continue only through contacts allowed by its
  current collision regime: the cube can land on authored support but fails on
  spikes or unsafe block faces, while the ship must clear both floor and ceiling
  obstacles with its complete collision envelope.
- Includes: Stereo Madness cube landings, triple-spike jumps and ship corridors.
- Excludes: decorative background shapes; Ignore Damage/editor testing;
  recoverable health loss; collision-free portal crossing.
- Parameters: avatar mode, collision envelope, surface class, contact normal,
  support tolerance, lethal classes and simultaneous contacts.
- Evidence: [Geometry Dash decomposition](../games/g-l/geometry-dash.md).
- Novelty: first isolated for `GAME-0167`; generic visible-hazard failure does
  not distinguish safe cube support from lethal ship or side contact.

## CON-403 — Typed finite pickups gate room interactions

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a typed key, bomb, gem, coin or comparable finite pickup
  interaction is legal only when the current
  run owns enough of that exact pickup type, and successful use subtracts the
  declared amount for locked access, a placed blast or a priced offer.
- Includes: Rebirth locked doors and chests, bomb placement and Shop purchases;
  Blue Prince locks, gem-priced room plans and coin-priced shop offers.
- Excludes: one interchangeable universal currency; health payment; an active
  item charge that replenishes through room clears.
- Parameters: pickup type, current count, interaction class, cost, eligibility
  and remaining count.
- Evidence: [The Binding of Isaac: Rebirth decomposition](../games/s-z/the-binding-of-isaac-rebirth.md)
  and [Blue Prince decomposition](../games/a-f/blue-prince.md).
- Novelty: first isolated for `GAME-0164`; it couples several non-substitutable
  run resources to distinct room-level decisions.

## CON-404 — Special carried items occupy bounded typed slots

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the current character carries at most a declared small count of
  items in each typed special-item slot class; accepting another member of a
  full typed slot requires leaving or replacing the prior occupant.
- Includes: clean-save Isaac's base-Rebirth special-item slots of one active
  item, one trinket and one pocket card, rune or pill; the two weapon slots
  of the scoped first Prisoners' Quarters run of Dead Cells, where a third
  weapon can be taken only by replacing one held weapon.
- Excludes: unlimited passive collectibles; coin, bomb and key counters; DLC
  items that add or transform slot capacity; bulk or weight capacity beside
  the slots (`CON-284`); a storage upgrade bought after the scoped run.
- Parameters: slot type, capacity, occupant, replacement, drop eligibility
  and character modifiers.
- Evidence: [The Binding of Isaac: Rebirth decomposition](../games/s-z/the-binding-of-isaac-rebirth.md).
- Additional support: [Dead Cells decomposition](../games/a-f/dead-cells.md),
  for the weapon-class pair of slots holding the Rusty Sword and the optional starter bow or shield, where a sampled third weapon forces a keep-or-drop choice; the skill and amulet slot counts are recorded parameters that the packet does not exercise.
- Novelty: first isolated for `GAME-0164`; generalised by
  [`TAXONOMY_CHANGE_042`](../../research/taxonomy-changes/TAXONOMY_CHANGE_042.md)
  so that slot counts and item classes are parameters of the boundary.

## CON-437 — Driving-event entry requires an eligible vehicle and class

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a configured driving event may begin only with a vehicle admitted
  by its current theme, type and performance-class restriction.
- Includes: Forza Horizon 6 opening Festival events limited to C-class cars
  until the first Wristband; Need for Speed Unbound `Shopping Spree` accepting
  the fixed A+ Story starter packet; Need for Speed Payback `The Highway Heist`
  accepting an eligible Race car at the displayed `LV180` boundary.
- Excludes: unrestricted free driving; post-completion Race Customizer rules;
  an event whose fixed vehicle is supplied automatically.
- Parameters: event, car theme, vehicle type, performance class, PI range,
  ownership and override state.
- Evidence: [Forza Horizon 6 decomposition](../games/a-f/forza-horizon-6.md) and
  [Need for Speed Payback decomposition](../games/m-r/need-for-speed-payback.md).
- Novelty: first isolated for `GAME-0171`; earlier vehicle constraints gate
  seats, fuel, cargo or roads rather than race entry by car theme and class.

## CON-438 — Race progress requires ordered checkpoint and lap completion

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a driving-event finish is valid only after the controlled vehicle
  crosses every required checkpoint in sequence and completes the declared lap
  count before the finish line is accepted.
- Includes: Forza Horizon 6 Trail, Circuit, Cross Country, Time Attack and
  Invitational routes; Need for Speed Unbound `Shopping Spree`; Trackmania
  `Summer 2026 - 01` ordered checkpoints and valid Finish trigger; Need for
  Speed Underground's two authored Olympic Square laps before its opening
  Circuit finish settles.
- Excludes: open-world navigation; a single speed-zone measurement; decorative
  gates with no progress authority.
- Parameters: checkpoint order, gate width, direction, lap count, reset policy
  and finish eligibility.
- Evidence: [Forza Horizon 6 decomposition](../games/a-f/forza-horizon-6.md),
  [Trackmania decomposition](../games/s-z/trackmania.md), and
  [Need for Speed Underground decomposition](../games/m-r/need-for-speed-underground.md).
- Additional support: [Forza Horizon 5 decomposition](../games/a-f/forza-horizon-5.md),
  for the required ordered gates and three laps of Horizon Mexico Circuit.
- Additional support: [Mario Kart 8 Deluxe decomposition](../games/m-r/mario-kart-8-deluxe.md),
  for three ordered laps before each Mushroom Cup finish place is accepted.
- Novelty: first isolated for `GAME-0171`; earlier route constraints govern
  networks or escort anchors rather than one directly driven race traversal.

## CON-439 — Driving-event entry requires its current campaign unlock

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an authored driving event can be entered only after the campaign
  has exposed its marker and any required prior introduction, progress band or
  invitation has been retained.
- Includes: Horizon Qualifiers after the Tokyo introduction and the Horizon
  Invitational only after enough Festival Points are earned; Need for Speed
  Payback's Chapter 2 finale after both required predecessor questlines.
- Excludes: choosing among already unlocked events; later Race Customizer
  settings; a hidden future Playlist event.
- Parameters: event, marker, prior gate, progress band, invitation, completion
  and replay state.
- Evidence: [Forza Horizon 6 decomposition](../games/a-f/forza-horizon-6.md) and
  [Need for Speed Payback decomposition](../games/m-r/need-for-speed-payback.md).
- Novelty: first isolated for `GAME-0171`; generic mission gates do not bind a
  map-visible driving-event catalogue to festival campaign state.

## CON-440 — A successor gate requires its accumulated progression threshold

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an authored successor remains unavailable until qualifying
  results have accumulated the declared total in one retained progression
  measure; reaching the threshold makes that successor legal without requiring
  one designated payer to provide the whole amount.
- Includes: the first Horizon Invitational remaining unavailable until the
  required Festival Point total is retained in Forza Horizon 6; the successor
  regions remaining unavailable until the tutorial island's Resistance Point
  threshold is reached in Far Cry 5; the capabilities a Cities: Skylines II
  milestone releases remaining unavailable until the city's accumulated
  progression total reaches that milestone's declared amount.
- Excludes: a successor gated on one named mission, boss, key item or mandatory
  win; a personal-level threshold; a timed gate; a price paid from a spendable
  balance; the later condition that may still be required after access opens.
- Parameters: qualifying activities, contribution values, current total,
  threshold, successor identity and the number of successors opened.
- Evidence: [Forza Horizon 6 decomposition](../games/a-f/forza-horizon-6.md)
  and [Far Cry 5 decomposition](../games/a-f/far-cry-5.md).
- Additional support: [Cities: Skylines II decomposition](../games/a-f/cities-skylines-ii.md),
  for the capabilities a milestone releases staying unavailable until the
  city's accumulated progression total reaches that milestone's declared
  amount.
- Novelty: first isolated for `GAME-0171`; generalised to any declared
  qualifying result, including a tracked-state change, under
  [`TAXONOMY_CHANGE_033`](../../research/taxonomy-changes/TAXONOMY_CHANGE_033.md)
  and
  [`TAXONOMY_CHANGE_050`](../../research/taxonomy-changes/TAXONOMY_CHANGE_050.md).

## CON-441 — First Wristband requires Horizon Invitational completion

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: crossing the Qualifier threshold grants access but does not grant
  Festival membership; the scoped player must complete the Horizon
  Invitational before the first Wristband and its unlocks are retained.
- Includes: the fresh-save Forza Horizon 6 first-Wristband boundary.
- Excludes: later Showcase or Horizon Rush Wristband Events; earning a Stamp;
  merely entering or abandoning the Invitational.
- Parameters: invitation, event start, valid completion, Wristband, reward cars
  and Festival feature unlocks.
- Evidence: [Forza Horizon 6 decomposition](../games/a-f/forza-horizon-6.md).
- Novelty: first isolated for `GAME-0171`; accumulated qualification progress
  and terminal event completion remain two distinct gates.

## CON-442 — Fighting commands require an actionable compatible state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a requested movement, guard, throw or attack can begin only when
  the assigned fighter, control mapping, current pose, recovery and declared
  command prerequisites permit it.
- Includes: Classic-control Ryu commands in the scoped Street Fighter 6 duel.
- Excludes: resource costs handled by Drive or Super constraints; the resulting
  contact; a persistent character-build prerequisite.
- Parameters: fighter, control type, facing, ground/air state, recovery, input
  buffer, command sequence, cancel window and target relation.
- Evidence: [Street Fighter 6 decomposition](../games/s-z/street-fighter-6.md).
- Additional support: [Brawlhalla decomposition](../games/a-f/brawlhalla.md),
  for ground/air, weapon, recovery and dodge state gating one platform-fighter
  command vocabulary.
- Additional support: [TEKKEN 8 decomposition](../games/s-z/tekken-8.md),
  for Arcade Style mapping, pose, recovery, airborne, grounded and downed
  state gating the chosen fighter's commands.
- Additional support: [Battletoads decomposition](../games/a-f/battletoads.md),
  for pose, recovery, held-object and mount state gating the same contextual
  movement, attack, pickup and ride inputs.
- Novelty: first isolated for `GAME-0172`; it binds a character-owned fighting
  command vocabulary to transient live pose and recovery state.

## CON-443 — Shared stage bounds and bodies constrain duel spacing

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: both fighters occupy one bounded side-view arena; horizontal
  stage edges, body push contact, airborne crossing and resulting facing limit
  and transform their relative spacing.
- Includes: the fixed Genbu Temple fight plane in Street Fighter 6 Versus.
- Excludes: free three-dimensional arena traversal; ring-out victory; static
  grid occupancy; a projectile's own collision rule.
- Parameters: stage width, body bounds, push interaction, jump arc, corner,
  crossover and facing update.
- Evidence: [Street Fighter 6 decomposition](../games/s-z/street-fighter-6.md).
- Novelty: first isolated for `GAME-0172`; earlier arenas permit broad spatial
  navigation or objective zones rather than a two-body fighting plane whose
  edges create corner pressure without ring-out.

## CON-444 — Drive techniques require stock and non-Burnout state

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a Drive technique is legal only when the fighter is outside
  Burnout, its current Drive stock can satisfy the technique's cost and its
  combat-state prerequisites permit activation.
- Includes: Drive Impact, Drive Parry, Drive Rush, Drive Reversal and Overdrive
  attacks in Street Fighter 6.
- Excludes: passive Drive recovery; Super Art costs; ordinary guard or movement.
- Parameters: stock, cost, Burnout, fighter state, cancel source and technique.
- Evidence: [Street Fighter 6 decomposition](../games/s-z/street-fighter-6.md).
- Novelty: first isolated for `GAME-0172`; a single resource gates five shared
  offence, defence and mobility families and becomes wholly unavailable when
  exhausted.

## CON-445 — Super Art level requires sufficient current stock

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a requested Super Art may activate only when the current fighter
  has at least the stock required by that art's level and satisfies its normal
  command-state prerequisites.
- Includes: Level 1, 2 and 3 Super Arts against the three-stock Street Fighter 6
  Super Art Gauge.
- Excludes: Drive costs; passive meter gain; character progression; a cooldown-
  based ultimate with no spendable tiered reserve.
- Parameters: current stock, art level, cost, fighter state, command and spend.
- Evidence: [Street Fighter 6 decomposition](../games/s-z/street-fighter-6.md).
- Novelty: first isolated for `GAME-0172`; the explicit stock tier selects
  progressively priced finishers and persists across ordinary round resets.

## CON-446 — Vitality, timer and round wins bound one fighting match

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each round stops when a fighter reaches zero vitality or the
  declared timer expires and is adjudicated; the match ends only when one side
  accumulates the required round-win count.
- Includes: default `99`-second, first-to-two Street Fighter 6 One on One.
- Excludes: tournament games beyond one in-game match; an elimination-respawn
  objective; infinite Training Mode vitality or timer.
- Parameters: starting vitality, timer, KO, time-over comparison, draw policy,
  round markers and required wins.
- Evidence: [Street Fighter 6 decomposition](../games/s-z/street-fighter-6.md).
- Additional support: [TEKKEN 8 decomposition](../games/s-z/tekken-8.md),
  for 60-second rounds stopped at zero health or time-over and a match that
  ends only at the third round win.
- Novelty: first isolated for `GAME-0172`; previous finite-round constraints
  bind team bomb, halftime or score rules rather than repeated resets of one
  fixed fighter pair.

## CON-447 — Drafted room must fit its vacant manor cell and entry edge

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a selected room plan is legal only when its target cell is inside
  the finite manor plan, remains unoccupied and exposes the doorway connection
  required by the addressed entry edge.
- Includes: ordinary Blue Prince room placement on the `5 × 9` manor plan.
- Excludes: judging whether the room is strategically useful; a free-form map
  canvas; movement through an already connected doorway.
- Parameters: grid bounds, target cell, occupancy, entry edge, plan doors,
  position restrictions and eligibility.
- Evidence: [Blue Prince decomposition](../games/a-f/blue-prince.md).
- Novelty: first isolated for `GAME-0173`; prior tile placement genes do not
  constrain a sampled room offer by both vacant cell and addressed doorway.

## CON-448 — Remaining daily steps gate room-to-room traversal

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: traversing from the current room into one connected adjacent room
  is legal only while the player has the required positive daily step amount,
  which the successful traversal reduces.
- Includes: Blue Prince's `50`-step morning and room-transition cost.
- Excludes: real-time movement stamina inside a room; a turn counter that
  advances on every interaction; room-plan gem cost.
- Parameters: current steps, traversal cost, adjacency, current room, target
  room, modifiers and resulting steps.
- Evidence: [Blue Prince decomposition](../games/a-f/blue-prince.md).
- Novelty: first isolated for `GAME-0173`; the resource counts transitions
  across a player-drafted room graph while room inspection remains untimed.

## CON-449 — Preparation and action phases gate role-specific control

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: before the action phase, attackers are restricted to supported
  observation control while defenders may move, fortify and deploy; action
  unlocks attacker bodies and the live combat/objective rules for both roles.
- Includes: Rainbow Six Siege Bomb preparation and action phases.
- Excludes: an ordinary pre-round countdown with no asymmetric actions; a
  cosmetic loading screen.
- Parameters: phase, role, body control, observation authority, deployment,
  timer and transition.
- Evidence: [Rainbow Six Siege decomposition](../games/s-z/tom-clancys-rainbow-six-siege.md).
- Novelty: first isolated for `GAME-0174`; one timed phase grants different
  simultaneous control vocabularies to the two opposing roles.

## CON-450 — Fortification and gadget deployment require eligible surface and stock

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a defensive layer or gadget can be deployed only on a compatible,
  reachable and currently available surface while the responsible personal or
  team stock remains.
- Includes: Rainbow Six Siege reinforcements, barricades and surface-bound
  operator gadgets.
- Excludes: free placement through solid geometry; unlimited decorative props;
  selecting the gadget without deploying it.
- Parameters: role, item, stock, surface, reach, occupancy, orientation,
  placement time and conflict.
- Evidence: [Rainbow Six Siege decomposition](../games/s-z/tom-clancys-rainbow-six-siege.md).
- Novelty: first isolated for `GAME-0174`; a shared round fortification reserve
  and personal gadget stock jointly constrain mutable tactical geometry.

## CON-451 — Observation control requires a live feed and exposes the body

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: remote observation is available only through a surviving,
  accessible device feed; while attention controls that feed, the operator's
  body remains in the live world and can be attacked.
- Includes: Rainbow Six Siege drone and camera observation during live rounds.
- Excludes: pausing the world to inspect a map; omniscient spectator mode;
  direct avatar-centred sight.
- Parameters: device life, ownership, access, feed, body state, world time,
  interruption and exit.
- Evidence: [Rainbow Six Siege decomposition](../games/s-z/tom-clancys-rainbow-six-siege.md).
- Novelty: first isolated for `GAME-0174`; information gain explicitly trades
  embodied attention and safety for a destructible remote viewpoint.

## CON-452 — Lineup, bench and roles require eligible available squad members

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a match assignment is legal only when the selected footballer is
  registered and available, occupies one permitted lineup or bench place and
  is not simultaneously assigned to another slot.
- Includes: Football Manager 26 starting eleven, bench and positional roles.
- Excludes: whether a legal choice is tactically strong; transfers; cosmetic
  squad numbers.
- Parameters: competition registration, availability, injury, suspension,
  lineup capacity, bench capacity, position and duplicate assignment.
- Evidence: [Football Manager 26 decomposition](../games/a-f/football-manager-26.md).
- Novelty: first isolated for `GAME-0175`; it constrains a manager-authored
  autonomous match roster rather than direct-control participants.

## CON-453 — Manager influence is limited to declared plans and interventions

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: during the fixture the player may alter only the supported
  lineup, role, shape and instruction interfaces; footballers and the ball
  remain under the match engine without direct embodied control.
- Includes: Football Manager 26 match management.
- Excludes: EA SPORTS FC direct player switching; scripted cinematics; a coach
  mode that still permits steering a footballer.
- Parameters: permitted interface, confirmation boundary, autonomous agents,
  direct-control locus and match phase.
- Evidence: [Football Manager 26 decomposition](../games/a-f/football-manager-26.md).
- Novelty: first isolated for `GAME-0175`; absence of body control is the
  operational authority boundary that makes observed football a management
  problem rather than a dexterity problem.

## CON-454 — Live substitutions obey bench, availability and competition limits

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a live substitution may use only an eligible named substitute
  and must remain within the competition's replacement and opportunity limits.
- Includes: the 2025/26 Premier League five-substitute, three-opportunity rule
  with half-time excluded from the opportunity count.
- Excludes: tactical role changes without personnel replacement; emergency
  rules outside the scoped fixture; transfer registration.
- Parameters: named bench, eligibility, substitutions used, opportunities
  used, half-time, outgoing player and incoming player.
- Evidence: [Football Manager 26 decomposition](../games/a-f/football-manager-26.md).
- Novelty: first isolated for `GAME-0175`; it binds a manager's live personnel
  interventions to both roster membership and a separate opportunity budget.

## CON-455 — Soldier commands require Action Points and obey terminal-action closure

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a soldier command is legal only if its movement, target, range,
  ammunition and Action Point requirements are satisfied; a declared
  turn-ending command forfeits that soldier's remaining ordinary authority.
- Includes: XCOM 2 movement bands, firing, reloading, grenades, Overwatch and
  objective interaction in Operation Gatecrasher.
- Excludes: whether a legal shot will hit; shared squad resources; commands
  available only in later classes or campaign systems.
- Parameters: soldier, remaining Action Points, command cost, terminal flag,
  reachable cells, target, range, ammunition and ability readiness.
- Evidence: [XCOM 2 decomposition](../games/s-z/xcom-2.md).
- Novelty: first isolated for `GAME-0176`; it joins per-soldier authority to
  spatial and equipment legality inside one interleavable squad phase.

## CON-456 — Enclosed Soccar geometry keeps ordinary contact live

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the standard arena's floor, curved walls, ceiling, goal frames
  and goal planes bound car and ball motion; ordinary wall or corner contact
  remains live rather than creating a football out-of-bounds restart.
- Includes: Rocket League DFH Stadium standard Soccar geometry.
- Excludes: touchline throw-ins, corners and goal kicks; leaving an open-world
  road; an alternate Dropshot or Hoops arena.
- Parameters: floor, wall, curve, ceiling, goal frame, goal plane, collision
  surface and legal play volume.
- Evidence: [Rocket League decomposition](../games/m-r/rocket-league.md).
- Novelty: first isolated for `GAME-0177`; it is the explicit inverse of
  `CON-399`'s whole-ball boundary stoppage.

## CON-457 — Capped reserve and ready pads gate vehicle boost

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: directed boost thrust is legal only while the controlled car has
  positive stored boost, the reserve cannot exceed its cap and a depleted pad
  cannot replenish another car until recharge completes.
- Includes: Rocket League default finite boost and arena pad availability.
- Excludes: unlimited boost mutators; ordinary throttle; a one-use inventory
  item with no spatial refill source.
- Parameters: reserve, cap, spend rate, pad ready state, pickup amount, recharge
  and crossing eligibility.
- Evidence: [Rocket League decomposition](../games/m-r/rocket-league.md).
- Novelty: first isolated for `GAME-0177`; it couples one personal acceleration
  reserve to contested reusable field locations.

## CON-458 — Airborne dodge requires current reset eligibility

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a second jump or directional dodge is available only while the
  car retains the default airborne eligibility or regains it through a legal
  multi-wheel surface or ball contact; later aerial orientation and boost do
  not themselves restore that action.
- Includes: Rocket League default double-jump/dodge window and flip reset from
  touching the ball with at least three wheels.
- Excludes: unlimited-jump or unlimited-dodge mutators; passive mid-air recharge;
  ordinary ground steering.
- Parameters: jump count, elapsed window, wheel contacts, supporting surface,
  ball contact, reset flag and dodge input.
- Evidence: [Rocket League decomposition](../games/m-r/rocket-league.md).
- Novelty: first isolated for `GAME-0177`; a physical contact condition restores
  a vehicle action token during continuous aerial motion.

## CON-459 — Zero-second ball state gates regulation settlement

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: reaching `0:00` does not settle regulation while the live ball
  remains legally airborne; a qualifying ground contact or goal first closes
  that continuation, then score difference ends the match or a tie starts
  sudden-death overtime.
- Includes: Rocket League default Soccar zero-second play.
- Excludes: immediate clock expiry regardless of object state; added-time
  discretion; a fixed overtime duration.
- Parameters: clock, ball height/contact, goal crossing, score, settlement and
  overtime transition.
- Evidence: [Rocket League decomposition](../games/m-r/rocket-league.md).
- Novelty: first isolated for `GAME-0177`; terminal eligibility depends on the
  current physical ball state rather than the clock alone.

## CON-460 — Underwater action is bounded by oxygen and reachable air

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the survivor can continue an underwater excursion only while oxygen remains or a surface, powered habitat or powered vehicle is reachable before suffocation becomes lethal.
- Includes: Subnautica early dives from Lifepod 5 and the return to a powered first habitat.
- Excludes: food and water thresholds; vehicle crush depth; an unlimited breathing mode.
- Parameters: oxygen, capacity, consumption, depth, route distance, air source, travel speed and lethal grace.
- Evidence: [Subnautica decomposition](../games/s-z/subnautica.md).
- Novelty: first isolated for `GAME-0178`; vertical route feasibility depends on a replenishable embodied air budget.

## CON-461 — Blueprint requires its fragment scan threshold

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a fragment-derived recipe remains unavailable until completed scans of its technology class reach the declared required count.
- Includes: three Mobile Vehicle Bay fragments and three Seamoth fragments in Subnautica.
- Excludes: default-known recipes; one data-box unlock; possession of the final item without blueprint knowledge.
- Parameters: blueprint, fragment class, completed scans, required count and unlocked state.
- Evidence: [Subnautica decomposition](../games/s-z/subnautica.md).
- Novelty: first isolated for `GAME-0178`; a recipe gate counts repeated physical observations of matching world technology.

## CON-462 — Crafting requires recipe, ingredients, capacity and station

- Lifecycle: `Merged`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: historical product-specific narrowing of the same crafting legality rule now represented by the parameterised active
  boundary `CON-297`.
- Includes: historical references that used `CON-462` before taxonomy change 025.
- Excludes: new game signatures; use `CON-297` with the scoped ingredient-source,
  station-class and output-capacity parameters.
- Parameters: none; preserved as a lifecycle alias.
- Evidence: [Subnautica decomposition](../games/s-z/subnautica.md).
- Merged into: `CON-297` by
  [`TAXONOMY_CHANGE_025`](../../research/taxonomy-changes/TAXONOMY_CHANGE_025.md).

## CON-463 — Habitat placement and use require legal pressure integrity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an underwater module can complete only at a clear supported pose with required materials, and the connected habitat remains safely usable only while its hull integrity is positive or recoverably repaired.
- Includes: placing a Subnautica I Compartment, Hatch and Solar Panel in shallow water with a positive shared hull value.
- Excludes: free-floating deployables; vehicle crush depth; cosmetic interior decoration.
- Parameters: preview, clearance, support, orientation, depth, material, connected base, integrity and breach state.
- Evidence: [Subnautica decomposition](../games/s-z/subnautica.md).
- Novelty: first isolated for `GAME-0178`; legal construction simultaneously respects geometry and a shared underwater pressure budget.

## CON-464 — Habitat oxygen requires connected available power

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a dry habitat supplies breathable oxygen and runs power-dependent fixtures only while connected generation or stored energy remains available.
- Includes: a shallow Solar Panel powering a Subnautica Seabase oxygen supply.
- Excludes: permanent oxygen in Lifepod 5; Seamoth Power Cell; an unpowered decorative module.
- Parameters: connection, generation, stored energy, load, dry state, oxygen and outage behaviour.
- Evidence: [Subnautica decomposition](../games/s-z/subnautica.md).
- Novelty: first isolated for `GAME-0178`; electrical availability is also a life-support legality condition for the interior.

## CON-465 — Seamoth operation obeys energy and current crush depth

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the submersible can provide controlled motion and oxygen only with usable installed energy, and sustained travel below its current maximum depth incurs pressure damage until it returns or is destroyed.
- Includes: an unmodified Subnautica Seamoth with a Power Cell and 200 m crush depth.
- Excludes: the avatar's standalone oxygen tank; an installed depth upgrade; water depth with no vehicle consequence.
- Parameters: charge, enabled systems, oxygen, current depth, crush depth, warning, damage and destruction.
- Evidence: [Subnautica decomposition](../games/s-z/subnautica.md).
- Novelty: first isolated for `GAME-0178`; one vehicle constraint couples stored energy to a vertically bounded breathable operating envelope.

## CON-466 — Building work requires a legal foundation and assigned villager

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a building foundation may be placed and advanced only when its civilization and Age unlock it, its full footprint is legal, its resource cost is available and at least one owned villager can reach and work it.
- Includes: ordinary Age of Empires II economic, military and defensive building construction.
- Excludes: instant editor placement; city-district adjacency; repair of an already completed structure.
- Parameters: building, Age, prerequisite, footprint, terrain, obstruction, stockpile, villager path and ownership.
- Evidence: [Age of Empires II: Definitive Edition decomposition](../games/a-f/age-of-empires-ii-definitive-edition.md).
- Novelty: first isolated for `GAME-0179`; legal placement, prepaid materials and reachable live-builder work are all mandatory.

## CON-467 — Production and research orders require site, unlock and stockpile

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a unit, structure or technology order can enter only an eligible
  completed owned production site or channel when its prerequisite, resource
  cost and any capacity or busy-state gates are satisfied.
- Includes: Age of Empires II Town Center, military-building and research
  orders; Command & Conquer structure and infantry orders.
- Excludes: immediate shop purchases; a city's single turn-based production; free scenario reinforcements.
- Parameters: site class, production class, order, faction, technology tier,
  prerequisite, cost, population headroom if any, queue length and busy state.
- Evidence: [Age of Empires II: Definitive Edition decomposition](../games/a-f/age-of-empires-ii-definitive-edition.md)
  and [Command & Conquer Remastered Collection decomposition](../games/a-f/command-and-conquer-remastered-collection.md).
- Novelty: first isolated for `GAME-0179` and generalised by
  `TAXONOMY_CHANGE_036`; a produced structure is an order type, not a separate
  legality mechanism.

## CON-468 — Age advancement requires resources and current-Age buildings

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the next Age can be researched at a Town Center only after the civilization owns the required stockpile and the required count of completed eligible buildings from its current Age, including the single-Castle exception for Imperial Age.
- Includes: Feudal, Castle and Imperial Age advancement in Age of Empires II: Definitive Edition.
- Excludes: a character level threshold; one technology prerequisite edge; starting directly in a later Age.
- Parameters: current Age, next Age, food, gold, required buildings, Castle exception, Town Center and research availability.
- Evidence: [Age of Empires II: Definitive Edition decomposition](../games/a-f/age-of-empires-ii-definitive-edition.md).
- Novelty: first isolated for `GAME-0179`; spatial construction and shared stockpiles jointly gate the ordered global era transition.

## CON-469 — Resource work requires source access and compatible drop-off

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a selected economic worker can continue a resource task only while a compatible source remains reachable and a valid owned drop-off building can accept the carried quantity.
- Includes: food, wood, gold and stone gathering in Age of Empires II: Definitive Edition; SCV mineral extraction and Command Center return in original StarCraft.
- Excludes: passive global income; inventory pickup with no return journey; trade-cart gold.
- Parameters: selected worker, source, remaining reserve, reachability, carry amount, drop-off class, ownership and route.
- Evidence: [Age of Empires II: Definitive Edition decomposition](../games/a-f/age-of-empires-ii-definitive-edition.md) and [StarCraft decomposition](../games/s-z/starcraft.md).
- Novelty: first isolated for `GAME-0179`; extraction legality includes both the outbound worker path and an economic return endpoint.

## CON-470 — Group commands obey terrain, range and formation reachability

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: ordered group movement or combat may resolve only through terrain each member can traverse, with legal formation space, target visibility, attack range and minimum-range conditions applied per unit.
- Includes: infantry, archer, cavalry and siege movement and combat in Age of Empires II: Definitive Edition.
- Excludes: hidden opponent strategy; production prerequisites; one direct avatar collision envelope.
- Parameters: terrain, footprint, path, formation, unit class, target, vision, attack range, minimum range and obstruction.
- Evidence: [Age of Empires II: Definitive Edition decomposition](../games/a-f/age-of-empires-ii-definitive-edition.md).
- Novelty: first isolated for `GAME-0179`; heterogeneous group topology and unit-specific firing geometry jointly gate one live command.

## CON-471 — Require corresponding viable systems for a dependent aircraft function

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: for an aircraft function that depends on fuel, engine or
  electrical components, eligibility requires that function’s corresponding
  compatible configuration and available supply; invalid or depleted relevant
  state removes the corresponding function. This does not require every
  circuit for every function or certify the exact dependency graph of the
  scoped SU6 C172.
- Includes: the declared SU6 Cessna 172 fuel/mixture, ignition/start and
  powered-cockpit controls as function-specific eligibility context; generic
  SDK examples are not an identified aircraft configuration or measured
  circuit graph.
- Excludes: a road vehicle's generic fuel reserve; cosmetic switch animation;
  Career maintenance or externally injected component failure; a universal
  all-circuits-on prerequisite; transferring another aircraft’s wiring or a
  starter circuit’s role into a perpetual ignition requirement; authored
  destination completion or native logbook qualification.
- Parameters: fuel quantity, selector, mixture, ignition, engine state, battery,
  alternator, bus, circuit, load and dependent instrument.
- Evidence: [Microsoft Flight Simulator 2024 decomposition](../games/m-r/microsoft-flight-simulator-2024.md).
- Novelty: first isolated for `GAME-0180`; the aircraft's direct-control and
  information surfaces depend on a player-operated fuel/electrical chain.

## CON-472 — Flight and runway operations obey the aerodynamic envelope

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: taxi, takeoff, stable flight, approach and landing remain viable
  only while speed, attitude, lift, load, configuration, terrain clearance,
  runway alignment and remaining distance permit the intended transition.
- Includes: the scoped Microsoft Flight Simulator 2024 Cessna 172 takeoff,
  hand-flown route, approach, flare, touchdown and rollout.
- Excludes: a road-only collision envelope; a scripted aircraft animation;
  weather variation that does not affect the aircraft state.
- Parameters: airspeed, angle of attack, attitude, load, flap, trim, wind,
  altitude, terrain, runway heading, lateral error, descent rate and distance.
- Evidence: [Microsoft Flight Simulator 2024 decomposition](../games/m-r/microsoft-flight-simulator-2024.md).
- Novelty: first isolated for `GAME-0180`; airborne energy and runway geometry
  jointly gate a reversible ground-to-flight-to-ground chain.

## CON-473 — Apply the authored arrival, parking and shutdown acceptance contract

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: within this bounded Free Flight analysis, acceptance requires
  the selected aircraft to arrive safely on the ground at the selected
  destination, stop at parking and shut down the declared propulsion and
  powered cockpit systems without a crash, restart or shortcut. This is the
  authored endpoint constraint, not a demonstrated necessary or sufficient
  condition for every native logbook addition; record verification is a
  separate effect.
- Includes: the authored KTIW taxi-in, parking-brake stop and
  engine/electrical/avionics shutdown sequence of the scoped SU6 C172 attempt;
  actual logbook addition, notification timing and later persistence are
  checked separately, not assumed caused by this sequence.
- Excludes: a touch-and-go, destination overflight, menu exit, Back on Track
  or teleport as substitutes for this authored sequence; Career mission score
  or unrelated profile persistence. These analytical exclusions do not assert
  that the simulator can never create a native entry in such cases.
- Parameters: selected destination, on-ground state, parking region, speed,
  brake, engine, avionics, electrical power, crash state and entry eligibility.
- Evidence: [Microsoft Flight Simulator 2024 decomposition](../games/m-r/microsoft-flight-simulator-2024.md).
- Novelty: first isolated for `GAME-0180`; a non-competitive simulation terminal
  is made explicit by a complete destination systems reversal and durable record.

## CON-474 — Role Queue fixes a one-two-two team composition

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: each five-player team contains exactly one Tank slot, two Damage
  slots and two Support slots, and a matched player may occupy only the role
  committed before matchmaking.
- Includes: ordinary Overwatch 5v5 Role Queue in Quick Play.
- Excludes: Open Queue; temporary 6v6 Flex or Dynamic Queue; selecting a
  different hero inside the already committed role.
- Parameters: team size, roles, slot counts, player commitment and queue type.
- Evidence: [Overwatch decomposition](../games/m-r/overwatch.md).
- Novelty: first isolated for `GAME-0181`; the exact team topology is enforced
  by pre-match queue authority rather than emergent composition.

## CON-475 — Hero selection requires role, uniqueness and spawn authority

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a player may select or swap only to a hero inside the committed
  role, not currently occupied by an ally, and only while the team's legal
  spawn selection state permits the change.
- Includes: Overwatch Role Queue opening selection and same-role counter-swap
  after a team-spawn return.
- Excludes: Marvel Rivals Team-Up partner requirements; open-role switching;
  cosmetic skin selection.
- Parameters: role, hero, allied occupancy, spawn state, current life and
  effective selection time.
- Evidence: [Overwatch decomposition](../games/m-r/overwatch.md).
- Novelty: first isolated for `GAME-0181`; team uniqueness and reversible hero
  identity remain inside a pre-committed role boundary.

## CON-476 — Control terminal progress requires legal objective pressure

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: percentage advances only for the current point owner, and a
  nominal terminal cannot end the round while an eligible opposing hero
  maintains the declared contest or takeover pressure at the active point.
- Includes: ordinary Overwatch Control scoring and overtime contest.
- Excludes: eliminations outside the point; Convergence escort proximity;
  bomb-device overtime or a fixed extension without objective presence.
- Parameters: ownership, percentage, point occupancy, opposing presence,
  contest, takeover, terminal threshold and overtime decay.
- Evidence: [Overwatch decomposition](../games/m-r/overwatch.md).
- Novelty: first isolated for `GAME-0181`; a symmetric ownership score and its
  terminal are both gated by the same live neutral-point pressure.

## CON-477 — One active National Focus obeys its branch gates

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a country may progress only one selected National Focus at a time,
  and the target must satisfy every declared prerequisite, branch exclusion and
  current-country condition.
- Includes: the base-game Italian focus choice in the tutorial.
- Excludes: parallel research slots; a law gated only by political cost; a
  completed focus's passive effect.
- Parameters: focus, active slot, prerequisite set, mutual exclusion, condition,
  cancellation and completion state.
- Evidence: [Hearts of Iron IV decomposition](../games/g-l/hearts-of-iron-iv.md).
- Novelty: first isolated for `GAME-0182`; one national branch channel combines
  graph reachability with exclusive ongoing commitment.

## CON-478 — Research requires a free slot and reachable technology

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a technology can receive national research progress only in an
  available slot after its mandatory prerequisites are complete, with declared
  date and bonus rules modifying rather than bypassing the work.
- Includes: Italian industrial, electronic, land and air research in the scoped
  1936 tutorial.
- Excludes: National Focus selection; building-local research; a technology
  granted outright by an event.
- Parameters: slot, technology, prerequisite, year, ahead-of-time modifier,
  bonus, progress and completion.
- Evidence: [Hearts of Iron IV decomposition](../games/g-l/hearts-of-iron-iv.md).
- Novelty: first isolated for `GAME-0182`; parallel national slots and historical
  timing qualify a persistent technology graph.

## CON-479 — State capacity and civilian factories gate construction

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a national construction entry is legal only in a state with the
  required ownership, building capacity and target-specific conditions, and it
  advances only from currently assignable civilian factory work.
- Includes: infrastructure and factory construction in eligible Italian states.
- Excludes: equipment production; instant event-built structures; worker-based
  foundation construction.
- Parameters: state, ownership, slot or level cap, target, factories, queue,
  modifier, repair and legal progress.
- Evidence: [Hearts of Iron IV decomposition](../games/g-l/hearts-of-iron-iv.md).
- Novelty: first isolated for `GAME-0182`; national mobile work capacity is
  jointly gated by a persistent spatial state container.

## CON-480 — Equipment production requires unlocks, factories and resources

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a military production line can output only an unlocked equipment
  type with assigned operational factories, while missing strategic resources
  reduce its legal effective output.
- Includes: Italian infantry equipment, artillery and aircraft production.
- Excludes: construction of civilian buildings; equipment distribution;
  resources that affect only trade outside the scoped loop.
- Parameters: equipment, technology, factory, assignment cap, resource need,
  satisfaction, efficiency and output penalty.
- Evidence: [Hearts of Iron IV decomposition](../games/g-l/hearts-of-iron-iv.md).
- Novelty: first isolated for `GAME-0182`; portfolio legality, shared factory
  capacity and input shortage jointly bound continuing national output.

## CON-481 — Army plans require legal formation and geography

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a battle plan or manual army order can govern only assigned
  divisions under valid command and must reference reachable provinces, a legal
  hostile border or destination and the current movement/combat state.
- Includes: Italian fronts and offensive lines against Ethiopia.
- Excludes: changing factory allocation; aircraft-region assignment; a purely
  decorative map annotation.
- Parameters: army, commander, division assignment, command limit, frontline,
  destination, adjacency, access, path, control and execution state.
- Evidence: [Hearts of Iron IV decomposition](../games/g-l/hearts-of-iron-iv.md).
- Novelty: first isolated for `GAME-0182`; hierarchical ownership and live
  political geography gate persistent multi-agent instruction fields.

## CON-482 — Rail, hub and local capacity bound division supply

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a division can receive no more supply than the connected capital-
  to-hub route, hub throughput, available transport and local delivery state can
  legally provide against concurrent demand.
- Includes: undersupplied or motorised Italian divisions in East Africa.
- Excludes: equipment stockpile quantity alone; an inventory slot cap; a unit's
  direct movement path.
- Parameters: connected route, bottleneck rail, train, hub, truck, motorisation,
  terrain, weather, demand, delivered supply and penalty.
- Evidence: [Hearts of Iron IV decomposition](../games/g-l/hearts-of-iron-iv.md).
- Novelty: first isolated for `GAME-0182`; nested network and last-mile limits
  directly bound the effectiveness of fielded strategic agents.

## CON-483 — Air missions require viable aircraft, base, range and fuel

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: an air wing can perform a selected mission only with compatible
  operational aircraft at a viable base whose range reaches the region and
  while required fuel and mission conditions remain available.
- Includes: Italian fighter and close-air-support missions over Ethiopia.
- Excludes: aircraft factory output; direct piloting; non-operational stored
  aircraft.
- Parameters: wing, aircraft class, strength, base capacity, region, range,
  coverage, fuel, weather, mission compatibility and efficiency.
- Evidence: [Hearts of Iron IV decomposition](../games/g-l/hearts-of-iron-iv.md).
- Novelty: first isolated for `GAME-0182`; regional agent scheduling is jointly
  bounded by a spatial origin, operational stock and consumable support.

## CON-484 — Surrender threshold gates country capitulation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: ordinary territorial losses do not capitulate a country until
  loss of weighted victory-point control, with applicable modifiers, crosses
  its current surrender threshold; capitulation is separate from any later
  war-level peace settlement.
- Includes: Ethiopian capitulation in the scoped tutorial war.
- Excludes: winning one land battle; occupying an unweighted border province;
  a peace conference, post-war resistance, or assuming one country's
  capitulation necessarily ends a wider war.
- Parameters: country, weighted victory points, controlled share, surrender
  limit, applicable modifiers and surrender progress.
- Evidence: [Hearts of Iron IV decomposition](../games/g-l/hearts-of-iron-iv.md).
- Novelty: first isolated for `GAME-0182`; spatially distributed losses must
  aggregate past a country-specific threshold before that country capitulates.

## CON-485 — Weapon and passive offers obey separate run slot caps

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an ordinary level-up may offer a new item only while its weapon
  or passive class has capacity, and may offer an owned item only below its
  declared maximum level; each offer contains no duplicate option.
- Includes: Vampire Survivors' ordinary six weapon and six passive-item level-up
  capacities under the scoped clean-save run.
- Excludes: stage items that may exceed normal level-up capacity; DLC-specific
  slot exceptions; permanent PowerUp purchases.
- Parameters: weapon slots, passive slots, owned set, item class, item maximum,
  offer uniqueness, eligibility pool and exception.
- Evidence: [Vampire Survivors decomposition](../games/s-z/vampire-survivors.md).
- Novelty: first isolated for `GAME-0183`; two parallel capped build classes
  jointly constrain repeated random drafts during a live survival stage.

## CON-486 — Weapon evolution requires mature base, counterpart and chest

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an ordinary base weapon can evolve only when it has reached its
  required level, its specified passive counterpart is held and the collected
  chest is authorised to award evolutions for the current stage and time.
- Includes: maximum-level Whip plus Hollow Heart and an eligible Mad Forest
  chest producing Bloody Tear.
- Excludes: ordinary weapon levelling; DLC unions and gifts; character-specific
  automatic evolution or all-chest exceptions.
- Parameters: base weapon, required level, passive counterpart, counterpart
  level, chest, stage, minute, eligibility exception and evolved result.
- Evidence: [Vampire Survivors decomposition](../games/s-z/vampire-survivors.md).
- Novelty: first isolated for `GAME-0183`; build maturity and a typed world-drop
  opportunity jointly gate replacement of an automatic weapon.

## CON-487 — Run remains viable only above zero health before the time limit

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the normal survival attempt continues only while the avatar has
  positive health or an eligible revival; reaching zero before the authored
  stage limit fails the attempt, while reaching the limit first satisfies stage
  completion before the terminal Reaper cleanup.
- Includes: a fresh-save Antonio normal Mad Forest run without revival PowerUps.
- Excludes: Endless mode; a multi-node health resource between separate rooms;
  Reaper defeat as a mandatory success condition.
- Parameters: current health, revival count, stage time, time limit, early death,
  completion order and Reaper transition.
- Evidence: [Vampire Survivors decomposition](../games/s-z/vampire-survivors.md).
- Novelty: first isolated for `GAME-0183`; the same health threshold changes
  meaning according to whether the authored survival clock has completed.

## CON-488 — Ground-vehicle fire requires a loaded legal ballistic solution

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a ground-vehicle weapon can release its selected ammunition only
  while ammunition remains, reload has completed and the current gun traverse,
  elevation and line permit that shot; a predicted penetration colour is
  advisory and does not waive the physical impact test.
- Includes: the M2A4 and LVT(A)(1) 37 mm guns and M2A2 heavy machine gun in the
  scoped War Thunder Ground Arcade match; the stock MS-1's finite loaded AP
  fire, gun geometry and uncertain aiming circle in one World of Tanks Standard
  Battle.
- Excludes: temporary aircraft weapons; unlimited abstract attacks; treating a
  green aim indicator as guaranteed penetration.
- Parameters: weapon, ammunition, loaded state, reload time, traverse,
  elevation, line of fire, dispersion, impact prediction and penetration test.
- Evidence: [War Thunder decomposition](../games/s-z/war-thunder.md) and
  [World of Tanks decomposition](../games/s-z/world-of-tanks.md).
- Novelty: first isolated for `GAME-0184`; visible aim assistance predicts a
  later physical armour test while finite ammunition and mechanism state still
  gate release.

## CON-489 — Ground Arcade permits at most three scoped lineup spawns

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the player may commit no more than three ground-vehicle spawns in
  one Arcade battle and, with backups excluded, a vehicle already spawned from
  the fixed lineup is not eligible for another scoped spawn.
- Includes: at most one sortie each from M2A4, LVT(A)(1) and M2A2 in the scoped
  USA Rank I lineup.
- Excludes: temporary aircraft events; universal backups; Ground Assault's
  repeated same-vehicle spawns; Realistic spawn-point economy.
- Parameters: ground spawn cap, lineup, prior use, backup ownership, compatible
  vehicle, remaining selections and exhaustion.
- Evidence: [War Thunder decomposition](../games/s-z/war-thunder.md).
- Novelty: first isolated for `GAME-0184`; the tactical life budget is a short
  sequence of distinct preselected vehicles rather than identical respawns or
  one team's freely addressable deployment network.

## CON-490 — Starter Deck Duel admits only one supplied deck

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: entry to the match requires choosing one unedited deck from the
  event's supplied starter set; the game has no construction or sideboard
  revision boundary.
- Includes: selecting the official 60-card Arcane Aerialists list for the
  scoped MTG Arena Starter Deck Duel match.
- Excludes: Standard deck construction; collection ownership or crafting;
  sideboarding between games; every other event or format.
- Parameters: event, supplied deck set, chosen list, card count, edit lock,
  sideboard availability and match count.
- Evidence: [Magic: The Gathering Arena decomposition](../games/m-r/magic-the-gathering-arena.md).
- Novelty: first isolated for `GAME-0185`; a live player-versus-player card
  match begins from one immutable event-supplied deck rather than a run-built
  or collection-built list.

## CON-491 — Ordinary land play requires the active main phase

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the active player may ordinarily play at most one land during
  their own turn, only in a main phase while the stack is empty and they have
  priority.
- Includes: one ordinary Plains, Island, Tranquil Cove or Temple of
  Enlightenment play per Arcane Aerialists turn.
- Excludes: mana abilities; effects that put lands onto the battlefield;
  casting a spell card; additional land plays created by card text.
- Parameters: active player, turn, land-play count, main phase, stack state,
  priority and rule-modifying effects.
- Evidence: [Magic: The Gathering Arena decomposition](../games/m-r/magic-the-gathering-arena.md).
- Novelty: first isolated for `GAME-0185`; the resource base grows through a
  once-per-turn special action with stricter timing than its later mana use.

## CON-492 — Spell and ability timing follows priority and object type

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a spell or activated ability may be committed only while its
  controller has priority and its card type, current phase, stack state,
  targets and any text-specific timing restrictions permit that action.
- Includes: Arcane Aerialists instants responding in priority windows and
  ordinary creature or sorcery spells requiring the controller's main phase
  and an empty stack.
- Excludes: whether available mana can pay the cost; post-cast effect
  resolution; mana abilities whose activation can occur during payment.
- Parameters: priority, active player, card type, phase, step, stack state,
  target, timing text and exception.
- Evidence: [Magic: The Gathering Arena decomposition](../games/m-r/magic-the-gathering-arena.md).
- Novelty: first isolated for `GAME-0185`; the same held resource can be legal
  in one nested response window and illegal in the adjacent one.

## CON-493 — Attacker declaration obeys readiness and attack restrictions

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an attacking creature must be controlled by the active player,
  be untapped, obey every attack restriction and ordinarily have been under
  that player's control continuously since the turn began unless it has haste.
- Includes: selecting ready Arcane Aerialists creatures during the declare-
  attackers step and tapping the declared attackers.
- Excludes: defender block legality; spell targeting; combat-damage assignment.
- Parameters: controller, active player, tapped state, control duration, haste,
  restriction, requirement, cost and defender.
- Evidence: [Magic: The Gathering Arena decomposition](../games/m-r/magic-the-gathering-arena.md).
- Novelty: first isolated for `GAME-0185`; persistent creature readiness and
  control history jointly bound a simultaneous offensive subset.

## CON-494 — Block assignment obeys readiness and evasion relations

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a blocking creature must be controlled by the defender and
  untapped, and each attacker-blocker relation must satisfy all current evasion,
  restriction, requirement and cost rules.
- Includes: Arcane Aerialists flying creatures blocking attackers with flying,
  while ordinary ground creatures cannot block a flying attacker.
- Excludes: declaring attackers; later damage assignment; destroying a blocker
  after it has legally blocked.
- Parameters: blocker, attacker, controller, tapped state, flying, reach,
  restrictions, requirements, multiplicity and costs.
- Evidence: [Magic: The Gathering Arena decomposition](../games/m-r/magic-the-gathering-arena.md).
- Novelty: first isolated for `GAME-0185`; defensive assignment is a typed
  relation whose legality depends on both endpoints and current keyword state.

## CON-495 — Cleanup reduces the active hand to its maximum size

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: during cleanup, the active player whose hand exceeds the current
  maximum must choose and discard enough cards to reach that limit, normally
  seven.
- Includes: discarding an eighth or later Arcane Aerialists card at the scoped
  turn's cleanup step.
- Excludes: a hard hand capacity that prevents earlier draws; mulligan bottoming;
  discarding as a spell cost.
- Parameters: current hand count, maximum hand size, excess count, chosen cards,
  graveyard destination and modifying effects.
- Evidence: [Magic: The Gathering Arena decomposition](../games/m-r/magic-the-gathering-arena.md).
- Novelty: first isolated for `GAME-0185`; temporary over-capacity is legal
  until a fixed phase boundary forces a player-selected reduction.

## CON-496 — Harvesting requires compatible reach, target and tool state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a world resource can be harvested only when the survivor is within interaction reach and its current source class accepts the chosen bare-hand action or an equipped compatible tool with remaining durability.
- Includes: picking grass or twigs by hand and chopping trees, mining boulders or digging stumps with the corresponding tool in scoped Don't Starve Together.
- Excludes: whether the source has regrown after depletion; combat-target reach; recipe ingredient requirements.
- Parameters: survivor, target, target state, reach, action class, required tool, equipped tool and durability.
- Evidence: [Don't Starve Together decomposition](../games/a-f/dont-starve-together.md).
- Novelty: first isolated for `GAME-0186`; spatial reach, source state and typed tool authority jointly gate the recurrent input economy.

## CON-497 — Darkness survival requires a live local light source

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: during complete darkness a survivor must remain inside an active compatible illumination field or create one in time; otherwise ordinary interaction is suppressed and the darkness attacker can strike.
- Includes: maintaining a Campfire, Fire Pit, Torch or other ordinary scoped light through night.
- Excludes: winter warmth when ambient light remains; Sanity threshold effects; character-specific night vision.
- Parameters: survivor, world phase, ambient light, source, light radius, fuel state, interaction authority, warning and darkness attack.
- Evidence: [Don't Starve Together decomposition](../games/a-f/dont-starve-together.md).
- Novelty: first isolated for `GAME-0186`; continuous local illumination is a hard embodied-action precondition rather than only a visibility aid.

## CON-498 — Science-tier recipes require proximity until personally prototyped

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a survivor may craft a science-tier recipe only while near a station that exposes the required tier, unless that same survivor has already completed its first prototype and retained the recipe knowledge.
- Includes: Science Machine and Alchemy Engine recipe access for each scoped Wilson survivor.
- Excludes: ingredient availability; station placement legality; account-level unlocks; recipes that require no science tier.
- Parameters: survivor, recipe, required tier, nearby station, station state, personal prototype flag and knowledge retention.
- Evidence: [Don't Starve Together decomposition](../games/a-f/dont-starve-together.md).
- Novelty: first isolated for `GAME-0186`; a station gate changes permanently for one actor after successful local use while remaining closed for an uninitiated partner.

## CON-499 — Survival-fixture placement requires compatible clear ground

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a crafted deployable fixture can be committed only when its footprint is positioned on compatible world terrain without a blocking structure, entity or forbidden overlap.
- Includes: finding legal Forest ground for a Fire Pit, Science Machine, Alchemy Engine, Crock Pot or Chest.
- Excludes: paying the recipe ingredients; moving an already placed fixture; arbitrary base-layout optimisation.
- Parameters: fixture, footprint, terrain, obstruction, overlap, range, preview validity and placement position.
- Evidence: [Don't Starve Together decomposition](../games/a-f/dont-starve-together.md).
- Novelty: first isolated for `GAME-0186`; a crafted output remains unusable until its persistent service footprint passes a world-space compatibility test.

## CON-500 — Telltale revival requires a living giver and compatible ghost target

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: revival with a Telltale Heart requires a living survivor who has paid its material and health cost, carries the completed heart and gives it within reach to another player's ghost, which cannot use it on itself.
- Includes: one scoped Wilson crafting a Telltale Heart from Cut Grass and a Spider Gland at a 40-health cost and reviving the partner ghost with the declared maximum-health penalty.
- Excludes: self-revival; Endless-mode portal revival; Touch Stones or other revival items outside the transition trace.
- Parameters: giver life state, crafting materials, health cost, carried heart, ghost identity, reach, item consumption and revival penalty.
- Evidence: [Don't Starve Together decomposition](../games/a-f/dont-starve-together.md).
- Novelty: first isolated for `GAME-0186`; the recovery resource is craftable without science but remains unusable unless cooperation spans two different life states.

## CON-501 — Sanity threshold gates hostile shadow physicality

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a shadow creature may become a physically attacking target for a survivor only after that survivor's sanity falls below the applicable threshold, with full aggression below the lowest threshold.
- Includes: shadow-creature visual stages and hostility below fifteen percent sanity in the scoped Forest world.
- Excludes: ordinary hostile creatures; whether darkness changes sanity; visual distortion with no current mechanical target.
- Parameters: survivor, sanity maximum, current percentage, visibility threshold, physicality threshold, aggression threshold and shadow creature.
- Evidence: [Don't Starve Together decomposition](../games/a-f/dont-starve-together.md).
- Novelty: first isolated for `GAME-0186`; one actor's internal meter determines whether the same perceived entity can enter embodied combat with that actor.

## CON-502 — Class changes require legal team-spawn authority

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: selecting another playable class may change the player's
  controlled body and base kit only through an eligible team-spawn or next-life
  state; the ruleset permits teammates to select duplicate classes.
- Includes: initial and mid-match Team Fortress 2 class selection through the
  current team spawn, including a choice applied on the next legal life.
- Excludes: changing class in open combat; a unique-hero team gate; a required
  role composition; cosmetic or alternate-weapon selection.
- Parameters: player, team, spawn state, living state, current class, next
  class, effect timing and duplicate policy.
- Evidence: [Team Fortress 2 decomposition](../games/s-z/team-fortress-2.md).
- Novelty: first isolated for `GAME-0187`; flexible duplicate composition is
  legal, but embodied class replacement remains bound to spawn authority.

## CON-503 — Duty Support fixes a role-complete preset light party

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: one ordinary Duty Support entry must form a four-member light
  party with exactly one Tank, one Healer and two DPS, while A Realm Reborn
  supplies preset NPCs for every role not occupied by the player.
- Includes: a Gladiator tank entering Sastasha with Eager Conjurer healer,
  Eager Thaumaturge DPS and Eager Lancer DPS.
- Excludes: human Duty Finder composition; Overwatch's one/two/two Role Queue;
  replacing the preset NPCs; an undersized or unrestricted-party run.
- Parameters: party size, player role, required roles, role counts, preset NPCs,
  replacement authority and registration eligibility.
- Evidence: [FINAL FANTASY XIV Online decomposition](../games/a-f/final-fantasy-xiv-online.md).
- Novelty: first isolated for `GAME-0188`; a private instance completes its
  exact cooperative role topology with immutable autonomous participants.

## CON-504 — Duty entry and actions obey minimum level and sync cap

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: registration for Sastasha requires a legal combat class at or above
  the duty minimum, and inside the instance only actions and effective state at
  or below the level-18 sync boundary remain available.
- Includes: a Gladiator at level 18 or above entering Sastasha and using the
  declared level-18-or-lower class and Tank-role kit.
- Excludes: Paladin actions learned at level 30 or above; unrestricted entry;
  permanent removal of learned actions after the instance.
- Parameters: class, actual level, minimum level, sync level, action learn level,
  effective state, admitted action and suppressed action.
- Evidence: [FINAL FANTASY XIV Online decomposition](../games/a-f/final-fantasy-xiv-online.md).
- Novelty: first isolated for `GAME-0188`; entry qualification and temporary
  action legality share a level boundary without rewriting the retained build.

## CON-505 — Sastasha completion must precede the duty limit

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the required final-boss completion can settle the ordinary duty
  successfully only while the instantiated Sastasha 90-minute time allowance
  remains; expiry closes the instance without that completion.
- Includes: one ordinary synced Sastasha Duty Support run.
- Excludes: an individual boss enrage not present in this scope; a survival
  objective satisfied merely by reaching the clock; matchmaking wait time.
- Parameters: instance start, time allowance, remaining time, expiry, final
  objective state, abandon state and duty result.
- Evidence: [FINAL FANTASY XIV Online decomposition](../games/a-f/final-fantasy-xiv-online.md).
- Novelty: first isolated for `GAME-0188`; a generous shared instance horizon
  bounds a recoverable multi-encounter route without itself being the success
  target.

## CON-506 — Focus attacks require accumulated compatible staff state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a Focus-enhanced staff attack resolves only when the current
  stance/input can consume the held point or charge and the attack has not been
  invalidated by insufficient resource, interruption or recovery state.
- Includes: Black Myth: Wukong Chapter 1 Smash-stance heavy and varied attacks
  consuming accumulated Focus.
- Excludes: ordinary light attacks with no Focus cost; spell Mana; hidden enemy
  stagger; experience spent on a skill node.
- Parameters: stance, attack form, Focus stock, point threshold, charge,
  stamina, recovery, interruption and consumed amount.
- Evidence: [Black Myth: Wukong decomposition](../games/a-f/black-myth-wukong.md).
- Novelty: first isolated for `GAME-0189`; a discrete combat meter becomes legal
  only through the matching staff commitment rather than any generic ability.

## CON-507 — Temporary transformation requires acquired ready form state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a temporary replacement combat body may be activated only after
  its form has been acquired, its transformation readiness has recovered and
  the current avatar state permits the transfer.
- Includes: Black Myth: Wukong Red Tides after Guangzhi, subject to its current
  transformation readiness and legal live state.
- Excludes: cosmetic skin selection; an always-available protagonist switch;
  autonomous Spirit use; remaining in the form after its duration expires.
- Parameters: acquisition flag, form, readiness, current body, disabled state,
  duration or Might and return state.
- Evidence: [Black Myth: Wukong decomposition](../games/a-f/black-myth-wukong.md).
- Novelty: first isolated for `GAME-0189`; an earned temporary body is gated by
  both persistent acquisition and renewable live-form readiness.

## CON-508 — Lock torque is bounded by angle tolerance and pick durability

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a lock can advance only while the current pick angle lies within
  the lock's concealed tolerance; torque outside that interval is resisted and
  destroys the finite pick after enough strain.
- Includes: the declared novice prison-cell lock and finite lockpicks in Skyrim
  Special Edition's scoped Helgen escape.
- Excludes: guaranteed opening with a matching key; an unlimited reusable probe;
  a single opaque probability check with no angular input.
- Parameters: lock difficulty, sweet-spot interval, pick angle, allowed travel,
  torque, strain, durability, remaining picks and unlock threshold.
- Evidence: [The Elder Scrolls V: Skyrim Special Edition decomposition](../games/s-z/the-elder-scrolls-v-skyrim-special-edition.md).
- Novelty: first isolated for `GAME-0190`; one hidden geometric tolerance binds
  both partial mechanical feedback and destruction of the probing resource.

## CON-509 — Campaign army routes require movement allowance and reachability

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a campaign army may commit or finish a route only through
  traversable strategic terrain and within its current movement allowance,
  subject to blocking armies, settlement contact and stance restrictions.
- Includes: the Kislev Expedition's scoped movement between Kislev Refuge and
  the Beacon in Total War: WARHAMMER III.
- Excludes: battle-unit pathfinding; unrestricted map teleportation; one fixed
  board step with no replenishing allowance.
- Parameters: army, terrain, route, allowance, stance, obstruction, destination,
  settlement, encounter radius and remaining movement.
- Evidence: [Total War: WARHAMMER III decomposition](../games/s-z/total-war-warhammer-iii.md).
- Novelty: first isolated for `GAME-0191`; strategic reach is paid by a
  per-turn army allowance rather than by per-piece discrete move rules.

## CON-510 — Settlement construction requires legal capacity, prerequisites and cost

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a settlement building may be commissioned only when the
  settlement is owned, compatible slot or daily build capacity is available,
  all chain prerequisites hold and the treasury can pay every declared cost.
- Includes: Kislev Refuge's queued buildings and Heroes III owned-town
  structures under one-building-per-day capacity.
- Excludes: real-time worker access and foundation geometry; city-yield
  production; scripted free upgrades.
- Parameters: owner, settlement tier, slot, chain, prerequisite, treasury,
  cost, queue occupancy and permitted replacement.
- Evidence: [Total War: WARHAMMER III decomposition](../games/s-z/total-war-warhammer-iii.md).
- Novelty: first isolated for `GAME-0191`; a prepaid building-chain choice is
  gated by fixed settlement capacity rather than free spatial placement.

## CON-511 — Pre-battle placement must remain inside the assigned zone

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: before battle starts, each controlled unit formation must fit
  entirely within the side's deployment region, on terrain the unit can occupy
  and without illegal overlap with another committed formation.
- Includes: the Kislev Expedition's deployment in the first scoped Beacon
  battle of Total War: WARHAMMER III.
- Excludes: movement orders after battle starts; off-map reinforcements;
  cosmetic formation diagrams.
- Parameters: side, deployment polygon, unit footprint, terrain, overlap,
  facing, formation width, hidden deployment and start commitment.
- Evidence: [Total War: WARHAMMER III decomposition](../games/s-z/total-war-warhammer-iii.md).
- Novelty: first isolated for `GAME-0191`; a temporary side-owned polygon gates
  the initial geometry of a later real-time battle.

## CON-512 — Disabled Survivors depend on a legal teammate intervention

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an incapacitated, ledge-hanging or hostile-held Survivor cannot
  restore ordinary movement and combat authority by standard self-input; a
  living reachable teammate must complete the compatible revive, pull-up or
  captor-release interaction before bleed-out, continuing harm or separation
  reaches defeat.
- Includes: incapacitation and Special Infected holds in Left 4 Dead 2's scoped
  Single Player Hotel chapter, with stock bots or Coach providing the legal
  intervention.
- Excludes: self-revival from a finite stock; ordinary low health with retained
  movement; a stun that expires automatically; post-death rescue closets.
- Parameters: Survivor state, captor, reach, living rescuer, interaction type,
  duration, interruption, bleed-out, continuing damage and defeat threshold.
- Evidence: [Left 4 Dead 2 decomposition](../games/g-l/left-4-dead-2.md).
- Novelty: first isolated for `GAME-0192`; both health-zero helplessness and an
  enemy-maintained hold impose the same asymmetric teammate authority without
  sharing one resolution rule.

## CON-513 — Chapter transition requires all living Survivors and a closed door

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an ordinary cooperative map transition remains illegal while any
  living Survivor is outside the exit checkpoint or while its terminal door is
  open; only collective occupancy followed by closure can settle the chapter.
- Includes: The Hotel's ground-floor safe room in the scoped Left 4 Dead 2
  Single Player Campaign.
- Excludes: dead Survivors as required occupants; a finale vehicle that may
  depart with fewer survivors; one-player extraction; merely touching the
  checkpoint boundary.
- Parameters: living roster, checkpoint region, per-member occupancy, door
  state, closure authority, completion predicate and next chapter.
- Evidence: [Left 4 Dead 2 decomposition](../games/g-l/left-4-dead-2.md).
- Novelty: first isolated for `GAME-0192`; a positive map terminal is gated by
  the conjunction of every surviving body and a player-controlled physical seal.

## CON-514 — Recruitment requires available stock, payment and force capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a settlement recruit can join a persistent force only while the
  requested stock remains available, the force has a legal empty or compatible
  destination and the player can pay every displayed cost.
- Includes: Tevea's offered Bannerlord troops and Heroes III dwelling creatures.
- Excludes: production-queue resources and population headroom; prisoner
  resistance; a scripted free companion; reinforcement after battle start.
- Parameters: settlement, recruit, offer quantity, denars, price, party limit,
  current roster, selected quantity and rejection reason.
- Evidence: [Mount & Blade II: Bannerlord decomposition](../games/m-r/mount-and-blade-ii-bannerlord.md).
- Novelty: first isolated for `GAME-0194`; local offer stock, money and mobile
  party capacity jointly gate immediate recruitment.

## CON-515 — Field treatment requires compatible machine, fill and state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a powered field implement can produce accepted treatment only
  when its vehicle supplies sufficient power and a compatible hitch, the tool
  is attached and active with remaining admissible material, and the current
  field/crop state permits that treatment.
- Includes: the tractor and solid-fertilizer spreader used on the assigned
  scoped Farming Simulator 25 field.
- Excludes: merely driving over a field; a hand tool with no coupled vehicle;
  cosmetic attachment; applying the wrong material; an autonomous abstract
  production recipe.
- Parameters: vehicle power, hitch, implement, attachment, activation, fill
  type, fill amount, field, crop/growth state and treatment eligibility.
- Evidence: [Farming Simulator 25 decomposition](../games/a-f/farming-simulator-25.md).
- Novelty: first isolated for `GAME-0196`; productive legality joins vehicle,
  powered attachment, consumable and persistent surface state.

## CON-516 — Task settlement requires accepted target coverage

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a bounded surface-treatment task may settle only when its
  accepted treated area reaches the ruleset's threshold on the assigned target;
  passes outside that target, inactive motion and already-counted overlap cannot
  replace the remaining eligible coverage.
- Includes: completion of the scoped Farming Simulator 25 Fertilizing contract;
  settlement of PowerWash Simulator's first Career job after every eligible
  vehicle part reaches its accepted clean threshold.
- Excludes: a fixed route checkpoint order; cargo delivered to a depot; visual
  full coverage without accepted task progress; an open-ended treatment with
  no bounded task settlement.
- Parameters: assigned target and geometry, eligible area, treated area,
  overlap policy, progress value, partial or total completion threshold and
  automatic or collectable settlement.
- Evidence: [Farming Simulator 25 decomposition](../games/a-f/farming-simulator-25.md)
  and [PowerWash Simulator decomposition](../games/m-r/powerwash-simulator.md).
- Novelty: first isolated for `GAME-0196`; one contract closes through accepted
  continuous surface coverage rather than object count, route or kill quota.
- Change note: wording generalised by
  [`TAXONOMY_CHANGE_039`](../../research/taxonomy-changes/TAXONOMY_CHANGE_039.md)
  so field versus object geometry, partial versus total threshold and explicit
  collection versus automatic settlement remain parameters.

## CON-517 — Active food slots require distinct foods and eligible digestion state

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a food can enter the active survival set only if an available
  slot or replaceable digestion state exists and no currently active food has
  the same type; refresh/replacement remains gated by the current food timer.
- Includes: the scoped Valheim three active food slots.
- Excludes: inventory stack capacity; eating any quantity into one hunger bar;
  potion cooldown; choosing an equipment slot.
- Parameters: slot count, food identity, active set, remaining duration,
  flashing/replaceable threshold and refresh rule.
- Evidence: [Valheim decomposition](../games/s-z/valheim.md).
- Novelty: first isolated for `GAME-0197`; capacity and type uniqueness govern
  a temporary stat loadout rather than carried storage.

## CON-518 — Forsaken fixtures require matching trophy state and count

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a Forsaken altar or sacrificial stone accepts an interaction only
  when the carried trophy type, required quantity, addressed boss identity and
  current summon/mount progression state match that fixture.
- Includes: two Deer Trophies at Eikthyr's altar and one Eikthyr Trophy at
  Eikthyr's Sacrificial Stone in the scoped Valheim route.
- Excludes: displaying a trophy at an ordinary item stand; generic held-item
  compatibility without boss/count/progression state; collecting boss loot.
- Parameters: fixture, Forsaken identity, trophy type, quantity, carried state,
  current boss state, mounted state and mismatch feedback.
- Evidence: [Valheim decomposition](../games/s-z/valheim.md).
- Novelty: first isolated for `GAME-0197`; the same trophy vocabulary gates
  both encounter entry and post-defeat power settlement at different fixtures.

## CON-519 — Aerial actions require current recovery eligibility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an aerial jump, Recovery, Exhausted Recovery or dodge can begin
  only while the fighter retains the corresponding count or cooldown state,
  and only the declared ground, wall, hit or elapsed-time transition can
  restore that eligibility.
- Includes: the scoped Brawlhalla off-stage jump, Recovery and dodge gates.
- Excludes: Rocket League vehicle flip reset; passive flight fuel; ordinary
  grounded walking; an attack's hitbox legality after it begins.
- Parameters: action type, current count, cooldown, ground/wall/hit contact,
  elapsed time, wall-slip state, restored flag and attempted input.
- Evidence: [Brawlhalla decomposition](../games/a-f/brawlhalla.md).
- Additional support: [Dead Cells decomposition](../games/a-f/dead-cells.md),
  for the second jump that is spent in the air and returns on landing.
- Novelty: first isolated for `GAME-0198`; several human-scale aerial actions
  use distinct but interacting eligibility gates inside one recoverable
  platform-fighter trajectory.

## CON-520 — Platform and blast zones bound stock survival space

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: fighters may leave and return to the solid platform while inside
  the playable surrounding space, but crossing any declared blast-zone
  boundary converts the current trajectory into a knockout regardless of
  remaining damage tolerance.
- Includes: Small Brawlhaven's platform, walls and surrounding blast zones in
  the scoped Brawlhalla duel.
- Excludes: hard fighting-game corners with no ring-out; a bottomless platform
  hazard that resets one checkpoint; static grid boundaries.
- Parameters: platform geometry, soft/solid surface, wall, playable extent,
  blast zone, fighter position, trajectory and knockout transition.
- Evidence: [Brawlhalla decomposition](../games/a-f/brawlhalla.md).
- Novelty: first isolated for `GAME-0198`; legal off-stage traversal and
  terminal spatial boundaries coexist around the same combat platform.

## CON-521 — Active weapon must belong to the selected Legend's pair

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a fighter may hold at most one active arena weapon, and a claimed
  neutral pickup can resolve only to one of the two weapon classes assigned to
  that fighter's selected Legend; otherwise the fighter remains unarmed.
- Includes: Bödvar's Sword/Hammer pair in the scoped Brawlhalla match.
- Excludes: cosmetic skins; persistent inventory capacity; two simultaneous
  hands; gadgets; selecting one slot from a carried quickbar.
- Parameters: Legend, compatible pair, previous weapon, active weapon, unarmed
  state, pickup alternation, throw/disarm and replacement.
- Evidence: [Brawlhalla decomposition](../games/a-f/brawlhalla.md).
- Novelty: first isolated for `GAME-0198`; shared generic pickups are typed by
  the claimant's fighter identity and produce one active command vocabulary.

## CON-522 — Stocks and clock bound one platform-fighter match

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each participant begins with the declared finite personal stock,
  each blast-zone knockout removes exactly one, and the match must settle at
  stock exhaustion or the configured clock boundary under the current Stock
  rules.
- Includes: three stocks and an eight-minute clock in the scoped Brawlhalla
  Bödvar mirror; the accepted research trace requires final-stock settlement
  before time-over.
- Excludes: health-zero rounds; team-shared reinforcement stock; an unbounded
  Training session; tournament sets beyond one in-game match.
- Parameters: participants, starting stocks, remaining stocks, knockout,
  match clock, time-over adjudication, accepted terminal and restart rule.
- Evidence: [Brawlhalla decomposition](../games/a-f/brawlhalla.md).
- Novelty: first isolated for `GAME-0198`; the same recoverable elimination
  counter both permits repeated returns and becomes the direct duel terminal.

## CON-523 — Garage settlement requires cleared police pursuit

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: exposed street-event earnings cannot become retained while
  police pursuit or search remains active; only escape followed by an eligible
  garage entry permits banking.
- Includes: the mandatory post-`Shopping Spree` LPD escape and Rydell's Rydes
  entry in Need for Speed Unbound.
- Excludes: free garage access with no pursuit; immediate race-result credits;
  paying to remove a wanted level; a loot-extraction zone.
- Parameters: exposed cash, pursuit state, perception, search interval, escape,
  garage, entry eligibility, banked result and bust.
- Evidence: [Need for Speed Unbound decomposition](../games/m-r/need-for-speed-unbound.md).
- Novelty: first isolated for `GAME-0199`; a completed race remains
  economically unsettled until a separate live law-enforcement state is clear.

## CON-524 — Capture and deployment remain inside the active A/D front

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: only objectives and team deployment sources belonging to the
  currently active Attack and Defend front are legal; completing a non-final
  required sector closes its former combat space and requires defender
  fallback before the next authored sector becomes contestable. The final
  sector does not require a fictitious further fallback.
- Includes: Coliseum sector objectives, deployment sources and fallback bounds
  in the scoped Delta Force match.
- Excludes: an open Conquest map where every point remains contestable; a
  shrinking survival ring; a payload route with no team redeployment network.
- Parameters: side, active sector, objective, source, legal combat area,
  fallback warning, closed sector and next-sector activation.
- Evidence: [Delta Force decomposition](../games/a-f/delta-force.md).
- Novelty: first isolated for `GAME-0200`; front legality advances only after a
  whole local objective set is secured.

## CON-525 — Casing and mask state gate overt heist actions

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: casing permits observation and ordinary movement but withholds
  weapons, restraints and criminal fixtures until the player commits the mask;
  completed detection or an overt action then commits the alarm boundary.
- Includes: inspecting the scoped PAYDAY 2 bank in casing, masking up and firing
  the declared unsuppressed AMCAR to force loud play.
- Excludes: unrestricted stealth attacks before a stance change; a cosmetic
  mask; concealment that automatically returns after combat.
- Parameters: casing state, mask state, available actions, concealment,
  forbidden input, overt stimulus and alarm commitment.
- Evidence: [PAYDAY 2 decomposition](../games/m-r/payday-2.md).
- Novelty: first isolated for `GAME-0201`; a one-way embodied commitment
  expands the action surface while exposing the remaining contract to alarm.

## CON-526 — Hostage control requires a compliant body and finite restraint

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a civilian can be restrained or redirected only while alive,
  reachable and compliant, each restraint consumes one available cable tie and
  police access can invalidate continued hostage control through rescue.
- Includes: tying and relocating one compliant Bank Heist civilian.
- Excludes: unlimited abstract hostage tokens; restraining an active hostile by
  ordinary civilian input; controlling a body through walls.
- Parameters: body state, compliance, reach, cable-tie stock, restraint,
  follow eligibility, police access and rescued state.
- Evidence: [PAYDAY 2 decomposition](../games/m-r/payday-2.md).
- Novelty: first isolated for `GAME-0201`; coercive control is jointly bounded
  by consumable restraint and the continuing spatial state of a vulnerable NPC.

## CON-527 — Drill work requires the matching vault fixture and live reach

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: placement, assembly and repair resolve only for a live,
  non-custody heister within interaction reach of the matching vault drill
  anchor; interruption prevents the current interaction channel from completing.
- Includes: placing, starting and repairing the Bank Heist thermal drill.
- Excludes: remote repair; a drill on an arbitrary wall; progress while the
  drill remains jammed; opening by a separately excluded preplanning key.
- Parameters: actor state, fixture, anchor, reach, interaction duration,
  interruption, jam state and opened state.
- Evidence: [PAYDAY 2 decomposition](../games/m-r/payday-2.md).
- Novelty: first isolated for `GAME-0201`; a persistent autonomous objective
  process depends on repeated embodied access to one authored machine anchor.

## CON-528 — Heavy loot has exclusive carriage and spatial deposit rules

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: one heavy loot bag may have at most one carrier, modifies that
  carrier's movement while held, becomes a recoverable world object when thrown
  and counts only after crossing a compatible secure-region boundary.
- Includes: the required Bank Heist: Cash money bag and escape van.
- Excludes: weightless inventory stacks; loose cash; credit from merely opening
  the vault; two simultaneous carriers of one bag.
- Parameters: bag, carrier, exclusive state, movement modifier, throw, collision,
  world recovery, secure region and credit.
- Evidence: [PAYDAY 2 decomposition](../games/m-r/payday-2.md).
- Novelty: first isolated for `GAME-0201`; a valuable objective alternates
  between constrained personal movement and shared spatial routing before credit.

## CON-529 — Mandatory secured loot gates the active heist escape

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the declared escape cannot settle before the contract-specific
  minimum secured-loot count holds, and success requires eligible crew presence
  in the currently active escape region rather than mere objective discovery.
- Includes: one secured money bag followed by escape-zone occupancy in Normal
  Bank Heist: Cash.
- Excludes: optional additional-loot maximisation; aborting from the menu;
  career progression after payout; a cash bundle still carried outside the van.
- Parameters: contract variant, required bag count, secured count, escape
  region, living roster, custody state, occupancy and success.
- Evidence: [PAYDAY 2 decomposition](../games/m-r/payday-2.md).
- Novelty: first isolated for `GAME-0201`; transported objective value and
  embodied departure are conjunctive terminal predicates.

## CON-530 — Preparation spawn must use a legal selectable region

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the controlled hero's first live position must belong to a region
  exposed as selectable on the current map during preparation and satisfy its
  current occupancy or conflict rules before the countdown commits it.
- Includes: Viper Ning's selected Wanchu spawn in Solo BOT Mode.
- Excludes: an aircraft-reachable landing envelope; random respawn after death;
  teleporting during live play.
- Parameters: map, selectable region, occupied state, conflict rule, countdown,
  final selection and first live position.
- Evidence: [NARAKA: BLADEPOINT decomposition](../games/m-r/naraka-bladepoint.md).
- Novelty: first isolated for `GAME-0202`; the map interface directly bounds
  the initial ground position before the live Survival loop begins.

## CON-531 — Melee relation requires compatible timing and weapon state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: common attack, Focus Strike, Clash and Counter outcomes occur
  only when the current weapon, charge class, action recovery and relative
  input windows form one of their declared legal relations.
- Includes: NARAKA: BLADEPOINT Blue Focus, Quick Counter, Clash, disarm and
  Counterstrike eligibility.
- Excludes: passive evasion; arbitrary Counter against an ordinary attack;
  ranged weapon reload; hero ability cooldown.
- Parameters: weapon, attack class, charge, recovery, opponent action, timing
  window, relation, disarm and follow-up authority.
- Evidence: [NARAKA: BLADEPOINT decomposition](../games/m-r/naraka-bladepoint.md).
- Novelty: first isolated for `GAME-0202`; the legal response depends on the
  opponent's live attack class and can change weapon ownership.

## CON-532 — Solo Rebirth requires its one available pre-cutoff allowance

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an eliminated Solo participant may return to live control only
  while the match's single Rebirth remains unused and the current phase has not
  crossed the declared Rebirth cutoff; consumption removes later eligibility.
- Includes: the one Rebirth available in NARAKA: BLADEPOINT Solo BOT Mode.
- Excludes: ally revival; indefinite checkpoint return; a fresh later match;
  final spectating after the allowance is unavailable.
- Parameters: mode, eliminated state, available stock, cutoff, consumption,
  return state and later finality.
- Evidence: [NARAKA: BLADEPOINT decomposition](../games/m-r/naraka-bladepoint.md).
- Novelty: first isolated for `GAME-0202`; a one-use Solo return is also bounded
  by the progressing battle-royale phase.

## CON-533 — Grappling requires carried stock and a valid anchor

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: firing a Grappling Hook can start a pull only while one carried hook
  remains and the aimed terrain or combatant is within the current target,
  range, line and action-state rules.
- Includes: NARAKA: BLADEPOINT terrain traversal, pursuit and disengagement by
  Grappling Hook.
- Excludes: unlimited ability charges; grappling through blocked geometry;
  pulling a remote object into inventory.
- Parameters: hook stock, aim mode, target class, range, line, action lock,
  attachment, consumption and rejection feedback.
- Evidence: [NARAKA: BLADEPOINT decomposition](../games/m-r/naraka-bladepoint.md).
- Novelty: first isolated for `GAME-0202`; the same finite item gates both
  traversal anchoring and combatant-targeted approach.

## CON-534 — Climbing grip requires reach, surface and usable stamina

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: continued climbing attachment is legal only while the hand can
  reach a compatible static or moving surface, body state permits grip and positive usable stamina
  remains to pay the live action cost.
- Includes: PEAK surface grip and ledge transfers; the same legality boundary
  on first-colossus fur and ledges in Shadow of the Colossus.
- Excludes: walkable ground contact; fixed ladder traversal; unlimited wall
  climbing; a rope not within reach.
- Parameters: hand, reach, surface tag, body state, usable stamina, cost,
  attachment and release.
- Evidence: [PEAK decomposition](../games/m-r/peak.md).
- Additional support: [Shadow of the Colossus decomposition](../games/s-z/shadow-of-the-colossus.md),
  for grip legality on a moving hostile body.
- Novelty: first isolated for `GAME-0203`; geometry and a composite survival
  meter jointly gate every free-surface attachment.

## CON-535 — Load and obstruction must leave sufficient climbing capacity

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: carried weight increases activity burden and typed afflictions
  reserve portions of the main stamina bar, so a planned grip sequence is legal
  only within the remaining usable and bonus capacity.
- Includes: PEAK inventory weight, hunger, injury and biome-status obstruction.
- Excludes: a hard inventory slot cap alone; cosmetic encumbrance; fixed health
  damage with no effect on climb capacity.
- Parameters: weight, base stamina, obstruction, bonus stamina, action cost,
  recovery and required route segment.
- Evidence: [PEAK decomposition](../games/m-r/peak.md).
- Novelty: first isolated for `GAME-0203`; what the Scout carries and what has
  harmed them jointly determine whether the next physical route is affordable.

## CON-536 — Climbing-aid deployment requires stock and compatible terrain

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a rope or piton can create support only when its carried use
  remains, the target is reachable and the terrain accepts the aid's attachment
  and clearance rules.
- Includes: PEAK Rope Spool and Piton placement.
- Excludes: arbitrary mid-air creation; deployment through rock; unlimited
  reusable construction; merely dropping the item.
- Parameters: aid, stock, reach, target surface, clearance, attachment,
  consumption and rejection feedback.
- Evidence: [PEAK decomposition](../games/m-r/peak.md).
- Novelty: first isolated for `GAME-0203`; scarce route-editing inventory is
  bounded by the same immediate physical surface problem it is meant to solve.

## CON-537 — Route settlement requires life, terminal presence and a usable signal

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: positive route settlement may begin only while the controlled
  agent is alive inside the declared terminal region, the required route
  progress is complete and a compatible carried signal item is usable there.
- Includes: the standard PEAK solo helicopter terminal; The Long Dark's
  `Hopeless Rescue` Lighthouse terminal after summit Distress Pistol recovery.
- Excludes: arrival without signalling; signalling in an earlier region;
  missing required route progress; a dead agent's result; a combat-only shot.
- Parameters: life state, terminal-region membership, route progress, signal
  possession, load or ignition state, activation and settlement eligibility.
- Evidence: [PEAK decomposition](../games/m-r/peak.md) and
  [The Long Dark decomposition](../games/s-z/the-long-dark.md).
- Novelty: first isolated for `GAME-0203`; survival, place and a retained
  single-use signal are conjunctive predicates for the run's positive terminal.
  The route-neutral generalisation was accepted in
  [`TAXONOMY_CHANGE_051`](../../research/taxonomy-changes/TAXONOMY_CHANGE_051.md).

## CON-538 — Lifestyle focus must be currently available

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a character can activate only a focus exposed within their
  current lifestyle under the rules governing focus selection or switching.
- Includes: Murchad's available Diplomacy focuses in the Crusader Kings III
  tutorial.
- Excludes: spending a perk point; selecting an unavailable lifestyle branch;
  temporary event modifiers.
- Parameters: character, lifestyle, focus roster, current focus and switch
  eligibility.
- Evidence: [Crusader Kings III decomposition](../games/a-f/crusader-kings-iii.md).
- Novelty: first isolated for `GAME-0204`; a person-owned development category
  gates one replaceable persistent stance.

## CON-539 — Political marriage requires eligible partners and acceptance

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an ordinary marriage may settle only when both selected
  characters satisfy current kinship, doctrine, existing-relationship and
  availability rules and the receiving side accepts the disclosed arrangement.
- Includes: Murchad's prompted base-game tutorial marriage.
- Excludes: Grand Wedding requirements; childbirth; romance progress;
  succession after a spouse dies.
- Parameters: candidates, age, kinship, doctrine, current partner, marriage
  type, acceptance score and rejection reason.
- Evidence: [Crusader Kings III decomposition](../games/a-f/crusader-kings-iii.md).
- Novelty: first isolated for `GAME-0204`; a social proposal is jointly gated
  by two character states and a predicted political acceptance result.

## CON-540 — Council office and task require typed eligibility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a council appointment requires a character eligible for the
  selected office, and its active task must be one that office can perform on a
  legal target.
- Includes: the council and tasks exposed in Murchad's tutorial.
- Excludes: generic court employment; a passive ruler skill; a task outside the
  appointed office's authority.
- Parameters: office, candidate, eligibility, task roster, target, current
  assignment and invalid reason.
- Evidence: [Crusader Kings III decomposition](../games/a-f/crusader-kings-iii.md).
- Novelty: first isolated for `GAME-0204`; person, office, operation and target
  form a typed four-part assignment gate.

## CON-541 — War declaration requires a valid casus belli

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: war can be declared only against a legal target through an
  available casus belli whose title, claimant, costs, truce and other displayed
  preconditions remain satisfied.
- Includes: the tutorial's Desmond title relation and declaration.
- Excludes: hostile raiding; an army moving without declared war; a fabricated
  claim not admitted by the scoped route.
- Parameters: attacker, defender, casus belli, title, claimant, cost, truce,
  participants and invalid reason.
- Evidence: [Crusader Kings III decomposition](../games/a-f/crusader-kings-iii.md).
- Novelty: first isolated for `GAME-0204`; military authority begins with an
  inspectable legal relationship rather than spatial reach alone.

## CON-542 — Troop muster and command require available legal state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: troops can gather only from available contributions at a legal
  rally point, and a raised army can accept only reachable map orders permitted
  by current war, terrain, movement and control state.
- Includes: Murchad's levy and men-at-arms muster and Desmond orders.
- Excludes: creating free soldiers; commanding disbanded contributions; direct
  control of individual combatants.
- Parameters: contribution, availability, rally point, gathering, army,
  ownership, war relation, route, terrain and rejection.
- Evidence: [Crusader Kings III decomposition](../games/a-f/crusader-kings-iii.md).
- Novelty: first isolated for `GAME-0204`; a distributed obligation must first
  become a legal spatial formation before it can receive a hostile route.

## CON-543 — Enforce demands requires a valid war-score settlement

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the declared demand may be enforced only while the war remains
  active, the selected settlement is still valid and total war score meets its
  required threshold.
- Includes: enforcing Murchad's won Desmond tutorial war.
- Excludes: white peace at another threshold; surrender by the losing side;
  applying a title transfer without an active war.
- Parameters: active war, war score, required threshold, demand, validity,
  target title and unavailable reason.
- Evidence: [Crusader Kings III decomposition](../games/a-f/crusader-kings-iii.md).
- Novelty: first isolated for `GAME-0204`; heterogeneous war progress becomes
  authority to apply one predeclared legal state transition.

## CON-544 — Admit only the fixed Tutorial loaner packet

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: entry to the named Solo chapter supplies and locks both declared
  card packets; no personal, edited or collection-owned deck can replace them.
- Includes: Master Duel Tutorial chapter `10003` with fixed player and CPU lists.
- Excludes: Starter Deck choice, later Solo loaners, Ranked construction or Side Decks.
- Parameters: chapter, loaner list, opponent list, edit lock, card counts and Extra Decks.
- Evidence: [Yu-Gi-Oh! Master Duel decomposition](../games/s-z/yu-gi-oh-master-duel.md).
- Novelty: first isolated for `GAME-0206`; one specific authored opponent pair,
  rather than a chosen event deck, is the only legal Duel entry.

## CON-545 — Enforce summon allowance, Tributes and materials

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: one ordinary own-turn allowance is shared by Normal Summon and
  Normal Set; high-Level monsters require their Tributes, while each Special
  Summon procedure requires all declared source and material relations.
- Includes: ordinary, Tribute, Synchro, Xyz and Link procedures reachable in
  chapter `10003`.
- Excludes: card text that explicitly grants an exception; deck construction.
- Parameters: allowance, level, Tribute count, procedure, materials, ratings and source.
- Evidence: [Yu-Gi-Oh! Master Duel decomposition](../games/s-z/yu-gi-oh-master-duel.md).
- Novelty: first isolated for `GAME-0206`; one recurring placement allowance
  coexists with unbounded but relation-gated procedure summons.

## CON-546 — Require a compatible open zone and battle position

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a monster, Spell or Trap may enter the field only in a compatible
  open zone and in a face-up/face-down Attack/Defense state legal for that
  action and card type.
- Includes: Monster and Spell/Trap Zones plus legal Summon, Set and Extra Deck placement.
- Excludes: whether the card's effect may activate; later combat comparison.
- Parameters: card type, source, zone class, occupancy, face, position and procedure.
- Evidence: [Yu-Gi-Oh! Master Duel decomposition](../games/s-z/yu-gi-oh-master-duel.md).
- Novelty: first isolated for `GAME-0206`; typed finite occupancy and
  orientation jointly determine whether a card can become public field state.

## CON-547 — Require activation timing, predicate, cost and targets

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a Spell, Trap or monster effect can activate only in its legal
  phase/window when every stated predicate, cost and target is valid; an
  ordinary Trap remains unavailable during the turn it was Set.
- Includes: fixed-packet Spells, Set Traps and monster effects.
- Excludes: response Spell-Speed compatibility; effect resolution after activation.
- Parameters: effect, phase, event, set turn, predicate, cost, target and availability.
- Evidence: [Yu-Gi-Oh! Master Duel decomposition](../games/s-z/yu-gi-oh-master-duel.md).
- Novelty: first isolated for `GAME-0206`; an event-sensitive activation joins
  card text to deliberately delayed concealed field state.

## CON-548 — Require compatible Spell Speed for each Chain response

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a response may become the next Chain Link only at Spell Speed 2
  or higher and never below the immediately preceding link's speed; no new
  response enters once backward resolution begins.
- Includes: Normal/Continuous Traps, Quick-Play Spells, Quick Effects and Counter Traps.
- Excludes: a first Spell Speed 1 activation; MTG priority; simultaneous combat damage.
- Parameters: prior speed, response speed, link, player, window and resolution state.
- Evidence: [Yu-Gi-Oh! Master Duel decomposition](../games/s-z/yu-gi-oh-master-duel.md).
- Novelty: first isolated for `GAME-0206`; typed response speed constrains a
  growing sequence that later closes completely before new authority returns.

## CON-549 — Require an eligible Battle Phase attack and target

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an ordinary attack requires a legal Battle Phase, a face-up
  Attack Position monster whose attack remains unused and a legal opposing
  monster target unless direct attack is permitted; the first player cannot
  conduct a first-turn Battle Phase.
- Includes: each separate chapter `10003` attack.
- Excludes: effect damage, blocker declaration or a simultaneous attacker set.
- Parameters: phase, first-turn rule, attacker, position, attack count, target and direct state.
- Evidence: [Yu-Gi-Oh! Master Duel decomposition](../games/s-z/yu-gi-oh-master-duel.md).
- Novelty: first isolated for `GAME-0206`; per-monster attack history and
  current opposing occupancy gate each sequential combat commitment.

## CON-550 — Complete the current carrier-heist predicate before advancing

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an authored vehicle-heist stage advances only after its current
  wreck quota, carrier catch-up, rear/side approach or delivery predicate is
  satisfied; unrecovered carrier separation or vehicle loss fails the attempt.
- Includes: the ordered two-Enforcer, rear approach, four-Enforcer, before-city
  catch, side approach and airfield-delivery gates in `The Highway Heist`.
- Excludes: race checkpoints that merely validate course order; an optional
  side bet; a player-selected waypoint; decorative camera positioning.
- Parameters: stage, target, quota, accepted wreck, carrier distance, approach
  region, recovery bound, delivery region, failure and next-stage authority.
- Evidence: [Need for Speed Payback decomposition](../games/m-r/need-for-speed-payback.md).
- Novelty: first isolated for `GAME-0208`; heterogeneous contact and spatial
  predicates gate one continuously moving vehicle set-piece sequence.

## CON-551 — Use an eligible shore and capacity for ferry transfer

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: selected units can enter or leave a ferry only when the vessel
  and passengers can reach a compatible shoreline or ramp, the passenger set
  fits remaining capacity and the destination ground can accept the unload.
- Includes: the river crossing in Cossacks 3 `War Ruse — Peace`.
- Excludes: the ferry's water path; naval attack range; automatic spawn aboard
  a transport; an abstract global transfer with no shoreline.
- Parameters: ferry, unit class, passenger count, remaining capacity, shore,
  ramp, path, destination footprint and obstruction.
- Evidence: [Cossacks 3 decomposition](../games/a-f/cossacks-3.md).
- Novelty: first isolated for `GAME-0209`; transport containment is legal only
  at a shared land-water interface with finite passenger room.

## CON-552 — Assemble the taught infantry regiment from its required members

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the instructed infantry formation becomes available only when
  the selected same-type soldiers meet its declared count and a compatible
  officer and drummer are present and reachable in the group.
- Includes: the 36-pikeman regiment with officer and drummer in Cossacks 3
  `War Ruse — Peace`.
- Excludes: arbitrary multi-type selection; formation movement after assembly;
  a visual group with no membership predicate; every formation count outside
  the taught packet.
- Parameters: infantry type, required count, officer, drummer, proximity,
  ownership, selection and unlocked formation class.
- Evidence: [Cossacks 3 decomposition](../games/a-f/cossacks-3.md).
- Novelty: first isolated for `GAME-0209`; exact rank-and-support composition
  gates conversion of loose RTS units into the instructed regiment.

## CON-553 — Match consumption or treatment to item condition and body state

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an intended nutritional, hydration, wound-care or medicinal
  effect is legal and reliable only when the selected item's type, quantity,
  condition, contamination and target body state admit that use; incompatible
  or unsafe inputs may fail or introduce a different harmful state.
- Includes: DayZ clean food and water, disinfected bandages or rags and
  condition-specific medicine during the scoped fresh-spawn life.
- Excludes: generic inventory capacity; an uninterrupted-use duration already
  covered by `CON-286`; exact hidden pathogen progression; blood transfusion
  excluded from the scope.
- Parameters: item, quantity, condition, contamination, target state, wound,
  agent, dose, compatibility, intended effect and harmful alternative.
- Evidence: [DayZ decomposition](../games/a-f/dayz.md).
- Novelty: first isolated for `GAME-0210`; the same apparent resource class can
  help or harm according to retained item safety and the survivor's condition.

## CON-554 — Suspend control while unconscious and exposed

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: while the current survivor is unconscious, ordinary movement,
  inventory, communication and combat actions are unavailable, but the body
  remains present and vulnerable in the live world; control returns only if
  shock recovery completes before lethal death.
- Includes: DayZ shock-based unconsciousness on the declared official server.
- Excludes: permanent death; a paused cutscene; voluntary sleep; a protected
  downed state that requires teammate revival; selecting respawn as the same
  analytical identity.
- Parameters: consciousness, shock, recovery rate, body presence, bleeding,
  incoming damage, action prohibition, recovery and death.
- Evidence: [DayZ decomposition](../games/a-f/dayz.md).
- Novelty: first isolated for `GAME-0210`; the player temporarily loses all
  ordinary authority without removing the body from shared hostile resolution.

## CON-555 — One destroyed tank cannot re-enter the current battle

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: after the player's single assigned tank is destroyed, that tank
  cannot return during the current battle; direct control ends and only the
  eligible postmortem or spectator view remains until the team result settles.
- Includes: one stock MS-1 life in the scoped World of Tanks Standard Battle.
- Excludes: War Thunder lineup replacement; Battlefield redeployment; a garage
  repair after the battle; leaving before the shared result.
- Parameters: assigned tank, destroyed state, re-entry, spectator access,
  remaining allied vehicles and match boundary.
- Evidence: [World of Tanks decomposition](../games/s-z/world-of-tanks.md).
- Novelty: first isolated for `GAME-0211`; personal combat ends irreversibly
  inside a still-running team match without either a later round return or a
  replacement vehicle.

## CON-556 — Remote physics-object manipulation requires an eligible target

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a remote object-manipulation tool or ability may pull, attach,
  hold or launch only a target accepted by its current trace, distance, movable
  physics state, mass, body class, authored flags, player support and clearance
  rules; a rejected target remains in world state and no held relation is
  created.
- Includes: ordinary movable Ravenholm props accepted or rejected by the base
  Half-Life 2 Gravity Gun; loose world props accepted or rejected by the
  acquired telekinetic ability in CONTROL's scoped mission.
- Excludes: the supercharged Gravity Gun's NPC and mass permissions; Portal
  cube carrying with no physcannon trace; recursive relative-scale eligibility;
  whether an already launched prop later damages a hostile; ability-resource
  readiness already represented by `CON-269`.
- Parameters: tool or ability, trace length, line or hull hit, distance,
  physics object, maximum mass, body class, authored flags, world support,
  player ground entity, attachment clearance and rejection feedback.
- Evidence: [Half-Life 2 decomposition](../games/g-l/half-life-2.md) and
  [CONTROL Ultimate Edition decomposition](../games/a-f/control-ultimate-edition.md).
- Novelty: first isolated for `GAME-0212`; one remote manipulation attempt is
  jointly gated by physical type, mass, spatial acquisition and explicit
  authoring permissions rather than generic reach or inventory capacity.

## CON-557 — Taxi-fare credit requires the assigned passenger and destination

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: the current taxi fare can settle only while its assigned
  passenger and service vehicle remain mission-valid and that vehicle reaches
  the fare's named destination arrival area; another location or passenger
  cannot advance the authored chain.
- Includes: each of the five scoped Mafia (2002) `The Running Man` passenger
  deliveries.
- Excludes: type-compatible passengers choosing any matching network stop;
  cargo accepted at a generic depot; reaching a destination after abandoning
  the required vehicle; an unbounded taxi score.
- Parameters: fare index, assigned passenger, taxi, viability, destination,
  arrival area, stop state and settlement flag.
- Evidence: [Mafia (2002) decomposition](../games/m-r/mafia-2002.md).
- Novelty: first isolated for `GAME-0214`; identity, vehicle continuity and one
  authored destination jointly gate each service-stage transition.

## CON-558 — Nail deployment requires available stock and a marked target

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a reusable nail may attach only when that named nail is not
  already deployed and its aimed hit reaches a compatible marked surface,
  switch or mechanism; unmarked geometry and exhausted available stock reject
  the request until a deployed nail is recalled.
- Includes: Cody's yellow-target and bounded-nail eligibility during It Takes
  Two's hammer-and-nails packet.
- Excludes: ordinary firearm ammunition; unrestricted building placement;
  inventory capacity with no world-target predicate; May's hammer fixtures.
- Parameters: nail identity, available set, deployed set, mark class, reach,
  line of travel, compatible target, rejection and recall.
- Evidence: [It Takes Two decomposition](../games/g-l/it-takes-two.md).
- Novelty: first isolated for `GAME-0215`; a finite reusable tool is gated by
  both current world assignment and an authored visual-surface predicate.

## CON-559 — First transfer requires level, quest and class compatibility

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a first class transfer is available only when the persistent
  character has the declared starting class/race eligibility, reaches the
  required level, completes the class-transfer quest and selects one compatible
  offered destination.
- Includes: a non-Ertheia Lineage II Live Human Fighter reaching level 20,
  completing `Path of Destiny - Beginning` and selecting Warrior.
- Excludes: level alone; quest completion below threshold; incompatible class;
  skill-point prerequisites; later paid class changes.
- Parameters: race, starting class, level, quest, completion flag, offered
  destinations, selected destination and rejection reason.
- Evidence: [Lineage II decomposition](../games/g-l/lineage-ii.md).
- Novelty: first isolated for `GAME-0219`; persistent level and one authored
  class quest jointly gate an exclusive identity transition.

## CON-560 — Fortification work requires an authored outline and valid channel

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: battlefield construction or repair is legal only at a currently
  exposed compatible authored outline, within tool reach and while the player
  sustains the required interaction without an interrupting state.
- Includes: Battlefield V toolbox work on Arras trenches, barriers and supply
  stations at their fixed Fortification positions.
- Excludes: placing a structure at arbitrary terrain; spending a finite Siege
  reinforcement panel; repairing a tank; merely seeing the outline.
- Parameters: outline, type, team, reach, tool, posture, progress, interruption,
  existing damage and completion.
- Evidence: [Battlefield V decomposition](../games/a-f/battlefield-v.md).
- Novelty: first isolated for `GAME-0220`; placement is not inventory-bounded
  but still constrained by an authored live-world affordance and channel.

## CON-561 — Reinforcement calls require leader authority, points and target

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a squad Reinforcement can be confirmed only by the current squad
  leader when the shared pool covers its cost, the option is currently
  available and every required target satisfies its spatial and state rules.
- Includes: Battlefield V leader-authorised supply, smoke or strike calls after
  the squad earns sufficient points.
- Excludes: any squad member spending the pool; personal gadget charges; a
  targetless request for a spatial call; spending team tickets.
- Parameters: leader identity, squad, points, cost, option, availability,
  target class, range, obstruction, confirmation and rejection.
- Evidence: [Battlefield V decomposition](../games/a-f/battlefield-v.md).
- Novelty: first isolated for `GAME-0220`; a shared resource remains
  deliberately unusable without one role's current authority and a legal call
  geometry.

## CON-562 — Tutorial-dungeon entry requires quest gate and a supported roster

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the required tutorial dungeon becomes a valid continuation only
  after its authored main-chain gate and admits one to five eligible players,
  with the client supplying autonomous followers for missing combat functions
  rather than allowing an empty or unrelated roster.
- Includes: a solo Alliance Human Warrior entering Darkmaul Citadel after
  `To Darkmaul Citadel` on the full Exile's Reach route.
- Excludes: the Housing Skip; a later free-form dungeon group; FFXIV's exact
  four-member 1/1/2 Duty Support composition; human participants above the
  tutorial limit; entering before the required quest state.
- Parameters: quest flag, player count, character eligibility, dungeon,
  follower requirement, admitted roster, rejection and instance lifetime.
- Evidence: [World of Warcraft decomposition](../games/s-z/world-of-warcraft.md).
- Novelty: first isolated for `GAME-0221`; one authored tutorial gate combines
  variable human occupancy with automatic functional completion of the roster.

## CON-563 — Tutorial admission is faction-gated and closes after one exit

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the bounded tutorial can be entered only by an eligible fresh
  character through the City Guard of its faction's major city; selecting the
  Daeva of Time exit permanently removes that character's re-entry permission,
  whether or not every objective and reward was completed.
- Includes: an Elyos Aion Classic character entering `Boundary of Light and
  Darkness` through Sanctum and losing re-entry after leaving.
- Excludes: a repeatable dungeon lockout; a daily entry counter; a quest-gated
  party roster; an exit that can be undone by loading a checkpoint.
- Parameters: character, freshness flag, faction, City Guard, instance,
  completion state, exit confirmation and retained closed flag.
- Evidence: [Aion Classic decomposition](../games/a-f/aion-classic.md).
- Novelty: first isolated for `GAME-0223`; the same warned exit closes both
  successful completion and every incomplete route for that character.

## CON-564 — Gate new-character tutorial admission by account history

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a newly created character is routed directly into the current
  tutorial unless the same account already has a declared non-beginner
  character, in which case the client may offer an authorised skip branch.
- Includes: fixing a fresh Once Human account with no non-beginner character so
  its new Meta-Human must enter the revamped new-player experience.
- Excludes: a per-character one-use exit; a quest level gate; a server queue;
  choosing to skip on a fresh account; inherited inventory or paid access.
- Parameters: account, existing-character history, non-beginner predicate, new
  character, direct admission, skip authority and selected branch.
- Evidence: [Once Human decomposition](../games/m-r/once-human.md).
- Novelty: first isolated for `GAME-0224`; onboarding legality depends on prior
  account-level character history before any scenario or server is selected.

## CON-565 — Share one finite starfighter power budget

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: engines, laser weapons and shields must share one bounded live
  power budget, so emphasizing any channel necessarily withholds some available
  allocation from at least one other channel until the player reallocates it.
- Includes: the fixed T-65B X-wing in `Form the Vanguard`.
- Excludes: three independent cooldown bars; permanent component points;
  front/rear shield-charge transfer; ammunition shared by two weapons.
- Parameters: total budget, engine allocation, laser allocation, shield
  allocation, balanced distribution, emphasized channel and reallocation.
- Evidence: [STAR WARS: Squadrons decomposition](../games/s-z/star-wars-squadrons.md).
- Novelty: first isolated for `GAME-0225`; three simultaneously active cockpit
  subsystems compete through a reversible zero-sum performance allocation.

## CON-566 — Solo return requires an acquired unused extra life

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a lethal Solo defeat may return to live participation only when
  the participant owns an applicable match-local extra-life source whose one
  allowance remains unused; consuming or lacking that source makes a later
  otherwise identical defeat terminal.
- Includes: Fortnite `v42.00` `1-Up Token` and `Extra Life` Match Override.
- Excludes: teammate revival; ordinary Overshield recharge; a mode-granted
  Rebirth with a phase cutoff; beginning another match after placement.
- Parameters: participant, lethal state, source, ownership, applicability,
  remaining allowance, consumption, return state and terminal fallback.
- Evidence: [Fortnite decomposition](../games/a-f/fortnite.md).
- Novelty: first isolated for `GAME-0227`; Solo continuation depends on a
  previously acquired optional rule state rather than inherent mode stock or
  another participant's rescue authority.

## CON-567 — Keep one cooperative tool with one eligible carrier

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: one cooperative objective tool may have at most one current
  carrier, and reassignment succeeds only through its authored handoff to an
  eligible reachable partner.
- Includes: the single Cell Breach chisel belonging first to Leo and then to
  Vincent after their adjacent-cell handoff in A Way Out.
- Excludes: duplicate role-bound tools; shared abstract currency; unrestricted
  item drops; remote reassignment without partner eligibility.
- Parameters: tool identity, carrier count, partner eligibility, reach or
  adjacency, handoff state and rejection feedback.
- Evidence: [A Way Out decomposition](../games/a-f/a-way-out.md).
- Novelty: first isolated for `GAME-0228`; a unique cooperative tool is both a
  spatial handoff object and the exclusive permission for the next partner's
  work.

## CON-568 — Conceal interruptible work before hostile inspection

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an actor may continue a forbidden contextual work channel only
  outside the inspecting hostile's current observation window; the actor must
  cancel and conceal the exposed operation before inspection or fail the
  current attempt.
- Includes: stopping Cell Breach chisel work and replacing the visible fixture
  state before either prison guard inspects Leo's or Vincent's cell in A Way
  Out.
- Excludes: ordinary cover from weapon fire; a suspicion meter that may decay
  after completed detection; an uninterrupted crafting action with no hostile
  observer; global failure unrelated to the active work state.
- Parameters: work channel, exposure state, observer, inspection route,
  warning window, cancellation duration, concealed state and failure trigger.
- Evidence: [A Way Out decomposition](../games/a-f/a-way-out.md).
- Novelty: first isolated for `GAME-0228`; the legal continuation of a staged
  task depends on interrupting and hiding that task before a moving observer's
  inspection, not merely moving the actor outside a vision cone.

## CON-569 — Technology use requires restored slots and usable charge

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a technology cannot provide its declared function while a
  required damaged slot is incomplete, and a charge-consuming function also
  requires a compatible positive operating reserve.
- Includes: the scoped No Man's Sky Scanner, Analysis Visor, Mining Beam,
  hazard protection, life support, Pulse Engine and Launch Thruster gates.
- Excludes: optional upgrades; a character skill cooldown; building durability;
  a vehicle seat unavailable for ownership reasons.
- Parameters: technology, repair slots, components, damaged state, fuel,
  charge, activation threshold and disabled feedback.
- Evidence: [No Man's Sky decomposition](../games/m-r/no-mans-sky.md).
- Novelty: first isolated for `GAME-0229`; diagnosed repair completion and
  compatible operating charge jointly bound one technology function.

## CON-570 — Survey pulse requires functional scanner and recharge readiness

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: another local survey pulse is legal only while its scanner is
  repaired, enabled and outside the post-activation recharge interval.
- Includes: the Exosuit Scanner repair and cooldown boundary in the scoped No
  Man's Sky opening.
- Excludes: continuous Analysis Visor focus; weapon reload; passive proximity
  markers; a global map reveal with no device readiness state.
- Parameters: scanner, repaired state, enabled state, cooldown duration,
  elapsed recharge, ready feedback and activation request.
- Evidence: [No Man's Sky decomposition](../games/m-r/no-mans-sky.md).
- Novelty: first isolated for `GAME-0229`; the player restores and then paces a
  discrete information-producing device rather than scanning continuously.

## CON-571 — Weapon fire requires heat capacity or completed cooling

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: another weapon discharge is legal only below the heat limit; an
  overheated weapon rejects fire until passive cooling or the declared active-
  cooling resolution returns it to an eligible state.
- Includes: blaster firing and cooling legality in the scoped STAR WARS
  Battlefront II (2017) campaign prologue.
- Excludes: empty magazines; missing reserve ammunition; broken durability;
  ability cooldowns that do not gate the current weapon.
- Parameters: current heat, heat capacity, overheat state, passive threshold,
  active-cooling result, lock duration and fire request.
- Evidence: [STAR WARS Battlefront II (2017) decomposition](../games/s-z/star-wars-battlefront-ii-2017.md).
- Novelty: first isolated for `GAME-0230`; firing permission is restored by a
  thermal state transition rather than inventory transfer.

## CON-572 — Keep initial attribute allocation within one fixed pool and bounds

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: character creation accepts confirmation only when every named
  attribute lies within its allowed range and their increases consume no more
  than the single fixed distributable point total.
- Includes: Fallout 4's seven initial S.P.E.C.I.A.L. attributes, each bounded
  from 1 to 10, with twenty-one points distributed above their base values.
- Excludes: later perk points; class-exclusive ability choice; equipment
  capacity; cosmetic sliders; uncapped point-buy systems.
- Parameters: attributes, minimum, maximum, base total, distributable total,
  selected total, remaining points and confirmation predicate.
- Evidence: [Fallout 4 decomposition](../games/a-f/fallout-4.md).
- Novelty: first isolated for `GAME-0231`; one validation boundary couples all
  starting attributes through a shared finite pool.

## CON-573 — Gate row and group rewards by recorded challenge claims

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an individual tracked reward can be redeemed only after its own
  predicate is recorded complete, and the group reward remains unavailable
  until every mandatory row has been separately redeemed.
- Includes: 7 Days to Die `Basics of Survival` row rewards and the Trader Quest
  group completion reward.
- Excludes: recipe ingredient requirements; an automatically paid quest; an
  optional achievement list; mutually exclusive reward selection after a
  completed contract.
- Parameters: row, predicate, completion flag, redeem flag, mandatory set,
  group readiness, reward and rejected claim.
- Evidence: [7 Days to Die decomposition](../games/0-9/7-days-to-die.md).
- Novelty: first isolated for `GAME-0233`; group eligibility depends on claimed
  member rewards, not only on latent completion of their underlying actions.

## CON-574 — Live attachment swaps require an available compatible category option

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a weapon attachment can be replaced during live control only by
  an option currently exposed for the held weapon and matching the selected
  sight, barrel, ammunition or underbarrel category.
- Includes: legal Battlefield 2042 Plus Menu choices on the current weapon.
- Excludes: an unavailable attachment; a category the weapon does not support;
  changing the weapon itself; a preparation-only loadout edit.
- Parameters: weapon, available set, category, compatibility, current option,
  selected option and rejection feedback.
- Evidence: [Battlefield 2042 decomposition](../games/a-f/battlefield-2042.md).
- Novelty: first isolated for `GAME-0234`; it gates immediate live replacement
  independently of inventory loot or pre-deployment capacity.

## CON-575 — Support-vehicle delivery requires shared availability and legal placement

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a live vehicle request is accepted only when the current map and
  mode admit that option, the team's shared vehicle capacity has room, the
  requester is off cooldown and the selected delivery position is legal.
- Includes: ordinary Battlefield 2042 Conquest call-in requests for available
  ground vehicles.
- Excludes: deployment-screen aircraft; an unavailable or over-capacity
  vehicle; a target outside the supported delivery surface; Portal modifiers.
- Parameters: map, mode, team capacity, option availability, requester
  cooldown, target surface, clearance, accepted request and rejection.
- Evidence: [Battlefield 2042 decomposition](../games/a-f/battlefield-2042.md).
- Novelty: first isolated for `GAME-0234`; shared fleet capacity and local
  placement jointly gate a live support request.

## CON-576 — Sector ownership requires every included control point

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: one team owns a grouped sector only while it owns all control
  points assigned to that sector; owning fewer points may preserve footholds
  but cannot satisfy complete sector control.
- Includes: multi-flag Battlefield 2042 Conquest sector ownership.
- Excludes: individual point capture legality; a flat majority of all points;
  ordered Breakthrough sectors; partial credit as complete ownership.
- Parameters: sector, required points, current owners, complete set,
  foothold-only state, ownership gain and ownership loss.
- Evidence: [Battlefield 2042 decomposition](../games/a-f/battlefield-2042.md).
- Novelty: first isolated for `GAME-0234`; the strategic region has a strict
  all-member predicate above independently contested point state.

## CON-577 — Checkpoint recovery is bounded by a per-event finite allowance

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an unfinished driving event can restore its assigned vehicle
  only while its difficulty-fixed checkpoint-recovery stock permits another
  nonterminal debit; the final available debit ends the event in failure.
- Includes: five Checkpoint Resets per race on Normal in the scoped Need for
  Speed: The Run Stage 1 packet.
- Excludes: unlimited reset; a free full-event restart after failure; arbitrary
  campaign save loading; a rewind meter that refills during the same attempt.
- Parameters: difficulty, initial stock, current stock, reset request, wreck,
  final-unit predicate, restoration permission and event failure.
- Evidence: [Need for Speed: The Run decomposition](../games/m-r/need-for-speed-the-run.md).
- Novelty: first isolated for `GAME-0235`; the last nominal recovery unit is a
  disclosed terminal boundary rather than one more permitted restoration.

## CON-578 — Ammunition-consuming weapons require compatible finite reserves

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an owned ammunition-consuming weapon may fire only while its
  compatible typed reserve can pay the shot, and an eligible world pickup may
  refill that reserve only to its fixed cap.
- Includes: finite shotgun shells beside the unlimited default revolvers in
  Serious Sam HD: The First Encounter's scoped Sand Canyon level.
- Excludes: a magazine-and-reload cycle; round-buy inventory; replacing one
  weapon inside a class slot; weapon heat; an unlimited weapon as though it
  consumed ammunition; abstract score.
- Parameters: weapon, ammunition type, cost per shot, current reserve, cap,
  pickup quantity, accepted refill and empty-fire rejection.
- Evidence: [Serious Sam HD: The First Encounter decomposition](../games/s-z/serious-sam-hd-the-first-encounter.md).
- Additional support: [Halo 3 decomposition](../games/g-l/halo-3.md),
  for firearm discharge requiring compatible remaining ammunition or charge.
- Additional support: [Super Metroid decomposition](../games/s-z/super-metroid.md),
  for selected missiles spending one compatible reserve per shot and pickups
  refilling only to the retained capacity.
- Novelty: first isolated for `GAME-0237`; typed reserve scarcity is separated
  from magazines, reload windows, round inventory and weapon-class replacement.

## CON-579 — Restorative use requires a compatible missing meter and carried stock

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a live self-restorative request is legal only while the
  controlled character's compatible health or ability meter is below its cap
  and at least one matching unit remains in finite carried stock; acceptance
  consumes one unit and cannot restore beyond that meter's cap.
- Includes: using one of Max Payne (2001)'s carried painkillers while the pain
  bar contains recoverable loss, with the stock capped at eight.
- Excludes: an uninterrupted cast requirement; a cooldown-only health charge;
  passive regeneration; a restorative applied to another actor; item identity,
  cap value or restored amount as separate genes.
- Parameters: item, target meter, current stock, stock cap, current value,
  maximum value, eligible missing portion, accepted use, consumed quantity and
  recovery cap.
- Evidence: [Max Payne (2001) decomposition](../games/m-r/max-payne-2001.md).
- Additional support: [BioShock Remastered decomposition](../games/a-f/bioshock-remastered.md),
  for First Aid Kit use against missing Health and EVE Hypo use against missing
  EVE from separate finite carried stocks.
- Additional support: [Resident Evil 2 (2019 remake) decomposition](../games/m-r/resident-evil-2-2019.md),
  for the spray usable only below full health from finite carried stock, which confines its use to the damaged outcome branch.
- Novelty: first isolated for `GAME-0238`; it captures the portable legality
  boundary for immediate live item commitment without importing a cast time,
  status cooldown or game-specific medicine name.

## CON-580 — Continuous fixture transfer requires live reach and available capacity

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a fixed fixture may transfer its personal-resource output only
  while the compatible actor remains within use reach holding the interaction,
  the target meter has missing capacity and the fixture retains transferable
  reservoir stock.
- Includes: continued wall-health-station transfer in Half-Life (1998) while
  the player has missing health and the station still contains charge.
- Excludes: carried-item stock; an instantaneous touch pickup; passive
  regeneration; recipe ingredients; a one-press fixture whose whole effect is
  atomic; the exact reservoir size or transfer rate as separate genes.
- Parameters: actor, fixture, compatibility, reach, held-use state, current and
  maximum personal meter, reservoir, accepted interval and deny response.
- Evidence: [Half-Life (1998) decomposition](../games/g-l/half-life-1998.md).
- Novelty: first isolated for `GAME-0239`; spatial reach, sustained input,
  personal deficit and finite world stock jointly gate each transfer interval.

## CON-581 — Manual recipe grade requires compatible process history

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a target manual-recipe grade is legal only when retained
  workstation history contains its required base, ingredient identities and
  quantities, preparations, addition order, heat intervals and output vessel.
- Includes: Kingdom Come: Deliverance II's scoped strong-brew process.
- Excludes: station reach and recipe knowledge alone; crafting grids;
  autonomous throughput; concrete names, quantities or durations as genes.
- Parameters: recipe, base, ingredients, preparation, sequence, interval
  tolerance, vessel, accepted grade and invalid-process response.
- Evidence: [Kingdom Come: Deliverance II decomposition](../games/g-l/kingdom-come-deliverance-ii.md).
- Novelty: first isolated for `GAME-0240`; legality spans the complete enacted
  apparatus history rather than only available inputs.

## CON-582 — One direct-control locus governs a five-player on-court side

- Lifecycle: `Merged`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: historical sport-specific duplicate now represented by the
  parameterised active boundary `CON-398`.
- Includes: historical references that used `CON-582` before taxonomy change
  019.
- Excludes: new game signatures; use `CON-398` with the scoped side-size and
  switching parameters.
- Parameters: none; preserved as a lifecycle alias.
- Evidence: [NBA 2K26 decomposition](../games/m-r/nba-2k26.md).
- Merged into: `CON-398` by
  [`TAXONOMY_CHANGE_019`](../../research/taxonomy-changes/TAXONOMY_CHANGE_019.md).

## CON-583 — Marked court, basket and boundary geometry constrain live play

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: legal live positions, release values, boundary outcomes and
  scoring crossings are evaluated against one marked court, its two baskets,
  boundary lines and scoring regions.
- Includes: NBA court boundaries, baskets, two-point region and three-point arc
  represented in the scoped NBA 2K26 exhibition.
- Excludes: exact arena art; football field geometry; an unbounded playground;
  cosmetic floor markings; treating one named court as taxonomy.
- Parameters: court, boundary, basket, rim, backboard, release point, scoring
  region, crossing and out-of-bounds predicate.
- Evidence: [NBA 2K26 decomposition](../games/m-r/nba-2k26.md).
- Novelty: first isolated for `GAME-0241`; the same basket crossing receives
  different field-goal value from the marked release region.

## CON-584 — Ball-carrier movement requires legal dribble and court progression

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a possessing player may change position only while respecting
  legal dribble, gathering, pivot and progression predicates; incompatible
  carrying or returning the ball across the declared court division is a
  violation.
- Includes: travelling, double-dribble and backcourt bounds during the scoped
  NBA 2K26 exhibition.
- Excludes: physical collision resolution alone; football dribbling; stamina;
  exact animation names; a violation after possession has already ended.
- Parameters: carrier, possession, dribble state, gather, pivot, steps, court
  division, prior progression, new position and violation.
- Evidence: [NBA 2K26 decomposition](../games/m-r/nba-2k26.md).
- Novelty: first isolated for `GAME-0241`; legal embodied movement is coupled
  to a retained hand-dribble and court-progression state.

## CON-585 — Shot-clock expiry requires a released rim-touching attempt

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: before the possession clock expires, the attacking side must
  release an eligible basket attempt and that attempt must subsequently touch
  the rim or score; otherwise possession ends in a clock violation.
- Includes: the configured NBA 2K26 possession's 24-second shot-clock boundary.
- Excludes: the game clock; a generic turn timer; an attempt held through
  expiry; a released ball that misses the rim and basket; exact seconds as the
  transferable gene identity.
- Parameters: possession, clock duration, remaining time, release time,
  eligible attempt, rim contact, score and violation.
- Evidence: [NBA 2K26 decomposition](../games/m-r/nba-2k26.md).
- Novelty: first isolated for `GAME-0241`; timely release alone is insufficient
  unless the live trajectory reaches the required scoring apparatus.

## CON-586 — Contact and ball handling obey basketball foul and violation law

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: attempts to move, screen, defend, possess and contest remain
  legal only while their contact, positioning and ball-handling state satisfies
  the current basketball rules and prescribed exception predicates.
- Includes: legal guarding and screens versus personal, shooting, offensive,
  travelling, out-of-bounds and backcourt offences in the scoped exhibition.
- Excludes: football fouls and offside; cosmetic collision; league discipline
  outside one match; exact foul threshold as a gene; controller assistance.
- Parameters: actor, opponent, possession, position, contact, screen state,
  handling state, offence class, exception and remedy.
- Evidence: [NBA 2K26 decomposition](../games/m-r/nba-2k26.md).
- Novelty: first isolated for `GAME-0241`; the legality boundary unifies held-
  ball movement, screening and vertical defensive contact within one sport.

## CON-587 — Living arrest requires eligible custody state and continuing coverage

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a hostile can enter living custody only while alive, eligible and
  reachable in a legal unaware or compliant state, and a commanded compliant
  target remains arrestable only under sufficient continuing threat coverage.
- Includes: rear arrest or `Freeze`-to-arrest legality in Battlefield Hardline's
  scoped campaign episode.
- Excludes: arresting a dead or actively attacking target; civilian cable-tie
  stock; abstract post-combat capture; custody through walls or beyond reach.
- Parameters: target class, life state, awareness, compliance, reach, player
  coverage, allied coverage, interruption and custody completion.
- Evidence: [Battlefield Hardline decomposition](../games/a-f/battlefield-hardline.md).
- Novelty: first isolated for `GAME-0243`; legal custody couples target state,
  embodied reach and a continuously maintained coercive relation.

## CON-588 — Roadside restoration requires remaining shared session allowance

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a live vehicle may receive roadside condition restoration only
  at an eligible service trigger while the current session's shared allowance
  remains; visiting another location cannot evade an exhausted allowance.
- Includes: the shared three-repair limit across gas stations during one Heat
  night, before its garage settlement.
- Excludes: a separate stock at each fixture; paid garage maintenance; carried
  repair kits; restoring a vehicle after its terminal wreck.
- Parameters: live vehicle, service trigger, session, allowance, used count,
  remaining count and reset boundary.
- Evidence: [Need for Speed Heat decomposition](../games/m-r/need-for-speed-heat.md).
- Novelty: first isolated for `GAME-0244`; geography offers alternative service
  routes but does not multiply the available recovery budget.

## CON-589 — Prompted close action requires a live reachable stagger window

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a prompted contextual close action is legal only while its living
  target remains in the declared temporary stagger state and within reachable
  range; distance, recovery or defeat removes the opportunity, independently
  of whether the accepted action itself defeats the target.
- Includes: the short Glory Kill windows in DOOM (2016) and DOOM Eternal;
  ground-finisher or execution windows in Batman: Arkham Asylum and Sekiro;
  and the prompted melee window in Resident Evil 4 (2023 remake).
- Excludes: an unaware-target takedown; an always-available melee attack; a
  ranged shot into a staggered target; a prompt on a defeated target; any
  guarantee about the accepted action's settlement.
- Parameters: target, life state, stagger source, visible opportunity, duration,
  reach, approach context, recovery and competing prior defeat.
- Evidence: [DOOM (2016) decomposition](../games/a-f/doom-2016.md) and
  [Resident Evil 4 decomposition](../games/m-r/resident-evil-4-2023.md).
- Novelty: first isolated for `GAME-0245`; `TAXONOMY_CHANGE_059` removes the
  settlement-specific duplicate while retaining this temporary legality.

## CON-590 — Powered mode effects require compatible action and shared reserve

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the selected powered capability may apply only while its declared
  actor action is compatible and the common reserve can support the resulting
  debit; exhaustion or a declared disqualifying action ends or changes the
  effect immediately.
- Includes: Crysis Remastered Speed sprint and Strength jump costs, Armor
  interception while energy remains, faster Cloak drain during movement and
  weapon fire exhausting energy and breaking Cloak.
- Excludes: sufficient ammunition for an ordinary shot; permanent skill
  prerequisites; several independent cooldowns; a cosmetic mode label with no
  action/resource gate; night vision's separate reserve.
- Parameters: selected mode, actor action, compatibility, reserve before,
  required debit, ongoing rate, exhaustion, disqualifying action and resulting
  capability state.
- Evidence: [Crysis Remastered decomposition](../games/a-f/crysis-remastered.md).
- Novelty: first isolated for `GAME-0246`; current action and one shared reserve
  jointly decide whether a selected movement, protection or concealment effect
  remains legal.

## CON-591 — Authored non-lethal disposition requires procedure, viable target and fixture

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a mission-specific non-lethal disposition is legal only after its
  operational procedure is learned and while the designated living target is
  restrained at the compatible authored world fixture with the required item
  or service available.
- Includes: applying the acquired Heretic's Brand to living unconscious
  Campbell at the interrogation chair after learning the procedure in
  Dishonored's scoped mission.
- Excludes: an ordinary unaware choke; killing the target; a dialogue-only
  pardon; applying an item to any body regardless of state; importing knowledge
  from an external walkthrough without registering the authored procedure.
- Parameters: mission, learned procedure, target identity, living state,
  restraint, fixture, required item or service, reach and resolved disposition.
- Evidence: [Dishonored (2012) decomposition](../games/a-f/dishonored-2012.md).
- Novelty: first isolated for `GAME-0247`; the alternative target resolution
  joins acquired operational knowledge, preserved living state, restraint and
  one authored fixture rather than accepting generic incapacitation alone.

## CON-592 — Restricted context requires a permitted presented role

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: entering a restricted area or performing a context-sensitive
  action with a visible item remains socially legal only while the currently
  presented role grants that context and no applicable observer recognition
  exception rejects it.
- Includes: disguise-conditioned trespass, suspicious-action and illegal-item
  gates in HITMAN World of Assassination's scoped Paris mission.
- Excludes: a carried key for a physical lock; ammunition compatibility; a
  cosmetic dress code; a global faction rank; an invisible scripted barrier.
- Parameters: presented role, area, action, item visibility, permission,
  observer exception, trespass state and rejected transition.
- Evidence: [HITMAN World of Assassination decomposition](../games/g-l/hitman-world-of-assassination.md).
- Novelty: first isolated for `GAME-0248`; area, conduct and visible equipment
  share one role-conditioned legality boundary with local observer exceptions.

## CON-593 — Mission exit requires the closed designated-target set

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an ordinary mission exit can settle only after every member of
  the declared finite target set has entered an accepted resolved state; any
  remaining member preserves the live objective and rejects settlement.
- Includes: enabling ordinary exits only after both designated targets are
  resolved in HITMAN World of Assassination's scoped Paris story mission.
- Excludes: an exit gated by one named target; optional bonus enemies; clearing
  every hostile in an area; leaving an open world without mission settlement.
- Parameters: mission, closed target set, member state, accepted resolution,
  remaining count, exit, rejection and settlement enablement.
- Evidence: [HITMAN World of Assassination decomposition](../games/g-l/hitman-world-of-assassination.md).
- Novelty: first isolated for `GAME-0248`; a conjunctive finite target roster,
  rather than one target or generic hostile clearance, controls mission exit.

## CON-594 — Reactive parry requires a usable close weapon and eligible attack

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a reactive parry may resolve only while the controlled actor has
  a readied close weapon above its disabled durability state and an eligible
  incoming attack reaches the accepted timing window.
- Includes: knife-parry legality before the knife breaks in Resident Evil 4's
  bounded first chapter.
- Excludes: repairing a broken weapon; passive armour; attacks the rules mark
  as unparryable; sustained guard without an incoming strike; exact durability
  values as separate genes.
- Parameters: actor, close weapon, equipped state, durability, disabled state,
  incoming attack, eligibility, timing window and rejected input.
- Evidence: [Resident Evil 4 decomposition](../games/m-r/resident-evil-4-2023.md).
- Novelty: first isolated for `GAME-0249`; attack timing and remaining tool
  function jointly gate one reactive defence rather than a held block.

## CON-595 — Contextual close follow-up requires a reachable staggered hostile

- Lifecycle: `Merged`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: historical result-specific duplicate now represented by the
  parameterised active boundary `CON-589`.
- Includes: historical references that used `CON-595` before taxonomy change
  059.
- Excludes: current signatures and new analysis; use `CON-589` and represent
  the accepted action's result in the System layer.
- Parameters: none; preserved as a lifecycle alias.
- Evidence: [Resident Evil 4 decomposition](../games/m-r/resident-evil-4-2023.md).
- Merged into: `CON-589` by
  [`TAXONOMY_CHANGE_059`](../../research/taxonomy-changes/TAXONOMY_CHANGE_059.md).

## CON-596 — Run-modifier offer requires compatible prerequisites and slots

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an option may appear in or be accepted from a run-local modifier
  offer only when its declared prerequisite chain is satisfied and any
  exclusive capability slot can legally receive or replace that modifier.
- Includes: first-attempt Hades Boons constrained by prerequisite state and the
  exclusive Attack, Special, Cast, Dash and Call core slots.
- Excludes: permanent account skill trees; an unconstrained random stat reward;
  catalogue purchases limited only by price; later-run exchange permissions
  absent from the scoped first attempt.
- Parameters: modifier, prerequisite set, current build, capability, slot,
  occupied state, replacement permission, rarity, level and rejection.
- Evidence: [Hades decomposition](../games/g-l/hades.md).
- Additional support: [Dead Cells decomposition](../games/a-f/dead-cells.md),
  for the one mutation slot granted per cleared biome and the no-duplicate rule at Guillain.
- Novelty: first isolated for `GAME-0251`; `CON-188` limits how many offer
  options may be chosen, while this constraint determines which build options
  may legally be offered or installed at all.

## CON-597 — Live incident opportunities close when their authored interval expires

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: while a bounded authored incident remains active, an evidence,
  response or intervention opportunity is selectable only before its scene
  pressure or displayed decision interval closes; expiry advances or settles
  the incident and prevents retroactive selection in the same path.
- Includes: investigation pressure and timed rooftop responses in Detroit:
  Become Human's opening incident.
- Excludes: an external performance timer with no state effect; a paused menu;
  a fixed turn budget; optional content that remains available indefinitely;
  restarting or replaying the complete chapter after expiry.
- Parameters: incident, opportunity, opening trigger, interval, visible timer,
  expiry, default or successor state, pause rule and replay boundary.
- Evidence: [Detroit: Become Human decomposition](../games/a-f/detroit-become-human.md).
- Novelty: first isolated for `GAME-0252`; the same authored incident can close
  investigative and dialogue affordances through live pressure before its
  retained branch endpoint is chosen.

## CON-598 — Allied combat-platform entry requires restoration and operator link

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: direct entry and operation are legal only while the addressed
  allied combat platform has reached its declared power-restoration threshold,
  completed a compatible operator link and exposes a reachable entry state;
  any incomplete requirement rejects the transfer.
- Includes: the restoration, neural-link and embark gates before direct control
  of the allied platform in Titanfall 2's bounded `BT-7274` chapter.
- Excludes: generic road-vehicle seat availability; fuel consumption after
  operation begins; summoning a new platform; remotely ordering an unoccupied
  ally; a cutscene boarding with no player control.
- Parameters: platform, restoration threshold, installed modules, compatible
  operator, link state, entry reach, hatch state, accepted transfer and
  rejection reason.
- Evidence: [Titanfall 2 decomposition](../games/s-z/titanfall-2.md).
- Novelty: first isolated for `GAME-0253`; power restoration, identity link and
  physical entry jointly gate a complete embodied-control transfer.

## CON-599 — Grapnel traversal requires an eligible anchor and clear body route

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: grapnel-assisted body traversal is legal only when the addressed
  world point is designated as a compatible elevated anchor, lies within the
  current selection relation and admits a clear attachment and body path;
  ordinary scenery or an obstructed route rejects the command.
- Includes: icon-marked higher ledges and predator-room vantage points in
  Batman: Arkham Asylum Game of the Year Edition's bounded opening Story Mode
  route.
- Excludes: a free-form rope attachment to any surface; grabbing a hostile;
  consuming a placed climbing aid; an instantaneous relocation to arbitrary
  floor; a cinematic ascent with no legality check.
- Parameters: anchor class, visibility, range, attachment path, body clearance,
  obstruction, arrival volume, accepted command and rejection feedback.
- Evidence: [Batman: Arkham Asylum Game of the Year Edition
  decomposition](../games/a-f/batman-arkham-asylum-game-of-the-year-edition.md).
- Novelty: first isolated for `GAME-0255`; route legality belongs to authored
  elevated anchor geometry rather than a resource-gated supernatural endpoint
  or a finite deployed traversal object.

## CON-600 — Current input channel gates weapon and powered ability use

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: when one primary input is shared by a readied weapon channel and
  a powered personal-ability channel, only the currently active channel may
  resolve that input; the inactive channel retains its selected member but
  cannot act until a toggle changes ownership.
- Includes: BioShock Remastered accepting the primary input as Pistol or Wrench
  use in Weapon Mode and as Electro Bolt use in Plasmid Mode during the bounded
  opening route.
- Excludes: independent simultaneous weapon and ability buttons; selecting a
  different member within one channel; insufficient ammunition or ability
  reserve; a menu-only preparation loadout.
- Parameters: shared input, active channel, inactive channel, retained members,
  accepted operation, rejected operation and toggle boundary.
- Evidence: [BioShock Remastered decomposition](../games/a-f/bioshock-remastered.md).
- Novelty: first isolated for `GAME-0256`; mutually exclusive live input
  ownership is separated from member selection and from the resource legality
  of either retained member.

## CON-601 — Portable illumination requires charge and finite refill stock

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a personal portable illumination device can emit its local light
  only while internal charge is positive, and a manual refill is legal only
  while at least one compatible carried battery unit remains and charge is
  below its cap.
- Includes: Alien: Isolation's scoped flashlight and carried battery stock.
- Excludes: automatic recharge while inactive; unlimited illumination; a world
  light controlled by electrical infrastructure; weapon-ammunition capacity;
  a battery used only as a crafting component.
- Parameters: device, internal charge, active threshold, battery identity,
  carried stock, refill eligibility, cap and rejection feedback.
- Evidence: [Alien: Isolation decomposition](../games/a-f/alien-isolation.md).
- Novelty: first isolated for `GAME-0257`; the light's current reserve and the
  separate disposable stock that restores it jointly bound visibility.

## CON-602 — Save-fixture use requires live exposure and readiness

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an authored manual save can complete only while the controlled
  actor remains at a designated ready world fixture through its live
  interaction interval; the same fixture rejects another save until its
  cooldown or readiness rule clears while ordinary world pressure continues.
- Includes: designated save stations in Alien: Isolation's scoped Story Mode
  mission.
- Excludes: save-anywhere menu commands; automatic checkpoints; pausing world
  time while saving; resting at a checkpoint that also restores resources or
  respawns enemies; a reusable fixture with no readiness interval.
- Parameters: fixture, reach, interaction duration, interruption, world-time
  policy, hostile exposure, cooldown, ready state and saved snapshot.
- Evidence: [Alien: Isolation decomposition](../games/a-f/alien-isolation.md).
- Novelty: first isolated for `GAME-0257`; persistence itself occupies a live
  vulnerable interaction window and has a local reuse gate rather than being
  an instantaneous menu operation or automatic checkpoint.

## CON-603 — Hazardous atmosphere requires worn equipment and positive filter time

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: continued safe action inside a declared toxic or irradiated
  atmosphere requires compatible breathing equipment to remain worn with
  positive installed filter duration; replacement additionally requires one
  compatible carried cartridge, and any missing requirement exposes the actor
  to the atmosphere's harm.
- Includes: surface travel and prompted filter replacement during Metro
  Exodus's bounded `Moscow` chapter.
- Excludes: ordinary low visibility; underwater breath with no equipment;
  protection supplied only by a permanent armour statistic; crafting a filter;
  an atmosphere that causes no gameplay consequence.
- Parameters: region, atmosphere, equipment compatibility, worn state,
  installed duration, carried cartridge, replacement legality and exposed
  consequence.
- Evidence: [Metro Exodus decomposition](../games/m-r/metro-exodus.md).
- Novelty: first isolated for `GAME-0260`; safe environmental occupancy depends
  jointly on a worn protective state and a replaceable positive time reserve.

## CON-604 — Evasion and guard require remaining exertion

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an evasive displacement, sprint or held guard can begin or
  continue only while the shared exertion reserve retains a sufficient positive
  balance, and exhausting it withdraws those defensive options until the
  reserve recovers.
- Includes: rolls, sprints and shield guards blocked by an emptied stamina bar
  during DARK SOULS III's bounded `Cemetery of Ash` route.
- Excludes: a weapon move gated by its own stamina, sharpness, ammunition or
  animation-recovery requirement; a cooldown; an equipment-load requirement
  that changes form rather than legality; a survival threshold that restricts
  ordinary locomotion.
- Parameters: minimum balance per action class, overdraw allowance, recovery
  rate, load tier and the actions withdrawn while the reserve is exhausted.
- Evidence: [DARK SOULS III decomposition](../games/a-f/dark-souls-iii.md).
- Novelty: first isolated for `GAME-0262`; defensive legality, not only
  offensive legality, is bound to the same recovering reserve, so overspending
  on attacks removes the ability to defend.

## CON-605 — Close options depend on whether the thrown tool is in hand

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: while the reusable tool is away from the character, its own
  attacks and throws are unavailable and a different unarmed or secondary
  action set applies until the tool is recalled or retrieved.
- Includes: the substitution of bare-handed and shield attacks while the
  Leviathan Axe rests away from Kratos during God of War's bounded opening
  route.
- Excludes: reload or ammunition compatibility for a retained weapon; swapping
  between two carried weapons that both remain in inventory; a cooldown on one
  ability of an otherwise available weapon; equipment-load tiers.
- Parameters: tool, away state, substituted action set, recall latency,
  retrieval by contact and the actions withdrawn while away.
- Evidence: [God of War decomposition](../games/g-l/god-of-war.md).
- Novelty: first isolated for `GAME-0263`; committing the tool to a position in
  the world is simultaneously an attack and a temporary change of the
  character's entire close-combat vocabulary.

## CON-606 — Reattempting a settled check requires its declared retry class

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an already resolved check may be attempted again only if it
  belongs to the reattemptable class and a qualifying state change has since
  occurred; a check in the closed class admits no further attempt at all.
- Includes: the requirement that a failed white check wait for a raised
  attribute or another qualifying change, while a failed red check stays
  closed, during Disco Elysium - The Final Cut's bounded opening episode.
- Excludes: an ability cooldown; a resource requirement; a difficulty gate that
  simply exceeds the current value; restoring an earlier save.
- Parameters: retry class, qualifying change set, elapsed state and the
  permanence of the closed outcome.
- Evidence: [Disco Elysium - The Final Cut decomposition](../games/a-f/disco-elysium-the-final-cut.md).
- Novelty: first isolated for `GAME-0264`; legality to try again depends on
  what the world has become since the failure, not on time, resources or a
  refreshed readiness state.

## CON-607 — Worn equipment continuously modifies the tested attribute values

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: currently worn equipment adds and subtracts from the attribute
  values used to resolve checks for as long as it is worn, so the same option
  can be legal, favourable or hopeless purely as a function of what the
  character is wearing at the moment of commitment.
- Includes: clothing that raises one tested attribute while lowering another
  during Disco Elysium - The Final Cut's bounded opening episode.
- Excludes: equipment that changes damage, defence or carrying capacity;
  a consumable with a timed effect; a permanent attribute purchase; equipment
  requirements that gate whether an item may be worn at all.
- Parameters: equipment slots, per-item attribute deltas, stacking rules and
  the moment at which the worn set is read.
- Evidence: [Disco Elysium - The Final Cut decomposition](../games/a-f/disco-elysium-the-final-cut.md).
- Novelty: first isolated for `GAME-0264`; dressing is a pre-commitment tool
  for a probability rather than a combat or capacity decision, so the player
  changes clothes to change the odds of a sentence.

## CON-608 — Parallel upgrade paths carry asymmetric tier caps

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: one placed entity exposes several parallel upgrade paths bought
  tier by tier, but the paths are not interchangeable: at most one path may be
  raised past a declared middle tier, a second is capped at that middle tier
  and the rest must remain unbought, so committing a high tier permanently
  forecloses the other paths for that entity.
- Includes: the three monkey upgrade paths whose declared caps allow one path
  to its highest tier, a second only to its middle tier and none on the third,
  during Bloons TD 6's bounded Easy standard route.
- Excludes: a skill tree whose branches can all be filled given enough points;
  a linear upgrade ladder with one path; equipment slots that hold one item
  each; a cost that merely rises with each purchase.
- Parameters: path count, tier count per path, the cap on the second path, the
  purchase order and the irreversibility of a committed tier.
- Evidence: [Bloons TD 6 decomposition](../games/a-f/bloons-td-6.md).
- Novelty: first isolated for `GAME-0265`; the cap turns each entity into a
  mutually exclusive specialisation choice made under incomplete knowledge of
  the threats the remaining schedule will bring.

## CON-609 — Finite companion revive charges gate continuation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: when no other player can perform a revival, the sole autonomous
  companion holds a finite, visible stock of revive charges; each recovery from
  the downed state consumes one charge, and going down with none remaining
  ends the attempt immediately.
- Includes: the drone's displayed revive charges and the resulting solo mission
  failure during Deep Rock Galactic's bounded solo Mining Expedition.
- Excludes: a shared team reinforcement or ticket pool debited by deaths; a
  bleed-out timer that another player may interrupt; a finite life stock spent
  one per failed encounter; a consumable revival item carried in inventory.
- Parameters: charge count, charge display, restored health fraction, recharge
  policy and the failure that follows exhaustion.
- Evidence: [Deep Rock Galactic decomposition](../games/a-f/deep-rock-galactic.md).
- Novelty: first isolated for `GAME-0266`; the attempt's survivability is a
  small countable property of an autonomous helper rather than of the player,
  so risk is budgeted against a companion's remaining charges.

## CON-610 — A closed orbit requires clearing the atmospheric boundary

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Limited`
- Confidence: `Medium`
- Definition: the attracting body declares a finite altitude below which its
  atmosphere applies drag; a trajectory whose lowest point stays inside that
  altitude decays instead of repeating, so a stable closed orbit is legal only
  when the projected lowest point lies above the declared boundary.
- Includes: the requirement that the projected lowest point clear the declared
  atmospheric depth of the home body during Kerbal Space Program's bounded
  Sandbox orbit task.
- Excludes: a hard ceiling that simply stops upward movement; an out-of-bounds
  region that fails the attempt on entry; a fuel requirement for a manoeuvre; a
  breathable-atmosphere or life-support requirement.
- Parameters: body, declared atmospheric depth, drag model, lowest projected
  point and the decay that follows a boundary violation.
- Evidence: [Kerbal Space Program decomposition](../games/g-l/kerbal-space-program.md).
- Novelty: first isolated for `GAME-0267`; the success condition is a
  geometric inequality against a published altitude rather than reaching a
  place, so the player aims at a number the interface already shows them.

## CON-611 — Release requires the opponent's declared eligibility condition

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Limited`
- Confidence: `Medium`
- Definition: in the admitted ordinary marker-gated encounter branch, release
  removes only eligible opponents; a premature release with no eligible
  opponent spends the command phase without removal. The ACT prerequisite
  belongs only to the selected ACT-dependent branch, not to all monsters or
  special bosses.
- Includes: the ordinary marked-eligibility gate in the bounded opening route,
  with the selected ACT-dependent opponent to be identified before a native
  verification; special unmarked boss rules are outside this packet.
- Excludes: a probability that a capture attempt succeeds; an ability gated by
  a resource or cooldown; a target that must be unaware or within reach; an
  escape gated by distance.
- Parameters: eligibility marker, per-opponent condition, phase cost of a
  refused attempt and whether eligibility persists across turns.
- Evidence: [Undertale decomposition](../games/s-z/undertale.md).
- Novelty: first isolated for `GAME-0268`; mercy is a legality question rather
  than a chance, so the player must earn the right to end an encounter
  peacefully before the option means anything.

## CON-612 — Hardware occupies only its typed cells of the shared cargo grid

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: one grid serves both installed hardware and carried cargo; its
  cells are typed by hardware class and some cells are permanently unusable, so
  a hardware item may be installed only on free cells of its own declared type,
  while cargo may occupy any free cell including the typed cells no hardware
  currently uses.
- Includes: the boat grid's engine cells at the bottom, fishing-equipment cells
  at the sides, light cells at the top and blank corner cells, with fish free to
  sit on any unused attachment cell, in DREDGE's bounded first-day route.
- Excludes: an equipment slot held separately from the carried grid; a footprint
  that merely has to fit unoccupied cells; a weight or bulk allowance; a
  crafting grid whose cells encode a recipe; a container whose capacity is one
  number.
- Parameters: grid dimensions, unusable cells, hardware classes and their cell
  regions, hardware footprints, cargo footprints and rotation permission.
- Evidence: [DREDGE decomposition](../games/a-f/dredge.md).
- Novelty: first isolated for `GAME-0269`; capability and payload compete for
  one surface, so fitting a better engine is paid for in the space that would
  have carried the trip's profit.

## CON-613 — A purchase requires covering a price set by the run's escalation value

- Lifecycle: `Deprecated`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: committing a world interactable's purchase is legal only when the
  player's current balance covers a price the ruleset derives from the run's
  live escalation value rather than from a fixed catalogue, so what any given
  purchase requires is not knowable in advance from the item alone and rises for
  as long as the attempt continues.
- Includes: chest and shrine commitments in Risk of Rain 2's bounded
  first-environment route being refused unless the carried gold covers the cost
  the current difficulty coefficient sets for them.
- Excludes: a fixed catalogue price; a price that rises only with the buyer's own
  level or reputation; an escalating cost paid for repeated purchases of the same
  thing; a currency that decays; the automatic computation of the price and of
  the reward multiplier themselves, which is a system response carried by
  `SYS-817`.
- Parameters: base cost, escalation exponent, currency identity, which
  interactable classes the rule covers and the refusal feedback.
- Evidence: [Risk of Rain 2 decomposition](../games/m-r/risk-of-rain-2.md).
- Novelty: first isolated for `GAME-0270`; retyped in substance by
  [`TAXONOMY_CHANGE_028`](../../research/taxonomy-changes/TAXONOMY_CHANGE_028.md)
  and then deprecated by
  [`TAXONOMY_CHANGE_030`](../../research/taxonomy-changes/TAXONOMY_CHANGE_030.md).
- Deprecation: the stable ID is retained for historical compatibility after
  [`TAXONOMY_CHANGE_030`](../../research/taxonomy-changes/TAXONOMY_CHANGE_030.md)
  moved the coefficient-to-price and coefficient-to-reward computation into
  `SYS-817`, where it belongs by type. What remained was a bare affordability
  gate that `GAME-0270`'s claim ledger never evidenced: no claim and no
  transition row establishes that a purchase is ever refused for want of gold.
  No reviewed scoped game currently carries it, and no ID is retyped or reused.

## CON-614 — Region succession requires its accumulated progress threshold

- Lifecycle: `Merged`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: historical parameter-specific duplicate now represented by the
  generalised active boundary `CON-440`.
- Includes: historical references that used `CON-614` during the Batch 016
  candidate pass.
- Excludes: current signatures and new analysis; use `CON-440`.
- Parameters: none; retained as an auditable alias.
- Evidence: [Far Cry 5 decomposition](../games/a-f/far-cry-5.md) and
  [`TAXONOMY_CHANGE_033`](../../research/taxonomy-changes/TAXONOMY_CHANGE_033.md).
- Merged into: `CON-440` by
  [`TAXONOMY_CHANGE_033`](../../research/taxonomy-changes/TAXONOMY_CHANGE_033.md).

## CON-617 — A parry is legal only against a declared parryable hazard class

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Limited`
- Confidence: `Medium`
- Definition: the defensive parry response resolves only against incoming
  hazards the ruleset marks as belonging to a declared parryable class; every
  other hazard must be avoided instead, so the legality is a property of the
  incoming object rather than of the defender's equipment or timing alone.
- Includes: only pink worms or tears being parryable in Cuphead's bounded
  `Botanic Panic!` Regular encounter, with ordinary dirt or tears from the same
  sequences having to be dodged.
- Excludes: a parry gated on a usable close weapon; a universal block that
  reduces any damage; a dodge with invulnerability frames; a counter that
  requires a specific attack animation rather than a marked object class.
- Parameters: how the class is marked, which hazards belong to it, what a
  successful parry yields and whether a failed attempt is punished.
- Evidence: [Cuphead decomposition](../games/a-f/cuphead.md).
- Novelty: first isolated for `GAME-0277`; target-class eligibility is
  independent of both the input's temporal window and a defender's equipped
  weapon state.

## CON-618 — One excursion's take is bounded by a declared carry capacity

- Lifecycle: `Deprecated`
- Claim status: `Observation`
- Evidence quality: `Conflicting`
- Confidence: `High`
- Definition: historical Batch 016 candidate for a scalar carry threshold that
  was incorrectly asserted to end DAVE THE DIVER's scoped excursion
  independently of its oxygen reserve.
- Includes: historical references to `CON-618` in the Batch 016 candidate pass.
- Excludes: current signatures and new analysis; the game's displayed normal
  carrying threshold first imposes movement slowdown, while an additional
  upper pickup cutoff was neither reached nor needed by the corrected seven-fish
  route.
- Parameters: none; retained as an auditable stable ID.
- Evidence: [DAVE THE DIVER decomposition](../games/a-f/dave-the-diver.md).
- Novelty: first isolated for `GAME-0278` during the candidate pass and
  deprecated before that draft was promoted to reviewed.
- Deprecation: retained for historical compatibility after
  [`TAXONOMY_CHANGE_038`](../../research/taxonomy-changes/TAXONOMY_CHANGE_038.md)
  established that the asserted hard excursion terminal was false and the
  corrected bounded route neither crosses nor tests the later pickup cutoff.

## CON-619 — Settlement requires the declared state on every eligible surface

- Lifecycle: `Merged`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: historical total-threshold duplicate now represented by the
  generalised active coverage-settlement boundary `CON-516`.
- Includes: historical references that used `CON-619` during the Batch 016
  candidate pass.
- Excludes: current signatures and new analysis; use `CON-516`.
- Parameters: none; retained as an auditable stable ID.
- Evidence: [PowerWash Simulator decomposition](../games/m-r/powerwash-simulator.md).
- Novelty: first isolated for `GAME-0279` during the candidate pass and merged
  before that draft was promoted to reviewed.
- Merged into: `CON-516` by
  [`TAXONOMY_CHANGE_039`](../../research/taxonomy-changes/TAXONOMY_CHANGE_039.md).

## CON-620 — A service request expires at its individual wait limit

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: each visible request in a live service session remains eligible
  for fulfilment only while its own waiting allowance remains; if that allowance
  expires first, the requester leaves and the missed request can no longer pay
  or contribute its positive evaluation, without ending the entire session.
- Includes: customers in DAVE THE DIVER's bounded first restaurant service
  leaving when their individual wait state expires before the requested dish or
  drink is delivered.
- Excludes: a shared overload countdown that terminates the whole session; a
  fixed global shift deadline; a request that waits indefinitely; failure caused
  by supplying the wrong item rather than by time.
- Parameters: requester, request, wait duration, visible warning bands,
  fulfilment event, expiry consequence and effect on payment or evaluation.
- Evidence: [DAVE THE DIVER decomposition](../games/a-f/dave-the-diver.md).
- Novelty: first isolated for `GAME-0278`; service failure is local to one
  expiring request, so prioritisation changes the settlement without making one
  missed customer a terminal loss.

## CON-621 — Manual save requires an eligible designated world fixture

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a manual save is legal only while the controlled actor interacts
  with an eligible designated world fixture and satisfies that fixture's local
  predicates; an accepted save writes a chosen retained slot without requiring
  a live exposure interval or a fixture cooldown.
- Includes: the reception-desk typewriter in Resident Evil 2 (2019 remake)'s
  scoped Leon opening, whose local predicate rejects nearby enemies and whose
  `Standard` save consumes nothing; a completed Temporary Shelter in The Forest,
  whose save interaction is separate from sleeping and remains reusable until
  that shelter is destroyed.
- Excludes: save-anywhere menu commands; automatic checkpoints; a fixture whose
  save consumes live exposed time or rejects reuse until a cooldown clears;
  rest fixtures that also restore resources or respawn enemies; a hostile
  merely present elsewhere in the level.
- Parameters: fixture, authored or player-created origin, reach, local
  eligibility predicates, slot count, slot sharing across modes, optional
  per-save consumable, world-time policy and written state.
- Evidence: [Resident Evil 2 (2019 remake) decomposition](../games/m-r/resident-evil-2-2019.md),
  [The Forest decomposition](../games/s-z/the-forest.md) and
  [Resident Evil: Director's Cut decomposition](../games/m-r/resident-evil-directors-cut.md),
  for a typewriter write that requires and consumes one carried Ink Ribbon.
- Novelty: first isolated for `GAME-0280`; persistence is fixture-bound and
  hostile-gated yet paused and cooldown-free, so it is neither the exposed
  station of `CON-602` nor a free menu save. The hostile predicate became a
  carrier parameter in
  [`TAXONOMY_CHANGE_069`](../../research/taxonomy-changes/TAXONOMY_CHANGE_069.md).

## CON-622 — Skill legality depends on the actor's formation rank and the target's rank

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Limited`
- Confidence: `Medium`
- Definition: a combat skill may be committed only while the acting unit
  occupies one of that skill's declared launch ranks in its side's ordered
  formation, and only against targets whose current ranks lie in the skill's
  declared target ranks; a unit occupying several ranks is a legal target at
  any of them, and a corpse or displaced unit changes which skills remain
  legal.
- Includes: Reynauld's Smite and Stunning Blow from ranks 1–2 against ranks
  1–2, Dismas's Pistol Shot from ranks 2–4 against ranks 2–4 and Grapeshot
  Blast from ranks 2–3, and the Brigand Fusilier reachable only behind the
  size-two Bloodletter, in the scoped Old Road tutorial.
- Excludes: ability gates of target, range, resource and readiness without a
  formation-slot condition (`CON-269`); paired card lanes (`CON-182`); a grid
  cell's exclusive occupancy (`CON-011`); a fixed occupancy topology by itself
  (`CON-001`).
- Parameters: launch ranks and target ranks per skill, formation length,
  multi-rank units, corpse occupancy, equipped-skill count and move ranges.
- Evidence: [Darkest Dungeon decomposition](../games/a-f/darkest-dungeon.md).
- Novelty: first isolated for `GAME-0281`; legality is a joint predicate over
  the actor's own slot and the target's slot in two opposed lines.

## CON-623 — Transition reward door opens only if the run's declared performance measure satisfies that door's comparison predicate

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: a reward door in the transition between areas is open on
  arrival only if the one performance measure declared for that door
  satisfies that door's declared comparison predicate — a value at or below
  an upper limit, or a count at or above a lower threshold, with comparator
  direction and equality declared per door — as measured during the area
  just left; otherwise the door is locked for the rest of the run, and the
  door's contents are a declared reward class. Each door instance tests
  exactly one measure; several doors may stand in one transition.
- Includes: the elapsed-time door that opens when the run arrived at or
  below 2:00 (equality opens it) and the separate streak door that opens
  when at least 30 consecutive damage-free kills were reached, in the
  Passage after the scoped first Prisoners' Quarters run of Dead Cells,
  each holding gems, cells and a three-choice altar.
- Excludes: a deadline that ends the attempt (`CON-068`, `CON-187`); an
  elapsed result classified into medals (`SYS-711`, `OBJ-118`); a
  checkpoint allowance (`CON-577`); a door opened by clearance (`CON-402`)
  or by a key; a single door whose predicate joins two measures; a no-hit
  door tied to a boss result.
- Parameters: measure type, comparator direction, whether equality
  satisfies the predicate, threshold value, what pauses or resets the
  measure, door count per transition, reward class and lock behaviour.
- Evidence: [Dead Cells decomposition](../games/a-f/dead-cells.md).
- Novelty: first isolated for `GAME-0282`; the gate rewards how the area
  was played without ever ending or failing the attempt, and an upper-bound
  time and a lower-bound streak are two parameter values of one predicate
  form, not two clauses.

## CON-624 — Settlement-room exit stays barred while unspent unlock currency is carried, unless the barrier is removed

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: the exit of the room where run currency is converted into
  permanent unlocks stays closed while the avatar still carries unspent
  unlock currency, so leaving ordinarily requires paying or investing every
  carried unit; the only other legal exit is the removal of the barrier
  itself, which the ruleset permits and which carries the currency onward.
- Includes: the Collector's room door in the Passage after the scoped first
  Prisoners' Quarters run of Dead Cells, which holds while any cell is
  carried and stops holding once the door has been broken.
- Excludes: an exit gated by hostile clearance (`CON-402`); an exit that
  needs a key or a purchased pass; a purchase gate requiring the listed cost
  to be affordable (`CON-191`); a deadline that ends the attempt
  (`CON-068`); a barrier that confiscates or refunds the currency; the
  damage, durability and removal of the barrier, which belong to `SYS-755`.
- Parameters: currency, what counts as spent, whether barrier removal is
  legal, any penalty attached to it and later uses of retained currency.
- Evidence: [Dead Cells decomposition](../games/a-f/dead-cells.md).
- Novelty: first isolated for `GAME-0282`; the constraint nudges spending
  with a removable barrier rather than a hard gate, so keeping the currency
  is an exceptional but legal branch.

## CON-625 — Walled floor plane with lateral displacement and automatic realignment bounds duel spacing

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Limited`
- Confidence: `Medium`
- Definition: both fighters occupy one bounded floor plane enclosed by walls;
  movement realigns each fighter toward the opponent along the current axis,
  lateral steps and walks are legal displacements off that axis which can
  take the fighter out of the path of an otherwise intersecting linear
  attack, an attack's tracking property changes how it follows that lateral
  displacement without guaranteeing contact, and a wall stops further
  displacement; whether any attack then connects, splats or opens a
  follow-up is resolved by the combat system.
- Includes: the Arena floor in TEKKEN 8's scoped offline Versus match, with
  sidestep and sidewalk against linear and homing attacks and its
  unbreakable walls.
- Excludes: a side-view line with corners and no lateral axis (`CON-443`);
  a platform surrounded by blast zones (`CON-520`); free traversal with no
  fixed opponent axis; the contact, wall-splat and follow-up resolution
  (`SYS-215`); breakable walls, floors, balconies and stage transitions,
  which are parameters of other stages.
- Parameters: floor shape and size, wall geometry, step and walk distance,
  attack tracking classes, realignment rule, wall stop and breakable
  elements.
- Evidence: [TEKKEN 8 decomposition](../games/s-z/tekken-8.md); the walled
  floor and the linear-versus-homing displacement rules rest on the
  community wiki, and the realignment on one press guide, so the gene
  carries the weakest material clause; the publisher's stage list proves
  only that Arena exists.
- Novelty: first isolated for `GAME-0283`; lateral displacement makes
  evasion a positional choice rather than a timed protected interval, and
  walls on every side replace the corner of a side-view line.

## CON-626 — Territorial construction requires a surveyed unowned system and eligible constructor

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a territorial outpost project is legal only when its target
  stellar system is fully surveyed and not already owned, an eligible
  construction vessel can receive the order and all required costs are
  payable; route distance may modify cost without being a universal adjacency
  prohibition.
- Includes: ordering the first Stellaris outpost in a fully surveyed connected
  system while the construction ship and required resources are available.
- Excludes: surveying the system; the project's ownership result; claiming
  territory by founding a city; asserting that every legal target must be
  directly adjacent when longer-range construction is merely more expensive.
- Parameters: polity, target system, survey state, ownership state, constructor,
  reachability, route distance, cost, resource availability and modifiers.
- Evidence: [Stellaris decomposition](../games/s-z/stellaris.md), with the
  precise legal predicates bounded by current corroborating written material.
- Novelty: first isolated for `GAME-0287`; full-system knowledge and neutral
  ownership jointly gate a paid mobile territorial project.

## CON-627 — Colonisation requires an eligible owned habitat and founding transport

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: colonisation may begin only at an uncolonised habitat inside an
  owned system when a compatible founding population and available colony
  transport can satisfy the habitat, reachability and commitment predicates.
- Includes: sending one Stellaris colony ship to a suitable habitable planet in
  the newly claimed system of the bounded first-colony route.
- Excludes: surveying or claiming the system; constructing the transport;
  terraforming an ineligible planet; development after establishment.
- Parameters: polity, system ownership, habitat, colonised state, habitability,
  founding species or population, transport, route and commitment cost.
- Evidence: [Stellaris decomposition](../games/s-z/stellaris.md), using official
  colonisation-state material and corroborating written eligibility rules.
- Novelty: first isolated for `GAME-0287`; ownership, habitat suitability and a
  consumable founding carrier meet at one settlement-entry predicate.

## CON-628 — In-place resurrection requires a ready charge and cleared lock

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the post-defeat command that restores the controlled body in
  place is legal only while at least one self-recovery charge is ready and the
  temporary prohibition created by the previous use has been cleared.
- Includes: Sekiro Resurrection availability after lethal defeat.
- Excludes: ally revival; checkpoint respawn; automatic extra-life settlement;
  a charge that is full but still barred by the consecutive-use lock.
- Parameters: lethal state, charge count, ready state, post-use lock, clearing
  event, confirmation window and encounter restrictions.
- Evidence: [Sekiro decomposition](../games/s-z/sekiro-shadows-die-twice.md),
  using the official PC manual's charge and post-use prohibition.
- Novelty: first isolated for `GAME-0288`; charge presence and a second live
  lock jointly govern the same optional continuation.

## CON-629 — Manual save requires an allowed campaign context

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a manual save-slot write is legal only while the campaign is in
  one of its declared save-enabled contexts; entering a prohibited authored
  scene or a restricted world region disables the command until an allowed
  context is restored.
- Includes: Persona 5 Royal saving from ordinary non-Palace contexts and from a
  Palace Safe Room, while ordinary Palace corridors and some authored story
  passages prohibit saving.
- Excludes: a hostile-proximity test at a designated fixture (`CON-621`); a
  live interaction interval and cooldown at a save station (`CON-602`);
  automatic checkpoint writing; the retained history and reload capability
  itself (`TIM-007`).
- Parameters: campaign context, region, scene state, safe zone, menu command,
  slot, enabled state and return condition.
- Evidence: [Persona 5 Royal decomposition](../games/m-r/persona-5-royal.md).
- Novelty: first isolated for `GAME-0291`; the save gate follows the current
  narrative or region context rather than one physical fixture's readiness,
  proximity, exposure interval or cooldown.

## CON-630 — Feeding requires a weakened living blood-bearing target

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the feeding command is legal only while the addressed target is
  alive, carries a drainable blood profile, remains within interaction reach and
  is at or below the ruleset's health threshold; movement, damage or another
  declared interruption can prevent completion.
- Includes: V Rising Feed availability on a living target below one quarter
  health and the uninterrupted channel before Feed or Bite settlement.
- Excludes: attacking until the threshold is reached; feeding from corpses;
  Blood Essence pickup; passive life steal; drinking a carried blood item.
- Parameters: target, living state, blood profile, health threshold, reach,
  channel, interruption and completion window.
- Evidence: [V Rising decomposition](../games/s-z/v-rising.md).
- Novelty: first isolated for `GAME-0294`; target eligibility and channel
  continuity jointly gate a blood-taking command rather than a restorative item
  cast or ordinary combat finisher.

## CON-631 — Ownership-core placement requires an eligible unclaimed territory

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a territorial ownership core can be placed only inside a
  predefined build region that is available to the acting identity, on a legal
  footprint and with the complete current construction cost; occupied or
  otherwise ineligible regions reject the claim.
- Includes: placing the first V Rising Castle Heart in an available Build
  Location with its required Stone and Blood Essence.
- Excludes: later construction already authorised inside the territory;
  configuring clan authority; placing a free-standing deployable; constructing
  an outpost in a surveyed stellar system.
- Parameters: identity, region, ownership state, footprint, material cost,
  placement preview, claim limit and rejection reason.
- Evidence: [V Rising decomposition](../games/s-z/v-rising.md).
- Novelty: first isolated for `GAME-0294`; an authored whole-territory
  availability predicate combines with a placed ownership core and its
  materials before the claim can exist.

## CON-632 — Wand activation requires ready timing and sufficient mana

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a selected wand may begin its next cast only after its current
  cast-delay or recharge gate has cleared and when its available mana can pay
  the next drawn spell group; an illegal attempt produces no cast.
- Includes: Noita starting and found wands in the scoped first-Mines descent.
- Excludes: spell preparation and concentration; ammunition magazines; editing
  the spell sequence; a cooldown that has no resource predicate.
- Parameters: selected wand, next spell group, mana cost, available mana, cast
  delay, recharge state, failed activation and readiness disclosure.
- Evidence: [Noita decomposition](../games/m-r/noita.md).
- Novelty: first isolated for `GAME-0296`; legality is computed from the next
  executable contents of a portable wand plus its two timing gates.

## CON-633 — Continued levitation requires remaining flight reserve

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the upward component of directed levitation remains legal only
  while the actor's current flight reserve is positive; at exhaustion the held
  input cannot prevent gravity-driven descent.
- Includes: crossing a first-Mines gap in Noita while preserving enough
  levitation reserve to reach support.
- Excludes: stamina needed to grip a surface; a jump count; aircraft stall;
  reserves that fund attack, defence and movement together.
- Parameters: current reserve, positive threshold, lift component, held input,
  exhausted response, gravity and support recovery condition.
- Evidence: [Noita decomposition](../games/m-r/noita.md).
- Novelty: first isolated for `GAME-0296`; exhaustion disables only sustained
  upward locomotion while horizontal motion and falling remain live.

## CON-634 — Ability use requires ready shared units and compatible action context

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an ability drawn from a shared rechargeable unit pool is legal
  only when enough pool units are currently ready and the controlled actor is
  in that ability's declared equipment, movement or recovery context.
- Includes: MONSTER HUNTER RISE Wiredash while the weapon is sheathed,
  Long Sword Silkbind while it is drawn and Wirefall after an eligible
  knockback, each requiring its declared ready Wirebug units.
- Excludes: the resulting unit consumption and recovery (`SYS-864`); ordinary
  stamina legality; an ability's individual cooldown without a shared unit
  pool; unrestricted aerial movement.
- Parameters: ability, required units, current ready units, weapon state,
  knockback state, grounded or aerial context, target or direction and
  rejected-input response.
- Evidence: [MONSTER HUNTER RISE decomposition](../games/m-r/monster-hunter-rise.md),
  using Capcom's official Wirebug Action manual.
- Novelty: first isolated for `GAME-0297`; one shared resource predicate joins
  three mutually distinct control contexts without making their movement or
  combat outcomes the same system.

## CON-635 — Animal placement requires one closed and accessible habitat

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a habitat-animal destination is eligible only when its barrier
  forms one continuous non-nested enclosure with exactly one keeper gate and
  that gate has an outward path connection usable by delivery staff.
- Includes: completing the Goodwin House Common Ostrich enclosure before
  assigning and delivering four adopted Ostriches.
- Excludes: a merely decorative fence; an enclosure with an open boundary,
  missing or duplicate gate, or disconnected staff access; species welfare
  after the animal arrives (`SYS-867`).
- Parameters: barrier loop, nesting, gate count, gate orientation, path
  connectivity, species suitability and destination validity.
- Evidence: [Planet Zoo: Console Edition decomposition](../games/m-r/planet-zoo-console-edition.md),
  using Frontier's building guide.
- Novelty: first isolated for `GAME-0298`; authored barrier geometry and
  staff-path access jointly gate the destination.

## CON-636 — Yokai responses require sufficient combat-earned Anima

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a prompted counter or attuned enemy ability is legal only when
  the shared combat-earned reserve meets that response's cost; using either
  response consumes the matching amount before another can be committed.
- Includes: Nioh 2 Burst Counter and attuned Soul Core ability spending Anima
  during the first PS4 mission.
- Excludes: Ki-priced ordinary attack or dodge; the automatic acquisition of
  Anima from melee contact; Soul Core purification and attunement; a one-use
  carried item.
- Parameters: response, cost, current Anima, shared capacity, timing window,
  consumed amount and rejected input.
- Evidence: [Nioh 2 decomposition](../games/m-r/nioh-2.md), using Koei
  Tecmo's How to Play manual and Sony's opening-hours guide.
- Novelty: first isolated for `GAME-0299`; a prompted defence and equipped
  attack compete for the same strike-earned meter.

## CON-637 — A service plate must match a live prepared-dish request

- Lifecycle: `Active`
- Claim status: `Pattern`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: a service hand-off fulfils an order only if the plate carries
  the requested dish with every required ingredient in its prepared state
  while the corresponding ticket is still active.
- Includes: chopped fish on a plate for a fish sashimi ticket or chopped
  shrimp for a shrimp sashimi ticket in Overcooked! 2 kitchen 1-1.
- Excludes: treating any raw ingredient as a completed dish; satisfying an
  expired ticket; assuming a fish plate fulfils a shrimp request; a generic
  NPC trade unrelated to a live recipe.
- Parameters: ticket identity, required ingredients, preparation flags,
  plate contents, expiry and rejection feedback.
- Evidence: [Overcooked! 2 decomposition](../games/m-r/overcooked-2.md),
  supported by two written first-kitchen descriptions.
- Novelty: first isolated for `GAME-0300`; the live service request checks
  a retained physical dish state, not an abstract recipe choice.

## CON-638 — Movement and attacks must fit one live AP balance

- Lifecycle: `Active`
- Claim status: `Pattern`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: a combatant may commit a movement segment or attack only if
  its stated Action Point cost fits the character's current AP balance;
  spending either reduces the same balance for later commands that turn.
- Includes: moving Ifan into range and attacking a main-deck Voidling during
  the Classic opening of Divinity: Original Sin 2 - Definitive Edition.
- Excludes: separate Action, Bonus Action and movement budgets (`CON-343`);
  initiative order; target-range legality handled by `CON-269`; AP refresh.
- Parameters: active character, current balance, command cost, distance,
  accepted command and remaining AP.
- Evidence: [Divinity: Original Sin 2 - Definitive Edition decomposition](../games/a-f/divinity-original-sin-2-definitive-edition.md),
  using the PC Definitive Edition AP guide.
- Novelty: first isolated for `GAME-0301`; relocation and offence compete
  under the same explicit turn budget.

## CON-639 — Pendant continuation requires remaining life capacity

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a fallen fighter may resume the same encounter with the pendant
  only while the current age remains below the declared life-capacity limit;
  after that capacity is exhausted, the revival choice is unavailable and
  defeat settles into game over.
- Includes: Sifu's first Disciple Hideout and the age-bounded pendant revival
  described by Sloclap.
- Excludes: the increasing age cost of a legal revival (`SYS-878`); a
  combat-earned charge requirement (`CON-628`); health reaching zero; a
  checkpoint respawn; assuming a precise numerical threshold without direct
  version evidence.
- Parameters: current age, age limit, death state, pending increment,
  revival eligibility and game-over condition.
- Evidence: [Sifu decomposition](../games/s-z/sifu.md), using Sloclap's
  official death-and-aging article.
- Novelty: first isolated for `GAME-0303`; the legality of immediate
  continuation is bounded by irreversibly spent age, not a rechargeable life.

## CON-640 — A pattern line accepts only one colour

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: tiles added to a nonempty staging line must have the same colour
  as tiles already present on that line.
- Includes: topping up a partially filled Azul pattern line in a later draft
  or round.
- Excludes: placing different colours in one line; a restriction on colour
  repetition across distinct pattern lines; fixed wall-cell assignment.
- Parameters: selected colour, resident colour, line and accepted count.
- Evidence: [Azul decomposition](../games/a-f/azul.md), official rules.
- Novelty: first isolated for `GAME-0304`; temporary rows retain a colour
  commitment until they complete.

## CON-641 — A wall row cannot stage a colour already tiled there

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a colour may be assigned to a pattern line only if that line's
  corresponding persistent wall row does not already contain that colour.
- Includes: rejecting a second blue staging line after its blue wall cell
  has been filled in the same Azul row.
- Excludes: blocking the same colour in other wall rows; empty pattern-line
  capacity; a purely aesthetic colour-matching preference.
- Parameters: colour, line row and occupied wall cell.
- Evidence: [Azul decomposition](../games/a-f/azul.md), official rules.
- Novelty: first isolated for `GAME-0304`; persistent wall occupancy removes
  a future staging option for that row.

## CON-642 — Pattern lines have ascending capacity with overflow to floor

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: each pattern line holds only its row-specific number of tiles;
  a drafted batch cannot overfill it and any excess or voluntarily rejected
  tiles enter the ordered floor penalty area.
- Includes: Azul pattern-line capacities 1 through 5 and the seven-slot floor.
- Excludes: spreading excess across another pattern line; making a colour
  legally stageable despite an already-filled matching wall cell; the later
  penalty debit.
- Parameters: line index, capacity, existing occupancy, batch and overflow.
- Evidence: [Azul decomposition](../games/a-f/azul.md), official rules.
- Novelty: first isolated for `GAME-0304`; batch size and unequal staging
  capacities create a forced waste trade-off.

## CON-643 — A complete wall row ends play after round settlement

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: if any player has a full five-cell horizontal wall row after
  wall tiling, the game ends after that round's scoring and floor penalties,
  instead of refilling offers for another round.
- Includes: the first completed horizontal wall row in ordinary Azul.
- Excludes: ending immediately during a player's drafting turn; a completed
  vertical column alone; score lead alone; bonus and winner ranking.
- Parameters: row length, wall occupancy, settlement phase and terminal flag.
- Evidence: [Azul decomposition](../games/a-f/azul.md), official rules.
- Novelty: first isolated for `GAME-0304`; one player's spatial completion
  closes the shared finite contest at a round boundary.

## CON-644 — Carrying an incapacitated person restricts active combat options

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: while the controlled actor physically carries an incapacitated
  person, the occupied carry pose prevents ordinary two-handed weapon use and
  narrows movement; the actor must put the subject down or complete the
  vehicle handoff before unrestricted equipment use resumes.
- Includes: pistol-only practical weapon access and constrained traversal
  while carrying injured Miller toward helicopter extraction in the first
  `Phantom Limbs` attempt of METAL GEAR SOLID V: THE PHANTOM PAIN.
- Excludes: a fixed loadout-slot limit when hands are free; carrying a small
  backpack item; permanently losing the carried primary weapon; Fulton
  extraction or loot-bag throw mechanics.
- Parameters: carried subject, posture, compatible sidearm, blocked weapon
  class, movement change, drop state and restored access.
- Evidence: [METAL GEAR SOLID V: THE PHANTOM PAIN decomposition](../games/m-r/metal-gear-solid-v-the-phantom-pain.md),
  official Xbox One carry controls and independent first-mission rescue route.
- Novelty: first isolated for `GAME-0306`; a mission-critical living burden
  changes what the same equipped character can do until handoff or drop.

## CON-645 — Water entry requires current vehicle-crossing capability

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a directly controlled ground vehicle cannot occupy a water cell
  unless its current stage state includes the declared water-crossing
  capability; losing or lacking that capability leaves water impassable.
- Includes: Tank 1990 Tank A water entry after collecting the boat bonus.
- Excludes: ordinary swimming by an avatar; permanent amphibious vehicle
  identity; a bridge that changes the terrain itself; visual water with no
  movement consequence.
- Parameters: vehicle, terrain class, required capability, grant source,
  duration, loss rule and exit behaviour.
- Evidence: [Tank 1990 decomposition](../games/s-z/tank-1990.md), using two
  independent Yanshan-family descriptions and the pinned reimplementation.
- Novelty: first isolated for `GAME-0313`; a stage bonus changes the legality
  of entering one existing terrain class without replacing that terrain.

## CON-646 — Material analysis requires an eligible sample and station charge

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a material-analysis request is legal only when the player carries
  a compatible sample whose analysis entry is not already complete and the
  addressed station has at least one available charge; an exhausted station
  rejects further samples until its timed recharge supplies another charge.
- Includes: Grounded's three-charge Resource Analyzer and the Pebblet, Plant
  Fiber and Clover Leaf analyses in the first-shelter route.
- Excludes: ordinary crafting ingredients; a scanner's spatial range;
  research-currency price; a station that accepts unlimited analysis; repeated
  reading of an already known recipe.
- Parameters: sample identity, carried quantity, analysed state, station,
  current charges, maximum charges, recharge interval and rejection feedback.
- Evidence: [Grounded decomposition](../games/g-l/grounded.md), current
  Resource Analyzer and tutorial-material references.
- Novelty: first isolated for `GAME-0314`; sample eligibility and a
  replenishing station-use stock jointly gate knowledge acquisition before the
  selected craft-and-build chain can continue.

## CON-647 — Timed driving test requires complete rest inside its goal area

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a vehicle-driving test can pass only when the complete assigned
  vehicle is stationary inside the declared goal area before its deadline;
  merely crossing the area, stopping partly outside, overrunning or timing out
  cannot satisfy the gate.
- Includes: Gran Turismo `SCUS-94194` licence B-1's 1,000-metre stopping area
  and 36-second limit.
- Excludes: a finish line that accepts a moving crossing; ordered race laps;
  ordinary parking with no deadline; a speed-zone measurement.
- Parameters: vehicle footprint, rest threshold, goal geometry, distance,
  deadline, overrun and disqualification.
- Evidence: [Gran Turismo decomposition](../games/g-l/gran-turismo.md), using
  two contemporary descriptions of the original B-1 test.
- Novelty: first isolated for `GAME-0316`; success requires simultaneous
  velocity-zero and whole-vehicle containment before a fixed time boundary.

## CON-648 — Bulky carried treasure restricts movement and equipment

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: while a declared bulky treasure object is held in the controlled
  actor's hands, sprint and ordinary incompatible equipment use are illegal;
  dropping or handing off the object restores those actions.
- Includes: carrying the Sailor's Chest during Sea of Thieves' Gold Hoarders
  Tutorial Voyage.
- Excludes: a backpack item that leaves both hands free; permanent equipment
  loss; movement slowed only by total inventory mass; carrying an incapacitated
  person under `CON-644`.
- Parameters: actor, treasure, held state, occupied hands, blocked actions,
  allowed movement, drop, handoff and restored capability.
- Evidence: [Sea of Thieves decomposition](../games/s-z/sea-of-thieves.md),
  using the official Pirate Academy movement and treasure-carry rules.
- Novelty: first isolated for `GAME-0319`; one free world object temporarily
  narrows the same pirate's locomotion and tool vocabulary through hand occupancy.

## CON-649 — Invitation hand-in requires a previously uncredited species

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a specimen can increase one open-ended invitation quota only if
  it belongs to an eligible creature category and its species identity is not
  already present in that recipient's retained contribution set.
- Includes: Tom Nook accepting five different fish or bug species toward
  inviting Blathers in Animal Crossing: New Horizons.
- Excludes: a disclosed fixed species checklist; a museum's later permanent
  collection; scalar item count; repeated copies satisfying multiple slots.
- Parameters: specimen, category, species identity, recipient, retained set,
  quota, duplicate response and eligibility feedback.
- Evidence: [Animal Crossing: New Horizons decomposition](../games/a-f/animal-crossing-new-horizons.md),
  using three corroborating first-day and museum routes.
- Novelty: first isolated for `GAME-0320`; eligibility is set novelty within
  broad categories, not membership in a pre-authored visible slot schema.

## CON-650 — Clear-gem credit requires every counted crate and an unbroken checkpoint run

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the original level may award its crate-clear gem only when every
  qualifying counted crate has been destroyed and the current eligible run has
  not lost a life after checkpoint activation; the ordinary level exit remains
  legal when this optional predicate fails.
- Includes: the clear-gem predicate in original Crash Bandicoot's scoped North
  American `N. Sanity Beach` route.
- Excludes: requiring the gem for ordinary level completion; iron or otherwise
  non-counting crates; later coloured-gem route access; remake death handling;
  a score threshold.
- Parameters: level, qualifying set, destroyed set, checkpoint activation,
  life-loss boundary, gem eligibility, ordinary exit and settlement order.
- Evidence: [Crash Bandicoot decomposition](../games/a-f/crash-bandicoot.md),
  using the original PlayStation manual and corroborating written route.
- Novelty: first isolated for `GAME-0326`; optional reward eligibility couples
  exhaustive mutable-world accounting to survival after an in-level recovery
  anchor without blocking the underlying exit.

## CON-651 — Ship route requires reachable target and powered grav state

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a selected interplanetary or intersystem ship route is legal only
  when its destination is currently reachable and the ship's grav-drive power,
  jump range and fuel-range conditions satisfy the route.
- Includes: powering the Frontier grav drive and committing the eligible Kreet
  to Jemison route in Starfield's `One Small Step`.
- Excludes: direct throttle flight; local avatar fast travel; a discovered target
  beyond current jump range; permanent ship-part installation.
- Parameters: destination, route distance, drive power, spool time, jump range,
  fuel range, obstruction and rejection reason.
- Evidence: [Starfield decomposition](../games/s-z/starfield.md).
- Novelty: first isolated for `GAME-0331`; destination knowledge alone does not
  make a persistent ship route legal without compatible live travel state.

## CON-652 — Fit same-type creature troops into seven force slots

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a hero army or town garrison may occupy at most seven troop slots;
  each occupied slot contains one creature type, compatible types may merge and
  a field hero must retain at least one troop.
- Includes: Heroes of Might and Magic III: Complete armies and garrisons.
- Excludes: seven individual characters; inventory slots; mixed creature types
  in one troop; an empty roaming hero.
- Parameters: force, slot count, occupied slots, creature type, troop count,
  merge compatibility, empty slot and minimum field army.
- Evidence: [Heroes of Might and Magic III: Complete decomposition](../games/g-l/heroes-of-might-and-magic-iii-complete.md).
- Novelty: first isolated for `GAME-0332`; capacity binds typed quantity stacks,
  not individual members or generic inventory objects.

## CON-653 — Restrict active-troop actions by schedule, hex reach and target legality

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a battle troop may act only on its scheduled turn and only through
  reachable unblocked hexes or a legal target within its current movement,
  melee, ranged, ammunition and state restrictions.
- Includes: manual Heroes of Might and Magic III: Complete tactical battles.
- Excludes: campaign-map movement; free real-time orders; attacks through blocked
  geometry; ranged fire with no ammunition.
- Parameters: active troop, speed turn, footprint, blocked hex, movement range,
  target, adjacency, ranged eligibility, ammunition and disabled state.
- Evidence: [Heroes of Might and Magic III: Complete decomposition](../games/g-l/heroes-of-might-and-magic-iii-complete.md).
- Novelty: first isolated for `GAME-0332`; one scheduled stack's legal action
  set jointly depends on hex reach, attack mode and live troop state.

## CON-654 — Tracked attraction construction obeys geometry and clearance rules

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: each custom attraction segment must be supported by its ride
  type, connect at a compatible direction and height, fit current terrain and
  clearance, and satisfy any declared station, circuit or endpoint rule before
  the completed geometry can operate.
- Includes: Steel Mini Roller Coaster direction/grade limits, support height,
  non-intersecting clearance, station and closed-loop construction in
  RollerCoaster Tycoon Deluxe's Forest Frontiers tutorial route.
- Excludes: guest-path connectivity (`CON-655`); cash solvency (`CON-171`);
  vehicle motion after construction; aesthetic ride quality.
- Parameters: ride type, segment, direction, height, terrain, support limit,
  clearance, station count, circuit/endpoint rule and rejection feedback.
- Evidence: [RollerCoaster Tycoon Deluxe decomposition](../games/m-r/rollercoaster-tycoon-deluxe.md),
  using the official Steam-hosted 2003 manual.
- Novelty: first isolated for `GAME-0335`; legality is typed attraction
  geometry rather than generic network adjacency or pedestrian reachability.

## CON-655 — Guest service requires connected entrance, queue and exit access

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an attraction can receive and release guests only when its
  entrance is joined to the public path through a queue and its exit has a
  traversable public-path connection; disconnected service remains unusable
  even if the attraction geometry itself is complete.
- Includes: Forest Frontiers fixed rides and roller coaster requiring a queue
  to the entrance and an ordinary path from the exit in RollerCoaster Tycoon
  Deluxe.
- Excludes: whether track geometry is legal (`CON-654`); path construction
  itself (`ACT-455`); a guest voluntarily refusing an accessible attraction;
  staff-only repair reachability.
- Parameters: attraction, entrance, queue graph, public path, exit, connection,
  traversability and rejected service state.
- Evidence: [RollerCoaster Tycoon Deluxe decomposition](../games/m-r/rollercoaster-tycoon-deluxe.md),
  using the official Steam-hosted 2003 manual.
- Novelty: first isolated for `GAME-0335`; attraction service joins two
  differently typed path interfaces rather than requiring generic adjacency.

## CON-656 — Learned move use requires remaining PP

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a learned battle move can be selected only while its current PP
  is positive and it is not disabled; each ordinary use spends one PP, and the
  rules substitute Struggle when no usable learned move remains.
- Includes: move selection and PP decrement in the scoped original Pokémon Red
  Version route.
- Excludes: health cost; item quantities; time-only cooldowns; a move absent
  from the current creature's learned set.
- Parameters: creature, learned move, current and maximum PP, disabled state,
  decrement timing, usable-set predicate and fallback move.
- Evidence: [Pokémon Red Version decomposition](../games/m-r/pokemon-red-version.md),
  using the pinned battle and PP routines and original manual.
- Novelty: first isolated for `GAME-0336`; the per-move finite resource
  persists with the creature between battles rather than refreshing per turn.

## CON-657 — Clue-encoded branch sequence gates a concealed destination

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: one authored destination becomes reachable only after the
  controlled traveller takes the complete finite sequence of local route
  branches encoded by a previously inspectable clue; a partial or different
  branch order cannot satisfy that destination gate.
- Includes: following the nine first-word directions from the purchased map to
  the treasure clearing in the original EGA The Secret of Monkey Island.
- Excludes: entering symbolic directions without moving; passing race
  checkpoints in order; following a visible waypoint line; selecting a named
  destination that resolves the route automatically.
- Parameters: clue, branch alphabet, ordered sequence, start locus, partial
  progress, mismatch response, destination and reset boundary.
- Evidence: [The Secret of Monkey Island decomposition](../games/s-z/the-secret-of-monkey-island.md),
  using two independently agreeing written routes; no executable run observed.
- Novelty: first isolated for `GAME-0343`; the route itself is the submitted
  ordered answer, but each symbol is realised as locomotion through an authored
  branch rather than a command-code input.

## CON-658 — Each active target permits three shots before its timed escape

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: one active target opportunity accepts at most three trigger
  attempts during its short flight interval. The first credited hit
  immediately settles that target and leaves no further legal attempt on it.
  Otherwise, three failed attempts or expiry settle one target-terminal MISS
  and forbid another attempt at that target. An earlier non-hit trigger alone
  leaves the opportunity open while both time and shots remain; its
  failed-shot count is not the round's terminal-target MISS count.
- Includes: each one-at-a-time duck opportunity in original Duck Hunt Game A.
- Excludes: a shared magazine across several targets; ammunition that can be
  reloaded during the opportunity; an unlimited shot stream; the round-level
  minimum hit quota; Game B's three shots shared by two simultaneous ducks.
- Parameters: shots per opportunity, current shot count, flight duration, hit
  terminal, timeout terminal, exhaustion terminal and successor target.
- Evidence: [Duck Hunt decomposition](../games/a-f/duck-hunt.md), using
  Nintendo's original instructions and preserved English NES manual.
- Novelty: first isolated for `GAME-0345`; both a small action allowance and
  an independent live deadline close the same target-local opportunity.

## CON-659 — Graffiti requires an eligible marked surface and sufficient spray

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a graffiti attempt can begin and settle only while the addressed
  incomplete marked surface is within the declared interaction relation and
  carried spray stock meets that surface size's required frame count; otherwise
  the point remains unchanged and uncredited.
- Includes: small, large and x-large graffiti legality in the bounded Xbox 360
  Jet Set Radio opening.
- Excludes: the later stock debit and surface transition; character-wide carry
  capacity by itself; painting any unmarked geometry; a score threshold; a
  generic inventory-item prerequisite with no sized world target.
- Parameters: surface mark, completion state, range/contact, size, required
  frames, carried frames, character capacity and rejected attempt.
- Evidence: [Jet Set Radio decomposition](../games/g-l/jet-set-radio.md), using
  the inherited original instruction booklet and corroborated Xbox 360 route.
- Novelty: first isolated for `GAME-0350`; one live world interaction binds a
  typed spatial target to a size-derived consumable threshold.

## CON-660 — Companion ingestion requires reach, eligibility and free mouth state

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a mounted companion can ingest a world body only while that body
  is eligible and intersects the commanded ingestion reach, and cannot accept
  a second mouth-held body until the first is expelled, swallowed or otherwise
  cleared; expulsion likewise requires a currently held eligible body.
- Includes: Yoshi tonguing reachable berries or eligible Koopa shells and
  holding only one shell at a time in the bounded Super Mario World packet.
- Excludes: the typed effect after legal ingestion; ordinary player pickup;
  unlimited inventory capacity; mount availability; targets the source rules
  explicitly reject from ingestion.
- Parameters: companion, reach volume, target type, eligibility predicate,
  mouth occupancy, held body, ingest request, expel request and rejection.
- Evidence: [Super Mario World decomposition](../games/s-z/super-mario-world.md),
  using Nintendo's original manual and the pinned North American disassembly.
- Novelty: first isolated for `GAME-0354`; one companion-specific interaction
  joins spatial targeting to an exclusive transient body slot rather than a
  general inventory or action-state limit.

## CON-661 — Emotional baggage accepts only its matching luggage tag

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: one collectible luggage tag can settle only with the emotional-
  baggage body of the same declared type inside the current mind; another tag
  or an unmatched bag leaves both states unresolved.
- Includes: matching a steamer-trunk tag to the steamer trunk, or another of
  the five exact tag/bag types, in Psychonauts.
- Excludes: connecting two same-colour board endpoints; arbitrary nearest-
  neighbour matching; collecting the tag by itself; the reward for completing
  every baggage pair; consuming an interchangeable key at a generic lock.
- Parameters: mind, tag type, bag type, carried or credited tag state, reach,
  accepted identity, rejected identity and matched result.
- Evidence: [Psychonauts decomposition](../games/m-r/psychonauts.md), using
  Double Fine's original English Xbox manual and the written `Basic Braining`
  route.
- Novelty: first isolated for `GAME-0358`; a separately collected typed token
  reunites with one corresponding distressed world body rather than opening a
  lock or completing a path.

## CON-662 — Turbo and authored manoeuvres share one bounded energy reserve

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a turbo burst or eligible preprogrammed aircraft manoeuvre is
  legal only while the one common special-energy reserve contains the amount
  required by that request, so spending it on either action can temporarily
  withhold the other until recovery.
- Includes: preserving the brown special-manoeuvre energy bar between turbo and
  special moves during the bounded original-Xbox `The Morning After` mission.
- Excludes: independent cooldowns; finite secondary ammunition; permanent fuel;
  allocating craft power among engines, weapons and shields; one unlimited
  scripted boost.
- Parameters: reserve, capacity, requested action, cost or drain, current
  amount, acceptance, rejection and recovery threshold.
- Evidence: [Crimson Skies: High Road to Revenge decomposition](../games/a-f/crimson-skies-high-road-to-revenge.md),
  using Prima's flight-system and first-mission descriptions.
- Novelty: first isolated for `GAME-0359`; the legality boundary joins two
  distinct arcade-flight commands to one shared replenishing reserve.

## CON-663 — Allow only one active player projectile

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a new player fire request is legal only when the carrier's one
  player-projectile channel is idle; a launched projectile must hit, collide
  with cover or another projectile, or leave its playfield before the channel
  becomes available again.
- Includes: the laser base's single upward shot channel in Taito's bounded
  original Space Invaders first rack.
- Excludes: finite ammunition with several shots simultaneously in flight;
  weapon cooldown alone; a three-shot target-local allowance; one projectile
  per turn in a stopped simulation; hostile projectile-channel limits.
- Parameters: fire request, active flag, projectile, hit, cover collision,
  projectile collision, boundary exit, settlement delay and next eligibility.
- Evidence: [Space Invaders decomposition](../games/s-z/space-invaders.md),
  using the annotated related-program disassembly and Taito's fire control.
- Novelty: first isolated for `GAME-0360`; the restriction is persistent
  concurrency occupancy rather than ammunition quantity, cooldown or a fixed
  attempt budget.

## CON-664 — Limit deliveries by frame with a final-frame fill exception

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: an ordinary ten-pin frame permits at most two deliveries and
  ends after a first-ball strike or a completed second delivery; the tenth
  frame permits only the additional fill deliveries earned by a strike or
  spare, without creating another frame.
- Includes: ten-frame Wii Sports Bowling delivery eligibility and the
  final-frame exception.
- Excludes: a finite stock of independently replenished balls (`CON-164`);
  a fixed number of throws regardless of pinfall; unlimited retry of a frame.
- Parameters: frame number, first-delivery pinfall, second-delivery pinfall,
  strike, spare, fill eligibility, remaining deliveries and terminal state.
- Evidence: [Wii Sports decomposition](../games/s-z/wii-sports.md), using
  Nintendo's ten-frame game statement and United States Bowling Congress
  scoring rules as bounded corroboration.
- Novelty: first isolated for `GAME-0364`; allowed shot count changes with
  frame index and pinfall rather than with a carried projectile inventory.

## CON-665 — Keep sustained skateboard tricks inside a live balance range

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: an unassisted rail grind or manual remains valid only while its
  moving balance state stays within the allowed range; exceeding the range
  causes a bail and breaks the unbanked trick chain.
- Includes: ordinary Warehouse Tour grinds and manuals in Tony Hawk's Pro
  Skater 1 + 2 with Perfect Balance and No Bails assists off.
- Excludes: a permanent stamina budget; a single fixed-time button window;
  assisted perfect balance; wiping score already banked by earlier landings.
- Parameters: trick mode, balance range, drift, correction, duration, bail
  threshold, unbanked chain and prior settled score.
- Evidence: [Tony Hawk's Pro Skater 1 + 2 decomposition](../games/s-z/tony-hawks-pro-skater-1-plus-2.md),
  using Activision's balance-meter and assist specifications, corroborated by
  the controls/tutorial description; exact drift coefficients are unknown.
- Novelty: first isolated for `GAME-0365`; contact-trick continuation has a
  live, correctable validity boundary separate from chain scoring.

## CON-666 — End a timed park session without erasing earned goals

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: a fixed park-run countdown ends the current skating attempt at
  expiry, but any independently completed Tour goals remain credited for
  later runs rather than requiring every goal in that one attempt.
- Includes: the two-minute Warehouse Tour run in Tony Hawk's Pro Skater 1 + 2.
- Excludes: Free Skate without a timer; Speed Runs that reset all goals;
  a deadline whose expiry declares the entire campaign lost (`CON-068`);
  a competition park's medal format.
- Parameters: park, initial duration, running clock, expiry, credited goals,
  remaining goals and another-run eligibility.
- Evidence: [Tony Hawk's Pro Skater 1 + 2 decomposition](../games/s-z/tony-hawks-pro-skater-1-plus-2.md),
  using Activision's Tours rules and a corroborating Warehouse goal guide.
- Novelty: first isolated for `GAME-0365`; a session-level deadline settles
  partial persistent objectives rather than a binary complete-or-fail state.

## CON-667 — Opponent-relative open floor allows lateral fight displacement

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Limited`
- Confidence: `Medium`
- Definition: two fighters maintain an opponent-relative combat axis on an
  open floor while a lateral step can change their alignment and make a
  previously lined-up attack miss; ordinary fight settlement has no wall-stop
  or ring-out terminal in this bounded arena.
- Includes: Tekken 3 PlayStation Arcade sidestep and circling, with classic
  wall-less Tekken stage behaviour conservatively treated as secondary.
- Excludes: a bounded side-view line with corners (`CON-443`); a walled 3D
  plane with wall-splat or break transitions (`CON-625`); free exploration
  without a fixed opponent axis; automatic proof that all attacks miss after
  any sidestep.
- Parameters: two-body spacing, relative axis, lateral direction and extent,
  attack alignment, body realignment and stage backdrop.
- Evidence: [Tekken 3 decomposition](../games/s-z/tekken-3.md); Namco's
  manual documents lateral circling, while the wall-less classification is
  independently secondary and has not been directly measured on the disc.
- Novelty: first isolated for `GAME-0366`; lateral evasion matters without
  the walled-space decisions of the later Tekken 8 carrier.

## CON-668 — Protected target layers gate disabling power effects

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a target with an active shield, armour or biotic barrier cannot
  receive a power's declared health-only or incapacitating effect until its
  applicable protective resistance is depleted, even when the target is in
  range and the power is ready.
- Includes: Mass Effect 2 enemies whose shield or armour must be removed
  before health-affecting control powers can disable them in the bounded
  Lazarus and Freedom's Progress encounters.
- Excludes: ordinary damage passing through a shield into health; a power
  blocked solely by cooldown, line of sight or target range; treating every
  power as ineffective against every protection type.
- Parameters: target, resistance type and remaining value, power effect type,
  health eligibility and allowed or rejected result.
- Evidence: [Mass Effect 2 (Legendary Edition) decomposition](../games/m-r/mass-effect-2-legendary-edition.md),
  using the official Mass Effect 2 Xbox manual's enemy-resistance rule and
  EA's Legendary Edition gameplay-calibration account.
- Novelty: first isolated for `GAME-0367`; existing layered-damage genes
  describe where damage lands, not which otherwise ready control effect is
  illegal before a target's protection is stripped.

## CON-669 — New-tile claim requires an unoccupied connected feature

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a follower may be placed only on a feature of the tile just
  committed and only if its entire already-connected feature has no follower
  of any player at that moment; at most one follower may be deployed in a turn.
- Includes: Carcassonne city, road, monastery and farmer field claims;
  independently claimed features may join on a later tile without violating
  the earlier placement rule.
- Excludes: prohibiting later joins of already claimed features; a permanent
  one-follower maximum on a merged feature; merely requiring a free board cell.
- Parameters: connected-feature relation, claim time and feature type.
- Evidence: [Carcassonne decomposition](../games/a-f/carcassonne.md), using
  Z-Man's main rules and farmer supplement.
- Novelty: first isolated for `GAME-0369`; legality is checked against the
  entire connected feature, not the new tile alone.

## CON-670 — Finite reusable follower reserve gates new claims

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a player can deploy a follower only while one remains in that
  player's finite personal supply; ordinary scored-feature followers return
  for reuse, while farmers remain committed until final scoring.
- Includes: each Carcassonne player keeping seven deployable meeples after
  assigning the eighth to the score track.
- Excludes: permanent consumption of every claimed piece; borrowing another
  player's marker; treating the score-track marker as deployable.
- Parameters: initial reserve, deployed followers, return events and marker
  classes.
- Evidence: [Carcassonne decomposition](../games/a-f/carcassonne.md), using
  Z-Man's main rules and farmer supplement.
- Novelty: first isolated for `GAME-0369`; scored workers recycle but farmer
  commitments stay out of the reserve.

## CON-671 — Exhaustible unreplenished shared tile supply ends play

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: turns draw from one finite, unreplenished shared tile supply;
  an unplaceable drawn tile is discarded and another is drawn, and exhaustion
  triggers final scoring rather than a solo failure.
- Includes: the 71 face-down land tiles remaining after Carcassonne's start
  tile is placed, with the River tiles excluded from this packet.
- Excludes: a replenishable quest stack (`CON-059`); an action budget whose
  exhaustion means immediate failure (`CON-020`); optional tile skipping.
- Parameters: starting tile, draw count, forced-discard condition, remaining
  supply and final-scoring trigger.
- Evidence: [Carcassonne decomposition](../games/a-f/carcassonne.md), using
  Z-Man's English main rules.
- Novelty: first isolated for `GAME-0369`; exhaustion produces competitive
  score settlement rather than a solo failure.

## CON-672 — Furnished medical room and qualified worker gate service

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a medical service is available only when its room has a legal
  footprint, valid access and required furnishings and an eligible worker
  with the room's required role or skill is present.
- Includes: Theme Hospital level-one Pharmacy with a nurse, Psychiatry with
  a psychiatrist, and a GP's Office with a doctor after room construction.
- Excludes: a decorative unfurnished floor outline; assuming an ordinary
  doctor can perform a specialist psychiatric cure; construction payment
  alone (`CON-171`); later-level surgery and research.
- Parameters: room type, footprint, door, furnishing, worker role, skill,
  presence, accessible queue and enabled service.
- Evidence: [Theme Hospital decomposition](../games/s-z/theme-hospital.md),
  using the original PC manual's room and staff requirements.
- Novelty: first isolated for `GAME-0370`; physical commissioning and
  professional qualification are conjunctive gates on one service.

## CON-673 — Camera may turn but cannot steer an authored moving course

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: during a bounded photo excursion, the carrier advances along
  an authored route; the player may aim or look around, but those inputs do
  not steer off the route or indefinitely preserve a passed scene window.
- Includes: original Pokémon Snap's ZERO-ONE travelling through Beach while
  the photographer looks around; looking behind slows but does not reverse it.
- Excludes: directly steering a vehicle; drawing a transport line; a Walker
  whose route changes when the player rotates world perspective (`CON-143`).
- Parameters: authored course, carrier position, forward rate, look angle,
  slowdown condition, missed opportunity and goal gate.
- Evidence: [Pokémon Snap decomposition](../games/m-r/pokemon-snap.md), using
  Nintendo's original instruction booklet, pp. 12–14 and 20–21.
- Novelty: first isolated for `GAME-0371`; observation direction is under
  player control while physical course progression is not.

## CON-674 — One moving excursion has a finite photographic roll

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a new excursion begins with a fixed exposure allowance; every
  committed shutter uses one exposure and no additional photo can be taken
  in that excursion after the allowance is exhausted.
- Includes: the original Pokémon Snap course roll of 60 pictures and the
  on-screen remaining-film count.
- Excludes: rechargeable camera battery and processing delay in Dead Rising;
  permanent album storage limit; a combat-ammunition pool.
- Parameters: starting exposures, used count, remaining count, shutter
  eligibility, course reset and end-of-roll handling.
- Evidence: [Pokémon Snap decomposition](../games/m-r/pokemon-snap.md), using
  Nintendo's original instruction booklet, pp. 14–15.
- Novelty: first isolated for `GAME-0371`; capture scarcity is an
  excursion-local opportunity budget independent of later curation.

## CON-675 — Appraisal accepts at most one candidate per subject type

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: post-session expert appraisal accepts at most one selected
  captured frame for each identified subject type in that check, even when
  the session contains multiple exposures of the same type.
- Includes: Professor Oak's one-picture-per-Pokémon rule in Camera Check.
- Excludes: limiting the number of shutter exposures (`CON-674`); optional
  Album storage; a permanent one-picture lifetime limit, because a later
  course can submit a better replacement.
- Parameters: subject type, captured frames, current selection, replacement
  mark, submission set and next-session eligibility.
- Evidence: [Pokémon Snap decomposition](../games/m-r/pokemon-snap.md), using
  Nintendo's original instruction booklet, pp. 14–17.
- Novelty: first isolated for `GAME-0371`; finite acquisition and
  per-species appraisal cardinality are separate restrictions.

## CON-676 — Long notes and chords require continuous fret hold after the strum

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: after a valid strum starts a sustained chart note or chord, every
  required fret must remain held until its long-note tail has played through;
  hitting the head alone does not satisfy the full sustain.
- Includes: Guitar Hero III's single-note and chord sustain rules in the Easy
  Quick Play chart.
- Excludes: simply holding frets without the initiating strum; an
  instantaneous chord with no sustain; optional Whammy Bar expression.
- Parameters: note start, required fret-lane set, sustain duration, release time and
  credited held segment.
- Evidence: [Guitar Hero III decomposition](../games/g-l/guitar-hero-iii-legends-of-rock.md),
  Activision's PlayStation 3 instruction booklet, pp. 8–9.
- Novelty: first isolated for `GAME-0372`; successful onset and continued
  physical hold are separate obligations of one chart event.

## CON-677 — Mouth and relative size restrict cell feeding

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a cell can obtain food only through a compatible mouth, and a
  predatory cell's live prey must be no larger than the predator; contact with
  an incompatible food source cannot replace that feeding path.
- Includes: Spore Cell-stage herbivorous plant feeding and carnivorous feeding
  on cells of the same or smaller size.
- Excludes: treating a non-mouth collision as a meal; a universal diet
  independent of the equipped mouth; a claim about exact prey-size ratios.
- Parameters: mouth type, plant or cell food, relative body size and contact.
- Evidence: [Spore decomposition](../games/s-z/spore.md), original EA manual,
  pp. 18–19 and 30–31.
- Novelty: first isolated for `GAME-0373`.

## CON-678 — Cell-editor placement requires discovery, budget and valid form

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a proposed functional cell part can be committed only if that
  type is available, the lineage can pay its DNA cost, its location is legal
  and the resulting form remains within the editor's complexity limit.
- Includes: a collected Spore cell part remaining unavailable until the next
  Cell Creator visit, a red-highlighted invalid location and the DNA and
  complexity meters constraining saved part layouts.
- Excludes: cosmetic paint, which has no currency cost; assuming every
  discovered part is already mounted; a fixed equipment-slot limit.
- Parameters: unlock state, part price, DNA reserve, placement validity,
  complexity capacity and refund.
- Evidence: [Spore decomposition](../games/s-z/spore.md), original EA manual,
  pp. 12–13 and 18–19.
- Novelty: first isolated for `GAME-0373`.

## CON-679 — Species arrival and residence require different garden conditions

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an individual piñata may advance only through the species-specific appearance, visit and residence condition gates; satisfying a weaker gate never substitutes for the stronger residency gate.
- Includes: the separate stage requirements inspected through Condition Status in the original Viva Piñata.
- Excludes: treating any visible wild visitor as resident; a fixed universal grass percentage for all species; housing or romance as universal prerequisites for first residency.
- Parameters: species, stage, plants, neighbours, food, garden conditions and satisfied predicates.
- Evidence: [Viva Piñata decomposition](../games/s-z/viva-pinata.md), original Xbox 360 booklet pp. 16–17.
- Novelty: first isolated for `GAME-0375`; staged species habitat eligibility differs from `CON-635`'s fenced zoo transfer and `CON-230`'s crop viability.

## CON-680 — Rolling pickup requires sufficient relative body size

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a loose world object can adhere to the directly steered
  collection body only once that body's current measured size is sufficient
  relative to the object's pickup requirement; contact with a too-large
  object does not collect it.
- Includes: a small Make a Star 1 katamari passing a large household object
  and later collecting larger eligible items after growing on smaller ones.
- Excludes: `CON-677`'s mouth- and diet-specific live prey rule; a fixed
  inventory-slot capacity; a claim about an exact hidden size ratio for every
  object; wall collision damage.
- Parameters: current diameter, object-specific threshold, eligibility and
  contact result.
- Evidence: [Katamari Damacy REROLL decomposition](../games/g-l/katamari-damacy-reroll.md),
  Bandai Namco's small-to-large collection description and a first-hand
  REROLL stage report.
- Novelty: first isolated for `GAME-0376`; the same object changes from an
  obstruction to attachable body material as the controlled ball grows.

## CON-681 — Hex-network building requires connected legal geometry

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a new road must occupy an empty eligible edge connected to the builder's network, a new settlement must occupy an empty eligible vertex at least two edges from every existing settlement or city and connect to the builder's road, and a city replaces an owned settlement.
- Includes: CATAN base-game road, distance and city-upgrade legality.
- Excludes: an ordinary new settlement without a supporting road; adjacent settlements at neighbouring vertices; a city built directly on vacant ground.
- Parameters: hex graph, edge/vertex occupancy, ownership, distance, road connection and upgrade site.
- Evidence: [CATAN decomposition](../games/a-f/catan.md), official base rules.
- Novelty: first isolated for `GAME-0377`; build legality joins edge reach, vertex spacing and owned upgrade provenance.

## CON-682 — Construction requires typed cards and available pieces

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a paid building or development purchase is available only when the player can return its exact typed resource cards and an appropriate personal piece or deck card remains in supply.
- Includes: CATAN road, settlement, city and development-card costs and finite stocks.
- Excludes: a free road placed by a development card; paying an interchangeable generic currency; exceeding a personal piece limit.
- Parameters: construction type, cost vector, hand contents, piece reserve and deck count.
- Evidence: [CATAN decomposition](../games/a-f/catan.md), official base rules.
- Novelty: first isolated for `GAME-0377`; typed hand resources price spatial pieces and concealed deck purchases.

## CON-683 — Harbour ownership unlocks a better bank ratio

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a player may use a general or resource-specific maritime trade discount only while owning a settlement or city at the corresponding harbour vertex; otherwise the base bank rate applies.
- Includes: CATAN 3:1 generic and 2:1 specific harbours, alongside unrestricted 4:1 exchange.
- Excludes: a road merely reaching a harbour; domestic bargains; a 2:1 rate for a nonmatching resource.
- Parameters: harbour type, owned adjacent building, offered resource, rate and bank stock.
- Evidence: [CATAN decomposition](../games/a-f/catan.md), official base rules.
- Novelty: first isolated for `GAME-0377`; exchange efficiency is gated by an owned coastal board location.

## CON-684 — Development play obeys turn and purchase timing

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: at most one knight or progress development card may be played during one's turn and no such card may be played on the turn it was bought, while victory-point reveal follows the printed winning-claim exception.
- Includes: CATAN base-game development play timing and hidden winning-point cards.
- Excludes: unlimited card chaining; playing a newly bought knight; treating an unrevealed point card as a public effect.
- Parameters: active turn, card type, purchase turn, prior card play and victory threshold.
- Evidence: [CATAN decomposition](../games/a-f/catan.md), official base rules.
- Novelty: first isolated for `GAME-0377`; acquisition timing constrains strategic card effects separately from their resource price.

## CON-685 — Leaving supported course geometry ends the attempt

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a moving stage body remains viable only while supported by the
  authored playfield; departing the course into open space ends the current
  attempt before its goal is reached.
- Includes: the monkey-containing ball falling from Super Monkey Ball 2's
  Story Mode platform during the scoped first-stage attempt.
- Excludes: harmless contact with a platform wall; a recoverable fall that
  resumes at a checkpoint within the same attempt; timer expiry, which is a
  separate deadline constraint; loss of a finite Challenge Mode monkey.
- Parameters: support boundary, falling threshold, stage state, goal contact
  order and retry policy after the failed attempt.
- Evidence: [Super Monkey Ball 2 decomposition](../games/s-z/super-monkey-ball-2.md),
  original GameCube manual p. 9.
- Novelty: first isolated for `GAME-0378`; spatial support loss is an
  immediate local terminal even in Story Mode with unlimited new attempts.

## CON-686 — Only the scheduled worm can spend the team turn

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: when manual Worm Select is disabled, only the team's scheduled
  living worm can move and use its one committed weapon opportunity during
  that timed turn; walking alone does not choose a different worm.
- Includes: no-Worm-Select rotation and weapon commitment in the scoped Worms
  Armageddon offline match.
- Excludes: manual selection of any teammate, a team-wide action-point pool,
  simultaneous orders and a separate weapon shot by every worm in one turn.
- Parameters: team, scheduled worm, living roster, turn clock, selected weapon
  and commitment state.
- Evidence: [Worms Armageddon decomposition](../games/s-z/worms-armageddon.md),
  Team17 manual pp. 3, 6, 10 and 33.
- Novelty: first isolated for `GAME-0379`; an exclusive team turn controls
  one rotating member rather than the full team roster.

## CON-687 — Next puzzle hint requires a coin and an unrevealed tier

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: one optional authored puzzle hint is purchasable only when a
  hint coin remains and the next ordered hint has not already been revealed;
  each purchase consumes one coin and advances one hint tier.
- Includes: the first three hints available in the scoped Professor Layton
  opening puzzle when the player has sufficient coins.
- Excludes: free automatic clue revelation, an unlimited hint stream,
  purchasing the third clue before the first, or spending picarats as coins.
- Parameters: coin balance, hint tier, revealed-hint count and maximum tier.
- Evidence: [Professor Layton and the Curious Village
  decomposition](../games/m-r/professor-layton-and-the-curious-village.md),
  Nintendo manual pp. 9–10.
- Novelty: first isolated for `GAME-0380`; clue order and finite coin stock
  jointly constrain optional information access.

## CON-688 — Early mission departure evaluates unfinished objectives as failure

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: a reachable mission departure may end the attempt before every
  declared mandatory subobjective is complete; the terminal evaluates the
  unresolved checklist as failure rather than blocking physical departure.
- Includes: the Secret Agent Dam bungee-platform jump before all four alarms
  have been neutralised in GoldenEye 007.
- Excludes: exits that stay locked until every target is resolved (`CON-593`);
  an optional bonus left unclaimed; aborting from a pause menu; zero-health
  defeat before reaching the exit.
- Parameters: required objective set, completion flags, reachable departure,
  early-exit action and terminal success evaluation.
- Evidence: [GoldenEye 007 decomposition](../games/g-l/goldeneye-007.md),
  original N64 Secret Agent Dam objective guides and mission-end warning.
- Novelty: first isolated for `GAME-0381`; checklist completion controls the
  *result* of an available exit, not whether the exit can be entered.

## CON-689 — Manual race boost unlocks only after the first lap

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a manual acceleration-burst request is invalid throughout the
  first lap of a race and becomes eligible only after that lap is completed,
  even when the machine still has enough energy to pay for it.
- Includes: F-Zero GX's official first-lap booster prohibition in every
  Grand Prix race, applied here to Twist Road.
- Excludes: a dash plate's course-supplied speed effect; rejecting boost
  solely because energy is empty; a cooldown after a prior boost.
- Parameters: current lap, completed first-lap boundary, boost input,
  energy availability and eligibility transition.
- Evidence: [F-Zero GX decomposition](../games/a-f/f-zero-gx.md), Nintendo's
  original instruction booklet, official rules section 4-1.
- Novelty: first isolated for `GAME-0384`; a race-progress milestone gates a
  resource-backed command independently of the reserve's current amount.

## CON-690 — Unsupported court challenges exhaust finite defense marks

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a penalised unsupported testimony/evidence challenge or
  specified wrong court answer consumes one visible defense mark; once the
  finite allowance is exhausted, the current trial ends with a guilty
  verdict rather than allowing unlimited speculative objections.
- Includes: the original DS first case's five visible exclamation marks and
  guilty game over after enough wrong challenges.
- Excludes: every ordinary statement press consuming a mark; a real-time
  deadline; a reversible free undo; the later games' differently presented
  court confidence systems.
- Parameters: initial mark count, remaining count, penalised input classes,
  decrement amount, zero threshold and reload boundary.
- Evidence: [Phoenix Wright: Ace Attorney decomposition](../games/m-r/phoenix-wright-ace-attorney.md),
  the contemporary original-DS GameSpot review and first-case written route.
- Novelty: first isolated for `GAME-0385`; the court bounds the number of
  unsupported claims without putting a clock on testimony reading.

## CON-691 — Addressed world picture opens only after its pieces are placed

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a specific authored world entrance stays locked until the
  player allocates available collected jigsaw pieces into every slot of its
  addressed lair picture; an unfinished picture can release its placed pieces,
  but a completed one settles the corresponding entrance opening.
- Includes: placing two Jiggies into the Treasure Trove Cove picture after
  reaching its pad, independently of the nearby 50-Note Door.
- Excludes: checking a non-spendable best-score threshold (`CON-440`);
  exact-shape tiling (`OBJ-048`); a single key automatically opening its
  matching lock; merely holding enough pieces without placing them.
- Parameters: picture, required slots, unallocated piece stock, placed count,
  unfinished withdrawal, completion event and linked world entrance.
- Evidence: [Banjo-Kazooie decomposition](../games/a-f/banjo-kazooie.md),
  original Nintendo 64 manual pp. 16–19 and original-N64 lair route.
- Novelty: first isolated for `GAME-0386`; collected pieces must be
  deliberately allocated to one picture, unlike a Note Door's total check.

## CON-692 — Positive accusation requires a matching recorded clue

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a witness answer can be successfully challenged with Accuse
  only if a currently recorded case clue specifically contradicts that
  answer; suspicion based on expression alone does not satisfy the proof
  condition.
- Includes: the PS4 L.A. Noire Good Cop / Bad Cop / Accuse interface, where
  the player must select the correct notebook evidence after accusing.
- Excludes: Bad Cop responses that express doubt without proof; an
  unsupported item that earns no positive answer; Phoenix Wright's finite
  court-mark penalty (`CON-690`); generic real-world standards of proof.
- Parameters: current answer, admissible clue set, accepted contradiction,
  withdrawal before item commitment and positive-response gate.
- Evidence: [L.A. Noire decomposition](../games/g-l/la-noire.md), Rockstar's
  PS4 manual interrogation section.
- Novelty: first isolated for `GAME-0388`; the distinction is the proof gate
  on an answer-addressed accusation, not a fixed allowance of mistakes.

## CON-693 — Traversal tether requires a reachable grabbable anchor

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an aimed reusable traversal tether attaches only to a reachable
  world target of an eligible grabbable material or fixture class; an
  incompatible target does not establish a supporting line.
- Includes: LittleBigPlanet 2's Grab and Swing hook attaching to sponge
  anchors and eligible pull switches, but not arbitrary scenery.
- Excludes: a grappling item limited by finite carried ammunition
  (`CON-533`); ordinary body jumping; the physics of a valid swing
  (`SYS-1055`); a remote object pickup.
- Parameters: target material, fixture class, range, line of sight, current
  attachment, switch response and release.
- Evidence: [LittleBigPlanet 2 decomposition](../games/g-l/littlebigplanet-2.md),
  corroborated by GameFAQs and Gamepressure's Grab and Swing routes.
- Novelty: first isolated for `GAME-0394`; anchor eligibility is a distinct
  rule from both reusable tether control and the resulting motion.

## CON-694 — Emergency arena clear requires replenishable finite bomb stock

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the emergency clearing input is legal only when its finite
  carried bomb stock is positive; activation consumes one charge, while later
  qualifying score milestones may restore stock up to a cap. Exhausting it
  leaves ordinary movement and firing available.
- Includes: Evolved smart bombs in the original Xbox 360 Geometry Wars:
  Retro Evolved score run.
- Excludes: a finite supply whose exhaustion itself terminates play
  (`CON-059`); the life stock that gates Game Over (`CON-183`); unlimited
  weapon shots; the separate score award (`SYS-1069`).
- Parameters: starting bomb count, current stock, cap, activation eligibility,
  cost, replenishment and state after zero bombs.
- Evidence: [Geometry Wars: Retro Evolved decomposition](../games/g-l/geometry-wars-retro-evolved.md),
  two independent contemporary Xbox 360 Evolved guides.
- Novelty: first isolated for `GAME-0400`; optional emergency protection can
  be exhausted while the scored survival run still continues.

## CON-695 — Expedition continues only while the wagon party survives

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: finite food, oxen, outfit and condition constrain continued
  travel; their losses feed later day-by-day consequences, and the journey
  ends if the leader and remaining party all perish.
- Includes: A-157 first-leg journey and possible all-party death.
- Excludes: zero food as instant game over; one member's death as automatic
  terminal; finite score-run lives (`CON-183`).
- Parameters: living members, health, food, viable oxen, outfit, day and
  terminal check.
- Evidence: [The Oregon Trail decomposition](../games/s-z/the-oregon-trail.md),
  MECC A-157 booklet, Program Preview pp. 10–12 and model pp. 35–36.
- Novelty: first isolated for `GAME-0402`; resources threaten a persistent
  group journey without each individual loss ending it.

## CON-696 — Planting needs a ready packet, enough sun and a free lawn cell

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a plant commitment is legal only when its seed packet is
  currently available after recharge, the spendable sun balance covers its
  displayed cost, and the target lawn cell can accept that plant without
  an incompatible occupant.
- Includes: choosing a Sunflower, Peashooter or Wall-nut in a regular
  daytime Plants vs. Zombies level after the shovel is awarded.
- Excludes: a cooldown that gates direct weapon fire; buying a unit without
  selecting a lawn position; assuming sun appears automatically in balance;
  moving an existing plant instead of removing it first.
- Parameters: packet type, unlock state, price, current sun, recharge state,
  target cell, occupant and permitted placement surface.
- Evidence: [Plants vs. Zombies decomposition](../games/m-r/plants-vs-zombies.md),
  PopCap's public readme, “Plants and Planting”, “Sun” and “Shovel”.
- Novelty: first isolated for `GAME-0407`; the same spatial commitment is
  constrained by both a collected currency and a per-type recharge clock.

## CON-697 — Inhalation requires Normal form and a free mouth

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an enemy or block can enter the directly controlled avatar's
  mouth only while that avatar has no active copied ability, the target is
  within inhalation reach and the mouth does not already hold another body;
  an excluded enemy remains ineligible despite proximity.
- Includes: Normal-form Kirby inhaling one eligible Waddle Doo in original
  NES Vegetable Valley 1-1 and being unable to inhale a second target before
  expelling or swallowing the first.
- Excludes: Yoshi's mounted-companion mouth (`CON-660`); ability effects after
  a legal swallow; spatially remote inventory selection; an assertion that
  every enemy is edible.
- Parameters: body form, active copy state, reach, target eligibility, mouth
  occupancy, rejected request and held-state release.
- Evidence: [Kirby's Adventure decomposition](../games/g-l/kirbys-adventure.md),
  using Nintendo's preserved original NES manual, pp. 16–20, and its
  abbreviated controls guide, p. 6.
- Novelty: first isolated for `GAME-0408`; the own-body inhalation gate is
  mutually exclusive with a current copied ability.

## CON-698 — Allied ink gates fast swim and refill access

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: rapid Swim Form traversal and its associated tank refill require a reachable surface coated in the controlled player's own team colour; an opposing-colour patch does not grant the same affordance and impedes ordinary ground movement.
- Includes: Splatoon 3 ordinary Turf War swimming through allied-painted ground or a climbable allied-painted wall, versus crossing rival ink.
- Excludes: every painted wall counting toward final Turf War area; a permanent ability unlock; swimming equally through either team's ink; weapon tank consumption and regeneration themselves (`SYS-1097`).
- Parameters: current form, team colour, contacted surface colour, ground/wall type, climb eligibility, movement penalty and refill eligibility.
- Evidence: [Splatoon 3 decomposition](../games/s-z/splatoon-3.md), Nintendo's official gameplay and movement explanations.
- Novelty: first isolated for `GAME-0412`; a reversible team-colour surface is a form-specific movement and resource-access predicate.

## CON-699 — Concurrently cover every hole in one connected crack

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a connected group of visible leaking holes is eligible to seal only while every member has a valid body-part contact at the same time; releasing a required prior contact removes that member from the current eligible set.
- Includes: a two-hand or multi-limb simultaneous pose for linked leaks in original Xbox 360 Kinect Adventures! 20,000 Leaks.
- Excludes: a sequence of independent taps that permanently latch each hole; requiring contact across unrelated cracks; two separately controlled human actors (`CON-379`); an exact unmeasured sensor-frame tolerance.
- Parameters: crack connectivity, required hole set, contacted subset, eligible body parts, overlap interval and contact release.
- Evidence: [Kinect Adventures! decomposition](../games/g-l/kinect-adventures.md), Microsoft's original manual pp. 18–19 and contemporary observed multi-leak play.
- Novelty: first isolated for `GAME-0414`; the constraint is simultaneous coverage by one tracked body, distinct from the resulting seal-and-score transition (`SYS-1101`).

## CON-700 — Taxi service requires a complete stop inside its marked zone

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a player-driven taxi may board one waiting customer or complete that customer's delivery only while the cab has reached a complete stop inside the corresponding pickup circle or assigned destination stop zone.
- Includes: the outlined customer pickup and green destination zone in Dreamcast Crazy Taxi's Arcade-rule run.
- Excludes: driving through a zone without stopping; stopping at a different passenger's destination; a generic parking grade that evaluates pose without a passenger service transition.
- Parameters: service stage, zone geometry, assigned passenger, cab position, speed threshold and accepted stop.
- Evidence: [Crazy Taxi decomposition](../games/a-f/crazy-taxi.md), original Sega Dreamcast manual p. 9.
- Novelty: first isolated for `GAME-0415`; one physical stopping predicate gates both chosen boarding and paid service settlement.

## CON-701 — Separate passenger deadline from the overall taxi run clock

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: one boarded passenger's countdown gates payment for that fare, while an independent overall session clock gates the entire taxi run; customer expiry forfeits the current fare without by itself ending the run, and overall expiry ends the run regardless of already earned fares.
- Includes: the separate customer time limit and game time displays of Dreamcast Crazy Taxi under Arcade rules.
- Excludes: one deadline that simply terminates a level (`CON-068`); a fixed number of required fares; an elapsed timer used only as a performance measure.
- Parameters: personal allowance, overall allowance, decrement rates, delivery check, abandonment and game-over ordering.
- Evidence: [Crazy Taxi decomposition](../games/a-f/crazy-taxi.md), original Sega Dreamcast manual pp. 7–11.
- Novelty: first isolated for `GAME-0415`; missing a local service deadline and exhausting the global run clock have different terminal consequences.

## CON-702 — Charge terrain movement cost by unit type

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a unit may enter a route only if the sum of its unit-type-specific costs for the traversed terrain fits that day's available movement allowance; a cell's defensive advantage does not waive its entry cost.
- Includes: ordinary infantry paying more movement to enter a mountain than a plain in Advance Wars Field Training `Terrain Intel`, while mechanised infantry has a different mountain cost.
- Excludes: a uniform step cost for every cell and unit; a terrain tile that is simply impassable; hex-grid river, embarkation and zone-of-control rules; permanent movement upgrades.
- Parameters: unit movement class, allowance, traversed cell types, per-cell cost and remaining range.
- Evidence: [Advance Wars decomposition](../games/a-f/advance-wars.md), Nintendo's original booklet p. 30 and the mission's mountain-cost lesson.
- Novelty: first isolated for `GAME-0416`; the selected unit's movement class makes the same terrain route differently affordable.

## CON-703 — Fit live ship systems within a reactor budget

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the combined live power assigned to ship systems cannot exceed available reactor output, and each powered system needs its own viable capacity; shifting power to one room can leave another inactive until reallocation.
- Includes: choosing among the original Kestrel's shields, engines, weapons, oxygen and medbay under one finite reactor during a base-game encounter.
- Excludes: permanent reactor upgrades; the three-channel starfighter emphasis rule of `CON-565`; a weapon's finite missile stock; a damaged system functioning at full output regardless of surviving capacity.
- Parameters: reactor bars, assigned bars, system capacities, damage, required power, reserve and legal reallocation.
- Evidence: [FTL: Faster Than Light decomposition](../games/a-f/ftl-faster-than-light.md), developer-described live power routing and contemporary ship-system accounts.
- Novelty: first isolated for `GAME-0418`; independently powered ship rooms compete for discrete reactor bars, distinct from fighter-wide performance emphasis.

## CON-704 — Limit a beacon jump by connectivity, fuel and drive readiness

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a requested beacon jump is accepted only when the destination is linked and reachable on the current sector map, at least one fuel unit is available, and the ship's necessary jump controls have reached usable readiness.
- Includes: the Kestrel's first-sector connected-beacon choice and a later escape jump after its drive charges in an original-game fight.
- Excludes: a jump to any unseen map coordinate; free relocation without fuel; the grav-power and range calculation of `CON-651`; merely viewing the next beacon.
- Parameters: map edges, origin, destination, fuel reserve, helm, engine, FTL charge and accepted jump.
- Evidence: [FTL: Faster Than Light decomposition](../games/a-f/ftl-faster-than-light.md), 2012 player reports on fuel-paid jumps and combat escape.
- Novelty: first isolated for `GAME-0418`; route graph, consumable fuel and live drive state jointly gate the same discrete transition.

## CON-705 — Unlock puppy menus after naming and first sit lesson

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the Supplies, Go Out and Training menus remain unavailable until the newly adopted puppy has a registered name and has learned its first sit command; satisfying both prerequisites exposes those menus.
- Includes: the original Nintendogs first-home tutorial before the player chooses a care supply.
- Excludes: claiming that a name alone unlocks the menus; requiring a completed walk or contest; applying the gate to every later care session; a hardware microphone permission prompt.
- Parameters: registered name, sit-learned state, icon availability and first-home progression.
- Evidence: [Nintendogs decomposition](../games/m-r/nintendogs.md), Nintendo of America's original instruction booklet pp. 16–17.
- Novelty: first isolated for `GAME-0419`; two companion-training milestones gate the interface for subsequent care and travel actions.

## CON-706 — Alternate flight route requires allied survival and every passage

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a stage's alternate encounter and successor are eligible only if the named allied craft remains available and the player crosses every required physical passage in the authored sequence; missing either condition leaves the default route.
- Includes: keeping Falco alive and flying through seven Corneria stone archways in original Star Fox 64.
- Excludes: selecting a destination on a route menu; reaching one arch while the ally is down; defeating the ordinary boss without the passage set; score-only branch qualification.
- Parameters: ally survival, required passage set, passage order, traversal acceptance, branch eligibility and default result.
- Evidence: [Star Fox 64 decomposition](../games/s-z/star-fox-64.md), Nintendo's original manual pp. 12, 18–19 and 24.
- Novelty: first isolated for `GAME-0424`; a protected actor and complete spatial traversal form one branch precondition.

## CON-707 — Historical course upload requires an own saved clear proof

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: while the original Wii U sharing service operated, an upload request was eligible only for an own-authored saved course after its creator proved that the course could be cleared; local saving and ordinary trial play did not themselves require this proof.
- Includes: the original *Super Mario Maker* creator clear prerequisite before historical course upload.
- Excludes: claiming uploads still work after Nintendo's 2021 shutdown; uploading sample or other makers' courses; checkpoint-specific extra checks introduced later; requiring a creator clear merely to save a course in Coursebot.
- Parameters: own-course identity, saved state, creator clear result, upload request and service availability.
- Evidence: [Super Mario Maker decomposition](../games/s-z/super-mario-maker.md), Nintendo's original electronic manual, Upload, and Nintendo's Wii U discontinuation FAQ.
- Novelty: first isolated for `GAME-0428`; external sharing was gated by demonstrated playability of the saved player-authored course, distinct from local edit/test/save.

## CON-708 — Soul Link placement requires a safe position and energy

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a requested player-placed Soul Link can become a valid retry point only at a currently safe eligible position and when Ori has enough current energy to pay its placement cost.
- Includes: choosing a safe pause and spending energy to place a Soul Link during the original Xbox One Ginso Tree ascent.
- Excludes: Bash target reach, which does not spend this save resource; using the fixed Spirit Well; asserting that every place during the flood is eligible; an authored automatic save.
- Parameters: current position, safe-state test, energy reserve, cost, successful write and rejected request.
- Evidence: [Ori and the Blind Forest decomposition](../games/m-r/ori-and-the-blind-forest.md), Xbox's launch description and creator-led Ginso demonstration.
- Novelty: first isolated for `GAME-0431`; chosen checkpoint geometry and a finite personal reserve jointly determine whether a retry anchor can be written.

## CON-709 — Either extreme of any power reserve ends one reign

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: after an authored decision changes the visible political power reserves, the current ruler's reign ends if any one reserve reaches its lower or upper fatal extreme; surviving requires keeping all independent reserves inside both bounds.
- Includes: original 2016 Reigns ending a monarch for either depleted or overfull church, people, army or treasury power.
- Excludes: one maximum-only settlement pressure (`CON-186`); a safely maximised treasury; a fixed turn-count defeat; a claim of exact unpublished threshold numbers.
- Parameters: reserve vector, lower and upper bounds, chosen response, fatal dimension and successor trigger.
- Evidence: [Reigns decomposition](../games/m-r/reigns.md), Emily Short's contemporary firsthand analysis and Devolver's balancing description.
- Novelty: first isolated for `GAME-0432`; four competing power tracks each have two terminal edges rather than a single depletion or overflow condition.

## CON-710 — Accept cooking commands only at the prompted step and timing window

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a recipe-step operation counts toward its evaluated result only
  when addressed to the current ingredient or control in the order and, where
  shown, the active timing interval requested by that minigame.
- Includes: performing the miso-soup stock's Add, Mix, Low and Mix commands
  when their scrolling cues reach the action line in original DS *Cooking Mama*.
- Excludes: a recipe-wide terminal countdown (`CON-068`); a fixed timer on
  every cooking step; changing the dish at the optional branch; silently
  treating an early, late or wrong command as a successful step.
- Parameters: current step, addressed control, command order, timing cue,
  accepted window, rejected or downgraded input and local evaluation.
- Evidence: [Cooking Mama decomposition](../games/a-f/cooking-mama.md),
  Daniel Engel's first-hand original DS miso-soup walkthrough.
- Novelty: first isolated for `GAME-0434`; step-local prompted legality and
  timing affect preparation quality without ending the whole recipe on expiry.

## CON-711 — Powered scarf movement requires available charge

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a scarf-powered jump or glide is usable only while the current
  scarf has positive eligible charge; exhaustion prevents the powered lift but
  does not prevent ordinary walking or later recharge.
- Includes: choosing a charged crossing movement in original PS3 *Journey*'s
  Bridge area and returning to cloth when the glow is spent.
- Excludes: a fixed number of jumps from a collected symbol; Noita's held
  upward levitation (`CON-633`); requiring a companion rather than cloth;
  claiming an exact uninspected charge threshold for each gap.
- Parameters: current charge, powered-motion request, spending, exhausted
  response, walking fallback and compatible recharge access.
- Evidence: [Journey decomposition](../games/g-l/journey.md), PlayStation's
  post-release retrospective and the original-PS3 first-hand guide.
- Novelty: first isolated for `GAME-0436`; charged movement is gated by a
  visible borrowed scarf reserve rather than by a permanently learned jump.

## CON-712 — Seat only a party that fits a clean open table

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a waiting party can be assigned to a chosen service table only
  if the table has enough places, is not occupied and has no dirty dishes from
  the previous party; cleaning restores eligibility after departure.
- Includes: original PC *Diner Dash* refusing a still-dirty or occupied table
  and admitting a compatible waiting party after it is bussed.
- Excludes: the act of selecting a party and dragging it to a table; merely
  counting a fixed set of table positions; customer happiness from colour
  matching; a request that expires while waiting.
- Parameters: party size, table capacity, occupancy, dish state and reset
  after busing.
- Evidence: [Diner Dash decomposition](../games/a-f/diner-dash.md), PlayFirst's
  original v1.0 README and a first-hand original-PC guide.
- Novelty: first isolated for `GAME-0437`; service-slot availability depends
  on a previous party's unfinished cleanup, not only permanent floor capacity.

## CON-713 — Accept only eligible noun entries for object creation

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a requested word creates a world object only if the entered
  text is a recognised, permitted noun in the current game's vocabulary;
  invalid, blocked or unsupported entries do not become arbitrary objects.
- Includes: original *Scribblenauts* DS Notepad accepting a valid object
  name such as `Lemonade` while excluding unsupported symbols and blocked
  copyrighted or inappropriate terms.
- Excludes: choosing a prelisted item; an unrestricted natural-language
  parser; adjective-object composition from later editions; whether an
  otherwise valid object satisfies the current puzzle.
- Parameters: input alphabet, lexicon, excluded terms, noun identity,
  feedback on rejection and current edition.
- Evidence: [Scribblenauts decomposition](../games/s-z/scribblenauts.md),
  original Nintendo DS instruction booklet, Notepad and Object Meter pages.
- Novelty: first isolated for `GAME-0440`; lexical admissibility is a
  constraint before object instantiation, not the semantic success test.

## CON-714 — Cap simultaneous created world objects

- Lifecycle: `Active`
- Claim status: `Confirmed`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a live object meter limits how many player-created objects may
  coexist in the current scene; an existing object must be removed before
  another can be added past the cap.
- Includes: the Object Meter and deletion affordance described for original
  *Scribblenauts* DS Challenge Mode and Playground.
- Excludes: a limit on dictionary size; a finite inventory of pre-owned
  items; a per-word use count; a numerical capacity not evidenced here.
- Parameters: current object count, meter maximum, deletion and object
  classes counted.
- Evidence: [Scribblenauts decomposition](../games/s-z/scribblenauts.md),
  original Nintendo DS instruction booklet, Object Meter page.
- Novelty: first isolated for `GAME-0440`; the budget limits concurrent
  authored scene content, not the range of eligible nouns.

## CON-715 — Require aimed throw contact before a capture check

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a committed thrown capture device invokes its uncertain capture response only if the on-screen trajectory contacts the current visible wild target; an off-target throw is a miss, not a failed probabilistic capture of that target.
- Includes: a launch-era Pokémon GO touchscreen Ball flick connecting with or missing an ordinary wild Pokémon in the catch view.
- Excludes: selecting a Ball from a turn-based item menu without spatial aim; the target subsequently breaking out after a hit; the exact Ball inventory change on a miss, which was not directly measured.
- Parameters: throw origin, direction, release timing, target position, contact region and current encounter.
- Evidence: [Pokémon GO decomposition](../games/m-r/pokemon-go.md), contemporary first-hand catch guidance and official catch help.
- Novelty: first isolated for `GAME-0441`; spatial hit eligibility precedes `SYS-307`'s capture roll and is not equivalent to `CON-276`'s wild-target and device eligibility.

## CON-716 — Require a monochrome two-by-two footprint for ordinary clear

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: four occupied cells must make an orthogonally aligned 2 × 2 square of one colour before that region becomes eligible for the ordinary delayed clear; a mere pair, line or multicolour 2 × 2 block is insufficient.
- Includes: original PSP *Lumines* Single Skin orange or ivory square formation before the Music Bar clears it.
- Excludes: complete-row occupancy in Tetris; any adjacent same-colour pair; the subsequent sweep timing (`SYS-1157`); special marked-cell extension (`SYS-1158`).
- Parameters: colour identity, grid adjacency, minimum 2 × 2 footprint, overlapping larger regions and current skin.
- Evidence: [Lumines decomposition](../games/g-l/lumines-puzzle-fusion.md), two contemporary original-PSP first-hand guides and the published *Lumines Strategies* analysis.
- Novelty: first isolated for `GAME-0442`; qualifying geometry is an independent prerequisite of the later autonomous sweep.

## CON-717 — Fire only from exposure with a nonempty six-shot magazine

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the held protective posture disables gunfire, while an exposed trigger pull is eligible only if at least one round remains in the bounded magazine; each accepted shot spends one round until the next cover-linked refill.
- Includes: original arcade *Time Crisis* Action Pedal cover disabling shots and its six-bullet gun requiring the player to duck for replenishment.
- Excludes: invulnerable firing from cover; unlimited shots without the cover cycle; an independently commanded exposed reload; the finite life and stage-time failure gates.
- Parameters: exposure state, magazine cap, remaining rounds, legal trigger, spent round and reload transition.
- Evidence: [Time Crisis decomposition](../games/s-z/time-crisis.md), Namco operator manual and contemporary first-hand arcade guides.
- Novelty: first isolated for `GAME-0443`; exposure and the six-shot resource jointly bound each offensive window.

## CON-718 — Field seeds take root only on prepared soil

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a seed distributed onto a farm tile establishes a crop only if
  that tile is cleared and tilled; seeds falling onto ordinary or obstructed
  ground do not become valid plants.
- Includes: the fixed nine-position seed packet in the original PlayStation
  *Harvest Moon: Back to Nature* first-spring field.
- Excludes: the player's act of hoeing (`ACT-578`); growth and watering after
  planting; a crop that can be planted directly on uncleared ground.
- Parameters: tile obstruction, tilled mask, packet footprint, season, seed
  species and accepted plant positions.
- Evidence: [Harvest Moon: Back to Nature decomposition](../games/g-l/harvest-moon-back-to-nature.md), original PlayStation manual's Planting & Harvesting section.
- Novelty: first isolated for `GAME-0444`; one broadcast packet may partly
  fail according to the separately committed prepared-ground pattern.

## CON-719 — Direct crop care requires reachable field access

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a crop can be directly watered or picked only from a position
  reachable with the current tool's range and the occupied field geometry;
  dense surrounding plants can block care of an inner crop until access opens
  or a tool upgrade extends reach.
- Includes: the inaccessible center of a dense 3 × 3 planting under the
  original PlayStation *Harvest Moon: Back to Nature* base watering can.
- Excludes: seed spread across the full packet footprint; rain watering an
  inaccessible tile; treating an upgrade as already owned; crops behind a
  freely passable empty path.
- Parameters: standing tile, crop tile, crop occupancy, passage, tool range,
  upgrade level, water action and harvest action.
- Evidence: [Harvest Moon: Back to Nature decomposition](../games/g-l/harvest-moon-back-to-nature.md), original PlayStation manual's Crop Circles guidance.
- Novelty: first isolated for `GAME-0444`; planting topology constrains
  later care and yield even when every tile accepted a seed.

## CON-720 — Capture and Palace return require ordered Mare progress

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the active Mare cannot advance merely from collecting loose
  chips: twenty Blue Chips must overload its Ideya Capture, and the released
  energy must then be carried back to the Ideya Palace before the next Mare.
- Includes: the first Spring Valley Mare of original Saturn *NiGHTS*.
- Excludes: an optional score-only chip target; entering the next Mare on
  capture alone; collecting all four dream Ideya in this single-Mare packet.
- Parameters: required quota, delivered count, capture state, Palace reach
  and successor-stage gate.
- Evidence: [NiGHTS into Dreams decomposition](../games/m-r/nights-into-dreams.md), original Saturn manual's Game Goal and Nightopia sections.
- Novelty: first isolated for `GAME-0445`; quota fulfilment and route return
  are separate ordered gates rather than one collection terminal.

## CON-721 — Station catchment gates local rail supply and demand

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a local producer or receiver contributes rail cargo only when it lies within an eligible station's service radius; track adjacency without station coverage is insufficient.
- Includes: Tutorial sheep and textile industries served through appropriately placed Slough/Oxford stations in original PC *Railroad Tycoon II*.
- Excludes: the train's separate need for connected rail (`CON-237`); remote supply merely visible on the map; automatic output availability on the first return.
- Parameters: station size, service radius, producer or consumer location, cargo type and current demand.
- Evidence: [Railroad Tycoon II decomposition](../games/m-r/railroad-tycoon-ii.md), original manual's Tutorial station and Railroading chapters.
- Novelty: first isolated for `GAME-0446`; station service area, not rail adjacency alone, admits local industry traffic.

## CON-722 — Star uppercut requires held boxing star stock

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: the special uppercut command is eligible only while the boxer holds at least one earned star, in addition to ordinary actionable-fighter requirements.
- Includes: pressing START for Little Mac's uppercut in NES *Punch-Out!! Featuring Mr. Dream*.
- Excludes: ordinary body or face punches; assuming an uppercut after all stars are lost; the separate process that awards and removes stars.
- Parameters: available stars, command, cost and fighter state.
- Evidence: [Punch-Out!! decomposition](../games/m-r/punch-out.md), official Nintendo NES Classic manual pp. 2, 7.
- Novelty: first isolated for `GAME-0447`; a temporary hit-earned stock gates one boxer attack without gating ordinary punches.

## CON-723 — Auto-run control cannot stop and separates corner from lateral input

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: ordinary forward movement cannot be stopped or reversed; a left/right directional swipe may turn the runner only at a viable 90-degree bend, while lateral handset tilt only changes position on the current path and cannot take that bend.
- Includes: the original-iPhone *Temple Run* runner approaching a left temple-wall corner while tilted toward nearby coins.
- Excludes: free local world navigation (`ACT-008`); treating lateral tilt as a route-turn command; a tap-to-pause utility outside the live attempt.
- Parameters: current heading, corner geometry, swipe eligibility, lateral offset, forward rate and edge-failure boundary.
- Evidence: [Temple Run decomposition](../games/s-z/temple-run.md), Imangi creators' first-person control explanations.
- Novelty: first isolated for `GAME-0448`; two input channels have different authority over one continuously moving runner.

## CON-724 — Restrict combat techniques by target row and position

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a turn-combat attack can be selected only against targets its technique reaches by front/behind, ground/air/ceiling position and any incompatible contact condition.
- Includes: original-N64 *Paper Mario* jump reaching a grounded rear Fuzzy while the ordinary hammer normally reaches only the front grounded foe; jump is unsafe on a spiked head.
- Excludes: arbitrary target selection without positional checks; fixed action-point cost; treating every grounded enemy as hammer-reachable.
- Parameters: technique, target depth, elevation, contact hazard and legal-target set.
- Evidence: [Paper Mario decomposition](../games/m-r/paper-mario.md), Nintendo's N64 manual pp. 16–17.
- Novelty: first isolated for `GAME-0449`; actor commands have distinct target topology even within one side's turn.

## CON-725 — Gate special battle techniques by Flower Points

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a selected special or badge-granted attack is legal only if current shared Flower Points cover its stated cost; ordinary attacks do not consume this special-attack stock.
- Includes: choosing Kooper's FP-paid Power Shell rather than ordinary Shell Toss against four Fuzzies in original-N64 *Paper Mario*.
- Excludes: a fixed opening FP balance; Star Spirit attacks paid by separate Star Power; spending Badge Points during battle.
- Parameters: current FP, technique cost, command availability and post-use balance.
- Evidence: [Paper Mario decomposition](../games/m-r/paper-mario.md), Nintendo's N64 manual pp. 8, 16 and original-game Koopa Village route.
- Novelty: first isolated for `GAME-0449`; special commands share an FP legality boundary distinct from target geometry.

## CON-726 — Credit an aerial snowboard trick only after a clean landing

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: an aerial manoeuvre cannot add points, adrenaline or Uber-letter progress unless the rider releases and completes it with an eligible landing; a fall forfeits that credit.
- Includes: grabs, rotations and Uber tricks in original *SSX Tricky* Garibaldi Race.
- Excludes: animation alone; Showoff checkpoint; exact safe-angle or airtime formula.
- Parameters: air state, manoeuvre, release, touchdown, crash and credit.
- Evidence: [SSX Tricky decomposition](../games/s-z/ssx-tricky.md), EA's original booklet, trick and landing sections.
- Novelty: first isolated for `GAME-0450`; trick-to-speed conversion depends on completed air, not input alone.

## CON-727 — Guarded walking cannot advance across an unsupported edge

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: while a guarded-walk input remains held, ordinary forward or backward walking stops at an unsupported edge; releasing that mode or using another traversal action removes this particular safeguard.
- Includes: Original Tomb Raider's held Walk edge stop.
- Excludes: Fall invulnerability; a guaranteed jump landing; attack protection; automatic route planning around every hazard.
- Parameters: guarded mode, input hold, edge support, movement direction and alternate traversal.
- Evidence: [Tomb Raider (1996) decomposition](../games/s-z/tomb-raider-1996.md), the source ledger and transitions for this scoped packet.
- Novelty: first isolated for `GAME-0451`; no external novelty claim.

## CON-728 — A hand-requiring world task needs the weapon holstered

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a contextual world task that requires the actor's hands is unavailable while the selected weapon is drawn; holstering it restores this eligibility without itself performing the task.
- Includes: Lara holstering pistols before a pickup, switch, vault or ledge hold in original Tomb Raider.
- Excludes: A merely cosmetic weapon pose; rejecting fire for lack of ammunition; a task legal while both hands remain occupied; automatic task completion on holstering.
- Parameters: hand requirement, drawn state, holstered state, reach and contextual task.
- Evidence: [Tomb Raider (1996) decomposition](../games/s-z/tomb-raider-1996.md), the source ledger and transitions for this scoped packet.
- Novelty: first isolated for `GAME-0451`; no external novelty claim.

## CON-729 — Exempt anchored match targets from vacancy-driven descent

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: an established target-class occupant cannot be directly relocated or participate in vacancy-driven descent; it retains its addressed cell even after lower support disappears, until a qualifying pattern removes it.
- Includes: Dr. Mario viruses remaining at their initial cells while unsupported capsule material falls after a clear.
- Excludes: movable capsule halves; an indestructible wall outside the matching domain; a temporary movement cooldown; treating an anchored target as immune to eligible removal.
- Parameters: anchored class, addressed position, permitted removal predicate and collapse eligibility.
- Evidence: [Dr. Mario decomposition](../games/a-f/dr-mario.md), Nintendo's manual and described fixed-virus versus falling-capsule embodiment.
- Novelty: first isolated for `GAME-0452`; no external novelty claim.

## CON-738 — Compact posture suppresses an otherwise eligible proximity attack

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: a declared stationary hostile attacks a nearby passing actor in the ordinary upright posture but does not acquire that same actor while the player maintains the eligible compact posture through its detection passage.
- Includes: crouching in Ottsel Mode past the carnivorous plants on original PSP Daxter's first Westside Hotel route.
- Excludes: a geometric low tunnel with no hostile perception; universal invisibility; directed occlusion and patrol sight (`CON-077`); automatic pursuit after perception (`SYS-057`); a claim about exact detection radius or invulnerability to unrelated hostiles.
- Parameters: hostile class, eligible posture, proximity passage, detection state, movement and attack eligibility.
- Evidence: [Daxter decomposition](../games/a-f/daxter.md), two independent original-PSP first-hotel routes by Larry Imgrund and Akiro; original manual PDF leaf 4 confirms toggled Sneak/Crawl input.
- Novelty: first isolated for `GAME-0459`; no earlier boundary rewrite.

## CON-739 — Household furnishing placement needs a valid footprint

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: a purchased furnishing can be committed in Buy Mode only where its footprint and orientation are compatible with the lot, support and already occupied geometry; legal placement does not itself prove a resident can later approach or use it.
- Includes: original *The Sims* rejecting a chair position shown with invalid placement feedback and accepting a clear compatible position.
- Excludes: the resident's later path to an already placed object (`CON-380`); tile placement at player reach (`CON-208`); an unlimited overlap-permitting decorating mode.
- Parameters: lot cell, support, object footprint, orientation, overlap and placement feedback.
- Evidence: [The Sims (2000) decomposition](../games/s-z/the-sims.md), original Maxis/EA PC manual pp. 65–69.
- Novelty: first isolated for `GAME-0461`; this is cursor-placed household furniture, not avatar-reach block construction.

## CON-761 — Restrict carving to a one-way editable ground mask

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `Medium`
- Definition: ordinary route edits can remove only the compatible ground present inside the puzzle’s editable mask; protected solid geometry remains, and removed ground cannot be restored within the same attempt.
- Includes: Cuttable brown soil and uncuttable stone in original Where’s My Water? Choose Wisely, with fresh restart restoring the initial layout.
- Excludes: Paintable replacement terrain; severed support links alone; embodied harvest-tool eligibility; a purely decorative cut with unchanged collision space.
- Parameters: ground mask, protected material, retained removal, attempt boundary and reset.
- Evidence: [Where’s My Water? decomposition](../games/s-z/wheres-my-water.md), original early-puzzle written accounts and reconciled 1-3 diagram.
- Novelty: first isolated for `GAME-0493`; operational counterexamples are reviewed in [`TAXONOMY_CHANGE_230`](../../research/taxonomy-changes/TAXONOMY_CHANGE_230.md). No external novelty claim.

## CON-762 — Bound fluid delivery by one unreplenished initial batch

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Corroborated`
- Confidence: `High`
- Definition: the bounded routing attempt has only its finite initial fluid batch; ordinary route edits neither create replacement fluid nor retrieve fluid that has escaped beyond any usable route, so remaining recoverable portions must suffice for the required receiver.
- Includes: The upper clean-water reservoir of original Where’s My Water? Choose Wisely, not the later unlimited-source level.
- Excludes: An unlimited or replenishing source; purchased in-attempt refills; an assumed universal all-level stock rule; a claimed native loss-popup threshold.
- Parameters: initial batch, recoverable quantity, escape geometry, required delivery and fresh-attempt reset.
- Evidence: [Where’s My Water? decomposition](../games/s-z/wheres-my-water.md), original early-puzzle written accounts and reconciled 1-3 diagram.
- Novelty: first isolated for `GAME-0493`; operational counterexamples are reviewed in [`TAXONOMY_CHANGE_230`](../../research/taxonomy-changes/TAXONOMY_CHANGE_230.md). No external novelty claim.

## CON-763 — Constrain lateral fighting to wall-bounded tiers with selective departure edges

- Lifecycle: `Active`
- Claim status: `Observation`
- Evidence quality: `Direct`
- Confidence: `High`
- Definition: two fixed opposing fighters can change their relative approach axis by lateral movement on the current fighting tier; walls limit ordinary displacement, while only designated edges and compatible forced-displacement attacks permit departure to another tier rather than universally ending the round.
- Includes: Original Dreamcast Dead or Alive 2 free-step positioning around The Great Opera’s walls and eligible lower-tier edges.
- Excludes: One unbreakable wall-enclosed plane with no tier transition; a wall-less Tekken floor; a ring whose every admitted departure immediately awards the round; free world exploration without a fixed opponent.
- Parameters: current tier, floor geometry, walls, relative axis, lateral displacement, permitted edge and compatible attack.
- Evidence: [Dead or Alive 2 decomposition](../games/a-f/dead-or-alive-2.md), original USA Dreamcast booklet pp. 6, 11 and 15–16; source-derived, not native execution.
- Novelty: first isolated for `GAME-0494`; boundary counterexamples are reviewed in [`TAXONOMY_CHANGE_231`](../../research/taxonomy-changes/TAXONOMY_CHANGE_231.md). No external novelty claim.
