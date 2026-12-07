---
title: "Musikbibliothek"
date: 2020-02-01
description: "Erfahre, wie du deine Musikbibliothek in Flacbox auf iPhone, iPad und Mac aufbaust, organisierst und synchronisierst. Füge Titel manuell hinzu oder synchronisiere sie aus Cloud-Diensten, verwalte Metadaten, Albumcover, Wiedergabelisten, Favoriten, Zuletzt verwendet und Lesezeichen. Inklusive Hi-Res-Audio-Unterstützung, MusicBrainz-Tag-Editor, Online- und Offline-Synchronisation sowie Personalisierungsoptionen."
keywords: [
  "Flacbox Musikbibliothek", "Musik aus Cloud synchronisieren", "Musikmetadaten organisieren",
  "Audio-Tags bearbeiten Flacbox", "Offline-Musik synchronisieren", "lokale Musik importieren",
  "Flacbox Playlist-Verwaltung", "Album-Cover-Suche Flacbox",
  "iPhone Musikmetadaten", "Flacbox App-Anleitung",
  "Flacbox MusicBrainz", "Flacbox Tags normalisieren",
  "Flacbox Hi-Res Musikbibliothek", "Flacbox FFmpeg Bibliothek",
  "Flacbox Solo-Alben", "Flacbox Komponistenansicht"
]
tags: ["musik", "anleitung", "flacbox", "bibliothek"]
readingTime: 11
---


Das Verwalten deiner Musikbibliothek ist mit Flacbox ein Kinderspiel: Du organisierst mühelos alle deine Titel (lokale FLAC-, ALAC-, DSD-, MP3-, M4A-, OGG-, WMA-, APE-Dateien und Dutzende anderer Formate) in einer einzigen, durchsuchbaren Sammlung. Du hast zwei Möglichkeiten, deine Musikbibliothek aufzubauen: manuelles Hinzufügen (du wählst genau aus, was hinzugefügt wird) oder automatische Synchronisation (Flacbox durchsucht festgelegte Cloud-Ordner und fügt neue Dateien automatisch hinzu, sobald sie erscheinen).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Musikbibliothek Albenansicht" image="/docs/guide/flacbox/img/media-library-albums.webp" >}}
{{< /cards >}}

## Manuelle Hinzufügung

Um Titel manuell hinzuzufügen, tippe oben links auf das Symbol **Musik hinzufügen** und wähle Ordner oder Dateien aus einem verbundenen Cloud-Speicherdienst oder Dateien auf deinem Gerät aus. Wenn du Titel zur Bibliothek hinzufügst, werden nur Links zu diesen Titeln erstellt. Die eigentlichen Dateien bleiben an ihren ursprünglichen Speicherorten, um wertvollen Speicherplatz zu sparen. Wenn du Titel offline verfügbar machen möchtest, kannst du die Aktion Herunterladen im Optionsmenü verwenden oder den Offline-Modus für Wiedergabelisten und Titelsammlungen aktivieren.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Songs zur Musikbibliothek hinzufügen" image="/docs/guide/flacbox/img/library-add-songs.webp" >}}
{{< /cards >}}

In der Mac-Version kannst du Dateien auch per Drag-and-Drop in die Bibliothek ziehen, auf iPhone und iPad verwendest du **Dateien öffnen...** / **Ordner öffnen...** aus der Systemdateiauswahl.

## Wiedergabe fortsetzen

Stelle die Audio-Player-Warteschlange ab der zuletzt gespeicherten Position wieder her, wenn diese Funktion in den Anwendungseinstellungen aktiviert ist. Aktiviere für das beste Erlebnis sowohl **Warteschlange speichern** als auch **Wiedergabeposition speichern** unter Einstellungen → Audioplayer → Allgemein. Danach erscheint oben auf jedem Ordner-, Album-, Künstler-, Genre- und Wiedergabelisten-Bildschirm eine Schaltfläche **Wiedergabe fortsetzen**. Tippe darauf, um direkt zum genauen Titel und zur Position zurückzukehren, an der du zuletzt aufgehört hast.

## Speicherorte

Alle Titel in deiner Bibliothek sind übersichtlich nach Quelltyp und Musik-Tags gruppiert. Du kannst Songs nach Speicherort filtern, indem du oben rechts auf die Schaltfläche **Weitere Aktionen** tippst und **Filtern** auswählst.

