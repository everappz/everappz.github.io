---
title: "Zugriff & Privatsphäre"
date: 2026-08-20
description: "Halte dein Teilen in Everdisk sicher: schütze den Zugriff mit Login und Passwort, verschlüssele die SMB-Verbindung mit SMB3 (AES), steuere mit der Dateibearbeitung, ob verbundene Geräte hochladen, umbenennen und löschen dürfen, blockiere unbekannte Geräte, wähle zwischen Papierkorb und endgültigem Löschen und verstehe, warum alles in deinem lokalen Netzwerk bleibt."
keywords: ["Everdisk Passwortschutz", "SMB-Verschlüsselung", "SMB3 AES Verschlüsselung", "Dateibearbeitung Schalter", "Gerät blockieren", "blockierte Geräte", "Dateien endgültig löschen", "nur lokales Netzwerk", "privates Teilen von Dateien", "DLNA kein Passwort", "Netzwerksicherheit"]
tags: ["everdisk", "guide", "access", "privacy", "security"]
readingTime: 8
---


Everdisk behält deine Dateien in deinem eigenen Netzwerk und gibt dir einfache Kontrollen darüber, wer sie erreichen kann und was er damit tun darf. Diese Kontrollen findest du unter **Einstellungen > Teilen > Zugriff**, dazu einige verwandte Einstellungen im Dateimanager.

## Zugriff mit Login und Passwort schützen

Standardmäßig kann jeder im selben Netzwerk, der deine Adresse hat, deine geteilten Dateien öffnen. Um eine Anmeldung zu verlangen:

1. Gehe zu **Einstellungen > Teilen > Zugriff**.
2. Gib einen **Anmeldename** und ein **Passwort** ein.
3. Nun fragen die Verbindungen **Browser (HTTP)**, **Computer (WebDAV)**, **Computer (Erweitert) (SMB)** und **Andere Apps und Geräte (FTP)** alle nach diesen Angaben, bevor sie deine Dateien anzeigen.

Lasse beide Felder für offenen Zugriff leer. Dein Passwort wird sicher im Schlüsselbund des Geräts gespeichert.

> **DLNA ist immer offen.** Die Verbindung TV & Media Center (DLNA) lässt sich nicht mit einem Passwort schützen, daher kann jedes Gerät im selben Wi-Fi deine geteilten Medien durchsuchen, sobald sie aktiviert ist. Schalte sie aus, wenn du nur geschützte Verbindungen möchtest, und teile nur in Netzwerken, denen du vertraust.

## Die SMB-Verbindung verschlüsseln (SMB3 / AES)

Ein Login und ein Passwort steuern, **wer** sich verbinden kann, aber die Daten selbst wandern bei den meisten Verbindungen weiterhin unverschlüsselt. **SMB ist die einzige Verbindung, die Everdisk verschlüsseln kann** und die jede Übertragung so verschlüsselt, dass niemand sonst im selben Netzwerk sie lesen kann.

So aktivierst du sie:

1. Lege wie oben einen **Anmeldename** und ein **Passwort** fest - verschlüsselte Verbindungen können nicht anonym sein.
2. Gehe zu **Einstellungen > Teilen** und aktiviere **SMB-Verschlüsselung anfordern**.
3. **Stoppe und starte** das Teilen erneut, damit die Änderung wirksam wird.

Jede SMB-Übertragung wird dann mit **SMB3-Verschlüsselung (AES)** geschützt. Das verbindende Gerät muss SMB3 unterstützen - der Finder auf einem modernen Mac oder **Windows 10 und neuer**. Das ist eine gute Wahl in Wi-Fi, dem du nicht voll vertraust. SMB-Verschlüsselung ist eine Premium-Funktion.

## Bearbeiten erlauben oder verbieten (Dateibearbeitung)

Der Schalter **Dateibearbeitung** steuert, ob verbundene Geräte deine Dateien nur ansehen oder auch ändern dürfen.

- **Ein** (Standard): verbundene Geräte können deine geteilten Dateien **hochladen, umbenennen und löschen** - so funktioniert dein Gerät wie ein echtes Netzlaufwerk in beide Richtungen.
- **Aus**: deine geteilten Dateien sind **schreibgeschützt**. Andere können ansehen und herunterladen, aber nichts hinzufügen oder ändern.

Das Aktivieren zeigt eine kurze Warnung an, weil es anderen erlaubt, deine Dateien zu ändern. Solange es aktiv ist, trägt es das Abzeichen **Wichtig**.

## Ein Gerät blockieren

Wenn du ein Gerät siehst, das du nicht kennst:

1. Finde es auf dem Teilen-Bildschirm unter **Wer ist verbunden**.
2. Tippe auf seine Schaltfläche für weitere Aktionen und wähle **Dieses Gerät blockieren**.

Blockierte Geräte werden unter **Einstellungen > Teilen > Zugriff > Blockierte Geräte** aufgelistet, wo du eines **entsperren** oder **Alle Geräte entsperren** kannst. Das Blockieren folgt dem Gerät, selbst wenn sich seine Netzwerkadresse ändert (für die Verbindungen Browser, Computer und TV).

## Papierkorb vs. endgültiges Löschen

Wenn eine Datei gelöscht wird - von dir im Dateimanager oder von einem verbundenen Gerät - wandert sie normalerweise in einen wiederherstellbaren **Papierkorb**, sodass du sie zurückholen kannst.

Wenn du es vorziehst, dass Dateien sofort und ohne Wiederherstellung entfernt werden, aktiviere **Dateien endgültig löschen** unter **Einstellungen > Dateimanager > Dateien werden gelöscht**. Dies ist standardmäßig deaktiviert. **Es betrifft den Dateimanager auf dem Gerät** und **über das Netzwerk vorgenommene Löschungen**; es ändert nicht, wie die System-Fotomediathek oder Musikmediathek mit dem Löschen umgeht.

## Alles bleibt lokal

Everdisk teilt nur über dein **lokales Netzwerk** - nichts wird ins Internet hochgeladen und es gibt kein Cloud-Konto dazwischen. Ein paar Dinge sind wissenswert:

- Everdisk benötigt die iOS-Berechtigung **Lokales Netzwerk**, damit nahegelegene Geräte es finden können. Ist diese Berechtigung deaktiviert, erklärt ein Hinweis, wie du sie in der iOS-Einstellungen-App wieder aktivierst.
- Für die größte Privatsphäre teile nur, während du in einem **privaten oder Heim-Wi-Fi** bist, dem du vertraust, und sei in öffentlichem Wi-Fi vorsichtig. Login und Passwort helfen, sind aber kein Ersatz für ein vertrauenswürdiges Netzwerk.
- Die **allerprivateste Option ist ein USB-Kabel zu einem Mac** - die Daten laufen direkt über das Kabel und erreichen niemals den Router oder das Internet. Siehe [Deine Geräte verbinden](/docs/guide/everdisk/everdisk-guide-connect).

## Nächste Schritte

- [Teilen](/docs/guide/everdisk/everdisk-guide-sharing) - wähle aus, was du teilst, und starte das Teilen.
- [Einstellungen](/docs/guide/everdisk/everdisk-guide-settings) - alle Einstellungen für Zugriff und Dateimanager an einem Ort.
