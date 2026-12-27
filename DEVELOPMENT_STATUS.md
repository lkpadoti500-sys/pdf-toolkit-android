# PDF Toolkit — Development Status

Last Updated: 2026-12-27  
Platform: Android (API 24+) · Flutter 3.50.0 · Dart 3.14.0 · Kotlin · Apache PDFBox-Android 2.0.27.0 · Android PdfRenderer · SAF  
Status Legend: `Not Started` | `In Progress` | `Implemented` | `Tested` | `Verified`

---

## v1.1.0 Upgrades (Deep PDF Compression + <30 MB APKs)

1. **Fixed opaque `ARGB_8888` skip bug (`AndroidImageTranscoder.kt`)**: PDFBox-Android's `PDImageXObject.getImage()` commonly returns `ARGB_8888` where `hasAlpha()` is `true` even on opaque scans/JPEGs. Previously those images were skipped! Now only actual `SMask`/`Mask` or genuinely transparent images are skipped; all opaque images are re-encoded to compact white-backed `RGB_565` JPEG with optional **Grayscale** conversion.
2. **Fixed shared `COSObject` image deduplication (`PdfEngine.kt`)**: Replaced `Set<COSObject>` skip with `Map<COSObject, PDImageXObject?>` so **every** page referencing a shared high-res image gets updated to the compressed image and the old giant object is fully dropped on save.
3. **Aggressive metadata & bloat cleanup (`PdfEngine.kt`)**: Strips catalog XMP `METADATA`, `PIECE_INFO`, `OUTPUT_INTENTS`, page `THUMB`nails, and measures actual raw stream length via `createRawInputStream()`.
4. **Added Extreme Compression & Raster Rebuild (`PdfRenderEngine.kt`, `PdfToolkitPlugin.kt`, `CompressPdfScreen`)**:
   - **Low**: `150 DPI`, `Q75` (keeps selectable text)
   - **Recommended**: `110 DPI`, `Q50` (strong reduction & sharp text)
   - **High**: `72 DPI`, `Q30` + optional raster fallback if smaller
   - **Extreme (Smallest Size)**: `55 DPI`, `Q20`, **Grayscale**, **Extreme Raster Compress** (keeps whichever output is strictly smaller!)
   - **Custom**: Quality `10%–95%`, DPI `45–200`, Downsample, Grayscale, Extreme Raster Compress, Strip metadata & thumbnails.
5. **Re-enabled <30 MB APK optimization (`build.gradle.kts`, `proguard-rules.pro`)**: R8 minification, resource shrinking, unused `org/bouncycastle/pqc/**` removal, `--split-per-abi`, and `--obfuscate --split-debug-info`.

---

## Builds & Automated Verification Results

| Check | Status | Result |
|---|---|---|
| Kotlin/JVM Real-PDF Tests (`PdfEngineTest.kt`) | Verified | **12/12 passed** |
| Kotlin/JVM Deep Verification (`PdfEngineVerificationTest.kt`) | Verified | **9/9 passed** (incl. shared `COSObject` compression >70% reduction, SHA-256 preservation, AES-128/256 permissions, 40p PDF, scanned PDF, 6 page-number positions, 6-step chained workflow, duplicate ZIP names, invalid/corrupt/0-byte rejection) |
| `:app:compileDebugKotlin` | Verified | **0 errors, 0 warnings** |
| `flutter analyze` | Verified | **0 issues found** |
| Flutter Unit & Widget Tests (`flutter test`) | Verified | **23/23 passed** |
| `PDF-Toolkit-v1.1.0-armeabi-v7a.apk` | Verified | **19.8 MB** (under 30 MB) |
| `PDF-Toolkit-v1.1.0-arm64-v8a.apk` | Verified | **22.3 MB** (under 30 MB — recommended for modern phones) |
| `PDF-Toolkit-v1.1.0-x86_64.apk` | Verified | **23.7 MB** (under 30 MB — emulators / x86 tablets) |
| On-Device / Emulator SAF & `PdfRenderer` Test | Not Started | Remote build VM has no Android emulator, `/dev/kvm`, or attached device |
