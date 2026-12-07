---
title: "Accés i privadesa"
date: 2026-08-20
description: "Mantingueu segura la vostra compartició d'Everdisk: protegiu l'accés amb un inici de sessió i una contrasenya, xifreu la connexió SMB amb SMB3 (AES), controleu si els dispositius connectats poden pujar, canviar el nom i eliminar amb l'Edició d'arxius, bloquegeu dispositius desconeguts, trieu entre paperera i eliminació permanent i enteneu per què tot es queda a la vostra xarxa local."
keywords: ["protecció amb contrasenya Everdisk", "xifratge SMB", "xifratge SMB3 AES", "commutador edició d'arxius", "bloquejar dispositiu", "dispositius bloquejats", "eliminar arxius permanentment", "només xarxa local", "compartició d'arxius privada", "DLNA sense contrasenya", "seguretat de xarxa"]
tags: ["everdisk", "guia", "acces", "privadesa", "seguretat"]
readingTime: 8
---


Everdisk manté els vostres arxius a la vostra pròpia xarxa i us dona controls senzills sobre qui hi pot arribar i què hi pot fer. Aquests controls els trobareu a **Configuració → Compartició → Accés**, més uns quants ajustos relacionats al Gestor de fitxers.

## Protegiu l'accés amb un inici de sessió i una contrasenya

Per defecte, qualsevol persona de la mateixa xarxa que tingui la vostra adreça pot obrir els vostres arxius compartits. Per exigir un inici de sessió:

1. Aneu a **Configuració → Compartició → Accés**.
2. Introduïu un **Inici de sessió** i una **Contrasenya**.
3. Ara les connexions del **Navegador (HTTP)**, l'**Ordinador (WebDAV)**, l'**Ordinador (avançat) (SMB)** i les **Altres apps i dispositius (FTP)** demanen totes aquestes dades abans de mostrar els vostres arxius.

Deixeu tots dos camps buits per a l'accés obert. La vostra contrasenya es desa de manera segura al Keychain del dispositiu.

> **El DLNA sempre és obert.** La connexió TV i Centre multimèdia (DLNA) no es pot protegir amb contrasenya, així que un cop està activada, qualsevol dispositiu de la mateixa Wi-Fi pot explorar el vostre contingut multimèdia compartit. Desactiveu-la si només voleu connexions protegides, i compartiu només en xarxes en les quals confieu.

## Xifreu la connexió SMB (SMB3 / AES)

Un inici de sessió i una contrasenya controlen **qui** es pot connectar, però les dades en si encara viatgen sense xifrar a la majoria de connexions. **SMB és l'única connexió que Everdisk pot xifrar**, cosa que codifica cada transferència perquè ningú més de la mateixa xarxa no la pugui llegir.

Per activar-ho:

1. Definiu un **Inici de sessió** i una **Contrasenya** com més amunt - les connexions xifrades no poden ser anònimes.
2. Aneu a **Configuració → Compartició** i activeu **Requereix xifratge SMB**.
3. **Atura i Inicia** la compartició de nou perquè el canvi tingui efecte.

Cada transferència SMB queda llavors protegida amb **xifratge SMB3 (AES)**. El dispositiu que es connecta ha de ser compatible amb SMB3 - el Finder d'un Mac modern, o **Windows 10 i posteriors**. És una opció excel·lent en un Wi-Fi en què no confieu del tot. El Xifratge SMB és una funció Premium.

## Permeteu o bloquegeu l'edició (Edició d'arxius)

El commutador **Edició de fitxers** controla si els dispositius connectats només poden mirar els vostres arxius, o també poden canviar-los.

- **Activat** (per defecte): els dispositius connectats poden **pujar, canviar el nom i eliminar** els vostres arxius compartits, de manera que el vostre dispositiu funciona com una unitat de xarxa bidireccional real.
- **Desactivat**: els vostres arxius compartits són de **només lectura**. Els altres poden veure'ls i descarregar-los, però no poden afegir ni canviar res.

Activar-lo mostra un avís breu perquè permet que altres persones modifiquin els vostres arxius. Duu una etiqueta **Important** mentre està activat.

## Bloquegeu un dispositiu

Si veieu un dispositiu que no reconeixeu:

1. A la pantalla de Compartir, trobeu-lo a **Qui està connectat**.
2. Premeu el seu botó de més accions i trieu **Bloqueja aquest dispositiu**.

Els dispositius bloquejats es llisten a **Configuració → Compartició → Accés → Dispositius bloquejats**, on podeu **desbloquejar-ne** un o **Desbloqueja tots els dispositius**. El bloqueig segueix el dispositiu encara que la seva adreça de xarxa canviï (per a les connexions del Navegador, l'Ordinador i el televisor).

## Paperera vs. eliminació permanent

Quan s'elimina un arxiu (per vosaltres al gestor d'arxius, o per un dispositiu connectat) normalment va a una **paperera** recuperable perquè el pugueu recuperar.

Si preferiu que els arxius s'eliminin immediatament sense recuperació, activeu **Elimina els fitxers permanentment** a **Configuració → Gestor de fitxers → S'estan suprimint els fitxers**. Això està desactivat per defecte. **Afecta el gestor d'arxius del dispositiu** i les **eliminacions fetes per la xarxa**; no canvia com gestionen l'eliminació la Fototeca ni la Biblioteca de música del sistema.

## Tot es queda en local

Everdisk comparteix només per la vostra **xarxa local**: no es puja res a internet i no hi ha cap compte al núvol pel mig. Val la pena saber unes quantes coses:

- Everdisk necessita el permís de **Xarxa local** d'iOS perquè els dispositius propers el puguin trobar. Si aquest permís està desactivat, un avís explica com tornar-lo a activar a l'app Configuració d'iOS.
- Per obtenir la màxima privadesa, compartiu només mentre sigueu en una xarxa Wi-Fi **domèstica o privada** en la qual confieu, i aneu amb compte amb les Wi-Fi públiques. Un inici de sessió i una contrasenya ajuden, però no substitueixen una xarxa de confiança.
- L'**opció més privada de totes és un cable USB a un Mac**: les dades van directament pel cable i mai no toquen el router ni internet. Consulteu [Connecteu els vostres dispositius](/docs/guide/everdisk/everdisk-guide-connect).

## Passes següents

- [Compartir](/docs/guide/everdisk/everdisk-guide-sharing): trieu què compartir i inicieu la compartició.
- [Configuració](/docs/guide/everdisk/everdisk-guide-settings): tots els ajustos d'Accés i del Gestor d'arxius en un sol lloc.
