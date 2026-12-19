# Changelog

All notable changes to RetroPixels. Newest first.

## [2.49.0] - 2026-12-19

- **1 now saves a state and Q loads it** (to and from the chosen slot), as well as F2 / F4. The Game menu, Keys and shortcuts (F1), the Save states window and the messages show the new keys.
- So that no game swallows them, the default keyboard controls that used 1 or Q moved one key over: L / R is now **W / E** on the SNES, GBA, N64 and Wii U (was Q / W); the Genesis's X / Y / Z are **W / E / R** (was Q / W / E); the Atari 2600 and 7800 difficulty switches are **2 / 3** and the 2600's Colour / B&W is **4** (was 1 / 2 / 3); Wii U ZL / ZR are **2 / 3** (was 1 / 2); arcade Start is **Enter** (was 1 or Enter). Controls you changed yourself are kept, but 1 and Q always save and load while a game is running. The Xbox controller is unchanged. GameCube / Wii, Wii U (PixelU), DS / 3DS (PixelDS) and MAME windows keep their own keys.
- A new test makes sure no system's default controls use 1 or Q.

## [2.48.0] - 2026-12-17

- New: **load a save state file into one of the four slots**. **Game > Import state file into slot > Into slot 1–4**, or **Import file to this slot…** under any slot in the Save states window (F6), picks a `.state` file (one you exported, or one from a friend for the same game), loads it straight away and keeps it in that slot. That slot becomes the one F2 / F4 use, so F4 brings the state back any time, and the slot gets its picture as soon as the game draws a frame. If the slot already holds a state, RetroPixels asks before replacing it, and a file that isn't a save state for this system is refused without touching the slot. Ctrl+Z undoes the load. The plain **Import state file…** still loads a file without keeping it. A new test checks the slot, its picture, F4 and that a refused file leaves the slot alone.

## [2.47.0] - 2026-11-16

- New: **GameCube / Wii > Map controller buttons…**, a button mapping window of RetroPixels' own that replaces the one that went away with PixelU-Wii's Qt window in 2.46.0. No more editing GCPadNew.ini or WiimoteNew.ini by hand.
  - Pick **GameCube controller 1–4** or **Wii Remote 1–4**, what is plugged in (a standard controller, nothing, or the GameCube controller adapter for Wii U; an emulated Wii Remote or nothing) and, for a Wii Remote, its **Nunchuk** or **Classic Controller**.
  - **Play it with** an Xbox controller (1–4) or the **keyboard and mouse**. Switching between them fills in a ready-made layout for that device: the Xbox layout RetroPixels already sets up, or a keyboard one (the mouse points the Wii Remote).
  - Every button, stick direction, trigger, the Wii Remote's pointer, shake, tilt and swing, and rumble is listed with what works it, in plain words ("LT", "Left stick up", "Space"). Pick one, click **Press to set** (or double-click it) and press the button, move the stick or press the key (on the keyboard and mouse, clicking a mouse button works too); the next button is picked for you. Esc cancels. A key can work a button of a controller set to an Xbox controller, and the other way round.
  - The **Mapped to** box shows the engine's own wording and can be typed in, for things like `` `Button A`|`Button B` `` (either one).
  - **Default layout** and **Clear all**; **Save** writes only the buttons the window shows, so dead zones and other settings in those files stay as they were, and the first change still keeps a copy of the original file. PixelU-Wii must be closed to save, as for PixelU settings.
- Controller layout now points to the new window instead of the .ini files.

## [2.46.1] - 2026-11-16

- Fixed: the download's notes for PixelU (the Wii U engine) still called it "based on Cemu" and came with the Mozilla Public License text. They now say it is RetroPixels' own code and list the third-party pictures, fonts and code it uses (THIRD_PARTY.md).

## [2.46.0] - 2026-11-16

- **Everything in RetroPixels apart from MAME is now RetroPixels' own code.** The last pieces that came from other projects have been rewritten or removed:
  - **Sega Model 3**: the sound chips (SCSP), the music board and its MPEG decoder are new code. They used to follow Supermodel's GPL code and minimp3. On Star Wars Trilogy the new sound chip matches the old one's loudness, and its volume envelopes track it at 0.99 or better; the music plays as before.
  - **GBA and SNES**: the math helpers that came from Sun's fdlibm now use Go's own math.
  - **Wii U (the Go emulator in `wiiu/`)**: the 19 files rewritten from Cemu's code are now RetroPixels' own; a Wii U homebrew test gives identical pictures and sound.
  - **PixelU (Wii U engine)**: its XML reader, MD5, hash maps, date and number parsing and G.721 sound encoder are now RetroPixels' own code instead of small bundled libraries.
  - **PixelU-Wii (GameCube / Wii engine)**: LZO, the FreeSurround surround decoder, FFmpeg, libusb, the Bochs disassembler, the OpenAL headers and Qt are gone. Our own code now does save-state and netplay compression, Dolby Pro Logic II surround, frame dumps (Motion JPEG AVI; RetroPixels re-encodes recordings as before) and the GameCube controller adapter for Wii U. Dolphin's per-game settings, translations and free DSP ROMs are no longer shipped.
- **PixelU-Wii has its own game window.** The Qt menus and dialogs are replaced by a plain window of RetroPixels' own that RetroPixels docks, as before. Hotkeys keep working (Esc stops, Alt+Enter or F11 for fullscreen, F1 / Shift+F1 load and save states, plus pause, reset, screenshots, volume, speed and resolution keys from Hotkeys.ini).
- New: **GameCube / Wii > Install a WiiWare game or add-on (WAD)…**, and opening a WiiWare add-on now offers to install it. This replaces PixelU-Wii's Tools > Install WAD.
- No longer available, because they lived in PixelU-Wii's Qt window: its per-button controller mapping screen (edit GCPadNew.ini / WiimoteNew.ini in its settings folder instead), cheat and memory card managers, per-game properties, NAND tools, netplay, the debugger and its translations (English only). Real Wii Remote Bluetooth and USB passthrough are removed; the GameCube controller adapter for Wii U still works, through RetroPixels' own USB code (not yet tested on hardware). Games that needed Dolphin's built-in per-game fixes may need them set by hand.
- The README's Legal section, the download's notes and PixelU-Wii's COPYING now say who owns what: MAME stays GPL and ships as its own program; everything else is RetroPixels' own code plus permissively licensed libraries, fonts and data.
- PixelU-Wii now also prints every warning and error to standard error, so they can be logged as well as shown in a message box.
- Also fixed: the PixelU and PixelU-Wii test builds (a missing XML function and the version lookup that broke when main.go went away in 2.42.0).

## [2.45.0] - 2026-11-15

- New: **choose where saves go**. **File > Change saves folder…** puts battery saves and save states (all four slots and their pictures) in any folder you pick, such as another drive or a cloud-synced folder, instead of `%APPDATA%\RetroPixels Native\saves`. If you already have saves, RetroPixels offers to copy them to the new folder: the originals stay where they were, and a save already in the new folder is never replaced. **File > Use the default saves folder** goes back. The choice is kept in settings.json (`savesFolder`); leave it alone and nothing changes. Open saves folder, Import state file and Help > About follow the chosen folder. GameCube / Wii, Wii U, 3DS / DS and MAME keep their own saves in their own folders, as before. New tests check the paths, the setting and the copy.

## [2.44.0] - 2026-11-15

- Fixed: a bright line down the left edge of the picture in NES games, reported in **Super Mario Bros. 3** (a sky blue strip, 8 pixels wide, that ran right down through the black status bar). Many NES games, SMB3 among them, tell the console to hide the leftmost 8 pixels of the background because their scrolling leaves junk there; the console then fills that column with the backdrop colour, which a TV's overscan hides off the edge of the screen. RetroPixels showed the whole picture, so the column showed. It is now black, like the border round the picture; sprites the game draws there still show, and games that use the full width are unchanged. Also in VS. System arcade games, which use the same picture chip. A new test checks the column.

