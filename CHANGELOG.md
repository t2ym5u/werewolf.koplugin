# Changelog

## [1.1.14] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.1.13] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.
- Famous-village aliases no longer use characters under trademark or current
  copyright (42 English, 62 French: superheroes, film, comic and cartoon
  characters, Le Petit Prince...); they are replaced one for one with
  public-domain literary and folk characters (the Three Musketeers, Tom Sawyer,
  Jim Hawkins, Guignol, Baba Yaga...). Three French narration lines no longer
  name Astérix or Hercule Poirot. Seeded alias picks may differ from the
  previous version.

## [1.1.12] - 2026-12-09

### Changed
- Picks up game-common 1.24.0: a shared Display setting in the menu (larger
  text, thicker grid lines, landscape controls on the left; one choice for
  every game), and the Records screen and Daily Challenge solves where the
  game reports them.

## [1.1.11] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.1.10] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.1.9] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.1.8] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action (timer tick, computer's
  move, card flip) no longer runs once the game is closed or a new game has
  started, and the game is saved a few seconds after a move instead of after
  every one, and at once on close, suspend or power-off.
- The README screenshot shows the game in English.

## [1.1.7] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.1.6] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.1.5] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.1.4] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.1.3] - 2026-11-09

### Fixed
- A language tried once in the game's Language menu no longer sticks for
  good: the game follows KOReader's language (French when KOReader is in
  French), and a language picked in the game holds until KOReader's language
  changes. A language picked with an earlier version is forgotten once.

## [1.1.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.1.1] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.1.0] - 2026-11-03

### Added
- Medieval, Space station and Pirate ship themes: 9 narration variants for
  every night and day step (was 2 to 5), in French and English — 207
  narration lines per theme and language instead of 76.

### Changed
- No narration line repeats within a game while another is left: once a
  theme's own lines for a step have all been read, the classic village's
  lines for that step are used before any repeat.
- The lines already heard are remembered from one game to the next (one
  memory per theme and language): a new game starts with the lines the
  table hasn't heard yet.

## [1.0.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.0.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.0.0] - 2026-10-30

### Added
- First release: a game master for the classic werewolf party game, 6 to 18
  players. Player names (remembered), suggested role composition per player
  count, editable with − / +.
- 22 roles: villager, werewolf, big bad wolf, accursed wolf-father, white
  werewolf, seer, witch, hunter, cupid and the lovers, guard, little girl,
  elder, village idiot, fox, raven, bear tamer, knight with the rusty sword,
  scapegoat, the two sisters, wild child, thief and pied piper; optional mayor
  election.
- Pass-the-reader role distribution with a neutral hand-over screen; night
  steps for each waking role with a narration to read aloud; dawn
  announcements, hunter's shot, debate timer and vote; win detection (village,
  werewolves, lovers, white werewolf, pied piper) and a full game log at the end.
- French and English content (narration variants, flavour lines, role cards)
  with five themes: Classic village, Famous village (famous aliases for every
  player), Medieval, Space station and Pirate ship.
- The game is saved after every step and resumes where it was left, never on
  a secret screen.
