# PDF Toolkit — Development Status

Last Updated: 2026-12-27  
Platform: Android (API 24+) · Flutter 3.50.0 · Dart 3.14.0 · Kotlin · Apache PDFBox-Android 2.0.27.0 · Android PdfRenderer · SAF  
Version: **v1.2.0**

---

## Active Tools (10 Offline PDF Tools)

| # | Tool | Status |
|---|---|---|
| 1 | Merge PDF | Verified |
| 2 | Compress PDF (Clear-Quality Balanced Engine) | Verified |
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

## v1.2.0 Changes
- **Removed 5 tools** completely (`0` stray references across `lib/`, `test/`, and `android/`).
- **Upgraded PDF Compression for clear, sharp image quality**:
  - Replaced `RGB_565` with full **24-bit `ARGB_8888`** encoding in `AndroidImageTranscoder.kt` & `PdfRenderEngine.kt` (eliminates banding and keeps edges crisp).
  - Added **progressive step-down scaling** (`downscaleSharply`) halving >2× images cleanly before final resize.
  - Raised raster rebuild pixel cap (`6 MP`) and safe minimum quality/DPI floors (`Q25+` / `72 DPI+` standard, `Q30+` / `72 DPI+` raster).
  - Updated balanced presets: **Low** (`180 DPI, Q85`), **Recommended** (`150 DPI, Q75`), **High** (`120 DPI, Q62`, keeps selectable text), **Extreme** (`100 DPI, Q52`, smart raster rebuild), plus live quality guidance hint.
- **Includes custom red PDF app logo** (legacy mipmaps `mdpi`–`xxxhdpi`, round icon, Android 8+ adaptive icon, Home header logo).
- **Under 30 MB release APKs** (R8 minification, resource shrinking, unused BouncyCastle PQC lookup tables excluded, `--split-per-abi`, Dart obfuscation).

---

## Automated Verification & Builds

| Check | Status | Result |
|---|---|---|
| Kotlin/JVM Real-PDF Tests (`PdfEngineTest.kt`) | Verified | **9/9 passed** |
| Kotlin/JVM Deep Verification (`PdfEngineVerificationTest.kt`) | Verified | **9/9 passed** (SHA-256 preservation, AES-128/256 permissions, 40p PDF, scanned PDF, shared `COSObject` compression >70%, 6 page-number positions, chained workflow, duplicate ZIP, invalid/corrupt/0-byte rejection) |
| `:app:compileDebugKotlin` | Verified | **0 errors, 0 warnings** |
| `flutter analyze` | Verified | **0 issues found** |
| Flutter Unit & Widget Tests (`flutter test`) | Verified | **23/23 passed** (confirms exactly 10 tools & none of the 5 removed tools appear) |
| `PDF-Toolkit-v1.2.0-armeabi-v7a.apk` | Verified | **20.0 MB** (`4ae888ec6e60ada27024ec87e0df21f400dff68af38fbd21266d421b99f9ddf0`) |
| `PDF-Toolkit-v1.2.0-arm64-v8a.apk` | Verified | **22.5 MB** (`114e164720542a49956eea83c1901515889de2d7ac130aac619e0052b2836b6c`) |
| `PDF-Toolkit-v1.2.0-x86_64.apk` | Verified | **23.8 MB** (`244f38071d83a338df7d4abc3e69c1daf0bb4c271651fb1567e6db03bca69a90`) |
| On-Device / Emulator SAF & `PdfRenderer` Test | Not Started | Remote build VM has no Android emulator, `/dev/kvm`, or attached device |
