# Files: what lies where, and how the game finds it

## The folders

| Folder | What it holds | Page |
|---|---|---|
| `data\` | the `.bin` files (the game knows 669): rooms, models, animations, textures, texts, fonts | below |
| `demo\` | `.sh4`: streamed sound and cutscene motion; `.sdb`: sound zones | `sound.md`, cutscene motion below |
| `sound\` | `sound.pac` (effects), `seq*.pac` (layered music) | `sound.md` |
| `movie\` | `m_00.pac` to `m_13.pac`: the films | below |
| `save\` | `sh4.sav`: all saves and the options | `saves.md` |

The paths are fixed in the exe and start at the current folder (`.\data\`, `.\demo\`, `.\sound\`). For the films the game first looks at the registry value `Movie Install`: when it is not empty the films come from `.\movie\`, else from the folder `movie` on the CD with the name `SH4` (or on the first CD drive when no CD has this name).

## The container: every `data\*.bin`

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | number of entries |
| 0x04 | u32 per entry | offset of the entry from the start of the file, ascending |

- An entry ends where the next one starts, the last one at the end of the file. There are no sizes, names or types.
- Entries start at multiples of 0x80, in the message and font files at multiples of 0x10. Keep this when you build a file.

**What an entry is** can be seen from its first bytes (as they stand in the file):

| First bytes | Meaning | Page |
|---|---|---|
| `03 00 FF FF` | model | `models.md` |
| `00 70 C0 0F` | shadow model | `models.md` |
| `01 00 01 FF` | animation clip | `animations.md` |
| `NN 00 NN 00` | texture bank with NN pictures | `textures.md` |
| `01 00 03 FC` | geometry of a room | `maps.md` |
| `11 FF` | collision of a room | `maps.md` |
| `SLGT` | lights of a room | `maps.md` |

The rest (fog, paths, texts, fonts, small tables) has no mark. The game knows it by file and entry number.

## The file table and resource ids

The exe has a table of 729 files at `0x69F698`, 12 bytes each:

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | address of the file name (without folder) |
| 0x04 | u32 | number of bytes to read |
| 0x08 | u32 | place in a list of sound files; not used for loading |

The code names a file or an entry by a resource id `0xF0EEFkkk`: `kkk` = number of the file in this table, `EE` = number of the entry. Example: `0xF000F20A` is `henry01.bin` (row 0x20A at `0x6A0F10`), `0xF005F20A` its entry 5.

60 rows name files that are not on the disc (8 `.sfd` films and 52 `.adx` sounds of the console version). Some files in `data\` have no row and are never read, for example the English message files ending in `_e` and `snap_title_e3.bin`.

**Loading:** `FileRequestAsync` (0x573470) puts the file into a read queue of 32 places and gives it a block of memory, its size rounded up to 0x800. The data is there when the queue is empty. Up to 128 loaded files are remembered at `0x13D1BF0` (20 bytes each: u32 id, u32 address, u32 size, u32 moved, u32 used). `FileLookupResident` (0x5736D0) turns an id into the address of the entry, or 0 when the file is not loaded.

**What is loaded when:** `0x62D514` (before the first Apartment World is completed) and `0x62D548` (after it) hold one address per stage number, 0 = none. It leads to a table with one address per room; number 0 is the list for the whole stage. A list is a row of resource ids and ends with `0x0FFFFFFF`. Events have lists of their own.

**Eileen's nurse outfit** is a swap of file numbers during loading: 0x058 `eil` becomes 0x059 `eol`, 0x250 `eisk` becomes 0x251 `eosk`, 0x253 `eihk` becomes 0x254 `eohk`, 0x259 `eis_zk` becomes 0x25A `eos_zk`. When all endings have been seen as well, Cynthia's files change in the same way: 0x24E to 0x24F, 0x25C to 0x25D, 0x05F to 0x061.

## Which file holds what

`##` = the letters of a world: `rl` Room 302, `sb` Subway, `fr` Forest, `mz` Water Prison, `bd` Building, `ie`, `cm` Apartment (first and second visit), `hs` Hospital, `ls` final boss, `gt` probably the passages behind the holes, `st` probably the spiral staircase.

