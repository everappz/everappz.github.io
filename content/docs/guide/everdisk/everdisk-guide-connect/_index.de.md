---
title: "Deine Geräte verbinden"
date: 2026-08-20
description: "Schritt-für-Schritt-Anleitungen, um dich mit deinem drahtlosen Everdisk-Laufwerk zu verbinden: auf einem Smart-TV über DLNA schauen, deine Dateien in jedem Webbrowser öffnen, dein Gerät als Netzlaufwerk im Finder, unter Windows oder Linux über WebDAV oder SMB (mit optionaler SMB3/AES-Verschlüsselung) einbinden, Datei-Apps über FTP verbinden und ohne Wi-Fi über ein USB-Kabel zu einem Mac übertragen."
keywords: ["mit Everdisk verbinden", "auf TV streamen DLNA", "Dateien im Browser öffnen", "Netzlaufwerk im Finder einbinden", "WebDAV Windows Linux", "FTP Datei-App", "USB-Kabel Übertragung Mac", "iPhone mit Computer verbinden", "Netzlaufwerk iPhone"]
tags: ["everdisk", "guide", "connect"]
readingTime: 11
---


Sobald du auf dem [Teilen](/docs/guide/everdisk/everdisk-guide-sharing)-Bildschirm auf **Start** tippst, können sich andere Geräte auf fünf verschiedene Arten mit deinen Dateien verbinden. Wähle die Methode, die zu dem Gerät passt, das du verwenden möchtest. In jedem Fall wird die genaue **Adresse**, die du brauchst, im Abschnitt **So verbindest du dich** des Teilen-Bildschirms angezeigt.

> Beide Geräte müssen sich im **selben Wi-Fi-Netzwerk** befinden - oder bei einem Mac über ein **USB-Kabel** verbunden sein (siehe letzter Abschnitt).

## Auf einem TV schauen (DLNA)

Nutze dies, um Fotos, Videos und Musik auf einem Smart-TV oder Media-Player anzuzeigen.

1. Stelle unter **Einstellungen > Teilen > Verbindungen** sicher, dass **TV & Media Center** aktiviert ist (standardmäßig ist es an).
2. Tippe auf dem Teilen-Bildschirm auf **Start**.
3. Öffne auf deinem TV den integrierten Media-Player oder die Media-Server-App (sie heißt möglicherweise Media Player, SmartShare, AllShare oder ähnlich).
4. Dein Gerät erscheint in der Liste der Media-Server mit seinem Namen (zum Beispiel "Speedy-Hare"). Wähle es aus.
5. Durchsuche deine geteilten Fotos, Videos und Musik und starte die Wiedergabe. Vorschaubilder erscheinen automatisch.

Hinweise:

- DLNA lässt sich nicht mit einem Passwort schützen, daher ist diese Verbindung für jeden im selben Wi-Fi offen, solange sie aktiviert ist.
- Wenn ein Video auf einem älteren TV nicht abgespielt wird, senke die Videoqualität unter **Einstellungen > Teilen > Videos**, sodass Everdisk es in ein kompatibleres Format umwandelt.

## In einem Webbrowser öffnen (HTTP)

Nutze dies, um jedem mit einem Webbrowser Dateien zu übergeben - ohne dass eine App installiert werden muss.

1. Stelle unter **Einstellungen > Teilen > Verbindungen** sicher, dass **Browser** aktiviert ist.
2. Tippe auf **Start**.
3. Kopiere auf dem Teilen-Bildschirm die **Browser**-Adresse (oder zeige ihren QR-Code an).
4. Öffne auf dem anderen Telefon, Tablet oder Computer einen beliebigen Webbrowser (Safari, Chrome, Edge, Firefox) und gib diese Adresse ein.
5. Die Seite öffnet sich mit deinen geteilten Dateien.

Im Browser kann die andere Person:

