# Deedforged — Development changelog
**Kurt Palmer | December 29, 2026 | History through the v0.4.17 working revision**

This is a chronological record of design decisions and documented packages, not a claim that every feature was shipped to GitHub or tested in a live Foundry world. Early milestones are grouped by development phase because exact release numbers are not established by the surviving notes. Later entries are based on the release notes in the system package. Superseded mechanics are included for historical context, not as current rules.

## Changelog maintenance policy
- Update this file for every change or correction, whether rules, Foundry code, art, books, data migration, or documentation.
- Record the version/date, changed behavior, affected books or system files, compatibility and migration notes, and verification status.
- Distinguish draft decisions, tests, and actual releases; retain superseded entries as history.
- Maintain matching copies in all three GitHub repositories: the Foundry system, Deedforged PDF library, and system-agnostic adventure library. Update and publish the changelog with every change or correction.

## Before numbered release records
### 1. Original universal RPG design
- Classless characters grow through relevant use of stats, skills and powers. The original rank-zero result of 1 was named Beginner's Luck; subsequent stages were d4, d6, d8 and d10.
- Five uses were originally planned for skills and powers, 25 for attributes. Power growth could buy die size, extra dice or distance. Players could make separate copies of a power and advance each differently.
- Three actions per turn; extra actions bought boosts. Physical and Mental Health were separate, with injury penalties. Attacks and powers shared the same resolution system.
- The first rulebooks introduced fantasy rules, a generic bestiary and the teaching adventure The Lantern at Reedwater.

### 2. Rules and playtest foundations
- Opposed attacks, round defense, temporary reaction rolls, flat armor, mental versus physical damage, typed resistance and weakness, minimum damaging Harm, and flat Harm progression gradually replaced early models.
- Movement began at 10 ft., growing in 5-ft steps on its own paced progression. Special movements, ranged attacks and range costs were added.
- Skills were consolidated into base skills, specializations and mastery. Gear stopped gaining ranks. Weapon traits, mundane gear and special magic/technology items were added.
- Starter packages, use trackers, health growth, companions, familiar bonds, crafting, sci-fi/horror settings, and more books were designed.
- The Foundry system grew from basic actor/item sheets into automated roll dialogs, attacks and defenses, advancement, damage, condition effects, action counters, maps, portraits and compendiums.

### 3. Early playtest and collaboration
- First playtest showed that heroes did not rank up during a session. Starter training, optional one-shot bonus Marks, and longer-term growth were revised; duplicate/overlapping skills reduced.
- Defense became a single round score, with six basic defenses and optional Shield Block; reaction can reinforce one hit or change type.
- Native Foundry compendiums, game-content imports, GM-confirmed learning and clean UI became priorities. Programmer branch work takes priority over conflicting revisions.
- ORC open rules notice adopted; Deedforged name, art and original story material reserved. Official license PDF bundled separately.

