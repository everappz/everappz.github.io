---
title: "Muziekbibliotheek"
date: 2020-02-01
description: "Leer hoe je de muziekbibliotheek in Flacbox bouwt, organiseert en synchroniseert op iPhone, iPad en Mac. Voeg tracks handmatig toe of synchroniseer vanuit cloudservices, beheer metadata, albumhoezen, afspeellijsten, favorieten, recente items en bladwijzers. Inclusief hi-res audioondersteuning, MusicBrainz-tageditor, online en offline synchronisatie en personalisatie-opties."
keywords: [
  "Flacbox muziekbibliotheek", "muziek synchroniseren van cloud", "muziekmetadata organiseren",
  "audiotags bewerken Flacbox", "offline muziek synchroniseren", "lokale muziek importeren",
  "Flacbox afspeellijstbeheer", "albumhoes zoeken Flacbox",
  "iPhone muziekmetadata", "Flacbox app gids",
  "Flacbox MusicBrainz", "Flacbox tags normaliseren",
  "Flacbox hi-res muziekbibliotheek", "Flacbox FFmpeg bibliotheek",
  "Flacbox soloalbums", "Flacbox componistenweergave"
]
tags: ["muziek", "gids", "flacbox", "bibliotheek"]
readingTime: 11
---


Je muziekbibliotheek beheren is een fluitje van een cent met Flacbox, waar je moeiteloos al je tracks — lokale FLAC, ALAC, DSD, MP3, M4A, OGG, WMA, APE en tientallen andere formaten — kunt organiseren in één doorzoekbare collectie. Je hebt twee opties voor het opbouwen van je muziekbibliotheek: handmatige toevoeging (je kiest precies wat er wordt toegevoegd) of automatische synchronisatie (Flacbox scant aangewezen cloudmappen en voegt nieuwe bestanden automatisch toe zodra ze verschijnen).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Muziekbibliotheek Albumweergave" image="/docs/guide/flacbox/img/media-library-albums.webp" >}}
{{< /cards >}}

## Handmatige Toevoeging

Om tracks handmatig toe te voegen, tik op het pictogram **Muziek toevoegen** in de linkerbovenhoek en kies mappen of bestanden van een verbonden cloudopslagservice of bestanden op je apparaat. Wanneer je tracks aan de bibliotheek toevoegt, worden er alleen koppelingen naar die tracks gemaakt — de eigenlijke bestanden blijven op hun oorspronkelijke locaties om kostbare schijfruimte te besparen. Als je tracks offline beschikbaar wilt maken, kun je de actie Downloaden gebruiken in het optiesmenu of de offline modus inschakelen voor afspeellijsten en trackcollecties.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Nummers Toevoegen aan de Muziekbibliotheek" image="/docs/guide/flacbox/img/library-add-songs.webp" >}}
{{< /cards >}}

Je kunt ook bestanden naar de bibliotheek slepen en neerzetten in de Mac-versie, of **Bestanden openen...** / **Een map openen...** gebruiken via de systeembestandselecteur op iPhone en iPad.

## Afspelen Hervatten

Herstel de audiospelerwachtrij vanaf de laatst opgeslagen positie als deze functie is ingeschakeld in de applicatie-instellingen. Schakel zowel **Afspeelwachtrij opslaan** als **Afspeelpositie opslaan** in via Instellingen → Audiospeler → Algemeen voor de beste ervaring. Eenmaal ingeschakeld verschijnt er bovenaan elk map-, album-, artiest-, genre- en afspeellijstscherm een knop **Afspelen voortzetten**. Tik erop om direct terug te springen naar het exacte nummer en de positie waar je was gebleven.

## Locaties

Alle tracks in je bibliotheek zijn zorgvuldig gegroepeerd per brontype en muziektagbepaling. Je kunt nummers filteren op locatie via de knop **Meer acties** rechtsboven en **Filteren** te selecteren.

### Online bestanden

Deze sectie toont muziek van je verbonden cloudopslagservices. De tracks hier worden op aanvraag gestreamd; niets neemt lokale opslag in beslag tenzij je expliciet downloadt of de offline modus inschakelt.

### Bestanden in Deze Applicatie

Hier vind je muziek die beschikbaar is voor offline afspelen, afkomstig van je lokale bestanden. Dit omvat bestanden in de Documents-map van de app: alles wat je hebt gedownload, via Wi-Fi Drive hebt overgezet of via Finder Bestandsdeling hebt geïmporteerd.

### Bestanden op Deze iPhone / iPad / Mac

