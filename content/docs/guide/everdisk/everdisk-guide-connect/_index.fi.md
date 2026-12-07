---
title: "Yhdistä laitteesi"
date: 2026-08-20
description: "Vaiheittaiset ohjeet Everdisk-langattomaan asemaan yhdistämiseen: katso älytelevisiosta DLNAn kautta, avaa tiedostosi missä tahansa verkkoselaimessa, liitä laitteesi verkkoasemaksi Finderissa, Windowsissa tai Linuxissa WebDAVin tai SMB:n kautta (valinnaisella SMB3/AES-salauksella), yhdistä tiedostosovelluksia FTP:n kautta ja siirrä USB-kaapelilla Maciin ilman Wi-Fiä."
keywords: ["yhdistä Everdiskiin", "suoratoisto TV DLNA", "avaa tiedostot selaimessa", "liitä verkkoasema Finder", "WebDAV Windows Linux", "FTP tiedostosovellus", "USB-kaapeli siirto Mac", "yhdistä iPhone tietokoneeseen", "verkkoasema iPhone"]
tags: ["everdisk", "guide", "connect"]
readingTime: 11
---


Kun napautat **KÄYNNISTÄ** [Jakaminen](/docs/guide/everdisk/everdisk-guide-sharing)-näytöllä, muut laitteet voivat yhdistyä tiedostoihisi viidellä eri tavalla. Valitse tapa, joka sopii laitteelle, jota haluat käyttää. Kaikissa tapauksissa tarvitsemasi tarkka **osoite** näkyy Jakaminen-näytön **Miten yhdistät** -osiossa.

> Molempien laitteiden on oltava **samassa Wi-Fi-verkossa** - tai Macin tapauksessa yhdistettynä **USB-kaapelilla** (katso viimeinen osio).

## Katso televisiosta (DLNA)

Käytä tätä näyttääksesi kuvia, videoita ja musiikkia älytelevisiossa tai mediasoittimessa.

1. Varmista kohdassa **Asetukset -> Jakaminen -> Yhteydet**, että **Televisio ja mediakeskus** on päällä (se on oletuksena päällä).
2. Napauta Jakaminen-näytöllä **KÄYNNISTÄ**.
3. Avaa televisiossasi sen sisäänrakennettu mediasoitin tai mediapalvelinsovellus (se voi olla nimeltä Media Player, SmartShare, AllShare tai vastaava).
4. Laitteesi ilmestyy mediapalvelinten listaan nimellään (esimerkiksi "Speedy-Hare"). Valitse se.
5. Selaa jaettuja kuviasi, videoitasi ja musiikkiasi ja aloita toisto. Esikatselukuvat ilmestyvät automaattisesti.

Huomioita:

- DLNA:ta ei voi suojata salasanalla, joten tämä yhteys on avoin kaikille samassa Wi-Fi-verkossa oleville sen ollessa päällä.
- Jos video ei toistu vanhemmassa televisiossa, laske videon laatua kohdassa **Asetukset -> Jakaminen -> Videot**, jotta Everdisk muuntaa sen yhteensopivampaan muotoon.

## Avaa verkkoselaimessa (HTTP)

Käytä tätä jakaaksesi tiedostoja kenelle tahansa, jolla on verkkoselain - mitään sovellusta ei tarvitse asentaa.

1. Varmista kohdassa **Asetukset -> Jakaminen -> Yhteydet**, että **Selain** on päällä.
2. Napauta **KÄYNNISTÄ**.
3. Kopioi Jakaminen-näytöltä **Selain**-osoite (tai näytä sen QR-koodi).
4. Avaa toisessa puhelimessa, tabletissa tai tietokoneessa mikä tahansa verkkoselain (Safari, Chrome, Edge, Firefox) ja syötä kyseinen osoite.
5. Sivu avautuu jaettujen tiedostojesi kera.

Selaimessa toinen henkilö voi:

- Vaihdella **luettelo**- ja **ruudukko**-näkymien välillä ja lajitella nimen, päivämäärän tai koon mukaan.
- Nähdä oikeat **esikatselukuvat** kuville, videoille, PDF-tiedostoille ja musiikin kansikuville.
- Avata kuvan koko näytölle **galleriaan**, jossa on pyyhkäisy, nipistyszoomaus ja diaesitys.
- Toistaa musiikkia sisäänrakennetussa **soittimessa**, jossa on jono, satunnaistoisto ja uusinta.
- **Lataa** minkä tahansa tiedoston tai ladata koko kansion (tai useita valittuja kohteita) yhtenä **Archive.zip**-tiedostona.
- **Lähetä** tiedostoja takaisin laitteellesi - vain jos otit käyttöön **Tiedostojen muokkaus** (katso [Käyttö ja yksityisyys](/docs/guide/everdisk/everdisk-guide-access)).

## Käytä verkkoasemana (WebDAV)

Käytä tätä saadaksesi laitteesi näkymään tavallisena levynä Macilla, Windows-PC:llä tai Linux-koneella, jotta voit vetää tiedostoja molempiin suuntiin.

**Macilla (Finder)**

1. Varmista kohdassa **Asetukset -> Jakaminen -> Yhteydet**, että **Tietokone** on päällä.
2. Napauta **KÄYNNISTÄ** ja merkitse muistiin **Tietokone (WebDAV)** -osoite.
3. Valitse Finderissa **Siirry -> Yhdistä palvelimeen** (tai paina **⌘K**).
4. Syötä WebDAV-osoite tarkalleen sellaisena kuin se näkyy ja napsauta **Yhdistä**.
5. Syötä käyttäjätunnus ja salasana, jos asetit sellaisen, tai yhdistä vieraana.
6. Laitteesi avautuu kuin mikä tahansa muu verkkoasema. Vedä tiedostoja sisään tai ulos.

**Windowsilla**

1. Avaa **Resurssienhallinta**, napsauta hiiren oikealla painikkeella **Tämä tietokone** ja valitse **Lisää verkkosijainti** (tai määritä verkkoasema).
2. Syötä Everdiskissä näkyvä WebDAV-osoite.
3. Syötä käyttäjätunnus ja salasana, jos asetit sellaisen.

**Linuxilla**

1. Avaa tiedostonhallintasi ja valitse **Yhdistä palvelimeen** (tai käytä `davs://` / `dav://`).
2. Syötä Everdiskissä näkyvä WebDAV-osoite.

Se, onko yhteys vain luku vai kaksisuuntainen, riippuu **Tiedostojen muokkaus** -asetuksesta. Kun se on päällä, voit kopioida tiedostoja laitteellesi sekä nimetä uudelleen tai poistaa niitä; kun se on pois päältä, asema on vain luku.

## Yhdistä SMB:n kautta (salattu verkkoasema)

SMB on verkkoasema Macille, Windowsille ja Linuxille, joka rakentuu näissä järjestelmissä jo olevan tiedostojen jakamisen varaan, joten laitteesi näkyy tavallisena verkkoasemana - ja se on ainoa yhteys, jonka voit salata.

1. Varmista kohdassa **Asetukset -> Jakaminen -> Yhteydet**, että **Tietokone (lisäasetukset)** (SMB-yhteys) on päällä.
2. Napauta **KÄYNNISTÄ** ja merkitse muistiin **SMB**-osoite, joka näyttää tällaiselta: `smb://192.168.1.20:4455/Share`.
3. Yhdistä tietokoneeltasi:
   - **Mac:** laitteesi ilmestyy omana kohteenaan **Finderin sivupalkkiin** kohtaan **Sijainnit** (Verkko) - napsauta vain sitä ja kirjaudu sisään. Yhdistääksesi käsin valitse **Siirry -> Yhdistä palvelimeen** (**⌘K**) ja syötä osoite.
   - **Windows:** avaa **Resurssienhallinta**, napsauta hiiren oikealla **Tämä tietokone** ja valitse **Lisää verkkoasema**, syötä sitten `\\<address>\Share` käyttäen Jakaminen-näytöltä saatavaa isäntää ja jaon nimeä (tai kirjoita `smb://`-osoite osoitepalkkiin).
   - **Linux:** valitse tiedostonhallinnassasi **Yhdistä palvelimeen** ja syötä osoite.
