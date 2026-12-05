# System Architecture & Visual Flows (`ARCHITECTURE.md`)
> Single living visual map of how the OS-bound Accessibility overlay, Quick Settings shade-collapse launcher, shared preferences, and Realme setup UI work together. *(Build and test commands live in root `AGENTS.md`.)*

## 1. High-Level Visual System Map
* **Plain-English Overview:** Android binds the Accessibility service whenever the user enables it, and that service hosts one floating squircle window directly on top of other apps with no notification. Tapping the squircle asks `AudioManager` to show Realme UI's own volume dialog, while dragging it moves and edge-snaps it, saving the dock position to `SharedPreferences`. A Quick Settings tile and the in-app screen reach the same system dialog through a translucent activity, and all settings flow back into the running service through one shared preference listener.

```mermaid
flowchart TB
    classDef service fill:#FFF7ED,stroke:#EA580C,color:#9A3412
    classDef ui fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
    classDef system fill:#ECFDF5,stroke:#059669,color:#065F46
    classDef storage fill:#F8FAFC,stroke:#64748B,color:#0F172A

    subgraph Legend["Legend (Color Guide)"]
        direction LR
        L1[Orange = OS-Bound Service]:::service
        L2[Blue = UI / Activity / Overlay]:::ui
        L3[Green = SystemUI / Android API]:::system
        L4[Slate = Local Storage / Prefs]:::storage
    end

    ACC[VolumeAccessibilityService]:::service -->|owns| FBO[FloatingButtonOverlay]:::ui
    FBO -->|TYPE_ACCESSIBILITY_OVERLAY| HANDLE[Resizable Squircle Button]:::ui
    HANDLE -->|Tap| HELPER[SystemVolumeHelper]:::system
    HANDLE -->|Drag / Hold + Snap| PREFS[OverlayPrefs SharedPreferences]:::storage
    PREFS -.->|OnSharedPreferenceChange| ACC

    ACT[MainActivity] -->|Toggle / Size / Opacity| PREFS
    ACT -->|Test Tap| HELPER
    ACT -->|Deep Links| OEM[Realme / Accessibility Settings]:::system

    QS[VolumeTileService] -->|startActivityAndCollapse| LAUNCH[PanelLaunchActivity]:::ui
    LAUNCH -->|180 ms delay| HELPER
    HELPER -->|adjustVolume FLAG_SHOW_UI| SYSUI[Realme Native Volume Slider]:::system

    APP[VolumeManagerApp] -->|installs| CRASH[CrashReporter filesDir]:::storage
```

## 2. Tech Stack & Why We Chose It

| Layer | Tool / Library | Plain-English Reason Why |
| :--- | :--- | :--- |
| Language / Build | Kotlin 1.9.24, Gradle 8.7, AGP 8.5.2, JDK 17 | Modern Kotlin plus a wrapper-pinned Gradle build that reproduces identically on CI and on any machine with the Android toolchain. |
| UI | XML layouts + ViewBinding, Material Components 1.12.0, AppCompat 1.7.0 | One small screen and one overlay layout; ViewBinding removes `findViewById` casts while Material supplies the switch, seekbar, and type styles. |
| Overlay Host | `AccessibilityService` + `TYPE_ACCESSIBILITY_OVERLAY` | Draws above other apps with zero notifications, no `SYSTEM_ALERT_WINDOW`, and no `"displaying over other apps"` banner. |
| Volume Control | `AudioManager.adjustVolume(ADJUST_SAME, FLAG_SHOW_UI)` | Delegates volume mutation to Realme's own `SystemUI` dialog, so every stream and DND state behaves exactly as the OS intends. |
| Quick Settings | `TileService` + translucent `PanelLaunchActivity` | A zero-battery tile that collapses the shade without a resident service or a restricted `ACTION_CLOSE_SYSTEM_DIALOGS` broadcast. |
| Persistence | `SharedPreferences` (`volume_manager_prefs`) | Five tiny scalars; no database, no I/O thread, and `OnSharedPreferenceChange` gives free live updates to the service. |
| Diagnostics | `CrashReporter` writing to `filesDir` | Offline bug reports on a sideloaded app that deliberately declares no `INTERNET` permission. |

## 3. Core Subsystems & Visual Feature Flows
*(Update diagrams here in place whenever a subsystem or feature flow changes—no separate visual changelog needed.)*

