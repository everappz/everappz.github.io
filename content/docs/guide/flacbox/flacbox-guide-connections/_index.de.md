---
title: "Verbindungen"
date: 2020-02-01
description: "Erfahre, wie du Cloud-Dienste und NAS-Geräte mit Flacbox verbindest. Streame hochauflösende Musik von iCloud Drive, Dropbox, Google Drive, OneDrive, MEGA, Box, pCloud, Synology Drive, Yandex Disk und mehr. Verwende SMB, WebDAV, DLNA, FTP / SFTP, Wi-Fi Drive, iTunes / Finder File Sharing und USB-Flash-Laufwerke."
keywords: [
  "Flacbox Cloud-Einrichtung", "Google Drive mit Flacbox verbinden", "SMB Musik-Streaming",
  "WebDAV iOS-Player", "DLNA Musik-App", "NAS Audio-Streaming", "Wi-Fi Drive iPhone",
  "Dateien auf iPhone übertragen", "Flacbox iTunes File Sharing", "NAS mit iPhone verbinden",
  "Synology Drive Musik-App", "QNAP Musik-App", "Bluesound Musik-App",
  "Flacbox pCloud", "Flacbox MEGA", "Flacbox OneDrive", "Flacbox Yandex Disk",
  "Flacbox HiDrive", "Flacbox MediaFire", "Last.fm Scrobbling Musik-App",
  "iXpand Flash Drive Musik", "USB DAC iPhone"
]
tags: ["anleitung", "flacbox", "verbindungen", "cloud", "NAS"]
readingTime: 12
---


Auf diesem Bildschirm kannst du jede Quelle verbinden, die deine Musik enthält. Du kannst beliebte Cloud-Dienste wie Dropbox, Google Drive, iCloud Drive, OneDrive, MEGA, Box, pCloud, Yandex Disk, Synology Drive und viele mehr integrieren und außerdem deinen Mac, PC oder NAS über Standardprotokolle verbinden. Ob deine Sammlung bei einem streamingfreundlichen Dienst wie Dropbox liegt oder auf einem persönlichen NAS wie Synology, QNAP, Buffalo, Apple Time Capsule oder WD My Cloud Home, Flacbox verbindet sich mit allen über einen einzigen Bildschirm.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Verbindungen-Bildschirm" image="/docs/guide/flacbox/img/connections-main.webp" >}}
{{< /cards >}}

## Mit Cloud-Speicher verbinden

- Öffne den Tab **Verbindungen**.
- Wähle **Cloud-Speicher verbinden** aus dem Menü.
- Wähle einen Cloud-Speicherdienst aus der Liste.
- Gib deine Zugangsdaten auf der offiziellen Autorisierungsseite des Cloud-Anbieters ein und tippe dann auf **Fertig**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Cloud-Speicherdienst hinzufügen" image="/docs/guide/flacbox/img/add-cloud-storage.webp" >}}
{{< /cards >}}

Wenn Probleme auftreten, überprüfe deine Internetverbindung und deinen Benutzernamen / dein Passwort. In der Premium-Version der App kannst du eine unbegrenzte Anzahl von Diensten hinzufügen; die kostenlose Version unterstützt bis zu drei.

## Unterstützte Cloud-Speicherdienste, Medienserver und Protokolle

Flacbox unterstützt eine außergewöhnlich breite Palette von Quellen für deine Musik. Alles unten Aufgeführte funktioniert über einen einzigen Bildschirm **Cloud-Speicher verbinden**.

**Persönlicher Cloud-Speicher:** iCloud Drive · Dropbox · OneDrive · Google Drive · MEGA · Box · pCloud · Yandex Disk · WD My Cloud Home · MediaFire · TeraCLOUD (InfiniCLOUD) · HiDrive · IceDrive · Koofr · OpenDrive · MyDrive · Put.io · Cloud Mail.ru · Internxt · Proton Drive · AliDrive (阿里云盘) · Baidu Pan (百度网盘).

**Selbst gehostete Server:** Plex · Jellyfin · Emby · Subsonic (und jeder Subsonic-kompatible Server — Airsonic, Funkwhale, Gonic, Logitech Media Server, Ampache) · Navidrome · Nextcloud (und ownCloud über die gemeinsame API) · Synology Drive · QNAP.

