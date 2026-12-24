# Models: characters, enemies, weapons, items, and their shadow models

**What it is:** a model is one entry of a `data\*.bin` container (u32 count, then one u32 offset per entry). There is no name and no size: an entry ends where the next begins.
The first word of an entry says what it is: `0xFFFF0003` = model, `0x0FC07000` = shadow model. The textures are a texture bank, normally in the same container (see `textures.md`).
Usual order: model, bank, shadow (`henhk.bin`, `eisk.bin`), or bank, model, shadow (`eil.bin`, `cynl.bin`). Rooms use another format (`maps.md`), clips are in `animations.md`.

Everything is little endian. Matrices are 16 floats, rows 0 to 2 the rotation, row 3 the position (row vector times matrix). **Y points down**: the feet are at 0, the head of a grown person at about -340 to -375.

## Model header

Offsets count from the start of the model. The tables start at 0x80.

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | `0xFFFF0003`, else nothing is drawn |
| 0x04 | u32 | probably the version; 4 in every file |
| 0x08 | u32 | offset of the rest pose: one matrix per bone, in model space |
| 0x0C | u32 | number of bones |
| 0x10 | u32 | offset of the parents: one byte per bone, 0xFF = no parent. A parent can have a higher number than its child |
| 0x14, 0x18 | u32, u32 | number of bone pairs; offset of the pairs (2 bytes each: bone a, bone b) |
| 0x1C | u32 | offset of one matrix per pair: rest pose of a times the inverse rest pose of b |
| 0x20, 0x24 | u32, u32 | number of parts in list 1 (normal); offset of the first |
| 0x28, 0x2C | u32, u32 | number of parts in list 2 (drawn after list 1, with alpha blending); offset of the first |
| 0x30, 0x34 | u32, u32 | number of texture numbers; their offset (u32 each) |
| 0x38, 0x3C | u32, u32 | number of texture slots; their offset (8 bytes each) |
| 0x40 | u32 | unknown, 1 (0 in six models without parts) |
| 0x44, 0x48 | u32, u32 | number of morph points, 0 = no morphs; their offset (s16 x, y, z each, divided by 16) |
| 0x4C, 0x50 | u32, u32 | number of morph targets; their offset (u32 count, u32 offset each) |
| 0x54, 0x58, 0x5C | u32 | 0 and two offsets; no code that reads them was found. Probably an empty list |
| 0x60 | u32 | offset of the box: 8 corners of 4 floats, in the space of bone 0. The model is skipped when the box is off screen. The game tests the fourth value of the first corner as a whole number: 0 there, or no box = always drawn. Most files have the whole number 1 there (read as a float it looks like 0), so their box is in use. **When you make a model larger or move its parts, enlarge the box too or set this value to 0**, else the model vanishes at the edge of the screen |
| 0x64 | u32 | flags. Bit 0 is set in every file. **Keep it:** without it the game halves every parent byte once, in memory. Bits 2, 7 and 30 also occur: bits 2 and 7 unknown, bit 30 has no visible effect |
| 0x70 | u32 | offset of one u32 per bone: offset of the collision shapes of that bone, 0 = none |
| 0x78 | u32 | 0, or offset of one u32 per texture slot (movable textures, see below) |

0x68, 0x6C, 0x74 and 0x7C are 0 in every file.

## Parts

A part is a piece of the mesh with one material. The parts of a list follow each other without padding. Offsets count from the start of the part.

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | size of the part = distance to the next one |
| 0x08 | u32 | offset of the batch header |
| 0x14, 0x18 | u32, u32 | number of morph ranges; their offset (u16 first morph point, u16 first vertex, u16 count) |
| 0x1C, 0x20 | u32, u32 | number of bones the part uses; their offset (u16 bone each) |
| 0x24, 0x28 | u32, u32 | number of pairs the part uses; their offset (u16 pair each) |
| 0x34 | u32 | always 1, probably the number of texture slots of the part |
| 0x38 | u32 | offset of a u16: the texture slot |
| 0x3C | u32 | offset of a block in front of the batch header; not read |
| 0x40 | u8 | material type, 1 to 4 |
| 0x42 | u8 | visibility group |
| 0x44 | u8 | 0 or 1; no effect on the PC |
| 0x48, 0x4C | f32, f32 | type 3: scale and offset of the highlight |
| 0x50 | f32 | type 4: scale of the highlight texture |
| 0x60 | 3 f32 | diffuse red, green, blue; 128 = 1.0 (types 2 to 4) |
| 0x70 | 3 f32 | ambient red, green, blue; 128 = 1.0 (types 2 to 4) |
| 0x80 | 4 f32 | type 4: colour of the highlight, red, green, blue, alpha, 0 to 255. Type 3 files have values here too, but the PC draw does not read them |

