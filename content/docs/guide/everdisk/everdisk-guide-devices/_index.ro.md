---
title: "Conectați-vă la servere"
date: 2026-08-20
description: "Folosiți fila Dispozitive din Everdisk ca să vă conectați la alte servere din rețeaua dvs. Adăugați și răsfoiți servere DLNA, WebDAV, FTP, SFTP și SMB și unități NAS, redați în flux audio și video, descărcați fișiere și creați, încărcați, redenumiți, mutați sau ștergeți pe serverele care permit acest lucru."
keywords: ["fila Dispozitive Everdisk", "conectare la NAS", "client DLNA iPhone", "client WebDAV iPhone", "client FTP iPhone", "client SFTP iPhone", "client SMB iPhone", "conectare la partajare SMB", "răsfoire server de rețea", "streaming de pe NAS", "descărcare de pe server", "conectare cloud WebDAV"]
tags: ["everdisk", "ghid", "dispozitive", "conexiuni"]
readingTime: 9
---


Everdisk nu este doar un disc wireless - este și un client pentru celelalte dispozitive din rețeaua dvs. Fila **Dispozitive** vă permite să vă conectați la servere **DLNA**, **WebDAV**, **FTP**, **SFTP** și **SMB**, inclusiv la Mac-uri, PC-uri cu Windows, mașini Linux, unități NAS și servere media, iar apoi să le răsfoiți, să le redați în flux și să le descărcați fișierele.

## Ecranul Dispozitive

Fila Dispozitive are două părți:

- **Conexiuni** - serverele pe care le-ați salvat deja.
- **Dispozitive disponibile** - serverele pe care Everdisk le găsește automat în rețeaua dvs. locală.

Ca să vă conectați la ceva ce Everdisk a găsit deja, apăsați pur și simplu pe el în **Dispozitive disponibile**. Ca să adăugați manual un server, apăsați butonul **plus (+)** sau **Conexiune nouă**.

## Adăugați o conexiune nouă

Apăsați **Conexiune nouă** și alegeți tipul de server la care doriți să ajungeți:

- **DLNA / UPnP** - cel mai potrivit pentru servere media. Redați în flux video, muzică și fotografii din biblioteci media, unități de stocare în rețea și televizoare și computere compatibile DLNA. DLNA este doar pentru citire: puteți răsfoi, reda în flux și descărca, dar nu puteți încărca sau modifica fișiere.
- **WebDAV** - conectați-vă la servere de fișiere, unități de stocare în rețea și drive-uri cloud care acceptă WebDAV. Citește și scrie atunci când serverul permite acest lucru.
- **FTP** - frecvent pe routere, unități de stocare în rețea și găzduire web. Portul implicit este 21 (990 pentru FTPS securizat); puteți seta un port personalizat în adresă, de exemplu `ftp://host:2121`. Lăsați utilizatorul și parola goale pentru acces anonim.
- **SFTP** - conectați-vă securizat prin SSH. Portul implicit este 22; folosiți un port personalizat în adresă dacă este nevoie, de exemplu `sftp://host:2222`.
- **SMB** - conectați-vă la Mac-uri, PC-uri cu Windows, servere Linux și stocare în rețea (NAS) care partajează foldere prin **SMB / CIFS**. Introduceți o adresă precum `smb://server-address/share-name/` (exemple: `smb://local-server-name/share-name/folder-path`, `smb://192.168.1.105/share-name/folder-path`, `smb://remote-server.com`). SMB adaugă două câmpuri opționale: un nume de **Grup de lucru** și o **Versiune protocol** pe care o puteți lăsa pe **Versiune automată** sau o puteți forța la **SMB1** sau **SMB2**. Dacă fișierele sau folderele cu caractere speciale nu se deschid, încercați să comutați versiunea pe **SMB1**.

> Everdisk se conectează doar la aceste protocoale din rețeaua locală și adresate direct. Nu se autentifică la conturi cloud precum Google Drive sau Dropbox. Un drive cloud este accesibil doar dacă acel serviciu oferă o adresă **WebDAV** pe care o puteți tasta.

## Introduceți adresa și autentificați-vă

În editorul de conexiuni, completați:

- **Titlu** - un nume prietenos pentru conexiune.
- **URL / adresă** - adresa serverului (sunt afișate exemple pentru fiecare tip).
- **Utilizator** și **Parolă** - lăsați ambele goale dacă serverul permite acces anonim.

Pentru WebDAV puteți permite certificate nevalide dacă serverul dvs. folosește unul autosemnat. Dacă identitatea unui server securizat nu poate fi verificată, Everdisk vă cere confirmarea înainte de a avea încredere în el.

Utilizatorii versiunii gratuite pot salva până la **10** conexiuni. Premium elimină această limită.

## Răsfoiți, redați în flux și descărcați

Odată conectat, apăsați pe server ca să îl deschideți:

- **Răsfoiți** folderele în listă sau grilă, sortați-le și vedeți miniaturi. Serverele DLNA afișează și detalii muzicale și coperte.
- **Redați în flux** audio și video. Audio ajunge în coada mini playerului; videoclipul se redă pe tot ecranul. Derularea funcționează în timp ce un fișier este redat în flux.
- **Descărcați** fișiere pe dispozitivul dvs. Selectați mai multe deodată pentru o descărcare în lot. Descărcările apar în **Transferuri de fișiere** și ajung în folderul dvs. **Documente**.
- **Informații** pe orice element îi arată tipul, dimensiunea, data, calea și detaliile media.

## Modificați fișiere pe un server

Pe serverele care permit scrierea - **WebDAV, FTP, SFTP și SMB** - puteți și gestiona fișiere:

- **Dosar nou**
- **Încarcă fișiere** de pe dispozitivul dvs.
- **Redenumește**, **Mută** și **Șterge** (un element sau mai multe deodată)

Serverele **DLNA** sunt doar pentru citire, așa că aceste acțiuni nu sunt disponibile acolo.

## Urmăriți transferurile

Descărcările și încărcările rulează în fundal și apar în **Transferuri de fișiere**, pe care le deschideți din colțul din stânga sus al filei **Documente**. Acolo puteți urmări progresul și puteți pune în pauză, relua, reîncerca, anula sau șterge sarcini. Puteți regla transferurile și în [Setări → Rețea](/docs/guide/everdisk/everdisk-guide-settings) (doar Wi-Fi vs. Wi-Fi și date mobile, câte rulează deodată și dacă acestea continuă în fundal).

## Pașii următori

- [Fișiere și documente](/docs/guide/everdisk/everdisk-guide-files) - gestionați tot ce descărcați.
- [Fotografii, muzică și video](/docs/guide/everdisk/everdisk-guide-media) - redați ce redați în flux.
- [Setări](/docs/guide/everdisk/everdisk-guide-settings) - limite de conexiuni și opțiuni de transfer.
