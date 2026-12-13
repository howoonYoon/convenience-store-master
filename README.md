# Convenience Store Master (편의점 마스터)

> An Android community app for sharing convenience store food recipes
> Mobile Programming term project, Spring 2021 (Team 7)

Convenience Store Master lets users post, browse, and bookmark "convenience store recipes": dishes made by combining items bought at a convenience store. It includes a recipe board, a free board, a map of nearby convenience stores, and notifications for comments and likes.

- 🎬 Demo video: https://www.youtube.com/watch?v=YtRlfFlG8Eo

## Features

| Feature | Description |
| --- | --- |
| **Recipe sharing** | Post recipes with photos, ingredients, price, and category. Supports comments and likes |
| **Free board** | General posts and comments about convenience stores |
| **Recipes by category** | Browse by price (under ₩5,000 / ₩5,000–10,000 / over ₩10,000), food type (meal, drink, dessert, other), and tag (diet, bulk-up, sugar rush, stress/spicy) |
| **Search & bookmarks** | Search recipes and save them to your bookmarks |
| **Nearby stores** | Shows convenience stores within 500 m of your current location on Google Maps |
| **Notifications** | FCM push notification when someone comments on or likes your post. Notification history is stored in SQLite |
| **Account & My Page** | Sign up, log in, reset password, set a profile picture (camera or gallery). View your posts, recipes, comments, and bookmarks |
| **Home** | Banner image slider and popular recipes |

## Tech Stack

- **Android (Java)**: minSdk 21, targetSdk 30
- **Firebase**: Authentication, Cloud Firestore (posts and user data), Storage (images), Cloud Messaging (push notifications)
- **SQLite**: notification history
- **Google Maps / Places API**: nearby store search
- Libraries: Glide, OkHttp, CircleImageView, CircleIndicator, Jetpack Navigation

## Project Structure

```
app/src/main/java/com/example/mobileprogramming_termproject/
├── login/          # Start screen, login, sign-up, password reset
├── Member/         # User profile setup
├── ui/
│   ├── home/       # Home (image slider, popular recipes)
│   ├── map/        # Nearby convenience store map
│   ├── alarm/      # Notification list (SQLite)
│   ├── myPage/     # My Page, bookmarks, my posts/recipes/comments
│   └── searchResult/
├── community/      # Recipe and free board lists and detail screens
├── writingContent/ # Post editors and post models
├── menu/           # Category screens by price, food type, and tag
├── adapter/        # RecyclerView adapters
├── service/        # FCM message handling
├── Camera/, Gallery/  # Profile photo capture and selection
└── MainActivity.java
```

## Getting Started

1. Open the project in Android Studio (Android Gradle Plugin 4.1.3, JDK 8).
2. Create a Firebase project and put your own `google-services.json` in `app/`. This file is not included in the repository.
3. Replace the placeholder keys with your own:
   - `YOUR_GOOGLE_MAPS_API_KEY` in `AndroidManifest.xml` and `ui/map/mapFragment.java` (Google Maps / Places API)
   - `YOUR_FCM_SERVER_KEY` in `service/fcm.java` (Firebase Cloud Messaging server key)
4. Build and run on an emulator or device.

> This project was built in 2021, so a recent Android Studio may require upgrading Gradle. `jcenter()` has also been shut down, and the original Firebase backend may no longer be available.

## Team

| Name | Responsibilities |
| --- | --- |
| Howoon Yoon (윤호운) | Search, map, banner slider, UI, final presentation |
| Tak Jeon (전탁) | Recipe board and free board, bookmarks, proposal presentation |
| Wooseok Choi (최우석) | Boards, My Page, sign-up and user management, proposal slides |
| Suha Hwang (황수하) | Notifications, SQLite, FCM push, UI, final slides |

Original repository: https://github.com/JEONTAK/MobileProgramming_termProject
