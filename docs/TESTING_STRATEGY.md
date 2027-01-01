# Testing Strategy

**Status:** plan only. **No test has been written or run.**

## 1. Levels
| Level | Where | Covers |
|---|---|---|
| Unit (JVM) | GitHub Actions | Engine, redaction, geometry, timer and stopwatch state |
| Android Lint | GitHub Actions | API levels, manifest |
| Instrumented | CI emulator API 31, 36, 37 (added later) | Services, restoration, permissions |
| Manual | SM-A075F | Hardware and OEM behaviour |

An emulator result never counts as Samsung verification. No Android 17 physical device is identified.

## 2. Automated checks
- **A01:** no call to `setRingerMode`, `setInterruptionFilter`, `requestInterruptionFilter`, `setNotificationPolicy`, `requestListenerHints`, `setStreamMute`, `adjustStreamVolume`, `adjustVolume`, `adjustSuggestedStreamVolume` or `setStreamVolume`. If volume option A is approved, the only exception is `setStreamVolume` on `STREAM_MUSIC` from a user touch.
- **A02:** priority, interruption, restoration, coalescing, timeouts.
- **A03:** locked state never emits private text; with capture protection unverified, only icon and app name are emitted.
- **A04:** merged manifest has only the permissions in Specification §9; no `INTERNET`.
- **A05:** geometry for rotations 0, 90, 270, with and without cutout.
- **A06:** timer and stopwatch transitions; restore same boot, after reboot, after clock change; expired while off; stale ringing; idempotence.
- **A07:** timer and stopwatch storage contains no user text.

## 3. Prototypes before feature work
- **P-01:** tap outside a small accessibility overlay without blocking the app below.
- **P-02:** full-screen detection from the overlay.
A failed prototype removes the hypothesis and keeps the fallback.

## 4. Device checklist
Record device build, One UI version, APK version, date, Pass / Fail / Blocked / Not run.

| ID | Check | Matrix | Result |
|---|---|---|---|
| D01 | Sideload, restricted settings, onboarding, refusals | O1, E1 | Not run |
| D02 | Status-bar area, touch, gestures, tap outside | O2, O8, O9 | Not run |
| D03 | Secure lock screen: visibility, redaction, touch | O3 | Not run |
| D04 | Portrait alignment, idle shape | O6, O11 | Not run |
| D05 | Both landscape rotations | O7 | Not run |
| D06 | Notifications, actions, reply, codes, custom layout, pop-ups | N1–N8 | Not run |
| D07 | Ringer modes and Samsung modes; app changes nothing | V1, V3 | Not run |
| D08 | Volume keys, detection, approved volume option(s) | V4–V6 | Not run |
| D09 | Several media apps | M1–M3 | Not run |
| D10 | Timer and stopwatch: screen off, Doze, silent mode. Stop with notifications refused: automatic stop, app button, island button, locked and unlocked. Exact alarm refused or revoked. Both refused: start blocked | A1, A2 | Not run |
| D11 | Cellular and VoIP calls | C1–C4, C6 | Not run |
| D12 | Plug, unplug, low battery, time to full | B1–B3, B5 | Not run |
| D13 | Games, full-screen video | G1–G4 | Not run |
| D14 | Simultaneous events | P1, P2 | Not run |
| D15 | Reboot, swipe from recents, 24 h idle, service rebinding | Reliability | Not run |
| D16 | TalkBack, large text, contrast, reduced motion | Accessibility | Not run |
| D17 | Screenshot, recording, screen share of each content type | V8 | Not run |
| D18 | Always On Display, system and secure screens | O4, O5 | Not run |
| D19 | Animation smoothness and interruption | O10 | Not run |
| D20 | Settings, per-app rules, calibration persistence | E2 | Not run |
| D21 | Timer and stopwatch after process kill, reboot (before and after unlock), update, clock change, force stop | A2, A3 | Not run |
| D22 | Other apps' countdown, progress, Live Updates, navigation | A4, A6–A8 | Not run |

## 5. Performance and battery
Compare 24 h battery use with the service on and off; record Samsung usage figures. Deeper profiling needs a computer and stays unmeasured until available.

## 6. Release gates
Gates are checked **before** the tag or release is created (see Workflow §5).

**Pre-release**, tested on the CI debug APK of the commit to be tagged:
1. A01–A07 and lint pass.
2. D01 and D02 pass.
3. **D03 and D17 are mandatory:** both must be run and recorded. Not run or Blocked stops the pre-release.
4. D03: if private content appears on the lock screen, no publication. If the island is not visible there, lock-screen display is disabled and documented.
5. D17: if content appears in a capture, publication only with icon-and-app-name mode (Specification §10).
6. Untested items are listed.

**Stable release**, tested on the signed pre-release APK of the same commit:
1. All automated checks pass.
2. D03 and D17 are run again on this APK, with the same rules.
3. Every test for an enabled feature passes. A failed or blocked feature is disabled and documented; disabling changes the commit, so a new pre-release is required.
4. D07, D15, D16, D21 pass.
5. D11 passes if call features are enabled; D10 passes if timers are enabled.

## 7. Reporting
GitHub issues with the test ID. Remove names, messages and numbers from screenshots; the repository is public.
