---
title: "Setări"
date: 2020-01-01
description: "Explorați toate setările din Evermusic, inclusiv configurarea audio, sincronizarea bibliotecii muzicale, folderele offline, metadatele, personalizarea, accesibilitatea, widgeturile, CarPlay și opțiunile de backup."
keywords: [
  "Evermusic", "setări", "setări audio", "sincronizare bibliotecă muzicală",
  "foldere offline", "egalizator", "crossfade", "redare gapless",
  "procesor audio", "setări liste de redare", "actualizare premium",
  "restaurare achiziții", "manager fișiere", "editor etichete", "WiFi drive",
  "voiceover", "backup aplicație", "accesibilitate", "localizare",
  "widgeturi", "CarPlay", "audio spațial", "pitch audio"
]
tags: ["evermusic", "ghid", "setări"]
readingTime: 16
---


Ecranul Setări este centrul de control al Evermusic. De aici puteți face upgrade la Premium, configura playerul audio, gestiona biblioteca de muzică, configura managerul de fișiere, personaliza interfața, activa widgeturile și CarPlay, face backup pentru date și accesa ajutor și informații legale. Secțiunile sunt grupate sub anteturi: **Achiziții și actualizări**, preferințe aplicație, **Ajutor** și **Aspecte legale și confidențialitate**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Ecranul Setări Evermusic" image="/docs/guide/evermusic/evermusic-guide-settings/img/settings-main-screen.webp" >}}
{{< /cards >}}

## Achiziții și Actualizări

### Upgrade la Premium

Actualizați aplicația la versiunea Premium pentru a elimina toate limitările. Versiunea gratuită oferă o achiziție în aplicație pe viață și două opțiuni de abonament care deblochează setul complet de funcții.

Partajarea în Familie este activată pentru toate achizițiile și planurile, astfel încât puteți partaja versiunea Premium cu membrii familiei dvs.

Puteți citi mai multe despre achiziții și versiunea Premium aici: [Care este diferența dintre Evermusic și Evermusic Premium](/docs/faq/evermusic/what-is-the-difference-between-evermusic-and-evermusic-premium/).

#### Evermusic Free (pictogramă albastră) vs Evermusic Pro (pictogramă roșie)

Evermusic este publicat în App Store sub două pictograme/culori diferite:

- **Evermusic Free (pictogramă albastră)** este împărțit în **două aplicații App Store separate cu ID-uri de pachet diferite** — una pentru **iOS/iPadOS** și una dedicată pentru **macOS** (binar Universal care rulează atât pe **Apple Silicon cât și pe Intel Mac**). Achizițiile Premium în aplicație sunt **partajate între aplicațiile albastre pentru iOS și Mac prin iCloud** — cumpărați Premium pe iPhone și se activează automat pe Mac (și invers), atâta timp cât ambele dispozitive folosesc același Apple ID cu iCloud activat.
- **Evermusic Pro (pictogramă roșie)** este o **singură aplicație App Store** cu un **singur ID de pachet** care rulează pe **iPhone, iPad și Apple Silicon Mac (M1 și versiuni ulterioare)**. Are **aceeași funcționalitate ca Evermusic Free cu un plan Premium activat**. Aplicația roșie **nu suportă Intel Mac**, motiv pentru care prețul său este ușor mai mic decât achiziția Premium echivalentă din aplicația albastră. Evermusic Pro de asemenea **nu colectează niciun fel de diagnostice sau analize de utilizator** — analizele sunt complet dezactivate în compilație, fără opțiune de activare.

Deoarece ID-urile de pachet diferă între albastru și roșu, o achiziție Premium în aplicație activată în aplicația albastră nu deblochează gratuit aplicația roșie și invers. Dacă utilizați deja aplicația albastră cu Premium activat, nu este nevoie să instalați aplicația roșie — aveți deja tot ceea ce oferă Pro.

### Partajarea Achizițiilor între iOS și Mac

Achizițiile pe viață și abonamentele sunt partajate între iOS și Mac folosind iCloud. Dacă dețineți deja Premium pe iOS, asigurați-vă că aveți instalată cea mai recentă versiune și că iCloud este activat. Porniți aplicația pe iOS și așteptați un minut pentru ca informațiile dvs. de achiziție să fie încărcate în iCloud.

