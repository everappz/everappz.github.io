---
title: "Cum să redați muzica de pe Mac / PC / Linux / NAS pe iPhone folosind serverul Kodi DLNA"
date: 2025-07-25
description: "Transmiteți muzică de pe computer sau NAS pe iPhone prin Wi-Fi folosind Kodi DLNA și aplicația Evermusic."
keywords: ["server kodi dlna", "streaming muzică pe iphone", "redare muzică de pe nas", "evermusic dlna", "muzică de pe mac pe iphone", "muzică de pe windows pe iphone", "kodi dlna iphone", "streaming audio dlna"]
tags: ["dlna", "kodi", "evermusic", "iphone", "streaming muzică", "mac", "nas", "linux", "rețea locală"]
readingTime: 5
---

{{< ls-author-byline >}}

**TL;DR:** Instalați Kodi pe Mac, PC, Linux sau NAS, activați serverul DLNA/UPnP și transmiteți întreaga bibliotecă muzicală pe iPhone sau iPad folosind aplicația gratuită Evermusic sau Flacbox prin Wi-Fi. Fără abonamente.

## Introducere

Dacă aveți un **Mac, PC cu Windows, mașină Linux sau dispozitiv NAS**, îl puteți transforma ușor într-un **server de muzică personal** acasă folosind [Kodi](https://kodi.tv/), o platformă media gratuită și open-source. Cu serverul **DLNA/UPnP** integrat al Kodi, puteți transmite întreaga bibliotecă muzicală către orice client compatibil DLNA — inclusiv iPhone-ul sau iPad-ul dumneavoastră.

În acest ghid, vă vom arăta pas cu pas cum să:

- Instalați Kodi pe Mac sau PC
- Configurați folderele de muzică pentru partajare
- Activați serverul de muzică DLNA
- Accesați muzica folosind aplicația **Evermusic** sau **Flacbox** pentru iOS

Această configurare este 100% gratuită — fără abonamente, doar muzica dumneavoastră transmisă prin rețeaua Wi-Fi. Fie că încercați să organizați o colecție mare de MP3, să ascultați FLAC prin Wi-Fi sau pur și simplu să vă bucurați de muzica locală fără sincronizare prin iTunes, această configurare este perfectă pentru dumneavoastră.

## Descărcați și instalați Kodi pe Mac / PC / Linux / NAS

Mai întâi, vizitați site-ul oficial Kodi:

🔗 https://kodi.tv/

{{< cards cols="1">}}
{{< ls-card subtitle="Pagina principală Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/1_kodi_main_page.webp" >}}
{{< /cards >}}

Apăsați pe **Descărcări** și derulați pentru a găsi versiunea pentru computerul dumneavoastră.
Alegeți sistemul de operare. În acest exemplu, vom folosi **macOS**.

{{< cards cols="1">}}
{{< ls-card subtitle="Pagina de descărcări Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/2_kodi_downloads_page.webp" >}}
{{< /cards >}}

Apăsați **Intel (x86/64)** dacă aveți un Mac Intel sau **Apple Silicon** pentru M1, M2, M3 Mac pentru a începe descărcarea.

{{< cards cols="1">}}
{{< ls-card subtitle="Alegeți instalatorul macOS" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/3_kodi_macos_downloads.webp" >}}
{{< /cards >}}

Vă rugăm să așteptați un moment cât se descarcă instalatorul.

{{< cards cols="1">}}
{{< ls-card subtitle="Kodi descărcat" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/4_kodi_downloaded.webp" >}}
{{< /cards >}}

După descărcare, localizați fișierul `.dmg` în folderul **Descărcări**.

{{< cards cols="1">}}
{{< ls-card subtitle="Instalați Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/5_kodi_installer_in_downloads_folder.webp" >}}
{{< /cards >}}

Faceți dublu-clic pe fișierul descărcat pentru a lansa instalatorul.
Trageți Kodi în folderul **Aplicații** pentru a instala.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Instalați Kodi trăgându-l în Aplicații" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/6_install_kodi_mac.webp" >}}
{{< /cards >}}

Lansați Kodi. S-ar putea să fie nevoie să-l permiteți în **Preferințe Sistem → Securitate și Confidențialitate → Deschide oricum**.

{{< cards cols="1">}}
{{< ls-card subtitle="Ecranul principal Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/7_kodi_main_screen.webp" >}}
{{< /cards >}}

## Adăugați muzică în biblioteca Kodi

Apăsați pe **pictograma roată dințată** (Setări) din ecranul principal.

{{< cards cols="1">}}
{{< ls-card subtitle="Setări Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/8_kodi_settings.webp" >}}
{{< /cards >}}

Navigați la **Setări Media → Bibliotecă**. Activați **Actualizează biblioteca la pornire** pentru biblioteca video și muzicală pentru indexare automată.

{{< cards cols="1">}}
{{< ls-card subtitle="Setări bibliotecă" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/9_kodi_library_settings.webp" >}}
{{< /cards >}}

Apoi mergeți la secțiunea **Muzică** și apăsați **Adaugă muzică**.

{{< cards cols="1">}}
{{< ls-card subtitle="Adăugați un folder de muzică" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/12_kodi_add_music_folder.webp" >}}
{{< /cards >}}

Navigați și selectați folderul unde este stocată muzica dumneavoastră.

{{< cards cols="1">}}
{{< ls-card subtitle="Alegeți sursa de muzică" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/13_kodi_add_music_source.webp" >}}
{{< /cards >}}

Adăugați sursa de muzică în Kodi.

{{< cards cols="1">}}
{{< ls-card subtitle="Adăugați sursa de muzică" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/14_kodi_music_source_added.webp" >}}
{{< /cards >}}

Confirmați și lăsați Kodi să scaneze biblioteca muzicală.

{{< cards cols="1">}}
{{< ls-card subtitle="Confirmați sursele de muzică" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/15_kodi_add_media_to_library_confirmation.webp" >}}
{{< /cards >}}

Așteptați un moment cât biblioteca este scanată și complet construită.

{{< cards cols="1">}}
{{< ls-card subtitle="Scanarea bibliotecii muzicale" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/16_kodi_scanning_library.webp" >}}
{{< /cards >}}

## Activați serverul DLNA al Kodi

Mergeți la **Setări → Servicii → UPnP/DLNA**.

Activați opțiunea: **Partajează bibliotecile mele**.

Kodi funcționează acum ca server DLNA în rețeaua dumneavoastră Wi-Fi locală.

{{< cards cols="1">}}
{{< ls-card subtitle="Activați DLNA în Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/21_kodi_enable_dlna_server.webp" >}}
{{< /cards >}}

## Deschideți biblioteca Kodi

Faceți clic dreapta pentru a închide fereastra de setări și a deschide biblioteca principală Kodi.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Faceți clic dreapta pentru a accesa biblioteca Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/17_right_mouse_click_move_to_settings_and_main_library_showing_music.webp" >}}
{{< /cards >}}

## Descărcați aplicația de streaming muzical pentru iOS

Obțineți o aplicație client DLNA gratuită pentru iOS care vă permite să transmiteți muzică din diverse servicii de stocare cloud și servere DLNA.

- Folosiți **Evermusic** dacă colecția dumneavoastră este în principal MP3 și alte formate audio standard.
- Alegeți **Flacbox** dacă aveți o bibliotecă muzicală hi-res în formate precum FLAC, ALAC sau DSD.

Ambele aplicații sunt disponibile pentru **iOS** și **macOS**, și sunt gratuite.

{{< ls-app-details ids="885367198, 1097564256" notes="false" >}}

## Adăugați sursa DLNA

După ce ați descărcat aplicația iOS, deschideți secțiunea **Toate Conexiunile**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Bara laterală principală a aplicației Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/18_evermusic_app_main_sidebar.webp" >}}
{{< /cards >}}

Derulați în jos și apăsați **Rețea locală - Dispozitive disponibile** pentru a descoperi serverele DLNA.
În această secțiune, veți vedea toate dispozitivele disponibile din rețeaua dumneavoastră locală. **Serverul Kodi DLNA** ar trebui să apară aici. Apăsați pe serverul Kodi pentru a vă conecta.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Dispozitive DLNA disponibile în Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/19_evermusic_app_available_devices.webp" >}}
{{< /cards >}}

Evermusic va afișa folderele bibliotecii partajate prin Kodi.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Biblioteca muzicală Kodi în Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/22_evermusic_app_kodi_dlna_music_library.webp" >}}
{{< /cards >}}

Navigați la folderul **Melodii** pentru a vedea toate fișierele audio disponibile pe serverul DLNA.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Melodii listate din folderul la distanță" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/23_evermusic_app_songs_on_remote_folder.webp" >}}
{{< /cards >}}

Apăsați pe orice fișier audio pentru a începe streaming-ul instantaneu.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Fișier MP3 redând în Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/24_evermusic_app_playing_mp3.webp" >}}
{{< /cards >}}

Reveniți la secțiunea **Conexiuni**. Serverul DLNA adăugat va apărea acum aici. Apăsați pe pictograma sa pentru a vă reconecta oricând. Puteți conecta și alte servicii cloud din acest ecran folosind aceiași pași.

Puteți activa și **scrobbling-ul Last.fm** aici. Statisticile de redare vor fi salvate în contul dumneavoastră Last.fm, oferind recomandări muzicale personalizate ulterior.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Conexiuni în Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/25_evermusic_app_connections_with_dlna.webp" >}}
{{< /cards >}}

## Construiți biblioteca muzicală

Atât **Evermusic** cât și **Flacbox** vă permit să adăugați muzică în bibliotecă și să o organizați după **etichete de metadate** precum artiști, albume, genuri și compozitori.

Pentru a începe, deschideți secțiunea **Bibliotecă**. Apăsați butonul **Mai multe acțiuni** din colțul din dreapta sus și alegeți **Adăugați fișiere**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Biblioteca muzicală Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/26_evermusic_library_music.webp" >}}
{{< /cards >}}

Selectați sursa de muzică — în acest caz, alegeți **Conexiuni**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Adăugați muzică nouă în Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/27_evermusic_add_music.webp" >}}
{{< /cards >}}

Găsiți **serverul Kodi DLNA** în Conexiuni și apăsați pentru a vedea foldere și fișiere.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Alegeți serverul DLNA pentru import muzică" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/28_evermusic_select_dlna_server.webp" >}}
{{< /cards >}}

Alegeți folderele sau fișierele pe care doriți să le adăugați și apăsați **OK**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Selectați folderul de muzică de adăugat" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/29_evermusic_select_music_folder.webp" >}}
{{< /cards >}}

Aplicația va scana fișierele selectate și le va organiza folosind metadate în secțiuni precum Artiști, Albume, Genuri și Compozitori.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Bibliotecă muzicală cu categorii" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/30_evermusic_library_with_categories.webp" >}}
{{< /cards >}}

## Creați liste de redare

Puteți crea și propriile liste de redare.

Mai întâi, deschideți fila **Liste de redare**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Fila Liste de redare în Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/31_evermusic_playlists_tab.webp" >}}
{{< /cards >}}

Apăsați butonul **plus (+)** și alegeți **Listă de redare nouă**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Creați o nouă listă de redare" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/32_evermusic_create_playlist.webp" >}}
{{< /cards >}}

Introduceți un nume pentru lista de redare și apăsați **Salvați**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Introduceți numele listei de redare" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/33_evermusic_enter_playlist_name.webp" >}}
{{< /cards >}}

Apoi, alegeți o sursă pentru a adăuga melodii — aici, selectăm **Biblioteca**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Adăugați melodii la noua listă de redare" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/34_evermusic_add_songs_to_playlist.webp" >}}
{{< /cards >}}

Selectați melodiile dorite și apăsați **OK** pentru a le adăuga.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Adăugați muzică din bibliotecă în lista de redare" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/35_evermusic_add_songs_from_library_to_playlist.webp" >}}
{{< /cards >}}