| Files | Contents |
|---|---|
| `##01.bin` ... , `rl00a.bin` ... | the rooms (geometry, textures, collision, lights) |
| `##gb.bin` | textures shared by the rooms of the world |
| `##_path.bin` | path points for enemies and Eileen |
| `map_##.bin` | pictures of the map in the menu |
| `event_##*.bin` | objects of the events of a world (models, textures, some clips); `_l` probably for the second visit |
| `henry01.bin` | the player: 170 clips, model, textures, shadow |
| `eil.bin`, `eol.bin` | Eileen as companion, normal and nurse; `eil_anm.bin` her clips, `eil_arms.bin` her weapons |
| `cynl.bin`, `cybl.bin`, `cynl_anm.bin` | Cynthia as companion, two outfits, and her clips |
| names ending in `k` or `_zk` (`henhk`, `eihk`, `cynhk`, `richk` ...) | persons for the cutscenes |
| `enemy_*.bin` | enemies: models, textures, clips |
| `wp_model.bin` | weapons in the hand |
| `item_l.bin`, `item_model*.bin`, `item_set1.bin` | items: pictures and models |
| `snap_*.bin` | full-screen pictures: title, options, save screen, memos, results |
| `message_*.bin`, `fontdata*.bin` | texts and fonts, see `messages.md` |
| `twdm_*.bin`, `tw*.bin`, `tx00.bin` | what is seen through the window of Room 302 (persons, cars, street) |
| `peephole.bin`, `doorscope.bin`, `phe_rl*.bin` | masks for looking through holes and the door; pictures of the hauntings |
| `system_load.bin` | pictures that are always loaded |
| `se_*.bin`, `*_sdb.bin` | sound data of the console version; the PC version plays `sound\` and `demo\` instead |
| `iwa_teststage`, `padata`, `em_test`, `anm_test`, `sample`, `param` ... | leftovers of the makers |

## Cutscene motion: `.sdm` entries of `demo\*.sh4`

The pack format is on the page `sound.md`. The table at `0x650640` says where each of the 182 scenes lies: 6 bytes per scene, i16 number of the scene, i16 entry, u8 pack (1 rl, 2 sb, 3 fr, 4 mz, 5 bd, 6 ie, 7 hs, 8 cm, 9 ls, 10 gt), u8 0. The sound of a scene is the entry behind its motion (scenes that run while the game goes on take it from a table of their own). A motion entry:

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u16 | 0xDE30 |
| 0x02 | i16 | version, 1 (0 in two scenes: there channel types from 13 on must be raised by 0x73) |
| 0x04 | i16 | first frame |
| 0x06 | i16 | last frame |
| 0x08 | u32 | number of objects |
| 0x0C | u32 | offset of the object records (0x28) |
| 0x10 | u32 | size of a frame block |
| 0x14 | u32 | size of the header; the frame blocks start here |
| 0x18 | 4 x f32 | x, y, z are added to every position; the fourth is not used |

- **Object record**, 8 bytes: i16 id of the object, i16 offset of its data in a frame block, i16 number of channels, i16 offset of the channels from this record.
- **Channel**, 8 bytes: i16 type, i16 index (bone or value), i16 offset of its value in the data of the object, 2 bytes unknown.
- **Frame block**, one per frame: u16 0xDE31, i16 frame number, then the values.
- Limits that the game does not check: the header with its records and one frame block may each have at most 0x2600 bytes (more overwrites other memory). At most 16 objects of a scene are moved.

| Type | Value |
|---|---|
| 1 | rotation of a bone in the world, quaternion of 4 x f32 |
| 4 | position of a bone in the world, 4 x f32 |
| 8 | one f32, for example a face morph |
| 10 | scale of a bone, 4 x f32 |
| 12 | a vector, 4 x f32 |
| 13 | rotation of a bone in the world, quaternion of 4 x i16 |
| 0x80, 0x81, 0x82, 0x88 | camera: rotation (f32), position, value (index 0 = field of view in radians, 1 to 3 = depth of field), i16 value |
| 0x83 to 0x87 | light: rotation, position, colour, kind (u32), value (f32) |

Do not use other types: 0 is ignored, but 2, 3, 5, 6, 7, 9, 11, 14 and 15 crash the game (their table row has no function to find the target), and 16 to 0x7F and those above 0x88 read outside the tables. Positions, rotations, scales and single f32 values are blended between two frames; kind, i16 values and vectors are not.

## Films: `movie\m_*.pac`

They are normal MPEG-1 files with sound, 640 x 480, 29.97 pictures per second. Renamed to `.mpg` they play in a video player. The table at `0x60FF78` has 14 rows of 0x104 bytes: file name (0x100 bytes) and f32 the end in seconds. The picture starts to fade 1.2 seconds before this end. The game plays films through DirectShow of Windows. A film of another length needs a new end time in this table.

## Functions for breakpoints

| Address | Name | What it does |
|---|---|---|
| 0x573470 | FileRequestAsync | loads a file by resource id |
| 0x573810 | FileRequestAsyncAt | the same to a given address (the `snap_` pictures) |
| 0x5736D0 | FileLookupResident | address of an entry |
| 0x5733F0 | FileIdRemapEileenOutfit | the swap for the nurse outfit |
| 0x5690E0 / 0x569230 | FileReadQueueAdd / FileQueueService | the read queue |
| 0x4F3460 / 0x4F3510 / 0x4CFBB0 | StageFileListLoad / RoomFileListLoad / EventLoadFileList | the lists of files |
| 0x417840 | ResourceGetType | recognises an entry by its first bytes |
| 0x4F30D0 | CutsceneUpdate | runs a cutscene |
| 0x560860 | DemoTrackPlayerUpdate | one step of the cutscene motion |
| 0x5211A0 / 0x412A50 | MoviePlay / MovieOpen | plays a film |

## Safe to do

- Replace an entry of a container with one of the same or another size, when you correct the offsets behind it and keep the steps of 0x80 (0x10).

## Careful

- **The size stands in the exe.** The game asks for as many bytes as the file table says (rounded up to 0x800). When your file is larger, raise the size in its row, or the end is missing.
- Loaded files share one area of memory. Much larger files can fill it; the file is then not loaded, and the code that loads a room does not test for that.
- Never remove entries or change their order: the code uses fixed entry numbers. New entries behind the last one are possible, but the game uses them only when something names their number. A container must not have more than 512 entries, or loading it overwrites memory.

**Checked:** the code of the functions above; the container and the first bytes of all 669 `.bin` files that are in the table; the table against the folder (names and sizes); header and frame blocks of all 182 cutscenes; the scene table against the names in the packs; the MPEG header of all 14 films. The contents given for `twdm_`, `tw`, `phe_rl`, `se_` and the leftovers come from the code that uses them and from the first bytes, not from looking at every file.
