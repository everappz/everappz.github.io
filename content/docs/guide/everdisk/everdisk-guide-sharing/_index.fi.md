---
title: "Jakaminen"
date: 2026-08-20
description: "Opi, miten jakaminen toimii Everdiskissä: napauta KÄYNNISTÄ ja muuta iPhone tai iPad langattomaksi asemaksi, valitse mitä jaat (tiedostot, kansiot, kuvat ja musiikki), pyöritä viittä palvelinta (DLNA, HTTP, WebDAV, SMB, FTP), salaa SMB-yhteys SMB3-salauksella (AES), lue yhteysosoitteet, näe kuka on yhdistettynä ja pidä jakaminen käynnissä Wi-Fin tai USB-kaapelin kautta."
keywords: ["Everdisk jakaminen", "langaton asema iPhone", "aloita jakaminen", "jaa tiedostoja iPhone", "jaa kuvia verkossa", "DLNA HTTP WebDAV FTP", "mitä jaetaan", "miten yhdistetään", "pidä sovellus auki", "Wi-Fi tai USB-kaapeli jakaminen"]
tags: ["everdisk", "guide", "sharing"]
readingTime: 9
---


**Jakaminen**-välilehti on Everdiskin sydän. Sieltä muutat iPhonen tai iPadin langattomaksi asemaksi, valitset tarkalleen mitä haluat jakaa ja saat osoitteet, joilla muut laitteet yhdistyvät. Tämä on ensimmäinen välilehti, jonka näet sovelluksen avatessasi.

## Aloita ja lopeta jakaminen

Jakaminen-näytön keskellä on suuri pyöreä painike.

- Napauta **KÄYNNISTÄ**, niin kaikki käytössä olevat palvelimesi tulevat verkkoon yhtä aikaa. Painikkeessa lukee **KÄYNNISTETÄÄN…** ja sen jälkeen **PYSÄYTÄ**, kun jakaminen on käynnissä.
- Napauta **PYSÄYTÄ**, niin kaikki poistuu jälleen verkosta. Yhdistetyt laitteet katkaistaan.

Jakamisen ollessa käynnissä valitsemasi tiedostot, kuvat ja musiikki ovat kaikkien samassa verkossa olevien laitteiden käytettävissä, kun ne yhdistyvät jollakin alla olevista viidestä tavasta.

> Jakaminen toimii vain sovelluksen ollessa auki. Katso **Pidä sovellus auki** tämän sivun lopusta selitys sille, miksi näin on ja miten pidät suuret siirrot käynnissä.

## Valitse mitä jaat

Ennen aloittamista napauta **Mitä jaetaan** -otsikkoa avataksesi kolme ryhmää. Voit jakaa niitä missä tahansa yhdistelmässä, ja sinun on valittava vähintään yksi asia ennen kuin jakaminen voi alkaa.

**Tiedostot ja kansiot**

- Sovelluksesi oma **Dokumentit**-kansio jaetaan oletuksena. Voit halutessasi lopettaa sen jakamisen.
- Napauta **Lisää kansio** jakaaksesi kansion mistä tahansa laitteeltasi, tai **Lisää tiedosto** jakaaksesi yksittäisiä tiedostoja.
- Jokaisella jaetulla kohteella on **Tiedot**-painike ja **Lopeta jakaminen** -painike.

**Kuvat ja videot**

- Ota käyttöön **Salli pääsy koko kuvakirjastoon** jakaaksesi koko kuva- ja videokirjastosi, tai
- Napauta **Lisää kuvia** ja poimi käsin vain ne kuvat ja videot, jotka haluat jakaa.

**Musiikki**

- Ota käyttöön **Salli pääsy koko musiikkikirjastoon** jakaaksesi koko musiikkikirjastosi, tai
- Napauta **Lisää kappaleita** jakaaksesi vain valitut kappaleet.
- Suojattuja (DRM) tai vain pilveen tallennettuja kappaleita ei voi jakaa.

Jos yrität aloittaa ilman mitään valittua, Everdisk näyttää **Ei mitään jaettavaa** -huomautuksen. Jos muutat jaettavaa jakamisen ollessa käynnissä, napauta **PYSÄYTÄ** ja sitten uudelleen **KÄYNNISTÄ** ottaaksesi muutoksen käyttöön.

## Viisi palvelinta

Everdisk jakaa saman sisällön viidellä tavalla yhtä aikaa. Jokainen niistä on suunniteltu erilaiselle laitteelle, ja jokaisen voi kytkeä päälle tai pois kohdassa **Asetukset -> Jakaminen -> Yhteydet**. Oletuksena kaikki viisi ovat päällä.

- **Televisio ja mediakeskus (DLNA)** - älytelevisioille ja mediasoittimille. Ne löytävät laitteesi itse ja näyttävät kuvasi, videosi ja musiikkisi esikatselukuvien kera.
- **Selain (HTTP)** - mille tahansa puhelimelle, tabletille tai tietokoneelle. Toinen henkilö avaa linkin verkkoselaimessa selatakseen ja ladatakseen tiedostojasi. Mitään ei tarvitse asentaa.
- **Tietokone (WebDAV)** - Macille, Windows-PC:lle tai Linux-koneelle. Laitteesi näkyy tavallisena verkkoasemana, joten voit vetää tiedostoja molempiin suuntiin.
- **Tietokone (lisäasetukset) (SMB)** - verkkoasema Macille, Windowsille ja Linuxille. Macilla se näkyy omana kohteenaan Finderin sivupalkissa; Windowsissa avaat sen Resurssienhallinnassa `smb://`-osoitteella. Se on ainoa yhteys, jonka voit **salata**, SMB3-salauksella (AES).
- **Muut sovellukset ja laitteet (FTP)** - tiedostosovelluksille ja tehokäyttäjille, jotka puhuvat FTP:tä.