## [2.43.0] - 2026-11-13

- New: **walkthrough mode**, starting with **Metroid** (NES). Press **F8** (or Game > Walkthrough arrow) and a panel at the bottom of the picture names your next goal ("GET THE MORPH BALL", "GET MISSILES", ... "DEFEAT KRAID", "DESTROY MOTHER BRAIN") with a yellow arrow pointing the way. RetroPixels reads where Samus is (area, room, position), what she has (Morph Ball, bombs, beams, suits, missiles) and which bosses are beaten straight from the game's memory while you play, so the goal moves on by itself as you pick things up, in any order. Between rooms the arrow follows a route worked out from the game's own map and door data (corridors left and right, shafts up and down, through doors); in the goal's room it points at the item itself; in another area it leads you to the right elevator and tells you to ride it. The game itself is not changed, and recordings and screenshots stay as the game drew them. F8 again turns it off; the choice is remembered. Opening Metroid with the arrow off shows a reminder that it's there. Checked by playing the real cartridge: a test player that does nothing but follow the arrow walks from the start to the Morph Ball, and the arrow then turns towards the missiles.

## [2.42.0] - 2026-11-11

- RetroPixels is now one program: **RetroPixels-Native.exe**. RetroPixels.exe (the app in a built-in web browser) is removed, with its code, its web page and the Linux test build that was made from it. The download is RetroPixels-Native-2.42.0.zip. RetroPixels Native already plays every system RetroPixels.exe played, and its settings and saves are untouched.
- RetroPixels Native looks like RetroPixels.exe did. The start screen has the same header and the same tabs: **Classic consoles** (the twelve system cards, the drop target, recent games and the live controller check), **GameCube**, **Wii**, **Wii U**, **3DS / DS** and **Arcade (MAME)** as grids of your games with their box art (or coloured initials), each with Add games folder, Find games again and A to Z / recently played, and **Recordings**. Click a game to play it, or use the arrow keys / D-pad and Enter / A; Ctrl+Tab or LB / RB change tabs; the mouse wheel scrolls. Clicking a system card opens a game for that system (for the Genesis and the Ataris it also says which system .bin files are for, as in RetroPixels.exe).
- The Wii U and 3DS / DS tabs are new in RetroPixels Native: add your games folders there and your games are listed, as RetroPixels.exe's tabs did.
- A dark title bar, dark menus and a dark menu bar, in RetroPixels' colours. The window opens bigger on the start screen so the tabs and libraries have room. The program calls itself RetroPixels everywhere (title bar, messages, About).

## [2.41.3] - 2026-11-11

- Fixed: a game could freeze mid-play (reported in Super Mario Bros. / Duck Hunt in RetroPixels Native) while "Record games automatically" was on. RetroPixels Native's recording handed each picture to ffmpeg and waited when ffmpeg was more than three seconds behind (a busy PC, a slow encoder or a graphics driver hiccup), so the game stopped for as long as ffmpeg was stuck. Now the game never waits: while ffmpeg catches up, those moments are left out of the video along with their sound, so picture and sound stay together. If ffmpeg stops responding, the recording is ended after two minutes instead of waiting for ever. Super Mario Bros. / Duck Hunt itself played 20 minutes of running, jumping, saving and loading states without a freeze.
- RetroPixels.exe: a recording is now saved to the recordings folder a second at a time while you play, instead of being kept in memory until the game ends, which made long games slow down and could freeze them.

## [2.41.2] - 2026-11-09

- Fixed: the punch button did nothing in Popeye and Kangaroo, in both programs. Their "Punch" control had no default key or controller button, so pressing A / Z sent nothing to the game. Punch is now A or X on the controller and Z or A on the keyboard (change it under "Punch" in Controls). Checked with Popeye: Popeye punches with keyboard Z, controller A and controller X. A new test makes sure every arcade game's controls have a default key in both programs.

## [2.41.1] - 2026-11-08

- Fixed: in Turtles in Time (and any game), pushing the controller's stick hard left then right could throw the game back to its intro in a jump cut. A hard flick often clicks the stick by accident, and the left-stick click is Load state, so it loaded the state saved earlier (and a right-stick click could save over one). The game itself was fine: played for over 12,000 frames of left / right mashing (with both pressed at once too), TMNT, Turtles in Time and The Simpsons never reset. Now, in both programs, a stick click only saves or loads when it is held for about a third of a second with the stick in the middle; a quick click, or a click while moving, does nothing. X-Men and every other game get the same fix.
- TMNT, Turtles in Time and The Simpsons: X on the controller (A on the keyboard) attacks too, as A does, in both programs. It's "Button 3" in Controls if you want it on something else.

## [2.41.0] - 2026-11-08

