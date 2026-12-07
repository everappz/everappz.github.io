---
title: "Exportiere deinen vollständigen Hörverlauf von Evermusic und Flacbox zu Last.fm"
date: 2024-01-30
description: "Erfahre, wie du deinen Musikverlauf aus Evermusic und Flacbox exportierst und mit CSV-Dateien und dem Last.fm Scrubbler-Tool für Windows auf Last.fm hochlädst."
keywords: ["evermusic", "flacbox", "lastfm", "Musikverlauf", "Scrobbling", "Titel exportieren", "csv", "scrubbler"]
tags: ["evermusic", "flacbox", "aktuell", "lastfm", "export", "scrobbler"]
readingTime: 5
---

{{< ls-author-byline >}}


**Zusammenfassung:** Exportiere deinen Hörverlauf aus Evermusic oder Flacbox als CSV-Datei und lade ihn dann mit dem kostenlosen Tool Last.fm-Scrubbler-WPF unter Windows auf Last.fm hoch. Automatisches Scrobbling ist auch nativ in beiden Apps verfügbar.

**Update:** Automatisches Scrobbling ist jetzt verfügbar! Erfahre mehr hier: [/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm)

Scrobbling ist eine einfache Möglichkeit, grundlegende Details wie den Titel und Künstler des Songs, den du gerade hörst, automatisch in einem Online-Dienst zu speichern. Später kannst du deinen Hörverlauf überprüfen.

