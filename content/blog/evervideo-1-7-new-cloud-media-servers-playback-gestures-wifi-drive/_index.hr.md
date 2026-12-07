---
title: "Evervideo 1.7: novi Plex, Jellyfin, streaming u oblaku, geste reprodukcije"
date: 2026-05-18
description: "Evervideo 1.7 dodaje više od 10 novih veza — Plex, Jellyfin, Emby, Subsonic, Navidrome, Internxt, Proton Drive, QNAP, Nextcloud, Amazon S3, FTP, SFTP, NFS — uz nove geste reprodukcije (dvostruki dodir za premotavanje, držanje za 2x brzinu), osvježeni Wi-Fi Drive sa skupnim učitavanjem i nadogradnjom Liquid Glass sučelja za iPhone, iPad i Mac."
keywords: ["Evervideo 1.7", "ažuriranje Evervideo", "HD video player iPhone", "Plex video player iOS", "Jellyfin iPhone video", "Emby video player iOS", "Subsonic video iOS", "Navidrome video iOS", "Internxt streaming videa", "Proton Drive video player", "QNAP video player iPhone", "Nextcloud video player iOS", "Amazon S3 streaming videa", "SFTP video player iPhone", "FTP video player iOS", "NFS streaming videa iPhone", "streaming videa s NAS-a iPhone", "MKV player iPhone", "geste video playera iOS", "dvostruki dodir za premotavanje videa", "Wi-Fi Drive prijenos videa iPhone", "dizajn Liquid Glass", "cloud video player iOS 2026", "streaming filmova iz oblaka iPhone"]
tags: ["Evervideo", "Evervideo 1.7", "Plex", "Jellyfin", "Emby", "Subsonic", "Navidrome", "Internxt", "Proton Drive", "QNAP", "Nextcloud", "Amazon S3", "SFTP", "FTP", "NFS", "Wi-Fi Drive", "Geste reprodukcije", "Liquid Glass", "Što je novo"]
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

**Ukratko:** [Evervideo 1.7](/products/evervideo) je veliko ažuriranje HD video playera za iPhone, iPad i Mac. Ova verzija dodaje više od 10 novih veza s oblakom, NAS-om i medijskim poslužiteljima — **Internxt**, **Proton Drive**, **QNAP**, **Nextcloud**, **Amazon S3**, plus najpopularnije medijske poslužitelje **Plex**, **Subsonic**, **Navidrome**, **Jellyfin** i **Emby**, te tri mrežna protokola: **FTP**, **SFTP** i **NFS**. Nove **geste reprodukcije** omogućuju vam dvostruki dodir za skok naprijed ili natrag, dodir i držanje za rad na 2x, i jedan dodir za prebacivanje kontrola — sve bez izlaska iz cijelog zaslona. Wi-Fi Drive dobiva osvježeno sučelje s načinom odabira i pametnijim redom učitavanja. Cijela aplikacija prilagođena je novom Appleovom dizajnu **Liquid Glass**.

---

## Pozdrav svima!

Veliko ažuriranje Evervidea je tu. Ovo je jedno od najvećih izdanja koja smo isporučili: **više od 10 novih veza s oblakom, poslužiteljima i mrežom**, potpuno nove **geste reprodukcije** za bržu kontrolu u cijelom zaslonu, osvježeno iskustvo **Wi-Fi Drivea** i sučelje prilagođeno za **Liquid Glass** na iPhoneu, iPadu i Macu.

