# Test status — P50

Console feedback on the tested yellow 2600+ Pac-Man Edition reports P50 working very well, with responsive browsing across both Default and standard interfaces. This is qualitative user testing, not a controlled speed benchmark or validation of every game, controller or console edition.

Native and actual ARM SDL tests compare every decoded pixel of a synthetic 1280×1200 manual JPEG, preserving zoom/pan detail. UI tests cover Fit/paging/zoom/focus, cached artwork and stable geometry in both interfaces. All 16 threaded-video settings cover real row selection, persistence, conflicting base config/final overlay ordering, malformed data and failed-save behavior. Controller discovery, worker cancellation/reference integrity, full actual ARM supervisor and demo lifecycle, Windows tools/updates, official-image/boot/GPT/write safeguards and source/image/installer/checksum/privacy bindings pass.

[P50 validation](P50-VALIDATION.txt) distinguishes fresh checks from inherited core/power/shader evidence. [Menu investigation](P50-MENU-INVESTIGATION.txt) explains the remaining SDL uncertainty. Local/QEMU checks are not physical-console FPS measurements. Older timing captures used different scenes and durations; they are not a controlled percentage-speed comparison.

Some immutable-ZIP documents still say hardware testing is pending because they predate the feedback above. Individual core/game/controller, long-session and community-library testing remains important. No original-edition 2600+ or 7800+ compatibility claim is made.
