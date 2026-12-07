---
title: "Musiikkikirjasto"
date: 2020-02-01
description: "Opi rakentamaan, järjestämään ja synkronoimaan musiikkikirjastosi Flacboxissa iPhone-, iPad- ja Mac-laitteilla. Lisää kappaleita manuaalisesti tai synkronoi pilvipalveluista, hallinnoi metatietoja, albumikuvia, soittolistoja, suosikkeja, äskettäin kuunneltuja ja kirjanmerkkejä. Sisältää Hi-Res-äänituen, MusicBrainz-tunniste-editorin, online- ja offline-synkronoinnin sekä personointivaihtoehtoja."
keywords: [
  "Flacbox musiikkikirjasto", "synkronoi musiikkia pilvestä", "järjestä musiikin metatietoja",
  "muokkaa äänitunnisteita Flacbox", "offline-musiikin synkronointi", "tuo paikallista musiikkia",
  "Flacbox soittolistan hallinta", "albumikuvan haku Flacbox",
  "musiikin metatiedot iPhone", "Flacbox sovelluksen opas",
  "Flacbox MusicBrainz", "Flacbox tunnisteiden normalisointi",
  "Flacbox hi-res musiikkikirjasto", "Flacbox FFmpeg kirjasto",
  "Flacbox solo-albumit", "Flacbox säveltäjänäkymä"
]
tags: ["musiikki", "opas", "flacbox", "kirjasto"]
readingTime: 11
---


Musiikkikirjastosi hallinta on helppoa Flacboxilla, jossa voit vaivattomasti järjestää kaikki kappaleesi — paikalliset FLAC, ALAC, DSD, MP3, M4A, OGG, WMA, APE ja kymmeniä muita formaatteja — yhteen hakukelpoiseen kokoelmaan. Musiikkikirjaston rakentamiseen on kaksi vaihtoehtoa: manuaalinen lisääminen (valitset itse tarkalleen, mitä lisätään) tai automaattinen synkronointi (Flacbox skannaa määritetyt pilvikansiot ja lisää uudet tiedostot automaattisesti, kun niitä ilmestyy).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Musiikkikirjaston Albumit-näkymä" image="/docs/guide/flacbox/img/media-library-albums.webp" >}}
{{< /cards >}}

## Manuaalinen Lisääminen

Lisätäksesi kappaleita manuaalisesti napauta **Lisää musiikkia** -kuvaketta vasemmassa yläkulmassa ja valitse kansioita tai tiedostoja yhdistetystä pilvitallennuspalvelusta tai laitteellasi olevista tiedostoista. Kun lisäät kappaleita kirjastoon, niistä luodaan vain linkit — varsinaiset tiedostot pysyvät alkuperäisissä sijainneissaan, mikä säästää arvokasta tallennustilaa. Jos haluat kappaleet saataville offline-tilassa, voit käyttää asetusvalikon Lataa-toimintoa tai ottaa offline-tilan käyttöön soittolistoille ja kappalekokoelmille.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Lisää Kappaleita Musiikkikirjastoon" image="/docs/guide/flacbox/img/library-add-songs.webp" >}}
{{< /cards >}}

Mac-versiossa voit myös vetää ja pudottaa tiedostoja kirjastoon, tai käyttää **Avaa tiedostot...** / **Avaa kansio...** järjestelmän tiedostovalitsimesta iPhonella ja iPadilla.

## Jatka Toistoa

Palauta äänisoittimen jono viimeisestä tallennetusta sijainnista, jos tämä ominaisuus on käytössä sovelluksen asetuksissa. Parhaan kokemuksen saat ottamalla käyttöön sekä **Tallenna toistojono** että **Tallenna toistopaikka** kohdassa Asetukset → Äänisoitin → Yleinen. Kun ne ovat käytössä, **Jatka toistoa** -painike näkyy jokaisen kansio-, albumi-, esittäjä-, genre- ja soittolistanäytön yläreunassa. Napauta sitä palataksesi suoraan siihen kappaleeseen ja kohtaan, johon viimeksi jäit.

## Sijainnit

Kaikki kirjastosi kappaleet on huolellisesti ryhmitelty lähdetyypin ja musiikin tunnisteiden mukaan. Voit suodattaa kappaleita sijainnin mukaan käyttämällä **Lisää toimintoja** -painiketta oikeassa yläkulmassa ja valitsemalla **Suodatin**.

