---
title: "Cum să conectați stocarea NAS folosind WebDAV și să ascultați muzică pe iPhone sau Mac"
date: 2024-07-28
description: "Aflați cum să configurați WebDAV pe Synology NAS și să transmiteți muzică pe iPhone sau Mac folosind Evermusic sau Flacbox. Urmați ghidul nostru pas cu pas."
keywords: ["conectare nas", "webdav synology", "transmite muzică nas", "evermusic webdav", "flacbox webdav", "webdav iphone", "webdav mac"]
tags: ["muzică", "streaming", "stocare", "nas", "conectare", "webdav"]
readingTime: 2
---

{{< ls-author-byline >}}


**Pe scurt:** Instalați și activați WebDAV pe Synology NAS, configurați permisiunile folderului partajat, apoi conectați-vă din Evermusic sau Flacbox folosind adresa IP a NAS-ului și portul WebDAV (implicit 5005/5006). Puteți transmite și gestiona întreaga bibliotecă muzicală fără să copiați fișiere pe dispozitiv.

Descoperiți cum să conectați stocarea NAS folosind WebDAV și să transmiteți fără efort biblioteca muzicală pe iPhone sau Mac. WebDAV (Web-based Distributed Authoring and Versioning) este un protocol care vă permite să gestionați și să partajați fișiere prin Internet. Configurând WebDAV pe NAS, puteți accesa și transmite colecția dvs. muzicală, asigurându-vă că melodiile dvs. preferate sunt mereu la îndemână.

În acest ghid, vă vom arăta cum să configurați o conexiune WebDAV pe unul dintre cele mai populare servere NAS, Synology NAS. Urmați pașii noștri simpli pentru a configura WebDAV pe Synology NAS și veți putea naviga, transmite și gestiona biblioteca muzicală direct de pe iPhone sau Mac.

## Pasul 1: Instalați WebDAV pe Synology NAS

1. Conectați-vă la Synology NAS și deschideți **Centrul de pachete**.
2. Căutați "webdav" și instalați pachetul WebDAV dacă nu este deja instalat. Deschideți serverul WebDAV pentru a-l configura.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_1d6c299738f34ab6bf6444d0180d7a17~mv2.png" alt="Instalare WebDAV pe Synology" width="600" >}}

## Pasul 2: Configurați serverul WebDAV

1. Pe pagina de setări WebDAV, bifați casetele pentru **Activare HTTP**, **Activare HTTPS**, **Activare WebDAV anonim** și **Activare DavDepthInfinity**.
2. Apăsați **Aplică** pentru a salva modificările. Notați numerele de port pentru conexiunile HTTP și HTTPS, care sunt 5005 și 5006 implicit.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_61268a79aab046fdb50bf0e24495958b~mv2.png" alt="Configurare setări WebDAV" width="600" >}}

## Pasul 3: Configurați permisiunile folderului partajat

1. Deschideți **Panoul de control** și navigați la secțiunea **Folder partajat**.
2. Selectați folderul **Muzică** și apăsați **Editare**.
3. În fila **Permisiuni**, configurați permisiunile. Activați accesul pentru oaspeți cu Doar citire dacă trebuie doar să ascultați muzică, sau Citire/Scriere dacă trebuie să modificați fișiere. Salvați modificările.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_599ebfa896164704ba4497524286ea58~mv2.png" alt="Permisiuni folder partajat" width="600" >}}

## Pasul 4: Găsiți adresa IP a Synology NAS

