---
title: "Yhteydet"
date: 2020-02-01
description: "Opi yhdistämään pilvipalveluja ja NAS-laitteita Flacboxiin. Suoratoista korkearesoluutioista musiikkia iCloud Drivesta, Dropboxista, Google Drivesta, OneDrivesta, MEGAsta, Boxista, pCloudista, Synology Drivesta, Yandex Diskistä ja muualta. Käytä SMB:tä, WebDAVia, DLNAa, FTP / SFTP:tä, Wi-Fi Drivea, iTunes / Finder File Sharingia ja USB-muistitikkuja."
keywords: [
  "Flacbox cloud-asetukset", "Google Driven yhdistäminen Flacboxiin", "SMB musiikin suoratoisto",
  "WebDAV iOS-toistin", "DLNA musiikkisovellus", "NAS äänen suoratoisto", "Wi-Fi Drive iPhone",
  "tiedostojen siirto iPhoneen", "Flacbox iTunes File Sharing", "NAS:n yhdistäminen iPhoneen",
  "Synology Drive musiikkisovellus", "QNAP musiikkisovellus", "Bluesound musiikkisovellus",
  "Flacbox pCloud", "Flacbox MEGA", "Flacbox OneDrive", "Flacbox Yandex Disk",
  "Flacbox HiDrive", "Flacbox MediaFire", "Last.fm scrobbling musiikkisovellus",
  "iXpand Flash Drive musiikki", "USB DAC iPhone"
]
tags: ["opas", "flacbox", "yhteydet", "cloud", "NAS"]
readingTime: 12
---


Tällä näytöllä voit yhdistää jokaisen lähteen, joka sisältää musiikkiasi. Voit integroida suosittuja pilvipalveluja, kuten Dropbox, Google Drive, iCloud Drive, OneDrive, MEGA, Box, pCloud, Yandex Disk, Synology Drive ja monia muita, sekä Macisi, PC:si tai NAS-laitteesi vakioprotokollia käyttäen. Olipa kokoelmasi suoratoistoon sopivassa palvelussa, kuten Dropboxissa, tai henkilökohtaisessa NAS-laitteessa, kuten Synologyssa, QNAPissa, Buffalossa, Apple Time Capsulessa tai WD My Cloud Homessa, Flacbox yhdistää ne kaikki yhdeltä näytöltä.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Yhteydet-näyttö" image="/docs/guide/flacbox/img/connections-main.webp" >}}
{{< /cards >}}

## Yhdistäminen Pilvivarastoon

- Avaa **Yhteydet**-välilehti.
- Valitse **Yhdistä pilvitallennus** valikosta.
- Valitse pilvitallennuspalvelu luettelosta.
- Anna tunnistetietosi pilvipalveluntarjoajan virallisella valtuutussivulla ja napauta sitten **Valmis**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Lisää Pilvitallennuspalvelu" image="/docs/guide/flacbox/img/add-cloud-storage.webp" >}}
{{< /cards >}}

Jos kohtaat ongelmia, tarkista internetyhteytesi sekä käyttäjätunnuksesi ja salasanasi. Sovelluksen Premium-versiossa voit lisätä rajattoman määrän palveluja; ilmaisversio tukee enintään kolmea.

## Tuetut Pilvivarastopalvelut, Mediapalvelimet ja Protokollat

Flacbox tukee poikkeuksellisen laajaa valikoimaa musiikkisi lähteitä. Kaikki alla luetellut toimivat yhdeltä **Yhdistä pilvitallennus** -näytöltä.

**Henkilökohtainen pilvitallennus:** iCloud Drive · Dropbox · OneDrive · Google Drive · MEGA · Box · pCloud · Yandex Disk · WD My Cloud Home · MediaFire · TeraCLOUD (InfiniCLOUD) · HiDrive · IceDrive · Koofr · OpenDrive · MyDrive · Put.io · Cloud Mail.ru · Internxt · Proton Drive · AliDrive (阿里云盘) · Baidu Pan (百度网盘).

**Itse ylläpidetyt palvelimet:** Plex · Jellyfin · Emby · Subsonic (ja jokainen Subsonic-yhteensopiva palvelin — Airsonic, Funkwhale, Gonic, Logitech Media Server, Ampache) · Navidrome · Nextcloud (ja ownCloud jaetun API:n kautta) · Synology Drive · QNAP.

