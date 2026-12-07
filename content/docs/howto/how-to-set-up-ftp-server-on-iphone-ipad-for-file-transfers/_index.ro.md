---
title: "Cum configurați un server FTP pe iPhone și iPad pentru transferuri de fișiere"
description: "Transformați-vă iPhone-ul sau iPad-ul într-un server FTP cu Everdisk și transferați fișiere de pe un Mac, un PC cu Windows, Linux, Android, o aplicație FTP precum FileZilla sau un alt iPhone prin Wi-Fi. Configurare completă, adresa și portul ftp, acces ca invitat și conectare pas cu pas pentru fiecare dispozitiv."
date: 2026-09-19
tags: ["everdisk", "ftp", "transfer fisiere", "filezilla", "cyberduck", "iphone", "ipad", "mac", "windows", "wifi"]
keywords: ["server FTP iPhone", "server FTP iPad", "cum configurez FTP pe iPhone", "aplicatie server ftp iphone", "conectare FileZilla la iPhone", "Cyberduck iPhone FTP", "transfer fisiere iPhone FTP", "ftp iphone la computer", "ftp iphone la iphone", "conectare la iPhone FTP de pe Windows", "adresa port ftp iphone", "ftp anonim iphone", "partajare fisiere iphone ftp", "iphone ftp pentru camera nas"]
readingTime: 9
---

{{< ls-author-byline >}}

FTP este soluția veche și de încredere pentru transferul de fișiere. Există de zeci de ani, ceea ce este exact motivul pentru care este atât de utilă: aproape orice poate comunica cu un server îl înțelege. Camerele, televizoarele smart, routerele, discurile de rețea, instrumentele de automatizare și fiecare aplicație FTP de desktop vorbesc FTP. Cu [Everdisk](/products/everdisk) puteți rula un server FTP pe iPhone-ul sau iPad-ul dvs., astfel încât telefonul devine un loc la care acele dispozitive și aplicații se pot conecta și pot muta fișiere.

Apelați la FTP când celelalte opțiuni nu se potrivesc, de exemplu un dispozitiv mai vechi sau o aplicație care știe să se conecteze doar prin FTP. Acest ghid acoperă configurarea și cum vă conectați de pe un Mac, Windows, o aplicație FTP, Linux, Android și un al doilea iPhone.

## De ce aveți nevoie

- Un iPhone sau iPad cu [Everdisk](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) instalat.
- Un computer, o aplicație sau un dispozitiv în **aceeași rețea Wi-Fi**.
- Fișierele pe care doriți să le partajați, în folderul Documente al Everdisk sau în foldere pe care le adăugați.

## Configurați serverul FTP în Everdisk

### Pasul 1: Alegeți ce partajați și setați accesul

Deschideți Everdisk, mergeți la fila **Partajare** și apăsați **Ce partajați**. Folderul Documente este partajat implicit. Adăugați mai multe cu **Adaugă folder** și **Adaugă fișier**.

Deschideți **Setări**, apoi **Partajare**, apoi **Acces**. Activați **Editarea fișierelor** dacă doriți ca oamenii să încarce, redenumească și șteargă sau dezactivați-o pentru a permite doar descărcări. Setați un **Utilizator** și o **Parolă** dacă doriți o autentificare sau lăsați-le goale, astfel încât oricine să se poată conecta ca invitat.

### Pasul 2: Activați serverul FTP

Mergeți la **Setări**, apoi **Partajare**, apoi **Conexiuni** și activați **Alte aplicații și dispozitive**. Acesta este serverul FTP (poartă eticheta FTP).

### Pasul 3: Începeți partajarea și notați adresa

Întoarceți-vă la fila **Partajare** și apăsați **Start**. Secțiunea **Cum vă conectați** afișează adresa FTP. Arată așa:

```
ftp://192.168.1.20:2121
```

Numărul de după două puncte este **portul**, care este **2121** implicit. Prima parte este adresa iPhone-ului dvs. în rețeaua Wi-Fi, așa că a dvs. va fi diferită. Țineți Everdisk deschis pe ecran cât timp un dispozitiv este conectat.

## Conectați-vă de pe un Mac

1. Deschideți **Finder**, alegeți **Go**, apoi **Connect to Server** (sau apăsați **Command și K**).
2. Tastați adresa FTP afișată în Everdisk, de exemplu `ftp://192.168.1.20:2121`.
3. Apăsați **Connect**, apoi alegeți **Guest** sau introduceți **Utilizator** și **Parolă**.

Finder montează partajarea FTP, așa că puteți răsfoi și copia fișiere pe Mac-ul dvs. Rețineți că Finder deschide FTP doar pentru citire. Când doriți să încărcați de pe un Mac, folosiți o aplicație FTP așa cum este descris mai jos.

## Conectați-vă de pe Windows

