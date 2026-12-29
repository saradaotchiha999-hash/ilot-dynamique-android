# Testing Strategy

**Status:** plan only. **No test has been written or run.**

## 1. Levels
| Level | Where | Covers |
|---|---|---|
| Unit (JVM) | GitHub Actions | Arbitration, rules, redaction, geometry, parsing |
| Android Lint | GitHub Actions | API levels, manifest, accessibility |
| Instrumented | CI emulator (API 31, 36, 37), added later | Settings, services with test notifications, screenshots |
| Manual | SM-A075F | Everything hardware or OEM dependent |

An emulator result never counts as Samsung verification.

## 2. Required automated cases
- Priority, interruption, restoration, coalescing and timeouts.
- Locked state never emits private text.
- Static check: no call to `setRingerMode`, `setInterruptionFilter`, or volume changes on ring or notification streams.
- Merged manifest contains no `INTERNET` permission.
- Geometry for rotations 0, 90, 270 with and without cutout.

## 3. Device checklist
Record device build, One UI version, APK version, date, and Pass / Fail / Blocked / Not run.

| ID | Check | Matrix | Result |
|---|---|---|---|
| D01 | Sideload, allow restricted settings, grant access | O1 | Not run |
| D02 | Overlay above status bar, touches work | O2, O8 | Not run |
| D03 | Secure lock screen: visible, redacted, touch | O3 | Not run |
| D04 | Alignment in portrait | O6 | Not run |
| D05 | Both landscape rotations | O7 | Not run |
| D06 | Notifications, actions, reply, one-time code | N1–N6 | Not run |
| D07 | All ringer modes and Samsung Modes | V1, V3 | Not run |
| D08 | Volume keys and slider | V4, V5 | Not run |
| D09 | Several media apps | M1–M3 | Not run |
| D10 | Own timer with screen off; Samsung Clock | A1, A2 | Not run |
| D11 | Cellular and VoIP calls | C1–C6 | Not run |
| D12 | Plug, unplug, low battery | B1–B3 | Not run |
| D13 | Games and full-screen video | G1–G4 | Not run |
| D14 | Simultaneous events | P1, P2 | Not run |
| D15 | Reboot, swipe from recents, 24 h idle | Reliability | Not run |
| D16 | TalkBack, large font, reduced motion | Accessibility | Not run |

## 4. Performance and battery
Measure on the device with a release build: compare 24 h of battery usage with the service on and off; note usage shown in Samsung settings; record transitions to spot jank. Deeper profiling needs a computer and remains **unmeasured** until one is available.

## 5. Reporting
Report failures as GitHub issues with the test ID. Remove names, messages and numbers from screenshots: the repository is public.

## 6. Release gate
All automated checks pass, and D01, D02, D04, D06, D07 and D15 have recorded results. Known failures are listed in the release notes.
