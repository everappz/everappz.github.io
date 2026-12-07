---
title: "Com configurar un servidor FTP a l'iPhone i l'iPad per transferir arxius"
description: "Convertiu el vostre iPhone o iPad en un servidor FTP amb Everdisk i transferiu arxius des d'un Mac, un PC amb Windows, Linux, Android, una app FTP com FileZilla o un altre iPhone per Wi-Fi. Configuració completa, l'adreça i el port ftp, accés de convidats i connexió pas a pas per a cada dispositiu."
date: 2026-09-19
tags: ["everdisk", "ftp", "transferència d'arxius", "filezilla", "cyberduck", "iphone", "ipad", "mac", "windows", "wifi"]
keywords: ["servidor FTP iPhone", "servidor FTP iPad", "com configurar FTP a l'iPhone", "app servidor ftp iphone", "connectar FileZilla a l'iPhone", "Cyberduck iPhone FTP", "transferir arxius iPhone FTP", "ftp iphone a ordinador", "ftp iphone a iphone", "connectar a FTP de l'iPhone des de Windows", "adreça port ftp iphone", "ftp anònim iphone", "compartir arxius iphone ftp", "ftp iphone per a càmera nas"]
readingTime: 9
---

{{< ls-author-byline >}}

FTP és el vell fiable de la transferència d'arxius. Fa dècades que existeix, que és exactament per què és tan útil: gairebé tot el que pot parlar amb un servidor l'entén. Càmeres, televisors intel·ligents, routers, unitats de xarxa, eines d'automatització i totes les apps FTP d'escriptori parlen FTP. Amb [Everdisk](/products/everdisk) podeu fer funcionar un servidor FTP al vostre iPhone o iPad, de manera que el telèfon esdevé un lloc al qual aquests dispositius i apps es poden connectar i moure arxius.

Recorreu a l'FTP quan les altres opcions no encaixen, per exemple un dispositiu més antic o una app que només sap connectar-se per FTP. Aquesta guia cobreix la configuració i com connectar-vos des d'un Mac, Windows, una app FTP, Linux, Android i un segon iPhone.

## Què necessiteu

- Un iPhone o iPad amb [Everdisk](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) instal·lat.
- Un ordinador, app o dispositiu a la **mateixa xarxa Wi-Fi**.
- Els arxius que voleu compartir, a la carpeta Documents d'Everdisk o a carpetes que afegiu.

## Configureu el servidor FTP a Everdisk

### Pas 1: Trieu què compartir i definiu l'accés

Obriu Everdisk, aneu a la pestanya **Compartició** i toqueu **Què compartir**. La carpeta Documents es comparteix per defecte. Afegiu-ne més amb **Afegeix una carpeta** i **Afegeix un fitxer**.

Obriu **Configuració**, després **Compartició** i després **Accés**. Activeu **Edició de fitxers** si voleu que la gent pugi, canviï de nom i elimini, o desactiveu-la per permetre només baixades. Definiu un **Inici de sessió** i una **Contrasenya** si voleu un inici de sessió, o deixeu-los buits perquè qualsevol es pugui connectar com a convidat.

### Pas 2: Activeu el servidor FTP

