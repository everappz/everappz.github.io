---
title: "Dateien"
date: 2020-02-01
lastmod: 2026-06-01
description: "Erfahre, wie du den Dateien-Tab in Evervideo auf iPhone, iPad und Mac verwendest. Verbinde Cloud-Dienste, NAS-Geräte, Medienserver und RTSP-Streams an einem Ort. Verwalte Offline-Videos, die Übertragungswarteschlange, Downloads, Wi-Fi Drive, iTunes / Finder-Dateifreigabe und USB-Laufwerke. Enthält iCloud Drive, Google Drive, Dropbox, OneDrive, MEGA, Box, pCloud, Synology, QNAP, Plex, Jellyfin, Emby, Subsonic, Navidrome, SMB, WebDAV, NFS, FTP / SFTP, DLNA und S3-kompatiblen Speicher."
keywords: [
  "Evervideo Dateien", "Evervideo Verbindungen", "Evervideo lokale Dateien",
  "Cloud-Video-Einrichtung iPhone", "Google Drive Video verbinden", "SMB Video-Streaming",
  "WebDAV Videoplayer iOS", "DLNA Video iPhone", "NAS Video-Streaming",
  "Wi-Fi Drive Videoübertragung", "Evervideo iTunes Dateifreigabe", "RTSP iPhone",
  "Evervideo Plex", "Evervideo Jellyfin", "Evervideo Emby",
  "Evervideo Subsonic", "Evervideo Navidrome",
  "Evervideo Offline-Modus Video", "Evervideo Übertragungswarteschlange",
  "Evervideo Dateimanager", "Evervideo Dokumente Ordner",
  "Videoplayer Synology", "Videoplayer QNAP",
  "Videoplayer Apple Time Capsule", "USB DAC Video",
  "iXpand Videoplayer", "S3 Videoplayer"
]
tags: ["Anleitung", "evervideo", "Dateien", "Verbindungen", "Cloud", "NAS", "Plex", "RTSP"]
readingTime: 14
---

Der Dateien-Tab ist Evervideo's All-in-One-Dateimanager. Im Gegensatz zu den meisten Video-Apps, die Cloud-Speicher von lokalen Dateien in verschiedene Tabs aufteilen, fasst Evervideo beides in einem einzigen, scrollbaren Bildschirm zusammen, sodass du von einem Plex-Server zu einem Cloud-Ordner zu deinem iPhone-Dokumente-Ordner wechseln kannst, ohne zwischen Tabs zu wechseln.

Der Dateien-Tab ist in klare Abschnitte unterteilt, die in dieser Reihenfolge auf deinem Bildschirm erscheinen:

- **Schneller Zugriff** — Zuletzt verwendet und Favoriten für Dateien und Ordner, die du zuletzt geöffnet hast.
- **Dateien in dieser Anwendung** — was im sandboxed-Dokumente-Ordner von Evervideo liegt.
- **Dateien auf diesem iPhone / iPad / Mac** — Videos an anderer Stelle auf deinem Gerät, die über die Systemdateiauswahl angezeigt werden.
- **Cloud-Speicher** — jedes Cloud-Konto, jede NAS und jeder Medienserver, den du verbunden hast.
- **Lokales Netzwerk** — **Verfügbare Geräte** listet per Bonjour / mDNS automatisch erkannte Server und Laufwerke in deinem lokalen Netzwerk auf.

In der oberen rechten Ecke des Dateien-Bildschirms befindet sich eine Übertragungs-Schaltfläche (ein Symbol mit drehenden Pfeilen). Tippe darauf, um die Übertragungswarteschlange zu öffnen, in der du jeden Download und Upload über alle deine Quellen hinweg überwachst.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Dateien über verbundene Speicher" image="/docs/guide/evervideo/img/evervideo-files-connected-storages.webp" >}}
{{< /cards >}}

## Mit Cloud-Speicher verbinden

Der Cloud-Speicher-Abschnitt des Dateien-Tabs ist der Ort, an dem jedes verbundene Konto, jede NAS, jeder Medienserver und jeder Stream lebt — nebeneinander in einer einzigen scrollbaren Liste.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Cloud-Speicher-Abschnitt im Dateien-Tab" image="/docs/guide/evervideo/img/evervideo-connections.webp" >}}
{{< /cards >}}

