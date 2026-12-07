---
title: "Media Player"
date: 2020-02-01
lastmod: 2026-06-01
description: "Learn how to use the Evervideo media player on iPhone, iPad, and Mac. Picture-in-Picture, hardware-accelerated H.264 / HEVC decoding, audio and video equalizers, embedded and external subtitles, audio and video track selection, video scaling and rotation, playback speed, sleep timer, AirPlay 2, Google Chromecast, RTSP streams, and the compact always-on-screen player."
keywords: [
  "Evervideo player guide", "video player settings", "Evervideo equalizer",
  "Picture-in-Picture iPhone", "PiP video iPad", "PiP video Mac",
  "AirPlay 2 video", "Google Chromecast video",
  "video subtitle iPhone", "external SRT subtitles",
  "ASS SSA subtitle player", "libass iOS",
  "dual subtitles language learning",
  "video equalizer brightness contrast", "audio equalizer video player",
  "video player rotation lock", "video scaling mode iOS",
  "hardware H.264 decoder iPhone", "hardware HEVC decoder iPad",
  "playback speed video", "FFmpeg video player iOS",
  "RTSP iPhone player", "compact video player",
  "VR 360 video player iPhone"
]
tags: ["guide", "evervideo", "player", "PiP", "subtitles", "video equalizer"]
readingTime: 14
aliases:
  - /post/evervideo-guide-player/
  - /guide-evervideo-player/
---


The Media Player is the main screen of the app where you control playback and most of Evervideo's features. It plays both video and audio files and is built on a custom FFmpeg-based player with hardware-accelerated H.264 and HEVC decoding that does the heavy lifting. Let's explore how to use it.

## Accessing the Media Player

You can get to the full-screen player from the compact player bar. On iPhone, the compact player sits at the top of the main screen. On iPad and Mac, it's on the left side (or the top of the main panel). To collapse the full-screen player back into the compact view, tap the close button in the bottom-right corner or swipe down. To fully hide the compact player, tap and swipe down once more.

The compact player stays visible while you browse your library, your file manager, or your settings, so you never lose your video while looking for the next one.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Full-Screen Media Player" image="/docs/guide/evervideo/img/evervideo-media-player-fullscreen.webp" >}}
{{< /cards >}}

## Supported Video and Audio Formats

Evervideo plays virtually every modern container and codec through the bundled FFmpeg engine, with hardware-accelerated H.264 and HEVC decoding on supported devices.

- **Video containers:** MP4, M4V, MKV, MOV, AVI, FLV, WMV, ASF, WebM, TS, M2TS, MTS, MPG, MPEG, OGV, 3GP, 3G2, F4V, RM, RMVB, VOB, DAT — and many more.
- **Video codecs:** H.264 (AVC), H.265 (HEVC), VP9, VP8, AV1, MPEG-2, MPEG-4, MJPEG, ProRes, Theora, WMV — plus virtually every other codec that FFmpeg supports.
- **Audio codecs:** AAC, MP3, FLAC, ALAC, OGG / Vorbis, OPUS, AC-3, EAC-3, DTS, AMR, WMA, APE, TTA, MPC, WV — and many more.
- **Subtitle formats:** SRT, VTT (WebVTT), ASS / SSA, and embedded text or image subtitle tracks.
- **Streaming protocols:** HTTP / HTTPS, HLS (m3u8), RTSP (IP cameras and IPTV), and direct file streaming over SMB / WebDAV / FTP / SFTP / NFS / DLNA.

That covers virtually every video file you're likely to encounter — including MKV rips, security-camera RTSP streams, and AV1 webm web downloads.

## Playback Controls

At the bottom of the player screen, you'll see buttons for Play, Pause, Next, and Previous. There are also optional buttons like Skip Forward and Skip Backward (default 10 seconds) that you can enable in the app settings. Hold the Next / Previous buttons to fast-forward or rewind. Drag the playback slider to jump to any position.

## Repeat and Shuffle

Tap the repeat button to cycle through repeat modes:

- **Repeat: All** — loops every video in your queue.
- **Repeat: One** — repeats just the current video.
- **Repeat: Stop** — playback stops when the queue finishes.
- **Repeat: Deactivated** — no videos in the queue repeat.

Use the **Shuffle** button to randomize the order of videos in the queue.

## Picture-in-Picture (PiP)

On iPhone and iPad, Evervideo fully supports Picture-in-Picture (PiP). Tap the PiP icon on the player screen or simply swipe Evervideo into the background — the video continues playing in a floating window above every other app. Drag the floating window to any corner; pinch to resize; tap once to bring up basic play / pause / skip controls; tap the small expand button to return to full Evervideo.

