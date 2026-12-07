---
title: "Setări"
date: 2026-08-20
description: "Un tur complet al setărilor Everdisk: profilul dispozitivului (nume și avatar), cele cinci servere de conexiune, controale de acces, criptarea SMB (SMB3/AES), calitatea fotografiilor și videoclipurilor, porturi personalizate, miniaturi DLNA, opțiuni de rețea și transfer, opțiuni ale managerului de fișiere și Premium."
keywords: ["setări Everdisk", "nume avatar dispozitiv", "servere de conexiune", "calitate foto video", "porturi personalizate HTTP WebDAV FTP", "miniaturi DLNA", "transferuri paralele", "ștergere permanentă fișiere", "cache miniaturi", "Everdisk Premium"]
tags: ["everdisk", "ghid", "setări"]
readingTime: 12
---


Fila **Setări** grupează totul în cinci zone - **Partajare**, **Rețea**, **Manager de fișiere**, **Vizualizatoare** și **Aspect** - plus Premium, notificări, ajutor, feedback și linkuri legale. Această pagină explică în detaliu setările Partajare, Rețea și Manager de fișiere; **Vizualizatoare** alege ce vizualizator deschide fișierele PDF, Word, foi de calcul, prezentări și OpenDocument, iar **Aspect** setează modul luminos/întunecat și culoarea de accent. Această pagină explică fiecare setare și valoarea ei implicită.

## Premium