## Documented version history
### 0.3.0 — Playtest baseline
- Recorded playtest-era rules and starter content; later releases superseded parts of this baseline.
### 0.3.3 — Private native catalog and communication tools
- 577 canonical stock entries (182 skills/specializations, 169 powers, 226 equipment/projects/modes); safe catalog migration preview; 24 transparent tokens.
- Native image hover, image chat sharing, private messaging/language features and dice tray introduced; encounter PH and MH care tracked separately.
### 0.3.4 — Compendium-only data
- Native packs become the source of truth rather than runtime catalog.json. Retains stock identities and migration safety checks.
### 0.3.5 — Expanded starter adventures
- Silent Signal and Museum After Midnight each expanded to 36 pages, with four tactical maps, six pregens, creature records and color-coded journals.
### 0.3.6 — Adventure storytelling
- Both new starters grew to 39 pages, with GM backstories, secret/clue guidance, read-aloud opening and four keyed rooms.
### 0.3.7 — Foundry v14 identity and map tools
- Controlled-token chat speaker and native portrait work; ancestry/background and origin traits, Common + ancestry language; 60 transparent player tokens.
- Labeled map counters; then-current defense minimum d4. Books separated into Deedforge-PDF-s.
### 0.3.8 — Compendium browser and scaling adventures
- Programmer's native compendium browser integrated, preserving 577 stock entries. Circular draggable watches, map +/- and hide/show; player zoom fallback.
- 100 additional tokens (160 total); five scaling adventures, 55 actors, 20 scenes and 10 journals.
### 0.3.9 — Private crafting and visual effects
- Defense matchup penalties standardized to attacker −1/+1. Tiered crafting and supporting knowledge requirements. Optional Sequencer visuals and campaign memory preview.
- Historical maximum-face critical still used in this release.
### 0.4.0 — Criticals, points and boss roles
- Introduced trained matching-dice criticals (then roll boosts), shared themed player/GM pools, Mob/Encounter/Solo roles, telegraphed boss effects and visual dependencies.
- Full campaign path concept expanded across genres.
### 0.4.1 — Point ledger and acquisition approval
- Carry points across sessions; reset at adventure/volume or distinct downtime. Helping Hand removed. GM approval requests and actor-specific acquisition locking.
- Theme names expanded, spend limits and reward history clarified.
### 0.4.2 — Dice interface redesign
- Compact original dice controls and calculator; roll modes, modifiers and native roll handling.
### 0.4.3 — Foundry 14 chat integration
- Revised dice tray for the new rich-text composer; further sidebar diagnostics.
### 0.4.4 — Sidebar isolation
- Standalone detached dice controls; diagnostic work on sidebar tab failure. A fresh Deedforged world worked in the reported playtest; old world remained affected.
### 0.4.5 — Chat portrait and messenger
- GM recipient option, configurable chat portraits and controlled-token speaker. Retains current-user exclusion and native command handling.
### 0.4.6 — Resource counters and simulations
- Critical feedback on normal skill checks; color-coded actions, reactions, PH/MH heal slots and movement. Manual resource adjustment. Reproducible combat simulator.
### 0.4.7 — Balance revision
- RP changed to d4−1 for all checks. Novice PH/MH reduced to 7 each; one trained attribute, five trained skills, three trained powers. Health and creature profiles rebalanced.
- Higher starting tiers and Mob/no-reaction rules retained. 110 automated tests reported, not live client tests.
### 0.4.8 — Encounter builder
- Mathematical encounter estimate with risk categories and reproducible party/enemy simulations; expanded GM tools.
### 0.4.9 — Boss creator, defeat and books
- Editable Solo boss presets, counterplay guidance, forgiving defeat: zero health incapacitates without automatic death. Additional reference books, worlds and travel content.
### 0.4.10 — Public package and documentation maintenance
- Separate Foundry and book repositories maintained; duplicate Discord PDFs and standalone defeat/recovery volume removed from revised distribution; recovery guidance moved into themed rules.
### 0.4.11 — Clarity and rules revision
- Matching trained dice grant one bonus success per extra matching die, even if below CR; no extra face boost. Flexible initiative, minimum Harm, mental armor, language learning (10 Marks), chosen injury dice.
- One successful PH and one successful MH heal per target per encounter; failed attempts no longer capped. Potions heal 1 plus successes, subject to dose cap. Companion command and vehicle skill checks. Core reference tables and layout repairs.
### 0.4.12 — Current working revision (approved design)
- Round movement to nearest 5 ft. using cumulative measured distance; exact diagonal distances before rounding.
- Shield Block adds an additional Melee Combat die instead of fixed equipment d4.
- Perfect Defense: trained matching defense dice grant one optional damage-negation charge per round. Other effects still apply.
- Area attack uses one shared roll against each affected target independently; each gets full legal Harm bonus, once per attacker/target/round. Each area boost adds 5 ft. radius.
- Recovery V maximum 2 for base, 3 for relevant specialty, 4 for mastery. Potion dose caps unchanged. Remove separate Stabilize action.
- Fortune Points is the universal party pool; setting-specific names remain. Range and point-earning tables revised.
- System-agnostic adventure editions requested as separate distribution (not a mechanics replacement).
- Publication/completion status: see accompanying implementation report and tests; this entry records approved design, not proof of release.

## Historical sources
Conversation design and playtest decisions; PLAYTEST_v0.3.0.md; RELEASE_0.3.3_PRIVATE.md through RELEASE_0.4.11.md; current approved v0.4.12 decisions. Historical versions are not installation recommendations. 

## v0.4.13 — condition reference and IP risk reduction
- Added native token conditions, top-left status panel, optional animations, and alphabetical trait/condition reference.
- Renamed flagged titles, setting names, powers and creature labels; safe GM stock migration preserves progress.
- Replaced risky art, added neutral ORC notices, and retained native compendiums.
- Passed 136 automated tests; all 49 updated PDFs opened. Private build verified before publication; v0.4.13 is the version selected for GitHub publication.
- Publication recorded: all three GitHub main branches now contain v0.4.13 — system d64b44e, PDF library 1251430, and system-agnostic library 6254f5e. The 13 system-neutral adventures, original ORC document, notices, README and release notes were published separately; all 18 file paths were verified by Git blob hash. Programmer branches were not modified.


