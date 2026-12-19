RetroPixels
============

Double-click RetroPixels-Native.exe to start. It opens in its own window.

Since 2.42.0 RetroPixels is one program, RetroPixels-Native.exe: the old
RetroPixels.exe (the app shown in a built-in web browser) is gone, and
RetroPixels-Native.exe looks like it did, with the same tabs (Classic
consoles, GameCube, Wii, Wii U, 3DS / DS, Arcade (MAME), Recordings), the
system cards and the libraries as grids of box art. Where this file still
says RetroPixels.exe, it means RetroPixels-Native.exe.

Used RetroConsole before? Your settings, save states, recordings and save
backups move over to RetroPixels automatically the first time it starts.
Put RetroPixels-Native.exe in the same folder as the old RetroConsole.exe so it can
reuse the "ffmpeg" folder there (otherwise it will offer to download it again).

Version 2.49.0 (the number also shows next to the RetroPixels name in the app).
For Windows 10 / 11 (64-bit).

Systems: NES, Super Nintendo, Game Boy / Color, Game Boy Advance, Nintendo 64,
Sega Genesis, Sega Master System, Atari 2600, Atari 7800, classic arcade
games (Pac-Man, Galaxian, Space Invaders, Donkey Kong, TMNT, TMNT: Turtles in
Time, The Simpsons, 1941, 1942, 1943, 1943 Kai, Altered Beast, Asteroids
Deluxe, Berzerk, Centipede, Vs. Castlevania and more), plus Wii U games in
PixelU (new in 2.21.0), GameCube and Wii in PixelU's GameCube / Wii engine
(new in 2.21.0, instead of Dolphin), Star Wars Trilogy Arcade (Sega Model 3)
on RetroPixels' own emulator (new in 2.22.0: nothing else to install), and
any other arcade game in MAME (any version of it), and Nintendo 3DS and DS
games in the 3DS / DS tab (both in PixelDS, RetroPixels' own DS and 3DS
emulator: DS since 2.29.0, 3DS by default since 2.34.0).
Your Xbox controller works automatically.

Walkthrough mode (new in 2.43.0, Metroid on the NES so far): press F8 while
playing (or Game > Walkthrough arrow) and a panel at the bottom of the
picture names your next goal, with an arrow pointing the way to it. It reads
where Samus is and what she has from the game's memory, so it moves on to the
next goal by itself. Press F8 again to turn it off.

What's in the download
- RetroPixels-Native-2.49.0.zip has RetroPixels-Native.exe (no web
  browser inside, see "RetroPixels Native" below) and VERSION.txt with its
  version number.
- The engines they play through, each in its own folder. Keep these folders
  next to the program:
  * PixelU\PixelU.exe: the Wii U. RetroPixels' Wii U emulator; it started
    from Cemu's code and has been rewritten as RetroPixels' own code.
  * PixelU\wii\PixelU-Wii.exe: GameCube and Wii. It started from Dolphin and
    has been rewritten as RetroPixels' own code. Since 2.46.0 it has its own
    game window instead of Qt, and no GPL or LGPL parts (PixelU\wii\COPYING
    lists the third-party libraries it uses).
  * MAME: the MAME team's official release of MAME, unchanged (built in
    since 2.17.0).
  * PixelDS\PixelDS.exe: Nintendo DS and 3DS games. RetroPixels' own
    emulator, all new code written for RetroPixels. New in 2.29.0; 3D
    graphics since 2.30.0; 3DS games since 2.32.0. Since 2.34.1 it is the
    only DS / 3DS emulator in the download (Azahar and melonDS are gone).
    Since 2.35.0: DS 3D at up to 4x (F2) and texture packs (F9 makes one
    from the game, F10 turns it on / off, F3 dumps the game's textures).
- "RetroPixels Wii U demo.rpx", a small Wii U homebrew program made for
  RetroPixels, README.txt, CHANGELOG.txt and VERSION.txt.
- No games, keys, BIOS or firmware are included. Wii U and Wii games need
  your own dumps and the keys from your own console (see below).

Any arcade ROM set (new in 2.39.0)
- RetroPixels recognises a ROM set by its files (their CRCs), not by its
  name, using a built-in history of every arcade game's chip files in every
  MAME version from 0.171 on. Renamed zips show under the game's name.
- Clones split from their parent, and games that need a BIOS (Neo Geo...),
  get the missing files from any zip in your ROM folders. The set MAME
  needs is put together in %LOCALAPPDATA%\RetroPixels\MAME sets; your own
  zips are never changed.
- A set made for another MAME version starts in a MAME you have that
  accepts it. If none does, RetroPixels downloads the official MAME version
  that does and starts the game when it's ready (RetroPixels Native asks
  first).
- If no MAME version can play a set, RetroPixels says which files are
  missing (name and CRC) and the closest version. The Arcade (MAME) library
  shows this beside the game.

Box art in the libraries (new in 2.38.0)
- The GameCube, Wii, Wii U and 3DS / DS tabs show each game's cover, and
  the Arcade (MAME) list a small one beside each game. Games with no art
  anywhere keep their initials.
- Your own pictures come first: put one next to the game with the game's
  file name (Metroid Prime (USA).iso -> Metroid Prime (USA).png, or .jpg,
  .jpeg, .webp, .gif), or in a "boxart", "covers", "images" or
  "media\boxart" folder beside the game. An unpacked Wii U game can have
  cover.png in its title folder.
