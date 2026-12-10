# SamSho Reader

**English** · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) ·
[Português (Brasil)](README.pt-BR.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

A screen-reader mod for **SAMURAI SHODOWN** (2019; Steam, PC). It speaks the game's menus, story, command lists, tables and on-screen text through the screen reader you already use (NVDA, JAWS), in the language the game is running in.

By Bruno Broiero, with help from Claude.

## What it does

- The main menu and every submenu, with each entry's description.
- Options: game, display, sound (volumes in %), language and subtitles, button config (each action with its key or button).
- Character select, including random, costumes and colours; stage select; side assignment in Versus.
- Descriptions: with the cursor on a fighter or a stage, F1 or the right stick to either side says what it looks like.
- Story: subtitles and dialogue, unlocks, epilogue and credits.
- Tutorial: instruction, task and closing message, with the keys as words.
- Command list: every move with its command in the notation you choose; walked with the stick or F2 / F3.
- Pause and Training settings.
- Database: profile, own rankings, general records.
- Gallery: movies, artwork, voices and music, with their tabs and pages.
- Online: leaderboards, ranked and casual battle screens, ghost lists in Ghost Battle.
- Results: the winner's line is read by itself; the score is held and asked for with the stick or F1.
- Unlock banners and notices.

Not read:

- The congratulations screen at the end of the story is a picture with no text.
- Online rooms and chat were not tested with opponents.

## Installing

You need the Steam PC version of SAMURAI SHODOWN, Windows x64 and a running screen reader (NVDA or JAWS). UE4SS, the mod loader for Unreal games, comes inside the zip, in the build that works with this game.

**Only official copies are supported.** The mod is made for the current official version of the game. On a cracked, modified or outdated copy it can misbehave, and problems that only happen there will not be fixed.

Extract everything in the zip into `SamuraiShodown\Binaries\Win64` (in Steam: `steamapps\common\SamuraiShodown\SamuraiShodown\Binaries\Win64`): `dwmapi.dll`, the `ue4ss` folder and the `docs` folder.

Start the game from Steam, not from the .exe: without Steam it starts in English and offline. The mod says "SamSho Reader" as soon as it is running; if you do not hear it, F8 names the screen reader it found. No game file is modified.

To uninstall, delete `dwmapi.dll`, the `ue4ss` folder and the `docs` folder. UE4SS and PRISM, the library that speaks to the screen reader, ship under their own licences: see `THIRD-PARTY.md`.

## Keys

Outside a fight:

| Key | Gamepad | What it does |
|---|---|---|
| F1 | Right stick left or right | Says everything held (a command list, a table, a result) |
| F2 / F3 | Right stick up / down | Previous / next piece of what is held |
| F10 | Right stick click | Changes the command notation (Normal, Arcade, Arcade simplified, FGC, FGC simplified). The choice is saved |
| F4 | Right stick click, when nothing is held | Reads the screen's button legend ("9 or A Confirm, 0 or B Back") |

In a fight:

Nothing speaks by itself: the fight can already be heard. The right stick asks for the figure you need:

| Right stick | Says |
|---|---|
| Left | Both sides' life: "life 71%, 80%" (your side first) |
| Up | Rage: "rage 41%, max" |
| Down | Rounds won: "ROUNDS 1, 0". In Survival, Time Trial and Ironman, your wins in a row |
| Right | The round's clock |
| Click | All of it |

Keyboard: F2 life, F3 rage, F10 rounds, F1 all.

In Survival, Time Trial and Ironman only your own side is given.

Always:

| Key | Gamepad | What it does |
|---|---|---|
| F6 | L3 + R3 (both sticks pressed together) | Turns the mod off and back on, confirmed with the game's words for on and off. Not saved: it always starts on |
| F8 | | Names the screen reader the mod uses |

## What F1, F2, F3 and the right stick read

Many screens show more than what is under the cursor: a command list, a result's scores, a table of records, a lesson. The mod does not read all of that on arrival: it keeps it and hands it over with these keys: F3 moves to the next piece, F2 back to the previous one, and F1 says it all at once. At the end, F3 says nothing: that is how you know there is no more. On a pad, the right stick does the same: down is F3, up is F2, left or right is F1.

What a piece is depends on the screen:

- **Command list**: each move with its input, in the notation chosen with F10 or the stick click; changing it repeats the move in the new one. On entering, the fighter and the category are said.
- **Tutorial**: each sentence of the explanation and of the task, with the inputs put into words; the click changes their notation too.
- **Result**, after a fight: the winner's line is said on its own; the scores wait in the keys, on purpose, so that the line is not buried under figures.
- **Versus result**: wins, losses, draws, rate and points of each side.
- **Player data**: the tables of records and rankings, one row per piece; on arrival the title and the first row are said.
- **Button legend**: with nothing kept, the stick click (or F4) reads the screen's own legend of buttons.

## The five ways a command is said

A command in the game is a row of pictures: arrows, buttons, a plus. The mod turns that
row into words, and because players arrive from different places (the arcade, the forums,
or neither) it offers five ways of hearing the same thing. F10, or a click of the right
stick, moves between them, and the one you pick is kept for next time.

One command, a quarter circle forward and heavy slash, in all five:

| Notation | How it sounds |
|---|---|
| Normal | down, diagonal down forward, forward plus Heavy Slash |
| Arcade | quarter circle forward, Heavy Slash |
| Arcade simplified | QCF, C |
| FGC | 2 3 6, Heavy Slash |
| FGC simplified | 2 3 6, C |

- **Normal** names every arrow and takes nothing for granted. The longest to hear, and the
  one to start with: a diagonal is called a diagonal, so one input is never mistaken for
  two.
- **Arcade** names the shape your hand draws instead of the arrows it passes through:
  quarter circle, half circle, dragon punch and their reverses. It is how players say a
  command out loud to each other.
- **FGC** uses the numpad digits the community writes in: 2 is down, 6 is forward, 3 the
  diagonal between them. Forward is wherever your fighter faces, so the digits stay the
  same after you change sides.
- **Simplified** adds nothing of its own, it shortens the two above: the shape becomes
  what a player writes down (QCF, HCB, DP) and the buttons become the cabinet's letters,
  A, B and C the light, medium and heavy slash, D the kick. The quickest to hear, once the
  shorthand is yours.

Two buttons drawn touching are pressed together, and are joined by a plus in every
notation. A run of arrows that no shape accounts for is read arrow by arrow: longer, but
never wrong.

## Reporting a problem

Quit the game normally and send `SamuraiShodown\Binaries\Win64\ue4ss\UE4SS.log`: it records what the game displayed and what the mod said about it, in the exact words, so there is no need to write down what you heard. Say which screen it was and what you expected to hear.

## Building

The mod is Lua, loaded by UE4SS; nothing is compiled except `prism_bridge.dll`, the small native module that hands speech to PRISM and reads the pad (`native\prism_bridge\build.ps1`, needs MSVC). `python tools\package.py` builds the release zip from the game folder.

## Translations

This README ships in every language the game supports. Only the English and Spanish ones have been checked by a speaker; corrections to the rest are welcome. The mod itself speaks the game's language: almost everything it says is the game's own text, and its few words of its own (directions, key names, "life", "rage") were checked by ear in Spanish only.
