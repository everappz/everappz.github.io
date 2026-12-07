---
title: "Configuració"
date: 2020-01-01
description: "Exploreu tota la configuració d'Evermusic incloent configuració d'àudio, sincronització de la biblioteca de música, carpetes sense connexió, metadades, personalització, accessibilitat, ginys, CarPlay i opcions de còpia de seguretat."
keywords: [
  "Evermusic", "configuració", "configuració d'àudio", "sincronització de la biblioteca de música",
  "carpetes sense connexió", "equalitzador", "crossfade", "reproducció gapless",
  "processador d'àudio", "configuració de llistes de reproducció", "actualització premium",
  "restaurar compres", "gestor de fitxers", "editor d'etiquetes", "unitat Wi-Fi",
  "voiceover", "còpia de seguretat de l'aplicació", "accessibilitat", "localització",
  "ginys", "CarPlay", "àudio espacial", "to d'àudio"
]
tags: ["evermusic", "guide", "settings"]
readingTime: 16
---


La pantalla de Configuració és el centre de control d'Evermusic. Des d'aquí podeu actualitzar a Premium, configurar el reproductor d'àudio, gestionar la vostra biblioteca de música, configurar el gestor de fitxers, personalitzar la interfície, activar ginys i CarPlay, fer còpia de seguretat de les vostres dades, i accedir a l'ajuda i informació legal. Les seccions estan agrupades sota encapçalaments: **Compres i actualitzacions**, preferències de l'aplicació, **Ajuda** i **Legal i privadesa**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Pantalla de configuració d'Evermusic" image="/docs/guide/evermusic/evermusic-guide-settings/img/settings-main-screen.webp" >}}
{{< /cards >}}

## Compres i actualitzacions

### Actualitzar a Premium

Actualitzeu l'aplicació a la versió Premium per eliminar tots els límits. La versió gratuïta ofereix una compra integrada de per vida i dues opcions de subscripció que desbloquegen el conjunt complet de funcions.

Family Sharing està activat per a totes les compres i plans, de manera que podeu compartir la versió Premium amb els membres de la vostra família.

Podeu llegir més sobre les compres i la versió Premium aquí: [Quina és la diferència entre Evermusic i Evermusic Premium](/docs/faq/evermusic/what-is-the-difference-between-evermusic-and-evermusic-premium/).

#### Evermusic Free (icona blava) vs Evermusic Pro (icona vermella)

Evermusic es publica a l'App Store amb dues icones / colors diferents:

- **Evermusic Free (icona blava)** es divideix en **dues aplicacions separades de l'App Store amb identificadors de paquet diferents** — una per a **iOS / iPadOS** i una dedicada per a **macOS** (binari Universal que s'executa tant en **Apple Silicon com en Macs Intel**). Les compres integrades Premium es **comparteixen entre les aplicacions blava d'iOS i Mac via iCloud** — compreu Premium a l'iPhone i s'activa automàticament al Mac (i viceversa), sempre que els dos dispositius utilitzin el mateix Apple ID amb iCloud activat.
- **Evermusic Pro (icona vermella)** és una **única aplicació de l'App Store** amb un **únic identificador de paquet** que s'executa en **iPhone, iPad i Macs Apple Silicon (M1 i posteriors)**. Té la **mateixa funcionalitat que Evermusic Free amb un pla Premium activat**. L'aplicació vermella **no és compatible amb els Macs Intel**, per això el seu preu és lleugerament inferior al de la compra Premium equivalent a l'aplicació blava. Evermusic Pro tampoc **no recull cap diagnòstic ni anàlisis d'usuaris en absolut** — les anàlisis estan completament desactivades a la compilació, sense opció d'activar-les.

Com que els identificadors de paquet difereixen entre blau i vermell, una compra integrada Premium activada a l'aplicació blava no desbloqueja l'aplicació vermella gratuïtament, i viceversa. Si ja utilitzeu l'aplicació blava amb Premium activat, no cal que instal·leu l'aplicació vermella — ja teniu tot el que Pro ofereix.

### Compartir compres entre iOS i Mac

Les compres de per vida i les subscripcions es comparteixen entre iOS i Mac mitjançant iCloud. Si ja teniu Premium a iOS, assegureu-vos de tenir instal·lada la versió més recent i que iCloud estigui activat. Inicieu l'aplicació a iOS i espereu un minut perquè la informació de la vostra compra es carregui a iCloud.

