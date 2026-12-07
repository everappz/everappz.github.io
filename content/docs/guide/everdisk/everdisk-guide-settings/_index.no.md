---
title: "Innstillinger"
date: 2026-08-20
description: "En komplett gjennomgang av Everdisk-innstillingene: enhetsprofil (navn og avatar), de fem tilkoblingsserverne, tilgangskontroller, SMB-kryptering (SMB3/AES), foto- og videokvalitet, egendefinerte porter, DLNA-miniatyrer, nettverks- og overføringsalternativer, filbehandleralternativer og Premium."
keywords: ["Everdisk innstillinger", "enhetsnavn avatar", "tilkoblingsservere", "foto- og videokvalitet", "egendefinerte porter HTTP WebDAV FTP", "DLNA-miniatyrer", "parallelle overføringer", "slett filer permanent", "miniatyr-buffer", "Everdisk Premium"]
tags: ["everdisk", "veiledning", "innstillinger"]
readingTime: 12
---


**Innstillinger**-fanen grupperer alt i fem områder - **Deling**, **Nettverk**, **Filbehandling**, **Visningsprogrammer** og **Utseende** - i tillegg til Premium, meldinger, hjelp, tilbakemelding og juridiske lenker. Denne siden forklarer innstillingene for Deling, Nettverk og Filbehandling i detalj; **Visningsprogrammer** velger hvilket visningsprogram som åpner PDF-, Word-, regneark-, presentasjons- og OpenDocument-filer, og **Utseende** angir lys/mørk modus og aksentfarge.

## Premium

