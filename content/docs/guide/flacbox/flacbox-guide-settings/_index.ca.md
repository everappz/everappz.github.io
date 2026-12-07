---
title: "Configuració"
date: 2020-02-01
description: "Exploreu cada paràmetre de Flacbox — des de preferències de reproducció, el motor d'àudio FFmpeg / del sistema, sortida d'àudio d'alta resolució, ajustos de l'equalitzador, correcció del to, durada del búfer IO, sincronització de metadades, control de llistes de reproducció, transferències de fitxers, widgets de la pantalla d'inici, Apple CarPlay, personalització de la interfície d'usuari, idioma, codi d'accés, còpia de seguretat i restauració, i actualització Premium."
keywords: [
  "configuració Flacbox", "configuració del reproductor d'àudio", "actualització Premium Flacbox",
  "WiFi Drive", "sincronització de metadades", "equalitzador", "velocitat de reproducció",
  "duplicats de llista de reproducció", "configuració del gestor de fitxers", "sincronització de música sense connexió",
  "editor d'etiquetes d'àudio", "mode fosc", "restaurar compres", "configuració de còpia de seguretat",
  "configuració de widgets Flacbox", "configuració de CarPlay Flacbox",
  "configuració de FFmpeg Flacbox", "configuració de freqüència de mostreig Flacbox",
  "configuració de correcció del to Flacbox", "búfer IO Flacbox",
  "codi d'accés Flacbox", "idioma Flacbox", "personalització Flacbox",
  "analítiques Flacbox"
]
tags: ["guia", "flacbox", "configuració"]
readingTime: 16
---


La pantalla de Configuració és el centre de control de Flacbox. Des d'aquí podeu actualitzar a Premium, triar el motor de reproducció (Estàndard, Universal o Efectes de so), gestionar la vostra biblioteca de música, configurar el gestor de fitxers, personalitzar l'Editor d’etiquetes d’àudio, activar widgets de la pantalla d'inici i Apple CarPlay, fer còpies de seguretat de les vostres dades i accedir a l'ajuda i informació legal. Les seccions s'agrupen sota encapçalaments: Compres i actualitzacions, Preferències de l'aplicació, Ajuda, Comentaris i més, i Legal i privadesa.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Pantalla principal de configuració de Flacbox" image="/docs/guide/flacbox/img/settings-main.webp" >}}
{{< /cards >}}

## Actualització a Premium

Actualitzeu l'aplicació a la versió Premium per eliminar tots els límits. La versió gratuïta de l'aplicació ofereix una compra d'una sola vegada per tota la vida i dues opcions de subscripció (1 mes i 1 any) per eliminar totes les restriccions i actualitzar a Premium.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Actualització a Premium de Flacbox" image="/docs/guide/flacbox/img/upgrade-to-premium.webp" >}}
{{< /cards >}}

La **Compartició familiar** està activada per a totes les compres i plans, de manera que podeu compartir la versió Premium amb fins a cinc membres de la vostra família sense cap cost addicional.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Seleccioneu un pla Premium de Flacbox" image="/docs/guide/flacbox/img/select-premium-plan.webp" >}}
{{< /cards >}}

Podeu llegir més sobre les compres i la versió Premium aquí: [Quina és la diferència entre Flacbox i Flacbox Premium](/docs/faq/flacbox/what-is-the-difference-between-flacbox-and-flacbox-premium/).

## Compartició de compres entre iOS i Mac

Les compres de per vida i les subscripcions es comparteixen entre iOS i Mac, usant iCloud per sincronitzar aquesta informació. Si teniu la versió Premium al vostre dispositiu iOS, assegureu-vos que teniu instal·lada la versió més recent i que iCloud està activat. Inicieu l'app a iOS i espereu un minut perquè la informació de la vostra compra es carregui a iCloud.

També podeu provar de tocar el botó Restaurar compres a la configuració de l'app. Després, instal·leu l'última versió de l'app des de l'App Store al vostre Mac i inicieu l'app. Assegureu-vos que teniu connexió a Internet i que esteu usant el mateix compte d'iCloud i App Store al Mac que vau usar a iOS. Espereu un minut perquè l'app descarregui la informació de compra d'iCloud — la versió Premium s'hauria d'activar al vostre Mac automàticament.

