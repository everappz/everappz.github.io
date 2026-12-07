---
title: "Com configurar un servidor SMB a l'iPhone i l'iPad per compartir arxius"
description: "Convertiu el vostre iPhone o iPad en un servidor d'arxius SMB amb Everdisk i obriu-lo com una unitat de xarxa des d'un Mac, un altre iPhone, Linux o Android per Wi-Fi. Configuració completa, l'adreça i el port smb, xifratge SMB3 opcional i connexió pas a pas per a cada dispositiu."
date: 2026-09-19
tags: ["everdisk", "smb", "compartir arxius", "unitat de xarxa", "iphone", "ipad", "mac", "finder", "xifratge", "wifi"]
keywords: ["servidor SMB iPhone", "servidor SMB iPad", "com configurar SMB a l'iPhone", "compartició SMB iPhone", "connectar iPhone SMB Mac Finder", "smb iphone a iphone", "app Arxius iOS connectar a servidor SMB", "compartir arxius iPhone SMB", "unitat de xarxa iphone Finder", "xifratge SMB3 iOS", "compartició smb iPhone Android", "connectar a SMB des de Linux", "iphone com a unitat de xarxa", "compartir arxius entre iphones wifi", "assignar iphone com a unitat de xarxa"]
readingTime: 10
---

{{< ls-author-byline >}}

SMB és la compartició d'arxius integrada a macOS, Windows i Linux, i a gairebé totes les unitats de xarxa (NAS). Quan us connecteu a una carpeta compartida d'un altre ordinador i s'obre com un disc normal al Finder o a l'Explorador d'arxius, això és SMB fent la feina. Amb [Everdisk](/products/everdisk) podeu posar una compartició SMB al vostre iPhone o iPad, de manera que el mateix telèfon apareix com una unitat de xarxa que altres dispositius exploren, de la qual copien i a la qual copien.

Aquesta és l'opció que heu de triar quan voleu que el vostre iPhone es comporti com una unitat de debò, no com una pàgina web. És ràpid, arrossega i deixa anar en totes dues direccions, i és l'únic tipus de connexió d'Everdisk que pot xifrar cada transferència. Aquesta guia cobreix la configuració i com connectar-vos des d'un Mac, un altre iPhone o iPad, Linux, Android i Windows.

## Què necessiteu

- Un iPhone o iPad amb [Everdisk](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) instal·lat.
- Un altre dispositiu a la **mateixa xarxa Wi-Fi**.
- Els arxius que voleu compartir, a la carpeta Documents d'Everdisk o a carpetes que afegiu.

## Configureu el servidor SMB a Everdisk

### Pas 1: Trieu què compartir i qui pot escriure

Obriu Everdisk, aneu a la pestanya **Compartició** i toqueu **Què compartir**. La carpeta Documents es comparteix per defecte. Afegiu-ne més amb **Afegeix una carpeta** i **Afegeix un fitxer**, i activeu la vostra biblioteca de Fotos o Música si també les voleu disponibles.

Decidiu si els altres dispositius només poden llegir els vostres arxius, o també canviar-los. Obriu **Configuració**, després **Compartició** i després **Accés**, i configureu **Edició de fitxers**. Amb això activat, els dispositius connectats poden copiar arxius al vostre telèfon i canviar-los de nom o eliminar-los. Amb això desactivat, la compartició és de només lectura.

Si voleu un inici de sessió, definiu un **Inici de sessió** i una **Contrasenya** a la mateixa pantalla d'Accés. Deixeu-los tots dos buits per permetre l'accés de convidats.

### Pas 2: Activeu el servidor SMB

