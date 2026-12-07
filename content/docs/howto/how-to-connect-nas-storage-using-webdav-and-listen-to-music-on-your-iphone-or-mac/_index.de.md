---
title: "So verbindest du NAS-Speicher über WebDAV und hörst Musik auf deinem iPhone oder Mac"
date: 2024-07-28
description: "Erfahre, wie du WebDAV auf deinem Synology NAS konfigurierst und Musik mit Evermusic oder Flacbox auf dein iPhone oder deinen Mac streamst. Folge unserer Schritt-für-Schritt-Anleitung."
keywords: ["NAS verbinden", "WebDAV Synology", "Musik streamen NAS", "Evermusic WebDAV", "Flacbox WebDAV", "WebDAV iPhone", "WebDAV Mac"]
tags: ["Musik", "Streaming", "Speicher", "NAS", "verbinden", "WebDAV"]
readingTime: 2
---

{{< ls-author-byline >}}


**Kurzfassung:** Installiere und aktiviere WebDAV auf deinem Synology NAS, konfiguriere die Berechtigungen für freigegebene Ordner und verbinde dich dann von Evermusic oder Flacbox aus mit der IP-Adresse des NAS und dem WebDAV-Port (Standard 5005/5006). Du kannst deine gesamte Musikbibliothek streamen und verwalten, ohne Dateien auf dein Gerät zu kopieren.

Entdecke, wie du deinen NAS-Speicher über WebDAV verbindest und mühelos deine Musikbibliothek auf dein iPhone oder deinen Mac streamst. WebDAV (Web-based Distributed Authoring and Versioning) ist ein Protokoll, mit dem du Dateien über das Internet verwalten und teilen kannst. Wenn du WebDAV auf deinem NAS einrichtest, kannst du auf deine Musiksammlung zugreifen und sie streamen, sodass du deine Lieblingssongs immer griffbereit hast.

In dieser Anleitung zeigen wir dir, wie du eine WebDAV-Verbindung auf einem der beliebtesten NAS-Server, Synology NAS, einrichtest. Folge unseren einfachen Schritten zur Konfiguration von WebDAV auf deinem Synology NAS, und du kannst deine Musikbibliothek direkt von deinem iPhone oder Mac aus durchsuchen, streamen und verwalten.

## Schritt 1: WebDAV auf Synology NAS installieren

1. Melde dich bei deinem Synology NAS an und öffne das **Paketzentrum**.
2. Suche nach "webdav" und installiere das WebDAV-Paket, falls es noch nicht installiert ist. Öffne den WebDAV-Server zur Konfiguration.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_1d6c299738f34ab6bf6444d0180d7a17~mv2.png" alt="WebDAV auf Synology installieren" width="600" >}}

## Schritt 2: WebDAV-Server konfigurieren

1. Aktiviere auf der WebDAV-Einstellungsseite die Kontrollkästchen für **HTTP aktivieren**, **HTTPS aktivieren**, **Anonymes WebDAV aktivieren** und **DavDepthInfinity aktivieren**.
2. Klicke auf **Übernehmen**, um die Änderungen zu speichern. Notiere dir die Portnummern für HTTP- und HTTPS-Verbindungen, die standardmäßig 5005 und 5006 sind.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_61268a79aab046fdb50bf0e24495958b~mv2.png" alt="WebDAV-Einstellungen konfigurieren" width="600" >}}

## Schritt 3: Berechtigungen für freigegebene Ordner konfigurieren

1. Öffne die **Systemsteuerung** und gehe zum Abschnitt **Freigegebener Ordner**.
2. Wähle den Ordner **Musik** und klicke auf **Bearbeiten**.
3. Konfiguriere auf der Registerkarte **Berechtigungen** die Berechtigungen. Aktiviere den Gastzugang mit Nur-Lesen, wenn du nur Musik hören möchtest, oder Lesen/Schreiben, wenn du Dateien ändern möchtest. Speichere die Änderungen.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_599ebfa896164704ba4497524286ea58~mv2.png" alt="Berechtigungen für freigegebene Ordner" width="600" >}}

## Schritt 4: IP-Adresse des Synology NAS finden