1. Deschideți **File Explorer** și faceți clic pe bara de adrese din partea de sus.
2. Tastați adresa FTP din Everdisk, de exemplu `ftp://192.168.1.20:2121`, și apăsați **Enter**.
3. Introduceți **Utilizator** și **Parolă** dacă le-ați setat sau continuați ca invitat.

Fișierele partajate apar în fereastră și le puteți copia pe PC-ul dvs.

## Conectați-vă cu o aplicație FTP (FileZilla, Cyberduck)

Pentru încărcări și control complet, o aplicație FTP este cel mai bun instrument. **FileZilla** și **Cyberduck** sunt gratuite și rulează pe Windows, Mac și Linux.

1. Deschideți aplicația și creați o nouă conexiune.
2. Setați **Host**-ul la adresa Wi-Fi a iPhone-ului dvs. și **Port**-ul la **2121**.
3. Pentru autentificare, introduceți **Utilizator** și **Parolă** sau alegeți **Anonymous** dacă nu ați setat una.
4. Conectați-vă și trageți fișiere în ambele direcții (încărcările au nevoie de Editarea fișierelor activată).

## Conectați-vă de pe Linux

1. Deschideți managerul dvs. de fișiere și alegeți **Connect to Server** sau **Other Locations**.
2. Introduceți adresa, de exemplu `ftp://192.168.1.20:2121`.
3. Conectați-vă ca invitat sau cu autentificarea dvs.

Puteți folosi și orice client FTP Linux din terminal, îndreptându-l către aceeași gazdă și portul 2121.

## Conectați-vă de pe Android

Android nu are un navigator FTP de sistem, așa că folosiți o aplicație:

1. Instalați un client FTP precum **AndFTP**, **FTPCafe** sau un manager de fișiere cu suport FTP precum **Solid Explorer**.
2. Adăugați o conexiune cu gazda, **portul 2121** și autentificarea dvs. sau Anonymous.
3. Răsfoiți și transferați.

## Conectați-vă de pe un alt iPhone sau iPad

Aplicația Files din iOS nu include un client FTP, așa că folosiți una dintre acestea pe al doilea dispozitiv:

- **Fila proprie Dispozitive din Everdisk.** Deschideți Everdisk, mergeți la **Dispozitive**, apăsați **Conexiune nouă**, alegeți **FTP** și introduceți adresa, de exemplu `ftp://192.168.1.20:2121`. Aceasta este cea mai simplă cale.
- **O aplicație FTP dedicată** pentru iOS, folosind aceeași gazdă, portul 2121 și autentificarea.

## Conectați alte echipamente: camere, televizoare, routere și NAS

Aici strălucește FTP. Multe dispozitive au un client FTP integrat care poate trimite sau prelua fișiere:

- **Camerele** care încarcă fotografii prin FTP le pot trimite direct pe iPhone-ul dvs.
- **Televizoarele smart, routerele, casetele NAS și instrumentele de automatizare** care acceptă FTP se pot conecta în același fel.

Îndreptați-le către adresa Wi-Fi a iPhone-ului dvs., portul **2121** și autentificarea dvs. (sau Anonymous), folosind adresa afișată în Everdisk.

## Doar citire sau citire și scriere

Comutatorul **Editarea fișierelor** din Setări, Partajare, Acces controlează acest lucru. Activat le permite oamenilor să încarce, redenumească și șteargă. Dezactivat înseamnă că pot doar să descarce. Alegeți doar citire când oferiți fișiere și nu doriți să se modifice nimic pe telefonul dvs.

## Moduri reale în care oamenii folosesc asta

- **Conectați FileZilla la iPhone-ul dvs.** și împingeți un lot de fișiere pe telefon dintr-o singură mișcare.
- **Lăsați o aplicație sau un dispozitiv vechi care vorbește doar FTP** să ajungă la fișierele dvs. când nimic altceva nu se conectează.
- **Primiți fotografii de la o cameră** care încarcă prin FTP.
- **Mutați fișiere între un iPhone și un iPad** folosind fila Dispozitive din Everdisk de pe dispozitivul care primește.

## Câteva sfaturi

- Țineți Everdisk deschis cât timp un dispozitiv este conectat, întrucât iOS pune pe pauză aplicațiile din fundal după o vreme.
- Pentru a încărca de pe un Mac, folosiți FileZilla sau Cyberduck în loc de Finder, pentru că Finder deschide FTP doar pentru citire.
- Lăsați autentificarea goală pentru cea mai largă compatibilitate, apoi conectați-vă ca Anonymous, ceea ce majoritatea clienților FTP oferă.
- FTP nu își criptează traficul. Într-o rețea în care nu aveți încredere, folosiți în schimb [serverul SMB cu criptare](/docs/howto/how-to-set-up-smb-server-on-iphone-ipad-for-file-sharing/).

## Întrebări frecvente