### Accessibility Overlay & Touch Controller
`VolumeAccessibilityService` binds `FloatingButtonOverlay` with zero notifications, rendering a resizable squircle that triggers `AudioManager.FLAG_SHOW_UI` on tap and snaps to screen edges on drag.
* **Plain-English Walkthrough:** The OS calls the service, which builds one floating window and restores the last dock side and height. Touches are classified into tap, drag, or hold; taps ask the system for the volume dialog, while drags move the window and snap it to the nearest edge before saving the new position.
* `VolumeAccessibilityService.onServiceConnected()` marks `isConnected = true`, initializes `FloatingButtonOverlay`, registers a strongly-referenced `OnSharedPreferenceChangeListener` on `OverlayPrefs`, and listens for `ACTION_CONFIGURATION_CHANGED` (`Context.RECEIVER_EXPORTED` on API 33+).
* `accessibility_service_config.xml` sets `android:canRetrieveWindowContent="false"` and requests zero accessibility event types so the service reads no screen content and incurs zero idle event wakeups.
* `FloatingButtonOverlay` creates a `TYPE_ACCESSIBILITY_OVERLAY` window (`FLAG_NOT_FOCUSABLE or FLAG_NOT_TOUCH_MODAL or FLAG_LAYOUT_IN_SCREEN`) sized dynamically to `36`/`48`/`56 dp`, scaled icon (`0.44x`), restored to the saved edge and vertical fraction, and excluded from Android 10+ Back gestures via `systemGestureExclusionRects`.
* **Code Anchors:**
  * `app/src/main/java/com/volumemanager/VolumeAccessibilityService.kt :: onServiceConnected`
  * `app/src/main/java/com/volumemanager/VolumeAccessibilityService.kt :: onConfigurationChanged`
  * `app/src/main/java/com/volumemanager/VolumeAccessibilityService.kt :: cleanup`
  * `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: applyPreferences`
  * `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: show`
  * `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: attachHandleTouch`
  * `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: snapToEdge`
  * `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: screenSize`
  * `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: updateGestureExclusion`
  * `app/src/main/res/xml/accessibility_service_config.xml`
  * `app/src/main/res/layout/floating_handle.xml`

### Quick Settings Shade Collapse Launcher
Shared `SystemVolumeHelper` summons Realme's native system volume dialog from both the floating button and the zero-battery Quick Settings `Volume` tile via `PanelLaunchActivity`.
* **Plain-English Walkthrough:** The tile cannot show a dialog while the shade is still open, so it starts an invisible activity that closes the shade, waits 180 ms, asks `AudioManager` for the system slider, and finishes before the user notices any screen change.
* `SystemVolumeHelper.showSystemVolumeUi()` acquires `AudioManager` and calls `adjustVolume(AudioManager.ADJUST_SAME, AudioManager.FLAG_SHOW_UI)`.
* `VolumeTileService` (`BIND_QUICK_SETTINGS_TILE`) launches translucent, empty-task `PanelLaunchActivity` via `startActivityAndCollapse()` (API 34+ `PendingIntent` overload and legacy `Intent` overload).
* `PanelLaunchActivity` waits `180 ms` for SystemUI's Quick Settings shade to collapse, triggers `SystemVolumeHelper.showSystemVolumeUi()`, and finishes immediately without animation.
* **Code Anchors:**
  * `app/src/main/java/com/volumemanager/util/SystemVolumeHelper.kt :: showSystemVolumeUi`
  * `app/src/main/java/com/volumemanager/VolumeTileService.kt :: onStartListening`
  * `app/src/main/java/com/volumemanager/VolumeTileService.kt :: onClick`
  * `app/src/main/java/com/volumemanager/PanelLaunchActivity.kt :: onCreate`

