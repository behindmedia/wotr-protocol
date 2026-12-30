# Changelog

## 0.3, 2026-12-30: a suite entry for "The Black Captain Commands"

The protocol is unchanged. The position suite: one entry more, `hand-black-captain-commands-unfree-0`, also a scenario
(700 entries, 116 scenarios): the Witch-king without an Army, beside a Free Peoples Army, so "The Black Captain
Commands" offers no recruitment and the bot must choose to move the Nazgûl or to skip. Every other entry and all
conformance games are unchanged.

## 0.3, 2026-12-29: "The Black Captain Commands" and "Long Battle"

The protocol is unchanged. The hosted referee follows these rulings from its next update:

- **"The Black Captain Commands"** (base) recruits Nazgûl only in a free region or an own besieged Stronghold (rulebook
  p. 27).
- **"Long Battle"** (Warriors of Middle-earth) is also playable without an Army with Leadership, just to draw the card.

A bot that works out its own moves must follow these; a bot that picks from the offered options needs no change. The
position suite and the conformance games are unchanged.

## 0.3, 2026-12-29: rulings on the expansions

The protocol is unchanged. The reference referee follows these rulings:

- **"Fire and Shadow"**: the Hobbits of the Shire may cancel its Eye; they are eliminated and the Balrog survives.
- **"Madness and Horror"** may recruit in a free Lórien under "A Power too Great". It is also offered without a target,
  for no effect (`no_effect`).
- **"We Won't Go Back"** also applies to a Sméagol tile drawn by "Orc Patrol", "Isildur's Bane" or "Foul Thing from the
  Deep".
- **"The Gates are Closed"** counts as a Hunt for "We Won't Go Back" and "We Shall Get It". This replaces the ruling of
  2026-12-02.
- **"Armed by Saruman"**: the Dunlendings may also take the hits of "With Doom We Come".

A bot that works out its own moves must follow these; a bot that picks from the offered options needs no change.

Conformance games 201, 202, 302 and 602 have new fingerprints and option numbers (`o`) at the steps where "Madness and
Horror" is now offered for no effect; the choices, the results and the final views are unchanged. The other games are
unchanged.

## 0.3, 2026-12-28: "Rage of the Dunlendings" and a besieged Moria

The protocol is unchanged. A correction of the reference referee: **"Rage of the Dunlendings"** (base) recruits in a
free region, so Moria is no longer offered while a Free Peoples Army besieges it (rulebook p. 10; Card Almanac p. 34).
It is still offered when the Shadow besieges a Free Peoples Army there. A bot that works out its own moves must leave
that option out; a bot that picks from the offered options needs no change.

The position suite: one entry more, `hand-rage-of-the-dunlendings-besieged-moria-0`, also a scenario (699 entries, 115
scenarios). Every other entry and all conformance games are unchanged.

## 2026-12-18: the site's new address, wotr.eu

The protocol is unchanged. The site moved to **wotr.eu**: the hosted referee is `wss://wotr.eu/referee`, the sandbox
`wss://sandbox.wotr.eu/referee`, and the pages are at `https://wotr.eu/referee/…`. The old addresses
(`wotr.behindmedia.com`, `sandbox.wotr.behindmedia.com`) keep working, so running bots need no change.

## 0.3, 2026-12-08: positions of the expansions

