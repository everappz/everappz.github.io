---
title: "Cum să conectați Synology NAS și să ascultați muzică pe iPhone sau Mac"
date: 2024-09-19
description: "Aflați cum să conectați Synology NAS folosind API-ul nativ sau QuickConnect și să transmiteți muzică de înaltă calitate pe iPhone sau Mac cu Evermusic și Flacbox."
keywords: ["synology nas", "transmitere muzică", "quickconnect", "evermusic synology", "flacbox synology", "player muzică nas", "muzică nas iphone"]
tags: ["muzică", "transmitere", "nas", "synology", "quickconnect"]
readingTime: 4
---

{{< ls-author-byline >}}


**Rezumat:** Conectați-vă Synology NAS la Evermusic sau Flacbox folosind API-ul nativ Synology -- fie manual prin adresa IP, fie automat prin QuickConnect ID. QuickConnect vă permite să transmiteți muzică de la distanță fără redirecționarea porturilor. Ambele aplicații suportă FLAC, MP3, WAV și alte formate hi-res.

Dacă căutați o modalitate simplă de a vă conecta Synology NAS și de a vă bucura de biblioteca dumneavoastră de muzică pe iPhone sau Mac, aplicațiile Evermusic și Flacbox sunt soluțiile perfecte. Aceste aplicații suportă o gamă largă de formate audio, inclusiv FLAC, MP3 și WAV, facilitând transmiterea și ascultarea muzicii de înaltă calitate direct de pe Synology NAS.

În acest ghid, vă vom arăta cum să vă conectați Synology NAS la aplicația Evermusic sau Flacbox folosind API-ul nativ Synology și funcția QuickConnect. Prin utilizarea API-ului direct Synology, puteți accesa în siguranță biblioteca dumneavoastră de muzică în afara rețelei de acasă fără a avea nevoie de configurații complicate precum WebDAV, SMB, DLNA. Cu QuickConnect, veți putea transmite și gestiona muzica dumneavoastră de oriunde, folosind iPhone-ul sau Mac-ul dumneavoastră.

## Pasul 1: Configurați permisiunile folderului partajat (opțional)

1. Deschideți **Panoul de control** și mergeți la secțiunea **Folder partajat**.

![Folder partajat](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_599ebfa896164704ba4497524286ea58~mv2.png)

2. Selectați folderul **Music** și apăsați **Editare**.

3. În fila **Permisiuni**, configurați permisiunile. Activați accesul pentru oaspeți cu Doar citire dacă trebuie doar să ascultați muzică, sau Citire/Scriere dacă trebuie să modificați fișiere. Salvați modificările.

![Permisiuni](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_43b09e36fc284a43b867e588da32b314~mv2.png)

## Pasul 2: Găsiți adresa IP a Synology NAS

1. Deschideți **Panoul de control** și mergeți la fila **Interfață de rețea**.

![Interfață de rețea](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_51839801a6f44035b08b3a4b7d33f142~mv2.png)

