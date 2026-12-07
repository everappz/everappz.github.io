---
title: "Inställningar"
date: 2020-01-01
description: "Utforska alla inställningar i Evermusic inklusive ljudkonfiguration, synkronisering av musikbibliotek, offlinemappar, metadata, personalisering, tillgänglighet, widgets, CarPlay och säkerhetskopieringsalternativ."
keywords: [
  "Evermusic", "inställningar", "ljudinställningar", "synkronisering av musikbibliotek",
  "offlinemappar", "equalizer", "crossfade", "gapless uppspelning",
  "ljudprocessor", "spelliste-inställningar", "premiumuppgradering",
  "återställ köp", "filhanterare", "taggredigerare", "WiFi-enhet",
  "voiceover", "app-säkerhetskopiering", "tillgänglighet", "lokalisering",
  "widgets", "CarPlay", "rumsligt ljud", "ljudtonhöjd"
]
tags: ["evermusic", "guide", "settings"]
readingTime: 16
---


Inställningsskärmen är Evermusics kontrollcentral. Härifrån kan du uppgradera till Premium, konfigurera ljudspelaren, hantera ditt musikbibliotek, konfigurera filhanteraren, anpassa gränssnittet, aktivera widgets och CarPlay, säkerhetskopiera dina data och komma åt hjälp och juridisk information. Avsnitt är grupperade under rubrikerna: **Köp och uppdateringar**, appreferenser, **Hjälp** och **Juridik och integritet**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evermusic Inställningsskärm" image="/docs/guide/evermusic/evermusic-guide-settings/img/settings-main-screen.webp" >}}
{{< /cards >}}

## Köp och Uppdateringar

### Uppgradera till Premium

Uppgradera applikationen till Premium-versionen för att ta bort alla begränsningar. Gratisversionen erbjuder ett livstids köp i appen och två prenumerationsalternativ som låser upp hela funktionsuppsättningen.

Family Sharing är aktiverat för alla köp och planer, så du kan dela Premium-versionen med familjemedlemmar.

Du kan läsa mer om köp och Premium-versionen här: [Vad är skillnaden mellan Evermusic och Evermusic Premium](/docs/faq/evermusic/what-is-the-difference-between-evermusic-and-evermusic-premium/).

#### Evermusic Free (blå ikon) vs Evermusic Pro (röd ikon)

Evermusic publiceras på App Store under två olika ikoner/färger:

- **Evermusic Free (blå ikon)** är uppdelat i **två separata App Store-appar med olika bundle-ID** — en för **iOS / iPadOS** och en dedikerad för **macOS** (Universell binärfil som körs på både **Apple Silicon och Intel Mac**). Premium-köp i appen **delas mellan iOS och Mac blå appar via iCloud** — köp Premium på iPhone och det aktiveras automatiskt på Mac (och vice versa), så länge båda enheterna använder samma Apple ID med iCloud aktiverat.
- **Evermusic Pro (röd ikon)** är en **enda App Store-app** med ett **enda bundle-ID** som körs på **iPhone, iPad och Apple Silicon Mac (M1 och senare)**. Den har **samma funktionalitet som Evermusic Free med en aktiverad Premium-plan**. Den röda appen **stödjer inte Intel Mac**, varför dess pris är något lägre än det motsvarande premiumköpet i den blå appen. Evermusic Pro **samlar inte in någon användardiagnostik eller analys alls** — analys är helt inaktiverat i bygget, utan opt-in-alternativ.

Eftersom bundle-ID skiljer sig mellan blå och röd låser ett Premium-köp i appen aktiverat i den blå appen inte upp den röda appen gratis, och vice versa. Om du redan använder den blå appen med Premium aktiverat finns det inget behov av att installera den röda appen — du har redan allt Pro erbjuder.

### Dela Köp Mellan iOS och Mac

Livstids köp och prenumerationer delas mellan iOS och Mac med iCloud. Om du redan äger Premium på iOS, se till att du har den senaste versionen installerad och att iCloud är aktiverat. Starta appen på iOS och vänta en minut för att din köpinformation ska laddas upp till iCloud.

