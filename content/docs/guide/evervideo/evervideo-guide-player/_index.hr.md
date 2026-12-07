---
title: "Medijski player"
date: 2020-02-01
lastmod: 2026-06-01
description: "Naučite kako koristiti medijski player Evervideo na iPhone, iPad i Mac. Slika u slici, hardverski ubrzano H.264 / HEVC dekodiranje, audio i video ekvalizatori, ugrađeni i vanjski titlovi, odabir audio i video zapisa, skaliranje i rotacija videa, brzina reprodukcije, tajmer za spavanje, AirPlay 2, Google Chromecast, RTSP streamovi i kompaktni uvijek vidljivi player."
keywords: [
  "vodič za player Evervideo", "postavke video playera", "ekvalizator Evervideo",
  "Picture-in-Picture iPhone", "PiP video iPad", "PiP video Mac",
  "AirPlay 2 video", "Google Chromecast video",
  "titlovi videa iPhone", "vanjski SRT titlovi",
  "player titlova ASS SSA", "libass iOS",
  "dvostruki titlovi učenje jezika",
  "video ekvalizator svjetlina kontrast", "audio ekvalizator video player",
  "zaključavanje rotacije video playera", "način skaliranja videa iOS",
  "hardverski H.264 dekoder iPhone", "hardverski HEVC dekoder iPad",
  "brzina reprodukcije videa", "FFmpeg video player iOS",
  "RTSP iPhone player", "kompaktni video player",
  "VR 360 video player iPhone"
]
tags: ["vodič", "evervideo", "player", "PiP", "titlovi", "video ekvalizator"]
readingTime: 14
---


Medijski player je glavni zaslon aplikacije gdje upravljate reprodukcijom i većinom Evervideo značajki. Reproducira i video i audio datoteke i izgrađen je na prilagođenom FFmpeg-baziranom playeru s hardverski ubrzanim H.264 i HEVC dekodiranjem koji obavlja teški posao. Istražimo kako ga koristiti.

## Pristup medijskom playeru

Do playera na cijelom zaslonu možete doći s kompaktne trake playera. Na iPhoneu, kompaktni player se nalazi na vrhu glavnog zaslona. Na iPadu i Macu, nalazi se na lijevoj strani (ili na vrhu glavnog panela). Za skupljanje playera na cijelom zaslonu natrag u kompaktni prikaz, dodirnite gumb za zatvaranje u donjem desnom kutu ili povucite prema dolje. Za potpuno skrivanje kompaktnog playera, dodirnite i povucite prema dolje još jednom.

Kompaktni player ostaje vidljiv dok pregledavate svoju biblioteku, upravitelj datoteka ili postavke, tako da nikada ne gubite video dok tražite sljedeći.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo medijski player na cijelom zaslonu" image="/docs/guide/evervideo/img/evervideo-media-player-fullscreen.webp" >}}
{{< /cards >}}

## Podržani video i audio formati

Evervideo reproducira gotovo svaki moderni kontejner i kodek kroz ugrađeni FFmpeg motor, s hardverski ubrzanim H.264 i HEVC dekodiranjem na podržanim uređajima.

- **Video kontejneri:** MP4, M4V, MKV, MOV, AVI, FLV, WMV, ASF, WebM, TS, M2TS, MTS, MPG, MPEG, OGV, 3GP, 3G2, F4V, RM, RMVB, VOB, DAT — i mnogi drugi.
- **Video kodeci:** H.264 (AVC), H.265 (HEVC), VP9, VP8, AV1, MPEG-2, MPEG-4, MJPEG, ProRes, Theora, WMV — plus gotovo svaki drugi kodek koji FFmpeg podržava.
- **Audio kodeci:** AAC, MP3, FLAC, ALAC, OGG / Vorbis, OPUS, AC-3, EAC-3, DTS, AMR, WMA, APE, TTA, MPC, WV — i mnogi drugi.
- **Formati titlova:** SRT, VTT (WebVTT), ASS / SSA i ugrađene tekstualne ili slikovne staze titlova.
- **Streaming protokoli:** HTTP / HTTPS, HLS (m3u8), RTSP (IP kamere i IPTV), i direktni streaming datoteka putem SMB / WebDAV / FTP / SFTP / NFS / DLNA.

To pokriva gotovo svaku video datoteku s kojom ćete se vjerojatno susresti — uključujući MKV rip-ove, sigurnosno-kamera RTSP streamove i AV1 webm web preuzimanja.

## Kontrole reprodukcije