- Zwischen **Listen**- und **Rasteransicht** wechseln und nach Name, Datum oder Größe sortieren.
- Echte **Vorschaubilder** für Fotos, Videos, PDFs und Musik-Cover sehen.
- Ein Foto in einer **Vollbild-Galerie** öffnen, mit Wischen, Zoomen per Fingergeste und einer Diashow.
- Musik in einem integrierten **Player** mit Warteschlange, Zufallswiedergabe und Wiederholung abspielen.
- Jede Datei **herunterladen** oder einen ganzen Ordner (bzw. mehrere ausgewählte Elemente) als einzelnes **Archive.zip** herunterladen.
- Dateien zurück auf dein Gerät **hochladen** - aber nur, wenn du **Dateibearbeitung** aktiviert hast (siehe [Zugriff & Privatsphäre](/docs/guide/everdisk/everdisk-guide-access)).

## Als Netzlaufwerk nutzen (WebDAV)

Nutze dies, damit dein Gerät als ganz normales Laufwerk auf einem Mac, Windows-PC oder Linux-Rechner erscheint, sodass du Dateien in beide Richtungen ziehen kannst.

**Auf einem Mac (Finder)**

1. Stelle unter **Einstellungen > Teilen > Verbindungen** sicher, dass **Computer** aktiviert ist.
2. Tippe auf **Start** und notiere die Adresse **Computer (WebDAV)**.
3. Wähle im Finder **Gehe zu > Mit Server verbinden** (oder drücke **⌘K**).
4. Gib die WebDAV-Adresse genau wie angezeigt ein und klicke auf **Verbinden**.
5. Gib Login und Passwort ein, falls du eines festgelegt hast, andernfalls verbinde dich als Gast.
6. Dein Gerät öffnet sich wie jedes andere Netzlaufwerk. Ziehe Dateien hinein oder heraus.

**Unter Windows**

1. Öffne den **Datei-Explorer**, klicke mit der rechten Maustaste auf **Dieser PC** und wähle **Netzwerkadresse hinzufügen** (oder verbinde ein Netzlaufwerk).
2. Gib die in Everdisk angezeigte WebDAV-Adresse ein.
3. Gib Login und Passwort ein, falls du eines festgelegt hast.

**Unter Linux**

1. Öffne deinen Dateimanager und wähle **Mit Server verbinden** (oder verwende `davs://` / `dav://`).
2. Gib die in Everdisk angezeigte WebDAV-Adresse ein.

Ob die Verbindung schreibgeschützt oder in beide Richtungen möglich ist, hängt von der Einstellung **Dateibearbeitung** ab. Ist sie aktiviert, kannst du Dateien auf dein Gerät kopieren sowie umbenennen oder löschen; ist sie deaktiviert, ist das Laufwerk schreibgeschützt.

## Über SMB verbinden (verschlüsseltes Netzlaufwerk)

SMB ist ein Netzlaufwerk für Mac, Windows und Linux, das auf der bereits in diesen Systemen vorhandenen Dateifreigabe aufbaut, sodass dein Gerät als ganz normales Netzlaufwerk erscheint - und es ist die einzige Verbindung, die du verschlüsseln kannst.

1. Stelle unter **Einstellungen > Teilen > Verbindungen** sicher, dass **Computer (Erweitert)** (die SMB-Verbindung) aktiviert ist.
2. Tippe auf **Start** und notiere die **SMB**-Adresse, die so aussieht: `smb://192.168.1.20:4455/Share`.
3. Verbinde dich von deinem Computer aus:
   - **Mac:** dein Gerät erscheint von selbst in der **Finder-Seitenleiste** unter **Orte** (Netzwerk) - klicke es einfach an und melde dich an. Um dich stattdessen von Hand zu verbinden, wähle **Gehe zu > Mit Server verbinden** (**⌘K**) und gib die Adresse ein.
   - **Windows:** öffne den **Datei-Explorer**, klicke mit der rechten Maustaste auf **Dieser PC** und wähle **Netzlaufwerk verbinden**, gib dann `\\<address>\Share` mit dem Host und dem Freigabenamen vom Teilen-Bildschirm ein (oder tippe die `smb://`-Adresse in die Adressleiste).
   - **Linux:** wähle in deinem Dateimanager **Mit Server verbinden** und gib die Adresse ein.
