---
title: "So verbindest du den internen Speicher des Bluesound VAULT mit Evermusic, Flacbox, Evertag"
date: 2022-03-10
description: "Erfahre, wie du von Evermusic, Flacbox und Evertag aus über das SMB-Protokoll auf die interne Festplatte des Bluesound VAULT zugreifst, um Audiodateien zu verwalten, zu bearbeiten und abzuspielen."
keywords: ["bluesound vault", "smb-speicher verbinden", "evermusic smb", "flacbox vault", "evertag smb", "nas-speicher musik", "vault internes laufwerk"]
tags: ["evermusic", "verbinden", "bluesound vault"]
readingTime: 1
---

{{< ls-author-byline >}}


**Zusammenfassung:** Verbinde dich über SMB mit dem internen Speicher deines Bluesound VAULT mit Evermusic, Flacbox oder Evertag. Finde die IP-Adresse des VAULT in der BluOS-App, gib sie als SMB-Verbindung mit Gastzugang ein und beginne, deine Musikdateien abzuspielen oder zu verwalten.

Der Bluesound VAULT verfügt über eine interne Festplatte und fungiert als Netzwerkspeicher (NAS). Der Zugriff auf die interne Festplatte des VAULT ermöglicht es dir, Dateien hinzuzufügen/zu löschen und Metadaten-Tags aus unseren Apps Evermusic, Flacbox, Evertag zu bearbeiten.

**Im Folgenden findest du die Schritte zum Zugriff auf die interne Festplatte deines VAULT:**

1. Wähle in der BluOS-App **Hilfe > Diagnose**.

2. Ermittle auf der Seite **Diagnose** die **IP-Adresse** des VAULT. Diese **IP-Adresse** wird in den nächsten Schritten verwendet.

3. Öffne Evermusic, Flacbox oder Evertag.

   ![Everappz-Anwendungen](/docs/howto/how-to-connect-bluesound-vault-s-internal-storage-from-the-evermusic-flacbox-evertag/21260c_fba6c71e08a34c2ca755fd4e3b21ee6d~mv2.jpg)

4. Öffne den Bildschirm "Verbindungen" und wähle den Menüpunkt "Cloud-Speicher verbinden".

   ![Evermusic Verbindungen-Bildschirm](/docs/howto/how-to-connect-bluesound-vault-s-internal-storage-from-the-evermusic-flacbox-evertag/21260c_3828fec0f2794cfb84e43db5344bfe33~mv2.png)

5. Wähle den Cloud-Dienst "SMB".

   ![Evermusic Cloud-Dienst verbinden-Bildschirm](/docs/howto/how-to-connect-bluesound-vault-s-internal-storage-from-the-evermusic-flacbox-evertag/21260c_41d5a37fc4004e47875983cf450b25ea~mv2.png)

6. Gib auf dem "SMB-Konfigurationsbildschirm" die URL im folgenden Format ein:

   ```
   SMB://<<VAULT-IP>>
   ```

   Ersetze `<<VAULT-IP>>` durch die in Schritt 2 ermittelte **IP-Adresse**.

   **Hinweis:** Lass die Felder Benutzername und Passwort leer, da der VAULT-Speicher den GAST-Modus unterstützt.

   ![Evermusic SMB-Verbindungsbildschirm](/docs/howto/how-to-connect-bluesound-vault-s-internal-storage-from-the-evermusic-flacbox-evertag/21260c_f8fc082181d34a97aabc07f766cfc0a9~mv2.png)

7. Tippe auf die Schaltfläche "Anmelden", um die Konfiguration zu speichern.

8. Öffne den verbundenen Cloud-Speicher, navigiere in den Ordner mit Audiodateien und tippe auf eine beliebige Datei, um den Audio-Player zu starten.

   ![Evermusic Geöffneter SMB-Server-Bildschirm](/docs/howto/how-to-connect-bluesound-vault-s-internal-storage-from-the-evermusic-flacbox-evertag/21260c_7995f7c14e0d457e9a41b0bebe9838ce~mv2.png)

9. Du kannst Dateien auch mit dem integrierten Dateimanager bearbeiten.

   ![Evermusic Dateimanager-Bildschirm](/docs/howto/how-to-connect-bluesound-vault-s-internal-storage-from-the-evermusic-flacbox-evertag/21260c_d925743af9384755a17b699b304d70af~mv2.png)

Mit diesen einfachen Schritten kannst du mühelos auf die interne Festplatte deines Bluesound VAULT zugreifen und deine Musikbibliothek mit Evermusic, Flacbox oder Evertag verwalten.

## FAQ

{{% ls-details title="Benötige ich einen Benutzernamen und ein Passwort, um mich mit dem Bluesound VAULT zu verbinden?" closed="true" %}}
Nein. Der Bluesound VAULT unterstützt Gastzugang (anonym) über SMB. Lass die Felder Benutzername und Passwort bei der Konfiguration der Verbindung leer.
{{% /ls-details %}}

{{% ls-details title="Kann ich Musik-Tags auf dem Bluesound VAULT bearbeiten?" closed="true" %}}
Ja. Mit Evertag kannst du Metadaten-Tags (Titel, Künstler, Album usw.) von Audiodateien bearbeiten, die direkt auf der internen Festplatte des VAULT gespeichert sind.
{{% /ls-details %}}

{{% ls-details title="Welche Protokolle unterstützt der Bluesound VAULT?" closed="true" %}}
Der Bluesound VAULT stellt seinen internen Speicher über SMB (Server Message Block) zur Verfügung. Evermusic, Flacbox und Evertag unterstützen alle SMB-Verbindungen, was die Verbindung unkompliziert macht.
{{% /ls-details %}}

{{% ls-details title="Kann ich Musik vom VAULT streamen, ohne Dateien auf mein iPhone zu kopieren?" closed="true" %}}
Ja. Sobald du über SMB verbunden bist, kannst du Audiodateien direkt vom internen Laufwerk des VAULT streamen, ohne sie auf dein Gerät zu kopieren.
{{% /ls-details %}}
