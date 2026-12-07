---
title: "Mit Servern verbinden"
date: 2026-08-20
description: "Nutze den Tab Geräte in Everdisk, um dich mit anderen Servern in deinem Netzwerk zu verbinden. Füge DLNA-, WebDAV-, FTP-, SFTP- und SMB-Server sowie NAS-Laufwerke hinzu und durchsuche sie, streame Audio und Video, lade Dateien herunter und erstelle, lade hoch, benenne um, verschiebe oder lösche auf Servern, die das erlauben."
keywords: ["Everdisk Geräte-Tab", "mit NAS verbinden", "DLNA Client iPhone", "WebDAV Client iPhone", "FTP Client iPhone", "SFTP Client iPhone", "SMB Client iPhone", "mit SMB-Freigabe verbinden", "Netzwerkserver durchsuchen", "von NAS streamen", "vom Server herunterladen", "Cloud WebDAV verbinden"]
tags: ["everdisk", "guide", "devices", "connections"]
readingTime: 9
---


Everdisk ist nicht nur ein drahtloses Laufwerk - es ist auch ein Client für die anderen Geräte in deinem Netzwerk. Der Tab **Geräte** ermöglicht es dir, dich mit **DLNA**-, **WebDAV**-, **FTP**-, **SFTP**- und **SMB**-Servern zu verbinden, darunter Macs, Windows-PCs, Linux-Rechner, NAS-Laufwerke und Media-Server, und anschließend deren Dateien zu durchsuchen, zu streamen und herunterzuladen.

## Der Geräte-Bildschirm

Der Tab Geräte besteht aus zwei Teilen:

- **Verbindungen** - die Server, die du bereits gespeichert hast.
- **Verfügbare Geräte** - Server, die Everdisk automatisch in deinem lokalen Netzwerk findet.

Um dich mit etwas zu verbinden, das Everdisk bereits gefunden hat, tippe es einfach unter **Verfügbare Geräte** an. Um einen Server von Hand hinzuzufügen, tippe auf die Schaltfläche **Plus (+)** oder auf **Neue Verbindung**.

## Eine neue Verbindung hinzufügen

Tippe auf **Neue Verbindung** und wähle den Typ des Servers, den du erreichen möchtest:

- **DLNA / UPnP** - am besten für Media-Server. Streame Videos, Musik und Fotos von Medienbibliotheken, Netzwerkspeicher-Laufwerken und DLNA-fähigen TVs und Computern. DLNA ist schreibgeschützt: Du kannst durchsuchen, streamen und herunterladen, aber nichts hochladen oder Dateien ändern.
- **WebDAV** - verbinde dich mit Dateiservern, Netzwerkspeicher-Laufwerken und Cloud-Laufwerken, die WebDAV unterstützen. Lesen und Schreiben, wenn der Server es erlaubt.
- **FTP** - häufig bei Routern, Netzwerkspeicher-Laufwerken und Webhosting. Der Standardport ist 21 (990 für sicheres FTPS); du kannst in der Adresse einen eigenen Port angeben, zum Beispiel `ftp://host:2121`. Lasse Login und Passwort für anonymen Zugriff leer.
- **SFTP** - verbinde dich sicher über SSH. Der Standardport ist 22; verwende bei Bedarf einen eigenen Port in der Adresse, zum Beispiel `sftp://host:2222`.
- **SMB** - verbinde dich mit Macs, Windows-PCs, Linux-Servern und Netzwerkspeichern (NAS), die Ordner über **SMB / CIFS** freigeben. Gib eine Adresse wie `smb://server-address/share-name/` ein (Beispiele: `smb://local-server-name/share-name/folder-path`, `smb://192.168.1.105/share-name/folder-path`, `smb://remote-server.com`). SMB bietet zwei zusätzliche Felder: einen Namen für die **Arbeitsgruppe** und eine **Protokollversion**, die du auf **Automatische Version** belassen oder auf **SMB1** oder **SMB2** festlegen kannst. Wenn sich Dateien oder Ordner mit Sonderzeichen nicht öffnen lassen, versuche, die Version auf **SMB1** umzustellen.

> Everdisk verbindet sich nur mit diesen Protokollen im lokalen Netzwerk und direkt adressierbaren Protokollen. Es meldet sich nicht bei Cloud-Konten wie Google Drive oder Dropbox an. Ein Cloud-Laufwerk ist nur erreichbar, wenn dieser Dienst eine **WebDAV**-Adresse anbietet, die du eingeben kannst.

## Adresse eingeben und anmelden

Fülle im Verbindungseditor aus:

- **Titel** - ein freundlicher Name für die Verbindung.
- **URL / Adresse** - die Serveradresse (für jeden Typ werden Beispiele angezeigt).
- **Anmeldename** und **Passwort** - lasse beide leer, wenn der Server anonymen Zugriff erlaubt.

Für WebDAV kannst du ungültige Zertifikate zulassen, falls dein Server ein selbstsigniertes verwendet. Wenn die Identität eines sicheren Servers nicht überprüft werden kann, bittet dich Everdisk um Bestätigung, bevor es ihm vertraut.

Kostenlose Nutzer können bis zu **10** Verbindungen speichern. Premium hebt das Limit auf.

## Durchsuchen, streamen und herunterladen

Sobald du verbunden bist, tippe auf den Server, um ihn zu öffnen:

- **Durchsuche** die Ordner in Listen- oder Rasteransicht, sortiere sie und sieh Vorschaubilder. DLNA-Server zeigen außerdem Musikdetails und Cover.
- **Streame** Audio und Video. Audio wandert in die Warteschlange des Mini-Players; Video wird im Vollbild abgespielt. Das Vorspulen funktioniert, während eine Datei streamt.
- **Lade** Dateien auf dein Gerät herunter. Wähle mehrere auf einmal für einen Stapel-Download. Downloads erscheinen unter **Dateiübertragungen** und landen in deinem Ordner **Dokumente**.
- **Infos** zeigt bei jedem Element seinen Typ, seine Größe, sein Datum, seinen Pfad und Mediendetails.

## Dateien auf einem Server ändern

Auf Servern, die das Schreiben erlauben - **WebDAV, FTP, SFTP und SMB** - kannst du auch Dateien verwalten:

- **Neuer Ordner**
- **Dateien hochladen** von deinem Gerät
- **Umbenennen**, **Bewegen** und **Löschen** (ein Element oder mehrere auf einmal)

**DLNA**-Server sind schreibgeschützt, daher sind diese Aktionen dort nicht verfügbar.

## Deine Übertragungen verfolgen

Downloads und Uploads laufen im Hintergrund und erscheinen unter **Dateiübertragungen**, die du oben links im Tab **Dokumente** öffnest. Dort kannst du den Fortschritt verfolgen und Aufgaben pausieren, fortsetzen, wiederholen, abbrechen oder löschen. Du kannst Übertragungen auch unter [Einstellungen > Netzwerk](/docs/guide/everdisk/everdisk-guide-settings) anpassen (nur Wi-Fi oder Wi-Fi und Mobilfunk, wie viele gleichzeitig laufen und ob sie im Hintergrund weiterlaufen).

## Nächste Schritte

- [Dateien & Dokumente](/docs/guide/everdisk/everdisk-guide-files) - verwalte alles, was du herunterlädst.
- [Fotos, Musik & Video](/docs/guide/everdisk/everdisk-guide-media) - spiele ab, was du streamst.
- [Einstellungen](/docs/guide/everdisk/everdisk-guide-settings) - Verbindungslimits und Übertragungsoptionen.