### Preferences & Main Launcher UI
`MainActivity` provides an instant visibility toggle, size presets (`36`/`48`/`56 dp`), live idle-opacity `SeekBar` (`15%`–`100%`), honest service status, and Realme/Accessibility setup shortcuts.
* **Plain-English Walkthrough:** The app screen writes five small preference values and never talks to the overlay directly; Android broadcasts the change and the running service redraws itself. The status pill combines the system setting with the live in-memory binding flag so a killed service is reported as needing a restart instead of pretending to run.
* `OverlayPrefs` wraps `"volume_manager_prefs"` for `button_enabled`, `size_dp`, `idle_opacity_percent`, `dock_right`, and `dock_y_fraction`.
* `MainActivity` observes `VolumeAccessibilityService.onConnectionChanged`, guards programmatic widget updates with `isUpdatingUi`, and reflects four distinct states (`Active • Running`, `Button Hidden`, `Restart Needed`, `Setup Required`).
* `Permissions` verifies both `AccessibilityManager.getEnabledAccessibilityServiceList()` and `Settings.Secure.ENABLED_ACCESSIBILITY_SERVICES`, and builds a highlighted Accessibility Settings intent (`:settings:fragment_args_key`).
* **Code Anchors:**
  * `app/src/main/java/com/volumemanager/util/OverlayPrefs.kt :: isButtonEnabled`
  * `app/src/main/java/com/volumemanager/util/OverlayPrefs.kt :: saveDockPosition`
  * `app/src/main/java/com/volumemanager/util/OverlayPrefs.kt :: registerListener`
  * `app/src/main/java/com/volumemanager/MainActivity.kt :: onCreate`
  * `app/src/main/java/com/volumemanager/MainActivity.kt :: updateStatus`
  * `app/src/main/java/com/volumemanager/util/Permissions.kt :: isAccessibilityServiceEnabled`
  * `app/src/main/java/com/volumemanager/util/Permissions.kt :: accessibilitySettingsIntent`
  * `app/src/main/java/com/volumemanager/util/RealmeSettings.kt :: openAccessibilitySettings`
  * `app/src/main/java/com/volumemanager/util/RealmeSettings.kt :: openAutoLaunch`
  * `app/src/main/java/com/volumemanager/util/RealmeSettings.kt :: openAppBatteryManagement`
  * `app/src/main/res/layout/activity_main.xml`

### Offline Diagnostics & Survival Helpers
`VolumeManagerApp` installs offline crash/event logging on process start, writing stack traces and rolling diagnostics to `filesDir` with zero network permissions.
* **Plain-English Walkthrough:** Every process start installs a handler; if the app dies, the stack trace and a short event log are written to private storage, and Copy/Share in the app turns them into one plain-text report the user can paste anywhere.
* **Code Anchors:**
  * `app/src/main/java/com/volumemanager/VolumeManagerApp.kt :: onCreate`
  * `app/src/main/java/com/volumemanager/util/CrashReporter.kt :: install`
  * `app/src/main/java/com/volumemanager/util/CrashReporter.kt :: buildFullBugReport`

### GitHub Actions Verification Pipeline
GitHub Actions builds and lints on every push/PR to `main`/`master`, validates documentation parity in the same job, and gates signed `arm64-v8a` releases on passing `lintDebug`.
* **Plain-English Walkthrough:** `ci.yml` installs only the two SDK packages this project needs, runs `assembleDebug` plus `lintDebug`, then a Stage 9 script that rejects UTF-8 BOMs, malformed doc headers, broken `[TYPE: Slug]` cross-links, and dead `path :: symbol` anchors. A failing run publishes a patch-ready Markdown report as an artifact. `release.yml` runs the lint gate again before signing an `arm64-v8a` APK from tag-triggered `v*` pushes.
* **Code Anchors:**
  * `.github/workflows/ci.yml`
  * `.github/workflows/release.yml`
  * `app/build.gradle.kts`

## 4. End-to-End Feature Flows

### Floating Handle Tap To Native Slider
A single tap on the floating squircle asks `AudioManager` to display Realme's own system volume dialog directly, with no custom panel in between.
* **Plain-English Walkthrough:** The touch listener records where the finger landed, and if it lifts before moving past the platform touch slop and before the hold delay fires, it is a tap. The overlay then calls the shared volume helper, which asks `AudioManager` to show the system dialog; nothing about the volume level is written by this app.
* **Code Anchors:**
  * `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: attachHandleTouch`
  * `app/src/main/java/com/volumemanager/util/SystemVolumeHelper.kt :: showSystemVolumeUi`

### Drag Hold Reposition And Edge Snap
Dragging (or holding ~280 ms) lifts the handle into reposition mode, moves it within screen bounds, then animates a 180 ms snap to the nearest edge and saves the dock side and vertical fraction.
* **Plain-English Walkthrough:** Movement past the scaled touch slop, or a 280 ms hold, switches the handle into reposition mode and wakes it to full opacity with a haptic tick. On finger-up the overlay computes the nearest horizontal edge, animates the window there over 180 ms, and writes `dock_right` plus `dock_y_fraction` so the next service start restores the same spot.
* **Code Anchors:**
  * `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: attachHandleTouch`
  * `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: snapToEdge`
  * `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: applyDockPosition`
  * `app/src/main/java/com/volumemanager/util/OverlayPrefs.kt :: saveDockPosition`

