---
title: "Biblioteca musical"
date: 2020-02-01
description: "Apreneu a construir, organitzar i sincronitzar la vostra biblioteca musical a Flacbox a iPhone, iPad i Mac. Afegiu pistes manualment o sincronitzeu des de serveis al núvol, gestioneu metadades, portades d'àlbum, llistes de reproducció, favorits, recents i marcadors. Inclou suport d'àudio Hi-Res, editor d'etiquetes MusicBrainz, sincronització en línia i offline, i opcions de personalització."
keywords: [
  "biblioteca musical Flacbox", "sincronitzar música des del núvol", "organitzar metadades de música",
  "editar etiquetes d'àudio Flacbox", "sincronització de música offline", "importar música local",
  "gestió de llistes de reproducció Flacbox", "cerca de portades d'àlbum Flacbox",
  "metadades de música iPhone", "guia de l'app Flacbox",
  "Flacbox MusicBrainz", "normalitzar etiquetes Flacbox",
  "biblioteca de música hi-res Flacbox", "biblioteca FFmpeg Flacbox",
  "àlbums en solitari Flacbox", "vista de compositor Flacbox"
]
tags: ["música", "guia", "flacbox", "biblioteca"]
readingTime: 11
---


Gestionar la vostra biblioteca musical és molt fàcil amb Flacbox, on podeu organitzar sense esforç totes les vostres pistes — FLAC, ALAC, DSD, MP3, M4A, OGG, WMA, APE locals i desenes d'altres formats — en una sola col·lecció cercable. Teniu dues opcions per construir la vostra biblioteca musical: addició manual (trieu exactament el que s'afegeix) o sincronització automàtica (Flacbox escaneja carpetes al núvol designades i afegeix nous fitxers automàticament quan apareixen).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Vista d'àlbums de la biblioteca musical de Flacbox" image="/docs/guide/flacbox/img/media-library-albums.webp" >}}
{{< /cards >}}

## Addició Manual

Per afegir pistes manualment, toqueu la icona **Afegir música** a la cantonada superior esquerra i trieu carpetes o fitxers d'un servei d'emmagatzematge al núvol connectat o fitxers del vostre dispositiu. Quan afegiu pistes a la biblioteca, només es creen enllaços a aquelles pistes — els fitxers reals romanen a les seves ubicacions originals per estalviar espai de disc valuable. Si voleu tenir pistes disponibles offline, podeu usar l'acció Descarregar del menú d'opcions o activar el Mode offline per a llistes de reproducció i col·leccions de pistes.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Afegir cançons a la biblioteca musical" image="/docs/guide/flacbox/img/library-add-songs.webp" >}}
{{< /cards >}}

També podeu arrossegar i deixar anar fitxers a la biblioteca a la versió Mac, o usar **Obrir els fitxers…** / **Obrir una carpeta…** del selector de fitxers del sistema a iPhone i iPad.

## Continuar Reproducció

Restaura la cua del reproductor d'àudio de l'última posició guardada si aquesta funció està activada als ajustos de l'aplicació. Activeu tant **Desar la cua de reproducció** com **Desar la posició de reproducció** a Configuració → Reproductor d'àudio → General per a la millor experiència. Un cop activat, apareix un botó **Continuar reproducció** a la part superior de cada carpeta, àlbum, artista, gènere i pantalla de llista de reproducció — toqueu-lo per tornar directament a la pista i posició exactes on ho vau deixar.

## Ubicacions

Totes les pistes de la vostra biblioteca estan agrupades de manera reflexiva per tipus de font i etiquetes de música. Podeu filtrar cançons per ubicació usant el botó **Més accions** a la cantonada superior dreta i seleccionant **Filtre**.

### Fitxers en línia

Aquesta secció mostra música dels vostres serveis d'emmagatzematge al núvol connectats. Les pistes aquí es reprodueixen per demanda; res ocupa emmagatzematge local fins que descarregueu o activeu el mode offline explícitament.

### Fitxers en aquesta aplicació

Aquí podeu trobar música disponible per a reproducció offline, provinent dels vostres fitxers locals. Inclou fitxers al directori Documents de l'app — qualsevol cosa que hàgiu descarregat, transferit via Wi-Fi Drive o importat a través de Compartició de fitxers Finder.

### Fitxers en aquest iPhone / iPad / Mac

Aquesta categoria inclou música importada a l'aplicació des del vostre dispositiu, afegida a través del diàleg del sistema **Obrir fitxers…**. Els fitxers originals romanen a la seva ubicació original; Flacbox només manté un enllaç a ells.

## Categories

