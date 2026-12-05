# Architectural Decisions, Waivers & Landmines (`DECISIONS_AND_TRAPS.md`)
> Records architectural pivots, branch archive decisions, who made each choice, and critical Android / Realme UI engineering traps never to touch. *(Keep 1-line `[TRAP: <Slug>]` pointers in root `AGENTS.md` and implementation anchors in `docs/ARCHITECTURE.md`.)*

## 1. Architectural Decisions, Pivots & Audit Waivers

### Ultra Lightweight Accessibility Launcher Over Custom Overlay Service
Replaced the foreground service, custom vertical slider, 5-stream selector, and 40%-shade notification with an `AccessibilityService` floating button that opens Realme's native system volume dialog (`FLAG_SHOW_UI`), preserving the full custom build on `archive/full-custom-panel`.
* **Decision Maker:** Human
* **Options Considered:**
  * **Rejected / Waived:** Continuing the custom foreground service + `DecoratedCustomViewStyle` notification card (consumed ~40% of the notification shade, triggered Android's `"displaying over other apps"` system notice, and suffered Realme UI background/service restrictions outside the app), and switching to a third-party FOSS app.
  * **Chosen:** Accessibility-hosted overlay that delegates volume mutation to Realme's own `SystemUI` dialog; single tap opens the slider, drag or hold repositions and snaps, an in-app switch toggles button visibility without disabling Accessibility, and the Quick Settings `Volume` tile remains a zero-battery backup.
* **Visual Pivot Map (Include for Architectural Flow Pivots):**

```mermaid
flowchart LR
    classDef failedNode fill:#b91c1c,stroke:#7f1d1d,color:#ffffff
    classDef activeNode fill:#15803d,stroke:#14532d,color:#ffffff

    subgraph Failed["Old Approach (Rejected)"]
        A1[ForegroundService + custom panel]:::failedNode -->|40% shade card| A2[Background kills + overlay banner]:::failedNode
    end

    subgraph Active["Current Approach (Active)"]
        B1[AccessibilityService + FLAG_SHOW_UI]:::activeNode -->|zero notifications| B2[Native Realme volume dialog everywhere]:::activeNode
    end

    subgraph Legend["Legend (Color Guide)"]
        L1[Red = Rejected / Failed Path]:::failedNode
        L2[Green = Active / Working Path]:::activeNode
    end
```
* **Anchors:** `app/src/main/java/com/volumemanager/VolumeAccessibilityService.kt :: onServiceConnected`, `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: attachHandleTouch`, `app/src/main/java/com/volumemanager/util/SystemVolumeHelper.kt :: showSystemVolumeUi`, `app/src/main/java/com/volumemanager/MainActivity.kt :: onCreate`.

### Non Invasive Accessibility Configuration
Configures `accessibility_service_config.xml` with `canRetrieveWindowContent="false"` and no event types so the service hosts `TYPE_ACCESSIBILITY_OVERLAY` without reading screen content or waking on UI events.
* **Decision Maker:** Agent - Approved By Human
* **Options Considered:**
  * **Rejected / Waived:** Enabling window-content retrieval or subscribing to `TYPE_WINDOW_STATE_CHANGED` for convenience (unnecessary here, and it widens the privacy surface Play Protect flags).
  * **Chosen:** Overlay-only service declaration that requests no event types at all.
* **Anchors:** `app/src/main/res/xml/accessibility_service_config.xml`, `app/src/main/java/com/volumemanager/VolumeAccessibilityService.kt :: onAccessibilityEvent`.

### Transparent PanelLaunchActivity Over ACTION_CLOSE_SYSTEM_DIALOGS
Uses an empty-task translucent Activity from `VolumeTileService` to collapse the Quick Settings shade natively before invoking `AudioManager.adjustVolume(..., FLAG_SHOW_UI)`.
* **Decision Maker:** Agent - Approved By Human
* **Options Considered:**
  * **Rejected / Waived:** Broadcasting `Intent.ACTION_CLOSE_SYSTEM_DIALOGS` (restricted and throws `SecurityException` on API 31+ when targeting 33).
  * **Chosen:** Translucent empty-task activity that leaves the shade collapse to the OS window manager.
* **Anchors:** `app/src/main/java/com/volumemanager/PanelLaunchActivity.kt :: onCreate`, `app/src/main/java/com/volumemanager/VolumeTileService.kt :: onClick`.

### Concept 4 Prism Speaker App Launcher Icon
Uses Concept 4 (Prism Speaker): isometric acoustic cone, facet highlight, and multi-tier sound waves.
* **Decision Maker:** Human
* **Options Considered:**
  * **Rejected / Waived:** Earlier flat speaker glyphs that read as a generic music player and disappeared at adaptive-icon crop sizes.
  * **Chosen:** Prism speaker mark with a distinct silhouette and a facet highlight that survives mask cropping.
* **Anchors:** `app/src/main/res/drawable/ic_launcher_foreground.xml`, `app/src/main/res/values/colors.xml :: ic_launcher_background`.

### Namespace Only, No Manifest Package
The module declares `namespace` in Gradle and omits the legacy `package` attribute from the manifest.
* **Decision Maker:** Agent - Approved By Human
* **Options Considered:**
  * **Rejected / Waived:** Keeping `package="com.volumemanager"` in `AndroidManifest.xml`, which AGP 8 rejects outright.
  * **Chosen:** `namespace` in `app/build.gradle.kts` as the single source of the application ID.
* **Anchors:** `app/build.gradle.kts :: namespace`, `app/src/main/AndroidManifest.xml`.

### Offline Crash Reporter & Release Lint Gate
Records uncaught exceptions and runtime events offline in app-private storage without `INTERNET`, and gates release APK builds on `lintDebug`.
* **Decision Maker:** Human
* **Options Considered:**
  * **Rejected / Waived:** Crashlytics or any remote crash backend (needs `INTERNET`, contradicts the offline-trust posture) and shipping releases on a green `assembleRelease` alone.
  * **Chosen:** `filesDir`-only diagnostics plus a mandatory `lintDebug` gate before signing.
* **Anchors:** `app/src/main/java/com/volumemanager/VolumeManagerApp.kt :: onCreate`, `app/src/main/java/com/volumemanager/util/CrashReporter.kt :: install`, `.github/workflows/release.yml`.

## 2. Do-Not-Touch Engineering Landmines (Traps)

```mermaid
flowchart TD
    classDef trap fill:#FEF2F2,stroke:#DC2626,color:#7F1D1D
    classDef fix fill:#ECFDF5,stroke:#059669,color:#065F46

    subgraph Legend["Legend (Color Guide)"]
        direction LR
        T[Red = Known Trap]:::trap
        F[Green = Protected Invariant]:::fix
    end

    T1[WeakReference Pref Listener GC]:::trap -->|store strong field| F1[prefListener in VolumeAccessibilityService]:::fix
    T2[Service WindowMetrics Crash]:::trap -->|DisplayMetrics primary| F2[Safe screenSize fallback chain]:::fix
    T3[API 33+ Dynamic Receiver Crash]:::trap -->|RECEIVER_EXPORTED| F3[registerConfigReceiver flag]:::fix
    T4[Back Gesture Swipes Edge Handle]:::trap -->|setSystemGestureExclusionRects| F4[updateGestureExclusion on API 29+]:::fix
    T5[AudioManager Open-Only System Dialog]:::trap -->|tap outside / ~3s auto-hide| F5[Never promise programmatic close]:::fix
```

### SharedPreferences WeakReference Drops Anonymous Listeners
Android's `SharedPreferencesImpl` holds listeners in a `WeakHashMap`, silently garbage-collecting inline/anonymous preference listeners in background services.
* **Strict Rule:** **NEVER** register an inline or anonymous `OnSharedPreferenceChangeListener`; keep `prefListener` as a `private val` member on `VolumeAccessibilityService` and unregister it in `cleanup()`.
* **Why This Trap Exists (Plain English):** The preference store only keeps weak references to listeners, so a listener that nothing else holds can be garbage-collected while the service is still alive. The settings screen then keeps writing values that the overlay never receives, which looks like a random "settings stopped applying" bug.
* **Protected Code Anchors:**
  * `app/src/main/java/com/volumemanager/VolumeAccessibilityService.kt :: prefListener`
  * `app/src/main/java/com/volumemanager/VolumeAccessibilityService.kt :: cleanup`

### AudioManager.adjustVolume Cannot Programmatically Dismiss SystemUI Slider
`AudioManager.adjustVolume(ADJUST_SAME, FLAG_SHOW_UI)` can open or refresh Realme's system volume dialog, but Android exposes no public flag to close it on a second tap.
* **Strict Rule:** **NEVER** promise or attempt a programmatic close of the system volume dialog; design around tap-to-open and provide the in-app switch (`switchFloatingButton`) for toggling the floating button itself.
* **Why This Trap Exists (Plain English):** `FLAG_SHOW_UI` is one-way. There is no public counterpart that dismisses `SystemUI`'s dialog, and any hack around it either needs restricted permissions or breaks on OEM skins. Tapping outside the dialog or waiting ~3 seconds is the only supported dismissal.
* **Protected Code Anchors:**
  * `app/src/main/java/com/volumemanager/util/SystemVolumeHelper.kt :: showSystemVolumeUi`
  * `app/src/main/java/com/volumemanager/MainActivity.kt :: onCreate`

### Service Status Pill Inferring Running State From Settings Only
Reporting `"Active • Running"` purely from `ENABLED_ACCESSIBILITY_SERVICES` hides OEM crashes or killed processes where `onServiceConnected()` is not live.
* **Strict Rule:** **NEVER** derive the status pill from the Settings value alone; always check `Permissions.isAccessibilityServiceEnabled()` **and** `VolumeAccessibilityService.isConnected`, and surface `Restart Needed` (`RE-TOGGLE`) when they disagree.
* **Why This Trap Exists (Plain English):** Realme UI can kill the accessibility process while the system setting still says enabled, so a settings-only check shows a green pill over a button that no longer exists on screen.
* **Protected Code Anchors:**
  * `app/src/main/java/com/volumemanager/VolumeAccessibilityService.kt :: isConnected`
  * `app/src/main/java/com/volumemanager/MainActivity.kt :: updateStatus`

### Android 11 Service WindowMetrics Crash In Multi Window / PiP
Calling `windowManager.currentWindowMetrics` from a non-visual Service context during split-screen or PiP on Android 11 throws `IllegalStateException`/`IllegalArgumentException`.
* **Strict Rule:** **NEVER** read `currentWindowMetrics` first; resolve `context.resources.displayMetrics`, fall back through `defaultDisplay.getRealSize()`, and only then use a guarded `currentWindowMetrics`, keeping `FLAG_LAYOUT_IN_SCREEN` and `resizeableActivity="true"`.
* **Why This Trap Exists (Plain English):** An accessibility service has no activity window, so the metrics call that works from an Activity can throw from the service while the phone is in split screen or picture-in-picture.
* **Protected Code Anchors:**
  * `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: screenSize`
  * `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: show`
  * `app/src/main/AndroidManifest.xml`

### Android 10+ Back Gesture Edge Collision
Touching or dragging an edge-docked handle on Android 10+ triggers the system Back gesture unless explicitly excluded.
* **Strict Rule:** **NEVER** remove or bypass the exclusion call; call `View.setSystemGestureExclusionRects()` on the handle whenever it is shown, resized, or snapped to an edge on API 29+.
* **Why This Trap Exists (Plain English):** Gesture navigation reserves the screen edges for Back, and the floating handle lives exactly there, so without an exclusion rect a normal drag exits the current app instead of moving the button.
* **Protected Code Anchors:**
  * `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: updateGestureExclusion`

### Dynamic Receiver Flags on API 33+
Registering a receiver for `ACTION_CONFIGURATION_CHANGED` without `Context.RECEIVER_EXPORTED` throws `SecurityException` on API 33+.
* **Strict Rule:** **NEVER** register the configuration receiver without the flag; pass `Context.RECEIVER_EXPORTED` on `Build.VERSION_CODES.TIRAMISU` and above.
* **Why This Trap Exists (Plain English):** Android 13 made the exported/not-exported choice mandatory for dynamically registered receivers, and system broadcasts are treated as external senders, so omitting it crashes on rotation instead of merely warning.
* **Protected Code Anchors:**
  * `app/src/main/java/com/volumemanager/VolumeAccessibilityService.kt :: registerConfigReceiver`

### Literal Percent Signs In Strings
A resources string containing a bare `%` fails Android Lint `StringFormatInvalid` unless it is marked `formatted="false"` or the percent is escaped as `%%`.
* **Strict Rule:** **NEVER** remove `formatted="false"` from the static `default_opacity_text` label (`35%`) shown in `activity_main.xml`, and **NEVER** add a new bare-percent string; use `formatted="false"` for labels and `%1$d%%` for arguments such as `opacity_percent_format`.
* **Why This Trap Exists (Plain English):** Lint treats every unformatted `%` as the start of a format specifier, so a plain "35%" label looks like a malformed `printf` and fails `lintDebug`, which is the release gate — a one-character edit to `strings.xml` can block a tagged release.
* **Protected Code Anchors:**
  * `app/src/main/res/values/strings.xml`
  * `app/src/main/res/layout/activity_main.xml`

### Tight Touch Slop Swallowing Taps
Hardcoding a tiny touch slop causes thumb micro-jitter to register as a drag instead of a tap.
* **Strict Rule:** **NEVER** hardcode the drag threshold; always calibrate it with `ViewConfiguration.get(context).scaledTouchSlop`.
* **Why This Trap Exists (Plain English):** Fingers always tremble a few pixels while pressing, so a threshold below the platform's density-scaled slop turns intended taps into micro-drags and the volume dialog never appears.
* **Protected Code Anchors:**
  * `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: touchSlop`
  * `app/src/main/java/com/volumemanager/overlay/FloatingButtonOverlay.kt :: attachHandleTouch`

### Ephemeral CI Keystore Breaks Over The Air APK Updates
Generating a new RSA keystore inside ephemeral CI containers breaks over-the-air APK updates due to signature mismatch.
* **Strict Rule:** **NEVER** publish a release signed with a throwaway keystore; the permanent keystore must come from the `RELEASE_KEYSTORE_BASE64` repository secret with its matching `RELEASE_STORE_PASSWORD`, `RELEASE_KEY_PASSWORD`, and `RELEASE_KEY_ALIAS`.
* **Why This Trap Exists (Plain English):** Android only installs an update when the new APK is signed by the same key as the installed one, so each ephemeral signature forces users to uninstall (losing settings) before installing the next version.
* **Protected Code Anchors:**
  * `.github/workflows/release.yml`

### Google Play Protect Warning & Offline Trust
Sideloaded APKs with Accessibility capabilities face heightened Play Protect scrutiny if any network permission is declared.
* **Strict Rule:** **NEVER** add `android.permission.INTERNET` and **NEVER** set `canRetrieveWindowContent="true"`.
* **Why This Trap Exists (Plain English):** The app is installed by sideloading, and an accessibility service that can both read screens and reach the network is exactly the profile Play Protect warns about or blocks.
* **Protected Code Anchors:**
  * `app/src/main/AndroidManifest.xml`
  * `app/src/main/res/xml/accessibility_service_config.xml`