În partea de sus a Setărilor vedeți statusul dvs. Premium sau un buton **Treci la Premium**. Everdisk se folosește gratuit, cu câteva limite; o achiziție **Premium Lifetime**, o singură dată, le elimină. Consultați [Premium](#premium-lifetime) la finalul acestei pagini.

## Setări de partajare

### General

- **Pornește automat partajarea dispozitivului** - pornește partajarea imediat ce deschideți aplicația. *(Premium.)*
- **Partajează dosarul Documente** - partajează folderul Documente propriu al aplicației. Activat în mod implicit.
- **Anunță înainte de deconectare** - vă amintește să redeschideți aplicația înainte ca sistemul să o suspende în fundal. Dezactivat în mod implicit; cere permisiunea pentru notificări prima dată.

### Profilul dispozitivului

- **Numele dispozitivului** - numele pe care celelalte dispozitive îl văd pentru dvs. în rețea. Apăsați ca să îl editați. *(Premium.)*
- **Avatarul dispozitivului** - pictograma și culoarea de fundal pentru dispozitivul dvs. Puteți alege o pictogramă, un gradient de fundal sau puteți folosi **Alege avatar din Fotografii**. *(Premium.)*
- **Regenerează numele și avatarul** și **Regenerează avatarul** - obține un nume și/sau un avatar nou, aleatoriu. *(Gratuit.)*

### Acces

- **Utilizator** și **Parolă** - impune o autentificare pentru conexiunile Browser, Computer și Alte aplicații.
- **Editarea fișierelor** - permite dispozitivelor conectate să încarce, să redenumească și să șteargă. Activat în mod implicit.
- **Dispozitive blocate** - gestionează dispozitivele pe care le-ați blocat.

Consultați [Acces și confidențialitate](/docs/guide/everdisk/everdisk-guide-access) pentru detalii.

### Conexiuni

Activați sau dezactivați fiecare server. Toate cele cinci sunt activate în mod implicit, iar fiecare are un buton info (ⓘ) cu instrucțiuni de conectare:

- **TV și centru media** (DLNA)
- **Browser** (HTTP)
- **Computer** (WebDAV)
- **Alte aplicații și dispozitive** (FTP)
- **Computer (avansat)** (SMB) - un disc de rețea pentru Mac, Windows și Linux; pe un Mac apare de la sine în bara laterală Finder. Singura conexiune care poate fi criptată.

### Fotografii

- **Format** - Original sau Cel mai compatibil (JPEG).
- **Calitate** - Original, Ridicată, Medie sau Scăzută.

Orice altceva în afară de Original convertește fotografiile în timp ce sunt partajate, ceea ce este mai lent. Conversia este o funcție Premium.

### Videoclipuri

- **Format** - Original sau Cel mai compatibil (H.264 MP4).
- **Calitate** - Original, Ridicată, Medie sau Scăzută.

Aceeași idee ca la Fotografii: Originalul este cel mai rapid, iar conversia este Premium. Scădeți calitatea dacă un TV mai vechi nu poate reda un videoclip.

### Avansat

- **Port HTTP** (implicit 80), **Port WebDAV** (implicit 8080), **Port SMB** (implicit 4455), **Port FTP** (implicit 2121). DLNA își alege portul automat. *(Schimbarea porturilor este Premium; utilizatorii versiunii gratuite pot vedea valorile.)*

### Criptare SMB

- **Solicită criptare SMB** - criptează fiecare transfer SMB cu **criptare SMB3 (AES)**, astfel încât nimeni altcineva din rețea să nu vă poată citi fișierele. Dezactivat în mod implicit. Are nevoie de un **utilizator și o parolă** setate mai sus (conexiunile criptate nu pot fi anonime) și de un client care acceptă SMB3, precum Finder-ul de pe un Mac modern sau Windows 10 și versiunile ulterioare. Modificările intră în vigoare data următoare când porniți partajarea. *(Premium.)*

### Miniaturi DLNA

- **Afișează miniaturile** - publică imagini de previzualizare pentru televizoare. Activat în mod implicit (gratuit).
- Alegeți ce dimensiuni să publicați: **Mic (160 px)**, **Mediu (640 px)**, **Mare (1024 px)**, **Foarte mare (4096 px)**.

## Setări de rețea

- **Transferuri de fișiere** - folosește doar **Wi-Fi** sau **Wi-Fi și date mobile** pentru descărcări și încărcări. Implicit Wi-Fi.
- **Limită transferuri paralele** - câte transferuri rulează deodată. Implicit 5.
- **Transferuri în fundal** - menține transferurile în desfășurare în timp ce folosiți alte ecrane. Activat în mod implicit.
- **Miniaturi pentru fișiere** - dacă miniaturile pentru fișierele de pe alte dispozitive să fie preluate doar prin Wi-Fi sau și prin date mobile. Implicit Wi-Fi.

## Setări ale managerului de fișiere

- **Șterge definitiv fișierele** - șterge imediat, fără coș de gunoi. Dezactivat în mod implicit. Consultați [Acces și confidențialitate](/docs/guide/everdisk/everdisk-guide-access).
- **Memorie cache pentru miniaturi** - vedeți cât spațiu ocupă miniaturile din cache și alegeți **Golește memoria cache pentru miniaturi**.

## Notificări

- **Resetează toate mesajele de notificare** - readuce bannerele cu sfaturi pe care le-ați închis. O găsiți pe ecranul principal Setări, la **Notificări**.

## Feedback și aspecte legale

În partea de jos puteți folosi **Evaluează această aplicație**, **Trimite feedback**, **Descoperă mai multe aplicații** și puteți deschide **Termeni și condiții** și **Politica de confidențialitate**.

## Premium Lifetime

Everdisk se folosește gratuit. O singură achiziție **Premium Lifetime** - o plată unică, nu un abonament - deblochează:

- **Foldere nelimitate** - partajați mai mult de 5 foldere.
- **Conexiuni nelimitate** - salvați mai mult de 10 servere în fila Dispozitive.
- **Conversia pozelor și a videoclipurilor** - partajați în orice calitate diferită de Original.
- **Configurare avansată a serverului** - setați-vă propriile porturi HTTP, WebDAV, SMB și FTP și solicitați criptarea SMB3 (AES) pentru transferurile SMB.
- **Pornire automată a partajării** - pornește partajarea automat când deschideți aplicația.
- **Personalizare dispozitiv** - un nume de dispozitiv, o pictogramă de avatar, un gradient de fundal sau un avatar din fotografii personalizate.

Premium este legat de Apple ID-ul dvs. Folosiți **Restabilește achizițiile** ca să îl deblocați pe celelalte dispozitive ale dvs. autentificate cu același Apple ID.

## Pașii următori

- [Partajare](/docs/guide/everdisk/everdisk-guide-sharing) - ecranul de Partajare în detaliu.
- [Acces și confidențialitate](/docs/guide/everdisk/everdisk-guide-access) - parole, editare și blocare.
- [Întrebări frecvente](/docs/faq/everdisk) - răspunsuri rapide la întrebări frecvente.