- Öffne den **Dateien**-Tab.
- Scrolle zum **Cloud-Speicher**-Abschnitt.
- Tippe auf **Cloud-Speicher verbinden** aus dem Menü.
- Wähle einen Cloud-Speicherdienst aus der Liste.
- Gib deine Anmeldedaten auf der offiziellen Autorisierungsseite des Cloud-Anbieters ein und tippe auf **Fertig**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Mit einem Cloud-Speicherdienst verbinden" image="/docs/guide/evervideo/img/evervideo-connect-cloud-storage.webp" >}}
{{< /cards >}}

Wenn Probleme auftreten, überprüfe deine Internetverbindung und deinen Benutzernamen / dein Passwort. In der Premium-Version der App kannst du eine unbegrenzte Anzahl von Diensten hinzufügen; die kostenlose Version unterstützt bis zu drei.

## Unterstützte Cloud-Speicherdienste, Medienserver und Protokolle

Evervideo unterstützt eine außergewöhnlich breite Palette von Quellen für deine Videos. Alles unten funktioniert über einen einzigen Ablauf „Cloud-Speicher verbinden“.

**Persönlicher Cloud-Speicher:** iCloud Drive · Dropbox · OneDrive · Google Drive · MEGA · Box · pCloud · Yandex Disk · WD My Cloud Home · MediaFire · TeraCLOUD (InfiniCLOUD) · HiDrive · IceDrive · Koofr · OpenDrive · MyDrive · Put.io · Cloud Mail.ru · Internxt · Proton Drive · AliDrive (阿里云盘) · Baidu Pan (百度网盘).

**Selbst gehostete Medienserver:** Plex · Jellyfin · Emby · Subsonic (und jeder Subsonic-kompatible Server — Airsonic, Funkwhale, Gonic, Ampache) · Navidrome · Nextcloud (und ownCloud über die gemeinsame API) · Synology Drive · QNAP.

**NAS- und Dateifreigabe-Protokolle:** SMB (SMB1, SMB2, Auto) · WebDAV (HTTP / HTTPS) · FTP · FTPS · SFTP (SSH File Transfer Protocol, Passwort oder Public-Key-Authentifizierung) · NFS · DLNA / UPnP (Wiedergabe und Download).

**Live- und IP-Kamera-Streams:** RTSP — richte Evervideo auf eine beliebige `rtsp://`-URL und es spielt einfach ab. Ideal für Sicherheitskameras, IPTV-Streams, Türklingelkameras, Babymonitore und ähnliche Live-Quellen.

**S3-kompatibler Objektspeicher:** AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces und jeder andere S3-API-Endpunkt.

**Geräteinterne Bibliotheken:** die Fotos-Mediathek (alle Videos, Bildschirmaufnahmen, Fotoalben) und die iTunes-Bibliothek (Alben, Genres, Wiedergabelisten) — beide erscheinen innerhalb der Bibliothek, sodass du nichts kopieren musst.

**Lokale Netzwerkerkennung:** Verfügbare Geräte im Abschnitt Lokales Netzwerk listet automatisch jeden Bonjour / mDNS-Dienst in deinem Wi-Fi-Netzwerk auf — Plex, Jellyfin, Emby-Server, Synology, QNAP, AirPort-Router mit angeschlossenen Laufwerken, Apple Time Capsule — sodass du nur tippen musst, um dich zu verbinden, ohne eine IP-Adresse eingeben zu müssen.

Jede Verbindung verwendet das offizielle SDK oder das offene Protokoll des Dienstes, mit OAuth-basierter Autorisierung, wo unterstützt. Du kannst mehrere Konten desselben Dienstes verbinden (zum Beispiel zwei Google Drive-Konten oder sowohl einen Plex- als auch einen Jellyfin-Server) und sie nebeneinander im Cloud-Speicher-Abschnitt durchsuchen.

## Sicherheit und Datenschutz

Evervideo verwendet nur offizielle SDKs und sichere Verbindungen für die Interaktion mit verbundenen Cloud-Diensten. Dein Benutzername und dein Passwort sind für die Anwendung nicht zugänglich — alle Übertragungen sind TLS-verschlüsselt.