Aneu a **Configuració**, després a **Compartició** i després a **Connexions**, i activeu **Ordinador (avançat)**. Aquest és el servidor SMB (porta l'etiqueta SMB).

### Pas 3: Comenceu a compartir i anoteu l'adreça

Torneu a la pestanya **Compartició** i toqueu **Inicia**. La secció **Com connectar-se** ara mostra l'adreça SMB. Té aquest aspecte:

```
smb://192.168.1.20:4455/Share
```

Tres coses que heu de saber sobre aquesta adreça:

- El número després dels dos punts és el **port**. Everdisk fa servir **4455** per defecte.
- La compartició s'anomena **Share**.
- La primera part és l'adreça del vostre iPhone a la Wi-Fi, així que serà diferent a la vostra xarxa.

Mantingueu Everdisk obert mentre hi hagi dispositius connectats, perquè iOS posa en pausa les apps que estan massa estona en segon pla.

## Connecteu-vos des d'un Mac

Aquest és el cas més fàcil, perquè macOS parla SMB de manera nativa.

La manera més ràpida: obriu el **Finder** i mireu a la barra lateral sota **Ubicacions** o **Xarxa**. Everdisk s'anuncia a la Wi-Fi, així que el vostre iPhone sovint hi apareix sol. Feu-hi clic, després feu clic a **Connectar com a** i trieu **Convidat**, o introduïu el vostre inici de sessió.

Per connectar-vos a mà:

1. Al Finder, trieu **Anar**, després **Connectar al servidor** (o premeu **Command i K**).
2. Escriviu l'adreça SMB que es mostra a Everdisk, per exemple `smb://192.168.1.20:4455/Share`.
3. Feu clic a **Connectar**, després trieu **Convidat** o introduïu el vostre **Inici de sessió** i **Contrasenya**.

El vostre iPhone s'obre en una finestra del Finder. Copieu arxius cap endins o cap enfora arrossegant, exactament com qualsevol altra unitat (si Edició de fitxers està activada).

## Connecteu-vos des d'un altre iPhone o iPad

iOS i iPadOS poden obrir comparticions SMB a l'app **Arxius** integrada, cosa que fa que les transferències de telèfon a telèfon siguin netes i ràpides.

Al segon dispositiu:

1. Obriu l'app **Arxius**.
2. Toqueu el botó **més** (els tres punts, a dalt a la dreta a l'iPhone) i trieu **Connectar al servidor**.
3. Introduïu l'adreça SMB d'Everdisk, per exemple `smb://192.168.1.20:4455/Share`.
4. Trieu **Convidat**, o **Usuari registrat** i introduïu el vostre inici de sessió.
5. La compartició apareix sota Ubicacions a Arxius. Exploreu i copieu en qualsevol direcció.

També podeu fer servir la mateixa pestanya **Dispositius** d'Everdisk al segon dispositiu, que inclou un client SMB. Obriu Everdisk, aneu a **Dispositius**, toqueu **Connexió nova**, trieu **SMB** i introduïu l'adreça.

## Connecteu-vos des de Linux

1. Obriu el vostre gestor d'arxius (Files/Nautilus a GNOME, Dolphin a KDE).
2. Trieu **Altres ubicacions** o **Connectar al servidor**.
3. Introduïu l'adreça, per exemple `smb://192.168.1.20:4455/Share`.
4. Connecteu-vos com a convidat, o introduïu el vostre inici de sessió.

Des d'un terminal també podeu executar `smbclient //192.168.1.20/Share -p 4455` i introduir el vostre inici de sessió quan us el demani.

## Connecteu-vos des d'Android

Android no té un explorador SMB del sistema, així que feu servir un gestor d'arxius compatible amb SMB:

1. Instal·leu una app com ara **CX File Explorer**, **Solid Explorer** o **X-plore File Manager**.
2. Afegiu una connexió **SMB** o **LAN** nova.
3. Introduïu l'amfitrió (l'adreça Wi-Fi del vostre iPhone), configureu el **port a 4455** i el nom de la compartició **Share**.
4. Connecteu-vos com a convidat o amb el vostre inici de sessió, i després exploreu i copieu.

## Connecteu-vos des de Windows

Windows pot llegir comparticions SMB, amb un detall que val la pena saber d'entrada. L'Explorador d'arxius integrat només parla SMB al port estàndard i no us deixa escriure un port personalitzat a la ruta, i Everdisk fa servir el port 4455. Així que la ruta senzilla d'**Assignar una unitat de xarxa** sovint no hi arribarà.

Teniu dues bones opcions a Windows:

- Feu servir un gestor d'arxius o un client SMB que us permeti definir un port personalitzat, i apunteu-lo a l'adreça del vostre iPhone amb el port **4455** i el nom de la compartició **Share**.
- O connecteu-vos des de Windows amb un dels altres servidors d'Everdisk. La [configuració de WebDAV](/docs/howto/how-to-set-up-webdav-server-on-iphone-ipad-for-file-access-and-sharing/) i la [configuració d'FTP](/docs/howto/how-to-set-up-ftp-server-on-iphone-ipad-for-file-transfers/) funcionen bé des de l'Explorador d'arxius de Windows, i l'enllaç del navegador funciona a qualsevol navegador.

