# 🎵 MyMusicPlayer

A modern, feature-rich, and beautifully designed music streaming and playback Android application built with **Jetpack Compose**, **Material 3**, and **Jetpack Media3**. `MyMusicPlayer` connects with music APIs (such as Audius) to stream tracks, browse albums, display live synchronized lyrics, and deliver a seamless audio experience.

---

## 📸 Screenshots

<div align="center">
  <img width="260" alt="Dashboard & Player" src="https://github.com/user-attachments/assets/8cb602bb-c1c4-41d9-930f-7aaa89c0d837" />
  <img width="260" alt="Now Playing & Controls" src="https://github.com/user-attachments/assets/0f5236db-31f0-473a-9f90-0e2328872e14" />
  <img width="260" alt="Albums & Discovery" src="https://github.com/user-attachments/assets/17555813-ac65-4d26-800c-da2878b881dc" />
  <img width="260" alt="Lyrics & Details" src="https://github.com/user-attachments/assets/51175956-dac7-4e3f-bcfb-3f7c2d81115c" />
</div>

---

## ✨ Features

- **🎧 Seamless Audio Playback**: Powered by **Jetpack Media3 ExoPlayer** and background playback services (`MusicPlaybackService`) with full notification and lock-screen controls.
- **🎨 Modern Material 3 UI**: Implements Google's latest Material 3 design guidelines with dynamic theming, smooth transitions, and custom Compose layouts.
- **🌊 Explore & Stream**: Integrated with Audius API to browse trending tracks, albums, artist playlists, and stream high-quality music on demand.
- **📜 Live Synchronized Lyrics**: Custom lyric parser (`LricParser`) displaying real-time synced lyrics during playback.
- **⚡ High Performance & Responsiveness**: Shimmer loading effects (`ShimmerComponent`), efficient image caching via **Coil**, and reactive state management with **Kotlin Coroutines & Flows**.
- **🧭 Modern Navigation**: Built using **Jetpack Navigation 3** (`Navigation3`) for robust and type-safe screen routing.

---

## 🛠️ Tech Stack & Architecture

- **UI Toolkit**: [Jetpack Compose](https://developer.android.com/jetpack/compose) + [Material 3](https://m3.material.io/)
- **Architecture**: MVVM (Model-View-ViewModel) with Unidirectional Data Flow (UDF)
- **Dependency Injection**: [Hilt](https://dagger.dev/hilt/)
- **Audio Engine**: [Jetpack Media3 / ExoPlayer](https://developer.android.com/guide/topics/media/media3) (`1.9.2`)
- **Networking**: [Retrofit 2](https://square.github.io/retrofit/) & [OkHttp](https://square.github.io/okhttp/) (Logging Interceptor)
- **Image Loading**: [Coil 3](https://coil-kt.github.io/coil/)
- **Navigation**: [Jetpack Navigation 3](https://developer.android.com/guide/navigation)
- **Concurrency**: Kotlin Coroutines & Flow

---

## 📂 Project Structure

```tree
com.example.mymusicplayer
│
├── MusicManager/        # Music playback service & controller manager
├── model/               # Data models (Audius responses, lyric models)
├── network/             # Retrofit API services and clients
├── playerUi/
│   ├── compose/         # Jetpack Compose UI components & screens
│   │   ├── dashBoard/   # Dashboard, Album, and Router screens
│   │   └── playerScreen/# Full-screen player and controls
│   ├── navigation/      # Navigation state and router definitions
│   └── MusicPlayerViewModel.kt # Main UI state holder & business logic
├── ui/theme/            # Material 3 colors, typography, and theme
└── Utils/               # Lyric parser and network helpers
```

---

## 🚀 Getting Started

### Prerequisites
- Android Studio Ladybug or newer
- JDK 11 or higher
- Android SDK (Compile SDK 37, Min SDK 24)

### Building & Running
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/MyMusicPlayer.git
   ```
2. Open the project in Android Studio.
3. Sync project with Gradle files.
4. Run the app on an Android emulator or a physical device (`minSdk 24+`).

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