- Otherwise the cover is downloaded once from GameTDB (by the ID read from
  the game file), libretro-thumbnails (RetroArch's box art, by name) or,
  for arcade games, the Arcade Database (by MAME name), shrunk and kept in
  %LOCALAPPDATA%\RetroPixels\boxart. After that it works offline.
- "Find games again" / "Look again" also look again for missing covers.

First run
- Windows may show "Windows protected your PC" because this program isn't
  signed by a publisher. Click "More info", then "Run anyway".
- NES, Super Nintendo, Game Boy / Color, Game Boy Advance, Nintendo 64,
  Genesis, Master System, Atari 2600 and Atari 7800 run on RetroPixels' own emulators, built
  into the program, so they work offline. No BIOS files are needed.
- Nintendo 64 runs inside RetroPixels.exe itself (it's too heavy for the
  page), so N64 games need the desktop app.
- Wii U, GameCube, Wii and MAME games play
  through the engines in the folders next to RetroPixels.exe (see "What's
  in the download"), shown inside the RetroPixels window. They need the
  desktop app.

What each system supports
- NES: about 120 cartridge types (mappers), covering nearly all licensed
  Nintendo, Konami, Namco, Bandai, Jaleco, Irem, Taito and Sunsoft games plus
  common multicarts and unlicensed boards. Famicom games with extra sound chips
  play their full soundtrack (Konami VRC6 and VRC7, Namco 163, Sunsoft 5B,
  MMC5). NES 2.0 and UNIF (.unf) files work. Famicom Disk System (.fds) games
  can't be played: the Disk System needs Nintendo's own BIOS.
- Super Nintendo: games with chips in the cartridge work, recreated by
  RetroPixels' own code (no chip firmware needed): Super FX (Star Fox, Stunt
  Race FX, Yoshi's Island, Doom, Vortex, Winter Gold, Dirt Trax FX), SA-1
  (Super Mario RPG, Kirby Super Star, Kirby's Dream Land 3, PGA Tour 96 and
  others), DSP-1 (Super Mario Kart, Pilotwings and others), DSP-2 (Dungeon
  Master), Cx4 (Mega Man X2 / X3), S-DD1 (Star Ocean, Street Fighter Alpha 2),
  SPC7110 (Far East of Eden Zero, Momotarou Dentetsu Happy, Super Power League
  4, with its clock), OBC1 (Metal Combat) and S-RTC (Daikaijuu Monogatari II).
  DSP-3 (SD Gundam GX), DSP-4 (Top Gear 3000), ST010 (F1 ROC II), ST011
  (Hayazashi Nidan Morita Shougi) and ST018 (Morita Shougi 2) run on
  RetroPixels' own processor emulation, but these chips run a program stored
  inside the chip, which can't come with RetroPixels. The first time you
  start such a game, RetroPixels asks for your own dump of it (dsp3.rom /
  dsp4.rom 8 KB, st010.rom / st011.rom 52 KB, st018.rom 160 KB) and keeps it,
  so you're only asked once. A game file with the chip program attached at
  its end works with no question. F1 ROC II's records are its battery save.
- Game Boy / Color: MBC1 (including multicarts), MBC2, MBC3 with clock, MBC30,
  MBC5 with rumble (your controller vibrates), MBC6, MBC7 (Kirby Tilt 'n'
  Tumble: tilt with the right stick or I / J / K / L), HuC1, HuC3, MMM01, TAMA5
  and the Pocket Camera (shows a test picture). Clocks keep time while the
  game is closed.
- Game Boy Advance: sensor cartridges work. Boktai's sunlight sensor: More Sun
  / Less Sun (I / K), or push the right stick up. WarioWare: Twisted!: turn with
  the right stick or J / L. Yoshi Topsy-Turvy and Koro Koro Puzzle: tilt with
  the right stick or I / J / K / L. Drill Dozer and WarioWare rumble through
  your controller.
- Genesis / Mega Drive: battery and EEPROM saves, Realtec and SSF2 mappers,
  J-Cart 4-player games, and an automatic 3-button pad for games that need one
  (or hold Mode while the game starts). Virtua Racing (SVP chip) isn't
  supported.
- Master System / Mark III (new): .sms files (NTSC). 1 = Z, 2 = X,
  Pause = Enter, Reset = R.
- Atari 2600: nearly every bank-switching scheme, including Superchip RAM,
  3E / 3E+, DPC (Pitfall II), DPC+ (including the game's ARM code) and the
  Starpath Supercharger (no BIOS needed). The scheme is detected automatically;
  you can force one by putting it in the file name, e.g. "Game (F8SC).bin".
  CDF / CDFJ and 4A50 cartridges aren't supported yet.
- Atari 7800: .a78 headers (v3 and v4), SuperGame with extra RAM, Absolute,
  Activision, banksets and POKEY sound.
- Arcade (new in 2.4.0): RetroPixels' own emulation of four classic arcade
  boards. Pick Arcade (or just drop the file) and load the game's .zip ROM
  set, kept zipped and named like the set:
  * Puck Man / Pac-Man (puckman.zip, pacman.zip), with its wavetable sound.
  * Galaxian (galaxian.zip, galmidw.zip).
  * Space Invaders (invaders.zip), on RetroPixels' own Intel 8080 processor,
    with the cabinet's coloured screen strips (can be switched off).
  * Donkey Kong (dkong.zip), whose sound program runs on RetroPixels' own
    8035 sound processor.
  Some sounds on the real machines come from analogue circuits (Galaxian's
  sounds, Space Invaders' shots and marching beat, Donkey Kong's walk, jump
  and stomp); RetroPixels makes its own versions of those. Vertical games are
  shown upright. Coin = View button or 5, Start = Menu button or 1 (2 for two
  players), Fire / Jump = A or Z. The machine's DIP switches (coins, lives,
  bonus, difficulty) are under "Machine settings" below the game; press
  Restart after changing one. A set with missing chip files gets a list of
  what's missing; a "split" clone set needs a full (non-merged) set instead.
  RetroPixels includes no game ROMs; use sets you own.
- Arcade, Konami (new in 2.5.0), up to four players, one per controller:
  * Teenage Mutant Ninja Turtles (tmnt.zip; also tmntu, tmntua, tmht, tmntj,
    tmht2p, tmnt2pj).
  * Teenage Mutant Ninja Turtles - Turtles in Time (tmnt2.zip; also tmnt2a,
    tmnt22pu, tmht22pe, tmht24pe, tmnt22pj, tmnt24pj).
  * The Simpsons (simpsons.zip; also simpsons4pe, simpsons2p, simpsons2pa,
    simpsons2pj).
  * X-Men (xmen.zip; also xmenu, xmenua, xmenj, xmenja, xmena, xmenaa and
    the 2-player xmen2pe, xmen2pu, xmen2pj, xmen2pa), new in 2.41.0, with
    RetroPixels' own K054539 sound chip. Attack = A / Z, Jump = B / X,
    Mutant power = X / A. Coin, then press Start (or a button) to pick your
    X-Man. Settings live in the board's EEPROM; a set without its .nv file
    sets the EEPROM up by itself the first time.
  These run on RetroPixels' own 68000, Konami-2 and Z80 processors and its own
  versions of Konami's graphics and sound chips (YM2151, K007232, uPD7759,
  K053260...). If your set names its chip files differently, keep the zip
  named after the game (for example tmnt.zip) and RetroPixels matches the
  chips by name and size. Turtles in Time and The Simpsons keep their settings
  and high scores in the board's EEPROM (saved like a battery save) and have
  no DIP switches: hold Service + Start on the first controller to open the
  game's own test menu. In TMNT (4-player cabinet) a player joins by pressing
  Attack; Start does the same. In TMNT, Turtles in Time and The Simpsons,
  Attack is A or X on the controller (Z or A on the keyboard), Jump is B / X
  (since 2.41.1).
  4-player arcade games show "Choose your player" buttons above the game
  (1 Leonardo, 2 Michelangelo, 3 Donatello, 4 Raphael; or 1 Marge, 2 Homer,
  3 Bart, 4 Lisa): click one to play as that character with your keyboard
  and first controller. Other controllers move round with it. The choice is
  remembered for each game. F7 / Shift+F7 or a flick of the controller's
  right stick up goes to the next / previous player (since 2.40.1, as in
  RetroPixels Native), handy in fullscreen. Nintendo 64 and Genesis games have the same
  choice as a "👤 Player 1" button in the bar under the game.
- Arcade, more boards (new in 2.18.0), each on RetroPixels' own emulation:
  * 1941: Counter Attack (1941.zip; Capcom CP System, with RetroPixels' own
    OKI MSM6295 sound chip).
  * 1942 (1942.zip, Revision A), 1943: The Battle of Midway (1943.zip, US)
    and 1943 Kai (1943kai.zip), with RetroPixels' own AY-3-8910 and YM2203
    sound chips. 1943's protection chip isn't needed: RetroPixels answers
    the game's questions from the table in the game's own program.
  * Altered Beast (altbeast.zip; Sega System 16B).
  * Centipede (centiped.zip; trackball on the stick or arrow keys, faster
    the longer you hold it) and Asteroids Deluxe (astdelux.zip; vector
    screen drawn smoothly, explosion and thrust sounds made by RetroPixels).
    Both keep their high scores like a battery save.
  * Berzerk (berzerk.zip; high scores kept). The robots talk when the zip
    has the two speech chip files (1c and 2c, any common name); many older
    sets don't, and then the game plays without speech.
  * Vs. Castlevania (cstlevna.zip; Nintendo's Vs. System arcade version).
  Each zip can use the older file names or MAME's current ones. In
  RetroPixels.exe these new boards run inside the program itself, like the
  Nintendo 64, so they need the desktop app.
- Arcade, new in 2.19.0, each on RetroPixels' own emulation:
  * Donkey Kong Jr. (dkongjr.zip) on the Donkey Kong board, and Donkey Kong 3
    (dkong3.zip), with its two NES sound processors.
  * Galaga (galaga.zip) and Dig Dug (digdug.zip). Namco's custom input and
    sound-effect chips aren't needed: RetroPixels plays their part.
  * Double Dragon (ddragon.zip), Double Dragon II: The Revenge (ddragon2.zip)
    and Double Dragon 3: The Rosetta Stone (ddragon3.zip; up to 3 players:
    set the Players DIP switch to 3).
  * The Real Ghostbusters (ghostb.zip). The board's protection chip isn't
    needed.
  * Dragon Blaze (dragnblz.zip). Without the settings chip file RetroPixels
    makes a fresh one: the first start shows "EEP-ROM NG" for a moment while
    the game writes its default settings, then it plays.
- Arcade, new in 2.40.0, each on RetroPixels' own emulation (no MAME needed):
  * Ms. Pac-Man (mspacman.zip) and Jr. Pac-Man (jrpacman.zip).
  * Popeye (popeye.zip) and Kangaroo (kangaroo.zip). Punch is A or X on
    the controller, Z or A on the keyboard ("Punch" in Controls).
  * Mario Bros. (mario.zip), with its sound processor and the walking and
    skid sounds.
  * Kung-Fu Master (kungfum.zip) and Spartan X (spartanx.zip), with the
    board's ADPCM voices.
- Arcade, new in 2.22.0: Star Wars Trilogy Arcade (swtrilgy.zip or
  swtrilgya.zip; Sega Model 3, 1998) on RetroPixels' own Sega Model 3
  emulator, with its 3D board, sound board and MPEG music board. Nothing else
  is installed or needed (Supermodel is no longer used). See "Star Wars
  Trilogy Arcade" below.

Playing classic games
- Drop a game file on the window or click "Choose game file…". Zipped games
  open directly. A .bin file is guessed (Atari 2600, Atari 7800 or Genesis);
  click the system first if it's guessed wrong.
- The bar at the bottom of the game (move the mouse over it) has Pause,
  Restart, Fast-forward (or hold Space), volume, 🎮 Controls to change buttons,
  and 📷 screenshot.
- Atari 2600 paddle games (Kaboom!, Warlords, Super Breakout…) are detected
  automatically: steer with the left stick, fire with A.
- Save states on the controller: click and hold the right stick (R3) to save
  and the left stick (L3) to load, with the stick in the middle; flick the
  right stick left / right to change slot. Since 2.41.1 a quick stick click,
  or one while you move with the stick, does nothing, so a hard flick can't
  load a state by accident (it used to jump the game back to wherever the
  state was saved).
- Battery saves (Pokémon, Zelda…) are kept automatically. Under Save states
  you can import a .sav / .srm from another emulator or download yours.
- Put a save state file in a slot (new in 2.48.0): Game > Import state file
  into slot > Into slot 1-4, or "Import file to this slot..." under a slot in
  the Save states window (F6). The file is loaded straight away and kept in
  that slot, and that slot becomes the one 1 / Q use, so Q brings it back
  any time. If the slot already holds a state, RetroPixels asks first; a file
  that isn't a save state for this game never replaces a slot.
- Choose where saves go (new in 2.45.0): File > Change saves folder... puts
  battery saves and save states in any folder you like, such as another
  drive or a cloud-synced folder. RetroPixels offers to copy the saves you
  already have there (the old files are left where they were, and a save
  already in the new folder is never replaced). File > Use the default saves
  folder goes back to %APPDATA%\RetroPixels Native\saves. GameCube / Wii,
  Wii U, 3DS / DS and MAME keep their own saves in their own folders, as
  before.
- Save states made with an older RetroPixels (or with the previous Super
  Nintendo / Game Boy Advance / Genesis engine) can't be loaded by the new
  emulators; in-game saves can be brought over with "Import battery save…"
  (.srm / .sav files from other emulators work too).
- Nintendo 64: the left stick is the analog stick and the right stick works
  the C buttons; Xbox A / X = A / B, LT = Z, LB / RB = L / R, Menu = Start.
  On the keyboard: arrows = stick, X / Z = A / B, A = Z, IJKL = C buttons,
  TFGH = D-pad. Since the right stick is busy, change save slot with View +
  D-pad left / right and start or stop recording with View + D-pad down.
- Wii U: Xbox B / A / Y / X = the GamePad's A / B / X / Y, LB / RB = L / R,
  LT / RT = ZL / ZR, Menu / View = Plus / Minus, both sticks are the
  GamePad's (clicking them still saves and loads states, so the stick clicks
  are C / V on the keyboard). Keyboard: X Z S A, Q W, 1 2, Enter / Shift,
  H = Home, arrows = left stick, I J K L = D-pad. G switches the picture
  between the TV and the GamePad's screen. No save states for the Wii U yet.
- Atari 7800 light-gun games (Alien Brigade, Barnyard Blaster, Sentinel) start,
  but can't be aimed yet.

Archipelago (multiworld randomizers, new)
- RetroPixels works with Archipelago (archipelago.gg). It takes the place of
  the emulator and its connector: the SNI Client and the BizHawk Client from
  the Archipelago Launcher talk to RetroPixels directly, so you don't need
  SNI, BizHawk or a Lua script.
- 1. Open your patch file (for example AP_..._P1_Name.apsm, .aplttp, .apred,
     .apemerald) like any game: drop it on the window or click "Choose game
     file...".
  2. The first time, RetroPixels asks for the original ROM that the game's
     Archipelago setup guide names (a zipped ROM works too). It checks that
     it's the right one and keeps it, so the next patch for that game opens
     straight away. The patched game has its own saves, separate from the
     game without the patch.
  3. In the Archipelago Launcher start the "SNI Client" (Super Nintendo
     games) or the "BizHawk Client" (Game Boy / Color, Game Boy Advance, NES,
     Nintendo 64) and connect it to the server (for example
     /connect archipelago.gg:38281).
  4. Play. The "Archipelago" button in the bar under the game shows whether
     the client is connected; click it to see these steps.
- Already made the ROM with the Archipelago Launcher? Open the patched ROM
  instead; that works too.
- Some games need extra steps from Archipelago's own code to build their ROM
  (Kirby's Dream Land 3, Castlevania 64, Castlevania: Circle of the Moon,
  EarthBound, Mario & Luigi: Superstar Saga, Link's Awakening DX, SMZ3,
  Gauntlet Legends). RetroPixels tells you when a patch is one of them: make
  the ROM with "Open Patch" in the Archipelago Launcher, then open that ROM.
  Games that use their own connector script (The Legend of Zelda, Link's
  Awakening DX, Ocarina of Time...) aren't supported.
- RetroPixels only answers clients on this computer (127.0.0.1: port 23074
  for SNI, 43055-43059 for BizHawk) and never connects to the Archipelago
  server itself.

Wii U (PixelU, new in 2.21.0)
- Wii U games play in PixelU, RetroPixels' Wii U emulator, in the PixelU
  folder of the download. Play the games you dumped from your own Wii U.
  Encrypted discs (.wud / .wux) need their disc key, from your own console,
  in keys.txt in the PixelU\portable folder.
- Open the "Wii U" tab and click "Add games folder...". It lists .wua, .wud
  and .wux files, Wii U .iso discs and unpacked games (a folder with
  code\*.rpx). Games are played from where they are; nothing is copied.
- Click a game (or D-pad + A) to play it. It plays inside the RetroPixels
  window ("Play inside RetroPixels"; untick it for PixelU's own window), and
  fullscreen with "Start games fullscreen". "Stop game" in the bar at the top
  brings you back. The GamePad screen / TV screen button in that bar shows
  the GamePad's screen; click or touch it to touch the GamePad.
- Controls: an Xbox controller works right away as the GamePad. Keyboard:
  WASD left stick, arrow keys D-pad, T F G H right stick, L / K / I / J =
  A / B / X / Y, Q / O = L / R, E / U = ZL / ZR, Enter / Backspace =
  Plus / Minus, Home = Home. Change them in PixelU itself ("Open PixelU",
  then Options > Input settings), with its graphics settings and graphic
  packs.
- PixelU draws with Vulkan, which comes with your graphics driver. If it
  doesn't work, RetroPixels says how to update the driver and offers to play
  with OpenGL instead ("Use OpenGL instead of Vulkan" in the tab).
- PixelU keeps its settings, saves and shader caches in its own folder.
- To try it without a game, open "RetroPixels Wii U demo.rpx" from the
  download in RetroPixels Native (Wii U > Open a Wii U game...).

GameCube & Wii (PixelU's GameCube / Wii engine)
- GameCube and Wii games play in PixelU's GameCube / Wii engine,
  PixelU\wii\PixelU-Wii.exe in the download (new in 2.21.0: it replaces
  Dolphin, so there's nothing to download). A Dolphin you installed yourself
  isn't used for games any more; the first time a game starts, your Dolphin
  settings, memory cards and Wii saves are copied over (nothing is
  overwritten).
- Wii games need the keys file from your own Wii, because Nintendo's keys
  aren't included: the keys.bin that BootMii saves next to nand.bin when it
  backs up the console, or the console's otp.bin. Put it in
  PixelU\wii\User\Wii (RetroPixels Native asks for it before the first Wii
  game and can find it on your PC). GameCube games don't need it.
- The "GameCube" and "Wii" tabs (the Wii tab includes WiiWare) find your
  games automatically (it reads each disc, so PC and PS2 .iso files are
  skipped). WiiWare add-on (DLC) .wad files aren't listed; opening one says
  how to install it.
- Click a game (or D-pad + A) to play it. It plays right inside the RetroPixels
  window, and with "Start games fullscreen" ticked the RetroPixels window goes
  fullscreen. Use "Stop game" in the bar at the top to come back to your
  library. Untick "Play inside RetroPixels" to have the engine open in its
  own window. The first time,
  your Xbox controller is set up as the GameCube controller and as a Wii Remote
  + Nunchuk (Wii pointer = right stick, shake = RB). Your own controller
  settings are never replaced unless you click "Reset to Xbox layout".
- The main graphics settings are on the right of both tabs (they're shared;
  in RetroPixels Native: GameCube / Wii > PixelU settings).
- Resolution: games play at 3x (1K / 1080p) unless you choose another one
  (new in 2.27.0). The one you choose is kept for every game and also after
  you update RetroPixels to a new folder: it's saved in
  %APPDATA%\RetroPixels\gamecube-resolution.txt and put into the engine's
  settings before each game. If you had already set a higher one, that's kept.
  Save states: Shift+F1 saves, F1 loads.

3DS and DS (PixelDS)
- The 3DS / DS tab holds your Nintendo 3DS and DS games in one list. Click
  "Add games folder..." and pick the folder with them, then click a game.
- 3DS and DS games play in PixelDS, RetroPixels' own emulator for both
  (DS since 2.29.0, 3DS since 2.32.0 and by default since 2.34.0). PixelDS
  is new code written for RetroPixels, with no code from melonDS, Azahar or
  any other emulator (docs/pixelds.md), and it is the only DS / 3DS
  emulator in the download. Keep the PixelDS folder next to RetroPixels.exe.
- PixelDS needs no BIOS or firmware files. It plays DS games with 2D
  and 3D graphics (3D new in 2.30.0), sound, touch, saves and save states.
  PixelDS keys: arrows, X=A, Z=B, S=X, A=Y, Q=L, W=R, Enter=Start,
  Shift=Select, the mouse is the stylus. F5 saves a state, F8 loads it,
  F6/F7 pick the slot (ten per game), P pauses and resumes, F11 or
  Alt+Enter is fullscreen, Ctrl+R restarts. The same are in PixelDS's
  menu bar (Game: Pause, Restart, Fullscreen; Save states: Save, Load
  and the slot). Save states work for DS and 3DS games (3DS since
  2.36.0). While a game is paused nothing runs: no sound, and the
  recording leaves the pause out. A controller's left-stick click pauses
  too. Recordings hold only the game's own sound, never other sounds
  from your PC. Since 2.37.0 the window also has buttons above the
  screens: Pause, Save state, Load state and Stop recording (in
  fullscreen they appear when you move the mouse). Stop recording ends
  the recording at once; the video is saved when you close the game.
  An Xbox controller works straight away, for DS and 3DS games: A / B /
  X / Y by position (Xbox B = A, A = B, Y = X, X = Y), LB / RB = L / R,
  Back = Select, Menu = Start, the D-pad and left stick the D-pad (on the
  3DS the left stick is the circle pad and LT / RT are ZL / ZR); the right
  stick moves a stylus pointer and RT (DS) or R3 touches, and the
  left-stick click (L3) pauses. Saves are game.sav next to the game.
- 3DS files: .3ds, .cci, .cxi, .3dsx (and .zcci, .zcxi, .z3dsx) and .cia.
  They must be decrypted dumps. PixelDS plays a .cia directly, with no
  installing. PixelDS's 3DS keys:
  arrows = circle pad, I/J/K/L = D-pad, E = ZL, R = ZR, the rest as for
  DS games; its 3DS SD card, saves and log.txt are in
  %APPDATA%\RetroPixels\PixelDS\3DS.
- DS files: .nds, .dsi, .srl. DS games play without a BIOS.
- Games start fullscreen in PixelDS's own window; untick "Start games
  fullscreen" to play in a window. Close PixelDS to come back.
- RetroPixels Native: the 3DS / DS menu does the same.
- Recording (new in 2.34.0): with "Record games automatically" on (the
  default), 3DS and DS games played in PixelDS are recorded from their
  start, as other games are; the .mp4 is saved in the Recordings folder
  when the game ends. Recording needs ffmpeg (RetroPixels downloads it).
  Since 2.34.2 these recordings are high quality by default: PixelDS saves
  the screens losslessly while you play, and the .mp4 is scaled up with
  crisp pixels to 1080p or more (DS 768x1152, 3DS 1200x1440), H.264 at
  near-lossless quality with 256 kbps AAC sound.

Arcade games in MAME (any version)
- RetroPixels' own arcade emulators play the games listed above. Every other
  arcade game plays in MAME, in whichever MAME version you choose: ROM sets
  have to match the MAME version they were made for, so each game can use
  its own.
- MAME is built in: the RetroPixels download has a MAME folder with the MAME
  team's own official Windows release of MAME, unchanged (downloaded from
  github.com/mamedev/mame, checked against GitHub's SHA-256 checksum, not
  rebuilt or patched; its source code is attached to the RetroPixels
  release). It shows as "MAME 0.xxx (built in)" and is the default when you
  have no other MAME. Put your ROM sets in the MAME\roms folder, or add your
  own ROM folder.
- Open the "Arcade (MAME)" tab. Add MAME: "Add MAME..." for a mame.exe you
  have (any version), "Find MAME on this PC", or pick a version under
  "Download a MAME version". Downloads are the MAME team's official Windows
  releases from github.com/mamedev/mame (checked against GitHub's checksum),
  each unpacked into its own "MAME 0.xxx" folder next to RetroPixels.exe, so
  versions never replace each other. Add as many as you like; "Make default"
  picks the one games use unless you choose another.
- "Add ROM folder..." with your ROM sets (tmnt.zip, sf2.zip...). The library
  lists them by their full names. Next to each game, choose the MAME version
  it plays in, then Play. "Open a game file..." plays a set from anywhere.
- The game plays inside the RetroPixels window; "Stop game" in the bar at
  the top brings you back. Untick "Play inside RetroPixels" to use MAME's own
  window (and MAME's own settings, such as fullscreen).
- If a game doesn't start, the tab shows MAME's reason (for example missing
  ROM files) so you can try another version for it.
- RetroPixels asks each MAME version you have which games it plays (MAME's
  own -verifyroms, once per game) and shows "Plays in MAME 0.xxx", or
  "Won't start" and the versions that do play it. A game its default version
  can't play starts in one that can, unless you chose a version for it. Old
  ROM sets often lack chips newer MAME versions need: those play in an older
  MAME version, or with an up-to-date set.
- MAME's keys: 5 coin, 1 start, arrows, Ctrl / Alt / Space buttons, Tab MAME's
  menu, P pause, Shift+F7 / F7 save / load state, Esc quit. Xbox controllers
  work too. Each MAME keeps its own settings and saves in its folder.
- The MAME list is kept in %APPDATA%\RetroPixels\mame.json and shared with
  RetroPixels Native.

Star Wars Trilogy Arcade (Sega Model 3)
- New in 2.22.0: it plays on RetroPixels' own Sega Model 3 emulator, built
  into RetroPixels.exe and RetroPixels Native, like the other arcade games.
  Nothing else needs to be installed: no Supermodel, on your PC or in the
  RetroPixels folder.
- You need your own ROM set: swtrilgy.zip or swtrilgya.zip (keep it zipped;
  a swtrilgya.zip that isn't merged needs the files of swtrilgy.zip added
  into it). Open it like any arcade game: drop it on the window, choose it
  in the Arcade system, or in RetroPixels Native, File > Open game.
- Controls: the mouse and the Xbox controller both work, with nothing to
  turn on, and whichever you moved last aims. The mouse aims where it points
  over the picture; the left button fires, the right button is the yoke's
  thumb button (the Force). The controller's left stick aims like the
  arcade's flight yoke, and the d-pad or arrow keys aim too (further the
  longer you hold them). Fire is the trigger, Button 1 is the thumb button,
  plus Coin, Start (1P) and Service. Change them in Controls like any
  arcade game.
- Flight stick feel (new in 2.23.0, on by default, as with Supermodel in
  2.21.0): the thumbstick aims like the arcade's yoke, steady and precise
  near the centre, full movement at the edge, the corners reachable, and
  the aim glides like the yoke's weight and spring. Change it in the game's
  machine settings: "Flight stick feel" (On / Off), "Flight stick
  smoothness" (Off, Light, Medium, Heavy) and "Stick up / down" (up climbs,
  or up dives like a flight yoke).
- High scores and the game's settings are kept like a battery save.
  Save states aren't available for this game yet.
- It needs a fast PC: the 3D board is drawn on the processor's cores.

RetroPixels SNES Debugger (new in 2.26.0)
- RetroPixels-SNES-Debugger.exe comes in the download, next to the
  programs. It opens by itself when a SNES game starts, in RetroPixels.exe
  and RetroPixels Native. Turn that off below the game in RetroPixels.exe,
  or in RetroPixels Native's Options menu ("Open the SNES Debugger with SNES
  games").
- Play to the screen you want (the first level, say) and press "Capture
  now" (or "Capture in 5 s", then go back to the game). It saves the video
  memory (VRAM), the colours (CGRAM), work RAM and every DMA transfer the
  game made, with its ROM source address.
- Pick a background layer (BG1-BG4): the debugger draws it as the game has
  it and says where its tiles, tilemap and palettes are in the ROM (file
  offset and SNES address, and which transfer and code loaded them).
- "Choose picture..." (a PNG), "Make preview", "Save patched ROM...": your
  picture goes in that layer, reduced to the SNES's colour limits (new
  palettes, or the game's own colours), and the patched ROM plays in
  RetroPixels. When the picture needs more tiles than the game had room
  for, they move to free space in the ROM and the game's transfer is
  repointed there (or similar tiles are merged).
- It works on what the ROM holds as it is: title screens and fixed
  backdrops. Compressed graphics and scrolling level maps can't be swapped
  in place (it says so). Your original ROM file is never changed.
- docs/snes-debugger.md in the source explains the files and how it works.

Recording games
- Every game is recorded automatically as .mp4, from the start of the game
  to the end: classic consoles, arcade, Wii U, GameCube, Wii and MAME
  (one setting for all of them, on unless you turn it off in the
  Recordings tab, or untick "Record games automatically").
- For GameCube and Wii, the engine itself saves the game's picture and
  sound while you play, and
  RetroPixels makes the .mp4 from them when the game ends. So the video shows
  only the game - no mouse pointer, no other windows, no black bars - with
  only the game's sound (not Discord, music, etc.), and it plays back smoothly
  even if the game slowed down for a moment.
- Making the video takes a little while after a long game; "Saving the
  recording..." shows meanwhile. Keep RetroPixels open until it's done.
  The engine's raw files (in its Dump folder) are big - about 15 GB an hour -
  and are deleted once the .mp4 is saved, so keep some free disk space.
- Stop recording in the bar at the top stops the video at that point; Record
  starts a new video from then on. The engine can only start saving a game as it
  starts, so with automatic recording off the button says "Record next game".
- While recording, the bar at the top shows REC.
- Videos are saved to Videos\RetroPixels (change it in the Recordings tab).
  If something goes wrong, details are in
  Videos\RetroPixels\logs\last-recording.log.
- The first time, RetroPixels asks to download ffmpeg (a free video encoder,
  about 190 MB, from github.com/BtbN/FFmpeg-Builds). Click "Download ffmpeg"
  (if you don't, it's downloaded when a recorded game ends);
  it's checked against its published checksum and saved in an "ffmpeg" folder
  next to RetroPixels.exe. It uses your NVIDIA / AMD / Intel graphics card for
  encoding when it can. ffmpeg is GPL-licensed; its licence is saved with it.
- Classic-console and arcade games: with automatic recording off, press
  ● Record above the game (or hold the right stick down for a second). The
  video holds only the game's picture at its own shape (no black bars,
  buttons or messages) and only the game's sound.

RetroPixels Native
RetroPixels-Native.exe is RetroPixels rebuilt without a web browser inside,
so OBS Studio's Window Capture works with any capture method (or use Display
Capture). Since 2.42.0 it is the only RetroPixels program. Its start screen
has RetroPixels.exe's tabs: Classic consoles (click a system card to open a
game for it), GameCube, Wii, Wii U, 3DS / DS and Arcade (MAME), each a grid
of your games with box art (Add games folder..., then click a game, or use
the D-pad and A; LB / RB or Ctrl+Tab change tabs), and Recordings. It plays Super Nintendo, NES, Atari 2600,
Master System, Game Boy / Game Boy Color, Atari 7800, Sega Genesis / Mega
Drive, Game Boy Advance and Nintendo 64 games, and the arcade games (Pac-Man,
Galaxian, Space Invaders, Donkey Kong, TMNT, TMNT: Turtles in Time, The
Simpsons, 1941, 1942, 1943, 1943 Kai, Altered Beast, Asteroids Deluxe,
Berzerk, Centipede and Vs. Castlevania), Wii U and GameCube / Wii games
through PixelU, MAME games and Star Wars Trilogy Arcade: every system
RetroPixels.exe played. RetroPixels Native is for Windows only. Its settings
and saves are in %APPDATA%\RetroPixels Native, unless you chose another saves
folder with File > Change saves folder (RetroPixels.exe's were kept apart and
are left where they were).
- Starting a game: drag the game file onto the window, or File > Open game...
  (Ctrl+O). .sfc, .smc, .nes, .a26, .sms, .gb, .gbc, .a78, .md, .gen, .smd, .gba, .agb,
  .z64, .n64, .v64 and .bin files work, also inside .zip and .7z files.
  Arcade games: open the game's .zip ROM set and keep it zipped (a .7z works
  too); the game is found from the names of the files inside, so the zip can
  have any name. If chip files are missing or the wrong size, it says which;
  clone sets need a full (non-merged) set. Upright-cabinet games are shown
  upright.
  File > Recent games lists the last ten.
