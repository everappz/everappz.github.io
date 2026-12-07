---
title: "Tag-Editor"
date: 2020-02-01
description: "Erfahre, wie du den Evertag Tag-Editor verwendest, um Musik-Metadaten zu aktualisieren, Albumcover zu bearbeiten, mehrere Dateien gleichzeitig zu bearbeiten und Tags von MusicBrainz zu verwalten. Ideal für die Organisation deiner Musikbibliothek auf iOS und Mac."
keywords: [
  "Evertag Tag-Editor", "Audio-Metadaten-Editor", "Musik-Tag-Editor",
  "Audio-Tags iPhone bearbeiten", "Albumcover-Editor", "Audio-Tags stapelweise bearbeiten",
  "MusicBrainz Metadaten", "Musikorganisations-App", "Evertag Anleitung", "ID3 Tag-Editor"
]
tags: ["anleitung", "evertag", "tag-editor"]
readingTime: 5
---


Der **Tag-Editor** ist der Hauptbildschirm der Evertag-App, auf dem du Audio-Datei-Metadaten anzeigen und bearbeiten kannst. Auf dem iPhone ist es der Tab **Editor**. Öffne diesen Bildschirm, indem du eine Datei aus dem Tab **Dateien** oder einem verbundenen **Cloud-Speicher**-Konto antippst.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evertag Tag Editor Screen" image="/docs/guide/evertag/img/tag-editor.webp" >}}
{{< /cards >}}

## Bearbeitungsmodi

Evertag bietet zwei Bearbeitungsmodi:

- **Einzeldatei-Modus**
  - Navigiere zwischen Dateien, indem du auf dem Artwork-Karussell nach links oder rechts wischst.

- **Batch-Modus**
  - Bearbeite mehrere Dateien gleichzeitig und wende gemeinsame Metadaten an.
  - Zum Aktivieren: Scrolle nach unten und tippe auf **Dateien gleichzeitig bearbeiten**.

## Einzeldatei-Modus

Standardmäßig öffnet die App den Tag-Editor im Einzeldatei-Modus mit nur den Hauptbearbeitungsoptionen. In diesem Modus kannst du die gängigsten Metadatenfelder bearbeiten, wie z. B.:

**Titel, Untertitel, Albumkünstler, Album, Künstler, Komponist, Interpret, Genre, Kommentar, Beats per Minute, Podcast, Kompilation, CD-Nummer, Tracknummer, Track-Gesamtzahl, Bewertung, Jahr**

Um auf alle verfügbaren Tags zuzugreifen, scrolle zum Ende des Bildschirms und tippe auf die Option **Erweiterte Tags anzeigen**. Dadurch wechselt der Editor in den erweiterten Modus, in dem du über **120 Metadatenfelder** bearbeiten kannst, darunter **MusicBrainz-Tags**, **Liedtexte**, **Jugendschutz-Bewertungen**, Replay-Gain-Werte, Sortierreihenfolgen, Podcast-Metadaten und mehr. Verwende **Einstellungen → Audio-Tags-Editor → Schaltflächen auf dem Hauptbildschirm**, um «Erweiterte Tags anzeigen» dauerhaft einzuschalten, damit es immer aktiviert ist.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Bottom Actions Panel" image="/docs/guide/evertag/img/tag-editor-bottom-actions.webp" >}}
{{< /cards >}}

## Batch-Modus

Du kannst die Stapelbearbeitung auf zwei Arten aufrufen:

1. **Vom Dateimanager aus**
   - Tippe auf **Weitere Aktionen** (•••) oben rechts.
   - Tippe auf **Auswählen**, wähle mehrere Dateien aus und tippe dann auf **Audio-Tags bearbeiten**.

2. **Vom Tag-Editor aus**
   - Öffne eine beliebige Datei, scrolle nach unten und tippe auf **Dateien gleichzeitig bearbeiten**, um alle Dateien aus demselben Ordner zu laden.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Batch Editing Mode" image="/docs/guide/evertag/img/tag-editor-batch-editing.webp" >}}
{{< /cards >}}

