# Project Operating Instructions (`AGENTS.md`)
> Inherits universal operating rules, tool routing, security boundaries, and delivery workflow from global `AGENTS.md`. Do not duplicate those rules here.

## 1. Run & Recover
- **Build & lint debug APK:** `.\gradlew assembleDebug lintDebug --stacktrace` (CI runs on Ubuntu with JDK 17 + Android SDK 35).
- **Release build:** Signed `arm64-v8a` APK via tag-triggered `.github/workflows/release.yml` (`RELEASE_KEYSTORE_BASE64`).
- **Smoke check:** Assert an APK exists under `app/build/outputs/apk/debug/` and verify on target Realme 6 (RMX2001).

## 2. Repository Identity & Stack
- **Project Name:** Volume Manager
- **Verification Mode:** `GitHub-First (Remote Configured)` — `origin` is `https://github.com/Mostakim2005/volume-manager.git`; verification runs in GitHub Actions without installing Android SDK locally.
- **Runtime / Stack:** Kotlin 1.9.24 on JDK 17, Gradle 8.7 (wrapper included), AGP 8.5.2, Android SDK platform 35 + build-tools 35.0.0; XML layouts + ViewBinding, Material Components 1.12.0, AppCompat 1.7.0, `AccessibilityService` (`TYPE_ACCESSIBILITY_OVERLAY`), Quick Settings `TileService`.
- **Target OS / Build Output:** Android `minSdk 23` / `targetSdk 33` / `compileSdk 35`, tuned for Realme 6 (RMX2001) Realme UI 1.0/2.0 (Android 10/11). Offline only (zero `INTERNET` permission).
- **Shared Libraries & Local Ports:** None.

## 3. Verification & Build Commands
*(Mirrored in `.github/workflows/ci.yml` on push/PR.)*
- **Build:** `.\gradlew assembleDebug`
- **Static Analysis / Lint:** `.\gradlew lintDebug` (no ktlint/detekt configured).
- **Unit / UI Tests:** None configured (verified via `assembleDebug` + `lintDebug` and manual device checks).
- **Structure & Doc Parity:** `python scripts/validate-repo.py`.

## 4. Repository Layout
- `.github/workflows/` — `ci.yml` (push/PR build + lint + doc parity) and tag-triggered `release.yml`.
- `app/src/main/java/com/volumemanager/` — `MainActivity`, `VolumeAccessibilityService`, `VolumeTileService`, `PanelLaunchActivity`, `VolumeManagerApp`.
- `app/src/main/java/com/volumemanager/overlay/` — `FloatingButtonOverlay`.
- `app/src/main/java/com/volumemanager/util/` — `SystemVolumeHelper`, `OverlayPrefs`, `Permissions`, `RealmeSettings`, `CrashReporter`.
- `app/src/main/res/` — DayNight XML layouts, drawables, `accessibility_service_config.xml`, values, launcher icons.
- `scripts/` — `validate-repo.py`, `report-ci-failure.py`.
- `docs/` — Plain Markdown documentation (`PRODUCT.md`, `ARCHITECTURE.md`, `DECISIONS_AND_TRAPS.md`). Never put HTML inside `docs/`.
- **Legacy branch:** Full custom vertical slider edition (`v1.4.0`) lives on `archive/full-custom-panel`.

## 5. Critical Trap Warnings
*(Full rationale and code anchors live in `docs/DECISIONS_AND_TRAPS.md`.)*
- **SharedPreferences WeakReference Drops Anonymous Listeners:** Keep `prefListener` as a strong member field and unregister it in `cleanup()`.
- **AudioManager AdjustVolume Cannot Dismiss SystemUI Slider:** Tap opens Realme's slider; only an outside tap or timeout dismisses it.
- **Service Status Pill Inferring State From Settings Only:** Combine `isAccessibilityServiceEnabled` with `VolumeAccessibilityService.isConnected`.
- **Android 11 Service WindowMetrics Crash In Multi-Window / PiP:** Resolve `DisplayMetrics` first inside `screenSize()`.
- **Android 10+ Back Gesture Edge Collision:** Re-apply `setSystemGestureExclusionRects()` after every show, resize, and snap.
- **Dynamic Receiver Flags on API 33+:** Always pass `Context.RECEIVER_EXPORTED` for system broadcasts on API 33+.
- **Literal Percent Signs In Strings:** Keep `formatted="false"` on static percent labels and escape format args as `%1$d%%`.
- **Tight Touch Slop Swallowing Taps:** Calibrate drag threshold with `scaledTouchSlop`, never a hardcoded pixel value.
- **Ephemeral CI Keystore Breaks Over-The-Air Updates:** Keep the permanent keystore in `RELEASE_KEYSTORE_BASE64`.
- **Google Play Protect Warning & Offline Trust:** Never add `INTERNET` and never set `canRetrieveWindowContent="true"`.
