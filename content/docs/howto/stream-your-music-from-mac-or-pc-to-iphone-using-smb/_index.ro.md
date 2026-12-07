---
title: "Transmiteți muzica de pe Mac sau PC pe iPhone folosind SMB"
description: "Aflați cum să transmiteți colecția dvs. de muzică de pe Mac sau Windows PC pe iPhone sau iPad folosind Evermusic și protocolul SMB. Un ghid simplu pas cu pas pentru conectare și ascultarea audio fără sincronizare."
date: 2016-05-29
readingTime: 3
tags: ["cloud", "streaming", "computer", "mp3", "file", "downloader", "manager", "pc", "mac", "sharing", "windows", "smb"]
keywords: ["transmitere muzică de pe Mac pe iPhone", "SMB audio streaming iOS", "configurare Evermusic SMB", "conectare muzică PC iPhone", "partajare muzică Mac iOS", "SMB Windows streaming fișiere", "acces Evermusic foldere PC"]
---

{{< ls-author-byline >}}


**Pe scurt:** Folosiți aplicația Evermusic pentru iPhone sau iPad pentru a transmite muzică de pe Mac sau Windows PC prin rețeaua dvs. locală folosind SMB. Fără sincronizare, fără copiere -- doar activați partajarea fișierelor pe computer, conectați-vă în aplicație și redați. Configurarea durează mai puțin de 5 minute.

Vă înecați într-o mare de muzică pe MAC-ul sau PC-ul dvs. și doriți să vă bucurați de ea fără bătăi de cap pe iPhone sau iPad? Nu căutați mai departe de Evermusic. Cu Evermusic, este incredibil de simplu să conectați computerul folosind protocolul SMB și să transmiteți melodiile dvs. preferate fără să vă faceți griji că ocupați spațiu suplimentar pe dispozitiv sau vă confruntați cu probleme de sincronizare. Iată un ghid pas cu pas pentru a începe:

## Pasul 1: Activați protocolul SMB pe computerul dvs.

![Evermusic - Suport SMB - Ecran partajare Mac](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_4c8f67e6cad0498080909244213f84af~mv2.png)

### Dacă folosiți MAC

