---
title: "SMB-Server auf iPhone & iPad zum Teilen von Dateien einrichten"
description: "Verwandle dein iPhone oder iPad mit Everdisk in einen SMB-Dateiserver und öffne es über Wi-Fi wie ein Netzlaufwerk von einem Mac, einem weiteren iPhone, Linux oder Android. Komplette Einrichtung, die smb-Adresse und der Port, optionale SMB3-Verschlüsselung und die Verbindung Schritt für Schritt für jedes Gerät."
date: 2026-09-19
tags: ["everdisk", "smb", "dateien teilen", "netzlaufwerk", "iphone", "ipad", "mac", "finder", "verschlüsselung", "wifi"]
keywords: ["SMB Server iPhone", "SMB Server iPad", "SMB auf iPhone einrichten", "iPhone SMB Freigabe", "iPhone SMB mit Mac Finder verbinden", "smb iphone zu iphone", "iOS Dateien App mit SMB Server verbinden", "Dateien vom iPhone per SMB teilen", "iphone Netzlaufwerk Finder", "SMB3 Verschlüsselung iOS", "smb Freigabe iPhone Android", "mit SMB von Linux verbinden", "iphone als Netzlaufwerk", "Dateien zwischen iphones per wifi teilen", "iphone als Netzlaufwerk einbinden"]
readingTime: 10
---

{{< ls-author-byline >}}

SMB ist die Dateifreigabe, die in macOS, Windows und Linux und in fast jedes Netzlaufwerk (NAS) eingebaut ist. Wenn du dich mit einem geteilten Ordner auf einem anderen Computer verbindest und er sich wie eine normale Festplatte im Finder oder Datei-Explorer öffnet, ist das SMB bei der Arbeit. Mit [Everdisk](/products/everdisk) kannst du eine SMB-Freigabe auf deinem iPhone oder iPad einrichten, sodass das Handy selbst als Netzlaufwerk erscheint, das andere Geräte durchsuchen, von dem sie kopieren und auf das sie kopieren.

Das ist die Wahl, wenn dein iPhone sich wie eine echte Festplatte verhalten soll und nicht wie eine Webseite. Es ist schnell, es zieht und legt in beide Richtungen ab, und es ist der einzige Verbindungstyp in Everdisk, der jede Übertragung verschlüsseln kann. Diese Anleitung behandelt die Einrichtung und wie du dich von einem Mac, einem weiteren iPhone oder iPad, Linux, Android und Windows verbindest.

## Was du brauchst

- Ein iPhone oder iPad mit installiertem [Everdisk](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8).
- Ein weiteres Gerät im **selben Wi-Fi-Netzwerk**.
- Die Dateien, die du teilen willst, im Everdisk-Ordner Dokumente oder in Ordnern, die du hinzufügst.

## Den SMB-Server in Everdisk einrichten

### Schritt 1: Wähle aus, was geteilt wird und wer schreiben darf

Öffne Everdisk, gehe zum Tab **Teilen** und tippe auf **Was geteilt wird**. Der Ordner Dokumente wird standardmäßig geteilt. Füge mehr mit **Ordner hinzufügen** und **Datei hinzufügen** hinzu und aktiviere deine Foto- oder Musikmediathek, wenn du auch diese verfügbar machen willst.

Entscheide, ob andere Geräte deine Dateien nur lesen oder auch ändern können. Öffne **Einstellungen**, dann **Teilen**, dann **Zugriff** und stelle **Dateibearbeitung** ein. Mit aktivierter Option können verbundene Geräte Dateien auf dein Handy kopieren und umbenennen oder löschen. Mit deaktivierter Option ist die Freigabe schreibgeschützt.

Wenn du ein Login willst, lege einen **Anmeldename** und ein **Passwort** auf demselben Zugriff-Bildschirm fest. Lass beide leer, um Gastzugriff zu erlauben.

### Schritt 2: Den SMB-Server einschalten

Gehe zu **Einstellungen**, dann **Teilen**, dann **Verbindungen** und aktiviere **Computer (Erweitert)**. Das ist der SMB-Server (er trägt die Kennzeichnung SMB).

### Schritt 3: Teilen starten und die Adresse notieren

Gehe zurück zum Tab **Teilen** und tippe auf **Start**. Der Abschnitt **So verbindest du dich** zeigt nun die SMB-Adresse. Sie sieht so aus:

```
smb://192.168.1.20:4455/Share
```

Drei Dinge, die du über diese Adresse wissen solltest:

- Die Zahl nach dem Doppelpunkt ist der **Port**. Everdisk nutzt standardmäßig **4455**.
- Die Freigabe heißt **Share**.
- Der erste Teil ist die Adresse deines iPhones im Wi-Fi, daher ist er in deinem Netzwerk anders.

