# Architecture

**Status:** Draft 0.3, design only. References: [Technical decisions](TECHNICAL_DECISIONS.md#references).

## 1. Style
Kotlin, Jetpack Compose, coroutines and `StateFlow`; unidirectional data flow; manual dependency injection.

## 2. Modules
| Module | Responsibility | Depends on |
|---|---|---|
| `:app` | Onboarding, settings, diagnostics, ringing Stop screen, manifest, wiring | all |
| `:core:model` | Pure Kotlin types and interfaces (`Activity`, `Action`, `IslandState`, `ActionGateway`) | none |
| `:core:engine` | Arbitration, rules, redaction | model |
| `:core:storage` | Settings, timer and stopwatch state (DataStore) | model |
| `:sources` | Notifications, media, calls, ringer, battery, foreground app | model |
| `:actions` | Executes user intents through `ActionGateway` | model |
| `:timer` | Timer and stopwatch state machines, scheduling, receivers, alarm service | model, storage |
| `:ui` | Compose island, theme, animations | model |
| `:overlay` | Accessibility service, window, geometry, hosts the island | model, engine, ui |
| `:advanced` (later) | Optional Shizuku adapter | model |

`:sources` implements the gateway operations that need the listener; `:app` wires them into `:actions`. `:core:model` and `:core:engine` have no Android dependency.

## 3. Data flow
```mermaid
flowchart LR
  S[Sources and timer] --> E[Engine]
  R[Settings and rules] --> E
  E --> T[IslandState]
  T --> O[Overlay window]
  O --> U[Compose island]
  U --> I[User intent]
  I --> E
  I --> A[Actions]
```

## 4. System components
- **IslandAccessibilityService:** overlay window; window-state events only [R30].
- **IslandNotificationListener:** notifications; component for media sessions [R20, R33].
- **Runtime receivers:** ringer, battery, screen, user unlock.
- **TimerAlarmReceiver** and **TimerRestoreReceiver** (direct-boot aware) [R16, R17].
- **TimerRingingService:** `systemExempted` foreground service, only while ringing; enforces the automatic stop [R15].
- **MainActivity:** settings; shows a Stop button while ringing.

No other foreground service is planned. Volume control depends on the pending decision (Specification §7.2).

## 5. Source contract
Each source exposes `Flow<SourceEvent>` and health: `Available`, `PermissionMissing`, `Disconnected`, `Unsupported`. A failure degrades that source only.

## 6. Arbitration
1. Incoming call
2. Own ringing timer
3. Ongoing call
4. Short transient (ringer, volume, charging, new notification; 2–4 s)
5. Playing media
6. Running timer, stopwatch or progress
7. Paused media

Transients interrupt then restore; same types coalesce; second persistent activity becomes the split bubble; lower priority never replaces a user expansion; removal at source removes it.

## 7. Overlay rules
- Window no larger than the visible island.
- Resize before expanding and after collapsing.
- Service supplies the lifecycle and saved-state owners required by Compose.
- Geometry is a pure function of rotation, cutout, density, offsets.
- `FLAG_SECURE` set while third-party content is shown [R19].
- A build-level `captureProtectionVerified` value, false until D17 passes, makes the engine reduce third-party content to icon and app name.
- Screen off: stop animation.
- Tap-outside and full-screen detection are prototypes P-01 and P-02.

## 8. Timer and stopwatch
Timer: `Running → Ringing → Finished`, `Running ↔ Paused`, `Running → Missed`. Stopwatch: `Reset → Running ↔ Paused → Reset`. Each transition is written to device-protected storage before alarms are scheduled or cancelled [R16]. Restoration is idempotent: cancel, recompute, reschedule. Before first unlock only this data is used.

## 9. Lock state
One `isLocked` input drives redaction in the engine.

## 10. Failures
- Service or listener disconnected: Diagnostics shows it with a settings shortcut.
- Reboot: whether enabled services rebind is to be verified (D15). Before first unlock, show no third-party content.
- Exact alarm unavailable: inexact fallback with a visible warning [R14].
- Neither exact alarm nor notifications: the timer does not start.

## 11. Logging
Debug logs event types only. Release logs no notification data.