Tippe nach der Bearbeitung auf **Speichern**, um Änderungen anzuwenden.

## Lyrics bearbeiten

Der erweiterte Editor zeigt das Feld **Liedtexte**. Tippe darauf, um die Lyrics-Liste zu öffnen – jeder Lyrics-Eintrag hat seine eigene Sprache und Beschreibung, sodass ein einzelner Track mehrere Übersetzungen speichern kann.

Du musst Lyrics nicht von Grund auf eintippen. Der Editor enthält Ein-Tipp-Suchverknüpfungen zu den beliebtesten Lyrics-Datenbanken im Web, vorausgefüllt mit dem aktuellen Künstler und Titel des Tracks:

- **Lrclib** — die führende öffentliche Datenbank für **zeitgestempelte (LRC-Stil) Lyrics**. Verwende es, wenn du synchronisierte Lyrics möchtest, die in Playern, die sie unterstützen, zeilenweise scrollen.
- **Genius** — große Katalog mit Anmerkungen und genauen Klartext-Lyrics.
- **Lyricsify** — community-basierte Datenbank mit einfachen und zeitgestempelten Lyrics.
- **Google** — eine allgemeine Websuche als Fallback, wenn die speziellen Datenbanken keine Übereinstimmung haben.

Jede Verknüpfung erscheint nur, wenn der entsprechende Dienst von deinem Gerät aus erreichbar ist. Tippe auf einen Dienst, kopiere die Lyrics (oder die LRC-Zeitstempel), die du möchtest, kehre zu Evertag zurück und füge sie in das Textfeld ein – dann **Speichern**, um die Lyrics zurück in die Tags der Audiodatei zu schreiben.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Lyrics Pages" image="/docs/guide/evertag/img/tag-editor-lyrics-pages.webp" >}}
{{< /cards >}}

Wähle eine Sprache aus der Auswahlliste:

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Lyrics Language Selector" image="/docs/guide/evertag/img/tag-editor-lyrics-language-select.webp" >}}
{{< /cards >}}

Füge dann die Lyrics ein oder tippe sie ein. Evertag unterstützt sowohl einfachen Text als auch zeitgestempelte (synchronisierte) Lyrics – der Platzhalter zeigt ein Beispiel des LRC-Stilformats, das genau das ist, was Lrclib und Lyricsify für synchronisierte Ergebnisse zurückgeben.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Lyrics Text Editor" image="/docs/guide/evertag/img/tag-editor-lyrics-text.webp" >}}
{{< /cards >}}

## Bewertung und Jugendschutz-Bewertung setzen

Der erweiterte Editor bietet ein Stern-**Bewertungs**-Steuerelement neben einem **Jugendschutz-Bewertungs**-Segmentsteuerung.

### Stern-Bewertung

Verwende das Feld **Bewertung**, um einem Track eine persönliche Punktzahl von einem bis fünf Sternen zu geben. Der Wert wird in das Standard-Bewertungs-Tag der Datei geschrieben (POPM für ID3, `rate` für MP4, `RATING` für Vorbis/APE usw.), sodass andere Apps, die dieses Tag lesen – einschließlich der Musik-App, Plex, Roon und die meisten Desktop-Tag-Editoren – deine Bewertungen sofort übernehmen.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Rating" image="/docs/guide/evertag/img/tag-editor-rating.webp" >}}
{{< /cards >}}

### Jugendschutz-Bewertung

Die **Jugendschutz-Bewertung** markiert den Inhalt eines Tracks mit einem der Werte aus dem Parental Advisory-Standard, den der iTunes Store und die meisten Musikplattformen verwenden:

