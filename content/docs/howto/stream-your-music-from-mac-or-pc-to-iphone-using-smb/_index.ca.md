---
title: "Reproduïu la vostra música des de Mac o PC a l'iPhone amb SMB"
description: "Apreneu com reproduir la vostra col·lecció de música des de Mac o Windows PC al vostre iPhone o iPad amb Evermusic i el protocol SMB. Una guia senzilla pas a pas per connectar i gaudir de l'àudio sense sincronitzar."
date: 2016-05-29
readingTime: 3
tags: ["cloud", "streaming", "computer", "mp3", "file", "downloader", "manager", "pc", "mac", "sharing", "windows", "smb"]
keywords: ["reproduir música de Mac a iPhone", "streaming àudio SMB iOS", "configuració Evermusic SMB", "connectar música PC iPhone", "compartir música Mac iOS", "streaming fitxers SMB Windows", "accés Evermusic carpetes PC"]
---

{{< ls-author-byline >}}


**Resum:** Utilitzeu l'aplicació Evermusic per a iPhone o iPad per reproduir música des del vostre Mac o Windows PC a través de la vostra xarxa local amb SMB. Sense sincronització, sense còpies -- simplement activeu la compartició de fitxers al vostre ordinador, connecteu-vos a l'aplicació i reproduïu. La configuració triga menys de 5 minuts.

Us esteu ofegant en un mar de música al vostre MAC o PC i voleu gaudir-ne sense complicacions al vostre iPhone o iPad? No busqueu més que Evermusic. Amb Evermusic, és increïblement senzill connectar el vostre ordinador utilitzant el protocol SMB i reproduir les vostres melodies preferides sense preocupar-vos per ocupar espai addicional al dispositiu o lidiar amb problemes de sincronització. Aquí teniu una guia pas a pas per començar:

## Pas 1: Activeu el protocol SMB al vostre ordinador

![Evermusic - Suport SMB - Pantalla de compartició de Mac](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_4c8f67e6cad0498080909244213f84af~mv2.png)

### Si utilitzeu MAC

