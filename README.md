# Silent Hill 4: The Room, function map (GOG PC version)

**[▶ Open the site: https://gear2ndgandalf.github.io/sh4-function-map/](https://gear2ndgandalf.github.io/sh4-function-map/)** Search functions, data, items, enemies, rooms, doors, sounds and more in the browser, with nothing to install.

**[▶ Video of the cheat table: "Silent Hill 4 Playable NPCs 1 to 1"](https://www.youtube.com/watch?v=MjMU_BhgIsk)** The table itself is in [`cheat-table/`](cheat-table/).

Names, addresses and plain descriptions of the functions and data of `SILENT HILL 4.exe`, for people who study or mod the game.
No source code and no game files are in here, and no game code except the few bytes that the cheat table swaps; you need your own copy of the game.

**Which version:** 1.0 GOG v7 (11 December 2025; still the newest one at GOG in December 2026). Its `SILENT HILL 4.exe` has 2,793,472 bytes, md5 `15a85581eca3d0664089c440b0acada1`. With another version (disc, a no-CD exe) the addresses are wrong; older GOG versions were not compared. The page can check your exe.

**Tested (December 2026, an unmodded copy of this version):** in the running game all functions and constants stood byte for byte at the listed addresses. Every name
arrived in Cheat Engine 7.7, x32dbg (build of 19 August 2025) and Ghidra 12.0.4, and every Cheat Engine record showed what the game had in memory. A few values (stage,
room, time, health, position) were followed through Room 302 and the subway world and behaved as described. The other descriptions come from reading the code.

## Files

| File | For |
|---|---|
| [`START.md`](START.md) | **Begin here if you want to mod:** where Henry's health, place, pockets, the enemies in the room and the story flags lie, and which function to call to hurt, heal, teleport, give an item or play a sound |
| `index.html` | Look things up: scroll everything by part of the game, by name or by address, or search by name, by word or by any address; who calls a function, what it calls, which data it uses, which arguments it takes, the fields inside the game's structures, and the items, enemies and rooms with their numbers. Works offline. Online: <https://gear2ndgandalf.github.io/sh4-function-map/> |
| [`cheat-table/`](cheat-table/) | **For playing:** a table for Cheat Engine with cheats, cameras, a randomizer, new enemies, all story flags and sounds by name, and "Play as..." (nearly every enemy and ghost, Eileen, Cynthia). Its page there says how to start. [Video](https://www.youtube.com/watch?v=MjMU_BhgIsk). **For modders:** its Lua and assembler show working hooks, offsets inside the data of Henry and the enemies, and calls of the game's functions |
| `sh4_symbols.CT` | Cheat Engine: names in the disassembler (Memory View), and values that can be changed, as records (single numbers and short tables; the rest is in `values.csv`) |
| `sh4_x32dbg.dd32` | x32dbg: open the exe in it and, while it is paused, choose File menu, Database, Import database. Labels and comments. (Attached to a running game, x32dbg did not take the import when we tried.) |
| `sh4_x32dbg_script.txt` | x32dbg: the same labels as a script, if the import does not work: Script tab, right click, Load Script, Open; then right click, Run |
| `sh4_ghidra.txt` | Ghidra: Script Manager > ImportSymbolsScript.py (tried with Ghidra 12.0.4: all names arrive) |
| `formats/` | how the game's files are built: models, animations, textures, maps, messages, sounds, saves, and an overview of the folders; `controls.md`: keys, mouse, gamepad, `input.ini` and `drc.dll` |
| `structures.csv` | what lies where inside Henry, the enemies, the camera, the save and 900 other blocks of the game: offset, type, name, meaning; what nobody knows yet is marked |
| `values.csv` | the values that can be changed: what the exe holds now, the effect of a change and the limits |
| `patches.csv` | 28 cheats as plain changes of the code: address, place in the exe, bytes before and after |
| `items.csv` | the 172 items, weapons and memos: number, damage, how many in one pickup, what wears out, and the rooms where they are |
| `enemies.csv` | the 35 enemies, ghosts and enemy objects: number, hit points, speed, damage, what they are weak to, the rooms where they stand, and where their numbers lie in memory |
| `rooms.csv` | the 213 rooms: number of the world (the functions call it `stage`), number of the room, name |
| `doors.csv` | the 361 doors: which two rooms they join, what each one asks for (key, story flag, one side first) or that it never opens, and where it stands; then 73 other ways between rooms (holes, stairs, drops, events) |
| `flags.csv` | the 678 story flags in use: what is true when one is on, its address and bit, who sets it, who asks for it |
| `sounds.csv` | the 496 sounds, music tracks and streams with a number: when each one plays, which function plays it, which clip of the sound files it is, length and volume |
| `animations.csv` | the 1,156 animations in 78 files: whose they are, which move, when it plays, which function starts it, length, loop, travel |
| `bugs.csv` | bugs of the original game, found by reading the code; hardly any was tried in the game (those say "seen in the game") |
| [`AGENTS.md`](AGENTS.md) | for AI assistants and scripts: where to look, what the columns mean, what is missing. Working with an AI? Give it this repository and point it there first |
| `functions.csv`, `data.csv`, `sh4_map.json` | everything, for your own tools. GitHub cannot show files of this size: use "Download raw file", or read the same on the [page](https://gear2ndgandalf.github.io/sh4-function-map/) |

## Items, enemies and rooms: how to read the numbers

- Three numbers with `/` between are easy / normal / hard; one number is the same at all three. The exception is the damage of a weapon: normal / charged blow, and for Eileen's weapons first / second attack / on an enemy that is down.
- Damage and hit points are the numbers in the game's tables. In a fight the game then changes the damage by chance and by what the enemy is weak to.
- Rooms are numbers inside a world, `rooms.csv` has their names. "Second visit" and "second half" stand only for what is not there earlier. Some things are there at one difficulty only.
- The places come from the game's room lists and scripts, not from playing. `(by an event)`: an event of the story gives it, and we did not follow in which room. `(we found no place)`: it may still be somewhere.
- The things that only the "all weapons" mode puts in Room 302, and refills, are left out.
- Names of items and memos are the game's. Names of enemies are the game's, the players' or ours (column `name_from`); names of rooms are ours.

## Values and patches: how to read them

- **Values:** `value_in_the_exe` is what the exe file holds: numbers divided by commas, rows of a table by ` | `. A structure stands as its numbers in the order of `structures.csv`; flags that share one word are one number with `0x`; empty filler is left out. "(170 numbers)" means that the table is too long to write out: read it at `file_offset`. "unknown" stands before bytes whose meaning we do not know, "... (252 more bytes)" where only the beginning has a known shape. While the game runs, a value that is not read only can differ. The hit points of the enemies are easier to read in `enemies.csv`.
- **Patches:** each line replaces `bytes_before` by the same number of `bytes_after` at `address` (in memory) or `file_offset` (in the exe). A cheat with several lines needs all of them; with a `choice`, all lines of that one choice. `once, in memory` is a value that is written once after switching on; it has no place in the exe. Compare the bytes before you write: if they differ, another mod or another version is there. These are the changes that the cheat table makes in the running game. In December 2026 we also wrote them into the exe file of a copy of the game: first each cheat in an exe of its own (start, load a save, walk), then the effect of each, measured the same way in the unchanged exe. `tried_in_a_changed_exe` says what came out. 26 work, some of them only together with another or up to the point named there; "Freeze camera" is of no use as a lasting change, and "Skip every movie" is not needed. These were short tests in a few rooms, nobody played the game through with a changed exe. Keep a copy of the exe. The cheats that need code of their own (speed, size, "Play as..." and others) are not in the list.

## Doors, story flags, sounds and animations: how to read them

- The column `basis` says how we know: `code` = read in the code or in a table of the game, `likely` = a conclusion, `unknown` = the number exists, but we do not know what it is for. All of it was read in the code and the tables, not told by ear or eye: no animation was watched for these lists. The 489 sounds that the cheat table can play were later started once each in the running game, and each was heard, but nobody has compared their names with what one hears.
- **Doors:** "Always open" means that the door has no lock of its own. A scene in the room can still stop Henry. In the prison tower only two floors turn (2nd and 3rd by the names of the rooms, 3 and 4 inside the game). The place is where the door stands in that room (x, y, z).
- **Story flags** are 2,560 switches in memory from `0x13D80A0` on, one bit each: flag n is bit n & 7 of byte n / 8. The columns `address` and `bit` have it worked out. The save file holds them too. **Save the game in a spare slot before you change one:** a flag that is on too early can skip a scene or leave a door shut for good. `safe_to_change` says what we know about it. The flag of an event mostly comes on when the event ends, often only when Henry leaves the room. "(no event has this key)" means that the game has a rule for the flag, but no event that uses the rule.
- **Sounds:** a number stands for one to six clips of `sound.pac` (counted from 0), or for a stream in `bgm.sh4`, `se.sh4` and others. The cheat table plays 489 of the 496 numbers and switches 571 of the 678 flags: the rest cannot be played by themselves, or have no known use. `seconds` is the length at the speed at which the game plays it.
- **Animations:** `clip` is the number inside the file, counted from 0. One second has 30 frames. `moves` is how far the clip itself carries the body, seen from the model (forward, side, up). Weapon names are mostly Henry's; Eileen's weapons share his clips on the enemies. "No use found" means that we found nothing that plays it.

## Addresses: in the file and in memory

The exe is always loaded at `0x400000` (it has no relocation table), so an address never changes from start to start.

| Part | In memory | In the file | Before the start | After the start |
|---|---|---|---|---|
| Code (`.text`) | `0x401000` to `0x5B6294` | address - `0x400E00` | as in the file | the same; only mods and debuggers change it |
| Constants (`.rdata`) | `0x5B7000` to `0x5D4302` | address - `0x401A00` | as in the file | the same, but Windows fills in the import table |
| Data with a value (`.data`) | `0x5D5000` to `0x6A7D76` | address - `0x402600` | start values | the game changes them while it runs |
| Data without a value (rest of `.data`) | `0x6A7D76` to `0x13DE000` | not in the file | zero | filled by the game |

A change in the file is there from the first instruction on. A change in memory lasts until the game ends or writes the value again.

## Changing things safely

- Keep a copy of your saves. Values marked "Values you can change" were judged by reading the code; **they have not been tried in the game.**
- Keep to the limits in the description. A number that picks a row of a table (an attack id, a sound id) must stay inside the table, or the game reads whatever lies behind it.
- Change data before code. A value you write back is undone; a wrong jump crashes the game.
- "Same code as": the game's linker put functions with equal code at one address. A hook there hits all of them.
- A jump hook overwrites at least 5 bytes, and only whole instructions may be replaced: look at the first instructions in the disassembler, move all that are touched, and correct a call or jump among them. Functions
  smaller than 5 bytes are marked; a larger one is not proven safe by that.
- "Shown by what the code does" and "probable" say how sure a name is. The names are ours, not Konami's.

## License

[MIT](LICENSE): use it, change it, share it and build on it, also in your own mods and tools; keep the copyright line with copies. It covers what we made: names, descriptions, tables, the page and the cheat table.
It does not cover the game: Silent Hill 4, its files and its code belong to Konami, also the few bytes of it in `patches.csv`.

Unofficial, made by fans, not connected with Konami.
