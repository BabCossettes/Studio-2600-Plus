# Source layout and reproducibility

This repository carries the matching P39 source archive, not a turnkey SDK. Extract `Studio-Sources.zip` to inspect/build the following directories.

- `console`: console menu/supervisor, controller hooks, storage helpers, shaders and local tests.

- `windows`: Windows PC Studio and tests.

- `updater`: source-bound application reconstruction and Windows recovery installer.

- `new-cores`: local core bridges, upstream integration patches and build notes.

- `snes-p32`: matching SNES core integration, bridge, timing and comparison sources retained in P39.

- `build-tools`: scripts used to prepare the pinned vendor/core assets.

- `licenses`: component notices copied from the release.

Read the included `compile-*.sh`, Windows `.ps1` scripts, and `new-cores/BUILD-NOTES.txt` before building. They describe the original staging layout and expect pinned dependencies. Running them in an empty checkout will not provision those dependencies automatically.

The original build uses Windows .NET Framework tools plus WSL/Linux, an ARM hard-float toolchain, the matching console runtime libraries, and QEMU for local ARM checks. Reconstructing the application also requires the user's exact official Pac-Man Standard 2.0.1.7 firmware and the prior pinned application baseline used by the build scripts. The hashes in `docs/vendor-pins.json`, `docs/xz-pins.json` and `docs/build-report.json` identify the release inputs/outputs; hashes alone do not supply proprietary inputs.

The downloadable P39 release includes `docs/Studio-Sources.zip`, `docs/BaselineSources.zip`, `docs/ThirdPartySources/` and licence notices. Keep those with redistributed builds. ROMs, imported personal BIOS files, the complete official firmware image, personal settings and live console captures are not supplied.

For normal use, download the packaged pre-release from GitHub Releases instead of building from source.

The inherited P35 MAME reset fix and exact modified source files are included in `console/mame-vector-reset.patch` and `console/mame-p35-source/`. See `docs/MAME-P35-SOURCE.txt` and `docs/MAME-P35-RESET-VALIDATION.json`.

P39 includes Optional-Core-Sources-P39.zip with pinned Gambatte/Handy sources and modified controller bridge. Gambatte adds exact palette memoization; test_palette_cache.py compares all input colours and option changes. Generated handheld assets use the included DejaVu font and licence. Private ROMs, BIOS, raw diagnostics and official firmware are excluded. See the included BUILD-P39.txt for fixed runtime inputs.
