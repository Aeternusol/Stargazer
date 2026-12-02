# Stargazer

Stargazer is an Android app that uses [Shizuku](https://shizuku.rikka.app/) to edit Roblox FFlags (client settings) for better performance, without root.

## Non-destructive by design

Stargazer is built so you can always get back to a clean state.

- **Your own flags are preserved.** When you tap Apply, Stargazer reads the existing `ClientAppSettings.json`, changes only the keys it manages, and writes the rest back untouched.
- **Remove all only removes what Stargazer added.** That means the built-in tweaks, imported packs, and custom flags added through the app. Flags you added by hand outside the app are kept. The one exception is a hand-added flag that has the same name as a flag Stargazer manages, which Stargazer treats as its own.
- **If nothing is left, the file is deleted.** After Remove all, an empty flags file is removed rather than left behind.
- **The FPS property is reset.** Turning off Uncap FPS (or removing everything) sets the system property back to `false`.
- **You choose whether Roblox restarts.** Every action asks first, with "Continue & restart", "Continue, no restart", or "Cancel".

## Screenshots

<!--
  Add screenshots to docs/screenshots/ and replace this comment with something like:

  <p align="center">
    <img src="docs/screenshots/home.png" width="250" alt="Stargazer home screen">
    <img src="docs/screenshots/tweaks.png" width="250" alt="Tweaks">
    <img src="docs/screenshots/packs.png" width="250" alt="Flag packs and custom flags">
  </p>
-->

_Screenshots coming soon._

## Features

- Unlock the frame rate cap
- FPS counter overlay
- Gray sky, no grass, no shadows, and low texture quality toggles
- Flag packs: import a JSON flag file from the clipboard and switch it on or off
- Custom flags: paste, import, or export FFlag JSON
- View the current flags file at any time
- 6 built-in color themes

## Tweaks and the FFlags they control

Each toggle writes the flags below to `ClientAppSettings.json`. These match the values in `MainActivity.kt`.

| Toggle | Flag | Value |
| --- | --- | --- |
| **Uncap FPS** | `DFIntTaskSchedulerTargetFps` | `9999` |
| | `FFlagEnableAndroidVsync` | `false` |
| | `FFlagTaskSchedulerLimitTargetFpsTo2402` | `false` |
| **FPS counter** | `FFlagDebugDisplayFPS` | `true` |
| **Gray sky** | `FFlagDebugSkyGray` | `true` |
| **Remove grass** | `FIntFRMMinGrassDistance` | `0` |
| | `FIntFRMMaxGrassDistance` | `0` |
| **Disable shadows** (best effort) | `DFFlagDebugPauseVoxelizer` | `true` |
| **Low textures** | `DFFlagTextureQualityOverrideEnabled` | `true` |
| | `DFIntTextureQualityOverride` | `0` |

Uncap FPS also sets the Android system property `debug.graphics.game_default_frame_rate.disabled` to `true`.

## Flag packs and custom flags

- **Packs:** copy a JSON flag file, tap **Import from clipboard**, and it is saved as a pack you can toggle. Long-press a pack to delete it. The importer is lenient: if the JSON was cut off while copying, it still picks out every complete `"Name": value` pair.
- **Custom flags:** paste a JSON object (or bare `"Name": value,` lines), or import a `.json` or text file (up to 64 KB). **Export** saves the current flags file as `stargazer-flags.json`.
- **Valid flags:** names may contain only letters, digits, and underscores. Values must be `true`/`false`, a number, or a string.
- **Priority when they overlap:** packs are applied first, then custom flags, then the built-in tweaks. A later layer wins.

## Requirements

- Android 8.0 (API 26) or newer
- [Shizuku](https://shizuku.rikka.app/) running with permission granted
- Roblox installed (`com.roblox.client`)

## Usage

1. Start Shizuku.
2. Open Stargazer and grant it Shizuku permission.
3. Toggle the tweaks you want, enable any packs, and tap **Apply**.
4. Choose whether to restart Roblox. The flags take effect the next time Roblox starts.

To undo everything, tap **Remove all**. Use **View flags** to see exactly what is currently in the flags file.

## How it works

Stargazer runs shell commands through Shizuku to write `ClientAppSettings.json` to `/data/local/tmp`, sets the `debug.graphics.game_default_frame_rate.disabled` system property, and optionally force-stops Roblox so it restarts with the new flags. The file is written to a temporary name and moved into place, so a failed write won't leave a half-written file. Nothing is modified permanently.

## Build

1. Install the Android SDK (compileSdk 35).
2. Run `./gradlew assembleDebug`, or open the project in Android Studio.
3. The APK is generated at `app/build/outputs/apk/debug/app-debug.apk`.

## Disclaimer

This project is not affiliated with Roblox Corporation. Modifying client
settings may violate the Roblox Terms of Use. Use at your own risk.

## License

[MIT](LICENSE)