### Verkkotiedostot

Tässä osiossa näkyy musiikki yhdistetyistä pilvitallennuspalveluistasi. Täällä olevat kappaleet suoratoistetaan tarvittaessa; ne eivät vie paikallista tallennustilaa, ennen kuin lataat ne erikseen tai otat offline-tilan käyttöön.

### Tiedostot Tässä Sovelluksessa

Täältä löydät offline-toistoon saatavilla olevan musiikin paikallisista tiedostoistasi. Tähän kuuluvat sovelluksen Asiakirjat-hakemiston tiedostot — kaikki, mitä olet ladannut, siirtänyt Wi-Fi Driven kautta tai tuonut Finderin tiedostonjaon avulla.

### Tiedostot Tässä iPhonessa / iPadissa / Macissa

Tämä kategoria sisältää laitteeltasi sovellukseen tuodun musiikin, joka on lisätty **Avaa tiedostot...** -järjestelmädialogin kautta. Alkuperäiset tiedostot pysyvät alkuperäisessä sijainnissaan; Flacbox säilyttää niihin vain linkin.

## Kategoriat

Kun lisäät kappaleita musiikkikirjastoosi, sovellus lukee automaattisesti niiden äänitunnisteet ja järjestää ne kategorioihin, kuten Kappaleet, Toistamattomat kappaleet, Albumit, Albumin esittäjät, Esittäjät, Genret ja Säveltäjät.

## Tunnisteiden Ryhmittely

Nämä kategoriat auttavat järjestämään kappaleesi musiikkitunnisteiden mukaan. Kun lisäät kappaleita musiikkikirjastoon, sovellus lukee niiden metatiedot ja ryhmittelee ne näihin kategorioihin. Jos et näe kaikkia albumejasi, varmista, että sovellus on skannannut jokaisen kappaleen. Voit tarkistaa skannauksen edistymisen kohdassa Asetukset → Kirjasto → Metatietojen tarkistus → Kirjastossa käsitellyt tiedostot. Paikallisille tiedostoille voit myös skannata offline-kansiot uudelleen kohdassa Asetukset → Kirjasto → Paikallisen tallennustilan tarkistaminen → Paikallisten kansioiden skannaus → Aloita skannaus. Kun metatietolukija on suorittanut kaikki toiminnot, näet musiikkikirjastossasi seuraavat kategoriat:

- **Kappaleet** — kaikki kappaleet ryhmiteltyinä TRACK_TITLE-tunnisteen mukaan. Voit tarkistaa lajittelujärjestyksen oikean yläkulman Lisää toimintoja -valikosta.
- **Toistamattomat kappaleet** — kaikki kappaleet, joita ei ole koskaan toistettu.
- **Albumit** — kappaleet ryhmiteltyinä ALBUM_NAME-tunnisteen mukaan, esittäjä-, albumin esittäjä- ja säveltäjätunnisteista riippumatta. Jos sinulla on useita samannimisiä albumeja eri esittäjiltä, harkitse alla kuvattua Eksklusiiviset albumit -lajittelua.
- **Albumin esittäjät** — kappaleet ryhmiteltyinä vain ALBUM_ARTIST_TAG-tunnisteen mukaan. Hyödyllinen kokoelmien ja yhteistöiden pitämiseksi selkeästi erillään soolotuotannosta.
- **Esittäjät** — kappaleet ryhmiteltyinä vain ARTIST_TAG-tunnisteen mukaan.
- **Genret** — kappaleet ryhmiteltyinä GENRE-tunnisteen mukaan.
- **Säveltäjät** — kappaleet ryhmiteltyinä COMPOSER-tunnisteen mukaan — korvaamaton klassisen musiikin kirjastoissa, joissa säveltäjä on tärkein selausperuste.

## Suosikit

Voit merkitä kappaleita suosikeiksi äänisoittimen näytöllä tai asetusvalikon kautta. Suosikit näkyvät omassa osiossaan, joten löydät ne yhdellä napautuksella.

## Viimeisimmät

Tässä osiossa näkyvät kaikki äskettäin toistetut kappaleet. Voit määrittää, montako kohdetta viimeisimpien luettelossa säilytetään, kohdassa Asetukset → Kirjasto → Viimeisimmät → Listan kohteiden määrä, ja viedä luettelon M3U / CSV / TXT -muodossa kuunteluhistoriasi varmuuskopioimiseksi.

