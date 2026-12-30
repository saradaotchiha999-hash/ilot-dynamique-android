# Technical Decisions

Checked: **2026-12-30**. Re-verify before implementation and before each release.

## 1. Toolchain: not fixed yet
Terms: **Documented** = inside every published compatibility range found. **May work** = meets AGP minimums but outside a published range; Kotlin states newer versions can be used with possible warnings or non-working features [R6]. Nothing below has been built.

| Candidate | AGP | Gradle | KGP and Compose plugin | Status | Cost |
|---|---|---|---|---|---|
| S | 9.3.1 | 9.7.0 | 2.4.21 | Documented [R1, R6, R7, R8] | Not latest patches; Gradle 9.7 line no longer gets free fixes [R11] |
| A | 9.4.1 | 9.8.1 | 2.5.0 | KGP table satisfied [R2, R6]; Kotlin 2.5 absent from D8/R8 table [R7] | Gradle 9.8 line no longer gets free fixes [R11] |
| L | 9.5.3 | 9.9.4 | 2.5.0 | May work: outside KGP ranges for AGP and Gradle [R3, R6]; D8/R8 not listed [R7] | Unsupported combination |
| N | 9.6 | per release notes | 2.5.0 by default | **Preview** on the official release list [R3, R4] | Not stable |

Facts:
- KGP 2.4.20–2.4.21: Gradle up to 9.7.0, AGP up to 9.3.1. KGP 2.5.0: Gradle up to 9.8.1, AGP up to 9.4.1 [R6].
- AGP 9.0–9.5 bundle KGP 2.2.10 by default; another version must be declared [R5].
- The Compose compiler plugin version matches the Kotlin version [R8].
- AGP 9.3, 9.4, 9.5 support API 37; minimum Gradle 9.5.0, 9.6.0, 9.6.0; JDK 17 [R1–R3].
- The 9.6 notes read show minimum Gradle 9.9.3; an older search copy showed 9.6.0. Re-read before use [R4].

**Recommendation:** start the CI proof with S if documented support matters most, and re-evaluate when AGP 9.6 is stable. The owner decides. Candidate S must also prove that Compose 1.13.1 and AndroidX binaries compile with Kotlin 2.4.21 (unverified).

## 2. Libraries
| Item | Proposed | Evidence | Ref |
|---|---|---|---|
| compileSdk / targetSdk / minSdk | 37 / 36 / 31 | Proposal; 36 matches test device | R3 |
| Compose libraries | 1.13.1 | Official | R10 |
| Material 3 | 1.5.0 | Official | R10 |
| Compose BOM | 2026.12.00 | Mapping to 1.13.1 inferred from table order; confirm | R9 |
| AndroidX Core | 1.20.0 | Official; compileSdk requirement unverified | R10 |
| Activity | 1.13.1 | Official | R10 |
| Lifecycle | 2.11.1 | Official | R10 |
| DataStore | 1.3.0 | Official; direct-boot use to be proven | R10, R16 |
| kotlinx-coroutines (+ test) | 1.11.0 | Shown in Kotlin docs; latest release unverified | R6 |
| UI Automator | 2.4.1 | Official | R10 |
| JUnit, AndroidX Test, Compose UI test | to be selected | **Unverified** | R10 |
| Shizuku | not adopted | App 13.6.0 (2025-05), API 13.1.5 (2023-09), secondary | R24 |

**Changelogs, known issues and migration notes have not been reviewed** for these libraries. This is required before adding each one.

### CI actions
| Action | Version | Evidence |
|---|---|---|
| actions/checkout | 7.0.1 | Secondary |
| actions/setup-java | 6.3.0 | Secondary |
| gradle/actions/setup-gradle | 6.5.0, basic cache provider | Secondary; terms to review |
| actions/upload-artifact | 7.0.2 | Secondary |

Confirm on official release pages and pin by commit SHA.

