# Îlot Dynamique — Specification

**Status:** Draft 0.2, awaiting owner approval. No implementation may start before approval.
**Date:** 2026-12-30

References such as [R12] are listed in [Technical decisions](TECHNICAL_DECISIONS.md#references). **(unverified)** means the cited page was not read, or no official page was found. Items without a reference are product requirements or design choices.

Related: [Capability matrix](CAPABILITY_MATRIX.md) · [Architecture](ARCHITECTURE.md) · [Testing](TESTING_STRATEGY.md) · [Workflow](DEVELOPMENT_WORKFLOW.md)

## 1. Goal
An Android app that reproduces the *interaction model* of Apple's Dynamic Island as far as Android's public APIs allow: a live surface around the front camera that shows, expands and controls ongoing activity. Original visuals, no Apple assets or branding.

## 2. Scope
Primary test device: Samsung SM-A075F, Android 16 (API 36). One UI version to be confirmed. Nothing has been tested.

Non-goals: root; system UI modification; changing ringer, silent, vibrate, Do Not Disturb or any volume; call recording or call audio; replacing the lock screen, status bar or Always On Display; network features.

## 3. Operating modes
- **Standard (the product):** public APIs and user-granted permissions.
- **Advanced (optional, later):** Shizuku. No feature, screen or animation may depend on it.

## 4. Island states and gestures
| State | Meaning |
|---|---|
| Hidden | Disabled, or suppressed by a rule |
| Idle | Minimal shape at the cutout (user option) |
| Compact | Content on both sides of the camera |
| Split | Primary activity plus a secondary bubble |
| Expanded | Card with details and actions |

Intended gestures: tap opens the source; long press expands; swipe up collapses; horizontal swipe dismisses or switches; tap outside collapses. **Tap outside is a hypothesis** for a small overlay window (prototype P-01). Fallback: close button and timeout.

## 5. Functional requirements
- **FR-1 Onboarding:** explain each permission before opening system settings; show live status; work when optional permissions are refused.
- **FR-2 Notifications:** compact and expanded display, navigation, open, dismiss, actions, inline reply where offered; per-app allow list; hide-content option.
- **FR-3 Ringer (read-only):** show Normal, Vibrate, Silent and changes. The app never calls an API that changes ringer mode, interruption filter or a volume.
- **FR-4 Media volume:** show level changes where detectable; offer a button to the system volume panel. **Proposed change from draft 0.1:** no in-app volume slider in version 1 (see §7). Needs owner approval.
- **FR-5 Media:** title, artist, artwork, progress, play/pause, previous/next, seek where the session supports it.
- **FR-6 Timers:** built-in timer and stopwatch with persistent state (§8); countdowns and progress from other apps' notifications where exposed.
- **FR-7 Calls:** incoming and ongoing display; answer, decline, hang up only through actions the calling app publishes.
- **FR-8 Battery:** plug/unplug animation, level, charging state, low battery.
- **FR-9 Orientation:** portrait and both landscape rotations following the cutout; manual offset and size calibration.
- **FR-10 Gaming / full screen:** per-app normal, minimal or hidden. Full-screen detection is a hypothesis (prototype P-02); the per-app rule is the fallback.
- **FR-11 Concurrency:** deterministic priority, queueing and restoration.
- **FR-12 Animation:** continuous, interruptible morphing that honours system animation settings.
- **FR-13 Settings:** enable/disable, per-feature toggles, lock-screen visibility, privacy options.
- **FR-14 Languages:** French and English (proposed).

## 6. Lock screen
Required by the owner, **not guaranteed**. Whether an accessibility overlay appears over the keyguard must be proven on the device [R30] (unverified). If visible: redacted by default; actions needing authentication open the unlock prompt. Always On Display and screen-off display are not supported. Fallback: normal system lock-screen notifications.

## 7. Audio rules (Android 17)
- On Android 17, any app playing audio or changing volume needs a visible activity or a foreground service that is not `SHORT_SERVICE`; otherwise the calls fail, mostly silently. Targeting API 37 adds a while-in-use condition, waived for alarm audio with the exact-alarm permission [R12].
- The app **never** calls `setRingerMode`, `setStreamVolume`, `setStreamMute`, `adjustStreamVolume`, `adjustVolume`, `adjustSuggestedStreamVolume`, `setInterruptionFilter`, `requestInterruptionFilter`, `setNotificationPolicy` or `requestListenerHints`.
- Therefore there is no in-app volume slider in version 1. A later slider requires a separate design, device proof and owner approval.
- The only audio the app produces is its own timer alarm (§8).

## 8. Timer persistence and restoration
- **Stored** in device-protected storage [R16]: identifier, state (running, paused, ringing, finished, missed), duration, remaining time, end time as wall clock and as time since boot, boot counter. No user text.
- **Scheduling:** exact alarm when `SCHEDULE_EXACT_ALARM` is granted [R14]. `USE_EXACT_ALARM` is not requested, because timers are a secondary feature [R14].
- **Restore** on process start, `LOCKED_BOOT_COMPLETED` and `BOOT_COMPLETED` [R17], app update, clock or time-zone change, and exact-alarm permission grant [R14]. Alarms are cancelled by shutdown [R14].
- Same boot: compute from time since boot. After reboot: compute from wall clock (a manual clock change can cause error).
- A timer that expired while the device was off is reported as **missed**; it does not ring late.
- **Ringing:** a `systemExempted` foreground service [R15], alarm audio usage, no volume change, stops on user action or after a fixed limit (60 s proposed).
- **Permission refused or revoked:** revocation stops the app and cancels exact alarms [R14]. Without it, use an inexact alarm with a notification and warn that delivery can be late by 10 minutes or more [R14]. No `systemExempted` service in this case [R15].
- **Force stop:** restoration is not expected until the user opens the app (unverified).

## 9. Permissions inventory
| Permission or access | How granted | Used for | Required? | Ref |
|---|---|---|---|---|
| Accessibility service (`BIND_ACCESSIBILITY_SERVICE` protects it) | Settings, user | Overlay, foreground app | Yes for the island | [R30] unverified |
| Notification access (`BIND_NOTIFICATION_LISTENER_SERVICE`) | Settings, user | Notifications, media sessions, calls | Optional | [R20] |
| `POST_NOTIFICATIONS` (API 33+) | Runtime prompt | Timer notifications | For timers | [R39] unverified |
| `SCHEDULE_EXACT_ALARM` | "Alarms & reminders" access; not pre-granted | Exact timers | Optional | [R14] |
| `RECEIVE_BOOT_COMPLETED` | Install | Restore timers | For timers | [R14] |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SYSTEM_EXEMPTED` (API 34+) | Install | Alarm ringing | For exact timers | [R15] |
| `WAKE_LOCK` | Install | Only while ringing | For timers | unverified |
| `VIBRATE` | Install | Timer vibration (does not change ringer mode) | Optional | unverified |
| `READ_PHONE_STATE` | Runtime prompt | Call state | Optional | [R36] unverified |
| `<queries>` for launcher apps | Manifest | App names, game category | Yes for rules | [R38] unverified |

**Not requested:** `INTERNET`, `SYSTEM_ALERT_WINDOW`, `ACCESS_NOTIFICATION_POLICY`, `MODIFY_AUDIO_SETTINGS`, `RECORD_AUDIO`, `QUERY_ALL_PACKAGES`, `ANSWER_PHONE_CALLS`, `CALL_PHONE`, `READ_CONTACTS`, `USE_EXACT_ALARM`, `USE_FULL_SCREEN_INTENT`.

Sideloaded apps on Android 13+ may need "Allow restricted settings" before accessibility or notification access [R22] (community help threads, not official documentation).

## 10. Privacy and security
### Data
- No `INTERNET` permission, analytics or ads.
- Notification, media and call content stays in memory; never written to disk or logs.
- Disk holds settings and timer state only; backup excludes timer state.
- No window content, key filtering, gestures or screenshots through accessibility.

### Screen capture and screen sharing
- While the overlay shows third-party content (notification, media, call), its window sets `FLAG_SECURE` by default [R19].
- On API 35+, sensitive views are also marked with `setContentSensitivity` [R18].
- Do not assume the system's screen-share hiding of notifications [R18] covers this app's overlay.
- `FLAG_SECURE` behaviour on an accessibility overlay is unverified (test D17). If it fails, show app name only during tests and report the limitation.
- The system redacts detected one-time codes from untrusted listeners [R18]; the app does not try to recover them.

### Security
- Services protected by system bind permissions; no unnecessary exported components.
- Notification `PendingIntent`s run only after a direct user tap.
- The signing key is never stored in the repository.

## 11. Performance, battery, accessibility
- Event-driven; no polling. No foreground service or wake lock except while a timer rings.
- No animation while static or screen off.
- Targets (not measurements): event to first frame under 150 ms; no sustained jank; idle CPU near zero; 24 h battery cost to be measured.
- TalkBack labels and order, 48 dp targets, large text and contrast, a button for every gesture, reduced motion uses fades.
- The service is not declared an accessibility tool.

## 12. Distribution constraints
1. Advanced Protection on Android 17 limits accessibility access to accessibility tools [R23] (secondary source quoting Google).
2. Developer verification [R21]: enforcement started 2026-09-30 for participating stores in select regions; direct sideloading is not yet affected; global rollout is in 2027.
3. After that, an unregistered app installs through ADB or the advanced flow. The advanced flow needs developer mode, a restart, a one-time one-day wait and authentication [R21].
4. A limited distribution account requires no ID, is free and covers up to 50 devices [R21].
5. Samsung battery management effects are unknown (test D15).

## 13. Open decisions for the owner
1. Application ID. Proposed `io.github.saradaotchiha999.ilot`.
2. Minimum version. Proposed API 31.
3. Languages. Proposed French and English.
4. Lock-screen default. Proposed redacted.
5. Verification: limited distribution account or advanced flow.
6. License. Currently none.
7. Accept no volume slider in version 1 (§7).
8. Toolchain priority: documented compatibility or latest patches (Technical decisions §1).

## 14. Acceptance
The owner approves this document and the capability matrix explicitly, with answers to §13.