Deze categorie omvat muziek die via het systeemdialoogvenster **Bestanden openen…** vanuit je apparaat in de applicatie is geïmporteerd. De oorspronkelijke bestanden blijven op hun oorspronkelijke locatie; Flacbox bewaart alleen een koppeling naar ze.

## Categorieën

Wanneer je tracks aan je muziekbibliotheek toevoegt, leest de app automatisch hun audiotags en organiseert ze in categorieën zoals Nummers, Niet-afgespeelde nummers, Albums, Albumartiesten, Artiesten, Genres en Componisten.

## Tags Groeperen

Deze categorieën helpen je tracks te organiseren op muziektagbepaling. Wanneer je tracks aan de muziekbibliotheek toevoegt, leest de app hun metadata en groepeert ze op deze categorieën. Als je niet al je albums ziet, controleer dan of de app elk track heeft gescand. Je kunt de voortgang van het scannen controleren in Instellingen → Bibliotheek → Metadatascan → Bestanden verwerkt in bibliotheek. Voor lokale bestanden kun je offline mappen ook opnieuw scannen via Instellingen → Bibliotheek → Lokale opslag scannen → Lokale mappen scannen → Scan starten. Nadat de metadatalezer alle bewerkingen heeft voltooid, zie je de volgende categorieën in je muziekbibliotheek:

- **Nummers** — alle nummers gegroepeerd op de TRACK_TITLE-tag. Je kunt de sorteervolgorde controleren via het menu Meer acties rechtsboven.
- **Niet-afgespeelde nummers** — alle nummers die nog nooit zijn afgespeeld.
- **Albums** — nummers gegroepeerd op de ALBUM_NAME-tag, waarbij artiesten-, albumartiest- en componistentags worden genegeerd. Als je meerdere albums met dezelfde naam maar van verschillende artiesten hebt, overweeg dan de sortering Exclusieve albums te gebruiken die hieronder wordt beschreven.
- **Albumartiesten** — nummers gegroepeerd alleen op de ALBUM_ARTIST_TAG. Handig om compilaties en samenwerkingen netjes gescheiden te houden van solowerk.
- **Artiesten** — nummers gegroepeerd alleen op de ARTIST_TAG.
- **Genres** — nummers gegroepeerd op de GENRE-tag.
- **Componisten** — nummers gegroepeerd op de COMPOSER-tag — onmisbaar voor klassieke muziekbibliotheken waar 'componist' de primaire navigatieas is.

## Favorieten

Je kunt nummers als favoriet markeren op het audiospelerscherm of via het optiesmenu. Favorieten verschijnen in hun eigen sectie zodat je ze met één tik kunt vinden.

## Recent

Deze sectie toont alle recent afgespeelde tracks. Je kunt aanpassen hoeveel items de recente lijst bijhoudt in Instellingen → Bibliotheek → Recent → Aantal items in de lijst, en de lijst exporteren naar M3U / CSV / TXT om je luistergeschiedenis te bewaren.

## Bladwijzers

Je kunt audio-bladwijzers maken terwijl een nummer wordt afgespeeld en ze beheren op dit scherm — perfect voor audioboeken, lange mixen, lezingen of het markeren van het refrein van een favoriet nummer. Gedetailleerde instructies over het werken met audio-bladwijzers zijn beschikbaar [hier](/docs/guide/evermusic/evermusic-guide-music-library).

## Bovenste Werkbalk

Vlak onder de navigatiebalk biedt de bovenste werkbalk verschillende handige acties: Zoeken, Alles afspelen, Alles shufflen en Afspelen voortzetten. Je kunt deze werkbalk tonen of verbergen door eenvoudig omlaag te vegen.

## Zoeken

De zoekfunctie stelt je in staat een specifiek nummer, artiest, album of genre te vinden in je muziekbibliotheek. Op het zoekscherm heb je toegang tot de acties Sorteren, Filteren en Raster- / Lijstweergave. Zoeken werkt lokaal op de muziekbibliotheekdatabase, dus het werkt volledig offline en geeft resultaten terwijl je typt.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Muziekbibliotheek Zoeken" image="/docs/guide/flacbox/img/media-library-search.webp" >}}
{{< /cards >}}

## Optiesmenu

Elk nummer in je muziekbibliotheek heeft een menu met meer acties, toegankelijk via de drie-puntjesknop bij de nummertitel. Deze acties verschillen afhankelijk van of het om een enkel nummer gaat of om een deel van een collectie.

### Voor Individuele Nummers

