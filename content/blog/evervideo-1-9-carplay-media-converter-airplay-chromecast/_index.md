---
title: "Evervideo 1.9: CarPlay, Media Converter, AirPlay and Chromecast for Any Video"
date: 2026-12-05
description: "Evervideo 1.9 for iPhone, iPad, and Mac adds CarPlay, a built-in Media Converter (MP4, MOV, MKV, WebM, AVI, GIF, MP3, AAC, FLAC and more), on-the-fly transcoding so AirPlay and Chromecast play MKV, HEVC, AV1, DTS and other formats, track selection and the equalizer while casting, a new Wi-Fi Drive with browser video and music players and a photo gallery, scrubbing thumbnail previews, resume when a device connects, a customizable tab bar and sidebar, no ads, no analytics trackers, and higher free limits."
keywords: ["Evervideo 1.9", "Evervideo update", "CarPlay video player", "CarPlay video app iPhone", "watch videos on CarPlay", "AirPlay video in car", "video converter iPhone", "convert MKV to MP4 iPhone", "extract audio from video iPhone", "video to MP3 iOS", "convert video to GIF iPhone", "compress video iPhone", "export videos from Photos", "AirPlay MKV Apple TV", "play MKV on Apple TV from iPhone", "Chromecast MKV iPhone", "Chromecast HEVC transcoding", "cast any video to Chromecast", "Chromecast from Mac app", "DTS audio AirPlay", "HDR to SDR transcoding", "Wi-Fi Drive video streaming browser", "watch iPhone videos in browser", "video scrubbing thumbnails iOS", "resume playback headphones reconnect", "customize tab bar iPhone app", "video player no ads iOS", "MKV player iPhone 2026"]
tags: ["Evervideo", "Evervideo 1.9", "CarPlay", "Media Converter", "Video Converter", "AirPlay", "Chromecast", "Transcoding", "Wi-Fi Drive", "Picture-in-Picture", "MKV", "HEVC", "No Ads", "Privacy", "What's New"]
aliases:
  - /post/evervideo-1-9-carplay-media-converter-airplay-chromecast/
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

**TL;DR:** [Evervideo 1.9](/products/evervideo) is one of the biggest updates we have ever shipped for the iPhone, iPad, and Mac video player.

- **Apple CarPlay** - browse your library, files, and cloud storage on the car screen.
- **CarPlay video** - in cars that support AirPlay video, watch videos on the car screen while parked. MKV, WebM, AVI, and other formats are converted on the fly, so every video on your iPhone can play there.
- **AirPlay and Chromecast for almost any video** - MKV, AVI, WebM, HEVC, AV1, Dolby Vision, DTS, and other formats are converted on the fly while you watch.
- **Track selection and equalizer while casting** - pick the audio and video track and use the equalizer on AirPlay and Chromecast.
- **Media Converter** - convert videos, extract audio, make GIFs, and export videos from Photos and iTunes.
- **Wi-Fi Drive** - video and music players right in your computer's browser, plus a photo gallery, grid view, and sorting.
- **Thumbnail previews** - see the frame while you scrub through a video.
- **Resume when a device connects** - playback continues when CarPlay or headphones reconnect.
- **Customizable tab bar and sidebar** - choose the items and their order on iPhone, iPad, and Mac.
- **New settings design** - clearer sections and a new intro.
- **No ads, no trackers** - no more ads and no analytics trackers.
- **Higher free limits** - more playlists, cloud accounts, favorites, and queue items in the free version.

---

## Hello everyone!

This is one of our biggest updates. Evervideo now works with **CarPlay**, can **convert videos**, and **streams almost any video to your TV**. On top of that, we removed every ad and every analytics tracker from the app, and the free version is now much more generous.

{{< ls-app-store-badges products="evervideo:ios, evervideo:macos" >}}

## Apple CarPlay

Evervideo 1.9 brings your video and audio collection to the car. Connect your iPhone to CarPlay and Evervideo appears on the car screen with a layout made for driving:

