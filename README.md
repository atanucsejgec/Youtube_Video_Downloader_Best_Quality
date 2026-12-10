<p align="center">
  <img src="docs/hero.svg" alt="YT Downloader on an Android phone: a search goes through MainViewModel and SearchRepository to yt-dlp, a 1080p download is queued and runs in DownloadService, FFmpeg merges it to mp4 and MediaStore saves it to Downloads/YTDownloader" width="100%">
</p>

<div align="center">

[![Latest release](https://img.shields.io/github/v/release/atanucsejgec/Youtube_Video_Downloader_Best_Quality?style=for-the-badge&logo=youtube&logoColor=white&label=YT%20Downloader&color=00D4FF)](https://github.com/atanucsejgec/Youtube_Video_Downloader_Best_Quality/releases/latest)
![Android](https://img.shields.io/badge/Android-24%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Latest-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
[![License](https://img.shields.io/badge/License-MIT-00C87A?style=for-the-badge)](LICENSE)

**A powerful, beautiful YouTube downloader for Android built with Jetpack Compose**

<a href="https://github.com/atanucsejgec/Youtube_Video_Downloader_Best_Quality/releases/latest"><img src="docs/download.svg" alt="Download the Android APK" width="222"></a>

[⬇️ Download APK (GitHub Release)](https://github.com/atanucsejgec/Youtube_Video_Downloader_Best_Quality/releases/latest) • [📁 Google Drive (v1.0)](https://drive.google.com/file/d/13HQLQyJaN9MdxW8BPM3dLOZNOvq-98J3/view?usp=drive_link) • [🐛 Report Bug](https://github.com/atanucsejgec/Youtube_Video_Downloader_Best_Quality/issues/new) • [💡 Request Feature](https://github.com/atanucsejgec/Youtube_Video_Downloader_Best_Quality/issues/new)

</div>

---

## 📱 Screenshots

<div align="center">
  <table style="width:100%">
    <tr>
      <td width="33%" align="center">
        <img src="https://github.com/user-attachments/assets/a68f5cf9-ecb1-4f4d-91eb-efb463da539e" width="250" alt="Search Screen"/>
      </td>
      <td width="33%" align="center">
        <img src="https://github.com/user-attachments/assets/4ce17a16-e0c8-4f55-812e-1e2f02e70490" width="250" alt="Download Queue"/>
      </td>
      <td width="33%" align="center">
        <img src="https://github.com/user-attachments/assets/8c2bad24-04aa-4878-93a1-61c6e432b2e8" width="250" alt="Playlist Dialog"/>
      </td>
    </tr>
    <tr>
      <td align="center"><b>Smart Search</b></td>
      <td align="center"><b>Active Queue</b></td>
      <td align="center"><b>Playlist Selection</b></td>
    </tr>
  </table>
</div>

---

## ✨ Features

### 🎬 Core Download Features

<p align="center"><img src="docs/quality.svg" alt="Quality selection: 4K, 1080p, Max Bitrate or MP3 becomes exact yt-dlp options and an mp4, mkv or mp3 file" width="100%"></p>

* **Download YouTube videos** in multiple qualities — 4K, 2K, 1080p, 720p, 480p, 360p
* **Audio-only downloads** — MP3, M4A, Best Audio
* **Smart quality selection** — AV1 (smallest size), H.264 (most compatible), Max Bitrate
* **Accurate quality enforcement** — what you select is what you get, no surprise quality switches
* **Playlist support** — download entire playlists or select specific videos

### 🔍 Built-in YouTube Search

* Search YouTube directly inside the app — no browser needed
* Paste a URL or type any search query
* Browse results with thumbnails, uploader name, and duration
* One-tap add any result to the download queue

### 📋 Download Queue

<p align="center"><img src="docs/queue.svg" alt="Download queue: one item downloads while the others wait, the next starts automatically, and the foreground notification shows speed, ETA and queue count" width="100%"></p>

* Add multiple videos to a queue — downloads happen one after another automatically
* Live download progress per queue item with circular progress indicator
* Download speed display (MB/s or KB/s) per item
* Open and Share buttons appear instantly when each video finishes
* Clear completed downloads with one tap

### ⚡ Smart Queue Management

* While a video is downloading, freely search and add more videos to the queue
* The search panel and download section work completely independently
* Queue auto-starts next download immediately when current one finishes
* Cancel any active download without losing queued items

### 🔔 Background Download

* Downloads continue when the app is minimized
* Persistent foreground service notification shows:

  * Current video title
  * Download progress percentage
  * Download speed (MB/s)
  * ETA remaining
  * Queue count
* Cancel download directly from the notification

### ▶️ Playlist Selection

* Smart playlist detection — shows video count and title
* Download all or single video toggle
* **Select specific videos** from a playlist via a dialog:

  * All videos pre-selected by default
  * Select All / Deselect All buttons
  * Tap individual videos to toggle selection

### 📊 Download Info & Stats

* Video thumbnail preview with duration badge
* Channel/uploader name display
* Estimated file size shown per quality before downloading
* Actual downloaded file size shown after completion
* Open and Share the downloaded file directly from the app

### 🔄 Resume & Retry

* Failed downloads can be resumed from where they stopped
* Automatic retry options on failure
* Partial download cleanup on cancel

### 📋 Auto URL Detection

* Share a YouTube video directly from the YouTube app
* Open YouTube links directly in YT Downloader from any browser
* **Auto-paste clipboard detection** — when you reopen the app with a YouTube URL copied, a dialog prompts to add it automatically

### ⭐ Quality Memory

* Remembers your last used quality selection across app restarts

### 🔐 YouTube Login (Bot Detection Fix)

<p align="center"><img src="docs/login.svg" alt="YouTube login: signing in saves youtube_cookies.txt and yt-dlp gets --cookies, fixing the not-a-bot error" width="100%"></p>

* Sign in to YouTube via built-in WebView
* Fixes "Sign in to confirm you're not a bot" errors on some networks
* Cookies stored securely on device
* Sign out anytime from Settings

### ⚙️ Settings

* Choose download save location:

  * Downloads/YTDownloader (default)
  * Movies/YTDownloader
  * Music/YTDownloader
  * DCIM/YTDownloader
* Cache & temp file manager with size display
* One-tap deep clean of all cache and temp files
* YouTube login / logout management

### 🎨 Beautiful UI

* Dark navy gradient theme with cyan accent colors
* Smooth animations throughout — slide in, fade in, expand
* Animated search results disappear when adding to queue
* Glowing card borders and gradient progress bars
* Clean, modern Material 3 design

---

## 📲 Download & Install

### Direct APK Download

👉 **[Download Latest APK (GitHub Release)](https://github.com/atanucsejgec/Youtube_Video_Downloader_Best_Quality/releases/latest)** (recommended)

📁 **[Google Drive mirror (v1.0, older version)](https://drive.google.com/file/d/13HQLQyJaN9MdxW8BPM3dLOZNOvq-98J3/view?usp=drive_link)**

Every GitHub Release is built and signed by GitHub Actions from this repository's source. On the release page, open
**Assets** and download `YT-Downloader-vX.Y.Z.apk`. Older versions are on the [Releases](https://github.com/atanucsejgec/Youtube_Video_Downloader_Best_Quality/releases) page.

### Installation Steps

1. Download the APK from one of the links above
2. On your Android device, go to **Settings → Security**
3. Enable **"Install from Unknown Sources"** (or allow your browser/file manager when prompted)
4. Open the downloaded APK file
5. Tap **Install**
6. Open **YT Downloader** and enjoy!

> ⚠️ **Note:** Android may warn about installing apps from unknown sources. This is normal for APKs not from the Play Store. The app is safe and open source.

### Updating

New versions install over the old one and keep your settings and login.

> **Coming from the old Google Drive APK (v1.0)?** Releases from v1.1.0 on are signed with a new key, so Android
> shows "App not installed" over the old version. Uninstall the old app once, then install the new APK. After that,
> every update installs normally.

---

## 🛠️ Build from Source

### Prerequisites

* Android Studio Ladybug or newer
* JDK 17+ (the JDK bundled with Android Studio works)
* Android SDK with API 36
* Git

### Steps

```bash
# Clone the repository
git clone https://github.com/atanucsejgec/Youtube_Video_Downloader_Best_Quality.git

# Enter the directory
cd Youtube_Video_Downloader_Best_Quality

# Build debug APK
./gradlew assembleDebug
```

### Publishing a Release

`.github/workflows/release.yml` builds a signed release APK and publishes it as a GitHub Release whenever a
version tag is pushed:

```bash
git tag v1.2.0
git push origin v1.2.0
```

The version comes from the tag (`v1.2.0` → versionName `1.2.0`, versionCode `10200`). The signing key is kept in
the repository's Actions secrets (`ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`,
`ANDROID_KEY_PASSWORD`) and never in the code.

### Build Requirements

* **minSdk**: 24 (Android 7.0)
* **targetSdk**: 36 (Android 16)
* **ABIs**: `arm64-v8a`, `armeabi-v7a` (Optimized for physical devices)

---

## 🏗️ Tech Stack

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=kotlin,androidstudio,gradle,git,github&theme=dark)](https://skillicons.dev)

</div>

| Technology                 | Purpose                   |
| -------------------------- | ------------------------- |
| Kotlin                     | Primary language          |
| Jetpack Compose            | UI framework              |
| Material 3                 | Design system             |
| yt-dlp (youtubedl-android) | YouTube download engine   |
| FFmpeg                     | Video/audio merging       |
| Coil                       | Image loading             |
| Kotlin Coroutines          | Async operations          |
| StateFlow                  | Reactive state management |
| ViewModel                  | UI state holder           |
| Foreground Service         | Background downloads      |
| MediaStore API             | Gallery saving            |
| WebView                    | YouTube login             |

---

## 🗺️ App Architecture

```mermaid
flowchart TD
    A([📱 User]) -->|Paste URL / Search| B[MainActivity]
    B --> C{Input Type?}
    C -->|YouTube URL| D[MainViewModel]
    C -->|Search Query| E[SearchRepository]
    E -->|yt-dlp search| F[Search Results UI]
    F -->|Add to Queue| D
    D -->|Enqueue| G[DownloadQueue]
    G -->|Start Download| H[DownloadService\nForeground Service]
    H -->|yt-dlp + FFmpeg| I[(MediaStore\nLocal File)]
    H -->|Progress Updates| J[Notification]
    H -->|StateFlow| K[Queue UI]
    K -->|Open / Share| I

    style A fill:#00D4FF,color:#000
    style H fill:#7F52FF,color:#fff
    style I fill:#3DDC84,color:#000
    style J fill:#FF6B35,color:#fff
```

---

## 📁 Project Structure

```text
app/src/main/java/com/example/youtubedownloader/

├── MainActivity.kt               # Entry point, URL intent handling
├── MainViewModel.kt              # Core logic, state management, downloads
├── DownloadService.kt            # Foreground service for background downloads
├── DownloadQueue.kt              # Queue state management
├── SearchRepository.kt           # YouTube search via yt-dlp
├── CacheManager.kt               # Cache cleanup utilities
├── CookieHelper.kt               # YouTube auth cookie management
├── DownloadPrefs.kt              # User preferences & download location

└── ui/
    ├── DownloadScreen.kt
    ├── SearchComponents.kt
    ├── QueueComponents.kt
    ├── DownloadProgressCard.kt
    ├── CompletedCard.kt
    ├── PlaylistSelectionDialog.kt
    └── YouTubeLoginScreen.kt
```

---

## 🔑 Permissions

| Permission                   | Reason                               |
| ---------------------------- | ------------------------------------ |
| INTERNET                     | Download videos and search YouTube   |
| FOREGROUND_SERVICE           | Keep downloads running in background |
| FOREGROUND_SERVICE_DATA_SYNC | Background download service type     |
| POST_NOTIFICATIONS           | Show download progress notification  |
| WRITE_EXTERNAL_STORAGE       | Save files on Android 8 and below    |

---

## 🚀 How to Use

### Download a Single Video

1. Open the app
2. Paste a YouTube URL or type a search query
3. Tap **Search Video**
4. Select video
5. Choose quality
6. Tap **DOWNLOAD**

### Search YouTube & Download

* Type search term
* Tap **Search Video**
* Tap **+** to add
* Select quality
* Tap **DOWNLOAD**

### Queue Multiple Downloads

* Start one download
* Add more while downloading
* Queue continues automatically

### Download a Playlist

* Paste playlist URL
* Select videos
* Download all or selected

### Background Download

* Press home button
* Track progress via notification

---

## ⚙️ Supported Formats

### Video

* MP4 (360p–4K, merged by FFmpeg)
* MP4 · AV1 (High Quality · Low Size: the highest AV1 stream, often up to 4K)
* MP4 · H.264 + AAC (Most Compatible: plays on every phone and TV, usually up to 1080p)
* MKV (Max Bitrate · Largest Size)

### Audio

* MP3 (converted with FFmpeg)
* M4A
* Best audio in its original format

---

## ❓ FAQ

**Q: I get "Sign in to confirm you're not a bot". What do I do?**
Open **Settings → YouTube Login** and sign in. The app passes your YouTube cookies to yt-dlp, which fixes this error on most networks.

**Q: AV1 or H.264: which one should I pick?**
**AV1** gives the best picture for the smallest file, but some older phones and TVs can't play it. **H.264** plays everywhere; pick it if an AV1 file won't play.

**Q: Why is my download slow?**
Speed depends on your network and on YouTube. The app already downloads 4 fragments at a time, and a stopped download resumes where it left off.

**Q: Where are files saved?**
In **Downloads/YTDownloader** by default. You can switch to Movies, Music or DCIM in Settings.

**Q: Are Shorts supported?**
Yes. Paste or share a Shorts link like any other video.

---

## ⚠️ Disclaimer

This app is intended for personal use only. Respect YouTube's Terms of Service.

---

## 👨‍💻 Developer

<div align="center">

**Atanu Biswas**

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/atanucsejgec)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/atanu-biswas-58aa0b28b/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/atanubiswas7450/)

Built with ❤️ for the Android community

</div>

---

## 🤝 Contributors

<div align="center">

[![Contributors](https://contrib.rocks/image?repo=atanucsejgec/Youtube_Video_Downloader_Best_Quality)](https://github.com/atanucsejgec/Youtube_Video_Downloader_Best_Quality/graphs/contributors)

*Thank you to everyone who has contributed to this project!*

</div>

---

## 📄 License

This project is released under the [MIT License](LICENSE). Copyright (c) 2025 Atanu Biswas.

The APK includes [youtubedl-android](https://github.com/JunkFood02/youtubedl-android), licensed under GPL-3.0, so the built app is distributed under GPL-3.0.

---

## 🙏 Acknowledgements

* yt-dlp
* youtubedl-android
* FFmpeg
* Coil
* Jetpack Compose

<sub>The Android robot is reproduced or modified from work created and shared by Google and used according to terms described in the [Creative Commons 3.0 Attribution License](https://creativecommons.org/licenses/by/3.0/).</sub>

---

<div align="center">

⭐ If you find this app useful, please star the repository! ⭐

[⬇️ Download APK (GitHub Release)](https://github.com/atanucsejgec/Youtube_Video_Downloader_Best_Quality/releases/latest) • [📁 Google Drive (v1.0)](https://drive.google.com/file/d/13HQLQyJaN9MdxW8BPM3dLOZNOvq-98J3/view?usp=drive_link)

</div>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F52FF,100:00D4FF&height=120&section=footer&animation=fadeIn" width="100%"/>
</p>
