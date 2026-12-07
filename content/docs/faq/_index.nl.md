---
date: '2025-06-12T17:00:00+00:00'
title: 'Veelgestelde vragen'
description: 'Vind antwoorden op veelgestelde vragen over Evermusic, Flacbox, Evervideo en Evertag. Ontdek functies zoals cloudstreaming, bestandsbeheer, afspeeloptionss, metadatabewerking en meer.'
keywords: [
  "Evermusic FAQ", "Flacbox ondersteuning", "Evervideo hulp", "Evertag vragen",
  "hoe Evermusic te gebruiken", "cloudmuziekspeler probleemoplossing", "gids offline afspelen",
  "ondersteuning audiotag-editor", "videostreamingproblemen", "bestandsoverdracht tutorial"
]
tags: [
  "FAQ", "hulp", "ondersteuning", "evermusic", "flacbox", "evervideo", "evertag",
  "cloud instellen", "afspeelproblemen", "bestandsbeheer", "metadata bewerken",
  "probleemoplossing", "offline modus", "muziekspeler", "videospeler"
]
---


{{< ls-lottie src="/images/juicy-json/juicy-woman-focused-on-online-learning.json" width="85%" >}}

## Leer hoe je onze apps gebruikt

Op zoek naar antwoorden of hulp bij het gebruik van een van onze apps? Je bent op de juiste plek.

Onze FAQ-pagina's helpen je cloudopslag te verbinden, muziek- en videobestanden te beheren, offline afspelen in te stellen, equalizerinstellingen aan te passen, metadata te corrigeren en meer.

Verken de FAQ voor je app hieronder om aan de slag te gaan, of blader door veelgestelde vragen en antwoorden die we via gebruikersmails hebben ontvangen.

## Kies je app

{{< ls-product-doc-cards section="faq" >}}

## Veelvoorkomende problemen en antwoorden

<div class="hx:mt-6"></div>

<div class="hx:w-full">

{{% ls-details title="Waarom kan ik niet inloggen bij pCloud op een oudere iOS-versie (15.8.4)?" closed="true" %}}
De webinlogpagina van pCloud wordt mogelijk niet correct weergegeven op oudere iOS-versies zoals 15.8.4, waardoor je jouw e-mail en wachtwoord niet kunt invoeren in het scherm voor cloudverbinding.<br><br>

Als tijdelijke oplossing kun je het **WebDAV**-protocol gebruiken, dat door pCloud wordt ondersteund en betrouwbaar werkt op alle iOS-versies.

**WebDAV-instelling:**<br>
- **Amerikaanse servers:** `https://webdav.pcloud.com`  
- **Europese servers:** `https://ewebdav.pcloud.com`  
- **Gebruikersnaam:** Je pCloud-e-mailadres  
- **Wachtwoord:** Je pCloud-accountwachtwoord  

Open app → Verbindingen → Cloudopslag verbinden → Kies **WebDAV** → Voer je inloggegevens en server-URL in.

Met deze methode kun je verbinding maken met je pCloud-opslag en toegang krijgen tot je bestanden zonder problemen op oudere apparaten.
{{% /ls-details %}}

{{% ls-details title="Hoe muziek afspelen via AirPlay vanaf Mac (macOS)?" closed="true" %}}
De macOS-versie van de app bevat geen ingebouwde AirPlay-, Chromecast- of Bluetooth-verbindingsknoppen zoals op iOS.<br><br>

Volg deze stappen om **AirPlay** op je MacBook Pro te gebruiken:

1. Ga naar de **rechterbovenhoek** van je scherm en open het **Controlecentrum** (naast de klok).  
2. Klik op het pictogram **Geluid/Volume**.  
3. Klik in het volgende scherm op **AirPlay** om een lijst van alle beschikbare AirPlay-apparaten te zien.  
4. Selecteer het gewenste apparaat om je muziek te streamen.  

Hiermee wordt al het systeemgeluid (inclusief van Evermusic of Flacbox) naar je gekozen AirPlay-apparaat gerouteerd.
{{% /ls-details %}}

{{% ls-details title="Waarom wordt mijn Premium-aankoop niet geactiveerd op Mac als ik het op iPhone heb gekocht?" closed="true" %}}
Levenslange aankopen en abonnementen worden gesynchroniseerd tussen iOS en Mac via **iCloud**.<br><br>

