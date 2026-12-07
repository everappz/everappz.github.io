---
title: "So verbindest du Synology NAS und hörst Musik auf deinem iPhone oder Mac"
date: 2024-09-19
description: "Erfahre, wie du dein Synology NAS über die native API oder QuickConnect verbindest und hochwertige Musik auf deinem iPhone oder Mac mit Evermusic und Flacbox streamst."
keywords: ["synology nas", "Musik streamen", "quickconnect", "evermusic synology", "flacbox synology", "nas Musikplayer", "iphone nas Musik"]
tags: ["Musik", "Streaming", "nas", "synology", "quickconnect"]
readingTime: 4
---

{{< ls-author-byline >}}


**Zusammenfassung:** Verbinde dein Synology NAS mit Evermusic oder Flacbox über die native Synology-API -- entweder manuell über die IP-Adresse oder automatisch über die QuickConnect ID. QuickConnect ermöglicht es dir, Musik aus der Ferne zu streamen, ohne Portweiterleitung. Beide Apps unterstützen FLAC, MP3, WAV und andere Hi-Res-Formate.

Wenn du nach einer nahtlosen Möglichkeit suchst, dein Synology NAS zu verbinden und deine Musikbibliothek auf deinem iPhone oder Mac zu genießen, sind die Evermusic und Flacbox Apps die perfekten Lösungen. Diese Apps unterstützen eine breite Palette von Audioformaten, darunter FLAC, MP3 und WAV, wodurch es einfach wird, hochwertige Musik direkt von deinem Synology NAS zu streamen und anzuhören.

In dieser Anleitung zeigen wir dir, wie du dein Synology NAS mit der Evermusic oder Flacbox App über die native Synology-API und die QuickConnect-Funktion verbindest. Durch die Nutzung der direkten Synology-API kannst du sicher auf deine Musikbibliothek außerhalb deines Heimnetzwerks zugreifen, ohne komplizierte Konfigurationen wie WebDAV, SMB, DLNA einrichten zu müssen. Mit QuickConnect kannst du deine Musik von überall aus streamen und verwalten, mit deinem iPhone oder Mac.

## Schritt 1: Berechtigungen für freigegebene Ordner konfigurieren (Optional)

1. Öffne die **Systemsteuerung** und gehe zum Abschnitt **Gemeinsamer Ordner**.

![Gemeinsamer Ordner](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_599ebfa896164704ba4497524286ea58~mv2.png)

2. Wähle den Ordner **Musik** und klicke auf **Bearbeiten**.

3. Konfiguriere auf der Registerkarte **Berechtigungen** die Zugriffsrechte. Aktiviere den Gastzugang mit Nur-Lesen-Berechtigung, wenn du nur Musik hören möchtest, oder Lesen/Schreiben, wenn du Dateien ändern musst. Speichere die Änderungen.

![Berechtigungen](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_43b09e36fc284a43b867e588da32b314~mv2.png)

## Schritt 2: IP-Adresse des Synology NAS finden

1. Öffne die **Systemsteuerung** und gehe zur Registerkarte **Netzwerkschnittstelle**.

![Netzwerkschnittstelle](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_51839801a6f44035b08b3a4b7d33f142~mv2.png)

