# Deedforged v0.4.13 — condition reference and IP risk reduction
Playtest release • December 29, 2026 • Kurt Palmer

## What changed
- Alphabetical conditions and equipment/power traits reference, with distinct Downed and Overwhelmed health states. Added a native reference journal and appended the reference to the relevant books.
- Native token HUD lists Deedforged statuses rather than Foundry's generic statuses. The condition panel displays definitions, remaining owner turns, and status notices at top left. Optional installed Sequencer/JB2A effects are looked up safely; missing modules/assets do not prevent gameplay. No animation files are included. Default temporary status is one affected actor turn; GM can edit the duration (0 = until removed).
- Stock display names and book titles revised. Stable IDs and compendium keys, historical filenames/asset paths where necessary and actor advancement are preserved. For existing worlds, back up first and use the GM-only renamed-stock migration in Settings → Deedforged playtest content. Review its preview, then confirm. Imported adventure journals/scenes are not automatically overwritten; reimport in a new world if you want the new display names. The system ID and brand stay Deedforged pending a name decision.
- Replaced five distinct portrait designs (seven system image files, including the three medic copies) and one space-station cover. Replaced the matching PDF illustrations. Maps without identified visual flags were retained. New standalone system-neutral PDFs include ORC notices; the supplied official license is unchanged.

## Book names
| Old title | New title |
|---|---|
| The Lantern at Reedwater | The Beacon at Siltmere |
| Fractured Horizon | Sunderspan Cycle |
| Worlds Beyond | Atlas of Uncharted Worlds |
| The City of Glass | The Resonant Spire |
| Shadows in the Dark | Threshold of Dread |
| The City That Forgot the Sun | The Archive of Stolen Names |
| Starbound Horizons | Beyond the Last Starway |
| The Silent Signal | Vesper's Last Signal |
| The Museum After Midnight | The Alderwick Exhibit |
| The Quiet Orbit | Crisis at Kestrel |
The Artisan's Handbook remains unchanged at the owner's request. The village of Reedwater is now Siltmere; Meridian is now Kestrel. In campaign Book 3 the focus remains the stolen identities and names rather than a lost sun.

## Display names
Divine Smite → Dawnstrike; Second Wind → Rally Breath; Greater Restoration → Renew Vitality; Relentless Endurance → Unbroken Resolve; Barrow Wight → Moundbound Shade; Shire Scout → Hill Scout; Pathfinder → Trailfinder. Generic folklore and descriptive mechanical vocabulary are unchanged.

## Adventure comparison and limitations
The earlier v0.4.12 screening covered 48 books, 48 targeted exact phrase searches, public listings, native compendiums and a sheet-by-sheet visual inventory. No exact copied protected passage or outside image was established. The latest follow-up compares the flagged plot summaries:
- [Fableweld RPG Kit](https://fableweld-labs.itch.io/fableweld-rpg-kit) listed the exact old Reedwater title. The full external sample was not available for comparison. The renamed adventure's existing ferry rescue, damaged bridge and beacon rescue remain; independent origin still needs confirmation before sale.
- [The City of Glass](https://rutibex.itch.io/the-city-of-glass) is a different public-facing setting. The Resonant Spire concerns a superhero city's harmonic broadcast and linked nodes.
- [The Silent Signal](https://books.google.com/books/about/The_Silent_Signal.html?id=8dA80gEACAAJ) is a fiction title with a different story; Vesper's Last Signal is an isolated relay rescue.
- [The Museum After Midnight](https://www.kobo.com/us/en/ebook/the-museum-after-midnight) describes a different mystery; The Alderwick Exhibit concerns an archivist spirit, missing plaque and return of a name.
- [The Quiet Orbit](https://play.google.com/store/books/details/Alisa_J_Lawson_THE_QUIET_ORBIT?id=23MZEgAAQBAJ) features a lone chemist on a spacecraft named Meridian. Crisis at Kestrel concerns a station reactor, rescue and evacuation; the station name was also changed.
- [The City That Forgot the Sun](https://books.google.com/books/about/The_City_That_Forgot_the_Sun.html?id=9p7WEQAAQBAJ) is a dystopian novel. The Archive of Stolen Names is a supernatural challenge about stolen identities and a misleading clock.
- [Fractured Horizon](https://store.steampowered.com/app/2704280/Fractured_Horizon/) is a platform game, not the five-book multiverse campaign. Changed the series title to reduce confusion.

These are targeted public-summary and phrase comparisons, not access to entire protected books and not an exhaustive plagiarism or reverse-image search. Title changes are precautionary trademark/market-distinction changes, not findings of copyright infringement. See the original v0.4.12 audit for the detailed baseline. The [US Copyright Office](https://www.copyright.gov/register/tx-games.html) distinguishes rules and methods from protectable expression; [USPTO clearance](https://www.uspto.gov/trademarks/search) is a separate step.

## Art and rights
New generated designs: teal-pulse medic (3 matching asset copies), crystalline alien trade broker, bronze/teal bionic marine, fabric-and-ceramic augmented guard, field doctor with a fictional non-cross emblem, and Kestrel cover with no protected medical emblem. No third-party art was added. These are generated project replacements, not certified CC0 or public-domain works. The original inventory and generated/edit history are relevant provenance; copyrightability and non-infringement cannot be guaranteed. See [US Copyright Office AI guidance](https://www.copyright.gov/newsnet/2025/1060.html). For commercial distribution, verify platform AI policies, obtain contributor rights and a code license, and use human-made owned, properly licensed, or verifiably public-domain artwork where required. The [Red Cross restrictions](https://uscode.house.gov/us/usc/119-136/t18/s706/) led to the medical emblem replacement. [JB2A's referenced noncommercial license](https://creativecommons.org/licenses/by-nc-sa/4.0/) is why the animation modules are optional and no animation assets are bundled; user must hold any necessary use rights.
The supplied ORC License PDF has SHA-256 3fffe0fe69781b7115bccbfa0f51489e0a073c211772f5ebcd84d34f88f19b29 in each package. The reserved brand/art/story policy remains, subject to rights held by the publisher. No new permission is granted for third-party content.

## Verification
136 automated tests passed, 0 failed. All 36 rules/reference PDFs and 13 neutral adventure PDFs opened (1,346 pages excluding license copies); no internal page links pointed beyond document bounds. Native compendiums retained, 577 stock items loaded in test. No live Foundry UI test was performed; verify selection, token HUD, durations, undo/manual adjustments, visibility and optional effects in a fresh test world. This is a conditions/IP-focused update, not a fresh exhaustive mechanics balance audit.
Read-only baseline: Allucardus/DeedForged-system main at d3fb972e1930a1bccde1aed89e2494dfaeef65f6 (v0.4.10); feature/compendium-browser 0 ahead, 7 behind at time of comparison. Local v0.4.12 work used as the base. No GitHub writes occurred during preparation. Publication is authorized separately; the main and programmer branches are compared again before publication. To install, shut Foundry down, back up the world and old system, and replace the entire Data/systems/deedforged folder. Do not mix files from old and new releases.