Vaiheittaiset yhteysohjeet jokaiselle tyypille löydät sivulta [Yhdistä laitteesi](/docs/guide/everdisk/everdisk-guide-connect).

## Miten yhdistetään ja yhteysosoitteet

Kun napautat KÄYNNISTÄ, **Miten yhdistät** -osio näyttää kortin jokaiselle aktiiviselle palvelimelle ja tarkan **osoitteen**, joka syötetään toiseen laitteeseen. Jokainen osoite on helppo kopioida - napauta sitä kopioidaksesi, käytä **Jaa**-painiketta lähettääksesi sen tai napauta **tiedot (ⓘ)** -painiketta saadaksesi yksityiskohtaiset, protokollakohtaiset ohjeet.

- DLNA-kortti näyttää laitteen kuvausosoitteen, joka päättyy muotoon `/device-desc.xml` niitä soittimia varten, jotka sitä pyytävät.
- Kun laitteesi on kytketty Maciin kaapelilla, esiin tulee lisäosoite **Kaapeliyhteys**-merkinnällä, joka käyttää laitteesi `.local`-nimeä.

Voit myös avata osoitteen **QR-koodina**, jotta toisen laitteen kamera pääsee suoraan siihen.

## Yhdistetyt laitteet

**Yhdistetyt laitteet** -osio listaa reaaliajassa laitteet, jotka ovat parhaillaan yhdistettynä sinuun. Napauta lisätoiminnot-painiketta minkä tahansa laitteen vieressä ja valitse **Estä tämä laite**, jos et tunnista sitä. Estettyjä laitteita hallitaan kohdassa [Käyttö ja yksityisyys](/docs/guide/everdisk/everdisk-guide-access).

## Laitteesi nimi ja avatar

Jokaisella laitteella on ystävällinen nimi (kuten "Speedy-Hare") ja värillinen avatar. Tämä on nimi, jonka TV, tietokone tai muu sovellus näyttää laitteellesi verkossa, joten se on helppo erottaa. Voit luoda nimen ja avatarin uudelleen ilmaiseksi tai asettaa mukautetun nimen, kuvakkeen tai valokuva-avatarin Premiumilla. Katso [Asetukset](/docs/guide/everdisk/everdisk-guide-settings).

## Jakaminen Wi-Fin tai USB-kaapelin kautta

Jakaminen voi toimia kahdessa tilanteessa:

- **Wi-Fin kautta** - laitteesi ja muut laitteet ovat samassa Wi-Fi-verkossa.
- **USB-kaapelin kautta** - laitteesi on kytketty **Maciin** kaapelilla, vaikka Wi-Fiä ei olisi lainkaan. Tämä on nopeampaa kuin Wi-Fi ja toimii edelleen lentokoneessa, hotellissa tai lukitussa verkossa.

Jos käytettävissä ei ole Wi-Fiä eikä kaapelia, **KÄYNNISTÄ**-painike on pois käytöstä ja esiin tulee **Ei Wi-Fi-yhteyttä** -huomautus. Jos yhteys katkeaa jakamisen aikana, Everdisk lopettaa jakamisen automaattisesti ja ilmoittaa siitä. Napauta minkä tahansa näistä huomautuksista tiedot-painiketta saadaksesi täydellisen selityksen.

## Pidä sovellus auki

Koska iPhone tai iPad toimii palvelimena, **jakaminen toimii vain, kun Everdisk on auki näytöllä**. Jos suljet sovelluksen tai lukitset laitteen pitkäksi aikaa, järjestelmä voi keskeyttää sovelluksen ja jakaminen loppuu.

Suuria siirtoja varten:

- Pidä Everdisk auki ja etualalla.
- Kytke laitteesi virtalähteeseen.
- Aseta **Automaattilukitus** arvoon **Ei koskaan** iOS-asetuksissa siirron ajaksi.

Voit ottaa käyttöön **Ilmoita ennen yhteyden katkaisua** (kohdassa Asetukset -> Jakaminen), jotta Everdisk muistuttaa avaamaan sovelluksen uudelleen ennen kuin järjestelmä keskeyttää sen. Napauta tiedot-painiketta **Pidä sovellus auki** -bannerissa saadaksesi lisätietoja.

## Seuraavat vaiheet

- [Yhdistä laitteesi](/docs/guide/everdisk/everdisk-guide-connect) - yhdistä TV, tietokone, selain, puhelin tai USB-kaapeli.
- [Käyttö ja yksityisyys](/docs/guide/everdisk/everdisk-guide-access) - lisää salasana ja hallitse muokkausta.
- [Asetukset](/docs/guide/everdisk/everdisk-guide-settings) - kytke palvelimet päälle tai pois ja säädä laatua.
