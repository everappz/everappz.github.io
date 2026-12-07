---
title: "Instellingen"
date: 2020-01-01
description: "Verken alle instellingen in Evermusic, inclusief audioconfiguratie, muziekbibliotheeKsynchronisatie, offline mappen, metadata, personalisatie, toegankelijkheid, widgets, CarPlay en back-upopties."
keywords: [
  "Evermusic", "instellingen", "audio-instellingen", "muziekbibliotheeKsynchronisatie",
  "offline mappen", "equalizer", "crossfade", "gapless afspelen",
  "audioverwerker", "afspeellijstinstellingen", "premium upgrade",
  "aankopen herstellen", "bestandsbeheerder", "tag-editor", "WiFi drive",
  "voiceover", "app back-up", "toegankelijkheid", "lokalisatie",
  "widgets", "CarPlay", "ruimtelijk geluid", "audiotoonhoogte"
]
tags: ["evermusic", "gids", "instellingen"]
readingTime: 16
---


Het Instellingenscherm is het controlecentrum van Evermusic. Van hieruit kun je upgraden naar Premium, de audiospeler configureren, je muziekbibliotheek beheren, de bestandsbeheerder instellen, de interface aanpassen, widgets en CarPlay inschakelen, een back-up van je gegevens maken en help- en juridische informatie raadplegen. Secties zijn gegroepeerd onder headers: **Aankopen en updates**, app-voorkeuren, **Help** en **Juridisch en privacy**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evermusic instellingenscherm" image="/docs/guide/evermusic/evermusic-guide-settings/img/settings-main-screen.webp" >}}
{{< /cards >}}

## Aankopen & Updates

### Upgraden naar Premium

Upgrade de applicatie naar de Premium-versie om alle beperkingen te verwijderen. De gratis versie biedt één lifetime in-app aankoop en twee abonnementsopties die de volledige functieset ontgrendelen.

Gezinsdeling is ingeschakeld voor alle aankopen en plannen, zodat je de Premium-versie kunt delen met leden van je gezin.

Je kunt meer lezen over aankopen en de Premium-versie hier: [Wat is het verschil tussen Evermusic en Evermusic Premium](/docs/faq/evermusic/what-is-the-difference-between-evermusic-and-evermusic-premium/).

#### Evermusic Free (Blauw pictogram) vs Evermusic Pro (Rood pictogram)

Evermusic is gepubliceerd in de App Store onder twee verschillende pictogrammen / kleuren:

- **Evermusic Free (blauw pictogram)** is opgesplitst in **twee afzonderlijke App Store-apps met verschillende bundle-ID's** — één voor **iOS / iPadOS** en een speciale voor **macOS** (Universele binaire code die zowel op **Apple Silicon als Intel Macs** werkt). Premium in-app aankopen worden **gedeeld tussen de iOS- en Mac blauwe apps via iCloud** — koop Premium op iPhone en het wordt automatisch geactiveerd op de Mac (en vice versa), zolang beide apparaten hetzelfde Apple ID met iCloud ingeschakeld gebruiken.
- **Evermusic Pro (rood pictogram)** is een **enkele App Store-app** met een **enkele bundle-ID** die werkt op **iPhone, iPad en Apple Silicon Macs (M1 en later)**. Het heeft **dezelfde functionaliteit als Evermusic Free met een geactiveerd Premium-plan**. De rode app **ondersteunt geen Intel Macs**, waardoor de prijs iets lager is dan de equivalente Premium-aankoop in de blauwe app. Evermusic Pro **verzamelt ook helemaal geen gebruikersdiagnostiek of analytics** — analytics zijn volledig uitgeschakeld in de build, zonder opt-in-optie.

Omdat de bundle-ID's verschillen tussen blauw en rood, ontgrendelt een Premium in-app aankoop geactiveerd in de blauwe app de rode app niet gratis, en vice versa. Als je de blauwe app al gebruikt met Premium geactiveerd, is er geen reden om de rode app te installeren — je hebt al alles wat Pro biedt.

### Aankopen delen tussen iOS en Mac

Lifetime-aankopen en abonnementen worden gedeeld tussen iOS en Mac via iCloud. Als je al Premium op iOS bezit, zorg er dan voor dat je de nieuwste versie hebt geïnstalleerd en dat iCloud is ingeschakeld. Start de app op iOS en wacht een minuut totdat je aankoopinformatie naar iCloud is geüpload.

