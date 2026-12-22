# Source layout and reproducibility

This repository carries the matching P40.2 source archive, not a turnkey SDK. Extract `Studio-Sources.zip` to inspect/build the following directories.

- `console`: console menu/supervisor, controller hooks, storage helpers, shaders and local tests.

- `windows`: Windows PC Studio and tests.

- `updater`: source-bound application reconstruction and Windows recovery installer.

- `new-cores`: local core bridges, upstream integration patches and build notes.

- `snes-p32`: matching SNES core integration, bridge, timing and comparison sources retained in the current source.

- `build-tools`: scripts used to prepare the pinned vendor/core assets.

- `licenses`: component notices copied from the release.

Read the included `compile-*.sh`, Windows `.ps1` scripts, and `new-cores/BUILD-NOTES.txt` before building. They describe the original staging layout and expect pinned dependencies. Running them in an empty checkout will not provision those dependencies automatically.

The original build uses Windows .NET Framework tools plus WSL/Linux, an ARM hard-float toolchain, the matching console runtime libraries, and QEMU for local ARM checks. Reconstructing the application also requires the user's exact official Pac-Man Standard 2.0.1.7 firmware and the prior pinned application baseline used by the build scripts. The hashes in `docs/vendor-pins.json`, `docs/xz-pins.json` and `docs/build-report.json` identify the release inputs/outputs; hashes alone do not supply proprietary inputs.

The downloadable P40.2 release includes `docs/Studio-Sources.zip`, `docs/BaselineSources.zip`, `docs/ThirdPartySources/` and licence notices. Keep those with redistributed builds. ROMs, imported personal BIOS files, the complete official firmware image, personal settings and live console captures are not supplied.

For normal use, download the packaged pre-release from GitHub Releases instead of building from source.

The inherited P35 MAME reset fix and exact modified source files are included in `console/mame-vector-reset.patch` and `console/mame-p35-source/`. See `docs/MAME-P35-SOURCE.txt` and `docs/MAME-P35-RESET-VALIDATION.json`.

P40.2 is a PC-only update over P40 firmware. See `BUILD-P40.2.txt` for the current Windows sources and `BUILD-P40.txt` for the console build. `windows/test-bios.ps1` and `windows/test-update.ps1` cover the new PC flows. Proprietary inputs and pinned local build dependencies still need to be supplied separately.

The release includes `Optional-Core-Sources-P40.zip` with matching Gambatte, Handy and Beetle PCE Fast sources and controller bridges. PCE HuCard build instructions are in `build-pce.sh`. Gambatte retains the P39 palette memoization and its comparison tests. Generated system assets use the included DejaVu font and licence. Private ROMs, BIOS files, raw diagnostics and official firmware are excluded.
