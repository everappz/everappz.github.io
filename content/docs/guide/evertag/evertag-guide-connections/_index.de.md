---
title: "Verbindungen"
date: 2020-02-01
description: "Erfahre, wie du Cloud-Speicher, NAS und deinen Computer mit Evertag verbindest. Greife direkt von Cloud-Speicher, persönlichem NAS oder Mac/PC auf Audiodateien zu und bearbeite sie."
keywords: [
  "Evertag Cloud-Einrichtung", "iCloud mit Evertag verbinden", "SMB-Dateizugriff iOS",
  "WebDAV Audio-Tag-Editor", "NAS Metadaten-Bearbeitung", "Wi-Fi Drive Evertag",
  "Audiodateien auf iPhone übertragen", "Evertag iTunes File Sharing", "FLAC-Tags aus Cloud bearbeiten"
]
tags: ["anleitung", "evertag", "verbindungen"]
readingTime: 11
---


Auf diesem Bildschirm kannst du verschiedene Quellen mit deinen Audiodateien verbinden. Du kannst beliebte Cloud-Dienste wie Google Drive, Dropbox, OneDrive, iCloud und andere integrieren sowie deinen Mac oder PC verbinden. Darüber hinaus hast du die Möglichkeit, Audiodateien auf Apple Time Capsule, WD Cloud Home oder einem NAS zu bearbeiten, das SMB oder WebDAV unterstützt.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evertag Connections Screen" image="/docs/guide/evertag/img/connections.webp" >}}
{{< /cards >}}

## Schneller Zugriff

Am oberen Rand des Tabs „Dateien" findest du eine **Schneller Zugriff**-Liste. Jeder Cloud-Ordner, den du zu den Favoriten hinzufügst – auch einer, der mehrere Ebenen tief vergraben ist – erscheint hier, damit du ihn aufrufen kannst, ohne jedes Mal durch übergeordnete Ordner navigieren zu müssen.

## Mit Cloud-Speicher verbinden

- Öffne die Registerkarte „Dateien" (auf iPad und Mac verwendest du den Abschnitt „Verbindungen" der Seitenleiste)
- Wähle „Cloud-Speicher verbinden" aus dem Menü
- Wähle einen Cloud-Speicherdienst aus der Liste
- Gib deine Anmeldedaten ein und tippe auf „Fertig."

Wenn Probleme auftreten, überprüfe deine Internetverbindung und deinen Benutzernamen/dein Passwort.
In der Premium-Version der App kannst du eine unbegrenzte Anzahl von Diensten hinzufügen.

## Unterstützte Cloud-Speicherdienste

Derzeit unterstützt die Anwendung die beliebtesten Cloud-Speicherdienste: iCloud Drive, Google Drive, Dropbox, OneDrive, Box, MEGA, Yandex.Disk, pCloud, Synology Drive, MediaFire, WD My Cloud Home, InfiniCLOUD (TeraCLOUD), HiDrive, OpenDrive, MyDrive, Put.io, Cloud Mail.ru, Baidu Pan (百度网盘) sowie jeden SMB- oder WebDAV-Server.

## Sicherheit und Datenschutz

Wir verwenden nur offizielle SDKs und sichere Verbindungen für die Interaktion mit verbundenen Cloud-Diensten. Dein Benutzername und dein Passwort sind für die Anwendung nicht zugänglich. Alle Anfragen der Anwendung an den Cloud-Dienst sind verschlüsselt.

Wenn du deinen Benutzernamen und dein Passwort eingibst, zeigt die Anwendung die offizielle Autorisierungsseite des Cloud-Dienstanbieters an, und der gesamte Autorisierungsprozess findet außerhalb der Anwendung statt. Nach erfolgreicher Autorisierung sendet der Cloud-Dienstanbieter ein Auth-Token an die Anwendung, das für API-Aufrufe verwendet wird.

