---
title: "Evermusic 8.7: aito saumaton toisto, ääniefektit, äänenvoimakkuuden normalisointi, uudistettu taajuuskorjain"
date: 2026-07-05
description: "Evermusic 8.7 iPhonelle, iPadille ja Macille tuo aidon saumattoman toiston, viisi studioääniefektiä (Reverb, Delay, Distortion, Compressor, Crossfeed), EBU R128 -äänenvoimakkuuden normalisoinnin, uudistetun 10-kaistaisen taajuuskorjaimen esiasetusten tuonnilla ja viennillä, uudelleenrakennetun AVAudioEngine-suoratoistomoottorin FLAC- ja Ogg Vorbis -tuella sekä nopeamman ja tarkemman CarPlayn ja Nyt soi -näytön."
keywords: ["Evermusic 8.7", "Evermusic-päivitys", "aito saumaton toisto iPhone", "saumaton musiikkisoitin iOS", "saumaton toisto CarPlay", "musiikkisoittimen ääniefektit iPhone", "kaiku viive särö kompressori crossfeed iOS", "crossfeed kuulokkeet iOS", "äänenvoimakkuuden normalisointi iPhone", "äänekkyyden normalisointi musiikkisoitin", "EBU R128 -normalisointi iOS", "ReplayGain-vaihtoehto iPhone", "10-kaistainen taajuuskorjain iPhone", "graafinen taajuuskorjain iOS-sovellus", "taajuuskorjaimen esiasetusten tuonti vienti", "FLAC-soitin iPhone", "Ogg Vorbis -soitin iOS", "häviötön musiikkisoitin iPhone 2026", "AVAudioEngine musiikkisoitin", "CarPlay musiikkisoitin iPhone", "Nyt soi lukitusnäytön tarkkuus", "pilvimusiikkisoitin iOS 2026"]
tags: ["Evermusic", "Evermusic 8.7", "Saumaton toisto", "Ääniefektit", "Kaiku", "Viive", "Särö", "Kompressori", "Crossfeed", "Äänenvoimakkuuden normalisointi", "EBU R128", "Taajuuskorjain", "FLAC", "Ogg Vorbis", "CarPlay", "Nyt soi", "Liquid Glass", "Uutta"]
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

**Tiivistelmä:** [Evermusic 8.7](/products/evermusic) on äänenlaatuun keskittyvä julkaisu iPhonelle, iPadille ja Macille. Se tuo **aidon saumattoman toiston** (ei taukoja, napsahduksia tai naksahduksia kappaleiden välillä), täyden setin **studioääniefektejä** – Reverb, Delay, Distortion, Compressor ja Crossfeed – sekä **EBU R128 -äänenvoimakkuuden normalisoinnin**, joka pitää äänekkyyden tasaisena kappaleesta toiseen ilman ReplayGain-tunnisteita. **10-kaistainen taajuuskorjain** on uudistettu uusilla liukusäätimillä, nopeammalla esiasetusten vaihdolla, omilla esiasetuksilla, joita voit tuoda ja viedä, sekä paremmalla vaaka- ja iPad-asettelulla. Konepellin alla **uudelleenrakennettu AVAudioEngine-suoratoistomoottori** parantaa luotettavuutta ja muototukea, mukaan lukien **FLAC** ja **Ogg Vorbis**. **CarPlay** ja **Nyt soi** ovat nopeampia ja tarkempia lukitusnäytöllä, autossa ja kuulokkeiden kaukosäätimistä.

---

## Hei kaikki!

Evermusic 8.7 on ladattavissa. Tämä päivitys keskittyy täysin siihen, miltä musiikkisi *kuulostaa*. Rakensimme toistomoottorin uudelleen aitoa saumatonta toistoa varten, lisäsimme joukon studiotason ääniefektejä, esittelimme äänekkyyden normalisoinnin ja uudistimme taajuuskorjaimen liukusäätimistä lähtien. Kaikki on kääritty Applen uuteen **Liquid Glass** -muotoiluun.

