# KASIR TOKO Android Bridge – Bluetooth SPP (development build)

This project packages the audited web POS in a WebView and adds an Android Bluetooth Classic/SPP bridge for paired printers (including RPP02N models that support SPP).

## Features in this development snapshot
- Enumerate Android paired Bluetooth devices; select/connect and persist selected printer address.
- Direct ESC/POS text receipt and test print, disconnect, status check.
- Attempts reconnection to the saved printer when the app resumes.
- Clean profile/data defaults: no prior store profile, products, sales, or expense records embedded in this package. The app initializes from its local storage on first launch.
- Web POS layout revision retained (desktop cart side panel, responsive layout).

## Pair printer first
Android Settings > Bluetooth > pair the printer. Then in KASIR TOKO > Settings > Printer Bluetooth > choose/connect. On Android 12+ grant Bluetooth permission when prompted.

## Build APK for free via GitHub Actions
1. Create a GitHub repository and upload this project (contents, not nested folder).
2. Push to `main` or run workflow `Build KASIR TOKO APK` manually.
3. Download workflow artifact `kasir-toko-debug-apk`.

## Important validation limits
This is an integration development snapshot, NOT a verified release. Android build and physical printer testing were not completed in this environment (Android SDK/Gradle not available). RFCOMM connection behavior, permissions, reconnection, printer encoding/format, and receipt cut command should be tested on the actual Android phone and RPP02N model. Some RPP02N models may use different Bluetooth profiles or encoding. UTF-8 Indonesian text rendering may vary by printer firmware.