### Online-Dateien

Dieser Bereich zeigt Musik aus deinen verbundenen Cloud-Speicherdiensten. Die Titel hier werden bei Bedarf gestreamt; nichts belegt lokalen Speicher, bis du sie ausdrücklich herunterlädst oder den Offline-Modus aktivierst.

### Dateien in dieser Anwendung

Hier findest du Musik aus deinen lokalen Dateien, die für die Offline-Wiedergabe verfügbar ist. Dazu gehören Dateien im Dokumente-Verzeichnis der App, also alles, was du heruntergeladen, über Wi-Fi Drive übertragen oder über die Finder-Dateifreigabe importiert hast.

### Dateien auf diesem iPhone / iPad / Mac

Diese Kategorie umfasst Musik, die von deinem Gerät in die Anwendung importiert wurde, hinzugefügt über den Systemdialog **Dateien öffnen...**. Die Originaldateien bleiben an ihrem ursprünglichen Speicherort; Flacbox speichert nur einen Link zu ihnen.

## Kategorien

Wenn du Titel zu deiner Musikbibliothek hinzufügst, liest die App automatisch deren Audio-Tags und organisiert sie in Kategorien wie Lieder, Nicht abgespielte Lieder, Alben, Albumkünstler, Künstler, Genres und Komponisten.

## Tag-Gruppierung

Diese Kategorien helfen dir, deine Titel nach Musik-Tags zu organisieren. Wenn du Titel zur Musikbibliothek hinzufügst, liest die App deren Metadaten und gruppiert sie nach diesen Kategorien. Wenn du nicht alle deine Alben siehst, stelle sicher, dass die App jeden Titel gescannt hat. Den Scanfortschritt kannst du unter Einstellungen → Bibliothek → Metadatenscan → In Bibliothek verarbeitete Dateien überprüfen. Für lokale Dateien kannst du Offline-Ordner auch erneut scannen unter Einstellungen → Bibliothek → Lokalen Speicher scannen → Lokale Ordner scannen → Scan starten. Nachdem der Metadaten-Reader alle Vorgänge abgeschlossen hat, siehst du die folgenden Kategorien in deiner Musikbibliothek:

- **Lieder** — alle Songs, gruppiert nach dem TRACK_TITLE-Tag. Die Sortierreihenfolge kannst du über das Menü Weitere Aktionen oben rechts prüfen.
- **Nicht abgespielte Lieder** — alle Songs, die noch nie abgespielt wurden.
- **Alben** — Songs, gruppiert nach dem ALBUM_NAME-Tag, wobei Künstler-, Albumkünstler- und Komponisten-Tags ignoriert werden. Wenn du mehrere Alben mit demselben Namen, aber verschiedenen Künstlern hast, verwende die unten beschriebene Sortierung Exklusive Alben.
- **Albumkünstler** — Songs, gruppiert nur nach dem ALBUM_ARTIST_TAG. Nützlich, um Compilations und Kollaborationen sauber von Soloarbeiten zu trennen.
- **Künstler** — Songs, gruppiert nur nach dem ARTIST_TAG.
- **Genres** — Songs, gruppiert nach dem GENRE-Tag.
- **Komponisten** — Songs, gruppiert nach dem COMPOSER-Tag. Unverzichtbar für Klassik-Bibliotheken, in denen der Komponist die wichtigste Navigationsachse ist.

## Favoriten

Du kannst Songs auf dem Audio-Player-Bildschirm oder über das Optionsmenü als Favoriten markieren. Favoriten erscheinen in einem eigenen Bereich, sodass du sie mit einem Tippen findest.

## Zuletzt verwendet

Dieser Bereich zeigt alle zuletzt gespielten Titel an. Unter Einstellungen → Bibliothek → Zuletzt verwendet → Anzahl der Objekte in der Liste kannst du festlegen, wie viele Elemente die Liste behält, und die Liste nach M3U / CSV / TXT exportieren, um deinen Hörverlauf zu sichern.

## Lesezeichen

