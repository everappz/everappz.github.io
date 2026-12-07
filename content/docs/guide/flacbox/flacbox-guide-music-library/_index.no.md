---
title: "Musikkbibliotek"
date: 2020-02-01
description: "Lær hvordan du bygger, organiserer og synkroniserer musikkbiblioteket ditt i Flacbox på iPhone, iPad og Mac. Legg til spor manuelt eller synkroniser fra skytjenester, administrer metadata, albumomslagsbilder, spillelister, favoritter, nylige og bokmerker. Inkluderer hi-res lydstøtte, MusicBrainz-taggredigerer, online og offline synkronisering og personaliseringsalternativer."
keywords: [
  "Flacbox musikkbibliotek", "synkroniser musikk fra sky", "organiser musikk-metadata",
  "rediger lydtagger Flacbox", "offline musikk synkronisering", "importer lokal musikk",
  "Flacbox spillelisteadministrasjon", "albumomslagssøk Flacbox",
  "iPhone musikk-metadata", "Flacbox app guide",
  "Flacbox MusicBrainz", "Flacbox normaliser tagger",
  "Flacbox hi-res musikkbibliotek", "Flacbox FFmpeg bibliotek",
  "Flacbox soloalbum", "Flacbox komponistvisning"
]
tags: ["musikk", "guide", "flacbox", "bibliotek"]
readingTime: 11
---


Å administrere musikkbiblioteket ditt er enkelt med Flacbox, der du uanstrengt kan organisere alle sporene dine — lokale FLAC, ALAC, DSD, MP3, M4A, OGG, WMA, APE og dusinvis av andre formater — i én søkbar samling. Du har to alternativer for å bygge musikkbiblioteket ditt: manuell tillegging (du velger nøyaktig hva som legges til) eller automatisk synkronisering (Flacbox skanner utpekte skymapper og legger til nye filer automatisk når de dukker opp).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Musikkbibliotek Albumvisning" image="/docs/guide/flacbox/img/media-library-albums.webp" >}}
{{< /cards >}}

## Manuell Tillegging

For å legge til spor manuelt, trykk på ikonet **Legg til musikk** øverst til venstre og velg mapper eller filer fra en tilkoblet skylagringstjeneste eller filer på enheten din. Når du legger til spor i biblioteket, opprettes det bare lenker til disse sporene — de faktiske filene forblir på de opprinnelige stedene for å spare verdifull diskplass. Hvis du vil gjøre spor tilgjengelige offline, kan du bruke handlingen Last ned fra alternativmenyen eller aktivere frakoblet modus for spillelister og sporsamlinger.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Legg til sanger i musikkbiblioteket" image="/docs/guide/flacbox/img/library-add-songs.webp" >}}
{{< /cards >}}

Du kan også dra-og-slippe filer inn i biblioteket i Mac-versjonen, eller bruke **Åpne filene...** / **Åpne en mappe...** fra systemets filvelger på iPhone og iPad.

## Fortsett Avspilling

Gjenopprett lydspillerkøen fra den sist lagrede posisjonen hvis denne funksjonen er aktivert i applikasjonsinnstillingene. Aktiver både **Lagre avspillingskø** og **Lagre avspillingsposisjon** i Innstillinger → Lydavspiller → Generelt for best opplevelse. Når aktivert, vises en knapp **Fortsett avspillingen** øverst på hvert mappe-, album-, artist-, sjanger- og spillelisteskjermbilde. Trykk på den for å hoppe rett tilbake til nøyaktig det sporet og den posisjonen du sist forlot.

## Plasseringer

Alle sporene i biblioteket ditt er gjennomtenkt gruppert etter kildetype og musikktagger. Du kan filtrere sanger etter plassering ved å bruke **Flere handlinger**-knappen øverst til høyre og velge **Filtrer**.

### Nettfiler

Denne seksjonen viser musikk fra dine tilkoblede skylagringstjenester. Sporene her strømmes på forespørsel; ingenting tar lokal lagringsplass med mindre du eksplisitt laster ned eller aktiverer frakoblet modus.

### Filer i Denne Applikasjonen

Her finner du musikk tilgjengelig for offline avspilling, hentet fra de lokale filene dine. Dette inkluderer filer i appens Documents-katalog: alt du har lastet ned, overført via Wi-Fi Drive eller importert gjennom fildeling i Finder.