- **Unbedenklich** — der Standard für Tracks ohne Elternberatungs-Informationen. Die Datei wird als für alle Zuhörer geeignet behandelt und zeigt in Playern, die das Tag respektieren, kein Beratungslabel an.
- **Explizit** — der Track enthält explizite Sprache oder Inhalte. Player, die Kindersicherungen beachten (die Musik-App, die Apple TV-App, Spotify-Exporte, Plex usw.), zeigen neben dem Titel ein **E**-Abzeichen an und können bei aktivierten Einschränkungen auf dem Gerät oder Konto den Track aus Kinderprofilen ausblenden oder die Wiedergabe verweigern.
- **Bereinigt** — eine zensierte oder bearbeitete Version eines ansonsten expliziten Tracks. Player zeigen ein **C**-Abzeichen an, damit Zuhörer eine bereinigte Version vom originalen expliziten Master unterscheiden können, was nützlich ist, wenn beide Versionen in derselben Bibliothek vorhanden sind.

Du solltest dieses Feld festlegen oder korrigieren, wenn:

- Eine Datei die falsche Bezeichnung hat (zum Beispiel eine bereinigte Radio-Version, die fälschlicherweise als explizit gekennzeichnet wurde, oder umgekehrt).
- Tracks ohne Tag aufgenommen oder heruntergeladen wurden und jetzt als unbedenklich angezeigt werden, obwohl sie explizite Inhalte enthalten – notwendig für Kindersicherung und familiengeteilte Bibliotheken.
- du ein Album zur Einreichung oder Weitergabe vorbereitest und sicherstellen musst, dass jeder Track konsistente Metadaten trägt.
- du möchtest, dass CarPlay, der Sperrbildschirm, Apple Music-ähnliche Player oder DJ-Software das korrekte **E** / **C**-Abzeichen neben dem Tracktitel anzeigen.

Der Wert wird im Standard-Jugendschutz-Bewertungsfeld für das Dateiformat gespeichert (`rtng` für MP4, `TXXX:ITUNESADVISORY` für ID3, `ITUNESADVISORY` für Vorbis), sodass jeder Player, der Elternberatungs-Metadaten liest, deine Aktualisierung sieht.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Lyrics Advisory Rating" image="/docs/guide/evertag/img/lyrics-advisory-rating.webp" >}}
{{< /cards >}}

## Albumcover bearbeiten

So änderst du ein Albumcover:

1. Tippe auf das **Kamera-Symbol** im Artwork-Karussell.
2. Wähle den Bildstandort: Lokale Dateien, Cloud, Downloads oder Fotobibliothek.
3. Wähle ein Bild aus, das als Coverart angewendet werden soll.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Select Image" image="/docs/guide/evertag/img/select-image.webp" >}}
{{< /cards >}}

## Weitere Aktionen im Tag-Editor

Zusätzliche Bearbeitungsoptionen sind über die Symbolleiste unter der Artwork-Ansicht verfügbar.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="More Actions Menu" image="/docs/guide/evertag/img/tag-editor-more-actions.webp" >}}
{{< /cards >}}

### Audio-Tags automatisch suchen

Diese Aktion aktiviert die intelligente Tag-Suchmaschine, die vollständige Metadaten für deine Audiodatei anhand der vorhandenen Informationen findet und ausfüllt.
Die App verwendet die MusicBrainz-Datenbank – eine der umfassendsten Tag-Datenbanken – mit über **50 Millionen** Tracks.

### Albumcover suchen

Verwende Metadaten, um im Web nach dem korrekten Albumcover zu suchen.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Search Album Cover" image="/docs/guide/evertag/img/search-album-cover.webp" >}}
{{< /cards >}}

Sobald es gefunden wurde, speichere das Bild in deine **Fotos** über das Systemkontextmenü.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Add Image to Photos" image="/docs/guide/evertag/img/add-image-to-photos.webp" >}}
{{< /cards >}}

Kehre danach zum Tag-Editor zurück, tippe auf das Kamera-Symbol, gehe zu **Fotomediathek** und wähle das gespeicherte Bild aus. Die App legt es als Cover für deine Audiodatei fest.

Du kannst anpassen, wie Coverbilder in den App-Einstellungen skaliert werden.

### Album-Artwork speichern

Diese Aktion speichert das aktuelle Album-Artwork als Bilddatei in einem Ordner deiner Wahl, damit du es später wiederverwenden kannst.

