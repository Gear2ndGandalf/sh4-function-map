# Maps: rooms, collision, lights, fog and objects

**What it is:** each room of the game is one container file in `data\` (container and texture banks: see `textures.md`). The first two letters say which world it belongs to. Every world also has a file `<letters>gb.bin` with textures that all its rooms share.

| Stage | Files | World | Table of rooms |
|---|---|---|---|
| 1 | `rl00a` to `rl06b` ... | Room 302; the last letter is the state of the room | 0x62E0B8 |
| 2 | `sb01` to `sb25` | Subway | 0x62E420 |
| 3 | `fr01` to `fr23` | Forest | 0x62E6F8 |
| 4 | `mz01` to `mz43` | Water Prison | 0x62E998 |
| 5 | `bd01` to `bd28` | Building | 0x62EE68 |
| 6 | `ie01` to `ie24` | probably the Apartment World | 0x62F198 |
| 7 | `hs01` to `hs34` | Hospital | 0x62F458 |
| 8 | `cm01` to `cm25` (no `cm22`) | probably the later version of the Apartment World | 0x62F830 |
| 9 | `ls01`, `ls02` | the final boss (room 2) | 0x62FB08 |
| 10 | `gt01` to `gt12` | probably the passages behind the holes | 0x62FB60 |
| 11 | `st01` to `st07` | probably the spiral staircase | 0x62FCD0 |

## Which entry is what

A usual room file has these entries:

| Entry | Content | First bytes |
|---|---|---|
| 0 | geometry | u32 0xFC030001 |
| 1 | texture bank | see `textures.md` |
| 2 | collision | u16 0xFF11 |
| 3 | lights | `SLGT` |
| 4 | fog | none |
| 5 ... | extras of this room: more geometry, models, animations, shadow meshes | |

The order is not fixed (many `mz` files differ, `sb06` has no geometry). The game takes the entries from the tables in the exe. A row of the table of rooms has 0x1C bytes, and the first row is room 1:

| Offset | Meaning |
|---|---|
| 0x00 | geometry |
| 0x04 | shared texture bank of the world (bank 1) |
| 0x08 | not read, 0 |
| 0x0C | collision, 0 = none |
| 0x10 | own texture bank (bank 0) |
| 0x14 | not read |
| 0x18 | the file to load (used in stages 1 and 10 only) |

The values are resource ids of the form 0xF0EEFkkk: EE = entry, kkk = number of the file in the file table at 0x69F698. In stages 1 and 10 the row is chosen by the state of the room, not by the room number.
Lights, fog and path points have their own tables by stage: 0x5BEB90, 0x5BF038 and 0x5BE668.

## Coordinates

Y points down: a ceiling has a smaller y than the floor. In Room 302 the floor is at y = 0 and the ceilings at about -479. Geometry is stored in the coordinates of the room.
A table at 0x62CCC0 (one pointer per stage, then four floats per room, entry 0 unused) gives the place of each room in its world (`RoomOriginGet`, 0x4F7110).

## Geometry (0xFC030001)

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | 0xFC030001 |
| 0x04 | u32 | 3, probably the version |
| 0x08 | u32 x 3 | offsets of three mesh lists, 0 = none |
| 0x14 | u32 | offset of the matrices (16 floats each, the position in the last four) |
| 0x18 | u32 | number of matrices (nearly always 1) |
| 0x1C | u8 | bit 0: the geometry takes light from the lights that the code adds to the map (at most 8, for example the torch and lights of events). The lights of the room file (`SLGT`) are not among them. Without the bit only the vertex colours count |

A mesh list is a u32 count followed by one u32 offset per mesh, counted from the start of the list. The game uses only the first offset and then follows the link in each mesh.
List 0 is drawn first, then list 1 with writing to the depth buffer switched off (blended surfaces), and list 2 in a later pass.

**Mesh** (offsets from the start of the mesh)

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | offset of the next mesh, 0 = last |
| 0x04 | u32 | offset of the drawing settings kept from the PlayStation 2 (0x40): +0x28 texture wrap or clamp, +0x30 filter, +0x34 blending, +0x38 bit 6 = blending on |
| 0x08 | u32 | offset of the draw record (0x80) |
| 0x0C | u16 | image number + 1, 0 = no texture |
| 0x0E | u16 | texture bank: 0 = own, 1 = shared |
| 0x10 | u16 | palette number + 1 in the low byte (the high byte repeats the variant) |
| 0x12 | u16 | variant |
| 0x14 | u32 | offset of the bounding box, 0 = always drawn |
| 0x18 | u16 | number of the matrix |
| 0x1A | u8 | not 0 = back faces are not drawn. 0 on almost all meshes |
| 0x20 | 8 floats | bounding box: smallest corner, largest corner (x, y, z, 1), after the matrix is applied |

**Draw record** (offsets from the start of the draw record)

| Offset | Type | Meaning |
|---|---|---|
| 0x1C, 0x44, 0x64 | u32 | 0 in the file; in memory the Direct3D buffers |
| 0x20 | u32 | number of indices |
| 0x24 | u32 | number of vertices |
| 0x68 | u32 | 24 = bytes per vertex |
| 0x6C | u32 | 12 = bytes per normal |
| 0x74 | u32 | offset of the indices |
| 0x78 | u32 | offset of the vertices, counted from draw record + 0x28 |
| 0x7C | u32 | offset of the normals, counted from draw record + 0x48; 0 = none |

The indices are u16 and form one triangle strip; repeated indices join the pieces. A vertex is x, y, z (floats), a colour (bytes blue, green, red, alpha) and u, v (floats, v = 0 is the top row). Normals are three floats each and exist exactly in the geometry that is lit.
The winding of the triangles is not reliable, so do not use it to tell the front from the back.

Room 302 has nearly even vertex colours: its light is painted into the textures. The other worlds carry much of their light in the vertex colours.

## Collision (0xFF11)

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u16 | 0xFF11 |
| 0x02 | u8 | bit 1: the file has a plane tree |
| 0x04 | u32 | offset of the box tree (0x10) |
| 0x08 | u32 | offset of the plane tree |

**Box tree node** (the first node is the box around the whole room)

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | 3 floats | largest corner |
| 0x0C | u32 | number of children |
| 0x10 | 4 floats | smallest corner |
| 0x20 | u32 | number of polygons of this node |
| 0x24 | u32 | offset of the first polygon, counted from node + 0x20 |
| 0x28 | u32 each | offsets of the children, from the start of the node |

In the game's files only nodes without children have polygons.

**Polygon:** 3 to 6 corners of 16 bytes, one polygon behind the other.

| Offset in a corner | Type | Meaning |
|---|---|---|
| 0x00 | 3 floats | x, y, z |
| 0x0C | u8 | corners left, counting down to 1. The value in the first corner is the number of corners |
| 0x0D | u8 | flags, 0 in all files |
| 0x0E | u16 | attributes, the same in every corner (the game reads the last one) |

| Attribute bits | Meaning |
|---|---|
| 0 to 3 | kind of surface, 0 to 12. It chooses the sound of footsteps (table at 0x695D68) and of weapons that hit a wall (0x695D9C) |
| 4 to 7 | for lines traced with `HitLineTracePolys` (0x5635F0): 0 stops the line, 1 stops it by chance, others let it pass. Only 0 and 1 occur |
| 8 | a character standing here is lit by the camera light only |

Footstep sounds by kind (sound ids): 1 0x9C4A, 2 0x9C4E, 3 0x9C4D, 4 0x9C4C, 5 0x9C4F, 6 0x9C50, 7 0x9C51, 8 0x9C52, 9 0x9C53, 11 0x9C4B, 12 0x9C54. Kinds 0 and 10 are silent.

**Plane tree node** (24 bytes): four floats for the plane (normal and distance), then two offsets from the start of the node: the front child and the back child, 0 = none. It answers "is this point inside a wall" and "which wall does this line hit first"; the camera uses it.
The box tree with its polygons is what characters collide with. A change to a wall must be made in both.

## Lights (`SLGT`)

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | 4 letters | `SLGT` |
| 0x08 | u32 | number of lights |
| 0x10 | 0x40 bytes each | the lights |

| Offset in a light | Type | Meaning |
|---|---|---|
| 0x00 | u32 | type: 1 ambient, 2 directional, 3 point. The game also knows 4 (cone), 5 and 6, but no file uses them |
| 0x04 | 3 bytes | red, green, blue |
| 0x07 | u8 | bit 0: normal light. Bit 1: light that casts shadows (types 2 and 3). Bits 4 to 7: strength in the light grid effect, 4 = colour unchanged |
| 0x0C | float | range of a point light: full brightness up to half of it, dark at the end |
| 0x10 | 4 floats | position in the world (the game subtracts the place of the room) |
| 0x20 | 4 floats | direction |
| 0x30, 0x34 | floats | type 4 only: angle of the cone, and an unknown value |
| 0x38 | float | length of the shadow, 0 = default |

These lights shine on characters and objects, not on the geometry of the room: changing them does not make the walls brighter (use the vertex colours for that). The game has places for 32 normal lights and 32 shadow lights at once, cutscenes and events included; a light more is left out. The Water Prison has two light files per room; the second is used when the cell is lit.

## Fog

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | float | distance where the fog starts |
| 0x04 | float | distance where it ends |
| 0x08 | 4 bytes | red, green, blue, 0. Also the colour of the background |
| 0x0C | u8 | strength at the start |
| 0x0D | u8 | strength at the end |

Both strengths 0 = no fog and a black background. A room without a fog entry gets black fog from 500 to 3000.

## Path points (`sb_path.bin`, `fr_path.bin` ...)

One file per world, one entry per room and purpose. Characters use the points to find their way.

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | size of the data, not read |
| 0x04 | u32 | number of points |
| 0x08 | u32 | offset of the points (0x10) |
| 0x0C | u32 | offset of the links, 0 = none |

A point has 16 bytes: x, y, z (floats), two bytes for the rooms it belongs to, one byte for its kind (3 = a ghost can pass the wall here) and one unknown byte.
The links are one u32 per point: the offset (from the start of the entry) of a list of point numbers (u32) that ends with -1.

## Objects: they are in the exe

The room files do not say where doors, items, enemies and event zones are. That is in the room scripts in the exe. Two tables with 13 pointers each, one per stage: 0x6553A4 for the first half of the game, 0x6553D8 for the second half.

A script is a row of commands. A command is one u32 (low half = command, high half = number of arguments) followed by its arguments (u32 or float). 0xF0F0F0F0 ends the script.

| Command | Arguments | Meaning |
|---|---|---|
| 0 | 1 | the commands of this room number start here |
| 1 | 1 | a new object starts; the argument is its kind |
| 2, 3, 4, 5 | 1 | address of its function for update, create, destroy, draw |
| 7 | 1 | enemy type (takes the four functions of that enemy) |
| 8 | 4 | position x, y, z (the fourth is not read) |
| 9 | 1 | direction it faces |
| 15, 41 | 1 | item number (for items) |
| 18 | 1 | shape of the zone where the player can use it |
| 19, 22 | 1 | flags and direction of the zone |
| 20, 21 | 2, 3 | size of the zone |
| 24 | 1 | address of the event record |

Other commands exist (up to 42) and set further values; their meaning depends on the kind of object. To move an object, change the three floats of command 8 before the room is entered.

## Functions for breakpoints

| Address | Name | What it does |
|---|---|---|
| 0x4F3510 | `RoomFileListLoad` | requests the files of a room |
| 0x4F0AC0 | `RoomInitLoad` | builds the room when its files are loaded |
| 0x4F0910 | `RoomFilesLoad` | takes geometry, texture banks and collision from the table row |
| 0x417B70 | `ResourceCreateMeshBlock` | creates the vertex and index buffers |
| 0x424830 | `RenderMapDrawListD3d` | draws one mesh list |
| 0x561A20 | `HitMapSetData` | takes the collision into use |
| 0x561B80 | `HitMapQuerySphere` | polygons that a sphere touches |
| 0x561CD0 | `HitMapLinePlane` | first wall on a line (plane tree) |
| 0x4F1000 | `RoomLightsAddFromFile` | adds the lights |
| 0x4F13B0 | `RoomFogSetup` | sets the fog |
| 0x554420 | `RouteSetRoomPoints` | takes the path points into use |
| 0x52CA00 | `SceneRoomScriptRun` | creates the objects of a room |

**Safe to do (by the code, not tried in the game for this page):** move vertices, change vertex colours and u, v in place; change lights and fog (start and end of the fog must not be equal); change the kind of a surface, but only to 0 to 12: the sound tables have 13 entries and the game does not check. Kind 0 is more than silence: lines of sight and aim go through it, and enemies do not take it as floor. Some enemy checks also pass kinds 4 and 8. If you move vertices out of the bounding box of the mesh, enlarge the box, else the mesh disappears at the edge of the screen.

**Careful:**
- The geometry and the collision are separate. A moved wall still blocks at its old place.
- A mesh with more indices must be moved to the end of the entry, and all offsets behind it corrected. A mesh can have at most 65,536 vertices.
- The code has exceptions for single rooms: it never culls back faces in rooms 1 and 2 of stage 1, it skips one mesh in rooms 23 and 28 of stage 5, and it reuses an earlier texture for meshes without one in rooms 5, 7 and 19 of stage 3.

**Not known:** the words 0x00 to 0x1B of the draw record, what the unused columns of the table of rooms were for, and names for the kinds of surface (only their sounds are known).

**Checked:** the code of the functions above, and with a script all files of the GOG version: 10,308 meshes (all indices valid, all tested vertices inside their box), 249 collision entries with 96,539 polygons and 44,197 planes, 263 light entries with 1,525 lights, the fog of all rooms, 396 path entries, and the room scripts of all stages in the exe.
Two leftover test files (`iwa_teststage.bin`, `padata.bin`) do not fit the geometry table on this page.