4. Syötä käyttäjätunnus ja salasana, jos asetit sellaisen, tai yhdistä vieraana.
5. Jaon nimi on **Share**. Kun **Tiedostojen muokkaus** on päällä, voit kopioida tiedostoja molempiin suuntiin; kun se on pois päältä, se on vain luku.

**Ota salaus käyttöön (suositeltavaa Wi-Fissä, johon et luota)**

SMB on ainoa Everdisk-yhteys, jonka voi salata. Suojataksesi jokaisen siirron **SMB3-salauksella (AES)**:

1. Aseta kohdassa **Asetukset -> Jakaminen -> Käyttöoikeus** **Käyttäjätunnus** ja **Salasana** - salatut yhteydet eivät voi olla nimettömiä.
2. Ota kohdassa **Asetukset -> Jakaminen** käyttöön **Vaadi SMB-salaus**.
3. **PYSÄYTÄ** ja **KÄYNNISTÄ** jakaminen uudelleen, jotta muutos tulee voimaan.

Asiakkaasi on tuettava SMB3:a - Finderin nykyaikaisella Macilla tai **Windows 10:n tai uudemman**. SMB-salaus on Premium-ominaisuus.

## Yhdistä tiedostosovellus (FTP)

Käytä tätä tiedostonhallinta- ja siirtosovelluksille, jotka puhuvat FTP:tä (esimerkiksi FileZilla tai Cyberduck tietokoneella).

1. Varmista kohdassa **Asetukset -> Jakaminen -> Yhteydet**, että **Muut sovellukset ja laitteet** on päällä.
2. Napauta **KÄYNNISTÄ** ja merkitse muistiin **FTP**-osoite.
3. Lisää FTP-sovelluksessasi uusi yhteys käyttämällä kyseistä osoitetta.
4. Syötä käyttäjätunnus ja salasana, jos asetit sellaisen, tai jätä ne tyhjiksi nimetöntä pääsyä varten.

## Siirrä USB-kaapelilla (Mac, ei Wi-Fiä tarvita)

Käytä tätä, kun Wi-Fiä ei ole tai kun haluat nopeimman ja yksityisimmän siirron. Se toimii vain **Macin** kanssa.

1. Kytke iPhone tai iPad Maciin tavallisella latauskaapelilla.
2. Jos laite kysyy, napauta **Luota tähän tietokoneeseen**.
3. Napauta Everdiskissä **KÄYNNISTÄ**. Esiin tulee **Nopea yhteys käytettävissä** -huomautus, ja Jakaminen-näyttö näyttää lisäosoitteen **Kaapeliyhteys**-merkinnällä, joka päättyy muotoon `.local`.
4. Avaa Macilla Finder -> **Siirry -> Yhdistä palvelimeen** (**⌘K**) ja syötä kyseinen `.local`-osoite (se toimii sekä Selain- että Tietokone-yhteyksissä).
5. Laitteesi avautuu kaapelin kautta - nopeammin kuin Wi-Fin kautta, eivätkä tiedot koskaan kulje reitittimen tai internetin läpi.

Huomioita:

- Käytä **`.local`-nimeä**, ei IP-osoitetta (IP-osoitteet toimivat vain Wi-Fin kautta), äläkä koskaan `localhost`.
- Kaapelipolku on **vain Macille**. Windows-PC:iden ja Android-laitteiden on käytettävä Wi-Fiä.
- Voit myös vetää tiedostoja Everdisk-kansioon käyttämällä Finderia Macilla tai Apple Devices -sovellusta (tai iTunesia) Windowsissa iOS:n vakiotiedostonjaon kautta.

## Seuraavat vaiheet

- [Käyttö ja yksityisyys](/docs/guide/everdisk/everdisk-guide-access) - lisää salasana, salli lataukset, estä laite.
- [Kuvat, musiikki ja video](/docs/guide/everdisk/everdisk-guide-media) - jaa koko kirjastosi ja aseta laatu.
- [Yhdistä palvelimiin](/docs/guide/everdisk/everdisk-guide-devices) - pääse muihin laitteisiin Everdiskistä.
