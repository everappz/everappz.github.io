---
title: "Cum configurați un server WebDAV pe iPhone și iPad pentru acces și partajare de fișiere"
description: "Transformați-vă iPhone-ul sau iPad-ul într-un server WebDAV cu Everdisk și montați-l ca un disc de rețea în Mac Finder, Windows File Explorer, Linux, Android sau un alt iPhone prin Wi-Fi. Configurare completă, adresa și portul WebDAV și conectare pas cu pas pentru fiecare dispozitiv."
date: 2026-09-19
tags: ["everdisk", "webdav", "disc de retea", "partajare fisiere", "iphone", "ipad", "mac", "windows", "linux", "wifi"]
keywords: ["server WebDAV iPhone", "server WebDAV iPad", "cum configurez WebDAV pe iPhone", "montare iPhone ca disc de retea", "conectare iPhone WebDAV Mac Finder", "WebDAV Windows File Explorer iPhone", "disc de retea iphone Windows", "WebDAV Linux iPhone", "acces fisiere iPhone de pe computer", "webdav iphone la iphone", "partajare fisiere iPhone WebDAV", "mapare disc de retea iphone", "transfer fisiere iphone webdav", "adresa port webdav iphone"]
readingTime: 9
---

{{< ls-author-byline >}}

WebDAV transformă un folder într-un disc de rețea pe care un computer îl poate deschide în managerul său obișnuit de fișiere. Rulează peste același protocol web pe care îl folosește browserul dumneavoastră, motiv pentru care se descurcă bine pe Mac, Windows și Linux fără drivere speciale. Cu [Everdisk](/products/everdisk) puteți rula un server WebDAV pe iPhone-ul sau iPad-ul dumneavoastră, astfel încât telefonul apare ca un disc pe care îl puteți răsfoi, din care puteți copia și în care puteți copia de pe aproape orice computer.

WebDAV este cea mai bună alegere când Windows este în joc, pentru că Windows File Explorer se conectează la el fără probleme. Acest ghid acoperă configurarea și cum vă conectați de pe un Mac, Windows, Linux, Android și un al doilea iPhone.

## De ce aveți nevoie

- Un iPhone sau iPad cu [Everdisk](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) instalat.
- Un computer sau un alt dispozitiv în **aceeași rețea Wi-Fi**.
- Fișierele pe care doriți să le partajați, în folderul Documente al Everdisk sau în foldere pe care le adăugați.

## Configurați serverul WebDAV în Everdisk

### Pasul 1: Alegeți ce partajați și setați accesul

Deschideți Everdisk, mergeți la fila **Partajare** și apăsați **Ce partajați**. Folderul Documente este partajat implicit. Adăugați mai multe cu **Adaugă folder** și **Adaugă fișier**.

Deschideți **Setări**, apoi **Partajare**, apoi **Acces**. Activați **Editarea fișierelor** dacă doriți ca computerele conectate să copieze fișiere pe telefonul dumneavoastră și să le redenumească sau șteargă sau dezactivați-o pentru un disc doar pentru citire. Setați aici un **Utilizator** și o **Parolă** dacă doriți o autentificare sau lăsați-le goale pentru acces ca invitat.

### Pasul 2: Activați serverul WebDAV

Mergeți la **Setări**, apoi **Partajare**, apoi **Conexiuni** și activați **Computer**. Acesta este serverul WebDAV (poartă eticheta WebDAV).

### Pasul 3: Începeți partajarea și notați adresa

Întoarceți-vă la fila **Partajare** și apăsați **Start**. Secțiunea **Cum vă conectați** afișează adresa WebDAV. Arată așa:

```
http://192.168.1.20:8080
```

Numărul de după două puncte este **portul**, care este **8080** implicit. Prima parte este adresa iPhone-ului dumneavoastră în rețeaua Wi-Fi, așa că a dumneavoastră va diferi. Țineți Everdisk deschis pe ecran cât timp un dispozitiv este conectat.

## Conectați-vă de pe un Mac

1. Deschideți **Finder**, alegeți **Go**, apoi **Connect to Server** (sau apăsați **Command și K**).
2. Tastați adresa WebDAV afișată în Everdisk, de exemplu `http://192.168.1.20:8080`.
3. Apăsați **Connect**, apoi alegeți **Guest** sau introduceți **Utilizator** și **Parolă**.

iPhone-ul dumneavoastră se deschide într-o fereastră Finder și se comportă ca un folder obișnuit. Copiați fișiere în oricare direcție dacă Editarea fișierelor este activată.

