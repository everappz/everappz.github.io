---
title: "Spillelister"
date: 2020-02-01
description: "Lær hvordan du oppretter, importerer, administrerer og tilpasser spillelister i Flacbox på iPhone, iPad og Mac. Bygg spillelister fra sky- og lokale filer, importer M3U / M3U8 / CUE, omorganiser sanger, rediger omslagsillustrasjon, arkiver til ZIP, eksporter til M3U / CSV / TXT og bruk frakoblet modus."
keywords: [
  "Flacbox spillelister", "importer M3U spilleliste", "spillelistehåndtering",
  "opprett spilleliste iPhone", "lyd spillelister Flacbox",
  "tilpasset spillelistebilde", "slett sanger fra spilleliste",
  "sorter spilleliste Flacbox", "VoiceOver spilleliste omorganisering",
  "Flacbox M3U eksport", "Flacbox CSV eksport", "Flacbox spilleliste arkiv",
  "Flacbox spilleliste frakoblet modus", "Flacbox CUE import", "Flacbox duplikatsanger"
]
tags: ["guide", "flacbox", "spillelister"]
readingTime: 7
---


I Spillelister-seksjonen finner du nyttige verktøy for å administrere musikksamlingene dine. Dette området viser alle spillelistene dine på ett sted. Øverst er det en **"..."**-knapp i navigasjonslinjen som åpner en meny med ulike spillelistealternativer, pluss en verktøylinje med hurtighandlinger som Søk, Spill alle og Stokk alle. Hver spilleliste har også sin egen **"..."**-knapp ved siden av tittelen, som gir deg flere alternativer bare for den spillelisten.

Spillelister i Flacbox kan inneholde en blanding av online skysanger, offline nedlastede filer og lokale filer fra enheten din — alle i én spilleliste — og spilles sømløst sammen.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Spillelister Hovedskjerm" image="/docs/guide/flacbox/img/playlists-main.webp" >}}
{{< /cards >}}

## Opprette en Spilleliste

Å opprette en ny spilleliste er enkelt. Du har to alternativer: trykk på **+**-knappen, eller trykk på **"..."**-knappen øverst til høyre i navigasjonslinjen og velg Ny spilleliste. Gi spillelisten et meningsfylt navn og trykk deretter på Lagre.

Dette utløser dialogen Legg til sanger, der du kan plukke ut sporene du ønsker å inkludere i den nye spillelisten. Spor er praktisk kategorisert etter kildetype:

- **Bibliotek** — spor som allerede er i musikkbiblioteket ditt.
- **Filer i denne applikasjonen** — lydfiler i appens Documents-mappe (lastet ned fra skylagring, importert via Wi-Fi Drive eller lagt til gjennom Finder-fildeling).
- **Filer på denne enheten** — lydfiler som befinner seg andre steder på enheten din, ikke i denne appen.
- **Tilkoblinger** — online filer i de tilkoblede skylagringstjenestene dine.

Som standard kan du bare legge til ett spor én gang i en spilleliste. Hvis du vil tillate duplikater, aktiver denne funksjonen i Innstillinger → Bibliotek → Spillelister → Duplikater i en spilleliste → Aktiver.

## Importer Spilleliste

I Flacbox har vi lagt til M3U / M3U8 / CUE-filimport slik at du ikke trenger å gjenskape spillelister manuelt etter å ha byttet fra en annen spiller.

Gå først til Spillelister-seksjonen. Trykk deretter på Mer-knappen øverst til høyre. Velg Importer spilleliste fra menyen.

På neste skjerm, velg filplassering. Støttede alternativer inkluderer:

- Tilkoblet skylagring
- Filer i appen
- Filer på enheten din

Velg tilkoblet skylagring og åpne mappen som inneholder spillelistefilen. Støttede spillelistefil-utvidelser inkluderer M3U, M3U8 og CUE. Velg spillelistefilen og trykk på Ferdig for å bekrefte valget ditt.

Appen analyserer spillelistefilen, oppretter en liste over spor og finner disse filene på lagringen for å kompilere en endelig spilleliste, som deretter importeres til musikkbiblioteket. Viktig: M3U / CUE-filen må inneholde riktige stier til mediefilene, og filene må faktisk finnes på disse stiene i lagringen din. Les mer om spillelisteimport [her](/docs/howto/how-to-import-m3u-playlist-to-evermusic-and-flacbox).

## Spilleliste Detaljskjerm

Når du åpner en spilleliste, vises Spilleliste Detaljskjermen. Du finner en **"..."**-knapp øverst til høyre med spillelistealternativer, og tre knapper under kunstverket: Søk, Fortsett avspilling, Spill alle og Stokk alle. Det er også en avkrysningsboks for Frakoblet modus for å slå på og av fullstendig frakoblet synkronisering av spillelisten.