**NAS- ja tiedostonjakoprotokollat:** SMB (SMB1, SMB2, Auto) · WebDAV (HTTP / HTTPS) · FTP · FTPS · SFTP (SSH File Transfer Protocol, salasana- tai julkisen avaimen todennus) · NFS · DLNA / UPnP (toisto ja lataus).

**S3-yhteensopiva objektitallennus:** AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces ja mikä tahansa muu S3-API-päätepiste.

**Paikallisverkon laitehaku:** Saatavilla olevat laitteet -osio listaa automaattisesti kaikki Wi-Fi-verkkosi Bonjour / mDNS -palvelut, joten voit yhdistää napautuksella kirjoittamatta IP-osoitetta.

Jokainen yhteys käyttää palvelun **virallista SDK:ta tai avointa protokollaa** ja OAuth-pohjaista valtuutusta, kun se on tuettu. Voit yhdistää useita saman palvelun tilejä (esimerkiksi kaksi Google Drive -tiliä, henkilökohtaisen Dropboxin työtilin rinnalla tai sekä Plex- että Jellyfin-palvelimen) ja selata niitä rinnakkain Yhteydet-näytöllä.

## Turvallisuus ja Tietosuoja

Käytämme vain virallisia SDK:ita ja suojattuja yhteyksiä yhdistettyjen pilvipalvelujen kanssa. Käyttäjätunnuksesi ja salasanasi eivät ole sovelluksen käytettävissä — kaikki siirrot ovat TLS-salattuja.

Kun annat käyttäjätunnuksesi ja salasanasi, sovellus näyttää pilvipalveluntarjoajan virallisen valtuutussivun, ja koko valtuutusprosessi tapahtuu sovelluksen ulkopuolella. Onnistuneen valtuutuksen jälkeen pilvipalveluntarjoaja lähettää sovellukselle auth-tokenin, jota käytetään API-kutsuihin.

Auth-token on digitaalinen avain, jonka avulla kolmannen osapuolen sovellukset voivat käyttää pilvitallennusta puolestasi. Token tallennetaan laitteellesi Applen suojattuun järjestelmätallennukseen (Keychain), joka on salattu ja suojattu laitteesi pääsykoodilla tai biometrisellä lukituksella. Voit ladata tiedostoja yhdistetyistä pilvipalveluista laitteellesi; ne tallennetaan sovelluksen Asiakirjat-hakemistoon, ja voit poistaa ne milloin tahansa sisäänrakennetulla tiedostonhallinnalla.

Sovellus ei jaa mitään tietoja yhdistetyistä pilvitileistäsi Everappzin, mainostajien tai minkään kolmannen osapuolen kanssa. Voit peruuttaa pilvitilisi käyttöoikeuden milloin tahansa avaamalla tilin asetussivun verkkoselaimessa.

## Auth-Tokenin Peruuttaminen

Peruuttaaksesi auth-tokenin kirjaudu pilvitilillesi verkkoselaimessa ja siirry suojaus- tai yhdistetyt sovellukset -sivulle. Sieltä löydät jokaisen pilvitiliisi yhdistetyn kolmannen osapuolen sovelluksen ja voit poistaa minkä tahansa niistä, jos et enää halua käyttää sitä. Yksityiskohtaiset ohjeet Google-tileille ovat saatavilla [täällä](/docs/howto/how-to-disconnect-third-party-app-from-your-google-account).

Voit myös katkaista pilvitilin yhteyden itse sovelluksessa — tällöin auth-token poistetaan laitteeltasi välittömästi. Jos poistat sovelluksen laitteeltasi, kaikki ladatut tiedot ja käyttöoikeustokenit poistetaan automaattisesti sen mukana.

## Pilvivaraston Irrottaminen tai Asetusten Muuttaminen

- **Pilvitallennuksen asetukset** — etsi yhdistetty palvelu **Yhteydet**-näytöltä.
- **Napauta "..."-painiketta** palvelun nimen vieressä avataksesi lisävaihtoehdot:
  - **Nimeä uudelleen** — muuta pilvipalvelun nimeä sellaisena kuin se näkyy luettelossasi.
  - **Asetukset** — muuta määrityksiä tai todennustietoja. Joskus yhdistetty pilvipalvelu on valtuutettava uudelleen, jos valtuutustoken on vanhentunut.
  - **Katkaise yhteys** — katkaise sovelluksen ja pilvipalvelun välinen yhteys kokonaan. Tämä poistaa kaikki palveluun liittyvät kappaleet sovelluksen musiikkikirjastosta, mutta jättää ne palvelimelle koskemattomiksi.