Wenn du deinen Benutzernamen und dein Passwort eingibst, zeigt dir die Anwendung die offizielle Autorisierungsseite des Cloud-Dienstanbieters, und der gesamte Autorisierungsprozess findet außerhalb der Anwendung statt. Der Cloud-Dienstanbieter sendet dann nach erfolgreicher Autorisierung ein Auth-Token an die Anwendung, und dieses Token wird für API-Aufrufe verwendet.

Ein Auth-Token ist ein digitaler Schlüssel, der es Drittanbieter-Anwendungen ermöglicht, im Namen des Benutzers mit dem Cloud-Speicher zu interagieren. Das Token wird auf deinem Gerät im sicheren Apple-Systemspeicher (Schlüsselbund) gespeichert, der im Ruhezustand verschlüsselt und durch deinen Gerätepasscode oder deinen biometrischen Sperrmechanismus geschützt ist. Du kannst Dateien von verbundenen Cloud-Diensten auf dein Gerät herunterladen; diese Dateien werden im Dokumente-Verzeichnis der App abgelegt und können jederzeit mit dem integrierten Dateimanager entfernt werden.

Die Anwendung teilt keine Informationen aus deinen verbundenen Cloud-Konten mit Everappz, Werbetreibenden oder Dritten. Du kannst den Zugriff auf dein Cloud-Konto jederzeit widerrufen, indem du die Kontoeinstellungsseite in deinem Webbrowser öffnest.

## Auth-Token widerrufen

Um ein Auth-Token zu widerrufen, melde dich in einem Webbrowser bei deinem Cloud-Konto an und navigiere zur Seite Sicherheit oder Verbundene Apps. Dort kannst du jede Drittanbieter-App finden, die mit deinem Cloud-Konto verbunden ist, und jede davon entfernen, wenn du sie nicht mehr verwenden möchtest. Detaillierte Anweisungen für Google-Konten sind [hier](/docs/howto/how-to-disconnect-third-party-app-from-your-google-account) verfügbar.

Du kannst das Cloud-Konto auch innerhalb der Anwendung selbst trennen — wenn du dies tust, wird das Auth-Token sofort von deinem Gerät gelöscht. Wenn du die Anwendung von deinem Gerät deinstallierst, werden alle heruntergeladenen Daten und Zugriffstoken automatisch damit entfernt.

## Cloud-Speicher trennen oder Konfiguration ändern

- **Auf Cloud-Speicher-Optionen zugreifen** — suche den verbundenen Dienst im **Cloud-Speicher**-Abschnitt des Dateien-Tabs.
- **Tippe auf die "..."-Schaltfläche** neben dem Servicetitel, um zusätzliche Optionen zu öffnen:
  - **Umbenennen** — den Namen des Cloud-Dienstes ändern, wie er in deiner Liste erscheint.
  - **Einstellungen** — Konfiguration oder Authentifizierungsdaten ändern. Manchmal musst du den verbundenen Cloud-Dienst erneut autorisieren, wenn das Autorisierungstoken abgelaufen ist.
  - **Trennen** — die Verbindung zwischen der App und dem Cloud-Dienst vollständig unterbrechen. Dies entfernt alle mit diesem Dienst verknüpften Videos aus deiner Mediathek, lässt sie aber auf dem Server unberührt.

## Mit einem Computer oder NAS verbinden

Du kannst deinen Computer, deine persönliche NAS oder ein anderes Netzwerkgerät über das SMB-, WebDAV-, FTP / FTPS-, SFTP-, NFS- oder DLNA-Protokoll verbinden. Dies ist der einfachste Weg, eine bestehende Heim-Mediathek — ob sie auf einem Mac, Windows-PC, Synology, QNAP, Apple Time Capsule oder WD My Cloud Home lebt — ohne Kopieren in Evervideo zu integrieren.

### Mit einem Computer über SMB verbinden

