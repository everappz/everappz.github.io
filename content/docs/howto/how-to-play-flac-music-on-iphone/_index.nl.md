---
title: "Hoe speel ik FLAC-muziek (lossless) af op mijn iPhone"
date: 2024-01-29
lastmod: 2026-09-26
description: "Hoe je FLAC afspeelt op iPhone en iPad in 2026 met Flacbox, een hi-res speler met 120+ formaten, uitvoer tot 384 kHz, ondersteuning voor USB DAC, een 10-bands equalizer, de BASS-audio-engine, realtime effecten zoals reverb en delay, een DSP-processor en een muziekvisualizer met 500 presets. Stream vanuit de cloud of NAS en speel offline af."
keywords: ["hoe flac afspelen op iphone", "flac speler iphone", "flac", "iphone", "lossless", "hi-res audio", "dsd speler ios", "usb dac iphone", "384khz", "muziek", "flacbox", "streamen", "offline", "equalizer", "dsp", "muziekvisualizer", "bass engine"]
tags: ["muziek", "cloud", "speler", "downloader", "equalizer", "lossless", "hi-res", "offline", "FLAC", "DSD", "DAC", "streamer", "visualizer", "DSP"]
readingTime: 8
---

{{< ls-author-byline >}}


**Samenvatting:** Om FLAC af te spelen op een iPhone heb je een externe speler nodig, want de Muziek-app van Apple ondersteunt geen FLAC. Installeer [Flacbox](/products/flacbox) (het is gratis) en zet vervolgens je bestanden over via Wi-Fi Drive of USB, of verbind je cloudopslag of NAS. Je FLAC-bibliotheek speelt in volledige kwaliteit af, tot 384 kHz en 32-bit via een USB DAC. Flacbox speelt ook meer dan 120 formaten af, waaronder FLAC, DSD, ALAC, APE, WAV, OGG en OPUS, en voegt een 10-bands equalizer, de professionele BASS-audio-engine met realtime effecten, een DSP-processor en een schermvullende muziekvisualizer toe.

[{{< figure src="/docs/howto/how-to-play-flac-music-on-iphone/Flacbox_Icon-App-1024x1024.webp" alt="Flacbox Icon - FLAC music player and downloader" width="160" >}}](/products/flacbox)

## Waarom speelt mijn iPhone FLAC niet standaard af?

Apple heeft een eigen lossless formaat genaamd ALAC (Apple Lossless), en de Muziek-app is daaromheen gebouwd in plaats van rond FLAC. Sinds iOS 11 kan de Bestanden-app één FLAC-bestand voorvertonen, maar het heeft geen muziekbibliotheek, geen afspeellijsten, geen wachtrij, geen equalizer en geen cloud-streaming. Het is een bestandsviewer, geen muziekspeler.

Je hebt dus twee echte opties:

1. FLAC afspelen met een spelerapp, zodat je bestanden precies blijven zoals ze zijn. Dit is degene die wij aanbevelen.
2. FLAC converteren naar ALAC, wat lossless naar lossless is, en vervolgens synchroniseren met de Muziek-app.

Als je een echte FLAC-collectie hebt, is de eerste optie beter. Je vermijdt een dubbele bibliotheek, je slaat de conversietijd over, en je mappen en hi-res kwaliteit blijven onaangeroerd. Flacbox is precies hiervoor gemaakt.

## Optie 1: FLAC afspelen met Flacbox

Flacbox is een hi-res muziekspeler voor iPhone, iPad en Mac. Het verandert je cloudopslag, NAS of computer in je eigen privémuziekbibliotheek, zonder conversie en zonder abonnement.

### Stap 1. Flacbox installeren

Flacbox is een gratis download en draait op iPhone, iPad en Mac.

{{< ls-app-details product="flacbox" notes="false" >}}

### Stap 2. Je FLAC-bestanden binnenhalen

Kies de manier die voor jou het makkelijkst is:

- **Wi-Fi Drive** — open Verbindingen, dan Computer, dan Connect using Wi-Fi, en sleep bestanden erin vanuit elke desktopbrowser. Zie de [Wi-Fi Drive-gids](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).
- **Cloudopslag** — verbind iCloud Drive, Google Drive, Dropbox, OneDrive, Box, MEGA, pCloud, Proton Drive en nog 20 andere, en stream vervolgens rechtstreeks vanuit de cloud.
- **NAS of computer** — verbind via SMB, WebDAV, DLNA, FTP, SFTP of NFS (Synology, QNAP, WD My Cloud, Time Capsule of elke Samba-share). De volledige lijst staat in de [Verbindingen-gids](/docs/guide/flacbox/flacbox-guide-connections).
- **USB-stick** — sluit een SanDisk iXpand of een externe lezer aan en speel [rechtstreeks vanaf de schijf](/docs/howto/how-to-connect-a-usb-flashcard-to-the-iphone-and-listen-to-music-or-manage-files-located-on-it), zonder importeren.
- **iTunes- of Finder-bestandsdeling** — via een Lightning- of USB-C-kabel.