## Yhdistäminen Tietokoneeseen tai NAS:iin

Voit myös yhdistää tietokoneesi, henkilökohtaisen NAS-laitteesi tai muita verkkolaitteita SMB-, DLNA- tai WebDAV-protokollilla. Tämä on helpoin tapa tuoda olemassa oleva kotimusiikkikirjasto Flacboxiin kopioimatta mitään, olipa se Macilla, Windows-PC:llä, Synologyssa tai NAS-laitteessa.

## Yhdistäminen Tietokoneeseen SMB:llä

- Napauta **Yhdistä pilvitallennus → SMB**.
- Syötä tietokoneen IP-osoite ja jaetun kansion nimi URL-kenttään muodossa `smb://computer-ip-address/shared-folder-name`.
- Valitse protokollaversio: **Automaattinen**, **SMB1** tai **SMB2**.
- Syötä käyttäjätunnuksesi ja salasanasi (tarvittaessa).
- Napauta **Valmis**.

Jos yhteys onnistuu, näet yhdistetyn tallennustilan **Pilvitallennus**-osiossa. Täydellinen opas Macin tai PC:n yhdistämisestä SMB:llä on saatavilla [täällä](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/).

## NAS:iin Yhdistäminen WebDAVilla

Kaikki vaiheet ovat samat kuin SMB:ssä, paitsi URL-kenttä. URL:n tulee olla muodossa `http://server-name` tai `https://server-name`, jos palvelin tukee SSL:ää. WebDAV toimii **Synologyn, QNAPin, Nextcloudin, ownCloudin** ja monien muiden palvelinten kanssa — kaikkialla, missä WebDAV-päätepiste on saatavilla.

Täydellinen opas NAS-laitteen yhdistämisestä WebDAVilla on saatavilla [täällä](/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac).

## Tietokoneeseen tai NAS:iin Yhdistäminen DLNAlla

Voit myös jakaa Windows-PC:lläsi tai henkilökohtaisessa NAS-laitteessasi olevan musiikkikirjaston DLNA / UPnP -protokollalla ja käyttää kirjastoa sovelluksessa [tässä](/docs/howto/how-to-enable-dlna-media-server-on-windows-10-and-play-your-music-on-iphone) kuvatulla tavalla. DLNA on suosittu ja laajasti tuettu protokolla, mutta sen avulla voit vain toistaa tai ladata musiikkia — et voi lähettää tiedostoja tai luoda uusia kansioita DLNA-palvelimelle.

## NAS:iin tai Palvelimeen Yhdistäminen FTP:llä, FTPS:llä tai SFTP:llä

Flacbox tukee myös perinteisiä tiedostonsiirtoprotokollia. Yhdistääksesi palvelimen FTP:llä tai FTPS:llä napauta **Yhdistä pilvitallennus → FTP**, syötä palvelimen URL muodossa `ftp://server-name` (tai `ftps://server-name` salattua yhteyttä varten), anna käyttäjätunnuksesi ja salasanasi ja napauta sitten **Valmis**. **SFTP**:tä (SSH File Transfer Protocol) varten valitse sen sijaan **SFTP** ja anna joko salasana tai SSH-avainpari. Molemmat toimivat NAS-laitteiden, Linux-palvelinten ja minkä tahansa FTP / FTPS / SSH -palvelua ajavan palvelimen kanssa.

## NFS-Jaon Yhdistäminen

Flacbox sisältää **NFS**-tuen (Network File System) — kätevä Linux- ja BSD-palvelimille sekä NAS-laitteille, jotka jakavat musiikkikirjastoja mieluummin NFS:llä kuin SMB:llä. Valitse **NFS** **Yhdistä pilvitallennus** -valikosta, syötä palvelimen osoite ja jaettu polku ja napauta **Valmis**.

## Plex Media Serverin Yhdistäminen

Flacbox voi yhdistää suoraan Plex Media Serveriin ja selata musiikkikirjastoasi esittäjien, albumien, genrejen ja soittolistojen mukaan. Napauta **Yhdistä pilvitallennus → Plex**, kirjaudu Plex-tililläsi ja valitse palvelin, niin kirjasto näkyy pilvipalvelujesi rinnalla. Samassa paikallisverkossa olevat Plex-palvelimet löytyvät myös automaattisesti **Saatavilla olevat laitteet** -osiosta.