- Tippe auf **Cloud-Speicher verbinden → SMB**.
- Gib die IP-Adresse des Computers und den Namen des freigegebenen Ordners im Format `smb://computer-ip-address/shared-folder-name` ein.
- Wähle die Protokollversion: **Automatisch**, **SMB1** oder **SMB2**.
- Gib deinen Benutzernamen und dein Passwort ein (falls erforderlich).
- Tippe auf **Fertig**.

Wenn die Verbindung erfolgreich ist, erscheint die Freigabe im Cloud-Speicher-Abschnitt. Ein vollständiges Tutorial zum Verbinden deines Mac oder PCs über SMB ist [hier](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/) verfügbar.

### Mit einer NAS über WebDAV verbinden

Alle Schritte sind die gleichen wie bei SMB, außer dem URL-Feld. Verwende `http://server-name` oder `https://server-name`, wenn der Server SSL unterstützt. WebDAV funktioniert mit Synology, QNAP, Nextcloud, ownCloud, WD My Cloud Home und jedem anderen Server mit einem WebDAV-Endpunkt.

Ein vollständiges Tutorial über WebDAV ist [hier](/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac) verfügbar.

### Über DLNA / UPnP verbinden

Teile eine Mediathek auf deinem Windows-PC oder NAS über das DLNA / UPnP-Protokoll und greife darauf in Evervideo zu, wie [hier](/docs/howto/how-to-enable-dlna-media-server-on-windows-10-and-play-your-music-on-iphone) beschrieben. DLNA wird weitgehend unterstützt, aber es ermöglicht dir nur, Videos abzuspielen oder herunterzuladen — du kannst keine Dateien auf einen DLNA-Server hochladen oder neue Ordner erstellen.

### Über FTP, FTPS oder SFTP verbinden

Evervideo unterstützt auch die klassischen Dateiübertragungsprotokolle. Um einen Server über FTP oder FTPS zu verbinden, tippe auf Cloud-Speicher verbinden → FTP, gib die Host-URL in der Form `ftp://server-name` (oder `ftps://server-name` für eine verschlüsselte Verbindung) ein, gib deinen Benutzernamen und dein Passwort an und tippe auf Fertig. Für SFTP (SSH File Transfer Protocol) wähle stattdessen SFTP und gib entweder ein Passwort oder ein SSH-Schlüsselpaar an.

### Mit einer NFS-Freigabe verbinden

Evervideo enthält NFS (Network File System)-Unterstützung — praktisch für Linux-Hosts, BSD-Server und NAS-Geräte, die Videobibliotheken lieber über NFS als über SMB zugänglich machen. Wähle NFS im Menü Cloud-Speicher verbinden, gib die Serveradresse und den exportierten Pfad ein und tippe auf Fertig.

## Einen Plex Media Server verbinden

Evervideo kann sich direkt mit einem Plex Media Server verbinden und deine Filmbibliotheken, TV-Shows und Home Videos durchsuchen. Tippe auf Cloud-Speicher verbinden → Plex, melde dich mit deinem Plex-Konto an, wähle einen Server, und die Bibliothek erscheint neben deinen Cloud-Diensten. Plex-Server im gleichen lokalen Netzwerk werden auch automatisch unter Lokales Netzwerk → Verfügbare Geräte erkannt.

## Einen Jellyfin- oder Emby-Server verbinden

Sowohl Jellyfin (Open-Source) als auch Emby (kommerziell) Medienserver funktionieren nativ in Evervideo. Tippe auf Cloud-Speicher verbinden → Jellyfin oder Emby, gib deine Server-URL (typischerweise etwas wie `http://server-ip:8096`) und deine Anmeldedaten ein, und deine Bibliothek ist bereit zum Streamen.

## Einen Subsonic- oder Navidrome-Server verbinden

Evervideo spricht die Subsonic-API, was bedeutet, dass es mit Subsonic selbst, Navidrome und jedem anderen Subsonic-kompatiblen Server funktioniert — einschließlich Airsonic, Funkwhale, Gonic, Logitech Media Server (LMS) und Ampache. Tippe auf Cloud-Speicher verbinden → Subsonic, gib die Server-URL und deine Anmeldedaten ein, und die Bibliothek erscheint im Cloud-Speicher-Abschnitt.

## Einen RTSP-Stream verbinden (IP-Kameras, Live-TV, IPTV)

