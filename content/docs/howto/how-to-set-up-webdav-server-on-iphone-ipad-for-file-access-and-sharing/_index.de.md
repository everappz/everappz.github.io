---
title: "WebDAV-Server auf iPhone & iPad für Dateizugriff & Teilen einrichten"
description: "Verwandle dein iPhone oder iPad mit Everdisk in einen WebDAV-Server und binde es über Wi-Fi als Netzlaufwerk im Mac-Finder, im Windows-Datei-Explorer, unter Linux, Android oder auf einem weiteren iPhone ein. Komplette Einrichtung, die WebDAV-Adresse und der Port und die Verbindung Schritt für Schritt für jedes Gerät."
date: 2026-09-19
tags: ["everdisk", "webdav", "netzlaufwerk", "dateien teilen", "iphone", "ipad", "mac", "windows", "linux", "wifi"]
keywords: ["WebDAV Server iPhone", "WebDAV Server iPad", "WebDAV auf iPhone einrichten", "iPhone als Netzlaufwerk einbinden", "iPhone WebDAV mit Mac Finder verbinden", "WebDAV Windows Datei-Explorer iPhone", "iphone Netzlaufwerk Windows", "WebDAV Linux iPhone", "auf iPhone-Dateien vom Computer zugreifen", "webdav iphone zu iphone", "Dateien vom iPhone per WebDAV teilen", "Netzlaufwerk iphone einbinden", "Dateien per webdav vom iphone übertragen", "webdav Adresse Port iphone"]
readingTime: 9
---

{{< ls-author-byline >}}

WebDAV verwandelt einen Ordner in ein Netzlaufwerk, das ein Computer in seinem normalen Dateimanager öffnen kann. Es läuft über dasselbe Web-Protokoll, das dein Browser nutzt, weshalb es ohne spezielle Treiber gut zwischen Mac, Windows und Linux funktioniert. Mit [Everdisk](/products/everdisk) kannst du einen WebDAV-Server auf deinem iPhone oder iPad betreiben, sodass das Handy als Laufwerk erscheint, das du von fast jedem Computer durchsuchen, von dem du kopieren und auf das du kopieren kannst.

WebDAV ist die beste Wahl, wenn Windows im Spiel ist, denn der Windows-Datei-Explorer verbindet sich sauber damit. Diese Anleitung behandelt die Einrichtung und wie du dich von einem Mac, Windows, Linux, Android und einem zweiten iPhone verbindest.

## Was du brauchst

- Ein iPhone oder iPad mit installiertem [Everdisk](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8).
- Einen Computer oder ein weiteres Gerät im **selben Wi-Fi-Netzwerk**.
- Die Dateien, die du teilen willst, im Everdisk-Ordner Dokumente oder in Ordnern, die du hinzufügst.

## Den WebDAV-Server in Everdisk einrichten

### Schritt 1: Wähle aus, was geteilt wird und lege den Zugriff fest

Öffne Everdisk, gehe zum Tab **Teilen** und tippe auf **Was geteilt wird**. Der Ordner Dokumente wird standardmäßig geteilt. Füge mehr mit **Ordner hinzufügen** und **Datei hinzufügen** hinzu.

Öffne **Einstellungen**, dann **Teilen**, dann **Zugriff**. Aktiviere **Dateibearbeitung**, wenn du willst, dass verbundene Computer Dateien auf dein Handy kopieren und umbenennen oder löschen können, oder deaktiviere sie für ein schreibgeschütztes Laufwerk. Lege hier einen **Anmeldename** und ein **Passwort** fest, wenn du eine Anmeldung willst, oder lass sie für Gastzugriff leer.

### Schritt 2: Den WebDAV-Server einschalten

Gehe zu **Einstellungen**, dann **Teilen**, dann **Verbindungen** und aktiviere **Computer**. Das ist der WebDAV-Server (er trägt die Kennzeichnung WebDAV).

### Schritt 3: Teilen starten und die Adresse notieren

Kehre zum Tab **Teilen** zurück und tippe auf **Start**. Der Abschnitt **So verbindest du dich** zeigt die WebDAV-Adresse. Sie sieht so aus:

```
http://192.168.1.20:8080
```

Die Zahl nach dem Doppelpunkt ist der **Port**, der standardmäßig **8080** ist. Der erste Teil ist die Adresse deines iPhones im Wi-Fi, deiner wird also abweichen. Halte Everdisk auf dem Bildschirm offen, während ein Gerät verbunden ist.

## Von einem Mac verbinden

1. Öffne den **Finder**, wähle **Gehe zu**, dann **Mit Server verbinden** (oder drücke **Command und K**).
2. Gib die in Everdisk angezeigte WebDAV-Adresse ein, zum Beispiel `http://192.168.1.20:8080`.
3. Klicke auf **Verbinden**, dann wähle **Gast** oder gib deinen **Anmeldename** und dein **Passwort** ein.