WPN (`wpn1`, [positions/README.md](positions/README.md)) covers every ruleset: the ruleset field `base-2e+` and the
canonical key (`base-2e+lome:council`, `base-2e+lome+wome:council,treebeard`, …), the expansions' Characters, cards
(`L`/`W` + side + deck + number) and faction figures inside the base fields, and the fields `sd=` (LoME's special dice),
`ct=` (the Council's tokens), `fa=`, `fd=`, `fo=` (WoME's factions, Faction dice and placed Faction cards). Base lines
are unchanged, byte for byte; the position suite stays the base game's.

## 0.3, 2026-12-08: Warriors of Middle-earth

0.3 adds the expansion **Warriors of Middle-earth** (§15): the rulesets `wome`, `wome:treebeard`, and both expansions
together, `lome+wome`, `lome+wome:council`, `lome+wome:treebeard`, `lome+wome:council,treebeard`; their cards, The
Western Way, Treebeard, the six factions and the Faction dice in [`vocabulary-0.3.json`](vocabulary/vocabulary-0.3.json)
(marked `"expansion": "wome"`); twelve decision kinds (`DISCARD_EXCESS_FACTION_CARD`, `DEAD_MEN_ESCORT`,
`FACTION_FOLLOW`, `DISBAND_ARMY_OF_THE_DEAD`, `FACTION_MOVE`, `FACTION_ATTACK_CONTINUE`, `FACTION_RETREAT`,
`FACTION_ADVANCE`, `TRANSPORT_SELECTION`, `COMPANION_FLIGHT`, `ACTION_DIE`, `FACTION_ENTRY`), options and die actions,
the Faction die as `die` 11, the view's `wome` object, the `random_faction_die` event and the expansion's hidden
choices. Six conformance games: 401 and 402 (`wome`), 501 and 502 (`wome:treebeard`), 601 (`lome+wome`), 602
(`lome+wome:council,treebeard`).

Backwards compatible: a 0.1 or 0.2 bot is only ever given the rulesets it declares, and nothing of the base game or
Lords of Middle-earth changes. The hosted referee says `wotr-bot/0.3` from its next update and offers Warriors of
Middle-earth games once the expansion is released on wotr.behindmedia.com. The example bot speaks 0.3 and declares
every ruleset; its `--rulesets` keeps `lome+wome:council,treebeard` whole (a comma before `base`, `lome` or `wome`
separates rulesets).

Two corrections to the 0.2 file, carried in 0.3 (0.1's and 0.2's files stay as published): `fp-strat-20` is "Swords
in Eriador", as printed (they said "Swords of Eriador"); `CARD_CHOICE` lists `move_companion` (a card's move of a
Companion, every ruleset), and `LEADER_REROLL` (§5, the official rules) is listed with its `card_choice`.

## 0.2, 2026-12-02: five rulings

The protocol is unchanged. The reference referee follows five rulings decided after an audit of the Card Almanac's
rulings against the rulebooks and the cards:

- **"Faramir's Rangers"** (base) is always playable: the card has no "Play if", and a card may be played when its
  effects cannot be fully applied (rulebook p. 22). Played with no Shadow Army to strike and no Free Peoples Army in
  Osgiliath, it changes nothing (`no_effect`).
- **"Horde from the East"** (base) is playable whenever the Southrons & Easterlings are "At War", its only "Play if".
  It recruits in a free region on the eastern edge of the map, and nothing when none is free (`no_effect`).
- **The Witch-king, Chief of the Ringwraiths** (Lords of Middle-earth) may replace the Black Captain while the
  Fellowship is on the Mordor Track; he still cannot be placed with the Fellowship there.
- **"We Shall Get It"** (Lords of Middle-earth) is also offered for the Hunt tile drawn by "Orc Patrol", "Isildur's
  Bane" and "Foul Thing from the Deep" (Hunt-triggering cards); not for "The Breaking of the Fellowship" nor for "The
  Gates are Closed".
- **Meriadoc and Peregrin, Hobbits of the Shire** (Lords of Middle-earth, the Council of Rivendell) may cancel the
  standard Hunt tile drawn by "Isildur's Bane" (cancelling a tile is not reducing its damage) and by "The Breaking of
  the Fellowship" (then nobody separates for that tile, and, as that card is no Hunt, "Worn with Sorrow and Toil" is
  not triggered): a `GUIDE_ABILITY` decision, as in a Hunt.