Evervideo hat native RTSP-Unterstützung, sodass du es auf jede RTSP-Quelle richten kannst — Sicherheitskameras, Türklingelkameras, IPTV-Anbieter, Babymonitore, Sendungen — und Evervideo wird den Stream live abrufen und dekodieren. Tippe auf Online-Links → Link hinzufügen, füge die vollständige URL (`rtsp://camera-ip:port/stream-path`) ein, gib Benutzernamen und Passwort an, falls erforderlich, und tippe auf Fertig.

## Mit S3-kompatiblem Objektspeicher verbinden

Für Selbsthosting-Nutzer und Power-User, die Cloud-Objektspeicher verwenden, enthält Evervideo einen S3-kompatiblen Konnektor. Tippe auf Cloud-Speicher verbinden → S3-Speicher, gib dann die Endpunkt-URL, Region, Zugriffsschlüssel, geheimen Schlüssel und Bucket-Namen ein. Dies funktioniert mit AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces und jedem anderen S3-API-Endpunkt.

## Verfügbare Geräte

Dieser Abschnitt zeigt jedes Gerät in deinem lokalen Netzwerk, mit dem du dich von Evervideo aus über Bonjour / mDNS-Erkennung verbinden kannst — Plex, Jellyfin, Emby-Server, Synology, QNAP, AirPort-Router mit angeschlossenen Laufwerken, Apple Time Capsule und so weiter. So stellst du eine Verbindung her:

- Scrolle zum Abschnitt Lokales Netzwerk im Dateien-Tab und tippe auf Verfügbare Geräte.
- Tippe auf das Gerät, mit dem du dich verbinden möchtest.
- Falls erforderlich, gib deine Anmeldedaten ein, um die Verbindung abzuschließen.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Verfügbare Geräte im lokalen Netzwerk" image="/docs/guide/evervideo/img/evervideo-available-devices.webp" >}}
{{< /cards >}}

## Wi-Fi Drive

Wi-Fi Drive ermöglicht es dir, Dateien kabellos von deinem Computer auf dein iOS-Gerät über einen Desktop-Browser, Finder oder den Datei-Explorer zu übertragen. Dein Gerät und dein Computer müssen sich im gleichen Wi-Fi-Netzwerk befinden.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Wi-Fi Drive" image="/docs/guide/evervideo/img/evervideo-wifi-drive.webp" >}}
{{< /cards >}}

### Wi-Fi Drive aktivieren

- Scrolle im Dateien-Tab zu Computer → Über Wi-Fi verbinden, um den Wi-Fi Drive-Hauptbildschirm zu öffnen.
- (Optional) Lege einen Benutzernamen und ein Passwort für den eingebetteten Webserver fest.
- Tippe auf Wi-Fi Drive starten.

### Auf Wi-Fi Drive auf deinem Computer zugreifen

- Öffne einen Webbrowser auf deinem Computer (Chrome, Firefox, Safari usw.).
- Gib die von der Anwendung angezeigte URL ein.
- Ziehe Dateien von deinem Computer auf die Webseite — sie beginnen auf dein iOS-Gerät zu übertragen.

Du kannst Wi-Fi Drive auch direkt in **Finder** auf macOS (Gehe zu → Mit Server verbinden…) oder im Datei-Explorer unter Windows (Netzlaufwerk verbinden…) einbinden und dein iPhone oder iPad als reguläres Netzlaufwerk behandeln.

Detaillierte Anweisungen sind [hier](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive) verfügbar.

## iTunes / Finder-Dateifreigabe

iTunes-Dateifreigabe (jetzt Finder-Dateifreigabe auf macOS Catalina und später) ermöglicht die Übertragung von Dateien über ein Lightning- oder USB-C-Kabel. Verbinde das Gerät, öffne Finder auf dem Mac (oder iTunes unter Windows), suche Evervideo in der Apps-Liste und kopiere Dateien in den freigegebenen Ordner.

## Ein USB-Flash-Laufwerk oder eine SD-Karte verbinden

