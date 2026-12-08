# The position suite

`suite-base.jsonl`: 698 positions of the base game, one JSON object a line, which the sandbox's certification run plays
(README, "Certify your bot"): each from its position, your bot on each side in turn, up to the entry's next quiet
position. A bot with an engine of its own can also replay them itself to check its copy of the rules.

## An entry

- `id`: the entry's name (`hand-…` for hand-made positions, `g…` for positions harvested from games).
- `position`: the start, a **WPN** line (below); `after`: the position the entry's decisions reach.
- `steps`: the decisions and random outcomes in order. A decision: `side`, `decision` (the kind, §5), `fingerprint`
  (§4), `options` (each option's fields without `o` and `text`) and `choice` (the option taken). A random outcome:
  `{"random": {…}}`, as the `random_*` events (§8).
- `covers`: the tags the entry covers (cards offered and played, decision kinds, Hunt tiles, questions of the official
  rules).
- `scenario` (114 entries): `tag`, `from` and `side`: the certification run plays the first `from` decisions itself,
  then your bot answers that side's question (`new_game` says `scenario` and `played_for_you`). Every question a card
  asks, for the side it asks, is one: its tag is `question:CODE:SIDE:SHAPE` (`question:SC23:sh:whose-leadership-and-abilities-are-cancelled`:
  the question's words with names and numbers left out); an entry `…-qN` is a copy of the harvested entry `…` for one
  of them.

Every entry is played by the official rules (SPEC.md §9).

## WPN, the position notation (wpn1, base game)

One line, ASCII, fields separated by single spaces, always present, in this order. The first four are positional
(like FEN), the rest keyed (`key=value`) so a person can read them. Keys of the vocabulary (§6 of the protocol) are
used throughout, with short codes for the frequent ones .

```
wpn1 base-2e t1 R b=… k=… p=… f=… c=… d=… h=… cf=… cs=… r=… fl=… [end=…]
```

| Field | Meaning | Form |
|---|---|---|
| `wpn1` | notation version | |
| `base-2e` | the ruleset: `base-2e`, or an expansion's (`base-2e+lome:council` …, each adding fields: below) | as `rules` in `new_game`, an expansion's with its `ruleset` |
| `t1` | turn | `t` + number |
| `R` / `F.d` / `H` / `A:S` … | phase; for `A` the side to act (`F`/`S`); for `F` (its question open) the flags `d` declared, `g` Guide changed: `F`, `F.d`, `F.g`, `F.dg` | |
| `b=` | the board: every region with figures, a captured Settlement or a siege, in vocabulary order, `/`-separated | `slug[!C][#B]:item,item…` |
| `k=` | casualties per nation (the Free Peoples' units out of the game) | `go1.1/ro2`, or `-` |
| `p=` | the Political Track, the 8 nations in vocabulary order | steps to war 0–3, `a` if active: `3,3a,2,3,3,1a,1a,2a` |
| `f=` | the Fellowship: its region (on the Mordor Track too), the Mordor step if there, Progress, Corruption, hidden or revealed, the Guide, the other Companions in vocabulary order | `where[,m<step>],p<progress>,c<corruption>,h\|r,<guide>[,companions]` |
| `c=` | Characters out: eliminated `x:`, replaced `r:` | `x:bor,mer;r:str`, or `-` |
| `d=` | Action dice, Free Peoples `/` Shadow, in die order (options name dice by index) | one die each: see below |
| `h=` | Hunt tiles not in their starting place | `d:eye-1,3-2;y:elven-cloaks;x:…;p:…`, or `-` |
| `cf=`, `cs=` | Event cards of each side not in the deck, by zone: `h:` hand, `t:` on the table, `d:` the discard pile (face up), `x:` discarded face down | `cf=h:FC14,FS06;t:FS13;d:FC02,FS20;x:FC07`, or `-` |
| `r=` | Elven Rings, Free Peoples `/` Shadow; `*` used this turn | `3/0`, `2*/1` |
| `fl=` | turn flags: `h` the Shadow must hunt, `m` Messenger of the Dark Tower used, `f` the Fellowship acted (Mordor) | letters, or `-` |
| `end=` | only when the game is over: winner and how | `F:ring`, `S:corruption`, `S:military`, `F:military` |

**The board.** A region item is a nation's army, `<nation><regular>[.<elite>[.<leaders>[.<nazgul>]]]` with trailing
zeros dropped (nations `dw el go no ro is sa se`; `sa5.0.0.1` is five Regulars and a Nazgûl), or a Character on the
map by its code; the armies first in nation order, then the Characters in vocabulary order. `!F`/`!S` marks a
Settlement controlled by the side that did not start with it (only then: the default is its nation's side; `!-` one
controlled by neither), `#F`/`#S` a siege with that side besieged. Examples: `osgiliath!S:sa3` (Osgiliath captured,
three Sauron Regulars in it); `minas-tirith#F:go3.1.1,sa6.2.1,ara,wit` (Gondor besieged in Minas Tirith with
Aragorn, the Witch-king's army outside).

**Codes.** Characters: `gtg str bor leg gim mer per gtw ara gol wit sar mou` (the Ring-bearers, `rb`, are
implicit in `f=` and written only as its Guide, when no Companion is left).
Cards: side and deck and number, `FC14` = `fp-char-14`, `SS03` = `sh-strat-03`. Die faces: `C` Character, `A` Army,
`M` Muster, `X` Army/Muster, `E` Event, `W` Will of the West, `Y` Eye. A die: its face in upper case if available,
lower case if used (`_` a used die without a face), `?` not rolled yet, `+` before the face if it is in the Hunt Box
(`+Y` an Eye, `+C` a Free Peoples die used to move the Fellowship, `+?` a die there without a face). Hunt zones: `p`
pool, `s` set aside, `y` ready, `d` drawn, `x` removed; only tiles not in their starting zone are named (a standard
tile starts in the pool, a special tile set aside), in vocabulary order.

**What is derived, not written.** Reinforcements (the vocabulary's piece totals minus the board and the casualties),
the deck (every card not in another zone), Victory Points (from the Settlements' control), a Character not on the map,
in the Fellowship or in `c=` is not in play yet. One fact, one place: that is what makes the line unique.

**Not part of a position.** The order of the decks and of the Hunt Pool (draws are random), the generator's seed, the
history of the game (as in FEN, which also leaves out the repetition history).

**Canonical form and the position id.** A writer always produces the canonical form (fixed field order, regions and
cards in vocabulary order, defaults omitted, trailing zeros dropped); two positions are the same exactly when their
canonical lines are equal. The **position id** is the 64-bit FNV-1a of the line (as the decision fingerprint, §4 of the
protocol), 16 hex digits. A reader accepts only canonical lines in the suite; elsewhere it may accept any order.

A Companion of the starting Fellowship is always in play, eliminated (`x:`) or replaced (`r:`): `c=` is whole.

## WPN for the expansions (wpn1)

Every ruleset of the protocol has positions: Lords of Middle-earth (LoME) with and without the Council of
Rivendell, Warriors of Middle-earth (WoME) with and without Treebeard, and both together. Base lines are unchanged, byte for byte.

**The ruleset field.** `base-2e` for the base game; for an expansion's ruleset `base-2e+` and the ruleset's canonical
key, as `ruleset` in `new_game` (SPEC.md §13): `base-2e+lome`, `base-2e+lome:council`, `base-2e+wome`,
`base-2e+wome:treebeard`, `base-2e+lome+wome`, `base-2e+lome+wome:council`, `base-2e+lome+wome:treebeard`,
`base-2e+lome+wome:council,treebeard` (expansions in vocabulary order joined by `+`, then `:` and the variants in
vocabulary order joined by `,`; any other spelling is not canonical and is refused).

**The fields.** An expansion's line has the base game's fields, with the additions below inside them, and after `fl=`
the expansions' own fields, always present in their rulesets (`-` when empty), in this order: LoME `sd=`, the Council
`ct=`, WoME `fa=`, `fd=`, `fo=`; `end=` stays last.

```
wpn1 base-2e+lome+wome:council,treebeard t6 A:F b=… k=… p=… f=… c=… d=… h=… cf=… cs=… r=… fl=… sd=… ct=… fa=… fd=… fo=… [end=…]
```

| Field | What the expansions add | Example |
|---|---|---|
| `b=` | Characters of the expansions by their codes (below). WoME: a faction's figures in a region, `<faction><n>`, after the armies and before the Characters, factions in vocabulary order (`dea` Dead Men, `eag` Eagles, `ent` Ents, `cor` Corsairs, `dun` Dunlendings, `spi` Spiders); The Western Way is a region (`the-western-way`) | `umbar:se3,cor3`, `moria:sa2,bal`, `erech:dea3,bcg` |
| `f=` | LoME: the Companions in their true versions (`gtn` Gandalf the Grey, Keeper of Narya; with the Council the alternates `bcg gdl lep mhs phs sdu`), `!` after a Companion whose version the Shadow knows where nothing on the board shows it (below) | `f=parth-celebrant,p0,c0,r,str,leg,gtn!,gdl,mhs` |
| `d=` | The Council: `=` before the Free Peoples die in the Fellowship Box (Strider, Dúnadan's die, always a used one) | `d=x=wmC/meeccAA` |
| `cf=`, `cs=` | The expansions' cards by their codes (below). A zone `o:`, out of the game, for a card that starts in a deck; a card that starts out of the game (LoME's "We Shall Get It", the base cards an expansion replaces, WoME's Call to Battle cards) is out of it unless another zone names it. WoME: `.n` after a Faction card that holds `n` faction figures ("The Stone of Erech"). After a card the opponent knows something of (LoME's "Wind from the West" shows a hand): `!` known to be where it is (in the hand, or among the face-down discards), `?` known to be in the hand or discarded face down | `cf=h:FS01!,WFF05;t:WFF06.2;x:FC05?;o:FC07` |
| `r=` | LoME: the Elven Rings by name, `vil nen nar`, each side's in vocabulary order (`-` none), `*` used this turn as before; a Ring the Shadow has used is out of the game, in neither list. The counts follow | `r=vil,nen,nar/-`, `r=nen/vil*` |
| `fl=` | LoME: `b` the Balrog is active. WoME: `d` Strider (Aragorn) is with the Army of the Dead, `o` Old Forest is an Entwood ("Fathers of Trees"), `t` Treebeard is active. All letters in the order `hmfbdot` | `fl=hb`, `fl=dot` |

| Field | Meaning | Form |
|---|---|---|
| `sd=` | LoME: the special dice in vocabulary order (`vilya nenya narya balrog gothmog`), comma-separated; each `*` if it is the die its side kept this turn, then its place: `-` not in the pool, `?` in the pool, not rolled, `r` rolled (the keep choice to come), `a` kept and available, `s` set aside, `u` used, `+` in the Hunt Box, `x` removed from the game; then the face it shows, if any, as its index 0–5 in the vocabulary's list of that die's faces | `sd=-,-,*a3,?,x`, `sd=s0,*+5,-,*u1,-` |
| `ct=` | The Council: the Action tokens and flags, letters in this order: `M` the Shadow holds "Move Nazgûl and Minions", `m` it was used, `A` the Shadow holds "Advance a Shadow Nation", `a` it was used, `u` a token was used this turn, `p` the Shadow passed with only tokens left since the Free Peoples last acted, `s` the turn-1 choice of Companions starting outside the Fellowship was made; `-` none | `ct=Ms`, `ct=MmAas` |
| `fa=` | WoME: each faction not in its starting state (not in play, none waiting, none out of the game), in vocabulary order, `/`-separated: `<faction>:<status>` (`n` not in play, `i` in play, `x` out of the game for good), then `w<n>` its figures waiting on its reference card, `k<n>` its figures out of the game (Free Peoples figures lost do not return to the box), and for the Dead Men the Characters with the Army of the Dead; `-` none | `fa=dea:i,w1,k2,bcg/eag:i/cor:n,w2` |
| `fd=` | WoME: the Faction dice, Free Peoples `/` Shadow: `-` not in the pool, else the die as in `d=`, its faces `R` Recruit, `P` Play/Draw, `Q` Recruit/Play, `D` Recruit/Draw, `Z` Wild (the Shadow's), `Y` the Shadow's Eye (`+Y` in the Hunt Box) | `fd=R/z`, `fd=p/+Y`, `fd=?/-` |
| `fo=` | WoME: the cards placed on each side's Faction deck ("By Chance or by Foresight"), Free Peoples `/` Shadow: `t:` on top, `b:` at the bottom, each in drawing order, `k:` who knows them (`F`, `S` or `FS`); `-` none | `fo=t:WFF02;b:WFF04;k:F/-` |

**Codes.** Characters of LoME and the Council: `elr` Elrond, `gal` Galadriel, `gtn` Gandalf the Grey (Keeper of
Narya), `sme` Sméagol, `bcg` Boromir (Captain-General), `gdl` Gimli (Dwarven Lord), `lep` Legolas (Elven Prince),
`mhs` Meriadoc and `phs` Peregrin (Hobbits of the Shire), `sdu` Strider (Dúnadan), `bal` the Balrog, `got` Gothmog,
`mbn` the Mouth of Sauron (Black Númenórean), `wcr` the Witch-king (Chief of the Ringwraiths); WoME's `tre`
Treebeard. Cards: an expansion's card has its letter in front, `L` Lords, `W` Warriors, then side, deck and number as
in the base game; WoME's decks `F` Faction and `B` Call to Battle: `LFC25` = `lome-fp-char-25`, `LSC17` =
`lome-sh-char-17` ("A Balrog is Come!"), `LSC00` "We Shall Get It", `WFF01` = `wome-fp-faction-01`, `WSB06` =
`wome-sh-ctb-06`, `WFC15` = `wome-fp-char-15` (The Western Way). Hunt tiles by key as before (`smeagol-1` …: two
start in the pool, two set aside).

**What is derived, not written.** As in the base game, plus: a faction's figures in the box (its figures, 8, less
those on the map, waiting, on Faction cards and out of the game); the Elven Ring counts (from the Rings' owners);
which Companions' versions the Shadow knows where play shows it (below).

**Hidden information, as in the base game.** The line is the referee's position: what a side hides is written as it
is, as the base game writes the hands and the face-down discards. So the Companions' true versions (the Shadow sees
the base Companion until a version is revealed), the Faction hands and face-down Faction discards, and the cards
placed on a Faction deck even where the opponent doesn't know them. What one side knows of the other's hidden things
is public, so written too: `!` after a version the Shadow knows, `!`/`?` after a card whose place the opponent knows,
`k:` in `fo=`. A version's knowledge is written only where the board does not show it: a Companion who guides, or is
out of the Fellowship (on the map, eliminated, replaced), is known; one not in play is not; for a Companion in the
Fellowship who doesn't guide, `!` says the Shadow knows his version (he guided before, or "Lure of the Ring" picked
him). Not part of a position, as before: the order of the decks and of the Hunt Pool (but for the cards placed on a
Faction deck, which are no draw), the generator, the history. A side's view (`v=`) is not defined yet, for the base
game neither; it will show an unknown version as the base Companion and the opponent's hidden Faction
cards and unknown placed cards as counts.

**Not a quiet position.** What exists only inside a procedure is never in a line, and the writer refuses a state
holding it: the Hunt tile Nenya or "We Shall Get It" is offered for, LoME's transient flags (Evil Knowledge, Orderly
Withdrawal, Great Sorcery, Spear of Terror), the Hobbits gone with "The Art of Disappearing" in a battle, WoME's figures
moved with an Army or in a battle, Characters joining mid-round, the Call to Battle flags, "Borne up on the Wind", and
the round's "Orderly Withdrawal" and the battle's "Majesty and Glory". LoME's setup choices (versions, the Council's
Companions) come before the first quiet position. The ladder's handicaps (`base:handicap`) have no positions.

**Examples** (from games of the referee's engine). LoME with the Council, turn 6, the Shadow to act: Gothmog's die kept and
available, the token "Move Nazgûl and Minions" held, Meriadoc's version known to the Shadow:

```
wpn1 base-2e+lome:council t6 A:S b=ered-luin:dw1/grey-havens:el1.1.1/the-shire:no1/north-downs:no0.1/bree:no1/ettenmoors:sa1/weather-hills:sa1/north-dunland:is1/south-dunland:is1/orthanc:is3.1/trollshaws:sa0.1/angmar:sa1/mount-gundabad:sa2/lorien:el1.2.1/rivendell:el0.2.1/moria:sa2/edoras:ro1.1/helms-deep:ro1/fords-of-isen:ro2.0.1/dol-amroth:go3/pelargir:go1/minas-tirith:go3.1.1/osgiliath:go2/south-ithilien:sa0.2/carrock:no1/woodland-realm:el1.1.1/dale:no3.0.1/erebor:dw1.2.1/iron-hills:dw1/north-rhun:se2/south-rhun:se3.1/dol-guldur:sa5.1.0.1/umbar:se4.1/far-harad:se3.1/khand:se2/nurn:sa2/gorgoroth:sa3/minas-morgul:sa6.1.0.1,got/barad-dur:sa4.1.0.2/morannon:sa5 k=- p=1,0a,1,2,0a,0a,0a,0a f=eastern-brown-lands,p0,c0,r,sdu,mer!,bcg,phs c=x:leg,gtn,gdl d=mwCC/+?+?+?+?mA+Y h=d:eye-4,2-2,1-1 cf=h:FC12,FC21,FS07,FS09,FS14,LFC28;d:FC09,FS19;x:FC05,FC08,FC17,FC18,FC19,FC24,FS06,FS08,FS10 cs=h:SC03,SC06,SS05,SS19,SS21,LSC25;d:SS18,SS22;x:SC07,SC08,SC20,SS16,LSS25 r=vil,nen,nar/- fl=h sd=-,-,-,-,*a0 ct=Ms
```

WoME, turn 12, the Free Peoples to act: four factions in play, the Shadow's Faction die used as Recruit/Draw, two
Free Peoples Faction cards placed at the bottom of their deck that only they know:

```
wpn1 base-2e+wome t12 A:F b=ered-luin:dw1/grey-havens:el1.2.1/the-shire:no1/north-downs:no0.1/bree:no1/north-dunland:is6,dun3/south-dunland:is5,dun3/orthanc:is1.6,sar/eagles-eyrie:eag6/angmar:sa2.1,wit/mount-gundabad:sa2/lorien:el1.2.1/rivendell:el0.2.1/moria:sa2/eastemnet:ro1.0.1/edoras:ro1.1/helms-deep:ro1/dol-amroth:go3/pelargir:go1/osgiliath:go3.1.1/eastern-emyn-muil:sa5.1,spi1/north-ithilien:go2/carrock:no1/woodland-realm:el1.1.1/narrows-of-the-forest:sa0.0.0.1/dale:no3.0.1/erebor:dw1.2.1/iron-hills:dw1/north-rhun:se2/south-rhun:se3.1/dol-guldur:spi1,mou/umbar:se3,cor3/near-harad:se6.3/nurn:sa7/gorgoroth:sa3.0.0.1,se5/minas-morgul:sa5,spi2/barad-dur:sa4.1/morannon:sa5.0.0.2 k=ro1 p=0a,0a,0a,0a,0a,0a,0a,0a f=north-ithilien,p0,c0,r,gtg,bor,mer,per c=x:str,leg,gim d=emXw/+?+?+?+?eAMeXe h=d:eye-1,eye-4,2r,1r-1,0r-2 cf=h:FC06,FS02,FS16,FS17,FS18,WFF01,WFF03,WFF11,WFF14,WFC22;t:FS03;d:FC09,FC10,FS19,WFF18,WFF19,WFC19;x:FC14,FC16,FC24,FS01,FS04,FS06,FS07,FS08,FS10,FS11,FS12,FS13,FS14,FS15,FS20,FS21,FS23,WFF04,WFF05,WFF07,WFF08,WFF15,WFF17,WFC15,WFC18,WFC20,WFC21 cs=h:SC15,SC19,SC22,SS07,SS08,SS21,WSF01,WSF08,WSF09,WSF10;d:SC06,SC07,SC08,SS02,SS12,SS23;x:SC03,SC04,SC05,SC10,SC12,SC13,SC14,SC16,SC17,SC18,SC21,SS03,SS04,SS09,SS13,SS14,SS15,SS19,WSF02,WSF06,WSF16,WSS11 r=0/0* fl=- fa=eag:i/cor:i/dun:i/spi:i fd=p/d fo=b:WFF16,WFF12;k:F/-
```
