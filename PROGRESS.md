# Progress log

## 2026-10-19, setup session
- Preserved the Flutter prototype on branch `prototype-2025` and moved it to `legacy/flutter-prototype/` (nothing deleted).
- Added design references: `docs/design/app/` (10 screens), `docs/design/website/` (6 pages plus the warm color direction), `docs/design/system/` (brand book and tokens), `docs/HANDOFF.md`.
- Added `PLAN.md` (5-day plan) and `CLAUDE.md` (agent rules).
- Next: Day 1 items in PLAN.md.
- Needs Emily: nothing yet. To demo on a device she will need a Mac with Xcode 16 and her iPhone in Developer Mode.

## 2026-10-19, plan update from Emily
- Demo target is the iOS Simulator on Emily's Mac (not a device). Added `scripts/demo.sh` and a CI check for it to Day 5.
- Emily has a paid Apple Developer account and wants TestFlight the week of Oct 26. Added a TestFlight readiness section to PLAN.md.
- Needs Emily (next week): her Apple Team ID, confirm the bundle ID `com.emilykenney.selvo`, create the app record and an App Store Connect API key, add the three repository secrets.

## 2026-10-19, build run 1 (11:56 to 14:00 Central)

### Shipped
- Day 1 foundation: XcodeGen `project.yml`, `Selvo` app target, `SelvoCore` package, theme tokens generated from `tokens.json` by `scripts/gen_tokens.py` (CI fails if they drift), Lexend and Atkinson Hyperlegible bundled with their OFL licenses, core components (PrimaryButton, QuietButton, LinkButton, BackButton, HelpButton, IconButton, MessageStrip, Tile, SuggestionCard, TopBar, Wordmark, Orb, Screen).
- Day 2: Welcome, 5 step supporter setup, Profile model and JSON store, seeded demo profile for Lucas (SF Symbols, no photos of people), Home, tile grid with fixed slots and paging, PhotosPicker on tiles (long press a tile).
- Day 3: Choose your words (three suggestions, Another, Incorrect, Undo, Clear, Show), SuggestionStack, SavedPhraseProvider, SuggestionEngine with timeout and fallback, on-device model provider behind `#if canImport(FoundationModels)` and an availability check, Speak with AVSpeechSynthesizer, one haptic and the Spoken state, Show mode.
- Day 4: Listen (on-device speech recognition when the phone supports it), Help (confirm, then the attention screen), Settings (text size, theme side by side, speech rate, reading font, voice). Daylight on every screen.
- Day 5 and TestFlight readiness pulled forward: `scripts/demo.sh`, app icon, launch color, `docs/DEMO.md`, `docs/TESTFLIGHT.md`, `docs/APP-STORE-READINESS.md`, `Config/Signing.xcconfig` (Release only, `[EMILY_TEAM_ID]` placeholder), `PrivacyInfo.xcprivacy`, purpose strings, manual `.github/workflows/testflight.yml`.

### Verified, and how
- CI on `macos-15` (`.github/workflows/ci.yml`), all green on main, for example https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39297500155 (commit c368a01). Jobs:
  - SelvoCore `swift test` and the generated token check.
  - App build, 18 unit and screenshot tests, and 3 UI tests on an iPhone 16 Simulator (Xcode 16.4). The UI test walks Home, Photos, Coffee, a suggestion, Speak and sees Spoken, Another replaces the stack, Show, Help in two taps, and Settings, using saved phrases only (the offline path; the app makes no network calls).
  - `scripts/demo.sh` itself: installs XcodeGen, generates, builds for an iPhone 16 Simulator, boots, installs, launches with the demo profile and checks the app is still running. Passed.
  - A Simulator build with Xcode 26, because App Store Connect has required the iOS 26 SDK for uploads since April 28, 2026. This also compiles the Foundation Models provider. Passed.
- Screenshots: every screen in Nightlight and Daylight at default and accessibility XL text (ImageRenderer), plus real Simulator screenshots from the UI test (`ui-*.png`). I reviewed them, then a separate reviewer agent compared them with the artboards; its P1 and P2 findings were fixed (tile wells, clipped ring in Settings, suggestion text scaling, centered heroes, 56pt secondary buttons, title centering, page dots, fixed size wordmark).

### How to see CI images (for future runs)
- Artifact downloads are blocked from the agent sandbox, so CI also commits images to the `ci-screenshots` branch (`screenshots/` and `demo/`, each with a `SHA` file). `git fetch origin ci-screenshots` and read them from there.

### Readings I took (Emily did not need to answer)
- Setup steps: 1 name, 2 people (the artboard), 3 places, 4 text size and theme side by side, 5 voice. Phrases are seeded from the demo set instead of a setup step. The final button reads Finish. The help phrase is copied from the demo profile; it needs its own editor (added to PLAN).
- "I already have a profile" loads the Lucas demo profile.
- In the Simulator the demo profile loads automatically on first launch; `-SelvoDemoProfile NO` shows Welcome; `-SelvoResetProfile` starts clean (UI tests use it).
- Tapping a tile opens Choose your words (as the artboard links do). Speak on a tile grid speaks the tile label.
- Tile wells stay surface-sunken. Tinted wells were tried and removed: the brand book reserves surface-brand-tint for selection and indigo is decorative only.
- The drawn wordmark stands in for the logo file, which is not in the repo.
- Speak and Listen labels are 20pt as on the artboards (`TypeScale.primaryAction`); every other label uses the 17pt `label` token.
- Screen chrome (top bar, quiet button rows) stops growing at the largest standard text size so Back, titles and Help stay readable at accessibility sizes.
- Purpose strings say speech stays on the phone only when the phone can recognize speech by itself, which is accurate.

