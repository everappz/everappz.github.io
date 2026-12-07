---
title: "Käyttö ja yksityisyys"
date: 2026-08-20
description: "Pidä Everdisk-jakamisesi turvallisena: suojaa pääsy käyttäjätunnuksella ja salasanalla, salaa SMB-yhteys SMB3-salauksella (AES), hallitse voivatko yhdistetyt laitteet lähettää, nimetä uudelleen ja poistaa Tiedostojen muokkaus -asetuksella, estä tuntemattomat laitteet, valitse roskakori vai pysyvä poisto ja ymmärrä, miksi kaikki pysyy paikallisverkossasi."
keywords: ["Everdisk salasanasuojaus", "SMB-salaus", "SMB3 AES -salaus", "tiedostojen muokkaus kytkin", "estä laite", "estetyt laitteet", "poista tiedostot pysyvästi", "vain paikallisverkko", "yksityinen tiedostojen jako", "DLNA ei salasanaa", "verkon turvallisuus"]
tags: ["everdisk", "guide", "access", "privacy", "security"]
readingTime: 8
---


Everdisk pitää tiedostosi omassa verkossasi ja antaa sinulle yksinkertaiset säätimet siihen, kuka voi päästä niihin ja mitä he voivat tehdä. Löydät nämä säätimet kohdasta **Asetukset -> Jakaminen -> Käyttöoikeus** sekä muutaman niihin liittyvän asetuksen Tiedostonhallinnasta.

## Suojaa pääsy käyttäjätunnuksella ja salasanalla

Oletuksena kuka tahansa samassa verkossa oleva, jolla on osoitteesi, voi avata jaetut tiedostosi. Vaatiaksesi sisäänkirjautumisen:

1. Siirry kohtaan **Asetukset -> Jakaminen -> Käyttöoikeus**.
2. Syötä **Käyttäjätunnus** ja **Salasana**.
3. Nyt **Selain (HTTP)**-, **Tietokone (WebDAV)**-, **Tietokone (lisäasetukset) (SMB)**- ja **Muut sovellukset ja laitteet (FTP)** -yhteydet kysyvät nämä tiedot ennen kuin ne näyttävät tiedostosi.

Jätä molemmat kentät tyhjiksi avointa pääsyä varten. Salasanasi tallennetaan turvallisesti laitteen Keychainiin.

> **DLNA on aina avoin.** Televisio ja mediakeskus (DLNA) -yhteyttä ei voi suojata salasanalla, joten kun se on päällä, mikä tahansa samassa Wi-Fi-verkossa oleva laite voi selata jaettua mediaasi. Kytke se pois päältä, jos haluat vain suojattuja yhteyksiä, ja jaa vain verkoissa, joihin luotat.

## Salaa SMB-yhteys (SMB3 / AES)

Käyttäjätunnus ja salasana määräävät, **kuka** voi yhdistyä, mutta itse data kulkee useimmilla yhteyksillä yhä salaamattomana. **SMB on ainoa yhteys, jonka Everdisk voi salata**, mikä sekoittaa jokaisen siirron niin, ettei kukaan muu samassa verkossa voi lukea sitä.

Näin otat sen käyttöön:

1. Aseta **Käyttäjätunnus** ja **Salasana** kuten ylläkin - salatut yhteydet eivät voi olla nimettömiä.
2. Siirry kohtaan **Asetukset -> Jakaminen** ja ota käyttöön **Vaadi SMB-salaus**.
3. **PYSÄYTÄ** ja **KÄYNNISTÄ** jakaminen uudelleen, jotta muutos tulee voimaan.

Jokainen SMB-siirto on tämän jälkeen suojattu **SMB3-salauksella (AES)**. Yhdistävän laitteen on tuettava SMB3:a - Finderin nykyaikaisella Macilla tai **Windows 10:n tai uudemman**. Tämä on erinomainen valinta Wi-Fissä, johon et täysin luota. SMB-salaus on Premium-ominaisuus.

## Salli tai estä muokkaus (Tiedostojen muokkaus)

**Tiedostojen muokkaus** -kytkin määrää, voivatko yhdistetyt laitteet vain katsoa tiedostojasi vai myös muuttaa niitä.

- **Päällä** (oletus): yhdistetyt laitteet voivat **lähettää, nimetä uudelleen ja poistaa** jaettuja tiedostojasi - joten laitteesi toimii kuin oikea kaksisuuntainen verkkoasema.
- **Pois**: jaetut tiedostosi ovat **vain luku**. Muut voivat katsoa ja ladata, mutta eivät voi lisätä tai muuttaa mitään.

Sen kytkeminen päälle näyttää lyhyen varoituksen, koska se antaa muiden muokata tiedostojasi. Sillä on **Tärkeää**-merkintä ollessaan päällä.

## Estä laite

Jos näet laitteen, jota et tunnista:

1. Etsi se Jakaminen-näytöltä kohdasta **Yhdistetyt laitteet**.
2. Napauta sen lisätoiminnot-painiketta ja valitse **Estä tämä laite**.

Estetyt laitteet on listattu kohdassa **Asetukset -> Jakaminen -> Käyttöoikeus -> Estetyt laitteet**, jossa voit **poistaa eston** yhdestä tai valita **Poista kaikkien laitteiden esto**. Esto seuraa laitetta, vaikka sen verkko-osoite muuttuisi (Selain-, Tietokone- ja TV-yhteyksien osalta).

## Roskakori vs. pysyvä poisto

Kun tiedosto poistetaan - joko sinun toimestasi tiedostonhallinnassa tai yhdistetyn laitteen toimesta - se menee normaalisti palautettavaan **roskakoriin**, jotta voit saada sen takaisin.

Jos haluat tiedostojen poistuvan välittömästi ilman palautusmahdollisuutta, ota käyttöön **Poista tiedostot pysyvästi** kohdassa **Asetukset -> Tiedostonhallinta -> Poistetaan tiedostoja**. Tämä on oletuksena pois päältä. **Se vaikuttaa laitteen tiedostonhallintaan** ja **verkon yli tehtyihin poistoihin**; se ei muuta sitä, miten järjestelmän Kuvat-kirjasto tai Musiikki-kirjasto käsittelevät poistoa.

## Kaikki pysyy paikallisena

Everdisk jakaa vain **paikallisverkkosi** yli - mitään ei ladata internetiin eikä välissä ole pilvitiliä. Muutama asia kannattaa tietää:

- Everdisk tarvitsee iOS:n **Paikallisverkko**-luvan, jotta lähellä olevat laitteet löytävät sen. Jos tämä lupa on pois päältä, huomautus selittää, miten sen saa takaisin päälle iOS-asetuksissa.
- Parhaan yksityisyyden saavuttamiseksi jaa vain ollessasi **koti- tai yksityisessä Wi-Fi-verkossa**, johon luotat, ja ole varovainen julkisessa Wi-Fissä. Käyttäjätunnus ja salasana auttavat, mutta ne eivät korvaa luotettavaa verkkoa.
- **Kaikkein yksityisin vaihtoehto on USB-kaapeli Maciin** - data kulkee suoraan kaapelin kautta eikä koskaan kulje reitittimen tai internetin läpi. Katso [Yhdistä laitteesi](/docs/guide/everdisk/everdisk-guide-connect).

## Seuraavat vaiheet

- [Jakaminen](/docs/guide/everdisk/everdisk-guide-sharing) - valitse mitä jaat ja aloita jakaminen.
- [Asetukset](/docs/guide/everdisk/everdisk-guide-settings) - kaikki Käyttöoikeus- ja Tiedostonhallinta-asetukset yhdessä paikassa.
