---
title: "Einstellungen"
date: 2020-02-01
description: "Erkunde alle Einstellungen in Flacbox — von Wiedergabepräferenzen, dem FFmpeg / System-Audio-Engine, Hi-Res-Audioausgang, Equalizer-Optimierungen, Tonhöhenkorrektur, IO-Pufferdauer, Metadaten-Synchronisierung, Wiedergabelisten-Steuerung, Dateiübertragungen, Home Screen-Widgets, Apple CarPlay, UI-Personalisierung, Sprache, Passcode, Backup & Wiederherstellung und Premium-Upgrade."
keywords: [
  "Flacbox Einstellungen", "Audio-Player Konfiguration", "Premium-Upgrade Flacbox",
  "WiFi Drive", "Metadaten-Synchronisierung", "Equalizer", "Wiedergabegeschwindigkeit",
  "Wiedergabeliste Duplikate", "Dateimanager Einstellungen", "Offline-Musik-Synchronisierung",
  "Audio-Tags-Editor", "Dunkelmodus", "Käufe wiederherstellen", "Backup-Einstellungen",
  "Flacbox Widgets Einstellungen", "Flacbox CarPlay Einstellungen",
  "Flacbox FFmpeg Einstellungen", "Flacbox Abtastrate Einstellungen",
  "Flacbox Tonhöhenkorrektur Einstellungen", "Flacbox IO-Puffer",
  "Flacbox Passcode", "Flacbox Sprache", "Flacbox Personalisierung",
  "Flacbox Analysen"
]
tags: ["opas", "flacbox", "einstellungen"]
readingTime: 16
---


Der Bildschirm Einstellungen ist die Steuerzentrale von Flacbox. Von hier aus kannst du auf Premium upgraden, die Wiedergabe-Engine wählen (Standard, Universell oder Soundeffekte), deine Musikbibliothek verwalten, den Dateimanager einrichten, den Audio-Tags-Editor anpassen, Home Screen-Widgets und Apple CarPlay aktivieren, deine Daten sichern und auf Hilfe und rechtliche Informationen zugreifen. Die Abschnitte sind unter den Überschriften Käufe & Updates, App-Einstellungen, Hilfe, Feedback & mehr und Rechtliche Hinweise & Datenschutz gruppiert.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Einstellungen Hauptbildschirm" image="/docs/guide/flacbox/img/settings-main.webp" >}}
{{< /cards >}}

## Auf Premium Upgraden

Upgrade die App auf die Premium-Version, um alle Einschränkungen aufzuheben. Die kostenlose Version der App bietet einen einmaligen Lifetime-In-App-Kauf und zwei Abonnement-Optionen (1 Monat und 1 Jahr), um alle Einschränkungen aufzuheben und auf Premium upzugraden.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Upgrade auf Premium" image="/docs/guide/flacbox/img/upgrade-to-premium.webp" >}}
{{< /cards >}}

**Familienfreigabe** ist für alle Käufe und Pläne aktiviert, sodass du die Premium-Version mit bis zu fünf Familienmitgliedern ohne Aufpreis teilen kannst.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Premium-Plan auswählen" image="/docs/guide/flacbox/img/select-premium-plan.webp" >}}
{{< /cards >}}

Mehr über Käufe und die Premium-Version erfährst du hier: [Was ist der Unterschied zwischen Flacbox und Flacbox Premium](/docs/faq/flacbox/what-is-the-difference-between-flacbox-and-flacbox-premium/).

## Käufe Zwischen iOS und Mac Teilen

Lifetime-Käufe und Abonnements werden zwischen iOS und Mac geteilt, wobei iCloud zur Synchronisierung dieser Informationen verwendet wird. Wenn du die Premium-Version auf deinem iOS-Gerät hast, stelle sicher, dass du die neueste Version installiert hast und iCloud aktiviert ist. Starte die App auf iOS und warte eine Minute, damit deine Kaufinformationen in iCloud hochgeladen werden.

Du kannst auch versuchen, in den App-Einstellungen auf die Schaltfläche Käufe wiederherstellen zu tippen. Installiere danach die neueste App-Version vom App Store auf deinem Mac und starte die App. Stelle sicher, dass du eine Internetverbindung hast und auf dem Mac dasselbe iCloud- und App Store-Konto verwendest wie auf iOS. Warte eine Minute, damit die App die Kaufinformationen von iCloud herunterladen kann — die Premium-Version sollte sich automatisch auf deinem Mac aktivieren.