Si voleu provar Assignar una unitat de xarxa: obriu l'**Explorador d'arxius**, feu clic dret a **Aquest ordinador**, trieu **Assignar una unitat de xarxa**, i introduïu l'amfitrió i el nom de la compartició que es mostren a Everdisk. Si no es pot connectar, és la limitació del port d'abans, així que canvieu a WebDAV o FTP.

## Activeu el xifratge per a una Wi-Fi de poca confiança

SMB és l'única connexió d'Everdisk que pot xifrar cada transferència, cosa que importa en una Wi-Fi que no controleu del tot, com la d'una cafeteria o una xarxa d'oficina.

1. A **Configuració**, **Compartició**, **Accés**, definiu un **Inici de sessió** i una **Contrasenya**. Les connexions xifrades no poden ser anònimes, així que aquest pas és obligatori.
2. A **Configuració**, **Compartició**, activeu **Requereix xifratge SMB**.
3. Atureu i torneu a iniciar la compartició perquè el canvi tingui efecte.

Cada transferència SMB queda aleshores protegida amb **xifratge SMB3 (AES)**. El dispositiu que es connecta ha d'admetre SMB3, cosa que el Finder d'un Mac modern i Windows 10 o posterior fan tots dos. El xifratge SMB forma part de la compra única Premium.

## Només lectura o lectura i escriptura

L'interruptor **Edició de fitxers** a Configuració, Compartició, Accés controla això per a cada servidor, inclòs SMB. Activeu-lo i els dispositius connectats poden pujar, canviar de nom i eliminar. Desactiveu-lo i només poden explorar i copiar arxius del vostre telèfon. Trieu només lectura quan lliureu arxius a algú a qui no voleu que canviï res.

## Maneres reals com la gent fa servir això

- **Moure una carpeta gran al vostre iPhone des d'un Mac** arrossegant-la a la finestra del Finder, més ràpid que una pujada web.
- **Treure un dia de fotos i vídeos del vostre telèfon** a un portàtil sense iTunes ni cap cable.
- **Enviar arxius entre dos iPhones** a través de l'app Arxius, sense cap tercera app a cap dels dos costats.
- **Treballar amb un arxiu al seu lloc**, obrint un document directament des del telèfon en una app del vostre Mac i desant-lo de nou.

## Uns quants consells

- Mantingueu Everdisk obert mentre hi hagi un dispositiu connectat. Bloquejar el telèfon durant molta estona pot posar en pausa l'app i tallar la connexió.
- Si un Mac no pot veure el telèfon a la barra lateral del Finder, connecteu-vos a mà amb Connectar al servidor i l'adreça smb completa.
- Per a la millor velocitat en transferències grans, mantingueu la qualitat de fotos i vídeos en Original a Configuració.
- En una xarxa de poca confiança, activeu Requereix xifratge SMB i desactiveu els altres servidors mentre treballeu.

## Preguntes freqüents

{{% ls-details title="Quina és l'adreça i el port SMB del meu iPhone?" closed="true" %}}
Després que comenceu a compartir, Everdisk mostra l'adreça a la pantalla Compartició. Té l'aspecte smb://192.168.1.20:4455/Share. El 4455 és el port que Everdisk fa servir per a SMB, i Share és el nom de la carpeta compartida. La primera part és l'adreça del vostre iPhone a la Wi-Fi, així que la vostra serà diferent.
{{% /ls-details %}}

{{% ls-details title="Puc connectar-me a la compartició SMB del meu iPhone des de Windows?" closed="true" %}}
L'Explorador d'arxius de Windows només es connecta a SMB al port estàndard i no accepta un port personalitzat a la ruta, mentre que Everdisk fa servir el port 4455. Així que la ruta senzilla d'Assignar una unitat de xarxa sovint no hi arribarà. Feu servir un gestor d'arxius que us permeti definir un port personalitzat, o connecteu-vos des de Windows amb WebDAV, FTP o l'enllaç del navegador. Tots aquests funcionen des de Windows sense cap problema de port.
{{% /ls-details %}}

