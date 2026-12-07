---
date: 2020-01-01
title: 'Flacbox'
description: 'Erfahre, wie du Flacbox verwendest — den hochauflösenden FLAC-, DSD-, ALAC- und FFmpeg-betriebenen Cloud-Musikplayer für iPhone, iPad und Mac. Verbinde iCloud Drive, Google Drive, Dropbox, OneDrive, MEGA, Box, pCloud, Synology, QNAP, NAS, WebDAV, SMB und DLNA. Streame und lade hochauflösendes Audio herunter, bearbeite Metadaten, höre Hörbücher, scrobble zu Last.fm, nutze Apple CarPlay und Home-Screen-Widgets und passe den 10-Band-Equalizer an.'
keywords: [
  "Flacbox Benutzerhandbuch", "Flacbox Anleitung", "Hi-Res Musikplayer iPhone", "FLAC-Player iPhone",
  "DSD-Player iOS", "ALAC-Player Mac", "verlustfreie Musik-App", "Cloud-Musikplayer iPhone",
  "Offline-FLAC-Player Mac", "Musikbibliotheksmanager", "Audio-Tag-Editor",
  "CarPlay FLAC-Player", "Chromecast Audio-App", "AirPlay 2 Musik",
  "Flacbox Widgets", "Flacbox CarPlay", "FFmpeg Musikplayer iOS",
  "Hörbuch-Player iPhone", "Audio-Lesezeichen iOS", "Tonhöhenkorrektur Musik-App",
  "Audio-Ausgabe Abtastrate", "externer DAC iPhone", "USB DAC Mac",
  "Synology Musik-App", "QNAP Musik-App", "NAS Musikplayer iPhone",
  "WebDAV Musikplayer", "SMB Musik-Streaming", "DLNA Musikplayer",
  "iCloud Drive Musik", "Google Drive FLAC", "Dropbox FLAC-Player",
  "Wi-Fi Drive Musikübertragung", "M3U Playlist importieren", "Last.fm Scrobbling"
]
tags: ["flacbox", "anleitung", "hi-res", "FLAC", "FFmpeg", "cloud", "CarPlay", "widgets"]
---


### Willkommen beim Flacbox-Handbuch

Flacbox ist ein hochauflösender Musikplayer für iPhone, iPad und Mac, mit dem du deinen bevorzugten Cloud-Speicher, NAS und Medienserver in deinen eigenen persönlichen Streaming-Dienst verwandeln kannst.

Flacbox verbindet sich mit einer bemerkenswert breiten Liste von Quellen — alles in einer App:

- **Persönlicher Cloud-Speicher:** iCloud Drive · Google Drive · Dropbox · OneDrive · Box · MEGA · pCloud · Yandex Disk · MediaFire · WD My Cloud Home · TeraCLOUD (InfiniCLOUD) · HiDrive · IceDrive · Koofr · OpenDrive · MyDrive · Put.io · Cloud Mail.ru · Internxt · Proton Drive · AliDrive (阿里云盘) · Baidu Pan (百度网盘).
- **Selbst gehostete Server:** Plex · Jellyfin · Emby · Subsonic (und jeder Subsonic-kompatible Server — Airsonic, Funkwhale, Gonic, Logitech Media Server, Ampache) · Navidrome · Nextcloud (und ownCloud über die gemeinsame API) · Synology Drive · QNAP.
- **NAS- und Dateifreigabe-Protokolle:** SMB (SMB1, SMB2, Auto) · WebDAV (HTTP / HTTPS) · FTP / FTPS · SFTP (Passwort- oder Public-Key-Auth) · NFS · DLNA / UPnP (Wiedergabe und Download). Funktioniert mit Apple Time Capsule, Synology, QNAP, WD My Cloud, jedem Linux Samba / NFS / SSH-Host oder einem freigegebenen Ordner auf deinem Mac oder Windows-PC.
- **S3-kompatible Objektspeicherung:** AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces und jeder andere S3-API-Endpunkt.
- **Lokale Netzwerkerkennung:** Der Bereich „Verfügbare Geräte" listet automatisch jeden Bonjour / mDNS-Dienst in deinem Wi-Fi auf — Plex, Jellyfin, Emby-Server, Synology, QNAP, AirPort-Router mit angeschlossenen Laufwerken, Time Capsule — sodass du tippen kannst, um eine Verbindung herzustellen, ohne eine IP-Adresse einzugeben.