## Käufe auf einem Neuen Gerät Wiederherstellen

Um deinen Kauf auf einem neuen Gerät wiederherzustellen, verwende das Menü Käufe → Käufe wiederherstellen. Du siehst die Liste deiner Käufe. Wenn nicht alle angezeigt werden, bestätige, dass das Gerät mit derselben Apple-ID verbunden ist, die für die Käufe verwendet wurde, und stelle sicher, dass iCloud aktiviert ist.

## Käufe

Du kannst frühere Käufe aus diesem Menü wiederherstellen. Wenn du auf Aktivierungsfehler stößt, versuche, die Option Käufe beim App-Start wiederherstellen zu aktivieren.

## Software-Update

Tippe auf Software-Update, um zu prüfen, ob eine neuere Version von Flacbox verfügbar ist. Die App vergleicht deine installierte Version mit der neuesten Version im App Store und informiert dich, ob ein Update empfohlen wird.

## Was ist neu

Dieses Menü ist nach der Veröffentlichung einer neuen Version verfügbar. Es zeigt eine Zusammenfassung der Änderungen und neuen Funktionen im neuesten Update.

## Audioplayer

Dieser Abschnitt konfiguriert den Audio-Player und das zugrunde liegende Audio-Engine, einschließlich der Wahl der Wiedergabe-Engine und der Hi-Res-Audio-Ausgabeoptionen.

### Allgemein

Diese Einstellungen decken die grundlegenden Aspekte des Audio-Players ab — Wiedergabewarteschlange, Audioausgang und Speichern von Warteschlange und Wiedergabeposition.

- **Wiederholen** — wähle, wie sich der Audio-Player verhält, wenn ein Titel endet:
  - **Alle** — spielt alle Titel in deiner Warteschlange erneut ab.
  - **Eins** — wiederholt nur den aktuellen Titel.
  - **Stoppen** — pausiert die Wiedergabe, wenn der aktuelle Titel endet.
  - **Deaktiviert** — lässt deine Warteschlange einmal durchlaufen, ohne zu wiederholen.
- **Zufällig** — randomisiert die Reihenfolge der Titel in deiner Warteschlange. Du kannst es auf **Deaktiviert** oder **Aktiviert** setzen.
- **Wiedergabe-Engine** — wähle die für die Wiedergabe verwendete Audio-Engine:
  - **Standard** — verwendet den integrierten System-Decoder (AVPlayer) mit Hardwarebeschleunigung und geringerem Akkuverbrauch. Tonhöhenkorrektur und Abtastrate der Audioausgabe sind nicht verfügbar.
  - **Universell** — verwendet FFmpeg für alle Audiodateien, mit Unterstützung für eine große Auswahl an Formaten, Tonhöhenkorrektur und Abtastrate der Audioausgabe.
  - **Soundeffekte** — verwendet die BASS™-Engine und bietet zusätzlich zu Tonhöhenkorrektur und Abtastrate der Audioausgabe Audioeffekte und digitale Signalverarbeitung.
- **Abtastrate der Audioausgabe** — passe die Audio-Ausgabe-Abtastrate an, um die Klangqualität zu optimieren, besonders nützlich mit einem externen DAC. Verfügbare Werte: **8 kHz, 11,025 kHz, 16 kHz, 22,05 kHz, 44,1 kHz, 48 kHz, 64 kHz, 88,2 kHz, 96 kHz, 176,4 kHz, 192 kHz, 312 kHz, 352,8 kHz** und **384 kHz**.
- **Anzahl der Audiokanäle für die Ausgabe** — für Mehrkanal-Audiosysteme mit einem externen DAC gib die Anzahl der Kanäle an: Mono, Stereo, Mitte / Links / Rechts, Mitte / Links / Rechts / Surround, ITU BS.775-1, 5.1 Surround und SDDS.
- **Audio-Ausgabe bevorzugte IO-Pufferdauer** — konfiguriere die Eingabe / Ausgabe-Pufferdauer. Ein typischer Wert zur Minimierung der Latenz bei der Wiedergabe hochauflösender Audiodaten beträgt ca. **5 Millisekunden (0,005 Sekunden)**. Teste verschiedene Dauern auf deinem Gerät, um die beste Balance zwischen niedriger Latenz und störungsfreier Wiedergabe zu finden.
- **Audio-Ausgabemodus (nur iOS)** — konfiguriere den gemischten Audio-Ausgabemodus, damit Audio aus Flacbox mit anderen Anwendungen gemischt wird. Detaillierte Anweisungen sind [hier](/docs/howto/how-to-record-video-while-playing-music-on-iphone).
- **Wiedergabeposition speichern** — speichert und stellt die Wiedergabeposition für Songs in deiner Musikbibliothek wieder her.
- **Warteschlange speichern** — speichert die Wiedergabewarteschlange, bevor du die App schließt. Tippe auf die Wiedergabetaste, um deine zuletzt gespeicherte Warteschlange wiederherzustellen und dort weiterzumachen, wo du aufgehört hast.