- **Volgende afspelen** — voegt het nummer toe aan de bovenkant van de spelerwachtrij.
- **Later afspelen** — voegt het nummer toe aan de onderkant van de spelerwachtrij.
- **Toevoegen aan afspeellijst** — voegt het nummer toe aan een afspeellijst.
- **Toevoegen aan favorieten** — markeert het nummer als favoriet voor snelle toegang.
- **Downloaden** — slaat het nummer op in lokale bestanden. Het verschijnt in het tabblad **Lokale bestanden** en de sectie **Bestanden in deze applicatie**.
- **Audiotags bewerken** — opent de ingebouwde audio-tageditor om ontbrekende metadata te herstellen; let op dat dit het nummer in je opslag wijzigt.
- **Weergeven in map** — toont de map waar het audiobestand is opgeslagen.
- **Tonen in Finder** — voor bestanden geïmporteerd van je Mac, toont deze actie de map waar het audiobestand zich bevindt op je Mac.
- **Openen in** — exporteert het audiobestand naar een andere app.
- **Verwijderen uit cloudopslag** — verwijdert het bestand uit zowel de muziekbibliotheek als de cloudopslag. **Deze actie is onomkeerbaar.**
- **Verwijderen uit bibliotheek** — verwijdert het nummer uit je muziekbibliotheek, maar het bestand blijft in de opslag. Als automatische synchronisatie is ingeschakeld en het bestand op externe opslag staat, verschijnt het na een synchronisatie opnieuw in je bibliotheek.

### Voor Nummerscollecties

Voor nummerscollecties zoals Albums, Artiesten, Genres of Componisten bevat het optiesmenu de volgende acties.

- **Alles afspelen** — vervangt de spelerwachtrij door nummers uit de geselecteerde collectie.
- **Volgende afspelen** — voegt nummers van deze collectie toe aan de bovenkant van de spelerwachtrij.
- **Later afspelen** — voegt nummers van deze collectie toe aan de onderkant van de spelerwachtrij.
- **Toevoegen aan afspeellijst** — voegt nummers van deze collectie toe aan een afspeellijst, met de optie om een nieuwe te maken.
- **Offline-modus inschakelen** — downloadt nummers van deze collectie naar lokale bestanden. Bestanden verschijnen in het tabblad **Lokale bestanden** en de sectie **Bestanden in deze applicatie**. Als er nieuwe items aan de collectie op de server worden toegevoegd, worden ze automatisch gedownload.
- **Afbeelding bewerken** — verander de albumhoes voor de nummerscollectie.
- **Toevoegen aan archief** — bundel de hele collectie in een enkel ZIP-bestand voor eenvoudige back-up of overdracht (Premium-functie).
- **Lijst exporteren** — exporteer de collectie naar M3U, CSV of TXT voor gebruik in andere spelers of voor archivering.
- **Verwijderen uit bibliotheek** — verwijdert de nummerscollectie uit je muziekbibliotheek. Deze actie verwijdert de eigenlijke bestanden niet uit de opslag. Als automatische synchronisatie is ingeschakeld en de bestanden op externe opslag staan, verschijnen ze na een synchronisatie opnieuw in je bibliotheek.

## Selectiemodus

Je kunt selectiemodus activeren via de knop Meer acties rechtsboven. In deze modus kun je meerdere tracks tegelijk selecteren en batchacties uitvoeren: toevoegen aan een afspeellijst, als favoriet markeren, verwijderen uit de bibliotheek, downloaden en meer.

## Albumdetails

Wanneer je de secties Artiest, Albumartiest of Componist opent, zie je een schakelaar voor Nummers / Alle albums / Exclusieve albums / Soloalbums.

- **Nummers** — toont alle nummers waarbij deze Artiest / Albumartiest / Componist voorkomt in de audiotags.
- **Alle albums** — toont compilatiealbums en alle albums waarbij de artiest überhaupt voorkomt.
- **Exclusieve albums** — toont albums waarbij de opgegeven artiest de enige artiest is met die albumnaam.
- **Soloalbums** — toont albums waarbij alleen de tracks van de opgegeven artiest verschijnen, zelfs als andere artiesten albums met dezelfde naam hebben.

Dit is bijzonder nuttig voor het opschonen van rommelige 'Verschillende artiesten'-compilaties in grote bibliotheken.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Albumdetailsscherm" image="/docs/guide/flacbox/img/media-library-album-details-screen.webp" >}}
{{< /cards >}}

## Instellingen

Tik op Meer acties → Instellingen om je muziekbibliotheekvoorkeuren te configureren.

### Metadatascan