## Kirjanmerkit

Voit luoda äänikirjanmerkkejä kappaleen soidessa ja hallita niitä tällä näytöllä — täydellinen äänikirjoille, pitkille mikseille, luennoille tai vaikkapa suosikkikappaleen kertosäkeen merkitsemiseen. Yksityiskohtaiset ohjeet äänikirjanmerkkien käyttöön ovat saatavilla [täällä](/docs/guide/evermusic/evermusic-guide-music-library).

## Ylätyökalupalkki

Navigointipalkin alapuolella sijaitseva ylätyökalupalkki tarjoaa useita käteviä toimintoja: Etsi, Toista kaikki, Sekoita kaikki ja Jatka toistoa. Voit tuoda työkalupalkin näkyviin tai piilottaa sen yksinkertaisella alaspäin pyyhkäisyllä.

## Haku

Hakuominaisuuden avulla löydät tietyn kappaleen, esittäjän, albumin tai genren musiikkikirjastostasi. Hakunäytössä voit käyttää toimintoja Lajittele, Suodatin ja Ruudukko / Luettelo -näkymä. Haku toimii paikallisesti musiikkikirjaston tietokannassa, joten se toimii täysin offline-tilassa ja näyttää tulokset kirjoittaessasi.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Musiikkikirjaston Haku" image="/docs/guide/flacbox/img/media-library-search.webp" >}}
{{< /cards >}}

## Asetusvalikko

Jokaisella musiikkikirjastosi kappaleella on lisätoimintojen valikko, jonka saat auki napauttamalla kappaleen nimen vieressä olevaa kolmen pisteen painiketta. Toiminnot vaihtelevat sen mukaan, onko kyseessä yksittäinen kappale vai osa kokoelmaa.

### Yksittäisille Kappaleille

- **Toista seuraavaksi** — lisää kappaleen toistojonon alkuun.
- **Toista myöhemmin** — liittää kappaleen toistojonon loppuun.
- **Lisää soittolistalle** — lisää kappaleen soittolistaan.
- **Lisää suosikkeihin** — merkitsee kappaleen suosikiksi nopeaa käyttöä varten.
- **Lataa** — tallentaa kappaleen paikallisiin tiedostoihin. Se näkyy **Paikalliset tiedostot** -välilehdellä ja **Tämän sovelluksen tiedostot** -osiossa.
- **Muokkaa äänitunnisteita** — avaa sisäänrakennetun äänitunnisteiden muokkaimen puuttuvien metatietojen korjaamiseen; huomaa, että tämä muuttaa tallennustilassasi olevaa kappaletta.
- **Näytä kansiossa** — näyttää kansion, johon äänitiedosto on tallennettu.
- **Näytä Finderissa** — Macilta tuoduille tiedostoille tämä toiminto näyttää kansion, jossa äänitiedosto sijaitsee Macillasi.
- **Avaa sovelluksessa** — vie äänitiedoston toiseen sovellukseen.
- **Poista pilvitallennuksesta** — poistaa tiedoston sekä musiikkikirjastosta että pilvitallennuksesta. **Tämä toiminto on peruuttamaton.**
- **Poista kirjastosta** — poistaa kappaleen musiikkikirjastostasi, mutta tiedosto säilyy tallennustilassa. Jos automaattinen synkronointi on käytössä ja tiedosto on etätallennustilassa, se ilmestyy kirjastoosi uudelleen synkronoinnin jälkeen.

### Kappalekokoelmille

Kappalekokoelmien, kuten albumien, esittäjien, genrejen tai säveltäjien, asetusvalikossa on seuraavat toiminnot.