Du kannst Audio-Lesezeichen erstellen, während ein Song abgespielt wird, und sie auf diesem Bildschirm verwalten, perfekt für Hörbücher, lange Mixes, Vorlesungen oder einfach, um den Refrain eines Lieblingssongs zu markieren. Detaillierte Anweisungen zur Arbeit mit Audio-Lesezeichen findest du [hier](/docs/guide/evermusic/evermusic-guide-music-library).

## Obere Symbolleiste

Die obere Symbolleiste befindet sich direkt unter der Navigationsleiste und bietet mehrere praktische Aktionen: Suchen, Alle wiedergeben, Alle zufällig wiedergeben und Wiedergabe fortsetzen. Du kannst diese Symbolleiste mit einer einfachen Wischgeste nach unten ein- oder ausblenden.

## Suche

Mit der Suchfunktion findest du einen bestimmten Titel, Künstler, ein Album oder Genre in deiner Musikbibliothek. Auf dem Suchbildschirm stehen dir die Aktionen Sortieren, Filtern und Raster- / Listenansicht zur Verfügung. Die Suche läuft lokal in der Datenbank der Musikbibliothek, funktioniert also komplett offline und liefert Ergebnisse, während du tippst.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Musikbibliothek Suche" image="/docs/guide/flacbox/img/media-library-search.webp" >}}
{{< /cards >}}

## Optionsmenü

Jeder Song in deiner Musikbibliothek hat ein Menü mit weiteren Aktionen, das du über die Drei-Punkte-Schaltfläche neben dem Songtitel öffnest. Die Aktionen unterscheiden sich je nachdem, ob es sich um einen einzelnen Song oder um eine Sammlung handelt.

### Für einzelne Songs

- **Als Nächstes wiedergeben** — fügt den Song oben in die Player-Warteschlange ein.
- **Später wiedergeben** — hängt den Song unten an die Player-Warteschlange an.
- **Zur Wiedergabeliste hinzufügen** — fügt den Song einer Wiedergabeliste hinzu.
- **Zu Favoriten hinzufügen** — markiert den Song als Favorit für den schnellen Zugriff.
- **Herunterladen** — speichert den Song in lokalen Dateien. Er erscheint im Tab **Lokale Dateien** und im Abschnitt **Dateien in dieser Anwendung**.
- **Audio-Tags bearbeiten** — öffnet den integrierten Audio-Tag-Editor, um fehlende Metadaten zu ergänzen; beachte, dass dabei der Song in deinem Speicher geändert wird.
- **Im Ordner anzeigen** — zeigt den Ordner, in dem die Audiodatei gespeichert ist.
- **Im Finder anzeigen** — zeigt bei Dateien, die von deinem Mac importiert wurden, den Ordner, in dem sich die Audiodatei auf deinem Mac befindet.
- **Öffnen in** — exportiert die Audiodatei in eine andere App.
- **Aus Cloud-Speicher löschen** — entfernt die Datei sowohl aus der Musikbibliothek als auch aus dem Cloud-Speicher. **Diese Aktion ist irreversibel.**
- **Aus Bibliothek löschen** — löscht den Song aus deiner Musikbibliothek, die Datei bleibt aber im Speicher. Wenn die automatische Synchronisation aktiviert ist und die Datei im Remote-Speicher existiert, erscheint sie nach einer Synchronisation wieder in deiner Bibliothek.

### Für Song-Sammlungen

Für Song-Sammlungen wie Alben, Künstler, Genres oder Komponisten umfasst das Optionsmenü die folgenden Aktionen.

- **Alle wiedergeben** — ersetzt die Player-Warteschlange durch Songs aus der ausgewählten Sammlung.
- **Als Nächstes wiedergeben** — fügt die Songs dieser Sammlung oben in die Player-Warteschlange ein.
- **Später wiedergeben** — hängt die Songs dieser Sammlung unten an die Player-Warteschlange an.
- **Zur Wiedergabeliste hinzufügen** — fügt Songs aus dieser Sammlung einer Wiedergabeliste hinzu, mit der Option, eine neue zu erstellen.
- **Offline-Modus aktivieren** — lädt Songs aus dieser Sammlung in lokale Dateien herunter. Die Dateien erscheinen im Tab **Lokale Dateien** und im Abschnitt **Dateien in dieser Anwendung**. Wenn auf dem Server neue Elemente zur Sammlung hinzukommen, werden sie automatisch heruntergeladen.
- **Bild bearbeiten** — ändere das Albumcover der Song-Sammlung.
- **Zum Archiv hinzufügen** — bündle die gesamte Sammlung in eine einzige ZIP-Datei für einfache Sicherung oder Übertragung (Premium-Funktion).
- **Liste exportieren** — exportiere die Sammlung nach M3U, CSV oder TXT zur Verwendung in anderen Playern oder zur Archivierung.
- **Aus Bibliothek löschen** — entfernt die Song-Sammlung aus deiner Musikbibliothek. Diese Aktion löscht die eigentlichen Dateien nicht aus dem Speicher. Wenn die automatische Synchronisation aktiviert ist und die Dateien im Remote-Speicher existieren, erscheinen sie nach einer Synchronisation wieder in deiner Bibliothek.

