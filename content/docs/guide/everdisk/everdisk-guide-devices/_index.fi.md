---
title: "Yhdistä palvelimiin"
date: 2026-08-20
description: "Käytä Everdiskin Laitteet-välilehteä yhdistääksesi verkkosi muihin palvelimiin. Lisää ja selaa DLNA-, WebDAV-, FTP-, SFTP- ja SMB-palvelimia ja NAS-asemia, suoratoista ääntä ja videota, lataa tiedostoja ja luo, lähetä, nimeä uudelleen, siirrä tai poista palvelimilla, jotka sen sallivat."
keywords: ["Everdisk Laitteet-välilehti", "yhdistä NAS", "DLNA asiakas iPhone", "WebDAV asiakas iPhone", "FTP asiakas iPhone", "SFTP asiakas iPhone", "SMB asiakas iPhone", "yhdistä SMB-jakoon", "selaa verkkopalvelinta", "suoratoisto NASista", "lataa palvelimelta", "yhdistä pilvi WebDAV"]
tags: ["everdisk", "guide", "devices", "connections"]
readingTime: 9
---


Everdisk ei ole vain langaton asema - se on myös asiakas verkkosi muille laitteille. **Laitteet**-välilehdellä voit yhdistyä **DLNA**-, **WebDAV**-, **FTP**-, **SFTP**- ja **SMB**-palvelimiin, mukaan lukien Macit, Windows-tietokoneet, Linux-koneet, NAS-asemat ja mediapalvelimet, ja sitten selata, suoratoistaa ja ladata niiden tiedostoja.

## Laitteet-näyttö

Laitteet-välilehdellä on kaksi osaa:

- **Yhteydet** - jo tallentamasi palvelimet.
- **Käytettävissä olevat laitteet** - palvelimet, jotka Everdisk löytää automaattisesti paikallisverkostasi.

Yhdistyäksesi johonkin, jonka Everdisk on jo löytänyt, napauta sitä vain kohdassa **Käytettävissä olevat laitteet**. Lisätäksesi palvelimen käsin napauta **plus (+)** -painiketta tai **Uusi yhteys**.

## Lisää uusi yhteys

Napauta **Uusi yhteys** ja valitse palvelintyyppi, johon haluat päästä:

- **DLNA / UPnP** - paras mediapalvelimille. Suoratoista videota, musiikkia ja kuvia mediakirjastoista, verkkolevyiltä sekä DLNA-yhteensopivista televisioista ja tietokoneista. DLNA on vain luku: voit selata, suoratoistaa ja ladata, mutta et voi lähettää tai muuttaa tiedostoja.
- **WebDAV** - yhdisty tiedostopalvelimiin, verkkolevyihin ja pilvilevyihin, jotka tukevat WebDAVia. Luku ja kirjoitus, kun palvelin sen sallii.
- **FTP** - yleinen reitittimissä, verkkolevyissä ja verkkohotelleissa. Oletusportti on 21 (990 suojatulle FTPS:lle); voit asettaa mukautetun portin osoitteeseen, esimerkiksi `ftp://host:2121`. Jätä käyttäjätunnus ja salasana tyhjiksi nimetöntä pääsyä varten.
- **SFTP** - yhdisty turvallisesti SSH:n kautta. Oletusportti on 22; käytä tarvittaessa mukautettua porttia osoitteessa, esimerkiksi `sftp://host:2222`.
- **SMB** - yhdistä Maceihin, Windows-tietokoneisiin, Linux-palvelimiin ja verkkolevyihin (NAS), jotka jakavat kansioita **SMB / CIFS** -protokollalla. Syötä osoite kuten `smb://server-address/share-name/` (esimerkkejä: `smb://local-server-name/share-name/folder-path`, `smb://192.168.1.105/share-name/folder-path`, `smb://remote-server.com`). SMB lisää kaksi valinnaista kenttää: **Työryhmä**-nimen sekä **Protokollaversion**, jonka voit jättää asetukseen **Automaattinen versio** tai pakottaa tilaan **SMB1** tai **SMB2**. Jos tiedostot tai kansiot, joissa on erikoismerkkejä, eivät aukea, kokeile vaihtaa version tilaan **SMB1**.