Piesele selectate vor apărea acum în lista de redare creată.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Lista de redare creată afișată în listă" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/36_evermusic_created_playlist.webp" >}}
{{< /cards >}}

Implicit, melodiile sunt disponibile pentru streaming. Pentru a asculta offline, activați **Mod offline** — aplicația va descărca toate piesele listei.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Modul offline activat pentru lista de redare" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/37_evermusic_offline_mode_enabled_playlist.webp" >}}
{{< /cards >}}

Apăsați butonul **Mai multe acțiuni** pentru a explora opțiuni suplimentare. Puteți:

- Arhiva lista de redare
- Schimba coperta albumului
- Reordona piesele
- Și mai multe funcții utile

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Mai multe acțiuni pentru lista de redare disponibile" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/38_evermusic_more_actions_for_playlist.webp" >}}
{{< /cards >}}


## Concluzie

Cu **Evermusic** și **Flacbox**, transformarea iPhone-ului, iPad-ului sau Mac-ului într-un player de muzică DLNA puternic este ușoară. Fie că stocați muzica în cloud, pe un NAS sau pe un server media de acasă precum **Kodi**, aceste aplicații vă permit să transmiteți, să organizați și să vă bucurați de colecția dumneavoastră fără limite.

- Transmiteți MP3 sau FLAC hi-res direct de pe **serverul Kodi DLNA**
- Construiți o bibliotecă muzicală personală grupată după metadate (albume, genuri, compozitori)
- Creați și gestionați **liste de redare personalizate**
- Activați **modul offline** pentru a asculta în mișcare
- Conectați-vă la **mai multe servicii cloud** și **dispozitive de rețea locală**
- Urmăriți obiceiurile de ascultare cu **integrarea Last.fm**