### Later in the run
- Supporter editing: Settings has a "For supporters" section with Edit Photos, Places, People, Phrases (hide and show on grid without moving other tiles, rename, add a tile with a symbol) and a Help message editor with a live preview. SelvoCore tests cover hide, unhide, add and rename keeping positions.
- Accessibility audit UI tests run Apple's `performAccessibilityAudit` on Home, Photos, Choose your words, Show, Help (both screens) and Settings. Pixel contrast and Dynamic Type audit types are left out on purpose (contrast is checked against tokens in TokensTests; chrome caps text growth by design; screenshots cover accessibility XL). One Settings note, "Potentially inaccessible text" with no element attached, is allowed for now and needs a look with Accessibility Inspector. Main went red for about 25 minutes while these audits were tuned; it is green again (see the last run below).
- Top bar titles shrink a little before truncating ("Help message", "Edit Photos").
- Supporters can move a tile earlier or later (press and hold a name in the tile editor, or the VoiceOver actions). Only the two swapped tiles change slots.
- Second review pass by a fresh reviewer agent: every earlier fix held. Fixed after it: Help pill stays on one line at accessibility sizes, Speak shadow sits on the capsule only (not the label), Home tiles never clip their labels and the Home grid scrolls at accessibility sizes, orb glow no longer clipped, Settings caption "Both shown side by side. Lucas chose Nightlight at setup.", Edit tiles wells all surface-sunken and "Put back" instead of "Show on grid" (Show is a reserved product term), dark status bar on the attention screen, and Coffee's Another stack now uses the artboard alternates.
- The accessibility audit waits for navigation to settle; one run failed with "hit area too small" while tiles were still sliding in.
- Final state: all five CI jobs green on main at 5313f19, https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39305838251 (SelvoCore tests, app tests with 13 screenshot tests and 7 UI tests including the accessibility audits, scripts/demo.sh, Xcode 26 build).
- Left as is and why: the Settings Voice row says "Voice: default" until a voice is chosen (the artboard's "Daniel, warm" is sample data); the Undo link is ink-muted until there is something to undo; the Home greeting wraps a little early at default size (cosmetic).
- For Emily to decide: on Daylight the wordmark's "vo" uses the deep teal from App-Home-Day, while the brand book says it stays the orb teal as a logotype.
- Known screenshot limitation: multiline text fields (help message editor) draw as placeholders in ImageRenderer screenshots; they work in the app.

### Next
- Tile reorder for supporters.
- Trace the Settings audit note on a Mac.
- Friday polish: second artboard comparison pass on the latest screenshots, real device check of haptics and voices.

### Needs Emily
- On her Mac: Xcode 16 from the App Store (open it once and add the iOS platform), Command Line Tools, Homebrew (https://brew.sh). Then `./scripts/demo.sh` from the repo. See `docs/DEMO.md`.
- Next week for TestFlight: her Apple Team ID, confirm the bundle ID `com.emilykenney.selvo`, register it, create the App Store Connect app record and an API key, and add four repository secrets `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `APPLE_TEAM_ID`. See `docs/TESTFLIGHT.md`.
- The real logo artwork (the orb and wordmark files) if she wants it in the app instead of the drawn version.

## 2026-10-19, build run 2 (13:55 to about 15:00 Central)

### Shipped
- Accessibility pass (Day 4), checked off. A separate agent read every view:
  - VoiceOver actions "Choose a photo" and "Remove photo" on tiles. These match the long press menu.
  - Voice Control answers to the word on screen for choice pills, theme swatches and Hide / Put back.
  - With Differentiate Without Color on, page dots no longer rely on teal alone.
  - On Home and Setup, VoiceOver no longer stops on an empty top bar heading.
  - Reduce Motion needed no change: the only animations are fades, which is the brand book's reduced form.
- Scrolling areas fade at the bottom edge. A line about to pass under a pinned button is no longer cut through its letters, and the fade hints that more is below. Screens with the orb are left unfaded so the glow is not clipped.
- Settings shows the real default voice name ("Voice: Samantha" in the Simulator) instead of "Voice: default".
- The orb is smaller at accessibility text sizes on Listen (96pt) and Welcome (96pt, wordmark 44pt), so the text keeps the space.
- Choice pills have 32pt side padding, so a label stays clear of the check mark at large text sizes.
- New UI tests:
  - Supporter tile reorder: moves Coffee later in Edit Photos, checks the list and the grid, relaunches, and checks the grid again.
  - Real Simulator screenshots at accessibility XL (`ui-axl-*.png`) of Home, Photos, Choose your words (top and scrolled), Settings (top and scrolled), Help confirm and the attention screen.
- The Settings accessibility audit exception is removed. Settings at the top, Settings scrolled and Setup step 4 all pass the full audit, except contrast and Dynamic Type, which were left out on purpose last run. The earlier note no longer appears; most likely last run's Slow and Fast fix cleared it.

### Verified, and how
- CI green on every push this run. The last run was https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39313343548 (commit b731751). All four jobs passed:
  - SelvoCore tests and the token check.
  - Build with 20 unit and screenshot tests and 10 UI tests on an iPhone 16 Simulator.
  - `scripts/demo.sh` (passed).
  - The Xcode 26 build.
- Screenshots reviewed from the `ci-screenshots` branch (`ui-09-settings`, `ui-10-edit-photos-moved`, all `ui-axl-*`). A reviewer agent that had not seen the code compared the earlier set with the artboards. Fixed from its list:
  - The Settings caption cut under the Voice row.
  - The clipped heard text at accessibility XL.
  - "Voice: default".
  - The clipped scrolling content at accessibility XL. Most of these were ImageRenderer limits; the real `ui-axl-*` shots show the content scrolls correctly with the fade.

### Readings I took
- The tile reorder item said "check when verified on a device". I took a Simulator UI test that drives the real context menu and survives a relaunch as enough for the demo. Haptics and voices still need a device check.
- The Text size pills keep growing "A" sizes (the artboard has all three at 17px with the middle one selected). Growing sizes show what each choice does, so I kept them.

### Open, for a later run or for Emily
- Undo when there is nothing to undo is shown by color only (teal vs ink-muted); VoiceOver says "dimmed". This needs a design call, for example hiding the arrow when it is off.
- Reviewer P3 polish not done:
  - Hide / Put back eye icons look heavy at accessibility XL.
  - The heart glyph for Mom vs the person glyph for others.
  - The Daylight wordmark "vo" color: the brand book says orb teal, App-Home-Day uses deep teal. Needs Emily to choose.
  - The Help message preview uses a full danger fill.

### Next
- Every item through Thursday and the TestFlight readiness section is done. Friday: a final artboard comparison pass on the latest screenshots, and the final PROGRESS summary.

### Needs Emily
- On her Mac: Xcode 16 from the App Store (open it once and add the iOS platform), Command Line Tools, and Homebrew (https://brew.sh). Then run `./scripts/demo.sh` from the repo. See `docs/DEMO.md`.
- For TestFlight next week:
  - Her Apple Team ID.
  - Confirm the bundle ID `com.emilykenney.selvo` and register it.
  - Create the App Store Connect app record and an API key.
  - Add the repository secrets `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `APPLE_TEAM_ID`. See `docs/TESTFLIGHT.md`.
- Choose the Undo off-state cue and the Daylight wordmark "vo" color (see Open above).
- The real logo artwork, if she wants it in place of the drawn wordmark.


## 2026-10-19, build run 3 (15:56 to about 16:40 Central)

### Shipped
- Undo with nothing to undo no longer relies on color alone: the arrow is hidden and the word stays ink-muted. The arrow keeps its space, so nothing moves. With something to undo, the teal arrow and word show as before.
- The Show link uses the artboard icon (a card frame with three lines), drawn as a small shape that grows with the text. `LinkButton` now takes any icon; the SF Symbol form still works.
- Choose your words at accessibility XL: the message strip stops growing at accessibility1, and the "Suggested for Lucas" caption stops at xxxLarge, so the cards keep more room. Show still turns the message to full size.
- Listen at accessibility XL: the "Replies are on their way" caption and Show replies now grow together and stop at accessibility1, so the heard text keeps the space and Show replies no longer looks smaller than the caption.
- Help message editor caption reads "...when you tap Help and then “Yes, show it”."

### Verified, and how
- CI green on 6819d74: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39324256133. All four jobs passed: SelvoCore tests and token check, build with unit, screenshot and UI tests on an iPhone 16 Simulator, `scripts/demo.sh` (passed), and the Xcode 26 build.
- Screenshots reviewed from the `ci-screenshots` branch for 6819d74: `ui-03-suggest` (new Show icon, Undo off with no arrow), `ui-axl-03-suggest` (strip smaller, the selected card fully visible), `07-listen-night-axl` (more heard text visible).
- A reviewer agent that had not seen the code compared all 71 screenshots from e235405 with the artboards and brand rules. It found no P1 items: no copy or rule breaks, one glow per screen, Speak, Back, Clear and Help in place, three suggestions everywhere.
- The suggestion caption cap (e28cb6c) is green too: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39326214151, all four jobs including `scripts/demo.sh`. In `ui-axl-03-suggest` the second card now shows below the selected one.

### Readings I took
- Text size default. The artboard has three sizes (24, 30, 38) with the middle one as default. The app has Standard, Large and Larger, where Standard follows the phone setting and the others raise it. Lucas is on Standard, so the first pill is selected. I kept this, because a size smaller than the phone setting would go against "the phone's own larger setting wins".
- The Another set pairs styles by meaning ("Coffee. Now. Please." is witty), not by the artboard's placeholder order. Kept.
- Not changed, judged as SF Symbol drawing differences rather than layout: the filled parts of the photo, house, car and bed symbols, and the Places pin shape. A custom icon set would be needed to match the artboard strokes exactly.
- Settings at default text size scrolls a little, so the font caption sits under the bottom fade above the Voice row. The fade is the scroll hint; the Supporter section is below it anyway.

### Next
- Friday: one more artboard pass on the final build and the final PROGRESS summary. Optional polish if time allows: a matching Places icon, the person avatar in Setup, and the selected pill check at accessibility XL.

### Needs Emily
- On her Mac: Xcode 16 from the App Store (open it once and add the iOS platform), Command Line Tools, and Homebrew (https://brew.sh). Then run `./scripts/demo.sh` from the repo. See `docs/DEMO.md`.
- For TestFlight next week: her Apple Team ID; confirm and register the bundle ID `com.emilykenney.selvo`; create the App Store Connect app record and an API key; add the secrets `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `APPLE_TEAM_ID`. See `docs/TESTFLIGHT.md`.
- Choose the Daylight wordmark "vo" color (orb teal per the brand book, or deep teal per App-Home-Day).
- Optional: say whether the Undo off state (arrow hidden, word muted) reads right to her.
- The real logo artwork, if she wants it in place of the drawn wordmark.

## 2026-10-19, build run 4 (17:55 to about 18:50 Central)

### Shipped
- Home: Photos, Places, People and Phrases now use line drawings traced from the App-Home artboard SVGs (24 unit box, 1.8 stroke, 32pt), so all four match each other and the artboard. The old SF Symbols were filled (photo), a different pin shape, and different sizes. New file `Selvo/Components/ArtboardGlyphs.swift`; `TileArtwork` has a `.drawing` case.
- People icons: the demo profile uses the two-person icon (`person.2`) for Mom, Emily, Blake, Dad and Sam, as in App-Setup and App-Photos. Mom no longer shares the heart with "Thank you". New people added in setup start with it too.
- The check on a selected choice pill (Text size, Speech rate, Reading font) grows with the text up to xxxLarge, so it still reads beside the large "A" at accessibility XL.
- Hide and Put back in the tile editor: the eye is small and regular weight, so the word leads.

### Verified, and how
- CI green on every push this run, all four jobs each time (SelvoCore tests and token check, build with unit, screenshot and UI tests, `scripts/demo.sh`, Xcode 26 build):
  - 67922bb https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39338554960
  - 3ae4904 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39339585073
  - 3f2577a https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39340668072
- `scripts/demo.sh` passed in CI on the last commit.
- Screenshots reviewed from `ci-screenshots`: `03-home-*` (all four drawings), `02-setup-*` (two-person icon), `09-settings-*-axl` (check), `10-edit-tiles-night-axl` (eye).
- A reviewer agent that had not seen the code compared Home, Setup, Photos, Settings and Edit tiles with the artboards: no P1. It confirmed the Photos and Places drawings match. Its People and Phrases size mismatch was fixed in 3f2577a.

### Readings I took
- The artboards use one two-person glyph for every person; I used the matching SF Symbol for tiles and setup rows, and the traced drawing only on the Home destinations.
- Left as is from the review: Photos grid symbols that are filled (Dinner, Home, Car, Bed) and the selected tile check badge (an extra cue that does not rely on color); "Voice: Samantha" (real default voice, the artboard's "Daniel, warm" is sample data); check circles on theme cards (same reason as the tile badge).

### Next
- Friday: final artboard pass on the final build, then the final PROGRESS summary.
- Optional polish from the review: the Settings section under the pinned Voice button at accessibility XL is cut by the bottom fade (scroll hint, as noted in run 3); the Back chevron looks thin at accessibility XL; the setup list at accessibility XL ends at a hard edge above Continue; a hidden tile's icon could dim with its label.

### Needs Emily
- On her Mac: Xcode 16 from the App Store (open it once and add the iOS platform), Command Line Tools, and Homebrew (https://brew.sh). Then run `./scripts/demo.sh` from the repo. See `docs/DEMO.md`.
- For TestFlight next week: her Apple Team ID; confirm and register the bundle ID `com.emilykenney.selvo`; create the App Store Connect app record and an API key; add the secrets `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `APPLE_TEAM_ID`. See `docs/TESTFLIGHT.md`.
- Choose the Daylight wordmark "vo" color (orb teal per the brand book, or deep teal per App-Home-Day).
- The real logo artwork, if she wants it in place of the drawn wordmark.

## 2026-10-20, build run 5 (07:56 to about 09:10 Central)

### Shipped
- `scripts/demo.sh` now runs in CI with Xcode 26 as well as Xcode 16 (a matrix on the demo job). The Mac App Store now offers Xcode 26, so that is most likely what Emily installs. `docs/DEMO.md` says either works, gives the macOS needed for each, and where to get Xcode 16 on an older Mac. The Xcode 26 launch picture is on `ci-screenshots` under `demo-xcode26/`.
- New UI test `SelvoUITests/DemoWalkUITests.swift` walks the rest of the demo script: Welcome then "I already have a profile" to Home; "Set up together" through all 5 steps to Finish and Home greeting the new name; Incorrect removes the chosen card and keeps three, Undo brings it back; Listen opens, shows its status and Stop listening, and stops; Settings switches to Daylight, Atkinson, Lexend and back to Nightlight. Screenshots `ui-demo-*`.
- Polish from the run 4 review: the Back chevron grows with its label (it looked thin at accessibility XL); a hidden tile's icon dims with its label in the tile editor; screenshot renders of non-orb screens end in the same bottom fade as the app.
- From this run's review: the setup voice step says "Choose how fast the words are spoken." (the brand book says not to describe Selvo as speaking for someone); the setup text size preview uses the message size, the same as Settings; setup shows the real default voice name ("Voice: Samantha") as Settings does.

### Verified, and how
- CI green on every push this run, all five jobs (SelvoCore tests and token check, build with unit, screenshot and UI tests, `scripts/demo.sh` with Xcode 16, `scripts/demo.sh` with Xcode 26, the Xcode 26 build):
  - 34826e3 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39426893350
  - 3d1fa1f https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39429662469
  - 8cfa85c https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39431735928
- `scripts/demo.sh` passed in CI with both Xcodes. The Xcode 26 launch picture shows Home with the Lucas profile on iOS 26.
- Screenshots reviewed from `ci-screenshots`: `demo-xcode26/demo-launch`, `ui-demo-07-listen`, `ui-axl-02-photos` (Back chevron), `10-edit-tiles-night-default` (dimmed hidden icon, fade), `ui-demo-setup-4` and `ui-demo-setup-5` (after the fixes).
- A reviewer agent that had not seen the code compared the new shots with the artboards and brand book. Placement, sizes, one glow, three suggestions and copy rules all passed.

### Readings I took
- Kept from the review, as earlier runs decided: the Settings caption under the bottom fade at rest (scroll hint), Show replies before anything is heard (it offers saved phrases, as the caption says), supporter tile reorder (the handoff lists it), the selected ring drawn outside the card (as on the artboards), and Slow and Fast pills in setup (a quick choice; the slider is in Settings).
- Step 1 of setup speaks to the person ("What should Selvo call you?") and later steps name them. Left as is; see Needs Emily.

### Next
- Friday: final artboard pass on the final build and the final PROGRESS summary. Every item through Thursday and the TestFlight section is done.

### Needs Emily
- On her Mac: Xcode from the Mac App Store (Xcode 26 needs macOS Sequoia 15.6 or later; open it once and add the iOS platform), Command Line Tools, and Homebrew (https://brew.sh). Then run `./scripts/demo.sh` from the repo. See `docs/DEMO.md`.
- For TestFlight next week: her Apple Team ID; confirm and register the bundle ID `com.emilykenney.selvo`; create the App Store Connect app record and an API key; add the secrets `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `APPLE_TEAM_ID`. See `docs/TESTFLIGHT.md`.
- Choose the Daylight wordmark "vo" color (orb teal per the brand book, or deep teal per App-Home-Day).
- Optional: whether setup should speak to the person throughout ("you") or name them throughout.
- The real logo artwork, if she wants it in place of the drawn wordmark.

## 2026-10-20, build run 6 (09:56 to about 11:00 Central)

Main was green at the start (8b0e8cd). Every item through Thursday and the TestFlight section was already done, so this run did an early version of Friday's artboard pass on the current build and fixed what it found.

### Shipped
- Incorrect now puts the new suggestion in the removed card's slot, and it takes the selection. Before, the cards below moved up a slot and the new one landed at the bottom. This follows "positions never move". If nothing is left to offer, the open slot closes and the remaining cards stay in order. `SuggestionStack` keeps fixed slots; unit tests updated; the demo walk UI test checks the last card never moves up. `docs/DEMO.md` says the new one arrives in the same spot.
- Settings: the theme caption names the theme chosen at setup ("Lucas chose Nightlight at setup.") and no longer follows the current selection. New `Profile.setupTheme`, set when the profile is made; profiles saved before it was added still load and show only "Both shown side by side."
- Screens with the orb (Welcome, Listen) now end in the same bottom fade as other screens when the text is too tall to fit. Before, at accessibility sizes the heard text was cut flat at the bottom edge, and in the live app it could scroll over the buttons below.
- Primary buttons have 16pt inner side padding and center wrapped labels, so "Set up together" no longer touches the pill ends at accessibility sizes. The Welcome body text uses the full width at accessibility sizes.
- CI writes `build-summary.txt` (errors, failed assertions, test counts) next to the screenshots on the `ci-screenshots` branch. Job logs and artifacts cannot be downloaded from the agent sandbox, so this is how later runs read a failure.

### Verified, and how
- 9262952 and 70098e4: the build-and-test job went red. Logs could not be downloaded, so I added the summary file in 9e8cc5a. That run showed two causes: (1) the new UI assertion was too strict, because the new card can be taller and push the last card down; (2) wider padding I tried on choice pills at accessibility sizes made the audit report "Text clipped" on Settings. I relaxed the assertion to "never moves up" and took out the pill padding change.
- 19c25bb green, all five jobs (SelvoCore tests and token check, build with unit, screenshot and UI tests, `scripts/demo.sh` with Xcode 16, `scripts/demo.sh` with Xcode 26, the Xcode 26 build): https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39449274890
- `scripts/demo.sh` passed in CI with both Xcodes on every push this run.
- Screenshots reviewed from `ci-screenshots` for 19c25bb: `ui-demo-04-incorrect` (new card in the middle slot, "Is there time for coffee?" still last), `ui-demo-09-settings-daylight` (caption says Nightlight after switching to Daylight), `07-listen-night-axl` (heard text fades), `01-welcome-night-axl` (body fades, button label wraps inside the pill).
- A reviewer agent that had not seen the code compared all 81 shots from 8b0e8cd with the artboards and brand book. It found no rule breaks. The items above came from its list.

### Readings I took
- From the review, left as is: the Lexend check sits close to the word at accessibility XL (wider padding fails the clipping audit; the ring and tint also mark the choice); setup step 3 (places) has no "Add a place" row (the artboard shows only the people step; places can be added later in the tile editor); Undo off state without its arrow (decided in run 3); supporter tile reorder (in the handoff); Help attention title weight (uses the heading style).
- The reviewer thought the name from setup ("Maya") did not reach Suggest. That was test order: each UI test launches on its own, and the Incorrect test uses the Lucas profile. Not a bug.

### Next
- Friday: the final artboard pass on the final build (check off the Friday item then) and the final PROGRESS summary.
- Optional: an "Add a place" row in setup step 3, matching "Add a person" in step 2.

### Needs Emily
- On her Mac: Xcode from the Mac App Store (Xcode 26 needs macOS Sequoia 15.6 or later; open it once and add the iOS platform), Command Line Tools, and Homebrew (https://brew.sh). Then run `./scripts/demo.sh` from the repo. See `docs/DEMO.md`.
- For TestFlight next week: her Apple Team ID; confirm and register the bundle ID `com.emilykenney.selvo`; create the App Store Connect app record and an API key; add the secrets `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `APPLE_TEAM_ID`. See `docs/TESTFLIGHT.md`.
- Choose the Daylight wordmark "vo" color (orb teal per the brand book, or deep teal per App-Home-Day).
- Optional: whether setup should speak to the person throughout ("you") or name them throughout.
- The real logo artwork, if she wants it in place of the drawn wordmark.

## 2026-10-20, build run 7 (11:55 to about 13:20 Central)

Main was green at the start (ff3fd07). Every item through Thursday and the TestFlight section was already done, so this run had two fresh reviewers look for demo risks: one compared all screenshots with the artboards, one read the code and DEMO.md for bugs a live demo could hit. Fixes below.

### Shipped
- Always three suggestions. A reviewer traced a real break: on a tile with six phrases (Dinner), Incorrect then Another left two cards, and repeated Incorrect could shrink the stack too. New `SavedPhraseProvider.next(for:count:after:)` and `startingOver(...)` in SelvoCore: when a tile's phrases run out it starts over skipping the cards on screen and those marked Incorrect, then adds the general phrases, and only as a last resort lets an Incorrect phrase come back. A new unit test plays 26 Another and Incorrect moves on every demo tile and checks three different cards after each.
- After Incorrect, the new card keeps the removed card's style when it can (witty stays witty), so the set keeps plain, witty and short as on the artboard.
- Setup step 3 starts with three places, like step 2 with three people, so "Add a place" shows without scrolling.
- On-device model suggestions that contain an exclamation mark, a long dash or a line break are dropped; saved phrases fill the slot.
- Back on a tile grid no longer calls `removeLast` on an empty path (possible crash on a double tap).
- Speech rate track has a 1pt border-strong edge, so the empty part is visible in Daylight (it was about 1.1:1).
- `scripts/demo.sh`: when `xcodebuild -version` fails it prints what xcodebuild said and suggests accepting the license, selecting Xcode, and `xcodebuild -runFirstLaunch` (before it always said "not selected").
- `docs/DEMO.md`: Listen step matches the app (tap Show replies, after Speak the button becomes Listen again, then Back); Show explains the message is upside down on purpose; Play a sample is in the Voice screen.
- UI test: real screenshot of the help message editor (`ui-demo-11-help-phrase`), because ImageRenderer draws text fields as a placeholder in `11-help-phrase-*`. The Incorrect UI test now checks card order and the kept style.

### Verified, and how
- 83d613d green, all five jobs: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39463083818
- 15fcce1 and 64353e2 went red in the UI test only: my Incorrect assertions assumed fixed heights, but the message strip grows with the message (as on the artboard: min-height 72, grows), so the cards shift a little when the new message is shorter. Read via `build-summary.txt` on `ci-screenshots`. Fixed the test to check order.
- 29c317c green, all five jobs (SelvoCore tests and token check; build with unit, screenshot and UI tests; `scripts/demo.sh` with Xcode 16; `scripts/demo.sh` with Xcode 26; Xcode 26 build): https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39468183711
- f781dd7 (speech rate edge) green, all five jobs: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39470470611. `ui-demo-09-settings-daylight` shows the empty track edge.
- `scripts/demo.sh` passed in CI with both Xcodes on every push this run.
- Screenshots reviewed from `ci-screenshots` for 29c317c: `ui-demo-04-incorrect` ("Coffee. Now. Please." in the middle slot, witty, selected), `ui-demo-11-help-phrase` (fields drawn, border-strong edge, radius 16), `ui-demo-setup-3` (three places and Add a place).

### Readings I took
- From the design review, left as is: the Settings theme caption names the theme chosen at setup (decided in run 6); Listen offers Show replies before anything is heard (saved phrases, decided in run 5); the name field pill shape in setup 1; the Text size check beside the A; the Help attention Done already uses the primary label style; at accessibility XL Suggest shows one card fully and the next under the fade (it scrolls).
- From the code review, left for later: if Emily's Mac has Apple Intelligence, the iOS 26 Simulator may use the on-device model, so the first cards could differ from DEMO.md. The saved phrases still show first and the UI never waits. "I already have a profile" always loads Lucas (intended for the demo).

### Next
- Friday: the final artboard pass on the final build (check off that item then) and the final PROGRESS summary.

### Needs Emily
- On her Mac: Xcode from the Mac App Store (Xcode 26 needs macOS Sequoia 15.6 or later; open it once and add the iOS platform), Command Line Tools, and Homebrew (https://brew.sh). Then run `./scripts/demo.sh` from the repo. See `docs/DEMO.md`.
- For TestFlight next week: her Apple Team ID; confirm and register the bundle ID `com.emilykenney.selvo`; create the App Store Connect app record and an API key; add the secrets `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `APPLE_TEAM_ID`. See `docs/TESTFLIGHT.md`.
- Choose the Daylight wordmark "vo" color (orb teal per the brand book, or deep teal per App-Home-Day).
- Optional: whether setup should speak to the person throughout ("you") or name them throughout.
- The real logo artwork, if she wants it in place of the drawn wordmark.

## 2026-10-20, build run 8 (13:56 to about 14:30 Central)

Main was green at the start (7db5d3b). Every item through Thursday and the TestFlight section was already done, so this run had two fresh reviewers look again: one did a dry rehearsal of `docs/DEMO.md` against the code and real Simulator screenshots, one compared all screenshots with the artboards (no P1).

### Shipped
- `scripts/demo.sh --fresh` starts over with a fresh profile for Lucas, and `scripts/demo.sh --welcome` starts over on Welcome. Both use the existing `-SelvoResetProfile` launch argument. The rehearsal review found that a plain rerun keeps everything changed in rehearsal (Daylight, text size, font, speech rate, voice, moved tiles, help phrase, or a new person from Set up together), and the old recovery path was three `simctl` commands on `booted`. CI now runs plain, `--welcome` and `--fresh` with both Xcode 16 and Xcode 26 and publishes a picture of each.
- New unit tests `SelvoTests/LaunchTests.swift`: a plain launch keeps the saved profile; `--fresh` arguments give Lucas; `--welcome` arguments give no profile.
- `docs/DEMO.md` fixes from the rehearsal: a table for the three forms of the command; run `--fresh` after every rehearsal; on Suggest the first card is already in the strip when the screen opens; Listen's Stop listening button (not the bottom button) becomes Listen again; Settings bullets in the app's order (Text size, Theme, Speech rate, Reading font, Voice pinned at the bottom), the pill says Atkinson, and the larger A grows the whole screen; Photos has a second page and the pictures are drawn symbols; on a Mac with Apple Intelligence, Another may bring on-device model suggestions that differ run to run.
- Setup person and place glyphs fit the 22pt box from the artboard (the two-person symbol was about 31pt wide).

### Verified, and how
- 8202694 green, all five jobs (SelvoCore tests and token check; build with unit, screenshot and UI tests including LaunchTests; `scripts/demo.sh` plain, `--welcome` and `--fresh` with Xcode 16; the same with Xcode 26; Xcode 26 build): https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39479904568
- Screenshots reviewed from `ci-screenshots` for 8202694: `demo/demo-launch-welcome.png` (Welcome after a reset), `demo/demo-launch-fresh.png` (Home for Lucas after a reset), `ui-demo-setup-2` (smaller glyphs in the 48pt wells).

### Readings I took
- From the design review, left as is: Settings text size chips draw the three A at growing sizes (the artboard draws all at 17pt); growing sizes say what each does without relying on the ring. Setup step 5 offers Slow and Fast pills (decided in run 5). After Another the plain and witty labels sit on different sentences than the artboard's sample (the app's labels fit the words). Incorrect replaces the removed card in place (decided in run 6, follows "Incorrect removes one"). Suggest cards sit about 5pt lower than the artboard (minor; left for Friday's pass).
- The on-device model stays on when available, since suggestions are the product. DEMO.md says the words may differ.

### Next
- Friday: the final artboard pass on the final build (check off that item then) and the final PROGRESS summary.

### Needs Emily
- On her Mac: Xcode from the Mac App Store (Xcode 26 needs macOS Sequoia 15.6 or later; open it once and add the iOS platform), Command Line Tools, and Homebrew (https://brew.sh). Then run `./scripts/demo.sh` from the repo, and `./scripts/demo.sh --fresh` after each rehearsal. See `docs/DEMO.md`.
- For TestFlight next week: her Apple Team ID; confirm and register the bundle ID `com.emilykenney.selvo`; create the App Store Connect app record and an API key; add the secrets `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `APPLE_TEAM_ID`. See `docs/TESTFLIGHT.md`.
- Choose the Daylight wordmark "vo" color (orb teal per the brand book, or deep teal per App-Home-Day).
- Optional: whether setup should speak to the person throughout ("you") or name them throughout.
- The real logo artwork, if she wants it in place of the drawn wordmark.

## 2026-10-20, build run 9 (15:56 to about 16:50 Central)

Main was green at the start (22c7e6c). Every item through Thursday and the TestFlight section was already done, and the two open items belong to Friday's final build. So this run had two fresh reviewers look from new angles: one read the code for tap sequences that could go wrong in a live demo (fast or repeated taps, Listen and Speak sharing the audio session, persistence, PhotosPicker), one compared every Daylight and accessibility XL screenshot with the artboards (no P1).

### Shipped
- A double tap on a tile, Show, Help, Settings or Listen no longer opens the screen twice (before, Done on Show or Back on Suggest seemed to do nothing, and two Listen screens each started a listener). `AppModel.open` skips a route that is already on top. New unit tests `SelvoTests/NavigationTests.swift`.
- Listen waits for Selvo to finish speaking. Before, tapping Listen again (or opening Listen from Home) while a reply was still being spoken switched the audio session to record, so the rest of the sentence went silent and the mic could hear the tail of it. Now listening starts when the speech ends.
- `SpeechService.isSpeaking` follows the message playing now, so a quick second Speak is not marked finished by the first message's cancel callback.
- The check on a selected choice pill (Lexend, Slow, Fast) keeps a gap from a long label at accessibility sizes (it touched the "d" of Lexend).

### Verified, and how
- 8cf102a green, all five jobs (SelvoCore tests and token check; build with unit tests including NavigationTests, screenshot and UI tests including the accessibility audits and demo walk; `scripts/demo.sh` plain, `--welcome` and `--fresh` with Xcode 16; the same with Xcode 26; Xcode 26 build): https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39497046316
- `scripts/demo.sh` passed in CI with both Xcodes.
- Screenshots reviewed from `ci-screenshots` for 8cf102a: `ui-axl-09b-settings-scrolled` (gap between Lexend and its check). Copy scan: no en or em dashes in Swift, docs, scripts or workflows; no exclamation marks or the words user, voiceless or patient in UI copy.

### Readings I took
- Left as is from the design review: the Settings font caption sits under the bottom fade until the screen scrolls (Settings has more than the artboard, the For supporters section, so it scrolls by design and the fade says there is more); Undo with nothing to undo shows no arrow (decided in run 3); the Listen and Show captions stop growing at accessibility sizes so the heard text and message keep the space (decided earlier); the Listen heard text at accessibility XL scrolls; setup progress gap 8pt against 6pt on the artboard (minor, left for Friday's pass).
- Left as is from the code review: a saved profile that fails to decode is replaced by Lucas in the Simulator. No field changes are planned before Friday, so there is no path to it now; note for TestFlight.
- `docs/DEMO.md` now says to connect or disconnect Bluetooth headphones before the demo, not during Listen, since changing the Mac's microphone while listening is the one audio risk left.

### Next
- Friday: the final artboard pass on the final build (check off that item then) and the final PROGRESS summary.

### Needs Emily
- On her Mac: Xcode from the Mac App Store (Xcode 26 needs macOS Sequoia 15.6 or later; open it once and add the iOS platform), Command Line Tools, and Homebrew (https://brew.sh). Then run `./scripts/demo.sh` from the repo, and `./scripts/demo.sh --fresh` after each rehearsal. See `docs/DEMO.md`.
- For TestFlight next week: her Apple Team ID; confirm and register the bundle ID `com.emilykenney.selvo`; create the App Store Connect app record and an API key; add the secrets `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `APPLE_TEAM_ID`. See `docs/TESTFLIGHT.md`.
- Choose the Daylight wordmark "vo" color (orb teal per the brand book, or deep teal per App-Home-Day).
- Optional: whether setup should speak to the person throughout ("you") or name them throughout.
- The real logo artwork, if she wants it in place of the drawn wordmark.

## 2026-10-20, build run 10 (17:55 to about 18:30 Central)

Main was green at the start (c061121). Every item through Thursday and the TestFlight section was already done; the two open items belong to Friday's final build. This run closed two small leftovers from earlier reviews.

### Shipped
- Setup progress segments sit 6pt apart, as on App-Setup (they were 8pt).
- A saved profile that cannot be read is moved aside to `profile-unreadable-<time>.json` beside it, so a later save never writes over it (run 9 noted this for TestFlight). New SelvoCore tests: an unreadable file is kept and survives the next save; a readable one loads in place.

### Verified, and how
- 0bf829f green, all five jobs, including `scripts/demo.sh` plain, `--welcome` and `--fresh` with Xcode 16 and Xcode 26: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39511813960
- Screenshots reviewed from `ci-screenshots` for 0bf829f: `02-setup-night-default` beside a render of App-Setup (gaps match).

### Readings I took
- The "Suggest cards about 5pt lower" note from run 8: measured against a render of App-Suggest, the gap from the Show row to the first card matches (about 34pt against 35pt). The difference comes from the real message wrapping to two lines in the strip, so nothing to change.

### Next
- Friday: the final artboard pass on the final build (check off that item then) and the final PROGRESS summary.

### Needs Emily
- On her Mac: Xcode from the Mac App Store (Xcode 26 needs macOS Sequoia 15.6 or later; open it once and add the iOS platform), Command Line Tools, and Homebrew (https://brew.sh). Then run `./scripts/demo.sh` from the repo, and `./scripts/demo.sh --fresh` after each rehearsal. See `docs/DEMO.md`.
- For TestFlight next week: her Apple Team ID; confirm and register the bundle ID `com.emilykenney.selvo`; create the App Store Connect app record and an API key; add the secrets `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `APPLE_TEAM_ID`. See `docs/TESTFLIGHT.md`.
- Choose the Daylight wordmark "vo" color (orb teal per the brand book, or deep teal per App-Home-Day).
- Optional: whether setup should speak to the person throughout ("you") or name them throughout.
- The real logo artwork, if she wants it in place of the drawn wordmark.

## 2026-10-21, build run 1 (07:57 to about 10:20 Central)

Main was green at the start (12d5b34). Every item through Thursday and the TestFlight section was already done, so two fresh reviewers looked from angles no earlier run used: one read `scripts/demo.sh` and DEMO.md for failures a personal Mac hits that CI never does, one checked every behavior in the iPhone section of the handoff against the code. The biggest finding: **the Mac App Store now offers Xcode 27** (27.1, needs macOS Tahoe 26.6; Apple's system requirements page), not 26, so this run proved the demo and every test on Xcode 27.

Note for the next run: this run overlapped with the 09:55 run (session 01Xg6), which pushed 8b623ef and ed95e59 between my commits. Both runs worked on the Listen probe; nothing conflicted.

### Shipped
- `scripts/demo.sh` works without sudo when the Mac points at the Command Line Tools (it uses Xcode for the script only), stops with a plain fix when Xcode's first launch setup is missing, opens the Simulator that belongs to the Xcode in use, and says the first boot can take about 5 minutes. `find_simulator.py` names Components (Platforms in Xcode 16) and turns a Simulator tool error into a plain message.
- `scripts/demo.sh --ios 18` picks the iOS version of the Simulator; it combines with `--fresh` and `--welcome`. (Checked here with a mocked simctl; CI runs the plain forms.)
- CI: the demo jobs now run with the Mac's own `/bin/bash` (bash 3.2). The Xcode 26 demo job first deletes the runner's iPhone 16 Simulators, so the script creates its own, as on a Mac with a fresh Xcode 26 or 27 (proven: "Deleting iPhone 16 Simulator" then a new device, then green). New workflow `demo-xcode27.yml` on the `xcode-27` runner: `scripts/demo.sh` plain, `--welcome` and `--fresh` with Xcode 27.2, and every unit, UI, demo walk and accessibility audit test on the iOS 27 Simulator. `ci_select_xcode.sh` prefers a release Xcode over a beta.
- Speak: a quick double tap says the message once with one haptic (before, the second tap restarted the sentence). On Suggest, Spoken now stays while the voice plays and about a second after it ends, as the handoff says (before, a long message lost its Spoken check while still playing). New `SelvoTests/SpeakTests.swift`.
- No Sendable warning from the speech synthesizer with Xcode 27 (with Xcode 27 the warning printed as an "error:" line in the demo script's output, which would have looked alarming on Emily's Mac).
- Listen writes why it cannot run to the Mac's log (subsystem `com.emilykenney.selvo`, category `listen`; never what it hears). CI saves those lines as `selvo-log.txt` beside the screenshots.
- `docs/DEMO.md`: Xcode 27, 26 or 16 with the macOS each needs, no separate Command Line Tools step, what to run if Xcode is not selected or needs its first launch setup, about 40 GB free, clone into the home folder, practice Listen the day before so permission prompts come then, `--fresh` before the demo, Spoken while the voice plays.

### Verified, and how
- CI green on every push, all jobs. Latest fully finished: 2ef38c9, CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39618970688 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39618970543. Later pushes (ac4bf22, the other run's 8b623ef and ed95e59, 73d2ac7) were still queued when this run ended.
- `scripts/demo.sh` passed in CI with Xcode 16, 26 (fresh-Mac Simulator path) and 27 (27.2, iOS 27 Simulator).
- Screenshots: `demo-xcode27/demo-launch*.png` beside `demo-xcode26` (same pixels apart from the status bar). All 81 shots from `screenshots-xcode27` compared by pixel difference with `screenshots` (iOS 18): only the keyboard in setup step 1, the status bar, and Listen differ.

### Found: Listen in the iOS 27 Simulator
- On the iOS 27 Simulator Listen shows "Listening is not available on this phone right now." The log says: on-device recognition is reported as supported, but each session fails at once with kLSRErrorDomain 300, three times, so Selvo stops. A probe test shows the newer on-device `SpeechTranscriber` is not available in the Simulator either. On the iOS 18 Simulator Listen starts normally (log: on device true, 48 kHz, then "no speech" because CI has no voice).
- So on Emily's Mac with Xcode 27, Listen will most likely not hear anything unless the Simulator is iOS 18 (or iOS 26, if the probe shows it works). The rest of the demo, including Show replies on the Listen screen, still works.
- `listen-probe.yml` runs the Listen test on every installed runtime with Xcode 26 and 27 and publishes `listen-xcode26/` and `listen-xcode27/` to `ci-screenshots`. Read those first.
- Reading I took: I did not make the Simulator fall back to Apple's server recognition. That would send what the other person says to Apple, and the rules say never to add network calls that send what a person says. It is Emily's call (below).

### Readings I took from the reviews (left as is)
- Clear on Suggest still empties the message and goes Home, as DEMO.md walks it; it is not a destructive action on saved data. Removing a photo already takes two taps (menu, then confirm).
- The model's first stack may still replace the saved phrases if it arrives within 1.5 s and nothing was tapped: the handoff says to fill the stack when results arrive.
- The Listen caption "Replies are on their way. Saved phrases still work." is the artboard's copy.
- No contrast setting: the handoff lists one, the Settings artboard has none (artboard wins). Incorrect feedback is kept for the screen only, not saved to the profile; worth doing for TestFlight, not before the demo, since it would change the cards between rehearsal and demo.

### Next
- Read the Listen probe reports. If iOS 18 (or 26) works, put `./scripts/demo.sh --ios 18` in DEMO.md with how to add that Simulator in Xcode (Settings, Components, plus button), and consider making demo.sh pick it automatically when installed. Add a CI form that runs `--ios 18`.
- Friday: the final artboard pass on the final build and the final PROGRESS summary.

### Needs Emily
- **Which Xcode is on your Mac?** The App Store now gives Xcode 27 (needs macOS Tahoe 26.6). All three versions are proven, but with Xcode 27 the Simulator cannot run Listen on the phone itself. Decide one: (a) add the iOS 18 Simulator in Xcode and run `./scripts/demo.sh --ios 18` (keeps everything on the Mac; the next run will document it), or (b) allow the Simulator only to use Apple's server speech recognition for the demo (what is said near the Mac goes to Apple).
- On her Mac: Xcode, then Homebrew (https://brew.sh). Then `./scripts/demo.sh` from the repo, and `./scripts/demo.sh --fresh` after each rehearsal. See `docs/DEMO.md`.
- For TestFlight next week: her Apple Team ID; confirm and register the bundle ID `com.emilykenney.selvo`; create the App Store Connect app record and an API key; add the secrets `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `APPLE_TEAM_ID`. See `docs/TESTFLIGHT.md`.
- Choose the Daylight wordmark "vo" color (orb teal per the brand book, or deep teal per App-Home-Day).
- Optional: whether setup should speak to the person throughout ("you") or name them throughout.
- The real logo artwork, if she wants it in place of the drawn wordmark.

## 2026-10-21, build run 2 (09:56 to about 11:25 Central)

Main was green at the start (2ef38c9). This run overlapped with run 1 (session 01AFa6), which was still probing Listen in the iOS 27 Simulator. Once I saw its `listen-probe.yml`, I took back my duplicate CI step (ed95e59) so both did not publish to the same folder, then picked up its open Listen item after it wrote its progress.

### Shipped
- **Listen with Xcode 27.** The Listen probe (`listen-xcode26/` and `listen-xcode27/` on `ci-screenshots`) showed: iOS 27.0 fails at once (kLSRErrorDomain 300, three times); with Xcode 26, iOS 26.0.1 runs on device (session ends with "no speech" after about 5 seconds, as expected in CI); iOS 18.5 reports no on-device recognizer and would use Apple's server recognition; 18.6, 26.1 and 26.2 logged lines the log tool could not decode, two per runtime about 6 seconds apart, so they probably ran too. So `scripts/demo.sh`, with Xcode 27 or later and no `--ios`, now uses the iOS 26 Simulator when it is installed and says so, or prints a tip to add it. `--ios 27` still picks iOS 27 by hand. Checked here with a mocked `xcrun`: Xcode 27 with iOS 26 installed picks 26; without it prints the tip; Xcode 26 changes nothing.
- `docs/DEMO.md`: new step 5 (Xcode 27 only: add the iOS 26 Simulator in Settings, Components, or `xcodebuild -downloadPlatform iOS -buildVersion 26.2`), a line under the command table, and a Listen troubleshooting line.
- New CI job `demo-ios26` in `demo-xcode27.yml`: downloads the iOS 26 Simulator onto the Xcode 27 runner, runs `/bin/bash scripts/demo.sh` and checks it chose iOS 26, then runs the Listen UI test there and fails unless Selvo logged "on device: true" and never "Listening is not available". Publishes to `ci-screenshots` under `demo-xcode27-ios26/`.
- SpeechProbeTests also reports whether the iOS 26 DictationTranscriber has an English locale and whether the older recognizer claims on-device support.
- The `02-photos` UI screenshot waits for the Photos grid (on iOS 18 it caught Home mid transition; found by the reviewer).
- CI concurrency: one run per branch per workflow; a newer push replaces a waiting run (a running one always finishes). Two overlapping agent runs had queued about a dozen runs and the macOS runners took hours to reach the latest.

### Verified, and how
- Started from 2ef38c9, green in CI and Xcode 27 (runs 39618970688 and 39618970543).
- A reviewer agent that had not seen the code compared all 84 iOS 27 screenshots with the iOS 18 set and the artboards, with a pixel diff: no app UI restyled or broken by iOS 27. Differences are system UI only (status bar, keyboard in setup step 1, the microphone prompt over `ui-demo-07-listen`, which DEMO.md already covers by practicing the day before). Rule check passed (Speak, Back, Clear, Help placement; one glow; copy).
- **Not yet verified in CI:** 78410ed, 97aaa2c, 90b643f, f12a657 and this commit were still queued behind the overlapping runs when I stopped (the runner queue, not a failure). The newest push supersedes the waiting ones.

### Next
- First: check the newest CI and Xcode 27 runs on main. If `demo-ios26` is green, read `demo-xcode27-ios26/listen-ios26.txt`, then check off the Listen item in PLAN.md. If `xcodebuild -downloadPlatform` failed on the runner, read why in the job log summary and fix the version list.
- Friday: final artboard pass on the final build and the final PROGRESS summary.

### Needs Emily
- **Which Xcode is on your Mac?** If it is Xcode 27 (the App Store default now), add the iOS 26 Simulator once (DEMO.md step 5) so Listen can hear; `./scripts/demo.sh` then uses it by itself. This keeps listening on the Mac, so the server recognition question from run 1 should not be needed.
- On her Mac: Xcode, then Homebrew (https://brew.sh). Then `./scripts/demo.sh` from the repo, and `./scripts/demo.sh --fresh` after each rehearsal. See `docs/DEMO.md`.
- For TestFlight next week: her Apple Team ID; confirm and register the bundle ID `com.emilykenney.selvo`; create the App Store Connect app record and an API key; add the secrets `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `APPLE_TEAM_ID`. See `docs/TESTFLIGHT.md`.
- Choose the Daylight wordmark "vo" color (orb teal per the brand book, or deep teal per App-Home-Day).
- Optional: whether setup should speak to the person throughout ("you") or name them throughout.
- The real logo artwork, if she wants it in place of the drawn wordmark.

## 2026-10-21, build run 4 (15:55 to about 16:55 Central)

Main CI was green at the start for 9abde7c (run 39672687598). Run 3 (session 01NZqs) was still active and pushing the Listen work (32983ee, e99ebc0 during this run), and the Listen item is the only open item before Friday. So I took the reading that two runs must not edit the same Listen code and CI files at once: I made no code changes, and did a pre-Friday artboard review instead.

### Verified, and how
- CI for 9abde7c green, all jobs: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39672687598 (includes `scripts/demo.sh` with Xcode 16 and 26).
- The Xcode 27 "Build and test" failure on dd4c2a1 (run 39668632384) was `AccessibilityAuditUITests.testHelp` timing out while Xcode launched the app on the runner ("Timed out while launching application via Xcode"); every unit test passed. Not a code failure; the newer runs on main decide it.
- A reviewer agent that had not seen the code compared all 84 screenshots for 9abde7c (`ci-screenshots/screenshots/`) with renders of every artboard. No P1.

### Findings for Friday's artboard pass (not changed)
- P2: Home at accessibility XL: the greeting takes 3 lines and the category tiles shrink to about 94pt (token `touch-tile` is 96). I looked at `ui-axl-01-home.png`: icons and labels are clear and nothing clips, so I left it. Option for Friday: cap the greeting's growth on Home.
- P2: the rendered `11-help-phrase-*` shots draw the text fields as yellow bars (the ImageRenderer cannot draw text fields). The Simulator shot `ui-demo-11-help-phrase.png` is correct. Use that one when reviewing.
- P2 noted, left as is: Settings in Daylight still says "Lucas chose Nightlight at setup." under the theme pair. That is true (it names the setup choice, decided Oct 20).
- P3: Suggest cards about 4 to 8pt shorter than App-Suggest; Help pill about 6pt narrower; Home greeting wraps one word earlier; Daylight Speak shadow lighter; speech rate thumb about 22pt against 28 on the artboard (check its hit area); Photos uses SF Symbols, not the artboard's line icons (brand book allows SF Symbols); voice name depends on the Mac's voices.

### Next
- Run 3's Listen item: check off once the `demo-ios26` job in `demo-xcode27.yml` is green.
- Friday: the final artboard pass on the final build (the P2 and P3 list above is the starting point) and the final PROGRESS summary.

### Needs Emily
- Unchanged from run 2: which Xcode is on her Mac (with Xcode 27, add the iOS 26.2 Simulator, DEMO.md step 5); Xcode and Homebrew on her Mac; for TestFlight her Team ID, the bundle ID, the App Store Connect app record, API key and the four secrets (`docs/TESTFLIGHT.md`); the Daylight wordmark "vo" color; the real logo artwork if wanted.

## 2026-10-21, build run 3 (13:56 to about 17:35 Central)

Main CI was green at the start (7f6d1b1), but the Xcode 27 workflow was red: the new `demo-ios26` job showed Listen failing on the iOS 26.4 Simulator too (kLSRErrorDomain 300). Fixing that was this run's work. Run 4 (session 019zQg) overlapped from 15:55 and stayed out of the Listen code; its notes are above.

### Found: the iOS Simulator version decides whether Listen can hear
- New probes (`listen-probe.yml`, now also on `macos-26` runners) and a new file probe (`SelvoTests/SpeechFileProbeTests.swift`: a fixed test sentence made with the Mac's `say`, given to the older on-device recognizer and to the iOS 26 DictationTranscriber). Reports are on `ci-screenshots` under `listen-*`.
- iOS 26.0.1 and 26.2: Listen starts on device and runs until "no speech" (kAFAssistantErrorDomain 1110, expected with no voice in CI); both recognizers turn the test sentence into text.
- iOS 26.4, 26.5 and 27.0: the older recognizer fails at once ("Failed to initialize recognizer", 300), on macOS 26.6 hosts and on macOS 27 alike, with Xcode 26.6 and 27.2. DictationTranscriber has no audio format it accepts there.
- So the earlier reading (the Mac or Xcode 27 was the cause) was wrong; it is the runtime.

### Shipped
- `scripts/find_simulator.py` picks a Simulator where Listen can hear first (iOS 18, or 26.0 to 26.2), with any Xcode, and prints "Using the iOS 26.2 Simulator, where Listen works" or a tip to add it. `scripts/demo.sh --ios` takes a version like `26.2`. Checked here with a mocked `xcrun` in 8 cases (Xcode 27 alone, with 26.2, with 26.4 and 26.2, Xcode 26.6 with 26.5, Xcode 16 with 18.x, explicit versions).
- `docs/DEMO.md` step 5: with Xcode 27, or Xcode 26.4 or later, run `xcodebuild -downloadPlatform iOS -buildVersion 26.2` once. Troubleshooting line updated.
- `demo-xcode27.yml` `demo-ios26` job downloads exactly iOS 26.2, checks demo.sh chose it, and fails unless Listen starts on device. It runs the Listen test once more only when the test runner crashes before any test runs (it did, twice, on the first try after demo.sh).
- `CoreFlowUITests` waits up to 40 seconds for Another to come back after Spoken (it missed once in CI on 700d57c while the voice was slow).
- Tried and taken out in this run: a DictationTranscriber fallback in `SpeechListener` (it ran, but cannot hear in the same Simulators). `SpeechListener.swift` is back exactly as it was; nothing moved to `legacy/` because the code was written and removed in this run.

### Verified, and how
- f534811 (contains all of the above) green on every job. CI: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39680125656 (including `scripts/demo.sh` with Xcode 16 and 26). Xcode 27: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39680125575 (`scripts/demo.sh` with Xcode 27; demo.sh with the iOS 26.2 Simulator added, which chose 26.2 itself, and Listen on device: "Starting recognition, on device: true", then "no speech" after about 7 seconds; every unit and UI test on iOS 27).
- Screenshot reviewed: `demo-xcode27-ios26/demo-launch.png` (Home for Lucas on iOS 26.2 under Xcode 27, same as the other demo shots). Run 4 did the full artboard review this afternoon, so I did not repeat it.

### Next
- Friday: the final artboard pass on the final build (start from run 4's P2 and P3 list) and the final PROGRESS summary.

### Needs Emily
- **If your Mac has Xcode 27, or Xcode 26.4 or later**, run once in Terminal: `xcodebuild -downloadPlatform iOS -buildVersion 26.2` (about 8 GB), so Listen can hear in the demo. `./scripts/demo.sh` then uses it by itself and says "Using the iOS 26.2 Simulator". No change is needed for Xcode 16 or Xcode 26.3 and earlier.
- On her Mac: Xcode, then Homebrew (https://brew.sh). Then `./scripts/demo.sh` from the repo, and `./scripts/demo.sh --fresh` after each rehearsal. See `docs/DEMO.md`.
- For TestFlight next week: her Apple Team ID; confirm and register the bundle ID `com.emilykenney.selvo`; create the App Store Connect app record and an API key; add the secrets `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `APPLE_TEAM_ID`. See `docs/TESTFLIGHT.md`.
- Choose the Daylight wordmark "vo" color (orb teal per the brand book, or deep teal per App-Home-Day).
- The real logo artwork, if she wants it in place of the drawn wordmark.

## 2026-10-21, build run 5 (17:56 to about 19:10 Central)

Main was green at the start (8dabfc6, CI run 39686290718). Every item through Thursday is checked, so I pulled Friday's artboard pass and started on run 4's P2 and P3 list.

### Shipped (21679a3)
- Suggest cards now match App-Suggest in height: a one-line card is 81pt (artboard 82, was about 74). The cause was that `lineSpacing` adds leading only between lines, so a single 17/26 line and the 14/20 caption lost their outer leading. New `TypeStyle.halfLeading` in `Typography.swift`; only `SuggestionCard` uses it, so no other screen moved.
- Home at accessibility XL: the greeting now stops growing at the same size as the tiles. The greeting takes 2 lines instead of 3 and the four tiles are about 108pt tall (were about 95; token `touch-tile` is 96).

### Checked, left as is
- Speech rate thumb: drawn at 28pt as on the artboard (its 3pt edge is the page color, so it looks about 22). The whole 44pt row takes taps and drags, so the hit area is fine.
- Daylight Speak shadow lighter than App-Home-Day: App-Home-Day uses the Nightlight shadow, and `tokens.json` gives Daylight `0 8px 24px rgba(15, 21, 48, 0.12)`. The brand book wins.
- Help pill about 6pt narrower: same 12pt padding as the artboard; the difference is the font's measured width. Not worth a change.

### Verified, and how
- CI for 21679a3 green on every job, including `scripts/demo.sh` with Xcode 16 and 26: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39690239045. Xcode 27: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39690239107 (green on every job). The iOS 26.2 job failed on the first try before any test ran ("The test runner failed to initialize for UI testing. Timed out waiting for AX loaded notification"; demo.sh in that job ended with exit 70 on the same slow Simulator) and passed on its one re-run, so I read it as the runner, not this change, which touches only layout. If it fails that way again on Friday, give that job a longer Simulator warm up before demo.sh.
- Screenshots reviewed on `ci-screenshots` for 21679a3: `ui-axl-01-home.png`, `ui-03-suggest.png`, `ui-axl-03-suggest.png`. Measured the tile and card heights from the pixels. Nothing clips; Speak, Clear and Back unchanged.

### Next
- Friday: the final artboard pass on the final build (remaining from run 4: the rendered help phrase shots draw text fields as bars, use the Simulator shot), then the final PROGRESS summary for Emily.

### Needs Emily
- Unchanged from run 3: with Xcode 27, or Xcode 26.4 or later, run `xcodebuild -downloadPlatform iOS -buildVersion 26.2` once so Listen can hear; Xcode and Homebrew on her Mac; for TestFlight her Team ID, the bundle ID, the App Store Connect app record, API key and the four secrets (`docs/TESTFLIGHT.md`); the Daylight wordmark "vo" color; the real logo artwork if wanted.

## 2026-10-22, build run 1 (07:58 to about 10:45 Central)

Main's CI was green at the start (ab55a9a), but the Xcode 27 workflow was red: the iOS 26.2 Listen job's test runner failed before any test ran ("Timed out while loading Accessibility"). That was the second time this week, so I treated it as a real problem. While I fixed it, slow macOS runners turned up three more failures that were not caused by code changes. Every item through Thursday was already checked off, so this run made CI and `scripts/demo.sh` sturdier and did a review pass on the Friday artboards.

### Shipped
- 823ca7d `ci:` The iOS 26.2 Listen job now closes Selvo before the test. If the test runner fails before any test runs, the job reboots the Simulator and tries once more. It retries on both "while preparing to run tests" and "failed to initialize for UI testing".
- cac5a99 `ci:` The Xcode 27 "Build and test" job reruns the UI tests once, after a fresh boot, only when the UI test runner died before any UI test ran and no test failed. On 823ca7d it crashed while preparing, after all 29 unit tests had passed.
- df53dc2 `test:` The accessibility audit runs once more if it ends with "Audit failed to complete in time" (code -56). On cac5a99 that happened on three screens in the macos-15 CI, and the commit had not touched the app. A second timeout still fails the test. Real audit findings still fail the first time.
- b178736 `fix:` **demo.sh** now builds for `generic/platform=iOS Simulator`, using only the Mac's own chip (arm64 or x86_64, read from `sysctl` so it works under Rosetta too), and installs with `simctl`. It no longer asks xcodebuild for the Simulator by id. On 823ca7d, demo.sh failed (exit 70) right after the iOS 26.2 runtime was downloaded, with "Unable to find a device matching the provided destination". Emily would hit the same thing right after DEMO.md step 5.
- 45926fa `fix:` **demo.sh** tries the launch up to 5 times, 3 seconds apart, while the Simulator still says Selvo "is installing". It failed once on the `--welcome` run in the Xcode 26 job. That is the path Emily uses between rehearsals.

### Verified, and how
- Every job is green on 45926fa (the head before this note):
  - CI: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39795999312. This covers `scripts/demo.sh` with Xcode 16 and with Xcode 26 in all three forms (plain, `--welcome`, `--fresh`), the Xcode 26 TestFlight SDK build, and the full test suite with screenshots.
  - Xcode 27: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39795999267. This covers demo.sh with Xcode 27; demo.sh choosing the freshly added iOS 26.2 Simulator on its own, with Listen running on device until "no speech"; and every test on iOS 27.
- b178736 was also green on all three Xcode 27 jobs (run 39792042532), so the generic build and install work with a just-added runtime.
- Screenshots reviewed: `demo/demo-launch-welcome.png` and `demo-xcode26/demo-launch.png` for 45926fa (Welcome and Lucas's Home, the same as before the build change), plus the full set on `ci-screenshots/screenshots/` for ab55a9a.
- A reviewer agent that had not seen the code compared all of ab55a9a's shots with renders of the artboards. Rules pass: Speak, Back, Clear and Help are placed correctly, only the orb glows, copy matches, there are no dashes, exclamation marks or banned words, and tiles are 96pt or larger. It reported two P1s, both on ImageRenderer renders: Listen and Welcome at accessibility XL looked cut off. I checked the code. Both screens sit in `ScrollsWhenNeeded`, which scrolls in the app, and the fade at the bottom is the intended "more below" cue. Renders cannot scroll. So neither is a P1.
- Its other findings were already decided in earlier runs, so I left them as is:
  - The Settings footnote sits under the fade, because Settings scrolls to For supporters.
  - The disabled Undo has no arrow (run 3).
  - The selected tile has a check badge (non-color cue).
  - Suggest at accessibility XL scrolls.
  - The setup UI test types "Maya" on purpose, to prove a new name reaches Home.
- Left as is, new: on Welcome at default size, the body wraps with "phone." alone on its third line. The text uses the artboard's 300pt max width; Lexend's measured width causes the wrap. This is cosmetic. Possible Friday fix: allow about 330pt.

### Next
- Friday: the final artboard pass on the final build, then the final PROGRESS summary for Emily. Optional: the Welcome wrap.
- If the iOS 26.2 Listen test fails again with "Home shows Speak" after Stop listening (it did once on 823ca7d, when the runner took 341 seconds for one test), give that final `assertHome` a longer wait.

### Needs Emily
- No change from Oct 21:
  - With Xcode 27, or Xcode 26.4 or later, run `xcodebuild -downloadPlatform iOS -buildVersion 26.2` once so Listen can hear.
  - Install Xcode and Homebrew on your Mac.
  - For TestFlight: your Team ID, the bundle ID, the App Store Connect app record, an API key and the four secrets (`docs/TESTFLIGHT.md`).
  - Pick the Daylight wordmark "vo" color.
  - Send the real logo artwork, if you want it.

## 2026-10-22, build run 2 (09:57 to about 11:50 Central)

Main's CI was green at the start (45926fa). Run 1 was still active until about 10:45, so I stayed out of `scripts/` and the workflows until it wrote its progress. Every item through Thursday is checked, so I pulled Friday's artboard pass.

### Shipped
- a5698bd `fix:` The Suggest message strip now keeps two lines of height. Before this, tapping "Coffee first. Then I'll be nice." made the strip grow from one line to two and pushed all three cards down about 37pt, so a quick second tap could land on the wrong card. Other screens keep the one-line strip (`reservedLines` defaults to 1). New unit test `testMessageStripKeepsReservedLines`.
- a42908d `fix:` **Red CI fixed.** The Xcode 27 runner now ships the iOS 27.1 Simulator, and creating an iPhone 16 there failed with "Incompatible device", so the Xcode 27 test job had no device and xcodebuild stopped (exit 64, run 39801698918). `scripts/find_simulator.py` now (1) prefers runtimes whose supported devices include an iPhone 16, (2) on a runtime that cannot run one, uses its plainest iPhone (for example "iPhone 17") and says so, and (3) tries the next runtime when the Simulator refuses to make a device. demo.sh uses the same script, so Emily's Mac gets the same fallback if a future Xcode drops the iPhone 16. I checked it here with a mocked `xcrun` in 5 cases: only 27.1 without iPhone 16; 27.1 without and 27.0 with; 27.1 refusing create; 26.2 installed beside 27.1; `--ios 27.1` asked by hand.

### Verified, and how
- CI for a5698bd green on every job: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39801698459 (includes `scripts/demo.sh` with Xcode 16 and 26).
- CI for a42908d green on every job: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39806990153.
- Xcode 27 for a42908d green on every job (demo.sh with Xcode 27; demo.sh with the iOS 26.2 Simulator added; all 30 unit and 15 UI tests on iOS 27): https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39806990002. That runner had an image with iOS 27.0, where an iPhone 16 works, so the new fallback was not needed there; it is proven only by the mocked cases above. If a runner with iOS 27.1 comes back, its log will say which device it used.
- The Xcode 27 run for a5698bd also had the iOS 26.2 Listen job fail once with "Failed to get matching snapshots: Error getting main window kAXErrorServerNotFound" after 279 seconds on one test (run 39801698918). That is the runner's accessibility server, not the strip change; the same job passed on a42908d. If it happens again, add that message to the job's retry patterns.
- Screenshots reviewed for a5698bd (`ci-screenshots/screenshots/`): `ui-demo-04-incorrect.png` and `ui-demo-05-undo.png` now have the first card at the same place (one-line and two-line messages); `ui-03-suggest.png` unchanged in layout.
- A reviewer agent that had not seen the code compared all 84 shots for 45926fa with renders of every artboard. Rules pass on every screen. Its findings and what I did:
  - Cards moving when the message wraps: fixed (above).
  - Settings footnote half under the fade at default size; Undo with nothing to undo has no arrow; Welcome and Listen cut at accessibility XL in the renders; Suggest at accessibility XL shows one card and scrolls; Lexend check close to the word at accessibility XL; selected tile check badge; Help headline weight: all decided in earlier runs (see run 1 today and Oct 20). Left as is.
  - P3, left for Friday if time: Photos page dots sit about 18pt higher than the artboard (the dots row is a 44pt tap target); Welcome body ends on "phone." alone (Lexend width, artboard max 300pt); Welcome orb halo looks a little smaller than `glow-orb`; Home gear sits about 18pt from Help.

### Readings I took
- The "tile positions never move" rule is about tiles, but the same reason (people aiming at a moving target) applies to the three cards, so I treated the card shift as a bug even though the artboard does not show it.

### Next
- Friday: the final artboard pass on the final build (the P3 list above), then the final PROGRESS summary for Emily.
- If an Xcode 27 job logs "cannot run an iPhone 16; using an iPhone 17", check its screenshots once on `ci-screenshots/screenshots-xcode27/`.

### Needs Emily
- No change: with Xcode 27, or Xcode 26.4 or later, run `xcodebuild -downloadPlatform iOS -buildVersion 26.2` once so Listen can hear; install Xcode and Homebrew on your Mac; for TestFlight your Team ID, the bundle ID, the App Store Connect app record, an API key and the four secrets (`docs/TESTFLIGHT.md`); the Daylight wordmark "vo" color; the real logo artwork if you want it.

## 2026-10-22, build run 3 (11:56 to about 13:15 Central)

Main was green at the start (d3b424d; CI green, Xcode 27 still running and then green). Every item through Thursday is checked, so I worked run 2's P3 list from Friday's artboard pass.

### Shipped
- 695814d `fix:` Friday artboard polish:
  - Welcome: the body text may be 330pt wide (artboard 300pt). Lexend sets wider than the artboard, so it broke into three lines with "phone." alone; now two lines, "...with the person / who will use it holding the phone."
  - The orb halo is drawn like the CSS `glow-orb` token: a disc grown by the spread, then blurred. A SwiftUI shadow has no spread, so the halo was smaller than the artboard. Still the only glow on the screen, still on Welcome and Listen only.
  - Photos: the page dots take only their 8pt in the layout, so they sit 16pt above Speak as on App-Photos (were about 38pt). The 44pt tap area is unchanged; it reaches into the gaps.
  - Home: the Settings gear's 44pt frame now sits right beside Help, as on App-Home (was a 12pt gap).
- c583eee `ci:` the iOS 26.2 Listen job also retries once, after a fresh boot, when the Simulator's accessibility server goes away mid test (`kAXErrorServerNotFound`, seen once in run 2).

### Verified, and how
- CI green on every job for 695814d (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39818638050) and c583eee (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39821535628), including `scripts/demo.sh` with Xcode 16 and 26 in all three forms.
- Xcode 27 green on every job for c583eee: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39821535778 (demo.sh with Xcode 27, demo.sh plus Listen on iOS 26.2, all tests on iOS 27). The run for 695814d was replaced while waiting, as designed; c583eee contains it. d3b424d's Xcode 27 run (39817433964) was also green.
- Screenshots reviewed on `ci-screenshots/screenshots/` for 695814d: `ui-demo-01-welcome.png` (two lines, bigger halo), `01-welcome-day-default.png` (Daylight halo soft, no wash over text), `ui-02-photos.png` and `ui-axl-02-photos.png` (dots just above Speak, nothing overlaps), `ui-01-home.png` (gear beside Help), `ui-demo-07-listen.png` and `07-listen-night-axl.png`.
- A reviewer agent that had not seen the code compared Welcome, Home, Photos and Listen in both themes and both sizes with the artboards. No P1; all rules pass; the halo now reads close to the artboard. Its P2s are the accessibility XL renders of Welcome and Listen cutting off under the scroll fade, already decided in run 1 (renders cannot scroll; the app scrolls). Left as is: at accessibility XL the Listen halo faintly tints behind the header title (decorative, the title keeps its contrast); the Home greeting wraps "to start?" to a second line because Lexend at 14pt is wider than the artboard's 342pt row allows.

### Readings I took
- The artboard renders here fall back to a system sans (no web fonts offline), so line breaks are judged by intent (no word left alone), not by matching the render.

### Next
- Friday: one last full artboard pass on the final build, then the final PROGRESS summary for Emily.

### Needs Emily
- No change: with Xcode 27, or Xcode 26.4 or later, run `xcodebuild -downloadPlatform iOS -buildVersion 26.2` once so Listen can hear; install Xcode and Homebrew on your Mac; for TestFlight your Team ID, the bundle ID, the App Store Connect app record, an API key and the four secrets (`docs/TESTFLIGHT.md`); the Daylight wordmark "vo" color; the real logo artwork if you want it.

## 2026-10-22, build run 4 (13:56 to about 15:05 Central)

Main was green at the start (ba4e5e1, CI and Xcode 27). Every item through Thursday is checked, so I pulled Friday's artboard pass again, this time across every screen, not only the four that run 3 covered.

### Shipped
- ae4cc5a `fix:` two artboard differences:
  - Photos (and every tile that shows an SF Symbol): the symbol is 26pt, was 32pt. The artboard's line icons sit in a 32pt box, so the visible picture is about 22 to 24pt; ours were about 40 to 50pt and heavy. Home's line drawings are unchanged.
  - Settings: the speech rate track takes the thumb's 28pt in the layout, as on App-Settings. Its 44pt touch area and accessibility frame are kept and reach into the gaps. At default text size the footnote "Atkinson Hyperlegible was tested with low-vision readers." now shows both lines above the fade (before, it was cut after "low-").

### Verified, and how
- CI green on every job for ae4cc5a: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39836690559 (`scripts/demo.sh` with Xcode 16 and 26, the TestFlight SDK build, all tests with screenshots).
- Xcode 27 for ae4cc5a: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39836690578 green on every job (demo.sh with Xcode 27, demo.sh plus Listen on iOS 26.2, all tests on iOS 27).
- Screenshots reviewed on `ci-screenshots/screenshots/` for ae4cc5a: `ui-09-settings.png` (footnote whole), `ui-axl-09-settings.png` and `ui-axl-09b-settings-scrolled.png` (slider row clear of its neighbours at accessibility XL), `ui-02-photos.png` (smaller symbols, closer to App-Photos).
- A reviewer agent that had not seen the code compared all shots for ba4e5e1 with renders of every artboard. **No P1.** All placement, glow, copy and touch target rules pass. Its findings and what I did:
  - Settings footnote cut at default size: fixed (above).
  - Photo symbols too big: fixed (above).
  - Photo pictures differ from the artboard (Dinner cloche, Game monitor, Park map pin): left as is. The seeded profile uses SF Symbols by design, and a fork and knife or a tree reads more plainly than a cloche or a pin.
  - Incorrect replaces the selected card in place where the artboard moves the selection: left as is. HANDOFF says "Incorrect removes one", and the Oct 20 fix fills that card's slot so the other two never move.
  - Another shows the new set in style order (plain, witty, short), not the artboard's order: left as is, so each card's caption stays in the same place (covered by `testCoffeeAnotherGivesTheArtboardAlternates`).
  - Text size chips draw the three A's at three sizes (artboard: all 17pt): left as is. Three identical A's would not show the choice.
  - Slider empty track has a border-strong edge: left as is, decided earlier for Daylight contrast.
  - Home greeting wraps "to start?": the text already has the full width; Lexend is wider than the artboard's font. Left as is.
  - The Daylight disabled Speak shadow is faint, and setup people rows are 76pt against 80pt: P3, left for Friday if time.
  - The theme caption names the setup theme even after a change: decided Oct 20 (it says what was chosen at setup).

### Readings I took
- The artboard is the spec for size, but the demo pictures stay SF Symbols as the build prompt asks, so I matched the icon size and not the exact pictures.

### Next
- Friday: final full artboard pass on the final build (optional P3s: Daylight disabled Speak shadow, setup people row height), then the final PROGRESS summary for Emily.

### Needs Emily
- No change: with Xcode 27, or Xcode 26.4 or later, run `xcodebuild -downloadPlatform iOS -buildVersion 26.2` once so Listen can hear; install Xcode and Homebrew on your Mac; for TestFlight your Team ID, the bundle ID, the App Store Connect app record, an API key and the four secrets (`docs/TESTFLIGHT.md`); the Daylight wordmark "vo" color; the real logo artwork if you want it.

## 2026-10-22, build run 5 (15:56 to about 17:40 Central)

Main was green at the start (6b99873, CI and Xcode 27). Every item through Thursday is checked, so I looked at Friday's screens through the project rule that the person using Selvo cannot read.

### Shipped
- da70c3c `feat:` Speak carries the three sound bars before its label, everywhere Speak appears (Home, Photos grid, Choose your words, Listen replies). The brand book and HANDOFF name the sound bars as the Speak glyph; the artboards show the word only, and the brand book wins. The bars take the label's color (navy on teal, muted when Speak is off), grow with Dynamic Type, and are hidden from VoiceOver, so the button is still named "Speak" for VoiceOver and the UI tests.

### Verified, and how
- CI green on every job for da70c3c: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39853642621 (`scripts/demo.sh` with Xcode 16 and 26, the TestFlight SDK build, all tests with screenshots).
- Xcode 27 for da70c3c: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39853642961 green on every job after one re-run. The first try of the iOS 26.2 Listen job failed before any test step ran: the test runner failed on a fresh Simulator, and the retry after a reboot timed out launching Selvo ("Timed out while launching application via Xcode", 151 s). `scripts/demo.sh` itself passed in that same job. The re-run of only that job was green, so I read it as a slow runner, not this change, which only draws a shape inside the Speak button.
- Screenshots reviewed on `ci-screenshots/screenshots/` for da70c3c: `ui-03-suggest.png` (bars before Speak, navy on teal), `ui-axl-03b-suggest-scrolled.png` (bars grow with the text, Speak still one line), `03-home-day-default.png` (Daylight, muted bars on the off Speak).
- A reviewer agent that had not seen the code went through the person-facing screens asking "could someone who cannot read use this?". No rule breaks (dashes, exclamation marks, banned words, Clear beside Speak, glow count). I measured Clear and Help at 44pt in the PNGs (it guessed 43). What I did with its list:
  - Speak has no picture: fixed (above), as the brand book says.
  - The gear on Home "is not on the artboard": wrong, App-Home has it.
  - Another, Incorrect, Clear, Show replies and Stop listening are words only: left as is. The artboards show words only and the brand book names no glyph for them; adding pictures is a design call for Emily (see Needs Emily).
  - **The three suggestions are text only, so a person who cannot read cannot tell them apart before Speak.** This is the real gap for the people Selvo is for. Not built the day before the demo, because the fix is a design decision (for example a quiet preview in the earpiece or headphones when a card is chosen, so the room does not hear it). See Needs Emily.
  - Mom and People share a similar figure picture: by design, the demo uses SF Symbols, never real photos; a supporter adds a real photo with PhotosPicker.

### Readings I took
- Brand book over artboard for the Speak glyph, per PLAN.md's order of authority. Other glyphs stay as the artboards draw them until Emily decides.

### Next
- Friday: final full artboard pass on the final build, then the final PROGRESS summary for Emily.

### Needs Emily
- New: decide how a person who cannot read tells the three suggestions apart before Speak (a private preview in the earpiece or headphones, pictures on cards, or both), and whether Another, Incorrect, Clear and the Listen controls should carry pictures too.
- No change: with Xcode 27, or Xcode 26.4 or later, run `xcodebuild -downloadPlatform iOS -buildVersion 26.2` once so Listen can hear; install Xcode and Homebrew on your Mac; for TestFlight your Team ID, the bundle ID, the App Store Connect app record, an API key and the four secrets (`docs/TESTFLIGHT.md`); the Daylight wordmark "vo" color; the real logo artwork if you want it.

## 2026-10-22, build run 6 (17:56 to about 19:35 Central)

Main was red at the start: CI was green for 98b9b0e (a PROGRESS-only commit), but the Xcode 27 "Build and test" job failed in `AccessibilityAuditUITests.testHome` setup with "Failed to terminate com.emilykenney.selvo", before the test body ran. Its one re-run then failed in a different place: `ScreenshotTests.testComponentGallery` could not encode its PNG (ImageIO "zlib error, No IDATs written"). The app had not changed since da70c3c, which was green, so both were the runner, and I made CI sturdy against each instead of only re-running.

### Shipped
- 3832eb4 `ci:` `scripts/ci_retry_launch_failures.sh`. When every failure in the test log is the Simulator failing to stop or start Selvo before a UI test runs (Failed to terminate, Failed to launch, Timed out while launching), CI runs just those UI tests once more after a fresh boot. Any other failure keeps the job red. Used by `ci.yml` and `demo-xcode27.yml`. Checked here with stubbed `xcrun` and `xcodebuild` on three logs: launch failure only (reruns that one test), launch failure plus a real assertion (no rerun), no failures (no rerun).
- a598fab `test:` a screenshot encodes once more when `pngData()` returns nothing.

### Verified, and how
- CI green for 3832eb4 (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39868624993) and a598fab (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39870874931), including `scripts/demo.sh` with Xcode 16 and 26 in all three forms.
- Xcode 27 green on every job for a598fab: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39870875010 (demo.sh with Xcode 27, demo.sh plus Listen on iOS 26.2 with on-device recognition, all tests on iOS 27). The Xcode 27 "Build and test" job was also green for 3832eb4, all 15 UI tests on the first try.
- The Xcode 27 run for 3832eb4 (39868625025) failed only its Listen check: the test passed and demo.sh passed, but on that runner the iOS 26.2 Simulator reported no on-device recognizer, so Selvo used Apple's server recognition (log "on device: false", then kAFAssistantErrorDomain 216), and the job rightly requires on device. The same job for a598fab ran on device. I read it as the runner's speech assets, not this change (CI scripts and a test only).
- Screenshots: `screenshots/03-home-night-default.png` for a598fab looked at; unchanged from run 5, as expected (no app code changed).

### Readings I took
- No app code the evening before the demo; only CI sturdiness, since the failures were the runner.
- The P3 "setup people rows are 76pt against 80pt" from run 4: the artboard row is 10 + 48 + 10 plus a 1pt border, about 70pt, so the 80 was a misreading; ours grows with the label line height. Left as is.

### Next
- Friday: final artboard pass on the final build, then the final PROGRESS summary for Emily. No new features after Friday.

### Needs Emily
- Worth knowing before the demo: when a phone or Simulator has no on-device recognizer, Listen falls back to Apple's server recognition (what the other person says goes to Apple; Selvo never keeps it). It happened once on a CI runner tonight. Decide whether Listen should instead say "Listening is not available" in that case (keeps everything on the phone).
- No change: decide how a person who cannot read tells the three suggestions apart before Speak; with Xcode 27, or Xcode 26.4 or later, run `xcodebuild -downloadPlatform iOS -buildVersion 26.2` once so Listen can hear; install Xcode and Homebrew on your Mac; for TestFlight your Team ID, the bundle ID, the App Store Connect app record, an API key and the four secrets (`docs/TESTFLIGHT.md`); the Daylight wordmark "vo" color; the real logo artwork if you want it.

## 2026-10-23, build run 1 (07:56 to about 09:10 Central): final summary for Emily

Main was green at the start (460fc25, CI and Xcode 27). Only Friday's final artboard pass and this summary were left.

### Shipped
- 8bdb364 `fix:` setup step 1 now speaks to the supporter, like steps 2 to 5: "Who is Selvo for?" and "Type the name they go by. They can change it later." Before, it asked the person to type their own name, which they may not be able to do.

### Verified, and how
- CI green on every job for 8bdb364: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39958054152 (`scripts/demo.sh` with Xcode 16 and 26, the TestFlight SDK build, SelvoCore tests, all app and UI tests with screenshots).
- Xcode 27 green on every job for 8bdb364: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39958054163 (`scripts/demo.sh` with Xcode 27, demo.sh plus Listen on iOS 26.2, all tests on iOS 27).
- Screenshots reviewed on `ci-screenshots`: `ui-demo-setup-1.png` for 8bdb364 (new copy, nothing clipped), `01-welcome-night-axl.png` for 460fc25.
- A reviewer agent that had not seen the code compared every screen for 460fc25 with the artboards and brand rules. **No P1**: Speak, Back, Clear and Help placement, one glow, copy rules, 44pt touch targets, orb sizes, Daylight colors and accessibility XL all pass. What I did with the rest:
  - Setup step 1 spoke to the wrong person: fixed (above).
  - Undo has no arrow until there is something to undo: left as is, decided Oct 19 so the off state does not rely on color alone.
  - Settings says the system voice name, not "Daniel, warm": left as is, the artboard is sample data.
  - Listen shows its empty state until someone talks: expected; the artboard shows a state after speech.
  - P3s left as is: default text size chip is the smallest (the person's own setting), Setup uses Slow and Fast buttons where Settings has a slider, the Settings caption fades at the scroll edge, the Lexend check is close to its text at accessibility XL, only one suggestion shows fully at accessibility XL before scrolling, "Set up together" wraps to two lines at accessibility XL (render only, not clipped), help phrase fields draw blank in renders (known ImageRenderer limit), setup shots use "Maya" while the demo profile is Lucas.

### Where Selvo stands for the demo
- Every item in PLAN.md through Friday is checked, and the TestFlight readiness section is built (it waits only on Emily's Apple details).
- `scripts/demo.sh` passes in CI with Xcode 16, 26 and 27, in its three forms (`./scripts/demo.sh`, `--fresh`, `--welcome`). `docs/DEMO.md` has the 5-minute walk: Welcome, Home, Choose your words, Speak and Spoken, Another, Incorrect and Undo, Show, Listen, Help, Settings.
- After today: no new features. Runs fix red CI and demo-blocking bugs and keep `docs/DEMO.md` and `docs/TESTFLIGHT.md` accurate.

### Next
- Week of Oct 26: TestFlight upload once Emily has added her Team ID and the secrets (`docs/TESTFLIGHT.md`). Nothing else is open in PLAN.md.

### Needs Emily
- Before the demo, on your Mac: install Xcode (16, 26 or 27) and Homebrew, then run `./scripts/demo.sh` (see `docs/DEMO.md`). With Xcode 27, or Xcode 26.4 or later, run `xcodebuild -downloadPlatform iOS -buildVersion 26.2` once so Listen can hear.
- Decide: how a person who cannot read tells the three suggestions apart before Speak (a private preview in the earpiece, pictures on cards, or both), and whether Another, Incorrect, Clear and the Listen controls should carry pictures.
- Decide: when a phone has no on-device recognizer, should Listen use Apple's server recognition (today) or say "Listening is not available".
- For TestFlight: your Team ID, confirm the bundle ID `com.emilykenney.selvo`, the App Store Connect app record, an API key and the four secrets (`docs/TESTFLIGHT.md`).
- Optional: the Daylight wordmark "vo" color; the real logo artwork.

## 2026-10-23, build run 2 (09:56 to about 10:10 Central): check only

Main was green at the start (288499d, CI and Xcode 27). Every item in PLAN.md is checked, so this run only checked that the demo is still ready, and changed no app code on demo day.

### Verified, and how
- CI green on every job for 288499d: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39962317624 (`scripts/demo.sh` with Xcode 16 and 26, TestFlight SDK build, all tests with screenshots).
- Xcode 27 green on every job for 288499d: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39962317668.
- Looked at `demo-xcode26/demo-launch-fresh.png` on `ci-screenshots` for 288499d: `./scripts/demo.sh --fresh` opens Home for Lucas, with the message strip, 4 tiles, Listen, Speak bottom center with its sound bars, gear and Help top right.
- Searched the repo outside `legacy/` and the design files for em and en dashes: none.
- Read `docs/DEMO.md` against the current app: still accurate.

### Readings I took
- No new code on demo day when everything is green and PLAN.md is done; a change now only adds risk.

### Next
- Week of Oct 26: TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- No change from build run 1 today: install Xcode and Homebrew on your Mac and run `./scripts/demo.sh` (with Xcode 27 or 26.4 or later, also `xcodebuild -downloadPlatform iOS -buildVersion 26.2` so Listen can hear); decide how a person who cannot read tells the three suggestions apart before Speak; decide on Listen's server recognition fallback; for TestFlight your Team ID, the bundle ID, the App Store Connect app record, an API key and the four secrets.

## 2026-10-23, build run 3 (11:56 to about 12:05 Central): check only

Main was green at the start (325e3ea). Every item in PLAN.md is checked (50 of 50), so this run only confirmed the demo is still ready and changed no app code on demo day.

### Verified, and how
- CI green on every job for 325e3ea: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39974060739 (`scripts/demo.sh` with Xcode 16 and 26, TestFlight SDK build, all tests with screenshots).
- Xcode 27 green on every job for 325e3ea: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39974060688.
- Searched the repo outside `legacy/` and the design files for em and en dashes: none.

### Readings I took
- Same as run 2: no code changes on demo day while everything is green and PLAN.md is done.

### Next
- Week of Oct 26: TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- No change from build run 1 today: install Xcode and Homebrew on your Mac and run `./scripts/demo.sh` (see `docs/DEMO.md`); decide how a person who cannot read tells the three suggestions apart before Speak; decide on Listen's server recognition fallback; for TestFlight your Team ID, the bundle ID, the App Store Connect app record, an API key and the four secrets.

## 2026-10-23, build run 4 (13:56 to about 14:05 Central): check only

Main was green at the start (b497335). Every item in PLAN.md is checked, so this run only confirmed the demo is still ready and changed no app code on demo day.

### Verified, and how
- CI green on every job for b497335: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39991016932 (`scripts/demo.sh` with Xcode 16 and 26, TestFlight SDK build, all tests with screenshots).
- Xcode 27 green on every job for b497335: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/39991016845.
- Searched the repo outside `legacy/` and the design files for em and en dashes: none.

### Readings I took
- Same as runs 2 and 3: no code changes on demo day while everything is green and PLAN.md is done.

### Next
- Week of Oct 26: TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- No change from build run 1 today: install Xcode and Homebrew on your Mac and run `./scripts/demo.sh` (see `docs/DEMO.md`); decide how a person who cannot read tells the three suggestions apart before Speak; decide on Listen's server recognition fallback; for TestFlight your Team ID, the bundle ID, the App Store Connect app record, an API key and the four secrets.

## 2026-10-23, build run 5 (15:56 to about 16:05 Central): check only

Main was green at the start (1aedd92). Every item in PLAN.md is checked (50 of 50), so this run only confirmed the demo is still ready for 6pm and changed no app code on demo day.

### Verified, and how
- CI green on every job for 1aedd92: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40007441919 (`scripts/demo.sh` with Xcode 16 and 26, TestFlight SDK build, SelvoCore tests, all tests with screenshots).
- Xcode 27 green on every job for 1aedd92: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40007441746.
- Searched the repo outside `legacy/` and the design files for em and en dashes: none.

### Readings I took
- Same as runs 2 to 4: no code changes on demo day while everything is green and PLAN.md is done.

### Next
- After Friday no new features. Week of Oct 26: TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- No change from build run 1 today: install Xcode and Homebrew on your Mac and run `./scripts/demo.sh` (see `docs/DEMO.md`); decide how a person who cannot read tells the three suggestions apart before Speak; decide on Listen's server recognition fallback; for TestFlight your Team ID, the bundle ID, the App Store Connect app record, an API key and the four secrets.

## 2026-10-23, build run 6 (17:55 to about 20:55 Central): red Xcode 27 run fixed in CI and tests only

Main was 4383600 at the start. CI was green on every job: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40023063791. The Xcode 27 workflow was red on one job: "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)". Its demo step ran for 40 minutes and was cancelled, and the job then hit its 75 minute limit. The job logs could not be downloaded (404).

### What I did
- That commit changed only PROGRESS.md, and the same app code passed this job five times today. I took it to be a stuck runner or Simulator, not a fault in the app, and re-ran the failed job once.
- The re-run was green on every job: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40023063840 (attempt 2). The demo step finished in about 11 minutes and picked iOS 26.2; Listen passed. No app code changed on demo day.

- It hung again on the next push (8c8e6c7, run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40040040394): the iOS 26.2 demo step ran for 45 minutes. I cancelled it; again no log could be downloaded. The other Xcode 27 jobs and all of CI were green.
- `ci:` the iOS 26.2 demo step in `demo-xcode27.yml` now has a 20 minute watchdog. If `demo.sh` is still running, it prints the last lines and the Simulator and xcodebuild processes, resets the Simulator service, and runs once more; a second hang or any failure stays red. The step has a 50 minute limit and the job 95. Checked locally: YAML parses, `bash -n`, and a fake demo.sh that hangs, then passes, and one that fails.

- With the watchdog (179a14a, https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40044878549) the iOS 26.2 demo step passed in 17 minutes, without needing the watchdog. CI was green. But "Build and test (Xcode 27, iOS 27 Simulator)" failed in `ScreenshotTests.testComponentGallery`: `00-components did not encode`. The log shows why: the first render in the test process waited about 11 seconds for the GPU pipeline ("building pipeline took 11.3 seconds"), and until then ImageIO timed out ("waiting for phase 6") and wrote nothing (zlib error). The Oct 22 fix tried to encode only twice, right away.
- `test:` the screenshot test now tries to encode up to five times, two seconds apart, letting the run loop turn in between. Tests only; no app code changed.

- Green on every job for f430e81: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40048224031 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40048224041 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh plus Listen on iOS 26.2, all tests with screenshots on iOS 27). The iOS 26.2 demo step took 17 to 18 minutes on the last two runs, against 6 to 11 earlier today; the watchdog did not need to step in. No screenshots changed, so I did not review them again.

### Readings I took
- Twice in three tries is not a flake to wave through, but with no logs the cause is unknown. I did not change `scripts/demo.sh` tonight, since Emily may be running it for the demo; the watchdog only changes CI and makes the next hang show where it stops. If it shows `simctl bootstatus` or xcodebuild stuck on the iOS 26.2 Simulator, a later run can add the same reset to demo.sh.

### Next
- After Friday no new features. Week of Oct 26: TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- No change from build run 1 today: install Xcode and Homebrew on your Mac and run `./scripts/demo.sh` (see `docs/DEMO.md`); decide how a person who cannot read tells the three suggestions apart before Speak; decide on Listen's server recognition fallback; for TestFlight your Team ID, the bundle ID, the App Store Connect app record, an API key and the four secrets.

## 2026-10-26, build run 1 (08:02 to about 08:30 Central): check only, TestFlight week

Main was green at the start (ea9f097): CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40051791596 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40051791637, both green on every job (`scripts/demo.sh` with Xcode 16, 26 and 27, Listen on iOS 26.2, all tests with screenshots). Every item in PLAN.md is checked, including the TestFlight readiness section, so this run changed no code.

### Verified, and how
- No new commits on main since Friday night; no open issues.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`, and the TestFlight workflow has never been run, so the upload is waiting on Emily.
- `docs/TESTFLIGHT.md` matches `testflight.yml`: four secrets (`ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `APPLE_TEAM_ID`).
- Searched the repo outside `legacy/` and the design files for em and en dashes: none.

- This run's push (a214fa6) was green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40327370839 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40327370730. But the iOS 26.2 demo step took 21.5 minutes (17 on Friday, 6 to 11 before), past the 20 minute watchdog, so it most likely needed its second try. The job log could not be downloaded (403), so this is not confirmed. If it keeps growing, a later run should find where it slows; demo.sh itself on Xcode 16, 26 and 27 stays at about 10 minutes.

### Readings I took
- After Friday no new features; with CI green and the TestFlight section done, the right work is to keep watch and not churn the code.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- For TestFlight this week: your Team ID, confirm the bundle ID `com.emilykenney.selvo`, create the App Store Connect app record and an API key, add the four secrets, then run the TestFlight workflow by hand (`docs/TESTFLIGHT.md`).
- Still open: install Xcode and Homebrew on your Mac and run `./scripts/demo.sh` (see `docs/DEMO.md`); decide how a person who cannot read tells the three suggestions apart before Speak; decide on Listen's server recognition fallback.

## 2026-10-26, build run 2 (09:57 to about 10:10 Central): check only

Main was green at the start (77ea5fb) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40333381823 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40333381901 (`scripts/demo.sh` with Xcode 16, 26 and 27, Listen on iOS 26.2, all tests with screenshots). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- The iOS 26.2 demo step took 13.5 minutes on 77ea5fb, under the 20 minute watchdog, so the 21.5 minute run this morning looks like a slow runner, not a trend. Read from the job step times with `gh api`.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no TestFlight workflow run exists yet; no open issues.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged from run 1 today: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-26, build run 3 (11:56 to about 12:05 Central): check only

Main was green at the start (8e7da8d) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40344603484 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40344603835 (`scripts/demo.sh` with Xcode 16, 26 and 27, Listen on iOS 26.2, all tests with screenshots). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- The iOS 26.2 demo step took about 14 minutes, under the 20 minute watchdog (job step times via `gh api`).
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no TestFlight workflow run exists; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-26, build run 4 (13:56 to about 14:05 Central): check only

Main was green at the start (c0e5245) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40363997263 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40363995708 (`scripts/demo.sh` with Xcode 16, 26 and 27, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Job conclusions and step times via `gh api`; `scripts/demo.sh` took about 9 minutes on Xcode 26 and 8 on Xcode 16.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; the TestFlight workflow has never been run; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-26, build run 5 (15:56 to about 16:05 Central): check only

Main was green at the start (2ff7498) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40382257495 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40382257524 (`scripts/demo.sh` with Xcode 16, 26 and 27, Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Job conclusions and step times via `gh api`: `scripts/demo.sh` took about 7 minutes on Xcode 16 and 26; the iOS 26.2 demo step took about 16 minutes, under the 20 minute watchdog.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; the TestFlight workflow has never been run (0 runs); no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-26, build run 6 (17:56 to about 18:40 Central): fixed a red Xcode 27 run

Main was red at the start (935187e): CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40400140079 was green, but Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40400140302 failed in "Listen on the iOS 26.2 Simulator". The Listen UI test itself passed and `scripts/demo.sh` passed; the Simulator log query came back with no Selvo listen lines, so the "on device: true" check failed. 935187e changed only PROGRESS.md.

### What changed
- 5bb45b2 `ci:` in `demo-xcode27.yml`, the iOS 26.2 Listen step:
  - It now really fails when the test fails. Under `set +e` the `grep -q "test exit 0"` line never stopped the step, so two Listen test failures passed silently (325e3ea on Oct 23 and 2ff7498 today, both "Failed to get screenshot: Timed out while requesting screenshot"). Found by reading the published `listen-ios26.txt` for the last 20 runs on `ci-screenshots`.
  - "Timed out while requesting screenshot" joins the Simulator failures that get one rerun after a fresh boot. A second failure stays red.
  - The log query runs up to three times, 15 seconds apart, when it finds no listen lines, and records log show's own messages (never Selvo's lines) so the next empty result can be explained.

### Verified, and how
- The edited step run locally with stubbed `xcrun` and `xcodebuild` in five cases: pass with log (green), pass with an empty log every time (red after 3 queries), log on the second query (green), a screenshot timeout then a pass (green after 2 test runs), a real assertion failure with "on device: true" in the log (red; it was green before this fix).
- 5bb45b2 green on every job. CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40416589295 (`scripts/demo.sh` with Xcode 16 and 26, all tests with screenshots, the Xcode 26 TestFlight SDK build). Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40416589294 (`scripts/demo.sh` with Xcode 27; demo.sh with iOS 26.2, about 18 minutes; Listen "on device: true" on the first log query; all tests on iOS 27).
- No app code changed, so no screenshots were reviewed again. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; the TestFlight workflow has never been run; no open issues.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs. If the Listen screenshot timeout keeps coming back even after its one rerun, look at the test's screenshot attachments next.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-27, build run 1 (08:24 to about 09:35 Central): a Listen flake on Xcode 27, confirmed and made visible

Main was red at the start (a88209d): CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40420577849 was green, but Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40420577810 failed in "Listen on the iOS 26.2 Simulator". The stricter check from 5bb45b2 caught a real test failure this time: `DemoWalkUITests.swift:182` "Listen shows whether it is listening". The Listen screen opened, but no status line was found in 20 seconds, the test took 263 seconds instead of the usual 37, and Selvo never logged "Starting recognition". a88209d changed only PROGRESS.md; the same code passed this step on 5bb45b2 and passed the same test on iOS 27 in the same run. Every Listen state shows a status line, so the reading taken is a stalled Simulator, not an app bug.

### What changed
- Re-ran the failed job once (attempt 2 of run 40420577810): green, which confirms the flake on unchanged code.
- f04eb0a `ci:` in `demo-xcode27.yml`, the iOS 26.2 Listen step keeps each attempt's result bundle and, only when the test fails, exports XCTest's screenshots into a `failure/` folder published with `demo-xcode27-ios26` on `ci-screenshots`. Nothing showed the screen last time. This cannot turn a pass red; the same two checks still decide the step. Not yet exercised on a failure, since the run after it passed.

### Verified, and how
- f04eb0a green on every job. CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40512294929 (`scripts/demo.sh` with Xcode 16 and 26, all tests with screenshots, the Xcode 26 TestFlight SDK build). Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40512294650 (`scripts/demo.sh` with Xcode 27, about 10 minutes; demo.sh and Listen on iOS 26.2, about 38 minutes, Listen "on device: true" after one accessibility rerun; all tests on iOS 27).
- Read the published `listen-ios26.txt` for the last 20 runs on `ci-screenshots` to separate this failure from the earlier screenshot timeouts.
- No app code changed, so no screenshots were reviewed again. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; the TestFlight workflow has never been run; no open issues.
- Job logs through `gh api .../jobs/ID/logs` came back Forbidden from the log store in this environment; the GitHub MCP `get_job_logs` tool worked.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs. If the "no status" failure comes back, look at the `failure/` screenshots before changing anything.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-27, build run 2 (10:09 to about 10:15 Central): check only

Main was green at the start (c3cda06) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40522087584 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40522087523 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Job conclusions and times via `gh api`; the iOS 26.2 demo and Listen job took about 37 minutes and passed, so the `failure/` screenshot export was not exercised.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; the TestFlight workflow has never been run (0 runs); no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs. If the Listen "no status" failure comes back, look at the `failure/` screenshots before changing anything.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-27, build run 3 (11:57 to about 12:02 Central): check only

Main was green at the start (0a1eeba) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40528311487 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40528311472 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Job conclusions and times via `gh api`: `scripts/demo.sh` took about 11 minutes on Xcode 16, 8 on Xcode 26 and 11 on Xcode 27; the iOS 26.2 demo and Listen job took about 32 minutes and passed.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; the TestFlight workflow has never been run (0 runs); no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs. If the Listen "no status" failure comes back, look at the `failure/` screenshots before changing anything.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-27, build run 4 (13:56 to about 14:00 Central): check only

Main was green at the start (7eb8ec2) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40546029836 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40546029757 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`: CI took about 18 minutes and Xcode 27 about 34 minutes, both passed.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs. If the Listen "no status" failure comes back, look at the `failure/` screenshots before changing anything.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-27, build run 5 (15:56 to about 16:00 Central): check only

Main was green at the start (41032fb) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40564667065 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40564666936 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Job conclusions and times via `gh api`: the iOS 26.2 demo and Listen job took about 28 minutes and passed; `scripts/demo.sh` on Xcode 27 took about 12 minutes.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; the TestFlight workflow has never been run (0 runs); no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs. If the Listen "no status" failure comes back, look at the `failure/` screenshots before changing anything.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-27, build run 6 (17:56 to about 18:40 Central): Listen check red on c8fe70d, fixed

Main started red: the Xcode 27 run for c8fe70d failed (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40582533722) in the iOS 26.2 Listen check. CI was green. Listen started on device (log: on device true, 48 kHz) and the published failure screenshot shows Listening with Stop listening, so Listen itself worked. After the tap on Stop listening, Home did not show Speak within 20 seconds; the test took 261 seconds on a slow runner. This is the case run notes from Oct 21 (823ca7d) predicted.

### Changed
- `SelvoUITests/DemoWalkUITests.swift`: the final wait for Home after Stop listening is 60 seconds (all other waits unchanged).
- `Selvo/App/SpeechListener.swift`: `stop()` logs "Stopped listening" (state only, never what was heard), so a future failure shows whether the tap reached Selvo or the screen was just slow to go back.
- Reading taken: a slow CI Simulator, not a demo bug, since Listen and Stop work on every other run and on Xcode 16 and 26. No app behavior changed.

### Verified, and how
- 0a90beb is green on both workflows: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40598967221 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40598967282 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots).
- `listen-ios26.txt` on `ci-screenshots` for 0a90beb: test exit 0 in 71 seconds; log shows Starting recognition, then Stopped listening 4.6 seconds later.
- Job logs: `gh api .../logs` is still Forbidden from the log store; the GitHub MCP `get_job_logs` tool worked.
- No screenshots changed visually; the failure screenshot (Listen, Listening state) was reviewed and matches the artboard.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). If "Home shows Speak" after Stop fails again, check the log for "Stopped listening": present means the screen was slow to go back; absent means the tap never reached Selvo.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-28, build run 1 (08:07 to about 08:10 Central): check only

Main was green at the start (5d3ea8c) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40603205862 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40603205782 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`; the Listen check that was red on c8fe70d stayed green on 0a90beb and 5d3ea8c.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-28, build run 2 (09:56 to about 10:32 Central): Listen check red on f1c559f, fixed

Main started red: the Xcode 27 run for f1c559f failed (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40693600751) in the iOS 26.2 Listen check, "Home shows Speak" after 60 seconds. CI was green. The log has "Starting recognition" but no "Stopped listening", and the failure screenshot still shows Listening with Stop listening, so (as the Oct 27 note predicted) the tap never reached Selvo. The test took 269 seconds, a slow runner.

### Changed
- `SelvoUITests/DemoWalkUITests.swift`: after the tap on Stop listening (or Done), wait 20 seconds for Home; if it is not there and the button is still on screen, tap again, up to three taps in all, then require Home. No app code changed.
- Reading taken: a dropped synthesized tap on a slow CI Simulator, not a demo bug, since the app's Stop path is a direct call and works on every other run.

### Verified, and how
- e58882f is green on both workflows: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40711471111 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40711471133 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build).
- `listen-ios26.txt` on `ci-screenshots` for e58882f: test exit 0; log shows Starting recognition, then Stopped listening 4 seconds later.
- Failure screenshot for f1c559f reviewed: Listen in the Listening state, matches the artboard. No other screenshots changed.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-28, build run 3 (11:56 to about 12:00 Central): check only

Main was green at the start (b99bd74) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40717005372 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40717005453 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`; the Listen retry from e58882f held on b99bd74.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-28, build run 4 (13:56 to about 13:59 Central): check only

Main was green at the start (d660969) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40730867895 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40730867957 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`; the Listen retry from e58882f held for a second commit.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-28, build run 5 (15:56 to about 15:59 Central): check only

Main was green at the start (488bfc3) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40749776543 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40749776513 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`; the Listen retry from e58882f held for a third commit.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-28, build run 6 (17:55 to about 17:58 Central): check only

Main was green at the start (64055da) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40767678613 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40767678605 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`; the Listen retry from e58882f held for a fourth commit.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-29, build run 1 (08:19 to about 08:22 Central): check only

Main was green at the start (3980518) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40783688186 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40783688278 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`; the Listen retry from e58882f held for a fifth commit.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-29, build run 2 (10:12 to about 10:15 Central): check only

Main was green at the start (264a242) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40880972988 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40880973094 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`; the Listen retry from e58882f held for a sixth commit.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-29, build run 3 (11:55 to about 11:58 Central): check only

Main was green at the start (829a868) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40899248595 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40899248573 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`; the Listen retry from e58882f held for a seventh commit.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-29, build run 4 (13:55 to about 13:58 Central): check only

Main was green at the start (27d0683) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40916440812 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40916440929 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`; the Listen retry from e58882f held for an eighth commit.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-29, build run 5 (17:56 to about 17:59 Central): check only

Main was green at the start (951fca8) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40935422085 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40935421988 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`; the Listen retry from e58882f held for a ninth commit.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-30, build run 1 (08:31 to about 08:34 Central): check only

Main was green at the start (5382c6a) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40969628951 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/40969629038 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`; the Listen retry from e58882f held for a tenth commit.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-30, build run 2 (10:22 to about 10:26 Central): check only

Main was green at the start (6e8d9c7) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41064020695 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41064020319 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`; the Listen retry from e58882f held for an eleventh commit.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-30, build run 3 (12:03 to about 12:06 Central): check only

Main was green at the start (bb0206b) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41080248730 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41080248446 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`; the Listen retry from e58882f held for a twelfth commit.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-30, build run 4 (13:56 to about 13:59 Central): check only

Main was green at the start (891a365) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41095568612 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41095568709 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`; the Listen retry from e58882f held for a thirteenth commit.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-30, build run 5 (15:56 to about 15:59 Central): check only

Main was green at the start (f12efd4) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41111141623 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41111141651 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`; the Listen retry from e58882f held for a fourteenth commit.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-10-30, build run 6 (17:56 to about 17:59 Central): check only

Main was green at the start (df36259) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41127168000 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41127168007 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`; the Listen retry from e58882f held for a fifteenth commit.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-02, build run 1 (08:02 to about 10:10 Central): red CI fixed

Main was red at the start (2dc4730): the Xcode 27 job "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)" failed in https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41141351952 with `kAXErrorIPCTimeout` (the Simulator accessibility server stopped answering). The other jobs, including every `scripts/demo.sh` job, were green.

### Changed
- 5d6ed63 `ci:` the iOS 26.2 Listen retry now also recognizes `kAXErrorIPCTimeout`. Its run (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41458291133) hit yet another Simulator flake, "Timed out while launching application via Xcode", which the retry also did not recognize.
- 4992204 `ci:` the retry also recognizes "Timed out while launching application". Same reading as earlier runs: these are Simulator infrastructure timeouts, not Selvo bugs, so one retry after a fresh boot is the right fix. No app code changed.

### Verified, and how
- 4992204 green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41463901006 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41463901265. The Listen test passed on its first attempt (`test exit 0`, 1 test, 0 failures). `scripts/demo.sh` passed in CI.
- Run and job conclusions and logs read via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.
- Housekeeping: this run created one stray one-minute reminder by mistake ("noop", delivered into this run's own session); it fired once and did nothing.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-02, build run 2 (10:34 to about 11:20 Central): red CI fixed

Main was red at the start (d3358b3, docs only): CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41468568809 was green, but Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41468568904 failed in "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)" at `DemoWalkUITests.swift:182` "Listen shows whether it is listening". The test took 338 seconds, Selvo never logged "Starting recognition", and the same code passed this step on 4992204. This is the Oct 27 stalled Simulator case again. `scripts/demo.sh` passed in that job and in every other job.

### Changed
- 97443aa `ci:` the iOS 26.2 Listen retry also recognizes "Listen shows whether it is listening", so a stalled Simulator gets one more try after a fresh boot. A real regression still fails both tries. No app code changed.

### Verified, and how
- 97443aa green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41482915397 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41482914609. The Listen test passed on its first attempt (`test exit 0`, 239 seconds, a slow runner), and Selvo logged "Starting recognition, on device: true". `scripts/demo.sh` passed in CI with Xcode 16, 26 and 27.
- Run and job conclusions and logs read via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs. If the iOS 26.2 Listen job keeps flaking, consider running it only on a schedule instead of on every push.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-02, build run 3 (11:58 to about 12:05 Central): check only

Main was green at the start (0678008) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41488333580 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41488333566 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`; the Listen retry from 97443aa held on the next commit.
- `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues.
- No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-02, build run 4 (13:56 to about 14:00 Central): check only

Main was green at the start (6525dc7) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41496249370 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41496249446 (including `scripts/demo.sh` and the iOS 26.2 Listen job). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-02, build run 5 (15:56 to about 16:00 Central): check only

Main was green at the start (4f291ca) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41514576778 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41514576736 (including `scripts/demo.sh` and the iOS 26.2 Listen job). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-02, build run 6 (17:55 to about 18:00 Central): check only

Main was green at the start (98f0786) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41532893541 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41532893643 (including `scripts/demo.sh` and the iOS 26.2 Listen job). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-03, build run 1 (07:56 to about 08:00 Central): check only

Main was green at the start (1d7ee0c) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41549154062 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41549154006 (`scripts/demo.sh` with Xcode 16, 26 and 27, demo.sh and Listen on iOS 26.2, all tests with screenshots, the Xcode 26 TestFlight SDK build). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-03, build run 2 (09:56 to about 10:00 Central): check only

Main was green at the start (504898a) on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41648852997 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41648852992 (including `scripts/demo.sh` and the iOS 26.2 Listen job). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-03, build run 3 (11:56 to about 14:00 Central): runner outage, then a new Listen retry

Main (fda5306) started red on one job: Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41669083922, job "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)". GitHub's annotation said "The hosted runner lost communication with the server" while the demo step was running; the commit changed only PROGRESS.md and the same code was green in the two runs before, so I read it as a runner outage, not a Selvo bug. CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41669083981 was green. I reran the failed job through the REST API (no empty commit); attempt 2 passed every step: demo.sh on iOS 26.2 in about 23 minutes, then Listen, then publishing. No code changed.

### Verified, and how
- Job and step conclusions and the failure annotation via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs. If the runner loses communication again on this job, consider it a pattern and look at the demo step's run time.

### Later in the same run: a new Listen flake, now retried
- The Xcode 27 run for my progress commit 9213b25 (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41695480503) went red in the iOS 26.2 Listen step: the Simulator refused to start the UI test runner ("Failed to install or launch the test runner", "request was denied by service delegate") before any test ran. demo.sh itself passed. That message was not in the retry list, so I added it to `.github/workflows/demo-xcode27.yml` beside the other runner-start failures (commit 1f468de). No app code changed.
- 1f468de is green on every job: CI and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41699192956, including `scripts/demo.sh` with Xcode 27 and on iOS 26.2, and Listen on iOS 26.2.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-03, build run 4 (13:56 to about 14:45 Central): check only

Main (1c14473) was green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41706253470 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41706253517 (the Xcode 27 run was still going at the start; I waited for it to finish, including `scripts/demo.sh` with Xcode 27 and on iOS 26.2, and Listen on iOS 26.2). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run, job and step conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-03, build run 5 (15:56 to about 16:00 Central): check only

Main (578b7b8) was green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41713855348 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41713855329 (including `scripts/demo.sh` with Xcode 16, 26 and 27, on iOS 26.2, and Listen on iOS 26.2). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-03, build run 6 (17:56 to about 18:00 Central): check only

Main (d9e8bca) was green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41726291806 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41726292085 (including `scripts/demo.sh`). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-04, build run 1 (07:56 to about 08:00 Central): check only

Main (396cee0) was green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41743054342 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41743054413 (including `scripts/demo.sh`). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-04, build run 2 (09:56 to about 11:20 Central): runner lost twice, rerun green

Main (55bbfd9) started red on one job: Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41842772848, job "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)". Attempt 1 (14:00 to 15:22 UTC) and attempt 2 (a rerun someone started at about 15:37 UTC, finished 16:27 UTC) both ended with GitHub's "The hosted runner lost communication with the server" while the demo step was running; no log survived (BlobNotFound). The commit changed only PROGRESS.md, CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41842772846 was green (including `scripts/demo.sh` on macos-15), and the other two Xcode 27 jobs were green, so I read it as a runner problem, not a Selvo bug. I reran the failed job through the REST API (no empty commit); attempt 3 passed every step: demo.sh on iOS 26.2 in about 24 minutes, Listen on iOS 26.2, then publishing. No code changed.

### Verified, and how
- Run, job and step conclusions and timings via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Pattern to watch
- This is the third runner loss in two days, all in the same step (Nov 3 run 3, and twice today). Over the last ten green runs that step took 10 to 30 minutes (it took 6 to 11 in October). If it happens again, the next run should look at why the iOS 26.2 demo step on the xcode-27 runner has slowed down (for example, stream demo.sh's phase lines with times into the live log) before rerunning. The Xcode 27 demo on iOS 27 and the macos-15 demo stay fast and green.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-04, build run 3 (11:56 to about 14:40 Central): iOS 26.2 job slow, made it leave a log

Main (984252f) went green, but its iOS 26.2 demo step took 47 of its 50 minutes: Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41875887860. Attempt 1 hung in "Building Selvo" and was reset at 20 minutes; attempt 2 passed. As the last run asked, I made the step stream demo.sh's lines into the live log (335cd43). That commit's Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41884842647 then failed on the same job: the demo step hit its 50 minute limit, the Listen step (which runs even after a failure) ran on to the 95 minute job limit, and GitHub kept no log at all. So I gave the Listen step its own 30 minute limit (3dc5806), so the job ends on its own and keeps its log. No app code changed.

On 3dc5806 every job is green: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41901355979 (including `scripts/demo.sh` on macos-15 with Xcode 16 and with Xcode 26) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41901356002 (demo.sh on iOS 27 and on iOS 26.2, Listen on iOS 26.2 "on device: true").

### What the streamed log showed (run 41901356002, iOS 26.2 on the xcode-27 runner)
- Booting the Simulator: about 12 minutes. Building Selvo: about 2.5 minutes. Installing and launching Selvo: about 12.5 minutes. So the slowness is the iOS 26.2 Simulator on that runner (boot and install), not Selvo's build. The macos-15 demos and the iOS 27 demo stay fast.

### Verified, and how
- Run, job and step conclusions, timings and logs via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- If the iOS 26.2 job goes red again, its log now survives: read the phase times before rerunning. If the Simulator keeps getting slower there, consider a longer demo step limit for that one job (the job limit is 95 minutes; the steps now add up to about 85). TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-04, build run 4 (13:56 to about 14:45 Central): check only, overlapped run 3

Run 3 was still working when this run started (it pushed 3dc5806 at 13:53), so this run changed no code and only watched, to avoid two runs editing the same workflow. 3dc5806 went green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41901355979 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41901356002 (demo.sh on iOS 27 and iOS 26.2, Listen on iOS 26.2). Run 3 then wrote its progress (47496da, docs only); its CI and Xcode 27 runs were still going when this run ended. Every item in PLAN.md is checked.

### Verified, and how
- Job and step conclusions and the streamed iOS 26.2 log via `gh api`: the demo step passed on its first attempt in about 28 minutes (boot about 12, build under 2, install and launch about 12.5), matching run 3's reading. No screenshots changed, so none were reviewed again.

### Next
- Check 47496da's runs first. TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-04, build run 5 (15:56 to about 16:00 Central): check only, main green

Main (afc3e97) and the commit before it (47496da) are green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41908918677 (including `scripts/demo.sh` on macos-15) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41908918642 (demo.sh on iOS 27 and iOS 26.2, Listen on iOS 26.2), all on the first attempt. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`; the iOS 26.2 job took about 35 minutes, inside its limits. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-04, build run 6 (17:56 to about 18:40 Central): main red on two Simulator flakes, fixed one, now green

Main (0e78717, docs only) was red. CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41920722225 failed one test on macos-15: `AccessibilityAuditUITests.testHelp` at `app.launch()` with "Failed to get background assertion for target app" (every other unit and UI test passed). That is the Simulator failing to start Selvo, like the launch failures `scripts/ci_retry_launch_failures.sh` already reruns once, so I added that message to its list (d92f647). Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41920722030 was cancelled: on the iOS 26.2 job the demo step passed (16 minutes), then Listen hit its 30 minute limit, publishing took 12 minutes and failed, checkout cleanup took 18 minutes, and the job ran out at 100 minutes with no log kept. I read that as the same slow xcode-27 runner seen all week, not a Selvo bug; the next push reran it.

On d92f647 every job is green on the first attempt: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41937651620 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41937651792 (demo.sh on iOS 27 and iOS 26.2, Listen on iOS 26.2 in about 8 minutes). No app code changed.

### Verified, and how
- Job and step conclusions, timings and the failing job log via `gh api`; checked the new pattern against the failing log (the retry would have run). `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- If the iOS 26.2 job is lost again with Listen hitting its limit, consider giving that job a fresh Simulator boot before Listen. TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-05, build run 1 (07:56 to about 08:05 Central): check only, main green

Main (7a48a1c, docs only) is green on every job, all on the first attempt: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41943344696 (including `scripts/demo.sh` on macos-15) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/41943344741 (demo.sh on iOS 27 and iOS 26.2, Listen on iOS 26.2; that job took about 36 minutes). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions and timings via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-05, build run 2 (09:56 to about 10:00 Central): check only, main green

Main (a5154b5, docs only) is green on every job, all on the first attempt: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42040267638 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42040267921 (demo.sh on iOS 27 and iOS 26.2, Listen on iOS 26.2; that job took about 36 minutes). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions and timings via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-05, build run 3 (11:55 to about 12:00 Central): check only, main green

Main (f020f7f, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42060058983 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42060058916 (demo.sh on iOS 27 and iOS 26.2, Listen on iOS 26.2). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-05, build run 4 (13:55 to about 14:50 Central): main red on an iOS 27 UI test, fixed, now green

Main (afc8b46, docs only) had CI green but Xcode 27 red: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42079332611. On the iOS 27 job, `DemoWalkUITests.testListenShowsListeningAndStops` failed at line 158: "Failed to tap "Allow" Button: Multiple matching elements found". The permission alert on iOS 27 sometimes holds two buttons labelled Allow, and the interruption monitor tapped the query rather than one element. Every other test passed. Fix (0727161, test only): the monitor now checks and taps `alert.buttons[label].firstMatch`. No app code changed.

On 0727161 every job is green on the first attempt: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42098566610 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, and the Xcode 26 TestFlight SDK build) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42098566602 (build and test on iOS 27 including the Listen test, demo.sh on iOS 27 and iOS 26.2, Listen on iOS 26.2).

### Verified, and how
- Failing job log and job and step conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; every PLAN.md item is checked. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-05, build run 5 (15:55 to about 16:00 Central): check only, main green

Main (4ad9fd0, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42106213605 (including `scripts/demo.sh` on macos-15) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42106213373 (demo.sh on iOS 27 and iOS 26.2, Listen on iOS 26.2). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-05, build run 6 (17:55 to about 18:00 Central): check only, main green

Main (a5c1337, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42117022304 (including `scripts/demo.sh` on macos-15) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42117022493 (demo.sh on iOS 27 and iOS 26.2, Listen on iOS 26.2). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-06, build run 1 (07:56 to about 08:00 Central): check only, main green

Main (ef6172e, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42133106624 (including `scripts/demo.sh` on macos-15) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42133106632 (demo.sh on iOS 27 and iOS 26.2, Listen on iOS 26.2). Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-06, build run 2 (09:55 to about 10:00 Central): check only, main green

Main (b38db1f, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42229585369 (including `scripts/demo.sh` on macos-15) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42229584826. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-06, build run 3 (11:55 to about 12:35 Central): Xcode 27 red on Simulator launch failures, retry list widened, now green

Main (848a535, docs only) had CI green but Xcode 27 red: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42247621311. On the iOS 27 job all five `AccessibilityAuditUITests` failed at `app.launch()` (line 21): `testHelp` with "Application 'com.emilykenney.selvo' does not have a process ID", three with "Failed to get background assertion for target app", and `testSetupTextSizeStep` with "Failed to terminate". Every unit test and every other UI test passed. These are the Simulator failing to start Selvo, but `scripts/ci_retry_launch_failures.sh` did not know the "does not have a process ID" message, so it skipped its one rerun. Fix (ece4842, CI script only): that message joins the launch failure list. I checked the new pattern against the failed log: every failure line now matches, so the rerun would have run. No app code changed.

On ece4842 every job is green on the first attempt (no rerun was needed): CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42266155240 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, and the Xcode 26 TestFlight SDK build) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42266155206 (build and test on iOS 27, demo.sh on iOS 27 and iOS 26.2, Listen on iOS 26.2).

### Verified, and how
- Failing job log, job conclusions, and the new grep pattern against that log via `gh api` and `bash -n`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; every PLAN.md item is checked. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-06, build run 4 (13:55 to about 14:00 Central): check only, main green

Main (dacda0a, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42271837981 (including `scripts/demo.sh` on macos-15) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42271837804. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screenshots changed, so none were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-06, build run 5 (15:55 to about 17:00 Central): Xcode 27 red twice on the iOS 26.2 demo job, demo.sh now boots the Simulator again before install, green

Main (e847434, docs only) had CI green but Xcode 27 red: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42283981787, job "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)". Attempt 1 ended with GitHub's "The hosted runner lost communication with the server" during the demo step (no log, BlobNotFound), the same runner outage recorded before. I reran the failed job through the REST API. Attempt 2 failed for a real reason: the Simulator booted, then shut itself down during the eight minute build, and `simctl install` stopped with "Unable to lookup in current state: Shutdown" (CoreSimulator code 405). That could happen on Emily's Mac too, so I read it as a demo-blocking bug in `scripts/demo.sh`, not only a CI flake.

Fix (f79fd04, demo script only): right before install, `demo.sh` runs `xcrun simctl bootstatus "$UDID" -b`, which boots the Simulator again if it is down and returns at once if it is up. No app code changed.

On f79fd04 every job is green on the first attempt: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42303282125 (including `scripts/demo.sh` on macos-15) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42303282165 (build and test on iOS 27, demo.sh on iOS 27 and iOS 26.2, Listen on iOS 26.2).

### Verified, and how
- Failing job log and job conclusions via `gh api`; `bash -n scripts/demo.sh`; no dashes in the change. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; every PLAN.md item is checked. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-06, build run 6 (17:55 to about 18:45 Central): Xcode 27 red once when the runner lost its iOS 26.2 runtime, rerun green

Main (999a1c4, docs only) had CI green but Xcode 27 red: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42308214509, job "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)". demo.sh booted the iOS 26.2 Simulator and built Selvo, then the boot check before install stopped with "Unable to boot device because we cannot determine the runtime bundle". The next step, Listen, found "The iOS 26.2 Simulator is not installed". So the iOS 26.2 runtime that the job downloads vanished from the runner partway through. That is the runner, not Selvo or demo.sh, and it cannot happen this way with a runtime installed through Xcode on Emily's Mac. Run 5's "Shutdown" failure may have been the same runner problem. I reran the failed job through the REST API and attempt 2 is green on every job (demo.sh on iOS 26.2 and iOS 27, Listen on iOS 26.2, build and test on iOS 27). CI on the same commit was already green, including `scripts/demo.sh` on macos-15: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42308214650. No code changed.

### Verified, and how
- Failing job log and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; every PLAN.md item is checked. No screens changed, so no screenshots were reviewed again.

### Next
- If the iOS 26.2 runtime vanishes again, consider having the workflow check `xcrun simctl list runtimes` before Listen and add the runtime again. TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-09, build run 1 (07:55 to about 09:05 Central): Xcode 27 red on the iOS 26.2 demo job, demo.sh now boots and installs once more, green

Main was green at the start (6a6cdc5). My docs commit 4d434d8 then had CI green but Xcode 27 red: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42629871169, job "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)". demo.sh booted the iOS 26.2 Simulator and built Selvo, then at "Installing and launching Selvo" the Simulator service died: "Mach error -308 - (ipc/mig) server died". Listen on the same job passed afterwards. This is the same flaky iOS 26.2 runner seen on Nov 6, but a restarted Simulator service can also happen on a Mac, so I read it as worth one retry in `scripts/demo.sh` rather than a plain rerun.

Fix (b840fd8, demo script only): the boot check, terminate, and install are one step; if it fails, demo.sh says "The Simulator stopped answering. Trying once more.", waits 10 seconds, and does the step again, then stops with a plain message if it still fails. No app code changed.

On b840fd8 every job is green on the first attempt (the retry was not needed): CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42633557139 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, and the Xcode 26 TestFlight SDK build) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42633557588 (build and test on iOS 27, demo.sh on iOS 27 and iOS 26.2, Listen on iOS 26.2).

### Verified, and how
- Failing job log and job conclusions via `gh api`; `bash -n scripts/demo.sh`; no dashes in the change. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; every PLAN.md item is checked. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-09, build run 2 (09:55 to about 10:00 Central): check only, main green

Main (f5a11e3, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42641121660 (including `scripts/demo.sh` on macos-15) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42641121607. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-09, build run 3 (11:55 to about 12:00 Central): check only, main green

Main (bb771de, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42649603983 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, and the Xcode 26 TestFlight SDK build) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42649603890. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-09, build run 4 (13:55 to about 14:00 Central): check only, main green

Main (30f9f23, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42669393343 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, and the Xcode 26 TestFlight SDK build) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42669393447. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-09, build run 5 (15:55 to about 16:00 Central): check only, main green

Main (f4029e7, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42688098186 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, and the Xcode 26 TestFlight SDK build) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42688098553. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-09, build run 6 (17:55 to about 18:25 Central): Xcode 27 red once when the runner lost its iOS 26.2 runtime, rerun green

Main (484b14c, docs only) had CI green, including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42707090314. Xcode 27 was red on one job: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42707090024, "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)". demo.sh booted the iOS 26.2 Simulator and built Selvo, then at install the Simulator went to Shutdown, demo.sh's one retry stopped with "Unable to boot device because we cannot determine the runtime bundle", and Listen found "The iOS 26.2 Simulator is not installed". That is the same runner problem as Nov 6 run 6 (the downloaded iOS 26.2 runtime vanished mid job), not Selvo or demo.sh. I reran the failed job through the REST API (no empty commit); attempt 2 is green on every job. No code changed.

### Verified, and how
- Job conclusions and the failed job's log via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs. The vanished iOS 26.2 runtime has now happened twice on the xcode-27 runner; if it keeps happening, consider making that one job download the runtime again when it goes missing.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-10, build run 1 (07:55 to about 08:00 Central): check only, main green

Main (8e4b51d, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42727058594 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, and the Xcode 26 TestFlight SDK build) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42727058471. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-10, build run 2 (09:55 to about 10:00 Central): check only, main green

Main (a58e0e4, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42829071195 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, and the Xcode 26 TestFlight SDK build) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42829071346. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-10, build run 3 (11:55 to about 12:00 Central): check only, main green

Main (a29dc57, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42849518815 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, and the Xcode 26 TestFlight SDK build) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42849518985. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-10, build run 4 (13:55 to about 14:00 Central): check only, main green

Main (cdbf9fb, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42870019315 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, and the Xcode 26 TestFlight SDK build) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42870019394. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-10, build run 5 (15:55 to about 16:00 Central): check only, main green

Main (f7306af, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42890201112 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, and the Xcode 26 TestFlight SDK build) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42890201047. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-10, build run 6 (17:55 to about 19:15 Central): Xcode 27 red when the runner lost its iOS 26.2 runtime again; job now downloads it again by itself

Main (af3b109, docs only) had CI green (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42909704431) but Xcode 27 red on one job: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42909704382, "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)". demo.sh stopped at boot with "Unable to boot device because we cannot determine the runtime bundle", and Listen found "The iOS 26.2 Simulator is not installed". That is the third time (Nov 6, Nov 9, Nov 10) the downloaded iOS 26.2 runtime vanished from the runner mid job; not Selvo or demo.sh. A REST rerun of that job passed demo.sh, then the Listen UI test hit the known "Timed out while launching application" Simulator stall on both attempts.

### Changed
- `.github/workflows/demo-xcode27.yml` (e6825ae): when demo.sh fails on its first attempt with "cannot determine the runtime bundle", the job shuts the Simulators down, downloads iOS 26.2 again, and runs demo.sh once more. Only that message triggers it; nothing else changed.

### Verified, and how
- e6825ae is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42928683587 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, and the Xcode 26 TestFlight SDK build) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42928683523 (demo.sh on iOS 27, demo.sh plus Listen on iOS 26.2, build and test). The runtime did not vanish this time, so the new retry path ran no code yet. Workflow YAML parsed locally; no dashes. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs. If the runtime vanishes again, check that the retry line "the iOS 26.2 runtime went missing" appears in that job's log and that the second attempt passed.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-11, build run 1 (07:55 to about 08:20 Central): CI red on an accessibility audit timeout, rerun green

Main (ce19026, docs only) had Xcode 27 green (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42937542495) but CI red on one job: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/42937542524, "Build, test, screenshots". `AccessibilityAuditUITests.testHelp` hit "Audit failed to complete in time" (code -56) on Help confirm twice in a row, so the existing single retry did not save it. Every other test passed, and the commit touched no code, so this reads as a slow runner, not a Selvo bug.

### Changed
- No code. The failed jobs were rerun through the REST API (`rerun-failed-jobs`).

### Verified, and how
- The rerun of run 42937542524 is green on every job, including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots. Job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs. If the audit times out twice again on a code free commit, consider a second retry in `AccessibilityAuditUITests.audit`.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-11, build run 2 (09:55 to about 10:00 Central): check only, main green

Main (50e4cbb, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43036004874 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43036004986. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-11, build run 3 (11:55 to about 12:00 Central): check only, main green

Main (636ae01, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43053348121 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43053348276. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-11, build run 4 (13:55 to about 14:00 Central): check only, main green

Main (12ff9c3, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43072950899 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43072951072. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-11, build run 5 (15:55 to about 16:40 Central): Xcode 27 red on a GitHub artifact upload outage, rerun green

Main (eaeab86, docs only) had CI green (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43091691814) but Xcode 27 red on one job: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43091692250, "Build and test (Xcode 27, iOS 27 Simulator)". All 15 tests passed; the "Upload screenshots" step failed five times with "Unexpected token '<', \"<!DOCTYPE \"... is not valid JSON", which is the artifact service returning an HTML error page. Not Selvo or demo.sh.

### Changed
- No code. The failed job was rerun through the REST API (`rerun-failed-jobs`).

### Verified, and how
- The rerun (attempt 2) of run 43091692250 is green on every job, including demo.sh on iOS 27 and demo.sh plus Listen on iOS 26.2. CI on this commit already had `scripts/demo.sh` green on macos-15 with Xcode 16 and Xcode 26. Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-11, build run 6 (17:55 to about 18:00 Central): check only, main green

Main (705ece1, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43110767561 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43110767467. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; no unchecked PLAN.md items. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-12, build run 1 (07:55 to about 08:00 Central): check only, main green

Main (29f7d37, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43123565569 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43123565639. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; no unchecked PLAN.md items. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-12, build run 2 (09:55 to about 10:00 Central): check only, main green

Main (75f1241, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43232133487 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43232133643. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; no unchecked PLAN.md items. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-12, build run 3 (11:55 to about 12:00 Central): check only, main green

Main (23f0f5f, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43253107485 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43253107469. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; no unchecked PLAN.md items. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-12, build run 4 (13:55 to about 14:00 Central): check only, main green

Main (501b17d, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43274517233 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43274517116. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; no unchecked PLAN.md items. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-12, build run 5 (15:55 to about 16:00 Central): check only, main green

Main (b867cfe, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43295129847 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43295129866. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; no unchecked PLAN.md items. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-12, build run 6 (17:55 to about 18:00 Central): check only, main green

Main (e648940, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43315040349 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43315040300. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; no unchecked PLAN.md items. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-13, build run 1 (07:55 to about 08:00 Central): check only, main green

Main (4acd3b6, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43332881902 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43332881904. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; no unchecked PLAN.md items. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-13, build run 2 (09:55 to about 10:00 Central): check only, main green

Main (25124a5, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43438045863 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43438045733. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run and job conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; no unchecked PLAN.md items. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-13, build run 3 (11:55 to about 12:00 Central): check only, main green

Main (ff767d7, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43457574947 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43457575004. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; no unchecked PLAN.md items. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-13, build run 4 (13:55 to about 14:40 Central): Xcode 27 Listen check red once, logging added, now green

Main (23f7162, docs only) started with CI green but Xcode 27 red: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43477627065, job "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)". demo.sh on iOS 26.2 passed and the Listen UI test passed (`test exit 0`), but the Simulator log held only two "Stopped listening" lines and no "Starting recognition" line, so the "on device: true" check failed. Selvo logged nothing between Listen opening and Stop, so the log could not say whether permission was slow, denied, or answered after Stop. My reading: a slow permission answer on the runner, not a Selvo bug, but worth making visible.

### Changed
- 1c5b2cb `fix:` `SpeechListener` now logs "Asking for speech and microphone permission", "Permission not given: speech" or "microphone", and "Permission answer came after Stop". Only states, never what was heard.

### Verified, and how
- 1c5b2cb green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43496908724 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43496908678 (demo.sh on iOS 27 and on iOS 26.2, all tests on iOS 27).
- The new log lines appeared in the iOS 26.2 Listen job: permission asked at 20:28:32, recognition started on device at 20:29:11. The permission answer took 39 seconds on this runner, which fits the earlier failure: if the answer comes after the test taps Stop, no start line is logged. No screens changed, so no screenshots were reviewed again.

### Next
- If the check fails again with "Permission answer came after Stop", let the Listen UI test wait for Listening (or a permission message) before it taps Stop, rather than changing Selvo. TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-13, build run 5 (15:55 to about 16:20 Central): Xcode 27 iOS 26.2 job cancelled once, rerun green

Main (814ab59, docs only) started with CI green https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43502613584 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26) but Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43502613686 marked cancelled. Only the job "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)" stopped: "The operation was canceled" 12 minutes into the demo step, while the Simulator was booting. That is well inside the step's 50 minute and the job's 95 minute limits, and no newer push existed, so my reading is a runner side cancel during a slow first boot, not a Selvo bug. No code changed.

### Verified, and how
- Reran only the cancelled job through the REST API (`rerun-failed-jobs`). It passed: the first boot stalled again for about 11 minutes, the existing 20 minute watchdog in the step booted again, demo.sh finished, and the Listen check logged "Asking for speech and microphone permission" then "Starting recognition, on device: true" 8 seconds later, `test exit 0`. The whole Xcode 27 run is now success. No screens changed, so no screenshots were reviewed again.

### Next
- If the iOS 26.2 first boot keeps stalling, lower the watchdog from 20 to 12 minutes so the retry starts sooner. TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-13, build run 6 (17:55 to about 18:05 Central): check only, main green

Main (88f5b6d, docs only) is green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43518255288 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43518255441. Every item in PLAN.md is checked, so this run changed no code.

### Verified, and how
- Run conclusions via `gh api`. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; no unchecked PLAN.md items. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-16, build run 1 (07:55 to about 08:50 Central): Xcode 27 red after a runner image update, fixed, main green

Main started green (fb068a1). CI had not run since Friday, so my docs commit cc04b09 doubled as a check, and it found a problem: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43880616301 was green, but Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43880616336 went red. The xcode-27 runner image moved from 20261104 to 20261112, and its `Xcode_27.3.app` is build 27C5020n, a pre-release (Apple's pre-release build numbers end in a lowercase letter) not named beta, so `ci_select_xcode.sh 27` chose it over 27.2. On it both demo.sh jobs were cancelled mid step (one while installing and launching, one while building) and the UI test `testSetupTextSizeStep` failed: "Failed to synthesize event: Neither element nor any descendant has keyboard focus" on the Name field. My reading: Xcode 27.3 pre-release trouble, not a Selvo bug. Emily's Mac gets a release from the Mac App Store, so CI should test a release.

### Changed
- d0f7881 `ci:` `scripts/ci_select_xcode.sh` skips any Xcode whose build number ends in a lowercase letter, as well as those named beta. It falls back to the newest of that major version if no release is found. Selvo itself and `scripts/demo.sh` are unchanged.

### Verified, and how
- d0f7881 green on every job: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43885833264 (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43885832501 (demo.sh on iOS 27 and on iOS 26.2 with Listen, all tests on iOS 27). The job logs show Xcode 27.2, build 27B52, selected again. No screens changed, so no screenshots were reviewed again. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; no unchecked PLAN.md items.

### Next
- When Xcode 27.3 ships as a release (a build number with no trailing letter), CI will pick it up by itself; if `testSetupTextSizeStep` then fails to type into Name again, make that test tap the field and wait for keyboard focus before typing. TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback). If your Mac offers a Software Update to Xcode 27.3 beta, stay on the release; demo.sh is proven on 16, 26 and 27.2.

## 2026-11-16, build run 2 (09:55 to about 12:45 Central): flaky Name field typing fixed; iOS 26.2 demo job keeps being cancelled by the runner

My check-only docs commit 8b3593c turned up a red Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43901835756: "Build and test (Xcode 27, iOS 27 Simulator)" failed `testSetupTextSizeStep` with "Neither element nor any descendant has keyboard focus" on the Name field, this time on Xcode 27.2 build 27B52, a release. So run 1's reading (only the 27.3 pre-release does this) was wrong: it is a timing flake in the test. One more test there timed out launching Selvo (`testSupporterMovesTileLater`), which I read as a slow runner. CI on macos-15 was green.

### Changed
- ec3f68d `test:` new `SelvoUITests/XCUIElement+Typing.swift` with `tapAndType`: taps the field, waits up to 5 seconds for keyboard focus, taps again up to three times, then types. `testSetupTextSizeStep` and `testSetupTogetherFinishesAtHome` use it. Selvo itself and `scripts/demo.sh` are unchanged.

### Verified, and how
- ec3f68d: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43909034164 green on every job (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots). Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43909034082: "Build and test (Xcode 27, iOS 27 Simulator)" passed three times (15 UI tests, 0 failures each time) and "scripts/demo.sh (Xcode 27)" passed three times.
- Not green: "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)" was cancelled in all three attempts (first run plus two reruns through `rerun-failed-jobs`). Each time the demo step stopped with "The operation was canceled" 6 to 12 minutes in (while booting the iOS 26.2 Simulator, or just after "Building Selvo"), far inside the step's 50 minute and job's 95 minute limits, with no newer push and no concurrency cancel (that group has `cancel-in-progress: false`). The `if: always()` Listen step then ran, as it does after a job cancel. Same symptom as Nov 13 run 5 and cc04b09 this morning, on runner image xcode-27-arm64 20261112.0361. My reading: the runner is cancelling the job, not a Selvo bug. This morning on the same image (d0f7881, 3dd9e6f) the job passed. No screens changed, so no screenshots were reviewed again.

### Next
- First job next run: rerun the iOS 26.2 job once. If it is cancelled again, read the full job log for what happens just before the cancel (disk space, the 26.2 runtime vanishing again, memory), and consider a `df -h` and `xcrun simctl list runtimes` line before and after the boot. If it cannot be made reliable, move that job to `workflow_dispatch` only and note it here; `scripts/demo.sh` stays proven on Xcode 16, 26 and 27.
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-16, build run 3 (11:55 to about 13:25 Central): Xcode 27 iOS 26.2 job cancelled by the runner twice, rerun green

Main started at ec3f68d, a `test:` commit from a run around 10:30 that left no PROGRESS entry. Reading the CI history: Xcode 27 for 8b3593c https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43901835756 went red because `testSetupTextSizeStep` hit "Neither element nor any descendant has keyboard focus" on Xcode 27.2 (the release, so not only the 27.3 pre-release), and ec3f68d fixed it by tapping the Name field and waiting for keyboard focus before typing (`SelvoUITests/XCUIElement+Typing.swift`). No code changed in this run.

For ec3f68d, CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43909034164 was green and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43909034082 had both demo.sh (Xcode 27) and Build and test (iOS 27, the fixed test included) green. The job "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)" was cancelled from outside the job ("The operation was canceled"), 16 minutes in, right after the iOS 26.2 Simulator finished an 11 minute first boot. The same happened to 8b3593c's job (14 minutes in, mid boot) and on Nov 13. No newer push and no concurrency cancel explain it, and our 20 minute watchdog never fired, so my reading is a runner side cancel during slow iOS 26.2 boots on the xcode-27 image, not a Selvo bug. A boot watchdog shorter than 11 minutes would not help, because good first boots today took 7 to 11 minutes.

### Verified, and how
- Reran only that job via the REST API (after its stuck "Complete job" step was cancelled). It passed: boot about 8 minutes, demo.sh finished on iOS 26.2, the Listen check retried once after a test runner hiccup and logged "Starting recognition, on device: true", `test exit 0`. The Xcode 27 run is now success, so every job on main is green, including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26 and on Xcode 27. No screens changed, so no screenshots were reviewed again. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; no unchecked PLAN.md items.

### Next
- If the iOS 26.2 job is cancelled from outside again, rerun it; if it happens on most pushes, consider moving that job to run only on workflow_dispatch and a daily schedule so main is not marked red by the runner. TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-16, build run 4 (13:55 to about 16:30 Central): iOS 26.2 job taken off push after more runner cancels and a hung Simulator

Main started at 00843dc with CI green. Xcode 27 for 4cedf17 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43930463437 and for 00843dc https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43938484709 both ended cancelled: "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)" was again cancelled from outside 10 to 13 minutes into the demo step, just after the iOS 26.2 first boot, while demo.sh on Xcode 27 and Build and test on iOS 27 passed. No agent session cancelled the 00843dc one (this run was the only one going and did not), so run 3's reading stands: the runner, not Selvo. Since Nov 13 the job was cancelled on the first try for cc04b09, 8b3593c, ec3f68d (twice), 4cedf17 and 00843dc.

### Changed
- 4e833aa `ci:` in `demo-xcode27.yml` the iOS 26.2 job now runs only on a weekday schedule (10:17 UTC, 04:17 Central in winter) and by hand (workflow_dispatch), not on push; its screenshot publish step now runs for any run on main. My reading of run 3's note "if it happens on most pushes": it did, so I took that step. `scripts/demo.sh` on Xcode 16, 26 and 27 and every Xcode 27 test still run on every push. Selvo itself is unchanged.

### Verified, and how
- 4e833aa: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43949534132 green on every job (including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26). Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43949534010: my workflow_dispatch replaced it while it was waiting (same concurrency group), so I reran it; the rerun is green, with demo.sh (Xcode 27) and Build and test (iOS 27) passed and the iOS 26.2 job skipped as intended.
- The dispatch run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43949604512 (same commit) ran the iOS 26.2 job: not cancelled this time, but the iOS 26.2 Simulator hung. Boot took 9.5 minutes, Selvo built in 75 seconds, then `simctl bootstatus` before install never returned; the 20 minute watchdog fired, the second try hung too, the step hit its 50 minute limit and Listen its 30 minute limit. The other two jobs passed. So the iOS 26.2 runtime on the xcode-27 runner image 20261112 is unhealthy right now; nothing points at Selvo. No screens changed, so no screenshots were reviewed again. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no unchecked PLAN.md items.

### Next
- Check the weekday morning scheduled run of "Xcode 27 demo and tests". If the iOS 26.2 job keeps hanging or being cancelled after the next runner image update, consider stopping the schedule too and noting in DEMO.md that the iOS 26.2 path was last proven Nov 16 (ec3f68d rerun). Avoid dispatching that workflow while a push run waits: the newer run replaces the waiting one.
- TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-16, build run 5 (15:55 to about 17:20 Central): iOS 26.2 job rerun green; main green on every job

This run overlapped run 4's last half hour (run 4 pushed eac3ea9 and 2ef4bdf while I was waiting on CI); I made no code or workflow changes, so there was nothing to merge.

### Verified, and how
- Run 4's dispatch run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43949604512 (4e833aa) had the iOS 26.2 job red after `simctl bootstatus` hung. I reran only the failed job through `rerun-failed-jobs`. Attempt 2 passed in 21 minutes: the log shows "Using the iOS 26.2 Simulator", "Starting recognition, on device: true" and `test exit 0`. The run is now success. So the hang was the runner, not Selvo, and the iOS 26.2 demo path is proven again today.
- 2ef4bdf (head of main): CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43970446650 green on every job, including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, the Xcode 26 TestFlight SDK build, and Build, test, screenshots. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43970446626 green (demo.sh on Xcode 27, Build and test on iOS 27; the iOS 26.2 job skipped on push as run 4 intended).
- No screens changed, so no screenshots were reviewed again. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; no unchecked PLAN.md items.

### Next
- Check tomorrow's weekday scheduled run of "Xcode 27 demo and tests" (iOS 26.2 job). If it fails, rerun the failed job once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).
- Addendum: 2ef4bdf `ci:` fixed the schedule comment (10:17 UTC is 04:17 Central in winter). CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43970446650 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43970446626 are green (iOS 26.2 job skipped on push as intended). This PROGRESS commit is docs only; the next run checks its CI.

## 2026-11-16, build run 6 (17:55 to about 18:40 Central): flaky setup audit test steadied; main green on every job

Main started at c11e52d. CI was green, but Xcode 27 for 6ea79bd https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43977198758 was red: "Build and test (Xcode 27, iOS 27 Simulator)" failed `testSetupTextSizeStep` twice in one job, first with "Failed to terminate com.emilykenney.selvo" (the test terminated and relaunched Selvo after setUp had launched it), then on the UI test retry with "Text field never took keyboard focus" from `tapAndType`. My reading: a slow Simulator flake in the test, not a Selvo bug (the same job logged slow image and pipeline loads). The c11e52d Xcode 27 run passed the same test.

### Changed
- 2ca370a `test:` `testSetupTextSizeStep` launches once with no demo profile from setUp (keyed on the test name) instead of terminate and relaunch; `tapAndType` waits for the field to be hittable before each tap and up to 10 seconds for keyboard focus, four tries. Selvo itself and `scripts/demo.sh` are unchanged.

### Verified, and how
- 2ca370a: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43983647653 green on every job, including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43983647563 green: demo.sh (Xcode 27) passed, Build and test ran 15 UI tests with 0 failures (iOS 26.2 job skipped on push as intended). c11e52d's Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43977226740 also green. No screens changed, so no screenshots were reviewed again (artifact blob downloads returned 403 from this sandbox anyway). `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no unchecked PLAN.md items.

### Next
- Check the weekday scheduled run of "Xcode 27 demo and tests" (iOS 26.2 job); if it fails, rerun the failed job once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-17, build run 1 (07:55 to about 09:30 Central): iOS 26.2 job checked by hand; cancelled once, rerun green; main green

Main started at 682e5f1 with CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43989336705 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/43989336629 green on every job. No code or workflow changes in this run.

### Verified, and how
- The weekday schedule (10:17 UTC) for "Xcode 27 demo and tests" had not fired by 13:55 UTC: the runs API lists no `schedule` runs for this repo at all. My reading: GitHub has not started the new schedule yet (it can skip or delay scheduled runs); nothing to fix in the workflow. To check the iOS 26.2 path anyway, I started it by hand (workflow_dispatch) on 682e5f1: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44097650989.
- First attempt: demo.sh (Xcode 27) and Build and test (iOS 27) passed. The iOS 26.2 job was again cancelled from outside ("The operation was canceled") 11 minutes into the iOS 26.2 first boot, the same symptom as Nov 13 to 16; its `always()` Listen step still passed on iOS 26.2 ("Starting recognition, on device: true", `test exit 0`).
- Reran only that job (`rerun-failed-jobs`), as the last run's note said. Attempt 2 passed: demo.sh picked "Using the iOS 26.2 Simulator", Listen logged "Starting recognition, on device: true" and `test exit 0`. The run is now success, so `scripts/demo.sh` is proven today on Xcode 27 with both iOS 26.2 and iOS 27.
- No screens changed, so no screenshots were reviewed again. `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`; no open issues; no unchecked PLAN.md items.

### Next
- Check whether the weekday schedule ever fires (runs API `event=schedule`). If it still has not by Friday, leave it; the job stays runnable by hand. If the iOS 26.2 job fails, rerun the failed job once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets (`docs/TESTFLIGHT.md`). Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-17, build run 2 (09:55 to about 10:05 Central): main green on every job; no changes

Main started at 1d9e31e. No code or workflow changes in this run.

### Verified, and how
- 1d9e31e: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44114143115 green on every job, including `scripts/demo.sh` on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44114143202 green: demo.sh (Xcode 27) and Build and test (iOS 27) passed; the iOS 26.2 job skipped on push as intended.
- The runs API still lists no `schedule` runs; left as is (the iOS 26.2 job was proven by hand this morning). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Same as run 1: watch for a `schedule` run; rerun a failed iOS 26.2 job once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-17, build run 3 (11:55 to about 12:05 Central): main green on every job; no changes

Main started at cbc20bc. No code or workflow changes in this run.

### Verified, and how
- cbc20bc: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44120495754 green on every job, including `scripts/demo.sh` on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44120495382 green (iOS 26.2 job skipped on push as intended).
- The runs API still lists no `schedule` runs; left as is. No open issues, no unchecked PLAN.md items. No screens changed, so no screenshots were reviewed again.

### Next
- Same as run 2: watch for a `schedule` run; rerun a failed iOS 26.2 job once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-17, build run 4 (13:55 to about 15:15 Central): first weekday schedule fired; two flakes rerun green; main green on every job

Main started at d960009. No code or workflow changes in this run.

### Verified, and how
- The weekday schedule fired for the first time: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44155708578. Attempt 1 failed in "Add the iOS 26.2 Simulator": `xcodebuild -downloadPlatform iOS -buildVersion 26.2` timed out fetching Apple's runtime catalog (MobileAsset error 53). My reading: an Apple download hiccup, not Selvo. Reran the failed job once; attempt 2 passed: demo.sh logged "Using the iOS 26.2 Simulator", Listen logged "Starting recognition, on device: true" and `test exit 0`. The run is now success.
- The push run of "Xcode 27 demo and tests" for d960009 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44142386935 had "Build and test (iOS 27)" cancelled from outside 12 minutes into the step (no log survived). The same job passed on the same commit in the scheduled run. Reran it once; it passed, so that run is now success too. CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44142386875 green, including `scripts/demo.sh` on macos-15.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- If the scheduled iOS 26.2 job fails again at the Simulator download, rerun once before changing anything; if it fails that way on two days in a row, consider a retry loop around the download step. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-17, build run 5 (15:55 to about 16:05 Central): main green on every job; no changes

Main started at 56ee7cf. No code or workflow changes in this run.

### Verified, and how
- 56ee7cf: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44177348924 green on every job, including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44177348998 green: demo.sh (Xcode 27) and Build and test (iOS 27) passed; the iOS 26.2 job skipped on push as intended.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check tomorrow's scheduled iOS 26.2 job; if it fails at the Simulator download, rerun once; on a second day in a row, consider a retry loop around that step. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-17, build run 6 (17:55 to about 18:05 Central): main green on every job; no changes

Main started at aed251d. No code or workflow changes in this run.

### Verified, and how
- aed251d: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44185006940 green on every job, including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44185007031 green; the iOS 26.2 job skipped on push as intended.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check tomorrow's scheduled iOS 26.2 job; if it fails at the Simulator download, rerun once; on a second day in a row, consider a retry loop around that step. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-18, build run 1 (07:55 to about 08:05 Central): main green on every job; no changes

Main started at b651520. No code or workflow changes in this run.

### Verified, and how
- b651520: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44203684054 green on every job, including `scripts/demo.sh` on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44203684056 green; the iOS 26.2 job skipped on push as intended.
- Today's scheduled iOS 26.2 run has not fired yet (yesterday's fired about nine hours after its 10:17 UTC slot). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check today's scheduled iOS 26.2 job in a later run; if it fails at the Simulator download, rerun once; on a second day in a row, consider a retry loop around that step. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-18, build run 2 (09:55 to about 10:05 Central): main green on every job; no changes

Main started at bba47a8. No code or workflow changes in this run.

### Verified, and how
- bba47a8: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44319152313 green on every job, including `scripts/demo.sh` on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44319151065 green; the iOS 26.2 job skipped on push as intended.
- Today's scheduled iOS 26.2 run has not fired yet. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check today's scheduled iOS 26.2 job in a later run; if it fails at the Simulator download, rerun once; on a second day in a row, consider a retry loop around that step. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-18, build run 3 (11:55 to about 12:05 Central): main green on every job; no changes

Main started at 7fdec6a. No code or workflow changes in this run.

### Verified, and how
- 7fdec6a: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44341364357 green on every job, including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44341364478 green; the iOS 26.2 job skipped on push as intended.
- Today's scheduled iOS 26.2 run has not fired yet (yesterday's fired at 19:10 UTC). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check today's scheduled iOS 26.2 job in a later run; if it fails at the Simulator download, rerun once; on a second day in a row, consider a retry loop around that step. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-18, build run 4 (13:55 to about 14:40 Central): scheduled iOS 26.2 job cancelled, rerun green; no changes

Main started at e4e6274. No code or workflow changes in this run.

### Verified, and how
- Today's scheduled "Xcode 27 demo and tests" https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44374194258 fired at 18:51 UTC. Attempt 1: demo.sh (Xcode 27) and Build and test (iOS 27) passed; "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)" was cancelled from outside ("The operation was canceled") about 7 minutes into the iOS 26.2 first boot, the same runner side symptom recorded since Nov 13. The Simulator download step passed this time, so yesterday's download failure did not repeat. Reran the failed job once; attempt 2 passed: demo.sh logged "Using the iOS 26.2 Simulator", Listen ended with `test exit 0` and on device recognition. The run is now success.
- e4e6274: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44364117643 green on every job, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44364117636 green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- The download retry loop is not needed yet (the download failed on one day only). Keep rerunning the iOS 26.2 job once when the runner cancels it mid boot. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-18, build run 5 (15:55 to about 16:30 Central): Xcode 27 push run red on a flake, rerun green; no changes

Main started at 84d9f06 (docs only). No code or workflow changes in this run.

### Verified, and how
- 84d9f06: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44392748130 green on every job, including `scripts/demo.sh` on macos-15.
- Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44392748121 attempt 1 was red: "Build and test (Xcode 27, iOS 27 Simulator)" failed `testSetupTextSizeStep`. The log shows "AUDIT Setup text size: timed out once, auditing again", then the second audit reported five "Text clipped" issues and one "Potentially inaccessible text", all with no element attached. demo.sh (Xcode 27) passed. My reading: a slow runner flake, not a Selvo bug, because the same app code passed this test on every run earlier today and 84d9f06 changed only PROGRESS.md. Reran the failed job once; attempt 2 passed every job, and the run is now success.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- If an audit timeout followed by "Text clipped" with no element repeats, make the retry wait a few seconds and check that the setup screen is idle before the second audit. Keep rerunning the iOS 26.2 job once when the runner cancels it mid boot. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-18, build run 6 (17:55 to about 18:05 Central): main green on every job; no changes

Main started at fbd375b (docs only). No code or workflow changes in this run.

### Verified, and how
- fbd375b: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44411043706 green on every job, including `scripts/demo.sh` on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44411043760 green on the first attempt, so the run 5 audit flake did not repeat.
- Today's scheduled iOS 26.2 run is green (rerun in run 4). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Unchanged from run 5: harden the text size audit retry only if the flake repeats; rerun the iOS 26.2 job once when the runner cancels it mid boot. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-19, build run 1 (07:55 to about 08:10 Central): main green on every job; no changes

Main started at 14848f3 (docs only). No code or workflow changes in this run.

### Verified, and how
- 14848f3: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44424872303 green on every job, including `scripts/demo.sh` on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44424872339 green on the first attempt.
- Today's scheduled iOS 26.2 run has not fired yet. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Unchanged: check today's scheduled iOS 26.2 job in a later run and rerun once if the runner cancels it mid boot; harden the text size audit retry only if that flake repeats. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-19, build run 2 (09:55 to about 10:05 Central): main green on every job; no changes

Main started at 4031594 (docs only). No code or workflow changes in this run.

### Verified, and how
- 4031594: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44538478747 green on every job, including `scripts/demo.sh` on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44538478654 green on the first attempt.
- Today's scheduled iOS 26.2 run has not fired yet (it fires around 18:51 UTC). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Unchanged: check today's scheduled iOS 26.2 job in a later run and rerun once if the runner cancels it mid boot; harden the text size audit retry only if that flake repeats. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-19, build run 3 (11:55 to about 13:25 Central): Xcode 27 push run timed out on a slow runner, rerun green; no code changes

Main started at 3052665 (docs only). No code or workflow changes in this run.

### Verified, and how
- 3052665: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44560475854 and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44560475311 green on every job.
- 3433633 (this run's first PROGRESS.md commit): CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44582373970 green on every job, including `scripts/demo.sh` on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44582373799 attempt 1 was cancelled: "Build and test (Xcode 27, iOS 27 Simulator)" hit its 50 minute job timeout inside the "Build and test" step (it usually finishes in about 28 minutes); GitHub kept no log for the cancelled job. demo.sh (Xcode 27) passed. My reading: a slow or stalled runner, not a Selvo bug, because the commit changed only PROGRESS.md and the same code passed earlier today. Reran the failed job once; attempt 2 passed in about 30 minutes, and the run is now success.
- Today's scheduled iOS 26.2 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44593425357 started at 18:58 UTC and was still running when this run ended. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check scheduled run 44593425357 and rerun once if the runner cancelled it. If the Xcode 27 "Build and test" job times out again, look at which test was running (rerun with step debug logging) before raising the timeout. Harden the text size audit retry only if that flake repeats. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-19, build run 4 (13:55 to about 14:55 Central): scheduled Xcode 27 run red on the screenshot encode flake; retry made time based

Main started at eb2e87b (docs only).

### What changed
- fd8b452 `test:` `ScreenshotTests.encodePNG` now retries for up to 150 seconds, two seconds apart, instead of five fixed attempts. Tests only; no app code changed.

### Why
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44593425357 failed "Build and test (Xcode 27, iOS 27 Simulator)" in `testComponentGallery`: `00-components did not encode`. The log shows "building pipeline path_exterior took 63.257365 seconds" and ImageIO "timed out while waiting for phase 6" until then, so the five attempts (about 60 seconds in all) ran out just before the GPU pipeline was ready. Same cause as Oct 23, only slower. Both demo.sh jobs in that run, including the iOS 26.2 demo plus Listen, passed.
- The eb2e87b push run for Xcode 27 was cancelled by the concurrency group when fd8b452 landed; that is expected.

### Verified, and how
- fd8b452: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44603509476 green on every job, including `scripts/demo.sh` with Xcode 16 and 26 on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44603509424 green (build and test with screenshots, demo.sh). The pipeline built in about 1 second this time, so the longer wait was not exercised; it can only add waiting, never change a passing render.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- If `did not encode` comes back even with 150 seconds, render one small warm-up image in the test class setUp before the first snapshot. Keep rerunning the iOS 26.2 job once when the runner cancels it mid boot. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-19, build run 5 (15:55 to about 16:05 Central): main green on every job; no changes

Main started at 0517ae1 (docs only). No code or workflow changes in this run.

### Verified, and how
- 0517ae1: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44612431724 green on every job, including `scripts/demo.sh` with Xcode 16 and 26 on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44612431484 green (build and test with screenshots, demo.sh; the iOS 26.2 job runs only on the schedule).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Unchanged: watch tomorrow's scheduled Xcode 27 run; if `did not encode` returns even with the 150 second wait, add a warm-up render in setUp. Rerun the iOS 26.2 job once if the runner cancels it mid boot. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-19, build run 6 (17:55 to about 18:05 Central): main green on every job; no changes

Main started at 08b9364 (docs only). No code or workflow changes in this run.

### Verified, and how
- 08b9364: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44623781251 green on every job, including `scripts/demo.sh` on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44623781370 green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Unchanged: watch tomorrow's scheduled Xcode 27 run; if `did not encode` returns even with the 150 second wait, add a warm-up render in setUp. Rerun the iOS 26.2 job once if the runner cancels it mid boot. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-20, build run 1 (07:55 to about 08:00 Central): main green on every job; no changes

Main started at 0f5eae0 (docs only). No code or workflow changes in this run.

### Verified, and how
- 0f5eae0: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44641713988 green on every job, including `scripts/demo.sh` on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44641713922 green.
- Today's scheduled Xcode 27 and iOS 26.2 run has not fired yet. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Unchanged: watch today's scheduled Xcode 27 run; if `did not encode` returns even with the 150 second wait, add a warm-up render in setUp. Rerun the iOS 26.2 job once if the runner cancels it mid boot. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-20, build run 2 (09:55 to about 10:05 Central): main green on every job; no changes

Main started at 3429e65 (docs only). No code or workflow changes in this run.

### Verified, and how
- 3429e65: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44748728054 green on every job, including `scripts/demo.sh` on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44748728207 green.
- Today's scheduled Xcode 27 and iOS 26.2 run has not fired yet (it usually starts near 19:00 UTC). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Unchanged: watch today's scheduled Xcode 27 run; if `did not encode` returns even with the 150 second wait, add a warm-up render in setUp. Rerun the iOS 26.2 job once if the runner cancels it mid boot. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-20, build run 3 (11:55 to about 12:05 Central): main green on every job; no changes

Main started at 3342f5e (docs only). No code or workflow changes in this run.

### Verified, and how
- 3342f5e: CI and Xcode 27 runs for that commit both green on every job, including `scripts/demo.sh` on macos-15 (listed with `gh api actions/runs?branch=main`).
- Today's scheduled Xcode 27 and iOS 26.2 run has not fired yet (it usually starts near 19:00 UTC). The last scheduled failure (Nov 19, run 44593425357) predates the time based encode retry from Nov 19 run 4. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Unchanged: watch today's scheduled Xcode 27 run; if `did not encode` returns even with the 150 second wait, add a warm-up render in setUp. Rerun the iOS 26.2 job once if the runner cancels it mid boot. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-20, build run 4 (13:55 to about 14:00 Central): main green on every job; scheduled Xcode 27 run green; no changes

Main started at 0d40d13 (docs only). No code or workflow changes in this run.

### Verified, and how
- 0d40d13: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44787959708 green on every job, including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, and the Xcode 26 TestFlight SDK build.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44794388036 green on all three jobs, including the iOS 26.2 Simulator job. This is the first scheduled run since the time based encode retry (Nov 19 run 4), and `did not encode` did not return, so no warm-up render is needed.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep watching the scheduled Xcode 27 run; add a warm-up render in setUp only if `did not encode` comes back. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-20, build run 5 (15:55 to about 16:00 Central): main green on every job; no changes

Main started at 9b83999 (docs only). No code or workflow changes in this run.

### Verified, and how
- 9b83999: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44806686737 green on all five jobs, including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, and the Xcode 26 TestFlight SDK build. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44806686752 green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep watching the scheduled Xcode 27 run; add a warm-up render in setUp only if `did not encode` comes back. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-20, build run 6 (17:55 to about 18:00 Central): main green on every job; no changes

Main started at b8805c9 (docs only). No code or workflow changes in this run.

### Verified, and how
- b8805c9: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44824748169 green on every job, including `scripts/demo.sh` on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44824748322 green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep watching the scheduled Xcode 27 run; add a warm-up render in setUp only if `did not encode` comes back. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-23, build run 1 (07:55 to about 08:05 Central): main green on every job; no changes

Main started at 8a89ec1 (docs only). No code or workflow changes in this run.

### Verified, and how
- 8a89ec1: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44840399072 green on every job, including `scripts/demo.sh` on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/44840399142 green.
- No runs over the weekend (the Xcode 27 schedule is weekdays only); today's scheduled run has not fired yet. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep watching the scheduled Xcode 27 run; add a warm-up render in setUp only if `did not encode` comes back. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-23, build run 2 (09:55 to about 10:00 Central): main green on every job; no changes

Main started at 1bebcb5 (docs only). No code or workflow changes in this run.

### Verified, and how
- 1bebcb5: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45188877954 green on every job, including `scripts/demo.sh` on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45188878075 green.
- Today's scheduled Xcode 27 run has not fired yet. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep watching the scheduled Xcode 27 run; add a warm-up render in setUp only if `did not encode` comes back. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-23, build run 3 (11:55 to about 12:00 Central): main green on every job; no changes

Main started at 45615a3 (docs only). No code or workflow changes in this run.

### Verified, and how
- 45615a3: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45210760318 green on all five jobs, including `scripts/demo.sh` on macos-15 with Xcode 16 and Xcode 26, and the Xcode 26 TestFlight SDK build. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45210760229 green.
- Today's scheduled Xcode 27 run has not fired yet. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep watching the scheduled Xcode 27 run; add a warm-up render in setUp only if `did not encode` comes back. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-23, build run 4 (13:55 to about 14:05 Central): main green on every job; no changes

Main started at fdd6905 (docs only). No code or workflow changes in this run.

### Verified, and how
- fdd6905: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45233027483 green, including `scripts/demo.sh` on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45233027502 green.
- Today's scheduled Xcode 27 run (cron 10:17 UTC) still has not fired; the last scheduled run was Nov 20 and green. GitHub sometimes skips scheduled runs, and the push-triggered Xcode 27 runs cover the same jobs, so no change made. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep watching the scheduled Xcode 27 run; add a warm-up render in setUp only if `did not encode` comes back. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-23, build run 5 (15:55 to about 16:00 Central): main green on every job; no changes

Main started at a38022a (docs only). No code or workflow changes in this run.

### Verified, and how
- a38022a: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45254147113 green, including `scripts/demo.sh` on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45254147405 green.
- Today's scheduled Xcode 27 run still has not fired (last scheduled run Nov 20, green); push-triggered Xcode 27 runs cover the same jobs. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep watching the scheduled Xcode 27 run. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-23, build run 6 (17:55 to about 18:00 Central): main green on every job; no changes

Main started at 69f895a (docs only). No code or workflow changes in this run.

### Verified, and how
- 69f895a: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45274654025 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45274653976 green.
- Today's scheduled Xcode 27 run fired at 22:02 UTC and is green: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45275645362. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-24, build run 1 (07:55 to about 08:00 Central): main green on every job; no changes

Main started at 09cd264 (docs only). No code or workflow changes in this run.

### Verified, and how
- 09cd264: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45292952599 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45292952602 green. Last scheduled Xcode 27 run (Nov 23) green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-24, build run 2 (09:55 to about 10:00 Central): main green on every job; no changes

Main started at bdd4725 (docs only). No code or workflow changes in this run.

### Verified, and how
- bdd4725: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45408672465 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45408672558 green. Last scheduled Xcode 27 run (Nov 23) green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-24, build run 3 (11:55 to about 12:00 Central): main green on every job; no changes

Main started at 1a03899 (docs only). No code or workflow changes in this run.

### Verified, and how
- 1a03899: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45431226688 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45431226967 green. Last scheduled Xcode 27 run (Nov 23) green; today's has not fired yet.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-24, build run 4 (13:55 to about 14:00 Central): main green on every job; no changes

Main started at 626a6c4 (docs only). No code or workflow changes in this run.

### Verified, and how
- 626a6c4: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45454000966 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45454001234 green. Last scheduled Xcode 27 run (Nov 23) green; today's has not fired yet.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-24, build run 5 (15:55 to about 16:00 Central): main green on every job; no changes

Main started at c500616 (docs only). No code or workflow changes in this run.

### Verified, and how
- c500616: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45475412824 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45475412976 green. Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45483125723 green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-24, build run 6 (17:55 to about 18:00 Central): main green on every job; no changes

Main started at df866a7 (docs only). No code or workflow changes in this run.

### Verified, and how
- df866a7: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45496063754 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45496063961 green. Today's scheduled Xcode 27 run green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-25, build run 1 (07:55 to about 08:00 Central): main green on every job; no changes

Main started at 6742e42 (docs only). No code or workflow changes in this run.

### Verified, and how
- 6742e42: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45514116309 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45514116283 green. Last scheduled Xcode 27 run (Nov 24) green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-25, build run 2 (09:55 to about 10:00 Central): main green on every job; no changes

Main started at c74ee27 (docs only). No code or workflow changes in this run.

### Verified, and how
- c74ee27: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45628610464 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45628610660 green. Last scheduled Xcode 27 run (Nov 24) green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-25, build run 3 (11:55 to about 12:00 Central): main green on every job; no changes

Main started at 9f8daf2 (docs only). No code or workflow changes in this run.

### Verified, and how
- 9f8daf2: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45649830690 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45649830636 green. Last scheduled Xcode 27 run (Nov 24) green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-25, build run 4 (13:55 to about 14:00 Central): main green on every job; no changes

Main started at 294b92b (docs only). No code or workflow changes in this run.

### Verified, and how
- 294b92b: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45669921537 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45669921542 green. Last scheduled Xcode 27 run (Nov 24) green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-25, build run 5 (15:55 to about 16:00 Central): main green on every job; no changes

Main started at 42bb15a (docs only). No code or workflow changes in this run.

### Verified, and how
- 42bb15a: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45690069583 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45690069524 green. Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45690067060 green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-25, build run 6 (17:55 to about 18:00 Central): main green on every job; no changes

Main started at b3b0a48 (docs only). No code or workflow changes in this run.

### Verified, and how
- b3b0a48: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45708835208 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45708835256 green. Today's scheduled Xcode 27 run green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-26, build run 1 (07:55 to about 08:00 Central): main green on every job; no changes

Main started at c0111af (docs only). No code or workflow changes in this run.

### Verified, and how
- c0111af: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45725032299 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45725032401 green. Last scheduled Xcode 27 run (Nov 25) green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-26, build run 2 (09:55 to about 10:00 Central): main green on every job; no changes

Main started at ef715d6 (docs only). No code or workflow changes in this run.

### Verified, and how
- ef715d6: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45834040151 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45834040268 green. Last scheduled Xcode 27 run (Nov 25) green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-26, build run 3 (11:55 to about 12:00 Central): main green on every job; no changes

Main started at 6456d70 (docs only). No code or workflow changes in this run.

### Verified, and how
- 6456d70: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45854021867 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45854021972 green. Last scheduled Xcode 27 run (Nov 25) green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-26, build run 4 (13:55 to about 15:05 Central): main green; scheduled iOS 26.2 job cancelled by the runner twice

Main started at 0d8e917 (docs only). No code or workflow changes in this run.

### Verified, and how
- 0d8e917: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45871837224 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45871837193 green.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45884937030: `scripts/demo.sh (Xcode 27)` and `Build and test (Xcode 27, iOS 27 Simulator)` green. The iOS 26.2 job was cancelled from outside ("The operation was canceled") during the iOS 26.2 first boot, about 10 minutes in, with no timeout and no Selvo error. This is the runner cancellation already recorded from Nov 13 to Nov 16. I reran it once as earlier runs say; the rerun was cancelled the same way at the same step (boot), though its Listen step then passed on that Simulator. I took this as the known runner flake, not a Selvo or demo bug, and did not rerun a third time.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Watch tomorrow's scheduled Xcode 27 run. If the iOS 26.2 job is cancelled during boot again, run it by hand (workflow_dispatch) at a quieter hour before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-26, build run 5 (15:55 to about 16:00 Central): main green on every job; no changes

Main started at 7f3dd04 (docs only). No code or workflow changes in this run.

### Verified, and how
- 7f3dd04: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45895038462 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45895038831 green, so the Xcode 27 demo and both Simulator test jobs pass on the current main. The scheduled run cancelled earlier today (runner cancellation during iOS 26.2 boot) is recorded in run 4.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Watch tomorrow's scheduled Xcode 27 run; if the iOS 26.2 job is cancelled during boot again, run it by hand at a quieter hour before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-26, build run 6 (17:55 to about 18:00 Central): main green on every job; no changes

Main started at e7e7404 (docs only). No code or workflow changes in this run.

### Verified, and how
- e7e7404: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45901429652 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45901429645 green (the iOS 26.2 job runs only on schedule, so it was skipped).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Watch tomorrow's scheduled Xcode 27 run; if the iOS 26.2 job is cancelled during boot again, run it by hand at a quieter hour before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-27, build run 1 (07:55 to about 08:50 Central): main was red on an audit timeout; fixed, green on every job

Main started at 92a8ef0 (docs only) with both workflows red: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45913834862 ("Build, test, screenshots": `AccessibilityAuditUITests` testHelp and testHome) and Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/45913834897 (testSetupTextSizeStep). Every failure was "Audit failed to complete in time" (code -56) twice in a row, so the single retry did not save it. The commit touched no code; every other test and all three `scripts/demo.sh` jobs passed. This is the second double timeout after Nov 11, which the Nov 11 entry said should get another retry.

### Changed
- 9f3f1aa `test:` `AccessibilityAuditUITests.audit` now tries the audit up to three times when it times out, with a two second pause between tries. A third timeout still fails, and a real audit finding still fails on the first try. Test code only; no app or workflow change.

### Verified, and how
- 9f3f1aa: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46011555385 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46011555371 green, including `scripts/demo.sh (Xcode 27)` (the iOS 26.2 job runs only on schedule, so it was skipped). No audit needed a retry this time. Job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.
- Today's scheduled Xcode 27 run had not fired by the end of this run.

### Next
- Check today's scheduled Xcode 27 run; if the iOS 26.2 job is cancelled during boot again, run it by hand at a quieter hour before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-27, build run 2 (09:55 to about 10:00 Central): main green on every job; no changes

Main started at 2c65ded (docs only). No code or workflow changes in this run.

### Verified, and how
- 2c65ded: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46015772503 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46015772512 green. Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run has not fired yet (recent ones start between 19:30 and 20:40 UTC).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check today's scheduled Xcode 27 run in a later run; if the iOS 26.2 job is cancelled during boot again, run it by hand at a quieter hour before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-27, build run 3 (11:55 to about 12:00 Central): main green on every job; no changes

Main started at deffce2 (docs only). No code or workflow changes in this run.

### Verified, and how
- deffce2: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46029324013 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46029323938 green (the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run has not fired yet (recent ones start between 19:30 and 20:40 UTC).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check today's scheduled Xcode 27 run in a later run; if the iOS 26.2 job is cancelled during boot again, run it by hand at a quieter hour before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-27, build run 4 (13:55 to about 15:15 Central): main green; scheduled iOS 26.2 job cancelled again, passed when run by hand

Main started at 6a71036 (docs only). No code or workflow changes in this run.

### Verified, and how
- 6a71036: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46045679426 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46045679454 green.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46056862953 (started 19:27 UTC, about nine hours after its 10:17 UTC cron): `scripts/demo.sh (Xcode 27)` and `Build and test (Xcode 27, iOS 27 Simulator)` green. The iOS 26.2 job was cancelled from outside ("The operation was canceled") about 11 minutes in, just after the iOS 26.2 first boot finished and as the build began, with no timeout and no Selvo error. Same runner cancellation as Nov 26 and Nov 13 to Nov 16.
- As run 3 said, I ran the workflow by hand (workflow_dispatch) before changing anything: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46060123703. Its first attempt lost the runner during the demo step ("The hosted runner lost communication with the server", no log kept), the runner loss already seen Nov 3 and Nov 4. I reran the failed job once and attempt 2 was green on every step: `scripts/demo.sh` picked the iOS 26.2 Simulator and Listen passed on it. All three Xcode 27 jobs are green on 6a71036. Job and step conclusions via `gh api`.
- Reading: both failures are runner infrastructure, not Selvo or the demo script, so no workflow change. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Watch Monday's scheduled Xcode 27 run (the cron is weekdays only). If the iOS 26.2 job is cancelled or loses its runner again, run it by hand once and rerun failed jobs once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-27, build run 5 (15:55 to about 16:00 Central): main green on every job; no changes

Main started at e439a31 (docs only). No code or workflow changes in this run.

### Verified, and how
- e439a31: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46069175288 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46069175224 green, including `scripts/demo.sh (Xcode 27)` (the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Watch Monday's scheduled Xcode 27 run. If the iOS 26.2 job is cancelled or loses its runner again, run it by hand once and rerun failed jobs once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-27, build run 6 (17:55 to about 18:00 Central): main green on every job; no changes

Main started at 61679fb (docs only). No code or workflow changes in this run.

### Verified, and how
- 61679fb: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46073423533 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46073423552 green, including `scripts/demo.sh (Xcode 27)` (the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Watch Monday's scheduled Xcode 27 run. If the iOS 26.2 job is cancelled or loses its runner again, run it by hand once and rerun failed jobs once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-30, build run 1 (07:55 to about 08:00 Central): main green on every job; no changes

Main started at 8f5d5e8 (docs only). No code or workflow changes in this run.

### Verified, and how
- 8f5d5e8: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46085197668 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46085197678 green, including `scripts/demo.sh (Xcode 27)` (the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run has not fired yet (recent ones start between 19:30 and 20:40 UTC).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check today's scheduled Xcode 27 run in a later run. If the iOS 26.2 job is cancelled or loses its runner again, run it by hand once and rerun failed jobs once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-30, build run 2 (09:55 to about 10:00 Central): main green on every job; no changes

Main started at 055780e (docs only). No code or workflow changes in this run.

### Verified, and how
- 055780e: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46433577868 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46433578056 green, including `scripts/demo.sh (Xcode 27)` (the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run has not fired yet (recent ones start between 19:30 and 20:40 UTC).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check today's scheduled Xcode 27 run in a later run. If the iOS 26.2 job is cancelled or loses its runner again, run it by hand once and rerun failed jobs once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-30, build run 3 (11:55 to about 12:00 Central): main green on every job; no changes

Main started at 1c83a5f (docs only). No code or workflow changes in this run.

### Verified, and how
- 1c83a5f: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46456095127 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46456095085 green, including `scripts/demo.sh (Xcode 27)` (the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run has not fired yet (recent ones start between 19:30 and 20:40 UTC).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check today's scheduled Xcode 27 run in a later run. If the iOS 26.2 job is cancelled or loses its runner again, run it by hand once and rerun failed jobs once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-30, build run 4 (13:55 to about 14:00 Central): main green on every job; no changes

Main started at 7b7f614 (docs only). No code or workflow changes in this run.

### Verified, and how
- 7b7f614: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46478736225 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46478735894 green, including `scripts/demo.sh (Xcode 27)` (the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run has not fired yet (recent ones start between 19:30 and 20:40 UTC).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check today's scheduled Xcode 27 run in the next run. If the iOS 26.2 job is cancelled or loses its runner again, run it by hand once and rerun failed jobs once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-30, build run 5 (15:55 to about 16:40 Central): main green on every job; iOS 26.2 job green when run by hand

Main started at 7e0e816 (docs only). No code or workflow changes in this run.

### Verified, and how
- 7e0e816: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46500711614 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46500711662 green, including `scripts/demo.sh (Xcode 27)`. Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run never fired (no schedule event run for Nov 30 by 21:55 UTC; the Nov 26 and Nov 27 scheduled runs were cancelled). Reading taken: treat a missing scheduled run like a cancelled one and run it by hand once. Dispatched https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46521825929 on main: all three jobs green, including `scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)` and `scripts/demo.sh (Xcode 27)`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Watch tomorrow's scheduled Xcode 27 run. If it is cancelled, loses its runner, or does not fire, run it by hand once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-11-30, build run 6 (17:55 to about 18:00 Central): main green on every job, including today's scheduled iOS 26.2 job; no changes

Main started at 591899a (docs only). No code or workflow changes in this run.

### Verified, and how
- 591899a: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46528685628 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46528685878 green, including `scripts/demo.sh (Xcode 27)`. Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run did fire, late (23:23 UTC): https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46536237962 green on all three jobs, including `scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)`. Reading taken: the schedule is late, not broken, so a missing run before about 00:00 UTC is not yet a reason to dispatch by hand.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Watch tomorrow's scheduled Xcode 27 run. If it is cancelled or loses its runner, run it by hand once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-01, build run 1 (07:55 to about 08:00 Central): main green on every job; no changes

Main started at 711bcbc (docs only). No code or workflow changes in this run.

### Verified, and how
- 711bcbc: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46540930523 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46540930455 green, including `scripts/demo.sh (Xcode 27)` (the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run has not fired yet (recent ones start between 19:30 and 23:30 UTC).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check today's scheduled Xcode 27 run in a later run. If it is cancelled or loses its runner, run it by hand once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-01, build run 2 (09:55 to about 10:00 Central): main green on every job; no changes

Main started at 040c56c (docs only). No code or workflow changes in this run.

### Verified, and how
- 040c56c: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46661646769 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46661646729 green, including `scripts/demo.sh (Xcode 27)` (the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run has not fired yet (recent ones start between 19:30 and 23:30 UTC).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check today's scheduled Xcode 27 run in a later run. If it is cancelled or loses its runner, run it by hand once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-01, build run 3 (11:55 to about 12:00 Central): main green on every job; no changes

Main started at 2427395 (docs only). No code or workflow changes in this run.

### Verified, and how
- 2427395: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46685057768 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46685057691 green, including `scripts/demo.sh (Xcode 27)` (the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run has not fired yet (recent ones start between 19:30 and 23:30 UTC).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check today's scheduled Xcode 27 run in a later run. If it is cancelled or loses its runner, run it by hand once before changing anything. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-01, build run 4 (13:55 to about 14:30 Central): Xcode 27 test job hit a Simulator install flake; green on rerun; no changes

Main started at 096197c (docs only). No code or workflow changes in this run.

### Verified, and how
- 096197c: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46708930273 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15.
- Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46708930122 attempt 1: `scripts/demo.sh (Xcode 27)` green; `Build and test (Xcode 27, iOS 27 Simulator)` red because the Simulator reported the app and the UI test runner as "unknown to FrontBoard" (install did not land; no test ran, nothing compiled differently). Reading taken: runner flake on a docs-only commit, so rerun failed jobs once before changing anything. Attempt 2: the test job is green. Job conclusions and logs via `gh api`.
- Today's scheduled Xcode 27 run has not fired yet (recent ones start between 19:30 and 23:30 UTC).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- If the FrontBoard install flake comes back on the Xcode 27 test job more than once in a week, add an install retry or a Simulator erase before testing in that job. Check today's scheduled Xcode 27 run in a later run. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-01, build run 5 (15:55 to about 16:00 Central): main green on every job; no changes

Main started at 1074dee (docs only). No code or workflow changes in this run.

### Verified, and how
- 1074dee: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46737467635 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46737467561 green on the first attempt, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (no FrontBoard flake this time; the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run had not fired by 21:55 UTC. Last scheduled run (Nov 30) was green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check today's scheduled Xcode 27 run in tomorrow's first run. If the FrontBoard install flake comes back more than once in a week, add an install retry in that job. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-01, build run 6 (17:55 to about 18:00 Central): main green on every job; no changes

Main started at 4c972c5 (docs only). No code or workflow changes in this run.

### Verified, and how
- 4c972c5: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46754307322 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46754307278 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run had not fired by 23:56 UTC. Last scheduled run (Nov 30) was green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check today's scheduled Xcode 27 run in tomorrow's first run. If the FrontBoard install flake comes back more than once in a week, add an install retry in that job. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-02, build run 1 (07:55 to about 08:00 Central): main green on every job; no changes

Main started at 5ba8409 (docs only). No code or workflow changes in this run.

### Verified, and how
- 5ba8409: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46774405093 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46774405109 green.
- The scheduled Xcode 27 run fired at 07:59 UTC today: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46837203718 green on all three jobs, including `scripts/demo.sh (Xcode 27)` and the iOS 26.2 Listen job. Dec 1 had no scheduled run before this one. Job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- If the FrontBoard install flake comes back on the Xcode 27 test job more than once in a week, add an install retry in that job. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-02, build run 2 (09:55 to about 10:00 Central): main green on every job; no changes

Main started at e05b60a (docs only). No code or workflow changes in this run.

### Verified, and how
- e05b60a: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46896843822 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46896843671 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- If the FrontBoard install flake comes back on the Xcode 27 test job more than once in a week, add an install retry in that job. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-02, build run 3 (11:55 to about 12:00 Central): main green on every job; no changes

Main started at 65cfa11 (docs only). No code or workflow changes in this run.

### Verified, and how
- 65cfa11: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46920759885 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46920759926 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- If the FrontBoard install flake comes back on the Xcode 27 test job more than once in a week, add an install retry in that job. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-02, build run 4 (13:55 to about 14:00 Central): main green on every job; no changes

Main started at 9e3264f (docs only). No code or workflow changes in this run.

### Verified, and how
- 9e3264f: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46935113862 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46935113883 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- If the FrontBoard install flake comes back on the Xcode 27 test job more than once in a week, add an install retry in that job. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-02, build run 5 (15:55 to about 16:00 Central): main green on every job; no changes

Main started at 879d444 (docs only). No code or workflow changes in this run.

### Verified, and how
- 879d444: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46957615033 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46957615030 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- If the FrontBoard install flake comes back on the Xcode 27 test job more than once in a week, add an install retry in that job. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-02, build run 6 (17:55 to about 18:00 Central): main green on every job; no changes

Main started at 50b557d (docs only). No code or workflow changes in this run.

### Verified, and how
- 50b557d: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46979807058 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46979806571 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job runs only on schedule, so it was skipped). Job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- If the FrontBoard install flake comes back on the Xcode 27 test job more than once in a week, add an install retry in that job. TestFlight upload once Emily adds her Team ID and the secrets. Later runs fix only red CI or demo-blocking bugs.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-03, build run 1 (07:55 to about 11:00 Central): scheduled iOS 26.2 job red on runner problems only; no code changes

Main started at 5b2f4fd (docs only, green on every push job yesterday). No code or workflow changes in this run. My reading: the xcode-27 runners were unhealthy this morning, not a Selvo bug, because the same commit passed the same scheduled job yesterday (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46837203718) and nothing changed since.

### Verified, and how
- CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46999005782 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/46999005766 green.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47107147363: `scripts/demo.sh (Xcode 27)` and "Build and test (Xcode 27, iOS 27 Simulator)" green. "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)" red on four attempts, each for a runner reason:
  - Attempt 1: "The hosted runner lost communication with the server" during the demo step, no log kept (BlobNotFound). Seen before on Nov 3, Nov 4 and Nov 27.
  - Attempt 2: demo.sh passed on iOS 26.2 and the Listen UI test passed (`test exit 0`), but that runner's iOS 26.2 Simulator had no on-device recognizer ("Starting recognition, on device: false", then kAFAssistantErrorDomain 216), so the on-device check failed. Same as the Oct 20 note: the runner's speech assets, not Selvo.
  - Attempt 3: runner lost communication again during the demo step.
  - Attempt 4: the demo step hit its 50 minute limit, then the job hit 1h35m and was cancelled; every step on that runner was very slow (publishing took 7 minutes), and no log was kept.
- Job and step conclusions and annotations via `gh api`. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Do not rerun today's scheduled run again; the next weekday schedule (Dec 4, 10:17 UTC) will try the iOS 26.2 path on a fresh runner. If that one also fails with a Selvo error (not a runner loss or timeout), fix it first. If runner losses keep coming on most days, consider moving the iOS 26.2 job to once a week. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-03, build run 2 (09:55 to about 11:25 Central): main green on every push job; no changes

Main started at 5b2f4fd and moved to 8e255ae when run 1 pushed its notes during this run. No code or workflow changes in this run.

### Verified, and how
- Watched today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47107147363 to its end: attempt 4 of the iOS 26.2 job was cancelled at the 1h35m job limit (annotation "The job has exceeded the maximum execution time"), no log kept. I read attempt 2's log myself and agree with run 1: demo.sh printed "Using the iOS 26.2 Simulator" and passed, and Listen failed only on "on device: false" on that runner. Same runner image (xcode-27-arm64 20261123.0387.2) and iOS 26.2 runtime (23C54) as yesterday's green run, so the host, not Selvo. As run 1 said, I did not rerun it again.
- 8e255ae: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47155115735 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47155115727 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 4 scheduled Xcode 27 run (10:17 UTC). Fix first only if the iOS 26.2 job fails with a Selvo error; for runner losses, timeouts or "on device: false", note it and move on. If runner problems keep coming on most days, consider running the iOS 26.2 job weekly. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-03, build run 3 (11:55 to about 12:00 Central): main green on every push job; no changes

Main started at dd1269a (docs only). No code or workflow changes in this run.

### Verified, and how
- dd1269a: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47161110796 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47161111082 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No new scheduled run since this morning's (47107147363, covered by runs 1 and 2). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 4 scheduled Xcode 27 run (10:17 UTC). Fix first only if the iOS 26.2 job fails with a Selvo error; for runner losses, timeouts or "on device: false", note it and move on. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-03, build run 4 (13:55 to about 14:00 Central): main green on every push job; no changes

Main started at 9a9273f (docs only). No code or workflow changes in this run.

### Verified, and how
- 9a9273f: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47168046368 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47168046113 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No new scheduled run since this morning's (47107147363). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 4 scheduled Xcode 27 run (10:17 UTC). Fix first only if the iOS 26.2 job fails with a Selvo error; for runner losses, timeouts or "on device: false", note it and move on. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-03, build run 5 (15:55 to about 16:00 Central): main green on every push job; no changes

Main started at 9ba4994 (docs only). No code or workflow changes in this run.

### Verified, and how
- 9ba4994: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47190433241 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47190433445 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No new scheduled run since this morning's (47107147363). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 4 scheduled Xcode 27 run (10:17 UTC). Fix first only if the iOS 26.2 job fails with a Selvo error; for runner losses, timeouts or "on device: false", note it and move on. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-03, build run 6 (17:55 to about 18:00 Central): main green on every push job; no changes

Main started at 766642c (docs only). No code or workflow changes in this run.

### Verified, and how
- 766642c: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47211984529 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47211984378 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No new scheduled run since this morning's (47107147363). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 4 scheduled Xcode 27 run (10:17 UTC). Fix first only if the iOS 26.2 job fails with a Selvo error; for runner losses, timeouts or "on device: false", note it and move on. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-04, build run 1 (07:55 to about 08:00 Central): main green on every push job; no changes

Main started at 55ab4e3 (docs only). No code or workflow changes in this run.

### Verified, and how
- 55ab4e3: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47231788897 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47231788961 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- The Dec 4 scheduled Xcode 27 run (cron 10:17 UTC) had not started by 13:56 UTC; GitHub delays scheduled runs, so the next run checks it. Dec 3's scheduled run (47107147363) ended cancelled, as recorded by runs 1 and 2. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 4 scheduled Xcode 27 run once it appears. Fix first only if the iOS 26.2 job fails with a Selvo error; for runner losses, timeouts or cancellations, note it and move on. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-04, build run 2 (09:55 to about 10:00 Central): main green on every push job; no changes

Main started at 75484ee (docs only). No code or workflow changes in this run.

### Verified, and how
- 75484ee: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47348697859 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47348697764 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- The Dec 4 scheduled Xcode 27 run (cron 10:17 UTC) still had not started at 15:55 UTC; the latest scheduled run is still Dec 3's (47107147363, cancelled on runner time limits). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 4 scheduled Xcode 27 run once it appears. If GitHub skips it entirely today, that is GitHub's scheduler, not Selvo; note it and move on. Fix first only if the iOS 26.2 job fails with a Selvo error. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-04, build run 3 (11:55 to about 12:00 Central): main green on every push job; no changes

Main started at 44827d5 (docs only). No code or workflow changes in this run.

### Verified, and how
- 44827d5: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47370287286 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47370287453 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- The Dec 4 scheduled Xcode 27 run (cron 10:17 UTC) still had not appeared at 17:56 UTC; the latest scheduled run is still Dec 3's (47107147363, cancelled). This looks like GitHub skipping the scheduled run, not a Selvo problem. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 5 scheduled Xcode 27 run when it appears. Fix first only if the iOS 26.2 job fails with a Selvo error. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-04, build run 4 (13:55 to about 14:00 Central): main green on every push job and the scheduled run; no changes

Main started at 6b38336 (docs only). No code or workflow changes in this run.

### Verified, and how
- 6b38336: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47392344898 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47392345023 green. Job conclusions via `gh api`.
- The Dec 4 scheduled Xcode 27 run finally started at 19:02 UTC and passed on all three jobs, including the iOS 26.2 Listen job: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47404001244. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 5 scheduled Xcode 27 run when it appears. Fix first only if the iOS 26.2 job fails with a Selvo error. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-04, build run 5 (15:55 to about 16:00 Central): main green on every push job; no changes

Main started at 795f8cc (docs only). No code or workflow changes in this run.

### Verified, and how
- 795f8cc: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47413407055 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47413407030 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- The latest scheduled Xcode 27 run is still Dec 4's green run (47404001244). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 5 scheduled Xcode 27 run when it appears. Fix first only if the iOS 26.2 job fails with a Selvo error. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-04, build run 6 (17:55 to about 18:00 Central): main green on every push job; no changes

Main started at 308be18 (docs only). No code or workflow changes in this run.

### Verified, and how
- 308be18: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47433367801 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47433367594 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- The latest scheduled Xcode 27 run is still Dec 4's green run (47404001244). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 5 scheduled Xcode 27 run when it appears. Fix first only if the iOS 26.2 job fails with a Selvo error. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-07, build run 1 (07:55 to about 08:00 Central): main green on every push job; no changes

Main started at 0cffc48 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 0cffc48: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47450569535 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47450569450 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- The scheduled Xcode 27 workflow runs on weekdays only (`17 10 * * 1-5`), so no Dec 5 or Dec 6 runs is expected. The Dec 7 scheduled run had not appeared at 13:56 UTC; the latest is still Dec 4's green run (47404001244). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 7 scheduled Xcode 27 run when it appears. Fix first only if the iOS 26.2 job fails with a Selvo error. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-07, build run 2 (09:55 to about 10:00 Central): main green on every push job; no changes

Main started at 59f03fb (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 59f03fb: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47836049810 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47836049837 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- The Dec 7 scheduled Xcode 27 run had not appeared at 15:55 UTC; the latest is still Dec 4's green run (47404001244). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 7 scheduled Xcode 27 run when it appears. Fix first only if the iOS 26.2 job fails with a Selvo error. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-07, build run 3 (11:55 to about 12:00 Central): main green on every push job; no changes

Main started at ea3226c (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- ea3226c: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47860102274 green on all five jobs, including `scripts/demo.sh` (Xcode 16 and Xcode 26) on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47860102017 green, including `scripts/demo.sh (Xcode 27)` and the iOS 27 test job (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- The Dec 7 scheduled Xcode 27 run had not appeared at 17:56 UTC; the latest is still Dec 4's green run (47404001244). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 7 scheduled Xcode 27 run when it appears. Fix first only if the iOS 26.2 job fails with a Selvo error. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-07, build run 4 (13:55 to about 14:00 Central): main green on every push job; no changes

Main started at 466976d (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 466976d: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47884684459 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47884684397 green. Run conclusions via `gh api`.
- The Dec 7 scheduled Xcode 27 run had not appeared at 19:56 UTC; the latest is still Dec 4's green run (47404001244). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 7 scheduled Xcode 27 run when it appears. Fix first only if the iOS 26.2 job fails with a Selvo error. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-07, build run 5 (15:55 to about 16:00 Central): main green on every push job; no changes

Main started at 1486836 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 1486836: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47905396265 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47905396304 green. Run conclusions via `gh api`.
- The Dec 7 scheduled Xcode 27 run had not appeared at 21:57 UTC; the latest is still Dec 4's green run (47404001244). No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the next scheduled Xcode 27 run when it appears. Fix first only if the iOS 26.2 job fails with a Selvo error. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-07, build run 6 (17:55 to about 19:05 Central): scheduled Xcode 27 run hit a Simulator launch flake; green on rerun; no changes

Main started at 4a8ac2c (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features.

### Verified, and how
- 4a8ac2c: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47928781375 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47928781276 green. Run conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47948027662 attempt 1: `scripts/demo.sh (Xcode 27)` green and `scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)` green. `Build and test (Xcode 27, iOS 27 Simulator)` red: all 30 unit tests and the 3 CoreFlow UI tests passed; all five `AccessibilityAuditUITests` failed at launch ("does not have a process ID", "Failed to get background assertion", "Failed to terminate"). `scripts/ci_retry_launch_failures.sh` ran its one rerun as designed, and on that rerun `testHome` lost the app again ("Failed to terminate com.emilykenney.selvo"). Reading taken: runner flake, not Selvo (same code passed this job on five push runs today, and every failure is the Simulator failing to stop or start the app). Reran failed jobs once, as on Dec 1. Attempt 2: all three jobs green. Job conclusions and logs via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Watch the next scheduled Xcode 27 run (Dec 8). If launch failures survive the built-in retry again this week, consider an erase of the Simulator before the retry in `scripts/ci_retry_launch_failures.sh`. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-08, build run 1 (07:55 to about 08:05 Central): main green on every push job; no changes

Main started at cd2ae9e (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- cd2ae9e: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47958447599 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/47958448097 green. Run conclusions via `gh api`.
- The Dec 8 scheduled Xcode 27 run had not appeared at 13:56 UTC; the latest is Dec 7's run 47948027662, green on attempt 2. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 8 scheduled Xcode 27 run when it appears. If launch failures survive the built-in retry again, consider erasing the Simulator before the retry in `scripts/ci_retry_launch_failures.sh`. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-08, build run 2 (09:55 to about 10:00 Central): main green on every push job; no changes

Main started at a550021 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- a550021: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48075538829 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48075538997 green. Run conclusions via `gh api`.
- The Dec 8 scheduled Xcode 27 run had not appeared at 15:57 UTC; the latest is Dec 7's run 47948027662, green on attempt 2. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 8 scheduled Xcode 27 run when it appears. If launch failures survive the built-in retry again, consider erasing the Simulator before the retry in `scripts/ci_retry_launch_failures.sh`. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-08, build run 2, continued (to about 11:15 Central): Xcode 27 launch flake survived the retry again; the retry now erases the Simulator

After the docs commit above, the Xcode 27 push run on aa3c70f went red (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48099606321). CI on aa3c70f was green, including `scripts/demo.sh` on macos-15 (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48099606408). In `Build and test (Xcode 27, iOS 27 Simulator)`, 14 of 15 UI tests passed; `AccessibilityAuditUITests testSetupTextSizeStep` failed with "Timed out while launching application via Xcode", and failed the same way on the built-in rerun after a plain reboot. Second day in a row a launch failure survived the rerun, on a docs only commit, so reading taken: runner flake, not Selvo; act on the Dec 7 note.

### Changed
- `scripts/ci_retry_launch_failures.sh`: `xcrun simctl erase` between shutdown and boot, so the one rerun starts on a clean Simulator. `test-without-building` reinstalls the app, and nothing is set on the Simulator before tests, so nothing else depends on its old state. Cost: the post-failure `log show` diagnostic no longer includes the first attempt's Simulator log. Commit 40b350a.

### Verified, and how
- `bash -n` on the script; no dashes.
- 40b350a: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48107948516 green, including `scripts/demo.sh` on macos-15. Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48107948353 green, and the new path fired: `testHome` and `testHelp` in `AccessibilityAuditUITests` failed at launch ("does not have a process ID"), the rerun on the erased Simulator passed both (2 tests, 0 failures), job green. Logs via `gh api`.
- The Dec 8 scheduled Xcode 27 run had not appeared at 17:11 UTC. No screens changed, so no screenshots were reviewed again.

### Next
- Watch whether the erase keeps the Xcode 27 job green. The launch failures now show up on most Xcode 27 runs; if a rerun on an erased Simulator ever fails too, look at splitting `AccessibilityAuditUITests` into its own `xcodebuild` call. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-08, build run 3 (11:55 to about 12:05 Central): main green on every push job; no changes

Main started at 55ea4ad (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 55ea4ad: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48115152265 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48115152300 green, with all 15 UI tests and 30 unit tests passing on the first attempt (no launch failure, so the erase and rerun path did not fire). Run conclusions and job logs via `gh api`.
- The Dec 8 scheduled Xcode 27 run had not appeared at 17:57 UTC; the latest is Dec 7's run 47948027662, green on attempt 2. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 8 scheduled Xcode 27 run when it appears, and keep watching whether the erase keeps launch failures from surviving the rerun. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-08, build run 4 (13:55 to about 14:00 Central): main green on every push job; no changes

Main started at 0b2f6f2 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 0b2f6f2: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48124165936 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48124165819 green on attempt 1. Run conclusions via `gh api`.
- The Dec 8 scheduled Xcode 27 run had not appeared at 19:56 UTC; the latest is Dec 7's run 47948027662, green on attempt 2. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 8 scheduled Xcode 27 run when it appears, and keep watching whether the erase keeps launch failures from surviving the rerun. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-08, build run 5 (15:55 to about 16:00 Central): main green on every push job; no changes

Main started at 5f31201 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 5f31201: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48147855301 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48147855176 green on attempt 1. Run conclusions via `gh api`.
- The Dec 8 scheduled Xcode 27 run had not appeared at 21:55 UTC; the latest is Dec 7's run 47948027662, green on attempt 2. No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 8 scheduled Xcode 27 run when it appears, and keep watching whether the erase keeps launch failures from surviving the rerun. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-08, build run 6 (17:55 to about 18:05 Central): main green on every push job; Dec 8 scheduled Xcode 27 run green; no changes

Main started at 26a9026 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 26a9026: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48170728139 green, including `scripts/demo.sh` on macos-15. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48170728076 green. Run conclusions via `gh api`.
- The Dec 8 scheduled Xcode 27 run appeared: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48170769545, green on attempt 1.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep watching whether the Simulator erase keeps launch failures from surviving the rerun on Xcode 27. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-09, build run 1 (07:55 to about 08:00 Central): main green on every push job; no changes

Main started at 18b5db3 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 18b5db3: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48191331450 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48191331431 green on attempt 1. Run conclusions and job list via `gh api`.
- The Dec 9 scheduled Xcode 27 run has not appeared yet; the latest is Dec 8's run 48170769545, green on attempt 1.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep watching whether the Simulator erase keeps launch failures from surviving the rerun on Xcode 27. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-09, build run 2 (09:55 to about 10:00 Central): main green on every push job; no changes

Main started at 8fef22f (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 8fef22f: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48317853849 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48317853828 green on attempt 1. Run conclusions and job list via `gh api`.
- The Dec 9 scheduled Xcode 27 run has not appeared yet; the latest is Dec 8's run 48170769545, green on attempt 1.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 9 scheduled Xcode 27 run when it appears. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-09, build run 3 (11:55 to about 12:00 Central): main green on every push job; no changes

Main started at 47c9201 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 47c9201: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48342551185 green on all jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48342550891 green on attempt 1. Run conclusions and job list via `gh api`.
- The Dec 9 scheduled Xcode 27 run has not appeared yet; the latest is Dec 8's run 48170769545, green on attempt 1.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 9 scheduled Xcode 27 run when it appears. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-09, build run 4 (13:55 to about 14:00 Central): main green on every push job; no changes

Main started at ec9c598 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- ec9c598: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48367630749 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48367630678 green on attempt 1. Run conclusions and job list via `gh api`.
- The Dec 9 scheduled Xcode 27 run has not appeared yet; the latest is Dec 8's run 48170769545, green on attempt 1.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 9 scheduled Xcode 27 run when it appears. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-09, build run 5 (15:55 to about 16:00 Central): main green on every push job; no changes

Main started at c8291f8 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- c8291f8: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48391672032 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48391672351 green. Run and job conclusions via `gh api`.
- The Dec 9 scheduled Xcode 27 run has not appeared yet; the latest is Dec 8's run 48170769545, green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 9 scheduled Xcode 27 run when it appears. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-09, build run 6 (17:55 to about 18:00 Central): main green on every push job; no changes

Main started at d5281c1 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- d5281c1: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48414667055 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48414667141 green. Run and job conclusions via `gh api`.
- The Dec 9 scheduled Xcode 27 run has not appeared yet; the latest is Dec 8's run 48170769545, green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 9 scheduled Xcode 27 run when it appears. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-10, build run 1 (07:55 to about 08:40 Central): Dec 9 scheduled Xcode 27 run hit a broken iOS 26.2 runtime download; green on rerun; no changes

Main started at 3c6ce8d (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; no demo-blocking bugs.

### Verified, and how
- 3c6ce8d: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48435080643 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48435080797 green. Run and job conclusions via `gh api`.
- Dec 9 scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48443741276 attempt 1: `Build and test (Xcode 27, iOS 27 Simulator)` and `scripts/demo.sh (Xcode 27)` green. `scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)` red: `xcodebuild -downloadPlatform` reported the iOS 26.2 runtime (23C52) installed, but booting it failed with "Malformed bundle does not contain an identifier" and "Unable to locate launchd_sim" in the mounted runtime, so demo.sh never reached Selvo and the Listen step then found no iOS 26.2 Simulator. Reading taken: runner flake (the downloaded runtime mounted empty), not Selvo; the same workflow was green on push for this commit. Reran failed jobs once, as on Dec 1 and Dec 7. Attempt 2: all three jobs green. Logs via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 10 scheduled Xcode 27 run when it appears. If the iOS 26.2 runtime comes up malformed again, consider having the job retry the download once before booting. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-10, build run 2 (09:55 to about 10:00 Central): main green on every push job; no changes

Main started at 7f369f3 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 7f369f3: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48569252161 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48569252169 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- The Dec 10 scheduled Xcode 27 run has not appeared yet; the latest is Dec 9's run 48443741276, green on attempt 2.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 10 scheduled Xcode 27 run when it appears. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-10, build run 3 (11:55 to about 12:00 Central): main green on every push job; no changes

Main started at 0c2c781 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 0c2c781: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48586292255 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48586292179 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- The Dec 10 scheduled Xcode 27 run has not appeared yet; the latest is Dec 9's run 48443741276, green on attempt 2.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 10 scheduled Xcode 27 run when it appears. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-10, build run 4 (13:55 to about 14:00 Central): main green on every push job; no changes

Main started at 4249e5d (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 4249e5d: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48610111095 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48610110269 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- The Dec 10 scheduled Xcode 27 run has not appeared yet; the latest is Dec 9's run 48443741276, green on attempt 2.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 10 scheduled Xcode 27 run when it appears. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-10, build run 5 (15:55 to about 16:00 Central): main green on every push job; no changes

Main started at b25f516 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- b25f516: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48633930145 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48633930042 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- The Dec 10 scheduled Xcode 27 run has not appeared yet (it fires in the evening Central); the latest is Dec 9's run 48443741276, green on attempt 2.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 10 scheduled Xcode 27 run on the next workday run. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-10, build run 6 (17:55 to about 18:00 Central): main green on every push job; no changes

Main started at cee1c6a (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- cee1c6a: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48656863955 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48656864075 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- The Dec 10 scheduled Xcode 27 run has not appeared yet; the latest is Dec 9's run 48443741276, green on attempt 2.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 10 scheduled Xcode 27 run on the next workday run. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-11, build run 1 (07:55 to about 08:00 Central): main green on every push and scheduled job; no changes

Main started at 0baccd3 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 0baccd3: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48676996355 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48676996114 green. Run and job conclusions via `gh api`.
- The Dec 10 scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48705521701 green on attempt 1, all three jobs, including `scripts/demo.sh` and Listen on the iOS 26.2 Simulator.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 11 scheduled Xcode 27 run on the next workday run. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-11, build run 2 (09:55 to about 10:00 Central): main green on every push job; no changes

Main started at f48ae67 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- f48ae67: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48796955340 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48796955373 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- The Dec 11 scheduled Xcode 27 run has not appeared yet (it fires in the evening Central); the latest is Dec 10's run 48705521701, green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 11 scheduled Xcode 27 run on the next workday run. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-11, build run 3 (11:55 to about 12:00 Central): main green on every push job; no changes

Main started at d2aabf6 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- d2aabf6: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48819136278 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48819136238 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- The Dec 11 scheduled Xcode 27 run has not appeared yet (it fires in the evening Central); the latest is Dec 10's run 48705521701, green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 11 scheduled Xcode 27 run on the next workday run. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-11, build run 4 (13:55 to about 14:00 Central): main green on every push job; no changes

Main started at d6a587e (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- d6a587e: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48841696929 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48841697175 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- The Dec 11 scheduled Xcode 27 run has not appeared yet (it fires in the evening Central); the latest is Dec 10's run 48705521701, green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 11 scheduled Xcode 27 run on the next workday run. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-11, build run 5 (15:55 to about 16:00 Central): main green on every push job; no changes

Main started at a289f18 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- a289f18: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48863416373 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48863416185 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- The Dec 11 scheduled Xcode 27 run has not appeared yet (it fires in the evening Central); the latest is Dec 10's run 48705521701, green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 11 scheduled Xcode 27 run on the next workday run (Monday). TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-11, build run 6 (17:55 to about 18:00 Central): main green on every push job; no changes

Main started at f352607 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- f352607: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48884016165 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48884016060 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- The Dec 11 scheduled Xcode 27 run has not appeared yet; the latest is Dec 10's run 48705521701, green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 11 scheduled Xcode 27 run on the next workday run (Monday). TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-14, build run 1 (07:55 to about 09:20 Central): scheduled Xcode 27 run was red on a Simulator flake; re-run green; no code changes

Main started at f00b549 (docs only). Past Friday October 23, so per the run rules no new features. The only red was the Dec 11 scheduled Xcode 27 run, https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48924613391, in its schedule-only job "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)". The other two jobs in that run were green.

### What happened, and the reading I took
- Attempt 1 (Dec 12 03:21 UTC): "The hosted runner lost communication with the server" during the demo script step. No log survived.
- Attempt 2 (re-run of the failed job): the iOS 26.2 Simulator stopped answering while installing Selvo ("Device boot failed", "Timed out waiting for remote invocation callback"). After the workflow reset CoreSimulatorService, the Simulator then stayed at "Booting the Simulator" for the full 20 minute cap. The green Dec 11 run hit the same first hang and passed on its second try, on the same runner image (xcode-27-arm64 20261123.0387.2, Xcode 27.2).
- Attempt 3 (re-run again): green. demo.sh booted, built, installed and launched Selvo on its first try (about 14 minutes) and the Listen test passed (`** TEST SUCCEEDED **`).
- Reading: an intermittent hosted-runner Simulator hang with the downloaded iOS 26.2 runtime, not a Selvo regression (no code changed since the last green scheduled run). I left the workflow as it is rather than add another speculative retry. If the next scheduled runs hang the same way, the simplest next step is `xcrun simctl erase` on the device between the two attempts.

### Verified, and how
- Run 48924613391 attempt 3: conclusion success on all three jobs, via `gh api` run, job and log reads.
- f00b549 push CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48901850158 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26; Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/48901850170 green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 14 scheduled Xcode 27 run (it fires in the evening Central) for the same iOS 26.2 boot hang. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-14, build run 2 (09:55 to about 10:00 Central): main green on every push job; no changes

Main started at d991315 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- d991315: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49320412696 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49320412666 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- The Dec 14 scheduled Xcode 27 run has not fired yet (evening Central).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 14 scheduled Xcode 27 run for the iOS 26.2 boot hang. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-14, build run 3 (11:55 to about 12:00 Central): main green on every push job; no changes

Main started at fdfcf6f (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- fdfcf6f: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49328048038 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49328048053 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- The Dec 14 scheduled Xcode 27 run has not fired yet (evening Central).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 14 scheduled Xcode 27 run for the iOS 26.2 boot hang. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-14, build run 4 (13:55 to about 14:00 Central): main green on every push job; no changes

Main started at 960c720 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 960c720: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49353833109 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49353833152 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- The Dec 14 scheduled Xcode 27 run has not fired yet (evening Central).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 14 scheduled Xcode 27 run for the iOS 26.2 boot hang. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-14, build run 5 (15:55 to about 16:05 Central): main green on every push job; no changes

Main started at 96cf854 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 96cf854: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49378556540 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49378556835 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- The Dec 14 scheduled Xcode 27 run has not fired yet (evening Central); the last one (Dec 12, run 48924613391) was green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 14 scheduled Xcode 27 run for the iOS 26.2 boot hang. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-14, build run 6 (17:55 to about 18:05 Central): main green on every push job; no changes

Main started at e50f815 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- e50f815: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49402728103 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49402728163 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- The Dec 14 scheduled Xcode 27 run has not fired yet (it fires around 21:20 Central); the last one (Dec 12, run 48924613391) was green.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Check the Dec 14 scheduled Xcode 27 run for the iOS 26.2 boot hang. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-15, build run 1 (07:55 to about 08:30 Central): Dec 15 scheduled Xcode 27 run red on attempt 1, green on re-run; no code changes

Main started at c97eeba (docs only). Past Friday October 23, so per the run rules no new features.

### What was red
- The Dec 15 scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49489856986 failed in its schedule-only job "scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)". The other two jobs were green.
- Cause: GitHub's annotation "The hosted runner lost communication with the server", about 48 minutes into the demo step. The job log was never stored (404), so there is no Selvo output to read. This is a different symptom from the Dec 11 boot hang, and no code changed since the last green scheduled run.

### Verified, and how
- Re-ran the failed job through `gh api .../rerun-failed-jobs`. Attempt 2 green on all three jobs. In the iOS 26.2 job, `scripts/demo.sh` printed "Using the iOS 26.2 Simulator" and "Selvo is running in the Simulator" on its first in-script attempt, and the Listen step passed. Job conclusions and log lines via `gh api`.
- Reading: a lost hosted runner, not a Selvo regression. I left the workflow as it is.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep an eye on the scheduled Xcode 27 runs. If a lost runner repeats, consider lowering the step's 50 minute cap so a stuck run fails faster. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-15, build run 2 (09:55 to about 10:00 Central): main green on every push job; no changes

Main started at 49b6e54 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 49b6e54: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49561845970 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49561845953 green (the iOS 26.2 job runs on schedule only and was skipped). The Dec 15 scheduled Xcode 27 run 49489856986 stays green after this morning's re-run. Run and job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep an eye on the scheduled Xcode 27 runs for another lost runner. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-15, build run 3 (11:55 to about 12:00 Central): main green on every push job; no changes

Main started at 2cd52a9 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 2cd52a9: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49582442019 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49582442347 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep an eye on the scheduled Xcode 27 runs for another lost runner. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-15, build run 4 (13:55 to about 14:00 Central): main green on every push job; no changes

Main started at 0555b03 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 0555b03: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49608556381 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49608556373 green (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep an eye on the scheduled Xcode 27 runs for another lost runner. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-15, build run 5 (15:55 to about 16:00 Central): main green on every push job; no changes

Main started at d968c6e (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- d968c6e: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49633257960 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49633257923 green (the iOS 26.2 job runs on schedule only and was skipped). Latest scheduled Xcode 27 run 49489856986 green. Run and job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep an eye on the scheduled Xcode 27 runs for another lost runner. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-15, build run 6 (17:55 to about 18:00 Central): main green on every push job; no changes

Main started at 255aab9 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 255aab9: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49657238849 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49657238802 green (the iOS 26.2 job runs on schedule only and was skipped). Run conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep an eye on the scheduled Xcode 27 runs for another lost runner. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-16, build run 1 (07:55 to about 08:30 Central): scheduled Xcode 27 run green on re-run; no code changes

Main started at 2349bd4 (docs only). Past Friday October 23, so per the run rules no new features; no demo-blocking bugs.

### Verified, and how
- 2349bd4 push runs: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49678518177 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26; Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49678518676 green.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49720665182 attempt 1: both `scripts/demo.sh` jobs green (iOS 27 and iOS 26.2 with Listen). `Build and test (Xcode 27, iOS 27 Simulator)` red: all 30 unit tests and CoreFlow passed; the first UI pass lost the app at launch ("does not have a process ID", "Failed to get background assertion"), `scripts/ci_retry_launch_failures.sh` ran its one rerun, and in that rerun `AccessibilityAuditUITests.testSettings` hit "Timed out while evaluating UI query" after 310 seconds. Reading taken: slow runner, not Selvo (same commit green on push hours earlier; every failure is the Simulator starting or querying the app). Reran failed jobs once through `rerun-failed-jobs`, as on Dec 1 and Dec 15. Attempt 2 green: 30 unit tests, all 15 UI tests, `** TEST SUCCEEDED **`, no retry needed. Logs via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep an eye on the scheduled Xcode 27 runs. If the UI query timeout repeats, consider adding "Timed out while evaluating UI query" to the retry script's list. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-16, build run 2 (09:55 to about 10:00 Central): main green on every push job; no changes

Main started at 41feab2 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 41feab2: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49818710933 green on all jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49818710809 green. Run and job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep an eye on the scheduled Xcode 27 runs. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-16, build run 3 (11:55 to about 12:00 Central): main green on every push job; no changes

Main started at f964eef (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- f964eef: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49839128480 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49839128514 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job runs on schedule only and was skipped). Run and job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep an eye on the scheduled Xcode 27 runs. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-16, build run 4 (13:55 to about 14:55 Central): main green on every push job; scheduled Xcode 27 run red on the runner's speech assets only

Main started at 4aff1aa (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; no demo-blocking bugs.

### Verified, and how
- 4aff1aa push runs: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49865333052 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26; Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49865333125 green.
- Watched today's afternoon scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49890274220 to its end. `scripts/demo.sh (Xcode 27)` green; `Build and test (Xcode 27, iOS 27 Simulator)` green. `scripts/demo.sh and Listen (iOS 26.2)`: demo.sh passed and the Listen UI test passed (`test exit 0`, `** TEST SUCCEEDED **`), but that runner's iOS 26.2 Simulator had no on-device recognizer ("Starting recognition, on device: false", then kAFAssistantErrorDomain 216), so the on-device check failed the step. Reading taken: the runner's speech assets, not Selvo, as on Oct 20 and Dec 3; the standing note says to record it and move on, so no re-run. Logs via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep an eye on the scheduled Xcode 27 runs. Fix first only for a Selvo error; for runner losses, timeouts or "on device: false", note it and move on. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-16, build run 5 (15:55 to about 16:00 Central): main green on every push job; no changes

Main started at 74d0564 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 74d0564: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49901226871 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49901226809 green. Run conclusions via `gh api`.
- No new scheduled run since 49890274220 (already recorded in run 4 as the runner's speech assets).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep an eye on the scheduled Xcode 27 runs. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-16, build run 6 (17:55 to about 18:00 Central): main green on every push job; no changes

Main started at 2188294 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 2188294: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49914711751 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49914711838 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job runs on schedule only and was skipped). Job conclusions via `gh api`.
- No new scheduled run since 49890274220 (already recorded in run 4 as the runner's speech assets).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep an eye on the scheduled Xcode 27 runs. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-17, build run 1 (07:55 to about 08:00 Central): main green on every push job; no changes

Main started at 572f68e (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- 572f68e: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49936355111 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/49936354954 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job runs on schedule only and was skipped). Job conclusions via `gh api`.
- No new scheduled run since 49890274220 (already recorded in Dec 16 run 4 as the runner's speech assets).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep an eye on the scheduled Xcode 27 runs. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-17, build run 2 (09:55 to about 10:00 Central): main green on every push job; no changes

Main started at ee71ed4 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red and no demo-blocking bugs to fix.

### Verified, and how
- ee71ed4: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50069310266 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50069310141 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job runs on schedule only and was skipped). Job conclusions via `gh api`.
- No new scheduled run since 49890274220 (already recorded in Dec 16 run 4 as the runner's speech assets).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Keep an eye on the scheduled Xcode 27 runs. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-17, build run 3 (11:55 to about 13:35 Central): main green on every push job; scheduled iOS 26.2 job red on the runner; no code changes

Main started at b0dbdba (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red on push and no demo-blocking bugs to fix.

### Verified, and how
- b0dbdba: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50094649812 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50094649898 green. Conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50101875528: `scripts/demo.sh (Xcode 27)` and `Build and test (Xcode 27, iOS 27 Simulator)` green. `scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)` red on both attempts, for runner reasons:
  - Attempt 1: two iOS 26.2 runtimes ended up installed (23C52 and 23C54), boot took about 7 minutes, then `simctl launch` failed five times with "CoreSimulatorService: Connection interrupted", so demo.sh stopped with its own message. The Listen UI test then passed (`test exit 0`) but the runner had no on-device recognizer (kAFAssistantErrorDomain 216), as recorded Dec 16 run 4.
  - Attempt 2 (reran failed jobs once, as on Dec 1, 7 and 9): demo.sh passed on iOS 26.2 ("Selvo is running in the Simulator"). The Listen UI test runner crashed before connecting ("Test crashed with signal term before establishing connection", test exit 65), with the same "Malformed bundle does not contain an identifier" runtime warning seen Dec 9.
  - Reading taken: runner Simulator runtime trouble, not Selvo. The same commit is green on push everywhere, and demo.sh itself passed on iOS 26.2 in attempt 2. No further re-run. Logs via `gh api`.
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Watch the next scheduled Xcode 27 run. If the iOS 26.2 job keeps failing on runner runtime trouble, consider making that one job non-blocking or retrying the runtime download, since it only covers an older Simulator. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-17, build run 4 (13:55 to about 14:00 Central): main green on every push job; no changes

Main started at 2a3bd5a (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red on push and no demo-blocking bugs to fix.

### Verified, and how
- 2a3bd5a: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50127754371 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50127754954 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job runs on schedule only and was skipped). Job conclusions via `gh api`.
- No new scheduled run since 50101875528 (recorded in run 3 as runner Simulator runtime trouble).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Watch the next scheduled Xcode 27 run and the iOS 26.2 job. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-17, build run 5 (15:55 to about 16:00 Central): main green on every push job; no changes

Main started at ac89198 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red on push and no demo-blocking bugs to fix.

### Verified, and how
- ac89198: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50143951095 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50143951240 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job runs on schedule only and was skipped). Job conclusions via `gh api`.
- No new scheduled run since 50101875528 (recorded in run 3 as runner Simulator runtime trouble).
- No open issues, no unchecked PLAN.md items, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Watch the next scheduled Xcode 27 run and the iOS 26.2 job. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).

## 2026-12-17, build run 6 (17:55 to about 18:00 Central): main green on every push job; no changes

Main started at 208a4f6 (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red on push and no demo-blocking bugs to fix.

### Verified, and how
- 208a4f6: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50167103048 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50167103131 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job runs on schedule only and was skipped). Job conclusions via `gh api`.
- No new scheduled run since 50101875528. The last two scheduled runs (49890274220 and 50101875528) are both red on the iOS 26.2 job; earlier runs read those logs and put both down to the runner. This run did not read them again.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, `Config/Signing.xcconfig` still reads `DEVELOPMENT_TEAM = [EMILY_TEAM_ID]`. No screens changed, so no screenshots were reviewed again.

### Next
- Watch the next scheduled Xcode 27 run. A third red in a row on the iOS 26.2 job needs a fresh look at that job, not another runner note. TestFlight upload once Emily adds her Team ID and the secrets.

### Needs Emily
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; the two open design decisions (telling the three suggestions apart without reading; Listen's server fallback).
- New: the plan is finished, so this scheduled task has little left to do every two hours. Consider pausing it, or running it once a week, until the TestFlight items above are ready.

## 2026-12-18, build run 1 (07:55 Central start): DEMO.md corrected on where Listen audio goes; main green on every push job

Main started at 2537cd2 (docs only). No app, test or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red on push.

### Changed
- `docs/DEMO.md` step 5 said Listen on the iOS 26.2 Simulator "stays on the Mac". That is not always true: when the Simulator has no on-device recognizer, Selvo uses Apple's speech recognition service. The step now says so. The microphone and speech purpose strings and `docs/APP-STORE-READINESS.md` were already accurate.

### Verified, and how
- 2537cd2: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50187667325 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50187667305 green, including `scripts/demo.sh` (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- Read the logs of the last two red scheduled runs again (49890274220, and both attempts of 50101875528). The Listen check failed with "on device: false" in the first run and in attempt 1 of the second; the Listen UI test passed both times. Attempt 2 of the second lost its test runner before any test ran. The earlier readings hold. The passing scheduled run 49720665182 logged "on device: true" with the same iOS 26.2 build (23C52), so it varies by runner; why is not known.
- No scheduled run had started today when this was written. No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit, then today's scheduled Xcode 27 run.

### Needs Emily
- Decide: with no on-device recognizer, should Listen send audio to Apple (today) or say "Listening is not available"? It fell back on CI runners on Dec 16 and Dec 17, so it could happen on a real Mac too.
- Unchanged: Team ID, confirm bundle ID `com.emilykenney.selvo`, App Store Connect app record, API key, the four secrets, then run the TestFlight workflow by hand; run `./scripts/demo.sh` on your Mac; decide how a person who cannot read tells the three suggestions apart.
- The plan is finished. Consider pausing this scheduled task, or running it once a week, until the items above are ready.

### Result of Dec 18 run 1 (08:20 Central)
- 025ed15: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50309869933 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50309869844 green, including `scripts/demo.sh` (iOS 26.2 job skipped on push).
- Sent Emily a notification about the Listen decision, the TestFlight items and pausing this task. Do not send it again unless something changes.

## 2026-12-18, build run 2 (09:55 to about 10:00 Central): main green on every push job; no changes

Main started at 153b54e (docs only). No code or workflow changes in this run. Past Friday October 23, so per the run rules no new features; nothing red on push.

### Verified, and how
- 153b54e: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50314109572 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50314108437 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job runs on schedule only and was skipped). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run had not started when this was written. The last two (49890274220 and 50101875528) are red on the iOS 26.2 job; this run did not read those logs again.
- No open issues, no unchecked PLAN.md items, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.

### Next
- Read today's scheduled Xcode 27 run once it finishes. A third red in a row on the iOS 26.2 job needs a fresh look at that job.

### Needs Emily
- Unchanged from Dec 18 run 1 (the Listen decision, the TestFlight items, running `./scripts/demo.sh` on your Mac, telling the three suggestions apart without reading, and pausing this task). No notification sent, since nothing changed.

### Result of Dec 18 run 2 (12:00 Central)
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50335454512: iOS 27 jobs green, iOS 26.2 job red, a third time in a row but for a new reason. demo.sh and the Listen UI test passed (`test exit 0`), then a `simctl` call after the test hung until the 30 minute step limit. Which of the three calls hung is not known.
- Changed (0c223b2): those three `simctl` calls in `demo-xcode27.yml` now end after 2 to 3 minutes, so a hang falls through to the existing log query retry. No app code changed.
- 0c223b2: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50346021916 and the Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50346021996 green, with `scripts/demo.sh` passing on Xcode 16, 26 and 27. I ran the Xcode 27 workflow by hand (reading taken: the iOS 26.2 job does not run on push) and it is green: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50346142175, with "on device: true" and `test exit 0`.
- Not proven: nothing hung in that run, so the limit was only tested locally on a stand-in command. The limit also does not help when a runner has no on-device recognizer ("on device: false", Dec 16 and 17).
- Next: read the next scheduled run. Needs Emily: unchanged.

## 2026-12-18, build run 3 (11:55 to about 12:10 Central): main green, including the iOS 26.2 job; no changes

Main started at 0c223b2; run 2 pushed its own result (d95466b) while this run was working. No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- Read the logs of runs 50335454512 (red) and 50346142175 (green) separately from run 2 and agree with its notes: the Listen test passed before the hang, the runner ended a leftover `simctl` process afterwards, and in the green run the whole Listen step took about 3 minutes with "on device: true". The new limit was not needed there, so it is still unproven on a real hang.
- `scripts/demo.sh` passed on Xcode 16, 26 and 27 for 0c223b2 (run links in run 2's result above). Job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.

### Next
- Read Monday's scheduled Xcode 27 run.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-18, build run 4 (13:55 to about 14:00 Central): main green on every push job; no changes

Main started at aa2ef91 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- aa2ef91: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50356032766 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50356032868 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No scheduled run since 50335454512, the red one that run 2 answered with 0c223b2.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.

### Next
- Read Monday's scheduled Xcode 27 run.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-18, build run 5 (15:55 to about 16:00 Central): main green on every push job; no changes

Main started at e5ec3a3 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix on push.

### Verified, and how
- e5ec3a3: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50376509241 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50376509452 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No scheduled run since 50335454512, the red one that run 2 answered with 0c223b2.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.

### Next
- Read the next scheduled Xcode 27 run.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-18, build run 6 (17:55 to about 18:00 Central): main green on every push job; no changes

Main started at 96c3300 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix on push.

### Verified, and how
- 96c3300: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50396600396 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50396600447 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No scheduled run since 50335454512, the red one that run 2 answered with 0c223b2. The last three scheduled runs are red on the iOS 26.2 job; the hand run after the fix was green.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.

### Next
- Read the next scheduled Xcode 27 run.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-21, build run 1 (07:55 Central start): main green on every push job; no changes

Main started at e5c8982 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix on push.

### Verified, and how
- e5c8982: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50414129532 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50414129584 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run had not started when this was written. The last three scheduled runs (Dec 16, 17 and 18) are red on the iOS 26.2 job; the hand run after the Dec 18 fix (0c223b2) was green, but no scheduled run has tested that fix yet.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.

### Next
- Read today's scheduled Xcode 27 run once it finishes.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-21, build run 2 (09:55 Central start): main green on every push job; no changes

Main started at fe8dd2a (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix on push.

### Verified, and how
- fe8dd2a: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50816184985 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50816184995 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- Read `docs/TESTFLIGHT.md` against `testflight.yml`: the four secret names, the Xcode version and the build number steps agree. No edits needed.
- Today's scheduled Xcode 27 run had not started when this was written, so the Dec 18 fix (0c223b2) still has only the green hand run behind it.
- No open issues, no unchecked PLAN.md items, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.

### Next
- Read today's scheduled Xcode 27 run once it finishes.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-21, build run 3 (11:55 Central start): main green on every push job; no changes

Main started at 9ad39c5 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix on push.

### Verified, and how
- 9ad39c5: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50839752529 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50839752769 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run had not started when this was written, so the Dec 18 fix (0c223b2) still has only the green hand run behind it.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.

### Next
- Read today's scheduled Xcode 27 run once it finishes.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-21, build run 4 (13:55 to about 14:15 Central): the scheduled Xcode 27 run is green, including iOS 26.2; no changes

Main started at d156924 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50884486431 is green on all three jobs, after three red scheduled runs in a row (Dec 16, 17 and 18). It started at 13:48 Central, hours after its 04:17 slot.
- Its iOS 26.2 log shows `test exit 0`, "on device: true", and the results printed 18 seconds after Listen started, so no `simctl` call hung and the Dec 18 limit (0c223b2) was not needed. That limit is still unproven on a real hang. The Dec 16 and 17 cause ("on device: false") varies by runner and can come back.
- d156924: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50863369499 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50863369617 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.
- 1bacc76 (this run's first progress commit): CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50929960052 attempt 1 red on `Build and test (Xcode 27, iOS 27 Simulator)`: `CoreFlowUITests.testAccessibilityXLScreens` lost the app after 1023 seconds ("kAXErrorServerNotFound"), then the launch retry failed with "Application com.emilykenney.selvo is unknown to FrontBoard". `scripts/demo.sh (Xcode 27)` green. Reading taken: Simulator flake on a slow runner, not Selvo (docs only commit, same code green three times today), as on Dec 7 and Dec 16. Reran failed jobs once through `rerun-failed-jobs`; attempt 2 green. The CI workflow for 1bacc76 is green on all five jobs. Logs and conclusions via `gh api`.

### Next
- Check CI for this commit, then read the next scheduled Xcode 27 run.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-21, build run 5 (15:55 Central start): main green on every push job; no changes

Main started at 37b2f4f (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 37b2f4f: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50888485376 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50888485209 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No new scheduled Xcode 27 run since today's green one (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50884486431).
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.
- 1bacc76 (this run's first progress commit): CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50929960052 attempt 1 red on `Build and test (Xcode 27, iOS 27 Simulator)`: `CoreFlowUITests.testAccessibilityXLScreens` lost the app after 1023 seconds ("kAXErrorServerNotFound"), then the launch retry failed with "Application com.emilykenney.selvo is unknown to FrontBoard". `scripts/demo.sh (Xcode 27)` green. Reading taken: Simulator flake on a slow runner, not Selvo (docs only commit, same code green three times today), as on Dec 7 and Dec 16. Reran failed jobs once through `rerun-failed-jobs`; attempt 2 green. The CI workflow for 1bacc76 is green on all five jobs. Logs and conclusions via `gh api`.

### Next
- Check CI for this commit, then read the next scheduled Xcode 27 run.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-21, build run 6 (17:55 to about 19:10 Central): Xcode 27 push run red once on a Simulator launch flake, green on rerun; no code changes

Main started at a0b8358 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- a0b8358: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50908574602 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50908574727 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No new scheduled Xcode 27 run since today's green one (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50884486431).
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.
- 1bacc76 (this run's first progress commit): CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50929960052 attempt 1 red on `Build and test (Xcode 27, iOS 27 Simulator)`: `CoreFlowUITests.testAccessibilityXLScreens` lost the app after 1023 seconds ("kAXErrorServerNotFound"), then the launch retry failed with "Application com.emilykenney.selvo is unknown to FrontBoard". `scripts/demo.sh (Xcode 27)` green. Reading taken: Simulator flake on a slow runner, not Selvo (docs only commit, same code green three times today), as on Dec 7 and Dec 16. Reran failed jobs once through `rerun-failed-jobs`; attempt 2 green. The CI workflow for 1bacc76 is green on all five jobs. Logs and conclusions via `gh api`.

### Next
- Check CI for this commit, then read the next scheduled Xcode 27 run.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-22, build run 1 (07:55 Central start): main green on every push job; no changes

Main started at e3d62d0 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- e3d62d0: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50940681627 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50940681653 green on attempt 1, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No new scheduled Xcode 27 run since the Dec 21 green one (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50884486431); today's had not started at 07:56 Central.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.
- Flag, not edited: the Dec 21 run 4 and run 5 entries each carry a copy of the "1bacc76 (this run's first progress commit)" bullet. That flake and rerun belong to run 6 only (1bacc76 was pushed at 17:55 Central). Left in place under the rule against deleting text written by another run.

### Next
- Check CI for this commit, then read today's scheduled Xcode 27 run once it finishes.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-22, build run 2 (09:55 Central start): main green on every push job; no changes

Main started at 133ffd8 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 133ffd8: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51075383792 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51075383860 green on attempt 1, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No new scheduled Xcode 27 run since the Dec 21 green one (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/50884486431); today's had not started at 09:57 Central.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit, then read today's scheduled Xcode 27 run once it finishes.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-22, build run 3 (11:55 Central start): today's scheduled Xcode 27 run green, including iOS 26.2; no changes

Main started at 2c5516d (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 2c5516d: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51102257825 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51102258261 green, including `scripts/demo.sh` on Xcode 27. Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51124194719 (started 11:32 Central) green on all three jobs. Its iOS 26.2 log shows `test exit 0` and "on device: true".
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit, then read the next scheduled Xcode 27 run.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-22, build run 4 (13:55 Central start): main green on every push job; no changes

Main started at 2b0b50c (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 2b0b50c: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51131228186 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51131228187 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No new scheduled Xcode 27 run since today's green one (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51124194719).
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit, then read the next scheduled Xcode 27 run.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-22, build run 5 (15:55 Central start): main green on every push job; no changes

Main started at b9ff773 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- b9ff773: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51155053894 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51155053865 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No new scheduled Xcode 27 run since today's green one (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51124194719).
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder in `Config/Signing.xcconfig`. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit, then read the next scheduled Xcode 27 run.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-22, build run 6 (17:55 Central start): main green on every push job; no changes

Main started at ca99d9c (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- ca99d9c: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51180010314 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51180010292 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No new scheduled Xcode 27 run since today's green one (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51124194719).
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder in `Config/Signing.xcconfig`. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit, then read tomorrow's scheduled Xcode 27 run.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-23, build run 1 (07:55 Central start): main green on every push job; no changes

Main started at 4d632e7 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 4d632e7: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51202736324 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51202736467 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run had not started at 07:58 Central.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder in `Config/Signing.xcconfig`. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit, then read today's scheduled Xcode 27 run once it finishes.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-23, build run 2 (09:55 Central start): main green on every push job; no changes

Main started at 80f9ba5 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 80f9ba5: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51349488764 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51349488685 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run had not started at 10:00 Central; the latest one (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51124194719) is green.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder in `Config/Signing.xcconfig`. No screens changed, so no screenshots were reviewed.

- 92e46b2 (this run's first progress commit): CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51374948192 attempt 1 red on `Build, test, screenshots`: `AccessibilityAuditUITests.testHelp` hit "Audit failed to complete in time" on all three in-test audit attempts. Every other test and job passed, including both `scripts/demo.sh` jobs. Reading taken: slow runner, not Selvo (docs only commit, same code green at 80f9ba5 an hour earlier), as on Oct 22, Nov 11, Nov 26 and Dec 16. Reran failed jobs once through `rerun-failed-jobs`; attempt 2 green on all five jobs. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51374945462 green. Logs and conclusions via `gh api`.

### Next
- Check CI for this commit, then read today's scheduled Xcode 27 run once it finishes.
- If the Help audit timeout keeps recurring, consider giving that screen's audit more settle time; not changed now since it is a runner flake and passed on rerun.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-23, build run 3 (11:55 Central start): main green on every push job; no changes

Main started at 3a43b59 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 3a43b59: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51382072888 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51382072884 green, including `scripts/demo.sh` on Xcode 27. Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51391797720 green on all three jobs, including `scripts/demo.sh` and Listen on the iOS 26.2 Simulator.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder in `Config/Signing.xcconfig`. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit, then read tomorrow's scheduled Xcode 27 run.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-23, build run 4 (13:55 Central start): main green on every push job; no changes

Main started at c086441 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- c086441: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51400275990 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51400276082 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51391797720 remains the latest and is green.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder in `Config/Signing.xcconfig`. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit, then read tomorrow's scheduled Xcode 27 run.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-23, build run 5 (15:55 Central start): main green on every push job; no changes

Main started at 4856927 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 4856927: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51424503462 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51424503401 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51391797720 remains the latest and is green.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder in `Config/Signing.xcconfig`. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit, then read tomorrow's scheduled Xcode 27 run.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-23, build run 6 (17:55 Central start): main green on every push job; no changes

Main started at fabb8aa (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- fabb8aa: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51447391227 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51447391211 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51391797720 remains the latest and is green.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder in `Config/Signing.xcconfig`. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit, then read tomorrow's scheduled Xcode 27 run.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-24, build run 1 (07:55 Central start): main green on every push job; no changes

Main started at 1e8ba84 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 1e8ba84: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51468105940 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51468105933 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run had not started at 08:00 Central; the latest one (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51391797720) is green.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder in `Config/Signing.xcconfig`. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit, then read today's scheduled Xcode 27 run once it finishes.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-24, build run 2 (09:55 Central start): main green on every push job; no changes

Main started at f91f72b (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- f91f72b: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51599310762 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51599310867 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run had not started at 10:00 Central; the latest one (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51391797720) is green.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder in `Config/Signing.xcconfig`. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit, then read today's scheduled Xcode 27 run once it finishes.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-24, build run 3 (11:55 Central start): scheduled Xcode 27 run red once on a Simulator flake; green on rerun; no code changes

Main started at 92dd79c (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features.

### Verified, and how
- 92dd79c: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51619482639 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51619482462 green, including `scripts/demo.sh` on Xcode 27. Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51632395984 attempt 1: both demo.sh jobs green. `Build and test (Xcode 27, iOS 27 Simulator)` red: all 30 unit tests and 14 of 15 UI tests passed; `DemoWalkUITests.testSetupTogetherFinishesAtHome` lost the app while waiting for the Name field ("application com.emilykenney.selvo is not running"), with no crash report found. Reading taken: Simulator flake, not Selvo (same code green on push today and on every run since Dec 21), as on Dec 7, 9, 14 and 21. Reran failed jobs once through `rerun-failed-jobs`; attempt 2 green on all three jobs. Logs via `gh api`.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit. If `testSetupTogetherFinishesAtHome` loses the app again this week, consider relaunching the app once inside `tapAndType` when it is not running.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-24, build run 4 (13:55 Central start): main green on every push job; no changes

Main started at 2cdbfb3 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 2cdbfb3: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51642427741 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51642427748 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51632395984 is green after the run 3 rerun.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder in `Config/Signing.xcconfig`. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-24, build run 5 (15:55 Central start): main green on every push job; no changes

Main started at e0fde7b (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- e0fde7b: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51656947042 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51656947075 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51632395984 is green (attempt 2).
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder in `Config/Signing.xcconfig`. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-24, build run 6 (17:55 Central start): main green on every push job; no changes

Main started at 67a649f (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 67a649f: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51673914008 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51673914048 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51632395984 is green (attempt 2).
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder in `Config/Signing.xcconfig`. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-25, build run 1 (07:55 Central start): main green on every push job; no changes

Main started at b6061f2 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix. Reading taken: the schedule fired on a holiday, so this run only checks CI and records the result.

### Verified, and how
- b6061f2: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51689904078 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51689904032 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run had not started at 08:00 Central; the latest one (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51632395984) is green.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder in `Config/Signing.xcconfig`. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit, then read today's scheduled Xcode 27 run once it finishes.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-25, build run 2 (09:55 Central start): main green on every push job; no changes

Main started at fde34f6 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- fde34f6: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51795738870 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51795738840 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run had not started at 10:00 Central; the latest one (https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51632395984) is green.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder in `Config/Signing.xcconfig`. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit, then read today's scheduled Xcode 27 run once it finishes.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-25, build run 3 (11:55 Central start): today's scheduled Xcode 27 run red on the iOS 26.2 Listen job, twice, on Simulator failures; demo.sh green everywhere; no code changes

Main started at bd061dc (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features.

### Verified, and how
- bd061dc: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51810557354 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51810557400 green, including `scripts/demo.sh` on Xcode 27. Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51820125075 is red on `scripts/demo.sh and Listen (Xcode 27, iOS 26.2 Simulator added)`, step "Listen on the iOS 26.2 Simulator". The other two jobs, including `scripts/demo.sh (Xcode 27)`, are green, and the demo.sh part of the failing job passed too.
  - Attempt 1: `testListenShowsListeningAndStops` passed ("test exit 0"), then all three log queries failed with "Process spawn via launchd failed because device is not booted ... Bad or unknown session", so "on device: true" could not be read. First time this message appears in PROGRESS.md.
  - Reran failed jobs once through `rerun-failed-jobs`. Attempt 2: the test runner crashed with "signal abrt while preparing to run tests" on both in-step tries, then log show returned no Selvo lines ("getpwuid_r did not find a match for uid 501").
  - Reading taken: Simulator flake, not Selvo. Same code and same runner image (xcode-27-arm64 20261216.0451.1) as the green scheduled run on Dec 24; two different failure modes, both inside the Simulator. Not demo-blocking. No second rerun and no speculative workflow change, since neither failure can be reproduced here.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.

### Next
- Read the next scheduled Xcode 27 run (Dec 26 about 11:15 Central). If the iOS 26.2 Listen step fails again with "Bad or unknown session", consider a `simctl shutdown` before the post-test `simctl boot` in `.github/workflows/demo-xcode27.yml`.

### Needs Emily
- Unchanged from Dec 18 run 1. Nothing new to do; she was notified that today's scheduled Xcode 27 run stayed red on a Simulator flake.

## 2026-12-25, build run 4 (13:55 Central start): main green on every push job; no changes

Main started at 1f8de7f (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix on push.

### Verified, and how
- 1f8de7f: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51831124048 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51831124185 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No new scheduled run since run 3; today's red scheduled run (Simulator flake, see run 3) is unchanged.
- No unchecked PLAN.md items, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit. Read the Dec 26 scheduled Xcode 27 run (about 11:15 Central) and follow the run 3 note if the iOS 26.2 Listen step fails again.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent; she already heard about today's Simulator flake.

## 2026-12-25, build run 5 (15:55 Central start): main green on every push job; no changes

Main started at 91058a5 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix on push.

### Verified, and how
- 91058a5: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51839741163 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51839741102 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 job is skipped on push). Job conclusions via `gh api`.
- No new scheduled run since run 3; today's red scheduled run (Simulator flake, see run 3) is unchanged.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit. Read the Dec 26 scheduled Xcode 27 run (about 11:15 Central) and follow the run 3 note if the iOS 26.2 Listen step fails again.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent; she already heard about today's Simulator flake.

## 2026-12-25, build run 6 (17:55 Central start): main green on every push job; no changes

Main started at 9523296 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix on push.

### Verified, and how
- 9523296: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51853756601 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51853756573 green, including `scripts/demo.sh` on Xcode 27. Run conclusions via `gh api`.
- No new scheduled run since run 3; today's red scheduled run (Simulator flake, see run 3) is unchanged.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit. Read the Dec 26 scheduled Xcode 27 run (about 11:15 Central) and follow the run 3 note if the iOS 26.2 Listen step fails again.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent; she already heard about today's Simulator flake.

## 2026-12-28, build run 1 (07:55 Central start): main green on every push job; no changes

Main started at 20404e7 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix on push.

### Verified, and how
- 20404e7: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51867318664 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/51867318666 green, including `scripts/demo.sh` on Xcode 27. Run conclusions via `gh api`.
- No scheduled Xcode 27 run since Dec 25 (the schedule skips the weekend); the Dec 25 red run (Simulator flake, see Dec 25 run 3) is still the latest. Today's scheduled run is due about 11:15 Central.
- No open issues, no unchecked PLAN.md items, the TestFlight workflow has never run, Team ID still the placeholder. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit. Read today's scheduled Xcode 27 run and follow the Dec 25 run 3 note if the iOS 26.2 Listen step fails again.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-28, build run 2 (09:55 Central start): main green on every push job; no changes

Main started at 4de0a13 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix on push.

### Verified, and how
- 4de0a13: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52309579992 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52309579884 green, including `scripts/demo.sh` on Xcode 27. Run conclusions via `gh api`.
- Today's scheduled Xcode 27 run (about 11:15 Central) has not fired yet; the Dec 25 red run (Simulator flake, see Dec 25 run 3) is still the latest scheduled run.
- No open issues, no unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit. Read today's scheduled Xcode 27 run and follow the Dec 25 run 3 note if the iOS 26.2 Listen step fails again.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-28, build run 3 (11:55 Central start): main green on every push job; no changes

Main started at f0eab25 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix on push.

### Verified, and how
- f0eab25: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52331044187 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52331044106 green, including `scripts/demo.sh` on Xcode 27. Run conclusions via `gh api`.
- Today's scheduled Xcode 27 run had not fired as of 17:55 UTC (GitHub delays scheduled runs; recent ones started near 17:15 UTC). The Dec 25 red run (Simulator flake, see Dec 25 run 3) is still the latest scheduled run.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit. Read today's scheduled Xcode 27 run once it fires and follow the Dec 25 run 3 note if the iOS 26.2 Listen step fails again.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-28, build run 4 (13:55 Central start): main green on every push job; no changes

Main started at f1fa92a (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix on push.

### Verified, and how
- f1fa92a: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52352525749 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52352525694 green, including `scripts/demo.sh` on Xcode 27. Run conclusions via `gh api`.
- Today's scheduled Xcode 27 run (cron 10:17 UTC; recent runs started near 17:15 UTC) had still not fired as of 19:55 UTC. GitHub may have skipped it; nothing to fix here. The Dec 25 red run (Simulator flake, see Dec 25 run 3) is still the latest scheduled run.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Check CI for this commit. Read the next scheduled Xcode 27 run once it fires and follow the Dec 25 run 3 note if the iOS 26.2 Listen step fails again.

### Needs Emily
- Unchanged from Dec 18 run 1. No notification sent, since nothing new needs her.

## 2026-12-28, build run 5 (15:55 Central start): scheduled Xcode 27 run red on the iOS 26.2 Listen log queries; fixed and verified green

Main started at 1d21c7c (docs only). Past Friday October 23, so no new features; this run fixed red CI only.

### What changed
- c39bfbf `ci:` in `.github/workflows/demo-xcode27.yml`, the iOS 26.2 Listen step now shuts down and boots the Simulator before the next log query when `log show` answers "Bad or unknown session". The normal path is unchanged. This is the fix the Dec 25 run 3 note proposed if the failure came back.

### Verified, and how
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52382608133 was red: `testListenShowsListeningAndStops` passed ("test exit 0"), then all three log queries failed with "Process spawn via launchd failed because device is not booted ... Bad or unknown session". Same failure as Dec 25 run 3 attempt 1. Read through the job log via `gh api`.
- c39bfbf: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52393955886 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52393955817 green.
- Dispatched the Xcode 27 workflow on main so the iOS 26.2 job would run: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52393966452 green on all three jobs, including `scripts/demo.sh` on Xcode 27. In its log, query 1 hit "Bad or unknown session" again, the new reboot ran, and query 2 found Selvo's listen line with "on device: true". So the failure reproduced and the fix handled it.
- No screens changed, so no screenshots were reviewed. No unchecked PLAN.md items.

### Next
- Read the next scheduled Xcode 27 run (Dec 29, cron 10:17 UTC, recent runs started later in the day).

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-28, build run 6 (17:55 Central start): main green on every push job; no changes

Main started at a6ba713 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- a6ba713: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52403598435 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52403598461 green, including `scripts/demo.sh` on Xcode 27. Run conclusions via `gh api`.
- The run 5 fix (c39bfbf) stays verified by the dispatched Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52393966452. No new scheduled run since.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Read the next scheduled Xcode 27 run (Dec 29, cron 10:17 UTC) and confirm the iOS 26.2 Listen reboot path holds.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-29, build run 1 (07:55 Central start): main green on every push job; no changes

Main started at dbd816f (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- dbd816f: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52412458645 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52412458641 green, including `scripts/demo.sh` on Xcode 27. Run conclusions via `gh api`.
- Today's scheduled Xcode 27 run (cron 10:17 UTC) had not fired as of about 14:00 UTC. The Dec 28 dispatched run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52393966452 is still the latest proof of the iOS 26.2 Listen reboot path.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Read today's scheduled Xcode 27 run once it fires and confirm the iOS 26.2 Listen reboot path holds.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-29, build run 2 (09:55 Central start): main green on every push job; no changes

Main started at 67a3d91 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 67a3d91: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52535543824 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52535543890 green, including `scripts/demo.sh` on Xcode 27. Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run (cron 10:17 UTC) had not fired as of 15:55 UTC. The Dec 28 dispatched run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52393966452 is still the latest proof of the iOS 26.2 Listen reboot path.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Read today's scheduled Xcode 27 run once it fires and confirm the iOS 26.2 Listen reboot path holds.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-29, build run 3 (11:55 Central start): main green on every push job; no changes

Main started at 9695a83 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 9695a83: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52557783746 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52557783692 green, including `scripts/demo.sh` on Xcode 27. Job conclusions via `gh api`.
- de95626 (this run's progress commit): CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52580000329 green; Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52580000346 green.
- Today's scheduled Xcode 27 run fired at 17:58 UTC on de95626: https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52580395614 green on all three jobs, including `scripts/demo.sh` and Listen on iOS 26.2. Its log shows Selvo's listen line with "on device: true" on the first query; the stale session did not occur this time, so the reboot path was not exercised.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-29, build run 4 (13:55 Central start): main green on every push job; no changes

Main started at bd45341 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- bd45341: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52589461613 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52589461583 green, including `scripts/demo.sh` on Xcode 27. Run conclusions via `gh api`.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-29, build run 5 (15:55 Central start): main green on every push job; no changes

Main started at ca5d827 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- ca5d827: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52601414908 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52601414842 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 Listen job is schedule only and was skipped as expected). Job conclusions via `gh api`.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-29, build run 6 (17:55 Central start): main green on every push job; no changes

Main started at c097524 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- c097524: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52622211579 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52622211374 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 Listen job is schedule only and was skipped as expected). Job conclusions via `gh api`.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-30, build run 1 (07:55 Central start): main green on every push job; no changes

Main started at 1ebfa36 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 1ebfa36: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52641101565 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52641101591 green, including `scripts/demo.sh` on Xcode 27. Run conclusions via `gh api`.
- Today's scheduled Xcode 27 run had not fired as of 13:55 UTC; the Dec 29 scheduled run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52580395614 is still the latest and is green.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-30, build run 2 (09:55 Central start): main green on every push job; no changes

Main started at a2b9c33 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- a2b9c33: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52764458804 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52764458803 green, including `scripts/demo.sh` on Xcode 27. Run conclusions via `gh api`.
- Today's scheduled Xcode 27 run had not fired as of 15:55 UTC; the Dec 29 scheduled run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52580395614 is still the latest and is green.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-30, build run 3 (11:55 Central start): scheduled iOS 26.2 Listen job red, rerun green; no code changes

Main started at e319925 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features.

### Verified, and how
- e319925: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52785838022 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52785838096 green. Run conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52804629210 fired at 17:39 UTC. Attempt 1: both iOS 27 jobs green, iOS 26.2 job red. Its demo step passed ("Using the iOS 26.2 Simulator"). Then both Listen test attempts failed with "Timed out while launching application via Xcode" (test exit 65, 509 seconds), all three log queries returned no Selvo lines, and the step hit its 30 minute limit. The cause was read from `listen-ios26.txt` on the `ci-screenshots` branch (7b2852c), because the step prints nothing until it ends. This is the Nov 2 runner stall already on the retry list; nothing points at Selvo.
- I reran only the failed job via `rerun-failed-jobs`. Attempt 2 passed: demo step 13 minutes, Listen step under 3 minutes, log shows `test exit 0` and "Starting recognition, on device: true". The run is now success.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs. If the iOS 26.2 Listen step times out on app launch again even after a rerun, consider having the step `cat` `listen-ios26.txt` before the log queries, so the cause shows in the job log and not only on `ci-screenshots`.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-30, build run 4 (13:55 Central start): main green on every push job; no changes

Main started at c50a558 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- c50a558: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52817402076 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26 and the Xcode 26 TestFlight SDK build. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52817402137 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 Listen job is schedule only and was skipped as expected). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52804629210 is still success after run 3's rerun.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-30, build run 5 (15:55 Central start): main green on every push job; no changes

Main started at 4fc3a44 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 4fc3a44: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52828275984 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26 and the Xcode 26 TestFlight SDK build. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52828276201 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 Listen job is schedule only and was skipped as expected). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52804629210 is still success after run 3's rerun.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-30, build run 6 (17:55 Central start): main green on every push job; no changes

Main started at f920edb (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- f920edb: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52847961753 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26 and the Xcode 26 TestFlight SDK build. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52847961987 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 Listen job is schedule only and was skipped as expected). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52804629210 is still success after run 3's rerun.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-31, build run 1 (07:55 Central start): main green on every push job; no changes

Main started at 8e76faf (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 8e76faf: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52866064756 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26 and the Xcode 26 TestFlight SDK build. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52866064724 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 Listen job is schedule only and was skipped as expected). Job conclusions via `gh api`.
- No scheduled Xcode 27 run has fired since Dec 30's run (52804629210, success after rerun).
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-31, build run 2 (09:55 Central start): main green on every push job; no changes

Main started at eb8fcf4 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- eb8fcf4: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52977062164 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26 and the Xcode 26 TestFlight SDK build. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52977062126 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 Listen job is schedule only and was skipped as expected). Job conclusions via `gh api`.
- No scheduled Xcode 27 run has fired since Dec 30's run (52804629210, success).
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-31, build run 3 (11:55 Central start): main green on every push job; no changes

Main started at 60551ec (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red on push to fix.

### Verified, and how
- 60551ec: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52994809865 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26 and the Xcode 26 TestFlight SDK build. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/52994809794 green, including `scripts/demo.sh` on Xcode 27. Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53012044988: build and test and `scripts/demo.sh (Xcode 27)` passed first time. The iOS 26.2 job's demo step showed "cancelled" after 58 minutes (past its 50 minute step timeout) and GitHub kept no log (BlobNotFound), the same runner flake seen before. I reran the failed job once with `rerun-failed-jobs`; the rerun passed every step, including Listen on iOS 26.2 and the ci-screenshots publish. Run now success.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-31, build run 4 (13:55 Central start): main green on every push job; no changes

Main started at a808c50 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- a808c50: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53026571665 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26 and the Xcode 26 TestFlight SDK build. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53026571713 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 Listen job is schedule only and was skipped as expected). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53012044988 is still success after run 3's rerun.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-31, build run 5 (15:55 Central start): main green on every push job; no changes

Main started at 0f0f799 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 0f0f799: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53030169947 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26 and the Xcode 26 TestFlight SDK build. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53030170016 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 Listen job is schedule only and was skipped as expected). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53012044988 is still success.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2026-12-31, build run 6 (17:55 Central start): main green on every push job; no changes

Main started at fb6861a (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- fb6861a: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53044560028 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26 and the Xcode 26 TestFlight SDK build. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53044560105 green, including `scripts/demo.sh` on Xcode 27 (the iOS 26.2 Listen job is schedule only and was skipped as expected). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53012044988 is still success.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2027-01-01, build run 1 (07:55 Central start): main green on every push job; no changes

Main started at 477deb7 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 477deb7: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53058548537 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26 and the Xcode 26 TestFlight SDK build. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53058548473 green, including `scripts/demo.sh` on Xcode 27. Conclusions via `gh api`.
- Today's scheduled Xcode 27 run (cron 10:17 UTC) had not started by 13:55 UTC; GitHub has run it as late as 17:58 UTC on recent days. The latest scheduled run, https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53012044988, is success.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Read today's scheduled Xcode 27 run once it finishes; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2027-01-01, build run 2 (09:55 Central start): main green on every push job; no changes

Main started at 63f7afb (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 63f7afb: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53148132643 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26 and the Xcode 26 TestFlight SDK build. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53148132580 green, including `scripts/demo.sh` on Xcode 27. Conclusions via `gh api`.
- Today's scheduled Xcode 27 run had not started by 15:57 UTC (recent days started it between 17:39 and 17:58 UTC). The latest scheduled run, https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53012044988, is success.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Read today's scheduled Xcode 27 run once it finishes; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2027-01-01, build run 3 (11:55 Central start): main green on every push job; no changes

Main started at 3f51780 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 3f51780: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53162059558 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26 and the Xcode 26 TestFlight SDK build. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53162059545 green, including `scripts/demo.sh` on Xcode 27. Conclusions via `gh api`.
- Today's scheduled Xcode 27 run had not started by 18:06 UTC (polled every minute from 17:55). The latest scheduled run, https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53012044988, is success.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Read today's scheduled Xcode 27 run once it finishes; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2027-01-01, build run 4 (13:55 Central start): main green on every push job and today's scheduled run; no changes

Main started at 7cd812b (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 7cd812b: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53177748203 green, including `scripts/demo.sh` on Xcode 16 and Xcode 26 and the Xcode 26 TestFlight SDK build. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53177748207 green, including `scripts/demo.sh` on Xcode 27. Conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53178547897 (started 18:11 UTC) is success on all three jobs, including `scripts/demo.sh` and Listen on the iOS 26.2 Simulator.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2027-01-01, build run 5 (15:55 Central start): main green on every push job; no changes

Main started at 2478cbc (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- 2478cbc: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53191215216 green on all five jobs, including `scripts/demo.sh` on Xcode 16 and Xcode 26 and the Xcode 26 TestFlight SDK build. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53191215253 green, including `scripts/demo.sh` on Xcode 27 (the Listen job runs only on schedule, so it is skipped on push). Job conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53178547897 is still the latest and is success.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.

## 2027-01-01, build run 6 (17:55 Central start): main green on every push job; no changes

Main started at d11d086 (docs only). No code or workflow changes in this run. Past Friday October 23, so no new features; nothing red to fix.

### Verified, and how
- d11d086: CI https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53205556711 success, including `scripts/demo.sh`. Xcode 27 push run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53205556715 success. Conclusions via `gh api`.
- Today's scheduled Xcode 27 run https://github.com/emily-bradley/personalized_communication_companion/actions/runs/53178547897 is still the latest and is success.
- No unchecked PLAN.md items. No screens changed, so no screenshots were reviewed.

### Next
- Keep reading the scheduled Xcode 27 runs; nothing else is open.

### Needs Emily
- Unchanged from Dec 18 run 1.