### Filer på Denne iPhone / iPad / Mac

Denne kategorien inkluderer musikk importert til applikasjonen fra enheten din, lagt til via systemdialogen **Åpne filer…**. De originale filene forblir på sin opprinnelige plassering; Flacbox beholder bare en lenke til dem.

## Kategorier

Når du legger til spor i musikkbiblioteket ditt, leser appen automatisk lydtaggene deres og organiserer dem i kategorier som Sanger, Uspilte sanger, Album, Albumartister, Artister, Sjangre og Komponister.

## Tagg-gruppering

Disse kategoriene hjelper deg å organisere spor etter musikktagger. Når du legger til spor i musikkbiblioteket, leser appen metadataene og grupperer dem etter disse kategoriene. Hvis du ikke ser alle albumene dine, sørg for at appen har skannet hvert spor. Du kan sjekke skannefremdriften i Innstillinger → Bibliotek → Skanning av metadata → Filer behandlet i biblioteket. For lokale filer kan du også skanne offline-mapper på nytt i Innstillinger → Bibliotek → Skanning av lokal lagring → Skanning av lokale mapper → Start skanning. Etter at metadataavleseren har fullført alle operasjoner, ser du følgende kategorier i musikkbiblioteket ditt:

- **Sanger** — alle sanger gruppert etter TRACK_TITLE-taggen. Du kan sjekke sorteringsrekkefølgen via menyen Flere handlinger øverst til høyre.
- **Uspilte sanger** — alle sanger som aldri har blitt spilt.
- **Albumer** — sanger gruppert etter ALBUM_NAME-taggen, og ignorerer artist-, albumartist- og komponisttagger. Hvis du har flere album med samme navn, men forskjellige artister, bør du vurdere sorteringen Eksklusive album som er beskrevet nedenfor.
- **Albumartister** — sanger gruppert kun etter ALBUM_ARTIST_TAG. Nyttig for å holde kompillasjoner og samarbeid ryddig adskilt fra soloarbeid.
- **Artister** — sanger gruppert kun etter ARTIST_TAG.
- **Sjangre** — sanger gruppert etter GENRE-taggen.
- **Komponister** — sanger gruppert etter COMPOSER-taggen — uvurderlig for klassiske musikkbiblioteker der 'komponist' er den primære navigasjonsaksen.

## Favoritter

Du kan merke sanger som favoritter på lydspillerskjermen eller ved hjelp av alternativmenyen. Favoritter vises i sin egen seksjon slik at du kan finne dem med ett trykk.

## Nylige

Denne seksjonen viser alle nylig avspilte spor. Du kan tilpasse hvor mange elementer listen beholder i Innstillinger → Bibliotek → Nylige → Antall elementer i listen, og eksportere listen til M3U / CSV / TXT for å sikkerhetskopiere lyttehistorikken din.

## Bokmerker

Du kan opprette lydbokmerker mens en sang spilles og administrere dem på dette skjermbildet — perfekt for lydbøker, lange mikser, forelesninger eller bare merke refrenet til et favorittspor. Detaljerte instruksjoner om å jobbe med lydbokmerker er tilgjengelige [her](/docs/guide/evermusic/evermusic-guide-music-library).

## Øverste Verktøylinje

Rett under navigasjonslinjen tilbyr den øverste verktøylinjen flere praktiske handlinger: Søk, Spill alle, Shuffle alle og Fortsett avspilling. Du kan vise eller skjule denne verktøylinjen med en enkel sveip ned-bevegelse.

## Søk

Søkefunksjonen lar deg finne et bestemt spor, artist, album eller sjanger i musikkbiblioteket ditt. På søkeskjermen har du tilgang til handlingene Sorter, Filtrer og Rutenett- / Listevisning. Søk kjører lokalt mot musikkbibliotekdatabasen, så det fungerer fullt offline og returnerer resultater mens du skriver.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Musikkbibliotek Søk" image="/docs/guide/flacbox/img/media-library-search.webp" >}}
{{< /cards >}}

## Alternativmeny

Hvert spor i musikkbiblioteket ditt har en meny med flere handlinger, tilgjengelig ved å trykke på tre-prikker-knappen nær spornavnet. Disse handlingene varierer avhengig av om det gjelder en enkelt sang eller en del av en samling.