PiP works with every video format Evervideo plays, including cloud-streamed files and RTSP streams. PiP also keeps running while your phone is locked (depending on your Auto-Lock setting).

## Compact Player

The compact player is a persistent mini-player that stays visible at the top of every screen in the app while you browse the library, the file manager, or settings. Tap it to expand into the full-screen player; swipe down to collapse it again.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Video Settings from the Compact Player on the Main Screen" image="/docs/guide/evervideo/img/evervideo-video-settings-from-compact-player-view-on-the-main-screen.webp" >}}
{{< /cards >}}

## AirPlay 2

For AirPlay, tap the AirPlay button on the player. Evervideo supports AirPlay 2, so you can stream video to Apple TV, HomePod, or any AirPlay 2-compatible speaker or smart TV. On a setup with multiple AirPlay devices, you can route audio to multiple receivers simultaneously.

## Google Chromecast

For Google Cast users, the Cast icon appears on the player. Tap it to choose a device and start casting. Make sure your phone and the Cast receiver are on the same Wi-Fi network. Not every codec is supported by Chromecast hardware — some files may need transcoding.

## RTSP Live Streams

Evervideo can play RTSP sources directly — IP cameras, doorbell cameras, IPTV streams, broadcast feeds, and any other `rtsp://` URL. Add the stream as an RTSP connection in Files → Online Links → Add link, then tap it to start watching. RTSP streams work in Picture-in-Picture, the compact player, and they cast over AirPlay 2 and Chromecast just like a regular video.

## Audio Track Selection

