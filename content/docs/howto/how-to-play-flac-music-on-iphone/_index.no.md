---
title: "Hvordan spille FLAC-musikk (tapsfri) på iPhone"
date: 2024-01-29
lastmod: 2026-09-26
description: "Hvordan spille FLAC på iPhone og iPad i 2026 med Flacbox, en hi-res-spiller med 120+ formater, utgang opptil 384 kHz, USB DAC-støtte, en 10-bånds equalizer, BASS-lydmotoren, sanntidseffekter som reverb og delay, en DSP-prosessor og en musikkvisualisering med 500 forhåndsinnstillinger. Strøm fra skyen eller NAS og spill av frakoblet."
keywords: ["hvordan spille flac på iphone", "flac-spiller iphone", "flac", "iphone", "tapsfri", "hi-res-lyd", "dsd-spiller ios", "usb dac iphone", "384khz", "musikk", "flacbox", "strøm", "frakoblet", "equalizer", "dsp", "musikkvisualisering", "bass-motor"]
tags: ["musikk", "sky", "spiller", "nedlaster", "equalizer", "tapsfri", "hi-res", "frakoblet", "FLAC", "DSD", "DAC", "strømmer", "visualisering", "DSP"]
readingTime: 8
---

{{< ls-author-byline >}}


**Kort oppsummert:** For å spille FLAC på en iPhone trenger du en tredjepartsspiller, fordi Apples Musikk-app ikke støtter FLAC. Installer [Flacbox](/products/flacbox) (det er gratis), og overfør deretter filene dine via Wi-Fi Drive eller USB, eller koble til skylagringen eller NAS-en din. FLAC-biblioteket ditt spilles av i full kvalitet, opptil 384 kHz og 32-bit gjennom en USB DAC. Flacbox spiller også mer enn 120 formater, inkludert FLAC, DSD, ALAC, APE, WAV, OGG og OPUS, og legger til en 10-bånds equalizer, den profesjonelle BASS-lydmotoren med sanntidseffekter, en DSP-prosessor og en fullskjerms musikkvisualisering.

[{{< figure src="/docs/howto/how-to-play-flac-music-on-iphone/Flacbox_Icon-App-1024x1024.webp" alt="Flacbox Icon - FLAC music player and downloader" width="160" >}}](/products/flacbox)

## Hvorfor spiller ikke iPhone-en min FLAC direkte?

Apple har sitt eget tapsfrie format kalt ALAC (Apple Lossless), og Musikk-appen er bygget rundt det i stedet for FLAC. Siden iOS 11 kan Filer-appen forhåndsvise én enkelt FLAC-fil, men den har ikke noe musikkbibliotek, ingen spillelister, ingen kø, ingen equalizer og ingen skystrømming. Det er en filviser, ikke en musikkspiller.

Så du har to reelle valg:

1. Spill FLAC med en spillerapp, slik at filene dine forblir nøyaktig som de er. Dette er det vi anbefaler.
2. Konverter FLAC til ALAC, som er tapsfritt til tapsfritt, og synkroniser deretter med Musikk-appen.

Hvis du har en ekte FLAC-samling, er det første alternativet bedre. Du unngår et duplikatbibliotek, du hopper over konverteringstiden, og mappene og hi-res-kvaliteten din forblir urørt. Flacbox er laget nettopp for dette.

## Alternativ 1: Spill FLAC med Flacbox

Flacbox er en hi-res-musikkspiller for iPhone, iPad og Mac. Den gjør skylagringen, NAS-en eller datamaskinen din om til ditt eget private musikkbibliotek, uten konvertering og uten abonnement.

### Trinn 1. Installer Flacbox

Flacbox er en gratis nedlasting og kjører på iPhone, iPad og Mac.

{{< ls-app-details product="flacbox" notes="false" >}}

### Trinn 2. Få FLAC-filene dine inn

Velg den måten som er enklest for deg:

- **Wi-Fi Drive** — åpne Tilkoblinger, deretter Computer, deretter Connect using Wi-Fi, og dra filer inn fra hvilken som helst nettleser på datamaskinen. Se [Wi-Fi Drive-guiden](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).
- **Skylagring** — koble til iCloud Drive, Google Drive, Dropbox, OneDrive, Box, MEGA, pCloud, Proton Drive og 20 til, og strøm deretter direkte fra skyen.
- **NAS eller datamaskin** — koble til via SMB, WebDAV, DLNA, FTP, SFTP eller NFS (Synology, QNAP, WD My Cloud, Time Capsule eller hvilken som helst Samba-deling). Den fullstendige listen finnes i [Tilkoblinger-guiden](/docs/guide/flacbox/flacbox-guide-connections).
- **USB-minnepinne** — koble til en SanDisk iXpand eller en hvilken som helst ekstern leser og spill [direkte fra stasjonen](/docs/howto/how-to-connect-a-usb-flashcard-to-the-iphone-and-listen-to-music-or-manage-files-located-on-it), uten import.
- **iTunes- eller Finder-fildeling** — via en Lightning- eller USB-C-kabel.

