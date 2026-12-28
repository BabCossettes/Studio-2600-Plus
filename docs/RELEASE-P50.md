# P50 — faster browsing, threaded video, favourites and manual controls

**Console firmware: REQUIRED — install the included P50 firmware when upgrading.**

Extract the complete **Studio.2600+.USB.Library.P50.zip** and open **Studio 2600+ Setup P50.exe**. Use **Install / update console** with the verified official **Pac-Man Edition Standard 2.0.1.7** image. Existing supported libraries, artwork, manuals and USB core packs can be reused; a complete recopy, rescrape or manual reconversion is not required.

This release includes the additions since the previous public **P43.1** release.

## Menu responsiveness and artwork

- Cached controller discovery and background artwork decoding reduce work during navigation. Full-resolution manual JPEG decoding also runs in a cancellable worker; zoom/pan detail is preserved rather than reduced to a thumbnail.
- The standard interface keeps retained artwork at a stable size while replacement media loads and uses console photographs for missing-art fallbacks. Restored graphics cover newer systems; SNES graphics remain distinct from NES.
- Search, wrapping lists, held scrolling, scoped internal folders/removal and full-list recovery after a core crash remain available. Recovery support folders such as `FOUND.000`, screenshots and metadata are filtered from game browsing where recognized; originals remain on storage.
- CPU stays at the stock **1.2 GHz**. The occasional SDL backend pause is not claimed universally solved; timing reports separate the remaining event/audio/manual-upload work.

Console feedback on the tested yellow 2600+ Pac-Man Edition reports P50 working very well, with responsive browsing across both Default and standard interfaces. This is qualitative user testing, not a controlled speed benchmark or validation of every game, controller or console edition.

## Per-core threaded video and performance

Use **Settings → Core settings → Threaded video by core** for persistent On/Off controls, including both SNES engines and optional USB cores. Reload a game after changing the setting. Mega Drive/Master System/Game Gear share PicoDrive; Game Boy/Color share Gambatte.

Existing MAME/SNES threaded defaults remain On. Other cores retain their previous launch behavior unless explicitly overridden. **Restore threaded-video defaults** clears only these overrides. SNES fresh options use Auto frameskip; existing explicit choices remain intact.

Threaded video improved performance and enabled fast-forward in reported console testing, including GBA. Results still vary by core/game; On/Off allows comparison if latency or compatibility differs. Shaders Off, lighter effects, bilinear filtering and frameskip remain useful options.

## Fast-forward, rewind and controllers

Enable the optional **R2 fast-forward** and **L2 rewind** controls under Controllers; rewind is **Off by default**. These controls need a supported USB controller/profile. Rewind compatibility varies, and rewind on the original 2600/7800 route remains an open report. For fast-forward, try threaded video On and relaunch the game; the controller option must also be enabled.

PicoDrive receives a two-second **Fire + Left**, then release, Quick Menu fallback when that chord is unassigned and a spare action slot exists. Existing custom combos take priority and are not rewritten. F710/8BitDo profiles, intentional Back+Start exit and shader controls remain.

## USB favourites and Neo Geo Pocket/Color

- A supported USB controller can mark/unmark the selected USB game using its assigned top face button (**Y on F710/XInput**, or **X at the top on the Switch-style profile**). Browse the USB **Favourites** collection; ROMs are not duplicated. Internal-library favourites are not added by this feature.
- The optional **RACE** USB pack adds **Neo Geo Pocket/Color**. Install it through **Optional USB cores** or **Update USB stick**. Uncompressed `.ngp`, `.ngc` and `.ngpc` files up to 4 MiB are supported from USB. The upstream BIOS replacement is included; no proprietary BIOS is supplied.
- Existing p40 Game Boy/Color, Lynx and PC Engine packs and the p43 GBA pack remain valid. RACE uses the p44 pack. Matching source, pins and notices accompany the release.

## USB manual controls

Open a game's details, then press **Right** to read its prepared USB manual full-screen. **Fit remains the default**.

- **Fire + Up/Down:** step zoom in/out through Fit, 2× and 3×.
- **Directions while zoomed:** pan.
- **Fire + Left/Right:** previous/next page while keeping the zoom level; Left/Right also page directly in Fit.
- **Fire click or controller Back:** return directly to details at any zoom.

Existing prepared pages work without conversion. Background decoding preserves their resolution; zoom cannot recover detail absent from the original scan. The manual/search gesture conflict is fixed, the PDF picker commits choices immediately, and suggested PDF matches remain reviewable. Manuals stay USB-only and no manual collection is bundled.

## Demo mode and PC update checks

**Demo mode defaults On** in an open ROM folder: 30 seconds idle, 4-second preview, 60-second game demonstration, then a 4-second pause on the last game. Change these timings or turn it Off in **Settings → Demo mode**. Automatic starts are blocked during settings, searches, details/manuals and active PC operations. It uses normal boot/attract behavior without injecting gameplay controls; demo saves use a separate temporary RAM location.

Studio can check public GitHub releases after opening, with a manual **Studio updates…** option and an opt-out preference. Updates extract into a separate verified folder. PC updates never flash a console automatically; read the firmware-required line in each release.

## Installation, safety and testing

The supported installation target remains the **yellow Atari 2600+ Pac-Man Edition**, using the exact official **Standard 2.0.1.7** image. Original 2600+ revisions, the 7800+ and general unofficial Mac compatibility remain unvalidated. Official image/helper, boot, structural GPT, chip/capacity and fixed 32 MiB application write safeguards remain enabled. No clock/voltage/governor change is included. No ROMs, personal BIOS, game manuals or complete official firmware image are supplied. Cartridge dumping/export is outside Studio's scope.

Local checks cover actual ARM supervisor/controller/crash recovery and demo lifecycle, native/ARM full-resolution manual pixels, both menu interfaces and stable artwork geometry, all 16 threaded-video settings/config overlays, Windows tools/update checks, installer boundaries, source/binary/image bindings and privacy. All 189 distribution checksums and 571 live source pins were verified. Test documents inside the unchanged ZIP may still say hardware acceptance is pending because they were generated before the console feedback above.

Known limits remain: Choplifter can still crash MAME, game/shader performance varies, manual scans/layouts vary, and the tested 8BitDo mode does not expose PS4 touchpad gestures. Broad community library/controller testing is welcome. New GSG themes, Fast/Detailed display presets and revised bracketed-action ordering are future work, not P50 features.

Please include the build, console edition, core/controller, source layout and exact error when reporting an issue. Do not share ROMs, BIOS, account credentials or unredacted diagnostics.

Still welcoming **couch-compliant beer buddies**—more games, less getting up. 🍻
