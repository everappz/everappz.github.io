---
title: "Cum configurați un server SMB pe iPhone și iPad pentru partajarea fișierelor"
description: "Transformați-vă iPhone-ul sau iPad-ul într-un server de fișiere SMB cu Everdisk și deschideți-l ca un disc de rețea de pe un Mac, un alt iPhone, Linux sau Android prin Wi-Fi. Configurare completă, adresa și portul smb, criptare SMB3 opțională și conectare pas cu pas pentru fiecare dispozitiv."
date: 2026-09-19
tags: ["everdisk", "smb", "partajare fisiere", "disc de retea", "iphone", "ipad", "mac", "finder", "criptare", "wifi"]
keywords: ["server SMB iPhone", "server SMB iPad", "cum configurez SMB pe iPhone", "partajare SMB iPhone", "conectare iPhone SMB Mac Finder", "smb iphone la iphone", "aplicatie Files iOS conectare la server SMB", "partajare fisiere iPhone SMB", "disc de retea iphone Finder", "criptare SMB3 iOS", "partajare smb iPhone Android", "conectare la SMB de pe Linux", "iphone ca disc de retea", "partajare fisiere intre iphone-uri wifi", "mapare iphone ca disc de retea"]
readingTime: 10
---

{{< ls-author-byline >}}

SMB este sistemul de partajare a fișierelor integrat în macOS, Windows și Linux și în aproape orice disc de rețea (NAS). Când vă conectați la un folder partajat de pe un alt computer și acesta se deschide ca un disc obișnuit în Finder sau File Explorer, SMB este cel care face treaba. Cu [Everdisk](/products/everdisk) puteți pune o partajare SMB pe iPhone-ul sau iPad-ul dumneavoastră, astfel încât telefonul însuși apare ca un disc de rețea pe care alte dispozitive îl răsfoiesc, din care copiază și în care copiază.

Aceasta este opțiunea de ales când doriți ca iPhone-ul dumneavoastră să se comporte ca un disc adevărat, nu ca o pagină web. Este rapidă, trage și plasează în ambele sensuri și este singurul tip de conexiune din Everdisk care poate cripta fiecare transfer. Acest ghid acoperă configurarea și cum vă conectați de pe un Mac, un alt iPhone sau iPad, Linux, Android și Windows.

## De ce aveți nevoie

- Un iPhone sau iPad cu [Everdisk](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) instalat.
- Un alt dispozitiv în **aceeași rețea Wi-Fi**.
- Fișierele pe care doriți să le partajați, în folderul Documente al Everdisk sau în foldere pe care le adăugați.

## Configurați serverul SMB în Everdisk

### Pasul 1: Alegeți ce partajați și cine poate scrie

Deschideți Everdisk, mergeți la fila **Partajare** și apăsați **Ce partajați**. Folderul Documente este partajat implicit. Adăugați mai multe cu **Adaugă folder** și **Adaugă fișier** și activați-vă biblioteca Photos sau Music dacă doriți să fie disponibile și acestea.

Decideți dacă alte dispozitive pot doar să vă citească fișierele sau și să le modifice. Deschideți **Setări**, apoi **Partajare**, apoi **Acces** și setați **Editarea fișierelor**. Cu ea activată, dispozitivele conectate pot copia fișiere pe telefonul dumneavoastră și le pot redenumi sau șterge. Cu ea dezactivată, partajarea este doar pentru citire.

Dacă doriți o autentificare, setați un **Utilizator** și o **Parolă** pe același ecran Acces. Lăsați-le pe ambele goale pentru a permite accesul ca invitat.

### Pasul 2: Activați serverul SMB

Mergeți la **Setări**, apoi **Partajare**, apoi **Conexiuni** și activați **Computer (avansat)**. Acesta este serverul SMB (poartă eticheta SMB).

### Pasul 3: Începeți partajarea și notați adresa

Mergeți înapoi la fila **Partajare** și apăsați **Start**. Secțiunea **Cum vă conectați** afișează acum adresa SMB. Arată așa:

```
smb://192.168.1.20:4455/Share
```

Trei lucruri de știut despre acea adresă:

- Numărul de după două puncte este **portul**. Everdisk folosește implicit **4455**.
- Partajarea se numește **Share**.
- Prima parte este adresa iPhone-ului dumneavoastră în rețeaua Wi-Fi, așa că va fi diferită în rețeaua dumneavoastră.

