---
title: "FTP-Server auf iPhone & iPad für Dateiübertragungen einrichten"
description: "Verwandle dein iPhone oder iPad mit Everdisk in einen FTP-Server und übertrage Dateien über Wi-Fi von einem Mac, Windows-PC, Linux, Android, einer FTP-App wie FileZilla oder einem weiteren iPhone. Komplette Einrichtung, die ftp-Adresse und der Port, Gastzugriff und die Verbindung Schritt für Schritt für jedes Gerät."
date: 2026-09-19
tags: ["everdisk", "ftp", "dateiübertragung", "filezilla", "cyberduck", "iphone", "ipad", "mac", "windows", "wifi"]
keywords: ["FTP Server iPhone", "FTP Server iPad", "FTP auf iPhone einrichten", "iphone ftp server app", "FileZilla mit iPhone verbinden", "Cyberduck iPhone FTP", "Dateien vom iPhone per FTP übertragen", "ftp iphone zu computer", "ftp iphone zu iphone", "von Windows mit iPhone-FTP verbinden", "ftp Adresse Port iphone", "anonymes ftp iphone", "Dateien vom iphone per ftp teilen", "iphone ftp für Kamera nas"]
readingTime: 9
---

{{< ls-author-byline >}}

FTP ist der alte Zuverlässige der Dateiübertragung. Es gibt es seit Jahrzehnten, und genau deshalb ist es so nützlich: fast alles, was mit einem Server sprechen kann, versteht es. Kameras, Smart-TVs, Router, Netzlaufwerke, Automatisierungswerkzeuge und jede Desktop-FTP-App sprechen FTP. Mit [Everdisk](/products/everdisk) kannst du einen FTP-Server auf deinem iPhone oder iPad betreiben, sodass das Handy zu einem Ort wird, mit dem sich diese Geräte und Apps verbinden und zu dem sie Dateien verschieben können.

Greife zu FTP, wenn die anderen Optionen nicht passen, zum Beispiel bei einem älteren Gerät oder einer App, die sich nur über FTP verbinden kann. Diese Anleitung behandelt die Einrichtung und wie du dich von einem Mac, Windows, einer FTP-App, Linux, Android und einem zweiten iPhone verbindest.

## Was du brauchst

- Ein iPhone oder iPad mit installiertem [Everdisk](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8).
- Einen Computer, eine App oder ein Gerät im **selben Wi-Fi-Netzwerk**.
- Die Dateien, die du teilen willst, im Everdisk-Ordner Dokumente oder in Ordnern, die du hinzufügst.

## Den FTP-Server in Everdisk einrichten

### Schritt 1: Wähle aus, was geteilt wird und lege den Zugriff fest

Öffne Everdisk, gehe zum Tab **Teilen** und tippe auf **Was geteilt wird**. Der Ordner Dokumente wird standardmäßig geteilt. Füge mehr mit **Ordner hinzufügen** und **Datei hinzufügen** hinzu.

Öffne **Einstellungen**, dann **Teilen**, dann **Zugriff**. Aktiviere **Dateibearbeitung**, wenn du willst, dass Leute hochladen, umbenennen und löschen können, oder deaktiviere sie, um nur Downloads zu erlauben. Lege einen **Anmeldename** und ein **Passwort** fest, wenn du eine Anmeldung willst, oder lass sie leer, damit sich jeder als Gast verbinden kann.

### Schritt 2: Den FTP-Server einschalten

Gehe zu **Einstellungen**, dann **Teilen**, dann **Verbindungen** und aktiviere **Andere Apps und Geräte**. Das ist der FTP-Server (er trägt die Kennzeichnung FTP).

### Schritt 3: Teilen starten und die Adresse notieren

Kehre zum Tab **Teilen** zurück und tippe auf **Start**. Der Abschnitt **So verbindest du dich** zeigt die FTP-Adresse. Sie sieht so aus:

```
ftp://192.168.1.20:2121
```

Die Zahl nach dem Doppelpunkt ist der **Port**, der standardmäßig **2121** ist. Der erste Teil ist die Adresse deines iPhones im Wi-Fi, deiner wird also anders sein. Halte Everdisk auf dem Bildschirm offen, während ein Gerät verbunden ist.

## Von einem Mac verbinden

1. Öffne den **Finder**, wähle **Gehe zu**, dann **Mit Server verbinden** (oder drücke **Command und K**).
2. Gib die in Everdisk angezeigte FTP-Adresse ein, zum Beispiel `ftp://192.168.1.20:2121`.
3. Klicke auf **Verbinden**, dann wähle **Gast** oder gib deinen **Anmeldename** und dein **Passwort** ein.

Der Finder bindet die FTP-Freigabe ein, sodass du Dateien durchsuchen und auf deinen Mac kopieren kannst. Beachte, dass der Finder FTP schreibgeschützt öffnet. Wenn du von einem Mac hochladen willst, nutze eine FTP-App wie unten beschrieben.

## Von Windows verbinden