També podeu tocar **Restaurar compres** a la configuració de l'aplicació. Després, instal·leu la versió més recent de l'aplicació des de l'App Store al vostre Mac i inicieu l'aplicació. Assegureu-vos de tenir una connexió a Internet i d'haver iniciat sessió amb el mateix compte d'iCloud i App Store als dos dispositius. Espereu un minut perquè l'aplicació descarregui la informació de compra d'iCloud. La versió Premium s'hauria d'activar al vostre Mac automàticament.

### Restaurar compres en un dispositiu nou

Per restaurar la vostra compra en un dispositiu nou, utilitzeu **Compres → Restaurar compres**. Veureu la llista de les vostres compres. Si falta alguna cosa, verifiqueu que el dispositiu estigui connectat al mateix compte d'iTunes que es va utilitzar per fer les compres i que iCloud estigui activat.

### Compres

Restaureu les compres anteriors des d'aquest menú. Si trobeu errors d'activació, proveu d'activar l'opció **Restaurar compres en iniciar l'aplicació**.

### Actualització de programari

Toqueu **Actualització de programari** per comprovar si hi ha una versió més nova d'Evermusic disponible. L'aplicació compararà la vostra versió instal·lada amb la versió més recent a l'App Store i us informarà si es recomana una actualització.

### Novetats

Aquest menú es fa disponible després que es llanci una nova versió. Mostra un resum dels canvis i les noves funcions incloses a l'actualització més recent.

## Configuració del reproductor d'àudio

Tota la configuració del reproductor d'àudio s'agrupa aquí: equalitzador, reproducció crossfade, memòria cau del reproductor d'àudio, càrrega de cançons i molt més. La configuració s'organitza en subseccions lògiques.

### General

Aquesta subsecció conté la configuració general de la cua de reproducció, la sortida d'àudio i el desament d'estat.

#### Mode de repetició

Especifica el comportament del reproductor d'àudio quan una pista acaba la reproducció:

- **Repetir: Tot** – repeteix en bucle totes les pistes de la cua del reproductor.
- **Repetir: Un** – repeteix només la pista actual.
- **Repetir: Aturar** – pausa la reproducció quan acabi la pista actual.
- **Repetir: Desactivat** – deixa que la cua es reprodueixi sense repetir.

#### Mode aleatori

Reprodueix les pistes en un ordre aleatori. Això realment barreja la cua i reprodueix les pistes una per una en el nou ordre. Valors disponibles: **Barrejar: Desactivat** i **Barrejar: Activat**.

#### Motor de reproducció

Valors possibles: **Estàndard** (AVFoundation) i **Efectes de so** (CoreAudio). Per defecte, s'utilitza el motor Estàndard. La reproducció amb fosa encadenada, l'àudio espacial i l'algorisme de to de l'àudio només funcionen amb Estàndard. La reproducció sense pauses, els efectes d'àudio, la correcció de to i la freqüència de mostreig i el nombre de canals de sortida d'àudio només funcionen amb Efectes de so. Quan activeu la fosa encadenada o la reproducció sense pauses, l'aplicació canvia al motor que l'admet. L'equalitzador d'àudio funciona amb tots dos motors, però a l'iPhone i l'iPad amb iOS 17.0-17.6 no es pot utilitzar juntament amb la fosa encadenada a causa d'un problema conegut d'iOS: activar-ne un desactiva l'altre.

Les úniques limitacions d'Efectes de so són l'streaming d'internet d'algunes emissores de ràdio i certs formats d'àudio, ja que no admet tots els formats d'àudio del sistema (com M4A i alguns altres).

#### Freqüència de mostreig de sortida d'àudio

Establiu la freqüència de mostreig de sortida d'àudio de 8 KHz a 384 KHz. Aquesta opció només està disponible quan se selecciona el motor de reproducció Efectes de so.

#### Nombre de canals de sortida d'àudio

Establiu el nombre de canals de sortida d'àudio — **MONO** o **ESTÈREO**. Aquesta opció només està disponible quan se selecciona el motor de reproducció Efectes de so.

#### Algorisme de to d'àudio

Trieu l'algorisme utilitzat per a la correcció de to. Els valors disponibles són **Domini del temps**, **Espectral** i **Varispeed**. Útil si ajusteu la velocitat de reproducció i voleu controlar la qualitat d'àudio resultant.