Du kan också trycka på **Återställ köp** i appinställningarna. Installera sedan den senaste appversionen från App Store på din Mac och starta appen. Se till att du har en internetanslutning och är inloggad med samma iCloud och App Store-konto på båda enheterna. Vänta en minut för att appen ska ladda ned köpinformation från iCloud. Premium-versionen bör aktiveras automatiskt på din Mac.

### Återställa Köp på en Ny Enhet

För att återställa ditt köp på en ny enhet, använd **Köp → Återställ köp**. Du kommer att se listan över dina köp. Om något saknas, kontrollera att enheten är ansluten till samma iTunes-konto som användes för att göra köpen och att iCloud är aktiverat.

### Köp

Återställ tidigare köp från den här menyn. Om du stöter på aktiveringsfel, prova att aktivera alternativet **Återställ köp vid appstart**.

### Programuppdatering

Tryck på **Programuppdatering** för att kontrollera om en nyare version av Evermusic är tillgänglig. Appen jämför din installerade version med den senaste versionen på App Store och meddelar dig om en uppdatering rekommenderas.

### Nyheter

Den här menyn blir tillgänglig efter att en ny version släpps. Den visar en sammanfattning av ändringar och nya funktioner som ingår i den senaste uppdateringen.

## Inställningar för Ljudspelaren

Alla inställningar för ljudspelaren är grupperade här: equalizer, crossfade-uppspelning, ljudspelarcache, låtladdning och mer. Inställningar är organiserade i logiska underavsnitt.

### Allmänt

Det här underavsnittet innehåller allmänna uppspelningskö-, ljudutgångs- och statussparingsinställningar.

#### Upprepningsläge

Anger ljudspelarens beteende när ett spår avslutar uppspelning:

- **Upprepa: Alla** – loopar alla spår i din spelarkö.
- **Upprepa: En** – upprepar bara det aktuella spåret.
- **Upprepa: Stoppa** – pausar uppspelning när det aktuella spåret slutar.
- **Upprepa: Avaktiverad** – låter din kö spela igenom utan att upprepa.

#### Blandningsläge

Spelar spåren i en randomiserad ordning. Detta blandar faktiskt kön och spelar spår ett efter ett i den nya ordningen. Tillgängliga värden: **Blanda: Avaktiverad** och **Blanda: Aktiverad**.

#### Uppspelningsmotor

Möjliga värden: **Standard** (AVFoundation) och **Ljudeffekter** (CoreAudio). Som standard används Standard-motorn. Uppspelning med övertoning, rumsljud och tonhöjdsalgoritmen för ljud fungerar bara med Standard. Sömlös uppspelning, ljudeffekter, tonhöjdskorrigering samt ljudutgångens samplingsfrekvens och antal kanaler fungerar bara med Ljudeffekter. När du slår på övertoning eller sömlös uppspelning byter appen till den motor som stöder funktionen. Ljudequalizern fungerar med båda motorerna, men på iPhone och iPad med iOS 17.0–17.6 kan den inte användas samtidigt med övertoning på grund av ett känt iOS-problem: om du slår på den ena stängs den andra av.

De enda begränsningarna med Ljudeffekter är internetströmning av vissa radiostationer och vissa ljudformat, eftersom det inte stödjer varje systemljudformat (som M4A och några andra).

#### Sampelfrekvens för Ljudutgång

Ställ in sampelfrekvensen för ljudutgången från 8 KHz till 384 KHz. Det här alternativet är bara tillgängligt när uppspelningsmotorn Ljudeffekter är vald.

#### Antal Kanaler för Ljudutgång

Ställ in antalet kanaler för ljudutgången — **MONO** eller **STEREO**. Det här alternativet är bara tillgängligt när uppspelningsmotorn Ljudeffekter är vald.

#### Ljudtonhöjdsalgoritm