## Auswahlmodus

Du kannst den Auswahlmodus über die Schaltfläche Weitere Aktionen oben rechts aktivieren. In diesem Modus kannst du mehrere Titel gleichzeitig auswählen und Stapelaktionen ausführen: zur Wiedergabeliste hinzufügen, als Favorit markieren, aus der Bibliothek löschen, herunterladen und mehr.

## Album-Detail

Wenn du die Bereiche Künstler, Albumkünstler oder Komponisten öffnest, siehst du einen Umschalter für Lieder / Alle Alben / Exklusive Alben / Solo-Alben.

- **Lieder** — zeigt alle Songs, bei denen dieser Künstler / Albumkünstler / Komponist in den Audio-Tags erscheint.
- **Alle Alben** — zeigt Compilation-Alben und alle Alben, in denen der Künstler überhaupt vorkommt.
- **Exklusive Alben** — zeigt Alben, bei denen der angegebene Künstler der einzige Künstler mit diesem Albumnamen ist.
- **Solo-Alben** — zeigt Alben, in denen nur die Titel des angegebenen Künstlers erscheinen, auch wenn andere Künstler Alben mit demselben Namen haben.

Das ist besonders nützlich, um unübersichtliche „Various Artists“-Compilations in großen Bibliotheken aufzuräumen.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Album-Detail-Bildschirm" image="/docs/guide/flacbox/img/media-library-album-details-screen.webp" >}}
{{< /cards >}}

## Einstellungen

Tippe auf Weitere Aktionen → Einstellungen, um deine Musikbibliotheks-Einstellungen zu konfigurieren.

### Metadatenscan

Wenn du Titel zur Bibliothek hinzufügst, beginnt der Metadaten-Reader mit der Arbeit. Dieser Hintergrundprozess liest alle Metadaten deiner Titel und organisiert sie nach Künstler, Album, Genre und Komponist. Du kannst die Geschwindigkeit des Metadaten-Lesens erhöhen, um Daten schneller zu laden; beachte aber, dass schnelleres Lesen mehr Energie verbraucht. Du kannst den Metadaten-Reader auch ganz deaktivieren und statt der Tag-Informationen Dateinamen anzeigen.

Wichtig: Der Metadaten-Reader aktualisiert nur die Metadaten in deiner Musikbibliothek und ändert keine Dateien in deinem Cloud-Konto oder lokalen Speicher. Wenn du Metadaten von Audiodateien bearbeiten möchtest, verwende dafür den integrierten Tag-Editor, den du über die entsprechende Aktion im Optionsmenü öffnest.

### Verfügbare Modi für den Metadaten-Reader

- **Deaktiviert** — der Metadaten-Reader ist ausgeschaltet und statt der Audio-Tag-Daten werden Dateinamen angezeigt.
- **Aktuelles Lied** — die Anwendung liest Metadaten nur für den aktuell abgespielten Song. Verwende diese Option bei einer langsamen Netzwerkverbindung, damit der Metadaten-Reader nicht viele Anfragen an den Cloud-Server sendet, was zu Wiedergabeunterbrechungen führen kann.
- **Warteschlange** — die App liest Metadaten für alle Songs in der Audio-Player-Warteschlange.
- **Bibliothek** — die App liest Metadaten für alle Songs in der Musikbibliothek.

Wenn der Schalter **Hintergrundscan** eingeschaltet ist, arbeitet der Metadaten-Reader im Hintergrundmodus weiter. Beachte: Wenn die App während der Audiowiedergabe viel Energie verbraucht, kann iOS sie anhalten.

