---
title: "Partajare"
date: 2026-08-20
description: "Aflați cum funcționează partajarea în Everdisk: apăsați Start ca să transformați iPhone-ul sau iPad-ul într-un disc wireless, alegeți ce doriți să partajați (fișiere, foldere, fotografii și muzică), porniți cele cinci servere (DLNA, HTTP, WebDAV, SMB, FTP), criptați conexiunea SMB cu SMB3 (AES), citiți adresele de conectare, vedeți cine este conectat și mențineți partajarea activă prin Wi-Fi sau printr-un cablu USB."
keywords: ["partajare Everdisk", "disc wireless iPhone", "pornire partajare", "partajare fișiere iPhone", "partajare fotografii în rețea", "DLNA HTTP WebDAV FTP", "ce să partajați", "cum să vă conectați", "menține aplicația deschisă", "partajare prin Wi-Fi sau cablu USB"]
tags: ["everdisk", "ghid", "partajare"]
readingTime: 9
---


Fila **Partajare** este inima aplicației Everdisk. Aici vă transformați iPhone-ul sau iPad-ul într-un disc wireless, alegeți exact ce doriți să partajați și obțineți adresele pe care celelalte dispozitive le folosesc ca să se conecteze. Este prima filă pe care o vedeți când deschideți aplicația.

## Pornirea și oprirea partajării

În mijlocul ecranului de Partajare se află un buton mare, rotund.

- Apăsați **Start** ca să porniți toate serverele activate deodată. Butonul afișează **Se pornește…**, apoi **Stop** odată ce partajarea este activă.
- Apăsați **Stop** ca să opriți din nou totul. Dispozitivele conectate sunt deconectate.

Cât timp partajarea rulează, fișierele, fotografiile și muzica alese de dumneavoastră sunt disponibile pentru orice dispozitiv din aceeași rețea care se conectează folosind una dintre cele cinci metode de mai jos.

> Partajarea rulează doar cât timp aplicația este deschisă. Vedeți **Menține aplicația deschisă** aproape de finalul acestei pagini pentru a înțelege de ce și cum puteți menține transferurile mari în desfășurare.

## Alegeți ce doriți să partajați

Înainte de a porni, apăsați antetul **Ce partajați** ca să deschideți trei grupuri. Puteți partaja orice combinație dintre ele și trebuie să alegeți cel puțin un element înainte ca partajarea să poată începe.

**Fișiere și foldere**

- Folderul **Documente** propriu al aplicației este partajat în mod implicit. Puteți opri partajarea lui dacă preferați.
- Apăsați **Adaugă folder** ca să partajați un folder de oriunde de pe dispozitivul dumneavoastră sau **Adaugă fișier** ca să partajați fișiere individuale.
- Fiecare element partajat are un buton **Informații** și un buton **Oprește partajarea**.

**Poze și videoclipuri**

- Activați **Permite accesul la toată biblioteca foto** ca să partajați toată biblioteca dumneavoastră de fotografii și videoclipuri sau
- apăsați **Adaugă poze** ca să alegeți manual doar fotografiile și videoclipurile pe care doriți să le partajați.

**Muzică**

- Activați **Permite accesul la toată biblioteca muzicală** ca să partajați toată biblioteca dumneavoastră muzicală sau
- apăsați **Adaugă melodii** ca să partajați doar melodiile selectate.
- Piesele protejate (DRM) sau stocate doar în cloud nu pot fi partajate.

Dacă încercați să porniți fără să fi selectat nimic, Everdisk afișează o notă **Nimic de partajat**. Dacă modificați ce este partajat în timp ce partajarea rulează, apăsați **Stop**, apoi **Start** din nou ca să aplicați schimbarea.

## Cele cinci servere

Everdisk partajează același conținut în cinci moduri deodată. Fiecare este gândit pentru un alt tip de dispozitiv și fiecare poate fi activat sau dezactivat în **Setări → Partajare → Conexiuni**. În mod implicit, toate cele cinci sunt active.

- **TV și Media Center (DLNA)** - pentru televizoare smart și playere media. Vă descoperă singure dispozitivul și vă afișează fotografiile, videoclipurile și muzica, cu miniaturi de previzualizare.
- **Browser (HTTP)** - pentru orice telefon, tabletă sau computer. Cealaltă persoană deschide un link într-un browser web ca să răsfoiască și să descarce fișierele dumneavoastră. Nu trebuie instalat nimic.
- **Computer (WebDAV)** - pentru un Mac, un PC cu Windows sau o mașină Linux. Dispozitivul dumneavoastră apare ca o unitate de rețea obișnuită, așa că puteți trage fișiere în ambele sensuri.
- **Computer (avansat) (SMB)** - un disc de rețea pentru Mac, Windows și Linux. Pe un Mac apare de la sine în bara laterală Finder; pe Windows, îl deschideți în File Explorer cu o adresă `smb://`. Este singura conexiune pe care o puteți **cripta**, cu criptare SMB3 (AES).
- **Alte aplicații și dispozitive (FTP)** - pentru aplicații de fișiere și utilizatori avansați care vorbesc FTP.

