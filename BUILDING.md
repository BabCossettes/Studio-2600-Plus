# Source layout and reproducibility

This repository carries the matching P55 source archive, not a turnkey SDK. Extract `Studio-Sources.zip` to inspect/build the following directories.

- `console`: console menu/supervisor, controller hooks, storage helpers, shaders and local tests.

- `windows`: Windows PC Studio and tests.

- `updater`: source-bound application reconstruction and Windows recovery installer.

- `new-cores`: local core bridges, upstream integration patches and build notes.

- `snes-p32`: matching SNES core integration, bridge, timing and comparison sources retained in the current source.

- `build-tools`: scripts used to prepare the pinned vendor/core assets.

- `licenses`: component notices copied from the release.

Read the included `compile-*.sh`, Windows `.ps1` scripts, and `new-cores/BUILD-NOTES.txt` before building. They describe the original staging layout and expect pinned dependencies. Running them in an empty checkout will not provision those dependencies automatically.

The original build uses Windows .NET Framework tools plus WSL/Linux, an ARM hard-float toolchain, the matching console runtime libraries, and QEMU for local ARM checks. Reconstructing the application also requires the user's exact official Pac-Man Standard 2.0.1.7 firmware and the prior pinned application baseline used by the build scripts. The hashes in `docs/vendor-pins.json`, `docs/xz-pins.json` and `docs/build-report.json` identify the release inputs/outputs; hashes alone do not supply proprietary inputs.

The downloadable P55 release includes `Studio/docs/Studio-Sources.zip`, `Studio/docs/BaselineSources.zip`, `Studio/docs/ThirdPartySources/` and licence notices. Keep those with redistributed builds. ROMs, imported personal BIOS files, the complete official firmware image, personal settings and live console captures are not supplied.

For normal use, download the packaged pre-release from GitHub Releases instead of building from source.

The inherited P35 MAME reset fix and exact modified source files are included in `console/mame-vector-reset.patch` and `console/mame-p35-source/`. See `docs/MAME-P35-SOURCE.txt` and `docs/MAME-P35-RESET-VALIDATION.json`.

P55 updates both the console firmware and Windows tools. See `BUILD-P55.txt` inside `Studio-Sources.zip` and the included scripts for original staging paths and required pinned inputs. The gpSP USB binary remains the P43 build; `docs/GBA-Core-Sources-P43.zip` contains its matching modified source, ARMv7 build wrappers, Studio bridge, commit/binary pin and original licence. Earlier optional cores retain their P40 sources/pins. RACE retains its P44 binary, pins and matching source in docs/RACE-Core-Sources-P44.zip.

PDF preparation uses a separate C# helper and an unmodified 32-bit PDFium binary. Renderer provenance and upstream licence texts accompany the complete release; source pointers are in `licenses/pdfium/SOURCE-NOTICE.txt`. The released tool needs no Python runtime. No game manuals or proprietary BIOS files are supplied.

Official PC executables embed application defaults supplied at build time through a private `-ScraperDefaultsFile` input. That input is excluded from public source. Source builds without it support offline artwork import and optional complete custom application credentials. Personal member passwords and developer debug credentials must never be included in a build or publication.

P55 manual worker decoding, threaded-video preferences, shared restored assets and profiler v4 are covered in BUILD-P55.txt and the matching console tests. Theme source credits accompany the shared graphics. The packaged binary remains the tested application; the source archive is a curated snapshot with pinned external build dependencies.

P55 source adds native-size paging letters, full-folder RAM demo traversal, quick dedicated exits and the optional tidy PC install/portable workflow. The archive root contains the Install entry/config and Studio components. Root-relative checksums live in Studio/docs. Unchanged P52 updater fixtures are retained under windows/legacy-updater-p52 to reproduce new-layout compatibility tests. No native GSG game ports are included.

P55 adds the internal SMS/GG routes and STUSER05 shared Gambatte-object reference. The PC package automatically supplies the pinned emulator within the internal allowance; console loading checks the persisted object and staged RAM binary. test-internal-cores.ps1 and console/test_p55_internal.py cover format/retention/import rules and real native/ARM supervisor routes using synthetic content. See BUILD-P55.txt inside the source archive.