Wenn du eine große Musiksammlung hast, empfiehlt es sich daher, die Desktop-Version der App für die Metadaten-Synchronisation zu verwenden. Anschließend kannst du die Funktion Sichern und Wiederherstellen in den App-Einstellungen nutzen, um die synchronisierte Bibliothek vom Desktop auf dein Mobilgerät zu übertragen.

Wenn die Option **Kodierung von Metadaten normalisieren** aktiviert ist, normalisiert die App automatisch die Metadaten-Kodierung für alle Songs in der Musikbibliothek. Dadurch werden Probleme mit fehlerhafter Audio-Tag-Kodierung behoben (etwa nach dem Bearbeiten von Dateien auf einem Windows-PC), und es werden keine falschen Zeichen in den Titelinformationen angezeigt.

Die Aktion **Metadaten neu laden** markiert jede Datei in deiner Musikbibliothek als Datei mit fehlenden Metadaten, sodass der Metadaten-Reader jeden Eintrag aktualisiert.

Tippe auf **Metadatenscan starten**, um den Reader manuell zu starten. Der Fortschritt wird darunter angezeigt.

### Cloud-Speicher-Scan

Mit der automatischen Online-Musik-Synchronisation kannst du Titel aus verbundenen Cloud-Diensten automatisch zur Musikbibliothek hinzufügen. Um diese Funktion zu aktivieren, gehe zu Einstellungen → Bibliothek → Cloud-Speicher-Scan und wähle **Cloud-Ordner**.

Wenn diese Option aktiviert ist, durchsucht die Anwendung alle ausgewählten Ordner, erkennt unterstützte Audiodateien und fügt sie nahtlos in deine Bibliothek ein. Du kannst den Scan mit **Scan starten** oder **Scan beenden** starten oder stoppen.

Die Online-Musik-Synchronisation läuft nur, wenn die App im Vordergrund ist, daher kann das Synchronisieren einer großen Bibliothek einige Zeit dauern. Um den Vorgang zu beschleunigen, lass die App geöffnet, schließe dein Gerät an eine Stromquelle an und aktiviere Fenster → Bildschirmsperre verhindern in den Anwendungseinstellungen.

Alternativ kannst du die Online-Musik-Synchronisation in der Desktop-Version der App durchführen und die Musikbibliothek mit der Funktion Sichern und Wiederherstellen auf die iOS-Version übertragen.

Mit **Scan-Intervall** kannst du außerdem festlegen, wie oft deine Cloud-Ordner gescannt werden sollen. Wenn du das Intervall auf Sofort setzt, startet die Online-Synchronisation bei jedem Öffnen der Anwendung.

### Offline-Synchronisation

Synchronisierte Offline-Ordner werden unter Einstellungen → Dateimanager konfiguriert, lokale Ordner werden unter Einstellungen → Bibliothek → Lokalen Speicher scannen gescannt.

#### Synchronisierte Offline-Ordner

Wenn du einen Cloud-Ordner (über das Menü Weitere Aktionen) offline verfügbar machst, erscheint er im Bereich Lokale Dateien → Offline-Ordner. Die App lädt seinen Inhalt auf dein Gerät herunter. Wenn du den Ordner in der Cloud änderst, etwa Dateien hinzufügst, entfernst oder aktualisierst, erkennt die App diese Änderungen und aktualisiert die lokale Kopie automatisch.

Auf diesem Bildschirm kannst du die Synchronisation von Offline-Ordnern manuell starten, den Offline-Ordner in seinem übergeordneten Ordner anzeigen und den Offline-Modus für den Ordner deaktivieren. Wenn du den Offline-Modus deaktivierst, werden alle lokalen Kopien der Dateien von deinem Gerät entfernt.

#### Synchronisierungsintervall für Offline-Ordner

Du kannst das Zeitintervall festlegen, in dem die App Offline-Ordner auf Änderungen prüfen soll.

#### Lokale Ordner scannen

