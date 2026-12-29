# Technical Decisions

Checked: **2026-12-29**. Re-verify before implementation and before each release.

Evidence: **Official** = publisher's page consulted. **Secondary** = third-party page; confirm first. **Unchecked** = known reference not re-read in this review.

## 1. Toolchain and libraries
| Item | Choice | Evidence | Source | Reason |
|---|---|---|---|---|
| Android Gradle plugin | 9.5.3 | Official | https://developer.android.com/build/releases/agp-9-5-0-release-notes | Stable; API 37; needs Gradle 9.6+, JDK 17; 9.6 is preview |
| Gradle | 9.9.4 | Official | https://gradle.org/releases/ | Latest patch with security fixes |
| Kotlin | 2.5.0 (fallback 2.4.21) | Official | https://kotlinlang.org/docs/whatsnew25.html | Latest stable; see risk T1 |
| JDK | 17 | Official | AGP page above | Minimum and default |
| compileSdk / targetSdk / minSdk | 37 / 36 / 31 | Proposal | AGP page; test device | 36 is testable on hardware; 31 provides `TelephonyCallback` |
| Compose libraries | 1.13.1 | Official | https://developer.android.com/jetpack/androidx/versions | Stable |
| Material 3 | 1.5.0 | Official | same | Settings screens |
| Compose BOM | 2026.12.x, resolve exact | Secondary | https://developer.android.com/develop/ui/compose/bom/bom-mapping | Choose the BOM mapping to 1.13.1 |
| AndroidX Core | 1.20.0 | Official | versions page | Stable |
| Activity | 1.13.1 | Official | versions page | Stable |
| Lifecycle | 2.11.1 | Official | versions page | 2.12 is RC |
| DataStore | 1.3.0 | Official | versions page | Settings storage |
| UI Automator (tests) | 2.4.1 | Official | versions page | System UI tests |
| Shizuku app | 13.6.0 (2025-05-25) | Secondary | https://github.com/RikkaApps/Shizuku/releases | Optional only |
| Shizuku API | 13.1.5 (2023-09) | Secondary | https://github.com/RikkaApps/Shizuku-API | Over 24 months old: not adopted until revalidated |

### CI actions
| Action | Version | Evidence |
|---|---|---|
| actions/checkout | 7.0.1 | Secondary |
| actions/setup-java | 6.3.0 | Secondary |
| gradle/actions/setup-gradle | 6.5.0, basic cache provider | Secondary; review cache component terms |
| actions/upload-artifact | 7.0.2 | Secondary |

Confirm each on its official release page and pin by commit SHA.

## 2. Platform facts
| Topic | Evidence | Source |
|---|---|---|
| Android 15+ redacts detected one-time codes from untrusted listeners | Official | https://developer.android.com/about/versions/15/behavior-changes-all |
| Android 17 adds background audio restrictions | Official | https://developer.android.com/about/versions/17/behavior-changes-17 |
| Advanced Protection on Android 17 limits accessibility to accessibility tools | Secondary, quoting Google | https://thehackernews.com/2026/10/android-17-advanced-protection-locks.html |
| Developer verification: global in 2027; advanced flow and limited distribution | Official | https://developer.android.com/developer-verification/guides/faq |
| Shizuku problems reported on Android 17 | Secondary, unconfirmed | https://sizuku.org/ |
| Accessibility overlay and service APIs | Unchecked | https://developer.android.com/reference/android/accessibilityservice/AccessibilityService |
| Notification listener | Unchecked | https://developer.android.com/reference/android/service/notification/NotificationListenerService |
| Media sessions | Unchecked | https://developer.android.com/reference/android/media/session/MediaSessionManager |
| Audio and ringer | Unchecked | https://developer.android.com/reference/android/media/AudioManager |
| Display cutout | Unchecked | https://developer.android.com/reference/android/view/DisplayCutout |
| Battery | Unchecked | https://developer.android.com/reference/android/os/BatteryManager |

All **Unchecked** references must be read before the related module is coded.

## 3. Decisions
| ID | Decision | Rationale | Rejected |
|---|---|---|---|
| D1 | Accessibility overlay | Owner approved; best chance above system bars and lock screen | `SYSTEM_ALERT_WINDOW` (possible limited fallback, later) |
| D2 | No window-content access | Least privilege | Screen reading |
| D3 | No network permission | Privacy | Telemetry, online artwork |
| D4 | Ringer read-only | Requirement | DND policy access |
| D5 | Shizuku deferred | No v1 feature needs it | Core dependency |
| D6 | Manual DI, no database | Small app | Hilt, Room |
| D7 | No Gradle wrapper binary through connector | Connector writes text | CI installs pinned Gradle |

## 4. Risks
- **T1:** Kotlin 2.5.0 is documented as fully compatible with Gradle up to 9.8.1, below the chosen 9.9.4. Prove the combination with AGP 9.5.3 in CI. If it fails, try Kotlin 2.4.21 after checking its table, or a secured Gradle 9.8 release if one exists.
- **T2:** D7 means CI setup must specify the Gradle version and checksum. Add the official wrapper later from the phone if possible.
- **T3:** Lock-screen behaviour may invalidate requirement parts of O3.

## 5. Migration policy
One dependency family per pull request; read the changelog; stable releases only; no deprecated API where a maintained replacement exists.