#### Àudio espacial

L'àudio espacial utilitza mètodes psicoacústics per crear una experiència d'àudio més immersiva en auriculars i disposicions d'altaveus compatibles. Valors possibles: **Desactivat**, **Mono i Estèreo**, **Multicanal**, **Mono, estèreo i multicanal**.

#### Mode de sortida d'àudio

Disponible només a iOS. Us permet activar el mode mixt perquè l'àudio d'aquesta aplicació es barregi amb altres aplicacions. Podeu trobar instruccions sobre com utilitzar el mode mixt [aquí](/docs/howto/how-to-record-video-while-playing-music-on-iphone).

#### Desar posició de reproducció

Garanteix que l'aplicació desa i restaura la posició de reproducció per a les cançons de la vostra biblioteca de música.

#### Desar la cua de reproducció

Desa la cua de reproducció abans de tancar l'aplicació, facilitant reprendre-la des d'on ho vau deixar.

Un cop s'han activat les dues funcions, obriu qualsevol carpeta, àlbum, artista o gènere. Veureu una acció **Continuar reproducció** a la part superior de la pantalla, juntament amb la darrera cançó desada i la posició de reproducció. Toqueu **Continuar reproducció** per restaurar. Per reprendre la reproducció d'un fitxer individual, simplement toqueu aquell fitxer.

### Personalització

Personalitzeu l'aspecte de la pantalla del reproductor d'àudio, trieu quins controls són visibles al reproductor, la pantalla de bloqueig i la barra d'estat, i configureu els botons de temps de salt.

#### Estil de pantalla del reproductor d'àudio

Configureu la posició de les barres d'eines i els controls principals al reproductor d'àudio.

#### Estil de desplaçament de portades d'àlbum

Trieu l'estil de desplaçament per a les portades d'àlbum a la pantalla del reproductor d'àudio.

#### Elements addicionals

Activeu elements addicionals a la pantalla del reproductor d'àudio. **Informació del format d'àudio** mostra la informació tècnica de la pista en reproducció per sobre de l'obra d'art; **Control lliscant de volum d'àudio** mostra el control lliscant de sortida d'àudio per sota dels controls de reproducció.

#### Accions a la pantalla principal

Configureu quins botons són visibles a la pantalla principal del reproductor d'àudio. Les opcions disponibles inclouen Mode de repetició i aleatori, Següent pista i Pista anterior, Temps de salt, Temporitzador de son, Google Chromecast, AirPlay i Bluetooth, Equalitzador d’àudio, Cerca, Marcadors, Velocitat, Afegir marcador, Afegir a favorits, Lletres i molt més.

#### Controls de reproducció a la pantalla de bloqueig

Trieu quins controls addicionals estan activats a la pantalla de bloqueig. Valors possibles: **Temps de salt**, **Afegir marcador** i **Afegir a favorits**.

#### Intervals de temps de salt

Seleccioneu els intervals de temps utilitzats pels botons de Temps de salt endavant i endarrere.

### Càrrega de fitxers

Trieu el tipus de xarxa utilitzada per fer streaming de cançons. Opcions disponibles: **Wi-Fi** i **Wi-Fi i dades mòbils**.

#### Temps de precàrrega

Establiu l'interval de temps de precàrrega. Augmenteu aquest valor si teniu una connexió de xarxa deficient.

#### Utilitzar URL directa

Quan s'activa, s'utilitza una URL directa per carregar la cançó si el servidor ho admet. Això pot accelerar la càrrega de cançons però pot afectar lleugerament l'estabilitat de la reproducció.

#### Optimitzar la càrrega de fitxers

Quan s'activa, el sistema optimitza la càrrega de cançons per al motor de reproducció Estàndard, que pot millorar l'estabilitat de la reproducció. L'aplicació utilitza la tecnologia descrita [aquí](/blog/audio-streaming-and-caching-in-ios-using-avassetresourceloader-and-avplayer/).

### Equalitzador d’àudio

Configureu l'equalitzador d'àudio. Podeu llegir més sobre preajustos i configuracions d'EQ [aquí](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

### Dispositius

Connecteu-vos a un dispositiu AirPlay o Google Chromecast (només iOS).

### Velocitat de reproducció

Ajusteu la velocitat de reproducció del reproductor d'àudio. Per a un control més precís, activeu el control lliscant precís tocant la icona de configuració a la cantonada superior dreta.