### Trinn 3. Trykk på spill av

Sporene dine vises i biblioteket med tagger og cover-bilder lest fra filene selv, gruppert etter Album, Artist, Sjanger og Komponist. Hvert spor viser sin nøyaktige kodek og oppløsning, for eksempel FLAC, 96 kHz, 24-bit.

## Hi-res-utgang, USB DAC og flerkanals

Flacbox er bygget for folk som bryr seg om lydkvalitet, ikke bare tilfeldig avspilling:

- **Samplingsfrekvens** — spiller fra 8 kHz opptil 384 kHz, med flerkanalsutgang fra 1 til 7 kanaler (opptil 5.1 og ITU BS.775-1).
- **USB DAC-støtte** — alt over 48 kHz spilles av i sin ekte oppløsning gjennom en USB DAC. Over iPhone-ens egen utgang resampler iOS lyden slik den gjør for hver app, så en DAC er måten å få bit-perfekt hi-res på.
- **Justerbar utgang** — angi samplingsfrekvens, antall kanaler og IO-bufferens varighet (rundt 5 ms for hi-res med lav latens) i Innstillinger, deretter Audio Player.
- **Tonehøyde og hastighet** — fin tonehøydekorreksjon, pluss avspillingshastighet fra 0.02× til 3.00×.

## Spiller mer enn 120 formater, ikke bare FLAC

Ved siden av FLAC pakker Flacbox med FFmpeg slik at den kan spille formater som iOS ikke kan åpne på egen hånd. Du trenger ikke å konvertere eller rydde opp i et blandet bibliotek først:

- **Tapsfritt og hi-res** — FLAC, ALAC, WAV, AIFF, APE, WV (WavPack) og DSD (DSF og DFF, inkludert DSD64, DSD128 og DSD256).
- **Tapsbelagt** — MP3, AAC, M4A, OGG, OPUS, WMA, MPC og mer.
- **Tracker- og MOD-musikk** — klassiske MOD-, XM-, IT-, S3M-, MTM-, UMX- og MO3-chiptune- og demoscene-filer som de fleste spillere ikke kan åpne.

Det er mer enn 120 formater totalt, noe som dekker så godt som alt i en moderne musikksamling.

## Tre lydmotorer, inkludert BASS-motoren

Du kan velge avspillingsmotor i Innstillinger, deretter Lydavspiller, deretter Generelt, deretter Avspillingsmotor:

- **Standard** — maksimal kompatibilitet og stabilitet.
- **Universell** — tvinger frem FFmpeg-banen, som låser opp tonehøydekorreksjon og en tilpasset utgangssamplingsfrekvens.
- **Lydeffekter** — den profesjonelle BASS™-avspillingskjernen som ble lagt til i [Flacbox 7.6](/blog/flacbox-7-6-bass-audio-engine-effects-dsp-music-visualizer). Den låser opp sanntids lydeffekter, DSP-prosessoren, musikkvisualiseringen, tracker- og MOD-avspilling og resampling av høy kvalitet. Den legger også til uavhengig tonehøydekontroll (±60 semitones) og tempokontroll (0.1× til 4×).

## 10-bånds equalizer, bass boost og forforsterker