- **Toista kaikki** — korvaa toistojonon valitun kokoelman kappaleilla.
- **Toista seuraavaksi** — lisää tämän kokoelman kappaleet toistojonon alkuun.
- **Toista myöhemmin** — liittää tämän kokoelman kappaleet toistojonon loppuun.
- **Lisää soittolistalle** — lisää tämän kokoelman kappaleet soittolistaan, ja voit myös luoda uuden soittolistan.
- **Ota offline-tila käyttöön** — lataa tämän kokoelman kappaleet paikallisiin tiedostoihin. Tiedostot näkyvät **Paikalliset tiedostot** -välilehdellä ja **Tämän sovelluksen tiedostot** -osiossa. Jos kokoelmaan lisätään palvelimella uusia kohteita, ne ladataan automaattisesti.
- **Muokkaa kuvaa** — vaihda kappalekokoelman albumikansi.
- **Lisää arkistoon** — pakkaa koko kokoelma yhdeksi ZIP-tiedostoksi helppoa varmuuskopiointia tai siirtoa varten (Premium-ominaisuus).
- **Vie luettelo** — vie kokoelma M3U-, CSV- tai TXT-muotoon käytettäväksi muissa soittimissa tai arkistoitavaksi.
- **Poista kirjastosta** — poistaa kappalekokoelman musiikkikirjastostasi. Tämä toiminto ei poista varsinaisia tiedostoja tallennustilasta. Jos automaattinen synkronointi on käytössä ja tiedostot ovat etätallennustilassa, ne ilmestyvät kirjastoosi uudelleen synkronoinnin jälkeen.

## Valintatila

Voit ottaa valintatilan käyttöön oikean yläkulman Lisää toimintoja -painikkeella. Tässä tilassa voit valita useita kappaleita kerralla ja suorittaa niille joukkotoimintoja — lisätä soittolistalle, merkitä suosikiksi, poistaa kirjastosta, ladata ja paljon muuta.

## Albumin Yksityiskohdat

Kun avaat Esittäjät-, Albumin esittäjät- tai Säveltäjät-osion, näet valitsimen Kappaleet / Kaikki albumit / Eksklusiiviset albumit / Sooloalbumit.

- **Kappaleet** — näyttää kaikki kappaleet, joiden äänitunnisteissa tämä esittäjä / albumin esittäjä / säveltäjä esiintyy.
- **Kaikki albumit** — näyttää kokoelma-albumit ja kaikki albumit, joilla esittäjä esiintyy lainkaan.
- **Eksklusiiviset albumit** — näyttää albumit, joilla kyseinen esittäjä on ainoa esittäjä kyseisellä albumin nimellä.
- **Sooloalbumit** — näyttää albumit, joilla näkyvät vain kyseisen esittäjän kappaleet, vaikka muilla esittäjillä olisi samanniminen albumi.

Tämä on erityisen hyödyllistä sekavien Various Artists -kokoelmien siistimisessä suurissa kirjastoissa.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Albumin Yksityiskohtanäyttö" image="/docs/guide/flacbox/img/media-library-album-details-screen.webp" >}}
{{< /cards >}}

## Asetukset

Napauta Lisää toimintoja → Asetukset määrittääksesi musiikkikirjastosi asetukset.

### Metatietojen tarkistus

Kun lisäät kappaleita kirjastoon, metatietolukija ryhtyy työhön. Tämä taustaprosessi lukee kappaleidesi kaikki metatiedot ja järjestää ne esittäjän, albumin, genren ja säveltäjän mukaan. Voit säätää metatietojen lukemisnopeutta, jotta tiedot latautuvat nopeammin — huomaa, että nopeampi lukeminen kuluttaa enemmän energiaa. Voit myös poistaa metatietolukijan kokonaan käytöstä ja näyttää tiedostonimet tunnistetietojen sijaan.

Tärkeää on, että metatietolukija päivittää vain musiikkikirjastosi metatietoja eikä muuta pilvitililläsi tai paikallisessa tallennustilassasi olevia tiedostoja. Jos haluat muokata äänitiedostojen metatietoja, voit tehdä sen sisäänrakennetulla tunnisteiden muokkaimella, jonka avaat asetusvalikon vastaavalla toiminnolla.

### Metatietolukijan käytettävissä olevat tilat

- **Poistettu käytöstä** — metatietolukija on pois päältä, ja äänitunnisteiden tietojen sijaan näytetään tiedostonimet.
- **Nykyinen kappale** — sovellus lukee metatiedot vain parhaillaan soivalle kappaleelle. Käytä tätä vaihtoehtoa, jos verkkoyhteytesi on hidas, jotta metatietolukija ei lähetä pilvipalvelimelle paljon pyyntöjä, jotka voivat aiheuttaa katkoja toistoon.
- **Toistojono** — sovellus lukee metatiedot kaikille äänisoittimen jonossa oleville kappaleille.
- **Kirjasto** — sovellus lukee metatiedot kaikille musiikkikirjaston kappaleille.

