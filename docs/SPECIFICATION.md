# Îlot Dynamique — Specification

**Status:** Draft 0.1, awaiting owner approval. No implementation may start before approval.
**Date:** 2026-12-29

Related: [Capability matrix](CAPABILITY_MATRIX.md) · [Architecture](ARCHITECTURE.md) · [Technical decisions](TECHNICAL_DECISIONS.md) · [Testing](TESTING_STRATEGY.md) · [Workflow](DEVELOPMENT_WORKFLOW.md)

## 1. Goal
An Android app that reproduces the *interaction model* of Apple's Dynamic Island as faithfully as Android's public APIs allow: a live surface around the front camera that shows, expands and controls ongoing activity. It is not a decorative pill. It uses original visuals and no Apple assets or branding.

## 2. Scope
Primary test device: Samsung SM-A075F, Android 16 (API 36). One UI version: to be confirmed. Nothing has been tested on it yet.

Non-goals: root; system UI modification; controlling ringer mode; call recording or call audio; replacing the lock screen, status bar or Always On Display; any network feature.

## 3. Operating modes
- **Standard (the product):** public APIs and user-granted permissions.
- **Advanced (optional, later):** Shizuku. No feature, UI element or animation may depend on it.

## 4. Island states
| State | Meaning |
|---|---|
| Hidden | Disabled, or suppressed by a rule |
| Idle | Minimal shape aligned with the cutout (user option) |
| Compact | Leading and trailing content beside the camera |
| Split | Primary activity plus a detached secondary bubble |
| Expanded | Card with details and actions |

Gestures: tap opens the source app; long press expands; swipe up collapses; horizontal swipe dismisses or switches activity; tap outside collapses. All are configurable only after the defaults are validated.

## 5. Functional requirements
- **FR-1 Onboarding:** explain each permission before opening system settings; show live grant status; work with any optional permission refused.
- **FR-2 Notifications:** compact and expanded display, navigation between items, open, dismiss, action buttons, inline reply where offered; per-app allow list; hide-content option.
- **FR-3 Ringer (read-only):** show Normal, Vibrate, Silent and changes between them. The app never calls any API that sets ringer mode, interruption filter, or ring/notification volume.
- **FR-4 Media volume:** show level changes; optional media-stream slider.
- **FR-5 Media:** title, artist, artwork, progress, play/pause, previous/next, seek where the session supports it.
- **FR-6 Timers and ongoing activities:** built-in timer and stopwatch; countdowns and progress from other apps' notifications where exposed.
- **FR-7 Calls:** incoming and ongoing call display; answer, decline, hang up only through actions the calling app publishes.
- **FR-8 Battery:** plug/unplug animation, level, charging state, low battery.
- **FR-9 Orientation:** portrait and both landscape rotations, following the display cutout; manual offset and size calibration.
- **FR-10 Gaming / full screen:** per-app behaviour: normal, minimal, or hidden.
- **FR-11 Concurrency:** deterministic priority, queueing and restoration (see Architecture).
- **FR-12 Animation:** continuous shape morphing, interruptible, honouring system animation settings.
- **FR-13 Settings:** enable/disable, per-feature toggles, lock-screen visibility, privacy options.

## 6. Lock screen
Required by the owner, but **not guaranteed**. An accessibility overlay may be visible over the keyguard on some builds; this must be proven on the device. Even if visible:
- content is redacted while locked by default;
- actions needing authentication open the unlock prompt;
- Always On Display and the powered-off screen are not supported.

Fallback: the normal system lock-screen notifications remain untouched.

## 7. Non-functional requirements
### Privacy
- No `INTERNET` permission, analytics or ads.
- Notification, media and call data stay in memory; never written to disk or logs.
- DataStore holds settings only. Cloud backup excludes anything beyond settings.
- Accessibility configuration does not request window content (`canRetrieveWindowContent=false`); no key-event filtering, gestures or screenshots.
- While locked, default to app icon and name only.

### Security
- Services protected by system bind permissions; no unnecessary exported components.
- `PendingIntent`s from notifications are invoked only after a direct user tap.
- Release signing key never stored in the repository.

### Battery and performance (targets, not measurements)
- Event-driven; no polling, wake locks or foreground service by default.
- No animation or recomposition while the island is static or the screen is off.
- Targets: event to first frame under 150 ms; no sustained jank during transitions; idle CPU near zero; battery cost to be measured over 24 h.

### Accessibility
- Content descriptions and TalkBack traversal for all controls; 48 dp touch targets; large font and contrast support.
- A button alternative for every gesture.
- Reduced motion replaces morphing with fades.
- The service is **not** declared as an accessibility tool, because it is not one.

## 8. Distribution risks
1. Sideloaded apps must be manually allowed "restricted settings" before accessibility or notification access can be granted.
2. With Advanced Protection on Android 17, the accessibility service cannot be used.
3. Google's developer verification expands worldwide in 2027; an unregistered APK will then need the advanced flow or ADB.
4. Samsung battery management may stop background services (to be tested).

## 9. Open decisions for the owner
1. Application ID. Proposed: `io.github.saradaotchiha999.ilot`. It cannot change later without a separate install.
2. Minimum Android version. Proposed: API 31 (Android 12).
3. App language(s). Proposed: French and English.
4. Lock-screen default. Proposed: redacted.
5. Developer verification: free limited-distribution account, or rely on the advanced flow.
6. License. Currently none.

## 10. Acceptance of this specification
The owner approves this document and the capability matrix explicitly, with any answers to section 9.