Je kunt ook op **Aankopen herstellen** tikken in de app-instellingen. Installeer daarna de nieuwste app-versie van de App Store op je Mac en start de app. Zorg ervoor dat je een internetverbinding hebt en bent ingelogd met hetzelfde iCloud- en App Store-account op beide apparaten. Wacht een minuut totdat de app aankoopinformatie van iCloud heeft gedownload. De Premium-versie moet automatisch op je Mac worden geactiveerd.

### Aankopen herstellen op een nieuw apparaat

Om je aankoop op een nieuw apparaat te herstellen, gebruik je **Aankopen → Aankopen herstellen**. Je ziet de lijst met je aankopen. Als er iets ontbreekt, controleer dan of het apparaat is verbonden met hetzelfde iTunes-account dat is gebruikt voor de aankopen en of iCloud is ingeschakeld.

### Aankopen

Herstel eerdere aankopen via dit menu. Als je activeringsfouten ondervindt, probeer dan de optie **Aankopen herstellen bij app-start** in te schakelen.

### Software-update

Tik op **Software-update** om te controleren of er een nieuwere versie van Evermusic beschikbaar is. De app vergelijkt je geïnstalleerde versie met de nieuwste versie in de App Store en laat je weten of een update wordt aanbevolen.

### Wat is er nieuw

Dit menu wordt beschikbaar nadat een nieuwe versie is uitgebracht. Het toont een samenvatting van de wijzigingen en nieuwe functies in de meest recente update.

## Audiospelerinstellingen

Alle audiospelerinstellingen zijn hier gegroepeerd: equalizer, crossfade-afspelen, audiospelercache, laden van nummers en meer. Instellingen zijn georganiseerd in logische subsecties.

### Algemeen

Deze subsectie bevat algemene instellingen voor afspeelwachtrij, audio-uitvoer en het opslaan van staat.

#### Herhaalmodus

Specificeert het gedrag van de audiospeler wanneer een nummer klaar is met afspelen:

- **Herhalen: Alle** – herhaalt alle nummers in je speler-wachtrij.
- **Herhalen: Eén** – herhaalt alleen het huidige nummer.
- **Herhalen: Stoppen** – pauzeert het afspelen wanneer het huidige nummer eindigt.
- **Herhalen: Gedeactiveerd** – laat je wachtrij afspelen zonder herhaling.

#### Willekeurige modus

Speelt nummers af in een willekeurige volgorde. Dit schudt de wachtrij en speelt nummers één voor één af in de nieuwe volgorde. Beschikbare waarden: **Shuffle: Gedeactiveerd** en **Shuffle: Geactiveerd**.

#### Afspeelengine

Mogelijke waarden: **Standaard** (AVFoundation) en **Geluidseffecten** (CoreAudio). Standaard wordt de engine Standaard gebruikt. Afspelen met crossfade, ruimtelijke audio en het toonhoogte-algoritme voor audio werken alleen met Standaard. Naadloze weergave, audio-effecten, toonhoogtecorrectie en de samplefrequentie en het aantal kanalen van de audio-uitvoer werken alleen met Geluidseffecten. Wanneer je crossfade of naadloze weergave inschakelt, schakelt de app over naar de engine die dit ondersteunt. De audio-equalizer werkt met beide engines, maar op iPhone en iPad met iOS 17.0–17.6 kan deze vanwege een bekend iOS-probleem niet samen met crossfade worden gebruikt: als je de ene inschakelt, wordt de andere uitgeschakeld.

De enige beperkingen van Geluidseffecten zijn internetstreaming van sommige radiostations en bepaalde audioformaten, omdat het niet elk systeemaudioformaat ondersteunt (zoals M4A en een paar andere).

#### Samplefrequentie audio-uitvoer

Stel de samplefrequentie van de audio-uitvoer in van 8 KHz tot 384 KHz. Deze optie is alleen beschikbaar als de afspeelengine Geluidseffecten is geselecteerd.

#### Aantal kanalen audio-uitvoer

Stel het aantal kanalen van de audio-uitvoer in — **MONO** of **STEREO**. Deze optie is alleen beschikbaar als de afspeelengine Geluidseffecten is geselecteerd.

#### Toonhoogte-algoritme audio

Kies het algoritme dat wordt gebruikt voor toonhoogtecorrectie. Beschikbare waarden zijn **Time Domain**, **Spectral** en **Varispeed**. Handig als je de afspeelsnelheid aanpast en de resulterende audiokwaliteit wilt bepalen.

