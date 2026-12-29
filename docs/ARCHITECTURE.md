# Architecture

**Status:** Draft 0.1, design only.

## 1. Style
Kotlin, Jetpack Compose, coroutines and `StateFlow`; unidirectional data flow; manual dependency injection; few modules.

## 2. Modules
| Module | Responsibility | Depends on |
|---|---|---|
| `:app` | Onboarding, settings, diagnostics, manifest, wiring | all |
| `:core:model` | Pure Kotlin types: `Activity`, `Action`, `IslandState` | none |
| `:core:engine` | Arbitration, priority, queue, timeouts, rules | model |
| `:core:settings` | DataStore preferences | model |
| `:sources` | Notifications, media, calls, audio, battery, timer, foreground app | model |
| `:overlay` | Accessibility service, window management, cutout geometry | model, engine |
| `:ui` | Compose island, theme, animations | model |
| `:advanced` (later) | Optional Shizuku adapter | model |

`:core:model` and `:core:engine` have no Android dependencies, so they can be unit-tested in CI.

## 3. Data flow
```mermaid
flowchart LR
  S[Sources] --> E[Engine]
  R[Settings and rules] --> E
  E --> T[IslandState]
  T --> O[Overlay window]
  O --> U[Compose island]
  U --> I[User intent]
  I --> E
  I --> A[Action executor]
```

## 4. System components
- **IslandAccessibilityService:** owns the overlay window and its lifecycle. Receives only window-state events.
- **IslandNotificationListener:** notification stream; also the component token for media sessions.
- **Receivers registered at runtime:** ringer, battery, screen on/off, user unlock.
- **Timer alarm receiver:** for the built-in timer.
- **MainActivity:** settings only.

No foreground service is planned. Add one only if device tests show it is needed.

## 5. Source contract
Each source exposes `Flow<SourceEvent>` and a health state: `Available`, `PermissionMissing`, `Disconnected`, `Unsupported`. A failed source degrades alone and never crashes the island.

## 6. Arbitration
Priority, highest first:
1. Incoming call
2. Own timer alarm
3. Ongoing call
4. Short transient: ringer, volume, charging, new notification (about 2 to 4 s)
5. Media playing
6. Running timer or progress
7. Paused media

Rules: a transient interrupts and then restores the previous activity; same-type events coalesce; the second-highest persistent activity becomes the split bubble; user expansion is never replaced by a lower priority; removal at the source removes it from the island.

## 7. Overlay rules
- The window is only as large as the visible island, so it does not block the app below.
- Window bounds change before an expanding animation and after a collapsing one.
- The service provides the lifecycle and saved-state owners that `ComposeView` requires.
- Geometry comes from a pure function of rotation, cutout, density and user offsets.
- Screen off: stop animations and UI collection.

## 8. Lock state
A single `isLocked` input drives redaction in the engine, so UI code cannot leak content by omission.

## 9. Failure handling
- Service or listener disconnected: show it in Diagnostics and offer the settings shortcut.
- Reboot: the system rebinds enabled services (verify on device); before first unlock, show nothing.
- Optional Shizuku unavailable: no visible change to standard features.

## 10. Logging
Debug builds log event types only, never content. Release builds do not log notification data.