Premium activeren op je Mac:<br>
- Zorg ervoor dat je de nieuwste app-versie op beide apparaten hebt geïnstalleerd<br>
- Schakel **iCloud** in op beide apparaten<br>
- Start de app op je iOS-apparaat en wacht 1 minuut totdat de aankoopinformatie is geüpload<br>
- Installeer de app op je Mac vanuit de App Store met hetzelfde **Apple ID**<br>
- Start de app en wacht een paar seconden totdat de informatie is gesynchroniseerd<br>
- Je kunt ook **Aankopen herstellen** tikken in de app-instellingen op beide apparaten<br><br>

Je Premium-functies worden dan automatisch geactiveerd op Mac.
{{% /ls-details %}}

{{% ls-details title="Hoe kan ik afspeellijsten automatisch synchroniseren tussen apparaten?" closed="true" %}}
Er is momenteel **geen automatische synchronisatie** voor afspeellijsten.<br><br>

Je kunt een van de volgende opties gebruiken:<br>
- **Back-up en herstel** via app-instellingen [Hoe je jouw muziekbibliotheek overdraagt tussen apparaten in Evermusic: stapsgewijze handleiding](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/)<br>
- **Exporteer afspeellijst naar M3U**, importeer vervolgens op een ander apparaat:<br>
  - [Afspeellijsten exporteren](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/)<br>
  - [Afspeellijsten importeren](/docs/howto/how-to-import-m3u-playlist-to-evermusic-and-flacbox/)<br>
- **Archiveer afspeellijst of albums** en breng over via ZIP:<br>
  - [Handleiding afspeellijstarchief](/docs/howto/how-to-archive-zip-playlists-albums-artists-and-genres-in-evermusic-flacbox-and-transfer-to/)
{{% /ls-details %}}

{{% ls-details title="Is het veilig om jullie apps te gebruiken? Kan ik analyses uitschakelen?" closed="true" %}}
Ja, je privacy is onze topprioriteit.<br><br>

- Alle gegevens — muziekbestanden, instellingen, cloud-logins — blijven op je apparaat<br>
- Inloggegevens worden veilig opgeslagen in **iOS Keychain**<br>
- We verzamelen alleen anonieme crash- en gebruiksrapporten<br>
- Je kunt zich afmelden via **App-instellingen → Analyse en gegevensverzameling**<br><br>