## Conectați-vă de pe Windows

Windows are un client WebDAV integrat, așa că asta funcționează din File Explorer.

1. Deschideți **File Explorer**, faceți clic dreapta pe **This PC** în bara laterală și alegeți **Add a network location** (puteți folosi și **Map network drive**).
2. Când vi se cere adresa, tastați aceeași adresă WebDAV din Everdisk, de exemplu `http://192.168.1.20:8080`, apoi apăsați **Next**.
3. Introduceți **Utilizator** și **Parolă** dacă le-ați setat.

Dispozitivul apare apoi sub This PC ca o locație de rețea pe care o puteți deschide și din care puteți copia fișiere. Dacă Windows refuză să se conecteze prima dată, asigurați-vă că serviciul **WebClient** rulează (căutați Services în meniul Start, găsiți WebClient și setați-l să pornească), apoi încercați din nou.

## Conectați-vă de pe Linux

1. Deschideți managerul de fișiere și alegeți **Connect to Server** sau **Other Locations**.
2. Introduceți adresa cu un prefix WebDAV, de exemplu `dav://192.168.1.20:8080` (folosiți `davs://` doar dacă ați configurat TLS).
3. Conectați-vă ca invitat sau introduceți autentificarea dumneavoastră.

## Conectați-vă de pe Android

Android nu are un navigator WebDAV de sistem, așa că folosiți un manager de fișiere care îl acceptă:

1. Instalați o aplicație precum **Solid Explorer** sau **CX File Explorer**.
2. Adăugați o nouă conexiune **WebDAV**.
3. Introduceți gazda și **portul 8080**, alegeți schema `http` și adăugați autentificarea dumneavoastră dacă ați setat una.

## Conectați-vă de pe un alt iPhone sau iPad

Aplicația Files din iOS nu include un client WebDAV, așa că folosiți una dintre acestea:

- **Fila proprie Dispozitive din Everdisk.** Pe al doilea dispozitiv, deschideți Everdisk, mergeți la **Dispozitive**, apăsați **Conexiune nouă**, alegeți **WebDAV** și introduceți adresa, de exemplu `http://192.168.1.20:8080`. Aceasta este cea mai simplă cale și nu are nevoie de nimic în plus.
- **O aplicație WebDAV** precum Documents by Readdle, care poate adăuga o conexiune WebDAV cu aceeași adresă și autentificare.

## Preferați un link rapid în loc de un disc?

Dacă aveți nevoie doar să luați rapid un fișier și nu doriți deloc să montați un disc, activați conexiunea **Browser** în Setări, Partajare, Conexiuni. Everdisk vă oferă apoi o adresă web pe care o puteți deschide în orice browser de pe orice dispozitiv pentru a vă răsfoi și descărca fișierele. Este cel mai rapid mod de a trimite un fișier către un PC cu Windows, un Chromebook sau telefonul unui prieten.

## Doar citire sau citire și scriere

Comutatorul **Editarea fișierelor** din Setări, Partajare, Acces decide acest lucru. Activat înseamnă că computerele conectate pot încărca, redenumi și șterge. Dezactivat înseamnă că discul este doar pentru citire, așa că ceilalți pot vedea și copia fișierele dumneavoastră, dar nu le pot modifica.

## Moduri reale în care oamenii folosesc asta

- **Copiați fișiere pe iPhone de pe un PC cu Windows** mapându-l ca o locație de rețea și trăgându-le acolo.
- **Descărcați fotografii și documente pe un laptop** folosind managerul de fișiere pe care îl cunoașteți deja, fără cablu și fără iTunes.
- **Editați un document pe loc** de pe Mac-ul dumneavoastră, deschizându-l direct de pe telefon și salvându-l înapoi.
- **Mutați un folder între un iPhone și un iPad** folosind fila Dispozitive din Everdisk de pe dispozitivul care primește.

## Câteva sfaturi

- Țineți Everdisk deschis cât timp un dispozitiv este conectat. Blocarea telefonului mult timp poate pune aplicația pe pauză.
- Pe Windows, dacă conexiunea eșuează, porniți serviciul WebClient și încercați adresa din nou.
- WebDAV și SMB se montează amândouă ca discuri de rețea. Folosiți WebDAV când Windows este implicat și [SMB](/docs/howto/how-to-set-up-smb-server-on-iphone-ipad-for-file-sharing/) când doriți viteza Finder și criptare.
- Pentru cele mai rapide transferuri, țineți calitatea fotografiilor și videoclipurilor pe Original în Setări.

