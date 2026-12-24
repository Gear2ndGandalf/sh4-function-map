# Messages and fonts (`data\message_*.bin`, `fontdata_kr.bin`)

**What it is:** all texts of menus, items, memos, examinations and subtitles, one file per area and language, and the font they are drawn with. Little endian.

## Files

| Bank | File | Loaded |
|---|---|---|
| 0 | `message_common_eu.bin` (menus) | always |
| 1 | `message_item_msg_?.bin` (items) | always |
| 2 | `message_memo_msg_?.bin` (memos) | always |
| 3 | none | |
| 4 to 12 | `room0`, `subway0`, `forest0`, `water0`, `building0`, `home0`, `hospital0`, `home0` again, `last0` | in stages 1 to 9, one each |

| Language number | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Language | Japanese | English | French | German | Italian | Spanish | Korean |
| Letter in the file name | j | b | f | g | i | s | k |
| Entry in `message_common_eu.bin` | 0 | 7 | 2 | 3 | 4 | 5 | 6 |

The options menu offers only 1 to 5. The files ending in `_e` and entry 1 of the common file are English too, but the game does not use them. One exception in the common file: message 0x220 is always taken from entry 7 (English) when the language is 2 or higher, so a change to it in the other entries has no effect. The table of banks is at `0x5BF8A0` (7 file numbers per bank).

## Message file

A generic container: u32 number of entries, then one u32 offset per entry. `message_common_eu.bin` has 8 entries (one per language, one spare), the others have one, at 0x10. An entry:

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u16 | number of messages |
| 0x02 | u16 per message | start of the message, **in 16 bit words** from the start of the entry |
| behind | | the texts |

## Text

A text is a row of u16 codes, ended by `0xFFFF` and one more u16, the trailer:

| Bits of the trailer | Meaning |
|---|---|
| 0 to 11 | time of the page in 1/60 s |
| 12 to 14 | how the page ends: 1 = key, 2 = time, 3 = key or time (0 = like 1). Ignored when the text asks a question |
| 15 | last page. If not set, the next page follows directly; a trailer of 0 also ends the message |

The game's files only use `0x8000`, `0x9000` (last page) and `0x1000` (more pages follow).

**Byte mode.** The code `0x8000` switches to bytes, and European texts all start with it: one byte per letter. A byte `0xE0` is followed by a u16 code; a byte above `0xE0` is the high byte of a code whose low byte follows. So the end is the bytes `FF FF`, and the trailer stands at the next even address. The next page starts in 16 bit mode again.

## Characters

| Code | Meaning |
|---|---|
| 0 | space |
| 0x01 to 0xDF | Latin letter: **code = 0x100 - character** (Windows Latin 1). `A` (0x41) is 0xBF, `e` (0x65) is 0x9B |
| 0x7C | exception: the letter `oe` as one sign, with a fixed width |
| 0xE0 to 0x3FFF | Japanese and full width signs in the order of Shift-JIS, all equally wide. Digits: character + 0x142, `A` to `Z`: + 0x13B, `a` to `z`: + 0x135 |
| 0x4000 to 0x7FFE | Korean. Glyph number = ((code - 0x4000) xor 0x573) + 0xE0, in fonts 2 and 3 |

## Control codes

| Code | Meaning |
|---|---|
| 0xFFFD | new line |
| 0xFFFE / 0xFFEF | space of a full / half cell |
| 0xFF00 to 0xFF0A | colour: 0 white, 1 blue, 2 red, 3 green, 4 yellow, 5 cyan, 6 magenta, 7 black, 8 dark grey, 9 grey fading to dark, 10 brown (table `0x5C5E40`) |
| 0xF0nn | button icon nn (table `0x5C5E98`, 20 rows). 0x5A to 0x5C stand for the buttons of the first three actions; icon 2 is written as the name of a key |
| 0xFDnn / 0xFCnn | nn units to the right / left |
| 0xFEnn | gap nn wide, meant as a line |
| 0xFFFC / 0xFFFB / 0xFFF5 | block centred / every line centred / block centred with its lines to the right |
| 0xFFF1 / 0xFFF0 | centred in height on the given place / on the screen |
| 0xFFF4 ... 0xFFF3 | begin and end of an answer that can be picked |
| 0xFFFA | new line, and an answer starts on it |
| 0xFFF9 | the answer that follows is the one the cursor starts on |
| 0xFFF7 / 0xFFF6 | Yes / No question, the cursor starts on Yes / on No |
| 0xFFF8 | begin and end of a filled bar |
| 0xFFE0 to 0xFFE9 | insert another text (all ten point to the same placeholder) |
| 0x8000 | byte mode, see above |