### For Individuelle Sanger

- **Spill av neste** — legger sangen til toppen av spillerkøen.
- **Spill av senere** — legger sangen til bunnen av spillerkøen.
- **Legg til i spilleliste** — legger sangen til en spilleliste.
- **Legg til i favoritter** — merker sangen som favoritt for rask tilgang.
- **Last ned** — lagrer sangen i lokale filer. Den vises i **Lokale filer**-fanen og **Filer i denne applikasjonen**-seksjonen.
- **Rediger lydtagger** — åpner den innebygde lydtaggredigeren for å fikse manglende metadata; merk at dette endrer sangen i lagringen din.
- **Vis i mappe** — avslører mappen der lydfilen er lagret.
- **Vis i Finder** — for filer importert fra Mac, avslører denne handlingen mappen der lydfilen er plassert på Mac-en.
- **Åpne i** — eksporterer lydfilen til en annen app.
- **Slett fra skylagring** — fjerner filen fra både musikkbiblioteket og skylagringen. **Denne handlingen er irreversibel.**
- **Slett fra biblioteket** — sletter sangen fra musikkbiblioteket ditt, men filen forblir i lagringen. Hvis automatisk synkronisering er aktivert og filen finnes på ekstern lagring, dukker den opp igjen i biblioteket ditt etter en synkronisering.

### For Sangsamlinger

For sangsamlinger som Album, Artister, Sjangre eller Komponister, inkluderer alternativmenyen følgende handlinger.

- **Spill av alt** — erstatter spillerkøen med sanger fra den valgte samlingen.
- **Spill av neste** — legger til sanger fra denne samlingen øverst i spillerkøen.
- **Spill av senere** — legger til sanger fra denne samlingen nederst i spillerkøen.
- **Legg til i spilleliste** — inkluderer sanger fra denne samlingen i en spilleliste, med mulighet for å opprette en ny.
- **Aktiver offline-modus** — laster ned sanger fra denne samlingen til lokale filer. Filer vises i **Lokale filer**-fanen og **Filer i denne applikasjonen**-seksjonen. Hvis nye elementer legges til i samlingen på serveren, lastes de ned automatisk.
- **Rediger bilde** — endre albumomslagsbildet for sangsamlingen.
- **Legg til i arkiv** — pakk hele samlingen inn i én ZIP-fil for enkel sikkerhetskopiering eller overføring (Premium-funksjon).
- **Eksporter liste** — eksporter samlingen til M3U, CSV eller TXT for bruk i andre spillere eller for arkivering.
- **Slett fra biblioteket** — fjerner sangsamlingen fra musikkbiblioteket ditt. Denne handlingen sletter ikke de faktiske filene fra lagringen. Hvis automatisk synkronisering er aktivert og filene finnes på ekstern lagring, dukker de opp igjen i biblioteket ditt etter en synkronisering.

## Valgmodus

Du kan aktivere valgmodus ved hjelp av Flere handlinger-knappen øverst til høyre. I denne modusen kan du velge flere spor på en gang og utføre massehandlinger: legge til i spilleliste, merke som favoritt, slette fra biblioteket, laste ned og mer.

## Albumdetaljer

Når du åpner seksjonene Artister, Albumartister eller Komponister, ser du en bryter for Sanger / Alle album / Eksklusive album / Soloalbum.

- **Sanger** — viser alle sanger der denne Artisten / Albumartisten / Komponisten vises i lydtaggene.
- **Alle album** — viser kompillasjonsalbum og alle album der artisten er til stede i det hele tatt.
- **Eksklusive album** — viser album der den angitte artisten er den eneste artisten med det albumnavnet.
- **Soloalbum** — viser album der bare den angitte artistens spor vises, selv om andre artister har album med samme navn.

Dette er særlig nyttig for å rydde opp i rotete 'Various Artists'-kompillasjoner i store biblioteker.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Albumdetaljskjerm" image="/docs/guide/flacbox/img/media-library-album-details-screen.webp" >}}
{{< /cards >}}

## Innstillinger

Trykk på Flere handlinger → Innstillinger for å konfigurere musikkbibliotekpreferansene dine.

### Skanning av metadata

