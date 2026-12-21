# P39 test status

Fresh PC, native SDL, ARM supervisor and optional core tests pass. Installer reconstruction and structural GPT/boot safeguards remain enabled. See P39-VALIDATION.txt for evidence and GBC-PERFORMANCE.json for the non-hardware benchmark.

On the physical Pac-Man console running P38, both tested controllers paired through the 8BitDo Adapter 2 report the same xpad layout (eight axes, eleven buttons). PS4 Guide events were separately captured; touchpad clicks/swipes produced no joystick events. USB-INPUT-EVIDENCE.json contains sanitized summaries only.

Console feedback confirms P39 is working well on the tested yellow Pac-Man Edition, including the controller additions and visibly faster GBC play. Tested GBC gameplay still requires shaders Off for full speed. Artwork transfer across varied existing libraries remains open for community testing; report problems with the source layout and affected filenames, without sharing ROMs or BIOS files.

The automated validation bundled in the immutable ZIP was recorded before these console results and therefore still labels hardware acceptance as pending. These later results update that status without changing the tested binaries. Other console revisions remain unvalidated.