## v0.4.14 — Character creation and customizable campaign calendar
- Integrated gryvon's seven character-creation commits through b498766, preserving the native compendium browser, existing starting rules, and history. Added the nine-step wizard and native ancestry (17), background (16), and origin trait (11) reference packs. No existing PC items or Marks are rewritten automatically.
- Improved visible world Item and custom compendium origin discovery, linked origin validation for same-name reference copies, origin images and localized type labels. Existing origin traits remain access keys, not bonus powers. The GM approves origin choices at the table; equipment remains a wishlist rather than an automatic budget.
- Added a shared, persistent, system-native campaign calendar accessible from token controls, Settings, and GM desk. Customize calendar/era names, 1–14 weekdays, 1–24 months (1–120 days each), year/date, epoch weekday, and optional repeating leap years. Browse months without moving time; GM can advance/reverse days or weeks and add/edit/remove public dated events.
- Calendar changes do not alter combat, health, Fortune Points, or crafting/downtime mechanics. All clients can view the date; only GMs can change the date, calendar structure or events. No external calendar module is needed.
- Verified 137 automated tests on the programmer branch, then 143 on the combined build (including permission, calendar rollover, custom origin references, and native pack regression checks). Foundry VTT v14.371 remains the compatibility target; live Foundry UI testing is still needed.
- Foundry-only feature update. The tabletop rules, adventure PDFs, ORC license, and art are unchanged. Changelog copies are maintained in the three repositories.

## v0.4.15 — Campaign-themed calendar and dedicated toolbar
- Moved the native campaign calendar to its own top-level left scene-toolbar control for players and GMs, retaining Settings and GM Desk launchers.
- Added six visual presets, automatic campaign-genre matching/manual override, and a GM-only Custom appearance editor with live preview, colors, type, textures, border radius, logo and background. Appearance uses a distinct synchronized world setting.
- Added configurable month/season artwork, optional cosmetic lunar cycles and categorized public events (existing events remain General); share theme and calendar structure JSON independently without transferring dates/events. No combat or tabletop rules changed.
- All 147 Node contract/regression tests passed. Six rendered Handlebars theme and player views checked; live Foundry v14.371 scene-toolbar and multiplayer verification still pending. Existing character creation, native compendiums and other programmer branches preserved.

## v0.4.16 — Four-source traits and long-term personal goals (December 29, 2026)
- Built on programmer merge PR #3 (the existing nine-step creation wizard and starting-equipment shop). The wizard now selects one enduring Personal Goal and exactly four distinct traits before existing skill and power selection. Allocate freely among matching ancestry, background, Personal Goal and Universal; no category quota. Existing five skills and three powers, starting tiers, portrait, custom designer, checkout, and saved-build recovery are retained.
- Added 16 default character goals with recurring milestones, 32 goal-linked traits and 12 Universal traits to the existing native trait reference pack (55 traits total). Long-term goals are the existing character story goals, not a second reward pool. Custom goals and traits can be agreed with the GM. Each goal and Universal trait has at least one stock unlock.
- Classified 62 stock powers and specialties (including Dual Wielding and Improvised Weapons mastery specialties) as trait-required. Blank requirement means universal. All normal prerequisites, slots, rank and advancement still apply. Existing actor-owned entries, Marks and original identity slots are preserved; fill new slots and choose a goal voluntarily for existing heroes. Gated entries retain Marks if their requirement is lost.
- Personal story goal control now supports persistent milestone notes, even before an adventure begins. Existing GM-confirmed +1 shared point per hero per adventure remains; selecting a goal or logging a note never grants a point. Adventure-specific goals are milestone options.
- Corrected old two-trait wording and adventure reward terminology in 34 PDFs; 15 include the current five-page Character Goals & Traits reference, which is also available separately. Other historic running headers remain historical; appendix governs this revision.
- Validation: 150 automated Node tests passed (including native pack integrity, goal persistence, source eligibility, all stock goal/universal-trait unlocks, mastery gating, and the programmer's checkout regressions). PDF page edits rendered and inspected. Live Foundry v14.371 wizard, character-sheet rendering and multiplayer rewards still require a world smoke test. No changes to the programmer's branch.

## v0.4.17 — Focused play usability (December 29, 2026)
- Clarified Mental Armor Reduction and colored PH reduction red / MH reduction teal. Removed redundant visible numbers from action, reaction and PH/MH healing circles; retained manual correction and accessible counts.
- Replaced dense point spending form with an affordable-effect picker, short costs, selection-specific description and contextual controls. Named pending actions can supply an exchange reference; existing GM approval, shared pool ledger, consent and no-repeat checks retained.
- Simplified boss builder with automatic tier/mechanic presets and expandable customization. Added 12 optional rollable special powers and eight GM-run mechanics with warnings, costs and counterplay. Encounter builder defaults to current scene/player-owned party or sample, offers a refresh button, collapses advanced assumptions and detailed statistics, and defaults estimates to 500 trials.
- Map counters default to roughly one grid square; GM can adjust each counter's size and visibility (everyone, GM only, selected players). Each user can independently resize their own display. Legacy counter drawings are normalized on opening the GM manager, retaining center, values and previous audience. This is presentation visibility, not confidential storage.
- Foundry-only update targeting v14.371; no changes to PDFs, compendium content or prior programmer wizard/checkout work. All 154 automated tests passed, including focused counter, boss-power, point-picker and sheet regressions. Modified templates compiled and both builder forms rendered for inspection. Live multiplayer/UI testing remains necessary.
