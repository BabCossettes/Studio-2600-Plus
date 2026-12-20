# Studio 2600+

The whole goal is to make these consoles couch compliant: pick another game without getting up, keep the beer within reach, and recruit a few **couch-compliant beer buddies** to help test things. 😄

An experimental menu, firmware application and Windows PC Studio for the **Atari 2600+ Pac-Man Edition**. Browse games from a FAT32 USB stick or copy a small library into the console's internal storage.

**Hardware testing has covered the yellow Atari 2600+ Pac-Man Edition only. Other 2600+ revisions and the 7800+ are unvalidated. This is an early test project, not a universal installer.**

## Downloads

Open the [**Releases** page](https://github.com/BabCossettes/Studio-2600-Plus/releases) and download the complete **Studio 2600+ USB Library P34.zip** asset. Extract the ZIP before running anything. GitHub's automatic “Source code” ZIP is for developers, not the ready-to-run installer.

P34 is a **pre-release**. It replaces the overly strict per-console GPT checksum comparison with structural partition validation, retaining the chip, capacity, exact boot-image and write-boundary checks. Fast scrolling now starts after a one-second hold only in ROM folders with more than three displayed pages. Local tests passed; P34 installation on other consoles still needs confirmation. [Read the test status](docs/TESTING.md).

## What it does

- USB folder browsing, search, wrapping lists and several artwork views.
- Box art, screenshots and game descriptions, with Windows artwork/scraping tools.
- An optional **40 MiB internal library**, including its BIOS/catalogue allowance, for playing without a USB stick or OTG cable attached.
- Controller profiles and button combos, including an optional Logitech F710 X-mode profile.
- CRT effects with live cycling including Off, saved bilinear filtering for extra cores, safe power-off and storage diagnostics.

Included cores: Stella (2600), ProSystem (7800), Atari800 (5200 and Atari computers), QuickNES (NES), PicoDrive (Genesis/Mega Drive), Gearcoleco (ColecoVision), VICE x64 (C64), MAME 2003-Plus (arcade), and Snes9x 2005 / optional Snes9x 2002 (SNES). Compatibility varies by core and game.

See [P34 changes](docs/P34-CHANGES.txt), [P33 features](docs/P33-CHANGES.txt), [F710 controls](docs/F710-CONTROLS.txt) and [performance guidance](docs/PERFORMANCE-GUIDE.txt).

## Requirements and installation

1. The **yellow 2600+ Pac-Man Edition** and a Windows PC. PC testing has used Windows 11; other Windows versions are unvalidated.
2. Your own official **Pac-Man Edition Standard 2.0.1.7 `Atari_Firmware.img`**. The installer validates this exact image. The official firmware download is not included.
3. Read `START-HERE.txt` in the release ZIP. Run **Studio 2600+ USB Library Installer P34.exe**, supply the official image, review the prepared target, and follow its recovery-mode instructions. Installation starts only when explicitly selected.
4. Use **Studio 2600+ Setup P34.exe** for USB preparation. For internal transfers, use **Advanced/Studio 2600+ Advanced P34.exe** with the console connected directly to the PC in normal mode.

USB play needs a suitable powered OTG connection; a USB hub is useful when using a USB gamepad and storage together. The internal library avoids needing USB storage attached during play. Supply your own legally obtained games and any required BIOS files.

**Firmware flashing carries a risk of leaving the console unable to boot if interrupted or used on unsupported hardware.** Keep power connected throughout installation. The installer targets only the 32 MiB application partition and preserves userdata, boot/kernel/rootfs, partition layout and the controller/dumper MCU. It does not perform the official MCU update; features that require newer dumper firmware need that official update separately.

Before removing a USB stick, use **Settings → Prepare USB for removal** and wait for success. Before switching off, use **Prepare to power off**. Never disconnect power during a transfer, flash or storage repair.

## Current limits

- The Windows 10 tester confirmed recovery detection now works, but installation stopped at the old GPT checksum check. P34 corrects that check; successful installation on that console remains unconfirmed. Other console revisions and unofficial macOS installer ports remain unvalidated.
- Shader costs vary by core/game. Try shaders Off, bilinear filtering, a lighter effect, or frameskip where supported; some demanding games remain slow.
- Menu browsing can be sluggish, especially with artwork/themes.
- Use the F710 in **X mode**, with its MODE light off. Its game profile is opt-in under Controllers. D mode is not established as working.
- Game/core controller support varies. Saved RetroArch remaps can change button behaviour.
- New PXE cartridges and PXE virtual keypad operation are not hardware-validated here.
- Windows “Storage health” is observational. The console's check/repair feature targets **internal userdata**, not the USB filesystem. Check uses a temporary RAM snapshot; repair first saves a verified full userdata backup to USB.

## Feedback

Please open an issue with the build number, exact console model/edition, official firmware baseline, core/game, controller and connection arrangement, steps to reproduce, and expected/actual results. Share a trimmed diagnostic report if useful; remove serial numbers, account names and personal paths first. Do not upload ROMs, BIOS files or the official firmware image.

## Source and licences

Matching Studio source is in [`Studio-Sources.zip`](Studio-Sources.zip) and in `docs/Studio-Sources.zip` inside the downloadable release. The release also carries pinned upstream source archives and notices. See [BUILDING.md](BUILDING.md) and [LICENSE.md](LICENSE.md). This repository is a curated release snapshot; personal ROM collections and the full development working directory are not included.

This is an independent community project, not affiliated with or endorsed by Atari, Plaion, Libretro or the emulator projects.
