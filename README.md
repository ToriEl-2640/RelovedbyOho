# OHO (Relovedby Oho)

An Android thrift-fashion storefront and admin console written in Kotlin with Jetpack Compose. Customers browse one-of-one pre-loved items, wishlist them, and check out. An admin mode manages inventory, orders, and listings. The app was scaffolded in Google AI Studio and then extended. It is a **single-device prototype**: all data lives in a local Room database and there is no backend service.

> Status: portfolio/demo project. It has not been released to any app store and has no users.

## Screenshots

_TODO: add screenshots (home, shop, product detail, checkout, admin dashboard)._

## What it does

**Customer mode**
- Home, shop catalogue with category and condition filters, and product detail with view counts.
- Natural-language search such as "dress under 15k". This is a local keyword parser, not an LLM.
- Cart, wishlist, checkout form (name, phone, email, address, delivery method), order confirmation and order history.
- One-of-one inventory lock: at order time each item is re-checked as `AVAILABLE`, then marked `SOLD`.
- "AI Stylist" chat and "Visual Search" screens. Both are **rule-based simulations** that match keywords (for example "brunch", "work", or "dress" in an image URL) to product categories. They call no model.
- Light, dark and system themes, an eye-comfort mode, an onboarding tutorial dialog, and an optional background music player (bundled MP3s).

**Admin mode** (toggled in-app with a role switch; there is no login)
- Dashboard with order count and revenue from paid orders.
- Inventory management, order status updates, discounting, dead-stock insights (items sitting unsold for a number of days), and an insights screen.
- AI listing assistant: given an intake photo URL, cost price and notes, it produces a listing draft (category, colour, title, description, tags, suggested price range).
  - If `GEMINI_API_KEY` is set to a real value, it makes a text-only REST request to the Gemini `generateContent` endpoint through OkHttp. The photo itself is not uploaded.
  - If the key is missing, is the placeholder, or the call fails, it falls back to a local heuristic generator.
  - Image-quality scoring is a hard-coded stub that always returns a good score.
- A "Future Seller" screen that describes a planned seller/payout model. It is informational only.

## Not implemented (be aware)

- No server or cloud sync. Orders, products and carts exist only in the on-device SQLite database.
- No user accounts or authentication. Admin mode is an unprotected toggle.
- No real payments. "Paystack" and "Direct Bank Transfer" are labels in the checkout UI, and orders are recorded as `PAID` immediately. No Paystack SDK or API is called.
- No SMS, voice, push notifications, maps or location. The manifest requests only `INTERNET` and `ACCESS_NETWORK_STATE`.
- Firebase AI, Firebase App Check, Retrofit and Moshi are declared as dependencies but no source code uses them yet.

## Tech stack

| Area | Choice |
|---|---|
| Language | Kotlin 2.2 |
| UI | Jetpack Compose, Material 3, Material icons extended, Coil for images |
| State | `AndroidViewModel` with `StateFlow`, Kotlin coroutines |
| Persistence | Room 2.7 (KSP), 4 entities: `products`, `cart_items`, `wishlist_items`, `orders` |
| Networking | OkHttp (used for Gemini REST call); Retrofit/Moshi on the classpath, unused |
| Build | Gradle Kotlin DSL, version catalog (`gradle/libs.versions.toml`), AGP 9.1.1, Secrets Gradle Plugin |
| SDK | `minSdk` 24, `targetSdk`/`compileSdk` 36, Java 11 |
| Tests | JUnit 4, Robolectric, Compose UI test (sample + business-logic unit tests) |
| Assets | 8 bundled MP3s in `res/raw`; Python scripts in `scripts/` that synthesise audio |

## Architecture

Single-module app with a simple layered layout (UI, ViewModel, repository, data sources). There is no dependency-injection framework and no navigation library. `ThriftViewModel` holds the current screen as an enum (`CustomerScreen` / `AdminScreen`) and `MainActivity` switches on it.

```
Compose screens  ->  ThriftViewModel (StateFlow)  ->  ThriftRepository  ->  Room DAOs
                                                                       \->  GeminiThriftService (OkHttp, optional)
```

## Project structure

```
app/src/main/java/com/example/
  MainActivity.kt            Entry point, screen switching, scaffold
  data/
    model/Models.kt          Room entities, enums, AI result models
    local/                   AppDatabase, DAOs (Product, Cart, Wishlist, Order), seed data, converters
    ai/GeminiThriftService.kt  Gemini REST call, local fallback, natural-language search parser
    repository/ThriftRepository.kt  Cart, wishlist, order placement, dead-stock insights
  ui/
    ThriftViewModel.kt       App state and actions
    customer/                Home, Shop, Product detail, Cart/Checkout, account and other screens
    admin/                   Dashboard, inventory, AI listing, orders, dead stock, insights
    components/              Shared composables, logo, tutorial dialog, music bar
    theme/                   Colours, typography, theme
  util/SalsaMusicPlayer.kt   Background MediaPlayer wrapper
app/src/test/                Unit tests (formatting, search parser, dead-stock logic, condition mapping)
scripts/                     Python audio generators for the bundled tracks
```

## Setup, build and run

Requirements: Android Studio with a recent AGP 9-compatible version, JDK 11 or newer, and an emulator or device on Android 7.0 (API 24) or higher.

1. Clone the repo and open it in Android Studio. The repository does not include `gradlew` or the wrapper JAR, so use Android Studio's Gradle sync (or a locally installed Gradle).
2. (Optional) Configure the Gemini key. Copy `.env.example` to `.env` and set:
   - `GEMINI_API_KEY`: key used by the admin AI listing assistant. Leave the placeholder to use the local fallback.
3. Run the `app` configuration on a device or emulator.
4. Tests: `./gradlew test` (or run from Android Studio).

Release signing reads `KEYSTORE_PATH`, `STORE_PASSWORD` and `KEY_PASSWORD` from the environment. Debug builds expect a `debug.keystore` in the repo root (it is git-ignored). Use your own, or adjust the signing config for local builds.

`.env`, `local.properties`, keystores, `google-services.json` and build outputs are git-ignored.

### Security note on the API key

`GEMINI_API_KEY` is compiled into the APK through `BuildConfig` and sent from the device as a URL query parameter. That is acceptable for local demos only. A production app should call Gemini through a backend proxy or Firebase AI Logic with App Check, so the key never ships in the client.

## Roadmap

- Replace the local-only data layer with a backend API (auth, products, orders) and sync.
- Real payment integration with server-side verification.
- Real authentication and role-based access for admin.
- Send the photo to a multimodal model for listing and visual search; remove the stubs.
- Move the key behind a proxy; enable R8 minification for release.
- Add navigation library, dependency injection, and more tests (repository and ViewModel).
