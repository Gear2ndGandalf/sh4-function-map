# Save file: `save\sh4.sav`

**What it is:** one file of fixed size (0xA9810 = 694,288 bytes) with 30 save slots, the list of the slots and the options. The PC version uses it in place of the memory card. All numbers are little endian. The game makes the folder and the file when they are missing.

## The file

| Offset | Type | Meaning |
|---|---|---|
| 0x00000 | u32 | version mark: `0x7FFFF005`. The game also accepts `0x7FFFF003` and `0x7FFFF004`, but writes only the first |
| 0x00004 | 30 x u32 | not 0: the slot holds a save |
| 0x0007C | 0x5E4 bytes | the global block: list of the slots, options (encrypted) |
| 0x00660 | 30 x 0x5A30 bytes | the slots 0 to 29 (each encrypted by itself) |
| 0xA9800 | 16 bytes | MD5 of the bytes 0 to 0xA97FF, taken after the encryption |

The MD5 is checked only for version `0x7FFFF005`.

## The encryption

The global block and each slot have their own key, a u32 that stands readable in the block itself: at +0x10 in the global block (file offset 0x8C), at +0x28 in a slot.

1. Split the key: S = bits 24 to 31, K0 = bits 16 to 23, K1 = bits 8 to 15, K2 = bits 0 to 7.
2. Byte number i of the block is XORed with K(i mod 3). After each use S is added to that K (only the low 8 bits stay).
3. Encrypting and decrypting are the same operation. It runs over the whole block, the key field too, so after encrypting write the plain key back into its place. After decrypting the key field holds a meaningless number.

The game takes a new random key for every save. Any key works.

## The global block (decrypted)

| Offset | Type | Meaning |
|---|---|---|
| 0x000 | u32 | size, 0x5E4 |
| 0x004 | u32 | slot saved last |
| 0x008 | u32 | cursor of the list |
| 0x00C | u32 | first line shown in the list |
| 0x010 | u32 | key |
| 0x014 | 12 bytes | 0 |
| 0x020 | 30 x 0x30 bytes | one line of the list per slot |
| 0x5C0 | 0x24 bytes | the options |

**A line of the list**

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u16 | 7 = used, 0 = empty |
| 0x02 | u16 | 1 |
| 0x04 | u32 | game time in frames |
| 0x08 | 8 bytes | date and time on the console; always 0 on the PC |
| 0x10 | u32 | code of the title shown (0 to 17), 18 = clear data |
| 0x14 | u32 | difficulty, 1 to 3 |
| 0x18 | u16 | endings seen, bit n = ending n (1 "Escape", 2 "Mother", 3 probably "Eileen's Death", 4 the one that is left when no other fits, 5 a special one) |
| 0x1A | u8 | bit of the ending reached last |
| 0x1B | u8 | score of the ending reached last, 200 = highest rank |
| 0x1C | u32 | number of saves |
| 0x20 | u32 | 1 = nurse outfit unlocked |
| 0x24 | u8 | game mode: 0 normal, 1 and 2 the modes of a clear data save |
| 0x25 | u8 | 1 = All Weapons unlocked |
| 0x26 | u16 | best score |
| 0x28 | 8 bytes | 0 |

**The options:** 0x00 and 0x04 i32 screen offset x and y (-16 to 16); then one byte each: 0x08 head movement (0 to 2), 0x09 hide the gauge, 0x0A hide the item belt, 0x0B vibration, 0x0C sound (0 mono, 1 stereo, 2 Dolby), 0x0D music volume, 0x0E effects volume (0 to 10), 0x0F control set (0 to 2), 0x10 brightness, 0x11 language (1 to 5), 0x12 subtitles, 0x13 blood colour (0 red, 1 green, 2 purple), 0x14 film grain, 0x15 contrast, 0x16 inverted look, 0x17 side step in first person, 0x18 run by default, 0x19 shadows; 0x1C u32 gamma; 0x20 u8 resolution (0 to 5).

## A slot (decrypted, 0x5A30 bytes)

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | size, 0x5A30 |
| 0x04 | u32 | game time in frames |
| 0x08 | 4 bytes | unknown, not written |
| 0x0C | u32 | difficulty, 1 to 3 |
| 0x10 | u16 | endings seen |
| 0x12 | u16 | 1 = Eileen wears the nurse outfit |
| 0x14 | u32 | stage |
| 0x18 | u32 | room |
| 0x1C | u8 | nurse outfit unlocked |
| 0x1D | u8 | all endings seen |
| 0x1E | u16 | best score |
| 0x20 | u32 | number of continues |
| 0x24 | u32 | number of kills |
| 0x28 | u32 | key |
| 0x2C | 20 x u32 | offsets of the blocks below, from the start of the slot; 12 are used, the rest is 0 |
| 0x80 | 0x140 bytes | block 0: story flags, a copy of 0x13D80A0. Flag n = bit (n mod 8) of byte n / 8 |
| 0x1C0 | 0x520 | block 1: items, see below |
| 0x6E0 | 0x1B90 | block 2: enemies, see below |
| 0x2270 | 0x1450 | block 3: items already taken: 13 stages x 50 rooms x 64 bits |
| 0x36C0 | 0x1000 | block 4: 32 records of 0x80 bytes, items that were put into a room during the game |
| 0x46C0 | 0xAB0 | block 5: the player, see below |
| 0x5170 | 0x60 | block 6: Eileen, see below |
| 0x51D0 | 4 x u32 | block 7: how far each floor of the Water Prison is turned |
| 0x51E0 | 0x5F0 | block 8: the map (rooms seen, doors marked) |
| 0x57D0 | 0x230 | block 9: the hauntings of Room 302: 15 records of 12 bytes (f32 strength, f32 removed, i16 age, u8 state), then common values |
| 0x5A00 | 0x20 | block 10: the random order of 22 doors (u8 each) |
| 0x5A20 | 2 x i16 | block 11: stage and room the player returns to |