Während die meisten Musik-Apps auf Apples eingebaute Audio-Engine beschränkt sind, bündelt Flacbox **FFmpeg** neben den System-Codecs, sodass du Formate abspielen kannst, die iOS nicht von Haus aus unterstützt — WMA, OGG, OPUS, APE, DSD, DSF, DFF, TTA, MPC, WV sowie die reguläre MP3 / AAC / M4A / WAV / AIFF / ALAC / FLAC-Familie. Kombiniert mit einer konfigurierbaren Audio-Ausgabe-Abtastrate (44,1 / 48 / 64 / 88,2 / 96 kHz), Mehrkanal-Ausgabe (Mono → 5.1 → SDDS → ITU BS.775-1), IO-Puffer-Abstimmung und Tonhöhenkorrektur bietet Flacbox Audiophilen eine Kontrolle, die die meisten Consumer-Musik-Apps schlicht nicht bieten.

### Genieße reibungsloses Streaming und Offline-Wiedergabe

Flacbox verfügt über intelligentes Buffering für reibungsloses Streaming und einen integrierten Download-Manager, mit dem du ganze Playlists, Künstler, Alben, Ordner oder einzelne Titel auf dein Gerät herunterladen kannst. Wenn der Speicher knapp wird, löschst du gecachte Dateien mit einem Tipp und streamst weiter aus der Cloud. Der Offline-Modus für Ordner, Playlists, Alben und Künstler synchronisiert auch automatisch neue Titel, sobald sie in der Cloud erscheinen, damit deine Offline-Sammlung immer aktuell bleibt.

### Automatisch organisierte Musikbibliothek

Wenn du Audiotitel importierst, scannt Flacbox deren Metadaten und organisiert sie in einer übersichtlichen Musikbibliothek — gruppiert nach Songs, Nicht gespielte Songs, Alben, Albumkünstler, Künstler, Genres und Komponisten. Nutze die integrierte Suche, um in Sekunden etwas zu finden, filtere nach Quelle (Online-Cloud / offline / Gerät) und wähle zwischen den Bibliotheks-Layouts „Einfaches Menü" und „Tab-Menü".

### Metadaten reparieren und Musik taggen

Wenn du auf beschädigte Tags oder unordentliche Kodierungen stößt, kann der integrierte ID3-Tag-Editor diese bereinigen — manuell oder mit automatischen MusicBrainz-Lookups. Du kannst auch fehlerhafte Zeichenkodierungen normalisieren, nach fehlenden Album-Covern suchen und Änderungen automatisch in die Originaldatei in der Cloud zurückschreiben.

### Einfache Übertragungen von Mac, PC oder NAS

Übertrage Musik zwischen deinem Computer und deinem iPhone oder iPad mit einem dieser Tools: SMB, WebDAV, DLNA, Wi-Fi Drive (Drag-and-Drop in jedem Desktop-Browser), iTunes / Finder-Dateifreigabe über ein Lightning- oder USB-C-Kabel, USB-Flash-Laufwerke oder iXpand Flash Drives.

### Passe deinen Klang mit dem Equalizer an

Flacbox enthält einen 10-Band-Equalizer mit iPod-artigen Presets (Acoustic, Bass Booster, Classical, Dance, Rock, Pop, Jazz und viele mehr), einen Vorverstärker und die Möglichkeit, eigene Presets zu speichern.

### Hörbuch-freundlich