- Double-clicking game files: RetroPixels Native tells Windows which game
  files it opens, so it's offered in File Explorer's "Open with". Windows 11
  still asks once per file type: pick RetroPixels Native and "Always"
  (Options > Open game files with RetroPixels Native explains it). A game
  opened while RetroPixels Native is running goes to that window.
- Save states: 1 saves to the chosen slot and Q loads it (since 2.49.0;
  F2 / F4 still work too). So that no game takes those keys, their old
  default jobs moved: Q / W = L / R is now W / E (SNES, GBA, N64, Wii U),
  the Genesis's X / Y / Z are W / E / R, the Atari difficulty switches are
  2 / 3 (and Colour / B&W 4), Wii U ZL / ZR are 2 / 3, and arcade Start is
  Enter. Controls you changed yourself are kept, but 1 and Q always save and
  load.
- Keys: arrow keys move. NES: X = A, Z = B,
  Enter = Start, Shift = Select. Atari 2600: Z, X or Space = Fire, Enter =
  Reset, Shift = Select, 2 / 3 = left / right difficulty switch, 4 = Colour /
  B&W switch. Master System: Z = button 1, X = button 2, Enter = Pause,
  R = console Reset. Game Boy / Color: X = A, Z = B, Enter = Start, Shift =
  Select. Atari 7800: Z = button 1, X = button 2 (one-button games take
  either), Enter = Pause, Shift = Select, R = Reset, 2 / 3 = difficulty
  switches. Genesis: A = A, S = B, D = C, W / E / R = X / Y / Z, Enter =
  Start, Shift = Mode. Game Boy Advance: X = A, Z = B, W / E = L / R, Enter =
  Start, Shift = Select. Nintendo 64: X = A, Z = B, A = Z, Enter = Start,
  W / E = L / R, arrow keys = analog stick (pushed all the way), T F G H =
  D-pad, I J K L = C buttons. Change them in Options > Controls... (one set
  per system).
