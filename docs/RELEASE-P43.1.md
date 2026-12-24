# P43.1 — GBA, USB manuals, simpler scraping and menu recovery

P43.1 includes the additions since the previous public P40.2 release. Extract the complete **Studio.2600+.USB.Library.P43.1.zip** and run **Studio 2600+ Setup P43.1.exe**. Install the included **P43.1 console firmware** when upgrading from an earlier release.

## Game Boy Advance via gpSP

- Optional USB **gpSP** core with ARMv7 dynamic recompilation, GBA header/carousel/loading artwork and normal Studio controller shortcuts.
- Use **Optional USB cores → Game Boy Advance (gpSP)**, or select the pack in **Update USB stick**. Put uncompressed `.gba` files under a system folder such as `Roms/Game Boy Advance`. GBA is USB-only and accepts files up to **32 MiB**.
- The new GBA pack uses `.studio-core-packs/p43`; existing P40 Game Boy/Color, Lynx and PC Engine packs remain valid. An upstream open-source BIOS replacement is included; no proprietary GBA BIOS is supplied or required by this build.
- Effects start **Off**, with independent saved shader choices. Good performance with shaders has been reported on the tested console for the games tried; demanding games/effects may still need adjustments. F710 **Back + RB** resets while RB remains available as the GBA R shoulder button; **Back + Start** exits and **Back + R3** cycles shaders.

P43.1 fixes an inconsistent 8 MiB limit in the menu and saved folder cache, so 16/32 MiB GBA games can be browsed normally. A failed Studio menu or invalid generated view recovers to the Studio library root rather than falling through to the inserted cartridge. This does not claim to fix emulator-specific game crashes.

## USB game manuals, full-screen reading, zoom and pan

Use **USB manuals…** in Setup to review existing `gamelist.xml` manual links or match supplied PDFs to games. Ambiguous matches can be assigned manually. Prepare checked entries into cached pages; no manual collection is included or downloaded.

Choose **Details + USB manuals** on the console. Open a game's details, then press **Right** for full-screen reading in the Default or standard interface.

- **Fit is the default** each time the reader opens.
- Hold **Fire and tap Up** to cycle **Fit → 2× → 3× → Fit**. **Fire + Down** restores Fit.
- Directions pan while zoomed; **Left/Right** turn pages in Fit.
- A Fire click returns a zoomed page to Fit; at Fit it returns to details. Controller **Back** returns directly to details.

Existing prepared pages work without reconversion. Zoom enlarges cached detail; it cannot recover detail missing from a scan. Fit, sections and spread preparation layouts remain available. Manuals are stored/read on USB only, not transferred into the internal library.

Manual preparation now continues past individual PDF failures, reports each failed entry and retains completed caches. **Select all**, **Deselect all** and a global layout setting simplify batch preparation. A rounding bug affecting some otherwise valid PDFs is fixed.

## Artwork and scraper improvements

- Normal ScreenScraper members enter their **personal username and password** in the regular account fields. Official PC executables use the Studio application defaults automatically; ordinary users do not need developer/admin credentials or a settings file from another scraper. Complete custom application overrides remain optional under Advanced. Public source excludes the private build input.
- Clearer member/application authentication errors help distinguish login problems from application access. Personal account limits and ScreenScraper availability still apply.
- Optional **3D box art**, with 2D fallback. **Refresh box art only** can replace existing artwork while preserving titles, descriptions, screenshots, custom metadata and manual links.
- Existing artwork import remains available offline, including reviewed filename matching without `gamelist.xml`, for USB and internal libraries.

## ROM routing and controller fixes

- Improved raw **Atari 7800 `.bin`** routing from recognized system folders and clearer A78 signature, declared-size and copy/CRC error messages. Invalid A78 headers are not repaired by guessing cartridge hardware.
- **Mega Drive BIN/MD/GEN/SMD** detection supports verified ordinary, copier-header, interleaved SMD and byte-swapped formats. Original source files remain unchanged; 32X is still unsupported.
- The F710 **Back-first + R3** shader shortcut no longer opens the Atari 5200 keyboard. R3 alone retains keyboard access.

## Upgrade and testing

Install the P43.1 firmware from the included Windows installer using the user's verified official **Pac-Man Edition Standard 2.0.1.7** image. Existing libraries, artwork and prepared manuals can be reused; no full-library recopy or rescrape is required. Add the GBA USB pack only if GBA support is wanted. Keep the complete extracted package, including **Manual Tools**, beside Setup.

The supported installation target remains the **yellow 2600+ Pac-Man Edition**. Other 2600+ revisions and the 7800+ remain unvalidated. Official-image/helper, exact boot, structural GPT, chip/capacity and fixed write-range safeguards remain enabled. No ROMs, personal BIOS files, game manuals or full official firmware image are supplied.

Console feedback on the tested yellow 2600+ Pac-Man Edition confirms GBA folder browsing and game launches, good GBA performance with shaders in the games tried, and working manual zoom/pan. This is user testing, not an all-game benchmark or validation of other console editions.

ARM/PC tests cover large-GBA scan-to-menu/cache paths, Studio menu recovery, manual controls/rendering, existing browsing/controller regressions and installer boundaries. Matching source, pinned gpSP/core sources and component licences are included. Validation documents inside the unchanged tested ZIP may say hardware acceptance is pending because they were generated before this feedback.

Known limits remain: game/shader performance varies; Choplifter can still crash MAME; USB manuals need PC preparation; the tested 8BitDo mode does not expose PS4 touchpad gestures. Recovery folders such as FOUND.000 may still be visible in this build; hiding them is planned for a later build. Video artwork playback is not included.

Reports are welcome: include build, console edition, core/controller, game filename, folder layout and exact error. Do not share ROMs, BIOS files, account credentials or unredacted personal diagnostics.

Still welcoming **couch-compliant beer buddies**—more games, less getting up. 🍻
