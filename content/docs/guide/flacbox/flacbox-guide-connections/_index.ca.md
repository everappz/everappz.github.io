---
title: "Connexions"
date: 2020-02-01
description: "Apreneu a connectar serveis al núvol i dispositius NAS a Flacbox. Reproduïu música d'alta resolució des de iCloud Drive, Dropbox, Google Drive, OneDrive, MEGA, Box, pCloud, Synology Drive, Yandex Disk i més. Useu SMB, WebDAV, DLNA, FTP / SFTP, Wi-Fi Drive, compartició de fitxers iTunes / Finder i unitats de memòria USB."
keywords: [
  "configuració del núvol Flacbox", "connectar Google Drive a Flacbox", "streaming de música SMB",
  "reproductor WebDAV iOS", "app de música DLNA", "streaming d'àudio NAS", "Wi-Fi Drive iPhone",
  "transferir fitxers a iPhone", "Flacbox iTunes File Sharing", "connectar NAS a iPhone",
  "app de música Synology Drive", "app de música QNAP", "app de música Bluesound",
  "Flacbox pCloud", "Flacbox MEGA", "Flacbox OneDrive", "Flacbox Yandex Disk",
  "Flacbox HiDrive", "Flacbox MediaFire", "app de música amb scrobbling Last.fm",
  "música iXpand Flash Drive", "USB DAC iPhone"
]
tags: ["guia", "flacbox", "connexions", "núvol", "NAS"]
readingTime: 12
---


En aquesta pantalla, podeu connectar totes les fonts que contenen la vostra música. Podeu integrar serveis al núvol populars com Dropbox, Google Drive, iCloud Drive, OneDrive, MEGA, Box, pCloud, Yandex Disk, Synology Drive i molts més, així com el vostre Mac, PC o NAS a través de protocols estàndard. Tant si la vostra col·lecció viu en un servei compatible amb streaming com Dropbox o en un NAS personal com un Synology, QNAP, Buffalo, Apple Time Capsule o WD My Cloud Home, Flacbox es connecta a tots ells des d'una sola pantalla.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Pantalla de Connexions de Flacbox" image="/docs/guide/flacbox/img/connections-main.webp" >}}
{{< /cards >}}

## Connectar a l'Emmagatzematge al Núvol

- Obriu la pestanya **Connexions**.
- Seleccioneu **Connectar un emmagatzematge al núvol** del menú.
- Trieu un servei d'emmagatzematge al núvol de la llista.
- Introduïu les vostres credencials a la pàgina d'autorització oficial proporcionada pel proveïdor del núvol i toqueu **Fet**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Afegir un servei d'emmagatzematge al núvol a Flacbox" image="/docs/guide/flacbox/img/add-cloud-storage.webp" >}}
{{< /cards >}}

Si trobeu algun problema, comproveu la vostra connexió a Internet i el vostre usuari / contrasenya. En la versió Premium de l'app, podeu afegir un nombre il·limitat de serveis; la versió gratuïta admet fins a tres.

## Serveis d'Emmagatzematge al Núvol, Servidors Multimèdia i Protocols Compatibles

Flacbox admet una gamma excepcionalment àmplia de fonts per a la vostra música. Tot el que hi ha a continuació funciona des d'una sola pantalla **Connectar un emmagatzematge al núvol**.

**Emmagatzematge al núvol personal:** iCloud Drive · Dropbox · OneDrive · Google Drive · MEGA · Box · pCloud · Yandex Disk · WD My Cloud Home · MediaFire · TeraCLOUD (InfiniCLOUD) · HiDrive · IceDrive · Koofr · OpenDrive · MyDrive · Put.io · Cloud Mail.ru · Internxt · Proton Drive · AliDrive (阿里云盘) · Baidu Pan (百度网盘).