**NAS- und Dateifreigabe-Protokolle:** SMB (SMB1, SMB2, Auto) · WebDAV (HTTP / HTTPS) · FTP · FTPS · SFTP (SSH File Transfer Protocol, Passwort- oder Public-Key-Authentifizierung) · NFS · DLNA / UPnP (Wiedergabe und Download).

**S3-kompatibler Objektspeicher:** AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces und jeder andere S3-API-Endpunkt.

**Erkennung im lokalen Netzwerk:** Der Bereich „Verfügbare Geräte“ listet automatisch jeden Bonjour / mDNS-Dienst in deinem Wi-Fi-Netzwerk auf, sodass du nur tippen musst, um eine Verbindung herzustellen, ohne eine IP-Adresse einzugeben.

Jede Verbindung nutzt das **offizielle SDK oder offene Protokoll** des Dienstes, mit OAuth-basierter Autorisierung, wo dies unterstützt wird. Du kannst mehrere Konten desselben Dienstes verbinden (zum Beispiel zwei Google-Drive-Konten, eine private Dropbox neben einer beruflichen oder sowohl einen Plex- als auch einen Jellyfin-Server) und sie im Bildschirm Verbindungen nebeneinander durchsuchen.

## Sicherheit und Datenschutz

Wir verwenden nur offizielle SDKs und sichere Verbindungen für die Interaktion mit verbundenen Cloud-Diensten. Dein Benutzername und dein Passwort sind für die Anwendung nicht zugänglich — alle Übertragungen sind TLS-verschlüsselt.

Wenn du deinen Benutzernamen und dein Passwort eingibst, zeigt dir die Anwendung die offizielle Autorisierungsseite des Cloud-Dienstanbieters, und der gesamte Autorisierungsprozess findet außerhalb der Anwendung statt. Der Cloud-Dienstanbieter sendet dann nach erfolgreicher Autorisierung ein Auth-Token an die Anwendung, und dieses Token wird für API-Aufrufe verwendet.

Ein Auth-Token ist ein digitaler Schlüssel, mit dem Drittanbieter-Anwendungen in deinem Namen mit dem Cloud-Speicher interagieren können. Das Token wird auf deinem Gerät im sicheren Systemspeicher von Apple (Schlüsselbund) gespeichert, der im Ruhezustand verschlüsselt und durch deinen Gerätecode oder deine biometrische Sperre geschützt ist. Du kannst Dateien aus verbundenen Cloud-Diensten auf dein Gerät herunterladen; diese Dateien werden im Dokumente-Verzeichnis der App abgelegt und können jederzeit mit dem integrierten Dateimanager entfernt werden.

Die Anwendung teilt keine Informationen aus deinen verbundenen Cloud-Konten mit Everappz, Werbetreibenden oder Dritten. Du kannst den Zugriff auf dein Cloud-Konto jederzeit widerrufen, indem du die Seite mit den Kontoeinstellungen in deinem Webbrowser öffnest.

## Auth-Token widerrufen

Um ein Auth-Token zu widerrufen, melde dich in einem Webbrowser bei deinem Cloud-Konto an und navigiere zur Seite für Sicherheit oder verbundene Apps. Dort findest du jede Drittanbieter-App, die mit deinem Cloud-Konto verbunden ist, und kannst jede davon entfernen, wenn du sie nicht mehr verwenden möchtest. Detaillierte Anweisungen für Google-Konten sind [hier](/docs/howto/how-to-disconnect-third-party-app-from-your-google-account) verfügbar.

Du kannst das Cloud-Konto auch direkt in der Anwendung trennen. Dabei wird das Auth-Token sofort von deinem Gerät gelöscht. Wenn du die Anwendung von deinem Gerät deinstallierst, werden alle heruntergeladenen Daten und Zugriffstoken automatisch mit entfernt.

## Cloud-Speicher trennen oder Konfiguration ändern

- **Auf Cloud-Speicher-Optionen zugreifen** — suche den verbundenen Dienst im Bildschirm **Verbindungen**.
- **Tippe auf die Schaltfläche „...“** neben dem Namen des Dienstes, um weitere Optionen zu öffnen:
  - **Umbenennen** — ändere den Namen des Cloud-Dienstes, wie er in deiner Liste erscheint.
  - **Einstellungen** — ändere die Konfiguration oder die Authentifizierungsdaten. Manchmal musst du den verbundenen Cloud-Dienst erneut autorisieren, wenn das Autorisierungstoken abgelaufen ist.
  - **Trennen** — trenne die Verbindung zwischen der App und dem Cloud-Dienst vollständig. Dadurch werden alle mit diesem Dienst verknüpften Titel aus der Musikbibliothek der App entfernt, auf dem Server bleiben sie jedoch unberührt.

