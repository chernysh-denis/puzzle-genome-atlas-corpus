---
game_id: GAME-0985
slug: hamtaro-ham-ham-heartbreak
game_title: "Hamtaro: Ham-Ham Heartbreak"
analysis_status: reviewed
reviewed: 2026-12-10
combination_ids: []
gene_ids:
  action:
    - ACT-008
    - ACT-1129
  system:
    - SYS-2435
    - SYS-2436
  constraint:
    - CON-060
    - CON-986
  information:
    - INF-827
  objective: []
  time: []
---

# Game: Hamtaro: Ham-Ham Heartbreak — Learn Pakapaka and free the moored boat

Use the [canonical vocabulary](../../../docs/ARCHITECTURE.md#canonical-vocabulary).
A nearby hamster's observation adds a new command to the dictionary.
Selecting that word at an eligible fixture lets Hamtaro bite through
a rope and changes the available route through Sunny Peak.

## Analysis scope

- Version / ruleset: European Game Boy Advance retail issue
  `AGB-AH3P-EUR`, June 27, 2003, `PLAT-GAME-BOY-ADVANCE`.
  The primary run shows French on the European ruleset.
  `Rojaroja` (glossed `Ronger`) is `Pakapaka` (bite) in the
  English guides. The capture uses emulation. Exact cartridge
  checksum and emulator configuration are unverified.
- Entry: reach the riverside boulder in Sunny Peak (Mont-Soleil)
  on the opening search for Bijou. The earlier context command
  Lookie is available. Approach the purple hamster Arnie after
  descending the vines, with Pakapaka unlearned.
- Primary decision loop: use the nearby exchange with Arnie to learn
  the biting expression. Read the new dictionary entry, move from the
  boulder to the nearby wooden dock, and select the acquired word
  against the rope at the mooring post.
- Exit: the rope is severed and the empty red boat departs left while
  Hamtaro remains at the post on land. Stop before leaving the dock
  scene or using the boat again.
- Included: direct local movement, one authored vocabulary acquisition,
  dictionary and command disclosure, learned-word eligibility, contextual
  bite, rope removal and empty boat departure.
- Excluded: solving the larger rescue, later boat propulsion and landings,
  other words as separate learning loops, optional cargo or collectibles,
  dance and other minigames, and other cartridge regions.
- Direct-play status: no independent GBA session. The word, gloss,
  command and empty departure are visible in the French recording.
  English guides corroborate the location and word mapping, with
  both shore and boarded approaches reported. This unit follows
  only the observed shore approach.

## Claim ledger

| ID | Claim | Status | Evidence | Confidence | Sources |
| --- | --- | --- | --- | --- | --- |
| HHH-001 | Nintendo released the multilingual European GBA edition on June 27, 2003. Ham-Chat words are learned and reusable in the world. | Confirmed | Corroborated | High | P1, S1, S2 |
| HHH-002 | The exchange with Arnie beside the large riverside boulder mentions the biting action; the dictionary adds Rojaroja with the gloss Ronger. The English walkthrough identifies this as Lookie leading to Pakapaka. | Confirmed | Corroborated | High | R1, S3, S4 |
| HHH-003 | Hamtaro can move to the neighbouring mooring post and use the just-learned entry from shore, targeting the rope rather than the boulder. | Confirmed | Corroborated | High | R1, S3 |
| HHH-004 | The rope no longer connects to the red boat after the bite. The empty boat moves left down the visible river and leaves the frame without taking Hamtaro with it. | Confirmed | Direct | High | R1 |

## Basic data

- Release / origin: published by Nintendo and developed by Pax Softonica,
  credited as Pax Softnica in some references.
- Mechanical family: `FAM-012`, knowledge and evidence progression.
  The player needs an acquired word from one location before it can govern
  an action on a relevant obstacle elsewhere.
- Primary source:
  - **P1** [Nintendo UK release record](https://www.nintendo.com/en-gb/Games/Game-Boy-Advance/Hamtaro-Ham-Ham-Heartbreak-266815.html),
    date, supported languages and Ham-Chat as reusable puzzle vocabulary.
- Recorded play:
  - **R1** [Spyroz18, full French walkthrough](https://www.youtube.com/watch?v=rH593VSQfrs&t=501s),
    8:21–8:37 exchange at the boulder, 8:40–8:46 dictionary entry,
    8:54–9:02 approach and use at the post, and 9:02–9:06 released
    boat. The recording identifies emulation and displays the French
    launch language and regional content.
- Supporting sources:
  - **S1** [Game Boy Hardware Database, European cartridge example](https://gbhwdb.gekkio.fi/cartridges/AGB-AH3P-0/3615retro-1.html)
    and [edition catalogue](https://gamefaqs.gamespot.com/gba/918710-hamtaro-ham-ham-heartbreak/data),
    retail serial, language support and release.
  - **S2** [French launch review](https://www.jeuxvideo.com/articles/0000/00003224_test.htm),
    July 2003, on discovering expressions and their distinct actions.
  - **S3** [Any% route, Sunny Peak](https://www.speedrun.com/hhhh/guides/qkyev),
    identifies Arnie, Lookie, Pakapaka and the use from outside the boat.
  - **S4** [English walkthrough, Sunny Peak](https://www.supercheats.com/gameboyadvance/walkthroughs/hamtarohamhamheartbreak-walkthrough01.txt),
    corroborates the vocabulary and rope, using the boarded branch.

## Mechanical decomposition

### Action genes

- `ACT-008`: move Hamtaro along the bank, from the teaching character
  to a reachable position at the tether.
- `ACT-1129`: open the Ham-Chat menu near the rope and select the new
  biting expression. It triggers a performed action on the local obstacle.

### System behaviour genes

- `SYS-2435`: an authored encounter registers the expression as a new
  executable entry. Leaving Arnie does not lose this command.
- `SYS-2436`: releasing the boat's fixed tether starts its downstream
  departure. The boat moves independently of the hamster on shore.

### Constraint genes

- `CON-060`: biting removes the connection for the current visit.
  The rope no longer constrains the released boat, and the scoped
  interaction offers no reattachment command.
- `CON-986`: availability of the verb depends on the learned dictionary
  entry. Its physical effect additionally requires a corresponding target
  within reach. The exchange identifies the boulder as unsuitable.

### Information genes

- `INF-827`: the added entry shows the localized word, its action gloss,
  and the updated dictionary. The local menu then names the selectable
  expression near the mooring. It does not disclose the full route ahead.

## Reproducible transitions

| Before | Move or event | After | Evidence |
| --- | --- | --- | --- |
| Arnie is by the large riverside boulder, biting expression unlearned | Approach and use the local observation exchange | Arnie mentions the expression and the game opens the dictionary | HHH-002 |
| Dictionary is open | Inspect its added Rojaroja entry, equivalent to Pakapaka in English | The word has a biting or gnawing gloss and is now selectable | HHH-002–HHH-003 |
| Empty boat is secured to the post near the dock | Move beside the rope, open Ham-Chat and select the biting entry | Hamtaro performs the bite at the tether without boarding | HHH-003 |
| The boat is no longer tied | Observe the resulting movement | Red boat moves left and leaves; Hamtaro stays on the bank | HHH-004 |

## Strategic and experiential structure

The authored remark is a usable action, not a shortcut around positioning.
Hamtaro still needs to leave the teacher and stand at the tether.
Arnie's warning distinguishes a word's literal meaning from its
effective target: the large rock is not the obstacle this bite resolves.

## Replay and variation

On the European cartridge, reach the lower riverside scene at Sunny Peak.
Face Arnie near the boulder and use Lookie. After the new entry is shown,
follow the bank to the short dock. Stay ashore by the tether post.
Choose Rojaroja in French or Pakapaka in English. Watch the line leave
the post and the empty craft drift away. Do not board to reproduce
the documented shore branch.

The standard guide also boards before cutting. Its passenger movement
does not establish that the shore branch moves the player. Later
propulsion, destination selection and reversible reloads are outside
the observed release.

## Adjacent systems and history

Other Ham-Chat entries address characters, bodies and fixtures in
different ways. Some are learned only once Bijou accompanies Hamtaro.
The broader vocabulary, love meter and later boat upgrade are
excluded from the single-word interaction.

## Normalised genome

| Type | Active gene IDs | Mechanics |
| --- | --- | --- |
| Action | ACT-008, ACT-1129 | Position Hamtaro and choose an executable Ham-Chat entry |
| System Behaviour | SYS-2435, SYS-2436 | Register a reusable learned action and release the downstream boat |
| Constraint | CON-060, CON-986 | Sever the fixed rope; require knowledge and an eligible nearby target |
| Information | INF-827 | Show the learned word, action gloss and local availability |

## Corpus comparison

- Comparison algorithm: `genome-jaccard-v1`.
- Prior game signatures scanned: `984` (`GAME-0001`–`GAME-0984`).
- Exact genome matches: none.
- Tied near matches: `GAME-0391` — Uncharted 2: Among Thieves (`1 / 11 = 0.090909`); `GAME-0700` — Planet of Lana II: Children of the Leaf (`1 / 11 = 0.090909`); `GAME-0759` — Shadow Gambit: The Cursed Crew (`1 / 11 = 0.090909`); `GAME-0857` — Hired Guns (`1 / 11 = 0.090909`); `GAME-0946` — Hirogami (`1 / 11 = 0.090909`); `GAME-0971` — Crush (`1 / 11 = 0.090909`).
- Supported combination subsets: none.
- Scan date: 2026-12-10.

### Selected-neighbour interpretation

| Neighbour | Shared genes | Decision-relevant differences | Match result |
| --- | --- | --- | --- |
| [Uncharted 2: Among Thieves (GAME-0391)](../s-z/uncharted-2-among-thieves.md) | ACT-008 | Both use local avatar navigation. Uncharted 2 times climbing and jumps while train supports fail; Hamtaro learns a command elsewhere and acts on the tether from stable ground. | Near, `0.090909`. |
| [Planet of Lana II: Children of the Leaf (GAME-0700)](../m-r/planet-of-lana-ii.md) | ACT-008 | Both require a well-positioned protagonist. Lana directs Mui to hold a plate that maintains a shelf; Hamtaro chooses a retained expression that irreversibly frees a boat for the current visit. | Near, `0.090909`. |
| [Shadow Gambit: The Cursed Crew (GAME-0759)](../s-z/shadow-gambit-the-cursed-crew.md) | ACT-008 | Both walk the avatar to a valid action position. Shadow Gambit chains Blink movement to a marked guard strike; Ham-Chat applies its bite at the post without moving the player downstream. | Near, `0.090909`. |
| [Hired Guns (GAME-0857)](hired-guns.md) | ACT-008 | Both let the player route an avatar locally. Hired Guns accounts for each crew member at an exit; the observed hamster remains behind after freeing a single empty boat. | Near, `0.090909`. |
| [Hirogami (GAME-0946)](hirogami.md) | ACT-008 | Both position the protagonist for an obstacle interaction. Hirogami folds into an armadillo and rolls into a ramp prop. Hamtaro learns a specific word and removes a rope with its local bite. | Near, `0.090909`. |
| [Crush (GAME-0971)](../a-f/crush.md) | ACT-008 | Both approach the relevant obstacle by walking. Crush changes depth to join reachable slabs and restores it in safety; Hamtaro learns a word and permanently severs the line during the visit. | Near, `0.090909`. |

## Taxonomy impact

- Add five locally evidenced genes and reuse two.
  See [Taxonomy Change 721](../../../research/taxonomy-changes/TAXONOMY_CHANGE_721.md).

## Negative results

- Hearing the term and using it at the tether are separate events.
- The boulder remains in place. The learned action is used on the rope.
- The player's position does not follow the empty boat in the scoped branch.

## Delta summary

A learned term becomes a command that can change a physical fixture
away from its source conversation. The released carrier starts moving
independently of the original speaker and the player.

## New facts

- [Confirmed | Corroborated | High] The encounter adds the biting
  entry to the player's available vocabulary (HHH-002–HHH-003).
- [Confirmed | Direct | High] In the French shore sequence
  the boat moves away empty after the rope is severed (HHH-004).

## New genes

- [Observation | Corroborated | High] `ACT-1129`, `SYS-2435`,
  `SYS-2436`, `CON-986`, and `INF-827`.

## New combinations

- None.

## Taxonomy changes

- [Taxonomy Change 721](../../../research/taxonomy-changes/TAXONOMY_CHANGE_721.md)

## New questions

- Which other expressions change non-conversational fixtures?
- When the player boards first, what distinct decisions are available
  before the downstream stop?