- Xbox controllers work automatically, up to four (one per player). Xbox A /
  B are the NES's B / A, as on the original pad; the left stick moves too.
  Atari paddle games: turn the paddle with the left stick, or tick Options >
  "Mouse turns the paddle" and move the mouse across the picture (the left
  mouse button is Fire).
- P pauses, M mutes, hold Tab to fast-forward, Ctrl+R resets, F11 or
  Alt+Enter switches fullscreen (Esc leaves it). Window size (1x to 5x),
  volume and smooth or sharp pixels are in the Options menu.
- Game Boy: games with a clock keep counting real time between sessions;
  rumble cartridges shake the Xbox controller; tilt cartridges (Kirby Tilt 'n'
  Tumble, Command Master) tilt with the right stick or the I J K L keys.
- Genesis: pads are 6-button; if an older game misbehaves, hold Mode while it
  starts to use a 3-button pad (known games switch automatically). J-Cart
  games: controllers 3 and 4 play as players 3 and 4. European games run at
  50 fps, as on the console. Virtua Racing isn't supported (as in
  RetroPixels.exe). Genesis save states don't carry over from RetroPixels.exe.
- Game Boy Advance: no BIOS file is needed. Games with a clock read your
  computer's clock. Boktai (sunlight): I / K or the right stick set the sun.
  WarioWare: Twisted! (gyro): right stick or J / L, and it rumbles. Yoshi
  Topsy-Turvy and Koro Koro Puzzle (tilt): right stick or I J K L. Drill Dozer
  rumbles.
