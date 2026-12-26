# Controls: keyboard, mouse, gamepad, `input.ini` and `drc.dll`

**What it is:** the game knows 29 buttons of its own. Two tables in the exe say which key and which gamepad input belongs to each. `drc.dll` fills these tables from `input.ini`; the button menu writes `input.ini`. The mouse has fixed jobs and is in no table. All addresses are for the GOG exe, all numbers are little endian.

## From the key to the button

Once per frame, before the game logic, `WinMain` calls `InputPollPad` (0x554390). The movie player calls it too.

1. `InputDI::Poll` (0x4074C0) reads the keyboard, the mouse and the first gamepad through DirectInput 8.
2. `InputDI::KeyEvent` (0x406FF0) and `InputDI::PadEvent` (0x406C50) look the code up in the tables and set or clear the bit of every button that has it.
3. `InputPollPad` copies the result to `gPad`. If no direction button is down, the left stick gives the directions.
4. The game mostly asks for an **action**, not a button: `InputActionHeld` (0x4F8440), `InputActionPushed` (0x4F8500), `InputActionLetGo` (0x4F84A0). `gInputActionMask` (0x107A1A0, 21 x u32) holds the button bits of each action. Many commands happen when the button is let go, not when it goes down.

**`gPad` (0x1236C30)**

| Offset | Type | Meaning |
|---|---|---|
| 0x00 | u32 | buttons held, bit n = button n (0 to 20) |
| 0x04 | u32 | buttons let go in this frame |
| 0x08 | u32 | buttons with key repeat |
| 0x0C | u32 | as 0x00, but the low 4 bits also come from the left stick |
| 0x10 | u32 | low 4 bits: new directions; the other bits: buttons let go |
| 0x14 | 4 x float | left stick: x, y (-1 to 1, right and down positive), strength 0 to 1, angle in radians |
| 0x24 | 4 x float | right stick, the same |

**The input object:** the pointer to it is at 0x6E8EA4 (`gInputDI`). +0x10 held, +0x18 let go, +0x34 gone down in this frame (the only place for this; `gPad` does not have it), +0x38 the eight stick bits (button 21 = bit 0 to button 28 = bit 7), +0x50 256 bytes, one per key code, 0x80 = down.

**The mouse:** `gInputMouse` (0x5FF268), the frame before in `gInputMouseOld` (0x5FF298). +0x08 and +0x0C movement, +0x10 wheel, +0x14 and +0x18 position in window pixels, +0x24, +0x28, +0x2C left, right and middle button. During play, left works like Action, right like Pose, middle like Item, and the wheel moves the cursor of the item belt.

## The 29 buttons

Keys: `gInputButtonKeys` (0x5FF2E0, 29 x i32). Gamepad: `gInputButtonPads` (0x5FF358, 29 x i32). The values are those in the exe. Pad "button 0" is the first one in DirectInput's count. "Action" is the number for `InputActionHeld` and the others, in control set 0.