- **Media library** with your videos, albums, playlists, recently played, and favorites.
- **Files** on your iPhone, with thumbnails that appear as soon as they are generated, and the same tinted file icons you know from the app.
- **Connections**: browse your cloud storage, NAS, and media servers (Dropbox, Google Drive, OneDrive, iCloud Drive, Plex, Jellyfin, SMB, WebDAV, and more) right from the car.
- **Photos and iTunes library**: play videos and music from your Photos library and your Apple Music/iTunes library.
- **Settings** in a clear two-column tile layout, so you can change playback options safely from the car display.

Audio from any video plays through your car speakers, which is perfect for concert recordings, lectures, podcasts in video form, and long audiobook-style videos.

### Watch Videos on the Car Screen

**In cars that support AirPlay video, you can also watch videos on the car screen** while parked, and Evervideo converts videos on the fly so they can play there.

Here is how it works. Video in CarPlay is delivered to the car's display through AirPlay, so when your iPhone connects to CarPlay, Evervideo switches playback to its AirPlay engine. Videos the car can show directly (MP4, MOV, and M4V with H.264 or HEVC) open in video mode right away. Other videos stored on your iPhone, such as MKV, WebM, or AVI files, are converted on the fly by the same engine that powers AirPlay transcoding (see [how it works inside](#how-it-works-inside) below). Videos that can't be shown on the car screen keep playing as audio. When CarPlay disconnects, Evervideo returns to the playback engine you chose in the settings.

Video on the car screen needs a car that supports AirPlay video in CarPlay, and iOS 26.4 or later.

### CarPlay Video Transcoding Settings

CarPlay video uses the **AirPlay transcoding settings**, so one place controls both your Apple TV and your car:

- **Transcoding**: turn it on to convert videos the car can't play. With it off, only MP4, MOV, and M4V files open as video, and other videos play as audio.
- **Video resolution**: car displays are small, so 720p or 480p is often plenty and makes conversion faster and lighter on the battery.
- **Limit to 30 fps** and **Hardware acceleration**: leave both on for the smoothest playback.
- **Convert HDR to SDR**: turn it on if HDR videos look too dark or washed out on the car display.
- **Audio quality**: the AAC bitrate for converted sound, from 96 to 320 kbps.
- **Transcode all files**: convert every video, even supported ones, if a file stops or fails to play.

### Resume When a Device Connects

Ever got into the car, connected CarPlay, and heard nothing until you pressed Play? The new **Resume when a device connects** option fixes that. When it is on, playback continues automatically when **CarPlay, headphones, or another audio device reconnects** after a disconnect. Turn it on in the player settings.

## AirPlay and Chromecast Now Play Almost Any Video

Apple TV and Chromecast are great, but they only understand a short list of formats. Send them an MKV file, an HEVC video, or a movie with DTS audio, and you often get an error, a black screen, or only the sound. **Evervideo 1.9 fixes this with on-the-fly transcoding.** When a video uses a format the TV can't play, Evervideo converts it on your iPhone, iPad, or Mac while you watch, and streams the result over your local network. Files the device already supports are sent as they are, with no quality loss.

### <a id="how-it-works-inside"></a>How It Works Inside

Evervideo has a built-in transcoding engine based on **FFmpeg**, the open-source media toolkit used by most video software. It works in five steps:

1. **Probe.** When you start casting, Evervideo reads the file's streams (container, video codec, audio codec, resolution, HDR, and duration) and checks them against what the receiver can decode. If the AirPlay device or Chromecast can play the file as it is, the original file is streamed directly and nothing is converted.
2. **Convert only what is needed.** If only part of the file is a problem, only that part is converted. An MKV with H.264 video and DTS audio keeps its video stream untouched (just repackaged), and only the audio is converted to AAC. Video that needs work, such as HEVC, VP9, AV1, or Dolby Vision, is encoded to **H.264 using the Apple video encoder in your device's chip (VideoToolbox)**, which is fast and power-efficient. Heavy sources like 10-bit HEVC are also **decoded in hardware**.
3. **Stream as HLS.** The result is written as an **HLS stream** (HTTP Live Streaming, the same format Apple TV and streaming services use): a playlist plus short 6-second segments. Playback starts as soon as the first couple of segments are ready, usually within a few seconds, while conversion keeps running ahead of you in the background.
4. **Serve it on your network.** Evervideo runs a small media server inside the app. The Apple TV, Chromecast, or car loads the stream directly from your iPhone, iPad, or Mac over your local network, so nothing is uploaded to the internet and no cloud service is involved. This is also why both devices must be able to reach each other: if the AirPlay device never connects to the stream, Evervideo warns you and explains how to fix the network.
5. **Seek anywhere.** If you jump ahead past the part converted so far, Evervideo starts a new pass from that point instead of making you wait, and keeps the scrubber showing the full length of the movie. Parts already converted are kept in the **transcoding cache**, so replays and repeats start instantly.

