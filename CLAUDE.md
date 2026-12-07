# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A fork of RetroArch (circa 2015, libretro frontend) packaged as an **Android add-on for RetroBox / RetroX**, not as a standalone app. The APK (`package="retrobox.v2.retroarch"`, `sharedUserId="psychoworld.retrobox.v2"`) has no launcher activity; it is started by the RetroX host app via intents. Only the Android target is maintained. The other platform Makefiles and dirs (ps3, wii, psp1, qnx, msvc, apple, emscripten…) are upstream leftovers.

Fork-specific work is mostly in: `android/phoenix/` (Java front-end + JNI glue), `gfx/drivers/gl.c` and `gfx/video_viewport.c`/`gfx/video_driver.c` (bezels/static & blur backgrounds, shader switching, CRT/vertical-game aspect handling), `input/drivers/android_input.c`, `input/vkey/` (virtual keyboard), `configuration.c/.h`, `runloop.c`, `frontend/drivers/platform_android.c`.

## Build

The native code is built with the NDK from `android/phoenix/jni/` (README.retroboxtv says it was tested with ndk-10d):

```
cd android/phoenix/jni && ndk-build            # NDK_DEBUG=1 for -O0 -g
TARGET_ABIS=armeabi-v7a ndk-build              # override default ABIs (armeabi-v7a x86)
```

Two shared libraries are produced by `jni/Android.mk`:
- `retroarch-activity`: the whole frontend, compiled as a **unity build** through `griffin/griffin.c`. Feature flags (`HAVE_*`) are set in `Android.mk` `LOCAL_CFLAGS`, not via `configure`. A new `.c` file must be `#include`d in `griffin/griffin.c` to be compiled.
- `retroarch-jni`: small helper library (`apk-extract`) for `NativeInterface.extractArchiveTo`.

The Java side was originally an Eclipse/ant project (`project.properties`, `build.xml`). It depends on `libs/appcompat`, `libs/googleplay` and `../../../retroxlibs/RetroXUtils`, a sibling repo outside this one. Release builds are currently done with Android Studio/Gradle from a project that lives outside this repo. `pkg/` is untracked Gradle/IDE build output (APKs in `pkg/android/phoenix/release`), not source.

Versioning: bump `android:versionCode`/`versionName` in `android/phoenix/AndroidManifest.xml` (commits titled "Bump version for release").

There is no test suite in use.

## Architecture: how RetroX drives this add-on

- **Entry**: `RetroBoxWrapper` (Java) receives the launch intent from RetroX. It ignores repeated launches by comparing `RETROBOX_SIGNATURE` with the last one it saw. It copies cores from `RETROBOX_CORES_DIR` into private storage and regenerates the config file (`UserPreferences.updateConfigFile`). Then it forwards all extras to `RetroActivityFuture`, a `NativeActivity` that loads `retroarch-activity`.
- **Parameters in**: intent extras (`ROM`, `LIBRETRO`, `CONFIGFILE`, `SDCARD`, `IME`, `PLATFORM`, `CAN_SAVE`, `DISKS`, `SAVENAME_BASE`, `MAME`, …) are read by `RetroActivityIntent`/`RetroBoxMenu` and by the native side through JNI in `frontend/drivers/platform_android.c`. Most emulator settings come from the generated config file (`CONFIGFILE`). To add a new option, add a field to `settings` in `configuration.h`, a default in `config_set_defaults()`, and a `CONFIG_GET_*` line in `config_load_file()` in `configuration.c` (see the `video_crt_mode` commit as a template).
- **Commands back to native**: the in-game menu (`RetroBoxMenu.java`) calls static natives on `RetroActivityFuture` (`eventCommand`, `setSaveSlot`, `cheats*`). These are registered with `RegisterNatives` in `platform_android.c` (cheats implemented in `android/phoenix/jni/cheats/cheats.c`). Renaming or moving these Java classes breaks the JNI symbol names `Java_com_retroarch_browser_retroactivity_RetroActivityFuture_*`.
- Shader lists come from RetroX and can be switched at runtime. `dir_list_recursive.patch` saves the change used to list shaders recursively.