### Stap 3. Op afspelen drukken

Je tracks verschijnen in de bibliotheek met tags en hoesillustraties die uit de bestanden zelf worden gelezen, gegroepeerd op Album, Artiest, Genre en Componist. Elke track toont zijn exacte codec en resolutie, bijvoorbeeld FLAC, 96 kHz, 24-bit.

## Hi-res uitvoer, USB DAC en meerkanaals

Flacbox is gebouwd voor mensen die om geluidskwaliteit geven, niet alleen om terloops afspelen:

- **Samplefrequentie** — speelt van 8 kHz tot 384 kHz af, met meerkanaalsuitvoer van 1 tot 7 kanalen (tot 5.1 en ITU BS.775-1).
- **USB DAC-ondersteuning** — alles boven 48 kHz speelt op zijn echte resolutie af via een USB DAC. Via de eigen uitvoer van de iPhone hersamplet iOS de audio zoals het dat voor elke app doet, dus een DAC is de manier om bit-perfecte hi-res te krijgen.
- **Instelbare uitvoer** — stel de samplefrequentie, het aantal kanalen en de IO-bufferduur (rond 5 ms voor hi-res met lage latentie) in bij Instellingen, dan Audiospeler.
- **Toonhoogte en snelheid** — fijne toonhoogtecorrectie, plus afspeelsnelheid van 0.02× tot 3.00×.

## Speelt meer dan 120 formaten af, niet alleen FLAC

Naast FLAC bundelt Flacbox FFmpeg, zodat het formaten kan afspelen die iOS zelf niet kan openen. Je hoeft een gemengde bibliotheek niet eerst te converteren of op te schonen:

- **Lossless en hi-res** — FLAC, ALAC, WAV, AIFF, APE, WV (WavPack) en DSD (DSF en DFF, inclusief DSD64, DSD128 en DSD256).
- **Lossy** — MP3, AAC, M4A, OGG, OPUS, WMA, MPC en meer.
- **Tracker- en MOD-muziek** — klassieke MOD-, XM-, IT-, S3M-, MTM-, UMX- en MO3-chiptune- en demoscene-bestanden die de meeste spelers niet kunnen openen.

Dat zijn in totaal meer dan 120 formaten, wat zowat alles in een moderne muziekcollectie dekt.

## Drie audio-engines, waaronder de BASS-engine

Je kunt de afspeel-engine kiezen bij Instellingen, dan Audiospeler, dan Algemeen, dan Afspeelengine:

- **Standaard** — maximale compatibiliteit en stabiliteit.
- **Universeel** — forceert het FFmpeg-pad, wat toonhoogtecorrectie en een aangepaste uitvoersamplefrequentie ontgrendelt.
- **Geluidseffecten** — de professionele BASS™-afspeelkern die is toegevoegd in [Flacbox 7.6](/blog/flacbox-7-6-bass-audio-engine-effects-dsp-music-visualizer). Het ontgrendelt de realtime audio-effecten, de DSP-processor, de muziekvisualizer, tracker- en MOD-weergave en hoogwaardige hersampling. Het voegt ook onafhankelijke toonhoogteregeling (±60 semitones) en tempo-regeling (0.1× tot 4×) toe.

## 10-bands equalizer, bass boost en voorversterker

