---
title: "So spielst du deine Musik von Mac / PC / Linux / NAS auf dem iPhone mit dem Kodi DLNA-Server ab"
date: 2025-07-25
description: "Streame Musik von deinem Computer oder NAS auf dein iPhone über Wi-Fi mit Kodi DLNA und der Evermusic-App."
keywords: ["kodi dlna server", "musik auf iphone streamen", "musik von nas abspielen", "evermusic dlna", "mac zu iphone musik", "windows zu iphone musik", "kodi dlna iphone", "dlna audio streaming"]
tags: ["dlna", "kodi", "evermusic", "iphone", "Musikstreaming", "mac", "nas", "linux", "lokales Netzwerk"]
readingTime: 5
---

{{< ls-author-byline >}}


**Zusammenfassung:** Installiere Kodi auf deinem Mac, PC, Linux oder NAS, aktiviere den DLNA/UPnP-Server und streame deine gesamte Musikbibliothek auf iPhone oder iPad mit der kostenlosen Evermusic- oder Flacbox-App über Wi-Fi. Keine Abonnements erforderlich.

## Einführung

Wenn du einen **Mac, Windows-PC, Linux-Rechner oder ein NAS-Gerät** besitzt, kannst du ihn ganz einfach in einen **persönlichen Musikserver** zu Hause verwandeln, indem du [Kodi](https://kodi.tv/) verwendest, eine kostenlose und quelloffene Medienplattform. Mit Kodis integriertem **DLNA/UPnP-Server** kannst du deine gesamte Musikbibliothek auf jeden DLNA-kompatiblen Client streamen, einschließlich deinem iPhone oder iPad.

In dieser Anleitung zeigen wir dir Schritt für Schritt, wie du:

- Kodi auf deinem Mac oder PC installierst  
- deine Musikordner zum Teilen einrichtest  
- den DLNA-Musikserver aktivierst  
- mit der **Evermusic**- oder **Flacbox**-App für iOS auf diese Musik zugreifst

Diese Einrichtung ist zu 100% kostenlos — keine Abonnements, nur deine eigene Musik, die über dein Wi-Fi-Netzwerk gestreamt wird. Ob du versuchst, deine große MP3-Sammlung zu organisieren, FLAC über Wi-Fi zu hören oder einfach deine lokale Musik ohne Synchronisierung über iTunes zu genießen — diese Einrichtung ist perfekt für dich.

## Kodi auf deinem Mac / PC / Linux / NAS herunterladen und installieren

Besuche zunächst die offizielle Kodi-Website:

🔗 https://kodi.tv/

{{< cards cols="1">}}
{{< ls-card subtitle="Kodi-Hauptseite" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/1_kodi_main_page.webp" >}}
{{< /cards >}}

Klicke auf **Downloads** und scrolle, um die Version für deinen Computer zu finden.
Wähle dein Betriebssystem. In diesem Beispiel verwenden wir **macOS**.

{{< cards cols="1">}}
{{< ls-card subtitle="Kodi-Downloadseite" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/2_kodi_downloads_page.webp" >}}
{{< /cards >}}

Klicke auf **Intel (x86/64)**, wenn du einen Intel Mac hast, oder **Apple Silicon** für M1, M2, M3 Mac, um den Download zu starten.

{{< cards cols="1">}}
{{< ls-card subtitle="macOS-Installationsprogramm wählen" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/3_kodi_macos_downloads.webp" >}}
{{< /cards >}}

Bitte warte einen Moment, während das Installationsprogramm heruntergeladen wird.

{{< cards cols="1">}}
{{< ls-card subtitle="Kodi heruntergeladen" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/4_kodi_downloaded.webp" >}}
{{< /cards >}}

Nach dem Download findest du die `.dmg`-Datei in deinem **Downloads**-Ordner.

{{< cards cols="1">}}
{{< ls-card subtitle="Kodi installieren" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/5_kodi_installer_in_downloads_folder.webp" >}}
{{< /cards >}}

Doppelklicke auf die heruntergeladene Datei, um das Installationsprogramm zu starten.
Ziehe Kodi in deinen **Programme**-Ordner, um die Installation durchzuführen.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Installiere Kodi durch Ziehen in Programme" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/6_install_kodi_mac.webp" >}}
{{< /cards >}}

Starte Kodi. Möglicherweise musst du es unter **Systemeinstellungen → Sicherheit & Datenschutz → Trotzdem öffnen** erlauben.

{{< cards cols="1">}}
{{< ls-card subtitle="Kodi-Hauptbildschirm" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/7_kodi_main_screen.webp" >}}
{{< /cards >}}

## Musik zur Kodi-Bibliothek hinzufügen

Klicke auf das **Zahnradsymbol** (Einstellungen) auf dem Startbildschirm.

{{< cards cols="1">}}
{{< ls-card subtitle="Kodi-Einstellungen" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/8_kodi_settings.webp" >}}
{{< /cards >}}

Navigiere zu **Medieneinstellungen → Bibliothek**. Aktiviere **Bibliothek beim Start aktualisieren** für Video- und Musikbibliothek zur automatischen Indizierung.

{{< cards cols="1">}}
{{< ls-card subtitle="Bibliothekseinstellungen" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/9_kodi_library_settings.webp" >}}
{{< /cards >}}

Gehe dann zum Bereich **Musik** und klicke auf **Musik hinzufügen**.

{{< cards cols="1">}}
{{< ls-card subtitle="Musikordner hinzufügen" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/12_kodi_add_music_folder.webp" >}}
{{< /cards >}}

Durchsuche und wähle den Ordner, in dem deine Musik gespeichert ist.

{{< cards cols="1">}}
{{< ls-card subtitle="Musikquelle wählen" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/13_kodi_add_music_source.webp" >}}
{{< /cards >}}

Füge die Musikquelle zu Kodi hinzu.

{{< cards cols="1">}}
{{< ls-card subtitle="Musikquelle hinzufügen" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/14_kodi_music_source_added.webp" >}}
{{< /cards >}}

Bestätige und lass Kodi deine Musikbibliothek scannen.

{{< cards cols="1">}}
{{< ls-card subtitle="Musikquellen bestätigen" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/15_kodi_add_media_to_library_confirmation.webp" >}}
{{< /cards >}}

Warte einen Moment, während deine Bibliothek gescannt und vollständig aufgebaut wird.

{{< cards cols="1">}}
{{< ls-card subtitle="Musikbibliothek wird gescannt" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/16_kodi_scanning_library.webp" >}}
{{< /cards >}}

## Kodis DLNA-Server aktivieren

Gehe zu **Einstellungen → Dienste → UPnP/DLNA**.

Aktiviere die Option: **Meine Bibliotheken freigeben**.

Kodi fungiert jetzt als DLNA-Server in deinem lokalen Wi-Fi-Netzwerk.

{{< cards cols="1">}}
{{< ls-card subtitle="DLNA in Kodi aktivieren" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/21_kodi_enable_dlna_server.webp" >}}
{{< /cards >}}

## Kodi-Bibliothek öffnen

Klicke mit der rechten Maustaste, um das Einstellungsfenster zu schließen und die Kodi-Hauptbibliothek zu öffnen.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Rechtsklick für Zugriff auf die Kodi-Bibliothek" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/17_right_mouse_click_move_to_settings_and_main_library_showing_music.webp" >}}
{{< /cards >}}

## Musikstreaming-App für iOS herunterladen

Hol dir eine kostenlose iOS-DLNA-Client-App, mit der du Musik aus einer Vielzahl von Cloud-Speicherdiensten und DLNA-Servern streamen kannst.

- Verwende **Evermusic**, wenn deine Sammlung hauptsächlich aus MP3 und anderen Standard-Audioformaten besteht.
- Wähle **Flacbox**, wenn du eine Hi-Res-Musikbibliothek in Formaten wie FLAC, ALAC oder DSD hast.

Beide Apps sind für **iOS** und **macOS** verfügbar und kostenlos nutzbar.

{{< ls-app-details ids="885367198, 1097564256" notes="false" >}}

## DLNA-Quelle hinzufügen

Nachdem du die iOS-App heruntergeladen hast, öffne den Bereich **Alle Verbindungen**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Hauptseitenleiste der Evermusic-App" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/18_evermusic_app_main_sidebar.webp" >}}
{{< /cards >}}

Scrolle nach unten und tippe auf **Lokales Netzwerk - Verfügbare Geräte**, um DLNA-Server zu entdecken.
In diesem Bereich siehst du alle verfügbaren Geräte in deinem lokalen Netzwerk. Dein **Kodi DLNA-Server** sollte hier erscheinen. Tippe auf den Kodi-Server, um eine Verbindung herzustellen.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Verfügbare DLNA-Geräte in Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/19_evermusic_app_available_devices.webp" >}}
{{< /cards >}}

Evermusic zeigt die über Kodi freigegebenen Bibliotheksordner an.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Kodi-Musikbibliothek in Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/22_evermusic_app_kodi_dlna_music_library.webp" >}}
{{< /cards >}}

Navigiere zum Ordner **Songs**, um alle verfügbaren Audiodateien auf deinem DLNA-Server anzuzeigen.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Songs aus dem Remote-Ordner aufgelistet" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/23_evermusic_app_songs_on_remote_folder.webp" >}}
{{< /cards >}}

Tippe auf eine beliebige Audiodatei, um sofort mit dem Streaming zu beginnen.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="MP3-Datei wird in Evermusic abgespielt" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/24_evermusic_app_playing_mp3.webp" >}}
{{< /cards >}}

Kehre zum Bereich **Verbindungen** zurück. Der hinzugefügte DLNA-Server erscheint nun hier. Tippe auf sein Symbol, um jederzeit eine Verbindung herzustellen. Du kannst auch andere Cloud-Dienste von diesem Bildschirm aus mit denselben Schritten verbinden.

Du kannst hier auch **Last.fm-Scrobbling** aktivieren. Wiedergabestatistiken werden in deinem Last.fm-Konto gespeichert und bieten später personalisierte Musikempfehlungen.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Verbindungen in Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/25_evermusic_app_connections_with_dlna.webp" >}}
{{< /cards >}}

## Musikbibliothek aufbauen

Sowohl **Evermusic** als auch **Flacbox** ermöglichen es dir, Musik zu deiner Bibliothek hinzuzufügen und sie nach **Metadaten-Tags** wie Künstlern, Alben, Genres und Komponisten zu organisieren.

Öffne zunächst den Bereich **Bibliothek**. Tippe oben rechts auf die Schaltfläche **Weitere Aktionen** und wähle **Dateien hinzufügen**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Evermusic-Musikbibliothek" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/26_evermusic_library_music.webp" >}}
{{< /cards >}}

Wähle die Musikquelle, in diesem Fall **Verbindungen**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Neue Musik in Evermusic hinzufügen" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/27_evermusic_add_music.webp" >}}
{{< /cards >}}

Finde den **Kodi DLNA-Server** in den Verbindungen und tippe darauf, um Ordner und Dateien anzuzeigen.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="DLNA-Server für Musikimport wählen" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/28_evermusic_select_dlna_server.webp" >}}
{{< /cards >}}

Wähle die Ordner oder Dateien, die du hinzufügen möchtest, und tippe auf **Fertig**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Musikordner zum Hinzufügen auswählen" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/29_evermusic_select_music_folder.webp" >}}
{{< /cards >}}

Die App scannt deine ausgewählten Dateien und organisiert sie mithilfe von Metadaten in Bereiche wie Künstler, Alben, Genres und Komponisten.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Musikbibliothek mit Kategorien" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/30_evermusic_library_with_categories.webp" >}}
{{< /cards >}}

## Wiedergabelisten erstellen

Du kannst auch deine eigenen Wiedergabelisten erstellen.

Öffne zunächst den Tab **Wiedergabelisten**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Tab Wiedergabelisten in Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/31_evermusic_playlists_tab.webp" >}}
{{< /cards >}}

Tippe auf die **Plus (+)**-Taste und wähle **Neue Wiedergabeliste**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Neue Wiedergabeliste erstellen" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/32_evermusic_create_playlist.webp" >}}
{{< /cards >}}

Gib einen Namen für deine Wiedergabeliste ein und tippe auf **Speichern**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Wiedergabelistennamen eingeben" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/33_evermusic_enter_playlist_name.webp" >}}
{{< /cards >}}

Wähle als Nächstes eine Quelle zum Hinzufügen von Songs — hier wählen wir die **Bibliothek**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Songs zur neuen Wiedergabeliste hinzufügen" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/34_evermusic_add_songs_to_playlist.webp" >}}
{{< /cards >}}

Wähle die gewünschten Songs und tippe auf **Fertig**, um sie hinzuzufügen.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Musik aus der Bibliothek zur Wiedergabeliste hinzufügen" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/35_evermusic_add_songs_from_library_to_playlist.webp" >}}
{{< /cards >}}

Deine ausgewählten Titel erscheinen nun in der erstellten Wiedergabeliste.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Erstellte Wiedergabeliste in der Liste angezeigt" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/36_evermusic_created_playlist.webp" >}}
{{< /cards >}}

Standardmäßig sind Songs zum Streaming verfügbar. Um offline zu hören, aktiviere den **Offline-Modus** — die App lädt alle Wiedergabelisten-Titel herunter.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Offline-Modus für Wiedergabeliste aktiviert" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/37_evermusic_offline_mode_enabled_playlist.webp" >}}
{{< /cards >}}

Tippe auf die Schaltfläche **Weitere Aktionen**, um zusätzliche Optionen zu erkunden. Du kannst:

- Die Wiedergabeliste archivieren  
- Das Albumcover ändern  
- Titel neu anordnen  
- Und weitere hilfreiche Funktionen

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Weitere Wiedergabelisten-Aktionen verfügbar" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/38_evermusic_more_actions_for_playlist.webp" >}}
{{< /cards >}}