- X-Men (Konami, 1992) plays on RetroPixels' own emulation in both programs, without MAME: the 4-player sets (xmen, xmenu, xmenua, xmenj, xmenja, xmena, xmenaa) and the 2-player ones (xmen2pe, xmen2pu, xmen2pj, xmen2pa). New: RetroPixels' own K054539 sound chip. Played side by side with MAME 0.264 with the same controls, 15,000 frames (boot, ROM check, attract and play) match MAME pixel for pixel, and the music and effects match MAME's.
- X-Men has "Choose your player" in both programs (it's a 4-player cabinet; you then pick Cyclops, Colossus, Wolverine, Storm, Nightcrawler or Dazzler in the game). Started from the Arcade (MAME) list it plays in RetroPixels' own emulation too. Attack = A / Z, Jump = B / X, Mutant power = X / A.
- A set without the EEPROM file (xmen_ubb.nv and so on) sets its EEPROM up by itself on the first start ("EEPROM INITIALIZE COMPLETE"), then plays.

## [2.40.2] - 2026-11-08

- RetroPixels Native: a "Choose your player" window when a 3- or 4-player arcade game starts (TMNT, Turtles in Time, The Simpsons, Double Dragon 3), with a tile per character, like RetroPixels.exe's buttons. Click a tile, press 1-4, or use the arrows / D-pad and Enter / A.
- Both programs: these games started from the Arcade (MAME) list now play in RetroPixels' own emulation, which has the player choice; in MAME there was no way to choose. Other games in the list still play in MAME.

## [2.40.1] - 2026-11-07

- RetroPixels.exe gets 2.39.1's player switching too: F7 / Shift+F7 and a flick of the controller's right stick up go round the players in 3- and 4-player arcade games (TMNT, Turtles in Time, The Simpsons, Double Dragon 3), also in fullscreen where the "Choose your player" buttons are hidden, and the game says which player you are when it starts. Both programs now have the same player picker, shortcuts and quiet Load state (an empty slot is a short note, never a popup).

## [2.40.0] - 2026-11-07

- Six more arcade games run on RetroPixels' own emulation, so they play in both programs without MAME: Ms. Pac-Man, Jr. Pac-Man, Popeye, Kangaroo, Mario Bros. and Kung-Fu Master (also its Japanese version, Spartan X). Each was played side by side with MAME 0.264 with the same controls: the pictures match frame for frame, and the sound (music, Mario's footsteps and skids, Kung-Fu Master's voices) is close to MAME's.
- A Ms. Pac-Man set is now always played as Ms. Pac-Man (it used to be taken for Pac-Man, whose files it shares).

## [2.39.1] - 2026-11-07

- RetroPixels Native: no more "Couldn't load the state" popups. Clicking the controller's left stick (Load state) by accident with an empty slot, or a state that can't be loaded, now shows a short note in the title bar and the game carries on.
- RetroPixels Native: choosing one of four players is easy to find again. The Player menu is on the menu bar (it was tucked inside the Game menu), F7 / Shift+F7 and a flick of the controller's right stick up go round the players, and 3- and 4-player arcade games (TMNT, Turtles in Time, The Simpsons, Double Dragon 3) say who you are when they start.

## [2.39.0] - 2026-11-07

- Any arcade ROM set plays, whichever MAME version it was made for. RetroPixels now recognises a set by its files' CRCs instead of its name, with a history of every arcade game's chip files in every MAME version from 0.171 to 0.289, built into both programs (made from MAME's own source code).
- Renamed sets and files: a zip called "Mortal Kombat (rev 4).zip", or files named differently from MAME's names, are recognised and listed under the game's real name in the Arcade (MAME) library.
- Merged, split and non-merged sets: a clone whose files are partly in its parent's zip, or a game that needs a BIOS (Neo Geo and the like) kept in another zip, gets those files from any zip in your ROM folders. RetroPixels puts the set together the way the chosen MAME wants it, in %LOCALAPPDATA%\RetroPixels\MAME sets, and plays it from there. Your own zips are never changed.
- Sets made for an older (or newer) MAME: RetroPixels works out which MAME versions accept the set as it is and starts the game in one you have. If none of yours does but an official release does, RetroPixels.exe downloads that MAME version and starts the game when it's ready; RetroPixels Native asks first, then does the same. A set that is really a different version of the game (for example 1942.zip holding the 1942a files, or WWF WrestleFest's US set) now plays as that version.
- A set that no MAME version can play says why: the game it is, the closest MAME version, and the exact files missing (name and CRC), with the parent set to look for. The library shows it beside the game ("Can't play: 1 file missing"), and also "Plays in MAME 0.xxx (as 1942a)" or "Plays in MAME 0.xxx, downloaded when you start it" for sets RetroPixels can fix.
- When the history picks a BIOS other than the default (because that's the one you have), MAME is started with it.

## [2.38.0] - 2026-11-07

- Box art in the libraries. When you add a games folder, each game's tile in the GameCube, Wii, Wii U and 3DS / DS tabs shows the game's cover instead of its initials, and the Arcade (MAME) list shows a small cover beside each game. The initials stay only for games with no art anywhere.
- Where the art comes from: first a picture next to the game (the game's file name with .png, .jpg, .jpeg, .webp or .gif, or the same name in a boxart, covers, images or media\boxart folder beside it; an unpacked Wii U game's own cover.png / boxart.png). Then online: GameTDB by the game's ID (read from the game file: the disc ID, the DS / 3DS game code, the Wii U product code), libretro-thumbnails (RetroArch's box art) by the game's name, and for arcade games the Arcade Database by MAME name. An unpacked Wii U game with nothing online shows its own icon.
- Covers are downloaded once, shrunk and kept in %LOCALAPPDATA%\RetroPixels\boxart, so the library opens with them straight away next time and works offline. Covers load as their tiles scroll into view, a few at a time. "Find games again" (GameCube / Wii) and "Look again" (MAME) also look again for covers that weren't found.
- RetroPixels Native: the GameCube / Wii library and the Arcade (MAME) library show each game's cover beside its name too.

## [2.37.0] - 2026-11-06

- PixelDS's window has real buttons above the screens: Pause (Resume while paused), Save state, Load state and Stop recording. In fullscreen they show over the picture when you move the mouse and hide again after three seconds.
- Stop recording ends the game's recording straight away (it's in the Game menu too); the video of what was recorded is saved when you close the game. The button says "Not recording" when the game isn't being recorded.

## [2.36.1] - 2026-11-06

- Fixed: RetroPixels.exe's taskbar button showed the Microsoft Edge icon. RetroPixels draws its window with Edge, and the taskbar grouped that window with Edge. The window now has RetroPixels' own taskbar identity, so its taskbar button shows the RetroPixels icon (and pinning it pins RetroPixels.exe). RetroPixels-Native.exe always showed its own icon.
- Fixed again: opening RetroPixels.exe no longer pops up Microsoft Edge's "We're now syncing your data across your browsers". This fix from 2.33.1 had been left out of 2.34.0 to 2.36.0. The RetroPixels window starts with Edge's sync and automatic sign-in turned off; your own Edge isn't touched.

## [2.36.0] - 2026-11-06

