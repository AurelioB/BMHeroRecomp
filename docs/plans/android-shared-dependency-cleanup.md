# BMHero Android Shared Dependency Cleanup

Date: 2026-05-27

Goal: keep RT64 and reusable dependencies common across N64 Android ports instead of accumulating BMHero-only dependency forks.

## What was checked

Compared BMHeroRecomp dirty dependency trees against BanjoRecomp dependency trees:

- `lib/N64ModernRuntime`
- `lib/RecompFrontend`
- `lib/rt64`
- `lib/rt64/src/contrib/nativefiledialog-extended`
- `lib/rt64/src/contrib/plume`
- `lib/bmhero`

Raw audit snapshot: `docs/plans/android-dependency-cleanup-audit.md`.

## Immediate cleanup performed

### Removed app-specific JNI from Plume dependency

Before cleanup, BMHero's Plume dependency exported a package-specific JNI symbol:

- `Java_io_github_bmherorecomp_BMHeroSDLActivity_nativeSetAndroidSurfaceReady`

That is bad for a shared dependency because every port would need a different Plume edit.

Changed it to a generic dependency API in Plume:

- `extern "C" void plume_set_android_surface_ready(int ready)`

Then moved the package-specific JNI bridge into BMHero app code:

- `src/main/main.cpp`
  - `Java_io_github_bmherorecomp_BMHeroSDLActivity_nativeSetAndroidSurfaceReady(...)`
  - calls `plume_set_android_surface_ready(...)`

Verification:

- Build passed.
- Grep found no `BMHeroSDLActivity` / `Java_io_github_bmherorecomp` symbols inside `lib/rt64`, `lib/RecompFrontend`, or `lib/N64ModernRuntime`.
- APK still contains the correct app-level JNI symbol in `libmain.so`.

### Restored missing generic include

Added `<cstdlib>` back to `RecompFrontend/recompui/src/base/ui_launcher.cpp` because the generic `RECOMP_AUTO_ROM_PATH` path uses `getenv()`.

## Dependency classification

### N64ModernRuntime

Dirty files:

- `ultramodern/include/ultramodern/ultramodern.hpp`
- `ultramodern/src/events.cpp`

Classification: generic Android/runtime lifecycle fix.

Purpose:

- `ultramodern::set_app_paused(bool)`
- `ultramodern::is_app_paused()`
- VI thread pause gate while app is inactive

Status vs BanjoRecomp:

- File contents now match BanjoRecomp for these files.
- BMHero still shows dirty because its submodule base commit differs from Banjo's checked dependency commit.

Action:

- Commit this once in the shared N64ModernRuntime Android branch/fork.
- Point both BMHero and Banjo at that commit.

### RecompFrontend

Dirty files:

- `lib/SlotMap/slot_map.h`
- `recompinput/CMakeLists.txt`
- `recompui/CMakeLists.txt`
- `recompui/src/base/ui_launcher.cpp`
- `recompui/src/util/file.cpp`

Classification:

- `SlotMap`: generic Android/API compatibility (`posix_memalign` instead of `aligned_alloc`).
- CMake SDL include changes: generic Android build support.
- `ui_launcher.cpp`: generic auto-ROM seam using `RECOMP_AUTO_ROM_PATH`; app decides whether to set it.
- `file.cpp`: generic Android program path seam using `APP_PROGRAM_PATH`; app decides whether to set it.

Status vs BanjoRecomp:

- SlotMap and CMake files match BanjoRecomp.
- `ui_launcher.cpp` differs only by the restored `<cstdlib>` include.
- `file.cpp` is BMHero-only relative to current BanjoRecomp checkout; it is still a generic Android dependency fix and should be made common.

Action:

- Commit these in shared RecompFrontend Android branch/fork.
- Prefer keeping env-var seams generic; keep ROM asset packaging and package-specific policy in each app repo.

### RT64

Dirty files:

- `CMakeLists.txt`
- `src/common/rt64_user_paths.cpp`
- `src/hle/rt64_application_window.cpp`
- `src/hle/rt64_rsp.cpp`
- `src/render/rt64_texture_cache.cpp`
- `src/contrib/nativefiledialog-extended`
- `src/contrib/plume`

Classification:

Generic/shared:

- Android host DXC selection in `CMakeLists.txt`.
- SDL/Vulkan Android enablement.
- Android app-private RT64 paths in `rt64_user_paths.cpp`.
- Android/SDL-safe window behavior in `rt64_application_window.cpp`.
- JSON parsing robustness in `rt64_texture_cache.cpp`.
- Plume Android surface lifecycle handling, now with generic setter instead of app-specific JNI.
- Nativefiledialog null backend for Android builds.