## Fazit

Mit **Evermusic** und **Flacbox** ist es einfach, dein iPhone, iPad oder Mac in einen leistungsstarken DLNA-Musikplayer zu verwandeln. Ob du deine Musik in der Cloud, auf einem NAS oder auf einem Heimmedienserver wie **Kodi** speicherst, diese Apps ermöglichen es dir, deine Sammlung ohne Einschränkungen zu streamen, zu organisieren und zu genießen.

- Streame MP3 oder Hi-Res FLAC direkt von deinem **Kodi DLNA-Server**  
- Erstelle eine persönliche Musikbibliothek, gruppiert nach Metadaten (Alben, Genres, Komponisten)  
- Erstelle und verwalte **benutzerdefinierte Wiedergabelisten**  
- Aktiviere den **Offline-Modus** zum Hören unterwegs  
- Verbinde dich mit **mehreren Cloud-Diensten** und **lokalen Netzwerkgeräten**  
- Verfolge deine Hörgewohnheiten mit der **Last.fm-Integration**

Ob du Audiophiler oder Gelegenheitshörer bist, Evermusic und Flacbox bieten alles, was du für nahtloses Musikstreaming und Organisation brauchen.

{{< ls-app-details ids="885367198, 1097564256" notes="false" >}}

Beginne noch heute mit dem Aufbau deines persönlichen Musikerlebnisses.

