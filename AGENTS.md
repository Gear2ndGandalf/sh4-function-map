# Guide for AI assistants (and for scripts)

How to use this repository to help somebody mod or study Silent Hill 4: The Room on the PC. People: give your assistant the whole downloaded repository and point it here first.

**Only for this exe:** `SILENT HILL 4.exe` of the GOG version 1.0 GOG v7, 2,793,472 bytes, md5 `15a85581eca3d0664089c440b0acada1`, 32 bit, always loaded at `0x400000`. Ask the person which version they have before you give an address.

## Where to look

| You need | Look in |
|---|---|
| **The usual first questions:** Henry's health, place and pockets, the enemies in the room, the current room, how to hurt, heal, teleport, give an item, play a sound, run code once a frame | `START.md`, one page: read it first |
| A function: what it does, who calls it, what it calls, which data it uses | `functions.csv`, one line each |
| How a function is called: arguments, result, calling convention | `functions.csv`: `returns`, `arguments`, `call` (read the warning on `registers` below) |
| What lies at an offset inside Henry's, an enemy's or any other block of the game | `structures.csv`, one line per field; `data.csv` says in `type` which structure stands at an address (`gPlayer` is `Player[2]`) |
| A variable, a table or a constant | `data.csv`, one line each; `used_by` leads back to the functions |
| A number that can be changed, what it is now, its limits | `values.csv` |
| A cheat as bytes to write (no damage, endless ammunition, walk through walls, no fog, choose the ending ...) | `patches.csv` |
| How a hook is placed and how the game's own functions are called from a mod, in code that runs | `cheat-table/Silent Hill 4.CT`: its Lua and assembler run in the game (see below) |
| An item, weapon or memo: number, damage, where it lies | `items.csv`, one line each |
| An enemy or ghost: number, hit points, speed, damage, where it stands | `enemies.csv`, one line for each type and look |
| The number of a room | `rooms.csv`: `world` and `room` together. `stage` in the functions and data is the same number as `world` |
| A door: what it joins, what it asks for | `doors.csv`: `world` and `door` together; ways without a door have an empty `door` |
| A story flag: what it means, who sets it and asks for it | `flags.csv`, one line for each flag in use |
| A sound: when it plays, its clip, its length | `sounds.csv`, one line for each number |
| An animation: whose, which move, who starts it | `animations.csv`: `bank` and `clip` together |
| A file of the game (models, maps, animations, sound, messages, saves) | `formats/*.md` |
| Keys, mouse, gamepad, `input.ini`, reading or pressing a button | `formats/controls.md` |
| A known fault of the original game | `bugs.csv` |

Do not print these whole, they have up to 4 MB: `index.html` (the web page; it holds the same data again), `sh4_map.json`, `functions.csv`, `sh4_symbols.CT`, `sh4_x32dbg.dd32`. Search them, and cut long lines: some functions have hundreds of callers.

    import csv
    F = {r['name']: r for r in csv.DictReader(open('functions.csv', encoding='utf-8'))}
    f = F['PlayerDamage']; print(f['address'], f['size'], f['description'], '| called by', f['called_by'][:300])
    print([n for n, r in F.items() if 'damage' in (n + r['description']).lower()][:40])

    T = list(csv.DictReader(open('structures.csv', encoding='utf-8')))
    for t in T:
        if t['structure'] == 'Player': print(t['offset'], t['type'], t['name'], '|', t['meaning'])

To find what holds an address: the row with `address <= x < address + size`.

## The columns