## Mit einem Computer oder NAS verbinden

Du kannst auch deinen Computer, dein persönliches NAS oder andere Netzwerkgeräte über die Protokolle SMB, DLNA oder WebDAV verbinden. Das ist der einfachste Weg, eine bestehende Musikbibliothek zu Hause, ob sie auf einem Mac, einem Windows-PC, einer Synology oder einem NAS liegt, ohne Kopieren in Flacbox einzubinden.

## Mit einem Computer über SMB verbinden

- Tippe auf **Cloud-Speicher verbinden → SMB**.
- Gib die IP-Adresse des Computers und den Namen des freigegebenen Ordners im URL-Feld im Format `smb://computer-ip-address/shared-folder-name` ein.
- Wähle die Protokollversion: **Automatisch**, **SMB1** oder **SMB2**.
- Gib deinen Benutzernamen und dein Passwort ein (falls erforderlich).
- Tippe auf **Fertig**.

Wenn die Verbindung erfolgreich ist, siehst du den verbundenen Speicher im Bereich **Cloud-Speicher**. Ein vollständiges Tutorial dazu, wie du deinen Mac oder PC über SMB verbindest, ist [hier](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/) verfügbar.

## Mit einem NAS über WebDAV verbinden

Alle Schritte sind dieselben wie bei SMB, mit Ausnahme des URL-Felds. Die URL sollte das Format `http://server-name` haben oder `https://server-name`, wenn der Server SSL unterstützt. WebDAV funktioniert mit **Synology, QNAP, Nextcloud, ownCloud** und vielen anderen Servern, überall dort, wo ein WebDAV-Endpunkt verfügbar ist.

Ein vollständiges Tutorial dazu, wie du ein NAS über WebDAV verbindest, ist [hier](/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac) verfügbar.

## Mit einem Computer oder NAS über DLNA verbinden

Du kannst auch eine Musikbibliothek auf deinem Windows-PC oder persönlichen NAS über das DLNA / UPnP-Protokoll freigeben und in der App darauf zugreifen, wie [hier](/docs/howto/how-to-enable-dlna-media-server-on-windows-10-and-play-your-music-on-iphone) beschrieben. DLNA ist ein beliebtes, weit verbreitetes Protokoll, erlaubt dir aber nur das Abspielen oder Herunterladen von Musik. Du kannst auf einem DLNA-Server keine Dateien hochladen oder neue Ordner erstellen.

## Mit einem NAS oder Server über FTP, FTPS oder SFTP verbinden

Flacbox unterstützt auch die klassischen Dateiübertragungsprotokolle. Um einen Server über FTP oder FTPS zu verbinden, tippe auf **Cloud-Speicher verbinden → FTP**, gib die Host-URL im Format `ftp://server-name` ein (oder `ftps://server-name` für eine verschlüsselte Verbindung), gib deinen Benutzernamen und dein Passwort an und tippe dann auf **Fertig**. Für **SFTP** (SSH File Transfer Protocol) wähle stattdessen **SFTP** und gib entweder ein Passwort oder ein SSH-Schlüsselpaar an. Beides funktioniert mit NAS-Geräten, Linux-Hosts und jedem Server mit einem FTP / FTPS / SSH-Dienst.

## Mit einer NFS-Freigabe verbinden

Flacbox unterstützt **NFS** (Network File System), praktisch für Linux-Hosts, BSD-Server und NAS-Geräte, die Musikbibliotheken lieber über NFS als über SMB bereitstellen. Wähle **NFS** im Menü **Cloud-Speicher verbinden**, gib die Serveradresse und den exportierten Pfad ein und tippe auf **Fertig**.

## Einen Plex Media Server verbinden

Flacbox kann sich direkt mit einem Plex Media Server verbinden und deine Musikbibliothek nach Künstlern, Alben, Genres und Wiedergabelisten durchsuchen. Tippe auf **Cloud-Speicher verbinden → Plex**, melde dich mit deinem Plex-Konto an, wähle einen Server aus, und die Bibliothek erscheint neben deinen Cloud-Diensten. Plex-Server im selben lokalen Netzwerk werden außerdem automatisch im Bereich **Verfügbare Geräte** erkannt.