**Block 1, items.** An entry has 8 bytes: f32 condition (100.0 = a new weapon that wears out, 1.0 for everything else), u16 number (or rounds loaded), u8 item id (0 = empty), u8 mark (a Saint Medallion in use).

| Offset in the block | Meaning |
|---|---|
| 0x000 | 10 entries: the pockets |
| 0x050 | 136 entries: the chest (the game stops at 126 for items that do not stack) |
| 0x490 | u16 number of entries used in the chest |
| 0x492 | u8 ammunition in the pistol: 1 normal, 3 silver |
| 0x494 | u8 1 = a Saint Medallion is in use |
| 0x498 | 0x88 bytes: 1 = the item with this id was picked up at least once |

**Block 2, enemies.** 0x0000: 0x400 kill bits. 0x0080: 64 records of 0x50 bytes (position 4 x f32, rotation 4 x f32, 0x20 u32 id, 0x24 i16 type, 0x26 i16 state with 0 = free, 0x28 f32 hit points, 0x2C f32 seconds on the ground, 0x36 u8 stage, 0x37 u8 room). 0x1480: 64 floor stains of 0x14 bytes. 0x1980: stolen items. 0x1B80: f32 size of new Tremers. 0x1B84: u32 version, 7; with another number the game removes the enemy records of some stages, and below 5 or above 7 it also clears all kill bits. Leave it at 7.

**Block 5, the player.** Two records of 0x40 bytes: 0x00 f32 health, 0x04 f32 damage factor, 0x08 f32 defence factor, 0x0C f32 highest health, 0x10 and 0x14 the two factors without equipment, 0x20 position (4 x f32), 0x30 rotation. At 0x080: 30 Holy Candles of 0x30 bytes (stage, room, position, how far burnt). At 0x620: 18 Swords of Obedience in ghosts, 0x40 bytes each (stage, room, position, rotation, id of the ghost). At 0xAA0: u32 weapon kept, 0xAA4: u32 state of the medallion.

**Block 6, Eileen.** 0x00 position, 0x10 rotation, 0x20 f32 curse, 0x24 f32 damage taken, 0x28 u8 weapon, 0x29 u8 stage, 0x2A u8 room, 0x2B u8 is she with Henry, then counters.

So Henry's health is at 0x46C0 of the decrypted slot, the first pocket at 0x1C0, Eileen's curse at 0x5190.

## How the game uses it

| Address | Name | What it does |
|---|---|---|
| 0x407EA0 | SaveFile Read | reads the whole file, checks version and MD5 |
| 0x408030 | SaveFile Write | sets the version, makes the MD5, writes the whole file |
| 0x4081C0 | SaveMcInit | makes a new file when the old one cannot be read |
| 0x408920 / 0x408960 | SaveRead / SaveWrite | reads / writes the global block or one slot |
| 0x4FBD50 | SaveXorCrypt | the encryption |
| 0x4FC0E0 | SaveSnapshotBuild | game state into the slot image at 0x107CD70 (not encrypted there) |
| 0x4FC5B0 | SaveSnapshotApply | slot image into the game state |
| 0x4FC300 | SaveCatalogUpdate | writes the line of the list |
| 0x56F2A0 | SaveWriteGlobalAndSlot | the steps of a save |
| 0x524470 | OptionsLoadFromSave | takes the options from the global block |

## Safe to do

- Change values in a decrypted slot, encrypt it again, then make the MD5 new.
- Copy a slot to another number: copy the 0x5A30 bytes as they are, set the u32 at 4 + 4 x slot, copy the line of the list in the global block, new MD5.
- Bring back a deleted save: deleting clears the u32 of the slot and the mark of the list line. The slot data stays until something is saved over it. But just before that the game writes the whole list line anew from the values it has in memory at that moment, so the old line is lost. Set the u32, set the mark to 7, then fill in the line again from the slot: time, difficulty, endings, best score, nurse outfit. Title code, game mode, All Weapons and number of saves are not in the slot, set them by hand (title code 18 only for a clear data save), new MD5.

## Careful

- **Make a copy first.** When the version or the MD5 is wrong, the game writes a new, empty file over the old one. This happens at the first check.
- Game time, difficulty, endings, best score and the nurse outfit stand in the slot and in the list line. The game goes on with the values of the slot; the menu shows the line. Change both.
- The game mode, All Weapons and the number of saves stand only in the line and are taken from there.
- `SaveSnapshotApply` finds the blocks through the offsets at 0x2C, so leave them as they are.

**Checked:** the code of the functions above; five save files: MD5 and list marks right in all, and the tested slots decrypt to the right size, offsets, time and difficulty. The edits under "Safe to do" follow from the code and were not tried in the game.
