---
title: "Connexions"
date: 2020-02-01
description: "Apreneu a connectar emmagatzematge al núvol, NAS i el vostre ordinador a Evertag. Accediu i editeu fitxers d'àudio directament des de l'emmagatzematge al núvol, NAS personal o Mac/PC."
keywords: [
  "configuració al núvol Evertag", "connectar iCloud a Evertag", "accés a fitxers SMB iOS",
  "editor d'etiquetes d'àudio WebDAV", "edició de metadades NAS", "Wi-Fi Drive Evertag",
  "transferir fitxers d'àudio a iPhone", "iTunes File Sharing Evertag", "editar etiquetes FLAC des del núvol"
]
tags: ["guia", "evertag", "connexions"]
readingTime: 11
---


En aquesta pantalla, podeu connectar diverses fonts que contenen els vostres fitxers d'àudio. Podeu integrar serveis populars al núvol com Google Drive, Dropbox, OneDrive, iCloud i d'altres, així com connectar el vostre Mac o PC. A més, teniu l'opció d'editar fitxers d'àudio ubicats a Apple Time Capsule, WD Cloud Home o qualsevol NAS compatible amb SMB o WebDAV.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Pantalla de Connexions d'Evertag" image="/docs/guide/evertag/img/connections.webp" >}}
{{< /cards >}}

## Accés ràpid

A la part superior de la pestanya Fitxers trobareu una llista d'**Accés ràpid**. Qualsevol carpeta al núvol que afegiu als favorits — fins i tot una enterrada a diversos nivells de profunditat — apareix aquí perquè pugueu accedir-hi sense navegar per les carpetes principals cada vegada.

## Connectar a l'emmagatzematge al núvol

