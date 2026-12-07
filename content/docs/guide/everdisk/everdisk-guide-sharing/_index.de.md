---
title: "Teilen"
date: 2026-08-20
description: "Erfahre, wie das Teilen in Everdisk funktioniert: Tippe auf Start, um dein iPhone oder iPad in ein drahtloses Laufwerk zu verwandeln, wähle aus, was du teilst (Dateien, Ordner, Fotos und Musik), betreibe die fünf Server (DLNA, HTTP, WebDAV, SMB, FTP), verschlüssele die SMB-Verbindung mit SMB3 (AES), lies die Verbindungsadressen ab, sieh, wer verbunden ist, und halte das Teilen über Wi-Fi oder ein USB-Kabel am Laufen."
keywords: ["Everdisk Teilen", "drahtloses Laufwerk iPhone", "Teilen starten", "Dateien teilen iPhone", "Fotos über Netzwerk teilen", "DLNA HTTP WebDAV FTP", "was teilen", "wie verbinden", "App geöffnet lassen", "Teilen über Wi-Fi oder USB-Kabel"]
tags: ["everdisk", "guide", "sharing"]
readingTime: 9
---


Der Tab **Teilen** ist das Herzstück von Everdisk. Hier verwandelst du dein iPhone oder iPad in ein drahtloses Laufwerk, wählst genau aus, was du teilen möchtest, und erhältst die Adressen, über die sich andere Geräte verbinden. Das ist der erste Tab, den du siehst, wenn du die App öffnest.

## Teilen starten und stoppen

In der Mitte des Teilen-Bildschirms befindet sich eine große runde Schaltfläche.

- Tippe auf **Start**, um alle aktivierten Server auf einmal online zu bringen. Die Schaltfläche zeigt zuerst **Startet…** und dann **Stopp**, sobald das Teilen aktiv ist.
- Tippe auf **Stopp**, um alles wieder offline zu nehmen. Verbundene Geräte werden getrennt.

Während das Teilen läuft, sind deine ausgewählten Dateien, Fotos und Musik für jedes Gerät im selben Netzwerk verfügbar, das sich über eine der fünf Methoden unten verbindet.

> Das Teilen läuft nur, solange die App geöffnet ist. Weiter unten auf dieser Seite unter **Die App geöffnet lassen** erfährst du, warum das so ist und wie du große Übertragungen am Laufen hältst.

## Wähle aus, was du teilst

Bevor du startest, tippe auf die Überschrift **Was geteilt wird**, um drei Gruppen zu öffnen. Du kannst sie beliebig kombinieren und musst mindestens eine Sache auswählen, bevor das Teilen starten kann.

**Dateien und Ordner**

- Der eigene Ordner **Dokumente** deiner App wird standardmäßig geteilt. Wenn du möchtest, kannst du das Teilen deaktivieren.
- Tippe auf **Ordner hinzufügen**, um einen Ordner von einer beliebigen Stelle deines Geräts zu teilen, oder auf **Datei hinzufügen**, um einzelne Dateien zu teilen.
- Jedes geteilte Element hat eine Schaltfläche **Infos** und eine Schaltfläche **Freigabe beenden**.

**Fotos und Videos**

- Aktiviere **Zugriff auf die gesamte Fotomediathek erlauben**, um deine komplette Foto- und Videobibliothek zu teilen, oder
- Tippe auf **Fotos hinzufügen**, um gezielt nur die Fotos und Videos auszuwählen, die du teilen möchtest.

**Musik**

- Aktiviere **Zugriff auf die gesamte Musikmediathek erlauben**, um deine komplette Musikbibliothek zu teilen, oder
- Tippe auf **Titel hinzufügen**, um nur ausgewählte Songs zu teilen.
- Titel, die geschützt sind (DRM) oder nur in der Cloud liegen, können nicht geteilt werden.

Wenn du zu starten versuchst, ohne etwas ausgewählt zu haben, zeigt Everdisk den Hinweis **Nichts zum Teilen** an. Wenn du änderst, was geteilt wird, während das Teilen läuft, **stoppe und starte erneut**, damit die Änderung wirksam wird.

## Die fünf Server

Everdisk teilt denselben Inhalt gleichzeitig auf fünf Arten. Jede ist für einen anderen Gerätetyp gedacht, und jede lässt sich unter **Einstellungen > Teilen > Verbindungen** ein- oder ausschalten. Standardmäßig sind alle fünf aktiv.

- **TV & Media Center (DLNA)** - für Smart-TVs und Media-Player. Sie finden dein Gerät von selbst und zeigen deine Fotos, Videos und Musik mit Vorschaubildern an.
- **Browser (HTTP)** - für jedes Telefon, Tablet oder jeden Computer. Die andere Person öffnet einen Link im Webbrowser, um deine Dateien zu durchsuchen und herunterzuladen. Nichts zu installieren.
- **Computer (WebDAV)** - für einen Mac, Windows-PC oder Linux-Rechner. Dein Gerät erscheint als ganz normales Netzlaufwerk, sodass du Dateien in beide Richtungen ziehen kannst.
- **Computer (Erweitert) (SMB)** - ein Netzlaufwerk für Mac, Windows und Linux. Auf einem Mac erscheint es von selbst in der Finder-Seitenleiste; unter Windows öffnest du es im Datei-Explorer mit einer `smb://`-Adresse. Es ist die einzige Verbindung, die du **verschlüsseln** kannst, mit SMB3-Verschlüsselung (AES).
- **Andere Apps und Geräte (FTP)** - für Datei-Apps und erfahrene Nutzer, die FTP beherrschen.