Välj algoritmen som används för tonhöjdskorrigering. Tillgängliga värden är **Tidsdomänen**, **Spektral** och **Varispeed**. Användbart om du justerar uppspelningshastigheten och vill kontrollera den resulterande ljudkvaliteten.

#### Rumsljud

Rumsljud använder psykoakustiska metoder för att skapa en mer uppslukande ljudupplevelse på stödda hörlurar och högtalaranordningar. Möjliga värden: **Avaktiverad**, **Mono och Stereo**, **Flerkanalig**, **Mono, stereo och multikanal**.

#### Ljudutgångsläge

Bara tillgängligt på iOS. Låter dig aktivera blandat läge så att ljud från den här applikationen blandas med andra applikationer. Du kan hitta instruktioner om hur du använder blandat läge [här](/docs/howto/how-to-record-video-while-playing-music-on-iphone).

#### Spara Uppspelningsposition

Säkerställer att applikationen sparar och återställer uppspelningspositionen för låtar i ditt musikbibliotek.

#### Spara uppspelningskö

Sparar uppspelningskön innan applikationen stängs, vilket gör det enkelt att återuppta från där du slutade.

När båda dessa funktioner är aktiverade, öppna valfri mapp, album, artist eller genre. Du kommer att se åtgärden **Fortsätt uppspelningen** längst upp på skärmen, tillsammans med den senast sparade låten och uppspelningspositionen. Tryck på **Fortsätt uppspelningen** för att återuppta. Tryck bara på den filen för att återuppta uppspelning för en enskild fil.

### Personalisering

Anpassa utseendet på ljudspelarskärmen, välj vilka kontroller som är synliga på spelaren, låsskärmen och statusfältet, och konfigurera hoppa-tid-knapparna.

#### Stil för Ljudspelarskärm

Konfigurera placeringen av verktygsfält och huvudkontroller på ljudspelaren.

#### Albumomslagets Rullningsstil

Välj rullningsstilen för albumomslag på ljudspelarskärmen.

#### Ytterligare Element

Aktivera extra element på ljudspelarskärmen. **Ljudformatinfo** visar det nu spelande spårets tekniska info ovanför omslagsbilden; **Ljudvolymskjutreglage** visar ljudutgångsskjutreglaget under uppspelningskontrollerna.

#### Åtgärder på Huvudskärmen

Konfigurera vilka knappar som är synliga på ljudspelarens huvudskärm. Tillgängliga alternativ inkluderar Upprepa och Blanda-läge, Nästa spår och Föregående spår, Hoppa tid, Sömnstimer, Google Chromecast, AirPlay och Bluetooth, Ljud-Equalizer, Sök, Bokmärken, Hastighet, Lägg till bokmärke, Lägg till i favoriter, Låttext och mer.

#### Uppspelningskontroller på Låsskärmen

Välj vilka extra kontroller som är aktiverade på låsskärmen. Möjliga värden: **Hoppa tid**, **Lägg till bokmärke** och **Lägg till i favoriter**.

#### Hoppa tid-intervall

Välj tidsintervallerna som används av knapparna Hoppa tid framåt och bakåt.

### Filladdning

Välj nätverkstypen som används för att strömma låtar. Tillgängliga alternativ: **Wi-Fi** och **Wi-Fi och Mobildata**.

#### Förinläsningstid

Ställ in bufferttidsintervallet. Öka det här värdet om du har en dålig nätverksanslutning.

#### Använd Direkt URL

När aktiverat används en direkt URL för att ladda låten om servern stödjer det. Detta kan snabba upp låtladdning men kan lätt påverka uppspelningsstabilitet.

#### Optimera Filladdning

När aktiverat optimerar systemet låtladdning för uppspelningsmotorn Standard, vilket kan förbättra uppspelningsstabilitet. Appen använder tekniken beskriven [här](/blog/audio-streaming-and-caching-in-ios-using-avassetresourceloader-and-avplayer/).

### Ljud-Equalizer

