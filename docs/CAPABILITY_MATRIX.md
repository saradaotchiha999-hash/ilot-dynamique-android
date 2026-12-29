# Capability Matrix

**Status:** Draft 0.1. **No item has been tested.** Classes come from platform documentation and design analysis.

Classes: **F** fully supported by a public API · **C** conditional (permission, source app or OEM) · **R** restricted or unsupported · **T** requires real-device testing. **+T** means a documented class that still needs device confirmation.

All Samsung behaviour on SM-A075F is **unverified**.

Permissions: **AS** AccessibilityService · **NL** notification access.

## Overlay, screen and gestures
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback |
|---|---|---|---|---|---|---|
| O1 | Island above apps | C +T | `TYPE_ACCESSIBILITY_OVERLAY`; AS | 22 | Restricted settings; Advanced Protection (17) | None; app explains |
| O2 | Over status bar/cutout | T | Window layout flags | 30 | Z-order and touch near status bar unproven | Place just below |
| O3 | Lock screen | T | Same overlay | — | Not guaranteed | System notifications |
| O4 | Always On Display | R | No public API | — | Unsupported | None |
| O5 | Over secure/system screens | R +T | System may cover or hide | — | Not controllable | Hide |
| O6 | Portrait cutout alignment | C +T | `DisplayCutout`, window metrics | 30 | Depends on OEM values | Manual offsets |
| O7 | Landscape left and right | C +T | Display rotation + cutout | 30 | Two layouts needed | Hide in landscape |
| O8 | Tap, long press, swipe | C +T | Compose input; small overlay window | 31 | Edge gestures may compete | Buttons |
| O9 | Morphing animations | F +T | Compose springs | 31 | Frame pacing on this device unknown | Fades |

## Notifications
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback |
|---|---|---|---|---|---|---|
| N1 | Receive title, text, icon | C | `NotificationListenerService`; NL | 18 | Android 15+ redacts detected one-time codes; work profile ignored | Show app name |
| N2 | Navigate between items | F | In-memory list | 31 | — | — |
| N3 | Open source screen | C | `contentIntent` | 31 | Background activity start rules | Launch app |
| N4 | Dismiss | C | `cancelNotification(key)` | 21 | Ongoing items may refuse | Hide in island only |
| N5 | Action buttons | C +T | Action `PendingIntent` | 31 | App-defined; launch restrictions | Open app |
| N6 | Inline reply | C +T | `RemoteInput`; overlay keyboard focus | 31 | Focus in overlay unproven | Open app |
| N7 | Custom layouts (`RemoteViews`) | R | Not reliably reproducible | — | — | Use extras |
| N8 | Suppress system pop-up banners | R | No public API | — | Duplicate banners | User turns off pop-ups |
| N9 | Replace system notification shade | R | Not possible | — | — | None |

## Ringer and volume
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback |
|---|---|---|---|---|---|---|
| V1 | Read ringer mode and changes | F +T | `getRingerMode`, `RINGER_MODE_CHANGED_ACTION` | 1 | Samsung DND interaction | Re-read on screen on |
| V2 | Change ringer mode | R by requirement | Deliberately absent | — | Read-only product rule | System controls |
| V3 | Do Not Disturb state | C +T | Listener interruption filter; NL | 23 | Samsung Modes may differ | Omit |
| V4 | Detect media volume changes | C +T | Settings observer + `getStreamVolume` | 31 | No documented volume broadcast | Show only island-initiated changes |
| V5 | Media volume slider | C +T | `setStreamVolume(STREAM_MUSIC)` | 31 | Android 17 restricts background audio changes | Open system volume panel |
| V6 | Replace system volume panel | R | Would require key filtering; rejected | — | Privacy | Show both |

## Media
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback |
|---|---|---|---|---|---|---|
| M1 | Detect active sessions | C | `MediaSessionManager.getActiveSessions`; NL | 21 | Apps without sessions invisible | Media notification |
| M2 | Metadata and artwork | C | `MediaController` | 21 | App may omit fields | App icon |
| M3 | Play, pause, skip, seek | C | Transport controls | 21 | Depends on declared actions | Hide unsupported buttons |
| M4 | Live waveform from real audio | R | Audio capture excluded for privacy | — | — | Decorative playing indicator |

## Timers and ongoing activities
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback |
|---|---|---|---|---|---|---|
| A1 | Built-in timer and stopwatch | F +T | Alarm APIs; exact-alarm and notification permissions | 31 | OEM battery policy | System Clock app |
| A2 | Other apps' countdowns | C +T | Chronometer fields in notifications; NL | 24 | Samsung Clock layout unknown | Show notification text |
| A3 | Read private timer state | R | No public API | — | — | None |
| A4 | Progress (downloads, delivery) | C | Progress extras; NL | 31 | Source-dependent | Text |
| A5 | Android 16 progress-style / Live Updates | C +T | Notification extras | 36 | Adoption and exposure unverified | A4 |
| A6 | Navigation directions | C +T | Notification text and icon | 31 | Unstructured | Open app |

## Calls
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback |
|---|---|---|---|---|---|---|
| C1 | Incoming call display | C +T | Call-category / `CallStyle` notification; NL | 31 | Samsung dialer behaviour unknown | System call UI |
| C2 | Answer, decline, hang up | C +T | Notification actions | 31 | Only if published | Open call screen |
| C3 | Call state | C | `TelephonyCallback`; `READ_PHONE_STATE` (optional) | 31 | No VoIP coverage | C1 |
| C4 | Ongoing duration | C | Notification chronometer | 31 | Source-dependent | No timer |
| C5 | Call audio, recording | R | Out of scope | — | — | None |
| C6 | Show island during system call screen | T | Overlay | — | May obstruct | Hide |

## Battery and charging
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback |
|---|---|---|---|---|---|---|
| B1 | Level and status | F | `ACTION_BATTERY_CHANGED` | 1 | — | — |
| B2 | Plug/unplug events | F +T | Battery state transitions | 1 | Delivery timing | B1 |
| B3 | Time to full | C | `computeChargeTimeRemaining` | 28 | May be unavailable | Hide |
| B4 | Charging power / fast-charge label | R +T | No reliable public value | — | Estimates mislead | Omit |

## Gaming and full screen
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback |
|---|---|---|---|---|---|---|
| G1 | Foreground app detection | C | Window-state events; AS | 31 | Package name only | Manual toggle |
| G2 | Identify games | C +T | `ApplicationInfo.category`, `<queries>` | 26 | Many games do not declare it | User list |
| G3 | Detect full screen | T | Window insets | 30 | OEM behaviour | Per-app rule |
| G4 | Auto hide or minimal | C | Rules engine | 31 | Depends on G1–G3 | Quick disable |
| G5 | Change game performance | R | Not available to other apps | — | — | None |

## Concurrency and optional Shizuku
| ID | Feature | Class | Notes |
|---|---|---|---|
| P1 | Priority, queue, restore | F +T | Own logic |
| P2 | Two activities at once (split) | C +T | Width depends on cutout |
| S1 | Shizuku advanced mode | C, deferred | No v1 feature needs it. Requires user setup; non-root service may need restarting after reboot |
| S2 | Features promised through Shizuku | None | Nothing is claimed until proven |