Țineți Everdisk deschis cât timp dispozitivele sunt conectate, pentru că iOS pune pe pauză aplicațiile care stau prea mult în fundal.

## Conectați-vă de pe un Mac

Acesta este cazul cel mai fluent, pentru că macOS vorbește SMB nativ.

Cea mai rapidă cale: deschideți **Finder** și căutați în bara laterală sub **Locations** sau **Network**. Everdisk se anunță în rețeaua Wi-Fi, așa că iPhone-ul dumneavoastră apare adesea acolo de la sine. Faceți clic pe el, apoi apăsați **Connect As** și alegeți **Guest** sau introduceți autentificarea dumneavoastră.

Pentru a vă conecta manual:

1. În Finder, alegeți **Go**, apoi **Connect to Server** (sau apăsați **Command și K**).
2. Tastați adresa SMB afișată în Everdisk, de exemplu `smb://192.168.1.20:4455/Share`.
3. Apăsați **Connect**, apoi alegeți **Guest** sau introduceți **Utilizator** și **Parolă**.

iPhone-ul dumneavoastră se deschide într-o fereastră Finder. Copiați fișiere înăuntru sau afară prin tragere, exact ca la orice alt disc (dacă Editarea fișierelor este activată).

## Conectați-vă de pe un alt iPhone sau iPad

iOS și iPadOS pot deschide partajări SMB în aplicația integrată **Files**, ceea ce face transferurile de la telefon la telefon curate și rapide.

Pe al doilea dispozitiv:

1. Deschideți aplicația **Files**.
2. Apăsați butonul **more** (cele trei puncte, dreapta sus pe iPhone) și alegeți **Connect to Server**.
3. Introduceți adresa SMB din Everdisk, de exemplu `smb://192.168.1.20:4455/Share`.
4. Alegeți **Guest** sau **Registered User** și introduceți autentificarea dumneavoastră.
5. Partajarea apare sub Locations în Files. Răsfoiți și copiați în oricare direcție.

Puteți folosi și fila proprie **Dispozitive** din Everdisk de pe al doilea dispozitiv, care include un client SMB. Deschideți Everdisk, mergeți la **Dispozitive**, apăsați **Conexiune nouă**, alegeți **SMB** și introduceți adresa.

## Conectați-vă de pe Linux

1. Deschideți managerul dumneavoastră de fișiere (Files/Nautilus pe GNOME, Dolphin pe KDE).
2. Alegeți **Other Locations** sau **Connect to Server**.
3. Introduceți adresa, de exemplu `smb://192.168.1.20:4455/Share`.
4. Conectați-vă ca invitat sau introduceți autentificarea dumneavoastră.

Dintr-un terminal puteți rula și `smbclient //192.168.1.20/Share -p 4455` și introduce autentificarea dumneavoastră când vi se cere.

## Conectați-vă de pe Android

Android nu are un navigator SMB de sistem, așa că folosiți un manager de fișiere care acceptă SMB:

1. Instalați o aplicație precum **CX File Explorer**, **Solid Explorer** sau **X-plore File Manager**.
2. Adăugați o nouă conexiune **SMB** sau **LAN**.
3. Introduceți gazda (adresa Wi-Fi a iPhone-ului dumneavoastră), setați **portul la 4455** și numele partajării **Share**.
4. Conectați-vă ca invitat sau cu autentificarea dumneavoastră, apoi răsfoiți și copiați.

## Conectați-vă de pe Windows

Windows poate citi partajări SMB, cu o singură captură pe care merită să o știți din start. File Explorer integrat comunică cu SMB doar pe portul standard și nu vă permite să tastați un port personalizat în cale, iar Everdisk folosește portul 4455. Așa că ruta simplă **Map network drive** adesea nu îl va ajunge.

Aveți două opțiuni bune pe Windows:

- Folosiți un manager de fișiere sau un client SMB care vă permite să setați un port personalizat și îndreptați-l către adresa iPhone-ului dumneavoastră cu portul **4455** și numele partajării **Share**.
- Sau conectați-vă de pe Windows folosind în schimb unul dintre celelalte servere ale Everdisk. [Configurarea WebDAV](/docs/howto/how-to-set-up-webdav-server-on-iphone-ipad-for-file-access-and-sharing/) și [configurarea FTP](/docs/howto/how-to-set-up-ftp-server-on-iphone-ipad-for-file-transfers/) funcționează amândouă bine din Windows File Explorer, iar link-ul de browser funcționează în orice browser.