Flacbox ist ein großartiger Hörbuch-Player — mehrere Lesezeichen pro Titel, fein abgestufte Wiedergabegeschwindigkeit (0,02× bis 3,00×), Wiedergabe fortsetzen, um genau dort weiterzumachen, wo du aufgehört hast, anpassbare Sprung-Zeit-Tasten und ein Einschlaf-Timer. M4B-Kapitelmarkierungen und lange Dateien werden vollständig unterstützt.

### Überall streamen — auch im Auto und auf dem Home-Screen

Streame Musik über AirPlay 2 zu Apple TV / HomePod, sende sie an Google Chromecast-Lautsprecher und Cast-fähige TVs und nimm alles mit Apple CarPlay mit. Nutze Home-Screen-Widgets auf iPhone und iPad, um den aktuell abgespielten Titel auf einen Blick zu sehen, und Last.fm-Scrobbling, um deinen Hörverlauf über Apps hinweg zu behalten.

### Datenschutz und Sicherheit

Flacbox verwendet nur offizielle SDKs und OAuth-basierte Logins von jedem Cloud-Anbieter — dein Passwort gelangt nie in die App. Zugriffstoken werden verschlüsselt im iOS Keychain gespeichert, alle Übertragungen sind TLS-geschützt, und das Widerrufen des Zugriffs in deinem Cloud-Konto oder das Entfernen von Flacbox vom Gerät löscht alles sofort.

### Erste Schritte mit Flacbox

Dieses Handbuch führt dich durch jeden Teil von Flacbox auf iPhone, iPad und Mac — vom Verbinden von Cloud-Diensten, Organisieren deiner Bibliothek, Übertragen von Dateien und Verwalten von Playlists bis hin zur Feinabstimmung des Equalizers und der Konfiguration der Audio-Engine.

{{< cards cols="2">}}

{{< ls-card icon="map" link="/docs/guide/flacbox/flacbox-guide-navigation" title="Navigation" subtitle="Tab-Leiste auf iPhone, linkes Menü auf iPad und Mac, Mini-Player, Widgets, CarPlay." >}}

{{< ls-card icon="cloud" link="/docs/guide/flacbox/flacbox-guide-connections" title="Verbindungen" subtitle="iCloud, Google Drive, Dropbox, OneDrive, NAS, WebDAV, SMB, DLNA." >}}

{{< ls-card icon="collection" link="/docs/guide/flacbox/flacbox-guide-music-library" title="Musikbibliothek" subtitle="Songs, Alben, Künstler, Genres, Komponisten — synchronisieren, suchen, Metadaten bearbeiten." >}}

{{< ls-card icon="music-note" link="/docs/guide/flacbox/flacbox-guide-playlists" title="Wiedergabelisten" subtitle="Erstellen, M3U / M3U8 / CUE importieren, neu anordnen und in M3U / CSV / TXT exportieren." >}}

{{< ls-card icon="folder" link="/docs/guide/flacbox/flacbox-guide-local-files" title="Lokale Dateien" subtitle="Offline-Musik, USB-Laufwerke, Wi-Fi Drive, Datei-Manager, Offline-Ordner." >}}

{{< ls-card icon="play" link="/docs/guide/flacbox/flacbox-guide-player" title="Audio-Player" subtitle="Hi-Res-Ausgabe, Equalizer, Tonhöhe, Lesezeichen, AirPlay, Chromecast, Geschwindigkeit, Einschlaf-Timer." >}}

{{< ls-card icon="adjustments" link="/docs/guide/flacbox/flacbox-guide-settings" title="Einstellungen" subtitle="Audio-Engine, Bibliothek, Datei-Manager, CarPlay, Widgets, Personalisierung, Sprache, Backup." >}}

{{< ls-card icon="question-mark-circle" link="/docs/faq/flacbox" title="FAQ" subtitle="Finde Antworten auf die 50 häufigsten Fragen zu Flacbox." >}}

{{< /cards >}}