Sobald du sowohl **Wiedergabeposition speichern** als auch **Warteschlange speichern** aktiviert hast, öffne einen beliebigen Ordner, ein Album, einen Künstler oder ein Genre und du siehst oben auf dem Bildschirm eine Schaltfläche **Wiedergabe fortsetzen**.

### Personalisierung

Die Personalisierung ermöglicht es dir, das Aussehen des Audio-Player-Bildschirms anzupassen, die verfügbaren Steuerelemente auf dem Hauptbildschirm, dem Sperrbildschirm und der Statusleiste zu ändern und Skip-Time-Steuerelemente zu konfigurieren.

- **Bildschirmstil des Audioplayers** — konfiguriere die Positionierung der Elemente auf dem Audio-Player-Bildschirm.
- **Album-Cover Scrollstil** — konfiguriere den bevorzugten Scrollstil für Album-Cover.
- **Zusätzliche Elemente** — aktiviere zusätzliche Elemente auf dem Audio-Player-Bildschirm. Audio-Format-Info zeigt die Audio-Info des aktuell wiedergegebenen Titels über dem Artwork; Audio-Lautstärkeregler zeigt den Audio-Ausgangsregler unter den Wiedergabesteuerungen.
- **Aktionen auf dem Hauptbildschirm** — konfiguriere, welche Schaltflächen standardmäßig auf dem Audio-Player-Hauptbildschirm sichtbar sein sollen: Wiederholungs- und Zufallsmodus, Nächster Titel, Vorheriger Titel, Zeit zurückspringen, Zeit vorspringen, Schlaf-Timer, Google Chromecast, AirPlay und Bluetooth, Audio-Equalizer, Suchen, Lesezeichen, Liedtexte, Geschwindigkeit, Lesezeichen hinzufügen, Zu Favoriten hinzufügen und mehr.
- **Wiedergabesteuerung auf dem Sperrbildschirm** — wähle, welche Steuerelemente auf dem Sperrbildschirm angezeigt werden. Mögliche Werte: Zeit zurückspringen, Zeit vorspringen, Lesezeichen hinzufügen, Zu Favoriten hinzufügen.
- **Zeit vorspringen** und **Zeit zurückspringen** — wähle das Zeitintervall für die jeweilige Sprungtaste.

### Dateiladen

Beim Laden von Dateien kannst du den Netzwerktyp zum Laden von Songs ändern. Verfügbare Optionen: **Wi-Fi**, **Wi-Fi & Mobilfunkdaten**.

- **Vorladezeit** — stelle das Pufferzeitintervall ein. Erhöhe dies bei einer schlechten Netzverbindung.
- **Direkte URL verwenden** — wenn aktiviert, wird eine direkte URL zum Laden des Songs verwendet, wenn der Server dies unterstützt. Dies kann das Laden von Songs beschleunigen, kann aber die Wiedergabestabilität beeinflussen.

### Audio-Equalizer