Halte Everdisk offen, während Geräte verbunden sind, denn iOS pausiert Apps, die zu lange im Hintergrund liegen.

## Von einem Mac verbinden

Das ist der reibungsloseste Fall, weil macOS SMB nativ beherrscht.

Der schnellste Weg: öffne den **Finder** und schau in der Seitenleiste unter **Orte** oder **Netzwerk**. Everdisk kündigt sich im Wi-Fi an, sodass dein iPhone dort oft von selbst erscheint. Klicke darauf, dann auf **Verbinden als** und wähle **Gast** oder gib dein Login ein.

Um von Hand zu verbinden:

1. Wähle im Finder **Gehe zu**, dann **Mit Server verbinden** (oder drücke **Command und K**).
2. Gib die in Everdisk angezeigte SMB-Adresse ein, zum Beispiel `smb://192.168.1.20:4455/Share`.
3. Klicke auf **Verbinden**, dann wähle **Gast** oder gib deinen **Anmeldename** und dein **Passwort** ein.

Dein iPhone öffnet sich in einem Finder-Fenster. Kopiere Dateien durch Ziehen hinein oder heraus, genau wie bei jeder anderen Festplatte (wenn Dateibearbeitung aktiviert ist).

## Von einem weiteren iPhone oder iPad verbinden

iOS und iPadOS können SMB-Freigaben in der eingebauten App **Dateien** öffnen, was Übertragungen von Handy zu Handy sauber und schnell macht.

Auf dem zweiten Gerät:

1. Öffne die App **Dateien**.
2. Tippe auf die Schaltfläche **Mehr** (die drei Punkte, oben rechts auf dem iPhone) und wähle **Mit Server verbinden**.
3. Gib die SMB-Adresse aus Everdisk ein, zum Beispiel `smb://192.168.1.20:4455/Share`.
4. Wähle **Gast** oder **Registrierter Benutzer** und gib dein Login ein.
5. Die Freigabe erscheint unter Orte in Dateien. Durchsuche und kopiere in beide Richtungen.

Du kannst auf dem zweiten Gerät auch Everdisks eigenen Tab **Geräte** nutzen, der einen SMB-Client enthält. Öffne Everdisk, gehe zu **Geräte**, tippe auf **Neue Verbindung**, wähle **SMB** und gib die Adresse ein.

## Von Linux verbinden

1. Öffne deinen Dateimanager (Files/Nautilus unter GNOME, Dolphin unter KDE).
2. Wähle **Andere Orte** oder **Mit Server verbinden**.
3. Gib die Adresse ein, zum Beispiel `smb://192.168.1.20:4455/Share`.
4. Verbinde dich als Gast oder gib dein Login ein.

Von einem Terminal kannst du auch `smbclient //192.168.1.20/Share -p 4455` ausführen und dein Login eingeben, wenn du danach gefragt wirst.

## Von Android verbinden

Android hat keinen System-SMB-Browser, nutze also einen Dateimanager, der SMB unterstützt:

1. Installiere eine App wie **CX File Explorer**, **Solid Explorer** oder **X-plore File Manager**.
2. Füge eine neue **SMB**- oder **LAN**-Verbindung hinzu.
3. Gib den Host (die Wi-Fi-Adresse deines iPhones) ein, setze den **Port auf 4455** und den Freigabenamen **Share**.
4. Verbinde dich als Gast oder mit deinem Login, dann durchsuche und kopiere.

## Von Windows verbinden

Windows kann SMB-Freigaben lesen, mit einer Einschränkung, die man vorab kennen sollte. Der eingebaute Datei-Explorer spricht SMB nur über den Standardport und lässt dich keinen individuellen Port in den Pfad eingeben, und Everdisk nutzt Port 4455. Daher erreicht der schlichte Weg **Netzlaufwerk verbinden** ihn oft nicht.

Du hast unter Windows zwei gute Optionen:

- Nutze einen Dateimanager oder SMB-Client, der einen individuellen Port erlaubt, und richte ihn auf die Adresse deines iPhones mit Port **4455** und dem Freigabenamen **Share**.
- Oder verbinde dich von Windows stattdessen über einen der anderen Server von Everdisk. Die [WebDAV-Einrichtung](/docs/howto/how-to-set-up-webdav-server-on-iphone-ipad-for-file-access-and-sharing/) und die [FTP-Einrichtung](/docs/howto/how-to-set-up-ftp-server-on-iphone-ipad-for-file-transfers/) funktionieren beide gut aus dem Windows-Datei-Explorer, und der Browser-Link funktioniert in jedem Browser.