## 3. Decisions
| ID | Decision | Rationale | Rejected |
|---|---|---|---|
| D1 | Accessibility overlay (owner approved) | Primary approach | `SYSTEM_ALERT_WINDOW` |
| D2 | No window-content access | Least privilege | Screen reading |
| D3 | No network permission | Privacy | Telemetry |
| D4 | Ringer and volumes read-only | Requirement; Android 17 rules [R12] | Volume writes |
| D5 | Shizuku optional and deferred | No version 1 need | Core dependency |
| D6 | Manual DI, no database | Small app | Hilt, Room |
| D7 | No wrapper binary via connector | Connector writes text | CI installs pinned Gradle with checksum |
| D8 | `SCHEDULE_EXACT_ALARM`, `systemExempted` service | Timer is secondary [R14, R15] | `USE_EXACT_ALARM` |

## 4. Risks
- T1: toolchain choice (§1) trades documented compatibility against security maintenance.
- T2: lock-screen behaviour may make O3 unachievable.
- T3: Advanced Protection and developer verification limit who can install [R21, R23].

## 5. Migration policy
One dependency family per pull request; read the changelog; stable releases only; no deprecated API where a maintained replacement exists.

## References
**Read** = page or official excerpt consulted on 2026-12-29/30. **Unverified** = listed for checking, not read.

| ID | Source | Status |
|---|---|---|
| R1 | https://developer.android.com/build/releases/agp-9-3-0-release-notes | Read (excerpt) |
| R2 | https://developer.android.com/build/releases/agp-9-4-0-release-notes | Read (excerpt) |
| R3 | https://developer.android.com/build/releases/agp-9-5-0-release-notes | Read |
| R4 | https://developer.android.com/build/releases/agp-9-6-0-release-notes | Read |
| R5 | https://developer.android.com/build/migrate-to-built-in-kotlin | Read (excerpt) |
| R6 | https://kotlinlang.org/docs/_llms/gradle-configure-project.txt | Read |
| R7 | https://developer.android.com/build/kotlin-support | Read |
| R8 | https://developer.android.com/develop/ui/compose/setup-compose-dependencies-and-compiler | Read (excerpt) |
| R9 | https://developer.android.com/develop/ui/compose/bom/bom-mapping | Read |
| R10 | https://developer.android.com/jetpack/androidx/versions | Read 2026-12-29 |
| R11 | https://gradle.org/releases/ | Read |
| R12 | https://developer.android.com/about/versions/17/changes/bg-audio | Read |
| R14 | https://developer.android.com/develop/background-work/services/alarms | Read |
| R15 | https://developer.android.com/develop/background-work/services/fgs/service-types | Read (excerpt) |
| R16 | https://developer.android.com/privacy-and-security/direct-boot | Read (excerpt) |
| R17 | https://developer.android.com/reference/android/content/Intent | Read (excerpt) |
| R18 | https://developer.android.com/about/versions/15/behavior-changes-all | Read (excerpt) |
| R19 | https://developer.android.com/security/fraud-prevention/activities | Read (excerpt) |
| R20 | https://developer.android.com/reference/android/service/notification/NotificationListenerService | Read (excerpt) |
| R21 | https://developer.android.com/developer-verification/guides/faq | Read |
| R22 | https://support.google.com/android/thread/386271540/all-notification-access | Community thread, not official documentation |
| R23 | https://thehackernews.com/2026/10/android-17-advanced-protection-locks.html | Secondary; official page not found |
| R24 | https://github.com/RikkaApps/Shizuku-API | Secondary |
| R30 | https://developer.android.com/reference/android/accessibilityservice/AccessibilityService | Unverified |
| R31 | https://developer.android.com/reference/android/view/WindowManager.LayoutParams | Unverified |
| R32 | https://developer.android.com/reference/android/view/DisplayCutout | Unverified |
| R33 | https://developer.android.com/reference/android/media/session/MediaSessionManager | Unverified |
| R34 | https://developer.android.com/reference/android/media/AudioManager | Unverified |
| R35 | https://developer.android.com/reference/android/os/BatteryManager | Unverified |
| R36 | https://developer.android.com/reference/android/telephony/TelephonyCallback | Unverified |
| R37 | https://developer.android.com/reference/android/app/Notification | Unverified |
| R38 | https://developer.android.com/training/package-visibility | Unverified |
| R39 | https://developer.android.com/develop/ui/views/notifications/notification-permission | Unverified |
| R40 | https://docs.github.com/actions | Unverified |
| R41 | https://docs.github.com/repositories/releasing-projects-on-github | Unverified |