#### Ruimtelijke audio

Ruimtelijke audio gebruikt psychoacustische methoden om een meeslepende audio-ervaring te creëren op ondersteunde hoofdtelefoons en luidsprekeropstellingen. Mogelijke waarden: **Gedeactiveerd**, **Mono en Stereo**, **Meerkanaals**, **Mono, stereo en multikanaal**.

#### Modus audio-uitvoer

Alleen beschikbaar op iOS. Hiermee kun je de gemengde modus inschakelen zodat audio van deze applicatie wordt gemengd met andere applicaties. Je kunt instructies vinden over hoe je de gemengde modus gebruikt [hier](/docs/howto/how-to-record-video-while-playing-music-on-iphone).

#### Afspeelpositie opslaan

Zorgt ervoor dat de applicatie de afspeelpositie voor nummers in je muziekbibliotheek opslaat en herstelt.

#### Afspeelwachtrij opslaan

Slaat de afspeelwachtrij op voor het sluiten van de applicatie, zodat het eenvoudig is om te hervatten vanaf waar je was gebleven.

Zodra beide functies zijn ingeschakeld, open je een map, album, artiest of genre. Je ziet een actie **Afspelen voortzetten** bovenaan het scherm, samen met het laatste opgeslagen nummer en de afspeelpositie. Tik op **Afspelen voortzetten** om te herstellen. Om het afspelen voor een individueel bestand te hervatten, tik je gewoon op dat bestand.

### Personalisatie

Pas het uiterlijk van het audiospelerscherm aan, kies welke bedieningen zichtbaar zijn op de speler, het vergrendelscherm en de statusbalk, en configureer de tijdoverlaaanknoppen.

#### Stijl audiospelerscherm

Configureer de positionering van werkbalken en hoofdbedieningen op de audiospeler.

#### Scrollstijl albumhoezen

Kies de scrollstijl voor albumhoezen op het audiospelerscherm.

#### Aanvullende elementen

Schakel extra elementen in op het audiospelerscherm. **Audio-formaatinfo** toont de technische informatie van het momenteel spelende nummer boven het artwork; **Audio-volumeschuifregelaar** toont de schuifregelaar voor audio-uitvoer onder de afspeelknoppen.

#### Acties op het hoofdscherm

Configureer welke knoppen zichtbaar zijn op het hoofdscherm van de audiospeler. Beschikbare opties zijn Herhaal- en willekeurige modus, Volgend nummer en Vorig nummer, Tijdoverslaan, Slaaptimer, Google Chromecast, AirPlay en Bluetooth, Audio-equalizer, Zoeken, Bladwijzers, Snelheid, Bladwijzer toevoegen, Toevoegen aan favorieten, Songteksten en meer.

#### Afspeelbediening op het vergrendelscherm

Kies welke extra bedieningen zijn ingeschakeld op het vergrendelscherm. Mogelijke waarden: **Tijdoverslaan**, **Bladwijzer toevoegen** en **Toevoegen aan favorieten**.

#### Intervallen voor tijdoverslaan

Selecteer de tijdsintervallen die worden gebruikt door de knoppen voor voorwaarts en achterwaarts tijdoverslaan.

### Bestanden laden

Kies het netwerktype dat wordt gebruikt voor het streamen van nummers. Beschikbare opties: **Wi-Fi** en **Wi-Fi en mobiele data**.

#### Voorlaadtijd

Stel het bufferingsinterval in. Verhoog deze waarde als je een slechte netwerkverbinding hebt.

#### Directe URL gebruiken

Wanneer ingeschakeld, wordt een directe URL gebruikt om het nummer te laden als de server dit ondersteunt. Dit kan het laden van nummers versnellen, maar kan de afspeelstabiliteit enigszins beïnvloeden.

#### Laden van bestanden optimaliseren

Wanneer ingeschakeld, optimaliseert het systeem het laden van nummers voor de afspeelengine Standaard, wat de afspeelstabiliteit kan verbeteren. De app gebruikt de technologie die hier is beschreven [hier](/blog/audio-streaming-and-caching-in-ios-using-avassetresourceloader-and-avplayer/).

### Audio-equalizer