## Einen Jellyfin- oder Emby-Server verbinden

Sowohl **Jellyfin** (Open Source) als auch **Emby** (kommerziell) funktionieren nativ in Flacbox. Tippe auf **Cloud-Speicher verbinden → Jellyfin** oder **Emby**, gib deine Server-URL (etwa `http://server-ip:8096`) und deine Zugangsdaten ein, und deine Musikbibliothek ist bereit zum Streamen. Wie bei Plex werden Bibliotheken im lokalen Netzwerk automatisch unter **Verfügbare Geräte** aufgelistet.

## Einen Subsonic- oder Navidrome-Server verbinden

Flacbox spricht die Subsonic-API und funktioniert daher mit **Subsonic** selbst, **Navidrome** und jedem anderen Subsonic-kompatiblen Server, darunter Airsonic, Funkwhale, Gonic, Logitech Media Server (LMS) und Ampache. Tippe auf **Cloud-Speicher verbinden → Subsonic**, gib die Server-URL und deine Zugangsdaten ein, und die Bibliothek erscheint im Bildschirm Verbindungen. Das ist der einfachste Weg, Flacbox Zugriff auf eine selbst gehostete Musiksammlung zu geben, ohne die zugrunde liegende Dateifreigabe offenzulegen.

## Mit S3-kompatiblem Objektspeicher verbinden

Für Selbsthoster und Audiophile, die Cloud-Objektspeicher nutzen, bietet Flacbox einen S3-kompatiblen Connector. Tippe auf **Cloud-Speicher verbinden → S3-Speicher** und gib dann die Endpunkt-URL, die Region, den Zugriffsschlüssel, den geheimen Schlüssel und den Bucket-Namen ein. Das funktioniert mit AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces und jedem anderen Dienst, der einen S3-API-Endpunkt bereitstellt.

## Verfügbare Geräte

Dieser Bereich zeigt jedes Gerät in deinem lokalen Netzwerk, mit dem du dich von Flacbox aus über die Bonjour-Erkennung verbinden kannst. So stellst du eine Verbindung her:

- Öffne die App und gehe zum Bereich **Verfügbare Geräte** unter Verbindungen.
- Tippe auf das Gerät, mit dem du dich verbinden möchtest.
- Gib bei Bedarf deine Anmeldedaten ein, um die Verbindung abzuschließen.

Das ist der schnellste Weg, eine SMB-, WebDAV- oder DLNA-Freigabe in deinem Heimnetzwerk zu finden, ohne IP-Adressen manuell einzugeben.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Verfügbare Geräte im lokalen Netzwerk" image="/docs/guide/flacbox/img/available-devies.webp" >}}
{{< /cards >}}

## Wi-Fi Drive

Wi-Fi Drive ist eine praktische Technologie, mit der du Dateien drahtlos über jeden Desktop-Browser von deinem Computer auf dein iOS-Gerät übertragen kannst. Damit diese Funktion zuverlässig arbeitet, stelle sicher, dass dein Gerät und dein Computer mit demselben Wi-Fi-Netzwerk verbunden sind. Hier ist eine Schritt-für-Schritt-Anleitung zur Nutzung von Wi-Fi Drive.

### Wi-Fi Drive aktivieren

- Öffne die Anwendung und gehe zum Tab **Verbindungen**.
- Wähle **Über Wi-Fi verbinden**, um den Hauptbildschirm von Wi-Fi Drive zu öffnen.
- (Optional) Lege einen Benutzernamen und ein Passwort für den eingebetteten Webserver fest, um den Zugriff zu schützen.
- Tippe auf **Wi-Fi Drive starten**, um Wi-Fi Drive zu aktivieren.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Wi-Fi Drive" image="/docs/guide/flacbox/img/wifi-drive.webp" >}}
{{< /cards >}}

### Wi-Fi Drive auf deinem Computer aufrufen

- Öffne auf deinem Computer (Desktop oder Laptop) einen Webbrowser (zum Beispiel Chrome, Firefox oder Safari).
- Gib in die Adressleiste des Browsers die von der Anwendung angezeigte URL ein.

### Dateien drahtlos übertragen

Sobald die Webseite deines iOS-Geräts im Browser geöffnet ist, kannst du Dateien ganz einfach per Drag-and-Drop von deinem Computer auf die Webseite ziehen. Die abgelegten Dateien werden auf dein iOS-Gerät übertragen und sind anschließend in Flacbox verfügbar.

