---
title: "So überträgst du deine Musikbibliothek zwischen Geräten in Evermusic: Schritt-für-Schritt-Anleitung"
description: "Übertrage ganz einfach deine Evermusic-Musikbibliothek, Wiedergabelisten, Albumcover und Einstellungen von einem iPhone, iPad oder Mac auf ein anderes mit Wi-Fi Drive und Backup-Tools."
date: 2024-12-29
tags: ["Musikbibliothek", "Übertragung", "WLAN", "Backup", "webdav", "Wiederherstellung"]
keywords: ["Musikbibliothek übertragen Evermusic", "Backup und Wiederherstellung Wiedergabelisten Evermusic", "Evermusic WiFi Drive", "Evermusic zwischen Geräten synchronisieren", "Evermusic Datenbank verschieben", "Evermusic Dateiübertragung", "Audioplayer Einstellungen wiederherstellen", "WebDAV Musikübertragung iOS"]
readingTime: 3
---

{{< ls-author-byline >}}


**Kurzfassung:** Um deine Evermusic-Bibliothek auf ein neues Gerät zu übertragen, erstelle ein Backup auf dem Quellgerät, starte Wi-Fi Drive, verbinde das zweite Gerät über dasselbe Netzwerk, lade das Backup und die Musikdateien herunter und stelle dann das Backup wieder her. Der gesamte Vorgang dauert je nach Bibliotheksgröße etwa 10 Minuten.

In dieser Anleitung führen wir dich durch die Übertragung deiner gesamten Musikbibliothek, einschließlich Datenbank, Albumcover und Einstellungen, von einem Gerät (iPhone oder Mac) auf ein anderes. Während die automatische Synchronisierung von Musikbibliothek und Wiedergabelisten eine für die Zukunft geplante Funktion ist, muss dieser Vorgang derzeit manuell durchgeführt werden.

## Schritt 1: Backup auf dem ersten Gerät erstellen

1. **Öffne die App auf deinem ersten Gerät** (dem Gerät mit deiner Musikbibliothek, deinen Wiedergabelisten und verbundenen Cloud-Diensten).
2. **Navigiere zu Einstellungen** und wähle die Option **Sichern und Wiederherstellen**.

![Backup und Wiederherstellung](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_44dbabc06ba844c0b665f17ac01fec84~mv2.png)

3. Wähle auf dem Bildschirm **Sichern und Wiederherstellen** die Elemente aus, die in deine Backup-Datei aufgenommen werden sollen:
   - **Datenbank** (enthält deine Musikbibliothek und Wiedergabelisten)
   - **Albumcover**
   - **Einstellungen**

Diese Optionen sind standardmäßig aktiviert.

![Backup-Optionen](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_160d11e81b104384a5fef09ae196c260~mv2.png)

4. Tippe auf **Anwendungsdaten sichern**, um den Vorgang zu starten.

![Anwendungsdaten sichern](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_5bab30ce6d7b4fcf8b67ad6bd18b5f21~mv2.png)

5. Sobald das Backup abgeschlossen ist, erscheint eine Informationsmeldung.

![Backup abgeschlossen](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_cc751d3e710941479102d286d0504a80~mv2.png)

Tippe auf **Datei anzeigen**, um die Backup-Datei im Verzeichnis **Dokumente** anzuzeigen. Backup-Dateien werden normalerweise im Ordner **Backup** gespeichert.

![Backup-Datei anzeigen](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_d857f23f0ad94ae8851f93baed15aeb1~mv2.png)

## Schritt 2: Wi-Fi Drive-Server starten

1. Gehe zum Bereich **Verbindungen** in der App.
2. Scrolle nach unten zu **Über Wi-Fi verbinden** und tippe darauf.

![Über Wi-Fi verbinden](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_7241696cb6a54f8d95d15cb9592bbeed~mv2.png)

3. Tippe auf dem nächsten Bildschirm auf **Wi-Fi Drive starten**.

- Optional kannst du einen Benutzernamen und ein Passwort für die Sicherheit festlegen, dies ist jedoch für Heimnetzwerke nicht erforderlich.

