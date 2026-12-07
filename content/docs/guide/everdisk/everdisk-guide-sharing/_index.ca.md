---
title: "Compartir"
date: 2026-08-20
description: "Apreneu com funciona la compartició a Everdisk: premeu Inicia per convertir el vostre iPhone o iPad en una unitat sense fil, trieu què compartir (arxius, carpetes, fotos i música), feu funcionar els cinc servidors (DLNA, HTTP, WebDAV, SMB, FTP), xifreu la connexió SMB amb SMB3 (AES), consulteu les adreces de connexió, mireu qui està connectat i mantingueu la compartició activa per Wi-Fi o per cable USB."
keywords: ["compartir Everdisk", "unitat sense fil iPhone", "iniciar compartició", "compartir arxius iPhone", "compartir fotos per xarxa", "DLNA HTTP WebDAV FTP", "què compartir", "com connectar", "mantenir l'app oberta", "compartir per Wi-Fi o cable USB"]
tags: ["everdisk", "guia", "compartir"]
readingTime: 9
---


La pestanya **Compartició** és el cor d'Everdisk. És on convertiu el vostre iPhone o iPad en una unitat sense fil, trieu exactament què voleu compartir i obteniu les adreces que fan servir els altres dispositius per connectar-s'hi. És la primera pestanya que veieu quan obriu l'app.

## Iniciar i aturar la compartició

Al centre de la pantalla de Compartir hi ha un botó rodó gran.

- Premeu **Inicia** per posar en línia tots els servidors que tingueu activats alhora. El botó mostra **S'està iniciant…** i després **Atura** un cop la compartició és activa.
- Premeu **Atura** per tornar-ho a posar tot fora de línia. Els dispositius connectats es desconnecten.

Mentre la compartició està en marxa, els arxius, fotos i música que heu triat estan disponibles per a qualsevol dispositiu de la mateixa xarxa que es connecti amb un dels cinc mètodes de sota.

> La compartició només funciona mentre l'app està oberta. Consulteu **Mantingueu l'app oberta** al final d'aquesta pàgina per saber-ne el motiu i com mantenir en marxa les transferències grans.

## Trieu què compartir

Abans de començar, premeu la capçalera **Què compartir** per obrir tres grups. Podeu compartir qualsevol combinació d'aquests i heu de triar com a mínim una cosa abans que la compartició pugui començar.

**Fitxers i carpetes**

- La carpeta **Documents** pròpia de l'app es comparteix per defecte. La podeu deixar de compartir si ho prefereixes.
- Premeu **Afegeix una carpeta** per compartir una carpeta de qualsevol lloc del vostre dispositiu, o **Afegeix un fitxer** per compartir arxius individuals.
- Cada element compartit té un botó **Informació** i un botó **Atura la compartició**.

**Fotos i vídeos**

- Activeu **Permet l'accés a tota la biblioteca de fotos** per compartir tota la vostra biblioteca de fotos i vídeos, o bé
- Premeu **Afegeix fotos** per triar a mà només les fotos i vídeos que voleu compartir.

**Música**

- Activeu **Permet l'accés a tota la biblioteca de música** per compartir tota la vostra biblioteca de música, o bé
- Premeu **Afegeix cançons** per compartir només cançons concretes.
- Les pistes protegides (DRM) o desades només al núvol no es poden compartir.

Si intenteu iniciar sense res seleccionat, Everdisk mostra un avís de **Res per compartir**. Si canvieu què es comparteix mentre la compartició està en marxa, **atureu-la i torneu a iniciar-la** per aplicar el canvi.

## Els cinc servidors

Everdisk comparteix el mateix contingut de cinc maneres alhora. Cadascuna està pensada per a un tipus de dispositiu diferent i cadascuna es pot activar o desactivar a **Configuració → Compartició → Connexions**. Per defecte les cinc estan activades.

- **TV i Centre multimèdia (DLNA)**: per a televisors i reproductors intel·ligents. Descobreixen el vostre dispositiu ells sols i mostren les vostres fotos, vídeos i música, amb miniatures de previsualització.
- **Navegador (HTTP)**: per a qualsevol telèfon, tauleta o ordinador. L'altra persona obre un enllaç al navegador per explorar i descarregar els vostres arxius. No cal instal·lar res.
- **Ordinador (WebDAV)**: per a un Mac, un PC amb Windows o una màquina Linux. El vostre dispositiu apareix com una unitat de xarxa normal, de manera que podeu arrossegar arxius en totes dues direccions.
- **Ordinador (avançat) (SMB)**: una unitat de xarxa per a Mac, Windows i Linux. En un Mac apareix per si sola a la barra lateral del Finder; a Windows, obriu-la a l'Explorador d'arxius amb una adreça `smb://`. És l'única connexió que podeu **xifrar**, amb xifratge SMB3 (AES).
- **Altres apps i dispositius (FTP)**: per a apps d'arxius i usuaris avançats que utilitzen FTP.

