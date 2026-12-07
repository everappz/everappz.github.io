---
title: "So importierst du eine M3U-Wiedergabeliste in Evermusic und Flacbox"
date: 2024-01-31
description: "Erfahre, wie du M3U-, M3U8- und CUE-Wiedergabelistendateien aus der Cloud, dem lokalen Speicher oder deinem Gerät in Evermusic und Flacbox importierst."
keywords: ["evermusic", "flacbox", "Wiedergabeliste", "m3u", "m3u8", "cue", "importieren", "Musik-App"]
tags: ["evermusic", "importieren", "Wiedergabelisten", "m3u", "cue"]
readingTime: 3
---

{{< ls-author-byline >}}


**Zusammenfassung:** Evermusic und Flacbox unterstützen den Import von M3U-, M3U8- und CUE-Wiedergabelistendateien aus Cloud-Speicher, lokalen App-Dateien oder deinem Gerät. Gehe zu Wiedergabelisten > Mehr > Wiedergabeliste importieren, wähle eine Quelle, wähle deine Datei, und die App erstellt deine Wiedergabeliste automatisch.

M3U, was für MP3 URL oder Moving Picture Experts Group Audio Layer 3 Uniform Resource Locator steht, ist ein Computerdateiformat für Multimedia-Wiedergabelisten. Eine der Hauptverwendungen ist die Erstellung von Wiedergabelistendateien mit einem einzelnen Eintrag, die auf Streams im Internet verweisen. Diese Dateien bieten bequemen Zugang zu Streaming-Inhalten und werden häufig für Downloads, E-Mails und das Hören von Internetradio verwendet.

Trotz seiner weit verbreiteten Nutzung gibt es keine formale Spezifikation für das M3U-Format; es ist zum De-facto-Standard geworden. Eine M3U-Datei ist im Wesentlichen eine reine Textdatei, die die Speicherorte einer oder mehrerer Mediendateien angibt. Je nach Kodierung wird sie mit der Dateierweiterung "m3u" oder "m3u8" gespeichert. Jeder Eintrag in der Datei gibt den Speicherort einer Mediendatei an, der ein absoluter lokaler Pfadname, ein lokaler Pfadname relativ zum Speicherort der M3U-Datei oder eine URL sein kann. Einträge werden durch Zeilenumbrüche getrennt, wobei einige Geräte Zeilenumbrüche als CR LF erfordern.

Zusätzlich können M3U-Dateien Kommentare enthalten, die mit dem Zeichen "#" eingeleitet werden. Im erweiterten M3U führt "#" erweiterte M3U-Direktiven ein, die Parameter unterstützen können, die mit einem Doppelpunkt ":" abgeschlossen werden.

In unseren Apps Evermusic und Flacbox haben wir eine M3U-Dateiimportfunktion implementiert, die das manuelle Erstellen von Wiedergabelisten überflüssig macht. Diese Anleitung führt dich durch den Import deiner Wiedergabelisten aus Cloud-Speicher, lokalen Dateien oder Dateien auf deinem Gerät direkt in die App.

Navigiere zunächst zum Bereich 'Wiedergabelisten'. Tippe dann auf die Schaltfläche 'Mehr' in der oberen rechten Ecke. Wähle aus dem erscheinenden Menü die Option 'Wiedergabeliste importieren'.

![Wiedergabeliste importieren Aktion](/docs/howto/how-to-import-m3u-playlist-to-evermusic-and-flacbox/21260c_fd95e0ec2f6a49bfb98fc33005b2f70a~mv2.png)

Wähle auf dem nächsten Bildschirm den Dateispeicherort. Unterstützte Optionen sind:

- Verbundener Cloud-Speicher;
- Dateien in der Anwendung;
- Dateien auf deinem Gerät;

![Dateispeicherort auswählen](/docs/howto/how-to-import-m3u-playlist-to-evermusic-and-flacbox/21260c_1a9066303ba74a0980957ced63536683~mv2.png)

Wählen wir den verbundenen Cloud-Speicher und öffnen den Ordner, der die Wiedergabelistendatei enthält. Unterstützte Dateierweiterungen für Wiedergabelisten sind M3U, M3U8 und CUE. Wähle die Wiedergabelistendatei und tippe auf 'Fertig', um deine Auswahl zu bestätigen.

![M3U-Datei auswählen](/docs/howto/how-to-import-m3u-playlist-to-evermusic-and-flacbox/21260c_4024ea3ad6d24efdb40f62e599da198a~mv2.png)

Die App wird die Wiedergabelistendatei analysieren und eine Titelliste erstellen. Anschließend werden die Dateien im Speicher gefunden und eine endgültige Wiedergabeliste zusammengestellt, die in die Musikbibliothek importiert wird. Es ist entscheidend, dass deine M3U/CUE-Datei die korrekten Pfade für Mediendateien enthält und die Dateien sich an diesen Pfaden in deinem Speicher befinden.