2. Sau folosiți browserul web pentru a vizita [find.synology.com](http://find.synology.com).

![Găsiți Synology](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_5bfb1db8e04d4eddb8ff5238f8b214da~mv2.png)

3. Notați adresa IP a Synology NAS (de ex., 192.168.18.137).

## Pasul 3: Găsiți porturile de rețea ale Synology NAS

Puteți găsi documentația oficială Synology pentru porturile de rețea implicite DSM în acest [articol din Centrul de cunoștințe Synology](https://kb.synology.com/en-global/DSM/tutorial/What_network_ports_are_used_by_Synology_services).

Synology DSM folosește următoarele porturi implicite:
- **HTTP (Acces web):** Portul **5000**
- **HTTPS (Acces web securizat):** Portul **5001**

Acestea sunt porturile implicite pentru accesarea interfeței DSM.

![Porturi de rețea](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_61d64239cd7e4bfab2530c32b5a8ceee~mv2.png)

## Pasul 4: Activați funcția QuickConnect ID

Un Synology QuickConnect ID este un identificator unic care vă permite să accesați Synology NAS de la distanță prin internet fără a fi nevoie să configurați setări de rețea complicate precum redirecționarea porturilor. QuickConnect simplifică accesul de la distanță prin utilizarea serverelor Synology pentru a stabili o conexiune între NAS și dispozitivul dumneavoastră, cum ar fi smartphone-ul sau computerul, prin QuickConnect ID.

**Cum să găsiți sau să configurați QuickConnect ID:**

1. **Conectați-vă la DSM.**
2. Mergeți la **Panou de control > Acces extern > QuickConnect**.
3. **Activați QuickConnect** și creați sau vizualizați QuickConnect ID-ul dumneavoastră unic.

![QuickConnect](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_504d681f7e5848fabe0ee57fc80e770b~mv2.png)

## Pasul 5: Conectați-vă la Synology NAS pe iPhone/Mac folosind Evermusic sau Flacbox

[Evermusic](https://apps.apple.com/us/app/evermusic-cloud-music-player/id885367198) și [Flacbox](https://apps.apple.com/us/app/flacbox-hi-res-music-player/id1097564256) sunt ambele aplicații player de muzică proiectate pentru dispozitive iOS și macOS, fiecare oferind caracteristici și capabilități unice pentru gestionarea și bucuria bibliotecii dumneavoastră de muzică.

1. Deschideți aplicația Evermusic sau Flacbox și mergeți la fila **Conexiuni**.

![Conexiuni](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_d2dedf2cc0614bbe818f89e9d165411c~mv2.png)

2. Alegeți **Conectare la un serviciu de stocare în cloud** și selectați **Synology Drive**.

![Synology Drive](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_eb5e8f1a02b64748a9fa23eee5df7e0d~mv2.jpg)

Aveți două opțiuni de conectare: **manuală** folosind adresa IP și portul serverului, sau **automată** prin QuickConnect ID.

### Conexiune manuală

Pentru metoda manuală, veți avea nevoie de adresa IP directă și numărul portului obținute în pașii anteriori.

1. Introduceți URL-ul serverului obținut la pasul 2, folosind următorul format: PROTOCOL://ADRESĂ_IP:NUMĂR_PORT
   - Folosiți **portul 5000** pentru HTTP și **portul 5001** pentru conexiuni HTTPS.

   De exemplu:
   - HTTP: [http://192.168.18.137:5000](http://192.168.18.137:5000)
   - HTTPS: [https://192.168.18.137:5001](https://192.168.18.137:5001)

2. Numărul real al portului poate fi confirmat la pasul 3 al configurării.
3. Introduceți **numele de utilizator** și **parola** pentru Synology NAS.
4. Apăsați **Conectare** pentru a stabili conexiunea.

![Conexiune manuală](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_8952ec16c92046fd81d62bff4139a97b~mv2.jpg)

### Conexiune automată

Pentru conexiunea automată, veți folosi **QuickConnect ID** de la pasul 4. În loc să introduceți manual adresa IP și numărul portului pentru Synology NAS, pur și simplu introduceți **QuickConnect ID**. Aplicația va prelua automat informațiile de conexiune necesare.

Această metodă vă permite să accesați NAS de la distanță, chiar și în afara rețelei de acasă, astfel încât să puteți gestiona fișierele de pe internet fără a configura redirecționarea porturilor sau adresele IP statice.

![Conexiune automată](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_68bd2a6bcbf844eea7248cbe1c1cb3fe~mv2.jpg)

## Autentificare cu doi factori

Începând cu DSM 4.2, Synology a introdus **verificarea în doi pași** pentru a îmbunătăți securitatea. Această funcție necesită un cod de **parolă unică (OTP)**, generat de o aplicație de autentificare, pe lângă datele dumneavoastră obișnuite de conectare. Dacă ați activat verificarea în doi pași, după introducerea numelui de utilizator și a parolei, va trebui să introduceți și OTP-ul pentru a vă conecta la sesiunea DSM.

Vă rugăm să rețineți că, odată ce sesiunea expiră, aplicația va trebui reautorizată manual. Pentru a reautoriza:

1. Mergeți la fila **Conexiuni** din aplicație.
2. Apăsați butonul **Mai multe acțiuni** de lângă numele serverului.
3. Selectați **Setări** din meniu pentru a introduce noul cod de autentificare și a finaliza procesul de reautorizare.

Aceasta asigură că, chiar dacă accesați NAS dintr-o rețea nesigură, datele dumneavoastră rămân în siguranță.

## Pasul 6: Navigați și redați muzică

1. Odată conectat, serverul va apărea în secțiunea **Stocare în cloud**.

![Dispozitive conectate](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_61446121c6b240f1a2c04ecd4c4badc0~mv2.jpg)

2. Navigați la folderul **Music** și apăsați pe orice fișier audio pentru a începe redarea.

![Redați muzică](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_1702cbbfaa474d5b8c64fb9ca5e77dd4~mv2.jpg)

## Pasul 7: Adăugați folderul cloud conectat la biblioteca de muzică

1. Deschideți secțiunea **Bibliotecă** din aplicație.
2. Apăsați butonul **Mai multe acțiuni**, alegeți **Adăugați fișiere** și selectați **Conexiuni**.
3. Alegeți serverul NAS conectat și selectați folderul **Music**. Apăsați **OK**.
4. Aplicația va scana folderul de muzică și va adăuga fișierele audio suportate în biblioteca de muzică. Metadatele vor fi încărcate, iar piesele dumneavoastră vor fi grupate după album, artist și gen.

## Concluzie

Urmând acești pași, puteți configura cu ușurință o conexiune pe Synology NAS și transmite întreaga dumneavoastră bibliotecă de muzică pe iPhone sau Mac folosind Evermusic sau Flacbox. Fie că sunteți acasă sau în mișcare, bucurați-vă de acces fără întreruperi și de înaltă calitate la piesele dumneavoastră preferate de oriunde folosind QuickConnect. Profitați de flexibilitatea și comoditatea pe care aceste aplicații le oferă și începeți să vă gestionați colecția de muzică cu ușurință pe toate dispozitivele dumneavoastră.

Cu acces securizat de la distanță prin QuickConnect și suport pentru o gamă largă de formate audio, nu veți fi niciodată departe de muzica dumneavoastră. Acum, fișierele stocate pe NAS sunt la doar o apăsare distanță!

## FAQ

{{% ls-details title="Care este diferența dintre conexiunea manuală și QuickConnect?" closed="true" %}}
Conexiunea manuală folosește adresa IP și portul NAS, care funcționează în rețeaua dumneavoastră locală. QuickConnect folosește serviciul de releu Synology pentru a stabili o conexiune de oriunde prin internet, fără redirecționarea porturilor.
{{% /ls-details %}}

{{% ls-details title="Pot transmite muzică de pe Synology NAS în afara rețelei de acasă?" closed="true" %}}
Da. Activați QuickConnect pe Synology NAS și folosiți QuickConnect ID în Evermusic sau Flacbox pentru a transmite muzică de oriunde cu o conexiune la internet.
{{% /ls-details %}}

{{% ls-details title="Ce formate audio sunt suportate la transmiterea de pe Synology NAS?" closed="true" %}}
Evermusic și Flacbox suportă FLAC, MP3, AAC, WAV, ALAC, OGG, WMA, DSD și multe alte formate. Toate formatele suportate funcționează la transmiterea de pe Synology NAS.
{{% /ls-details %}}

{{% ls-details title="Am nevoie de autentificare cu doi factori pentru a mă conecta?" closed="true" %}}
Nu, 2FA este opțional. Totuși, dacă ați activat verificarea în doi pași pe Synology DSM, aplicația va cere o parolă unică în timpul conectării. Va trebui să reautorizați când sesiunea expiră.
{{% /ls-details %}}

{{% ls-details title="Ar trebui să folosesc API-ul nativ Synology, WebDAV sau SMB pentru conectare?" closed="true" %}}
API-ul nativ Synology cu QuickConnect este cea mai bună alegere pentru accesul de la distanță. Pentru utilizarea în rețeaua locală, SMB este de obicei cea mai rapidă opțiune. WebDAV funcționează bine atât pentru accesul local, cât și pentru cel de la distanță. Evermusic și Flacbox suportă toate cele trei protocoale.
{{% /ls-details %}}
