# Animations: banks and clips (`data\henry01.bin`, `eil_anm.bin`, `enemy_*.bin` and others)

**What it is:** a clip moves the bones of one skeleton. Clips lie as entries in the game's generic container files, often next to the model and the textures of the same character.
Example: the original `henry01.bin` has 173 entries: 0 to 169 are Henry's clips, 170 his model, 171 and 172 other data. `eil_anm.bin` holds 67 clips of Eileen and nothing else.
All numbers are little endian.

## Container

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | number of entries |
| 0x04 | u32 per entry | offset of the entry from the start of the file |

An entry is a clip when its first word is `0xFF010001`. In the game's files every clip starts at a multiple of 128.
The game names a clip by a number `0xFnnnFkkk`: `nnn` = entry, `kkk` = row of the file table at `0x69F698` (12 bytes per row: name pointer, size, a third number).
`henry01.bin` is row `0x20A`, so `0xF001F20A` is its entry 1. `FileLookupResident` (`0x5736D0`) turns such a number into the address of the entry in memory.

## Clip (offsets from the start of the clip)

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | `0xFF010001` |
| 0x04 | s16 | length N in frames |
| 0x06 | s16 | not 0 = the clip loops |
| 0x08 | 8 bytes | 0 in all files; not read by the clip functions |
| 0x10 | u32 list | offsets of the blocks, ended by 0. In all files: first the relation block, then the track block |

## Relation block (offsets from the start of the block)

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | `0xFF010003` |
| 0x04 | u16 | number of parent records |
| 0x06 | u16 | number of IK records |
| 0x08 | u32 | offset of the parent records |
| 0x0C | u32 | offset of the IK records |

- Parent record, 2 bytes: u8 bone, s8 new parent. A negative parent (or the bone itself) hangs the bone on the character's root.
- IK record, 4 bytes: u8 target bone, s8 kind, s8 first bone of the chain, s8 last bone of the chain. Kind 1 = the two bones above the last one are turned so that the last bone reaches the target bone. Kinds 0 and 2 have no solver.
- Henry: 26 pulls 5 to 7 (left leg), 27 pulls 2 to 4 (right leg), 28 pulls 18 to 20 (left arm), 29 pulls 13 to 15 (right arm).

## Track block and tracks

The track block has u32 `0xFF010002`, a u32 that is nearly always 0 (not read), then from 0x08 a list of u32 track offsets from the start of the block, ended by 0. A track (offsets from its own start):

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | s16 | kind, 0 to 21 (table below) |
| 0x02 | u16 | 0 |
| 0x04 | s16 | number of keys |
| 0x06 | s8 | bone number (kinds 8, 9, 12: number of the value in the model) |
| 0x07 | u8 | 0 |
| 0x08 | u32 | offset of the key times: one u16 frame number per key, rising |
| 0x0C | u32 | offset of the key values |

Times and values start at multiples of 16 from the start of the clip. A track may end before frame N; its last key then holds.

| Kind (float) | Kind (16 bit) | Moves | Between two keys | Size of a key (float / 16 bit) |
|---|---|---|---|---|
| 1 | 13 | rotation | slerp, the short way | 16 / 8 |
| 2 | 14 | rotation | squad, 1 control rotation per key | 32 / 16 |
| 3 | 15 | rotation | squad, 2 control rotations per key | 48 / 24 |
| 4 | 16 | position | linear | 16 / 8 |
| 5 | 17 | position | Hermite, 2 tangents per key | 48 / 24 |
| 6 | 18 | position | Bezier, 2 control points per key | 48 / 24 |
| 7 | 19 | position | Hermite, 1 tangent per key | 32 / 16 |
| 8 | | one float of the model | linear | 4 |
| 9 | | one float of the model | Hermite, 1 tangent | 8 |
| 10 | 20 | scale | linear | 16 / 8 |
| 11 | 21 | scale | Hermite, 1 tangent | 32 / 16 |
| 12 | | one vector of the model | none, the earlier key holds | 16 |

- A value is four numbers x, y, z, w. With tangents or control values: the value first, then the incoming, then the outgoing one (with only one, that one serves both sides).
- 16 bit numbers are signed: rotation / 32768, position / 16, scale / 4096.
- A rotation is a quaternion (x, y, z, w). Rotation and position are relative to the parent bone and replace the old value; nothing is added on top. A bone without a track keeps what it had.
- Found in the game's files: 1, 2, 4, 7, 8, 10, 12, 13, 14, 16, 19, 20. The code can also read the others.

## Timing

- One frame is 1/30 second. The play time is kept in 1/256 frames: at speed 1.0 it grows by 256 per update at 30 updates per second.
- A clip that does not loop stops at frame N and counts as finished there. A looping clip starts over at N, so frame N should look like frame 0.
- Up to four clips can play on one skeleton at the same time. They are applied in order, so a later clip wins on the bones it has tracks for. The player uses this for walking legs under an aiming upper body.

## How the game uses it

| Address | Name | What it does |
|---|---|---|
| `0x418D10` | sgAnimeSetPlayData | sets the main clip |
| `0x417ED0` | SgAnimeSetLayerData | sets clip 1 to 3 on top of it |
| `0x418E80` | sgAnimeUpdate | applies all clips at the present time; good place for a breakpoint |
| `0x418280` | SgAnimeApplyRelation | reads the relation block, once per clip that is set |
| `0x418570` | SgAnimeApplyTracks | reads the tracks and finds the two keys |
| `0x610E70` | table, 22 rows of 12 bytes | kind, function that applies it, function that finds the target |
| `0x41B0C0` | SgIkSolveTwoBone | the IK of kind 1 |
| `0x467FC0` | EnemyFindMotionData | finds an enemy's clip by type, variant and animation number |

Henry's clips are picked by the table at `0x694C08`: 124 rows of 16 bytes (u32 clip number, float speed, float seconds of crossfade, u32 not read), one row per player state.
States 28 to 37 come from tables of ten such rows per weapon (the first at `0x6953C8`). Some crossfades are fixed in the code instead (`0x52E470`), for example 0.66 s back to standing.

**Safe to do:** replace a clip by one with the same bones and track targets; change keys or kind (the code reads kinds 1 to 21; kind 0 does nothing, a higher one reads outside the table and probably crashes); change speed and crossfade in the tables. The length can change too, but see below. Append new clips behind the last entry: the game finds entries only by the offset table.
**Careful:**
- Moving an entry means correcting its offset in the container; offsets inside a clip are relative and stay.
- The game reads only as many bytes as the file table says. For a longer file raise the size too (`henry01.bin`: `0x6A0F14`).
- A clip that has more or fewer tracks than the original can break the mix of two clips (a legs clip with arm tracks takes over the arms).
- Entry numbers are not checked. A track needs at least one key, and a looping clip a length above 0.
- Keep the loop mark (0x06) of the original: many player states end only when their clip has reached its last frame, and a looping clip never gets there, so the player would stay in that state.
- Hits, sounds and state changes of the player come at fixed frames or seconds in the code. A clip of another length moves out of step with them; one that is too short can miss them.
- Tracks of kinds 8, 9 and 12: the number of the value is not checked against the model. A number that the model does not have writes over other memory. (A bone number that is too high is skipped.)
- Walking over the ground is done by code; Henry's walk clips stay in place.

Checked: every rule above against the exe; the layout by reading all 1,156 clips (38,841 tracks) in 78 files of `data\`, among them the original `henry01.bin`, `eil_anm.bin`, `jin.bin` and `enemy_scratch.bin`. Replaced and added clips in `henry01.bin` were seen working in the game.
Unknown: the word at 0x04 of the track block (0x10000 in two clips).
