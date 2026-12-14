# OHO (RelovedbyOho)

OHO is an Android app for an AI-assisted thrift fashion marketplace ("Pre-loved. Re-styled. Re-loved."): customers browse, wishlist and buy second-hand clothing, and an admin side manages inventory and orders. Prices are in Nigerian naira.

## Features

Customer side (Jetpack Compose screens under `ui/customer`):
- Home, shop with filtering, product detail, wishlist, cart, checkout, order confirmation and order history.
- AI stylist, visual search and natural-language search (`GeminiThriftService.parseNaturalLanguageSearch`).
- Light, dark and "eye comfort" themes.
- Background music player bar with bundled tracks (`res/raw`).

Admin side (`ui/admin`):
- Dashboard, inventory, orders, dead-stock insights, "future seller" view and AI listing generation.
- AI listing: calls the Gemini API when a key is configured, otherwise falls back to local heuristics in `GeminiThriftService`.

Data is stored locally with Room (`reloved_oho_database`: products, cart, wishlist, orders) and seeded on first launch from `InitialData`. There is no backend.

## Stack

Kotlin 2.2, Jetpack Compose (Material 3), Room + KSP, Coroutines/Flow, OkHttp/Retrofit/Moshi, Coil, Firebase (BoM, AI, App Check), Secrets Gradle plugin, Android Gradle Plugin 9.1. `minSdk 24`, `compileSdk 36`. Application ID `com.aistudio.relovedbyoho.thrfth`.

Layout: `app/src/main/java/com/example/{data,ui,util}`; unit tests in `app/src/test`; `scripts/` holds Python generators for the bundled audio (they need `ffmpeg`).

## Build and run

1. Install Android Studio with a recent Android SDK and JDK 11+.
2. Open the project folder in Android Studio and let Gradle sync. The Gradle wrapper properties are committed (Gradle 9.3.1) but the `gradlew` scripts are not, so use Android Studio or a local Gradle install.
3. Optional AI features: copy `.env.example` to `.env` and set `GEMINI_API_KEY` (the Secrets plugin reads `.env`, falling back to `.env.example`). With the placeholder value the app uses its local fallbacks. The key is compiled into `BuildConfig`, so it ends up inside the APK. Use a restricted key.
4. Optional Firebase: place your own `google-services.json` in `app/` (git-ignored). The build is configured to continue with a warning when it is missing.
5. Run the `app` configuration on a device or emulator.

Release builds read signing details from the `KEYSTORE_PATH`, `STORE_PASSWORD` and `KEY_PASSWORD` environment variables (default keystore path: `my-upload-key.jks` in the project root, git-ignored). Debug builds use `debug.keystore` in the project root (also git-ignored; generate your own with `keytool` or let Android Studio create one).

## Limitations

- Local-only data; no accounts, payments or server. The customer/admin switch (`ThriftViewModel.switchRole`) has no authentication.
- Part of the "AI" behaviour (image quality check, fallback listings) is heuristic, not model-driven.
- Room is configured with `fallbackToDestructiveMigration()`, so schema changes wipe local data.
