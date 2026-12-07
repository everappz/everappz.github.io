---
date: '2025-06-12T17:00:00+00:00'
title: 'Întrebări frecvente'
description: 'Găsiți răspunsuri la întrebări frecvente despre Evermusic, Flacbox, Evervideo și Evertag. Explorați funcții precum streaming în cloud, gestionarea fișierelor, opțiuni de redare, editarea metadatelor și altele.'
keywords: [
  "Evermusic FAQ", "suport Flacbox", "ajutor Evervideo", "întrebări Evertag",
  "cum să utilizați Evermusic", "depanare player muzică cloud", "ghid redare offline",
  "suport editor etichete audio", "probleme streaming video", "tutorial transfer fișiere"
]
tags: [
  "FAQ", "ajutor", "suport", "evermusic", "flacbox", "evervideo", "evertag",
  "configurare cloud", "probleme redare", "gestionare fișiere", "editare metadate",
  "depanare", "mod offline", "player muzică", "player video"
]
---


{{< ls-lottie src="/images/juicy-json/juicy-woman-focused-on-online-learning.json" width="85%" >}}

## Aflați cum să folosiți aplicațiile noastre

Căutați răspunsuri sau ajutor pentru a folosi una dintre aplicațiile noastre? Sunteți în locul potrivit.

Paginile noastre de întrebări frecvente vă vor ajuta să conectați spațiul de stocare în cloud, să gestionați fișierele muzicale și video, să configurați redarea offline, să ajustați setările egalizatorului, să corectați metadatele și multe altele.

Explorați întrebările frecvente pentru aplicația dvs. de mai jos pentru a începe, sau răsfoiți întrebările și răspunsurile comune pe care le-am primit prin e-mailurile utilizatorilor.

## Alegeți aplicația dvs.

{{< ls-product-doc-cards section="faq" >}}

## Probleme comune și răspunsuri

<div class="hx:mt-6"></div>

<div class="hx:w-full">

{{% ls-details title="De ce nu mă pot autentifica în pCloud pe o versiune mai veche de iOS (15.8.4)?" closed="true" %}}
Pagina de autentificare web pCloud poate să nu se afișeze corect pe versiunile mai vechi de iOS, cum ar fi 15.8.4, ceea ce împiedică introducerea adresei de e-mail și a parolei în ecranul de conectare la cloud.<br><br>

Ca soluție alternativă, puteți folosi protocolul **WebDAV**, care este acceptat de pCloud și funcționează fiabil pe toate versiunile de iOS.

**Configurare WebDAV:**<br>
- **Servere SUA:** `https://webdav.pcloud.com`  
- **Servere europene:** `https://ewebdav.pcloud.com`  
- **Nume utilizator:** Adresa dvs. de e-mail pCloud  
- **Parolă:** Parola contului dvs. pCloud  

Deschideți aplicația → Conexiuni → Conectare la un serviciu de stocare în cloud → Alegeți **WebDAV** → Introduceți datele de autentificare și URL-ul serverului.

Această metodă vă va permite să vă conectați la stocarea pCloud și să aveți acces la fișierele dvs. fără probleme pe dispozitivele mai vechi.
{{% /ls-details %}}

{{% ls-details title="Cum să redați muzică prin AirPlay de pe Mac (macOS)?" closed="true" %}}
Versiunea macOS a aplicației nu include butoane de conectare AirPlay, Chromecast sau Bluetooth integrate, ca pe iOS.<br><br>

Pentru a utiliza **AirPlay** pe MacBook Pro, urmați acești pași:

1. Mergeți în **colțul din dreapta sus** al ecranului și deschideți **Centrul de control** (lângă ceas).  
2. Faceți clic pe pictograma **Sunet/Volum**.  
3. Pe ecranul următor, faceți clic pe **AirPlay** pentru a vedea o listă cu toate dispozitivele AirPlay disponibile.  
4. Selectați dispozitivul dorit pentru a începe să transmiteți muzica.  

Aceasta va redirecționa tot sunetul sistemului (inclusiv din Evermusic sau Flacbox) către dispozitivul AirPlay ales.
{{% /ls-details %}}

{{% ls-details title="De ce achiziția mea Premium nu este activată pe Mac dacă am cumpărat-o pe iPhone?" closed="true" %}}
Achizițiile pe viață și abonamentele sunt sincronizate între iOS și Mac prin **iCloud**.<br><br>

