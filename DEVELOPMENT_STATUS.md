# PDF Toolkit — Development Status

Last Updated: 2026-12-27  
Platform: Android (API 24+) · Flutter 3.50.0 · Dart 3.14.0 · Kotlin · Apache PDFBox-Android 2.0.27.0 · Android PdfRenderer · SAF  
Version: **v1.3.0**

---

## Active Tools (10 Offline PDF Tools)

| # | Tool | Status |
|---|---|---|
| 1 | Merge PDF | Verified |
| 2 | Compress PDF (Clear-Quality Balanced + **Target File Size KB/MB**) | Verified |
| 3 | Delete Pages | Verified |
| 4 | PDF to JPG | Implemented (native `PdfRenderer`; UI/preview tested) |
| 5 | PDF to PNG | Implemented (native `PdfRenderer`; UI/preview tested) |
| 6 | Images to PDF | Verified |
| 7 | Add Image as New Page | Verified |
| 8 | Lock PDF (AES-128 / AES-256) | Verified |
| 9 | Unlock PDF | Verified |
| 10 | Add Page Numbers (6 positions, 5 formats) | Verified |

### Removed Tools (Completely deleted across UI, routes, services, providers, models, and native Kotlin engine)
- Split PDF
- Crop PDF
- Rotate Pages
- Reorder Pages
- Insert Blank Pages

---

## v1.3.0 Changes
- **Added Target File Size (`KB` / `MB`) Compression Mode**:
  - New native `TargetSizeCompressor.kt` binary-searches an adaptive quality/DPI ladder (`180/86` → `150/78` → `135/68` → `120/58` → `100/48` → `85/38` → `72/28`, with optional raster fallback ladder `150/80` → `125/66` → `105/54` → `90/42` → `72/32`).
  - Selects the **sharpest** tier that fits `≤ targetSizeBytes` while preserving selectable text and crisp `ARGB_8888` image clarity.
  - Handles already-under-target files cleanly and returns the smallest valid compressed PDF with an honest note if the requested target is physically unreachable.
  - Supports cancellation (`cancelFlag`) and cleans up temporary working files in `finally`.
  - Updated `PdfEngineModels.kt` (`targetSizeBytes: Long?`), `PdfToolkitPlugin.kt` (decrypted temp input support for encrypted PDFs + safe `Number?.toDouble()` casts), `pdf_compress_service.dart`, and `compress_pdf_screen.dart` (`KB`/`MB` unit toggle with live conversion, pre-filled at ~50% of original file size, quick chips `100 KB`, `200 KB`, `500 KB`, `1 MB`, `2 MB`, minimum 10 KB validation, dynamic CTA `Compress to ≤ <size>`).
- **Retains all v1.2.0 improvements**:
  - 10 focused offline tools (5 removed tools stay deleted with `0` stray references).
  - Full 24-bit `ARGB_8888` encoding, progressive step-down scaling (`downscaleSharply`), `6 MP` crisp raster cap, shared `COSObject` image deduplication, metadata/thumbnail stripping.
  - Custom red PDF app logo (legacy mipmaps `mdpi`–`xxxhdpi`, round icon, Android 8+ adaptive icon, Home header logo).
  - Under 30 MB release APKs (R8 minification, resource shrinking, unused BouncyCastle PQC tables excluded, `--split-per-abi`, Dart obfuscation).

---

## Automated Verification & Builds

| Check | Status | Result |
|---|---|---|
| Kotlin/JVM Real-PDF Tests (`PdfEngineTest.kt`) | Verified | **9/9 passed** |
| Kotlin/JVM Deep Verification (`PdfEngineVerificationTest.kt`) | Verified | **10/10 passed** (includes shared `COSObject` compression >70% and `testTargetSizeCompressorPicksSharpestFittingTierAndHonestFallback`) |
| `flutter analyze` | Verified | **0 issues found** |
| Flutter Unit & Widget Tests (`flutter test`) | Verified | **23/23 passed** (confirms 10 active tools & none of the 5 removed tools appear) |
| `PDF-Toolkit-v1.3.0-armeabi-v7a.apk` | Verified | **20.0 MB** (20,009,072 B · `65e2cda14edeb3badfa7583affdbf9b6be8e79ce2a1bbd65eeff619be8de2be3`) |
| `PDF-Toolkit-v1.3.0-arm64-v8a.apk` | Verified | **22.6 MB** (22,552,948 B · `61bd92ca45618e32c96a835e474176e49a04d7f7e0ab7500a62ee2bde17b4d60`) |
| `PDF-Toolkit-v1.3.0-x86_64.apk` | Verified | **23.8 MB** (23,788,360 B · `7a5ce3f3ca7ed020ffa9f454d1bf23702c07c9394b4fc5e99262dcfc676df864`) |
| On-Device / Emulator SAF & `PdfRenderer` Test | Not Started | Remote build VM has no Android emulator, `/dev/kvm`, or attached device |