Conformance game 201: three new Shadow questions ("We Shall Get It" after a Hunt card's tile, steps 331, 383 and 545),
each declined, so the rest of the game, its result and its final views are unchanged. Game 202: four Action decisions
offer "Faramir's Rangers" (`no_effect`) as well (steps 493, 499, 502 and 512): their fingerprints follow, and the `o` of
the same choice moves past the new options at steps 493, 499 and 502; the result and the final views are unchanged.
The other five games are unchanged. The position suite: entry `g579-188` offers "Faramir's Rangers" (`no_effect`) at
its first decision, its fingerprint and `covers` (`offered:no_effect`) follow.

## 0.2, 2026-11-30: the conformance games by the official rules

The protocol is unchanged. All seven conformance games are recorded anew, played by the official rules (§9):
`"official_rules": true` at their top, every option the rulebook allows offered (`no_effect` marking those that change
nothing) and the passes on a hidden hand asked. The base games now say `wotr-bot/0.2`. Before, they were played by the
pruned rules, whose option lists the reference engine keeps changing as it leaves out more options that change nothing
(Combat cards with no effect, 2026-11-30); a referee by the official rules is unaffected by such changes. New results:
101 and 103 end at the turn cap, 102 is won by the Shadow (Corruption); 201 ends at the turn cap, 202 is won by the
Shadow (Corruption); 301 is won by the Shadow (Corruption), 302 ends at the turn cap.

## 0.2, 2026-11-25: every card question a scenario

The protocol is unchanged. The position suite (`positions/suite-base.jsonl`): 698 entries, 114 scenarios. Every
question an Event card asks is now a scenario of its own, for the side it asks (`question:CODE:SIDE:SHAPE`): a card
may ask several (The Ringwraiths Are Abroad's Event and its Combat card, Words of Power), and a bot meets one in an
ordinary entry only if it makes the same moves. Found when a certified bot still answered some of them with a default
in a long match. The sandbox's certification run plays the new suite from its next update.

## 0.2, 2026-11-23: the official rules and certified bots

- **The official rules, no house rules** (§9): a referee that says `"official_rules": true` in `new_game` offers every
  option the rulebook allows (`no_effect` marks those that change nothing) and asks every question it asks: the Leader
  re-roll (`LEADER_REROLL`, §5), declining a "may draw" (`draw` with `skip`), Mighty Attack's Companion, the Guide
  after a Hunt separation, every reveal path (`reveal`'s `strongholds`), the Voice of Saruman's Settlements when
  Regulars are short (`voice_of_saruman`'s `regions`), and the passes on a hidden hand (`hidden_passes`).
- **A question that changes nothing is answered by the referee**: a `choice` event with `for_you`, no `decide` (§8).
- **The Lidless Eye's options** carry `die` and `face` (`count` kept, §5). Conformance game 202: three fingerprints
  follow; every choice, the result and the final views are unchanged. The other six games are unchanged.
- **Certified bots**: the sandbox's certification run, `?certify=base` (games against `greedy` and `random`, the
  position suite's 594 entries on each side, 15 scenarios) and its verdict (README, "Certify your bot"). A game from a
  position (`start`, `suite_entry`, `view`) and a scenario (`scenario`, `played_for_you`), §9. The suite and the
  position notation (WPN) are in [`positions/`](positions/).

## 0.2, 2026-11-20: the sandbox

The protocol is unchanged. A test referee for the site's bot testers, `wss://sandbox.wotr.behindmedia.com/referee`,
with sandbox keys: greedy, random or self-play opponents, up to 1000 games, clocks from 20 ms, fixed seeds, results and
logs per key (README, "A sandbox to test your bot"); the `options` message's `match` object carries `sandbox` (true).
The hosted referee's matches are between two bots; our greedy bot is in the sandbox.

## 0.2, 2026-11-18: bot tournaments

The protocol is unchanged. TOURNAMENTS.md describes the site's bot tournaments: a bot is a Docker image that reads
`WOTR_REFEREE_URL` and `WOTR_SEAT_TOKEN` from its environment and plays one game; the `options` message's `match`
object carries `tournament` (true), `game_number`, `games`, `clock_ms`, `max_turns`, `timeouts_forfeit` (1),
`paired_seeds` and `frozen_between_decisions` (the bot is paused between its decisions; the clock starts after the
thaw).

## 0.2, 2026-11-18: game logs

The protocol is unchanged. §10 now defines the **protocol log** a referee keeps of each game ("Game logs"): JSON
Lines, one message a line with `t`, `side`, `dir` and the message as sent in `line`; a one-seat log; a zip of several
games with `games.json`. This is the format referees already wrote (matches, hosted bots' games); it is now the
standard for downloads of matches' and tournaments' games.

## 0.2, 2026-11-17: Worn with Sorrow and Toil's discard face down

The protocol is unchanged. The card the Free Peoples discard from their hand to "Worn with Sorrow and Toil" is
discarded face down, as the rules' discards from the hand are: it no longer shows in the public `discards` of either
view, but in `discarded_face_down` (and the opponent's `opponent_discarded_face_down` count). Conformance game 302:
its `final_views` follow (two such cards move); every choice and fingerprint is unchanged. The other six games are
unchanged.

## 0.2, 2026-11-15: an Elven Ring on a Will of the West, and Fire and Shadow past the Balrog

The protocol is unchanged. The referee follows two rules corrections. An Elven Ring may turn a Will of the West die
into another result while "The Day Without Dawn" may still come (that card discards unused Will of the West dice), so
`elven_ring` options with `"from":"WILL_OF_THE_WEST"` are offered again in those games. In Lords of Middle-earth, a
reveal whose way must pass the Balrog in Moria draws the Balrog's tile ("Fire and Shadow") as well as Moria's,
unless "Balrog of Moria" is on the table to make the way through Moria a choice. The conformance games follow:
`game-101`, `game-102`, `game-201` and `game-301` keep their choices with new option numbers and fingerprints
(each earlier fingerprint is the new options without the Ring's Will of the West changes), `game-103` and `game-302`
are recorded anew from the same seeds (both won by the Free Peoples (Ring), in turns 20 and 24); `game-202` is
unchanged.

## 0.2, 2026-10-31: the price of forcing a card off is discarded face down

The two cards the Shadow pays to force "A Power too Great" or "The Power of Tom Bombadil" off the table are discarded
face down, as the rules' discards from the hand are: the Free Peoples' `choice` event shows that `use_die` option
without `pay` and `o`, with `"hidden":true`, and `die_used` has no `pay` for them (SPEC §8). A bot that reads `pay`
from the opponent's choice must expect it to be absent. The referee also no longer asks which Companion forfeits his
Leadership to "Mighty Attack" (the lowest one goes), and no longer offers "Daring Defiance" under "The White Rider".
`politics_advanced` may carry `"back":true` (a step away from war, "Stormcrow").
Conformance games 201, 202 and 301: their `final_views` follow (the paid cards are face down); every choice and
fingerprint is unchanged.

## 0.2, 2026-10-31: no Event card without an effect

The protocol is unchanged. The referee no longer offers to play an Event card that would change nothing, also when
playing it would draw a card (Gandalf the Grey as the Guide, the Palantír). The conformance games follow: `game-101`,
`game-102` and `game-201` keep their choices with new option numbers and fingerprints, `game-103`, `game-202` and
`game-302` are recorded anew from the same seeds (`game-103` now a Ring win, `game-202` ends at the turn cap).

## 0.2, 2026-10-29: Vilya and a changed Will of the West

An added field, so 0.2 stays: a `KEEPER_RING` option for Vilya on a Will of the West die that was changed into another
result (as the War of the Ring Almanac, Expansions, rules) carries `face`, one option per result it may be kept as
(e.g. `EVENT` and `CHARACTER` after a Character card). Every other Keeper Ring option is unchanged. Conformance
game-301's decision fingerprint at step 51 follows.

## 0.2 (2026-10-24)

Rulesets and the expansion Lords of Middle-earth, with and without its Council of Rivendell (SPEC.md §13).
**Backwards compatible**: everything of 0.1 is unchanged for the base game, byte for byte. A bot without `rulesets`
in its `hello` (every 0.1 bot) plays the base game and is never given another; a 0.2 referee accepts any
`wotr-bot/0.x` bot.

- `hello`: the protocol says `wotr-bot/0.2`; a bot may declare `"rulesets": ["base", "lome", "lome:council"]`.
- `new_game` of an expansion's game: `"variant": ["lome"]` or `["lome", "council"]` and `"ruleset"` (the canonical
  key); `rules` stays `base-2e`.
- The vocabulary (`vocabulary/vocabulary-0.2.json`, a superset of 0.1's): the expansion's cards keyed `lome-…`, its
  characters and the versions of base characters, the special dice and their faces (`CARD_DRAW`, `USE_BALROG`), the
  Elven Rings (`ring`), the Sméagol tiles, the Council's Action tokens, the decision kinds and die actions.
- Five decision kinds: `SPECIAL_DIE`, `KEEPER_RING`, `SETUP_VERSION`, `SETUP_GUIDE`, `COUNCIL`; new options in
  `ACTION` (`use_token`, the special dice's `special_die`, the new die actions), `EXTEND_SIEGE` (`evil_knowledge`)
  and `CARD_CHOICE` (`ability`); `ring` on `elven_ring` and `force_discard`.
- A secret choice: a Companion's version (`SETUP_VERSION`), shown to the opponent only as the base Companion until
  the game reveals it (`version_revealed`).
- Events: `random_special_die` among the random outcomes; the expansion's board events.
- The view: a `lome` part in an expansion's game only.
- Conformance: four games of Lords of Middle-earth (`game-201`, `game-202`; with the Council `game-301`, `game-302`);
  the three base games are unchanged.
- Online play against people on the hosted site (SPEC.md §14, in use since 2026-10-22): bot keys, `seek`, the `game`
  and `correspondence` clocks, coming back after a drop; bots are offered games of the rules they declare.
- The example bot (`examples/python/random_bot.py`) speaks 0.2: it declares `"rulesets": ["base", "lome",
  "lome:council"]` (fewer with `--rulesets`), logs each game's ruleset and says version `0.2`.

## 0.1 (2026-10-21)

The first draft, as implemented by the reference referee: the session, decisions with option lists and fingerprints,
the 26 decision kinds of the base game, the vocabulary, the view, the events, conformance games and matches; the
hosted referee (SPEC.md §12).