A few more details:

- **HDR to SDR.** With *Convert HDR to SDR* on, HDR10 and HLG colors are tone-mapped to standard BT.709 colors, so HDR videos look right on TVs without HDR.
- **Equalizer baked in.** An Apple TV or Chromecast decodes the stream itself, so effects running on your phone would never reach it. While the audio or video equalizer is on, Evervideo adds your equalizer settings into the converted stream. When you move a slider, the stream restarts from the current position with the new settings.
- **Track choice baked in.** The converted stream carries the one audio track and one video track you picked. Choosing another track restarts the conversion from the current position.
- **AirPlay uses the system player.** While AirPlay is active, Evervideo plays through Apple's AVPlayer, which buffers ahead and keeps AirPlay 2 speakers in sync, and keeps one player for the whole session so the AirPlay connection stays up when the next file starts.
- **Chromecast on Mac** uses our own Google Cast implementation, since Google's SDK isn't available for Mac apps.

### AirPlay (Apple TV and AirPlay 2 TVs)

- **MP4, MOV, and M4V** files with **H.264 or HEVC** video play directly, without transcoding.
- **MKV, WebM, AVI** and other containers AirPlay can't stream are converted on the fly. H.264 video is kept as it is; other video such as **HEVC, VP9, or AV1** is converted to H.264.
- Audio AirPlay supports (**AAC, MP3, ALAC, FLAC, WAV**) plays directly. Other audio such as **DTS, Opus, Vorbis, APE, or DSD** is converted to AAC.

### Google Chromecast, Google TV, and Android TV

- Video in **H.264 or VP8** plays directly. **HEVC (H.265), Dolby Vision, VP9, and AV1** are converted to H.264, so you get picture and sound instead of sound only.
- Audio in **AAC, MP3, FLAC, Opus, Vorbis, and WAV** plays directly. **AC-3, E-AC-3, DTS, and ALAC** are converted to AAC.
- **Chromecast now works in the Mac app too**, so you can cast from your Mac to any Chromecast or TV with Chromecast built-in.

### Transcoding Settings

Each casting type has its own transcoding settings, so you can tune them to your TV and your Wi-Fi:

- **Video resolution**: *Original*, 1080p, 720p, 480p, 360p, 240p, or 160p. Choose a lower resolution if video stutters on a slow network. A lower setting also converts faster. *Original* keeps the source resolution and never upscales.
- **Audio quality**: the AAC bitrate for converted audio, from 96 to 320 kbps (192 kbps by default). Higher sounds closer to the original but needs a stronger connection.
- **Limit to 30 fps**: 60 fps video is the hardest to convert in real time. Limiting it to 30 fps roughly halves the work and the bandwidth.
- **Hardware acceleration**: uses your device's video hardware to convert much faster. Turn it off only if a video fails to play.
- **Convert HDR to SDR**: HDR videos can look washed out or too dark on some TVs. Turn this on to map HDR colors to a standard range.
- **Transcode all files**: converts every file, even supported ones. Useful when a video stops or fails to play, for example a 4K video on a Chromecast that only supports HD.
- **Transcoding cache**: converted parts are saved while casting, so replays and repeats reuse them. You can clear the cache any time to free up space.

> **Tip:** Transcoding runs on your device while you watch, so it uses more battery and works best over a strong Wi-Fi connection. Transcoding applies to files stored on your device and in your Photos library; videos streamed from cloud and online sources are sent to the TV as they are.

### Track Selection and Equalizer While Casting

