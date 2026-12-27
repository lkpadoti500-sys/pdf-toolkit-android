# PDF Toolkit (Android)

Streamlined offline Android PDF Toolkit built with **Flutter 3.50**, **Dart 3.14**, **Material 3**, **Riverpod**, **Apache PDFBox-Android 2.0.27.0**, native **`android.graphics.pdf.PdfRenderer`**, and **Android Storage Access Framework (SAF)**.

## Download v1.3.0 APKs (All Under 30 MB)

- **[Download arm64-v8a — 22.6 MB (Recommended for modern Android phones)](https://github.com/lkpadoti500-sys/pdf-toolkit-android/raw/main/releases/PDF-Toolkit-v1.3.0-arm64-v8a.apk)**
  - SHA-256: `61bd92ca45618e32c96a835e474176e49a04d7f7e0ab7500a62ee2bde17b4d60`
- **[Download armeabi-v7a — 20.0 MB (Older 32-bit Android phones)](https://github.com/lkpadoti500-sys/pdf-toolkit-android/raw/main/releases/PDF-Toolkit-v1.3.0-armeabi-v7a.apk)**
  - SHA-256: `65e2cda14edeb3badfa7583affdbf9b6be8e79ce2a1bbd65eeff619be8de2be3`
- **[Download x86_64 — 23.8 MB (Emulators / x86 tablets)](https://github.com/lkpadoti500-sys/pdf-toolkit-android/raw/main/releases/PDF-Toolkit-v1.3.0-x86_64.apk)**
  - SHA-256: `7a5ce3f3ca7ed020ffa9f454d1bf23702c07c9394b4fc5e99262dcfc676df864`

## What's New in v1.3.0
- **Target File Size (`KB` / `MB`) PDF Compression**: Enter your desired size (with `KB`/`MB` toggle and quick chips: `100 KB`, `200 KB`, `500 KB`, `1 MB`, `2 MB`). The native binary-search engine picks the **sharpest** quality/DPI tier that fits `≤ target` while keeping text selectable and images crisp (`ARGB_8888`), with honest reporting if the target is physically unreachable.
- **Clear-quality preset compression**: **Low (180 DPI, Q85)**, **Recommended (150 DPI, Q75)**, **High (120 DPI, Q62)**, **Extreme (100 DPI, Q52)**, and **Custom**.
- **10 focused offline tools**: Merge PDF, Compress PDF, Delete Pages, PDF to JPG, PDF to PNG, Images to PDF, Add Image Page, Lock PDF, Unlock PDF, Add Page Numbers.
- Custom red PDF app logo + adaptive icons.
- All APKs under **30 MB** (R8 + resource shrinking + split-per-abi).

See [DEVELOPMENT_STATUS.md](DEVELOPMENT_STATUS.md) for verification details.