Per veure instruccions de connexió pas a pas per a cada tipus, consulteu [Connecteu els vostres dispositius](/docs/guide/everdisk/everdisk-guide-connect).

## Com connectar i adreces de connexió

Després de prémer Inicia, la secció **Com connectar-se** mostra una targeta per a cada servidor actiu amb l'**adreça** exacta que heu d'escriure a l'altre dispositiu. Cada adreça és fàcil de copiar: premeu-la per copiar-la, feu servir el botó **Comparteix** per enviar-la, o premeu el botó **d'informació (ⓘ)** per veure instruccions detallades específiques de cada protocol.

- La targeta DLNA mostra una adreça de descripció del dispositiu que acaba en `/device-desc.xml` per als reproductors que en demanen una.
- Quan el vostre dispositiu està connectat a un Mac amb un cable, apareix una adreça addicional amb una etiqueta **Connexió per cable** que fa servir el nom `.local` del vostre dispositiu.

També podeu obrir l'adreça com a **codi QR** perquè la càmera d'un altre dispositiu hi arribi directament.

## Qui està connectat

La secció **Qui està connectat** llista els dispositius connectats a vosaltres en temps real. Premeu el botó de més accions al costat de qualsevol dispositiu per **Bloqueja aquest dispositiu** si no el reconeixeu. Els dispositius bloquejats es gestionen a [Accés i privadesa](/docs/guide/everdisk/everdisk-guide-access).

## El nom i l'avatar del vostre dispositiu

Cada dispositiu té un nom amable (com ara "Speedy-Hare") i un avatar de color. Aquest és el nom que un televisor, un ordinador o una altra app mostra per al vostre dispositiu a la xarxa, de manera que és fàcil de reconèixer. Podeu regenerar el nom i l'avatar gratuïtament, o definir un nom, una icona o un avatar amb foto personalitzats amb Premium. Consulteu [Configuració](/docs/guide/everdisk/everdisk-guide-settings).

## Compartir per Wi-Fi o per cable USB

La compartició pot funcionar en dues situacions:

- **Per Wi-Fi**: el vostre dispositiu i els altres dispositius són a la mateixa xarxa Wi-Fi.
- **Per cable USB**: el vostre dispositiu està connectat a un **Mac** amb un cable, encara que no hi hagi gens de Wi-Fi. Això és més ràpid que el Wi-Fi i continua funcionant en un avió, en un hotel o en una xarxa bloquejada.

Si no hi ha ni Wi-Fi ni cable disponible, el botó **Inicia** queda desactivat i apareix un avís de **Sense connexió Wi-Fi**. Si la connexió es talla mentre compartiu, Everdisk atura la compartició automàticament i us ho fa saber. Premeu el botó d'informació de qualsevol d'aquests avisos per veure'n l'explicació completa.

## Mantingueu l'app oberta

Com que el vostre iPhone o iPad fa de servidor, **la compartició només funciona mentre Everdisk està obert a la pantalla**. Si tanqueu l'app o bloquegeu el dispositiu durant molta estona, el sistema pot pausar l'app i la compartició s'atura.

Per a transferències grans:

- Mantingueu Everdisk obert i en primer pla.
- Connecteu el dispositiu al corrent.
- Poseu el **Bloqueig automàtic** a **Mai** a l'app Configuració d'iOS mentre transferiu.

Podeu activar **Avisa abans de desconnectar** (a Configuració → Compartició) perquè Everdisk us recordi que heu de tornar a obrir l'app abans que el sistema la suspengui. Premeu el botó d'informació al bàner **Mantingueu l'app oberta** per veure'n més detalls.

## Passes següents

- [Connecteu els vostres dispositius](/docs/guide/everdisk/everdisk-guide-connect): connecteu un televisor, un ordinador, un navegador, un telèfon o un cable USB.
- [Accés i privadesa](/docs/guide/everdisk/everdisk-guide-access): afegiu una contrasenya i controleu l'edició.
- [Configuració](/docs/guide/everdisk/everdisk-guide-settings): activeu o desactiveu servidors i ajusteu la qualitat.