Dacă totuși doriți să încercați Map network drive: deschideți **File Explorer**, faceți clic dreapta pe **This PC**, alegeți **Map network drive** și introduceți gazda și numele partajării afișate în Everdisk. Dacă nu se poate conecta, este limitarea de port de mai sus, așa că treceți la WebDAV sau FTP.

## Activați criptarea pentru Wi-Fi în care nu aveți încredere

SMB este singura conexiune Everdisk care poate cripta fiecare transfer, ceea ce contează pe un Wi-Fi pe care nu îl controlați complet, precum o cafenea sau o rețea de birou.

1. În **Setări**, **Partajare**, **Acces**, setați un **Utilizator** și o **Parolă**. Conexiunile criptate nu pot fi anonime, așa că acest pas este obligatoriu.
2. În **Setări**, **Partajare**, activați **Solicită criptare SMB**.
3. Opriți și reporniți partajarea, astfel încât modificarea să aibă efect.

Fiecare transfer SMB este apoi protejat cu **criptare SMB3 (AES)**. Dispozitivul care se conectează trebuie să accepte SMB3, ceea ce Finder-ul de pe un Mac modern și Windows 10 sau versiunile ulterioare fac amândouă. Criptarea SMB face parte din achiziția unică Premium.

## Doar citire sau citire și scriere

Comutatorul **Editarea fișierelor** din Setări, Partajare, Acces controlează acest lucru pentru fiecare server, inclusiv SMB. Activați-l și dispozitivele conectate pot încărca, redenumi și șterge. Dezactivați-l și pot doar să răsfoiască și să copieze fișiere de pe telefonul dumneavoastră. Alegeți doar citire când oferiți fișiere cuiva pe care nu doriți să modifice nimic.

## Moduri reale în care oamenii folosesc asta

- **Mutați un folder mare pe iPhone de pe un Mac** trăgându-l în fereastra Finder, mai rapid decât o încărcare web.
- **Extrageți o zi de fotografii și videoclipuri de pe telefonul dumneavoastră** pe un laptop fără iTunes sau un cablu.
- **Trimiteți fișiere între două iPhone-uri** prin aplicația Files, fără o a treia aplicație pe vreo parte.
- **Lucrați cu un fișier pe loc**, deschizând un document direct de pe telefon într-o aplicație de pe Mac-ul dumneavoastră și salvându-l înapoi.

## Câteva sfaturi

- Țineți Everdisk deschis cât timp un dispozitiv este conectat. Blocarea telefonului mult timp poate pune aplicația pe pauză și poate întrerupe conexiunea.
- Dacă un Mac nu poate vedea telefonul în bara laterală Finder, conectați-vă manual cu Connect to Server și adresa smb completă.
- Pentru cea mai bună viteză la transferuri mari, țineți calitatea fotografiilor și videoclipurilor pe Original în Setări.
- Într-o rețea în care nu aveți încredere, activați Solicită criptare SMB și dezactivați celelalte servere cât timp lucrați.

## Întrebări frecvente

{{% ls-details title="Care este adresa și portul SMB pentru iPhone-ul meu?" closed="true" %}}
După ce începeți partajarea, Everdisk afișează adresa pe ecranul Partajare. Arată ca smb://192.168.1.20:4455/Share. 4455 este portul pe care Everdisk îl folosește pentru SMB, iar Share este numele folderului partajat. Prima parte este adresa iPhone-ului dumneavoastră în rețeaua Wi-Fi, așa că a dumneavoastră va fi diferită.
{{% /ls-details %}}

{{% ls-details title="Mă pot conecta la partajarea SMB a iPhone-ului meu de pe Windows?" closed="true" %}}
Windows File Explorer se conectează la SMB doar pe portul standard și nu acceptă un port personalizat în cale, în timp ce Everdisk folosește portul 4455. Așa că ruta simplă Map network drive adesea nu îl va ajunge. Folosiți un manager de fișiere care vă permite să setați un port personalizat sau conectați-vă de pe Windows cu WebDAV, FTP sau link-ul de browser. Toate acestea funcționează de pe Windows fără nicio problemă de port.
{{% /ls-details %}}