- **Fortsett avspillingen** — gjenopprett den sist lagrede avspillingsposisjonen for denne spillelisten.
- **Søk** — utfør et søk i gjeldende spilleliste.
- **Spill av alt** — legg til alle spor fra gjeldende spilleliste i spillerkøen.
- **Bland alle** — som **Spill av alt**, men stokker sporene før de legges til i lydspillerkøen.
- **Offline-modus** — last ned alle spor fra denne spillelisten til lokale filer. Nye elementer som legges til i spillelisten, lastes også automatisk ned.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Spilleliste Detaljskjerm" image="/docs/guide/flacbox/img/playlist-details-screen.webp" >}}
{{< /cards >}}

## Flere Handlinger for en Spilleliste på Spillelister-Skjermen

Du kan åpne handlinger for en spilleliste ved å trykke på **"..."**-knappen ved siden av spillelistetittelen. Tilgjengelige handlinger:

- **Spill av alt** — legger spillelistespor til en ny spillerkø.
- **Spill av neste** — legger spillelistespor til toppen av den eksisterende spillerkøen.
- **Spill av senere** — legger spillelistespor til bunnen av den eksisterende spillerkøen.
- **Rediger bilde** — endre kunstverket for spillelisten.
- **Aktiver offline-modus** — slå på frakoblet modus for spillelisten. Både eksisterende og nye spor lastes ned automatisk. Les mer om frakoblet modus [her](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).
- **Eksporter liste** — eksporter denne spillelisten til **M3U / M3U8 / CSV / TXT** som beskrevet [her](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).
- **Legg til i arkiv** — arkiver denne spillelisten (inkludert m3u-fil, albumomslag og alle spor) i en enkelt ZIP som beskrevet [her](/docs/howto/how-to-archive-zip-playlists-albums-artists-and-genres-in-evermusic-flacbox-and-transfer-to). Premiumfunksjon.
- **Legg til sanger** — legg til flere sanger i gjeldende spilleliste.
- **Gi nytt navn** — gi nytt navn til spillelisten.
- **Slett spilleliste** — slett spillelisten fra musikkbiblioteket. **Denne handlingen kan ikke angres.**

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Flere Handlinger for en Spilleliste på Spillelister Hovedskjermen" image="/docs/guide/flacbox/img/more-actions-for-playlist-in-playlists-main-screen.webp" >}}
{{< /cards >}}

## Flere Handlinger for en Spilleliste på Spilleliste Detaljskjermen

Du kan åpne handlinger for en spilleliste ved å trykke på **"..."**-knappen øverst til høyre. Tilgjengelige handlinger:

- **Velg** — aktiver sporvalg-modus, nyttig for å slette flere spor fra spillelisten eller endre rekkefølgen.
- **Spill av neste** — legg spillelistespor til toppen av den eksisterende spillerkøen.
- **Spill av senere** — legg spillelistespor til bunnen av den eksisterende spillerkøen.
- **Legg til sanger** — legg til nye sanger i spillelisten.
- **Endre rekkefølgen på sangene** — endre manuelt rekkefølgen på sanger i spillelisten ved hjelp av dra og slipp.
- **Gi nytt navn** — gi nytt navn til gjeldende spilleliste.
- **Rediger bilde** — endre albumkunstverk for gjeldende spilleliste.
- **Eksporter liste** — eksporter denne spillelisten til **M3U / M3U8 / CSV / TXT**. Les mer [her](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).
- **Legg til i arkiv** — ZIP gjeldende spilleliste inkludert alle spor og m3u-fil. Les mer [her](/docs/howto/how-to-archive-zip-playlists-albums-artists-and-genres-in-evermusic-flacbox-and-transfer-to).
- **Sorter** — endre rekkefølgen på spor i spillelisten. Sorteringsalternativer inkluderer **Tittel på sporet, Nummer på sporet, Album, Artist, Albumartist, Sjanger, Komponist, Vurdering, År, Slag per minutt, Varighet, Filnavn, Filmodifiseringsdato, Filopplastingsdato** og **Manuell**. Alternativet **Manuell** sortering tillater manuell omorganisering av sanger ved hjelp av dra og slipp.
- **Søk** — søk etter en bestemt sang i gjeldende spilleliste.
- **Rutenett / Liste** — endre skjermoppsettspresentasjonen.
- **Slett spilleliste** — slett spillelisten fra musikkbiblioteket. Denne handlingen sletter ikke spor fra lagringen din, men **kan ikke angres**.

## Endre Sangrekkefølge i en Spilleliste