Pentru a activa Premium pe Mac:<br>
- Asigurați-vă că aveți cea mai recentă versiune a aplicației instalată pe ambele dispozitive<br>
- Activați **iCloud** pe ambele dispozitive<br>
- Porniți aplicația pe dispozitivul iOS și așteptați 1 minut pentru ca informațiile de achiziție să fie încărcate<br>
- Pe Mac, instalați aplicația din App Store folosind același **Apple ID**<br>
- Porniți aplicația și așteptați câteva secunde pentru sincronizarea informațiilor<br>
- Alternativ, apăsați **Restaurare achiziții** în setările aplicației pe ambele dispozitive<br><br>

Funcțiile Premium ar trebui să se activeze apoi automat pe Mac.
{{% /ls-details %}}

{{% ls-details title="Cum pot sincroniza automat listele de redare între dispozitive?" closed="true" %}}
În prezent **nu există sincronizare automată** pentru listele de redare.<br><br>

Puteți folosi una din următoarele opțiuni:<br>
- **Backup și restaurare** din Setările aplicației [Cum să transferați biblioteca de muzică între dispozitive în Evermusic: ghid pas cu pas](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/)<br>
- **Exportați lista de redare în M3U**, apoi importați pe alt dispozitiv:<br>
  - [Cum să exportați listele de redare](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/)<br>
  - [Cum să importați listele de redare](/docs/howto/how-to-import-m3u-playlist-to-evermusic-and-flacbox/)<br>
- **Arhivați lista de redare sau albumele** și transferați prin ZIP:<br>
  - [Ghid arhivare liste de redare](/docs/howto/how-to-archive-zip-playlists-albums-artists-and-genres-in-evermusic-flacbox-and-transfer-to/)
{{% /ls-details %}}

{{% ls-details title="Este sigur să folosesc aplicațiile dvs.? Pot dezactiva analiza?" closed="true" %}}
Da, confidențialitatea dvs. este prioritatea noastră principală.<br><br>

- Toate datele — fișiere muzicale, setări, autentificări cloud — rămân pe dispozitivul dvs.<br>
- Datele de autentificare sunt stocate în siguranță în **iOS Keychain**<br>
- Colectăm doar rapoarte anonime de defecțiuni și utilizare<br>
- Puteți renunța în **Setările aplicației → Analiza și colectarea datelor**<br><br>

