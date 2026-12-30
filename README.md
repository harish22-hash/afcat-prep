# AFCAT Prep — Release APKs (v1.0.0)

Clean-room AFCAT Prep Flutter Android app (`dev.afcatprep.afcat_prep`, `targetSdkVersion 36`).

## Download Signed APKs

- **[`AFCAT_Prep_v1.0.0_arm64-v8a.apk`](releases/v1.0.0/AFCAT_Prep_v1.0.0_arm64-v8a.apk)** — **18 MB** (Recommended for modern Android phones, `versionCode 2001`)
  - SHA-256: `6c99feef185c5a5de64ff2e625e691fbc859fc6429f528cd6b41067bf1f2f281`
- **[`AFCAT_Prep_v1.0.0.apk`](releases/v1.0.0/AFCAT_Prep_v1.0.0.apk)** — **51 MB** (Universal: `arm64-v8a`, `armeabi-v7a`, `x86_64`, `versionCode 1`)
  - SHA-256: `aa6b082552e0b915f0c5dc1f714eaa5d6b054199a55f230287d0b101d4ee3f83`

## Verification

- `dart analyze --fatal-infos --fatal-warnings`: No issues found
- `flutter test`: 11/11 passed (including 21-screen `320×640` dark-mode `1.3×` text-scale stress test)
- `zipalign -c -P 16 4`: OK (16KB page-aligned)
- `apksigner verify`: `v1+v2+v3` valid (`min-sdk 21`), `v2+v3` valid with 0 warnings (`min-sdk 24`)
- Zero runtime/dangerous permissions (`allowBackup=false`, `usesCleartextTraffic=false`, `enableOnBackInvokedCallback=true`)

*(Click an APK file above on GitHub, then click **Download raw file** to download it directly to your phone or computer.)*
