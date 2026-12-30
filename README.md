# AFCAT Prep — Clean-Room Signed APKs (v2.0.0)

Clean-room AFCAT-only Flutter Android app (`dev.afcatprep.afcat_prep`, `minSdk 24`, `targetSdk 36`, 100% offline, zero ads/trackers/proprietary EduRev code).

## Download v2.0.0 Signed APKs (Latest)

- **[`AFCAT_Prep_v2.0.0_arm64-v8a.apk`](releases/v2.0.0/AFCAT_Prep_v2.0.0_arm64-v8a.apk)** — **19 MB** (Recommended for modern Android phones, `versionCode 2002`)
  - SHA-256: `286e43cf547cd72c2229a5714b4b8f2f634d9f556b41f8bdabf2c5ffb4dc9f07`
- **[`AFCAT_Prep_v2.0.0.apk`](releases/v2.0.0/AFCAT_Prep_v2.0.0.apk)** — **52 MB** (Universal: `arm64-v8a`, `armeabi-v7a`, `x86_64`, `versionCode 2`)
  - SHA-256: `82b94f071ef29e00f1b168759424e04084640fdd81681e7ba43fef320ed3c4a9`

*(Direct raw link pattern: click a file above and tap **Download raw file**. Installs cleanly as an in-place upgrade over `v1.0.0`.)*

## What's New in v2.0.0 (Verified AFCAT Parity)

- Expanded to **70 original AFCAT-pattern MCQs** across 12 papers (incl. **Reading Comprehension common-passage set** & optional **EKT Engineering Drill**).
- **Mid-test pause & resume** (`ActiveTestSession`), **per-question timers**, **Practice Mode hints**, **Practice Mode calculator shortcut** (strictly disabled in Exam Mode), and **Report Question** logging.
- **Result Analytics upgrades:** estimated cut-off badge, `Easy`/`Medium`/`Hard` difficulty breakdown, `Marked` solution filter, per-question time badges, **Unattempted Tests** queue, and **Detailed Test Table**.
- **Offline JSON/CSV Question-Paper Importer** — load your own legally obtained AFCAT papers privately on device.
- **Profile & Study Parity:** **Subject Analytics**, **Rank / XP / Badges**, **Saved Revision Lists** (with reader bottom sheet), **LRU-20 Offline Cache Manager**, **Notifications Inbox**, and dedicated **Edit Profile** screen.

## Verification

- `dart analyze --fatal-infos --fatal-warnings`: No issues found
- `flutter test`: 16/16 passed (incl. 32-screen `320×640` dark-mode `1.3×` text-scale stress test)
- `zipalign -c -P 16 4`: OK (16KB page-aligned)
- `apksigner verify`: `v1+v2+v3` valid (`min-sdk 21`), `v2+v3` valid with 0 warnings (`min-sdk 24`)
- Zero dangerous/runtime/internet permissions

## Previous Release (v1.0.0)

- [`releases/v1.0.0/AFCAT_Prep_v1.0.0_arm64-v8a.apk`](releases/v1.0.0/AFCAT_Prep_v1.0.0_arm64-v8a.apk)
- [`releases/v1.0.0/AFCAT_Prep_v1.0.0.apk`](releases/v1.0.0/AFCAT_Prep_v1.0.0.apk)