## Jellyfin- tai Emby-Palvelimen Yhdistäminen

Sekä **Jellyfin** (avoin lähdekoodi) että **Emby** (kaupallinen) -mediapalvelimet toimivat Flacboxissa natiivisti. Napauta **Yhdistä pilvitallennus → Jellyfin** tai **Emby**, syötä palvelimesi URL (esimerkiksi `http://server-ip:8096`) ja tunnistetiedot, niin musiikkikirjastosi on valmis suoratoistettavaksi. Kuten Plexin kohdalla, paikallisverkon kirjastot listataan automaattisesti kohdassa **Saatavilla olevat laitteet**.

## Subsonic- tai Navidrome-Palvelimen Yhdistäminen

Flacbox tukee Subsonic-API:a, joten se toimii itse **Subsonicin**, **Navidromen** ja kaikkien muiden Subsonic-yhteensopivien palvelinten kanssa — mukaan lukien Airsonic, Funkwhale, Gonic, Logitech Media Server (LMS) ja Ampache. Napauta **Yhdistä pilvitallennus → Subsonic**, syötä palvelimen URL ja tunnistetiedot, niin kirjasto näkyy Yhteydet-näytöllä. Tämä on helpoin tapa antaa Flacboxille pääsy itse ylläpidettyyn musiikkikokoelmaan paljastamatta taustalla olevaa tiedostojakoa.

## S3-Yhteensopivaan Objektivarastoon Yhdistäminen

Itse ylläpitäjille ja pilviobjektitallennusta käyttäville audiofiileille Flacbox sisältää S3-yhteensopivan liittimen. Napauta **Yhdistä pilvitallennus → S3-tallennus** ja syötä sitten päätepisteen URL, alue, pääsyavain, salainen avain ja bucketin nimi. Tämä toimii AWS S3:n, Backblaze B2:n, Wasabin, Cloudflare R2:n, MinIO:n, DigitalOcean Spacesin ja minkä tahansa muun S3-API-päätepisteen tarjoavan palvelun kanssa.

## Saatavilla Olevat Laitteet

Tässä osiossa näkyy jokainen paikallisverkkosi laite, johon voit yhdistää Flacboxista Bonjour-laitehaun avulla. Muodosta yhteys näin:

- Avaa sovellus ja siirry Yhteydet-kohdan **Saatavilla olevat laitteet** -osioon.
- Napauta laitetta, johon haluat yhdistää.
- Syötä tarvittaessa kirjautumistietosi yhteyden muodostamiseksi.

Tämä on nopein tapa löytää kotiverkkosi SMB-, WebDAV- tai DLNA-jako kirjoittamatta IP-osoitteita käsin.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Saatavilla Olevat Laitteet Paikallisverkossa" image="/docs/guide/flacbox/img/available-devies.webp" >}}
{{< /cards >}}

## Wi-Fi Drive

Wi-Fi Drive on kätevä tekniikka, joka mahdollistaa langattoman tiedostonsiirron tietokoneelta iOS-laitteellesi minkä tahansa työpöytäselaimen kautta. Jotta ominaisuus toimii, varmista, että laitteesi ja tietokoneesi ovat samassa Wi-Fi-verkossa. Tässä on vaiheittainen opas Wi-Fi Driven käyttöön.

### Wi-Fi Driven Käyttöönotto

- Avaa sovellus ja siirry **Yhteydet**-välilehdelle.
- Valitse **Yhdistä Wi-Fillä** avataksesi Wi-Fi Driven päänäytön.
- (Valinnainen) Aseta sisäänrakennetulle verkkopalvelimelle käyttäjätunnus ja salasana suojataksesi pääsyn.
- Napauta **Käynnistä Wi-Fi Drive** ottaaksesi Wi-Fi Driven käyttöön.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Wi-Fi Drive" image="/docs/guide/flacbox/img/wifi-drive.webp" >}}
{{< /cards >}}

### Wi-Fi Driven Käyttö Tietokoneella

- Avaa tietokoneellasi (pöytäkoneella tai kannettavalla) verkkoselain (esimerkiksi Chrome, Firefox tai Safari).
- Kirjoita selaimen osoiteriville sovelluksen antama URL.