{{% ls-details title="Com comparteixo arxius entre dos iPhones amb SMB?" closed="true" %}}
Inicieu el servidor SMB al primer iPhone a Everdisk. Al segon iPhone, obriu l'app Arxius, toqueu el botó més, trieu Connectar al servidor, i introduïu l'adreça smb que es mostra a Everdisk (per exemple smb://192.168.1.20:4455/Share). Connecteu-vos com a Convidat o amb el vostre inici de sessió, i la compartició apareix a Arxius. També podeu fer servir la mateixa pestanya Dispositius d'Everdisk al segon telèfon.
{{% /ls-details %}}

{{% ls-details title="El meu iPhone apareix automàticament a la barra lateral del Finder del Mac?" closed="true" %}}
Normalment sí. Everdisk anuncia la compartició SMB a la vostra Wi-Fi, així que el vostre iPhone sovint apareix sota Ubicacions o Xarxa a la barra lateral del Finder. Feu-hi clic i trieu Connectar com a, després Convidat o el vostre inici de sessió. Si no apareix, connecteu-vos a mà amb Anar, Connectar al servidor i l'adreça smb completa.
{{% /ls-details %}}

{{% ls-details title="Necessito una contrasenya per fer servir SMB?" closed="true" %}}
No, un inici de sessió és opcional. Deixeu l'Inici de sessió i la Contrasenya buits a Configuració, Compartició, Accés per permetre l'accés de convidats. Definiu-los si voleu que les connexions iniciïn sessió. Un inici de sessió i una contrasenya només són obligatoris si activeu Requereix xifratge SMB, perquè les connexions xifrades no poden ser anònimes.
{{% /ls-details %}}

{{% ls-details title="La connexió SMB està xifrada?" closed="true" %}}
Pot estar-ho. SMB és l'única connexió d'Everdisk que admet xifratge. Definiu un inici de sessió i una contrasenya, i després activeu Requereix xifratge SMB a Configuració, Compartició. Cada transferència queda aleshores protegida amb SMB3 (AES). L'altre dispositiu ha d'admetre SMB3, cosa que els Mac moderns i Windows 10 o posterior fan. El xifratge és una funció Premium.
{{% /ls-details %}}

{{% ls-details title="La gent pot canviar o eliminar els meus arxius per SMB?" closed="true" %}}
Només si ho permeteu. L'interruptor Edició de fitxers a Configuració, Compartició, Accés controla això. Amb això activat, els dispositius connectats poden pujar, canviar de nom i eliminar. Amb això desactivat, la compartició és de només lectura i els altres poden explorar i copiar arxius del vostre telèfon però no poden canviar res.
{{% /ls-details %}}

{{% ls-details title="Per què s'ha tallat la meva connexió SMB?" closed="true" %}}
El vostre iPhone és el servidor, i iOS posa en pausa les apps que estan massa estona en segon pla. Mantingueu Everdisk obert a la pantalla mentre hi hagi un dispositiu connectat, i connecteu el telèfon a l'electricitat durant les transferències llargues. També assegureu-vos que tots dos dispositius s'han quedat a la mateixa Wi-Fi.
{{% /ls-details %}}

{{% ls-details title="SMB, WebDAV o FTP, quin hauria de fer servir?" closed="true" %}}
Feu servir SMB quan voleu que el telèfon es comporti com una unitat de xarxa de debò en un Mac, un altre iPhone, Linux o un NAS, i quan voleu xifratge. Feu servir WebDAV quan voleu una unitat de xarxa que també funcioni bé des de Windows. Feu servir FTP per a la compatibilitat més àmplia amb dispositius i apps antics. Everdisk pot fer-los funcionar tots alhora, així que no quedeu lligats a cap.
{{% /ls-details %}}

{{% ls-details title="Everdisk és gratis?" closed="true" %}}
Sí, Everdisk es baixa gratis i el servidor SMB hi està inclòs. La compra opcional única Premium afegeix el xifratge SMB, ports personalitzats i uns quants altres extres. Podeu configurar SMB i compartir arxius sense pagar.
{{% /ls-details %}}

Voleu provar-ho? [Baixeu Everdisk de l'App Store](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) i obriu el vostre iPhone al Finder en aproximadament un minut. Preguntes o comentaris? Escriviu-nos a **support@everappz.com**.
