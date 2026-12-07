---
title: "Exporteu el vostre historial d'escolta complet d'Evermusic i Flacbox a Last.fm"
date: 2024-01-30
description: "Apreneu a exportar el vostre historial de música d'Evermusic i Flacbox i pujar-lo a Last.fm utilitzant fitxers CSV i l'eina Last.fm Scrubbler per a Windows."
keywords: ["evermusic", "flacbox", "lastfm", "historial de música", "scrobbling", "exportar pistes", "csv", "scrubbler"]
tags: ["evermusic", "flacbox", "recents", "lastfm", "exportar", "scrobbler"]
readingTime: 5
---

{{< ls-author-byline >}}


**Resum:** Exporteu el vostre historial d'escolta d'Evermusic o Flacbox com a fitxer CSV, després pugeu-lo a Last.fm utilitzant l'eina gratuïta Last.fm-Scrubbler-WPF a Windows. L'scrobbling automàtic també està disponible de forma nativa a ambdues aplicacions.

**Actualització:** L'scrobbling automàtic ja està disponible! Més informació aquí: [/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm)

L'scrobbling és una manera senzilla de desar automàticament detalls bàsics com el títol i l'artista de la cançó que esteu reproduint en un servei en línia. Més tard, podeu revisar el vostre historial d'escolta.