Kun **Taustaskannaus**-kytkin on päällä, metatietolukija jatkaa toimintaansa taustatilassa. Huomaa, että jos sovellus kuluttaa paljon energiaa äänentoiston aikana, iOS-käyttöjärjestelmä voi keskeyttää sen.

Jos sinulla on siis suuri musiikkikokoelma, metatietojen synkronointiin kannattaa käyttää sovelluksen työpöytäversiota. Sen jälkeen voit siirtää synkronoidun kirjaston työpöydältä mobiililaitteelle sovelluksen asetusten Varmuuskopiointi ja palautus -toiminnolla.

Kun **Normalisoi metatietojen koodaus** -vaihtoehto on käytössä, sovellus normalisoi automaattisesti kaikkien musiikkikirjaston kappaleiden metatietojen koodauksen. Tämä korjaa ongelmat, joissa äänitunnisteiden koodaus on rikki (esimerkiksi tiedostojen muokkaamisen jälkeen Windows-tietokoneella), ja estää virheellisten merkkien näkymisen kappaletiedoissa.

**Lataa metatiedot uudelleen** -toiminto merkitsee jokaisen musiikkikirjastosi tiedoston metatiedot puuttuviksi, jolloin metatietolukija päivittää jokaisen tietueen.

Napauta **Aloita metatietojen tarkistus** käynnistääksesi lukijan manuaalisesti. Toiminnon edistyminen näkyy alapuolella.

### Pilvitallennuksen tarkistus

Automaattinen online-musiikin synkronointi lisää kappaleita yhdistetyistä pilvipalveluista musiikkikirjastoon automaattisesti. Ota ominaisuus käyttöön siirtymällä kohtaan Asetukset → Kirjasto → Pilvitallennuksen tarkistus ja valitsemalla **Pilvikansiot**.

Kun tämä vaihtoehto on käytössä, sovellus skannaa kaikki valitut kansiot, tunnistaa tuetut äänitiedostot ja lisää ne saumattomasti kirjastoosi. Voit aloittaa tai lopettaa skannauksen napauttamalla **Aloita skannaus** tai **Pysäytä skannaus**.

Online-musiikin synkronointi toimii vain, kun sovellus on etualalla, joten suuren kirjaston synkronointi voi kestää jonkin aikaa. Nopeuttaaksesi prosessia pidä sovellus auki, kytke laite virtalähteeseen ja ota käyttöön Ikkuna → Estä näytön lukitus sovelluksen asetuksissa.

Vaihtoehtoisesti voit suorittaa online-musiikin synkronoinnin sovelluksen työpöytäversiossa ja siirtää musiikkikirjaston iOS-versioon Varmuuskopiointi ja palautus -toiminnolla.

Voit myös määrittää **Skannausväli**-asetuksella, kuinka usein pilvikansiot skannataan. Jos asetat välin arvoon Välittömästi, online-synkronointi käynnistyy aina, kun avaat sovelluksen.

### Offline-synkronointi

Synkronoidut offline-kansiot määritetään kohdassa Asetukset → Tiedostonhallinta, ja paikalliset kansiot skannataan kohdassa Asetukset → Kirjasto → Paikallisen tallennustilan tarkistaminen.

#### Synkronoidut offline-kansiot

Kun asetat pilvikansion saataville offline-tilassa (Lisää toimintoja -valikon kautta), se näkyy osiossa Paikalliset tiedostot → Offline-kansiot. Sovellus lataa sen sisällön laitteellesi. Jos teet kansioon muutoksia pilvessä — esimerkiksi lisäät, poistat tai päivität tiedostoja — sovellus havaitsee muutokset ja päivittää paikallisen kopion automaattisesti.

Tällä näytöllä voit käynnistää offline-kansioiden synkronoinnin manuaalisesti, näyttää offline-kansion sen yläkansiossa ja poistaa kansion offline-tilan käytöstä. Offline-tilan poistaminen käytöstä poistaa kaikki tiedostojen paikalliset kopiot laitteeltasi.

#### Offline-kansioiden synkronointiväli

Voit asettaa aikavälin sille, kuinka usein sovellus tarkistaa offline-kansiot muutosten varalta.

#### Paikallisten kansioiden skannaus