4. Gib Login und Passwort ein, falls du eines festgelegt hast, andernfalls verbinde dich als Gast.
5. Die Freigabe heißt **Share**. Mit aktivierter **Dateibearbeitung** kannst du Dateien in beide Richtungen kopieren; ist sie deaktiviert, ist sie schreibgeschützt.

**Verschlüsselung aktivieren (empfohlen in nicht vertrauenswürdigem Wi-Fi)**

SMB ist die einzige Everdisk-Verbindung, die verschlüsselt werden kann. Um jede Übertragung mit **SMB3-Verschlüsselung (AES)** zu schützen:

1. Lege unter **Einstellungen > Teilen > Zugriff** einen **Anmeldename** und ein **Passwort** fest - verschlüsselte Verbindungen können nicht anonym sein.
2. Aktiviere unter **Einstellungen > Teilen** die Option **SMB-Verschlüsselung anfordern**.
3. **Stoppe und starte** das Teilen erneut, damit die Änderung wirksam wird.

Dein Client muss SMB3 unterstützen - der Finder auf einem modernen Mac oder **Windows 10 und neuer**. SMB-Verschlüsselung ist eine Premium-Funktion.

## Eine Datei-App verbinden (FTP)

Nutze dies für Dateimanager- und Übertragungs-Apps, die FTP beherrschen (zum Beispiel FileZilla oder Cyberduck auf einem Computer).

1. Stelle unter **Einstellungen > Teilen > Verbindungen** sicher, dass **Andere Apps und Geräte** aktiviert ist.
2. Tippe auf **Start** und notiere die **FTP**-Adresse.
3. Füge in deiner FTP-App eine neue Verbindung mit dieser Adresse hinzu.
4. Gib Login und Passwort ein, falls du eines festgelegt hast, oder lasse sie für anonymen Zugriff leer.

## Über ein USB-Kabel übertragen (Mac, kein Wi-Fi nötig)

Nutze dies, wenn kein Wi-Fi vorhanden ist oder wenn du die schnellste und privateste Übertragung möchtest. Es funktioniert nur mit einem **Mac**.

1. Schließe dein iPhone oder iPad mit dem normalen Ladekabel an den Mac an.
2. Tippe auf dem Gerät auf **Diesem Computer vertrauen**, falls du danach gefragt wirst.
3. Tippe in Everdisk auf **Start**. Der Hinweis **Schnelle Verbindung verfügbar** erscheint und der Teilen-Bildschirm zeigt eine zusätzliche Adresse mit dem Abzeichen **Kabelverbindung**, die auf `.local` endet.
4. Öffne auf dem Mac Finder > **Gehe zu > Mit Server verbinden** (**⌘K**) und gib diese `.local`-Adresse ein (sie funktioniert sowohl für die Browser- als auch für die Computer-Verbindung).
5. Dein Gerät öffnet sich über das Kabel - schneller als Wi-Fi, und die Daten erreichen niemals den Router oder das Internet.

Hinweise:

- Verwende den **`.local`-Namen**, nicht eine IP-Adresse (IP-Adressen funktionieren nur über Wi-Fi) und niemals `localhost`.
- Der Weg über Kabel gilt **nur für den Mac**. Windows-PCs und Android-Geräte müssen Wi-Fi verwenden.
- Du kannst Dateien auch mit dem Finder auf einem Mac oder mit der App Apple-Geräte (bzw. iTunes) unter Windows in den Everdisk-Ordner ziehen, über die standardmäßige iOS-Dateifreigabe.

## Nächste Schritte

- [Zugriff & Privatsphäre](/docs/guide/everdisk/everdisk-guide-access) - richte ein Passwort ein, erlaube Uploads, blockiere ein Gerät.
- [Fotos, Musik & Video](/docs/guide/everdisk/everdisk-guide-media) - teile deine gesamte Bibliothek und lege die Qualität fest.
- [Mit Servern verbinden](/docs/guide/everdisk/everdisk-guide-devices) - erreiche andere Geräte von Everdisk aus.