Fie că sunteți un audiofil sau un ascultător ocazional, Evermusic și Flacbox oferă tot ce aveți nevoie pentru streaming și organizare muzicală fără întreruperi.

{{< ls-app-details ids="885367198, 1097564256" notes="false" >}}

Începeți să construiți experiența dumneavoastră muzicală personală astăzi.

## Întrebări frecvente

{{% ls-details title="Este Kodi gratuit ca server DLNA?" closed="true" %}}
Da. Kodi este complet gratuit și open-source. Rulează pe macOS, Windows, Linux și multe dispozitive NAS.
{{% /ls-details %}}

{{% ls-details title="Suportă Evermusic și Flacbox streaming-ul FLAC prin DLNA?" closed="true" %}}
Da. Flacbox este optimizat pentru formate hi-res precum FLAC, ALAC și DSD. Evermusic suportă și redarea FLAC alături de MP3 și alte formate standard.
{{% /ls-details %}}

{{% ls-details title="Pot asculta offline după streaming de pe Kodi?" closed="true" %}}
Da. Activați Modul offline pe orice listă de redare și aplicația va descărca toate piesele pe dispozitiv pentru ascultare fără conexiune de rețea.
{{% /ls-details %}}

{{% ls-details title="Am nevoie de un abonament premium pentru a folosi DLNA?" closed="true" %}}
Versiunea gratuită suportă până la 3 conexiuni cloud sau de rețea. Premium elimină această limită și permite conectarea la servicii și servere DLNA nelimitate.
{{% /ls-details %}}

{{% ls-details title="iPhone-ul meu trebuie să fie pe aceeași rețea Wi-Fi ca Kodi?" closed="true" %}}
Da. Streaming-ul DLNA funcționează prin rețeaua dumneavoastră locală. Atât serverul Kodi cât și dispozitivul iOS trebuie să fie conectate la aceeași rețea Wi-Fi.
{{% /ls-details %}}

{{% ls-details title="Pot folosi această configurare cu un NAS în loc de Mac sau PC?" closed="true" %}}
Da. Multe dispozitive NAS (Synology, QNAP etc.) suportă Kodi sau au propriul server DLNA integrat. Evermusic și Flacbox se pot conecta la orice server DLNA/UPnP standard.
{{% /ls-details %}}
