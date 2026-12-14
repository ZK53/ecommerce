# Stylish (Flutter E-Commerce App)

A Flutter e-commerce mobile application built around a fashion shopping UI. The app includes onboarding, authentication, product browsing, search, cart/checkout flow, favorites, and order history screens backed by a remote REST API.

> **Note:** This repository currently contains the app implementation and a default Flutter widget test template (`test/widget_test.dart`) that does not match the current app entrypoint.

## Overview

**Stylish** is a multi-screen Flutter app that lets a user:

- view onboarding and a get-started screen,
- create an account and sign in,
- browse featured categories, promotional sliders, and products,
- view product details,
- search products locally from the fetched product list,
- add/remove products from favorites,
- manage a cart and place an order,
- view active/completed/cancelled orders,
- navigate between Home, Items, and Profile from a bottom navigation shell.

The app uses a remote API for authentication, catalog data, favorites toggle requests, and order operations. Some UI/state behavior is handled locally in memory (for example, cart contents and favorite selection state in the current session).

## Features

### Onboarding & Session Flow
- Splash screen with a delayed auth check.
- Onboarding carousel (3 pages) with skip/next/get-started actions.
- Get Started screen with navigation to Login/Register.
- Session-based entry: if an access token exists in local storage, the app opens the main screen directly.

### Authentication
- Sign up with full name, phone, email, password, and confirm password.
- Basic client-side validation (required fields, email format, password confirmation).
- Sign in with email/password.
- Access/refresh tokens are stored locally using `shared_preferences` after login.
- API error messages are surfaced via snackbars.

### Product Discovery
- Home screen with:
  - search bar entry point,
  - featured categories loaded from API,
  - promotional slider/banner carousel loaded from API,
  - recommended products grid loaded from API.
- Items screen with category-based filtering and product grid.
- Product details screen with image, description, price, quantity selector, and add-to-cart action.
- Search screen that filters fetched products by name (client-side filtering).

### Favorites
- Favorite toggle on product cards/details.
- Favorites screen showing products currently marked as favorite.
- Favorite toggle sends a request to the API (`add_to_favorite`) and updates local in-memory favorite state.

### Cart & Checkout
- In-memory cart managed with Cubit.
- Add products to cart from product details (with quantity).
- Cart screen with quantity updates, item totals, subtotal/tax/delivery calculation, and order total.
- Checkout screen showing delivery address placeholder UI and order summary.
- Place order via API using cart items.

### Orders
- Orders screen with tabs: **Active**, **Completed**, **Cancelled**.
- Fetches grouped orders from API.
- Order details screen with item list and price breakdown.
- Cancel active order via API (from order details).
- "Track Driver" button currently shows a local snackbar message (no live tracking integration).

### Profile
- Profile screen with navigation to:
  - My Orders
  - My Favorites
  - Log out (returns to Get Started screen)

## Technologies & Packages

### Core
- **Flutter** (Material UI)
- **Dart SDK:** `^3.11.1` (from `pubspec.yaml`)

### Main Dependencies
| Package | Purpose (as used in code) |
|---|---|
| `flutter_bloc` | State management (`Cubit`/`BlocBuilder`/`BlocListener`) |
| `dio` | REST API client and interceptor-based token refresh handling |
| `shared_preferences` | Local storage for auth tokens/onboarding-related key |
| `flutter_screenutil` | Declared dependency (not observed in runtime UI setup) |
| `flutter_svg` | SVG asset rendering |
| `cupertino_icons` | iOS-style icon font |

### Dev Dependencies
- `flutter_test`
- `flutter_lints`

## Architecture

The project follows a **feature-first** structure with a lightweight layered approach inside features.

### High-level pattern
- **Feature-first organization:** `lib/features/<feature>/...`
- **Presentation layer:** screens/widgets + Cubit/State classes
- **Data layer:** repositories + models
- **Core/shared layer:** networking, caching, theme, constants, utilities, reusable widgets

### State management
- Uses **`flutter_bloc` / Cubit** for app state in features such as:
  - Auth (`AuthCubit`)
  - Products (`ProductCubit`)
  - Categories (`CategoryCubit`)
  - Sliders (`SliderCubit`)
  - Favorites (`FavouriteCubit`)
  - Cart (`CartCubit`)
  - Orders (`OrderCubit`)

### Networking
- Centralized `ApiHelper` wraps `Dio` for `GET/POST/PUT/DELETE`.
- Supports private requests by attaching `Authorization: Bearer <access_token>`.
- Includes a response interceptor that attempts token refresh on `401` using the stored refresh token and retries the original request.
- API endpoints are defined in `lib/core/newtwork/enpoints.dart`.

