---
title: "Audio-Player"
date: 2020-02-01
description: "Lerne, wie du den Flacbox-Audio-Player auf iPhone, iPad und Mac verwendest. Steuere die Wiedergabe, verwalte Warteschlangen, konfiguriere die FFmpeg / System-Audio-Engine, ändere Abtastrate, Tonhöhenkorrektur, IO-Pufferdauer, Equalizer, Audio-Lesezeichen, AirPlay 2, Google Cast, CarPlay, Widgets und Mac-Tastaturkürzel."
keywords: [
  "Flacbox Player-Anleitung", "Audio-Player Einstellungen", "Flacbox Equalizer",
  "AirPlay Musik-Streaming", "Google Cast Musik", "Audio-Lesezeichen",
  "Flacbox Wiedergabe-Warteschlange", "Flacbox Wiederholen Mischen", "Flacbox Lautstärkeregelung",
  "macOS Mini-Player", "VoiceOver Musik-App",
  "Flacbox FFmpeg", "Flacbox Tonhöhenkorrektur", "Flacbox Abtastrate",
  "Flacbox externer DAC", "Flacbox Surround-Sound", "Flacbox IO-Puffer",
  "Flacbox Wiedergabegeschwindigkeit", "Flacbox Einschlaf-Timer"
]
tags: ["anleitung", "flacbox", "player"]
readingTime: 14
---


Der Audio-Player ist der Hauptbildschirm der App, auf dem du die Musik steuerst und die meisten Wiedergabefunktionen nutzt. Hier erledigt auch die Hi-Res-Audio-Engine von Flacbox, aufgebaut auf den System-Codecs plus der integrierten **FFmpeg**-Bibliothek, die schwere Arbeit. Sehen wir uns an, wie du ihn verwendest.

## Zugriff auf den Audio-Player

Du kannst den Vollbild-Player über die Mini-Player-Leiste aufrufen. Auf dem iPhone befindet sich der Mini-Player am unteren Rand des Hauptbildschirms. Auf iPad und Mac befindet er sich auf der linken Seite. Um den Mini-Player auf dem iPhone auszublenden, tippe einmal darauf und wische nach unten. Um den Vollbild-Player ganz zu schließen, tippe auf die Schließen-Taste unten rechts.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Audio-Player Hauptbildschirm" image="/docs/guide/flacbox/img/audio-player-main-screen.webp" >}}
{{< /cards >}}

## Unterstützte Audioformate

Flacbox spielt die beliebtesten Audioformate ab, sowohl Apples System-Codecs als auch viele weitere Formate, die von der integrierten FFmpeg-Engine verarbeitet werden:

3g2, 3gp, 3gp2, 3gpp, 8svx, aa, aac, aax, ac3, act, adt, adts, aif, aifc, aiff, alac, amr, amv, ape, asf, au, avi, awb, caf, cavs, cdda, cue, dct, dff, drc, dsf, dss, dvf, dvr-ms, ec3, f4a, f4b, f4p, f4v, flac, flv, gif, gifv, gsm, gxf, h261, h263, h264, ifv, iklax, ivf, ivs, l16, latm, loas, m2t, m2ts, m2v, m3u, m3u8, m4a, m4b, m4p, m4r, m4v, mka, mkv, mmf, mng, mod, mogg, mov, mp1, mp2, mp3, mp4, mp4v, mpa, mpc, mpe, mpeg, mpg, mpv, msv, mts, mxf, nsf, nsv, nut, oga, ogg, ogv, opus, pcm, pls, qt, ra, raw, rm, rmvb, roq, rv, sln, snd, svi, tod, tta, vob, voc, vox, vtt, w64, wav, wave, webm, wma, wmv, wv, xhe, xmv, y4m, yuv.

Damit ist praktisch jedes moderne verlustbehaftete und verlustfreie Format abgedeckt, das du wahrscheinlich in deiner persönlichen Musiksammlung hast.

## Wiedergabesteuerung