> Everdisk yhdistyy vain näihin paikallisverkon ja suoraan osoitettaviin protokolliin. Se ei kirjaudu pilvitileihin kuten Google Drive tai Dropbox. Pilvilevy on tavoitettavissa vain, jos kyseinen palvelu tarjoaa **WebDAV**-osoitteen, jonka voit syöttää.

## Syötä osoite ja kirjaudu sisään

Täytä yhteyseditorissa:

- **Nimi** - ystävällinen nimi yhteydelle.
- **URL / osoite** - palvelimen osoite (esimerkit näkyvät jokaiselle tyypille).
- **Käyttäjätunnus** ja **Salasana** - jätä molemmat tyhjiksi, jos palvelin sallii nimettömän pääsyn.

WebDAVin osalta voit sallia virheelliset varmenteet, jos palvelimesi käyttää itse allekirjoitettua. Jos suojatun palvelimen identiteettiä ei voida vahvistaa, Everdisk pyytää sinua vahvistamaan ennen kuin siihen luotetaan.

Ilmaiskäyttäjät voivat tallentaa enintään **10** yhteyttä. Premium poistaa rajoituksen.

## Selaa, suoratoista ja lataa

Kun yhteys on muodostettu, napauta palvelinta avataksesi sen:

- **Selaa** kansioita listana tai ruudukkona, lajittele ne ja näe esikatselukuvat. DLNA-palvelimet näyttävät myös musiikin tiedot ja kansikuvat.
- **Suoratoista** ääntä ja videota. Ääni menee minisoittimen jonoon; video toistuu koko näytöllä. Kelaus toimii tiedoston suoratoiston aikana.
- **Lataa** tiedostoja laitteellesi. Valitse useita kerralla erälatausta varten. Lataukset näkyvät kohdassa **Tiedostosiirrot** ja päätyvät **Dokumentit**-kansioosi.
- **Tiedot** mistä tahansa kohteesta näyttää sen tyypin, koon, päivämäärän, polun ja mediatiedot.

## Muuta tiedostoja palvelimella

Palvelimilla, jotka sallivat kirjoituksen - **WebDAV, FTP, SFTP ja SMB** - voit myös hallita tiedostoja:

- **Uusi kansio**
- **Lähetä tiedostoja** laitteeltasi
- **Nimeä uudelleen**, **Siirrä** ja **Poista** (yksi kohde tai useita kerralla)

**DLNA**-palvelimet ovat vain luku, joten nämä toiminnot eivät ole siellä käytettävissä.

## Seuraa siirtojasi

Lataukset ja lähetykset käynnistyvät taustalla ja näkyvät kohdassa **Tiedostosiirrot**, jonka avaat **Dokumentit**-välilehden ylävasemmasta reunasta. Siellä voit seurata edistymistä sekä keskeyttää, jatkaa, yrittää uudelleen, peruuttaa tai tyhjentää tehtäviä. Voit myös säätää siirtoja kohdassa [Asetukset -> Verkko](/docs/guide/everdisk/everdisk-guide-settings) (vain Wi-Fi vai Wi-Fi ja mobiilidata, kuinka monta ajetaan kerralla ja jatkuvatko ne taustalla).

## Seuraavat vaiheet

- [Tiedostot ja asiakirjat](/docs/guide/everdisk/everdisk-guide-files) - hallitse kaikkea, mitä lataat.
- [Kuvat, musiikki ja video](/docs/guide/everdisk/everdisk-guide-media) - toista sitä, mitä suoratoistat.
- [Asetukset](/docs/guide/everdisk/everdisk-guide-settings) - yhteysrajoitukset ja siirtovaihtoehdot.