- Obriu la pestanya 'Fitxers' (a l'iPad i al Mac, utilitzeu la secció Connexions de la barra lateral)  
- Seleccioneu 'Connectar un emmagatzematge al núvol' del menú  
- Trieu un servei d'emmagatzematge al núvol de la llista  
- Introduïu les vostres credencials i toqueu 'Fet'.

Si trobeu algun problema, assegureu-vos de comprovar la connexió a Internet i el nom d'usuari/contrasenya.  
A la versió Premium de l'aplicació, podeu afegir un nombre il·limitat de serveis.

## Serveis d'emmagatzematge al núvol compatibles

Actualment, l'aplicació és compatible amb els serveis d'emmagatzematge al núvol més populars: iCloud Drive, Google Drive, Dropbox, OneDrive, Box, MEGA, Yandex.Disk, pCloud, Synology Drive, MediaFire, WD My Cloud Home, InfiniCLOUD (TeraCLOUD), HiDrive, OpenDrive, MyDrive, Put.io, Cloud Mail.ru, Baidu Pan (百度网盘), així com qualsevol servidor SMB o WebDAV.

## Seguretat i privadesa

Utilitzem només SDK oficials i connexions segures per interactuar amb els serveis al núvol connectats. El vostre nom d'usuari i contrasenya no són accessibles per a l'aplicació. Totes les sol·licituds de l'aplicació al servei al núvol estan xifrades.

Quan introduïu el vostre nom d'usuari i contrasenya, l'aplicació us mostra la pàgina d'autorització oficial proporcionada pel proveïdor del servei al núvol, i tot el procés d'autorització es produeix fora de l'aplicació. El proveïdor del servei al núvol envia un token d'autenticació a l'aplicació després d'una autorització correcta, i aquest token s'utilitza per fer crides a l'API.

Un token d'autenticació és una clau digital que permet a les aplicacions de tercers interactuar amb l'emmagatzematge al núvol. El token d'autenticació s'emmagatzema al vostre dispositiu en un emmagatzematge del sistema segur anomenat Keychain. Podeu descarregar els vostres fitxers del servei al núvol connectat al dispositiu, i aquests fitxers es col·locaran al directori "Documents" de l'aplicació. Podeu eliminar aquests fitxers en qualsevol moment utilitzant el gestor de fitxers integrat.

L'aplicació no comparteix cap informació del compte al núvol connectat. Podeu revocar l'accés al vostre compte al núvol en qualsevol moment obrint la pàgina de configuració del compte al vostre navegador web.

## Revocar el token d'autenticació

Inicieu sessió al vostre compte en un navegador web i navegueu fins a la pàgina de configuració. Allà, podeu trobar totes les aplicacions de tercers connectades al vostre compte al núvol i eliminar-ne qualsevol si ja no voleu utilitzar aquella aplicació. Les instruccions detallades estan disponibles [aquí](/docs/howto/how-to-disconnect-third-party-app-from-your-google-account).

També podeu desconnectar els comptes al núvol connectats a l'aplicació, i el token d'autenticació també s'eliminarà del vostre dispositiu. Si elimineu l'aplicació del vostre dispositiu, totes les dades descarregades i els tokens d'accés també s'eliminaran.

## Desconnectar un emmagatzematge al núvol o canviar la configuració

- Accediu a les opcions d'emmagatzematge al núvol: primer, localitzeu l'emmagatzematge al núvol que voleu gestionar a la interfície de l'aplicació.  
- Toqueu el botó '...': al costat del títol del servei, veureu un botó '...'. Toqueu-lo per accedir a opcions addicionals.  
  - **Reanomenar**: si voleu canviar el nom del servei al núvol tal com apareix a la vostra llista, seleccioneu 'Reanomenar'.  
  - **Configuració**: per modificar la configuració o les dades d'autenticació del servei al núvol, trieu 'Configuració'. De vegades, pot ser necessari reautoritzar el servei al núvol connectat si el token d'autorització ha caducat.  
  - **Desconnectar**: si voleu tallar completament la connexió entre l'aplicació i el servei al núvol, seleccioneu 'Desconnectar'. Tingueu en compte que triar aquesta opció eliminarà totes les cançons associades a aquest servei al núvol de la vostra biblioteca musical de l'aplicació, però romandran al servidor.

## Connectar a l'ordinador o NAS

També podeu connectar el vostre ordinador, NAS personal o altres dispositius de xarxa utilitzant el protocol SMB, DLNA o WebDAV.

## Connectar a l'ordinador mitjançant SMB

- Toqueu "Connectar un emmagatzematge al núvol" → SMB.  
- Introduïu l'adreça IP de l'ordinador i el nom de la carpeta compartida al camp URL utilitzant el format smb://computer-ip-address/shared-folder-name  
- Trieu la versió del protocol: Versió automàtica, SMB1, SMB2  
- Introduïu el nom d'usuari i la contrasenya (si és necessari)  
- Toqueu "Fet".

Si la connexió és correcta, veureu l'emmagatzematge connectat a la secció "Emmagatzematge al núvol".  
Hi ha un tutorial complet sobre com connectar el vostre Mac o PC mitjançant SMB disponible [aquí](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/).

## Connectar a NAS mitjançant WebDAV

Tots els passos són iguals excepte el camp URL.  
L'URL ha d'estar en el format http://server-name, o https://server-name si el servidor és compatible amb SSL.  
Hi ha un tutorial complet sobre com connectar NAS mitjançant el protocol WebDAV disponible [aquí](/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac).

## Dispositius disponibles

Aquesta secció mostra tots els dispositius de la vostra xarxa local als quals podeu connectar-vos a través de l'aplicació.  
Per establir una connexió amb un dispositiu, seguiu aquests passos:

- Obriu l'aplicació, aneu a la pestanya "Fitxers" i toqueu "Dispositius disponibles" a la secció "Xarxa local".  
- Toqueu el dispositiu al qual us voleu connectar de la llista.  
- Si cal, introduïu les vostres dades d'inici de sessió per completar la connexió.

## Wi-Fi Drive

Wi-Fi Drive és una tecnologia còmoda que permet transferències de fitxers sense fil des del vostre ordinador al vostre dispositiu iOS a través d'un navegador d'escriptori.  
Per utilitzar aquesta funció de manera eficaç, assegureu-vos que el vostre dispositiu i ordinador estiguin connectats a la mateixa xarxa Wi-Fi.  
Aquí teniu una guia pas a pas sobre com utilitzar Wi-Fi Drive.

## Activar Wi-Fi Drive

- Obriu l'aplicació i aneu a la pestanya "Fitxers".  
- Seleccioneu "Connectar mitjançant Wi-Fi" a la secció "Ordinador" (o toqueu el botó Wi-Fi a la cantonada superior esquerra) per accedir a la pantalla principal de Wi-Fi Drive.  
- Toqueu "Iniciar Wi-Fi Drive" per activar Wi-Fi Drive.

## Accedir a Wi-Fi Drive des del vostre ordinador

- Al vostre ordinador (d'escriptori o portàtil), obriu un navegador web (com Chrome, Firefox o Safari).  
- A la barra d'adreces del navegador, introduïu l'URL proporcionat per l'aplicació.

## Transferir fitxers sense fil

Un cop la pàgina web corresponent al vostre dispositiu iOS s'obre al navegador, podeu arrossegar i deixar anar fàcilment fitxers des del vostre ordinador a la pàgina web.  
Els fitxers que arrossegueu i deixeu anar començaran a transferir-se al vostre dispositiu iOS i seran accessibles dins l'aplicació.

Les instruccions detallades sobre com transferir fitxers sense fil utilitzant Wi-Fi Drive estan disponibles [aquí](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## iTunes File Sharing

iTunes File Sharing és una altra tecnologia que us permet transferir fitxers d'un ordinador a un dispositiu utilitzant l'aplicació Finder al vostre Mac i un cable Lightning.  
- Simplement connecteu el dispositiu a l'ordinador mitjançant un cable i executeu l'aplicació Finder al vostre Mac.  
- Obriu "Ubicacions" → "El vostre dispositiu connectat" → "Fitxers" → i trobeu l'aplicació actual.  
- Toqueu la icona de l'aplicació per veure totes les carpetes compartides.  
- Copieu fitxers de l'ordinador a la carpeta compartida del dispositiu mitjançant arrossegar i deixar anar.

Les instruccions detallades sobre com utilitzar iTunes File Sharing estan disponibles [aquí](/docs/howto/how-to-play-local-itunes-files-on-my-iphone/).

## Connectar una targeta USB

Si teniu una targeta SD o un llapis USB, podeu connectar-lo utilitzant un lector de targetes Lightning o USB-C a l'iPhone/iPad, o connectar-lo directament a un Mac. L'aplicació actualment és compatible amb lectors de targetes Apple Certified. Tenim instruccions detallades sobre com connectar una targeta USB al vostre iPhone o iPad i gestionar els fitxers ubicats en ella, disponibles [aquí](/docs/howto/how-to-connect-a-usb-flashcard-to-the-iphone-and-listen-to-music-or-manage-files-located-on-it). Per obrir el contingut de la unitat, utilitzeu "Obrir els fitxers...", "Obrir les carpetes..." o "Connectar una carpeta" a la secció **Fitxers en aquest iPhone/iPad/Mac** de la pestanya Fitxers.

## Gestor de fitxers

Un cop hàgiu connectat un servei d'emmagatzematge al núvol, toqueu la seva icona per veure tots els fitxers i carpetes disponibles. Podeu utilitzar el gestor de fitxers integrat per treballar amb aquests fitxers — descarregar, reanomenar, moure i molt més. Quan inicieu una descàrrega, el fitxer apareixerà a la cua de transferència. Per veure la cua de transferència, aneu a "Configuració" → "Gestor de fitxers" → "Tasques de transferència de fitxers", o toqueu el botó "Transferències de fitxers" que apareix a la barra de navegació mentre hi ha transferències en curs. Tots els fitxers i carpetes descarregats estan disponibles a la secció "Fitxers en aquesta aplicació" de la pestanya "Fitxers".

## Barra d'eines superior

La barra d'eines superior, convenientment ubicada sota la barra de navegació, ofereix diverses accions útils per a un accés fàcil. Podeu mostrar o amagar aquesta barra d'eines amb un simple gest de lliscar cap avall. Aquí teniu les accions disponibles:

- **Cercar**: aquesta opció us permet realitzar una cerca ràpida dins del directori actual, facilitant la localització de fitxers o carpetes específics.  

## Opcions de carpeta

Quan obriu una carpeta dins l'aplicació, trobareu un pràctic conjunt d'accions disponibles tocant el botó "..." a la cantonada superior dreta de la pantalla.  
Aquí teniu un desglossament d'aquestes accions:

- **Seleccionar**: activa el mode de selecció de fitxers. Aquest mode us permet triar un o més fitxers dins la carpeta, facilitant la realització d'accions sobre els elements seleccionats.  
- **Nova carpeta**: crea una nova carpeta dins la carpeta actual. Aquesta funció us permet organitzar els vostres fitxers i mantenir la vostra biblioteca ben estructurada.   
- **Pujar fitxers**: puja fitxers des del vostre dispositiu a la carpeta en línia. Aquesta acció us permet transferir fitxers al núvol o servidor, fent-los accessibles des de qualsevol lloc.  
- **Cercar**: cerca fitxers específics dins la carpeta actual. Especialment útil per localitzar ràpidament elements específics en una col·lecció gran.  
- **Ordenar**: ordena fitxers dins la carpeta per criteris com el nom, la mida o la data d'edició. El mode d'ordenació predeterminat sol reflectir l'ordre d'ordenació al servidor, però podeu canviar-lo per adaptar-lo a les vostres preferències.  
- **Vista en quadrícula/llista**: canvia entre dos modes de visualització: vista de taula i vista de miniatures. La vista de taula presenta els fitxers en una llista, mentre que la vista de miniatures mostra representacions visuals dels fitxers, facilitant la identificació del contingut d'una ullada.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Ordenació de carpetes al núvol d'Evertag" image="/docs/guide/evertag/img/cloud-storage-sort.webp" >}}
{{< /cards >}}

## Editar fitxers en línia

Quan necessiteu gestionar múltiples fitxers dins del vostre emmagatzematge al núvol en aquesta aplicació, podeu utilitzar el mode de selecció per agilitar les vostres accions. Segueix aquests passos per a una gestió de fitxers eficaç:

- **Activar el mode de selecció**: obriu l'aplicació al vostre dispositiu i navegueu fins a la secció que conté el vostre emmagatzematge al núvol. Cerqueu la cantonada superior dreta on trobareu el botó "..." (el·lipsi). Toqueu-lo i trieu l'element de menú "Seleccionar" per activar el mode de selecció.  
- **Triar fitxers**: veureu caselles de selecció al costat de cada fitxer o carpeta de la llista. Trieu un o diversos fitxers o carpetes simplement tocant les caselles de selecció al costat d'ells.  
- **Realitzar diverses accions**: un cop hàgiu seleccionat els fitxers o carpetes que voleu gestionar, tindreu accés a diverses accions adaptades a les vostres necessitats:

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Selecció de fitxers d'Evertag" image="/docs/guide/evertag/img/cloud-storage-file-select.webp" >}}
{{< /cards >}}

## Accions de fitxer

A prop del títol del fitxer, notareu un símbol de punts suspensius "..." (tres punts) — serveix com a menú d'accions.  
Toqueu-lo per revelar una llista d'accions disponibles:

- **Editar etiquetes d'àudio**: seleccionant aquesta opció, podeu accedir a l'editor d'etiquetes integrat, que us permet modificar les etiquetes d'àudio del fitxer escollit. El fitxer es descarregarà temporalment a un directori temporal i després es pujarà a l'emmagatzematge després de confirmar els canvis.  
- **Afegir a favorits**: aquesta acció afegeix el fitxer a la vostra llista de fitxers favorits per a un accés ràpid i còmode.  
- **Descarregar**: trieu aquesta acció per descarregar el fitxer o carpeta al vostre dispositiu, fent-lo accessible per a ús sense connexió.  
- **Reanomenar**: aquesta opció us permet reanomenar el fitxer directament a l'emmagatzematge remot, permetent la nomenclatura personalitzada de fitxers.  
- **Moure**: opteu per aquesta acció per traslladar el fitxer a una carpeta diferent dins del vostre emmagatzematge al núvol, ajudant a mantenir una estructura de fitxers organitzada.  
- **Obrir a**: utilitzeu aquesta acció per exportar el fitxer a una altra aplicació compatible. El fitxer es descarregarà al vostre dispositiu i apareixerà el diàleg de compartició per a una compartició o interacció posterior.  
- **Eliminar**: tingueu precaució amb aquesta acció, ja que elimina permanentment el fitxer del vostre emmagatzematge al núvol. **Aquesta eliminació no es pot desfer**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Opcions de fitxer d'Evertag" image="/docs/guide/evertag/img/cloud-storage-file-options.webp" >}}
{{< /cards >}}

Si la llista d'accions supera l'espai disponible de la pantalla, simplement desplaceu-vos cap avall dins del menú d'accions per accedir a opcions addicionals.

## Accions de carpeta

Per a cada carpeta del vostre emmagatzematge al núvol, teniu diverses accions disponibles. Per accedir a aquestes opcions, simplement toqueu la icona de punts suspensius "..." situada al costat del títol de la carpeta. Si no veus totes les accions, desplaceu-vos cap avall per revelar més opcions. Aquí teniu les accions disponibles:

- **Afegir a favorits**: utilitzeu aquesta acció per afegir la carpeta a la vostra llista de fitxers favorits per a un accés ràpid i còmode.  
- **Descarregar**: descarrega tot el contingut de la carpeta al vostre dispositiu per accedir-hi sense connexió.  
- **Reanomenar**: reanomena la carpeta directament a l'emmagatzematge remot.  
- **Moure**: trasllada la carpeta a una ubicació diferent dins del vostre emmagatzematge al núvol.  
- **Eliminar**: tingueu precaució amb aquesta acció, ja que elimina permanentment la carpeta i el seu contingut del vostre emmagatzematge al núvol. **Aquesta acció no es pot desfer**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Opcions de carpeta d'Evertag" image="/docs/guide/evertag/img/cloud-storage-folder-options.webp" >}}
{{< /cards >}}