For å endre rekkefølgen på sanger i en spilleliste, trykk på **"..."**-knappen øverst til høyre og velg **Velg** for å gå inn i valg-modus. Bruk omorganiseringskontrollen og dra-og-slipp-bevegelsene ved siden av hvert spor for å flytte dem opp eller ned. Trykk på omorganiseringskontrollen for å flytte sporet til toppen av listen. For å gå ut av valg-modus og bruke endringene, trykk på **Ferdig**.

For en enda enklere arbeidsflyt på lange spillelister, velg Flere handlinger → Endre rekkefølgen på sangene for å gå inn i dedikert dra-og-slipp omorganiserings-modus.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Omorganiser Sanger i en Spilleliste" image="/docs/guide/flacbox/img/playlist-details-rearange-songs.webp" >}}
{{< /cards >}}

## Endre Spillelistens Omslagsbilde

For å endre omslagsbildet for en spilleliste, trykk på **"..."**-knappen øverst til høyre og velg **Rediger bilde**. Velg et bilde fra tilgjengelige kilder (Bilder, Filer, skylagring eller et generert kunstverk fra et spor i spillelisten), og bekreft ved å trykke på **Ferdig**.

## Legge til Sanger i en Spilleliste

Åpne spillelisten og trykk på **"..."**-knappen øverst til høyre, velg deretter **Legg til sanger** for å åpne en dialog. Velg sporene du vil legge til og bekreft ved å trykke på **Ferdig**.

## Slette Flere Sanger fra en Spilleliste

Åpne spillelisten, trykk på **"..."**-knappen øverst til høyre og velg **Velg** for å gå inn i valg-modus. Velg sporene du vil slette og trykk på **Fjern fra spilleliste** nederst på skjermen. Bekreft ved å trykke på **Ferdig**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Valg-Modus i Spilleliste Detaljskjermen" image="/docs/guide/flacbox/img/selection-mode-playlist-details-screen.webp" >}}
{{< /cards >}}

## Sporalternativer

Hvert spor i en spilleliste har en liste over handlinger, tilgjengelig ved å trykke på **"..."**-knappen. Hvis du ikke kan se alle handlinger, rull ned for å se dem. Du kan slette sporet fra spillelisten, laste det ned, redigere lydtagger og mer.

- **Spill av neste** — legger sporet til toppen av spillerkøen.
- **Spill av senere** — legger sporet til bunnen av spillerkøen.
- **Legg til i spilleliste** — legger sporet til en annen spilleliste.
- **Legg til i favoritter** — merker sporet som en favoritt for rask tilgang.
- **Last ned** — gjør sporet tilgjengelig frakoblet. Det vises i overføringskøen og fanen **Lokale filer** i seksjonen **Filer i denne applikasjonen** i musikkbiblioteket.
- **Rediger lydtagger** — åpner den innebygde taggeditoren for å endre spormetadata.
- **Åpne i** — eksporterer sporet og åpner det i en annen app.
- **Vis i mappe** — avslører mappen der lydfilen befinner seg.
- **Vis i Finder** — for filer importert fra Mac-en din, avslører dette mappen der lydfilen befinner seg på Mac-en din.
- **Fjern fra spilleliste** — sletter sporet fra spillelisten.
- **Slett fra skylagring** — sletter sporet fra spillelisten og den tilknyttede skytjenesten. **Denne handlingen kan ikke angres.**
- **Slett fra biblioteket** — sletter sporet fra musikkbiblioteket, og etterlater filen i lagringen urørt.

## Tilgjengelighet

Flacbox er fullt tilgjengelig med **VoiceOver**-teknologi, som sikrer at hver komponent har en godt utformet etikett og beskrivelse. Når VoiceOver er aktiv, oversetter appen brukergrensesnittet til **Tekstmodus**, og viser bare tilgjengelige og nyttige elementer for å forbedre navigasjonshastigheten og bekvemmeligheten. Du kan også aktivere Tekstmodus i Innstillinger → Tilgjengelighet → Tekstmodus.

### Justere Sporposisjon i en Spilleliste med VoiceOver

1. Åpne en spilleliste og trykk på **Mer**-knappen.
2. Velg **Endre rekkefølgen på sangene**. Visningen bytter til redigeringsmodus.
3. Trykk på omorganiserings-indikator-ikonet nær spornavnet for å gi det fokus.
4. **Dobbelttrykk** raskt på omorganiserings-indikatorikonet. På det andre trykket, ikke slipp fingeren — hold den til du hører en lyd som indikerer at cellen er klar til å bli flyttet.
5. Nå kan du flytte cellen til en ny posisjon.

Andre komponenter fungerer som forventet ved å bruke system-leverte VoiceOver-mønstre.
