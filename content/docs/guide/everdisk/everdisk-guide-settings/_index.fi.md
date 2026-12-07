---
title: "Asetukset"
date: 2026-08-20
description: "Täydellinen katsaus Everdiskin asetuksiin: laiteprofiili (nimi ja avatar), viisi yhteyspalvelinta, käytön hallinta, SMB-salaus (SMB3/AES), kuvien ja videoiden laatu, mukautetut portit, DLNA-esikatselukuvat, verkko- ja siirtovaihtoehdot, tiedostonhallinnan vaihtoehdot ja Premium."
keywords: ["Everdisk asetukset", "laitteen nimi avatar", "yhteyspalvelimet", "kuvan videon laatu", "mukautetut portit HTTP WebDAV FTP", "DLNA esikatselukuvat", "rinnakkaiset siirrot", "poista tiedostot pysyvästi", "esikatselukuvien välimuisti", "Everdisk Premium"]
tags: ["everdisk", "guide", "settings"]
readingTime: 12
---


**Asetukset**-välilehti ryhmittelee kaiken viiteen osaan - **Jakaminen**, **Verkko**, **Tiedostonhallinta**, **Katseluohjelmat** ja **Ulkoasu** - sekä Premiumiin, ilmoituksiin, ohjeeseen, palautteeseen ja lakilinkkeihin. Tämä sivu selittää Jakaminen-, Verkko- ja Tiedostonhallinta-asetukset yksityiskohtaisesti; **Katseluohjelmat** valitsee, mikä katseluohjelma avaa PDF-, Word-, taulukko-, esitys- ja OpenDocument-tiedostot, ja **Ulkoasu** asettaa vaalean/tumman tilan ja korostusvärin. Tämä sivu selittää jokaisen asetuksen ja sen oletusarvon.

## Premium

