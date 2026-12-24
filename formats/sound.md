# Sound: effects, layered music, streams

| File | What it holds |
|---|---|
| `sound\sound.pac` | 355 sound effects and short voices, kept in memory |
| `sound\seq0.pac` to `seq6.pac` (no `seq3`) | the layered music of the worlds, kept in memory |
| `demo\bgm.sh4`, `demo\se.sh4` | music and long sounds, read from disk while they play |
| `demo\rl.sh4`, `sb.sh4` ... | sounds of one world and its cutscenes |
| `demo\*.sdb` | sound zones: which sound plays where |

All numbers are little endian.

## 1. `sound.pac` and `seq*.pac`

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | 4 letters | `SDPA` |
| 0x04 | u32 | number of sounds |
| 0x08 | 12 bytes per sound | u32 offset of the WAV in the file, u32 size of the WAV, u32 start of the loop, counted from the start of the WAV |
| behind it | | the WAVs, one directly behind the other |

- Each WAV has a header of 0x2C bytes and plain 16-bit samples. A loop start of 0x2C means that the whole sound repeats. The value is only used when the sound is played as a loop.
- `sound.pac`: 355 sounds, first WAV at 0x10AC, mono, 22,050 Hz. 17 of them have another loop start than 0x2C.
- `seq*.pac`: 3 to 6 sounds, stereo, 11,025 Hz. Each is one layer of the same music. All start together and the game changes their volumes.

