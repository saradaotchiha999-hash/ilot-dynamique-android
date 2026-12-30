# Capability Matrix

**Status:** Draft 0.2. **No item has been tested.** Samsung SM-A075F behaviour is unknown.

**Class** (one per row):
- **F** Fully supported: documented public API, no user grant or third-party dependency.
- **C** Conditional: depends on a permission, source app, OS version or OEM.
- **R** Restricted or unsupported, or deliberately excluded.
- **T** Requires real-device testing: the behaviour is not established by documentation.

The **Test** column gives the check in [Testing strategy](TESTING_STRATEGY.md); F and C rows still need it. References are in [Technical decisions](TECHNICAL_DECISIONS.md#references); IDs R30–R41 are **unverified** (page not read).

AS = accessibility service; NL = notification access.

## Overlay, screen, gestures
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback | Ref | Test |
|---|---|---|---|---|---|---|---|---|
| O1 | Island above apps | C | `TYPE_ACCESSIBILITY_OVERLAY`; AS | 22 | Restricted settings; Advanced Protection | None; explain | R30, R22, R23 | D01 |
| O2 | Over status bar/cutout | T | Window flags | 30 | Z-order, touch | Place below | R31 | D02 |
| O3 | Lock screen | T | Same overlay | — | Not guaranteed | System notifications | R30 | D03 |
| O4 | Always On Display | R | None used | — | Unsupported | None | — | D18 |
| O5 | Over secure/system screens | T | System may cover or hide | — | Unknown | Hide | R31 | D18 |
| O6 | Portrait alignment | C | `DisplayCutout` | 30 | OEM values | Manual offsets | R32 | D04 |
| O7 | Both landscape rotations | C | Rotation + cutout | 30 | Two layouts | Hide | R32 | D05 |
| O8 | Tap, long press, swipe | C | Compose input | 31 | Edge gestures | Buttons | — | D02 |
| O9 | Tap outside collapses | T | Outside-touch detection (hypothesis) | 31 | Unproven | Close button, timeout | R31 | D02 |
| O10 | Morphing animations | C | Compose springs | 31 | Frame pacing | Fades | — | D19 |
| O11 | Idle shape | C | Overlay | 31 | Depends on O6 | Hidden | — | D04 |

## Onboarding and settings
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback | Ref | Test |
|---|---|---|---|---|---|---|---|---|
| E1 | Onboarding and permission status | C | Settings intents | 31 | OEM screens differ | Written steps | — | D01 |
| E2 | Settings, per-app rules, calibration | F | DataStore | 31 | — | Defaults | R10 | D20 |

## Notifications
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback | Ref | Test |
|---|---|---|---|---|---|---|---|---|
| N1 | Title, text, icon | C | `NotificationListenerService`; NL | 18 | One-time codes redacted (15+); work profile behaviour unverified | App name | R18, R20 | D06 |
| N2 | Navigate between items | C | In-memory list; NL | 31 | Depends on N1 | — | R20 | D06 |
| N3 | Open source screen | C | `contentIntent` | 31 | Background start rules | Launch app | R37 | D06 |
| N4 | Dismiss | C | `cancelNotification(key)`; NL | 21 | Ongoing items may refuse | Hide in island | R20 | D06 |
| N5 | Action buttons | C | Action `PendingIntent` | 31 | App-defined | Open app | R37 | D06 |
| N6 | Inline reply | T | `RemoteInput`, keyboard focus in overlay | 31 | Unproven | Open app | R37 | D06 |
| N7 | Custom layouts | R | Not reproduced | — | — | Extras | — | D06 |
| N8 | Suppress system pop-ups | R | None used | — | Duplicates | User setting | — | D06 |
| N9 | Replace notification shade | R | Out of scope | — | — | None | — | — |

## Ringer, volume, capture
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback | Ref | Test |
|---|---|---|---|---|---|---|---|---|
| V1 | Read ringer mode and changes | C | `getRingerMode`, mode-changed broadcast | 1 | Samsung modes unknown | Re-read on screen on | R34 | D07 |
| V2 | Change ringer, silent, vibrate | R | Forbidden by requirement | — | — | System controls | — | A01 |
| V3 | Do Not Disturb state | C | Listener interruption filter; NL | 21 | Samsung modes | Omit | R20 | D07 |
| V4 | Detect media volume changes | T | Settings observer + `getStreamVolume` (hypothesis) | 31 | No documented mechanism relied on | Omit indicator | R34 | D08 |
| V5 | Open system volume panel | C | Settings panel intent | 29 | OEM panel | Hardware keys | R34 | D08 |
| V6 | In-app volume slider | R | Excluded in version 1 | — | Android 17 background audio rules | V5 | R12 | A01 |
| V7 | Replace system volume panel | R | Would need key filtering | — | Privacy | Show both | — | — |
| V8 | Protect island from capture | T | `FLAG_SECURE`; content sensitivity (35+) | 31 | Effect on this overlay unproven | App name only | R18, R19 | D17 |

## Media
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback | Ref | Test |
|---|---|---|---|---|---|---|---|---|
| M1 | Detect sessions | C | `MediaSessionManager`; NL | 21 | Apps without sessions | Notification | R33 | D09 |
| M2 | Metadata and artwork | C | `MediaController` | 21 | Missing fields | App icon | R33 | D09 |
| M3 | Play, pause, skip, seek | C | Transport controls | 21 | Supported actions; Android 17 effect to test | Hide button | R33, R12 | D09 |
| M4 | Waveform from real audio | R | Audio capture excluded | — | Privacy | Decorative | — | — |

## Timers and ongoing activities
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback | Ref | Test |
|---|---|---|---|---|---|---|---|---|
| A1 | Built-in timer | C | Exact alarm; boot; foreground service | 31 | Permission, force stop, OEM | Inexact alarm, can be late | R14, R15 | D10 |
| A2 | Stopwatch | F | Persisted start time | 31 | Clock change after reboot | — | R16 | D10 |
| A3 | Restore after process death/reboot | C | Device-protected state | 31 | Force stop unverified | Missed-timer notice | R14, R16, R17 | D21 |
| A4 | Other apps' countdowns | C | Chronometer fields; NL | 24 | Source-dependent | Text | R37 | D22 |
| A5 | Other apps' private timer state | R | No public API used | — | — | None | — | — |
| A6 | Progress (downloads, delivery) | C | Progress extras; NL | 31 | Source-dependent | Text | R37 | D22 |
| A7 | Android 16 progress-style / Live Updates | T | Notification extras | 36 | Exposure to listeners unverified | A6 | R37 | D22 |
| A8 | Navigation directions | C | Notification text/icon | 31 | Unstructured | Open app | R37 | D22 |

## Calls
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback | Ref | Test |
|---|---|---|---|---|---|---|---|---|
| C1 | Incoming display | C | Call notification; NL | 31 | Samsung dialer unknown | System UI | R37 | D11 |
| C2 | Answer, decline, hang up | C | Notification actions | 31 | Only if published | Call screen | R37 | D11 |
| C3 | Call state | C | `TelephonyCallback`; `READ_PHONE_STATE` | 31 | Cellular focus; VoIP unverified | C1 | R36 | D11 |
| C4 | Duration | C | Notification chronometer | 31 | Source-dependent | None | R37 | D11 |
| C5 | Call audio, recording | R | Out of scope | — | — | None | — | — |
| C6 | Island over system call screen | T | Overlay | — | May obstruct | Hide | — | D11 |

## Battery
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback | Ref | Test |
|---|---|---|---|---|---|---|---|---|
| B1 | Level and status | F | Battery broadcast | 1 | — | — | R35 | D12 |
| B2 | Plug/unplug | F | State transitions | 1 | Timing | B1 | R35 | D12 |
| B3 | Time to full | C | `computeChargeTimeRemaining` | 28 | May be unavailable | Hide | R35 | D12 |
| B4 | Power / fast-charge label | R | No reliable value relied on | — | Misleading | Omit | R35 | — |
| B5 | Low battery alert | F | Level threshold | 1 | — | — | R35 | D12 |

## Gaming, full screen, concurrency, Shizuku
| ID | Feature | Class | Implementation / permission | Min API | Limits | Fallback | Ref | Test |
|---|---|---|---|---|---|---|---|---|
| G1 | Foreground app | C | Window-state events; AS | 31 | Package name only | Manual toggle | R30 | D13 |
| G2 | Identify games | C | App category, `<queries>` | 26 | Often undeclared | User list | R38 | D13 |
| G3 | Detect full screen | T | Window insets from small overlay (hypothesis) | 30 | Unproven | Per-app rule | R31 | D13 |
| G4 | Auto hide/minimal | C | Rules | 31 | G1–G3 | Quick disable | — | D13 |
| G5 | Change game performance | R | Out of scope | — | — | None | — | — |
| P1 | Priority, queue, restore | F | Own logic | 31 | — | — | — | A02, D14 |
| P2 | Split (two activities) | C | Own layout | 31 | Cutout width | Single | R32 | D14 |
| S1 | Shizuku advanced mode | R | Not in version 1 | — | Restart and setup burden | Standard mode | R24 | — |
