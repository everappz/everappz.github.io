---
title: "Conectați-vă dispozitivele"
date: 2026-08-20
description: "Instrucțiuni pas cu pas pentru conectarea la discul dumneavoastră wireless Everdisk: urmăriți pe un smart TV prin DLNA, deschideți-vă fișierele în orice browser web, montați dispozitivul ca unitate de rețea în Finder, Windows sau Linux prin WebDAV sau SMB (cu criptare SMB3/AES opțională), conectați aplicații de fișiere prin FTP și transferați printr-un cablu USB la un Mac, fără Wi-Fi."
keywords: ["conectare la Everdisk", "streaming la TV DLNA", "deschidere fișiere în browser", "montare unitate de rețea Finder", "WebDAV Windows Linux", "aplicație de fișiere FTP", "transfer prin cablu USB Mac", "conectare iPhone la computer", "unitate de rețea iPhone"]
tags: ["everdisk", "ghid", "conectare"]
readingTime: 11
---


După ce apăsați **Start** pe ecranul de [Partajare](/docs/guide/everdisk/everdisk-guide-sharing), celelalte dispozitive se pot conecta la fișierele dumneavoastră în cinci moduri diferite. Alegeți metoda care se potrivește dispozitivului pe care doriți să îl folosiți. În fiecare caz, **adresa** exactă de care aveți nevoie este afișată în secțiunea **Cum vă conectați** de pe ecranul de Partajare.

> Ambele dispozitive trebuie să fie în **aceeași rețea Wi-Fi** - sau, în cazul unui Mac, conectate cu un **cablu USB** (vedeți ultima secțiune).

## Urmăriți pe un TV (DLNA)

Folosiți această metodă ca să afișați fotografii, videoclipuri și muzică pe un smart TV sau pe un player media.

1. În **Setări → Partajare → Conexiuni**, asigurați-vă că **TV și centru media** este activat (este activat în mod implicit).
2. Pe ecranul de Partajare, apăsați **Start**.
3. Pe televizorul dumneavoastră, deschideți playerul media integrat sau aplicația de server media (s-ar putea numi Media Player, SmartShare, AllShare sau ceva similar).
4. Dispozitivul dumneavoastră apare în lista de servere media după numele lui (de exemplu "Speedy-Hare"). Selectați-l.
5. Răsfoiți fotografiile, videoclipurile și muzica partajate și începeți redarea. Miniaturile de previzualizare apar automat.

Note:

- DLNA nu poate fi protejat cu parolă, așa că această conexiune este deschisă oricui se află în aceeași rețea Wi-Fi cât timp este activată.
- Dacă un videoclip nu se redă pe un TV mai vechi, scădeți calitatea video în **Setări → Partajare → Videoclipuri**, ca Everdisk să îl convertească într-un format mai compatibil.

## Deschideți într-un browser web (HTTP)

Folosiți această metodă ca să dați fișiere oricui are un browser web - nu trebuie instalată nicio aplicație.

1. În **Setări → Partajare → Conexiuni**, asigurați-vă că **Browser** este activat.
2. Apăsați **Start**.
3. Pe ecranul de Partajare, copiați adresa **Browser** (sau afișați-i codul QR).
4. Pe celălalt telefon, tabletă sau computer, deschideți orice browser web (Safari, Chrome, Edge, Firefox) și tastați acea adresă.
5. Pagina se deschide cu fișierele dumneavoastră partajate.

În browser, cealaltă persoană poate:

- Comuta între vizualizarea **listă** și **grilă** și sorta după nume, dată sau dimensiune.
- Vedea **miniaturi** reale pentru fotografii, videoclipuri, PDF-uri și coperte muzicale.
- Deschide o fotografie într-o **galerie** pe tot ecranul, cu glisare, ciupire pentru zoom și prezentare de diapozitive.
- Reda muzică într-un **player** integrat, cu coadă de redare, redare aleatorie și repetare.
- **Descărca** orice fișier sau descărca un folder întreg (ori mai multe elemente selectate) sub forma unui singur fișier **Archive.zip**.
- **Încărca** fișiere înapoi pe dispozitivul dumneavoastră - numai dacă ați activat **Editarea fișierelor** (vedeți [Acces și confidențialitate](/docs/guide/everdisk/everdisk-guide-access)).

## Folosiți-l ca unitate de rețea (WebDAV)

Folosiți această metodă ca să faceți dispozitivul dumneavoastră să apară ca un disc obișnuit pe un Mac, un PC cu Windows sau o mașină Linux, ca să puteți trage fișiere în ambele sensuri.

**Pe un Mac (Finder)**

1. În **Setări → Partajare → Conexiuni**, asigurați-vă că **Computer** este activat.
2. Apăsați **Start** și rețineți adresa **Computer (WebDAV)**.
3. În Finder, alegeți **Go → Connect to Server** (sau apăsați **⌘K**).
4. Tastați adresa WebDAV exact așa cum este afișată și dați clic pe **Connect**.
5. Introduceți utilizatorul și parola dacă ați setat una, altfel conectați-vă ca invitat.
6. Dispozitivul dumneavoastră se deschide ca orice altă unitate de rețea. Trageți fișiere în interior sau în exterior.

**Pe Windows**

1. Deschideți **File Explorer**, dați clic dreapta pe **This PC** și alegeți **Add a network location** (sau mapați o unitate de rețea).
2. Introduceți adresa WebDAV afișată în Everdisk.
3. Introduceți utilizatorul și parola dacă ați setat una.