[Preuzmite Evervideo 1.7 s App Storea](https://apps.apple.com/app/evervideo-hd-video-player/id6602897336) ili ažurirajte sa svoje trenutne verzije. Korisnici Maca mogu preuzeti [verziju za stolna računala ovdje](https://apps.apple.com/app/evervideo/id6743504109).

## Više od 10 novih veza s oblakom, NAS-om i medijskim poslužiteljima

Evervideo 1.7 proširuje ono što se računa kao vaša «video biblioteka». Ako vaši filmovi, serije ili snimke žive na oblaku kojem vjerujete, na NAS-u kod kuće ili na samohostiranom medijskom poslužitelju, Evervideo sada može streamati izravno od njih — bez preuzimanja, bez konverzija, bez ponovnog kodiranja.

### Pohrana u oblaku usmjerena na privatnost: Internxt i Proton Drive

Ako vam je važna end-to-end enkripcija i pohrana s nultim znanjem, dva najuglednija imena u oblacima usmjerenima na privatnost sada su izvorna u Evervideu:

- **Internxt** — španjolski cloud otvorenog koda, post-kvantno enkriptiran i u skladu s GDPR-om. Dostupna besplatna razina.
- **Proton Drive** — end-to-end enkriptirana pohrana od tvoraca Proton Maila i Proton VPN-a, sa sjedištem u Švicarskoj. Dostupna besplatna razina, plaćeni planovi za veće biblioteke.

Povežite se jednom i vaši se videozapisi streamaju kroz enkriptirani tunel — Evervideo nikad ne vidi vaše podatke u čistom obliku, kao ni poslužitelj davatelja usluge.

### Samohostirana pohrana: QNAP, Nextcloud, Amazon S3

Za korisnike koji vode vlastitu infrastrukturu:

- **QNAP** — izravna API veza s QNAP NAS uređajima za brzu, pouzdanu reprodukciju videa preko lokalnog Wi-Fi-ja ili udaljenog pristupa. Streamajte 4K MKV datoteke izravno bez ponovnog kodiranja.
- **Nextcloud** — povežite se s bilo kojom Nextcloud instancom, samohostiranom ili upravljanom. Sjajno ako ste već migrirali s Google Drivea ili Dropboxa iz razloga privatnosti.
- **Amazon S3** — usmjerite Evervideo na bilo koji S3 bucket (ili pohranu kompatibilnu s S3 poput Backblaze B2, Wasabi, MinIO, Cloudflare R2) i streamajte svoju kolekciju izravno.

### <a id="media-servers"></a>Medijski poslužitelji: Plex, Subsonic, Navidrome, Jellyfin, Emby

Ovo je velika stvar za fanove samohostiranog videa. Evervideo 1.7 pretvara vaš iPhone, iPad ili Mac u prvoklasnog klijenta za najpopularnije open source i freemium medijske poslužitelje:

- **Plex** — Plex Media Server je **besplatan** za preuzimanje i pokretanje, uz opcionalnu **Plex Pass** pretplatu za značajke poput mobilne sinkronizacije, hardverskog transkodiranja i televizije uživo. Evervideo radi i s besplatnim i s Plex Pass bibliotekama — streamajte cijelu svoju zbirku filmova i TV serija.
- **Subsonic** — originalni samohostirani streaming poslužitelj. Službeni Subsonic poslužitelj je **plaćen** (1 $/mjesec nakon 30-dnevne probne verzije), a Evervideo također govori Subsonic API s kompatibilnim video poslužiteljima.
- **Navidrome** — moderan, lagan, **potpuno besplatan i open source** poslužitelj. Implementira Subsonic API. Radi na Raspberry Piju, NAS-u ili bilo kojoj Linux mašini.
- **Jellyfin** — **potpuno besplatan i open source** medijski poslužitelj (zajednička inačica Embyja). Rukuje filmovima, serijama, glazbom, knjigama i kućnim videom. Bez računa, bez telemetrije, bez pretplate. Prvi izbor za korisnike koji žele samohostirani streaming bez komercijalnih obaveza.
- **Emby** — **freemium** medijski poslužitelj. Osnovni poslužitelj je besplatan; **Emby Premiere** je jednokratna ili godišnja kupnja koja otključava mobilne aplikacije, offline sinkronizaciju, Cinema Mode i još više. Evervideo se povezuje s besplatnim i Premiere bibliotekama.

Bez obzira koji poslužitelj koristite, Evervideo streama cijelu vašu biblioteku — filmove, serije, kućne videozapise i ugrađene titlove — s video ekvalizatorom, podrškom za 360°, način Slika u slici, AirPlayem i Chromecastom.

### Novi mrežni protokoli: FTP, SFTP, NFS

Za korisnike s prilagođenim poslužiteljima, homelabovima ili generičkim NAS uređajima koji ne dolaze s uglađenom mobilnom aplikacijom, Evervideo 1.7 dodaje tri klasična protokola:

- **SFTP (SSH File Transfer Protocol)** — pravi odgovor za **siguran udaljeni streaming videa s vlastitog poslužitelja**. SFTP radi povrh SSH-a, pa je cijeli prijenos (autentifikacija i video podaci) enkriptiran. Ako imate VPS, namjenski poslužitelj ili Linux računalo kod kuće s SSH pristupom, možete ondje smjestiti mapu s videozapisima i streamati preko javnog interneta bez izlaganja ičega drugog. Podržava autentifikaciju lozinkom i ključem.
- **FTP** — dugogodišnji standard prijenosa datoteka. Korisno ako vaš **kućni NAS** (stariji Synology, ASUS, D-Link, TerraMaster ili generički uređaji) izlaže FTP poslužitelj, ali nema izvornu API integraciju. Najbolje koristiti unutar lokalne mreže.
- **NFS (mrežni datotečni sustav)** — de facto protokol dijeljenja na Linuxu i većini NAS uređaja. NFS dijeljenja česta su na homelabovima i u malim poslovnim mrežama; Evervideo ih sada montira i streama 4K i HD video s niskim opterećenjem.

> **Savjet:** SFTP je protokol koji želite za streaming preko otvorenog interneta. FTP i NFS najbolje koristiti unutar lokalne mreže — ne izlažite ih javnom internetu osim ako ih ne umotate u VPN.

## Nove geste reprodukcije

Gledanje videozapisa u cijelom zaslonu trebalo bi biti bez napora. Evervideo 1.7 uvodi čist skup gesti dodirom koje vam omogućuju upravljanje reprodukcijom bez prikazivanja kontrola na zaslonu — savršeno za filmove, predavanja ili bilo što što želite gledati bez prekida.

### Dvostruki dodir — skok naprijed ili natrag

Dvaput dodirnite **desnu stranu** zaslona za **skok naprijed** za konfigurabilan broj sekundi. Dvaput dodirnite **lijevu stranu** za **skok natrag**. Interval (zadano: 10 sekundi) možete promijeniti u **Postavke → Multimedijski reproduktor → Personalizacija** pod **Preskočiti vrijeme unaprijed** i **Preskočiti vrijeme unatrag** — odaberite bilo što između 5 sekundi (za fino traženje) i 60 sekundi (za preskakanje uvodnih špica).

Ovo je gesta koju će korisnici YouTubea i Netflixa odmah prepoznati, a sada je izvorna u Evervideu za bilo koji video, na bilo kojem izvoru.

### Dodir i držanje — privremena brzina 2x

Pritisnite i držite bilo gdje na zaslonu da **privremeno ubrzate reprodukciju na 2x**. Pustite za povratak na normalnu brzinu. Savršeno za:

- Preskakanje sporih scena bez obvezivanja na trajnu promjenu brzine.
- Brzo pregledavanje predavanja, vodiča ili podcasta kako biste pronašli relevantni dio.
- Uzorkovanje filmova prije nego što se obvežete na cjelovitu verziju.

Gesta držanja ne mijenja vašu spremljenu brzinu reprodukcije — pustite i vratili ste se ondje gdje ste stali.

### Jedan dodir — prikaži / sakrij kontrole

Jedan dodir na zaslonu prebacuje kontrole reprodukcije (reprodukcija, pauza, traka traženja, titlovi, ekvalizator). Dodirnite jednom da ih prikažete, dodirnite ponovno da ih sakrijete. U kombinaciji s dvostrukim dodirom i držanjem, to znači da možete provesti gotovo cijeli film u čistom načinu cijelog zaslona, a ipak tražiti, pauzirati i brzo skenirati kad god vam treba.

## Wi-Fi Drive: novo sučelje i brže prijenose

[**Wi-Fi Drive**](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive/) je ugrađena značajka Evervidea za **bežično prebacivanje videozapisa s računala na iPhone ili iPad — bez iTunesa, bez kabela, bez računa za oblak**. Oba uređaja moraju biti na istoj Wi-Fi mreži. Pokrenete poslužitelj u iOS aplikaciji i tada:

- Otvorite URL u bilo kojem stolnom pregledniku (Safari, Chrome, Firefox, Edge), povučete video datoteke u stranicu i one se izravno prenose na uređaj, ili
- Montirate uređaj kao mrežno dijeljenje preko **Mac Findera** («Connect to Server…») ili **Windows File Explorera** (Map Network Drive) koristeći WebDAV.

To je najbrži način premještanja velike lokalne video kolekcije na vaš telefon ili tablet bez ikakve usluge treće strane. Pogledajte [vodič korak po korak ovdje](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive/).

U Evervideu 1.7, Wi-Fi Drive dobiva:

- **Preuređeno korisničko sučelje** — čišće, lakše čitljivo na prvi pogled i ažurirano za Liquid Glass.
- **Novi način odabira za skupne radnje** — odaberite više datoteka ili mapa i izvedite skupne operacije (brisanje, premještanje, kopiranje).
- **Poboljšan red učitavanja datoteka** — bolja povratna informacija o napretku i otpornost na smetnje u mreži pa nestabilna Wi-Fi veza više ne uništava prijenos od 30 GB.
- **Bolji opći učinak prijenosa** — mjerljivo brže učitavanje za velike biblioteke, posebno za 4K MKV datoteke i kolekcije filmova.

## Ostala poboljšanja

### Ažuriranja dizajna Liquid Glass

Sučelje Evervidea 1.7 ažurirano je za novi Appleov materijal **Liquid Glass** kroz cijelu aplikaciju — prozirne površine, glađe animacije i pročišćene kontrole koje se prirodno uklapaju u iOS 26, iPadOS 26 i macOS 26. Now Playing, preglednik datoteka i zasloni postavki svi su preuređeni kako bi odgovarali novoj estetici sustava.

### Ažurirane biblioteke veza

Osvježili smo interne biblioteke kojima Evervideo komunicira s **WebDAV-om**, **SMB-om**, **DLNA-om**, **Dropboxom**, **Google Driveom**, **OneDriveom**, **iCloud Driveom**, **MEGA-om** i drugim uslugama. Rezultat: manje neuspjelih spajanja u rubnim slučajevima, bolja podrška za novije verzije poslužitelja i veća pouzdanost prilikom streaminga videa na sporijim ili geografski udaljenim vezama.

### Ispravci grešaka u reprodukciji

- Riješeni problemi reprodukcije na nekim samohostiranim poslužiteljima gdje su se streamovi zaustavljali nakon traženja na velikim MKV datotekama.
- Bolje ponašanje pri nastavku kada mreža na trenutak padne tijekom reprodukcije.
- Glađa sinkronizacija titlova na dugotrajnom sadržaju.

### Ispravci lokalizacije

Ispravci prijevoda u više jezika na temelju izravnih povratnih informacija korisnika. Bolje uklapanje teksta na manjim gumbima i dužim europskim jezicima (njemački, nizozemski, francuski).

### Manja poboljšanja inspirirana vašim povratnim informacijama

Mnogo manjih poboljšanja na temelju recenzija na App Storeu i e-poruka na support@everappz.com. Čitamo svaku poruku.

## Zašto je ovo ažuriranje važno

Evervideo 1.7 izgrađen je oko tri ideje:

1. **Vaši videozapisi, gdje god ih držali.** Bilo da vaša biblioteka živi na iCloud Driveu, na oblaku usmjerenom na privatnost poput Proton Drivea ili Internxta, na medijskom poslužitelju poput Plexa ili Jellyfina, na NAS-u kod kuće ili na Raspberry Piju koji pokreće Navidrome — Evervideo se sada na to izvorno povezuje, s istim iskustvom reprodukcije svugdje.
2. **Video u cijelom zaslonu koji djeluje bez napora.** Nove geste dodirom (dvostruki dodir, dodir i držanje, jedan dodir) donose vrstu tečne kontrole na koju su streaming aplikacije poput YouTubea i Netflixa naučile korisnike očekivati, primijenjeno na *vašu* video kolekciju.
3. **Brži prijenosi s računala.** Osvježeni Wi-Fi Drive sa skupnim odabirom i pametnijim redom učitavanja čini premještanje velikih kolekcija 4K filmova na iPhone ili iPad istinski brzim — bez kabela, bez iTunesa, bez kompresije.

## Preuzmite Evervideo 1.7

[**Preuzmite Evervideo s App Storea**](https://apps.apple.com/app/evervideo-hd-video-player/id6602897336) ili ažurirajte iz App Storea. [Verzija za Mac](https://apps.apple.com/app/evervideo/id6743504109) dostupna je zasebno kao univerzalna Mac aplikacija. Evervideo je besplatno preuzimanje uz neobavezne nadogradnje unutar aplikacije za napredne značajke. Nove veze s oblakom, podrška za medijske poslužitelje, geste reprodukcije, poboljšanja Wi-Fi Drivea i Liquid Glass UI dio su osnovnog ažuriranja.

Ako uživate u aplikaciji, ostavite recenziju na App Storeu — to stvarno pomaže. Imate povratne informacije ili ste naišli na problem? Pošaljite nam mail na **support@everappz.com**. Čitamo svaku poruku.

## Često postavljana pitanja

{{% ls-details title="Što je novo u Evervideu 1.7?" closed="true" %}}
Evervideo 1.7 uvodi podršku za više od 10 novih veza (Plex, Jellyfin, Emby, Subsonic, Navidrome, Internxt, Proton Drive, QNAP, Nextcloud, Amazon S3, FTP, SFTP, NFS), nove geste reprodukcije (dvostruki dodir za traženje, dodir i držanje za brzinu 2x, jedan dodir za prebacivanje kontrola), preuređeni Wi-Fi Drive s načinom odabira i pametnijim redom učitavanja, ažuriranja dizajna Liquid Glass, ažurirane biblioteke veza i mnoge ispravke grešaka.
{{% /ls-details %}}

{{% ls-details title="Radi li Evervideo s Plexom?" closed="true" %}}
Da. Počevši s Evervideom 1.7 možete se povezati s Plex Media Serverom i streamati cijelu svoju video biblioteku — filmove, TV serije i kućne videozapise. Plex Media Server je besplatan za pokretanje; Plex Pass je opcionalan. Evervideo podržava i besplatne i Plex Pass postavke, uključujući izravnu reprodukciju MKV, MP4, AVI, MOV i drugih formata bez ponovnog kodiranja.
{{% /ls-details %}}

{{% ls-details title="Jesu li Jellyfin ili Navidrome podržani u Evervideu?" closed="true" %}}
Da. I Jellyfin i Navidrome u potpunosti su podržani u Evervideu 1.7. Jellyfin je besplatan, open source medijski poslužitelj koji rukuje videom i audiom. Navidrome je besplatan, open source poslužitelj koji implementira Subsonic API. Evervideo se izvorno povezuje s oba.
{{% /ls-details %}}

{{% ls-details title="Jesu li Plex, Jellyfin, Emby, Navidrome i Subsonic besplatni?" closed="true" %}}
- **Plex** — poslužitelj je besplatan; Plex Pass je opcionalna plaćena nadogradnja.
- **Jellyfin** — potpuno besplatan i open source.
- **Emby** — poslužitelj je besplatan; Emby Premiere je plaćen i otključava mobilnu sinkronizaciju i offline rad.
- **Navidrome** — potpuno besplatan i open source.
- **Subsonic** — službeni poslužitelj košta 1 $/mjesec nakon 30-dnevne probne verzije, ali je njegov API otvoren i mnogi besplatni poslužitelji (uključujući Navidrome) ga implementiraju.
{{% /ls-details %}}

{{% ls-details title="Mogu li streamati s kućnog NAS-a preko SFTP-a, FTP-a ili NFS-a?" closed="true" %}}
Da. Evervideo 1.7 dodaje SFTP, FTP i NFS kao izvorne vrste veza. SFTP je preporučen izbor za streaming s vlastitog poslužitelja preko javnog interneta jer je sav promet enkriptiran putem SSH-a. FTP i NFS najbolje koristiti unutar lokalne mreže ili iza VPN-a.
{{% /ls-details %}}

{{% ls-details title="Kako povezati Evervideo s prilagođenim poslužiteljem koristeći SFTP?" closed="true" %}}
Otvorite Evervideo, idite na karticu Veze, odaberite SFTP i unesite naziv hosta ili IP poslužitelja, port (obično 22), korisničko ime i lozinku ili privatni SSH ključ. Evervideo će pregledavati vaše udaljene mape i streamati video datoteke izravno s end-to-end enkripcijom.
{{% /ls-details %}}

{{% ls-details title="Podržava li Evervideo Internxt i Proton Drive?" closed="true" %}}
Da. Oba oblaka usmjerena na privatnost podržana su od Evervidea 1.7. Pridružuju se MEGA-i i drugim uslugama usmjerenima na privatnost koje su već dostupne u aplikaciji.
{{% /ls-details %}}

{{% ls-details title="Kako rade nove geste reprodukcije?" closed="true" %}}
U reprodukciji videa u cijelom zaslonu, **dvaput dodirnite desnu stranu** za skok naprijed i **dvaput dodirnite lijevu stranu** za skok natrag za konfigurabilan interval (zadano 10 sekundi — promijenite u Postavkama). **Dodirnite i držite** bilo gdje na zaslonu da privremeno ubrzate na 2x; pustite za povratak na normalno. **Jedan dodir** bilo gdje prebacuje kontrole reprodukcije (prikaži ili sakrij).
{{% /ls-details %}}

{{% ls-details title="Mogu li promijeniti interval skoka pri dvostrukom dodiru?" closed="true" %}}
Da. Idite na **Postavke → Multimedijski reproduktor → Personalizacija**, zatim postavite **Preskočiti vrijeme unaprijed** i **Preskočiti vrijeme unatrag** na vrijednost između 5 i 60 sekundi. Većina korisnika ga drži na 10 ili 15 sekundi.
{{% /ls-details %}}

{{% ls-details title="Što je Wi-Fi Drive u Evervideu?" closed="true" %}}
Wi-Fi Drive je ugrađena značajka bežičnog prijenosa datoteka u Evervideu. Omogućuje vam učitavanje videozapisa s računala na iPhone ili iPad preko lokalne Wi-Fi mreže — bez iTunesa, bez kabela, bez računa za oblak. Možete koristiti bilo koji stolni preglednik ili WebDAV klijent poput Mac Findera ili Windows File Explorera. Pogledajte [potpuni vodič za Wi-Fi Drive](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive/).
{{% /ls-details %}}

{{% ls-details title="Reproducira li Evervideo MKV, AVI i druge formate s Plexa ili Jellyfina?" closed="true" %}}
Da. Evervideo reproducira gotovo svaki video format — MKV, AVI, MP4, MOV, FLV, WMV, WEBM, M4V, TS, 3GP — i streama ih izravno s Plexa, Jellyfina, Embyja i drugih medijskih poslužitelja bez potrebe za transkodiranjem za većinu kodeka. To znači manje opterećenja CPU-a na vašem poslužitelju i brže vrijeme pokretanja.
{{% /ls-details %}}

{{% ls-details title="Je li ažuriranje na Evervideo 1.7 besplatno?" closed="true" %}}
Da. Evervideo je besplatno preuzimanje s App Storea, a 1.7 je besplatno ažuriranje za sve postojeće korisnike. Nove integracije s oblakom, podrška za medijske poslužitelje, geste reprodukcije, poboljšanja Wi-Fi Drivea i Liquid Glass UI dio su osnovnog ažuriranja.
{{% /ls-details %}}

{{% ls-details title="Na kojim uređajima je dostupan Evervideo 1.7?" closed="true" %}}
Evervideo 1.7 radi na iPhoneu, iPadu i Macu. AirPlay i Chromecast omogućuju vam slanje reprodukcije na veći zaslon. Sinkronizacija preko iCloud Drivea održava vašu biblioteku i postavke dosljednim između uređaja.
{{% /ls-details %}}