- Nintendo 64: on an Xbox controller A = A, X = B, LT = Z, LB / RB = L / R,
  left stick = analog stick, right stick = C buttons; up to 4 controllers.
  Because the right stick is the C buttons, recording from the controller is
  View + D-pad down. Battery saves use the same .sav format as
  RetroPixels.exe (plain .eep / .sra / .fla / .mpk files work too); save
  states made in RetroPixels.exe load here. No Rumble Pak (as in
  RetroPixels.exe).
- Arcade keys: Coin = 5 or C (controller: View), Start = 1 or Enter
  (controller: Menu), Start 2P = 2, Coin 2 = 6, Service = 9, Button 1 /
  Attack = Z (controller A), Button 2 / Jump = X (B), Button 3 = A (X),
  Button 4 = S (Y); arrows or the left stick move.
- Choose your player (new in 2.40.2): when TMNT, Turtles in Time, The
  Simpsons or Double Dragon 3 starts, a "Choose your player" window shows
  one tile per player (Leonardo, Michelangelo, Donatello, Raphael...). Click
  one, press 1-4, or use the arrows / D-pad and Enter / A; Esc or B keeps
  last time's. These games play in RetroPixels' own emulation even when
  started from the Arcade (MAME) list, since MAME has no player choice.
- Arcade Player menu: in TMNT, Turtles in Time, The Simpsons and Double
  Dragon 3, the Player menu on the menu bar picks who you play: Player 1
  (Leonardo) to Player 4 (Raphael), or Marge, Homer, Bart and Lisa. F7 /
  Shift+F7 or a flick of the controller's right stick up goes to the next /
  previous player (since 2.39.1), and the title bar says who you are when
  the game starts. The keyboard and first controller play as that player
  and the other controllers move round with it. It is remembered per game.