Flacbox bevat een 10-bands grafische equalizer met iPod-achtige presets zoals Acoustic, Bass Booster, Rock, Pop, Jazz, Classical en Dance. Er is een voorversterker om stille tracks op te tillen zonder clipping, en je kunt je eigen presets opslaan. Stem hem af op in-ear monitors, een HomePod of een autoradio. Voor een volledige uitleg zie de [equalizer-gids](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Audiospeler-equalizer" image="/docs/guide/flacbox/img/audio-player-equalizer.webp" >}}
{{< /cards >}}

## Realtime audio-effecten

Wanneer de BASS-engine aan staat, krijg je elf realtime effecten die je kunt stapelen en aanpassen terwijl de muziek speelt. Er wordt niets opnieuw gecodeerd, en een effect uitschakelen brengt het originele geluid meteen terug:

- **Reverb** — van een kleine kamer tot een kathedraal.
- **Delay en multi-tap echo** — van een strakke slapback tot een lange ambient staart.
- **Crossfeed** — mengt de stereokanalen zodat een koptelefoon meer als echte luidsprekers klinkt bij hard gepande mixen.
- **Compressor** — vlakt luide en zachte delen uit, wat ideaal is voor de auto of de sportschool.
- **Chorus, Flanger, Phaser, Auto-Wah, Distortion en Stereo Rotation** — creatieve modulatie- en karaktereffecten.

Flacbox heeft ook automatische volume-egalisatie op basis van de broadcast-waardige EBU R128-luidheidsstandaard. Albums en geshuffelde afspeellijsten spelen op een gelijkmatig niveau, zodat je niet steeds naar het volume hoeft te grijpen. Het wordt geleverd met de presets Light, Standard, Strong en Night.

## Bouw je eigen DSP-processor

Naast de effecten geeft Flacbox je een realtime DSP-processor met 14 filters die je zelf inricht. Je kunt professionele filters en parametrische EQ-banden toevoegen, verzadiging en een bit crusher, en creatieve processors zoals tremolo, ringmodulator en stereobreedte. Het draait allemaal live op wat je ook afspeelt, van een lokale FLAC tot een cloudstream, en de DSP-instellingen zijn zelfs beschikbaar in CarPlay.

## Schermvullende muziekvisualizer

Flacbox heeft een ingebouwde muziekvisualizer die bewegende, kleurrijke beelden schildert in de maat van je muziek. Het gebruikt de bekende Milkdrop-engine (projectM) met 500 presets, getekend met OpenGL op iPhone, iPad en Mac. Open hem vanuit de speler door op de knop Meer acties te tikken en vervolgens op Visualization. Kies een preset, of gebruik de Auto-modus om er elke 30 seconden doorheen te shuffelen met een soepele crossfade. Voor stapsgewijze hulp zie de gids over [hoe je de muziekvisualizer inschakelt](/docs/howto/how-to-turn-on-a-music-visualizer-while-playing-music-on-iphone-ipad-mac).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox-muziekvisualizer (Milkdrop and projectM)" image="/docs/howto/how-to-turn-on-a-music-visualizer-while-playing-music-on-iphone-ipad-mac/music-visualizer-starfield-sectors-preset.webp" >}}
{{< /cards >}}

## Cloud, NAS en offline afspelen

Stream rechtstreeks vanuit meer dan 30 cloudservices, waaronder iCloud Drive, Google Drive, Dropbox, OneDrive, Box, MEGA, pCloud, Proton Drive en Internxt. Je kunt ook zelfgehoste servers verbinden zoals Plex, Jellyfin, Emby, Subsonic en Navidrome, en elke NAS via SMB, WebDAV, DLNA, FTP, SFTP of NFS.

Als je je muziek bij je wilt hebben, bewaart de ingebouwde downloadmanager hele afspeellijsten, artiesten, albums of mappen om offline naar te luisteren. De offline-modus synchroniseert daarna automatisch nieuwe tracks zodra ze in de cloud verschijnen. Ruimtegebrek? Wis de cache met één tik en blijf streamen.

## Al het andere dat serieuze luisteraars willen

- **Georganiseerde bibliotheek** — gegroepeerd op Nummers, Albums, Albumartiesten, Artiesten, Genres en Componisten, met snel zoeken dat offline werkt.
- **ID3-tageditor** — herstel rommelige metadata en kapotte coderingen (Cyrillisch, Japans, Chinees) en schrijf de wijzigingen terug naar het bestand.
- **Afspeellijsten** — bouwen, opnieuw ordenen, importeren en exporteren van M3U, M3U8 en CUE, en offline beschikbaar maken.
- **Apple CarPlay** — een speciaal scherm in de auto voor bibliotheek, cloud, lokale en offline muziek, met de equalizer aan boord.
- **AirPlay 2 en Chromecast** — cast naar HomePods, Apple TV en Cast-compatibele luidsprekers.
- **Audioboek-tools** — meerdere bladwijzers, instelbare snelheid, een slaaptimer en hervatten waar je gebleven was.
- **Widgets en meer** — widgets voor het beginscherm en het toegangsscherm, Last.fm-scrobbling, getimede songteksten en LRC, en volledige VoiceOver-toegankelijkheid.

Flacbox is gratis te downloaden. Premium verwijdert de limieten van de gratis versie op cloudaccounts, afspeellijsten en offline mappen, en is beschikbaar als eenmalige levenslange aankoop of een maandelijks of jaarlijks abonnement, met Delen met gezin.

{{< ls-app-details product="flacbox" notes="false" >}}

## Optie 2: FLAC naar ALAC converteren voor de Muziek-app

Als je je rips echt in de Muziek-app van Apple wilt hebben, kun je ze converteren. FLAC naar ALAC is lossless naar lossless, dus je verliest geen enkele kwaliteit:

1. Converteer op je computer in batch met een gratis tool zoals XLD op de Mac of foobar2000 op Windows. Beide behouden je tags.
2. Voeg de ALAC-bestanden toe aan je Muziek- of iTunes-bibliotheek.
3. Synchroniseer met de iPhone via Finder op de Mac of de Apple Devices-app op Windows.

De nadelen zijn reëel. Je bewaart nu twee kopieën van je bibliotheek, elke metadatabewerking betekent weer een synchronisatie, en de indeling van de Muziek-app blijft vast, zonder op regels gebaseerde afspeellijsten, zonder equalizer, zonder DSP en zonder cloud- of NAS-streaming op het apparaat. Daarom kiezen de meeste mensen met serieuze FLAC-collecties voor de eerste optie.

## Veelgestelde vragen

{{% ls-details title="Kan de iPhone FLAC-bestanden standaard afspelen?" closed="true" %}}
Alleen op een beperkte manier. De Bestanden-app kan sinds iOS 11 één FLAC-bestand voorvertonen, maar er is geen bibliotheek, afspeellijsten, wachtrij, equalizer of cloud-streaming. Gebruik voor echt luisteren een spelerapp zoals Flacbox.
{{% /ls-details %}}

{{% ls-details title="Kan ik 24-bit of 96kHz (of hoger) FLAC afspelen op de iPhone?" closed="true" %}}
Ja. Flacbox ondersteunt hi-res uitvoer tot 384 kHz. Om boven 48 kHz op echte resolutie af te spelen, sluit je een externe USB DAC aan, want de ingebouwde uitvoer van de iPhone hersamplet de audio voor elke app.
{{% /ls-details %}}

{{% ls-details title="Converteert Flacbox FLAC naar een ander formaat?" closed="true" %}}
Nee. Flacbox speelt FLAC af in de originele lossless kwaliteit zonder conversie. Effecten en DSP worden alleen live tijdens het afspelen toegepast en veranderen je bestanden nooit.
{{% /ls-details %}}

{{% ls-details title="Verlies ik kwaliteit bij het converteren van FLAC naar ALAC?" closed="true" %}}
Nee. FLAC en ALAC zijn beide lossless, dus de conversie is bit-perfect. Je besteedt alleen tijd en geeft gemak op, want je eindigt met twee bibliotheken om te onderhouden en je moet na bewerkingen opnieuw synchroniseren.
{{% /ls-details %}}

{{% ls-details title="Welke audioformaten ondersteunt Flacbox?" closed="true" %}}
Meer dan 120 formaten, waaronder FLAC, DSD (DSF en DFF), ALAC, APE, WAV, AIFF, WV, OGG, OPUS, MP3, AAC, M4A, WMA en zelfs tracker- en MOD-muziek zoals MOD, XM, IT en S3M.
{{% /ls-details %}}

{{% ls-details title="Heeft Flacbox een equalizer, effecten en een visualizer?" closed="true" %}}
Ja. Het heeft een 10-bands equalizer met presets en een voorversterker. Het heeft ook een professionele BASS-engine met elf realtime effecten (reverb, delay, multi-tap echo, crossfeed, compressor, chorus, flanger, phaser, auto-wah, distortion en stereo rotation), plus EBU R128-volume-egalisatie, een DSP-processor met 14 filters en een schermvullende Milkdrop-visualizer met 500 presets.
{{% /ls-details %}}

{{% ls-details title="Kan ik FLAC streamen vanaf mijn NAS of cloud?" closed="true" %}}
Ja. Flacbox verbindt met meer dan 30 cloudservices en met een NAS of computer via SMB, WebDAV, DLNA, FTP, SFTP en NFS. Je hele bibliotheek is beschikbaar zonder bestanden naar je iPhone te kopiëren, en je kunt tracks altijd downloaden voor offline afspelen.
{{% /ls-details %}}

{{% ls-details title="Is Flacbox echt gratis?" closed="true" %}}
Flacbox is gratis te downloaden, met kernfuncties zoals de equalizer, cloud-streaming en offline afspelen. Premium verwijdert de limieten van de gratis versie op cloudaccounts, afspeellijsten en offline mappen, en komt als eenmalige levenslange aankoop of een maandelijks of jaarlijks abonnement, met Delen met gezin.
{{% /ls-details %}}