Mai multe informații:<br>
- [Politica de confidențialitate](/legal/privacy-policy/)<br>
- [Securitatea Apple Keychain](https://support.apple.com/guide/security/keychain-data-protection-secb0694df1a/web)<br><br>

Dacă utilizați reclame personalizate, Google Mobile Ads necesită afișarea setărilor de consimțământ.<br>
Utilizatorii Premium nu văd reclame, iar SDK-ul de reclame este complet dezactivat.
{{% /ls-details %}}

{{% ls-details title="Aplicațiile dvs. acceptă Partajarea familiei?" closed="true" %}}
Da, Partajarea familiei este acceptată.<br><br>

Pentru a partaja achizițiile din aplicație:<br>
- Asigurați-vă că achiziția este setată să fie partajată cu grupul dvs. familial<br>
- Pe dispozitivul membrului familiei, mergeți la **Setări > Achiziții > Restaurare achiziții**<br>
- Aceasta va solicita datele de achiziție de la serverele Apple și le va activa pe dispozitivul lor
{{% /ls-details %}}

{{% ls-details title="Cum să accelerați metadatele și sincronizarea cloud?" closed="true" %}}
Pentru a îmbunătăți viteza de sincronizare, activați sarcinile de fundal:<br><br>

- **Setări → Bibliotecă → Scanare metadate → Scanare în fundal**<br>
- **Setări → Bibliotecă → Scanare a stocării în cloud → Scanare în fundal**<br><br>

De asemenea, pe macOS, creșteți viteza de citire a metadatelor prin **Setări → Bibliotecă → Scanare metadate → Viteză de citire a metadatelor**.<br>
Dacă playerul este activ (redare audio), iOS nu va suspenda aplicația, permițând sincronizarea continuă.
{{% /ls-details %}}

{{% ls-details title="Cum pot anula abonamentul meu?" closed="true" %}}
Puteți anula abonamentul urmând instrucțiunile oficiale Apple:<br>
👉 [Cum să anulați un abonament](https://support.apple.com/en-us/118428)
{{% /ls-details %}}

{{% ls-details title="Cum să mă conectez și să transmit audio de la WD MyCloud EX2 Ultra?" closed="true" %}}

Când adăugați o conexiune în aplicație prin **Conexiuni > Conectare la un serviciu de stocare în cloud > My Cloud Home**, aceasta este proiectată oficial pentru a suporta dispozitivele **WD MyCloud Home**.<br>
WD MyCloud EX2 Ultra folosește acces restricționat pentru aplicații.<br><br>

Cu toate acestea, dacă v-ați conectat cu succes la un **WD MyCloud EX2 Ultra**, **WD MyCloud Mirror** sau alt model de stocare **WD MyCloud**, îl puteți folosi în continuare cu următoarea soluție alternativă:<br><br>

1. Deschideți **Conexiuni → Conectare la un serviciu de stocare în cloud → My Cloud Home**<br>
2. Creați un dosar folosind managerul de fișiere integrat<br>
3. Încărcați fișiere muzicale în acest dosar<br>
4. Acestea vor fi stocate într-un „sandbox" accesibil doar de aplicație<br>
5. Acum puteți să le transmiteți sau să le descărcați direct<br><br>

⚠️ Doar dosarele create prin aplicație vor fi accesibile de pe NAS.
{{% /ls-details %}}

{{% ls-details title="Cum să mă conectez la Koofr.eu?" closed="true" %}}
Puteți conecta Koofr folosind **WebDAV**.<br><br>

- Ghid de configurare Koofr WebDAV: [blog koofr.eu](https://koofr.eu/blog/posts/3-ways-to-map-koofr-as-a-network-drive-explained)<br>
- Ghid WebDAV Evermusic/Flacbox: [Cum să conectați stocarea NAS folosind WebDAV și să ascultați muzică pe iPhone sau Mac](/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/)
{{% /ls-details %}}

{{% ls-details title="Care sunt schemele URL ale aplicației?" closed="true" %}}
Iată schemele acceptate:<br><br>

**Evermusic**<br>
- iOS (pictogramă albastră): `lsevermusic://`<br>
- macOS: `lsevermusicmac://`<br>
- iOS (pictogramă roșie): `lsevermusicpro://`<br><br>

**Flacbox**<br>
- iOS: `lsflap://`<br>
- macOS: `lsflapmac://`<br><br>

**Evertag**<br>
- iOS: `lsevertag://`<br>
- macOS: `lsevertagmac://`<br><br>

**Evervideo**<br>
- iOS: `lsevervideo://`<br>
- macOS: `lsevervideomac://`
{{% /ls-details %}}

{{% ls-details title="Muzica se oprește din redare când aplicația este în fundal — cum să rezolv?" closed="true" %}}
Dacă aplicația se blochează sau se oprește în fundal:<br>
- Mergeți la **Setări > Bibliotecă > Scanare a stocării în cloud > Scanare în fundal → Dezactivare**<br>
- **Setări > Bibliotecă > Scanare metadate > Scanare în fundal → Dezactivare**<br>
- **Setări > Manager fișiere > Transferuri în fundal → Dezactivare**
{{% /ls-details %}}

{{% ls-details title="Redarea fără pauze nu funcționează — cum să rezolv?" closed="true" %}}
Redarea fără pauze depinde de versiunea iOS și de motorul audio.<br>
Încercați să schimbați motorul audio:<br>
- Mergeți la **Setări → Player audio → General → Motor de redare**<br>
- Selectați **Efecte sonore** — redarea fără pauze funcționează doar cu acest motor
{{% /ls-details %}}

{{% ls-details title="De ce aplicația afișează doar 100 de elemente într-o listă?" closed="true" %}}
Aplicația folosește paginare pentru performanță.<br>
Pentru a o dezactiva:<br>
- Mergeți la **Setări → Personalizare → Elemente pe pagină → Toate elementele**<br>
Acum toate elementele se vor încărca dintr-o dată.
{{% /ls-details %}}

{{% ls-details title="De ce există caractere ciudate în metadate?" closed="true" %}}
Încercați să activați normalizarea metadatelor:<br>
- **Setări → Bibliotecă → Scanare metadate → Normalizare codificare metadate**
{{% /ls-details %}}

{{% ls-details title="De ce aplicația nu poate citi numele dosarelor cu caractere speciale?" closed="true" %}}
Aceasta este o problemă cunoscută cu **protocolul SMB2**.<br><br>

Încercați următoarele soluții:<br>
- Activați **SMB1** pe serverul dvs. și în setările aplicației<br>
- Folosiți **selectorul de fișiere al sistemului**:<br>
  - Mergeți la **Fișiere locale > Fișiere de pe acest iPhone/iPad/Mac > Deschideți fișierele...**<br>
  - Selectați dosarele/fișierele folosind meniul nativ Apple<br><br>

Alternativ, conectați-vă folosind **WebDAV** sau **DLNA** dacă NAS-ul dvs. le acceptă.
{{% /ls-details %}}

{{% ls-details title="Cum să încărcați și să gestionați muzica în iCloud?" closed="true" %}}
– **Cum încarc muzică în iCloud?**  <br>
Accesați [https://www.icloud.com](https://www.icloud.com) în browser, creați un dosar și încărcați fișierele muzicale direct de pe Mac sau PC.<br>

– **Cum gestionez spațiul de stocare iCloud?**  <br>
Aveți două opțiuni:  <br>
1. Folosiți [https://www.icloud.com](https://www.icloud.com) în browser pentru a organiza, încărca sau șterge fișiere.<br>  
2. În aplicație, după conectarea la iCloud prin **Conexiuni → Conectare la un serviciu de stocare în cloud → iCloud Drive**, folosiți managerul de fișiere integrat pentru a încărca, descărca, redenumi dosare sau șterge fișiere direct în spațiul de stocare iCloud — fără a le salva pe dispozitivul dvs.<br>

⚠️ Fiți atent când ștergeți fișiere. Aplicația le șterge permanent (nu vor ajunge în coșul de gunoi și nu pot fi recuperate).<br>

Aflați mai multe aici: [Cum să transmiteți muzică din iCloud Drive pe iPhone sau Mac](/docs/howto/how-to-listen-to-music-from-icloud-drive-on-your-iphone-or-mac/)

{{% /ls-details %}}

{{% ls-details title="Cum să transfer biblioteca mea muzicală de 10 GB din Windows 11 pe iPhone pentru redare offline?" closed="true" %}}

Aveți mai multe opțiuni fiabile pentru a muta biblioteca muzicală de pe PC-ul cu Windows 11 pe iPhone și a o folosi offline în aplicație. Alegeți metoda care funcționează cel mai bine pentru dvs.:

1. **Folosind o conexiune prin cablu (recomandat pentru biblioteci mari)**  <br>
   Folosiți aplicația **Apple Devices** pe Windows 11 pentru a transfera fișiere direct pe iPhone prin USB.  
   Urmați ghidul Apple aici:  
   https://support.apple.com/en-ph/120402 <br>

2. **Wireless prin Wi-Fi Drive**  <br>
   Activați funcția **Wi-Fi Drive** din aplicație și încărcați muzica printr-un browser pe computer.  
   Instrucțiuni pas cu pas aici:  
   [Cum să transferați fișiere muzicale de pe computer pe iPhone fără iTunes folosind WiFi-Drive](/docs/howto/how-to-transfer-music-from-computer-to-iphone-without-itunes/) <br>

3. **Wireless folosind serverul DLNA**  <br>
   Porniți serverul media DLNA pe computerul Windows și transmiteți sau transferați biblioteca direct în aplicație.  
   Ghid:  
   [Cum să activați serverul media DLNA pe Windows 10 și să redați muzica pe iPhone](/docs/howto/how-to-enable-dlna-media-server-on-windows-10-and-play-your-music-on-iphone/) <br>

4. **Wireless folosind partajarea fișierelor SMB**  <br>
   Activați **partajarea fișierelor SMB** pe PC și conectați-vă la el în aplicație pentru a naviga, descărca sau transfera fișierele dosar cu dosar.  
   Instrucțiuni:  
   [Transferați fișiere de pe computer pe iPhone folosind protocolul SMB](/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/) <br>

⚠️ Când transferați biblioteci mari (10 GB+), un transfer USB cu cablu este de obicei cea mai rapidă și mai stabilă opțiune.

{{% /ls-details %}}

</div>