### Tiedostojen Langaton Siirto

Kun iOS-laitettasi vastaava verkkosivu avautuu selaimessa, voit helposti vetää ja pudottaa tiedostoja tietokoneeltasi verkkosivulle. Pudottamasi tiedostot alkavat siirtyä iOS-laitteellesi, ja ne ovat käytettävissä Flacboxissa.

Voit myös liittää Wi-Fi Driven suoraan Finderiin macOS:ssä (Siirry → Yhdistä palvelimeen…) tai Resurssienhallintaan Windowsissa (Yhdistä verkkoasema…) ja käyttää iPhonea tai iPadia tavallisena verkkoasemana.

Yksityiskohtaiset ohjeet tiedostojen langattomaan siirtoon Wi-Fi Drivella ovat saatavilla [täällä](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## iTunes / Finder File Sharing

iTunes File Sharing (nykyään Finderin tiedostojako macOS Catalinassa ja uudemmissa) on toinen tapa siirtää tiedostoja tietokoneelta laitteelle Lightning- tai USB-C-kaapelilla.

- Yhdistä laite tietokoneeseen kaapelilla ja avaa **Finder** Macilla (tai **iTunes** Windowsissa).
- Avaa **Sijainnit → Yhdistetty laitteesi → Tiedostot** ja etsi Flacbox-sovellus.
- Napauta sovelluksen kuvaketta nähdäksesi kaikki jaetut kansiot.
- Kopioi tiedostoja tietokoneelta laitteen jaettuun kansioon vetämällä ja pudottamalla.

Yksityiskohtaiset ohjeet Finderin tiedostojaon käyttöön ovat saatavilla [täällä](/docs/howto/how-to-play-local-itunes-files-on-my-iphone/).

## USB-Muistitikun Yhdistäminen

Jos sinulla on SD-kortti tai USB-asema, voit yhdistää sen Lightning–USB / SD-kortinlukijalla tai USB-C-asemalla (iPadilla ja iPhone 15 / 16 / 17 / Pro -malleilla). Sovellus tukee Applen sertifioimia kortinlukijoita ja iXpand Flash Drive -muistitikkuja. Kun käytät iXpand Flash Drivea, liitä se Lightning-porttiin ja avaa sovellus — näet ilmoituksen ulkoisen laitteen yhdistämisestä ja laitteen tiedot. Napauta muistitikun kuvaketta avataksesi musiikkikansion ja napauta mitä tahansa äänitiedostoa aloittaaksesi toiston.

Meillä on yksityiskohtaiset ohjeet USB-muistitikun yhdistämisestä iPhoneen sekä sillä olevan musiikin kuuntelemisesta ja tiedostojen hallinnasta [täällä](/docs/howto/how-to-connect-a-usb-flashcard-to-the-iphone-and-listen-to-music-or-manage-files-located-on-it).

## Tiedostohallinta

Kun olet yhdistänyt pilvitallennuspalvelun, napauta sen kuvaketta nähdäksesi kaikki saatavilla olevat tiedostot ja kansiot. Voit käsitellä näitä tiedostoja sisäänrakennetulla tiedostonhallinnalla — ladata, nimetä uudelleen, siirtää, lähettää, poistaa ja paljon muuta. Kun aloitat latauksen, tiedosto näkyy siirtojonossa. Avaa siirtojono siirtymällä Paikalliset tiedostot -välilehdelle ja napauttamalla vasemman yläkulman pyörivien nuolten kuvaketta. Kaikki ladatut tiedostot ja kansiot ovat käytettävissä Paikalliset tiedostot -osiossa.

## Ylätyökalupalkki

Navigointipalkin alapuolella kätevästi sijaitseva ylätyökalupalkki tarjoaa useita hyödyllisiä toimintoja helposti saataville. Voit näyttää tai piilottaa sen yksinkertaisella alaspäin pyyhkäisyllä.

- **Etsi** — tee nopea haku nykyisessä hakemistossa, jolloin tiettyjen tiedostojen tai kansioiden löytäminen on vaivatonta.
- **Jatka toistoa** — jos ominaisuus on käytössä sovelluksen asetuksissa, tämä palauttaa äänisoittimen jonon ja viimeisen toistokohdan nykyiselle kansiolle. Kätevä tapa jatkaa siitä, mihin jäit.
- **Toista kaikki** — skannaa nykyisen kansion ja sen alikansiot ja lisää kaikki löydetyt äänitiedostot uuteen toistojonoon. Hyödyllinen, kun haluat toistaa hakemiston jokaisen kappaleen.
- **Sekoita kaikki** — kuten Toista kaikki, mutta sekoittaa tiedostot ennen niiden lisäämistä äänisoittimen jonoon. Loistava tapa löytää vanha musiikkikansio uudelleen.

## Kansion Asetukset

Kun avaat kansion, löydät kätevän joukon toimintoja napauttamalla oikean yläkulman **"..."**-painiketta.

- **Valitse** — ota tiedostojen valintatila käyttöön. Sen avulla voit valita kansiosta yhden tai useamman tiedoston ja suorittaa toimintoja koko valinnalle.
- **Uusi kansio** — luo uusi kansio nykyiseen kansioon. Erinomainen tapa pitää kirjastosi hyvin järjestettynä.
- **Ota offline-tila käyttöön** — ota offline-tila käyttöön nykyiselle kansiolle. Offline-tila on enemmän kuin pelkkä lataus: se seuraa aktiivisesti kansion muutoksia. Jos lisäät uusia tiedostoja verkossa, ne ilmestyvät automaattisesti laitteellesi.
- **Lähetä tiedostoja** — lähetä tiedostoja laitteeltasi verkkokansioon. Näin ne ovat käytettävissä kaikkialta saman pilvipalvelun kautta.
- **Etsi** — etsi tiettyjä tiedostoja nykyisestä kansiosta.
- **Lajittele** — lajittele tiedostot nimen, koon, muokkauspäivän tai metatietojen mukaan. Oletuslajittelu noudattaa palvelimen lajittelujärjestystä, mutta voit muuttaa sen mieltymystesi mukaan.
- **Ruudukko / Luettelo** — vaihda taulukkonäkymän ja pikkukuvanäkymän välillä. Taulukkonäkymä näyttää tiiviin luettelon; pikkukuvanäkymä näyttää suuret kansikuvien esikatselut nopeaa visuaalista tunnistamista varten.

## Online-Tiedostojen Muokkaaminen

Kun sinun täytyy hallita useita pilvitallennuksesi tiedostoja, käytä **Valintatilaa** toimintojesi sujuvoittamiseksi:

- **Ota valintatila käyttöön** — napauta oikean yläkulman **"..."**-painiketta ja valitse **Valitse**.
- **Valitse tiedostot** — jokaisen tiedoston ja kansion viereen ilmestyy valintaruutu. Napauta valitaksesi yhden tai useamman kohteen.
- **Suorita toimintoja** — kun olet valinnut tiedostot tai kansiot, käytettävissäsi ovat Toista seuraavaksi, Toista myöhemmin, Lisää kirjastoon, Lisää soittolistalle, Kopioi, Lähetä, Siirrä, Nimeä uudelleen ja Poista.

Jos haluat käsitellä yhdistettyä pilvitallennusta vain luku -tilassa (vahingossa tapahtuvien poistojen estämiseksi), valitse Asetukset → Tiedostonhallinta → Muokkaa verkossa olevia tiedostoja → Pois päältä, jolloin kaikki tuhoavat toiminnot piilotetaan käyttöliittymästä.

## Tiedostotoiminnot

Napauta tiedoston nimen vieressä olevaa **"..."**-kuvaketta avataksesi sen toimintovalikon:

- **Toista seuraavaksi** — lisää tiedosto soittimen jonon alkuun, jolloin se soi heti nykyisen kappaleen jälkeen.
- **Toista myöhemmin** — liitä tiedosto soittimen jonon loppuun.
- **Lisää kirjastoon** — liitä tiedosto musiikkikirjastoosi esittäjän, albumin, genren tai säveltäjän mukaan järjestettynä.
- **Lisää soittolistalle** — lisää tiedosto olemassa olevaan soittolistaan tai luo uusi.
- **Muokkaa äänitunnisteita** — avaa sisäänrakennettu tunnisteiden muokkain metatietojen muokkaamiseen. Verkkotiedostojen kohdalla kappale ladataan väliaikaisesti, muokataan ja lähetetään takaisin, kun vahvistat muutokset.
- **Lisää suosikkeihin** — lisää tiedosto suosikkiluetteloosi nopeaa käyttöä varten.
- **Lataa** — lataa tiedosto tai kansio laitteellesi offline-käyttöön.
- **Nimeä uudelleen** — nimeä tiedosto uudelleen suoraan etätallennustilassa.
- **Siirrä** — siirrä tiedosto toiseen kansioon pilvitallennuksessasi.
- **Avaa sovelluksessa** — vie tiedosto toiseen yhteensopivaan sovellukseen. Tiedosto ladataan laitteellesi, minkä jälkeen järjestelmän jakovalikko avautuu.
- **Poista** — poista tiedosto pysyvästi pilvitallennuksestasi. **Tätä toimintoa ei voi peruuttaa.**

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Lisää toimintoja tiedostolle yhdistetyssä pilvitallennuksessa" image="/docs/guide/flacbox/img/more-actions-for-file-in-connected-cloud-storage.webp" >}}
{{< /cards >}}

Jos toimintoja on enemmän kuin näytölle mahtuu, vieritä toimintovalikkoa alaspäin nähdäksesi lisää vaihtoehtoja.

## Kansiotoiminnot

Jokaiselle pilvitallennuksesi kansiolle on tarjolla laaja valikoima toimintoja, jotka saat esiin napauttamalla kansion nimen vieressä olevaa **"..."**-kuvaketta. Jos et näe kaikkia toimintoja, vieritä alaspäin nähdäksesi lisää.

- **Toista kaikki** — korvaa nykyinen soittimen jono valitun kansion kaikilla kohteilla.
- **Toista seuraavaksi** — lisää koko kansio soittimen jonon alkuun.
- **Toista myöhemmin** — liitä kansion sisältö soittimen jonon loppuun.
- **Lisää kirjastoon** — liitä kansion sisältö musiikkikirjastoosi.
- **Lisää soittolistalle** — lisää koko kansio soittolistaan. Voit myös luoda uuden soittolistan; sen nimi täytetään automaattisesti kansion nimellä.
- **Lisää suosikkeihin** — lisää kansio suosikkeihisi nopeaa käyttöä varten.
- **Ota offline-tila käyttöön** — pelkän latauksen lisäksi tämä seuraa jatkuvasti kansiota uusien tiedostojen varalta ja lataa ne automaattisesti, kun ne ilmestyvät verkkoon.
- **Lataa** — lataa kansion koko sisältö laitteellesi offline-käyttöä varten.
- **Nimeä uudelleen** — nimeä kansio uudelleen suoraan etätallennustilassa.
- **Siirrä** — siirrä kansio toiseen sijaintiin pilvitallennuksessasi.
- **Lisää arkistoon** — pakkaa kansion sisältö yhdeksi ZIP-tiedostoksi (Premium-ominaisuus).
- **Poista** — poista kansio ja sen sisältö pysyvästi pilvitallennuksestasi. **Tätä toimintoa ei voi peruuttaa.**

## Nopea pääsy

Nopea pääsy -osio sijaitsee näytön yläosassa. Se antaa nopean pääsyn yhdistettyjen pilvipalvelujen suosikki- ja äskettäin avattuihin tiedostoihin. Aina kun avaat tiedoston tai kansion pilvestä, se lisätään Äskettäin avatut -luetteloon. Tyhjennä luettelo avaamalla Viimeisimmät, napauttamalla Lisää toimintoja -painiketta ja valitsemalla Poista luettelo. Voit myös merkitä syvällä hakemistorakenteessa olevia kansioita suosikeiksi, jotta pääset niihin nopeasti kaivamatta hakemistorakennetta läpi.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Online-linkit ja Nopea pääsy" image="/docs/guide/flacbox/img/online-links.webp" >}}
{{< /cards >}}

## Muut Palvelut

Tässä osiossa näytetään lisäominaisuuksia, jotka parantavat käyttökokemustasi. Tällä hetkellä sovellus tukee **Last.fm**-scrobblausta — kun se on yhdistetty, toistotilastosi lähetetään automaattisesti Last.fm-tilillesi. Voit myöhemmin käydä Last.fm-profiilissasi tarkastelemassa kuunteluanalytiikkaa ja saada henkilökohtaisia musiikkisuosituksia. Yksityiskohtaiset määritysohjeet ovat saatavilla [täällä](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Last.fm Yhdistäminen" image="/docs/guide/flacbox/img/last-fm-connect.webp" >}}
{{< /cards >}}