Tippe auf **Scan starten**, um alle lokalen Ordner im Dokumente-Verzeichnis der Anwendung nach unterstützten Audiodateien zu durchsuchen. Alle diese lokalen Dateien werden nahtlos zu deiner Musikbibliothek hinzugefügt. Lokale Dateien, die sich auf deinem Gerät, aber außerhalb dieser Anwendung befinden, musst du manuell zur Musikbibliothek hinzufügen, da die App aufgrund der Sicherheitsbeschränkungen von iOS / macOS keinen Zugriff auf Dateien außerhalb ihres Dokumente-Verzeichnisses hat.

#### Wichtig

Es empfiehlt sich, die Offline-Musik-Synchronisation regelmäßig zu starten, damit deine Musikbibliothek mit deinen lokalen Dateien auf dem neuesten Stand bleibt.

### Personalisierung

In diesem Abschnitt kannst du den Bildschirmstil der Musikbibliothek nach deinen Wünschen konfigurieren. Zwei Optionen sind verfügbar: Einfaches Menü und Tab-Menü. Außerdem kannst du die Anzeige von Albumcovern auf den Album-Detail-Bildschirmen ein- oder ausschalten.

### Album-Cover

Hier konfigurierst du, wie die Anwendung Albumcover lädt und speichert.

- **Netzwerktyp** — wähle Wi-Fi oder Wi-Fi & Mobilfunkdaten für Cover-Downloads.
- **Albumcover für Online-Dateien laden** — wenn aktiviert, werden eingebettete Albumcover für Dateien im Cloud-Speicher geladen. Das kann zusätzliches Datenvolumen verbrauchen.
- **Im Ordner suchen** — wenn aktiviert und ein Titel kein eingebettetes Cover hat, sucht die App im selben Ordner nach JPEG- oder PNG-Bildern und verwendet sie als Albumcover.
- **Qualität** — wähle die Qualität der auf deinem Gerät gespeicherten Albumcover.
- **Im Ordner anzeigen** — öffne den Ordner, in dem Albumcover zwischengespeichert werden, um sie zu verwalten oder zu sichern.
- **Alle löschen** — lösche zwischengespeicherte Albumcover, um Speicherplatz freizugeben und die App zu zwingen, sie bei Bedarf neu zu laden.

Standardmäßig prüft die App deine Titel auf eingebettete Albumcover und zeigt sie an, falls vorhanden. Gibt es keine eingebetteten Albumcover und ist die Option **Im Ordner suchen** aktiviert, sucht die App im übergeordneten Ordner nach JPEG- oder PNG-Bildern und verwendet sie als Albumcover für alle Titel in diesem Ordner.

### Playlists

Du kannst die Option aktivieren, denselben Song zweimal zu einer Wiedergabeliste hinzuzufügen. Standardmäßig ist diese Option deaktiviert.

### Zuletzt verwendet

Hier kannst du deine Liste der zuletzt gespielten Songs verwalten.

- **Liste löschen** — lösche die gesamte Liste der zuletzt gespielten Songs.
- **Anzahl der Objekte in der Liste** — lege die Anzahl der Elemente fest, die in der Liste angezeigt werden.
- **Liste exportieren** — exportiere deine Liste der zuletzt gespielten Songs nach M3U, CSV oder TXT. Detaillierte Anweisungen findest du [hier](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Favoriten

Hier kannst du die Liste deiner Lieblingssongs verwalten.

- **Gleichzeitige Bearbeitung** — wenn aktiviert, wird ein Song, den du zu den Favoriten hinzufügst, gleichzeitig in der Musikbibliothek und im Dateibereich hinzugefügt.
- **Liste löschen** — lösche die gesamte Liste der Lieblingssongs.
- **Liste exportieren** — exportiere die Favoritenliste wie bei Zuletzt verwendet nach M3U, CSV oder TXT.

### Bibliothek löschen

Diese Aktion löscht die Datenbank der Musikbibliothek, lässt deine Musikdateien im Speicher aber unberührt.

### Objekte pro Seite

Standardmäßig verwendet die Anwendung Paginierung, um die Ladezeit von Inhalten zu verkürzen und große Bibliotheken reaktionsschnell zu halten. Du kannst diese Option jedoch deaktivieren und die Anwendung alle verfügbaren Daten auf einmal laden lassen. Öffne dazu die Anwendungseinstellungen, scrolle zu Personalisierung → Objekte pro Seite und wähle Alle Objekte.