Schließe ein USB-Laufwerk oder eine SD-Karte über den Lightning-zu-USB / USB-C-Adapter oder Kartenleser an dein iPhone, iPad oder Mac an. Öffne Dateien → Dateien auf diesem iPhone → Ordner öffnen..., navigiere zum Laufwerk und wähle eine Videodatei oder einen Ordner. Evervideo spielt Dateien direkt vom Laufwerk ab, ohne sie in den internen Speicher zu kopieren — praktisch für sehr große 4K-Bibliotheken.

## Ordner-Navigation in verbundenen Speichern

Tippe auf einen verbundenen Cloud-Dienst, um seinen Datei-Browser zu öffnen. Ordner zeigen Video-Miniaturbilder, wenn verfügbar, und das Tippen auf ein Video startet die Wiedergabe sofort, während der Rest der Datei im Hintergrund weiter gestreamt wird.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Ordner in verbundenen Speichern durchsuchen" image="/docs/guide/evervideo/img/evervideo-all-connected-device-folders.webp" >}}
{{< /cards >}}

## Schnellzugriff

Der Schnellzugriff-Abschnitt befindet sich oben im Dateien-Tab. Er gibt dir schnellen Zugriff auf deine favorisierten und zuletzt geöffneten Dateien und Ordner — sowohl aus Cloud-Diensten als auch aus dem Gerätespeicher. Immer wenn du eine Datei oder einen Ordner aus der Cloud öffnest, wird sie zur Liste Zuletzt geöffnet hinzugefügt. Du kannst tief verschachtelte Ordner als Favoriten markieren, um schnell auf sie zugreifen zu können, ohne durch die Verzeichnisstruktur zu navigieren.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Online-Links und Schnellzugriff" image="/docs/guide/evervideo/img/evervideo-connections-online-links.webp" >}}
{{< /cards >}}

## Dateien in dieser Anwendung

Dieser Abschnitt zeigt Dateien und Ordner, die im sandboxed-Dokumente-Verzeichnis von Evervideo gespeichert sind — alles, was du aus der Cloud heruntergeladen, über Wi-Fi Drive übertragen, durch die Finder-Dateifreigabe kopiert oder aus einer anderen App importiert hast.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Dateien in dieser Anwendung" image="/docs/guide/evervideo/img/evervideo-files-in-this-application.webp" >}}
{{< /cards >}}

### Dokumente-Ordner

Der Dokumente-Ordner ist die Wurzel von allem innerhalb von Dateien in dieser Anwendung. Du kannst Unterordner erstellen, Dateien umbenennen, sie verschieben und beliebig gruppieren.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Lokale Dateien — Dokumente-Ordner" image="/docs/guide/evervideo/img/evervideo-local-files-documents.webp" >}}
{{< /cards >}}

## Dateien auf diesem iPhone / iPad / Mac

Dieser Abschnitt zeigt Videos, die sich auf deinem Gerät, aber in anderen Anwendungen befinden. Du kannst sie mit der Systemdateiauswahl in Evervideo importieren:

- Tippe auf Dateien öffnen..., um bestimmte Dateien auszuwählen.
- Tippe auf Ordner öffnen..., um einen ganzen Ordner auszuwählen.

Du kannst auch Einen Ordner verbinden verwenden, um einen Link zu einem Ordner auf deinem Gerät mit Lese- / Schreibzugriff zu erstellen — ideal für die Arbeit mit einem Ordner auf iCloud Drive oder einem angeschlossenen USB-Laufwerk, ohne etwas zu kopieren.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Dateien auf diesem Gerät" image="/docs/guide/evervideo/img/evervideo-files-on-this-device.webp" >}}
{{< /cards >}}

## Spezielle Ordner

Im Dateien-Tab siehst du mehrere spezielle Ordner, die Evervideo automatisch erstellt und verwendet:

- **Downloads** — jede aus der Cloud heruntergeladene Datei erscheint hier standardmäßig. Anpassen in Einstellungen → Dateimanager → Heruntergeladene Dateien speichern in.
- **Player-Cache** — der Media-Player-Cache. Standardmäßig lädt der Player bevorstehende Videos für eine reibungslose Wiedergabe herunter. Du kannst den Cache in den App-Einstellungen deaktivieren oder einfach diesen Ordner löschen.
- **iCloud** — Dateien in diesem Ordner werden über alle deine mit demselben iCloud-Konto verbundenen Geräte synchronisiert.
- **Offline-Ordner** — wenn du einen Ordner, eine Wiedergabeliste, ein Album oder ein Genre als offline verfügbar markierst, werden die Dateien in diesen Ordner heruntergeladen.