Når du legger til spor i biblioteket, begynner metadataavleseren å jobbe. Denne bakgrunnsprosessen leser alle metadata fra sporene dine og organiserer dem etter Artist, Album, Sjanger og Komponist. Du kan justere lesehastigheten for metadata for å laste data raskere. Vær klar over at raskere lesing bruker mer energi. Du kan også slå av metadataavleseren helt og vise filnavn i stedet for tagginformasjon.

Viktig: metadataavleseren oppdaterer bare metadata i musikkbiblioteket ditt og endrer ikke filene som er lagret i skykontoen din eller på lokal lagring. Hvis du vil redigere metadata for lydfiler, kan du gjøre det med den innebygde taggredigereren, som du åpner fra den tilhørende handlingen i alternativmenyen.

### Tilgjengelige moduser for metadataavleseren

- **Deaktivert** — metadataavleseren er slått av, og filnavn vises i stedet for lydtaggdata.
- **Nåværende sang** — applikasjonen leser bare metadata for sangen som spilles nå. Bruk dette alternativet hvis du har en treg nettverkstilkobling, slik at metadataavleseren ikke sender mange forespørsler til skyserveren, noe som kan forårsake avbrudd i avspillingen.
- **Avspillingskø** — appen leser metadata for alle sanger i lydspillerens kø.
- **Bibliotek** — appen leser metadata for alle sanger i musikkbiblioteket.

Når bryteren **Bakgrunnsskanning** er på, fortsetter metadataavleseren å jobbe i bakgrunnen. Merk at hvis appen bruker mye energi under lydavspilling, kan iOS-operativsystemet sette den på pause.

Så hvis du har en stor musikksamling, er det lurt å bruke skrivebordsversjonen av applikasjonen til synkronisering av metadata. Deretter kan du bruke funksjonen Sikkerhetskopiering og gjenoppretting i appinnstillingene til å overføre det synkroniserte biblioteket fra datamaskinen til mobilen.

Når alternativet **Normaliser koding av metadata** er aktivert, normaliserer appen automatisk metadatakodingen for alle sanger i musikkbiblioteket. Dette løser problemer der kodingen av lydtagger er ødelagt (for eksempel etter redigering av filer på en Windows-PC) og hindrer at feil tegn vises i sporinformasjonen.

Handlingen **Last inn metadata på nytt** merker hver fil i musikkbiblioteket ditt som om den mangler metadata, slik at metadataavleseren oppdaterer hver post.

Trykk på **Start metadataskanning** for å starte avleseren manuelt. Fremdriften vises nedenfor.

### Skanning av skylagring

Automatisk synkronisering av nettmusikk lar deg legge til spor fra tilkoblede skytjenester i musikkbiblioteket automatisk. For å aktivere denne funksjonen går du til Innstillinger → Bibliotek → Skanning av skylagring og velger **Skymapper**.

Når dette alternativet er aktivert, skanner applikasjonen alle valgte mapper, finner støttede lydfiler og legger dem sømløst inn i biblioteket ditt. Du kan starte eller stoppe skanningen ved å trykke på **Start skanning** eller **Stopp skanning**.

Synkronisering av nettmusikk fungerer bare når appen er i forgrunnen, noe som betyr at synkronisering av et stort bibliotek kan ta litt tid. For å fremskynde prosessen lar du appen være åpen, kobler den til en strømkilde og aktiverer Vindu → Forhindre skjermlås i applikasjonsinnstillingene.

Alternativt kan du utføre synkronisering av nettmusikk i skrivebordsversjonen av appen og overføre musikkbiblioteket til iOS-versjonen med funksjonen Sikkerhetskopiering og gjenoppretting.

Du kan også angi hvor ofte skymappene dine skal skannes med **Skanningsintervall**. Hvis du setter intervallet til Umiddelbart, starter synkroniseringen hver gang du åpner applikasjonen.

### Offline Synkronisering

Synkroniserte offline-mapper konfigureres i Innstillinger → Filbehandler, og lokale mapper skannes i Innstillinger → Bibliotek → Skanning av lokal lagring.

#### Synkroniserte Offline-mapper

Når du gjør en skymappe tilgjengelig offline (via menyen Flere handlinger), vises den i seksjonen Lokale filer → Offline-mapper. Appen laster ned innholdet til enheten din. Hvis du gjør endringer i mappen i skyen, for eksempel legger til, fjerner eller oppdaterer filer, oppdager appen endringene og oppdaterer den lokale kopien automatisk.