Quan afegiu pistes a la vostra biblioteca musical, l'app llegeix automàticament les seves etiquetes d'àudio i les organitza en categories com Cançons, Cançons no reproduïdes, Àlbums, Artistes d'àlbum, Artistes, Gèneres i Compositors.

## Agrupació per etiquetes

Aquestes categories us ajuden a organitzar les pistes per etiquetes de música. Quan afegiu pistes a la biblioteca musical, l'app llegeix les seves metadades i les agrupa per aquestes categories. Si no veieu tots els vostres àlbums, assegureu-vos que l'app ha escanejat cada pista. Podeu comprovar el progrés de l'escaneig a Configuració → Biblioteca → Escaneig de metadades → Fitxers processats a la biblioteca. Per als fitxers locals, també podeu tornar a escanejar les carpetes offline a Configuració → Biblioteca → Escaneig de l’emmagatzematge local → Escaneig de les carpetes locals → Iniciar escaneig. Després que el lector de metadades completi totes les operacions, veureu les categories següents a la vostra biblioteca musical:

- **Cançons** — totes les cançons agrupades per l'etiqueta TRACK_TITLE. Podeu comprovar l'ordre de classificació usant el menú Més accions a la cantonada superior dreta.
- **Cançons no reproduïdes** — totes les cançons que no s'han reproduït mai.
- **Àlbums** — cançons agrupades per l'etiqueta ALBUM_NAME, ignorant les etiquetes d'artista, artista d'àlbum i compositor. Si teniu diversos àlbums amb el mateix nom però d'artistes diferents, considereu usar la classificació d'Àlbums exclusius descrita a continuació.
- **Artistes de l'àlbum** — cançons agrupades només per l'etiqueta ALBUM_ARTIST_TAG. Útil per mantenir les compilacions i col·laboracions netament separades del treball en solitari.
- **Artistes** — cançons agrupades només per l'etiqueta ARTIST_TAG.
- **Gèneres** — cançons agrupades per l'etiqueta GENRE.
- **Compositors** — cançons agrupades per l'etiqueta COMPOSER — imprescindible per a biblioteques de música clàssica on el 'compositor' és l'eix de navegació principal.

## Favorits

Podeu marcar cançons com a favorits a la pantalla del reproductor d'àudio o usant el menú d'opcions. Els favorits apareixen a la seva pròpia secció perquè pugueu trobar-los amb un sol toc.

## Recents

Aquesta secció mostra totes les pistes reproduïdes recentment. Podeu personalitzar quants elements manté la llista de recents a Configuració → Biblioteca → Recents → Nombre d’elements de la llista, i exportar la llista a M3U / CSV / TXT per fer una còpia de seguretat del vostre historial d'escolta.

## Marcadors

Podeu crear marcadors d'àudio mentre una cançó s'està reproduint i gestionar-los en aquesta pantalla — perfecte per a audiollibres, llargues mescles, conferències o només per marcar l'estribillo d'una cançó preferida. Hi ha instruccions detallades sobre el treball amb marcadors d'àudio disponibles [aquí](/docs/guide/evermusic/evermusic-guide-music-library).

## Barra d'Eines Superior

Situada just per sota de la barra de navegació, la barra d'eines superior ofereix diverses accions convenients: Cerca, Reproduir tot, Reproduir tot aleatori i Continuar reproducció. Podeu revelar o ocultar aquesta barra amb un simple gest de lliscar cap avall.

## Cerca

La funció de cerca us permet localitzar una pista, artista, àlbum o gènere específics dins de la vostra biblioteca musical. Dins de la pantalla de Cerca, teniu accés a les accions Ordenar, Filtre i vista de Quadrícula / Llista. La cerca s'executa localment contra la base de dades de la biblioteca musical, de manera que funciona completament offline i retorna resultats mentre escriviu.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Cerca de la biblioteca musical de Flacbox" image="/docs/guide/flacbox/img/media-library-search.webp" >}}
{{< /cards >}}

## Menú d'Opcions

Cada cançó de la vostra biblioteca musical té un menú amb més accions, accessible tocant el botó de tres punts al costat del títol de la cançó. Aquestes accions varien depenent de si és una cançó individual o part d'una col·lecció.

### Per a Cançons Individuals

