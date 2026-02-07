# OTT App — Project Report

## 1. What Kind of Project Is This?

This is **not** a native Android (Java/Kotlin) project. It is a **cross-platform Flutter app** that runs on:

- **Android**
- **iOS**
- **Web**
- **Linux**
- **macOS**
- **Windows**

The app is an **OTT (Over-The-Top) streaming platform** — similar in concept to Netflix, Disney+, or Prime Video. It is a **movie/TV show discovery and streaming-style app** with:

- User accounts and profiles  
- Home feed with banners, continue watching, recommendations, and “Top 10”  
- Movie rentals and free movies  
- Search and discovery (mood/genre)  
- Profile with watchlist, rentals, and genres  
- Payment flow for rentals  

So in short: **Flutter-based OTT / streaming-style app**, deployable to Android (and other platforms).

---

## 2. Tech Stack

### Core framework & language

| Layer | Technology |
|-------|------------|
| **Framework** | Flutter |
| **Language** | Dart (SDK ^3.8.1) |
| **UI** | Material Design 3 (`useMaterial3: true`) |
| **Platform targets** | Android, iOS, Web, Linux, macOS, Windows |

### Dependencies (from `pubspec.yaml`)

| Package | Version | Purpose |
|---------|---------|--------|
| **flutter** | SDK | Core Flutter framework |
| **sqflite** | ^2.0.0+4 | SQLite database (local storage) |
| **path** | ^1.8.0 | File path utilities (used with sqflite) |
| **cupertino_icons** | ^1.0.8 | iOS-style icons |

### Dev dependencies

| Package | Purpose |
|---------|--------|
| **flutter_test** | Testing |
| **flutter_lints** | Linting / code style |

### Android-specific (when built for Android)

| Item | Value |
|------|--------|
| **Namespace / Application ID** | `com.example.ott_app` |
| **Build system** | Gradle (Kotlin DSL: `.gradle.kts`) |
| **Kotlin** | Used for Android host (MainActivity) |
| **Java compatibility** | VERSION_11 |
| **NDK version** | 27.0.12077973 (in app `build.gradle.kts`) |
| **Min/Target SDK** | From Flutter defaults |

### Data & storage

- **Local databases**: SQLite via **sqflite**
- **Databases used**:
  - `users.db` — user accounts (login/signup)
  - `banners.db` — home screen banners (table: `arss_slider`)
  - `movies.db` — movie catalog (table: `arss_video`)

No backend or cloud APIs are used; data is local (and some is hardcoded in the app).

---

## 3. App Structure & Features

### 3.1 Entry & navigation flow

1. **Splash screen** → typewriter “OTT” title → after 2 seconds → **Home screen**
2. **Home screen** has:
   - Top horizontal menu: Home | Film on Rent | Free Movies | Music Videos | Talk Shows | Documentary
   - Bottom navigation: **Home** | **Search** | **Reels** | **Friends** | **Profile**
3. **Login** is not the first screen; it is reached from **Profile** (Switch Account / Logout). After login/signup → **Profile** screen.

### 3.2 Screens & features

| Screen / area | File(s) | Features |
|---------------|---------|----------|
| **Splash** | `splash_screen.dart` | Typewriter “OTT” animation, then navigate to Home |
| **Home (tab)** | `home_screen.dart`, `home.dart` | Top menu + bottom nav; home content from `Home` widget |
| **Home content** | `home.dart` | Banners (from SQLite), Continue watching, Recommendation, Top 10 today; poster tap → movie detail (flip card) |
| **Film on Rent** | `filmonrent.dart` | Grid of rentable movies; price, validity; “Rent Now” → confirmation → **Payment screen** |
| **Free Movies** | `freemovies.dart` | Banner carousel + grid; flip cards for movie info (poster ↔ details) |
| **Music Videos / Talk Shows / Documentary** | `home_screen.dart` | Placeholder content only (“Content for Page 4/5/6”) |
| **Movie detail** | `movie_detail.dart` | Full-screen flip: poster → back (title, duration, year, cast, description, Watchlist/Play) |
| **Payment** | `paymentscreen.dart` | Name + rental duration; “Pay & Rent” → success dialog |
| **Search** | `search.dart` | Search bar; “Start Browsing” (Trending, Most Watched, New This Week); Discover by Mood (chips); Discover by Genre (chips); taps show Snackbar (no real search yet) |
| **Reels** | `reels.dart` | Placeholder: single base64 image in a bordered box |
| **Friends** | `Friends.dart` | Placeholder: “Friends PAGE” text |
| **Profile** | `Profile.dart` | Avatar, plan (e.g. Premium), stats (rated/commented); Continue watching carousel; Top genres table; My Rentals list; My WatchList; Account (Switch Account / Logout) → **Login** |
| **Login** | `login_page.dart` | Login / Sign up; username, password (and full name for signup); validation; “Show Saved Users” (debug table of all users from DB) |

