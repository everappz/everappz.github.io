---
title: "Acces și confidențialitate"
date: 2026-08-20
description: "Mențineți partajarea Everdisk în siguranță: protejați accesul cu un utilizator și o parolă, criptați conexiunea SMB cu SMB3 (AES), controlați dacă dispozitivele conectate pot încărca, redenumi și șterge prin Editarea fișierelor, blocați dispozitivele necunoscute, alegeți între coș de gunoi și ștergere permanentă și înțelegeți de ce totul rămâne în rețeaua dumneavoastră locală."
keywords: ["protejare cu parolă Everdisk", "criptare SMB", "criptare SMB3 AES", "comutator editare fișiere", "blocare dispozitiv", "dispozitive blocate", "ștergere permanentă fișiere", "doar rețea locală", "partajare privată de fișiere", "DLNA fără parolă", "siguranță în rețea"]
tags: ["everdisk", "ghid", "acces", "confidențialitate", "securitate"]
readingTime: 8
---


Everdisk vă păstrează fișierele în propria dumneavoastră rețea și vă oferă controale simple asupra a cine le poate accesa și ce poate face. Găsiți aceste controale în **Setări → Partajare → Acces**, plus câteva setări conexe în Managerul de fișiere.

## Protejați accesul cu un utilizator și o parolă

În mod implicit, oricine se află în aceeași rețea și vă are adresa poate deschide fișierele dumneavoastră partajate. Ca să impuneți o autentificare:

1. Mergeți la **Setări → Partajare → Acces**.
2. Introduceți un **Utilizator** și o **Parolă**.
3. Acum conexiunile **Browser (HTTP)**, **Computer (WebDAV)**, **Computer (avansat) (SMB)** și **Alte aplicații și dispozitive (FTP)** cer toate acele detalii înainte de a vă afișa fișierele.

Lăsați ambele câmpuri goale pentru acces deschis. Parola dumneavoastră este stocată în siguranță în Keychain-ul dispozitivului.

> **DLNA este întotdeauna deschis.** Conexiunea TV și Media Center (DLNA) nu poate fi protejată cu parolă, așa că odată ce este activată, orice dispozitiv din aceeași rețea Wi-Fi vă poate răsfoi conținutul media partajat. Dezactivați-o dacă doriți doar conexiuni protejate și partajați doar în rețele în care aveți încredere.

## Criptați conexiunea SMB (SMB3 / AES)

Un utilizator și o parolă controlează **cine** se poate conecta, dar datele în sine circulă totuși necriptate pe majoritatea conexiunilor. **SMB este singura conexiune pe care Everdisk o poate cripta**, ceea ce codifică fiecare transfer, astfel încât nimeni altcineva din aceeași rețea să nu-l poată citi.

Ca să o activați:

1. Setați un **Utilizator** și o **Parolă** ca mai sus - conexiunile criptate nu pot fi anonime.
2. Mergeți la **Setări → Partajare** și activați **Solicită criptare SMB**.
3. Apăsați **Stop**, apoi **Start** din nou, ca modificarea să intre în vigoare.

Fiecare transfer SMB este apoi protejat cu **criptare SMB3 (AES)**. Dispozitivul care se conectează trebuie să accepte SMB3 - Finder-ul de pe un Mac modern sau **Windows 10 și versiunile ulterioare**. Este o alegere excelentă pe un Wi-Fi în care nu aveți deplină încredere. Criptarea SMB este o funcție Premium.

## Permiteți sau blocați editarea (Editarea fișierelor)

Comutatorul **Editarea fișierelor** controlează dacă dispozitivele conectate pot doar să vă vadă fișierele sau le pot și modifica.

- **Activat** (varianta implicită): dispozitivele conectate pot **încărca, redenumi și șterge** fișierele dumneavoastră partajate - așa că dispozitivul dumneavoastră funcționează ca o unitate de rețea reală, bidirecțională.
- **Dezactivat**: fișierele dumneavoastră partajate sunt **doar pentru citire**. Ceilalți le pot vedea și descărca, dar nu pot adăuga sau modifica nimic.

Activarea lui afișează un scurt avertisment, pentru că le permite altor persoane să vă modifice fișierele. Poartă o insignă **Important** cât timp este activat.

## Blocați un dispozitiv

Dacă vedeți un dispozitiv pe care nu îl recunoști:

1. Pe ecranul de Partajare, găsiți-l la **Cine este conectat**.
2. Apăsați butonul lui de mai multe acțiuni și alegeți **Blochează acest dispozitiv**.

Dispozitivele blocate sunt listate în **Setări → Partajare → Acces → Dispozitive blocate**, unde puteți **debloca** unul sau puteți alege **Deblochează toate dispozitivele**. Blocarea urmărește dispozitivul chiar dacă adresa lui din rețea se schimbă (pentru conexiunile Browser, Computer și TV).

## Coș de gunoi vs. ștergere permanentă

Când un fișier este șters - de dumneavoastră în managerul de fișiere sau de un dispozitiv conectat - el ajunge în mod normal într-un **coș de gunoi** recuperabil, ca să îl puteți aduce înapoi.

Dacă preferați ca fișierele să fie eliminate imediat, fără posibilitatea de recuperare, activați **Șterge definitiv fișierele** în **Setări → Manager de fișiere → Se șterg fișierele**. Această opțiune este dezactivată în mod implicit. **Afectează managerul de fișiere de pe dispozitiv** și **ștergerile făcute în rețea**; nu schimbă felul în care biblioteca foto sau biblioteca muzicală a sistemului gestionează ștergerea.

## Totul rămâne local

Everdisk partajează doar în **rețeaua dumneavoastră locală** - nimic nu este încărcat pe internet și nu există niciun cont cloud la mijloc. Câteva lucruri de care merită să știți:

- Everdisk are nevoie de permisiunea iOS **Rețea locală**, ca dispozitivele din apropiere să îl poată găsi. Dacă acea permisiune este dezactivată, o notă vă explică cum să o reactivați în aplicația Setări din iOS.
- Pentru cea mai mare confidențialitate, partajați doar cât timp sunteți într-o rețea Wi-Fi **de acasă sau privată** în care aveți încredere și fiți atent în rețelele Wi-Fi publice. Un utilizator și o parolă ajută, dar nu înlocuiesc o rețea de încredere.
- **Cea mai privată opțiune dintre toate este un cablu USB către un Mac** - datele trec direct prin cablu și nu ajung niciodată la router sau pe internet. Consultați [Conectați-vă dispozitivele](/docs/guide/everdisk/everdisk-guide-connect).

## Pașii următori

- [Partajare](/docs/guide/everdisk/everdisk-guide-sharing) - alegeți ce doriți să partajați și porniți partajarea.
- [Setări](/docs/guide/everdisk/everdisk-guide-settings) - toate setările de Acces și Manager de fișiere într-un singur loc.
