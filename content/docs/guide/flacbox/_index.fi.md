---
date: 2020-01-01
title: 'Flacbox'
description: 'Opi käyttämään Flacboxia — korkearesoluutioista FLAC-, DSD-, ALAC- ja FFmpeg-pohjaista pilvimusiikin toistinta iPhone-, iPad- ja Mac-laitteille. Yhdistä iCloud Drive, Google Drive, Dropbox, OneDrive, MEGA, Box, pCloud, Synology, QNAP, NAS, WebDAV, SMB ja DLNA. Suoratoista ja lataa korkearesoluutioista ääntä, muokkaa metatietoja, kuuntele äänikirjoja, scrobblaa Last.fm-palveluun, käytä Apple CarPlayta ja aloitusnäytön widgettejä sekä mukauta 10-kaistasta taajuuskorjainta.'
keywords: [
  "Flacbox käyttöopas", "Flacbox ohjeet", "hi-res musiikintoistin iPhone", "FLAC-toistin iPhone",
  "DSD-toistin iOS", "ALAC-toistin Mac", "häviötön musiikkisovellus", "pilvimusiikin toistin iPhone",
  "offline FLAC-toistin Mac", "musiikkikirjaston hallinta", "äänitunnisteiden editori",
  "CarPlay FLAC-toistin", "Chromecast äänisovellus", "AirPlay 2 musiikki",
  "Flacbox widgetit", "Flacbox CarPlay", "FFmpeg musiikintoistin iOS",
  "äänikirjatoistin iPhone", "äänikirjanmerkit iOS", "sävelkorjaus musiikkisovellus",
  "äänilähdön näytteenottotaajuus", "ulkoinen DAC iPhone", "USB DAC Mac",
  "Synology musiikkisovellus", "QNAP musiikkisovellus", "NAS musiikintoistin iPhone",
  "WebDAV musiikintoistin", "SMB musiikin suoratoisto", "DLNA musiikintoistin",
  "iCloud Drive musiikki", "Google Drive FLAC", "Dropbox FLAC-toistin",
  "Wi-Fi Drive musiikin siirto", "M3U-soittolistan tuonti", "Last.fm scrobbling"
]
tags: ["flacbox", "opas", "hi-res", "FLAC", "FFmpeg", "cloud", "CarPlay", "widgetit"]
---


### Tervetuloa Flacbox-oppaaseen

Flacbox on korkearesoluutioinen musiikkisoitin iPhonelle, iPadille ja Macille, jonka avulla voit muuttaa suosikkipilvitallennuksesi, NAS-laitteesi ja mediapalvelimesi omaksi henkilökohtaiseksi suoratoistopalveluksesi.

Flacbox yhdistää poikkeuksellisen laajaan joukkoon lähteitä, kaikki yhdessä sovelluksessa:

- **Henkilökohtainen pilvitallennus:** iCloud Drive · Google Drive · Dropbox · OneDrive · Box · MEGA · pCloud · Yandex Disk · MediaFire · WD My Cloud Home · TeraCLOUD (InfiniCLOUD) · HiDrive · IceDrive · Koofr · OpenDrive · MyDrive · Put.io · Cloud Mail.ru · Internxt · Proton Drive · AliDrive (阿里云盘) · Baidu Pan (百度网盘).
- **Itse ylläpidetyt palvelimet:** Plex · Jellyfin · Emby · Subsonic (ja jokainen Subsonic-yhteensopiva palvelin — Airsonic, Funkwhale, Gonic, Logitech Media Server, Ampache) · Navidrome · Nextcloud (ja ownCloud jaetun API:n kautta) · Synology Drive · QNAP.
- **NAS- ja tiedostonjakoprotokollat:** SMB (SMB1, SMB2, Auto) · WebDAV (HTTP / HTTPS) · FTP / FTPS · SFTP (salasana- tai julkisen avaimen todennus) · NFS · DLNA / UPnP (toisto ja lataus). Toimii Apple Time Capsulen, Synologyn, QNAPin, WD My Cloudin, minkä tahansa Linuxin Samba- / NFS- / SSH-palvelimen tai Macin tai Windows-PC:n jaetun kansion kanssa.
- **S3-yhteensopiva objektitallennus:** AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces ja mikä tahansa muu S3-API-päätepiste.
- **Paikallisverkon laitehaku:** Saatavilla olevat laitteet -osio listaa automaattisesti kaikki Wi-Fi-verkkosi Bonjour / mDNS -palvelut — Plex-, Jellyfin- ja Emby-palvelimet, Synologyn, QNAPin, AirPort-reitittimet liitettyine asemineen ja Time Capsulen — joten voit yhdistää napautuksella kirjoittamatta IP-osoitetta.