### 3.3 Reusable UI components

| Component | Location | Purpose |
|-----------|-----------|--------|
| **FlipCard** | `FullscreenFlipDialog.dart` | Poster ↔ detail flip animation (used in Free Movies and dialogs) |
| **Bottom navigation** | `bottom_navigation.dart` | 5 items (Home, Search, Reels, Friends, Profile); fade transition between tabs |
| **MoodChip / GenreChip** | `search.dart` | Mood and genre selection chips |
| **_BrowsingCard** | `search.dart` | “Trending Now”, “Most Watched”, “New This Week” cards |

### 3.4 Data models

| Model | File | Main fields |
|-------|------|-------------|
| **User** | `models/user.dart` | id, username, fullname, password |
| **BannerItem** | `models/banner_item.dart` | id, slider (name), DateTime, base64 (image) |
| **MoviesItem** | `models/movies.dart` | id, CastId, MovieId, MovieName, MovieLength, Category, SubCategory, ImageVertical, ImageHorizontal, youtubelink, RealeaseDate, Price, Description |
| **MediaItem** | Defined in `home.dart` | imagePath, base64Image, title, imdb, duration, releaseYear, description (used for UI lists and detail) |
| **RentableMovie** | `filmonrent.dart` | Extends MediaItem; adds rentalPrice, rentalValidity |

### 3.5 Services (database helpers)

| Service | File | Role |
|---------|------|------|
| **UserDbHelper** | `services/user_db_helper.dart` | users.db: init, insert initial users, getUser, addUser, getAllUsers |
| **BannerDBHelper** | `services/banner_db_helper.dart` | banners.db: init, insert initial banners, getBanners |
| **MoviesDbHelper** | `services/movies_db_helper.dart` | movies.db: init, insert movies, getMovies |

### 3.6 Theming & design

- **Primary / accent**: Orange (`#FF7A00` / `#FF6F00`)
- **Background / surface**: Dark (`#121212` cinematic charcoal)
- **Theme**: Dark, Material 3, orange app bar and bottom bar
- **Assets**: `assets/images/`, `assets/banners/`, `assets/movies/`, `assets/poster/`, `assets/profile/` (logos, posters, avatars, banners)

### 3.7 What’s implemented vs placeholder

- **Fully implemented**: Splash, Home (banners, continue watching, recommendations, Top 10), Film on Rent + payment flow, Free Movies (with flip cards), Movie detail (flip), Search UI (mood/genre chips, browsing cards), Profile (continue watching, genres, rentals, watchlist, account options), Login/Signup and user DB, all three SQLite DBs.
- **Placeholder / minimal**: Music Videos, Talk Shows, Documentary (plain “Content for Page 4/5/6”); Reels (single image); Friends (“Friends PAGE”); actual search results and filtering not wired; Watchlist/Play on detail screen are UI only; Profile “Manage” plan and “Rent Again” are not implemented.

---

## 4. Directory structure (high level)

```
ott_app/
├── lib/                    # Dart source
│   ├── main.dart            # App entry, theme, initial user seed
│   ├── splash_screen.dart
│   ├── login_page.dart
│   ├── bottom_navigation.dart
│   ├── search.dart
│   ├── reels.dart
│   ├── Friends.dart
│   ├── Profile.dart
│   ├── HOME/
│   │   ├── home_screen.dart
│   │   ├── home.dart
│   │   ├── movie_detail.dart
│   │   ├── filmonrent.dart
│   │   ├── freemovies.dart
│   │   ├── paymentscreen.dart
│   │   ├── FullscreenFlipDialog.dart
│   │   └── documentary.dart, musicvideos.dart, talkshows.dart (if present)
│   ├── models/              # user, movies, banner_item
│   └── services/            # user_db_helper, banner_db_helper, movies_db_helper
├── assets/                  # images, banners, movies, poster, profile
├── android/                 # Android build (Gradle, manifest, Kotlin)
├── ios/
├── web/
├── linux/, macos/, windows/
├── pubspec.yaml
├── pubspec.lock
└── test/
```

---

## 5. Summary Table

| Aspect | Detail |
|--------|--------|
| **Project type** | Flutter cross-platform OTT / streaming-style app |
| **Primary platform** | Android (among others) |
| **Language** | Dart 3.x |
| **State** | setState (no Provider/Riverpod/Bloc) |
| **Database** | SQLite (sqflite) — users, banners, movies |
| **Backend** | None (local only) |
| **Auth** | Local login/signup (DB); no OAuth or tokens |
| **Notable UI** | Material 3 dark theme, orange accent, flip-card movie detail, horizontal carousels, bottom nav with fade |

This report is generated from the current codebase and reflects the app as of the latest read of the project files.
