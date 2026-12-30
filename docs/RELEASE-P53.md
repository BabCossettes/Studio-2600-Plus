# P53 — optional PC install, fast browsing and couch controls

**Console firmware: REQUIRED — install the included P53 firmware for the console changes.** PC installation is optional and never flashes the console automatically.

Extract the complete **Studio.2600+.USB.Library.P53.zip**. The top level contains **Install Studio 2600+.exe**, its config and a **Studio** folder. The entry point offers **Install PC Studio** or **Run portable**. Standalone tools are inside **Studio**, including **Studio 2600+ Setup P53.exe**; keep that folder intact.

Installation adds the permanent desktop shortcut and automatic PC update checks. Portable tools run without registering an installation and can check for updates manually. Use **Install / update console** with the exact official **Pac-Man Edition Standard 2.0.1.7** image when updating console firmware.

This release brings together the changes since the previous public **P50** release. Existing supported ROM libraries, artwork, prepared manuals and USB core packs need no complete recopy, rescrape or reconversion.

## Browsing and artwork

- Synchronized menu presentation and theme/audio fixes improve consistent highlight and artwork updates after held scrolling. Default **Fast** keeps the selected theme while reducing graphics/sounds; **Detailed** provides the richer display. Appearance settings follow the active interface.
- ROM item holds start with single-item steps and eligible selection cues at folder-list cadence for the first visible page, then increase repeat frequency. Muted/Fast sound settings remain respected.
- Long aligned-list Left/Right page holds in large ROM folders show a sharper cached two-character position and count, pausing list/artwork work. Release restores the selected page. Carousel, search and manual controls retain their normal behavior.
- System-folder console pictures, clearer action ordering and restored cartridge launching remain available.
- Unsupported USB filename text is isolated to a disabled row rather than collapsing the folder to its first cached page. Page-read errors retain the last valid page and full count; an error-only **Fire + Up** shortcut rebuilds the current folder index. Normal Fire + Up list-top behavior remains otherwise.

## Couch controls and demos

- In a game, hold **Back first**, then press the top face button: **F710 Back + Y**, **PS4 Share + Triangle**, or supported **Switch-profile Minus + X**. Cycle **Core Default → 16:9 → 4:3 → Core Default**. The selection is temporary and resets each launch. Explicit physical aspect-switch changes take precedence until another controller choice; frontend confirmation appears where supported. Per-core/controller compatibility still needs broader testing.
- Dedicated console **Select + Reset** and supported USB **Back + Start** exits use about **0.3 seconds**, retaining initial/release guards. Configurable Atari/BlueRetro joystick combos keep their existing timings.
- Demo mode only starts in eligible ROM folders. Large-folder choices now range across the full index, rather than staying within the current RAM window, and retain traversal progress in temporary RAM. Small lists progress through the list. Existing idle, preview, post-demo pause and interruption settings remain.

## PC installation and uninstall

PC installation is **not required** for USB preparation, artwork, internal-library management or the console installer. For standalone use, run **Studio/Studio 2600+ Setup P53.exe**; advanced tools are under **Studio/Advanced**. The root entry also offers **Run portable**.

Installed mode provides the permanent shortcut and optional automatic checks/download handoff, so normal PC updates can be handled through Studio. Console firmware updates remain explicit. Verified downloads can be reused; the old window closes after the new version reports ready.

Uninstall is available in Studio and Windows Installed apps. It now displays animated progress/status during background checking/removal. Download/settings removal remains optional; ROM libraries, USB drives, console firmware and unlisted/modified files are preserved. No administrator account is required for the PC installation itself.

## Retained features

GBA via gpSP, Neo Geo Pocket/Color via RACE, other optional USB core packs, USB favourites, manual Fit/zoom/pan and zoom-preserving page turns, per-core threaded video, optional R2 fast-forward/L2 rewind, shader cycling and saved per-core shader choices remain available. No new core pack is required for P53.

P53 console/PC feedback reports the tested features working very well on the yellow Atari 2600+ Pac-Man Edition. Earlier feedback specifically confirmed smooth browsing, F710 aspect controls, letter paging and PC uninstall. This is qualitative user testing; it does not validate every game, controller or console edition.

## Known issues and compatibility

- Some very long/deep source paths can stop internal-library preparation with a file-not-found message. Investigation is queued for the next version.
- Exceeding the internal-library storage budget can make the PC preparation interface temporarily unresponsive. Responsiveness work is queued for the next version.

The supported installation target remains the yellow **2600+ Pac-Man Edition**, with the verified official **Standard 2.0.1.7** baseline. Other 2600+ revisions, the 7800+ and general unofficial Mac compatibility remain unvalidated. Choplifter can still crash the current MAME core; full-list recovery remains. Shader/performance and rewind compatibility vary by core/game; Atari 2600/7800 rewind remains an open report. PS4 touchpad gestures are not exposed by the tested receiver mode.

The official-image/helper, boot, structural GPT, chip/capacity and fixed application-write safeguards remain. No ROMs, personal BIOS, manuals or complete official firmware image are included. Cartridge dumping/export is outside Studio's scope. Recharged/Balls of Steel ports and a second GSG theme are not included.

## Validation and source

All **249 distribution checksums** and **632 live source pins**, image/installer binding, retained core packs and privacy checks passed. Windows tests cover portable/installed separation, uninstall ownership/progress and acceptance of the tidy ZIP by the unchanged P52 updater. Native/ARM and SDL checks cover full-folder demo traversal, preview/cancellation, dedicated exits, page rendering and retained menu/manual/controller behavior. Matching source, upstream pins and notices accompany the release.

Some documents inside the unchanged tested ZIP still say physical acceptance is pending because they were generated before the feedback above. Neither those local tests nor the feedback establishes universal compatibility.

Please report the build, console edition, core/controller, source layout and exact error. Do not share ROMs, BIOS, account credentials or unredacted diagnostics.

Still welcoming **couch-compliant beer buddies**—more playing, less getting up! 🍻