Puteți, de asemenea, atinge **Restaurare Achiziții** în setările aplicației. Ulterior, instalați cea mai recentă versiune a aplicației din App Store pe Mac și porniți aplicația. Asigurați-vă că aveți o conexiune la internet și că sunteți conectat cu același cont iCloud și App Store pe ambele dispozitive. Așteptați un minut pentru ca aplicația să descarce informațiile de achiziție din iCloud. Versiunea Premium ar trebui să se activeze automat pe Mac.

### Restaurarea Achizițiilor pe un Dispozitiv Nou

Pentru a vă restaura achiziția pe un dispozitiv nou, utilizați **Achiziții → Restaurare Achiziții**. Veți vedea lista achizițiilor dvs. Dacă lipsește ceva, verificați dacă dispozitivul este conectat la același cont iTunes care a fost folosit pentru achiziții și că iCloud este activat.

### Achiziții

Restaurați achizițiile anterioare din acest meniu. Dacă întâmpinați erori de activare, încercați să activați opțiunea **Restaurare Achiziții la Lansarea Aplicației**.

### Actualizare Software

Atingeți **Actualizare Software** pentru a verifica dacă o versiune mai nouă de Evermusic este disponibilă. Aplicația va compara versiunea dvs. instalată cu cea mai recentă versiune din App Store și vă va informa dacă se recomandă o actualizare.

### Ce Este Nou

Acest meniu devine disponibil după lansarea unei noi versiuni. Afișează un rezumat al modificărilor și noilor funcții incluse în cea mai recentă actualizare.

## Setările Playerului Audio

Toate setările playerului audio sunt grupate aici: egalizator, redare crossfade, cache player audio, încărcare melodii și multe altele. Setările sunt organizate în sub-secțiuni logice.

### General

Această sub-secțiune conține setările generale pentru coada de redare, ieșirea audio și salvarea stării.

#### Modul de Repetare

Specifică comportamentul playerului audio când o piesă termină redarea:

- **Repetare: Toate** – face buclă tuturor pieselor din coada playerului.
- **Repetare: Unu** – repetă doar piesa curentă.
- **Repetare: Oprire** – face pauză când piesa curentă se termină.
- **Repetare: Dezactivat** – lasă coada să se redea fără a repeta.

#### Modul Aleatoriu

Redă piesele într-o ordine aleatorie. Aceasta amestecă efectiv coada și redă piesele una câte una în noua ordine. Valori disponibile: **Amestecare: Dezactivat** și **Amestecare: Activat**.

#### Motor de redare

Valori posibile: **Standard** (AVFoundation) și **Efecte sonore** (CoreAudio). În mod implicit, se folosește motorul Standard. Redarea cu estompare încrucișată, audio spațial și algoritmul de pitch audio funcționează numai cu Standard. Redarea fără pauze, efectele audio, corecția de pitch, precum și rata de eșantionare și numărul de canale ale ieșirii audio funcționează numai cu Efecte sonore. Când activați redarea cu estompare încrucișată sau redarea fără pauze, aplicația comută la motorul care o acceptă. Egalizatorul audio funcționează cu ambele motoare, dar pe iPhone și iPad cu iOS 17.0–17.6 nu poate fi utilizat împreună cu estomparea încrucișată din cauza unei probleme cunoscute a iOS: activarea uneia o dezactivează pe cealaltă.

Singurele limitări ale Efecte sonore sunt streaming-ul de internet al unor stații radio și anumite formate audio, deoarece nu suportă fiecare format audio de sistem (cum ar fi M4A și câteva altele).

#### Rata de Eșantionare a Ieșirii Audio

Setați rata de eșantionare a ieșirii audio de la 8 KHz la 384 KHz. Această opțiune este disponibilă numai când este selectat motorul de redare Efecte sonore.

#### Numărul de Canale de Ieșire Audio

Setați numărul de canale de ieșire audio — **MONO** sau **STEREO**. Această opțiune este disponibilă numai când este selectat motorul de redare Efecte sonore.

#### Algoritmul de Pitch Audio

Alegeți algoritmul folosit pentru corecția de pitch. Valorile disponibile sunt **Domeniu de timp**, **Spectral** și **Varispeed**. Util dacă ajustați viteza de redare și doriți să controlați calitatea audio rezultată.

