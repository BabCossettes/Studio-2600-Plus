# Test status

## Owner's hardware

The only console available to the project owner is the yellow **Atari 2600+ Pac-Man Edition**. Other 2600+ editions and the 7800+ are unvalidated.

The owner installed P29 successfully and confirmed that its official 2.0.1.7 settings were available and working. That test also found USB-removal failures, an ignored MAME controller default and phantom F710 down input after leaving games.

## P30 pre-release

P30 addresses those reports:

- Release Studio's exact read-only arcade-samples bind before normally unmounting USB; continue to refuse unknown mounts and report the failure stage/path/error.
- Put MAME's eight-button controller and F710 bindings before conflicting baseline settings. This RetroArch build uses the first occurrence of each setting.
- With the F710 X profile enabled, A/B are MAME buttons 1/2; LB is 3 and X/Y are 4/5. RB remains reserved for Reset.
- Guard a stale, non-neutral initial D-pad report until that axis reports neutral.
- Avoid full menu redraws for input noise that changes no navigation or action.
- Clarify RAM-only checks versus verified USB backups before internal userdata repair.

These changes passed local tests. **Physical P30 acceptance is still pending.** No claim is made that these tests establish compatibility with another console model.

## Local evidence

- Real ARM RetroArch/MAME callbacks reproduce the old duplicate-setting failure (device 1) and verify the corrected order (device 513, eight-button).
- USB fixtures reproduce the sample-bind layout in the owner's saved diagnostic and cover busy/unsafe/unknown mount refusal.
- F710 tests cover stale initial D-pad suppression, neutral release, subsequent movement and MAME A/B bindings.
- Full ARM supervisor regressions cover nine launch paths, controller actions, return-to-menu and preservation of internal data.
- Menu, rendering, storage-maintenance UI and Windows tool tests passed.
- Installer tests verify reconstruction from the exact official image, original-application rollback reconstruction and fixed application write boundaries.
- The application filesystem, archive integrity, checksums, current source matching and privacy audit passed.

Unchanged component tests inherited from P29 are identified separately in the release's `docs/P30-VALIDATION.txt`.

## Useful first tests

1. Confirm installation and normal cartridge behaviour on the named console edition.
2. Browse and launch a USB game with arcade samples present, return to Studio, then prepare USB for removal. Record the precise error if removal fails.
3. With the F710 X profile enabled, try a MAME game with multiple action buttons without manually changing its RetroArch controller type.
4. Return from several cores using F710 Back+Start. Check that the menu stays still after release and responds normally to fresh input.
5. Compare browsing with Default theme on/off and with USB/internal libraries. Note artwork view, folder size and controller arrangement.