På dette skjermbildet kan du starte synkroniseringen av offline-mappen manuelt, vise offline-mappen i mappen den ligger i og deaktivere offline-modus for mappen. Når du deaktiverer offline-modus, fjernes alle lokale kopier av filene fra enheten din.

#### Synkroniseringsintervall for offline-mapper

Du kan angi hvor ofte appen skal sjekke offline-mapper for endringer.

#### Skanning av lokale mapper

Trykk på **Start skanning** for å skanne alle lokale mapper i applikasjonens Documents-katalog etter støttede lydfiler. Alle disse lokale filene legges sømløst til i musikkbiblioteket ditt. Lokale filer som ligger på enheten din, men utenfor denne applikasjonen, må legges til i musikkbiblioteket manuelt, fordi appen på grunn av sikkerhetsbegrensninger i iOS / macOS ikke har tilgang til filer utenfor applikasjonens Documents-katalog.

#### Viktig

Det er lurt å starte offline musikksynkronisering med jevne mellomrom for å holde musikkbiblioteket ditt oppdatert med de lokale filene dine.

### Personalisering

I denne seksjonen kan du tilpasse stilen på musikkbibliotekskjermen etter dine ønsker. To alternativer er tilgjengelige: Enkel meny og Fanemeny. Du kan også slå visning av albumomslag på albumdetaljskjermer av eller på.

### Albumomslagsbilder

Her kan du konfigurere hvordan applikasjonen laster inn og lagrer albumomslag.

- **Nettverkstype** — velg Wi-Fi eller Wi-Fi og mobildata for nedlasting av omslag.
- **Last inn albumomslag for nettfiler** — når aktivert, lastes innebygde albumomslag inn for filer lagret i skylagring. Dette kan bruke ekstra mobildata.
- **Søk i mappen** — når aktivert og et spor ikke har et innebygd omslag, ser appen etter JPEG- eller PNG-bilder i samme mappe og bruker dem som albumomslag.
- **Kvalitet** — velg kvaliteten på albumomslagene som lagres på enheten din.
- **Vis i mappe** — åpne mappen der albumomslag er hurtigbufret, slik at du kan administrere eller sikkerhetskopiere dem.
- **Slett alle** — slett hurtigbufrede albumomslag for å frigjøre lagringsplass og tvinge appen til å laste dem inn på nytt ved behov.

Som standard sjekker appen sporene dine for innebygde albumomslag og viser dem hvis de finnes. Hvis det ikke finnes innebygde albumomslag og alternativet **Søk i mappen** er aktivert, ser appen etter JPEG- eller PNG-bilder i mappen sporene ligger i og bruker dem som albumomslag for alle spor i den mappen.

### Spillelister

Du kan aktivere alternativet for å legge til den samme sangen i en spilleliste to ganger. Som standard er dette alternativet deaktivert.

### Nylige

Du kan administrere listen over nylig avspilte sanger.

- **Slett liste** — slett hele listen over nylig avspilte sanger.
- **Antall elementer i listen** — angi antallet elementer som vises i listen.
- **Eksporter liste** — eksporter listen over nylig avspilte sanger til M3U, CSV eller TXT. Detaljerte instruksjoner er tilgjengelige [her](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Favoritter

Du kan administrere listen over favorittsangene dine.

- **Samtidig redigering** — når aktivert, legges en sang du legger til i favoritter, til både i musikkbiblioteket og i filseksjonen samtidig.
- **Slett liste** — slett hele listen over favorittsanger.
- **Eksporter liste** — på samme måte som for Nylige, eksporter favorittlisten til M3U, CSV eller TXT.

### Slett Bibliotek

Denne handlingen sletter databasen for musikkbiblioteket, men musikkfilene dine i lagringen forblir urørt.

### Elementer per side

Som standard bruker applikasjonen paginering for å redusere innlastingstiden og holde store biblioteker responsive. Du kan imidlertid deaktivere dette alternativet og la applikasjonen laste inn alle tilgjengelige data på en gang. For å gjøre det åpner du applikasjonsinnstillingene, blar ned til Personalisering → Elementer per side og velger Alle elementer.
