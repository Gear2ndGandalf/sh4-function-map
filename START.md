# First steps: the places and calls most people look for

Addresses are for the GOG version 1.0 GOG v7 only. They never change from start to start. Everything here also stands in the lists, with more detail; this page saves the search.

## Words

- **World** (`rooms.csv`) and **stage** (functions and data) are the same number: 1 Room 302, 2 Subway, 3 Forest, 4 Water Prison, 5 Building, 6 Apartment, 7 Hospital, 8 Apartment second visit, 9 final battle, 10 the holes, 11 spiral stairs. Rooms count inside their world.
- **Player 0** is Henry. **Player 1** holds the values of Eileen while she is with him.
- **Curse** is the name in these lists for how far Eileen is possessed.
- **Look** (`enemies.csv`) is what the functions call the variant of an enemy.
- Hit points are counted from 100 for Henry. Distances are units of the game; Henry walks 13 of them in 1/30 second.

## Where is ...

| What | Address | Type and values |
|---|---|---|
| Henry's health | `0x10A0F28` | float; 0 = dead |
| His highest health | `0x10A0F4C` | float, 100 at the start |
| Switch: he takes no damage | `0x10A0F44` | int, 1 = on. The game switches it off again at doors and in some events, so write it every frame |
| His place | `0x10A0F60` | 3 floats: x, height (smaller = higher up), z |
| The way he faces | `0x10A0FC4` | float, radians. `0x10A0FA4` is where he wants to face |
| The weapon in his hand | `0x10A1164` | int, number from `items.csv`, 0 = none |
| Eileen's health, highest | `0x10A1348`, `0x10A136C` | float |
| Her curse | `0xFCE810` when she is not in the room; live: see below | float, 0 to 1; her look changes at 0.25, 0.5 and 0.7 |
| Difficulty | `0xFD5A84` | int: 1 easy, 2 normal, 3 hard |
| World and room now | `0xFD5A90`, `0xFD5A94` | int; read only, see below for a change of room |
| Play, cutscene or pause | `0xFD5C20` | int: 0 play, 1 cutscene, 2 pause |
| Henry's 10 pockets | `0x13D7B60` | 8 bytes each: float condition (100 = a new weapon), 2 bytes amount, 1 byte item number, 1 byte mark |
| The chest | `0x13D7BB0` | 136 places like the pockets |
| Story flags | `0x13D80A0` | one bit each: flag n is bit n & 7 of byte n / 8; `flags.csv` has it worked out |
| A Saint Medallion is in use | `0x13D7FF4` | 1 byte, 1 = yes. How much is left: call `0x4F69E0` `float ItemGetCondition(int item)` with item 8 (100 = new, 0 = none) |
| The keys of the keyboard | `0x5FF2E0` | table of 29 ints, key codes of DirectInput; their order is in `values.csv`. When the game starts, its `drc.dll` puts the settings of the player over nearly all of them, so a change in the exe alone does not last: see `formats/controls.md` |
| Hauntings cleared, missed | `0x10A5620`, `0x10A50F4` | int |
| Hit points of all enemies at the start of their life | `0x5B8D80` | table, 0x28 bytes for each difficulty; `stat_row` in `enemies.csv` is the row for easy, normal follows 0x28 bytes later, hard 0x50 |

**The enemies in the room.** Read the pointer at `0xFCEFC0` (first enemy, 0 = none; how many: `0xFCEFC8`). With `task` = that pointer: `work` = pointer at `task + 0x408`, `hp` = pointer at `work + 0x34` (can be 0). Then health = float at `hp + 0`, highest health at `hp + 4`. The type is the int at `work + 0x20`, the next enemy the pointer at `work + 0x2C`.

**Eileen while she is with Henry.** `task` = pointer at `0xFCE6B4` (0 = she is not there), `work` = pointer at `task + 0x408`, her curse = float at `work + 8`, the one that shows on her = `work + 0xC` (kept at 0 until story flag 343, `0x157`, is on).

**What hauntings and ghosts near him cost.** `HauntingSumAuraStrength` (`0x539920`) adds up what reaches Henry. `PlayerFrameUpdate` (`0x539030`) takes health for it every 5 seconds: 5 times the strength per second, at most 50, by way of `PlayerDamage`. Not while a Saint Medallion is in use or he cannot be hurt. Holy candles work on the haunting itself.

**The text of an item.** The table at `0x5BFA80` (8 bytes each: int item, 2 bytes a second message, 2 bytes the message of the description) leads from the item to its message in `data\message_item_msg_b.bin` (English). How to change it: `formats/messages.md`.

## What do I call to ...

Call from the game's own thread only (see the next part). All of these are `cdecl`.