Wanneer je tracks aan de bibliotheek toevoegt, gaat de metadatalezer aan de slag. Dit achtergrondproces leest alle metadata van je tracks en organiseert ze op Artiest, Album, Genre en Componist. Je kunt de leessnelheid van metadata aanpassen om gegevens sneller te laden. Houd er rekening mee dat sneller lezen meer energie verbruikt. Je kunt de metadatalezer ook helemaal uitschakelen en bestandsnamen weergeven in plaats van taginformatie.

Belangrijk: de metadatalezer werkt alleen de metadata in je muziekbibliotheek bij en wijzigt de bestanden in je cloudaccount of lokale opslag niet. Als je metadata van audiobestanden wilt bewerken, kun je dat doen met de ingebouwde tageditor, die je opent via de bijbehorende actie in het optiesmenu.

### Beschikbare modi voor de metadatalezer

- **Gedeactiveerd** — de metadatalezer staat uit en in plaats van audiotaggegevens worden bestandsnamen weergegeven.
- **Huidig nummer** — de applicatie leest alleen metadata voor het nummer dat momenteel wordt afgespeeld. Gebruik deze optie als je een trage netwerkverbinding hebt, zodat de metadatalezer niet veel verzoeken naar de cloudserver stuurt, wat het afspelen kan onderbreken.
- **Afspeelwachtrij** — de app leest metadata voor alle nummers in de wachtrij van de audiospeler.
- **Bibliotheek** — de app leest metadata voor alle nummers in de muziekbibliotheek.

Wanneer de schakelaar **Achtergrondscan** aan staat, blijft de metadatalezer op de achtergrond werken. Let op: als de app tijdens het afspelen van audio veel energie verbruikt, kan het iOS-besturingssysteem de app onderbreken.

Heb je dus een grote muziekcollectie, dan is het raadzaam de desktopversie van de applicatie te gebruiken voor het synchroniseren van metadata. Daarna kun je de functie Back-up en herstel in de app-instellingen gebruiken om de gesynchroniseerde bibliotheek van de desktop naar je mobiele apparaat over te zetten.

Wanneer de optie **Codering van metadata normaliseren** is ingeschakeld, normaliseert de app automatisch de metadatacodering voor alle nummers in de muziekbibliotheek. Dit lost problemen op waarbij de codering van audiotags beschadigd is (bijvoorbeeld na het bewerken van bestanden op een Windows-pc) en voorkomt dat er onjuiste tekens in de trackinformatie verschijnen.

De actie **Metadata opnieuw laden** markeert elk bestand in je muziekbibliotheek als bestand met ontbrekende metadata, waardoor de metadatalezer elk record vernieuwt.

Tik op **Metadatascan starten** om de lezer handmatig te starten. De voortgang van de bewerking wordt hieronder weergegeven.

### Cloudopslag scannen

Met automatische online muzieksynchronisatie kun je tracks van verbonden cloudservices automatisch aan de muziekbibliotheek toevoegen. Om deze functie te activeren, ga je naar Instellingen → Bibliotheek → Cloudopslag scannen en selecteer je **Cloudmappen**.

Als deze optie is ingeschakeld, scant de applicatie alle geselecteerde mappen, herkent ondersteunde audiobestanden en voegt ze naadloos toe aan je bibliotheek. Je kunt het scannen starten of stoppen door op **Scan starten** of **Scan stoppen** te tikken.

Online muzieksynchronisatie werkt uitsluitend wanneer de app op de voorgrond is, wat betekent dat het synchroniseren van een grote bibliotheek enige tijd kan duren. Om het proces te versnellen, laat je de app open, sluit je het apparaat aan op een stroombron en schakel je Venster → Schermvergrendeling voorkomen in de applicatie-instellingen in.

Je kunt online muzieksynchronisatie ook uitvoeren in de desktopversie van de app en de muziekbibliotheek daarna met de functie Back-up en herstel naar de iOS-versie overzetten.

Met **Scaninterval** kun je ook instellen hoe vaak je cloudmappen gescand moeten worden. Als je het interval instelt op Onmiddellijk, start online synchronisatie telkens wanneer je de applicatie opent.

### Offline Synchronisatie

Gesynchroniseerde offline mappen configureer je in Instellingen → Bestandsbeheerder, en lokale mappen worden gescand in Instellingen → Bibliotheek → Lokale opslag scannen.

#### Gesynchroniseerde Offline Mappen

Wanneer je een cloudmap offline beschikbaar maakt (via het menu Meer acties), verschijnt deze in de sectie Lokale bestanden → Offline mappen. De app downloadt de inhoud naar je apparaat. Als je de map in de cloud wijzigt, bijvoorbeeld door bestanden toe te voegen, te verwijderen of bij te werken, detecteert de app die wijzigingen en werkt de lokale kopie automatisch bij.