- `structures.csv`: `structure`, `structure_size` in bytes, `system`, `offset` (hexadecimal, from the start of the structure), `type`, `name`, `size` in bytes, `meaning`. A line without a name is a part nobody has worked out: do not build on it. In a union the fields share their offsets. A type that ends in `*` is a pointer of 4 bytes; look up the structure it names.
- `functions.csv`: `address` in memory (hexadecimal, as in Cheat Engine), `file_offset`, `size` in bytes, `name`, `system` (part of the game), `name_is` (`shown` by the code, or `probable`), `description`, `returns`, `arguments` (types and names in order; `none`; `...` for any number), `call`, `called_by`, `calls`, `address_taken_by` (handed on as a callback), `listed_in` (tables that hold its address), `uses_data`, `previous`, `next`, `same_code_as` (one address, several names: a hook hits all of them), `note`. Lists are names with spaces between.
- `call`: `cdecl` (arguments on the stack, last one first, the caller removes them; result in eax, a `float` or `double` in st(0)), `stdcall` (the function removes them), `thiscall (Name@ecx)` (the object in ecx, the rest on the stack, the function removes them), `fastcall`, or **`registers`**: the original compiler gave this internal function a convention of its own. Each argument marked `@eax`, `@esi` and so on goes in that register, the others on the stack, last one first, and the caller removes those. A C function pointer cannot call it: write a small assembler piece, or call a `cdecl` function that uses it (`called_by`). A hook on it finds its arguments in the same places.
- `data.csv`: the same first columns, `type`, `effect_of_a_change`, `used_by`, `at_start` (`read only`, `value from the file`, or `zero, filled by the game`).
- `values.csv`: `address`, `file_offset`, `type`, `name`, `system`, `value_in_the_exe`, `effect_of_a_change`. `value_in_the_exe` is what the exe file holds: numbers divided by commas, rows of a table by ` | `. A structure stands as its numbers in the order of `structures.csv`; flags that share one word are one number with `0x`; empty filler is left out. "(170 numbers)" means that the table is too long to write out: read it at `file_offset`. "unknown" stands before bytes whose meaning we do not know, "... (252 more bytes)" where only the beginning has a known shape. While the game runs, a value that is not read only can differ.
- `patches.csv`: `cheat`, `choice`, `address`, `file_offset`, `function`, `bytes_before`, `bytes_after`, `when` (`while on`, or `once, in memory`: a value written once, with no place in the exe), `effect`, `tried_in_a_changed_exe` (what the cheat did when it was written into the exe file; read it before you make a changed exe). A cheat needs all of its lines, with a `choice` all lines of that choice. Compare `bytes_before` first.
- `items.csv`: `number` (hexadecimal) and `decimal`, `name`, `kind`, `pieces` in one pickup, `damage`, `damage_kind`, `attack_ids` (rows of the attack table), `wears_out`, `found_in`, `story_flag` (memos: the flag that is set when Henry has it), `notes`.
- `enemies.csv`: `type`, `look` (some types have several, with numbers of their own), `name`, `name_from` (`game`, `players`, `ours`), `ghost`, `hit_points`, `speed`, `fast_speed`, `damage`, `weak_to`, `placed_in`, `stat_row` (address of the row for easy; normal is 0x28 bytes on, hard 0x50; in the exe file: address - 0x401A00; the fields are `EnemyStat` in `structures.csv`), `update_function`, `notes`. An empty number means that the code of this enemy does not read it: an empty `damage` means that it strikes by an attack id. `weak_to` only knows the table of rates; an enemy's own code may change damage too.
- `rooms.csv`: `world`, `world_name`, `room`, `name`.
- `doors.csv`: `world`, `door` (its number in that world), `room_a` / `room_b` with names, `opens` (a sentence), `lock` (its kind), `needs_item`, `story_flags`, `check_function` (a function that has a say in it), `lock_row` (address of its row in the lock tables: door, kind, six numbers), `place_a` / `place_b` (x, y, z in each room), `notes`, `basis`. `lock` = `event`: a way that is no door.
- `flags.csv`: `flag` (hexadecimal) and `decimal`, `address` and `bit`, `name`, `meaning` (when it is on), `set_by`, `cleared_by`, `tested_by` (functions), `in_tables` (tables and room scripts that name it), `rooms`, `safe_to_change`, `basis`. The event keys are 12-bit numbers of the events; `0x8C4 needs it off` means that this event only starts while the flag is off. `EventKeyCondCheck` and `EventKeyApplyEffect` do that for nearly all flags, when an event ends. `(no event has this key)`: the rule stands in the table, but no event uses it.
- `sounds.csv`: `sound` and `decimal`, `name`, `kind`, `when`, `played_by`, `clips` (numbers in the file named there, counted from 0), `seconds`, `volume` (0 to 127), `rate_hz`, `group`, `basis`.
- `animations.csv`: `bank` (the file in `data`), `who`, `clip`, `name`, `when`, `used_by`, `frames` (30 in a second), `seconds`, `loops`, `moves` (how far the clip itself carries the body), `basis`.
- `basis`: `code` = read in the code or a table, `likely` = a conclusion, `unknown` = in use or in the files, purpose not known. Do not state a `likely` or `unknown` line as a fact.
- Numbers `a / b / c` are easy / normal / hard, or one for all three. The damage of a weapon is instead normal / charged blow, of Eileen's weapons first / second attack / on an enemy that is down. `found_in` and `placed_in` read `World: rooms; World, second visit: rooms`; the second visit names only rooms that the first does not. They come from the game's room lists and scripts; `(by an event)` and `(we found no place)` are gaps in our knowledge, not proof that the thing is nowhere.
- `sh4_map.json`: `i` items, `n` enemies, `r` rooms (last sentence), `o` doors, `l` story flags, `u` sounds, `v` animations (these four: `a` anchor, `n` name, `m` group, `d` meaning, `kv` facts, `ln` links, `w` rooms as [world, room]), `f` functions, `d` data, `s` structures, `x` names of library functions, `b` bugs, `p` format pages. Short keys: `a` address, `o` file offset, `s` size, `n` name, `m` system, `g` how sure the name is, `d` description, `cb` called by, `c` calls, `tk` address taken by, `tb` listed in, `u` uses data, `ub` used by, `p` / `q` previous / next, `also` same code as, `nt` note, `t` type, `e` effect of a change, `st` at the start, `r` returns, `ar` arguments, `cv` call, `oa` other arguments under the other names, `y` the structure of a data entry. In `s`: `f` the fields as `[offset, type, name, size, meaning]`, `ub` functions that take it, `dt` data of this kind, `po` structures it is part of or that point to it. Here the lists are addresses. In `i`, `n` and `r`: `no` number, `m` kind or name of the world, `wd` world; `pc` pieces, `dm` damage, `dk` kind of damage, `ai` attack ids, `wo` wears out, `fl` story flag; `ty` / `lk` type / look, `by` name from, `hp` hit points, `sp` / `fs` speed / fast speed, `wk` weak to, `sr` address of the row for easy, `uf` update function; `w` places as `[world, visit, rooms]`, `hw` the same for what a Gum Head carries, `nf` why there is no place.