Flacbox inkluderer en 10-bånds grafisk equalizer med forhåndsinnstillinger i iPod-stil som Acoustic, Bass Booster, Rock, Pop, Jazz, Classical og Dance. Det finnes en forforsterker for å løfte stille spor uten klipping, og du kan lagre dine egne forhåndsinnstillinger. Still den inn for in-ear-monitorer, en HomePod eller et bilstereoanlegg. For en fullstendig gjennomgang, se [equalizer-guiden](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Audio Player-equalizer" image="/docs/guide/flacbox/img/audio-player-equalizer.webp" >}}
{{< /cards >}}

## Sanntids lydeffekter

Når BASS-motoren er på, får du elleve sanntidseffekter som du kan stable og justere mens musikken spilles. Ingenting blir omkodet, og å slå av en effekt bringer den originale lyden tilbake umiddelbart:

- **Reverb** — fra et lite rom til en katedral.
- **Delay og multi-tap-ekko** — fra en stram slapback til en lang ambient hale.
- **Crossfeed** — blander stereokanalene slik at hodetelefoner høres mer ut som ekte høyttalere på hardt panorerte mikser.
- **Compressor** — jevner ut høye og lave partier, noe som er flott for bilen eller treningsstudioet.
- **Chorus, Flanger, Phaser, Auto-Wah, Distortion og Stereo Rotation** — kreative modulasjons- og karaktereffekter.

Flacbox har også automatisk volumutjevning basert på kringkastingsstandarden EBU R128 for lydstyrke. Album og shufflede spillelister spilles av på et jevnt nivå, så du strekker deg ikke stadig etter volumet. Den kommer med forhåndsinnstillingene Light, Standard, Strong og Night.

## Bygg din egen DSP-prosessor

Utover effektene gir Flacbox deg en sanntids DSP-prosessor med 14 filtre som du setter opp selv. Du kan legge til profesjonelle filtre og parametriske EQ-bånd, metning og en bit crusher, samt kreative prosessorer som tremolo, ringmodulator og stereobredde. Alt kjører live på det du spiller, fra en lokal FLAC til en skystrøm, og DSP-innstillingene er til og med tilgjengelige i CarPlay.

## Fullskjerms musikkvisualisering

Flacbox har en innebygd musikkvisualisering som maler bevegelige, fargerike bilder i takt med musikken din. Den bruker den velkjente Milkdrop-motoren (projectM) med 500 forhåndsinnstillinger, tegnet med OpenGL på iPhone, iPad og Mac. Åpne den fra spilleren ved å trykke på Flere handlinger-knappen og deretter Visualization. Velg en forhåndsinnstilling, eller bruk Auto-modus for å bla gjennom dem hvert 30 sekunder med en jevn crossfade. For trinnvis hjelp, se guiden om [hvordan slå på musikkvisualiseringen](/docs/howto/how-to-turn-on-a-music-visualizer-while-playing-music-on-iphone-ipad-mac).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox musikkvisualisering (Milkdrop and projectM)" image="/docs/howto/how-to-turn-on-a-music-visualizer-while-playing-music-on-iphone-ipad-mac/music-visualizer-starfield-sectors-preset.webp" >}}
{{< /cards >}}

## Sky, NAS og frakoblet avspilling

Strøm direkte fra mer enn 30 skytjenester, inkludert iCloud Drive, Google Drive, Dropbox, OneDrive, Box, MEGA, pCloud, Proton Drive og Internxt. Du kan også koble til selvhostede servere som Plex, Jellyfin, Emby, Subsonic og Navidrome, og enhver NAS via SMB, WebDAV, DLNA, FTP, SFTP eller NFS.

Når du vil ha musikken med deg, lagrer den innebygde nedlastingsbehandleren hele spillelister, artister, album eller mapper for frakoblet lytting. Frakoblet modus synkroniserer deretter automatisk nye spor etter hvert som de dukker opp i skyen. Går det tomt for plass? Tøm hurtigbufferen med ett trykk og fortsett å strømme.

## Alt annet seriøse lyttere vil ha

- **Organisert bibliotek** — gruppert etter Sanger, Album, Albumartister, Artister, Sjangre og Komponister, med raskt søk som fungerer frakoblet.
- **ID3-taggredigerer** — fiks rotete metadata og ødelagte kodinger (kyrillisk, japansk, kinesisk) og skriv endringene tilbake til filen.
- **Spillelister** — bygg, omorganiser, importer og eksporter M3U, M3U8 og CUE, og gjør dem tilgjengelige frakoblet.
- **Apple CarPlay** — en dedikert skjerm i bilen for bibliotek, sky, lokal og frakoblet musikk, med equalizeren om bord.
- **AirPlay 2 og Chromecast** — cast til HomePod-er, Apple TV og Cast-aktiverte høyttalere.
- **Lydbokverktøy** — flere bokmerker, justerbar hastighet, en sovtimer og fortsett der du stoppet.
- **Widgeter og mer** — widgeter for Hjem-skjerm og Låst skjerm, Last.fm-scrobbling, tidsbestemte sangtekster og LRC, og full VoiceOver-tilgjengelighet.

Flacbox er gratis å laste ned. Premium fjerner gratisversjonens begrensninger på skykontoer, spillelister og frakoblede mapper, og er tilgjengelig som et engangskjøp for livstid eller et månedlig eller årlig abonnement, med Familiedeling.

{{< ls-app-details product="flacbox" notes="false" >}}

## Alternativ 2: Konverter FLAC til ALAC for Musikk-appen

Hvis du virkelig vil ha rippene dine inne i Apples Musikk-app, kan du konvertere dem. FLAC til ALAC er tapsfritt til tapsfritt, så du mister ingen kvalitet:

1. På datamaskinen din kan du konvertere i satsvis med et gratisverktøy som XLD på Mac eller foobar2000 på Windows. Begge beholder taggene dine.
2. Legg ALAC-filene til i Musikk- eller iTunes-biblioteket ditt.
3. Synkroniser til iPhone-en med Finder på Mac eller Apple Devices-appen på Windows.

Avveiningene er reelle. Du beholder nå to kopier av biblioteket ditt, hver metadataredigering betyr en ny synkronisering, og oppsettet i Musikk-appen forblir fast, uten regelbaserte spillelister, uten equalizer, uten DSP og uten sky- eller NAS-strømming på enheten. Det er derfor de fleste med seriøse FLAC-samlinger velger det første alternativet.

## Ofte stilte spørsmål

{{% ls-details title="Kan iPhone spille FLAC-filer direkte?" closed="true" %}}
Bare på en begrenset måte. Filer-appen kan forhåndsvise én enkelt FLAC-fil siden iOS 11, men det finnes ikke noe bibliotek, spillelister, kø, equalizer eller skystrømming. For ekte lytting bør du bruke en spillerapp som Flacbox.
{{% /ls-details %}}

{{% ls-details title="Kan jeg spille 24-bit eller 96kHz (eller høyere) FLAC på iPhone?" closed="true" %}}
Ja. Flacbox støtter hi-res-utgang opptil 384 kHz. For å spille over 48 kHz i ekte oppløsning, koble til en ekstern USB DAC, fordi iPhone-ens innebygde utgang resampler lyden for hver app.
{{% /ls-details %}}

{{% ls-details title="Konverterer Flacbox FLAC til et annet format?" closed="true" %}}
Nei. Flacbox spiller FLAC i sin opprinnelige tapsfrie kvalitet uten konvertering. Effekter og DSP brukes kun live under avspilling, og de endrer aldri filene dine.
{{% /ls-details %}}

{{% ls-details title="Mister jeg kvalitet ved å konvertere FLAC til ALAC?" closed="true" %}}
Nei. FLAC og ALAC er begge tapsfrie, så konverteringen er bit-perfekt. Du bruker bare tid og gir opp bekvemmelighet, siden du ender opp med to bibliotek å vedlikeholde og du må synkronisere på nytt etter redigeringer.
{{% /ls-details %}}

{{% ls-details title="Hvilke lydformater støtter Flacbox?" closed="true" %}}
Mer enn 120 formater, inkludert FLAC, DSD (DSF og DFF), ALAC, APE, WAV, AIFF, WV, OGG, OPUS, MP3, AAC, M4A, WMA og til og med tracker- og MOD-musikk som MOD, XM, IT og S3M.
{{% /ls-details %}}

{{% ls-details title="Har Flacbox en equalizer, effekter og en visualisering?" closed="true" %}}
Ja. Den har en 10-bånds equalizer med forhåndsinnstillinger og en forforsterker. Den har også en profesjonell BASS-motor med elleve sanntidseffekter (reverb, delay, multi-tap-ekko, crossfeed, compressor, chorus, flanger, phaser, auto-wah, distortion og stereo rotation), pluss EBU R128-volumutjevning, en DSP-prosessor med 14 filtre og en fullskjerms Milkdrop-visualisering med 500 forhåndsinnstillinger.
{{% /ls-details %}}

{{% ls-details title="Kan jeg strømme FLAC fra NAS-en eller skyen min?" closed="true" %}}
Ja. Flacbox kobler til mer enn 30 skytjenester og til en NAS eller datamaskin via SMB, WebDAV, DLNA, FTP, SFTP og NFS. Hele biblioteket ditt er tilgjengelig uten å kopiere filer til iPhone-en, og du kan laste ned spor for frakoblet avspilling når som helst.
{{% /ls-details %}}

{{% ls-details title="Er Flacbox virkelig gratis?" closed="true" %}}
Flacbox er gratis å laste ned, med kjernefunksjoner som equalizeren, skystrømming og frakoblet avspilling. Premium fjerner gratisversjonens begrensninger på skykontoer, spillelister og frakoblede mapper, og kommer som et engangskjøp for livstid eller et månedlig eller årlig abonnement, med Familiedeling.
{{% /ls-details %}}