![Importierte Wiedergabeliste](/docs/howto/how-to-import-m3u-playlist-to-evermusic-and-flacbox/21260c_2b56a04c305f496c84ce025769e2ed5c~mv2.png)

Die App unterstützt sowohl relative Pfade als auch absolute Datei-URLs.

Zum Beispiel:

Wiedergabeliste mit relativen Pfaden:

```plaintext
#EXTM3U

#EXTINF:199, Kenny Rogers & The First Edition
080 - Kenny Rogers & The First Edition.mp3

#EXTINF:205, Kenny Rogers & The Second Edition
../tracks/050 - Kenny Rogers & The Second Edition.mp3

#EXTINF:173, Kenny Rogers & The Third Edition
/music/049 - Kenny Rogers & The Third Edition.mp3
```

Wiedergabeliste mit absoluten URLs:

```plaintext
#EXTM3U

#EXTINF:199, Kenny Rogers & The First Edition
http://mywebdavserver.com/music/track1.mp3

#EXTINF:205, Kenny Rogers & The Second Edition
http://mywebdavserver.com/music/track2.mp3

#EXTINF:173, Kenny Rogers & The Third Edition
http://mywebdavserver.com/music/track3.mp3
```

Wenn du eine Wiedergabelistendatei importierst, die sich in der App befindet (Bereich Lokale Dateien), sind keine zusätzlichen Schritte erforderlich.

Wenn du jedoch eine Wiedergabeliste importieren möchtest, die sich auf deinem Gerät befindet, und den Systemdateiauswahldialog verwendest, gibt es eine wichtige Überlegung zu beachten.

Aufgrund von Sicherheitsrichtlinien kann die Anwendung nur auf die Datei zugreifen, die du über den Systemdateiauswahldialog auswählst. Die Wiedergabelistendatei kann jedoch Links zu anderen Mediendateien auf deinem Gerät enthalten. Um eine Wiedergabeliste von deinem Gerät zu importieren, musst du einen Ordner auswählen, der sowohl die Wiedergabelistendatei als auch alle verknüpften Mediendateien enthält. In diesem Fall scannt die App den ausgewählten Ordner, findet die Wiedergabelistendatei, erstellt die Titelliste und importiert sie in die Musikbibliothek.

Außerdem kannst du mehrere Wiedergabelisten gleichzeitig importieren, indem du auf die Schaltfläche "Weitere Aktionen" tippst, "Wiedergabeliste importieren" auswählst und mehrere Wiedergabelistendateien auswählst. Die App importiert dann alle ausgewählten Wiedergabelisten in die Bibliothek.

## Häufig gestellte Fragen

{{% ls-details title="Welche Wiedergabelistenformate unterstützen Evermusic und Flacbox?" closed="true" %}}
Beide Apps unterstützen die Dateiformate M3U, M3U8 und CUE für Wiedergabelisten. Diese decken die gängigsten Wiedergabelistenstandards ab, die von Musikplayern und Mediensoftware verwendet werden.
{{% /ls-details %}}

{{% ls-details title="Kann ich Wiedergabelisten aus Cloud-Speicher importieren?" closed="true" %}}
Ja. Du kannst Wiedergabelistendateien von jedem verbundenen Cloud-Speicherdienst importieren, einschließlich Google Drive, Dropbox, OneDrive und WebDAV-Server.
{{% /ls-details %}}

{{% ls-details title="Warum fehlen nach dem Import einige Titel?" closed="true" %}}
Die Wiedergabelistendatei muss korrekte Pfade zu deinen Mediendateien enthalten, und diese Dateien müssen an den angegebenen Speicherorten in deinem Speicher vorhanden sein. Überprüfe, ob die Dateipfade in deiner M3U- oder CUE-Datei mit den tatsächlichen Dateispeicherorten übereinstimmen.
{{% /ls-details %}}

{{% ls-details title="Kann ich mehrere Wiedergabelisten gleichzeitig importieren?" closed="true" %}}
Ja. Verwende die Schaltfläche Weitere Aktionen, wähle "Wiedergabeliste importieren" und wähle mehrere Wiedergabelistendateien aus. Die App importiert sie alle in einem Schritt.
{{% /ls-details %}}

{{% ls-details title="Muss ich Wiedergabelisten manuell erstellen?" closed="true" %}}
Nein. Die Importfunktion macht das manuelle Erstellen von Wiedergabelisten überflüssig. Verweise die App einfach auf deine vorhandene M3U-, M3U8- oder CUE-Datei, und sie erstellt die Wiedergabeliste automatisch.
{{% /ls-details %}}