**Pe Linux**

1. Deschideți managerul de fișiere și alegeți **Connect to Server** (sau folosiți `davs://` / `dav://`).
2. Introduceți adresa WebDAV afișată în Everdisk.

Dacă conexiunea este doar pentru citire sau bidirecțională depinde de setarea **Editarea fișierelor**. Cu ea activată, puteți copia fișiere pe dispozitivul dumneavoastră și le puteți redenumi sau șterge; cu ea dezactivată, unitatea este doar pentru citire.

## Conectați-vă prin SMB (unitate de rețea criptată)

SMB este o unitate de rețea pentru Mac, Windows și Linux, construită pe partajarea de fișiere deja existentă în aceste sisteme, așa că dispozitivul dumneavoastră apare ca o unitate de rețea obișnuită - și este singura conexiune pe care o puteți cripta.

1. În **Setări → Partajare → Conexiuni**, asigurați-vă că **Computer (avansat)** (conexiunea SMB) este activată.
2. Apăsați **Start** și rețineți adresa **SMB**, care arată ca `smb://192.168.1.20:4455/Share`.
3. Conectați-vă de pe computer:
   - **Mac:** dispozitivul dumneavoastră apare de la sine în **bara laterală Finder** la **Locations** (Network) - doar dați clic pe el și autentificați-vă. Pentru a vă conecta manual, alegeți **Go → Connect to Server** (**⌘K**) și introduceți adresa.
   - **Windows:** deschideți **File Explorer**, dați clic dreapta pe **This PC** și alegeți **Map network drive**, apoi introduceți `\\<address>\Share` folosind gazda și numele partajării de pe ecranul de Partajare (sau tastați adresa `smb://` în bara de adrese).
   - **Linux:** în managerul de fișiere alegeți **Connect to Server** și introduceți adresa.
4. Introduceți utilizatorul și parola dacă ați setat una, altfel conectați-vă ca invitat.
5. Partajarea se numește **Share**. Cu **Editarea fișierelor** activată puteți copia fișiere în ambele sensuri; cu ea dezactivată, este doar pentru citire.

**Activați criptarea (recomandat pe un Wi-Fi în care nu aveți încredere)**

SMB este singura conexiune Everdisk care poate fi criptată. Ca să protejați fiecare transfer cu **criptare SMB3 (AES)**:

1. În **Setări → Partajare → Acces**, setați un **Utilizator** și o **Parolă** - conexiunile criptate nu pot fi anonime.
2. În **Setări → Partajare**, activați **Solicită criptare SMB**.
3. Apăsați **Stop**, apoi **Start** din nou, ca modificarea să intre în vigoare.

Clientul dumneavoastră trebuie să accepte SMB3 - Finder-ul de pe un Mac modern sau **Windows 10 și versiunile ulterioare**. Criptarea SMB este o funcție Premium.

## Conectați o aplicație de fișiere (FTP)

Folosiți această metodă pentru aplicațiile de gestionare și transfer de fișiere care vorbesc FTP (de exemplu FileZilla sau Cyberduck pe un computer).

1. În **Setări → Partajare → Conexiuni**, asigurați-vă că **Alte aplicații și dispozitive** este activat.
2. Apăsați **Start** și rețineți adresa **FTP**.
3. În aplicația FTP, adăugați o conexiune nouă folosind acea adresă.
4. Introduceți utilizatorul și parola dacă ați setat una sau lăsați-le goale pentru acces anonim.

## Transferați printr-un cablu USB (Mac, fără Wi-Fi)

Folosiți această metodă atunci când nu aveți Wi-Fi sau când doriți cel mai rapid și mai privat transfer. Funcționează doar cu un **Mac**.

1. Conectați iPhone-ul sau iPad-ul la Mac cu cablul obișnuit de încărcare.
2. Dacă vi se cere pe dispozitiv, apăsați **Trust This Computer**.
3. În Everdisk, apăsați **Start**. Apare o notă **Conexiune rapidă disponibilă**, iar ecranul de Partajare afișează o adresă suplimentară cu o insignă **Conexiune prin cablu** care se termină în `.local`.
4. Pe Mac, deschideți Finder → **Go → Connect to Server** (**⌘K**) și introduceți acea adresă `.local` (funcționează atât pentru conexiunea Browser, cât și pentru Computer).
5. Dispozitivul dumneavoastră se deschide prin cablu - mai rapid decât prin Wi-Fi, iar datele nu ajung niciodată la router sau pe internet.

Note:

- Folosiți **numele `.local`**, nu o adresă IP (adresele IP funcționează doar prin Wi-Fi) și niciodată `localhost`.
- Calea prin cablu este **doar pentru Mac**. PC-urile cu Windows și dispozitivele Android trebuie să folosească Wi-Fi.
- Puteți trage fișiere și în folderul Everdisk folosind Finder pe un Mac sau aplicația Apple Devices (ori iTunes) pe Windows, prin partajarea standard de fișiere din iOS.

## Pașii următori

- [Acces și confidențialitate](/docs/guide/everdisk/everdisk-guide-access) - adăugați o parolă, permiteți încărcări, blocați un dispozitiv.
- [Fotografii, muzică și video](/docs/guide/everdisk/everdisk-guide-media) - partajați întreaga bibliotecă și setați calitatea.
- [Conectați-vă la servere](/docs/guide/everdisk/everdisk-guide-devices) - ajungeți la alte dispozitive din Everdisk.
