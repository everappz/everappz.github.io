---
title: "Connecteu els vostres dispositius"
date: 2026-08-20
description: "Instruccions pas a pas per connectar-vos a la vostra unitat sense fil Everdisk: mireu contingut en un televisor intel·ligent per DLNA, obriu els vostres arxius en qualsevol navegador, munteu el vostre dispositiu com a unitat de xarxa al Finder, a Windows o a Linux per WebDAV o SMB (amb xifratge SMB3/AES opcional), connecteu apps d'arxius per FTP i transferiu per cable USB a un Mac sense Wi-Fi."
keywords: ["connectar a Everdisk", "reproduir a la TV DLNA", "obrir arxius al navegador", "muntar unitat de xarxa Finder", "WebDAV Windows Linux", "app d'arxius FTP", "transferir per cable USB Mac", "connectar iPhone a l'ordinador", "unitat de xarxa iPhone"]
tags: ["everdisk", "guia", "connectar"]
readingTime: 11
---


Un cop premeu **Inicia** a la pantalla de [Compartir](/docs/guide/everdisk/everdisk-guide-sharing), els altres dispositius es poden connectar als vostres arxius de cinc maneres diferents. Trieu el mètode que s'adapti al dispositiu que voleu fer servir. En tots els casos, l'**adreça** exacta que necessiteu es mostra a la secció **Com connectar-se** de la pantalla Compartir.