1. Deschideți **Panoul de control** și navigați la fila **Interfață de rețea**, sau folosiți browserul web pentru a vizita [find.synology.com](http://find.synology.com).

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_51839801a6f44035b08b3a4b7d33f142~mv2.png" alt="Găsire adresă IP NAS" width="600" >}}

2. Notați adresa IP a Synology NAS (de ex., 192.168.18.137).

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_5bfb1db8e04d4eddb8ff5238f8b214da~mv2.png" alt="Adresa IP Synology NAS" width="600" >}}

## Pasul 5: Conectare la Synology NAS folosind Evermusic/Flacbox

1. Deschideți aplicația Evermusic sau Flacbox și navigați la fila **Conexiuni**.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_d2dedf2cc0614bbe818f89e9d165411c~mv2.png" alt="Fila Conexiuni în Evermusic" width="600" >}}

2. Pentru conexiune automată, atingeți **Dispozitive disponibile** în secțiunea **Rețea locală**, găsiți Synology NAS și atingeți-l pentru a vă conecta.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_7536b0b169674a9199784da275b1cf6b~mv2.png" alt="Lista dispozitivelor disponibile" width="600" >}}

3. Pentru conexiune manuală, alegeți **Conectare la un serviciu de stocare în cloud** și selectați **WebDAV**. Introduceți adresa serverului în formatul: PROTOCOL_NAME://IP_ADDRESS:PORT_NUMBER (de ex., [https://192.168.18.137:5006](https://192.168.18.137:5006)).

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_45ecc52850874ca18d7be50d086365fc~mv2.png" alt="Configurare manuală WebDAV" width="600" >}}

4. Lăsați câmpurile de autentificare și parolă goale pentru accesul ca oaspete, sau introduceți credențialele Synology. Atingeți **Conectare**.

## Pasul 6: Navigare și redare muzică

1. După conectare, serverul va apărea în secțiunea **Stocare în cloud**.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_2cadbe057eed4e0eba098b767014de29~mv2.png" alt="Dispozitive conectate în Evermusic" width="600" >}}

2. Navigați la folderul **Muzică** și atingeți orice fișier audio pentru a începe redarea.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_7a9da6bb9cef4585a7cc76839283d3a5~mv2.png" alt="Navigare în folderul de muzică" width="600" >}}

## Pasul 7: Adăugați folderul cloud conectat la biblioteca muzicală

1. Deschideți secțiunea **Bibliotecă** în aplicație.
2. Apăsați butonul **Mai multe acțiuni**, alegeți **Adăugați fișiere** și selectați **Conexiuni**.
3. Alegeți serverul NAS conectat și selectați folderul **Muzică**. Atingeți **OK**.
4. Aplicația va scana folderul de muzică și va adăuga fișierele audio compatibile în biblioteca muzicală. Metadatele vor fi încărcate, iar piesele dvs. vor fi grupate după album, artist și gen.

## Concluzie

Urmând acești pași, puteți configura cu ușurință o conexiune WebDAV pe Synology NAS și transmite biblioteca muzicală pe iPhone sau Mac folosind Evermusic sau Flacbox. Bucurați-vă de acces fluid la melodiile dvs. preferate oricând.

## Întrebări frecvente

{{% ls-details title="Ce dispozitive NAS suportă WebDAV?" closed="true" %}}
Majoritatea brandurilor populare de NAS suportă WebDAV, inclusiv Synology, QNAP, TrueNAS și Western Digital. Verificați documentația producătorului NAS-ului dvs. pentru instrucțiuni de configurare WebDAV.
{{% /ls-details %}}

{{% ls-details title="Care este diferența dintre WebDAV și SMB pentru streaming de muzică de pe NAS?" closed="true" %}}
WebDAV funcționează prin HTTP/HTTPS și este mai potrivit pentru acces la distanță prin internet. SMB este de obicei mai rapid pe rețelele locale. Evermusic și Flacbox suportă ambele protocoale, deci alegeți în funcție de necesitatea accesului local sau la distanță.
{{% /ls-details %}}

{{% ls-details title="Am nevoie de nume de utilizator și parolă pentru WebDAV pe Synology?" closed="true" %}}
Nu, dacă activați accesul anonim WebDAV și configurați permisiunile de oaspete pe folderul partajat. Pentru o securitate mai bună, puteți folosi credențialele Synology.
{{% /ls-details %}}

{{% ls-details title="Pot transmite FLAC și alte formate de înaltă rezoluție de pe NAS prin WebDAV?" closed="true" %}}
Da. Atât Evermusic, cât și Flacbox suportă FLAC, ALAC, WAV, DSD și alte formate de înaltă rezoluție la transmiterea de pe stocarea NAS prin WebDAV.
{{% /ls-details %}}

{{% ls-details title="De ce aplicația nu poate găsi NAS-ul meu în Dispozitive disponibile?" closed="true" %}}
Asigurați-vă că iPhone-ul/Mac-ul și NAS-ul sunt pe aceeași rețea Wi-Fi. Dacă descoperirea automată nu funcționează, folosiți opțiunea de conexiune manuală și introduceți adresa IP a NAS-ului și portul WebDAV direct.
{{% /ls-details %}}
