---
title: "Com configurar un servidor WebDAV a l'iPhone i l'iPad per accedir a arxius i compartir-los"
description: "Convertiu el vostre iPhone o iPad en un servidor WebDAV amb Everdisk i munteu-lo com una unitat de xarxa al Finder del Mac, a l'Explorador d'arxius de Windows, a Linux, a Android o a un altre iPhone per Wi-Fi. Configuració completa, l'adreça i el port WebDAV, i connexió pas a pas per a cada dispositiu."
date: 2026-09-19
tags: ["everdisk", "webdav", "unitat de xarxa", "compartir arxius", "iphone", "ipad", "mac", "windows", "linux", "wifi"]
keywords: ["servidor WebDAV iPhone", "servidor WebDAV iPad", "com configurar WebDAV a l'iPhone", "muntar iPhone com a unitat de xarxa", "connectar iPhone WebDAV Mac Finder", "WebDAV Explorador d'arxius Windows iPhone", "unitat de xarxa iphone Windows", "WebDAV Linux iPhone", "accedir a arxius de l'iPhone des de l'ordinador", "webdav iphone a iphone", "compartir arxius iPhone WebDAV", "assignar unitat de xarxa iphone", "transferir arxius iphone webdav", "adreça port webdav iphone"]
readingTime: 9
---

{{< ls-author-byline >}}

WebDAV converteix una carpeta en una unitat de xarxa que un ordinador pot obrir amb el seu gestor d'arxius habitual. Funciona amb el mateix protocol web que fa servir el vostre navegador, i per això viatja bé entre Mac, Windows i Linux sense controladors especials. Amb [Everdisk](/products/everdisk) podeu fer funcionar un servidor WebDAV al vostre iPhone o iPad, de manera que el telèfon apareix com una unitat que podeu explorar, de la qual copieu i a la qual copieu des de gairebé qualsevol ordinador.

WebDAV és la millor opció quan Windows hi és involucrat, perquè l'Explorador d'arxius de Windows s'hi connecta netament. Aquesta guia cobreix la configuració i com connectar-vos des d'un Mac, Windows, Linux, Android i un segon iPhone.

## Què necessiteu

- Un iPhone o iPad amb [Everdisk](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) instal·lat.
- Un ordinador o un altre dispositiu a la **mateixa xarxa Wi-Fi**.
- Els arxius que voleu compartir, a la carpeta Documents d'Everdisk o a carpetes que afegiu.

## Configureu el servidor WebDAV a Everdisk

### Pas 1: Trieu què compartir i definiu l'accés

Obriu Everdisk, aneu a la pestanya **Compartició** i toqueu **Què compartir**. La carpeta Documents es comparteix per defecte. Afegiu-ne més amb **Afegeix una carpeta** i **Afegeix un fitxer**.

Obriu **Configuració**, després **Compartició** i després **Accés**. Activeu **Edició de fitxers** si voleu que els ordinadors connectats copiïn arxius al vostre telèfon i els canviïn de nom o els eliminin, o desactiveu-la per a una unitat de només lectura. Definiu aquí un **Inici de sessió** i una **Contrasenya** si voleu un inici de sessió, o deixeu-los buits per a l'accés de convidats.

### Pas 2: Activeu el servidor WebDAV

Aneu a **Configuració**, després a **Compartició** i després a **Connexions**, i activeu **Ordinador**. Aquest és el servidor WebDAV (porta l'etiqueta WebDAV).

### Pas 3: Comenceu a compartir i anoteu l'adreça

Torneu a la pestanya **Compartició** i toqueu **Inicia**. La secció **Com connectar-se** mostra l'adreça WebDAV. Té aquest aspecte:

```
http://192.168.1.20:8080
```

El número després dels dos punts és el **port**, que és **8080** per defecte. La primera part és l'adreça del vostre iPhone a la Wi-Fi, així que la vostra serà diferent. Mantingueu Everdisk obert a la pantalla mentre hi hagi un dispositiu connectat.

## Connecteu-vos des d'un Mac

1. Obriu el **Finder**, trieu **Anar**, després **Connectar al servidor** (o premeu **Command i K**).
2. Escriviu l'adreça WebDAV que es mostra a Everdisk, per exemple `http://192.168.1.20:8080`.
3. Feu clic a **Connectar**, després trieu **Convidat** o introduïu el vostre **Inici de sessió** i **Contrasenya**.

El vostre iPhone s'obre en una finestra del Finder i es comporta com una carpeta normal. Copieu arxius en qualsevol direcció si Edició de fitxers està activada.

## Connecteu-vos des de Windows

Windows té un client WebDAV integrat, així que això funciona des de l'Explorador d'arxius.

1. Obriu l'**Explorador d'arxius**, feu clic dret a **Aquest ordinador** a la barra lateral i trieu **Afegir una ubicació de xarxa** (també podeu fer servir **Assignar una unitat de xarxa**).
2. Quan us demani l'adreça, escriviu la mateixa adreça WebDAV d'Everdisk, per exemple `http://192.168.1.20:8080`, i després feu clic a **Següent**.
3. Introduïu el vostre **Inici de sessió** i **Contrasenya** si n'heu definit un.

El dispositiu apareix aleshores sota Aquest ordinador com una ubicació de xarxa que podeu obrir i de la qual copiar arxius. Si Windows es nega a connectar-se el primer cop, assegureu-vos que el servei **WebClient** s'està executant (busqueu Serveis al menú Inici, trobeu WebClient i configureu-lo perquè s'iniciï), i després torneu-ho a provar.

