# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A fork of RetroArch (circa 2015, libretro frontend) packaged as an **Android add-on for RetroBox / RetroX**, not as a standalone app. The APK (application id `retrobox.v2.retroarch`, or `retrobox.v2.retroarch32` for the 32-bit flavor; `sharedUserId="psychoworld.retrobox.v2"`) has no launcher activity; it is started by the RetroX host app via intents. Only the Android target is maintained. The other platform Makefiles and dirs (ps3, wii, psp1, qnx, msvc, apple, emscripten…) are upstream leftovers.

Fork-specific work is mostly in: `pkg/android/phoenix/` (Java front-end + JNI glue), `gfx/drivers/gl.c` and `gfx/video_viewport.c`/`gfx/video_driver.c` (bezels/static & blur backgrounds, shader switching, CRT/vertical-game aspect handling), `input/drivers/android_input.c`, `input/vkey/` (virtual keyboard), `configuration.c/.h`, `runloop.c`, `frontend/drivers/platform_android.c`.

## Build

On this branch the Android app is a Gradle project in `pkg/android/` (Android Gradle Plugin 8.10.1, Gradle 8.12 wrapper, same AGP as the sibling RetroX project). Gradle runs on JDK 17+ (Android Studio's bundled JBR, set in `.gradle/config.properties`); Java sources compile as Java 8. It was moved from the old Eclipse/ant layout in `android/phoenix/`, which no longer exists here. The modules are `:phoenix` (the app), `:appcompat` and `:googleplay`. The app follows the standard layout under `pkg/android/phoenix/src/main/` (`java/`, `res/`, `assets/`, `jni/`, `AndroidManifest.xml`).

```
cd pkg/android
./gradlew assembleArch64Debug        # or assembleArch32Debug
./gradlew assembleArch64Release      # signed release; same for Arch32
```

- **Flavors** (dimension `arch`): `arch64` (ABIs `x86`, `arm64-v8a`, id `retrobox.v2.retroarch`) and `arch32` (ABIs `x86`, `armeabi-v7a`, id `retrobox.v2.retroarch32`). Each flavor's `abiFilters` overrides `APP_ABI` in `Application.mk`.
- **Native code** is built by Gradle through `externalNativeBuild.ndkBuild` → `phoenix/src/main/jni/Android.mk`. That makefile points `RARCH_DIR` at the repo root (`../../../../../..`), so the C sources stay where they are at the top of the repo. Two shared libraries are produced:
  - `retroarch-activity`: the whole frontend, compiled as a **unity build** through `griffin/griffin.c`. Feature flags (`HAVE_*`) are set in `Android.mk` `LOCAL_CFLAGS`, not via `configure`. A new `.c` file must be `#include`d in `griffin/griffin.c` to be compiled.
  - `retroarch-jni`: small helper library (`apk-extract`) for `NativeInterface.extractArchiveTo`.
- **NDK**: pinned with `ndkVersion "25.2.9519653"` in `phoenix/build.gradle`, the last NDK that supports `minSdkVersion 19` (RetroX pins the same one). AGP 8.10's default NDK (27) refuses minSdk 19, so don't drop the pin without raising minSdk to 21. A stale `phoenix/build/.cxx` cache that points at a missing NDK causes `CXX1410`; delete that folder to fix it.
- `gradle.properties` keeps AGP 7 behavior (`android.defaults.buildfeatures.buildconfig`, `android.nonTransitiveRClass=false`, `android.nonFinalResIds=false`). The buildconfig option is deprecated and is removed in AGP 10.
- **Dependencies**: the RetroX/xtvapps libraries (`retrox:utils.android`, `xtvapps:priv.android`, `xtvapps:core.android`, `xtvapps:core`) are resolved from `mavenLocal()`. Publish them to the local Maven repo from their own projects before building. They replace the old `../../../retroxlibs/RetroXUtils` library reference.
- **Signing**: release signing reads the `SIGN_PSYCHO_*` properties (key alias, store file, passwords) from the user-level `~/.gradle/gradle.properties`, shared with the sibling RetroX project. Never commit signing values to the repo.
- **Versioning**: bump `versionCode`/`versionName` in `pkg/android/phoenix/build.gradle`. The `<uses-sdk>` and version values in `AndroidManifest.xml` are stale; Gradle's `minSdkVersion 19` / `targetSdkVersion 31` / `compileSdkVersion 31` take precedence.
- 64-bit support: the 64-bit flavor loads 64-bit cores. Some fixes were needed for this (joystick axis reading in `input/drivers_joypad/android_joypad.c`, forcing a JOYPAD device in `frontend/drivers/platform_android.c`).

There is no test suite in use.

## Architecture: how RetroX drives this add-on

- **Entry**: `RetroBoxWrapper` (Java) receives the launch intent from RetroX. It ignores repeated launches by comparing `RETROBOX_SIGNATURE` with the last one it saw. It copies cores from `RETROBOX_CORES_DIR` into private storage and regenerates the config file (`UserPreferences.updateConfigFile`). Then it forwards all extras to `RetroActivityFuture`, a `NativeActivity` that loads `retroarch-activity`.
- **Parameters in**: intent extras (`ROM`, `LIBRETRO`, `CONFIGFILE`, `SDCARD`, `IME`, `PLATFORM`, `CAN_SAVE`, `DISKS`, `SAVENAME_BASE`, `MAME`, …) are read by `RetroActivityIntent`/`RetroBoxMenu` and by the native side through JNI in `frontend/drivers/platform_android.c`. Most emulator settings come from the generated config file (`CONFIGFILE`). To add a new option, add a field to `settings` in `configuration.h`, a default in `config_set_defaults()`, and a `CONFIG_GET_*` line in `config_load_file()` in `configuration.c` (see the `video_crt_mode` commit as a template).
- **Commands back to native**: the in-game menu (`RetroBoxMenu.java`) calls static natives on `RetroActivityFuture` (`eventCommand`, `setSaveSlot`, `cheats*`). These are registered with `RegisterNatives` in `platform_android.c` (cheats implemented in `pkg/android/phoenix/src/main/jni/cheats/cheats.c`). Renaming or moving these Java classes breaks the JNI symbol names `Java_com_retroarch_browser_retroactivity_RetroActivityFuture_*`.
- UI theming (dialogs in `RetroBoxMenu`) uses theme values supplied by RetroX.
- Shader lists come from RetroX and can be switched at runtime. `dir_list_recursive.patch` saves the change used to list shaders recursively.