Aneu a **Configuració**, després a **Compartició** i després a **Connexions**, i activeu **Altres aplicacions i dispositius**. Aquest és el servidor FTP (porta l'etiqueta FTP).

### Pas 3: Comenceu a compartir i anoteu l'adreça

Torneu a la pestanya **Compartició** i toqueu **Inicia**. La secció **Com connectar-se** mostra l'adreça FTP. Té aquest aspecte:

```
ftp://192.168.1.20:2121
```

El número després dels dos punts és el **port**, que és **2121** per defecte. La primera part és l'adreça del vostre iPhone a la Wi-Fi, així que la vostra serà diferent. Manteniu Everdisk obert a la pantalla mentre hi hagi un dispositiu connectat.

## Connecteu-vos des d'un Mac

1. Obriu el **Finder**, trieu **Anar**, després **Connectar al servidor** (o premeu **Command i K**).
2. Escriviu l'adreça FTP que es mostra a Everdisk, per exemple `ftp://192.168.1.20:2121`.
3. Feu clic a **Connectar**, després trieu **Convidat** o introduïu el vostre **Inici de sessió** i **Contrasenya**.

El Finder munta la compartició FTP perquè pugueu explorar i copiar arxius al vostre Mac. Tingueu en compte que el Finder obre l'FTP com a només lectura. Quan vulgueu pujar des d'un Mac, feu servir una app FTP com es descriu més avall.

## Connecteu-vos des de Windows

1. Obriu l'**Explorador d'arxius** i feu clic a la barra d'adreces de dalt.
2. Escriviu l'adreça FTP d'Everdisk, per exemple `ftp://192.168.1.20:2121`, i premeu **Retorn**.
3. Introduïu el vostre **Inici de sessió** i **Contrasenya** si n'heu definit un, o continueu com a convidat.

Els arxius compartits apareixen a la finestra i els podeu copiar al vostre PC.

## Connecteu-vos amb una app FTP (FileZilla, Cyberduck)

Per a pujades i control total, una app FTP és la millor eina. **FileZilla** i **Cyberduck** són gratuïtes i funcionen a Windows, Mac i Linux.

1. Obriu l'app i creeu una connexió nova.
2. Configureu l'**Host** amb l'adreça Wi-Fi del vostre iPhone, i el **Port** amb **2121**.
3. Per a l'inici de sessió, introduïu el vostre **Inici de sessió** i **Contrasenya**, o trieu **Anonymous** si no n'heu definit cap.
4. Connecteu-vos, i arrossegueu arxius en totes dues direccions (les pujades necessiten Edició de fitxers activada).

## Connecteu-vos des de Linux

1. Obriu el vostre gestor d'arxius i trieu **Connectar al servidor** o **Altres ubicacions**.
2. Introduïu l'adreça, per exemple `ftp://192.168.1.20:2121`.
3. Connecteu-vos com a convidat o amb el vostre inici de sessió.

També podeu fer servir qualsevol client FTP de Linux des del terminal, apuntant-lo al mateix host i port 2121.

## Connecteu-vos des d'Android

Android no té un explorador FTP del sistema, així que feu servir una app:

1. Instal·leu un client FTP com ara **AndFTP**, **FTPCafe**, o un gestor d'arxius amb suport FTP com **Solid Explorer**.
2. Afegiu una connexió amb l'host, el **port 2121** i el vostre inici de sessió o Anonymous.
3. Exploreu i transferiu.

## Connecteu-vos des d'un altre iPhone o iPad

L'app Arxius d'iOS no inclou un client FTP, així que feu servir una d'aquestes al segon dispositiu:

- **La mateixa pestanya Dispositius d'Everdisk.** Obriu Everdisk, aneu a **Dispositius**, toqueu **Connexió nova**, trieu **FTP** i introduïu l'adreça, per exemple `ftp://192.168.1.20:2121`. Aquesta és la ruta més senzilla.
- **Una app FTP dedicada** per a iOS, amb el mateix host, port 2121 i inici de sessió.

## Connecteu altre maquinari: càmeres, televisors, routers i NAS

Aquí és on l'FTP brilla. Molts dispositius tenen un client FTP integrat que pot enviar o recuperar arxius:

- **Les càmeres** que pugen fotos per FTP poden enviar-les directament al vostre iPhone.
- **Els televisors intel·ligents, routers, caixes NAS i eines d'automatització** compatibles amb FTP es poden connectar de la mateixa manera.

Apunteu-los a l'adreça Wi-Fi del vostre iPhone, al port **2121** i al vostre inici de sessió (o Anonymous), amb l'adreça que es mostra a Everdisk.

## Només lectura o lectura i escriptura

L'interruptor **Edició de fitxers** a Configuració, Compartició, Accés controla això. Activat deixa que la gent pugi, canviï de nom i elimini. Desactivat vol dir que només poden baixar. Trieu només lectura quan lliureu arxius i no voleu que es canviï res al vostre telèfon.

## Maneres reals com la gent fa servir això

- **Connectar FileZilla al vostre iPhone** i pujar un lot d'arxius al telèfon d'una sola vegada.
- **Deixar que una app o dispositiu antic que només parla FTP** arribi als vostres arxius quan res més es connecta.
- **Rebre fotos d'una càmera** que puja per FTP.
- **Moure arxius entre un iPhone i un iPad** amb la pestanya Dispositius d'Everdisk al dispositiu que rep.

## Uns quants consells

- Manteniu Everdisk obert mentre hi hagi un dispositiu connectat, ja que iOS posa en pausa les apps en segon pla al cap d'una estona.
- Per pujar des d'un Mac, feu servir FileZilla o Cyberduck en lloc del Finder, perquè el Finder obre l'FTP com a només lectura.
- Deixeu l'inici de sessió buit per a la compatibilitat més àmplia, i després connecteu-vos com a Anonymous, cosa que la majoria de clients FTP ofereixen.
- L'FTP no xifra el seu trànsit. En una xarxa en què no confieu, feu servir el [servidor SMB amb xifratge](/docs/howto/how-to-set-up-smb-server-on-iphone-ipad-for-file-sharing/).

## Preguntes freqüents

{{% ls-details title="Quina és l'adreça i el port FTP del meu iPhone?" closed="true" %}}
Després que comenceu a compartir, Everdisk mostra l'adreça a la pantalla Compartició. Té l'aspecte ftp://192.168.1.20:2121. El 2121 és el port que Everdisk fa servir per a FTP, i la primera part és l'adreça del vostre iPhone a la Wi-Fi, així que la vostra serà diferent.
{{% /ls-details %}}

{{% ls-details title="Com connecto FileZilla o Cyberduck al meu iPhone?" closed="true" %}}
Obriu l'app i creeu una connexió nova. Configureu l'Host amb l'adreça Wi-Fi del vostre iPhone i el Port amb 2121. Introduïu el vostre Inici de sessió i Contrasenya, o trieu Anonymous si no n'heu definit cap a Everdisk. Connecteu-vos, i podeu arrossegar arxius en totes dues direccions quan Edició de fitxers està activada.
{{% /ls-details %}}

{{% ls-details title="Puc connectar-me a l'FTP del meu iPhone des de Windows?" closed="true" %}}
Sí. Obriu l'Explorador d'arxius, feu clic a la barra d'adreces, escriviu l'adreça FTP d'Everdisk (per exemple ftp://192.168.1.20:2121) i premeu Retorn. Introduïu el vostre inici de sessió si n'heu definit un, o continueu com a convidat. Per a pujades i més control, feu servir una app FTP com FileZilla.
{{% /ls-details %}}

{{% ls-details title="Necessito un inici de sessió per a l'FTP?" closed="true" %}}
No, un inici de sessió és opcional. Deixeu l'Inici de sessió i la Contrasenya buits a Configuració, Compartició, Accés, i connecteu-vos com a Anonymous, cosa que la majoria de clients FTP ofereixen. Definiu un inici de sessió si voleu que les connexions iniciïn sessió primer.
{{% /ls-details %}}

{{% ls-details title="Per què només puc baixar i no pujar per FTP?" closed="true" %}}
Dues raons són habituals. Primera, l'interruptor Edició de fitxers a Configuració, Compartició, Accés ha d'estar activat per permetre pujades, canvis de nom i eliminacions. Segona, el Finder del Mac obriu l'FTP com a només lectura, així que feu servir una app FTP com FileZilla o Cyberduck quan vulgueu pujar.
{{% /ls-details %}}

{{% ls-details title="Puc fer servir FTP entre dos iPhones?" closed="true" %}}
Sí. Inicieu el servidor FTP al primer iPhone. Al segon, obriu Everdisk, aneu a la pestanya Dispositius, toqueu Connexió nova, trieu FTP, i introduïu l'adreça que es mostra al primer telèfon. Una app FTP dedicada per a iOS també funciona, ja que l'app Arxius d'iOS no inclou un client FTP.
{{% /ls-details %}}

{{% ls-details title="L'FTP és segur?" closed="true" %}}
L'FTP simple no xifra el seu trànsit, així que tracteu-lo com una eina per a xarxes en què confieu, com la vostra Wi-Fi de casa. En una xarxa que no controleu, feu servir el servidor SMB amb Requereix xifratge SMB activat, que protegeix cada transferència.
{{% /ls-details %}}

{{% ls-details title="Quins dispositius es poden connectar per FTP?" closed="true" %}}
Gairebé qualsevol cosa amb un client FTP. Això inclou ordinadors Mac, Windows i Linux, apps FTP com FileZilla i Cyberduck, gestors d'arxius d'Android, i maquinari com càmeres, televisors intel·ligents, routers, caixes NAS i eines d'automatització. Aquest abast ampli és la raó principal per triar FTP.
{{% /ls-details %}}

{{% ls-details title="Per què s'ha tallat la meva connexió FTP?" closed="true" %}}
El vostre iPhone és el servidor, i iOS posa en pausa les apps que estan massa estona en segon pla. Manteniu Everdisk obert a la pantalla mentre hi hagi un dispositiu connectat, i connecteu-lo a l'electricitat durant les transferències llargues. També assegureu-vos que tots dos dispositius encara són a la mateixa Wi-Fi.
{{% /ls-details %}}

{{% ls-details title="Everdisk és gratis?" closed="true" %}}
Sí, Everdisk es baixa gratis i el servidor FTP hi està inclòs. Una compra opcional única Premium afegeix extres com ports personalitzats i la conversió de fotos i vídeos. Podeu configurar FTP i transferir arxius sense pagar.
{{% /ls-details %}}

Voleu provar-ho? [Baixeu Everdisk de l'App Store](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) i connecteu el vostre primer client FTP en un parell de minuts. Preguntes o comentaris? Escriviu-nos a **support@everappz.com**.