Siinä missä useimmat musiikkisovellukset pitäytyvät Applen sisäänrakennetussa äänimoottorissa, Flacbox sisältää **FFmpeg**-kirjaston järjestelmän koodekkien rinnalla, joten voit toistaa formaatteja, joita iOS ei tue valmiiksi — WMA, OGG, OPUS, APE, DSD, DSF, DFF, TTA, MPC, WV sekä tavallisen MP3 / AAC / M4A / WAV / AIFF / ALAC / FLAC -perheen. Yhdessä säädettävän äänilähdön näytteenottotaajuuden (44.1 / 48 / 64 / 88.2 / 96 kHz), monikanavaisen lähdön (Mono → 5.1 → SDDS → ITU BS.775-1), IO-puskurin hienosäädön ja sävelkorkeuden korjauksen kanssa Flacbox antaa audiofiileille hallintaa, jota useimmat kuluttajille suunnatut musiikkisovellukset eivät yksinkertaisesti tarjoa.

### Nauti Sujuvasta Suoratoistosta ja Offline-toistosta

Flacboxissa on älykäs puskurointi sujuvaa suoratoistoa varten ja sisäänrakennettu lataustenhallinta, jolla voit ladata kokonaisia soittolistoja, esittäjiä, albumeja, kansioita tai yksittäisiä kappaleita laitteellesi offline-käyttöön. Kun tallennustila käy vähiin, tyhjennä välimuistissa olevat tiedostot yhdellä napautuksella ja jatka suoratoistoa pilvestä. Kansioiden, soittolistojen, albumien ja esittäjien offline-tila myös synkronoi automaattisesti uudet kappaleet heti, kun ne ilmestyvät pilveen, joten offline-kokoelmasi pysyy aina ajan tasalla.

### Automaattisesti Järjestetty Musiikkikirjasto

Kun tuot äänikappaleita, Flacbox skannaa niiden metatiedot ja järjestää ne siistiksi musiikkikirjastoksi — ryhmiteltyinä Kappaleet-, Toistamattomat kappaleet-, Albumit-, Albumin esittäjät-, Esittäjät-, Genret- ja Säveltäjät-luokkiin. Löydä mitä tahansa sekunneissa sisäänrakennetulla haulla, suodata lähteen mukaan (pilvi verkossa / offline / laite) ja valitse kirjaston asetteluksi Yksinkertainen valikko tai Välilehtivalikko. Kirjastoille, joissa on sekalaisia Various Artists -kokoelmia, Flacbox tarjoaa omat Kaikki albumit / Eksklusiiviset albumit / Sooloalbumit -näkymät, jotka näyttävät oikeat tulokset ilman häiriöitä.

### Korjaa Metatietoja ja Lisää Tunnisteita Musiikkiisi

Jos törmäät vioittuneisiin tunnisteisiin tai sotkuisiin merkistökoodauksiin (yleinen riesa ripatuissa tai vanhemmissa tiedostoissa), sisäänrakennettu ID3-tunnisteiden muokkain siistii ne — manuaalisesti tai automaattisilla MusicBrainz-hauilla. Voit myös normalisoida rikkinäiset merkistökoodaukset (erinomainen Windows-tietokoneilta tulleille kyrillisille, japanilaisille tai kiinalaisille tunnisteille), etsiä puuttuvia albumikuvia ja kirjoittaa muutokset automaattisesti takaisin alkuperäiseen tiedostoon pilvessä. Laajempaa joukkomuokkausta varten asenna rinnakkaissovelluksemme Evertag.

### Helppoja Siirtoja Mac-, PC- tai NAS-laitteesta

Siirrä musiikkia tietokoneesi ja iPhonesi tai iPadisi välillä millä tahansa näistä työkaluista: SMB, WebDAV, DLNA, Wi-Fi Drive (vedä ja pudota missä tahansa työpöytäselaimessa), iTunes / Finder File Sharing Lightning- tai USB-C-kaapelilla, USB-muistitikut tai iXpand Flash Drive -muistitikut. Onko sinulla Apple Time Capsule, WD My Cloud, Synology, QNAP tai jokin muu NAS, joka tarjoaa SMB- / WebDAV- / DLNA- / FTP- / SFTP-yhteyden? Yhdistä se kerran ja suoratoista koko kirjastosi viemättä laitteesi tallennustilaa lainkaan.

### Mukauta Ääntäsi Taajuuskorjaimella

Flacbox sisältää 10-kaistaisen taajuuskorjaimen iPod-tyylisillä esiasetuksilla (Acoustic, Bass Booster, Classical, Dance, Rock, Pop, Jazz ja monia muita), esivahvistimen ja mahdollisuuden tallentaa omia esiasetuksia. Virititpä ääntä audiofiilitason nappikuulokkeille, HomePod minille tai autostereoille, voit muokata äänen juuri sellaiseksi kuin haluat.