[Last.fm](https://www.last.fm/home), betrieben von einem Musikempfehlungssystem namens Audioscrobbler, bietet diesen Dienst kostenlos an. Es erstellt ein detailliertes Profil deines Musikgeschmacks, indem es die Titel aufzeichnet, die du hörst, sei es von Internetradiosendern, deinem Computer oder verschiedenen tragbaren Musikgeräten. Du kannst die Website später besuchen, um Empfehlungen für neue Künstler oder Alben zu erhalten, die deinem Musikgeschmack entsprechen.

Du kannst deinen Hörverlauf von den Evermusic- und Flacbox-Apps mit einem kostenlosen Tool auf [Last.fm](http://Last.fm) hochladen, und wir führen dich durch den Prozess.

Öffne den Bereich 'Bibliothek' der Anwendung und scrolle zum Bereich 'Schnellzugriff'. Tippe auf den Menüpunkt 'Zuletzt verwendet'.

![Musikbibliothek-Bildschirm](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_515ff6fa1fa447d29da56f0998302e4e~mv2.png)

Tippe auf dem Bildschirm 'Zuletzt verwendet' auf die Schaltfläche 'Mehr' in der oberen rechten Ecke, um das Menü 'Weitere Aktionen' zu aktivieren. Tippe auf den Menüpunkt 'Liste exportieren'.

![Bildschirm „Zuletzt verwendet“](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_762ce17498ed43d2a4402ef0d1fd250b~mv2.png)

Auf dem Bildschirm 'Dateiformat wählen' hast du die Möglichkeit, das Format der Zieldatei auszuwählen. Verfügbare Optionen - CSV, TXT, M3U.

![Dateiformat wählen Bildschirm](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_589bfdb833c24877a1c8e3f13d6830fa~mv2.png)

CSV: Steht für kommagetrennte Werte, perfekt zum Organisieren deiner Daten in einem übersichtlichen Tabellenformat. In der Zieldatei findest du Parameter wie Künstlername, Albumname, Titelname, Zeitstempel (die Zeit, zu der du die Titel gehört hast), Album-Künstlername und Titeldauer.

TXT: Hier sprechen wir über eine reine Textdatei. Sie ist einfach und unkompliziert, mit Parametern wie Künstlername, Albumname, Titelname und Dauer.

M3U: Dieses Format ist im Wesentlichen der Standard für die Erstellung von Playlisten. Es ist großartig, weil du deine Songliste exportieren und deine Titel auf jedem Gerät genießen kannst, selbst wenn du nicht die Originaldateien hast (vorausgesetzt, du wählst die Option der absoluten URL für Mediendateien). In der Ausgabedatei findest du Parameter wie Dauer, Künstlername, Titelname und Mediendatei-Speicherort.

Für unsere Aufgabe ist die Auswahl von CSV der richtige Weg. Wir werden diese Datei mit der kostenlosen Software Last.fm-Scrubbler-WPF verwenden, um unseren Hörverlauf auf den [Last.fm](http://Last.fm)-Dienst hochzuladen. Wähle einfach CSV und drücke die Schaltfläche 'Exportieren'.

![Export abgeschlossen Bildschirm](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_fb3fcd41b94b468c955283c9e64a5ccd~mv2.png)

Nach Abschluss des Exports tippe einfach auf die Schaltfläche 'Datei anzeigen', und die App zeigt die erstellte Datei in deinem Dokumentenordner an. Tippe dann auf die Schaltfläche 'Weitere Aktionen' neben dem Dateinamen und wähle die Option 'Öffnen in' aus dem Menü. Unser nächster Schritt ist, die exportierte Datei auf deinen Desktop-Computer zu kopieren. Du kannst dies einfach tun, indem du die AirDrop-Option aus dem Menü 'Öffnen in' auswählst.

![Weitere Aktionen für exportierte Datei](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_f536f740deec4cefbcd90fa5c2c3a492~mv2.png)

Als Nächstes verwenden wir einen kostenlosen Open-Source [Last.FM](http://Last.FM)-Client, der nur auf der Windows-Plattform verfügbar ist. Dieser Client ermöglicht es dir, deinen Hörverlauf auf [Last.FM](http://Last.FM) effizient mit der CSV-Datei zu aktualisieren, die wir gerade exportiert haben.

Wenn du derzeit keinen Windows-Computer verwendest, keine Sorge. Du kannst auf diesen Client zugreifen, indem du VirtualBox auf deinem Mac installierst und die offizielle Windows-Entwicklungsumgebungs-Imagedatei verwendest.

Folgendes musst du tun:

- Installiere VirtualBox über folgenden Link: [VirtualBox herunterladen](https://www.virtualbox.org/wiki/Downloads)

- Lade die Windows-Entwicklungsumgebung von diesem Link herunter und installiere sie: [Windows-Entwicklungsumgebung](https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/)

Lade auf deinem Windows-Computer (oder der VirtualBox-App mit Windows Development-Image) [Last.fm-Scrubbler-WPF](https://github.com/SHOEGAZEssb/Last.fm-Scrubbler-WPF) herunter und installiere es - kostenlose Open-Source-Software verfügbar auf GitHub. Wir haben Version 1.28 getestet, die du hier herunterladen kannst: [https://github.com/SHOEGAZEssb/Last.fm-Scrubbler-WPF/releases/tag/B1.28](https://github.com/SHOEGAZEssb/Last.fm-Scrubbler-WPF/releases/tag/B1.28)

![Last.fm-Scrubbler-WPF Download-Seite](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_5d6c84d8bdee485f897aa22586a57f55~mv2.png)

Klicke unter dem Abschnitt 'Assets' auf [Last.fm-Scrubbler-WPF-Beta-1.28.zip](http://Last.fm-Scrubbler-WPF-Beta-1.28.zip), um das Installationsarchiv herunterzuladen. Entpacke die heruntergeladene Datei und öffne den entpackten Ordner.

- WICHTIG

Diese App befindet sich noch in der Beta-Phase. Die App-Ersteller haben nicht viel getestet. Sie empfehlen, zuerst an einem Testkonto zu scrobbeln und zu prüfen, ob die Dinge, die du scrobbeln möchtest, korrekt funktionieren. Besonders wenn du viele Titel auf einmal scrobbeln. Bitte sei vorsichtig mit deinen Konten.

Starte Last.fm-Scrubbler-WPF.exe

![Last.fm-Scrubbler-WPF](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_a6d8eb1310c34e19a51479af6687e010~mv2.png)

Tippe auf dem Hauptbildschirm der Anwendung einfach auf 'Nicht angemeldet' in der unteren linken Ecke, um den Bildschirm 'Konto hinzufügen' zu aktivieren.

![Konto hinzufügen Bildschirm](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_131ab8d5992246e2b34e52e9524123e2~mv2.png)

Gib deine Anmeldedaten ein.

![Anmeldedaten eingeben Bildschirm](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_6886c14a62e5476f8119c7402d45ec0c~mv2.png)

Tippe auf die Schaltfläche 'Anmelden', um dein Konto hinzuzufügen.

![Tippe auf die Schaltfläche Anmelden, um dein Konto hinzuzufügen.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_df441de5f5724852bf19fdbfa8642db4~mv2.png)

Öffne den Tab 'File Parse Scrobbler', um mit dem Import der CSV-Datei aus der Evermusic-App zu beginnen.

![Öffne den Tab File Parse Scrobbler, um mit dem Import der CSV-Datei aus der Evermusic-App zu beginnen.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_ed50cac3149741c59ebccf65dc03843a~mv2.png)

Wähle 'Parser: CSV' und tippe auf die Schaltfläche 'Einstellungen'.

Auf dem nächsten Bildschirm kannst du die Reihenfolge der Parameter in deiner CSV-Datei wählen.

Einzelne Felder können in Anführungszeichen eingeschlossen sein und MÜSSEN in Anführungszeichen eingeschlossen sein, wenn das Feld eines der festgelegten Trennzeichen enthält. Zum Beispiel:

"ArtistWith, CommaInTheName", Album, Track, 06/13/2016 19:54, AlbumArtist, 00:02:33

Lass also alle Einstellungen auf Standard, das Einzige, was du ändern musst, ist das Aktivieren des Kontrollkästchens im Feld 'Has Fields Enclosed In Quotes'.

Tippe auf 'Speichern und Schließen', um die Änderungen anzuwenden.

![Wähle die Reihenfolge der Parameter in deiner CSV-Datei.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_fd30ebaa4ef547b08e5314c6d44c9fc7~mv2.png)

Das Dateianalyse-Scrobbling hat zwei Modi. Sie können mit der 'Scrobbling Mode'-Dropdown-Box geändert werden.

Normaler Modus: In diesem Modus werden die Titel mit dem Zeitstempel des analysierten Scrobbles gescrobbelt. Nur Scrobbles, die neuer als 14 Tage sind, können gescrobbelt werden.

Import-Modus: In diesem Modus werden die Titel mit dem Zeitstempel gescrobbelt, der aus der 'Endzeit' und der ausgewählten Dauer zwischen jedem Titel berechnet wird. Dies ermöglicht das Scrobbeln der Titel, auch wenn der Zeitstempel des analysierten Scrobbles älter als 14 Tage ist. Daher wird der erste (oberste) Titel in der CSV-Datei mit der 'Endzeit' gescrobbelt.

Wähle eine zuvor generierte CSV-Datei aus der Evermusic-App im Feld 'File:' und tippe auf 'Parse'. In einigen Fällen siehst du möglicherweise eine Fehlermeldung, dass einige Scrobbles nicht analysiert werden konnten. Es ist in Ordnung, wenn einige Titel unvollständige Metadaten wie den Künstlernamen haben.

![Einige Scrobbles konnten nicht analysiert werden](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_7b7b485f106c4fbe8287c82b65b0cf32~mv2.png)

Tippe auf die Schaltfläche 'Alle auswählen', um alle analysierten Titel auszuwählen.

![Tippe auf die Schaltfläche Alle auswählen, um alle analysierten Titel auszuwählen.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_8364b0734ea44375a1906de2a6a5391f~mv2.png)

Tippe auf die Schaltfläche 'Vorschau', um alle Änderungen zu überprüfen, die an den Server gesendet werden.

![Tippe auf die Schaltfläche Vorschau, um alle Änderungen zu überprüfen, die an den Server gesendet werden.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_c02268681c6e4b51aa7e48e178d34be0~mv2.png)

Tippe auf die Schaltfläche 'Scrobble', um alle Änderungen auf den Server hochzuladen.

![Tippe auf die Schaltfläche Scrobble, um alle Änderungen auf den Server hochzuladen.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_5e1aeac472344d1899c8103b04922a7e~mv2.png)

Zuvor hatte Last.fm-Scrubbler-WPF kein tägliches Scrobble-Limit. Dies hat sich nun geändert, da einige Personen den Scrubbler zum Scrobbeln so vieler Titel verwendet haben, dass es Probleme für die Last.fm-Seite verursachte. Das Scrobble-Limit liegt derzeit bei 2800 Scrobbles pro Tag. Wenn du versuchst, mehr zu scrobbeln, erhältst du eine Fehlermeldung. Es gibt Pläne, eine 'Scrobble-Warteschlange' hinzuzufügen, sodass, wenn du mehr als 2800 Titel scrobbeln musst, diese einer Warteschlange hinzugefügt und nach einiger Zeit automatisch gescrobbelt werden. Du kannst in der Benutzerauswahlansicht überprüfen, wie viele Scrobbles dir noch verbleiben.

Sobald alle Einträge erfolgreich auf den Server hochgeladen wurden, siehst du eine Nachricht am unteren Rand des App-Fensters mit der Bestätigung: 'Ausgewählte Titel erfolgreich gescrobbelt.'

![Ausgewählte Titel erfolgreich gescrobbelt.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_c7c943f9994741eabbbab49de8ed6380~mv2.png)

Jetzt kannst du dein Profil auf der [Last.fm](http://Last.fm)-Seite öffnen und alle Änderungen überprüfen.

![Dein Profil auf der Last.fm-Seite](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_1c065f759f624deea69a814e1b72c8bf~mv2.png)

## Häufig gestellte Fragen

{{% ls-details title="Kann ich automatisch scrobbeln, ohne CSV-Dateien zu exportieren?" closed="true" %}}
Ja. Sowohl Evermusic als auch Flacbox unterstützen jetzt automatisches Last.fm-Scrobbling. Siehe die Anleitung: [So scrobbelst du zu Last.fm](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm).
{{% /ls-details %}}

{{% ls-details title="Was wenn meine CSV Titel enthält, die älter als 14 Tage sind?" closed="true" %}}
Verwende den Import-Modus in Last.fm-Scrubbler-WPF. Er berechnet Zeitstempel aus der Endzeit neu, sodass du Titel unabhängig von ihrem ursprünglichen Datum scrobbeln kannst.
{{% /ls-details %}}

{{% ls-details title="Ich habe keinen Windows-Computer. Kann ich Last.fm-Scrubbler trotzdem verwenden?" closed="true" %}}
Ja. Installiere VirtualBox auf deinem Mac und lade das kostenlose Windows-Entwicklungsumgebungs-Image von Microsoft herunter. Führe Last.fm-Scrubbler-WPF in der virtuellen Maschine aus.
{{% /ls-details %}}

{{% ls-details title="Warum werden einige Scrobbles nicht analysiert?" closed="true" %}}
Titel, denen wesentliche Metadaten fehlen (wie der Künstlername), können nicht analysiert werden. Dies ist zu erwarten und hat keinen Einfluss auf andere Titel in der Datei.
{{% /ls-details %}}

{{% ls-details title="Gibt es ein tägliches Scrobble-Limit?" closed="true" %}}
Ja. Last.fm-Scrubbler-WPF erlaubt bis zu 2.800 Scrobbles pro Tag. Wenn du mehr scrobbeln musst, verteile den Prozess auf mehrere Tage.
{{% /ls-details %}}