4. Nach dem Start siehst du die verfügbaren Serveradressen. Diese können für Desktop-Browser oder WebDAV-Apps verwendet werden, aber in dieser Anleitung fahren wir direkt mit den nächsten Schritten fort.

![Wi-Fi Drive gestartet](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_11ed60c4073640cc9aafda20cec8431c~mv2.png)

## Schritt 3: Zweites Gerät mit dem ersten verbinden

1. Öffne die App auf deinem zweiten Gerät (auf das du die Bibliothek übertragen möchtest).
2. Stelle sicher, dass beide Geräte mit demselben Wi-Fi-Netzwerk verbunden sind.
3. Öffne auf dem zweiten Gerät den Tab **Verbindungen** und wähle **Verfügbare Geräte**.

![Verfügbare Geräte](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_4d9abdd7dd80409caabfeca89535754d~mv2.png)

4. Du solltest eine WebDAV-Verbindung namens **Evermusic** sehen (den Server, den wir auf dem ersten Gerät gestartet haben). Tippe darauf, um dich zu verbinden.

5. Nach der Verbindung siehst du alle Ordner vom ersten Gerät.

![Mit erstem Gerät verbunden](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_3075c7ee8dfb41f6a2496f8be0673d37~mv2.png)

## Schritt 4: Dateiübertragung vorbereiten

1. Gehe auf dem zweiten Gerät zu **Einstellungen > Dateimanager** und aktiviere **Heruntergeladene Dateien speichern in - Jedes Mal fragen**.

- Dies stellt sicher, dass du den Zielordner für jeden Download auswählen kannst.

2. Kehre zum Tab **Verbindungen** zurück und navigiere zum verbundenen WebDAV-Server.

![Dateiübertragung vorbereiten](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_fb325a9cc68d419389ee76cd19b821d5~mv2.png)

## Schritt 5: Backup und Musikdateien übertragen

1. Öffne den Ordner **Backup** auf dem verbundenen WebDAV-Server.

![Backup-Ordner](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_91254ba6f64649adbc8a759899a8618a~mv2.png)

2. Tippe auf die Schaltfläche **Weitere Aktionen** (drei Punkte) neben der Backup-Datei und wähle **Herunterladen**.

3. Erstelle einen **Backup**-Ordner auf dem zweiten Gerät zum Speichern der heruntergeladenen Dateien. Bestätige deine Auswahl durch Tippen auf **Fertig**.

![Backup herunterladen](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_ffd617db2ab64bbcb580b70aa94fe3df~mv2.png)

4. Übertrage weitere Musikdateien:
   - Prüfe den Ordner **Downloads** oder andere relevante Ordner auf dem WebDAV-Server.

![Musikdateien übertragen](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_6536aba207bc4ff98af139f7dc8a2f45~mv2.png)

- Verwende die Option **Auswählen**, um Dateien auszuwählen, und tippe dann auf **Weitere Aktionen > Herunterladen**. Speichere sie im entsprechenden Ordner auf dem zweiten Gerät, um die gleiche Verzeichnisstruktur beizubehalten.

Das Ziel ist es, alle Dateien von deinem ersten Gerät auf dein aktuelles Gerät zu übertragen und sicherzustellen, dass die Ordnerstruktur identisch bleibt. So bleiben die Verknüpfungen in deiner Musikbibliothek und deinen Wiedergabelisten intakt. Beachte, dass lokale Dateien, die außerhalb des Dokumentenverzeichnisses der App auf deinem ersten Gerät gespeichert sind, separat übertragen werden müssen. Da die App im Wi-Fi Drive-Modus nicht auf diese Dateien zugreifen kann, musst du die System-Dateien-App für deren Übertragung verwenden.

![Übertragung abgeschlossen](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_352edb4aeb584d53b8646d7bf779de02~mv2.png)

## Schritt 6: Übertragungsfortschritt überwachen

1. Gehe auf dem zweiten Gerät zum Bereich **Lokale Dateien** (oder Tab **Downloads** auf iPad/Mac).

2. Tippe auf die Schaltfläche **Dateiübertragungen** in der oberen linken Ecke, um die Übertragungswarteschlange zu überwachen.

![Übertragung überwachen](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_82c35eccb18245fe8e1135ab86532a52~mv2.png)