Du kannst Wi-Fi Drive auch direkt im Finder unter macOS (Gehe zu → Mit Server verbinden…) oder im Datei-Explorer unter Windows (Netzlaufwerk verbinden…) einbinden und dein iPhone oder iPad wie ein normales Netzlaufwerk verwenden.

Detaillierte Anweisungen zur drahtlosen Dateiübertragung mit Wi-Fi Drive sind [hier](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive) verfügbar.

## iTunes / Finder File Sharing

iTunes File Sharing (unter macOS Catalina und neuer jetzt Finder File Sharing) ist eine weitere Möglichkeit, Dateien per Lightning- oder USB-C-Kabel von einem Computer auf ein Gerät zu übertragen.

- Verbinde das Gerät per Kabel mit dem Computer und starte **Finder** auf dem Mac (oder **iTunes** unter Windows).
- Öffne **Orte → Dein verbundenes Gerät → Dateien** und suche die Flacbox-App.
- Tippe auf das App-Symbol, um alle freigegebenen Ordner anzuzeigen.
- Kopiere Dateien per Drag-and-Drop vom Computer in den freigegebenen Ordner auf dem Gerät.

Detaillierte Anweisungen zur Nutzung von Finder File Sharing sind [hier](/docs/howto/how-to-play-local-itunes-files-on-my-iphone/) verfügbar.

## Ein USB-Flash-Laufwerk verbinden

Wenn du eine SD-Karte oder ein USB-Laufwerk hast, kannst du es mit einem Lightning-auf-USB- / SD-Kartenleser oder als USB-C-Laufwerk (auf dem iPad und iPhone 15 / 16 / 17 / Pro) anschließen. Die App unterstützt von Apple zertifizierte Kartenleser und iXpand Flash Drives. Stecke ein iXpand Flash Drive in den Lightning-Anschluss und öffne die Anwendung. Du siehst dann die Meldung „Externes Gerät verbunden“ und die Geräteinformationen. Tippe auf das Symbol des Flash-Laufwerks, um auf den Musikordner zuzugreifen, und tippe auf eine beliebige Audiodatei, um die Wiedergabe zu starten.

Detaillierte Anweisungen dazu, wie du ein USB-Flash-Laufwerk mit deinem iPhone verbindest und darauf gespeicherte Musik hörst oder Dateien verwaltest, findest du [hier](/docs/howto/how-to-connect-a-usb-flashcard-to-the-iphone-and-listen-to-music-or-manage-files-located-on-it).

## Datei-Manager

Sobald du einen Cloud-Speicherdienst verbunden hast, tippe auf sein Symbol, um alle verfügbaren Dateien und Ordner anzuzeigen. Mit dem integrierten Dateimanager kannst du mit diesen Dateien arbeiten: herunterladen, umbenennen, verschieben, hochladen, löschen und mehr. Wenn du einen Download startest, erscheint die Datei in der Übertragungswarteschlange. Um die Übertragungswarteschlange zu öffnen, gehe zum Tab Lokale Dateien und tippe auf das Symbol mit den drehenden Pfeilen oben links. Alle heruntergeladenen Dateien und Ordner sind im Bereich Lokale Dateien verfügbar.

## Obere Symbolleiste

Die obere Symbolleiste befindet sich praktisch unter der Navigationsleiste und bietet mehrere nützliche Aktionen für den schnellen Zugriff. Du kannst sie mit einer einfachen Wischgeste nach unten ein- oder ausblenden.

- **Suchen** — führe eine schnelle Suche im aktuellen Verzeichnis durch, um bestimmte Dateien oder Ordner mühelos zu finden.
- **Wiedergabe fortsetzen** — wenn in den App-Einstellungen aktiviert, stellt dies die Audio-Player-Warteschlange und die letzte Wiedergabeposition für den aktuellen Ordner wieder her. Praktisch, um dort weiterzumachen, wo du aufgehört hast.
- **Alle wiedergeben** — durchsucht den aktuellen Ordner und seine Unterordner und fügt alle gefundenen Audiodateien zu einer neuen Player-Warteschlange hinzu. Nützlich, wenn du jeden Titel in einem Verzeichnis abspielen möchtest.
- **Alle zufällig wiedergeben** — wie „Alle wiedergeben“, mischt die Dateien aber, bevor sie zur Audio-Player-Warteschlange hinzugefügt werden. Ideal, um einen alten Musikordner neu zu entdecken.

