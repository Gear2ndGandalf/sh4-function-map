# Textures: the texture banks in `data\*.bin`

**What it is:** nearly every texture of the game lies in a texture bank, and a bank is one entry of a container file `data\*.bin`. There are no separate image files. The 690 files of the untouched game hold about 780 banks with 3,829 textures.

## The container around it

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | number of entries |
| 0x04 | u32 each | offset of each entry from the start of the file, ascending |

An entry ends where the next one starts (the last one at the end of the file). The file has no names and no types: the game looks at the first bytes of an entry to see what it is (`ResourceGetType`, 0x417840).
A texture bank is recognised by this: the first u16 is not 0, the second u16 is equal to the first or 0, and the three u32 behind them are 0.

## The bank

All offsets of a table count from the start of the record that holds them, not from the start of the file.

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u16 | N1 = number of image records |
| 0x02 | u16 | N2 = number of palette records (equal to N1, or 0) |
| 0x04 | 12 bytes | 0 |
| 0x10 | u32 x N1 | offsets of the image records |
| 0x10 + 4 x N1 | u32 x N2 | offsets of the palette records |

**Image record** (16 bytes)

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | width |
| 0x04 | u32 | height |
| 0x08 | u32 | flags. The low byte is probably the PlayStation 2 pixel format: 0x13 = 8 bit palette, 0x14 = 4 bit palette |
| 0x0C | u32 | offset of a texture record, 0 = none |

**Palette record** (16 bytes)

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | unknown (0x10000 in nearly all, else 0) |
| 0x04 | u32 | number of texture records (1 to 4 in most banks) |
| 0x08 | u32 | 0 |
| 0x0C | u32 | offset of the first texture record; the others follow directly |

**Texture record** (0x70 bytes)

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | 28 bytes | not read by the loader |
| 0x1C | u32 | 0 in the file; in memory the Direct3D texture is stored here |
| 0x20 | u32 | width |
| 0x24 | u32 | height |
| 0x28 | u32 | pixel format, see below |
| 0x2C | u32 | number of mipmap levels (at most 8; the files have 1, 5, 6 or 7) |
| 0x30 | u32 x 8 | bytes of each level |
| 0x50 | u32 x 8 | offset of the pixels of each level, from the start of this texture record |

## Pixel formats

| Value at 0x28 | Format | Textures |
|---|---|---|
| `DXT1` (0x31545844) | 8 bytes per 4 x 4 block | 2,268 |
| `DXT3` (0x33545844) | 16 bytes per 4 x 4 block, 4 bit alpha | 1,384 |
| 21 | 32 bit, bytes in the order blue, green, red, alpha | 177 |

The value is handed to Direct3D 8 as it is. The rows are stored from top to bottom, without gaps. DXT textures nearly always have 7 levels, the 32 bit ones have one. The most common size is 512 x 512, the largest 1024 x 1024.
Pixel data starts on a multiple of 0x80 from the start of the bank.

## Palettes

The PC files contain no palettes. On the PlayStation 2 one image was drawn with several palettes. On the PC each pair of image and palette is a finished texture of its own:
image record 5 gives the size, and palette record 5 holds the picture once per palette ("variant"). In a normal bank the image records therefore have no texture (offset 0) and all pixels hang on the palette records.
Eleven banks with N2 = 0 are the other way round: there the image records hold the texture. They are in `enemy_cell`, `enemy_flames`, `enemy_hil`, `enemy_tex`, `flame_tex`, `memcard` and `system_load`.

## How a surface finds its texture

**Rooms** (`RenderMapBindTexture`, 0x4232B0). Each mesh of a room (see `maps.md`) has four 16 bit numbers:

| Number | Meaning |
|---|---|
| image | image record + 1; 0 = no texture |
| bank | 0 = the texture bank of the room's own file, 1 = the shared bank of the world (`sbgb.bin`, `hsgb.bin` ...) |
| palette | low byte = palette record + 1 |
| variant | which texture record of the palette record |

The game binds the texture of the image record first (normally there is none) and then the one of the palette record. A palette record or variant that does not exist is replaced by number 0.

**Characters and items** (`RenderModelBuildTexSlots`, 0x428300, and `RenderModelSetTexSlot`, 0x428190). The header of the model has:

| Offset | Type | Meaning |
|---|---|---|
| 0x30 / 0x34 | u32 / u32 | number and offset of a list of texture numbers (u32 each, counted from 1; the game takes at most 32) |
| 0x38 / 0x3C | u32 / u32 | number and offset of the texture slots: two u32 each |

The first u32 of a slot is an index into the list of texture numbers. The second is the palette number + 1: after subtracting 1, the low byte is the palette record and the bits above it the variant.
If bit 0x100 of a texture number (after subtracting 1) is set, the texture comes from the second bank that the model was given.

**Effects and 2D pictures** name the file and the record directly in the code (`GfxFileGetTexture`, 0x5645B0, and `GfxFileGetClut`, 0x5645D0).

## Functions for breakpoints

| Address | Name | What it does |
|---|---|---|
| 0x417D40 | `ResourceCreateForFile` | goes through all entries of a loaded file |
| 0x417900 | `ResourceCreateTextures` | creates all textures of a bank |
| 0x42AAC0 | `SgTexRecordGetTexture` | texture of an image record, created at first use |
| 0x42ABF0 | `RenderTextureBankLoadById` | texture of a palette record by number and variant, created at first use |
| 0x42ACD0 | `RenderTextureBindPart` | binds a variant of a palette record |
| 0x417480 | `RenderCreateTexture` | the call into Direct3D for all of them |

**Safe to do:** replace the pixels of a texture with pixels of the same size, format and number of levels. Replace all levels, else the old picture shows up in the distance.
By the code a larger texture is possible too, if you correct width, height, level count, sizes and offsets of the record and the offsets of everything behind it (bank and container). Keep each entry on its 0x80 boundary.

**Careful:**
- The same picture is stored in many files. In the room files of all worlds there are 1,736 different textures, 268 of them in more than one file, one in 23 files. Change all copies.
- One texture is often used by several objects of a room.
- The game does not check offsets or sizes, and a container with more than 512 entries would overwrite its memory.
- The game is a 32 bit program: a few hundred megabytes of new textures can use up its memory.

**Checked:** the code of the functions above, and the `.bin` files of a GOG game folder with a script (with some 20 more `.bin` files that mods had added): 4,130 of 4,130 textures have level sizes that fit their format, size and level count, and pixel offsets inside their bank. The size in the image record equals the size of the first variant in all 3,210 pairs.
The counts of files, banks and textures at the top and per format are from an untouched game (690 files); the others can differ slightly because of the added files.