1. Öffne den **Datei-Explorer** und klicke oben auf die Adressleiste.
2. Gib die FTP-Adresse aus Everdisk ein, zum Beispiel `ftp://192.168.1.20:2121`, und drücke **Enter**.
3. Gib deinen **Anmeldename** und dein **Passwort** ein, falls du eines festgelegt hast, oder fahre als Gast fort.

Die geteilten Dateien erscheinen im Fenster und du kannst sie auf deinen PC kopieren.

## Mit einer FTP-App verbinden (FileZilla, Cyberduck)

Für Uploads und volle Kontrolle ist eine FTP-App das beste Werkzeug. **FileZilla** und **Cyberduck** sind kostenlos und laufen unter Windows, Mac und Linux.

1. Öffne die App und erstelle eine neue Verbindung.
2. Setze den **Host** auf die Wi-Fi-Adresse deines iPhones und den **Port** auf **2121**.
3. Gib für das Login deinen **Anmeldename** und dein **Passwort** ein oder wähle **Anonymous**, falls du keines festgelegt hast.
4. Verbinde dich und ziehe Dateien in beide Richtungen (Uploads brauchen aktivierte Dateibearbeitung).

## Von Linux verbinden

1. Öffne deinen Dateimanager und wähle **Mit Server verbinden** oder **Andere Orte**.
2. Gib die Adresse ein, zum Beispiel `ftp://192.168.1.20:2121`.
3. Verbinde dich als Gast oder mit deinem Login.

Du kannst auch jeden Linux-FTP-Client vom Terminal nutzen und ihn auf denselben Host und Port 2121 richten.

## Von Android verbinden

Android hat keinen System-FTP-Browser, nutze also eine App:

1. Installiere einen FTP-Client wie **AndFTP**, **FTPCafe** oder einen Dateimanager mit FTP-Unterstützung wie **Solid Explorer**.
2. Füge eine Verbindung mit dem Host, **Port 2121** und deinem Login oder Anonymous hinzu.
3. Durchsuche und übertrage.

## Von einem weiteren iPhone oder iPad verbinden

Die iOS-App Dateien enthält keinen FTP-Client, nutze also eine der folgenden Möglichkeiten auf dem zweiten Gerät:

- **Everdisks eigener Tab Geräte.** Öffne Everdisk, gehe zu **Geräte**, tippe auf **Neue Verbindung**, wähle **FTP** und gib die Adresse ein, zum Beispiel `ftp://192.168.1.20:2121`. Das ist der einfachste Weg.
- **Eine dedizierte FTP-App** für iOS, mit demselben Host, Port 2121 und Login.

## Andere Geräte verbinden: Kameras, TVs, Router und NAS

Hier glänzt FTP. Viele Geräte haben einen eingebauten FTP-Client, der Dateien senden oder abrufen kann:

- **Kameras**, die Fotos über FTP hochladen, können sie direkt an dein iPhone senden.
- **Smart-TVs, Router, NAS-Boxen und Automatisierungswerkzeuge**, die FTP unterstützen, können sich auf dieselbe Weise verbinden.

Richte sie auf die Wi-Fi-Adresse deines iPhones, Port **2121** und dein Login (oder Anonymous), mit der in Everdisk angezeigten Adresse.

## Nur lesen oder lesen und schreiben

Der Schalter **Dateibearbeitung** in Einstellungen, Teilen, Zugriff steuert das. Aktiviert lässt Leute hochladen, umbenennen und löschen. Deaktiviert bedeutet, dass sie nur herunterladen können. Wähle Nur lesen, wenn du Dateien austeilst und nicht willst, dass etwas auf deinem Handy geändert wird.

## So nutzen Menschen das im Alltag

- **FileZilla mit deinem iPhone verbinden** und eine Reihe von Dateien in einem Rutsch auf das Handy schieben.
- **Eine alte App oder ein Gerät, das nur FTP spricht**, deine Dateien erreichen lassen, wenn nichts anderes sich verbinden will.
- **Fotos von einer Kamera empfangen**, die über FTP hochlädt.
- **Dateien zwischen einem iPhone und einem iPad verschieben** über Everdisks Tab Geräte auf dem empfangenden Gerät.

## Ein paar Tipps

- Halte Everdisk offen, während ein Gerät verbunden ist, da iOS Hintergrund-Apps nach einer Weile pausiert.
- Um von einem Mac hochzuladen, nutze FileZilla oder Cyberduck statt des Finders, denn der Finder öffnet FTP schreibgeschützt.
- Lass das Login für die breiteste Kompatibilität leer und verbinde dich dann als Anonymous, was die meisten FTP-Clients anbieten.
- FTP verschlüsselt seinen Datenverkehr nicht. In einem Netzwerk, dem du nicht vertraust, nutze stattdessen den [SMB-Server mit Verschlüsselung](/docs/howto/how-to-set-up-smb-server-on-iphone-ipad-for-file-sharing/).

## Häufig gestellte Fragen

