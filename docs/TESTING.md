# Test status — P43.1

Console feedback on the tested yellow 2600+ Pac-Man Edition confirms GBA folder browsing and game launches, good GBA performance with shaders in the games tried, and working manual zoom/pan. This is user testing, not an all-game benchmark or validation of other console editions.

Fresh P43.1 ARM regressions cover 16/32 MiB GBA folder scans and cache reuse, idle USB/internal menu crashes, invalid generated views and recovery to Studio. The real menu renderer accepts those entries in Default and standard interfaces. Existing controller/search/full-folder crash recovery regressions, Windows tests and official-image/GPT/boot/write-range installer checks pass.

[P43.1 validation](P43.1-VALIDATION.txt), [P43 validation](P43-VALIDATION.txt), [P42/manual validation](P42-VALIDATION.txt), [P42.1 batch fixes](P42.1-VALIDATION.txt) and [P41 routing/scraping validation](P41-VALIDATION.txt) distinguish fresh and inherited evidence. Small synthetic ROM tests are not all-game performance benchmarks.

Some documents inside the immutable ZIP still say hardware acceptance is pending; the feedback above arrived after packaging. Broader libraries, PDF layouts, saves, game/controller combinations and long sessions remain for community testing. Menu recovery is covered by automated fault injection; no claim is made that every physical failure has been reproduced. No 7800+ or other-edition compatibility claim is made.
