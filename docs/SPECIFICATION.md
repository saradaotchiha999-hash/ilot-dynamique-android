# Îlot Dynamique — Specification

**Status:** Draft 0.3, awaiting owner approval. No implementation may start before approval.
**Date:** 2027-01-01

References such as [R12] are listed in [Technical decisions](TECHNICAL_DECISIONS.md#references), with how much of each page was read. **(unverified)** means the statement is not confirmed by a page that was read. Items without a reference are product requirements or design choices.

Related: [Capability matrix](CAPABILITY_MATRIX.md) · [Architecture](ARCHITECTURE.md) · [Testing](TESTING_STRATEGY.md) · [Workflow](DEVELOPMENT_WORKFLOW.md)

## 1. Goal
An Android app that reproduces the *interaction model* of Apple's Dynamic Island as far as Android's public APIs allow: a live surface around the front camera that shows, expands and controls ongoing activity. Original visuals, no Apple assets or branding.

## 2. Scope
Primary test device: Samsung SM-A075F, Android 16 (API 36). One UI version to be confirmed. Nothing has been tested.

Non-goals: root; system UI modification; changing ringer, silent, vibrate or Do Not Disturb; call recording or call audio; replacing the lock screen, status bar or Always On Display; network features.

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

Intended gestures: tap opens the source; long press expands; swipe up collapses; horizontal swipe dismisses or switches; tap outside collapses. **Tap outside is a hypothesis** (prototype P-01). Fallback: close button and timeout.

## 5. Functional requirements
- **FR-1 Onboarding:** explain each permission before opening system settings; show live status; work when optional permissions are refused.
- **FR-2 Notifications:** compact and expanded display, navigation, open, dismiss, actions, inline reply where offered; per-app allow list; hide-content option.
- **FR-3 Ringer (read-only):** show Normal, Vibrate, Silent and changes. The app never changes ringer mode or interruption filter.
- **FR-4 Media volume:** show level changes where detectable; let the user adjust media volume by **Option A or B, pending owner decision** (§7).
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
Required by the owner, **not guaranteed**. The pages read confirm the accessibility overlay window type [R31] but say nothing about the keyguard; visibility must be proven on the device. If visible: redacted by default; actions needing authentication open the unlock prompt. Always On Display and screen-off display are not supported. Fallback: normal system lock-screen notifications.

## 7. Audio
### 7.1 Fixed rules
- The app **never** calls `setRingerMode`, `setInterruptionFilter`, `requestInterruptionFilter`, `setNotificationPolicy` or `requestListenerHints`, and never changes ring or notification volume.
- The only audio the app produces is its own timer alarm (§8).
- On Android 17, any app playing audio or changing volume needs a visible activity or a foreground service that is not `SHORT_SERVICE`; otherwise the calls fail, mostly silently. Targeting API 37 adds a while-in-use condition, waived for alarm audio with the exact-alarm permission [R12].

### 7.2 Media volume: decision pending
| | A. Slider in the island | B. System volume panel |
|---|---|---|
| Experience | Stays in the island; closest to the goal | Leaves the island for a system panel |
| API | `setStreamVolume(STREAM_MUSIC)` [R34] | `Settings.Panel.ACTION_VOLUME`, API 29+ [R42] |
| Permission | No runtime permission expected (unverified). `ACCESS_NOTIFICATION_POLICY` not requested: a change that would toggle Do Not Disturb throws `SecurityException` [R34] | None expected (unverified) |
| Android 16 (test device) | No Android 17 restriction; behaviour to test | To test |
| Android 17 | Needs a visible activity or suitable foreground service [R12]. Whether the overlay counts, and which service type would be legitimate, are unknown | User acts in system UI; launch from an overlay to be tested |
| Fixed-volume devices | Call has no effect [R34] | Panel behaviour device-dependent (unverified) |
| Lock screen | To test | To test; may require unlocking |
| Ringer safety | Restricted to the media stream by code and check A01 | The app changes nothing; the panel lets the user change all streams |
| Extra work | Volume sync, error handling, possible service | One button |

A and B can also be combined (slider where it works, panel as fallback). **No option is approved.**

## 8. Timer and stopwatch persistence
### 8.1 Timer data
Device-protected storage [R16]: identifier; state (running, paused, ringing, finished, missed); duration; remaining time; end time as wall clock and as time since boot; boot counter; ringing start time. No user text.

### 8.2 Stopwatch data
| Field | Meaning |
|---|---|
| `id` | Identifier |
| `state` | `reset`, `running`, `paused` |
| `accumulatedMs` | Total of completed running segments |
| `segmentStartElapsedMs` | Time since boot at last start or resume |
| `segmentStartWallMs` | Wall clock at last start or resume |
| `bootCount` | Boot during which the segment started |

Written on every transition. Elapsed time: paused = `accumulatedMs`; running in the same boot = `accumulatedMs` + (time since boot now − segment start); after reboot = `accumulatedMs` + max(0, wall clock now − segment start), shown as **estimated**. Laps are not a requirement.

### 8.3 Scheduling and restoration
- Exact alarm when `SCHEDULE_EXACT_ALARM` is granted [R14]. `USE_EXACT_ALARM` is not requested [R14].
- Restore on process start, `LOCKED_BOOT_COMPLETED` and `BOOT_COMPLETED` [R17], app update, clock or time-zone change, and exact-alarm permission grant [R14]. Shutdown cancels alarms [R14].
- A timer that expired while the device was off is **missed**; it does not ring late.
- A stored `ringing` state older than the ringing limit becomes `finished`.
- **Permission refused or revoked:** revocation stops the app and cancels exact alarms [R14]. Use an inexact alarm and warn that delivery can be late by 10 minutes or more [R14].
- **Force stop:** no restoration expected until the user opens the app (unverified).

### 8.4 Ringing and stopping
- With exact alarms: `systemExempted` foreground service [R15], alarm audio, no volume change.
- **Stop controls, independent of notifications:**
  1. Automatic stop after 60 s (proposed), enforced by the service. This one needs no permission or user action.
  2. A Stop button shown by the app's main screen whenever a timer is ringing.
  3. A Stop button in the island when it is visible (not guaranteed on the lock screen).
- With notifications refused, the foreground service appears in the system Task Manager and not in the notification drawer [R39]. Stopping there is not relied on.
- With notifications refused, starting a timer shows a warning naming these controls.
- **Without exact alarms and without notifications**, a background alarm has no reliable way to alert the user: the app refuses to start the timer and explains why.

## 9. Permissions inventory
| Permission or access | How granted | Used for | Required? | Ref |
|---|---|---|---|---|
| Accessibility service (`BIND_ACCESSIBILITY_SERVICE` protects it) | Settings, user | Overlay, foreground app | Yes for the island | [R30] |
| Notification access (`BIND_NOTIFICATION_LISTENER_SERVICE`) | Settings, user | Notifications, media sessions, calls | Optional | [R20], [R33] |
| `POST_NOTIFICATIONS` (API 33+) | Runtime prompt | Timer notifications | Optional | [R39] |
| `SCHEDULE_EXACT_ALARM` | "Alarms & reminders" access | Exact timers | Optional | [R14] |
| `RECEIVE_BOOT_COMPLETED` | Install | Restore timers | For timers | [R14] |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SYSTEM_EXEMPTED` (API 34+) | Install | Alarm ringing | For exact timers | [R15] |
| `WAKE_LOCK` | Install | Only while ringing | For timers | unverified |
| `VIBRATE` | Install | Timer vibration | Optional | unverified |
| `READ_PHONE_STATE` | Runtime prompt | Cellular call state | Optional | [R36] |
| `<queries>` for launcher apps | Manifest | App names, game category | Yes for rules | [R38] |

**Not requested:** `INTERNET`, `SYSTEM_ALERT_WINDOW`, `ACCESS_NOTIFICATION_POLICY`, `MODIFY_AUDIO_SETTINGS`, `RECORD_AUDIO`, `QUERY_ALL_PACKAGES`, `ANSWER_PHONE_CALLS`, `CALL_PHONE`, `READ_CONTACTS`, `USE_EXACT_ALARM`, `USE_FULL_SCREEN_INTENT`. Option A in §7.2 may require revisiting this list.

Sideloaded apps on Android 13+ may need "Allow restricted settings" [R22] (community thread, not official documentation).

## 10. Privacy and security
### Data
- No `INTERNET` permission, analytics or ads.
- Notification, media and call content stays in memory; never written to disk or logs.
- Disk holds settings, timer and stopwatch state only; backup excludes timer state.
- No window content, key filtering, gestures or screenshots through accessibility.

### Screen capture and screen sharing
- While the overlay shows third-party content, its window sets `FLAG_SECURE` [R19].
- On API 35+, sensitive views are also marked with `setContentSensitivity` [R18].
- Do not assume the system's screen-share hiding of notifications [R18] covers this overlay.
- Behaviour on an accessibility overlay is unverified (test D17).
- **Until D17 passes on the release build, and if it fails:** for notifications, media and calls the overlay shows only the source app's icon and name. No title, text, sender, caller, artwork, reply field or action labels. There is no setting to override this. Timers show time only. Tapping opens the source app. Release notes state the limitation.
- The system redacts detected one-time codes from untrusted listeners [R18]; the app does not try to recover them.

### Security
- Services protected by system bind permissions; no unnecessary exported components.
- Notification `PendingIntent`s run only after a direct user tap.
- The signing key is never stored in the repository.

## 11. Performance, battery, accessibility
- Event-driven; no polling. No foreground service or wake lock except while a timer rings (Option A could change this).
- No animation while static or screen off.
- Targets (not measurements): event to first frame under 150 ms; no sustained jank; idle CPU near zero; 24 h battery cost to be measured.
- TalkBack labels and order, 48 dp targets, large text and contrast, a button for every gesture, reduced motion uses fades.
- The service is not declared an accessibility tool.

## 12. Distribution constraints
1. Advanced Protection on Android 17 limits accessibility access to accessibility tools [R23] (secondary source).
2. Developer verification [R21]: enforcement started 2026-09-30 for participating stores in select regions; direct sideloading is not yet affected; global rollout is in 2027.
3. After that, an unregistered app installs through ADB or the advanced flow (developer mode, restart, one-time one-day wait, authentication) [R21].
4. A limited distribution account requires no ID, is free and covers up to 50 devices [R21].
5. Samsung battery management effects are unknown (test D15).

## 13. Open decisions for the owner
1. Media volume: Option A, B, or both (§7.2).
2. Application ID. Proposed `io.github.saradaotchiha999.ilot`.
3. Minimum version. Proposed API 31.
4. Languages. Proposed French and English.
5. Lock-screen default. Proposed redacted.
6. Ringing limit. Proposed 60 s.
7. Refusing a timer when neither exact alarms nor notifications are allowed (§8.4).
8. Verification: limited distribution account or advanced flow.
9. License. Currently none.
10. Toolchain priority (Technical decisions §1).

## 14. Acceptance
The owner approves this document and the capability matrix explicitly, with answers to §13.
