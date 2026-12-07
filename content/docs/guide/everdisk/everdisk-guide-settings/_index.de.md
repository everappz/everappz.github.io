---
title: "Einstellungen"
date: 2026-08-20
description: "Ein vollständiger Rundgang durch die Everdisk-Einstellungen: Geräteprofil (Name und Avatar), die fünf Verbindungsserver, Zugriffskontrollen, SMB-Verschlüsselung (SMB3/AES), Foto- und Videoqualität, eigene Ports, DLNA-Vorschaubilder, Netzwerk- und Übertragungsoptionen, Dateimanager-Optionen und Premium."
keywords: ["Everdisk Einstellungen", "Gerätename Avatar", "Verbindungsserver", "Foto- Videoqualität", "eigene Ports HTTP WebDAV FTP", "DLNA-Vorschaubilder", "parallele Übertragungen", "Dateien endgültig löschen", "Vorschaubild-Cache", "Everdisk Premium"]
tags: ["everdisk", "guide", "settings"]
readingTime: 12
---


Der Tab **Einstellungen** fasst alles in fünf Bereiche zusammen - **Teilen**, **Netzwerk**, **Dateimanager**, **Viewer** und **Erscheinungsbild** - dazu Premium, **Hinweise**, **Hilfe**, **Feedback und mehr** sowie **Rechtliches und Datenschutz**. Diese Seite erklärt die Einstellungen für Teilen, Netzwerk und Dateimanager im Detail; unter **Viewer** wählst du, welcher Viewer PDF-, Word-, Tabellen-, Präsentations- und OpenDocument-Dateien öffnet, und unter **Darstellung** legst du den hellen/dunklen Modus und die Akzentfarbe fest. Diese Seite erklärt jede Einstellung und ihren Standardwert.

## Premium