Am unteren Rand des Player-Bildschirms siehst du Tasten für Wiedergabe, Pause, Nächster Titel und Vorheriger Titel. Es gibt auch optionale Tasten wie Zeit vorspringen und Zeit zurückspringen, die du in den App-Einstellungen aktivieren kannst (praktisch für Hörbücher). Du kannst vor- oder zurückspulen, indem du die Tasten Weiter / Zurück gedrückt hältst. Um zu einem bestimmten Teil eines Titels zu springen, ziehe den Wiedergabe-Schieberegler.

## Wiederholen und Mischen

Tippe auf die Wiederholen-Taste, um durch die Wiederholungsmodi zu wechseln:

- **Wiederholen: Alle** — spielt alle Titel in deiner Warteschlange in einer Schleife ab.
- **Wiederholen: Eins** — wiederholt nur den aktuellen Titel.
- **Wiederholen: Stoppen** — pausiert, wenn der aktuelle Titel endet.
- **Wiederholen: Deaktiviert** — spielt die Warteschlange einmal durch, ohne zu wiederholen.

Verwende die **Zufällig**-Taste, um die Reihenfolge der Titel in der Warteschlange zufällig zu gestalten.

## Lautstärkeregelung

Öffne den Audio-Einstellungen-Bildschirm, indem du auf das Sound-Symbol unter den Wiedergabesteuerungen tippst, um den Lautstärke-Schieberegler aufzurufen. Hier findest du auch Schaltflächen für **Google Cast** und **AirPlay**, damit du die Wiedergabe schnell auf ein anderes Gerät umschalten kannst.

## Google Cast (Chromecast)

Für Google-Cast-Nutzer erscheint das **Cast**-Symbol am unteren Rand des Players. Tippe darauf, um ein Gerät auszuwählen und das Streaming zu starten. Stelle sicher, dass dein Gerät und der Google-Cast-Empfänger im selben Wi-Fi-Netzwerk sind. Hinweis: Nicht jedes Audioformat ist mit Google Cast kompatibel, manche Hi-Res-Formate müssen eventuell transkodiert werden.

## AirPlay

Für AirPlay suchst du die **AirPlay**-Schaltfläche am unteren Rand des Players. Tippe darauf und wähle ein Gerät für das Streaming. Flacbox unterstützt **AirPlay 2**, sodass du gleichzeitig auf mehreren HomePods, Apple TVs oder AirPlay-2-kompatiblen Lautsprechern abspielen kannst.

## Audio-Equalizer

