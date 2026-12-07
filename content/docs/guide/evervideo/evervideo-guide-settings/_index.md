---
title: "Settings"
date: 2020-02-01
lastmod: 2026-06-01
description: "Explore every setting in Evervideo — Multimedia Player (video equalizer, scaling, rotation, display mode, frames per second), Audio (equalizer, sample rate, channels, IO buffer, mixed mode), Subtitles (subtitle track, subtitle file, font size, libass), Library, File Manager, Wi-Fi Drive, Widgets, Personalization, Language, Passcode, Backup & Restore — for iPhone, iPad, and Mac."
keywords: [
  "Evervideo settings", "video player configuration", "premium upgrade Evervideo",
  "Picture-in-Picture settings", "video equalizer settings",
  "video scaling mode", "video rotation", "hardware decoder iPhone",
  "subtitle settings", "libass settings",
  "external subtitle file", "subtitle font",
  "audio equalizer settings", "audio output sample rate",
  "audio output channels", "IO buffer duration", "mixed mode audio",
  "WiFi Drive video", "Evervideo widgets",
  "Evervideo backup restore", "Evervideo passcode",
  "Evervideo language", "Evervideo personalization"
]
tags: ["guide", "evervideo", "settings"]
readingTime: 16
aliases:
  - /post/evervideo-guide-settings/
  - /guide-evervideo-settings/
---


The Settings screen is the control center of Evervideo. From here you can upgrade to Premium, configure the video and audio engines (system codecs or FFmpeg), set up subtitles (subtitle track, subtitle file, font size, libass), organize the media library, set up the file manager, enable Home Screen widgets, back up your data, and access help and legal information. Sections are grouped under headers: Purchases & Updates, App preferences, Help, Feedback & More, Legal & Privacy.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Settings Main Screen" image="/docs/guide/evervideo/img/evervideo-settings.webp" >}}
{{< /cards >}}

## Upgrade to Premium

Upgrade the application to the Premium version to remove all limits. The free version of the application offers a one-time lifetime in-app purchase and two subscription options (1 month and 1 year) to remove all restrictions and upgrade to Premium.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Upgrade to Premium" image="/docs/guide/evervideo/img/evervideo-upgrade-to-premium.webp" >}}
{{< /cards >}}

**Family Sharing** is enabled for all purchases and plans, so you can share the Premium version with up to five members of your family at no extra cost.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Select a Premium Plan" image="/docs/guide/evervideo/img/evervideo-select-premium-plan.webp" >}}
{{< /cards >}}

## Sharing Purchases Between iOS and Mac

Lifetime purchases and subscriptions are shared between iOS and Mac using **iCloud** to sync this information. If you have Premium on your iOS device, ensure you have the latest version installed and that iCloud is enabled. Start the app on iOS and wait one minute for purchase information to upload to iCloud, then launch the Mac version — Premium should activate automatically.

You can also tap the **Restore Purchases** button in the app settings. Ensure you have an internet connection and are signed in to the same iCloud and App Store account on both devices.

## Restore Purchases on a New Device

To restore your purchase on a new device, use the **Purchases → Restore Purchases** menu. You'll see the list of your purchases. If you don't see all of them, confirm the device is connected to the same Apple ID that was used to make the purchases, and make sure iCloud is enabled.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Purchases Menu in Settings" image="/docs/guide/evervideo/img/evervideo-purhases-menu-in-settings.webp" >}}
{{< /cards >}}

## Software Update

Tap **Software Update** to check whether a newer version of Evervideo is available on the App Store.

## What's New

This menu is available after a new version is released. It shows a summary of the changes and new features in the most recent update.

## Multimedia Player

Everything related to playback lives here — audio, video, subtitles, devices, personalization, cache, and the sleep timer.

### General

These settings cover the fundamental aspects of the player.

- **Repeat** — choose how the player behaves when a video finishes:
  - **All** — replays every video in your queue.
  - **One** — repeats only the current video.
  - **Stop** — playback stops when the queue finishes.
  - **Deactivated** — no videos in the queue repeat.
- **Shuffle** — randomize the order of videos in your queue (**Activated** or **Deactivated**).
- **Save Playback Position** — saves and restores the playback position for videos in your library.
- **Save Playback Queue** — saves the playback queue before you close the app; tap the play button to restore your last saved queue.

### Video

Configure how Evervideo decodes and renders video.