Oben in den Einstellungen siehst du deinen Premium-Status oder eine Schaltfläche **Auf Premium upgraden**. Everdisk ist mit einigen Beschränkungen kostenlos nutzbar; ein einmaliger **Premium-Lifetime**-Kauf hebt sie auf. Siehe [Premium](#premium-lifetime) am Ende dieser Seite.

## Teilen-Einstellungen

### Allgemein

- **Gerätefreigabe automatisch starten** - starte das Teilen, sobald du die App öffnest. *(Premium.)*
- **Dokumente-Ordner teilen** - teile den eigenen Ordner Dokumente der App. Standardmäßig aktiviert.
- **Vor dem Trennen benachrichtigen** - erinnere dich daran, die App erneut zu öffnen, bevor das System sie im Hintergrund aussetzt. Standardmäßig deaktiviert; fragt beim ersten Mal nach der Benachrichtigungsberechtigung.

### Geräteprofil

- **Gerätename** - der Name, den andere Geräte im Netzwerk für dich sehen. Tippe zum Bearbeiten. *(Premium.)*
- **Geräte-Avatar** - das Symbol und die Hintergrundfarbe für dein Gerät. Du kannst ein Symbol, einen Hintergrundverlauf oder **einen Avatar aus Fotos wählen**. *(Premium.)*
- **Name und Avatar neu erzeugen** und **Avatar neu erzeugen** - erhalte einen neuen zufälligen Namen und/oder Avatar. *(Kostenlos.)*

### Zugriff

- **Anmeldename** und **Passwort** - verlange eine Anmeldung für die Verbindungen Browser, Computer und Andere Apps.
- **Dateibearbeitung** - lasse verbundene Geräte hochladen, umbenennen und löschen. Standardmäßig aktiviert.
- **Blockierte Geräte** - verwalte die Geräte, die du blockiert hast.

Details findest du unter [Zugriff & Privatsphäre](/docs/guide/everdisk/everdisk-guide-access).

### Verbindungen

Schalte jeden Server ein oder aus. Alle fünf sind standardmäßig aktiviert, und jeder hat eine Info-Schaltfläche (ⓘ) mit Verbindungsanleitungen:

- **TV & Media Center** (DLNA)
- **Browser** (HTTP)
- **Computer** (WebDAV)
- **Andere Apps und Geräte** (FTP)
- **Computer (Erweitert)** (SMB) - ein Netzlaufwerk für Mac, Windows und Linux; auf einem Mac erscheint es von selbst in der Finder-Seitenleiste. Die einzige Verbindung, die verschlüsselt werden kann.

### Fotos

- **Format** - Original oder Am kompatibelsten (JPEG).
- **Qualität** - Original, Hoch, Mittel oder Niedrig.

Alles außer Original wandelt Fotos um, während sie geteilt werden, was langsamer ist. Die Umwandlung ist eine Premium-Funktion.

### Videos

- **Format** - Original oder Am kompatibelsten (H.264 MP4).
- **Qualität** - Original, Hoch, Mittel oder Niedrig.

Dasselbe Prinzip wie bei Fotos: Original ist am schnellsten, und die Umwandlung ist Premium. Senke die Qualität, wenn ein älterer TV ein Video nicht abspielen kann.

### Erweitert

- **HTTP-Port** (Standard 80), **WebDAV-Port** (Standard 8080), **SMB-Port** (Standard 4455), **FTP-Port** (Standard 2121). DLNA wählt seinen Port automatisch. *(Das Ändern von Ports ist Premium; kostenlose Nutzer können die Werte sehen.)*

### SMB-Verschlüsselung

- **SMB-Verschlüsselung anfordern** - verschlüssele jede SMB-Übertragung mit **SMB3-Verschlüsselung (AES)**, sodass niemand sonst im Netzwerk deine Dateien lesen kann. Standardmäßig deaktiviert. Es benötigt einen oben festgelegten **Login und ein Passwort** (verschlüsselte Verbindungen können nicht anonym sein) und einen Client, der SMB3 unterstützt, etwa der Finder auf einem modernen Mac oder Windows 10 und neuer. Änderungen werden beim nächsten Start des Teilens wirksam. *(Premium.)*

### DLNA-Vorschaubilder

- **Miniaturen anzeigen** - veröffentliche Vorschaubilder für TVs. Standardmäßig aktiviert (kostenlos).
- Wähle, welche Größen veröffentlicht werden: **Klein (160 px)**, **Mittel (640 px)**, **Groß (1024 px)**, **Sehr groß (4096 px)**.

## Netzwerk-Einstellungen

- **Dateiübertragungen** - verwende für Downloads und Uploads nur **Wi-Fi** oder **Wi-Fi & Mobilfunkdaten**. Standard Wi-Fi.
- **Grenze für parallele Übertragungen** - wie viele Übertragungen gleichzeitig laufen. Standard 5.
- **Übertragungen im Hintergrund** - halte Übertragungen am Laufen, während du andere Bildschirme nutzt. Standardmäßig aktiviert.
- **Vorschaubilder für Dateien** - ob Vorschaubilder für Dateien auf anderen Geräten nur über Wi-Fi oder auch über Mobilfunk geladen werden. Standard Wi-Fi.

## Dateimanager-Einstellungen

- **Dateien endgültig löschen** - sofort löschen, ohne Papierkorb. Standardmäßig deaktiviert. Siehe [Zugriff & Privatsphäre](/docs/guide/everdisk/everdisk-guide-access).
- **Vorschau-Cache** - sieh, wie viel Speicher zwischengespeicherte Vorschaubilder belegen, und **Vorschau-Cache leeren**.

## Hinweise

- **Alle Hinweismeldungen zurücksetzen** - hole die Tipp-Banner zurück, die du geschlossen hast. Du findest die Option im Haupt-Einstellungsbildschirm unter **Hinweise**.

## Feedback und Rechtliches

Ganz unten kannst du **Diese App bewerten**, **Feedback senden**, **Weitere Apps entdecken** sowie die **Geschäftsbedingungen** und die **Datenschutzrichtlinie** öffnen.

## Premium Lifetime

Everdisk ist kostenlos nutzbar. Ein einzelner **Premium-Lifetime**-Kauf - eine einmalige Zahlung, kein Abonnement - schaltet frei:

- **Unbegrenzte Ordner** - teile mehr als 5 Ordner.
- **Unbegrenzte Verbindungen** - speichere mehr als 10 Server im Tab Geräte.
- **Foto- und Videokonvertierung** - teile in jeder Qualität außer Original.
- **Erweiterte Serverkonfiguration** - lege deine eigenen HTTP-, WebDAV-, SMB- und FTP-Ports fest und verlange SMB3-Verschlüsselung (AES) für SMB-Übertragungen.
- **Freigabe automatisch starten** - starte das Teilen automatisch, wenn du die App öffnest.
- **Geräteanpassung** - ein eigener Gerätename, ein Avatar-Symbol, ein Hintergrundverlauf oder ein Foto-Avatar.

Premium ist an deine Apple ID gebunden. Verwende **Käufe wiederherstellen**, um es auf deinen anderen Geräten freizuschalten, die mit derselben Apple ID angemeldet sind.

## Nächste Schritte

- [Teilen](/docs/guide/everdisk/everdisk-guide-sharing) - der Teilen-Bildschirm im Detail.
- [Zugriff & Privatsphäre](/docs/guide/everdisk/everdisk-guide-access) - Passwörter, Bearbeiten und Blockieren.
- [FAQ](/docs/faq/everdisk) - schnelle Antworten auf häufige Fragen.