#### Audio Spațial

Audio spațial folosește metode psihoacustice pentru a crea o experiență audio mai captivantă pe căști și aranjamente de difuzoare suportate. Valori posibile: **Dezactivat**, **Mono și Stereo**, **Multicanal**, **Mono, stereo și multicanal**.

#### Modul de Ieșire Audio

Disponibil numai pe iOS. Vă permite să activați modul mixt, astfel încât audio din această aplicație să se îmbine cu alte aplicații. Puteți găsi instrucțiuni despre cum să utilizați modul mixt [aici](/docs/howto/how-to-record-video-while-playing-music-on-iphone).

#### Salvați poziția de redare

Asigură că aplicația salvează și restaurează poziția de redare pentru melodiile din biblioteca dvs. muzicală.

#### Salvare coadă de redare

Salvează coada de redare înainte de închiderea aplicației, facilitând reluarea de unde ați rămas.

Odată ce ambele funcții sunt activate, deschideți orice folder, album, artist sau gen. Veți vedea o acțiune **Continuați redarea** în partea superioară a ecranului, împreună cu ultima melodie salvată și poziția de redare. Atingeți **Continuați redarea** pentru a restaura. Pentru a relua redarea pentru un fișier individual, atingeți pur și simplu acel fișier.

### Personalizare

Personalizați aspectul ecranului playerului audio, alegeți ce controale sunt vizibile pe player, ecranul de blocare și bara de stare, și configurați butoanele de sărire timp.

#### Stilul Ecranului Playerului Audio

Configurați poziționarea barelor de instrumente și comenzilor principale pe playerul audio.

#### Stilul de Derulare a Copertelor Albumelor

Alegeți stilul de derulare pentru copertele albumelor pe ecranul playerului audio.

#### Elemente Suplimentare

Activați elemente suplimentare pe ecranul playerului audio. **Informații despre Formatul Audio** afișează informațiile tehnice ale piesei în redare deasupra copertei; **Bara Glisantă de Volum Audio** afișează bara glisantă de ieșire audio sub comenzile de redare.

#### Acțiuni pe ecranul principal

Configurați care butoane sunt vizibile pe ecranul principal al playerului audio. Opțiunile disponibile includ Modul de Repetare și Aleatoriu, Pista următoare și Pista anterioară, Sărire Timp, Cronometru de Somn, Google Chromecast, AirPlay și Bluetooth, Egalizator Audio, Căutare, Marcaje, Viteză, Adăugare Marcaj, Adăugați la favorite, Versuri și altele.

#### Comenzi de Redare pe Ecranul de Blocare

Alegeți ce controale suplimentare sunt activate pe ecranul de blocare. Valori posibile: **Sărire Timp**, **Adăugare Marcaj** și **Adăugați la favorite**.

#### Intervale de Sărire Timp

Selectați intervalele de timp folosite de butoanele de Sărire Timp înainte și înapoi.

### Încărcarea Fișierelor

Alegeți tipul de rețea folosit pentru streaming-ul melodiilor. Opțiuni disponibile: **Wi-Fi** și **Wi-Fi și Date Mobile**.

#### Timp de Preîncărcare

Setați intervalul de buffering. Creșteți această valoare dacă aveți o conexiune la rețea slabă.

#### Folosire URL Direct

Când este activat, un URL direct este folosit pentru a încărca melodia dacă serverul o suportă. Aceasta poate accelera încărcarea melodiilor, dar poate afecta ușor stabilitatea redării.

#### Optimizare Încărcare Fișiere

Când este activat, sistemul optimizează încărcarea melodiilor pentru motorul de redare Standard, ceea ce poate îmbunătăți stabilitatea redării. Aplicația folosește tehnologia descrisă [aici](/blog/audio-streaming-and-caching-in-ios-using-avassetresourceloader-and-avplayer/).

### Egalizator Audio

