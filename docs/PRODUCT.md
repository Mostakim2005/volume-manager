# Product Intent & Feature Map (`PRODUCT.md`)
> Permanent source of truth for what the ultra-lightweight Realme 6 native volume-slider launcher must do and how it must feel. *(Implementation code anchors live in `docs/ARCHITECTURE.md`.)*

## 1. Core Vision & User Experience Intent
* **What This App Does (Plain English):** Provides an ultra-lightweight floating edge button hosted via Android's `AccessibilityService` (`TYPE_ACCESSIBILITY_OVERLAY`) plus a Quick Settings `Volume` tile, whose sole job is to summon Realme UI's own native system volume slider anywhere on the phone with zero notification shade clutter.
* **Target Handset Context (Critical Hardware Defect):** The target device's physical volume rocker buttons are completely broken and non-functional. Calling Realme UI's native `SystemUI` volume dialog ensures rock-solid volume adjustment across all apps, streams (Media, Ring, Notify, Call, Alarm), and DND states without background service freezes.
* **Legacy Custom Panel Branch:** The full custom vertical slider (`80×228 dp`), 5-stream popover, Smart Auto-Detect, and dual-state notification edition (`v1.4.0`) is preserved on the `archive/full-custom-panel` branch.
* **How It Must Feel to Use:** Invisible when idle, instant on tap — zero notification cards, zero `"displaying over other apps"` Android banners, smooth edge snapping, customizable size and idle opacity, and effortless drag/hold repositioning.

## 2. Active Features (Do Not Break)

### Zero Notification Accessibility Floating Button
A resizable squircle edge button (`36`/`48`/`56 dp`) hosted by `VolumeAccessibilityService` that opens Realme UI's native system volume dialog on tap and moves smoothly on drag or hold.
* **User Intention (Non-Negotiable):** Works reliably outside the app across every screen without occupying notification shade space or triggering Android's `"displaying over other apps"` persistent banner.
* **Visual / UI Behavior:**
  * Single tap: immediately invokes `AudioManager.adjustVolume(ADJUST_SAME, FLAG_SHOW_UI)` to pop up Realme UI's native volume slider.
  * Drag or hold (~280 ms): highlights blue with haptic feedback, moves freely within screen bounds, and snaps smoothly to the left or right edge while persisting dock side and vertical ratio.
  * Idle dimming: fades smoothly to the user-configured idle opacity (`15%`–`100%`, default `35%`) after 3 seconds of inactivity.
  * Gesture exclusion: registers `setSystemGestureExclusionRects()` on Android 10+ so edge drags never collide with the system Back gesture.
* **Verified By:** `./gradlew assembleDebug lintDebug` (Kotlin compilation + Android Lint smoke gate; no test sources exist)

### Live Visibility Toggle, Size & Opacity Controls
Lets the user show/hide the floating button instantaneously via an in-app switch and tune its size (`36`/`48`/`56 dp`) and idle opacity (`15%`–`100%`) with live preview.
* **User Intention (Non-Negotiable):** Hide or resize the floating button in one tap inside the app without diving into Android Accessibility Settings every time.
* **Visual / UI Behavior:** An in-app switch toggles the button; `Compact`/`Standard`/`Large` labeled buttons restyle the control immediately; the idle-opacity `SeekBar` previews the percentage live while dragging.
* **Verified By:** `./gradlew assembleDebug lintDebug` (Kotlin compilation + Android Lint smoke gate; no test sources exist)

### Quick Settings Volume Tile & In App Slider Trigger
Provides a zero-battery Quick Settings `Volume` tile and an in-app `Open System Volume Slider` button to summon Realme's native volume dialog even when the floating button is hidden.
* **User Intention (Non-Negotiable):** Volume must stay reachable when the floating button is hidden, without keeping any background service alive for the tile.
* **Visual / UI Behavior:** Tapping the `Volume` tile collapses the shade and the native slider appears; the in-app button does the same without leaving `MainActivity`.
* **Verified By:** `./gradlew assembleDebug lintDebug` (Kotlin compilation + Android Lint smoke gate; no test sources exist)

### Realme Background Survival & Honest Status
Detects both Accessibility enablement and active binding state honestly in `MainActivity`, and links directly to Accessibility, Doze exemption, Realme Auto-Launch, and App Battery Management.
* **User Intention (Non-Negotiable):** The status pill must never claim `Active • Running` when Realme UI has killed the service process; the user needs an actionable `Restart Needed` prompt instead.
* **Visual / UI Behavior:** One status pill in four states (`Active • Running`, `Button Hidden`, `Restart Needed`, `Setup Required`) plus setup buttons that deep-link to the exact OEM screen.
* **Verified By:** `./gradlew assembleDebug lintDebug` (Kotlin compilation + Android Lint smoke gate; no test sources exist)

### Offline Crash Reporter & Bug Report Export
Records uncaught exceptions and runtime events offline in app-private storage (`filesDir`) with zero `INTERNET` permission and exports full diagnostics via Copy/Share.
* **User Intention (Non-Negotiable):** Sideloaded debugging must work on a phone that may be offline, and the report must never leave the device without an explicit user share.
* **Visual / UI Behavior:** Copy and Share actions in `MainActivity` produce a plain-text report containing the last crash, the rolling diagnostics log, app version, and audio state.
* **Verified By:** `./gradlew assembleDebug lintDebug` (Kotlin compilation + Android Lint smoke gate; no test sources exist)

## 3. Planned Features & App-Merge Wishlist

### Full Custom Vertical Panel Edition
Full custom `80×228 dp` vertical slider, Smart Auto-Detect, and dual-state 5-profile notification remain archived on `archive/full-custom-panel` if custom per-stream fine control is ever revisited.
* **User Intention:** Revisit only if per-stream fine control becomes worth reintroducing a foreground service, a persistent notification card, and Realme UI background-kill handling.

### LoudnessEnhancer Fine Attenuation
Use `LoudnessEnhancer` on session 0 to attenuate between hardware steps for finer media control.
* **User Intention:** Add sub-step media precision behind an opt-in setting without replacing the native slider that the physical-broken-rocker workflow depends on.