- **Reproduir a continuació** — afegeix la cançó a la part superior de la cua del reproductor.
- **Reproduir més tard** — afegeix la cançó a la part inferior de la cua del reproductor.
- **Afegir a la llista de reproducció** — afegeix la cançó a una llista de reproducció.
- **Afegir a favorits** — marca la cançó com a favorita per a un accés ràpid.
- **Descarregar** — desa la cançó als fitxers locals. Apareix a la pestanya **Fitxers locals** i a la secció **Fitxers en aquesta aplicació**.
- **Editar etiquetes d'àudio** — obre l'editor d'etiquetes d'àudio integrat per corregir metadades que falten; tingueu en compte que això alterarà la cançó al vostre emmagatzematge.
- **Mostrar en carpeta** — revela la carpeta on s'emmagatzema el fitxer d'àudio.
- **Mostrar al Finder** — per als fitxers importats des del vostre Mac, aquesta acció revela la carpeta on es troba el fitxer d'àudio al Mac.
- **Obrir amb** — exporta el fitxer d'àudio a una altra app.
- **Eliminar de l'emmagatzematge al núvol** — elimina el fitxer tant de la biblioteca musical com de l'emmagatzematge al núvol. **Aquesta acció és irreversible.**
- **Eliminar de la biblioteca** — elimina la cançó de la vostra biblioteca musical, però el fitxer roman a l'emmagatzematge. Si la sincronització automàtica està activada i el fitxer existeix a l'emmagatzematge remot, tornarà a aparèixer a la vostra biblioteca després d'una operació de sincronització.

### Per a Col·leccions de Cançons

Per a col·leccions de cançons com Àlbums, Artistes, Gèneres o Compositors, el menú d'opcions inclou les accions següents.

- **Reproduir tot** — substitueix la cua del reproductor per cançons de la col·lecció seleccionada.
- **Reproduir a continuació** — afegeix les cançons d'aquesta col·lecció a la part superior de la cua del reproductor.
- **Reproduir més tard** — afegeix les cançons d'aquesta col·lecció a la part inferior de la cua del reproductor.
- **Afegir a la llista de reproducció** — inclou les cançons d'aquesta col·lecció en una llista de reproducció, amb l'opció de crear-ne una de nova.
- **Activar el mode sense connexió** — descarrega les cançons d'aquesta col·lecció als fitxers locals. Els fitxers apareixen a la pestanya **Fitxers locals** i a la secció **Fitxers en aquesta aplicació**. Si s'afegeixen nous elements a la col·lecció al servidor, es descarregaran automàticament.
- **Editar imatge** — canvia la portada de l'àlbum per a la col·lecció de cançons.
- **Afegir a l'arxiu** — agrupa tota la col·lecció en un sol fitxer ZIP per a una còpia de seguretat o transferència fàcil (funció Premium).
- **Exportar la llista** — exporta la col·lecció a M3U, CSV o TXT per usar-la en altres reproductors o per arxivar.
- **Eliminar de la biblioteca** — elimina la col·lecció de cançons de la vostra biblioteca musical. Aquesta acció no elimina els fitxers reals de l'emmagatzematge. Si la sincronització automàtica està activada i els fitxers existeixen a l'emmagatzematge remot, tornaran a aparèixer a la vostra biblioteca després d'una operació de sincronització.

## Mode de Selecció

Podeu activar el mode de selecció usant el botó Més accions a la cantonada superior dreta. En aquest mode, podeu seleccionar múltiples pistes alhora i realitzar accions per lots — afegir a la llista de reproducció, marcar com a favorit, eliminar de la biblioteca, descarregar i més.

## Detall de l'Àlbum

Quan obriu les seccions Artista, Artista d'àlbum o Compositor, podeu veure un commutador per a Cançons / Tots els àlbums / Àlbums exclusius / Àlbums en solitari.

- **Cançons** — mostra totes les cançons on aquest Artista / Artista d'àlbum / Compositor apareix a les etiquetes d'àudio.
- **Tots els àlbums** — mostra àlbums de recopilació i tots els àlbums on l'artista és present.
- **Àlbums exclusius** — mostra àlbums on l'artista especificat és l'únic artista amb aquell nom d'àlbum.
- **Àlbums en solitari** — mostra àlbums on només apareixen pistes de l'artista especificat, fins i tot si altres artistes tenen àlbums amb el mateix nom.

Això és especialment útil per netejar les compilacions 'Artistes diversos' desordenades en biblioteques grans.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Pantalla de detall d'àlbum de Flacbox" image="/docs/guide/flacbox/img/media-library-album-details-screen.webp" >}}
{{< /cards >}}

## Configuració

Toqueu Més accions → Configuració per configurar les preferències de la vostra biblioteca musical.

### Escaneig de metadades

