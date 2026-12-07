---
title: "Cum să preluați gratuit metadatele, pictogramele și capturile de ecran din App Store"
date: 2026-06-13
description: "Ghid pas cu pas pentru preluarea metadatelor, pictogramei, capturilor de ecran și detaliilor localizate din App Store pentru orice aplicație iOS folosind AppLookup.pro, un instrument gratuit de browser bazat pe API-ul oficial iTunes Search."
keywords: [
  "metadate app store", "preluare date app store", "descărcare pictogramă app store",
  "descărcare capturi de ecran app store", "instrument căutare app store", "itunes search api",
  "extractor metadate aplicație", "metadate aplicație iOS", "instrument gratuit api app store",
  "descărcare pictogramă aplicație în rezoluție înaltă", "analiză concurență app store",
  "date localizate app store", "căutare țară app store", "instrument gratuit aso"
]
tags: [
  "Metadate App Store", "Căutare aplicații", "iTunes Search API",
  "Descărcare pictogramă aplicație", "Capturi de ecran aplicații", "Analiză ASO"
]
sidebar:
  exclude: true
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

## Obțineți date App Store în câteva secunde

**Versiunea scurtă:** [AppLookup.pro](https://applookup.pro) este un instrument gratuit care obține date publice pentru orice aplicație iOS, iPadOS, macOS sau tvOS. Obțineți titlul, descrierea, noutățile, versiunea, prețul, evaluările, pictograma aplicației, capturile de ecran, dispozitivele acceptate și răspunsul brut iTunes API. Fiecare câmp are un buton de copiere cu o atingere. Deschideți site-ul, lipiți un link App Store sau tastați numele aplicației și aveți datele.

Folosiți-l pentru:

- **Cercetare ASO.** Vedeți cum scriu aplicațiile de top titlurile, subtitlurile, descrierile și cuvintele cheie.
- **Urmărirea concurenților.** Verificați actualizările de versiuni, evaluările și prețurile pe diferite piețe.
- **Descărcare resurse.** Salvați pictograma oficială a aplicației și capturile de ecran la dimensiune completă într-un singur ZIP.
- **Verificări de localizare.** Comparați descrierea, noutățile și capturile de ecran pe peste 40 de țări App Store.
- **Testare API.** Copiați JSON-ul brut iTunes Search API direct în codul dvs. sau în Postman.

## Ce este AppLookup.pro?

[AppLookup.pro](https://applookup.pro) este un instrument gratuit de căutare în App Store bazat pe browser. Rulează în întregime pe dispozitivul dvs. Fiecare rezultat vine direct din [iTunes Search API](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/index.html) oficial de la Apple. Fără scraping. Fără înregistrare. Fără urmărire.

### Ce obțineți

- **Căutare după numele aplicației sau URL App Store.** Completarea automată afișează rezultate live pe măsură ce tastați.
- **Peste 40 de magazine pe țări.** Comutați între US, UK, JP, DE, FR, BR și altele.
- **Metadate complete.** Titlu, subtitlu, dezvoltator, bundle ID, versiune, preț, dimensiune fișier, evaluări, dată lansare, rating de conținut, limbi și dispozitive acceptate.
- **Resurse în rezoluție înaltă.** Pictograme de aplicație și capturi de ecran pentru iPhone, iPad, macOS și Apple TV.
- **Descărcare ZIP în bloc.** Obțineți toate pictogramele sau toate capturile de ecran într-o singură arhivă.
- **JSON brut iTunes API.** Răspunsul exact de la Apple, gata de copiat.
- **Butoane de copiere pe fiecare câmp.** O atingere pune valoarea în clipboard.

## Cum să folosiți AppLookup.pro pas cu pas

### Pasul 1. Introduceți numele aplicației sau lipiți un URL App Store

Deschideți [applookup.pro](https://applookup.pro) și începeți să tastați numele aplicației. Completarea automată afișează rezultate live App Store pe măsură ce tastați.

Puteți de asemenea să lipiți un link direct App Store, precum `https://apps.apple.com/us/app/instagram/id389801252`, sau doar ID-ul aplicației. Instrumentul extrage ID-ul pentru dvs. Gestionează și URL-urile de redirecționare Google.

![Introduceți un nume de aplicație sau URL App Store în AppLookup.pro](/blog/how-to-fetch-app-store-metadata-icons-and-screenshots/1-app-store-lookup-enter-app-name.webp)

### Pasul 2. Preluați informațiile aplicației și descărcați pictograma

Apăsați **Lookup** sau apăsați Enter. Instrumentul apelează iTunes Search API oficial și afișează pictograma aplicației, numele dezvoltatorului, evaluarea, versiunea și prețul în mai puțin de o secundă.

Derulați la secțiunea **App Icon**. Fiecare dimensiune de pictogramă pe care o returnează Apple apare ca un card. Fiecare card are:

- **Direct Link.** Deschide imaginea la dimensiune completă într-o filă nouă.
- **Download.** Salvează fișierul pe computerul dvs.

Folosiți **Download All Icons (ZIP)** pentru a obține fiecare dimensiune de pictogramă într-o singură arhivă. Același lucru este valabil pentru capturile de ecran: fiecare secțiune de platformă are propriul buton **Download All (ZIP)**.

![Descărcați pictograme de aplicație și capturi de ecran din AppLookup.pro](/blog/how-to-fetch-app-store-metadata-icons-and-screenshots/2-app-store-lookup-view-app-details-icons.webp)

### Pasul 3. Citiți detaliile aplicației și copiați orice câmp

Derulați la **App Details**. Veți vedea bundle ID, versiune, preț, dimensiune fișier, OS minim, dată lansare, dată ultimei actualizări, rating de conținut, genuri, ID-uri de gen, limbi, vânzător, ID artist și ID melodie.

Atingeți butonul **Copy** pe orice card. Valoarea merge în clipboard-ul dvs. și butonul afișează o bifă verde «Copied».

Același lucru funcționează pentru **Description**, **What's New** și **Supported Devices**. Aceste secțiuni sunt derulabile, astfel încât puteți citi textul complet fără să vă pierdeți locul, iar butonul Copy pune întregul câmp în clipboard.

![Vizualizați detaliile complete App Store și copiați orice câmp cu o atingere](/blog/how-to-fetch-app-store-metadata-icons-and-screenshots/3-app-store-lookup-view-app-details.webp)

### Pasul 4. Vizualizați răspunsul API brut App Store

Aveți nevoie de JSON-ul exact pe care îl returnează Apple? Derulați la **Raw API Response**. Întreaga încărcătură utilă iTunes Search API este afișată într-un vizualizator derulabil cu un buton **Copy** în partea de sus. O atingere copiază întregul obiect JSON.

**iTunes Lookup URL** este afișat chiar deasupra acestuia. Lipiți-l în Postman, curl sau în browserul dvs. pentru a relua aceeași cerere.

![Vizualizați și copiați răspunsul JSON brut iTunes Search API](/blog/how-to-fetch-app-store-metadata-icons-and-screenshots/4-app-store-lookup-view-app-raw-api-response.webp)

### Pasul 5. Schimbați țara pentru a vedea versiunea localizată

Metadatele App Store se schimbă în funcție de țară. Aceeași aplicație are adesea un titlu, subtitlu, descriere, capturi de ecran și preț diferite în fiecare piață.

Alegeți o țară din meniul derulant din partea de sus. URL-ul din caseta de introducere se actualizează automat. Apăsați **Lookup** din nou pentru a relua preluarea aplicației pe acea piață.

Acesta este cel mai rapid mod de a verifica cum își prezintă un concurent aplicația în Japonia, Germania, Brazilia sau în oricare dintre cele peste 40 de țări acceptate.

![Comutați magazinele pe țări pentru a vedea metadatele localizate App Store](/blog/how-to-fetch-app-store-metadata-icons-and-screenshots/5-app-store-lookup-change-app-country.webp)

### Pasul 6. Copiați metadatele localizate

Odată ce rezultatul țării se încarcă, fiecare câmp funcționează în același mod. Atingeți **Copy** pe descriere, noutăți, numele aplicației, dezvoltator, bundle ID sau orice card de detalii pentru a captura textul localizat.

Acest lucru face ușoară construirea de foi de calcul de comparație una lângă alta sau alimentarea textului localizat în revizuirea traducerii.

![Copiați descrierea și metadatele localizate App Store cu o atingere](/blog/how-to-fetch-app-store-metadata-icons-and-screenshots/6-app-store-lookup-copy-localized-app-description.webp)

## Cine folosește AppLookup.pro

- **Dezvoltatori independenți** care fac cercetare ASO înainte de o lansare.
- **Echipe ASO și de marketing** care urmăresc actualizările și prețurile concurenței.
- **Designeri** care obțin pictograma oficială a aplicației în rezoluție înaltă și capturi de ecran pentru kituri de presă și studii de caz.
- **Echipe de localizare** care auditează care piețe sunt acoperite și unde textul implicit în engleză este încă livrat.
- **Ingineri backend și QA** care testează integrările iTunes Search API fără a scrie un scraper.
- **Scriitori și bloggeri** care au nevoie de pictograma oficială a aplicației și de câteva capturi de ecran pentru o postare.

## Confidențialitate și declinare a responsabilității

AppLookup.pro rulează în browserul dvs. Nu există autentificare. Nu există urmărire. Nu există jurnalizare pe server a aplicațiilor pe care le căutați. Cererile merg direct din browserul dvs. către [iTunes Search API](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/index.html) de la Apple.

Acest instrument este destinat doar **scopurilor educaționale și de cercetare**. Toate datele sunt preluate din API-ul public oficial Apple și rămân proprietatea Apple Inc. și a editorilor de aplicații listați. Utilizarea instrumentului este supusă [Apple Media Services Terms and Conditions](https://www.apple.com/legal/internet-services/terms/site.html). Vă rugăm să respectați limitele de rată Apple și să nu redistribuiți resurse protejate de drepturi de autor.

## Încercați acum

Nu aveți nevoie de o cheie API, un cont de dezvoltator sau un plan plătit pentru a inspecta datele App Store. Deschideți [applookup.pro](https://applookup.pro), lipiți orice URL App Store și veți avea metadatele, pictogramele și JSON-ul brut în câteva secunde.

## Open Source

AppLookup.pro este open source. Rapoartele de erori, adăugările de țări și pull request-urile sunt binevenite.

{{< cards cols="1" >}}
  {{< ls-card link="https://github.com/everappz/AppStoreLookup" title="AppLookup.pro pe GitHub" icon="github" tag="open source" >}}
{{< /cards >}}

---

## Întrebări frecvente

{{% ls-details title="AppLookup.pro este cu adevărat gratuit?" closed="true" %}}
Da. AppLookup.pro este 100 la sută gratuit și open source. Rulează în browserul dvs. Nu există înregistrare, nivel plătit sau plafon de utilizare dincolo de propriile limite iTunes Search API ale Apple.
{{% /ls-details %}}

{{% ls-details title="De unde provin datele?" closed="true" %}}
Fiecare rezultat este preluat în timp real din [iTunes Search API](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/index.html) oficial de la Apple. Instrumentul nu face scraping pe paginile App Store și nu memorează răspunsurile în cache pe niciun server.
{{% /ls-details %}}

{{% ls-details title="Pot descărca pictograma aplicației în rezoluție înaltă?" closed="true" %}}
Da. Secțiunea **App Icon** afișează fiecare URL de pictogramă pe care Apple îl returnează. Fiecare card are un Direct Link și un buton Download, iar un buton Download All Icons ZIP le împachetează într-o singură arhivă.
{{% /ls-details %}}

{{% ls-details title="Pot descărca toate capturile de ecran App Store deodată?" closed="true" %}}
Da. Fiecare secțiune de capturi de ecran (iPhone, iPad, macOS și Apple TV) are un buton **Download All (ZIP)** care grupează fiecare captură de ecran la rezoluție completă.
{{% /ls-details %}}

{{% ls-details title="Cum văd cum arată o aplicație într-o altă țară?" closed="true" %}}
Alegeți o țară din meniul derulant din partea de sus a paginii. Sunt acceptate peste 40 de magazine. Apăsați **Lookup** din nou și instrumentul va relua preluarea aplicației pentru acea țară, afișând titlul, descrierea, capturile de ecran, noutățile și prețul localizate.
{{% /ls-details %}}

{{% ls-details title="Pot copia câmpuri individuale precum bundle ID sau data lansării?" closed="true" %}}
Da. Fiecare câmp de text din rezultat are propriul buton Copy: numele aplicației, dezvoltator, descriere, noutăți, bundle ID, versiune, preț, dimensiune fișier, OS minim, dată lansare, rating de conținut, limbi, dispozitive acceptate și JSON brut.
{{% /ls-details %}}

{{% ls-details title="AppLookup.pro funcționează pentru orice aplicație iOS?" closed="true" %}}
Funcționează pentru orice aplicație care este listată public în cel puțin o țară App Store și returnată de iTunes Search API. Aplicațiile nelistate, eliminate sau distribuite în întreprindere nu vor apărea.
{{% /ls-details %}}

{{% ls-details title="Acceptă aplicații macOS și Apple TV?" closed="true" %}}
Da. Dacă aplicația are capturi de ecran macOS sau Apple TV în răspunsul iTunes Search API, AppLookup.pro le afișează în propriul panou derulabil cu butoane de descărcare.
{{% /ls-details %}}

{{% ls-details title="Pot folosi JSON-ul brut în propriul cod?" closed="true" %}}
Da. Secțiunea Raw API Response afișează JSON-ul exact pe care îl returnează Apple. Copiați-l în Postman, un test unitar sau un pipeline backend. Vă rugăm să respectați termenii API Apple și limitele de rată rezonabile.
{{% /ls-details %}}

{{% ls-details title="Este sigur să lipiți URL-uri App Store în instrument?" closed="true" %}}
Da. URL-ul este analizat în browserul dvs. Singurul apel de rețea de ieșire este căutarea către iTunes Search API de la Apple.
{{% /ls-details %}}

{{% ls-details title="Care este diferența dintre AppLookup.pro și AppKeywords.pro?" closed="true" %}}
[AppLookup.pro](https://applookup.pro) este pentru citirea metadatelor App Store din orice aplicație publicată: cercetarea concurenței, descărcarea resurselor, verificările de localizare. [AppKeywords.pro](https://appkeywords.pro) este pentru scrierea metadatelor App Store pentru propria dvs. aplicație: optimizarea titlului, subtitlului și cuvintelor cheie cu suport Fastlane. Cele două instrumente funcționează bine împreună.
{{% /ls-details %}}
