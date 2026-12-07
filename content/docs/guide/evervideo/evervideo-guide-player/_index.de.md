---
title: "Media Player"
date: 2020-02-01
lastmod: 2026-06-01
description: "Erfahre, wie du den Evervideo Media Player auf iPhone, iPad und Mac verwenden. Bild-in-Bild, hardwarebeschleunigte H.264/HEVC-Dekodierung, Audio- und Video-Equalizer, eingebettete und externe Untertitel, Audio- und Videospurauswahl, Video-Skalierung und -Rotation, Wiedergabegeschwindigkeit, Schlaf-Timer, AirPlay 2, Google Chromecast, RTSP-Streams und der kompakte Always-on-Screen-Player."
keywords: [
  "Evervideo Player Anleitung", "Videoplayer Einstellungen", "Evervideo Equalizer",
  "Picture-in-Picture iPhone", "PiP Video iPad", "PiP Video Mac",
  "AirPlay 2 Video", "Google Chromecast Video",
  "Video Untertitel iPhone", "externe SRT Untertitel",
  "ASS SSA Untertitel Player", "libass iOS",
  "duale Untertitel Sprachlernen",
  "Video Equalizer Helligkeit Kontrast", "Audio Equalizer Videoplayer",
  "Videoplayer Rotation sperren", "Video Skalierungsmodus iOS",
  "Hardware H.264 Decoder iPhone", "Hardware HEVC Decoder iPad",
  "Wiedergabegeschwindigkeit Video", "FFmpeg Videoplayer iOS",
  "RTSP iPhone Player", "kompakter Videoplayer",
  "VR 360 Videoplayer iPhone"
]
tags: ["Anleitung", "evervideo", "Player", "PiP", "Untertitel", "Video Equalizer"]
readingTime: 14
---


Der Media Player ist der Hauptbildschirm der App, auf dem du die Wiedergabe und die meisten Funktionen von Evervideo steuern. Er spielt sowohl Video- als auch Audiodateien ab und basiert auf einem benutzerdefinierten FFmpeg-Player mit hardwarebeschleunigter H.264- und HEVC-Dekodierung. Erkunden wir, wie man ihn verwendet.

## Zugriff auf den Media Player

Du gelangst zum Vollbild-Player über die kompakte Player-Leiste. Auf iPhone befindet sich der kompakte Player oben auf dem Hauptbildschirm. Auf iPad und Mac ist er auf der linken Seite (oder oben im Hauptbereich). Um den Vollbild-Player wieder in die kompakte Ansicht zu reduzieren, tippe auf die Schließen-Schaltfläche in der unteren rechten Ecke oder wische nach unten. Um den kompakten Player vollständig auszublenden, tippe und wische noch einmal nach unten.

Der kompakte Player bleibt sichtbar, während du deine Mediathek, deinen Dateimanager oder deine Einstellungen durchsuchst, sodass du dein Video nie verlierst, während du nach dem nächsten suchst.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Vollbild-Media-Player" image="/docs/guide/evervideo/img/evervideo-media-player-fullscreen.webp" >}}
{{< /cards >}}

## Unterstützte Video- und Audioformate

Evervideo spielt praktisch jeden modernen Container und Codec über die mitgelieferte FFmpeg-Engine ab, mit hardwarebeschleunigter H.264- und HEVC-Dekodierung auf unterstützten Geräten.

- **Video-Container:** MP4, M4V, MKV, MOV, AVI, FLV, WMV, ASF, WebM, TS, M2TS, MTS, MPG, MPEG, OGV, 3GP, 3G2, F4V, RM, RMVB, VOB, DAT — und viele mehr.
- **Video-Codecs:** H.264 (AVC), H.265 (HEVC), VP9, VP8, AV1, MPEG-2, MPEG-4, MJPEG, ProRes, Theora, WMV — plus praktisch jeder andere Codec, den FFmpeg unterstützt.
- **Audio-Codecs:** AAC, MP3, FLAC, ALAC, OGG / Vorbis, OPUS, AC-3, EAC-3, DTS, AMR, WMA, APE, TTA, MPC, WV — und viele mehr.
- **Untertitelformate:** SRT, VTT (WebVTT), ASS / SSA und eingebettete Text- oder Bild-Untertitelspuren.
- **Streaming-Protokolle:** HTTP / HTTPS, HLS (m3u8), RTSP (IP-Kameras und IPTV) und direktes Datei-Streaming über SMB / WebDAV / FTP / SFTP / NFS / DLNA.

