# SimpleNotesApp

Starter project for a simple Android notes app written in Kotlin with Jetpack Compose. So far it contains only the generated Compose scaffold (a Material 3 theme and a single screen); no notes functionality has been implemented yet.

**Category:** Personal · Learning project
**Status:** Prototype (initial scaffold only)
**Stack:** Kotlin · Jetpack Compose · Material 3 · Gradle (Kotlin DSL)

## Getting started

Requirements: Android Studio with JDK 11+ and Android SDK 36 (min SDK 29).

```bash
./gradlew assembleDebug     # build the debug APK
./gradlew installDebug      # install on a connected device or emulator
```

Or open the project in Android Studio and run the `app` configuration.

## Project structure

```
app/src/main/java/com/example/simplenotesapp/
├── MainActivity.kt   # entry point (Compose)
└── ui/theme/         # colors, theme and typography
```