A page can hold at most 20 lines and 4 answers; the game does not check this. 800 letters can be on the screen at once, more are left out.

## Font: `fontdata_kr.bin`

A container with four fonts: 0 (large, cells of 24 x 32) and 1 (small, 20 x 26) for Latin and Japanese, 2 and 3 the same sizes for Korean. `fontdata.bin` has the same form but is not the font in use. Each font:

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u16 list, ended by 0 | glyph numbers from which 0x10000 is added to the glyph offset, once for each number reached (empty in these files) |
| 0x10 | 0xE0 bytes | width of the glyphs 0 to 0xDF. Latin glyph number = character - 0x20 |
| 0xF0 | 0xE0 bytes | extra space of the same glyphs: low half left, high half right, each -8 to 7 |
| 0x1D0 | u16 per glyph | offset of the pixels in units of 4 bytes from the start of the font; 0 = no glyph |

**Pixels:** a stream of 3 bit numbers, taken from u32 words from the lowest bit up, row by row, 32 (font 0, 2) or 26 (1, 3) rows. A row is as wide as the glyph; glyphs from 0xE0 on are 25 or 20 wide.
0 to 6 is the brightness of a pixel. 7 is an empty pixel itself and starts a run of more empty pixels behind it (so a run makes length + 1 empty pixels, and it goes on over the end of a row). The length is the next number; if that is 0, read another one and add 7; if that is 0 too, another one and add 14; then two numbers (a + 8b) and add 21; then three (a + 8b + 64c) and add 84.
The pen moves by left space + width + right space + 2.5; the layout works in 640 x 480 units.

## How the game uses it

| Address | Name | What it does |
|---|---|---|
| `0x50C440` | MsgGet | message by bank and number, in the language of the options |
| `0x5588A0` | TextGetMessageString | reads the offset table |
| `0x557660` | TextQueueString | reads the codes and lays the text out |
| `0x50AF00` | MsgBoxNextPage | shows the next page in the message box |
| `0x556BC0` | TextDecodeGlyph | unpacks one glyph into the glyph page (512 x 512, 285 cells) |
| `0x5560F0` | TextAsciiConvertEscapes | turns a plain string of the exe into codes |
| `0x50C5B0` | MsgBankInit | loads the fonts and the common banks |

**Safe to do:** change texts, add pages, change colours, change the extra space of a glyph (0xF0). Do not change a width (0x10) alone: the pixels are read row by row with that width, so the glyph must be packed anew. A glyph wider than 26 pixels runs into the next cell of the glyph page; write the offset table anew when lengths change. Keep the number and order of the messages: the game asks by number.
**Careful:**
- The game reads only as many bytes as the file table at `0x69F698` says (12 bytes per row: name, size, a third number). For a longer file raise its size there, for example `message_room0_b.bin` at `0x69F750`.
- An entry can be at most 128 KB, because the offsets are 16 bit.
- In a text that is drawn, `0x8000` holds to the end of the page: the code for "back to 16 bit" (0xFFF2) is known only to the functions that copy or count texts.

Checked: every table against the exe; the text rules by reading all messages in the 7 languages (over 21,000 pages); the font by unpacking all glyphs of the four fonts and looking at some, and by looking up the glyph of every code used. In the game's files a handful of codes have no glyph.
Unknown: why Korean codes are scrambled; what `fontdata.bin` was used for.