## Obere Symbolleiste

Die obere Symbolleiste, unter der Navigationsleiste, bietet mehrere Aktionen, die du mit einer Wischgeste nach unten ein- oder ausblenden kannst:

- **Suche** — eine Suche im aktuellen Ordner oder Abschnitt durchführen.
- **Wiedergabe fortsetzen** — wenn in den Einstellungen aktiviert, Player-Warteschlange und letzte Videoposition für den aktuellen Ordner wiederherstellen.
- **Alle wiedergeben** — den aktuellen Ordner und seine Unterordner scannen und Dateien zur Player-Warteschlange hinzufügen.
- **Alle zufällig wiedergeben** — wie Alle wiedergeben, aber vor dem Hinzufügen mischen.

## Ordner-Optionen

Wenn du einen Ordner öffnest, tippe auf die **"..."**-Schaltfläche in der oberen rechten Ecke für diese Aktionen:

- **Auswählen** — Dateiauswahlmodus aktivieren.
- **Neuer Ordner** — einen neuen Ordner innerhalb des aktuellen Ordners erstellen.
- **Offline-Modus aktivieren** — Offline-Synchronisierung für den aktuellen Ordner einschalten. Neu online hinzugefügte Dateien werden automatisch heruntergeladen.
- **Dateien hochladen** — Dateien von deinem Gerät in den Online-Ordner hochladen.
- **Suche** — innerhalb des Ordners suchen.
- **Sortieren** — Dateien nach Name, Größe, Änderungsdatum oder Metadaten sortieren.
- **Raster- / Listenansicht** — zwischen Tabellenansicht und Miniaturansicht wechseln. Die Miniaturansicht zeigt große Video-Poster-Vorschauen.

## Auswahlmodus

Tippe auf **"..."** in der oberen rechten Ecke und wähle **Auswählen**, um den Auswahlmodus zu aktivieren. Neben jeder Datei und jedem Ordner erscheinen Kontrollkästchen. Tippe, um ein oder mehrere Elemente auszuwählen, und führe dann Batch-Aktionen aus: Als Nächstes wiedergeben, Später wiedergeben, Zur Bibliothek hinzufügen, Zur Wiedergabeliste hinzufügen, Kopieren, Hochladen, Verschieben, Umbenennen oder Löschen.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Auswahlmodus im Dateimanager" image="/docs/guide/evervideo/img/evervideo-selection-mode-in-files.webp" >}}
{{< /cards >}}

Wenn du verbundenen Cloud-Speicher lieber als schreibgeschützt behandeln möchtest (um versehentliche Löschungen zu verhindern), stelle Einstellungen → Dateimanager → Online-Dateien bearbeiten → Aus ein, um alle destruktiven Operationen aus der Benutzeroberfläche auszublenden.

## Dateiaktionen

Tippe auf das **"..."**-Symbol neben dem Titel einer Datei, um ihr Aktionsmenü anzuzeigen:

- **Als Nächstes wiedergeben** — die Datei oben in die Player-Warteschlange einfügen.
- **Später wiedergeben** — die Datei unten an die Player-Warteschlange anhängen.
- **Zur Bibliothek hinzufügen** — die Datei in deine Mediathek integrieren, geordnet nach Album und Genre.
- **Zur Wiedergabeliste hinzufügen** — die Datei zu einer bestehenden Wiedergabeliste hinzufügen oder eine neue erstellen.
- **Zu Favoriten hinzufügen** — die Datei zur Favoritenliste für schnellen Zugriff hinzufügen.
- **Herunterladen** — die Datei oder den Ordner für die Offline-Nutzung auf dein Gerät herunterladen.
- **Umbenennen** — die Datei direkt im Remote-Speicher umbenennen.
- **Verschieben** — die Datei in einen anderen Ordner in deinem Cloud-Speicher verschieben.
- **Zum Archiv hinzufügen** — die Datei in eine einzelne ZIP-Datei bündeln (Premium-Funktion).
- **Öffnen in** — die Datei über das System-Share-Sheet in eine andere kompatible App exportieren.
- **Löschen** — die Datei dauerhaft entfernen. **Diese Aktion kann nicht rückgängig gemacht werden.**