### Äänikirjaystävällinen

Flacbox on erinomainen äänikirjasoitin — useita kirjanmerkkejä kappaletta kohden, tarkka toistonopeuden säätö (0.02× – 3.00×), Jatka toistoa -toiminto, joka jatkaa täsmälleen siitä, mihin jäit, mukautettavat ohituspainikkeet ja uniajastin, joka häivyttää äänen hellästi nukkumaanmenon aikaan. M4B-lukumerkit ja pitkät tiedostot ovat täysin tuettuja.

### Suoratoista Missä Tahansa — Myös Autossasi ja Aloitusnäytöllä

Suoratoista musiikkia Apple TV:hen / HomePodiin AirPlay 2:n kautta, lähetä sitä Google Chromecast -kaiuttimiin ja Cast-yhteensopiviin televisioihin ja ota kaikki mukaan tien päälle Apple CarPlayn avulla. Käytä iPhonen ja iPadin Koti-valikon widgettejä nähdäksesi soivan kappaleen yhdellä silmäyksellä ja Last.fm-scrobblausta pitääksesi kuunteluhistoriasi mukanasi sovelluksesta toiseen.

### Yksityisyys ja Turvallisuus

Flacbox käyttää vain kunkin pilvipalveluntarjoajan virallisia SDK:ita ja OAuth-pohjaisia kirjautumisia — salasanasi ei koskaan päädy sovellukseen. Käyttöoikeustokenit säilytetään salattuina iOS:n Avainnipussa (Keychain), kaikki siirrot ovat TLS-suojattuja, ja käyttöoikeuden peruuttaminen pilvitililläsi tai Flacboxin poistaminen laitteelta poistaa kaiken välittömästi. Suojaa kirjastosi valinnaisella pääsykoodilla saadaksesi lisäsuojaa yksityisyydellesi.

### Flacboxin Käytön Aloittaminen

Tämä opas käy läpi Flacboxin jokaisen osan iPhonella, iPadilla ja Macilla — pilvipalvelujen yhdistämisestä, kirjaston järjestämisestä, tiedostojen siirtämisestä ja soittolistojen hallinnasta taajuuskorjaimen hienosäätöön ja äänimoottorin määrittämiseen. Siirry alla olevien korttien avulla suoraan tarvitsemaasi osioon.

{{< cards cols="2">}}

{{< ls-card icon="map" link="/docs/guide/flacbox/flacbox-guide-navigation" title="Navigointi" subtitle="Tab-palkki iPhonessa, vasen valikko iPadilla ja Macilla, mini-soitin, widgetit, CarPlay." >}}

{{< ls-card icon="cloud" link="/docs/guide/flacbox/flacbox-guide-connections" title="Yhteydet" subtitle="iCloud, Google Drive, Dropbox, OneDrive, NAS, WebDAV, SMB, DLNA." >}}

{{< ls-card icon="collection" link="/docs/guide/flacbox/flacbox-guide-music-library" title="Musiikkikirjasto" subtitle="Kappaleet, Albumit, Esittäjät, Genret, Säveltäjät — synkronoi, hae, muokkaa metatietoja." >}}

{{< ls-card icon="music-note" link="/docs/guide/flacbox/flacbox-guide-playlists" title="Soittolistat" subtitle="Luo, tuo M3U / M3U8 / CUE, järjestä uudelleen ja vie M3U / CSV / TXT-muodossa." >}}

{{< ls-card icon="folder" link="/docs/guide/flacbox/flacbox-guide-local-files" title="Paikalliset Tiedostot" subtitle="Offline-musiikki, USB-asemat, Wi-Fi Drive, tiedostohallinta, offline-kansiot." >}}

{{< ls-card icon="play" link="/docs/guide/flacbox/flacbox-guide-player" title="Äänisoitin" subtitle="Hi-res-lähtö, taajuuskorjain, sävelkorkeus, kirjanmerkit, AirPlay, Chromecast, nopeus, uniajastin." >}}

{{< ls-card icon="adjustments" link="/docs/guide/flacbox/flacbox-guide-settings" title="Asetukset" subtitle="Äänimoottori, kirjasto, tiedostohallinta, CarPlay, widgetit, personointi, kieli, varmuuskopio." >}}

{{< ls-card icon="question-mark-circle" link="/docs/faq/flacbox" title="FAQ" subtitle="Löydä vastaukset 50 yleisimpään Flacbox-kysymykseen." >}}

{{< /cards >}}