0x0C, 0x10, 0x2C and 0x30 hold values of unknown meaning; the draw does not read them.

| Type | Look |
|---|---|
| 1 | texture without light |
| 2 | lit (directional, ambient, up to 4 point lights) |
| 3 | lit, plus a highlight |
| 4 | lit, plus a highlight from a small round texture that the game makes itself, laid on by the normal |

**Visibility groups:** the model in memory has a 32-bit mask; bit n set hides all parts of group n. Most parts have group 0. The player's hands use the others:
on Henry 1 open, 2 grip, 3 chainsaw grip, 4 gun grip (right hand), 6 relaxed, 5 two-handed (left hand). `0x5309F0` chooses them by weapon.

## Batches: vertices, triangles, weights

The batch header is u32 count, u32 0, u32 12 (offset of the first batch from this header). Each batch is 0x5C bytes; offsets count from the start of the batch.

| Offset | Type | Meaning |
|---|---|---|
| 0x1C, 0x3C | u32 | 0 in the file. The game writes the pointers of the Direct3D index and vertex buffer here |
| 0x40 | u32 | number of indices |
| 0x44 | u32 | number of vertices |
| 0x48 | u32 | bytes per vertex, always 0x40 |
| 0x4C | u32 | weights per vertex, 1 to 4: chooses the vertex shader |
| 0x50 | u32 | offset of the indices: u16, **one triangle strip** |
| 0x54 | u32 | offset of the vertices **minus 0x20** (add 0x20) |
| 0x58 | u32 | offset of the palette: 20 s32, -1 = unused |

The rest of the batch is 0. A part has several batches when it needs more than 20 matrices. Then each batch has a full copy of the vertices of the part, with its own weights and its own strip: draw all of them.

| Vertex | Type | Meaning |
|---|---|---|
| 0x00 | 3 f32 | position, **in the space of a bone**, not of the model |
| 0x0C | 3 f32 | normal, same space |
| 0x18 | 2 f32 | u, v (v down) |
| 0x20 | 4 f32 | matrix numbers, stored as 34 + 3 * palette entry |
| 0x30 | 4 f32 | weights; together 1.0 (a little less is possible) |

**From weight to bone:** `entry = (number - 34) / 3`, then `p = palette[entry]`. If p is below the part's number of bones, it is bone `bones[p]`. Else it is pair `pairs[p - number of bones]`.
The first weight of a vertex is always a plain bone a, and the position is in the space of a. All other weights are pairs (a, b) with the same a: the pair matrix takes the position from a to b, so the weight belongs to bone b.
- Position in the rest pose: position times the rest matrix of a.
- Posed: sum over the weights of position * (pair matrix, if a pair) * matrix of the bone.
- Skip triangles with two equal indices; they only join strips. The winding is no guide to the outside: more than 40 percent of the triangles are wound against their normals. The game draws models without back face culling, so use the normals.

## Textures

A part names a texture slot. A slot is two u32: an index into the texture numbers (from 0), and a palette number (from 1, 0 = none). Texture number and palette number count the entries of the bank **from 1**. In most files they are equal.
On the PC a palette number that is not 0 wins: the texture of that bank entry is drawn. Its bits 8 and up (after taking 1 away) choose one of several textures inside the entry.
Texture numbers with bit 0x100 (after taking 1 away) come from a second bank; only the cars (`tw_cars.bin`, `car_ambul01.bin`) and `phe_rl01.bin` have them.

**Movable textures (header 0x78):** 28 models have this table. A value that is not 0 is 0x1000 plus the number of a vector (x, y, width, height, as fractions of the texture) that clips and code can change.
As long as the width is not 0, the game shifts u and v of the slot to x, y.

## Morphs (faces, blinking)

The base points are at 0x48. A target is a list of 8-byte records: s16 dx, dy, dz (divided by 16), s16 point number. The game takes the base points, adds every target times its weight, and writes the results as positions
into the vertices named by the morph ranges of a part, in every batch. Faces of cutscene models have 11 to 18 targets, gameplay models mostly 1. The weights come from the clip.

## Collision shapes of a model

Only weapons, enemies and companions have them. At the offset of a bone: u16 count, then per shape u16 kind, u16 flags, u16 offset (from this table) of the values.

| Kind | Values |
|---|---|
| 2 sphere | 3 f32 centre, f32 radius |
| 4 box along the world axes | lowest corner, highest corner, centre; 4 floats each (the fourth is not used). Only the centre turns with the bone, the corners are added to it |
| 5 box that turns with the bone | 4 rows of 4 floats: the first three floats of rows 0 to 2 are the rotation, those of row 3 the position. The fourth floats of rows 0 to 2 are half the size in x, y, z |