## Ordner-Optionen

Wenn du einen Ordner öffnest, findest du über die Schaltfläche **„...“** oben rechts eine praktische Auswahl an Aktionen.

- **Auswählen** — aktiviere den Dateiauswahlmodus. Damit kannst du eine oder mehrere Dateien im Ordner auswählen und Aktionen auf die gesamte Auswahl anwenden.
- **Neuer Ordner** — erstelle einen neuen Ordner im aktuellen Ordner. Ideal, um deine Bibliothek gut strukturiert zu halten.
- **Offline-Modus aktivieren** — schalte den Offline-Modus für den aktuellen Ordner ein. Der Offline-Modus geht über einfaches Herunterladen hinaus: Er überwacht den Ordner aktiv auf Änderungen. Wenn du online neue Dateien hinzufügst, erscheinen sie automatisch auf deinem Gerät.
- **Dateien hochladen** — lade Dateien von deinem Gerät in den Online-Ordner hoch. So sind sie über denselben Cloud-Dienst von überall aus zugänglich.
- **Suchen** — suche nach bestimmten Dateien im aktuellen Ordner.
- **Sortieren** — sortiere Dateien nach Name, Größe, Änderungsdatum oder Metadaten. Die Standardsortierung entspricht der Sortierung auf dem Server, du kannst sie aber nach deinen Wünschen ändern.
- **Raster- / Listenansicht** — wechsle zwischen Tabellenansicht und Miniaturansicht. Die Tabellenansicht zeigt eine kompakte Liste, die Miniaturansicht große Cover-Vorschauen zur schnellen visuellen Orientierung.

## Online-Dateien bearbeiten

Wenn du mehrere Dateien in deinem Cloud-Speicher verwalten möchtest, verwende den **Auswahlmodus**, um deine Aktionen zu vereinfachen:

- **Auswahlmodus aktivieren** — tippe auf die Schaltfläche **„...“** oben rechts und wähle **Auswählen**.
- **Dateien auswählen** — neben jeder Datei und jedem Ordner erscheinen Kontrollkästchen. Tippe, um ein oder mehrere Elemente auszuwählen.
- **Aktionen ausführen** — sobald du die Dateien oder Ordner ausgewählt hast, stehen dir „Als Nächstes wiedergeben“, „Später wiedergeben“, „Zur Bibliothek hinzufügen“, „Zur Wiedergabeliste hinzufügen“, „Kopieren“, „Hochladen“, „Verschieben“, „Umbenennen“ und „Löschen“ zur Verfügung.

Wenn du verbundenen Cloud-Speicher lieber als schreibgeschützt behandeln möchtest (um versehentliches Löschen zu verhindern), stelle Einstellungen → Dateimanager → Online-Dateien bearbeiten → Aus ein, um alle destruktiven Vorgänge in der Oberfläche auszublenden.

## Dateiaktionen

Tippe auf das Symbol **„...“** neben dem Dateinamen, um das Aktionsmenü zu öffnen:

- **Als Nächstes wiedergeben** — füge die Datei oben in die Player-Warteschlange ein, sodass sie direkt nach dem aktuellen Titel abgespielt wird.
- **Später wiedergeben** — hänge die Datei unten an die Player-Warteschlange an.
- **Zur Bibliothek hinzufügen** — nimm die Datei in deine Musikbibliothek auf, sortiert nach Künstler, Album, Genre oder Komponist.
- **Zur Wiedergabeliste hinzufügen** — füge die Datei zu einer vorhandenen Wiedergabeliste hinzu oder erstelle eine neue.
- **Audio-Tags bearbeiten** — öffne den integrierten Tag-Editor, um Metadaten zu ändern. Bei Online-Dateien wird der Titel vorübergehend heruntergeladen, bearbeitet und nach deiner Bestätigung wieder hochgeladen.
- **Zu Favoriten hinzufügen** — füge die Datei für den schnellen Zugriff zu deiner Favoritenliste hinzu.
- **Herunterladen** — lade die Datei oder den Ordner für die Offline-Nutzung auf dein Gerät herunter.
- **Umbenennen** — benenne die Datei direkt im Remote-Speicher um.
- **Verschieben** — verschiebe die Datei in einen anderen Ordner in deinem Cloud-Speicher.
- **Öffnen in** — exportiere die Datei in eine andere kompatible App. Die Datei wird auf dein Gerät heruntergeladen, dann erscheint das Teilen-Menü des Systems.
- **Löschen** — entferne die Datei dauerhaft aus deinem Cloud-Speicher. **Diese Aktion kann nicht rückgängig gemacht werden.**

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Weitere Aktionen für eine Datei im verbundenen Cloud-Speicher" image="/docs/guide/flacbox/img/more-actions-for-file-in-connected-cloud-storage.webp" >}}
{{< /cards >}}