| No. | Bit in `gPad` | Name | What it does | Key | Pad code | Action |
|---|---|---|---|---|---|---|
| 0 | 0x1 | Up | menus | 0xC8 Up | 0x2001 POV up | |
| 1 | 0x2 | Down | menus | 0xD0 Down | 0x2003 POV down | |
| 2 | 0x4 | Left | menus, item belt | 0xCB Left | 0x2004 POV left | 5 |
| 3 | 0x8 | Right | menus, item belt | 0xCD Right | 0x2002 POV right | 6 |
| 4 | 0x10 | Cancel | back; slower steps in Room 302 | 0x01 Escape | 0x3180 button 1 | 1 |
| 5 | 0x20 | Item | use the item chosen in the belt | 0x9D right Ctrl | 0x3380 button 3 | 11 |
| 6 | 0x40 | Action | act, attack | 0x39 Space | 0x3280 button 2 | 0, 14 |
| 7 | 0x80 | Map | map | 0x32 M | 0x3080 button 0 | 2 |
| 8 | 0x100 | Evade | dodge | 0x3A Caps Lock | 0x3A80 button 10 | 12 |
| 9 | 0x200 | SkipDemo | skip a scene; with the weapon raised: choose the target anew | 0x01 Escape | 0x3880 button 8 | 13 |
| 10 | 0x400 | Pause | pause menu | 0x01 Escape | 0x3880 button 8 | 3 |
| 11 | 0x800 | Iteminfo | item description | 0x14 T | 0x3980 button 9 | 4 |
| 12 | 0x1000 | MoveLeft | side step, dodge to this side, page before | 0x10 Q | 0x3680 button 6 | 7 |
| 13 | 0x2000 | RearCamera | camera behind the player; level view in Room 302 | 0x0F Tab | 0x3480 button 4 | 9, 15 |
| 14 | 0x4000 | MoveRight | side step, dodge to this side, next page | 0x12 E | 0x3780 button 7 | 8 |
| 15 | 0x8000 | Pose | raise the weapon | 0x30 B | 0x3580 button 5 | 10 |
| 16 | 0x10000 | Run | run (or walk, by the option); with the weapon raised: dodge | 0x2A left Shift | 0x3180 button 1 | 16 |
| 17 | 0x20000 | Enter | confirm in menus | 0x1C Enter | 0x3280 button 2 | 17 |
| 18 | 0x40000 | ScrapBook | scrapbook | 0x16 U | 0x3B80 button 11 | 18 |
| 19 | 0x80000 | (no name) | no use found | 0x3F F5 | 0 (none) | 19 |
| 20 | 0x100000 | (no name) | no use found | 0x43 F9 | 0 (none) | 20 |
| 21 | - | TurnRight | left stick right | 0x20 D | 0x0003 X + | |
| 22 | - | TurnLeft | left stick left | 0x1E A | 0x0001 X - | |
| 23 | - | MoveForward | left stick up | 0x11 W | 0x0401 Y - | |
| 24 | - | MoveBackward | left stick down | 0x1F S | 0x0403 Y + | |
| 25 | - | CameraRight | right stick right | 0x26 L | 0x1403 Rx + | |
| 26 | - | CameraLeft | right stick left | 0x24 J | 0x1401 Rx - | |
| 27 | - | CameraUp | right stick up | 0x17 I | 0x0801 Ry - | |
| 28 | - | CameraDown | right stick down | 0x25 K | 0x0803 Ry + | |

- **Key codes** are the DirectInput codes (`DIK_...`), not Windows virtual keys.
- **Pad codes:** 0x2001 to 0x2004 = POV up, right, down, left; 0x3080 + 0x100 x n = button n; the axes as in the table. An axis counts as a button beyond 300 of 1000, so **a stick is either centred or fully out**. The Z and Rz axes are not read.
- **Control sets:** byte 0x0F of the options chooses one of three sets of 21 action masks. Set 1 exchanges Cancel and Item, set 2 exchanges Action and Cancel. The 29 buttons stay the same.

## `drc.dll` and `input.ini`

Both stand in the folder of the exe. `input.ini` is plain text with two lines per name, 27 names (all but buttons 19 and 20), numbers in hex, 0 = nothing:

```
KB_Action=0x39
Pad_Action=0x3080
```

**What the exe does**

- `InputLoadPamTable` (0x406340) loads `drc.dll`, calls its export `GetPAM`, writes the answer into the two tables and unloads the dll. This happens when the input devices are made at the start, and through `InputReloadPamTable` (0x406910) each time the button menu is left.
- The call is `int GetPAM(int *pairs, int count, const char **names)`, cdecl. `pairs` has room for 27 pairs of key code and pad code, `count` is 54, `names` is the list `gInputPamNames` (0x5FF3D0). A result of 0 or more means success.
- **Without the dll**, without the export or with a negative result (also when `input.ini` is missing) there is no message: the values in the exe stay. Without the dll the button menu always opens with the built-in layout; it still writes `input.ini`, but the changes have no effect in play.
- `InputSaveConfig` (0x406090) writes `input.ini` anew, all 54 lines, and first removes a write protection if it has to. The exe never reads the file.
- `InputLoadConfig` (0x405F00) gets the layout for the button menu: first the built-in one of `InputSetDefaultConfig` (0x405C00), then what `GetPAM` answers.

