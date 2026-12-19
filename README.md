<p align="center"><img src="docs/images/icon.png" alt="" width="96" height="96"></p>

<h1 align="center">RetroPixels</h1>

<p align="center">
  Classic consoles and arcade games for Windows, on emulators written from scratch.
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Shredder565/RetroPixels?label=release&sort=semver"></a>
  <img alt="Platform: Windows 10/11 x64" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0078d4">
  <img alt="Go 1.24" src="https://img.shields.io/badge/go-1.24-00add8">
  <a href="../../actions/workflows/ci.yml"><img alt="Build" src="https://github.com/Shredder565/RetroPixels/actions/workflows/ci.yml/badge.svg"></a>
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#supported-systems">Systems</a> ·
  <a href="#building-from-source">Build</a> ·
  <a href="#support-development">Donate</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <img src="docs/images/playing.png" alt="RetroPixels playing a Genesis homebrew game" width="820">
</p>

RetroPixels is a single Windows program, `RetroPixels-Native.exe`, that plays games from eleven classic systems and a set of
arcade boards. Every emulator in it (the CPUs, graphics and sound chips, cartridge hardware and the
arcade boards) is RetroPixels' own code. It runs offline and needs no BIOS files for the built-in
systems. GameCube and Wii games play in PixelU-Wii, RetroPixels' own GameCube / Wii engine (it
started from [Dolphin](https://dolphin-emu.org/) and has been rewritten), shown inside the
RetroPixels window.

> RetroPixels does not include any games, ROMs, BIOS or firmware. Use copies of games you own.

## Features

- **One program, one window** (2.42.0). `RetroPixels-Native.exe` is RetroPixels; the old
  `RetroPixels.exe` (the app in a built-in web browser) is gone. Its start screen has the tabs
  RetroPixels.exe had: Classic consoles, GameCube, Wii, Wii U, 3DS / DS, Arcade (MAME) and Recordings,
  with the system cards and every library as a grid of box art. Drop a game file on the window;
  zipped games open directly and the system is detected from the file.
- **Walkthrough mode** (2.43.0, Metroid on the NES so far). Press **F8** and an arrow at the bottom
  of the picture points the way to your next goal, with the goal named next to it. It reads where
  you are and what you've collected from the game's memory as you play, and moves on to the next
  goal by itself. See `internal/walkthrough`.
- **Xbox controllers work out of the box**, with per-system button remapping, rumble and analog
  sticks where the game uses them. Up to four players.
- **Choose your player** in 4-player arcade games: play as Leonardo, Michelangelo, Donatello or Raphael,
  or Marge, Homer, Bart or Lisa, from buttons above the game.
- **Recording that captures only the game.** Videos contain just the game picture and sound, with
  no window borders, cursor, black bars or other apps.
- **Saves handled for you.** Battery saves are kept automatically; save states with undo; import
  `.sav` / `.srm` files from other emulators. New in 2.45.0: **File > Change saves folder…** puts
  battery saves and save states in any folder you pick (another drive, a synced folder), and offers
  to copy the saves you already have. New in 2.48.0: **Game > Import state file into slot** (or
  **Import file to this slot…** in the Save states window) loads a `.state` file and keeps it in
  slot 1–4, so F4 brings it back. New in 2.49.0: **1 saves a state and Q loads it** (F2 / F4 still work).
- **Cartridge hardware** emulated in software: SNES Super FX, SA-1, DSP-1/2, Cx4, S-DD1, SPC7110;
  about 120 NES mappers and the Famicom sound chips; Game Boy MBC1–7, HuC1/3, TAMA5; GBA sensor
  carts; Atari 2600 bank-switching including DPC+ and the Supercharger.
- **SNES Debugger** (`RetroPixels-SNES-Debugger.exe`, new in 2.26.0). Opens alongside SNES games,
  captures VRAM, CGRAM, WRAM and every DMA transfer with its ROM source, finds where a background's
  tiles, tilemap and palettes are in the ROM, and swaps the background for your own picture
  (colour reduction to the SNES's palettes, relocation to free ROM space and repointing when the
  new tiles don't fit). See [docs/snes-debugger.md](docs/snes-debugger.md).
- **Archipelago multiworld randomizers.** Open an Archipelago patch file and play; the Archipelago
  SNI Client and BizHawk Client connect to RetroPixels directly.
- **GameCube and Wii** in PixelU-Wii, RetroPixels' own engine, with a library, volume control and
  automatic recording. New in 2.46.0: it has its own game window (no Qt) and installs WiiWare
  games and add-ons (GameCube / Wii > Install a WiiWare game or add-on). New in 2.47.0:
  **GameCube / Wii > Map controller buttons…** sets every button of GameCube controllers 1–4 and
  Wii Remotes 1–4 (with Nunchuk or Classic Controller) by pressing it, on an Xbox controller or the
  keyboard and mouse.
- **No more freezes while recording** (new in 2.41.3): a game no longer stops mid-play when the
  automatic recording falls behind, in both programs.
- **Punch works in Popeye and Kangaroo** (2.41.2): A or X on the controller, Z or A on the
  keyboard, in both programs.
- **Safer controller save states** (2.41.1): the stick clicks (R3 save, L3 load) count only
  when held for a moment with the stick in the middle, so a hard left-right flick can no longer load
  a state and throw TMNT 2 back to its intro. X attacks too in TMNT, Turtles in Time and The Simpsons.
- **X-Men on RetroPixels' own emulation** (2.41.0): Konami's 4- and 2-player X-Men play
  without MAME in both programs, with "Choose your player", checked frame by frame against MAME.
- **Six more arcade classics on RetroPixels' own emulation** (2.40.0): Ms. Pac-Man, Jr. Pac-Man,
  Popeye, Kangaroo, Mario Bros. and Kung-Fu Master play without MAME, checked frame by frame
  against MAME.
- **Choose your player** (2.39.1; a "Choose your player" window in Native and the Arcade (MAME)
  list playing these games in RetroPixels' own emulation since 2.40.2). The Player menu (Native) or the
  "Choose your player" buttons for 3- and 4-player arcade games, F7 / Shift+F7 or the controller's
  right stick flicked up go round the players in both programs, and an accidental Load state with an empty slot is a note in the title bar, not a popup.
- **Any arcade ROM set** (new in 2.39.0). Sets are recognised by their files' CRCs, not their
  names, with a built-in history of every arcade game's chip files in every MAME version from
  0.171 on. Renamed, merged, split and older sets play: parent and BIOS files are gathered from
  your other zips, the set is put together for MAME in `%LOCALAPPDATA%\RetroPixels\MAME sets`
  (your zips are never changed), the game starts in a MAME version that accepts it (downloaded
  if needed), and a set nothing can play says exactly which files are missing.
- **Box art in every library** (new in 2.38.0). Add a games folder and the GameCube, Wii, Wii U,
  3DS / DS and arcade libraries show each game's cover instead of its initials: your own picture
  next to the game first (same file name, `.png` / `.jpg` / `.webp`, or in a `boxart` or `covers`
  folder beside it), else downloaded once from GameTDB (by the ID in the game file),
  libretro-thumbnails (by name) or the Arcade Database (by MAME name) and kept in
  `%LOCALAPPDATA%\RetroPixels\boxart`.
- **Any arcade game in any version of MAME, with MAME built in.** The download comes with the MAME
  team's official Windows release of MAME, unchanged. Add as many other MAME versions as you like
  (your own `mame.exe`, found on your PC, or any official release downloaded from inside the app).
  RetroPixels checks which version plays each game, and plays it inside the RetroPixels window.

## Supported systems

| System | Files | Notes |
| --- | --- | --- |
| NES / Famicom | `.nes` `.unf` | ~120 mappers, VRC6, VRC7, N163, 5B, MMC5 audio |
| Super Nintendo | `.sfc` `.smc` `.fig` `.swc` | Super FX, SA-1, DSP-1–4, Cx4, S-DD1, SPC7110, ST010/011/018 ¹ |
| Game Boy / Color | `.gb` `.gbc` | MBC1–7, HuC1/3, MMM01, TAMA5, real-time clock |
| Game Boy Advance | `.gba` | Solar, gyro, tilt and rumble cartridges |
| Nintendo 64 | `.z64` `.n64` `.v64` | Runs natively inside RetroPixels |
| Wii U | `.rpx` homebrew | New, RetroPixels' own emulator: OSScreen and GX2 (3D) homebrew on the TV and GamePad, drawn on the graphics card with Direct3D 11 on Windows; commercial games come later |
| Sega Genesis / Mega Drive | `.md` `.gen` `.smd` `.bin` | EEPROM saves, J-Cart, Realtec, SSF2 |
| Sega Master System | `.sms` | |
| Atari 2600 | `.a26` `.bin` | Nearly all bank-switching schemes, paddles |
| Atari 7800 | `.a78` `.bin` | SuperGame, POKEY, banksets |
| Arcade | `.zip` ROM sets | Pac-Man, Galaxian, Space Invaders, Donkey Kong, TMNT, TMNT: Turtles in Time, The Simpsons, 1941, 1942, 1943, 1943 Kai, Altered Beast, Asteroids Deluxe, Berzerk, Centipede, Vs. Castlevania, Donkey Kong Jr., Donkey Kong 3, Galaga, Dig Dug, Double Dragon, Double Dragon II, Double Dragon 3, The Real Ghostbusters, Dragon Blaze, Ms. Pac-Man, Jr. Pac-Man, Popeye, Kangaroo, Mario Bros., Kung-Fu Master, X-Men |
| GameCube / Wii | `.iso` `.gcm` `.rvz` `.wbfs` `.ciso` `.gcz` `.wia` `.wad` | In PixelU-Wii, RetroPixels' own GameCube / Wii engine |
| Nintendo 3DS / DS | `.3ds` `.cci` `.cxi` `.3dsx` `.cia` · `.nds` `.dsi` | One 3DS / DS tab. DS and 3DS games play in PixelDS, RetroPixels' own emulator for both (all new code; DS since 2.29.0, 3DS by default since 2.34.0), recorded automatically and with the Xbox controller ready; since 2.34.1 it is the only DS / 3DS emulator in the download; since 2.35.0 DS 3D can be drawn at up to 4× (F2) with texture packs, and F9 makes one from the game (Mario restyled in modern colours) |
| Arcade (MAME) | `.zip` `.7z` ROM sets | Through MAME: built in, or any other version, chosen per game |

¹ DSP-3, DSP-4, ST010, ST011 and ST018 run a program stored inside the chip. RetroPixels asks for
your own dump of it the first time and remembers it.

## Getting started

1. Download `RetroPixels-Native-x.y.z.zip` from the [latest release](../../releases/latest) and unzip it.
2. Run `RetroPixels-Native.exe`.
3. Drop a game onto the window, or click **Choose game file…**, a system card, or a game in one of the library tabs.

**Requirements:** Windows 10 or 11, 64-bit. No web browser is used. For recording, RetroPixels downloads ffmpeg the first time it is needed.

> [!NOTE]
> The executable is not code-signed yet, so Windows SmartScreen may show *"Windows protected your PC"*.
> Click **More info**, then **Run anyway**.

<p align="center">
  <img src="docs/images/home.png" alt="The RetroPixels home screen" width="820">
</p>

## Archipelago

RetroPixels works with [Archipelago](https://archipelago.gg) multiworld randomizers. It takes the
place of both the emulator and the connector: the SNI Client and the BizHawk Client from the
Archipelago Launcher talk to RetroPixels directly, so you don't need SNI, BizHawk or a Lua script.

1. Open your patch file (for example `AP_..._P1_Name.apsm`, `.aplttp`, `.apred`, `.apemerald`) like
   any game: drop it on the window or click **Choose game file…**.
2. The first time, RetroPixels asks for the original ROM the game's Archipelago setup guide names
   (a zipped ROM works too). It checks it is the right one and keeps it, so the next patch for that
   game opens straight away. The patched game gets its own saves, separate from the unpatched game.
3. In the Archipelago Launcher start the **SNI Client** (Super Nintendo games) or the **BizHawk
   Client** (Game Boy / Color, Game Boy Advance, NES, Nintendo 64), and connect it to the server
   (for example `/connect archipelago.gg:38281`).
4. Play. The **Archipelago** button in the bar under the game shows whether the client is
   connected; click it for these steps.

Already patched the ROM with the Archipelago Launcher? Open the patched ROM instead; that works the
same way. Patches whose games need extra Python steps to build the ROM (Kirby's Dream Land 3,
Castlevania 64, Castlevania: Circle of the Moon, EarthBound, Mario & Luigi: Superstar Saga,
Link's Awakening DX, SMZ3, Gauntlet Legends) can't be applied inside RetroPixels: RetroPixels says
so and you make the ROM with the Launcher's **Open Patch**, then open that ROM. Games that use their
own connector script (for example The Legend of Zelda, Link's Awakening DX, Ocarina of Time) aren't
supported. RetroPixels only listens on this computer (127.0.0.1: port 23074 for SNI, 43055–43059
for BizHawk) and never connects to the Archipelago server itself.

## Arcade games in MAME

RetroPixels' own arcade emulators play the games in the table above. Every other arcade game plays
in [MAME](https://www.mamedev.org), and in **any version of MAME**: ROM sets have to match the MAME
version they were made for, so RetroPixels lets each game use its own.

**MAME is built in.** The `RetroPixels-<version>.zip` download has a `MAME` folder with the MAME
team's own official Windows release of MAME, unchanged: the release build downloads it from
[MAME's GitHub releases](https://github.com/mamedev/mame/releases), checks it against the SHA-256
checksum GitHub lists for it, and packs it as it is (`tools/bundlemame`). Nothing in MAME is rebuilt,
patched or rewritten. Its source code for that exact release is attached to each RetroPixels release
(`MAME-<version>-source.tar.gz`). It shows as **MAME 0.xxx (built in)** and is the default when you
have no other MAME. Put your ROM sets in `MAME\roms`, or add your own ROM folder.

1. Open the **Arcade (MAME)** tab (**Library and MAME versions…** there manages the MAME versions).
2. Add MAME: **Add MAME…** for a `mame.exe` you have (any version), **Find MAME on this PC**, or
   pick a version under **Download a MAME version**. Downloads are the MAME team's official Windows
   releases from [github.com/mamedev/mame](https://github.com/mamedev/mame/releases), checked
   against the checksum GitHub lists, each unpacked into its own `MAME 0.xxx` folder next to
   RetroPixels, so versions never replace each other. Add as many as you like.
3. **Add ROM folder…** with your ROM sets (`tmnt.zip`, `sf2.zip`…). The library lists them by name.
4. Next to each game, choose the MAME version it plays in (or leave it on the default), then **Play**.
   The game plays inside the RetroPixels window; **Stop game** brings you back. If a game doesn't
   start, RetroPixels shows MAME's reason (for example missing ROM files) so you can try another
   version.
5. RetroPixels asks each of your MAME versions which games it plays (MAME's own `-verifyroms`, once
   per game and version) and shows it next to each game: **Plays in MAME 0.xxx**, or **Won't start**
   with the versions that do play it. A game its default version can't play starts in one that can,
   unless you picked a version for it. Old ROM sets often lack chips newer MAME versions need: those
   play in an older MAME version, or with an up-to-date set.

MAME keeps its own settings, saves and save states in its folder; RetroPixels doesn't change them.

## RetroPixels Native

RetroPixels is being rebuilt as a native Windows program, with no web browser inside, so OBS Studio's
Window Capture records it with any capture method. Each release includes the current test build as
`RetroPixels-Native.exe`; since 2.42.0 it is the only RetroPixels program, and it looks like `RetroPixels.exe` did. It plays **every system RetroPixels.exe played**: **Super Nintendo**, **NES**, **Atari 2600**, **Master System**, **Game Boy / Color**, **Atari 7800**, **Genesis**, **Game Boy Advance**, **Nintendo 64**, **Wii U** (homebrew), **arcade** and **GameCube / Wii** (in PixelU-Wii) games so far, with a start screen, four save-state slots and screenshots,
using Go ports of the same emulators, checked frame by frame and sample by sample against them. More
RetroPixels.exe's code, its web page and the Linux test build made from it were removed in 2.42.0; `web/emu/` stays as the reference the native emulators are checked against.

## RetroPixels for Android

Each release includes **RetroPixels-<version>.apk** for Android 7 or newer, playing the same systems as RetroPixels Native with touch controls and controller support, and **RetroPixels-Android-Studio-<version>.zip**, an Android Studio project with the emulator engine prebuilt (File > Open the `android` folder, then Build APK). The source is in [`android/`](android/); the Go emulators run as a small engine program inside the app (`cmd/retropixels-android`), so no NDK is needed. Not yet tested on a real phone.

## Building from source

RetroPixels is a Go program (a Win32 window, no web front end); no C toolchain is required.

```sh
git clone https://github.com/Shredder565/RetroPixels.git
cd RetroPixels
go test ./...
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 \
  go build -trimpath -ldflags "-s -w -H windowsgui -X main.version=$(sed -n 's/.*appVersion = "\(.*\)"/\1/p' version.go)" \
  -o RetroPixels-Native.exe ./cmd/retropixels-native
```

Requires Go 1.24 or newer. The program icon and file details come from `cmd/retropixels-native/rsrc_windows_amd64.syso`;
after changing `winres/icon.ico` or the version, run `sh tools/make-winres-native.sh`. When the version (`appVersion` in `version.go`) changes on `main` (or a tag such as `v2.7.0` is pushed), GitHub Actions builds the program and publishes the release with the .exe, the zip and the source code.

### Project layout

| Path | What it is |
| --- | --- |
| `version.go` | The version number (`appVersion`) the builds, the release and the Android app use |
| `internal/boxart/` | Box art for the libraries: pictures next to the games, GameTDB, libretro-thumbnails and the Arcade Database, cached; shared with the Android app |
| `internal/mame/` | MAME versions, official downloads, ROM library and launching, shared with the Android app; `setfix.go` recognises any ROM set and puts it together for the right MAME version |
| `internal/romdb/` | The ROM history: every arcade machine's chip files and CRCs in every MAME version since 0.171 (`history.bin`, made by `tools/romhistory` from MAME's source) |
| `web/emu/` | The original JavaScript emulators, kept as the reference the Go cores are tested against frame by frame |
| `n64/` | Nintendo 64 emulator (CPU, RSP, RDP), run natively |
| `wiiu/` | Wii U emulator (PowerPC 750CL, RPX loader, system libraries), run natively |
| `cmd/retropixels-native/`, `core/`, `cores/` | RetroPixels: the Win32 app (start screen and tabs in `ui_home_windows.go` and `ui_tabs_windows.go`) and the emulators |
| `sevenzip/` | `.7z` extractor (LZMA, LZMA2, BCJ, BCJ2) |
| `tools/snes-debugger/` | The SNES Debugger (Rust): capture analysis, background swap, its window |
| `internal/snesdbg/` | The folder RetroPixels and the SNES Debugger share (sessions, capture requests) |
| `docs/` | Project website (GitHub Pages) |

## Support development

RetroPixels is free to download and built by one developer. If you enjoy it, a donation helps fund
new systems, more arcade boards, accuracy work and code signing (so Windows stops warning about the
download).

<p>
  <a href="https://github.com/sponsors/Shredder565"><img alt="Sponsor on GitHub" src="https://img.shields.io/badge/Sponsor-%E2%9D%A4-db61a2?logo=githubsponsors&logoColor=white&style=for-the-badge"></a>
</p>

You can also use the **Sponsor** button at the top of this repository. Thank you!

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for every release.

## Legal

RetroPixels contains no copyrighted game code, BIOS or firmware. Apart from MAME, every emulator in
RetroPixels is its own code:

- The classic-console, arcade, Sega Model 3, N64 and PixelDS (DS / 3DS) emulators were written for
  RetroPixels. Since 2.46.0 this includes the Model 3 sound chips and music board (they used to
  follow [Supermodel](https://github.com/trzy/Supermodel)'s GPL code), its MP3 decoder and the GBA
  and SNES math helpers.
- PixelU (Wii U, `pixelu/`) started from [Cemu](https://github.com/cemu-project/Cemu) and PixelU-Wii
  (GameCube / Wii, `pixelu/wii/`) from [Dolphin](https://dolphin-emu.org/). Both have been rewritten
  file by file; since 2.46.0 no Cemu or Dolphin code is left, PixelU-Wii has its own game window
  instead of Qt, and neither links any GPL or LGPL library. The older Go Wii U emulator (`wiiu/`) no
  longer has Cemu-based files either.
- The rewrites were written by people who had read the original code, so they are not "clean room"
  rewrites. `tools/verbatim-audit.py` checks that no code was copied.

What is not RetroPixels' own:

- **MAME** (GPL-2.0-or-later) ships unchanged as its own program in the MAME folder, with its source
  attached to each release. The Model 3 decryption (`cores/model3/crypto.go`) also comes from MAME,
  under BSD-3-Clause (`cores/model3/NOTICE.txt`).
- **Libraries, fonts and data** used under their own, permissive licences (MIT, BSD, Zlib, ISC,
  Apache-2.0, MPL-2.0 for mGBA, SIL OFL for fonts): listed in `pixelu/THIRD_PARTY.md`,
  `pixelu/wii/COPYING` and `cores/model3/NOTICE.txt`.
- **ffmpeg**, used for recordings, is not shipped: RetroPixels downloads it on request.

Thanks to the Cemu, Dolphin, Supermodel and MAME teams. Game and system names are trademarks of
their respective owners and are used only to describe compatibility. RetroPixels is not affiliated
with or endorsed by Nintendo, Sega, Atari, Konami, Namco, Microsoft, the Dolphin project, the Cemu
project or the MAME team.

Screenshot: *Shattering Jaws*, a Genesis homebrew game by Mun (2016).

Copyright © 2026 RetroPixels. All rights reserved.
