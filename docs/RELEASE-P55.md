# P55 — more internal systems and smoother PC library preparation

**Console firmware: REQUIRED — install the included P55 firmware before transferring the new internal systems.** PC installation is optional and never flashes the console automatically.

Download and extract the complete **Studio.2600+.USB.Library.P55.zip**. Open **Install Studio 2600+.exe** for **Install PC Studio** or **Run portable**, or launch **Studio/Studio 2600+ Setup P55.exe** directly. Keep the Studio folder intact. Use **Install / update console** with the verified official **Pac-Man Edition Standard 2.0.1.7** image for the explicit console update.

## New internal systems

- **Master System and Game Gear** now transfer to internal storage using the existing PicoDrive emulator.
- **Game Boy and Game Boy Color** now transfer internally too. PC Studio automatically includes the verified Gambatte emulator once, using **1.57 MiB** of the same **40 MiB allowance** shared by games, BIOS, artwork and catalogue. Internal playback needs no USB library stick. The emulator is retained while referenced and its unused stored object is reclaimed after the last GB/GBC game is removed.
- New catalogue/capability checks refuse these transfers on earlier firmware before writing. P55 reads existing supported internal catalogues; use the P55 PC tools for the new GB/GBC catalogues.

## Clearer imports

GBA, Lynx, PC Engine HuCards and Neo Geo Pocket/Color remain **USB-only**. Internal preparation shows their entries unchecked with explanations, and folder/Check all selections keep unsupported entries excluded. PC Engine CD BIN/CUE files, including the reported Loom pair, are identified as unsupported disc content instead of being offered as Atari cartridges. PC Engine CD remains unsupported by the current USB HuCard route.

## PC preparation fixes since P53

- Long/deep source paths work through scanning, validation, artwork/metadata reads and transfer. Readable entries are retained if another source fails; scan cancellation keeps entries already found.
- Large folder trees update in redraw batches and avoid rewriting unchanged rows. Scan-completion view building yields to the UI. This addresses reported scan, whole-library deselection and folder-check pauses.
- Selection summaries and progress updates are coalesced; over-budget selections defer new artwork processing when ROM/catalogue content already exceeds the allowance. The selection and final budget/reserve checks remain.
- Internal removal allows longer bounded activation/cleanup waits, shows waiting progress and distinguishes verified deletion from unconfirmed final cleanup. A failed display refresh does not relabel a verified removal as failed. Destructive removal is never automatically retried.

Existing supported USB libraries, artwork, prepared manuals and optional core packs remain usable. No rescrape, full recopy or pack reinstall is needed for this update. Manual zoom/pan, USB favourites, demo mode, shader/aspect shortcuts, controller profiles, threaded-video controls and the optional install/portable/uninstall workflow remain.

## Testing and compatibility

Testing on the yellow Atari 2600+ Pac-Man Edition reports internal Master System/Game Gear and Game Boy/Game Boy Color working, with PC internal-library preparation working very well. P54.x responsiveness and removal-completion fixes were also reported working. This is qualitative user feedback, not an all-game, controller or console-model compatibility claim.

The supported installation target remains the yellow **2600+ Pac-Man Edition** with the verified official **Standard 2.0.1.7** baseline. Other original 2600+ revisions, the 7800+ and general unofficial Mac compatibility remain unvalidated. Choplifter can still crash the current MAME core; full-folder recovery remains. Shader/performance and rewind support vary by core/game; Atari 2600/7800 rewind remains an open report. The tested receiver mode does not expose PS4 touchpad gestures.

All **252 distribution checksums** and **656 live source pins**, the fixed-size image/installer binding, retained USB packs, privacy boundaries and immutable prior packages passed verification. New Windows/native/ARM fixtures cover the shared emulator reference/budget, old-firmware refusal before writes, launch/return routing, artwork references, altered-core refusal, retention/reclamation and supported/excluded checkbox behavior. These supervisor tests use synthetic content and test frontend processes; they are not physical gameplay benchmarks.

Some files in the unchanged tested ZIP retain pending-test wording generated before the user feedback above. Matching source, pins and notices accompany the release. The official-image/helper, boot, structural GPT, chip/capacity and application-write safeguards remain. No ROMs, personal BIOS, manuals or complete official firmware image are included. Cartridge dumping/export is outside Studio's scope. Native Recharged/Balls of Steel support remains a separate investigation.

Please report the build, console edition, core/controller, source layout and exact error, without ROMs, BIOS, credentials or unredacted diagnostics. Still welcoming **couch-compliant beer buddies**—more playing, less getting up! 🍻