### Kodierung normalisieren

Diese Aktion normalisiert die Textkodierung aller Tags in den Metadaten der Audiodatei. Besonders hilfreich, wenn du von einem Windows-PC wechselst, wo Dateien möglicherweise unterschiedliche Kodierungen verwenden, die auf einem Mac als unleserliche oder verstümmelte Zeichen erscheinen.

### Manuelle Suche nach Audiotags

Suche manuell nach Album-Metadaten über die MusicBrainz-Datenbank.

- Wähle das Album aus

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Select Album" image="/docs/guide/evertag/img/select-album-results.webp" >}}
{{< /cards >}}

- Wähle den richtigen Song aus

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Select Song" image="/docs/guide/evertag/img/select-a-song.webp" >}}
{{< /cards >}}

- Wähle aus, welche Tags angewendet werden sollen

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Select Audio Tags" image="/docs/guide/evertag/img/select-audio-tags.webp" >}}
{{< /cards >}}

Tippe auf **Fertig**, um die ausgewählten Metadaten auf deinen Track anzuwenden.

### Audio-Tags löschen

Alle Metadatenfelder für eine Datei löschen. Nützlich, wenn du von Grund auf neu beginnst. Tippe zur Bestätigung auf **Speichern**.

## Tag-Editor-Einstellungen

Navigiere zu **Einstellungen → Audio-Tags-Editor**, um das Verhalten anzupassen.

### Albumcover-Skalierung

Wähle, wie Albumcover beim Speichern in Audiodateien skaliert werden sollen. Du kannst die Skalierung deaktivieren, um die Originalgröße beizubehalten, solltest aber beachten, dass einige Player möglicherweise keine großen Artwork-Dateien unterstützen. Die Option «Originalgröße» ist Teil der Premium-Personalisierungsfunktionen.

### Tag-Speicheroptionen

- **ID3v2.4** — Wenn aktiviert, speichert die App Tags im ID3v2.4-Format, wenn möglich. Deaktiviere es, um auf das breiter unterstützte ID3v2.3 zurückzufallen, wenn deine Audio-Tags auf älteren Playern oder Geräten nicht korrekt angezeigt werden.
- **Doppelte Tags** — Wenn aktiviert, werden allgemeine Metadatenfelder in beide Tag-Abschnitte der Datei dupliziert. Dies verbessert die Kompatibilität mit älteren Audio-Playern, ist aber in den meisten Fällen nicht erforderlich.

### Online-Dateien aktualisieren

Du kannst steuern, wie die App Metadaten für Audiodateien aktualisiert, die in Cloud-Diensten gespeichert sind:

- **Bestätigungsnachricht anzeigen**
  Vor dem Anwenden von Metadatenänderungen auf Cloud-Dateien fragen.

- **Dateimetadaten automatisch aktualisieren**
  Metadatenänderungen nach der Bearbeitung automatisch in der Cloud-Datei speichern.

- **Datei-Metadaten nicht aktualisieren**
  Cloud-Dateien nicht aktualisieren – Änderungen werden nur lokal angewendet.

### Online-Dateien bearbeiten

Wähle, was mit lokal heruntergeladenen Kopien von Cloud-Dateien nach der Bearbeitung passiert:

- **Heruntergeladene Datei immer löschen**
  Die lokale Kopie nach dem Speichern von Änderungen entfernen.

- **Heruntergeladene Datei nicht löschen**
  Die heruntergeladene Datei nach der Bearbeitung auf deinem Gerät behalten.

### Schaltflächen auf dem Hauptbildschirm

Passe an, welche Aktionen auf dem Hauptbildschirm des Tag-Editors erscheinen (Automatische Suche nach Audio-Tags, Manuelle Suche nach Audio-Tags, Album-Artwork suchen, Album-Artwork speichern, Kodierung normalisieren, Audio-Tags löschen). Du kannst auch **Erweiterte Tags anzeigen** und **Dateien gleichzeitig bearbeiten** umschalten, damit der Editor immer in deinem bevorzugten Modus öffnet.
