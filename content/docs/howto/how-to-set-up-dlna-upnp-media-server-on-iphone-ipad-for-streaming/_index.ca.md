---
title: "Com configurar un servidor multimèdia DLNA/UPnP a l'iPhone i l'iPad per fer streaming"
description: "Convertiu el vostre iPhone o iPad en un servidor multimèdia DLNA/UPnP amb Everdisk i feu streaming de fotos, vídeos i música a un televisor intel·ligent, una consola de jocs, VLC o Kodi per Wi-Fi. Configuració completa i com connectar-vos des de televisors Samsung, LG i Sony, Windows, Mac, Linux, Android i un altre iPhone."
date: 2026-09-19
tags: ["everdisk", "dlna", "upnp", "servidor multimèdia", "streaming", "televisor intel·ligent", "iphone", "ipad", "wifi"]
keywords: ["servidor DLNA iPhone", "servidor UPnP iPad", "com configurar DLNA a l'iPhone", "streaming a televisor intel·ligent des de l'iPhone", "servidor multimèdia DLNA iOS", "streaming de vídeos al televisor sense cable", "reproduir fotos de l'iPhone al televisor", "DLNA televisor Samsung iPhone", "DLNA televisor LG iPhone", "DLNA Sony Bravia iPhone", "VLC DLNA iPhone", "servidor multimèdia Kodi DLNA", "servidor multimèdia UPnP AV iOS", "streaming de música al televisor des de l'iPhone", "app servidor multimèdia iPhone"]
readingTime: 9
---

{{< ls-author-byline >}}

DLNA (també anomenat UPnP AV) és el treballador discret que hi ha darrere de la majoria de televisors intel·ligents. És un llenguatge compartit que permet que un televisor o un reproductor multimèdia trobi una biblioteca de mitjans a la mateixa Wi-Fi i hi reprodueixi, sense res a instal·lar al televisor. Si el vostre iPhone o iPad pot fer de biblioteca, les vostres fotos, vídeos i música apareixen soles a la gran pantalla.

Aquesta guia mostra com convertir el vostre iPhone o iPad en un servidor multimèdia DLNA/UPnP amb [Everdisk](/products/everdisk), i com obrir aquesta biblioteca des d'un televisor intel·ligent, una consola de jocs, VLC, Kodi, un ordinador, un telèfon Android i, fins i tot, un segon iPhone. Tot funciona per la vostra Wi-Fi local, així que no es puja res enlloc.

## Què necessiteu