**What only the dll does:** it reads `input.ini` and turns names into codes. A number must begin with `0x`; any other text is looked up in its list of key names (`Space`, `LShift`, `NumPad0` ...), so by its code `KB_Action=Space` works too (not tried). A name whose line is missing gets 0, so it has no key. When `input.ini` is missing, `GetPAM` returns a negative value and the values in the exe stay. `SH4Config.exe` contains the names of the buttons, `input.ini` and the pattern of its lines, so it probably writes the file as well.

**The button menu** (`MenuButtonConfigInput`, 0x517E60) takes no F1 to F12, no Delete and no point of the number pad. A new key is taken away from the other names, except for these, which may share one: Enter with Action; Cancel, SkipDemo and Pause with each other; Cancel with Run. The row "default" has its own copy of the layout, inside `InputSetDefaultConfig`. `MenuButtonConfigFinish` (0x518680) saves on every exit, also when the changes are given up.

**The GOG version** has its own `dinput8.dll` ("GOG.com Input wrapper") with `goginput.ini` between the game and the gamepad. It can give the buttons of a pad other numbers before the game sees them, and has the switches `vibration`, `hotplug` and `keyboardandmouse`. The `input.ini` that was read has the keys of the table above, but other pad buttons: Action and Enter 0, Item 2, ScrapBook 3, MoveLeft 4, MoveRight 5, RearCamera 6, Pose 7, Map 11.

## Change a key for good

- **Edit `input.ini`** while the game is closed, with a code from the list the menu knows (`gInputKeyCodes`, 0x5FF4B0, 144 x i32; pads `gInputPadCodes`, 0x5FF6F0, 45 x i32). The button menu cannot set F1 to F12, Delete and the point of the number pad, but here they can be set. The menu knows them and writes them back.
- **Changing the tables in the exe** works only for buttons 19 and 20, or as long as `drc.dll` or `input.ini` is missing. Otherwise the values from the dll are written over them at the start. Leaving the button menu creates `input.ini`.
- **Changing the tables in memory** works at once, until the button menu is left. The menu does not show it.
- **Another default:** change the values inside `InputSetDefaultConfig` too, or the row "default" brings back the old ones. They are numbers inside the instructions, in the order of `input.ini` (MoveForward first), not in the order of the table above, and each must be in the menu's code lists. Some share one instruction and can only be changed together: the key of Cancel, SkipDemo and Pause, and the pad buttons of Enter and Action, of Cancel and Run, and of SkipDemo and Pause. To separate them, replace the function.

## Read or press a button from your own code

- **Read:** `gPad` after `InputPollPad` has returned, or call `InputActionHeld(0, action)`. The second one follows the control set and says 0 for actions 2, 4, 7 to 12 and 14 while the player has no control, is dead or leaves the world.
- **A key of your own:** look at the byte of the key code at input object + 0x50. No button is needed. Buttons 19 and 20 (F5 and F9) are also free as far as the code shows.
- **Press an action:** `InputOverrideSetAction` (0x4F82D0), once for each frame. From the next `InputOverrideLatch` (0x4F83C0) on, for one game frame, this action counts as pushed, held and let go at the same time; the real buttons and sticks are ignored, the mouse is not. Only one action per frame, and an action that is blocked at the moment stays blocked. The latch runs only during play, not in the title menu. Code that reads the button bits directly does not see it: the belt, directions in menus, ScrapBook (action 18), the dodge to a side, choosing the target anew and the slow steps in Room 302.
- **Turn the view:** `InputOverrideSetRightStick` (0x4F8300), x and y from -1 to 1, right and down positive (the reverse option of the player turns y around), once for each frame. While it is used, the real buttons and the left stick are ignored too, even with 0, 0, so the player cannot walk. To keep them, write to the right stick in `gPad` (+0x24, +0x28) after `InputPollPad` instead.
- **Press a raw button:** after `InputPollPad`, add the bits to `gPad` + 0x00 (held) and, in the frame of letting go, to + 0x04. The menus need more: add held bits to + 0x0C too, and to + 0x10 new directions (low 4 bits) or buttons let go (the other bits). The next poll writes the fields anew. `InputActionPushed` does not see this, it asks the input object (+0x34).

