---
title: "Dateien vom Computer auf das iPhone übertragen mit dem SMB-Protokoll"
description: "Erfahre, wie du große Dateien von deinem Mac oder Windows PC auf dein iPhone oder iPad mit Evermusic und dem SMB-Protokoll überträgst und darauf zugreifst. Eine Schritt-für-Schritt-Anleitung für nahtloses Streaming und Dateiverwaltung."
date: 2022-03-17
readingTime: 3
tags: ["cloud", "streaming", "computer", "mp3", "file", "downloader", "manager", "pc", "mac", "sharing", "windows", "smb"]
keywords: ["Dateien auf iPhone übertragen SMB", "PC-Musik auf iPhone streamen", "Mac mit iPhone verbinden SMB", "Evermusic SMB Einrichtung", "auf Computerdateien vom iPhone zugreifen", "Windows Musikfreigabe iOS", "SMB Dateiübertragung Evermusic"]
---

{{< ls-author-byline >}}


**Kurzfassung:** Verwende Evermusic auf deinem iPhone oder iPad, um auf Dateien zuzugreifen, die auf deinem Mac oder Windows PC über dein lokales Netzwerk via SMB gespeichert sind. Keine Kabel, kein iTunes, kein Cloud-Upload erforderlich. Aktiviere die Dateifreigabe auf deinem Computer, verbinde dich in der App und durchsuche oder spiele deine Dateien drahtlos ab.

Hast du eine umfangreiche Sammlung großer Dateien auf deinem MAC oder PC und möchtest mühelos von deinem iPhone oder iPad darauf zugreifen? Unsere Apps bieten eine einfache Lösung.

Befolge diese Schritte, um den nahtlosen Zugriff zwischen deinem Computer und iOS-Gerät mit dem SMB-Protokoll zu ermöglichen:

## Schritt 1: SMB-Protokoll auf deinem Computer aktivieren

**Für MAC:**

1. Öffne die "Systemeinstellungen" auf deinem MAC.
2. Klicke auf "Freigabe".
3. Aktiviere den Dienst "Dateifreigabe".
4. Füge deinen Musikordner zum Abschnitt "Freigegebene Ordner" hinzu. Füge einen Benutzer hinzu und wähle die Berechtigungsstufe (Lesen & Schreiben oder Nur Lesen). Du kannst "Jeder: Nur Lesen" für den hinzugefügten Musikordner wählen.

   ![Mac Einstellungsbildschirm](/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_4c8f67e6cad0498080909244213f84af~mv2.png)