### Reproducció crossfade

El crossfade permet que les cançons flueixin sense interrupcions en una barreja contínua — la cançó següent comença a reproduir-se uns segons abans que acabi l'actual. El crossfade no està disponible per a AirPlay i Google Chromecast. En aquesta pantalla, trieu quant temps la cançó actual i la cançó següent es reprodueixen simultàniament. El crossfade només funciona amb el motor de reproducció Estàndard i, a iOS 17.0-17.6, no es pot utilitzar juntament amb l'equalitzador d'àudio (vegeu **Motor de reproducció** més amunt).

### Reproducció gapless

La reproducció gapless garanteix que les cançons es reprodueixin sense cap interrupció ni silenci entre elles. És perfecta per a la música clàssica, les gravacions en directe i els àlbums conceptuals. La reproducció sense pauses només funciona amb el motor de reproducció Efectes de so. Activar-la canvia el motor a Efectes de so i desactiva el crossfade.

### Memòria cau de reproducció

Les cançons de la cua del reproductor d'àudio es descarreguen automàticament per a una reproducció fluïda. Si descarregueu fitxers d'àudio manualment, podeu desactivar aquesta opció per evitar duplicats. També podeu configurar la mida de la memòria cau del reproductor d'àudio aquí. Llegiu més sobre el mode sense connexió i la memòria cau de reproducció aquí: [Reproduir música sense connexió a Evermusic i Flacbox: descarregar i sincronitzar des del núvol als fitxers locals](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Temporitzador de son

Activeu un temporitzador per aturar la reproducció després d'un temps d'espera especificat. Per a un control més precís, activeu el mode precís tocant la icona de configuració a la cantonada superior dreta.

## Biblioteca

La configuració de la biblioteca de música — sincronització automàtica, lectura de metadades, càrrega de portades d'àlbum, llistes de reproducció, recents i preferits — es troba aquí.

### Escaneig de metadades

Quan afegiu pistes a la biblioteca, el lector de metadades les processa en segon pla i les organitza per Artista, Àlbum, Gènere i Compositor. Podeu ajustar la velocitat de lectura de metadades per carregar dades més ràpidament (a costa de més bateria). També podeu desactivar completament el lector de metadades i mostrar els noms dels fitxers en lloc de la informació de les etiquetes.

El lector de metadades només actualitza la base de dades de la biblioteca de música; no altera els fitxers emmagatzemats al vostre compte al núvol ni a l'emmagatzematge local. Si necessiteu editar les metadades dels fitxers d'àudio, utilitzeu l'editor d'etiquetes integrat a través de l'acció corresponent al menú d'opcions.

Quan **Escaneig en segon pla** està activat, el lector continua treballant en mode de segon pla. Si l'aplicació utilitza massa energia durant la reproducció, iOS pot suspendre-la.

Si teniu una gran col·lecció de música, és aconsellable realitzar la sincronització de metadades a la versió d'escriptori de l'aplicació. Després podeu transferir la biblioteca de música sincronitzada a iOS utilitzant la funció **Còpia de seguretat i restauració**.