**Servidors autoallotjats:** Plex · Jellyfin · Emby · Subsonic (i tots els servidors compatibles amb Subsonic — Airsonic, Funkwhale, Gonic, Logitech Media Server, Ampache) · Navidrome · Nextcloud (i ownCloud via l'API compartida) · Synology Drive · QNAP.

**Protocols NAS i de compartició de fitxers:** SMB (SMB1, SMB2, Auto) · WebDAV (HTTP / HTTPS) · FTP · FTPS · SFTP (SSH File Transfer Protocol, contrasenya o autenticació per clau pública) · NFS · DLNA / UPnP (reproducció i descàrrega).

**Emmagatzematge d'objectes compatible amb S3:** AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces i qualsevol altre servei que exposi un endpoint S3-API.

**Descoberta a la xarxa local:** La secció Dispositius disponibles llista automàticament tots els serveis Bonjour / mDNS de la vostra xarxa Wi-Fi perquè us pugueu connectar amb un toc sense escriure una adreça IP.

Cada connexió utilitza el **SDK oficial o el protocol obert** del servei, amb autorització OAuth on sigui compatible. Podeu connectar múltiples comptes del mateix servei (per exemple, dos comptes de Google Drive, un Dropbox personal juntament amb un de feina, o un servidor Plex i un Jellyfin) i navegar-los junts a la pantalla Connexions.

## Seguretat i Privadesa

Usem només SDK oficials i connexions segures per interactuar amb els serveis al núvol connectats. El vostre usuari i contrasenya no són accessibles per a l'aplicació — totes les transferències estan xifrades amb TLS.

Quan introduïu el vostre usuari i contrasenya, l'aplicació us mostra la pàgina d'autorització oficial proporcionada pel proveïdor del servei al núvol, i tot el procés d'autorització té lloc fora de l'aplicació. El proveïdor del servei al núvol envia aleshores un token d'autenticació a l'aplicació després d'una autorització correcta, i aquest token s'utilitza per fer crides a l'API.

Un token d'autenticació és una clau digital que permet a aplicacions de tercers interactuar amb l'emmagatzematge al núvol en el vostre nom. El token es guarda al vostre dispositiu en l'emmagatzematge segur del sistema d'Apple (Keychain), que està xifrat en repòs i protegit pel codi del vostre dispositiu o bloqueig biomètric. Podeu descarregar fitxers dels serveis al núvol connectats al vostre dispositiu; aquests fitxers es col·loquen al directori Documents de l'app i es poden eliminar en qualsevol moment amb el gestor de fitxers integrat.

L'aplicació no comparteix cap informació dels vostres comptes al núvol connectats amb Everappz, anunciants o cap tercer. Podeu revocar l'accés al vostre compte al núvol en qualsevol moment obrint la pàgina de configuració del compte al vostre navegador web.

## Rebutjar el Token d'Autenticació

Per revocar un token d'autenticació, inicieu sessió al vostre compte al núvol en un navegador web i navegueu a la pàgina de seguretat o d'aplicacions connectades. Allà podeu trobar totes les aplicacions de tercers connectades al vostre compte al núvol i eliminar qualsevol d'elles si ja no voleu usar-les. Les instruccions detallades per a comptes de Google estan disponibles [aquí](/docs/howto/how-to-disconnect-third-party-app-from-your-google-account).

També podeu desconnectar el compte al núvol des de l'aplicació mateixa — quan ho feu, el token d'autenticació s'elimina immediatament del vostre dispositiu. Si desinstal·leu l'aplicació del vostre dispositiu, totes les dades descarregades i els tokens d'accés s'eliminen automàticament amb ella.

## Desconnectar un Emmagatzematge al Núvol o Canviar la Configuració

- **Accediu a les opcions d'emmagatzematge al núvol** — localitzeu el servei connectat a la pantalla **Connexions**.
- **Toqueu el botó "..."** al costat del títol del servei per obrir opcions addicionals:
  - **Canviar el nom** — canvia el nom del servei al núvol tal com apareix a la vostra llista.
  - **Configuració** — modifica la configuració o les dades d'autenticació. De vegades pot ser necessari reautoritzar el servei al núvol connectat si el token d'autorització ha caducat.
  - **Desconnectar** — talla completament la connexió entre l'app i el servei al núvol. Això elimina totes les cançons associades a aquest servei de la vostra biblioteca musical de l'app, però les deixa intactes al servidor.

## Connectar a un Ordinador o NAS

També podeu connectar el vostre ordinador, NAS personal o altres dispositius de xarxa usant els protocols SMB, DLNA o WebDAV. Aquesta és la manera més fàcil de portar una biblioteca de música domèstica existent — tant si viu en un Mac, un Windows PC, una caixa Synology o un NAS — a Flacbox sense copiar res.

## Connectar a un Ordinador Usant SMB

- Toqueu **Connectar un emmagatzematge al núvol → SMB**.
- Introduïu l'adreça IP de l'ordinador i el nom de la carpeta compartida al camp URL amb el format `smb://computer-ip-address/shared-folder-name`.
- Trieu la versió del protocol: **Auto**, **SMB1** o **SMB2**.
- Introduïu el vostre usuari i contrasenya (si és necessari).
- Toqueu **Fet**.

Si la connexió és correcta, veureu l'emmagatzematge connectat a la secció **Emmagatzematge al núvol**. Hi ha un tutorial complet sobre com connectar el vostre Mac o PC usant SMB disponible [aquí](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/).

## Connectar a un NAS Usant WebDAV

Tots els passos són els mateixos que per a SMB, excepte el camp URL. L'URL ha d'estar en el format `http://server-name` o `https://server-name` si el servidor admet SSL. WebDAV funciona amb **Synology, QNAP, Nextcloud, ownCloud** i molts altres servidors — a qualsevol lloc on hi hagi un endpoint WebDAV disponible.

Hi ha un tutorial complet sobre com connectar un NAS usant WebDAV disponible [aquí](/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac).

## Connectar a un Ordinador o NAS Usant DLNA

També podeu compartir una biblioteca de música ubicada al vostre Windows PC o NAS personal usant el protocol DLNA / UPnP i accedir-hi a l'app com es descriu [aquí](/docs/howto/how-to-enable-dlna-media-server-on-windows-10-and-play-your-music-on-iphone). DLNA és un protocol popular i àmpliament compatible, però només permet reproduir o descarregar música — no podeu pujar fitxers ni crear noves carpetes en un servidor DLNA.

## Connectar a un NAS o Servidor Usant FTP, FTPS o SFTP

Flacbox també admet els protocols clàssics de transferència de fitxers. Per connectar un servidor via FTP o FTPS, toqueu **Connectar un emmagatzematge al núvol → FTP**, introduïu l'URL del host amb el format `ftp://server-name` (o `ftps://server-name` per a una connexió xifrada), proporcioneu el vostre usuari i contrasenya i toqueu **Fet**. Per a **SFTP** (SSH File Transfer Protocol), trieu **SFTP** i proporcioneu una contrasenya o un parell de claus SSH. Ambdós funcionen amb dispositius NAS, hosts Linux i qualsevol servidor que tingui un daemon FTP / FTPS / SSH.

## Connectar a un Recurs Compartit NFS

Flacbox inclou compatibilitat amb **NFS** (Network File System) — pràctic per a hosts Linux, servidors BSD i dispositius NAS que prefereixen exposar biblioteques de música via NFS en lloc de SMB. Seleccioneu **NFS** al menú **Connectar un emmagatzematge al núvol**, introduïu l'adreça del servidor i la ruta exportada i toqueu **Fet**.

## Connectar un Plex Media Server

Flacbox es pot connectar directament a un Plex Media Server i navegar per la vostra biblioteca de música per Artistes, Àlbums, Gèneres i Llistes de reproducció. Toqueu **Connectar un emmagatzematge al núvol → Plex**, inicieu sessió amb el vostre compte de Plex, trieu un servidor i la biblioteca apareix al costat dels vostres serveis al núvol. Els servidors Plex a la mateixa xarxa local també es descobreixen automàticament a la secció **Dispositius disponibles**.

## Connectar un Servidor Jellyfin o Emby

Tant **Jellyfin** (codi obert) com **Emby** (comercial) funcionen de manera nativa a Flacbox. Toqueu **Connectar un emmagatzematge al núvol → Jellyfin** o **Emby**, introduïu l'URL del vostre servidor (alguna cosa com `http://server-ip:8096`) i les credencials, i la vostra biblioteca de música està llesta per reproduir. Com amb Plex, les biblioteques a la xarxa local es llisten automàticament a **Dispositius disponibles**.

## Connectar un Servidor Subsonic o Navidrome

Flacbox parla l'API de Subsonic, cosa que significa que funciona amb **Subsonic** mateix, **Navidrome** i tots els altres servidors compatibles amb Subsonic — incloent Airsonic, Funkwhale, Gonic, Logitech Media Server (LMS), Ampache. Toqueu **Connectar un emmagatzematge al núvol → Subsonic**, introduïu l'URL del servidor i les credencials, i la biblioteca apareix a la pantalla de Connexions. Aquesta és la manera més fàcil de donar a Flacbox accés a una col·lecció de música autoallotjada sense exposar el recurs compartit de fitxers subjacent.

## Connectar a Emmagatzematge d'Objectes Compatible amb S3

Per als autoallotjadors i audiòfils que usen emmagatzematge d'objectes al núvol, Flacbox inclou un connector compatible amb S3. Toqueu **Connectar un emmagatzematge al núvol → Emmagatzematge S3**, i introduïu l'URL del endpoint, la regió, la clau d'accés, la clau secreta i el nom del bucket. Funciona amb AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces i qualsevol altre servei que exposi un endpoint S3-API.

## Dispositius Disponibles

Aquesta secció mostra tots els dispositius a la vostra xarxa local als quals us podeu connectar des de Flacbox via descoberta Bonjour. Per establir una connexió, seguiu aquests passos:

- Obriu l'app i aneu a la secció **Dispositius disponibles** sota Connexions.
- Toqueu el dispositiu al qual voleu connectar-vos.
- Si cal, introduïu les dades d'inici de sessió per completar la connexió.

Aquesta és la manera més ràpida de descobrir una compartició SMB, WebDAV o DLNA a la vostra xarxa domèstica sense escriure adreces IP manualment.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Dispositius disponibles a la xarxa local a Flacbox" image="/docs/guide/flacbox/img/available-devies.webp" >}}
{{< /cards >}}

## Wi-Fi Drive

Wi-Fi Drive és una tecnologia convenient que permet transferències de fitxers sense fils des del vostre ordinador al vostre dispositiu iOS via qualsevol navegador d'escriptori. Per usar aquesta funció de manera efectiva, assegureu-vos que el vostre dispositiu i ordinador estiguin connectats a la mateixa xarxa Wi-Fi. Aquí hi ha una guia pas a pas sobre com usar Wi-Fi Drive.

### Activar Wi-Fi Drive

- Obriu l'aplicació i aneu a la pestanya **Connexions**.
- Seleccioneu **Connectar mitjançant Wi-Fi** per accedir a la pantalla principal de Wi-Fi Drive.
- (Opcional) Establiu un nom d'usuari i contrasenya per al servidor web integrat per protegir l'accés.
- Toqueu **Iniciar Wi-Fi Drive** per activar Wi-Fi Drive.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Wi-Fi Drive de Flacbox" image="/docs/guide/flacbox/img/wifi-drive.webp" >}}
{{< /cards >}}

### Accedir a Wi-Fi Drive al vostre Ordinador

- Al vostre ordinador (d'escriptori o portàtil), obriu un navegador web (com Chrome, Firefox o Safari).
- A la barra d'adreces del navegador, introduïu l'URL proporcionat per l'aplicació.

### Transferir Fitxers Sense Fils

Un cop la pàgina web corresponent al vostre dispositiu iOS s'obre al navegador, podeu fàcilment arrossegar i deixar anar fitxers des del vostre ordinador a la pàgina web. Els fitxers que deixeu anar començaran a transferir-se al vostre dispositiu iOS i seran accessibles dins Flacbox.

També podeu muntar Wi-Fi Drive directament a Finder al macOS (Anar → Connectar al servidor…) o a l'Explorador de fitxers al Windows (Mapejar unitat de xarxa…) i tractar el vostre iPhone o iPad com una unitat de xarxa regular.

Hi ha instruccions detallades sobre com transferir fitxers sense fils usant Wi-Fi Drive disponibles [aquí](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## Compartició de Fitxers iTunes / Finder

La compartició de fitxers iTunes (ara Compartició de fitxers Finder al macOS Catalina i posteriors) és una altra manera de transferir fitxers d'un ordinador a un dispositiu usant un cable Lightning o USB-C.

- Connecteu el dispositiu a l'ordinador amb un cable i executeu **Finder** al Mac (o **iTunes** al Windows).
- Obriu **Ubicacions → El vostre dispositiu connectat → Fitxers** i busqueu l'app Flacbox.
- Toqueu la icona de l'app per veure totes les carpetes compartides.
- Copieu fitxers de l'ordinador a la carpeta compartida del dispositiu usant arrossegar i deixar anar.

Hi ha instruccions detallades sobre com usar la Compartició de fitxers Finder disponibles [aquí](/docs/howto/how-to-play-local-itunes-files-on-my-iphone/).

## Connectar una Unitat de Memòria USB

Si teniu una targeta SD o una unitat USB, podeu connectar-la usant un lector Lightning a USB / targeta SD o una unitat USB-C (a iPad i iPhone 15 / 16 / 17 / Pro). L'app admet lectors de targetes certificats per Apple i iXpand Flash Drives. Amb un iXpand Flash Drive, inseriu-lo al port Lightning i obriu l'aplicació — veureu un missatge de Dispositiu extern connectat i la informació del dispositiu. Toqueu la icona del llapis de memòria per accedir a la carpeta de música i toqueu qualsevol fitxer d'àudio per començar a reproduir.

Tenim instruccions detallades sobre com connectar una unitat de memòria USB al vostre iPhone i escoltar música o gestionar fitxers ubicats en ella [aquí](/docs/howto/how-to-connect-a-usb-flashcard-to-the-iphone-and-listen-to-music-or-manage-files-located-on-it).

## Gestor de Fitxers

Un cop heu connectat un servei d'emmagatzematge al núvol, toqueu la seva icona per veure tots els fitxers i carpetes disponibles. Podeu usar el gestor de fitxers integrat per treballar amb aquests fitxers — descarregar, canviar nom, moure, pujar, eliminar i més. Quan inicieu una descàrrega, el fitxer apareix a la cua de transferència. Per obrir la cua de transferència, aneu a la pestanya Fitxers locals i toqueu la icona de fletxes rotatives a la cantonada superior esquerra. Tots els fitxers i carpetes descarregats estan disponibles a la secció Fitxers locals.

## Barra d'Eines Superior

La barra d'eines superior, convenientment situada sota la barra de navegació, ofereix diverses accions útils per a un accés fàcil. Podeu mostrar-la o ocultar-la amb un simple gest de lliscar cap avall.

- **Cercar** — realitza una cerca ràpida dins del directori actual, facilitant la localització de fitxers o carpetes específics.
- **Continuar reproducció** — si està activat als ajustos de l'aplicació, restaura la cua del reproductor d'àudio i l'última posició multimèdia de la carpeta actual. Una manera pràctica de continuar des d'on ho vau deixar.
- **Reproduir tot** — escaneja la carpeta actual i les seves subcarpetes, i afegeix tots els fitxers d'àudio trobats a una nova cua del reproductor. Útil quan voleu reproduir tots els temes d'un directori.
- **Barrejar-ho tot** — com Reproduir tot, però barreja els fitxers abans d'afegir-los a la cua del reproductor d'àudio. Ideal per redescobrir una carpeta de música antiga.

## Opcions de Carpeta

Quan obriu una carpeta, trobareu un conjunt útil d'accions disponibles tocant el botó **"..."** a la cantonada superior dreta.

- **Seleccionar** — activa el mode de selecció de fitxers. Permet triar un o més fitxers dins la carpeta i realitzar accions en tota la selecció.
- **Nova carpeta** — crea una nova carpeta a la carpeta actual. Ideal per mantenir la vostra biblioteca ben estructurada.
- **Activar el mode sense connexió** — activa el mode offline per a la carpeta actual. El mode offline va més enllà de la descàrrega simple: monitora activament la carpeta per detectar canvis. Si afegiu nous fitxers en línia, apareixeran automàticament al vostre dispositiu.
- **Pujar fitxers** — puja fitxers des del vostre dispositiu a la carpeta en línia. Això els fa accessibles des de qualsevol lloc via el mateix servei al núvol.
- **Cercar** — cerca fitxers específics dins de la carpeta actual.
- **Ordenar** — ordena els fitxers per nom, mida, data de modificació o per metadades. El mode d'ordenació per defecte reflecteix l'ordre d'ordenació del servidor, però podeu canviar-lo per adaptar-lo a les vostres preferències.
- **Vista de quadrícula / llista** — commuta entre la vista de taula i la vista de miniatures. La vista de taula mostra una llista compacta; la vista de miniatures mostra grans previsualitzacions de portades per a una identificació visual ràpida.

## Editar Fitxers en Línia

Quan necessiteu gestionar múltiples fitxers al vostre emmagatzematge al núvol, useu el **Mode de selecció** per simplificar les vostres accions:

- **Activar el mode de selecció** — toqueu el botó **"..."** a la cantonada superior dreta i trieu **Seleccionar**.
- **Triar fitxers** — apareixen caselles de selecció al costat de cada fitxer i carpeta. Toqueu per seleccionar un o diversos elements.
- **Realitzar accions** — un cop heu seleccionat els fitxers o carpetes, tindreu accés a Reproduir a continuació, Reproduir més tard, Afegir a la biblioteca, Afegir a la llista de reproducció, Copiar, Pujar, Moure, Canviar nom i Eliminar.

Si preferiu tractar l'emmagatzematge al núvol connectat com a només lectura (per evitar eliminacions accidentals), activeu Configuració → Gestor de fitxers → Editar fitxers en línia → Desactivat per ocultar totes les operacions destructives de la interfície d'usuari.

## Accions sobre Fitxers

Toqueu la icona **"..."** prop del títol d'un fitxer per revelar el seu menú d'accions:

- **Reproduir a continuació** — insereix el fitxer a la part superior de la cua del reproductor, de manera que es reprodueix just després de la pista actual.
- **Reproduir més tard** — afegeix el fitxer a la part inferior de la cua del reproductor.
- **Afegir a la biblioteca** — incorpora el fitxer a la vostra biblioteca musical, organitzada per artista, àlbum, gènere o compositor.
- **Afegir a la llista de reproducció** — afegeix el fitxer a una llista de reproducció existent o crea'n una de nova.
- **Editar etiquetes d'àudio** — obriu l'editor d'etiquetes integrat per modificar metadades. Per als fitxers en línia, la pista es descarrega temporalment, s'edita i es torna a pujar després de confirmar.
- **Afegir a favorits** — afegeix el fitxer a la vostra llista de favorits per a un accés ràpid.
- **Descarregar** — descarrega el fitxer o carpeta al vostre dispositiu per a ús offline.
- **Canviar el nom** — canvia el nom del fitxer directament a l'emmagatzematge remot.
- **Moure** — trasllada el fitxer a una carpeta diferent dins del vostre emmagatzematge al núvol.
- **Obrir amb** — exporta el fitxer a una altra app compatible. El fitxer es descarrega al vostre dispositiu i apareix el full de compartició del sistema.
- **Eliminar** — elimina permanentment el fitxer del vostre emmagatzematge al núvol. **Aquesta acció no es pot desfer.**

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Més accions per a un fitxer a l'emmagatzematge al núvol connectat a Flacbox" image="/docs/guide/flacbox/img/more-actions-for-file-in-connected-cloud-storage.webp" >}}
{{< /cards >}}

Si la llista d'accions supera l'espai de pantalla disponible, simplement desplaceu-vos cap avall dins del menú d'accions per accedir a les opcions addicionals.

## Accions sobre Carpetes

Per a cada carpeta del vostre emmagatzematge al núvol, teniu una gran varietat d'accions disponibles tocant la icona **"..."** al costat del títol de la carpeta. Si no veieu totes les accions, desplaceu-vos cap avall per revelar-ne més.

- **Reproduir tot** — substitueix la cua del reproductor actual per tots els elements de la carpeta seleccionada.
- **Reproduir a continuació** — afegeix tota la carpeta a la part superior de la cua del reproductor.
- **Reproduir més tard** — afegeix el contingut de la carpeta a la part inferior de la cua del reproductor.
- **Afegir a la biblioteca** — incorpora el contingut de la carpeta a la vostra biblioteca musical.
- **Afegir a la llista de reproducció** — afegeix tota la carpeta a una llista de reproducció. També teniu l'opció de crear una nova llista de reproducció; el seu nom s'omple automàticament amb el nom de la carpeta.
- **Afegir a favorits** — afegeix la carpeta als vostres favorits per a un accés ràpid.
- **Activar el mode sense connexió** — més que una descàrrega simple, monitorea contínuament la carpeta per detectar nous fitxers i els descarrega automàticament en el moment en què apareixen en línia.
- **Descarregar** — descarrega tots els continguts de la carpeta al vostre dispositiu per a accés offline.
- **Canviar el nom** — canvia el nom de la carpeta directament a l'emmagatzematge remot.
- **Moure** — trasllada la carpeta a una ubicació diferent dins del vostre emmagatzematge al núvol.
- **Afegir a l'arxiu** — agrupa el contingut de la carpeta en un sol fitxer ZIP (funció Premium).
- **Eliminar** — elimina permanentment la carpeta i el seu contingut del vostre emmagatzematge al núvol. **Aquesta acció no es pot desfer.**

## Accés Ràpid

La secció Accés ràpid es troba a la part superior de la pantalla. Us dona accés ràpid als vostres fitxers favorits i oberts recentment dels serveis al núvol connectats. Sempre que obriu un fitxer o carpeta del núvol, s'afegeix a la llista d'Oberts recentment. Per netejar aquesta llista, obriu Recents, toqueu el botó Més accions i trieu Eliminar llista. També podeu marcar carpetes profundament niades com a Favorits per accedir-hi ràpidament sense navegar per l'estructura de directoris.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Enllaços en línia i accés ràpid a Flacbox" image="/docs/guide/flacbox/img/online-links.webp" >}}
{{< /cards >}}

## Altres Serveis

Aquesta secció mostra funcions extra que milloren la vostra experiència. Actualment, l'app admet el scrobbling de **Last.fm** — quan está connectat, les vostres estadístiques de reproducció s'envien automàticament al vostre compte de Last.fm. Després podeu visitar el vostre perfil de Last.fm per veure anàlisi d'escolta i obtenir recomanacions de música personalitzades. Hi ha instruccions de configuració detallades disponibles [aquí](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Connexió a Last.fm a Flacbox" image="/docs/guide/flacbox/img/last-fm-connect.webp" >}}
{{< /cards >}}