Das deckt praktisch jede Videodatei ab, der du begegnen wirst — einschließlich MKV-Rips, Sicherheitskamera-RTSP-Streams und AV1-WebM-Web-Downloads.

## Wiedergabesteuerungen

Am unteren Ende des Player-Bildschirms siehst du Schaltflächen für Wiedergabe, Pause, Weiter und Zurück. Es gibt auch optionale Schaltflächen wie Vorwärts springen und Rückwärts springen (Standard 10 Sekunden), die du in den App-Einstellungen aktivieren kannst. Halte die Weiter- / Zurück-Schaltflächen gedrückt, um schnell vor- oder zurückzuspulen. Ziehe den Wiedergabe-Schieberegler, um zu einer beliebigen Position zu springen.

## Wiederholen und Zufällig abspielen

Tippe auf die Wiederholen-Schaltfläche, um zwischen den Wiederholungsmodi zu wechseln:

- **Wiederholen: Alle** — jedes Video in deiner Warteschlange wiederholen.
- **Wiederholen: Eins** — nur das aktuelle Video wiederholen.
- **Wiederholen: Stoppen** — die Wiedergabe stoppt, wenn die Warteschlange zu Ende ist.
- **Wiederholen: Deaktiviert** — kein Video in der Warteschlange wird wiederholt.

Verwende die **Zufällig**-Schaltfläche, um die Reihenfolge der Videos in der Warteschlange zu randomisieren.

## Bild-in-Bild (PiP)

Auf iPhone und iPad unterstützt Evervideo vollständig Bild-in-Bild (PiP). Tippe auf das PiP-Symbol auf dem Player-Bildschirm oder wische Evervideo einfach in den Hintergrund — das Video läuft in einem schwebenden Fenster über jeder anderen App weiter. Ziehe das schwebende Fenster in eine beliebige Ecke; zusammendrücken zum Verkleinern; einmal tippen, um grundlegende Wiedergabe- / Pause- / Überspringen-Steuerungen zu öffnen; tippe auf die kleine Erweiterungsschaltfläche, um zu vollständigem Evervideo zurückzukehren.

PiP funktioniert mit jedem Videoformat, das Evervideo abspielt, einschließlich Cloud-gestreamter Dateien und RTSP-Streams. PiP läuft auch weiter, während dein Telefon gesperrt ist (abhängig von deiner Automatisch sperren-Einstellung).

## Kompakter Player

Der kompakte Player ist ein dauerhafter Mini-Player, der oben auf jedem Bildschirm in der App sichtbar bleibt, während du die Mediathek, den Dateimanager oder die Einstellungen durchsuchst. Tippe darauf, um ihn auf den Vollbild-Player zu erweitern; nach unten wischen, um ihn wieder zu reduzieren.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Video-Einstellungen vom kompakten Player auf dem Hauptbildschirm" image="/docs/guide/evervideo/img/evervideo-video-settings-from-compact-player-view-on-the-main-screen.webp" >}}
{{< /cards >}}

## AirPlay 2

Für AirPlay tippe auf die AirPlay-Schaltfläche auf dem Player. Evervideo unterstützt AirPlay 2, sodass du Video an Apple TV, HomePod oder jeden AirPlay 2-kompatiblen Lautsprecher oder Smart TV streamen können. Bei einem Setup mit mehreren AirPlay-Geräten kannst du Audio gleichzeitig an mehrere Empfänger routen.

## Google Chromecast

Für Google Cast-Nutzer erscheint das Cast-Symbol auf dem Player. Tippe darauf, um ein Gerät auszuwählen und das Casting zu starten. Stelle sicher, dass dein Telefon und der Cast-Empfänger im selben Wi-Fi-Netzwerk sind. Nicht jeder Codec wird von der Chromecast-Hardware unterstützt — einige Dateien müssen möglicherweise transcodiert werden.