| To ... | Function | Good to know |
|---|---|---|
| hurt Henry | `0x52D0B0` `int PlayerDamage(int player, float amount)` | player 0. The amount is changed by chance (0.9 to 1.1 times) and divided by his defence. 1 = he died. No reaction, no sound |
| hit him with a reaction | `0x53E9F0` `int PlayerHitDirect(float damage, int cls, Vec4 *pos)` | |
| heal him | `0x52D1D0` `void PlayerHealAmount(int player, float amount)` | up to the highest health |
| give him an item | `0x516D20` `void HudBeltAdd(int item)` | also renews the belt on the screen; does nothing when the pockets are full. Ask `0x4F57B0` `int ItemPocketIsFull(void)` first |
| only fill a pocket | `0x4F5900` `int ItemPocketAdd(int item)` | 1 = no room. The belt on the screen does not know of it |
| play a sound by its number | `0x56CC40` `int SndSePlayCentered(int sound)` | numbers in `sounds.csv` |
| the same with volume and side | `0x56C9B0` `int SndSePlay2D(int sound, float volume, float pan, int a, int b)` | volume 0 to 1; the last two do nothing |
| the same at a place | `0x46E7C0` `int SoundPlayAtPos(int sound, float volume, Vec4 *pos)` | |
| stop it | `0x56BD90` `void SndSeStop(int sound, int handle)` | handle 0 = every copy |
| go to a room of another world | `0x4F72B0` `void StageChangeRequest(int stage, int room)` | arrives at door 0. Stop loud layered music first: `0x56BE50` `SndSeqStop(1)` |
| go to a room of this world | `0x4F7220` `void RoomChangeSetPending(int room, int door)` | |
| change the fog | `0x55E340` `void FogSetColor(unsigned char *color)` and `0x55E3C0` `void FogSetRange(float zNear, unsigned char amountNear, float zFar, unsigned char amountFar)` | red, green, blue; amount 0 = clear, 255 = only fog; the two distances must differ. Where a room has no fog, first `0x55E560` `void FogSetOn(int on)`. Each new room and each scene sets its own fog again, so call them every frame. Back to the fog of the room: `0x4F13B0` `void RoomFogSetup(void)` |
| set the difficulty | `0x4F7620` `void DifficultySet(int difficulty)` | |
| make an enemy | `0x45C280` `Task *EnemyCreate(int id, int unused, Vec4 *pos, int yaw, int spawn_bits, TaskFunc update, TaskFunc create, TaskFunc destroy, TaskFunc draw)` | its files must be loaded first. id 0 = a free number, `yaw` = the bits of a float in radians, look = bits 8 to 11 of `spawn_bits`; the four functions (`void (*)(Task *)`) in this order: the 4 pointers at `0x615348` + 16 x type. Returns 0 if it failed. The cheat table has a version that runs |
| choose the ending | `0x4CEEE0` `void EndingChoose(void)` | sets one of the flags 5 "Escape", 6 "Mother", 7 "Eileen's Death", 8 "21 Sacraments". It asks two functions: `EileenHasArrivedAtWalter` and `HauntingIsGoodEnding` (80 percent cleared) |

A change of room by memory alone is what these functions do inside: they write the next world to `0xFD5AA0`, the next room to `0xFD5AA4` and the door to `0xFD5AA8`, and hold Henry still. We have only tried it with the functions.

**Ready-made changes.** `patches.csv` has 28 cheats as bytes before and after: no damage, endless ammunition, weapons that never break, walk through walls, no fog, choose the ending and others. 26 of them also work when they are written into the exe at `file_offset`; "Freeze camera" is of no use there, and "Skip every movie" is not needed, because the game lets you skip every movie anyway. The column `tried_in_a_changed_exe` says what each one did. `values.csv` has some 600 numbers that can be changed, with what stands there now.

## My code once in every frame

`0x4F0CD3`, inside `RoomFrameUpdate`, is a call (5 bytes) of `GameExitCheck` (`0x4F06D0`, no arguments). Lead that call to your function and call `GameExitCheck` from there. It runs once in every frame of play: not in the title, while loading, in a cutscene or in a pause. The cheat table uses the same place, so the two do not go together.

## Henry's walk and run

There is no value of its own for his speed. The instruction at `0x5345DA` in `PlayerTankControlsMove` multiplies by the constant 13.0 at `0x5B7E5C`; three other places read that constant too, so do not change it: let the instruction read a number of your own. Running makes it up to twice as much. Room 302 has a walk of its own, which this does not change. The cheat table does it this way ("Walk and run speed").

## I have an address

From a crash or a debugger: paste it into the search of the [page](https://gear2ndgandalf.github.io/sh4-function-map/), or take the row of `functions.csv` with `address <= x < address + size`. Between `0x401000` and `0x5B6294` it is code; from `0x5B7000` on it is data (`data.csv`).

From memory to the file: `README.md` has the table. For the constants (`0x5B7000` to `0x5D4302`), where the enemies' hit points are, it is address - `0x401A00`.