Quan afegiu pistes a la biblioteca, el lector de metadades comença a treballar. Aquest procés en segon pla llegeix totes les metadades de les vostres pistes i les organitza per Artista, Àlbum, Gènere i Compositor. Podeu ajustar la velocitat de lectura de metadades per carregar dades més ràpid — tingueu en compte que una lectura més ràpida usa més energia. També podeu desactivar el lector de metadades completament i mostrar noms de fitxers en lloc de la informació d'etiquetes.

Importantment, el lector de metadades només actualitza les metadades a la vostra biblioteca musical i no altera els fitxers emmagatzemats al vostre compte al núvol o emmagatzematge local. Si desitgeu editar metadades per a fitxers d'àudio, podeu fer-ho usant l'editor d'etiquetes integrat, que podeu activar des de l'acció corresponent al menú d'opcions.

### Modes Disponibles per al Lector de Metadades

- **Desactivat** — el lector de metadades està apagat i es mostren noms de fitxers en lloc de dades d'etiquetes d'àudio.
- **Cançó actual** — l'aplicació llegeix metadades només per a la cançó que s'està reproduint. Useu aquesta opció si teniu una connexió de xarxa lenta per evitar que el lector de metadades enviï moltes peticions al servidor al núvol, cosa que pot causar interrupcions de la reproducció.
- **Cua de reproducció** — l'app llegeix metadades per a totes les cançons a la cua del reproductor d'àudio.
- **Biblioteca** — l'app llegeix metadades per a totes les cançons de la biblioteca musical.

Quan el commutador **Escaneig en segon pla** està activat, el lector de metadades continua treballant en mode segon pla. Tingueu en compte que si l'app consumeix molta energia durant la reproducció d'àudio, el sistema operatiu iOS pot suspendre-la.

Per tant, si teniu una gran col·lecció de música, és aconsellable usar la versió d'escriptori de l'aplicació per a la sincronització de metadades. Podeu usar la funció de Còpia de seguretat i restauració als ajustos de l'app per transferir la biblioteca sincronitzada de l'escriptori al mòbil.

Quan l'opció **Normalitzar la codificació de les metadades** està activada, l'app normalitza automàticament la codificació de metadades per a totes les cançons de la biblioteca musical. Això corregeix problemes on la codificació de les etiquetes d'àudio està trencada (com ara després d'editar fitxers en un Windows PC) i evita que apareguin caràcters incorrectes a la informació de la pista.

L'acció **Tornar a carregar metadades** marca cada fitxer de la vostra biblioteca musical com que li falten metadades, desencadenant que el lector de metadades actualitzi cada registre.

Toqueu **Iniciar l’escaneig de metadades** per iniciar el lector manualment. El progrés de l'operació es mostra a continuació.

### Escaneig de l’emmagatzematge al núvol

La sincronització de música en línia automàtica us permet afegir pistes dels serveis al núvol connectats a la biblioteca musical automàticament. Per activar aquesta funció, aneu a Configuració → Biblioteca → Escaneig de l’emmagatzematge al núvol i seleccioneu **Carpetes al núvol**.

Amb aquesta opció activada, l'aplicació escaneja totes les carpetes seleccionades, identifica els fitxers d'àudio compatibles i els integra perfectament a la vostra biblioteca. Podeu iniciar o aturar l'escaneig tocant **Iniciar escaneig** o **Aturar l’escaneig**.

La sincronització de música en línia opera exclusivament quan l'app està en primer pla, cosa que significa que sincronitzar una biblioteca gran pot portar una mica de temps. Per accelerar el procés, deixeu l'app oberta, connecteu el dispositiu a una font d'alimentació i activeu Finestra → Evitar el bloqueig de pantalla als ajustos de l'aplicació.

Alternativament, podeu realitzar la sincronització de música en línia a la versió d'escriptori de l'app i transferir la biblioteca musical a la versió iOS usant la funció Còpia de seguretat i restauració.

També podeu configurar amb quina freqüència voleu escanejar les vostres carpetes al núvol amb **Interval d’escaneig**. Si configureu l'interval a Immediatament, la sincronització en línia s'iniciarà cada vegada que obriu l'aplicació.

### Sincronització offline

Les carpetes sincronitzades sense connexió es configuren a Configuració → Gestor de fitxers, i les carpetes locals s'escanegen a Configuració → Biblioteca → Escaneig de l’emmagatzematge local.

#### Carpetes sincronitzades sense connexió

Quan feu que una carpeta al núvol estigui disponible offline (via el menú Més accions), apareix a la secció Fitxers locals → Carpetes sense connexió. L'app descarrega el seu contingut al vostre dispositiu. Si feu canvis a la carpeta al núvol — com afegir, eliminar o actualitzar fitxers — l'app detecta aquests canvis i actualitza la còpia local automàticament.