Konfigurera ljud-equalizern. Du kan läsa mer om förinställningar och EQ-konfigurationer [här](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

### Enheter

Anslut till en AirPlay eller Google Chromecast-enhet (bara iOS).

### Uppspelningshastighet

Justera uppspelningshastigheten för ljudspelaren. För mer exakt kontroll, aktivera det exakta skjutreglaget genom att trycka på konfigurationsikonen i det övre högra hörnet.

### Crossfade-Uppspelning

Crossfade låter låtar flöda sömlöst i en kontinuerlig mix — nästa låt börjar spela några sekunder innan den nuvarande är klar. Crossfade är inte tillgängligt för AirPlay och Google Chromecast. På den här skärmen väljer du hur länge den nuvarande och nästa låt spelar samtidigt. Övertoning fungerar bara med uppspelningsmotorn Standard, och på iOS 17.0–17.6 kan den inte användas tillsammans med ljudequalizern (se **Uppspelningsmotor** ovan).

### Sömlös uppspelning

Sömlös uppspelning säkerställer att låtar spelar utan avbrott eller tystnad däremellan. Det är perfekt för klassisk musik, liveinspelningar och konceptalbum. Sömlös uppspelning fungerar bara med uppspelningsmotorn Ljudeffekter. Om du slår på den byts motorn till Ljudeffekter och övertoning stängs av.

### Uppspelningscache

Låtar i ljudspelarköen laddas ned automatiskt för smidig uppspelning. Om du laddar ned ljudfiler manuellt kan du inaktivera det här alternativet för att undvika dubbletter. Du kan också konfigurera storleken på ljudspelarcachen här. Läs mer om offlineläge och uppspelningscache här: [Spela Offlinemusik i Evermusic & Flacbox: Ladda ned och Synkronisera från Molnet till Lokala Filer](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Sömnstimer

Aktivera en timer för att stoppa uppspelning efter en angiven timeout. För mer exakt kontroll, aktivera precist läge genom att trycka på konfigurationsikonen i det övre högra hörnet.

## Bibliotek

Musikbiblioteksinställningar — automatisk synkronisering, metadataläsning, albumomslags-laddning, spellistor, senaste och favoriter — finns här.

### Skanna metadata

När du lägger till spår i biblioteket bearbetar metadataläsaren dem i bakgrunden och organiserar dem efter Artist, Album, Genre och Kompositör. Du kan justera hur snabbt metadata läses för att ladda data snabbare (på bekostnad av mer batteri). Du kan också inaktivera metadataläsaren helt och visa filnamn istället för tagginformation.

Metadataläsaren uppdaterar bara musikbiblioteksdatabasen; den ändrar inte filer lagrade i ditt molnkonto eller lokal lagring. Om du behöver redigera metadata för ljudfiler, använd den inbyggda taggredigeraren via motsvarande åtgärd i alternativmenyn.

När **Bakgrundsskanning** är på fortsätter läsaren att arbeta i bakgrundsläge. Om appen använder för mycket energi under uppspelning kan iOS pausa den.

Om du har en stor musiksamling, rekommenderas det att utföra metadatasynkronisering på skrivbordsversionen av applikationen. Du kan sedan överföra det synkroniserade musikbiblioteket till iOS med funktionen **Säkerhetskopiering och återställning**.

När **Normalisera kodning av metadata** är aktiverat normaliserar appen automatiskt kodningen av metadata för alla låtar. Detta åtgärdar problem där audio-tagkodning är trasig (t.ex. efter redigering av filer på en Windows-dator) och förhindrar att felaktiga tecken visas i spårinformation.

**Ladda om metadata** markerar varje fil i ditt musikbibliotek som saknad metadata, vilket gör att metadataläsaren uppdaterar varje post.

**Starta metadataskanning** startar metadataläsaren manuellt. Förlopp visas nedan åtgärden.

### Genomsökning av molnlagring

Automatisk online musiksynkronisering lägger till spår från anslutna molntjänster i musikbiblioteket automatiskt. För att aktivera det, öppna **Genomsökning av molnlagring** i biblioteksinställningarna och välj **Molnmappar**.

Med det här alternativet aktiverat genomsöker applikationen de valda mapparna, identifierar stödda ljudfiler och lägger till dem i ditt bibliotek. Starta eller stoppa synkronisering med åtgärden **Starta skanning** / **Stoppa skanning**.

Online-synkronisering körs bara när appen är i förgrunden, så synkronisering av ett stort bibliotek kan ta lite tid. För att påskynda saker, håll appen öppen, anslut till en strömkälla och aktivera **Fönster → Förhindra skärmlås** i inställningarna.

Alternativt, utför online-synkronisering på skrivbordsversionen av appen och överför musikbiblioteket till iOS med **Säkerhetskopiering och återställning**.

Du kan också välja hur ofta online-synkronisering körs med **Skanningsintervall**. Att ställa in intervallet till **Omedelbart** utlöser en synkronisering varje gång du öppnar applikationen.

### Skanna lokal lagring

Skanna lokal lagring, inklusive filer i den här appen och filer på den här enheten, för att lägga till mediefiler i ditt bibliotek.

#### Skanna lokala mappar

Tryck på **Starta skanning** för att skanna alla lokala mappar i applikationens dokumentkatalog efter stödda ljudfiler. Hittade filer läggs automatiskt till i musikbiblioteket. Använd **Skanningsintervall för lokala mappar** för att välja hur ofta det sker; **Varje gång appen öppnas** skannar vid varje start. Filer på din enhet men utanför applikationens dokumentkatalog kan inte skannas om du inte ansluter deras mapp (se nedan), på grund av iOS/macOS-säkerhetsbegränsningar.

#### Skanna externa mappar

Skannar de mappar på din enhet som du har anslutit till appen. Välj vilka anslutna mappar som skannas under **Externa mappar**, och hur ofta under **Skanningsintervall för externa mappar**.

Offlinemappar (molnmappar som du har gjort tillgängliga offline) ingår inte på den här skärmen. Hantera dem i **Filhanterare → Synkroniserade offline-mappar**, och ställ in hur ofta de kontrolleras i **Filhanterare → Synkroniseringsintervall för offline-mappar**.

**Viktigt:** Det rekommenderas att regelbundet starta offline musiksynkronisering för att hålla ditt musikbibliotek uppdaterat med dina lokala filer.

### Personalisering

Konfigurera musikbiblioteksskärmstiln. Två alternativ finns tillgängliga: **Enkel meny** och **Flikmeny**. Du kan också aktivera eller inaktivera albumomslag på albumdetalj-skärmen.

### Albumomslag

Välj hur applikationen laddar och lagrar albumomslag.

- **Nätverkstyp** — välj **Wi-Fi** eller **Wi-Fi och Mobildata** för omslags-nedladdningar.
- **Läs in albumomslag för onlinefiler** — när aktiverat laddas inbäddade albumomslag för filer lagrade i molnlagring. Detta kan använda ytterligare nätverksdata.
- **Sök i mappen** — när aktiverat, om ett spår inte har ett inbäddat omslag, letar appen efter JPEG- eller PNG-bilder i samma mapp och använder dem som albumomslag.
- **Kvalitet** — välj kvaliteten på albumomslag lagrade på din enhet.
- **Visa i mapp** — öppna mappen där albumomslag cachas så att du kan hantera eller säkerhetskopiera dem.
- **Ta bort allt** — ta bort cachade albumomslag för att frigöra lagring och tvinga appen att ladda om dem på begäran.

### Spellistor

Aktivera alternativet att lägga till samma låt i en spellista två gånger. Som standard är det här alternativet inaktiverat.

### Senaste

Hantera din lista med nyligen spelade låtar.

- **Ta bort lista** — ta bort hela listan med nyligen spelade låtar.
- **Antal objekt i listan** — ange antalet objekt som visas i listan.
- **Exportera lista** — exportera din lista med nyligen spelade låtar som M3U, CSV eller TXT. Detaljerade instruktioner finns tillgängliga [här](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Favoriter

Hantera listan över dina favoritlåtar.

- **Samtidig redigering** — när aktiverat lägger tillägg av en låt till favoriter till den i musikbiblioteket och filsektionen samtidigt.
- **Ta bort lista** — ta bort hela listan med favoritlåtar.
- **Exportera lista** — som Senaste, exportera favoriter som M3U, CSV eller TXT.

### Ta bort bibliotek

Radera musikbiblioteksdatabasen. Dina musikfiler på lagring lämnas orörda.

## Lösenkod

Aktiverar lösenordsskyddsskärmen om du vill skydda din applikationsdata.

## Filhanterare

Filhanteraravsnittet styr hur filer överförs, lagras och förhandsgranskas.

### Nätverkstyp för filöverföringar

Välj dina nätverkspreferenser för att ladda ned filer till din enhet.

### Gräns för parallella filöverföringar

Ange antalet parallella nedladdningstrådar. Ett högre antal snabbar upp nedladdningar men kräver mer batteri.

### Filöverföringsuppgifter

Visar för närvarande aktiva uppladdnings- och nedladdningsuppgifter.

### Bakgrundsöverföringar

Tillåt nedladdningar medan appen är i bakgrunden. Om bakgrundsöverföringar förbrukar mycket energi kan iOS pausa appen.

### Spara Nedladdade Filer Till

Välj standardnedladdningskatalogen, eller låt appen fråga dig varje gång.

### Synkroniserade offline-mappar

Hantera offline-synkronisering för valda mappar. För att aktivera offline-synkronisering, tryck på tre-punkter-knappen bredvid en mapp och välj **Aktivera offline-läge**. Mappinnehållet laddas ned till **Lokala filer → Offline-mappar**, och nya filer som läggs till i molnmappen laddas ned till din enhet automatiskt. På den här skärmen kan du manuellt starta offlinemappsynkronisering, visa offlinemappen i dess överordnade mapp och inaktivera offlineläge för mappen. Att inaktivera offlineläge tar bort alla lokala kopior av filer från din enhet. Läs mer om offlinelägen [här](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Synkroniseringsintervall för offline-mappar

Välj hur ofta offlinemappar synkroniseras. **Omedelbart** utlöser en synkronisering varje gång du öppnar appen.

### Visa alla filnamnstillägg

Visa fullständiga filnamn, inklusive tillägg, i filhanteraren.

### Redigera Online-Filer

Inaktivera online-filredigering för att byta till skrivskyddat läge för anslutna molntjänster och förhindra oavsiktliga borttagningar. Den här åtgärden tar bort filredigeringsoperationer från användargränssnittet.

### Vid öppning av externa filer i denna app

Ange hur appen hanterar importerade filer från andra applikationer.

### Lagring av miniatyrbilder

Hantera och ta bort genererade filminiatyrer för att frigöra lagringsutrymme.

### Tillfälliga filer

Tryck på **Ta bort allt** för att rensa applikationens cachemapp för att återvinna lagringsutrymme.

## Ljud-Taggredigerare

Konfigurera den inbyggda ljud-taggredigeraren.

### Albumomslags-Skalning

Välj skalningsmetoden som används när ett albumomslag sparas i ljudtaggar.

### Uppdatera Online-Filer

När aktiverat uppdaterar applikationen automatiskt en fils metadata på molnservern efter att du är klar med att redigera den.

### Redigera onlinefiler

Välj om applikationen ska ta bort den nedladdade kopian efter att ha avslutat redigeringen av en online-fil på en molnserver.

### Knappar på Huvudskärmen

Välj vilka knappar som är synliga på huvudskärmen för ljud-taggredigeraren.

## Widgets

Aktivera widgets så att appen uppdaterar widgetdata under uppspelning. Widgetuppdateringar kräver ytterligare energi, så aktivera detta bara om du faktiskt använder widgets på din hemskärm eller låsskärm.

Du kan läsa mer om Evermusic-widgets i [Navigeringsguiden](/docs/guide/evermusic/evermusic-guide-navigation/).

## CarPlay

Ändra CarPlay-inställningar här. Den här menyn är också tillgänglig inuti CarPlay-gränssnittet så att du kan justera upplevelsen under körning.

### Sortera

Konfigurera sorteringsalternativ för alla CarPlay-skärmar.

### Objekt per sida

Välj om appen använder paginering på CarPlay-skärmen. Paginering håller menyer responsiva på enheter med begränsat minne och stora bibliotek.

### Färgschema

Välj färgschemat för CarPlay-hemskärmen.

### Visa Bilder

Inaktivera bilder på CarPlay-skärmen för att optimera laddningshastighet och minska minnesanvändning på stora bibliotek.

### Återuppta när en enhet ansluts

Det här alternativet finns nu under **Ljudspelare → Allmänt**. Det är avstängt som standard: om uppspelningen pausades för att CarPlay, hörlurar eller en annan ljudenhet kopplades från, startar den inte igen automatiskt när enheten ansluts, vilket undviker plötsligt högt ljud. Slå på det om du vill att uppspelningen ska återupptas automatiskt.

## Wi-Fi-Enhet

Aktivera Wi-Fi-Enheten för att överföra filer från en dator till din enhet med en stationär webbläsare. Detaljerade instruktioner om hur du använder Wi-Fi-Enheten finns tillgängliga [här](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## Personalisering

Anpassa användargränssnittet efter dina preferenser.

### Applikationsikon

Välj en alternativ applikationsikon för din hemskärm.

### Färgschema

Välj användargränssnittstema och aktivera mörkt läge. När **Standard** är valt följer applikationen enhetens övergripande utseendeinställningar.

### Bakgrundsstil

Ändra bakgrundsstilen för applikationen. För närvarande är det enda alternativet **Suddigt albumomslag**, som använder det nu spelande spårets omslag som ett suddigt appbakgrundsbild.

### Utseende på Objekt i Listan

Justera hur objekt visas i listor. Användbart på liten skärmar — du kan låta appen justera radhöjden automatiskt baserat på innehåll, eller visa mindre ikoner i listceller för att ge text mer utrymme.

### Objekt per sida

Som standard använder applikationen paginering för att påskynda innehållsladdning. Du kan inaktivera paginering för att ladda allt på en gång.

### Stil för Lokala Filer-Skärm

Ändra presentationsstilen för avsnittet **Lokala filer**.

### Biblioteksvisningsstil

Anpassa utseendet på skärmen **Bibliotek** under **Bibliotek → Personalisering**.

### Stil för Ljudspelarskärm

Konfigurera utseendet på skärmen **Ljudspelare** under **Ljudspelare → Personalisering**.

### Snabbmenystil

Välj stilen på snabbmenyn som visas när du trycker på knappen Fler åtgärder.

## Fönster

Konfigurera fönsterrelaterade preferenser. På iPad och Mac öppnar **Nytt fönster** ett extra programfönster så att du kan arbeta i flera vyer sida vid sida. På iPhone och iPad innehåller den här skärmen även **Förhindra skärmlås** (se nedan).

## Förhindra skärmlås

Finns under **Fönster** på iPhone och iPad. Välj om skärmen ska förbli aktiv medan du använder applikationen. Användbart vid skanning av stora bibliotek eller utförande av långvarigt taggredigeringsarbete.

## Tillgänglighet

Aktivera **Textläge** för att dölja alla bilder i användargränssnittet. Textläge aktiveras automatiskt när VoiceOver är aktiv och är också användbart för mycket liten eller textbaserade inställningar.

## Språk

Ändra applikationsspråket och åsidosätt systemstandarden. Appen stödjer för närvarande följande lokaliseringar: Afrikaans, Akan, Albanska, Amhariska, Arabiska, Armeniska, Assamesiska, Aymara, Azerbajdzjanska, Bambara, Bengali, Baskiska, Vitryska, Bosniska, Bulgariska, Burmesiska, Katalanska, Cebuano, Förenklad kinesiska, Traditionell kinesiska, Korsikanska, Kroatiska, Tjeckiska, Danska, Dhivehi, Dogri, Holländska, Engelska, Esperanto, Estniska, Ewe, Filippinska, Finska, Franska, Galiciska, Ganda, Georgiska, Tyska, Grekiska, Guaraní, Gujarati, Haitiansk kreolska, Hausa, Hawaiiska, Hebreiska, Hindi, Hmong, Ungerska, Isländska, Igbo, Iloko, Indonesiska, Irländska, Italienska, Japanska, Javanesiska, Kannada, Kazakiska, Khmer, Kinyarwanda, Koreanska, Krio, Kurdiska, Kurdisk Sorani, Kirgiziska, Lao, Latin, Lettiska, Lingala, Litauiska, Luxemburgska, Makedonska, Maithili, Malagassiska, Malajiska, Malayalam, Maltesiska, Māori, Marathi, Mizo, Mongoliska, Nepali, Norra Sotho, Norsk Bokmål, Nyanja, Odia, Oromo, Pashto, Persiska, Polska, Portugisiska, Punjabi, Rumänska, Ryska, Samoanska, Sanskrit, Skotsk gaeliska, Serbiska, Shona, Sindhi, Singalesiska, Slovakiska, Slovenska, Somaliska, Södra Sotho, Spanska, Sundanesiska, Swahili, Svenska, Tadzjikiska, Tamil, Tatariska, Telugu, Thailändska, Tsonga, Turkiska, Turkmenska, Ukrainska, Urdu, Uyghuriska, Uzbekiska, Vietnamesiska, Walesiska, Xhosa, Jiddisch, Yoruba, Zulu.

## Säkerhetskopiering och återställning

Säkerhetskopiera all din applikationsdata eller migrera den till en annan enhet. Du kan välja vad som ska inkluderas:

- **Databas** — alla dina musikbiblioteksspår och spellistor. Offline-spår ingår inte för att hålla säkerhetskopieringsstorleken hanterbar.
- **Albumomslag** — alla dina cachade albumomslag.
- **Inställningar** — alla dina applikationsinställningar.

Tryck på **Säkerhetskopiera Applikationsdata** för att starta säkerhetskopieringsoperationen. Applikationsdata skrivs till en enda fil som du kan använda senare för att återställa applikationstillståndet på en ny enhet eller efter ominstallation av appen.

För att återställa applikationsdata på en ny enhet, flytta säkerhetskopieringsfilen till den nya enheten med en ansluten molntjänst eller iCloud och öppna den på den nya enheten.

Vi har en detaljerad steg-för-steg-guide här: [Hur du Överför ditt Musikbibliotek Mellan Enheter i Evermusic: Steg-för-Steg-Guide](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide).

## Användarhandbok

Öppna applikationsguiden för hjälp och vägledning om hur du använder appen effektivt.

## Vanliga Frågor

Hitta svar på vanliga frågor i FAQ-avsnittet.

## Skicka Feedback

Har du feedback eller behöver du hjälp? Skicka din feedback till vårt supportteam direkt från appen.

## Dela Den Här Appen

Dela applikationen med dina vänner för att hjälpa till att sprida ordet.

## Hämta fler appar

Utforska andra appar från Everappz.

## Villkor och Bestämmelser

Beskriver villkoren för att använda applikationen. Läs det innan du använder applikationen.

## Integritetspolicy

Besök sidan för integritetspolicy för att förstå våra datahanteringspraxis. Läs det innan du använder applikationen.

## Analys och Datainsamling

Kontrollera vilka tjänster som är aktiverade för analys och datainsamling och inaktivera de du inte vill ha.

I **Evermusic Free (blå ikon)** är analys och diagnostik aktiverade som standard för att hjälpa oss förbättra appen — du kan stänga av dem här när som helst. **Evermusic Pro (röd ikon) inkluderar inte någon analys eller diagnostik alls** — avsnittet är tomt (eller dolt) eftersom ingenting samlas in, och det finns inget opt-in-alternativ.

## Juridiska Meddelanden

Innehåller information om varje bibliotek som används i applikationen tillsammans med appversionsnumret och bygginformationen.
