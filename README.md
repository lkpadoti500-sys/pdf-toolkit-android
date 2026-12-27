# PDF Toolkit (Android)

Complete offline Android PDF Toolkit built with **Flutter 3.50**, **Dart 3.14**, **Material 3**, **Riverpod**, **Apache PDFBox-Android 2.0.27.0**, native **`android.graphics.pdf.PdfRenderer`**, and **Android Storage Access Framework (SAF)**.

## Download v1.1.0 APKs (All Under 30 MB)

- **[Download arm64-v8a — 22.3 MB (Recommended for modern Android phones)](https://github.com/lkpadoti500-sys/pdf-toolkit-android/raw/main/releases/PDF-Toolkit-v1.1.0-arm64-v8a.apk)**
  - SHA-256: `02a72885355a5de8efcab9e2bd13a200a6e47c2f59516959ede20b77349928ec`
- **[Download armeabi-v7a — 19.8 MB (Older 32-bit Android phones)](https://github.com/lkpadoti500-sys/pdf-toolkit-android/raw/main/releases/PDF-Toolkit-v1.1.0-armeabi-v7a.apk)**
  - SHA-256: `79606c64ec3a4ae7d08bd645cff30418163542f08bbf56d20cf9066435941196`
- **[Download x86_64 — 23.7 MB (Emulators / x86 tablets)](https://github.com/lkpadoti500-sys/pdf-toolkit-android/raw/main/releases/PDF-Toolkit-v1.1.0-x86_64.apk)**
  - SHA-256: `0cbdd567c8ffbc83b7aee54573458909383b8400652c40fac73cf61de08120d1`

## What's New in v1.1.0
- **Much stronger PDF compression**:
  - Fixed opaque `ARGB_8888` images being skipped during recompression on Android
  - Fixed shared `COSObject` image deduplication so old large images are actually dropped across all pages
  - Added **Grayscale (Black & White)** compression (cuts an extra 30–50% on scans)
  - Added **Extreme (55 DPI, Q20)** and **Extreme Raster Compress** fallback for bloated scans & vector PDFs
  - Strips embedded thumbnails, XMP metadata, `PIECE_INFO`, and `OUTPUT_INTENTS`
- **APK size reduced under 30 MB** via R8 minification, resource shrinking, unused BouncyCastle PQC removal, per-ABI splitting, and Dart obfuscation.

See [DEVELOPMENT_STATUS.md](DEVELOPMENT_STATUS.md) for verification details.