## Restauració de compres en un dispositiu nou

Per restaurar la vostra compra en un dispositiu nou, useu el menú Compres → Restaurar compres. Veureu la llista de les vostres compres. Si no les veieu totes, confirmeu que el dispositiu està connectat al mateix Apple ID que es va usar per fer les compres i assegureu-vos que iCloud està activat.

## Compres

Podeu restaurar compres anteriors des d'aquest menú. Si trobeu errors d'activació, proveu d'activar l'opció Restaurar compres en iniciar l'app.

## Actualització de programari

Toqueu Actualització de programari per comprovar si hi ha disponible una versió més nova de Flacbox. L'app compararà la vostra versió instal·lada amb la darrera versió a l'App Store i us avisarà si es recomana una actualització.

## Novetats

Aquest menú està disponible després que s'alliberi una nova versió. Mostra un resum dels canvis i les noves funcions de l'actualització més recent.

## Reproductor d'àudio

Aquesta secció configura el reproductor d'àudio i el motor d'àudio subjacent, incloent l'elecció del motor de reproducció i les opcions de sortida d'àudio d'alta resolució.

### General

Aquesta configuració cobreix els aspectes fonamentals del reproductor d'àudio — la cua de reproducció, la sortida d'àudio i el desament de la cua i la posició de reproducció.

- **Repetir** — trieu com es comporta el reproductor d'àudio quan acaba una pista:
  - **Tot** — reprodueix de nou totes les pistes de la vostra cua.
  - **Un** — repeteix només la pista actual.
  - **Aturar** — fa una pausa a la reproducció quan acaba la pista actual.
  - **Desactivat** — permet que la vostra cua es reprodueixi sense repetir.
- **Barrejar** — aleatoritza l'ordre de les pistes de la vostra cua. Podeu configurar-lo en **Desactivat** o **Activat**.
- **Motor de reproducció** — trieu el motor d'àudio usat per a la reproducció:
  - **Estàndard** — usa el descodificador integrat del sistema (AVPlayer) amb acceleració per maquinari i un consum de bateria més baix. La correcció del to i la freqüència de mostreig de sortida d'àudio no estan disponibles.
  - **Universal** — usa FFmpeg per a tots els fitxers d'àudio, amb compatibilitat amb una àmplia gamma de formats, correcció del to i freqüència de mostreig de sortida d'àudio.
  - **Efectes de so** — usa el motor BASS™, que afegeix efectes d'àudio i processament digital del senyal a més de la correcció del to i la freqüència de mostreig de sortida d'àudio.
- **Freqüència de mostreig de sortida d’àudio** — ajusta la freqüència de mostreig de sortida d'àudio per optimitzar la qualitat del so, especialment útil amb un DAC extern. Valors disponibles: **8 kHz, 11,025 kHz, 16 kHz, 22,05 kHz, 44,1 kHz, 48 kHz, 64 kHz, 88,2 kHz, 96 kHz, 176,4 kHz, 192 kHz, 312 kHz, 352,8 kHz** i **384 kHz**.
- **Nombre de canals de sortida d’àudio** — per a sistemes d'àudio multicanal amb un DAC extern, especifica el nombre de canals: Mono, Estèreo, Centre / Esquerre / Dreta, Centre / Esquerre / Dreta / Envoltant, ITU BS.775-1, 5.1 Envoltant i SDDS.
- **Durada preferida del búfer IO de sortida d'àudio** — configura la durada del búfer d'entrada / sortida. Un valor típic per minimitzar la latència mentre reproduïu àudio d'alta resolució és d'uns **5 mil·lisegons (0,005 segons)**. Proveu diferents durades al vostre dispositiu de destinació per trobar el millor equilibri entre la latència baixa i la reproducció sense errors.
- **Mode de sortida d'àudio (només iOS)** — configura el mode de sortida d'àudio barrejat perquè l'àudio de Flacbox es barreji amb altres aplicacions. Les instruccions detallades són [aquí](/docs/howto/how-to-record-video-while-playing-music-on-iphone).
- **Desar la posició de reproducció** — desa i restaura la posició de reproducció de les cançons de la vostra biblioteca de música.
- **Desar la cua de reproducció** — desa la cua de reproducció abans que tanqueu l'app. Toqueu el botó de reproducció per restaurar l'última cua de reproducció desada i reprendre des d'on ho vau deixar.