2. Oder verwende deinen Webbrowser, um [find.synology.com](http://find.synology.com) zu besuchen.

![Synology finden](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_5bfb1db8e04d4eddb8ff5238f8b214da~mv2.png)

3. Notiere die IP-Adresse deines Synology NAS (z.B. 192.168.18.137).

## Schritt 3: Netzwerkports des Synology NAS finden

Die offizielle Synology-Dokumentation für die Standard-Netzwerkports von DSM findest du in diesem [Synology Knowledge Center-Artikel](https://kb.synology.com/en-global/DSM/tutorial/What_network_ports_are_used_by_Synology_services).

Synology DSM verwendet die folgenden Standardports:
- **HTTP (Webzugriff):** Port **5000**
- **HTTPS (Sicherer Webzugriff):** Port **5001**

Dies sind die Standardports für den Zugriff auf die DSM-Oberfläche.

![Netzwerkports](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_61d64239cd7e4bfab2530c32b5a8ceee~mv2.png)

## Schritt 4: QuickConnect ID-Funktion aktivieren

Eine Synology QuickConnect ID ist eine eindeutige Kennung, mit der du von überall aus über das Internet auf dein Synology NAS zugreifen kannst, ohne komplizierte Netzwerkeinstellungen wie Portweiterleitung konfigurieren zu müssen. QuickConnect vereinfacht den Fernzugriff, indem es die Server von Synology nutzt, um eine Verbindung zwischen deinem NAS und deinem Gerät, wie deinem Smartphone oder Computer, über die QuickConnect ID herzustellen.

**So findest du deine QuickConnect ID oder richtest sie ein:**

1. **Melde dich bei DSM an.**
2. Gehe zu **Systemsteuerung > Externer Zugriff > QuickConnect**.
3. **Aktiviere QuickConnect** und erstelle oder sieh dir deine eindeutige QuickConnect ID.

![QuickConnect](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_504d681f7e5848fabe0ee57fc80e770b~mv2.png)

## Schritt 5: Verbindung zum Synology NAS auf deinem iPhone/Mac mit Evermusic oder Flacbox herstellen

[Evermusic](https://apps.apple.com/us/app/evermusic-cloud-music-player/id885367198) und [Flacbox](https://apps.apple.com/us/app/flacbox-hi-res-music-player/id1097564256) sind Musikplayer-Apps, die für iOS- und macOS-Geräte entwickelt wurden, die jeweils einzigartige Funktionen und Möglichkeiten zur Verwaltung und zum Genuss deiner Musikbibliothek bieten.

1. Öffne die Evermusic oder Flacbox App und gehe zur Registerkarte **Verbindungen**.

![Verbindungen](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_d2dedf2cc0614bbe818f89e9d165411c~mv2.png)

2. Wähle **Cloud-Speicher verbinden** und wähle **Synology Drive**.

![Synology Drive](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_eb5e8f1a02b64748a9fa23eee5df7e0d~mv2.jpg)

Du hast zwei Verbindungsoptionen: **manuell** über die IP-Adresse und den Port des Servers, oder **automatisch** über die QuickConnect ID.

### Manuelle Verbindung

Für die manuelle Methode benötigst du die direkte IP-Adresse und Portnummer, die du in den vorherigen Schritten ermittelt hast.

1. Gib die Server-URL ein, die du in Schritt 2 erhalten hast, im folgenden Format: PROTOKOLL://IP_ADRESSE:PORTNUMMER
   - Verwende **Port 5000** für HTTP und **Port 5001** für HTTPS-Verbindungen.

   Zum Beispiel:
   - HTTP: [http://192.168.18.137:5000](http://192.168.18.137:5000)
   - HTTPS: [https://192.168.18.137:5001](https://192.168.18.137:5001)

2. Die tatsächliche Portnummer kann in Schritt 3 deiner Einrichtung bestätigt werden.
3. Gib deinen **Benutzernamen** und dein **Passwort** für das Synology NAS ein.
4. Tippe auf **Anmelden**, um die Verbindung herzustellen.

![Manuelle Verbindung](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_8952ec16c92046fd81d62bff4139a97b~mv2.jpg)

### Automatische Verbindung

Für die automatische Verbindung verwendest du die **QuickConnect ID** aus Schritt 4. Anstatt die IP-Adresse und Portnummer deines Synology NAS manuell einzugeben, gibst du einfach die **QuickConnect ID** ein. Die App ruft automatisch die erforderlichen Verbindungsinformationen ab.

Diese Methode ermöglicht es dir, auch außerhalb deines Heimnetzwerks auf dein NAS zuzugreifen, sodass du deine Dateien über das Internet verwalten kannst, ohne Portweiterleitung oder statische IP-Adressen konfigurieren zu müssen.

![Automatische Verbindung](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_68bd2a6bcbf844eea7248cbe1c1cb3fe~mv2.jpg)

## Zwei-Faktor-Authentifizierung

Ab DSM 4.2 führte Synology die **2-Schritt-Verifizierung** ein, um die Sicherheit zu erhöhen. Diese Funktion erfordert zusätzlich zu deinen regulären Anmeldedaten einen **Einmalpasswort (OTP)**-Code, der von einer Authentifizierungs-App generiert wird. Wenn du die 2-Schritt-Verifizierung aktiviert hast, musst du nach der Eingabe deines Benutzernamens und Passworts auch das OTP eingeben, um dich bei deiner DSM-Sitzung anzumelden.

Bitte beachte, dass die App nach Ablauf deiner Sitzung manuell erneut autorisiert werden muss. Zur erneuten Autorisierung:

1. Gehe zur Registerkarte **Verbindungen** in der App.
2. Tippe auf die Schaltfläche **Weitere Aktionen** neben dem Servernamen.
3. Wähle **Einstellungen** aus dem Menü, um den neuen Authentifizierungscode einzugeben und den Prozess der erneuten Autorisierung abzuschließen.

Dies stellt sicher, dass deine Daten auch dann sicher bleiben, wenn du von einem nicht vertrauenswürdigen Netzwerk auf dein NAS zugreifen.

## Schritt 6: Navigieren und Musik abspielen

1. Nach der Verbindung wird der Server im Abschnitt **Cloud-Speicher** angezeigt.

![Verbundene Geräte](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_61446121c6b240f1a2c04ecd4c4badc0~mv2.jpg)

2. Navigiere zum Ordner **Musik** und tippe auf eine beliebige Audiodatei, um die Wiedergabe zu starten.

![Musik abspielen](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_1702cbbfaa474d5b8c64fb9ca5e77dd4~mv2.jpg)

## Schritt 7: Verbundenen Cloud-Ordner zur Musikbibliothek hinzufügen

1. Öffne den Abschnitt **Bibliothek** in der App.
2. Tippe auf die Schaltfläche **Weitere Aktionen**, wähle **Dateien hinzufügen** und wähle **Verbindungen**.
3. Wähle deinen verbundenen NAS-Server und den Ordner **Musik**. Tippe auf **Fertig**.
4. Die App scannt den Musikordner und fügt unterstützte Audiodateien zur Musikbibliothek hinzu. Metadaten werden geladen und deine Titel werden nach Album, Künstler und Genre gruppiert.

## Fazit

Wenn du diese Schritte befolgst, kannst du ganz einfach eine Verbindung auf deinem Synology NAS einrichten und deine gesamte Musikbibliothek mit Evermusic oder Flacbox auf deinem iPhone oder Mac streamen. Ob zu Hause oder unterwegs -- genieße nahtlosen, hochwertigen Zugriff auf deine Lieblingsstücke von überall mit QuickConnect. Nutze die Flexibilität und den Komfort, den diese Apps bieten, und beginne, deine Musiksammlung mühelos auf all deinen Geräten zu verwalten.

Mit sicherem Fernzugriff über QuickConnect und Unterstützung für eine breite Palette von Audioformaten bist du nie weit von deiner Musik entfernt. Jetzt sind deine auf dem NAS gespeicherten Dateien nur einen Fingertipp entfernt!

## FAQ

{{% ls-details title="Was ist der Unterschied zwischen manueller Verbindung und QuickConnect?" closed="true" %}}
Die manuelle Verbindung verwendet die IP-Adresse und den Port des NAS, was in deinem lokalen Netzwerk funktioniert. QuickConnect nutzt den Relay-Dienst von Synology, um eine Verbindung von überall über das Internet herzustellen, ohne Portweiterleitung.
{{% /ls-details %}}

{{% ls-details title="Kann ich Musik vom Synology NAS außerhalb meines Heimnetzwerks streamen?" closed="true" %}}
Ja. Aktiviere QuickConnect auf deinem Synology NAS und verwende die QuickConnect ID in Evermusic oder Flacbox, um Musik von überall mit einer Internetverbindung zu streamen.
{{% /ls-details %}}

{{% ls-details title="Welche Audioformate werden beim Streaming vom Synology NAS unterstützt?" closed="true" %}}
Evermusic und Flacbox unterstützen FLAC, MP3, AAC, WAV, ALAC, OGG, WMA, DSD und viele andere Formate. Alle unterstützten Formate funktionieren beim Streaming vom Synology NAS.
{{% /ls-details %}}

{{% ls-details title="Benötige ich Zwei-Faktor-Authentifizierung zum Verbinden?" closed="true" %}}
Nein, 2FA ist optional. Wenn du jedoch die 2-Schritt-Verifizierung auf deinem Synology DSM aktiviert hast, fragt die App während der Anmeldung nach einem Einmalpasswort. Du musst dich erneut autorisieren, wenn die Sitzung abläuft.
{{% /ls-details %}}

{{% ls-details title="Sollte ich die native Synology-API, WebDAV oder SMB zum Verbinden verwenden?" closed="true" %}}
Die native Synology-API mit QuickConnect ist die beste Wahl für den Fernzugriff. Für die Nutzung im lokalen Netzwerk ist SMB typischerweise die schnellste Option. WebDAV funktioniert gut für lokalen und Fernzugriff. Evermusic und Flacbox unterstützen alle drei Protokolle.
{{% /ls-details %}}