Konfiguriere den 10-Band-Audio-Equalizer, Presets und Vorverstärker. Mehr über die Konfiguration des Audio-Equalizers erfährst du [hier](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

### Wiedergabegeschwindigkeit

Passe die Wiedergabegeschwindigkeit des Audio-Players von **0,02× bis 3,00×** an. Tippe auf das Konfigurationssymbol oben rechts, um in den **Präzisionsmodus** für feinere Anpassungen zu wechseln.

### Tonhöhenkorrektur

Ändere die Einstellungen der Tonhöhenkorrektur mithilfe der vordefinierten Werte oder wechsle durch Tippen auf die Schaltfläche oben rechts in den **Präzisionsmodus**. Die Tonhöhenkorrektur ist mit den Wiedergabe-Engines Universell und Soundeffekte verfügbar, mit einem Bereich von **-1000 bis +1000**.

### Wiedergabe-Cache

Titel in der Audio-Player-Warteschlange werden automatisch heruntergeladen, um eine flüssige Wiedergabe zu gewährleisten. Wenn du Audio-Dateien manuell herunterlädst, kannst du dies deaktivieren, um Duplikate zu vermeiden. Du kannst hier auch die Audio-Player-Cache-Größe konfigurieren.

### Schlaf-Timer

Aktiviere einen Timer, um die Wiedergabe nach einem bestimmten Zeitraum automatisch zu stoppen. Tippe auf das Konfigurationssymbol oben rechts für den **Präzisionsmodus** mit minütlicher Granularität.

## Bibliothek

Deine Musikbibliothekseinstellungen — automatische Synchronisierung, Metadaten-Lesen, Album-Cover-Laden, Wiedergabelisten, Zuletzt gespielt und Favoriten — befinden sich hier.

### Metadatenscan

Wenn du Titel zur Bibliothek hinzufügst, beginnt der **Metadaten-Reader** zu arbeiten. Dieser Hintergrundprozess liest alle Metadaten aus deinen Titeln und organisiert sie nach Künstler, Album, Genre und Komponist. Du kannst die Geschwindigkeit des Metadaten-Lesens anpassen, um Daten schneller zu laden (auf Kosten von mehr Akku). Du kannst den Metadaten-Reader auch deaktivieren und stattdessen Dateinamen anzeigen.

Der Metadaten-Reader **aktualisiert nur Metadaten in deiner Musikbibliothek** und ändert keine Dateien in deinem Cloud-Konto oder lokalem Speicher. Um Metadaten in den Audiodateien selbst zu bearbeiten, verwende den integrierten **Tag-Editor** über die entsprechende Aktion im Optionsmenü.

Wenn **Hintergrundscan** aktiviert ist, arbeitet der Reader weiterhin im Hintergrundmodus. Wenn die App während der Audiowiedergabe zu viel Energie verbraucht, kann iOS sie anhalten.

Wenn du eine große Musiksammlung hast, führe die Metadaten-Synchronisierung auf der Desktop-Version der App durch und übertrage die synchronisierte Musikbibliothek mit **Backup & Wiederherstellen** auf iOS.

Wenn **Kodierung von Metadaten normalisieren** aktiviert ist, normalisiert die App automatisch die Kodierung der Metadaten für alle Songs. Dies behebt fehlerhafte Tag-Kodierungen (z. B. nach der Bearbeitung von Dateien auf einem Windows-PC) und verhindert das Erscheinen falscher Zeichen in den Titelinformationen.

**Metadaten neu laden** markiert jede Datei in deiner Musikbibliothek als fehlende Metadaten, was dazu führt, dass der Metadaten-Reader jeden Datensatz aktualisiert.

**Metadatenscan starten** löst den Metadaten-Reader manuell aus. Der Fortschritt wird unter der Aktion angezeigt.

### Cloud-Speicher-Scan

Die automatische Online-Musiksynchronisierung fügt Titel aus verbundenen Cloud-Diensten automatisch zur Musikbibliothek hinzu. Um sie zu aktivieren, öffne **Einstellungen → Bibliothek → Cloud-Speicher-Scan** und wähle **Cloud-Ordner** aus.

Mit dieser aktivierten Option scannt die App die ausgewählten Ordner, identifiziert unterstützte Audiodateien und fügt sie zu deiner Bibliothek hinzu. Starte oder stoppe den Scan mit der Aktion **Scan starten** / **Scan beenden**.

Online-Synchronisierung läuft nur, wenn die App im Vordergrund ist, sodass das Synchronisieren einer großen Bibliothek eine Weile dauern kann. Um die Dinge zu beschleunigen, halte Flacbox geöffnet, schließe dein Gerät an eine Stromquelle an und aktiviere **Einstellungen → Fenster → Bildschirmsperre verhindern**.

Alternativ führe Online-Synchronisierung auf der Desktop-Version der App durch und übertrage das Ergebnis mit **Backup & Wiederherstellen** auf iOS.

Mit **Scan-Intervall** kannst du auch wählen, wie oft der Scan läuft. Die Einstellung des Intervalls auf **Sofort** löst bei jedem Öffnen der App eine Synchronisierung aus.

### Lokalen Speicher scannen

Konfiguriere das Scannen des lokalen Speichers und die Offline-Musiksynchronisierung.

#### Synchronisierte Offline-Ordner

Wenn du einen Online-Ordner auf deinem Cloud-Server als offline verfügbar markierst (über **Offline-Modus aktivieren** im **Weitere Aktionen**-Menü), erscheint er hier. Der Ordnerinhalt wird in **Lokale Dateien → Offline-Ordner** heruntergeladen. Wenn sich der Online-Ordner ändert (Dateien hinzugefügt, entfernt oder aktualisiert), prüft die App auf Änderungen und aktualisiert die lokale Kopie auf deinem Gerät. Die Liste der Offline-Ordner befindet sich unter **Einstellungen → Dateimanager → Synchronisierte Offline-Ordner**.

Auf diesem Bildschirm kannst du die Offline-Ordner-Synchronisierung manuell starten, den Offline-Ordner in seinem übergeordneten Ordner anzeigen und den Offline-Modus für den Ordner deaktivieren. Das Deaktivieren des Offline-Modus entfernt alle lokalen Dateikopien von deinem Gerät.

#### Zeitintervall

Wähle, wie oft die App Offline-Ordner auf Änderungen prüft. Diese Option befindet sich unter **Einstellungen → Dateimanager → Synchronisierungsintervall für Offline-Ordner**.

#### Lokale Ordner scannen

Tippe auf **Scan starten**, um alle lokalen Ordner im **Dokumente**-Verzeichnis der App nach unterstützten Audiodateien zu scannen. Gefundene Dateien werden automatisch zur Musikbibliothek hinzugefügt. Dateien auf deinem Gerät außerhalb des Anwendungs-Documents-Verzeichnisses müssen manuell zur Musikbibliothek hinzugefügt werden, da die App aufgrund von iOS / macOS-Sicherheitsbeschränkungen nicht auf sie zugreifen kann.

**Wichtig:** Es empfiehlt sich, die Offline-Musiksynchronisierung regelmäßig zu starten, um deine Musikbibliothek mit deinen lokalen Dateien aktuell zu halten.

### Personalisierung

Konfiguriere den Musikbibliotheks-Bildschirmstil. Zwei Optionen stehen zur Verfügung: **Einfaches Menü** und **Tab-Menü**. Du kannst auch Album-Cover im Album-Detailbildschirm aktivieren oder deaktivieren.

### Album-Cover

Konfiguriere, wie die App Album-Artwork lädt und speichert.

- **Netzwerktyp** — wähle **Wi-Fi** oder **Wi-Fi & Mobilfunkdaten** für Cover-Downloads.
- **Albumcover für Online-Dateien laden** — wenn aktiviert, werden eingebettete Album-Cover für in Cloud-Speicher gespeicherte Dateien geladen. Dies kann zusätzliche Netzwerkdaten verbrauchen.
- **Im Ordner suchen** — wenn aktiviert und ein Titel kein eingebettetes Cover hat, sucht die App nach JPEG- oder PNG-Bildern im selben Ordner und verwendet sie als Album-Artwork.
- **Qualität** — wähle die Qualität der auf deinem Gerät gespeicherten Album-Cover.
- **Im Ordner anzeigen** — öffne den Ordner, in dem Album-Cover gespeichert sind.
- **Alle löschen** — löscht gespeicherte Album-Cover, um Speicherplatz freizugeben und die App zu zwingen, sie bei Bedarf neu zu laden.

### Wiedergabelisten

Aktiviere die Option, denselben Song zweimal zu einer Wiedergabeliste hinzuzufügen. Standardmäßig ist diese Option deaktiviert.

### Zuletzt gespielt

Verwalte deine zuletzt gespielten Songs-Liste.

- **Liste löschen** — löscht die gesamte Liste der zuletzt gespielten Songs.
- **Anzahl der Objekte in der Liste** — lege die Anzahl der Elemente fest, die in der Liste erscheinen.
- **Liste exportieren** — exportiere deine zuletzt gespielten Songs-Liste als M3U, CSV oder TXT. Detaillierte Anweisungen sind [hier](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/) verfügbar.

### Favoriten

Verwalte die Liste deiner Lieblingssongs.

- **Gleichzeitige Bearbeitung** — wenn aktiviert, fügt das Hinzufügen eines Songs zu Favoriten ihn sowohl in der Musikbibliothek als auch im Dateibereich gleichzeitig hinzu.
- **Liste löschen** — löscht die gesamte Liste der Lieblingssongs.
- **Liste exportieren** — wie Zuletzt gespielt, exportiere Favoriten als M3U, CSV oder TXT.

### Bibliothek löschen

Lösche die Musikbibliothek-Datenbank. Deine Musikdateien im Speicher bleiben unberührt.

## Passcode

Aktiviere den Passcode-Bildschirm, um deine App-Daten mit einem 4-stelligen numerischen Passcode zu schützen. Wenn aktiviert, wirst du bei jedem App-Start zur Eingabe des Passcodes aufgefordert. Kombiniere es mit iOS Face ID / Touch ID auf dem Gerät für zusätzlichen Schutz.

## Dateimanager

Der Dateimanager-Abschnitt steuert, wie Dateien übertragen, gespeichert und angezeigt werden.

### Netzwerktyp für Dateiübertragungen

Wähle deine Netzwerkpräferenz für das Herunterladen von Dateien auf dein Gerät.

### Limit für parallele Dateiübertragungen

Lege die Anzahl der parallelen Download-Threads fest. Eine höhere Zahl beschleunigt Downloads, verbraucht aber mehr Akku.

### Dateiübertragungs-Aufgaben

Zeigt aktuell aktive Upload- und Download-Aufgaben an.

### Hintergrundübertragungen

Erlaube Downloads, während die App im Hintergrund ist. Wenn Hintergrundübertragungen viel Energie verbrauchen, kann iOS die App anhalten.

### Heruntergeladene Dateien speichern in

Wähle das Standard-Download-Verzeichnis oder lass die App bei jedem Mal nachfragen.

### Synchronisierte Offline-Ordner

Verwalte Offline-Synchronisierung für ausgewählte Ordner. Um Offline-Synchronisierung zu aktivieren, tippe auf den Drei-Punkte-Button neben einem Ordner und wähle **Offline-Modus aktivieren**. Neue Dateien, die zum Cloud-Ordner hinzugefügt werden, werden automatisch auf dein Gerät heruntergeladen. Mehr über Offline-Modi erfährst du [hier](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Synchronisierungsintervall für Offline-Ordner

Wähle, wie oft Offline-Ordner synchronisiert werden. **Sofort** löst bei jedem Öffnen der App eine Synchronisierung aus.

### Alle Dateinamenerweiterungen anzeigen

Zeige vollständige Dateinamen einschließlich Erweiterungen im Dateimanager.

### Online-Dateien bearbeiten

Deaktiviere die Online-Dateibearbeitung, um in den Nur-Lesen-Modus für verbundene Cloud-Dienste zu wechseln und versehentliche Löschungen zu verhindern. Diese Aktion entfernt Datei-Bearbeitungsoperationen aus der Benutzeroberfläche.

### Beim Öffnen externer Dateien in dieser App

Gib an, wie die App importierte Dateien aus anderen Anwendungen behandelt.

### Speicherung von Miniaturansichten

Verwalte und lösche generierte Datei-Vorschaubilder, um Speicherplatz freizugeben.

### Temporäre Dateien

Leere den Cache-Ordner der App, um Speicherplatz zurückzugewinnen.

## Audio-Tags-Editor

Konfiguriere den integrierten Audio-Tags-Editor — praktisch für die Massenkorrektur von Künstler / Album / Jahr / Genre / Albumcover-Problemen in Cloud- und lokalen Dateien.

### Album-Cover Skalierung

Wähle die Skalierungsmethode, die verwendet wird, wenn ein Album-Cover in Audio-Tags gespeichert wird.

### Online-Dateien aktualisieren

Wenn aktiviert, aktualisiert die App automatisch die Metadaten einer Datei auf dem Cloud-Server, nachdem du sie bearbeitet hast.

### Online-Dateien bearbeiten

Wähle, ob die App die heruntergeladene Kopie nach Abschluss der Bearbeitung einer Online-Datei auf einem Cloud-Server löschen soll: **Heruntergeladene Datei immer löschen** oder **Heruntergeladene Datei nicht löschen**.

### Schaltflächen auf dem Hauptbildschirm

Wähle, welche Schaltflächen auf dem Hauptbildschirm des Audio-Tags-Editors sichtbar sind.

Für tiefgreifenderes Batch-Editing über viele Dateien auf einmal installiere unsere Begleit-App **Evertag**.

## Widgets

Aktiviere Widgets, damit die App Widget-Daten während der Wiedergabe aktualisiert. Widget-Aktualisierungen benötigen zusätzliche Energie, daher ist der Schalter standardmäßig deaktiviert — aktiviere ihn nur, wenn du tatsächlich Widgets auf deinem Home Screen oder Sperrbildschirm verwendest.

Du kannst Flacbox-Widgets hinzufügen, indem du deinen Home Screen oder Sperrbildschirm lange drückst, auf **+** tippst, **Flacbox** suchst und eine Widget-Größe auswählst. Widgets zeigen das aktuelle Artwork, den Titel und den Künstler und führen direkt zum Vollbild-Player. Widgets funktionieren auch auf macOS im Benachrichtigungscenter.

## CarPlay

Ändere hier CarPlay-Einstellungen. Dieses Menü ist auch innerhalb der CarPlay-Oberfläche verfügbar, sodass du das Erlebnis während der Fahrt anpassen kannst.

### Sortieren

Konfiguriere Sortieroptionen für alle CarPlay-Bildschirme.

### Objekte pro Seite

Wähle, ob die App auf dem CarPlay-Bildschirm Seitennummerierung verwendet. Seitennummerierung hält Menüs bei großen Bibliotheken reaktionsfähig.

### Farbschema

Wähle das Farbschema für den CarPlay-Startbildschirm.

### Bilder anzeigen

Deaktiviere Bilder auf dem CarPlay-Bildschirm, um die Ladegeschwindigkeit zu optimieren und den Speicherverbrauch bei großen Bibliotheken zu reduzieren.

## Wi-Fi Drive

Aktiviere **Wi-Fi Drive**, um Dateien von einem Computer über einen Desktop-Webbrowser, Finder oder File Explorer auf dein Gerät zu übertragen. Detaillierte Anweisungen zur Verwendung von Wi-Fi Drive sind [hier](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive) verfügbar.

## Personalisierung

Passe die Benutzeroberfläche an deine Vorlieben an.

### Farbschema

Wähle das Benutzeroberflächen-Theme und aktiviere den Dunkelmodus. Wenn **Automatisch** ausgewählt ist, folgt die App den geräteweiten Darstellungseinstellungen.

### Hintergrundstil

Ändere den Hintergrundstil der App. Aktuell ist die einzige Option **Verschwommenes Album-Cover**, das das Artwork des aktuell abgespielten Titels als verschwommenen App-Hintergrund verwendet.

### Erscheinungsbild der Listenelemente

Stimme ab, wie Elemente in Listen angezeigt werden. Nützlich auf kleinen Bildschirmen — du kannst die App die Zeilenhöhe automatisch basierend auf dem Inhalt anpassen lassen oder kleinere Symbole in Listenzellen anzeigen, um dem Text mehr Platz zu geben.

### Objekte pro Seite

Standardmäßig verwendet die App Seitennummerierung, um das Laden von Inhalten zu beschleunigen. Du kannst die Seitennummerierung deaktivieren, um alles auf einmal zu laden.

### Lokale Dateien Bildschirmstil

Ändere den Präsentationsstil des **Lokale Dateien**-Bereichs.

### Stil der Bibliotheksansicht

Passe das Aussehen des **Bibliothek**-Bildschirms an. Diese Option befindet sich unter **Einstellungen → Bibliothek → Personalisierung**.

### Bildschirmstil des Audioplayers

Konfiguriere das Aussehen des **Audioplayer**-Bildschirms. Diese Option befindet sich unter **Einstellungen → Audioplayer → Personalisierung**.

### Kontextmenü-Stil

Wähle den Stil des Kontextmenüs, das angezeigt wird, wenn du auf die **Weitere Aktionen**-Schaltfläche tippst.

## Fenster

Konfiguriere fensterbezogene Einstellungen.

### Neues Fenster

Öffne ein zusätzliches App-Fenster, um mit mehreren Ansichten nebeneinander zu arbeiten (verfügbar auf Geräten, die mehrere Fenster unterstützen).

### Bildschirmsperre verhindern

Wähle, ob der Bildschirm aktiv bleiben soll, während du die App verwendest. Nützlich beim Scannen großer Bibliotheken oder bei längeren Tag-Bearbeitungsarbeiten.

## Barrierefreiheit

Aktiviere **Textmodus**, um alle Bilder in der Benutzeroberfläche auszublenden. Der Textmodus wird automatisch aktiviert, wenn VoiceOver aktiv ist, und ist auch für sehr kleine oder textbasierte Setups nützlich.

## Sprache

Ändere die App-Sprache und überschreibe den Systemstandard. Die Änderung wird wirksam, nachdem du Flacbox vollständig beendet und neu geöffnet hast. Derzeit unterstützte Lokalisierungen sind: Afrikaans, Akan, Albanisch, Amharisch, Arabisch, Armenisch, Assamesisch, Aymara, Aserbaidschanisch, Bambara, Bangla, Baskisch, Weißrussisch, Bosnisch, Bulgarisch, Birmanisch, Katalanisch, Cebuano, Chinesisch (Vereinfacht), Chinesisch (Traditionell), Korsisch, Kroatisch, Tschechisch, Dänisch, Dhivehi, Dogri, Niederländisch, Englisch, Esperanto, Estnisch, Ewe, Filipino, Finnisch, Französisch, Galizisch, Ganda, Georgisch, Deutsch, Griechisch, Guaraní, Gujarati, Haitianisches Kreol, Hausa, Hawaiisch, Hebräisch, Hindi, Hmong, Ungarisch, Isländisch, Igbo, Iloko, Indonesisch, Irisch, Italienisch, Japanisch, Javanisch, Kannada, Kasachisch, Khmer, Kinyarwanda, Koreanisch, Krio, Kurdisch, Kurdisch Sorani, Kirgisisch, Laotisch, Latein, Lettisch, Lingala, Litauisch, Luxemburgisch, Mazedonisch, Maithili, Malagasy, Malaiisch, Malayalam, Maltesisch, Māori, Marathi, Mizo, Mongolisch, Nepali, Nord-Sotho, Norwegisch Bokmål, Nyanja, Odia, Oromo, Paschto, Persisch, Polnisch, Portugiesisch, Punjabi, Rumänisch, Russisch, Samoanisch, Sanskrit, Schottisch-Gälisch, Serbisch, Shona, Sindhi, Singhalesisch, Slowakisch, Slowenisch, Somali, Süd-Sotho, Spanisch, Sundanesisch, Suaheli, Schwedisch, Tadschikisch, Tamil, Tatarisch, Telugu, Thai, Tsonga, Türkisch, Turkmenisch, Ukrainisch, Urdu, Uigurisch, Usbekisch, Vietnamesisch, Walisisch, Xhosa, Jiddisch, Yoruba, Zulu.

## Sichern und Wiederherstellen

Verwende diese Funktion, um alle deine App-Daten zu sichern oder auf ein anderes Gerät zu migrieren. Du kannst wählen, was enthalten sein soll:

- **Datenbank** — alle deine Titel in der Musikbibliothek, einschließlich Wiedergabelisten. Offline-Titel sind nicht enthalten, um die Sicherungsdateigröße überschaubar zu halten.
- **Album-Cover** — alle deine gespeicherten Album-Cover.
- **Einstellungen** — alle deine App-Einstellungen.

Tippe auf **Anwendungsdaten sichern**, um die Sicherung zu starten. App-Daten werden in eine einzelne Datei geschrieben, die du später verwenden kannst, um den App-Zustand auf einem neuen Gerät oder nach einer Neuinstallation wiederherzustellen.

Um App-Daten auf einem neuen Gerät wiederherzustellen, verschiebe die Sicherungsdatei mit einem verbundenen Cloud-Dienst oder iCloud auf das neue Gerät und öffne sie auf dem neuen Gerät.

Detaillierte Schritt-für-Schritt-Anweisungen: [Wie du deine Musikbibliothek zwischen Geräten überträgst: Schritt-für-Schritt-Anleitung](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide).

## Benutzerhandbuch

Greife auf den App-Leitfaden zu, um Hilfe und Anleitung zur effektiven Nutzung der App zu erhalten.

## Häufig gestellte Fragen

Finde Antworten auf häufige Fragen im FAQ-Bereich.

## Feedback senden

Hast du Feedback oder benötigst Hilfe? Sende dein Feedback direkt aus der App an unser Support-Team.

## Diese App teilen

Teile die App mit deinen Freunden, um die Wort zu verbreiten.

## Weitere Apps erhalten

Erkunde andere Apps von Everappz.

## Nutzungsbedingungen

Erläutert die Nutzungsbedingungen für die Verwendung der App. Bitte lies sie vor der Nutzung der App.

## Datenschutzrichtlinie

Besuche die Datenschutzrichtlinien-Seite, um unsere Datenverarbeitungspraktiken zu verstehen. Bitte lies sie vor der Nutzung der App.

## Analysen und Datenerfassung

Prüfe, welche Dienste für Analysen und Datenerfassung aktiviert sind, und deaktiviere alle, die du nicht möchtest.

## Rechtliche Hinweise

Enthält Informationen zu jeder in der App verwendeten Bibliothek sowie die App-Versionsnummer und Build-Informationen.