## RTSP Live-Streams

Evervideo kann RTSP-Quellen direkt abspielen — IP-Kameras, Türklingelkameras, IPTV-Streams, Sendungen und jede andere `rtsp://`-URL. Füge den Stream als RTSP-Verbindung in Dateien → Online-Links → Link hinzufügen ein, dann tippe darauf, um mit dem Ansehen zu beginnen. RTSP-Streams funktionieren in Picture-in-Picture, dem kompakten Player und werden genau wie ein normales Video über AirPlay 2 und Chromecast übertragen.

## Audiospurauswahl

Für Videos mit mehreren Audiospuren (Kommentar, alternative Sprach-Synchronisierungen, Regisseursspuren) tippe auf die Schaltfläche Audio- und Videoeinstellungen auf dem Player, öffne den Tab Audio und wähle Audiospur, dann wähle die gewünschte Spur. Dies ist unerlässlich für fremdsprachige Filme, BDMV / MKV-Dateien mit mehreren Synchronisierungen und Lehrinhalt mit Kommentarspuren.

## Videospurauswahl

Einige Videodateien enthalten mehrere Videostreams (Multi-Winkel-Blu-rays, alternative Schnitte). Wähle Videospur unter Audio- und Videoeinstellungen → Video, um während der Wiedergabe zwischen ihnen zu wechseln.

## Untertitel — Intern und Extern

Evervideo gibt dir feinkörnige Kontrolle über Untertitel:

- **Untertitelspur** — aus den im File eingebetteten Spuren auswählen.
- **Untertiteldatei** — `.srt`, `.vtt`, `.ass` oder `.ssa`-Dateien von deinem Gerät, iCloud Drive oder einem verbundenen Cloud-Dienst laden.
- **Libass-Rendering** — erweitertes ASS / SSA-Styling (Schriften, Farben, Positionen, Karaoke-Effekte) wird dank der mitgelieferten libass korrekt gerendert.
- **Schriftgröße der Untertitel** — wähle die Schriftgröße, mit der Untertitel angezeigt werden.

Du kannst all dies in Einstellungen → Multimedia-Player → Untertitel vor der Wiedergabe konfigurieren oder Audio- und Videoeinstellungen → Untertitel vom Player aus verwenden, um spontan zu wechseln.

## Audio-Equalizer

Evervideo enthält einen vollständigen Audio-Equalizer zum Abstimmen von Video-Soundtracks für deine Kopfhörer, Lautsprecher oder dein Hi-Fi-Setup. Tippe auf das Equalizer-Symbol in der Lautstärkeanzeige (oder Audio- und Videoeinstellungen → Audio → Audio-Equalizer), schalte den Equalizer mit dem Schalter in der oberen rechten Ecke ein, und wähle entweder ein Preset oder ziehe die Band-Schieberegler, um dein eigenes Preset zu erstellen. Benutzerdefinierte Presets können exportiert und importiert werden, um sie über Geräte zu teilen oder zu sichern.

## Video-Equalizer

Zur Bildanpassung bietet Evervideo einen dedizierten Video-Equalizer — passe Helligkeit, Kontrast, Sättigung und Farbton in Echtzeit während der Wiedergabe an. Wie der Audio-Equalizer können benutzerdefinierte Video-Presets für die gemeinsame Nutzung oder Sicherung exportiert und importiert werden. Verwende ihn, um eine dunkle Szene an einem sonnigen Tag aufzuhellen, die Sättigung bei ausgewaschenem Inhalt zu erhöhen oder eine kalte Farbtemperatur aufzuwärmen.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Video-Equalizer" image="/docs/guide/evervideo/img/evervideo-video-equalizer.webp" >}}
{{< /cards >}}

## Video-Skalierungsmodus

Wähle, wie das Video den Bildschirm füllt:

- **An Bildschirm anpassen** — ursprüngliches Seitenverhältnis beibehalten; schwarze Balken wo nötig.
- **Bildschirm ausfüllen** — den gesamten Bildschirm füllen, das Video bei Bedarf beschneiden.
- **Strecken, um auszufüllen** — das Video strecken, um den Bildschirm zu füllen, bei Bedarf verzerren.
- **Original** — native Auflösung bei 1:1 beibehalten.

## Video-Rotation

Für Videos, die mit falscher Ausrichtung aufgenommen wurden, wähle **Audio- und Videoeinstellungen → Video → Videodrehmodus** und wähle **0°**, **90°**, **180°** oder **270°**, um das Bild zu drehen, ohne den Player zu verlassen.

## Hardware-Dekodierung (H.264 und HEVC)

Evervideo dekodiert H.264 und HEVC auf unterstützten Geräten in Hardware und verwendet für alles andere die FFmpeg-Software-Dekodierung. Hardware-Dekodierung ist schneller, verbraucht weniger Akku und läuft kühler. Es gibt keine Einstellung zum Umschalten — Evervideo wählt den Decoder automatisch anhand der Datei und des Geräts.

## VR 360°-Viewport

Um sphärische 360°-Videos anzusehen, öffne auf dem Player **Audio- und Videoeinstellungen → Video → Videodarstellungsmodus** und wähle **VR-Modus** — das Drehen deines Geräts ändert den Blickwinkel. Wähle **VR-Box-Modus**, um den Bildschirm für ein VR-Headset zu teilen, oder **Standardmodus**, um zur normalen flachen Ansicht zurückzukehren. Dieselbe Option ist unter **Einstellungen → Multimedia-Player → Video** verfügbar.

## Wiedergabegeschwindigkeit

Tippe auf die Geschwindigkeitssteuerung in der Player-Symbolleiste, um die Wiedergabegeschwindigkeit zu ändern — verlangsame für Analysen (0,25× oder 0,5×) oder beschleunige für Tutorials und Vorlesungen (1,25×, 1,5×, 2× und bis zu 3×). Tippe auf das Konfigurationssymbol in der oberen rechten Ecke des Geschwindigkeitsbildschirms, um in den Präzisionsmodus mit feineren Anpassungen zu wechseln. Pro-Spur-Tonhöhenkorrektur ist ebenfalls verfügbar.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Wiedergabegeschwindigkeit in der Hauptsymbolleiste" image="/docs/guide/evervideo/img/evervideo-media-player-playback-speed-on-main-toolbar.webp" >}}
{{< /cards >}}

## Player-Warteschlange

Um deine Player-Warteschlange zu sehen, tippe auf die Warteschlangen-Schaltfläche auf dem Player. Jedes Video in der Warteschlange hat weitere Aktionen — tippe auf die drei Punkte, um sie anzuzeigen. Um ein Video in der Warteschlange neu anzuordnen, verwende den Neuanordnungs-Indikator neben dem Titel und ziehe es auf eine neue Position.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Wiedergabewarteschlange" image="/docs/guide/evervideo/img/evervideo-playback-queue.webp" >}}
{{< /cards >}}

## Schlaf-Timer

Öffne Einstellungen → Multimedia-Player → Schlaf-Timer, schalte ihn ein und wähle, wie lange die Wiedergabe fortgesetzt werden soll, bevor sie automatisch stoppt. Du kannst die Schlaf-Timer-Schaltfläche auch direkt über Einstellungen → Multimedia-Player → Personalisierung → Aktionen auf dem Hauptbildschirm zum Hauptplayerbildschirm hinzufügen.

## Player-Lesezeichen

Speichere deine Stelle in langen Videos — Vorlesungen, Bücher-als-Video, Tutorials, stundenlange YouTube-Downloads — indem du auf Lesezeichen hinzufügen im Weitere Aktionen-Menü tippst. Lesezeichen erscheinen in der Weitere Aktionen → Lesezeichen-Liste des Videos und bleiben zwischen Sitzungen erhalten.

## Weitere Aktionen-Menü

Tippe auf die Weitere Aktionen "..."-Schaltfläche auf dem Player, um auf zusätzliche Funktionen zuzugreifen.