Un cop hàgiu activat tant **Desar la posició de reproducció** com **Desar la cua de reproducció**, obriu qualsevol carpeta, àlbum, artista o gènere i veureu un botó **Continuar reproducció** a la part superior de la pantalla.

### Personalització

La personalització us permet personalitzar l'aspecte de la pantalla del reproductor d'àudio, canviar els controls disponibles a la pantalla principal, la pantalla de bloqueig i la barra d'estat, i configurar els controls de salt de temps.

- **Estil de pantalla del reproductor d'àudio** — configura la posició dels elements a la pantalla del reproductor d'àudio.
- **Estil de desplaçament de les portades d'àlbum** — configura l'estil de desplaçament preferit per a les portades d'àlbum.
- **Elements addicionals** — activa elements addicionals a la pantalla del reproductor d'àudio. La informació del format d'àudio mostra la informació d'àudio de la pista que s'està reproduint sobre la portada; el control lliscant de volum d'àudio mostra el control lliscant de sortida d'àudio sota els controls de reproducció.
- **Accions a la pantalla principal** — configura quins botons han d'estar visibles a la pantalla principal del reproductor d'àudio per defecte: mode de repetició i aleatori, Següent pista, Pista anterior, Saltar enrere en el temps, Saltar endavant en el temps, temporitzador de son, Google Chromecast, AirPlay i Bluetooth, equalitzador d'àudio, cerca, marcadors, Lletres, velocitat, afegir marcador, afegir als favorits i més.
- **Controls de reproducció a la pantalla de bloqueig** — trieu quins controls apareixen a la pantalla de bloqueig. Valors possibles: Saltar enrere en el temps, Saltar endavant en el temps, afegir marcador, afegir als favorits.
- **Saltar endavant en el temps** i **Saltar enrere en el temps** — trieu l'interval de temps per a cada botó de salt de temps.

### Càrrega de fitxers

Durant la càrrega de fitxers, podeu canviar el tipus de xarxa usat per carregar cançons. Opcions disponibles: **Wi-Fi**, **Wi-Fi i dades mòbils**.

- **Temps de precàrrega** — estableix l'interval de temps del búfer. Augmenteu-lo si teniu una connexió de xarxa deficient.
- **Usar URL directa** — quan s'activa, s'usa una URL directa per carregar la cançó si el servidor ho permet. Això pot accelerar la càrrega de cançons però pot afectar l'estabilitat de la reproducció.

### Equalitzador d’àudio