## Schritt 7: Daten aus dem Backup wiederherstellen

1. Sobald die Backup-Datei und alle benötigten Audiodateien auf das zweite Gerät heruntergeladen wurden, öffne den Ordner **Backup**.

2. Tippe auf die Backup-Datei, und eine Bestätigungsmeldung wird angezeigt.

![Backup wiederherstellen](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_480c20fc3d664307b135881d04444fb5~mv2.png)

- **Hinweis:** Die Wiederherstellung ersetzt alle aktuellen Musikbibliotheksdaten, Wiedergabelisten, Einstellungen und Albumcover durch die Backup-Daten.

3. Tippe auf **Wiederherstellen**, um den Vorgang zu starten.

![Wiederherstellungsprozess](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_469647cffde34ae7a448f7928d1436a9~mv2.png)

4. Nach Abschluss der Wiederherstellung bestätigt eine Meldung den Erfolg.

![Wiederherstellung abgeschlossen](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_c6ca2dc848b64a26a30b511e9e4b79cd~mv2.png)

Überprüfe die Bereiche **Wiedergabelisten** oder **Bibliothek**, um die Wiederherstellung zu bestätigen.

![Wiederherstellung überprüfen](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_ff3f96fe50f845b392ef24f2de03a794~mv2.png)

## Schritt 8: Musikbibliothek neu indexieren

1. Für beste Ergebnisse indexiere deine Bibliothek neu, um sicherzustellen, dass alle Dateien erfolgreich erkannt werden.

2. Gehe zu **Einstellungen > Bibliothek > Lokalen Speicher scannen** und wähle **Scan starten**.

Wenn du diese Schritte befolgst, überträgst du erfolgreich deine Musikbibliothek, Wiedergabelisten und Einstellungen auf ein anderes Gerät. Wenn du auf Probleme stößt, zögere nicht, den Support zu kontaktieren.

## Häufig gestellte Fragen

{{% ls-details title="Kann ich meine Evermusic-Bibliothek ohne Wi-Fi übertragen?" closed="true" %}}
Wi-Fi Drive erfordert, dass beide Geräte im selben Wi-Fi-Netzwerk sind. Es gibt derzeit keine Bluetooth- oder Mobilfunk-Übertragungsoption. Alternativ kannst du AirDrop oder die Dateien-App verwenden, um die Backup-Datei und Musikordner manuell zwischen Geräten zu verschieben.
{{% /ls-details %}}

{{% ls-details title="Werden meine Cloud-Dienst-Verbindungen mit dem Backup übertragen?" closed="true" %}}
Das Backup enthält deine Datenbank, Wiedergabelisten, Albumcover und Einstellungen. Anmeldedaten für Cloud-Dienste sind aus Sicherheitsgründen nicht enthalten. Du musst deine Cloud-Konten nach der Wiederherstellung auf dem neuen Gerät erneut verbinden.
{{% /ls-details %}}

{{% ls-details title="Was passiert mit meiner bestehenden Bibliothek auf dem zweiten Gerät?" closed="true" %}}
Die Wiederherstellung eines Backups ersetzt alle vorhandenen Musikbibliotheksdaten, Wiedergabelisten, Einstellungen und Albumcover auf dem zweiten Gerät. Erstelle zuerst ein separates Backup des zweiten Geräts, wenn du dessen Daten beibehalten möchtest.
{{% /ls-details %}}

{{% ls-details title="Funktioniert dieser Vorgang zwischen iPhone und Mac?" closed="true" %}}
Ja. Evermusic unterstützt die Wi-Fi Drive-Übertragung zwischen jeder Kombination von iPhone, iPad und Mac. Beide Geräte müssen nur im selben Wi-Fi-Netzwerk sein.
{{% /ls-details %}}

{{% ls-details title="Wie lange dauert die Übertragung?" closed="true" %}}
Die Übertragungszeit hängt von der Größe deiner Musikbibliothek und deiner Wi-Fi-Geschwindigkeit ab. Eine typische Bibliothek von einigen Gigabyte wird in 5-15 Minuten über ein Standard-Heimnetzwerk übertragen.
{{% /ls-details %}}