Wenn du Netzlaufwerk verbinden dennoch versuchen willst: öffne den **Datei-Explorer**, klicke mit der rechten Maustaste auf **Dieser PC**, wähle **Netzlaufwerk verbinden** und gib den in Everdisk angezeigten Host und Freigabenamen ein. Wenn es sich nicht verbinden kann, liegt das an der oben genannten Port-Einschränkung, wechsle also zu WebDAV oder FTP.

## Verschlüsselung für nicht vertrauenswürdiges Wi-Fi einschalten

SMB ist die einzige Everdisk-Verbindung, die jede Übertragung verschlüsseln kann, was in einem Wi-Fi zählt, das du nicht vollständig kontrollierst, etwa in einem Cafe oder einem Büronetzwerk.

1. Lege in **Einstellungen**, **Teilen**, **Zugriff** einen **Anmeldename** und ein **Passwort** fest. Verschlüsselte Verbindungen können nicht anonym sein, daher ist dieser Schritt erforderlich.
2. Aktiviere in **Einstellungen**, **Teilen** die Option **SMB-Verschlüsselung anfordern**.
3. Stoppe das Teilen und starte es erneut, damit die Änderung wirksam wird.

Jede SMB-Übertragung ist dann mit **SMB3-Verschlüsselung (AES)** geschützt. Das verbindende Gerät muss SMB3 unterstützen, was der Finder auf einem modernen Mac und Windows 10 oder neuer beide tun. Die SMB-Verschlüsselung ist Teil des einmaligen Premium-Kaufs.

## Nur lesen oder lesen und schreiben

Der Schalter **Dateibearbeitung** in Einstellungen, Teilen, Zugriff steuert das für jeden Server, einschließlich SMB. Aktiviere ihn und verbundene Geräte können hochladen, umbenennen und löschen. Deaktiviere ihn und sie können Dateien nur durchsuchen und von deinem Handy kopieren. Wähle Nur lesen, wenn du Dateien an jemanden übergibst, von dem du nicht willst, dass er etwas ändert.

## So nutzen Menschen das im Alltag

- **Einen großen Ordner von einem Mac auf dein iPhone verschieben**, indem du ihn in das Finder-Fenster ziehst, schneller als ein Web-Upload.
- **Einen Tag voller Fotos und Videos von deinem Handy holen** auf einen Laptop, ohne iTunes oder Kabel.
- **Dateien zwischen zwei iPhones senden** über die App Dateien, ohne eine dritte App auf beiden Seiten.
- **Direkt mit einer Datei arbeiten**, indem du ein Dokument direkt vom Handy in einer App auf deinem Mac öffnest und zurückspeicherst.

## Ein paar Tipps

- Halte Everdisk offen, während ein Gerät verbunden ist. Das Handy lange zu sperren kann die App pausieren und die Verbindung trennen.
- Wenn ein Mac das Handy nicht in der Finder-Seitenleiste sieht, verbinde dich von Hand mit Mit Server verbinden und der vollständigen smb-Adresse.
- Für beste Geschwindigkeit bei großen Übertragungen halte die Foto- und Videoqualität in den Einstellungen auf Original.
- In einem nicht vertrauenswürdigen Netzwerk aktiviere SMB-Verschlüsselung anfordern und schalte die anderen Server aus, während du arbeitest.

## Häufig gestellte Fragen

{{% ls-details title="Was sind die SMB-Adresse und der Port für mein iPhone?" closed="true" %}}
Nachdem du das Teilen gestartet hast, zeigt Everdisk die Adresse auf dem Teilen-Bildschirm. Sie sieht aus wie smb://192.168.1.20:4455/Share. Die 4455 ist der Port, den Everdisk für SMB nutzt, und Share ist der Name des geteilten Ordners. Der erste Teil ist die Adresse deines iPhones im Wi-Fi, deiner wird also anders sein.
{{% /ls-details %}}

{{% ls-details title="Kann ich mich mit meiner iPhone-SMB-Freigabe von Windows verbinden?" closed="true" %}}
Der Windows-Datei-Explorer verbindet sich nur über den Standardport mit SMB und akzeptiert keinen individuellen Port im Pfad, während Everdisk Port 4455 nutzt. Daher erreicht der schlichte Weg Netzlaufwerk verbinden ihn oft nicht. Nutze einen Dateimanager, der einen individuellen Port erlaubt, oder verbinde dich von Windows stattdessen mit WebDAV, FTP oder dem Browser-Link. All diese funktionieren von Windows ohne Port-Probleme.
{{% /ls-details %}}