Na dnu zaslona playera vidjet ćete gumbe za Reprodukciju, Pauzu, Sljedeće i Prethodno. Postoje i opcionalni gumbi poput Preskakanje naprijed i Preskakanje unatrag (zadano 10 sekundi) koje možete omogućiti u postavkama aplikacije. Držite gumbe Sljedeće / Prethodno za brzo premotavanje naprijed ili unatrag. Povucite klizač reprodukcije za skok na bilo koji položaj.

## Ponavljanje i nasumično

Dodirnite gumb za ponavljanje za cikliranje kroz načine ponavljanja:

- **Ponoviti: Sve** — petlja svakog videozapisa u redu.
- **Ponoviti: Jedan** — ponavlja samo trenutni videozapis.
- **Ponoviti: Zaustaviti** — reprodukcija se zaustavlja kada red završi.
- **Ponoviti: Deaktivirano** — nijedan videozapis u redu se ne ponavlja.

Koristite gumb **Nasumično** za nasumičan redoslijed videozapisa u redu.

## Slika u slici (PiP)

Na iPhoneu i iPadu, Evervideo u potpunosti podržava način Slika u slici (PiP). Dodirnite PiP ikonu na zaslonu playera ili jednostavno stavite Evervideo u pozadinu — videozapis nastavlja se reproducirati u plutajućem prozoru iznad svake druge aplikacije. Povucite plutajući prozor u bilo koji kut; prikvačite za promjenu veličine; dodirnite jednom za prikaz osnovnih kontrola reprodukcije / pauze / preskakanja; dodirnite mali gumb za proširenje za povratak u puni Evervideo.

PiP radi sa svakim video formatom koji Evervideo reproducira, uključujući datoteke koje se streamaju s clouda i RTSP streamove. PiP nastavlja raditi i dok je telefon zaključan (ovisno o postavci automatskog zaključavanja).

## Kompaktni player

Kompaktni player je stalni mini player koji ostaje vidljiv na vrhu svakog zaslona u aplikaciji dok pregledavate biblioteku, upravitelj datoteka ili postavke. Dodirnite ga za proširenje u player na cijelom zaslonu; povucite prema dolje da ga skupite opet.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Postavke videa Evervideo iz prikaza kompaktnog playera na glavnom zaslonu" image="/docs/guide/evervideo/img/evervideo-video-settings-from-compact-player-view-on-the-main-screen.webp" >}}
{{< /cards >}}

## AirPlay 2

Za AirPlay, dodirnite gumb AirPlay na playeru. Evervideo podržava AirPlay 2, tako da možete streamati video na Apple TV, HomePod ili bilo koji AirPlay 2-kompatibilni zvučnik ili pametni TV. Na postavljanju s više AirPlay uređaja, možete usmjeriti audio na više prijemnika istovremeno.

## Google Chromecast

Za korisnike Google Casta, ikona Cast pojavljuje se na playeru. Dodirnite je za odabir uređaja i početak castanja. Pobrinite se da su telefon i Cast prijemnik na istoj Wi-Fi mreži. Chromecast hardver ne podržava sve kodece — neke datoteke možda trebaju transkodiranje.

## RTSP live streamovi

Evervideo može reproducirati RTSP izvore izravno — IP kamere, kamere na zvoncu, IPTV streamove, emitiranja i bilo koji `rtsp://` URL. Dodajte stream kao RTSP vezu u Datoteke → Online veze → Dodaj vezu, zatim ga dodirnite za početak gledanja. RTSP streamovi rade u načinu Slika u slici, kompaktnom playeru i castaju se putem AirPlay 2 i Chromecast kao i obični video.

## Odabir audio zapisa

Za videozapise s više audio zapisa (komentar, alternativni jezični sinkroni prijevodi, režiserske staze), dodirnite gumb Postavke zvuka i videa na playeru, otvorite karticu Audio i odaberite Audio zapis — zatim odaberite zapis koji želite. Bitno za strane filmove, BDMV / MKV datoteke s više sinkronih prijevoda i obrazovni sadržaj s komentarskim stazama.

## Odabir video zapisa

Neke video datoteke uključuju više video streamova (multi-kut Blu-ray, alternativni rezovi). Odaberite Video zapis u Postavke zvuka i videa → Video za prebacivanje između njih tijekom reprodukcije.

## Titlovi — unutarnji i vanjski

Evervideo vam daje fino zrnatstu kontrolu nad titlovima:

- **Zapis titlova** — odaberite iz staza ugrađenih u datoteku.
- **Datoteka titlova** — učitajte `.srt`, `.vtt`, `.ass` ili `.ssa` datoteke s uređaja, iCloud Drive ili bilo koje connected cloud usluge.
- **Libass renderiranje** — napredno ASS / SSA stiliziranje (fontovi, boje, pozicije, karaoke efekti) ispravno se prikazuje zahvaljujući ugrađenom libass.
- **Veličina fonta titlova** — odaberite veličinu fonta za prikaz titlova.

Sve ovo možete konfigurirati u Postavke → Multimedijski reproduktor → Titlovi prije reprodukcije ili koristiti Postavke zvuka i videa → Titlovi s playera za promjenu u hodu.

## Ekvilizator zvuka

Evervideo uključuje potpuni audio ekvalizator za ugađanje video zvučnih zapisa za slušalice, zvučnike ili hi-fi postavljanje. Dodirnite ikonu ekvalizatora na prikazu glasnoće (ili Postavke zvuka i videa → Audio → Ekvilizator zvuka), uključite ekvalizator s preklopnikom u gornjem desnom kutu i odaberite predodređenu postavku ili povucite klizače pojasa za izgradnju vlastite. Prilagođene predodređene postavke mogu se izvesti i uvesti za dijeljenje između uređaja ili sigurnosno kopiranje.

## Video ekvalizator

Za ugađanje slike, Evervideo pruža namjenski video ekvalizator — podesite svjetlinu, kontrast, zasićenost i nijansu u stvarnom vremenu tijekom reprodukcije. Kao i audio ekvalizator, prilagođene video predodređene postavke mogu se izvesti i uvesti za dijeljenje ili sigurnosno kopiranje. Koristite ga za osvjetljavanje tamne scene na sunčan dan, povećanje zasićenosti na izblijedjelom sadržaju ili zagrijavanje hladnog kolor baca.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo video ekvalizator" image="/docs/guide/evervideo/img/evervideo-video-equalizer.webp" >}}
{{< /cards >}}

## Način skaliranja videa

Odaberite kako video ispunjava zaslon:

- **Prilagoditi zaslonu** — čuvajte originalni omjer stranica; crne trake prema potrebi.
- **Ispuniti zaslon** — ispunite cijeli zaslon, opisujući video ako je potrebno.
- **Rastegnuti za popunjavanje** — rastegnite video za ispunjavanje zaslona, iskrivljujući ako je potrebno.
- **Izvornik** — zadržite nativnu rezoluciju na 1:1.

## Rotacija videa

Za videozapise snimljene u krivoj orijentaciji, odaberite **Postavke zvuka i videa → Video → Način rotacije videa** i odaberite **0°**, **90°**, **180°** ili **270°** za rotaciju slike bez napuštanja playera.

## Hardversko dekodiranje (H.264 i HEVC)

Evervideo na podržanim uređajima dekodira H.264 i HEVC hardverski, a za sve ostalo koristi softversko FFmpeg dekodiranje. Hardversko dekodiranje je brže, koristi manje baterije i radi hladnije. Ne postoji postavka za prebacivanje — Evervideo automatski odabire dekoder na temelju datoteke i uređaja.

## VR 360° viewport

Za gledanje 360° sfernih videozapisa otvorite **Postavke zvuka i videa → Video → Način prikaza videa** na playeru i odaberite **VR način** — okretanje uređaja mijenja kut gledanja. Odaberite **Način VR Box** za podijeljeni zaslon za VR naočale ili **Standardni način** za povratak na uobičajeni ravni prikaz. Ista je opcija dostupna u **Postavke → Multimedijski reproduktor → Video**.

## Brzina reprodukcije

Dodirnite kontrolu brzine na alatnoj traci playera za promjenu brzine reprodukcije — usporite za analizu (0.25× ili 0.5×) ili ubrzajte za vodiče i predavanja (1.25×, 1.5×, 2× i do 3×). Dodirnite ikonu konfiguracije u gornjem desnom kutu zaslona brzine za prebacivanje na precizni način s finijim podešavanjima. Dostupna je i korekcija visine tona po stazi.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Brzina reprodukcije Evervideo na glavnoj alatnoj traci" image="/docs/guide/evervideo/img/evervideo-media-player-playback-speed-on-main-toolbar.webp" >}}
{{< /cards >}}

## Red playera

Za prikaz reda playera, dodirnite gumb reda na playeru. Svaki videozapis u redu ima više radnji — dodirnite tri točkice za prikaz. Za preuređivanje videozapisa u redu, koristite indikator za preuređivanje pored naslova i povucite ga na novu poziciju.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Red reprodukcije Evervideo" image="/docs/guide/evervideo/img/evervideo-playback-queue.webp" >}}
{{< /cards >}}