- **Wiedergabe fortsetzen** — die Warteschlange von der letzten Position fortsetzen.
- **Suche** — ein bestimmtes Video in deiner Warteschlange finden.
- **Lesezeichen** — Lesezeichen anzeigen und zu ihnen springen.
- **Geschwindigkeit** — Wiedergabegeschwindigkeit anpassen.
- **Zuletzt verwendet** — zuletzt abgespielte Videos.
- **Favoriten** — favorisierte Videos.
- **Audio-Equalizer** — Audio-Equalizer aktivieren.
- **Audio- und Videoeinstellungen** — standardmäßig eine Schaltfläche auf dem Haupt-Player-Bildschirm (sie wandert in Weitere Aktionen, wenn du sie vom Hauptbildschirm entfernst). Ihre Tabs **Video**, **Audio**, **Untertitel**, **Geräte** und **Allgemein** enthalten den Video-Equalizer, die Auswahl von Audio-, Video- und Untertitelspur, Untertiteldatei und Schriftgröße, Videodrehmodus und Video-Skalierungsmodus.
- **Bild-in-Bild aktivieren** — PiP-Modus aktivieren.
- **AirPlay** / **Chromecast** — an ein Gerät senden.
- **Schlaf-Timer** — Timer zum Stoppen der Wiedergabe einstellen.
- **Warteschlange als Wiedergabeliste speichern** — aktuelle Warteschlange als neue Wiedergabeliste speichern.
- **Warteschlange löschen** — Warteschlange leeren und Wiedergabe stoppen.
- **Einstellungen** — direkt zu den Player-Einstellungen springen.
- **Hilfe** — Anleitungen öffnen.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Player Weitere Aktionen Bildschirm" image="/docs/guide/evervideo/img/evervideo-media-player-more-actions.webp" >}}
{{< /cards >}}

## Player-Einstellungen

Der vollständige Player-Einstellungsbaum ist in der [Einstellungs-Anleitung](/docs/guide/evervideo/evervideo-guide-settings/) dokumentiert. Die am häufigsten verwendeten Abschnitte:

- **Allgemein** — Wiederholen, Zufällig, Datei wird geladen, Wiedergabeposition speichern, Warteschlange speichern.
- **Video** — Videospur, Video-Equalizer, Video-Skalierungsmodus, Videodrehmodus, Videodarstellungsmodus, Bevorzugte Bilder pro Sekunde.
- **Audio** — Audio-Equalizer, Abtastrate, Kanäle, IO-Pufferdauer, gemischter Modus.
- **Untertitel** — Untertitelspur, Untertiteldatei, Schriftgröße der Untertitel.
- **Geräte** (iOS) — AirPlay / Chromecast.
- **Personalisierung** — Multimedia-Player-Bildschirmstil (Oben ausgerichteter Stil / Zentriert ausgerichteter Stil / Unten ausgerichteter Stil / Minimaler Stil), Aktionen auf dem Hauptbildschirm, Wiedergabesteuerung auf dem Sperrbildschirm, Zeit vorspringen / Zeit zurückspringen.
- **Wiedergabecache** — Festplatten-Cache für flüssigeres Streaming.
- **Schlaf-Timer** — automatischer Stop.

## Barrierefreiheit

Evervideo ist vollständig mit VoiceOver zugänglich. Jede Komponente hat ein gut gestaltetes Label und eine Beschreibung. Wenn VoiceOver aktiv ist, wechselt die App in den Textmodus, sodass nur bedeutungsvolle Elemente angezeigt werden — was die Navigationsgeschwindigkeit und Klarheit verbessert. Du kannst den Textmodus auch in Einstellungen → Barrierefreiheit → Textmodus aktivieren.

### Schieberegler mit VoiceOver anpassen

1. **Schieberegler auswählen** — wische nach links oder rechts, bis VoiceOver ihn ankündigt.
2. **Wert anpassen** — doppeltippe und halte den Schieberegler, ziehe dann nach oben oder unten, um den Wert schnell zu ändern. VoiceOver gibt den neuen Wert an, während du fortfährst.

Andere Komponenten funktionieren wie erwartet und verwenden systemseitig bereitgestellte VoiceOver-Muster.