- **Video Track** — pick the video stream when a file has more than one.
- **Preferred Frames per Second** — set a target playback FPS. Useful for matching a specific monitor refresh rate.
- **Video Scaling Mode** — Fit to Screen / Fill Screen / Stretch to Fill. Determines how the picture fills the display area.
- **Video Display Mode** (iOS / iPadOS) — **Standard Mode**, **VR Mode** for 360° videos (rotating your device changes the viewing angle), or **VR Box Mode** for a VR headset (split screen).
- **Video Rotation Mode** — manually rotate the picture 0° / 90° / 180° / 270° or flip it (helpful for videos recorded with the wrong orientation).
- **Video Equalizer** — adjust brightness, contrast, saturation, and hue with a real-time preview. Custom presets can be **exported and imported**.

### Audio

Configure audio playback and output.

- **Audio Track** — pick the audio stream when a video has multiple (commentary, dub, etc.).
- **Audio Equalizer** — 10-band EQ with presets and a preamplifier. Custom presets can be exported / imported.
- **Audio Output Sample Rate** — 44.1 kHz, 48 kHz, 64 kHz, 88.2 kHz, 96 kHz. Useful with external DACs.
- **Audio Output Number of Channels** — Mono, Stereo, 5.1, ITU BS.775-1, SDDS, and more.
- **Audio Output Preferred IO Buffer Duration** — typical value for low-latency hi-res playback is around 5 ms (0.005 s). Tune for your hardware.
- **Audio Output Mode** (iOS only) — mixed mode lets Evervideo's audio blend with other apps.

### Subtitles

Evervideo includes comprehensive subtitle support.

- **Subtitle Track** — pick from embedded subtitle tracks in the file.
- **Subtitle File** — load an external `.srt`, `.vtt`, `.ass`, or `.ssa` file from your device or any connected cloud service.
- **Subtitle Font Size** — choose the font size used to display subtitles.

### Devices (iOS/iPadOS Only)

Pick an **AirPlay** or **Google Chromecast** device for video output.

### Personalization

- **Multimedia Player Screen Style** — Bottom-Aligned Style (default for Evervideo), Top-Aligned Style, Center-Aligned Style, and Minimal Style.
- **Actions on the Main Screen** — pick which buttons appear on the main player screen.
- **Playback Controls on the Lock Screen** — Skip Time Forward / Backward, Add Bookmark, Add to Favorites, and more.
- **Skip Time Forward** / **Skip Time Backward** — pick the **Time Interval** for skip buttons (5 s, 10 s, 15 s, 30 s, etc.).

### File Loading

Configure how video data streams from the network. This section is located under **General**.

- **Network Type** — Wi-Fi only, or Wi-Fi + Cellular.
- **Preloading Time** — buffer length for smoother playback on slow networks.
- **Use Direct URL** — when supported, use a direct URL for faster loading.

### Playback Cache

Videos in the player queue are automatically downloaded to ensure smooth playback. You can disable this option or configure the cache size here.

### Sleep Timer

Activate a timer to automatically stop playback after a specified period. Tap the configuration icon for **precise mode** with minute-by-minute granularity.

## Library

Manage automatic sync, metadata, album covers, playlists, recents, and favorites.

### Metadata Scan

When you add videos to the library, the metadata reader scans them in the background and organizes them by Album and Genre. You can adjust scan speed, disable the reader, or trigger a full re-scan with **Reload Metadata**. **Normalize Encoding of Metadata** automatically fixes broken character encodings (common with files from Windows PCs).

### Cloud Storage Scan

Automatically add videos from connected cloud services and media servers to your library. Pick which folders to scan, configure how often the app should sync, and start / stop synchronization manually. Online sync runs only while the app is active — for large libraries, use the desktop version and then transfer the synchronized library with **Backup & Restore**.

### Offline Synchronization

When you mark a cloud folder as available offline, it appears in **Files → Offline Folders** and is downloaded automatically. New files added online are also downloaded. Configure the time interval and trigger manual syncs from this screen.

### Personalization

- **Library Screen Style** — Plain Menu or Tabbed Menu.
- **Show Album Covers** — toggle whether to show large album covers in detail screens.

### Album Covers

- **Network Type** — Wi-Fi or Wi-Fi + Cellular.
- **Load Album Covers for Online Files** — pull embedded artwork from cloud files (uses extra data).
- **Search in the Folder** — use JPEG / PNG images in the same folder when a video has no embedded cover.
- **Quality** — adjust the resolution at which covers are cached.
- **Show in Folder** / **Delete All** — manage the artwork cache.