**Sound id to WAV.** The game asks for a sound by id (for example `0x9C56`, Henry's death yell). The catalogue at `0x6019D0` has 369 records of 0x6C bytes:

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | id |
| 0x04 | u32 | volume, 0 to 127 |
| 0x08 | u32 | number of layers, 1 to 6 |
| 0x0C | 6 x u32 | sound of each layer, counted inside its group |
| 0x24 | 6 x u32 | delay of each layer, in ticks |
| 0x3C | 6 x u32 | side of each layer, 0 to 127, 64 = middle |
| 0x54 | 6 x u32 | playback rate of each layer in Hz (this sets the pitch) |

The records form 29 groups. The table at `0x601958` (29 x u32) says how many records each group has, the table at `0x6018E0` (29 x u32) how many sounds. Number of the WAV = number in the record + the sounds of all groups before. Examples: `0x9C56` is WAV 0, `0x9C59` is 55, `0xA813` is 331, `0xC353` is 278.

**Layered music by stage** (`MusicLoadForStage`, 0x4114D0):

| Stage | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|
| File | seq6 | seq4 | seq0 | seq5 | seq1 | seq2 | seq1 |
| Id | 0xA7FE | 0xA7FC | 0xA7F8 | 0xA7FD | 0xA7F9 | 0xA7FA | 0xA7FB |
| Layers | 6 | 3 | 6 | 4 | 4 | 5 | 4 |

## 2. The streams: `demo\*.sh4`

A pack file:

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | 4 bytes | `SH4` and a zero |
| 0x04 | u32 | number of entries |
| 0x08 | 8 bytes per entry | u32 offset, u32 size. Entries start at multiples of 0x800 |
| last 16 bytes per entry of the file | text | the names of the entries, for example `10000.xmd` |

`.xmd` entries are sound, `.sdm` entries are the motion of a cutscene (see `files.md`).

**The game does not read this table.** It has a copy of all twelve tables in the exe. The list at `0x69C500` has 12 rows of 0x44 bytes: the file name (0x40 bytes) and the address of its table. The table of `bgm.sh4` is at `0x69A158`, that of `se.sh4` at `0x69A980`.

| File | Entries | File | Entries | File | Entries |
|---|---|---|---|---|---|
| bgm | 261 | fr | 109 | ls | 23 |
| se | 253 | gt | 45 | mz | 56 |
| bd | 51 | hs | 34 | rl | 182 |
| cm | 47 | ie | 25 | sb | 55 |

In the world packs 263 entries have the size 0 because the same sound lies in `bgm.sh4` or `se.sh4`. The table at `0x60B580` says where: 263 rows of 0x48 bytes with file name (0x20 bytes), u32 entry, file name (0x20 bytes), u32 entry.

**A sound entry** (`.xmd`):

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u8 | channels, 1 or 2 |
| 0x01 | u16 | rate in Hz (48,000; one sound has 44,100) |
| 0x03 | u32 | size of the data behind the header |
| 0x07 | u8 | 1 = loop |
| 0x08 | u32 | start of the loop, counted from the data |
| 0x0C | | the data |

The data are blocks of 13 bytes, 4-bit ADPCM. In stereo a block for the left channel and one for the right follow in turn. A block gives 16 samples:

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | i16 | sample 1, as it is |
| 0x02 | i16 | sample 2, as it is |
| 0x04 | u16 | scale |
| 0x06 | 7 bytes | 14 codes of 4 bits with sign (-8 to 7), the low half of a byte first |

Each further sample = (code x scale x 16384 + 29336 x last sample - 13136 x the sample before it) / 16384, rounded down. The game does not limit the result to 16 bits, so an encoder must keep it in range.

**Which entry plays:** in the numbers used for streams, 10000 to 19999 stand for `bgm.sh4` and 20000 to 29999 for `se.sh4` (the rest of the number is the entry), numbers below 10000 for the pack of the stage. The names inside the packs are the numbers of the makers; for `bgm.sh4` they differ from the entry number from entry 47 on.

## 3. Sound zones: `demo\*.sdb`

One file per world. `sb`, `fr`, `mz` and `bd` have a second one with `_lh` for the second visit. The file is a list of records of 0x60 bytes, at most 100 with the end record (the game reads no more than 9,600 bytes, and without an end record in them it runs on through memory):

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | 6 x f32 | the box: x low, z high, x high, z low, y high, y low |
| 0x18 | u32 | room |
| 0x1C | i16 | type: 0 volumes of the music layers and streams, 1 level, 2 starts a sound, 3 stops sounds |
| 0x1E | u16 | 0x8000 = end of the list |

Types 1 to 3 go on like this (type 0 has eight 64-bit words with packed bits here):

| Offset | Type | Meaning |
|---|---|---|
| 0x20 | i32 | stream 0 or 1, or a special number for "any" and "effect"; -1 = nothing (type 3: the layered music) |
| 0x24 | u32 | sound id; type 1: the level |
| 0x28 | u32 | chance in per cent, 0 = always |
| 0x2C | u32 | flags |
| 0x30 | u32 | number of the fade time, 0 to 8 (table at `0x69DAE4`, not checked) |
| 0x34 | u32 | mode; from 2 on the sound comes from the place of the zone |
| 0x38 | f32 | volume |
| 0x3C | u32 | what happens to the sound when the room is left |
| 0x40 | i32 | level that is needed, -1 = any |
| 0x44 | 28 bytes | unknown |

The first record is the setting for all places without a zone of type 0. The copies in `data\*_sdb.bin` are not read.

## Functions for breakpoints

| Address | Name | What it does |
|---|---|---|
| 0x408AC0 | SndPack Load | reads `sound.pac` |
| 0x4092F0 | SndPack LoadMusic | reads a `seq*.pac` |
| 0x40CC50 | SndMgr::SoundLookupId | sound id to catalogue record |
| 0x412360 | SndMgr::SoundPlayRequest | starts a sound effect |
| 0x412000 | SndMgr::SoundPlayMusicStream | starts the layered music |
| 0x40B340 | SndVoice Open | opens a stream (file and entry) |
| 0x40A7C0 / 0x40A880 | ParseHeader / DecodeBlock | header and ADPCM block of a stream |
| 0x568FC0 | SndPackFind | offset and size of an entry of a pack |
| 0x40C850 | SndMgr::SoundBankIdLookupA | the table of the 263 moved entries |
| 0x56E1B0 | SndStageBankLoadStep | reads the `.sdb` of the stage |
| 0x56B760 | SndZoneScan | tests the zones |

## Safe to do

- `sound.pac`: replace a WAV with one of the same format and with a header of exactly 0x2C bytes (the game does not search for the `data` part), then correct its offset and size, the offsets of all that follow, and the loop start. The loop start must be even, at least 0x2C and smaller than the size: with a loop start equal to the size the game hangs as soon as the sound is played as a loop. The rate in the WAV header is not read for these sounds, the catalogue sets it.
- `*.sh4`: replace a sound with one that is not longer than the old one and leave the offsets as they are. The size at 0x03 of the entry's header counts, so a shorter sound ends where it should. If the loop byte at 0x07 is 1, the loop start at 0x08 must lie inside the new data and at the start of a block (13 bytes, 26 in stereo), else the game reads on at a wrong place.

## Careful

- `sound.pac` must have exactly 355 sounds, or the game does not load it. A `seq*.pac` has room for at most 6 sounds and the number is not checked: with more the game overwrites its own memory. The number of layers per music id is fixed in the code (the table above), so keep the number of the original file.
- Several ids can use the same sound.
- A longer stream needs new offsets and sizes in the tables in the exe. Changing the table in the file has no effect.
- A cutscene sound runs beside the motion. Another length moves voice and picture apart.

**Checked:** all tables against the exe; the headers of all 355 + 28 WAVs; all sound entries of the twelve packs (sizes always fit whole blocks); one stream decoded with the formula above (smooth across the blocks); six `.sdb` files; the ids `0xC353`, `0x9C56`, `0x9C57`, `0x9C59`, `0x9C5A`, `0xA813`, `0xA814`, `0x9C40`; replaced sounds in `sound.pac` were heard in the game. Hunter Stanton's Silent Hill 4 sound tools (GitHub) can also change `sound.pac`.