{{% ls-details title="Was sind die FTP-Adresse und der Port für mein iPhone?" closed="true" %}}
Nachdem du das Teilen gestartet hast, zeigt Everdisk die Adresse auf dem Teilen-Bildschirm. Sie sieht aus wie ftp://192.168.1.20:2121. Die 2121 ist der Port, den Everdisk für FTP nutzt, und der erste Teil ist die Adresse deines iPhones im Wi-Fi, deiner wird also anders sein.
{{% /ls-details %}}

{{% ls-details title="Wie verbinde ich FileZilla oder Cyberduck mit meinem iPhone?" closed="true" %}}
Öffne die App und erstelle eine neue Verbindung. Setze den Host auf die Wi-Fi-Adresse deines iPhones und den Port auf 2121. Gib deinen Anmeldename und dein Passwort ein oder wähle Anonymous, falls du in Everdisk keines festgelegt hast. Verbinde dich, und du kannst Dateien in beide Richtungen ziehen, wenn Dateibearbeitung aktiviert ist.
{{% /ls-details %}}

{{% ls-details title="Kann ich mich von Windows mit meinem iPhone-FTP verbinden?" closed="true" %}}
Ja. Öffne den Datei-Explorer, klicke auf die Adressleiste, gib die FTP-Adresse aus Everdisk ein (zum Beispiel ftp://192.168.1.20:2121) und drücke Enter. Gib dein Login ein, falls du eines festgelegt hast, oder fahre als Gast fort. Für Uploads und mehr Kontrolle nutze stattdessen eine FTP-App wie FileZilla.
{{% /ls-details %}}

{{% ls-details title="Brauche ich ein Login für FTP?" closed="true" %}}
Nein, ein Login ist optional. Lass Anmeldename und Passwort in Einstellungen, Teilen, Zugriff leer und verbinde dich als Anonymous, was die meisten FTP-Clients anbieten. Lege ein Login fest, wenn du willst, dass sich Verbindungen zuerst anmelden.
{{% /ls-details %}}

{{% ls-details title="Warum kann ich über FTP nur herunterladen und nicht hochladen?" closed="true" %}}
Zwei Gründe sind häufig. Erstens muss der Schalter Dateibearbeitung in Einstellungen, Teilen, Zugriff aktiviert sein, um Uploads, Umbenennungen und Löschungen zu erlauben. Zweitens öffnet der Mac-Finder FTP schreibgeschützt, nutze also eine FTP-App wie FileZilla oder Cyberduck, wenn du hochladen willst.
{{% /ls-details %}}

{{% ls-details title="Kann ich FTP zwischen zwei iPhones nutzen?" closed="true" %}}
Ja. Starte den FTP-Server auf dem ersten iPhone. Öffne auf dem zweiten Everdisk, gehe zum Tab Geräte, tippe auf Neue Verbindung, wähle FTP und gib die auf dem ersten Handy angezeigte Adresse ein. Eine dedizierte FTP-App für iOS funktioniert ebenfalls, da die iOS-App Dateien keinen FTP-Client enthält.
{{% /ls-details %}}

{{% ls-details title="Ist FTP sicher?" closed="true" %}}
Einfaches FTP verschlüsselt seinen Datenverkehr nicht, behandle es also als Werkzeug für Netzwerke, denen du vertraust, wie dein Heim-Wi-Fi. In einem Netzwerk, das du nicht kontrollierst, nutze den SMB-Server mit aktivierter Option SMB-Verschlüsselung anfordern, die jede Übertragung schützt.
{{% /ls-details %}}

{{% ls-details title="Welche Geräte können sich über FTP verbinden?" closed="true" %}}
Fast alles mit einem FTP-Client. Das umfasst Mac-, Windows- und Linux-Computer, FTP-Apps wie FileZilla und Cyberduck, Android-Dateimanager und Hardware wie Kameras, Smart-TVs, Router, NAS-Boxen und Automatisierungswerkzeuge. Diese breite Reichweite ist der Hauptgrund, FTP zu wählen.
{{% /ls-details %}}

{{% ls-details title="Warum ist meine FTP-Verbindung abgebrochen?" closed="true" %}}
Dein iPhone ist der Server, und iOS pausiert Apps, die zu lange im Hintergrund bleiben. Halte Everdisk auf dem Bildschirm offen, während ein Gerät verbunden ist, und schließe bei langen Übertragungen den Strom an. Stelle außerdem sicher, dass beide Geräte noch im selben Wi-Fi sind.
{{% /ls-details %}}

{{% ls-details title="Ist Everdisk kostenlos?" closed="true" %}}
Ja, Everdisk ist ein kostenloser Download und der FTP-Server ist enthalten. Ein optionaler einmaliger Premium-Kauf fügt Extras hinzu, etwa individuelle Ports und Foto- und Videokonvertierung. Du kannst FTP einrichten und Dateien übertragen, ohne zu zahlen.
{{% /ls-details %}}

Bereit, es auszuprobieren? [Lade Everdisk aus dem App Store](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) und verbinde deinen ersten FTP-Client in wenigen Minuten. Fragen oder Feedback? Schreib uns an **support@everappz.com**.