Configureu l'equalitzador d'àudio de 10 bandes, els preajustos i el preamplificador. Podeu llegir més sobre la configuració de l'equalitzador d'àudio [aquí](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

### Velocitat de reproducció

Ajusteu la velocitat de reproducció del reproductor d'àudio de **0,02× a 3,00×**. Toqueu la icona de configuració a la cantonada superior dreta per canviar al **mode precís** per a ajustos més fins.

### Correcció del to

Canvieu la configuració de correcció del to usant els valors predefinits, o canvieu al **mode precís** tocant el botó a la cantonada superior dreta. La correcció del to està disponible amb els motors de reproducció Universal i Efectes de so, amb un rang de **-1000 a +1000**.

### Memòria cau de reproducció

Les cançons a la cua del reproductor d'àudio es descarreguen automàticament per garantir una reproducció fluida. Si descarregueu fitxers d'àudio manualment, podeu desactivar-ho per evitar duplicats. També podeu configurar la mida de la memòria cau del reproductor d'àudio aquí.

### Temporitzador de son

Activeu un temporitzador per aturar automàticament la reproducció després d'un període especificat. Toqueu la icona de configuració a la cantonada superior dreta per al **mode precís** amb granularitat minut per minut.

## Biblioteca

La configuració de la vostra biblioteca de música — sincronització automàtica, lectura de metadades, càrrega de portades d'àlbum, llistes de reproducció, recents i favorits — es troba aquí.

### Escaneig de metadades

Quan afegiu pistes a la biblioteca, el **lector de metadades** comença a treballar. Aquest procés en segon pla llegeix totes les metadades de les vostres pistes i les organitza per Artista, Àlbum, Gènere i Compositor. Podeu ajustar la velocitat de lectura de metadades per carregar dades més ràpidament (a costa de més bateria). També podeu desactivar el lector de metadades i mostrar noms de fitxers en lloc d'informació d'etiquetes.

El lector de metadades **només actualitza les metadades a la vostra biblioteca de música** i no altera els fitxers emmagatzemats al vostre compte al núvol ni a l'emmagatzematge local. Per editar metadades als mateixos fitxers d'àudio, useu l'**editor d'etiquetes** integrat a través de l'acció corresponent al menú d'opcions.

Quan l'**Escaneig en segon pla** està activat, el lector continua treballant en mode de segon pla. Si l'app usa massa energia durant la reproducció d'àudio, iOS podria suspendre-la.

Si teniu una gran col·lecció de música, feu la sincronització de metadades a la versió d'escriptori de l'aplicació i transferiu la biblioteca de música sincronitzada a iOS usant **Còpia de seguretat i restauració**.

Quan **Normalitzar la codificació de les metadades** està activat, l'app normalitza automàticament la codificació de metadades per a totes les cançons. Això corregeix les codificacions d'etiquetes trencades (per exemple, després d'editar fitxers en un PC amb Windows) i evita que apareguin caràcters incorrectes a la informació de la pista.

**Tornar a carregar metadades** marca cada fitxer de la vostra biblioteca de música com a mancat de metadades, la qual cosa fa que el lector de metadades actualitzi cada registre.

**Iniciar l’escaneig de metadades** activa el lector de metadades manualment. El progrés es mostra sota l'acció.

### Escaneig de l’emmagatzematge al núvol

La sincronització automàtica de música en línia afegeix pistes de serveis al núvol connectats a la biblioteca de música automàticament. Per activar-la, obriu **Configuració → Biblioteca → Escaneig de l’emmagatzematge al núvol** i seleccioneu **Carpetes al núvol**.

Amb aquesta opció activada, l'aplicació escaneja les carpetes seleccionades, identifica els fitxers d'àudio compatibles i els afegeix a la vostra biblioteca. Inicieu o atureu l'escaneig amb l'acció **Iniciar escaneig** / **Aturar l’escaneig**.

La sincronització en línia s'executa únicament quan l'app és en primer pla, de manera que sincronitzar una biblioteca gran pot trigar una estona. Per accelerar les coses, manteniu Flacbox obert, endolleu el dispositiu a l'alimentació i activeu **Configuració → Finestra → Evitar el bloqueig de pantalla**.

Alternativament, feu la sincronització en línia a la versió d'escriptori de l'app i transferiu el resultat a iOS usant **Còpia de seguretat i restauració**.

També podeu triar la freqüència amb la qual s'executa l'escaneig amb **Interval d’escaneig**. Configurar l'interval en **Immediatament** activa una sincronització cada vegada que obriu l'aplicació.

### Escaneig de l’emmagatzematge local

Configureu l'escaneig de l'emmagatzematge local i la sincronització de música sense connexió.

#### Carpetes sincronitzades sense connexió

Quan marqueu una carpeta en línia al vostre servidor al núvol com a disponible sense connexió (usant **Activar el mode sense connexió** al menú **Més accions**), apareix aquí. El contingut de la carpeta es descarrega a **Fitxers locals → Carpetes sense connexió**. Quan la carpeta en línia canvia (fitxers afegits, eliminats o actualitzats), l'app comprova els canvis i actualitza la còpia local al vostre dispositiu. La llista de carpetes sense connexió es troba a **Configuració → Gestor de fitxers → Carpetes sincronitzades sense connexió**.

En aquesta pantalla podeu iniciar manualment la sincronització de la carpeta sense connexió, revelar la carpeta sense connexió a la seva carpeta adjacent i desactivar el mode sense connexió per a la carpeta. Desactivar el mode sense connexió elimina totes les còpies locals de fitxers del vostre dispositiu.

#### Interval de temps

Trieu la freqüència amb la qual l'app comprova les carpetes sense connexió per detectar modificacions. Aquesta opció es troba a **Configuració → Gestor de fitxers → Interval de sincronització de les carpetes sense connexió**.

#### Escaneig de les carpetes locals

Toqueu **Iniciar escaneig** per escanejar totes les carpetes locals al directori **Documents** de l'aplicació per cercar fitxers d'àudio compatibles. Els fitxers trobats s'afegeixen automàticament a la biblioteca de música. Els fitxers ubicats al vostre dispositiu però fora del directori Documents de l'aplicació s'han d'afegir manualment a la biblioteca de música, ja que l'app no pot accedir-hi a causa de les restriccions de seguretat d'iOS / macOS.

**Important:** Es recomana iniciar periòdicament la sincronització de música sense connexió per mantenir actualitzada la vostra biblioteca de música amb els vostres fitxers locals.

### Personalització

Configureu l'estil de la pantalla de la biblioteca de música. Hi ha dues opcions disponibles: **Menú senzill** i **Menú amb pestanyes**. També podeu activar o desactivar les portades d'àlbum a la pantalla de detalls de l'àlbum.

### Portades d'àlbum

Configureu com l'aplicació carrega i emmagatzema les portades dels àlbums.

- **Tipus de xarxa** — trieu **Wi-Fi** o **Wi-Fi i dades mòbils** per a les descàrregues de portades.
- **Carregar portades d'àlbums per a fitxers en línia** — quan s'activa, es carreguen les portades d'àlbum incrustades per als fitxers emmagatzemats a l'emmagatzematge al núvol. Això pot usar dades de xarxa addicionals.
- **Cercar a la carpeta** — quan s'activa, si una pista no té portada incrustada, l'app cerca imatges JPEG o PNG a la mateixa carpeta i les usa com a portada de l'àlbum.
- **Qualitat** — seleccioneu la qualitat de les portades d'àlbum emmagatzemades al vostre dispositiu.
- **Mostrar en carpeta** — obre la carpeta on s'emmagatzemen temporalment les portades d'àlbum.
- **Eliminar totes** — elimina les portades d'àlbum emmagatzemades temporalment per alliberar espai d'emmagatzematge i obligar l'app a tornar a carregar-les quan calgui.

### Llistes de reproducció

Activeu l'opció per afegir la mateixa cançó a una llista de reproducció dues vegades. Per defecte, aquesta opció està desactivada.

### Recents

Gestioneu la vostra llista de cançons reproduïdes recentment.

- **Eliminar llista** — elimina tota la llista de cançons reproduïdes recentment.
- **Nombre d’elements de la llista** — estableix el nombre d'elements que apareixen a la llista.
- **Exportar la llista** — exporta la vostra llista de cançons reproduïdes recentment com a M3U, CSV o TXT. Les instruccions detallades estan disponibles [aquí](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Favorits

Gestioneu la llista de les vostres cançons preferides.

- **Edició simultània** — quan s'activa, afegir una cançó als favorits l'afegeix tant a la biblioteca de música com a la secció de fitxers simultàniament.
- **Eliminar llista** — elimina tota la llista de cançons preferides.
- **Exportar la llista** — com en Recents, exporta els favorits com a M3U, CSV o TXT.

### Eliminar biblioteca

Esborra la base de dades de la biblioteca de música. Els vostres fitxers de música a l'emmagatzematge es deixen intactes.

## Codi d'accés

Activeu la pantalla de codi d'accés per protegir les dades de la vostra aplicació amb un codi d'accés numèric de 4 dígits. Quan s'activa, se us demanarà que introduïu el codi d'accés cada vegada que l'app s'iniciï. Combineu-lo amb Face ID / Touch ID d'iOS al dispositiu per a una protecció addicional.

## Gestor de fitxers

La secció del Gestor de fitxers controla com es transfereixen, emmagatzemen i previsualitzen els fitxers.

### Tipus de xarxa per a les transferències de fitxers

Trieu la preferència de xarxa per descarregar fitxers al vostre dispositiu.

### Límit de transferències de fitxers en paral·lel

Establiu el nombre de fils de descàrrega paral·lels. Un nombre més alt accelera les descàrregues però usa més bateria.

### Tasques de transferència de fitxers

Mostra les tasques de càrrega i descàrrega actives actualment.

### Transferències en segon pla

Permet les descàrregues mentre l'app és en segon pla. Si les transferències en segon pla consumeixen molta energia, iOS pot suspendre l'app.

### Desa els fitxers descarregats a

Trieu el directori de descàrregues predeterminat, o feu que l'app us ho demani cada vegada.

### Carpetes sincronitzades sense connexió

Gestioneu la sincronització sense connexió per a les carpetes seleccionades. Per activar la sincronització sense connexió, toqueu el botó de tres punts al costat d'una carpeta i seleccioneu **Activar el mode sense connexió**. Els fitxers nous afegits a la carpeta al núvol es descarreguen al vostre dispositiu automàticament. Llegiu més sobre els modes sense connexió [aquí](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Interval de sincronització de les carpetes sense connexió

Trieu la freqüència amb la qual es sincronitzen les carpetes sense connexió. **Immediatament** activa una sincronització cada vegada que obriu l'app.

### Mostrar totes les extensions dels noms de fitxer

Mostra els noms de fitxer complets, incloent les extensions, al gestor de fitxers.

### Editar fitxers en línia

Desactiveu l'edició de fitxers en línia per canviar al mode de només lectura per als serveis al núvol connectats i evitar eliminacions accidentals. Aquesta acció elimina les operacions d'edició de fitxers de la interfície d'usuari.

### En obrir fitxers externs en aquesta aplicació

Especifica com l'app gestiona els fitxers importats d'altres aplicacions.

### Emmagatzematge de miniatures

Gestioneu i elimineu les miniatures de fitxers generades per alliberar espai d'emmagatzematge.

### Fitxers temporals

Netegeu la carpeta de memòria cau de l'aplicació per recuperar espai d'emmagatzematge.

## Editor d'etiquetes d'àudio

Configureu l'editor d'etiquetes d'àudio integrat — pràctic per corregir en massa problemes d'artista / àlbum / any / gènere / portada en fitxers al núvol i locals.

### Escala de la portada de l'àlbum

Trieu el mètode d'escala usat quan es desa una portada d'àlbum a les etiquetes d'àudio.

### Actualitzar fitxers en línia

Quan s'activa, l'aplicació actualitza automàticament les metadades d'un fitxer al servidor al núvol després d'acabar d'editar-lo.

### Editar fitxers en línia

Trieu si l'aplicació ha d'eliminar la còpia descarregada després d'acabar l'edició d'un fitxer en línia en un servidor al núvol: **Eliminar sempre el fitxer descarregat** o **No eliminar el fitxer descarregat**.

### Botons a la pantalla principal

Trieu quins botons són visibles a la pantalla principal de l'editor d'etiquetes d'àudio.

Per a una edició en massa més profunda de molts fitxers alhora, instal·leu la nostra aplicació complementària **Evertag**.

## Widgets

Activeu els widgets perquè l'app actualitzi les dades dels widgets durant la reproducció. Les actualitzacions dels widgets requereixen energia addicional, de manera que el commutador és inactiu per defecte — activeu-lo només si realment useu widgets a la vostra pantalla d'inici o pantalla de bloqueig.

Podeu afegir widgets de Flacbox mantenint premuda la pantalla d'inici o la pantalla de bloqueig, tocant **+**, cercant **Flacbox** i escollint una mida de widget. Els widgets mostren la portada actual, el títol de la pista i l'artista, i toquen directament al reproductor de pantalla completa. Els widgets també funcionen al macOS al Centre de notificacions.

## CarPlay

Canvieu la configuració de CarPlay aquí. Aquest menú també està disponible dins de la interfície de CarPlay perquè pugueu ajustar l'experiència mentre conduïu.

### Ordenar

Configureu les opcions d'ordenació per a totes les pantalles de CarPlay.

### Elements per pàgina

Trieu si l'app usa paginació a la pantalla de CarPlay. La paginació manté els menús responsables en biblioteques grans.

### Esquema de colors

Seleccioneu l'esquema de colors per a la pantalla d'inici de CarPlay.

### Mostrar imatges

Desactiveu les imatges a la pantalla de CarPlay per optimitzar la velocitat de càrrega i reduir l'ús de memòria en biblioteques grans.

## Wi-Fi Drive

Activeu **Wi-Fi Drive** per transferir fitxers d'un ordinador al vostre dispositiu usant un navegador web d'escriptori, Finder o File Explorer. Les instruccions detallades sobre com usar Wi-Fi Drive estan disponibles [aquí](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## Personalització

Personalitzeu la interfície d'usuari per adaptar-la a les vostres preferències.

### Esquema de colors

Trieu el tema de la interfície d'usuari i activeu el mode fosc. Quan es selecciona **Automàtic**, l'aplicació segueix la configuració d'aparença del dispositiu.

### Estil de fons

Modifiqueu l'estil de fons de l'aplicació. Actualment l'única opció és **Portada d'àlbum difuminada**, que usa la portada de la pista que s'està reproduint com a fons difuminat de l'app.

### Aparença dels elements a la llista

Ajusteu com es mostren els elements a les llistes. Útil en pantalles petites — podeu deixar que l'app ajusti l'alçada de les files automàticament segons el contingut, o mostrar icones més petites a les cel·les de la llista per donar més espai al text.

### Elements per pàgina

Per defecte l'aplicació usa paginació per accelerar la càrrega de contingut. Podeu desactivar la paginació per carregar-ho tot d'un cop.

### Estil de la pantalla de fitxers locals

Canvieu l'estil de presentació de la secció **Fitxers locals**.

### Estil de pantalla de biblioteca

Personalitzeu l'aspecte de la pantalla de **Biblioteca**. Aquesta opció es troba a **Configuració → Biblioteca → Personalització**.

### Estil de pantalla del reproductor d'àudio

Configureu l'aspecte de la pantalla del **Reproductor d'àudio**. Aquesta opció es troba a **Configuració → Reproductor d'àudio → Personalització**.

### Estil del menú contextual

Trieu l'estil del menú contextual mostrat quan toqueu el botó **Més accions**.

## Finestra

Configureu les preferències relacionades amb la finestra.

### Nova finestra

Obriu una finestra addicional de l'aplicació per treballar amb diverses vistes una al costat de l'altra (disponible als dispositius que admeten diverses finestres).

### Evitar el bloqueig de pantalla

Trieu si la pantalla ha de romandre activa mentre useu l'aplicació. Útil quan s'escanegen biblioteques grans o es fa una feina prolongada d'edició d'etiquetes.

## Accessibilitat

Activeu el **Mode de text** per amagar totes les imatges a la interfície d'usuari. El mode de text s'activa automàticament quan VoiceOver és actiu i també és útil per a configuracions molt petites o de només text.

## Idioma

Canvieu l'idioma de l'aplicació i sobreescriviu el valor predeterminat del sistema. El canvi s'aplica després de tancar completament i tornar a obrir Flacbox. Les localitzacions compatibles actualment inclouen: Afrikaans, Akan, Albanès, Amhàric, Àrab, Armeni, Assamès, Aimara, Azerbaidjanès, Bambara, Bengalí, Basc, Bielorús, Bosnià, Búlgar, Birmà, Català, Cebuà, Xinès (simplificat), Xinès (tradicional), Cors, Croat, Txec, Danès, Divehi, Dogri, Holandès, Anglès, Esperanto, Estonià, Ewe, Filipí, Finlandès, Francès, Gallec, Ganda, Georgià, Alemany, Grec, Guaraní, Gujarati, Crioll haitià, Haussa, Hawaià, Hebreu, Hindi, Hmong, Hongarès, Islandès, Igbo, Ilocà, Indonesi, Irlandès, Italià, Japonès, Javanès, Kannada, Kazakh, Khmer, Kinyarwanda, Coreà, Krio, Kurd, Kurd Sorani, Kirguís, Laosià, Llatí, Letó, Lingalà, Lituà, Luxemburguès, Macedoni, Maithili, Malgaix, Malai, Malayalam, Maltès, Maori, Marathi, Mizo, Mongol, Nepalès, Sotho del nord, Noruec Bokmål, Nyanja, Odia, Oromo, Paixtu, Persa, Polonès, Portuguès, Panjabi, Romanès, Rus, Samoà, Sànscrit, Gaèlic escocès, Serbi, Shona, Sindhi, Singalès, Eslovac, Eslovè, Somali, Sotho del sud, Espanyol, Sundanès, Swahili, Suec, Tadjik, Tamil, Tàtar, Telugu, Tailandès, Tsonga, Turc, Turcman, Ucraïnès, Urdu, Uigur, Uzbek, Vietnamita, Gal·lès, Xhosa, Yiddish, Ioruba, Zulu.

## Còpia de seguretat i restauració

Useu aquesta funció per fer còpies de seguretat de totes les dades de la vostra aplicació o migrar-les a un altre dispositiu. Podeu triar què incloure:

- **Base de dades** — totes les vostres pistes a la biblioteca de música, incloent les llistes de reproducció. Les pistes sense connexió no s'inclouen per mantenir el tamany del fitxer de còpia de seguretat manejable.
- **Portades d'àlbums** — totes les vostres portades d'àlbum emmagatzemades temporalment.
- **Configuració** — tota la configuració de la vostra aplicació.

Toqueu **Còpia de seguretat de les dades de l'aplicació** per iniciar la còpia de seguretat. Les dades de l'aplicació s'escriuen en un sol fitxer que podeu usar més tard per restaurar l'estat de l'aplicació en un dispositiu nou o després de reinstal·lar l'aplicació.

Per restaurar les dades de l'aplicació en un dispositiu nou, moveu el fitxer de còpia de seguretat al nou dispositiu usant un servei al núvol connectat o iCloud i obriu-lo al nou dispositiu.

Instruccions detallades pas a pas: [Com transferir la vostra biblioteca de música entre dispositius: Guia pas a pas](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide).

## Guia de l'usuari

Accediu a la guia de l'aplicació per obtenir assistència i orientació sobre l'ús efectiu de l'app.

## Preguntes freqüents

Trobeu respostes a les preguntes més comunes a la secció de Preguntes freqüents.

## Enviar comentaris

Teniu comentaris o necessiteu assistència? Envieu els vostres comentaris a l'equip d'assistència directament des de l'app.

## Compartir aquesta aplicació

Compartiu l'aplicació amb els vostres amics per escampar la paraula.

## Obtenir més aplicacions

Exploreu altres aplicacions d'Everappz.

## Termes i condicions

Descriu els termes i condicions per usar l'aplicació. Si us plau, llegiu-los abans d'usar l'aplicació.

## Política de privadesa

Visiteu la pàgina de política de privadesa per entendre les nostres pràctiques de gestió de dades. Si us plau, llegiu-la abans d'usar l'aplicació.

## Analítiques i recopilació de dades

Comproveu quins serveis estan activats per a les analítiques i la recopilació de dades i desactiveu els que no vulgueu.

## Avisos legals

Conté informació sobre cada biblioteca usada a l'aplicació juntament amb el número de versió de l'app i la informació de compilació.