## Întrebări frecvente

{{% ls-details title="Care este adresa și portul WebDAV pentru iPhone-ul meu?" closed="true" %}}
După ce începeți partajarea, Everdisk afișează adresa pe ecranul Partajare. Arată ca http://192.168.1.20:8080. 8080 este portul pe care Everdisk îl folosește pentru WebDAV, iar prima parte este adresa iPhone-ului dumneavoastră în rețeaua Wi-Fi, așa că a dumneavoastră va fi diferită.
{{% /ls-details %}}

{{% ls-details title="Cum mă conectez la WebDAV-ul iPhone-ului meu de pe Windows?" closed="true" %}}
Deschideți File Explorer, faceți clic dreapta pe This PC și alegeți Add a network location sau Map network drive. Introduceți adresa WebDAV din Everdisk, de exemplu http://192.168.1.20:8080, apoi introduceți autentificarea dumneavoastră dacă ați setat una. Dacă Windows nu se conectează, asigurați-vă că serviciul WebClient rulează (căutați Services, găsiți WebClient, porniți-l) și încercați din nou.
{{% /ls-details %}}

{{% ls-details title="Pot folosi WebDAV între două iPhone-uri?" closed="true" %}}
Da, dar aplicația Files din iOS nu are un client WebDAV, așa că folosiți Everdisk pe al doilea dispozitiv. Deschideți fila Dispozitive, apăsați Conexiune nouă, alegeți WebDAV și introduceți adresa afișată pe primul telefon. Funcționează și o aplicație WebDAV precum Documents by Readdle.
{{% /ls-details %}}

{{% ls-details title="WebDAV are nevoie de o parolă?" closed="true" %}}
Nu, autentificarea este opțională. Lăsați Utilizator și Parolă goale în Setări, Partajare, Acces pentru acces ca invitat sau setați-le dacă doriți ca conexiunile să se autentifice.
{{% /ls-details %}}

{{% ls-details title="Pot alți oameni să-mi modifice fișierele prin WebDAV?" closed="true" %}}
Doar dacă permiteți asta. Comutatorul Editarea fișierelor din Setări, Partajare, Acces controlează acest lucru. Activat le permite dispozitivelor conectate să încarce, redenumească și șteargă. Dezactivat face discul doar pentru citire, așa că ceilalți pot vedea și copia, dar nu pot modifica nimic.
{{% /ls-details %}}

{{% ls-details title="WebDAV sau SMB, care este diferența?" closed="true" %}}
Ambele montează iPhone-ul dumneavoastră ca un disc de rețea. WebDAV rulează peste protocolul web și se conectează fără probleme din Windows File Explorer, ceea ce este principala sa forță. SMB este sistemul nativ de partajare a fișierelor pe Mac, Linux și dispozitive NAS, este de obicei mai rapid pe un Mac și este singura conexiune Everdisk care poate cripta transferurile. Everdisk le poate rula pe ambele deodată.
{{% /ls-details %}}

{{% ls-details title="De ce se deconectează discul meu WebDAV?" closed="true" %}}
iPhone-ul dumneavoastră este serverul, iar iOS pune pe pauză aplicațiile care stau prea mult în fundal. Țineți Everdisk deschis pe ecran cât timp un dispozitiv este conectat și conectați-l la sursa de alimentare pentru transferuri lungi. De asemenea, confirmați că ambele dispozitive sunt încă în aceeași rețea Wi-Fi.
{{% /ls-details %}}

{{% ls-details title="Mă pot conecta prin WebDAV fără Wi-Fi?" closed="true" %}}
Da, dacă vă conectați iPhone-ul la un Mac cu un cablu. Everdisk afișează apoi o adresă suplimentară de conexiune prin cablu pe care Mac-ul conectat o poate deschide în Finder, care funcționează chiar și fără niciun Wi-Fi. Pe cablu, doar acel Mac poate ajunge la dispozitiv.
{{% /ls-details %}}

{{% ls-details title="Everdisk este gratuit?" closed="true" %}}
Da, Everdisk se descarcă gratuit, iar serverul WebDAV este inclus. O achiziție opțională unică Premium adaugă suplimente precum porturi personalizate și conversia fotografiilor și videoclipurilor. Puteți configura WebDAV și partaja fișiere fără să plătiți.
{{% /ls-details %}}

Sunteți gata să încercați? [Descărcați Everdisk din App Store](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) și montați-vă iPhone-ul ca un disc în câteva minute. Întrebări sau feedback? Scrieți-ne la **support@everappz.com**.