> Tots dos dispositius han de ser a la **mateixa xarxa Wi-Fi**, o bé, per a un Mac, connectats amb un **cable USB** (consulteu l'última secció).

## Mireu contingut en un televisor (DLNA)

Feu-ho servir per mostrar fotos, vídeos i música en un televisor o reproductor intel·ligent.

1. A **Configuració → Compartició → Connexions**, assegureu-vos que **Televisor i centre multimèdia** estigui activat (ho està per defecte).
2. A la pantalla de Compartir, premeu **Inicia**.
3. Al vostre televisor, obriu el reproductor multimèdia integrat o l'app de servidor multimèdia (pot dir-se Media Player, SmartShare, AllShare o similar).
4. El vostre dispositiu apareix a la llista de servidors multimèdia pel seu nom (per exemple "Speedy-Hare"). Seleccioneu-lo.
5. Exploreu les fotos, vídeos i música compartits i comenceu a reproduir-los. Les miniatures de previsualització apareixen automàticament.

Notes:

- El DLNA no es pot protegir amb contrasenya, així que aquesta connexió és oberta a qualsevol persona de la mateixa Wi-Fi mentre estigui activada.
- Si un vídeo no es reprodueix en un televisor antic, baixeu la qualitat de vídeo a **Configuració → Compartició → Vídeos** perquè Everdisk el converteixi a un format més compatible.

## Obriu en un navegador web (HTTP)

Feu-ho servir per passar arxius a qualsevol persona amb un navegador web, sense cap app per instal·lar.

1. A **Configuració → Compartició → Connexions**, assegureu-vos que **Navegador** estigui activat.
2. Premeu **Inicia**.
3. A la pantalla de Compartir, copieu l'adreça del **Navegador** (o mostreu-ne el codi QR).
4. A l'altre telèfon, tauleta o ordinador, obriu qualsevol navegador (Safari, Chrome, Edge, Firefox) i escriviu aquesta adreça.
5. La pàgina s'obre amb els vostres arxius compartits.

Al navegador l'altra persona pot:

- Canviar entre la vista de **llista** i la de **quadrícula** i ordenar per nom, data o mida.
- Veure **miniatures** reals de fotos, vídeos, PDF i caràtules de música.
- Obrir una foto en una **galeria** a pantalla completa amb lliscament, pessic per fer zoom i presentació de diapositives.
- Reproduir música en un **reproductor** integrat amb cua, reproducció aleatòria i repetició.
- **Baixar** qualsevol arxiu, o descarregar una carpeta sencera (o diversos elements seleccionats) com un únic **Archive.zip**.
- **Pujar** arxius de tornada al vostre dispositiu, però només si heu activat l'**Edició de fitxers** (consulteu [Accés i privadesa](/docs/guide/everdisk/everdisk-guide-access)).

## Feu-lo servir com a unitat de xarxa (WebDAV)

Feu-ho servir perquè el vostre dispositiu aparegui com un disc normal en un Mac, un PC amb Windows o una màquina Linux, així podeu arrossegar arxius en totes dues direccions.

**En un Mac (Finder)**

1. A **Configuració → Compartició → Connexions**, assegureu-vos que **Ordinador** estigui activat.
2. Premeu **Inicia** i anoteu l'adreça d'**Ordinador (WebDAV)**.
3. Al Finder, trieu **Anar → Connectar al servidor** (o premeu **⌘K**).
4. Escriviu l'adreça WebDAV exactament com es mostra i feu clic a **Connectar**.
5. Introduïu l'inici de sessió i la contrasenya si n'heu definit una; si no, connecteu-vos com a convidat.
6. El vostre dispositiu s'obre com qualsevol altra unitat de xarxa. Arrossegueu-hi arxius cap a dins o cap a fora.

**En Windows**

1. Obriu l'**Explorador d'arxius**, feu clic dret a **Aquest PC** i trieu **Afegir una ubicació de xarxa** (o assigneu una unitat de xarxa).
2. Introduïu l'adreça WebDAV que es mostra a Everdisk.
3. Introduïu l'inici de sessió i la contrasenya si n'heu definit una.

**En Linux**

1. Obriu el vostre gestor d'arxius i trieu **Connectar al servidor** (o feu servir `davs://` / `dav://`).
2. Introduïu l'adreça WebDAV que es mostra a Everdisk.

Que la connexió sigui de només lectura o bidireccional depèn de l'opció **Edició de fitxers**. Amb aquesta activada, podeu copiar arxius al vostre dispositiu i canviar-ne el nom o eliminar-los; amb aquesta desactivada, la unitat és de només lectura.

## Connecteu-vos per SMB (unitat de xarxa xifrada)

SMB és una unitat de xarxa per a Mac, Windows i Linux, basada en la compartició d'arxius que ja tenen aquests sistemes, així que el vostre dispositiu apareix com una unitat de xarxa normal - i és l'única connexió que podeu xifrar.

1. A **Configuració → Compartició → Connexions**, assegureu-vos que **Ordinador (avançat)** (la connexió SMB) estigui activat.
2. Premeu **Inicia** i anoteu l'adreça **SMB**, que té l'aspecte de `smb://192.168.1.20:4455/Share`.
3. Connecteu-vos des del vostre ordinador:
   - **Mac:** el vostre dispositiu apareix per si sol a la **barra lateral del Finder** sota **Ubicacions** (Xarxa) - només cal que hi feu clic i inicieu sessió. Per connectar-vos-hi manualment, trieu **Anar → Connectar al servidor** (**⌘K**) i introduïu l'adreça.
   - **Windows:** obriu l'**Explorador d'arxius**, feu clic dret a **Aquest PC** i trieu **Assignar una unitat de xarxa**, i després introduïu `\\<address>\Share` fent servir el nom d'amfitrió i el nom del recurs compartit de la pantalla de Compartir (o escriviu l'adreça `smb://` a la barra d'adreces).
   - **Linux:** al vostre gestor d'arxius trieu **Connectar al servidor** i introduïu l'adreça.
4. Introduïu l'inici de sessió i la contrasenya si n'heu definit una; si no, connecteu-vos com a convidat.
5. El recurs compartit s'anomena **Share**. Amb l'**Edició de fitxers** activada podeu copiar arxius en totes dues direccions; amb aquesta desactivada és de només lectura.

**Activeu el xifratge (recomanat en Wi-Fi de poca confiança)**

SMB és l'única connexió d'Everdisk que es pot xifrar. Per protegir cada transferència amb **xifratge SMB3 (AES)**:

1. A **Configuració → Compartició → Accés**, definiu un **Inici de sessió** i una **Contrasenya** - les connexions xifrades no poden ser anònimes.
2. A **Configuració → Compartició**, activeu **Requereix xifratge SMB**.
3. **Atura i Inicia** la compartició de nou perquè el canvi tingui efecte.

El vostre client ha de ser compatible amb SMB3 - el Finder d'un Mac modern, o **Windows 10 i posteriors**. El Xifratge SMB és una funció Premium.

## Connecteu una app d'arxius (FTP)

Feu-ho servir per a apps de gestió i transferència d'arxius que utilitzen FTP (per exemple FileZilla o Cyberduck en un ordinador).

1. A **Configuració → Compartició → Connexions**, assegureu-vos que **Altres aplicacions i dispositius** estigui activat.
2. Premeu **Inicia** i anoteu l'adreça **FTP**.
3. A la vostra app FTP, afegiu una connexió nova amb aquesta adreça.
4. Introduïu l'inici de sessió i la contrasenya si n'heu definit una, o deixeu-los buits per a l'accés anònim.

## Transferiu per cable USB (només Mac, sense Wi-Fi)

Feu-ho servir quan no hi ha Wi-Fi, o quan voleu la transferència més ràpida i més privada. Només funciona amb un **Mac**.

1. Connecteu el vostre iPhone o iPad al Mac amb el cable de càrrega habitual.
2. Si el dispositiu us ho demana, premeu **Confia en aquest ordinador**.
3. A Everdisk, premeu **Inicia**. Apareix un avís de **Connexió ràpida disponible** i la pantalla de Compartir mostra una adreça addicional amb una etiqueta **Connexió per cable** que acaba en `.local`.
4. Al Mac, obriu el Finder → **Anar → Connectar al servidor** (**⌘K**) i introduïu aquesta adreça `.local` (funciona tant per a la connexió del Navegador com per a la de l'Ordinador).
5. El vostre dispositiu s'obre per cable, més ràpid que per Wi-Fi, i les dades mai no toquen el router ni internet.

Notes:

- Feu servir el **nom `.local`**, no una adreça IP (les adreces IP només funcionen per Wi-Fi), i mai `localhost`.
- El camí per cable és **només per a Mac**. Els PC amb Windows i els dispositius Android han de fer servir Wi-Fi.
- També podeu arrossegar arxius a la carpeta d'Everdisk fent servir el Finder en un Mac, o l'app Apple Devices (o iTunes) a Windows, mitjançant la compartició d'arxius estàndard d'iOS.

## Passes següents

- [Accés i privadesa](/docs/guide/everdisk/everdisk-guide-access): afegiu una contrasenya, permeteu pujades, bloquegeu un dispositiu.
- [Fotos, música i vídeo](/docs/guide/everdisk/everdisk-guide-media): compartiu tota la vostra biblioteca i ajusteu la qualitat.
- [Connectar a servidors](/docs/guide/everdisk/everdisk-guide-devices): arribeu a altres dispositius des d'Everdisk.