Schritt-für-Schritt-Anleitungen zum Verbinden für jeden Typ findest du unter [Deine Geräte verbinden](/docs/guide/everdisk/everdisk-guide-connect).

## Verbinden und Verbindungsadressen

Nachdem du auf Start getippt hast, zeigt der Abschnitt **So verbindest du dich** für jeden aktiven Server eine Karte mit der genauen **Adresse**, die du auf dem anderen Gerät eingeben musst. Jede Adresse lässt sich leicht kopieren - tippe sie an, um sie zu kopieren, nutze die Schaltfläche **Teilen**, um sie zu versenden, oder tippe auf die Schaltfläche **Info (ⓘ)** für ausführliche Anleitungen pro Protokoll.

- Die DLNA-Karte zeigt eine Geräteadresse, die auf `/device-desc.xml` endet, für Player, die danach fragen.
- Wenn dein Gerät per Kabel an einen Mac angeschlossen ist, erscheint eine zusätzliche Adresse mit dem Abzeichen **Kabelverbindung**, die den `.local`-Namen deines Geräts verwendet.

Du kannst die Adresse auch als **QR-Code** öffnen, damit die Kamera eines anderen Geräts direkt dorthin springt.

## Wer ist verbunden

Der Abschnitt **Wer ist verbunden** listet in Echtzeit die Geräte auf, die aktuell mit dir verbunden sind. Tippe neben einem beliebigen Gerät auf die Schaltfläche für weitere Aktionen, um **Dieses Gerät blockieren** zu wählen, falls du es nicht kennst. Blockierte Geräte werden unter [Zugriff & Privatsphäre](/docs/guide/everdisk/everdisk-guide-access) verwaltet.

## Dein Gerätename und Avatar

Jedes Gerät hat einen freundlichen Namen (wie "Speedy-Hare") und einen farbigen Avatar. Das ist der Name, den ein TV, Computer oder eine andere App im Netzwerk für dein Gerät anzeigt, damit es leicht zu erkennen ist. Du kannst den Namen und Avatar kostenlos neu generieren oder mit Premium einen eigenen Namen, ein eigenes Symbol oder einen Foto-Avatar festlegen. Siehe [Einstellungen](/docs/guide/everdisk/everdisk-guide-settings).

## Teilen über Wi-Fi oder ein USB-Kabel

Das Teilen kann in zwei Situationen laufen:

- **Über Wi-Fi** - dein Gerät und die anderen Geräte befinden sich im selben Wi-Fi-Netzwerk.
- **Über ein USB-Kabel** - dein Gerät ist per Kabel an einen **Mac** angeschlossen, sogar dann, wenn überhaupt kein Wi-Fi vorhanden ist. Das ist schneller als Wi-Fi und funktioniert weiterhin im Flugzeug, im Hotel oder in einem gesperrten Netzwerk.

Wenn weder Wi-Fi noch ein Kabel verfügbar ist, ist die Schaltfläche **Start** deaktiviert und der Hinweis **Keine Wi-Fi-Verbindung** erscheint. Bricht die Verbindung während des Teilens ab, stoppt Everdisk das Teilen automatisch und weist dich darauf hin. Tippe auf die Info-Schaltfläche eines dieser Hinweise für eine ausführliche Erklärung.

## Die App geöffnet lassen

Da dein iPhone oder iPad als Server fungiert, **funktioniert das Teilen nur, solange Everdisk auf dem Bildschirm geöffnet ist**. Wenn du die App schließt oder das Gerät längere Zeit sperrst, kann das System die App pausieren und das Teilen stoppt.

Bei großen Übertragungen:

- Halte Everdisk geöffnet und im Vordergrund.
- Schließe dein Gerät an den Strom an.
- Stelle in der iOS-Einstellungen-App **Automatische Sperre** auf **Nie**, während du überträgst.

Du kannst **Vor dem Trennen benachrichtigen** (unter Einstellungen > Teilen) aktivieren, damit Everdisk dich daran erinnert, die App erneut zu öffnen, bevor das System sie aussetzt. Tippe auf die Info-Schaltfläche im Banner **Die App geöffnet lassen** für weitere Details.

## Nächste Schritte

- [Deine Geräte verbinden](/docs/guide/everdisk/everdisk-guide-connect) - verbinde einen TV, Computer, Browser, ein Telefon oder ein USB-Kabel.
- [Zugriff & Privatsphäre](/docs/guide/everdisk/everdisk-guide-access) - richte ein Passwort ein und steuere das Bearbeiten.
- [Einstellungen](/docs/guide/everdisk/everdisk-guide-settings) - schalte Server ein oder aus und passe die Qualität an.