Quan **Normalitzar la codificació de les metadades** està activat, l'aplicació normalitza automàticament la codificació de les metadades per a totes les cançons. Això corregeix els problemes on la codificació de les etiquetes d'àudio és defectuosa (per exemple, després d'editar fitxers en un PC Windows) i evita que apareguin caràcters incorrectes a la informació de les pistes.

**Tornar a carregar metadades** marca tots els fitxers de la vostra biblioteca de música com que els falten metadades, cosa que fa que el lector de metadades actualitzi tots els registres.

**Iniciar l’escaneig de metadades** activa el lector de metadades manualment. El progrés es mostra a sota de l'acció.

### Escaneig de l’emmagatzematge al núvol

La sincronització automàtica de música en línia afegeix pistes dels serveis al núvol connectats a la biblioteca de música automàticament. Per activar-la, obriu **Escaneig de l’emmagatzematge al núvol** a la configuració de la biblioteca i seleccioneu **Carpetes al núvol**.

Amb aquesta opció activada, l'aplicació escaneja les carpetes seleccionades, identifica els fitxers d'àudio compatibles i els afegeix a la vostra biblioteca. Inicieu o atureu la sincronització amb l'acció **Iniciar escaneig** / **Aturar l’escaneig**.

La sincronització en línia s'executa només quan l'aplicació és en primer pla, de manera que sincronitzar una biblioteca gran pot trigar una estona. Per accelerar les coses, mantingueu l'aplicació oberta, connecteu-la a una font d'alimentació i activeu **Finestra → Evitar el bloqueig de pantalla** a la configuració.

Alternativament, realitzeu la sincronització en línia a la versió d'escriptori de l'aplicació i transferiu la biblioteca de música a iOS mitjançant **Còpia de seguretat i restauració**.

També podeu triar la freqüència amb què s'executa la sincronització en línia amb **Interval d’escaneig**. Establir l'interval a **Immediatament** activa una sincronització cada vegada que obriu l'aplicació.

### Escaneig de l’emmagatzematge local

Escanegeu l'emmagatzematge local, inclosos els fitxers d'aquesta aplicació i els fitxers d'aquest dispositiu, per afegir fitxers multimèdia a la vostra biblioteca.

#### Escaneig de les carpetes locals

Toqueu **Iniciar escaneig** per escanejar totes les carpetes locals al directori de Documents de l'aplicació per detectar fitxers d'àudio compatibles. Els fitxers trobats s'afegeixen automàticament a la biblioteca de música. Utilitzeu **Interval d’escaneig de les carpetes locals** per triar amb quina freqüència passa; **Cada vegada que s’obre l’aplicació** escaneja a cada inici. Els fitxers ubicats al vostre dispositiu però fora del directori de Documents de l'aplicació no es poden escanejar tret que connecteu la seva carpeta (vegeu més avall), a causa de les restriccions de seguretat d'iOS/macOS.

#### Escaneig de les carpetes externes

Escanegeu les carpetes del vostre dispositiu que heu connectat a l'aplicació. Trieu quines carpetes connectades s'escanegen a **Carpetes externes**, i amb quina freqüència a **Interval d’escaneig de les carpetes externes**.

Les carpetes sense connexió (carpetes al núvol que heu fet disponibles sense connexió) no formen part d'aquesta pantalla. Gestioneu-les a **Gestor de fitxers → Carpetes sincronitzades sense connexió** i establiu amb quina freqüència es comproven a **Gestor de fitxers → Interval de sincronització de les carpetes sense connexió**.

**Important:** És aconsellable iniciar periòdicament la sincronització de música sense connexió per mantenir la vostra biblioteca de música actualitzada amb els vostres fitxers locals.

### Personalització

Configureu l'estil de la pantalla de la biblioteca. Hi ha dues opcions disponibles: **Menú senzill** i **Menú amb pestanyes**. També podeu activar o desactivar les portades d'àlbum a la pantalla de detalls de l'àlbum.

### Portades d'àlbum

Trieu com l'aplicació carrega i emmagatzema les portades dels àlbums.

- **Tipus de xarxa** — trieu **Wi-Fi** o **Wi-Fi i dades mòbils** per a les descàrregues de portades.
- **Carregar portades d'àlbums per a fitxers en línia** — quan s'activa, les portades d'àlbum incrustades es carreguen per als fitxers emmagatzemats a l'emmagatzematge al núvol. Això pot utilitzar dades de xarxa addicionals.
- **Cercar a la carpeta** — quan s'activa, si una pista no té portada incrustada, l'aplicació busca imatges JPEG o PNG a la mateixa carpeta i les utilitza com a portada de l'àlbum.
- **Qualitat** — seleccioneu la qualitat de les portades d'àlbum emmagatzemades al vostre dispositiu.
- **Mostrar en carpeta** — obre la carpeta on es troben en memòria cau les portades d'àlbum perquè pugueu gestionar-les o fer-ne una còpia de seguretat.
- **Eliminar-les totes** — elimina les portades d'àlbum en memòria cau per alliberar espai d'emmagatzematge i obliga l'aplicació a recarregar-les sota demanda.

### Llistes de reproducció

Activeu l'opció d'afegir la mateixa cançó a una llista de reproducció dues vegades. Per defecte, aquesta opció està desactivada.

### Recents

Gestioneu la llista de cançons reproduïdes recentment.

- **Eliminar llista** — elimina la llista completa de cançons reproduïdes recentment.
- **Nombre d’elements de la llista** — estableix el nombre d'elements que apareixen a la llista.
- **Exportar la llista** — exporta la vostra llista de cançons reproduïdes recentment en format M3U, CSV o TXT. Les instruccions detallades estan disponibles [aquí](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Preferits

Gestioneu la llista de les vostres cançons preferides.

- **Edició simultània** — quan s'activa, afegir una cançó a preferits l'afegeix tant a la biblioteca de música com a la secció de fitxers simultàniament.
- **Eliminar llista** — elimina la llista completa de cançons preferides.
- **Exportar la llista** — com a Recents, exporta els preferits en format M3U, CSV o TXT.

### Eliminar biblioteca

Esborreu la base de dades de la biblioteca de música. Els vostres fitxers de música a l'emmagatzematge no es toquen.

## Codi d'accés

Activeu la pantalla de protecció amb contrasenya si voleu protegir les dades de la vostra aplicació.

## Gestor de fitxers

La secció Gestor de fitxers controla com es transfereixen, emmagatzemen i previsualitzen els fitxers.

### Tipus de xarxa per a les transferències de fitxers

Trieu la vostra preferència de xarxa per descarregar fitxers al vostre dispositiu.

### Límit de transferències de fitxers en paral·lel

Establiu el nombre de fils de descàrrega paral·lels. Un nombre més alt accelera les descàrregues però requereix més bateria.

### Tasques de transferència de fitxers

Mostra les tasques de càrrega i descàrrega actives actualment.

### Transferències en segon pla

Permet les descàrregues mentre l'aplicació és en segon pla. Si les transferències en segon pla consumeixen molta energia, iOS pot suspendre l'aplicació.

### Desar els fitxers descarregats a

Trieu el directori de descàrregues per defecte, o feu que l'aplicació us pregunti cada vegada.

### Carpetes sincronitzades sense connexió

Gestioneu la sincronització offline per a les carpetes seleccionades. Per activar la sincronització offline, toqueu el botó de tres punts al costat d'una carpeta i seleccioneu **Activar el mode sense connexió**. El contingut de la carpeta es descarrega a **Fitxers locals → Carpetes sense connexió**, i els nous fitxers afegits a la carpeta al núvol es descarreguen automàticament al vostre dispositiu. En aquesta pantalla podeu iniciar manualment la sincronització de la carpeta sense connexió, revelar la carpeta sense connexió a la carpeta que la conté i desactivar el mode sense connexió per a la carpeta. Desactivar el mode sense connexió elimina totes les còpies locals dels fitxers del vostre dispositiu. Llegiu més sobre els modes offline [aquí](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Interval de sincronització de les carpetes sense connexió

Trieu amb quina freqüència es sincronitzen les carpetes offline. **Immediatament** activa una sincronització cada vegada que obriu l'aplicació.

### Mostrar totes les extensions dels noms de fitxer

Mostreu els noms de fitxer complets, incloent les extensions, al gestor de fitxers.

### Editar fitxers en línia

Desactiveu l'edició de fitxers en línia per canviar al mode de només lectura per als serveis al núvol connectats i evitar eliminacions accidentals. Aquesta acció elimina les operacions d'edició de fitxers de la interfície d'usuari.

### En obrir fitxers externs en aquesta aplicació

Especifiqueu com l'aplicació gestiona els fitxers importats d'altres aplicacions.

### Emmagatzematge de miniatures

Gestioneu i elimineu les miniatures de fitxers generades per alliberar espai d'emmagatzematge.

### Fitxers temporals

Toqueu **Eliminar tot** per buidar la carpeta de memòria cau de l'aplicació per recuperar espai d'emmagatzematge.

## Editor d'etiquetes d'àudio

Configureu l'editor d'etiquetes d'àudio integrat.

### Escala de la portada de l'àlbum

Trieu el mètode d'escala utilitzat quan es desa una portada d'àlbum a les etiquetes d'àudio.

### Actualitzar fitxers en línia

Quan s'activa, l'aplicació actualitza automàticament les metadades d'un fitxer al servidor al núvol després que acabeu d'editar-lo.

### Editar fitxers en línia

Trieu si l'aplicació ha d'eliminar la còpia descarregada després d'acabar l'edició d'un fitxer en línia en un servidor al núvol.

### Botons a la pantalla principal

Trieu quins botons són visibles a la pantalla principal de l'editor d'etiquetes d'àudio.

## Ginys

Activeu els ginys perquè l'aplicació actualitzi les dades dels ginys durant la reproducció. Les actualitzacions dels ginys requereixen energia addicional, de manera que activeu-ho només si realment utilitzeu ginys a la pantalla d'inici o de bloqueig.

Podeu llegir més sobre els ginys d'Evermusic a la [Guia de navegació](/docs/guide/evermusic/evermusic-guide-navigation/).

## CarPlay

Canvieu la configuració de CarPlay aquí. Aquest menú també està disponible dins de la interfície de CarPlay perquè pugueu ajustar l'experiència mentre conduïu.

### Ordenació

Configureu les opcions d'ordenació per a totes les pantalles de CarPlay.

### Elements per pàgina

Trieu si l'aplicació utilitza paginació a la pantalla de CarPlay. La paginació manté els menús responsius en dispositius amb memòria limitada i biblioteques grans.

### Esquema de colors

Seleccioneu l'esquema de colors per a la pantalla d'inici de CarPlay.

### Mostrar imatges

Desactiveu les imatges a la pantalla de CarPlay per optimitzar la velocitat de càrrega i reduir l'ús de memòria en biblioteques grans.

### Reprendre en connectar un dispositiu

Aquesta opció ara es troba a **Reproductor d'àudio → General**. Està desactivada per defecte: si la reproducció s'ha posat en pausa perquè CarPlay, els auriculars o un altre dispositiu d'àudio s'han desconnectat, no torna a començar automàticament quan el dispositiu es connecta, cosa que evita un àudio fort sobtat. Activeu-la si voleu que la reproducció es reprengui automàticament.

## Unitat Wi-Fi

Activeu la Unitat Wi-Fi per transferir fitxers des d'un ordinador al vostre dispositiu utilitzant un navegador web d'escriptori. Les instruccions detallades sobre com utilitzar la Unitat Wi-Fi estan disponibles [aquí](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## Personalització

Personalitzeu la interfície d'usuari per adaptar-la a les vostres preferències.

### Icona de l'aplicació

Trieu una icona d'aplicació alternativa per a la vostra pantalla d'inici.

### Esquema de colors

Trieu el tema de la interfície d'usuari i activeu el mode fosc. Quan es selecciona **Per defecte**, l'aplicació segueix la configuració d'aparença de tot el dispositiu.

### Estil de fons

Modifiqueu l'estil de fons de l'aplicació. Actualment, l'única opció és **Portada d'àlbum difuminada**, que utilitza l'obra d'art de la pista en reproducció com a fons difuminat de l'aplicació.

### Aparença dels elements a la llista

Ajusteu com es mostren els elements a les llistes. Útil en pantalles petites — podeu deixar que l'aplicació ajusti automàticament l'alçada de les files basant-se en el contingut, o mostrar icones més petites a les cel·les de llista per donar més espai al text.

### Elements per pàgina

Per defecte, l'aplicació utilitza paginació per accelerar la càrrega de contingut. Podeu desactivar la paginació per carregar-ho tot alhora.

### Estil de la pantalla de fitxers locals

Canvieu l'estil de presentació de la secció **Fitxers locals**.

### Estil de pantalla de biblioteca

Personalitzeu l'aparença de la pantalla de la **Biblioteca** a **Biblioteca → Personalització**.

### Estil de pantalla del reproductor d'àudio

Configureu l'aparença de la pantalla del **Reproductor d'àudio** a **Reproductor d'àudio → Personalització**.

### Estil del menú contextual

Trieu l'estil del menú contextual que apareix quan toqueu el botó de Més accions.

## Finestra

Configureu les preferències relacionades amb la finestra. A l'iPad i al Mac, **Nova finestra** obre una finestra addicional de l'aplicació perquè pugueu treballar amb diverses vistes una al costat de l'altra. A l'iPhone i l'iPad, aquesta pantalla també conté **Evitar el bloqueig de pantalla** (vegeu més avall).

## Evitar el bloqueig de pantalla

Es troba a **Finestra** a l'iPhone i l'iPad. Trieu si la pantalla ha de romandre activa mentre utilitzeu l'aplicació. Útil quan s'escanegen biblioteques grans o es fa un treball llarg d'edició d'etiquetes.

## Accessibilitat

Activeu el **Mode de text** per ocultar totes les imatges de la interfície d'usuari. El Mode de text s'activa automàticament quan VoiceOver és actiu i també és útil per a configuracions molt petites o de només text.

## Idioma

Canvieu l'idioma de l'aplicació i sobreescriviu el valor predeterminat del sistema. Actualment l'aplicació admet les localitzacions següents: afrikaans, akan, albanès, amhàric, àrab, armeni, assamès, aimara, azerbaidjanès, bambara, bengalí, basc, bielorús, bosnià, búlgar, birmà, català, cebuà, xinès simplificat, xinès tradicional, cors, croat, txec, danès, dhivehi, dogri, neerlandès, anglès, esperanto, estonià, ewe, filipí, finlandès, francès, gallec, ganda, georgià, alemany, grec, guaraní, gujarati, crioll haitià, hausa, hawaià, hebreu, hindi, hmong, hongarès, islandès, igbo, iloko, indonesi, irlandès, italià, japonès, javanès, kannada, kazakh, khmer, kinyarwanda, coreà, krio, kurd, soranì kurd, kirguís, laosià, llatí, letó, lingala, lituà, luxemburguès, macedoni, maithili, malgaix, malai, malayalam, maltès, maori, marathi, mizo, mongol, nepalès, sotho septentrional, noruec bokmål, nyanja, odia, oromo, paixtu, persa, polonès, portuguès, panjabi, romanès, rus, samoà, sànscrit, gaèlic escocès, serbi, shona, sindhi, singalès, eslovac, eslovè, somali, sotho meridional, espanyol, sundanès, swahili, suec, tadjik, tàmil, tàtar, telugu, tailandès, tsonga, turc, turcman, ucraïnès, urdú, uigur, uzbek, vietnamita, gal·lès, xhosa, iídix, yoruba, zulú.

## Còpia de seguretat i restauració

Feu una còpia de seguretat de totes les dades de l'aplicació o migreu-les a un altre dispositiu. Podeu triar què incloure:

- **Base de dades** — totes les pistes i llistes de reproducció de la vostra biblioteca de música. Les pistes offline no s'inclouen per mantenir la mida de la còpia de seguretat manejable.
- **Portades d'àlbums** — totes les vostres portades d'àlbum en memòria cau.
- **Configuració** — tota la configuració de la vostra aplicació.

Toqueu **Còpia de seguretat de les dades de l'aplicació** per iniciar l'operació de còpia de seguretat. Les dades de l'aplicació s'escriuen en un únic fitxer que podeu utilitzar més tard per restaurar l'estat de l'aplicació en un dispositiu nou o després de reinstal·lar l'aplicació.

Per restaurar les dades de l'aplicació en un dispositiu nou, moveu el fitxer de còpia de seguretat al nou dispositiu mitjançant un servei al núvol connectat o iCloud i obriu-lo al nou dispositiu.

Tenim una guia detallada pas a pas aquí: [Com transferir la vostra biblioteca de música entre dispositius a Evermusic: Guia pas a pas](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide).

## Guia de l'usuari

Obriu la guia de l'aplicació per obtenir assistència i orientació sobre l'ús efectiu de l'aplicació.

## Preguntes freqüents

Trobeu respostes a preguntes comunes a la secció de preguntes freqüents.

## Enviar comentaris

Teniu comentaris o necessiteu assistència? Envieu els vostres comentaris al nostre equip de suport directament des de l'aplicació.

## Compartir aquesta aplicació

Compartiu l'aplicació amb els vostres amics per ajudar a difondre-la.

## Obtenir més aplicacions

Exploreu altres aplicacions d'Everappz.

## Termes i condicions

Descriu els termes i condicions per usar l'aplicació. Llegiu-los abans d'usar l'aplicació.

## Política de privadesa

Visiteu la pàgina de política de privadesa per entendre les nostres pràctiques de gestió de dades. Llegiu-la abans d'usar l'aplicació.

## Anàlisis i recopilació de dades

Comproveu quins serveis estan activats per a anàlisis i recopilació de dades i desactiveu els que no vulgueu.

A **Evermusic Free (icona blava)**, les anàlisis i diagnòstics estan activats per defecte per ajudar-nos a millorar l'aplicació — podeu desactivar-los aquí en qualsevol moment. **Evermusic Pro (icona vermella) no inclou cap anàlisi ni diagnòstic en absolut** — la secció és buida (o oculta) perquè no es recull res, i no hi ha opció d'activar-los.

## Avisos legals

Conté informació sobre totes les biblioteques utilitzades a l'aplicació juntament amb el número de versió de l'aplicació i la informació de la compilació.
