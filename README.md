# Artistico for Android

A native Android app for artists to share their work, join communities and take part in weekly challenges.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Android 8.0+](https://img.shields.io/badge/Android-8.0+-34A853?style=flat-square&logo=android&logoColor=white)
![MVVM](https://img.shields.io/badge/Architecture-MVVM-555?style=flat-square)

> **Status:** the screens, navigation and state handling work, using sample data built into the app. There's no backend yet.

## What works today

- **Onboarding:** a five-page introduction, shown only until you finish it.
- **Sign in:** checks the form before sending it, remembers your session, and offers to save the password with Android's Credential Manager.
- **Explore:** a feed grouped into sections, with likes and pull to refresh.
- **Post details:** the artwork, its description and hashtags, and comments you can add to.
- **Challenges:** the current challenge with a live countdown, plus themes from previous weeks.
- **Connect:** tabs for communities and chats, with search. Both lists are empty until there's real data.
- **Profile:** follower counts, tabs for posts, bookmarks, pinned work and trophies, and log out.

**Not built yet:** creating accounts, Google sign-in, new posts and communities, challenge submissions, and global search.

## How it's built

The app has one activity and three layers. The UI only knows about the interfaces in `domain`, so sample data can be replaced with a real backend without changing any screens.

```text
ui/         Fragments and ViewModels, one package per feature
   ↓
domain/     Models and repository interfaces
   ↑
data/       Repository implementations (sample data for now) and Hilt bindings

core/       Shared helpers for flows, view binding and window insets
```

- **State:** each `ViewModel` exposes one `StateFlow` of UI state, and fragments collect it only while they're on screen.
- **Dependency injection:** Hilt connects each interface to its implementation in `data/di/RepositoryModule.kt`. That's the file to change when a backend is ready.
- **Navigation:** Jetpack Navigation. The first screen depends on whether you're signed in and have finished onboarding.
- **Storage:** DataStore keeps the session and onboarding flags.
- **UI:** Material Components with XML layouts and View Binding.

## Run it

You need Android Studio, JDK 17 or newer, and Android SDK 35. The app runs on Android 8.0 (API 26) and newer.

1. Get the code:

   ```sh
   git clone https://github.com/shivansh2603/artistico_android.git
   ```

2. The build needs a Firebase config file, which isn't in the repository. In the [Firebase console](https://console.firebase.google.com), create a project, add an Android app with the package name `com.example.artistico_android`, and save its `google-services.json` in the `app/` folder.
3. Open the project in Android Studio and run the `app` configuration.
4. Sign in with the demo account defined in `FakeAuthRepository.kt`. It only exists inside the app.

## Related

[artistico_android_flutter](https://github.com/shivansh2603/artistico_android_flutter) has the main screens built in Flutter.

---

Made by [Shivansh Prasad](https://github.com/shivansh2603)