Meer info:<br>
- [Privacybeleid](/legal/privacy-policy/)<br>
- [Apple Keychain-beveiliging](https://support.apple.com/guide/security/keychain-data-protection-secb0694df1a/web)<br><br>

Als je gepersonaliseerde advertenties gebruikt, vereist Google Mobile Ads dat toestemmingsinstellingen worden weergegeven.<br>
Premium-gebruikers zien geen advertenties en de advertentie-SDK is volledig uitgeschakeld.
{{% /ls-details %}}

{{% ls-details title="Ondersteunen jullie apps Gezinsdeling?" closed="true" %}}
Ja, Gezinsdeling wordt ondersteund.<br><br>

In-app aankopen delen:<br>
- Zorg ervoor dat de aankoop is ingesteld om te delen met je gezinsgroep<br>
- Ga op het apparaat van het gezinslid naar **Instellingen > Aankopen > Aankopen herstellen**<br>
- Hierdoor worden aankoopgegevens bij Apple's servers opgevraagd en op hun apparaat geactiveerd
{{% /ls-details %}}

{{% ls-details title="Hoe metadata en cloudsynchronisatie versnellen?" closed="true" %}}
Schakel achtergrondtaken in om de synchronisatiesnelheid te verbeteren:<br><br>

- **Instellingen → Bibliotheek → Metadatascan → Achtergrondscan**<br>
- **Instellingen → Bibliotheek → Cloudopslag scannen → Achtergrondscan**<br><br>

Verhoog ook op macOS de leessnelheid van metadata via **Instellingen → Bibliotheek → Metadatascan → Leessnelheid metadata**.<br>
Als de speler actief is (audio wordt afgespeeld), schort iOS de app niet op, waardoor continue synchronisatie mogelijk is.
{{% /ls-details %}}

{{% ls-details title="Hoe kan ik mijn abonnement opzeggen?" closed="true" %}}
Je kunt je abonnement opzeggen via de officiële instructies van Apple:<br>
👉 [Een abonnement opzeggen](https://support.apple.com/en-us/118428)
{{% /ls-details %}}

{{% ls-details title="Hoe verbinden en audio streamen van WD MyCloud EX2 Ultra?" closed="true" %}}

Wanneer je een verbinding toevoegt in de app via **Verbindingen > Cloudopslag verbinden > My Cloud Home**, is het officieel ontworpen om **WD MyCloud Home**-apparaten te ondersteunen.<br>
WD MyCloud EX2 Ultra gebruikt beperkte toegang voor apps.<br><br>

Als je echter succesvol verbinding hebt gemaakt met een **WD MyCloud EX2 Ultra**, **WD MyCloud Mirror** of een ander **WD MyCloud**-opslagmodel, kun je het nog steeds gebruiken met de volgende tijdelijke oplossing:<br><br>

1. Open **Verbindingen → Cloudopslag verbinden → My Cloud Home**<br>
2. Maak een map aan met de ingebouwde bestandsbeheerder<br>
3. Upload muziekbestanden naar deze map<br>
4. Deze worden opgeslagen in een "sandbox" die alleen toegankelijk is voor de app<br>
5. Je kunt ze nu direct streamen of downloaden<br><br>

⚠️ Alleen mappen die via de app zijn aangemaakt, zijn toegankelijk vanaf de NAS.
{{% /ls-details %}}

{{% ls-details title="Hoe verbinding maken met Koofr.eu?" closed="true" %}}
Je kunt Koofr verbinden via **WebDAV**.<br><br>

- Koofr WebDAV-installatiegids: [koofr.eu blog](https://koofr.eu/blog/posts/3-ways-to-map-koofr-as-a-network-drive-explained)<br>
- Evermusic/Flacbox WebDAV-gids: [NAS-opslag verbinden via WebDAV en muziek luisteren op je iPhone of Mac](/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/)
{{% /ls-details %}}

{{% ls-details title="Wat zijn de app-URL-schema's?" closed="true" %}}
Hier zijn de ondersteunde schema's:<br><br>

**Evermusic**<br>
- iOS (blauw pictogram): `lsevermusic://`<br>
- macOS: `lsevermusicmac://`<br>
- iOS (rood pictogram): `lsevermusicpro://`<br><br>

**Flacbox**<br>
- iOS: `lsflap://`<br>
- macOS: `lsflapmac://`<br><br>

**Evertag**<br>
- iOS: `lsevertag://`<br>
- macOS: `lsevertagmac://`<br><br>

**Evervideo**<br>
- iOS: `lsevervideo://`<br>
- macOS: `lsevervideomac://`
{{% /ls-details %}}

{{% ls-details title="Muziek stopt met afspelen wanneer de app op de achtergrond is — hoe oplossen?" closed="true" %}}
Als de app crasht of pauzeert op de achtergrond:<br>
- Ga naar **Instellingen > Bibliotheek > Cloudopslag scannen > Achtergrondscan → Uitschakelen**<br>
- **Instellingen > Bibliotheek > Metadatascan > Achtergrondscan → Uitschakelen**<br>
- **Instellingen > Bestandsbeheer > Overdrachten op de achtergrond → Uitschakelen**
{{% /ls-details %}}

{{% ls-details title="Gapless afspelen werkt niet — hoe oplossen?" closed="true" %}}
Gapless afspelen hangt af van de iOS-versie en de audio-engine.<br>
Probeer van audio-engine te wisselen:<br>
- Ga naar **Instellingen → Audiospeler → Algemeen → Afspeelengine**<br>
- Selecteer **Geluidseffecten** — naadloze weergave werkt alleen met deze engine
{{% /ls-details %}}

{{% ls-details title="Waarom toont de app slechts 100 items in een lijst?" closed="true" %}}
De app gebruikt paginering voor prestaties.<br>
Om het uit te schakelen:<br>
- Ga naar **Instellingen → Personalisatie → Items per pagina → Alle items**<br>
Nu worden alle items tegelijk geladen.
{{% /ls-details %}}

{{% ls-details title="Waarom zijn er vreemde tekens in de metadata?" closed="true" %}}
Probeer metadatanormalisatie in te schakelen:<br>
- **Instellingen → Bibliotheek → Metadatascan → Codering van metadata normaliseren**
{{% /ls-details %}}

{{% ls-details title="Waarom kan de app mapnamen met speciale tekens niet lezen?" closed="true" %}}
Dit is een bekend probleem met het **SMB2-protocol**.<br><br>

Probeer de volgende oplossingen:<br>
- Schakel **SMB1** in op je server en in app-instellingen<br>
- Gebruik de **systeembestandskiezer**:<br>
  - Ga naar **Lokale bestanden > Bestanden op deze iPhone/iPad/Mac > Bestanden openen...**<br>
  - Selecteer mappen/bestanden via het native Apple-menu<br><br>

Je kunt ook verbinding maken via **WebDAV** of **DLNA** als je NAS deze ondersteunt.
{{% /ls-details %}}

{{% ls-details title="Hoe muziek uploaden en beheren in iCloud?" closed="true" %}}
– **Hoe upload ik muziek naar iCloud?**  <br>
Ga naar [https://www.icloud.com](https://www.icloud.com) in je browser, maak een map aan en upload je muziekbestanden rechtstreeks vanaf je Mac of pc.<br>

– **Hoe beheer ik iCloud-opslag?**  <br>
Je hebt twee opties:  <br>
1. Gebruik [https://www.icloud.com](https://www.icloud.com) in je browser om bestanden te organiseren, uploaden of verwijderen.<br>  
2. In de app, na verbinding met iCloud via **Verbindingen → Cloudopslag verbinden → iCloud Drive**, gebruik de ingebouwde bestandsbeheerder om bestanden te uploaden, downloaden, mappen te hernoemen of bestanden rechtstreeks in je iCloud-opslag te verwijderen — zonder ze op je apparaat op te slaan.<br>

⚠️ Wees voorzichtig bij het verwijderen van bestanden. De app verwijdert ze permanent (ze gaan niet naar de prullenbak en kunnen niet worden hersteld).<br>

Meer informatie hier: [Muziek streamen van iCloud Drive op mijn iPhone of Mac](/docs/howto/how-to-listen-to-music-from-icloud-drive-on-your-iphone-or-mac/)

{{% /ls-details %}}

{{% ls-details title="Hoe kan ik mijn muziekbibliotheek van 10 GB van Windows 11 naar mijn iPhone overbrengen voor offline afspelen?" closed="true" %}}

Je hebt verschillende betrouwbare opties om je muziekbibliotheek van je Windows 11-pc naar je iPhone te verplaatsen en offline te gebruiken in de app. Kies de methode die het beste voor jou werkt:

1. **Een kabelverbinding gebruiken (aanbevolen voor grote bibliotheken)**  <br>
   Gebruik de app **Apple Devices** op Windows 11 om bestanden rechtstreeks via USB naar je iPhone over te dragen.  
   Volg de gids van Apple hier:  
   https://support.apple.com/en-ph/120402 <br>

2. **Draadloos via Wi-Fi Drive**  <br>
   Schakel de **Wi-Fi Drive**-functie in de app in en upload je muziek via een browser op je computer.  
   Stapsgewijze instructies hier:  
   [Muziekbestanden overbrengen van een computer naar iPhone zonder iTunes via WiFi-Drive](/docs/howto/how-to-transfer-music-from-computer-to-iphone-without-itunes/) <br>

3. **Draadloos via DLNA-server**  <br>
   Zet de DLNA-mediaserver op je Windows-computer aan en stream of breng je bibliotheek rechtstreeks over naar de app.  
   Gids:  
   [DLNA-mediaserver inschakelen op Windows 10 en muziek afspelen op iPhone](/docs/howto/how-to-enable-dlna-media-server-on-windows-10-and-play-your-music-on-iphone/) <br>

4. **Draadloos via SMB-bestandsdeling**  <br>
   Schakel **SMB-bestandsdeling** op je pc in en maak verbinding in de app om je bestanden per map te bladeren, downloaden of overbrengen.  
   Instructies:  
   [Bestanden overbrengen van computer naar iPhone via SMB-protocol](/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/) <br>

⚠️ Bij het overbrengen van grote bibliotheken (10 GB+) is een bekabelde USB-overdracht meestal de snelste en meest stabiele optie.

{{% /ls-details %}}

</div>
