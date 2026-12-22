# Studio 2600+

The whole goal is to make these consoles couch compliant: pick another game without getting up, keep the beer within reach, and recruit a few **couch-compliant beer buddies** to help test things. 😄

An experimental menu, firmware application and Windows PC Studio for the **Atari 2600+ Pac-Man Edition**. Browse games from a FAT32 USB stick or copy a small library into the console's internal storage.

**Hardware testing has covered the yellow Atari 2600+ Pac-Man Edition only. Other 2600+ revisions and the 7800+ are unvalidated. This is an early test project, not a universal installer.**

## Downloads

Download [**Studio 2600+ P40.2**](https://github.com/BabCossettes/Studio-2600-Plus/releases/tag/p40.2) and extract the complete **Studio.2600+.USB.Library.P40.2.zip** before running **Studio 2600+ Setup P40.2.exe**. GitHub's automatic “Source code” ZIP is for building, not the ready-to-run installer.

P40.2 is an experimental **pre-release**. Console feedback confirms P40.2 is working well on the tested yellow 2600+ Pac-Man Edition, including the improved USB updater. Broader hardware, artwork-library and per-game performance testing remains open. [Full changes](docs/RELEASE-P40.2.md) · [Test status](docs/TESTING.md).

**Upgrading from P39 or earlier?** Update the console using the included firmware installer, then install the matching **P40 optional USB core packs** through Setup. Open **Update USB stick** to add several system folders, process their artwork and update optional packs without rescanning the whole library. [USB update guide](docs/USB-UPDATE-GUIDE.txt).

## What it does

- USB folder browsing, search, wrapping lists and several artwork views.

- Box art, screenshots and game descriptions, with Windows artwork/scraping tools, existing-artwork import for USB/internal libraries and reviewed filename matching without XML.

- An optional **40 MiB internal library**, including its BIOS/catalogue allowance, for playing without a USB stick or OTG cable attached.

- Controller profiles and button combos, including Logitech F710, 8BitDo Adapter 2 PS4/XInput and a separate Switch-style A-right/B-bottom profile. USB receivers can be enabled for the internal library without a ROM stick.

- CRT effects with live cycling and saved per-core choices including Off, Off / Sharp-nearest / Bilinear filtering for extra cores, safe power-off and storage diagnostics.

Included cores: Stella (2600), ProSystem (7800), Atari800 (5200 and Atari computers), QuickNES (NES), PicoDrive (Genesis/Mega Drive and USB Master System/Game Gear), Gearcoleco (ColecoVision), VICE x64 (C64), MAME 2003-Plus (arcade), and Snes9x 2005 / optional Snes9x 2002 (SNES). Optional USB packs add Gambatte (Game Boy/Color), Handy (Lynx) and Beetle PCE Fast (PC Engine HuCards). Lynx requires a user-supplied BIOS. The additional SMS/GG/PCE systems are USB-only. Install the **P40 packs** with Setup after upgrading from P39; compatibility and performance vary by core/game.

See [P40.2 changes](docs/RELEASE-P40.2.md), [USB updates](docs/USB-UPDATE-GUIDE.txt), [controller profiles](docs/USB-CONTROLLERS.txt) and [performance guidance](docs/PERFORMANCE-GUIDE.txt).

## Requirements and installation

1. The **yellow 2600+ Pac-Man Edition** and a Windows PC. PC testing has used Windows 11; other Windows versions are unvalidated.

2. Your own official **Pac-Man Edition Standard 2.0.1.7 `Atari_Firmware.img`**. The installer validates this exact image. The official firmware download is not included.

3. Read `START-HERE.txt` in the release ZIP. Run **Studio 2600+ USB Library Installer P40.exe**, supply the official image, review the prepared target, and follow its recovery-mode instructions. Installation starts only when explicitly selected.

4. Use **Studio 2600+ Setup P40.2.exe** for USB preparation or **Update USB stick** for additions to an existing stick. For internal transfers, use **Advanced/Studio 2600+ Advanced P40.2.exe** with the console connected directly to the PC in normal mode.

USB play needs a suitable powered OTG connection; a USB hub is useful when using a USB gamepad and storage together. The internal library avoids needing USB storage attached during play. Supply your own legally obtained games and any required BIOS files.

**Firmware flashing carries a risk of leaving the console unable to boot if interrupted or used on unsupported hardware.** Keep power connected throughout installation. The installer targets only the 32 MiB application partition and preserves userdata, boot/kernel/rootfs, partition layout and the controller/dumper MCU. It does not perform the official MCU update; features that require newer dumper firmware need that official update separately.

Before removing a USB stick, use **Settings → Prepare USB for removal** and wait for success. Before switching off, use **Prepare to power off**. Never disconnect power during a transfer, flash or storage repair.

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

## P40.2 highlights

The USB updater imports several selected system folders with per-folder metadata, conflict review and artwork processing. BIOS-only filtering prevents a mixed ROM/BIOS parent from being copied wholesale beneath `bios`. New USB systems, a lighter GBC effect, sticky per-core shaders, a separate Switch-style controller profile and clearer shared USB startup are included. [Full release notes](docs/RELEASE-P40.2.md).
