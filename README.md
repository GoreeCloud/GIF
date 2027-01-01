# GoreeCloud GIF's

A native, open-source Android gallery for finding, saving, and sharing GIFs and stickers. The application code is maintained here; no GoreeCloud Teams account, hosted GoreeCloud server, proprietary search key, or tracking SDK is required.

**Status:** 0.1.0-alpha.1 development source. A public release, signed APK, production security review, and device acceptance are not claimed.

## Capabilities

- GIF search using the open [Openverse](https://openverse.org/) API, with mature results filtered, source/license credit shown, and explicit "Load more GIFs" pagination (20 per request for anonymous API access).
- Sticker search across the bundled, attributed [OpenMoji](https://openmoji.org/) catalog. Search names, tags, and categories without a network connection; image thumbnails and full-resolution artwork are fetched on demand.
- Native Compose discovery grid and preview sheet using the pinned GoreeCloud UI Material 3 Expressive theme, four canonical accent palettes (default Iris), dark/light appearance and a rounded floating two-destination navigation capsule.
- Offline favorites: explicitly favorited GIFs and stickers are copied to app-private storage. Temporary shared-media cache uses a 100 MiB best-effort limit with a grace period for active share targets; offline favorites are never evicted. Saved has its own search (including creator and license) and All / GIFs / Stickers filters plus Newest / Oldest / A–Z sorting, independent from Explore.
- Local import: from **Saved**, select a GIF or PNG through Android's document picker. The app validates the content and copies it directly to its private favorites; no broad storage permission or GoreeCloud upload is required.
- Receive from other Android apps: when another app offers a GIF or PNG through **Share**, choose **GoreeCloud GIF's** and confirm **Save offline** to copy the selected image into Saved. Shared files are validated and kept on-device; ordinary JPEGs, links, multiple-image shares and unsupported types are rejected.
- Android share sheet: share a downloaded GIF (image/gif) or sticker (image/png) into another compatible app using FileProvider and temporary URI read permission.
- Android image picker interoperability: eligible apps using `ACTION_GET_CONTENT` can select GoreeCloud GIF's as a media source. The user deliberately selects a single compatible GIF/PNG; the app returns a temporary read-only `content://` URI.
- Phone download: write GIFs and PNGs to Pictures/GoreeCloud GIFs through Android MediaStore.
- Copy attribution: one tap in the detail sheet copies creator credit, source URL, and license text for appropriate downstream reuse.
- No account, analytics, tracking, ad SDK, contact permission, or broad storage permission.

## Install/build from source

Android Studio / Android SDK 37.1, JDK 21 and Gradle wrapper. Minimum Android 10 (API 29).

```bash
./gradlew :app:testDebugUnitTest :app:assembleDebug :app:lintDebug
```

A separately triggered GitHub Actions workflow, **Android emulator smoke (manual)**, is included to exercise app startup, OpenMoji search, offline favorite storage and MediaStore export on an isolated Android 36 emulator. The normal Android CI also runs host-side Python tests of the smoke harness. Eight-step Android emulator runs succeeded on the reviewed integration branch and protected-main commit `045c0999` (see [QA evidence](docs/QA-ACCEPTANCE.md)). A nine-step deletion-confirmation branch run also passed; its protected-main repetition remains a separate gate. This is not a substitute for regression testing after later changes, physical-device testing or third-party-app acceptance.

Find the development-signed debug APK at `app/build/outputs/apk/debug/app-debug.apk`. After a passing GitHub Actions Android run, the `goreecloud-gifs-debug-apk` run artifact contains this debug APK and a SHA-256 checksum file for 7 days. Download the artifact from GitHub Actions (signed-in access may be required) and verify the checksum before testing. Debug APKs are for local development, not an audited or production-signed release. Open the project in Android Studio to run on an emulator or authorized device. The app's display name is **GoreeCloud GIF's** and package is `com.goreecloud.gifs`.

## How to use

1. Browse **Explore**. For GIFs, enter a phrase and explicitly press **Search GIFs** to send it to Openverse; nothing is submitted on launch or while typing. Sticker filtering uses local OpenMoji metadata and can be browsed with a blank query.
2. Tap an image for a larger preview, details, attribution and actions. Use **Copy creator and license credit** to save the source details before forwarding media.
3. Tap **heart** to save offline, **Share** to send media through Android's chooser, or **Download** to place the file in Pictures/GoreeCloud GIFs.
4. Open **Saved** to access offline favorites even if search is unavailable. Use the independent Saved search, All / GIFs / Stickers filters and Newest / Oldest / A–Z sorting. Removing a favorite now requires explicit confirmation; imported files may have no recoverable remote source.
5. From **Saved**, tap **Import** to select a personal GIF or PNG. The file is checked, kept locally for offline use, and can be shared or downloaded from the gallery.
6. From another Android app, share a GIF or PNG file to **GoreeCloud GIF's** to copy it into Saved, without granting broad storage access.
7. In apps that invoke Android's compatible `ACTION_GET_CONTENT` image picker, choose **GoreeCloud GIF's**, browse or search, and tap **Use in app**. This does not install a system keyboard or extend every modern photo picker.

Openverse search needs network access. Sticker *metadata search* is offline; first-time sticker image viewing, sharing and saving need network access. Sharing or downloading a previously favorited item is offline.

## Sources, licensing and limits

The first-party app source is **[MIT](LICENSE)**. The bundled OpenMoji catalog metadata and remotely fetched OpenMoji art are **CC BY-SA 4.0**, not MIT; see `third_party/openmoji` and [OpenMoji](https://github.com/hfg-gmuend/openmoji). GIFs belong to their respective creators. Openverse returns per-item licenses and attribution; **not every GIF is free of reuse conditions**. Always respect creator attribution, license, share-alike and noncommercial terms, where applicable. The in-app preview shows source/credit.

Openverse is a public external service subject to availability and anonymous rate limits. Direct GIF URLs are hosted by third-party sources. GIFs exceeding 25 MiB, non-HTTPS links, local/reserved IP resolutions, download redirects and unexpected formats are rejected. Image previews use a separate HTTPS-only redirect policy with public DNS checks. Content is not uploaded to GoreeCloud.

See [Architecture](docs/ARCHITECTURE.md), [Features](docs/FEATURES.md), [Objectives](docs/OBJECTIVES.md), [Roadmap](docs/ROADMAP.md), [Security](SECURITY.md), the [CLI command reference](docs/CLI-COMMANDS.md) and the [test-only external Android app](qa/interop-fixture/README.md).

## Ecosystem obligations

The Android UI uses the shared [GoreeCloud UI 1.3.0](https://github.com/GoreeCloud/gc-ui/releases/tag/v1.3.0) library (MIT), pinned by checksum; this is not proof of visual acceptance. GoreeShield privacy and Wardveil cybersecurity are assessed as separate boundaries. GoreeCloud Identity and Mesh connectivity are not installed; anonymous offline functionality deliberately has no central sign-in dependency. No Anchor/Stable/MIPS acceptance is claimed.

Copyright 2026 GoreeCloud. Third-party credits and licenses are retained separately.