5. Merke dir die Computer-URL (smb://192.168.xx.xx), da du diese in den nächsten Schritten benötigst.
6. Klicke auf "Optionen" und aktiviere "Dateien und Ordner über SMB freigeben".

   ![Mac Dateifreigabe-Bildschirm](/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_32c05fd0930a4ec28256afe40c0ba8a5~mv2.png)

7. Aktiviere "Windows-Dateifreigabe" für verfügbare Konten.

   ![Mac SMB-Freigabe-Bildschirm](/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_26acaa067aae40788465c1698b0458dc~mv2.png)

**Für Windows PC:**

1. Klicke mit der rechten Maustaste auf deinen Musikordner.
2. Wähle "Eigenschaften".
3. Navigiere zur Registerkarte "Freigabe".
4. Klicke auf "Freigeben..."
5. Wähle die Personen aus, mit denen du den Ordner teilen möchtest, und lege die Berechtigungsstufe fest. Du kannst "Jeder: Lesen" für den gewählten Musikordner auswählen.

   ![Windows SMB-Freigabe-Bildschirm](/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_c503c5d0d1f44daeb14d5a4cadfe9ac2~mv2.png)

6. Klicke auf "Fertig".
7. Klicke im Fenster "Dateifreigabe" auf "Fertig" und merke dir den Ordnerpfad.

   ![Windows SMB freigegebener Ordner](/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_350e2dca694b41bcade8f455acc4e481~mv2.png)

## Schritt 2: Dein iOS-Gerät verbinden

1. Öffne die App auf deinem iPhone oder iPad.
2. Gehe zur Registerkarte "Verbindungen".

   {{< figure
  src="/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_1b1864a302194414a6ec4dc14f95bfaf~mv2.png"
  alt="Evermusic Verbindungen-Bildschirm"
  caption="Evermusic Verbindungen-Bildschirm"
  width="400"
>}}

*Wenn dein Computer im Abschnitt "Verfügbare Geräte" erscheint:*

Wenn dein Computer nach dem Tippen auf "Verfügbare Geräte" im Abschnitt "Lokales Netzwerk" sichtbar ist und du im vorherigen Schritt "Jeder: Nur Lesen" ausgewählt hast, tippe einfach auf deinen Computer und er wird automatisch verbunden.

*Wenn dein Computer nicht automatisch erscheint:*

1. Tippe auf "Cloud-Speicher verbinden".
2. Wähle "SMB" auf dem Bildschirm "Cloud-Speicher verbinden".

   
{{< figure
  src="/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_fd5a7b81f9cf427e99ccb0024c0a686c~mv2.jpeg"
  alt="Evermusic Cloud-Dienst verbinden Bildschirm"
  caption="Evermusic Cloud-Dienst verbinden Bildschirm"
  width="400"
>}}

3. Gib auf dem Bildschirm "SMB-Verbindung" die Server-URL mit dem Pfad des freigegebenen Ordners ein. Du kannst den Servernamen oder die Server-IP verwenden:

   ```
   smb://ameleshko.local/Music/ 
   smb://192.168.0.102/Music/ 
   smb://192.168.0.102/
   ```

4. Gib deinen Benutzernamen und dein Passwort ein oder lass diese Felder leer, wenn du im vorherigen Schritt "Jeder: Nur Lesen" ausgewählt hast.
5. Das Feld "WORKGROUP" ist optional und sollte verwendet werden, wenn du ein Active Directory Domain hast.

  {{< figure
  src="/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_b6a9a4ad317447768f7f38b41bc07aca~mv2.png"
  alt="Evermusic SMB-Connector-Bildschirm"
  caption="Evermusic SMB-Connector-Bildschirm"
  width="400"
>}}

6. Nachdem du deinen Computer über das SMB-Protokoll verbunden hast, erscheint er im Abschnitt "Cloud-Speicher" auf dem Bildschirm "Verbindungen".
7. Öffne den verbundenen Dienst und navigiere zum gewünschten Ordner.

  {{< figure
  src="/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_ed605ed873184662bbc26e75651cc8d8~mv2.png"
  alt="Evermusic geöffneter SMB-Ordner"
  caption="Evermusic geöffneter SMB-Ordner"
  width="400"
>}}

8. Du kannst den integrierten Dateimanager verwenden, um deine Dateien nach Bedarf zu bearbeiten.

  {{< figure
  src="/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_a514e7cbd5ba43aa9a49646a5cf138b4~mv2.jpeg"
  alt="Evermusic Dateimanager"
  caption="Evermusic Dateimanager"
  width="400"
>}}

## Schritt 3: Workaround für SMB2-Ordner mit Sonderzeichen

Manchmal können Probleme mit Ordnern auftreten, die Sonderzeichen enthalten, wenn du das SMB2-Protokoll verwendest. Hier sind einige Schritte zur Lösung dieses Problems:

1. **SMB 1 aktivieren:**  
   • Als vorübergehende Lösung versuche, SMB 1 auf deinem Server und in den App-Einstellungen zu aktivieren. Dies kann helfen, die Probleme mit Sonderzeichen in Ordnernamen zu umgehen.

2. **System-Dateiöffnungsmenü verwenden:**  
   • Navigiere zu "Lokale Dateien".  
   • Scrolle nach unten zum Abschnitt "Dateien auf diesem Gerät".  
   • Tippe auf "Dateien öffnen..." oder "Ordner öffnen...".  
   • Finde deinen Server und wähle die benötigten Dateien oder Ordner aus.  
   • Tippe auf "Öffnen", um deine Auswahl zu bestätigen.

3. **Alternative Protokolle:**  
   • Wenn das Problem weiterhin besteht, erwäge die Verbindung zu deinem NAS über WebDAV- oder DLNA-Protokolle, falls dein NAS diese Optionen unterstützt. Diese Protokolle können Sonderzeichen möglicherweise besser verarbeiten.

Durch Befolgen dieser Schritte kannst du die Probleme mit Sonderzeichen in Ordnernamen bei Verwendung des SMB2-Protokolls beheben.

## Fazit

Mit diesen Schritten kannst du mühelos auf deine umfangreiche Sammlung von Dateien von deinem MAC oder PC auf deinem iPhone oder iPad mit unseren Apps zugreifen.

## Häufig gestellte Fragen

{{% ls-details title="Kann ich ohne iTunes auf Dateien auf meinem PC von meinem iPhone zugreifen?" closed="true" %}}
Ja. Evermusic verbindet sich über SMB in deinem lokalen Wi-Fi-Netzwerk mit deinem Computer. Keine iTunes- oder Finder-Synchronisierung erforderlich. Aktiviere die Dateifreigabe auf deinem PC und verbinde dich direkt über die App.
{{% /ls-details %}}

{{% ls-details title="Funktioniert der SMB-Dateizugriff über das Internet?" closed="true" %}}
Nein. SMB ist ein lokales Netzwerkprotokoll. Dein iPhone und Computer müssen sich im selben Wi-Fi-Netzwerk befinden. Für den Fernzugriff lade Dateien in einen Cloud-Dienst wie Google Drive oder Dropbox hoch und verbinde dich in Evermusic damit.
{{% /ls-details %}}

{{% ls-details title="Auf welche Dateitypen kann ich über SMB zugreifen?" closed="true" %}}
Evermusic unterstützt MP3, FLAC, AAC, WAV, AIFF, OGG, WMA, ALAC und andere Audioformate. Du kannst auch Nicht-Audio-Dateien mit dem integrierten Dateimanager durchsuchen und verwalten.
{{% /ls-details %}}

{{% ls-details title="Kann ich Dateien von einem NAS auf mein iPhone per SMB übertragen?" closed="true" %}}
Ja. Die meisten NAS-Geräte (Synology, QNAP, WD My Cloud und andere) unterstützen SMB. Verbinde dich mit deinem NAS mit denselben Schritten in dieser Anleitung.
{{% /ls-details %}}

{{% ls-details title="Muss ich Dateien auf mein iPhone kopieren, um sie abzuspielen?" closed="true" %}}
Nein. Evermusic streamt Dateien direkt von deinem Computer oder NAS über das Netzwerk. Dateien werden nicht auf dein iPhone kopiert, es sei denn, du wählst, sie für die Offline-Wiedergabe herunterzuladen.
{{% /ls-details %}}

{{% ls-details title="Ist SMB-Dateifreigabe sicher?" closed="true" %}}
Die SMB-Dateifreigabe funktioniert nur in deinem lokalen Netzwerk. Andere Geräte in anderen Netzwerken können nicht auf deine freigegebenen Ordner zugreifen. Für zusätzliche Sicherheit verwende einen Benutzernamen und ein Passwort anstelle des anonymen (Jeder) Zugangs.
{{% /ls-details %}}