Napauta **Aloita skannaus** skannataksesi kaikki sovelluksen Asiakirjat-hakemistossa olevat paikalliset kansiot tuettujen äänitiedostojen löytämiseksi. Kaikki nämä paikalliset tiedostot lisätään saumattomasti musiikkikirjastoosi. Laitteellasi mutta tämän sovelluksen ulkopuolella olevat paikalliset tiedostot on lisättävä musiikkikirjastoon manuaalisesti, koska iOS:n / macOS:n tietoturvarajoitusten vuoksi sovelluksella ei ole pääsyä Asiakirjat-hakemistonsa ulkopuolisiin tiedostoihin.

#### Tärkeää

Offline-musiikin synkronointi kannattaa käynnistää säännöllisesti, jotta musiikkikirjastosi pysyy ajan tasalla paikallisten tiedostojesi kanssa.

### Personointi

Tässä osiossa voit määrittää musiikkikirjaston näytön tyylin mieltymystesi mukaan. Saatavilla on kaksi vaihtoehtoa: Yksinkertainen valikko ja Välilehtivalikko. Voit myös ottaa albumikansien näyttämisen albumin yksityiskohtanäytöissä käyttöön tai poistaa sen käytöstä.

### Albumikannet

Täällä voit määrittää, miten sovellus lataa ja tallentaa albumikuvat.

- **Verkkotyyppi** — valitse kansikuvien latauksiin Wi-Fi tai Wi-Fi ja mobiilidata.
- **Lataa verkkotiedostojen albumikannet** — kun käytössä, pilvitallennuksessa olevien tiedostojen upotetut albumikannet ladataan. Tämä voi kuluttaa lisää verkkodataa.
- **Etsi kansiosta** — kun käytössä ja kappaleella ei ole upotettua kansikuvaa, sovellus etsii samasta kansiosta JPEG- tai PNG-kuvia ja käyttää niitä albumikuvina.
- **Laatu** — valitse laitteellesi tallennettavien albumikansien laatu.
- **Näytä kansiossa** — avaa kansio, johon albumikannet on tallennettu välimuistiin, jotta voit hallita tai varmuuskopioida niitä.
- **Poista kaikki** — poista välimuistissa olevat albumikannet vapauttaaksesi tallennustilaa ja pakottaaksesi sovelluksen lataamaan ne uudelleen tarvittaessa.

Oletuksena sovellus tarkistaa kappaleistasi upotetut albumikannet ja näyttää ne, jos niitä on. Jos upotettuja albumikuvia ei ole ja **Etsi kansiosta** -vaihtoehto on käytössä, sovellus etsii yläkansiosta JPEG- tai PNG-kuvia ja käyttää niitä kaikkien kansion kappaleiden albumikuvina.

### Soittolistat

Voit ottaa käyttöön vaihtoehdon lisätä sama kappale soittolistaan kahdesti. Oletuksena tämä vaihtoehto on pois käytöstä.

### Viimeisimmät

Voit hallita äskettäin toistettujen kappaleiden luetteloasi.

- **Poista luettelo** — poista koko äskettäin toistettujen kappaleiden lista.
- **Listan kohteiden määrä** — aseta luettelossa näkyvien kohteiden määrä.
- **Vie luettelo** — vie äskettäin toistettujen kappaleiden luettelo M3U-, CSV- tai TXT-muotoon. Yksityiskohtaiset ohjeet ovat saatavilla [täällä](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Suosikit

Voit hallita suosikkikappaleidesi luetteloa.

- **Samanaikainen muokkaus** — kun käytössä, kappaleen lisääminen suosikkeihin lisää sen kerralla sekä musiikkikirjastoon että tiedosto-osioon.
- **Poista luettelo** — poista koko suosikkikappaleiden lista.
- **Vie luettelo** — kuten Viimeisimmissä, vie suosikkiluettelo M3U-, CSV- tai TXT-muotoon.

### Poista kirjasto

Tämä toiminto tyhjentää musiikkikirjaston tietokannan, mutta jättää musiikkitiedostosi tallennustilaan koskemattomiksi.

### Kohteita sivulla

Oletuksena sovellus käyttää sivutusta sisällön latausajan lyhentämiseksi ja suurten kirjastojen pitämiseksi nopeina. Voit kuitenkin poistaa tämän vaihtoehdon käytöstä ja antaa sovelluksen ladata kaikki saatavilla olevat tiedot kerralla. Avaa sovelluksen asetukset, vieritä alas kohtaan Personointi → Kohteita sivulla ja valitse Kaikki kohteet.