Op dit scherm kun je de synchronisatie van offline mappen handmatig starten, de offline map in de bovenliggende map weergeven en de offline-modus voor de map uitschakelen. Als je de offline-modus uitschakelt, worden alle lokale kopieën van bestanden van je apparaat verwijderd.

#### Synchronisatie-interval voor offline mappen

Je kunt instellen hoe vaak de app offline mappen moet controleren op wijzigingen.

#### Lokale mappen scannen

Tik op **Scan starten** om alle lokale mappen in de Documents-map van de applicatie te scannen op ondersteunde audiobestanden. Al deze lokale bestanden worden naadloos aan je muziekbibliotheek toegevoegd. Lokale bestanden die op je apparaat staan maar buiten deze applicatie, moet je handmatig aan de muziekbibliotheek toevoegen, omdat de app door de beveiligingsbeperkingen van iOS / macOS geen toegang heeft tot bestanden buiten de Documents-map van de applicatie.

#### Belangrijk

Het is raadzaam periodiek offline muzieksynchronisatie te starten om je muziekbibliotheek up-to-date te houden met je lokale bestanden.

### Personalisatie

In deze sectie kun je de stijl van het muziekbibliotheekscherm naar wens instellen. Er zijn twee opties beschikbaar: Eenvoudig menu en Tabbladmenu. Je kunt ook het weergeven van albumhoezen op albumdetailschermen in- of uitschakelen.

### Albumhoezen

Hier kun je instellen hoe de applicatie albumhoezen laadt en opslaat.

- **Netwerktype** — kies Wi-Fi of Wi-Fi en mobiele data voor het downloaden van hoezen.
- **Albumhoezen laden voor online bestanden** — wanneer ingeschakeld, worden ingebedde albumhoezen geladen voor bestanden in de cloudopslag. Dit kan extra netwerkdata verbruiken.
- **Zoeken in de map** — wanneer ingeschakeld en een track geen ingebedde hoes heeft, zoekt de app naar JPEG- of PNG-afbeeldingen in dezelfde map en gebruikt die als albumhoes.
- **Kwaliteit** — kies de kwaliteit van de albumhoezen die op je apparaat worden opgeslagen.
- **Weergeven in map** — open de map waarin albumhoezen worden gecachet, zodat je ze kunt beheren of er een back-up van kunt maken.
- **Alles verwijderen** — verwijder gecachte albumhoezen om opslagruimte vrij te maken en de app te dwingen ze opnieuw te laden wanneer nodig.

Standaard controleert de app je tracks op ingebedde albumhoezen en geeft ze weer als ze beschikbaar zijn. Als er geen ingebedde albumhoezen zijn en de optie **Zoeken in de map** is ingeschakeld, zoekt de app in de bovenliggende map naar JPEG- of PNG-afbeeldingen en gebruikt die als albumhoes voor alle tracks in die map.

### Afspeellijsten

Je kunt de optie inschakelen om hetzelfde nummer twee keer aan een afspeellijst toe te voegen. Standaard is deze optie uitgeschakeld.

### Recent

Je kunt je lijst met recent afgespeelde nummers beheren.

- **Lijst verwijderen** — verwijder de volledige lijst met recent afgespeelde nummers.
- **Aantal items in de lijst** — stel het aantal items in dat in de lijst verschijnt.
- **Lijst exporteren** — exporteer je lijst met recent afgespeelde nummers als M3U, CSV of TXT. Gedetailleerde instructies zijn beschikbaar [hier](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Favorieten

Je kunt de lijst met je favoriete nummers beheren.

- **Gelijktijdig bewerken** — wanneer ingeschakeld, voegt het toevoegen van een nummer aan favorieten het zowel in de muziekbibliotheek als de bestandensectie tegelijk toe.
- **Lijst verwijderen** — verwijder de volledige lijst met favoriete nummers.
- **Lijst exporteren** — net als Recent, exporteer favorieten als M3U, CSV of TXT.

### Bibliotheek Verwijderen

Deze actie wist de database van de muziekbibliotheek, maar laat je muziekbestanden in de opslag ongemoeid.

### Items per pagina

Standaard gebruikt de applicatie paginering om de laadtijd van inhoud te verkorten en grote bibliotheken responsief te houden. Je kunt deze optie echter uitschakelen en de applicatie alle beschikbare gegevens in één keer laten laden. Open daarvoor de applicatie-instellingen, scrol omlaag naar Personalisatie → Items per pagina en kies Alle items.
