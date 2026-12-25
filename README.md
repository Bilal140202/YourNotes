# YourNotes

**Status, December 2026.** An offline-first Android notes app: text notes, checklists,
reminders, labels, audio notes and drawings, stored locally with no account.

What is true today:
- CI builds, lints and tests on every pull request and on demand, and installs and opens
  the built APK on API 26 and API 30 emulators. Both instrumentation jobs pass.
- Releases from 1.2.2 onwards are signed with the YourNotes release key, whose
  certificate fingerprint is in `SIGNING.md`. Every earlier release, up to and including
  v1.2.1, was a **debug build**, not a release build.
- The release workflow publishes only on a version tag. A manual dispatch builds and
  proves the APK but cannot publish.

What is not true, or not done:
- The screenshot tests exist but do not gate anything: this repo has no committed
  reference images. The workflow says so where the gate would be.
- Nothing has been uploaded to the Play Store from CI. The Play workflows are present and
  have never run to completion, because there are no Play credentials in this repo.
- The feature list below is what the code intends to do. It has not been verified
  feature by feature on a device, and it was written before the CI was ever green.

[<img src="/images/ic_launcher-playstore.png" align="left"
width="200" hspace="10" vspace="10">](/images/ic_launcher-playstore.png)

YourNotes is a powerful and elegant note-taking application designed for Android. Capture your thoughts, ideas, tasks, and inspiration with ease. Featuring a beautiful Material 3 design, rich text editing, reminders, labels, and much more — YourNotes helps you stay organized and productive wherever you go.

## Features

- **Rich Note Creation** — Create and edit text notes with a clean, intuitive editor.
- **Checklists** — Build task lists with interactive checkboxes to track your to-dos.
- **Reminders** — Set reminders for important notes so you never miss a deadline or event.
- **Labels & Organization** — Tag your notes with labels and keep everything neatly sorted.
- **Pinned Notes** — Pin important notes to the top of your list for quick access.
- **Color Coding** — Assign colors to your notes for visual categorization.
- **Background Images** — Personalize your notes by adding background images.
- **Drawing & Sketching** — Draw freehand sketches and diagrams to annotate your notes.
- **Audio Notes** — Record audio notes and play them back anytime.
- **Photo Attachments** — Snap a photo or pick one from your gallery to attach to a note.
- **Lazy Mode** — Auto-scrolling for hands-free reading of your notes.
- **Duplicate & Share** — Duplicate notes for easy reference or share them via email and messaging.
- **Archive & Delete** — Archive completed tasks or delete notes you no longer need.
- **Search** — Find any note instantly by keyword, label, or type.
- **Multiple Views** — Switch between list and column layouts for comfortable reading.
- **Offline Access** — All your notes are available offline, anytime.
- **Edge-to-Edge UI** — Modern, immersive full-screen experience on Android 15+.

## Built With

- **Clean Architecture** with modular design
- **Jetpack Compose** for declarative UI
- **Material 3** Design System
- **Hilt** for dependency injection
- **Kotlin Coroutines & Flows** for reactive programming
- **Room** for local database storage
- **Gradle Version Catalog** for dependency management
- **Convention Plugins** for shared build logic

## Tech Stack

| Layer | Technology |
|-------|-----------|
| UI | Jetpack Compose, Material 3 |
| Navigation | Compose Navigation with Hilt |
| Architecture | MVVM + Clean Architecture |
| Dependency Injection | Hilt |
| Database | Room |
| Reactive Programming | Kotlin Flows & Coroutines |
| Build System | Gradle with Convention Plugins |
| Version Management | Gradle Version Catalog |
| Splash Screen | Android SplashScreen API |
| Edge-to-Edge | Android 15 EdgeToEdge API |

## Screenshots

[<img src="images/screenshot1.png" width="200"
hspace="10">](images/screenshot1.png)
[<img src="images/screenshot2.png" width="200"
hspace="10">](images/screenshot2.png)
[<img src="images/screenshot3.png" width="200"
hspace="10">](images/screenshot3.png)
[<img src="images/Screenshot4.png" width="200"
hspace="10">](images/Screenshot4.png)
[<img src="images/Screenshot5.png" width="200"
hspace="10">](images/Screenshot5.png)

## Development

### Prerequisites

- **JDK 21** or later
- **Android Studio** (latest stable recommended)
- **Gradle** (bundled with Android Studio, or standalone)

### Building

```bash
# Clone the repository
git clone https://github.com/Bilal140202/YourNotes.git

# Navigate to the project directory
cd YourNotes

# Build the debug APK
./gradlew assembleDebug

# Build the release APK
./gradlew assembleRelease

# Build the release AAB (for Google Play)
./gradlew bundleRelease
```

### Project Structure

The project follows clean architecture with modularization:

```
YourNotes/
├── app/                          # Main application module
├── modules/
│   ├── common/                   # Shared utilities and extensions
│   ├── data/                     # Data layer (Room DB, repositories)
│   ├── ui/                       # UI utilities and components
│   └── designsystem/             # Design system (themes, typography)
├── feature/                      # Feature modules
│   ├── note/                     # Note creation, editing, listing
│   ├── notelistwithlabel/        # Notes filtered by label
│   ├── label/                    # Label management
│   ├── reminder/                 # Reminder management
│   └── settings/                 # App settings
├── core/
│   ├── common/                   # Core shared utilities
│   ├── database/                 # Room database setup
│   └── ui/                       # Core UI components
├── build-logic/                  # Gradle convention plugins
└── gradle/                       # Version catalog and wrapper
```

## Contribution

Contributions are welcome! If you'd like to contribute to YourNotes:

1. **Fork** the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. Open a **Pull Request**

### Feedback

Found a bug or have a feature request? [Open an issue](https://github.com/Bilal140202/YourNotes/issues) on GitHub.

## License

All rights reserved. See the [LICENSE](LICENSE) file for details.

## Author

**Bilal Ansari**

- Website: [ansaribilal.com](https://ansaribilal.com)
- GitHub: [Bilal140202](https://github.com/Bilal140202)

---

Built and maintained with help from [Muse](https://muse.ai/join), my personal AI agent — try it via my invite (referral code `1RPZ2J`; redeem in Settings within 48 hours of joining and we both get 1 billion Muse tokens).