Configurați egalizatorul audio. Puteți citi mai multe despre preset-uri și configurații EQ [aici](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

### Dispozitive

Conectați-vă la un dispozitiv AirPlay sau Google Chromecast (numai iOS).

### Viteză de Redare

Ajustați viteza de redare a playerului audio. Pentru un control mai precis, activați bara glisantă de precizie atingând pictograma de configurare din colțul din dreapta sus.

### Redare Crossfade

Crossfade permite melodiilor să curgă fără probleme într-un mix continuu — melodia următoare începe să se redea cu câteva secunde înainte ca cea curentă să se termine. Crossfade nu este disponibil pentru AirPlay și Google Chromecast. Pe acest ecran, alegeți cât timp melodia curentă și cea următoare se redau simultan. Estomparea încrucișată funcționează numai cu motorul de redare Standard, iar pe iOS 17.0–17.6 nu poate fi utilizată împreună cu egalizatorul audio (consultați **Motor de redare** mai sus).

### Redare Gapless

Redarea gapless asigură că melodiile se redau fără întreruperi sau tăcere între ele. Este perfectă pentru muzica clasică, înregistrările live și albumele conceptuale. Redarea fără pauze funcționează numai cu motorul de redare Efecte sonore. Activarea ei comută motorul la Efecte sonore și dezactivează estomparea încrucișată.

### Memoria Cache a Redării

Melodiile din coada playerului audio sunt descărcate automat pentru o redare fluidă. Dacă descărcați fișiere audio manual, puteți dezactiva această opțiune pentru a evita duplicatele. Puteți, de asemenea, configura dimensiunea memoriei cache a playerului audio aici. Citiți mai multe despre modul offline și memoria cache a redării aici: [Redare Muzică Offline în Evermusic și Flacbox: Descărcați și Sincronizați din Cloud în Fișiere Locale](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Cronometru de Somn

Activați un cronometru pentru a opri redarea după un timp limită specificat. Pentru un control mai precis, activați modul de precizie atingând pictograma de configurare din colțul din dreapta sus.

## Bibliotecă

Setările bibliotecii muzicale — sincronizare automată, citire metadate, încărcare coperți de albume, liste de redare, recente și preferințe — sunt aici.

### Scanare metadate

Când adăugați piese în bibliotecă, cititorul de metadate le procesează în fundal și le organizează după Artist, Album, Gen și Compozitor. Puteți ajusta cât de repede sunt citite metadatele pentru a încărca date mai rapid (cu costul mai multă baterie). Puteți, de asemenea, dezactiva complet cititorul de metadate și afișa numele fișierelor în loc de informațiile din etichete.

Cititorul de metadate actualizează doar baza de date a bibliotecii muzicale; nu alterează fișierele stocate în contul dvs. cloud sau stocarea locală. Dacă trebuie să editați metadatele fișierelor audio, folosiți editorul de etichete integrat prin acțiunea corespunzătoare din meniul de opțiuni.

Când **Scanare în fundal** este activată, cititorul continuă să lucreze în modul fundal. Dacă aplicația folosește prea multă energie în timpul redării, iOS o poate suspenda.

Dacă aveți o colecție muzicală mare, este recomandabil să efectuați sincronizarea metadatelor pe versiunea desktop a aplicației. Puteți transfera apoi biblioteca muzicală sincronizată pe iOS folosind funcția **Backup și restaurare**.

Când **Normalizare codificare metadate** este activată, aplicația normalizează automat codificarea metadatelor pentru toate melodiile. Aceasta remediază problemele unde codificarea etichetelor audio este deteriorată (de exemplu, după editarea fișierelor pe un PC Windows) și previne apariția caracterelor incorecte în informațiile piesei.

**Reîncărcare metadate** marchează fiecare fișier din biblioteca dvs. muzicală ca având metadate lipsă, ceea ce face ca cititorul de metadate să reîmprospăteze fiecare înregistrare.

**Pornire scanare metadate** declanșează cititorul de metadate manual. Progresul este afișat sub acțiune.

### Scanare a stocării în cloud

Sincronizarea automată a muzicii online adaugă piese din serviciile cloud conectate la biblioteca muzicală automat. Pentru a o activa, deschideți **Scanare a stocării în cloud** în setările bibliotecii și selectați **Foldere cloud**.

Cu această opțiune activată, aplicația scanează folderele selectate, identifică fișierele audio suportate și le adaugă în biblioteca dvs. Porniți sau opriți sincronizarea cu acțiunea **Pornire scanare** / **Oprire scanare**.

Sincronizarea online funcționează numai când aplicația este în prim-plan, deci sincronizarea unei biblioteci mari poate dura ceva timp. Pentru a accelera, mențineți aplicația deschisă, conectați-o la o sursă de alimentare și activați **Fereastră → Prevenire blocare ecran** în setări.

Alternativ, efectuați sincronizarea online pe versiunea desktop a aplicației și transferați biblioteca muzicală pe iOS folosind **Backup și restaurare**.

Puteți, de asemenea, alege cât de des rulează sincronizarea online cu **Interval de scanare**. Setarea intervalului la **Imediat** declanșează o sincronizare de fiecare dată când deschideți aplicația.

### Scanare a stocării locale

Scanați stocarea locală, inclusiv fișierele din această aplicație și fișierele de pe acest dispozitiv, pentru a adăuga fișiere media în bibliotecă.

#### Scanare foldere locale

Atingeți **Pornire scanare** pentru a scana toate folderele locale din directorul Documente al aplicației pentru fișiere audio suportate. Fișierele găsite sunt adăugate automat la biblioteca muzicală. Folosiți **Interval de scanare pentru foldere locale** pentru a alege cât de des are loc scanarea; **De fiecare dată la deschiderea aplicației** scanează la fiecare lansare. Fișierele localizate pe dispozitiv dar în afara directorului Documente al aplicației nu pot fi scanate decât dacă le conectați folderul (consultați mai jos), din cauza restricțiilor de securitate iOS/macOS.

#### Scanare foldere externe

Scanează folderele de pe dispozitiv pe care le-ați conectat la aplicație. Alegeți ce foldere conectate sunt scanate în **Foldere externe** și cât de des în **Interval de scanare pentru foldere externe**.

Folderele offline (folderele cloud pe care le-ați făcut disponibile offline) nu fac parte din acest ecran. Gestionați-le în **Gestionare fișiere → Foldere offline sincronizate** și setați cât de des sunt verificate în **Gestionare fișiere → Interval de sincronizare pentru folderele offline**.

**Important:** Este recomandabil să inițiați periodic sincronizarea muzicii offline pentru a menține biblioteca muzicală actualizată cu fișierele dvs. locale.

### Personalizare

Configurați stilul ecranului bibliotecii. Sunt disponibile două opțiuni: **Meniu simplu** și **Meniu cu taburi**. Puteți, de asemenea, activa sau dezactiva copertele albumelor pe ecranul detaliilor albumului.

### Coperți de Albume

Alegeți cum aplicația încarcă și stochează copertele albumelor.

- **Tip de rețea** — alegeți **Wi-Fi** sau **Wi-Fi și Date Mobile** pentru descărcările de coperți.
- **Încărcați coperțile albumelor pentru fișierele online** — când este activat, copertele de albume încorporate sunt încărcate pentru fișierele stocate în stocarea cloud. Aceasta poate folosi date de rețea suplimentare.
- **Căutare în Folder** — când este activat, dacă o piesă nu are copertă încorporată, aplicația caută imagini JPEG sau PNG în același folder și le folosește ca copertă de album.
- **Calitate** — selectați calitatea copertelor de albume stocate pe dispozitiv.
- **Afișați în folder** — deschideți folderul unde sunt stocate în cache copertele de albume pentru a le gestiona sau a face backup.
- **Ștergeți tot** — ștergeți copertele de albume stocate în cache pentru a elibera spațiu și a forța aplicația să le reîncarce la cerere.

### Liste de Redare

Activați opțiunea de a adăuga aceeași melodie la o listă de redare de două ori. În mod implicit, această opțiune este dezactivată.

### Recente

Gestionați lista melodiilor redate recent.

- **Ștergere Listă** — ștergeți întreaga listă de melodii redate recent.
- **Numărul de articole din listă** — setați numărul de elemente care apar în listă.
- **Exportare listă** — exportați lista de melodii redate recent ca M3U, CSV sau TXT. Instrucțiunile detaliate sunt disponibile [aici](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Favorite

Gestionați lista melodiilor dvs. preferate.

- **Editare Simultană** — când este activat, adăugarea unei melodii la preferințe o adaugă atât în biblioteca muzicală, cât și în secțiunea fișierelor simultan.
- **Ștergere Listă** — ștergeți întreaga listă de melodii preferate.
- **Exportare listă** — la fel ca Recente, exportați preferințele ca M3U, CSV sau TXT.

### Ștergeți biblioteca

Ștergeți baza de date a bibliotecii muzicale. Fișierele dvs. muzicale din stocare rămân neatinse.

## Cod de Acces

Activează ecranul de protecție prin parolă dacă doriți să protejați datele aplicației dvs.

## Manager de Fișiere

Secțiunea Manager de Fișiere controlează modul în care fișierele sunt transferate, stocate și vizualizate.

### Tip de rețea pentru transferurile de fișiere

Alegeți preferința de rețea pentru descărcarea fișierelor pe dispozitiv.

### Limită transferuri paralele de fișiere

Setați numărul de fire de descărcare paralele. Un număr mai mare accelerează descărcările, dar necesită mai multă baterie.

### Sarcini de Transfer de Fișiere

Afișează sarcinile de încărcare și descărcare actualmente active.

### Transferuri în Fundal

Permiteți descărcările în timp ce aplicația este în fundal. Dacă transferurile în fundal consumă multă energie, iOS poate suspenda aplicația.

### Salvare Fișiere Descărcate În

Alegeți directorul de descărcări implicit sau faceți aplicația să vă întrebe de fiecare dată.

### Foldere Offline Sincronizate

Gestionați sincronizarea offline pentru folderele selectate. Pentru a activa sincronizarea offline, atingeți butonul cu trei puncte de lângă un folder și selectați **Activare modul offline**. Conținutul folderului este descărcat în **Fișiere Locale → Foldere Offline**, iar fișierele noi adăugate la folderul cloud sunt descărcate automat pe dispozitiv. Pe acest ecran puteți porni manual sincronizarea folderului offline, dezvălui folderul offline în folderul său înconjurător și dezactiva modul offline pentru folder. Dezactivarea modului offline elimină toate copiile locale ale fișierelor de pe dispozitiv. Citiți mai multe despre modurile offline [aici](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Interval de sincronizare pentru folderele offline

Alegeți cât de des sunt sincronizate folderele offline. **Imediat** declanșează o sincronizare de fiecare dată când deschideți aplicația.

### Afișați toate extensiile numelor de fișiere

Afișați numele complete ale fișierelor, inclusiv extensiile, în managerul de fișiere.

### Editare Fișiere Online

Dezactivați editarea fișierelor online pentru a trece la modul doar de citire pentru serviciile cloud conectate și a preveni ștergerile accidentale. Această acțiune elimină operațiunile de editare a fișierelor din interfața de utilizator.

### La deschiderea fișierelor externe în această aplicație

Specificați cum gestionează aplicația fișierele importate din alte aplicații.

### Stocare miniaturi

Gestionați și ștergeți miniaturile de fișiere generate pentru a elibera spațiu de stocare.

### Fișiere temporare

Atingeți **Ștergeți tot** pentru a goli folderul cache al aplicației pentru a recupera spațiu de stocare.

## Editor de Etichete Audio

Configurați editorul de etichete audio integrat.

### Scalare Copertă Album

Alegeți metoda de scalare utilizată când o copertă de album este salvată în etichetele audio.

### Actualizare Fișiere Online

Când este activat, aplicația actualizează automat metadatele unui fișier pe serverul cloud după ce terminați editarea.

### Editare fișiere online

Alegeți dacă aplicația ar trebui să șteargă copia descărcată după terminarea editării unui fișier online pe un server cloud.

### Butoanele de pe ecranul principal

Alegeți care butoane sunt vizibile pe ecranul principal al editorului de etichete audio.

## Widgeturi

Activați widgeturile pentru ca aplicația să actualizeze datele widget-urilor în timpul redării. Actualizările widget-urilor necesită energie suplimentară, deci activați aceasta numai dacă utilizați efectiv widgeturi pe Ecranul Principal sau Ecranul de Blocare.

Puteți citi mai multe despre widgeturile Evermusic în [Ghidul de Navigare](/docs/guide/evermusic/evermusic-guide-navigation/).

## CarPlay

Schimbați setările CarPlay aici. Acest meniu este de asemenea disponibil în interfața CarPlay, astfel încât puteți ajusta experiența în timp ce conduceți.

### Sortare

Configurați opțiunile de sortare pentru toate ecranele CarPlay.

### Elemente pe pagină

Alegeți dacă aplicația folosește paginare pe ecranul CarPlay. Paginarea menține meniurile responsive pe dispozitivele cu memorie limitată și biblioteci mari.

### Schemă de culori

Selectați schema de culori pentru ecranul principal CarPlay.

### Afișare Imagini

Dezactivați imaginile de pe ecranul CarPlay pentru a optimiza viteza de încărcare și a reduce utilizarea memoriei pe biblioteci mari.

### Reluare la conectarea unui dispozitiv

Această opțiune se află acum în **Player audio → General**. Este dezactivată implicit: dacă redarea a fost întreruptă deoarece CarPlay, căștile sau alt dispozitiv audio s-a deconectat, aceasta nu repornește automat când dispozitivul se conectează, ceea ce evită un sunet puternic brusc. Activați-o dacă doriți ca redarea să se reia automat.

## Wi-Fi Drive

Activați Wi-Fi Drive pentru a transfera fișiere de la un computer pe dispozitiv folosind un browser web desktop. Instrucțiunile detaliate despre cum să utilizați Wi-Fi Drive sunt disponibile [aici](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## Personalizare

Personalizați interfața de utilizator conform preferințelor dvs.

### Pictograma Aplicației

Alegeți o pictogramă alternativă a aplicației pentru Ecranul Principal.

### Schema de Culori

Alegeți tema interfeței de utilizator și activați modul întunecat. Când este selectat **Automat**, aplicația urmează setările de aspect ale întregului sistem.

### Stilul de Fundal

Modificați stilul de fundal al aplicației. În prezent singura opțiune este **Copertă Album Estompată**, care folosește coperta piesei în redare ca fundal estompat al aplicației.

### Aspectul Elementelor din Listă

Ajustați modul în care elementele sunt afișate în liste. Util pe ecrane mici — puteți lăsa aplicația să ajusteze automat înălțimea rândurilor pe baza conținutului sau să afișeze pictograme mai mici în celulele listei pentru a da mai mult spațiu textului.

### Elemente pe pagină

În mod implicit, aplicația folosește paginarea pentru a accelera încărcarea conținutului. Puteți dezactiva paginarea pentru a încărca totul deodată.

### Stilul Ecranului Fișierelor Locale

Schimbați stilul de prezentare al secțiunii **Fișiere Locale**.

### Stil ecran bibliotecă

Personalizați aspectul ecranului **Bibliotecă** în **Bibliotecă → Personalizare**.

### Stilul Ecranului Playerului Audio

Configurați aspectul ecranului **Playerului Audio** în **Player audio → Personalizare**.

### Stilul Meniului Contextual

Alegeți stilul meniului contextual afișat când atingeți butonul Mai Multe Acțiuni.

## Fereastră

Configurați preferințele legate de fereastră. Pe iPad și Mac, **Fereastră nouă** deschide o fereastră suplimentară a aplicației, astfel încât să puteți lucra în mai multe vizualizări una lângă alta. Pe iPhone și iPad, acest ecran conține și **Prevenire blocare ecran** (consultați mai jos).

## Prevenire blocare ecran

Se găsește în **Fereastră** pe iPhone și iPad. Alegeți dacă ecranul ar trebui să rămână activ în timp ce utilizați aplicația. Util la scanarea bibliotecilor mari sau la lucrări prelungite de editare a etichetelor.

## Accesibilitate

Activați **Mod text** pentru a ascunde toate imaginile din interfața de utilizator. Modul Text este activat automat când VoiceOver este activ și este de asemenea util pentru configurații foarte mici sau doar text.

## Limbă

Schimbați limba aplicației și înlocuiți setarea implicită a sistemului. În prezent aplicația suportă următoarele localizări: Afrikaans, Akan, Albaneză, Amharică, Arabă, Armeană, Asameză, Aymara, Azerbaidjaneză, Bambara, Bengaleză, Bască, Bielorusă, Bosniană, Bulgară, Birmaneză, Catalană, Cebuano, Chineză Simplificată, Chineză Tradițională, Corsicană, Croată, Cehă, Daneză, Dhivehi, Dogri, Neerlandeză, Engleză, Esperanto, Estonă, Ewe, Filipineză, Finlandeză, Franceză, Galiciană, Ganda, Georgiană, Germană, Greacă, Guarani, Gujarati, Creolă Haitiană, Hausa, Hawaiiană, Ebraică, Hindi, Hmong, Maghiară, Islandeză, Igbo, Iloko, Indoneziană, Irlandeză, Italiană, Japoneză, Javaneză, Kannada, Kazahă, Khmeră, Kinyarwanda, Coreeană, Krio, Kurdă, Kurdă Sorani, Kârgâză, Laoțiană, Latină, Letonă, Lingala, Lituaniană, Luxemburgheză, Macedoneană, Maithili, Malgașă, Malaeziană, Malayalam, Malteză, Māori, Marathi, Mizo, Mongolă, Nepaleză, Sotho de Nord, Norvegiană Bokmål, Nyanja, Odia, Oromo, Pașto, Persană, Polonă, Portugheză, Punjabi, Română, Rusă, Samoană, Sanscrită, Gaelică Scoțiană, Sârbă, Shona, Sindhi, Sinhaleză, Slovacă, Slovenă, Somaleză, Sotho de Sud, Spaniolă, Sundaneză, Swahili, Suedeză, Tadjică, Tamilă, Tătară, Telugu, Thailandeză, Tsonga, Turcă, Turkmenă, Ucraineană, Urdu, Uigură, Uzbecă, Vietnameză, Galeză, Xhosa, Idiș, Yoruba, Zulu.

## Backup și restaurare

Faceți backup pentru toate datele aplicației dvs. sau migrați-le pe alt dispozitiv. Puteți alege ce să includeți:

- **Bază de date** — toate piesele și listele de redare din biblioteca dvs. muzicală. Piesele offline nu sunt incluse pentru a menține dimensiunea backup-ului gestionabilă.
- **Coperți de Albume** — toate copertele de albume stocate în cache.
- **Setări** — toate setările aplicației dvs.

Atingeți **Backup Date Aplicație** pentru a porni operațiunea de backup. Datele aplicației sunt scrise într-un singur fișier pe care îl puteți folosi ulterior pentru a restaura starea aplicației pe un dispozitiv nou sau după reinstalarea aplicației.

Pentru a restaura datele aplicației pe un dispozitiv nou, mutați fișierul de backup pe noul dispozitiv folosind un serviciu cloud conectat sau iCloud și deschideți-l pe noul dispozitiv.

Avem un ghid detaliat pas cu pas aici: [Cum să Transferați Biblioteca Muzicală între Dispozitive în Evermusic: Ghid Pas cu Pas](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide).

## Ghid de utilizare

Deschideți ghidul aplicației pentru asistență și îndrumare privind utilizarea eficientă a aplicației.

## Întrebări Frecvente

Găsiți răspunsuri la întrebări comune în secțiunea FAQ.

## Trimiteți Feedback

Aveți feedback sau aveți nevoie de asistență? Trimiteți feedback-ul dvs. echipei noastre de suport direct din aplicație.

## Partajați Această Aplicație

Partajați aplicația cu prietenii dvs. pentru a ajuta la răspândirea veștii.

## Obțineți mai multe aplicații

Explorați alte aplicații de la Everappz.

## Termeni și Condiții

Prezintă termenii și condițiile pentru utilizarea aplicației. Vă rugăm să o citiți înainte de a utiliza aplicația.

## Politica de Confidențialitate

Vizitați pagina politicii de confidențialitate pentru a înțelege practicile noastre de gestionare a datelor. Vă rugăm să o citiți înainte de a utiliza aplicația.

## Analize și Colectare de Date

Verificați ce servicii sunt activate pentru analize și colectare de date și dezactivați orice nu doriți.

În **Evermusic Free (pictogramă albastră)**, analizele și diagnosticele sunt activate implicit pentru a ne ajuta să îmbunătățim aplicația — le puteți dezactiva oricând aici. **Evermusic Pro (pictogramă roșie) nu include niciun fel de analize sau diagnostice** — secțiunea este goală (sau ascunsă) deoarece nu se colectează nimic și nu există opțiune de activare.

## Note Legale

Conține informații despre fiecare bibliotecă utilizată în aplicație împreună cu numărul de versiune al aplicației și informațiile de compilație.