{{% ls-details title="Cum partajez fișiere între două iPhone-uri cu SMB?" closed="true" %}}
Porniți serverul SMB pe primul iPhone în Everdisk. Pe al doilea iPhone, deschideți aplicația Files, apăsați butonul more, alegeți Connect to Server și introduceți adresa smb afișată în Everdisk (de exemplu smb://192.168.1.20:4455/Share). Conectați-vă ca Guest sau cu autentificarea dumneavoastră, iar partajarea apare în Files. Puteți folosi și fila proprie Dispozitive din Everdisk de pe al doilea telefon.
{{% /ls-details %}}

{{% ls-details title="Apare iPhone-ul meu automat în bara laterală Finder de pe Mac?" closed="true" %}}
De obicei da. Everdisk anunță partajarea SMB în rețeaua dumneavoastră Wi-Fi, așa că iPhone-ul dumneavoastră apare adesea sub Locations sau Network în bara laterală Finder. Faceți clic pe el și alegeți Connect As, apoi Guest sau autentificarea dumneavoastră. Dacă nu apare, conectați-vă manual cu Go, Connect to Server și adresa smb completă.
{{% /ls-details %}}

{{% ls-details title="Am nevoie de o parolă pentru a folosi SMB?" closed="true" %}}
Nu, autentificarea este opțională. Lăsați Utilizator și Parolă goale în Setări, Partajare, Acces pentru a permite accesul ca invitat. Setați-le dacă doriți ca conexiunile să se autentifice. Un utilizator și o parolă sunt obligatorii doar dacă activați Solicită criptare SMB, pentru că conexiunile criptate nu pot fi anonime.
{{% /ls-details %}}

{{% ls-details title="Conexiunea SMB este criptată?" closed="true" %}}
Poate fi. SMB este singura conexiune Everdisk care acceptă criptare. Setați un utilizator și o parolă, apoi activați Solicită criptare SMB în Setări, Partajare. Fiecare transfer este apoi protejat cu SMB3 (AES). Celălalt dispozitiv trebuie să accepte SMB3, ceea ce Mac-urile moderne și Windows 10 sau versiunile ulterioare fac. Criptarea este o funcție Premium.
{{% /ls-details %}}

{{% ls-details title="Pot oamenii să-mi modifice sau șteargă fișierele prin SMB?" closed="true" %}}
Doar dacă permiteți asta. Comutatorul Editarea fișierelor din Setări, Partajare, Acces controlează acest lucru. Cu el activat, dispozitivele conectate pot încărca, redenumi și șterge. Cu el dezactivat, partajarea este doar pentru citire, iar ceilalți pot răsfoi și copia fișiere de pe telefonul dumneavoastră, dar nu pot modifica nimic.
{{% /ls-details %}}

{{% ls-details title="De ce s-a întrerupt conexiunea mea SMB?" closed="true" %}}
iPhone-ul dumneavoastră este serverul, iar iOS pune pe pauză aplicațiile care stau prea mult în fundal. Țineți Everdisk deschis pe ecran cât timp un dispozitiv este conectat și conectați telefonul la sursa de alimentare în timpul transferurilor lungi. De asemenea, asigurați-vă că ambele dispozitive au rămas în aceeași rețea Wi-Fi.
{{% /ls-details %}}

{{% ls-details title="SMB, WebDAV sau FTP, pe care ar trebui să îl folosesc?" closed="true" %}}
Folosiți SMB când doriți ca telefonul să se comporte ca un disc de rețea adevărat pe un Mac, un alt iPhone, Linux sau un NAS și când doriți criptare. Folosiți WebDAV când doriți un disc de rețea care funcționează bine și de pe Windows. Folosiți FTP pentru cea mai largă compatibilitate cu dispozitive și aplicații mai vechi. Everdisk le poate rula pe toate deodată, așa că nu sunteți blocat într-una singură.
{{% /ls-details %}}

{{% ls-details title="Everdisk este gratuit?" closed="true" %}}
Da, Everdisk se descarcă gratuit, iar serverul SMB este inclus. Achiziția opțională unică Premium adaugă criptare SMB, porturi personalizate și câteva alte suplimente. Puteți configura SMB și partaja fișiere fără să plătiți.
{{% /ls-details %}}

Sunteți gata să încercați? [Descărcați Everdisk din App Store](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) și deschideți-vă iPhone-ul în Finder în aproximativ un minut. Întrebări sau feedback? Scrieți-ne la **support@everappz.com**.