Ein Auth-Token ist ein digitaler Schlüssel, der Drittanbieter-Apps die Interaktion mit dem Cloud-Speicher ermöglicht. Das Auth-Token wird auf deinem Gerät in einem sicheren Systemspeicher namens Keychain gespeichert. Du kannst deine Dateien vom verbundenen Cloud-Dienst auf das Gerät herunterladen; diese Dateien werden im Verzeichnis „Dokumente" der App abgelegt. Du kannst diese Dateien jederzeit mit dem integrierten Dateimanager entfernen.

Die Anwendung gibt keine Informationen aus dem verbundenen Cloud-Konto weiter. Du kannst den Zugriff auf dein Cloud-Konto jederzeit widerrufen, indem du die Kontoeinstellungsseite in deinem Webbrowser öffnest.

## Auth-Token widerrufen

Melde dich in einem Webbrowser bei deinem Konto an und navigiere zur Einstellungsseite. Dort findest du alle mit deinem Cloud-Konto verbundenen Drittanbieter-Apps und kannst sie entfernen, wenn du die Anwendung nicht mehr verwenden möchtest. Detaillierte Anweisungen sind [hier](/docs/howto/how-to-disconnect-third-party-app-from-your-google-account) verfügbar.

Du kannst auch die verbundenen Cloud-Konten in der Anwendung trennen, und das Auth-Token wird ebenfalls von deinem Gerät entfernt. Wenn du die Anwendung von deinem Gerät entfernst, werden alle heruntergeladenen Daten und Zugriffstoken ebenfalls entfernt.

## Cloud-Speicher trennen oder Konfiguration ändern

- Auf Cloud-Speicheroptionen zugreifen: Suche zunächst den Cloud-Speicher, den du in der App-Oberfläche verwalten möchtest.
- Auf die Schaltfläche „..." tippen: Neben dem Diensttitel siehst du eine „..."-Schaltfläche. Tippe darauf, um auf weitere Optionen zuzugreifen.
  - **Umbenennen**: Wenn du den Namen des Cloud-Dienstes in deiner Liste ändern möchtest, wähle „Umbenennen."
  - **Einstellungen**: Um die Konfiguration oder Authentifizierungsdaten des Cloud-Dienstes zu ändern, wähle „Einstellungen." Manchmal musst du den verbundenen Cloud-Dienst erneut autorisieren, wenn das Autorisierungstoken abgelaufen ist.
  - **Trennen**: Wenn du die Verbindung zwischen der App und dem Cloud-Dienst vollständig trennen möchtest, wähle „Trennen." Beachte, dass dadurch alle mit diesem Cloud-Dienst verknüpften Songs aus der Musikbibliothek deiner App entfernt werden, diese aber auf dem Server verbleiben.

## Mit Computer oder NAS verbinden

Du kannst auch deinen Computer, ein persönliches NAS oder andere Netzwerkgeräte über das SMB-, DLNA- oder WebDAV-Protokoll verbinden.

## Mit Computer über SMB verbinden

- Tippe auf „Cloud-Speicher verbinden" → SMB.
- Gib die IP-Adresse des Computers und den Namen des freigegebenen Ordners im URL-Feld im Format smb://computer-ip-adresse/freigegebener-ordner-name ein
- Wähle die Protokollversion: Automatische Version, SMB1, SMB2
- Gib Benutzername und Passwort ein (falls erforderlich)
- Tippe auf „Fertig."

Wenn die Verbindung erfolgreich ist, siehst du den verbundenen Speicher im Abschnitt „Cloud-Speicher."
Eine vollständige Anleitung zum Verbinden deines Mac oder PCs über SMB ist [hier](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/) verfügbar.

## Mit NAS über WebDAV verbinden

Alle Schritte sind dieselben, außer für das URL-Feld.
Die URL sollte im Format http://server-name oder https://server-name angegeben werden, wenn der Server SSL unterstützt.
Eine vollständige Anleitung zum Verbinden eines NAS über das WebDAV-Protokoll ist [hier](/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac) verfügbar.

## Verfügbare Geräte

Dieser Abschnitt zeigt alle Geräte in deinem lokalen Netzwerk an, mit denen du dich über die Anwendung verbinden kannst.
Gehe folgendermaßen vor, um eine Verbindung mit einem Gerät herzustellen:

- Öffne die App, gehe zur Registerkarte „Dateien" und tippe im Abschnitt „Lokales Netzwerk" auf „Verfügbare Geräte".
- Tippe in der Liste auf das Gerät, mit dem du dich verbinden möchtest.
- Gib bei Bedarf deine Anmeldedaten ein, um die Verbindung abzuschließen.

## Wi-Fi Drive

Wi-Fi Drive ist eine praktische Technologie, die drahtlose Dateiübertragungen von deinem Computer auf dein iOS-Gerät über einen Desktop-Browser ermöglicht.
Um diese Funktion effektiv nutzen zu können, stelle sicher, dass dein Gerät und dein Computer mit demselben Wi-Fi-Netzwerk verbunden sind.
Hier findest du eine Schritt-für-Schritt-Anleitung zur Verwendung von Wi-Fi Drive.

## Wi-Fi Drive aktivieren

- Öffne die Anwendung und gehe zur Registerkarte „Dateien".
- Wähle „Über Wi-Fi verbinden" im Abschnitt „Computer" (oder tippe auf die Wi-Fi-Schaltfläche in der oberen linken Ecke), um zum Wi-Fi Drive-Hauptbildschirm zu gelangen.
- Tippe auf „Wi-Fi Drive starten," um Wi-Fi Drive zu aktivieren.

## Auf Wi-Fi Drive von deinem Computer aus zugreifen

- Öffne auf deinem Computer (Desktop oder Laptop) einen Webbrowser (z. B. Chrome, Firefox oder Safari).
- Gib in der Adressleiste des Browsers die von der Anwendung bereitgestellte URL ein.

## Dateien drahtlos übertragen

Sobald die deinem iOS-Gerät entsprechende Webseite im Browser geöffnet wird, kannst du Dateien ganz einfach per Drag & Drop von deinem Computer auf die Webseite ziehen.
Die Dateien, die du ziehst und ablegst, werden auf dein iOS-Gerät übertragen und sind in der Anwendung zugänglich.

Detaillierte Anweisungen zur drahtlosen Dateiübertragung mit Wi-Fi Drive sind [hier](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive) verfügbar.

## iTunes File Sharing

iTunes File Sharing ist eine weitere Technologie, mit der du Dateien mithilfe der Finder-App auf deinem Mac und einem Lightning-Kabel von einem Computer auf ein Gerät übertragen kannst.
- Verbinde das Gerät einfach über ein Kabel mit dem Computer und starte die Finder-App auf deinem Mac.
- Öffne „Standorte" → „Dein verbundenes Gerät" → „Dateien" → und suche die aktuelle App.
- Tippe auf das App-Symbol, um alle freigegebenen Ordner anzuzeigen.
- Kopiere Dateien per Drag & Drop vom Computer in den freigegebenen Ordner auf dem Gerät.

Detaillierte Anweisungen zur Verwendung von iTunes File Sharing sind [hier](/docs/howto/how-to-play-local-itunes-files-on-my-iphone/) verfügbar.

## USB-Flashkarte verbinden

Wenn du eine SD-Karte oder einen USB-Stick hast, kannst du diese über einen Lightning- oder USB-C-Kartenleser auf iPhone/iPad verbinden oder direkt an einen Mac anschließen. Die App unterstützt derzeit Apple Certified-Kartenleser. Wir haben detaillierte Anweisungen zum Verbinden einer USB-Flashkarte mit deinem iPhone oder iPad und zur Verwaltung der darauf befindlichen Dateien [hier](/docs/howto/how-to-connect-a-usb-flashcard-to-the-iphone-and-listen-to-music-or-manage-files-located-on-it). Um den Inhalt des Laufwerks zu öffnen, verwende „Dateien öffnen...", „Ordner öffnen..." oder „Ordner verbinden" im Abschnitt **Dateien auf diesem iPhone/iPad/Mac** des Tabs „Dateien".

## Dateimanager