- Obriu Preferències del Sistema -> Compartició.
- Activeu el servei de Compartició de Fitxers.
- A la secció "Carpetes compartides", afegiu la vostra carpeta de música, seleccioneu un usuari i establiu els nivells de permisos (Lectura i Escriptura o Només Lectura).
- Per a més comoditat, podeu seleccionar "Tothom: Només Lectura" per a la carpeta de música, fent-la fàcilment accessible a Evermusic.
- No oblideu recordar la URL del vostre ordinador (smb://192.168.xx.xx) per als passos següents.

![Evermusic - Suport SMB - Pantalla de compartició de fitxers](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_32c05fd0930a4ec28256afe40c0ba8a5~mv2.png)

- Toqueu "Opcions" i activeu "Compartir fitxers i carpetes amb SMB."
- Activeu "Compartició de fitxers de Windows" per als comptes disponibles.

![Evermusic - Suport SMB - Pantalla de compartició de fitxers i carpetes](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_26acaa067aae40788465c1698b0458dc~mv2.png)

### Si utilitzeu un Windows PC

![Evermusic - Suport SMB - Compartir fitxers a Windows](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_c503c5d0d1f44daeb14d5a4cadfe9ac2~mv2.png)

- Feu clic dret a la vostra carpeta de música.
- Seleccioneu "Propietats."
- Obriu la pestanya "Compartició."
- Feu clic a "Compartir..."
- Trieu les persones amb qui voleu compartir i establiu els seus nivells de permisos.
- Com amb MAC, podeu optar per "Tothom: Lectura" per a la carpeta de música seleccionada.
- Feu clic a "Fet" per desar la configuració.

![Evermusic - Suport SMB - Carpeta compartida a Windows](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_350e2dca694b41bcade8f455acc4e481~mv2.png)

## Pas 2: Afegiu el vostre ordinador automàticament

- Ara, obriu Evermusic i aneu a la pestanya "Connexions" ("Xarxa" si utilitzeu una versió antiga de l'aplicació).
- Si veieu el vostre ordinador després de tocar "Dispositius disponibles" a la secció "Xarxa local" ("Recursos compartits disponibles" si utilitzeu una versió antiga de l'aplicació) i heu seleccionat "Tothom: Només Lectura" al pas anterior, simplement toqueu el vostre ordinador i es connectarà automàticament.
- Si això no passa, podeu afegir el vostre ordinador manualment.

![Evermusic - Suport SMB - Pantalla de connexió de compte](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_b1a1b89d7756458c952957fc2dd05582~mv2.jpg)

## Pas 3: Afegiu el vostre ordinador manualment

- Toqueu "Connectar un emmagatzematge al núvol" ("Afegir compte" si utilitzeu una versió antiga de l'aplicació)
- Seleccioneu "SMB" de la llista de servidors disponibles a la pantalla següent.
- A la pantalla de configuració "SMB":
  - Introduïu la URL del servidor amb la ruta de la carpeta compartida. Podeu introduir el nom del servidor o la IP del servidor. Per exemple:
  
    ```
    smb://ameleshko.local/Music/
    smb://192.168.0.102/Music/
    smb://192.168.0.102/
    ```
  
  - Introduïu el vostre Usuari i Contrasenya o deixeu aquests camps en blanc si heu seleccionat "Tothom: Només Lectura" al pas anterior.
  - El camp "WORKGROUP" és opcional i s'ha d'utilitzar si teniu un domini Active Directory.

![Evermusic - Suport SMB - Pantalla d'introducció de credencials](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_9e043c2fa28d4932a7e7fb7e01df6923~mv2.jpg)

Un cop hàgiu connectat el vostre compte SMB, apareixerà a la secció "Emmagatzematge al núvol" ("Comptes"). Obriu el compte connectat tocant-lo, navegueu fins a la carpeta de música i toqueu qualsevol fitxer d'àudio per iniciar el reproductor.

![Evermusic - Suport SMB - Pantalla d'obrir carpeta connectada](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_d517e0d9a8ae4d5d973f0b42e396dc71~mv2.jpg)

Gaudiu de la vostra col·lecció de música sense problemes al vostre iPhone o iPad amb Evermusic.

![Evermusic - Suport SMB - Pantalla del reproductor d'àudio](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_fa2058e0ed9d48e0921b7229e5747f02~mv2.jpg)

## Pas 4: Solució alternativa per a SMB2

Si trobeu problemes navegant per carpetes o reproduint fitxers que contenen símbols especials (com ü, ö, é), això pot estar relacionat amb el protocol SMB2. Estem treballant activament per resoldre aquest problema.

Com a solució temporal, si us plau proveu d'activar SMB 1 al vostre servidor i a la configuració de l'aplicació. Alternativament, podeu connectar-vos al vostre servidor SMB utilitzant el menú d'obertura de fitxers del sistema. Aquí teniu com:

1. Navegueu a "Fitxers locals."
2. Desplaceu-vos cap avall fins a la secció "Fitxers en aquest dispositiu" i toqueu "Obrir els fitxers..." o "Obrir les carpetes..."
3. Localitzeu el vostre servidor i seleccioneu els fitxers o carpetes que necessiteu.
4. Toqueu "Obrir" per confirmar la vostra selecció.

## Pas 5: Solució alternativa amb WebDAV

A més, podeu provar de connectar-vos al vostre NAS utilitzant els protocols WebDAV o DLNA si són compatibles.

Seguint aquests passos, podeu evitar els problemes relacionats amb símbols especials als noms de fitxers i continuar gaudint dels vostres fitxers multimèdia.

P.D. També podeu transferir fitxers d'àudio del vostre MAC/PC al vostre iPhone utilitzant la Compartició de Fitxers d'iTunes i reproduir fitxers d'àudio locals. Apreneu més sobre aquesta funció a la nostra guia: [Com reproduir fitxers d'iTunes a l'iPhone](/docs/howto/how-to-play-local-itunes-files-on-my-iphone).

## Preguntes freqüents

{{% ls-details title="Puc reproduir música del meu PC al meu iPhone sense iTunes?" closed="true" %}}
Sí. Evermusic es connecta al vostre PC via SMB a la vostra xarxa Wi-Fi local. No cal iTunes. Simplement activeu la compartició de fitxers al vostre PC i connecteu-vos a l'aplicació.
{{% /ls-details %}}

{{% ls-details title="El streaming SMB utilitza dades mòbils?" closed="true" %}}
No. SMB funciona a través de la vostra xarxa Wi-Fi local. No cal connexió a Internet ni dades mòbils.
{{% /ls-details %}}

{{% ls-details title="Quins formats d'àudio suporta Evermusic via SMB?" closed="true" %}}
Evermusic suporta MP3, FLAC, AAC, WAV, AIFF, OGG, WMA, ALAC i altres formats d'àudio comuns. Els fitxers es reprodueixen directament des del recurs compartit SMB.
{{% /ls-details %}}

{{% ls-details title="Puc reproduir música des d'un NAS al meu iPhone?" closed="true" %}}
Sí. Si el vostre NAS suporta SMB (la majoria ho fan, incloent Synology, QNAP i WD My Cloud), podeu connectar-vos-hi utilitzant els mateixos passos d'aquesta guia.
{{% /ls-details %}}

{{% ls-details title="He de mantenir el meu ordinador encès mentre reprodueixo?" closed="true" %}}
Sí. Com que Evermusic reprodueix els fitxers directament des del vostre ordinador, ha d'estar encès i connectat a la mateixa xarxa que el vostre iPhone.
{{% /ls-details %}}

{{% ls-details title="Hi ha un límit de mida de fitxer per al streaming SMB?" closed="true" %}}
No. Evermusic reprodueix fitxers de qualsevol mida via SMB. Els fitxers grans sense pèrdua (FLAC, WAV) funcionen sense problemes.
{{% /ls-details %}}
