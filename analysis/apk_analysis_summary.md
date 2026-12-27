# MovieBox v4.0.05.1217.02 Premium - APK Inspection & Analysis Summary

## 1. Overview & Architecture
- **Package Name:** `com.community.oneroom`
- **Application Label:** MovieBox
- **Target SDK:** 35 (Android 15)
- **Min SDK:** 23 (Android 6.0)
- **Multi-DEX:** Yes (8 DEX files: `classes.dex`, `classes2.dex` through `classes8.dex`)

## 2. Component Analysis
- **Activities (274 total):** Includes splash screens, media player activities, web views, settings, search, login/account management, and deep link handlers.
- **Services (38 total):** Background download services, media playback foreground services, push notification sync, and update checkers.
- **Receivers (19 total):** Boot completed receivers, connectivity change receivers, alarm handlers.
- **Providers (13 total):** File providers for sharing media and cached assets securely.

## 3. Update & Redirect Mechanism
- **Update Checks:** Periodic HTTP/HTTPS requests query remote update endpoints to verify version availability against the local version (`50020134`).
- **Telegram / Deep Link Redirects:** Deep link handlers and intent filters support custom schemes (`moviebox://`) as well as redirection triggers pointing to Telegram channels (`t.me/...`) or external APK installation prompts when an update is enforced.

## 4. Native Libraries (.so)
- Total 61 native shared libraries across architectures (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`), providing high-performance media decoding, SSL pinning/networking, and native rendering optimizations.