Dein iPhone öffnet sich in einem Finder-Fenster und verhält sich wie ein normaler Ordner. Kopiere Dateien in beide Richtungen, wenn Dateibearbeitung aktiviert ist.

## Von Windows verbinden

Windows hat einen eingebauten WebDAV-Client, das funktioniert also aus dem Datei-Explorer.

1. Öffne den **Datei-Explorer**, klicke mit der rechten Maustaste auf **Dieser PC** in der Seitenleiste und wähle **Netzwerkadresse hinzufügen** (du kannst auch **Netzlaufwerk verbinden** nutzen).
2. Wenn nach der Adresse gefragt wird, gib dieselbe WebDAV-Adresse aus Everdisk ein, zum Beispiel `http://192.168.1.20:8080`, dann klicke auf **Weiter**.
3. Gib deinen **Anmeldename** und dein **Passwort** ein, falls du eines festgelegt hast.

Das Gerät erscheint dann unter Dieser PC als Netzwerkadresse, die du öffnen und von der du Dateien kopieren kannst. Wenn Windows sich beim ersten Mal weigert zu verbinden, stelle sicher, dass der Dienst **WebClient** läuft (suche im Startmenü nach Dienste, finde WebClient und setze ihn auf Starten), dann versuche es erneut.

## Von Linux verbinden

1. Öffne deinen Dateimanager und wähle **Mit Server verbinden** oder **Andere Orte**.
2. Gib die Adresse mit einem WebDAV-Präfix ein, zum Beispiel `dav://192.168.1.20:8080` (nutze `davs://` nur, wenn du TLS eingerichtet hast).
3. Verbinde dich als Gast oder gib dein Login ein.

## Von Android verbinden

Android hat keinen System-WebDAV-Browser, nutze also einen Dateimanager, der ihn unterstützt:

1. Installiere eine App wie **Solid Explorer** oder **CX File Explorer**.
2. Füge eine neue **WebDAV**-Verbindung hinzu.
3. Gib den Host und **Port 8080** ein, wähle das `http`-Schema und füge dein Login hinzu, falls du eines festgelegt hast.

## Von einem weiteren iPhone oder iPad verbinden

Die iOS-App Dateien enthält keinen WebDAV-Client, nutze also eine der folgenden Möglichkeiten:

- **Everdisks eigener Tab Geräte.** Öffne auf dem zweiten Gerät Everdisk, gehe zu **Geräte**, tippe auf **Neue Verbindung**, wähle **WebDAV** und gib die Adresse ein, zum Beispiel `http://192.168.1.20:8080`. Das ist der einfachste Weg und braucht nichts Zusätzliches.
- **Eine WebDAV-App** wie Documents by Readdle, die eine WebDAV-Verbindung mit derselben Adresse und demselben Login hinzufügen kann.

## Lieber ein schneller Link statt eines Laufwerks?

Wenn du nur schnell eine Datei greifen willst und überhaupt kein Laufwerk einbinden möchtest, aktiviere die Verbindung **Browser** in Einstellungen, Teilen, Verbindungen. Everdisk gibt dir dann eine Webadresse, die du in jedem Browser auf jedem Gerät öffnen kannst, um deine Dateien zu durchsuchen und herunterzuladen. Es ist der schnellste Weg, einem Windows-PC, einem Chromebook oder dem Handy eines Freundes eine Datei zu übergeben.

## Nur lesen oder lesen und schreiben

Der Schalter **Dateibearbeitung** in Einstellungen, Teilen, Zugriff entscheidet das. Aktiviert bedeutet, dass verbundene Computer hochladen, umbenennen und löschen können. Deaktiviert bedeutet, dass das Laufwerk schreibgeschützt ist, sodass andere deine Dateien ansehen und kopieren, aber nicht ändern können.

## So nutzen Menschen das im Alltag

- **Dateien von einem Windows-PC auf dein iPhone kopieren**, indem du es als Netzwerkadresse einbindest und sie hinüberziehst.
- **Fotos und Dokumente auf einen Laptop auslagern** mit dem Dateimanager, den du bereits kennst, ohne Kabel und ohne iTunes.
- **Ein Dokument direkt bearbeiten** von deinem Mac aus, indem du es direkt vom Handy öffnest und zurückspeicherst.
- **Einen Ordner zwischen einem iPhone und einem iPad verschieben** über Everdisks Tab Geräte auf dem empfangenden Gerät.

## Ein paar Tipps

- Halte Everdisk offen, während ein Gerät verbunden ist. Das Handy lange zu sperren kann die App pausieren.
- Wenn unter Windows die Verbindung fehlschlägt, starte den Dienst WebClient und versuche die Adresse erneut.
- WebDAV und SMB binden beide als Netzlaufwerk ein. Nutze WebDAV, wenn Windows im Spiel ist, und [SMB](/docs/howto/how-to-set-up-smb-server-on-iphone-ipad-for-file-sharing/), wenn du Finder-Geschwindigkeit und Verschlüsselung willst.
- Für schnellste Übertragungen halte die Foto- und Videoqualität in den Einstellungen auf Original.