### Playlists

Enable adding the same video to a playlist twice (off by default).

### Recents

Manage the recently played videos list — change the size, delete, or export as M3U / CSV / TXT.

### Favorites

- **Simultaneous Editing** — mirror favorites between the library and the files section.
- **Delete List** — clear the favorites list.
- **Export List** — export favorites as M3U / CSV / TXT.

### Delete Library

Erase the library database. Your video and audio files on storage are left untouched.

## Passcode

Protect Evervideo with a **4-digit numeric passcode**. When enabled, you'll be prompted to enter the passcode every time the app launches. Combine it with iOS Face ID / Touch ID on the device for extra protection.

## File Manager

Controls how files are transferred, stored, and previewed.

- **Network Type for File Transfers** — Wi-Fi only or Wi-Fi & Cellular Data.
- **Parallel File Transfer Limit** — set the number of parallel download threads.
- **File Transfer Tasks** — see currently active uploads and downloads.
- **Background Transfers** — allow downloads while the app is in the background.
- **Save Downloaded Files To** — default downloads directory.
- **Synchronized Offline Folders** — manage offline-mode folders.
- **Offline Folders Synchronization Interval** — how often offline folders are checked for changes.
- **Show All Filename Extensions** — show extensions in the file manager.
- **Edit Online Files** — disable to switch to read-only mode for connected cloud services.
- **When You Open External Files in This App** — choose **Always Copy Files When Opening** or **Do Not Copy Files When Opening**.
- **Thumbnail Storage** — manage generated file thumbnails.
- **Temporary Files** — tap **Delete All** to clear the application's cache folder.

## Wi-Fi Drive

Activate Wi-Fi Drive to transfer files from a computer to your device using a desktop web browser, Finder, or File Explorer. Detailed instructions are available [here](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## Widgets

Enable widgets so the app updates widget data during playback. Widget updates require additional energy, so the toggle is off by default — enable it only if you actually use widgets on your Home Screen or Lock Screen.

You can add Evervideo widgets by long-pressing your Home Screen or Lock Screen, tapping **+**, searching **Evervideo**, and picking a widget size. Widgets show the now-playing video and tap through directly to the full-screen player. Widgets also work on macOS in the Notification Center.

## Personalization

Customize the user interface to suit your preferences.

- **Application Icon** — alternate Home Screen icon (Premium).
- **Color Scheme** — Dark, Light, or Default (follows your system appearance).
- **Items per Page** — turn pagination on / off.
- **Library Screen Style** — moved to **Library → Personalization** (Plain / Tabbed Menu).
- **Multimedia Player Screen Style** — moved to **Multimedia Player → Personalization** (Bottom-Aligned / Top-Aligned / Center-Aligned / Minimal Style).
- **Context Menu Style** — system menu or bottom-sheet style.

## Window

Configure window-related preferences: open a **New Window** on devices that support multiple windows, and (on iPhone and iPad) set **Auto-Lock** behavior.

## Prevent Screen Lock

In **Window → Auto-Lock** (iPhone and iPad), turn on **Prevent Screen Lock** to keep the screen active while you are using the application.

## Accessibility

Activate **Text Mode** to hide images in the user interface. Text Mode is enabled automatically when VoiceOver is active.

## Language

Change the application language and override the system default. The change applies after you fully quit and reopen Evervideo. Over 120 languages are supported.

## Backup & Restore

Back up all of your application data or migrate it to another device. Choose what to include:

- **Database** — your media library entries, playlists, ratings, favorites, watch history. Offline files are not included to keep the file size manageable.
- **Album Covers** — your cached artwork.
- **Settings** — your application settings.

Tap **Backup Application Data** to start the backup. To restore on a new device, move the backup file via iCloud Drive, AirDrop, or any connected cloud service and open it on the new device.

## Help

Access the application guide for assistance and guidance on using the app effectively.

## Frequently Asked Questions

Find answers to common questions in the FAQ section.

## Send Feedback

Send your feedback to our support team directly from the app, with diagnostic information attached automatically.

## Share This App

Share Evervideo with your friends to spread the word.

## Get More Apps

Explore other apps from Everappz.

## Terms and Conditions

Read the terms and conditions before using the application.

## Privacy Policy

Read the privacy policy to understand our data-handling practices.

## Legal Notices

Information about every library used in the application along with the app version number and build information.