Pentru instrucțiuni de conectare pas cu pas pentru fiecare tip, vedeți [Conectați-vă dispozitivele](/docs/guide/everdisk/everdisk-guide-connect).

## Cum să vă conectați și adresele de conectare

După ce apăsați Start, secțiunea **Cum vă conectați** afișează câte un card pentru fiecare server activ, cu **adresa** exactă pe care o tastați pe celălalt dispozitiv. Fiecare adresă se copiază ușor - apăsați pe ea ca să o copiați, folosiți butonul **Partajează** ca să o trimiteți sau apăsați butonul **info (ⓘ)** pentru instrucțiuni detaliate, specifice fiecărui protocol.

- Cardul DLNA afișează o adresă de descriere a dispozitivului care se termină în `/device-desc.xml`, pentru playerele care cer una.
- Când dispozitivul dumneavoastră este conectat la un Mac cu un cablu, apare o adresă suplimentară cu o insignă **Conexiune prin cablu**, care folosește numele `.local` al dispozitivului dumneavoastră.

Puteți deschide adresa și sub forma unui **cod QR**, ca să sară camera altui dispozitiv direct la ea.

## Cine este conectat

Secțiunea **Cine este conectat** listează în timp real dispozitivele conectate la dumneavoastră în acest moment. Apăsați butonul de mai multe acțiuni de lângă orice dispozitiv ca să alegeți **Blochează acest dispozitiv** dacă nu îl recunoașteți. Dispozitivele blocate se gestionează în [Acces și confidențialitate](/docs/guide/everdisk/everdisk-guide-access).

## Numele și avatarul dispozitivului dumneavoastră

Fiecare dispozitiv are un nume prietenos (de exemplu "Speedy-Hare") și un avatar colorat. Acesta este numele pe care un TV, un computer sau o altă aplicație îl afișează pentru dispozitivul dumneavoastră în rețea, așa că este ușor de recunoscut. Puteți genera din nou numele și avatarul gratuit sau puteți seta un nume, o pictogramă sau un avatar din fotografii personalizat cu Premium. Vedeți [Setări](/docs/guide/everdisk/everdisk-guide-settings).

## Partajarea prin Wi-Fi sau printr-un cablu USB

Partajarea poate rula în două situații:

- **Prin Wi-Fi** - dispozitivul dumneavoastră și celelalte dispozitive sunt în aceeași rețea Wi-Fi.
- **Printr-un cablu USB** - dispozitivul dumneavoastră este conectat la un **Mac** cu un cablu, chiar și atunci când nu există deloc Wi-Fi. Este mai rapid decât Wi-Fi și continuă să funcționeze într-un avion, într-un hotel sau într-o rețea blocată.

Dacă nu aveți nici Wi-Fi, nici cablu, butonul **Start** este dezactivat și apare o notă **Fără conexiune Wi-Fi**. Dacă se întrerupe conexiunea în timpul partajării, Everdisk oprește partajarea automat și vă anunță. Apăsați butonul info de pe oricare dintre aceste note pentru o explicație completă.

## Menține aplicația deschisă

Deoarece iPhone-ul sau iPad-ul dumneavoastră funcționează ca server, **partajarea funcționează doar cât timp Everdisk este deschis pe ecran**. Dacă închideți aplicația sau blocați dispozitivul pentru mult timp, sistemul poate pune aplicația în pauză și partajarea se oprește.

Pentru transferuri mari:

- Mențineți Everdisk deschis și în prim-plan.
- Conectați dispozitivul la o sursă de alimentare.
- Setați **Blocare automată** pe **Niciodată** în aplicația Setări din iOS cât timp faceți transferul.

Puteți activa **Anunță înainte de deconectare** (în Setări → Partajare), ca Everdisk să vă amintească să redeschideți aplicația înainte ca sistemul să o suspende. Apăsați butonul info de pe bannerul **Menține aplicația deschisă** pentru mai multe detalii.

## Pașii următori

- [Conectați-vă dispozitivele](/docs/guide/everdisk/everdisk-guide-connect) - conectați un TV, un computer, un browser, un telefon sau un cablu USB.
- [Acces și confidențialitate](/docs/guide/everdisk/everdisk-guide-access) - adăugați o parolă și controlați editarea.
- [Setări](/docs/guide/everdisk/everdisk-guide-settings) - activați sau dezactivați servere și reglați calitatea.