[Lataa Evermusic 8.7 App Storesta](https://apps.apple.com/app/evermusic-offline-music-player/id885367198) tai päivitä nykyisestä versiostasi. Evermusic on ilmainen lataus valinnaisilla sovelluksensisäisillä päivityksillä.

## Aito saumaton toisto

Saumaton toisto tarkoittaa, että kahden kappaleen välinen hiljaisuus on poissa. Ei taukoa, ei napsahdusta, ei naksahdusta – nykyinen kappale virtaa suoraan seuraavaan. Sillä on eniten merkitystä musiikissa, joka on suunniteltu kuunneltavaksi kokonaisuutena: **live-tallenteet, DJ-miksaukset, klassiset teokset ja konseptialbumit**, joissa yksi kappale häivyttyy suoraan toiseen.

Tässä on, mikä muuttui teknisesti. Evermusicin äänimoottori pitää kaksi kappaletta pelissä kerralla: sen, jota kuulet, ja seuraavan jonossa. Nykyisen kappaleen soidessa seuraavaa jo **haetaan, puretaan ja esipuskuroidaan** taustalla. Kun nykyinen kappale saavuttaa loppunsa, moottori luovuttaa vuoron seuraavalle kappaleelle **soittimen sisällä, ei äänivirran sisällä**. Ulostulon renderöintisilmukka jatkaa ääninäytteiden vetämistä jatkuvasta rengaspuskurista koskaan pysähtymättä, joten kuulija ei koskaan kuule rajaa. Vaihto tapahtuu näytteiden välissä, ja juuri siksi kuultavaa taukoa ei ole.

Tämä toimii samalla tavalla riippumatta siitä, onko tiedosto laitteellasi, pilvessä vai mediapalvelimella – esipuskurointi vain alkaa hieman aiemmin etälähteiden kohdalla.

## Studioääniefektit

Evermusic 8.7 lisää viisi reaaliaikaista ääniefektiä, jotka voit pinota musiikkisi päälle. Jokainen ajetaan natiivina äänenkäsittelysolmuna toistomoottorissa, joten se vaikuttaa kaikkeen, mitä soitat – paikallisiin tiedostoihin, pilvivirtoihin ja internetradioon yhtä lailla – ilman uudelleenkoodausta.

Jokainen efekti tulee **huolellisesti koostetun esiasetuskirjaston** kanssa, jotta saat loistavan äänen yhdellä napautuksella, ja Evermusic **muistaa tarkat asetuksesi** istuntojen välillä. Säädä mitä tahansa säädintä, niin efekti vaihtuu **Manuaalinen**-tilaan, joten tiedät aina, milloin olet siirtynyt pois esiasetuksesta.

### Reverb

Lisää tilan tuntua tiukasta huoneesta katedraaliin. Rakennettu Applen `AVAudioUnitReverb`-yksikön päälle, se tarjoaa **13 tilaesiasetusta** (Small Room, Medium Hall, Plate, Cathedral ja muita) sekä **märkä/kuiva-sekoitus**-säätimen 0–100 %, jotta päätät itse, kuinka paljon tilaa lisätä.

### Delay (kaiku)

Klassinen kaiku **10 esiasetuksella** – Slapback, Tape Echo, Dub, Ambient ja muita. Voit säätää **viiveajan** (jopa 2 sekuntia), **takaisinkytkennän** (toistojen määrä), **alipäästörajataajuuden** toistojen lämmittämiseksi ja **märkä/kuiva-sekoituksen**.

### Distortion

Hienovaraisesta rosoisuudesta täyteen lo-fi-tuhoon, `AVAudioUnitDistortion`-yksikön ajamana **22 luonne-esiasetuksella** (Bit Brush, Cellphone Concert, Radio Tower ja muita), **esivahvistus**-ajosäätimellä ja märkä/kuiva-sekoituksella, jotta voit sekoittaa efektin takaisin puhtaaseen signaaliin.

### Compressor

Dynamiikkaprosessori (Applen `AUDynamicsProcessor`), joka tasoittaa voimakkaita ja hiljaisia kohtia. Se tarjoaa täyden ammattilaissäädinsetin – **kynnys, suhde/ilmavara, nousuaika, vapautus, ekspansio ja kompensointivahvistus** – **10 esiasetuksella**, jotka on viritetty todellisiin tilanteisiin: Voice / Podcast, Late Night, Movie Dialog, Streaming Match ja Maximum Loudness niiden joukossa.

### Crossfeed

Crossfeed saa kuulokekuuntelun kuulostamaan luonnollisemmalta sekoittamalla hieman vasenta kanavaa oikeaan ja päinvastoin, samalla tavalla kuin korvasi kuulevat oikeat kaiuttimet. Se on rakennettu tunnetun **Bauer stereophonic-to-binaural (bs2b)** -algoritmin päälle, ja siinä on säädettävissä **crossfeed-taso** ja **rajataajuus** sekä **6 esiasetusta**, mukaan lukien audiofiilien suosikkiasetukset *Chu Moy* ja *Jan Meier*. Se on erityisen hyvä vanhoissa, jyrkästi panoroiduissa 1960- ja 1970-lukujen stereomiksauksissa.

## Äänenvoimakkuuden normalisointi

Oletko koskaan koonnut soittolistan, jossa yksi kappale jyrisee ja seuraava on kuiskaus? Äänenvoimakkuuden normalisointi korjaa sen. Evermusic 8.7 käyttää **EBU R128 -äänekkyysmittausta** (samaa ITU-R BS.1770 -standardia, jota käytetään yleisradioinnissa ja suoratoistopalveluissa) mitatakseen kunkin kappaleen todellisen koetun äänekkyyden ja ohjatakseen sitä hellävaraisesti kohti tasaista tavoitetta.

Toisin kuin ReplayGain, se **ei** vaadi mitään tunnisteita tiedostoihisi eikä **muuta** ääntäsi. Se toimii reaaliajassa kaikessa, mitä soitat, mukaan lukien pilvivirrat ja live-radio, ja se nollautuu siististi, kun kelaat tai vaihdat kappaletta.

Neljä esiasetusta kattaa yleiset tilanteet:

- **Light** – hellävarainen tasoitus (tavoite −20 LUFS).
- **Standard** – oletus, suoratoiston tapainen äänekkyys (tavoite −16 LUFS, jopa +12 dB nostoa hiljaisille kappaleille).
- **Strong** – aggressiivinen sovitus hyvin sekalaisille kirjastoille (tavoite −14 LUFS).
- **Night** – hiljaisempi ja tasaisempi matalan äänenvoimakkuuden iltakuunteluun (tavoite −23 LUFS).

Sinun ei enää tarvitse tavoitella äänenvoimakkuutta kappaleiden välissä.

## Uudistettu taajuuskorjain

Evermusicin **10-kaistainen graafinen taajuuskorjain** sai täyden uudistuksen. Kaistat kattavat **32 Hz – 16 kHz** (32, 64, 125, 250, 500 Hz, 1, 2, 4, 8, 16 kHz), kukin säädettävissä **−12 dB:stä +12 dB:hen** hienoin 0,1 dB:n askelin, sekä **esivahvistin** −24 dB:stä +24 dB:hen leikkautumisen estämiseksi korostettaessa.

Uutta versiossa 8.7:

- **Uudet liukusäätimet** – tarkat, herkät säätimet, jotka omaksuvat iOS 26:n natiivin järjestelmäliukusäätimen ulkoasun ja **Liquid Glass** -materiaalin.
- **Nopeampi, sulavampi esiasetusten vaihto** – hyppää esiasetusten välillä välittömästi uudistetun vaakasuoran esiasetuspalkin (pystytila) ja pystysuoran esiasetussarakkeen (vaakatila) avulla.
- **Parempi asettelu vaakatilassa ja iPadilla** – liukusäätimet ja esiasetusvalitsin järjestyvät uudelleen hyödyntämään ylimääräisen leveyden sen sijaan, että ne ahtautuisivat puhelimen kokoiseen sarakkeeseen.
- **Omat esiasetukset** – luo ja tallenna omat käyräsi, järjestä ne uudelleen ja **tuo ja vie** esiasetuksia `.eqp`-tiedostoina siirtääksesi niitä laitteiden välillä tai jakaaksesi niitä.

Taajuuskorjain ajetaan natiivisti moottorissa (`AVAudioUnitEQ`), joten se vaikuttaa jokaiseen lähteeseen, ja se toimii myös AirPlayn, Chromecastin ja CarPlayn kautta siellä, missä tuettu.

## Uudelleenrakennettu toistomoottori

Konepellin alla Evermusic 8.7 pyörii **uudelleenrakennetulla suoratoistomoottorilla**, joka on rakennettu Applen `AVAudioEngine`-yksikön päälle mukautetulla renderöintiputkella. Juuri tämä tekee saumattoman luovutuksen, efektiketjun ja taajuuskorjaimen mahdolliseksi, ja se tekee myös arkitoistosta luotettavampaa.

- **Parannettu muototuki** – mukaan lukien **FLAC** (Core Audion kautta) ja **Ogg Vorbis** (`libvorbisfile`-kirjaston kautta), MP3:n, AAC:n, Apple Losslessin (ALAC), WAV:n, AIFF:n, AC-3:n, CAF:n ja muiden ohella.
- **Älykkäämpi puskurointi** – adaptiivinen esipuskuri skaalautuu yhteytesi mukaan, ja jatkuva rengaspuskuri syöttää ulostuloa, jotta lyhyet verkkokatkokset eivät muutu äänen katkeamisiksi.
- **Automaattinen palautuminen** – uudelleenpuskuroinnin tilakone sekä uudelleenyrityslogiikka viivytyksellä jatkavat toistoa siististi heikon signaalin hetken jälkeen sen sijaan, että kappale pysähtyisi.
- **Vähemmän keskeytyksiä** – sama moottori ajaa paikallisia tiedostoja, pilvivirtoja, mediapalvelimia ja internetradiota, joten toiminta on johdonmukaista kaikkialla.

## Nyt soi ja CarPlay

Näytöt, joita todella katsot kuunnellessasi – **lukitusnäyttö**, **CarPlay** sekä autosi tai kuulokkeidesi kaukosäädinpainikkeet – ovat tarkempia ja nopeampia versiossa 8.7.

- **Tarkempi Nyt soi -tieto.** Evermusic tallentaa soittimen tilan lukituksen alla ennen sen julkaisemista, joten otsikko, kulunut aika, kesto ja toisto/tauko-tila eivät voi koskaan olla ristiriidassa keskenään lukitusnäytöllä tai autossa. Puskurointi- ja lataustilat raportoidaan nyt oikein sen sijaan, että näytettäisiin "toistetaan" kappaleen vielä latautuessa.
- **Luotettavat kaukosäätimet.** Toista, tauko, seuraava, edellinen, kelaus, ohitus, satunnaistoisto, toisto ja toistonopeus reagoivat kaikki johdonmukaisesti kuulokepainikkeista, auton säätimistä ja lukitusnäytöltä, `MPRemoteCommandCenter`-yksikön ohjaamana.
- **Nopeampi CarPlay-kansikuva.** Albumin kansikuvat latautuvat nyt useita kertoja nopeammin pitkillä listoilla (eräkohtainen tahti laskettu 1,0 sekunnista 0,25 sekuntiin, ja ensimmäinen näkyvä näyttö latautuu välittömästi), ja ne näkyvät nyt iOS 26:n kompakteissa CarPlay-listariveissä, jotka aiemmin eivät näyttäneet kansikuvaa.
- **CarPlayn lajittelun ja vakauden korjaukset.** Nopeampi lajittelu suurissa kirjastoissa ja suojaus reunatapausten kaatumisia vastaan pitkiä listoja vieritettäessä.
- **Rajoitetut metatietopäivitykset.** Nyt soi- ja kaukosäädinkomentopäivitykset on rajoitettu, jotta nopeat muutokset eivät enää tulvi järjestelmää, mikä pitää lukitusnäytön ja CarPlayn säätimet reagoivina.

## Muut parannukset

- **Liquid Glass -muotoilun** hienosäätöjä koko sovelluksessa – läpikuultavat pinnat, sulavammat animaatiot ja viimeistellyt säätimet iOS:ssä, iPadOS:ssä ja macOS:ssä.
- **Uudet aloitusnäytön widgetit** parannellulla päivityslogiikalla, joka pitää ne synkronoituina kuluttamatta ylimääräistä akkua.
- Korjauksia tuoreisiin iOS-julkaisuihin.
- Lokalisointikorjauksia useilla kielillä.
- Monia pienempiä parannuksia sähköpostiesi ja App Store -arvostelujesi pohjalta.

## Miksi tällä päivityksellä on merkitystä

Evermusic 8.7 on rakennettu yhden ajatuksen ympärille: **musiikkisi tulisi kuulostaa parhaimmillaan, millä tahansa lähteellä.**

1. **Kokonaiset albumit, kuten oli tarkoitettu.** Aito saumaton toisto tarkoittaa, että live-setit, DJ-miksaukset ja konseptialbumit soivat vihdoin niin kuin taiteilija ne masteroi.
2. **Studio taskussasi.** Reverb, Delay, Distortion, Compressor, Crossfeed, uudistettu taajuuskorjain ja äänekkyyden normalisointi antavat sinulle todellisen hallinnan äänestäsi, eivät vain päälle/pois-kytkintä.
3. **Sama kokemus kaikkialla.** Paikalliset tiedostot, pilviasemat, mediapalvelimet ja internetradio kulkevat kaikki saman uudelleenrakennetun moottorin läpi, tarkan Nyt soi -näytön ja nopeamman CarPlayn kera.

## Hanki Evermusic 8.7

[**Lataa Evermusic App Storesta**](https://apps.apple.com/app/evermusic-offline-music-player/id885367198) tai päivitä App Storen sisältä. Evermusic on ilmainen lataus valinnaisilla sovelluksensisäisillä päivityksillä edistyneisiin ominaisuuksiin.

Jos pidät sovelluksesta, jätäthän arvion App Storeen – se auttaa aidosti. Onko sinulla palautetta tai törmäsitkö ongelmaan? Lähetä meille sähköpostia osoitteeseen **support@everappz.com**. Luemme jokaisen viestin.

## Usein kysytyt kysymykset

{{% ls-details title="Mitä uutta Evermusic 8.7:ssä on?" closed="true" %}}
Evermusic 8.7 lisää aidon saumattoman toiston, viisi studioääniefektiä (Reverb, Delay, Distortion, Compressor ja Crossfeed), EBU R128 -äänenvoimakkuuden normalisoinnin, uudistetun 10-kaistaisen taajuuskorjaimen omilla esiasetuksilla sekä tuonnilla ja viennillä, uudelleenrakennetun AVAudioEngine-suoratoistomoottorin parannetulla muototuella (mukaan lukien FLAC ja Ogg Vorbis), nopeamman ja tarkemman CarPlayn ja Nyt soi -näytön, Liquid Glass -muotoilun päivityksiä, päivitetyt aloitusnäytön widgetit sekä virhe- ja lokalisointikorjauksia.
{{% /ls-details %}}

{{% ls-details title="Onko Evermusicissa aito saumaton toisto?" closed="true" %}}
Kyllä. Evermusic 8.7:stä alkaen toisto on aidosti saumatonta: kappaleiden välissä ei ole taukoa, napsahdusta tai naksahdusta. Moottori esipuskuroi ja purkaa seuraavan kappaleen nykyisen soidessa ja luovuttaa vuoron ääninäytteiden välissä jatkuvassa rengaspuskurissa, joten siirtymä on kuulumaton. Se toimii paikallisten tiedostojen, pilvivirtojen ja mediapalvelinten kanssa, ja se on ihanteellinen live-albumeille, DJ-miksauksille ja konseptialbumeille.
{{% /ls-details %}}

{{% ls-details title="Mitä ääniefektejä Evermusic 8.7 sisältää?" closed="true" %}}
Viisi reaaliaikaista efektiä: **Reverb** (kaiku; 13 tilaesiasetusta, märkä/kuiva-sekoitus), **Delay/Echo** (10 esiasetusta viiveajalla, takaisinkytkennällä, alipäästöllä ja sekoituksella), **Distortion** (22 luonne-esiasetusta esivahvistuksella ja sekoituksella), **Compressor** (täysiverinen dynamiikkaprosessori kynnyksellä, suhteella, nousuajalla, vapautuksella, ekspansiolla ja kompensointivahvistuksella sekä 10 esiasetuksella) ja **Crossfeed** (Bauer bs2b -kuulokecrossfeed taso- ja rajataajuussäätimillä sekä 6 esiasetuksella). Jokainen efekti tulee huolellisesti koostettujen esiasetusten kanssa, ja omat asetuksesi muistetaan istuntojen välillä.
{{% /ls-details %}}

{{% ls-details title="Mikä Crossfeed on ja miksi käyttäisin sitä?" closed="true" %}}
Crossfeed sekoittaa pienen, suodatetun määrän kumpaakin stereokanavaa toiseen, samalla tavalla kuin korvasi luonnostaan kuulevat oikeat kaiuttimet huoneessa. Kuulokkeissa tämä vähentää jyrkästi panoroitujen tallenteiden liioiteltua, "pään sisällä" -erottelua ja tekee pitkästä kuuntelusta mukavampaa. Evermusic käyttää tunnettua Bauer stereophonic-to-binaural (bs2b) -algoritmia ja sisältää esiasetuksia kuten Chu Moy ja Jan Meier. Se on erityisen tehokas vanhoissa 1960- ja 1970-lukujen stereomiksauksissa.
{{% /ls-details %}}

{{% ls-details title="Miten äänenvoimakkuuden normalisointi toimii Evermusicissa?" closed="true" %}}
Evermusic 8.7 mittaa kunkin kappaleen koetun äänekkyyden EBU R128 -standardilla (ITU-R BS.1770) reaaliajassa ja säätää tasoa hellävaraisesti kohti tasaista tavoitetta, jotta kappaleiden äänenvoimakkuus ei hyppää. Se ei vaadi ReplayGain-tunnisteita eikä muuta tiedostojasi. Käytettävissä on neljä esiasetusta – Light (−20 LUFS), Standard (−16 LUFS), Strong (−14 LUFS) ja Night (−23 LUFS) – ja normalisointi nollautuu siististi, kun kelaat tai vaihdat kappaletta.
{{% /ls-details %}}

{{% ls-details title="Onko Evermusicin äänenvoimakkuuden normalisointi sama asia kuin ReplayGain?" closed="true" %}}
Se saavuttaa saman tavoitteen – tasaisen äänekkyyden kappaleiden välillä – mutta toimii eri tavalla. ReplayGain nojaa tiedostojesi sisään tallennettuihin äänekkyystunnisteisiin. Evermusicin normalisoija mittaa äänekkyyden livenä EBU R128:lla, joten se toimii millä tahansa lähteellä, mukaan lukien pilvivirrat ja internetradio, silloinkin kun tiedostoissa ei ole lainkaan tunnisteita.
{{% /ls-details %}}

{{% ls-details title="Kuinka monta kaistaa Evermusicin taajuuskorjaimessa on, ja voinko tehdä omia esiasetuksia?" closed="true" %}}
Evermusicin taajuuskorjain on 10-kaistainen graafinen taajuuskorjain, joka kattaa 32 Hz – 16 kHz, kukin kaista säädettävissä −12 dB:stä +12 dB:hen 0,1 dB:n askelin ja esivahvistin −24 dB:stä +24 dB:hen. Se sisältää valmiit esiasetukset, antaa sinun luoda ja tallentaa omia esiasetuksia ja tukee esiasetusten tuontia ja vientiä .eqp-tiedostoina, jotta voit siirtää tai jakaa niitä laitteiden välillä.
{{% /ls-details %}}

{{% ls-details title="Mikä muuttui Evermusic 8.7:n taajuuskorjaimessa?" closed="true" %}}
Taajuuskorjain uudistettiin uusilla, tarkemmilla liukusäätimillä, jotka omaksuvat iOS 26:n järjestelmäliukusäätimen ja Liquid Glassin ulkoasun, nopeammalla ja sulavammalla esiasetusten vaihdolla sekä paremmalla asettelulla vaakatilassa ja iPadilla (vaakasuora esiasetuspalkki pystytilassa ja pystysuora esiasetussarake vaakatilassa). Omia esiasetuksia ja .eqp-tuontia/vientiä tuetaan.
{{% /ls-details %}}

{{% ls-details title="Tukeeko Evermusic 8.7 FLAC- ja Ogg Vorbis -muotoja?" closed="true" %}}
Kyllä. Uudelleenrakennettu moottori toistaa FLAC- (Core Audion kautta) ja Ogg Vorbis -muotoja (libvorbisfile-kirjaston kautta), MP3:n, AAC:n, Apple Losslessin (ALAC), WAV:n, AIFF:n, AC-3:n, CAF:n ja muiden ohella, paikallisista tiedostoista, pilviasemilta ja mediapalvelimilta.
{{% /ls-details %}}

{{% ls-details title="Mikä parani CarPlayssa ja lukitusnäytöllä?" closed="true" %}}
CarPlayn albumikansikuvat latautuvat useita kertoja nopeammin pitkillä listoilla ja näkyvät nyt iOS 26:n kompakteissa listariveissä, jotka aiemmin eivät näyttäneet niitä lainkaan. Nyt soi -tieto lukitusnäytöllä ja CarPlayssa on tarkempi – otsikko, kulunut aika, kesto ja toisto/tauko-tila tallennetaan yhdessä, jotta ne eivät voi olla ristiriidassa, ja puskurointitilat raportoidaan oikein. Kaukosäätimet (toista, tauko, seuraava, edellinen, kelaus, satunnaistoisto, toisto, nopeus) reagoivat luotettavasti kuulokkeista ja autosta, ja CarPlayn lajittelu suurissa kirjastoissa on nopeampaa.
{{% /ls-details %}}

{{% ls-details title="Toimivatko ääniefektit ja taajuuskorjain pilvisuoratoiston ja CarPlayn kanssa?" closed="true" %}}
Kyllä. Efektit, taajuuskorjain ja äänenvoimakkuuden normalisointi ajetaan natiivisti toistomoottorin sisällä, joten ne vaikuttavat kaikkeen, mitä Evermusic soittaa – paikallisiin tiedostoihin, pilviasemiin, mediapalvelimiin ja internetradioon – ja ne toimivat edelleen CarPlay-toiston aikana sekä, siellä missä tuettu, AirPlayn ja Chromecastin kautta.
{{% /ls-details %}}

{{% ls-details title="Onko Evermusic 8.7 -päivitys ilmainen, ja mitä laitteita se tukee?" closed="true" %}}
Kyllä. Evermusic on ilmainen lataus App Storesta, ja 8.7 on ilmainen päivitys olemassa oleville käyttäjille, valinnaisilla sovelluksensisäisillä päivityksillä edistyneisiin ominaisuuksiin. Se toimii iPhonella, iPadilla ja Macilla. CarPlay vaatii CarPlay-yhteensopivan ajoneuvon tai pääyksikön.
{{% /ls-details %}}
