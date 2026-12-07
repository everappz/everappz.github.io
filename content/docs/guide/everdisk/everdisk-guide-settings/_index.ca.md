---
title: "Configuració"
date: 2026-08-20
description: "Un recorregut complet per la configuració d'Everdisk: perfil del dispositiu (nom i avatar), els cinc servidors de connexió, els controls d'accés, el xifratge SMB (SMB3/AES), la qualitat de fotos i vídeos, els ports personalitzats, les miniatures DLNA, les opcions de xarxa i transferència, les opcions del gestor d'arxius i Premium."
keywords: ["configuració Everdisk", "nom avatar dispositiu", "servidors de connexió", "qualitat foto vídeo", "ports personalitzats HTTP WebDAV FTP", "miniatures DLNA", "transferències paral·leles", "eliminar arxius permanentment", "memòria cau de miniatures", "Everdisk Premium"]
tags: ["everdisk", "guia", "configuracio"]
readingTime: 12
---


La pestanya **Configuració** agrupa tot en cinc àrees (**Compartició**, **Xarxa**, **Gestor de fitxers**, **Visualitzadors** i **Aparença**) més Premium, avisos, ajuda, comentaris i enllaços legals. Aquesta pàgina explica en detall la configuració de Compartició, Xarxa i Gestor de fitxers; **Visors** tria quin visor obre els fitxers PDF, Word, de full de càlcul, de presentació i OpenDocument, i **Aparença** defineix el mode clar/fosc i el color de realç. Aquesta pàgina explica cada ajust i el seu valor per defecte.

## Premium

