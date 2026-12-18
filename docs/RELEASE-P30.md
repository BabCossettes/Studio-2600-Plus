# P30 — experimental Pac-Man Edition test build

This pre-release targets the yellow Atari 2600+ Pac-Man Edition and requires the exact official Pac-Man Standard 2.0.1.7 firmware image. Other models are unvalidated. Supply your own games and required BIOS files.

Download the complete **Studio 2600+ USB Library P30.zip** asset, extract it, and read START-HERE.txt. It contains the Windows PC Studio, firmware installer, matching source and upstream licence/source archives.

P30 addresses the observed arcade-samples USB unmount blocker, MAME controller-setting precedence and F710 A/B mapping, and stale initial D-pad input after games. It also reduces redraws from neutral input noise and clarifies internal-storage backup behaviour.

Local ARM, input/storage, Windows, installer-reconstruction and archive checks passed. The owner confirmed P29 installation and 2.0.1.7 settings on their Pac-Man console; physical acceptance of P30's latest fixes is still pending. Please read TESTING.md and report reproducible results.

The installer replaces only the fixed 32 MiB application partition; it preserves userdata, boot/kernel/rootfs, partition layout and controller/dumper MCU firmware. This is not an official MCU update. Firmware flashing can leave a console unable to boot if interrupted or applied to unsupported hardware; keep power connected.

Package SHA-256: `57b23c93fb0544c3146bd84726c1192205447a887ab8636baa0c0cd14d056e53`

The documentation was corrected for publication (the internal-library guide now names the P30 executable). Console/Windows binaries are unchanged from the previously supplied P30 build.