- Deschideți Preferințe Sistem -> Partajare.
- Activați serviciul de Partajare Fișiere.
- În secțiunea "Foldere partajate", adăugați folderul dvs. de muzică, selectați un utilizator și setați nivelurile de permisiuni (Citire și Scriere sau Doar Citire).
- Pentru mai multă comoditate, puteți selecta "Toți: Doar Citire" pentru folderul de muzică, făcându-l ușor accesibil în Evermusic.
- Nu uitați să rețineți URL-ul computerului dvs. (smb://192.168.xx.xx) pentru pașii următori.

![Evermusic - Suport SMB - Ecran partajare fișiere](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_32c05fd0930a4ec28256afe40c0ba8a5~mv2.png)

- Apăsați "Opțiuni" și activați "Partajează fișiere și foldere folosind SMB."
- Activați "Partajare fișiere Windows" pentru conturile disponibile.

![Evermusic - Suport SMB - Ecran partajare fișiere și foldere](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_26acaa067aae40788465c1698b0458dc~mv2.png)

### Dacă folosiți un Windows PC

![Evermusic - Suport SMB - Partajare fișiere pe Windows](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_c503c5d0d1f44daeb14d5a4cadfe9ac2~mv2.png)

- Faceți clic dreapta pe folderul dvs. de muzică.
- Selectați "Proprietăți."
- Deschideți tab-ul "Partajare."
- Faceți clic pe "Partajează..."
- Alegeți persoanele cu care să partajați și setați nivelurile lor de permisiuni.
- Ca și la MAC, puteți opta pentru "Toți: Citire" pentru folderul de muzică selectat.
- Faceți clic pe "Finalizat" pentru a salva setările.

![Evermusic - Suport SMB - Folder partajat pe Windows](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_350e2dca694b41bcade8f455acc4e481~mv2.png)

## Pasul 2: Adăugați computerul dvs. automat

- Acum, deschideți Evermusic și mergeți la tab-ul "Conexiuni" ("Rețea" dacă folosiți o versiune veche a aplicației).
- Dacă vedeți computerul dvs. după ce apăsați "Dispozitive disponibile" în secțiunea "Rețea locală" ("Partajări disponibile" dacă folosiți o versiune veche a aplicației) și ați selectat "Toți: Doar Citire" în pasul anterior, pur și simplu apăsați pe computerul dvs. și se va conecta automat.
- Dacă acest lucru nu se întâmplă, puteți adăuga computerul manual.

![Evermusic - Suport SMB - Ecran conectare cont](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_b1a1b89d7756458c952957fc2dd05582~mv2.jpg)

## Pasul 3: Adăugați computerul dvs. manual

- Apăsați "Conectare la un serviciu de stocare în cloud" ("Adăugare cont" dacă folosiți o versiune veche a aplicației)
- Selectați "SMB" din lista serverelor disponibile pe ecranul următor.
- Pe ecranul de setări "SMB":
  - Introduceți URL-ul serverului cu calea folderului partajat. Puteți introduce numele serverului sau IP-ul serverului. De exemplu:
  
    ```
    smb://ameleshko.local/Music/
    smb://192.168.0.102/Music/
    smb://192.168.0.102/
    ```
  
  - Introduceți numele de utilizator și parola sau lăsați aceste câmpuri goale dacă ați selectat "Toți: Doar Citire" în pasul anterior.
  - Câmpul "WORKGROUP" este opțional și ar trebui folosit dacă aveți un domeniu Active Directory.

![Evermusic - Suport SMB - Ecran introducere credențiale](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_9e043c2fa28d4932a7e7fb7e01df6923~mv2.jpg)

După ce ați conectat contul SMB, acesta va apărea în secțiunea "Stocare în cloud" ("Conturi"). Deschideți contul conectat apăsând pe el, navigați la folderul de muzică și apăsați pe orice fișier audio pentru a porni playerul.

![Evermusic - Suport SMB - Ecran deschidere folder conectat](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_d517e0d9a8ae4d5d973f0b42e396dc71~mv2.jpg)

Bucurați-vă de colecția dvs. de muzică fără probleme pe iPhone sau iPad cu Evermusic.

![Evermusic - Suport SMB - Ecran player audio](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_fa2058e0ed9d48e0921b7229e5747f02~mv2.jpg)

## Pasul 4: Soluție alternativă SMB2

Dacă întâmpinați probleme la navigarea folderelor sau redarea fișierelor care conțin caractere speciale (precum ü, ö, é), acest lucru poate fi legat de protocolul SMB2. Lucrăm activ la rezolvarea acestei probleme.

Ca soluție temporară, vă rugăm să încercați să activați SMB 1 pe serverul dvs. și în setările aplicației. Alternativ, vă puteți conecta la serverul SMB folosind meniul de deschidere fișiere al sistemului. Iată cum:

1. Navigați la "Fișiere locale."
2. Derulați în jos la secțiunea "Fișiere de pe acest dispozitiv" și apăsați "Deschideți fișierele..." sau "Deschideți folderele..."
3. Localizați serverul dvs. și selectați fișierele sau folderele de care aveți nevoie.
4. Apăsați "Deschide" pentru a confirma selecția.

## Pasul 5: Soluție alternativă WebDAV

În plus, puteți încerca să vă conectați la NAS-ul dvs. folosind protocoalele WebDAV sau DLNA dacă sunt acceptate.

Urmând acești pași, puteți ocoli problemele legate de caracterele speciale din numele fișierelor și continua să vă bucurați de fișierele media.

P.S. Puteți de asemenea să transferați fișiere audio de pe MAC/PC pe iPhone folosind Partajarea Fișierelor iTunes și să redați fișiere audio locale. Aflați mai multe despre această funcție în ghidul nostru: [Cum să redați fișierele iTunes pe iPhone](/docs/howto/how-to-play-local-itunes-files-on-my-iphone).

## Întrebări frecvente

{{% ls-details title="Pot transmite muzică de pe PC pe iPhone fără iTunes?" closed="true" %}}
Da. Evermusic se conectează la PC-ul dvs. prin SMB pe rețeaua dvs. Wi-Fi locală. iTunes nu este necesar. Doar activați partajarea fișierelor pe PC și conectați-vă în aplicație.
{{% /ls-details %}}

{{% ls-details title="Streaming-ul SMB folosește date mobile?" closed="true" %}}
Nu. SMB funcționează prin rețeaua dvs. Wi-Fi locală. Nu este necesară conexiune la internet sau date mobile.
{{% /ls-details %}}

{{% ls-details title="Ce formate audio suportă Evermusic prin SMB?" closed="true" %}}
Evermusic suportă MP3, FLAC, AAC, WAV, AIFF, OGG, WMA, ALAC și alte formate audio comune. Fișierele sunt redate direct din partajarea SMB.
{{% /ls-details %}}

{{% ls-details title="Pot transmite muzică de pe un NAS pe iPhone?" closed="true" %}}
Da. Dacă NAS-ul dvs. suportă SMB (majoritatea o fac, inclusiv Synology, QNAP și WD My Cloud), vă puteți conecta la el folosind aceiași pași din acest ghid.
{{% /ls-details %}}

{{% ls-details title="Trebuie să țin computerul pornit în timpul transmiterii?" closed="true" %}}
Da. Deoarece Evermusic transmite fișierele direct de pe computer, acesta trebuie să fie pornit și conectat la aceeași rețea ca iPhone-ul dvs.
{{% /ls-details %}}

{{% ls-details title="Există o limită de dimensiune a fișierului pentru streaming SMB?" closed="true" %}}
Nu. Evermusic transmite fișiere de orice dimensiune prin SMB. Fișierele mari lossless (FLAC, WAV) funcționează fără probleme.
{{% /ls-details %}}