Needs explicit review before sharing:

- `src/hle/rt64_rsp.cpp`

Why:

- This contains BMHero visual-effect/lighting work:
  - `viewProjRotationMatrix`
  - transforms directional lights/lookAt vectors through that matrix
  - Android-only `G_TEXTURE_GEN` behavior that treats texture-gen as active without requiring `G_LIGHTING`
- It may be a real RT64 correctness fix, but it is the riskiest dependency change because it can alter rendering in every game.

Action:

- Do not bury this as a casual BMHero dependency edit.
- Either:
  1. promote it to the shared RT64 Android branch after regression-testing Banjo and at least one other candidate, or
  2. redesign the BMHero visual-effect fix so the game-side patch/display-list path carries the workaround and common RT64 stays unchanged.

### nativefiledialog-extended

Dirty files:

- `CMakeLists.txt`
- `src/CMakeLists.txt`
- `src/nfd_null.cpp` (untracked)

Classification: generic Android/null-backend dependency fix.

Status vs BanjoRecomp:

- File contents match BanjoRecomp's checked dependency.
- BMHero still shows dirty because the base commit/pointer differs.

Action:

- Commit once in shared nativefiledialog branch/fork or maintain as a patch overlay used by all ports.

### Plume

Dirty files:

- `CMakeLists.txt`
- `plume_render_interface_types.h`
- `plume_vulkan.cpp`

Classification: generic Android Vulkan/surface lifecycle fix.

Cleanup performed:

- Removed BMHero package-specific JNI from Plume.
- Exposed a generic C setter instead.

Status vs BanjoRecomp:

- Most Android surface lifecycle code matches BanjoRecomp.
- Current difference is intentional cleanup: generic setter instead of app-specific Banjo/BMHero JNI symbol.

Action:

- Apply the same generic setter cleanup to Banjo's Plume checkout before publishing the shared dependency branch.

### lib/bmhero

Dirty files:

- `src/unk_bin_0_2.c`

Classification: game-specific BMHero visual-effect patch.

Action:

- Keep in BMHero/decomp/game-side area. Do not move to shared dependencies.

### Top-level BMHero app repo

App-specific changes are appropriate here:

- Android Gradle project and Java package/resources.
- `src/android/` probes.
- BMHero `src/main/main.cpp` JNI bridges and audio lifecycle glue.
- BMHero CMake glue.
- BMHero `patches/required_patches.c` visual-effect/runtime patches.
- `.hermes.md` and documentation.

## Remaining cleanup risks

1. `lib/N64ModernRuntime/N64Recomp` appears as an untracked nested repo with `build-host/` inside it. Treat as generated/local build state unless proven otherwise. It should not be committed as accidental dirt.
2. `rt64/src/hle/rt64_rsp.cpp` is the only dependency edit that may be BMHero-specific. It needs a deliberate decision.
3. BMHero and Banjo dependency submodule base commits differ, so many identical file contents still show as dirty in BMHero. The fix is shared dependency branches/pointers, not copying more ad-hoc edits.

## Verification run

Build command:

```sh
source ~/.config/android-build-env.sh
gradle -p android --no-daemon :app:assembleDebug -PbmheroBundleDevRoms=true
```

Result:

- `BUILD SUCCESSFUL`
- APK: `android/app/build/outputs/apk/debug/app-debug.apk`
- SHA256: `02e8fe96c058eb07ddb652fb17bbe232a3cab9e024f57defe596e43d1627886a`

Checks:

```sh
grep -R "Java_io_github_bmherorecomp\|BMHeroSDLActivity" -n lib/rt64 lib/RecompFrontend lib/N64ModernRuntime
```

Result: no matches.

## Recommended next order

1. Decide on `rt64_rsp.cpp`: shared RT64 fix vs BMHero-side workaround.
2. Create or update shared Android branches/forks for:
   - N64ModernRuntime
   - RecompFrontend
   - RT64
   - Plume
   - nativefiledialog-extended
3. Commit deepest dependencies first:
   - nativefiledialog / Plume
   - RT64 recording child pointers
   - N64ModernRuntime / RecompFrontend
   - BMHero top-level recording dependency pointers
4. Apply Plume generic setter cleanup to Banjo as well.
5. Point Banjo and BMHero at the same dependency commits.
6. Run one Banjo smoke test and one BMHero smoke test from the shared dependency stack.
