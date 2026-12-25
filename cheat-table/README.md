# Cheat table for Silent Hill 4: The Room (PC, GOG version)

A table for [Cheat Engine](https://www.cheatengine.org) 7.7. It needs no add-ons. Older versions were not tried.

## Start

1. Open `Silent Hill 4.CT` in Cheat Engine. If it asks to run the Lua script, click Yes.
2. Start the game, before or after. The table finds it by itself; the first line says when it is ready.
3. Tick a box, or double-click a number and type a new one. Click a line once: the second line explains it.
4. A line whose name ends in "..." opens a window: tick its box. In the group "Picture and sound", **"Sounds..."** lists every sound; pick one and press "Play" or "Stop". In the group "Story", **"Story flags..."** lists what has happened in the story; pick a line, read what it does and press "Switch on or off". It reaches your save only when you save in the game.

Only the GOG version is supported. With any other version the table says so and changes nothing.

## What is in it

| Group | Lines |
|---|---|
| Henry | health, no damage, damage taken and dealt, instant charge attack, speed, size, attack speed, play the whole game as a monster or a ghost, play Eileen or Cynthia, another being at every door, invisible Henry, slippery floor |
| Items | belt and storage box from anywhere (amounts up to 99, move, remove for good), give an item, nobody steals, bigger pickups, guns that keep firing, rapid fire, endless Swords of Obedience, endless ammunition, healing and candles, unbreakable weapons, magazine sizes |
| Eileen and Cynthia | let the real Eileen or Cynthia appear next to Henry and disappear again; where Eileen is, her health, curse, weapon, always follows |
| Copies behind Henry | up to four Eileens and Cynthias who walk along, their outfits, shadow people |
| Enemies | a window with every enemy in the room (defeat, knock down, pin, freeze, speed, size, fetch, remove, bring back), new enemy from anywhere in the game, arena with rounds, ambushes, defeat all, size of all, ignore Henry, hurt each other, health factor, stand still |
| Travel | go to a room by name, save a spot and return, walk through walls, fly |
| Randomizer | one seed for all: items, extra finds, weapons, key items, hall doors, all open doors, extra enemies (none to three in a room), sounds, music, fog, one surprise in every room; a line that says what it does where you are, and a list of where everything is |
| Story | 571 story flags by name or number, each with what it stands for, difficulty, ending, endings seen, results screen, unlocks, skip every movie |
| Picture and sound | a list of every sound of the game to play and stop, shoulder camera, first person, free camera, no zoom while running, no scripted angles, upside down, width of view, distance, freeze, film grain, fog, bars, brightness, game speed |
| Table and window | the game stays on the screen and keeps its sound while you use another window (on by itself), reset everything |

The menu "Silent Hill 4" keeps what is on now for every start, copies your save, resets everything and changes the language. "Compact Mode" hides the scan part of Cheat Engine and shows only the table.

## Play as someone else

"Play as..." lets you be nearly every enemy and ghost of the game, or Eileen or Cynthia, with its own walk, sounds, attacks, strength and weaknesses. Henry stays out of sight with you and cannot be hurt.

| | Xbox controller | Keyboard and mouse |
|---|---|---|
| Attacks 1, 2, 3 | A, X, Y | Space, E, Q (or the mouse buttons) |
| Attacks 4, 5, 6 | hold LB + A, X, Y | hold Left Ctrl + Space, E, Q |
| Another way of moving, or another weapon | press the left stick, or RB + X | Z |
| Run | B | Left Shift |
| Ghosts: fly up, down | RT, LT | R, F |
| Ghosts: through a wall, into another room | RB + A, RB + Y | X, C |
| Eileen: possessed (hold), change her curse | RT, RB + Y | R, C |
| Henry again | LB + RB + B | Backspace |

- Eileen and Cynthia must be with Henry first: use "Eileen: appear next to Henry" or "Cynthia: appear next to Henry" where the story does not have them.
- "Its buttons..." names every attack of the being you play. Button A opens the door or takes the thing you stand at and strikes when there is none. A spot that only shows a text does not stop your blow: Henry reads those.
- Hold the button for a grab or for the hair of Cynthia Velasquez: it reaches out, takes the enemy by the neck and lifts it. Ghosts lift small enemies such as dogs up into their hands.
- At 0 health a ghost lies on the ground for 5 seconds; then any attack button gets it up with half its health. With any other being you are Henry again.
- "Go through a wall" takes you to a wall near another enemy if there is one. The way into another room can skip parts of the story: the table says so once and copies your save.
- Its blows hit three times as hard as in the game, so that fights do not take forever. A line sets this from 1 (as in the game) to 10.
- Eileen has all five of her weapons with her (handbag, stick, riding crop, chain, submachine gun); Henry's belt and box stay as they are. Afterwards she holds again what she had before.
- Eileen floats while you hold the button, and her nearness hurts every enemy, more the more she is cursed.

## Good to know

- **Back up your save before you jump between rooms or change story flags.** Skipping ahead can block the story. The table copies the save by itself before the first story flag is changed. The copy lies next to the original in the folder `save` of the game; to use it, close the game and rename it to `sh4.sav`.
- "Reset everything" puts back all that the table changed, also difficulty, results, unlocks and story flags. Health, items and places stay as they are, and the fog returns in the next room.
- Closing Cheat Engine also switches the cheats off. Story flags, difficulty, results and unlocks then stay, so that you can save them.
- If a mod already uses a place in the game, the table leaves it alone and says so. The same when a mod changes a place later. A mod that has its own player figure, such as Playable Eileen, uses the places for "Henry's size" and "Play as...".
- The table is one text file without a program in it. For "Play as...", new enemies and the shoulder camera it holds a piece of machine code: we wrote it ourselves in C for this table, and it contains nothing of the game. It is put into the running game only when you use one of these, and never into the files of the game.
- Room names are partly the game's own words, partly our description.

- **Removing an item for good can block the story**, a key above all. The table asks first and copies your save.
- With more than 100 things of one kind that a Gum Head can steal, the game can crash without this table. The belt window warns you; store some before you save.
- **Randomizer:** the same seed always gives the same game. You can tick it at any time, also in a loaded game: it begins in the next room you enter, and the line "Now:" says what is changed there. The seed and your ticks are kept, so it is on again the next time you play, until you untick it or use "Reset everything". Room 302 stays as it is. Items change places over all worlds, key items only within one world and only to where you can get before you need them. The first half of the game has few items to shuffle (3 to 5 places in a world), and key items begin in the second half; "Extra finds" lays healing or bullets in some more rooms of the first half. Each of them can be taken once in a save; the save then holds the item and one mark "taken" that the game itself never looks at, so it also works without the table. "Shuffle all open doors" can put you where a scene does not expect you; the table asks first and copies your save, and "Go to a room" gets you out. The enemies that the game itself places are not exchanged: "Extra enemies: how many" sets how many more come, up to three in a room.
- **New enemies** are gone when you leave the room and are not in your save. Before the first person of the story (Cynthia, Jasper, Andrew, Richard, Walter) comes, the table copies your save. A Wall Man comes out of the nearest wall; a wheelchair needs some level floor to roll on. "No space": load your save once, then there is room for more.
- **Shoulder camera:** walls, fences, trees and other things between the camera and you fade around you, and a wall behind you no longer pushes the camera into your neck. The view opens wide as soon as something blocks it, and closes when you are in plain sight. "Shoulder camera: size of the opening" sets how wide; "see through what is in the way" = no brings the old way back.
- **The game stays on the screen and keeps its sound** when you switch to another window (Alt+Tab): these two lines are the only ones that are ticked by themselves, as soon as the table has found the game. Untick them and they stay off, also the next time. The game goes on meanwhile, so pause it first if there are enemies. If a sound that was already running stays silent, go through a door once.
- Up to four people can walk behind Henry. They are copies that only walk along: they do not fight and nobody can hurt them.
- The game has room for only one real Eileen or Cynthia at a time. They can appear in every world but Room 302 and the last one. Where the story does not have them, they are guests: they leave when Henry goes home to Room 302, so that no save depends on this table.
- Henry's size changes only the look: reach, doors and cutscenes stay as they are. The size of an enemy also changes its reach, its speed and the space it takes up.
- While you play someone else, it just stands there at ladders, holes and puzzles while Henry does the work.

## Another language

Copy `languages/en.txt`, name the copy by its language (`de.txt`, `fr.txt`), translate the right side of each line and change the line `language = English`. Then pick it in the menu. Missing lines stay English.

## Tried

Tried in the game (December 2026, GOG version without mods, Cheat Engine 7.7). "First" to "fourth" are the versions of this table.

**Story flags and sounds (25 December):**

- **Sounds:** all 489 that the table can play were started once in the running game, and each was heard (measured at the game's sound output). Stop, a door, the game's menu, a cutscene, closing the window, "Reset everything", closing Cheat Engine and a crash of it were tried while a sound played: the sounds of the place came back each time. After a crash the sound goes on until the next door. A second piece of music begins when the one before has faded out, up to two seconds later. The cutscene was only the game's own cutscene mode, not a scene of the story.
- **Story flags:** the list, the search, the groups, the explanations, and one harmless flag switched off and on. What each of the 571 flags does was read from the game's code, not tried.
- **Found and fixed on the way:** when one list window was closed, another open one could lose all its lines (all versions had this).

**Fourth version:**

- **Play as..., made anew:** every kind of enemy, all ghosts with a name, Eileen and Cynthia were played, their attacks filmed from the side on small and tall enemies: hair of Cynthia Velasquez, grabs, swings, shots, flight, walls, another room, death and getting up again. Pause and map in the middle of an attack, taking over while another one is played, closing Cheat Engine by force: Henry comes back unharmed. A few rare moves (the cold touch of Steve Garland, some grabs of Eric Walsh and Toby Archbolt, Richard's jumps through the air) were tried only outside the game, in a test with its code.
- **Eileen played:** each of her weapons (all five at hand in three worlds, Henry's belt and box unchanged), the floating attack, all curse levels, back to Henry.
- **Shoulder camera that sees through things:** walls, railings, a fence in the forest and narrow passages, walking, turning, looking steeply up and down, with Henry and with beings of every size, at 30 pictures a second as before.
- **Randomizer on a loaded game:** begins in the next room, also in the middle of a game.
- **Someone who only plays** used this version for an evening, also as Eileen, and found no fault.
- **Window and sound in the background:** SH4 Refined does the same with the same bytes. The table now leaves these alone when it closes, also after a crash of Cheat Engine. This was tried with Refined's bytes in the game without mods, not with Refined itself.
- Not tried: a whole game as someone else; ladders, holes and puzzles meanwhile; this version with other mods.

**Third version:**

- **Play as... (since rebuilt):** Twin Victim, dogs, Hummer, both Gum Heads, Bald victim, victims' ghosts, Victim 13, Jasper, Richard, Patient, Walter, wheelchair and Cynthia's ghost walk and were looked at. All that have an attack hurt a dog, except Cynthia's ghost, whose attack was not tried. Real doors, jumps to other worlds, Room 302, cutscenes, Henry's death, and closing Cheat Engine in the middle: all work. Andrew, ladders, holes and puzzles were not tried.
- **Eileen and Cynthia played:** the camera now travels with them.
- **New enemy:** every kind without a warning was made in up to seven rooms of five worlds, several at once. Of those with a warning only a few were tried.
- **Arena and ambush:** first round, its end at a door, one ambush. Later rounds were not played.
- **Randomizer:** items and two key items were found in their new places and taken; eleven shuffled doors there and back; extra enemies, sounds, music, fog and surprises in eleven rooms with two seeds. Nobody has played a whole game with it.
- **Cameras, invisible Henry, slippery floor, upside down:** each looked at in one or two rooms. The mouse was not tried.
- **Window and sound without focus:** in a window; not in full screen.
- With other mods the third version was not tried.

**First and second version:**

- **Belt and Storage Box (second):** amounts from 1 to 99, moving to the box and back, one or all, "Remove for good" with its question and copy of the save, stolen and broken items out of a stack, "Nobody steals", bigger pickups, continuous and rapid fire.
- **Henry (second):** size from 0.3 to 3, attack speed.
- **Enemies in this room (second):** every action, and every kind of enemy that could be found. "Enemies hurt each other" was seen with Twin Victims: five hits in half a minute, none with the line off.
- **Play as someone else (second, since rebuilt):** Eileen, dog, Gum Head, Twin Victim, Hummer, Patient, the victims' ghosts, Richard, Walter and the wheelchair walk, and most of them attack. Blows of the ghosts, Walter and the Hummer were never seen to hit another enemy. Andrew was not found in any room.
- **Eileen and Cynthia (second):** up to four copies in both outfits, shadow people. The real Eileen and the real Cynthia: appear, follow through doors and into other worlds, disappear, and leave by themselves in Room 302. Long play with a guest, and copies in cutscenes, were not tried.
- **Enemies ignore Henry (second):** a quarter of a minute next to dogs, Hummers, Gum Heads, Patients and victims' ghosts: no harm with the line on, bites and blows with it off.
- **Skip every movie (second):** tested only by asking the game whether it allows it, not with an ending movie.
- **Henry, Items, Enemies (first):** every line. Four of them were only written and read back, without looking at the effect: highest health, revolver and silver bullet load, kind of bullets.
- **Eileen (first):** every line.
- **Travel (first):** 211 of 212 rooms were loaded once, and the last arena later. Five of them play a scene that at once takes Henry elsewhere. Playing on for long after a jump was not tried.
- **Story (first):** every line was written, read back and reset. The four endings were tested only by asking the game which one it would choose, not by finishing it. Outfits, extra weapons and the results screen were not looked at.
- **Camera, picture and menu:** every line, with a small German file as second language.
- **Putting everything back:** with nearly every box on at once, "Everything back to normal", closing Cheat Engine, and starting it again after a crash each left the game's code exactly as it was.

**With mods:** the first two versions were tried with SH4 Refined and Playable Eileen. These boxes then stay off, because a mod already uses their place: "Room 302 does not hurt", "Instant charge attack", "Endless ammunition", "Endless Holy Candles", "Eileen takes no damage" and "No black bars in cutscenes". With Playable Eileen also "Henry's size" and "Play as...".

**Two crashes found and fixed:** in rooms with shadows (an option of the game) a second Eileen ended the game, because of a wrong number in the game's own file of her shadow; the table mends it in memory. And a jump to another world could end the game while loud music played. The table now stops the music first. This is probably also why the game once closed by itself during the tests of the first version. Save before you travel all the same.