Flacbox enthält einen **10-Band-Equalizer** mit Presets im iPod-Stil. Tippe in der Lautstärkeansicht auf Audio-Equalizer und schalte ihn dann oben rechts ein. Du kannst Presets wie Acoustic und Bass Booster verwenden oder jedes Frequenzband mit Schiebereglern anpassen. Erstelle eigene Presets, speichere sie unter einem beliebigen Namen und erhöhe die Gesamtlautstärke mit dem Vorverstärker. Detailliertere Anweisungen zur Verwendung des Equalizers findest du [hier](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Audio-Player Equalizer" image="/docs/guide/flacbox/img/audio-player-equalizer.webp" >}}
{{< /cards >}}

## Player-Modus-Symbolleiste

Für einige Player-Stile gibt es eine eigene Symbolleiste am oberen Rand des Vollbild-Players. Diese Symbolleiste enthält drei nützliche Schaltflächen:

- **Suchen** — finde schnell einen bestimmten Titel in deiner Player-Warteschlange.
- **Geschwindigkeit** — passe die Wiedergabegeschwindigkeit zwischen 0,02× und 3,00× an. Perfekt für Hörbücher, Podcasts und Vorlesungen. Tippe auf Normal, um zur Standardgeschwindigkeit zurückzukehren.
- **Lesezeichen** — erstelle mehrere Lesezeichen pro Titel. Vollständige Anweisungen zur Verwendung von Lesezeichen findest du [hier](/docs/howto/how-to-listen-to-audiobooks-on-iphone-ipad-mac-using-evermusic).

## Player-Warteschlange

Um deine Player-Warteschlange anzuzeigen, tippe auf die Warteschlangen-Schaltfläche rechts neben dem aktuellen Song. Jeder Song in der Warteschlange hat weitere Aktionen, tippe auf die drei Punkte, um sie anzuzeigen. Um einen Song in der Warteschlange neu anzuordnen, verwende das Neuanordnungs-Symbol neben dem Titel und ziehe es an eine neue Position.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Wiedergabe-Warteschlange" image="/docs/guide/flacbox/img/playback_queue.webp" >}}
{{< /cards >}}

## Kommentare / Liedtexte

Um Track-Kommentare und eingebettete Liedtexte sowie LRC-Dateien anzuzeigen, gehe so vor:

1. Öffne **Einstellungen**.
2. Gehe zu **Audioplayer**.
3. Wähle **Personalisierung**.
4. Tippe auf **Aktionen auf dem Hauptbildschirm**.
5. Aktiviere **Liedtexte**.

Tippe danach mehrmals auf die Warteschlangen-Schaltfläche am unteren Bildschirmrand, um von der Cover- / Warteschlangenansicht zur Kommentaransicht zu wechseln. Wische auf dem Kommentare-Bildschirm nach rechts, um zwischen **Kommentare**, **Eingebettete Liedtexte** und **LRC-Datei** zu wechseln. Vollständige Anweisungen findest du [hier](/docs/howto/how-to-add-and-view-comments-to-your-audio-tracks-on-iphone-ipad-and-mac-with-evermusic-and-flacbox).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Liedtexte und Kommentare Bildschirm" image="/docs/guide/flacbox/img/lyrics-screen.webp" >}}
{{< /cards >}}

## Optionsmenü

Jeder Song in der Audio-Player-Warteschlange hat ein Menü mit weiteren Aktionen, das du über die Drei-Punkte-Schaltfläche neben dem Songtitel öffnest.

- **Als Nächstes wiedergeben** — fügt den Song oben in die Player-Warteschlange ein.
- **Zur Wiedergabeliste hinzufügen** — fügt den Song einer Wiedergabeliste hinzu, mit der Option, eine neue zu erstellen.
- **Zu Favoriten hinzufügen** — markiert den Song als Favorit für den schnellen Zugriff.
- **Herunterladen** — speichert den Song in lokalen Dateien; er erscheint im Tab **Lokale Dateien** und im Abschnitt **Dateien in dieser Anwendung**.
- **Audio-Tags bearbeiten** — öffnet den integrierten Audio-Tag-Editor, um fehlende Metadaten zu ergänzen; der Song wird dabei in deinem Speicher geändert.
- **Im Ordner anzeigen** — zeigt den Ordner, in dem die Audiodatei gespeichert ist.
- **Im Finder anzeigen** — zeigt bei Dateien, die von deinem Mac importiert wurden, den Ordner, in dem sich die Audiodatei auf deinem Mac befindet.
- **Öffnen in** — exportiert die Audiodatei in eine andere App.
- **Aus Warteschlange entfernen** — entfernt den ausgewählten Song aus der Audio-Player-Warteschlange.
- **Aus Cloud-Speicher löschen** — löscht den Song sowohl aus der Musikbibliothek als auch aus dem Cloud-Speicher. **Diese Aktion ist irreversibel.**
- **Aus lokalen Dateien löschen** — löscht den Song sowohl aus der Musikbibliothek als auch aus dem lokalen Speicher. **Diese Aktion ist irreversibel.**
- **Aus Bibliothek löschen** — löscht den Song aus deiner Musikbibliothek, während die Datei im Speicher verbleibt.

Dieselben Optionen stehen für das aktuell abgespielte Element in der Audio-Player-Warteschlange zur Verfügung. Du erreichst sie, indem du auf das Symbol **Weitere Aktionen** neben dem Titel tippst.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Optionen für ein Element in der Wiedergabe-Warteschlange" image="/docs/guide/flacbox/img/options-for-item-in-playback-queue.webp" >}}
{{< /cards >}}

## Zusätzliche Player-Aktionen

Tippe auf die Schaltfläche **Weitere Aktionen** „...“ links neben dem Titel des aktuell abgespielten Songs, um zusätzliche Aktionen zu sehen.

- **Wiedergabe fortsetzen** — mach genau da weiter, wo du aufgehört hast, einschließlich Warteschlange und Medienposition. Besonders nützlich für Hörbücher. Wird in den App-Einstellungen aktiviert.
- **Suchen** — finde schnell einen bestimmten Titel in deiner Audio-Player-Warteschlange.
- **Lesezeichen** — zeige deine Liste der erstellten Audio-Lesezeichen an.
- **Liedtexte** — zeige Track-Kommentare und eingebettete Liedtexte sowie LRC-Dateien an. Vollständige Anweisungen [hier](/docs/howto/how-to-add-and-view-comments-to-your-audio-tracks-on-iphone-ipad-and-mac-with-evermusic-and-flacbox).
- **Geschwindigkeit** — passe die Wiedergabegeschwindigkeit nach deinen Wünschen an.
- **Zuletzt verwendet** — rufe eine Liste der zuletzt gespielten Songs auf.
- **Favoriten** — sieh dir deine Sammlung favorisierter Songs an.
- **Audio-Equalizer** — aktiviere den Audio-Equalizer.
- **Schlaf-Timer** — stelle einen Timer ein, der die Wiedergabe nach einem bestimmten Intervall stoppt. Ideal für Momente, in denen du zu deiner Musik einschlafen möchtest.
- **Warteschlange als Wiedergabeliste speichern** — speichere die aktuelle Audio-Player-Warteschlange als neue Wiedergabeliste.
- **Warteschlange löschen** — leere deine Player-Warteschlange und stoppe die Wiedergabe.
- **Einstellungen** — rufe die Audio-Player-Einstellungen auf.
- **Hilfe** — finde Unterstützung und Anleitungen.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Audio-Player Weitere Aktionen Bildschirm" image="/docs/guide/flacbox/img/audio-player-more-actions-screen.webp" >}}
{{< /cards >}}

## Audio-Lesezeichen

Mit dieser Funktion kannst du mehrere Lesezeichen für Titel in deiner Musikbibliothek erstellen, perfekt für Hörbücher, Vorlesungen, lange DJ-Mixes oder um den Refrain eines Lieblingssongs zu markieren.

So erstellst du ein neues Lesezeichen:

- Starte die Wiedergabe des gewünschten Songs.
- Öffne den Player-Bildschirm.
- Tippe auf die Schaltfläche **Lesezeichen** in der Player-Modus-Symbolleiste.
- Wähle **Lesezeichen hinzufügen**.
- Wähle die Lesezeichenzeit und tippe oben rechts auf **Fertig**.

Lesezeichen für den aktuellen Titel zu bearbeiten ist einfach: Tippe oben rechts auf Bearbeiten, um in den Bearbeitungsmodus zu wechseln. In diesem Modus kannst du Lesezeichen neu anordnen, löschen, die Lesezeichenzeit anpassen und Lesezeichentitel ändern. Ausführlichere Anweisungen zu Audio-Lesezeichen findest du [hier](/docs/howto/how-to-listen-to-audiobooks-on-iphone-ipad-mac-using-evermusic).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Audio-Lesezeichen Bildschirm" image="/docs/guide/flacbox/img/audio-bookmarks.webp" >}}
{{< /cards >}}

## Zuletzt verwendet und Favoriten

Tippe auf dem Player-Bildschirm auf die drei Punkte, um Zuletzt verwendet und Favoriten aufzurufen. In beiden Bereichen kannst du nach Songs suchen, alle wiedergeben, alle zufällig wiedergeben, die Liste exportieren und die Liste leeren. Detaillierte Anweisungen zum Exportieren von Songlisten findest du [hier](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

## Apple CarPlay (iPhone)

Verbinde dein iPhone über USB oder kabelloses Apple CarPlay mit deinem Auto, und Flacbox erscheint auf deinem CarPlay-Startbildschirm, bereit, während der Fahrt sicher Musik abzuspielen. Die CarPlay-Oberfläche enthält eigene Tabs für Bibliothek, Verbindungen, Lokale Dateien und Einstellungen, und Wiedergabesteuerung, Zufallswiedergabe, Wiederholen, Warteschlangenverwaltung sowie der Audio-Equalizer sind verfügbar, ohne dass du dein Telefon in die Hand nehmen musst. Weitere Einstellungen für CarPlay findest du unter Einstellungen → CarPlay: Sortieroptionen, Seitenaufteilung, Farbschema, ob Bilder geladen werden, und eine Option, die Wiedergabe automatisch zu pausieren, wenn CarPlay verbunden wird.

[Lies den vollständigen CarPlay-Leitfaden](/docs/howto/how-to-play-your-own-music-on-iphone-using-carplay/).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox auf Apple CarPlay" image="/docs/guide/flacbox/img/carplay-main.webp" >}}
{{< /cards >}}

## Home-Screen-Widgets (iPhone & iPad)

Flacbox unterstützt Widgets für den iOS-Home-Bildschirm und den Sperrbildschirm, damit du die Wiedergabe auf einen Blick sehen und steuern kannst. Stelle sicher, dass Widgets unter Einstellungen → Widgets → Widgets aktivieren eingeschaltet sind, drücke dann lange auf deinen Home-Bildschirm oder Sperrbildschirm, tippe auf **+**, suche nach **Flacbox** und füge ein Widget hinzu. Das Widget wird während der Wiedergabe aktualisiert und zeigt Cover, Titel und Künstler des aktuell gespielten Titels.

## Mini-Player-Fenster (nur Mac)

Mac-Nutzer können einen kompakten Mini-Player verwenden, der immer im Vordergrund bleibt. Bewege den Cursor an den unteren rechten Rand des Flacbox-Fensters, verkleinere es auf seine kleinste Größe und tippe auf die Einklappen-Taste. Damit es über allen anderen Fenstern bleibt, wähle in der Menüleiste Fenster → Fenster immer im Vordergrund anzeigen. So bleiben die Musiksteuerungen sichtbar, während du in einer anderen App arbeitest.

## Tastaturkürzel (nur Mac)

Für Mac-Nutzer ist in der Statusleiste ein System-Wiedergabemenü mit Tastaturkürzeln verfügbar. Drücke zum Beispiel die Leertaste für Wiedergabe / Pause. Kürzel für Stoppen, Nächster Song, Vorheriger Song, Zeit springen, Wiederholen, Zufällig und Wiedergabegeschwindigkeit sind ebenfalls verfügbar.

## Audio-Player-Einstellungen

Um die Einstellungen aufzurufen, tippe auf dem Player-Bildschirm auf die Mehr-Schaltfläche und wähle Einstellungen. Hier findest du mehrere Bereiche, die unten aufgeführt sind.

### Allgemein

Diese Einstellungen betreffen die grundlegenden Aspekte des Audio-Players, darunter die Wiedergabewarteschlange, die Audioausgabe und das Speichern des Player-Zustands.

- **Wiederholen** — wähle, wie sich der Audio-Player verhält, wenn ein Titel endet:
  - **Alle** — spielt alle Titel in deiner Warteschlange erneut ab.
  - **Eins** — wiederholt nur den aktuellen Titel.
  - **Stoppen** — pausiert die Wiedergabe, wenn der aktuelle Titel endet.
  - **Deaktiviert** — lässt deine Warteschlange ohne Wiederholung durchlaufen.
- **Zufällig** — mische die Reihenfolge der Titel in deiner Warteschlange. Schalte den Schalter ein (**Aktiviert**) oder aus (**Deaktiviert**).
- **Wiedergabe-Engine** — wähle die Audio-Engine für die Wiedergabe:
  - **Standard** — verwendet den integrierten System-Decoder (AVPlayer) mit Hardwarebeschleunigung und geringerem Akkuverbrauch. Tonhöhenkorrektur und Anpassungen der Abtastrate der Audioausgabe sind mit dieser Engine nicht verfügbar.
  - **Universell** — verwendet FFmpeg zur Unterstützung einer großen Auswahl an Medienformaten und ermöglicht dir, Tonhöhenkorrektur und Abtastrate der Audioausgabe anzupassen.
  - **Soundeffekte** — verwendet die BASS™-Engine und bietet Audioeffekte, digitale Signalverarbeitung, Tonhöhenkorrektur und erweiterte Wiedergabeeinstellungen.
- **Abtastrate der Audioausgabe** — passe die Abtastrate der Audioausgabe an, um die Klangqualität zu optimieren, besonders nützlich mit einem externen DAC. Verfügbare Werte: **8 kHz, 11,025 kHz, 16 kHz, 22,05 kHz, 44,1 kHz, 48 kHz, 64 kHz, 88,2 kHz, 96 kHz, 176,4 kHz, 192 kHz, 312 kHz, 352,8 kHz** und **384 kHz**.
- **Anzahl der Audiokanäle für die Ausgabe** — lege für Mehrkanal-Audiosysteme mit einem externen DAC die Anzahl der Kanäle fest: **Mono, Stereo, Center / Links / Rechts, Center / Links / Rechts / Surround, ITU BS.775-1, 5.1 Surround** und **SDDS**.
- **Audio-Ausgabe Bevorzugte IO-Pufferdauer** — konfiguriere die Eingabe- / Ausgabe-Pufferdauer für die Audiowiedergabe. Ein typischer Wert, um die Latenz bei der Wiedergabe von hochauflösendem Audio zu minimieren, liegt bei etwa **5 Millisekunden (0,005 Sekunden)**. Die geeignete Puffergröße hängt von deiner Hardware- und Softwareumgebung ab, teste also verschiedene Werte auf deinem Zielgerät und wähle den, der niedrige Latenz und störungsfreie Wiedergabe am besten ausbalanciert.
- **Audioausgabemodus (nur iOS)** — konfiguriere den gemischten Audioausgabemodus, damit sich der Ton von Flacbox mit anderen Anwendungen mischt. Ausführliche Anweisungen findest du [hier](/docs/howto/how-to-record-video-while-playing-music-on-iphone).
- **Wiedergabeposition speichern** — sorgt dafür, dass die Anwendung die Wiedergabeposition für Songs in deiner Musikbibliothek speichert und wiederherstellt.
- **Warteschlange speichern** — speichert deine Wiedergabewarteschlange, bevor du die App schließt. Um die Wiedergabe fortzusetzen, tippe beim erneuten Öffnen der App oben in einem beliebigen Ordner, Album, Künstler oder Genre auf **Wiedergabe fortsetzen**. Du kannst die Wiedergabe für einzelne Dateien auch wiederherstellen, indem du auf den jeweiligen Titel tippst.

Sobald du sowohl **Wiedergabeposition speichern** als auch **Warteschlange speichern** aktiviert hast, öffne einen beliebigen Ordner, ein Album, einen Künstler oder ein Genre, und du siehst oben auf dem Bildschirm eine Schaltfläche **Wiedergabe fortsetzen** zusammen mit dem zuletzt gespeicherten Titel und der Position. Tippe darauf, um genau dort weiterzumachen, wo du aufgehört hast.

### Personalisierung

Mit der Personalisierung kannst du das Aussehen des Audio-Player-Bildschirms anpassen, die verfügbaren Steuerelemente auf dem Hauptbildschirm, dem Sperrbildschirm und in der Statusleiste ändern und die Zeitsprung-Steuerung konfigurieren.

- **Bildschirmstil des Audioplayers** — konfiguriere die Anordnung der Elemente auf dem Audio-Player-Bildschirm.
- **Album-Cover-Scroll-Stil** — konfiguriere den bevorzugten Scroll-Stil für Albumcover.
- **Zusätzliche Elemente** — aktiviere zusätzliche Elemente auf dem Audio-Player-Bildschirm. **Audioformat-Info** zeigt die Audioinformationen des aktuellen Titels über dem Cover; **Lautstärkeregler** zeigt den Schieberegler für die Audioausgabe unter den Wiedergabesteuerungen.
- **Aktionen auf dem Hauptbildschirm** — lege fest, welche Schaltflächen standardmäßig auf dem Hauptbildschirm des Audio-Players sichtbar sein sollen: **Wiederholen und Zufallsmodus, Nächster Titel, Vorheriger Titel, Zeit zurückspringen, Zeit vorspringen, Schlaf-Timer, Google Chromecast, AirPlay und Bluetooth, Audio-Equalizer, Suchen, Lesezeichen, Liedtexte, Geschwindigkeit, Lesezeichen hinzufügen, Zu Favoriten hinzufügen** und mehr.
- **Wiedergabesteuerung auf dem Sperrbildschirm** — wähle, welche Steuerelemente auf dem Sperrbildschirm erscheinen. Mögliche Werte: **Zeit zurückspringen, Zeit vorspringen, Lesezeichen hinzufügen, Zu Favoriten hinzufügen**.
- **Zeit vorspringen** / **Zeit zurückspringen** — wähle das Zeitintervall für die jeweilige Sprungtaste.

### Datei-Laden

Beim Laden von Dateien kannst du den Netzwerktyp ändern, der zum Laden von Songs verwendet wird. Verfügbare Optionen: **Wi-Fi**, **Wi-Fi & Mobilfunkdaten**.

- **Vorladezeit** — lege das Puffer-Zeitintervall fest. Erhöhe es, wenn du eine schlechte Netzwerkverbindung hast.
- **Direkte URL verwenden** — wenn aktiviert, wird eine direkte URL zum Laden des Songs verwendet, sofern der Server das unterstützt. Das kann das Laden beschleunigen, aber die Wiedergabestabilität beeinträchtigen.

### Audio-Equalizer

Passe die Audio-Equalizer-Einstellungen an. Mehr über die Konfiguration des Audio-Equalizers erfährst du [hier](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

### Wiedergabegeschwindigkeit

Passe die Wiedergabegeschwindigkeit des Audio-Players von **0,02× bis 3,00×** an. Tippe oben rechts auf das Konfigurationssymbol, um für feinere Anpassungen in den **Präzisionsmodus** zu wechseln.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Wiedergabegeschwindigkeit Bildschirm" image="/docs/guide/flacbox/img/playback-speed.webp" >}}
{{< /cards >}}

### Tonhöhenkorrektur

Ändere die Einstellungen der Tonhöhenkorrektur mit den vordefinierten Werten. Du kannst auch zwischen vordefinierten Werten und dem Präzisionsmodus wechseln, indem du oben rechts auf die Schaltfläche tippst. Die Tonhöhenkorrektur ist mit den Wiedergabe-Engines **Universell** und **Soundeffekte** verfügbar, mit einem Bereich von **-1000 bis +1000**.

### Wiedergabe-Cache

Songs in der Audio-Player-Warteschlange werden automatisch heruntergeladen, um eine reibungslose Wiedergabe zu gewährleisten. Wenn du Audiodateien manuell herunterlädst, kannst du diese Option deaktivieren, um Duplikate zu vermeiden. Hier kannst du auch die Cache-Größe des Audio-Players konfigurieren.

### Einschlaf-Timer

Aktiviere einen Timer, der die Wiedergabe nach einem bestimmten Zeitraum automatisch stoppt, praktisch, wenn du zu Musik einschlafen möchtest. Tippe oben rechts auf das Konfigurationssymbol für den **Präzisionsmodus** mit minutengenauer Einstellung.

## Barrierefreiheit

Flacbox ist vollständig mit **VoiceOver** zugänglich. Jedes Element hat eine sorgfältig gestaltete Bezeichnung und Beschreibung. Wenn VoiceOver aktiv ist, wechselt die App in den **Textmodus**, sodass nur relevante Elemente angezeigt werden, was Navigation und Übersichtlichkeit verbessert. Du kannst den Textmodus auch unter **Einstellungen → Barrierefreiheit → Textmodus** aktivieren.

### Slider mit VoiceOver anpassen

1. **Slider auswählen** — wische nach links oder rechts, bis VoiceOver ihn ansagt.
2. **Wert anpassen** — tippe doppelt auf den Slider und halte ihn, ziehe dann nach oben oder unten, um den Wert schnell zu ändern. VoiceOver sagt den neuen Wert dabei an.

### Titelposition in einer Liste mit VoiceOver anpassen

1. Tippe auf das Neuanordnungs-Symbol neben dem Titel, um es zu fokussieren.
2. Tippe schnell doppelt auf das Neuanordnungs-Symbol. Lass den Finger beim zweiten Tippen nicht los, sondern halte ihn, bis du einen Ton hörst, der anzeigt, dass die Zelle verschoben werden kann.
3. Verschiebe die Zelle an ihre neue Position.

Andere Elemente funktionieren wie erwartet und verwenden die vom System bereitgestellten VoiceOver-Muster.