## Careful

- **Window focus:** the exe opens keyboard and mouse as "foreground, not exclusive" and the gamepad as "foreground, exclusive". By the rules of DirectInput the game then gets input only with its window in front, and no other program can have the pad exclusively at the same time. Whether GOG's `dinput8.dll` keeps to this for the gamepad was not checked. In full screen the game minimizes itself when it loses the focus, and a minimized game does not poll at all.
- **The Windows key is off** while the game holds the keyboard (part of the mode it asks for).
- **Only one gamepad:** the exe takes the first that DirectInput names and looks for it once at the start. GOG's `dinput8.dll` has a switch `hotplug`, so a pad plugged in later may work there; this was not tried.
- **Vibration** is one effect of fixed strength, on or off. `InputRumblePlay` (0x4F7FE0) takes a number 0 to 9; strength and motor are lost on the way in `SystemPadMotorOn` (0x553CB0). The option "vibration" (byte 0x0B) switches it off.
- **Vibration can be lost:** when reading the keys fails (which may happen when the focus goes, not tried), `InputDI::Reset` (0x4062B0) also clears the pointer to the effect (+0x290). Nothing makes it again before the next start.
- **Changing a table while the key is down** leaves the button pressed, because letting go looks up the new code.
- **Two inputs on one button:** the press ends for one frame when you let go of one input while the other is a held key that was read before it. The keys are read in the order of their codes, then the POV, the sticks and the pad buttons. If the held one is read later (a pad button, the POV, or a key with a higher code), it sets the bit again in the same poll and the game notices nothing. A held stick sets it again only when its value changes a little.
- **ScrapBook needs a key:** `MenuButtonConfigScrapBookKey` (0x5188E0) does not check for "nothing" and then reads in front of its list. Do not set `KB_ScrapBook` to 0 and do not leave its line out. The button menu can cause it too: giving the key of ScrapBook to another name leaves ScrapBook without one.

## Functions for breakpoints

| Address | Name | When |
|---|---|---|
| 0x554390 | `InputPollPad` | once per frame |
| 0x4074C0 | `InputDI::Poll` | the same, reads the devices |
| 0x406FF0 | `InputDI::KeyEvent` | each frame for every key that is down, and once when it is let go |
| 0x406C50 | `InputDI::PadEvent` | each frame for every pad button that is down, and once when it is let go; a held POV direction: let go and pressed in every frame; a stick: only when its value changes |
| 0x406340 | `InputLoadPamTable` | start, button menu left |
| 0x405F00 | `InputLoadConfig` | button menu opened; also when a text shows the scrapbook key |
| 0x406090 | `InputSaveConfig` | button menu left |
| 0x4070A0 | `InputGetPressedKeyIndex` | the button menu waits for a key; also in the save menu |
| 0x4F8440 | `InputActionHeld` | the game asks for an action |
| 0x4F84A0 | `InputActionLetGo` | the same, for "let go" |
| 0x517A90 | `MenuButtonConfigApplySet` | a control set is put in force |
| 0x406BD0 | `InputForceOn` | vibration on |

**Checked:** the code of the functions above; the two tables in the exe; one `input.ini`; the code of `GetPAM` in `drc.dll`; the exported names and readable texts of `drc.dll`, `dinput8.dll` and `SH4Config.exe`. Nothing was tried in the game.