- PixelDS has save states for 3DS games too (DS games had them already): F5 saves, F8 loads, F6 / F7 pick one of ten slots. A 3DS state holds the whole machine (processor, memory, threads, services, graphics and sound state) and loads into a freshly opened copy of the game, so play carries on exactly as it was; files the game had open are opened again.
- PixelDS's window has a menu bar: Game (Pause, Restart, Fullscreen, Exit) and Save states (Save, Load, and the slot, ticked). It hides in fullscreen.
- Pause: P (or the Pause key, the menu, or a controller's left-stick click) pauses and resumes. While paused nothing runs: no sound, and the recording leaves the pause out, so the video and its sound stay together.
- This version also has 2.35.0's texture packs and 2.34.2's high-quality recordings together (2.35.0 was built without 2.34.2's recording change).
- Recordings hold only the game's own sound: PixelDS writes the sound it makes itself, never other sounds from the PC.

## [2.35.0] - 2026-11-05

- Texture packs for DS games in PixelDS. A pack is a folder of pictures that replace the game's 3D textures, found by a hash of each texture, like other emulators' packs: put it in %APPDATA%\RetroPixels\PixelDS\textures\<game code> (New Super Mario Bros. is A2DE) and it loads when the game starts. F10 turns it on and off.
- PixelDS can make a texture pack by itself: press F9 while playing (or run `PixelDS.exe -make-texpack game.nds`). It reads every 3D model and texture file in the game, enlarges each texture 4× with smooth filtering, and restyles Mario's textures in the colours of today's Mario games (a deeper red with softer shadows, a brighter royal blue, gold buttons, softer browns and more natural skin, with a faint cloth weave). For New Super Mario Bros. that is 912 pictures, 66 of them Mario's, in about 20 seconds. `-chars` picks other characters, `-style hd` only enlarges.
- F3 dumps the textures a game draws into the pack's dump folder, to paint your own; pictures you put in the pack folder win over the automatic ones. Pressing F9 again after dumping also restyles Mario's textures in colours the game sets while playing (a power-up's), found by matching the picture.
- DS 3D can be drawn at 2×, 3× or 4× the DS's resolution: F2 changes it (remembered), or `-scale`. The 3D picture gets the extra detail (and the texture packs' bigger pictures show), the 2D layers stay the DS's own pixels, and the game itself still sees the DS's picture, so it plays the same.
- Fixed in PixelDS's DS 3D: models drew washed out over the background in games that blend the 3D layer (New Super Mario Bros.' Mario and Peach were half see-through); 3D commands sent to the geometry FIFO's mirror addresses were lost (games send them with STM), which broke models; and VTX_DIFF moved vertices 8 times too far.
- What a texture pack can't do: change a model's shape (Mario keeps the DS model; a "newer model" look is only its paint and colours), or touch 2D graphics (New Super Mario Bros.' levels, blocks and most enemies are 2D sprites and tiles). Mario on screen is about 20 pixels tall at 1×, so the enlarged textures show best at 3× or 4×.

## [2.34.2] - 2026-11-05

- PixelDS recordings are now high-quality .mp4 files by default. PixelDS saves the DS / 3DS screens losslessly (full colour) while you play, and the .mp4 is made once, scaled up with crisp square pixels to 1080p or more (DS games 768×1152, 3DS games 1200×1440), H.264 at near-lossless quality (CRF 14 or the graphics card's equivalent) with 256 kbps AAC sound. Before, the picture was compressed twice and kept at only twice the screens' size.

## [2.34.1] - 2026-11-05

- PixelDS is now the only DS and 3DS emulator in RetroPixels: Azahar and melonDS are no longer in the download, and their choices are gone from the 3DS / DS tab and RetroPixels Native's 3DS / DS menu. Every DS and 3DS game plays in PixelDS. A setting from an older version that picked Azahar or melonDS is ignored.
- The release no longer attaches Azahar's or melonDS's source, since neither is included.

## [2.34.0] - 2026-11-05

- 3DS games now play in PixelDS by default, like DS games: one RetroPixels emulator for both. Azahar (3DS) and melonDS (DS) are still in the download if you pick them in the 3DS / DS tab; a player who chose Azahar keeps it.
- 3DS and DS games in PixelDS are recorded automatically (with "Record games automatically" on, the default), in RetroPixels.exe and RetroPixels Native: PixelDS saves the game's own picture and sound as it runs, and the .mp4 is made when the game ends.
- The Xbox controller is ready for DS and 3DS games out of the box: A / B / X / Y by position, LB / RB = L / R, Back = Select, Menu = Start; on the 3DS the left stick is the circle pad (no longer the D-pad as well) and LT / RT are ZL / ZR; on the DS LT is L too. The right stick moves the stylus; RT (DS) or R3 touches.
- Checked that PixelDS is all original code: no code from melonDS, Azahar or any other emulator. The 3DS sound processor's shared memory is now laid out PixelDS's own way.

## [2.33.1] - 2026-11-05

- Fixed: opening RetroPixels.exe no longer pops up Microsoft Edge's "We're now syncing your data across your browsers". The RetroPixels window starts with Edge's sync and automatic sign-in turned off.

## [2.33.0] - 2026-11-05

- PixelDS 3DS games now have sound: the 3DS sound processor's 24 voices (8-bit, 16-bit and ADPCM samples, looping and streamed), their filters and the three mixers, played through RetroPixels' sound output.
- 3DS games that load code modules (CRO files) while running now start in PixelDS: the ldr:ro service loads, links and unloads them.
- PixelDS's 3DS graphics gained geometry shaders, cube maps, shadow maps, projected textures and procedural textures (and texture unit 0's kind is now read correctly).
- Still to come for 3DS games in PixelDS: save states, encrypted games, and fixes from real games. Azahar stays the default until then.

## [2.32.0] - 2026-11-05

- PixelDS now plays 3DS games, as an experiment: decrypted .3ds, .cci, .cxi and .cia files, with 3D graphics. Choose it in the 3DS / DS tab under "3DS games play in: PixelDS (experimental)" (RetroPixels Native: 3DS / DS menu). Azahar stays the default for 3DS games until PixelDS plays them as well, so nothing changes unless you pick it. A .cia plays straight away in PixelDS (no installing).
- New in PixelDS's 3DS side: the PICA200 graphics chip (vertex shaders, clipping, textures in every format including ETC1, the six colour combiners, per-pixel lighting with its lookup tables, fog, blending, stencil and depth), drawn on several processor cores; loading games (game card images, CIAs, compressed code, the game's RomFS); a system font for games' text (built from DejaVu Sans, as PixelDS can't include Nintendo's); the sound processor's start-up so games' sound code runs; and more of the system calls the official SDK uses.
- Not yet in PixelDS for 3DS games: sound, games that load code modules (CROs), geometry shaders, procedural textures, save states, and games still need decrypting. If a 3DS game doesn't start, %APPDATA%\RetroPixels\PixelDS\3DS\log.txt says where it stopped; switch the tab back to Azahar to play it.

## [2.31.0] - 2026-11-05

- PixelDS takes its first step into the 3DS: it now runs 3DS homebrew programs (.3dsx) that draw straight to the screen. Drop a .3dsx file onto PixelDS.exe (or start `PixelDS.exe game.3dsx`). Like the rest of PixelDS it's RetroPixels' own new code.
- What's in: the 3DS's ARM11 processor with its media instructions and floating-point unit (checked against 20,000 reference cases), the 3DS's memory, and its system software done at a high level: threads with priorities, events, mutexes, semaphores, timers, the address arbiter, shared memory, and the system services programs talk to (srv, APT, GSP for the screens, HID for buttons, the circle pad and the touch screen, FS for the SD card and save data, CFG, PTM).
- 3DS controls in PixelDS: arrows (or a controller's left stick) move the circle pad, I / J / K / L are the D-pad, E = ZL, R = ZR (LT / RT on a controller), and the rest as for DS games. The 3DS's SD card and save data are kept in %APPDATA%\RetroPixels\PixelDS\3DS.
- Not yet: 3DS 3D graphics (the PICA200), sound, and game cards and installed titles (.3ds, .cci, .cxi, .cia). Those come next, so the 3DS / DS tab still plays 3DS games in Azahar for now.

## [2.30.0] - 2026-11-05

- PixelDS, RetroPixels' own DS emulator, now draws 3D graphics, so 3D DS games play in it too. It's RetroPixels' own new code, like the rest of PixelDS.
- What's in: all the DS's 3D commands (matrices and their stacks, vertices, normals and four lights with the shininess table, texture coordinate transforms, box, position and vector tests), clipping, front and back face culling, all seven texture formats (including 4×4 compressed), repeat and flip, modulation, decal, toon and highlight shading, translucency with blending and sorting, alpha test, shadow polygons, wireframe, edge marking, fog, the rear-plane bitmap, and Z or W depth.
- Display capture works too, which games use to show 3D on both screens at once and for motion blur.
- The 3D picture is drawn on several processor cores at once to keep busy scenes at full speed.
- Not yet: anti-aliasing (edges are drawn sharp).

## [2.29.0] - 2026-11-05

- New: PixelDS, RetroPixels' own Nintendo DS emulator, in the PixelDS folder next to the programs. It's new code written for RetroPixels (no melonDS or other emulator code in it), and the 3DS / DS tab now plays DS games in it. It's the first step towards one RetroPixels emulator for both the DS and the 3DS.
- What PixelDS does now: both DS processors (ARM9 and ARM7, checked against 20,000 reference cases), its own built-in BIOS (no BIOS or firmware files needed), both 2D graphics engines (backgrounds, sprites, windows, blending, brightness), the sound chip, buttons, the touch screen, the clock, game saves (EEPROM, flash and FRAM, found automatically, kept as `game.sav` next to the game like melonDS does) and save states.
- Not yet: DS 3D graphics. 3D games start, but their 3D parts are blank for now. Pick melonDS for those: the tab has "DS games play in: PixelDS / melonDS", and RetroPixels Native's 3DS / DS menu has the same choice. 3D comes next, then 3DS games in the same emulator.
- PixelDS controls: arrows, X = A, Z = B, S = X, A = Y, Q = L, W = R, Enter = Start, Shift = Select; the mouse is the stylus on the bottom screen. Xbox controllers work (the right stick moves a stylus pointer, RT or R3 touches). F5 saves a state, F8 loads it, F6 / F7 pick the slot, F11 or Alt+Enter toggles fullscreen, Ctrl+R restarts.
- melonDS stays in the download as the other choice for DS games, and Azahar still plays 3DS games.

## [2.28.0] - 2026-11-05

- New: the 3DS / DS tab, for Nintendo 3DS and Nintendo DS games in one library. Add the folder with your games and click one to play. 3DS games play in Azahar (the open-source 3DS emulator, GPL-2.0-or-later) and DS games play in melonDS (the open-source DS emulator, GPL-3.0-or-later). Azahar plays only 3DS games, so RetroPixels sends each game to the emulator for its system: you just pick the game.
- Both emulators come in the download, in the Azahar and melonDS folders next to the programs (their official Windows releases, unchanged: Azahar 2126.2 and melonDS 1.1). Nothing else to install. Their source code is attached to the release.
- The tab lists .3ds, .cci, .cxi, .3dsx (and their compressed .z versions) and .cia files for the 3DS, and .nds, .dsi and .srl files for the DS. 3DS games must be decrypted, as Azahar needs. Clicking a .cia installs it into Azahar; then play it from Azahar's game list. DS games play without a BIOS; DSi games need your own DSi BIOS and NAND files in melonDS.
- Games start fullscreen in the emulator's own window (untick "Start games fullscreen" to play in a window). Set up controls in each emulator: the tab's "Open Azahar" and "Open melonDS" buttons open them.
- RetroPixels Native: the new 3DS / DS menu opens a 3DS or DS game in the right emulator, and 3DS and DS files opened or dropped on its window start there too.
- Recording isn't available for 3DS and DS games yet.

## [2.27.0] - 2026-11-04

- GameCube and Wii: games now play at 3× resolution (1K / 1080p) by default instead of the native 480p, and the resolution you choose stays: RetroPixels keeps it in %APPDATA%\RetroPixels\gamecube-resolution.txt (shared by RetroPixels.exe and RetroPixels Native) and puts it into PixelU's GameCube / Wii settings before every game, so it's no longer lost when you unzip a new version into a new folder. A higher resolution you had already set is kept. Change it in the GameCube / Wii graphics settings (RetroPixels Native: GameCube / Wii > PixelU settings).

## [2.26.0] - 2026-10-28

- New: the RetroPixels SNES Debugger (RetroPixels-SNES-Debugger.exe, in the download next to the programs). It opens alongside RetroPixels.exe and RetroPixels Native when a SNES game starts (turn that off below the game in RetroPixels.exe, or in RetroPixels Native's Options menu).
- Capture: press "Capture now" (or "Capture in 5 s") at the moment you want, the first level say. It saves VRAM, CGRAM (palettes), OAM, WRAM, the PPU registers, and every DMA transfer the game made since it started, with its source address, size, destination, and the code that set it up. For every byte of VRAM, CGRAM and WRAM it also knows which transfer (or which CPU instruction) wrote it, and where from. Both SNES emulators (RetroPixels.exe's and RetroPixels Native's) make the same captures.
- Analysis: for each background layer it shows the whole tilemap drawn as the game has it, the layer's tile size, colour depth, tilemap and tile addresses, and where its tilemap, tiles and palettes are in the ROM: file offset and SNES address, through WRAM when the game copies them there first, or found by searching the ROM when the game's code wrote them. Graphics the game decompresses are pointed out with the code that unpacks them.
- Background swap: choose a PNG and the debugger puts it in the layer: scaled to the tilemap, reduced to the SNES's palette limits (new palettes for the picture, written to the ROM, or the game's own colours; optional dithering), cut into tiles with repeats and flipped repeats shared, and written back to the ROM addresses the tiles, tilemap and palettes came from. When the picture needs more tiles than the game had, the tiles move to free ROM space with room for more and the game's DMA transfer is repointed (its source address, bank and size, in the code or in a pointer table), or similar tiles are merged. The checksum is updated; your original ROM file isn't changed.
- It also works from a terminal: RetroPixels-SNES-Debugger.exe capture / analyze / export / swap. docs/snes-debugger.md explains the capture files and how the swap works.
- Limits: compressed graphics and scrolling level maps can't be swapped in place (title screens and fixed backdrops can); Mode 7 layers are shown but not swapped yet.

## [2.25.0] - 2026-10-28

- Star Wars Trilogy Arcade: the space background no longer glitches in the Return of the Jedi Death Star battle. Pieces of the planet Endor flashed across the stars for a frame at a time whenever its huge surface passed close by the camera; the 3D renderer now clips polygons at a margin around the screen, so they stay where they belong.
- Star Wars Trilogy Arcade: no more thin dotted line across the screen during explosion flashes and other full-screen effects. Neighbouring triangles now meet exactly, with no gap between them.

## [2.24.0] - 2026-10-28

- Star Wars Trilogy Arcade: C-3PO shows up again in Echo Base, and the big blue shape that covered the Millennium Falcon hangar is gone. The game copies some of its 3D data (C-3PO among it) straight from its program ROM, and the emulator was reading those copies from the wrong part of the ROM. Checked frame by frame against Supermodel.

## [2.23.0] - 2026-10-28

- Star Wars Trilogy Arcade: the mouse aims and fires by default, alongside the Xbox controller, in RetroPixels.exe and RetroPixels Native. Whichever you moved last aims: the mouse points where it is over the picture, the left button fires and the right button is the yoke's thumb button.
- Star Wars Trilogy Arcade: the flight stick feel from RetroPixels' Supermodel build is back, now in RetroPixels' own emulator and on by default: a round dead zone, the thumbstick's round gate stretched so the corners are reachable, a response curve for steady aim near the centre, and smoothing like the yoke's weight and spring. The game's machine settings have "Flight stick feel" (On / Off), "Flight stick smoothness" (Off, Light, Medium, Heavy) and "Stick up / down" (up climbs, or up dives like a flight yoke).
- RetroPixels.exe: Star Wars Trilogy Arcade now reads the controller's stick as an analog stick (2.22.0 only had the stick's directions there).

## [2.22.0] - 2026-10-27

- Star Wars Trilogy Arcade (Sega Model 3) now plays on RetroPixels' own Sega Model 3 emulator, built into RetroPixels.exe and RetroPixels Native, like the other arcade games. Supermodel is no longer needed or included: nothing to install on your PC or keep in the RetroPixels folder. Open swtrilgy.zip or swtrilgya.zip like any arcade game.
- The emulator has the Model 3 main board (PowerPC 603e), the Real3D 3D board drawn on the processor's cores, the tile layers, the sound board (two SCSP sound chips with their 68000) and the MPEG music board. Pictures and sound were checked against Supermodel frame by frame.
- Controls: the Xbox controller's left stick aims like the arcade's flight yoke; the d-pad and arrow keys aim too, further the longer you hold them. Fire, Button 1 (the yoke's thumb button), Coin, Start and Service can be changed in Controls. High scores and settings are kept like a battery save. Save states aren't available for this game yet.
- Licences: the Model 3 sound chips are a Go port of Supermodel's code and the music board follows Supermodel's, both GPL-3.0-or-later, so RetroPixels' programs are now distributed under GPL-3.0-or-later as a whole, with their full source attached to each release. cores/model3/NOTICE.txt lists each third-party part.
- The Supermodel tab, RetroPixels Native's Supermodel menu and settings, and the Supermodel folder are gone.
- Two downloads, one per program: RetroPixels-2.22.0.zip (RetroPixels.exe) and RetroPixels-Native-2.22.0.zip (RetroPixels-Native.exe), each with the engines and VERSION.txt.

## [2.21.0] - 2026-10-21

- The first release since 2.19.0. 2.20.0 was never published as a release, so 2.21.0 includes its changes too (its notes are under 2.20.0 in the full change log), with one big difference: Wii U games now play in PixelU.
- One download for everything: RetroPixels-2.21.0.zip has RetroPixels.exe and RetroPixels-Native.exe and, in folders next to them, the engines they play through: PixelU\PixelU.exe (Wii U), PixelU\wii\PixelU-Wii.exe (GameCube and Wii), MAME (built in, as since 2.17.0) and Supermodel\supermodel.exe (Star Wars Trilogy Arcade). Unzip it and keep the folders next to the programs. No games, keys, BIOS or firmware are included.
- New: Wii U games, in PixelU, RetroPixels' Wii U emulator. It started from Cemu's code and has been rewritten as RetroPixels' own code; it is under the Mozilla Public License 2.0 (LICENSE-MPL-2.0.txt). It plays the Wii U games you dump from your own console, with your own keys: disc keys go in keys.txt in the PixelU\portable folder. The Wii U tab lists .wua, .wud and .wux files, Wii U .iso discs and unpacked games (a folder with code\*.rpx) from your games folders.
- Wii U games play inside the RetroPixels window (or in PixelU's own window, and fullscreen if you like). The GamePad screen / TV screen button in the bar above the game shows the GamePad's screen, which you touch with the mouse or a finger. An Xbox controller and the keyboard work right away (keyboard: WASD left stick, arrow keys D-pad, L / K / I / J = A / B / X / Y, Q / O = L / R, E / U = ZL / ZR, Enter / Backspace = Plus / Minus); change them in PixelU's Options > Input settings. If Vulkan doesn't work with your graphics driver, RetroPixels says how to update the driver and offers to play with OpenGL instead.
- GameCube and Wii now play in PixelU's GameCube / Wii engine (PixelU\wii\PixelU-Wii.exe), which comes in the download, so there's no Dolphin to download any more. It started from Dolphin and has been rewritten as RetroPixels' own code; it is under GPL-2.0-or-later (its licence is in PixelU\wii). Your Dolphin settings, memory cards and Wii saves are copied over the first time a game starts (nothing is overwritten).
- Nintendo's keys aren't included: Wii discs, WiiWare and Wii SD card saves need the keys file from your own Wii (the keys.bin BootMii saves with its NAND backup, or the console's otp.bin). RetroPixels Native asks for it before the first Wii game and can look for it on your PC; for RetroPixels.exe, put it in PixelU\wii\User\Wii. GameCube games don't need it. WiiWare add-on (DLC) .wad files are left out of the list, and opening one says how to install it.
- New: Star Wars Trilogy Arcade (Sega Model 3), in Supermodel by The Supermodel Team, modified for RetroPixels (GPL-3.0-or-later; the exact source and the list of changes are in the Supermodel folder). The new Supermodel tab finds your swtrilgy.zip or swtrilgya.zip in your ROM folders, Downloads, Desktop and Documents, then in the game folders on each drive, and remembers it; or choose the file. Click the tile and the game starts playable, fullscreen, with the Xbox controller. "Flight stick feel" (on by default) makes the thumbstick aim like the arcade's yoke, with a Smoothness setting (Off, Light, Medium, Heavy). Tick "Play inside RetroPixels" to play it in the RetroPixels window.
- RetroPixels Native plays Star Wars Trilogy Arcade too: Arcade (MAME) > Star Wars Trilogy Arcade (Supermodel), or open swtrilgy.zip / swtrilgya.zip, which now start in Supermodel instead of MAME (MAME can't play it). Its settings are under Supermodel settings in the same menu.
- RetroPixels Native: Wii U games (Wii U > Open a Wii U game...) and GameCube / Wii games play in PixelU, docked inside its window, so OBS captures them. While one plays, the controller no longer works the start screen behind it.
- RetroPixels Native registers itself for the game file types it plays, so it shows in File Explorer's "Open with". Windows 11 still asks once per file type: pick RetroPixels Native and "Always" (Options > Open game files with RetroPixels Native explains it). A game opened while RetroPixels Native is already running goes to that window.
- Recording: one "Record games automatically" setting for every system, on by default (turn it off in the Recordings tab, or in RetroPixels Native's Record menu). Built-in systems, Wii U, GameCube / Wii, MAME and Supermodel games are recorded from start to end, and the videos go to your recordings folder (Videos\RetroPixels).
- Sega Genesis / Mega Drive: the games from Sonic Classic Collection no longer stay on a black screen, in RetroPixels.exe, RetroPixels Native and RetroPixels for Android.
- Linux: a Linux version is on the way and comes in a later version; 2.21.0 is for Windows (and Android). RetroPixels Native stays Windows-only.

## [2.20.0] - 2026-10-17

- Never published as a release: these changes come with 2.21.0. Since 2.21.0, Wii U games play in PixelU instead (see 2.21.0); RetroPixels.exe's Wii U tab and RetroPixels Native no longer use the emulator described here, which stays in RetroPixels' source.
- New: the Wii U, on RetroPixels' own Wii U emulator, written in Go. It began as code written from scratch (Cemu's design was the guide); some of its files were later rewritten from Cemu's code and are under the Mozilla Public License 2.0, as each of them says. This first version played Wii U homebrew programs (.rpx) that draw with the OS's own screens (OSScreen), on the TV and the GamePad, in RetroPixels.exe and RetroPixels Native.
- Inside: a PowerPC 750CL ("Espresso") processor with its paired-single maths, checked against the same test program built for a real CPU; the .rpx / .rpl program loader; and versions of the Wii U's system libraries: threads on three cores, locks, timers, memory heaps, files (the SD card is /vol/external01), the GamePad's buttons and sticks, and the app lifecycle.
- The download has "RetroPixels Wii U demo.rpx", a small homebrew program made for RetroPixels, to try it with (since 2.21.0 it opens in PixelU). No Nintendo keys, firmware or games are included or needed for it.
- RetroPixels for Android can open .rpx files with this emulator, but that hasn't been tried on a phone.

## [2.19.0] - 2026-10-17

- Eleven more arcade games, each first played in MAME at fast speed and then checked against it frame by frame and sound by sound: Double Dragon, Double Dragon II: The Revenge, Double Dragon 3: The Rosetta Stone, Galaga, Dig Dug, Donkey Kong Jr., Donkey Kong 3, The Real Ghostbusters and Dragon Blaze are new, and Donkey Kong and Galaxian were rechecked. The pictures match MAME pixel for pixel in nearly every frame compared, with the same pitch and loudness within a few percent. RetroPixels' code is its own: MAME was only watched and listened to.
- New processors and chips, written from scratch: the Motorola 6809 and Hitachi HD6309, the HD63701, the Hitachi SH-2, the Yamaha YM3812 (OPL2) and YMF278B (OPL4), the OKI MSM5205, and Namco's Galaga and Dig Dug boards with their wavetable sound. Donkey Kong 3 uses RetroPixels' NES sound chip.
- Galaga, Dig Dug and The Real Ghostbusters don't need their boards' custom chips, which most sets don't include: RetroPixels plays their part from what each game expects. Dragon Blaze makes its own settings chip when the set has none.
- Donkey Kong and Galaxian: colours and sound effects now match MAME more closely, in RetroPixels.exe, RetroPixels Native and Android.
- Fixes for 2.18.0's games: Berzerk's robots now talk when your set has the two speech chip files (RetroPixels' own speech chip; without the files the game plays silently as before). Altered Beast's voices and music now match MAME's sound. Asteroids Deluxe was checked against MAME's picture and its screen now has the arcade monitor's tint and brightness.

## [2.18.0] - 2026-10-17

- Nine more arcade games on RetroPixels' own emulation: 1941: Counter Attack, 1942, 1943: The Battle of Midway, 1943 Kai, Altered Beast, Asteroids Deluxe, Berzerk, Centipede and Vs. Castlevania. Each was first played in MAME at fast speed, then RetroPixels was checked against it frame by frame and sound by sound: the picture matches MAME pixel for pixel in the frames compared (1941, 1942, 1943, 1943 Kai, Altered Beast, Berzerk, Vs. Castlevania, Centipede), with the same pitch and similar loudness. RetroPixels' code is its own: MAME was only watched and listened to.
- New boards and chips, written from scratch: Capcom CP System (1941) with the OKI MSM6295; Capcom's 1942 and 1943 boards with the AY-3-8910 and YM2203; Sega System 16B (Altered Beast) with its memory mapper; Atari's Centipede board and the Asteroids Deluxe vector generator, drawn as smooth lines; Stern's Berzerk with its bitmap and sound timers; Nintendo's Vs. System on RetroPixels' NES emulator.
- 1943 and 1943 Kai don't need the board's protection chip: RetroPixels answers the game's questions from the table in the game's own program. Centipede, Asteroids Deluxe and Berzerk keep their high scores like a battery save. Centipede's trackball moves with the stick or arrow keys.
- Your ROM sets can use the older file names or MAME's current ones. Altered Beast works with the set that has the unencrypted sound program (11671). Berzerk's speech isn't emulated yet (it needs the two speech chip files, which most older sets don't have), so the robots are silent. Asteroids Deluxe's explosion and thrust sounds are RetroPixels' own recreation.
- RetroPixels.exe runs these new boards inside the program, like the Nintendo 64, so they play in the desktop app. RetroPixels Native and RetroPixels for Android play them too.

## [2.17.0] - 2026-10-16

- MAME now comes with RetroPixels. The RetroPixels-2.17.0.zip download has the MAME team's own official Windows release of MAME inside, in its MAME folder, unchanged: it is downloaded from MAME's GitHub, checked against the SHA-256 checksum GitHub lists for it, and not rebuilt or patched. Its source code is attached to the release. Unzip, put your ROM sets in MAME\roms (or add your own ROM folder) and play: there's nothing else to download. Both RetroPixels.exe and RetroPixels Native list it as "MAME 0.xxx (built in)" and use it as the default when you have no other MAME. Your other MAME versions still work alongside it.
- RetroPixels now checks each game in every MAME version you have (with MAME's own -verifyroms, once per game and version) and shows whether it plays: "Plays in MAME 0.xxx", or "Won't start" and the versions it does play in. A game whose default version can't play it starts in a version that can, unless you chose one for it.

## [2.16.0] - 2026-10-16

- New: RetroPixels for Android. Each release now includes RetroPixels-2.16.0.apk, which plays the same systems as RetroPixels Native (NES, Super Nintendo, Game Boy / Color, Game Boy Advance, Nintendo 64, Genesis, Master System, Atari 2600, Atari 7800 and the arcade games) with on-screen touch controls, Bluetooth and USB controllers, four save-state slots, battery save import and export, and the SNES chip and Archipelago patch prompts. Not yet tried on a real phone.
- Also included: RetroPixels-Android-Studio-2.16.0.zip, the Android app as an Android Studio project with its emulator engine already built, so File > Open and Build APK is all it needs. The full source has it in the android folder.

## [2.15.0] - 2026-10-16

- New: arcade games in MAME, any version of it. The new Arcade (MAME) tab in RetroPixels.exe (and the Arcade (MAME) menu in RetroPixels Native) lets you add as many MAME versions as you like: point it at a mame.exe you already have, let it find the ones on your PC, or download any official Windows release of MAME (from the MAME team's GitHub releases, checked against GitHub's checksum), each into its own folder so versions sit side by side.
- Pick a default MAME, and pick a different version for any game: ROM sets have to match the MAME version they were made for, so an old set can keep playing in the old MAME it needs. Add your ROM folders and the library lists your games by their full names; the game plays inside the RetroPixels window (or in MAME's own window if you untick "Play inside RetroPixels"), with Stop game to come back.
- When a game doesn't start (missing or mismatched ROM files, a version that doesn't have the game), RetroPixels shows MAME's reason and suggests trying another version. In RetroPixels Native, a zipped arcade game its own emulators don't have is offered to MAME.

## [2.14.0] - 2026-10-15

- RetroPixels Native test build 6: Super Nintendo, with every cartridge chip RetroPixels.exe supports (SA-1, Super FX, DSP-1 to DSP-4, ST010, ST011, ST018, Cx4, S-DD1, SPC7110, OBC1, S-RTC), matching RetroPixels.exe on every frame compared. Chip programs you supply are asked for once and kept. RetroPixels Native now plays every system RetroPixels.exe plays.
- Archipelago in RetroPixels Native: open patch files, and connect the SNI Client (Super Nintendo) or the BizHawk Client (Game Boy / Color, Game Boy Advance, NES, Nintendo 64) directly, as in RetroPixels.exe. Tested with Archipelago's real server and clients.

## [2.13.0] - 2026-10-15

- RetroPixels Native test build 5: GameCube and Wii games through Dolphin, shown inside the RetroPixels Native window (so OBS captures them), with the library, Dolphin download, game volume, Dolphin settings, Xbox controller setup and automatic recording, using the Dolphin RetroPixels.exe already has.
- RetroPixels Native now has a start screen with your recent games and a controller check, four save-state slots with pictures (F3 picks the slot, F6 shows them all), importing and exporting battery saves and save states, screenshots of just the game (F12), recording quality and folder choices, recent recordings, a rumble switch, "Open .bin files as" and a keys-and-shortcuts list (F1).

## [2.12.0] - 2026-10-15

- RetroPixels Native test build 4: RetroPixels-Native.exe now plays the arcade games too: Pac-Man / Puck Man, Galaxian, Space Invaders, Donkey Kong, Teenage Mutant Ninja Turtles, TMNT: Turtles in Time and The Simpsons. They give the same picture and sound as RetroPixels.exe on every frame compared (15,000 frames each for the three Konami games). Game > Player picks your turtle or Simpson in the 4-player games, and Game > Machine settings changes the DIP switches.

## [2.11.0] - 2026-10-15

- RetroPixels Native test build 3: RetroPixels-Native.exe now also plays Sega Genesis / Mega Drive, Game Boy Advance and Nintendo 64 games. Genesis and Game Boy Advance give the same picture and sound as RetroPixels.exe on every frame compared, with battery saves, 6-button pads, J-Cart, and the Game Boy Advance clock, sunlight, gyro, tilt and rumble cartridges. Nintendo 64 uses the same emulator as RetroPixels.exe, with the same controls, battery saves and save states.

## [2.10.0] - 2026-10-15

- RetroPixels Native test build 2: RetroPixels-Native.exe now also plays Master System, Game Boy / Game Boy Color and Atari 7800 games, alongside NES and Atari 2600. Each new system gives the same picture and sound as RetroPixels.exe on every frame compared (hundreds of test programs and homebrew games), with battery saves (including Game Boy clocks), save states, rumble and Game Boy tilt cartridges.

## [2.9.0] - 2026-10-15

- New: RetroPixels-Native.exe, the first test build of RetroPixels rebuilt as a native Windows program with no web browser inside, so OBS Studio's Window Capture records it with any capture method. It plays NES and Atari 2600 games, with the same emulation as RetroPixels.exe (checked frame by frame and sample by sample against it), Xbox controllers, save states, battery saves and game-only recording. The other systems follow in later test builds; RetroPixels.exe is unchanged and still plays everything.

## [2.8.0] - 2026-10-15

- New: Archipelago (archipelago.gg) multiworld randomizers. Open an Archipelago patch file (.apsm, .aplttp, .apred, .apemerald and others) like a game; RetroPixels asks once for the original ROM, checks it, keeps it for that game and makes the randomized game, with its own saves. Patched ROMs made with the Archipelago Launcher open too.
- The Archipelago SNI Client (Super Nintendo) and BizHawk Client (Game Boy / Color, Game Boy Advance, NES, Nintendo 64) connect to RetroPixels directly; SNI, BizHawk and Lua scripts aren't needed. An "Archipelago" button under the game shows whether the client is connected and how to connect it. RetroPixels only answers programs on this computer.

## [2.7.1] - 2026-10-14

- RetroPixels has its own icon: the warrior picture now shows on the desktop, in Explorer, on the taskbar and on the window.
- 4-player arcade games (TMNT, Turtles in Time, The Simpsons) show "Choose your player" buttons above the game: 1 Leonardo, 2 Michelangelo, 3 Donatello, 4 Raphael, or 1 Marge, 2 Homer, 3 Bart, 4 Lisa. Your keyboard and first controller play as the one you pick; it's remembered per game.
- The program's Properties in Windows show its name and version.

## [2.7.0] - 2026-10-14

- Arcade: TMNT, Turtles in Time (TMNT2) and The Simpsons were each played start to finish in MAME and in RetroPixels and compared frame by frame and sound by sound. The picture now matches MAME pixel for pixel in almost every frame checked, and the sound balance matches. RetroPixels' code is still all its own: MAME was only watched and listened to.
- New: 4-player arcade games (and Nintendo 64 and Genesis, which have four controller ports) have a "Player 1" button above the game. Click it to choose which player (1 to 4) your keyboard and first controller play as. The choice is remembered for each game.
- TMNT: a stray dark mark on the title screen is gone; flip-screen mode now flips the sprites too; drum and effect volumes were swapped between the two sample channels; speech is no longer cut off by the next line; music noise (cymbals, hits) was far too loud; loud chords no longer distort; the music is no longer too quiet next to effects and speech.
- Turtles in Time: the picture is the board's real 304 pixels wide and the backgrounds line up; sprites overlap in the right order (the turtle in the intro circle is no longer hidden); zoomed sprites such as the "Evening News" letters are exact; shadows only darken the background, at the right strength; the news-scene fade and the prehistoric night darkening work, with bright light beams; Krang's legs and other big sprites use the right pieces; sampled sounds and voices were too quiet next to the music.
- The Simpsons: sprites were 16 pixels too high; big sprites (the jewellery store door) had wrong pieces; enemies blinked or showed where they shouldn't; shadows (cage bars, bosses, Krusty) were wrong and the title and score screens were darkened by mistake; sprites line up during the final boss's screen shake; sampled sounds were too quiet next to the music.
- Music chip (all three games): noise level and fade fixed, and loud notes no longer distort.
- New CHANGELOG.txt lists the changes in every version.

## [2.6.2] - 2026-10-14

- TMNT: fire no longer shows in front of the doors in the burning building. Sprites now stack in the right order, hidden duplicate sprites (like an extra turtle in the demo) are gone, the backgrounds sit 6 pixels further right where they belong, and shadows are a little lighter. The picture now matches the arcade board's own layering chip.

## [2.6.1] - 2026-10-14

- Recording on every system now captures only the game picture. NES, SNES, Game Boy, GBA, N64, Genesis, Master System, Atari and arcade recordings no longer include black bars, buttons, messages or the rest of the window, and are saved at a sharp, even size. (GameCube / Wii already recorded only the game since 2.6.0.)
- TMNT: the game's own ROM self-test now passes, speech sounds cleaner, and the service buttons work for players 2 to 4.
- The Simpsons: sprites were drawn too far to the right of the backgrounds (character select, intro, bonus stage); they now line up. Ground shadows draw as full ovals instead of thin slivers.

## [2.6.0] - 2026-10-14

- Arcade: TMNT, Turtles in Time (TMNT2) and The Simpsons now boot and play with correct graphics and sound. Fixed: TMNT's graphics and sprite layout, sound effects and speech; TMNT2's chip list, settings memory, interrupts and sprites; The Simpsons' processor and settings memory. Sets without their .nv file set themselves up on first start.
- GameCube / Wii recording rebuilt: Dolphin now saves the game's own frames and sound while you play, and RetroPixels turns them into an .mp4 when the game ends. The video is smooth and shows only the game: no mouse cursor, no other windows, no black bars. "Saving recording…" shows while it's made. With automatic recording off, the Record button records the next game.

## [2.5.2] - 2026-10-14

- GameCube / Wii recording: black bars are now always trimmed from the finished video (before, only with Aspect ratio on "Auto"). If ffmpeg isn't installed, the first game you start downloads it and recording starts when it's ready, instead of not recording.

## [2.5.1] - 2026-10-14

- GameCube / Wii: a volume slider and mute button in the bar above the game while it plays, and under "Sound" in the GameCube / Wii settings. Windows remembers Dolphin's volume, so it may also apply if you open Dolphin by itself.
- Arcade: ROM sets are recognised even when the zip has a different name (for example "Teenage Mutant Ninja Turtles (World).zip" or "tmnt (1).zip"), by the chip files inside. If a zip still isn't recognised, the message now lists the files inside it.

## [2.5.0] - 2026-10-14

- Arcade: Konami's Teenage Mutant Ninja Turtles, Turtles in Time (TMNT2) and The Simpsons, with up to four players. New from-scratch chips: Konami-2 processor, YM2151, K052109, K051960, K007232, uPD7759, K053260, K053245 / K053247, K053251 and the 93C46 EEPROM.
- Arcade sets whose chip files are named differently are matched by size.
- GameCube / Wii: "Add games folder…" now opens the folder picker in front of RetroPixels (it could open hidden), looks deeper inside the folder, and says how many games it found.

## [2.4.0] - 2026-10-14

- New Arcade system, written from scratch: Puck Man / Pac-Man, Galaxian, Space Invaders and Donkey Kong. Load the game's .zip ROM set. Includes RetroPixels' own Intel 8080 and 8035 processors, and a "Machine settings" panel for each game's DIP switches.

## [2.3.0] - 2026-10-13

- Super Nintendo: DSP-3, DSP-4, ST010, ST011 and ST018 games now play. These chips need their built-in program, which RetroPixels can't include: the first time, it asks you to choose your own dump of it (dsp3.rom, dsp4.rom, st010.rom, st011.rom or st018.rom) and remembers it.
- Originality check: every file was reviewed and the parts that followed other emulators too closely were rewritten in RetroPixels' own way (DSP-1, Cx4, S-DD1 and SPC7110 chips, SNES sound filter, 68000 divide timing, Atari 2600 cartridge detection and DPC music, Game Boy Color colours, Genesis and Master System colours, GBA BIOS ArcTan, N64 6105 boot check and Controller Pak checksum, the 7-Zip ARM64 filter).
- Things you may notice: Konami VRC7 games (Lagrange Point) use RetroPixels' own instrument sounds; Game Boy Color colours look slightly different; DSP-1 games (Pilotwings, Super Mario Kart) compute 3D maths slightly differently from the real chip.

## [2.2.0] - 2026-10-13

- Super Nintendo: games with cartridge chips now play: Super FX (Star Fox, Yoshi's Island), SA-1 (Super Mario RPG, Kirby Super Star), DSP-1 (Super Mario Kart, Pilotwings), DSP-2, Cx4 (Mega Man X2 / X3), S-DD1 (Star Ocean), SPC7110, OBC1 and S-RTC.
- NES: about 120 cartridge types (up from 18) and the Famicom sound chips (VRC6, VRC7, Namco 163, Sunsoft 5B, MMC5); many accuracy fixes.
- Game Boy / Color: more cartridge chips (MBC6, MBC7 tilt, HuC3, TAMA5, rumble and others) and accuracy fixes (passes the blargg, mooneye and acid2 tests).
- Game Boy Advance: sensor cartridges (Boktai sun sensor, WarioWare: Twisted! gyro, Yoshi Topsy-Turvy tilt, rumble) and BIOS call fixes.
- Genesis: EEPROM saves, Realtec mapper, J-Cart 4-player games, automatic 3-button pad mode.
- New: Sega Master System / Mark III.
- Atari 2600: nearly every bank-switching scheme, DPC+ and the Supercharger. Atari 7800: more cartridge types and POKEY sound.
- The version number shows in the app.

## [2.1.0] - 2026-10-13

- Nintendo 64 runs on RetroPixels' own emulator inside RetroPixels.exe (EmulatorJS removed; no internet needed).
- "Download Dolphin" button in the GameCube tab.
- GameCube / Wii games play inside the RetroPixels window; Stop game closes Dolphin completely.

## Before 2.1.0 - 2026-10-13

- RetroConsole became RetroPixels. Settings, save states, recordings and save backups move over from RetroConsole automatically the first time it starts.
- Recordings follow the game's own volume.