## Ordneraktionen

Für jeden Ordner in deinem Cloud-Speicher stehen viele Aktionen zur Verfügung, indem du auf das **"..."**-Symbol neben dem Ordnertitel tippst.

- **Alle wiedergeben** — die aktuelle Player-Warteschlange durch jedes Video im Ordner ersetzen.
- **Als Nächstes wiedergeben / Später wiedergeben** — den gesamten Ordner zur Warteschlange hinzufügen.
- **Zur Bibliothek hinzufügen** — den Inhalt des Ordners in deine Mediathek integrieren.
- **Zur Wiedergabeliste hinzufügen** — den gesamten Ordner zu einer Wiedergabeliste hinzufügen.
- **Zu Favoriten hinzufügen** — den Ordner zu deinen Favoriten hinzufügen.
- **Offline-Modus aktivieren** — über einen einfachen Download hinaus überwacht dies kontinuierlich den Ordner auf neue Dateien und lädt diese automatisch herunter, sobald sie online erscheinen.
- **Herunterladen** — alle Inhalte des Ordners für den Offline-Zugriff auf dein Gerät herunterladen.
- **Umbenennen / Verschieben** — den Ordner im Remote-Speicher umbenennen oder verschieben.
- **Zum Archiv hinzufügen** — den Ordnerinhalt in eine ZIP-Datei bündeln (Premium-Funktion).
- **Löschen** — den Ordner und seinen Inhalt dauerhaft entfernen. **Diese Aktion kann nicht rückgängig gemacht werden.**

## Übertragungswarteschlange

In der oberen rechten Ecke des Dateien-Tabs befindet sich eine **Übertragungs**-Schaltfläche (ein Symbol mit drehenden Pfeilen). Tippe darauf, um die Übertragungswarteschlange zu öffnen — eine Liste jedes aktiven Downloads und Uploads über alle deine Quellen hinweg, mit Echtzeit-Fortschritt, Geschwindigkeit und Restzeit pro Datei.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Dateiübertragungswarteschlange" image="/docs/guide/evervideo/img/evervideo-file-transfers.webp" >}}
{{< /cards >}}

Du kannst Übertragungen pausieren, fortsetzen, fehlgeschlagene wiederholen, Elemente neu anordnen, um bestimmte Downloads zu priorisieren, oder sie einzeln abbrechen. Du kannst auch die Übertragungswarteschlangengeschwindigkeit (maximale parallele Aufgaben), den Netzwerktyp (nur Wi-Fi oder Wi-Fi & Mobilfunkdaten) und Hintergrundübertragungen in Einstellungen → Dateimanager anpassen.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Aktionen in der Dateiübertragungswarteschlange" image="/docs/guide/evervideo/img/evervideo-file-transfers-actions.webp" >}}
{{< /cards >}}

## Offline-Modus und synchronisierte Offline-Ordner

Der Offline-Modus ist eine praktische Funktion, mit der du deine Lieblingsvideos ansehen kannst, auch wenn du nicht mit dem Internet verbunden bist. Wenn du den Offline-Modus für einen Ordner, eine Wiedergabeliste, ein Album oder ein Genre aktivierst, werden alle Dateien innerhalb dieser Sammlung automatisch auf dein Gerät zur Offline-Wiedergabe heruntergeladen. Sie erscheinen im Abschnitt Offline-Ordner.

Wenn du dem Remote-Server neue Dateien hinzufügst, werden diese auch automatisch heruntergeladen — sodass deine Offline-Sammlung aktuell bleibt, ohne dass du etwas tun musst. Um manuell neu zu synchronisieren, tippe auf die drei Punkte in der oberen rechten Ecke eines Offline-Ordners und wähle Synchronisieren.

Du kannst das Synchronisierungsintervall in Einstellungen → Dateimanager → Synchronisierungsintervall für Offline-Ordner anpassen.

Detaillierte Anweisungen sind [hier](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/) verfügbar.