En aquesta pantalla, podeu iniciar manualment la sincronització de la carpeta offline, revelar la carpeta offline a la seva carpeta contenidora i desactivar el mode offline per a la carpeta. Desactivar el mode offline elimina totes les còpies locals dels fitxers del vostre dispositiu.

#### Interval de sincronització de les carpetes sense connexió

Podeu establir l'interval de temps per a quant sovint l'app ha de comprovar les modificacions de les carpetes offline.

#### Escaneig de les carpetes locals

Toqueu **Iniciar escaneig** per escanejar totes les carpetes locals ubicades al directori Documents de l'aplicació per trobar fitxers d'àudio compatibles. Tots aquests fitxers locals s'afegeixen perfectament a la vostra biblioteca musical. Els fitxers locals ubicats al vostre dispositiu però fora d'aquesta aplicació s'han d'afegir a la biblioteca musical manualment, ja que l'app no té accés als fitxers fora del directori Documents de l'aplicació a causa de les restriccions de seguretat de iOS / macOS.

#### Important

És aconsellable iniciar periòdicament la sincronització de música offline per mantenir la vostra biblioteca musical actualitzada amb els vostres fitxers locals.

### Personalització

En aquesta secció, podeu configurar l'estil de la pantalla de la biblioteca musical per adaptar-lo a les vostres preferències. Hi ha dues opcions disponibles: Menú senzill i Menú amb pestanyes. També podeu activar o desactivar la visualització de portades d'àlbum a les pantalles de detall d'àlbum.

### Portades d'Àlbum

Aquí podeu configurar com l'aplicació carrega i emmagatzema les portades d'àlbum.

- **Tipus de xarxa** — trieu Wi-Fi o Wi-Fi i dades mòbils per a les descàrregues de portades.
- **Carregar portades d'àlbums per a fitxers en línia** — quan està activat, es carreguen les portades d'àlbum incrustades per als fitxers emmagatzemats al núvol. Pot usar dades de xarxa addicionals.
- **Cercar a la carpeta** — quan està activat, si una pista no té portada incrustada, l'app busca imatges JPEG o PNG a la mateixa carpeta i les usa com a portada d'àlbum.
- **Qualitat** — trieu la qualitat de les portades d'àlbum emmagatzemades al vostre dispositiu.
- **Mostrar en carpeta** — obre la carpeta on s'emmagatzemen les portades d'àlbum a la memòria cau perquè pugueu gestionar-les o fer-ne còpies de seguretat.
- **Eliminar tot** — elimina les portades d'àlbum de la memòria cau per alliberar espai d'emmagatzematge i forçar l'app a tornar-les a carregar per demanda.

Per defecte, l'app comprova si hi ha portades d'àlbum incrustades a les vostres pistes i les mostra si estan disponibles. Si no hi ha portades incrustades i l'opció **Cercar a la carpeta** està activada, l'app comprova la carpeta contenidora per a imatges JPEG o PNG i les usa com a portada d'àlbum per a totes les pistes d'aquella carpeta.

### Llistes de reproducció

Podeu activar l'opció d'afegir la mateixa cançó a una llista de reproducció dues vegades. Per defecte, aquesta opció està desactivada.

### Recents

Podeu gestionar la vostra llista de cançons reproduïdes recentment.

- **Eliminar llista** — elimina tota la llista de cançons reproduïdes recentment.
- **Nombre d’elements de la llista** — estableix el nombre d'elements que apareixen a la llista.
- **Exportar la llista** — exporta la vostra llista de cançons reproduïdes recentment a M3U, CSV o TXT. Hi ha instruccions detallades disponibles [aquí](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Favorits

Podeu gestionar la llista de les vostres cançons favorites.

- **Edició simultània** — quan està activat, afegir una cançó als favorits l'afegeix tant a la biblioteca musical com a la secció de fitxers alhora.
- **Eliminar llista** — elimina tota la llista de cançons favorites.
- **Exportar la llista** — similar a Recents, exporta la llista de favorits a M3U, CSV o TXT.

### Eliminar biblioteca

Aquesta acció esborrarà la base de dades de la biblioteca musical, però deixarà els fitxers de música intactes a l'emmagatzematge.

### Elements per pàgina

Per defecte, l'aplicació usa paginació per reduir el temps de càrrega de contingut i mantenir les biblioteques grans amb resposta. No obstant això, podeu desactivar aquesta opció i permetre que l'aplicació carregui totes les dades disponibles alhora. Per fer-ho, obriu els ajustos de l'aplicació, desplaceu-vos fins a Personalització → Elements per pàgina i trieu Tots els elements.