## Häufig gestellte Fragen

{{% ls-details title="Was sind die WebDAV-Adresse und der Port für mein iPhone?" closed="true" %}}
Nachdem du das Teilen gestartet hast, zeigt Everdisk die Adresse auf dem Teilen-Bildschirm. Sie sieht aus wie http://192.168.1.20:8080. Die 8080 ist der Port, den Everdisk für WebDAV nutzt, und der erste Teil ist die Adresse deines iPhones im Wi-Fi, deiner wird also anders sein.
{{% /ls-details %}}

{{% ls-details title="Wie verbinde ich mich von Windows mit meinem iPhone-WebDAV?" closed="true" %}}
Öffne den Datei-Explorer, klicke mit der rechten Maustaste auf Dieser PC und wähle Netzwerkadresse hinzufügen oder Netzlaufwerk verbinden. Gib die WebDAV-Adresse aus Everdisk ein, zum Beispiel http://192.168.1.20:8080, dann gib dein Login ein, falls du eines festgelegt hast. Wenn Windows sich nicht verbindet, stelle sicher, dass der Dienst WebClient läuft (suche nach Dienste, finde WebClient, starte ihn) und versuche es erneut.
{{% /ls-details %}}

{{% ls-details title="Kann ich WebDAV zwischen zwei iPhones nutzen?" closed="true" %}}
Ja, aber die iOS-App Dateien hat keinen WebDAV-Client, nutze also Everdisk auf dem zweiten Gerät. Öffne den Tab Geräte, tippe auf Neue Verbindung, wähle WebDAV und gib die auf dem ersten Handy angezeigte Adresse ein. Eine WebDAV-App wie Documents by Readdle funktioniert ebenfalls.
{{% /ls-details %}}

{{% ls-details title="Braucht WebDAV ein Passwort?" closed="true" %}}
Nein, ein Login ist optional. Lass Anmeldename und Passwort in Einstellungen, Teilen, Zugriff für Gastzugriff leer oder lege sie fest, wenn du willst, dass sich Verbindungen anmelden.
{{% /ls-details %}}

{{% ls-details title="Können andere Leute meine Dateien über WebDAV ändern?" closed="true" %}}
Nur wenn du es erlaubst. Der Schalter Dateibearbeitung in Einstellungen, Teilen, Zugriff steuert das. Aktiviert lässt verbundene Geräte hochladen, umbenennen und löschen. Deaktiviert macht das Laufwerk schreibgeschützt, sodass andere ansehen und kopieren, aber nichts ändern können.
{{% /ls-details %}}

{{% ls-details title="WebDAV oder SMB, was ist der Unterschied?" closed="true" %}}
Beide binden dein iPhone als Netzlaufwerk ein. WebDAV läuft über das Web-Protokoll und verbindet sich sauber aus dem Windows-Datei-Explorer, was seine Hauptstärke ist. SMB ist die native Dateifreigabe auf Mac, Linux und NAS-Geräten, ist auf einem Mac meist schneller und ist die einzige Everdisk-Verbindung, die Übertragungen verschlüsseln kann. Everdisk kann beide gleichzeitig betreiben.
{{% /ls-details %}}

{{% ls-details title="Warum trennt sich mein WebDAV-Laufwerk?" closed="true" %}}
Dein iPhone ist der Server, und iOS pausiert Apps, die zu lange im Hintergrund bleiben. Halte Everdisk auf dem Bildschirm offen, während ein Gerät verbunden ist, und schließe bei langen Übertragungen den Strom an. Bestätige außerdem, dass beide Geräte noch im selben Wi-Fi sind.
{{% /ls-details %}}

{{% ls-details title="Kann ich mich über WebDAV ohne Wi-Fi verbinden?" closed="true" %}}
Ja, wenn du dein iPhone mit einem Kabel an einen Mac anschließt. Everdisk zeigt dann eine zusätzliche Kabelverbindungsadresse, die der verbundene Mac im Finder öffnen kann, was sogar ganz ohne Wi-Fi funktioniert. Über das Kabel kann nur dieser Mac das Gerät erreichen.
{{% /ls-details %}}

{{% ls-details title="Ist Everdisk kostenlos?" closed="true" %}}
Ja, Everdisk ist ein kostenloser Download und der WebDAV-Server ist enthalten. Ein optionaler einmaliger Premium-Kauf fügt Extras hinzu, etwa individuelle Ports und Foto- und Videokonvertierung. Du kannst WebDAV einrichten und Dateien teilen, ohne zu zahlen.
{{% /ls-details %}}

Bereit, es auszuprobieren? [Lade Everdisk aus dem App Store](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) und binde dein iPhone in wenigen Minuten als Laufwerk ein. Fragen oder Feedback? Schreib uns an **support@everappz.com**.