For videos with multiple audio tracks (commentary, alternate language dubs, director's tracks), tap the Audio and Video Settings button on the player, open the Audio tab, and choose Audio Track — then pick the track you want. This is essential for foreign-language films, BDMV / MKV files with multiple dubs, and instructional content with commentary tracks.

## Video Track Selection

Some video files include multiple video streams (multi-angle Blu-rays, alternate cuts). Choose Video Track in Audio and Video Settings → Video to switch between them mid-playback.

## Subtitles — Internal and External

Evervideo gives you fine-grained control over subtitles:

- **Subtitle track** — pick from the tracks embedded in the file.
- **Subtitle file** — load `.srt`, `.vtt`, `.ass`, or `.ssa` files from your device, iCloud Drive, or any connected cloud service.
- **Libass rendering** — advanced ASS / SSA styling (fonts, colors, positions, karaoke effects) is rendered correctly thanks to bundled libass.
- **Subtitle font size** — choose the font size used to display subtitles.

You can configure all of this in Settings → Multimedia Player → Subtitles before playback, or use Audio and Video Settings → Subtitles from the player to switch on the fly.

## Audio Equalizer

Evervideo includes a full audio equalizer to tune video soundtracks for your headphones, speakers, or hi-fi setup. Tap the equalizer icon on the volume view (or Audio and Video Settings → Audio → Audio Equalizer), turn the equalizer on with the switch in the top-right corner, and either pick a preset or drag the band sliders to build your own preset. Custom presets can be exported and imported so you can share them across devices or back them up.

## Video Equalizer

For tuning the picture, Evervideo provides a dedicated video equalizer — adjust brightness, contrast, saturation, and hue in real time during playback. Like the audio equalizer, custom video presets can be exported and imported for sharing or backup. Use it to brighten a dark scene on a sunny day, boost saturation on washed-out content, or warm up a cold color cast.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Video Equalizer" image="/docs/guide/evervideo/img/evervideo-video-equalizer.webp" >}}
{{< /cards >}}

## Video Scaling Mode

Choose how the video fills the screen:

- **Fit to Screen** — preserve the original aspect ratio; black bars where needed.
- **Fill Screen** — fill the entire screen, cropping the video if necessary.
- **Stretch to Fill** — stretch the video to fill the screen, distorting if necessary.
- **Original** — keep the native resolution at 1:1.

## Video Rotation

For videos recorded with the wrong orientation, choose **Audio and Video Settings → Video → Video Rotation Mode** and pick **0°**, **90°**, **180°**, or **270°** to rotate the picture without leaving the player.

## Hardware Decoding (H.264 and HEVC)

Evervideo decodes H.264 and HEVC in hardware on supported devices and uses FFmpeg software decoding for everything else. Hardware decoding is faster, uses less battery, and runs cooler. There is no setting to switch it — Evervideo picks the decoder automatically based on the file and the device.

## VR 360° Viewport

To watch 360° spherical videos, open **Audio and Video Settings → Video → Video Display Mode** on the player and choose **VR Mode** — rotating your device changes the viewing angle. Choose **VR Box Mode** to split the screen for a VR headset, or **Standard Mode** to return to the regular flat view. The same option is available in **Settings → Multimedia Player → Video**.

## Playback Speed

Tap the Speed control on the player toolbar to change playback speed — slow it down for analysis (0.25× or 0.5×) or speed it up for tutorials and lectures (1.25×, 1.5×, 2×, and up to 3×). Tap the configuration icon in the top-right corner of the Speed screen to switch to precise mode with finer adjustments. Per-track pitch correction is also available.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Playback Speed on the Main Toolbar" image="/docs/guide/evervideo/img/evervideo-media-player-playback-speed-on-main-toolbar.webp" >}}
{{< /cards >}}

## Player Queue

To see your player queue, tap the queue button on the player. Each video in the queue has more actions — tap the three dots to view them. To reorder a video in the queue, use the reorder indicator near the title and drag it to a new position.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Playback Queue" image="/docs/guide/evervideo/img/evervideo-playback-queue.webp" >}}
{{< /cards >}}

## Sleep Timer

Open Settings → Multimedia Player → Sleep Timer, turn it on, and choose how long you want playback to continue before automatically stopping. You can also add the Sleep Timer button directly to the main player screen via Settings → Multimedia Player → Personalization → Actions on the Main Screen.

## Player Bookmarks

Save your spot in long videos — lectures, audiobooks-on-video, tutorials, hour-long YouTube downloads — by tapping Add Bookmark from the More Actions menu. Bookmarks appear in the video's More Actions → Bookmarks list and persist between sessions.

## More Actions Menu

Tap the **More Actions "..."** button on the player to access additional functions.

- **Continue Playback** — resume the queue from the last position.
- **Search** — find a specific video in your queue.
- **Bookmarks** — view and jump to bookmarks.
- **Speed** — adjust playback speed.
- **Recents** — recently played videos.
- **Favorites** — favorited videos.
- **Audio Equalizer** — activate the audio equalizer.
- **Audio and Video Settings** — a button on the main player screen by default (it moves to More Actions if you remove it from the main screen). Its **Video**, **Audio**, **Subtitles**, **Devices**, and **General** tabs hold the video equalizer, audio / video / subtitle track selection, subtitle file and font size, video rotation mode, and video scaling mode.
- **Activate Picture-in-Picture** — enter PiP mode.
- **AirPlay** / **Chromecast** — send to a device.
- **Sleep Timer** — set a timer to stop playback.
- **Save Queue to Playlist** — save the current queue as a new playlist.
- **Delete Queue** — clear the queue and stop playback.
- **Settings** — jump straight to player settings.
- **Help** — open guidance.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Player More Actions Screen" image="/docs/guide/evervideo/img/evervideo-media-player-more-actions.webp" >}}
{{< /cards >}}

## Player Settings

The full Player settings tree is documented in the [Settings guide](/docs/guide/evervideo/evervideo-guide-settings/). The most-used sections:

- **General** — Repeat, Shuffle, File loading, Save playback position, Save playback queue.
- **Video** — Video track, video equalizer, video scaling mode, video rotation mode, video display mode, preferred frames per second.
- **Audio** — Audio equalizer, sample rate, channels, IO buffer duration, mixed mode.
- **Subtitles** — Subtitle track, subtitle file, subtitle font size.
- **Devices** (iOS) — AirPlay / Chromecast.
- **Personalization** — Multimedia player screen style (Top-aligned / Center-aligned / Bottom-aligned / Minimal), actions on the main screen, playback controls on the lock screen, skip time forward / backward.
- **Playback Cache** — disk cache for smoother streaming.
- **Sleep Timer** — automatic stop.

## Accessibility

Evervideo is fully accessible with VoiceOver. Every component has a well-designed label and description. When VoiceOver is active, the app switches to Text Mode so only meaningful elements are surfaced — improving navigation speed and clarity. You can also activate Text Mode in Settings → Accessibility → Text Mode.

### Adjusting Sliders with VoiceOver

1. **Select the slider** — swipe left or right until VoiceOver announces it.
2. **Adjust the value** — double-tap and hold the slider, then drag up or down to change the value quickly. VoiceOver announces the new value as you go.

Other components work as expected, using system-provided VoiceOver patterns.
