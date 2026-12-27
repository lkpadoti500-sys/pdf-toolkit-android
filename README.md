# PDF Toolkit (Android)

Complete offline Android PDF Toolkit built with **Flutter 3.50**, **Dart 3.14**, **Material 3**, **Riverpod**, **Apache PDFBox-Android 2.0.27.0**, native **`android.graphics.pdf.PdfRenderer`**, and **Android Storage Access Framework (SAF)**.

## Download v1.1.1 APKs (All Under 30 MB, New PDF Logo)

- **[Download arm64-v8a — 22.6 MB (Recommended for modern Android phones)](https://github.com/lkpadoti500-sys/pdf-toolkit-android/raw/main/releases/PDF-Toolkit-v1.1.1-arm64-v8a.apk)**
  - SHA-256: `f2963e5d59f931dc8b47a4064041d3610dfc7d86ed2bbed3a9141d7dd98f1034`
- **[Download armeabi-v7a — 20.1 MB (Older 32-bit Android phones)](https://github.com/lkpadoti500-sys/pdf-toolkit-android/raw/main/releases/PDF-Toolkit-v1.1.1-armeabi-v7a.apk)**
  - SHA-256: `05473ccfb58aadbdcbbe4037353967e442f3fba918e98e3f0d16e64ce595f51c`
- **[Download x86_64 — 23.9 MB (Emulators / x86 tablets)](https://github.com/lkpadoti500-sys/pdf-toolkit-android/raw/main/releases/PDF-Toolkit-v1.1.1-x86_64.apk)**
  - SHA-256: `285de414a34073bfb3f5ea29f6b49bbbfba1d31c6702dafff3e12619f2944fb1`

## What's New in v1.1.1
- **New custom red PDF app logo**: replaced Flutter default icon across all Android densities (`mdpi`–`xxxhdpi`), round icon, Android 8+ adaptive icon, and Home screen header.
- Includes all **v1.1.0 deep PDF compression upgrades** (fixed opaque `ARGB_8888` skip bug, fixed shared `COSObject` deduplication, Grayscale mode, Extreme 55 DPI / Q20 preset, Extreme Raster Compress, metadata/thumbnail stripping).
- **Under 30 MB** APKs (R8 minification + resource shrinking + split-per-ABI + Dart obfuscation).

See [DEVELOPMENT_STATUS.md](DEVELOPMENT_STATUS.md) for verification details.