## Connecteu-vos des de Linux

1. Obriu el vostre gestor d'arxius i trieu **Connectar al servidor** o **Altres ubicacions**.
2. Introduïu l'adreça amb un prefix WebDAV, per exemple `dav://192.168.1.20:8080` (feu servir `davs://` només si heu configurat TLS).
3. Connecteu-vos com a convidat o introduïu el vostre inici de sessió.

## Connecteu-vos des d'Android

Android no té un explorador WebDAV del sistema, així que feu servir un gestor d'arxius compatible:

1. Instal·leu una app com ara **Solid Explorer** o **CX File Explorer**.
2. Afegiu una connexió **WebDAV** nova.
3. Introduïu l'amfitrió i el **port 8080**, trieu l'esquema `http`, i afegiu el vostre inici de sessió si n'heu definit un.

## Connecteu-vos des d'un altre iPhone o iPad

L'app Arxius d'iOS no inclou un client WebDAV, així que feu servir una d'aquestes:

- **La mateixa pestanya Dispositius d'Everdisk.** Al segon dispositiu, obriu Everdisk, aneu a **Dispositius**, toqueu **Connexió nova**, trieu **WebDAV** i introduïu l'adreça, per exemple `http://192.168.1.20:8080`. Aquesta és la ruta més senzilla i no necessita res més.
- **Una app WebDAV** com ara Documents by Readdle, que pot afegir una connexió WebDAV amb la mateixa adreça i inici de sessió.

## Preferiu un enllaç ràpid en lloc d'una unitat?

Si només necessiteu agafar un arxiu de pressa i no voleu muntar cap unitat, activeu la connexió **Navegador** a Configuració, Compartició, Connexions. Everdisk us dona aleshores una adreça web que podeu obrir a qualsevol navegador de qualsevol dispositiu per explorar i baixar els vostres arxius. És la manera més ràpida de lliurar un arxiu a un PC amb Windows, un Chromebook o el telèfon d'un amic.

## Només lectura o lectura i escriptura

L'interruptor **Edició de fitxers** a Configuració, Compartició, Accés decideix això. Activat vol dir que els ordinadors connectats poden pujar, canviar de nom i eliminar. Desactivat vol dir que la unitat és de només lectura, així que els altres poden veure i copiar els vostres arxius però no poden canviar-los.

## Maneres reals com la gent fa servir això

- **Copiar arxius al vostre iPhone des d'un PC amb Windows** assignant-lo com una ubicació de xarxa i arrossegant-los.
- **Descarregar fotos i documents a un portàtil** amb el gestor d'arxius que ja coneixeu, sense cable ni iTunes.
- **Editar un document al seu lloc** des del vostre Mac, obrint-lo directament des del telèfon i desant-lo de nou.
- **Moure una carpeta entre un iPhone i un iPad** amb la pestanya Dispositius d'Everdisk al dispositiu que rep.

## Uns quants consells

- Mantingueu Everdisk obert mentre hi hagi un dispositiu connectat. Bloquejar el telèfon durant molta estona pot posar en pausa l'app.
- A Windows, si la connexió falla, inicieu el servei WebClient i torneu a provar l'adreça.
- WebDAV i SMB es munten tots dos com a unitats de xarxa. Feu servir WebDAV quan hi hagi Windows involucrat, i [SMB](/docs/howto/how-to-set-up-smb-server-on-iphone-ipad-for-file-sharing/) quan vulgueu la velocitat del Finder i el xifratge.
- Per a les transferències més ràpides, mantingueu la qualitat de fotos i vídeos en Original a Configuració.

