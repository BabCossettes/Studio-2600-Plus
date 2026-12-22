# P40.2 — USB updates, BIOS import safeguards and more USB systems

P40.2 includes the P40 console additions and improved Windows PC tools. Extract the complete **Studio.2600+.USB.Library.P40.2.zip** and run **Studio 2600+ Setup P40.2.exe**.

## Update an existing USB stick

Choose **Update USB stick → Add folders**, browse to a parent and check several system folders. Preview their destinations before applying. Each folder stays under `Roms/<folder name>` with its own metadata and images.

- Only selected folders are scanned and prepared; the rest of the library is not rescanned or rebuilt.
- Existing artwork and metadata are reused, with unique filename image matching available without `gamelist.xml` or a scraper account.
- Metadata merges retain existing games and nonempty fields. Different ROM/image files stay unchanged unless their **Replace** checkbox is selected.
- Installed optional USB packs can be updated to this package's verified versions; additional packs can be selected too. Core-only and in-place artwork updates are supported.

## BIOS import fix

The BIOS input previously copied unrelated files when pointed at a parent containing both BIOS files and ROM folders. It now accepts supported BIOS filenames/aliases and explicitly located MAME sample ZIP/WAV files, checks known BIOS sizes and reports skipped files. A source containing no supported files stops before copying. Embedded top-level `bios` folders receive the same filtering.

This prevents new unwanted copies. Existing duplicates are not automatically removed; retain legitimate BIOS and MAME samples when reviewing an older stick. No cleanup/repair feature has been added to the normal update flow.

## Console additions since P39

- **Master System and Game Gear** USB games use the existing PicoDrive core (`.sms` / `.gg`).
- **PC Engine HuCards** (`.pce`) use the optional Beetle PCE Fast USB pack. CD/disc images and SuperGrafx imports are outside the supported routes.
- New systems have menu, carousel, header and loading graphics.
- A lighter native-resolution **GBC LCD-lite** effect is available. Performance still varies by game; Off remains available.
- **Saved core shaders** remembers in-game choices per identified USB/internal core, including Off. Toggle it in Video settings to return to global defaults. The stock cartridge launcher is not covered by this override.
- A separate **8BitDo / Switch** profile places A right, B bottom, Y left and X top. PS4/XInput remains separate.
- Shared **USB stick / controller startup** settings cover storage, receiver-only internal-library use, or both. Completed shutdown views no longer offer a misleading Back action.

## Updating

**Upgrading from P39 or earlier:** extract the complete ZIP, run **Studio 2600+ Setup P40.2.exe**, and update the console using the included firmware installer. The bundled console installer is labelled **P40**; P40.2 combines that console firmware with the updated PC tools. Install the **P40 optional packs** using Setup; older `p39` pack directories are not used by P40. Pack updates use bundled verified builds, not untested upstream downloads. Built-in cores are updated with console firmware.

The supported installation target remains the **yellow 2600+ Pac-Man Edition** with the user's official **Standard 2.0.1.7** image. Other 2600+ revisions and the 7800+ remain unvalidated. Existing chip/capacity, official-image/helper, exact boot, structural GPT and fixed write-range checks remain enabled. No ROMs, personal BIOS files or official firmware image are included.

Console feedback confirms P40.2 is working well on the tested yellow 2600+ Pac-Man Edition, including the improved USB updater. Broader hardware, artwork-library and per-game performance testing remains open.

Automated PC and ARM validation, matching source, pinned optional-core source and licence notices are included. Validation files inside the unchanged tested ZIP describe the pre-feedback test stage; this later feedback does not change its binaries. Existing limits remain, including the Choplifter MAME core crash and unavailable PS4 touchpad input through the tested 8BitDo receiver. Video artwork playback is not included.

Reports are welcome: include the build, console model, core/controller, source folder layout, affected filenames and exact error. Do not share ROMs, BIOS files or unredacted personal diagnostics.

For **couch-compliant beer buddies**: choose another game without leaving the couch. 😄