### Quick Settings Tile To Shade Collapse
Tapping the Quick Settings `Volume` tile launches a translucent empty-task activity that lets the shade collapse, then shows the native volume dialog and disappears.
* **Plain-English Walkthrough:** The tile cannot draw over an open shade, so it starts an invisible activity with an empty task. That activity waits 180 ms for SystemUI to finish collapsing, calls the same volume helper the floating button uses, suppresses its own transition animation, and finishes immediately.
* **Code Anchors:**
  * `app/src/main/java/com/volumemanager/VolumeTileService.kt :: onClick`
  * `app/src/main/java/com/volumemanager/PanelLaunchActivity.kt :: onCreate`
  * `app/src/main/java/com/volumemanager/util/SystemVolumeHelper.kt :: showSystemVolumeUi`

### Live Preference Propagation
Every in-app control writes one `SharedPreferences` value, and the running overlay re-reads all of them through a single strongly-held listener so changes appear without a restart.
* **Plain-English Walkthrough:** The switch, size buttons, and opacity seekbar write `button_enabled`, `size_dp`, and `idle_opacity_percent`. `MainActivity` guards its own programmatic widget updates with `isUpdatingUi` to avoid write loops, while the service's listener calls `FloatingButtonOverlay.applyPreferences()` to show, hide, resize, or re-dim the handle immediately.
* **Code Anchors:**
  * `app/src/main/java/com/volumemanager/MainActivity.kt :: onCreate`
  * `app/src/main/java/com/volumemanager/util/OverlayPrefs.kt :: setSizeDp`
  * `app/src/main/java/com/volumemanager/util/OverlayPrefs.kt :: registerListener`
  * `app/src/main/java/com/volumemanager/VolumeAccessibilityService.kt :: prefListener`
  * `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: applyPreferences`

## 5. Design Rationale (Accessibility Overlay vs. Foreground Service)

```mermaid
flowchart LR
    classDef chosen fill:#ECFDF5,stroke:#059669,color:#065F46
    classDef archived fill:#FFF7ED,stroke:#EA580C,color:#9A3412

    subgraph Legend["Legend (Color Guide)"]
        direction LR
        C[Green = Active on main]:::chosen
        A[Orange = Archived branch]:::archived
    end

    ACC[AccessibilityService + FLAG_SHOW_UI]:::chosen -->|Zero notifications + OS volume dialog| ROBUST[Works across all apps on Realme UI]:::chosen
    FGS[ForegroundService + Custom Panel]:::archived -->|40% shade card + OEM background kills| ARCH[Preserved on archive/full-custom-panel]:::archived
```

* **Why AccessibilityService + Native Slider:** Eliminates `SYSTEM_ALERT_WINDOW`, `POST_NOTIFICATIONS`, `FOREGROUND_SERVICE`, `ACCESS_NOTIFICATION_POLICY`, custom `RemoteViews` notifications, and Android's `"displaying over other apps"` banner while delegating actual volume mutation directly to `SystemUI`.

## 6. Recipes: How to Add New Things Safely
* **To change button preset sizes or idle opacity limits:**
  1. Edit `SIZE_COMPACT_DP`/`SIZE_STANDARD_DP`/`SIZE_LARGE_DP` or `MIN_IDLE_OPACITY`/`MAX_IDLE_OPACITY` in `app/src/main/java/com/volumemanager/util/OverlayPrefs.kt`.
  2. Update the layout labels and `default_opacity_text` in `app/src/main/res/values/strings.xml` so the preview matches the new limits.
  3. Re-run `.\gradlew assembleDebug lintDebug`.
* **To add a Realme UI OEM Settings screen candidate:** append the component name inside `app/src/main/java/com/volumemanager/util/RealmeSettings.kt :: openAutoLaunch` or `app/src/main/java/com/volumemanager/util/RealmeSettings.kt :: openAppBatteryManagement`, keeping the app-details intent last as the fallback.
* **To add a new subsystem or feature flow:** add a `SUBSYSTEM` or `FLOW` header node here with an `Aliases:` list, its `Links:`, and its code anchors, then reference the new node from `docs/PRODUCT.md` and re-run Stage 9 doc parity.