## Tajmer za spavanje

Otvorite Postavke → Multimedijski reproduktor → Timer za spavanje, uključite ga i odaberite koliko dugo želite da reprodukcija traje prije automatskog zaustavljanja. Gumb Tajmer za spavanje možete dodati i izravno na glavni zaslon playera putem Postavke → Multimedijski reproduktor → Personalizacija → Radnje na glavnom zaslonu.

## Oznake playera

Spremite svoje mjesto u dugim videozapisima — predavanja, audioknjige na videu, vodiči, sat dugih YouTube preuzimanja — dodirivanjem Dodaj oznaku iz izbornika Više radnji. Oznake se pojavljuju na popisu Više radnji → Oznake videa i ostaju između sesija.

## Izbornik Više radnji

Dodirnite gumb **Više radnji "..."** na playeru za pristup dodatnim funkcijama.

- **Nastaviti reprodukciju** — nastavite red od zadnjeg mjesta.
- **Pretražiti** — pronađite određeni videozapis u redu.
- **Oznake** — pregledajte i skočite na oznake.
- **Brzina** — podesite brzinu reprodukcije.
- **Nedavno** — nedavno reproducirani videozapisi.
- **Favoriti** — omiljeni videozapisi.
- **Ekvilizator zvuka** — aktivirajte audio ekvalizator.
- **Postavke zvuka i videa** — gumb na glavnom zaslonu playera prema zadanim postavkama (premješta se u Više radnji ako ga uklonite s glavnog zaslona). Njegove kartice **Video**, **Audio**, **Titlovi**, **Uređaji** i **Općenito** sadrže video ekvalizator, odabir audio / video zapisa i zapisa titlova, datoteku titlova i veličinu fonta, način rotacije videa i način skaliranja videa.
- **Aktivirati sliku u slici** — uđite u PiP način.
- **AirPlay** / **Chromecast** — pošaljite na uređaj.
- **Timer za spavanje** — postavite tajmer za zaustavljanje reprodukcije.
- **Spremi red kao popis za reproduciju** — spremite trenutni red kao novi popis za reproduciju.
- **Izbriši red** — očistite red i zaustavite reprodukciju.
- **Postavke** — skočite izravno na postavke playera.
- **Pomoć** — otvorite smjernice.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Zaslon Više radnji playera Evervideo" image="/docs/guide/evervideo/img/evervideo-media-player-more-actions.webp" >}}
{{< /cards >}}

## Postavke playera

Potpuno stablo postavki playera dokumentirano je u [vodiču za postavke](/docs/guide/evervideo/evervideo-guide-settings/). Najkorišteniji odjeljci:

- **Općenito** — Ponoviti, Nasumično, Učitavanje datoteke, Spremiti poziciju reprodukcije, Spremiti red za reprodukciju.
- **Video** — Video zapis, video ekvilizator, način skaliranja videa, način rotacije videa, način prikaza videa, preferirane sličice u sekundi.
- **Audio** — Ekvilizator zvuka, brzina uzorkovanja, kanali, trajanje IO buffera, mješoviti način.
- **Titlovi** — Zapis titlova, datoteka titlova, veličina fonta titlova.
- **Uređaji** (iOS) — AirPlay / Chromecast.
- **Personalizacija** — Stil zaslona multimedijskog reproduktora (Stil poravnat na vrh / Centrirani stil / Stil poravnat na dno / Minimalistički stil), radnje na glavnom zaslonu, kontrole reprodukcije na zaključanom zaslonu, preskočiti vrijeme unaprijed / unatrag.
- **Predmemorija reprodukcije** — predmemorija diska za glatki streaming.
- **Timer za spavanje** — automatsko zaustavljanje.

## Pristupačnost

Evervideo je u potpunosti dostupan s VoiceOver. Svaka komponenta ima dobro dizajniranu oznaku i opis. Kada je VoiceOver aktivan, aplikacija prelazi u Tekstualni način tako da se prikazuju samo smisleni elementi — poboljšavajući brzinu navigacije i jasnoću. Možete aktivirati i Tekstualni način u Postavke → Pristupačnost → Tekstualni način.

### Podešavanje klizača s VoiceOver

1. **Odaberite klizač** — povucite lijevo ili desno dok VoiceOver ne objavi.
2. **Podesite vrijednost** — dvaput dodirnite i zadržite klizač, zatim povucite gore ili dolje za brzu promjenu vrijednosti. VoiceOver objavljuje novu vrijednost kako idete.

Ostale komponente rade kako se očekuje, koristeći VoiceOver obrasce koje pruža sustav.