### Navigation
- Uses Flutter `Navigator` (imperative routing) with `MaterialPageRoute`.
- `MainScreen` hosts a bottom navigation shell (`Home`, `Items`, `Profile`) using `IndexedStack`.

### Notes on implementation details
- Cart state is stored in memory (not persisted).
- Favorites state is maintained in-memory in `FavouriteCubit`; the API is called on toggle.
- Search is performed locally by filtering already-fetched products.
- Some declared endpoints/constants are present but not all are used in the UI flow.

## Project Structure

```text
lib/
├── core/
│   ├── cache/                # SharedPreferences wrapper and cache keys
│   ├── constants/            # Asset path constants
│   ├── newtwork/             # Dio API helper and endpoint definitions
│   ├── theme/                # App colors and theme configuration
│   ├── utils/                # Validators and formatting helpers
│   └── widgets/              # Reusable UI components
├── features/
│   ├── auth/                 # Login/register models, repo, cubit, screens
│   ├── cart/                 # Cart model, cubit, cart/checkout screens
│   ├── category/             # Category model, repo, cubit
│   ├── favorites/            # Favorites repo, cubit, favorites screen
│   ├── home/                 # Home screen and promo banner widget
│   ├── main/                 # Main bottom-nav shell
│   ├── onboarding/           # Splash, onboarding, get started screens
│   ├── orders/               # Orders models, repo, cubit, screens/widgets
│   ├── product/              # Product models, repo, cubit, list/details screens
│   ├── profile/              # Profile screen
│   ├── search/               # Product search screen
│   └── silder/               # Slider/banner model, repo, cubit (folder name as in code)
└── main.dart                 # App entry point
```

Other important directories:
- `assets/images/` – product/category/onboarding images and SVG icons
- `assets/fonts/Montserrat/` – Montserrat font files
- `android/`, `ios/`, `web/`, `windows/`, `macos/`, `linux/` – platform targets

## Getting Started

### Prerequisites
- Flutter SDK compatible with Dart `^3.11.1`
- A configured Flutter development environment (Android Studio / VS Code / Xcode as needed)
- An emulator or physical device

### Installation
1. Clone the repository:
   ```bash
   git clone <your-repository-url>
   cd ecommerce
   ```

2. Install dependencies:
   ```bash
   flutter pub get
   ```

3. (Optional) Check your environment:
   ```bash
   flutter doctor
   ```

## Configuration

### API configuration
- The API base URL is currently configured in code:
  - `lib/core/newtwork/enpoints.dart`
- Endpoints used by the app include:
  - `login`, `register`, `refresh_token`
  - `products`, `categories`, `sliders`
  - `add_to_favorite`
  - `place_order`, `orders` (including cancel/complete actions)

### Local storage
- `shared_preferences` is initialized in `main.dart`.
- Stored keys include access token and refresh token (see `lib/core/cache/cache_keys.dart`).

### Assets
- Image and font assets are declared in `pubspec.yaml`.
- The Montserrat font family is configured as the app font.

### Secrets / sensitive data
- Do **not** hardcode private credentials, tokens, or secrets into the repository.
- This project does not include a `.env` file or secret management setup; if you adapt it for another backend, prefer secure configuration practices.

## How to Run

Run the app on a connected device/emulator:

```bash
flutter pub get
flutter run
```

To run on a specific device:

```bash
flutter devices
flutter run -d <device_id>
```

### Other useful commands
```bash
flutter analyze
flutter test
```

> **Testing note:** The included widget test is the default Flutter template and references `MyApp`/`ecommerce_app` patterns that do not match this project’s current `main.dart` (`StylishApp`). It may fail until updated.

## Project Status / Implementation Notes (Verified)

- The app is functional as a UI + API-integrated Flutter project based on the implemented source code.
- Android internet permission is enabled (`android/app/src/main/AndroidManifest.xml`).
- Some codebase naming/structure inconsistencies exist (for example `newtwork` and `silder` folder names), but they reflect the actual project structure.
- Some repository files/endpoints are present but appear unused in the current UI flow (e.g., an empty `home_repo.dart`, unused auth/profile endpoints).

## Future Improvements

No explicit roadmap/TODO documentation was found in the repository. Potential improvements should be based on product requirements rather than assumptions from the current code.

## Author

Author information could not be reliably identified from the repository metadata/source files.