Put all shapes of a model on **one** bone, and not more than 6: the hit body in memory has room for 6 and the game does not check it (its own models have 1 or 2). The game numbers the shapes of each bone from 0 again, so a second bone overwrites the first (`0x55C4A0`).

## Shadow model

A simple closed body around the character. The game stretches it away from the light and draws it into the stencil buffer. It has no textures and no weights: each vertex follows one bone of the model.

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | `0x0FC07000` |
| 0x04, 0x08 | u32 | 1 and 2 in every file, not read |
| 0x0C | u32 | number of records |
| 0x10 | u32 | offset of one u32 per record: its offset from the start of the shadow model |
| 0x14 | u32 | number of bones |
| 0x18 | u32 | 0, or offset of one matrix per bone, for a model drawn without a skeleton |

A record (offsets from the start of the record):

| Offset | Type | Meaning |
|---|---|---|
| 0x08 | u32 | offset of the bone list: u16 count, then u16 bone each (0xFFFF = none; such vertices are left out) |
| 0x10, 0x14 | u32, u32 | offset and number of edges: 4 bytes each, vertex 0, vertex 1, triangle 0, triangle 1 |
| 0x18, 0x1C | u32, u32 | offset and number of triangles: 4 bytes each, three vertices and a flag |
| 0x20, 0x24 | u32, u32 | offset and number of vertices: 16 bytes each, 3 f32 position in the space of its bone, s16 bone list index **times 4**, s16 0 |

- Flag 1 = the triangle only helps to find the outline and is not drawn itself. It probably belongs to the neighbour record.
- An edge lists its vertices in the order of triangle 0; triangle 1 has them the other way round. The triangles face outwards by the right-hand rule on the stored coordinates.
- A record with exactly 2 triangles is a special case (Eileen's in `eil.bin`): the game puts fixed values in place of its triangles and its first edge while it works.

## How the game uses it

| Address | Name | What it does |
|---|---|---|
| 0x417D40 | ResourceCreateForFile | after loading: makes the textures and buffers of all entries of a container |
| 0x417840 | ResourceGetType | tells the kind of an entry by its first words |
| 0x55CA00 | ModelCreate | (model, model file, texture bank): binds the two and builds the skeleton (0x55C1D0) |
| 0x55C830 | ModelSetShadowData | binds the shadow model |
| 0x55C650 | ModelDraw | draws a model; the core is 0x4272E0 RenderModelDraw |
| 0x427E60, 0x427F50 | RenderModelComputeBoneMatrices, ...BonePairs | bone and pair matrices of the frame |
| 0x427660 | RenderModelMorph | morphs |
| 0x428300 | RenderModelBuildTexSlots | texture slots |
| 0x4287F0 | RenderModelDrawPart | one part: material, palette, batches |
| 0x55C860, 0x424E80 | ModelDrawShadow, ShadowBuildVolume | the shadow; the stretching is 0x424F60 |

A model in memory is 0xF0 bytes. For Cheat Engine: +0xB4 pointer to the model file, +0xB8 texture bank, +0xC0 bone matrices, +0xC4 morph weights, +0xD0 the mask of hidden groups, +0xD4 shadow model,
+0xE4 u16 flags (bit 1 no shadow, bit 2 not drawn).

## Safe to do

- Change positions, normals, u and v, colours and material values in place.
- Replace a part by a new one: set its size and correct the offset of list 2 (0x2C). In a container, correct the offsets of all later entries and keep the alignment of the file (0x80 in most).
- Point a texture slot at another entry of the bank.

## Careful

- The game checks none of these limits: 128 bones, 256 pairs, 32 texture numbers, 32 used texture slots, 50 bones plus pairs per part, 20 palette entries per batch, 4 weights, 4,100 morph points,
  100 visible parts per texture slot and list, 1,024 vertices per batch when the slot has a movable texture.
- Shadow model: 95 bones, 256 vertices and 256 triangles per record (the edges name triangles with one byte), 1,024 vertices in all records together, 4,096 indices each for the near caps, the far caps and the sides.
- Clips address bones by number, and the shadow model does too. A model with another bone order needs its own clips and its own shadow model.
- Keep the vertex order of parts with morph ranges.

**Checked:** all offsets of the tables against the code of the game, and with a parser over 389 models and 90 shadow models in the containers of the `data` folder of the GOG version (files changed by mods left out):
9,360 parts, 10,892 batches, 851,000 vertices for the rule of the weights, 38,781 shadow edges. Not checked in the game for this page: files built from nothing.
What the right and left hand groups show comes from tests with Henry's model.
