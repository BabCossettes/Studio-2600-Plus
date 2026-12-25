# Studio 2600+

The whole goal is to make these consoles couch compliant: pick another game without getting up, keep the beer within reach, and recruit a few **couch-compliant beer buddies** to help test things. 😄

An experimental menu, firmware application and Windows PC Studio for the **Atari 2600+ Pac-Man Edition**. Browse games from a FAT32 USB stick or copy a small library into the console's internal storage.

**Hardware testing has covered the yellow Atari 2600+ Pac-Man Edition only. Other 2600+ revisions and the 7800+ are unvalidated. This is an early test project, not a universal installer.**

## Downloads

Download [**Studio 2600+ P43.1**](https://github.com/BabCossettes/Studio-2600-Plus/releases/tag/p43.1) and extract the complete **Studio.2600+.USB.Library.P43.1.zip** before running **Studio 2600+ Setup P43.1.exe**. GitHub's automatic “Source code” ZIP is for building, not the ready-to-run installer.

P43.1 is an experimental **pre-release** with **GBA via gpSP**, **USB game manuals with full-screen zoom/pan**, simpler ScreenScraper account setup, 3D box art and ROM/menu recovery fixes. [Full changes](docs/RELEASE-P43.1.md) · [Test status](docs/TESTING.md).

**Upgrading from an earlier release?** Install the included **P43.1 firmware**. Existing ROMs, artwork and prepared manuals can be reused. Add the optional **GBA pack** if wanted; the P40 GB/Color, Lynx and PC Engine packs remain valid. [USB update guide](docs/USB-UPDATE-GUIDE.txt).

## Video tutorial

[Watch the GenX GrownUp Studio 2600+ tutorial on YouTube](https://www.youtube.com/watch?v=yr2AyyjRPcE).

The video demonstrates **P40.2**, an older release. Download **[P43.1, the latest release](https://github.com/BabCossettes/Studio-2600-Plus/releases/tag/p43.1)** and follow the current installation instructions below. P43.1 adds GBA support, USB manuals with zoom/pan, simpler scraper setup and further fixes; screens and options may differ from the video.

## What it does

- USB folder browsing, search, wrapping lists and several artwork views.

- Box art (including optional 3D), screenshots and descriptions, with simpler ScreenScraper login, box-art-only refresh and offline existing-artwork import for USB/internal libraries.

- USB PDF manual preparation and full-screen reading with Fit, zoom and pan. Existing prepared pages remain usable; no manual collection is bundled.

- An optional **40 MiB internal library**, including its BIOS/catalogue allowance, for playing without a USB stick or OTG cable attached.

- Controller profiles and button combos, including Logitech F710, 8BitDo Adapter 2 PS4/XInput and a separate Switch-style A-right/B-bottom profile. USB receivers can be enabled for the internal library without a ROM stick.

- CRT effects with live cycling and saved per-core choices including Off, Off / Sharp-nearest / Bilinear filtering for extra cores, safe power-off and storage diagnostics.

Included cores: Stella (2600), ProSystem (7800), Atari800 (5200 and Atari computers), QuickNES (NES), PicoDrive (Genesis/Mega Drive and USB Master System/Game Gear), Gearcoleco (ColecoVision), VICE x64 (C64), MAME 2003-Plus (arcade), and Snes9x 2005 / optional Snes9x 2002 (SNES). Optional USB packs add Gambatte (Game Boy/Color), Handy (Lynx), Beetle PCE Fast (PC Engine HuCards) and **gpSP (Game Boy Advance)**. Lynx needs a user-supplied BIOS; gpSP uses an upstream open-source BIOS replacement. GBA uses uncompressed `.gba` files up to 32 MiB and is USB-only. Compatibility and performance vary by core/game.

See [P43.1 changes](docs/RELEASE-P43.1.md), [USB manuals](docs/USB-MANUALS.txt), [USB updates](docs/USB-UPDATE-GUIDE.txt), [controller profiles](docs/USB-CONTROLLERS.txt) and [performance guidance](docs/PERFORMANCE-GUIDE.txt).

## Requirements and installation

1. The **yellow 2600+ Pac-Man Edition** and a Windows PC. PC testing has used Windows 11; other Windows versions are unvalidated.

2. Your own official **Pac-Man Edition Standard 2.0.1.7 `Atari_Firmware.img`**. The installer validates this exact image. The official firmware download is not included.

3. Read `START-HERE.txt` in the release ZIP. Run **Studio 2600+ USB Library Installer P43.1.exe**, supply the official image, review the prepared target, and follow its recovery-mode instructions. Installation starts only when explicitly selected.

4. Use **Studio 2600+ Setup P43.1.exe** for USB preparation or **Update USB stick** for additions to an existing stick. For internal transfers, use **Advanced/Studio 2600+ Advanced P43.1.exe** with the console connected directly to the PC in normal mode.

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

**Fit is the default.** Use **Left/Right** to turn pages in Fit. Hold **Fire and tap Up** to cycle **Fit → 2× → 3× → Fit**; directions pan while zoomed. **Fire + Down** restores Fit. A Fire click returns a zoomed page to Fit, then returns to details when already at Fit; controller **Back** returns directly to details.

If no manual appears in the game's details, check that PC Studio matched and successfully prepared it for that same USB game. Manuals are USB-only; no manual collection is supplied. See the [USB manual preparation and reading guide](docs/USB-MANUALS.txt).

## Current limits

- The distributed installer is for Windows. A community report confirms P34 installation and internal transfers through an unofficial Mac port; another Mac/libusb setup has repeatable read errors. These reports do not establish general Mac compatibility. Other console revisions remain unvalidated.
- Choplifter still crashes the current MAME core. Crash recovery introduced in P35 retains normal full-folder browsing after a crash; it does not claim to fix that game.

- Shader costs vary by core/game. Try shaders Off, bilinear filtering, a lighter effect, or frameskip where supported; some demanding games remain slow.

- Menu browsing can be sluggish, especially with artwork/themes.

- Use the F710 in **X mode**, with its MODE light off. Its game profile is opt-in under Controllers. D mode is not established as working.

- Game/core controller support varies. Saved RetroArch remaps can change button behaviour.

- New PXE cartridges and PXE virtual keypad operation are not hardware-validated here.

- Windows “Storage health” is observational. The console's check/repair feature targets **internal userdata**, not the USB filesystem. Check uses a temporary RAM snapshot; a clean repair check skips backup/writeback, while an actual repair requires a verified pre-repair userdata backup to USB.

## Artwork testing

Existing artwork and metadata can be imported for USB and internal libraries. Filename matching without `gamelist.xml` is available for review. Results depend on the source layout and image files; reports from other libraries are welcome. Include the build, core, source folder structure, affected filename and error text. Do not upload ROMs or BIOS files.

## Feedback

Please open an issue with the build number, exact console model/edition, official firmware baseline, core/game, controller and connection arrangement, steps to reproduce, and expected/actual results. Share a trimmed diagnostic report if useful; remove serial numbers, account names and personal paths first. Do not upload ROMs, BIOS files or the official firmware image.

## Source and licences

Matching Studio source is in [`Studio-Sources.zip`](Studio-Sources.zip) and in `docs/Studio-Sources.zip` inside the downloadable release. The release also carries pinned upstream source archives and notices. See [BUILDING.md](BUILDING.md) and [LICENSE.md](LICENSE.md). This repository is a curated release snapshot; personal ROM collections and the full development working directory are not included.

This is an independent community project, not affiliated with or endorsed by Atari, Plaion, Libretro or the emulator projects.

## P43.1 highlights

GBA via gpSP joins the optional USB cores. Game manuals gain full-screen reading, zoom/pan and batch preparation controls. Scraping needs only a normal member login, with 3D artwork and box-art-only refresh available. Atari 7800/Mega Drive BIN routing, the F710/5200 shader shortcut, larger GBA folder browsing and Studio menu recovery are improved. [Full release notes](docs/RELEASE-P43.1.md).
