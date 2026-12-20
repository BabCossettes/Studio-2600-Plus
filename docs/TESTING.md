# P34 test status

Only the owner's yellow Atari 2600+ Pac-Man Edition has prior project hardware testing. The owner reported P33 working well. P34 has passed local validation; no physical console was flashed during its build or tests. Installation on the reporting tester's console remains pending.

Issue #1's Windows 10 tester confirmed recovery detection now works, then reached the old GPT checksum stop. A separate unofficial macOS-port report showed matching chip/capacity, partition boundaries and fixed rootfs UUID with different disk/other partition identifiers. These reports do not establish a hardware revision or a firmware-version layout change.

P34 checks GPT CRCs and expected structure, partition types/names/order/attributes/extents, fixed rootfs UUID and containment of the write range. The separate chip/capacity, exact padded-official boot hash, official firmware/helper validation, image allowlist and fixed write limits remain. Each console's observed primary and backup metadata must remain unchanged before and after writing. GPT repair is not performed.

Fresh tests cover 50 independent GUID variants, a reconstruction of the Mac report's GUID fields (not its unprovided raw GPT), invalid layouts/CRCs, simulated USB refusal before writing, fixed-range writes and metadata preservation. ARM menu compilation, native window/theme/carousel tests, Windows build/setup/layout, and exact official-image reconstruction passed. Fast browsing requires more than three displayed pages of games and a one-second hold; root/settings/short lists keep ordinary scrolling.

See P34-VALIDATION.txt. Unchanged core evidence remains in the P33 release; no new core speed or other-model claim is made. ZIP integrity, 60 package checksums, matching current source and privacy checks passed. Performance varies with scene, core and effects; see PERFORMANCE-GUIDE.txt.