## Preguntes freqüents

{{% ls-details title="Quina és l'adreça i el port WebDAV del meu iPhone?" closed="true" %}}
Després que comenceu a compartir, Everdisk mostra l'adreça a la pantalla Compartició. Té l'aspecte http://192.168.1.20:8080. El 8080 és el port que Everdisk fa servir per a WebDAV, i la primera part és l'adreça del vostre iPhone a la Wi-Fi, així que la vostra serà diferent.
{{% /ls-details %}}

{{% ls-details title="Com em connecto al WebDAV del meu iPhone des de Windows?" closed="true" %}}
Obriu l'Explorador d'arxius, feu clic dret a Aquest ordinador, i trieu Afegir una ubicació de xarxa o Assignar una unitat de xarxa. Introduïu l'adreça WebDAV d'Everdisk, per exemple http://192.168.1.20:8080, i després introduïu el vostre inici de sessió si n'heu definit un. Si Windows no es connecta, assegureu-vos que el servei WebClient s'està executant (busqueu Serveis, trobeu WebClient, inicieu-lo) i torneu-ho a provar.
{{% /ls-details %}}

{{% ls-details title="Puc fer servir WebDAV entre dos iPhones?" closed="true" %}}
Sí, però l'app Arxius d'iOS no té client WebDAV, així que feu servir Everdisk al segon dispositiu. Obriu la pestanya Dispositius, toqueu Connexió nova, trieu WebDAV, i introduïu l'adreça que es mostra al primer telèfon. Una app WebDAV com Documents by Readdle també funciona.
{{% /ls-details %}}

{{% ls-details title="WebDAV necessita contrasenya?" closed="true" %}}
No, un inici de sessió és opcional. Deixeu l'Inici de sessió i la Contrasenya buits a Configuració, Compartició, Accés per a l'accés de convidats, o definiu-los si voleu que les connexions iniciïn sessió.
{{% /ls-details %}}

{{% ls-details title="Altres persones poden canviar els meus arxius per WebDAV?" closed="true" %}}
Només si ho permeteu. L'interruptor Edició de fitxers a Configuració, Compartició, Accés controla això. Activat deixa que els dispositius connectats pugin, canviïn de nom i eliminin. Desactivat fa que la unitat sigui de només lectura, així que els altres poden veure i copiar però no canviar res.
{{% /ls-details %}}

{{% ls-details title="WebDAV o SMB, quina diferència hi ha?" closed="true" %}}
Tots dos munten el vostre iPhone com una unitat de xarxa. WebDAV funciona amb el protocol web i es connecta netament des de l'Explorador d'arxius de Windows, cosa que és el seu punt fort principal. SMB és la compartició d'arxius nativa a Mac, Linux i dispositius NAS, sol ser més ràpid en un Mac, i és l'única connexió d'Everdisk que pot xifrar les transferències. Everdisk pot fer funcionar tots dos alhora.
{{% /ls-details %}}

{{% ls-details title="Per què es desconnecta la meva unitat WebDAV?" closed="true" %}}
El vostre iPhone és el servidor, i iOS posa en pausa les apps que estan massa estona en segon pla. Mantingueu Everdisk obert a la pantalla mentre hi hagi un dispositiu connectat, i connecteu-lo a l'electricitat durant les transferències llargues. Confirmeu també que tots dos dispositius encara són a la mateixa Wi-Fi.
{{% /ls-details %}}

{{% ls-details title="Puc connectar-me per WebDAV sense Wi-Fi?" closed="true" %}}
Sí, si connecteu el vostre iPhone a un Mac amb un cable. Everdisk mostra aleshores una adreça de connexió per cable addicional que el Mac connectat pot obrir al Finder, cosa que funciona fins i tot sense gens de Wi-Fi. Pel cable, només aquell Mac pot arribar al dispositiu.
{{% /ls-details %}}

{{% ls-details title="Everdisk és gratis?" closed="true" %}}
Sí, Everdisk es baixa gratis i el servidor WebDAV hi està inclòs. Una compra opcional única Premium afegeix extres com ports personalitzats i la conversió de fotos i vídeos. Podeu configurar WebDAV i compartir arxius sense pagar.
{{% /ls-details %}}

Voleu provar-ho? [Baixeu Everdisk de l'App Store](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) i munteu el vostre iPhone com una unitat en un parell de minuts. Preguntes o comentaris? Escriviu-nos a **support@everappz.com**.