- Un iPhone o iPad amb [Everdisk](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) instal·lat.
- Un televisor, reproductor o ordinador a la **mateixa xarxa Wi-Fi** que el vostre dispositiu.
- Les fotos, vídeos o música que voleu reproduir, ja al vostre iPhone (a l'app Fotos, a l'app Música o a la carpeta Documents d'Everdisk).

## Configureu el servidor DLNA a Everdisk

### Pas 1: Trieu què voleu compartir

Obriu Everdisk i aneu a la pestanya **Compartició**. Toqueu **Què compartir** i trieu el vostre contingut:

- Activeu **Permet l'accés a tota la biblioteca de fotos** per compartir cada àlbum, o toqueu **Afegeix fotos** per triar-ne alguns.
- Activeu **Permet l'accés a tota la biblioteca de música** per compartir les vostres cançons, o toqueu **Afegeix cançons** per fer-ne una selecció.
- Afegiu qualsevol carpeta o arxiu amb **Afegeix una carpeta** i **Afegeix un fitxer**. La carpeta Documents de l'app es comparteix per defecte.

Cal que tingueu com a mínim un element seleccionat abans que la compartició pugui començar.

### Pas 2: Activeu Televisor i centre multimèdia (DLNA)

Aneu a **Configuració**, després a **Compartició** i després a **Connexions**. Assegureu-vos que **Televisor i centre multimèdia** està activat. Ho està per defecte i porta l'etiqueta DLNA. Aquest és el servidor que busquen els televisors i reproductors.

### Pas 3: Comenceu a compartir

Torneu a la pestanya **Compartició** i toqueu el botó gran **Inicia**. El vostre dispositiu ara és un servidor multimèdia a la vostra Wi-Fi. Apareix als altres dispositius amb el seu nom amable, el que es mostra com a nom del vostre dispositiu a l'app (una cosa com «Speedy-Hare» fins que el canviïs).

El streaming DLNA sempre està obert, així que no cal introduir cap contrasenya al televisor. Manteniu Everdisk obert a la pantalla mentre mireu, perquè iOS posa en pausa les apps que passen completament a segon pla.

## Reproduïu en un televisor intel·ligent

Aquest és el cas més habitual i normalment triga uns trenta segons.

1. Poseu el televisor a la **mateixa Wi-Fi** que el vostre iPhone.
2. Obriu el reproductor multimèdia integrat del televisor. El nom depèn de la marca: **Media Player**, **Gallery**, **SmartShare** (LG), **AllShare** o **SmartThings** (Samsung), **Content Share** o **SimplyShare**.
3. Busqueu la llista de servidors multimèdia o fonts. El vostre dispositiu hi apareix pel seu nom.
4. Seleccioneu-lo, exploreu les vostres fotos, vídeos o música, i premeu reproduir.

Les miniatures de previsualització apareixen automàticament, així que podeu trobar l'àlbum de vacances o la pel·lícula que voleu sense endevinar-ho.

### Quins televisors funcionen

La majoria de televisors de **Samsung, LG, Sony BRAVIA, Panasonic (firmware VIERA), Philips i Hisense** porten DLNA integrat i funcionen de seguida. **Les consoles PlayStation i Xbox i la majoria de receptors AV** també.

Algunes plataformes no l'inclouen: **els televisors Roku, Amazon Fire TV, Vizio SmartCast i el Google TV senzill** sense una app multimèdia del fabricant. Si el vostre televisor és un d'aquests i no pot trobar el vostre dispositiu, normalment aquesta n'és la raó. En aquests televisors, instal·leu una app reproductora de DLNA com ara VLC o Kodi, o arribeu als vostres arxius a través d'un navegador web amb la [guia de configuració de WebDAV](/docs/howto/how-to-set-up-webdav-server-on-iphone-ipad-for-file-access-and-sharing/).

Algunes marques van mantenir el DLNA en funcionament fins i tot després de treure el logotip oficial de DLNA, així que si sembla que falta, busqueu un dels noms de reproductor multimèdia d'abans.

## Reproduïu a VLC o Kodi a Windows, Mac i Linux

VLC i Kodi són gratuïts, funcionen en tots els sistemes d'escriptori i parlen bé el DLNA. Són la manera fiable d'obrir la vostra biblioteca d'Everdisk en un ordinador.

**VLC (Windows, Mac, Linux):**

1. Obriu VLC.
2. Mostreu la llista de reproducció (a Windows i Linux premeu **Ctrl+L**, a Mac obriu la **Playlist** des del menú Visualització).
3. A la barra lateral, obriu **Universal Plug'n'Play** a Xarxa local.
4. El vostre dispositiu apareix a la llista. Feu-hi clic i trieu un arxiu.

**Kodi (Windows, Mac, Linux):**

1. Aneu a **Videos**, **Music** o **Pictures**, després a **Files** i després a **Add source** (o **Browse**).
2. Trieu **UPnP devices**.
3. Seleccioneu el vostre dispositiu i exploreu la vostra biblioteca.

A Windows també podeu obrir **Windows Media Player**, desplegar **Other Libraries** a la barra lateral, i el vostre dispositiu hi apareixerà.

## Reproduïu a Android

Els telèfons i tauletes Android no tenen un explorador de DLNA del sistema, així que feu servir una app:

- **VLC per a Android**: obriu el menú lateral, toqueu **Local Network** i el vostre dispositiu apareix sota els servidors UPnP.
- **BubbleUPnP** o una app UPnP similar: el vostre dispositiu apareix a la llista de servidors, i aquestes apps també poden enviar la reproducció a un televisor.

## Reproduïu en un altre iPhone o iPad

Dos dispositius, una biblioteca. Suposem que les fotos són al vostre iPhone i les voleu mirar al vostre iPad.

- La ruta més senzilla és la mateixa pestanya **Dispositius** d'Everdisk al segon dispositiu. Funciona com a client DLNA i també com a servidor. Obriu Everdisk a l'iPad, aneu a **Dispositius** i el vostre iPhone apareix sota **Dispositius disponibles**. Toqueu-lo per explorar i reproduir.
- Qualsevol app reproductora de DLNA per a iOS també funciona, com ara VLC o un explorador UPnP. Obriu la seva vista de xarxa local i trieu el vostre iPhone.

## Reproduïu en una consola de jocs

- **PlayStation 5 i 4**: obriu l'app **Media** (Media Gallery), i el vostre dispositiu apareix com un servidor multimèdia que podeu explorar.
- **Xbox**: feu servir una app reproductora de mitjans compatible amb DLNA, i després trieu el vostre dispositiu de la llista de servidors.

## Si el vostre dispositiu no apareix a la llista

Alguns reproductors us permeten afegir un servidor multimèdia per adreça en lloc d'esperar que sigui descobert. A la pantalla **Compartició** d'Everdisk, la targeta DLNA mostra una adreça de descripció del dispositiu que acaba en `/device-desc.xml`. Introduïu aquesta adreça al camp per afegir un servidor del reproductor.

Si encara no apareix, comproveu tres coses: que tots dos dispositius són a la mateixa Wi-Fi (no una xarxa de convidats que bloqueja el trànsit entre dispositius), que Everdisk està obert i la compartició està iniciada, i que **Televisor i centre multimèdia** està activat a Configuració.

## Si un vídeo no es reprodueix

DLNA lliura l'arxiu al televisor tal com és, i el televisor l'ha de poder descodificar. Si un clip es nega a reproduir-se, el seu format probablement no és compatible amb aquell televisor. Dues solucions:

- Obriu **Configuració**, després **Compartició** i després **Vídeos**, i abaixeu la **Qualitat**. Everdisk aleshores converteix el vídeo a un format més compatible mentre fa streaming. (La conversió és una funció Premium.)
- O obriu el mateix arxiu en un navegador web amb l'enllaç del navegador d'Everdisk, que és més tolerant amb els formats.

## Maneres reals com la gent fa servir això

- **Nit de pel·lícula en família.** Els vídeos gravats amb el vostre telèfon es reprodueixen al televisor del menjador sense cap cable ni Apple TV.
- **Fotos de vacances a la gran pantalla.** Obriu la vostra biblioteca de Fotos al televisor i llisqueu pel viatge amb tothom a la sala.
- **Música de fons en una festa.** Apunteu un altaveu DLNA o un receptor AV a la vostra biblioteca de Música i deixeu que soni.
- **Mirar en un televisor d'hotel** que té un reproductor multimèdia, un cop tots dos dispositius siguin a la Wi-Fi de l'habitació.

## Uns quants consells

- Manteniu Everdisk obert mentre feu streaming. Si bloquegeu el telèfon durant molta estona, iOS pot posar en pausa l'app i la reproducció s'atura.
- Connecteu el telèfon a l'electricitat per a sessions llargues de pel·lícula.
- Per al streaming més ràpid, manteniu el **Format** i la **Qualitat** en **Original** a Configuració, i abaixeu-los només si un televisor concret té problemes amb un arxiu.
- DLNA només és streaming. Ningú del costat del televisor pot canviar ni eliminar els vostres arxius. Per a la transferència d'arxius en totes dues direccions, feu servir el servidor [SMB](/docs/howto/how-to-set-up-smb-server-on-iphone-ipad-for-file-sharing/), [WebDAV](/docs/howto/how-to-set-up-webdav-server-on-iphone-ipad-for-file-access-and-sharing/) o [FTP](/docs/howto/how-to-set-up-ftp-server-on-iphone-ipad-for-file-transfers/).

## Preguntes freqüents

{{% ls-details title="Quina diferència hi ha entre DLNA i UPnP?" closed="true" %}}
Estan estretament relacionats. UPnP és l'estàndard de xarxa subjacent, i DLNA és el perfil multimèdia construït al damunt que els televisors i reproductors fan servir per compartir i reproduir fotos, vídeos i música. En l'ús diari les paraules són intercanviables. Quan activeu Televisor i centre multimèdia a Everdisk, el vostre dispositiu es converteix en un servidor multimèdia DLNA/UPnP que qualsevol client DLNA pot explorar.
{{% /ls-details %}}

{{% ls-details title="Cal instal·lar res al meu televisor?" closed="true" %}}
No. Si el vostre televisor admet DLNA, ja té un reproductor multimèdia que pot trobar el vostre dispositiu a la Wi-Fi. Només instal·leu Everdisk a l'iPhone o iPad que conté el contingut. Si el vostre televisor no admet DLNA, instal·leu un reproductor com VLC o Kodi en un dispositiu que hi estigui connectat.
{{% /ls-details %}}

{{% ls-details title="Per què el meu iPhone no apareix al televisor?" closed="true" %}}
Comproveu que tots dos dispositius són a la mateixa xarxa Wi-Fi. Les xarxes de convidats i algunes xarxes d'oficina o d'hotel impedeixen que els dispositius es vegin entre ells, cosa que atura el DLNA. Després confirmeu que Everdisk està obert amb la compartició iniciada, i que Televisor i centre multimèdia està activat a Configuració, Compartició, Connexions. Si el televisor encara no el troba, afegiu el servidor a mà amb l'adreça de descripció del dispositiu que acaba en /device-desc.xml.
{{% /ls-details %}}

{{% ls-details title="El streaming DLNA necessita contrasenya?" closed="true" %}}
No. DLNA sempre està obert a qualsevol persona de la mateixa Wi-Fi mentre està activat, i per això no hi ha inici de sessió al costat del televisor. Això va bé en una xarxa domèstica en què confieu. En una xarxa en què no confieu, desactiveu Televisor i centre multimèdia quan acabeu, o feu servir el servidor SMB amb xifratge.
{{% /ls-details %}}

{{% ls-details title="Puc fer streaming a un Chromecast o Roku?" closed="true" %}}
Chromecast i Roku no fan de reproductors DLNA de sèrie, així que no trobaran el vostre dispositiu directament. La solució és instal·lar una app DLNA que pugui fer casting, com ara VLC o BubbleUPnP en un telèfon, i enviar la reproducció al Chromecast o al Roku des d'allà. A la majoria dels altres televisors intel·ligents, el DLNA funciona sense res d'això.
{{% /ls-details %}}

{{% ls-details title="Un vídeo es reprodueix sense so o no s'obre. Què puc fer?" closed="true" %}}
Aquest és un format que el televisor no pot descodificar. Obriu Configuració, Compartició, Vídeos a Everdisk i abaixeu la Qualitat perquè l'app converteixi el vídeo a un format més compatible mentre fa streaming. També podeu obrir el mateix arxiu a través de l'enllaç del navegador, que gestiona més formats.
{{% /ls-details %}}

{{% ls-details title="Puc fer streaming de música, no només de vídeo?" closed="true" %}}
Sí. Activeu Permet l'accés a tota la biblioteca de música, o afegiu cançons concretes, i després comenceu a compartir. Les vostres cançons apareixen a qualsevol altaveu DLNA, receptor AV o televisor, amb caràtula i detalls de la cançó. La música sempre es comparteix amb la seva qualitat original.
{{% /ls-details %}}

{{% ls-details title="L'app ha de quedar oberta mentre miro?" closed="true" %}}
Sí. El vostre iPhone fa de servidor, i iOS posa en pausa les apps que passen completament a segon pla durant molta estona. Manteniu Everdisk a la pantalla mentre feu streaming, i connecteu-lo a l'electricitat per a sessions llargues.
{{% /ls-details %}}

{{% ls-details title="Com faig streaming d'un iPhone a un altre iPad?" closed="true" %}}
Comenceu a compartir a l'iPhone, després obriu Everdisk a l'iPad i aneu a la pestanya Dispositius. L'iPhone apareix sota Dispositius disponibles com a servidor multimèdia. Toqueu-lo per explorar i reproduir. Everdisk funciona com a client DLNA i com a servidor, així que no necessiteu cap altra app.
{{% /ls-details %}}

{{% ls-details title="Everdisk és gratis?" closed="true" %}}
Sí, Everdisk es baixa gratis i el servidor multimèdia DLNA hi està inclòs. Una compra opcional única Premium de per vida afegeix extres com la conversió de fotos i vídeos per a televisors antics, ports personalitzats i més. Podeu configurar i fer servir el streaming DLNA sense pagar.
{{% /ls-details %}}

Voleu provar-ho? [Baixeu Everdisk de l'App Store](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) i feu streaming del vostre primer àlbum al televisor en un parell de minuts. Preguntes o comentaris? Escriviu-nos a **support@everappz.com**.
