<div align="center">
  <img src="assets/logo.svg" alt="Looplayer logo" width="96" height="96">

  # Looplayer

  **Watch in two languages. Switch with one double-tap.**

  [Features](#features) · [Gestures](#gestures) · [Build](#build-and-run) · [Tests](#tests) · [Project structure](#project-structure) · [Design](#design)
</div>

Looplayer is a local video player for Android built around two subtitle languages. Load two subtitle files, for example Turkish and English, and double-tap the picture to swap between them. The video keeps playing and no menu opens.

Most players treat a second subtitle as a track you dig out of a menu. Here primary and secondary languages are the core of the player, which is what makes it useful for watching in a language you are learning. It plays files from your device, reads SRT, WebVTT and SSA/ASS, and has no accounts and no analytics.

<div align="center">
  <img src="app/src/test/screenshots/phone-library_list.png" alt="Library screen" width="31%">
  &nbsp;
  <img src="app/src/test/screenshots/phone-setup_sheet.png" alt="Subtitle setup" width="31%">
  &nbsp;
  <img src="app/src/test/screenshots/phone-settings_sheet.png" alt="Settings sheet" width="31%">
  <br><br>
  <img src="app/src/test/screenshots/phone-player_controls.png" alt="Player controls in landscape" width="64%">
</div>

## Features

- Two subtitle slots. Primary and secondary languages are first-class, not a buried track menu. SRT, WebVTT and SSA/ASS are supported.
- One-gesture switch. Double-tap anywhere on the picture. A short marker on the right edge confirms the active language.
- Subtitles from anywhere. Pick files, let Looplayer find matching files next to the video, or extract a text track embedded in the video into slot 1 or 2.
- Timing offset per slot, for files that are out of sync.
- Subtitle styling. Font, size, weight, colour, opacity, backdrop (outline, shadow or box) and height.
- Library. A continue-watching row with progress, device videos browsed folder by folder, and a resume position per file.
- Full player. Seek bar, 10 s skip, previous and next subtitle line, playback speed, press-and-hold speed boost, A-B repeat, audio track choice, sleep timer, touch lock, fit or fill, and picture-in-picture.
- Rotation follows the video or the phone, with a lock.
- Turkish and English interface, dark and light themes, bundled Inter typeface.
- Accessibility. Every gesture has a visible control with a content description, touch targets are at least 48 dp, and subtitles respect font scale.

## Gestures

| Gesture | Action |
| --- | --- |
| Double-tap | Switch subtitle language |
| Single tap | Show or hide controls |
| Horizontal drag | Scrub backward or forward |
| Vertical drag, left side | Brightness (optional) |
| Vertical drag, right side | Volume (optional) |
| Press and hold | Temporary speed boost (optional) |

The language switch is also available as a button in the control bar.

## Build and run

Requirements: JDK 17 and the Android SDK (API 36). Gradle and the Android Gradle Plugin are fetched by the wrapper.

```bash
./gradlew :app:assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/`. To install on a connected device or emulator:

```bash
./gradlew :app:installDebug
```

A minified release build is available through `:app:assembleRelease`; configure your own signing before distributing it.

| | |
| --- | --- |
| Application ID | `app.looplayer` |
| Version | `1.0` (code 1) |
| minSdk / targetSdk | 26 / 36 |
| ABIs | `arm64-v8a`, `armeabi-v7a` |

## Tests

```bash
./gradlew test
```

The suite runs on the JVM with Robolectric:

- Unit tests for subtitle parsing, the subtitle session, settings, sibling-file discovery, embedded tracks and device video listing.
- Gesture and playback tests that push real H.264 through ExoPlayer and exercise double-tap switching and drag seeking on the full player screen.
- Screenshot tests (Roborazzi) that render the real composables on phone and tablet, at default and 130 % font scale. The images in [`app/src/test/screenshots`](app/src/test/screenshots) are the ones shown above.

## Project structure

```text
looplayer/
├── app/                              # Android application
│   └── src/main/java/app/looplayer/
│       ├── data/                     # library, settings, subtitle session, sibling and embedded subtitles
│       └── ui/
│           ├── library/              # library and setup sheet
│           ├── player/               # player screen, gestures, more sheet
│           ├── settings/             # settings and subtitle style sheets
│           ├── components/           # language tabs, subtitle slots
│           └── theme/                # palette, icons, subtitle style
├── subtitle-core/                    # pure Kotlin subtitle parser (SRT, VTT, SSA/ASS)
├── DESIGN.md                         # design system
└── gradle/libs.versions.toml         # dependency versions
```

## Design

[`DESIGN.md`](DESIGN.md) describes the visual system: true black, flat surfaces, Inter, and the colour and spacing tokens. Four principles drove the product: the picture is the product, switching language costs one gesture, every gesture has a visible control, and the app respects system settings.

## Permissions

| Permission | Why |
| --- | --- |
| `READ_MEDIA_VIDEO` (and `READ_EXTERNAL_STORAGE` up to Android 12L) | Browse and play videos on the device |
| `MANAGE_EXTERNAL_STORAGE` | Optional: pick up subtitle files sitting next to a video |
| `INTERNET`, `ACCESS_NETWORK_STATE` | Open video links passed in by other apps |

There are no accounts and no analytics.

## License

The code is [MIT](LICENSE). Bundled fonts and icons keep their own licenses, listed below.

## Third-party licenses

Looplayer bundles Inter, Atkinson Hyperlegible Next, Inconsolata, Open Sans, PT Sans Narrow and Roboto (SIL Open Font License) and Lucide icons (ISC). The license texts are in [`app/src/main/assets/licenses`](app/src/main/assets/licenses).