1. Öffne die **Systemsteuerung** und gehe zur Registerkarte **Netzwerkschnittstelle**, oder besuche mit deinem Webbrowser [find.synology.com](http://find.synology.com).

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_51839801a6f44035b08b3a4b7d33f142~mv2.png" alt="NAS-IP-Adresse finden" width="600" >}}

2. Notiere dir die IP-Adresse deines Synology NAS (z. B. 192.168.18.137).

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_5bfb1db8e04d4eddb8ff5238f8b214da~mv2.png" alt="Synology NAS IP-Adresse" width="600" >}}

## Schritt 5: Mit Synology NAS über Evermusic/Flacbox verbinden

1. Öffne die Evermusic- oder Flacbox-App und gehe zur Registerkarte **Verbindungen**.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_d2dedf2cc0614bbe818f89e9d165411c~mv2.png" alt="Registerkarte Verbindungen in Evermusic" width="600" >}}

2. Für die automatische Verbindung tippst du im Abschnitt **Lokales Netzwerk** auf **Verfügbare Geräte**, suchst dein Synology NAS und tippst darauf, um dich zu verbinden.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_7536b0b169674a9199784da275b1cf6b~mv2.png" alt="Liste der verfügbaren Geräte" width="600" >}}

3. Für die manuelle Verbindung wählst du **Cloud-Speicher verbinden** und dann **WebDAV**. Gib die Serveradresse im folgenden Format ein: PROTOCOL_NAME://IP_ADDRESS:PORT_NUMBER (z. B. [https://192.168.18.137:5006](https://192.168.18.137:5006)).

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_45ecc52850874ca18d7be50d086365fc~mv2.png" alt="Manuelle WebDAV-Konfiguration" width="600" >}}

4. Lass die Anmelde- und Passwortfelder für den Gastzugang leer, oder gib deine Synology-Anmeldedaten ein. Tippe auf **Anmelden**.

## Schritt 6: Musik durchsuchen und abspielen

1. Nach der Verbindung erscheint der Server im Abschnitt **Cloud-Speicher**.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_2cadbe057eed4e0eba098b767014de29~mv2.png" alt="Verbundene Geräte in Evermusic" width="600" >}}

2. Navigiere zum Ordner **Musik** und tippe auf eine beliebige Audiodatei, um die Wiedergabe zu starten.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_7a9da6bb9cef4585a7cc76839283d3a5~mv2.png" alt="Musikordner durchsuchen" width="600" >}}

## Schritt 7: Verbundenen Cloud-Ordner zur Musikbibliothek hinzufügen

1. Öffne den Abschnitt **Bibliothek** in der App.
2. Tippe auf die Schaltfläche **Weitere Aktionen**, wähle **Dateien hinzufügen** und dann **Verbindungen**.
3. Wähle deinen verbundenen NAS-Server und den Ordner **Musik**. Tippe auf **Fertig**.
4. Die App scannt den Musikordner und fügt unterstützte Audiodateien zur Musikbibliothek hinzu. Metadaten werden geladen und deine Titel werden nach Album, Künstler und Genre gruppiert.

## Fazit

Mit diesen Schritten kannst du ganz einfach eine WebDAV-Verbindung auf deinem Synology NAS einrichten und deine Musikbibliothek mit Evermusic oder Flacbox auf dein iPhone oder deinen Mac streamen. Genieße jederzeit nahtlosen Zugriff auf deine Lieblingssongs.

## FAQ

{{% ls-details title="Welche NAS-Geräte unterstützen WebDAV?" closed="true" %}}
Die meisten beliebten NAS-Marken unterstützen WebDAV, darunter Synology, QNAP, TrueNAS und Western Digital. Sieh in der Dokumentation deines NAS-Herstellers nach, wie du WebDAV einrichtest.
{{% /ls-details %}}

{{% ls-details title="Was ist der Unterschied zwischen WebDAV und SMB für das Musik-Streaming vom NAS?" closed="true" %}}
WebDAV funktioniert über HTTP/HTTPS und eignet sich besser für den Fernzugriff über das Internet. SMB ist in lokalen Netzwerken typischerweise schneller. Evermusic und Flacbox unterstützen beide Protokolle. Wähle je nachdem, ob du lokalen oder Fernzugriff benötigst.
{{% /ls-details %}}

{{% ls-details title="Benötige ich einen Benutzernamen und ein Passwort für WebDAV auf Synology?" closed="true" %}}
Nein, wenn du den anonymen WebDAV-Zugang aktivierst und Gastberechtigungen für deinen freigegebenen Ordner konfigurierst. Für bessere Sicherheit kannst du stattdessen deine Synology-Anmeldedaten verwenden.
{{% /ls-details %}}

{{% ls-details title="Kann ich FLAC und andere Hi-Res-Formate vom NAS über WebDAV streamen?" closed="true" %}}
Ja. Sowohl Evermusic als auch Flacbox unterstützen FLAC, ALAC, WAV, DSD und andere hochauflösende Formate beim Streamen vom NAS-Speicher über WebDAV.
{{% /ls-details %}}

{{% ls-details title="Warum kann die App meinen NAS nicht in den verfügbaren Geräten finden?" closed="true" %}}
Stelle sicher, dass dein iPhone/Mac und der NAS im selben Wi-Fi-Netzwerk sind. Wenn die automatische Erkennung nicht funktioniert, verwende die manuelle Verbindungsoption und gib die NAS-IP-Adresse und den WebDAV-Port direkt ein.
{{% /ls-details %}}