## The cheat table as an example

`Silent Hill 4.CT` is text. Useful places to search for in it:

- Simple cheats that only change bytes: do not dig in the table, they stand in `patches.csv`. The rest stands in one line of 500,000 letters that begins with `local T, LIST, BY`: take only the letters around a word, for example `grep -o '.\{40\}move_speed.\{120\}'`.
- `M.A = {`: addresses of the game's state, Henry's position, the list of enemies.
- `original = {`: the original bytes of a place that is changed, beside its address (`site`) and what goes there.
- `0x4F0CD3`: how it gets a turn in the game's own thread once a frame. Call the game's functions from there, never from a thread of your own.
- `call 004` and `call 005`: calls of the game's functions, with the arguments pushed before.

## What is not in here

- No source code and no function bodies. The only bytes of the game's code are the short ones in `patches.csv`.
- Types, offsets and arguments come from a compiler's record and were compared with the exe, but the names and meanings are ours, worked out by reading. Lines without a name in `structures.csv` are not known.
- Most descriptions come from reading the code, not from trying it. README says what was tried.

## Before you give somebody a patch

1. Check the original bytes at the place first, and change nothing when they differ.
2. Overwrite whole instructions only, at least 5 bytes for a jump.
3. Prefer changing data to changing code, and stay inside the limits in the description.
4. Tell the person to keep a copy of their saves, and to turn the change off again if the game misbehaves.