{{% ls-details title="Care este adresa și portul FTP pentru iPhone-ul meu?" closed="true" %}}
După ce începeți partajarea, Everdisk afișează adresa pe ecranul Partajare. Arată ca ftp://192.168.1.20:2121. 2121 este portul pe care Everdisk îl folosește pentru FTP, iar prima parte este adresa iPhone-ului dvs. în rețeaua Wi-Fi, așa că a dvs. va fi diferită.
{{% /ls-details %}}

{{% ls-details title="Cum conectez FileZilla sau Cyberduck la iPhone-ul meu?" closed="true" %}}
Deschideți aplicația și creați o nouă conexiune. Setați Host-ul la adresa Wi-Fi a iPhone-ului dvs. și Port-ul la 2121. Introduceți Utilizator și Parolă sau alegeți Anonymous dacă nu ați setat una în Everdisk. Conectați-vă și puteți trage fișiere în ambele direcții când Editarea fișierelor este activată.
{{% /ls-details %}}

{{% ls-details title="Mă pot conecta la iPhone-ul meu FTP de pe Windows?" closed="true" %}}
Da. Deschideți File Explorer, faceți clic pe bara de adrese, tastați adresa FTP din Everdisk (de exemplu ftp://192.168.1.20:2121) și apăsați Enter. Introduceți autentificarea dvs. dacă ați setat una sau continuați ca invitat. Pentru încărcări și mai mult control, folosiți în schimb o aplicație FTP precum FileZilla.
{{% /ls-details %}}

{{% ls-details title="Am nevoie de o autentificare pentru FTP?" closed="true" %}}
Nu, autentificarea este opțională. Lăsați Utilizator și Parolă goale în Setări, Partajare, Acces și conectați-vă ca Anonymous, ceea ce majoritatea clienților FTP oferă. Setați o autentificare dacă doriți ca conexiunile să se autentifice mai întâi.
{{% /ls-details %}}

{{% ls-details title="De ce pot doar să descarc și nu să încarc prin FTP?" closed="true" %}}
Două motive sunt frecvente. Primul, comutatorul Editarea fișierelor din Setări, Partajare, Acces trebuie să fie activat pentru a permite încărcări, redenumiri și ștergeri. Al doilea, Mac Finder deschide FTP doar pentru citire, așa că folosiți o aplicație FTP precum FileZilla sau Cyberduck când doriți să încărcați.
{{% /ls-details %}}

{{% ls-details title="Pot folosi FTP între două iPhone-uri?" closed="true" %}}
Da. Porniți serverul FTP pe primul iPhone. Pe al doilea, deschideți Everdisk, mergeți la fila Dispozitive, apăsați Conexiune nouă, alegeți FTP și introduceți adresa afișată pe primul telefon. Funcționează și o aplicație FTP dedicată pentru iOS, întrucât aplicația Files din iOS nu include un client FTP.
{{% /ls-details %}}

{{% ls-details title="FTP este sigur?" closed="true" %}}
FTP simplu nu își criptează traficul, așa că tratați-l ca pe un instrument pentru rețele în care aveți încredere, precum Wi-Fi-ul de acasă. Într-o rețea pe care nu o controlați, folosiți serverul SMB cu Solicită criptare SMB activat, care protejează fiecare transfer.
{{% /ls-details %}}

{{% ls-details title="Ce dispozitive se pot conecta prin FTP?" closed="true" %}}
Aproape orice cu un client FTP. Asta include computere Mac, Windows și Linux, aplicații FTP precum FileZilla și Cyberduck, manageri de fișiere Android și echipamente precum camere, televizoare smart, routere, casete NAS și instrumente de automatizare. Această acoperire largă este principalul motiv pentru a alege FTP.
{{% /ls-details %}}

{{% ls-details title="De ce s-a întrerupt conexiunea mea FTP?" closed="true" %}}
iPhone-ul dvs. este serverul, iar iOS pune pe pauză aplicațiile care stau prea mult în fundal. Țineți Everdisk deschis pe ecran cât timp un dispozitiv este conectat și conectați-l la sursa de alimentare pentru transferuri lungi. De asemenea, asigurați-vă că ambele dispozitive sunt încă în aceeași rețea Wi-Fi.
{{% /ls-details %}}

{{% ls-details title="Everdisk este gratuit?" closed="true" %}}
Da, Everdisk se descarcă gratuit, iar serverul FTP este inclus. O achiziție opțională unică Premium adaugă suplimente precum porturi personalizate și conversia fotografiilor și videoclipurilor. Puteți configura FTP și transfera fișiere fără să plătiți.
{{% /ls-details %}}

Gata să încercați? [Descărcați Everdisk din App Store](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) și conectați primul dvs. client FTP în câteva minute. Întrebări sau feedback? Scrieți-ne la **support@everappz.com**.