Sobald du einen Cloud-Speicherdienst verbunden hast, tippe auf dessen Symbol, um alle verfügbaren Dateien und Ordner anzuzeigen. Du kannst den integrierten Dateimanager verwenden, um mit diesen Dateien zu arbeiten – herunterladen, umbenennen, verschieben und mehr. Wenn du einen Download startest, erscheint die Datei in der Übertragungswarteschlange. Um die Übertragungswarteschlange anzuzeigen, gehe zu „Einstellungen" → „Dateimanager" → „Dateiübertragungsaufgaben" oder tippe auf die Schaltfläche „Dateiübertragungen", die während laufender Übertragungen in der Navigationsleiste erscheint. Alle heruntergeladenen Dateien und Ordner sind im Abschnitt „Dateien in dieser Anwendung" des Tabs „Dateien" verfügbar.

## Obere Symbolleiste

Die obere Symbolleiste, die sich praktischerweise unter der Navigationsleiste befindet, bietet mehrere nützliche Aktionen für einfachen Zugriff. Du kannst diese Symbolleiste durch eine einfache Wischgeste nach unten ein- oder ausblenden. Hier sind die verfügbaren Aktionen:

- **Suche**: Mit dieser Option kannst du eine schnelle Suche im aktuellen Verzeichnis durchführen, was es mühelos macht, bestimmte Dateien oder Ordner zu finden.

## Ordneroptionen

Wenn du einen Ordner in der App öffnest, findest du eine praktische Reihe von Aktionen, auf die du durch Tippen auf die Schaltfläche „..." in der oberen rechten Ecke des Bildschirms zugreifen kannst.
Hier ist eine Übersicht dieser Aktionen:

- **Auswählen**: Aktiviere den Dateiauswahlmodus. In diesem Modus kannst du eine oder mehrere Dateien im Ordner auswählen, was es einfach macht, Aktionen auf ausgewählte Elemente durchzuführen.
- **Neuer Ordner**: Erstelle einen neuen Ordner im aktuellen Ordner. Mit dieser Funktion kannst du deine Dateien organisieren und deine Bibliothek gut strukturiert halten.
- **Dateien hochladen**: Lade Dateien von deinem Gerät in den Online-Ordner hoch. Mit dieser Aktion kannst du Dateien in die Cloud oder auf einen Server übertragen und von überall darauf zugreifen.
- **Suche**: Suche nach bestimmten Dateien im aktuellen Ordner. Dies ist besonders nützlich, um bestimmte Elemente in einer großen Sammlung schnell zu finden.
- **Sortieren**: Sortiere Dateien im Ordner nach Kriterien wie Name, Größe oder Bearbeitungsdatum. Der Standard-Sortiermodus spiegelt in der Regel die Sortierreihenfolge auf dem Server wider, du kannst ihn jedoch nach deinen Wünschen ändern.
- **Raster-/Listenansicht**: Wechsle zwischen zwei Ansichtsmodi: Tabellenansicht und Miniaturansicht. Die Tabellenansicht zeigt Dateien in einer Liste, während die Miniaturansicht visuelle Darstellungen der Dateien anzeigt, was die Identifizierung von Inhalten auf einen Blick erleichtert.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evertag Cloud Folder Sort" image="/docs/guide/evertag/img/cloud-storage-sort.webp" >}}
{{< /cards >}}

## Online-Dateien bearbeiten

Wenn du mehrere Dateien in deinem Cloud-Speicher in dieser App verwalten musst, kannst du den Auswahlmodus verwenden, um deine Aktionen zu optimieren. Befolge diese Schritte für eine effektive Dateiverwaltung:

- **Auswahlmodus aktivieren**: Öffne die App auf deinem Gerät und navigiere zum Abschnitt mit deinem Cloud-Speicher. Suche in der oberen rechten Ecke nach der Schaltfläche „..." (Auslassungspunkte). Tippe darauf und wähle den Menüpunkt „Auswählen," um den Auswahlmodus zu aktivieren.
- **Dateien auswählen**: Du siehst Kontrollkästchen neben jeder aufgelisteten Datei oder jedem Ordner. Wähle eine oder mehrere Dateien oder Ordner aus, indem du einfach auf die Kontrollkästchen neben ihnen tippst.
- **Verschiedene Aktionen ausführen**: Sobald du die Dateien oder Ordner ausgewählt hast, die du verwalten möchtest, hast du Zugriff auf mehrere auf deine Bedürfnisse zugeschnittene Aktionen:

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evertag File Select" image="/docs/guide/evertag/img/cloud-storage-file-select.webp" >}}
{{< /cards >}}

## Dateiaktionen

Neben dem Titel der Datei siehst du ein Auslassungszeichen „..." (drei Punkte) – das ist das Aktionsmenü.
Tippe darauf, um eine Liste verfügbarer Aktionen anzuzeigen:

- **Audio-Tags bearbeiten**: Durch Auswahl dieser Option kannst du auf den integrierten Tag-Editor zugreifen, mit dem du Audio-Tags für die ausgewählte Datei ändern kannst. Die Datei wird vorübergehend in ein temporäres Verzeichnis heruntergeladen und nach Bestätigung der Änderungen wieder in den Speicher hochgeladen.
- **Zu Favoriten hinzufügen**: Diese Aktion fügt die Datei zu deiner Liste der Favoritendateien für schnellen und komfortablen Zugriff hinzu.
- **Herunterladen**: Wähle diese Aktion, um die Datei oder den Ordner auf dein Gerät herunterzuladen und sie für die Offline-Nutzung zugänglich zu machen.
- **Umbenennen**: Mit dieser Option kannst du die Datei direkt auf dem Remote-Speicher umbenennen, was eine individuelle Dateinamenvergabe ermöglicht.
- **Verschieben**: Wähle diese Aktion, um die Datei in einen anderen Ordner in deinem Cloud-Speicher zu verschieben, was bei der Aufrechterhaltung einer organisierten Dateistruktur hilft.
- **Öffnen in**: Verwende diese Aktion, um die Datei in eine andere kompatible App zu exportieren. Die Datei wird auf dein Gerät heruntergeladen, und anschließend wird das Teilen-Dialogfeld für weitere Freigabe oder Interaktion angezeigt.
- **Löschen**: Sei vorsichtig mit dieser Aktion, da sie die Datei dauerhaft aus deinem Cloud-Speicher entfernt. **Diese Löschung kann nicht rückgängig gemacht werden**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evertag File Options" image="/docs/guide/evertag/img/cloud-storage-file-options.webp" >}}
{{< /cards >}}

Wenn die Aktionsliste den verfügbaren Bildschirmbereich überschreitet, scrolle einfach nach unten im Aktionsmenü, um weitere Optionen anzuzeigen.

## Ordneraktionen

Für jeden Ordner in deinem Cloud-Speicher stehen verschiedene Aktionen zur Verfügung. Um auf diese Optionen zuzugreifen, tippe einfach auf das Auslassungssymbol „..." neben dem Ordnertitel. Wenn nicht alle Aktionen sichtbar sind, scrolle nach unten, um weitere anzuzeigen. Hier sind die verfügbaren Aktionen:

- **Zu Favoriten hinzufügen**: Verwende diese Aktion, um den Ordner zu deiner Liste der Favoritendateien für schnellen und komfortablen Zugriff hinzuzufügen.
- **Herunterladen**: Lade alle Inhalte des Ordners auf dein Gerät für den Offline-Zugriff herunter.
- **Umbenennen**: Benenne den Ordner direkt auf dem Remote-Speicher um.
- **Verschieben**: Verschiebe den Ordner an einen anderen Ort in deinem Cloud-Speicher.
- **Löschen**: Sei vorsichtig mit dieser Aktion, da sie den Ordner und seinen Inhalt dauerhaft aus deinem Cloud-Speicher entfernt. **Diese Aktion kann nicht rückgängig gemacht werden**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evertag Folder Options" image="/docs/guide/evertag/img/cloud-storage-folder-options.webp" >}}
{{< /cards >}}