- Load state (Q, or the controller's left stick click) with nothing saved
  in the slot says so in the title bar instead of a popup (since 2.39.1).
- Arcade machine settings: Game > Machine settings changes the board's DIP
  switches (coins, lives, difficulty and so on). They are kept per game; press
  Reset (Ctrl+R) after changing one. Turtles in Time and The Simpsons keep
  their settings and high scores in the board's EEPROM, saved like a battery
  save.
- Super Nintendo keys: X = A, Z = B, S = X, A = Y, Q / W = L / R, Enter =
  Start, Shift = Select; on an Xbox controller the buttons sit where the
  Super Nintendo pad has them (Xbox B = A, A = B, Y = X, X = Y, LB / RB =
  L / R). Every cartridge chip RetroPixels.exe supports works (SA-1, Super
  FX, DSP-1 to DSP-4, ST010, ST011, ST018, Cx4, S-DD1, SPC7110, OBC1, S-RTC).
  DSP-3, DSP-4, ST010, ST011 and ST018 games need your own dump of the chip's
  program (dsp3.rom, dsp4.rom, st010.rom, st011.rom, st018.rom); the first
  time, RetroPixels Native asks for the file and keeps it in
  %APPDATA%\RetroPixels Native\firmware. DSP-1 and DSP-2 games work without
  it.
- Archipelago: open your patch file (.apsm, .aplttp, .apred, .apemerald and
  others) with File > Open game or drop it on the window. The first time,
  RetroPixels Native asks for the original ROM named in that game's
  Archipelago setup guide, checks it, and remembers it. Patched games keep
  their own saves. While the game runs, start the SNI Client (Super Nintendo)
  or the BizHawk Client (Game Boy / Color, Game Boy Advance, NES, Nintendo
  64) from the Archipelago Launcher; it finds RetroPixels Native by itself
  on this computer (127.0.0.1, port 23074 for SNI, 43055-43059 for BizHawk).
  SNI, QUsb2Snes and BizHawk aren't needed. The title bar and Game >
  Archipelago show whether the client is connected; Help > Archipelago walks
  through the steps.
- Not in the test build yet (as in RetroPixels.exe, or still to come): Game
  Gear, the Atari 7800's SOUPER cartridges, YM2151 sound and high-score
  cartridge saves.
- Start screen: with no game running, the window shows a drop target, an
  Open game button, your recent games (click one, or use the arrow keys and
  Enter, or the controller's D-pad and A), and a controller check that lights
  up the buttons you press.
- Save states: four slots per game. 1 (or F2) saves to the chosen slot, Q (or F4) loads it,
  F3 / Shift+F3 picks the next / previous slot (Game > State slot shows
  them with their times); Ctrl+Z undoes the last load. Game > Save states
  (F6) shows all four with a picture of each, and exports, deletes or
  imports state files. Controller: click the right stick to save, the left
  stick to load, flick the right stick left or right to change slot (Nintendo
  64: View + D-pad left / right). Save states from earlier test builds are
  slot 1.
- Battery saves: Game > Battery save imports a .sav / .srm from another
  emulator (or one exported from RetroPixels.exe with "Download battery
  save"); the game restarts, and the old one is kept as a .bak file. Export
  saves the game's battery save as a .sav. Dropping a .sav or .state file on
  a running game imports it.
- Screenshots: F12 (Game > Screenshot) saves only the game's picture to
  Pictures\RetroPixels.
- .bin files: File > "Open .bin files as" picks the system instead of
  guessing.
- Options > Controller rumble turns rumble off. Record > Quality, Change
  recordings folder and Recent recordings work as in RetroPixels.exe's
  Recordings tab. Help > Keys and shortcuts (F1) lists every key.
- Wii U (PixelU): Wii U > Open a Wii U game... (.wua .wud .wux .iso .rpx),
  or drop the file on the window. The game plays inside this window;
  Wii U > Show the GamePad screen switches to the GamePad's screen (touch it
  with the mouse or a finger), and Wii U > Open PixelU sets up controllers
  and graphics.
- GameCube and Wii (PixelU's GameCube / Wii engine): .iso .gcm .rvz .wbfs
  .ciso .gcz .wia and WiiWare .wad. Before the first Wii game it asks for
  the keys file from your own Wii (keys.bin from BootMii's NAND backup, or
  otp.bin), and can look for it on this PC. GameCube / Wii > Library lists the games in your games folders (search,
  filter, sort; double-click, Enter or controller A plays). Games inside a
  .zip or .7z must be unpacked first. The game plays inside the RetroPixels
  Native window, so OBS can capture it. F11 or Alt+Enter: fullscreen; Esc:
  leave fullscreen; F9: start or stop recording; Alt+F4: stop the game. The
  mp4 is saved when the game ends. The menu also has Game volume, PixelU
  settings, Map controller buttons, Set up Xbox controller and Controller
  layout. Map controller buttons... sets every button of GameCube
  controllers 1-4 and Wii Remotes 1-4 (with a Nunchuk or Classic
  Controller): pick a button, click Press to set and press the controller
  button, move the stick or press the key. Each controller can play on an
  Xbox controller or the keyboard and mouse. Save states are the engine's:
  Shift+F1 saves, F1 loads.
- Arcade games in MAME (any version): Arcade (MAME) > Library and MAME
  versions lists your MAME versions (Add MAME..., Find on this PC, or
  Download an official version), your ROM folders and your games, with the
  version each game plays in ("Play this game in"). It shares its list with
  RetroPixels.exe. Games play inside this window, so OBS captures them;
  F11 / Alt+Enter: fullscreen, Esc: leave fullscreen, Arcade (MAME) > Stop
  game to come back. A zipped arcade game RetroPixels' own emulators don't
  have is offered to MAME when you open it.
- Recording: every game is recorded automatically (Record > Record games
  automatically, on by default). F9 (or Record > Start recording, or hold
  the right stick down for a second) starts and stops it. The video is only the game's picture and
  sound - no window, menus or mouse pointer - saved as .mp4 in
  Videos\RetroPixels (Record > Open recordings folder). It uses the same
  ffmpeg as RetroPixels.exe; if there isn't one yet, it offers to download it.
- OBS Studio: add a Window Capture of RetroPixels Native (Game Capture is for
  3D games and doesn't apply here).
  Its title also shows the game, so set Window Match Priority to "Match
  title, otherwise find window of same executable". Messages like "State
  saved" show in the title bar only, never on the picture.
- Kept in %APPDATA%\RetroPixels Native: settings.json, and saves\<system>\
  with each game's battery save (.sav) and save states (.state, slots 2-4 as
  .slotN.state) with a .png picture of each.
- The version shows in the title bar and in Help > About.

RetroPixels for Android
RetroPixels for Android (Android 7 or newer) plays the same systems as
RetroPixels Native: NES, Super Nintendo, Game Boy / Color, Game Boy Advance,
Nintendo 64, Genesis, Master System, Atari 2600, Atari 7800 and the arcade
games. It uses the same emulators, written for RetroPixels. It's new and
hasn't been tried on a real phone yet, so tell us how it runs.
- Installing: download RetroPixels-<version>.apk from the release onto the
  phone and open it. Android asks once to allow installing apps from your
  browser or file manager; allow it, then Install. Every RetroPixels APK is
  signed with the same public key, so a newer one installs over the old one
  and keeps your saves. (The key is public on purpose: it only lets updates
  install over each other and doesn't prove who built an APK.) Uninstalling
  removes the saves, so export battery saves you want to keep first
  (menu > Battery save > Export).
- Playing: tap Open game and pick a game file (.nes .sfc .smc .gb .gbc .gba
  .z64 .n64 .v64 .md .gen .smd .sms .a26 .a78 .bin, also inside .zip and
  .7z), or open or share a game file with RetroPixels from another app.
  Arcade games: open the game's .zip ROM set, kept zipped. Recently played
  games are listed on the start screen. Super Nintendo games with DSP-3,
  DSP-4, ST010, ST011 or ST018 chips ask once for your dump of the chip's
  program; none are included. Archipelago patch files open too, asking once
  for the original ROM.
- Controls: on-screen buttons for each system (D-pad left, buttons right,
  the menu button at the top). They hide while a controller is used.
  Bluetooth and USB controllers work right away, up to four players, with
  the same button layout as RetroPixels Native on an Xbox controller;
  keyboards use Native's keys (arrows, X / Z, Enter, Shift; 5 = Coin and
  1 = Start in arcade games). Change them in Settings > Controls.
- Back, Esc or the controller's Home / Mode button opens the menu: pause,
  fast-forward, four save-state slots and Undo last load, reset, volume,
  machine settings (DIP switches), player, battery save export / import,
  sharp or smooth pixels, quit. Clicking the right stick saves a state, the
  left stick loads it; hold Tab on a keyboard to fast-forward. The game
  pauses and saves when you leave the app.
- Not in the Android app: Wii U, GameCube and Wii games, MAME, Star Wars
  Trilogy Arcade, video recording (Android's screen recorder works) and
  Archipelago server connections (use RetroPixels Native on a computer for
  those). Nintendo 64 may be slow on older phones.
- Building it yourself: download RetroPixels-Android-Studio-<version>.zip,
  unzip it, and in Android Studio choose File > Open and pick its "android"
  folder. Then Build > Build App Bundle(s) / APK(s) > Build APK(s), or Run
  with a phone connected. The emulator engine is already built in the zip;
  if Go (go.dev) is installed, the build rebuilds it from the Go sources
  included. From the full source code, open the android folder the same
  way; Go is needed then, because the engine is built during the build.

Where things are kept
- Save states and battery saves: inside RetroPixels's own browser profile
                 (%LOCALAPPDATA%\RetroPixels\BrowserProfile)
- Settings:      %APPDATA%\RetroPixels\config.json (MAME: mame.json;
                 GameCube / Wii resolution: gamecube-resolution.txt)
- Recordings:    Videos\RetroPixels
- MAME sets:     %LOCALAPPDATA%\RetroPixels\MAME sets (ROM sets put
                 together for MAME from your zips; safe to delete)
- Box art:       %LOCALAPPDATA%\RetroPixels\boxart (covers downloaded
                 for the libraries; delete it to fetch them again)
- Wii U:         PixelU\portable (PixelU's settings, saves and keys.txt)
- GameCube / Wii: PixelU\wii\User (settings, memory cards, Wii saves and
                 the Wii keys file in its Wii folder)


Credits & licences
- RetroPixels' own code was written for this project and uses no copied code:
  the program, its screens, and its NES, Super Nintendo, Game Boy / Game Boy
  Color, Game Boy Advance, Nintendo 64, Sega Genesis, Atari 2600, Atari
  7800 and arcade emulators - including the 6502, 65C816, SPC700, Game Boy,
  ARM7TDMI, 68000, Z80, Intel 8080, 8035, Konami-2 and N64 (VR4300 and RSP) processors, the graphics and sound
  chips (S-DSP, YM2612, PSG...), the cartridge hardware, and replacements
  for the Game Boy Advance BIOS, the SNES sound start-up program and the N64
  boot program, so no Nintendo or Sega code is used. It uses only Go's
  standard library. Version 2.3.0 was checked file by file for code that
  followed other emulators too closely, and those parts were rewritten. Lists
  of facts about particular games (which save chip or controller a game uses)
  and measured hardware values are still facts others have published too.
  The DSP-3, DSP-4, ST010, ST011 and ST018 chip programs are never included;
  you supply your own.
- The engines in the download's folders are separate programs (see "What's
  in the download"). PixelU and PixelU-Wii started from Cemu's and Dolphin's
  code and have been rewritten as RetroPixels' own code; since 2.46.0 no
  Cemu or Dolphin code, and no GPL or LGPL library, is left in them. Their
  source is in the RetroPixels source, in pixelu and pixelu\wii;
  docs/pixelu-original.md and docs/pixelu-wii-original.md explain the
  rewrite, and pixelu\THIRD_PARTY.md and pixelu\wii\COPYING list the
  third-party libraries, fonts and data they use under those projects' own
  (permissive) licences. The rewrites were done by people who had read the
  original code, so they are not "clean room" rewrites;
  tools/verbatim-audit.py checks that no code was copied. The built-in MAME
  is unchanged, with its source attached to each release. PixelDS
  (cores/pixelds, new in 2.29.0) is RetroPixels' own code, written new
  without any melonDS or Azahar code (docs/pixelds.md). Thanks to the
  Cemu, Dolphin and MAME teams, and to the DS and 3DS emulator authors
  whose public documentation of the hardware PixelDS was checked against.
- The Sega Model 3 emulator (cores/model3, new in 2.22.0) is RetroPixels'
  own, checked against Supermodel (https://github.com/trzy/Supermodel; thanks
  to The Supermodel Team and to ElSemi). Since 2.46.0 its sound chips, music
  board and MP3 decoder are RetroPixels' own code too (they used to follow
  Supermodel's GPL code and minimp3). One part is MAME's: its decryption
  chip (BSD-3-Clause, cores/model3/NOTICE.txt).
- RetroPixels' older Go Wii U emulator (wiiu, from 2.20.0, no longer used by
  the Wii U tab) had some Go rewrites of Cemu files under the Mozilla Public
  License 2.0; since 2.46.0 those are RetroPixels' own code as well.
- It works together with separate programs that keep their own licences and
  are not part of RetroPixels:
  * ffmpeg (GPL): video encoding for recordings; downloaded on request from
    github.com/BtbN/FFmpeg-Builds. Its licence is saved next to it.
  * MAME (GPL-2.0+, by the MAME team): the official release that comes in the
    MAME folder, your own installs, or official releases RetroPixels
    downloads for you from github.com/mamedev/mame (all unchanged; a note
    with its licence and where to get its source is saved in its folder, and
    the built-in version's source code is attached to each RetroPixels
    release). Launched by RetroPixels and shown inside its window. MAME's
    source code: https://github.com/mamedev/mame
- Nintendo, GameCube, Wii, Xbox, Sega, Genesis and Atari are trademarks of
  their owners, named only to describe what the program works with.
  RetroPixels isn't connected with or endorsed by any of them.