{{% ls-details title="Wie teile ich Dateien zwischen zwei iPhones mit SMB?" closed="true" %}}
Starte den SMB-Server auf dem ersten iPhone in Everdisk. Öffne auf dem zweiten iPhone die App Dateien, tippe auf die Schaltfläche Mehr, wähle Mit Server verbinden und gib die in Everdisk angezeigte smb-Adresse ein (zum Beispiel smb://192.168.1.20:4455/Share). Verbinde dich als Gast oder mit deinem Login, und die Freigabe erscheint in Dateien. Du kannst auf dem zweiten Handy auch Everdisks eigenen Tab Geräte nutzen.
{{% /ls-details %}}

{{% ls-details title="Erscheint mein iPhone automatisch in der Mac-Finder-Seitenleiste?" closed="true" %}}
Meistens ja. Everdisk kündigt die SMB-Freigabe in deinem Wi-Fi an, sodass dein iPhone oft unter Orte oder Netzwerk in der Finder-Seitenleiste erscheint. Klicke darauf und wähle Verbinden als, dann Gast oder dein Login. Wenn es nicht erscheint, verbinde dich von Hand mit Gehe zu, Mit Server verbinden und der vollständigen smb-Adresse.
{{% /ls-details %}}

{{% ls-details title="Brauche ich ein Passwort, um SMB zu nutzen?" closed="true" %}}
Nein, ein Login ist optional. Lass Anmeldename und Passwort in Einstellungen, Teilen, Zugriff leer, um Gastzugriff zu erlauben. Lege sie fest, wenn du willst, dass sich Verbindungen anmelden. Ein Anmeldename und ein Passwort sind nur erforderlich, wenn du SMB-Verschlüsselung anfordern aktivierst, denn verschlüsselte Verbindungen können nicht anonym sein.
{{% /ls-details %}}

{{% ls-details title="Ist die SMB-Verbindung verschlüsselt?" closed="true" %}}
Sie kann es sein. SMB ist die einzige Everdisk-Verbindung, die Verschlüsselung unterstützt. Lege einen Anmeldename und ein Passwort fest, aktiviere dann SMB-Verschlüsselung anfordern in Einstellungen, Teilen. Jede Übertragung ist dann mit SMB3 (AES) geschützt. Das andere Gerät muss SMB3 unterstützen, was moderne Macs und Windows 10 oder neuer tun. Die Verschlüsselung ist eine Premium-Funktion.
{{% /ls-details %}}

{{% ls-details title="Können Leute meine Dateien über SMB ändern oder löschen?" closed="true" %}}
Nur wenn du es erlaubst. Der Schalter Dateibearbeitung in Einstellungen, Teilen, Zugriff steuert das. Mit aktivierter Option können verbundene Geräte hochladen, umbenennen und löschen. Mit deaktivierter Option ist die Freigabe schreibgeschützt, und andere können Dateien durchsuchen und von deinem Handy kopieren, aber nichts ändern.
{{% /ls-details %}}

{{% ls-details title="Warum ist meine SMB-Verbindung abgebrochen?" closed="true" %}}
Dein iPhone ist der Server, und iOS pausiert Apps, die zu lange im Hintergrund bleiben. Halte Everdisk auf dem Bildschirm offen, während ein Gerät verbunden ist, und schließe das Handy bei langen Übertragungen an den Strom an. Stelle außerdem sicher, dass beide Geräte im selben Wi-Fi geblieben sind.
{{% /ls-details %}}

{{% ls-details title="SMB, WebDAV oder FTP, was soll ich nutzen?" closed="true" %}}
Nutze SMB, wenn sich das Handy wie ein echtes Netzlaufwerk auf einem Mac, einem weiteren iPhone, Linux oder einem NAS verhalten soll und wenn du Verschlüsselung willst. Nutze WebDAV, wenn du ein Netzlaufwerk willst, das auch von Windows gut funktioniert. Nutze FTP für die breiteste Kompatibilität mit älteren Geräten und Apps. Everdisk kann sie alle gleichzeitig betreiben, du bist also nicht auf eines festgelegt.
{{% /ls-details %}}

{{% ls-details title="Ist Everdisk kostenlos?" closed="true" %}}
Ja, Everdisk ist ein kostenloser Download und der SMB-Server ist enthalten. Der optionale einmalige Premium-Kauf fügt SMB-Verschlüsselung, individuelle Ports und ein paar weitere Extras hinzu. Du kannst SMB einrichten und Dateien teilen, ohne zu zahlen.
{{% /ls-details %}}

Bereit, es auszuprobieren? [Lade Everdisk aus dem App Store](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) und öffne dein iPhone in etwa einer Minute im Finder. Fragen oder Feedback? Schreib uns an **support@everappz.com**.