[Last.fm](https://www.last.fm/home), impulsat per un sistema de recomanació musical anomenat Audioscrobbler, ofereix aquest servei de forma gratuïta. Crea un perfil detallat del vostre gust musical enregistrant les pistes que escolteu, ja siguin d'estacions de ràdio per internet, del vostre ordinador o de diversos dispositius de música portàtils. Podeu visitar el lloc web més tard per rebre recomanacions de nous artistes o àlbums que s'adaptin al vostre gust musical.

Podeu pujar el vostre historial d'escolta a [Last.fm](http://Last.fm) des de les aplicacions Evermusic i Flacbox utilitzant una eina gratuïta, i us guiarem a través de com fer-ho.

Obriu la secció 'Biblioteca' de l'aplicació i desplaceu-vos fins a la secció 'Accés ràpid'. Toqueu l'element del menú 'Recents'.

![pantalla de la biblioteca de música](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_515ff6fa1fa447d29da56f0998302e4e~mv2.png)

A la pantalla 'Recents' toqueu el botó 'Més' a la cantonada superior dreta per activar el menú 'Més accions'. Toqueu l'element del menú 'Exportar la llista'.

![pantalla de recents](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_762ce17498ed43d2a4402ef0d1fd250b~mv2.png)

A la pantalla 'Seleccioneu el format de fitxer' teniu la possibilitat de seleccionar el format del fitxer de destinació. Opcions disponibles - CSV, TXT, M3U.

![pantalla de selecció de format de fitxer](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_589bfdb833c24877a1c8e3f13d6830fa~mv2.png)

CSV: Significa Valors Separats per Comes, perfecte per organitzar les vostres dades en un format de taula ordenat. Al fitxer de destinació, trobareu paràmetres com Nom de l'Artista, Nom de l'Àlbum, Nom de la Pista, Marca de Temps (l'hora en què vau escoltar les pistes), Nom de l'Artista de l'Àlbum i Durada de la Pista.

TXT: Aquí parlem d'un fitxer de text pla. És simple i directe, amb paràmetres que inclouen Nom de l'Artista, Nom de l'Àlbum, Nom de la Pista i Durada.

M3U: Aquest format és essencialment el referent per crear llistes de reproducció. És genial perquè podeu exportar la vostra llista de cançons i gaudir de les vostres pistes en qualsevol dispositiu, fins i tot si no teniu els fitxers originals (sempre que seleccioneu l'opció d'URL absolut per als fitxers multimèdia). Al fitxer de sortida, trobareu paràmetres com Durada, Nom de l'Artista, Nom de la Pista i Ubicació del Fitxer Multimèdia.

Per a la nostra tasca, seleccionar CSV és el camí a seguir. Utilitzarem aquest fitxer amb el programari gratuït Last.fm-Scrubbler-WPF per pujar el nostre historial d'escolta al servei [Last.fm](http://Last.fm). Simplement trieu CSV i premeu el botó 'Exportar'.

![pantalla d'exportació completada](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_fb3fcd41b94b468c955283c9e64a5ccd~mv2.png)

Després de completar l'exportació, simplement toqueu el botó 'Mostrar fitxer', i l'aplicació revelarà el fitxer creat a la vostra carpeta de documents. Després, toqueu el botó 'Més accions' al costat del nom del fitxer i seleccioneu l'opció 'Obrir amb' del menú. El nostre següent pas és copiar el fitxer exportat al vostre ordinador d'escriptori. Podeu fer-ho fàcilment seleccionant l'opció AirDrop del menú 'Obrir amb'.

![més accions per al fitxer exportat](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_f536f740deec4cefbcd90fa5c2c3a492~mv2.png)

A continuació, utilitzarem un client [Last.FM](http://Last.FM) gratuït de codi obert que només està disponible a la plataforma Windows. Aquest client us permet actualitzar eficientment el vostre historial d'escolta a [Last.FM](http://Last.FM) utilitzant el fitxer CSV que acabem d'exportar.

Ara, si no esteu utilitzant un ordinador amb Windows, no us preocupeu. Podeu accedir a aquest client instal·lant VirtualBox al vostre Mac i utilitzant el fitxer d'imatge oficial de l'entorn de desenvolupament de Windows.

Aquí teniu el que heu de fer:

- Instal·leu VirtualBox des del següent enllaç: [Descarregar VirtualBox](https://www.virtualbox.org/wiki/Downloads)

- Descarregueu i instal·leu l'entorn de desenvolupament de Windows des d'aquest enllaç: [Entorn de desenvolupament de Windows](https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/)

Al vostre ordinador amb Windows (o l'aplicació VirtualBox amb la imatge de desenvolupament de Windows) descarregueu i instal·leu [Last.fm-Scrubbler-WPF](https://github.com/SHOEGAZEssb/Last.fm-Scrubbler-WPF) - programari gratuït de codi obert disponible a GitHub. Hem provat la versió 1.28 que podeu descarregar aquí: [https://github.com/SHOEGAZEssb/Last.fm-Scrubbler-WPF/releases/tag/B1.28](https://github.com/SHOEGAZEssb/Last.fm-Scrubbler-WPF/releases/tag/B1.28)

![pàgina de descàrrega de Last.fm-Scrubbler-WPF](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_5d6c84d8bdee485f897aa22586a57f55~mv2.png)

A la secció 'Assets' toqueu [Last.fm-Scrubbler-WPF-Beta-1.28.zip](http://Last.fm-Scrubbler-WPF-Beta-1.28.zip) per descarregar l'arxiu d'instal·lació. Descomprimiu el fitxer descarregat i obriu la carpeta descomprimida.

- IMPORTANT

Aquesta aplicació encara està en fase beta. Els creadors de l'aplicació no han fet moltes proves. Recomanen provar l'scrobbling a un compte de prova primer i veure si les coses que voleu fer scrobble funcionen correctament. Especialment si feu scrobble de moltes pistes alhora. Si us plau, tingueu cura amb els vostres comptes.

Executeu Last.fm-Scrubbler-WPF.exe

![Last.fm-Scrubbler-WPF](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_a6d8eb1310c34e19a51479af6687e010~mv2.png)

A la pantalla principal de l'aplicació, simplement toqueu 'No connectat', situat a la cantonada inferior esquerra, per activar la pantalla 'Afegir compte'.

![pantalla d'afegir compte](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_131ab8d5992246e2b34e52e9524123e2~mv2.png)

Introduïu les vostres credencials d'inici de sessió.

![pantalla d'introducció de credencials](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_6886c14a62e5476f8119c7402d45ec0c~mv2.png)

Toqueu el botó 'Iniciar sessió' per afegir el vostre compte.

![Toqueu el botó Iniciar sessió per afegir el vostre compte.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_df441de5f5724852bf19fdbfa8642db4~mv2.png)

Obriu la pestanya 'File Parse Scrobbler' per començar a importar el fitxer CSV des de l'aplicació Evermusic.

![Obriu la pestanya File Parse Scrobbler per començar a importar el fitxer CSV des de l'aplicació Evermusic.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_ed50cac3149741c59ebccf65dc03843a~mv2.png)

Trieu 'Parser: CSV' i toqueu el botó 'Configuració'.

A la següent pantalla, podeu triar l'ordre dels paràmetres del vostre fitxer CSV.

Els camps individuals poden estar tancats entre cometes i HAN d'estar tancats entre cometes si el camp conté qualsevol dels delimitadors establerts. Per exemple:

"ArtistWith, CommaInTheName", Album, Track, 06/13/2016 19:54, AlbumArtist, 00:02:33

Així que deixeu totes les configuracions per defecte, l'únic que heu de canviar és activar la casella de selecció al camp 'Has Fields Enclosed In Quotes'.

Toqueu 'Desar i tancar' per aplicar els canvis.

![triar l'ordre dels paràmetres del vostre fitxer CSV.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_fd30ebaa4ef547b08e5314c6d44c9fc7~mv2.png)

L'scrobbling d'anàlisi de fitxers té dos modes. Es poden canviar amb el ComboBox 'Scrobbling Mode'.

Mode Normal: En aquest mode, les pistes es faran scrobble amb la marca de temps de l'scrobble analitzat. Només els scrobbles més recents de 14 dies es poden fer scrobble.

Mode d'Importació: En aquest mode, les pistes es faran scrobble amb la marca de temps calculada a partir del 'Temps de Finalització' i la durada seleccionada entre cada pista. Això permet fer scrobble de les pistes fins i tot si la marca de temps de l'scrobble analitzat és més antiga de 14 dies. Per tant, la primera pista (la de dalt) del fitxer CSV es farà scrobble amb el 'Temps de Finalització'.

Trieu un fitxer CSV prèviament generat des de l'aplicació Evermusic al camp 'File:' i toqueu 'Parse'. En alguns casos, podeu veure una alerta d'error dient que alguns scrobbles no s'han pogut analitzar. Està bé si teniu algunes pistes sense metadades completes com el Nom de l'Artista.

![alguns scrobbles no s'han pogut analitzar](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_7b7b485f106c4fbe8287c82b65b0cf32~mv2.png)

Toqueu el botó 'Seleccionar tot' per seleccionar totes les pistes analitzades.

![Toqueu el botó Seleccionar tot per seleccionar totes les pistes analitzades.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_8364b0734ea44375a1906de2a6a5391f~mv2.png)

Toqueu el botó 'Previsualitzar' per comprovar tots els canvis que es publicaran al servidor.

![Toqueu el botó Previsualitzar per comprovar tots els canvis que es publicaran al servidor.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_c02268681c6e4b51aa7e48e178d34be0~mv2.png)

Toqueu el botó 'Scrobble' per pujar tots els canvis al servidor.

![Toqueu el botó Scrobble per pujar tots els canvis al servidor.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_5e1aeac472344d1899c8103b04922a7e~mv2.png)

Anteriorment, Last.fm-Scrubbler-WPF no tenia un límit d'scrobbles per dia. Això ha canviat ja que algunes persones van utilitzar Scrubbler per fer scrobble de tantes pistes que va causar problemes a la pàgina de Last.fm. El límit d'scrobbling és actualment de 2800 scrobbles per dia. Quan intenteu fer scrobble de més, rebreu un missatge d'error. Hi ha plans per afegir una 'cua d'scrobbling', de manera que si necessiteu fer scrobble de més de 2800 pistes, s'afegiran a una cua i es faran scrobble automàticament després d'un temps. Podeu comprovar quants scrobbles us queden a la vista de selecció d'usuari.

Un cop tots els registres s'han pujat amb èxit al servidor, veureu un missatge a la part inferior de la finestra de l'aplicació confirmant: 'Scrobble de les pistes seleccionades completat amb èxit.'

![Scrobble de les pistes seleccionades completat amb èxit.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_c7c943f9994741eabbbab49de8ed6380~mv2.png)

Ara podeu obrir el vostre perfil a la pàgina de [Last.fm](http://Last.fm) i comprovar tots els canvis.

![el vostre perfil a la pàgina de Last.fm](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_1c065f759f624deea69a814e1b72c8bf~mv2.png)

## Preguntes freqüents

{{% ls-details title="Puc fer scrobbling automàticament sense exportar fitxers CSV?" closed="true" %}}
Sí. Tant Evermusic com Flacbox ara admeten l'scrobbling automàtic a Last.fm. Consulteu la guia: [Com fer scrobble a Last.fm](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm).
{{% /ls-details %}}

{{% ls-details title="Què passa si el meu CSV té pistes de més de 14 dies?" closed="true" %}}
Utilitzeu el Mode d'Importació a Last.fm-Scrubbler-WPF. Recalcula les marques de temps a partir del Temps de Finalització, permetent-vos fer scrobble de les pistes independentment de la seva data original.
{{% /ls-details %}}

{{% ls-details title="No tinc un ordinador amb Windows. Puc utilitzar Last.fm-Scrubbler?" closed="true" %}}
Sí. Instal·leu VirtualBox al vostre Mac i descarregueu la imatge gratuïta de l'entorn de desenvolupament de Windows de Microsoft. Executeu Last.fm-Scrubbler-WPF dins de la màquina virtual.
{{% /ls-details %}}

{{% ls-details title="Per què no s'analitzen alguns scrobbles?" closed="true" %}}
Les pistes que no tenen metadades essencials (com el nom de l'artista) no es poden analitzar. Això és esperat i no afecta les altres pistes del fitxer.
{{% /ls-details %}}

{{% ls-details title="Hi ha un límit diari d'scrobbling?" closed="true" %}}
Sí. Last.fm-Scrubbler-WPF permet fins a 2.800 scrobbles per dia. Si necessiteu fer-ne més, dividiu el procés en diversos dies.
{{% /ls-details %}}