Asetusten yläosassa näet Premium-tilasi tai **Päivitä Premiumiin** -painikkeen. Everdisk on ilmainen käyttää muutamin rajoituksin; kertaostoksena tehtävä **Premium Lifetime** -hankinta poistaa ne. Katso [Premium](#premium-lifetime) tämän sivun lopusta.

## Jakamisasetukset

### Yleiset

- **Käynnistä laitteen jako automaattisesti** - aloita jakaminen heti, kun avaat sovelluksen. *(Premium.)*
- **Jaa Dokumentit-kansio** - jaa sovelluksen oma Dokumentit-kansio. Oletuksena päällä.
- **Ilmoita ennen yhteyden katkaisua** - muistuttaa sinua avaamaan sovelluksen uudelleen ennen kuin järjestelmä keskeyttää sen taustalla. Oletuksena pois päältä; kysyy ilmoituslupaa ensimmäisellä kerralla.

### Laiteprofiili

- **Laitteen nimi** - nimi, jonka muut laitteet näkevät sinulle verkossa. Napauta muokataksesi. *(Premium.)*
- **Laitteen avatar** - laitteesi kuvake ja taustaväri. Voit valita kuvakkeen, taustan liukuvärin tai käyttää toimintoa **Valitse avatar Kuvista**. *(Premium.)*
- **Luo uusi nimi ja avatar** ja **Luo uusi avatar** - saa uusi satunnainen nimi ja/tai avatar. *(Ilmainen.)*

### Käyttöoikeus

- **Käyttäjätunnus** ja **Salasana** - vaadi sisäänkirjautuminen Selain-, Tietokone- ja Muut sovellukset -yhteyksille.
- **Tiedostojen muokkaus** - anna yhdistettyjen laitteiden lähettää, nimetä uudelleen ja poistaa. Oletuksena päällä.
- **Estetyt laitteet** - hallitse estämiäsi laitteita.

Katso lisätietoja sivulta [Käyttö ja yksityisyys](/docs/guide/everdisk/everdisk-guide-access).

### Yhteydet

Kytke jokainen palvelin päälle tai pois. Kaikki viisi ovat oletuksena päällä, ja jokaisella on tiedot (ⓘ) -painike yhteysohjeineen:

- **Televisio ja mediakeskus** (DLNA)
- **Selain** (HTTP)
- **Tietokone** (WebDAV)
- **Muut sovellukset ja laitteet** (FTP)
- **Tietokone (lisäasetukset)** (SMB) - verkkoasema Macille, Windowsille ja Linuxille; Macilla se näkyy omana kohteenaan Finderin sivupalkissa. Ainoa yhteys, jonka voi salata.

### Kuvat

- **Muoto** - Alkuperäinen tai Yhteensopivin (JPEG).
- **Laatu** - Alkuperäinen, Korkea, Keskitaso tai Matala.

Mikä tahansa muu kuin Alkuperäinen muuntaa kuvat niitä jaettaessa, mikä on hitaampaa. Muuntaminen on Premium-ominaisuus.

### Videot

- **Muoto** - Alkuperäinen tai Yhteensopivin (H.264 MP4).
- **Laatu** - Alkuperäinen, Korkea, Keskitaso tai Matala.

Sama idea kuin Kuvissa: Alkuperäinen on nopein, ja muuntaminen on Premium. Laske laatua, jos vanhempi TV ei voi toistaa videota.

### Lisäasetukset

- **HTTP-portti** (oletus 80), **WebDAV-portti** (oletus 8080), **SMB-portti** (oletus 4455), **FTP-portti** (oletus 2121). DLNA valitsee porttinsa automaattisesti. *(Porttien vaihtaminen on Premium; ilmaiskäyttäjät voivat nähdä arvot.)*

### SMB-salaus

- **Vaadi SMB-salaus** - salaa jokainen SMB-siirto **SMB3-salauksella (AES)** niin, ettei kukaan muu verkossa voi lukea tiedostojasi. Oletuksena pois päältä. Se vaatii yllä asetetun **käyttäjätunnuksen ja salasanan** (salatut yhteydet eivät voi olla nimettömiä) sekä asiakkaan, joka tukee SMB3:a, kuten Finderin nykyaikaisella Macilla tai Windows 10:n tai uudemman. Muutokset tulevat voimaan, kun seuraavan kerran aloitat jakamisen. *(Premium.)*

### DLNA-esikatselukuvat

- **Näytä pikkukuvat** - julkaise esikatselukuvia televisioille. Oletuksena päällä (ilmainen).
- Valitse, mitkä koot julkaistaan: **Pieni (160 px)**, **Keskikokoinen (640 px)**, **Suuri (1024 px)**, **Erittäin suuri (4096 px)**.

## Verkkoasetukset

- **Tiedostosiirrot** - käytä latauksiin ja lähetyksiin **Wi-Fiä** vain tai **Wi-Fi ja mobiilidata** -vaihtoehtoa. Oletus Wi-Fi.
- **Rinnakkaisten siirtojen raja** - kuinka monta siirtoa ajetaan kerralla. Oletus 5.
- **Taustasiirrot** - pidä siirrot käynnissä käyttäessäsi muita näyttöjä. Oletuksena päällä.
- **Tiedostojen pikkukuvat** - haetaanko muiden laitteiden tiedostojen esikatselukuvat vain Wi-Fin kautta vai myös mobiilidatalla. Oletus Wi-Fi.

## Tiedostonhallinta-asetukset

- **Poista tiedostot pysyvästi** - poista välittömästi ilman roskakoria. Oletuksena pois päältä. Katso [Käyttö ja yksityisyys](/docs/guide/everdisk/everdisk-guide-access).
- **Pikkukuvien välimuisti** - näe, kuinka paljon tilaa välimuistiin tallennetut esikatselukuvat käyttävät, ja **Tyhjennä pikkukuvien välimuisti**.

## Ilmoitukset

- **Nollaa kaikki ilmoitukset** - palauta sulkemasi vinkkibannerit. Löydät sen Asetusten päänäytöltä kohdasta **Ilmoitukset**.

## Palaute ja lakiasiat

Alaosassa voit valita **Arvioi tämä sovellus**, **Lähetä palautetta** tai **Hanki lisää sovelluksia** sekä avata kohdat **Käyttöehdot** ja **Tietosuojakäytäntö**.

## Premium Lifetime

Everdisk on ilmainen käyttää. Yksi **Premium Lifetime** -hankinta - kertamaksu, ei tilaus - avaa:

- **Rajattomasti kansioita** - jaa yli 5 kansiota.
- **Rajattomat yhteydet** - tallenna yli 10 palvelinta Laitteet-välilehdelle.
- **Kuvien ja videoiden muunto** - jaa missä tahansa muussa laadussa kuin Alkuperäinen.
- **Palvelimen lisäasetukset** - aseta omat HTTP-, WebDAV-, SMB- ja FTP-porttisi ja vaadi SMB3-salaus (AES) SMB-siirroille.
- **Käynnistä jako automaattisesti** - aloita jakaminen automaattisesti, kun avaat sovelluksen.
- **Laitteen mukauttaminen** - mukautettu laitteen nimi, avatar-kuvake, taustan liukuväri tai valokuva-avatar.

Premium on sidottu Apple ID:hesi. Käytä **Palauta ostot** avataksesi sen muilla laitteillasi, joihin on kirjauduttu samalla Apple ID:llä.

## Seuraavat vaiheet

- [Jakaminen](/docs/guide/everdisk/everdisk-guide-sharing) - Jakaminen-näyttö yksityiskohtaisesti.
- [Käyttö ja yksityisyys](/docs/guide/everdisk/everdisk-guide-access) - salasanat, muokkaus ja estäminen.
- [UKK](/docs/faq/everdisk) - nopeat vastaukset yleisiin kysymyksiin.
