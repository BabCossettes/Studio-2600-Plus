# Studio 2600+

The whole goal is to make these consoles couch compliant: pick another game without getting up, keep the beer within reach, and recruit a few **couch-compliant beer buddies** to help test things. 😄

An experimental menu, firmware application and Windows PC Studio for the **Atari 2600+ Pac-Man Edition**. Browse games from a FAT32 USB stick or copy a small library into the console's internal storage.

**Hardware testing has covered the yellow Atari 2600+ Pac-Man Edition only. Other 2600+ revisions and the 7800+ are unvalidated. This is an early test project, not a universal installer.**

## Downloads

Download [**Studio 2600+ P55**](https://github.com/BabCossettes/Studio-2600-Plus/releases/tag/p55) and extract the complete **Studio.2600+.USB.Library.P55.zip**. GitHub's automatic “Source code” ZIP is for building, not normal use.

**PC installation is optional.** Open **Install Studio 2600+.exe** and choose **Install PC Studio** for the permanent shortcut/automatic update checks, or **Run portable**. The standalone **Studio/Studio 2600+ Setup P55.exe** and other tools in `Studio` can also run directly. Keep the Studio folder intact; portable tools can check for updates manually.

P55 is an experimental **pre-release** adding internal **Master System/Game Gear and GB/GBC**, clearer USB-only exclusions and PC internal-library responsiveness/removal fixes. [Changes since P53](docs/RELEASE-P55.md) · [Test status](docs/TESTING.md).

**Upgrading? Install the included P55 console firmware before transferring the new internal systems.** Existing supported libraries, artwork, prepared manuals and USB core packs can be reused. PC installation/update never flashes the console automatically. [USB update guide](docs/USB-UPDATE-GUIDE.txt).

## Video tutorial

[Watch the GenX GrownUp Studio 2600+ tutorial on YouTube](https://www.youtube.com/watch?v=yr2AyyjRPcE).

The video demonstrates **P40.2**, an older release. Download **[P55, the latest release](https://github.com/BabCossettes/Studio-2600-Plus/releases/tag/p55)** and follow the current installation instructions below. P55 adds newer browsing, controller, manual and optional PC-install workflows; screens and options differ from the video.

## What it does

- Responsive USB/internal folder browsing, search, wrapping lists, artwork views and USB favourites with supported USB controllers.

- Optional automatic game demos with adjustable timings and a separate temporary save location.

- Box art (including optional 3D), screenshots and descriptions, with simpler ScreenScraper login, box-art-only refresh and offline existing-artwork import for USB/internal libraries.

- USB PDF manual preparation and full-screen reading with Fit, zoom/pan and zoom-preserving page turns. Existing prepared pages remain usable; no manual collection is bundled.

- An optional **40 MiB internal library**, including games, BIOS, optional emulator files, artwork and catalogue, for playing without a USB stick or OTG cable attached.

- Controller profiles and button combos, including Logitech F710, 8BitDo Adapter 2 PS4/XInput and a separate Switch-style A-right/B-bottom profile. USB receivers can be enabled for the internal library without a ROM stick.

- CRT effects with live cycling and saved per-core choices including Off, Off / Sharp-nearest / Bilinear filtering for extra cores, safe power-off and storage diagnostics.

Included cores: Stella (2600), ProSystem (7800), Atari800 (5200 and Atari computers), QuickNES (NES), PicoDrive (Genesis/Mega Drive, Master System and Game Gear), Gearcoleco (ColecoVision), VICE x64 (C64), MAME 2003-Plus (arcade), and Snes9x 2005 / optional Snes9x 2002 (SNES).

**Internal storage now supports Master System/Game Gear and GB/GBC.** GB/GBC use Gambatte, automatically included once during transfer at **1.57 MiB within the 40 MiB allowance**. Internal play needs no USB library stick. Choose a collection that fits; the exact allowance includes its games, BIOS, emulator object, artwork and catalogue.

Optional USB packs also provide Gambatte (GB/GBC), Handy (Lynx), Beetle PCE Fast (PC Engine HuCards), **gpSP (GBA)** and **RACE (Neo Geo Pocket/Color)**. GBA, Lynx, PC Engine HuCards and Neo Geo Pocket/Color remain USB-only. Lynx needs a user-supplied BIOS; gpSP uses an upstream open-source BIOS replacement. USB GBA accepts uncompressed `.gba` up to 32 MiB, and RACE accepts `.ngp`/`.ngc`/`.ngpc` up to 4 MiB. PC Engine CD BIN/CUE images are unsupported by the current import routes. Existing USB packs remain compatible. [Internal-library guide](docs/INTERNAL-LIBRARY-GUIDE.txt) · [Optional cores](docs/OPTIONAL-USB-CORES.txt).


See [P55 changes](docs/RELEASE-P55.md), [USB manuals](docs/USB-MANUALS.txt), [USB updates](docs/USB-UPDATE-GUIDE.txt), [controller profiles](docs/USB-CONTROLLERS.txt) and [performance guidance](docs/PERFORMANCE-GUIDE.txt).

## Requirements and installation

1. The **yellow 2600+ Pac-Man Edition** and a Windows PC. PC testing has used Windows 11; other Windows versions are unvalidated.

2. Your own official **Pac-Man Edition Standard 2.0.1.7 `Atari_Firmware.img`**. The installer validates this exact image. The official firmware download is not included.

3. Read **Studio/START-HERE.txt** in the extracted package. PC installation is optional: use the root **Install Studio 2600+.exe** choice, or run **Studio/Studio 2600+ Setup P55.exe** directly.

4. Choose **Install / update console** in Setup, or run **Studio/Studio 2600+ USB Library Installer P55.exe**. Supply the official image and follow its recovery-mode instructions. Console flashing starts only when explicitly selected.

5. Use Setup for USB preparation, or **Update USB stick** for additions to an existing stick. For internal transfers use **Manage internal library…**, or **Studio/Advanced/Studio 2600+ Advanced P55.exe**, with the console directly connected to the PC in normal mode.

USB play needs a suitable powered OTG connection; a USB hub is useful when using a USB gamepad and storage together. The internal library avoids needing USB storage attached during play. Supply your own legally obtained games and any required BIOS files.

**Firmware flashing carries a risk of leaving the console unable to boot if interrupted or used on unsupported hardware.** Keep power connected throughout installation. The installer targets only the 32 MiB application partition and preserves userdata, boot/kernel/rootfs, partition layout and the controller/dumper MCU. It does not perform the official MCU update; features that require newer dumper firmware need that official update separately.

Before removing a USB stick, use **Settings → Prepare USB for removal** and wait for success. Before switching off, use **Prepare to power off**. Never disconnect power during a transfer, flash or storage repair.

## Reading USB manuals

**Open a manual from its game's details screen.** Browsing the `manuals` folder in the regular game list can show **“No supported games or folders here”** because that browser lists games, while manuals are linked to their associated games.

1. On the PC, use **Setup → USB manuals…** to match supplied PDFs to the USB games and **prepare the checked manuals**. Copying PDFs alone does not prepare them for reading. Existing successfully prepared manuals can be reused.

2. On the console, open **Settings → Menu appearance**.

3. Change **Game selection** to **Details + USB manuals**.

4. Return to the USB game list and select the corresponding game with **Fire** to open its details.

5. Press **Right** to open the available manual full-screen.

**Fit is the default.** Use **Left/Right** to turn pages in Fit. Hold **Fire + Up/Down** to step zoom in/out through **Fit, 2× and 3×**; directions pan while zoomed. **Fire + Left/Right** turns pages while keeping the zoom level. A **Fire click or controller Back** returns directly to details at any zoom.

If no manual appears in the game's details, check that PC Studio matched and successfully prepared it for that same USB game. Manuals are USB-only; no manual collection is supplied. See the [USB manual preparation and reading guide](docs/USB-MANUALS.txt).

## Performance and demo controls

Use **Settings → Core settings → Threaded video by core**, then reload the game. Threaded video improved speed and enabled fast-forward in reported testing, including GBA. Enable optional R2 fast-forward under Controllers; rewind is Off by default and compatibility varies.

**Demo mode defaults On** after 30 seconds idle in an open ROM folder. Change its timings or turn it Off under **Settings → Demo mode**. Installed PC Studio provides optional automatic update checks; portable tools can check manually. PC updates never flash the console automatically. See [performance guidance](docs/PERFORMANCE-GUIDE.txt) and [PC updates](docs/STUDIO-UPDATES.txt).

## Browsing, aspect and exit shortcuts

Large aligned ROM lists show a two-character position/count during a long Left/Right hold; release returns to the normal page. Default **Fast** keeps the theme while reducing graphics/sounds; **Detailed** enables richer presentation. Settings follow the active interface.

In a game, hold **Back first**, then the top face button: **F710 Back + Y**, **PS4 Share + Triangle**, or **Switch-profile Minus + X**. Cycle **Core Default → 16:9 → 4:3 → Core Default**; it resets each game launch. An explicit physical aspect-switch change takes precedence until the next controller choice.

Console **Select + Reset** and supported USB **Back + Start** exit holds are about **0.3 seconds**. Atari/BlueRetro joystick combos retain their configured timings. For an unsupported USB filename/page error, the folder count remains intact; an error-only **Fire + Up** can rebuild just the current folder index.

PC uninstall is available in Studio and Windows Installed apps, with progress/status and optional cache/settings removal. Portable use creates no shortcut or uninstall registration. See [PC installation and updates](docs/STUDIO-UPDATES.txt).

## Current limits

- GBA, Lynx, PC Engine HuCards and Neo Geo Pocket/Color remain USB-only. Internal preparation explains these exclusions and keeps them unchecked. PC Engine CD disc images remain unsupported.



- The distributed installer is for Windows. A community report confirms P34 installation and internal transfers through an unofficial Mac port; another Mac/libusb setup has repeatable read errors. These reports do not establish general Mac compatibility. Other console revisions remain unvalidated.
- Choplifter still crashes the current MAME core. Crash recovery introduced in P35 retains normal full-folder browsing after a crash; it does not claim to fix that game.

- Shader costs vary by core/game. Try shaders Off, bilinear filtering, a lighter effect, or frameskip where supported; some demanding games remain slow.

- P55 feedback reports the tested features working very well. Performance still depends on the game, core and workload; broader compatibility is not implied.

- Use the F710 in **X mode**, with its MODE light off. Its game profile is opt-in under Controllers. D mode is not established as working.

- Game/core controller support varies. Saved RetroArch remaps can change button behaviour.

- New PXE cartridges and PXE virtual keypad operation are not hardware-validated here.

- Windows “Storage health” is observational. The console's check/repair feature targets **internal userdata**, not the USB filesystem. Check uses a temporary RAM snapshot; a clean repair check skips backup/writeback, while an actual repair requires a verified pre-repair userdata backup to USB.

## Artwork testing

Existing artwork and metadata can be imported for USB and internal libraries. Filename matching without `gamelist.xml` is available for review. Results depend on the source layout and image files; reports from other libraries are welcome. Include the build, core, source folder structure, affected filename and error text. Do not upload ROMs or BIOS files.

## Feedback

Please open an issue with the build number, exact console model/edition, official firmware baseline, core/game, controller and connection arrangement, steps to reproduce, and expected/actual results. Share a trimmed diagnostic report if useful; remove serial numbers, account names and personal paths first. Do not upload ROMs, BIOS files or the official firmware image.

## Source and licences

Matching Studio source is in [`Studio-Sources.zip`](Studio-Sources.zip) and in `Studio/docs/Studio-Sources.zip` inside the downloadable release. The release also carries pinned upstream source archives and notices. See [BUILDING.md](BUILDING.md) and [LICENSE.md](LICENSE.md). This repository is a curated release snapshot; personal ROM collections and the full development working directory are not included.

Cartridge dumping or cartridge-to-ROM export is outside Studio's scope.

This is an independent community project, not affiliated with or endorsed by Atari, Plaion, Libretro or the emulator projects.

## P55 highlights

Internal SMS/GG and GB/GBC, visible USB-only/disc exclusions, long-source-path handling, responsive large-folder selection and clearer internal-removal completion join the retained browsing, artwork, manuals, favourites and couch controls. [Full release notes](docs/RELEASE-P55.md).
