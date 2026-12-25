# Guide for AI assistants (and for scripts)

How to use this repository to help somebody mod or study Silent Hill 4: The Room on the PC. People: give your assistant the whole downloaded repository and point it here first.

**Only for this exe:** `SILENT HILL 4.exe` of the GOG version 1.0 GOG v7, 2,793,472 bytes, md5 `15a85581eca3d0664089c440b0acada1`, 32 bit, always loaded at `0x400000`. Ask the person which version they have before you give an address.

## Where to look

| You need | Look in |
|---|---|
| A function: what it does, who calls it, what it calls, which data it uses | `functions.csv`, one line each |
| A variable, a table or a constant | `data.csv`, one line each; `used_by` leads back to the functions |
| A number that can be changed, with its limits | `values.csv` |
| How a hook is placed, which offsets inside Henry's or an enemy's data are used, how the game's own functions are called | `cheat-table/Silent Hill 4.CT`: its Lua and assembler run in the game (see below) |
| The number of an item, or the names of enemies | `cheat-table/languages/en.txt`: `item.09` is item 0x09 (hexadecimal) |
| A file of the game (models, maps, animations, sound, messages, saves) | `formats/*.md` |
| A known fault of the original game | `bugs.csv` |

Do not print these whole, they have up to 4 MB: `index.html` (the web page; it holds the same data again), `sh4_map.json`, `functions.csv`, `sh4_symbols.CT`, `sh4_x32dbg.dd32`. Search them, and cut long lines: some functions have hundreds of callers.

    import csv
    F = {r['name']: r for r in csv.DictReader(open('functions.csv', encoding='utf-8'))}
    f = F['PlayerDamage']; print(f['address'], f['size'], f['description'], '| called by', f['called_by'][:300])
    print([n for n, r in F.items() if 'damage' in (n + r['description']).lower()][:40])

To find what holds an address: the row with `address <= x < address + size`.

## The columns

- `functions.csv`: `address` in memory (hexadecimal, as in Cheat Engine), `file_offset`, `size` in bytes, `name`, `system` (part of the game), `name_is` (`shown` by the code, or `probable`), `description`, `called_by`, `calls`, `address_taken_by` (handed on as a callback), `listed_in` (tables that hold its address), `uses_data`, `previous`, `next`, `same_code_as` (one address, several names: a hook hits all of them), `note`. Lists are names with spaces between.
- `data.csv`: the same first columns, `type`, `effect_of_a_change`, `used_by`, `at_start` (`read only`, `value from the file`, or `zero, filled by the game`).
- `sh4_map.json`: `f` functions, `d` data, `x` names of library functions, `b` bugs, `p` format pages. Short keys: `a` address, `o` file offset, `s` size, `n` name, `m` system, `g` how sure the name is, `d` description, `cb` called by, `c` calls, `tk` address taken by, `tb` listed in, `u` uses data, `ub` used by, `p` / `q` previous / next, `also` same code as, `nt` note, `t` type, `e` effect of a change, `st` at the start. Here the lists are addresses.

## The cheat table as an example

`Silent Hill 4.CT` is text. Useful places to search for in it:

- `M.A = {`: addresses of the game's state, Henry's position, the list of enemies.
- `original = {`: the original bytes of a place that is changed, beside its address (`site`) and what goes there.
- `0x4F0CD3`: how it gets a turn in the game's own thread once a frame. Call the game's functions from there, never from a thread of your own.
- `call 004` and `call 005`: calls of the game's functions, with the arguments pushed before.

## What is not in here

- No source code and no function bodies.
- No list of arguments, types or calling conventions, and no tables of the fields inside the game's structures. Work them out from the disassembly of the person's own exe (load `sh4_ghidra.txt`, then the names are there), or from the cheat table. Say that you worked it out, and check it in the running game.
- Most descriptions come from reading the code, not from trying it. README says what was tried.

## Before you give somebody a patch

1. Check the original bytes at the place first, and change nothing when they differ.
2. Overwrite whole instructions only, at least 5 bytes for a jump.
3. Prefer changing data to changing code, and stay inside the limits in the description.
4. Tell the person to keep a copy of their saves, and to turn the change off again if the game misbehaves.