Configureer de audio-equalizer. Je kunt meer lezen over presets en EQ-configuraties [hier](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

### Apparaten

Verbinding maken met een AirPlay- of Google Chromecast-apparaat (alleen iOS).

### Afspeelsnelheid

Pas de afspeelsnelheid van de audiospeler aan. Voor nauwkeurigere bediening schakel je de precieze schuifregelaar in door op het configuratiepictogram in de rechterbovenhoek te tikken.

### Crossfade afspelen

Crossfade laat nummers naadloos doorlopen in een continue mix — het volgende nummer begint een paar seconden te spelen voordat het huidige nummer eindigt. Crossfade is niet beschikbaar voor AirPlay en Google Chromecast. Op dit scherm kies je hoe lang het huidige en volgende nummer gelijktijdig worden afgespeeld. Crossfade werkt alleen met de afspeelengine Standaard, en op iOS 17.0–17.6 kan het niet samen met de audio-equalizer worden gebruikt (zie **Afspeelengine** hierboven).

### Naadloze weergave

Naadloze weergave zorgt ervoor dat nummers worden afgespeeld zonder onderbrekingen of stilte ertussen. Het is perfect voor klassieke muziek, live-opnames en conceptalbums. Naadloze weergave werkt alleen met de afspeelengine Geluidseffecten. Als je deze inschakelt, schakelt de engine over naar Geluidseffecten en wordt crossfade uitgeschakeld.

### Afspeelcache

Nummers in de audiospelerwachtrij worden automatisch gedownload voor soepel afspelen. Als je audiobestanden handmatig downloadt, kun je deze optie uitschakelen om duplicaten te vermijden. Je kunt hier ook de cachegrootte van de audiospeler configureren. Lees meer over offline modus en afspeelcache hier: [Offline muziek afspelen in Evermusic & Flacbox: Downloaden en synchroniseren vanuit cloud naar lokale bestanden](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Slaaptimer

Schakel een timer in om het afspelen na een opgegeven timeout te stoppen. Voor nauwkeurigere bediening schakel je de precieze modus in door op het configuratiepictogram in de rechterbovenhoek te tikken.

## Bibliotheek

Muziekbibliotheekinstellingen — automatische synchronisatie, metadatalezen, laden van albumhoezen, afspeellijsten, recenten en favorieten — staan hier.

### Metadatascan

Wanneer je nummers aan de bibliotheek toevoegt, verwerkt de metadata-lezer ze op de achtergrond en organiseert ze op Artiest, Album, Genre en Componist. Je kunt aanpassen hoe snel metadata wordt gelezen om gegevens sneller te laden (ten koste van meer batterij). Je kunt de metadata-lezer ook volledig uitschakelen en bestandsnamen weergeven in plaats van tag-informatie.

De metadata-lezer werkt alleen de muziekbibliotheekdatabase bij; het wijzigt geen bestanden die zijn opgeslagen in je cloudaccount of lokale opslag. Als je metadata van audiobestanden wilt bewerken, gebruik je de ingebouwde tag-editor via de bijbehorende actie in het opties-menu.

Wanneer **Achtergrondscan** is ingeschakeld, werkt de lezer in achtergrondmodus. Als de app te veel energie verbruikt tijdens het afspelen, kan iOS deze onderbreken.

Als je een grote muziekcollectie hebt, is het raadzaam om metadatasynchronisatie uit te voeren op de desktopversie van de applicatie. Je kunt vervolgens de gesynchroniseerde muziekbibliotheek overbrengen naar iOS via de functie **Back-up en herstel**.

Wanneer **Codering van metadata normaliseren** is ingeschakeld, normaliseert de app automatisch de codering van metadata voor alle nummers. Dit verhelpt problemen waarbij de codering van audiotags beschadigd is (bijvoorbeeld na het bewerken van bestanden op een Windows-pc) en voorkomt dat onjuiste tekens in nummerinformatie verschijnen.

**Metadata opnieuw laden** markeert elk bestand in je muziekbibliotheek als ontbrekende metadata, waardoor de metadata-lezer elk record vernieuwt.

**Metadatascan starten** start de metadata-lezer handmatig. De voortgang wordt weergegeven onder de actie.

### Cloudopslag scannen

Automatische online muzieksynch voegt nummers van verbonden cloudservices automatisch toe aan de muziekbibliotheek. Om het in te schakelen, open je **Cloudopslag scannen** in de bibliotheekinstellingen en selecteer je **Cloudmappen**.

Met deze optie ingeschakeld, scant de applicatie de geselecteerde mappen, identificeert ondersteunde audiobestanden en voegt ze toe aan je bibliotheek. Start of stop synchronisatie met de actie **Scan starten** / **Scan stoppen**.

Online synchronisatie wordt alleen uitgevoerd wanneer de app op de voorgrond staat, dus het synchroniseren van een grote bibliotheek kan enige tijd duren. Om het te versnellen, houd de app open, sluit aan op een stroombron en schakel **Venster → Schermvergrendeling voorkomen** in de instellingen in.

Als alternatief voer je online synchronisatie uit op de desktopversie van de app en breng je de muziekbibliotheek over naar iOS via **Back-up en herstel**.

Je kunt met **Scaninterval** ook kiezen hoe vaak online synchronisatie wordt uitgevoerd. Als je het interval instelt op **Onmiddellijk**, wordt er een synchronisatie gestart elke keer dat je de applicatie opent.

### Lokale opslag scannen

Scan lokale opslag, inclusief bestanden in deze applicatie en bestanden op dit apparaat, om mediabestanden aan je bibliotheek toe te voegen.

#### Lokale mappen scannen

Tik op **Scan starten** om alle lokale mappen in de map Documenten van de applicatie te scannen op ondersteunde audiobestanden. Gevonden bestanden worden automatisch aan de muziekbibliotheek toegevoegd. Gebruik **Scaninterval voor lokale mappen** om te kiezen hoe vaak dit gebeurt; **Telkens wanneer de applicatie wordt geopend** scant bij elke start. Bestanden op je apparaat maar buiten de map Documenten van de applicatie kunnen vanwege iOS/macOS-beveiligingsbeperkingen niet worden gescand, tenzij je hun map verbindt (zie hieronder).

#### Externe mappen scannen

Scant de mappen op je apparaat die je met de app hebt verbonden. Kies onder **Externe mappen** welke verbonden mappen worden gescand, en onder **Scaninterval voor externe mappen** hoe vaak.

Offline mappen (cloudmappen die je offline beschikbaar hebt gemaakt) maken geen deel uit van dit scherm. Beheer ze in **Bestandsbeheerder → Gesynchroniseerde offline mappen** en stel in hoe vaak ze worden gecontroleerd in **Bestandsbeheerder → Synchronisatie-interval voor offline mappen**.

**Belangrijk:** Het is raadzaam om periodiek offline muzieksynch te starten om je muziekbibliotheek up-to-date te houden met je lokale bestanden.

### Personalisatie

Configureer de stijl van het bibliotheekscherm. Twee opties zijn beschikbaar: **Eenvoudig menu** en **Tabbladmenu**. Je kunt ook albumhoezen in het albumdetailscherm in- of uitschakelen.

### Albumhoezen

Kies hoe de applicatie albumhoezen laadt en opslaat.

- **Netwerktype** — kies **Wi-Fi** of **Wi-Fi en mobiele data** voor het downloaden van hoezen.
- **Albumhoezen laden voor online bestanden** — wanneer ingeschakeld, worden ingebedde albumhoezen geladen voor bestanden die zijn opgeslagen in cloudopslag. Dit kan aanvullende netwerkgegevens gebruiken.
- **Zoeken in map** — wanneer ingeschakeld, zoekt de app naar JPEG- of PNG-afbeeldingen in dezelfde map als het nummer geen ingebedde hoes heeft, en gebruikt deze als albumhoes.
- **Kwaliteit** — selecteer de kwaliteit van albumhoezen die op je apparaat zijn opgeslagen.
- **Weergeven in map** — open de map waar albumhoezen zijn gecached zodat je ze kunt beheren of er een back-up van kunt maken.
- **Alles verwijderen** — verwijder gecachte albumhoezen om opslagruimte vrij te maken en de app te dwingen ze op verzoek opnieuw te laden.

### Afspeellijsten

Schakel de optie in om hetzelfde nummer twee keer aan een afspeellijst toe te voegen. Standaard is deze optie uitgeschakeld.

### Recent

Beheer je lijst met recent afgespeelde nummers.

- **Lijst verwijderen** — verwijder de volledige lijst met recent afgespeelde nummers.
- **Aantal items in de lijst** — stel het aantal items in dat in de lijst verschijnt.
- **Lijst exporteren** — exporteer je lijst met recent afgespeelde nummers als M3U, CSV of TXT. Gedetailleerde instructies zijn beschikbaar [hier](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Favorieten

Beheer de lijst met je favoriete nummers.

- **Gelijktijdig bewerken** — wanneer ingeschakeld, voegt het toevoegen van een nummer aan favorieten het zowel in de muziekbibliotheek als in het bestandengedeelte tegelijkertijd toe.
- **Lijst verwijderen** — verwijder de volledige lijst met favoriete nummers.
- **Lijst exporteren** — net als Recent, exporteer favorieten als M3U, CSV of TXT.

### Bibliotheek verwijderen

Wis de muziekbibliotheekdatabase. Je muziekbestanden op de opslag blijven onaangeroerd.

## Toegangscode

Activeert het scherm voor wachtwoordbeveiliging als je je applicatiegegevens wilt beschermen.

## Bestandsbeheerder

Het gedeelte Bestandsbeheerder bepaalt hoe bestanden worden overgedragen, opgeslagen en bekeken.

### Netwerktype voor bestandsoverdrachten

Kies je netwerkvoorkeur voor het downloaden van bestanden naar je apparaat.

### Limiet voor parallelle bestandsoverdrachten

Stel het aantal parallelle downloadthreads in. Een hoger getal versnelt downloads maar vereist meer batterij.

### Bestandsoverdrachtstaken

Toont momenteel actieve upload- en downloadtaken.

### Achtergrondoverdrachten

Sta downloads toe terwijl de app op de achtergrond staat. Als achtergrondoverdrachten veel energie verbruiken, kan iOS de app onderbreken.

### Gedownloade bestanden opslaan in

Kies de standaarddownloadmap, of laat de app je elke keer vragen.

### Gesynchroniseerde offline mappen

Beheer offline synchronisatie voor geselecteerde mappen. Om offline synchronisatie in te schakelen, tik je op de drie-puntjesknop naast een map en selecteer je **Offline-modus inschakelen**. De inhoud van de map wordt gedownload naar **Lokale bestanden → Offline mappen**, en nieuwe bestanden die aan de cloudmap worden toegevoegd, worden automatisch naar je apparaat gedownload. Op dit scherm kun je handmatig offline mapsynchronisatie starten, de offline map in de bovenliggende map weergeven en de offline modus voor de map uitschakelen. Het uitschakelen van de offline modus verwijdert alle lokale kopieën van bestanden van je apparaat. Lees meer over offline modi [hier](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Synchronisatie-interval voor offline mappen

Kies hoe vaak offline mappen worden gesynchroniseerd. **Onmiddellijk** start een synchronisatie elke keer dat je de app opent.

### Alle bestandsextensies weergeven

Toon volledige bestandsnamen, inclusief extensies, in de bestandsbeheerder.

### Online bestanden bewerken

Schakel online bestandsbewerking uit om over te schakelen naar alleen-lezen modus voor verbonden cloudservices en onbedoelde verwijderingen te voorkomen. Deze actie verwijdert bestandsbewerkingsbewerkingen uit de gebruikersinterface.

### Bij het openen van externe bestanden in deze app

Geef aan hoe de app geïmporteerde bestanden van andere applicaties verwerkt.

### Opslag van miniaturen

Beheer en verwijder gegenereerde bestandsminiaturen om opslagruimte vrij te maken.

### Tijdelijke bestanden

Tik op **Alles verwijderen** om de cachemap van de applicatie leeg om opslagruimte terug te winnen.

## Audio-tag-editor

Configureer de ingebouwde audio-tag-editor.

### Schalen albumhoezen

Kies de schaalvergelijkingsmethode die wordt gebruikt wanneer een albumhoes in audiotags wordt opgeslagen.

### Online bestanden bijwerken

Wanneer ingeschakeld, werkt de applicatie automatisch de metadata van een bestand op de cloudserver bij nadat je klaar bent met bewerken.

### Online bestanden bewerken

Kies of de applicatie de gedownloade kopie moet verwijderen na het voltooien van het bewerken van een online bestand op een cloudserver.

### Knoppen op het hoofdscherm

Kies welke knoppen zichtbaar zijn op het hoofdscherm van de audio-tag-editor.

## Widgets

Schakel widgets in zodat de app widgetgegevens bijwerkt tijdens het afspelen. Widgetupdates vereisen extra energie, dus schakel dit alleen in als je werkelijk widgets gebruikt op je beginscherm of vergrendelscherm.

Je kunt meer lezen over Evermusic-widgets in de [Navigatiegids](/docs/guide/evermusic/evermusic-guide-navigation/).

## CarPlay

Wijzig CarPlay-instellingen hier. Dit menu is ook beschikbaar in de CarPlay-interface zodat je de ervaring kunt aanpassen tijdens het rijden.

### Sorteren

Configureer sorteeropties voor alle CarPlay-schermen.

### Items per pagina

Kies of de app paginering gebruikt op het CarPlay-scherm. Paginering houdt menu's responsief op apparaten met beperkt geheugen en grote bibliotheken.

### Kleurenschema

Selecteer het kleurenschema voor het hoofdscherm van CarPlay.

### Afbeeldingen tonen

Schakel afbeeldingen op het CarPlay-scherm uit om de laadsnelheid te optimaliseren en geheugengebruik te verminderen bij grote bibliotheken.

### Hervatten wanneer een apparaat verbinding maakt

Deze optie bevindt zich nu in **Audiospeler → Algemeen**. Ze staat standaard uit: als het afspelen is gepauzeerd omdat CarPlay, een koptelefoon of een ander audioapparaat de verbinding verbrak, wordt het niet automatisch opnieuw gestart wanneer het apparaat weer verbinding maakt, zodat plotseling hard geluid wordt vermeden. Schakel deze optie in als je wilt dat het afspelen automatisch wordt hervat.

## Wi-Fi Drive

Activeer Wi-Fi Drive om bestanden van een computer naar je apparaat over te dragen via een desktopwebbrowser. Gedetailleerde instructies over hoe je Wi-Fi Drive gebruikt, zijn beschikbaar [hier](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## Personalisatie

Pas de gebruikersinterface aan je voorkeuren aan.

### Applicatiepictogram

Kies een alternatief applicatiepictogram voor je beginscherm.

### Kleurenschema

Kies het thema van de gebruikersinterface en schakel de donkere modus in. Wanneer **Standaard** is geselecteerd, volgt de applicatie de apparaatbrede weergave-instellingen.

### Achtergrondstijl

Wijzig de achtergrondstijl van de applicatie. Momenteel is de enige optie **Vervaagde albumhoes**, die het artwork van het momenteel spelende nummer gebruikt als vervagde app-achtergrond.

### Weergave van items in de lijst

Stel in hoe items worden weergegeven in lijsten. Handig op kleine schermen — je kunt de app de rijhoogte automatisch laten aanpassen op basis van inhoud, of kleinere pictogrammen in lijstcellen weergeven om tekst meer ruimte te geven.

### Items per pagina

Standaard gebruikt de applicatie paginering om het laden van inhoud te versnellen. Je kunt paginering uitschakelen om alles tegelijk te laden.

### Stijl lokale bestanden-scherm

Wijzig de presentatiestijl van het gedeelte **Lokale bestanden**.

### Stijl van bibliotheekscherm

Pas het uiterlijk van het scherm **Bibliotheek** aan in **Bibliotheek → Personalisatie**.

### Stijl audiospelerscherm

Configureer het uiterlijk van het scherm **Audiospeler** in **Audiospeler → Personalisatie**.

### Stijl contextmenu

Kies de stijl van het contextmenu dat wordt weergegeven wanneer je op de knop Meer acties tikt.

## Venster

Configureer venstergerelateerde voorkeuren. Op iPad en Mac opent **Nieuw venster** een extra applicatievenster, zodat je in meerdere weergaven naast elkaar kunt werken. Op iPhone en iPad bevat dit scherm ook **Schermvergrendeling voorkomen** (zie hieronder).

## Schermvergrendeling voorkomen

Te vinden onder **Venster** op iPhone en iPad. Kies of het scherm actief moet blijven terwijl je de applicatie gebruikt. Handig bij het scannen van grote bibliotheken of bij langdurig tag-bewerkingswerk.

## Toegankelijkheid

Activeer **Tekstmodus** om alle afbeeldingen in de gebruikersinterface te verbergen. Tekstmodus wordt automatisch ingeschakeld wanneer VoiceOver actief is en is ook handig voor zeer kleine of alleen-tekst-instellingen.

## Taal

Wijzig de taal van de applicatie en overschrijf de systeemstandaard. Momenteel ondersteunt de app de volgende lokalisaties: Afrikaans, Akan, Albanees, Amhaars, Arabisch, Armeens, Assamees, Aymara, Azerbeidzjaans, Bambara, Bengaals, Baskisch, Wit-Russisch, Bosnisch, Bulgaars, Birmees, Catalaans, Cebuano, Vereenvoudigd Chinees, Traditioneel Chinees, Corsicaans, Kroatisch, Tsjechisch, Deens, Dhivehi, Dogri, Nederlands, Engels, Esperanto, Ests, Ewe, Filipijns, Fins, Frans, Galicisch, Ganda, Georgisch, Duits, Grieks, Guaraní, Gujarati, Haïtiaans Creools, Hausa, Hawaïaans, Hebreeuws, Hindi, Hmong, Hongaars, IJslands, Igbo, Iloko, Indonesisch, Iers, Italiaans, Japans, Javaans, Kannada, Kazachs, Khmer, Kinyarwanda, Koreaans, Krio, Koerdisch, Sorani Koerdisch, Kirgizisch, Laotisch, Latijn, Lets, Lingala, Litouws, Luxemburgs, Macedonisch, Maithili, Malagasi, Maleis, Malayalam, Maltees, Māori, Marathi, Mizo, Mongools, Nepalees, Noord-Sotho, Noors Bokmål, Nyanja, Odia, Oromo, Pasjtoe, Perzisch, Pools, Portugees, Punjabi, Roemeens, Russisch, Samoaans, Sanskrit, Schots Gaelisch, Servisch, Shona, Sindhi, Singalees, Slowaaks, Sloveens, Somalisch, Zuid-Sotho, Spaans, Soendanees, Swahili, Zweeds, Tadzjieks, Tamil, Tataars, Telugu, Thai, Tsonga, Turks, Turkmeens, Oekraïens, Urdu, Oeigoers, Oezbeeks, Vietnamees, Welsh, Xhosa, Jiddisch, Yoruba, Zoeloe.

## Back-up en herstel

Maak een back-up van al je applicatiegegevens of migreer naar een ander apparaat. Je kunt kiezen wat je wilt opnemen:

- **Database** — al je muziekbibliotheEKnummers en afspeellijsten. Offline nummers zijn niet inbegrepen om de back-upgrootte beheersbaar te houden.
- **Albumhoezen** — al je gecachte albumhoezen.
- **Instellingen** — al je applicatie-instellingen.

Tik op **Back-up applicatiegegevens** om de back-upbewerking te starten. De applicatiegegevens worden naar één bestand geschreven dat je later kunt gebruiken om de applicatiestatus te herstellen op een nieuw apparaat of na het opnieuw installeren van de app.

Om applicatiegegevens op een nieuw apparaat te herstellen, verplaats je het back-upbestand naar het nieuwe apparaat via een verbonden cloudservice of iCloud en open je het op het nieuwe apparaat.

We hebben een gedetailleerde stapsgewijze handleiding hier: [Hoe je je muziekbibliotheek kunt overbrengen tussen apparaten in Evermusic: Stapsgewijze handleiding](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide).

## Gebruikershandleiding

Open de applicatiegids voor hulp en begeleiding bij het effectief gebruiken van de app.

## Veelgestelde vragen

Vind antwoorden op veelgestelde vragen in het FAQ-gedeelte.

## Feedback sturen

Heb je feedback of heb je hulp nodig? Stuur je feedback rechtstreeks vanuit de app naar ons ondersteuningsteam.

## Deze app delen

Deel de applicatie met je vrienden om het woord te verspreiden.

## Ontdek meer apps

Verken andere apps van Everappz.

## Algemene voorwaarden

Beschrijft de algemene voorwaarden voor het gebruik van de applicatie. Lees deze voordat je de applicatie gebruikt.

## Privacybeleid

Bezoek de pagina met het privacybeleid om onze gegevensbeheer-praktijken te begrijpen. Lees deze voordat je de applicatie gebruikt.

## Analytics en gegevensverzameling

Controleer welke services zijn ingeschakeld voor analytics en gegevensverzameling en deactiveer elke service die je niet wilt.

In **Evermusic Free (blauw pictogram)** zijn analytics en diagnostiek standaard ingeschakeld om ons te helpen de app te verbeteren — je kunt ze hier op elk moment uitschakelen. **Evermusic Pro (rood pictogram) bevat helemaal geen analytics of diagnostiek** — het gedeelte is leeg (of verborgen) omdat er niets wordt verzameld, en er is geen opt-in-optie.

## Juridische kennisgevingen

Bevat informatie over elke bibliotheek die in de applicatie wordt gebruikt, samen met het versienummer van de app en build-informatie.