A la part superior de Configuració veieu el vostre estat Premium, o un botó **Passa a Premium**. Everdisk és gratuït per fer-lo servir amb uns quants límits; una compra única de **Premium Lifetime** els elimina. Consulteu [Premium](#premium-lifetime) al final d'aquesta pàgina.

## Configuració de Compartir

### General

- **Inicia la compartició del dispositiu automàticament**: inicia la compartició tan aviat com obriu l'app. *(Premium.)*
- **Comparteix la carpeta Documents**: comparteix la carpeta Documents pròpia de l'app. Activat per defecte.
- **Avisa abans de desconnectar**: us recorda que heu de tornar a obrir l'app abans que el sistema la suspengui en segon pla. Desactivat per defecte; la primera vegada demana permís per a les notificacions.

### Perfil del dispositiu

- **Nom del dispositiu**: el nom amb què els altres dispositius us veuen a la xarxa. Premeu per editar-lo. *(Premium.)*
- **Avatar del dispositiu**: la icona i el color de fons del vostre dispositiu. Podeu triar una icona, un degradat de fons o **triar un avatar de Fotos**. *(Premium.)*
- **Torna a generar el nom i l'avatar** i **Torna a generar l'avatar**: obteniu un nom i/o avatar aleatoris nous. *(Gratuït.)*

### Accés

- **Inici de sessió** i **Contrasenya**: exigeix un inici de sessió per a les connexions del Navegador, l'Ordinador i les Altres apps.
- **Edició de fitxers**: permet que els dispositius connectats pugin, canviïn el nom i eliminin. Activat per defecte.
- **Dispositius bloquejats**: gestioneu els dispositius que heu bloquejat.

Consulteu [Accés i privadesa](/docs/guide/everdisk/everdisk-guide-access) per veure'n els detalls.

### Connexions

Activeu o desactiveu cada servidor. Els cinc estan activats per defecte, i cadascun té un botó d'informació (ⓘ) amb instruccions de connexió:

- **Televisor i centre multimèdia** (DLNA)
- **Navegador** (HTTP)
- **Ordinador** (WebDAV)
- **Altres aplicacions i dispositius** (FTP)
- **Ordinador (avançat)** (SMB): una unitat de xarxa per a Mac, Windows i Linux; en un Mac apareix per si sola a la barra lateral del Finder. L'única connexió que es pot xifrar.

### Fotos

- **Format**: Original o El més compatible (JPEG).
- **Qualitat**: Original, Alta, Mitjana o Baixa.

Qualsevol opció que no sigui Original converteix les fotos a mesura que es comparteixen, cosa que és més lenta. La conversió és una funció Premium.

### Vídeos

- **Format**: Original o El més compatible (H.264 MP4).
- **Qualitat**: Original, Alta, Mitjana o Baixa.

La mateixa idea que amb les Fotos: l'Original és el més ràpid, i la conversió és Premium. Baixeu la qualitat si un televisor antic no pot reproduir un vídeo.

### Avançat

- **Port HTTP** (per defecte 80), **Port WebDAV** (per defecte 8080), **Port SMB** (per defecte 4455), **Port FTP** (per defecte 2121). El DLNA tria el seu port automàticament. *(Canviar els ports és Premium; els usuaris gratuïts poden veure'n els valors.)*

### Xifratge SMB

- **Requereix xifratge SMB**: xifra cada transferència SMB amb **xifratge SMB3 (AES)** perquè ningú més de la xarxa no pugui llegir els vostres arxius. Desactivat per defecte. Necessita un **inici de sessió i una contrasenya** definits a dalt (les connexions xifrades no poden ser anònimes) i un client compatible amb SMB3, com el Finder d'un Mac modern o Windows 10 i posteriors. Els canvis tenen efecte el següent cop que inicieu la compartició. *(Premium.)*

### Miniatures DLNA

- **Mostra miniatures**: publica imatges de previsualització per als televisors. Activat per defecte (gratuït).
- Trieu quines mides publicar: **Petit (160 px)**, **Mitjà (640 px)**, **Gran (1024 px)**, **Molt gran (4096 px)**.

## Configuració de Xarxa

- **Transferències de fitxers**: feu servir només **Wi-Fi**, o **Wi-Fi i dades mòbils**, per a les descàrregues i pujades. Per defecte Wi-Fi.
- **Límit de transferències paral·leles**: quantes transferències s'executen alhora. Per defecte 5.
- **Transferències en segon pla**: manté les transferències en marxa mentre feu servir altres pantalles. Activat per defecte.
- **Miniatures dels fitxers**: si es descarreguen miniatures dels arxius d'altres dispositius només per Wi-Fi o també per dades mòbils. Per defecte Wi-Fi.

## Configuració del Gestor d'arxius

- **Elimina els fitxers permanentment**: elimina immediatament sense paperera. Desactivat per defecte. Consulteu [Accés i privadesa](/docs/guide/everdisk/everdisk-guide-access).
- **Memòria cau de miniatures**: mireu quant espai fan servir les miniatures en cau, i **Esborra la memòria cau de miniatures**.

## Avisos

- **Restablir tots els missatges d'avís**: recupera els bàners de consells que heu tancat. El trobareu a la pantalla principal de Configuració, a **Avisos**.

## Comentaris i informació legal

A la part inferior podeu **Valora aquesta app**, **Envia comentaris**, **Obtén més apps** i obrir els **Termes i condicions** i la **Política de privadesa**.

## Premium Lifetime

Everdisk és gratuït per fer-lo servir. Una única compra de **Premium Lifetime** (un pagament únic, no una subscripció) desbloqueja:

- **Carpetes il·limitades**: compartiu més de 5 carpetes.
- **Connexions il·limitades**: deseu més de 10 servidors a la pestanya Dispositius.
- **Conversió de fotos i vídeos**: compartiu en qualsevol qualitat que no sigui Original.
- **Configuració avançada del servidor**: definiu els vostres propis ports HTTP, WebDAV, SMB i FTP, i exigiu el xifratge SMB3 (AES) per a les transferències SMB.
- **Inicia la compartició automàticament**: inicia la compartició automàticament quan obriu l'app.
- **Personalització del dispositiu**: un nom de dispositiu, una icona d'avatar, un degradat de fons o un avatar amb foto personalitzats.

Premium està vinculat al vostre Apple ID. Feu servir **Restaura les compres** per desbloquejar-lo als vostres altres dispositius amb la mateixa sessió d'Apple ID iniciada.

## Passes següents

- [Compartir](/docs/guide/everdisk/everdisk-guide-sharing): la pantalla de Compartir en detall.
- [Accés i privadesa](/docs/guide/everdisk/everdisk-guide-access): contrasenyes, edició i bloqueig.
- [Preguntes freqüents](/docs/faq/everdisk): respostes ràpides a preguntes habituals.