Wenn die Liste der Aktionen nicht auf den Bildschirm passt, scrolle im Aktionsmenü einfach nach unten, um weitere Optionen zu sehen.

## Ordneraktionen

Für jeden Ordner in deinem Cloud-Speicher stehen dir zahlreiche Aktionen zur Verfügung, wenn du auf das Symbol **„...“** neben dem Ordnernamen tippst. Wenn du nicht alle Aktionen siehst, scrolle nach unten, um weitere anzuzeigen.

- **Alle wiedergeben** — ersetze die aktuelle Player-Warteschlange durch alle Elemente im ausgewählten Ordner.
- **Als Nächstes wiedergeben** — füge den gesamten Ordner oben in die Player-Warteschlange ein.
- **Später wiedergeben** — hänge den Ordnerinhalt unten an die Player-Warteschlange an.
- **Zur Bibliothek hinzufügen** — nimm den Inhalt des Ordners in deine Musikbibliothek auf.
- **Zur Wiedergabeliste hinzufügen** — füge den gesamten Ordner zu einer Wiedergabeliste hinzu. Du kannst auch eine neue Wiedergabeliste erstellen; ihr Name wird automatisch aus dem Ordnernamen übernommen.
- **Zu Favoriten hinzufügen** — füge den Ordner für den schnellen Zugriff zu deinen Favoriten hinzu.
- **Offline-Modus aktivieren** — mehr als ein einfacher Download: Der Ordner wird laufend auf neue Dateien überwacht, die automatisch heruntergeladen werden, sobald sie online erscheinen.
- **Herunterladen** — lade den gesamten Inhalt des Ordners für den Offline-Zugriff auf dein Gerät herunter.
- **Umbenennen** — benenne den Ordner direkt im Remote-Speicher um.
- **Verschieben** — verschiebe den Ordner an einen anderen Ort in deinem Cloud-Speicher.
- **Zum Archiv hinzufügen** — bündle den Ordnerinhalt in einer einzigen ZIP-Datei (Premium-Funktion).
- **Löschen** — entferne den Ordner und seinen Inhalt dauerhaft aus deinem Cloud-Speicher. **Diese Aktion kann nicht rückgängig gemacht werden.**

## Schnellzugriff

Der Bereich Schneller Zugriff befindet sich oben auf dem Bildschirm. Er bietet dir schnellen Zugriff auf deine Favoriten und zuletzt geöffneten Dateien aus verbundenen Cloud-Diensten. Jedes Mal, wenn du eine Datei oder einen Ordner aus der Cloud öffnest, wird sie zur Liste der zuletzt geöffneten Dateien hinzugefügt. Um diese Liste zu leeren, öffne Zuletzt verwendet, tippe auf die Schaltfläche Weitere Aktionen und wähle „Liste löschen“. Du kannst außerdem tief verschachtelte Ordner als Favoriten markieren, um schnell darauf zuzugreifen, ohne dich durch die Verzeichnisstruktur klicken zu müssen.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Online-Links und Schnellzugriff" image="/docs/guide/flacbox/img/online-links.webp" >}}
{{< /cards >}}

## Weitere Dienste

Dieser Bereich zeigt zusätzliche Funktionen, die dein Erlebnis erweitern. Derzeit unterstützt die App **Last.fm**-Scrobbling: Wenn verbunden, werden deine Wiedergabestatistiken automatisch an dein Last.fm-Konto gesendet. Später kannst du dein Last.fm-Profil besuchen, um Hörstatistiken anzusehen und personalisierte Musikempfehlungen zu erhalten. Detaillierte Anweisungen zur Einrichtung sind [hier](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm) verfügbar.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Last.fm verbinden" image="/docs/guide/flacbox/img/last-fm-connect.webp" >}}
{{< /cards >}}