Øverst i Innstillinger ser du Premium-statusen din, eller en **Oppgrader til Premium**-knapp. Everdisk er gratis å bruke med noen få grenser; et engangskjøp av **Premium Lifetime** fjerner dem. Se [Premium](#premium-lifetime) på slutten av denne siden.

## Delingsinnstillinger

### Generelt

- **Start enhetsdeling automatisk** - start deling så snart du åpner appen. *(Premium.)*
- **Del Dokumenter-mappen** - del appens egen Dokumenter-mappe. På som standard.
- **Varsle før frakobling** - minn deg på å åpne appen igjen før systemet setter den på pause i bakgrunnen. Av som standard; ber om varslingstillatelse første gang.

### Enhetsprofil

- **Enhetsnavn** - navnet andre enheter ser for deg på nettverket. Trykk for å redigere. *(Premium.)*
- **Enhetsavatar** - ikonet og bakgrunnsfargen for enheten din. Du kan velge et ikon, en bakgrunnsgradient, eller **velge en avatar fra Bilder**. *(Premium.)*
- **Lag nytt navn og avatar** og **Lag ny avatar** - få et nytt tilfeldig navn og/eller en ny avatar. *(Gratis.)*

### Tilgang

- **Innlogging** og **Passord** - krev pålogging for Nettleser-, Datamaskin- og Andre apper-tilkoblingene.
- **Filredigering** - la tilkoblede enheter laste opp, gi nytt navn og slette. På som standard.
- **Blokkerte enheter** - administrer enhetene du har blokkert.

Se [Tilgang og personvern](/docs/guide/everdisk/everdisk-guide-access) for detaljer.

### Tilkoblinger

Slå hver server av eller på. Alle fem er på som standard, og hver har en info (ⓘ)-knapp med tilkoblingsinstruksjoner:

- **TV og mediesenter** (DLNA)
- **Nettleser** (HTTP)
- **Datamaskin** (WebDAV)
- **Andre apper og enheter** (FTP)
- **Datamaskin (avansert)** (SMB) - en nettverksdisk for Mac, Windows og Linux; på en Mac dukker den opp helt av seg selv i Finder-sidefeltet. Den eneste tilkoblingen som kan krypteres.

### Bilder

- **Format** - Original eller Mest kompatibel (JPEG).
- **Kvalitet** - Original, Høy, Middels eller Lav.

Alt annet enn Original konverterer bilder etter hvert som de deles, noe som er tregere. Konvertering er en Premium-funksjon.

### Videoer

- **Format** - Original eller Mest kompatibel (H.264 MP4).
- **Kvalitet** - Original, Høy, Middels eller Lav.

Samme prinsipp som for Bilder: Original er raskest, og konvertering er Premium. Senk kvaliteten hvis en eldre TV ikke kan spille av en video.

### Avansert

- **HTTP-port** (standard 80), **WebDAV-port** (standard 8080), **SMB-port** (standard 4455), **FTP-port** (standard 2121). DLNA velger porten sin automatisk. *(Å endre porter er Premium; gratisbrukere kan se verdiene.)*

### SMB-kryptering

- **Krev SMB-kryptering** - krypter hver SMB-overføring med **SMB3-kryptering (AES)** slik at ingen andre på nettverket kan lese filene dine. Av som standard. Den trenger et **brukernavn og passord** satt opp over (krypterte tilkoblinger kan ikke være anonyme) og en klient som støtter SMB3, som Finder på en moderne Mac eller Windows 10 og nyere. Endringer trer i kraft neste gang du starter deling. *(Premium.)*

### DLNA-miniatyrer

- **Vis miniatyrer** - publiser forhåndsvisningsbilder for TV-er. På som standard (gratis).
- Velg hvilke størrelser som skal publiseres: **Liten (160 px)**, **Middels (640 px)**, **Stor (1024 px)**, **Ekstra stor (4096 px)**.

## Nettverksinnstillinger

- **Filoverføringer** - bruk kun **Wi-Fi**, eller **Wi-Fi og mobildata**, for nedlastinger og opplastinger. Standard Wi-Fi.
- **Grense for parallelle overføringer** - hvor mange overføringer som kjører om gangen. Standard 5.
- **Overføringer i bakgrunnen** - hold overføringer i gang mens du bruker andre skjermer. På som standard.
- **Miniatyrer for filer** - om miniatyrer for filer på andre enheter skal hentes kun over Wi-Fi eller også over mobildata. Standard Wi-Fi.

## Filbehandlerinnstillinger

- **Slett filer permanent** - slett umiddelbart uten papirkurv. Av som standard. Se [Tilgang og personvern](/docs/guide/everdisk/everdisk-guide-access).
- **Miniatyrbuffer** - se hvor mye plass bufrede miniatyrer bruker, og **Tøm miniatyrbuffer**.

## Meldinger

- **Tilbakestill alle meldinger** - hent tilbake tipsbannerne du har lukket. Du finner det på hovedskjermen i Innstillinger, under **Meldinger**.

## Tilbakemelding og juridisk

Nederst kan du velge **Vurder denne appen**, **Send tilbakemelding**, **Finn flere apper**, og åpne **Vilkår og betingelser** og **Personvernerklæring**.

## Premium Lifetime

Everdisk er gratis å bruke. Et enkelt kjøp av **Premium Lifetime** - en engangsbetaling, ikke et abonnement - låser opp:

- **Ubegrenset antall mapper** - del mer enn 5 mapper.
- **Ubegrensede tilkoblinger** - lagre mer enn 10 servere på Enheter-fanen.
- **Konvertering av bilder og video** - del i hvilken som helst kvalitet annet enn Original.
- **Avansert serverkonfigurasjon** - angi dine egne HTTP-, WebDAV-, SMB- og FTP-porter, og krev SMB3-kryptering (AES) for SMB-overføringer.
- **Start deling automatisk** - start deling automatisk når du åpner appen.
- **Tilpasning av enhet** - et egendefinert enhetsnavn, avatarikon, bakgrunnsgradient eller foto-avatar.

Premium er knyttet til Apple ID-en din. Bruk **Gjenopprett kjøp** for å låse den opp på de andre enhetene dine som er logget inn med samme Apple ID.

## Neste steg

- [Deling](/docs/guide/everdisk/everdisk-guide-sharing) - Deling-skjermen i detalj.
- [Tilgang og personvern](/docs/guide/everdisk/everdisk-guide-access) - passord, redigering og blokkering.
- [Vanlige spørsmål](/docs/faq/everdisk) - raske svar på vanlige spørsmål.