## FAQ

{{% ls-details title="Ist Kodi als DLNA-Server kostenlos?" closed="true" %}}
Ja. Kodi ist vollständig kostenlos und quelloffen. Es läuft auf macOS, Windows, Linux und vielen NAS-Geräten.
{{% /ls-details %}}

{{% ls-details title="Unterstützen Evermusic und Flacbox FLAC-Streaming über DLNA?" closed="true" %}}
Ja. Flacbox ist für Hi-Res-Formate wie FLAC, ALAC und DSD optimiert. Evermusic unterstützt ebenfalls die FLAC-Wiedergabe neben MP3 und anderen Standardformaten.
{{% /ls-details %}}

{{% ls-details title="Kann ich nach dem Streaming von Kodi offline hören?" closed="true" %}}
Ja. Aktiviere den Offline-Modus bei jeder Wiedergabeliste, und die App lädt alle Titel auf dein Gerät zum Hören ohne Netzwerkverbindung herunter.
{{% /ls-details %}}

{{% ls-details title="Brauche ich ein Premium-Abonnement, um DLNA zu nutzen?" closed="true" %}}
Die kostenlose Version unterstützt bis zu 3 Cloud- oder Netzwerkverbindungen. Premium entfernt dieses Limit und ermöglicht unbegrenzte Dienste und DLNA-Server.
{{% /ls-details %}}

{{% ls-details title="Muss mein iPhone im selben Wi-Fi-Netzwerk wie Kodi sein?" closed="true" %}}
Ja. DLNA-Streaming funktioniert über dein lokales Netzwerk. Sowohl der Kodi-Server als auch dein iOS-Gerät müssen mit demselben Wi-Fi-Netzwerk verbunden sein.
{{% /ls-details %}}

{{% ls-details title="Kann ich diese Einrichtung mit einem NAS statt einem Mac oder PC verwenden?" closed="true" %}}
Ja. Viele NAS-Geräte (Synology, QNAP usw.) unterstützen Kodi oder verfügen über einen eigenen integrierten DLNA-Server. Evermusic und Flacbox können sich mit jedem Standard-DLNA/UPnP-Server verbinden.
{{% /ls-details %}}