Movies with several audio tracks (for example, original language plus a dub, or a director's commentary) are common in MKV files. In Evervideo 1.9 you can **choose the audio track and the video track while streaming to AirPlay or Chromecast**, and the **audio and video equalizer keep working** too. Boost dialogue, adjust brightness and contrast for a dark room, or pick your language, all while the video plays on the big screen.

We also redesigned the **AirPlay and Chromecast device screens**, and added clearer messages: the player now shows which device a video is playing on, and if an AirPlay device can't reach the stream (for example, when the Apple TV is on a cable and the iPhone is on a guest Wi-Fi network), Evervideo tells you what went wrong and how to fix it.

## New Media Converter

Evervideo 1.9 adds a full **Media Converter** built right into the app. Until now, changing a video's format, shrinking it for a messenger, or saving its soundtrack meant installing a separate converter app or uploading your files to a website. Now it all happens on your iPhone, iPad, or Mac, with no uploads, no watermarks, and no waiting in an online queue.

Open the context menu of any video or audio file and choose **Convert video**, **Convert audio**, or **Extract audio**. Pick a ready-made configuration or set every option yourself, choose the audio track when a file has more than one, and tap **Convert**. Conversions run in the background as tasks: you can keep watching, browsing, or using other apps while they work, follow the progress in the conversion task list, and find the results in the new **Converted files** folder. From there you can play them, move them to a folder, upload them to a cloud, or share them with any app.

The converter is built on **FFmpeg**, so it reads practically every format Evervideo can play: MKV, AVI, WMV, FLV, WebM, MOV, MP4, TS, and many more. For MP4 and MOV output it uses the **Apple video encoder in your device's chip**, which makes conversion many times faster than software encoding and easier on the battery.

### Video Conversion Presets

You don't need to know what a codec or a bitrate is. The presets are grouped by what you want to do with the video:

**Change file format.** *Convert to MP4*, *Convert to MOV*, *Convert to MKV*, or *Convert to WebM*. The video keeps its original size, shape, and frame rate, and the audio is copied as it is when the new format supports it. Use this when a TV, a car, an editing app, or an old player refuses a file only because of its format, for example to turn an MKV into an MP4 that plays in the Photos app.

**Universal playback.** A standard H.264 MP4 with AAC audio, the most compatible video format there is. It plays on any phone, computer, TV, browser, and messenger. Choose *Original resolution*, *1080p*, *720p*, or *480p*. The original aspect ratio is always kept, and a smaller video is never upscaled. This is the best choice for everyday playback and sharing.

**Social media sharing.** Ready-made shapes for social apps, all at 1080p and 30 fps:

- *Vertical video* (9:16) for Reels, TikTok, Shorts, and Stories.
- *Portrait video* (4:5) for Instagram posts.
- *Square video* (1:1) for the Instagram feed.
- *Landscape video* (16:9) for YouTube.

Vertical, portrait, and square crop the video to fill the frame, so there are no black bars. Landscape keeps the whole picture and adds bars only when needed, so nothing is cut off.

**Reduce file size.** For videos that are too big to send or store:

- *Compressed*: same resolution, lower bitrate. The easiest way to save space with almost the same look.
- *Email*: 480p at 30 fps with a low bitrate, small enough for email and messengers.
- *Tiny file*: 360p at 30 fps, the smallest file, for when size matters more than detail.
- *HEVC*: keeps the resolution and uses the modern HEVC (H.265) codec, which gives roughly the same quality at a much smaller size. It plays on recent Apple devices, but may not play on older devices.

**Animated GIFs.** Turn a funny moment or a short clip into a looping GIF with no sound, ready for chats and websites. Choose *high quality* (480p, 24 fps, the smoothest), *balanced* (360p, 15 fps), or *small* (240p, 15 fps, the smallest file).

### Custom Configuration

Prefer to set everything yourself? The custom configuration gives you full control:

- **Format**: MP4, MOV, MKV, WebM, AVI, MPG, or GIF. The format decides which codecs are available.
- **Video codec**: H.264, HEVC (H.265), VP9, VP8, MPEG, or Motion JPEG. H.264 plays everywhere and encodes in hardware; HEVC is smaller but less universal; VP9 and VP8 are for the web; MPEG and Motion JPEG are for older devices and software.
- **Resolution**: from the original size down through 4K, 1440p, 1080p, 720p, 480p, 360p, 240p, and 160p.
- **Aspect ratio**: original, vertical 9:16, portrait 4:5, square 1:1, classic 4:3, landscape 16:9, or cinematic 21:9, with **Fit (letterbox)** to keep the whole picture or **Fill (crop)** to fill the frame.
- **Frame rate**: original, 24, 30, or 60 fps.
- **Quality**: Automatic, High, Medium, or Low. *Automatic* picks a sensible bitrate for the resolution.
- **Audio**: keep the original audio track with no quality loss, re-encode it, or remove it completely.
- **Convert HDR to SDR**: maps HDR colors to standard colors, so HDR videos from a recent iPhone don't look washed out or too dark on regular screens.
- **Hardware acceleration**: on by default; turn it off only if a video fails to convert.
- **Album artwork**: take a square cover from the middle frame of the video.

### Extract Audio from Video

**Extract audio** saves the soundtrack of any video as a separate audio file. It's perfect for:

- Concert recordings and live performances you want to listen to in the car or on a walk.
- Lectures, talks, interviews, and courses you'd rather listen to like a podcast.
- Music videos, film soundtracks, and recordings of your own band or choir.
- Voice memos recorded as video.

If the video has more than one audio track, for example several languages or a commentary track, you choose which one to save. Then choose the audio format, using a preset or your own settings:

- **Lossless**: FLAC, Apple Lossless (ALAC), or WAV. Keeps the full audio quality, the source channels, and the sample rate. These files are larger.
- **High quality**: MP3 320 or 192 kbps, AAC 256 kbps, Opus 160 kbps, or Ogg Vorbis 192 kbps. Great sound at a much smaller size than lossless.
- **Smaller files**: MP3 128 kbps, AAC 128 kbps, or Opus 96 kbps, to save storage space.

In the custom audio settings you can also pick MP2, choose **constant or variable bitrate**, convert to **mono or stereo**, change the **sample rate**, adjust the **volume** (above 100 percent to make a quiet recording louder), and embed a **cover image taken from the middle frame of the video**, so the extracted song shows a picture in any music player.

### Convert Audio

The same audio presets work for your music and audio files. Convert FLAC to MP3 for an old car stereo, WAV to AAC to save space, or any format to Apple Lossless for the Music app. The album artwork already in your files is kept in the converted copies.

### Export from Photos and iTunes

Videos in your **Photos library** and your **iTunes / Apple Music library** can now be converted and exported into your Evervideo files. Save a video from Photos as a smaller MP4 to send it, turn a slow-motion or HDR clip into a version that plays everywhere, or keep a copy of a music video as a regular file that you can upload to a cloud or move to your computer.

### Free and Premium

The free version can convert up to 50 files per day. Premium removes the limit and gives you unlimited media conversion.

## Wi-Fi Drive: Watch and Listen in Your Computer's Browser

[**Wi-Fi Drive**](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive/) turns your iPhone or iPad into a wireless drive for any computer on the same network. In 1.9 it becomes a full media center in the browser:

- **Video player in the browser**: watch videos stored on your iPhone or iPad in Safari, Chrome, Firefox, or Edge on your computer. Videos in formats the browser doesn't support are **converted on the fly**, so they play in any browser.
- **Music player in the browser** with song info and artwork. Audio the browser can't play is converted too.
- **Audio and video track selection** and the **equalizer** in the browser players.
- **Photo gallery** to view the pictures on your device.
- **Grid view, sorting, and file thumbnails** to find files faster.
- **Choose what to share**: the app documents folder is always shared, and you can turn on your media libraries too.
- **Login and password protection** for the shared content, if you want it.
- **Drag and drop** several batches of files, with a clear warning when an upload is already in progress.

## Thumbnail Previews While Scrubbing

When you drag the progress bar, Evervideo now shows a **thumbnail preview** of the frame at that position. Finding a scene in a long movie, a moment in a lecture, or the start of a song in a concert video now takes seconds instead of guesswork.

## Customize the Tab Bar and the Sidebar

Make Evervideo yours:

- **iPhone tab bar**: choose which items appear and their order. You can also turn on **Minimize tab bar on scroll**, so the tab bar and the mini player collapse while you scroll down and come back when you scroll up.
- **iPad and Mac sidebar**: choose which sections appear and their order, and pick exactly which connections, folders, external folders, and playlists show in the sidebar.

## No Ads, No Analytics Trackers

Evervideo 1.9 has **no ads** and **no analytics trackers**. We removed the advertising and analytics SDKs from the app completely. Your viewing habits stay on your device, and nothing interrupts your movie.

## Higher Limits in the Free Version

The free version is now much more generous:

| Feature | Before | Now |
| --- | --- | --- |
| Playlists | 10 | **50** |
| Cloud storage accounts | 3 | **5** |
| Favorites | 100 | **1,000** |
| Files in the playback queue | 750 | **2,000** |
| Archived collections per day | 3 | **5** |
| Media conversions per day | n/a | **50** |

The upgrade screen now shows the free limits clearly, so you always know what you get before you decide to upgrade.

## Other Improvements

### Fixed Rotation of iPhone Videos

Videos recorded on iPhone in portrait or upside down now play in the correct orientation.

### Picture in Picture and Video View Fixes

We fixed cases where **Picture in Picture** didn't return to the player correctly and where the **video view sometimes disappeared**. Playback is steadier when the app window loses focus, too.

### New Settings Design and a New Intro

Settings are reorganized into clear sections that you can **collapse and expand**, with simpler screens for playback, media library, file manager, user interface, and CarPlay. New users get a **new intro** that shows the main features in a few steps.

### Choose Whether Your Files Are in iPhone Backups

Large video files can fill your iCloud backup fast. In the backup settings you can now **exclude local files and album covers from iTunes and iCloud device backups**. The files stay on your device, they are just not copied into the backup.

### Mac Improvements

- **Chromecast** casting is now available in the Mac app.
- The **window resizes to fit the video** when you open it.
- Closing the player window now behaves like a Mac app should.

### Stability and Translations

Many stability fixes and translation updates, based on your emails and App Store reviews.

## Why This Update Matters

Evervideo 1.9 is built around three ideas:

1. **Your videos, on every screen.** On your phone, on your TV through AirPlay or Chromecast, in your car with CarPlay, and in any browser with Wi-Fi Drive. Formats no longer decide where you can watch.
2. **One app instead of three.** A player, a converter, and a wireless media server in one place, so you don't need extra apps to change a format, compress a video for messaging, or pull the soundtrack out of a clip.
3. **Respect for the viewer.** No ads, no analytics trackers, and a free version with limits high enough for everyday use.

## Get Evervideo 1.9

{{< ls-app-details product="evervideo" notes="false" >}}

Evervideo is a free download with optional in-app upgrades for advanced features.

Thank you for using the app! Your feedback helps us make it better with every update. If you enjoy Evervideo, please leave a rating on the App Store. Have feedback or need help? Email us at **support@everappz.com**. We read every message.

## Frequently Asked Questions

{{% ls-details title="What's new in Evervideo 1.9?" closed="true" %}}
Evervideo 1.9 adds Apple CarPlay support, on-the-fly transcoding so AirPlay and Chromecast play videos they don't normally support, audio and video track selection and the equalizer while casting, a built-in Media Converter (convert videos, extract audio, make GIFs, export from Photos and iTunes), Wi-Fi Drive video and music players in the browser with a photo gallery, grid view and sorting, thumbnail previews while scrubbing, resume when a device connects, a customizable tab bar and sidebar, a new settings design and intro, backup exclusion, no ads, no analytics trackers, and higher free limits.
{{% /ls-details %}}

{{% ls-details title="Does Evervideo work with CarPlay?" closed="true" %}}
Yes. Starting with Evervideo 1.9 you can browse your media library, files, cloud storage, NAS, media servers, Photos, and iTunes library on the CarPlay screen and play them through your car speakers. In cars that support AirPlay video, you can also watch videos on the car screen.
{{% /ls-details %}}

{{% ls-details title="Can I watch videos on the CarPlay screen?" closed="true" %}}
Only in cars that support AirPlay video on their display, with iOS 26.4 or later. In those cars Evervideo shows MP4, MOV, and M4V videos directly and converts MKV, WebM, AVI, and other videos stored on your iPhone on the fly, using the AirPlay transcoding settings (resolution, 30 fps limit, HDR to SDR, audio quality). For safety, use video only while parked. In other cars, Evervideo plays the audio of your videos through the car speakers.
{{% /ls-details %}}

{{% ls-details title="How do I play MKV files on Apple TV from my iPhone?" closed="true" %}}
Open the MKV file in Evervideo 1.9 and choose your Apple TV in the AirPlay menu. AirPlay can't stream MKV directly, so Evervideo converts it on the fly while you watch. H.264 video is kept as it is, other video such as HEVC, VP9, or AV1 is converted to H.264, and audio such as DTS is converted to AAC. Make sure transcoding is on in the AirPlay settings.
{{% /ls-details %}}

{{% ls-details title="Why does my Chromecast play only sound, and how does 1.9 fix it?" closed="true" %}}
Many Chromecast devices can't decode HEVC (H.265), Dolby Vision, VP9, or AV1 video, so they play the sound without a picture. With transcoding on, Evervideo 1.9 converts these videos to H.264 while casting, so you get picture and sound. If a 4K video still stutters on an HD Chromecast, turn on **Transcode all files** and choose a lower video quality.
{{% /ls-details %}}

{{% ls-details title="Does transcoding work for videos from the cloud?" closed="true" %}}
Transcoding applies to files stored on your device and in your Photos library. Videos streamed from cloud and online sources are sent to the TV as they are. To transcode a cloud video, download it for offline playback first, then cast it.
{{% /ls-details %}}

{{% ls-details title="Can I choose the audio track or use the equalizer while casting?" closed="true" %}}
Yes. In Evervideo 1.9 you can pick the audio and video track and use the audio and video equalizer while streaming to AirPlay or Chromecast. The same works in the Wi-Fi Drive browser players.
{{% /ls-details %}}

{{% ls-details title="Which formats can the Evervideo Media Converter create?" closed="true" %}}
Video: MP4, MOV, MKV, WebM, AVI, MPG, and animated GIF, with H.264, HEVC, VP9, VP8, MPEG, and Motion JPEG codecs. Audio: MP3, MP2, AAC, Opus, Ogg Vorbis, FLAC, Apple Lossless, and WAV. You can choose resolution, aspect ratio, frame rate, quality, bitrate, sample rate, channels, and the audio track, or use a ready-made configuration.
{{% /ls-details %}}

{{% ls-details title="How do I extract audio from a video on iPhone?" closed="true" %}}
Open the context menu of the video in Evervideo and choose **Extract audio**. Pick the audio format and quality (for example MP3, AAC, or lossless FLAC), and the soundtrack is saved as an audio file in the Converted files folder.
{{% /ls-details %}}

{{% ls-details title="Is the Media Converter free?" closed="true" %}}
The free version can convert up to 50 files per day. Upgrading removes the limit and gives you unlimited media conversion.
{{% /ls-details %}}

{{% ls-details title="Can I watch my iPhone videos in a computer browser?" closed="true" %}}
Yes. Start Wi-Fi Drive in Evervideo and open the shown address in Safari, Chrome, Firefox, or Edge on a computer on the same Wi-Fi network. You can watch videos, listen to music, and view photos right in the browser. Formats the browser doesn't support are converted on the fly. See the [Wi-Fi Drive guide](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive/).
{{% /ls-details %}}

{{% ls-details title="Does Evervideo have ads or trackers?" closed="true" %}}
No. Evervideo 1.9 has no ads and no analytics trackers. The advertising and analytics SDKs were removed from the app.
{{% /ls-details %}}

{{% ls-details title="What are the free version limits in Evervideo 1.9?" closed="true" %}}
The free version now allows 50 playlists, 5 cloud storage accounts, 1,000 favorites, 2,000 files in the playback queue, 5 archived collections per day, and 50 media conversions per day.
{{% /ls-details %}}

{{% ls-details title="Can I keep my videos out of iCloud backups?" closed="true" %}}
Yes. Open the backup settings and turn on the option to exclude local files (and album covers, if you like) from iTunes and iCloud device backups. The files stay on your device but aren't copied into the backup, so they won't be restored from a device backup.
{{% /ls-details %}}

{{% ls-details title="Is Evervideo 1.9 a free update?" closed="true" %}}
Yes. Evervideo is a free download from the App Store, and 1.9 is a free update for all existing users, with optional in-app upgrades for advanced features. It runs on iPhone, iPad, and Mac. CarPlay requires a CarPlay-compatible car or head unit.
{{% /ls-details %}}
